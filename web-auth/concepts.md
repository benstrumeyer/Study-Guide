# Web Auth & Identity — OAuth2/OIDC, Sessions & JWT: The Route Up

Authentication is where almost every app stores its most dangerous code: the bug that lets a stranger become you. The trouble is that insecure auth looks identical to secure auth from the happy path — both let the right user in. This ladder climbs from the foundational distinction (who you are vs what you may do) through sessions, the browser threat model, JWTs, OAuth2/OIDC, the full token lifecycle, SSO, the BFF pattern, and finally the architect's judgment about build-vs-buy and defense in depth. Each rung leans on the one below it. Build the handle at each step before climbing — auth is a domain where understanding-by-doing is the only kind that survives an attacker. Throughout, hold one rule sacred: make the easy thing the secure thing, lean on vetted protocols and libraries, and never roll your own crypto.

---

## 1. [Beginner] The Two Questions: Authentication vs Authorization

**Cluster: The bedrock distinction, and why HTTP forces you to prove identity over and over.**

Authentication answers "who are you?" and authorization answers "what are you allowed to do?" — they are different questions answered by different machinery, and conflating them is the original sin of auth code. HTTP is stateless: each request arrives with no memory of the last, so the server cannot simply "remember" that you logged in a moment ago. Every request must carry proof of identity, and the whole field of web auth is essentially the study of what that proof is (a cookie, a token), how it is created (login), how it is verified, and how it is destroyed (logout). Underneath sits the credential problem: passwords must never be stored in plaintext. They are run through a slow, salted, purpose-built password-hashing algorithm so that even a stolen database does not hand attackers the passwords, and login is the act of hashing the typed password and comparing it to the stored hash.

The mental model to lock in early is the difference between a credential (a long-lived secret like a password that proves identity from scratch), a session (server-side state saying "this browser already proved who it is"), and a token (a self-contained or referenceable artifact a client presents to be trusted). Beginners blur these three constantly. Getting them crisp now is what makes every later rung legible: sessions, JWTs, and OAuth tokens are all just different answers to "how does request number two know that request number one logged in?"

**Handle:** Write a one-page glossary in your own words defining authentication, authorization, credential, session, token, and password hashing — and for each, give one concrete sentence of "what breaks if you get this wrong." Then sketch the request/response of a single login: what the browser sends, what the server checks, and what comes back.

---

## 2. [Beginner] Sessions and Cookies: Keeping Someone Logged In

**Cluster: The classic server-side session and the cookie security attributes that protect it.**

The oldest and still most robust web-auth pattern is the server-side session. On successful login the server generates a large random opaque session ID, stores the user's session state in a server-side store keyed by that ID, and sends the ID to the browser in a `Set-Cookie` header. The browser then attaches that cookie to every subsequent request to the site automatically, and the server looks up the session to know who is calling. The cookie holds no secrets itself — just an unguessable pointer — which is exactly why it is hard to abuse if the attributes are set correctly. Those attributes are the whole game: `HttpOnly` hides the cookie from JavaScript, `Secure` restricts it to HTTPS, `SameSite` controls whether it rides along on cross-site requests, and `Path`/`Domain`/expiry scope it in time and space.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server

    B->>S: POST /login, credentials
    S->>S: Hash password, compare to stored hash
    S->>S: Create session, store state by session ID
    S-->>B: Set-Cookie, HttpOnly Secure SameSite
    B->>S: GET /profile, Cookie: session ID
    S->>S: Look up session by ID
    S-->>B: 200 OK, user data
