# RDMP — Architecture Status

Сводная таблица соответствия текущей реализации (`AS-IS`) согласованной целевой архитектуре (`TO-BE`).

- **Дата аудита:** 2026-12-05.
- **Корень кода:** `C:\Users\Jaconda\IdeaProjects\docsinbox-user-service\rdmp` (внешний по отношению к этому репозиторию документации).
- **Источники:** код, `docker-compose.yml`, `infra/**`, Liquibase changesets, `application.yml`, `docs/docsinbox/system-design.md`, `docs/docsinbox/business-processes.md`.
- **Что означает статус:** наличие и полнота реализации, а не результат последнего запуска тестов. Уровень проверки указан в колонке «Примечания».

## Статусы

| Статус | Значение |
|---|---|
| **Implemented** | Компонент существует и выполняет заявленную функцию в объёме AS-IS. |
| **Partially Implemented** | Компонент существует, но покрывает только часть целевой ответственности или данных. |
| **Mock** | Компонент или адаптер является осознанной заглушкой; поведение ограничено и задокументировано. |
| **Planned** | В целевой архитектуре есть, в коде отсутствует; решение принято, реализация не начата. |
| **Not Verified** | Код присутствует, но в рамках этого аудита поведение не проверялось запуском. |
| **Not Implemented** | В коде отсутствует и в ближайшем объёме не заявлено; либо сознательно не реализуется. |

## 1. Runtime-сервисы и их соответствие целевым 16

