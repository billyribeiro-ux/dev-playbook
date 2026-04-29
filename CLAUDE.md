# CLAUDE.md template — fill in for each new project

> **This is a TEMPLATE.** Copy this file to a new project's repo root, fill in every `<FILL: ...>` placeholder, delete the instructional comments. The result is the project's contract for Claude Code (or any AI agent) to build against.
>
> **How it composes:** This file pins what makes THIS project specific (stack, products, plan tiers, currencies, defaults). The four playbook standards in `dev-playbook/prompts/` pin everything universal (auth patterns, payment patterns, etc.). Together they're enough for an agent to build the system one-shot-correct ~95% of the time.
>
> **Length target:** ~150 lines after filling in. If yours is much longer, the agent will lose context mid-build. If much shorter, the agent will need to ask clarifying questions.

---

# <FILL: Project Name>

<FILL: One-sentence description of what this product is and who it's for.>

**Domain:** <FILL: example.com> (production), <FILL: localhost:5173> (dev)

**Status:** <FILL: dev | staging | live>

---

## Standards (authoritative)

These are the canonical references. When in doubt, follow them. Do not invent new patterns; do not deviate without explicit approval.

- Auth: `@dev-playbook/prompts/auth.md`
- Payments: `@dev-playbook/prompts/payments.md`
- Checkout: `@dev-playbook/prompts/checkout.md`
- Observability: `@dev-playbook/prompts/observability.md`

> Replace `@dev-playbook/...` with the actual path / URL where the playbook lives in this project's context. Options:
> - Submodule: `git submodule add https://github.com/billyribeiro-ux/dev-playbook docs/dev-playbook`
> - Symlink: `ln -s ~/Desktop/dev-playbook docs/dev-playbook`
> - Direct paste: copy the four prompt files into `docs/standards/` in this repo

---

## Stack (pinned)

| Layer | Choice | Version | Why |
|---|---|---|---|
| Backend language | <FILL: Rust> | <FILL: 1.84> | <FILL: e.g. compile-time safety, sqlx> |
| Backend framework | <FILL: axum> | <FILL: 0.7> | <FILL> |
| Database | <FILL: Postgres> | <FILL: 16> | <FILL> |
| DB driver | <FILL: sqlx> | <FILL: 0.8> | <FILL> |
| Cache / sessions | <FILL: Redis> | <FILL: 7> | <FILL> |
| Frontend framework | <FILL: SvelteKit> | <FILL: 2.x> | <FILL> |
| Frontend language | <FILL: TypeScript> | <FILL: 5.x> | <FILL> |
| Payment provider | Stripe | <FILL: API version 2024-04-10> | (mandated by playbook) |
| Email provider | <FILL: Postmark> | — | <FILL> |
| File storage | <FILL: Cloudflare R2> | — | <FILL> |
| Hosting (production) | <FILL: TBD / Fly.io / Cloudflare> | — | <FILL> |
| Hosting (frontend) | <FILL: Cloudflare Pages> | — | <FILL> |

**Dependency policy:** pin major + minor in `Cargo.toml` / `package.json`. Bump only with intent.

---

## Product brief

**What we sell:**

| Type | Examples | Pricing model |
|---|---|---|
| <FILL: Course> | <FILL: "Options 101", "Algo Trading"> | <FILL: one-time, lifetime access> |
| <FILL: Subscription> | <FILL: "Futures Room", "Options Alerts"> | <FILL: monthly / quarterly / yearly> |
| <FILL: Indicator> | <FILL: "Volume Profile Pro"> | <FILL: one-time> |

**Plan tiers (subscriptions):**

| Plan | Monthly | Quarterly | Yearly | Trial | Grants access to |
|---|---|---|---|---|---|
| <FILL: Starter> | <FILL: $49> | <FILL: $135> | <FILL: $490> | <FILL: 14 days, payment method required> | <FILL: room slugs / indicators> |
| <FILL: Pro> | <FILL: $97> | <FILL: $260> | <FILL: $970> | <FILL: 14 days> | <FILL> |

**Currencies:** <FILL: USD only>. (If multi-currency: list which, and how Stripe Price IDs map to each.)

**Trial policy:** <FILL: 14-day trial, requires payment method on file at trial start, charges automatically when trial ends, user can cancel during trial without being charged.>

**Refund policy (per product type):**

| Product type | Refund? | What happens to access |
|---|---|---|
| Course (one-time) | <FILL: No, except at admin discretion> | <FILL: revoked on refund> |
| Indicator (one-time) | <FILL: No> | <FILL> |
| Subscription | <FILL: No refund — cancel = `cancel_at_period_end`, access continues to period end> | <FILL: access continues to current_period_end> |

---

## Project-specific decisions

### Roles

| Role | Granted by | Permissions |
|---|---|---|
| `user` | self-register | basic |
| `admin` | <FILL: super_admin only via /admin/users/:id> | <FILL: all admin endpoints, no role grants> |
| `super_admin` | <FILL: existing super_admin only, audited> | <FILL: everything> |
| `developer` | <FILL: env var `DEVELOPER_EMAILS` at boot> | <FILL: bypasses email verification> |

