# 04. План реализации и Spikes (Roadmap)

> **Версия:** 3.0  
> **Статус:** Утверждено

---

## 1. Дорожная карта и архитектурные этапы (Milestones)

### Milestone 1: Ядро управления подписками `control-plane`
* **Статус:** **Завершено**
* **Реализованный объем:**
  * Переход с WebSocket KuCoin на официальный gRPC SDK Т-Банка (`ru.tinkoff.piapi:java-sdk-spring-boot-starter`).
  * Реализация `DataCollectorMarketDataStreamManager` с поддержкой `SmartLifecycle`.
  * Механизм учета ссылок (Reference Counting) и атомарный PostgreSQL UPSERT.
  * Пакетный Crash Recovery при старте приложения (`SubscriptionRecoveryListener`).

---

### Milestone 2: Комплексное тестирование и перевод ID на Long (Задача #20)
* **Статус:** **Завершено**
* **Реализованный объем:**
  * Перевод первичного ключа таблицы `subscriptions` с UUID на `BIGINT GENERATED ALWAYS AS IDENTITY`.
  * Интеграционные тесты с реальной БД PostgreSQL через Testcontainers (`SubscriptionRepositoryIT`).
  * Срезовые тесты `SubscriptionController` на базе MockMvc: валидация DTO, проверка HTTP-статусов (`201`, `200`, `400`, `404`).
  * 100% прохождение модульных тестов хранилища и доменных сервисов.

---

### Milestone 3: Потоковая передача сырых фреймов в Apache Kafka (Задача #23)
* **Статус:** **Завершено**
* **Реализованный объем:**
  * Интеграция неблокирующего продюсера `KafkaDataProducerService` (`KafkaTemplate<String, byte[]>`).
  * Конфигурация продюсера: топик `market.raw`, компрессия `zstd`, `acks=all`, `linger.ms=5`.
  * Маршрутизация партиционирования по составному ключу `EXCHANGE:TRADE:TICKER` с кэшированием `partitionKeyCache`.
  * Передача бинарных байт Protobuf `trade.toByteArray()`.

---

### Milestone 4: Синхронизация каталога T-Invest и устранение дефектов (Дефект #25)
* **Статус:** **Завершено**
* **Реализованный объем:**
  * Реализация кэша инструментов в PostgreSQL (таблица `instruments`) и сервиса `TinvestService`.
  * Автоматический резолв пользовательских тикеров (например, `SBER`) в `instrument_uid`.
  * Потокобезопасная синхронизация слушателей тиков при динамическом добавлении инструментов в активный gRPC-стрим.

---

### Milestone 5: Хранилище TimescaleDB и батчевый воркер `data-ingestor`
* **Статус:** **Завершено**
* **Реализованный объем:**
  * Централизация версий зависимостей в Gradle Version Catalog (`gradle/libs.versions.toml`).
  * Транзитивный экспорт Protobuf-схем T-Invest SDK через `api libs.tinkoff.sdk.contract` в модуле `:common`.
  * Замена стандартного PostgreSQL на образ `timescale/timescaledb-ha:pg16` в `docker-compose.yml`.
  * Flyway-миграция создания гипертаблицы `market_trades` с суточным партиционированием и колоночным сжатием чанков старше 1 дня.
  * Разработка батчевого воркера `TradeBatchConsumer` (`@KafkaListener(batch = "true")`) и репозитория `MarketTradeRepository` (`JdbcTemplate.batchUpdate`).
  * Изоляция миграций Flyway (`flyway_schema_history_cp` и `flyway_schema_history_di`) с безопасным baseline.
  * Верификация сквозного потока в Docker: успешный прием тиков и запись в TimescaleDB.

---

## 2. Планируемые исследовательские задачи (Spikes)

* **Spike-1: Непрерывные агрегаты свечей (Continuous Aggregates):**
  Исследование целесообразности создания материализованных представлений TimescaleDB (`candles_1m`, `candles_1h`) для генерации минутных/часовых свечей на лету без нагрузки на аналитические сервисы.
* **Spike-2: Мониторинг и метрики (Prometheus + Grafana):**
  Экспорт метрик скорости вставки (тиков/сек), размера батча и Consumer Lag в Prometheus с визуализацией в Grafana.
* **Spike-3: Архивация исторических данных (Cold Storage S3/Parquet):**
  Автоматическая выгрузка сжатых чанков старше 30-90 дней из TimescaleDB в долговременное объектное хранилище S3 в формате Parquet.
