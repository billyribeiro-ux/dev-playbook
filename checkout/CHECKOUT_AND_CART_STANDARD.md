# Checkout & Cart Standard

**Version:** 1.0
**Status:** Canonical — applies to all current and future projects
**Owner:** Billy Ribeiro
**Last updated:** 2026-04-29

This document defines the single correct way to build the checkout flow — the layer between user-facing pricing UI and the payment provider (Stripe). Every rule below is grounded in production-grade code (Revolution Trading Pros, post-PR-#570) or a specific failure mode I have personally seen.

If a project deviates from this standard, the deviation must be justified in writing in the project's `CLAUDE.md` and approved before code is written.

This document **builds on** [`payments/PAYMENTS_ARCHITECTURE_STANDARD.md`](../payments/PAYMENTS_ARCHITECTURE_STANDARD.md) — read that first. The Payments standard owns: Stripe-as-source-of-truth, integer cents, webhook signature verification, idempotency-via-`webhook_events`, customer portal, refund policy, reconciliation. THIS document owns: the cart, the order, the canonical `/api/checkout` endpoint, eligibility gates, coupon attachment, and the post-payment access-grant chain.

Pair with: [`auth/AUTH_AND_SESSION_STANDARD.md`](../auth/AUTH_AND_SESSION_STANDARD.md). Read all three together for any project that handles paid users.

---

## Provenance

This standard captures lessons learned in production:

- **Batch 5a (RTP, 2026-04):** collapsed two duplicate checkout endpoints into one. The duplicate had drifted (different `orders` shape, missing tx wrapper). Single-endpoint discipline is now a first principle.
- **Batch 4 (RTP, migration 063):** the `(user_id, plan_id) UNIQUE` constraint on `user_memberships` was replaced with a partial unique index that only covers active statuses. Re-subscriptions create new history rows; cancelled rows are preserved. The webhook upsert key is `stripe_subscription_id`, not `(user_id, plan_id)`.
- **Audit fix H-4 (RTP PR #570):** coupon `usage_count` was being incremented twice per paid order — once at order-create, once at webhook. With abandoned carts, the count was off by an unbounded amount. Single source of truth is now the webhook (idempotent at `webhook_events(event_id)`).
- **Audit fix C-1 (RTP PR #570):** the OAuth callback pattern (no tokens in URL) is mirrored in checkout: `success_url` and `cancel_url` are built server-side from validated paths, never accepted from the client.

If you read a rule below and think "do we really need this?" — the answer is yes. Each one has a corresponding bug it was designed to prevent.

---

## 1. First Principles (Non-Negotiable)

Every design decision below derives from these. Violating any is a bug.

1. **One canonical checkout endpoint, regardless of product type.** `POST /api/checkout` accepts a cart (one-time products, subscriptions, mixed) and returns a Stripe Checkout Session URL. No `/api/payments/checkout`, no `/api/membership/upgrade`, no per-product variants. Duplicate endpoints drift; one endpoint cannot.

2. **The cart is transient.** For digital goods, the cart is a client-side construct or a server-side draft order with a short TTL. There is no persistent shopping experience like e-commerce. Users buy and the cart dies.

3. **The server validates every line item.** Product IDs and plan IDs come from the client; **prices, success URLs, cancel URLs, customer IDs, and user IDs do not**. The server looks up each ID in the DB, computes the canonical line items, and supplies them to Stripe.

4. **Subscriptions require a Stripe price ID.** A `membership_plans` row with `stripe_price_id IS NULL` is rejected at checkout with `422 Unprocessable Entity`. Stripe is the source of truth for subscription pricing; ad-hoc pricing for recurring products is forbidden.

5. **Eligibility is server-validated before the Stripe session is created.** Already-owned lifetime course → 409 Conflict. Already-active subscription on the same plan → 409 Conflict. Eligibility checks are pure DB reads against `user_products` / `user_memberships`; no Stripe API calls.

6. **Coupons are validated server-side and attached to Stripe.** When a coupon code is supplied, the server (a) looks it up in `coupons`, (b) verifies it is active, not expired, under usage limit, has a `stripe_coupon_id`, (c) checks `min_purchase_cents` against the cart subtotal, and (d) attaches the Stripe coupon ID to the Checkout Session via `discounts[]`. **Local discount math is forbidden.** Stripe applies the discount; the webhook reconciles the actually-charged amounts.

7. **Order rows are created at checkout-session-creation time, finalized only on webhook confirmation.** The order row has `status = 'pending'` initially. The webhook handler — and only the webhook handler — sets `status = 'completed'` and grants entitlements.

8. **Idempotent webhook retries.** A retried `checkout.session.completed` event is rejected at the top-level `webhook_events(event_id) UNIQUE` table. Counters that increment outside that idempotency boundary (coupons, etc.) are bugs. There is exactly **one** site where coupon `usage_count` is incremented: inside `handle_checkout_completed`, behind the event_id idempotency gate.

9. **`success_url` and `cancel_url` are built server-side from validated paths.** The client may supply `success_path` and `cancel_path` (must start with `/`); the server prepends `app_url` and validates the full URL. Open-redirect attack vector closed.

10. **Checkout writes are transactional.** Order + order_items live in a single `BEGIN ... COMMIT`. The transaction commits **before** the external Stripe API call so a Stripe failure doesn't leave half-written rows.

11. **Money is integer cents at every API boundary.** DB columns can be `NUMERIC(10,2)` for legacy compatibility, but the Rust/code layer reads/writes BIGINT cents (`(price * 100)::BIGINT AS price_cents` at the SQL boundary).

---

## 2. Architecture Overview

### Sequence

```
1. User clicks "Buy" or "Subscribe" on the frontend
   - Cart store contains [{product_id, quantity}, {plan_id, billing_cycle}, ...]
   - Optional coupon code

2. Frontend POST /api/checkout
   Body: {
     items: [{product_id?, plan_id?, quantity?}, ...],
     coupon_code?: string,
     billing_name?, billing_email?, billing_address?,
     success_path?: "/checkout/success",
     cancel_path?:  "/checkout/cancel"
   }

3. Backend (one transaction):
   a. Authenticate user (extractor)
   b. Validate items array non-empty
   c. For each item, fetch product/plan from DB; reject inactive or unknown
   d. For subscription items, reject if stripe_price_id IS NULL
   e. ELIGIBILITY: reject duplicate lifetime ownership; reject stacking active subs
   f. If coupon_code: validate against coupons table; check min_purchase_cents in cents
   g. Compute subtotal_cents (saturating arithmetic)
   h. INSERT orders (status='pending', subtotal=$cents/100.0)
   i. INSERT order_items (one row per cart line)
   j. COMMIT
   k. Validate success_path / cancel_path start with "/"
   l. Build success_url = app_url + success_path + "?order=" + order_number
   m. Build line_items[] for Stripe (price_id for subs, price_data for one-time)
   n. Build CheckoutConfig {
        line_items, success_url, cancel_url, metadata: {order_id, order_number, user_id},
        allow_promotion_codes: discounts.is_empty(),
        discounts: [DiscountSpec { coupon: stripe_coupon_id }] OR []
      }
   o. POST to Stripe → Checkout Session
   p. UPDATE orders SET stripe_session_id = ?
   q. Return { order_id, order_number, checkout_url, ... }

4. Frontend redirects user to checkout_url (Stripe-hosted)

5. User enters card details on Stripe's page

6. Stripe processes payment, redirects user to success_url

7. Stripe sends checkout.session.completed webhook (in parallel with redirect)

8. Webhook handler (idempotent on event_id):
   a. Re-fetch the session from Stripe with expand[]=total_details.breakdown.discounts
   b. Reconcile orders.subtotal/discount/total to Stripe-charged amounts
   c. UPDATE orders SET status='completed', payment_intent_id=?, completed_at=NOW()
   d. If subscription: INSERT user_memberships ON CONFLICT (stripe_subscription_id) DO UPDATE
   e. Increment coupons.usage_count (single source of truth for coupon usage)
   f. For each product in order_items: grant access (user_products / user_course_enrollments / user_indicator_access)
   g. Send subscription-confirmation OR receipt email (best-effort)
   h. Mark webhook_events.processed_at = NOW()

9. User lands on success_url, which polls GET /api/checkout/orders/:order_number
   for ~10 seconds until orders.status flips to 'completed'.
```

### What lives where

**In the application database:**
- `orders` — one row per checkout intent. `status` flips from `pending` to `completed` on webhook.
- `order_items` — line items per order. Carry `product_id` OR `plan_id` (XOR, by convention).
- `user_memberships` — active and historical subscriptions. Webhook upserts by `stripe_subscription_id`.
- `user_products` — ownership of one-time purchases (lifetime courses, indicators).
- `user_course_enrollments` / `user_indicator_access` — per-product-type access grants written by the webhook.
- `coupons` — DB-side coupon metadata (code, description, usage tracking, min_purchase) PLUS `stripe_coupon_id` mirror.

**In Stripe (NOT in the app DB):**
- Checkout Session state (open, complete, expired)
- Subscription billing state (active, past_due, canceled, trialing, paused)
- Discount math (percent or fixed; once / forever / repeating-N-months)
- Promotion-code redemptions
- Invoice history, payments, refunds

**In the frontend:**
- Cart store (Svelte/React) — items array + coupon code, in-memory only
- Pricing pages — render plans and products from `/api/membership/plans` and `/api/products`
- Checkout button click handler — POST `/api/checkout`, redirect to returned `checkout_url`
- Success page — polls `/api/checkout/orders/:order_number` for `status = 'completed'`
- Cancel page — static, links back to cart/pricing

---

## 3. Database Schema

### `orders`

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    order_number VARCHAR(50) UNIQUE NOT NULL,    -- "ORD-20260429-A1B2C3D4"
    status VARCHAR(20) DEFAULT 'pending',        -- pending | completed | failed | refunded | cancelled

    -- All monetary fields are NUMERIC(10,2) at rest; code reads as BIGINT cents
    -- via (subtotal * 100)::BIGINT AS subtotal_cents.
    subtotal DECIMAL(10,2) NOT NULL DEFAULT 0,
    discount DECIMAL(10,2) NOT NULL DEFAULT 0,
    tax DECIMAL(10,2) NOT NULL DEFAULT 0,
    total DECIMAL(10,2) NOT NULL DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',

    -- Stripe references
    payment_provider VARCHAR(50),                -- 'stripe'
    payment_intent_id VARCHAR(255),              -- pi_...
    stripe_session_id VARCHAR(255),              -- cs_...

    -- Coupon snapshot (FK + the literal code at order time)
    coupon_id BIGINT,
    coupon_code VARCHAR(50),

    -- Billing snapshot
    billing_name VARCHAR(255),
    billing_email VARCHAR(255),
    billing_address JSONB,
    metadata JSONB,

    completed_at TIMESTAMPTZ,                    -- set by webhook on success
    refunded_at TIMESTAMPTZ,                     -- set by refund webhook
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_number ON orders(order_number);
CREATE INDEX idx_orders_status ON orders(status);
CREATE UNIQUE INDEX uq_orders_stripe_session ON orders(stripe_session_id) WHERE stripe_session_id IS NOT NULL;
```

**Why each column:**
- `order_number` — human-readable ID. Format: `ORD-YYYYMMDD-XXXXXXXX` where the suffix is uppercase first 8 chars of a UUID v4. Used in success URLs and customer support.
- `status` — state machine. Only the webhook handler may transition `pending → completed`. Refund webhook transitions to `refunded`.
- `subtotal/discount/tax/total` — populated initially with the cart-computed values; **overwritten by the webhook with the Stripe-truth amounts**. The `coupon_code` column is `COALESCE`d in the webhook with the human-readable promotion code from `total_details.breakdown` so admin views show what the customer actually used.
- `payment_intent_id` — Stripe PaymentIntent. Source of truth for refunds.
- `stripe_session_id` UNIQUE — enables idempotent post-Stripe `UPDATE` and prevents duplicate orders for the same session.
- `coupon_id` + `coupon_code` — the FK is the canonical reference; the literal code is a snapshot in case the coupon is later renamed.
- `metadata` — open JSONB for app-specific flags (referrer, A/B test bucket, etc.). NOT for prices or amounts.

### `order_items`

```sql
CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,

    -- Exactly one of (product_id, plan_id) per row, by convention.
    -- Not enforced at DB level because mixed carts may someday need it.
    product_id BIGINT REFERENCES products(id),
    plan_id BIGINT REFERENCES membership_plans(id),

    name VARCHAR(255) NOT NULL,
    description TEXT,
    quantity INTEGER NOT NULL DEFAULT 1,
    unit_price DECIMAL(10,2) NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_product ON order_items(product_id) WHERE product_id IS NOT NULL;
CREATE INDEX idx_order_items_plan ON order_items(plan_id) WHERE plan_id IS NOT NULL;
```

`name` and `unit_price` are **snapshots** at checkout time. Even if the product is later renamed or repriced, the order line item preserves what the customer saw.

### `user_memberships`

```sql
CREATE TABLE user_memberships (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    plan_id BIGINT NOT NULL REFERENCES membership_plans(id) ON DELETE CASCADE,

    starts_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    cancelled_at TIMESTAMPTZ,

    status VARCHAR(20) DEFAULT 'pending',        -- pending | active | past_due | trialing | cancelled | expired

    -- Stripe references
    payment_provider VARCHAR(50),                -- 'stripe'
    stripe_subscription_id VARCHAR(255),         -- sub_...
    stripe_customer_id VARCHAR(255),             -- cus_...

    -- Mirrored from Stripe on every customer.subscription.updated webhook
    current_period_start TIMESTAMPTZ,
    current_period_end TIMESTAMPTZ,
    cancel_at_period_end BOOLEAN DEFAULT false,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_user_memberships_user ON user_memberships(user_id);
CREATE INDEX idx_user_memberships_status ON user_memberships(status);

-- KEY DESIGN: only one ACTIVE membership per (user, plan); historical
-- cancelled rows are preserved so re-subscribe creates a new row.
CREATE UNIQUE INDEX uq_user_memberships_active_plan
    ON user_memberships(user_id, plan_id)
    WHERE status IN ('active', 'trialing', 'past_due');

-- Idempotency for retried checkout.session.completed webhooks.
CREATE UNIQUE INDEX uq_user_memberships_stripe_subscription
    ON user_memberships(stripe_subscription_id)
    WHERE stripe_subscription_id IS NOT NULL;
```

**The two unique indexes are load-bearing.** The partial `uq_user_memberships_active_plan` ensures one active sub per plan; cancelled rows don't collide. The full `uq_user_memberships_stripe_subscription` makes the webhook upsert (`ON CONFLICT (stripe_subscription_id) DO UPDATE`) idempotent.

(See migration 063 in RTP for the original constraint replacement and Batch 4 for the rationale.)

### `coupons`

```sql
CREATE TABLE coupons (
    id BIGSERIAL PRIMARY KEY,
    code VARCHAR(50) UNIQUE NOT NULL,            -- "WELCOME50"
    description TEXT,

    discount_type VARCHAR(20) NOT NULL,          -- 'percent' | 'fixed'
    discount_value DECIMAL(10,2) NOT NULL,       -- if percent: 50.00 = 50%; if fixed: dollars

    min_purchase DECIMAL(10,2),                  -- min cart subtotal in dollars (nullable = no min)
    max_discount DECIMAL(10,2),                  -- cap on percent discount in dollars (nullable = no cap)

    usage_limit INTEGER,                         -- global cap; nullable = no cap
    usage_count INTEGER NOT NULL DEFAULT 0,      -- incremented ONCE per paid order in webhook handler

    is_active BOOLEAN NOT NULL DEFAULT true,
    starts_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,

    -- Optional scope (NULL = applies to everything)
    applicable_products JSONB,                   -- array of product_ids
    applicable_plans JSONB,                      -- array of plan_ids

    -- Stripe mirror — populated on admin create
    stripe_coupon_id TEXT,                       -- "co_..."
    duration TEXT NOT NULL DEFAULT 'once',       -- 'once' | 'forever' | 'repeating'
    duration_in_months INTEGER,                  -- required when duration='repeating'

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT coupons_duration_valid CHECK (duration IN ('once', 'forever', 'repeating')),
    CONSTRAINT coupons_duration_in_months_required_for_repeating CHECK (
        (duration = 'repeating' AND duration_in_months IS NOT NULL AND duration_in_months > 0)
        OR (duration <> 'repeating' AND duration_in_months IS NULL)
    )
);

CREATE INDEX idx_coupons_code ON coupons(code);
CREATE INDEX idx_coupons_stripe_coupon_id ON coupons(stripe_coupon_id) WHERE stripe_coupon_id IS NOT NULL;
```

**Stripe is the source of truth for coupon math.** The DB row stores admin metadata (code, description, usage tracking, applicable scope) plus a pointer (`stripe_coupon_id`) to the Stripe Coupon that the checkout flow attaches via `discounts[]`. The DB never computes a discount.

**Admin coupon-create flow:**
1. Validate inputs (duration, discount_type, discount_value, optional duration_in_months).
2. Create the Stripe Coupon via Stripe API (this is the canonical source).
3. INSERT the local `coupons` row referencing the new `stripe_coupon_id`.
4. On Stripe success + DB failure: delete the orphaned Stripe coupon to keep the two stores in sync.

### `user_products` (one-time-purchase ownership)

```sql
CREATE TABLE user_products (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    product_id BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    purchased_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    order_id BIGINT,                             -- nullable for legacy/comp grants
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, product_id)
);

CREATE INDEX idx_user_products_user ON user_products(user_id);
```

The UNIQUE constraint on `(user_id, product_id)` is what enforces "you cannot buy a lifetime product twice" at the DB level. The webhook uses `ON CONFLICT (user_id, product_id) DO UPDATE` so retries are idempotent and refresh `order_id` if it was previously NULL.

### `user_course_enrollments` and `user_indicator_access`

```sql
CREATE TABLE user_course_enrollments (
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    course_id UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    is_active BOOLEAN NOT NULL DEFAULT true,
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, course_id)
);

CREATE TABLE user_indicator_access (
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    indicator_id BIGINT NOT NULL REFERENCES indicators(id) ON DELETE CASCADE,
    is_active BOOLEAN NOT NULL DEFAULT true,
    granted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, indicator_id)
);
```

These are per-product-type access tables. The webhook handler grants access by INSERTing here on `ON CONFLICT DO UPDATE SET is_active = true`. Refunds that revoke access flip `is_active = false` (history preserved).

---

## 4. Backend Code Patterns

### The checkout endpoint contract

```rust
// POST /api/checkout
// Auth: User (any authenticated user)
async fn create_checkout(
    State(state): State<AppState>,
    user: User,
    Json(input): Json<CheckoutRequest>,
) -> Result<Json<serde_json::Value>, (StatusCode, Json<serde_json::Value>)>;

#[derive(Deserialize)]
pub struct CheckoutRequest {
    pub items: Vec<CartItem>,
    pub coupon_code: Option<String>,
    pub billing_name: Option<String>,
    pub billing_email: Option<String>,
    pub billing_address: Option<serde_json::Value>,
    pub success_path: Option<String>,           // must start with "/" — server prepends app_url
    pub cancel_path: Option<String>,            // same
}

#[derive(Deserialize)]
pub struct CartItem {
    pub product_id: Option<i64>,                // exactly one of these is set
    pub plan_id: Option<i64>,
    pub quantity: Option<i32>,
}
```

**What the endpoint accepts:** product/plan IDs, quantities, an optional coupon code, billing info snapshot, `success_path` / `cancel_path`.

**What the endpoint NEVER accepts:** prices, success_url/cancel_url (only paths), customer_id, user_id (taken from `user` extractor), Stripe price IDs from the client (looked up from DB).

### Request flow (the canonical pattern)

```rust
async fn create_checkout(...) -> Result<Json<...>, ...> {
    // 1. Empty cart
    if input.items.is_empty() {
        return Err((StatusCode::BAD_REQUEST, Json(json!({"error": "Cart is empty"}))));
    }

    // 2. Validate each item — fetch from DB, reject inactive/unknown
    let mut line_items = Vec::new();
    let mut subtotal_cents: i64 = 0;
    for item in &input.items {
        if let Some(product_id) = item.product_id {
            let product: ProductPrice = sqlx::query_as(
                "SELECT id, name, (price * 100)::BIGINT AS price_cents
                 FROM products WHERE id = $1 AND is_active = true"
            )
            .bind(product_id)
            .fetch_optional(&state.db.pool).await?
            .ok_or_else(|| not_found(format!("Product {} not found", product_id)))?;

            // Eligibility: lifetime ownership check
            let already_owned: bool = sqlx::query_scalar(
                "SELECT EXISTS(SELECT 1 FROM user_products WHERE user_id = $1 AND product_id = $2)"
            )
            .bind(user.id).bind(product_id)
            .fetch_one(&state.db.pool).await?;
            if already_owned {
                return Err(conflict(format!("You already own '{}'", product.name)));
            }

            let qty = item.quantity.unwrap_or(1) as i64;
            let line_total = product.price_cents.saturating_mul(qty);
            subtotal_cents = subtotal_cents.saturating_add(line_total);
            line_items.push(json!({
                "type": "product",
                "id": product.id,
                "name": product.name,
                "price_cents": product.price_cents,
                "quantity": qty,
                "total_cents": line_total
            }));
        }

        if let Some(plan_id) = item.plan_id {
            let plan: PlanPrice = sqlx::query_as(
                "SELECT id, name, (price * 100)::BIGINT AS price_cents,
                        stripe_price_id, billing_cycle
                 FROM membership_plans WHERE id = $1 AND is_active = true"
            )
            .bind(plan_id)
            .fetch_optional(&state.db.pool).await?
            .ok_or_else(|| not_found(format!("Plan {} not found", plan_id)))?;

            // Subscriptions REQUIRE a Stripe price ID
            if plan.stripe_price_id.is_none() {
                return Err(unprocessable(format!(
                    "Plan {} has no Stripe price configured", plan_id
                )));
            }

            // Eligibility: no stacking active subscriptions on the same plan
            let already_active: bool = sqlx::query_scalar(
                "SELECT EXISTS(SELECT 1 FROM user_memberships
                 WHERE user_id = $1 AND plan_id = $2
                 AND status IN ('active', 'trialing', 'past_due'))"
            )
            .bind(user.id).bind(plan_id)
            .fetch_one(&state.db.pool).await?;
            if already_active {
                return Err(conflict(format!(
                    "You already have an active subscription to '{}'", plan.name
                )));
            }

            subtotal_cents = subtotal_cents.saturating_add(plan.price_cents);
            line_items.push(json!({
                "type": "subscription",
                "id": plan.id,
                "name": plan.name,
                "price_cents": plan.price_cents,
                "stripe_price_id": plan.stripe_price_id,
                "billing_cycle": plan.billing_cycle,
                "quantity": 1,
                "total_cents": plan.price_cents
            }));
        }
    }

    // 3. Coupon validation (if supplied)
    let mut applied_coupon_id: Option<i64> = None;
    let mut server_applied_discount: Option<DiscountSpec> = None;
    if let Some(ref code) = input.coupon_code {
        let row: Option<CouponRow> = sqlx::query_as(
            "SELECT id, stripe_coupon_id, is_active, expires_at, usage_limit, usage_count,
                    (min_purchase * 100)::BIGINT AS min_purchase_cents
             FROM coupons WHERE UPPER(code) = UPPER($1) LIMIT 1"
        )
        .bind(code)
        .fetch_optional(&state.db.pool).await?;

        let static_err = match row {
            None => Some("Invalid coupon code"),
            Some(ref c) if !c.is_active => Some("Coupon is not active"),
            Some(ref c) if c.expires_at.map(|t| t < Utc::now().naive_utc()).unwrap_or(false)
                => Some("Coupon has expired"),
            Some(ref c) if c.usage_limit.map(|lim| c.usage_count >= lim).unwrap_or(false)
                => Some("Coupon usage limit reached"),
            Some(ref c) if c.stripe_coupon_id.is_none()
                => Some("Coupon is not yet mirrored into Stripe"),
            Some(_) => None,
        };
        if let Some(msg) = static_err {
            return Err(bad_request(msg));
        }
        let c = row.unwrap();

        // min_purchase enforced in cents BEFORE Stripe attachment
        if let Some(min) = c.min_purchase_cents {
            if min > 0 && subtotal_cents < min {
                return Err(bad_request(format!(
                    "Order must be at least ${:.2} to use this coupon",
                    min as f64 / 100.0
                )));
            }
        }
        applied_coupon_id = Some(c.id);
        server_applied_discount = Some(DiscountSpec {
            coupon: c.stripe_coupon_id.clone(),
            promotion_code: None,
        });
    }

    // 4. Order creation in a transaction (commit BEFORE Stripe call)
    let order_number = format!(
        "ORD-{}-{}",
        Utc::now().format("%Y%m%d"),
        Uuid::new_v4().to_string()[..8].to_uppercase()
    );

    let mut tx = state.db.pool.begin().await?;

    let order_id: i64 = sqlx::query_scalar(
        "INSERT INTO orders (user_id, order_number, status, subtotal, discount, tax, total,
                             currency, billing_name, billing_email, billing_address,
                             coupon_id, coupon_code, created_at, updated_at)
         VALUES ($1, $2, 'pending',
                 $3::BIGINT / 100.0, 0, 0, $3::BIGINT / 100.0,
                 'USD', $4, $5, $6, $7, $8, NOW(), NOW())
         RETURNING id"
    )
    .bind(user.id)
    .bind(&order_number)
    .bind(subtotal_cents)
    .bind(&input.billing_name)
    .bind(&input.billing_email)
    .bind(&input.billing_address)
    .bind(applied_coupon_id)
    .bind(&input.coupon_code)
    .fetch_one(&mut *tx).await?;

    for item in &line_items {
        let price_cents = item.get("price_cents").and_then(|v| v.as_i64()).unwrap_or(0);
        let total_cents = item.get("total_cents").and_then(|v| v.as_i64()).unwrap_or(0);
        sqlx::query(
            "INSERT INTO order_items (order_id, product_id, plan_id, name, quantity,
                                      unit_price, total, created_at)
             VALUES ($1, $2, $3, $4, $5, $6::BIGINT / 100.0, $7::BIGINT / 100.0, NOW())"
        )
        .bind(order_id)
        .bind(if item.get("type") == Some(&json!("product")) { item.get("id").and_then(|i| i.as_i64()) } else { None })
        .bind(if item.get("type") == Some(&json!("subscription")) { item.get("id").and_then(|i| i.as_i64()) } else { None })
        .bind(item.get("name").and_then(|v| v.as_str()).unwrap_or(""))
        .bind(item.get("quantity").and_then(|v| v.as_i64()).unwrap_or(1) as i32)
        .bind(price_cents)
        .bind(total_cents)
        .execute(&mut *tx).await?;
    }

    // NOTE: coupons.usage_count is NOT incremented here. The webhook handler
    // is the single source of truth — it only fires for actually-paid orders
    // and is idempotent on event_id. Incrementing here would double-count
    // every paid order AND count abandoned carts. (RTP PR #570 fix H-4.)

    tx.commit().await?;

    // 5. Build URLs server-side; reject paths that don't start with "/"
    let success_path = input.success_path.as_deref().unwrap_or("/checkout/success");
    let cancel_path = input.cancel_path.as_deref().unwrap_or("/checkout/cancel");
    if !success_path.starts_with('/') || !cancel_path.starts_with('/') {
        return Err(bad_request("success_path and cancel_path must start with /"));
    }
    let app_url = state.config.app_url.trim_end_matches('/');
    let success_url = format!("{}{}?order={}", app_url, success_path, order_number);
    let cancel_url = format!("{}{}", app_url, cancel_path);

    // 6. Stripe line items
    let stripe_line_items: Vec<LineItem> = line_items.iter().map(|item| {
        let is_subscription = item.get("type") == Some(&json!("subscription"));
        let stripe_price_id = item.get("stripe_price_id").and_then(|v| v.as_str()).map(String::from);
        let billing_cycle = item.get("billing_cycle").and_then(|v| v.as_str()).unwrap_or("monthly");
        let (interval, interval_count) = match billing_cycle {
            "quarterly" => ("month", 3),
            "annual" | "yearly" => ("year", 1),
            _ => ("month", 1),
        };
        LineItem {
            price_id: stripe_price_id,                  // Some() for subs (Stripe-authoritative); None for one-time (uses price_data)
            name: item.get("name").and_then(|v| v.as_str()).unwrap_or("Item").to_string(),
            description: None,
            amount: item.get("price_cents").and_then(|v| v.as_i64()).unwrap_or(0),
            currency: "usd".to_string(),
            quantity: item.get("quantity").and_then(|v| v.as_i64()).unwrap_or(1),
            is_subscription,
            interval: if is_subscription { Some(interval.to_string()) } else { None },
            interval_count: if is_subscription { Some(interval_count) } else { None },
        }
    }).collect();

    // 7. Stripe Checkout Session
    let mut metadata = HashMap::new();
    metadata.insert("order_id".to_string(), order_id.to_string());
    metadata.insert("order_number".to_string(), order_number.clone());
    metadata.insert("user_id".to_string(), user.id.to_string());

    let discounts = match server_applied_discount {
        Some(d) => vec![d],
        None => Vec::new(),
    };

    let config = CheckoutConfig {
        customer_email: input.billing_email.clone().unwrap_or_else(|| user.email.clone()),
        customer_name: input.billing_name.clone(),
        line_items: stripe_line_items,
        success_url,
        cancel_url: cancel_url.clone(),
        metadata,
        // Mutually exclusive: server-applied OR Stripe-side promo code (not both)
        allow_promotion_codes: discounts.is_empty(),
        discounts,
        billing_address_collection: true,
        trial_period_days: None,
        trial_requires_payment_method: true,
    };

    let stripe_session = state.services.stripe.create_checkout_session(config).await?;

    // 8. Backfill stripe_session_id (single-statement, OK outside the tx)
    let _ = sqlx::query(
        "UPDATE orders SET stripe_session_id = $1, updated_at = NOW() WHERE id = $2"
    )
    .bind(&stripe_session.id)
    .bind(order_id)
    .execute(&state.db.pool).await;

    Ok(Json(json!({
        "order_id": order_id,
        "order_number": order_number,
        "line_items": line_items,
        "subtotal_cents": subtotal_cents,
        "total_cents": subtotal_cents,
        "currency": "USD",
        "stripe_session_id": stripe_session.id,
        "checkout_url": stripe_session.url,
        "success_url": format!("{}?order={}", success_url, order_number),
        "cancel_url": cancel_url
    })))
}
```

### The webhook handler: `checkout.session.completed`

```rust
async fn handle_checkout_completed(
    state: &AppState,
    event: &WebhookEvent,
) -> Result<(), WebhookError> {
    let session = event.as_checkout_session()?;
    let Some(order_id) = event.get_order_id() else { return Ok(()); };
    let user_id = event.get_user_id();

    // Re-fetch the session with expanded total_details so we get the
    // human-readable promotion code and the actually-charged amounts.
    // The webhook payload usually has these but we re-fetch to be safe
    // when discounts are involved.
    let session_full = state.services.stripe
        .retrieve_checkout_session(&session.id).await.ok();

    let (amount_subtotal_cents, amount_discount_cents, amount_total_cents, applied_code) =
        if let Some(s) = session_full.as_ref() {
            let subtotal = s.amount_subtotal.or(s.amount_total).unwrap_or(0);
            let discount = s.total_details.as_ref()
                .and_then(|td| td.amount_discount).unwrap_or(0);
            let total = s.amount_total.unwrap_or(subtotal.saturating_sub(discount));
            let code = s.total_details.as_ref()
                .and_then(|td| td.breakdown.as_ref())
                .and_then(|b| b.discounts.first())
                .and_then(|d| d.discount.as_ref())
                .and_then(|inner| inner.promotion_code.clone()
                    .or_else(|| inner.coupon.as_ref()
                        .and_then(|c| c.id.clone().or_else(|| c.name.clone()))));
            (subtotal, discount, total, code)
        } else {
            // Fallback: use the webhook payload values
            let total = session.amount_total.unwrap_or(0);
            (total, 0_i64, total, None)
        };

    // Reconcile: Stripe is the source of truth for what the customer was charged.
    sqlx::query(
        "UPDATE orders SET
            status = 'completed',
            payment_provider = 'stripe',
            payment_intent_id = $1,
            subtotal = $3::BIGINT / 100.0,
            discount = $4::BIGINT / 100.0,
            total    = $5::BIGINT / 100.0,
            coupon_code = COALESCE($6, coupon_code),
            completed_at = NOW(),
            updated_at = NOW()
        WHERE id = $2"
    )
    .bind(&session.payment_intent)
    .bind(order_id)
    .bind(amount_subtotal_cents)
    .bind(amount_discount_cents)
    .bind(amount_total_cents)
    .bind(&applied_code)
    .execute(&state.db.pool).await?;

    // Subscription path: upsert user_memberships keyed by stripe_subscription_id
    if let (Some(sub_id), Some(uid)) = (session.subscription.as_ref(), user_id) {
        let stripe_sub = state.services.stripe.get_subscription(sub_id).await.ok();
        if let Some(sub) = stripe_sub {
            // The plan_id is recovered from order_items (the order has at most one
            // subscription line in this design)
            let plan_id: Option<i64> = sqlx::query_scalar(
                "SELECT plan_id FROM order_items
                 WHERE order_id = $1 AND plan_id IS NOT NULL LIMIT 1"
            )
            .bind(order_id)
            .fetch_optional(&state.db.pool).await.ok().flatten();

            if let Some(pid) = plan_id {
                let (start, end) = sub.get_current_period();
                let _ = sqlx::query(
                    "INSERT INTO user_memberships (
                        user_id, plan_id, starts_at, status,
                        payment_provider, stripe_subscription_id, stripe_customer_id,
                        current_period_start, current_period_end,
                        cancel_at_period_end, created_at, updated_at)
                    VALUES ($1, $2, NOW(), 'active', 'stripe', $3, $4, $5, $6, false, NOW(), NOW())
                    ON CONFLICT (stripe_subscription_id) DO UPDATE SET
                        status = 'active',
                        current_period_start = EXCLUDED.current_period_start,
                        current_period_end = EXCLUDED.current_period_end,
                        updated_at = NOW()"
                )
                .bind(uid).bind(pid).bind(&sub.id).bind(&sub.customer)
                .bind(DateTime::from_timestamp(start, 0).map(|d| d.naive_utc()))
                .bind(DateTime::from_timestamp(end, 0).map(|d| d.naive_utc()))
                .execute(&state.db.pool).await;
            }
        }
    }

    // Coupon usage_count: SINGLE source of truth. Bumped here only.
    // (Top-level webhook_events idempotency catches retries.)
    let _ = sqlx::query(
        "UPDATE coupons SET usage_count = usage_count + 1, updated_at = NOW()
         WHERE id = (SELECT coupon_id FROM orders WHERE id = $1)"
    )
    .bind(order_id)
    .execute(&state.db.pool).await;

    // Access grant chain: per product type, idempotent on (user_id, item_id)
    if let Some(uid) = user_id {
        let products: Vec<(Option<i64>, String)> = sqlx::query_as(
            "SELECT product_id, name FROM order_items
             WHERE order_id = $1 AND product_id IS NOT NULL"
        )
        .bind(order_id)
        .fetch_all(&state.db.pool).await?;

        for (pid_opt, _) in products {
            let Some(product_id) = pid_opt else { continue; };

            // Ownership row
            let _ = sqlx::query(
                "INSERT INTO user_products (user_id, product_id, purchased_at, order_id)
                 VALUES ($1, $2, NOW(), $3)
                 ON CONFLICT (user_id, product_id) DO UPDATE SET
                    purchased_at = COALESCE(user_products.purchased_at, NOW()),
                    order_id = COALESCE(user_products.order_id, $3)"
            )
            .bind(uid).bind(product_id).bind(order_id)
            .execute(&state.db.pool).await;

            // Type-specific access grants
            let info: Option<(Option<String>, Option<Uuid>, Option<i64>)> = sqlx::query_as(
                "SELECT type, course_id, indicator_id FROM products WHERE id = $1"
            )
            .bind(product_id)
            .fetch_optional(&state.db.pool).await?;

            if let Some((_ptype, course_id, indicator_id)) = info {
                if let Some(cid) = course_id {
                    let _ = sqlx::query(
                        "INSERT INTO user_course_enrollments (user_id, course_id, is_active, enrolled_at)
                         VALUES ($1, $2, true, NOW())
                         ON CONFLICT (user_id, course_id) DO UPDATE SET is_active = true"
                    )
                    .bind(uid).bind(cid)
                    .execute(&state.db.pool).await;
                }
                if let Some(iid) = indicator_id {
                    let _ = sqlx::query(
                        "INSERT INTO user_indicator_access (user_id, indicator_id, is_active, granted_at)
                         VALUES ($1, $2, true, NOW())
                         ON CONFLICT (user_id, indicator_id) DO UPDATE SET
                            is_active = true,
                            granted_at = COALESCE(user_indicator_access.granted_at, NOW())"
                    )
                    .bind(uid).bind(iid)
                    .execute(&state.db.pool).await;
                }
            }
        }
    }

    // Receipt / subscription-confirmation email (best-effort)
    // Webhook 200 is more important than email send.
    // ... (delegate to email service)

    Ok(())
}
```

### `GET /api/checkout/orders/:order_number` (success page polling)

```rust
async fn get_order(
    State(state): State<AppState>,
    user: User,
    Path(order_number): Path<String>,
) -> Result<Json<...>, ...> {
    let order: OrderRow = sqlx::query_as(
        "SELECT id, user_id, order_number, status,
                (subtotal * 100)::BIGINT AS subtotal_cents,
                (discount * 100)::BIGINT AS discount_cents,
                (tax * 100)::BIGINT      AS tax_cents,
                (total * 100)::BIGINT    AS total_cents,
                currency, coupon_code, billing_name, billing_email,
                completed_at, created_at
         FROM orders WHERE order_number = $1 AND user_id = $2"
    )
    .bind(&order_number).bind(user.id)
    .fetch_optional(&state.db.pool).await?
    .ok_or_else(|| not_found("Order not found"))?;

    let items: Vec<OrderItemRow> = sqlx::query_as(
        "SELECT id, product_id, plan_id, name, quantity,
                (unit_price * 100)::BIGINT AS unit_price_cents,
                (total * 100)::BIGINT AS total_cents
         FROM order_items WHERE order_id = $1"
    )
    .bind(order.id)
    .fetch_all(&state.db.pool).await?;

    Ok(Json(json!({ "order": order, "items": items })))
}
```

The frontend success page polls this endpoint until `order.status == 'completed'`. The poll exists because the Stripe success-redirect can arrive before the webhook does — the user's access is provisioned by the webhook, not by the redirect.

---

## 5. Frontend Patterns

### Cart store (Svelte 5 runes example)

```typescript
// src/lib/stores/cart.svelte.ts
export interface CartItem {
  id: string;                                   // synthetic; "product:42" or "plan:7"
  type: 'product' | 'subscription';
  product_id?: number;
  plan_id?: number;
  name: string;
  price_cents: number;
  quantity: number;
  billing_cycle?: 'monthly' | 'quarterly' | 'yearly';
}

