# E-Commerce Platform

A microservices e-commerce platform: Next.js storefront and admin, a Spring Cloud Gateway, seven Spring Boot services, PostgreSQL, Redis and Kafka, deployed with Docker Compose behind Nginx.

## Documentation

| Document | Answers |
|---|---|
| [Architecture](docs/architecture/ARCHITECTURE.md) | **What** is built: services, data, events, saga, security, infrastructure, repository layout |
| [Roadmap](docs/ROADMAP.md) | **When** it is built: day-by-day delivery plan, gates, cut list, launch checklist |
| [ADRs](docs/adr) | **Why** a design was chosen |
| [Backlog](docs/BACKLOG.md) | What is deliberately postponed |
| [Architecture review](docs/architecture/ARCHITECTURE_REVIEW.md) | How the original design was changed for the MVP |
| [Deployment and DevOps](docs/DEPLOYMENT.md) | Pipeline, server setup, CI/CD, rollback, operations |
| [Trust principles](docs/TRUST_PRINCIPLES.md) | Data minimisation, no dark patterns, no hidden fees, no fake reviews, honest cookies; data inventory and pre-launch audit |
| [Legal pages](docs/legal/README.md) | Privacy Policy, Terms and Conditions, Refund Policy, Cookie Policy (draft templates, lawyer review required) |
| [Cookie consent spec](docs/architecture/COOKIE_CONSENT_SPEC.md) | Banner behaviour, data model, acceptance tests |

## Architecture at a glance

```
Browser -> Nginx (TLS) -> Next.js (storefront + /admin, BFF for auth cookies)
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

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Java 17, Spring Boot, Spring Cloud Gateway, Spring Security (JWT), JPA/Hibernate, Flyway, Resilience4j, OpenFeign
- **Data and messaging:** PostgreSQL, Redis, Apache Kafka
- **Infrastructure:** Nginx, Docker, Docker Compose
- **Observability:** Actuator, Micrometer, Prometheus, Grafana
- **Quality and delivery:** JUnit 5, Mockito, Testcontainers, k6, GitHub Actions, GHCR, SonarCloud, Trivy

Post-launch: Kubernetes, Terraform, Jenkins, SonarQube, Eureka, Loki, OpenTelemetry, Jaeger, OpenSearch, Vault. See the [backlog](docs/BACKLOG.md).

## Principles

1. Database per service; no cross-service database access; Flyway only (`ddl-auto=validate`).
2. REST for queries that need an answer now, Kafka for workflow.
3. Outbox and idempotent consumers; the Order Service orchestrates the saga.
4. Security in depth: the gateway is not the only boundary.
5. Tests with every feature; the server computes prices and totals, never the client.
6. Ship a vertical slice, then deepen.
7. Customer promises: only the data we need, no dark patterns, no hidden fees, no fake reviews, essential cookies only unless the user opts in ([details](docs/TRUST_PRINCIPLES.md)).

## Repository layout

```
E-Commerce/
├── frontend/          Next.js app (storefront + /admin)
├── backend/           parent POM, event-contracts, api-gateway, services/*
├── infrastructure/    docker, nginx, prometheus, grafana (terraform, kubernetes later)
├── docs/              architecture, ADRs, legal, database, api
├── scripts/           legal sync, seed data, smoke tests, load tests
└── .github/           workflows (reusable backend CI + per-service callers), PR template
```

The full tree and its rules are in [Architecture §12](docs/architecture/ARCHITECTURE.md#12-repository-layout).

## Prerequisites

JDK 17, Maven 3.9+, Node.js LTS, Docker Desktop, Git. A VPS (>= 8 GB RAM) and a domain are needed for deployment. The full stack is memory-hungry; run subsets with Compose profiles ([Deployment §6](docs/DEPLOYMENT.md#6-local-resource-limits)).

## Getting started

1. Clone this repository and configure the git identity.
2. Add the root `.gitignore`, create the monorepo directories and `backend/pom.xml` ([Roadmap Day 1](docs/ROADMAP.md#week-0-days-1-2-repository-and-infrastructure-foundation)).
3. Start the infrastructure from `infrastructure/docker`: `docker compose --profile core up -d` (created on Day 2).

## Status

Architecture and planning completed.
Current milestone: repository foundation (Roadmap Days 1-2).
Next milestone: user/auth service, gateway and the first storefront pages (Week 1).
