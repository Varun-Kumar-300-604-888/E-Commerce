# Target Architecture (MVP)

This document describes the MVP architecture. It is the original design with the fixes from the [review](ARCHITECTURE_REVIEW.md) applied. Components deferred past launch are listed in the [backlog](../BACKLOG.md).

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

```

All services except the gateway are **Spring MVC**; the gateway is **Spring Cloud Gateway (WebFlux)**. Services talk to each other by Docker DNS name (`http://catalog-service:8080`).

### Frontend communication paths

| Path | Used for |
|---|---|
| Browser -> Nginx -> Next.js | Page requests (server-rendered storefront and `/admin`) |
| Next.js server (server components) -> Gateway | Public reads such as product lists and detail pages |
| Browser -> Nginx `/api` -> Gateway | Authenticated client-side calls (cart, checkout, orders) with the access token in the `Authorization` header |
| Browser -> Next.js route handlers (`/api/auth/*` in the Next.js app) | Thin BFF for the refresh-token cookie: login, refresh and logout are proxied to user-service and the refresh token is set or cleared as an HttpOnly cookie |

The Nginx rule is: `/api/v1/**` goes to the gateway, `/api/auth/**` (BFF) and everything else goes to Next.js. The browser never talks to a service other than through the gateway.

## 2. Services

| Service | Responsibility | Data | Publishes | Consumes |
|---|---|---|---|---|
| api-gateway | Routing, JWT validation, rate limit, CORS, correlation ID, request log | Redis (rate limit) | - | - |
| user-service | Register, login, refresh rotation, roles, profile, lockout, JWKS | user_db | `UserRegistered`, `PasswordResetRequested` | - |
| catalog-service | Products, categories, search, filters, pricing | catalog_db, Redis cache | - | - |
| cart-service | Cart CRUD, indicative totals (display only), guest merge | Redis | - | - |
| order-service | Order lifecycle, **authoritative totals**, saga orchestrator, history, cancellation | order_db | commands to inventory/payment, `Order*` events | inventory/payment events |
| inventory-service | Stock, reserve/release/commit | inventory_db | `StockReserved`, `StockReservationFailed`, `StockReleased` | inventory commands |
| payment-service | Payment state machine, provider adapters, webhooks, manual refund recording | payment_db | `PaymentCompleted`, `PaymentFailed`, `PaymentRefunded` | payment commands |
| notification-service | Emails | notification_db | - | `UserRegistered`, `PasswordResetRequested`, `Order*`, `Payment*` |

The cart total is a display convenience. The Order Service recomputes every line price from the Catalog Service at order creation and its total is the only one that is charged.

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
| user | `users`, `roles`/`user_roles`, `refresh_tokens` (hashed, family id, revoked, expires_at), `password_reset_tokens` (hashed, expires_at, used_at), `login_attempts`/lockout columns, `audit_events` |
| catalog | `categories`, `products` (price numeric, currency, `search_vector tsvector`, GIN index), `product_images` |
| inventory | `stock_items` (product_id, available, reserved, `version`), `stock_reservations` (order_id, product_id, qty, status, expires_at), `outbox_events`, `processed_messages` |
| order | `orders` (status, total, currency, idempotency_key unique, user_id nullable after account deletion, `refund_due` boolean), `order_items` (price snapshot), `order_status_history`, `saga_state`, `outbox_events`, `processed_messages` |
| payment | `payments` (order_id, status, amount, provider, provider_ref, idempotency_key unique), `payment_attempts`, `refunds` (see section 7), `webhook_events` (provider_event_id unique), `outbox_events`, `processed_messages` |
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
| `payment.events` | `PaymentCompleted`, `PaymentFailed`, `PaymentRefunded` | orderId |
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

Rules: producers use the **transactional outbox**; consumers are **idempotent** (`processed_messages`); retries use backoff then DLT.

### Event contract versioning

- Message classes live only in `backend/event-contracts`; services depend on that module, never on each other.
- `version` in the envelope identifies the payload schema of that `type`.
- **Compatible changes** (stay on the same version): adding an optional field, adding a new event type. Consumers ignore unknown fields (`FAIL_ON_UNKNOWN_PROPERTIES=false`).
- **Breaking changes** (removing/renaming a field, changing its type or meaning): publish a new `version`, run producer and consumers side by side (producer emits both or consumers accept both) until every consumer is upgraded, then remove the old version in a later release.
- A change to `event-contracts` triggers the CI of every service that depends on it.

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