| Компонент | AS-IS | TO-BE | Evidence | Примечания |
|---|---|---|---|---|
| `api-gateway` | **Implemented** | `api-gateway`: единая точка входа, JWT, rate limit, circuit breaker, correlation id | `services/api-gateway/**`, `application.yml`, `GatewaySecurityConfig.java`, `CorrelationIdGlobalFilter.java` | 18 маршрутов `/api/v1/**`; Redis rate limit только на `/api/v1/auth/**`; Resilience4j CB на `document`, `inventory`, `analytics`; JWT HS256, без JWKS. |
| `tenant-service` | **Partially Implemented** — функции разнесены между `auth-service` и `restaurant-service` | Пользователи, организации, членство, роли, юрлица, точки, настройки, сертификаты | `services/auth-service/**`, `services/restaurant-service/**` | Нет `membership`, `credential`, `certificate`, `switch-org`; роль хранится в `user_role`. |
| `catalog-service` | **Partially Implemented** — `product-service` | Товары, единицы, штрихкоды, алиасы поставщика, внешние маппинги | `services/product-service/**` | Есть `product`, `product_category`, `product_barcode`, `product_marking`, `product_external_mapping`; нет `unit` и `supplier_alias` как отдельных сущностей. |
| `procurement-service` | **Partially Implemented** — `supplier-service` | Поставщики, договоры, прайс-листы, корзина, заказы, сверка, отклонения цен | `services/supplier-service/**` | Есть поставщики, контакты, договоры, привязка к ресторанам, цены; нет корзины, заказов, сверки и отклонений. |
| `document-service` | **Implemented** (ядро) | Агрегат документа, позиции, файлы, связи, жизненный цикл, read model | `services/document-service/**`, `001-init.sql`, `DocumentService.java`, `DocumentStatus.java` | 10 статусов вместо 5; файл в `document_file.content BYTEA`; нет `document_link`, `document_type`, `document_intake_link`, `document_operation_view`. |
| `intake-service` | **Partially Implemented** — `parser-ocr-service` + `edo-connection-service` | Подключения ЭДО, приём, разбор XML/PDF, OCR, исходящая отправка | `services/parser-ocr-service/**`, `services/edo-connection-service/**` | Разбор и polling ЭДО разнесены по двум сервисам; нет `intake_message`, `ocr_job`, `outbound_message`; OCR — заглушка. |
| `matching-service` | **Partially Implemented** | Сопоставление, скоринг, ручные решения, обучение алиасов | `services/matching-service/**`, `MatchingEngine.java`, `MatchingService.java` | Скоринг по штрихкоду/артикулу/наименованию, пороги 0.90 / 0.60; нет обучения алиасов и `match_candidate` как таблицы. |
| `inventory-service` | **Partially Implemented** | Склады, остатки, приход, списание, перемещение, инвентаризация, предусловия приёмки | `services/inventory-service/**`, `InventoryService.java` | Есть приход и списание, `stock_balance`, `stock_operation`, `FOR UPDATE` и `ON CONFLICT`; нет перемещений, корректировок, инвентаризации и предусловий приёмки. |
| `integration-service` | **Partially Implemented** | Адаптеры iiko/r_keeper/1С, выгрузка документов, синхронизация каталога, остатков, продаж | `services/integration-service/**`, `PosClient.java`, `IntegrationService.java` | Один POS-адаптер (`/pos/v1/receipts`) и импорт продаж; нет отдельных коннекторов, `sync_cursor`, `sync_conflict`, синхронизации каталога и остатков. |
| `chz-service` | **Partially Implemented** | Коды маркировки, операции ЧЗ, партии, кеги, сверка | `services/chz-service/**`, `ChzRequestService.java`, `ChzOperationProcessor.java` | Только `INTRODUCTION` по строкам с кодами; нет `chz_code`, `chz_code_status`, `chz_reconciliation`, кегов. |
| `egais-service` | **Partially Implemented** | Приёмка алкоголя, бутылки, вскрытие, порции, списания, декларации | `services/egais-service/**`, `EgaisRequestService.java` | Только `RECEIPT`-запросы по алкогольным строкам; нет бутылок, порций, остатков и деклараций. |
| `mercury-service` | **Partially Implemented** — модуль `mercuriy-service` (опечатка сохранена) | ВСД: получение, связывание с поставкой, гашение, возвраты | `services/mercuriy-service/**`, `MercurySyncService.java` | Polling каждые 60 с и `mercury_vsd`; нет `vsd_line`, `vsd_link`, гашения и возвратов. |
| `etrn-service` | **Partially Implemented** | ЭТрН: XML, XSD, подпись, отправка, статусы, МЧД | `services/etrn-service/**`, `EtrnService.java`, `CryptoServiceClient.java` | Создание и ручная подпись через `crypto-service`; нет XSD-валидации, статусов оператора и МЧД. |
| `notification-service` | **Partially Implemented** (delivery — Mock) | Шаблоны, предпочтения, каналы, доставка, повторные попытки | `services/notification-service/**`, `NotificationService.java` | Доставка — запись в лог и строка `notification`; внешнего mail-gateway нет (осознанная заглушка). |
| `audit-service` | **Implemented** | Append-only аудит действий и бизнес-операций, поиск | `services/audit-service/**`, `AuditEventConsumer.java` | `audit.event` в AS-IS публикует только `document-service` через `AuditRecorder`; остальные сервисы аудит не пишут. |
| `analytics-service` | **Implemented** | Приём в inbox, пакетная загрузка в ClickHouse, отчёты, backfill | `services/analytics-service/**`, `AnalyticsBatchWorker.java`, `ClickHouseFactWriter.java`, `infra/clickhouse/*.sql` | Путь: Kafka → `analytics_inbox` → batch worker (2 потока, 1000 строк, 5 с) → ClickHouse `ReplacingMergeTree(version)`; отчёты с `FINAL`. Есть просмотр inbox и ручной retry строки (`POST /api/v1/analytics/inbox/{id}/retry`); отдельного backfill из ClickHouse или Kafka нет. |
| `mock-provider-service` | **Mock** | В целевой состав не входит | `services/mock-provider-service/**` | Эмулятор ЭДО, ЧЗ, ЕГАИС, Меркурия, ЭТрН, POS, OCR, crypto и OAuth; есть fault injection. Не продуктовый сервис, без БД. |

### AS-IS-сервисы, которых нет в целевом составе

| Компонент | AS-IS | TO-BE | Evidence | Примечания |
|---|---|---|---|---|
| `auth-service` | **Implemented** | Заменяется `tenant-service` | `services/auth-service/**` | Организации, пользователи, роли, login/refresh/logout, выпуск JWT HS256. |
| `restaurant-service` | **Partially Implemented** | Входит в `tenant-service` (юрлица, точки, настройки) | `services/restaurant-service/**` | `legal_entity`, `restaurant`, `restaurant_branch`, `restaurant_settings`. |
| `supplier-service` | **Partially Implemented** | Входит в `procurement-service` | `services/supplier-service/**` | Поставщики, контакты, договоры, цены. |
| `product-service` | **Partially Implemented** | Входит в `catalog-service` | `services/product-service/**` | Товары, категории, штрихкоды, маппинги, признаки маркировки. |
| `parser-ocr-service` | **Implemented** (OCR — Mock) | Входит в `intake-service` | `services/parser-ocr-service/**`, `OcrAdapter.java` | УПД XML и текстовый PDF разбираются реально; OCR возвращает пустой текст и документ уходит в `FAILED`. |
| `edo-connection-service` | **Implemented** | Входит в `intake-service` | `services/edo-connection-service/**`, `EdoImportService.java` | Polling каждые 30 с, circuit breaker, дедупликация через `(organization_id, source, external_id)`. |
| `crypto-service` | **Implemented** | Заменяется библиотекой `rdmp-signing` | `services/crypto-service/**` | Подпись/проверка через mock-провайдера, `signature_record`; синхронный `/internal/crypto/sign`. |

