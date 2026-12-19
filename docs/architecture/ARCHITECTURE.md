# Target Architecture (MVP)

This is the architecture I will build in 6 weeks. It is the original design with the fixes from the [review](ARCHITECTURE_REVIEW.md) applied. Deferred components are shown dashed.

## 1. System context

```mermaid
flowchart TD
    U[Browser] -->|HTTPS| DNS[Domain / DNS]
    DNS --> NG[Nginx<br/>TLS termination, reverse proxy]
    NG -->|/| FE[Next.js app<br/>storefront + /admin]
    NG -->|/api| GW[Spring Cloud Gateway]
    FE -->|server-side calls| GW

    GW --> US[User/Auth Service]
    GW --> CS[Catalog Service]
    GW --> CA[Cart Service]
    GW --> OS[Order Service]
    GW --> IS[Inventory Service]
    GW --> PS[Payment Service]

    US --> PG1[(user_db)]
    CS --> PG2[(catalog_db)]
    CS -.cache.-> R[(Redis)]
    CA --> R
    GW -.rate limit.-> R
    OS --> PG3[(order_db)]
    IS --> PG4[(inventory_db)]
    PS --> PG5[(payment_db)]
    NS[Notification Service] --> PG6[(notification_db)]

    OS <-->|commands / events| K{{Kafka}}
    IS <--> K
    PS <--> K
    US --> K
    K --> NS
    NS --> SMTP[Mailpit dev / SMTP provider prod]

    PS --> PE[Payment engine module]
    PE --> SIM[Simulator provider]
    PE --> RZ[Razorpay/Stripe adapter - test mode]
    RZ -. webhook .-> NG

    classDef later stroke-dasharray: 5 5;
```

All services except the gateway are **Spring MVC**; the gateway is **Spring Cloud Gateway (WebFlux)**. Services talk to each other by Docker DNS name (`http://catalog-service:8080`).

## 2. Services

| Service | Responsibility | Data | Publishes | Consumes |
|---|---|---|---|---|
| api-gateway | Routing, JWT validation, rate limit, CORS, correlation ID, request log | Redis (rate limit) | - | - |
| user-service | Register, login, refresh rotation, roles, profile, lockout, JWKS | user_db | `UserRegistered`, `PasswordResetRequested` | - |
| catalog-service | Products, categories, search, filters, pricing | catalog_db, Redis cache | - | - |
| cart-service | Cart CRUD, totals, guest merge | Redis | - | - |
| order-service | Order lifecycle, saga orchestrator, history | order_db | commands to inventory/payment, `Order*` events | inventory/payment events |
| inventory-service | Stock, reserve/release/commit | inventory_db | `StockReserved`, `StockReservationFailed`, `StockReleased` | inventory commands |
| payment-service | Payment state machine, provider adapters, webhooks | payment_db | `PaymentCompleted`, `PaymentFailed` | payment commands |
| notification-service | Emails | notification_db | - | `UserRegistered`, `Order*`, `Payment*` |

Post-launch: promotion-service, review-service.

### Request path

`Browser -> Nginx -> Gateway (validate JWT, rate limit, add X-Correlation-Id) -> service (re-validate JWT, @PreAuthorize)`.

Public routes: `POST /auth/login|register|refresh`, `GET /products/**`, `POST /payments/webhooks/**` (signature-verified).

### API routing

```
/api/v1/auth/**       -> user-service
/api/v1/users/**      -> user-service
/api/v1/products/**   -> catalog-service
/api/v1/categories/** -> catalog-service
/api/v1/cart/**       -> cart-service
/api/v1/orders/**     -> order-service
/api/v1/inventory/**  -> inventory-service   (admin + availability reads)
/api/v1/payments/**   -> payment-service
```

## 3. Data ownership (database per service)

One PostgreSQL server, one database + one user per service (least privilege). **No cross-database queries.** Flyway migrations live in each service (`src/main/resources/db/migration`); `spring.jpa.hibernate.ddl-auto=validate`.

Core tables (starting point; refine while building):

| Service | Tables |
|---|---|
| user | `users`, `roles`/`user_roles`, `refresh_tokens` (hashed, family id, revoked, expires_at), `login_attempts`/lockout columns, `audit_events` |
| catalog | `categories`, `products` (price numeric, currency, `search_vector tsvector`, GIN index), `product_images` |
| inventory | `stock_items` (product_id, available, reserved, `version`), `stock_reservations` (order_id, product_id, qty, status, expires_at), `outbox_events`, `processed_messages` |
| order | `orders` (status, total, currency, idempotency_key unique, user_id), `order_items` (price snapshot), `order_status_history`, `saga_state`, `outbox_events`, `processed_messages` |
| payment | `payments` (order_id, status, amount, provider, provider_ref, idempotency_key unique), `payment_attempts`, `webhook_events` (provider_event_id unique), `outbox_events`, `processed_messages` |
| notification | `notifications` (type, recipient, status, attempts), `processed_messages` |

