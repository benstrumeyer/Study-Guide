# Auth, Rate Limiting, and the API Security Surface
> **Security is a first-class design concern**: an API is a public attack surface, so auth and abuse-control are baked into the design — not bolted on afterward.

**Tier:** Advanced  ·  **Lesson handle:** Define the auth + protection model for an API: pick a token scheme with rationale, list the scopes/permissions for two resources, and design the rate-limit response (status, headers, Retry-After) plus what an unauthorized vs forbidden response looks like.

---

## Intuition

Imagine you work at a large company that has a secure office building. At the front desk there is a security guard. When you walk in for the first time, you show your passport — that is authentication: proving who you are. The guard issues you a badge. From that point on, you show your badge at every door; the guard no longer needs your passport. That badge is your token.

Now the badge has colored stripes on it. The red stripe lets you into the engineering wing; the blue stripe lets you into the cafeteria; you do not have a gold stripe, so you cannot enter the executive floor. Those stripes are scopes. Even if you are fully authenticated, the system still checks which doors you are allowed through. That second check is authorization.

Finally, the building has a rule: no visitor can badge through a door more than 60 times per hour, because the turnstile mechanism wears out. If you exceed that limit, the guard stops you and says "come back in 20 minutes." That is rate limiting.

The entire security surface of a REST API works exactly like this building — authentication, authorization, and abuse control — and if you design all three correctly from the beginning, adding new resources later is just adding new door labels, not rewiring the whole system.

---

## What's actually happening

### Authentication vs authorization

These two words are constantly conflated. They are distinct steps with distinct failure modes.

**Authentication** answers "who are you?" It is the process of verifying the identity of the caller. The result is a principal — a user ID, a service account name, a client ID.

**Authorization** answers "are you allowed to do this?" It takes the authenticated principal and checks it against a policy. The result is a yes or no.

HTTP status codes reflect this distinction:
- `401 Unauthorized` is a misleading name — it actually means *unauthenticated*. The request carries no credentials, or the credentials are invalid. The server includes a `WWW-Authenticate` header telling the client how to authenticate.
- `403 Forbidden` means the caller is authenticated but not authorized. The server knows who you are; it just will not let you do this.

Getting these codes right matters because clients behave differently on each. A `401` tells a client to refresh a token and retry. A `403` tells a client to stop retrying — no amount of re-authentication will help.

### Bearer tokens and the Authorization header

