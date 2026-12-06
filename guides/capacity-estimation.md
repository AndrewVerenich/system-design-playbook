# Capacity estimation & лимиты компонентов

Справочник для system design interview: как из DAU/сценария получить QPS, storage, bandwidth — и какие **order-of-magnitude** лимиты держать в голове для Postgres, Redis, Kafka и т.д.

> Цифры ниже — **ориентиры для собеса**, не SLA конкретного кластера. Важно показать формулу и разумный порядок величины (±×2…×5 ок). На интервью всегда проговаривай assumptions вслух.

---

## 1. Зачем это на интервью

За 2–5 минут ты:

1. Показываешь, что дизайн **масштабируется под цифры**, а не «на глаз».
2. Решаешь: хватит **одной** Postgres / нужен shard / Redis / CDN.
3. Отсекаешь overengineering («Kafka на 50 QPS» — красный флаг).

**Правило:** лучше грубая правильная модель, чем точная ерунда.

---

## 2. Словарь метрик

| Метрика | Что значит | Типично откуда берём |
|---------|------------|----------------------|
| **DAU** | Daily Active Users — уникальные пользователи за сутки | вводная интервьюера или assumption |
| **MAU** | Monthly Active Users | часто MAU ≈ 3–5 × DAU (зависит от продукта) |
| **RPS** | Requests per second — HTTP/RPC запросы к **сервису** | DAU × req/user/day ÷ 86400 |
| **QPS** | Queries per second — отдельные statements/ops к **хранилищу** | RPS × queries_per_request |
| **TPS** | Transactions per second — **DB-транзакции** (`BEGIN…COMMIT`) | обычно ≈ write RPS, у которых есть tx; ≠ QPS |
| **Peak RPS/QPS/TPS** | пик (час пик, flash sale, open of sales) | avg × peak factor |
| **Concurrency** | сколько запросов **сейчас в полёте** (in-flight), не «в секунду» | ≈ RPS × latency (сек) — §2.2 |
| **Read:Write** | доля чтения к записи | продукт (лента 100:1, booking 10:1, chat ~1:1) |
| **Payload** | размер запроса/ответа | assumption (JSON 1–10 KB, картинка 100 KB–2 MB) |
| **Fan-out** | 1 событие → N downstream ops | webhooks, feed, notify |

**Секунд в сутках:** `86400 ≈ 10^5` (удобно: ÷100k).  
**Секунд в месяце:** `≈ 2.5 × 10^6`.

### 2.1 RPS vs QPS vs TPS

На собесе часто мешают. Три разных счётчика:

| | **RPS** | **QPS** | **TPS** |
|--|---------|---------|---------|
| Расшифровка | **R**equests / s | **Q**ueries / s | **T**ransactions / s |
| Слой | API / gateway / сервис | statements/ops к стору | границы `BEGIN`…`COMMIT` (или auto-commit = 1 statement ≈ 1 tx) |
| Единица | 1 входящий HTTP/RPC | 1 `SELECT`/`UPDATE`/`INCR`/Lua… | 1 транзакция целиком |
| Пример | «gateway 5k RPS» | «Postgres ~5k write QPS» | «booking hold ~500 TPS» |

**Связь (типичный write path):**

```text
1 HTTP POST /hold              = 1 RPS
  = 1 DB transaction           = 1 TPS
    BEGIN
    UPDATE night1              ⎤
    UPDATE night2              ⎥ = 3–5+ QPS (statements)
    UPDATE night3              ⎥
    INSERT booking             ⎦
    COMMIT
```

```text
RPS (write, с tx)  ≈  TPS          # часто 1:1, если один request = одна tx
QPS                ≈  TPS × statements_per_tx
```

Read-only `SELECT` без явной tx: в Postgres часто **auto-commit** → 1 query ≈ 1 короткая tx; на собесе read считают скорее в **QPS**, а **TPS** оставляют для write/бизнес-транзакций (hold, pay, transfer).

Ещё примеры:

| Сценарий | RPS | TPS | QPS (порядок) |
|----------|-----|-----|----------------|
| `GET /paste/{id}`, cache hit | 1 | 0 (нет DB tx) | 1 Redis op |
| cache miss | 1 | ~1 (один SELECT) | 1 Redis + 1 SQL (+ SET) |
| `POST /hold`, 3 ночи | 1 | **1** | **~4–5** SQL |
| Rate limiter, 2 rules | 1 | 0 DB | 2 Redis Lua |
| Confirm после payment | 1 | 1 | 2–4 SQL (status + idempotency) |
| Webhook ingress persist | 1 | 1 | 1–2 SQL |

**Зачем TPS отдельно:**

- Лимиты «тысячи QPS» на primary — про **statements**; тяжёлые tx с locks упираются раньше в **TPS на hot row**.
- Booking: global **500 hold RPS ≈ 500 TPS**, но одна availability-строка может тянуть только **сотни TPS** из‑за `FOR UPDATE`.
- Не говори «нам нужно 5k TPS», если имел в виду 5k простых `SELECT` (это QPS).

**Практика на интервью:**

1. **RPS** сервиса (продукт).
2. Для write-path: **TPS ≈** доля RPS, где есть DB tx (часто ≈ write RPS).
3. **QPS** = TPS × statements_per_tx (и отдельно cache/Redis ops).
4. Лимиты §7: API → RPS; Redis → ops/s; Postgres simple → QPS; contested locks / multi-statement → смотри **TPS на ключ**.

Другие синонимы: **ops/s** (Redis), **msg/s** (Kafka). В банковском контексте TPS иногда = «бизнес-транзакции» (платёж) — уточни единицу.

### 2.2 Параллельные / одновременные запросы (concurrency)

**1k RPS ≠ 1000 запросов одновременно.**

- **RPS** — сколько запросов **начинается** (или заканчивается) за одну секунду.  
- **Concurrency (in-flight)** — сколько запросов **прямо сейчас** обрабатываются: приняли, ещё не ответили.

Аналогия: через кассу проходит **1000 человек в час**, но в зале одновременно стоят только **20**, если каждый обслуживается 1.2 минуты.

#### Формула (Little's Law)

```text
одновременных ≈ RPS × время_обработки_в_секундах
```

| RPS | Latency | Одновременно in-flight |
|-----|---------|------------------------|
| 1000 | **10 ms** = 0.01 s | 1000 × 0.01 = **10** |
| 1000 | **50 ms** = 0.05 s | **50** |
| 1000 | **200 ms** = 0.2 s | **200** |
| 1000 | **1 s** (медленный downstream) | **1000** |
| 1000 | **5 s** (ждём PSP синхронно — плохо) | **5000** |

Поэтому быстрый path (Redis 1 ms) при огромном RPS держит **мало** параллельных соединений; медленный HTTP к внешней системе — наоборот.

#### Откуда взять latency

На собесе назови assumption:

| Path | Типичный latency |
|------|------------------|
| Cache hit / Redis | 1–5 ms |
| Postgres простой | 5–20 ms |
| Свой сервис end-to-end (простой) | 20–100 ms |
| Внешний HTTP / PSP | 100–500+ ms (хвост хуже) |
| Upload/download большого файла | секунды |