```
*The cookie carries only an unguessable pointer — the session state itself never leaves the server.*

Two subtleties separate a working session from a safe one. First, session *fixation*: if an attacker can set or predict a victim's session ID before they log in, they can ride the authenticated session afterward — so you must regenerate (rotate) the session ID at the moment of login and at privilege changes. Second, session lifetime: a session cookie dies when the browser closes, while a persistent cookie has an explicit expiry, and you need to decide idle-timeout vs absolute-timeout policy deliberately. Get this rung right and you already have a secure auth system for a huge class of apps — everything above this is about scale, third parties, and stateless tokens.

**Handle:** Implement (or fully specify) a login that creates a server-side session, sets a cookie with `HttpOnly`, `Secure`, and an explicit `SameSite` value, and regenerates the session ID on login. Write a short table: each cookie attribute, what attack or problem it addresses, and what you chose for it and why.

---

## 3. [Novice] The Threat Model: XSS, CSRF, and Where Credentials Live

**Cluster: The two dominant browser attacks and the storage tradeoff they force.**

You cannot make good auth decisions without a threat model, and in the browser two attacks dominate. Cross-site scripting (XSS) is attacker JavaScript running inside your origin — if it runs, it can read anything your JavaScript can read, including tokens in `localStorage` and any non-`HttpOnly` cookie. Cross-site request forgery (CSRF) is a malicious site causing the victim's browser to make an authenticated request to your site by exploiting the fact that browsers attach cookies automatically — the attacker never reads the cookie, they just trigger its use. These two attacks pull in opposite directions, which is why token storage is a genuine tradeoff rather than a settled best practice.

The crux: an `HttpOnly` cookie is invisible to JavaScript, so XSS cannot steal it — but it is sent automatically, so it is exposed to CSRF (mitigated by `SameSite` and anti-CSRF tokens). Storing a token in `localStorage` is the mirror image: it is never sent automatically so CSRF is moot, but any XSS reads it instantly and exfiltrates it. "Just put the JWT in localStorage" — the most common SPA default — quietly trades a hard-to-exploit attack (CSRF, well-mitigated by modern defaults) for a catastrophic one (token theft via XSS). Understanding this tradeoff is what later motivates the BFF pattern. Defense in depth matters too: a Content Security Policy reduces XSS reach, and input/output handling reduces injection in the first place.

```mermaid
flowchart TD
    Q1{"Where does the token live?"}
    Q1 -->|"HttpOnly cookie"| A["Invisible to JS<br/>(XSS cannot read it)"]
    Q1 -->|"localStorage"| B["Only sent when JS attaches it<br/>(CSRF is moot)"]
    A --> A2["Sent automatically<br/>exposed to CSRF, mitigate with SameSite + anti-CSRF token"]
    B --> B2["Readable by any script<br/>exposed to XSS, exfiltrated instantly if XSS runs"]
