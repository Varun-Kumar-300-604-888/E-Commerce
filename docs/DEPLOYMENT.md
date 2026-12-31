# Deployment and DevOps

How the platform is built, shipped and operated. Deployment comes last in the [roadmap](ROADMAP.md) (first manual deploy on Day 15, automated deploy on Day 40).

Two deployment targets:

1. **MVP:** Docker Compose on one VPS.
2. **Post-launch:** Kubernetes. The pipeline is the same; only the final stage changes.

Related: [Architecture §9-11](architecture/ARCHITECTURE.md), [Trust principles](TRUST_PRINCIPLES.md) (launch audit).

---

## 1. Pipeline

```
Developer
   | git push / pull request
   v
GitHub -- webhook --> CI (GitHub Actions)
                        1. Checkout
                        2. Build:   mvn -pl services/<svc> -am verify (unit + Testcontainers tests)
                        3. Quality: SonarCloud scan + quality gate
                        4. Package: docker build (multi-stage, context backend/ or frontend/)
                        5. Scan:    Trivy image scan
                        6. Publish: push image tagged with the commit SHA to GHCR
                        |
                        v  main branch only
                      CD
                        7. Deploy   (SSH + Compose now; kubectl/Helm later)
                        8. Migrate  (Flyway runs at service start)
                        9. Verify   (health checks + smoke test)
                       10. Roll back to the previous SHA on failure
                        v
Server (VPS)
   Nginx (TLS) -> Docker network -> gateway + services + PostgreSQL / Redis / Kafka
                        |
                        v
Monitoring: Prometheus -> Grafana, logs, alerts
```

## 2. Stages

### 2.1 Server provisioning (MVP: manual)
- Rent a VPS (>= 8 GB RAM) and point the domain's DNS A record at it.
- Create a non-root sudo user; SSH keys only; disable password login.
- Install Docker and the Compose plugin; enable `ufw` with only ports 22, 80, 443.
- Add swap; set container memory limits.
- Create `/opt/ecommerce/` with `docker-compose.prod.yml` and a server-only `.env` (never in git).
- Keep the OS patched.

Provisioning as code (Terraform) is post-launch; see the [backlog](BACKLOG.md).

### 2.2 Build artifacts
- Maven produces one jar per service.
- **Backend Dockerfiles** are multi-stage (Maven build, then slim JRE 17 runtime, non-root user). The build context is `backend/`, because every service depends on the parent POM and `event-contracts`:
  ```
  docker build -f backend/services/order-service/Dockerfile backend
  ```
  Inside the Dockerfile: `mvn -pl services/order-service -am package`. The gateway uses `backend/api-gateway/Dockerfile` and `-pl api-gateway -am`.
- **Frontend Dockerfile:** context is `frontend/` (`docker build frontend/`). Legal page content must already be in `frontend/content/legal` (generated from `docs/legal` by `scripts/sync-legal.ps1` before the build).
- Tag images with the **git commit SHA** (never only `latest`) so any version can be redeployed exactly.
- Push to GHCR; the server pulls from it.

### 2.3 Configuration and secrets
- Images contain no secrets and are identical in every environment; configuration is injected as environment variables.
- Secrets live in GitHub Actions secrets (pipeline) and the server `.env` (runtime).
- Separate credentials per environment and per database; rotate on a schedule.

### 2.4 Deploy (Compose)
The deploy workflow connects over SSH and runs roughly:

```bash
export TAG=<commit-sha>
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml ps
```

Compose recreates only containers whose image changed. A few seconds of downtime per service is accepted for the MVP.

### 2.5 Database migrations
Flyway runs when a service starts. Old and new versions overlap during a deploy, so migrations must be **backward compatible** (expand/contract):

1. Expand: add the new column/table (nullable or with a default).
2. Deploy code that handles both shapes.
3. Backfill.
4. Deploy code that uses only the new shape.
5. Contract: drop the old column in a later release.

Applied migrations are never edited.

