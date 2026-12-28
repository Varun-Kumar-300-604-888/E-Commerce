# E-Commerce Platform

A microservices e-commerce platform built to **learn modern backend, frontend and DevOps practice by building it end-to-end** and launch a live site in ~6 weeks.

| Doc | Purpose |
|---|---|
| [Architecture](docs/architecture/ARCHITECTURE.md) | Target MVP architecture, data, events, saga, security, infra |
| [Architecture review](docs/architecture/ARCHITECTURE_REVIEW.md) | What was changed from the original design and why |
| [Roadmap](docs/ROADMAP.md) | Day-by-day 6-week plan, gates, cut list, launch checklist |
| [Learning guide](docs/LEARNING_GUIDE.md) | Every concept used: what, where, how to practise |
| [Trust principles](docs/TRUST_PRINCIPLES.md) | Data minimisation, no dark patterns, no hidden fees, no fake reviews, honest cookies, plus the data inventory and pre-launch audit |
| [Legal pages](docs/legal/README.md) | Privacy Policy, Terms & Conditions, Refund Policy, Cookie Policy (draft templates, need lawyer review) |
| [Cookie consent spec](docs/architecture/COOKIE_CONSENT_SPEC.md) | Banner behaviour, data model, acceptance tests |
| [Deployment & DevOps guide](docs/DEPLOYMENT.md) | Full pipeline, server setup, Terraform, CI/CD, rollback, Kubernetes later (read after the app is built) |
| [ADRs](docs/adr) | Recorded architecture decisions |
| [Backlog](docs/BACKLOG.md) | Post-MVP ideas |

## Architecture at a glance

```
Browser -> Nginx (TLS) -> Next.js (storefront + /admin)
                      \-> Spring Cloud Gateway (JWT, rate limit, routing)
                              |-> user-service      (PostgreSQL)
                              |-> catalog-service   (PostgreSQL, Redis cache)
                              |-> cart-service      (Redis)
                              |-> order-service     (PostgreSQL)  --+
                              |-> inventory-service (PostgreSQL)  --+-- Kafka (commands/events, outbox)
                              |-> payment-service   (PostgreSQL)  --+      (simulator + provider adapter)
                                  notification-service (Kafka consumer, email)
```

## Tech stack

Next.js, React, TypeScript, Tailwind | Java 17, Spring Boot, Spring Cloud Gateway, Spring Security (JWT), JPA/Hibernate, Flyway, Resilience4j, OpenFeign | PostgreSQL, Redis, Kafka | Nginx, Docker, Docker Compose | Actuator, Micrometer, Prometheus, Grafana | JUnit 5, Mockito, Testcontainers, k6 | GitHub Actions.

Deferred (post-launch): Kubernetes, Eureka, Loki, OpenTelemetry, Jaeger, OpenSearch, Terraform, JMeter, contract testing.

## Principles

1. Database per service; no cross-service DB access; Flyway only (`ddl-auto=validate`).
2. REST for queries needing an answer now, Kafka for workflow.
3. Outbox + idempotent consumers; the Order Service orchestrates the saga.
4. Security in depth: the gateway is not the only boundary.
5. Tests alongside every feature; never trust client-supplied prices.
6. Ship a vertical slice, then deepen.
7. Our promises to customers: we collect only the data we need, use no dark patterns, charge no hidden fees, publish no fake reviews, and set only essential cookies unless you opt in ([details](docs/TRUST_PRINCIPLES.md)).

## Repository layout (target)

```
frontend/          Next.js app (storefront + /admin)
backend/           parent POM, event-contracts, api-gateway, services/*
infrastructure/    docker-compose, nginx, prometheus, grafana
docs/              architecture, ADRs, API docs, journal
scripts/           helper scripts
.github/workflows/ CI/CD
```

## Prerequisites

JDK 17, Maven 3.9+, Node.js LTS, Docker Desktop (16 GB RAM recommended), Git, an IDE (IntelliJ IDEA or VS Code), a VPS and a domain for the launch week.

## Getting started

1. **Move this project into its own git repository** (`ecommerce-platform`); it currently lives inside another repo's folder, which breaks CI path handling.
2. Follow [Week 0](docs/ROADMAP.md#week-0-days-1-2-setup) in the roadmap.
3. Once infrastructure exists: `docker compose --profile core up -d` from `infrastructure/docker` (to be created in Day 2).

## Working agreement

The code is written by you; the guide (docs + review) explains, reviews and unblocks. Keep a short journal in `docs/journal/` and review progress against the gates every Sunday.

## Status

Planning complete. Next step: Day 1 of the [roadmap](docs/ROADMAP.md).
