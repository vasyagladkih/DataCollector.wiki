# 03. Контракты данных и API (Contracts & API)

> **Версия:** 3.0  
> **Статус:** Утверждено

---

## 1. Спецификация REST API (`control-plane`)

Управление сбором рыночных данных осуществляется через HTTP REST API в формате JSON.

### 1.1. Создание подписки: `POST /api/v1/subscriptions`
Регистрирует запрос на сбор рыночных данных. Автоматически резолвит тикер в `instrument_uid`.

* **Механизм Reference Counting:**
  * Если подписка на тройку `(exchange, channel, symbol)` вызывается впервые, она создается в статусе `CONNECTING` со значением `ref_count = 1`, возвращается статус `201 Created` и открывается физический gRPC-стрим на биржу.
  * При повторных вызовах для уже активного потока gRPC-запрос на биржу не дублируется. Сервис атомарно увеличивает счетчик `ref_count` на единицу и возвращает существующую запись со статусом `200 OK`.

* **Тело запроса (`Request Body`):**
  ```json
  {
    "exchange": "MOEX",
    "channel": "trades",
    "symbol": "SBER"
  }
  ```

* **Успешный ответ (`201 Created` / `200 OK`):**
  ```json
  {
    "id": 1,
    "exchange": "MOEX",
    "channel": "trades",
    "symbol": "SBER",
    "status": "CONNECTING",
    "errorMessage": null,
    "refCount": 1,
    "createdAt": "2026-11-08T18:00:00Z",
    "updatedAt": "2026-11-08T18:00:00Z"
  }
  ```

---

### 1.2. Просмотр списка подписок: `GET /api/v1/subscriptions`
Возвращает список всех зарегистрированных задач с поддержкой фильтрации.

* **Параметры строки запроса (`Query Params`):**
  * `exchange` *(optional, string)* — фильтр по коду биржи (`MOEX`, `SPB`).
  * `channel` *(optional, string)* — фильтр по типу потока (`trades`).
  * `status` *(optional, string)* — фильтр по статусу (`CONNECTING`, `ACTIVE`, `TERMINATED`, `FAILED`).

---

### 1.3. Отмена подписки: `DELETE /api/v1/subscriptions/{id}`
Уменьшает счетчик потребителей `ref_count` на единицу.

* Если `ref_count` после уменьшения остается больше 0, стрим на бирже не закрывается.
* Если `ref_count` достигает 0, сервис физически отписывается от стрима биржи и переводит задачу в статус `TERMINATED`.

---

## 2. Спецификация схем баз данных

### 2.1. Таблица `subscriptions` (PostgreSQL / control-plane)

Хранит состояние задач сбора и счетчики ссылок:

| Колонка | Тип | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | `PRIMARY KEY GENERATED ALWAYS AS IDENTITY` | Числовой уникальный идентификатор |
| `exchange` | `VARCHAR(64)` | `NOT NULL` | Код биржи (`MOEX`, `SPB`) |
| `channel` | `VARCHAR(64)` | `NOT NULL` | Тип потока (`trades`) |
| `symbol` | `VARCHAR(64)` | `NOT NULL` | Тикер или UID инструмента (`SBER`) |
| `status` | `VARCHAR(32)` | `NOT NULL` | Статус (`CONNECTING`, `ACTIVE`, `TERMINATED`, `FAILED`) |
| `error_message` | `TEXT` | `NULL` | Текст ошибки при сбое |
| `ref_count` | `INT` | `NOT NULL` | Количество активных потребителей подписки |
| `created_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL` | Время создания задачи |
| `updated_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL` | Время последнего обновления |

*Ограничение уникальности:* `UNIQUE (exchange, channel, symbol)`.

---

### 2.2. Таблица `instruments` (PostgreSQL / control-plane)

Кэш каталога инструментов T-Invest API:

| Колонка | Тип | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `instrument_uid` | `VARCHAR(64)` | `PRIMARY KEY` | Уникальный глобальный идентификатор T-Invest |
| `ticker` | `VARCHAR(32)` | `NOT NULL` | Биржевой тикер (`SBER`) |
| `class_code` | `VARCHAR(32)` | `NOT NULL` | Код режима торгов (`TQBR`, `SPBFUT`) |
| `figi` | `VARCHAR(32)` | `NOT NULL` | Международный код FIGI |
| `name` | `VARCHAR(256)` | `NOT NULL` | Наименование эмитента/инструмента |
| `instrument_type` | `VARCHAR(32)` | `NOT NULL` | Тип инструмента (`share`, `bond`, `currency`) |
| `updated_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL` | Время обновления кэша |

---

### 2.3. Гипертаблица `market_trades` (TimescaleDB / data-ingestor)

Основное хранилище временных рядов сделок:

| Колонка | Тип | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `exchange` | `VARCHAR(16)` | `NOT NULL` | Идентификатор биржи (`MOEX`, `SPB`, `UNKNOWN`) |
| `symbol` | `VARCHAR(64)` | `NOT NULL` | Уникальный UID инструмента или FIGI |
| `ticker` | `VARCHAR(32)` | `NOT NULL` | Биржевой тикер (`SBER`, `GAZP`, `AAPL`) |
| `price` | `NUMERIC(18, 4)`| `NOT NULL` | Цена совершенной сделки |
| `quantity` | `BIGINT` | `NOT NULL` | Количество лотов / штук |
| `trade_time` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL` | Время сделки (ось партиционирования) |

*Индексы и политики:*
* Составной индекс: `idx_market_trades_symbol_time (exchange, symbol, trade_time DESC)`.
* Чанкирование: интервал суточный (`chunk_time_interval => INTERVAL '1 day'`).
* Сжатие: включено колоночное сжатие чанков старше 1 дня (`compress_segmentby = 'exchange, symbol'`, `compress_orderby = 'trade_time DESC'`).

---

## 3. Спецификация топика Apache Kafka (`market.raw`)

* **Назначение:** Буферизация и передача потока сырых сделок от сетевого продюсера `control-plane` к воркеру сохранения `data-ingestor`.
* **Формат ключа (`Record Key`):**
  * Тип: `String`.
  * Формат: `EXCHANGE:TRADE:TICKER` (например, `MOEX:TRADE:SBER`, `SPB:TRADE:AAPL`).
  * Сериализатор: `org.apache.kafka.common.serialization.StringSerializer`.
* **Формат значения (`Record Value`):**
  * Тип: `byte[]`.
  * Формат: бинарный массив байт скомпилированного Protobuf-сообщения `ru.tinkoff.piapi.contract.v1.Trade` (`trade.toByteArray()`).
  * Сериализатор: `org.apache.kafka.common.serialization.ByteArraySerializer`.
* **Конфигурация продюсера:**
  * Сжатие: `zstd`.
  * Подтверждение: `acks=all`.
  * Батчинг: `batch-size=65536`, `linger.ms=5`.