### 2.6 DNS, TLS and traffic
- DNS A record points at the VPS.
- Nginx terminates HTTPS with a Let's Encrypt certificate (certbot, auto-renewal, verified with `certbot renew --dry-run`).
- Nginx sends `/api/v1/**` to the gateway and everything else (including the `/api/auth/**` BFF routes) to Next.js.
- Only Nginx publishes ports; PostgreSQL, Redis and Kafka stay on the internal network.
- Security headers (HSTS, `X-Content-Type-Options`, CSP) and gzip are enabled.

### 2.7 Verify and roll back
- `/actuator/health` of every service gates the deploy.
- A smoke test runs after each deploy: register, log in, list products, optionally place a test order.
- On failure, redeploy the previous SHA (`TAG=<previous-sha>`); the last good SHA is recorded by the deploy workflow.

### 2.8 Operate
- **Metrics:** Prometheus + Grafana (JVM, HTTP latency and errors, Kafka consumer lag, DB pool). Alerts: service down, error rate, consumer lag, disk space.
- **Backups:** `pg_dump` cron to off-server storage; restore is tested before launch.
- **Logs:** JSON logs with correlation ID; 30-day retention ([Trust principles](TRUST_PRINCIPLES.md)).
- **Updates:** patch the OS and rebuild base images regularly.
- **Runbook** (short procedures): deploy, roll back, restore a backup, rotate a secret, site down, record a manual refund.

## 3. Kubernetes (post-launch)

Stages 2.2-2.3 stay the same. What changes:

| Compose | Kubernetes |
|---|---|
| One VM | Cluster (`kind` locally, `k3s` on a VPS, or managed) |
| `docker compose up -d` | `kubectl apply` / Helm, later GitOps (Argo CD) |
| Brief downtime on restart | Rolling updates |
| Compose DNS | Service + cluster DNS |
| Nginx routing | Ingress controller |
| Health checks | Readiness and liveness probes gate traffic |
| Manual scaling | HorizontalPodAutoscaler |
| `.env` | ConfigMaps + Secrets |

Start with the gateway and one service, then expand.

## 4. Environments

| Environment | Purpose | Where |
|---|---|---|
| Local | Development | Docker Compose, a subset of the stack |
| CI | Tests | Ephemeral runners with Testcontainers |
| Production | Live site | VPS |
| Staging (post-launch, optional) | Pre-production rehearsal | Second small VM or Kubernetes namespace |

## 5. Tooling scope

### MVP

| Tool | Used for |
|---|---|
| Maven | Multi-module build, test, package |
| Docker, Docker Compose | Images, local and production runtime |
| Nginx | Reverse proxy, TLS termination |
| GitHub Actions | CI and deploy; reusable backend workflow |
| GHCR | Image registry |
| SonarCloud | Code quality gate (free for public repositories) |
| Trivy | Image vulnerability scanning |
| Prometheus, Grafana | Metrics and dashboards |
| Manual VPS provisioning | Server setup per section 2.1 |

### Post-launch (in order)

1. Jenkins: a `Jenkinsfile` equivalent of the Actions workflow. GitHub Actions remains the production deploy path; there is only one production deploy path at a time.
2. Self-hosted SonarQube on a VM, added as a quality-gate stage in Jenkins.
3. Kubernetes (`kind`/`k3s`), then Eureka evaluation.
4. Terraform: VPS, firewall and DNS as code, then remote state, modules and per-environment workspaces.
5. Loki, OpenTelemetry, Jaeger, Grafana alerting.
6. Vault.

## 6. Local resource limits

The development machine has about 8 GB of RAM, so the full stack cannot run at once alongside Jenkins or SonarQube.
- Run infrastructure plus only the services under development (Compose profiles); JVMs use `-Xmx256m`.
- Use SonarCloud until SonarQube is needed; run Jenkins and SonarQube on a VM, not on the laptop.
- Local Kubernetes runs 2-3 services only.

## 7. First-deploy checklist

