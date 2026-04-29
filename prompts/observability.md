# Observability — Prompt-grade

Long form: `../observability/OBSERVABILITY_STANDARD.md`. Cuts across auth/payments/checkout — instrument as you build them.

---

## Rules

1. Structured logs only. Every `tracing!` has `target`, `event = "snake_case_name"`, field=value pairs. No `format!()` of user data into the message.
2. PII forbidden in logs at every level: email, full name, IP (unless explicit need), card numbers, JWTs, OAuth tokens, MFA secrets, password hashes, R2/S3 keys.
3. Use `user_id` for correlation. PII lives in `security_events` / `oauth_audit_log` (DB rows behind `AdminUser` extractor).
4. Log levels: `info` = normal lifecycle, `warn` = unusual but recoverable, `error` = a human should know. Never `error` for expected user errors (wrong password, invalid input).
5. Alert on symptoms (user-visible: error rate, latency), NOT causes (CPU, memory). Cause-based alerts are noisy without correlated impact.
6. Every alert is actionable. If the on-call response is "yeah, that always happens" — delete the alert or fix the root cause.
7. Health endpoints split: `/health/live` (200 always, no deps) vs `/health/ready` (200 if DB+Redis up, 503 otherwise, 1s timeout).
8. Sampling at the collector, not in application code. Errors and slow requests at 100%; normal traffic at 10% in production.
9. Metric label cardinality bounded at compile time. Per-label values < ~50. NEVER label by `user_id`, `email`, `order_id`, or full path with IDs.
10. Cost is a constraint. Log volume per request median < 1KB. Active series per service < 10,000.
11. Frontend: no `console.log` in production (build-time strip). Errors to a tracker (Sentry/Bugsnag) with `user_id` only, never email. Source maps uploaded but NOT served.
12. Observability ships with the code. New endpoint without metrics + structured logs is incomplete.

---

## Logging

**Required structure (Rust `tracing`):**
```rust
tracing::info!(
    target: "<category>",
    event = "<snake_case_event>",
    user_id = %user.id,            // never email
    <other_id_fields>,             // order_id, session_id, etc.
    <metric_fields>,               // duration_ms, status_code
    "<short message, no PII>"
);
```

**Categories (use only these; alerts key off names):**

| target | Used for |
|---|---|
| `security_audit` | Successful + failed auth, role changes, bans, password resets, MFA |
| `security` | Active attacks: rate limit breaches, brute force, refresh-token reuse |
| `auth` | Auth ops not audit-grade: cache hits, session creation |
| `http` | Per-request HTTP events (heavily sampled) |
| `payments` | Stripe interactions: webhook received, signature verified, refund processed |
| `checkout` | Cart and order lifecycle |
| `db` | Slow query, pool exhausted, migration applied |
| `external` | Postmark, Bunny, R2, third-party API calls |
| `startup` | Boot events: config loaded, secrets validated, server listening |
| `worker` | Background jobs |

**Canonical event names (extend in CLAUDE.md, not ad-hoc):**

Auth (`security_audit`): `login_success`, `login_failed` (with `reason`), `logout`, `logout_all`, `register_success`, `email_verified`, `password_reset_requested`, `password_reset_completed`, `mfa_enabled`, `mfa_disabled`, `mfa_verification_success`, `mfa_verification_failed`, `bcrypt_rehashed_to_argon2id`, `oauth_link`, `oauth_login`, `role_change`, `ban`, `unban`, `account_deletion`.

Attacks (`security`): `rate_limit_exceeded`, `refresh_token_reuse_detected`, `blacklisted_token_rejected`, `unauthorized_admin_access`, `unauthorized_superadmin_access`, `oauth_state_invalid`, `webhook_signature_invalid`, `csrf_token_invalid`.

Payments (`payments`): `webhook_received`, `webhook_processed`, `webhook_duplicate_skipped`, `checkout_session_created`, `checkout_completed_reconciled`, `subscription_created`, `subscription_updated`, `subscription_deleted`, `invoice_paid`, `payment_failed`, `refund_processed`, `dispute_created`.

Checkout (`checkout`): `order_created`, `order_completed`, `eligibility_check_failed` (with `reason`), `coupon_applied`, `coupon_rejected` (with `reason`), `access_grant_created`.

HTTP (`http`, sampled): `request_started`, `request_completed` (with `status`, `duration_ms`, `path_template`).

External (`external`): `email_sent` (with `template`, never `to_email`), `email_send_failed`, `stripe_api_call`, `r2_upload`, `r2_upload_failed`.

