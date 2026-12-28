# Backlog

Everything deliberately postponed past the MVP. New ideas go here, not into the MVP scope. Review at each weekly review. Order within a group is the intended order.

## Business features
- [ ] Guest checkout (MVP requires an account; see [Trust principles](TRUST_PRINCIPLES.md))
- [ ] Review service: verified-purchase only, moderation log, no staff deletion of negative reviews
- [ ] Promotion service: coupons and discounts
- [ ] Automated refunds (`RefundPayment` command, provider API) replacing manual recording
- [ ] Payment reconciliation job and fraud rules
- [ ] Durable cart persistence in PostgreSQL
- [ ] Customer self-service return requests (MVP: email to support)
- [ ] Shipping and delivery updates by courier integration
- [ ] Product image upload to object storage (MinIO / S3)
- [ ] Search engine (OpenSearch)
- [ ] Privacy-friendly analytics (self-hosted/cookieless) behind the consent gate
- [ ] Consent event log table (proof of consent)

## Distributed systems
- [ ] Debezium CDC-based outbox
- [ ] Event schema registry
- [ ] Consumer-driven contract testing (Spring Cloud Contract)
- [ ] Pessimistic-lock comparison for inventory (if not done as a stretch)

## Infrastructure and delivery
- [ ] Jenkins pipeline
- [ ] Self-hosted SonarQube
- [ ] Kubernetes (`kind`/`k3s`) and Eureka evaluation
- [ ] Terraform: VPS, firewall, DNS; remote state, modules, workspaces
- [ ] Staging environment
- [ ] Vault for secrets
- [ ] Database replication and partitioning
- [ ] CDN and WAF

## Observability and testing
- [ ] Loki log aggregation
- [ ] OpenTelemetry and Jaeger tracing
- [ ] Grafana alerting
- [ ] Playwright end-to-end browser tests (register, log in, browse, cart, checkout, order history)
- [ ] JMeter load tests

## Ideas
-
