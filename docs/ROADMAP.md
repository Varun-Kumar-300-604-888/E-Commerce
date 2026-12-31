# Delivery Roadmap

Goal: a live e-commerce site 43 days after the start, with 2 buffer days (Days 44-45).

**Capacity assumption:** about 25 hours per week of focused work. At fewer hours the scope stays the same and the calendar stretches (for example roughly 10 weeks at 15 hours per week). Adjust the dates, not the gates.

**Definition of done for any block:** it runs in Docker Compose, the core rule has an automated test, endpoints are documented in `docs/api/`, and it is committed with a clear message.

**Priority labels:** **MUST** = needed to launch. **STRETCH** = only if on schedule. The [cut list](#cut-list) says what to drop first when behind.

Related: [Architecture](architecture/ARCHITECTURE.md), [Deployment](DEPLOYMENT.md), [Trust principles](TRUST_PRINCIPLES.md), [Backlog](BACKLOG.md).

---

## Week 0 (Days 1-2): Repository and infrastructure foundation

| Day | Work | Output |
|---|---|---|
| 1 | Clone the `E-Commerce` repository; set git `user.name`/`user.email`; add root `.gitignore`, `.editorconfig`, PR template; create the monorepo directories; create `backend/pom.xml` (parent POM with a **pinned, compatible Spring Boot + Spring Cloud pair**, Java 17, `dependencyManagement`; declare only modules that already exist, since Maven fails on a missing module); run `mvn validate` | Skeleton committed and pushed; Maven reactor builds |
| 2 | `infrastructure/docker/docker-compose.yml` with PostgreSQL (init script: one database + user per service), Redis, Kafka (KRaft), Mailpit; profiles `core` and `obs`; `.env.example`; health checks | `docker compose --profile core up -d` starts the infrastructure |

## Week 1 (Days 3-9): User/Auth, Gateway and storefront foundation

Backend work and frontend work run in parallel; the frontend uses static JSON until the Catalog API exists (Day 13).

| Day | Backend / infra | Frontend |
|---|---|---|
| 3 | `user-service` skeleton: controller, service, repository, DTO validation, global exception handler, health endpoint | Next.js + TypeScript + Tailwind initialised in `frontend/`; root layout |
| 4 | Flyway + users/roles schema; register endpoint; BCrypt | Header, footer (links to `/privacy`, `/terms`, `/refunds`, `/cookies`), stub legal pages |
| 5 | Login; JWT (RS256) generation; JWKS endpoint; roles; `GET/PUT /users/me` (profile read and correction) | Home page; `ProductCard` and `ProductGrid` with static data (no fake ratings or fake urgency) |
| 6 | Refresh-token rotation with reuse detection; logout; lockout after N failures | Responsive layout; static product catalogue page |
| 7 | Spring Cloud Gateway: routes, JWT validation (resource server), CORS, correlation-ID filter, request logging | Static product detail page |
| 8 | Gateway rate limiting (Redis) on auth routes; service-level `@PreAuthorize`; Testcontainers integration test for auth; **GitHub Actions workflow (`mvn verify`) + SonarCloud scan** | Frontend lint/type-check/build workflow |
| 9 | Dockerfiles (multi-stage, build context `backend/`) for `user-service` and gateway; add to Compose; actuator health checks | Review and buffer |

**Gate:** register, log in and call a protected endpoint through the gateway, all in Docker; the storefront renders static products; CI is green.

## Week 2 (Days 10-16): Catalog, frontend integration and first deployment

| Day | Work | Output |
|---|---|---|
| 10 | Catalog service: categories and products CRUD (admin only), Flyway, pagination | Admin can manage products via API |
| 11 | Filtering, sorting, PostgreSQL full-text search (`tsvector` + GIN), query-plan check | Search is indexed and fast |
| 12 | Redis caching of product reads with TTL and invalidation on update; seed script with ~200 products (**no fake ratings or stock urgency**) | Cache hits visible in logs |
| 13 | Catalog-service Dockerfile; gateway route for catalog; frontend Dockerfile (context `frontend/`); add catalog + frontend to Compose; replace static data with Catalog API calls | Storefront shows real products via the gateway |
| 14 | Auth pages (register/login/profile), Next.js route handlers for the refresh-token cookie, protected routes, session context; **cookie consent banner + "Cookie settings" footer link** per the [cookie consent spec](architecture/COOKIE_CONSENT_SPEC.md) | Users can sign in; consent banner works |
| 15 | **First deployment:** provision the VPS manually, point the temporary domain (`homemadefoods.dpdns.org`) at it, production Compose file and server-only `.env`, Nginx + TLS (Let's Encrypt), deploy, end-to-end smoke test (browse, register, log in). See [DEPLOYMENT](DEPLOYMENT.md) §2 and §9 | Site reachable on the temporary domain over HTTPS |
| 16 | Buffer | |

**Gate:** public HTTPS site showing the catalogue, with sign-in.

## Week 3 (Days 17-23): Cart and Inventory

| Day | Work | Output |
|---|---|---|
| 17 | Cart service: Redis hash per user; add/update/remove; indicative totals; TTL | Cart API tested |
| 18 | Guest cart (anonymous id) and merge on login; atomic updates (`HINCRBY`/Lua) | No lost updates (**cut first if behind**) |
| 19 | Cart UI and header badge; price lookups from Catalog | Working cart page |
| 20 | Inventory service: `stock_items`, admin stock endpoint, availability read endpoint | Stock shown on product page (real data only) |
| 21 | Reserve/release/commit with optimistic locking (`@Version`) and retry | Reservation works |
| 22 | **Concurrency test:** 50 parallel reservations against stock of 10 (JUnit executor, then k6) proving stock never goes negative. **STRETCH:** comparison against pessimistic locking (`SELECT ... FOR UPDATE`) | No overselling proven by test |
| 23 | Buffer | |

**Gate:** the concurrency test passes.

## Week 4 (Days 24-30): Kafka, Order service and saga

| Day | Work | Output |
|---|---|---|
| 24 | Spring Kafka setup; `event-contracts` module with the envelope and first events; topic creation; minimal producer/consumer verified end to end | Messages flow between two services |
| 25 | Order service: `POST /orders` with `Idempotency-Key`, cart validation, prices fetched from Catalog (Feign), price snapshot, state machine, status history, server-computed total | `PENDING` order created |
| 26 | Transactional outbox in Order + polling publisher; `ReserveStock` command | Command appears in Kafka |
| 27 | Inventory consumer (idempotent via `processed_messages`); outbox replies `StockReserved`/`StockReservationFailed`; Order handles them | Order reaches `INVENTORY_RESERVED` or `CANCELLED` |
| 28 | Resilience4j on Feign calls (timeout, retry, circuit breaker); reservation expiry job | Graceful failure when Catalog is down |
| 29 | Checkout UI, order list and detail pages with polling; **customer "Cancel order"** (while `CONFIRMED` or earlier); dark-pattern and fee review against [Trust principles](TRUST_PRINCIPLES.md#2-no-dark-patterns): server-computed total with full breakdown before payment, nothing pre-ticked, price-change re-confirmation | Orders can be placed from the UI (stops at payment) |
| 30 | Buffer | |

**Gate:** an order reserves stock or cancels correctly, including duplicate-message and failure tests.

## Week 5 (Days 31-37): Payment, Notification and Admin

| Day | Work | Output |
|---|---|---|
| 31 | Payment service: payment entity, state machine, `PaymentProvider` interface, `SimulatorProvider`, idempotency key | Simulated payments succeed/fail |
| 32 | `InitiatePayment` consumer; `PaymentCompleted`/`PaymentFailed` via outbox; Order completes the saga (`CONFIRMED` + `CommitStock`, or compensation + `ReleaseStock`) | Happy and failure saga paths |
| 33 | Payment timeout job; saga integration tests with Testcontainers (Postgres + Kafka) | Both paths tested end to end |
| 34 | Real provider adapter (Razorpay or Stripe, **test mode**): provider order, frontend checkout, webhook with signature verification and dedupe | Test-card payment works (**cut to simulator only if behind**, labelled "demo payment") |
| 35 | Notification service: consume events; email via Mailpit; retry with backoff and DLT; **password-reset flow** (`PasswordResetRequested`, `password_reset_tokens`, reset page) | Order-confirmation and reset emails arrive |
| 36 | Admin area (`/admin`): products, stock, orders, ship/deliver; **manual refund recording** (`POST /payments/{id}/refunds`, `refund_due` list, `PaymentRefunded`) per [ARCHITECTURE §7](architecture/ARCHITECTURE.md#manual-refund-recording-mvp); returns are handled by email to support | Admin can operate the shop |
| 37 | Buffer | |

**Gate:** a new user can register, buy a product with a test card and receive an email; an admin can record a refund.

## Week 6 (Days 38-45): Hardening and launch

| Day | Work | Output |
|---|---|---|
| 38 | Prometheus + Grafana (JVM, HTTP, Kafka lag dashboards); correlation-ID checks across services | Dashboards live |
| 39 | **Privacy features:** `GET /users/me/export`, `DELETE /users/me` with `UserDeleted` handling in each service, log-masking test, log and backup retention jobs | Export and delete work end to end |
| 40 | Complete CI/CD: path-filtered reusable backend workflow, GHCR push (SHA tags), Trivy scan, deploy workflow (pull by SHA, health check, rollback); database backup cron; Nginx security headers and gzip | Push to `main` deploys |
| 41 | **Performance and security verification:** k6 load test of browse and checkout, JVM memory limits, [security checklist](#security-launch-checklist), backup restore test | Results documented in `docs/` |
| 42 | **Legal documents and Trust Audit:** fill every placeholder in [docs/legal](legal/README.md), render `/privacy`, `/terms`, `/refunds`, `/cookies`, lawyer review, [Trust Audit](TRUST_PRINCIPLES.md#pre-launch-trust-audit-add-to-the-launch-checklist), manual-refund runbook | Legal pages published |
| 43 | **Launch:** buy and switch to the permanent domain per [Deployment §9](DEPLOYMENT.md#9-domain), final smoke test, error pages, "Demo store" banner if payments are in test mode | **LIVE** |
| 44-45 | Buffer: bugs, UI polish, documentation | |

### Security launch checklist

- [ ] No secrets in git (scan history); `.env` ignored; production secrets differ from development
- [ ] HTTPS only; HSTS; cookies `HttpOnly; Secure; SameSite`
- [ ] Only ports 80/443/SSH open; DB/Redis/Kafka not reachable from the internet
- [ ] SSH keys only; non-root containers
- [ ] Rate limit and lockout verified
- [ ] Admin routes return 403 for `CUSTOMER`
- [ ] Payment webhook rejects bad signatures
- [ ] Price is never taken from the client
- [ ] Backups tested by restoring once
- [ ] Trust Audit passed: data minimisation, cookie banner, no dark patterns, no hidden fees, no fake reviews
- [ ] Legal pages live, placeholders filled, lawyer-reviewed; "Demo store" banner shown if payments are in test mode

---

## Cut list

Drop in this order when more than 2 days behind at the end of a week:

1. Guest cart merge
2. Admin UI polish (use plain tables and forms)
3. Real provider adapter (simulator only, clearly labelled "demo payment")
4. Grafana dashboards beyond JVM and HTTP
5. Notification retry/DLT sophistication (keep order-confirmation and reset emails)
6. k6 beyond one script
7. Account lockout (keep rate limiting)

**Never cut:** Flyway, saga and inventory tests, HTTPS, idempotency, JWT validation in services, outbox, legal pages, cookie disclosure, data export/delete/correction, server-computed totals.

## Post-launch

Everything deferred is in the [backlog](BACKLOG.md).

## Weekly review

At the end of each week check: the gate result; days ahead/behind; whether the cut list must be applied now; and update [BACKLOG](BACKLOG.md) and `docs/api/`.