Для оценки concurrency бери **среднее** или p50; для размеров пулов/таймаутов иногда смотрят p99 (хуже → больше in-flight).

#### Зачем это на интервью

| Вопрос | Зачем concurrency |
|--------|-------------------|
| Сколько connections к DB? | `in-flight_к_DB ≈ DB_QPS × db_latency` (грубо); пул не равен RPS |
| Сколько потоков / async connections на app? | ориентир по in-flight на инстанс |
| Нужен ли async / очередь? | если sync-wait 2 s при 1k RPS → 2000 зависших запросов на процесс — плохо |
| Размер connection pool | pool ≥ concurrency к этому стору (+ запас), не «pool = RPS» |

Пример:

```text
Peak 1k RPS, handler ждёт Postgres 10 ms
→ ~10 запросов одновременно на всём сервисе (если один путь в DB)
→ pool 20–50 на инстанс часто ок (с запасом и несколькими инстансами — делим нагрузку)

Peak 1k RPS, sync ждём оплату 3 s
→ ~3000 in-flight только из‑за wait
→ так не делают: hold tx короткая, pay — async / redirect
```

#### Частая путаница

| Путают | Как есть |
|--------|----------|
| «1k RPS = 1k connections» | Нет: connections ≈ RPS × latency |
| «1k DAU online = 1k RPS» | Нет: online users ≠ requests/s |
| Concurrent users (в UI «сейчас на сайте») | Обычно **больше**, чем in-flight requests: человек «сидит» на странице без запроса |

**Concurrent users** (сколько людей в приложении) и **in-flight requests** — разные вещи. Для capacity бэкенда почти всегда нужен именно **in-flight ≈ RPS × latency**.

#### На доске

```text
peak RPS = 1000
latency  = 50 ms = 0.05 s
in-flight ≈ 50
→ не путать с «тысячей параллельных»
```

---

## 3. От DAU к RPS / QPS / TPS — формулы

### 3.1 Базовая

```text
actions_per_day = DAU × actions_per_user_per_day
avg_RPS         = actions_per_day / 86_400           # нагрузка на API
peak_RPS        = avg_RPS × peak_factor

# Write-path с DB-транзакцией (hold, order, transfer):
avg_TPS         ≈ avg_write_RPS                      # 1 request → 1 tx (типично)
peak_TPS        ≈ peak_write_RPS

# Statements / Redis ops:
avg_QPS_store   = avg_RPS × queries_per_request
                = avg_TPS × statements_per_tx        # для tx-пути то же самое
peak_QPS_store  = peak_RPS × queries_per_request
```

**Peak factor (типичные assumption):**

| Сценарий | Peak / avg |
|----------|------------|
| Равномерный B2B API | 2–3× |
| Соцсеть / контент (вечер) | 3–5× |
| E-commerce / booking (вечер + weekend) | 5–10× |
| Flash sale / ticket drop / «открыли продажи» | 20–100× (на узкий ключ ещё хуже) |
| Hot key (один концерт / один отель) | пик на **одном** partition/row, не на всём кластере |

### 3.2 Read vs Write

```text
write_QPS = (DAU × writes_per_user_day) / 86400
read_QPS  = write_QPS × (read/write ratio)
# или отдельно: reads_per_user_day
```

Примеры ratio:

| Система | Read:Write (грубо) |
|---------|-------------------|
| Pastebin / URL shortener | 10:1 … 100:1 |
| Instagram feed | 100:1+ |
| Hotel search + book | search>>book, ~20:1 … 50:1 на «сессию» |
| Rate limiter decide | почти всё «write-ish» (mutate counter) |
| Chat / comments | ~1:1 … 5:1 |
| Webhook ingress | write-heavy на accept; fan-out = N× |

### 3.3 Быстрый «на салфетке»

```text
1M actions/day  ≈ 1M / 10^5 ≈ 10 RPS avg
10M/day         ≈ 100 RPS
100M/day        ≈ 1k RPS
1B/day          ≈ 10k RPS
```

Запомни: **100M запросов/сутки ≈ 1k RPS** среднего (на API). QPS стораджа = RPS × queries_per_request.

### 3.4 DAU → если интервьюер дал только MAU

```text
DAU ≈ MAU / 3 … MAU / 5     # engagement-зависимo
# «липкий» продукт (мессенджер): DAU ближе к MAU/2
# «редкий» (отель раз в год): DAU << MAU
```

### 3.5 Одновременные запросы

```text
in_flight ≈ peak_RPS × latency_sec
# 1000 RPS × 0.05 s (50 ms) ≈ 50 параллельных
```

Подробно и зачем — §2.2.

---

## 4. Storage

На собесе вопрос простой: **сколько места займут данные** и упрёмся ли мы в диск одной DB / одного Redis, или надо object storage / шарды.

Считаем не «ёмкость железа», а **объём наших сущностей** на горизонте (год / retention window). Порядок величины (GB vs TB) важнее точных гигабайт.

### 4.0 Формула и смысл каждого множителя

```text
storage ≈ № записей  ×  размер одной  ×  как долго храним  ×  копии / запас
```

Чуть формальнее:

```text
storage ≈ records × avg_size × retention_factor × replication_factor × overhead
```

| Множитель | Что это | Как взять на собесе |
|-----------|---------|---------------------|
| **records** | Сколько логических объектов лежит в сторе | Уже живут: «10M users». Растут: `daily_new × days` (см. ниже) |
| **avg_size** | Средний размер **одной** записи | Самый скользкий пункт → §4.1–4.2; часто просто **1 KB** для meta-row |
| **retention_factor** | Сколько «периодов» реально держим | Forever за год → ×365 daily; TTL 7 дней → только последние 7×daily; «храним 5 лет» → ×5 к годовому |
| **replication_factor** | Сколько физических копий | Postgres 1 primary + 2 replicas → **×3**; Redis с replica → **×2**; S3 — обычно **×1** в оценке (durable сам) |
| **overhead** | Индексы, fragmentation, WAL/свободное место | Для DB грубо **×1.5…2** к «сырым» байтам строк |

**Два режима подсчёта records:**

```text
# A) Накопительный объём за период (самый частый)
records = new_per_day × days_kept
# пример: 100k booking/day × 365 ≈ 36.5M строк за год

# B) «Срез» текущего состояния (каталог, не события)
records = сколько объектов существует сейчас
# пример: 1M rooms × 365 dates availability ≈ 365M ячеек
#          или 10M user profiles
```

События/брони/сообщения → обычно **A**.  
Справочники, профили, availability grid → **B** (или A+B вместе).

**Мини-пример целиком (проговорить вслух):**

```text
100k booking/day × 365 ≈ 37M bookings/year
× 1 KB avg
× 2 overhead (indexes)
≈ 74 GB / year на primary-данные
× 3 (primary + 2 replicas) ≈ ~220 GB по кластеру
→ «по диску даже не думаем шардировать»
```

**Что отделять обязательно:**

- **Метаданные** (id, status, timestamps) — в SQL/Redis, считаем по формуле выше.  
- **Тяжёлые blob** (фото, длинный текст, видео) — **отдельная** строка оценки, часто сразу в S3; иначе одна «средняя» цифра врёт.

