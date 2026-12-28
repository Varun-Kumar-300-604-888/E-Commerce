# Trust Principles

Five public promises. Each one is a **product rule, an engineering rule and a launch-gate check**, not just text on a policy page. The legal pages in [docs/legal](legal/README.md) repeat them in plain language.

| # | Promise | Public wording |
|---|---|---|
| 1 | Data minimisation | "We only collect the data we need to run your order and your account." |
| 2 | No dark patterns | "We never trick, pressure or trap you." |
| 3 | No hidden fees | "The price you see is the price you pay, including every charge, before you pay." |
| 4 | No fake reviews | "Every review is from a real, verified buyer. We never write, buy, or selectively delete reviews." |
| 5 | Honest cookies and consent | "Only essential cookies by default. Everything else needs your explicit choice." |

---

## 1. Data minimisation

**Rule:** if a field has no named purpose in the data inventory below, it is not collected.

### Data inventory (source of truth for the Privacy Policy)

| Data | Collected when | Purpose | Stored in | Retention |
|---|---|---|---|---|
| Email | Registration | Login, order/payment emails | user_db | Until account deletion |
| Password | Registration | Authentication | user_db, **BCrypt hash only** | Until deletion/change |
| Name | Registration or checkout | Address label, emails | user_db / order_db | Until deletion (order copy: see orders) |
| Phone | Checkout, **only if the courier requires it** | Delivery contact | order_db | With the order |
| Shipping address | Checkout | Delivery | order_db (snapshot on the order) | Order retention period |
| Order and invoice records | Checkout | Fulfilment, tax and accounting law | order_db, payment_db | Legal period (confirm with an accountant; commonly 6-8 years in India) |
| Payment reference and status | Payment | Confirm/refund payments | payment_db | Legal period |
| Card/UPI/bank details | **Never reaches our systems** | - | Payment provider only | - |
| Refresh-token record (hashed), failed-login counter | Login | Security, lockout | user_db | Token life / 30 days after expiry |
| IP address, user agent | Every request | Abuse prevention and security logs | Gateway/service logs | 30 days |
| Opaque user ID (UUID) | Authenticated requests | Correlate logs for debugging and security (pseudonymous personal data) | Application logs | 30 days |
| Support messages | When the customer contacts support | Resolve the request | Support mailbox | [12 months] after resolution |
| Notification records (type, recipient email, status) | Emails sent | Delivery tracking and retries | notification_db | [90 days]; deleted on account deletion |
| Backups of all databases | Daily | Disaster recovery | Off-server storage | [30 days], then overwritten; a deleted user disappears from backups within that window |
| Cart contents | Cart use | Shopping | Redis | TTL (7-30 days) |
| Consent choice | Cookie banner | Prove and honour the user's choice | Browser cookie (+ optional server log) | 12 months, then ask again |

**Not collected, by design:** date of birth, gender, precise location, contacts, device fingerprints, advertising IDs, social-media profiles, browsing history for profiling, data from third-party brokers.

### Engineering rules

