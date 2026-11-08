# DataCollector Wiki

**DataCollector** — высоконадежная модульная ETL-платформа потокового сбора, валидации и сохранения рыночных данных (Market Data: сделки, котировки) фондового рынка (Московская биржа MOEX, СПБ Биржа SPB через T-Invest API) в базу данных временных рядов TimescaleDB через брокер сообщений Apache Kafka.

---

## Архитектура системы и модули

Система построена по сервисной конвейерной модели с разделением контуров управления и сохранения:

* **`control-plane` (`CP`):** Сервис управления жизненным циклом подписок (REST API `/api/v1/subscriptions`), сетевой шлюз к биржевому gRPC API (`DataCollectorMarketDataStreamManager`), автоматический резолв тикеров в `instrument_uid`, ведение реестра подписок в PostgreSQL с механизмом учета ссылок (Reference Counting) и потоковая публикация сырых Protobuf-сделок в Apache Kafka (`market.raw`).
* **`common` (`CO`):** Библиотека общих контрактов данных, спецификация OpenAPI и транзитивный экспорт скомпилированных Protobuf-схем T-Invest SDK (`Trade`, `Quotation`).
* **`data-ingestor` (`DI`):** Легковесный воркер сохранения данных. Осуществляет батчевую вычитку топика `market.raw` (`@KafkaListener(batch = "true")`), десериализацию Protobuf и пакетную вставку (`JdbcTemplate.batchUpdate`) в гипертаблицу TimescaleDB (`market_trades`).

---

## Оглавление документации

1. **[01. Требования к системе](01-Requirements)**  
   Бизнес-цели, потребители, границы системы (In-Scope / Out-of-Scope), функциональные требования (Reference Counting, State Machine) и нефункциональные требования (NFR).
2. **[02. Системный дизайн](02-System-Design)**  
   Компонентная архитектура, интеграция с gRPC SDK Т-Банка, потоковая модель Kafka, батчевый консьюминг и архитектура TimescaleDB (гипертаблицы, чанкирование, сжатие).
3. **[03. Контракты данных и API](03-Contracts-and-API)**  
   Спецификация REST API, схема таблиц PostgreSQL/TimescaleDB (`subscriptions`, `instruments`, `market_trades`), структура сообщений топика Apache Kafka `market.raw`.
4. **[04. План реализации и Spikes](04-Roadmap-and-Spikes)**  
   Дорожная карта проекта, статус закрытых этапов (Milestones), критерии готовности (DoD) и дальнейшие планы.
