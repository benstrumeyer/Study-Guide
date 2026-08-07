# Level 6 · Authentication, Authorization, and the Security Baseline

By now you can build an API (L3) backed by a well-modeled relational store (L4) with a data layer that scales reads and shields the database with caching (L5). All of that data is currently behind an open door: anyone who can form an HTTP request can call your endpoints and read or write anyone's rows, because nothing in the stack asks "who is this, and should they be allowed to do that." This level closes that door. It is also the first level where the cost of getting it wrong is not a slow query — it is a data breach, a lawsuit, a headline. Everything here is about discipline, not cleverness: use the boring, well-understood mechanism, apply it consistently, and never improvise cryptography or trust models.

The level builds directly on what came before. Password storage reuses your relational store from L4. Sessions live in your database or the Redis you met in L5. Every attack in the OWASP section is a misuse of a mechanism you already built — SQL injection abuses the SQL from L4, broken access control abuses the resource model from L3. Nothing here is new machinery; it is a new set of rules for the machinery you already have.

## Authentication vs. authorization: the distinction that must never blur

The single most important sentence in this level: **authentication answers "who are you," authorization answers "what may you do."** They are sequential and independent. A request first proves an identity, and only then does the system decide whether that identity may do the specific thing it is asking to do. You can be authenticated and still denied — you proved you are Alice, but Alice may not delete other people's posts. You can also, dangerously, be authorized without proper authentication if a system trusts a "role" claim from a token it never verified.

Conflating the two is the most common root cause of real breaches. A system that checks "is there a valid session cookie?" and then lets the request touch *any* resource has authentication but no authorization. A system with an elaborate role system but a login form vulnerable to SQL injection has authorization with no real authentication underneath — roles are meaningless if anyone can become any user. Keep them as two separate questions with two separate code paths, audited independently: "how do we know this is really the user?" and "given that it is, should this action on this resource be permitted?"

> **Common misconception:** "The user is logged in" is not an authorization check. A valid session proves identity; it says nothing about whether that identity may touch the specific resource in the request.

## Identity and credentials

Identity is the durable thing a user proves control of. A credential is the proof mechanism: a password, a cryptographic key, a one-time code, a certificate. The backend never *possesses* the credential — it verifies a credential against a stored representation and, on success, issues its own artifact (a session or token) meaning "this request already proved who it is."

This explains the shape of the rest of the level: authentication happens once, at login, and the system then needs a way to *remember* that it happened, cheaply, on every subsequent request, without re-running the expensive credential check. Sessions and tokens are the two competing answers to "how do we remember."

## Password storage done right

If you learn exactly one fact from this level: **never store a password in a form you could read back.** Not plaintext, not encrypted-and-decryptable, not a fast hash like plain SHA-256 or MD5. Databases get breached; the only question that matters is what an attacker can do with the leaked table. Plaintext hands over every account instantly — plus every other site those users reused the password on. A fast general-purpose hash barely slows the attacker: modern GPUs compute billions of SHA-256 hashes per second, so hashing a huge list of common passwords and matching against your table cracks a large fraction of real-world passwords in hours.

The fix is a hash function that is *deliberately, tunably slow* — bcrypt, scrypt, or argon2 (argon2id specifically, if choosing fresh today). These are purpose-built so one hash costs real, hard-to-parallelize time and memory, dropping an attacker from billions of guesses per second to thousands or millions per password — turning a catastrophic breach into a merely bad one. Each also **salts** automatically: a random per-password value is mixed in before hashing and stored alongside the hash, so two users with identical passwords get different hashes and an attacker cannot precompute one giant hash-to-password table for your whole user base — each hash must be attacked individually.

