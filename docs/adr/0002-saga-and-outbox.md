# ADR-0002: Orchestrated saga with commands + transactional outbox

- Status: Accepted
- Date: 2026-12-15

## Context
Placing an order spans Order, Inventory and Payment, each with its own database. There are no distributed transactions. Kafka delivers at-least-once.

## Decision
- Order Service is the saga **orchestrator**: it sends commands (`ReserveStock`, `InitiatePayment`, `CommitStock`, `ReleaseStock`) and reacts to events (`StockReserved`, `PaymentCompleted`, ...).
- Every service publishes through a **transactional outbox** (event row written in the same DB transaction as the state change; a polling publisher sends it to Kafka).
- Consumers are **idempotent** via a `processed_messages` table.
- Kafka message key is `orderId`.
- Timeouts for `PAYMENT_PENDING` trigger compensation.
- **Refunds in the MVP are recorded, not automated.** An admin issues the refund in the provider dashboard and records it (`refunds` table, `PaymentRefunded` event, `orders.refund_due` cleared). Automated refunds via a `RefundPayment` command are deferred. See [ARCHITECTURE §7](../architecture/ARCHITECTURE.md#manual-refund-recording-mvp).

## Consequences
- (+) No lost or phantom events; failures are recoverable; the flow is visible in one place.
- (-) More tables and moving parts; eventual consistency visible to the UI (polling needed); polling adds small latency.

## Alternatives considered
Choreography only (harder to follow/debug); 2PC/XA (not supported across Kafka + Postgres in practice); Debezium CDC outbox (powerful but extra infra; revisit post-launch).
