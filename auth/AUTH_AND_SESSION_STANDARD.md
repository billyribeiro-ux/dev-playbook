# Authentication & Session Standard

**Version:** 1.0
**Status:** Canonical — applies to all current and future projects
**Owner:** Billy Ribeiro
**Last updated:** 2026-04-29

This document defines the single correct way to build user authentication, session management, and role-based access control. If a project deviates from this standard, the deviation must be justified in writing in the project's `CLAUDE.md` and approved before code is written.

Examples use SvelteKit + Rust/Axum + Postgres + Redis (the current default stack). Principles transfer to any stack — the rules are stack-portable, only the syntax changes.

This standard pairs with `PAYMENTS_ARCHITECTURE_STANDARD.md` (billing) and `CHECKOUT_AND_CART_STANDARD.md` (purchase flow). All three are read together when a project handles paid users.

---

## 1. First Principles (Non-Negotiable)

Every design decision below derives from these. Violating any is a bug.

1. **JWTs are short-lived; refresh tokens rotate; sessions are server-revocable.** Access tokens live ≤ 1 hour. Refresh tokens live ≤ 7 days and rotate on every use. The server can invalidate any session immediately (ban, password reset, "log me out everywhere") without waiting for a token to expire.
2. **Passwords are hashed with Argon2id using OWASP-2024 parameters.** Memory ≥ 64 MiB, iterations ≥ 3, parallelism ≥ 4, output ≥ 32 bytes. Bcrypt is acceptable only for legacy hash verification during migration; new hashes are always Argon2id. MD5/SHA-1/SHA-256-of-password are forbidden.
4. **Email verification gates sensitive operations.** Unverified accounts cannot log in (with one narrow privileged-role exception, audit-logged). Unverified accounts cannot purchase, post, or perform any action with downstream cost or trust implications.
5. **Rate limiting fails closed.** On any auth-adjacent endpoint (login, register, forgot-password, reset-password, resend-verification), if the rate-limit store is unreachable, the request is rejected with 503. A Redis outage must not become a free pass for brute force.
6. **Authorization is enforced by request extractors, not by inline role checks in handler bodies.** A handler that requires admin takes an `AdminUser` parameter; the framework rejects the request before the handler body runs. There is no `if !is_admin { return 403 }` scattered through endpoint code.
7. **Role hierarchy is least-privilege by default.** New users get `user`. `admin` is granted manually. `super_admin` is granted only by an existing `super_admin`. `developer` is a deploy-time-only role; no path through the admin UI grants it without super-admin authorization.
8. **Every privileged action writes a `security_events` row.** Role changes, bans, comp grants, refunds, password resets initiated by admin, MFA disabling — all logged with actor ID, target user ID, and a JSON details payload. The audit log is append-only.
9. **Token-type segregation is enforced at the JWT layer.** A refresh token presented as a bearer access token is rejected. An access token presented to the refresh endpoint is rejected. The `token_type` claim is checked on every verification.
10. **The frontend never trusts a JWT it hasn't validated server-side.** No client-side decode-and-trust. No `JSON.parse(atob(jwt.split('.')[1]))` to read user role from a cookie. The session is established by an authenticated API call (`GET /me`), not by parsing the token client-side.

---

## 2. Architecture Overview

### Roles in this system

