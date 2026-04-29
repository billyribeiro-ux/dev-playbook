# Observability Standard

**Version:** 1.0
**Status:** Canonical — applies to all current and future projects
**Owner:** Billy Ribeiro
**Last updated:** 2026-04-29

This document defines how a project knows whether it is healthy, what it is doing, and — when something breaks — what broke and why. Every rule below was either proven correct in production-grade code (Revolution Trading Pros) or derived from a specific failure mode I have personally seen.

If a project deviates from this standard, the deviation must be justified in writing in the project's `CLAUDE.md` and approved before code is written.

Examples use Rust (`tracing` crate + `metrics` crate), Postgres, Redis, and a generic OpenTelemetry-compatible backend. Principles transfer to any stack — the rules are stack-portable, only the syntax changes.

Pair with: [`auth/AUTH_AND_SESSION_STANDARD.md`](../auth/AUTH_AND_SESSION_STANDARD.md), [`payments/PAYMENTS_ARCHITECTURE_STANDARD.md`](../payments/PAYMENTS_ARCHITECTURE_STANDARD.md), [`checkout/CHECKOUT_AND_CART_STANDARD.md`](../checkout/CHECKOUT_AND_CART_STANDARD.md). Observability cuts across every other system; you cannot debug auth or payments without it.

---

## Provenance

This standard was hardened against real failure modes:

- **AUTH_AUDIT.md L-1 (RTP, 2026-04-27):** 28 `tracing!` call sites included `email = %user.email`, leaking PII into the log aggregator. Fixed in PR #570; the rule "log `user_id`, never email" is now non-negotiable.
- **AUTH_AUDIT.md M-1 (RTP, 2026-04-27):** `frontend/src/hooks.server.ts` ran `console.log('[Auth Hook] Session preserved from token payload:', event.locals.user.email)` during transient API failures, putting full user emails into stdout in addition to the trust-without-verify bug. Removed in PR #570.
- **General industry:** I have seen logs with full JWTs, Stripe webhook payloads (containing `payment_intent` IDs that map to PII), and AWS access keys. Every one of those was a "we'll clean it up later" decision that never got cleaned up. The rule "redact at write time, not at read time" exists because read-time redaction never happens.

If you read a rule below and think "do we really need this?" — the answer is yes. Each one has a corresponding bug or breach it was designed to prevent.

---

## 1. First Principles (Non-Negotiable)

Every design decision below derives from these. Violating any is a bug.

1. **Structured logs, never free-text.** Every `tracing!` call has a `target`, an `event = "snake_case_name"`, and field=value pairs. No `format!()` strings interpolating user data into the message. The log aggregator must be able to filter by exact field, not regex over messages.

2. **PII is forbidden in logs.** Email addresses, full names, IP addresses (without explicit need), card numbers, JWTs, OAuth tokens, MFA secrets, password hashes, R2/S3 keys — none of these go to any log sink at any level. Use `user_id` for correlation; PII lives in DB rows under access-controlled queries (`security_events`, `oauth_audit_log`).

3. **Alert on symptoms, not causes.** "API error rate > 5%" is a user-visible symptom. "DB CPU at 90%" is a cause that may or may not affect users. Page humans only when users are or are about to be affected.

4. **Every alert must be actionable.** If the on-call's only response is "yeah, that always happens" — it is noise. Delete it or fix the underlying cause. An alert that fires without leading to action makes every other alert less trusted.

5. **Three pillars: logs, metrics, traces.** Use logs for narrative ("what happened to this specific request"), metrics for trends ("how many requests per second, with what error rate"), traces for dependency timing ("where in this multi-step request did the time go"). Don't try to substitute one for another.

6. **Health endpoints are split: `/health/live` vs `/health/ready`.** Liveness checks "is the process alive" (fast, no dependencies). Readiness checks "can I serve traffic" (DB + Redis up). Hosting platforms use these differently — conflating them causes failed deploys or zombie services.

7. **Sampling is mandatory at scale.** Every per-request log at `info` level needs a sampling strategy by the time you hit ~10 req/s. Either sample at the source (`if rand() < 0.01`) or rely on backend sampling (Honeycomb / Tempo with head-based sampling). 100% logging at high traffic is how a $50/mo bill becomes $5,000/mo.

8. **Errors and warnings are not commentary.** `tracing::error!` means "a human should know about this." `tracing::warn!` means "this is unusual but recoverable, and a metric will track its frequency." Don't use `error!` for things you expect to happen during normal operation (e.g. "user submitted invalid password" — that's `info` or `warn` at most).

