# Token Lifecycle: Refresh, Rotation, Revocation, and Logout

> **Issuing a token is the easy half**: the lifecycle — how tokens age, renew, get stolen, and die — is where authentication security is actually won or lost.

**Tier:** Advanced  ·  **Lesson handle:** A full lifecycle design for one system: access-token TTL with rationale, step-by-step refresh-token rotation with reuse detection, JWKS fetch/cache/kid/rotation handling, and a logout sequence covering cookie clearing, refresh revocation, and SSO provider logout — including the stolen-refresh-token scenario.

---

## Intuition

Picture a train network that uses one-time-use paper tickets. Every time you board a train, you hand the conductor your ticket and they punch it. But instead of keeping the punched ticket, the conductor hands you a brand-new one for your next leg of the journey — and tears the old one in half right in front of you. Your old ticket is now worthless. Only the new ticket in your hand can get you onto the next train.

This works smoothly as long as one assumption holds: each ticket can only ever be presented once. Now imagine a pickpocket lifts your ticket after the conductor hands it back to you, but before you board the next train. You've already got the new ticket — but so does the thief. At the next station, both of you show up with what looks like a valid ticket. The conductor doesn't know which of you is legitimate.

Here's the clever part. The conductor's rule is: if I ever see a ticket that I already punched, I don't just refuse this traveler. I assume the entire journey has been compromised. I cancel *every* ticket in this chain — the one you're holding, the one the thief is holding, all of them. The only way to board again is to start fresh at the ticket counter with proper ID.

That is refresh-token rotation with reuse detection. Each refresh token is single-use. Redeeming it invalidates it and issues a new one. If an old refresh token is replayed — one that was already redeemed — the authorization server treats it as a theft signal and revokes the entire token family. The attacker and the legitimate user are both kicked out simultaneously. A silent, months-long compromise becomes a contained, detectable incident.

