# Checkout & Cart — Prompt-grade

Long form: `../checkout/CHECKOUT_AND_CART_STANDARD.md`. Pair with `prompts/payments.md` (this file owns the cart/order layer; payments.md owns Stripe + webhooks).

---

## Rules

1. ONE canonical checkout endpoint: `POST /api/checkout`. Handles one-time products, subscriptions, mixed carts. No per-product variants.
2. Cart is transient. Client-side store or short-TTL draft order. No persistent shopping for digital goods.
3. Server validates every line item. Client supplies product_id / plan_id; server fetches name + price + stripe_price_id from DB.
4. Subscriptions REQUIRE `membership_plans.stripe_price_id IS NOT NULL`. Reject 422 otherwise.
5. Eligibility checked server-side BEFORE Stripe session creation:
   - Already owns lifetime product (`user_products` row exists) → 409 Conflict.
   - Already has active subscription on same plan (`user_memberships` with `status IN ('active','trialing','past_due')`) → 409 Conflict.
6. Coupons validated server-side and attached to Stripe via `discounts: [{coupon: stripe_coupon_id}]`. Local discount math forbidden.
7. Order rows created at checkout-session-creation with `status='pending'`. ONLY the webhook handler transitions to `status='completed'`.
8. Coupon `usage_count` incremented in EXACTLY one place: `handle_checkout_completed` webhook. Never at order-create. Never abandoned-cart.
9. `success_url` and `cancel_url` built server-side. Client supplies `success_path` / `cancel_path` (must start with `/`); server prepends `app_url`. Open-redirect protection.
10. Order + order_items writes wrapped in single `BEGIN ... COMMIT`. COMMIT before external Stripe API call.
11. Money is integer cents at code boundary. NUMERIC(10,2) at rest; convert at SQL boundary `(price * 100)::BIGINT AS price_cents`.
12. Webhook upserts `user_memberships` ON CONFLICT (`stripe_subscription_id`) — NOT (`user_id`, `plan_id`). Re-subscriptions create new history rows.
13. Min-purchase coupon gate enforced in cents BEFORE Stripe attachment. Stripe Coupons can't gate on order subtotal.
14. Frontend coupon UX is optimistic: attach the code to the cart, validate at checkout time. No `/api/coupons/validate` discount preview endpoint.

---

## Schema

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    order_number VARCHAR(50) UNIQUE NOT NULL,        -- "ORD-20260429-A1B2C3D4"
    status VARCHAR(20) DEFAULT 'pending',            -- pending|completed|failed|refunded|cancelled
    subtotal DECIMAL(10,2) NOT NULL DEFAULT 0,
    discount DECIMAL(10,2) NOT NULL DEFAULT 0,
    tax DECIMAL(10,2) NOT NULL DEFAULT 0,
    total DECIMAL(10,2) NOT NULL DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    payment_provider VARCHAR(50),
    payment_intent_id VARCHAR(255),
    stripe_session_id VARCHAR(255),
    coupon_id BIGINT,
    coupon_code VARCHAR(50),
    billing_name VARCHAR(255),
    billing_email VARCHAR(255),
    billing_address JSONB,
    metadata JSONB,
    completed_at TIMESTAMPTZ,
    refunded_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_number ON orders(order_number);
CREATE INDEX idx_orders_status ON orders(status);
CREATE UNIQUE INDEX uq_orders_stripe_session ON orders(stripe_session_id) WHERE stripe_session_id IS NOT NULL;

CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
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

