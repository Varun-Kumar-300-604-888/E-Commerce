# Legal Documents

| Document | File |
|---|---|
| Privacy Policy | [PRIVACY_POLICY.md](PRIVACY_POLICY.md) |
| Terms and Conditions | [TERMS_AND_CONDITIONS.md](TERMS_AND_CONDITIONS.md) |
| Refund and Cancellation Policy | [REFUND_POLICY.md](REFUND_POLICY.md) |
| Cookie Policy | [COOKIE_POLICY.md](COOKIE_POLICY.md) |

Related: [Trust Principles](../TRUST_PRINCIPLES.md), [Cookie consent spec](../architecture/COOKIE_CONSENT_SPEC.md).

## Important: these are drafts, not legal advice

These are plain-language **templates** written against the project's real data flows. Before taking real customers or real money:

1. Fill every `[PLACEHOLDER]`.
2. Have them **reviewed by a lawyer** qualified in your jurisdiction. They assume **India** (DPDP Act 2023 and its rules, Consumer Protection Act 2019, Consumer Protection (E-Commerce) Rules 2020, IT Act 2000, CCPA Dark Patterns Guidelines 2023). If you sell to the EU/UK, GDPR/ePrivacy rules also apply; if to California, CCPA/CPRA. Rules and effective dates change, so verify the current status.
3. Keep them **true**. A policy that says something the system doesn't do is worse than no policy. Every claim maps to a row in the [data inventory](../TRUST_PRINCIPLES.md#data-inventory-source-of-truth-for-the-privacy-policy) or a roadmap task.

## Business details you must decide (used as placeholders)

| Placeholder | Meaning |
|---|---|
| `[BUSINESS NAME]` | Legal name of the seller (company, LLP, or proprietor) |
| `[BRAND NAME]` | Store name shown to customers |
| `[WEBSITE URL]` | Temporary: `https://homemadefoods.dpdns.org`. Replace with the permanent domain before launch ([Deployment §9](../DEPLOYMENT.md#9-domain)) |
| `[REGISTERED ADDRESS]` | Registered/physical address (required to be displayed) |
| `[SUPPORT EMAIL]` / `[SUPPORT PHONE]` | Customer contact |
| `[GRIEVANCE OFFICER NAME/EMAIL]` | Required for e-commerce entities in India; acknowledge within 48 hours, resolve within one month (Consumer Protection (E-Commerce) Rules 2020, verify current text) |
| `[GSTIN]` | If registered for GST |
| `[EFFECTIVE DATE]` | Date of publishing; update on every change |
| `[RETURN WINDOW]` | Decision needed (suggested 7 days) |
| `[REFUND TIMELINE]` | Decision needed (suggested 5-7 business days after approval) |
| `[SHIPPING AREAS]` | Where you deliver |
| `[GOVERNING CITY]` | Court jurisdiction city |

## Demo / test-mode honesty

If the launched site uses **test-mode payments or sample products**, you must not look like a real shop that takes real money. Show a visible, non-dismissable banner: *"Demo store: payments are simulated and no goods will be shipped."* In that case the Terms apply as a demo notice and the refund policy is informational. Switch to the real versions only when you have a registered business, real stock and live payment credentials.

## How the frontend uses these

The Markdown files are the source of truth. The frontend renders them as static routes `/privacy`, `/terms`, `/refunds`, `/cookies`. Because the frontend Docker build context is `frontend/`, `scripts/sync-legal.ps1` copies `docs/legal/*.md` to `frontend/content/legal/` before each build; the copy is generated and never edited by hand. Link all four pages from the footer on every page, plus a **"Cookie settings"** link that reopens the consent dialog. Show the "last updated" date on each page and keep a changelog (git history is enough).

## Maintenance rules

- Any change to what personal data is collected, stored, shared or retained requires: update the data inventory -> update the Privacy Policy -> bump the effective date, **in the same PR**.
- Any new cookie/storage key requires a row in the Cookie Policy table.
- Material changes: notify registered users by email before they take effect.