The dominant pattern for REST API auth is the bearer token. A bearer token is an opaque string (from the server's perspective, though it may have internal structure) that is presented on every request. "Bearer" means whoever holds this token can use it — there is no additional proof of identity required, which means the token itself must be protected in transit (hence HTTPS everywhere, always).

The standard delivery mechanism is the HTTP `Authorization` header:

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

The header has two parts: the scheme (`Bearer`) and the credential. Other schemes exist (`Basic`, `Digest`, `AWS4-HMAC-SHA256`) but bearer tokens dominate modern REST APIs. Do not put tokens in URLs — they end up in server logs, browser history, and Referer headers.

### API keys for machine clients

For server-to-server communication — a cron job calling your API, a CI pipeline, a third-party integration — a long-lived opaque API key is often the right tool. There is no user to authenticate interactively. The key is issued once, stored in the caller's environment, and sent on every request.

API keys look exactly like bearer tokens in transit:

```
Authorization: Bearer sk_live_abcdef1234567890
```

Some APIs use a custom header instead (`X-API-Key: ...`). This is non-standard but functionally equivalent; prefer the `Authorization` header because it is what proxies and middleware already understand.

The critical difference from user tokens: API keys are long-lived. This means:
- Rotation must be easy and safe (support two active keys simultaneously during rotation windows).
- Compromise is catastrophic — build key revocation and audit logging from day one.
- Scope them tightly: a key for a read-only reporting integration should not have write access.

### OAuth 2.0 at a glance

OAuth 2.0 is a delegation framework. It lets a user grant a third-party application access to resources on their behalf, without giving that application their password. The core insight is that the user's credentials never touch the third-party app.

The most important flow for understanding the model is the **Authorization Code flow**:

1. Your app redirects the user to the authorization server with a `response_type=code`, a `client_id`, a `redirect_uri`, and a list of `scope` values the app wants.
2. The authorization server authenticates the user (their username/password stays with the auth server, not your app) and shows a consent screen: "App X wants to read your orders and view your profile. Allow?"
3. On consent, the auth server redirects back to your `redirect_uri` with a short-lived authorization code.
4. Your app's backend exchanges that code (plus a `client_secret`) for an access token and a refresh token. This exchange happens server-to-server, so the tokens are never exposed in the browser.
5. The access token is used on every subsequent API call. It is short-lived (minutes to hours, depending on the provider — verify current defaults in their docs).
6. When the access token expires, the backend uses the refresh token to get a new access token without user interaction. Refresh tokens are long-lived but must be stored securely.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Your App
    participant AS as Authorization Server
    participant API as Resource API

    App->>AS: Redirect, response_type=code, client_id, redirect_uri, scope
    AS->>U: Authenticate + show consent screen
    U->>AS: Approve
    AS->>App: Redirect back with authorization code
    App->>AS: Exchange code + client_secret (server-to-server)
    AS->>App: Access token + refresh token
    App->>API: Call with access token
    Note over App,AS: When access token expires
    App->>AS: Refresh token exchange
    AS->>App: New access token
```
*Only the code (step 3) ever reaches the browser — the tokens themselves are exchanged server-to-server in step 4.*

The **scopes** in step 1 are the mechanism by which permissions are requested and granted. Examples:

```
scope=orders:read profile:read
scope=orders:write orders:read
scope=admin:all
```

A well-designed scope system is coarse enough to be comprehensible to users in a consent dialog, but fine enough to enforce least privilege. Typical granularity: one scope per resource type, split by read/write access level.

OAuth 2.0 is a framework, not a protocol. The exact token format, endpoint URLs, supported grant types, and scope naming conventions are all provider-specific. Always consult current provider documentation — details shift between versions and implementations.

### JWT tradeoffs: stateless verification vs revocation

JSON Web Tokens (JWTs) are a common access token format. A JWT is a base64url-encoded JSON header, payload, and cryptographic signature, concatenated with dots:

```
eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ1c2VyXzEyMyIsInNjb3BlcyI6WyJvcmRlcnM6cmVhZCJdfQ.SIG
```

The payload carries claims: `sub` (subject/user ID), `exp` (expiry timestamp), `scope`, `aud` (intended audience), and any custom claims your system needs.

The key property of a signed JWT is **stateless verification**: any service that holds the public key can verify the token's authenticity and read its claims without calling a central database. This is the main draw — it makes auth fast and horizontally scalable.

The key liability is **revocation**. Once you issue a JWT, it is valid until it expires. If a user logs out, changes their password, or if a token is compromised, you cannot un-issue it — you can only wait for expiry. The standard mitigations:

1. Keep access token lifetimes short (minutes to low hours). Accept the refresh-token overhead.
2. Maintain a token blocklist for critical revocation (logout, compromise). This reintroduces state, partially erasing the statelessness benefit — it is a deliberate tradeoff.
3. Rotate signing keys on a schedule and on suspected compromise.

For API keys (long-lived, opaque), JWT is the wrong format. For short-lived user access tokens in distributed systems, JWT trades revocation complexity for scale. For monoliths or systems with a single auth gateway, opaque tokens with a fast token-info lookup are often simpler.

### HTTPS everywhere

This deserves its own paragraph because it is non-negotiable: every API endpoint must be served over TLS. Bearer tokens are credentials; sending them over plain HTTP is equivalent to writing a password on a postcard. Redirect HTTP to HTTPS. Use HSTS (`Strict-Transport-Security`) so browsers and clients cache the redirect permanently. Do not expose internal APIs over plain HTTP even on a "private" network — internal traffic is not automatically safe.

### Rate limiting and throttling

Rate limiting caps how often a caller can invoke your API in a time window. Throttling (sometimes used interchangeably, sometimes meaning something slightly different) refers to actively slowing down requests rather than rejecting them. In REST API design, we mostly care about the rejection model: return a well-formed error when a caller exceeds their quota.

The correct status code is `429 Too Many Requests`.

Every `429` response should include a `Retry-After` header telling the client when it is safe to retry:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{
  "type": "https://errors.example.com/rate-limit-exceeded",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "You have exceeded 100 requests per minute. Retry after 30 seconds.",
  "retry_after": 30
}
```

`Retry-After` can be a number of seconds (an integer delay) or an HTTP-date (`Retry-After: Sat, 14 Jun 2026 15:00:00 GMT`). The seconds form is simpler and almost universally preferred.

Beyond `429`, proactively exposing rate limit state on every successful response is good API citizenship. Common headers (not standardized, so check what your provider uses or pick a convention and document it):

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 47
X-RateLimit-Reset: 1718380800
```

`X-RateLimit-Reset` is typically a Unix timestamp when the current window resets. Some APIs use `X-RateLimit-Reset-After` (seconds until reset) to avoid timezone confusion.

### Quota strategies

Different callers need different limits. A common layered model:

- **Per-IP limits**: the outermost defense against anonymous abuse. These are coarse and not a substitute for authenticated limits.
- **Per-API-key / per-user limits**: the main lever. Each API key gets its own bucket. This lets you offer tiered plans (free tier: 100 req/min; paid tier: 10,000 req/min).
- **Per-endpoint limits**: expensive operations (full-text search, PDF generation, ML inference) often have separate, lower limits than cheap read endpoints.
- **Burst vs sustained**: allow short bursts (token bucket algorithm) but enforce a lower sustained rate. A token bucket of size 200 with a refill rate of 100/minute lets a caller make 200 quick requests, then 100/minute thereafter.

The **token bucket** and **sliding window** algorithms are the two most practical:
- Token bucket: a bucket holds up to N tokens, refilled at rate R. Each request consumes one token. Bursts are allowed up to the bucket size. Simple to implement, intuitive to explain to API consumers.
- Sliding window: counts requests in the last N seconds at any point in time. Smoother than fixed-window (which allows a burst at the boundary of every window) but requires more storage per caller.

```mermaid
flowchart TD
    A["Request arrives"] --> B{"Bucket has >= 1 token?"}
    B -->|Yes| C["Consume one token, allow request"]
    B -->|No| D["Reject, return 429 with Retry-After"]
    E["Refill: bucket gains R tokens/min<br/>up to size N"] -.-> B
```
*Bursts drain the bucket fast; the refill rate R is what caps the sustained average.*

### Scoping permissions to resources

Least privilege is the core principle: a token should grant access to exactly the resources it needs, and nothing more. In practice this means:

1. **Design scopes before designing endpoints.** Know what permission model you want, then make sure every endpoint enforces it.
2. **Scope to resource type and operation level.** `orders:read` lets you list and read orders; `orders:write` lets you create and update; `orders:delete` is separate if deletion is sensitive.
3. **Never infer scope from role alone.** A token may have the `admin` role but only have `orders:read` scope if that is what the application requested. Role and scope are orthogonal.
4. **Check ownership, not just scope.** A token with `orders:read` scope should only read orders belonging to the authenticated principal. Returning other users' orders to an authenticated caller is a broken object level authorization (BOLA) vulnerability — one of the most common REST API security bugs.

### Not leaking detail in error responses

Error messages are a rich source of intelligence for attackers. Design your error bodies carefully:

- `401` responses: do not explain why credentials were rejected. "Invalid or missing credentials" is enough. Do not say "user not found" vs "wrong password" — that is user enumeration.
- `403` responses: do not reveal what resource the caller is not allowed to see. If an order belongs to another user, return `404 Not Found` rather than `403 Forbidden`, to avoid confirming the order exists.
- `500` responses: never include stack traces, SQL errors, or internal service names in production error bodies. Log them server-side where you control access.
- Validation errors (`400`/`422`): these are fine to be detailed — the caller made a mistake and needs to know how to fix it.

The pattern is: be helpful to legitimate callers (rich validation errors), be opaque to potential attackers (hide resource existence, internal structure, and failure specifics).

```mermaid
flowchart TD
    A["Request hits an endpoint"] --> B{"Valid credentials present?"}
    B -->|No| C["401 Unauthorized<br/>WWW-Authenticate: Bearer"]
    B -->|Yes| D{"Token has required scope?"}
    D -->|No| E["403 Forbidden"]
    D -->|Yes| F{"Caller owns the resource?"}
    F -->|No| G["404 Not Found<br/>(hides that it exists)"]
    F -->|Yes| H["200 OK"]
```
*A 403 only ever fires after identity and scope are confirmed — ownership failures return 404 instead, so an attacker can't tell "not yours" from "doesn't exist".*

---

## The workflow (copy this)

Use this procedure when designing the auth and protection model for a new API (or auditing an existing one):

1. **Identify your client types.** Human users via a browser or mobile app? Machine clients (other services, scripts)? Both? The answer determines whether you need OAuth 2.0's delegation flow or simpler API keys, or both.

2. **Choose a token scheme per client type.**
   - Human users via a third-party app: OAuth 2.0 Authorization Code flow with short-lived access tokens and refresh tokens.
   - Human users via your own first-party app: OAuth 2.0 with PKCE, or a session-backed opaque token — avoid long-lived tokens in browser storage.
   - Machine clients: API keys, scoped at issuance, rotatable, with audit logging.
   - Write the rationale down: "we chose API keys for machine clients because they never need user delegation and we want simple, auditable credentials."

3. **Define your scope set for each resource.** For every resource in your API, list at minimum read and write scopes. Add delete or admin scopes if those operations are sensitive enough to warrant separate permission. Name them `resource:operation` for clarity. Document what each scope grants.

4. **Map every endpoint to a required scope.** A table works well:

   | Method | Path | Required scope |
   |--------|------|---------------|
   | GET | /orders | orders:read |
   | POST | /orders | orders:write |
   | DELETE | /orders/{id} | orders:delete |
   | GET | /users/{id} | users:read (own only) |

5. **Design the 401 and 403 responses.** Decide: what goes in the body? What goes in the headers? Write the exact shape you will return. Include `WWW-Authenticate` on 401. Use the machine-readable error format from L07.

6. **Design your rate limit model.** For each client tier (unauthenticated, free, paid), specify the limit and window. Pick an algorithm. Decide which endpoints get separate lower limits. Write the exact `429` response shape including `Retry-After`.

7. **Pick your rate limit headers.** Choose a consistent set of headers for proactive exposure (`X-RateLimit-*` or `RateLimit-*` from emerging IETF drafts). Document them.

8. **Verify transport security.** HTTPS everywhere. HSTS enabled. Token never in URL.

9. **Audit for information leakage.** Walk through every error scenario: does any 4xx or 5xx response leak user enumeration, resource existence, or internal structure? Fix any that do.

10. **Document the auth model in your API reference.** Every endpoint should state its required scope. The authentication section should explain token acquisition. Rate limits should be documented per tier.

---

## Produce the artifact

Below is a worked example for a fictional e-commerce API with two resources: **Orders** and **Users**. Fill this in or adapt it for your own API.

```
AUTH + PROTECTION MODEL
API: ShopCore REST API v1
Date: 2026-06-14

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. CLIENT TYPES AND TOKEN SCHEMES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Client type: End-user mobile/web app
Token scheme: OAuth 2.0 Authorization Code + PKCE
Access token lifetime: Short (minutes to low hours — verify provider default)
Refresh token: Yes, long-lived, stored server-side / secure storage
Rationale: Users delegate access; we never touch their password in our app;
           PKCE protects the code exchange on public clients.

Client type: Partner integrations (B2B machine clients)
Token scheme: API key (opaque, scoped at issuance)
Rotation: Two simultaneously active keys during rotation windows
Revocation: Immediate via dashboard or DELETE /api-keys/{id}
Rationale: No user delegation needed; simple credential; easy audit trail.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2. SCOPE DEFINITIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ORDERS resource
  orders:read   — List and retrieve own orders and their line items
  orders:write  — Create new orders, update status on own orders
  orders:delete — Cancel / delete own orders (separate scope; destructive)

USERS resource
  profile:read  — Read own user profile (email, name, preferences)
  profile:write — Update own user profile
  admin:users   — Read or write any user's profile (internal/admin only;
                  never issued to end-user tokens)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3. ENDPOINT → SCOPE MAP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Method  Path                Required scope    Ownership check