class CartStore {
  items = $state<CartItem[]>([]);
  couponCode = $state<string | null>(null);

  add(item: CartItem) {
    const existing = this.items.find(i => i.id === item.id);
    if (existing) {
      existing.quantity += item.quantity;
    } else {
      this.items.push(item);
    }
  }

  remove(id: string) {
    this.items = this.items.filter(i => i.id !== id);
  }

  clear() {
    this.items = [];
    this.couponCode = null;
  }

  get subtotalCents(): number {
    return this.items.reduce((s, i) => s + i.price_cents * i.quantity, 0);
  }
}

export const cart = new CartStore();
```

The cart store is in-memory only. No localStorage persistence for digital goods — if the user closes the tab, the cart is gone. This is by design: a stale 6-month-old cart with a discontinued product is worse than an empty cart.

### Checkout button click

```typescript
async function startCheckout() {
  const items = cart.items.map(i => ({
    product_id: i.product_id,
    plan_id: i.plan_id,
    quantity: i.quantity,
  }));

  const res = await fetch('/api/checkout', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    credentials: 'include',
    body: JSON.stringify({
      items,
      coupon_code: cart.couponCode || undefined,
      success_path: '/checkout/success',
      cancel_path: '/checkout/cancel',
    }),
  });

  if (!res.ok) {
    const body = await res.json().catch(() => ({}));
    showError(body.error ?? 'Checkout failed');
    return;
  }

  const { checkout_url } = await res.json();
  window.location.href = checkout_url;        // Stripe-hosted page
}
```

### Coupon entry UX

```svelte
<script>
  import { cart } from '$lib/stores/cart.svelte';
  let codeInput = $state('');
  let validating = $state(false);
  let error = $state<string | null>(null);

  async function applyCoupon() {
    validating = true;
    error = null;
    // Optimistic: just attach the code. The /api/checkout endpoint validates
    // it server-side at checkout time and returns a structured error if it
    // fails. There is no separate "validate coupon" endpoint that returns
    // a discount preview — the discount is computed by Stripe.
    cart.couponCode = codeInput.trim().toUpperCase();
    validating = false;
  }

  function removeCoupon() {
    cart.couponCode = null;
    codeInput = '';
  }