Дальше — откуда берётся **avg_size** (главный пробел на практике).

### 4.1 Быстрые якоря (выучить)

| Что храним | Типичный avg на собесе | Порядок |
|------------|------------------------|---------|
| ID (UUID) | 16 B binary / ~36 B text | десятки B |
| bigint / int / timestamp | 8 B | единицы–десятки B |
| короткий статус / enum | ~1–20 B | — |
| email / URL | ~50–200 B | сотни B |
| «метаданные» одной сущности (booking, user profile light) | **0.5–2 KB** | KB |
| JSON событие / webhook payload | **1–5 KB** | KB |
| текст поста / paste avg | **5–20 KB** (max отдельно) | KB |
| HTML страница / документ | 50–500 KB | — |
| фото (сжатое) | **100 KB – 2 MB** | MB |
| короткое видео | десятки–сотни MB | — |

**Правило большого пальца:**  
если не картинка/видео/длинный текст — почти всё «бизнес-row» укладывается в **~1 KB** (± фактор 2–5). Для оценки storage этого часто хватает.

### 4.2 Как оценить JSON / строку с нуля

**1. Нарисуй поля** (10 сек на доске):

```text
booking: {
  id, user_id, property_id, room_type_id,
  check_in, check_out, status, price_cents, currency,
  created_at, expires_at
}
```

**2. Прикинь каждое поле:**

| Тип | Оценка ASCII/UTF-8 |
|-----|-------------------|
| Число (int/long) в JSON | ~1–20 символов → **~5–20 B** (не 8 B как в binary DB) |
| UUID строкой | **36 B** + кавычки |
| ISO timestamp | **~25–30 B** |
| Короткий enum (`HELD`) | **~10 B** |
| Ключи JSON (`"check_in":`) | **имя ключа + 3–5 B** синтаксиса на поле |
| Вложенность `{}`, `,`, пробелы | +10–20% к сумме |

**3. Сложи и округли вверх** до удобного числа: 400 B → **«возьму 1 KB»**.

На интервью **не считают до байта**. Схема:

```text
~10 полей × ~40 B avg ≈ 400 B payload
+ JSON keys/overhead ≈ ×2 → ~800 B
→ avg_size = 1 KB
```

### 4.3 UTF-8 и «длина строки»

```text
1 ASCII-символ (a–z, цифры)     ≈ 1 байт
1 кириллическая буква           ≈ 2 байта
emoji                           ≈ 4 байта
```

«Комментарий 500 символов» на русском ≈ **1 KB**, не 500 B.  
Для латиницы: `chars ≈ bytes`. Для смешанного UI-текста на собесе: **×2 к числу символов**.

### 4.4 JSON в API vs row в Postgres

Одно и то же логическое «booking» весит по-разному:

| Представление | Почему | Ориентир |
|---------------|--------|----------|
| **JSON в HTTP** | ключи повторяются текстом, числа — строки цифр | часто **1–3 KB** |
| **Строка в Postgres** (typed columns) | int8=8 B, timestamptz=8 B, без имён колонок в каждой row | часто **200–800 B** raw |
| **+ индексы** | PK, secondary | **×1.5…2** к таблице |
| **JSONB колонка** | хранит структуру; toast для больших | ближе к JSON, но компактнее текста |

На storage-оценке для SQL обычно берут **«логическую запись ~1 KB»** уже **с запасом под индексы**, либо:

```text
raw row 500 B × 2 (indexes) = 1 KB effective
```

Для Kafka/S3/логов считай **размер сообщения ≈ JSON**, который реально шлёшь.

### 4.5 Большие файлы (blob): фото, видео, длинный текст

#### Что такое blob простыми словами

До сих пор мы считали **обычные записи**: бронь, юзер, событие — это примерно **1 KB** текста/полей.

**Blob** — это уже **файл**: картинка, PDF, видео, длинный текст paste. Он весит не килобайты, а **сотни килобайт или мегабайты**.

Примеры:
- фото номера в отеле  
- аватар  
- тело paste на 100 KB  
- короткое видео  

Их считают **отдельно** от таблицы в Postgres. Иначе легко ошибиться: «у меня 1M броней по 1 KB» — это 1 GB, а «у каждой ещё 10 фото по 500 KB» — это уже **+5 TB**.

На интервью почти всегда так и говорят:

```text
В Postgres:  id + ссылка на файл + размер + кто загрузил
В S3:        сам файл
Клиенту отдать файл: лучше через CDN (кэш рядом с пользователем),
                     а не качать каждый раз через наш сервер
```

Загрузка: файл → на склад (S3) → в базу пишем только ссылку.  
Просмотр: из базы взяли ссылку → пользователь качает файл со склада/CDN.

#### Сколько весит «типичный» файл (цифры для собеса)

Не нужно помнить точные стандарты — запомни порядок:

| Файл | Обычный средний размер | Как говорить |
|------|------------------------|--------------|
| Маленькая превьюшка | ~50–100 KB | «сто килобайт» |
| Обычное фото | **~500 KB** (от 200 KB до 1 MB) | «полмегабайта» |
| PDF | ~1 MB | «мегабайт» |
| Текст paste / статья | ~10 KB в среднем | «десяток килобайт» |
| Короткое видео | ~10–50 MB | «десятки мегабайт» |
| Длинное видео | очень много | сразу S3 + CDN + удаление старого |

Важно: в продукте лимит может быть «макс 10 MB на фото», но **в оценке бери среднее** — например 500 KB. Большинство файлов далеко не упираются в max.

#### Как посчитать место под файлы

Та же идея, что и для строк:

```text
сколько файлов  ×  средний размер  ×  сколько храним по времени
```

Если храним ещё уменьшенную копию (thumbnail) — прибавь ~10–30% или умножь на 1.2–2.  
Множитель «×2 на индексы» сюда **не** ставь — это для таблиц в DB, не для S3.

**Пример 1 — фото отелей**

```text
10 000 отелей
у каждого 20 фото
среднее фото 500 KB = 0.5 MB

10 000 × 20 × 0.5 MB = 100 000 MB ≈ 100 GB на складе

В базе только «ссылки» на эти 200 000 фото ≈ десятки мегабайт — мелочь.
```

**Пример 2 — Pastebin**

```text
100 миллионов паст
средний текст 10 KB

100M × 10 KB = 1 000 000 000 KB ≈ 1 TB текста

Вывод: текст лучше на S3 (или вынести позже),
в MySQL оставить id и короткие поля.
```

**Пример 3 — видео (чтобы почувствовать масштаб)**

```text
1M роликов в день × 20 MB = 20 TB в день
За год — петабайты.

Тут сразу: склад файлов, CDN, удаление/архив старого.
Обычная SQL-база такое не хранит.
```

#### Когда файл ещё можно положить в базу

Иногда на v1 говорят: «текст paste лежит в MySQL» — это ок, если объём небольшой.

| Можно в DB | Лучше вынести на S3 |
|------------|---------------------|
| Короткие тексты, мало данных | Фото и видео почти всегда |
| Учебный/простой v1 | Данные растут до терабайт |
| Нужно совсем просто | Много людей одновременно скачивают файл |