Concretely: at signup you call something like `bcrypt.hash(plaintextPassword, costFactor)` and store only the resulting hash string (bcrypt bundles the salt and cost factor inside it). At login you call `bcrypt.compare(suppliedPassword, storedHash)`, which re-derives the hash with the same salt and cost and does a constant-time comparison. Nothing is ever decrypted — the transformation is one-way by design. The cost factor is a dial: set it as high as your login latency budget tolerates, and ratchet it up as hardware gets faster — production systems check the stored cost factor on each successful login and silently re-hash if it's stale.

The staff-level instinct here is suspicion of anything homegrown. Don't write your own hashing scheme, don't invent your own salt handling, don't "improve" on bcrypt. This is one of the few areas where cleverness is actively dangerous — use the library everyone uses, configured the boring way.

> **Common misconception:** "Hashed" is not enough — a fast hash (SHA-256, MD5) offers little protection against offline cracking. The requirement is a *slow, salted* password-hashing function.

## Sessions vs. token-based auth

Once identity is proven at login, every subsequent request needs a way to say "it's still me" without re-entering a password. There are two dominant approaches, and choosing between them is a real architectural decision, not a stylistic one.

**Server-side sessions.** On login, the server generates a random, unguessable session ID, stores a server-side record (in the database, or more commonly Redis, per L5) mapping that ID to the user, and sends the ID to the browser in a cookie. Every subsequent request carries the cookie; the server looks the ID up in its store and, if found, treats the request as that user. The session ID is a pointer, not a payload — meaningless without the server-side lookup.

The killer feature of sessions is **revocation**: to log a user out, or force-expire every session after a suspected breach, delete the rows from the store. It takes effect immediately, everywhere, because every request must hit that store to be valid. The cost is that the session store becomes shared, always-consulted infrastructure — every request pays a lookup, and multiple app instances behind a load balancer must all see the same store (which is why session stores live in Redis rather than in-process memory: an in-process store breaks the moment the load balancer routes the user to a different instance).

**Token-based auth (JWT).** A JSON Web Token is a signed, self-contained bundle of claims — user ID, roles, an expiry timestamp — Base64-encoded and cryptographically signed by the server. On login the server issues the token; the client sends it back (typically `Authorization: Bearer <token>`) on every request; the server verifies the signature and reads the claims directly, with **no database lookup at all**. That is the entire appeal: any instance can verify any token independently, with no shared session store — which is why JWTs are the default reflex in distributed and microservice systems.