```
*Neither storage location is safe by default — each one trades away the other attack.*

**Handle:** Produce a one-page threat-model comparison: a two-column table of "token in HttpOnly cookie" vs "token in localStorage," with rows for XSS exposure, CSRF exposure, the mitigation each needs, and the failure mode if that mitigation is absent. End with your default recommendation and the one condition that would change it.

---

## 4. [Novice] JWT: What a Signed Token Actually Is

**Cluster: The anatomy of a JWT and how to verify one without getting owned.**

A JSON Web Token is three base64url-encoded parts joined by dots: a header (which says how it is signed), a payload of claims (`sub`, `exp`, `iss`, `aud`, and your own data), and a signature. The single most important fact about a JWT is that it is *signed, not encrypted* — anyone can decode and read the payload, so a JWT is never a place for secrets. Signing means the issuer can prove the token was minted by them and not tampered with: with a symmetric algorithm (HS256) the same shared secret signs and verifies; with an asymmetric algorithm (RS256/ES256) a private key signs and a widely distributable public key verifies, which is what makes JWTs work across services and identity providers.

Verifying a JWT correctly is a checklist, and skipping any step is a vulnerability. You verify the signature against the correct key, but first you must pin the expected algorithm — the infamous `alg: none` attack and the RS256-verified-as-HS256 algorithm-confusion attack both come from trusting the token's own header about how to verify it. Then you validate `exp` (not expired) and `nbf` (not used before its time), and crucially `iss` (issued by who you expect) and `aud` (intended for you, not some other service). This is precisely the kind of code you do not write by hand: a vetted JWT library bakes the safe defaults in. Your job is to know what it is doing and to configure it strictly.

**Handle:** Decode a real JWT by hand into its three parts and label every claim. Then write the verification checklist as ordered steps — expected algorithm, key, signature, `exp`/`nbf`, `iss`, `aud` — and beside each, the attack that step prevents. Note explicitly which library you would use rather than implementing the crypto yourself.

---

## 5. [Intermediate] Sessions vs JWT: Choosing a Server-Side Auth Strategy

**Cluster: The stateful-vs-stateless tradeoff and the middle grounds between them.**

This is the decision developers argue about most and understand least. Server-side sessions are *stateful*: identity lives on the server, the client holds only an opaque pointer, and revoking access is as simple as deleting a row — but every server that handles a request needs access to the shared session store, which becomes a coordination point as you scale horizontally. Self-contained JWTs are *stateless*: the token carries the claims and any service can verify it with the right key and no lookup, which is wonderful for microservices and third-party APIs — but that same self-containment means you cannot easily revoke a token before it expires, because no central authority is consulted on each use. The slogan "JWTs don't scale the revocation problem away, they relocate it" captures the trap.

The mature view is that this is rarely binary. The dominant real-world pattern is short-lived access tokens (minutes) plus longer-lived refresh tokens, so a leaked access token expires quickly while the refresh token — held more carefully and revocable — controls long-term access. Other middle grounds include a token denylist checked on sensitive operations, a hybrid where a stateless token references a lightweight server record, and simply using shared/sticky session stores when statefulness is acceptable. The right answer depends on the system: a single monolith with a database is often best served by plain sessions, while a fleet of services or a public API leans toward tokens. Choosing well means naming the failure mode you are accepting.

**Handle:** Write a decision memo that picks an auth strategy for three concrete systems — a server-rendered monolith, a microservices backend, and a mobile app hitting a shared API — and for each, state the choice, the revocation story, the scaling story, and the one risk you are knowingly taking on.

---

## 6. [Intermediate] OAuth2 Roles, Grants, and Why "Login with Google" Exists

**Cluster: Delegated authorization, the four roles, and the authorization-code grant.**

OAuth2 is not a login system — it is a *delegated authorization* framework, and internalizing that prevents a year of confusion. Its reason to exist is the password antipattern: in the old world, to let App A read your data in Service B, you would hand App A your Service B password. OAuth2 replaces that with scoped, revocable, password-free delegation. It defines four roles: the resource owner (you, the user), the client (the app wanting access), the authorization server (which authenticates the user and issues tokens), and the resource server (the API holding the protected data). The flow that ties them together for web apps is the authorization-code grant: the client redirects the browser to the authorization server, the user authenticates and consents, the authorization server redirects back to the client's registered redirect URI carrying a short-lived authorization code, and the client exchanges that code at the token endpoint for an access token.

```mermaid
sequenceDiagram
    participant U as Resource Owner
    participant C as Client
    participant AS as Authorization Server
    participant RS as Resource Server

    U->>C: Clicks "Login with Google"
    C->>AS: Redirect, client_id, redirect_uri, scope, state
    AS->>U: Authenticate and consent
    U->>AS: Approves
    AS-->>C: Redirect to redirect_uri, code, state
    C->>AS: POST /token, code, client_secret
    AS-->>C: access_token
    C->>RS: Request with access_token
    RS-->>C: Protected data