- DTOs and tables contain only inventory fields. Adding a column that holds personal data requires a new row in the inventory in the same pull request.
- No third-party trackers, pixels or ad SDKs. Any analytics must be self-hosted/cookieless or consent-gated (see the [cookie consent spec](architecture/COOKIE_CONSENT_SPEC.md)).
- **Never log** passwords, tokens, emails, names, full addresses, phone numbers or request bodies containing them. The only user identifier in logs is the opaque user ID (UUID), treated as personal data with 30-day retention. Add a unit test for the log masker.
- Kafka events carry IDs, not personal data, wherever possible. Notification service looks up the email at send time (or the event carries the minimum: recipient email and first name).
- Logs and DB backups follow the retention column. Backups older than the retention window are deleted.
- **User rights are features, not emails:**
  - `GET /api/v1/users/me/export` returns the user's data as JSON.
  - `PUT /api/v1/users/me` lets the user correct their name and email (profile page).
  - `DELETE /api/v1/users/me` deletes or anonymises the account and propagates `UserDeleted` to the other services ([deletion table](architecture/ARCHITECTURE.md#account-deletion-across-services)); only the order and invoice records the law requires are kept, with the user link removed.
  - Marketing email is **opt-in**, unticked by default, with one-click unsubscribe. Transactional emails (order, payment, password reset) are not marketing.
- Test accounts and seed data must never contain real people's data.

## 2. No dark patterns

Reference: India's *Guidelines for Prevention and Regulation of Dark Patterns, 2023* list 13 patterns. Mapping to this project:

| Dark pattern | What it looks like | Our rule |
|---|---|---|
| False urgency | Fake countdowns, "only 2 left!" when untrue | Stock messages come from real inventory data only. No countdown timers unless a real, stated deadline exists. |
| Basket sneaking | Extra items, insurance, donations added to the cart | Cart contains only items the user added. Add-ons are unticked opt-ins. |
| Confirm shaming | "No, I don't like saving money" | Decline buttons are neutral text ("No thanks"). |
| Forced action | Must create an account or accept marketing to buy | **MVP limitation, stated openly:** an account is required to place an order, with only email, password and name asked for. Guest checkout is planned ([backlog](BACKLOG.md)). Marketing consent is never required. |
| Subscription trap | Easy to sign up, hard to cancel | No subscriptions in scope. If added later, cancel is as easy as sign-up. |
| Interface interference | Hiding the reject button, grey "decline", pre-ticked boxes | "Accept" and "Reject" have **equal visual weight**. Nothing is pre-ticked. |
| Bait and switch | Advertised price changes at the end | Price snapshot at add-to-cart is re-verified; if a price changes, **show a clear notice and require re-confirmation**. |
| Drip pricing | Fees appear step by step | Total (items + shipping + taxes + any fee) is visible **before** the payment step, and is exactly what is charged. |
| Disguised advertisement | Ads look like content or reviews | No ads. Sponsored placement, if ever added, is labelled "Sponsored". |
| Nagging | Repeated prompts for rating, newsletter, notifications | At most one prompt per session; dismissal remembered; no modal on first page load. |
| Trick questions | Double negatives in checkboxes | Plain, positive wording: "Send me offers by email" (unticked). |
| SaaS billing | Hidden recurring charges | N/A. No recurring charges. |
| Rogue malware | Deceptive software | N/A. |

**Review gate:** the checkout flow and every consent UI are reviewed against this table before launch (Day 29 and Day 42 in the [roadmap](ROADMAP.md)).

## 3. No hidden fees

- The **order total shown on the cart, checkout and confirmation page is computed by the Order Service**, never the browser. The payment amount equals that number to the paisa; a test asserts `payment.amount == order.total`.
- Price breakdown always lists: item subtotal, discounts, shipping, taxes (state whether prices include GST), total.
- No payment "convenience fee", no surcharge added at the last step. If the payment provider charges us, we absorb it.
- Shipping cost is estimated on the product page/cart and fixed at checkout.
- Currency is always shown (INR). No currency surprises.
- Refund policy states clearly what is and isn't refunded; no restocking fee.
- Tests: an integration test creates an order and asserts the displayed total, stored total and charged amount are identical.

## 4. No fake reviews

- **MVP has no reviews feature**, so none can be fake. Do **not** seed ratings or testimonials into demo data, and do not show "4.8 stars" placeholders.
- When the Review Service is built (post-launch):
  - Only users with a **delivered order** containing that product can review it ("Verified purchase" badge is computed by the service, not user-supplied).
  - One review per user per product; editable, history kept.
  - No incentives for reviews unless clearly disclosed; no review gating (asking only happy customers).
  - Reviews are never deleted or edited by staff for being negative. Removal only for abuse, personal data or illegal content, with the reason recorded in a moderation log.
  - Ratings are computed from all published reviews, not hand-picked.
  - Staff and the owner cannot post reviews on their own products from admin tools.
- Do not display third-party testimonials unless real, attributed and consented to.

## 5. Honest cookies and consent

- Default: **strictly necessary cookies only** (login session, security, consent record). These need no consent but are disclosed in the [Cookie Policy](legal/COOKIE_POLICY.md).
- Optional categories (analytics, marketing) are **off until the user opts in**. In the MVP there are none, and the banner says so honestly.
- Full behaviour in the [cookie consent spec](architecture/COOKIE_CONSENT_SPEC.md).

---

## Pre-launch Trust Audit (add to the launch checklist)

- [ ] Data inventory matches the actual DB columns and Kafka payloads (spot-check each service)
- [ ] Logs contain no passwords, tokens, phone numbers or full addresses (grep a day of logs)
- [ ] Export, correct and delete-my-account work end-to-end, including `UserDeleted` handling in every service
- [ ] No third-party scripts load before consent (browser network tab on a fresh profile)
- [ ] Cookie list in the Cookie Policy equals the cookies actually set (DevTools -> Application)
- [ ] "Reject" and "Accept" look equally prominent; nothing pre-ticked
- [ ] Cart -> checkout -> payment total identical at every step; no fee appears late
- [ ] No fake urgency, fake stock, fake ratings, fake "X people viewing"
- [ ] Footer links to Privacy, Terms, Refund, Cookie policies and a "Cookie settings" link from every page
- [ ] Legal pages have real business details (no `[PLACEHOLDER]` left) and were reviewed by a qualified person
- [ ] A "demo/test mode" notice is shown if payments are in test mode (see [legal README](legal/README.md))
