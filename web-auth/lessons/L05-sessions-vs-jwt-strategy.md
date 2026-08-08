# Rung 5 — Sessions vs JWT: Choosing a Server-Side Auth Strategy

> **The auth debate developers argue about most and understand least**: stateful sessions and stateless JWTs solve different problems, and the fight between them is really a fight about where you park the revocation cost.

**Tier:** Intermediate  ·  **Lesson handle:** A decision memo picking an auth strategy for three concrete systems (server-rendered monolith, microservices backend, mobile app on a shared API), each with the choice, revocation story, scaling story, and the one knowingly-accepted risk.

---

## Intuition

Picture a hotel keycard system. When you check in, the front desk issues you a plastic card. That card has a random-looking number printed on its magnetic stripe — it means nothing by itself. Every time you tap it against your door, the door's reader phones the front desk computer and asks: "Is card 4719 currently valid for room 312?" The front desk checks its database and answers yes or no. If the front desk wants to kick you out right now — because you've been throwing room-service trays at other guests — a clerk deletes your entry in the database. The next time you tap, the door says no. Revocation is instant, total, and unambiguous. This is a **server-side session**. The credential you carry is a meaningless opaque pointer. All the real state lives back at the front desk.

Now imagine a music festival with wristbands. You buy a ticket and the booth puts a wristband on your wrist — a physical band printed with your name, your access tier (general admission vs backstage), and a holographic expiry sticker that says "valid until 11 PM." Every gate attendant can look at your wrist and verify you're allowed in. They check the hologram, they glance at your tier, and they wave you through. Nobody calls a central office. The festival could have ten thousand gates scattered across a hundred-acre site and every one of them works independently. This is a **JWT**. The credential carries all the claims. Any service that knows the signing key can verify it without any shared state.

Now here's the uncomfortable part of the wristband story. Say you bought a general-admission wristband and resold your extra backstage wristband to a scalper on the way in. The festival discovers this at 8 PM. They cannot revoke that wristband. It says "valid until 11 PM" right there on the band. They could patrol and physically cut it off — but that only works if they can find the scalper in a crowd of ten thousand. What they can do instead is institute a denylist: someone at the backstage gate now has a tablet showing "wristband serial 8847 is banned." But now that gate is making a database call. The gate that was fully independent just became a session gate wearing a wristband costume.

This is the truth that gets buried in the JWT hype cycle: **JWTs relocate the revocation problem, they do not remove it.** If you need instant revocation — the user logs out, an admin bans an account, a token is stolen — you must add a mechanism outside the token itself. That mechanism has a cost. Sometimes that cost is lower than the cost of a session store. Sometimes it's higher. The choice between sessions and JWTs is really a conversation about where you want that cost to land, and what failure modes you're willing to accept.

---

## What's actually happening

### Stateful sessions: identity lives on the server

In a classic server-side session, the authentication event produces a **session record** on the server. That record lives in some storage — originally in-process memory, more commonly a database table or a fast in-memory store like Redis. The server generates a random, unguessable **session ID** — a string that has no embedded meaning — and sends it to the browser in a `Set-Cookie` header. The browser stores it and sends it automatically on every subsequent request.

When a request arrives, the server takes the session ID out of the cookie, looks it up in the session store, and fetches the associated identity and permission data. The request is then processed as that user. No signature to verify. No claims to decode. Just a database read.

The power of this model is **revocation**: destroying a user's session is a single delete or update in the session store. It takes effect on the very next request. If you want to force logout all active sessions for a compromised account, you delete or invalidate all rows belonging to that user. Done. Instant. The session ID in the user's cookie now points at nothing.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant D as Session Store

    B->>S: Request with session ID cookie
    S->>D: Look up session ID
    D-->>S: Identity and permissions
    S-->>B: Response as authenticated user

    Note over D: Admin deletes session row
    B->>S: Next request, same session ID cookie
    S->>D: Look up session ID
    D-->>S: No record found
    S-->>B: 401 Unauthorized
