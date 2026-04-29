# Authentication & Session Standard

**Version:** 1.1
**Status:** Canonical — applies to all current and future projects
**Owner:** Billy Ribeiro
**Last updated:** 2026-04-29

This document defines the single correct way to build user authentication, session management, and role-based access control. Every rule below was either proven correct in production-grade code (Revolution Trading Pros, post-PR-#570) or derived from a specific failure mode I have personally seen.

If a project deviates from this standard, the deviation must be justified in writing in the project's `CLAUDE.md` and approved before code is written. When AI agents implement these patterns, hand them this file directly — do not paraphrase the rules.

Examples use SvelteKit + Rust/Axum + Postgres + Redis (the default stack). Principles transfer to any stack — the rules are stack-portable, only the syntax changes.

Pair with: [`payments/PAYMENTS_ARCHITECTURE_STANDARD.md`](../payments/PAYMENTS_ARCHITECTURE_STANDARD.md), [`checkout/CHECKOUT_AND_CART_STANDARD.md`](../checkout/CHECKOUT_AND_CART_STANDARD.md). Read all three together for any project that handles paid users.

---

## Provenance

This standard was hardened against a real adversarial audit (`AUTH_AUDIT.md`, 2026-04-27) and a real fix-pass (RTP PR #570, 2026-04-29). The fix-pass closed 13 of 14 audit gaps, including: OAuth tokens leaking via URL query strings, frontend decoding JWTs without verification, password reset failing to invalidate sessions, JWT blacklist failing open, coupon-counter double-increments, and a half-built impersonation footgun. Every rule here cites either:

- A passing test, or
- A line of code that demonstrably implements it correctly, or
- A real failure mode that occurred when the rule was violated.

If you read a rule below and think "do we really need this?" — read the linked failure mode in the `AUTH_AUDIT.md` archived report from RTP. The answer is yes.

---

## 1. First Principles (Non-Negotiable)

Every design decision below derives from these. Violating any is a bug.

1. **JWTs are short-lived; refresh tokens rotate; sessions are server-revocable.** Access tokens live ≤ 1 hour. Refresh tokens live ≤ 7 days and rotate on every use. The server can invalidate any session immediately (ban, password reset, "log me out everywhere") without waiting for a token to expire.

2. **Passwords are hashed with Argon2id using OWASP-2024 parameters.** Memory ≥ 64 MiB, iterations ≥ 3, parallelism ≥ 4, output ≥ 32 bytes. Bcrypt is acceptable only for legacy hash verification during migration off a prior platform; new hashes are always Argon2id. On every successful login against a bcrypt hash, silently re-hash to Argon2id and overwrite the column. MD5, SHA-1, SHA-256-of-password are forbidden.

3. **Email verification gates sensitive operations.** Unverified accounts cannot log in (with one narrow privileged-role exception that is audit-logged). Unverified accounts cannot purchase, post, or perform any action with downstream cost or trust implications.

4. **Rate limiting fails closed.** On any auth-adjacent endpoint (login, register, forgot-password, reset-password, resend-verification), if the rate-limit store is unreachable, the request is rejected with `503 Service Unavailable`. A Redis outage must not become a free pass for brute force or enumeration.

5. **Authorization is enforced by request extractors, not by inline role checks in handler bodies.** A handler that requires admin takes an `AdminUser` parameter; the framework rejects the request before the handler body runs. There is no `if !is_admin { return 403 }` scattered through endpoint code. Granting privileged roles (`super_admin`, `developer`) requires the actor to *be* `super_admin`, enforced inline at the role-change site AND audited via `security_events`.

6. **Role hierarchy is least-privilege by default.** New users get `user`. `admin` is granted manually. `super_admin` is granted only by an existing `super_admin`. `developer` is a deploy-time-only role; no path through the admin UI grants it without super-admin authorization.

7. **Every privileged action writes a `security_events` row.** Role changes, bans, comp grants, refunds, password resets, MFA disabling — all logged with actor ID, target user ID, and a JSON `details` payload. The audit log is append-only: no UPDATE, no DELETE, ON DELETE CASCADE on `users` is broken to `SET NULL` to preserve the trail.

8. **Token-type segregation is enforced at the JWT layer.** The `token_type` claim is one of `"access"` or `"refresh"`. The verifier is called with the expected type; a refresh token presented as a bearer access token is rejected, and vice versa. The signing algorithm is pinned at verification time (HS256 in single-service stacks; RS256/EdDSA when multiple services need to verify).

9. **The frontend never trusts a JWT it hasn't validated server-side.** No client-side decode-and-trust. No `JSON.parse(atob(jwt.split('.')[1]))` fallbacks. No "if the API is down, decode the cookie locally and proceed." The session is established only by an authenticated API call (`GET /me`); on API failure for protected routes, redirect to login.

10. **Tokens never travel in URL query strings.** Not in OAuth callbacks. Not in email links (use a single-use one-time token instead, then exchange server-side for a session cookie). URLs land in CDN logs, browser history, Referer headers, and analytics tools — anything that ever sees a URL ever sees the token. JWTs go in `httpOnly Secure SameSite=Lax` cookies, set server-side on the response.

11. **Production startup is fail-fast on misconfiguration.** Boot panics if any required secret is missing, looks like a placeholder, or fails a prefix check (Stripe `sk_live_`, JWT length ≥ 32, no `replace-me` substrings). A misconfigured deploy crashes loudly; it does not serve a single request.

---

## 2. Architecture Overview

### Roles in this system

```
┌─────────────────┐         ┌────────────────────┐         ┌──────────────┐
│                 │         │                    │         │              │
│  Postgres       │         │   API server       │         │  Browser     │
│  (durable user, │◀───────▶│   (issues JWTs,    │◀───────▶│  (httpOnly   │
│   audit log,    │         │    enforces RBAC)  │         │   cookies)   │
│   verification  │         │                    │         │              │
│   tokens)       │         └─────────┬──────────┘         │              │
│                 │                   │                    │              │
└─────────────────┘                   ▼                    └──────────────┘
                              ┌──────────────┐
                              │   Redis      │
                              │ (sessions,   │
                              │  rate limits,│
                              │  blacklists, │
                              │  user cache) │
                              └──────────────┘
```

### What lives where

**In Postgres (durable):**
- `users` — identity, password hash, role, `is_active`, `email_verified_at`
- `email_verification_tokens` — hashed token, 24h TTL
- `password_resets` — hashed token, 1h TTL
- `oauth_states` — CSRF state, PKCE verifier, nonce, 10-min TTL
- `oauth_audit_log` — every link/unlink/login/register via OAuth
- `security_events` — all privileged actions

**In Redis (volatile, fast):**
- Server-side sessions: `session:<random_id>` → `{user_id, email, created_at}`
- User cache: `user:<id>` → JSON; busted on ban, role change, password reset
- Token blacklist: `blacklist:<sha256(token)>` → `1`, with TTL = remaining token validity
- Rate-limit counters: `login_attempts:<email>`, `ratelimit:<bucket>:<ip>`
- Per-user session index: `user_sessions:<user_id>` → SET of session IDs (used by `logout-all` and ban)

**In the browser:**
- `httpOnly Secure SameSite=Lax` cookies for `access_token`, `refresh_token`, `session_id`. Set by the API server on login or by the SSR proxy on cookie-translating requests.
- An in-memory user store holding the `User` object returned by `GET /me`. Never the raw JWT.
- No `localStorage` tokens. No client-side JWT decode.

### JWT structure

| Claim | Type | Purpose |
|---|---|---|
| `sub` | i64 | User ID |
| `iat` | i64 | Issued at (unix seconds) |
| `exp` | i64 | Expiration (unix seconds) |
| `token_type` | string | `"access"` or `"refresh"` — enforced by the verifier |

**Algorithm:** HS256 (single-service deployments) or RS256/EdDSA (multi-service). **Pinned at verification time.** Never `Validation::default()` — that allows algorithm-confusion attacks (`alg: none`, RS256-vs-HS256 swap).

**Header:** Default. No custom `kid` unless you operate a JWKS endpoint; if you do, validate `kid` against an allowlist before lookup.

### Token lifetimes

| Token | TTL | Where stored | Rotated when |
|---|---|---|---|
| Access | **1 hour** (max) | `httpOnly` cookie + `Authorization: Bearer` header | Every refresh |
| Refresh | **7 days** | `httpOnly` cookie | Every successful refresh (rotation) |
| Email verification | 24 hours | DB row (SHA-256 hash) | Single-use; deleted on consumption |
| Password reset | 1 hour | DB row (SHA-256 hash) | Single-use; deleted on consumption |
| OAuth state | 10 minutes | DB row | Single-use; `used_at` stamped on callback |
| MFA challenge (if used) | 5 minutes | JWT, scope=`mfa` | Single-use |

**Why 1 hour for access:** A stolen access token is useful for that window. 24 hours is too long for sites holding PII or payments. Anything shorter than 15 minutes burns refresh requests with no real benefit.

### Refresh-token rotation contract

On every `POST /auth/refresh`:

1. Verify the presented refresh token's signature and that `token_type == "refresh"`.
2. SHA-256-hash the presented token; check the Redis blacklist.
   - **Hit → reuse detected.** Per RFC 6749 §10.4 and OAuth 2.0 BCP: invalidate **every active session for this user** (chain invalidation), return 401, force re-login on every device.
3. Verify the user still exists (`SELECT id FROM users WHERE id = :sub`).
4. Issue a new access token AND a new refresh token (both rotate).
5. Blacklist the OLD refresh token's hash with TTL = `min(remaining_validity, 7 days)`.
6. Return the new tokens.

A blacklist write failing should be logged but not block refresh — the worst case is a window where a stolen token could be replayed once before the next refresh would catch it.

### Server-side session invalidation (Redis)

Every login creates a Redis session (`session:<random_id>`) AND inserts the session ID into a per-user index (`user_sessions:<user_id>`). Three operations invalidate sessions:

1. **`POST /auth/logout`** — invalidates the specific session AND blacklists the current access token's hash.
2. **`POST /auth/logout-all`** — iterates `user_sessions:<user_id>` and deletes every session.
3. **Ban + password reset** — bumps `is_active = false` (ban) or rotates `password_hash` (reset), then calls `invalidate_all_user_sessions(user_id)` AND `invalidate_user_cache(user_id)`. The auth middleware checks `is_active` on every request after fetching the user from DB, so banned users are kicked out immediately, not just on token expiry.

### JWT blacklist failure mode

The auth middleware checks `redis.is_token_blacklisted(sha256(token))` on every authenticated request. **Failure mode is fail-closed:** a Redis `Err` returns 401 to the client. Rationale: a Redis outage during a logout/ban window would otherwise leave the just-revoked token usable. The frontend's existing 401-then-refresh-then-re-auth flow handles UX gracefully.

The only branch that proceeds without a blacklist check is when `state.services.redis` is `None` — i.e., Redis is genuinely not configured. That's a development-time scenario; production-time is caught by the startup assertion that requires Redis configured when `ENVIRONMENT=production`.

### Password reset flow

```
1. User: POST /auth/forgot-password { email }
   - Per-IP rate limit: 3 / hour, fail-closed
   - DB lookup; if found, delete any existing password_resets row for this email
   - Generate (raw_token, sha256_token) — 64 chars, ~380 bits entropy
   - INSERT password_resets (email, sha256_token, expires_at = NOW() + 1 hour)
   - Send email with raw_token in the link
   - ALWAYS return generic message ("if your email is registered, check your inbox")

2. User clicks link: POST /auth/reset-password { email, token, password, password_confirmation }
   - Per-IP rate limit: 5 / hour, fail-closed
   - Verify password === password_confirmation
   - Validate password strength (Argon2id input policy)
   - Hash the supplied token; SELECT * FROM password_resets WHERE token = :hash AND email = :email AND expires_at > NOW()
   - If miss → 422 generic error
   - UPDATE users SET password_hash = :argon2id_hash WHERE email = :email
   - DELETE FROM password_resets WHERE id = :reset_id  (single-use)
   - Look up user_id by email
   - redis.invalidate_all_user_sessions(user_id)  (best-effort, log on Err)
   - redis.invalidate_user_cache(user_id)         (best-effort, log on Err)
   - INSERT security_events (user_id, 'password_reset', 'authentication', 'high', '{}')
   - Return success
```

**The session-invalidation step is required, not optional.** Without it, a thief holding the user's stolen access or refresh token survives the password reset for the rest of the token's TTL — the user thinks they're safe, they aren't. (This was AUTH_AUDIT M-8 / RTP PR #570 fix H-2.)

**Storage rule:** the database stores the SHA-256 hash of the token, never the token itself. If the DB is dumped, the dump is useless for impersonation.

### Email verification flow

```
1. POST /auth/register
   - Per-IP rate limit: 5 / 15min, fail-closed
   - Validate password strength
   - Check email not taken
   - Hash password (Argon2id)
   - BEGIN TRANSACTION
   - INSERT users (email_verified_at = NULL, is_active = true)
   - DELETE FROM email_verification_tokens WHERE user_id = :id  (defensive)
   - Generate (raw_token, sha256_token), 64 chars
   - INSERT email_verification_tokens (user_id, sha256_token, expires_at = NOW() + 24h)
   - COMMIT
   - Send welcome email + verification email with raw_token in link
   - Return { message: "check your email", requires_verification: true }
   - DO NOT issue tokens yet — user must verify first

2. GET /auth/verify-email?token=...
   - Hash supplied token; SELECT id, user_id FROM email_verification_tokens
     WHERE token = :hash AND expires_at > NOW()
   - If miss → 400
   - UPDATE users SET email_verified_at = NOW() WHERE id = :user_id
   - DELETE FROM email_verification_tokens WHERE id = :token_id  (single-use)
   - Return success message; redirect frontend to /login

3. POST /auth/resend-verification { email }
   - Find user. ALWAYS return identical generic message for ALL three cases:
     (a) unknown email, (b) known but already verified, (c) known and unverified.
     NEVER differentiate — that leaks both email existence AND verification state.
   - In case (c) only: delete existing tokens, generate new one, send email
```

### MFA / TOTP integration

If the project requires MFA:

```
- users.mfa_enabled BOOLEAN
- user_mfa_secrets (user_id PK, secret_encrypted TEXT, backup_codes_hashed TEXT[])
- mfa_attempts (user_id, ip, attempted_at) — for per-user rate limit (5/15min)

Login flow becomes:
  1. password verified OK
  2. if user.mfa_enabled → return 200 { mfa_required: true, mfa_token: <short-lived JWT, 5 min, scope=mfa> }
  3. Frontend shows TOTP input → POST /auth/mfa/verify { mfa_token, code }
  4. Backend validates TOTP (RFC 6238, 30s period, ±1 step skew)
  5. Issue real access + refresh tokens
```

Backup codes: 10 single-use codes generated at MFA setup; each Argon2-hashed in the DB; consumed on use.

**If MFA is scaffolded but not wired into login, MFA is OFF.** Half-implemented MFA is worse than no MFA — users believe they're protected when they aren't.

### OAuth integration (Google, Apple)

| Provider | State | PKCE | Nonce | ID-token validation |
|---|---|---|---|---|
| Google | Required | Required (S256) | Optional | Verify ID token signature against Google's JWKS |
| Apple | Required | Recommended | **Required** | Verify ID token signature against Apple's JWKS; check nonce |

```
1. GET /oauth/google → generate (state, code_verifier);
   INSERT oauth_states (state, provider, code_verifier, expires_at = NOW() + 10min);
   redirect to https://accounts.google.com/o/oauth2/v2/auth?...&state=...&code_challenge=...

2. Provider → GET /oauth/google/callback?code=...&state=...
   - SELECT FROM oauth_states WHERE state = :state AND used_at IS NULL AND expires_at > NOW()
   - UPDATE oauth_states SET used_at = NOW() WHERE id = :id  (single-use)
   - Exchange code + code_verifier for provider tokens
   - Verify ID token signature against provider's JWKS (NEVER skip this)
   - Find or create local user; INSERT oauth_audit_log
   - Issue our own access + refresh tokens

3. Return tokens to frontend.
   FORBIDDEN: passing tokens in URL query string (?token=...&refresh_token=...).
   They appear in CDN logs, browser history, Referer headers, analytics.
   REQUIRED: return an axum::response::Response (NOT Redirect alone) with
   Set-Cookie headers for access_token, refresh_token, session_id, then
   issue a 302 to /auth/callback?provider=google with NO sensitive params.
   The frontend confirms session via GET /me.
```

(The cookies-on-redirect pattern is RTP PR #570 fix C-1. Before the fix, the callback URL contained the JWTs and they leaked into Cloudflare access logs.)

---

## 3. Database Schema

### `users`

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,    -- Argon2id encoded string
    role VARCHAR(50) NOT NULL DEFAULT 'user',
    is_active BOOLEAN NOT NULL DEFAULT true, -- false = banned/deactivated
    email_verified_at TIMESTAMPTZ,           -- NULL = unverified
    avatar_url VARCHAR(500),
    mfa_enabled BOOLEAN NOT NULL DEFAULT false,

    -- Optional integrations:
    stripe_customer_id VARCHAR(255),         -- created lazily on first checkout
    google_id VARCHAR(255) UNIQUE,           -- nullable; populated on OAuth link
    apple_id VARCHAR(255) UNIQUE,            -- nullable; populated on OAuth link
    oauth_provider VARCHAR(50),              -- last provider used to link
    oauth_linked_at TIMESTAMPTZ,
    oauth_metadata JSONB DEFAULT '{}',

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_active ON users(is_active) WHERE is_active = false;
```

**Why each column:**
- `is_active` — banned/deactivated flag. Default TRUE; checked on every authenticated request by the auth middleware. (RTP PR #570 H-6: ban now invalidates Redis sessions AND middleware checks `is_active` — belt and braces.)
- `email_verified_at` — TIMESTAMPTZ, not BOOLEAN, so we always know *when* verification happened.
- `password_hash` — encoded Argon2id string in PHC format: `$argon2id$v=19$m=65536,t=3,p=4$...`. Bcrypt (`$2b$`, `$2y$`, `$2a$`) is acceptable for legacy verification only and gets silently re-hashed to Argon2id on successful login.
- `mfa_enabled` — BOOLEAN. Detail (secret, backup codes) lives in `user_mfa_secrets`.
- `stripe_customer_id` — nullable. Created on first paid action, not at registration. Saves Stripe API calls for users who never pay.
- `oauth_*` — nullable; only set when user links a provider. A user can register password-only and never touch OAuth.

### `email_verification_tokens`

```sql
CREATE TABLE email_verification_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(64) NOT NULL UNIQUE,       -- SHA-256 hex of the raw token
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_email_verification_user ON email_verification_tokens(user_id);
CREATE INDEX idx_email_verification_token ON email_verification_tokens(token);
CREATE INDEX idx_email_verification_expires ON email_verification_tokens(expires_at);
```

UUID id avoids enumerable BIGSERIAL. The stored `token` is the SHA-256 hash of the raw token; the raw token only exists in the email link. Single-use enforced by `DELETE` on consumption.

### `password_resets`

```sql
CREATE TABLE password_resets (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    token VARCHAR(64) NOT NULL,              -- SHA-256 hex
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_password_resets_email ON password_resets(email);
CREATE INDEX idx_password_resets_token ON password_resets(token);
```

Keyed by `email` rather than `user_id` — defensive (a reset can be requested for an email that exists in some legacy table). Single-use enforced by DELETE on consumption. The forgot-password handler deletes all existing tokens for that email before inserting a new one (only one outstanding reset at a time).

### `oauth_states`

```sql
CREATE TABLE oauth_states (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    state VARCHAR(255) UNIQUE NOT NULL,
    provider VARCHAR(50) NOT NULL,
    redirect_uri TEXT,
    code_verifier VARCHAR(128),              -- PKCE
    nonce VARCHAR(255),                      -- Apple ID-token validation
    created_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ DEFAULT (NOW() + INTERVAL '10 minutes'),
    used_at TIMESTAMPTZ
);
```

`used_at` enforces single-use. Atomic update on callback (`UPDATE used_at = NOW() WHERE state = ? AND used_at IS NULL`) prevents replay.

### `oauth_audit_log`

```sql
CREATE TABLE oauth_audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    provider VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,             -- 'link', 'unlink', 'login', 'register'
    provider_user_id VARCHAR(255),
    ip_address VARCHAR(45),
    user_agent TEXT,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

`ON DELETE SET NULL` on user_id so deleting a user doesn't delete the audit trail.

### `security_events` (the audit log)

```sql
CREATE TABLE security_events (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    event_type VARCHAR(100) NOT NULL,        -- 'role_change', 'ban', 'unban', 'password_reset', 'comp_grant', etc.
    event_category VARCHAR(50),              -- 'access_control', 'authentication', 'billing'
    severity VARCHAR(20),                    -- 'info' | 'low' | 'medium' | 'high' | 'critical'
    ip_address INET,
    user_agent TEXT,
    details JSONB,                           -- e.g. {"old_role":"user","new_role":"admin","actor_id":42}
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_security_events_user ON security_events(user_id, created_at DESC);
CREATE INDEX idx_security_events_type ON security_events(event_type, created_at DESC);
```

**Append-only.** No UPDATE, no DELETE in code. Even DELETE-cascade on the user is broken to `SET NULL` to preserve the trail.

### `user_mfa_secrets` (only if MFA is enabled)

```sql
CREATE TABLE user_mfa_secrets (
    user_id BIGINT PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    secret_encrypted TEXT NOT NULL,          -- AES-256-GCM of the TOTP secret
    backup_codes_hashed TEXT[] NOT NULL,     -- Argon2 hashes of 10 backup codes
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used_at TIMESTAMPTZ
);

CREATE TABLE mfa_attempts (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    ip_address INET,
    succeeded BOOLEAN NOT NULL,
    attempted_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_mfa_attempts_user_recent ON mfa_attempts(user_id, attempted_at DESC);
```

---

## 4. Backend Code Patterns

### The `User` struct

The deserialized authenticated user — passed to every handler that requires auth.

```rust
#[derive(Debug, Clone, Serialize, Deserialize, sqlx::FromRow)]
pub struct User {
    pub id: i64,
    pub email: String,
    #[serde(skip_serializing)]
    pub password_hash: String,
    pub name: String,
    pub role: Option<String>,
    pub is_active: Option<bool>,         // Some(false) = banned
    pub email_verified_at: Option<DateTime<Utc>>,
    pub avatar_url: Option<String>,
    pub mfa_enabled: Option<bool>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

`password_hash` is `#[serde(skip_serializing)]` so it's never returned in any JSON response.

### JWT helpers

```rust
use argon2::{Algorithm, Argon2, Params, Version};
use argon2::password_hash::{rand_core::OsRng, PasswordHash, PasswordHasher, PasswordVerifier, SaltString};
use jsonwebtoken::{decode, encode, Algorithm as JwtAlg, DecodingKey, EncodingKey, Header, Validation};

#[derive(Debug, Serialize, Deserialize)]
pub struct Claims {
    pub sub: i64,
    pub iat: i64,
    pub exp: i64,
    #[serde(default)]
    pub token_type: String, // "access" or "refresh" — enforced
}

pub fn create_jwt(user_id: i64, secret: &str, expires_in_hours: i64) -> Result<String> {
    let now = Utc::now();
    let claims = Claims {
        sub: user_id,
        iat: now.timestamp(),
        exp: (now + Duration::hours(expires_in_hours)).timestamp(),
        token_type: "access".to_string(),
    };
    Ok(encode(&Header::default(), &claims, &EncodingKey::from_secret(secret.as_bytes()))?)
}

pub fn create_refresh_token(user_id: i64, secret: &str) -> Result<String> {
    let now = Utc::now();
    let claims = Claims {
        sub: user_id,
        iat: now.timestamp(),
        exp: (now + Duration::days(7)).timestamp(),
        token_type: "refresh".to_string(),
    };
    Ok(encode(&Header::default(), &claims, &EncodingKey::from_secret(secret.as_bytes()))?)
}

pub fn verify_jwt(token: &str, secret: &str, expected_type: &str) -> Result<Claims> {
    // Pin the algorithm. Validation::default() is too permissive and exposes
    // alg-confusion attacks (alg: none, RS256-vs-HS256 swap).
    let validation = Validation::new(JwtAlg::HS256);
    let data = decode::<Claims>(token, &DecodingKey::from_secret(secret.as_bytes()), &validation)?;

    // Token-type segregation: a refresh token presented as access is rejected.
    if data.claims.token_type != expected_type {
        return Err(anyhow!("Invalid token type: expected '{}', got '{}'", expected_type, data.claims.token_type));
    }
    Ok(data.claims)
}
```

### Argon2id password hash

```rust
pub fn hash_password(password: &str) -> Result<String> {
    let salt = SaltString::generate(&mut OsRng);
    let params = Params::new(
        65536,    // m: 64 MiB memory
        3,        // t: 3 iterations
        4,        // p: 4 lanes
        Some(32), // 32-byte output
    )?;
    let argon2 = Argon2::new(Algorithm::Argon2id, Version::V0x13, params);
    Ok(argon2.hash_password(password.as_bytes(), &salt)?.to_string())
}

pub fn verify_password(password: &str, hash: &str) -> Result<bool> {
    if hash.starts_with("$2") {
        // bcrypt (Laravel legacy). Normalize $2y$ → $2b$ if needed.
        let h = if hash.starts_with("$2y$") { hash.replacen("$2y$", "$2b$", 1) } else { hash.into() };
        Ok(bcrypt::verify(password, &h)?)
    } else if hash.starts_with("$argon2") {
        let parsed = PasswordHash::new(hash)?;
        Ok(Argon2::default().verify_password(password.as_bytes(), &parsed).is_ok())
    } else {
        Err(anyhow!("Unknown password hash format"))
    }
}
```

**On successful login against a bcrypt hash, immediately re-hash:**

```rust
// Inside the login handler, AFTER verify_password returns true:
if user.password_hash.starts_with("$2") {
    if let Ok(new_hash) = hash_password(&input.password) {
        let _ = sqlx::query("UPDATE users SET password_hash = $1, updated_at = NOW() WHERE id = $2")
            .bind(&new_hash).bind(user.id)
            .execute(&state.db.pool).await;
    }
}
```

### The `User` extractor (Axum)

```rust
#[axum::async_trait]
impl FromRequestParts<AppState> for User {
    type Rejection = (StatusCode, &'static str);

    async fn from_request_parts(parts: &mut Parts, state: &AppState) -> Result<Self, Self::Rejection> {
        // 1. Extract bearer token
        let TypedHeader(Authorization(bearer)) = parts.extract::<TypedHeader<Authorization<Bearer>>>().await
            .map_err(|_| (StatusCode::UNAUTHORIZED, "Missing or invalid authorization header"))?;

        // 2. Verify JWT — pass "access" so a refresh token presented as a bearer is rejected
        let claims = verify_jwt(bearer.token(), &state.config.jwt_secret, "access")
            .map_err(|_| (StatusCode::UNAUTHORIZED, "Invalid or expired token"))?;

        // 3. Check Redis blacklist (fail-CLOSED)
        if let Some(redis) = &state.services.redis {
            let token_hash = sha256_hex(bearer.token());
            match redis.is_token_blacklisted(&token_hash).await {
                Ok(true) => return Err((StatusCode::UNAUTHORIZED, "Token has been revoked")),
                Ok(false) => {}
                Err(_) => return Err((StatusCode::UNAUTHORIZED, "Authentication temporarily unavailable")),
            }
        }

        // 4. Try Redis user cache
        if let Some(redis) = &state.services.redis {
            if let Ok(Some(json)) = redis.get_cached_user(claims.sub).await {
                if let Ok(user) = serde_json::from_str::<User>(&json) {
                    if user.is_active != Some(false) { return Ok(user); }
                }
            }
        }

        // 5. Fetch from DB (explicit columns — never SELECT *)
        let user: User = sqlx::query_as(
            r#"SELECT id, email, password_hash, name, role, is_active, email_verified_at,
                      avatar_url, mfa_enabled, created_at, updated_at
               FROM users WHERE id = $1"#,
        )
        .bind(claims.sub)
        .fetch_optional(&state.db.pool).await
        .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, "Database error"))?
        .ok_or((StatusCode::UNAUTHORIZED, "User not found"))?;

        // 6. Banned-user gate (CRITICAL — must be checked here, not just at login)
        if user.is_active == Some(false) {
            return Err((StatusCode::UNAUTHORIZED, "Account is disabled"));
        }

        // 7. Cache (best-effort)
        if let Some(redis) = &state.services.redis {
            if let Ok(json) = serde_json::to_string(&user) {
                let _ = redis.cache_user(user.id, &json).await;
            }
        }
        Ok(user)
    }
}
```

### The `AdminUser` and `SuperAdminUser` extractors

```rust
pub struct AdminUser(pub User);

#[axum::async_trait]
impl FromRequestParts<AppState> for AdminUser {
    type Rejection = (StatusCode, &'static str);
    async fn from_request_parts(parts: &mut Parts, state: &AppState) -> Result<Self, Self::Rejection> {
        let user = User::from_request_parts(parts, state).await?;
        let role = user.role.as_deref().unwrap_or("none");
        let is_admin = matches!(role, "admin" | "super_admin" | "developer");
        let is_superadmin_email = state.config.is_superadmin_email(&user.email);
        if is_admin || is_superadmin_email { Ok(AdminUser(user)) }
        else { Err((StatusCode::FORBIDDEN, "Admin access required")) }
    }
}

pub struct SuperAdminUser(pub User);

#[axum::async_trait]
impl FromRequestParts<AppState> for SuperAdminUser {
    type Rejection = (StatusCode, &'static str);
    async fn from_request_parts(parts: &mut Parts, state: &AppState) -> Result<Self, Self::Rejection> {
        let user = User::from_request_parts(parts, state).await?;
        let role = user.role.as_deref().unwrap_or("none");
        let is_super = role == "super_admin"
            || state.config.is_superadmin_email(&user.email);
        if is_super { Ok(SuperAdminUser(user)) }
        else { Err((StatusCode::FORBIDDEN, "Super admin access required")) }
    }
}
```

**Usage:**

```rust
async fn me(user: User) -> Json<UserResponse> { Json(user.into()) }                    // any auth user
async fn ban_user(AdminUser(actor): AdminUser, Path(id): Path<i64>) { /* ... */ }       // admin or super
async fn assign_developer_role(SuperAdminUser(actor): SuperAdminUser) { /* ... */ }     // super only
```

**Inline `if user.role != "admin" { return 403 }` inside a handler body is forbidden.** Use the extractor — it runs at request-parse time, can't be forgotten on a new endpoint.

### Login endpoint contract

```
POST /auth/login
Body: { "email": "...", "password": "..." }

Order of operations (any failure → return immediately):
  1. Per-IP rate limit check (10 / 15min, FAIL-CLOSED).
  2. Per-email rate limit check (10 / 15min, FAIL-CLOSED).
  3. SELECT user WHERE email = :email (returning is_active, email_verified_at, etc.).
  4. If user not found → call hash_dummy_password() to equalize timing → return 401 generic "Invalid credentials".
  5. verify_password(input.password, user.password_hash). On failure: record_failed_login, return 401 generic.
  6. Clear failed-login counter on success.
  7. If user.password_hash starts with "$2" → silently re-hash to argon2id and UPDATE.
  8. If user.is_active == Some(false) → return 401 generic "Invalid credentials" (same response as bad password — never leak ban state).
  9. If user.email_verified_at IS NULL AND user is not developer/super_admin → return 403 with structured error explaining the verification requirement.
 10. If user.mfa_enabled → issue short-lived MFA token (5min, scope=mfa); return { mfa_required: true, mfa_token }.
 11. Generate session_id (256-bit); INSERT into Redis session store + per-user session index.
 12. Issue access JWT (1h) and refresh JWT (7d).
 13. Set httpOnly cookies on the response.
 14. Log security_events row { event_type: "login_success", user_id }.
 15. Return { access_token, refresh_token, session_id, user, expires_in }.
```

**Response shape — IMPORTANT:** the error for invalid credentials, banned account, and unknown email must be **identical** (same status, same body, same headers). The only differing response is for unverified email (status 403 with `code: "EMAIL_NOT_VERIFIED"`) — and that is a deliberate UX trade-off, since the user already knows they registered with that email.

### Refresh endpoint contract

```
POST /auth/refresh
Body: { "refresh_token": "..." }

  1. verify_jwt(refresh_token, secret, "refresh") — rejects access tokens presented as refresh.
  2. Hash the presented token; check Redis blacklist:
     - Hit → REUSE DETECTED. Log security_events. Call invalidate_all_user_sessions(claims.sub).
       Return 401 with { code: "REFRESH_TOKEN_REUSE" }. Force re-login on every device.
     - Miss → continue.
     - Redis Err → log warning, continue (acceptable: refresh availability matters here).
  3. Verify user still exists.
  4. Issue new access + new refresh.
  5. Blacklist OLD refresh token's hash with TTL = min(remaining_validity, 7 days).
  6. Return { access_token, refresh_token, expires_in }.
```

### Logout endpoint contract

```
POST /auth/logout
Headers: Authorization: Bearer <access_token>
Body: { "session_id": "..." (optional) }

  1. If session_id provided: Redis DEL session:<id> + remove from user_sessions:<user_id> set.
  2. Hash the access token; blacklist its hash for min(jwt_ttl_seconds, 86400).
  3. Log security_events.
  4. Return success.

Both Redis writes are best-effort logs-on-failure.
```

```
POST /auth/logout-all
  1. Redis: iterate user_sessions:<user_id> set; DEL every session; DEL the index.
  2. Return { sessions_invalidated: N }.
```

### Ban endpoint contract

```
POST /admin/users/:id/ban
Auth: AdminUser

  1. UPDATE users SET is_active = false WHERE id = :id.
  2. Redis: invalidate_all_user_sessions(id).  // best-effort
  3. Redis: invalidate_user_cache(id).         // forces next request to re-fetch and see is_active=false
  4. INSERT security_events { event_type: "ban", user_id: id, details: { actor_id: actor.id } }.
  5. Return success.
```

The middleware's `is_active` check is the durable safety net — even if every Redis call fails, the next DB fetch by that user catches the ban.

### Role-change endpoint contract

```
PUT /admin/users/:id
Auth: AdminUser
Body: { name?, email?, role?, is_active? }

  1. If role is being changed to "developer" / "super_admin":
     - Verify actor is super_admin → otherwise 403.
  2. Read OLD role (for audit details).
  3. Build parameterized UPDATE; execute.
  4. If role changed: INSERT security_events {
         event_type: "role_change",
         event_category: "access_control",
         severity: "high",
         user_id: target_id,
         details: { old_role, new_role, actor_id }
     }.
  5. Return updated user row.
```

### Admin `create_user` endpoint

```
POST /admin/users
Auth: AdminUser
Body: { name, email, password, role? }

  1. validate_password(password) — SAME policy as register (don't skip just because it's admin).
  2. hash_password(password) — Argon2id.
  3. INSERT users (..., is_active = true, role = role.unwrap_or("user")).
     If granting admin/super_admin/developer, MUST require SuperAdminUser instead of AdminUser.
  4. Log security_events { event_type: "admin_user_created" }.
  5. Return user row.
```

### Production secret startup assertion

```rust
pub fn validate_production_secrets(&self) {
    if !self.is_production() { return; }

    // JWT_SECRET: ≥ 32 chars, no placeholder substring.
    if self.jwt_secret.len() < 32 {
        panic!("FATAL: JWT_SECRET < 32 chars. Generate: openssl rand -hex 32");
    }
    let lower = self.jwt_secret.to_ascii_lowercase();
    if lower.contains("replace-me") || lower.contains("placeholder")
        || lower.contains("changeme") || lower.contains("your-secret-here") {
        panic!("FATAL: JWT_SECRET appears to be a placeholder. Refusing to boot.");
    }

    // Stripe / R2 / etc. checks follow.
}
```

**Test it.** Every `panic!` branch needs a `#[should_panic]` test:

```rust
#[test]
#[should_panic(expected = "JWT_SECRET appears to be a placeholder")]
fn validate_production_secrets_panics_on_replace_me_placeholder() {
    let mut cfg = live_config();
    cfg.jwt_secret = "replace-me-with-a-long-random-secret-at-least-32-characters-long".into();
    cfg.validate_production_secrets();
}
```

### OAuth callback: cookies, never URL

```rust
fn oauth_callback_response_with_cookies(
    state: &AppState,
    auth: &AuthResponse,
    provider: &str,
) -> Response {
    let app_url = state.config.app_url.trim_end_matches('/');
    let redirect_to = format!("{}/auth/callback?provider={}", app_url, provider);

    let secure = if state.config.is_production() { "; Secure" } else { "" };
    let access_max_age = state.config.jwt_expires_in * 3600;
    let refresh_max_age: i64 = 7 * 24 * 3600;

    let access_cookie = format!(
        "access_token={}; HttpOnly; SameSite=Lax; Path=/; Max-Age={}{}",
        auth.access_token, access_max_age, secure
    );
    let refresh_cookie = format!(
        "refresh_token={}; HttpOnly; SameSite=Lax; Path=/; Max-Age={}{}",
        auth.refresh_token, refresh_max_age, secure
    );
    let session_cookie = format!(
        "session_id={}; HttpOnly; SameSite=Lax; Path=/; Max-Age={}{}",
        auth.session_id, refresh_max_age, secure
    );

    let mut resp = Redirect::to(&redirect_to).into_response();
    let h = resp.headers_mut();
    if let Ok(v) = HeaderValue::from_str(&access_cookie) { h.append(SET_COOKIE, v); }
    if let Ok(v) = HeaderValue::from_str(&refresh_cookie) { h.append(SET_COOKIE, v); }
    if let Ok(v) = HeaderValue::from_str(&session_cookie) { h.append(SET_COOKIE, v); }
    resp
}
```

The callback handler returns `Result<Response, ...>` (not `Result<Redirect, ...>`) so the helper can attach `Set-Cookie` headers. The frontend `/auth/callback` page reads NO query parameters except `?provider=...` and `?error=...`; it confirms the session via `GET /me`.

### Forbidden patterns

These are bugs even when the code "works":

- ❌ `let user: User = sqlx::query_as("SELECT * FROM users WHERE ...")` — explicit column list always
- ❌ `if user.role == "admin" { ... } else { return 403 }` inside a handler — use `AdminUser` extractor
- ❌ `Validation::default()` for JWT verification — pin the algorithm
- ❌ Storing the raw verification/reset token in DB — store the SHA-256 hash
- ❌ `.unwrap_or_default()` on `Result<T, E>` for security-critical operations
- ❌ Logging the password, the password hash, the JWT, or any OAuth token at any level
- ❌ Email addresses in `tracing!` security-audit log lines — log `user_id`, store email in `security_events` DB rows under admin auth
- ❌ Tokens in URL query strings (OAuth callback, email links, anywhere that produces a URL)
- ❌ Frontend decoding a JWT payload and trusting any claim without server verification

---

## 5. Frontend Patterns

### Token storage

| Storage | Use | Why |
|---|---|---|
| `httpOnly Secure SameSite=Lax` cookie | Access token + refresh token + session ID | XSS cannot read; CSRF mitigated by SameSite |
| In-memory store (Svelte store / React context) | Decoded user object (`{ id, email, role, ... }`) returned by `GET /me` | Survives page renders, dies on tab close |
| ❌ `localStorage` | Nothing auth-related | Any XSS reads it |
| ❌ Client-side JWT decode | Don't | If you need user info, call `GET /me` |

### Auth store (Svelte 5 runes example)

```typescript
// src/lib/stores/auth.svelte.ts
export interface User {
  id: number;
  email: string;
  name: string;
  role?: string;
  email_verified_at?: string | null;
  avatar_url?: string;
  mfa_enabled?: boolean;
}

class AuthStore {
  user = $state<User | null>(null);
  isInitializing = $state(true);
  isLoading = $state(false);

  async initialize() {
    try {
      const res = await fetch('/api/auth/me', { credentials: 'include' });
      if (res.ok) this.user = await res.json();
    } finally {
      this.isInitializing = false;
    }
  }

  isAdmin(): boolean {
    return ['admin', 'super_admin', 'developer'].includes(this.user?.role ?? '');
  }
  isSuperadmin(): boolean {
    return this.user?.role === 'super_admin';
  }

  async logout() {
    await fetch('/api/auth/logout', { method: 'POST', credentials: 'include' });
    this.user = null;
  }
}

export const auth = new AuthStore();
```

### Auth guard layout

```typescript
// src/routes/admin/+layout.ts
import { redirect } from '@sveltejs/kit';
import { auth } from '$lib/stores/auth.svelte';

export const ssr = false;
export const prerender = false;

export async function load() {
  if (auth.isInitializing) await auth.initialize();
  if (!auth.user) throw redirect(302, '/login?redirect=/admin');
  if (!auth.isAdmin()) throw redirect(302, '/');
  return {};
}
```

The frontend role check is UX (redirect non-admins away from `/admin`); it is NOT authorization. **Authorization happens server-side on every API call.** The frontend gate is removable by any attacker; the backend gate is not.

### SSR proxy pattern (SvelteKit)

Each `+server.ts` proxy route forwards to the API and translates between `httpOnly` cookies and `Authorization: Bearer`:

```typescript
// src/routes/api/auth/login/+server.ts
import { env } from '$env/dynamic/private';
import { json } from '@sveltejs/kit';

const API_URL = env.API_BASE_URL || env.BACKEND_URL || 'http://localhost:8080';

export async function POST({ request, cookies }) {
  const body = await request.json();
  const res = await fetch(`${API_URL}/api/auth/login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  });
  const data = await res.json();
  if (res.ok) {
    cookies.set('access_token', data.access_token, {
      httpOnly: true, secure: true, sameSite: 'lax',
      path: '/', maxAge: data.expires_in,
    });
    cookies.set('refresh_token', data.refresh_token, {
      httpOnly: true, secure: true, sameSite: 'lax',
      path: '/', maxAge: 60 * 60 * 24 * 7,
    });
  }
  return json(data, { status: res.status });
}
```

### Token refresh interceptor (SSR hook)

```typescript
// src/hooks.server.ts (excerpt)
export const handle: Handle = async ({ event, resolve }) => {
  const access = event.cookies.get('access_token');

  // Server-to-server validation. NEVER decode the JWT locally and trust it.
  const meRes = access
    ? await fetch(`${API_URL}/api/auth/me`, { headers: { Authorization: `Bearer ${access}` } })
    : null;

  if (meRes?.ok) {
    event.locals.user = await meRes.json();
  } else if (meRes?.status === 401) {
    // Try refresh once
    const refresh = event.cookies.get('refresh_token');
    if (refresh) {
      const r = await fetch(`${API_URL}/api/auth/refresh`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ refresh_token: refresh }),
      });
      if (r.ok) {
        const data = await r.json();
        event.cookies.set('access_token', data.access_token, { /* same opts */ });
        event.cookies.set('refresh_token', data.refresh_token, { /* same opts */ });
        const me2 = await fetch(`${API_URL}/api/auth/me`, {
          headers: { Authorization: `Bearer ${data.access_token}` },
        });
        if (me2.ok) event.locals.user = await me2.json();
      } else {
        event.cookies.delete('access_token', { path: '/' });
        event.cookies.delete('refresh_token', { path: '/' });
      }
    }
  } else {
    // Network error or other failure — clear session, force re-auth.
    // NEVER decode the cookie's JWT and trust its claims as a fallback.
    event.locals.user = null;
  }
  return resolve(event);
};
```

**Forbidden in `hooks.server.ts`:** decoding the JWT payload via `JSON.parse(Buffer.from(parts[1], 'base64').toString())` and trusting any claim. (RTP PR #570 fix C-2: this exact pattern was a UI-layer admin bypass.)

---

## 6. Security Audit Checklist

Every project must pass these gates before launch. Each is derived from a real failure that has happened in production-grade codebases. Run through with a hostile mindset.

| # | Check | Prevents |
|---|---|---|
| 1 | **Banned users blocked at every request, not just at login.** Middleware checks `is_active` after DB fetch. | Banned user with valid JWT keeps API access for token TTL. |
| 2 | **JWT access token TTL ≤ 1 hour in production.** | Stolen token useful for ≤ 1 hour, not a day. |
| 3 | **Rate limiter fails closed on Redis outage** for register, login, forgot-password, reset-password, resend-verification. | Redis outage = free pass for brute force / enumeration. |
| 4 | **Admin `create_user` runs the same `validate_password` as the public register endpoint.** | Admins create accounts with password "a" that bypass policy. |
| 5 | **`resend-verification` returns identical responses for unknown / known unverified / known verified.** | Email + verification-status enumeration. |
| 6 | **Ban endpoint invalidates all sessions in Redis AND middleware checks `is_active`.** | Belt-and-braces: Redis can fail, DB can't. |
| 7 | **Granting `developer` / `super_admin` requires the actor to be super-admin.** Inline guard + `security_events` audit. | Any admin promotes themselves to god-mode. |
| 8 | **JWT verification pins the algorithm** (`Validation::new(HS256)` / RS256), never `Validation::default()`. | Algorithm-confusion attack. |
| 9 | **Refresh-token rotation: presenting the same refresh token twice triggers chain invalidation.** | Stolen refresh token = persistent re-access. |
| 10 | **Token-type segregation: refresh rejected at `/me`, access rejected at `/refresh`.** | Refresh tokens used as access tokens, doubling effective TTL. |
| 11 | **Tokens stored only in `httpOnly Secure SameSite=Lax` cookies, never `localStorage`.** | Any XSS = total account takeover. |
| 12 | **OAuth tokens NEVER passed in URL query strings** to the frontend callback. Use cookies set on the redirect Response. | Tokens leak into CDN logs, Referer headers, browser history. |
| 13 | **OAuth callback validates `state` AND uses PKCE (Google) AND validates ID-token signature against provider JWKS.** | CSRF, code-interception, forged ID tokens. |
| 14 | **Password reset invalidates all active sessions** AND busts the user cache AND writes `security_events`. | Stolen-token holder survives password reset. |
| 15 | **JWT blacklist check fails closed in middleware.** Redis Err → 401, not pass-through. | Redis fault during logout/ban window leaves revoked token usable. |
| 16 | **All privileged actions write `security_events`** with actor_id, target_user_id, before/after state. | No audit trail when something goes wrong. |
| 17 | **Production startup asserts `JWT_SECRET` length ≥ 32 chars and contains no placeholder substring.** | Boot with placeholder secret → JWTs forgeable in 5 minutes. |
| 18 | **CSP set on every HTML response, no `'unsafe-inline'` for `script-src`.** Use nonces (SvelteKit `mode: 'auto'`). | XSS becomes account takeover. |
| 19 | **Frontend NEVER decodes a JWT and trusts its claims** without server verification. No `JSON.parse(atob(...))` fallback in hooks. | Forged cookie + induced API failure = admin bypass at UI layer. |
| 20 | **Bcrypt fallback re-hashes to Argon2id on successful login.** | Two indefinite hash schemes = double surface area. |
| 21 | **Tracing `security_audit` logs include `user_id`, NOT email.** | PII in log aggregators forever. |
| 22 | **Password policy: ≥ 12 chars, common-pattern blocklist** (`password`, `123456`, etc). | Weak passwords + bad-UX policy. |

---

## 7. What This Standard Forbids

These are non-negotiable. If code violates any, it's a bug.

| Forbidden | Why |
|---|---|
| Long-lived JWTs (> 1h access, > 7d refresh) without rotation | Stolen token = persistent compromise |
| bcrypt rounds < 12, MD5, SHA-1, SHA-256-of-password | Crackable in commodity time |
| Email enumeration via response differences (status, body, latency) | Targeted attack list |
| Skipping rate limiting in dev or behind a feature flag | The flag never gets turned back on; brute force lands |
| Inline role checks (`if user.role != "admin"`) inside handler bodies | One missed check = privilege escalation |
| Granting `super_admin` / `developer` without an existing super_admin's approval | Privilege escalation by any admin |
| Logging passwords, password hashes, JWTs, OAuth tokens, MFA secrets, backup codes | Sensitive data in log aggregators forever |
| Email addresses in `tracing!` security-audit lines | PII leak; use `user_id`, store email only in `security_events` DB |
| Storing the raw verification/reset token in DB (vs SHA-256 hash) | DB dump → impersonation of every pending verification/reset |
| Decoding-without-verifying a JWT to "trust" its claims (frontend or backend) | Every claim is forgeable; signature verification is the only trust anchor |
| Shipping `localStorage`-stored JWTs to a browser | Any XSS = total takeover |
| Passing JWTs in URL query strings (OAuth callback, email links, anywhere) | Logs, history, Referer headers leak the token |
| `Validation::default()` instead of pinning the algorithm | Algorithm-confusion class of attacks |
| `.unwrap_or_default()` on `Result<T, E>` for security-critical operations | Silent failure → wrong-but-permissive behavior |
| Custom hand-rolled crypto (HMAC, AES, KDF) | Use a vetted library; never invent a constant-time compare |
| Reusing the JWT signing key as any other secret | Key compromise blast radius multiplies |
| Half-implemented MFA (UI present, login does not enforce) | Users believe they're protected, they aren't |
| Dropping `security_events` rows on a `DELETE` cascade | Audit trail vanishes when the user does |
| Schema columns with `_encrypted` suffix when no encryption helper exists | Future code writes plaintext into "encrypted" columns |

---

## 8. Quality Gates Before Launch

Every gate must pass before serving real users:

1. **All Section 6 audit checks pass** with file:line evidence in code review notes.
2. **Hostile-tester walkthrough.** A second person (or AI agent in adversarial mode) tries:
   - Register with weak password
   - Log in as banned user
   - Replay an old refresh token
   - Present a refresh token at `/me`
   - Present an access token at `/refresh`
   - Brute-force login with Redis killed (must 503)
   - Brute-force forgot-password with Redis killed (must 503)
   - Fish for email enumeration via differing responses
   - Race two `verify-email` requests for the same token
   - Race two `reset-password` requests with the same token
   - OAuth callback with a forged `state`
   - Frontend admin route with a forged JWT cookie + API down
   Every attack returns the right rejection.
3. **Production secret prefix assertions.** Startup refuses to boot if any gate fails:
   - `JWT_SECRET` < 32 chars or contains placeholder substring
   - `STRIPE_SECRET` not `sk_live_*` (when payments are wired)
   - `STRIPE_WEBHOOK_SECRET` not `whsec_*` or empty
   Plus a `#[should_panic]` test for every gate.
