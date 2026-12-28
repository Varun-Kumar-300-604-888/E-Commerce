# ADR-0004: Trust and privacy by design

- Status: Accepted
- Date: 2026-12-19

## Context
The store must be honest and lawful from day one: minimal data, no dark patterns, no hidden fees, no fake reviews, transparent cookies, and published legal policies. Retrofitting these is expensive.

## Decision
- Maintain a **data inventory** ([TRUST_PRINCIPLES](../TRUST_PRINCIPLES.md)) as the source of truth; the Privacy Policy and Cookie Policy are derived from it and updated in the same PR as any data change.
- Legal pages live as Markdown in `docs/legal` and are rendered by the frontend at `/privacy`, `/terms`, `/refunds`, `/cookies`, linked from every footer. `scripts/sync-legal.ps1` copies them to `frontend/content/legal` so the frontend Docker build context contains them; the copy is never edited by hand.
- **Totals are computed server-side** by Order Service; payment amount must equal order total (tested).
- Build user-rights features (export, correction, deletion) and consent management (cookie banner per its spec) in the MVP.
- **The MVP requires an account to place an order** (only email, password and name). This is stated openly in the Trust principles; guest checkout is in the backlog and the public promises do not claim otherwise.
- No third-party trackers. No review feature until verified-purchase rules can be enforced; never seed fake ratings.
- Pre-launch Trust Audit is a launch gate.
- **MVP refunds are manual** (provider dashboard) but recorded in the system; the refund policy promises only what that process can deliver within the stated timelines.

## Consequences
- (+) Lower legal and reputational risk; consistent with the security design.
- (-) About 1.5 extra days of work (see roadmap); legal text needs lawyer review and ongoing maintenance; deleting data conflicts with retention rules and needs anonymisation logic.