9. **Cost is a constraint, not an afterthought.** Log volume costs money (Datadog, Loki, Cloudflare Logpush all charge per GB). Metric cardinality costs money (any Prometheus-compatible backend bills per active series). The standard imposes hard limits on labels and sampling so cost is bounded by design.

10. **Observability is a feature, not infrastructure.** It ships with the code that needs it, not as a later add-on. A new endpoint without metrics or structured logs is incomplete; a deploy that "we'll instrument later" never gets instrumented.

---

## 2. Architecture Overview

### The three pillars

```
                ┌─────────────────────────────────────────────┐
                │                                             │
                │              Your application               │
                │                                             │
                └────────┬───────────┬──────────┬────────────┘
                         │           │          │
              tracing!(…)│ metrics::│ traces   │ events
                         │ counter!│ /spans   │ (start/end of
                         │         │          │  multi-step ops)
                         ▼         ▼          ▼
                  ┌──────────┐ ┌────────┐ ┌────────┐
                  │   LOGS   │ │METRICS │ │ TRACES │
                  └─────┬────┘ └───┬────┘ └────┬───┘
                        │          │           │
          ┌─────────────┴──────────┴───────────┴──────────────┐
          │                                                   │
          │    OpenTelemetry Collector (or vendor SDK)        │
          │    - PII redaction filter                         │
          │    - sampling                                     │
          │    - batching                                     │
          │                                                   │
          └─────────────────────┬─────────────────────────────┘
                                │
                                ▼
                  ┌─────────────────────────────────┐
                  │    Backend (one of):            │
                  │      - Datadog                  │
                  │      - Honeycomb                │
                  │      - Grafana Cloud            │
                  │      - self-hosted Loki+Tempo   │
                  └─────────┬───────────────────────┘
                            │
                            ▼
                  ┌─────────────────────────────────┐
                  │   Alerts -> PagerDuty / Slack   │
                  └─────────────────────────────────┘
```

### What each pillar answers

| Question | Pillar |
|---|---|
| "What was happening at 3:47am when this customer's checkout failed?" | Logs |
| "Why is this one specific request slow?" | Traces |
| "Are we serving more or fewer requests today than last week?" | Metrics |
| "What's the 99th-percentile latency of `POST /api/checkout`?" | Metrics |
| "Did the email service successfully send the welcome email for user 42?" | Logs |
| "Which DB query is slowest in the checkout flow?" | Traces |
| "What is our error rate right now? Did it just spike?" | Metrics |
| "Show me every privileged action user 42 performed in the last 24 hours." | DB (security_events), not logs |

### Sources of truth, by data type

| Data | Source | Retention |
|---|---|---|
| Privileged action audit | `security_events` table (Postgres) | Forever (append-only) |
| OAuth login / link audit | `oauth_audit_log` table (Postgres) | Forever (append-only) |
| Webhook idempotency record | `webhook_events` table (Postgres) | Forever (history) |
| Application logs (info / warn / error) | Log aggregator | 30 days hot, 90 days cold |
| Metrics | Time-series DB | 13 months (rolled up after 30 days) |
| Traces | Trace backend | 7 days hot (sampled) |
| Reconciliation drift events | `reconciliation_log` table (Postgres) | Forever |

**The rule:** anything legally significant or audit-relevant lives in Postgres tables under access-controlled queries. Logs are operational; the database is the record.

---

## 3. Logging Standard

### Required structure

Every `tracing!` call has these fields, in this order:

```rust
tracing::info!(
    target: "<category>",                   // e.g. "security_audit", "payments", "auth", "http"
    event = "<snake_case_event_name>",      // canonical name from the catalog below
    user_id = <id>,                         // if authenticated; never email
    <other_id_fields>,                      // order_id, session_id, request_id, etc.
    <metric_fields>,                        // duration_ms, status_code, retries
    "<short human-readable message>"        // for log readers; never contains PII
);
```

**Bad:**
```rust
tracing::info!("User {} from {} successfully logged in", user.email, ip);
```

**Good:**
```rust
tracing::info!(
    target: "security_audit",
    event = "login_success",
    user_id = %user.id,
    "User logged in"
);
```

### Log levels — when to use which

| Level | Definition | Examples | Volume budget |
|---|---|---|---|
| `trace` | Per-line debug. Off in prod. | DB query parameters, intermediate values | unlimited (off) |
| `debug` | Development detail. Off in prod by default. | "cache hit for user 42", "auth header parsed" | unlimited (off) |
| `info` | Normal lifecycle event. | login_success, order_completed, webhook_received, http_request_completed | sampled to ≤ 10/sec |
| `warn` | Unusual but recoverable. | rate_limit_exceeded, redis_cache_miss, retry_attempted | unsampled but rare |
| `error` | A human should know. | db_connection_lost, webhook_signature_invalid, panic_caught | unsampled |