CREATE TABLE user_memberships (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    plan_id BIGINT NOT NULL REFERENCES membership_plans(id) ON DELETE CASCADE,
    starts_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    cancelled_at TIMESTAMPTZ,
    status VARCHAR(20) DEFAULT 'pending',
    payment_provider VARCHAR(50),
    stripe_subscription_id VARCHAR(255),
    stripe_customer_id VARCHAR(255),
    current_period_start TIMESTAMPTZ,
    current_period_end TIMESTAMPTZ,
    cancel_at_period_end BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_user_memberships_user ON user_memberships(user_id);
CREATE INDEX idx_user_memberships_status ON user_memberships(status);

-- KEY: only one ACTIVE per (user, plan); cancelled rows preserved for history
CREATE UNIQUE INDEX uq_user_memberships_active_plan
    ON user_memberships(user_id, plan_id)
    WHERE status IN ('active', 'trialing', 'past_due');

-- Idempotency for retried checkout.session.completed
CREATE UNIQUE INDEX uq_user_memberships_stripe_subscription
    ON user_memberships(stripe_subscription_id)
    WHERE stripe_subscription_id IS NOT NULL;

CREATE TABLE coupons (
    id BIGSERIAL PRIMARY KEY,
    code VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    discount_type VARCHAR(20) NOT NULL,              -- 'percent' | 'fixed'
    discount_value DECIMAL(10,2) NOT NULL,
    min_purchase DECIMAL(10,2),
    max_discount DECIMAL(10,2),
    usage_limit INTEGER,
    usage_count INTEGER NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT true,
    starts_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    applicable_products JSONB,
    applicable_plans JSONB,
    stripe_coupon_id TEXT,                           -- "co_..."
    duration TEXT NOT NULL DEFAULT 'once',           -- 'once'|'forever'|'repeating'
    duration_in_months INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT coupons_duration_valid CHECK (duration IN ('once','forever','repeating')),
    CONSTRAINT coupons_duration_in_months_required CHECK (
        (duration = 'repeating' AND duration_in_months IS NOT NULL AND duration_in_months > 0)
        OR (duration <> 'repeating' AND duration_in_months IS NULL)
    )
);
CREATE INDEX idx_coupons_code ON coupons(code);
CREATE INDEX idx_coupons_stripe_coupon_id ON coupons(stripe_coupon_id) WHERE stripe_coupon_id IS NOT NULL;

CREATE TABLE user_products (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    product_id BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    purchased_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    order_id BIGINT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, product_id)
);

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

---

## Endpoint contract: `POST /api/checkout`

**Request:**
```json
{
  "items": [
    { "product_id": 42, "quantity": 1 },
    { "plan_id": 7 }
  ],
  "coupon_code": "WELCOME50",
  "billing_name": "...",
  "billing_email": "...",
  "billing_address": {...},
  "success_path": "/checkout/success",
  "cancel_path": "/checkout/cancel"
}
```

**Server flow (every step in order):**

1. `User` extractor authenticates the request.
2. Reject if `items` is empty (400 "Cart is empty").
3. For each item:
   - If `product_id`: SELECT (id, name, price_cents) WHERE id=? AND is_active=true. Reject 404 on miss.
     - Eligibility: `EXISTS(SELECT 1 FROM user_products WHERE user_id=? AND product_id=?)` → 409 Conflict on hit.
     - Compute `line_total_cents = price_cents.saturating_mul(qty)`. Add to `subtotal_cents` (saturating).
   - If `plan_id`: SELECT (id, name, price_cents, stripe_price_id, billing_cycle) WHERE id=? AND is_active=true. Reject 404 on miss.
     - Reject 422 if `stripe_price_id IS NULL`.
     - Eligibility: `EXISTS(... user_memberships WHERE user_id=? AND plan_id=? AND status IN ('active','trialing','past_due'))` → 409 Conflict on hit.
     - Add `price_cents` to `subtotal_cents`.
4. If `coupon_code`: SELECT (id, stripe_coupon_id, is_active, expires_at, usage_limit, usage_count, min_purchase_cents) WHERE UPPER(code)=UPPER(?). Reject with specific message: not found / not active / expired / limit reached / not mirrored to Stripe. Then enforce `min_purchase_cents` against `subtotal_cents` (cents comparison).
5. Generate `order_number = "ORD-YYYYMMDD-XXXXXXXX"` (uppercase first 8 of UUIDv4).
6. BEGIN transaction:
   - INSERT orders (status='pending', subtotal=$cents/100.0, discount=0, tax=0, total=$cents/100.0, billing_*, coupon_id, coupon_code).
   - For each line_item: INSERT order_items (product_id XOR plan_id, name, quantity, unit_price=$cents/100.0, total=$cents/100.0).
   - **Do NOT increment `coupons.usage_count` here.** That happens in the webhook only.
   - COMMIT.
