# Learning Guide

For every concept: **what it is**, **where you use it**, **how to practice**, and **"you understand it when..."**. Learn it *just before* the roadmap block that needs it. Primary sources: official docs (Spring, Docker, Kafka, PostgreSQL, Redis, Next.js), microservices.io (patterns), and the book *Designing Data-Intensive Applications* (read chapters on replication/transactions/streams over time, not upfront).

Tip: write each "understand it when" answer in your own words in `docs/journal/`. If you can't, you haven't learned it yet.

---

## A. Java & Spring foundations (Week 1)

| Concept | Where | Practice | Understand it when you can... |
|---|---|---|---|
| Spring IoC / DI, beans, `@Configuration` | everywhere | Create two beans with a dependency; use constructor injection | explain what the container does at startup and why constructor injection is preferred |
| Spring Boot auto-configuration, profiles, `application.yml` | everywhere | Add `dev` and `docker` profiles with different DB URLs | explain how a starter dependency changes behaviour |
| REST: controllers, DTOs, status codes, `@Valid` | all services | Return 201/400/404/409 correctly | explain why entities should not be returned from controllers |
| Global exception handling (`@RestControllerAdvice`) | all services | One error JSON format (`code`, `message`, `traceId`) | |
| JPA/Hibernate: entities, relations, lazy loading, N+1, `@Transactional` | all services | Reproduce an N+1, fix with fetch join | explain the persistence context and when SQL is actually issued |
| Flyway | all DB services | Add a migration, then a failing one, then fix forward | explain why you never edit an applied migration |
| Maven multi-module, parent POM, BOM | repo | Build a single service from the parent | |
| JUnit 5 + Mockito | all | Unit-test a service with mocked repo | tell a unit test from an integration test |
| Testcontainers | integration tests | Run a repository test against real Postgres | |

## B. Security (Week 1)

| Concept | Where | Practice | Understand it when you can... |
|---|---|---|---|
| Authentication vs authorization | user, gateway | | give an example where a user is authenticated but not authorized |
| Password hashing (BCrypt, salts, work factor) | user | Hash the same password twice, compare output | explain why hashing is not encryption and why salt matters |
| JWT structure (header.payload.signature), claims, expiry | user, gateway | Decode a token at jwt.io (never with real prod tokens) | explain what the signature protects and what it does not (payload is readable) |
| Symmetric vs asymmetric signing, JWKS | user, gateway, services | Verify a token in another service with only the public key | explain why services don't need the signing secret |
| Refresh-token rotation + reuse detection | user | Replay an old refresh token; see the family revoked | |
| RBAC, `@PreAuthorize`, method security | services | Call an admin endpoint as CUSTOMER -> 403 | |
| CORS | gateway | Trigger and fix a browser CORS error | explain preflight requests |
| Rate limiting (token bucket), lockout | gateway, user | Hammer `/login` with a script | |
| OWASP Top 10 (injection, broken access control, ...) | all | Read the list; check each against your code | |
| Secrets handling | infra | Rotate a secret without code change | |

## C. Databases (Weeks 2-4)

| Concept | Where | Practice | Understand it when you can... |
|---|---|---|---|
| Indexes (B-tree, GIN), `EXPLAIN ANALYZE` | catalog | Query 200k seeded rows with and without index | read a query plan and spot a seq scan |
| Full-text search (`tsvector`, ranking) | catalog | Search "wireless mouse" | |
| Pagination: offset vs keyset | catalog, orders | Compare on a large table | explain why offset gets slow |
| Transactions & isolation levels (read committed, repeatable read, serializable) | inventory, order, payment | Reproduce a lost update in two psql sessions | explain what anomalies each level prevents |
| Optimistic locking (`@Version`) | inventory | Two threads update the same row | describe what exception occurs and how to retry |
| Pessimistic locking (`FOR UPDATE`) | inventory | Compare throughput vs optimistic | choose between them for a given contention level |
| Connection pooling (HikariCP) | all | Exhaust the pool with a slow query | |
| Database-per-service and its consequences | architecture | | explain why joins across services are replaced by APIs/events and what that costs (eventual consistency) |

## D. Redis (Weeks 2-3)

| Concept | Where | Practice | Understand it when you can... |
|---|---|---|---|
| Data structures: strings, hashes, sets, TTL | cart, cache | Model a cart as a hash | |
| Caching strategies: cache-aside, TTL, invalidation | catalog | Measure latency with/without cache | explain stale data risk and how invalidation fixes it |
| Atomic ops (`INCR`, `HINCRBY`, Lua, transactions) | cart, rate limit | Run 100 concurrent increments | explain why read-modify-write in app code is unsafe |
| Distributed lock (optional) | stretch | Implement a naive `SET NX PX` lock | explain why locks need expiry and fencing caveats |

## E. Distributed-systems patterns (Weeks 3-5) - the core of the project

