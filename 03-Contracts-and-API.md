# 03. Контракты данных и API (Contracts & API)

> **Версия:** 1.1  
> **Статус:** Утверждено

---

## 1. Спецификация REST API (`market-gateway`)

Управление сбором осуществляется через HTTP REST API в формате JSON.  
Интерактивная документация доступна по адресу `http://localhost:8080/swagger-ui.html`.

### 1.1. Создание подписки: `POST /api/v1/subscriptions`
Регистрирует запрос на сбор рыночных данных. Выполняет синхронную предвалидацию инструмента через REST API биржи.  
**Идемпотентность:** Повторный вызов для уже активного потока возвращает `200 OK` с существующей записью, не создавая дублирующих соединений.

* **Тело запроса (`Request Body`):**
  ```json
  {
    "exchange": "KUCOIN",
    "action": "TRADE",
    "symbol": "BTC-USDT"
  }
  ```

* **Успешный ответ (`201 Created` / `200 OK`):**
  ```json
  {
    "id": "e4b2d1c0-1234-5678-abcd-000000000001",
    "exchange": "KUCOIN",
    "action": "TRADE",
    "symbol": "BTC-USDT",
    "status": "ACTIVE",
    "errorMessage": null,
    "createdAt": "2026-11-02T12:00:00Z",
    "updatedAt": "2026-11-02T12:00:00Z"
  }
  ```

* **Ошибка предвалидации биржи (`400 Bad Request`):**
  *(Инструмент отсутствует на бирже)*
  ```json
  {
    "timestamp": "2026-11-02T12:00:00Z",
    "status": 400,
    "error": "BAD_REQUEST",
    "message": "Symbol 'UNKNOWN-TOKEN' not found on exchange KUCOIN"
  }
  ```

---

### 1.2. Просмотр списка подписок: `GET /api/v1/subscriptions`
Возвращает список всех подписок системы с поддержкой фильтрации.

* **Параметры строки запроса (`Query Params`):**
  * `exchange` *(optional, string)* — фильтр по коду биржи (`KUCOIN`).
  * `action` *(optional, string)* — фильтр по типу потока (`TRADE`).
  * `status` *(optional, string)* — фильтр по статусу (`ACTIVE`, `RECONNECTING`, `STOPPED`, `FAILED`).

* **Успешный ответ (`200 OK`):**
  ```json
  [
    {
      "id": "e4b2d1c0-1234-5678-abcd-000000000001",
      "exchange": "KUCOIN",
      "action": "TRADE",
      "symbol": "BTC-USDT",
      "status": "ACTIVE",
      "errorMessage": null,
      "createdAt": "2026-11-02T12:00:00Z",
      "updatedAt": "2026-11-02T12:00:00Z"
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
    "exchange": "KUCOIN",
    "action": "TRADE",
    "symbol": "BTC-USDT",
    "status": "FAILED",
    "errorMessage": "WebSocket heartbeat timeout after 10000ms",
    "createdAt": "2026-11-02T12:00:00Z",
    "updatedAt": "2026-11-02T12:15:30Z"
  }
  ```
* **Ошибка (`404 Not Found`):** Подписка с указанным `id` не существует.

---

### 1.4. Перезапуск упавшей подписки: `POST /api/v1/subscriptions/{id}/restart`
Сбрасывает состояние ошибки, переводит задачу из статуса `FAILED` в `ACTIVE` и повторно инициирует подключение.

* **Успешный ответ (`200 OK`):**
  ```json
  {
    "id": "e4b2d1c0-1234-5678-abcd-000000000001",
    "exchange": "KUCOIN",
    "action": "TRADE",
    "symbol": "BTC-USDT",
    "status": "ACTIVE",
    "errorMessage": null,
    "updatedAt": "2026-11-02T12:20:00Z"
  }
  ```
* **Ошибка (`400 Bad Request`):** Подписка не находится в статусе `FAILED`.

---

### 1.5. Отмена подписки: `DELETE /api/v1/subscriptions/{id}`
Останавливает сбор данных по инструменту, освобождает слот в пуле сокетов и переводит задачу в статус `STOPPED`.

* **Успешный ответ (`204 No Content`):** Подписка успешно остановлена.
* **Ошибка (`404 Not Found`):** Подписка не найдена.

---

### 1.6. Каталог доступных датасетов: `GET /api/v1/datasets`
Отдает ML-исследователям метаданные о готовых Parquet-файлах в S3-хранилище.

* **Успешный ответ (`200 OK`):**
  ```json
  [
    {
      "exchange": "KUCOIN",
      "action": "TRADE",
      "symbol": "BTC-USDT",
      "startDate": "2026-10-01",
      "endDate": "2026-11-01",
      "totalFiles": 744,
      "totalSizeBytes": 3845019200
    }
  ]
  ```

---

## 2. Схема базы данных PostgreSQL (DDL)

База данных используется как Single Source of Truth (SSOT) для хранения жизненного цикла подписок.