------  ------------------  ---------------  -------------------
GET     /orders             orders:read       own orders only
POST    /orders             orders:write      sets owner = caller
GET     /orders/{id}        orders:read       must own order
PATCH   /orders/{id}        orders:write      must own order
DELETE  /orders/{id}        orders:delete     must own order
GET     /users/{id}         profile:read      id must = caller's
PATCH   /users/{id}         profile:write     id must = caller's
GET     /admin/users        admin:users       no ownership check

Note: if caller does not own the resource, return 404 (not 403)
to avoid confirming existence.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
4. AUTH ERROR RESPONSES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

401 Unauthenticated:
  HTTP/1.1 401 Unauthorized
  WWW-Authenticate: Bearer realm="shopcore-api"
  Content-Type: application/problem+json

  {
    "type": "https://errors.shopcore.io/unauthenticated",
    "title": "Unauthenticated",
    "status": 401,
    "detail": "A valid bearer token is required."
  }

403 Forbidden (insufficient scope):
  HTTP/1.1 403 Forbidden
  Content-Type: application/problem+json

  {
    "type": "https://errors.shopcore.io/forbidden",
    "title": "Forbidden",
    "status": 403,
    "detail": "The token does not have the required scope for this operation."
  }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
5. RATE LIMIT MODEL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Algorithm: Token bucket per API key / per authenticated user ID
           (IP-based bucket for unauthenticated requests)