Хорошая фраза на собесе:  
«В первой версии можно хранить в DB; когда вырастем — файлы уйдут в S3, в базе останется ссылка.»

#### Почему рядом всплывает CDN

Файл большой. Если 1000 людей в секунду открывают фото по 500 KB:

```text
1000 × 500 KB ≈ 500 MB/s трафика
```

Если всё это отдаёт один твой сервер или один склад без кэша — будет тяжело.  
**CDN** держит копии ближе к пользователям и разгружает тебя.  
Для публичных картинок/видео на интервью обычно: **S3 + CDN**.

#### Что сказать по пунктам (30 секунд)

```text
1. У нас есть большие файлы? Какие? Средний размер?
2. Сколько их (всего или в день)?
3. Как долго храним?
4. В базе — карточка со ссылкой, файл — на S3.
5. Если много скачиваний — CDN.
6. Считаю GB/TB отдельно от размера таблиц.
```

### 4.6 Практический алгоритм на 30 секунд

```text
1. Есть большие файлы (фото/видео/длинный текст)?
   → да: считай их отдельно (§4.5); в DB только ссылка
2. Нет → поля «на глаз» или «обычная запись ≈ 1 KB»
3. число записей × размер × срок хранения × 2 (если это таблица в DB)
4. Таблицы &lt; ~100 GB → одна DB по диску ок
   Файлы на терабайты → S3 (+ CDN), в DB только ссылки
```

### 4.7 Примеры «вслух»

**Booking row**

```text
id, user, property, room_type, dates, status, money, timestamps
≈ 15 полей × ~30–50 B в JSON ≈ 500–800 B → беру 1 KB
1M bookings/year × 1 KB × 2 ≈ 2 GB/year — неинтересно для шардинга по диску
```

**Webhook event**

```text
event_id, type, payload (order JSON), created_at
payload «средний заказ» 2 KB + meta 0.5 KB → 3 KB / message
10M events/day × 3 KB × 7d retention ≈ 210 GB raw (+ RF×3 в Kafka → ~0.6 TB)
```

**Paste**

```text
avg text 10 KB (многие короткие, хвост длинных)
100M pastes × 10 KB = 1 TB raw → body лучше в S3; в MySQL только id+meta (~100 B)
```

**Redis rate-limit key**

```text
key ~50 B + HASH tokens/updated ~50–100 B → ~150 B / key
5M hot keys × 150 B ≈ 750 MB (+ fragmentation → ~1–2 GB)
```

**Hotel photos (blob)**

```text
10k hotels × 20 photos × 500 KB ≈ 100 GB S3 (+ thumbs)
DB: только s3_key meta — десятки MB
Read: CDN; иначе 500 KB × download RPS убьёт origin
```

### 4.8 Частые ошибки в size

1. Считать UUID как 4 байта — в JSON/тексте это **36 B**.  
2. Забыть, что **ключи JSON** часто весят больше values.  
3. Умножить max size (1 MB paste) на все записи вместо **avg**.  
4. Забыть индексы (×2) или replication для **DB** (не для S3 blob).  
5. Класть MB-фото в оценку «строки Postgres» — вынести в object storage.  
6. Забыть thumbnails / несколько размеров → blob storage ×2–3.  
7. Считать CDN cache как «наш диск» или наоборот забыть egress с origin без CDN.

**Пример целиком:** 100M paste × **avg** 10 KB = 1 TB body в S3; meta в DB ~20 GB.
---

## 5. Bandwidth / сеть — минимальное руководство

**Зачем:** понять, не упрёмся ли в **трафик** (сколько данных в секунду гоняем по сети), а не только в RPS.

На многих собесах этот шаг **короткий или пропускают**, если ответы маленькие (JSON 1–5 KB). Обязателен, когда в ответе **фото/видео/большие тела**.

### 5.1 Одна формула

```text
трафик ≈ пиковый RPS  ×  средний размер ответа
```

Пример:

```text
1 000 запросов/с × 10 KB ≈ 10 000 KB/с ≈ 10 MB/s
```

Грубо: **MB/s × 8 ≈ Mbps** (мегабиты — так иногда говорят про канал).  
10 MB/s ≈ 80 Mbps.

### 5.2 Когда что делать

| Ситуация | Что сказать |
|----------|-------------|
| API JSON, 1–10 KB, тысячи RPS | «Трафик маленький, не bottleneck» — и идёшь дальше |
| Много картинок/видео | Посчитай; почти наверняка **CDN** |
| ~1 GB/s и выше с origin | Без CDN / edge дизайн слабый |
| App ↔ Redis/Postgres в одном DC | Обычно упираемся в **CPU/QPS**, не в канал; bandwidth можно не копать |

### 5.3 Два направления (если спросят)

- **Egress** — от нас к клиенту (ответы, скачивание файлов) — считают чаще.  
- **Ingress** — от клиента к нам (upload) — важен, если все грузят фото.

### 5.4 Мини-пример

```text
Пик: 2 000 просмотров фото/с
Среднее фото: 500 KB

2 000 × 500 KB = 1 000 000 KB/s ≈ 1 GB/s
→ отдаём через CDN, не через API-сервер побайтно
```

### 5.5 Kafka (одной фразой)

```text
сообщений/с × размер сообщения × сколько consumer group читают топик
```

Каждая group читает поток заново — учти, если group много.

### 5.6 На доске хватит

```text
peak RPS × avg size → MB/s
если много → CDN / не гонять blob через app
если JSON мелкий → skip
```

---

## 6. Конвейер оценки (чеклист на собесе)

Сначала формулы §3–5, затем этот флоу, затем сверка с лимитами §7.  
На доске слева — **assumptions**, справа — **цифры**; каждый шаг озвучивай одной фразой.

### 6.1 Чеклист

```text
1. Пользователи / объекты     → DAU, objects stored
2. Действия на user/day       → writes/day, reads/day
3. ÷ 86400                    → avg RPS сервиса (R и W отдельно)
4. × peak factor (2…20)       → peak RPS
5. Write RPS ≈ TPS            → пик транзакций в DB
6. × statements_per_tx        → QPS Postgres; отдельно Redis ops
7. × payload                  → bandwidth
8. × retention / replicas     → storage
9. Сверить с лимитами §7      → RPS / TPS / QPS каждый со своим потолком
```

### 6.2 Типичный флоу оценки (как говорить на интервью)

**Шаг 0 — зафиксировать скоуп нагрузки**  
Какие операции считаем? Обычно 2–3: read-heavy (search/get) и write (create/hold/decide). Не считай сразу весь продукт.

**Шаг 1 — пользователи и объекты**  
«Пусть DAU = 10M. В системе ~10k отелей, ~1M номеров.»  
Если DAU не дали — назови сам и спроси «ок?».

**Шаг 2 — действия на пользователя**  
«1% DAU бронируют в день → 100k booking/day.  
На одну бронь в среднем 5 search + 1 hold + 1 pay/confirm.»

```text
search/day = 100k × 5 = 500k
hold/day   = 100k
confirm/day= 100k   (упростили: каждый hold доходит до confirm)
```

**Шаг 3 — avg RPS**  
Делим на ~1e5 (86400):

