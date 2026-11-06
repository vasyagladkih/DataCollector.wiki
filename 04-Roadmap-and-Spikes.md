# 04. План реализации и Spikes (Roadmap)

> **Версия:** 2.0  
> **Статус:** Утверждено

---

## 1. Дорожная карта и архитектурные этапы (Milestones)

Разработка сервиса DataCollector разбита на последовательные инженерные этапы с фиксацией промежуточных результатов:

### Milestone 1: Ядро управления подписками `control-plane`
* **Статус:** **Завершено**
* **Реализованный объем:**
  * Переход с сырого WebSocket-протокола KuCoin на официальный gRPC SDK Т-Банка (`ru.ttech.piapi:invest-java`).
  * Реализация `DataCollectorMarketDataStreamManager` с поддержкой `SmartLifecycle` (старт воркеров очередей тиков и корректный `shutdown()` каналов).
  * Механизм учета ссылок (Reference Counting): дедупликация физических стримов на бирже и атомарный PostgreSQL UPSERT (`ref_count + 1`).
  * Реализация декремента ссылок при `DELETE /api/v1/subscriptions/{id}` с физической отпиской от стрима биржи только при достижении `ref_count == 0`.
  * Четырехпозиционная стейт-машина (`CONNECTING`, `ACTIVE`, `TERMINATED`, `FAILED`) с защитой от перезаписи статуса отмененных задач.
  * Пакетный Crash Recovery при старте приложения (`SubscriptionRecoveryListener`) с фильтрацией брошенных подписок (`ref_count > 0`).
  * Закрытие и аннулирование устаревших задач KuCoin (#21, #22).

---

### Milestone 2: Тестирование и надежность транзакций
* **Статус:** **В работе (Задача #20)**
* **Целевой объем:**
  * Разработка срезовых тестов `SubscriptionController` на базе MockMvc: валидация DTO, проверка HTTP-статусов (`201`, `200`, `400`, `404`, `409`).
  * Верификация изоляции транзакций в `SubscriptionService`: сетевые вызовы к бирже выполняются строго вне транзакций базы данных.
  * Тестирование обработчика ошибок `GlobalExceptionHandler` при бизнес-сбоях (`SubscriptionNotFoundException`, `SymbolNotFoundException`, `IllegalSubscriptionStateException`).

---

### Milestone 3: Потоковая передача сырых фреймов в Apache Kafka
* **Статус:** **В работе (Задача #23)**
* **Целевой объем:**
  * Интеграция `KafkaProducer` в модуль `control-plane`.
  * Неблокирующая отправка сырых фреймов из коллбэка `tradeListener` напрямую в кольцевой буфер продюсера.
  * Конфигурация продюсера: топик назначения `market.raw`, компрессия сообщений `zstd`, подтверждение `acks=all`, включенная идемпотентность.
  * Маршрутизация партиционирования по составному ключу `EXCHANGE:CHANNEL:SYMBOL`.

---

### Milestone 4: Устранение дефекта многопоточности воркера SDK
* **Статус:** **В очереди (Дефект #25)**
* **Целевой объем:**
  * Исправление дефекта потокобезопасности [Issue #25](https://github.com/vasyagladkih/DataCollector/issues/25).
  * Устранение риска `ConcurrentModificationException` в воркере `MarketDataStreamManager` при динамическом добавлении слушателей `context.getOnTradeListeners()` во время активной вычитки тиковых очередей.
  * Разработка воспроизводящего многопоточного теста и верификация исправления.

---

### Milestone 5: Консервация данных и файловое хранилище (`market-processor`)
* **Статус:** **Запланировано**
* **Целевой объем:**
  * Полный вывод из эксплуатации и удаление устаревшего модуля `data-ingestor` (legacy WebSocket KuCoin).
  * Разработка консьюмера топика `market.raw`.
  * Однократный потоковый парсинг JSON в Java Record `CanonicalTrade` исключительно средствами Jackson 3.
  * Изоляция невалидного JSON в Dead Letter Topic `market.raw.dlt`.
  * Двухфазная запись Parquet-файлов с ротацией по объему (50 000 строк) или времени (1 час UTC).
  * Атомарная загрузка датасетов в S3 (MinIO) через AWS Java SDK и коммит оффсетов Kafka.

---

### Milestone 6: Gap Detection и наблюдаемость
* **Статус:** **Запланировано**
* **Целевой объем:**
  * Реализация алгоритма контроля непрерывности номеров сделок (`sequence`).
  * Экспорт бизнес- и технических метрик в формате Prometheus через Spring Boot Actuator (`/actuator/prometheus`).

---

## 2. Матрица задач проекта (GitHub Issues Mapping)

| Номер | Модуль | Тип | Название задачи | Текущий статус |
|---|---|---|---|---|
| **#21** | control-plane | TASK | KuCoin Bullet API Client и WebSocket Handshake с Heartbeat | **Закрыта** (аннулирована из-за перехода на gRPC SDK) |
| **#22** | control-plane | TASK | Connection Pool и мультиплексирование подписок | **Закрыта** (покрыта `DataCollectorMarketDataStreamManager` и Reference Counting) |
| **#20** | control-plane | TASK | Тестовое покрытие REST API и транзакций подписок | **В работе** |
| **#23** | control-plane | TASK | Kafka Raw Producer (`market.raw`) | **В работе** |
| **#25** | control-plane | BUG | Потенциальный `ConcurrentModificationException` в воркере `MarketDataStreamManager` | **Открыт** (ожидает личной верификации) |

---

## 3. Критерии готовности (Definition of Done — DoD)

Каждая задача считается завершенной только при удовлетворении следующим обязательным инженерным критериям:

1. **Jackson Version Lock (STRICT):**
   * Запрещено использование классов Jackson 2 Databind (`com.fasterxml.jackson.databind.*`).
   * Вся сериализация/десериализация строится исключительно на Jackson 3 (`tools.jackson.databind.*`).
2. **Верификация качества кода:**
   * Проект успешно собирается и проходит полный сквозной чек:  
     `./gradlew check` (компиляция javac + Error Prone, Checkstyle, PMD, SpotBugs, JUnit-тесты).
3. **Безопасность потоков и транзакций:**
   * Сетевые вызовы ввода-вывода (gRPC, HTTP, Kafka) категорически изолированы от транзакций базы данных (`@Transactional`).
   * Отсутствуют блокировки Carrier Threads в виртуальных потоках (Thread Pinning); использование `ReentrantLock` вместо мониторов `synchronized`.
4. **Синхронизация документации:**
   * Архитектурные решения, изменения схем таблиц, контрактов API и Kafka отражены в репозитории GitHub Wiki.