```
┌─────────────────┐         ┌────────────────────┐         ┌──────────────┐
│                 │         │                    │         │              │
│  Postgres       │         │   API server       │         │  Browser     │
│  (durable user, │◀───────▶│   (issues JWTs,    │◀───────▶│  (httpOnly   │
│   audit log,    │         │    enforces RBAC)  │         │   cookies +  │
│   verification  │         │                    │         │   in-memory  │
│   tokens)       │         └─────────┬──────────┘         │   token)     │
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
- `oauth_tokens` — encrypted provider refresh tokens (linked accounts)
- `oauth_audit_log` — every link/unlink/login/register via OAuth
- `security_events` — all privileged actions
- `login_rate_limits` — durable fallback for rate limiter

**In Redis (volatile, fast):**
- Server-side sessions (`session:<id>` → user metadata)
- User cache (`user:<id>` → JSON; invalidated on ban / role change)
- Token blacklist (`blacklist:<sha256(token)>` → 1)
- Rate limit counters (`login_attempts:<email>`, `ratelimit:<bucket>:<ip>`)
- Per-user session index (`user_sessions:<user_id>` → set of session IDs, used for `logout-all` and ban)

**In the browser:**
- `httpOnly` cookies for access token and refresh token (set by the SSR layer at login)
- An auth store holding the current user object (`User` returned by `GET /me`); never the raw JWT
- No localStorage tokens. No client-side JWT decode.

### JWT structure

| Field | Type | Purpose |
|---|---|---|
| `sub` | i64 | User ID |
| `iat` | i64 | Issued at (unix seconds) |
| `exp` | i64 | Expiration (unix seconds) |
| `token_type` | string | `"access"` or `"refresh"` — enforced by the verifier |

**Algorithm:** HS256 (pinned at verification — never `Validation::default()` because that allows alg-confusion attacks). For multi-service deployments, switch to RS256/EdDSA so services can verify with a public key without sharing the signing secret.

**Header:** Default. No custom `kid` unless you operate JWKS; if you do, validate `kid` against an allowlist.

### Token lifetimes

| Token | TTL | Where stored | When rotated |
|---|---|---|---|
| Access token | **1 hour** (default; max 1 hour for sites with PII/payments) | `httpOnly` cookie + `Authorization: Bearer` header | On every refresh |
| Refresh token | **7 days** | `httpOnly` cookie | On every successful refresh (rotation) |
| Email verification token | 24 hours | DB row (hashed) | Single-use; deleted on consumption |
| Password reset token | 1 hour | DB row (hashed) | Single-use; deleted on consumption |
| OAuth state token | 10 minutes | DB row | Single-use |

**Why 1 hour for access:** A stolen access token gives the attacker exactly that window. 24 hours is too long for sites holding PII or payments. Anything shorter than 15 minutes burns refresh requests for no real benefit.

### Refresh-token rotation contract

On every `POST /auth/refresh`:
1. Verify the presented refresh token's signature and `token_type == "refresh"`.
2. SHA-256-hash the presented token; check the Redis blacklist.
   - **If hit → reuse detected.** This means an attacker stole the token and replayed it. Per RFC 6749 §10.4: invalidate **every active session for this user** (chain invalidation), return 401, force re-login on every device.
3. Verify the user still exists (`SELECT id FROM users WHERE id = :sub`).
4. Issue a new access token AND a new refresh token (both rotate).
5. Blacklist the OLD refresh token's hash in Redis with TTL = remaining validity (max 7 days).
6. Return the new tokens.

The blacklist write failing should be logged but not block refresh — the worst case is a window where a stolen token could be replayed once before the next refresh would catch it. For paranoia mode, fail-closed instead.

### Server-side session invalidation (Redis)

Every login creates a Redis session (`session:<random_id>`) with user metadata and an index entry in `user_sessions:<user_id>`. Three operations invalidate:

1. **`POST /auth/logout`** — invalidates the specific session AND blacklists the current access token's hash.
2. **`POST /auth/logout-all`** — iterates `user_sessions:<user_id>` and deletes every session.
3. **`POST /admin/users/:id/ban`** — same as logout-all PLUS sets `users.is_active = false` AND invalidates the user cache.

The auth middleware checks `is_active` on every request after fetching the user from DB. Banned users are kicked out immediately, not just on token expiry.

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
   - UPDATE users SET password_hash = :new_hash WHERE email = :email
   - DELETE FROM password_resets WHERE id = :reset_id  (single-use)
   - Return success
   - REQUIRED FOLLOW-UP: invalidate all of this user's active sessions (logout-all semantics)
     so any session a thief might already have is killed.
```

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
   - Find user. ALWAYS return identical generic message (case 1: unknown email,
     case 2: known but verified, case 3: known and unverified). NEVER
     differentiate — that leaks both email existence AND verification state.
   - In case 3 only: delete existing tokens, generate new one, send email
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