```text
search avg ≈ 500k / 1e5 ≈ 5 RPS   → маловато; часто search делают и без booking
# поправка: «ещё 10× browse без book» → search ≈ 50 RPS avg
hold avg   ≈ 100k / 1e5 ≈ 1 RPS
```

Пересчитай, если assumptions слабые — интервьюер это любит.

**Шаг 4 — peak RPS**  
«Пик вечера/выходных ×5»:

```text
search peak ≈ 50 × 5 = 250 RPS   (или заложим 2–5k, если крупный бренд)
hold peak   ≈ 1 × 5  = 5 RPS    → для demo мало; типичный interview: 500–1k hold peak
```

Если цифры «слишком игрушечные» для интересного дизайна — **подкрути DAU/peak** вслух («для интересного scale возьму hold peak 500 RPS»).

**Шаг 5 — TPS**  
«Каждый hold — одна короткая DB tx → peak **500 TPS** на primary (глобально).  
Confirm — ещё ~100 TPS. Search в DB почти не бьём — cache.»

**Шаг 6 — QPS стораджа**  
«Hold tx ≈ 5 statements (3 ночи UPDATE + INSERT + …) →  
500 TPS × 5 ≈ **2.5k write QPS**.  
Redis на search: 250–5k GET/s — легко для одной ноды.»

**Шаг 7 — bandwidth (если нужно)**  
«Search response ~5 KB × 5k RPS ≈ 25 MB/s — ок без CDN; картинки номеров — CDN.»  
Часто на CRUD/booking этот шаг пропускают одной фразой.

**Шаг 8 — storage**  
«1M booking/year × 2 KB × 2 (index) ≈ 4 GB/year метаданных — мелочь.  
Availability: 1M rooms × 365 dates × ~50 B ≈ десятки GB — одна DB.»  
Покажи, что **не** упрёшься в диск раньше, чем в QPS/locks.

**Шаг 9 — сверка с лимитами (§7)**  

| Цифра | Слой | Вердикт |
|-------|------|---------|
| 5k search RPS | app + cache | app легко; Redis/cache ок |
| 500 hold TPS / 2.5k QPS | Postgres primary | влезает в ~1–5k write QPS |
| hot hotel+date | 1 row lock | TPS на ключ ≪ 500 — вот риск, не «весь кластер» |

Вывод вслух: «Одной Postgres primary хватает глобально; узкое место — hot availability row и cache stale на search. Kafka не нужна для capacity.»

### 6.3 Что писать на доске (шаблон)

```text
Assumptions              | Numbers
-------------------------|------------------
DAU 10M                  | search avg 50 RPS
1% book/day → 100k       | search peak 5k RPS   (подкрутили)
5 search / book          | hold peak 500 RPS
peak ×5 … ×10            | hold = 500 TPS
hold ≈ 5 SQL             | DB ≈ 2.5k write QPS
                         | → 1× Postgres OK
                         | hot row = отдельный риск
```

### 6.4 Сколько времени

| Этап | На собесе |
|------|-----------|
| Assumptions + RPS/TPS/QPS | **2–4 мин** |
| Storage + bandwidth | **1 мин** (или skip) |
| Сверка с лимитами → вывод «1 box / shard / cache» | **1 мин** |

Дальше — high-level design. Не застревай в байтах.

---

## 7. Лимиты компонентов (order of magnitude)

Держи как **«одна мощная нода / один брокер»** на собесе. Реальный прод зависит от железа, запроса, индексов.

### 7.1 Сводная таблица

| Компонент | Типичный порядок (1 unit) | Что обычно ломается первым |
|-----------|---------------------------|----------------------------|
| **App server** (stateless) | 1–10k QPS simple handler | CPU, downstream RTT |
| **Postgres / MySQL** (1 primary) | **~1–5k** simple QPS write; **5–20k** read на replicas | write lock, disk IOPS, slow queries |
| **Postgres** point lookup PK | ближе к верхней границе | — |
| **Postgres** heavy JOIN / analytics | десятки–сотни QPS | CPU/IO |
| **Redis** (1 instance) | **50k–200k+** simple ops/s (`GET`/`INCR`) | CPU single-thread cmds; pipeline помогает |
| **Redis Lua** token-bucket | **10k–100k** eval/s на инстанс (зависит от скрипта) | CPU |
| **Redis Cluster** | почти линейно × N primaries (кроме hot key) | hot slot |
| **Kafka** (1 partition) | **~10–50 MB/s** или **тысячи–десятки k msg/s** | partition = unit of parallelism |
| **Kafka** cluster | × partitions / brokers | disk, network, #partitions |
| **Kafka consumer lag** | — | slow consumer, not broker |
| **Object storage (S3)** | практически unlimited scale; latency ~50–200 ms | не для hot meta |
| **CDN** | огромный read fan-out | origin load при miss |
| **HTTP внешний webhook** | часто **&lt;100–500 QPS** на destination | *их* лимиты, timeouts |
| **ZooKeeper / etcd** | thousands of watches; не data plane | не клади бизнес-трафик |
| **gRPC/JSON API** L7 LB | 50k–100k+ conn/QPS class (зависит) | обычно app/DB раньше |

### 7.2 PostgreSQL / MySQL — connections, QPS, TPS

Цифры ниже — **ориентир на собесе** для одной мощной primary (SSD, данные в основном в RAM/кэше, простые запросы по индексу). В проде зависит от железа и SQL.

#### Шпаргалка «одна primary»

| Метрика | PostgreSQL | MySQL (InnoDB) | Комментарий |
|---------|------------|----------------|-------------|
| **max connections** (дефолт / типичный ceiling) | default **100**; на практике часто **200–500**, редко &gt;1000 без pgbouncer | default часто **151**; типично **200–500**, выше — с осторожностью | Больше connections ≠ больше QPS; каждый ест RAM |
| **Удобный потолок connections на инстанс** | **~300–500** прямых; дальше **PgBouncer** | **~300–500** прямых; дальше **ProxySQL / пул в app** | Тысячи клиентов → pooling |
| **Write QPS** (простые INSERT/UPDATE по PK/индексу) | **~1–5k** | **~1–5k** | Один primary |
| **Read QPS** (простой SELECT по индексу) на primary | **~5–15k** (лучше не грузить) | **~5–15k** | Read лучше на replicas |
| **Read QPS** на 1 replica | **~5–20k** | **~5–20k** | Масштабируй replicas |
| **TPS** коротких tx (1–несколько statements) | **~1–3k** комфортно; до **~5k** на простом | похоже **~1–3k** (до ~5k) | TPS ≤ write QPS; обычно TPS &lt; QPS |
| **TPS на одну hot row** (`FOR UPDATE` / спорный UPDATE) | **сотни/s** (иногда &lt;100–300) | то же | Вот где double-book / inventory |
| Heavy JOIN / analytics | **десятки–сотни QPS** | то же | Не OLTP-лимит |

Postgres и MySQL на интервью по order-of-magnitude **почти одинаковы**. Разница скорее в ops (vacuum vs purge), не в «MySQL тянет 10×».

#### Connections — подробнее

**Что это:** сколько клиентов одновременно держат сессию к DB (app pool, admin, replicas sync — всё ест лимит).

