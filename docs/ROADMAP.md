# 6-Week Roadmap (go live by Day 42, buffer to Day 45)

**Assumptions:** ~3-4 focused hours on weekdays, ~6 hours on one weekend day, one rest day per week (~25-30 h/week). If you have more time, you gain buffer; if less, cut more of the "stretch" items.

**Working agreement (you code, I guide):**
1. Each block starts with *Learn* (read/watch, small experiment), then *Build* (you write it), then *Prove* (a test or a curl script), then *Record* (5 lines in `docs/journal/`).
2. I will not write your application code. Ask me for: explanations, a hint, a code review, a bug diagnosis, or a spec for the next block. Paste your code or errors and I'll review.
3. Definition of done for any block: runs in Docker Compose, has at least one automated test for the core rule, committed with a clear message, documented endpoints in `docs/api/`.
4. Concepts per block are explained in [LEARNING_GUIDE](LEARNING_GUIDE.md).

Legend: **MUST** = needed to launch. **STRETCH** = do if on schedule. **CUT FIRST** = drop first if behind.

---

## Week 0 (Days 1-2): Setup

| Day | Block | Output |
|---|---|---|
| 1 | Create dedicated git repo `ecommerce-platform`; move this folder; install JDK 17, Maven, Node LTS, Docker Desktop, IntelliJ/VS Code; create the monorepo skeleton and parent POM | Skeleton committed |
| 2 | Docker Compose with Postgres (init script creating one DB + user per service), Redis, Kafka (KRaft), Mailpit. Learn: images, containers, networks, volumes, health checks | `docker compose up` starts infra; you can connect with a DB client, `redis-cli`, Kafka CLI |

## Week 1 (Days 3-9): Foundations - User/Auth + Gateway

| Day | Block | Output |
|---|---|---|
| 3 | Spring Boot basics through one tiny service: controller -> service -> repository, DTOs, validation, global exception handler. Learn JPA/Hibernate basics | Skeleton `user-service` with health endpoint |
| 4 | Flyway + users/roles schema; register endpoint; BCrypt | Register works, schema versioned |
| 5 | Login, JWT (RS256) generation, JWKS endpoint, roles, `/me` | Login returns access token |
| 6 | Refresh-token rotation + reuse detection + logout; lockout after N failures | Auth flow complete, tests for token rules |
| 7 | Spring Cloud Gateway: routes, JWT validation (resource server), CORS, correlation-ID filter, request logging | Calls via gateway to user-service work |
| 8 | Gateway rate limiting (Redis) on auth routes; service-level `@PreAuthorize`; Testcontainers integration test for auth. **Basic GitHub Actions workflow (`mvn verify`) + SonarCloud scan** (~1 h) | Brute-force blocked; CI green |
| 9 | Dockerfiles (multi-stage) for both; add to Compose; actuator health checks | Everything runs via Compose. **Rest / buffer** |

**Gate:** register -> login -> call protected endpoint through the gateway, all in Docker.

## Week 2 (Days 10-16): Catalog + Frontend start + first deploy

| Day | Block | Output |
|---|---|---|
| 10 | Catalog service: categories, products CRUD (admin only), Flyway, pagination | Admin can manage products |
| 11 | Filtering + sorting + PostgreSQL full-text search (`tsvector`, GIN) + `EXPLAIN ANALYZE` on search | Search is indexed and fast |
| 12 | Redis caching on product reads, TTL, invalidation on update; seed script with ~200 products | Cache hit/miss visible in logs |
| 13 | Next.js + TypeScript + Tailwind setup; layout, product list/detail pages (server components), API client layer. **Footer with links to `/privacy`, `/terms`, `/refunds`, `/cookies`** (stub pages first). Seed data has **no fake ratings or fake stock urgency** | Storefront shows real products |
| 14 | Auth pages (register/login), cookie handling via route handlers, protected routes, session context. **Cookie consent banner + "Cookie settings" footer link per [COOKIE_CONSENT_SPEC](architecture/COOKIE_CONSENT_SPEC.md)** (~2 h) | User can log in; consent banner works |
| 15 | **First deployment (manual, slowly):** rent VPS (optionally create it with a small Terraform script), domain/DNS, Nginx reverse proxy, TLS with Let's Encrypt, deploy via Compose manually. Follow [DEPLOYMENT](DEPLOYMENT.md) §2.2-2.7 | Site reachable on your domain over HTTPS |
| 16 | Rest / buffer / catch-up | |