**If MFA is scaffolded but not wired into login, MFA is OFF.** Half-implemented MFA is worse than no MFA because users believe they're protected.

### OAuth integration (Google, Apple)

| Provider | State | PKCE | Nonce | ID-token validation |
|---|---|---|---|---|
| Google | Required | Required (S256) | Optional | Verify ID token signature against Google's JWKS |
| Apple | Required | Recommended | Required | Verify ID token signature against Apple's JWKS; check nonce |

```
1. GET /oauth/google → generate (state, code_verifier);
   INSERT oauth_states (state, provider, code_verifier, expires_at = NOW() + 10min);
   redirect to https://accounts.google.com/o/oauth2/v2/auth?...&state=...&code_challenge=...

2. Provider → GET /oauth/google/callback?code=...&state=...
   - SELECT FROM oauth_states WHERE state = :state AND used_at IS NULL AND expires_at > NOW()
     FOR UPDATE  -- atomic: prevent replay
   - UPDATE oauth_states SET used_at = NOW() WHERE id = :id
   - Exchange code + code_verifier for provider tokens
   - Verify ID token signature against provider's JWKS (NEVER skip this)
   - Find or create local user; upsert oauth_tokens (encrypted)
   - INSERT oauth_audit_log
   - Issue our own access + refresh tokens

3. Return tokens to frontend.
   FORBIDDEN: passing tokens in URL query string (?token=...&refresh_token=...).
   They appear in CDN logs, browser history, Referer headers, analytics.
   REQUIRED: set httpOnly cookies server-side, then redirect to /auth/callback
   with NO sensitive params. The frontend confirms session via GET /me.
```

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
- `is_active` — banned/deactivated flag. Default TRUE; checked on every authenticated request.
- `email_verified_at` — TIMESTAMPTZ, not BOOLEAN, so we always know *when* verification happened.
- `password_hash` — encoded Argon2id string (PHC format: `$argon2id$v=19$m=65536,t=3,p=4$...`). Bcrypt acceptable for legacy verification only.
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

**Why each column:** UUID id avoids enumerable BIGSERIAL. The stored `token` is the SHA-256 hash of the raw token; the raw token only exists in the email link. Single-use enforced by `DELETE` on consumption.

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

Keyed by `email` rather than `user_id` so a reset can be requested for an email that exists in some legacy table — defensive. Single-use enforced by DELETE on consumption. Forgot-password handler deletes all existing tokens for that email before inserting a new one (only one outstanding reset at a time).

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

`used_at` enforces single-use. Atomic update on callback (`SELECT ... FOR UPDATE` then `UPDATE used_at = NOW()`) prevents replay.

### `oauth_tokens`

```sql
CREATE TABLE oauth_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider VARCHAR(50) NOT NULL,
    access_token_encrypted TEXT,             -- AES-256-GCM with server key
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMPTZ,
    scope TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, provider)
);
```

**Encryption is mandatory.** Provider refresh tokens grant re-access to a user's Google/Apple account; storing them plaintext is a class of breach.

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

`ON DELETE SET NULL` so deleting a user doesn't delete the audit trail.

### `security_events` (the audit log)

```sql
CREATE TABLE security_events (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    event_type VARCHAR(100) NOT NULL,        -- 'role_change', 'ban', 'unban', 'comp_grant', 'mfa_disable', etc.
    event_category VARCHAR(50),              -- 'access_control', 'authentication', 'billing', etc.
    severity VARCHAR(20),                    -- 'info' | 'low' | 'medium' | 'high' | 'critical'
    ip_address INET,
    user_agent TEXT,
    details JSONB,                           -- e.g. {"old_role":"user","new_role":"admin","actor_id":42}
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_security_events_user ON security_events(user_id, created_at DESC);
CREATE INDEX idx_security_events_type ON security_events(event_type, created_at DESC);
```

