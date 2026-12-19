# Architecture Review & Recommendations

Reviewed: the original architecture diagram, technology table and the "Microservices Breakdown" spec (15 phases, 9 services).
Constraint added: **the site must be live in ~6 weeks (42 days + 3 buffer days)**, built by **one person who is also learning every concept and writing all code personally**.

## 1. Verdict

The architecture is **technically sound and a very good learning design**: database-per-service, saga + outbox, gateway, event-driven flow, observability. Nothing in it is "wrong".

**It is not deliverable in 6 weeks as written.** It describes roughly 6-9 months of solo work:

| Item in the original plan | Reality for a solo learner |
|---|---|
| 9 backend services + gateway + 2 Next.js apps | Each service costs ~3-5 days *including learning*. 9 services alone exceeds the budget. |
| 15 phases | At 6 weeks, that is ~3 days per phase including learning, testing and the frontend. |
| Eureka, Kubernetes, Terraform, OpenSearch, Vault, JMeter, Spring Cloud Contract | Each is a multi-day learning topic with zero value for a first launch. |
| Full Loki + OpenTelemetry + Jaeger | Valuable, but 3-4 days. Cheap subset first. |
| Own payment engine + Stripe/Razorpay adapter + fraud rules + reconciliation | A project by itself. Only the state machine, idempotency, webhook and one adapter are needed to go live. |

**Strategy: ship a vertical slice first, then deepen.** Everything cut from the MVP stays in the roadmap as post-launch "Phase 2" learning, so no learning goal is lost, only reordered.

## 2. Scope decision (MVP vs deferred)

