# ADR-0001: MVP scope and deferred items

- Status: Accepted
- Date: 2026-12-15

## Context
The original plan has 9 services, 15 phases and many infrastructure technologies. The site must be live in about 6 weeks, built by a single developer.

## Decision
Ship 8 backend components (gateway + 7 services), one Next.js app (storefront + `/admin`), Docker Compose on one manually provisioned VPS. Defer promotion/review services, Eureka, Kubernetes, **Terraform**, OpenSearch, Loki/OTel/Jaeger, JMeter, contract testing, durable cart, automated refunds, reconciliation and fraud rules. Refunds are recorded manually in the MVP ([ADR-0002](0002-saga-and-outbox.md)).

## Consequences
- (+) Achievable timeline with a buffer; every core distributed-systems capability (gateway, JWT, Redis, Kafka, saga, outbox, idempotency, locking) is still delivered.
- (-) Some capabilities move to the [backlog](../BACKLOG.md); Redis-only carts are lost if Redis data is lost; infrastructure is provisioned by hand until Terraform is adopted.