## 2. Библиотеки и Maven-модули

| Компонент | AS-IS | TO-BE | Evidence | Примечания |
|---|---|---|---|---|
| `rdmp-common` | **Implemented** | `rdmp-common` | `libs/rdmp-common/**` | Outbox, `processed_event`, Kafka error handler, security, web, `InternalServiceClient`, `AuditRecorder`, `AbstractEntity`. |
| `rdmp-events` | **Implemented** | `rdmp-events` | `libs/rdmp-events/**` | `Topics`, `Events`, `EventEnvelope`. |
| `rdmp-signing` | **Planned** (в коде отсутствует) | Библиотека подписи и проверки сертификата | — | В AS-IS подпись вынесена в runtime-сервис `crypto-service`. |
| `rdmp-regulatory` | **Planned** (в коде отсутствует) | Retry/backoff, клиент внешней системы, `Idempotency-Key`, reconciliation | — | Регуляторные адаптеры написаны внутри `chz`/`egais`/`mercury`/`etrn`. |

## 3. Данные и инфраструктура

| Компонент | AS-IS | TO-BE | Evidence | Примечания |
|---|---|---|---|---|
| PostgreSQL | **Implemented** | PostgreSQL 16, database per service | `docker-compose.yml`, `infra/postgres/init/001-databases.sql`, `**/db/changelog/**` | Один инстанс, 18 баз; у `api-gateway` и `mock-provider-service` БД нет. Межбазовых FK и JOIN нет. |
| Kafka | **Implemented** | Kafka 3.8.1, топики и DLT | `docker-compose.yml`, `infra/kafka/create-topics.sh`, `RdmpKafkaAutoConfiguration.java` | KRaft, один брокер, 3 партиции, retention 7 дней, `.DLT` 14 дней; 25 топиков. |
| Redis | **Implemented** | Redis 7 | `docker-compose.yml`, `infra` consumers | Refresh tokens (`auth`), кэш каталога/точек/поставщиков, rate limiter gateway. |
| ClickHouse | **Implemented** | ClickHouse 24.8, derived data | `infra/clickhouse/001-analytics.sql`, `002-event-version.sql` | `ReplacingMergeTree(version)`, месячные партиции, `ORDER BY event_id`, TTL 36 месяцев. |
| Object storage (S3/MinIO) | **Planned** (в коде отсутствует) | S3/MinIO, в событиях — `fileKey` | — | Файлы лежат в `document_file.content BYTEA`. |
| Prometheus / Grafana | **Partially Implemented** | Метрики и дашборды | `infra/prometheus/prometheus.yml`, `infra/grafana/**` | Prometheus скрапит 20 сервисов; фактическое совпадение дашбордов с метриками в этом аудите не проверялось. |
| Loki / OpenTelemetry | **Planned** (в коде отсутствует) | Централизованные логи и трассировка | — | В зависимостях и конфигурации отсутствуют; корреляция только через `X-Correlation-Id` и MDC. |
| Nginx | **Implemented** | Edge reverse proxy | `infra/nginx/nginx.conf` | Проксирует `:8080` на gateway, прокидывает correlation id, лимит тела 25 MB. |

## 4. Сквозные механизмы

