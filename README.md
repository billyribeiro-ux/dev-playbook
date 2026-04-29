# Dev Playbook

Personal engineering blueprints. The patterns and decisions I have proven correct in production (or proven wrong, then corrected) for systems I rebuild on every project.

The goal: when starting a new project, hand the relevant document to either a senior dev, a junior dev, or an AI agent. They get the system right on the first pass — no re-deriving, no re-arguing, no half-built versions of decisions I've already made.

## How to use this

**Starting a new project that needs auth?** Read `auth/AUTH_AND_SESSION_STANDARD.md` end-to-end. Implement it. Don't deviate without writing down why in the new project's `CLAUDE.md`.

**Working with an AI agent?** Hand it the relevant standard file directly. Don't paraphrase the rules; the document is written to be the prompt.

**Reviewing someone else's PR?** Section 6 of each standard ("Quality Gates" / "Audit Checklist") is the checklist. Anything failing one of those gates blocks the merge.

**Found a new failure mode in production?** Update the standard. Add the rule, the file:line where the bug lived, and the new "Forbidden" entry. The playbook should grow tighter every time something breaks.

## Index

### Available standards

| Standard | Covers | Pairs with |
|---|---|---|
| [`auth/AUTH_AND_SESSION_STANDARD.md`](auth/AUTH_AND_SESSION_STANDARD.md) | JWTs (HS256, 1h access, 7d refresh, rotation, reuse detection), Argon2id passwords, server-side sessions in Redis, role hierarchy via extractors, `security_events` audit log, MFA/TOTP, OAuth (Google + Apple) with PKCE / state / nonce, production secret startup assertions, fail-closed rate limiting | Payments, Checkout |
| [`payments/PAYMENTS_ARCHITECTURE_STANDARD.md`](payments/PAYMENTS_ARCHITECTURE_STANDARD.md) | Stripe-as-source-of-truth for products / prices / coupons / subscriptions, integer cents, idempotent webhook signature verification, customer portal integration, refund and dispute policy, reconciliation job, test-vs-live promotion checklist | Auth, Checkout |
| [`checkout/CHECKOUT_AND_CART_STANDARD.md`](checkout/CHECKOUT_AND_CART_STANDARD.md) | Single canonical `/api/checkout` endpoint, server-side eligibility validation, server-side coupon attachment with min-purchase gate, transactional order creation, webhook-driven entitlement (`user_products` / `user_course_enrollments` / `user_indicator_access`), cart store + success page polling | Auth, Payments |

### Coming when needed

Empty directories that will hold standards as I write them:

- **`deployment/`** — production secret prefix assertions, rotation playbook, environment promotion (test → live), startup health gates
- **`observability/`** — what to log, what to alarm on, security_audit log routing, PII redaction at the log layer
- **`frontend/`** — Svelte 5 runes patterns, hooks.server.ts contract, CSP construction, auth store + API proxy patterns

## Project recipe

Standard order to apply these on a new SaaS project:

1. **`auth/`** first. Without auth there is no user, and most other systems take a `User`.
2. **`payments/`** before `checkout/`. The Stripe primitives (products, prices, customers, webhook handler skeleton, idempotency table) come before the cart layer that uses them.
3. **`checkout/`** last. It builds on the auth `User` extractor and the Payments webhook contract.

If a project doesn't sell anything, you only need `auth/`.

## Why these three first

These are the systems I have rebuilt — and watched go wrong — on enough projects that I am tired of re-deriving them. Each one has a non-obvious failure mode that I have personally seen ship to production:

- **Auth** has 14+ ways to be subtly broken (RTP audit `AUTH_AUDIT.md`, 2026-04-27, found 14 of them in 1 hour). The standard prescribes the exact pattern that closes each.
- **Payments** drifts when prices are duplicated between Stripe and the app DB. The standard makes Stripe the single source.
- **Checkout** breaks when there are two endpoints, when coupon counters increment in two places, when the success-redirect grants access instead of the webhook. The standard collapses each of those.

## Provenance

Most rules in these standards trace back to a specific production codebase: Revolution Trading Pros (private). Specifically:

- `AUTH_AND_SESSION_STANDARD.md` — derived from RTP's auth implementation **after** PR #570 (security hardening pass that closed 13 of 14 audit gaps from `AUTH_AUDIT.md`).
- `PAYMENTS_ARCHITECTURE_STANDARD.md` — extracted from RTP's Stripe integration after Batches 3.5, 4, 5a, 5b, 5c, 6, 7 (the post-payments-fix-2026-04 state).
- `CHECKOUT_AND_CART_STANDARD.md` — extracted from RTP's `routes/checkout.rs` and `routes/payments.rs::handle_checkout_completed` after Batch 5a (endpoint consolidation) and PR #570 H-4 (coupon double-increment fix).

Every rule cites the failure mode that justifies it. If a rule looks unnecessary, the failure mode is the answer.

## Versioning

These documents are versioned. The current versions:

| Standard | Version | Last updated |
|---|---|---|
| Auth & Session | 1.1 | 2026-04-29 |
| Payments | 1.0 | 2026-04-28 |
| Checkout & Cart | 1.0 | 2026-04-29 |

When a standard updates, the version bumps and the date moves. Old projects that copied an earlier version are not retroactively held to the new one — they were correct as of the version they applied.

## License

Personal use. Not published. Not for redistribution.