**Discipline rule:** `error!` exists to wake people up. If a condition occurs in normal operation, it is `info` or `warn`, never `error`.

### Targets (categories)

Use a small, fixed set. The standard set:

| Target | Used for |
|---|---|
| `security_audit` | Successful and failed authentication, role changes, bans, password resets, MFA events. Mirrors the `security_events` table. |
| `security` | Active attacks: rate limit breaches, brute force, refresh token reuse detection. |
| `auth` | Auth-related operational events that aren't audit-grade: cache hits, refresh rotations, session creations. |
| `http` | Per-request HTTP-layer events: request start/end, status code, duration. Heavily sampled in prod. |
| `payments` | Stripe interactions: webhook received, signature verified, session created, refund processed. |
| `checkout` | Cart and order lifecycle: order created, eligibility check failed, coupon applied. |
| `db` | Database events worth logging: slow query, connection pool exhausted, migration applied. |
| `external` | Third-party API calls: Postmark email send, Bunny upload, Cloudflare R2 put. |
| `startup` | Boot-time events: config loaded, secrets validated, server listening. |
| `worker` | Background jobs: reconciliation run, email queue processed, cleanup tick. |
| `performance` | Cache events, optimization-related signals. Often `debug` level. |

Anything else uses the module path as a fallback. **Don't invent new targets ad-hoc** — the alert config keys off these names and a typo means alerts silently miss events.

### Canonical event-name catalog

The fixed list of `event = "..."` names. Adding a new one to a project means updating this list in the project's `CLAUDE.md`.

**Authentication (target=`security_audit`):**
- `login_success`
- `login_failed` (always include `reason`: `user_not_found` | `invalid_password` | `banned` | `unverified`)
- `logout`
- `logout_all` (with `sessions_invalidated` count)
- `register_success` (with `requires_verification: true`)
- `email_verified`
- `password_reset_requested`
- `password_reset_completed`
- `mfa_enabled`
- `mfa_disabled`
- `mfa_verification_success`
- `mfa_verification_failed`
- `bcrypt_rehashed_to_argon2id`
- `oauth_link` (with `provider`)
- `oauth_login` (with `provider`)
- `role_change` (with `old_role`, `new_role`, `actor_id`)
- `ban`
- `unban`
- `account_deletion`

**Active attacks (target=`security`):**
- `rate_limit_exceeded` (with `bucket`, `ip` if needed)
- `refresh_token_reuse_detected`
- `blacklisted_token_rejected`
- `unauthorized_admin_access`
- `unauthorized_superadmin_access`
- `oauth_state_invalid`
- `webhook_signature_invalid`
- `csrf_token_invalid`

**Payments (target=`payments`):**
- `webhook_received` (with `event_type`, `event_id`)
- `webhook_processed`
- `webhook_duplicate_skipped`
- `checkout_session_created`
- `checkout_completed_reconciled`
- `subscription_created`
- `subscription_updated` (with `status`)
- `subscription_deleted`
- `invoice_paid`
- `payment_failed`
- `refund_processed`
- `dispute_created`

**Checkout (target=`checkout`):**
- `order_created`
- `order_completed`
- `eligibility_check_failed` (with `reason`: `already_owned` | `subscription_active`)
- `coupon_applied`
- `coupon_rejected` (with `reason`)
- `access_grant_created` (course/indicator/product)

**HTTP (target=`http`, sampled):**
- `request_started`
- `request_completed` (with `status`, `duration_ms`, `path_template`)

**External (target=`external`):**
- `email_sent` (with `template`, never `to_email`)
- `email_send_failed`
- `stripe_api_call` (with `endpoint`, `duration_ms`, `status`)
- `r2_upload`
- `r2_upload_failed`

### PII redaction — the absolute list

These never appear in logs at any level, anywhere:

| Forbidden in logs | Why | Where it lives instead |
|---|---|---|
| Raw passwords | Obvious | Never stored; verified against hash |
| Password hashes | Cracking offline if dump leaks | `users.password_hash` (DB) |
| Raw JWTs (any portion) | Replay attacks | Never logged; hash for blacklist key |
| OAuth provider access/refresh tokens | Account takeover | Encrypted DB column (if persisted) |
| MFA secrets | Bypass MFA forever | `user_mfa_secrets.secret_encrypted` |
| MFA backup codes | Same | Argon2-hashed in DB |
| Stripe API secret keys | Full account takeover | Env var, redacted in `Debug` impl |
| Stripe webhook secret | Webhook spoofing | Env var, redacted |
| R2/S3 access keys | Storage takeover | Env var, redacted |
| Email addresses | PII; correlation across breaches | `users.email` (DB), `security_events.details` |
| Full names | PII | `users.name` (DB) |
| Card numbers (full or partial) | PCI scope | Never see them; Stripe handles |
| Postal addresses | PII | `orders.billing_address` (DB) |
| Phone numbers | PII | DB |
| Birth dates | PII | DB |
| IP addresses | PII (GDPR), useful only briefly | `security_events.ip_address`, redacted in tracing |
| Request bodies on `/auth/*` and `/api/checkout` | Includes passwords, card metadata | Don't log bodies |

**Backstop:** the tracing subscriber installs a redaction filter that strips known patterns (`sk_live_*`, `pk_live_*`, `whsec_*`, `eyJ*` JWT prefix, `co_*` coupon IDs that are sensitive in some contexts). The filter is defense-in-depth; the primary control is "don't log it in the first place."

### Forbidden patterns