Money: `NUMERIC(12,2)` / `BigDecimal` + currency code. Never `double`.

## 4. Communication

**Synchronous (REST via OpenFeign):** Order -> Catalog (price/validation), Order -> Cart (read cart), Frontend -> Inventory (availability). Wrap in Resilience4j (timeout, retry on idempotent GETs, circuit breaker).

**Asynchronous (Kafka):** everything in the saga and notifications.

### Topics

| Topic | Messages | Key |
|---|---|---|
| `user.events` | `UserRegistered`, `PasswordResetRequested`, `UserDeleted` | userId |
| `inventory.commands` | `ReserveStock`, `ReleaseStock`, `CommitStock` | orderId |
| `inventory.events` | `StockReserved`, `StockReservationFailed`, `StockReleased` | orderId |
| `payment.commands` | `InitiatePayment`, (later `RefundPayment`) | orderId |
| `payment.events` | `PaymentCompleted`, `PaymentFailed` | orderId |
| `order.events` | `OrderPlaced`, `OrderConfirmed`, `OrderCancelled`, `OrderShipped`, `OrderDelivered` | orderId |
| `<topic>.DLT` | poison messages after retries | same |

Message envelope (JSON):

```json
{
  "eventId": "uuid",
  "type": "StockReserved",
  "version": 1,
  "occurredAt": "2025-01-01T10:00:00Z",
  "correlationId": "uuid",
  "payload": { }
}
```

Rules: producers use the **transactional outbox**; consumers are **idempotent** (`processed_messages`); retries use backoff then DLT; payload changes are additive only.

## 5. Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> INVENTORY_RESERVED: StockReserved
    PENDING --> CANCELLED: StockReservationFailed
    INVENTORY_RESERVED --> PAYMENT_PENDING: InitiatePayment sent
    PAYMENT_PENDING --> CONFIRMED: PaymentCompleted
    PAYMENT_PENDING --> CANCELLED: PaymentFailed / timeout
    CONFIRMED --> SHIPPED: admin action
    SHIPPED --> DELIVERED: admin action
    CONFIRMED --> CANCELLED: customer cancel (before ship)
    DELIVERED --> [*]
    CANCELLED --> [*]
```

Every transition is validated in code (an enum-based state machine) and recorded in `order_status_history`. Illegal transitions throw.

## 6. Order saga (orchestrated)

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant O as Order Service
    participant K as Kafka
    participant I as Inventory
    participant P as Payment
    participant N as Notification

    FE->>O: POST /orders (Idempotency-Key)
    O->>O: validate, fetch prices (Catalog), save PENDING + outbox(ReserveStock)
    O-->>FE: 201 PENDING
    O->>K: ReserveStock
    K->>I: ReserveStock
    I->>I: lock row, reserve (optimistic version)
    I->>K: StockReserved / StockReservationFailed
    K->>O: StockReserved
    O->>O: INVENTORY_RESERVED -> PAYMENT_PENDING + outbox(InitiatePayment)
    O->>K: InitiatePayment
    K->>P: InitiatePayment
    P->>P: create payment, call provider
    Note over FE,P: Frontend completes payment via provider checkout
    P->>K: PaymentCompleted (after webhook)
    K->>O: PaymentCompleted
    O->>O: CONFIRMED + outbox(CommitStock, OrderConfirmed)
    K->>N: OrderConfirmed -> email
```

Compensation: on `StockReservationFailed` -> cancel; on `PaymentFailed` or timeout -> `ReleaseStock` + cancel. A scheduled job expires stale `PAYMENT_PENDING` orders and stale reservations.

The frontend learns the final status by **polling** `GET /orders/{id}` (MVP). SSE/WebSocket is an optional extra.

## 7. Payment service internals

```mermaid
flowchart LR
    API[REST + webhook controllers] --> SVC[PaymentService]
    SVC --> SM[Payment state machine]
    SVC --> PI[PaymentProvider interface]
    PI --> SIM[SimulatorProvider]
    PI --> RZ[RazorpayProvider]
    SVC --> OB[(Outbox)]
```

States: `INITIATED -> PENDING -> SUCCEEDED | FAILED`, later `REFUNDED`. Idempotency: unique `idempotency_key`; webhook handler dedupes on `provider_event_id`; webhook signature is verified before anything else. The simulator provides deterministic outcomes (e.g. amount ending `.99` fails) and a dev-only "complete payment" endpoint so you can test without a real provider.

## 8. Security