---

## Metrics

**Four golden signals (mandatory for every service):**

| Signal | Metric | Type | Labels |
|---|---|---|---|
| Latency | `http_request_duration_seconds` | Histogram | `method`, `path_template`, `status_class` |
| Traffic | `http_requests_total` | Counter | `method`, `path_template`, `status_class` |
| Errors | derived: `http_requests_total{status_class="5xx"}` | — | — |
| Saturation | `process_resident_memory_bytes`, `process_cpu_seconds_total`, `db_connections_pool_in_use`, `redis_connections_in_use` | Gauge / Counter | — |

**Business metrics (mandatory):**

| Metric | Type | Labels |
|---|---|---|
| `auth_logins_total` | Counter | `result` (success/failed), `reason` (failed only) |
| `auth_active_sessions_gauge` | Gauge | — |
| `webhook_processing_total` | Counter | `event_type`, `result` (processed/duplicate/failed) |
| `webhook_processing_duration_seconds` | Histogram | `event_type` |
| `orders_completed_total` | Counter | `currency`, `payment_provider` |
| `orders_pending_gauge` | Gauge | — |
| `subscriptions_active_gauge` | Gauge | — |
| `coupon_redemptions_total` | Counter | `coupon_code` (only if ≤ ~100 codes) |
| `email_sent_total` | Counter | `template`, `result` |
| `db_query_duration_seconds` | Histogram | `query_kind` (named, NOT raw SQL) |
| `redis_cache_total` | Counter | `cache_name`, `result` (hit/miss) |

**Cardinality rules — what's allowed as a label:**

| Label | Allowed? |
|---|---|
| `method` (GET/POST/PUT/DELETE/PATCH) | ✅ |
| `path_template` (`/api/checkout`, NOT `/api/checkout/orders/ORD-...`) | ✅ |
| `status_class` (`2xx`, `4xx`, `5xx`) | ✅ |
| `result`, `reason`, `event_type`, `template`, `cache_name`, `query_kind` (bounded enums) | ✅ |
| `user_id`, `email`, `order_id`, raw `path` with IDs | ❌ unbounded |
| `coupon_code` | ✅ if ≤ ~100; else aggregate |

**Naming convention:** `<namespace>_<noun>_<unit>_<type-suffix>`. Counters end in `_total`. Durations in `_seconds` (NEVER `_ms`). Gauges have no special suffix.

---

## Tracing (spans)

**When to add a span:** crosses a network boundary OR wraps multiple DB queries. Otherwise no.

| Location | Span? |
|---|---|
| HTTP handler entry/exit | ✅ (auto via tower-http) |
| External API call (Stripe, Postmark, R2) | ✅ |
| DB transaction (BEGIN…COMMIT) | ✅ |
| Webhook handler entry/exit | ✅ |
| Background job tick | ✅ |
| Inner loop iteration | ❌ |
| Pure-CPU computation | ❌ |

**Standard span attributes:** `service.name`, `service.version` (git SHA), `deployment.environment`, `http.method`, `http.route`, `http.status_code`, `db.system`, `db.statement_kind` (NOT raw SQL), `external.service`, `external.endpoint`, `user.id` if authenticated.

**Sampling at collector:** errors 100%, slow requests (slower than p95 of endpoint) 100%, normal traffic 10% in production.

---

## Alerts

**Tiers:**

| Tier | Channel | Response time | Use for |
|---|---|---|---|
| PAGE | PagerDuty / phone | < 15 min | Site down, payments broken, security breach |
| SLACK | Team channel | < 4 hours | Elevated errors, slow endpoints, webhook backlog |
| EMAIL | Daily digest | next-day | Cost anomalies, weekly trends, reconciliation drift |

**Default new alert: SLACK.** Promote to PAGE only when (a) actionable, (b) 4-hour delay is unacceptable.

**Starter PAGE alerts:**
1. `up{job="api"} == 0` for 2 minutes.
2. `sum(rate(http_requests_total{status_class="5xx"}[5m])) / sum(rate(http_requests_total[5m])) > 0.01` for 5 min.
3. `sum(rate(auth_logins_total{result="success"}[10m])) == 0` for 10 min during business hours.
4. `rate(webhook_processing_total{result="signature_invalid"}[5m]) > 0` (any).
5. `webhook_events_unprocessed_count > 100` for 10 min.
6. `pg_up == 0` for 1 min.