```
*The code passes through the browser, but it is only ever redeemed for a token server-to-server.*

Several supporting concepts make this safe and legible. Scopes bound what the access token can do, so the client requests only what it needs (least privilege). The `state` parameter is a client-generated random value echoed through the redirect to defend against CSRF on the callback. The distinction between confidential clients (a server that can keep a secret) and public clients (a SPA or mobile app that cannot) shapes everything above it — and explains why the once-common implicit grant and resource-owner-password grant are now discouraged in favor of authorization-code with PKCE. This rung is the conceptual spine; the next makes it bulletproof.

**Handle:** Draw the authorization-code grant as a sequence diagram with all four roles and every redirect/exchange labeled, including where `state` and `scope` appear. Beside it, write three sentences: what problem OAuth2 solves that a password could not, why the code is exchanged server-to-server rather than returned directly, and what a confidential vs public client changes.

---

## 7. [Advanced] PKCE, OIDC, and Doing the Authorization-Code Flow Right

**Cluster: Closing the public-client gap with PKCE, and adding real authentication with OIDC.**

The authorization-code grant has a weak point for public clients: the authorization code travels back through the browser (and on mobile, through OS URL handling), where a malicious app could intercept it and redeem it. PKCE (Proof Key for Code Exchange) closes this. The client generates a random `code_verifier`, hashes it into a `code_challenge` sent on the initial authorization request, and then presents the original `code_verifier` when exchanging the code — so a stolen code is useless without the verifier that never left the legitimate client. PKCE is now recommended for *all* clients, public and confidential alike, and is the centerpiece of current best-current-practice guidance for browser and native apps.

OAuth2 only gets you authorization — an access token says "this bearer may call the API," not "this is Alice." OpenID Connect (OIDC) is the thin authentication layer on top: request the `openid` scope and the authorization server additionally returns an `id_token`, a JWT whose claims (`sub`, `iss`, `aud`, `nonce`, `iat`, `exp`) assert *who logged in and when*. You validate the `id_token` like any JWT — signature via the provider's published JWKS, plus `iss`, `aud`, and the `nonce` you sent — and you may call the UserInfo endpoint for additional profile claims. The category error to avoid is treating an access token as proof of identity: it is meant for an API, may be opaque, and was never designed to tell *your* app who the user is. That is the `id_token`'s job.

**Handle:** Specify a PKCE-protected authorization-code + OIDC login end to end: how `code_verifier`/`code_challenge` are generated and used, what `openid` and the `id_token` add, and the full `id_token` validation steps (JWKS signature, `iss`, `aud`, `nonce`). State the exact attack PKCE prevents and why an access token must not be used to identify the user.

---

## 8. [Advanced] Token Lifecycle: Refresh, Rotation, Revocation, and Logout

**Cluster: Managing tokens after issuance — and treating theft, not just expiry, as the design driver.**

Issuing a token is the easy half; the lifecycle is where security is won or lost. Access tokens should be short-lived so a leaked one expires fast, which means a refresh token does the long-term work of minting new access tokens without re-prompting the user. The critical refinement is refresh-token *rotation with reuse detection*: every time a refresh token is redeemed, it is invalidated and a new one issued, and if an already-used refresh token is ever presented again, that is the signature of theft — the server then revokes the entire token family, locking out both the attacker and the victim's stolen copy. This turns a silent compromise into a detectable, contained event.

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Authorization Server

    C->>AS: Redeem refresh token RT1
    AS-->>C: New access token, new refresh token RT2, invalidate RT1
    Note over C,AS: Attacker steals RT1 before it is used again
    C->>AS: Redeem refresh token RT1, already used
    AS->>AS: Detects reuse of an invalidated token
    AS-->>C: Revoke entire token family
```
*A refresh token presented a second time is not a lookup miss, it is the signature of theft.*

Alongside this, asymmetric tokens require fetching the issuer's signing keys from a JWKS endpoint, selecting by `kid`, caching them, and handling key rotation gracefully so verification does not break when the provider rolls keys.

Logout is genuinely hard precisely because stateless tokens were designed not to need a server consultation. Real logout is a layered operation: clear the session/cookie on your side, revoke the refresh token at the authorization server so it cannot mint more access tokens, and accept that an already-issued short-lived access token may remain valid until it expires (which is the argument for keeping it short). In an SSO world there is more: OIDC RP-initiated logout ends the session at the identity provider, and front-channel/back-channel logout propagate a single logout across the other apps sharing that identity session. Designing this means asking "what happens when a token is stolen?" as seriously as "what happens when it expires?"

