# 03. Контракты данных и API (Contracts & API)

> **Версия:** 2.0  
> **Статус:** Утверждено

---

## 1. Спецификация REST API (`control-plane`)

Управление сбором рыночных данных осуществляется через HTTP REST API в формате JSON.  
Интерактивная документация OpenAPI доступна по адресу `http://localhost:8080/swagger-ui.html`.

### 1.1. Создание подписки: `POST /api/v1/subscriptions`
Регистрирует запрос на сбор рыночных данных. Выполняет синхронную предвалидацию инструмента через сервисы справочников биржи.  
**Механизм Reference Counting:**
* Если задача для тройки `(exchange, channel, symbol)` вызывается впервые, она создается в статусе `CONNECTING` со значением `ref_count = 1`, возвращается статус `201 Created` и открывается сетевой gRPC-стрим на биржу.
* При повторных вызовах создания для уже активного потока gRPC-запрос на биржу не дублируется. Сервис атомарно увеличивает счетчик `ref_count` на единицу и возвращает существующую запись со статусом `200 OK`.

* **Тело запроса (`Request Body`):**
  ```json
  {
    "exchange": "MOEX",
    "channel": "TRADE",
    "symbol": "BBG004730N88"
  }
  ```

* **Успешный ответ (`201 Created` / `200 OK`):**
  ```json
  {
    "id": "e4b2d1c0-1234-5678-abcd-000000000001",
    "exchange": "MOEX",
    "channel": "TRADE",
    "symbol": "BBG004730N88",
    "status": "CONNECTING",
    "errorMessage": null,
    "createdAt": "2026-11-07T12:00:00Z",
    "updatedAt": "2026-11-07T12:00:00Z"
  }
  ```

* **Ошибка валидации инструмента (`400 Bad Request`):**
  *(Инструмент отсутствует или не поддерживается биржей)*
  ```json
  {
    "timestamp": "2026-11-07T12:00:00Z",
    "status": 400,
    "error": "BAD_REQUEST",
    "message": "Symbol 'UNKNOWN_TICKER' not found on exchange MOEX"
  }
  ```

---

### 1.2. Просмотр списка подписок: `GET /api/v1/subscriptions`
Возвращает список всех зарегистрированных задач с поддержкой фильтрации.

* **Параметры строки запроса (`Query Params`):**
  * `exchange` *(optional, string)* — фильтр по коду биржи (`MOEX`).
  * `channel` *(optional, string)* — фильтр по типу потока (`TRADE`).
  * `status` *(optional, string)* — фильтр по статусу (`CONNECTING`, `ACTIVE`, `TERMINATED`, `FAILED`).

* **Успешный ответ (`200 OK`):**
  ```json
  [
    {
      "id": "e4b2d1c0-1234-5678-abcd-000000000001",
      "exchange": "MOEX",
      "channel": "TRADE",
      "symbol": "BBG004730N88",
      "status": "ACTIVE",
      "errorMessage": null,
      "createdAt": "2026-11-07T12:00:00Z",
      "updatedAt": "2026-11-07T12:00:02Z"
    }
  ]
  ```

---

### 1.3. Детальный статус подписки: `GET /api/v1/subscriptions/{id}`
Возвращает подробную информацию о конкретной задаче сбора по ее идентификатору.

* **Успешный ответ (`200 OK`):**
  ```json
  {
    "id": "e4b2d1c0-1234-5678-abcd-000000000001",
    "exchange": "MOEX",
    "channel": "TRADE",
    "symbol": "BBG004730N88",
    "status": "FAILED",
    "errorMessage": "gRPC stream channel UNAVAILABLE: connection refused",
    "createdAt": "2026-11-07T12:00:00Z",
    "updatedAt": "2026-11-07T12:15:30Z"
  }
  ```
* **Ошибка (`404 Not Found`):** Подписка с указанным `id` не существует.

---