7. Validate `success_path.starts_with('/')` and `cancel_path.starts_with('/')`. Reject 400 otherwise.
8. Build URLs server-side: `success_url = format!("{}{}?order={}", app_url, success_path, order_number)`; `cancel_url = format!("{}{}", app_url, cancel_path)`.
9. Build Stripe `line_items[]`: subscriptions use `price_id` (from DB); one-time use ad-hoc `price_data` (name + amount + currency).
10. Build `CheckoutConfig`:
   - `customer_email`: input.billing_email or user.email
   - `metadata`: `{order_id, order_number, user_id}`
   - `allow_promotion_codes`: `discounts.is_empty()` (mutually exclusive with server-attached coupon)
   - `discounts`: `[DiscountSpec { coupon: stripe_coupon_id }]` if coupon, else `[]`
   - `billing_address_collection: true`
11. Call Stripe `create_checkout_session(config)`. On Bad Gateway, 502 (the order is already persisted; user can retry).
12. UPDATE orders SET stripe_session_id = ? WHERE id = ?  (single statement, OK outside the tx).
13. Return JSON with `order_id`, `order_number`, `line_items`, `subtotal_cents`, `total_cents`, `stripe_session_id`, `checkout_url`, `success_url`, `cancel_url`.

---

## Webhook handler: `handle_checkout_completed`

Called from `prompts/payments.md` webhook dispatcher.

1. Extract checkout session from event. Get `order_id` and `user_id` from `event.metadata` (set at checkout-session creation).
2. **Re-fetch the session** from Stripe with `expand[]=total_details.breakdown.discounts.discount.coupon` to get the actually-charged amounts and the human-readable promotion code.
3. Reconcile order amounts:
   ```sql
   UPDATE orders SET status='completed', payment_provider='stripe', payment_intent_id=$1,
                     subtotal=$3::BIGINT/100.0, discount=$4::BIGINT/100.0, total=$5::BIGINT/100.0,
                     coupon_code=COALESCE($6, coupon_code),
                     completed_at=NOW(), updated_at=NOW()
   WHERE id=$2
   ```
4. If `session.subscription` is set and `user_id` is known:
   - Get subscription details from Stripe.
   - Look up `plan_id` from `order_items` where `plan_id IS NOT NULL`.
   - Upsert `user_memberships`:
     ```sql
     INSERT INTO user_memberships (user_id, plan_id, starts_at, status, payment_provider,
         stripe_subscription_id, stripe_customer_id, current_period_start, current_period_end,
         cancel_at_period_end, created_at, updated_at)
     VALUES (?, ?, NOW(), 'active', 'stripe', ?, ?, ?, ?, false, NOW(), NOW())
     ON CONFLICT (stripe_subscription_id) DO UPDATE SET
         status='active',
         current_period_start=EXCLUDED.current_period_start,
         current_period_end=EXCLUDED.current_period_end,
         updated_at=NOW()
     ```
5. **Increment coupon usage_count (single source of truth):**
   ```sql
   UPDATE coupons SET usage_count = usage_count + 1, updated_at = NOW()
   WHERE id = (SELECT coupon_id FROM orders WHERE id = $1)
   ```
6. Access grant chain (per product in order_items):
   - INSERT user_products ON CONFLICT (user_id, product_id) DO UPDATE.
   - SELECT product type / course_id / indicator_id from products WHERE id=?
   - If course_id: INSERT user_course_enrollments ON CONFLICT (user_id, course_id) DO UPDATE SET is_active=true.
   - If indicator_id: INSERT user_indicator_access ON CONFLICT (user_id, indicator_id) DO UPDATE SET is_active=true, granted_at=COALESCE(...).
7. Send subscription-confirmation OR receipt email (best-effort; webhook 200 > email send).

---

## Other endpoints

**`GET /api/checkout/orders/:order_number`:** authenticated → SELECT order WHERE order_number=? AND user_id=user.id (404 on miss); SELECT order_items WHERE order_id=?; return both. Used by success page polling.

**`GET /api/checkout/orders`:** authenticated → SELECT orders WHERE user_id=user.id ORDER BY created_at DESC. Order history.

**`POST /api/admin/coupons` (create):** AdminUser → validate inputs (discount_type, duration, duration_in_months when repeating) → call Stripe `Coupon::create({ percent_off | amount_off, duration, duration_in_months })` → INSERT coupons row referencing new `stripe_coupon_id`. On Stripe success + DB failure, delete the orphan Stripe coupon to keep stores in sync.

---

## Frontend patterns