### Email verification

- Required before login? <FILL: yes>
- Bypass for: <FILL: roles `developer` and `super_admin`>
- Template: <FILL: stored as Postmark template alias `email-verification`>
- Token TTL: 24h (per playbook).

### MFA

- Enabled? <FILL: scaffolded, NOT enforced>. Login does not check `mfa_enabled` yet.
- If/when enabled: <FILL: TOTP only, RFC 6238, 30s period>.

### OAuth providers

- Google: <FILL: enabled / disabled>. If enabled: requires PKCE, ID-token JWKS verification.
- Apple: <FILL: enabled / disabled>. If enabled: requires nonce + ID-token JWKS verification.
- Tokens delivered via `httpOnly` cookies on redirect, NOT URL query string (per playbook).

### Tracing log destination

<FILL: e.g. stdout in dev; Cloudflare Logpush → Datadog in production>

### Metrics destination

<FILL: e.g. Prometheus scrape endpoint at /metrics; Grafana Cloud free tier>

### Alert destinations

| Tier | Destination |
|---|---|
| PAGE | <FILL: PagerDuty service `<name>`> |
| SLACK | <FILL: #alerts-prod> |
| EMAIL | <FILL: alerts@example.com daily digest> |

### Cost ceiling (observability)

| Service | Budget |
|---|---|
| Logs | <FILL: $50/mo, ~50GB at Grafana Cloud free + overage> |
| Metrics | <FILL: $0/mo, 10K series free tier> |
| Traces | <FILL: $0/mo, 50GB free tier> |

If we exceed: reduce volume (sampling, level changes), don't upgrade the plan.

---

## Defaults (when in doubt, do these)

- **Style:** match existing house style. Don't introduce new patterns when one exists.
- **Tests:** every new auth or payments code path needs at least one happy-path test + one failure-path test.
- **Migrations:** numbered sequentially; never reorder; never edit a migration after it's been applied to any DB.
- **Money:** integer cents at every code boundary. `(price * 100)::BIGINT AS price_cents` at SQL boundary.
- **Errors:** propagate via `?` / `Result<T, E>`. Never `.unwrap_or_default()` on security-critical operations.
- **Logging:** `tracing::info!` with `target=` and `event=` (snake_case). No PII. See `prompts/observability.md`.
- **Secrets:** read from env. `validate_production_secrets()` panics on placeholders / wrong prefixes.
- **DB writes:** explicit column lists; never `SELECT *`.
- **Auth:** extractor-based (`User`, `AdminUser`, `SuperAdminUser`). No inline role checks.

---

## Project-specific event names (extends `prompts/observability.md` catalog)

> Add canonical event names invented for this project. Update before a new event is logged in code.

| target | event | When |
|---|---|---|
| <FILL: e.g. `trading_room`> | <FILL: `room_join`> | <FILL: user enters a live trading room session> |
| <FILL> | <FILL> | <FILL> |

---

## Project-specific metrics (extends `prompts/observability.md` catalog)

> Add metrics specific to this project. Cardinality must remain bounded.

| Metric | Type | Labels | Purpose |
|---|---|---|---|
| <FILL: e.g. `trading_room_active_viewers_gauge`> | Gauge | `room_slug` | <FILL: count of currently-watching users per room> |

---

## Build / test / run

```bash
# Backend
<FILL: cargo run>
<FILL: cargo test --test utils_test --test stripe_test --lib config>

# Frontend
<FILL: pnpm dev>
<FILL: pnpm check>
<FILL: pnpm test:unit>

# Full quality gates (all must pass before commit)
<FILL: pnpm check                # frontend typecheck>
<FILL: pnpm test:unit            # vitest>
<FILL: cd frontend && pnpm exec playwright test tests/e2e --project=chromium>
<FILL: cd ../api && cargo check>
<FILL: cd api && cargo test --test utils_test --test stripe_test>
```

---

## Forbidden in this project

> Project-specific additions to the playbook's "Forbidden" sections. The playbook rules also apply.

- <FILL: e.g. Don't introduce a new auth provider without writing the migration plan first.>
- <FILL: e.g. Don't add a new admin endpoint without an `AdminUser` extractor.>
- <FILL>

---

## Open questions / known gaps

> Things that aren't decided yet. The agent should ASK before making a decision here.

- <FILL: e.g. Final hosting platform — Fly.io vs Cloudflare Workers vs Render>
- <FILL: e.g. Sales tax handling: Stripe Tax vs manual calc>
- <FILL>

---

## Provenance

- Standards reference: `dev-playbook/prompts/{auth, payments, checkout, observability}.md` at version <FILL: e.g. v1.0 / pinned commit SHA>.
- This file is canonical for THIS project; any AI agent or human contributor should treat it as authoritative.
- Updated: <FILL: YYYY-MM-DD>.