**Handle:** Design the full lifecycle for one system: access-token TTL with rationale, refresh-token rotation with reuse-detection behavior described step by step, JWKS fetch/cache/`kid`/rotation handling, and a logout sequence that covers cookie clearing, refresh-token revocation, and (if SSO) provider logout. Include the "stolen refresh token" scenario and how your design detects and contains it.

---

## 9. [Expert] SSO, Federation, and the BFF Pattern

**Cluster: Identity across many apps and providers, and keeping tokens out of the browser entirely.**

Single sign-on lets a user authenticate once and access many applications, which means designing identity *across* trust boundaries rather than within one app. OIDC federation is the modern approach — apps (relying parties) delegate authentication to a shared identity provider and receive `id_token`s — while SAML remains widespread in enterprise contexts and solves the same problem with XML assertions instead of JWTs. The hard parts are the boundaries: how a session at the IdP relates to sessions at each app, how cookies behave across different domains, how logout propagates, and how much damage a single compromised IdP can do (the blast radius of central identity is large, which is the price of its convenience).

For browser apps specifically, current security guidance increasingly steers away from holding OAuth tokens in JavaScript-reachable storage at all, because of the XSS exposure established back at rung three. The Backend-for-Frontend (BFF) pattern is the answer: a server-side component owned by the same team holds the OAuth tokens, exchanges and refreshes them, and exposes the API to the browser behind a plain same-site `HttpOnly` session cookie. The browser never sees a token; XSS has nothing to exfiltrate; and the well-understood cookie-session machinery (with `SameSite` and CSRF defenses) does the front-end work it has always done well. The cost is an extra server tier and the need to handle the cookie-and-CSRF concerns deliberately — a tradeoff that is increasingly judged worth it, especially as third-party-cookie deprecation reshapes what cross-domain patterns even work.

**Handle:** Architect SSO for a suite of three apps behind one identity provider, then redesign the browser-facing one as a BFF. Produce a diagram and a written rationale covering: where tokens live in each design, how login and logout propagate across the apps, the cross-domain cookie considerations, and the specific XSS exposure the BFF removes versus the storage-in-JS approach.

---

## 10. [Master] Identity Architecture: Build-vs-Buy, Standards Judgment, and Defense in Depth

**Cluster: Treating identity as a platform, choosing wisely, and layering defenses.**

At the top of the ladder, identity stops being a feature and becomes infrastructure with org-wide consequences. The first architect-level call is build-vs-buy: a managed identity provider buys you vetted protocol implementations, MFA, compliance posture, and someone else's on-call — at the cost of money, lock-in, and surrendering some control; self-hosting keeps control and customization at the cost of owning a high-stakes security surface forever. The decision turns on compliance requirements, scale, team expertise, and risk appetite, not on preference — and even when you buy, you remain responsible for integrating it without quietly inheriting a weaker threat model than you intended. The master move is to know the standards landscape (OAuth2, OIDC, and the relevant security best-current-practice guidance) well enough both to apply it and to recognize when a real requirement pushes you off the standard path on purpose.

Defense in depth is the posture that distinguishes mature identity systems. Layers compound: multi-factor authentication and step-up auth for sensitive actions; sender-constrained tokens (DPoP or mTLS, at least conceptually) so a stolen bearer token is useless to the thief; device binding and anomaly detection; least-privilege scopes and short token lifetimes everywhere; and disciplined secret and key management with rotation so a single leaked key is recoverable. No single layer is trusted to be perfect, because none is. The throughline of the entire guide lands here as a non-negotiable: make the secure path the easy path so engineers fall into safety by default, lean on standardized protocols and audited libraries, and never — at any rung — substitute homemade cryptography for the vetted kind. *(Verify current provider endpoints, library behavior, and best-current-practice details against their documentation before implementing; this landscape shifts.)*

**Handle:** Write a one-page identity-architecture decision memo for a hypothetical org: make and justify a build-vs-buy call against explicit criteria, list the defense-in-depth layers you would require (MFA/step-up, token constraints, scopes/TTLs, key/secret rotation, monitoring) and what each defends, and name two places where a real requirement might justify deviating from standard guidance — and how you would de-risk doing so.
