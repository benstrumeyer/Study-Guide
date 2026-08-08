# Rung 7 — PKCE, OIDC, and Doing the Authorization-Code Flow Right

> **The authorization-code grant has a soft spot exactly where it is most used — public clients**: PKCE closes the interception gap, and OIDC adds real authentication on top of OAuth2's authorization-only foundation.

**Tier:** Advanced  ·  **Lesson handle:** An end-to-end spec of a PKCE-protected authorization-code + OIDC login: how `code_verifier`/`code_challenge` are generated and used, what the `openid` scope and `id_token` add, and the full `id_token` validation checklist (JWKS signature, `iss`, `aud`, `nonce`), naming the attack PKCE prevents.

---

## Intuition

Imagine you need to mail a stranger a locked strongbox containing a secret. You are worried that someone might intercept the box in transit, pop it open, and steal the secret before it reaches you. One obvious defense: put a padlock on the box whose key never leaves your hands.

Here is the twist — you have to send the box through an untrusted courier *before* you even know who will try to intercept it. So you do something clever. The day before you ship the box, you mail the courier company a photo of the padlock — just the photo, not the key. The courier company writes that photo number on the outside of the box. When the box arrives at the other end and someone wants to exchange it for the secret contents, they have to prove they hold the actual physical key that matches the photo. A thief who snatched the box in transit can wave the box around all they like, but without the key they get nothing.

That is PKCE in one paragraph.

- The **strongbox** is the authorization code that the provider redirects back to your app.
- The **padlock photo** you sent ahead of time is the `code_challenge` — a cryptographic hash of a random secret.
- The **key that never left your hands** is the `code_verifier` — the original random secret.
- The **courier company** is the authorization server; it records the `code_challenge` on the authorization request and demands the matching `code_verifier` at the token exchange step.

An attacker who intercepts the authorization code during the redirect — through a malicious app registered to the same custom URL scheme, through a browser extension, through a compromised redirect URI — gets a useless box. The real client holds the only key.

