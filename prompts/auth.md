# Auth & Session — Prompt-grade

Long form: `../auth/AUTH_AND_SESSION_STANDARD.md`. Use this file as the AI prompt; consult long form for rationale.

---

## Rules

1. Access JWT TTL ≤ 1h. Refresh JWT TTL ≤ 7d. Refresh token rotates on every use.
2. Passwords: Argon2id, m=64MiB, t=3, p=4, output=32. Bcrypt only as legacy verifier; rehash to Argon2id on next successful login.
3. Email verification gates login (developers/super_admins exempt, audit-logged).
4. Rate limiting fail-closed on register, login, forgot-password, reset-password, resend-verification. Redis Err → 503.
5. Authorization via request extractors only. No inline `if user.role != "admin"` in handlers.
6. Privileged role grants (`super_admin`, `developer`) require actor to be `super_admin`. Inline guard + `security_events` row.
7. Every privileged action writes a `security_events` row. Append-only; ON DELETE SET NULL on user_id.
8. JWT `token_type` claim is `"access"` or `"refresh"`. Verifier rejects mismatch. Pin algorithm `Validation::new(HS256)`, never `Validation::default()`.
9. Frontend NEVER decodes a JWT and trusts claims. No `JSON.parse(atob(...))` fallback.
10. Tokens never in URL query strings. OAuth callback sets `httpOnly Secure SameSite=Lax` cookies on the redirect Response.
11. Production startup panics if `JWT_SECRET` < 32 chars or contains `replace-me` / `placeholder` / `changeme` / `your-secret-here`.
12. Refresh-token reuse → invalidate ALL user sessions (RFC 6749 §10.4 chain invalidation), 401 with `code: "REFRESH_TOKEN_REUSE"`.
13. Password reset MUST `invalidate_all_user_sessions` + `invalidate_user_cache` + write `security_events` row.
14. Ban MUST set `is_active=false` + `invalidate_all_user_sessions` + `invalidate_user_cache`. Middleware checks `is_active` on every request.
15. JWT blacklist check fails closed: Redis Err → 401 "Authentication temporarily unavailable".
16. Tokens stored in `httpOnly Secure SameSite=Lax` cookies, never `localStorage`.
17. `tracing!` security_audit logs include `user_id`, NEVER email. PII goes to `security_events` table.
18. Password policy: ≥ 12 chars; reject common patterns (`password`, `123456`, `qwerty`, `letmein`, `admin`, `welcome`).
19. `resend-verification` returns identical generic response for: unknown email, known unverified, known verified.
20. Stored verification/reset tokens are SHA-256 hashes. Raw token only in the email link. Single-use; DELETE on consumption.
21. OAuth: `state` required all providers. PKCE required for Google. `nonce` required for Apple. ID-token signature verified against provider JWKS.
22. CSP: `script-src 'self'` (no `unsafe-inline`). API: `default-src 'none'`; explicit directives only.

---

## Schema

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'user',
    is_active BOOLEAN NOT NULL DEFAULT true,
    email_verified_at TIMESTAMPTZ,
    avatar_url VARCHAR(500),
    mfa_enabled BOOLEAN NOT NULL DEFAULT false,
    stripe_customer_id VARCHAR(255),
    google_id VARCHAR(255) UNIQUE,
    apple_id VARCHAR(255) UNIQUE,
    oauth_provider VARCHAR(50),
    oauth_linked_at TIMESTAMPTZ,
    oauth_metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_active ON users(is_active) WHERE is_active = false;

CREATE TABLE email_verification_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(64) NOT NULL UNIQUE,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_email_verification_user ON email_verification_tokens(user_id);
CREATE INDEX idx_email_verification_token ON email_verification_tokens(token);