| Concept | Where | Practice | Understand it when you can... |
|---|---|---|---|
| Sync vs async communication | architecture | | pick one for a given interaction and justify |
| Kafka: topics, partitions, keys, consumer groups, offsets, lag | order, inventory, payment, notification | Spike: 3 partitions, 2 consumers, see rebalancing | explain why the key `orderId` gives per-order ordering |
| Delivery semantics: at-most/at-least/exactly-once | Kafka | Kill a consumer mid-message and observe redelivery | explain why exactly-once is really "at-least-once + idempotency" |
| Idempotency (API keys, idempotent consumers) | order, payment, inventory | Send the same request/message 5 times | |
| Dual-write problem & Transactional Outbox | order, inventory, payment | Crash the app between commit and publish; see the outbox recover | |
| Saga (orchestration vs choreography), compensation | order | Force each failure branch | draw the saga with all failure paths from memory |
| State machines | order, payment | Enum transitions with a validator | |
| Eventual consistency | all | Observe the window between order PENDING and CONFIRMED | |
| Retries, backoff, jitter, DLT | consumers | Throw a poison message; see it land in `.DLT` | |
| Timeouts, circuit breaker, bulkhead (Resilience4j) | Feign calls | Stop Catalog; watch the breaker open | explain closed/open/half-open |
| Webhooks: signature verification, replay, dedupe | payment | Send a forged webhook | |
| Concurrency & race conditions | inventory, cart | The oversell lab (Day 22) | |
| CAP / consistency trade-offs (conceptual) | architecture | | |

## F. Frontend (Weeks 2-5)

| Concept | Practice | Understand it when you can... |
|---|---|---|
| React components, props, state, effects | Build ProductCard, CartItem | |
| TypeScript types for API responses | Type every API call | |
| Next.js App Router: server vs client components, routing, layouts | Product pages as server components, cart as client | explain where code runs and why |
| Data fetching/caching in Next.js; Route Handlers | Cookie BFF for auth | |
| Forms, validation, error states | Checkout form | |
| Auth in the browser (cookies vs storage, XSS/CSRF) | Implement login | explain why localStorage tokens are risky |
| Tailwind + component kit | Responsive layout | |

## G. Infrastructure & DevOps (Weeks 0, 2, 6)

| Concept | Where | Practice | Understand it when you can... |
|---|---|---|---|
| Docker image vs container, layers, multi-stage builds | all | Shrink an image by 3x | |
| Compose: networks, volumes, env, depends_on + health checks, profiles | infra | Break DNS on purpose | explain container DNS (`http://catalog-service`) |
| Reverse proxy (Nginx), TLS termination, headers | infra | Proxy `/` and `/api` | |
| DNS, domains, Let's Encrypt/certbot | deploy | | |
| Linux basics on VPS: ssh keys, firewall (ufw), systemd, logs | deploy | | |
| Load balancing | Nginx upstream (stretch) | Run two instances, watch round robin | |
| CI/CD (GitHub Actions: jobs, caching, secrets, path filters) | repo | | |
| Backups & restore | deploy | Restore into a fresh DB | |

## H. Observability & performance (Week 6, deeper post-launch)

| Concept | Practice | Understand it when you can... |
|---|---|---|
| Metrics (counter, gauge, histogram), RED/USE methods | Build a latency dashboard | |
| Structured logging + correlation IDs | Trace one request across 3 services in logs | |
| Health checks (liveness vs readiness) | | |
| Distributed tracing (post-launch) | Jaeger waterfall for checkout | |
| Load testing (k6), percentiles (p95/p99) | Test checkout flow | explain why averages hide problems |

## I. Payments domain (Week 5)

| Concept | Understand it when you can... |
|---|---|
| Authorization vs capture vs settlement | describe the money flow of one card payment |
| Why you don't store card data (PCI DSS scope; hosted checkout) | |
| Money as integers/BigDecimal, currency, rounding | |
| Refunds, chargebacks, reconciliation (conceptual now, build later) | |

## I2. Privacy, consent and ethical design (Weeks 2, 5, 6)

| Concept | Where | Practice | Understand it when you can... |
|---|---|---|---|
| Data minimisation, purpose limitation, retention | all services | Build the data inventory; delete one column you can't justify | justify every personal-data field, or remove it |
| Personal data vs sensitive data; anonymisation vs pseudonymisation | user, order | Implement `DELETE /users/me` | explain why a hashed email is still personal data |
| Data subject rights (access, correction, erasure) | user | Build export and delete | explain the conflict between erasure and tax record retention |
| Consent vs legitimate interest vs necessity | frontend | Classify each cookie | explain why essential cookies need no consent but must be disclosed |
| Cookies/storage: HttpOnly, Secure, SameSite, first vs third party | frontend | Inspect cookies in DevTools | |
| Consent UX and dark patterns (CCPA 2023 list) | frontend, checkout | Audit your own checkout against the 13 patterns | spot confirm-shaming, drip pricing and pre-ticked boxes |
| Server-side price calculation, price integrity | order, payment | Test that charged amount equals displayed total | explain why client-sent totals are a vulnerability |
| Log hygiene (PII masking) | all services | Unit test a log masker | |
| Marketplace trust: verified reviews | review (later) | Design the verified-purchase check | |
| Regulatory overview (DPDP Act, Consumer Protection (E-Commerce) Rules, GDPR if relevant) | legal docs | Read the primary text; list obligations that affect your code | separate what is engineering from what needs a lawyer |

## J. Post-launch tracks (pick later)

Kubernetes (Pods, Deployments, Services, Ingress, probes, HPA), Eureka/service registry, OpenSearch, contract testing, Terraform, Vault, DB replication/partitioning, CDN/WAF.

---

## How to study efficiently (45 min before each block)

1. Read the official "getting started" page for the tech.
2. Build the smallest toy example in a scratch folder (outside the repo).
3. Break it on purpose once.
4. Then build the real thing in the project.

## Self-check cadence

- End of every week: explain 3 concepts out loud as if to a teammate.
- Before launch: draw from memory (a) request path, (b) saga with failures, (c) auth/refresh flow. If you can, you own the project.
