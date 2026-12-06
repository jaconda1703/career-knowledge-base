# RDMP — Архитектура системы

Документация архитектуры RDMP (Restaurant Document Management Platform), восстановленная по фактическому коду. Основной принцип: **AS-IS описывает то, что реализовано, TO-BE — то, что согласовано в целевой документации**. Эти два слоя не смешиваются.

- **Дата аудита:** 2026-12-05.
- **Корень кода:** `C:\Users\Jaconda\IdeaProjects\docsinbox-user-service\rdmp`. Документация лежит отдельно, в `career-knowledge-base/architecture/`.
- **Статус кода:** `PROGRESS.md` от 2026-11-19 фиксирует проверенную core-группу; интеграционные, аналитические и observability-группы в рамках этого аудита не запускались.
- **Изменения кода:** не выполнялись. Добавлены только Markdown- и Mermaid-файлы.

## Содержание

1. [Назначение документа](#1-назначение-документа)
2. [Область и границы аудита](#2-область-и-границы-аудита)
3. [Источники истины и метод](#3-источники-истины-и-метод)
4. [Легенда и типы компонентов](#4-легенда-и-типы-компонентов)
5. [AS-IS: краткое резюме](#5-as-is-краткое-резюме)
6. [AS-IS: контекст системы](#6-as-is-контекст-системы)
7. [AS-IS: контейнеры и runtime-сервисы](#7-as-is-контейнеры-и-runtime-сервисы)
8. [AS-IS: внутреннее устройство сервиса](#8-as-is-внутреннее-устройство-сервиса)
9. [AS-IS: жизненный цикл документа](#9-as-is-жизненный-цикл-документа)
10. [AS-IS: Kafka и событийный контур](#10-as-is-kafka-и-событийный-контур)
11. [AS-IS: данные и хранилища](#11-as-is-данные-и-хранилища)
12. [AS-IS: интеграции](#12-as-is-интеграции)
13. [AS-IS: развёртывание](#13-as-is-развёртывание)
14. [AS-IS: надёжность, идемпотентность, безопасность](#14-as-is-надёжность-идемпотентность-безопасность)
15. [AS-IS → TO-BE: расхождения и решения](#15-as-is--to-be-расхождения-и-решения)
16. [Навигация, ограничения и рекомендации](#16-навигация-ограничения-и-рекомендации)

## 1. Назначение документа

Документ отвечает на три вопроса:

1. **Что реально построено** — состав сервисов, границы, данные, события, интеграции, эксплуатация.
2. **Насколько это соответствует целевому дизайну** — что реализовано полностью, что частично, что является mock, что запланировано.
3. **Где находятся компромиссы и риски** — какие решения приняты осознанно и что они стоят.

Аудитория: разработчик, который входит в проект; интервьюер, которому нужно объяснить архитектуру; автор изменений, которому нельзя нарушить границы сервисов.

Документ не заменяет `docs/docsinbox/system-design.md` и `docs/docsinbox/business-processes.md`. Он фиксирует **фактическое состояние** и указывает на расхождения.

## 2. Область и границы аудита

**Вошло в аудит:**

- 22 Maven-модуля: 20 runtime-сервисов и 2 библиотеки (`rdmp-common`, `rdmp-events`).
- `pom.xml`, `docker-compose.yml`, `infra/**` (Dockerfile, Kafka topics, PostgreSQL init, ClickHouse, Nginx, Prometheus, Grafana).
- Liquibase changesets всех сервисов, JPA-сущности, репозитории.
- REST-контроллеры, `/internal/**`, Kafka listeners, Outbox-публикации.
- `application.yml` каждого сервиса: порты, БД, топики, таймауты, пороги.
- Проверки: идемпотентность, транзакционные границы, retry/DLT, конкурентный доступ, security.
- Вспомогательные документы: `README.md`, `PROGRESS.md`, `AI_CONTEXT.md`, `TECHNICAL_DECISIONS.md`.

**Не вошло:**

- Запуск `docker compose up`, `mvn test`, сквозные сценарии и нагрузочные проверки. Результаты из `PROGRESS.md` приводятся как исторические, а не как подтверждение в этом аудите.
- Реальные внешние провайдеры: ЭДО, ЧЗ, ЕГАИС, Меркурий, ЭТрН, POS, OCR, CryptoPro. В AS-IS они заменены mock-провайдером.
- UI и кабинет поставщика (в backend-объёме отсутствуют).
- Производительность, профили памяти, стоимость инфраструктуры.

## 3. Источники истины и метод

| Слой | Источник | Как использован |
|---|---|---|
| AS-IS: поведение | Код, миграции, конфигурация | Основной источник; каждое утверждение имеет путь к файлу. |
| AS-IS: эксплуатация | `docker-compose.yml`, `infra/**` | Порты, образы, топики, базы, тома, healthcheck. |
| TO-BE: целевое поведение | `docs/docsinbox/system-design.md`, `business-processes.md` | Только для сравнения; не подменяет код. |
| История решений | `TECHNICAL_DECISIONS.md`, `AI_CONTEXT.md`, `PROGRESS.md` | Контекст и известные ограничения; проверялись на соответствие коду. |

**Правила аудита.**

- Не выдумывать компоненты и связи. Если связи нет в коде, она не рисуется.
- Не выдавать mock за реальную интеграцию, а план — за реализацию.
- Не изображать Saga/Process Manager: их нет.
- Не заявлять exactly-once: гарантия — at-least-once.
- Не показывать S3/MinIO: файлы лежат в PostgreSQL `BYTEA`.
- Расхождения с `system-design.md` фиксировать явно.

**Обнаруженные расхождения в документации.**

| Утверждение в документации | Фактическое состояние |
|---|---|
| `system-design.md` §19: retry отключён, `FixedBackOff(0,0)` | В коде рабочий `ExponentialBackOffWithMaxRetries(3)`: 1 с / 4 с / 16 с, затем `.DLT`. |
| `system-design.md` §19: аналитика буферизует события в памяти | В коде durable `analytics_inbox` в PostgreSQL + lease + batch worker. |
| `system-design.md` §19: складские события `inventory.received` / `inventory.written-off` | В коде единое семейство `inventory.stock-movement.posted` с `operationType`. |
| `AGENTS.md` §4: retry фактически отключён | То же расхождение: код содержит рабочий exponential backoff. |

## 4. Легенда и типы компонентов

### Типы компонентов

| Тип | Что это | Пример |
|---|---|---|
| **Maven-модуль** | Единица сборки в reactor. Не обязательно контейнер. | `services/document-service`, `libs/rdmp-common` |
| **Runtime-сервис** | Самостоятельный Spring Boot процесс со своим портом, БД и жизненным циклом. | `document-service :8086` |
| **Библиотека** | Jar, подключаемый к сервисам; не имеет своего процесса. | `rdmp-events`, `rdmp-common` |
| **Внешняя система** | Система за пределами RDMP, с которой идёт обмен. | ЭДО, ЧЗ, ЕГАИС, Меркурий, ЭТрН, POS, OCR, CSP |
| **Инфраструктура** | PostgreSQL, Kafka, Redis, ClickHouse, Nginx, Prometheus, Grafana | `docker-compose.yml` |
| **Mock** | Тестовый двойник внешней системы, не продуктовый сервис. | `mock-provider-service` |

### Цветовая схема диаграмм

| Цвет | Значение |
|---|---|
| **Синий** | Внутренний runtime-сервис или edge-компонент |
| **Оранжевый** | Kafka, топики, сообщения |
| **Зелёный** | PostgreSQL, ClickHouse, Redis, тома |
| **Фиолетовый** | Внешняя система; пунктир — mock или TO-BE |
| **Серый** | Инфраструктура и вспомогательные компоненты |
| **Красный** | Ошибки, DLT, ограничения и проблемные сценарии |

Каждая диаграмма содержит собственную легенду. Цвета и подписи одинаковы во всех файлах. Исключение — диаграмма состояний (`04-document-lifecycle.mmd`): там те же цвета применяются к состояниям документа, а не к типам компонентов; жёлтый означает ожидание человека, зелёный — терминальное состояние. Это явно указано в легенде самой диаграммы.

## 5. AS-IS: краткое резюме

**Что построено.**

- **20 runtime-сервисов** на Java 17 / Spring Boot 3.4.4 / Spring Cloud 2024.0.1.
- **2 библиотеки:** `rdmp-common` (outbox, идемпотентность, security, Kafka, web) и `rdmp-events` (контракты).
- **PostgreSQL 16:** один инстанс, **18 баз**, по одной на бизнес-сервис. У `api-gateway` и `mock-provider-service` БД нет.
- **Kafka 3.8.1 (KRaft):** один брокер, **25 топиков** + `.DLT` для каждого, 3 партиции, retention 7 дней (DLT — 14).
- **Redis 7:** refresh-токены, кэш каталога/точек/поставщиков, rate limiter gateway.
- **ClickHouse 24.8:** `rdmp.analytics_event`, `ReplacingMergeTree(version)`, месячные партиции, TTL 36 месяцев.
- **Nginx + Prometheus + Grafana:** edge-прокси, сбор метрик, дашборд.
- **Mock-провайдер:** ЭДО, ЧЗ, ЕГАИС, Меркурий, ЭТрН, POS, OCR, crypto, OAuth.

**Ключевые свойства.**

- Database per service, без межбазовых FK и JOIN.
- Transactional Outbox: таблица и публикатор есть во всех 18 бизнес-БД; фактически публикуют события 9 сервисов (`document`, `parser`, `matching`, `inventory`, `integration`, `chz`, `egais`, `mercury`, `etrn`). Гарантия — at-least-once.
- Идемпотентность consumer через `processed_event (event_id, consumer)`.
- Хореография вместо Saga: `document.approved` — факт, а не команда.
- Явная state machine документа: **10 состояний**.
- Файлы — в `document_file.content BYTEA`, объектного хранилища нет.
- Межсервисная аутентификация — общий internal token; JWT — HS256.
- Внешние вызовы идут в mock-провайдера; `Idempotency-Key` и reconciliation отсутствуют.

**Что проверено исторически.** По `PROGRESS.md` от 2026-11-19 core-группа проверена end-to-end: УПД XML загружен, разобран, сопоставлен по штрихкоду, подтверждён, принят на склад. `mvn test` — 43 теста, 0 падений (на тот момент). В этом аудите тесты и Compose не перезапускались.

**Что не проверено.** Интеграционная, аналитическая и observability-группы; конкурентные сценарии; поведение при реальных сбоях провайдеров; соответствие Grafana-дашборда фактическим метрикам.

## 6. AS-IS: контекст системы

```mermaid
%% RDMP — System Context (AS-IS)
%% Source of truth: C:\Users\Jaconda\IdeaProjects\docsinbox-user-service\rdmp
%% All external provider calls in AS-IS go to mock-provider-service.
flowchart LR
  classDef actor fill:#ffffff,stroke:#374151,color:#111827
  classDef edge fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
  classDef service fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef kafka fill:#ffedd5,stroke:#ea580c,color:#7c2d12
  classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87
  classDef mock fill:#faf5ff,stroke:#a855f7,stroke-dasharray:5 5,color:#581c87
  classDef infra fill:#f3f4f6,stroke:#6b7280,color:#111827
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

  USER["Пользователь ресторана<br/>браузер / Swagger UI"]:::actor
  SUPPLIER["Поставщик<br/>передаёт УПД через ЭДО"]:::actor
  OPS["Оператор / поддержка"]:::actor

  subgraph RDMP["RDMP — учебная платформа (AS-IS, 20 runtime-сервисов)"]
    NG["nginx<br/>:8080"]:::infra
    GW["api-gateway<br/>:8081"]:::edge
    SVC["Core / Compliance / Capabilities / Data<br/>подробно — 02-container-architecture"]:::service
    K[("Kafka 3.8.1<br/>25 топиков + .DLT")]:::kafka
    PG[("PostgreSQL 16<br/>18 БД")]:::storage
    REDIS[("Redis 7<br/>сессии, кэш, rate limit")]:::storage
    CH[("ClickHouse 24.8<br/>rdmp.analytics_event")]:::storage
  end

  MOCK["mock-provider-service :8100<br/>эмулятор ЭДО, ЧЗ, ЕГАИС, Меркурия,<br/>ЭТрН, POS, OCR, crypto, OAuth"]:::mock

  EDO["Оператор ЭДО"]:::external
  CHZ["Честный ЗНАК"]:::external
  EGAIS["ЕГАИС / УТМ"]:::external
  MERCURY["Меркурий"]:::external
  ETRN["Оператор ЭТрН"]:::external
  POS["iiko / r_keeper / 1С"]:::external
  OCR["OCR-движок"]:::external
  CSP["CryptoPro / JaCarta"]:::external

  USER --> NG
  OPS --> NG
  NG --> GW --> SVC
  SUPPLIER -. "документ попадает в ЭДО" .-> EDO

  SVC --> K
  SVC --> PG
  SVC --> REDIS
  SVC --> CH

  SVC -. "AS-IS: HTTP во все внешние API" .-> MOCK

  MOCK -. "эмулирует" .-> EDO
  MOCK -. "эмулирует" .-> CHZ
  MOCK -. "эмулирует" .-> EGAIS
  MOCK -. "эмулирует" .-> MERCURY
  MOCK -. "эмулирует" .-> ETRN
  MOCK -. "эмулирует" .-> POS
  MOCK -. "эмулирует" .-> OCR
  MOCK -. "эмулирует" .-> CSP

  EDO -. "TO-BE: реальный провайдер" .-> SVC
  CHZ -. "TO-BE" .-> SVC
  EGAIS -. "TO-BE" .-> SVC
  MERCURY -. "TO-BE" .-> SVC
  ETRN -. "TO-BE" .-> SVC
  POS -. "TO-BE" .-> SVC
  OCR -. "TO-BE" .-> SVC
  CSP -. "TO-BE" .-> SVC

  subgraph LEGEND["Легенда"]
    L1["Внутренний runtime-сервис"]:::service
    L2["Kafka / сообщения"]:::kafka
    L3["БД / хранилище"]:::storage
    L4["Внешняя система (TO-BE)"]:::external
    L5["Mock-провайдер (AS-IS)"]:::mock
    L6["Инфраструктура"]:::infra
    L7["Ошибка / DLT"]:::error
    L1 ~~~ L2 ~~~ L3 ~~~ L4 ~~~ L5 ~~~ L6 ~~~ L7
  end

  style RDMP fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
  style LEGEND fill:#ffffff,stroke:#d1d5db,color:#111827

```

**Как читать.**

- Пользователь и оператор входят через Nginx и `api-gateway`.
- Поставщик не работает с RDMP напрямую: документ приходит через ЭДО-оператора.
- В AS-IS **все** внешние вызовы направлены в `mock-provider-service`. Реальные системы показаны пунктиром как TO-BE и не подключены.
- `mock-provider-service` не входит в целевые 16 сервисов и не является продуктовым компонентом.

**Границы системы.** RDMP не является оператором ЭДО, не заменяет учётную систему и не ведёт бухгалтерский/налоговый учёт. Он принимает документы, сопоставляет, проводит по складу, выполняет регуляторные операции и выгружает результат.

## 7. AS-IS: контейнеры и runtime-сервисы

```mermaid
%% RDMP — Container Architecture (AS-IS)
%% 20 runtime services + 2 shared libraries + infrastructure.
%% A Maven module is not the same as a runtime service: libs/* are jars, not containers.
flowchart TB
  classDef edge fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
  classDef service fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef lib fill:#eff6ff,stroke:#60a5fa,stroke-dasharray:4 3,color:#1e3a8a
  classDef kafka fill:#ffedd5,stroke:#ea580c,color:#7c2d12
  classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87
  classDef mock fill:#faf5ff,stroke:#a855f7,stroke-dasharray:5 5,color:#581c87
  classDef infra fill:#f3f4f6,stroke:#6b7280,color:#111827
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

  CLIENT["Клиент / Swagger UI"]:::infra
  NG["nginx :8080<br/>reverse proxy, X-Correlation-Id"]:::infra

  subgraph EDGE["Edge"]
    GW["api-gateway :8081<br/>Spring Cloud Gateway, JWT, Redis rate limit,<br/>Resilience4j CB: document / inventory / analytics"]:::edge
  end

  subgraph CORE["Core"]
    AUTH["auth-service :8082<br/>организации, пользователи, JWT"]:::service
    REST["restaurant-service :8083<br/>юрлица, точки, настройки"]:::service
    SUP["supplier-service :8084<br/>поставщики, договоры, цены"]:::service
    PROD["product-service :8085<br/>товары, штрихкоды, маппинги"]:::service
    DOC["document-service :8086<br/>агрегат документа, файлы, статусы"]:::service
    PARSER["parser-ocr-service :8087<br/>XML/PDF/OCR, parse_attempt"]:::service
    MATCH["matching-service :8088<br/>скоринг и решения"]:::service
    INV["inventory-service :8089<br/>остатки, приход, списание"]:::service
    EDO["edo-connection-service :8090<br/>polling ЭДО, edo_inbox"]:::service
  end

  subgraph COMPLIANCE["Compliance"]
    CHZ["chz-service :8094<br/>операции ЧЗ"]:::service
    EG["egais-service :8095<br/>запросы ЕГАИС"]:::service
    MER["mercuriy-service :8096<br/>ВСД Меркурий"]:::service
    CRY["crypto-service :8097<br/>подпись / проверка"]:::service
    ETRN["etrn-service :8098<br/>ЭТрН, подпись через crypto"]:::service
  end

  subgraph CAPABILITIES["Capabilities"]
    NOTIF["notification-service :8091<br/>рендер и запись уведомлений"]:::service
    AUD["audit-service :8092<br/>append-only аудит"]:::service
  end

  subgraph DATA["Data"]
    INTG["integration-service :8093<br/>POS-экспорт, импорт продаж"]:::service
    AN["analytics-service :8099<br/>inbox, batch worker, отчёты"]:::service
  end

  MOCK["mock-provider-service :8100<br/>тестовый двойник, не продуктовый сервис"]:::mock

  subgraph INFRA["Infrastructure"]
    PG[("PostgreSQL 16<br/>18 БД: по одной на бизнес-сервис")]:::storage
    K[("Kafka 3.8.1 (KRaft)<br/>3 партиции, retention 7d / DLT 14d")]:::kafka
    REDIS[("Redis 7<br/>refresh tokens, кэш, rate limit")]:::storage
    CH[("ClickHouse 24.8<br/>rdmp.analytics_event")]:::storage
    PROM["Prometheus :9090"]:::infra
    GRAF["Grafana :3000"]:::infra
  end

  subgraph LIBS["Shared libraries (jars, не runtime)"]
    COMMON["rdmp-common<br/>outbox, idempotency, security, kafka, web"]:::lib
    EVENTS["rdmp-events<br/>Topics, Events, EventEnvelope"]:::lib
  end

  CLIENT --> NG --> GW

  GW --> AUTH
  GW --> REST
  GW --> SUP
  GW --> PROD
  GW --> DOC
  GW --> PARSER
  GW --> MATCH
  GW --> INV
  GW --> EDO
  GW --> NOTIF
  GW --> AUD
  GW --> INTG
  GW --> CHZ
  GW --> EG
  GW --> MER
  GW --> CRY
  GW --> ETRN
  GW --> AN

  DOC & PARSER & MATCH & INV & INTG & CHZ & EG & MER & ETRN --> K
  K --> DOC & PARSER & MATCH & INV & INTG & CHZ & EG & MER & ETRN
  K --> NOTIF & AUD & AN

  AUTH & REST & SUP & PROD & DOC & PARSER & MATCH & INV & EDO & NOTIF & AUD & INTG & CHZ & EG & MER & CRY & ETRN & AN --> PG

  GW --> REDIS
  AUTH --> REDIS
  PROD --> REDIS
  REST --> REDIS
  SUP --> REDIS

  AN --> CH

  EDO & PARSER & INTG & CRY & CHZ & EG & MER & ETRN -. "HTTP, AS-IS" .-> MOCK

  COMMON -. "зависимость сборки" .-> EVENTS
  CORE -. "используют" .-> COMMON
  COMPLIANCE -. "используют" .-> COMMON
  CAPABILITIES -. "используют" .-> COMMON
  DATA -. "используют" .-> COMMON

  PROM -. "scrape /actuator/prometheus<br/>всех 20 сервисов" .-> GW
  GRAF --> PROM

  subgraph LEGEND["Легенда"]
    L1["Runtime-сервис"]:::service
    L2["Shared library / Maven-модуль"]:::lib
    L3["Kafka"]:::kafka
    L4["БД / хранилище"]:::storage
    L5["Mock-провайдер"]:::mock
    L6["Инфраструктура"]:::infra
    L7["Ошибка / DLT"]:::error
    L1 ~~~ L2 ~~~ L3 ~~~ L4 ~~~ L5 ~~~ L6 ~~~ L7
  end

  style EDGE fill:#f0f9ff,stroke:#bae6fd,color:#0c4a6e
  style CORE fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
  style COMPLIANCE fill:#faf5ff,stroke:#d8b4fe,color:#581c87
  style CAPABILITIES fill:#f8fafc,stroke:#cbd5e1,color:#111827
  style DATA fill:#f0fdf4,stroke:#bbf7d0,color:#14532d
  style INFRA fill:#f9fafb,stroke:#d1d5db,color:#111827
  style LIBS fill:#ffffff,stroke:#bfdbfe,color:#1e3a8a
  style LEGEND fill:#ffffff,stroke:#d1d5db,color:#111827

```

### Состав runtime-сервисов

| # | Сервис | Порт | БД | Группа | Ответственность в AS-IS |
|---|---|---|---|---|---|
| 1 | `api-gateway` | 8081 | — (Redis) | Edge | Маршрутизация, JWT, rate limit, circuit breaker, correlation id |
| 2 | `auth-service` | 8082 | `rdmp_auth` | Core | Организации, пользователи, роли, login/refresh/logout, выпуск JWT |
| 3 | `restaurant-service` | 8083 | `rdmp_restaurant` | Core | Юрлица, рестораны, филиалы, настройки |
| 4 | `supplier-service` | 8084 | `rdmp_supplier` | Core | Поставщики, контакты, договоры, цены |
| 5 | `product-service` | 8085 | `rdmp_product` | Core | Товары, категории, штрихкоды, внешние маппинги, признаки маркировки |
| 6 | `document-service` | 8086 | `rdmp_document` | Core | Агрегат документа, позиции, файлы, статусы, подтверждение |
| 7 | `parser-ocr-service` | 8087 | `rdmp_parser` | Core | Разбор XML/PDF, OCR-fallback, `parse_attempt` |
| 8 | `matching-service` | 8088 | `rdmp_matching` | Core | Скоринг кандидатов, авто/ручное сопоставление |
| 9 | `inventory-service` | 8089 | `rdmp_inventory` | Core | Остатки, приход, списание |
| 10 | `edo-connection-service` | 8090 | `rdmp_edo` | Core | Polling ЭДО, импорт документов, `edo_inbox` |
| 11 | `notification-service` | 8091 | `rdmp_notification` | Capabilities | Рендер и запись уведомлений (доставка — заглушка) |
| 12 | `audit-service` | 8092 | `rdmp_audit` | Capabilities | Append-only аудит из `audit.event` |
| 13 | `integration-service` | 8093 | `rdmp_integration` | Data | Выгрузка в POS, импорт продаж |
| 14 | `chz-service` | 8094 | `rdmp_chz` | Compliance | Операции Честного ЗНАКа |
| 15 | `egais-service` | 8095 | `rdmp_egais` | Compliance | Запросы ЕГАИС по алкоголю |
| 16 | `mercuriy-service` | 8096 | `rdmp_mercury` | Compliance | Polling и хранение ВСД Меркурия |
| 17 | `crypto-service` | 8097 | `rdmp_crypto` | Compliance | Подпись/проверка через CSP-провайдера |
| 18 | `etrn-service` | 8098 | `rdmp_etrn` | Compliance | Создание и подпись ЭТрН |
| 19 | `analytics-service` | 8099 | `rdmp_analytics` + ClickHouse | Data | Inbox, batch-загрузка, отчёты |
| 20 | `mock-provider-service` | 8100 | — | Test | Эмуляция всех внешних API, fault injection |

**Важно.**

- `mercuriy-service` — историческая опечатка в имени модуля и контейнера. Она сохранена, потому что затрагивает `pom.xml`, Compose и маршрут gateway.
- `mock-provider-service` — тестовый двойник, а не продуктовый сервис.
- `api-gateway` не хранит бизнес-данные; `mock-provider-service` не имеет БД.

### Маршруты gateway

Gateway маршрутизирует 18 префиксов `/api/v1/**` на 18 сервисов. Circuit breaker включён только для трёх маршрутов: `document`, `inventory`, `analytics`; fallback — `/fallback` с `503 SERVICE_UNAVAILABLE`. Rate limit — только на `/api/v1/auth/**`: 20 rps, burst 40, ключ — IP.

## 8. AS-IS: внутреннее устройство сервиса

```mermaid
%% RDMP — Service Components (AS-IS)
%% The same layering is repeated in every business service; only domain rules differ.
flowchart LR
  classDef service fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef lib fill:#eff6ff,stroke:#60a5fa,stroke-dasharray:4 3,color:#1e3a8a
  classDef kafka fill:#ffedd5,stroke:#ea580c,color:#7c2d12
  classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87
  classDef infra fill:#f3f4f6,stroke:#6b7280,color:#111827
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

  subgraph INBOUND["Входящие адаптеры"]
    REST["REST-контроллер<br/>/api/v1/**"]:::service
    INTERNAL["Internal-контроллер<br/>/internal/**"]:::service
    LISTENER["Kafka Listener<br/>@KafkaListener"]:::kafka
  end

  subgraph SECURITY["Безопасность (rdmp-common)"]
    JWT["JwtTenantFilter<br/>JWT → TenantContext"]:::lib
    TOKEN["InternalTokenFilter<br/>X-Internal-Token"]:::lib
  end

  subgraph DOMAIN["Домен сервиса"]
    SVC["Service-слой<br/>бизнес-правила, @Transactional"]:::service
    REPO["Spring Data JPA<br/>Repository"]:::service
    MAP["Entity / domain"]:::service
  end

  subgraph TX["Граница транзакции сервиса"]
    OUTBOX["OutboxWriter"]:::lib
    PROCESSED["ProcessedEventStore<br/>UNIQUE (event_id, consumer)"]:::lib
    TABLES[("Доменные таблицы<br/>+ outbox_event<br/>+ processed_event")]:::storage
  end

  PUB["OutboxPublisher<br/>@Scheduled 500 ms<br/>FOR UPDATE SKIP LOCKED"]:::lib
  K[("Kafka<br/>topic + .DLT")]:::kafka
  CLIENT["WebClient-клиент<br/>InternalServiceClient / provider adapter"]:::service
  EXT["Другой сервис / внешний API"]:::external
  METRICS["Micrometer<br/>/actuator/prometheus"]:::infra

  REST --> JWT --> SVC
  INTERNAL --> TOKEN --> SVC
  LISTENER --> PROCESSED
  LISTENER --> SVC

  SVC --> MAP
  SVC --> REPO --> TABLES
  SVC --> OUTBOX --> TABLES
  SVC --> PROCESSED --> TABLES
  SVC -. "HTTP-вызов" .-> CLIENT --> EXT

  TABLES --> PUB --> K
  K --> LISTENER

  SVC --> METRICS
  PUB --> METRICS

  subgraph LEGEND["Легенда"]
    L1["Компонент сервиса"]:::service
    L2["Shared library"]:::lib
    L3["Kafka"]:::kafka
    L4["PostgreSQL"]:::storage
    L5["Внешний вызов"]:::external
    L6["Инфраструктура"]:::infra
    L7["Ошибка / DLT"]:::error
    L1 ~~~ L2 ~~~ L3 ~~~ L4 ~~~ L5 ~~~ L6 ~~~ L7
  end

  style INBOUND fill:#f0f9ff,stroke:#bae6fd,color:#0c4a6e
  style SECURITY fill:#f8fafc,stroke:#cbd5e1,color:#111827
  style DOMAIN fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
  style TX fill:#f0fdf4,stroke:#bbf7d0,color:#14532d
  style LEGEND fill:#ffffff,stroke:#d1d5db,color:#111827

```

Типовой бизнес-сервис состоит из одних и тех же слоёв:

1. **Входящие адаптеры:** публичный REST `/api/v1/**`, внутренний REST `/internal/**`, Kafka listener.
2. **Безопасность:** `JwtTenantFilter` превращает проверенный JWT в `TenantContext`; `InternalTokenFilter` защищает `/internal/**`.
3. **Домен:** service-слой с бизнес-правилами и `@Transactional`, JPA-репозитории, сущности.
4. **Транзакционная граница:** бизнес-изменение, запись в `outbox_event` и маркер `processed_event` коммитятся вместе.
5. **Исходящий контур:** `OutboxPublisher` раз в 500 мс забирает строки через CTE + `FOR UPDATE SKIP LOCKED`, публикует в Kafka, помечает `SENT`; ошибки — `FAILED`/`DEAD`.
6. **Синхронные клиенты:** `InternalServiceClient` и адаптеры провайдеров. Предпочтительная схема — сетевой вызов вне транзакции, запись результата отдельной транзакцией (`REQUIRES_NEW`), как в `ChzOperationProcessor` и `EtrnService`. В AS-IS есть исключения: `DocumentService.approve`, `MatchingService.complete`, `EgaisRequestProcessor.request` и `IntegrationService.retry` делают HTTP-вызов при открытой транзакции.

**Отличия по сервисам.**

- `api-gateway` — reactive (WebFlux), без БД и без outbox.
- `mock-provider-service` — без БД, без Kafka, с fault injection.
- `analytics-service` — дополнительно содержит `AnalyticsBatchWorker` и HTTP-клиент ClickHouse.
- `parser-ocr-service` и `integration-service` явно разделяют сетевой вызов и запись результата.

## 9. AS-IS: жизненный цикл документа

```mermaid
%% RDMP — Document Lifecycle (AS-IS, 10 состояний)
%% Реализация: services/document-service/.../domain/DocumentStatus.java
%% Отличия от целевых 5 состояний: DRAFT, APPROVED, POSTED, REJECTED, ARCHIVED.
stateDiagram-v2
  direction LR
  classDef active fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef waiting fill:#fef9c3,stroke:#ca8a04,color:#713f12
  classDef terminal fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

  [*] --> RECEIVED : POST /api/v1/documents<br/>или /documents/incoming
  RECEIVED --> PARSING : регистрация файла,<br/>outbox document.received
  RECEIVED --> FAILED : ошибка регистрации

  PARSING --> PARSED : document.parsed
  PARSING --> FAILED : document.failed

  PARSED --> MATCHING : document.matching.started
  PARSED --> FAILED : ошибка matching

  MATCHING --> MATCHED : все строки AUTO
  MATCHING --> WAITING_FOR_APPROVAL : есть SUGGESTION / NOT_FOUND
  MATCHING --> FAILED : ошибка matching

  WAITING_FOR_APPROVAL --> MATCHED : ручное сопоставление<br/>всех строк
  WAITING_FOR_APPROVAL --> APPROVED : POST /approve
  WAITING_FOR_APPROVAL --> REJECTED : POST /reject

  MATCHED --> APPROVED : POST /approve
  MATCHED --> REJECTED : POST /reject

  APPROVED --> EXPORTED : integration.completed
  FAILED --> PARSING : POST /retry
  REJECTED --> [*]
  EXPORTED --> [*]

  class RECEIVED,PARSING,PARSED,MATCHING,APPROVED active
  class WAITING_FOR_APPROVAL,MATCHED waiting
  class REJECTED,EXPORTED terminal
  class FAILED error

  note right of FAILED
    Легенда: синий — рабочие состояния,
    жёлтый — ожидание человека,
    зелёный — терминальные,
    красный — FAILED.
    document.approved — веерный триггер,
    а не переход состояния.
  end note

```

**10 состояний:** `RECEIVED`, `PARSING`, `PARSED`, `MATCHING`, `WAITING_FOR_APPROVAL`, `MATCHED`, `APPROVED`, `REJECTED`, `EXPORTED`, `FAILED`.

**Кто двигает документ.**

| Переход | Триггер |
|---|---|
| `RECEIVED → PARSING` | Регистрация файла; outbox `document.received` |
| `PARSING → PARSED` | `document.parsed` от parser |
| `PARSING → FAILED` | `document.failed` от parser |
| `PARSED → MATCHING` | `document.matching.started` от matching |
| `MATCHING → MATCHED` | Все строки автоматически сопоставлены |
| `MATCHING → WAITING_FOR_APPROVAL` | Есть `SUGGESTION` или `NOT_FOUND` |
| `WAITING_FOR_APPROVAL → MATCHED` | Ручное сопоставление всех строк |
| `MATCHED/WAITING_FOR_APPROVAL → APPROVED` | `POST /api/v1/documents/{id}/approve` |
| `MATCHED/WAITING_FOR_APPROVAL → REJECTED` | `POST /api/v1/documents/{id}/reject` |
| `APPROVED → EXPORTED` | `integration.completed` |
| `FAILED → PARSING` | `POST /api/v1/documents/{id}/retry` |

**Подтверждение — веер, а не переход.** `POST /approve` в одной транзакции меняет статус, пишет историю и outbox `document.approved`. Затем независимо реагируют `inventory`, `integration`, `chz`, `egais`, `etrn`, `analytics`, а уведомление идёт через `notification.requested`. Никто не управляет чужими шагами.

**Расхождение с TO-BE.** Целевая модель — 5 состояний: `DRAFT`, `APPROVED`, `POSTED`, `REJECTED`, `ARCHIVED`. В AS-IS нет `POSTED` (складское проведение) и `ARCHIVED`; `EXPORTED` означает успешную выгрузку в POS. Документ остаётся в `APPROVED`, если integration выключен.

## 10. AS-IS: Kafka и событийный контур

```mermaid
%% RDMP — Kafka Event Flow (AS-IS)
%% Topic catalog: infra/kafka/create-topics.sh; producers/consumers: @KafkaListener и OutboxWriter.
flowchart LR
  classDef service fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef topic fill:#ffedd5,stroke:#ea580c,color:#7c2d12
  classDef dormant fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray:4 3,color:#374151
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
  classDef infra fill:#f3f4f6,stroke:#6b7280,color:#111827

  subgraph PRODUCERS["Producers (через Transactional Outbox)"]
    DOC["document-service"]:::service
    PARSER["parser-ocr-service"]:::service
    MATCH["matching-service"]:::service
    INV["inventory-service"]:::service
    INTG["integration-service"]:::service
    CHZ["chz-service"]:::service
    EG["egais-service"]:::service
    MER["mercuriy-service"]:::service
    ETRN["etrn-service"]:::service
  end

  subgraph T_INTAKE["Приём и разбор"]
    T_RECEIVED["document.received"]:::topic
    T_PARSED["document.parsed"]:::topic
    T_FAILED["document.failed"]:::topic
  end

  subgraph T_MATCH["Сопоставление"]
    T_MREQ["document.matching.requested"]:::topic
    T_MSTART["document.matching.started"]:::topic
    T_MDONE["document.matching.completed"]:::topic
  end

  subgraph T_DECISION["Решение по документу"]
    T_APPROVED["document.approved"]:::topic
    T_REJECTED["document.rejected"]:::topic
    T_NOTIF["notification.requested"]:::topic
  end

  subgraph T_INV["Склад"]
    T_STOCK["inventory.stock-movement.posted"]:::topic
    T_STOCK_FAIL["inventory.stock-movement.failed"]:::dormant
    T_STOCK_OVER["inventory.stock-movement.overdue"]:::dormant
  end

  subgraph T_INTG["Учётная система"]
    T_INTG_OK["integration.completed"]:::topic
    T_INTG_FAIL["integration.failed"]:::dormant
    T_SALES["integration.sales.imported"]:::topic
  end

  subgraph T_REG["Регуляторный контур"]
    T_CHZ_REQ["chz.operation.requested"]:::topic
    T_CHZ_DONE["chz.operation.completed"]:::dormant
    T_EG_REQ["egais.operation.requested"]:::topic
    T_EG_DONE["egais.operation.completed"]:::dormant
    T_MER_IN["mercury.vsd.received"]:::topic
    T_MER_DONE["mercury.vsd.processed"]:::dormant
    T_ETRN_NEW["etrn.created"]:::dormant
    T_ETRN_SIGN["etrn.signed"]:::dormant
  end

  subgraph T_PLATFORM["Платформенные"]
    T_AUDIT["audit.event"]:::topic
    T_ANALYTICS["analytics.event"]:::dormant
  end

  subgraph CONSUMERS["Consumers (groupId = имя сервиса)"]
    C_DOC["document-service"]:::service
    C_PARSER["parser-ocr-service"]:::service
    C_MATCH["matching-service"]:::service
    C_INV["inventory-service"]:::service
    C_INTG["integration-service"]:::service
    C_CHZ["chz-service"]:::service
    C_EG["egais-service"]:::service
    C_ETRN["etrn-service"]:::service
    C_NOTIF["notification-service"]:::service
    C_AUD["audit-service"]:::service
    C_AN["analytics-service"]:::service
  end

  subgraph ERRORS["Обработка ошибок"]
    E1["Исключение в listener"]:::error
    E2["3 retry: 1s / 4s / 16s"]:::error
    E3["topic.DLT<br/>commitRecovered = true"]:::error
    E1 --> E2 --> E3
  end

  DOC --> T_RECEIVED
  T_RECEIVED --> C_PARSER
  PARSER --> T_PARSED
  T_PARSED --> C_DOC
  PARSER --> T_FAILED
  T_FAILED --> C_DOC
  T_FAILED --> C_AN

  DOC --> T_MREQ
  T_MREQ --> C_MATCH
  MATCH --> T_MSTART
  T_MSTART --> C_DOC
  MATCH --> T_MDONE
  T_MDONE --> C_DOC

  DOC --> T_APPROVED
  T_APPROVED --> C_INV
  T_APPROVED --> C_INTG
  T_APPROVED --> C_CHZ
  T_APPROVED --> C_EG
  T_APPROVED --> C_ETRN
  T_APPROVED --> C_AN
  DOC --> T_REJECTED
  T_REJECTED --> C_AN
  DOC --> T_NOTIF
  T_NOTIF --> C_NOTIF

  INV --> T_STOCK
  T_STOCK --> C_AN
  T_STOCK_FAIL --> C_AN
  T_STOCK_OVER --> C_AN

  INTG --> T_INTG_OK
  T_INTG_OK --> C_DOC
  INTG --> T_INTG_FAIL
  INTG --> T_SALES
  T_SALES --> C_AN

  CHZ --> T_CHZ_REQ
  T_CHZ_REQ --> C_CHZ
  CHZ --> T_CHZ_DONE
  EG --> T_EG_REQ
  T_EG_REQ --> C_EG
  EG --> T_EG_DONE
  MER --> T_MER_IN
  T_MER_IN --> C_AN
  MER --> T_MER_DONE
  ETRN --> T_ETRN_NEW
  ETRN --> T_ETRN_SIGN

  DOC --> T_AUDIT
  T_AUDIT --> C_AUD

  subgraph LEGEND["Легенда"]
    L1["Runtime-сервис"]:::service
    L2["Активный topic"]:::topic
    L3["Topic без producer/consumer<br/>в текущем коде"]:::dormant
    L4["Ошибка / DLT"]:::error
    L1 ~~~ L2 ~~~ L3 ~~~ L4
  end

  note1["AS-IS: analytics.event объявлен,<br/>но не используется. Analytics читает<br/>канонические бизнес-события."]:::infra
  T_ANALYTICS -. "не используется" .-> note1

  style PRODUCERS fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
  style CONSUMERS fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
  style T_INTAKE fill:#fff7ed,stroke:#fdba74,color:#7c2d12
  style T_MATCH fill:#fff7ed,stroke:#fdba74,color:#7c2d12
  style T_DECISION fill:#fff7ed,stroke:#fdba74,color:#7c2d12
  style T_INV fill:#fff7ed,stroke:#fdba74,color:#7c2d12
  style T_INTG fill:#fff7ed,stroke:#fdba74,color:#7c2d12
  style T_REG fill:#fff7ed,stroke:#fdba74,color:#7c2d12
  style T_PLATFORM fill:#fff7ed,stroke:#fdba74,color:#7c2d12
  style ERRORS fill:#fef2f2,stroke:#fca5a5,color:#7f1d1d
  style LEGEND fill:#ffffff,stroke:#d1d5db,color:#111827

```

**Конверт события** (`EventEnvelope`): `eventId`, `eventType`, `version`, `occurredAt`, `correlationId`, `organizationId`, `payload`. Ключ сообщения — `aggregateId`; для аудита и аналитики — `organizationId`.

**Семейства топиков.**

| Семейство | Топики | Producer → Consumer |
|---|---|---|
| Приём и разбор | `document.received`, `document.parsed`, `document.failed` | document → parser; parser → document |
| Сопоставление | `document.matching.requested/started/completed` | document → matching; matching → document |
| Решение | `document.approved`, `document.rejected`, `notification.requested` | document → inventory/integration/chz/egais/etrn/analytics; document → notification |
| Склад | `inventory.stock-movement.posted` | inventory → analytics |
| Учётная система | `integration.completed/failed/sales.imported` | integration → document; integration → analytics |
| ЧЗ | `chz.operation.requested/completed` | chz → chz |
| ЕГАИС | `egais.operation.requested/completed` | egais → egais |
| Меркурий | `mercury.vsd.received/processed` | mercury → analytics |
| ЭТрН | `etrn.created/signed` | etrn → — |
| Платформа | `audit.event`, `analytics.event` | document → audit; `analytics.event` не используется |

**Что важно.**

- `analytics-service` не читает транзакционные БД. Он подписан на канонические факты: `document.approved/rejected/failed`, `inventory.stock-movement.posted/failed/overdue`, `integration.sales.imported`, `mercury.vsd.received`.
- `inventory.stock-movement.failed` и `.overdue` объявлены, но в AS-IS **не публикуются**; analytics их слушает.
- `chz.operation.completed`, `egais.operation.completed`, `mercury.vsd.processed`, `etrn.created/signed`, `integration.failed` не имеют consumer'ов в коде.
- `analytics.event` объявлен, но не используется.
- Retry: 3 попытки, 1 с / 4 с / 16 с, затем `<topic>.DLT`; offset коммитится после DLT.
- Consumer group обычно равен имени сервиса; порядок гарантируется только внутри партиции.

## 11. AS-IS: данные и хранилища

```mermaid
%% RDMP — Data Architecture (AS-IS)
%% PostgreSQL: 18 databases on one instance. No cross-database FK or JOIN.
%% Files are stored in document_file.content BYTEA; object storage is absent.
flowchart TB
  classDef db fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef table fill:#f0fdf4,stroke:#86efac,color:#14532d
  classDef kafka fill:#ffedd5,stroke:#ea580c,color:#7c2d12
  classDef cache fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef analytics fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef note fill:#f3f4f6,stroke:#6b7280,color:#111827
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

  subgraph PG["PostgreSQL 16 — один инстанс, 18 баз"]
    subgraph IDENTITY["Identity"]
      DB_AUTH[("rdmp_auth")]:::db
      DB_AUTH_T["organization, app_user, user_role<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph TENANCY["Tenancy / venues"]
      DB_REST[("rdmp_restaurant")]:::db
      DB_REST_T["legal_entity, restaurant, restaurant_branch,<br/>restaurant_settings<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph CATALOG["Catalog"]
      DB_PROD[("rdmp_product")]:::db
      DB_PROD_T["product_category, product, product_barcode,<br/>product_marking, product_external_mapping<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph PROCUREMENT["Procurement"]
      DB_SUP[("rdmp_supplier")]:::db
      DB_SUP_T["supplier, supplier_contact, supplier_contract,<br/>supplier_restaurant, supplier_price<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph DOCUMENTS["Document lifecycle"]
      DB_DOC[("rdmp_document")]:::db
      DB_DOC_T["document, document_item, document_marking,<br/>document_status_history, document_version<br/>document_file.content BYTEA<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph INTAKE["Intake"]
      DB_PARSER[("rdmp_parser")]:::db
      DB_PARSER_T["parse_attempt<br/>+ outbox_event, processed_event"]:::table
      DB_EDO[("rdmp_edo")]:::db
      DB_EDO_T["edo_inbox<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph MATCHING["Matching"]
      DB_MATCH[("rdmp_matching")]:::db
      DB_MATCH_T["match_run, match_decision<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph INVENTORY["Inventory"]
      DB_INV[("rdmp_inventory")]:::db
      DB_INV_T["stock_balance, stock_operation,<br/>stock_operation_item<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph REGULATORY["Compliance"]
      DB_CHZ[("rdmp_chz")]:::db
      DB_CHZ_T["chz_operation<br/>+ outbox_event, processed_event"]:::table
      DB_EG[("rdmp_egais")]:::db
      DB_EG_T["egais_request<br/>+ outbox_event, processed_event"]:::table
      DB_MER[("rdmp_mercury")]:::db
      DB_MER_T["mercury_vsd<br/>+ outbox_event, processed_event"]:::table
      DB_ETRN[("rdmp_etrn")]:::db
      DB_ETRN_T["etrn<br/>+ outbox_event, processed_event"]:::table
      DB_CRY[("rdmp_crypto")]:::db
      DB_CRY_T["signature_record<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph CAPS["Capabilities"]
      DB_NOTIF[("rdmp_notification")]:::db
      DB_NOTIF_T["notification<br/>+ outbox_event, processed_event"]:::table
      DB_AUD[("rdmp_audit")]:::db
      DB_AUD_T["audit_entry<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph INTEGRATION["Accounting integration"]
      DB_INTG[("rdmp_integration")]:::db
      DB_INTG_T["integration_job, sales_import, sales_import_line<br/>+ outbox_event, processed_event"]:::table
    end
    subgraph ANALYTICS_DB["Analytics staging"]
      DB_AN[("rdmp_analytics")]:::db
      DB_AN_T["analytics_inbox (event_id UNIQUE, status,<br/>lease: locked_until / locked_by, attempts)<br/>+ outbox_event, processed_event"]:::table
    end
  end

  DB_AUTH --- DB_AUTH_T
  DB_REST --- DB_REST_T
  DB_PROD --- DB_PROD_T
  DB_SUP --- DB_SUP_T
  DB_DOC --- DB_DOC_T
  DB_PARSER --- DB_PARSER_T
  DB_EDO --- DB_EDO_T
  DB_MATCH --- DB_MATCH_T
  DB_INV --- DB_INV_T
  DB_CHZ --- DB_CHZ_T
  DB_EG --- DB_EG_T
  DB_MER --- DB_MER_T
  DB_ETRN --- DB_ETRN_T
  DB_CRY --- DB_CRY_T
  DB_NOTIF --- DB_NOTIF_T
  DB_AUD --- DB_AUD_T
  DB_INTG --- DB_INTG_T
  DB_AN --- DB_AN_T

  K[("Kafka<br/>3 партиции на topic")]:::kafka
  DB_AN -->|"analytics_inbox → batch INSERT<br/>insert_deduplication_token"| CH[("ClickHouse rdmp.analytics_event<br/>ReplacingMergeTree(version)<br/>PARTITION BY toYYYYMM(event_time)<br/>ORDER BY event_id, TTL 36 месяцев")]:::analytics

  REDIS[("Redis 7")]:::cache
  REDIS --- R1["rdmp:auth:refresh:sha256 (TTL, auth-service)"]:::note
  REDIS --- R2["кэш каталога / точек / поставщиков<br/>TTL 30 / 10 / 5 минут"]:::note
  REDIS --- R3["rate limiter api-gateway<br/>/api/v1/auth/**"]:::note

  NOFK["Межбазовых FK и JOIN нет.<br/>organization_id — логический ключ тенанта,<br/>передаётся в событиях и /internal/** вызовах."]:::error

  subgraph LEGEND["Легенда"]
    L1["PostgreSQL database"]:::db
    L2["Таблицы"]:::table
    L3["Kafka"]:::kafka
    L4["ClickHouse / Redis"]:::analytics
    L5["Ограничение / риск"]:::error
    L1 ~~~ L2 ~~~ L3 ~~~ L4 ~~~ L5
  end

  style PG fill:#f0fdf4,stroke:#86efac,color:#14532d
  style IDENTITY fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style TENANCY fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style CATALOG fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style PROCUREMENT fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style DOCUMENTS fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style INTAKE fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style MATCHING fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style INVENTORY fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style REGULATORY fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style CAPS fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style INTEGRATION fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style ANALYTICS_DB fill:#ffffff,stroke:#bbf7d0,color:#14532d
  style LEGEND fill:#ffffff,stroke:#d1d5db,color:#111827

```

**PostgreSQL.** Один инстанс, 18 баз. В каждой бизнес-базе есть `outbox_event` и `processed_event`. Схема создаётся Liquibase, Hibernate — `ddl-auto: validate`.

| База | Ключевые таблицы |
|---|---|
| `rdmp_auth` | `organization`, `app_user`, `user_role` |
| `rdmp_restaurant` | `legal_entity`, `restaurant`, `restaurant_branch`, `restaurant_settings` |
| `rdmp_supplier` | `supplier`, `supplier_contact`, `supplier_contract`, `supplier_restaurant`, `supplier_price` |
| `rdmp_product` | `product_category`, `product`, `product_barcode`, `product_marking`, `product_external_mapping` |
| `rdmp_document` | `document`, `document_item`, `document_marking`, `document_file`, `document_status_history`, `document_version` |
| `rdmp_parser` | `parse_attempt` |
| `rdmp_matching` | `match_run`, `match_decision` |
| `rdmp_inventory` | `stock_balance`, `stock_operation`, `stock_operation_item` |
| `rdmp_edo` | `edo_inbox` |
| `rdmp_notification` | `notification` |
| `rdmp_audit` | `audit_entry` |
| `rdmp_integration` | `integration_job`, `sales_import`, `sales_import_line` |
| `rdmp_chz` | `chz_operation` |
| `rdmp_egais` | `egais_request` |
| `rdmp_mercury` | `mercury_vsd` |
| `rdmp_etrn` | `etrn` |
| `rdmp_crypto` | `signature_record` |
| `rdmp_analytics` | `analytics_inbox` |

**Ключевые ограничения.**

- `document_file.content BYTEA` — оригиналы файлов в PostgreSQL. S3/MinIO отсутствует.
- `document` имеет уникальный индекс `(organization_id, source, external_id)` для дедупликации ЭДО.
- `stock_balance` — уникальность `(organization_id, restaurant_id, warehouse_code, product_id)` и `CHECK quantity >= 0`.
- `integration_job` — уникальность `(organization_id, document_id, pos_system)`.
- `analytics_inbox` — `event_id UNIQUE`, lease-поля, `status NEW/SENDING/SENT/FAILED/DEAD`.
- Межбазовых FK и JOIN нет. `organization_id` — логический ключ тенанта.

**ClickHouse.** `analytics_event`: `ReplacingMergeTree(version)`, `PARTITION BY toYYYYMM(event_time)`, `ORDER BY event_id`, TTL 36 месяцев. Дедупликация вставки — `sha256(sorted(event_ids))`; отчёты читают с `FINAL`.

**Redis.** `rdmp:auth:refresh:<sha256>` (auth), кэш каталога/точек/поставщиков (TTL 30 / 10 / 5 минут), rate limiter gateway.

## 12. AS-IS: интеграции

```mermaid
%% RDMP — Integration Architecture (AS-IS)
%% Every external call is directed to mock-provider-service. Real providers are TO-BE only.
flowchart LR
  classDef service fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef mock fill:#faf5ff,stroke:#a855f7,stroke-dasharray:5 5,color:#581c87
  classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87
  classDef infra fill:#f3f4f6,stroke:#6b7280,color:#111827
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
  classDef kafka fill:#ffedd5,stroke:#ea580c,color:#7c2d12

  subgraph ASIS["AS-IS: интеграционные адаптеры"]
    EDO["edo-connection-service<br/>@Scheduled 30 s + POST /sync<br/>CircuitBreaker edoProvider"]:::service
    PARSER["parser-ocr-service<br/>OcrAdapter, timeout 30 s"]:::service
    CRY["crypto-service<br/>CryptoProviderClient, timeout 10 s<br/>без circuit breaker"]:::service
    CHZ["chz-service<br/>ChzClient<br/>сеть вне транзакции"]:::service
    EG["egais-service<br/>EgaisClient"]:::service
    MER["mercuriy-service<br/>@Scheduled 60 s + POST /sync"]:::service
    ETRN["etrn-service<br/>EtrnProviderClient"]:::service
    INTG["integration-service<br/>PosClient, timeout 8 s<br/>CircuitBreaker posExport"]:::service
    DOC["document-service"]:::service
    K[("Kafka")]:::kafka
  end

  MOCK["mock-provider-service :8100"]:::mock

  subgraph MOCKAPI["Эндпоинты mock-provider"]
    M_EDO["/edo/v1/documents<br/>list / get / content / accept / reject"]:::mock
    M_OCR["/ocr/v1/recognize<br/>возвращает пустой текст"]:::mock
    M_CRY["/crypto/v1/sign<br/>/crypto/v1/verify"]:::mock
    M_CHZ["/chz/v1/operations"]:::mock
    M_EG["/egais/v1/requests"]:::mock
    M_MER["/mercury/v1/vsd"]:::mock
    M_ETRN["/etrn/v1/documents"]:::mock
    M_POS["/pos/v1/receipts"]:::mock
    M_AUTH["/oauth/token<br/>не используется AS-IS"]:::error
    M_FAULT["/mock/fault<br/>fault injection"]:::error
  end

  EDO -->|"poll / sync"| M_EDO
  PARSER -->|"OCR fallback"| M_OCR
  CRY -->|"sign / verify"| M_CRY
  CHZ --> M_CHZ
  EG --> M_EG
  MER --> M_MER
  ETRN --> M_ETRN
  INTG -->|"export receipt"| M_POS

  EDO -->|"POST /internal/documents<br/>дедупликация source + externalId"| DOC
  CHZ --> K
  EG --> K
  ETRN -->|"POST /internal/crypto/sign"| CRY
  K --> CHZ
  K --> EG

  subgraph TOBE["TO-BE: реальные провайдеры (не подключены)"]
    R_EDO["ЭДО-оператор"]:::external
    R_OCR["OCR: Tesseract / ABBYY / cloud"]:::external
    R_CSP["CryptoPro / JaCarta"]:::external
    R_CHZ["Честный ЗНАК"]:::external
    R_EG["ЕГАИС / УТМ"]:::external
    R_MER["Меркурий"]:::external
    R_ETRN["Оператор ЭТрН"]:::external
    R_POS["iiko / r_keeper / 1С"]:::external
  end

  M_EDO -. "TO-BE" .-> R_EDO
  M_OCR -. "TO-BE" .-> R_OCR
  M_CRY -. "TO-BE" .-> R_CSP
  M_CHZ -. "TO-BE" .-> R_CHZ
  M_EG -. "TO-BE" .-> R_EG
  M_MER -. "TO-BE" .-> R_MER
  M_ETRN -. "TO-BE" .-> R_ETRN
  M_POS -. "TO-BE" .-> R_POS

  GAP["Пробелы AS-IS:<br/>нет Idempotency-Key во внешних вызовах,<br/>нет reconciliation для UNKNOWN-результата,<br/>таймаут не отличается от неудачи."]:::error

  subgraph LEGEND["Легенда"]
    L1["Сервис-адаптер"]:::service
    L2["Mock-провайдер"]:::mock
    L3["Реальная внешняя система (TO-BE)"]:::external
    L4["Kafka"]:::kafka
    L5["Инфраструктура"]:::infra
    L6["Пробел / риск"]:::error
    L1 ~~~ L2 ~~~ L3 ~~~ L4 ~~~ L5 ~~~ L6
  end

  style ASIS fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
  style MOCKAPI fill:#faf5ff,stroke:#d8b4fe,color:#581c87
  style TOBE fill:#faf5ff,stroke:#d8b4fe,color:#581c87
  style LEGEND fill:#ffffff,stroke:#d1d5db,color:#111827

```

| Интеграция | Сервис | Режим | AS-IS | TO-BE |
|---|---|---|---|---|
| ЭДО | `edo-connection-service` | Polling 30 с + manual sync | mock `/edo/v1/documents`, circuit breaker, дедупликация | Реальный оператор ЭДО, webhooks/идемпотентность |
| OCR | `parser-ocr-service` | Синхронный fallback | mock `/ocr/v1/recognize` возвращает пустой текст; документ уходит в `FAILED` | Tesseract/ABBYY/cloud OCR |
| ЧЗ | `chz-service` | Событие → HTTP | `chz.operation.requested` → mock `/chz/v1/operations` | Реальный Честный ЗНАК, статусы, сверка |
| ЕГАИС | `egais-service` | Событие → HTTP | `egais.operation.requested` → mock `/egais/v1/requests` | ЕГАИС/УТМ, бутылки, порции, декларации |
| Меркурий | `mercuriy-service` | Polling 60 с + manual sync | mock `/mercury/v1/vsd` | Реальный Меркурий, гашение, возвраты |
| ЭТрН | `etrn-service` | HTTP + отдельная подпись | mock `/etrn/v1/documents`; подпись через `crypto-service` | Оператор ЭТрН, XSD, статусы, МЧД |
| Крипто | `crypto-service` | Синхронный | mock `/crypto/v1/sign`, `/crypto/v1/verify` | CryptoPro/JaCarta, `rdmp-signing` |
| POS | `integration-service` | Событие → HTTP | mock `/pos/v1/receipts`, circuit breaker, timeout 8 с | iiko / r_keeper / 1С, отдельные адаптеры |
| OAuth | `mock-provider-service` | — | `/oauth/token` есть, но **не используется**: auth-service выпускает JWT сам | Внешний identity provider |

**Чего нет.**

- `Idempotency-Key` во внешних вызовах.
- Состояния `UNKNOWN` и reconciliation при таймауте.
- Разделения «бизнес-ошибка» и «временная ошибка» на уровне всех адаптеров.
- Единой библиотеки `rdmp-regulatory`; логика повторяется в каждом сервисе.

## 13. AS-IS: развёртывание

```mermaid
%% RDMP — Deployment Architecture (AS-IS)
%% Single Docker Compose project on one host. No Kubernetes, no object storage, no tracing backend.
flowchart TB
  classDef infra fill:#f3f4f6,stroke:#6b7280,color:#111827
  classDef service fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef edge fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
  classDef kafka fill:#ffedd5,stroke:#ea580c,color:#7c2d12
  classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef mock fill:#faf5ff,stroke:#a855f7,stroke-dasharray:5 5,color:#581c87
  classDef error fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
  classDef volume fill:#ecfdf5,stroke:#34d399,color:#065f46

  HOST["Хост Docker Engine<br/>Compose project: rdmp"]:::infra

  subgraph COMPOSE["docker compose"]
    subgraph EDGE["Edge"]
      NG["nginx :8080"]:::infra
      GW["api-gateway :8081"]:::edge
    end

    subgraph APPS["18 бизнес-сервисов (из 20 runtime)"]
      A1["auth :8082"]:::service
      A2["restaurant :8083"]:::service
      A3["supplier :8084"]:::service
      A4["product :8085"]:::service
      A5["document :8086"]:::service
      A6["parser-ocr :8087"]:::service
      A7["matching :8088"]:::service
      A8["inventory :8089"]:::service
      A9["edo-connection :8090"]:::service
      A10["notification :8091"]:::service
      A11["audit :8092"]:::service
      A12["integration :8093"]:::service
      A13["chz :8094"]:::service
      A14["egais :8095"]:::service
      A15["mercuriy :8096"]:::service
      A16["crypto :8097"]:::service
      A17["etrn :8098"]:::service
      A18["analytics :8099"]:::service
    end

    MOCK["mock-provider :8100<br/>тестовый двойник"]:::mock

    subgraph INFRA["Infrastructure containers"]
      PG[("postgres:16-alpine<br/>:5432")]:::storage
      REDIS[("redis:7-alpine<br/>:6379")]:::storage
      KAFKA[("apache/kafka:3.8.1 KRaft<br/>:9092")]:::kafka
      KINIT["kafka-init<br/>create-topics.sh<br/>exit 0"]:::infra
      CH[("clickhouse-server:24.8<br/>:8123 / :9000")]:::storage
      PROM["prometheus:v2.54.1<br/>:9090"]:::infra
      GRAF["grafana:11.2.0<br/>:3000"]:::infra
    end

    subgraph VOLUMES["Named volumes"]
      V1[("postgres-data")]:::volume
      V2[("redis-data")]:::volume
      V3[("kafka-data")]:::volume
      V4[("clickhouse-data")]:::volume
      V5[("prometheus-data")]:::volume
      V6[("grafana-data")]:::volume
    end
  end

  BUILD["infra/Dockerfile<br/>ARG SERVICE<br/>mvn -pl services/SERVICE -am package"]:::infra

  HOST --> COMPOSE
  NG --> GW
  GW -->|"18 маршрутов /api/v1/**"| APPS

  APPS --> PG
  APPS --> KAFKA
  GW --> REDIS
  A1 --> REDIS
  A2 --> REDIS
  A3 --> REDIS
  A4 --> REDIS
  A18 --> CH
  A6 & A9 & A12 & A13 & A14 & A15 & A16 & A17 -. "внешние API" .-> MOCK

  KAFKA --> KINIT
  PROM -. "scrape 20 сервисов" .-> COMPOSE
  GRAF --> PROM

  PG --- V1
  REDIS --- V2
  KAFKA --- V3
  CH --- V4
  PROM --- V5
  GRAF --- V6

  BUILD -. "образы сервисов" .-> COMPOSE

  ABSENT["Отсутствует в AS-IS:<br/>Kubernetes, S3/MinIO, Loki, OpenTelemetry,<br/>отдельный scheduler, service mesh"]:::error

  subgraph LEGEND["Легенда"]
    L1["Runtime-сервис"]:::service
    L2["Edge"]:::edge
    L3["Kafka"]:::kafka
    L4["PostgreSQL / ClickHouse"]:::storage
    L5["Mock"]:::mock
    L6["Инфраструктура"]:::infra
    L7["Ограничение"]:::error
    L1 ~~~ L2 ~~~ L3 ~~~ L4 ~~~ L5 ~~~ L6 ~~~ L7
  end

  style COMPOSE fill:#f8fafc,stroke:#cbd5e1,color:#111827
  style EDGE fill:#f0f9ff,stroke:#bae6fd,color:#0c4a6e
  style APPS fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
  style INFRA fill:#f9fafb,stroke:#d1d5db,color:#111827
  style VOLUMES fill:#f0fdf4,stroke:#bbf7d0,color:#14532d
  style LEGEND fill:#ffffff,stroke:#d1d5db,color:#111827

```

- **Один хост, один Compose-проект `rdmp`.** Kubernetes, service mesh и отдельный scheduler отсутствуют.
- **Образы:** общий `infra/Dockerfile`, `ARG SERVICE`, сборка `mvn -pl services/${SERVICE} -am -DskipTests package`, runtime — `eclipse-temurin:17-jre-jammy`.
- **Порты:** Nginx `:8080`, gateway `:8081`, сервисы `:8082–:8100`, PostgreSQL `:5432`, Redis `:6379`, Kafka `:9092`, ClickHouse `:8123/:9000`, Prometheus `:9090`, Grafana `:3000`.
- **Тома:** `postgres-data`, `redis-data`, `kafka-data`, `clickhouse-data`, `prometheus-data`, `grafana-data`.
- **Порядок старта:** приложения ждут healthy PostgreSQL, Kafka, Redis и успешного `kafka-init` (создание топиков). `analytics-service` дополнительно ждёт ClickHouse.
- **Healthcheck:** `/actuator/health`; gateway — `/actuator/health/readiness` с fallback.
- **Ограничения памяти не заданы.** По `AI_CONTEXT.md` все 20 JVM не помещаются в 7.675 GiB Docker VM одновременно; рекомендуются профили и поэтапный запуск.
- **Отсутствует:** S3/MinIO, Loki, OpenTelemetry, трассировка, отдельный планировщик.

## 14. AS-IS: надёжность, идемпотентность, безопасность

### Надёжность

| Механизм | Реализация |
|---|---|
| Outbox | `NEW → SENDING → SENT`; ошибка → `FAILED` с backoff; после 10 попыток → `DEAD`; stale-lock recovery 120 с |
| Consumer retry | 3 попытки 1/4/16 с; затем `.DLT`; `commitRecovered=true` |
| Идемпотентность | `processed_event (event_id, consumer)`; уникальные ключи домена; проверка ожидаемого статуса |
| Конкурентность | `FOR UPDATE` для списания, `ON CONFLICT DO UPDATE` для прихода, `@Version` для агрегатов, `FOR UPDATE SKIP LOCKED` для очередей |
| Дубликаты | At-least-once; consumer обязан дедуплицировать; exactly-once не заявляется |
| Внешние сбои | Circuit breaker в EDO/POS; таймауты; но нет reconciliation и `UNKNOWN` |

### Безопасность

| Аспект | AS-IS | Ограничение |
|---|---|---|
| Пользовательский JWT | HS256, общий `RDMP_JWT_SECRET` | Нет RS256/JWKS, ротации ключей |
| Tenant | `organization_id` из проверенного JWT, `TenantContext` | Заголовок тенанта от публичного клиента не принимается |
| Межсервисные вызовы | `X-Internal-Token`, constant-time сравнение | Один статический секрет на все сервисы |
| Rate limit | Redis, `/api/v1/auth/**`, 20 rps / burst 40 | Только auth; остальные маршруты не лимитируются |
| Circuit breaker | document, inventory, analytics в gateway; EDO; POS | Не на всех внешних вызовах |
| Аудит | `audit.event` → `audit-service` | В AS-IS пишет только `document-service` |
| Секреты | Переменные окружения Compose | Нет vault/secret manager |

### Наблюдаемость

- Метрики: Micrometer → `/actuator/prometheus`; Prometheus скрапит все 20 сервисов; Grafana — один дашборд `rdmp-overview.json`.
- Логи: корреляция через `X-Correlation-Id` и MDC; централизованного сбора логов нет.
- Трассировка: отсутствует.
- Алерты: не настроены.

## 15. AS-IS → TO-BE: расхождения и решения

**Целевые 16 сервисов:** `api-gateway`, `tenant-service`, `catalog-service`, `procurement-service`, `document-service`, `intake-service`, `matching-service`, `inventory-service`, `integration-service`, `chz-service`, `egais-service`, `mercury-service`, `etrn-service`, `notification-service`, `audit-service`, `analytics-service`.

**Сопоставление AS-IS → TO-BE.**

| AS-IS | TO-BE | Статус |
|---|---|---|
| `auth-service` + `restaurant-service` | `tenant-service` | Partially Implemented |
| `product-service` | `catalog-service` | Partially Implemented |
| `supplier-service` | `procurement-service` | Partially Implemented |
| `parser-ocr-service` + `edo-connection-service` | `intake-service` | Partially Implemented |
| `crypto-service` | библиотека `rdmp-signing` | Заменяется |
| Остальные 12 (кроме `mock-provider-service`) | одноимённые целевые сервисы | Partially / Implemented |
| `mock-provider-service` | не входит в целевые 16 | Mock, тестовый двойник |

**Главные расхождения.**

| Область | AS-IS | TO-BE |
|---|---|---|
| Число runtime-сервисов | 20 | 16 |
| Статусы документа | 10 | 5 (`DRAFT`, `APPROVED`, `POSTED`, `REJECTED`, `ARCHIVED`) |
| Проведение | `document.approved` — веерный триггер; `EXPORTED` по `integration.completed` | `POSTED` по факту складского движения; read model |
| Файлы | PostgreSQL `BYTEA` | S3/MinIO + `fileKey` |
| Аналитика | inbox + lease + batch | inbox + lease + batch (совпадает) |
| Складские события | `inventory.stock-movement.posted` | то же семейство, но с `failed`/`overdue` и полным набором операций |
| Matching | `document.matching.*` | `matching.run.completed` |
| Идемпотентность внешних вызовов | нет | `Idempotency-Key` |
| Reconciliation | нет | обязательна для `UNKNOWN` |
| JWT | HS256 | RS256/JWKS |
| Межсервисная аутентификация | internal token | OAuth2 client credentials / mTLS |
| Retry | рабочий 1/4/16 с + DLT | то же (документация §19 устарела) |
| Предусловия ETRN/EGAIS | нет | `receipt_candidate` + `receipt_precondition` |
| `document_operation_view` | нет | read model |

**Решения, объясняющие текущее состояние:** [architecture-decisions.md](decisions/architecture-decisions.md). Полная таблица статусов: [architecture-status.md](architecture-status.md).

## 16. Навигация, ограничения и рекомендации

### Состав документации

| Файл | Назначение |
|---|---|
| [README.md](README.md) | Входная страница, AS-IS и TO-BE, все разделы |
| [architecture-status.md](architecture-status.md) | Таблица Component / AS-IS / TO-BE / Evidence / Notes |
| [decisions/architecture-decisions.md](decisions/architecture-decisions.md) | 12 архитектурных решений |
| [glossary.md](glossary.md) | Термины |
| [01-system-context.mmd](diagrams/01-system-context.mmd) | Контекст системы |
| [02-container-architecture.mmd](diagrams/02-container-architecture.mmd) | Контейнеры и сервисы |
| [03-service-components.mmd](diagrams/03-service-components.mmd) | Внутреннее устройство сервиса |
| [04-document-lifecycle.mmd](diagrams/04-document-lifecycle.mmd) | Жизненный цикл документа |
| [05-kafka-event-flow.mmd](diagrams/05-kafka-event-flow.mmd) | Kafka-потоки |
| [06-data-architecture.mmd](diagrams/06-data-architecture.mmd) | Данные и хранилища |
| [07-deployment-architecture.mmd](diagrams/07-deployment-architecture.mmd) | Развёртывание |
| [08-integration-architecture.mmd](diagrams/08-integration-architecture.mmd) | Внешние интеграции |

### Ограничения документа

- Диаграммы отражают AS-IS на дату аудита. При изменении кода их нужно обновлять вместе с `architecture-status.md`.
- Диаграммы не показывают каждый REST-эндпоинт и каждое поле события: для этого есть код и `system-design.md`.
- Цвета и легенды унифицированы, но GitHub отображает Mermaid по-своему; файлы `.mmd` — источник истины.
- Оценки памяти и производительности не приводятся как измеренные.

### Рекомендации по развитию (без изменения кода в этом аудите)

1. **Синхронизировать документацию с кодом:** обновить `system-design.md` §19 по retry, analytics inbox и именам складских событий.
2. **Закрыть регуляторный разрыв:** добавить `Idempotency-Key`, состояние `UNKNOWN` и reconciliation для внешних операций.
3. **Довести целевую модель документа:** ввести `POSTED`/`ARCHIVED` и read model `document_operation_view`, не смешивая их с регуляторными статусами.
4. **Усилить безопасность:** RS256/JWKS, OAuth2 client credentials или mTLS, per-service identity.
5. **Добавить интеграционные и конкурентные тесты:** Testcontainers для репозиториев, Outbox, Kafka, DLT; два одновременных подтверждения и списания.
6. **Добавить object storage:** S3/MinIO и `fileKey` вместо `BYTEA`, когда объём файлов станет значимым.
7. **Настроить наблюдаемость:** алерты на `DEAD` outbox, рост `.DLT`, лаг consumer, `FAILED` регуляторных операций.
8. **Управлять ресурсами:** Compose-профили и memory limits, чтобы группы можно было запускать предсказуемо.
