# Payments — Prompt-grade

Long form: `../payments/PAYMENTS_ARCHITECTURE_STANDARD.md`. Use this file as the AI prompt; consult long form for rationale.

---

## Rules

1. Stripe is source of truth for products, prices, coupons, customers, subscriptions, invoices, refunds, disputes, tax. The app DB stores Stripe IDs and access state, never duplicated price data.
2. Money is integer cents at every code boundary. NUMERIC(10,2) at rest is acceptable; convert at SQL boundary with `(price * 100)::BIGINT AS price_cents`. No floating-point math on money.
3. Webhooks are the ONLY path that grants or revokes paid access. Frontend success-redirect is UX, not authority.
4. Webhooks idempotent at the database layer: `webhook_events(event_id) PRIMARY KEY` rejects duplicate processing.
5. Webhook signature verification mandatory in all environments. No bypass for "dev mode" in production. Reject 401 on signature mismatch.
6. Server-side authorization on every billing endpoint. Prices, URLs, customer IDs, user IDs never accepted from client input.
7. Frontend never touches money or secrets. Card data goes directly to Stripe via Stripe Elements / Stripe Checkout. Frontend sees only the publishable key.
8. One Stripe price ID per (product, billing-cycle). The app references it by string ID; the amount is never copied into the application database.
9. Webhook handler reads raw body as `Bytes` (NOT `String`). HMAC verification operates on raw bytes; encoding edge cases break HMAC.
10. Webhook handlers never swallow DB errors with `.ok()`, `.unwrap_or_default()`, or `let _ =`. Log at `error!` and propagate; non-2xx makes Stripe retry.
11. Production startup panics if `STRIPE_SECRET` ≠ `sk_live_*`, `STRIPE_WEBHOOK_SECRET` empty/placeholder/wrong prefix, or (if set) `STRIPE_PUBLISHABLE_KEY` ≠ `pk_live_*`.
12. Refund of one-time products revokes entitlement immediately. Refund of subscription invoice revokes the entitlement for that period.
13. Disputes are logged to `payment_disputes`, admin notified, NEVER auto-revoke (gives operator time to respond).
14. Custom coupon tables, coupon validation logic, invoice generation, and Customer Portal — all forbidden. Stripe handles them.
15. Customer Portal is the canonical UI for users to manage payment method, switch plans, cancel.
16. Subscription cancellation = `cancel_at_period_end: true`. User keeps access until `current_period_end`. Re-subscription after full cancel goes through fresh checkout (creates a new `user_memberships` row; old row preserved for history).
17. Reconciliation job runs daily: fetch active Stripe subs, compare to `user_memberships`, log drift to `reconciliation_log`.

---