### Cancellation and refund states

`CANCELLED` always carries a reason (`OUT_OF_STOCK`, `PAYMENT_FAILED`, `PAYMENT_TIMEOUT`, `CUSTOMER_REQUEST`, `ADMIN`). Whether money is owed depends on the payment state at the time:

| Order cancelled while | Payment state | Result |
|---|---|---|
| `PENDING`, `INVENTORY_RESERVED` | none | Stock released; nothing to refund |
| `PAYMENT_PENDING` (failure/timeout) | `FAILED` or `PENDING` | Stock released; if the provider later reports success, the payment is flagged for refund (late-payment case) |
| `CONFIRMED` (customer or admin cancel before shipping) | `SUCCEEDED` | Stock released; `orders.refund_due = true` |
| `SHIPPED` / `DELIVERED` | `SUCCEEDED` | Cannot be cancelled; handled as a return (see the [refund policy](../legal/REFUND_POLICY.md)) |

`refund_due` is cleared when an admin records the refund (section 7). Customer cancellation is available from *My orders* while the order is `CONFIRMED` or earlier.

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

### Failure handling

| Situation | Behaviour |
|---|---|
| `StockReservationFailed` | Order -> `CANCELLED(OUT_OF_STOCK)`; no compensation needed |
| `PaymentFailed` | Send `ReleaseStock`; order -> `CANCELLED(PAYMENT_FAILED)` |
| No payment result within the payment window (default 15 min) | Scheduled job in Order Service sends `ReleaseStock`; order -> `CANCELLED(PAYMENT_TIMEOUT)` |
| Reservation never committed or released | Inventory expires reservations past `expires_at` and emits `StockReleased` |
| Consumer throws | Retry with exponential backoff (e.g. 1s, 5s, 30s), then publish to `<topic>.DLT`; the DLT is monitored |
| Duplicate message | Ignored via `processed_messages` (same transaction as the state change) |
| Outbox publisher crashes | Unsent rows stay in `outbox_events`; the publisher resumes from them (at-least-once) |
| Late `PaymentCompleted` after cancellation | Order stays `CANCELLED`, `refund_due = true` |
| Catalog/Cart call fails during order creation | Resilience4j timeout/retry/circuit breaker, then HTTP 503 to the client; no order is created |

The frontend obtains the final status by **polling** `GET /orders/{id}` (MVP). SSE/WebSocket is an optional extra.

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

States: `INITIATED -> PENDING -> SUCCEEDED | FAILED`, then `PARTIALLY_REFUNDED` or `REFUNDED` once refunds are recorded. Idempotency: unique `idempotency_key`; webhook handler dedupes on `provider_event_id`; webhook signature is verified before anything else. The simulator provides deterministic outcomes (e.g. amount ending `.99` fails) and a dev-only "complete payment" endpoint so flows can be tested without a real provider.

### Manual refund recording (MVP)

In the MVP a refund is issued by an admin in the payment provider's dashboard and then **recorded** in the system. Automated refunds are post-launch.

`refunds` table (payment_db):

| Column | Meaning |
|---|---|
| `id` | UUID |
| `payment_id` | Original payment (FK) |
| `order_id` | Order the refund belongs to |
| `amount`, `currency` | Refunded amount; must be `> 0` and `<=` payment amount minus earlier refunds |
| `status` | `RECORDED` (MVP). Post-launch: `REQUESTED`, `PROCESSING`, `SUCCEEDED`, `FAILED` for automated refunds |
| `provider_refund_ref` | Refund ID from the provider dashboard (unique) |
| `reason` | `CUSTOMER_CANCEL`, `RETURN`, `OUT_OF_STOCK`, `LATE_PAYMENT`, `OTHER` + free text |
| `refunded_at` | When the provider issued it |
| `recorded_by` | Admin user ID |
| `created_at` | When it was recorded |

Rules:
- Endpoint: `POST /api/v1/payments/{paymentId}/refunds` (role `ADMIN`).
- Payment status becomes `REFUNDED` when total refunds equal the payment amount, otherwise `PARTIALLY_REFUNDED`.
- Recording the refund emits `PaymentRefunded` on `payment.events`; Order Service clears `refund_due` and Notification sends the refund email.
- Admin order view lists orders with `refund_due = true` so none is forgotten.
- Every recording is written to the audit log.