The tradeoff is the mirror image: **JWTs are hard to revoke before they expire.** Once signed, a JWT is valid until its `exp` claim says otherwise, and there is no central place to delete it from — no lookup was the whole point. With a long expiry, a stolen token remains usable for the whole window even after the user "logs out" client-side (which only deletes the browser's copy; the server never tracked the token as a distinct object). Real systems mitigate with imperfect patches: keep JWT lifetimes short (minutes, not days) paired with a longer-lived, revocable, database-checked refresh token; or maintain a server-side denylist of revoked token IDs checked on every request (quietly reintroducing the lookup you were avoiding, for a hopefully smaller set); or accept the exposure window as a sized, deliberate tradeoff. There is no version of JWT that gives you session-style instant global revocation for free — stating that limitation clearly is what separates someone who chose JWT deliberately from someone who chose it because it sounded modern.

```mermaid
sequenceDiagram
    participant B as Client
    participant S as Server
    participant R as Session store (Redis)
    Note over B,R: Session-based
    B->>S: POST /login (credentials)
    S->>R: create session record
    S-->>B: Set-Cookie: session_id
    B->>S: GET /orders (cookie)
    S->>R: lookup session_id
    R-->>S: user identity
    S-->>B: 200
    Note over B,R: JWT-based
    B->>S: POST /login (credentials)
    S-->>B: signed JWT (no server record)
    B->>S: GET /orders (Authorization: Bearer)
    S->>S: verify signature, read claims
    S-->>B: 200
```

**Sessions pay a store lookup on every request but can revoke instantly; JWTs skip the lookup entirely but can't be recalled once issued.**

| | Server-side sessions | JWT |
|---|---|---|
| Per-request cost | Store lookup | Signature verification only |
| Revocation | Instant, global (delete the row) | Hard — wait for expiry, or denylist/refresh-token patches |
| Shared infrastructure | Session store required by all instances | None |
| Best fit | "Logout must mean logout now"; security-sensitive apps | Distributed systems where avoiding a shared store matters most |

The practical decision rule: if you need instant, unconditional revocation and can tolerate a shared session store, use sessions. If avoiding a shared, synchronously-consulted store matters more, use short-lived JWTs plus a refresh-token mechanism. Many production systems land on a hybrid: short-lived JWT access tokens for speed, backed by a revocable, database-checked refresh token for the moments that matter.

> **Common misconception:** "Logging out" of a JWT system does not invalidate the token — it only deletes the client's copy. The token remains valid until expiry unless you built a server-side revocation mechanism.

## Cookie security flags

If a cookie carries a session ID (or a JWT — some architectures do), the cookie's own attributes are part of your security posture:

- **HttpOnly** — the browser withholds the cookie from JavaScript entirely (`document.cookie` cannot see it). This stops an XSS attack from reading and exfiltrating the session cookie.
- **Secure** — the cookie is sent only over HTTPS, never plaintext HTTP, so it can't be sniffed on the network path.
- **SameSite** — controls cross-site sending. `Strict` withholds the cookie on any cross-site navigation; `Lax` (the modern browser default) sends it on top-level navigations but not on cross-site subresource requests or foreign form posts; `None` (requires `Secure`) sends it everywhere — rare, and usually a sign to reconsider the design. `Strict` or `Lax` is your primary structural defense against CSRF, covered below.

Set all three by default on any auth-carrying cookie. There is essentially never a legitimate reason for a production session cookie to skip `HttpOnly` or `Secure`.

## OAuth2 and OpenID Connect

So far this level assumes you run your own login form and own the password. Often you'd rather not — you want "Sign in with Google" so you never touch a password, or you want a third-party app to act on a user's behalf without seeing their credentials. OAuth2 and OIDC solve two different problems that get conflated constantly.

**OAuth2** is a *delegation* framework: it lets a third-party application obtain a scoped, limited **access token** to call an API on a user's behalf, without ever seeing the user's password. The roles: the **resource owner** (the user), the **client** (the app requesting access), the **authorization server** (issues tokens — Google, Okta, your own auth service), and the **resource server** (the protected API, which trusts the authorization server's tokens). The dominant flow today is **authorization code with PKCE**: the client redirects the user to the authorization server's login page; the user authenticates there (the client never sees the password); the authorization server redirects back with a short-lived authorization code; the client exchanges the code (plus a PKCE verifier it generated up front, whose hashed challenge it sent earlier) for an access token via a back-channel call. PKCE closes a real hole: without it, anyone who intercepts the authorization code in transit (easy on a mobile deep link or misconfigured redirect) can exchange it for a token. PKCE ties the code to a secret only the original requester holds, so an intercepted code alone is useless.

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant C as Client app
    participant A as Authorization server
    C->>C: generate PKCE verifier + challenge
    C->>U: redirect to auth server (with challenge)
    U->>A: login + consent (password never touches client)
    A->>U: redirect back with authorization code
    U->>C: authorization code
    C->>A: exchange code + verifier (back channel)
    A-->>C: access token (+ ID token if OIDC)
```

**The client never sees the password, and PKCE makes an intercepted authorization code worthless without the verifier only the client holds.**

Note what OAuth2 does **not** natively give you: identity. An access token proves "this client may call this API with this scope," not "this is Alice." That gap is what **OpenID Connect (OIDC)** fills — a thin identity layer on top of OAuth2 that adds an **ID token** (a JWT signed by the authorization server, carrying standardized identity claims like `sub` — the user's stable ID — email, and name). "Sign in with Google" is OIDC, not raw OAuth2: you care about the ID token telling you who the user is, not primarily about calling Google's APIs (though you may want both).

The payoff: you never store, transmit, or hash a third-party password, and you inherit the identity provider's security investment (MFA, breach detection, account recovery). The cost: you now depend on an external service being up, and you must validate ID tokens correctly — verify the signature against the provider's published public keys, check audience, issuer, and expiry. Trusting an unvalidated JWT because "it came from Google's redirect" is a real, exploitable mistake.

> **Common misconception:** OAuth2 alone is not a login protocol. An access token proves delegated API permission, not user identity — using it as "proof of who the user is" without OIDC's ID token is a known vulnerability pattern.

## Authorization models: RBAC, ABAC, and ownership

Authentication tells you the caller is Alice. Authorization is a separate design decision about what Alice may do, with a few standard shapes:

**Role-Based Access Control (RBAC)** assigns each user one or more roles (`admin`, `editor`, `viewer`); permissions attach to roles, not individuals. Authorization becomes "does this user's role include the required permission?" RBAC is simple and auditable (you can list exactly what each role can do) and fits organizations with a small, stable set of job functions. Its weakness is rigidity: real rules are often more specific than a role ("editors can edit articles, except published ones, unless they're the author"), and RBAC alone can't express that without an explosion of ever-more-specific roles.

**Attribute-Based Access Control (ABAC)** evaluates a policy against attributes of the user, resource, and context — department, resource owner, time of day, sensitivity level. It can express exactly the rule above, but the policies are harder to reason about, test exhaustively, and explain to an auditor asking "why was this request allowed?"

**Resource/ownership-based authorization** is the workhorse for the vast majority of everyday backend features — neither pure RBAC nor full ABAC: "a user may edit a resource if `resource.owner_id == current_user.id`." It is a single, simple attribute check, and it is also the single most commonly *missing* check in real applications — endpoints that verify the user is logged in and find the resource by ID, but never verify the user owns it. That gap is broken access control, covered below: the OWASP threat you are most likely to introduce by omission rather than by writing something actively wrong.

Real systems layer these: RBAC for coarse operational permissions ("can this user access the admin panel"), ownership checks for routine CRUD ("can this user edit this record"), and ABAC-style rules only where the business genuinely demands the expressiveness. The staff-level judgment is not picking the fanciest model — it's matching model complexity to how complex your rules actually are, because ABAC's flexibility is also its interpretability cost.

## Where to enforce authorization

"Enforcing authorization at the right layer" deserves explicit naming because getting it wrong is exactly how broken access control happens. The wrong pattern is inconsistent checking — the UI hides a delete button for non-owners (which stops nothing; anyone can curl the API directly), or one endpoint checks ownership and a near-identical endpoint added six months later forgets to, because the check was copy-pasted logic rather than a structural guarantee.

The right pattern is a single, deliberate enforcement layer every protected action passes through — middleware, or a shared authorization function at the top of every relevant handler, not logic re-derived per endpoint. Some teams push it into the data layer itself: a repository method that only ever returns rows scoped to the current user, making it structurally impossible for a handler to fetch someone else's row. That is a strong pattern precisely because it makes "forgot the check" mechanically impossible rather than a code-review risk. Whatever the mechanism: authorization is never a client-side concern, never optional decoration, never re-implemented per feature — it is infrastructure, applied uniformly.

This connects to the **principle of least privilege**: every user, service account, and API credential holds only the permissions its job needs. A background job that only reads orders should have a credential that can only read orders — not one with delete rights on the whole schema because reusing the admin connection string was convenient. Least privilege doesn't prevent breaches, but it bounds the damage: a compromised low-privilege credential can only do low-privilege damage.

## The OWASP Top 10 as concrete, exploitable threats

The OWASP Top 10 is a periodically updated, community-maintained list of the most critical web application security risks. Treating it as a checkbox exercise misses the point; the value is understanding each item as a concrete attack against your specific code. This level's cluster calls out several by name — each is a real mechanism, not a label.

**Injection (SQL injection).** If you build a query by concatenating user input into a SQL string — `"SELECT * FROM users WHERE email = '" + userInput + "'"` — an attacker supplies input that changes the query's *structure*, not just its data. Classic examples: `' OR '1'='1` as the email makes the query match every row; `'; DROP TABLE users; --` attempts to append a destructive statement. The fix, absolute and complete, is the **parameterized query (prepared statement)**: send the SQL with placeholders (`WHERE email = ?` or `WHERE email = $1`) and pass the user's value as a separate parameter the driver binds as pure data, never as query text, no matter what characters it contains. Done correctly this doesn't reduce the risk — it eliminates SQL injection for that query. What keeps the vulnerability alive in real codebases is string-building "just this once" for a dynamic sort column or search feature, because parameterization doesn't work for identifiers (column/table names) — for those, validate against an allowlist of known-safe identifiers instead of interpolating raw input.

**Cross-Site Scripting (XSS).** If your application renders user-supplied content (a comment, display name, bio) into a page without encoding it, and the content contains `<script>...</script>` or an event-handler attribute, the victim's browser executes it as if your site wrote it — because as far as the browser is concerned, your site did. The script runs with your page's privileges: it can read the DOM, make authenticated requests as the victim, and attempt to read `document.cookie` to steal a session (which HttpOnly blocks — but that mitigates the *consequence*, not the *hole*). The actual fix is output encoding: escape user content for the context it's rendered into (HTML-escape for body text, attribute-escape for attributes, JS-string-escape inside scripts) so `<script>` displays as literal text rather than executing. Modern frameworks (React, Vue, most templating engines) auto-escape by default — which is why most real-world XSS happens where someone deliberately bypasses the escaping (`dangerouslySetInnerHTML`, `v-html`, `|safe`) for "just this one rich-text field" without separately sanitizing it.

**Cross-Site Request Forgery (CSRF).** A malicious site open in another tab submits a request to *your* site — say, a POST to `/transfer-funds`. If the victim is logged into your site, the browser automatically attaches their session cookie (cookies attach based on the target domain, not on which page initiated the request), so your server sees a legitimate-looking authenticated request and executes it. The victim clicked nothing on your site; the attacker's page rode their existing session. The two real defenses: the **SameSite cookie attribute** (`Lax` or `Strict` stops the browser attaching the cookie to cross-site-initiated requests — the modern, structural fix) and **anti-CSRF tokens** (a random token embedded in your own pages that must be echoed back on state-changing requests; a cross-site form can't forge it because it can't read your page's content). CSRF is specifically a threat against cookie-based auth — a pure header-based Bearer scheme is naturally immune, because a cross-site form submission has no mechanism to attach an arbitrary header. That's one more factor in the sessions-vs-JWT decision.

**Broken access control.** The one that isn't a clever exploit at all — it is simply the absence of the authorization check discussed above. `GET /orders/12345` correctly requires login, correctly finds order 12345, and returns it — without checking whether it belongs to the logged-in user. Increment the ID and you're reading a stranger's order. This sits at or near the top of real-world vulnerability lists precisely because exploiting it takes no sophistication — just noticing an ID is enumerable — and preventing it takes none either, just discipline: every handler that fetches a resource by ID must also verify the caller may access *that specific* resource.

```mermaid
flowchart TD
    A[Request arrives] --> B{Valid credentials /<br>session / token?}
    B -- no --> R1[401 Unauthenticated]
    B -- yes --> C{Does this identity have<br>the required role/permission?}
    C -- no --> R2[403 Forbidden]
    C -- yes --> D{Does this identity own /<br>may it access THIS resource?}
    D -- no --> R2
    D -- yes --> E[Execute request]
```

**Every protected request must pass all three gates — skipping the third (per-resource) gate is broken access control, the most common real-world hole.**

## TLS everywhere and secrets management

**TLS/HTTPS** encrypts and authenticates the connection between client and server, and it is non-negotiable for any traffic carrying credentials, session cookies, or personal data — in practice, all traffic. Without it, anyone on the network path (shared Wi-Fi, a compromised router, an ISP) reads requests and responses in plaintext, including the password field and session cookie you worked so hard to protect at rest. TLS is commonly terminated at a reverse proxy or load balancer (tying back to L2) rather than in application code, but the requirement — every hop encrypted, no plaintext HTTP fallback in production — belongs to this level's posture regardless of where it's implemented.

**Secrets management** is the discipline of keeping credentials — database passwords, API keys, signing keys, third-party tokens — out of source code entirely. A secret committed to a git repository is compromised the moment it's pushed, permanently, because git history doesn't forget: rotating the secret is mandatory; deleting the commit is not sufficient, since it may already be cloned, cached, or indexed. The standard pattern is injecting secrets at runtime via environment variables (simpler deployments) or a dedicated secret store/vault (real compliance or rotation requirements) — never hardcoded, never in `.env` files that get accidentally committed, and never logged. A surprisingly common leak vector is a debug log statement that dumps an entire request or config object, secrets included.

## Input validation as a security boundary

L3 covered input validation as an API-design discipline — reject malformed requests early with clear errors. This level reframes the same practice as a *security* boundary: validation at the edge is the first and cheapest opportunity to reject input shapes that later become injection, XSS, or resource-exhaustion attacks. An email field actually checked for email shape rejects a chunk of injection attempts before they reach a query. A length limit on a bio field prevents a multi-megabyte payload designed to exhaust memory or storage. Validation is not a substitute for parameterized queries or output encoding — those remain mandatory even for "already validated" input, because validation logic itself can have gaps — but it is a real, additive layer of defense, and plenty of malicious input is syntactically valid data that just happens to also be an attack.

## Rate limiting as an abuse control

Rate limiting caps how many requests a client (by IP, API key, or account) may make in a time window. It belongs in this level because its purpose here is defensive rather than operational (the deeper reliability angle, including token-bucket mechanics, is L9's territory). The threats: brute-forcing a login endpoint with millions of password guesses, scraping your dataset through a public API, or hammering a password-reset endpoint to spam a user. A login endpoint with no rate limit makes your (correctly bcrypt-hashed) password check the *only* thing standing between an attacker and account takeover — bcrypt's slowness helps, but an attacker distributing guesses across parallel requests, or targeting a few high-value accounts, still makes meaningful progress against an unlimited endpoint. Rate limiting on authentication endpoints (login, signup, password reset, token refresh) is a baseline expectation, not optional hardening.

## How a staff engineer actually thinks about this level

The unifying instinct: **use the standard, boring mechanism, and apply it uniformly, by construction rather than by discipline alone.** Every vulnerability described here — weak password storage, session fixation, XSS, CSRF, broken access control — has a known, complete fix that has existed for years. Nobody gets breached by SQL injection because parameterized queries are hard; they get breached because one query, written under deadline pressure, skipped it. The staff-level move is architectural: put the authorization check where skipping it is impossible (a user-scoped repository method, mandatory middleware), put the query layer behind an ORM or query builder so raw string concatenation is the conspicuous path rather than the default, and run every threat-modeling exercise as "where does someone have to *remember* to do the right thing" — because anywhere that's true is where the eventual breach lives. Security is not a feature you add; it's a property of how consistently your defaults are the safe defaults.

## Prove it

Add authentication and authorization to the service you built for L3/L4: implement signup and login with correctly hashed passwords (bcrypt, scrypt, or argon2 — never plaintext or a fast general-purpose hash), issue either a server-side session or a JWT, and write down explicitly why you chose it — including, concretely, how you would revoke access if a token or session were compromised right now. Protect every write endpoint with authentication, and enforce an ownership rule so a user may only edit or delete their own resources, with the check living in one consistent, structural place rather than copy-pasted per handler. Then write a short threat note that walks through your actual design and states, specifically, how it defends against SQL injection (name the mechanism — parameterized queries, and where), CSRF (SameSite, a token, or structural immunity from a non-cookie auth scheme), and broken access control (point at the ownership check and explain what happens if a new endpoint ever omits it). Completing this demonstrates you can build the identity and access layer of a real system deliberately rather than accidentally — the exact gap the rubric names between this level and L5: your data was well-modeled but wide open, and now it is not.

## Check yourself

1. A request carries a valid session cookie. What question remains unanswered before the server should return `GET /orders/12345`, and what is the vulnerability called if that question is never asked?
2. Why is a fast hash like SHA-256 inadequate for password storage even with a salt, and what property do bcrypt/scrypt/argon2 add?
3. Your JWT-based system needs to lock out a compromised account *immediately*. Name two mitigation patterns and the cost each one pays.
4. What specific hole does PKCE close in the OAuth2 authorization-code flow?
5. Why is a pure `Authorization: Bearer` header scheme naturally immune to CSRF while cookie-based auth is not?

<details><summary>Answers</summary>

1. Whether the authenticated user is permitted to access *that specific* order (e.g., owns it). Skipping it is **broken access control** — authentication without per-resource authorization.
2. GPUs compute billions of fast hashes per second, so leaked tables fall to dictionary/brute-force attacks in hours; a salt only blocks precomputed tables, not per-hash guessing speed. bcrypt/scrypt/argon2 are deliberately slow and memory-hard, cutting the attacker's guess rate by orders of magnitude.
3. (a) Short-lived access tokens plus a revocable, database-checked refresh token — cost: the compromised access token stays valid until its short expiry. (b) A server-side denylist of revoked token IDs checked per request — cost: reintroduces the per-request lookup JWTs were meant to avoid.
4. Interception of the authorization code (mobile deep links, misconfigured redirects). PKCE binds the code to a verifier only the original client holds, so an intercepted code cannot be exchanged for a token.
5. Browsers automatically attach cookies to any request targeting the cookie's domain, regardless of which page initiated it — that automatic attachment is what CSRF rides on. A cross-site form or script has no mechanism to attach an arbitrary `Authorization` header.

</details>

## TL;DR

- **Authentication** = who are you; **authorization** = what may you do. Two separate questions, two separate code paths — conflating them is the top breach root cause.
- Passwords: only slow, salted hashes (bcrypt/scrypt/argon2id). Never plaintext, never reversible, never fast hashes. Never homegrown crypto.
- **Sessions**: server-side store, per-request lookup, instant revocation. **JWT**: stateless, no lookup, hard to revoke — mitigate with short expiry + revocable refresh tokens.
- Auth cookies always get `HttpOnly` + `Secure` + `SameSite=Lax`/`Strict`.
- **OAuth2** delegates API access (access token); **OIDC** adds identity (ID token). Use authorization code + PKCE; always validate ID tokens (signature, issuer, audience, expiry).
- Authorization models: RBAC for coarse roles, ownership checks (`owner_id == current_user.id`) for everyday CRUD, ABAC only when rules genuinely demand it. Enforce in one structural layer, never per-endpoint copy-paste, never client-side.
- OWASP essentials: SQL injection → parameterized queries (complete fix); XSS → context-aware output encoding; CSRF → SameSite/anti-CSRF tokens (cookie-auth only); broken access control → per-resource ownership checks.
- TLS on every hop; secrets injected at runtime, never committed, never logged; a pushed secret is burned — rotate it.
- Validate input at the edge (additive defense, not a substitute) and rate-limit all auth endpoints.
- Staff instinct: boring standard mechanisms, applied uniformly, safe by construction — a breach lives wherever someone must *remember* to do the right thing.