Tiers (verify and adjust per your infrastructure capacity):
  Unauthenticated:  20 requests / minute   (IP-keyed)
  Free tier:       100 requests / minute   (per API key)
  Paid tier:      1000 requests / minute   (per API key)

Special endpoint limits (lower; expensive operations):
  POST /orders/export   10 requests / hour  (generates PDFs)
  GET  /admin/users      5 requests / second (large dataset)

Burst: token bucket size = 2x sustained rate
       (free: burst up to 200, then 100/min sustained)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
6. RATE LIMIT HEADERS (on every successful response)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

X-RateLimit-Limit: 100
X-RateLimit-Remaining: 63
X-RateLimit-Reset: 1718380800

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7. 429 RESPONSE SHAPE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1718380800
Content-Type: application/problem+json

{
  "type": "https://errors.shopcore.io/rate-limit-exceeded",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "You have exceeded 100 requests per minute. Retry after 30 seconds.",
  "retry_after": 30
}
```

---

## Pitfalls

**Pitfall: Putting tokens in URLs**

`GET /orders?token=eyJhbGc...` looks convenient. It is not. Tokens in URLs appear in server access logs, browser history, Referer headers sent to third parties, and CDN logs. Use the `Authorization` header. Always.

Fix: move the token to `Authorization: Bearer <token>`. If you are dealing with a legacy system that requires URL tokens, at minimum use short-lived, single-use tokens and log them minimally.

---

**Pitfall: Returning 403 when the resource does not exist (for the caller)**

If user A requests `GET /orders/999` and order 999 belongs to user B, returning `403 Forbidden` confirms to user A that order 999 exists and they just do not have access to it. That is information leakage — an attacker can enumerate resource IDs.

Fix: return `404 Not Found` when a resource exists but the caller does not own it. Your authorization check and your ownership check are one combined gate.

---

**Pitfall: Confusing 401 and 403**

A `401` with no `WWW-Authenticate` header, or a `403` when credentials are simply missing — these are protocol violations that confuse API clients and token-refresh logic.

Fix: return `401` with `WWW-Authenticate` when credentials are absent or invalid. Return `403` when credentials are valid but the scope or ownership check fails. If your framework conflates these, override the default behavior.

---

**Pitfall: Long-lived access tokens**

Issuing access tokens that last days or weeks for convenience eliminates the safety window after compromise. If a token is stolen, you have no recourse until expiry.

Fix: keep access tokens short-lived. Use refresh tokens for continuity. Accept the engineering cost — it is the right tradeoff. If your use case genuinely needs long-lived machine tokens (API keys), invest in revocation and audit logging to compensate.

---

**Pitfall: No rate limit headers on successful responses**

Clients that cannot see how close they are to the limit cannot back off gracefully. They discover the limit by hitting it. This leads to thundering-herd retry storms: many clients all hit `429` simultaneously and all retry at the same time.

Fix: emit `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` on every successful response. Good clients will throttle themselves before they hit the wall.

---

**Pitfall: Missing or wrong Retry-After on 429**

A `429` with no `Retry-After` forces the client to guess. Many clients implement exponential backoff from zero — fine, but it creates more load than necessary and degrades user experience unpredictably.

Fix: always include `Retry-After`. Set it to the actual reset time, not an arbitrary large number. For fixed-window rate limits, it is the seconds remaining in the window. For token-bucket limits, it is the time until the bucket refills enough for one more request.

---

**Pitfall: A single scope for everything**

`scope=full_access` is not a scope model — it is a bypass. Every token gets everything, which means a compromised token exposes everything.

Fix: design scopes before designing endpoints. Err on the side of more granular scopes. It is easy to issue a combined scope (`orders:read orders:write`) but impossible to un-issue permissions you collapsed together.

---

**Pitfall: Leaking internal detail in 500 errors**

Stack traces, SQL error messages, internal service names, and file paths in production error bodies are free reconnaissance for attackers.

Fix: catch all unhandled errors at a top-level middleware layer. Log the full error server-side with a correlation ID. Return only the correlation ID and a generic message to the client:

```json
{
  "type": "https://errors.shopcore.io/internal-error",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred.",
  "correlation_id": "req_abc123xyz"
}
```

---

**Pitfall: Not enforcing HTTPS at the transport layer**

Your auth model is irrelevant if tokens travel in plaintext. An HTTP endpoint that "nobody uses" is still a liability.

Fix: redirect all HTTP traffic to HTTPS at the load balancer or ingress. Enable `Strict-Transport-Security` with a long `max-age` and include subdomains. Never issue API credentials until you have verified TLS is enforced everywhere.

---

## Terms used

**Authentication**: The process of verifying who the caller is. Produces an identity (user ID, client ID). Failure → 401.

**Authorization**: The process of verifying what an authenticated caller is allowed to do. Failure → 403.

**Bearer token**: A credential presented on every request in the `Authorization: Bearer <token>` header. Whoever holds it can use it — transport security is therefore mandatory.

**API key**: A long-lived opaque credential issued to machine clients. Scoped at issuance; must support rotation and revocation.

**OAuth 2.0**: A delegation framework that lets users grant third-party apps access to their resources without exposing their password. Not itself an authentication protocol — it is an authorization delegation protocol.

**Authorization Code flow**: The OAuth 2.0 flow for server-side apps (and public clients with PKCE) where the user authenticates at the auth server, a code is exchanged for tokens by the backend.

**PKCE (Proof Key for Code Exchange)**: An extension to the Authorization Code flow that prevents authorization code interception attacks; essential for public clients (mobile, SPA).

**Scope**: A string label representing a permission requested and (after consent) granted within an OAuth token. Coarse enough for a consent dialog; fine enough to enforce least privilege.

**Access token**: A short-lived credential used on API calls. Often a JWT. Expires quickly.

**Refresh token**: A long-lived credential used only to obtain new access tokens. Never sent to the API itself.

**JWT (JSON Web Token)**: A signed, self-describing token format. Enables stateless verification (no database lookup needed) at the cost of making revocation difficult.

**Stateless verification**: Verifying a token's authenticity using only a public key and the token itself — no call to a central auth database required.

**401 Unauthorized**: HTTP status code meaning unauthenticated — credentials are missing or invalid. Must include `WWW-Authenticate`.

**403 Forbidden**: HTTP status code meaning authenticated but not authorized — the caller's identity is known but the action is not permitted.

**429 Too Many Requests**: HTTP status code indicating the caller has exceeded a rate limit.

**Retry-After**: HTTP response header on 429 (and 503) indicating how long the caller should wait before retrying. Value is a number of seconds or an HTTP-date.

**Rate limiting**: Enforcing a cap on how many requests a caller can make in a time window.

**Token bucket**: A rate limiting algorithm where a bucket holds up to N tokens, refilled at rate R per unit time. Each request consumes one token; bursts are allowed up to bucket size.

**Sliding window**: A rate limiting algorithm that counts requests in the most recent N seconds at any moment. Smoother than fixed-window; avoids boundary bursts.

**BOLA (Broken Object Level Authorization)**: The API security vulnerability where an authenticated caller can access objects belonging to other users by manipulating resource IDs. One of the most prevalent REST API security bugs.

**HSTS (HTTP Strict Transport Security)**: A response header instructing clients to only connect over HTTPS for a specified duration. Prevents protocol downgrade attacks.

**Least privilege**: The security principle that every token, key, and role should have exactly the permissions it needs and no more.

---

## Going deeper

The auth model described in this lesson is the foundation, but the specifics of every piece — OAuth endpoint URLs, JWT library APIs, rate limit header names, token lifetime defaults — vary by provider and framework and change over time. Before implementing, go to the current documentation for whatever identity provider or auth library you are using and verify every detail.

**What to study next:**

- **OpenID Connect (OIDC)**: the thin authentication layer built on top of OAuth 2.0. If OAuth 2.0 is about authorization, OIDC adds the `id_token` for user identity. Most modern "login with X" implementations use OIDC under the hood.
- **OWASP API Security Top 10**: a regularly updated list of the most critical API security risks. BOLA (Broken Object Level Authorization) and excessive data exposure are perennially at the top. Read it; it is practical and short.
- **Token storage security**: where and how to store tokens in mobile apps, SPAs, and server-side apps each has different tradeoffs and attack surface (localStorage vs httpOnly cookies vs secure storage).

**Bridge to L09 — Versioning, Evolution, and the Richardson Maturity Model:**

Once your API is secured and public, it acquires clients you cannot redeploy. The next rung is about living with that reality: how to evolve an API without breaking existing callers, the major versioning strategies, and how to reduce client coupling so that evolution is possible at all.
