# Deployment & DevOps Guide

Read this **after the application is built** (roadmap Weeks 5-6). Deployment is the last step, but two small parts come earlier: the Docker/Compose work (Day 2, Day 9) and the first manual deploy (Day 15).

Two versions of deployment:

1. **Version 1 (launch):** Docker Compose on one VPS. Ships in the 6 weeks.
2. **Version 2 (post-launch):** Kubernetes. Same pipeline, only the last stage changes.

Related: [ARCHITECTURE §9-11](architecture/ARCHITECTURE.md), [ROADMAP](ROADMAP.md), [Trust principles](TRUST_PRINCIPLES.md) (launch audit).

---

## 1. The full pipeline

```
Developer laptop
   | git push / pull request
   v
GitHub -- webhook --> CI (GitHub Actions; Jenkins later as a learning exercise)
                        1. Checkout
                        2. Build:   mvn verify (compile, unit tests, Testcontainers tests)
                        3. Quality: SonarCloud / SonarQube scan + quality gate
                        4. Package: docker build (multi-stage)
                        5. Scan:    image vulnerability scan (Trivy)
                        6. Publish: push image tagged with the commit SHA to a registry (GHCR)
                        |
                        v  main branch only
                      CD
                        7. Deploy   (SSH + Compose now; kubectl/Helm later)
                        8. Migrate  (Flyway runs on service startup)
                        9. Verify   (health checks + smoke test)
                       10. Roll back to the previous SHA if verification fails
                        v
Server (VPS)
   Nginx (TLS) -> Docker network -> gateway + services + Postgres / Redis / Kafka
                        |
                        v
Monitoring: Prometheus -> Grafana, logs, alerts
```

## 2. Stage by stage

### 2.1 Provision infrastructure (once) - Terraform
Terraform creates the VM, firewall rules, SSH key and DNS records from code: `terraform init`, `plan`, `apply`. The **state file** records what exists. Never commit it (add `*.tfstate*` and `.terraform/` to `.gitignore`); later use remote state. Learn: providers, variables, outputs, state, plan vs apply.

### 2.2 Prepare the server (once)
- Non-root sudo user, SSH keys only, password login disabled.
- Install Docker; enable `ufw` with only ports 22, 80, 443 open.
- Create `/opt/ecommerce/` containing `docker-compose.prod.yml` and a server-only `.env`.
- Add swap (a small VM runs out of memory quickly) and set container memory limits.
- Keep the OS patched.

### 2.3 Build artifacts (every push)
- Maven builds one jar per service.
- **Multi-stage Dockerfile:** build the jar in a Maven image, copy it into a slim JRE 17 image, run as a non-root user.
- Tag images with the **git commit SHA** (never only `latest`) so you can roll back to an exact version.
- Push to a registry (GHCR is free with GitHub); the server pulls from it.

### 2.4 Configuration and secrets
- Images contain no secrets and are identical in every environment. Config arrives via environment variables at runtime.
- Secrets: GitHub Actions secrets for the pipeline, the server's `.env` for runtime. Later: Kubernetes Secrets or Vault.
- Separate credentials per environment and per database. Rotate them at least once as practice.

### 2.5 Deploy - Compose version
The pipeline SSHes into the VPS and runs roughly:

```bash
export TAG=<commit-sha>
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml ps
curl -f http://localhost/actuator/health   # via the proper health route
```

Compose recreates only containers whose image changed. Expect a few seconds of downtime per service; the launch accepts that.

### 2.6 Database migrations
Flyway runs when a service starts. Old and new versions overlap briefly, so migrations must be **backward compatible** ("expand/contract"):

1. Expand: add the new column/table (nullable or with a default).
2. Deploy code that writes/reads both.
3. Backfill.
4. Deploy code that uses only the new shape.
5. Contract: drop the old column in a later release.

Do this exercise once on purpose (for example rename a column the safe way). Never edit an applied migration.

### 2.7 DNS, TLS, traffic
- A DNS **A record** points the domain at the VPS IP.
- Nginx terminates HTTPS with a Let's Encrypt certificate (certbot; auto-renewal; test with `certbot renew --dry-run`).
- Nginx routes `/` to Next.js and `/api` to the gateway. Only Nginx publishes ports; Postgres, Redis and Kafka stay on the internal network.
- Add security headers (HSTS, `X-Content-Type-Options`, CSP) and gzip.

### 2.8 Verify and roll back
- Health checks (`/actuator/health`) gate the deploy.
- Smoke test after deploy: register, log in, list products, optionally place a test order.
- On failure, redeploy the previous SHA (`TAG=<previous-sha>`). Keep a note of the last good SHA.

### 2.9 Operate
- **Observability:** Prometheus + Grafana dashboards (JVM, HTTP latency/errors, Kafka lag, DB pool); alerts for service down, error rate, consumer lag, disk space.
- **Backups:** `pg_dump` cron to off-server storage; **restore once before launch** to prove it works.
- **Logs:** JSON logs with correlation ID; retention 30 days ([Trust principles](TRUST_PRINCIPLES.md)).
- **Updates:** patch the OS and base images regularly; rebuild images on a schedule.
- **Runbook:** keep short procedures for deploy, rollback, restore, rotate a secret, and "site is down".