4. **JWT signing key rotation plan documented.** Written instructions for: revoking all sessions, generating new key, dual-key acceptance window for graceful rollover.
5. **Logout-all is verified to invalidate every active session.** Manual test: log in on devices A and B, hit `/auth/logout-all` from A, confirm B's next request returns 401.
6. **Password reset invalidates all existing sessions** for the user whose password was reset. Verify with the same A/B test.
7. **OAuth flow verified end-to-end:** state validates, PKCE works, ID-token signature is checked, no tokens in callback URL.
8. **`security_events` rows confirmed for: ban, unban, role change, admin user creation, password reset, MFA disable.**
9. **Type-check / clippy / build cleanly.** No `#[allow(dead_code)]` on auth code paths.
10. **Backup of the JWT signing key + AES encryption keys stored separately from the running application** (1Password Vault). If the database is dumped, the encryption keys must not be in the dump.

---

## 9. Glossary

| Term | Definition |
|---|---|
| **Access token** | Short-lived JWT presented as `Authorization: Bearer <token>` to authenticate API requests. ≤ 1 hour TTL. |
| **Refresh token** | Longer-lived JWT used solely to obtain new access tokens via `POST /auth/refresh`. ≤ 7 days TTL. Rotates on every use. |
| **Token rotation** | Issuing a new refresh token (and access token) on every refresh, then blacklisting the old one. Catches stolen-and-replayed tokens. |
| **Chain invalidation** | When refresh-token reuse is detected, invalidating *all* of that user's sessions. RFC 6749 §10.4. |
| **Token blacklist** | Redis set of `sha256(token)` hashes for tokens revoked before their natural expiry (logout, ban, reset). Checked on every authenticated request. |
| **Server-side session** | Redis-stored record (session ID → user metadata) that the server can revoke independently of the JWT. |
| **Token-type segregation** | Refusing to accept a refresh token where an access is expected (and vice versa), enforced by checking `claims.token_type`. |
| **Argon2id** | Current OWASP-recommended password hashing algorithm. Resistant to GPU/ASIC and side-channel attacks. |
| **PKCE (Proof Key for Code Exchange)** | OAuth extension where the client commits to a secret (`code_verifier`) at authorize time and proves it at token exchange. Defeats authorization-code interception. |
| **State token** | Random, short-lived value passed through an OAuth round-trip to bind the redirect to the originating session. CSRF protection for OAuth. |
| **Nonce** | Random value sent in the OAuth authorize request and checked against the same field in the returned ID token. Apple Sign-In replay prevention. |
| **Fail-closed** | When a dependency (Redis, etc.) is unavailable, the request is rejected. Default for any security-sensitive endpoint. |
| **Fail-open** | When a dependency is unavailable, the request is allowed. Acceptable only for caches/optimizations, never for security gates. |
| **`security_events`** | Append-only audit log of every privileged action. No UPDATE, no DELETE; ON DELETE CASCADE is broken to SET NULL to preserve trail. |
| **Extractor** | Request-parsing trait (axum) or middleware that runs before the handler; rejects with the right status code if the precondition (auth, admin role) isn't met. The handler body never sees an unauthenticated request. |
| **Chain-of-trust break** | Phrase for what happens when a stolen credential survives a "fix" (password reset, ban) because the fix didn't propagate to all the places the credential is held. The reason H-2, H-3, H-6 audit findings exist. |

---

*End of Authentication & Session Standard v1.1.*