Now add one more layer. OAuth2 was designed for *delegated authorization* — letting an app call an API on your behalf. It was never designed to tell the app *who you are*. An access token says "the bearer may call the Photos API." It says nothing about whether the bearer is Alice or Bob or a script running at 3 a.m. OpenID Connect fixes this omission by defining a second token — the `id_token` — whose entire purpose is to make an authenticated identity claim. Think of the access token as a hotel key card (it opens doors, it doesn't name you) and the `id_token` as a passport (it names you and the issuing authority vouches for the name).

Putting it together: PKCE makes the code exchange proof-of-possession so that the public client that started the flow is the only one that can finish it. OIDC makes the resulting login carry a cryptographically verifiable identity assertion. Together they turn the authorization-code flow from "pretty good" into "actually correct."

---

## What's actually happening

### The public-client gap

Rung 6 described the authorization-code grant: the authorization server redirects the user back to your app with a short-lived code, and your app exchanges that code for tokens at the token endpoint. This exchange requires a `client_secret` to prove the app is who it claims to be — but only for *confidential clients*. A confidential client is a server-side app that can keep a secret: it runs in an environment the end user never touches, so storing a secret there is meaningful.

A *public client* cannot keep a secret. A single-page app ships its entire source to the browser; any secret embedded there is readable by anyone who opens DevTools. A native mobile app ships its binary; secrets embedded in binaries can be extracted with modest effort. Because neither can use a `client_secret`, neither can prove to the token endpoint that the exchange request is coming from the legitimate application rather than an attacker who stole the authorization code.

The attack goes like this:

1. The legitimate SPA or mobile app redirects the user to the authorization server and registers a redirect URI.
2. The authorization server authenticates the user and redirects the authorization code back to that URI.
3. On mobile, the redirect URI is often a custom URL scheme (like `myapp://callback`). Any app on the device can register to handle a given custom scheme. A malicious app registered to `myapp://callback` receives the authorization code instead of the legitimate one.
4. The malicious app sends the code to the token endpoint. Because there is no `client_secret` check (public client), the server happily exchanges it for tokens.

This is the *authorization code interception attack*. PKCE was designed specifically to prevent it.

```mermaid
sequenceDiagram
    participant App as Legitimate App
    participant AS as Authorization Server
    participant Evil as Malicious App

    App->>AS: Redirect to authorize, redirect_uri=myapp://callback
    AS-->>Evil: Code delivered to hijacked custom-scheme handler
    Evil->>AS: POST code to token endpoint, no client_secret
    AS-->>Evil: Tokens issued
```
*A public client has no client_secret to check, so whoever's app catches the redirect can cash in the code.*

### PKCE mechanics

PKCE — Proof Key for Code Exchange — adds a cryptographic binding between the authorization request and the token exchange. The binding is a one-way function: you commit to a value on the way in, and you prove you knew the preimage on the way out.

**Step 1 — Generate the `code_verifier`.**
Before the app redirects the user, it generates a high-entropy random string. The spec calls for at least 43 characters and at most 128 characters from an unreserved character alphabet. In practice you generate 32 random bytes and base64url-encode them, giving you a ~43-character string with strong entropy. This value is the `code_verifier`. It is stored locally (in memory for SPAs, in the OS keychain or in-memory for mobile) and never sent over the network until the exchange step.

**Step 2 — Derive the `code_challenge`.**
Compute `BASE64URL(SHA256(ASCII(code_verifier)))`. This is the `code_challenge`. The transformation method is `S256`. There is a plain method (no hashing) that exists for legacy compatibility but should never be used because it provides no security — the challenge *is* the verifier, so an interceptor has everything they need. Always use `S256`.

**Step 3 — Include the challenge in the authorization request.**
The redirect to the authorization server includes two extra query parameters:
```
code_challenge=BASE64URL(SHA256(code_verifier))
code_challenge_method=S256
```
The authorization server records these values alongside the pending authorization code.

**Step 4 — Receive the authorization code.**
The flow proceeds normally. The user authenticates, the authorization server redirects back with the code.

**Step 5 — Exchange the code by proving possession.**
The token endpoint request includes the `code_verifier`:
```
code=<the_authorization_code>
code_verifier=<the_original_random_string>
```
The authorization server recomputes `BASE64URL(SHA256(code_verifier))` and compares it to the `code_challenge` it stored in step 3. If they match, the exchange proceeds. If they do not match — because an attacker has the code but never had the `code_verifier` — the request is rejected.

The intercepted code is useless without the verifier, and the verifier was never sent over the network at the interception point.

```mermaid
sequenceDiagram
    participant App as Client App
    participant AS as Authorization Server

    App->>App: Generate code_verifier (random secret)
    App->>App: Derive code_challenge = SHA256(code_verifier)
    App->>AS: Authorization request, code_challenge + code_challenge_method=S256
    AS-->>App: Redirect back with authorization code
    App->>AS: Token request, code + code_verifier
    AS->>AS: Recompute SHA256(code_verifier), compare to stored code_challenge
    AS-->>App: Tokens issued, match confirmed
```
*The verifier never crosses the network until the token exchange, which travels over TLS to the server directly, not through the browser redirect.*

**PKCE is now recommended for all client types, not just public clients.** Even confidential clients benefit from the extra binding. The current OAuth 2.1 draft elevates PKCE from an optional extension to a required component of the authorization-code flow.

### Spectrums, not binaries: how strong is the protection?

PKCE is strong when the `code_verifier` is genuinely random and sufficiently long, and when the authorization server enforces that a challenge submitted with the authorization request must be satisfied at token exchange. It is weakened when:

- The verifier is generated with a weak random source (predictable or low-entropy).
- The authorization server accepts the `plain` challenge method, letting an attacker who intercepts the authorization request also have the verifier.
- The verifier is persisted insecurely (written to a log, stored in `localStorage` where an XSS payload could read it before the exchange completes).

PKCE addresses the redirect-phase interception attack. It does not protect against a compromised authorization server, a stolen device with an active session, or token theft after issuance. Defense in depth still matters.

### OAuth2 only authorizes — the identity gap

This bears repeating because the mistake is made so frequently in production systems that it deserves its own section.

An OAuth2 access token answers the question: *may the bearer call this API right now?* It is issued by an authorization server and consumed by a resource server. Its claims, if it has any, describe the scope of permission. Its subject (`sub`) is typically present but the resource server is not the intended audience for identity decisions — it is the intended audience for authorization decisions.

When your application receives an access token after the user logs in, and you inspect the token's contents to learn who the user is, you are committing a category error. You are reading an authorization artifact as if it were an authentication artifact. The problems:

- The access token's audience is the resource server (the API), not your application. If it is a JWT, the `aud` claim names the API, not you. Validating it as if it were meant for your app is semantically wrong.
- Access tokens may be opaque strings — no JWT structure at all — in which case you cannot read anything out of them.
- Even if the access token is a JWT containing a `sub`, the authorization server may rotate signing keys, change token formats, or issue the same `sub` value across different authentication contexts in ways that your application is not equipped to handle, because you are not supposed to be inspecting that token.
- An attacker who obtains an access token intended for an API can present it to your "identify the user from the token" logic and potentially impersonate the user.

The right artifact for identity is the `id_token` that OpenID Connect defines.

### OIDC: layering authentication onto OAuth2

OpenID Connect is a thin identity layer built on top of OAuth2. It defines:

1. A standard scope — `openid` — that signals "I want to authenticate the user, not just authorize API access."
2. A new token type — the `id_token` — that contains claims about the authentication event.
3. A `UserInfo` endpoint where your application can fetch additional profile claims.
4. A discovery document (`/.well-known/openid-configuration`) that lets clients find the provider's endpoints and JWKS URL without hardcoding them.
5. A standard set of parameters including `nonce` for replay protection.

When your application includes `scope=openid` (optionally alongside other scopes like `profile` or `email`) in the authorization request, the authorization server — now acting as an *OpenID Provider* — issues an `id_token` alongside the access token at the token endpoint.

Your application, in OIDC terminology, is the *relying party* (RP). You rely on the OpenID Provider to vouch for the user's identity.

### The id_token

The `id_token` is a JWT. Its payload contains a defined set of *claims*:

- **`sub`** — the subject: a stable, unique identifier for the user within the issuer's namespace. This is the right field to use as a user identifier in your database.
- **`iss`** — the issuer: the URL of the OpenID Provider that issued this token. Must match what you expect.
- **`aud`** — the audience: your application's `client_id`. Must match your `client_id` exactly. This is what distinguishes the `id_token` from the access token — the `id_token` is explicitly addressed to *your app*.
- **`exp`** — expiration timestamp. Reject expired tokens.
- **`iat`** — issued-at timestamp.
- **`nonce`** — if you sent a `nonce` in the authorization request, it must appear here with the same value. This is replay protection — without it, an attacker who captures an `id_token` from one flow could replay it in another.
- **`auth_time`** — when the user actually authenticated (distinct from when the token was issued).

The `id_token` may also contain profile claims directly if the provider includes them, or they can be fetched from the UserInfo endpoint.

### The nonce

The `nonce` is a random value your application generates before the authorization request, just like the `code_verifier`. Unlike the `code_verifier` it is sent in plaintext in the authorization request (not hashed). The provider binds it into the `id_token`. When your app receives the `id_token` it checks that the `nonce` matches what it originally sent. This prevents an attacker from capturing a legitimate `id_token` and injecting it into a different user's session — the nonce for the second session would be different and the check would fail.

Store the nonce the same way you store the PKCE `code_verifier` — in short-lived, session-scoped memory (or a short-lived HttpOnly cookie if you need it to survive a page reload), and discard it immediately after the check.

### id_token validation via JWKS

Because the `id_token` is a JWT, validating it means verifying its signature. The OpenID Provider signs `id_token`s with a key from its *JSON Web Key Set* (JWKS). The JWKS is a JSON document published at a URL that the discovery document advertises (typically something like `https://provider.example.com/.well-known/jwks.json`).

Each key in the JWKS has a `kid` (key ID) claim. The `id_token` header also carries a `kid`. Your validation logic:

1. Fetch the provider's JWKS (cache it per the HTTP cache headers; re-fetch on unknown `kid`).
2. Find the key whose `kid` matches the `id_token` header's `kid`.
3. Use that key to verify the JWT signature using the algorithm specified in the token header.
4. Check `iss` matches the expected issuer.
5. Check `aud` contains your `client_id`.
6. Check `exp` is in the future.
7. Check `nonce` matches what you stored.

Rung 4 covered JWT validation in detail. The additions here are: always validate `aud` against your `client_id` (the issuer can serve many apps; an `id_token` meant for a different app should be rejected), and always validate `nonce`.

Never skip the JWKS-based signature check. Never accept an `id_token` whose `iss` you do not recognize. Both checks are easy to add and protect against entire classes of confusion attack.

```mermaid
flowchart TD
    A["Fetch JWKS from jwks_uri"] --> B["Find key matching id_token header kid"]
    B --> C["Verify signature with that key"]
    C --> D{"Signature valid?"}
    D -- No --> R["Reject id_token"]
    D -- Yes --> E{"iss matches expected issuer?"}
    E -- No --> R
    E -- Yes --> F{"aud contains client_id?"}
    F -- No --> R
    F -- Yes --> G{"exp in the future?"}
    G -- No --> R
    G -- Yes --> H{"nonce matches stored nonce?"}
    H -- No --> R
    H -- Yes --> S["Accept id_token, discard stored nonce"]
```
*Any single failed check anywhere in the chain rejects the token — there's no partial trust.*

### The UserInfo endpoint

The `id_token` intentionally carries only the core authentication claims — it is supposed to be small because it travels in URLs and tokens. Profile data (name, email, avatar, phone number) belongs at the UserInfo endpoint. After validating the `id_token`, your app makes a GET request to the UserInfo endpoint using the access token as a Bearer credential. The response is a JSON object of claims.

Note: you still use the access token to *authorize* the UserInfo API call — that is exactly what access tokens are for. But you use the `id_token` to establish *who the user is*. These are two different artifacts doing two different jobs.

### The complete picture: what each token does

| Token | Audience | Purpose | Format |
|---|---|---|---|
| `id_token` | Your application (`client_id`) | Proves identity: who authenticated, when, with what assurance | Always JWT |
| Access token | The resource server (API) | Authorizes API calls | JWT or opaque |
| Refresh token | The token endpoint | Gets new access tokens without re-authenticating | Opaque |

These roles do not blur. An access token is not evidence of who the user is. An `id_token` should not be sent to APIs as a Bearer credential. A refresh token should never leave the backend.

---

## The workflow (copy this)

This is the step-by-step for a PKCE-protected authorization-code flow with OIDC. Follow it in order.

**Before you start:** Load the provider's discovery document from `/.well-known/openid-configuration`. From it, read `authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`, and `jwks_uri`. Cache these.

**Step 1 — Generate secrets.**
Generate a cryptographically random `code_verifier`: 32 random bytes, base64url-encoded (no padding). Generate a random `nonce`: 16–32 random bytes, base64url-encoded. Store both in short-lived session storage (memory preferred; a short-lived HttpOnly session cookie is acceptable for page-reload resilience).

**Step 2 — Derive the code_challenge.**
Compute `code_challenge = BASE64URL(SHA256(ASCII(code_verifier)))`. Method: `S256`.

**Step 3 — Build the authorization URL.**
Compose a redirect to the authorization endpoint with:
```
response_type=code
client_id=<your_client_id>
redirect_uri=<your_exact_registered_redirect_uri>
scope=openid profile email      (openid is mandatory for OIDC)
state=<random_value>            (CSRF protection on the redirect; see Rung 6)
nonce=<your_generated_nonce>
code_challenge=<derived_challenge>
code_challenge_method=S256
```
Redirect the user's browser to this URL.

**Step 4 — User authenticates.**
The authorization server handles authentication and consent. Your app waits.

**Step 5 — Receive the callback.**
The authorization server redirects to your `redirect_uri` with `code` and `state`. Validate `state` matches what you stored (prevents CSRF on the callback). Retrieve your stored `code_verifier` and `nonce`.

**Step 6 — Exchange the code.**
POST to the token endpoint:
```
grant_type=authorization_code
code=<received_code>
redirect_uri=<same_exact_uri_as_step_3>
client_id=<your_client_id>
code_verifier=<the_original_verifier>
```
(Confidential clients also send `client_secret` or a `client_assertion`; public clients do not.)

**Step 7 — Receive tokens.**
The token endpoint responds with `access_token`, `id_token`, optionally `refresh_token`, and `expires_in`.

**Step 8 — Validate the id_token.**
(Full checklist in the next section.)

**Step 9 — Establish the session.**
Extract `sub` from the validated `id_token`. Look up or create the user in your database keyed on `iss` + `sub` (the combination is globally unique). Issue your own application session. Discard the `nonce` and `code_verifier` — they are single-use.

**Step 10 — Fetch profile if needed.**
If you need profile claims not in the `id_token`, call the UserInfo endpoint with the access token as a Bearer credential. Treat the response as supplemental; `sub` is still the authoritative identifier.

---

## Produce the artifact

This is the spec you hand to a reviewer, a teammate, or your future self. Fill in the provider-specific values.

```
PKCE + OIDC Authorization-Code Flow — End-to-End Spec
======================================================

PROVIDER
  Discovery URL : https://<provider>/.well-known/openid-configuration
  authorization_endpoint : (loaded from discovery)
  token_endpoint         : (loaded from discovery)
  userinfo_endpoint      : (loaded from discovery)
  jwks_uri               : (loaded from discovery)

CLIENT
  client_id    : <your_client_id>
  client_type  : public | confidential
  redirect_uri : <exact_registered_uri>

AUTHORIZATION REQUEST  (Step 3)
  response_type         = code
  scope                 = openid profile email   (at minimum: openid)
  state                 = <random, stored in session>
  nonce                 = <random, stored in session>
  code_challenge        = BASE64URL(SHA256(ASCII(code_verifier)))
  code_challenge_method = S256

PKCE VERIFIER  (Steps 1-2)
  code_verifier : 32 random bytes, base64url-encoded (no padding)
  code_challenge: BASE64URL(SHA256(ASCII(code_verifier)))
  Storage       : session memory (never localStorage)

CALLBACK VALIDATION  (Step 5)
  [ ] state matches stored state
  [ ] no error parameter present

TOKEN EXCHANGE  (Step 6)
  grant_type    = authorization_code
  code          = <received code>
  redirect_uri  = <same as authorization request>
  client_id     = <client_id>
  code_verifier = <stored verifier>
  (+ client_secret if confidential client)

ID_TOKEN VALIDATION CHECKLIST  (Step 8)
  [ ] 1. Fetch JWKS from jwks_uri (use cache; re-fetch on unknown kid)
  [ ] 2. Find key matching id_token header kid
  [ ] 3. Verify signature using that key and the algorithm in the header
  [ ] 4. iss == expected issuer (exact string match)
  [ ] 5. aud contains client_id (reject if aud is for a different client)
  [ ] 6. exp > now (reject expired tokens; allow small clock skew ~60s)
  [ ] 7. nonce == stored nonce (then discard the stored nonce)
  [ ] 8. (optional) auth_time is recent enough for your assurance level

SESSION ESTABLISHMENT  (Step 9)
  User identifier : iss + sub  (composite key; sub alone is not globally unique)
  Discard         : code_verifier, nonce, authorization code

ATTACK THIS SPEC PREVENTS
  Authorization code interception: an attacker who intercepts the code
  during the redirect cannot exchange it because they lack code_verifier.
  The code_challenge was committed upfront; only the holder of code_verifier
  can satisfy the server's verification at token exchange.

WHAT THIS SPEC DOES NOT REPLACE
  - Access tokens are still bearer tokens; protect them in transit and storage.
  - Refresh tokens need rotation and reuse detection (Rung 8).
  - Logout requires more than discarding local state (Rung 8).
```

---

## Pitfalls

**Pitfall 1: Skipping PKCE on public clients**
The tell: a SPA or mobile app's authorization request URL contains no `code_challenge` or `code_challenge_method` parameter.
Fix: Always generate a `code_verifier` and `code_challenge` before the redirect. Modern authorization servers will reject public-client requests that lack PKCE; if yours does not, file that as a server misconfiguration. There is no legitimate reason for a public client to omit PKCE.

**Pitfall 2: Using the access token to identify the user**
The tell: your application decodes the access token's JWT payload and reads `sub` or `email` from it to know who is logged in, or your application sends the access token to your own backend to verify identity.
Fix: Use the `id_token` to establish identity. The `id_token` is addressed to your application (`aud` = your `client_id`), carries a validated `nonce`, and is specifically designed for this purpose. Store `iss` + `sub` from the validated `id_token` as your internal user key. The access token goes to APIs; the `id_token` goes to your session logic.

**Pitfall 3: Not validating the nonce — replay vulnerability**
The tell: your `id_token` validation code checks `iss`, `aud`, `exp`, and signature but does not check the `nonce` claim; or you do not generate a `nonce` at all.
Fix: Generate a cryptographically random `nonce` before every authorization request. Include it as a parameter. Validate that the `id_token` carries the same value. Discard the stored `nonce` immediately after the check — it must not be reusable. Without nonce validation, a captured `id_token` can be injected into a different session.

**Pitfall 4: Not validating id_token aud and iss**
The tell: your validation code verifies the signature and expiry but treats any `id_token` from a recognized provider as valid for your application.
Fix: `iss` must exactly match the expected issuer string. `aud` must contain your specific `client_id`. An OpenID Provider may serve many clients; an `id_token` issued to a different application is not valid for yours even if the signature checks out. An attacker controlling a different client registered with the same provider could craft a confusion attack if you skip `aud` validation.

**Pitfall 5: Using the plain code_challenge_method**
The tell: the authorization request includes `code_challenge_method=plain`, which means the `code_challenge` is literally the `code_verifier` — no hashing.
Fix: Always use `S256`. With `plain`, an attacker who intercepts the authorization request (before the redirect, visible in browser history or server logs) also has the verifier. `S256` means the challenge is a one-way hash — the verifier itself never appears until the token exchange, and by then it is being sent directly to the token endpoint over TLS, not through the browser.

**Pitfall 6: Treating an opaque access token as a JWT**
The tell: your code calls `JSON.parse(atob(accessToken.split('.')[1]))` on the access token to read claims, without first verifying that it is actually a JWT.
Fix: Decide up front whether the access token from your provider is a JWT or opaque. Many providers issue opaque access tokens even when they issue JWT `id_token`s. An opaque access token has no readable payload. If you need user identity, use the `id_token` or the UserInfo endpoint — never rely on the internal structure of the access token, which is an implementation detail of the authorization server that can change without notice.

---

## Terms used

- **PKCE (Proof Key for Code Exchange)** — an extension to the authorization-code grant that binds the token exchange to the party that started the authorization request, by requiring proof of a secret that was committed (as a hash) upfront.

- **code_verifier** — a high-entropy random string generated by the client before the authorization request. It is the secret that proves possession. It is never sent over the network at the point of interception (the redirect); only presented at the token endpoint over TLS.

- **code_challenge** — the hash of the `code_verifier` (`BASE64URL(SHA256(code_verifier))`), sent as a parameter in the authorization request so the server can verify possession later.

- **Proof of possession** — a protocol property where the requester must demonstrate they hold a secret that was cryptographically committed earlier, not merely present a token they could have stolen.

- **Public client** — an OAuth2 client that cannot maintain the confidentiality of a `client_secret`: single-page apps and native mobile apps. Because they cannot authenticate themselves to the token endpoint, PKCE provides the binding that a `client_secret` would otherwise provide.

- **OpenID Connect (OIDC)** — an identity layer built on top of OAuth2. It defines the `openid` scope, the `id_token`, the UserInfo endpoint, and a discovery mechanism. It answers "who is this user?" — a question OAuth2 deliberately did not answer.

- **id_token** — a JWT issued by an OpenID Provider alongside (or instead of) the access token when the `openid` scope is requested. Its audience is the client application. It contains authentication claims: `sub`, `iss`, `aud`, `exp`, `iat`, `nonce`, and optionally profile data.

- **openid scope** — the OAuth2 scope value that signals an OIDC request. Without it, the token endpoint returns only an access token. With it, the provider also returns an `id_token` and makes the UserInfo endpoint available.

- **nonce** — a random, single-use value the client generates and includes in the authorization request. The OpenID Provider binds it into the `id_token`. The client validates that the `id_token`'s `nonce` matches what it originally sent, preventing replay attacks.

- **UserInfo endpoint** — an OIDC-defined API endpoint, protected by the access token, that returns additional profile claims about the authenticated user. Used when the `id_token` alone does not carry all the profile data your application needs.

- **JWKS (JSON Web Key Set)** — a JSON document published by a token issuer containing the public keys used to verify token signatures. Clients fetch the JWKS to validate `id_token` signatures. Keys are identified by `kid`.

- **Claims** — the key-value assertions inside a JWT or UserInfo response. In OIDC, standard claims include `sub`, `iss`, `aud`, `exp`, `iat`, `nonce`, `name`, `email`, etc.

- **Relying party** — in OIDC terminology, the application that relies on the OpenID Provider to authenticate the user. Equivalent to the OAuth2 client in most flows.

- **Access token vs id_token** — the access token authorizes API calls; it is addressed to the resource server. The `id_token` asserts user identity; it is addressed to the relying party. They are different artifacts with different audiences and must not be substituted for each other.

---

## Going deeper

**Read:**
- The OAuth 2.0 Security Best Current Practice (BCP) and the OAuth 2.0 for Browser-Based Apps BCP (both from the IETF OAuth working group) describe why PKCE is now required for all clients and how to handle the specific challenges of SPAs — where to store tokens, how to handle iframes and silent refresh, and what the current best practice is for public clients in browsers. Read them conceptually; the normative language is dense but the reasoning is accessible.
- The OpenID Connect Core 1.0 specification defines the `id_token`, all standard claims, the UserInfo endpoint, and the validation algorithm. Section 3.1 (the basic flow) and Section 3.1.3.7 (ID Token Validation) are the most directly applicable to this rung.

**Practice:**
- Write out the full `id_token` validation steps from memory, without looking at this lesson. Then run a real PKCE + OIDC flow against a provider (Auth0, Okta, or any provider with a free tier), capture the `id_token` with browser DevTools or a proxy, and manually decode and validate it. Confirm your `nonce` appears in the payload. Confirm `aud` is your `client_id`.
- Write a small function that takes an `id_token` string, a JWKS endpoint URL, an expected issuer, and an expected client ID, and returns validated claims or throws. Cover all seven checklist items. Test it against a token where each check fails.

**Bridge to Rung 8:**
Issuing the `id_token` and access token is only half the job. You now hold tokens that will expire, may be stolen, and need to be revoked when the user logs out or their device is compromised. Rung 8 — Token Lifecycle: Refresh, Rotation, Revocation, and Logout — picks up exactly here: how short-lived access tokens pair with refresh tokens, why refresh token rotation with reuse detection matters, how to handle the authorization server's signing key rotating under you (JWKS cache invalidation), and what real layered logout looks like when you have access tokens, refresh tokens, a server-side session, and possibly an upstream IdP session all in play simultaneously. The move from "I know how to get tokens" to "I know how to manage tokens across their entire lifetime" is the step from good to robust.