### 1.4. Перезапуск упавшей подписки: `POST /api/v1/subscriptions/{id}/restart`
Сбрасывает состояние ошибки, переводит задачу из статуса `FAILED` в `CONNECTING` и повторно инициирует gRPC-подключение к бирже.  
**Инвариант:** Перезапуск разрешен **строго для подписок в статусе `FAILED`**.

* **Успешный ответ (`200 OK`):**
  ```json
  {
    "id": "e4b2d1c0-1234-5678-abcd-000000000001",
    "exchange": "MOEX",
    "channel": "TRADE",
    "symbol": "BBG004730N88",
    "status": "CONNECTING",
    "errorMessage": null,
    "updatedAt": "2026-11-07T12:20:00Z"
  }
  ```
* **Ошибка (`400 Bad Request`):** Подписка находится в статусе, отличном от `FAILED`.

---

### 1.5. Отмена подписки: `DELETE /api/v1/subscriptions/{id}`
Уменьшает счетчик потребителей `ref_count` на единицу.  
**Поведение:**
* Если `ref_count > 1`: счетчик уменьшается, подписка остается активной, сетевой стрим к бирже не разрывается.
* Если `ref_count == 1`: счетчик обнуляется (`ref_count = 0`), инструмент отписывается от стрима на бирже, а статус подписки переводится в терминальное состояние `TERMINATED`.

* **Успешный ответ (`200 OK`):**
  ```json
  {
    "id": "e4b2d1c0-1234-5678-abcd-000000000001",
    "exchange": "MOEX",
    "channel": "TRADE",
    "symbol": "BBG004730N88",
    "status": "TERMINATED",
    "errorMessage": null,
    "updatedAt": "2026-11-07T12:25:00Z"
  }
  ```
* **Ошибка (`400 Bad Request` / `409 Conflict`):** Подписка уже завершена (`status == TERMINATED` или `ref_count <= 0`).

---

### 1.6. Каталог доступных датасетов: `GET /api/v1/datasets`
Возвращает метаданные о готовых Parquet-файлах, сохраненных в S3-хранилище.

* **Успешный ответ (`200 OK`):**
  ```json
  [
    {
      "exchange": "MOEX",
      "channel": "TRADE",
      "symbol": "BBG004730N88",
      "startDate": "2026-11-01",
      "endDate": "2026-11-07",
      "totalFiles": 168,
      "totalSizeBytes": 894501920
    }
  ]
  ```

---

## 2. Схема базы данных PostgreSQL (DDL)

База данных выступает в роли Single Source of Truth (SSOT) для хранения жизненного цикла и счетчиков подписок.

```sql
-- Таблица подписок (управление физическими потоками сбора)
CREATE TABLE IF NOT EXISTS subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    exchange VARCHAR(32) NOT NULL,
    channel VARCHAR(32) NOT NULL,
    symbol VARCHAR(64) NOT NULL,
    status VARCHAR(32) NOT NULL,
    error_message TEXT,
    ref_count INT NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT uq_subscriptions_stream UNIQUE (exchange, channel, symbol),
    CONSTRAINT chk_subscriptions_status CHECK (status IN ('CONNECTING', 'ACTIVE', 'TERMINATED', 'FAILED'))
);
```

### Атомарный UPSERT с инкрементом счетчика ссылок:

```sql
INSERT INTO subscriptions (
    id, exchange, channel, symbol, status, error_message, ref_count, created_at, updated_at
) VALUES (
    gen_random_uuid(), :exchange, :channel, :symbol, 'CONNECTING', NULL, 1, NOW(), NOW()
)
ON CONFLICT (exchange, channel, symbol)
DO UPDATE SET
    ref_count = subscriptions.ref_count + 1,
    status = CASE
        WHEN subscriptions.ref_count = 0 OR subscriptions.status = 'TERMINATED' THEN 'CONNECTING'
        ELSE subscriptions.status
    END,
    error_message = CASE
        WHEN subscriptions.ref_count = 0 OR subscriptions.status = 'TERMINATED' THEN NULL
        ELSE subscriptions.error_message
    END,
    updated_at = NOW()
RETURNING *;
```