## Schema

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    stripe_product_id TEXT NOT NULL UNIQUE,
    type TEXT NOT NULL CHECK (type IN ('course','indicator','room','alert')),
    slug TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    description TEXT,
    is_active BOOLEAN NOT NULL DEFAULT true,
    is_featured BOOLEAN NOT NULL DEFAULT false,
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE product_prices (
    id BIGSERIAL PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    stripe_price_id TEXT NOT NULL UNIQUE,
    interval TEXT,           -- 'month' | 'year' | NULL for one-time
    interval_count INTEGER,  -- 1, 3, 12
    is_active BOOLEAN NOT NULL DEFAULT true,
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_product_prices_product ON product_prices(product_id) WHERE is_active = true;

CREATE TABLE user_entitlements (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    product_id BIGINT NOT NULL REFERENCES products(id),
    source TEXT NOT NULL CHECK (source IN ('one_time','subscription','comp','manual_grant')),
    stripe_subscription_id TEXT,
    stripe_payment_intent_id TEXT,
    stripe_invoice_id TEXT,
    granted_at TIMESTAMPTZ NOT NULL,
    expires_at TIMESTAMPTZ,
    revoked_at TIMESTAMPTZ,
    revoked_reason TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_entitlements_user_active ON user_entitlements(user_id)
    WHERE revoked_at IS NULL AND (expires_at IS NULL OR expires_at > NOW());
CREATE UNIQUE INDEX idx_entitlements_subscription ON user_entitlements(stripe_subscription_id)
    WHERE stripe_subscription_id IS NOT NULL;

CREATE TABLE webhook_events (
    event_id TEXT PRIMARY KEY,
    event_type TEXT NOT NULL,
    received_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ,
    error TEXT,
    payload JSONB NOT NULL
);
CREATE INDEX idx_webhook_events_unprocessed ON webhook_events(received_at) WHERE processed_at IS NULL;

CREATE TABLE payment_disputes (
    id BIGSERIAL PRIMARY KEY,
    stripe_dispute_id TEXT UNIQUE NOT NULL,
    stripe_charge_id TEXT NOT NULL,
    reason TEXT,
    status TEXT NOT NULL,
    amount_cents BIGINT NOT NULL,
    currency TEXT NOT NULL DEFAULT 'usd',
    response_deadline TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_payment_disputes_charge ON payment_disputes(stripe_charge_id);

CREATE TABLE reconciliation_log (
    id BIGSERIAL PRIMARY KEY,
    run_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    discrepancy_type TEXT NOT NULL,    -- 'sub_canceled_in_stripe', 'period_end_mismatch', 'orphan_active', etc.
    stripe_subscription_id TEXT,
    user_id BIGINT,
    details JSONB,
    resolved_at TIMESTAMPTZ
);
```

---

## Code patterns

**Webhook endpoint (axum):**
```rust
async fn stripe_webhook(
    State(state): State<AppState>,
    headers: HeaderMap,
    body: Bytes,  // Bytes, NOT String — HMAC operates on raw bytes
) -> Result<StatusCode, (StatusCode, Json<serde_json::Value>)> {
    let sig = headers.get("stripe-signature").and_then(|v| v.to_str().ok())
        .ok_or((StatusCode::BAD_REQUEST, Json(json!({"error":"Missing signature"}))))?;
    match state.services.stripe.verify_webhook(&body, sig) {
        Ok(true) => {}
        _ => return Err((StatusCode::UNAUTHORIZED, Json(json!({"error":"Invalid signature"})))),
    }
    let body_str = std::str::from_utf8(&body).map_err(|_| (StatusCode::BAD_REQUEST, Json(json!({"error":"non-UTF8"}))))?;
    let event = state.services.stripe.parse_webhook_event(body_str)?;
    let payload: Value = serde_json::from_str(body_str).unwrap_or(Value::Null);

    // Idempotency: PRIMARY KEY constraint enforces single-processing
    let inserted: Option<i64> = sqlx::query_scalar(
        "INSERT INTO webhook_events (event_id, event_type, payload) VALUES ($1,$2,$3)
         ON CONFLICT (event_id) DO NOTHING RETURNING 1::BIGINT"
    ).bind(&event.id).bind(&event.event_type).bind(&payload).fetch_optional(&state.db.pool).await?.flatten();
    if inserted.is_none() { return Ok(StatusCode::OK); }  // duplicate; ack and skip

    match event.event_type.as_str() {
        "checkout.session.completed" => handle_checkout_completed(&state, &event).await?,
        "customer.subscription.created" => handle_subscription_created(&state, &event).await?,
        "customer.subscription.updated" => handle_subscription_updated(&state, &event).await?,
        "customer.subscription.deleted" => handle_subscription_deleted(&state, &event).await?,
        "invoice.paid" => handle_invoice_paid(&state, &event).await?,
        "invoice.payment_failed" => handle_payment_failed(&state, &event).await?,
        "charge.refunded" => handle_refund(&state, &event).await?,
        "charge.dispute.created" => handle_dispute_created(&state, &event).await?,
        "customer.subscription.trial_will_end" => handle_trial_will_end(&state, &event).await?,
        _ => {}
    }
    sqlx::query("UPDATE webhook_events SET processed_at = NOW() WHERE event_id = $1")
        .bind(&event.id).execute(&state.db.pool).await?;
    Ok(StatusCode::OK)
}
```

**Access check (the single function used everywhere):**
```rust
async fn user_has_access_to_product(db: &PgPool, user_id: i64, product_slug: &str) -> Result<bool> {
    Ok(sqlx::query_scalar::<_, bool>(
        r#"SELECT EXISTS (
              SELECT 1 FROM user_entitlements ue
              JOIN products p ON p.id = ue.product_id
              WHERE ue.user_id = $1 AND p.slug = $2
                AND ue.revoked_at IS NULL
                AND (ue.expires_at IS NULL OR ue.expires_at > NOW())
           )"#
    ).bind(user_id).bind(product_slug).fetch_one(db).await?)
}
```

**Production secret assertions (call from main.rs after config load):**
```rust
if !self.stripe_secret_key.starts_with("sk_live_") { panic!("FATAL: STRIPE_SECRET not sk_live_*"); }
if self.stripe_webhook_secret.is_empty() || self.stripe_webhook_secret == "whsec_placeholder" {
    panic!("FATAL: STRIPE_WEBHOOK_SECRET unset or placeholder");
}
if !self.stripe_webhook_secret.starts_with("whsec_") { panic!("FATAL: STRIPE_WEBHOOK_SECRET wrong prefix"); }
if !self.stripe_publishable_key.is_empty() && !self.stripe_publishable_key.starts_with("pk_live_") {
    panic!("FATAL: STRIPE_PUBLISHABLE_KEY not pk_live_*");
}
```

---

## Webhook event coverage

| Event | Handler logic |
|---|---|
| `checkout.session.completed` | Provision entitlement (one_time or subscription); reconcile order amounts via session re-fetch; INSERT user_entitlements |
| `customer.subscription.created` | Idempotent backstop in case checkout webhook missed it |
| `customer.subscription.updated` | UPDATE entitlement metadata: status, current_period_*, cancel_at_period_end |
| `customer.subscription.deleted` | SET entitlement.revoked_at = NOW() |
| `customer.subscription.trial_will_end` | Send notification email if trials are used |
| `invoice.paid` | Extend entitlement.expires_at to new current_period_end |
| `invoice.payment_failed` | Mark entitlement metadata as past_due; do NOT revoke (Stripe handles dunning) |
| `invoice.payment_action_required` | Notify user (3DS reauth needed) |
| `charge.refunded` | If full refund: revoke entitlement (`revoked_at = NOW(), revoked_reason = 'refund'`). Partial: log only |
| `charge.dispute.created` | INSERT into payment_disputes; admin notification email; do NOT auto-revoke |
| `charge.dispute.closed` | UPDATE payment_disputes.status |

Unrecognized events return 200 (acknowledged but not acted on).

---

## Endpoint contracts

**`POST /api/checkout`:** see `prompts/checkout.md` (the canonical checkout endpoint). This file owns the webhook side.

**`POST /api/billing/portal`:** authenticated user → SELECT user.stripe_customer_id; if NULL, return 404 "No payment method on file" → call Stripe `BillingPortal::Session::create({ customer, return_url })` → return `{url}` → frontend redirects user to portal.

**`POST /api/admin/orders/:id/refund`:** `AdminUser` → SELECT order.payment_intent_id → call Stripe `Refund::create({ payment_intent, amount, reason })` → log security_events `{event_type:"admin_refund_issued"}` → webhook will revoke entitlement.

**`POST /api/admin/users/:id/comp`:** `AdminUser` → INSERT user_entitlements `{source: "comp", expires_at: optional}` → log security_events.

**Reconciliation cron (daily):**
1. Stripe API: list all active subs (paginated).
2. For each: SELECT user_entitlements WHERE stripe_subscription_id = ?
   - Stripe says canceled, ours says active → revoke + log
   - Stripe says active, ours says revoked → reinstate + log
   - current_period_end mismatch → update + log
3. Find local active entitlements with stripe_subscription_id NOT in Stripe's response → revoke (subscription was deleted long ago, webhook missed).
4. Insert each discrepancy into reconciliation_log.

---

## Frontend patterns

```
Pricing page:
  - Loads products + product_prices from /api/products
  - For each stripe_price_id, fetches live amount from Stripe (cached ~5min)
  - Renders price; user clicks "Buy"

Checkout button → POST /api/checkout (see checkout.md)

Customer Portal button:
  - POST /api/billing/portal { return_url }
  - Redirect window.location.href = data.url

Cancel page:
  - Static; "Order cancelled, here's your cart"

Success page:
  - Reads ?session_id={CHECKOUT_SESSION_ID} or ?order={ORDER_NUMBER}
  - Polls GET /api/checkout/orders/:order_number for status='completed' (10s budget)
  - Polling exists because Stripe redirect can arrive before webhook
```

---

## Forbidden

- ❌ Storing prices in the application database (use stripe_price_id reference; fetch live from Stripe).
- ❌ Floating-point math on money. Integer cents only.
- ❌ Accepting prices from the client. Server validates against `product_prices.stripe_price_id`.
- ❌ Accepting `success_url` / `cancel_url` from the client. Server builds from validated paths.
- ❌ Bypassing webhook signature verification in any environment.
- ❌ Custom coupon table with discount math. Stripe Coupons + `stripe_coupon_id` reference only.
- ❌ Custom invoice generation. Stripe handles invoices.
- ❌ Storing card data anywhere on application servers (PCI scope).
- ❌ Granting access without a paid Stripe transaction (except via audited `comp` admin endpoint).
- ❌ Multiple checkout flows for different product types. One canonical endpoint.
- ❌ Deserializing webhook bodies as `String` instead of `Bytes`.
- ❌ Swallowing DB errors in webhook handlers (`.ok()`, `let _ = ...`).
- ❌ Looping through subscriptions in app code to apply price changes. Stripe API handles this.
- ❌ Building a custom Customer Portal.

---

## Test mode → live mode promotion checklist

- [ ] All products and prices recreated in Stripe live mode.
- [ ] Coupons recreated in live mode.
- [ ] `STRIPE_SECRET=sk_live_*` in production env.
- [ ] `STRIPE_PUBLISHABLE_KEY=pk_live_*` in production frontend env.
- [ ] `STRIPE_WEBHOOK_SECRET=whsec_*` from live webhook endpoint in dashboard.
- [ ] Live webhook endpoint configured in Stripe dashboard, URL = production.
- [ ] Customer Portal configured for live mode (capabilities + branding).
- [ ] Stripe Tax configured if applicable.
- [ ] Startup-time secret prefix assertion in place (panics if `sk_live_` missing in production).
- [ ] Real-card purchase end-to-end test passed before announcing.
- [ ] Reconciliation cron scheduled.

---

## Done when

- [ ] End-to-end purchase: real Stripe Checkout Session, test card `4242 4242 4242 4242`, webhook arrives, `user_entitlements` row inserted, `user_has_access_to_product` returns true.
- [ ] Idempotency proof: same `checkout.session.completed` delivered twice → `webhook_events(event_id)` rejects second → exactly one entitlement row.
- [ ] Cancel + resume cycle works through Customer Portal end-to-end (no admin intervention).
- [ ] Refund (admin) → webhook → `user_entitlements.revoked_at` set, `user_has_access_to_product` returns false.
- [ ] Reconciliation cron runs against test data and reports zero discrepancies.
- [ ] Webhook signature verification rejects mismatched signatures (manual curl test).
- [ ] Production startup asserts `sk_live_` / `pk_live_` / `whsec_` prefixes; panics on test keys.
- [ ] All admin endpoints require `AdminUser` (verified manually as regular user → 403).
- [ ] `pnpm check` 0/0, `cargo check` clean.