## 3. Kubernetes version (post-launch)

Stages 2.1-2.4 stay. What changes:

| Compose | Kubernetes |
|---|---|
| One VM | Cluster (`kind` locally, `k3s` on a VPS, or managed) |
| `docker compose up -d` | `kubectl apply` / Helm, later GitOps (Argo CD) |
| Brief downtime on restart | Rolling updates |
| Compose DNS | Service + cluster DNS |
| Nginx config routes | Ingress controller |
| Health checks | Readiness + liveness probes gate traffic |
| Manual scaling | HorizontalPodAutoscaler |
| `.env` | ConfigMaps + Secrets |

Learn Compose first; Kubernetes then solves problems you have already felt. Start with the gateway plus one service, not the whole system.

## 4. Environments

| Environment | Purpose | Where |
|---|---|---|
| Local | Development | Docker Compose, a subset of the stack |
| CI | Tests | Ephemeral runners with Testcontainers |
| Production | Live site | VPS |
| Staging (optional, post-launch) | Pre-prod rehearsal | Second small VM or a Kubernetes namespace |

For the 6 weeks, local + production is enough.

## 5. DevOps tools: where each one is learned

### Track 1 - inside the 6-week launch

| Tool | Where | What you learn |
|---|---|---|
| Maven | Day 1 onward | Lifecycle, BOMs, multi-module builds, surefire/failsafe |
| Docker | Day 2, Day 9 | Images, layers, networks, volumes, health checks, resource limits |
| GitHub Actions (CI/CD) | Start in Week 1 (basic build/test), full deploy Days 39-40 | Workflows, caching, secrets, path filters, deploy over SSH |
| SonarCloud | Added to the Week 1 workflow | Code smells, coverage, quality gate on PRs |
| Prometheus + Grafana | Day 38 | Metrics, dashboards, RED/USE |
| Terraform (small) | Day 15 (VPS, firewall, DNS) | State, providers, plan/apply, variables |

Why CI starts early: it catches bugs while you learn, and Sonar needs coverage from the beginning.

### Track 2 - Weeks 7-12 (depth)

| Order | Tool | Exercise |
|---|---|---|
| 1 | Jenkins | A `Jenkinsfile` doing the same job as the Actions workflow: declarative pipeline, agents, credentials, webhook. Keep GitHub Actions as the real deploy path; do not run two production deploy paths. |
| 2 | Self-hosted SonarQube | Run on a VM; add a quality-gate stage in Jenkins. |
| 3 | Kubernetes | `kind` locally then `k3s`: Deployments, Services, Ingress, ConfigMaps, Secrets, probes, HPA, rolling updates. |
| 4 | Terraform (deeper) | Remote state, modules, workspaces per environment. |
| 5 | Grafana (deeper) | Loki logs, alert rules, trace links (with OpenTelemetry/Jaeger). |

### Hardware note
A 7.7 GB development machine cannot run the full stack plus Jenkins and SonarQube at once.
- Use SonarCloud (free for public repos) until you run SonarQube on a VM.
- Run Jenkins on the VPS/second VM, not next to the whole stack on the laptop.
- Use Compose profiles and `-Xmx256m` per JVM; run only the services you are working on.
- Use `kind`/`k3s` with 2-3 services.

## 6. Learning order for deployment

1. Build an image, run a container, read its logs by hand.
2. Deploy one service to a cheap VM manually with `docker run`.
3. Replace that with Compose + Nginx + TLS (roadmap Day 15, do it manually and slowly).
4. Write the Actions workflow that does the same thing.
5. Add the Terraform scripts that create the VM.
6. Practise failure: break a deploy and roll back, kill a container, restore a backup, expire a certificate in a test.

## 7. First-deploy checklist

- [ ] VM created (ideally via Terraform), SSH keys only, `ufw` on
- [ ] Domain A record points at the VM
- [ ] Docker + Compose installed; `docker-compose.prod.yml` and `.env` on the server (not in git)
- [ ] Images pulled from the registry by commit SHA
- [ ] Nginx + Let's Encrypt working; HTTP redirects to HTTPS
- [ ] Only 80/443/22 reachable from outside (check with an external port scan)
- [ ] Health checks green; smoke test passes
- [ ] Backup job runs and a restore was tested
- [ ] Grafana shows live data; one alert fires when you stop a service
- [ ] Rollback rehearsed once
- [ ] [Security launch checklist](ROADMAP.md#security-launch-checklist) and the [Trust Audit](TRUST_PRINCIPLES.md#pre-launch-trust-audit-add-to-the-launch-checklist) done

## 8. Open decisions (fill in as you decide)

| Decision | Choice |
|---|---|
| Cloud provider for the VPS | [TBD] |
| Container registry | GHCR (default) |
| Domain registrar / DNS | [TBD] |
| Email provider (production SMTP) | [TBD] |
| Payment provider | [TBD] |