```text
нужно_connections ≈ сумма пулов всех app-инстансов (+ запас)
пул_на_инстанс    ≥ in-flight_к_этой_DB   (см. §2.2)
                  ≈ (RPS_на_инстанс × db_latency_sec) × запас 1.5…2
```

Пример:

```text
20 app pods, каждый pool = 15
→ 20 × 15 = 300 connections к primary
при max_connections = 200 → уже плохо → уменьши pool или PgBouncer
```

| | PostgreSQL | MySQL |
|--|------------|--------|
| Параметр | `max_connections` | `max_connections` |
| Дефолт (часто) | **100** | **151** |
| Память | ~несколько MB на connection (грубо) | похоже |
| Пулер | **PgBouncer** (transaction mode) — must при многих app | ProxySQL / Connector pool |

**На собесе фраза:**  
«Прямых connections к primary держим сотни, не тысячи. Много app — PgBouncer/пул, иначе RAM и context switch.»

Не путать:
- **max_connections = 500** — лимит слотов, не «500k QPS».  
- **pool = 50** на сервис при 10k RPS — нормально, если latency 5 ms → in-flight ≈ 50.

#### QPS — подробнее

```text
QPS ≈ сколько SQL-statement/s (или protocol ops) видит инстанс
```

| Нагрузка | Ориентир 1× primary |
|----------|---------------------|
| Простой write по индексу | **1–5k QPS** |
| Простой read по PK | **5–20k** (лучше replica) |
| «Пора шардировать / очередить write» | устойчиво **&gt;3–5k write QPS** |
| Данные на диске / cold | сильно меньше |

Read с primary не угоняй: оставь headroom для write + system.

#### TPS — подробнее

```text
TPS ≈ сколько BEGIN…COMMIT в секунду
QPS ≈ TPS × statements_в_tx
```

| Сценарий | Ориентир |
|----------|----------|
| Короткие OLTP tx на разные строки | **1–3k TPS** на primary спокойно |
| Верхняя вилка «всё идеально» | до **~5k TPS** (interview ceiling) |
| Одна строка availability + `FOR UPDATE` | **~100–500 TPS** на этот ключ |
| Длинная tx (секунды) | TPS падает; connections забиваются |

Пример booking:

```text
500 hold/s = 500 TPS
× 5 statements = 2.5k QPS  → primary ок
но 500 hold/s в ОДИН hotel+date → hot-row TPS, primary «в целом» не спасёт
```

#### Когда одной DB мало (и PG, и MySQL)

- write QPS / TPS стабильно выше **~3–5k** на primary;  
- hot key / одна партиция данных;  
- размер **&gt; ~1–5 TB** на инстанс (бэкапы, vacuum/purge болят);  
- connections без пулера ползут к тысячам.

Что делать: read replicas → cache → queue перед write → shard/partition → для inventory иногда вынести hot counter осторожно (с оговорками).

#### На доске (шаблон)

```text
Postgres/MySQL 1 primary:
  connections: 200–500 (пул; PgBouncer если app много)
  write QPS:   ~1–5k
  read/replica:~5–20k
  TPS short:   ~1–3k (hot row: сотни)
наш пик: 500 TPS / 2.5k QPS / ~300 conn → OK
```

### 7.3 Redis — connections, QPS, latency, память

Redis на собесе — это обычно **кэш / счётчики / сессии / rate limit**, не замена Postgres для денег. Один процесс (на инстанс) обслуживает команды очень быстро; упираемся в **CPU**, **память** и **hot key**.

#### Шпаргалка «один инстанс»

| Метрика | Ориентир на собесе | Комментарий |
|---------|-------------------|-------------|
| **max connections** | default **`maxclients` = 10000** | На практике app-пулы держат **сотни–пару тысяч**; 10k редко нужны |
| **Комфорт connections** | **500–2000** с app-пулами | Больше → смотри latency/CPU, не только лимит |
| **QPS / ops** простых `GET`/`SET`/`INCR` | **~50k–200k+/s** | Спокойный якорь: **~100k ops/s** |
| **Lua** (короткий script) | **~10k–100k eval/s** | Тяжелее обычного GET |
| **Latency** same AZ | **&lt;1 ms** p50; p99 часто **1–3 ms** | Cross-AZ хуже; cross-region — десятки ms |
| **RAM инстанса** (типичный разговор) | **16 / 32 / 64 GB** | Считай usable ниже |
| **Usable под данные** | **~50–70% RAM** | fragmentation, replication buffers, OS |

#### Connections

```text
maxclients (Redis) ≈ 10000 по умолчанию
нужно ≈ сумма connection pool всех app
```

Пример:

```text
50 app × pool 20 = 1000 connections → далеко от 10k, ок
```

Связь с concurrency (§2.2):

```text
in-flight к Redis ≈ RPS × redis_latency_sec
100k RPS × 0.001 s (1 ms) ≈ 100 одновременных команд
→ пулы/connections нужны скромные относительно RPS
```

Итог: при Redis **почти никогда** не упираешься в max connections раньше, чем в CPU/QPS или память. На собесе достаточно: «connections до тысяч ок, лимит порядка 10k».

#### QPS (ops/s)

Redis считает **команды в секунду** (ops), не HTTP RPS.

| Команда | Порядок на 1 инстанс |
|---------|----------------------|
| `GET` / `SET` маленького ключа | **100k+ /s** легко |
| `INCR` | похоже, очень быстро |
| Pipeline (пачка) | ещё выше effective throughput |
| Короткий **Lua** | ниже, якорь **десятки k** |
| Большой `GET` value (MB) / `KEYS *` | резко падает; `KEYS` на проде — запрет |

**Когда одного мало:** устойчиво **&gt;100–200k ops/s** или нужен HA/scale → **Redis Cluster** (N primary).  
**Но:** один hot key всегда бьёт **один** primary — Cluster не поможет.

```text
наш rate limiter: 75k Lua/s
→ 1 инстанс на грани / лучше 2–3 primary в Cluster с запасом
hot user = всё равно 1 shard
```

#### Latency

| Где Redis | Latency (ориентир) |
|-----------|-------------------|
| Тот же AZ / VPC | **0.2–1 ms** |
| Другой AZ | **+1–3 ms** |
| Другой region | **30–100+ ms** — для hot path плохо |
| С большим value / eviction / fork (RDB) | хвост p99 растёт |

Для NFR «decide p99 &lt; 10 ms» — Redis **только same-region/AZ**, без синхронного дальнего реплика-read на критичном пути.

#### Влезут ли данные на один инстанс?

**Не всегда 1 KB на запись.** В Redis размер ключа сильно зависит от задачи:

| Что храним | Типичный размер **на ключ** (с запасом) |
|------------|----------------------------------------|
| Rate-limit counter / token bucket (HASH 2 поля) | **~100–300 B** |
| Session id → user id | **~100–500 B** |
| Кеш JSON «карточки» | **~1 KB** (как meta-row) |
| Кеш целой HTML/поиска | **5–50 KB** |
| Большой объект | лучше не в Redis / короткий TTL |

Плюс **оверхед Redis на ключ**: служебные структуры — грубо заложи **+50–100 B** (или просто округляй вверх).

**Формула:**

