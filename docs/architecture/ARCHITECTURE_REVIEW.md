# Architecture Review

Review of the original architecture diagram, technology table and the "Microservices Breakdown" specification (9 backend components, 15 phases), with the decisions that produced [ARCHITECTURE.md](ARCHITECTURE.md).

Constraint: the site must be live in about 6 weeks (43 days plus 2 buffer days), built by a single developer.

## 1. Verdict

The architecture is technically sound: database per service, saga with outbox, gateway, event-driven flow, observability. Nothing in it is wrong.

It is not deliverable in 6 weeks as originally scoped. It describes roughly 6-9 months of solo work:

| Item in the original plan | Delivery reality |
|---|---|
| 9 backend services + gateway + 2 Next.js apps | Each service costs ~3-5 days including tests, Docker and UI. Nine services alone exceed the budget. |
| 15 phases | About 3 days per phase including testing and the frontend. |
| Eureka, Kubernetes, Terraform, OpenSearch, Vault, JMeter, Spring Cloud Contract | Each is a multi-day effort with no value for a first launch. |
| Full Loki + OpenTelemetry + Jaeger | Valuable but 3-4 days; a subset first. |
| Own payment engine + Stripe/Razorpay adapter + fraud rules + reconciliation | A project by itself. A state machine, idempotency, webhook and one adapter are enough to launch. |

**Strategy: ship a vertical slice first, then deepen.** Deferred items stay in the [backlog](../BACKLOG.md).

## 2. Scope decision (MVP vs deferred)

| Component | MVP | Deferred |
|---|---|---|
| API Gateway | Routing, JWT validation, rate limit (Redis), CORS, correlation ID | Gateway load-balancing experiments |
| User/Auth | Register, login, refresh rotation, roles, lockout, profile read/update, password reset, export/delete | Email verification, Argon2, audit-log UI |
| Catalog | CRUD, categories, pagination, filters, PG full-text search, Redis cache | OpenSearch, image upload to S3/MinIO (use image URLs first) |
| Cart | **Redis only** (TTL), totals for display, guest merge | Durable PG cart persistence |
| Order | Orchestrated saga, outbox, idempotency, history, customer cancel | Courier-integrated shipping |
| Inventory | Stock, reserve/release/commit, optimistic locking, concurrency test | Pessimistic-lock comparison, warehouses |
| Payment | State machine, idempotency keys, simulator + **one** provider adapter in test mode, webhook, **manual refund recording** | Automated refunds, reconciliation job, fraud rules |
| Notification | Kafka consumer; order, payment, welcome, password-reset emails; retry + DLT | Delivery updates, template UI |
| Promotion, Review | Not in MVP | After launch |
| Storefront (Next.js) | Browse, search, product, cart, checkout, orders, auth, legal pages, cookie banner | Wishlists, SEO extras |
| Admin | `/admin` route group in the same Next.js app (products, stock, orders, refunds) | Separate admin app |
| Observability | Actuator + Micrometer + Prometheus + Grafana, JSON logs with correlation ID | Loki, OpenTelemetry, Jaeger |
| Infra | Docker Compose on one manually provisioned VPS, Nginx, TLS | Terraform, Eureka, Kubernetes |
| CI/CD | GitHub Actions: build, test, SonarCloud, Docker image, deploy over SSH | Jenkins, SonarQube, multi-environment promotion |
| Testing | Unit + Testcontainers for critical flows, k6 | JMeter, contract testing |