```

*Revocation is a single row deletion, and it takes effect on the very next lookup.*

The cost is the **shared session store as a coordination point**. A single server running its own in-process session store works fine for a monolith. But as soon as you have two servers behind a load balancer, requests from the same user might hit different servers on different requests. If each server has its own in-memory session store, those stores don't know about each other. You either need **sticky sessions** (the load balancer routes a given user to the same server every time, which hurts your ability to distribute load freely) or a **shared session store** (all servers read and write from the same Redis or database instance, which gives you a single coordination point and a new failure domain). Neither option is catastrophic, but both require deliberate architecture. The shared session store becomes a component you have to operate, monitor, back up, and scale.

There is also a subtle session lifecycle complexity. Sessions accumulate. Abandoned sessions — the user closed the tab without logging out — sit in the store consuming space until their TTL expires. You need to think about session cleanup, TTL tuning, and what you do when the session store is unreachable (fail-open is dangerous, fail-closed means an outage).

### Stateless JWTs: identity travels in the token

A JWT (JSON Web Token) is a signed, self-contained package of claims. When a user authenticates, the server mints a JWT containing claims like `sub` (user ID), `iss` (who issued it), `exp` (when it expires), and whatever application-specific data you need — roles, plan tier, tenant ID. The server signs this with its private key (for RS256) or a shared secret (for HS256) and hands it to the client. The client stores it somewhere and presents it on each request, typically in the `Authorization: Bearer <token>` header.

When any service receives the request, it verifies the JWT: check the signature, check `exp`, check `iss`, check `aud`. If all checks pass, the service trusts the claims without consulting any external store. Verification is a pure computation. No database round-trip, no network call, no shared state required.

This is attractive in a **microservices** topology. You have a user service, an order service, a payment service, a recommendation service. With sessions, each service either needs to call a central session store or delegate auth checks to a dedicated service — adding latency and coupling. With JWTs, each service can verify independently. You deploy the public key to each service (or pull it from a JWKS endpoint), and from that point on each service handles auth autonomously.

The cost is revocation. A JWT is valid until `exp`. If the user logs out, you can delete the token from the client's storage, but if an attacker already copied that token, it remains valid. If an admin disables an account, any JWT that user holds continues to work until expiration. If you discover a privilege escalation bug and need to invalidate all tokens that carry an outdated role claim — you cannot. The token is signed and the claims are immutable.

**Short-lived tokens** are the first-order mitigation. If your access token expires in five minutes, the damage window from a stolen token is five minutes. This is tolerable for many threat models. The tradeoff is that five-minute tokens expire aggressively, so you need a **refresh token** flow — a longer-lived credential the client can use to obtain a new access token without re-authenticating. This push revocation cost into the refresh-token boundary: you can revoke refresh tokens (they're usually stored server-side), so you can cut off the renewal pipeline even if an outstanding access token has a few minutes left on it.

```mermaid
sequenceDiagram
    participant C as Client
    participant Svc as Service
    participant A as Auth Service

    C->>Svc: Request with access token
    Svc->>Svc: Verify signature, exp, iss, aud
    Svc-->>C: Response, no lookup needed

    Note over C: Access token expires
    C->>A: Refresh token
    A->>A: Check refresh token record
    A-->>C: New access token

    Note over A: Admin revokes refresh token record
    C->>A: Refresh token, next renewal attempt
    A-->>C: Denied, must re-authenticate
