# ADR-0001: MVP scope and deferred items

- Status: Accepted
- Date: 2026-12-15

## Context
The original plan has 9 services, 15 phases and many infrastructure technologies. The site must be live in ~6 weeks, built solo, by someone learning each concept.

## Decision
Ship 8 backend components (gateway + 7 services), one Next.js app (storefront + `/admin`), Docker Compose on one VPS. Defer promotion/review services, Eureka, Kubernetes, Terraform, OpenSearch, Loki/OTel/Jaeger, JMeter, contract testing, durable cart, refunds/reconciliation/fraud rules.

## Consequences
- (+) Achievable timeline with a buffer; every core distributed-systems concept (gateway, JWT, Redis, Kafka, saga, outbox, idempotency, locking) is still covered.
- (-) Some learning goals move to post-launch; Redis-only carts are lost if Redis data is lost.