CREATE TABLE password_resets (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    token VARCHAR(64) NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_password_resets_email ON password_resets(email);
CREATE INDEX idx_password_resets_token ON password_resets(token);

CREATE TABLE oauth_states (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    state VARCHAR(255) UNIQUE NOT NULL,
    provider VARCHAR(50) NOT NULL,
    redirect_uri TEXT,
    code_verifier VARCHAR(128),
    nonce VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ DEFAULT (NOW() + INTERVAL '10 minutes'),
    used_at TIMESTAMPTZ
);

CREATE TABLE oauth_audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    provider VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,
    provider_user_id VARCHAR(255),
    ip_address VARCHAR(45),
    user_agent TEXT,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE security_events (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    event_type VARCHAR(100) NOT NULL,
    event_category VARCHAR(50),
    severity VARCHAR(20),
    ip_address INET,
    user_agent TEXT,
    details JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_security_events_user ON security_events(user_id, created_at DESC);
CREATE INDEX idx_security_events_type ON security_events(event_type, created_at DESC);
```

If MFA: `user_mfa_secrets` (user_id PK, secret_encrypted TEXT, backup_codes_hashed TEXT[]) and `mfa_attempts` (user_id, ip_address INET, succeeded BOOLEAN, attempted_at).

---

## Code patterns

**JWT helpers (Rust):**
```rust
#[derive(Debug, Serialize, Deserialize)]
pub struct Claims { pub sub: i64, pub iat: i64, pub exp: i64, #[serde(default)] pub token_type: String }

pub fn create_jwt(user_id: i64, secret: &str, hours: i64) -> Result<String> {
    let now = Utc::now();
    let claims = Claims { sub: user_id, iat: now.timestamp(),
        exp: (now + Duration::hours(hours)).timestamp(), token_type: "access".into() };
    Ok(encode(&Header::default(), &claims, &EncodingKey::from_secret(secret.as_bytes()))?)
}
pub fn create_refresh_token(user_id: i64, secret: &str) -> Result<String> {
    let now = Utc::now();
    let claims = Claims { sub: user_id, iat: now.timestamp(),
        exp: (now + Duration::days(7)).timestamp(), token_type: "refresh".into() };
    Ok(encode(&Header::default(), &claims, &EncodingKey::from_secret(secret.as_bytes()))?)
}
pub fn verify_jwt(token: &str, secret: &str, expected: &str) -> Result<Claims> {
    let v = Validation::new(Algorithm::HS256);
    let d = decode::<Claims>(token, &DecodingKey::from_secret(secret.as_bytes()), &v)?;
    if d.claims.token_type != expected { return Err(anyhow!("Invalid token type")); }
    Ok(d.claims)
}
```

**Argon2id (Rust):**
```rust
pub fn hash_password(p: &str) -> Result<String> {
    let salt = SaltString::generate(&mut OsRng);
    let params = Params::new(65536, 3, 4, Some(32))?;
    let argon2 = Argon2::new(Algorithm::Argon2id, Version::V0x13, params);
    Ok(argon2.hash_password(p.as_bytes(), &salt)?.to_string())
}
pub fn verify_password(p: &str, hash: &str) -> Result<bool> {
    if hash.starts_with("$2") {
        let h = if hash.starts_with("$2y$") { hash.replacen("$2y$","$2b$",1) } else { hash.into() };
        Ok(bcrypt::verify(p, &h)?)
    } else if hash.starts_with("$argon2") {
        Ok(Argon2::default().verify_password(p.as_bytes(), &PasswordHash::new(hash)?).is_ok())
    } else { Err(anyhow!("Unknown hash format")) }
}
```

**User extractor (axum):** verify JWT (token_type="access") → fail-closed blacklist check → Redis user cache → DB SELECT explicit columns → reject if `is_active=Some(false)` → cache → return User.

**AdminUser / SuperAdminUser extractors:** call `User::from_request_parts` first, then check role.

```rust
pub struct AdminUser(pub User);
impl FromRequestParts<AppState> for AdminUser {
    type Rejection = (StatusCode, &'static str);
    async fn from_request_parts(p: &mut Parts, s: &AppState) -> Result<Self, Self::Rejection> {
        let u = User::from_request_parts(p, s).await?;
        let r = u.role.as_deref().unwrap_or("none");
        if matches!(r, "admin"|"super_admin"|"developer") || s.config.is_superadmin_email(&u.email) { Ok(AdminUser(u)) }
        else { Err((StatusCode::FORBIDDEN, "Admin access required")) }
    }
}
```

**OAuth callback cookie helper:**
```rust
fn oauth_callback_response(state: &AppState, auth: &AuthResponse, provider: &str) -> Response {
    let url = state.config.app_url.trim_end_matches('/');
    let redirect = format!("{}/auth/callback?provider={}", url, provider);
    let secure = if state.config.is_production() { "; Secure" } else { "" };
    let access_max = state.config.jwt_expires_in * 3600;
    let refresh_max = 7 * 24 * 3600;
    let cookies = [
        format!("access_token={}; HttpOnly; SameSite=Lax; Path=/; Max-Age={}{}", auth.access_token, access_max, secure),
        format!("refresh_token={}; HttpOnly; SameSite=Lax; Path=/; Max-Age={}{}", auth.refresh_token, refresh_max, secure),
        format!("session_id={}; HttpOnly; SameSite=Lax; Path=/; Max-Age={}{}", auth.session_id, refresh_max, secure),
    ];
    let mut resp = Redirect::to(&redirect).into_response();
    for c in &cookies { if let Ok(v) = HeaderValue::from_str(c) { resp.headers_mut().append(SET_COOKIE, v); } }
    resp
}
```

**Production secret assertion (call from main.rs after config load):**
```rust
pub fn validate_production_secrets(&self) {
    if !self.is_production() { return; }
    if self.jwt_secret.len() < 32 { panic!("FATAL: JWT_SECRET < 32 chars"); }
    let lower = self.jwt_secret.to_ascii_lowercase();
    for marker in ["replace-me", "placeholder", "changeme", "your-secret-here"] {
        if lower.contains(marker) { panic!("FATAL: JWT_SECRET appears to be a placeholder ({marker})"); }
    }
    // Plus stripe_secret_key starts_with("sk_live_") in production
    // Plus stripe_webhook_secret starts_with("whsec_") and not empty
}
```

---

## Endpoint contracts

**`POST /auth/register`:** per-IP rate limit 5/15min fail-closed → validate email format → `validate_password` → check email not taken → hash password → BEGIN TX → INSERT user (email_verified_at=NULL, is_active=true) → DELETE existing email_verification_tokens for user_id → generate (raw_token, sha256(raw_token)) → INSERT email_verification_tokens (24h TTL) → COMMIT → send welcome + verification emails (best-effort) → return `{requires_verification: true}` with NO tokens.

**`POST /auth/login`:** per-IP rate limit 10/15min fail-closed → per-email rate limit 10/15min fail-closed → SELECT user by email → if not found, `hash_dummy_password()` then 401 generic → `verify_password` (record_failed_login on fail) → clear failed counter → if hash starts with `$2`, silently rehash to argon2id → if `is_active=Some(false)` → 401 generic → if email_verified_at IS NULL AND not developer/super_admin → 403 `{code:"EMAIL_NOT_VERIFIED"}` → if mfa_enabled → return mfa_token (5min, scope=mfa) → generate session_id (256-bit) → INSERT Redis session + per-user index → issue access (1h) + refresh (7d) JWTs → set httpOnly cookies → log security_events `{event_type:"login_success"}` → return tokens.

**`POST /auth/refresh`:** verify_jwt(token, secret, "refresh") → SHA-256 hash → check Redis blacklist; hit → reuse detected, invalidate_all_user_sessions, log `refresh_token_reuse_detected`, 401 `{code:"REFRESH_TOKEN_REUSE"}` → SELECT user exists → issue new access + new refresh → blacklist OLD refresh hash with TTL=min(remaining, 7d) → return new tokens.

**`POST /auth/logout`:** if session_id provided, Redis DEL session + remove from user_sessions:<uid> → SHA-256 access token, blacklist for min(jwt_ttl, 86400) → log security_events `{event_type:"logout"}` → return success.

**`POST /auth/logout-all`:** iterate `user_sessions:<user_id>` set, DEL each, DEL the index → return `{sessions_invalidated: N}`.

**`POST /auth/forgot-password`:** per-IP rate limit 3/hour fail-closed → SELECT user → if found: BEGIN TX → DELETE existing password_resets for email → generate (raw_token, hash) → INSERT password_resets (1h TTL) → COMMIT → send email → ALWAYS return generic message.

**`POST /auth/reset-password`:** per-IP rate limit 5/hour fail-closed → password === confirmation → `validate_password` → hash supplied token → SELECT password_resets WHERE token=:hash AND email=:email AND expires_at > NOW() → 422 generic on miss → UPDATE users SET password_hash=:argon2id_hash → DELETE password_resets WHERE id=:reset_id → SELECT user_id by email → `redis.invalidate_all_user_sessions(uid)` (best-effort) → `redis.invalidate_user_cache(uid)` (best-effort) → INSERT security_events `{event_type:"password_reset", category:"authentication", severity:"high"}` → return success.

**`GET /auth/verify-email?token=...`:** SHA-256 hash → SELECT email_verification_tokens WHERE token=:hash AND expires_at > NOW() → 400 on miss → UPDATE users SET email_verified_at=NOW() → DELETE token row → return success.

**`POST /auth/resend-verification`:** SELECT user by email; ALWAYS return identical generic message regardless of: not found / verified / unverified. Only in unverified case: BEGIN TX → DELETE existing tokens → INSERT new (24h TTL) → COMMIT → send email.

**`POST /admin/users/:id/ban`:** `AdminUser` extractor → UPDATE users SET is_active=false → `redis.invalidate_all_user_sessions(id)` (best-effort) → `redis.invalidate_user_cache(id)` (best-effort) → INSERT security_events `{event_type:"ban", details:{actor_id:actor.id}}`.

**`PUT /admin/users/:id` (role change):** `AdminUser` → if input.role in {developer, super_admin}: actor must be super_admin (else 403) → SELECT old role → parameterized UPDATE → if role changed: INSERT security_events `{event_type:"role_change", category:"access_control", severity:"high", details:{old_role, new_role, actor_id}}`.

**`POST /admin/users` (create):** `AdminUser` (or `SuperAdminUser` if granting privileged role) → `validate_password` (same policy as public register) → `hash_password` → INSERT user → log `admin_user_created`.

**OAuth (Google):** `GET /oauth/google` → generate (state, code_verifier, code_challenge=S256) → INSERT oauth_states (provider="google", expires_at=NOW()+10min) → 302 to Google authorize URL with state + code_challenge + code_challenge_method=S256.

**OAuth callback (Google):** `GET /oauth/google/callback?code&state` → SELECT oauth_states WHERE state=? AND used_at IS NULL AND expires_at > NOW() → UPDATE oauth_states SET used_at=NOW() WHERE id=? AND used_at IS NULL (atomic single-use) → exchange code+code_verifier for provider tokens → verify ID-token signature against Google JWKS → upsert user → INSERT oauth_audit_log → issue access+refresh JWTs → return `oauth_callback_response(...)` with httpOnly cookies, redirect to `/auth/callback?provider=google`.

**OAuth (Apple):** same as Google but `nonce` required, ID-token signature verified against Apple JWKS, callback is `POST` (Apple uses form_post response_mode).

---

## Forbidden

- ❌ `Validation::default()` for JWT verification.
- ❌ `let user: User = sqlx::query_as("SELECT * FROM users ...")`. Always explicit columns.
- ❌ Inline role checks in handler bodies. Use extractors.
- ❌ Tokens in URL query strings. Cookies on the redirect Response.
- ❌ Decode JWT client-side and trust claims. Always `GET /me`.
- ❌ Storing raw verification/reset tokens. SHA-256 hashes only.
- ❌ Logging passwords, password hashes, JWTs, OAuth tokens, MFA secrets, backup codes.
- ❌ `email = %x.email` in `tracing!` lines. `user_id` only; PII to `security_events`.
- ❌ `.unwrap_or_default()` on `Result<T,E>` for security-critical operations.
- ❌ Login response that distinguishes invalid_password / banned / unknown_email.
- ❌ Granting `developer` / `super_admin` without actor being super_admin.
- ❌ Half-implemented MFA (UI present, login does not enforce).

---

## Done when

- [ ] `validate_production_secrets` panics on JWT_SECRET < 32 chars; on each placeholder marker; passes with real secret. `#[should_panic]` test for each.
- [ ] Login + ban A/B test: log in on devices A and B; ban from admin; B's next request → 401.
- [ ] Login + password reset A/B test: log in on A and B; reset from A; B's next request → 401.
- [ ] Refresh-token reuse test: present same refresh token twice; second presentation → 401 with `code:"REFRESH_TOKEN_REUSE"`; all sessions invalidated.
- [ ] Token-type segregation: refresh token at `/me` → 401; access token at `/refresh` → 401.
- [ ] Rate-limit fail-closed: kill Redis; login → 503; register → 503; forgot-password → 503.
- [ ] OAuth flow: log in via Google; callback URL contains only `?provider=google` (no token params); cookies are set; `GET /me` returns user.
- [ ] `resend-verification` returns identical body for unknown / known-unverified / known-verified.
- [ ] Bcrypt rehash: user with `$2` hash logs in successfully; their `password_hash` column is now `$argon2id`.
- [ ] `security_events` rows present for: ban, unban, role_change, password_reset, admin_user_created.
- [ ] `tracing!` calls in auth code grep clean for `email = `.
- [ ] `pnpm check` 0/0 (frontend), `cargo check` clean, `cargo test --lib config` passes.
