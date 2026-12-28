# Cookie Consent Banner - Specification

**Status:** specification for the frontend implementation (Next.js + TypeScript + Tailwind): behaviour, data model and acceptance tests.

Related: [Cookie Policy](../legal/COOKIE_POLICY.md), [Trust Principles](../TRUST_PRINCIPLES.md#5-honest-cookies-and-consent).

## 1. Honest scope for the MVP

The MVP sets **only strictly necessary** cookies, which legally need no consent. The banner is still built because (a) you want users to see and control choices, (b) it makes the site ready for optional analytics later, and (c) it keeps promises visible. The banner must therefore **not pretend** that it is blocking trackers that don't exist: its copy states "We only use essential cookies" while still offering Preferences.

## 2. Categories

| Category | Default | Consent required | Examples |
|---|---|---|---|
| Strictly necessary | On, locked | No | auth, cart, consent record, CSRF |
| Analytics | **Off** | Yes | (none at launch) |
| Marketing | **Off** | Yes | (none at launch) |

## 3. Behaviour rules (all mandatory)

1. **Equal prominence:** "Accept all" and "Reject non-essential" are the same size, shape and visual weight, in the same row. No grey "decline" link.
2. **No pre-ticked** optional toggles. Defaults are off.
3. **No cookie wall:** the site works fully if the user rejects or ignores the banner. Never block content or checkout behind consent.
4. **No nagging:** shown once; after a decision it is not shown again until the consent expires or categories change. Closing with "Reject" is the equivalent of declining. Ignoring it counts as no consent for optional categories.
5. **No optional scripts before consent:** analytics/marketing code is not loaded (not even fetched) until the user opts in. Necessary cookies are set normally.
6. **Easy withdrawal:** a persistent "Cookie settings" link in the footer on every page reopens the dialog; withdrawing is as easy as granting. On withdrawal, delete the optional cookies and stop the scripts.
7. **Neutral wording:** no confirm-shaming, no urgency, no "improve your experience" euphemisms. Say what each category does.
8. **Accessible:** keyboard navigable, focus trap in the dialog, Escape = close without changing, correct ARIA roles/labels, sufficient contrast, works on mobile without covering the whole page (a bottom bar that doesn't block the content).
9. **Versioned:** consent stored with a policy version; if the version changes, ask again.
10. **Expiry:** consent expires after 12 months and the banner is shown again.

## 4. Copy (starter text; refine)

Banner: "We use essential cookies to make this site work (login, cart). We don't use advertising or tracking cookies. [Preferences] [Reject non-essential] [Accept all]  - [Cookie Policy]"

Preferences dialog: one row per category with a plain description and a toggle; "Strictly necessary" shown as always on. Buttons: "Save choices", "Accept all", "Reject non-essential".

## 5. Data model

Stored in first-party cookie `consent_v1` (not localStorage, so server components can read it):

```json
{ "v": 1, "analytics": false, "marketing": false, "ts": "2026-12-19T06:00:00Z" }
```

Attributes: `Path=/`, `Max-Age=31536000` (12 months), `SameSite=Lax`, `Secure`. No personal data inside. Optional, not required for MVP: log consent events (anonymous id, choices, version, timestamp) in a small table to demonstrate what was chosen. If added, put it in the [data inventory](../TRUST_PRINCIPLES.md#data-inventory-source-of-truth-for-the-privacy-policy) and the Privacy Policy.

## 6. Suggested implementation outline

- `ConsentProvider` (client component) with `useConsent()`: `{ choices, hasDecided, open, accept(), reject(), save() }`.
- Read the cookie on the server in the root layout so the banner doesn't flash for returning visitors.
- `<ConsentBanner/>` and `<PreferencesDialog/>` rendered from the root layout.
- `<ConsentGate category="analytics">` wrapper that mounts optional scripts only after consent; unit-test that it renders nothing without it.
- Footer `<button>` "Cookie settings" calls `open()`.
- Keep the cookie name/version/categories in a single typed constants file.
- Technical notes: `HttpOnly`, `Secure`, `SameSite` and `Max-Age` attributes; read the cookie on the server with Next.js `cookies()` and on the client with `document.cookie`; a React context for state; an ARIA-compliant dialog with focus management.

## 7. Acceptance tests (write these)

- [ ] Fresh profile: banner visible; no `consent_v1` yet; only necessary cookies present.
- [ ] Accept and Reject buttons have equal size/style (visual check + a component test that both share the same variant).
- [ ] Reject: `consent_v1` has analytics/marketing false; no optional script requests in the Network tab.
- [ ] Accept all: values true; optional scripts load (use a dummy gated script).
- [ ] Reload: banner does not reappear.
- [ ] Footer "Cookie settings": dialog reopens with current choices; withdrawing deletes optional cookies.
- [ ] Bumping `v`: banner reappears.
- [ ] Keyboard only: can reach, operate and close everything; Escape closes without saving a change.
- [ ] Site and checkout fully usable after "Reject".
- [ ] Cookie list in DevTools = Cookie Policy table.