## 8. Security

| Concern | Design |
|---|---|
| Passwords | BCrypt (cost 10-12) |
| Tokens | Access JWT (10-15 min, RS256), refresh token (opaque random, stored **hashed**, rotated every use, reuse detection revokes the family) |
| Validation | Gateway + every service validate JWT via JWKS; roles `CUSTOMER`, `ADMIN` enforced with `@PreAuthorize` |
| Browser | Refresh token in HttpOnly cookie set by the Next.js BFF; access token in memory; CORS restricted to the site's own domain |
| Password reset | User requests a reset by email; user-service always responds identically (no account enumeration); a single-use random token is stored **hashed** with a 30-minute expiry in `password_reset_tokens`; `PasswordResetRequested` goes to Notification which emails the link; completing the reset revokes all refresh tokens; the endpoint is rate limited |
| Abuse | Redis rate limits; account lockout after N failed logins; generic login error messages |
| Input | Jakarta Validation on all DTOs; never expose entities |
| Secrets | Env vars / `.env` (git-ignored); never committed; separate per environment |
| Transport | HTTPS at Nginx; internal network not published to host |
| DB | Per-service credentials, least privilege |
| Payments | No card data touches our systems (hosted checkout) |

### 8a. Privacy and trust (see [TRUST_PRINCIPLES](../TRUST_PRINCIPLES.md))