- [ ] VPS provisioned, SSH keys only, `ufw` on
- [ ] Domain A record points at the VPS
- [ ] Docker + Compose installed; `docker-compose.prod.yml` and `.env` on the server (not in git)
- [ ] Images pulled from GHCR by commit SHA
- [ ] Nginx + Let's Encrypt working; HTTP redirects to HTTPS
- [ ] Only 80/443/22 reachable from outside (external port scan)
- [ ] Health checks green; smoke test passes
- [ ] Backup job runs and a restore was tested
- [ ] Grafana shows live data; an alert fires when a service is stopped
- [ ] Rollback rehearsed once
- [ ] [Security launch checklist](ROADMAP.md#security-launch-checklist) and [Trust Audit](TRUST_PRINCIPLES.md#pre-launch-trust-audit-add-to-the-launch-checklist) completed

## 8. Open decisions

| Decision | Choice |
|---|---|
| Cloud provider for the VPS | [TBD] |
| Container registry | GHCR |
| Domain registrar / DNS | **Temporary test domain:** `homemadefoods.dpdns.org` (DigitalPlat free domain, expires 28 Dec 2027). **Permanent domain:** [TBD], bought after functional testing and before launch. See section 9 |
| Email provider (production SMTP) | [TBD] |
| Payment provider | [TBD]. Confirm the provider accepts a `dpdns.org` website before choosing (see section 9) |

## 9. Domain

**Temporary test domain:** `homemadefoods.dpdns.org`, managed in the DigitalPlat dashboard (Domain Management -> DNS). It is used to deploy and test the complete application. A permanent paid domain is bought once the functionality has been verified, and before public launch.

| Phase | Domain | Payments | Email |
|---|---|---|---|
| Build and functional testing (Day 15 onward) | `homemadefoods.dpdns.org` | Provider **test mode** only | Mailpit or a test SMTP account |
| Public launch (Day 43) | Permanent paid domain | Live mode only after the provider approves the permanent site | Production SMTP with SPF/DKIM/DMARC on the permanent domain |

### Temporary-domain DNS records (create on Day 15, once the VPS has a fixed IP)

| Type | Name | Value | Purpose |
|---|---|---|---|
| A | `@` | VPS public IPv4 | Site |
| CNAME | `www` | `homemadefoods.dpdns.org` | Optional alias; redirect `www` to the apex in Nginx |

Use the dashboard's "Check DNS" after saving. Keep the TTL at 300 s. The app uses one hostname with path routing (`/` and `/api`), so no extra subdomains are needed; Grafana and other admin tools are not exposed publicly (use an SSH tunnel).

### Limits of the temporary domain
- It is a free name under a shared namespace; the provider can suspend or remove it and gives no continuity guarantee. Do not depend on it for anything long-lived.
- Payment providers usually review the business website before enabling live mode; do not apply for live mode on this domain.
- Mail from a free domain often lands in spam, so do not set up production email on it.
- Let's Encrypt may share rate limits if the namespace is not on the Public Suffix List; use the staging endpoint while testing and keep issuance attempts few.

### Moving to the permanent domain (checklist)
Keep the hostname in configuration only, so the move is a configuration change:

- [ ] Buy the domain; point its DNS A record (and `www`) at the VPS
- [ ] Update `SITE_URL`, Nginx `server_name`, the gateway CORS origin, Next.js public URL and cookie settings
- [ ] Issue a new Let's Encrypt certificate; verify auto-renewal (`certbot renew --dry-run`)
- [ ] Redirect the temporary domain to the permanent one (301), then retire it
- [ ] Update `[WEBSITE URL]` and every placeholder in [docs/legal](legal/README.md); bump the policies' effective date
- [ ] Update payment-provider webhook URLs and allowed domains; apply for live mode with the permanent site
- [ ] Set up production email: SPF, DKIM, DMARC on the permanent domain; send a test to a major mail provider
- [ ] Re-run the [first-deploy checklist](#7-first-deploy-checklist), the security checklist and the Trust Audit

### Name and regulation
The name suggests food products. If the store sells food in India, check licensing (FSSAI registration or licence), labelling rules, GST and the handling of perishable items in the [refund policy](legal/REFUND_POLICY.md) before real sales. A demo store has no such obligation, but must show the "Demo store" banner. Choose the permanent domain and brand name with this in mind.