```text
нужная_память ≈ число_ключей × avg_bytes_на_ключ × 1.5…2
usable        ≈ 0.5…0.7 × RAM_инстанса

влезает, если нужная_память < usable
```

Множитель **1.5…2** — fragmentation, накладные расходы, запас на пик.  
**Не** путай с ×3 реплик: replica — **отдельный** инстанс с почти той же памятью (ещё ×N на HA).

**Пошагово на собесе:**

```text
1. Сколько ключей одновременно живёт? (не «за год», а hot set / с TTL)
2. Сколько байт один ключ? (часто 200 B, не 1 KB)
3. ×1.5–2 запас
4. Сравни с 0.6 × RAM (например 0.6 × 32 GB ≈ 19 GB usable)
```

**Пример — rate limiter:**

```text
5M активных ключей
× 200 B ≈ 1 GB сырых
× 2 запас ≈ 2 GB
→ инстанс 8–16 GB с запасом ок
```

**Пример — кеш по 1 KB:**

```text
20M ключей × 1 KB = 20 GB
× 2 ≈ 40 GB нужного
→ один 64 GB инстанс впритык / лучше Cluster или меньше TTL (меньше ключей)
```

**Пример — «все paste в Redis»:**

```text
100M × 10 KB = 1 TB → не один Redis; это S3 + кеш горячего
```

**TTL режет память:** считай не все исторические ключи, а **сколько живёт сейчас**:

```text
ключей ≈ new_keys_per_sec × TTL_sec
# 10k hold/s × 900 s TTL → 9M ключей в худшем случае
```

#### Один инстанс vs Cluster

| Ситуация | Решение |
|----------|---------|
| &lt;50–100k ops/s, память &lt; usable одной ноды | 1 Redis (+ replica для HA) |
| Больше ops или RAM | Cluster, шарды по ключу |
| Hot key | Cluster **не** лечит; local cache / split key |
| Нужна долговечность денег | не Redis как SoT |

**Replica:** читает можно (с лагом); writes — на primary. На интервью для rate limit/counters обычно пишут в primary.

#### На доске (шаблон)

```text
Redis 1 node:
  connections: ~10k max, нам сотни–тысячи
  ops: ~100k/s simple (Lua меньше)
  latency: <1–3 ms same AZ
  memory: keys × avg_B × 2 < 0.6 × RAM
  rate-limit key ≈ 200 B (не обязательно 1 KB)
наш: 5M × 200 B × 2 ≈ 2 GB → 16 GB instance OK
```

### 7.4 Kafka — throughput, partitions, latency, диск

Kafka на собесе — **лог сообщений**: продюсеры пишут, консьюмеры читают асинхронно. Это не «быстрый RPC» и не замена DB. Единицы нагрузки: **msg/s** и **MB/s**, плюс **число partition**.

#### Шпаргалка «один кластер / порядок величин»

| Метрика | Ориентир на собесе | Комментарий |
|---------|-------------------|-------------|
| **1 partition** throughput | **~10 MB/s** или **тысячи–десятки k msg/s** (мелкие сообщения) | Очень грубо; упирается в диск/сеть брокера |
| **Параллелизм consumer** (1 group) | **= число partitions** | 10 partition → до 10 consumer в group эффективно |
| **Replication factor (RF)** | обычно **3** | Каждое сообщение хранится ×3 на диске |
| **Produce latency** (`acks=all`) | **~5–50 ms** p99 same DC | Не путать с end-to-end до обработки |
| **End-to-end** (produce → consumer обработал) | **десятки ms … секунды** | Зависит от consumer, не только от Kafka |
| **Connections** | тысячи client connections на брокер ок | Лимит реже тема, чем partitions/disk |
| **Retention** | 1–7–30 дней типично | Главный множитель диска |

#### Connections (коротко)

У Kafka нет «max_connections = 100 как у Postgres» в центре разговора.

- Продюсеры/консьюмеры держат TCP к брокерам.  
- Тысячи клиентов на кластер — нормальная история.  
- На собесе почти не упираются в connections; упираются в **partitions, диск, сеть, скорость consumer**.

Фраза: «Connections не bottleneck; смотрю msg/s, MB/s и число partition.»

#### Throughput: msg/s и MB/s

Две связанные оценки:

```text
MB/s ≈ msg/s × средний_размер_сообщения
```

| Размер сообщения | 10k msg/s | 100k msg/s |
|------------------|-----------|------------|
| 1 KB | 10 MB/s | 100 MB/s |
| 5 KB | 50 MB/s | 500 MB/s |

**Где потолок:**

```text
нужно_partition ≳ total_MB_s / (10 MB/s на partition)   # грубый ceiling
# или по msg/s, если сообщения крошечные — смотри CPU/сетевые pkt
```

Пример webhook:

```text
5k event/s ingress × 3 KB ≈ 15 MB/s produce
RF=3 → на диск пишется ~45 MB/s суммарно по репликам
Partitions: 6–12 с запасом; consumer group масштабируется до N = partitions
```

**Fan-out:** один топик, **одна** consumer group → данные читаются один раз на group.  
**Несколько group** (analytics + worker + gateway rules) → брокер отдаёт **ещё раз** каждой group (сеть ×N).

Broadcast на N gateway (CDC rules): N group → учти **сеть ×N**, не только produce MB/s.

#### Partitions — главная ручка параллелизма

```text
max полезных consumer в одной group ≈ #partitions
```

| Partitions | Смысл |
|------------|--------|
| 1 | Все сообщения строго по порядку в топике; 1 consumer |
| 12 | До 12 consumer параллельно; порядок **внутри** partition |
| 100+ | Ок для огромного throughput; больше rebalance/metadata cost |

Ключ партиционирования (например `user_id`) → все события user на одной partition → **порядок на user** + риск hot partition.

**Hot partition** ≈ hot key в Redis: один «vip» ключ забивает одну partition.

#### Latency

| Что меряем | Ориентир | Когда важно |
|------------|----------|-------------|
| Produce → брокер закоммитил (`acks=all`) | ms…десятки ms | «Записали в лог» |
| До consumer обработал | часто **>>** produce | Реальный lag |
| Consumer lag (сообщения в хвосте) | хочетcя → 0 / секунды | Алерт, не «Kafka медленная» |

Kafka **редко ускоряет** синхронный user-facing path. Она **развязывает**: accept быстро → 202, обработка потом.

Плохо: «положу hold booking в Kafka, чтобы было быстрее» — для latency confirm обычно хуже/сложнее, чем короткая DB tx.

Хорошо: webhook fan-out, CDC, async уведомления, сглаживание пика.

#### Диск / влезут ли данные

```text
storage ≈ produce_MB_per_sec × retention_sec × RF
# или
storage ≈ msg/s × avg_msg_bytes × retention_sec × RF
```

Пример:

```text
10k msg/s × 2 KB × 7 дней × RF=3

10k × 2048 × (7 × 86400) × 3
≈ 10k × 2 KB × 600k × 3
≈ 36 TB порядка   # грубо на салфетке

# проще:
20 MB/s produce × 7d × 3
20 MB/s × 604800 s ≈ 12 TB raw log
× RF 3 ≈ 36 TB по кластеру
```