```

*Verification stays lookup-free until the token expires, revocation lands on the refresh boundary instead.*

The second mitigation is a **denylist**: a fast store (typically Redis) where you record revoked token IDs (`jti` claim) and check on each request. But now you're doing a Redis lookup on every request — and you've essentially rebuilt sessions using JWTs as the key. You've added the complexity of JWT verification on top of the complexity of a lookup store, getting the costs of both and the benefits of neither in terms of revocation.

### The real spectrum: named hybrids between the poles

The industry has converged on several middle-ground patterns that are more commonly right than either pure pole.

**Short-lived access token + longer-lived refresh token.** The access token lives for minutes to a few hours and is validated by signature alone — no lookups. The refresh token lives for days to weeks and is stored server-side (or checked against a server-side record on each use). When the access token expires, the client exchanges the refresh token for a new access token. Revocation at the access-token level requires waiting for expiry (or a denylist for the rare case); revocation at the refresh-token level is instant. Most OAuth2 and OIDC implementations use this pattern. It pushes the per-request lookup cost off the hot path and reserves lookup for the much less frequent token refresh event.

**Denylist for sensitive operations.** Rather than checking the denylist on every request, you only check it on operations that matter — password changes, payment initiations, permission changes. High-traffic read requests pass on signature alone. This is a selective stateful check grafted onto a stateless baseline.

**Hybrid stateless token referencing a light record.** The JWT carries basic claims but also a reference to a server-side record (a session or a user record) that holds the authoritative state (roles, flags, ban status). Services that need to trust only basic identity check the JWT signature. Services that need authoritative permission state fetch the record. This adds back a lookup for sensitive services while keeping the common case fast.

**Shared session store with a fast read layer.** Classic sessions but with Redis in front of the session store and read replicas to handle horizontal scale. This is sessions done right for a high-traffic monolith or a small number of services that all trust the same session store.

### System-driven choice: what the architecture tells you

There is no universally correct answer. There are architectures that favor one approach and failure modes you choose to accept.

**Server-rendered monolith with a single database.** Sessions are almost always the right default here. You already have a database. A sessions table is trivial. Revocation is instant and free. You have no cross-service token-passing problem. The only scaling concern is if you grow to multiple servers, and at that point you add Redis for the session store — a well-understood operation. The main reason developers reach for JWTs in a monolith is fashion, not engineering need.

**Microservices backend with multiple independent services.** JWTs (specifically short-lived access tokens from an authorization server) start to shine here. Each service can verify independently. You avoid coupling every service to a central session store. The accepted tradeoff is that access tokens cannot be instantly revoked — you accept a short damage window (however long access tokens live) as the cost of avoiding per-request shared-store coupling. You close the refresh-token boundary tightly.

**Mobile app consuming a shared API.** Mobile clients are public clients — they cannot keep a server-side session of their own in any meaningful sense. JWTs with refresh tokens are the natural fit. The client stores the tokens (carefully, in the platform's secure credential store), presents the access token on API calls, and refreshes when it expires. The API server verifies JWT signatures with no per-request lookup. Revocation works at the refresh-token level.

These aren't the only three architectures in the world, but they illustrate that the choice is a function of the system's shape, not a philosophical stance.

---

## The workflow (copy this)

Use this sequence when you need to commit to an auth strategy for a new system.

1. **List your constraints explicitly.** Write down answers to: How many servers will this run on? How many distinct services need to verify identity? What are the clients (browsers, mobile apps, other services)? What is the consequence of a compromised credential not being revocable immediately? Do you have an existing session store or database? What is your peak request rate?

2. **Identify your revocation requirement.** Ask: "If an admin disables this user's account at 2:14 PM, when is it acceptable for that user to still have access?" If the answer is "immediately" — sessions (or a denylist on JWTs) are required. If the answer is "within five minutes" — short-lived JWTs with no denylist may be acceptable. If the answer is "within 24 hours" — you have a lot of flexibility.

3. **Count the service-verification boundaries.** If one service verifies identity, a centralized session store is manageable. If ten services independently verify identity, each one coupling to a central store starts to add latency and failure surface. More services push you toward self-contained tokens.

4. **Choose a strategy from the spectrum.** Place yourself at one of these points: (a) server-side sessions with a shared store; (b) sessions with a Redis read layer; (c) short-lived JWTs with refresh tokens and no denylist; (d) short-lived JWTs with a selective denylist on sensitive ops; (e) hybrid reference tokens. You do not need to invent something new.

```mermaid
flowchart TD
    Q1{"When must revocation<br/>take effect?"}
    Q1 -->|Immediately| A["Sessions, or JWTs with a denylist"]
    Q1 -->|"Within minutes"| Q2{"How many services<br/>verify identity?"}
    Q1 -->|"Within a day, flexible"| Q2

    Q2 -->|One| B["Sessions, shared store is manageable"]
    Q2 -->|"Many, independent"| C["Short-lived JWTs with refresh tokens"]

    A --> D["Name the accepted failure mode"]
    B --> D
    C --> D