| Concern | Design |
|---|---|
| Passwords | BCrypt (cost 10-12) |
| Tokens | Access JWT (10-15 min, RS256), refresh token (opaque random, stored **hashed**, rotated every use, reuse detection revokes the family) |
| Validation | Gateway + every service validate JWT via JWKS; roles `CUSTOMER`, `ADMIN` enforced with `@PreAuthorize` |
| Browser | Refresh token in HttpOnly cookie; access token in memory; CORS restricted to your domain |
| Abuse | Redis rate limits; account lockout after N failed logins; generic login error messages |
| Input | Jakarta Validation on all DTOs; never expose entities |
| Secrets | Env vars / `.env` (git-ignored); never committed; separate per environment |
| Transport | HTTPS at Nginx; internal network not published to host |
| DB | Per-service credentials, least privilege |
| Payments | No card data touches your system (hosted checkout) |

### 8a. Privacy and trust (see [TRUST_PRINCIPLES](../TRUST_PRINCIPLES.md))

| Concern | Design |
|---|---|
| Data minimisation | Only fields in the data inventory; new personal-data column = inventory + Privacy Policy update in the same PR |
| Card data | Never reaches our systems (hosted checkout) |
| User rights | `GET /api/v1/users/me/export`, `DELETE /api/v1/users/me` (user-service orchestrates anonymisation; order/payment records keep only legally required data with the user link removed; emits `UserDeleted` so other services purge) |
| Totals | Order Service computes and stores the total (items, discounts, shipping, tax); Payment amount must equal it; the browser never supplies prices or totals |
| Logs | Masked PII, 30-day retention, no tokens/passwords/bodies |
| Events | IDs, not personal data, where possible |
| Consent | `consent_v1` first-party cookie, optional scripts gated ([spec](COOKIE_CONSENT_SPEC.md)) |
| Reviews | Not in MVP; later verified-purchase only |
| Refunds | **MVP: manual** via provider dashboard, recorded on the order by an admin; automated refunds (`RefundPayment` command, `PaymentRefunded` event) are post-launch. A paid order cancelled before shipping therefore creates a "refund due" flag for admin |

New event: `UserDeleted` on `user.events`.

## 9. Infrastructure

Docker Compose with profiles:

- `core`: nginx, postgres, redis, kafka (KRaft), mailpit, all services, frontend
- `obs`: prometheus, grafana (later loki, jaeger)

Only Nginx publishes ports 80/443. Postgres/Redis/Kafka are on an internal network. Each service has a multi-stage Dockerfile (Maven build -> JRE 17 runtime), a health check (`/actuator/health`), non-root user and memory limit.

Production target: single VPS (>= 8 GB RAM), Docker Compose, Nginx + Let's Encrypt (certbot), automated deploy from GitHub Actions over SSH, DB backups with `pg_dump` cron.

Nginx later demonstrates upstream load balancing by running 2 instances of a service.

## 10. Observability

- **MVP:** Spring Boot Actuator + Micrometer -> Prometheus -> Grafana dashboards (JVM, HTTP latency/error rate, Kafka consumer lag, DB pool). Structured JSON logs including `correlationId` and `userId`. The gateway creates `X-Correlation-Id`; services copy it into MDC and into Kafka message headers/envelope.
- **Post-launch:** Loki for log aggregation, OpenTelemetry + Jaeger for traces.

## 11. CI/CD

GitHub Actions (path-filtered per service):

```
push/PR -> detect changed paths -> mvn verify (unit + Testcontainers) -> docker build -> (main) push image -> SSH deploy compose pull/up -> smoke test
```

Frontend: `npm ci`, lint, type-check, build.

## 12. Repository layout

```
ecommerce-platform/
├── frontend/                  # single Next.js app (storefront + /admin)
├── backend/
│   ├── pom.xml                # parent POM (dependency/plugin versions only)
│   ├── event-contracts/       # shared event DTOs only
│   ├── api-gateway/
│   └── services/
│       ├── user-service/
│       ├── catalog-service/
│       ├── cart-service/
│       ├── order-service/
│       ├── inventory-service/
│       ├── payment-service/
│       └── notification-service/
├── infrastructure/
│   ├── docker/                # docker-compose.yml, .env.example
│   ├── nginx/
│   ├── prometheus/
│   ├── grafana/
│   └── kubernetes/            # post-launch
├── docs/
│   ├── architecture/  adr/  api/  database/  journal/
├── scripts/
├── .github/workflows/
└── README.md
```

Each service is its own Maven project (own `pom.xml` inheriting the parent) - **not** one giant app.

## 13. Package structure inside a service (suggested)

```
com.<you>.ecommerce.order
├── api            # controllers, request/response DTOs, exception handler
├── domain         # entities, enums, state machine, domain services
├── application    # use-case services, @Transactional boundaries
├── infrastructure # repositories, Feign clients, Kafka producers/consumers, outbox
└── config
```

Keep controllers thin, put rules in the domain, never return JPA entities from controllers.