| Рычаг | Эффект |
|-------|--------|
| Короче retention | меньше диск |
| Меньше RF (не рекомендуй &lt;3 в проде) | меньше диск, слабее durability |
| Сжатие (lz4/zstd) | часто заметно меньше |
| Компактный топик (changelog) | хранит late value per key, не весь history |

Сравни с «сколько брокеров × диск на брокер». На собесе: «7 дней × RF=3 → десятки TB при высоком MB/s — нормальный кластер; при 1 MB/s — мелочь».

#### Когда Kafka нужна / не нужна

| Нужна | Не нужна |
|-------|----------|
| Много подписчиков на одно событие | 50 RPS простой CRUD |
| Сгладить пик, не ронять API | Нужен sync ответ с результатом обработки |
| CDC / event log | Хочешь low-latency decide (rate limit) |
| Retry / DLQ async workers | Один сервис, одна DB, без fan-out |

#### На доске (шаблон)

```text
Kafka:
  msg/s × size → MB/s
  partitions ≥ consumer parallelism (и ≥ MB/s / ~10)
  disk ≈ MB/s × retention × RF(3)
  latency produce: ms; e2e = consumer
  connections: не главный лимит
наш webhook: 5k msg/s × 3KB ≈ 15 MB/s → ~12 part, 7d×3 диск ок
N gateway groups → сеть ×N
```

### 7.5 Сеть и latency budget

| Hop | Типичный RTT |
|-----|----------------|
| App → Redis same AZ | 0.2–1 ms |
| App → Postgres same AZ | 0.5–2 ms |
| App → cross-AZ | +1–3 ms |
| App → cross-region | 50–150 ms |
| App → S3 | 20–100+ ms |
| App → внешний HTTP | 50–500+ ms (хвост) |

**p99 budget:** если NFR p99 &lt; 10 ms на decide — **только** in-AZ Redis/local, без синхронного внешнего HTTP.

### 7.6 Диск / IOPS (грубо)

| | SSD (облако gp3/io) | Зачем важно |
|--|---------------------|-------------|
| IOPS | тысячи–десятки k на volume | DB random write |
| Throughput | 100–1000+ MB/s | Kafka sequential, bulk |

На собесе редко копают IOPS, но фраза «упираемся в disk на primary» — ок.

---

## 8. Как выбрать «хватит ли одной коробки»

```text
peak_load / capacity_per_unit ≈ units_needed
+ запас ×2 … ×3 на failover и рост
```

Примеры решений:

| Оценка | Вывод на интервью |
|--------|-------------------|
| Postgres write 200 QPS | 1 primary + replicas enough |
| Postgres write 20k QPS | shard / CQRS / queue перед DB |
| Redis 50k INCR/s | 1–2 nodes; Cluster если рост/HA |
| Redis 500k + hot key | Cluster **и** стратегия hot key |
| Search 5k QPS, book 200 QPS | cache/search replica; strong path только на hold |
| Webhook 10k event/s × 5 subs | Kafka + workers; не sync HTTP в accept |

---

## 9. Типовые сценарии (готовые assumptions)

Подставляй, если интервьюер сказал «на твоё усмотрение».

### 9.1 Pastebin / URL shortener

```text
DAU 10M; 0.1 write / user/day → 1M writes/day ≈ 12 WPS avg → peak ~50–100 WPS
Read:Write 100:1 → ~1k–10k RPS peak
Storage: 1M/day × 10 KB × 365 ≈ 3.6 TB/year raw
```

### 9.2 Hotel booking (наш раунд 04)

```text
Properties: 10k; rooms/property: 50–100 → ~0.5–1M rooms
Search: 5k peak RPS (cached) → мало DB TPS
Hold: 500–1k peak RPS ≈ 500–1k TPS global; ~×5 → 2.5–5k QPS
      один hotel+date: hot-row TPS ≪ global (сотни)
Bookings/day: 1M → ~12 RPS avg confirm → peak ~50–100 TPS
Payment: async; не держать DB lock на время PSP
```

### 9.3 Rate limiter

```text
Decide = ingress RPS API (например 50k)
Lua/s ≈ decide × matched_rules (1.5 → 75k)
Redis Cluster: 3–6 primary с запасом; hot user = 1 shard problem
```

### 9.4 Webhook dispatcher

```text
Ingress 5k events/s
Avg 3 subscribers → 15k deliver attempts/s
Retry ×1.2 → ~18k HTTP out/s → армия workers + queue
```

### 9.5 Chat / messaging

```text
DAU 50M; 20 msg/user/day → 1B msg/day ≈ 12k msg/s avg → peak 50k+
Fan-out online recipients → push queue; offline → store
```

---

## 10. Шаблон ответа вслух (60–90 сек)

```text
«Заложу DAU = X, Y действий на пользователя в день.
Это Z req/сутки ≈ Z/1e5 ≈ R RPS average.
Пик ×K → peak P RPS; write ≈ W RPS ≈ W TPS в DB.
На tx ~S statements → peak QPS ≈ W×S.
Payload … → bandwidth. Storage: N × size × retention × 2.

Сверяю: QPS vs Postgres ~1–5k writes; TPS на hot row — отдельно (сотни).
Read → replicas + cache. Redis ~1e5 ops/s/node; hot key отдельно.»
```

---

## 11. Частые ошибки

1. **Считать только avg** — забыли peak factor → недоложили шарды.  
2. **Пик всего кластера = пик одного ключа** — нет; hot key жжёт одну партицию.  
3. **Путать RPS / QPS / TPS** — 500 hold/s это 500 TPS, не 500 statements; и не лимит «5k QPS primary» на одну locked row.  
4. **Путать RPS и одновременные** — 1k RPS при 50 ms ≈ 50 in-flight, не 1000 connections.  
5. **Kafka «для скорости»** — Kafka снижает latency редко; она буферизует и развязывает.  
6. **Redis = бесконечный QPS** — single key / Lua / big values режут.  
7. **Хранить blob в SQL** на TB scale без object storage.  
8. **Точность до байта** — трата времени; порядок величины важнее.  
9. **Не проговорить assumptions** — интервьюер не может поправить вход.

---

## 12. Мини-шпаргалка (выучить)

```text
86400 ≈ 1e5
100M requests/day ≈ 1k RPS avg (API)

RPS  = API requests/s
TPS  ≈ write RPS (1 req → 1 DB tx)
QPS  = TPS × statements_per_tx   (или RPS × queries_per_request)
in-flight ≈ RPS × latency_sec    # 1k RPS × 50ms ≈ 50, не 1000

Postgres primary            ~ 1–5k write QPS; hot-row TPS ≪ этого
Postgres read replica       ~ 5–20k QPS simple
Redis                       ~ 1e5 ops/s / node; latency <1–3 ms AZ
Redis RAM                   keys × avg_B × 2 < 0.6×RAM (counter ~200B, cache ~1KB)
Redis connections           max ~10k; practically hundreds–thousands
Kafka                       ~10 MB/s per partition; parallel = partitions
Kafka disk                  MB/s × retention × RF(3)
Kafka latency               produce ms; e2e = consumer lag
Peak factor                 3–10× (flash 20–100×)
Storage DB                  count × size × time × 2 (index) × RF
```

---