**Starter SLACK alerts:**
7. Error rate > 5% for 15 min.
8. p95 of `/api/checkout` > 3s for 10 min.
9. p95 of `/api/auth/login` > 1s for 10 min.
10. p99 `db_query_duration_seconds` > 5s for 5 min.
11. `redis_cache_total{result="miss"}` > 2x baseline for 10 min.
12. `rate(email_sent_total{result="failed"}[10m]) > 0.05`.

**Hygiene:** every alert has runbook link + dashboard link + named owner + has been test-fired before launch.

---

## Health endpoints

```rust
async fn live() -> StatusCode { StatusCode::OK }

async fn ready(State(s): State<AppState>) -> Result<StatusCode, StatusCode> {
    let db_ok = sqlx::query("SELECT 1").fetch_one(&s.db.pool)
        .timeout(Duration::from_secs(1)).await.map(|_| true).unwrap_or(false);
    let redis_ok = match &s.services.redis {
        Some(r) => r.ping_with_timeout(Duration::from_secs(1)).await.is_ok(),
        None => false,
    };
    if db_ok && redis_ok { Ok(StatusCode::OK) } else { Err(StatusCode::SERVICE_UNAVAILABLE) }
}
```

Both unauthenticated. Body returns nothing useful (just status code; never `{"db":"down"}` — leaks operational state).

---

## PII redaction (defense-in-depth)

**Layer 1: tracing subscriber filter.** Install at startup; scrubs known patterns from every emitted event:

```rust
let redactor = RedactionLayer::new()
    .pattern(r"sk_live_[a-zA-Z0-9]+", "sk_live_REDACTED")
    .pattern(r"sk_test_[a-zA-Z0-9]+", "sk_test_REDACTED")
    .pattern(r"whsec_[a-zA-Z0-9]+", "whsec_REDACTED")
    .pattern(r"pk_live_[a-zA-Z0-9]+", "pk_live_REDACTED")
    .pattern(r"eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+", "JWT_REDACTED")
    .pattern(r"\b[\w.-]+@[\w.-]+\.\w+\b", "EMAIL_REDACTED")
    .pattern(r"\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b", "CARD_REDACTED");
```

**Layer 2: `Debug` impl on sensitive types:**
```rust
impl std::fmt::Debug for Config {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("Config")
            .field("jwt_secret", &"[REDACTED]")
            .field("stripe_secret_key", &"[REDACTED]")
            .finish()
    }
}
```

**Layer 3: collector-side filter.** OpenTelemetry Collector runs the same redactor before forwarding to backend.

---

## Frontend

- `console.log` stripped at build (Vite plugin `vite-plugin-remove-console`).
- Errors to JS error tracker (Sentry / Bugsnag), `user_id` only.
- Source maps uploaded to tracker, NOT served publicly.
- Web vitals tracked: LCP, FID, CLS, TTFB → metrics backend.
- CSP `report-uri` points to internal endpoint that logs violations.

---

## Forbidden

- ❌ `println!`, `eprintln!`, `dbg!` in committed code.
- ❌ `console.log` in production frontend.
- ❌ Free-text log messages with `format!()` of user data.
- ❌ `tracing::error!` for expected user errors.
- ❌ Per-user-ID labels on metrics.
- ❌ Logging the `Authorization` header value.
- ❌ Logging request bodies on auth or checkout endpoints.
- ❌ Detailed dependency status in `/health/*` body.
- ❌ Auth on `/health/*` endpoints.
- ❌ Custom log formats per service.
- ❌ Hard-coded sampling in application code.
- ❌ Inventing new tracing target names ad-hoc (extend the catalog in CLAUDE.md first).
- ❌ Adding metrics without documenting in CLAUDE.md.
- ❌ Alerts without runbook links.

---

## Done when

- [ ] Grep audit: zero `format!()` inside `tracing!` arguments. Zero `email = ` in tracing calls (outside `security_events` DB writes).
- [ ] Synthetic event with fake JWT + fake email + fake `sk_live_*` is emitted; confirm none reach the exporter (redaction works).
- [ ] Four-golden-signals dashboard exists per service; data flows.
- [ ] Cardinality audit: no metric > 1000 series.
- [ ] `/health/live` returns 200 always; `/health/ready` returns 503 within 1s when DB is paused.
- [ ] Six PAGE-tier starter alerts wired and test-fired.
- [ ] Every alert has a runbook URL; every runbook is non-empty.
- [ ] Cost projection at expected traffic is in writing in `CLAUDE.md`.
- [ ] Trace sampling configured: errors 100%, slow 100%, normal 10% in prod.
- [ ] `/health/*` unauthenticated; hostile-tester confirms no operational-state leak from response body.