**Append-only.** No UPDATE, no DELETE. Even DELETE-cascade on the user is broken to `SET NULL` to preserve the trail.

### `user_mfa_secrets` (only if MFA is enabled)

```sql
CREATE TABLE user_mfa_secrets (
    user_id BIGINT PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    secret_encrypted TEXT NOT NULL,          -- AES-256-GCM of the TOTP secret
    backup_codes_hashed TEXT[] NOT NULL,     -- Argon2 hashes of 10 backup codes
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used_at TIMESTAMPTZ
);
```

### `mfa_attempts` (only if MFA is enabled)

```sql
CREATE TABLE mfa_attempts (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    ip_address INET,
    succeeded BOOLEAN NOT NULL,
    attempted_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_mfa_attempts_user_recent ON mfa_attempts(user_id, attempted_at DESC);
```

Used to enforce 5 failures / 15 min per user.

### `login_rate_limits` (durable rate-limit fallback)

```sql
CREATE TABLE login_rate_limits (
    id BIGSERIAL PRIMARY KEY,
    identifier VARCHAR(255) NOT NULL,        -- email or IP
    identifier_type VARCHAR(20) NOT NULL,    -- 'email' | 'ip'
    attempt_count INTEGER NOT NULL DEFAULT 0,
    first_attempt_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_attempt_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    locked_until TIMESTAMPTZ,
    UNIQUE(identifier, identifier_type)
);
```

This is the L2 fallback when Redis is unavailable for ordinary login (NOT for sensitive endpoints like register/forgot-password — those fail closed).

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