```sql
-- Таблица подписок (управление физическими потоками сбора)
CREATE TABLE IF NOT EXISTS subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    exchange VARCHAR(32) NOT NULL,
    action VARCHAR(32) NOT NULL DEFAULT 'TRADE',
    symbol VARCHAR(32) NOT NULL,
    status VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    error_message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT uq_subscriptions_stream UNIQUE (exchange, action, symbol),
    CONSTRAINT chk_subscriptions_status CHECK (status IN ('ACTIVE', 'RECONNECTING', 'STOPPED', 'FAILED'))
);

-- Индексы для оптимизации выборок
CREATE INDEX IF NOT EXISTS idx_subscriptions_status ON subscriptions(status);
CREATE INDEX IF NOT EXISTS idx_subscriptions_stream ON subscriptions(exchange, action, symbol);
```

---

## 3. Доменные перечисления и модель данных (Java 21)

### 3.1. Стратегия типизации: Enum vs String
* **`Enum` в Java:** Используется для всех замкнутых фиксированных наборов значений (`ExchangeCode`, `MarketAction`, `SubscriptionStatus`, `TradeSide`). Обеспечивает строгий контроль компилятора, автодополнение, type-safety в switch-case и автоматическую валидацию входных параметров Spring MVC.
* **`VARCHAR` в БД:** В PostgreSQL значения хранятся как строки (`VARCHAR(32)`), что предотвращает блокировки DDL при добавлении новых бирж и действий без необходимости менять системные типы Postgres (`ALTER TYPE`).
* **`String` для динамических данных:** Имя торговой пары (`symbol`, например, `"BTC-USDT"`) всегда передается строкой, так как список инструментов динамически меняется на биржах.

### 3.2. Доменные перечисления (Enums)

```java
package ru.datacollector.common.model;

public enum ExchangeCode {
    KUCOIN
}

public enum MarketAction {
    TRADE,
    ORDERBOOK,
    CANDLES
}

public enum SubscriptionStatus {
    ACTIVE,
    RECONNECTING,
    STOPPED,
    FAILED
}

public enum TradeSide {
    BUY,
    SELL,
    UNKNOWN
}
```

### 3.3. Каноническая модель сделки (Java Record)

```java
package ru.datacollector.common.model;

import java.math.BigDecimal;
import java.time.Instant;

public record CanonicalTrade(
    String exchange,        // Код биржи: "KUCOIN"
    String symbol,          // Торговый инструмент: "BTC-USDT"
    BigDecimal price,       // Точная цена сделки (исключает погрешности float/double)
    BigDecimal size,        // Точный объем сделки
    TradeSide side,         // Направление: BUY, SELL, UNKNOWN
    long sequence,          // Монотонный биржевой номер события
    String tradeId,         // Уникальный идентификатор сделки биржи
    Instant exchangeTime,   // Время совершения сделки на бирже (UTC)
    Instant receivedTime    // Время получения фрейма сетевым адаптером (UTC)
) {}
```

---

## 4. Спецификация контрактов Apache Kafka

### 4.1. Топик: `market.raw` (Сырые фреймы)
* **Назначение:** Буферизация необработанных JSON-ответов от WebSocket-шлюза.
* **Ключ сообщения (`Key`):** `String` в формате `EXCHANGE:ACTION:SYMBOL` (например, `KUCOIN:TRADE:BTC-USDT`, `KUCOIN:ORDERBOOK:BTC-USDT`).  
  *Инвариант:* Позволяет маршрутизировать тип потока без парсинга JSON и гарантирует строгую хронологическую очередность событий внутри одной партиции Kafka.
* **Значение (`Value`):** `byte[]` — исходный UTF-8 JSON-массив, полученный из сокета.
* **Заголовки (`Headers`):**
  * `X-Received-At`: `String` (Unix timestamp в миллисекундах).

---

### 4.2. Топик: `market.raw.dlt` (Dead Letter Topic)
* **Назначение:** Изоляция поврежденных фреймов, вызвавших ошибку десериализации (Poison Pills).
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
  └── exchange={EXCHANGE}/
      └── symbol={SYMBOL}/
          └── date={YYYY-MM-DD}/
              ├── part-00.parquet
              ├── part-01.parquet
              └── ...
```

### 5.2. Схема колонок и типы данных Parquet

| Имя колонки | Физический тип Parquet | Логический тип Parquet | Режим | Назначение |
|---|---|---|---|---|
| `trade_id` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | Идентификатор сделки биржи |
| `sequence` | `INT64` | `INT_64` | `REQUIRED` | Порядковый номер биржи |
| `exchange` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | Код биржи (`KUCOIN`) |
| `symbol` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | Инструмент (`BTC-USDT`) |
| `price` | `FIXED_LEN_BYTE_ARRAY(16)` | `DECIMAL(18, 8)` | `REQUIRED` | Цена исполнения сделки |
| `size` | `FIXED_LEN_BYTE_ARRAY(16)` | `DECIMAL(18, 8)` | `REQUIRED` | Объем исполненной сделки |
| `side` | `BYTE_ARRAY` | `STRING` (UTF-8) | `REQUIRED` | `BUY` или `SELL` |
| `exchange_time` | `INT64` | `TIMESTAMP(MICROS, UTC)` | `REQUIRED` | Время исполнения на бирже |
| `received_time` | `INT64` | `TIMESTAMP(MICROS, UTC)` | `REQUIRED` | Время фиксации шлюзом |

* **Алгоритм компрессии:** `ZSTD` (Zstandard, уровень компрессии 3).
* **Словарь метаданных:** Включение Parquet Dictionary Encoding для колонок `exchange`, `symbol`, `side` для минимизации размера файлов.