| Компонент | AS-IS | TO-BE | Evidence | Примечания |
|---|---|---|---|---|
| Transactional Outbox | **Implemented** | Outbox в каждой БД сервиса | `OutboxWriter.java`, `OutboxPublisher.java`, `outbox_event` в каждом changeset | Claim через CTE + `FOR UPDATE SKIP LOCKED`; статусы `NEW/SENDING/SENT/FAILED/DEAD`; stale-lock recovery 120 с. |
| Идемпотентность consumer | **Implemented** | `processed_event` / inbox | `ProcessedEventStore.java`, `processed_event` | Ключ `(event_id, consumer)`; в `document-service` consumer-суффиксы различаются по типу события. |
| Транзакционные границы сетевых вызовов | **Partially Implemented** (отклонение) | Сетевой вызов вне транзакции, результат — отдельная транзакция | `ChzOperationProcessor.java`, `EtrnService.java`, `DocumentService.java`, `MatchingService.java`, `EgaisRequestProcessor.java`, `IntegrationService.java` | `ChzOperationProcessor` и `EtrnService` разделяют сеть и запись; `DocumentService.approve`, `MatchingService.complete`, `EgaisRequestProcessor.request` и `IntegrationService.retry` вызывают внешний сервис внутри `@Transactional`. Соединение и блокировки удерживаются на время сети. |
| Kafka retry + DLT | **Implemented** | 3 попытки 1s/4s/16s + DLT | `RdmpKafkaAutoConfiguration.java` | `ExponentialBackOffWithMaxRetries(3)`, `DeadLetterPublishingRecoverer`, `commitRecovered=true`. **Расхождение:** `system-design.md` §19 утверждает, что retry отключён; это не соответствует текущему коду. |
| Saga / Process Manager | **Not Implemented** (сознательно) | Не используется | — | Реакции на `document.approved` независимы; компенсация — новое действие человека. |
| Exactly-once | **Not Implemented** (сознательно) | At-least-once | `OutboxPublisher.java`, `ProcessedEventStore.java` | Гарантия — at-least-once; дедупликация на потребителе. |
| `Idempotency-Key` во внешних вызовах | **Not Implemented** | Во всех интеграциях | `EdoProviderClient.java`, `PosClient.java`, `ChzClient.java` и др. | Ключ не передаётся; повторный вызов провайдера может создать дубль. |
| Reconciliation / `UNKNOWN` | **Not Implemented** | Сверка состояния внешней операции | — | Таймаут трактуется как ошибка; отдельного состояния `UNKNOWN` и сверки нет. |
| Целевые 5 статусов документа | **Not Implemented** | `DRAFT`, `APPROVED`, `POSTED`, `REJECTED`, `ARCHIVED` | `DocumentStatus.java` | В AS-IS 10 статусов; `POSTED` и `ARCHIVED` отсутствуют, `EXPORTED` появляется по `integration.completed`. |
| Read model `document_operation_view` | **Not Implemented** | Проекция чужих статусов | — | Экран собирает статусы из ответов сервисов; отдельной проекции нет. |

## 5. Безопасность

| Компонент | AS-IS | TO-BE | Evidence | Примечания |
|---|---|---|---|---|
| Пользовательский JWT | **Implemented** | RS256 + JWKS | `RdmpSecurityAutoConfiguration.java`, `GatewaySecurityConfig.java` | HS256 с общим секретом `RDMP_JWT_SECRET`; gateway и сервисы валидируют локально. |
| Межсервисная аутентификация | **Implemented** (упрощение) | OAuth2 client credentials или mTLS | `InternalTokenFilter.java`, `InternalServiceClient.java` | Общий статический `X-Internal-Token`, сравнение в постоянное время. |
| Tenant isolation | **Implemented** | `organization_id` из проверенного токена | `JwtTenantFilter.java`, `TenantContext.java` | Каждый запрос скоупится по `organization_id`; заголовок тенанта от публичного клиента не принимается. |
| Rate limiting | **Partially Implemented** | Защита публичного API | `RateLimitConfig.java`, `application.yml` | Только `/api/v1/auth/**`: 20 rps, burst 40, ключ — IP. |

## 6. Тесты

| Компонент | AS-IS | TO-BE | Evidence | Примечания |
|---|---|---|---|---|
| Unit-тесты | **Implemented** | Доменные правила и контракты | `libs/rdmp-common/src/test/**`, `services/*/src/test/**` | JUnit 5 + Mockito; 21 тестовый класс. В этом аудите тесты не запускались. |
| Интеграционные тесты | **Partially Implemented** | Testcontainers: репозитории, Outbox, Kafka, REST | `analytics-service/src/test/**` | Есть Testcontainers-тесты аналитики (ClickHouse, pipeline); для остальных сервисов интеграционных тестов нет. |
| Конкурентные тесты | **Not Implemented** | Два одновременных подтверждения, списание, инвентаризация | — | Логика блокировок реализована, но конкурентными тестами не покрыта. |
| Контрактные тесты событий | **Not Implemented** | Совместимость `eventVersion` N и N−1 | — | Версия в конверте есть, контрактных тестов нет. |
| E2E-сценарии | **Not Verified** | Сквозной сценарий приёмки | `scripts/business-scenario.ps1`, `scripts/smoke-test.ps1` | По `PROGRESS.md` core-группа проверялась 2026-11-19; в этом аудите сценарии не перезапускались. |