</script>

{#if cart.couponCode}
  <div class="coupon-applied">
    <span>Coupon: {cart.couponCode}</span>
    <button onclick={removeCoupon}>Remove</button>
  </div>
{:else}
  <input bind:value={codeInput} placeholder="Coupon code" />
  <button onclick={applyCoupon} disabled={validating || !codeInput.trim()}>Apply</button>
{/if}

{#if error}<p class="error">{error}</p>{/if}
```

The coupon is just attached optimistically. Validation happens server-side at checkout. There is no `/api/coupons/validate` endpoint that previews the discount — Stripe computes it, and the customer sees the actual discount on the Stripe-hosted page (and again on the success page after webhook reconciliation).

### Success page polling

```svelte
<script lang="ts">
  import { onMount } from 'svelte';
  import { page } from '$app/state';

  let order = $state<any>(null);
  let status = $state<'pending' | 'completed' | 'timeout'>('pending');

  onMount(async () => {
    const orderNumber = page.url.searchParams.get('order');
    if (!orderNumber) { status = 'timeout'; return; }

    const start = Date.now();
    while (Date.now() - start < 10_000) {       // 10-second budget
      const res = await fetch(`/api/checkout/orders/${orderNumber}`, { credentials: 'include' });
      if (res.ok) {
        const data = await res.json();
        if (data.order.status === 'completed') {
          order = data.order;
          status = 'completed';
          return;
        }
      }
      await new Promise(r => setTimeout(r, 500));
    }
    status = 'timeout';                         // Webhook hasn't arrived yet; show "we're still processing" UI
  });
</script>
```

### Cancel page

Static. Links back to cart and pricing. Does NOT call any endpoint — the user hit Stripe's cancel button, no app-side state needs cleanup. The `pending` order row will be reaped by an orderly cleanup job (or just left; pending orders are a query-time non-issue when joins filter `status = 'completed'`).

---

## 6. Forbidden Patterns

These are bugs even when the code "works":

| Forbidden | Why |
|---|---|
| Client-supplied prices in the request body | Trivial bypass to `$0.01` checkout |
| Client-supplied `success_url` / `cancel_url` (not `success_path`) | Open-redirect attack vector |
| Local discount math (computing `subtotal - discount` in app code) | Two sources of truth = inevitable drift; Stripe is authoritative |
| Multiple checkout endpoints (per product type, per cart shape, per legacy variant) | Surface area for bugs and divergence — RTP Batch 5a collapsed two |
| Granting access on the success-redirect | Webhook is the only authority; redirect is UX |
| Storing card data anywhere on application servers | PCI scope, regulatory burden |
| Incrementing `coupons.usage_count` outside `handle_checkout_completed` | Double-count on retries; counts abandoned carts. RTP H-4 |
| Webhook handlers that swallow DB errors with `.ok()` or `.unwrap_or_default()` | Silent drift between Stripe and DB with no alert |
| Subscription plans with `stripe_price_id IS NULL` | Stripe is source of truth for recurring pricing — there is no fallback path |
| `(user_id, plan_id) UNIQUE` (full constraint) on `user_memberships` | Blocks re-subscription after cancellation; preserve history with partial unique on active statuses |
| `ON CONFLICT (user_id, plan_id) DO UPDATE` in the webhook | Wrong key — use `ON CONFLICT (stripe_subscription_id)` for idempotency |
| Skipping eligibility checks (lifetime ownership, sub stacking) before Stripe session creation | Customer pays for something they already have; refund support load |
| Frontend "validate coupon" endpoint that returns a discount amount | Local discount math; let Stripe compute and show on the hosted page |
| Persisting cart state in localStorage for digital goods | Stale cart with discontinued products; accidental purchases of removed items |

---

## 7. Quality Gates Before Launch

Every gate must pass before serving real users:

1. **End-to-end test in Stripe test mode.** Real Stripe Checkout Session, real test card (`4242 4242 4242 4242`), webhook arrives, entitlement provisioned, access works.
2. **Idempotency proof.** Same `checkout.session.completed` event delivered twice produces:
   - Exactly one `orders` row at `status='completed'`
   - Exactly one `user_memberships` row (or `user_products` row)
   - Coupon `usage_count` incremented by exactly 1
   Verified with Stripe CLI `stripe trigger` or webhook resend.
3. **Eligibility gates verified.** Cannot double-buy a lifetime course (returns 409). Cannot stack subscriptions on the same plan (returns 409).
4. **Coupon redemption test.** DB `total` matches Stripe `amount_total` to the cent (both stored as integer cents, compared with `==`).
5. **Min-purchase gate.** Coupon with `min_purchase_cents = 5000` rejected on a $40 cart, accepted on a $50 cart.
6. **Cancel + re-subscribe cycle.** Subscribe → cancel via Customer Portal → wait for period end → re-subscribe via fresh checkout. Database has TWO `user_memberships` rows: one `cancelled`, one `active` (preserved history).
7. **Open-redirect test.** POST `/api/checkout` with `success_path: "https://evil.com/steal"` → 400.
8. **Empty-cart test.** POST `/api/checkout` with `items: []` → 400.
9. **Subscription-without-stripe-price test.** Create a `membership_plans` row with `stripe_price_id = NULL`, attempt checkout → 422.
10. **Coupon usage_count back-fill check.** Run `SELECT id, usage_count, (SELECT COUNT(*) FROM orders WHERE coupon_id = coupons.id AND status = 'completed') AS expected FROM coupons` — every row should have `usage_count = expected`.
11. **`pnpm check` 0/0, `cargo check` clean, `cargo clippy` clean.**

---

## 8. Glossary

| Term | Definition |
|---|---|
| **Cart** | Transient client-side construct holding `CartItem[]` + optional coupon code. Dies on tab close. |
| **Checkout intent** | The act of POSTing `/api/checkout`. Creates a `pending` order. May or may not result in payment. |
| **Order** | Application-side record of a checkout intent. `pending → completed` only via webhook. |
| **Order item** | One line in an order: a product or a plan, with quantity and snapshotted name/price. |
| **Eligibility check** | Pre-Stripe-session validation that the user is actually allowed to buy what they're trying to buy (no duplicate lifetime, no stacked subs). DB reads only. |
| **Stripe Checkout Session** | Short-lived Stripe-hosted page for collecting payment. ID like `cs_test_...`. The application's order references it via `stripe_session_id`. |
| **Webhook reconciliation** | The process by which `handle_checkout_completed` overwrites the order's `subtotal/discount/total` columns with the actually-charged amounts retrieved from Stripe. |
| **Access grant chain** | The sequence of INSERTs in the webhook handler that mark a user as owning a product / enrolled in a course / having access to an indicator / subscribed to a plan. All idempotent. |
| **Coupon** | DB row mirroring a Stripe Coupon. Stripe owns the math; DB owns admin metadata + `usage_count`. |
| **Promotion code** | Customer-typed code that maps to a Stripe Coupon. Surfaced via `allow_promotion_codes: true` when no server-attached coupon. |
| **Single-endpoint discipline** | The rule that there is exactly one `/api/checkout`, and it handles every cart shape. |
| **Source-of-truth-for-coupon-usage** | The `handle_checkout_completed` webhook handler. The only place `coupons.usage_count` is incremented in code. |

---

*End of Checkout & Cart Standard v1.0.*