### The `User` extractor (axum example)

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

        // 3. Check Redis blacklist (token revoked at logout)
        if let Some(redis) = &state.services.redis {
            let token_hash = sha256_hex(bearer.token());
            if matches!(redis.is_token_blacklisted(&token_hash).await, Ok(true)) {
                return Err((StatusCode::UNAUTHORIZED, "Token has been revoked"));
            }
            // Note: Err on this check is logged but does not reject — fail-open here is
            // accepted because an outage shouldn't lock all users out. If you need
            // fail-closed semantics, swap this branch.
        }

        // 4. Try Redis user cache
        if let Some(redis) = &state.services.redis {
            if let Ok(Some(json)) = redis.get_cached_user(claims.sub).await {
                if let Ok(user) = serde_json::from_str::<User>(&json) {
                    // Still must check is_active — could have been banned since cache write
                    if user.is_active != Some(false) {
                        return Ok(user);
                    }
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
        let is_admin = matches!(role, "admin" | "super_admin" | "super-admin" | "developer");
        let is_superadmin_email = state.config.is_superadmin_email(&user.email);

        if is_admin || is_superadmin_email {
            Ok(AdminUser(user))
        } else {
            Err((StatusCode::FORBIDDEN, "Admin access required"))
        }
    }
}

pub struct SuperAdminUser(pub User);

#[axum::async_trait]
impl FromRequestParts<AppState> for SuperAdminUser {
    type Rejection = (StatusCode, &'static str);

    async fn from_request_parts(parts: &mut Parts, state: &AppState) -> Result<Self, Self::Rejection> {
        let user = User::from_request_parts(parts, state).await?;
        let role = user.role.as_deref().unwrap_or("none");
        let is_super = matches!(role, "super_admin" | "super-admin")
            || state.config.is_superadmin_email(&user.email);

        if is_super {
            Ok(SuperAdminUser(user))
        } else {
            Err((StatusCode::FORBIDDEN, "Super admin access required"))
        }
    }
}
```

**Usage:**

```rust
// Public endpoint
async fn list_public_posts() -> Json<...> { ... }

// Authenticated endpoint
async fn me(user: User) -> Json<UserResponse> { Json(user.into()) }

// Admin endpoint — framework rejects non-admin BEFORE handler runs
async fn ban_user(AdminUser(actor): AdminUser, Path(id): Path<i64>) -> ... { ... }

// Super-admin endpoint
async fn assign_developer_role(SuperAdminUser(actor): SuperAdminUser, ...) -> ... { ... }
```

**The previous pattern of `require_admin(&user)?` inside the handler body is forbidden.** Use the extractor — it's enforced at request-parse time, not buried in handler code where it can be forgotten on a new endpoint.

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
  7. If user.is_active == Some(false) → return 401 generic "Invalid credentials" (same response as bad password — never leak ban state).
  8. If user.email_verified_at IS NULL AND user is not developer/super_admin → return 403 with structured error explaining the verification requirement.
  9. If user.mfa_enabled → issue short-lived MFA token (5min, scope=mfa); return { mfa_required: true, mfa_token }.
 10. Generate session_id (256-bit); INSERT into Redis session store + per-user session index.
 11. Issue access JWT (1h) and refresh JWT (7d).
 12. Log security_events row { event_type: "login_success" }.
 13. Return { access_token, refresh_token, session_id, user, expires_in }.
```

**Response shape — IMPORTANT:** the error for invalid credentials, banned account, and unknown email must be identical (same status, same body, same headers). The only differing response is for unverified email (status 403 with `code: "EMAIL_NOT_VERIFIED"`) — and that is a deliberate UX trade-off, since the user already knows they registered with that email.

### Refresh endpoint contract

```
POST /auth/refresh
Body: { "refresh_token": "..." }

  1. verify_jwt(refresh_token, secret, "refresh") — rejects access tokens presented as refresh.
  2. Hash the presented token; check Redis blacklist:
     - Hit → REUSE DETECTED. Log security_events. Call invalidate_all_user_sessions(claims.sub).
       Return 401 with { code: "REFRESH_TOKEN_REUSE" }. Force re-login on every device.
     - Miss → continue.
     - Redis Err → log warning, continue (fail-open accepted).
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

Both Redis writes are best-effort logs-on-failure. The token will expire on its own.
```

```
POST /auth/logout-all
Headers: Authorization: Bearer <access_token>

  1. Redis: iterate user_sessions:<user_id> set; DEL every session; DEL the index.
  2. Return { sessions_invalidated: N }.
```

### Ban endpoint contract

```
POST /admin/users/:id/ban
Auth: AdminUser

  1. UPDATE users SET is_active = false WHERE id = :id.
  2. Redis: invalidate_all_user_sessions(id).  // best-effort; ban is durable in DB
  3. Redis: invalidate_user_cache(id).        // forces next request to re-fetch and see is_active=false
  4. INSERT security_events { event_type: "ban", user_id: id, details: { actor_id: actor.id } }.
  5. Return success.
```

The middleware's `is_active` check is the durable safety net — even if every Redis call fails, the next DB fetch by that user catches the ban.

### Role-change endpoint contract

```
PUT /admin/users/:id
Auth: AdminUser
Body: { name?, email?, role?, is_active? }

  1. If role is being changed to "developer" / "super_admin" / "super-admin":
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

### Forbidden patterns

These are bugs even when the code "works":

- ❌ `let user: User = sqlx::query_as("SELECT * FROM users WHERE ...")` — explicit column list always
- ❌ `if user.role == "admin" { ... } else { return 403 }` inside a handler — use `AdminUser` extractor
- ❌ `Validation::default()` for JWT verification — pin the algorithm
- ❌ Storing the raw verification/reset token in DB — store the SHA-256 hash
- ❌ `.unwrap_or_default()` on `Result<T, E>` for security-critical operations
- ❌ Logging the password, the password hash, the JWT, or any OAuth token at any level

---

## 5. Frontend Patterns

### Token storage

| Storage | Use | Why |
|---|---|---|
| `httpOnly` `Secure` `SameSite=Lax` cookie | Access token + refresh token | XSS cannot read; CSRF mitigated by SameSite |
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
    // Called from root +layout.svelte once on mount
    try {
      const res = await fetch('/api/auth/me', { credentials: 'include' });
      if (res.ok) this.user = await res.json();
    } finally {
      this.isInitializing = false;
    }
  }

  isAdmin(): boolean {
    return ['admin', 'super_admin', 'super-admin', 'developer'].includes(this.user?.role ?? '');
  }

  isSuperadmin(): boolean {
    return ['super_admin', 'super-admin'].includes(this.user?.role ?? '');
  }

  async logout() {
    await fetch('/api/auth/logout', { method: 'POST', credentials: 'include' });
    this.user = null;
  }
}

export const auth = new AuthStore();
```

### Login form

```svelte
<!-- src/routes/login/+page.svelte -->
<script lang="ts">
  let email = $state('');
  let password = $state('');
  let error = $state<string | null>(null);
  let loading = $state(false);

  async function submit(e: SubmitEvent) {
    e.preventDefault();
    loading = true;
    error = null;
    const res = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      credentials: 'include',
      body: JSON.stringify({ email, password }),
    });
    if (res.ok) {
      // Server set httpOnly cookies. Now establish client session.
      await auth.initialize();
      goto('/dashboard');
    } else {
      const body = await res.json().catch(() => ({}));
      error = body.error ?? 'Login failed';
    }
    loading = false;
  }
</script>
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

The frontend role check is UX (redirect non-admins away from `/admin`); it is NOT authorization. Authorization happens server-side on every API call. The frontend gate is removed-able by any attacker; the backend gate is not.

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
  // Make a server-to-server call validating the access token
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
        // Re-fetch /me with new token
        const me2 = await fetch(`${API_URL}/api/auth/me`, {
          headers: { Authorization: `Bearer ${data.access_token}` },
        });
        if (me2.ok) event.locals.user = await me2.json();
      } else {
        event.cookies.delete('access_token', { path: '/' });
        event.cookies.delete('refresh_token', { path: '/' });
      }
    }
  }
  return resolve(event);
};
```

**Forbidden in hooks.server.ts:** decoding the JWT payload client-side without verifying the signature, even as a fallback during transient API failures. If the API is down, fail closed: redirect to login on protected routes; serve cached/static content on public ones.

### Logout flow

```typescript
async function logout() {
  await fetch('/api/auth/logout', { method: 'POST', credentials: 'include' });
  auth.user = null;
  goto('/login');
}
```

The proxy `/api/auth/logout/+server.ts` reads the cookies, calls the backend `POST /api/auth/logout` with the bearer header, and deletes both cookies on success.

---

## 6. Security Audit Checklist

Every project must pass these gates before launch. Each is derived from a real failure that has happened in production codebases. Run through them with a hostile mindset.

| # | Check | What it prevents |
|---|---|---|
| 1 | **Banned users are blocked at every request, not just at login.** Middleware checks `is_active` after DB fetch. | Banned user with valid JWT keeps API access for up to access-token TTL. |
| 2 | **JWT access token TTL ≤ 1 hour in production.** | A stolen access token is useful for ≤ 1 hour, not a day. |
| 3 | **Rate limiter fails closed on Redis outage** for register, login, forgot-password, reset-password, resend-verification. | Redis outage becomes a free pass for brute force / enumeration. |
| 4 | **Admin `create_user` runs the same `validate_password` as the public register endpoint.** | Admins can create accounts with password "a" that bypass policy. |
| 5 | **`resend-verification` returns identical responses for unknown email, known unverified, and known verified.** | Email enumeration + verification-status enumeration. |
| 6 | **Ban endpoint invalidates all sessions in Redis AND middleware checks `is_active`.** | Belt-and-braces: Redis can fail, DB can't. |
| 7 | **Granting `developer` / `super_admin` / `super-admin` requires the actor to be super-admin.** Inline guard in `update_user` + audited via `security_events`. | Any admin can promote themselves to god-mode. |
| 8 | **JWT verification pins `Validation::new(HS256)` (or RS256), never `Validation::default()`.** | Algorithm-confusion attack (`alg: none`, RS256-vs-HS256 swap). |
| 9 | **Refresh-token rotation: presenting the same refresh token twice triggers chain invalidation.** | Stolen refresh token grants persistent re-access. |
| 10 | **Token-type segregation: refresh token rejected at `/me`, access token rejected at `/refresh`.** | Refresh tokens sneak in as access tokens, doubling effective TTL. |
| 11 | **Tokens stored only in `httpOnly Secure SameSite=Lax` cookies, never `localStorage`.** | Any XSS = total account takeover. |
| 12 | **OAuth tokens NEVER passed in URL query strings** to the frontend callback. Cookie or one-time exchange code. | Tokens leak into CDN logs, Referer headers, browser history. |
| 13 | **OAuth callback validates `state` AND uses PKCE (Google) AND validates ID-token signature against provider JWKS.** | CSRF on OAuth, code-interception attacks, forged ID tokens. |
| 14 | **All privileged actions write `security_events`** with actor_id, target_user_id, before/after state. | No audit trail when something goes wrong. |
| 15 | **Production startup asserts JWT_SECRET length ≥ 32 chars and does NOT match a known placeholder string.** | Boot with `JWT_SECRET=replace-me-...` → JWTs forgeable in 5 minutes. |
| 16 | **CSP is set on every HTML response, no `'unsafe-inline'` for `script-src`.** Use nonces for unavoidable inline scripts. | XSS becomes account takeover the moment one slips through. |
| 17 | **CSRF protection on cookie-authed state-changing endpoints.** SameSite=Lax cookies plus a CSRF token (double-submit) for non-GET requests, OR all mutations require `Authorization: Bearer` header. | Cross-site form posts execute actions as the logged-in user. |
| 18 | **Password policy: ≥ 12 chars, no common-pattern check (`password`, `123456`, etc).** No upper/lower/digit/special checkbox-soup (NIST 800-63B-4 deprecates this). | Weak passwords + bad-UX policy. |

---

## 7. What This Standard Forbids (and Why)

These are non-negotiable. If code violates any of these, it's a bug.

| Forbidden | Why |
|---|---|
| Long-lived JWTs (> 1 hour access, > 7 days refresh) without rotation | Stolen token = persistent compromise |
| Storing passwords with bcrypt rounds < 12, MD5, SHA-1, or SHA-256 of password | Crackable in commodity time |
| Email enumeration via response differences (status, body, latency) | Enumeration → targeted attack list |
| Skipping rate limiting "in dev" or with a global feature flag | The flag never gets turned back on; brute force lands |
| Inline role checks (`if user.role != "admin"`) inside handler bodies | One missed check = privilege escalation. Use extractors. |
| Granting `super_admin` / `developer` without an existing super_admin's approval | Privilege escalation by any admin |
| Logging passwords, password hashes, JWTs, OAuth tokens, MFA secrets, or backup codes | Sensitive data in log aggregators forever |
| Storing the raw verification/reset token in DB (vs the SHA-256 hash) | DB dump → impersonation of every pending verification/reset |
| Decoding-without-verifying a JWT to "trust" its claims (frontend or backend) | Every claim is forgeable; signature verification is the only trust anchor |
| Shipping `localStorage`-stored JWTs to a browser | Any XSS = total account takeover |
| Passing JWTs in URL query strings (OAuth callback, email links, anywhere) | Logs, history, Referer headers leak the token |
| Verifying JWTs with `Validation::default()` instead of pinning the algorithm | Algorithm-confusion class of attacks |
| `.unwrap_or_default()` on `Result<T, E>` for security-critical operations | Silent failure → wrong-but-permissive behavior |
| Custom hand-rolled crypto (HMAC, AES, KDF) | Use a vetted library; do not invent a constant-time compare |
| Reusing the JWT signing key as any other secret (encryption key, cookie secret, session secret) | Key compromise blast radius multiplies |
| Half-implemented MFA (UI present, login does not enforce) | Users believe they're protected, they aren't |
| Dropping `security_events` rows in a `DELETE` cascade | Audit trail vanishes when the user does |

---

## 8. Quality Gates Before Launch

Any auth implementation must pass every gate before serving real users:

1. **All Section 6 audit checks pass**, with written evidence (file:line in code review notes).
2. **Hostile-tester walkthrough.** A second person tries: register with weak password, log in as banned user, replay an old refresh token, present a refresh token at `/me`, present an access token at `/refresh`, brute-force login with Redis killed, brute-force forgot-password with Redis killed, fish for email enumeration via differing responses, race two `verify-email` requests for the same token, race two `reset-password` requests with the same token. Every attack returns the right rejection.
3. **Production secret prefix assertions.** Startup refuses to boot if:
   - `ENVIRONMENT=production` AND `JWT_SECRET` matches a known placeholder, OR is < 32 chars
   - `ENVIRONMENT=production` AND any required secret is empty
4. **JWT signing key rotation plan documented.** If the secret ever leaks, you have written instructions for: revoking all sessions, generating new key, dual-key acceptance window for graceful rollover.
5. **Logout-all is verified to invalidate every active session for that user.** Manual test: log in on device A and B, hit `/auth/logout-all` from A, confirm B's next request returns 401.
6. **Password reset invalidates all existing sessions** for the user whose password was reset. Verify with the same A/B test.
7. **OAuth flow verified end-to-end:** state validates, PKCE works, ID-token signature is checked, no tokens in callback URL.
8. **`security_events` rows confirmed for: ban, unban, role change, admin user creation, password reset (admin-initiated), MFA disable.**
9. **Type-check / clippy / build cleanly.** No `#[allow(dead_code)]` on auth code paths.
10. **Backup of the JWT secret + the AES encryption key for OAuth tokens stored separately from the running application** (e.g., 1Password Vault). If the database is dumped, the encryption key must not be in the dump.

---

## 9. Glossary

| Term | Definition |
|---|---|
| **Access token** | Short-lived JWT presented as `Authorization: Bearer <token>` to authenticate API requests. ≤ 1 hour TTL. |
| **Refresh token** | Longer-lived JWT used solely to obtain new access tokens via `POST /auth/refresh`. ≤ 7 days TTL. Rotates on every use. |
| **Token rotation** | Issuing a new refresh token (and access token) on every refresh, then blacklisting the old one. Catches stolen-and-replayed tokens. |
| **Chain invalidation** | When refresh-token reuse is detected, invalidating *all* of that user's sessions. Per RFC 6749 §10.4. |
| **Token blacklist** | A Redis set of `sha256(token)` hashes for tokens that have been revoked before their natural expiry (logout, ban, reset). Checked on every authenticated request. |
| **Server-side session** | A Redis-stored record (session ID → user metadata) that the server can revoke independently of the JWT. The JWT is a bearer credential; the session is the persistent representation. |
| **Token-type segregation** | Refusing to accept a refresh token where an access token is expected (and vice versa), enforced by checking `claims.token_type` at every verification. |
| **Argon2id** | The current OWASP-recommended password hashing algorithm. Resistant to GPU/ASIC and side-channel attacks. |
| **PKCE (Proof Key for Code Exchange)** | OAuth extension where the client commits to a secret (`code_verifier`) at authorize time and proves it at token exchange. Defeats authorization-code interception. |
| **State token** | Random, short-lived value passed through an OAuth round-trip to bind the redirect to the originating session. CSRF protection for OAuth. |
| **Nonce** | Random value sent in the OAuth authorize request and checked against the same field in the returned ID token. Apple Sign-In uses this for replay prevention. |
| **Fail-closed** | When a dependency (Redis, etc.) is unavailable, the request is rejected. Default for any security-sensitive endpoint. |
| **Fail-open** | When a dependency is unavailable, the request is allowed. Acceptable only for caches/optimizations, never for security gates. |
| **`security_events`** | The append-only audit log of every privileged action. Append-only means: no UPDATE, no DELETE, even ON DELETE CASCADE is broken to SET NULL. |
| **Extractor** | A request-parsing trait (axum) or middleware that runs before the handler; rejects with the right status code if the precondition (auth, admin role) isn't met. The handler body never sees an unauthenticated request. |

---

*End of Authentication & Session Standard v1.0.*