**Gate:** public HTTPS site showing catalog, with login.

## Week 3 (Days 17-23): Cart + Inventory

| Day | Block | Output |
|---|---|---|
| 17 | Cart service with Redis hash per user; add/update/remove; totals; TTL | Cart API tested |
| 18 | Guest cart (anonymous id) + merge on login; concurrent updates (`HINCRBY`/Lua or optimistic transaction) | No lost updates |
| 19 | Cart UI + header badge; Catalog price lookups for totals | Working cart page |
| 20 | Inventory service: `stock_items`, admin set stock, availability read endpoint | Stock visible on product page |
| 21 | Reserve/release/commit with optimistic locking (`@Version`) | Reservation works single-threaded |
| 22 | **Concurrency lab:** 50 parallel reserve requests against stock of 10 (JUnit + executor, then k6). Compare optimistic vs pessimistic (`SELECT ... FOR UPDATE`) | Never oversell; you can explain why |
| 23 | Rest / buffer | |

**Gate:** concurrency test proves no overselling.

## Week 4 (Days 24-30): Kafka + Order + Saga

| Day | Block | Output |
|---|---|---|
| 24 | **Kafka spike** on toy code: topics, partitions, keys, consumer groups, offsets, manual vs auto commit. Add Spring Kafka | You can explain lag and ordering |
| 25 | Order service: `POST /orders` with Idempotency-Key, validate cart, fetch prices from Catalog via Feign, price snapshot, status machine, history | `PENDING` order created |
| 26 | Transactional outbox in Order + polling publisher; `ReserveStock` command | Command appears in Kafka |
| 27 | Inventory consumer (idempotent via `processed_messages`) + outbox replies `StockReserved/Failed`; Order handles them | Order moves to `INVENTORY_RESERVED` or `CANCELLED` |
| 28 | Resilience4j around Feign calls (timeout, circuit breaker, retry); expiry job for stale reservations | Kill Catalog and watch graceful failure |
| 29 | Checkout UI + order list/detail pages with polling. **Dark-pattern and fee review** of the flow against [TRUST_PRINCIPLES](TRUST_PRINCIPLES.md#2-no-dark-patterns): server-computed total with full breakdown shown before payment, nothing pre-ticked, price-change re-confirmation | Place an order from the UI (stops at payment) |
| 30 | Rest / buffer | |

**Gate:** order reserves stock or cancels correctly, including duplicate-message and failure tests.

## Week 5 (Days 31-37): Payment + Notification

| Day | Block | Output |
|---|---|---|
| 31 | Payment service: payment entity, state machine, `PaymentProvider` interface, `SimulatorProvider`, idempotency key | Simulated payment succeeds/fails |
| 32 | `InitiatePayment` consumer, `PaymentCompleted/Failed` via outbox; Order completes saga (CONFIRMED + CommitStock / compensation + ReleaseStock) | Full happy and sad saga paths |
| 33 | Payment timeout/expiry job; saga integration tests with Testcontainers (Postgres + Kafka) | Both paths tested end-to-end |
| 34 | Real provider adapter (Razorpay or Stripe **test mode**): create provider order, frontend checkout, webhook with signature verification + dedupe | Pay with test card on your site |
| 35 | Notification service: consume events, send emails via Mailpit, retry with backoff, DLT | Order-confirmation email arrives |
| 36 | Admin area in Next.js (`/admin`): products, stock, orders, status updates (ship/deliver), **record a manual refund against an order** (refund is issued in the provider dashboard in the MVP) | Admin can run the shop |
| 37 | Rest / buffer | |

**Gate:** a stranger could register, buy a product with a test card, and receive an email.

## Week 6 (Days 38-45): Harden + Launch

| Day | Block | Output |
|---|---|---|
| 38 | Prometheus + Grafana (JVM, HTTP, Kafka lag dashboards); log correlation ID checks. **Privacy features:** `GET /users/me/export`, `DELETE /users/me` (anonymise), log masking test, log/backup retention jobs (~1 day total with Day 39 buffer) | Dashboards; export/delete work |
| 39 | GitHub Actions: extend the Day 8 workflow to path-filtered build/test/docker image push (GHCR, SHA tags, Trivy scan); frontend lint/build; secrets in GitHub | Green pipeline |
| 40 | Automated deploy to VPS from Actions (pull by SHA, health check, rollback) per [DEPLOYMENT](DEPLOYMENT.md) §2.5-2.8; DB backup cron; `.env` hygiene; Nginx security headers, gzip, caching static | Push to `main` deploys |
| 41 | k6 load test of browse + checkout flows; fix top bottleneck; set JVM memory limits | Documented results in `docs/` |
| 41b | **Legal pages:** fill all `[PLACEHOLDER]`s in [docs/legal](legal/README.md), render `/privacy`, `/terms`, `/refunds`, `/cookies`, decide return window/refund timeline, get a lawyer review, write the manual-refund runbook | Legal pages published |
| 42 | **Launch day:** full smoke test, security checklist ([§ below](#security-launch-checklist)), **Trust Audit** ([TRUST_PRINCIPLES](TRUST_PRINCIPLES.md#pre-launch-trust-audit-add-to-the-launch-checklist)), error pages, README polish | **LIVE** |
| 43-45 | Buffer: bugs, UI polish, docs, demo recording | |

### Security launch checklist

- [ ] No secrets in git (scan history); `.env` ignored; prod secrets differ from dev
- [ ] HTTPS only; HSTS; cookies `HttpOnly; Secure; SameSite`
- [ ] Only ports 80/443/SSH open; DB/Redis/Kafka not reachable from internet
- [ ] SSH keys only; non-root containers
- [ ] Rate limit + lockout verified
- [ ] Admin routes return 403 for CUSTOMER
- [ ] Payment webhook rejects bad signatures
- [ ] Price is never taken from the client
- [ ] Backups tested by restoring once
- [ ] Trust Audit passed: data minimisation, cookie banner, no dark patterns, no hidden fees, no fake reviews ([TRUST_PRINCIPLES](TRUST_PRINCIPLES.md#pre-launch-trust-audit-add-to-the-launch-checklist))
- [ ] Legal pages live, placeholders filled, lawyer-reviewed; "Demo store" banner shown if payments are in test mode

---

## Cut list (drop in this order when behind)

1. Guest cart merge
2. Admin UI polish -> admin via simple tables/forms
3. Razorpay/Stripe adapter -> simulator only (clearly labelled "demo payment")
4. Grafana dashboards beyond JVM + HTTP
5. Notification DLT/retry sophistication (keep one email: order confirmed)
6. k6 beyond one script
7. Account lockout (keep rate limit)

**Never cut:** Flyway, tests on saga/inventory, HTTPS, idempotency, JWT validation in services, outbox, **legal pages, cookie disclosure, data export/delete, server-computed totals**.

Note: the added trust work costs about 1.5 days. It is absorbed by the Day 16/23/30/37/39 buffer slots; if you are behind, cut item 1-3 above first, not these.

## Post-launch (Weeks 7+): depth

Order by learning value: Jenkins -> self-hosted SonarQube -> Kubernetes + Eureka spike -> deeper Terraform (see [DEPLOYMENT §5](DEPLOYMENT.md#5-devops-tools-where-each-one-is-learned)) -> Loki + OpenTelemetry + Jaeger -> Promotion + Review services -> durable cart in PG -> payment refunds & reconciliation -> OpenSearch -> contract testing -> JMeter -> Vault.

## Weekly review (15 min, every Sunday)

- What shipped vs the gate? What did I learn that I can explain without notes?
- Am I behind by > 2 days? Apply the cut list now, not later.
- Update `docs/journal/` and `docs/BACKLOG.md`.