- ❌ `tracing::info!("user logged in: {}", email)` — free-text + PII
- ❌ `println!`, `eprintln!`, `dbg!` in committed code
- ❌ `console.log` in production frontend (use `console.debug` and a build-time stripper)
- ❌ Logging request bodies on auth endpoints
- ❌ Logging the `Authorization` header value
- ❌ Logging `Stripe-Signature` header (it's not a secret, but it identifies a webhook delivery — useful as a metric label, never as a log field)
- ❌ `tracing::error!` for expected user errors (invalid input, wrong password)
- ❌ Inventing new target names ad-hoc — extend the catalog in CLAUDE.md first

---

## 4. Metrics Standard

### The four golden signals

Every service publishes these, full stop:

| Signal | Metric name | Type | Labels |
|---|---|---|---|
| **Latency** | `http_request_duration_seconds` | Histogram | `method`, `path_template`, `status_class` |
| **Traffic** | `http_requests_total` | Counter | `method`, `path_template`, `status_class` |
| **Errors** | `http_requests_total{status_class="5xx"}` | (derived from above) | — |
| **Saturation** | `process_resident_memory_bytes` + `process_cpu_seconds_total` | Gauge / Counter | — |
| **Saturation (DB)** | `db_connections_pool_in_use`, `db_connections_pool_idle` | Gauge | — |
| **Saturation (Redis)** | `redis_connections_in_use` | Gauge | — |

**Why histograms for latency:** averages lie. p95 and p99 tell you what the slowest 5% / 1% of users experience. A service with average 100ms latency can have p99 of 30 seconds — and those 1% of users are leaving.

### Business metrics (the small set every project needs)

| Metric | Type | Labels | Purpose |
|---|---|---|---|
| `auth_logins_total` | Counter | `result` (success/failed), `reason` (failed only) | Detect brute force, watch failure rate |
| `auth_active_sessions_gauge` | Gauge | — | Sanity check; spikes/dips signal incidents |
| `webhook_processing_total` | Counter | `event_type`, `result` (processed/duplicate/failed) | Payments health |
| `webhook_processing_duration_seconds` | Histogram | `event_type` | Detect slow webhook handlers (Stripe retries after 8s) |
| `orders_completed_total` | Counter | `currency`, `payment_provider` | Revenue-adjacent signal |
| `orders_pending_gauge` | Gauge | — | Count of `status='pending'` orders; should stay near 0 |
| `subscriptions_active_gauge` | Gauge | — | Periodic sample; sanity check |
| `coupon_redemptions_total` | Counter | `coupon_code` (CAREFUL — see cardinality limits) | Marketing health |
| `email_sent_total` | Counter | `template`, `result` | External dependency health |
| `db_query_duration_seconds` | Histogram | `query_kind` (e.g. `select_user`, `insert_order`) | Performance regression detection |
| `redis_cache_total` | Counter | `cache_name`, `result` (hit/miss) | Cache effectiveness |

### Cardinality limits

**This is where most metric stacks blow up financially.** Every unique combination of label values creates a separate time series. Time-series backends bill per active series.

**Rule:** label cardinality must be bounded by a small number known at compile time.

| Label | Allowed? | Why |
|---|---|---|
| `method` (GET/POST/PUT/DELETE/PATCH) | Yes | 5 values |
| `path_template` (`/api/checkout`, NOT `/api/checkout/orders/ORD-20260429-A1B2C3D4`) | Yes | bounded by routes table |
| `status_class` (`2xx`, `4xx`, `5xx`) | Yes | 5 values |
| `result` (`success`, `failed`, `duplicate`) | Yes | bounded enum |
| `event_type` (Stripe webhook event names) | Yes | bounded by Stripe spec |
| `currency` | Yes | typically 1-3 values |
| `template` (email template names) | Yes | bounded by app catalog |
| `cache_name` | Yes | bounded |
| `user_id` | **No** | unbounded, will bankrupt you |
| `email` | **No** | unbounded + PII |
| `order_id` | **No** | unbounded |
| `path` (raw path with IDs) | **No** | unbounded |
| `coupon_code` | **Conditional** | OK if limit ≤ ~100; otherwise aggregate |
| `country` | Yes if ≤ 50; otherwise bucket | bounded geographically |

**The fix when you need per-user data:** that's a query for the database (`SELECT … FROM security_events WHERE user_id = …`), not a metric. Metrics are for trends across populations; databases are for individual records.

### Naming convention

```
<namespace>_<noun>_<unit>_<type-suffix>

namespace : single word, the system area: auth, http, db, payments, checkout, redis
noun      : what is being measured: requests, sessions, queries, webhooks
unit      : the unit of measurement: seconds, bytes, total (for counts)
type-suffix : implicit by metric type, but conventional:
              counters end in _total
              durations end in _seconds (NEVER _ms)
              gauges have no special suffix
              histograms end in _seconds (the bucket boundaries imply units)
```

**Examples:**
- ✅ `http_requests_total`
- ✅ `db_query_duration_seconds`
- ✅ `redis_connections_idle` (gauge, no suffix)
- ❌ `request_count` (no namespace, no _total)
- ❌ `query_time_ms` (use seconds, not ms)
- ❌ `numActiveUsers` (camelCase, no namespace)

### Forbidden metric patterns

- ❌ Labels with unbounded cardinality (user_id, email, order_id, path-with-IDs)
- ❌ Recording the same data point as both a counter and a gauge (pick one)
- ❌ Counters that can decrement (use a gauge)
- ❌ Gauges for things that only ever go up (use a counter)
- ❌ Recording metrics inside a hot inner loop without batching
- ❌ Ad-hoc metric names that don't match the namespace_noun_unit pattern

---

## 5. Tracing Standard

### When to add a span

| Code location | Add a span? |
|---|---|
| HTTP handler entry/exit | Yes (auto-instrumented in axum via tower-http) |
| External API call (Stripe, Postmark, R2, Bunny) | Yes |
| Database transaction (BEGIN…COMMIT block) | Yes |
| Background job tick | Yes |
| Webhook handler entry/exit | Yes |
| Inner loop iteration | No |
| Pure-CPU computation (hashing, parsing) | No |
| `if` branches, simple data transforms | No |

**Rule of thumb:** if the operation crosses a network boundary OR wraps multiple DB queries, it gets a span. Otherwise no.

### Span attributes (standard set)

Every span carries:
- `service.name` — set globally at startup
- `service.version` — git SHA, set at build time
- `deployment.environment` — `production` / `staging` / `development`
- `http.method`, `http.route`, `http.status_code` (for HTTP spans)
- `db.system` (`postgresql`), `db.statement_kind` (`SELECT`/`INSERT`/`UPDATE`/`DELETE`) — never the full SQL, never the parameter values
- `external.service` (`stripe`/`postmark`/`r2`), `external.endpoint`, `external.duration_ms`
- `user.id` (if authenticated and the span is correlated to a request)

**Never** put PII (email, name, raw tokens) in span attributes. Same rule as logs.

### Sampling

- **Errors: 100%.** Every span tied to a request that returned 5xx is sampled, always.
- **Slow requests: 100%.** Every span on a request slower than p95 of its endpoint is sampled.
- **Normal traffic: 10%** in production, 100% in staging/dev.

The OpenTelemetry Collector or vendor SDK does the sampling; the application emits everything and the collector drops what's not needed.

### Forbidden trace patterns

- ❌ Spans containing PII attributes
- ❌ Spans with the full SQL query as an attribute
- ❌ Hard-coded sampling decisions in application code (`if random() > 0.1 { skip_span() }`) — let the collector decide
- ❌ Spans on tight inner loops (one span per request, not one span per iteration)

---

## 6. Alerting Standard

### Alert tiers

| Tier | Where it goes | Response time | Examples |
|---|---|---|---|
| **PAGE** | PagerDuty / phone | < 15 min | Site down; payments broken; security breach in progress |
| **SLACK** | Team Slack channel | < 4 hours (business) | Elevated errors; slow endpoints; webhook backlog |
| **EMAIL** | Daily digest | next-day | Cost anomaly; weekly trend report; reconciliation drift |

**Default for new alerts:** Slack. Promote to Page only when you have proven the alert is actionable AND the consequence of ignoring it for 4 hours is unacceptable.

### Starter alert catalog

The minimum every production project must have:

**PAGE tier:**
1. **API down:** `up{job="api"} == 0` for 2 minutes.
2. **High error rate:** `sum(rate(http_requests_total{status_class="5xx"}[5m])) / sum(rate(http_requests_total[5m])) > 0.01` for 5 minutes.
3. **Auth completely broken:** `sum(rate(auth_logins_total{result="success"}[10m])) == 0` for 10 minutes during business hours.
4. **Webhook signature failures:** `rate(webhook_processing_total{result="signature_invalid"}[5m]) > 0` (any). Either Stripe is sending us garbage — unlikely — or someone is forging.
5. **Webhook backlog:** `webhook_events_unprocessed_count > 100` for 10 minutes.
6. **DB unavailable:** `pg_up == 0` for 1 minute.

**SLACK tier:**
7. **Elevated 4xx:** error rate > 5% for 15 minutes (could indicate a client-side bug we caused).
8. **Slow checkout:** p95 of `http_request_duration_seconds{path_template="/api/checkout"}` > 3s for 10 min.
9. **Slow auth:** p95 of `/api/auth/login` > 1s for 10 min.
10. **DB query slow:** p99 of `db_query_duration_seconds` > 5s for 5 min.
11. **Cache miss spike:** `redis_cache_total{result="miss"}` rate > 2x baseline for 10 min.
12. **Email send failures:** `rate(email_sent_total{result="failed"}[10m]) > 0.05`.

**EMAIL / DIGEST tier:**
13. **Reconciliation drift:** any `reconciliation_log` row in the last 24h.
14. **Cost anomaly:** log volume or metric series count > 2x prior day.
15. **Subscription churn:** `subscriptions_active_gauge` decreased by > 5% week-over-week.

### Alert hygiene rules

1. **Every alert has a runbook link.** "Page fired: API down" goes to a Confluence/Notion page that says "first, check `/health/ready`, then check the deployment dashboard, then …". An alert without a runbook is a 3am puzzle, not a tool.
2. **Every alert has a dashboard link.** When the alert fires, you should be able to click straight to the relevant dashboard (errors, traffic, latency, saturation).
3. **Every alert has been tested.** Synthetic test that fires the condition and confirms the alert lands. Run it before launch and quarterly thereafter.
4. **Alerts are tuned, not silenced.** If an alert is too noisy, fix the threshold or the underlying issue. Don't add it to a mute list and forget.
5. **Alert ownership is named.** Each alert is owned by a person or a team; ownership is in the alert metadata.

---

## 7. Health Checks Standard

### Two endpoints, exactly

```rust
// GET /health/live
// Returns 200 always (unless the process is hung).
// No dependencies checked. Used by hosting platforms to detect a crashed process.
async fn live() -> StatusCode { StatusCode::OK }

// GET /health/ready
// Returns 200 if the service can accept traffic.
// Checks DB connection + Redis connection (with a 1-second timeout each).
// Returns 503 if any dependency is down.
// Used by load balancers to route traffic away from a degraded instance.
async fn ready(State(state): State<AppState>) -> Result<StatusCode, StatusCode> {
    let db_ok = sqlx::query("SELECT 1").fetch_one(&state.db.pool)
        .timeout(Duration::from_secs(1)).await
        .map(|_| true).unwrap_or(false);
    let redis_ok = state.services.redis.as_ref()
        .map(|r| r.ping_with_timeout(Duration::from_secs(1)).await.is_ok())
        .unwrap_or(false);
    if db_ok && redis_ok { Ok(StatusCode::OK) }
    else { Err(StatusCode::SERVICE_UNAVAILABLE) }
}
```

**Why split:** during a Postgres failover, the process is alive but cannot serve traffic. With only one endpoint, the platform either (a) kills and restarts the process unnecessarily, or (b) sends traffic to a degraded instance. Splitting lets the platform do the right thing in each case.

**Both endpoints are unauthenticated.** Hosting platforms call these without credentials. The endpoints reveal nothing useful: just "alive" or "ready."

### Forbidden in health endpoints

- ❌ Authentication on `/health/*`
- ❌ Returning detailed dependency status in the body (`{"db": "down", "redis": "ok"}`) — leaks operational state to attackers
- ❌ Slow dependency checks without timeouts (a 30-second DB query in `/health/ready` blocks all health checks)
- ❌ Putting business logic in health endpoints

---

## 8. Cost Discipline

### Log volume budget

| Metric | Budget |
|---|---|
| Log volume per request (median) | < 1 KB |
| Log volume per request (p99) | < 10 KB |
| `info` events per second per instance | < 100 (sample if higher) |
| `error` events per day per instance | < 1000 (alert if higher; signals a real problem) |

When a project exceeds these, the response is to reduce volume (sampling, level changes, removing redundant fields), not to upgrade the plan.

### Metrics cardinality budget

| Metric | Active series budget |
|---|---|
| Per metric name | < 1000 series |
| Total per service | < 10,000 series |

If you exceed this you have a label that's not actually bounded. Find it, drop it.

### Trace sampling

- Production: 10% of normal traffic, 100% of errors, 100% of slow requests.
- Staging: 100%.
- Development: 100%.

### Backend choice (cost-aware)

Vendor pricing as of 2026-04 (sanity-check before committing):

| Backend | Logs | Metrics | Traces | Notes |
|---|---|---|---|---|
| Datadog | $0.10/GB ingested + $1.27/GB indexed | $0.05/100 series | $1.70/M spans | Most expensive, most polished |
| Honeycomb | $100/mo for 20M events | (events combine logs+traces) | (same) | Best for traces, weakest for traditional metrics |
| Grafana Cloud (free tier) | 50GB free | 10K series free | 50GB free | Best low-volume start |
| Self-hosted (Loki + Prometheus + Tempo) | infra cost | infra cost | infra cost | Cheapest at scale, ops overhead |

**For solo / small projects:** Grafana Cloud free tier covers most needs until you exceed ~100K req/day. Above that, evaluate.

---

## 9. PII Redaction Pipeline (defense-in-depth)

The primary control is "don't log it." But shit happens. The redaction pipeline is the safety net.

### Source: tracing subscriber filter

```rust
// At startup, install a redaction layer that scrubs known patterns from
// every emitted event before it reaches the exporter.
let redactor = RedactionLayer::new()
    .pattern(r"sk_live_[a-zA-Z0-9]+", "sk_live_REDACTED")
    .pattern(r"sk_test_[a-zA-Z0-9]+", "sk_test_REDACTED")
    .pattern(r"whsec_[a-zA-Z0-9]+", "whsec_REDACTED")
    .pattern(r"pk_live_[a-zA-Z0-9]+", "pk_live_REDACTED")
    .pattern(r"eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+", "JWT_REDACTED")
    .pattern(r"\b[\w.-]+@[\w.-]+\.\w+\b", "EMAIL_REDACTED")  // backstop only
    .pattern(r"\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b", "CARD_REDACTED");

tracing_subscriber::registry()
    .with(redactor)
    .with(tracing_subscriber::fmt::layer())
    .with(opentelemetry_exporter)
    .init();
```

### Source: structured Debug impls for sensitive types

Every type that holds a secret implements `Debug` to redact:

```rust
pub struct Config {
    pub jwt_secret: String,
    pub stripe_secret_key: String,
    // ...
}

impl std::fmt::Debug for Config {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("Config")
            .field("jwt_secret", &"[REDACTED]")
            .field("stripe_secret_key", &"[REDACTED]")
            // ...
            .finish()
    }
}
```

This is the rule that catches `tracing::error!("config error: {:?}", config)` — a common accidental leak.

### Sink: collector-side filter

The OpenTelemetry Collector runs the redactor again before forwarding. Two layers means a single missed pattern in one layer doesn't leak.

---

## 10. Frontend Observability

### Browser-side logging

- ❌ Never `console.log` user data in production. Build-time strip via Vite plugin (`vite-plugin-remove-console`).
- ✅ Real errors caught in error boundaries report to a JS error tracker (Sentry, Bugsnag, or vendor of choice).
- ✅ Error reports include `user_id` (from auth store), NOT email. Same rule as backend.
- ✅ Source maps uploaded to the error tracker, NOT served publicly. Use Sentry's CLI to upload, then deploy without `.map` files.

### Web vitals

Track and report:
- LCP (Largest Contentful Paint) — page load perceived speed
- FID (First Input Delay) — interactivity
- CLS (Cumulative Layout Shift) — visual stability
- TTFB (Time to First Byte) — server response time

Send to the same metrics backend as the API.

### CSP-violation reports

CSP `report-uri` directive points to an internal endpoint that logs violations. Real attackers trigger CSP violations; so do legitimate browser extensions. Log them, watch for patterns.

---

## 11. Forbidden Patterns

| Forbidden | Why |
|---|---|
| `println!`, `eprintln!`, `dbg!` in committed code | Bypasses tracing, escapes redaction filter |
| `console.log` in production frontend code | Same; ships to user browsers |
| Free-text log messages with `format!()` of user data | Cannot filter; PII leak |
| `error!` for expected user errors | Pollutes alert signal |
| Per-user-ID labels on metrics | Unbounded cardinality |
| Logging the `Authorization` header value | JWT leak |
| Logging request bodies on auth or checkout endpoints | Password / card-metadata leak |
| Returning detailed dependency status in `/health/*` | Operational intel for attackers |
| Auth-protecting `/health/*` endpoints | Hosting platforms can't reach them |
| Custom log formats per service | Aggregator can't parse uniformly |
| Sampling at the application layer with a hard-coded ratio | Inflexible; let the collector decide |
| Inventing new tracing target names ad-hoc | Alerts key off names, typos miss events |
| Adding a metric without documenting it in this file or CLAUDE.md | Untracked cost; orphaned dashboard panels |
| Alerting on causes instead of symptoms | Alert fatigue; pages humans for non-issues |
| Alerts without runbook links | 3am puzzles |

---

## 12. Quality Gates Before Launch

Every gate must pass before serving real users:

1. **All Section 1 first principles satisfied** with code evidence.
2. **Structured-log audit.** Grep the codebase for `format!()` in `tracing!` arguments — must be zero. Grep for `email = ` in tracing calls — must be zero outside `security_events` DB writes.
3. **PII redaction backstop test.** Synthetic event containing a fake JWT, fake email, fake `sk_live_*` is emitted; confirm none of those patterns reach the exporter.
4. **Four golden signals dashboard exists** for every service: latency, traffic, errors, saturation. Open it, eyeball it, confirm data flows.
5. **Cardinality audit.** Query the metrics backend for series count per metric name. Any name over 1000 series → label bug, fix before launch.
6. **Health endpoints verified.**
   - `GET /health/live` returns 200 always.
   - `GET /health/ready` returns 200 with DB+Redis up.
   - `GET /health/ready` returns 503 within 1s when DB is paused.
7. **Starter alerts wired.** All Section 6 PAGE-tier alerts exist and have been test-fired (synthetic trigger that fires the alert and confirms it reaches the destination).
8. **Runbook links.** Every alert has a runbook URL. Every runbook is non-empty.
9. **Cost projection.** Estimated monthly bill at expected traffic is within budget. If using a vendor, the bill estimate is in writing in the project's `CLAUDE.md`.
10. **Trace sampling configured.** Errors and slow requests are 100%; normal traffic is 10% in production.
11. **`/health/*` endpoints unauthenticated** and verified by hostile-tester walkthrough (someone tries to extract operational state from them — fails).

---

## 13. Glossary

| Term | Definition |
|---|---|
| **Three pillars** | Logs, metrics, traces. The standard taxonomy of observability data. |
| **Log** | A timestamped, structured record of an event. Used for narrative ("what happened"). |
| **Metric** | A numeric value sampled over time. Used for trends ("how many, how often"). Counters go up; gauges go up and down; histograms record distributions. |
| **Trace / span** | A timeline of a single request as it crosses services and dependencies. A trace is a tree of spans. Used for "where did the time go." |
| **Cardinality** | The number of distinct value-tuples for a metric's labels. High cardinality = many time series = high cost. |
| **Sampling** | Recording only a fraction of events to control volume. Head-based sampling decides at the start of the trace; tail-based decides after seeing the whole trace (e.g. always keep errors). |
| **Golden signals** | Latency, traffic, errors, saturation. The four metrics every service needs. |
| **PII** | Personally Identifiable Information. Email, name, address, phone, IP. GDPR/CCPA-regulated. |
| **Runbook** | A document that says "when this alert fires, do these steps." |
| **Liveness** | "Is the process running?" — fast, no dependencies. |
| **Readiness** | "Can I serve traffic?" — checks dependencies. |
| **OpenTelemetry (OTel)** | Vendor-neutral standard for emitting logs, metrics, and traces. The default API surface for new code. |
| **Collector** | A daemon that receives telemetry from services, applies sampling and redaction, and forwards to a backend. Decouples application code from vendor choice. |
| **Symptom-based alert** | An alert that fires on user-visible impact (error rate, slow response). Preferred. |
| **Cause-based alert** | An alert that fires on infrastructure state (high CPU, low memory). Often noisy without correlated user impact. Avoid. |
| **Append-only log** | A storage pattern where rows are inserted but never updated or deleted. Audit trails (`security_events`) follow this pattern. |

---

*End of Observability Standard v1.0.*
