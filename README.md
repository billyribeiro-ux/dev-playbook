# Dev Playbook

Personal engineering blueprints. The patterns and decisions I have proven correct in production (or proven wrong, then corrected) for systems I rebuild on every project.

The goal: when starting a new project, hand the relevant document to either a senior dev, a junior dev, or an AI agent. They get the system right on the first pass — no re-deriving, no re-arguing, no half-built versions of decisions I've already made.

## Two forms, same content

Each system has two forms of its standard:

- **Long-form** (`auth/`, `payments/`, `checkout/`, `observability/`) — full reference. Provenance, rationale, war stories, glossary. ~1500-2000 lines each. **For humans:** read once when you want to understand *why*. **For audits:** the canonical source when reviewing a real codebase against the standard.

- **Prompt-grade** (`prompts/`) — tightened, opinionated, paste-ready. Rules + schema + code patterns + endpoint contracts + done-when checklist. ~250-350 lines each. **For AI agents and quick reference:** load into context, build against, no narrative.

When a long-form doc updates, the prompt version updates too. Both are versioned together.

## How to use this

**Starting a new project that needs auth?**
1. Copy `CLAUDE.md` (the template at this repo's root) to your new project's repo root.
2. Fill in the `<FILL: ...>` placeholders.
3. Reference the prompt files: `@dev-playbook/prompts/auth.md`, etc.
4. Hand it to Claude Code (or any agent). It builds.

**Working with an AI agent?** Hand it the relevant `prompts/<system>.md` file. Don't paraphrase the rules; the file is written to be the prompt.

**Reviewing someone else's PR?** "Done when" / "Quality Gates" sections are the checklist. Anything failing one of those gates blocks the merge.

**Found a new failure mode in production?** Update the long-form first (with the file:line provenance and the new "Forbidden" entry), then sync the prompt version. The playbook should grow tighter every time something breaks.

## Index

### Available standards

| System | Long form | Prompt-grade | Covers |
|---|---|---|---|
| Auth & Session | [`auth/AUTH_AND_SESSION_STANDARD.md`](auth/AUTH_AND_SESSION_STANDARD.md) | [`prompts/auth.md`](prompts/auth.md) | JWTs (HS256, 1h access, 7d refresh, rotation, reuse detection), Argon2id passwords, server-side sessions in Redis, role hierarchy via extractors, `security_events` audit log, MFA/TOTP, OAuth (Google + Apple) with PKCE / state / nonce, production secret startup assertions, fail-closed rate limiting |
| Payments | [`payments/PAYMENTS_ARCHITECTURE_STANDARD.md`](payments/PAYMENTS_ARCHITECTURE_STANDARD.md) | [`prompts/payments.md`](prompts/payments.md) | Stripe-as-source-of-truth for products / prices / coupons / subscriptions, integer cents, idempotent webhook signature verification, customer portal integration, refund and dispute policy, reconciliation job, test-vs-live promotion checklist |
| Checkout & Cart | [`checkout/CHECKOUT_AND_CART_STANDARD.md`](checkout/CHECKOUT_AND_CART_STANDARD.md) | [`prompts/checkout.md`](prompts/checkout.md) | Single canonical `/api/checkout` endpoint, server-side eligibility validation, server-side coupon attachment with min-purchase gate, transactional order creation, webhook-driven entitlement, cart store + success page polling |
| Observability | [`observability/OBSERVABILITY_STANDARD.md`](observability/OBSERVABILITY_STANDARD.md) | [`prompts/observability.md`](prompts/observability.md) | Three pillars (logs, metrics, traces), structured logging contract with canonical event-name catalog, PII redaction pipeline, four golden signals + business metrics, cardinality budget, OpenTelemetry / sampling strategy, alert tiers + starter catalog, `/health/live` vs `/health/ready` contract, cost discipline, frontend instrumentation |

### Per-project template

- [`CLAUDE.md`](CLAUDE.md) — fillable template for the per-project contract. Copy to each new project's repo root, fill in the blanks (~150 lines once filled), and Claude Code auto-loads it. Combined with the four prompt files, gives an AI agent everything it needs to build the system correctly on the first pass.

### Coming when needed

Empty directories that will hold standards as I write them:

- **`deployment/`** — production secret prefix assertions, rotation playbook, environment promotion (test → live), startup health gates
- **`frontend/`** — Svelte 5 runes patterns, hooks.server.ts contract, CSP construction, auth store + API proxy patterns

## Project recipe

Standard order to apply these on a new SaaS project:

1. **`observability/`** first — but only the bare minimum: install the tracing subscriber with the redaction filter, expose `/health/live` and `/health/ready`, set up the four golden signals. Skipping this until later means the next 100 hours of work are debugging blind. The full standard is read in parallel with the systems below.
2. **`auth/`** next. Without auth there is no user, and most other systems take a `User`.
3. **`payments/`** before `checkout/`. The Stripe primitives (products, prices, customers, webhook handler skeleton, idempotency table) come before the cart layer that uses them.
4. **`checkout/`** last. It builds on the auth `User` extractor and the Payments webhook contract.

If a project doesn't sell anything, you only need `observability/` and `auth/`.

## Why these four first

These are the systems I have rebuilt — and watched go wrong — on enough projects that I am tired of re-deriving them. Each one has a non-obvious failure mode that I have personally seen ship to production:

- **Auth** has 14+ ways to be subtly broken (RTP audit `AUTH_AUDIT.md`, 2026-04-27, found 14 of them in 1 hour). The standard prescribes the exact pattern that closes each.
- **Payments** drifts when prices are duplicated between Stripe and the app DB. The standard makes Stripe the single source.
- **Checkout** breaks when there are two endpoints, when coupon counters increment in two places, when the success-redirect grants access instead of the webhook. The standard collapses each of those.
- **Observability** is what tells you the other three are working. Without it you debug blind, log PII into vendor backends, get paged at 3am for non-issues, and pay $2,000/mo for time series with `user_id` as a label. The standard prescribes structured logging, cardinality budgets, alert hygiene, and a PII redaction pipeline.

## Provenance

Most rules in these standards trace back to a specific production codebase: Revolution Trading Pros (private). Specifically:

- `AUTH_AND_SESSION_STANDARD.md` — derived from RTP's auth implementation **after** PR #570 (security hardening pass that closed 13 of 14 audit gaps from `AUTH_AUDIT.md`).
- `PAYMENTS_ARCHITECTURE_STANDARD.md` — extracted from RTP's Stripe integration after Batches 3.5, 4, 5a, 5b, 5c, 6, 7 (the post-payments-fix-2026-04 state).
- `CHECKOUT_AND_CART_STANDARD.md` — extracted from RTP's `routes/checkout.rs` and `routes/payments.rs::handle_checkout_completed` after Batch 5a (endpoint consolidation) and PR #570 H-4 (coupon double-increment fix).
- `OBSERVABILITY_STANDARD.md` — derived from RTP's `tracing!` patterns after PR #570 L-1 (28 PII leaks via `email = %user.email` in security_audit logs) plus general industry pricing-vs-cardinality lessons that apply to every project.

Every rule cites the failure mode that justifies it. If a rule looks unnecessary, the failure mode is the answer.

## Versioning

| System | Long form | Prompt-grade | Last updated |
|---|---|---|---|
| Auth & Session | v1.1 | v1.0 | 2026-04-29 |
| Payments | v1.0 | v1.0 | 2026-04-29 |
| Checkout & Cart | v1.0 | v1.0 | 2026-04-29 |
| Observability | v1.0 | v1.0 | 2026-04-29 |

When a long-form doc updates, the prompt version updates too. Old projects that copied an earlier version are not retroactively held to the new one — they were correct as of the version they applied.

## License

Personal use. Not published. Not for redistribution.