```

*The revocation requirement and the number of verifying services are the two questions that actually decide this, everything else is a variant.*

5. **Name your accepted failure mode explicitly.** Write it down. "We accept that a stolen access token is valid for up to N minutes." Or: "We accept that our shared Redis session store is a single coordination point and if it fails, authentication fails." Or: "We accept that logout only removes the local token; a stolen token is usable until expiry." This is the most important step. If you cannot name a failure mode, you have not finished the decision.

6. **Design the token or session lifecycle to bound your failure mode.** Short access TTLs, refresh-token rotation, session TTL settings, and graceful degradation on store unavailability are all tools for making your accepted failure mode as small as possible.

---

## Produce the artifact

Below is the template for the three-system decision memo. Copy this, fill it in for your actual systems, and store it somewhere your team can find it — ideally alongside your architecture decision records.

```markdown
# Auth Strategy Decision Memo

**Date:** YYYY-MM-DD
**Author:** <your name>
**Systems covered:** Monolith, Microservices Backend, Mobile API

---

## System 1: Server-Rendered Monolith

**Choice:** Server-side sessions backed by [PostgreSQL sessions table / Redis]

**Revocation story:**
- Logout: delete session row → takes effect on next request (immediate)
- Admin disable: delete all session rows for user → immediate
- Compromised session ID: delete row → immediate
- No token lifespan to outlive revocation

**Scaling story:**
- Single server: in-process or DB-backed sessions, no extra infrastructure
- Multiple servers: shared Redis session store; Redis becomes a coordination point
  and failure domain — mitigated by Redis replica + health checks
- Sticky sessions: NOT used (prefer shared store for clean load distribution)

**Accepted failure mode:**
If the shared session store (Redis) is unavailable, authentication fails closed —
users cannot log in or have requests verified. We accept a brief auth outage
during Redis downtime in exchange for instant revocation capability.

---

## System 2: Microservices Backend

**Choice:** Short-lived access tokens (JWTs, signed RS256) + longer-lived
refresh tokens stored server-side in the auth service

**Access token TTL:** ~15 minutes (tune to threat model)
**Refresh token TTL:** 7 days, sliding on use

**Revocation story:**
- Access token: cannot be revoked before expiry; damage window = TTL (15 min)
  — acceptable given the short window
- Refresh token: stored server-side in auth service; revoke = delete record →
  user must re-authenticate on next refresh cycle
- Admin disable: revoke all refresh tokens for user → access within current
  token window, no renewal possible after that window closes
- Selective denylist: applied only on payment/permission-change endpoints

**Scaling story:**
- Each microservice verifies JWT signature independently (no shared store coupling
  on the hot path)
- Public key distributed via JWKS endpoint hosted by auth service; services cache
  with TTL, auto-rotate on kid mismatch
- Refresh token store (auth service DB) is the only coordination point, hit only
  on token refresh — much lower frequency than per-request

**Accepted failure mode:**
A stolen access token is usable for up to 15 minutes after revocation.
We accept this window as the cost of eliminating per-request shared-store
coupling across N microservices.

---

## System 3: Mobile App on a Shared API

**Choice:** Short-lived access tokens (JWTs) + refresh tokens, stored in
platform secure credential store (iOS Keychain / Android Keystore)

**Access token TTL:** ~30 minutes (mobile networks are less reliable;
longer TTL reduces refresh noise)
**Refresh token TTL:** 30 days, with refresh-token rotation on each use

**Revocation story:**
- Logout: delete tokens from device storage + revoke refresh token server-side
- Token theft (device stolen): revoke refresh token → thief cannot renew;
  current access token valid up to 30 min
- Forced re-auth (password change, MFA enrollment): revoke all refresh tokens
  for user
- Selective denylist: on account-critical endpoints only

**Scaling story:**
- API servers are stateless with respect to access-token verification —
  horizontally scalable without session store
- Refresh-token store is the only stateful component; scaled independently
  as a dedicated auth service