The access token, meanwhile, is more like a day pass. Once issued, it lets you through turnstiles for a short window — say, fifteen minutes — without anyone calling back to the ticket office. If it's copied and stolen, it works until it expires. The shorter that window, the smaller the blast radius. You can't revoke a day pass mid-day (unless you're at a venue with real-time lookups), so you keep the window short enough that losing one isn't catastrophic.

The rest of this lesson builds outward from that core picture: how asymmetric token verification works at scale, why logout is architecturally hard, and how to propagate a logout signal across an entire SSO ecosystem.

---

## What's actually happening

### Short-lived access tokens: containing the blast radius

An access token is a bearer token. "Bearer" means exactly what it sounds like: whoever holds it, wins. There is no challenge-response, no proof of identity, no device binding involved in the basic case. The resource server sees a valid signature and a non-expired `exp` claim and it lets the request through.

That property is also the core problem. If a bearer token leaks — through a log file, a misconfigured error response, a compromised CDN, an XSS payload that exfiltrated it from memory — the attacker can impersonate the user until the token expires. There is no practical way for the resource server to know the token is in hostile hands, because the resource server deliberately does not maintain state about tokens. That is the whole point of stateless verification.

The only lever you have is TTL. A fifteen-minute access token that leaks is usable for at most fifteen minutes. A twenty-four-hour access token is a full day of impersonation. The standard practice in well-designed systems is access tokens measured in minutes, not hours. Typical values cluster between five and thirty minutes depending on how sensitive the resource is and how much network overhead another refresh costs.

Short TTLs mean clients need a mechanism to renew without forcing the user to log in again every fifteen minutes. That mechanism is the refresh token.

### Refresh tokens: the long-term credential

A refresh token is a different kind of credential. It is not sent to resource servers. It goes only to the authorization server's token endpoint, for the sole purpose of getting a new access token. Because it never touches your API servers, it has a smaller exposure surface. It typically lives longer — hours, days, weeks, or until the user explicitly revokes it.

The classic architecture is:

1. User authenticates. Authorization server issues both an access token (short TTL) and a refresh token (long TTL).
2. Client stores the refresh token somewhere durable (an HttpOnly cookie, secure server-side storage, or — on mobile — the OS keychain).
3. Client uses the access token for API calls until it expires.
4. When the access token is near expiry (or has expired), the client presents the refresh token to the token endpoint.
5. Authorization server verifies the refresh token, issues a new access token.
6. User never sees any of this. The session feels seamless.

Without rotation, this is still an improvement over long-lived access tokens — but it introduces a new attack surface. A stolen refresh token can silently mint access tokens indefinitely, for as long as the refresh token's own TTL holds. The user might not notice for weeks.

### Refresh-token rotation with reuse detection

Rotation adds one rule to the exchange in step 4 above: when the client redeems a refresh token, that refresh token is immediately invalidated, and the authorization server issues a *new* refresh token alongside the new access token. The client must store the new refresh token and discard the old one.

This alone is a security improvement — it limits each refresh token's window of usefulness. But the real power is reuse detection.

Every refresh token belongs to a token family. The family is the chain of tokens that descend from the original login event. The authorization server tracks, for each refresh token: whether it has been redeemed, and if so, which new refresh token was issued in its place.

When a refresh token arrives at the token endpoint, the server checks:

- **Not yet redeemed:** Normal. Invalidate this token, issue new access + refresh token, return them. Done.
- **Already redeemed:** Abnormal. This token was already used. Either the legitimate client is sending an old token (a bug), or an attacker is replaying a token they stole after the legitimate client had already used it. The authorization server cannot distinguish these cases, so it takes the conservative action: **revoke the entire token family**. Every refresh token in this chain, including the one the legitimate client is currently holding, is invalidated.

From the user's perspective, their next request will fail, and they will be prompted to log in again. Annoying, but far better than silent, indefinite compromise. The attacker is also kicked out simultaneously.

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Authorization Server

    C->>AS: Redeem refresh token R1
    alt R1 not yet redeemed
        AS->>AS: Invalidate R1, mint R2 + new access token
        AS-->>C: New access token, R2
    else R1 already redeemed
        AS->>AS: Revoke entire token family, "R1, R2, ..."
        AS-->>C: Error, re-authenticate
    end
```
*Redeeming an already-spent refresh token is treated as a theft signal, not a bug — the whole family dies at once.*

The practical implication: you need to store enough family metadata server-side to implement this. A pure stateless approach cannot do reuse detection, because you need to know whether a given refresh token has already been spent. Some implementations use a simple database row per refresh token. Others use a signed token with a generation counter and store only the latest generation per session. The details vary, but some server-side state is required.

### JWKS handling for asymmetric tokens

When your access tokens are JWTs signed with an asymmetric key (RS256 or ES256), resource servers need the authorization server's public key to verify signatures. Instead of distributing keys out-of-band, the authorization server publishes them at a well-known endpoint in JWKS format — a JSON object containing an array of public keys with metadata.

A typical JWKS document contains objects with fields like:

- `kty` — key type (RSA, EC)
- `kid` — key ID, a short identifier for this specific key
- `alg` — intended algorithm
- `use` — intended use (`sig` for signing)
- `n`, `e` — the RSA modulus and exponent (for RSA keys)

**Fetching and caching.** Resource servers should not fetch the JWKS on every request. That would add a network round-trip to every single API call, creating latency and a hard dependency on the authorization server's availability. The standard practice is:

1. Fetch the JWKS at startup (or lazily on the first request).
2. Cache it locally for a reasonable duration — often something in the range of one to twelve hours, depending on how frequently the provider rotates keys.
3. Verify incoming JWTs against the cached key set.

**Selecting the right key with `kid`.** A JWKS endpoint can publish multiple keys simultaneously — this is intentional and important during key rotation. The JWT's header contains a `kid` claim identifying which key was used to sign it. Your verification logic should:

1. Read the `kid` from the JWT header.
2. Find the matching key in the cached JWKS.
3. Verify the signature with that key.

If you ignore `kid` and just try every key until one works, you are wasting CPU and — more importantly — leaving yourself open to confusion attacks where the wrong key happens to verify a forged token. Always select by `kid` first.

**Handling key rotation.** The authorization server will eventually rotate its signing keys. It might do this on a schedule, after a suspected compromise, or as a routine security hygiene measure. The rotation procedure from the server side is typically:

1. Generate a new keypair.
2. Publish both the old and new public keys in the JWKS (with different `kid` values).
3. Start signing new tokens with the new private key.
4. Wait long enough for all tokens signed with the old key to expire.
5. Remove the old key from the JWKS.

From the resource server's side, key rotation can cause verification failures if the cache is stale: you have cached the old JWKS, a new token signed with the new key arrives, and your cached key set does not contain the matching `kid`. The standard recovery is:

1. On `kid` not found in cache: refetch the JWKS immediately and retry.
2. If the `kid` is still not found after refetch: reject the token. Something is wrong.
3. Do not blindly accept a token whose `kid` is absent without finding a matching key.

This one-refetch-on-miss pattern handles the gap between when the authorization server starts signing with a new key and when your resource server's cache catches up. Without it, every key rotation causes a brief period of failed verifications.

```mermaid
flowchart TD
    A["JWT arrives<br/>(has kid claim)"] --> B{"kid in cached JWKS?"}
    B -->|Yes| C[Verify signature with that key]
    B -->|No| D[Refetch JWKS from issuer]
    D --> E{"kid found now?"}
    E -->|Yes| C
    E -->|No| F[Reject the token]
```
*Select by `kid` first; only refetch once on a miss, don't loop over every key in the set.*

### Why logout is architecturally hard

Logout sounds trivial. The user clicks "Sign out." You clear the cookie. Done, right?

Not if you are using stateless bearer tokens.

Consider the sequence: the user logs in, receives an access token valid for thirty minutes, uses your app for ten minutes, then clicks "Sign out." You clear their session cookie. Their browser no longer has the token. But if the access token was somehow exfiltrated — copied by an XSS payload, captured in a log, forwarded by a malicious browser extension — the attacker still has a valid bearer token with twenty minutes remaining. Clearing the cookie didn't touch the token.

This is the fundamental tension in token-based auth: stateless verification is efficient and scalable, but it means the authorization server has no mechanism to reach into every resource server and say "stop accepting this token." You gave up that control in exchange for horizontal scalability.

The practical resolution involves several layers.

### Real logout: the layered approach

**Layer 1: Clear the session and cookie.** Whatever client-side state holds the refresh token — an HttpOnly cookie, in-memory storage — clear it. The user's browser can no longer make new requests. This handles the honest-but-logged-out case perfectly.

**Layer 2: Revoke the refresh token.** Most authorization servers expose a token revocation endpoint (the OAuth2 revocation endpoint is described in RFC 7009). Send a revocation request for the refresh token. The authorization server marks it as revoked. Even if an attacker stole the refresh token, they can no longer use it to mint new access tokens.

This is the most important server-side action on logout. Revoking the refresh token stops the bleeding at the renewal point. An attacker who has the refresh token gets one more access token at most — whatever one they already have — and then they're cut off.

**Layer 3: Accept the access-token residual window.** A revoked refresh token does not magically invalidate all access tokens already issued from it. Those access tokens continue to work until their `exp` claim. This is the cost of stateless verification.

The argument for short access-token TTLs comes into full focus here. If your access tokens expire in fifteen minutes, the worst case on logout is fifteen minutes of residual access for a stolen token. If your access tokens expire in twenty-four hours, logout is nearly meaningless for an attacker who already has one.

Some high-security systems add a denylist: a fast lookup (often Redis) that the resource server checks on every request. Any token ID on the denylist is rejected regardless of its `exp`. This allows true immediate revocation of access tokens, but it re-introduces server-side state per token and creates a performance dependency. It is a deliberate tradeoff. Most applications accept the short TTL + refresh revocation approach instead.

**Layer 4: SSO logout propagation.** If your application is part of an SSO ecosystem — multiple apps sharing an identity provider — logging out of one application should ideally log the user out of all of them, or at minimum signal to the identity provider that the SSO session is ending.

### SSO logout: RP-initiated, front-channel, back-channel

OIDC specifies several mechanisms for propagating logout across the SSO ecosystem.

**RP-initiated logout** is the simplest. When the user clicks "Sign out" in your application (the Relying Party), your app sends the browser to the identity provider's end-session endpoint, optionally passing the `id_token_hint` (the original ID token) and a `post_logout_redirect_uri` to return to when done. The identity provider terminates its own SSO session and can optionally notify other applications.

**Front-channel logout** uses iframes or redirects to notify other applications that the SSO session has ended. The identity provider, after receiving the RP-initiated logout request, redirects the browser through a series of logout URLs belonging to other registered applications. Each application sees the logout request, clears its local session, and the browser bounces from one to the next. The advantage is simplicity — no server-to-server communication needed. The disadvantages are reliability (the user's browser must successfully visit each URL, which fails if the user navigates away or has network issues) and the fact that it relies on third-party cookies and iframes, which modern browser privacy features increasingly block.

**Back-channel logout** is more robust for production systems. The identity provider sends an HTTP POST directly to each registered application's back-channel logout endpoint, passing a signed logout token (a JWT containing the `sub` and/or `sid` — session ID — of the terminated session). The application looks up the affected session, invalidates it, and returns a success response. This happens server-to-server, invisible to the browser, and is not affected by browser cookie restrictions. The tradeoff is that each application must expose a publicly reachable HTTPS endpoint and implement the logout token verification.

The right choice depends on your ecosystem. For a single application with a single identity provider, RP-initiated logout alone is often sufficient. For a large SSO deployment with many relying parties and strict security requirements, back-channel logout is the correct approach.

### The stolen-refresh-token scenario, end to end

It is worth narrating the theft scenario concretely, because this is what your design is actually defending against.

The user has authenticated. The authorization server has issued:
- Access token A1, expires in 15 minutes.
- Refresh token R1, valid for 30 days.

The user's session cookie holds R1. An attacker, through some vulnerability (XSS, server-side log exposure, a compromised third-party script), exfiltrates R1.

**With rotation + reuse detection:**

The user continues using the app. After 15 minutes, their client presents R1 to the token endpoint. The server issues A2 and R2, and marks R1 as redeemed.

The attacker, some time later, also presents R1. The server sees that R1 has already been redeemed. It immediately revokes the entire family: R1, R2, and any subsequent tokens. It returns an error.

The legitimate user's next refresh attempt (with R2) also fails, because R2 was revoked. The user is logged out. They log in again.

From the attacker's perspective, they got no access — R1 was already spent when they tried it, and the family was blown. From the user's perspective, they experienced an unexpected logout. This is the signal that something went wrong.

```mermaid
sequenceDiagram
    participant U as Legitimate user
    participant Atk as Attacker
    participant AS as Authorization Server

    Note over Atk: Exfiltrates R1 via XSS/log leak
    U->>AS: Redeem R1
    AS-->>U: Issue A2 + R2, mark R1 redeemed
    Atk->>AS: Redeem R1 (stolen, already spent)
    AS->>AS: Detect reuse, revoke family "R1, R2"
    AS-->>Atk: Error
    U->>AS: Redeem R2 (next cycle)
    AS-->>U: Error, R2 was revoked
    Note over U: Logged out, must re-authenticate
```
*Both the thief and the legitimate user get locked out — the noisy failure is the point.*

**Without rotation:**

The user continues using the app normally. The attacker also continues using R1 to silently mint access tokens. Both are fully operational. The compromise is silent and indefinitely persistent. It ends only when the refresh token's TTL expires (30 days) or the user changes their password or explicitly revokes sessions.

The contrast is stark. Rotation turns a silent indefinite compromise into a noisy contained event.

### Spectrum: expiry-only thinking vs. theft-aware design

Most developers initially think about token security in terms of expiry: "Is the token expired? No? It's valid." This is expiry-only thinking. It is correct as far as it goes, but it treats theft as an out-of-scope problem.

Theft-aware design adds a second question: "Even if this token is not expired, is there any reason to believe it has been compromised?" The mechanisms that answer this question are rotation with reuse detection, revocation endpoints, and denylist lookups. None of these are required by the basic OAuth2 spec, but all of them are described in the security BCP (Best Current Practice) and implemented by mature authorization servers.

Moving from expiry-only to theft-aware does not require abandoning stateless verification. It requires:
1. Short access-token TTLs (so leaks expire fast without extra infrastructure).
2. Refresh-token rotation with reuse detection (so theft of a refresh token produces a detectable signal).
3. Refresh revocation on logout (so deliberate session termination is enforced at the renewal layer).
4. SSO logout propagation where applicable.

These four together form a practical, deployable theft-aware lifecycle.

---

## The workflow (copy this)

**Designing the token lifecycle for a system:**

1. **Set access-token TTL.** Choose a TTL in minutes, not hours. Write down the rationale: what is the worst-case impact of a leaked access token at this TTL? If the answer is uncomfortable, shorten it.

2. **Enable refresh tokens.** Confirm the authorization server supports refresh token issuance. Identify where the client will store the refresh token: server-side session (best for web), OS keychain (mobile), HttpOnly cookie (SPA with backend).

3. **Enable rotation.** In the authorization server configuration, enable refresh-token rotation. Verify that the token endpoint, on a successful refresh, issues a new refresh token alongside the new access token, and that the old refresh token is immediately invalidated.

4. **Enable reuse detection.** In the authorization server configuration, enable reuse detection (sometimes called "refresh token reuse detection" or "automatic reuse detection"). Identify what happens on a detected replay: does it revoke just the family, or the entire user's sessions? Document the behavior.

5. **Implement client-side rotation handling.** Ensure the client always stores the new refresh token from each token response, and discards the old one. Race conditions matter here: if two concurrent requests both try to refresh simultaneously, only one will succeed; the other will get a reuse-detection error. Design your client to handle this gracefully — typically by retrying the failed request after a successful concurrent refresh.

6. **Configure JWKS handling.** Point the resource server at the authorization server's JWKS URI. Implement fetch-on-startup with caching. Implement select-by-kid. Implement one-refetch-on-miss for unknown kids.

7. **Build the logout sequence:**
   a. Clear the client-side session state and cookie.
   b. Send a revocation request to the token revocation endpoint for the refresh token.
   c. If SSO: redirect to the identity provider's end-session endpoint (RP-initiated logout).
   d. Log the logout event server-side.

8. **Test the stolen-token scenario.** Manually: complete a login, capture the refresh token, use it once to get a new pair, then present the original refresh token again. Verify the server revokes the family and returns an error on the second use.

9. **Document the residual access-token window.** Record that access tokens already issued at logout time remain valid until their `exp`. Confirm this is acceptable given the TTL. If not, implement a denylist.

10. **Review and communicate.** Share the lifecycle design with the team. Ensure everyone understands the stolen-token scenario and the expected behavior on reuse detection.

---

## Produce the artifact

```
TOKEN LIFECYCLE DESIGN
======================

System: [name]
Date: [date]
Author: [name]

--- ACCESS TOKEN ---
TTL: [X minutes]
Rationale: [e.g., "15 min — leaked token usable for at most one work meeting's worth of time; acceptable given no PII in the token payload"]
Format: JWT (RS256) | Opaque
Storage (client): [in-memory / HttpOnly cookie]
Sent to: Resource servers via Authorization: Bearer header

--- REFRESH TOKEN ---
TTL: [X days]
Format: Opaque (random, high-entropy) | JWT
Storage (client): [HttpOnly cookie / OS keychain / server-side session table]
Sent to: Token endpoint only

Rotation: ENABLED
  - On redemption: old token invalidated, new token issued
  - Client MUST store new refresh token from every token response

Reuse Detection: ENABLED
  - On replayed refresh token: entire token family revoked
  - User is logged out; next request prompts re-authentication
  - Behavior on concurrent refresh race: [retry / serialize / deduplicate]

Token Family Model:
  - Family created at: login event
  - Family revoked by: reuse detection, explicit revocation, logout
  - Storage: [DB table / Redis / authorization server internal]

--- JWKS HANDLING ---
JWKS URI: [e.g., https://auth.example.com/.well-known/jwks.json]
Cache TTL: [X hours]
Key selection: by kid claim in JWT header
On unknown kid: refetch JWKS once, retry; reject if still missing
Key rotation procedure: [old key kept in JWKS until all old tokens expire; new kid starts appearing; cache clears within cache TTL]

--- LOGOUT SEQUENCE ---
Step 1: Clear client session state (cookie, in-memory token)
Step 2: POST to revocation endpoint with refresh token
  Endpoint: [e.g., https://auth.example.com/oauth/revoke]
  On network failure: [log + continue — local logout proceeds regardless]
Step 3 (if SSO): Redirect to end-session endpoint
  Endpoint: [e.g., https://auth.example.com/connect/endsession]
  Parameters: id_token_hint=[id_token], post_logout_redirect_uri=[uri]
Step 4: Log logout event (user ID, timestamp, initiator)

Residual window: Access tokens issued before logout remain valid until exp.
  Accepted? [YES — given 15-min TTL] | [NO — denylist required, see below]

Denylist: [NOT IMPLEMENTED / IMPLEMENTED via Redis, checked on each resource-server request]

--- SSO LOGOUT PROPAGATION ---
Mechanism: [RP-initiated only / Front-channel / Back-channel]
  [If back-channel]: Logout token endpoint: [URI]; verification: sub + sid claims
  [If front-channel]: Registered logout iframes: [list]

--- STOLEN-REFRESH-TOKEN SCENARIO ---
Attack: Attacker steals R1 before or after legitimate client uses it.
Detection: Reuse detection fires when R1 is presented after already being redeemed.
Response: Entire token family revoked. Both attacker and legitimate user are logged out.
Recovery: User re-authenticates. Attacker cannot continue without new login.
Monitoring: [Alert on reuse detection events — high confidence theft signal]
```

---

## Pitfalls

**Pitfall 1: Long-lived access tokens**
The tell: an access token TTL measured in hours or days; a leaked token found in a log file is usable all day. Engineers often set long TTLs to reduce refresh overhead, or because the system was initially designed without refresh tokens.
Fix: Set access-token TTL to minutes. Add refresh token support if not present. The overhead of a refresh is one extra HTTP request every fifteen minutes — negligible compared to the hours of impersonation window you eliminate.

**Pitfall 2: Refresh tokens that do not rotate**
The tell: the token endpoint always returns the same refresh token on successful use; a stolen refresh token mints access tokens silently until its own TTL expires. You cannot detect this compromise. The user may be victimized for weeks with no signal.
Fix: Enable rotation. Every redemption must issue a new refresh token and invalidate the old one. Confirm by inspecting the token endpoint response — the `refresh_token` field should be different on every call.

**Pitfall 3: Not handling JWKS key rotation**
The tell: after the authorization server rotates its signing keys, resource servers start returning 401s for all tokens; the error is "invalid signature" or "unknown kid"; everything worked yesterday.
Fix: Implement one-refetch-on-unknown-kid. When a JWT's `kid` is not found in the cached JWKS, immediately refetch the JWKS from the issuer and retry. If the `kid` is still missing, reject the token. Cache with a reasonable TTL — short enough to pick up rotations quickly, long enough to avoid hammering the JWKS endpoint.

**Pitfall 4: Ignoring `kid` and trying all keys**
The tell: the verification code iterates over all keys in the JWKS and tries each one; performance degrades as the key set grows; a forged token signed with a key that happens to verify against an unrelated key in the set would pass.
Fix: Always select keys by `kid`. Read the `kid` from the JWT header first, find exactly that key in the JWKS, and verify with only that key. If no matching key is found, trigger the one-refetch-on-miss flow.

**Pitfall 5: Logout that only clears the cookie**
The tell: "Sign out" clears the browser cookie; the refresh token in that cookie was never sent to the revocation endpoint; an attacker who captured the cookie value can continue minting access tokens indefinitely.
Fix: Revoke the refresh token at the authorization server as part of every logout flow. Treat cookie clearing as the client-side step and revocation as the server-side step; both are required. If the revocation request fails due to a network error, log the failure and continue with local logout — but monitor for revocation failures.

**Pitfall 6: Not propagating SSO logout**
The tell: the user signs out of App A, but App B (which shares the same identity provider session) still has an active session; the user believes they are fully logged out but any app in the SSO ring can still make requests on their behalf until its tokens expire.
Fix: Implement RP-initiated logout at minimum — redirect to the identity provider's end-session endpoint on logout. For high-security deployments, implement back-channel logout so the identity provider can actively revoke all relying-party sessions. Register a back-channel logout URI with the identity provider and verify incoming logout tokens by checking the `iss`, `sub`, and `sid` claims.

---

## Terms used

- **Access token** — A short-lived credential (often a JWT) presented to resource servers to prove authorization. Bearer: whoever holds it can use it. Should have a TTL in minutes.
- **Refresh token** — A longer-lived credential presented only to the authorization server's token endpoint, used to obtain new access tokens without re-authenticating the user.
- **TTL (time to live)** — How long a token is valid. Encoded in the JWT as the `exp` (expiration) claim, or tracked server-side for opaque tokens.
- **Refresh-token rotation** — A security practice where redeeming a refresh token simultaneously invalidates the old token and issues a new one. Each refresh token is single-use.
- **Reuse detection** — A server-side check that detects when an already-redeemed refresh token is presented again. On detection, the entire token family is revoked as a theft signal.
- **Token family** — The chain of refresh tokens descended from a single login event. Reuse detection revokes the entire family, not just the replayed token.
- **Revocation** — The act of marking a token as invalid server-side, so it cannot be used even if it has not yet expired. Supported by OAuth2's revocation endpoint (RFC 7009).
- **JWKS (JSON Web Key Set)** — A JSON document published by an authorization server containing its public signing keys. Resource servers fetch this to verify JWT signatures.
- **kid (key ID)** — A claim in a JWT header identifying which specific key was used to sign the token. Used to select the correct key from a JWKS.
- **Key rotation** — The process of replacing a signing keypair with a new one. The JWKS publishes both old and new keys simultaneously during the transition window.
- **RP-initiated logout** — An OIDC flow where the relying party (your app) redirects the user to the identity provider's end-session endpoint, signaling that the SSO session should be terminated.
- **Front-channel logout** — An OIDC single-logout mechanism that propagates logout through the user's browser via iframes or redirects to each relying party's logout URL.
- **Back-channel logout** — An OIDC single-logout mechanism where the identity provider sends a signed logout token via direct HTTP POST to each relying party's back-channel endpoint, independent of the browser.
- **Single logout (SLO)** — The capability of an SSO ecosystem to terminate a user's sessions across all participating applications when they sign out from any one of them.
- **Bearer token** — A token where possession is sufficient proof of authorization. No additional proof (signature, binding, challenge) from the presenter is required.

---

## Going deeper

**Read:**
- The OAuth 2.0 Security Best Current Practice (BCP) — specifically the sections on refresh token rotation, reuse detection, and token lifetime recommendations. This is the authoritative source for the threat model this lesson addresses.
- Your identity provider's documentation on logout: look for "RP-initiated logout," "back-channel logout endpoint," and "end-session endpoint." Each provider implements these differently.
- RFC 7009 (OAuth 2.0 Token Revocation) — short and readable; covers the revocation endpoint mechanics.

**Practice:**
- Implement the stolen-token scenario test as an automated test in your auth test suite: complete a login, capture a refresh token, use it once, replay the original, and assert that the server revokes the family.
- Instrument your token endpoint to emit a metric or log event on reuse detection. In a real system, a cluster of these events for a single user is a high-confidence theft signal worth alerting on.
- Deliberately trigger a JWKS key rotation in a staging environment and verify that resource server verification recovers within one request (the refetch-on-unknown-kid path).

**Bridge to Rung 9:**
This lesson treated a single application authenticating with a single identity provider. Rung 9 asks: what happens when one login must span many applications, or when the identity provider is a third party like an enterprise's corporate IdP? You need SSO and federation — OIDC federation, SAML assertions, and the relationships between them. And once you have tokens flowing across multiple applications, the question of where those tokens live in the browser becomes critical. The Backend-for-Frontend (BFF) pattern answers that question by keeping tokens out of the browser entirely, behind a server-side session and a same-site cookie — combining the stateless token model with the browser-safety properties of classic server-side sessions. Rung 9 is where those two worlds meet.