The cut rule is in the [roadmap](../ROADMAP.md#cut-list).

## 3. Findings

### 3.1 Inconsistencies fixed

1. **Cart storage.** The diagram showed Redis only; the spec said Redis + PostgreSQL. **Decision:** Redis only for the MVP (TTL 7-30 days).
2. **"Payment Engine" as a separate box.** **Decision:** a module inside payment-service behind a `PaymentProvider` interface with `SimulatorProvider` and a Razorpay/Stripe adapter. Not a separate deployable.
3. **Admin as a separate app vs. route group.** **Decision:** one Next.js app, `/admin` route group, role-protected.
4. **Orchestrated saga vs. event table.** The event table read as choreography while the text said orchestration. **Decision:** Order Service is the orchestrator and sends commands; participants reply with events ([ARCHITECTURE §6](ARCHITECTURE.md#6-order-saga-orchestrated)).
5. **Missing events.** Added `StockReservationFailed`, `StockReleased`, `PaymentRefunded`, `PasswordResetRequested`, `UserDeleted`, `OrderShipped`, `OrderDelivered`.
6. **Redundant order statuses.** `CREATED`/`PENDING` and `FAILED`/`CANCELLED` overlapped. **Decision:** `PENDING -> INVENTORY_RESERVED -> PAYMENT_PENDING -> CONFIRMED -> SHIPPED -> DELIVERED`, with `CANCELLED(reason)` reachable before shipping; `PROCESSING` dropped.
7. **Kafka publishers.** Only Order, Inventory, Payment and User publish in the MVP. Cart and Catalog do not.
8. **Repository layout.** Originally the project folder sat inside another repository. **Resolved:** a dedicated GitHub repository, `E-Commerce`, is the monorepo root.
9. **Password reset** was referenced but not designed. **Decision:** included in the MVP ([ARCHITECTURE §8](ARCHITECTURE.md#8-security)).
10. **Terraform** appeared as both deferred and scheduled. **Decision:** deferred; the VPS is provisioned manually for launch.

### 3.2 Design gaps closed

| # | Gap | Resolution |
|---|---|---|
| G1 | Price trust: cart/client could send prices | Order Service re-fetches prices from Catalog at order creation and stores a price snapshot per line. Prices and totals are never accepted from the client. |
| G2 | JWT handling in services | Asymmetric JWT (RS256/ES256). User Service signs and exposes a JWKS endpoint; gateway and every service validate and enforce roles with `@PreAuthorize`. |
| G3 | Header spoofing | Gateway strips client-sent `X-User-*` and `X-Correlation-Id` headers; services read identity from the validated JWT. |
| G4 | Webhook route has no JWT | Public route `/api/v1/payments/webhooks/**` protected by provider signature verification and idempotent handling. |
| G5 | Browser token storage | Refresh token in an HttpOnly, Secure, SameSite cookie set by the Next.js BFF; access token in memory. |
| G6 | Dual write (DB commit + Kafka publish) | Transactional outbox in Order, Inventory and Payment with a polling publisher. Debezium deferred. |
| G7 | Duplicate messages | Idempotent consumers with `processed_messages` checked in the same transaction as the change. |
| G8 | Stuck sagas | `PAYMENT_PENDING` and stock reservations expire via scheduled jobs and trigger compensation. |
| G9 | Stock and catalog relationship | Stock keyed by product ID in Inventory; Catalog stores no stock; the frontend asks Inventory for availability. |
| G10 | Ordering guarantees | Kafka key is `orderId`, so one order's messages are ordered within a partition. |
| G11 | Event schema evolution | JSON envelope with `eventId`, `type`, `version`, `occurredAt`, `correlationId`; versioning rules in [ARCHITECTURE §4](ARCHITECTURE.md#event-contract-versioning); shared `event-contracts` module with DTOs only. |
| G12 | PCI scope | Card data is never seen, stored or logged; provider-hosted checkout. |
| G13 | Shared-library coupling | Only `event-contracts` and the parent POM are shared. |
| G14 | Gateway is reactive | Spring Cloud Gateway uses WebFlux while services use Spring MVC; gateway logic is limited to filters. |
| G15 | Local resource budget | `-Xmx256m` per JVM, single-broker KRaft Kafka, Compose profiles; production VPS >= 8 GB. |
| G16 | Email in development | Mailpit locally; a real SMTP provider in production. |
| G17 | Search | PostgreSQL `tsvector` + GIN is enough; OpenSearch deferred. |
| G18 | Rate limiting | Strict on `/auth/login|register|refresh|password-reset`, moderate globally, Redis token bucket. |
| G19 | Spring versions | Pin one compatible Spring Boot + Spring Cloud release-train pair in the parent POM (Java 17 minimum); verify against the Spring Cloud compatibility matrix before starting. |

### 3.3 Decisions that stay as designed

- Database per service, Flyway, `ddl-auto=validate`.
- Orchestrated saga, outbox, idempotency keys.
- Provider-adapter design for payments.
- Docker DNS for service discovery.
- Monorepo with change-based CI.
- Real concurrency tests on inventory.

## 4. Technology table changes

| Layer | Original | Decision |
|---|---|---|
| Service discovery | Docker DNS / Eureka | Docker DNS only in the MVP; Eureka evaluated after launch |
| Orchestration | Docker Compose / Kubernetes | Compose for launch; Kubernetes after |
| Messaging | Kafka cluster | Single broker, KRaft mode |
| HTTP client | OpenFeign / WebClient | OpenFeign for MVC services; WebClient only where reactive |
| Load testing | k6 / JMeter | k6 only |
| Tracing and logging | OpenTelemetry + Jaeger, Loki | Deferred; JSON logs with correlation ID from the start |
| Infrastructure as code | Terraform | Deferred; manual VPS provisioning for launch |
| Payments | Stripe / Razorpay | One provider (Razorpay for India, otherwise Stripe); test mode counts as live only for a demo store |
| Security | BCrypt / Argon2 | BCrypt |

## 5. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Kafka and saga complexity stalls Week 4 | High | Verify a minimal producer/consumer/outbox on one flow before the full saga; keep the saga to two participants |
| Infrastructure details (Docker, Nginx, TLS) consume days | Medium | Time-box to the roadmap days; reuse proven configs |
| Frontend takes longer than backend | High | Frontend starts in Week 1 with static data; Tailwind plus a component kit; no custom design system |
| Feature creep | High | The MVP column is frozen; new ideas go to the [backlog](../BACKLOG.md) |
| No schedule buffer | High | Buffer days in every week plus Days 44-45 |
| First deployment late in the project | Very high | First deployment on Day 15, then deploy continuously |
| Capacity below the 25 h/week assumption | Medium | Keep the gates, extend the calendar, apply the cut list |

## 6. Decision records

- [ADR-0001 MVP scope and deferred items](../adr/0001-mvp-scope.md)
- [ADR-0002 Orchestrated saga with commands and transactional outbox](../adr/0002-saga-and-outbox.md)
- [ADR-0003 Asymmetric JWT validated at gateway and services](../adr/0003-jwt-strategy.md)
- [ADR-0004 Trust and privacy by design](../adr/0004-trust-and-privacy-by-design.md)