**Accepted failure mode:**
A stolen device with a cached access token gives an attacker up to 30 minutes
of API access. We accept this window. We mitigate by making the access-token
TTL the ceiling on damage without theft of the refresh token; and by keeping
sensitive operations behind step-up prompts that cannot be satisfied by a
cached token alone.
```

---

## Pitfalls

**Pitfall 1: Choosing JWT for a monolith out of fashion**

The tell: you implement JWT for your single-server Django or Rails app because everyone on the internet says JWTs are modern. Six months later, you discover you need real logout (users expect clicking "log out" to actually log them out), and you build a denylist table that you check on every request. Now you're doing a database lookup per request — which is what sessions do, except sessions do it with far less per-request CPU overhead (no base64-decode, no JSON parse, no HMAC verify) and give you a simpler mental model.

Fix: default to sessions for monoliths. JWT is not an upgrade from sessions; it is a different tradeoff. If you have one service that already has a database, sessions are almost always the lower-complexity choice.

---

**Pitfall 2: Assuming JWT equals scalability with zero revocation cost**

The tell: the architecture document says "we use JWTs so we don't need a shared state store" — but the access tokens have a 24-hour TTL, and there's no denylist, and the security policy says compromised accounts must be locked immediately.

Fix: recognize that long-lived JWTs with no revocation mechanism are only acceptable when the consequence of a credential being valid for its full lifetime after compromise is tolerable. For most applications, it isn't. Shorten TTLs. Add refresh-token revocation. Name the failure mode you accept.

---

**Pitfall 3: Long-lived access tokens with no refresh mechanism**

The tell: you issue access tokens with 7-day or 30-day expiry because you want to avoid the complexity of refresh tokens. Users stay logged in for weeks, you never see auth errors, and it feels clean.

Fix: long-lived access tokens maximize the damage window on theft. They also mean you can't easily push out claim updates (new roles, changed permissions) — the old claims ride in the token until expiry. Short-lived access tokens with a refresh flow are the industry-standard mitigation. The refresh flow adds a small amount of complexity; it buys you a damage window measured in minutes rather than weeks.

---

**Pitfall 4: Ignoring the shared-store failure domain when scaling sessions**

The tell: you've moved from one server to three servers and you've set up a Redis session store. You've never tested what happens when Redis goes down. In production, Redis has a fifteen-minute incident. Every single logged-in user is logged out and cannot log back in for the duration.

Fix: treat the session store as a first-class reliability concern. Plan for Redis unavailability explicitly: fail closed (auth fails during outage — safer, harder on users) or graceful degradation (short window of session data cached in-process with a stale-data risk). Use replication and health checks. Set appropriate Redis connection timeouts so a hung Redis doesn't cascade into your web servers stalling.

---

**Pitfall 5: Never naming the accepted failure mode**

The tell: the architecture document describes the token strategy but doesn't say what happens when a token is stolen or a session is hijacked. The team has a vague sense that JWTs are "more secure" or that sessions are "tried and true" without having thought through the actual risk profile.

Fix: write it down. "A stolen access token is usable for N minutes." "A leaked session ID is usable until the session TTL of N hours expires or until we detect and revoke it." Naming the failure mode forces the team to decide whether that window is acceptable for the system's threat model, and it forces the right conversations about TTL tuning and incident response.

---

**Pitfall 6: Storing JWTs in localStorage without thinking through XSS**

The tell: you store access tokens in `localStorage` for convenience — it's easy to read in JavaScript and survives page refreshes. The threat model section of your design doc doesn't mention XSS.

Fix: localStorage is readable by any JavaScript running on your origin. A single XSS vulnerability exfiltrates every stored token. For browser clients, HttpOnly cookies are the standard defense — they're sent automatically and can't be read by JavaScript. The tradeoff (revisited from rung 3) is CSRF exposure, mitigated by SameSite and CSRF tokens. Where possible, keep tokens out of JavaScript-accessible storage. If you must use non-cookie storage (e.g., a cross-origin API where cookies won't fly), acknowledge the XSS exposure and invest heavily in Content Security Policy.

---

## Terms used

- **Stateful**: a system design where the server holds meaningful state between requests (session records, user data) that subsequent requests depend on. Revocation is easy; shared state is the cost.

- **Stateless**: a system design where each request carries everything needed for the server to process it independently, with no per-user state on the server. Horizontal scaling is easy; revocation without additional mechanisms is impossible.

- **Server-side session**: the canonical stateful auth mechanism — the server creates a session record on login, issues an opaque session ID to the client (typically via a cookie), and looks up the record on each request. All identity state lives server-side.

- **Self-contained token**: a credential (typically a JWT) that embeds all identity claims within itself and can be verified by any party with the signing key, without consulting any external store.

- **Revocation**: the act of invalidating a credential before its natural expiry. Trivial for sessions (delete the record); requires extra mechanisms for self-contained tokens.

- **Denylist (token)**: a server-side list of token identifiers (`jti` values) that have been explicitly invalidated. Checked on each request to catch revoked tokens that haven't yet expired. Adds back a lookup cost, making stateless tokens partially stateful.

- **Access token**: a short-lived credential (often a JWT) presented with each request to prove the bearer's identity and permissions. Intended to live for minutes to a few hours.

- **Refresh token**: a longer-lived credential used to obtain new access tokens without requiring the user to re-authenticate. Typically stored server-side (or checked against a server-side record) to enable revocation.

- **Horizontal scaling**: running multiple instances of a service in parallel to handle increased load. Sessions complicate horizontal scaling because session state must be shared across instances; stateless token verification scales horizontally with no additional coordination.

- **Sticky session**: a load-balancing configuration that routes a given client to the same server instance on every request, allowing in-process session stores to work. Reduces load-balancing flexibility and makes individual server failures more disruptive to affected users.

- **Shared session store**: a single external data store (commonly Redis) that all server instances read and write for session data. Enables proper horizontal scaling of sessions but introduces a coordination point and a new failure domain.

- **TTL (time to live)**: the maximum lifespan of a credential — a session record, an access token, or a refresh token. After TTL, the credential is no longer valid regardless of explicit revocation. TTL tuning is the primary lever for bounding damage windows.

- **Opaque token**: a credential (such as a session ID) that has no embedded meaning on its own; its validity and associated data must be looked up in a store. Contrast with a self-contained token.

- **Token**: broadly, any credential that represents an assertion of identity or permission. The term covers session IDs, JWTs, refresh tokens, and API keys depending on context.

- **Horizontal scaling**: (see above)

- **Claims**: the assertions embedded in a JWT — `sub`, `exp`, `iss`, `aud`, roles, permissions, tenant ID, etc. Claims are signed but (in a standard JWT) not encrypted; anyone can read them.

---

## Going deeper

**Read:**
- The OAuth 2.0 Bearer Token spec (RFC 6750) and the Token Revocation spec (RFC 7009) — even if you're not using OAuth2, these documents sharpen thinking about what it means to present and revoke tokens.
- Your session store's documentation on TTL, replication, and eviction policies. Redis has multiple eviction modes; understanding them prevents surprise behavior when the store fills up.
- Literature on the "logout problem" in stateless tokens — there are several published approaches (denylist, short TTL + silent expiry, user-session version counter) and each has a named tradeoff.

**Practice:**
- Write the three-system memo from the artifact section for a real or hypothetical project you're working on. The act of writing "accepted failure mode" is often where the real clarity arrives.
- Implement both patterns in a toy project: a simple Express or FastAPI app with server-side sessions backed by a session table, and the same app with short-lived JWT access tokens and a refresh endpoint. Observe the difference in logout behavior. Try revoking a credential immediately in each system.
- Stress-test your mental model: for each system you pick, write down the incident response playbook for "a credential was compromised." Sessions: delete the row. JWT with no denylist: wait for expiry, or add a denylist. This exercise surfaces whether your TTLs and revocation mechanisms are actually fit for purpose.

**Bridge to Rung 6:**
Everything on this rung assumed *your application* is issuing the credentials. But what happens when your users want to log in with Google, or your API needs to act on behalf of a user across services from a different company? Now the party issuing the token (Google's auth server) is separate from the party consuming it (your application). You need a protocol for delegated authorization — for one party to grant another party limited access on its behalf, without handing over a password. That protocol is OAuth2. Rung 6 covers the four OAuth2 roles, the authorization-code grant from start to finish, and why "Login with Google" is not actually about authentication at its core.