| Component | MVP (live in 6 weeks) | Deferred (post-launch) |
|---|---|---|
| API Gateway | Routing, JWT validation, rate limit (Redis), CORS, correlation ID | Gateway load balancing experiments |
| User/Auth | Register, login, refresh rotation, roles, lockout, profile | Email verification (stub), Argon2, audit-log UI |
| Catalog | CRUD, categories, pagination, filters, PG full-text search, Redis cache | OpenSearch, image upload to S3/MinIO (use image URLs first) |
| Cart | **Redis only** (TTL), totals, merge guest cart on login | Durable PG cart persistence |
| Order | Full saga (orchestrated), outbox, idempotency, order history, cancel | Shipping/fulfilment automation (admin button moves status) |
| Inventory | Stock, reserve/release/commit, optimistic locking, concurrency test | Pessimistic-lock comparison, warehouses |
| Payment | State machine, idempotency keys, simulator + **one** real-provider adapter in test mode, webhook | Refund flows, reconciliation job, fraud rules |
| Notification | Kafka consumer, order/payment/welcome emails, retry + DLT | Delivery updates, templates UI |
| Promotion, Review | **Not in MVP** | Phase 2 |
| Storefront (Next.js) | Browse, search, product, cart, checkout, orders, auth | Wishlists, SEO extras |
| Admin | `/admin` route group inside the *same* Next.js app (products, stock, orders) | Separate admin app |
| Observability | Actuator + Micrometer + Prometheus + Grafana, JSON logs with correlation ID | Loki, OpenTelemetry, Jaeger |
| Infra | Docker Compose on **one VPS**, Nginx, TLS (Let's Encrypt) | Eureka, Kubernetes, Terraform |
| CI/CD | GitHub Actions: build + test + docker build per changed service, deploy by SSH/compose | Registry promotion, multi-env |
| Testing | Unit + Testcontainers for critical flows, k6 smoke/load test | JMeter, contract testing |

Cut line rule: **if you are more than 2 days behind at the end of a week, drop the lowest-value item of that week from the MVP column**, not sleep. See [ROADMAP](../ROADMAP.md).

## 3. Findings on the current design

### 3.1 Inconsistencies to fix before coding

1. **Cart storage conflict.** Diagram shows Cart -> Redis only; spec says Redis + PostgreSQL. **Decision:** Redis only for MVP (carts are ephemeral; TTL 7-30 days). Persist later if needed.
2. **"Payment Engine" drawn as a separate box.** **Decision:** it is a *module inside payment-service* (`engine` package) behind a `PaymentProvider` interface with `SimulatorProvider` and `RazorpayProvider`/`StripeProvider` adapters. Not a separate deployable.
3. **Admin: separate app vs. route group.** Spec text says route group, diagram shows a separate app. **Decision:** one Next.js app, `/admin` route group, protected by role. Fewer builds, one deploy.
4. **Orchestrated saga vs. event table.** The event table (`OrderPlaced -> Inventory`) reads as *choreography*, while the text says *orchestration*. **Decision:** the Order Service is the orchestrator and sends **commands**; participants reply with **events**. See [ARCHITECTURE §6](ARCHITECTURE.md#6-order-saga-orchestrated).
5. **Missing events.** Added: `StockReservationFailed`, `StockReleased`, `PaymentRefunded` (later), `PasswordResetRequested`, `OrderShipped`, `OrderDelivered`.
6. **Order status list is redundant.** `CREATED` and `PENDING` mean the same; `FAILED` vs `CANCELLED` blur. **Decision:** `PENDING -> INVENTORY_RESERVED -> PAYMENT_PENDING -> CONFIRMED -> SHIPPED -> DELIVERED`, with `CANCELLED(reason)` reachable from any pre-shipped state. Drop `PROCESSING`.
7. **Diagram shows Kafka fed by User/Catalog/Cart/Order.** Only Order, Inventory, Payment and User actually need to publish in the MVP. Cart and Catalog do **not** publish events.
8. **Repo layout vs actual git repo.** `C:\Users\varun\ECommerce` sits *inside* the git repo rooted at `C:\Users\varun` (`devilvar/pride-varun`). GitHub Actions only reads `.github/workflows` at the **repo root**, and path filters become awkward. **Recommendation:** create a dedicated repo (e.g. `ecommerce-platform`) and move this folder to its root before writing code.

### 3.2 Design gaps (will bite you in production)

| # | Gap | Recommendation |
|---|---|---|
| G1 | **Price trust.** Cart/client could send prices. | Order Service re-fetches price from Catalog at order creation and stores a **price snapshot** on each order line. Never accept price from the client. |
| G2 | **JWT in services.** "Gateway must not be the only boundary" is correct but unspecified. | Use **asymmetric JWT (RS256/ES256)**. User Service signs; exposes `/.well-known/jwks.json`. Gateway **and** every service are OAuth2 resource servers validating via JWKS. Services check roles with `@PreAuthorize`. No shared secret. |
| G3 | **Header spoofing.** | Gateway strips any client-sent `X-User-*`/`X-Correlation-Id` before adding its own. Prefer reading identity from the validated JWT in the service. |
| G4 | **Webhook route.** Payment webhooks have no JWT. | Public gateway route `/api/v1/payments/webhooks/**`, authenticated by **provider signature verification** (HMAC) + idempotent handling. |
| G5 | **Browser token storage.** | Refresh token in `HttpOnly; Secure; SameSite` cookie; access token in memory. Use Next.js route handlers/server actions as a thin BFF for the cookie. |
| G6 | **Dual write problem** (DB commit + Kafka publish). | Transactional Outbox in Order, Inventory, Payment: write event rows in the same DB transaction; a **polling publisher** (scheduled job) ships them to Kafka. Don't use Debezium for MVP. |
| G7 | **Duplicate messages.** Kafka is at-least-once. | Idempotent consumers: `processed_messages(message_id)` table checked in the same transaction as the business change. |
| G8 | **Stuck sagas.** Payment never arrives. | `PAYMENT_PENDING` expires after N minutes via scheduled job -> `CANCELLED` + `ReleaseStock`. Same for reservations. |
| G9 | **Stock <-> catalog link.** Inventory is separate from Catalog. | Stock keyed by `product_id`/`sku`. Admin creates stock via Inventory API (or consume `ProductCreated` later). Catalog stores **no** stock count; frontend asks Inventory for availability. |
| G10 | **Ordering guarantees.** | Kafka key = `orderId`, so all messages for one order are ordered within a partition. |
| G11 | **Event schema evolution.** | JSON with `eventId`, `type`, `version`, `occurredAt`, `correlationId`. Additive changes only. Shared `event-contracts` Maven module (only DTOs). |
| G12 | **PCI scope.** | Never see, store or log card data. Use provider hosted checkout / Razorpay Standard Checkout / Stripe Elements. |
| G13 | **Shared libraries coupling.** | Keep shared code to `event-contracts` + a parent POM for dependency versions. No shared entities/utilities jar. |
| G14 | **Gateway is reactive.** Spring Cloud Gateway runs on WebFlux; other services are Spring MVC. | Expect two programming models. Keep gateway logic small (filters only). Learn Reactor basics only as far as filters need. |
| G15 | **Local resource budget.** 8 JVMs + Postgres + Redis + Kafka + monitoring is heavy. | 16 GB RAM recommended. Set `-Xmx256m`, use Kafka KRaft single broker, Compose **profiles** (`core`, `obs`) so you run only what you need. Prod VPS: 8 GB minimum. |
| G16 | **Email in dev.** | Use **Mailpit** (local SMTP sink with UI); real SMTP provider in prod. |
| G17 | **Search at scale** | PG `tsvector` + GIN index is enough for thousands of products. Don't add OpenSearch before launch. |
| G18 | **Rate limiting scope.** | Strict on `/auth/login`, `/auth/register`, `/auth/refresh`; moderate globally. Redis token bucket via the gateway `RequestRateLimiter`. |
| G19 | **Spring versions.** | Use the latest GA Spring Boot line that supports Java 17 and the **matching Spring Cloud release train**. Pin both in the parent POM. Check start.spring.io / the Spring Cloud compatibility matrix; mismatches cause confusing startup errors. |

### 3.3 Things that are good and should stay

- Database per service, Flyway, `ddl-auto=validate` (never `update`).
- Orchestrated saga, outbox, idempotency keys.
- Provider-adapter design for payments.
- Docker DNS for service discovery (skip Eureka; Kubernetes does this natively later).
- Monorepo with change-based CI.
- Real concurrency tests on inventory (the single most educational exercise in the project).

## 4. Technology table - changes

| Layer | Original | Recommended change |
|---|---|---|
| Service discovery | Docker DNS / Eureka | **Docker DNS only** in MVP. Eureka deferred (add only as a learning spike). |
| Orchestration | Docker Compose / Kubernetes | **Compose for launch.** Kubernetes post-launch (e.g. k3s/kind). |
| Messaging | Kafka cluster | **Single broker, KRaft mode** (no ZooKeeper). "Cluster" later. |
| HTTP client | OpenFeign / WebClient | **OpenFeign** (synchronous, simple) for MVC services. WebClient only in the gateway/where reactive. |
| Load testing | k6 / JMeter | **k6 only.** |
| Tracing | OpenTelemetry + Jaeger | Deferred; **correlation ID in logs from day 1** gives 80% of the value. |
| Logging | Loki | Deferred; JSON logs to stdout first. |
| Payments | Stripe/Razorpay | Pick **one** (Razorpay suits India; Stripe otherwise). Test mode counts as "live" for a portfolio launch; real money needs business KYC. |
| Cache | Redis | Keep. Used for: cart, catalog cache, rate limit, optional distributed lock. |
| Security | BCrypt / Argon2 | **BCrypt** now (default, well supported). |

## 5. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Learning curve of Kafka + saga stalls Week 4 | High | Do a 1-day standalone spike (producer/consumer/outbox on a toy app) at the start of Week 4. Keep the saga to 2 participants. |
| Spending days on Docker/Nginx/TLS details | Medium | Time-box infra to the days named in the roadmap; copy-paste-and-understand configs are fine. |
| Frontend takes longer than backend | High | Use Tailwind + a component kit (e.g. shadcn/ui). No custom design system. Ugly-but-working first. |
| Feature creep | High | MVP column is frozen. New ideas go to `docs/BACKLOG.md`. |
| Burnout / no buffer | High | 3 buffer days at the end + one zero-code day per week. |
| Deploying for the first time on day 40 | Very High | **Deploy a hello-world through Nginx + TLS in Week 2**, then deploy continuously. |

## 6. Decisions recorded as ADRs

- [ADR-0001 MVP scope and deferred items](../adr/0001-mvp-scope.md)
- [ADR-0002 Orchestrated saga with commands + transactional outbox](../adr/0002-saga-and-outbox.md)
- [ADR-0003 Asymmetric JWT validated at gateway and services](../adr/0003-jwt-strategy.md)