**Cart store (Svelte 5 runes):**
```typescript
class CartStore {
  items = $state<CartItem[]>([]);
  couponCode = $state<string | null>(null);

  add(item: CartItem) {
    const existing = this.items.find(i => i.id === item.id);
    if (existing) existing.quantity += item.quantity;
    else this.items.push(item);
  }
  remove(id: string) { this.items = this.items.filter(i => i.id !== id); }
  clear() { this.items = []; this.couponCode = null; }
  get subtotalCents(): number {
    return this.items.reduce((s, i) => s + i.price_cents * i.quantity, 0);
  }
}
export const cart = new CartStore();
```

In-memory only. No localStorage (stale carts with discontinued products = bad UX).

**Checkout button:**
```typescript
async function startCheckout() {
  const res = await fetch('/api/checkout', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    credentials: 'include',
    body: JSON.stringify({
      items: cart.items.map(i => ({ product_id: i.product_id, plan_id: i.plan_id, quantity: i.quantity })),
      coupon_code: cart.couponCode || undefined,
      success_path: '/checkout/success',
      cancel_path: '/checkout/cancel',
    }),
  });
  if (!res.ok) { showError(...); return; }
  const { checkout_url } = await res.json();
  window.location.href = checkout_url;
}
```

**Coupon UX:** input + "Apply" button → optimistically `cart.couponCode = code.trim().toUpperCase()`. No discount preview. Validation happens at server-side checkout time; on Stripe-hosted page customer sees actual discount.

**Success page:** polls `GET /api/checkout/orders/:order_number` every 500ms for up to 10s, until `data.order.status === 'completed'`. After timeout, show "still processing, you'll receive an email" UI.

**Cancel page:** static. Links back to cart and pricing. No backend call.

---

## Forbidden

- ❌ Client-supplied prices in the request body.
- ❌ Client-supplied `success_url` / `cancel_url` (only `success_path` / `cancel_path`, validated).
- ❌ Local discount math anywhere in app code.
- ❌ Multiple checkout endpoints.
- ❌ Granting access on the success-redirect (webhook is the only authority).
- ❌ Storing card data on application servers.
- ❌ Incrementing `coupons.usage_count` outside `handle_checkout_completed`.
- ❌ Webhook handlers swallowing DB errors with `.ok()` or `.unwrap_or_default()`.
- ❌ Subscriptions with `stripe_price_id IS NULL`.
- ❌ Full unique constraint `(user_id, plan_id)` on `user_memberships` (use partial unique on active statuses + full unique on stripe_subscription_id).
- ❌ Skipping eligibility checks before Stripe session creation.
- ❌ Frontend "validate coupon" endpoint that returns a discount amount.
- ❌ Persisting cart state in localStorage for digital goods.

---

## Done when

- [ ] End-to-end test in Stripe test mode: real session, test card `4242 4242 4242 4242`, webhook arrives, `orders.status='completed'`, entitlement provisioned, access works.
- [ ] Idempotency proof: same `checkout.session.completed` delivered twice → exactly one orders row at completed, exactly one user_memberships row, coupon usage_count incremented by exactly 1.
- [ ] Eligibility gates: cannot double-buy a lifetime course (returns 409); cannot stack subscriptions on same plan (returns 409).
- [ ] Coupon redemption: DB `total` matches Stripe `amount_total` to the cent (both stored as integer cents, compared with `==`).
- [ ] Min-purchase: coupon with `min_purchase_cents=5000` rejected on $40 cart, accepted on $50 cart.
- [ ] Cancel + re-subscribe cycle: subscribe → cancel via Customer Portal → wait for period end → re-subscribe via fresh checkout. DB has TWO `user_memberships` rows: one cancelled, one active.
- [ ] Open-redirect test: POST `/api/checkout` with `success_path: "https://evil.com/steal"` → 400.
- [ ] Empty-cart test: POST `/api/checkout` with `items: []` → 400.
- [ ] Subscription-without-stripe-price: create plan with `stripe_price_id=NULL`, attempt checkout → 422.
- [ ] Coupon usage_count back-fill check: `SELECT id, usage_count, (SELECT COUNT(*) FROM orders WHERE coupon_id=coupons.id AND status='completed') AS expected FROM coupons` — every row `usage_count = expected`.
- [ ] `pnpm check` 0/0, `cargo check` clean, `cargo clippy` clean.