---

## 3. Каноническая модель сделки (Java Record)

Единая доменная сущность нормализованной сделки в модуле `common`:

```java
package ru.datacollector.common.model;

import java.math.BigDecimal;
import java.time.Instant;

public record CanonicalTrade(
    String exchange,        // Код биржи: "MOEX"
    String symbol,          // Торговый инструмент / UID: "BBG004730N88"
    BigDecimal price,       // Точная цена сделки (исключает погрешности float/double)
    BigDecimal size,        // Точный объем сделки
    TradeSide side,         // Направление: BUY, SELL, UNKNOWN
    long sequence,          // Монотонный биржевой номер события
    String tradeId,         // Уникальный идентификатор сделки биржи
    Instant exchangeTime,   // Время совершения сделки на бирже (UTC)
    Instant receivedTime    // Время фиксации шлюзом (UTC)
) {}
```

---

## 4. Спецификация контрактов Apache Kafka

### 4.1. Топик: `market.raw` (Сырые фреймы)
* **Назначение:** Буферизация необработанных данных от gRPC-шлюза.
* **Ключ сообщения (`Key`):** `String` в формате `EXCHANGE:CHANNEL:SYMBOL` (например, `MOEX:TRADE:BBG004730N88`).  
  *Инвариант:* Гарантирует сохранение строгой хронологической очередности тиков внутри одной партиции Kafka для каждого торгового инструмента.
* **Значение (`Value`):** `byte[]` — исходный массив байт/JSON полученного биржевого фрейма.
* **Заголовки (`Headers`):**
  * `X-Received-At`: `String` (Unix timestamp в миллисекундах).

---

### 4.2. Топик: `market.raw.dlt` (Dead Letter Topic)
* **Назначение:** Изоляция поврежденных сообщений, вызвавших ошибку парсинга Jackson 3 (Poison Pills).
* **Ключ сообщения (`Key`):** Исходный ключ из `market.raw`.
* **Значение (`Value`):** Исходный поврежденный байтовый массив.
* **Заголовки (`Headers`):**
  * `X-Error-Class`: имя исключения (например, `tools.jackson.core.JsonParseException`).
  * `X-Error-Message`: текст ошибки парсера.
  * `X-Failed-At`: временная метка сбоя.

---

## 5. Спецификация колоночного хранилища Apache Parquet

### 5.1. Иерархия размещения файлов (Hive-Partitioning)
```text
s3://market-data/trades/
  \-- exchange={EXCHANGE}/
      \-- symbol={SYMBOL}/
          \-- date={YYYY-MM-DD}/
              |-- part-00.parquet
              |-- part-01.parquet
              \-- ...
```

### 5.2. Схема колонок и типы данных Parquet

| Имя колонки | Физический тип Parquet | Логический тип Parquet | Режим | Назначение |
|---|---|---|---|---|
| `trade_id` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | Идентификатор сделки биржи |
| `sequence` | `INT64` | `INT_64` | `REQUIRED` | Порядковый биржевой номер |
| `exchange` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | Код биржи (`MOEX`) |
| `symbol` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | Инструмент (`BBG004730N88`) |
| `price` | `FIXED_LEN_BYTE_ARRAY(16)` | `DECIMAL(18, 8)` | `REQUIRED` | Цена исполнения сделки |
| `size` | `FIXED_LEN_BYTE_ARRAY(16)` | `DECIMAL(18, 8)` | `REQUIRED` | Объем исполненной сделки |
| `side` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | `BUY` или `SELL` |
| `exchange_time` | `INT64` | `TIMESTAMP(MICROS, UTC)` | `REQUIRED` | Время исполнения на бирже |
| `received_time` | `INT64` | `TIMESTAMP(MICROS, UTC)` | `REQUIRED` | Время фиксации шлюзом |

* **Алгоритм компрессии:** `ZSTD` (Zstandard, уровень компрессии 3).
* **Словарь метаданных:** Parquet Dictionary Encoding для колонок `exchange`, `symbol`, `side`.