| Concern | Design |
|---|---|
| Data minimisation | Only fields in the data inventory; new personal-data column = inventory + Privacy Policy update in the same PR |
| Card data | Never reaches our systems (hosted checkout) |
| User rights | Access/export: `GET /api/v1/users/me/export`. Correction: `PUT /api/v1/users/me` (name, email with re-verification) and the profile page. Deletion: `DELETE /api/v1/users/me` (see the deletion table below) |
| Totals | Order Service computes and stores the total (items, discounts, shipping, tax); Payment amount must equal it; the browser never supplies prices or totals |
| Logs | Masked PII, 30-day retention, no tokens/passwords/bodies. Logs carry the opaque `userId` (UUID) only, which is pseudonymous personal data and is listed in the data inventory; emails, names, addresses and phone numbers are never logged |
| Events | IDs, not personal data, where possible |
| Consent | `consent_v1` first-party cookie, optional scripts gated ([spec](COOKIE_CONSENT_SPEC.md)) |
| Reviews | Not in MVP; later verified-purchase only |
| Refunds | **MVP: manual** via the provider dashboard, then recorded by an admin ([section 7](#manual-refund-recording-mvp)); automated refunds (`RefundPayment` command) are post-launch. A paid order cancelled before shipping sets `refund_due` |

New event: `UserDeleted` on `user.events`.

#### Account deletion across services

`DELETE /api/v1/users/me` requires password confirmation, anonymises the user row (email and name replaced by tombstones, credentials and tokens deleted) and, in the same transaction, writes `UserDeleted` to the outbox. Each consumer handles it idempotently:

| Service | Action on `UserDeleted` |
|---|---|
| order-service | Set `orders.user_id` to null; keep order, items and the shipping-address snapshot only for the legal retention period, then purge. Block deletion while an order is `PENDING`...`SHIPPED` |
| payment-service | Keep payment and refund records for the legal period (no personal data beyond IDs) |
| cart-service | Delete the user's cart key |
| notification-service | Delete notification rows and any stored recipient address for that user |
| inventory-service, catalog-service | None (they hold no user data) |
| gateway/logs | Nothing to do; logs expire after 30 days |

Backups containing the user are overwritten within the stated backup retention window.

## 9. Infrastructure

Docker Compose with profiles:

- `core`: nginx, postgres, redis, kafka (KRaft), mailpit, all services, frontend
- `obs`: prometheus, grafana (later loki, jaeger)

Only Nginx publishes ports 80/443. Postgres/Redis/Kafka are on an internal network. Each service has a multi-stage Dockerfile (Maven build -> JRE 17 runtime), a health check (`/actuator/health`), non-root user and memory limit.

### Docker build contexts

Backend services depend on the parent POM and `event-contracts`, so the build context is the `backend/` directory, not the service directory:

```
docker build -f backend/services/order-service/Dockerfile backend
```

Inside the Dockerfile the Maven reactor builds the service and the modules it needs:

```
mvn -pl services/order-service -am package
```

The gateway uses `-f backend/api-gateway/Dockerfile backend` and `-pl api-gateway -am`. The frontend is independent: `docker build frontend/`. `docker-compose.yml` mirrors this with `build.context: ../../backend` plus `dockerfile: services/<svc>/Dockerfile` for each backend service and `build.context: ../../frontend` for the frontend. A `.dockerignore` in `backend/` and `frontend/` excludes `target/`, `node_modules/`, `.next/`, `.git` and `.env*`.

### Running locally

The full stack is too heavy to run at once on a development laptop. Compose profiles (`core`, `obs`) and per-service profiles allow starting only infrastructure plus the services being worked on; JVMs run with `-Xmx256m`.

Production target: single VPS (>= 8 GB RAM), Docker Compose, Nginx + Let's Encrypt (certbot), automated deploy from GitHub Actions over SSH, DB backups with `pg_dump` cron. See the [deployment guide](../DEPLOYMENT.md).

Nginx upstream load balancing (two instances of one service) is a post-launch option.

## 10. Observability

- **MVP:** Spring Boot Actuator + Micrometer -> Prometheus -> Grafana dashboards (JVM, HTTP latency/error rate, Kafka consumer lag, DB pool). Structured JSON logs include `correlationId` and the opaque `userId`. The gateway creates `X-Correlation-Id`; services copy it into MDC and into Kafka message headers/envelope.
- **Post-launch:** Loki for log aggregation, OpenTelemetry + Jaeger for traces.

## 11. CI/CD

GitHub Actions. One reusable workflow, `.github/workflows/_backend-service-ci.yml` (`workflow_call`), holds the backend pipeline; each service has a thin caller (`<service>-ci.yml`) that passes the service name:

```
push/PR -> paths filter -> mvn -pl services/<svc> -am verify (unit + Testcontainers) -> SonarCloud
        -> docker build (context: backend/) -> Trivy scan -> (main) push image to GHCR tagged with the commit SHA
        -> deploy workflow: SSH, compose pull/up, health check, smoke test, roll back on failure
```

Path filters for every backend workflow: the service folder, `backend/event-contracts/**`, `backend/pom.xml` and its own workflow files. Frontend workflow: `npm ci`, lint, type-check, build, docker build (context: `frontend/`).

## 12. Repository layout

```
E-Commerce/
├── README.md  .gitignore  .editorconfig
├── .github/
│   ├── pull_request_template.md
│   └── workflows/             # _backend-service-ci.yml + one thin caller per service + frontend-ci.yml + deploy.yml
├── docs/
│   ├── architecture/  adr/  legal/  database/  api/
│   └── ROADMAP.md  DEPLOYMENT.md  TRUST_PRINCIPLES.md  BACKLOG.md
├── frontend/                  # single Next.js app (storefront + /admin)
│   ├── public/  content/legal/ (copy of docs/legal)
│   ├── src/  app/ components/ hooks/ context/ services/ types/ utils/
│   └── Dockerfile  package.json  .env.example
├── backend/
│   ├── pom.xml                # parent POM (versions only); lists only modules that exist
│   ├── event-contracts/       # shared event DTOs only
│   ├── api-gateway/
│   └── services/
│       ├── user-service/  catalog-service/  cart-service/  order-service/
│       └── inventory-service/  payment-service/  notification-service/
├── infrastructure/
│   ├── docker/                # docker-compose.yml, .env.example, init-db/
│   ├── nginx/  prometheus/  grafana/
│   ├── terraform/             # post-launch
│   └── kubernetes/            # post-launch
└── scripts/                   # sync-legal, seed/, smoke-tests/, load-tests/
```

Each service is its own Maven project (own `pom.xml` inheriting the parent), not one large application.

Layout rules: no service imports another service's code (only `event-contracts` is shared); no service reads another service's database; the frontend talks only to the gateway; `frontend/content/legal` is generated from `docs/legal` by `scripts/sync-legal.ps1`.

## 13. Package structure inside a service

```
com.<org>.ecommerce.order
├── api            # controllers, request/response DTOs, exception handler
├── domain         # entities, enums, state machine, domain services
├── application    # use-case services, @Transactional boundaries
├── infrastructure # repositories, Feign clients, Kafka producers/consumers, outbox
└── config
```

Keep controllers thin, put rules in the domain, never return JPA entities from controllers.
