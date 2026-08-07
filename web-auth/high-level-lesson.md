# Web Auth & Identity — OAuth2/OIDC, Sessions & JWT: The Route Up

Authentication is where almost every app stores its most dangerous code: the bug that lets a stranger become you. Insecure auth looks *identical* to secure auth on the happy path — the login succeeds either way — which is exactly why it's so easy to get wrong quietly. This is a standalone, ten-level mini-course covering the entire arc: the foundational distinction (who you are vs. what you may do), sessions and cookies, the browser threat model (XSS/CSRF), JWTs, the sessions-vs-JWT strategy debate, OAuth2, PKCE/OIDC, the full token lifecycle, SSO/federation/BFF, and finally the architect's judgment call of build-vs-buy and defense in depth. By the end you'll be able to design, implement, and defend a real identity system, and explain every tradeoff you made.

Each level leans on the one below it — the sequence matters. One rule holds at every level: make the easy thing the secure thing, lean on vetted protocols and libraries, and never roll your own crypto.

**How to use this lesson:** Read it top to bottom once — it's built to be taught aloud and discussed. After each level, try explaining the "Teaching" section back in your own words before moving on; that's the actual test of whether it landed. Use the Glossary at the end as a quick-reference anytime a term reappears.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Cleanly separate authentication ("who are you?") from authorization ("what may you do?"); understand HTTP statelessness and password hashing |
| 2 | Beginner | Implement a secure server-side session with correct cookie attributes and session-fixation defense |
| 3 | Novice | Reason about the XSS/CSRF threat model and the token-storage tradeoff it forces |
| 4 | Novice | Decode and correctly verify a JWT, avoiding the classic forgery footguns |
| 5 | Intermediate | Choose between stateful sessions and stateless JWTs (or a hybrid) for a given system, naming the accepted failure mode |
| 6 | Intermediate | Explain OAuth2's four roles and walk the authorization-code grant end to end |
| 7 | Advanced | Implement PKCE for public clients and OIDC for real authentication on top of OAuth2 |
| 8 | Advanced | Design the full token lifecycle: refresh, rotation with reuse detection, JWKS handling, and layered logout |
| 9 | Expert | Architect SSO/federation across apps and providers, and redesign browser apps with the BFF pattern |
| 10 | Master | Make the build-vs-buy call on real criteria and layer defense in depth across an identity platform |

---

## Level 1 — The Two Questions: Authentication vs Authorization

**Capability:** You cleanly separate "who are you?" from "what may you do?", understand why HTTP forces every request to re-prove identity, and know that passwords are never stored in plaintext.

**Cluster:** Authentication vs. authorization; HTTP statelessness; the credential problem; password hashing and salting; the credential/session/token trio.

**Teaching**

Think of a nightclub. The bouncer at the door checks your ID — that's **authentication**, answering "who are you?" Once you're in, a wristband color tells the bartender and the backstage guard what you're allowed to do — that's **authorization**, answering "what may you do?" These are different questions, asked by different people, at different moments, using different evidence. Conflating them is the original sin of auth code: if your authorization check secretly re-verifies identity, or if you write `if (user.isLoggedIn) allowAccess()`, you've used authentication as a stand-in for authorization — a privilege-escalation bug waiting to happen, because *any* authenticated user gets access regardless of role.

Now the deeper problem: HTTP is stateless. Every request arrives at the server with total amnesia — the server has no memory that you were just here a second ago. This isn't a bug; it's what lets HTTP scale. But it means every request needs some carried proof of "I already proved who I am." That proof takes one of three forms, forming a spectrum: **re-send the credential every time** (costly, risky — think HTTP Basic Auth), **present a reference to server-held state** (a session ID pointing at a server record), or **present a self-contained proof** (a signed token the server can verify without a lookup). Sessions and tokens are the two answers the rest of this course explores in depth.

Before any of that, you need to get through the door once — with a **credential**, classically a password. Here's the core credential problem: the server must be able to verify a password without ever being able to recover it, because databases get stolen constantly, and users reuse passwords everywhere. The fix is **password hashing**: run the password through a one-way function and store only the output. Critically, use a *slow*, purpose-built function — bcrypt, scrypt, or Argon2 — not a fast general-purpose hash like SHA-256 or MD5. Fast hashes let an attacker with a stolen database try billions of guesses per second; a properly slow hash limits that to thousands. **Salting** — a random per-user value combined with the password before hashing — ensures two users with the same password get different stored hashes and defeats precomputed rainbow-table attacks. Login becomes: look up the salt and hash, hash the typed password with the same slow function, and do a **constant-time comparison** (never a naive `==`, which leaks timing information byte by byte).

Lock in the vocabulary now: a **credential** is the one-time secret used to prove identity at login (a password). A **session** is server-side state — the server holds the truth, the client holds only an opaque pointer (the session ID). A **token** is a self-contained, signed proof the client carries — the server verifies it without needing a lookup, but can't easily revoke it before it expires because there's no record to delete. Every later level is really about the tradeoffs among these three.

**Prove it:** Write a one-page glossary in your own words for authentication, authorization, credential, session, token, and password hashing — with one "what breaks if you get this wrong" sentence each — then sketch the request/response of a single login: what the browser sends, what the server checks, and what comes back.

---

## Level 2 — Sessions and Cookies: Keeping Someone Logged In

**Capability:** You can implement a classic server-side session with the cookie attributes that actually matter, and you understand session fixation and timeout policy.

**Cluster:** Server-side session creation; cookie attributes (`HttpOnly`, `Secure`, `SameSite`, `Path`, `Domain`, `Max-Age`); session fixation and ID regeneration; idle vs. absolute timeout; real logout.

**Teaching**

Picture a coat-check counter: you hand over your coat, get a numbered stub, and the stub means nothing to anyone else — the real coat (your identity and permissions) sits behind the counter. On login, the server (1) generates a large, cryptographically random, unguessable **session ID** — never `Math.random()`, never sequential, at least 128 bits of entropy — (2) stores a record keyed by that ID (user ID, roles, timestamps) in a session store (in-memory, Redis, or a database), and (3) sends the ID to the browser via `Set-Cookie`. From then on the browser auto-attaches the cookie to every request, and the server just looks up the record. The cookie holds a *pointer*, not the state itself — an attacker who steals the cookie can impersonate the user only until the server deletes that record, and they can't forge a different role because the role lives server-side.

The cookie attributes are the entire security surface of this pattern:

- **`HttpOnly`** — hides the cookie from JavaScript entirely (`document.cookie` won't show it). This is the primary defense against session theft via XSS. Set it always, no exceptions.
- **`Secure`** — the cookie is only ever sent over HTTPS, never plaintext HTTP. Always set in production.
- **`SameSite`** — controls cross-site sending. `Strict` never sends cross-site (strongest CSRF defense, but breaks landing on your site from an external link). `Lax` (the sensible default) allows cookie-carrying top-level GET navigations but blocks cross-site POST/PUT/DELETE — the ones an attacker would forge. `None` sends everywhere and requires `Secure`; use only when you genuinely need cross-site cookies. Always set this explicitly rather than relying on browser defaults.
- **`Path`** and **`Domain`** scope the cookie in space. Omit `Domain` to scope it to the exact host (safer); an overly broad `Domain` means an XSS bug on any subdomain can steal your main app's session cookie.
- **`Max-Age`/`Expires`** control lifetime. No lifetime attribute = a **session cookie** (dies when the browser closes). A positive `Max-Age` = a **persistent cookie** (survives restarts — "remember me").

**Session fixation** is a sneaky attack: if an attacker can plant a known session ID on your browser before you log in (via a pre-auth cookie or URL param), and your server just "upgrades" that same ID to authenticated status at login, the attacker's pre-known ID is now a valid authenticated session. The fix is simple and mandatory: **always generate a brand-new session ID at the moment of successful login** (and at any privilege escalation), destroying the old one.

Two independent server-side clocks matter: **idle timeout** (log out after N minutes of inactivity) and **absolute timeout** (log out after N hours regardless of activity), tuned to your risk tolerance — banking apps might use single-digit minutes of idle time; social apps might allow days. Finally, **real logout is two steps, not one**: clearing the browser cookie is just convenience (it stops accidental resends); the security-relevant step is deleting the session record on the server, so a copied cookie stops working immediately.

**Prove it:** Implement (or fully specify) a login that creates a server-side session, sets a cookie with `HttpOnly`, `Secure`, and an explicit `SameSite` value, and regenerates the session ID on login. Write a table mapping each cookie attribute to the threat it addresses and the value you chose.

---

## Level 3 — The Threat Model: XSS, CSRF, and Where Credentials Live

**Capability:** You can name the two dominant browser attacks, explain the storage tradeoff they force, and question the "just put the JWT in localStorage" default.

**Cluster:** Cross-site scripting (XSS); cross-site request forgery (CSRF); the HttpOnly-cookie vs. localStorage tradeoff; SameSite as partial CSRF defense; defense in depth (CSP, output encoding).

**Teaching**

Two attackers with almost perfectly opposite capabilities dominate browser auth. **XSS is a thief who gets inside your house** — attacker-controlled JavaScript running in your own page's origin, via reflected XSS (payload in a URL parameter), stored XSS (payload persisted in your database and served to many victims — the most dangerous variant), or DOM-based XSS (client-side only, never touches the server, so server logs show nothing). Once that script runs, it has the run of the place: it can read `localStorage`, read any non-`HttpOnly` cookie via `document.cookie`, and make authenticated `fetch` calls exactly as your own code could. **CSRF is a forger who never sets foot inside** — a malicious site can't read your cookies, but it can trick your browser into *sending* an authenticated request, because browsers auto-attach cookies to any request to a matching domain regardless of which page triggered it. The attacker never reads the credential; they just cause it to be used (a "confused deputy" attack).

These two attacks pull in opposite directions on the storage question — this is the crux of the whole lesson: **an `HttpOnly` cookie is invisible to XSS but auto-sent, so it's exposed to CSRF** (mitigated by `SameSite` and anti-CSRF tokens). **`localStorage` is never auto-attached, so CSRF is a non-issue by construction — but any injected script reads it instantly and exfiltrates it**, with no post-hoc mitigation possible. This is why "just store the JWT in localStorage," the most common SPA tutorial default, is worth pushing back on: it trades a well-understood, well-mitigated attack (CSRF) for a catastrophic, essentially unmitigatable one (persistent credential theft via XSS). And crucially, signing a JWT doesn't help here — a JWT is a **bearer token**: whoever holds it can use it, full stop. The signature proves the issuer minted it; it says nothing about whether the current holder is the legitimate one.

`SameSite=Lax`/`Strict` significantly reduces CSRF risk but isn't a complete defense on its own — `Lax` still allows cookie-carrying cross-site GET navigations, older browsers may not enforce it, and OAuth2 flows (Level 6+) often need cross-site redirect tolerance that complicates `Strict`. Anti-CSRF tokens (synchronizer token or double-submit cookie) remain a robust complement for apps needing broad compatibility. On the XSS side, a strong **Content Security Policy (CSP)** limits what injected scripts can load or exfiltrate to, and rigorous output encoding at the templating layer is the more fundamental defense — CSP is second line, not first.

The real skill here isn't memorizing "cookies good, localStorage bad" — it's sitting with a specific app's actual surface (does it render user content? does it have cross-origin flows?) and naming the tradeoff deliberately, then layering defenses so no single control is trusted to hold forever.

**Prove it:** Produce a one-page threat-model comparison table: HttpOnly-cookie vs. localStorage, across XSS exposure, CSRF exposure, required mitigation, and failure-if-missing. End with your default recommendation and the one condition that would flip it.

---

## Level 4 — JWT: What a Signed Token Actually Is

**Capability:** You can decode a JWT's three parts, explain signed-vs-encrypted, and verify one correctly using a strict, ordered checklist.

**Cluster:** Header/payload/signature structure; base64url encoding; signed vs. encrypted; symmetric (HS256) vs. asymmetric (RS256/ES256) signing; registered claims (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`); the verification checklist; `alg:none` and algorithm-confusion attacks.

**Teaching**

A JWT is three base64url-encoded segments joined by dots: `<header>.<payload>.<signature>`. The **header** is a small JSON object naming the algorithm (`alg`) and optionally a key ID (`kid`). The **payload** is the claims object — `sub` (who the token is about, a stable ID), `iss` (who issued it), `aud` (who it's meant for), `exp`/`nbf` (validity window), `iat` (issued-at), plus any custom claims. The **signature** is the output of signing the raw bytes of `<header>.<payload>` with a key; changing a single character anywhere in the header or payload breaks it.

The single most important fact: **a JWT is signed, not encrypted**. Base64url is a reversible *encoding*, not encryption — anyone can decode the payload instantly with no key at all. The signature proves authorship and integrity (nobody tampered with it after minting), not confidentiality. This means: never put a password, private key, or anything embarrassing-if-leaked into a JWT payload. It's fine for identity assertions and coarse claims, not for secrets.

**Symmetric signing (HS256)** uses one shared secret for both signing and verifying — fine for a single service, dangerous once multiple services need to verify, because anyone who can verify can also forge. **Asymmetric signing (RS256, ES256)** uses a private key to sign and a widely-distributable public key to verify — the private key never leaves the issuer, so any number of services (or third parties) can verify without gaining forgery power. This is why cross-service and IdP-issued tokens use RS256/ES256 by default, with public keys published via a JWKS endpoint.

**Verification is a strict, ordered checklist — skip a step and you have a vulnerability:**
1. **Pin the expected algorithm from your own config, never from the token's header.** This is the single most important rule.
2. Select the key (using `kid` as a lookup hint, not a security boundary).
3. Verify the signature against the pinned algorithm and selected key.
4. Check `exp` (not expired) and `nbf` (not premature), with a small clock-skew tolerance.
5. Check `iss` matches exactly.
6. Check `aud` includes your service's identifier.

Only after all six pass do you trust the claims. The two famous footguns both come from trusting the token's own header to drive verification behavior: **`alg:none`** exploits libraries that honor the spec-legal `"alg":"none"` value and skip signature verification entirely — an attacker can forge any payload if this is accepted. **Algorithm confusion** tricks a server expecting RS256 into verifying with HS256 using its own *public* key (which is, well, public) as the HMAC secret — since the attacker can compute the same HMAC, the forged signature "verifies." Both are closed the same way: pin the algorithm in your own configuration and reject anything else before doing any other processing. This is exactly why you use a vetted library and never hand-roll verification — the correctness risk (timing attacks, base64 padding edge cases, `aud`-as-array-vs-string handling) isn't worth the lines saved.

**Prove it:** Decode a real JWT by hand into its three parts and label every claim. Write the verification checklist as ordered steps, naming the attack each step prevents, and note which library you'd use rather than hand-rolling the crypto.

---

## Level 5 — Sessions vs JWT: Choosing a Server-Side Auth Strategy

**Capability:** You can argue both sides of stateful vs. stateless without dogma, and pick (and defend) a strategy for a concrete system.

**Cluster:** Stateful sessions vs. stateless JWTs; the revocation problem; short-lived access tokens + refresh tokens; denylists; hybrid patterns; system-driven choice (monolith / microservices / mobile).

**Teaching**

A hotel keycard system: every door tap phones the front desk to ask "is this card still valid?" — revoke a guest and the very next tap fails. That's a **stateful session**: identity lives server-side, revocation is a single delete, but every server needs access to a shared session store, which becomes a coordination point once you scale past one machine (you need either sticky sessions, hurting load distribution, or a shared store like Redis, a new failure domain to operate).

A festival wristband, by contrast, carries your access tier printed on it — any gate can verify it independently with no phone call to a central office. That's a **JWT**: fully self-contained, verified by pure computation, perfect for many independent services verifying identity with zero shared-state coupling. But here's the uncomfortable truth the wristband story exposes: if you discover the wristband was resold, you can't revoke it — it says "valid until 11pm" right there. The best you can do is a denylist at specific gates, which just turns those gates back into session-style lookups. **JWTs don't remove the revocation problem, they relocate it** — someone still has to pay the cost of checking whether a not-yet-expired credential should actually be honored right now.

The dominant real-world resolution is a **hybrid**: short-lived access tokens (minutes) that verify by signature alone with no lookup, plus a longer-lived **refresh token** that *is* checked/revocable server-side. A leaked access token expires fast; the refresh token controls the actual long-term access and can be cut off instantly. Other named middle grounds: a **denylist** checked only on sensitive operations (not every request — you get selective statefulness), a **hybrid reference token** where the JWT carries basic claims but points at a server record for authoritative state, and simply a well-run **shared session store with a fast read layer** (Redis in front) for high-traffic monoliths.

The right choice is a function of your system's shape, not a philosophical stance:
- **Server-rendered monolith, one database:** sessions are almost always correct — you already have a database, a sessions table is trivial, revocation is free. Reaching for JWTs here is usually fashion, not engineering need.
- **Microservices, many independently-verifying services:** short-lived JWTs shine — each service verifies with no coupling to a central store. You accept a short damage window on access-token theft as the cost of avoiding that coupling.
- **Mobile app on a shared API:** the client is a public client with no server-side session of its own, so JWTs + refresh tokens (stored in the platform's secure credential store) are the natural fit.

The discipline that separates a mature decision from a fashionable one: **name the accepted failure mode explicitly.** "A stolen access token is usable for up to 15 minutes" or "if Redis goes down, auth fails closed" — write it down. If you can't name a failure mode, you haven't finished the decision.

**Prove it:** Write a decision memo picking a strategy for three systems — a server-rendered monolith, a microservices backend, and a mobile app on a shared API — stating for each the choice, the revocation story, the scaling story, and the one risk knowingly accepted.

---

## Level 6 — OAuth2 Roles, Grants, and Why "Login with Google" Exists

**Capability:** You can name the four OAuth2 roles and walk the authorization-code grant end to end, and you understand why OAuth2 is not a login system.

**Cluster:** The password antipattern; the four roles (resource owner, client, authorization server, resource server); the authorization-code grant; scopes; the `state` parameter; confidential vs. public clients; why implicit/password grants are deprecated.

**Teaching**

**OAuth2 is not an authentication protocol — it's delegated authorization**, and internalizing that early prevents a year of confusion. It exists because of the **password antipattern**: before OAuth2, letting an app access your data elsewhere meant literally typing your real password into that app. That app now permanently held your credential, revoking access meant changing your password (breaking every other integration), and there was no scoping or audit trail. Think of a valet key: it starts your car but won't open your house — a physically distinct, narrowly scoped, independently revocable credential. OAuth2 builds valet keys for the web.

Four roles, precisely distinguished (confusion in OAuth2 always comes from blurring these): the **resource owner** (you, the user, who owns the data), the **client** (the whole application wanting access — not just the browser, the backend too), the **authorization server** (authenticates the user, gets consent, issues tokens — Google's auth infrastructure), and the **resource server** (hosts the protected API and validates tokens on each request — the Google Calendar API).

The **authorization-code grant** is the flow to know cold:
1. **Registration** (one-time): the client registers with the authorization server, gets a `client_id` and (for confidential clients) a `client_secret`, and registers exact **redirect URIs**.
2. **Authorization request**: the client redirects the browser to the authorization server with `response_type=code`, `client_id`, `redirect_uri`, `scope`, and a random `state` value.
3. **User authenticates and consents** directly with the authorization server — the client never sees the password.
4. **Authorization code redirect**: the authorization server redirects back to the exact registered `redirect_uri` with a short-lived, single-use `code` and the echoed `state`.
5. **Code exchange (back-channel)**: the client's *server* — not the browser — POSTs the code to the token endpoint along with its `client_id`/`client_secret`, and gets back an access token (and usually a refresh token).
6. The client uses the access token as `Authorization: Bearer <token>` against the resource server.

Why exchange server-to-server rather than returning the token directly? Because that back-channel call is authenticated with the client secret — an attacker who intercepts the code from the browser redirect (visible in history, referrer headers) still can't redeem it without also holding the secret, which never touched the browser.

**Scopes** implement least privilege: the client requests only the narrow permissions it needs, the user sees them on the consent screen, and the issued token carries only those. **The `state` parameter is CSRF protection for the callback**: a random value generated and stored by the client before the redirect, echoed back by the authorization server, and checked on return — without it, an attacker could trick a victim into completing *the attacker's own* OAuth flow, effectively logging the victim into the attacker's account.

**Confidential clients** (server-side apps) can hold a secret and authenticate the code exchange with it. **Public clients** (SPAs, native/mobile apps) cannot — any embedded secret is extractable by anyone who can inspect the app. This is exactly why the **implicit grant** (which returned tokens directly in the URL fragment, exposed to browser history and any script on the page) and the **password grant** (which reintroduces the exact password antipattern OAuth2 was built to kill) are both deprecated. Public clients instead need **PKCE** — the subject of Level 7.

**Prove it:** Draw the authorization-code grant as a sequence diagram with all four roles and every redirect/exchange labeled, including `state` and `scope`. State in three sentences: what problem OAuth2 solves that a password couldn't, why the code exchange is server-to-server, and what confidential-vs-public changes.

---

## Level 7 — PKCE, OIDC, and Doing the Authorization-Code Flow Right

**Capability:** You can implement PKCE for public clients and layer OIDC's real authentication on top of OAuth2's authorization-only foundation.

**Cluster:** The public-client interception gap; PKCE mechanics (`code_verifier`/`code_challenge`); OIDC as an identity layer; the `openid` scope; the `id_token` and its claims; `nonce`; JWKS-based `id_token` validation; the UserInfo endpoint; the access-token-as-identity category error.

**Teaching**

The authorization code from Level 6 travels through the browser (or on mobile, through OS URL-scheme handling) before the server-to-server exchange — and a public client has no `client_secret` to gate that exchange. On mobile specifically, any app can register to handle the same custom URL scheme as your redirect URI; a malicious app could intercept the code and redeem it, since there's no secret check. This is the **authorization code interception attack**, and **PKCE (Proof Key for Code Exchange)** exists specifically to close it.

The mechanics, via the strongbox analogy: before redirecting, the client generates a high-entropy random `code_verifier` (32 random bytes, base64url-encoded) and keeps it locally, never sending it yet. It derives `code_challenge = BASE64URL(SHA256(code_verifier))` and sends *that* — the hash, not the secret — with the initial authorization request. The authorization server records the challenge. At code-exchange time, the client reveals the raw `code_verifier`; the server recomputes the hash and checks it matches the challenge it stored. An attacker who intercepts the code in transit never had the verifier, so the exchange fails for them. Always use the `S256` method — never `plain`, which sends the verifier itself as the challenge and provides zero protection. **PKCE is now recommended for all clients, public and confidential alike**, and OAuth 2.1 makes it required.

Separately: OAuth2's access token answers "may this bearer call the API?" — it says nothing trustworthy about *who* the user is. Treating an access token as proof of identity is a category error: its audience is the resource server, not your app; it may be an opaque string with no readable claims at all; and reading `sub` out of it for login purposes is fragile and wrong. **OpenID Connect (OIDC)** is the thin, purpose-built authentication layer on top of OAuth2 that fixes this gap. Include `openid` in your scope request, and the authorization server (now acting as an OpenID Provider) additionally issues an **`id_token`** — a JWT specifically addressed to *your application* (`aud` = your `client_id`) whose entire job is asserting "this user authenticated, at this time." Its claims include `sub` (the right field to use as your user key), `iss`, `aud`, `exp`, `iat`, `nonce`, and `auth_time`.

The **`nonce`** is generated by your client before the redirect (like the PKCE verifier, but sent in plaintext, not hashed) and echoed inside the `id_token`. Checking it matches prevents an attacker from capturing a legitimate `id_token` from one flow and replaying it into a different session.

Validating an `id_token` follows the same JWT checklist from Level 4, with OIDC-specific additions: fetch the provider's **JWKS** (its published public signing keys) and select by `kid`, verify the signature, check `iss` matches exactly, check `aud` contains *your* `client_id` (not just any recognized provider — an `id_token` minted for a different app registered with the same provider must be rejected), check `exp`, and check `nonce` matches what you stored, then discard the nonce. The **UserInfo endpoint** supplements the (intentionally small) `id_token` with fuller profile claims, called using the access token as the Bearer credential — note the two tokens doing two different jobs even here: access token authorizes the UserInfo call, `id_token` establishes who the user is.

**Prove it:** Specify a PKCE-protected authorization-code + OIDC login end to end — how the verifier/challenge are generated and used, what `openid`/`id_token` add, and the full `id_token` validation checklist. State the exact attack PKCE prevents and why an access token must never be used to identify the user.

---

## Level 8 — Token Lifecycle: Refresh, Rotation, Revocation, and Logout

**Capability:** You can design the full lifecycle after issuance — treating theft, not just expiry, as a first-class design input.

**Cluster:** Short-lived access tokens and blast radius; refresh tokens; refresh-token rotation; reuse detection and token families; JWKS fetch/cache/`kid`/rotation handling; why logout is architecturally hard; layered logout (cookie clear, refresh revocation, RP-initiated/front-channel/back-channel logout).

**Teaching**

Issuing a token is the easy half. A picture worth holding onto: a train conductor issues single-use paper tickets, tearing up the old one the instant you're handed the next — so if a pickpocket steals your just-used ticket, it's already worthless, and if they somehow replay an *old* one, the conductor knows something is wrong and tears up the entire chain of tickets for that journey, kicking out the thief and the legitimate rider together, forcing a fresh start. That's **refresh-token rotation with reuse detection**, the single most important idea in this level.

Access tokens are **bearer tokens** — whoever holds it, wins, with no proof of identity beyond possession. If one leaks (log file, XSS, compromised CDN), the resource server has no way to know it's now in hostile hands, because stateless verification deliberately maintains no per-token state. The only lever is **TTL**: a 15-minute access token that leaks is usable for at most 15 minutes; a 24-hour one is a full day of impersonation. Standard practice keeps access tokens in the minutes range, which then requires a **refresh token** — a longer-lived credential sent only to the token endpoint (never to resource servers, so a smaller exposure surface) used to mint new access tokens without re-prompting the user.

**Rotation** adds one rule: every time a refresh token is redeemed, it's invalidated and a fresh one is issued, and the client must store the new one. This alone limits each token's usefulness window. **Reuse detection** is the payoff: every refresh token belongs to a **token family** (the chain descending from one login). If a token that was already redeemed is presented again, the server can't tell if that's a client bug or an attacker replaying a stolen copy — so it takes the conservative action and **revokes the entire family**, logging out the legitimate user *and* the attacker simultaneously. This turns a silent, potentially months-long compromise into a noisy, contained, detectable event. Concretely: without rotation, a stolen refresh token lets an attacker silently mint access tokens for its entire TTL (days to weeks) with the legitimate user none the wiser; with rotation + reuse detection, the very next legitimate refresh (or the attacker's attempted reuse) blows up the whole family and both parties get logged out. This requires some server-side state — a pure stateless design can't detect reuse, because you need to know whether a given token has already been spent.

For asymmetric (RS256/ES256) tokens, resource servers verify against the issuer's public keys published at a **JWKS** endpoint. Fetch the JWKS once (startup or lazily) and cache it — don't fetch per-request, that's a latency and availability liability. Select the verification key by the `kid` in the token header, never by trying every key. When the issuer rotates keys, it publishes both old and new keys simultaneously (distinguished by `kid`) during a transition window; your resource server should implement **one-refetch-on-unknown-kid**: if a `kid` isn't in your cache, refetch the JWKS once and retry before rejecting.

**Logout is genuinely architecturally hard** because stateless bearer tokens were designed precisely to avoid needing a server consultation on each use — clearing a cookie client-side does nothing to an access token that's already out in the world. Real logout is layered: (1) **clear the client-side session/cookie** — handles the honest case cleanly; (2) **revoke the refresh token** at the authorization server's revocation endpoint — this is the most important server-side action, since it stops all future renewal even if an attacker has a copy; (3) **accept the residual access-token window** — a revoked refresh token doesn't retroactively invalidate already-issued access tokens, which is the strongest argument for keeping their TTL short; some high-security systems add a per-request denylist check for true immediate revocation, at the cost of re-introducing state and latency. In an SSO context there's a fourth layer: **RP-initiated logout** (your app redirects the user to the IdP's end-session endpoint), **front-channel logout** (the IdP bounces the browser through logout URLs/iframes on other apps — simple but fragile, increasingly blocked by browser privacy features), and **back-channel logout** (the IdP POSTs a signed logout token server-to-server to each app's registered endpoint — more reliable, doesn't depend on the browser at all).

**Prove it:** Design the full lifecycle for one system: access-token TTL with rationale, refresh-token rotation with reuse-detection behavior spelled out step by step, JWKS fetch/cache/`kid`/rotation handling, and a logout sequence covering cookie clearing, refresh revocation, and (if SSO) provider logout — including how your design detects and contains a stolen refresh token.

---

## Level 9 — SSO, Federation, and the BFF Pattern

**Capability:** You can architect SSO across multiple apps and providers, compare OIDC federation with SAML, and design the Backend-for-Frontend pattern to keep tokens out of the browser entirely.

**Cluster:** Single sign-on and the IdP session; OIDC federation vs. SAML; session boundaries and cross-domain cookies; logout propagation (front/back-channel, RP-initiated); IdP blast radius; the Backend-for-Frontend (BFF) pattern.

**Teaching**

A theme park with one wristband instead of six separate ride tickets: authenticate once at the gate, and every ride (application) trusts the gate's judgment without re-checking your identity. That's **single sign-on** — a UX goal, not a protocol, achieved mechanically by the identity provider (IdP) maintaining its own long-lived session cookie. When app A redirects the user to the IdP and that IdP-session cookie is already present, the IdP silently re-authenticates and issues a fresh code for app A with no password re-entry. App B does the same later. Under the hood there are at least **three independent session layers to track**: the IdP-level session, each app's own per-app session, and the access/refresh token lifetimes issued to each app — and they can drift out of sync (an app session can outlive the IdP session, or vice versa), which is where most SSO bugs originate.

**OIDC federation** extends the authorization-code + `openid` flow you already know: the IdP issues a signed `id_token` JWT, relying parties validate it via JWKS. **SAML** is the older, XML-based enterprise-standard alternative — the IdP issues a signed XML **assertion** instead of a JWT, functionally analogous to the `id_token`. You'll meet SAML because an enterprise customer's IT department demands it, not by choice for greenfield work; many identity platforms can broker OIDC-on-your-side / SAML-to-the-enterprise transparently.

The genuinely hard parts of SSO: **cross-domain cookies** — the IdP-session cookie needs to travel on the top-level redirect to the IdP domain, which works for real browser navigations but is increasingly hostile to older patterns like hidden-iframe "silent refresh" checks, which third-party-cookie restrictions are actively killing (use explicit top-level redirects for all authentication, never iframes). **Logout propagation** — logging out of one app should ideally end the session everywhere, which needs RP-initiated logout (redirect to the IdP's end-session endpoint) plus back-channel logout (server-to-server, most reliable) and/or front-channel logout (browser-mediated, simpler but fragile) to actually reach every other app. **IdP blast radius** — because every app trusts the same IdP, a compromised IdP (stolen signing key, compromised admin console) is catastrophic across the entire federation; mitigate with a reputable managed IdP, scheduled key rotation via JWKS, anomaly monitoring, and step-up auth on high-privilege operations.

The **Backend-for-Frontend (BFF) pattern** answers a question sharpened across Levels 3, 5, and 8: current best-practice guidance increasingly says keeping OAuth tokens in *any* JavaScript-reachable browser storage is unacceptable for sensitive apps, full stop — not just localStorage, the whole idea of the browser holding a token at all. The BFF is a server-side component you control, sitting between the browser and the OAuth resource servers. It performs the entire OAuth/PKCE flow itself, stores the access token, refresh token, and `id_token` in a server-side session, and hands the browser back only a single, opaque, `HttpOnly`, `SameSite` session cookie — no token, ever. Every API call from the browser goes to the BFF, which looks up the session, attaches `Authorization: Bearer <token>` server-side, and proxies the call; token refresh happens transparently behind the BFF, invisible to the browser.

What this removes: an XSS payload running in the browser can no longer exfiltrate long-lived credentials for offline reuse — there's simply nothing to steal, since the tokens never crossed into the browser. What it does *not* remove: an XSS or CSRF attack can still ride the active session cookie to trigger requests *through* the BFF while the tab is open — so CSRF defense (synchronizer tokens or double-submit cookies) on every mutating BFF route is still mandatory, and `SameSite` alone isn't sufficient. The BFF's cost is a real extra server tier that must be deployed, scaled (with a shared session store like Redis if you run multiple instances), and maintained — and the cardinal rule with teeth is: **the BFF must never return a token to the browser in any response, ever**, for any reason of "convenience." That one exception defeats the entire pattern.

**Prove it:** Architect SSO for a suite of three apps behind one identity provider, then redesign the browser-facing one as a BFF. Produce a diagram and rationale covering where tokens live in each design, how login/logout propagate, cross-domain cookie considerations, and the specific XSS exposure the BFF removes.

---

## Level 10 — Identity Architecture: Build-vs-Buy, Standards Judgment, and Defense in Depth

**Capability:** You treat identity as long-lived infrastructure — making the build-vs-buy call on real criteria, applying standards with judgment (including knowing when and how to deviate on purpose), and layering defenses so no single control is trusted to hold alone.

**Cluster:** Build-vs-buy criteria (compliance, scale, team expertise, cost/lock-in, risk appetite, integration risk); what a managed IdP buys you vs. self-hosting; standards judgment and intentional deviation; the non-negotiables; defense-in-depth layers (MFA/step-up, sender-constrained tokens, device binding/anomaly detection, least privilege/short TTLs, key rotation, audit logging).

**Teaching**

Renting space in a professionally-built, audited bank vault vs. building and permanently maintaining your own: neither is obviously right, and the answer depends on how much you're protecting, what your team is actually good at, and what regulations bind you. **Build-vs-buy for identity is a risk-allocation question, not a cost question.** When you build, you retain all the risk; when you buy, you transfer some of it (protocol correctness, key management, MFA, compliance certs) while accepting new risk (vendor lock-in, integration dependency). Real criteria, not preference: **compliance requirements** (SOC 2/HIPAA/PCI-DSS certifications a managed IdP already holds vs. the cost of self-certifying), **scale and reliability** (a managed IdP has already survived traffic spikes and DDoS you haven't imagined), **team expertise and attention budget** (identity is a deep specialty — OAuth2, OIDC, crypto, MFA, federation — and most product teams shouldn't spend their attention there), **cost structure and lock-in** (managed IdPs are extremely sticky — migrating away means re-linking social logins and possibly can't export bcrypt hashes cleanly), and **risk appetite** (some orgs — government, critical infrastructure — simply cannot put credentials in third-party cloud, full stop). The single most commonly missed criterion: **the integration risk is yours regardless of what you choose.** Buying the best vault on the market doesn't help if your own application leaves the vault door open — where tokens flow, how they're stored, how logout actually terminates sessions is entirely your threat model to own.

A managed IdP buys you a lot out of the box — vetted OAuth2/OIDC, MFA, social login, key rotation, anomaly detection, compliance certs — at the cost of money at scale, lock-in, and reduced protocol-level customization. Self-hosting gives full control and no per-user fee, at the cost of owning a high-stakes security surface forever: every CVE, every crypto configuration choice, every upgrade is now your on-call responsibility. A common and often sensible middle ground: **use a managed IdP for the core authentication flows, and build your own authorization layer** (fine-grained permissions, resource ownership) on top — keeping the highest-stakes crypto off your plate while retaining control of the policy logic that varies most by product.

**Standards judgment** at this level means knowing the best-current-practice guidance (OAuth2 Security BCP, OAuth2 for Browser-Based Apps) well enough to internalize the *reasoning* behind each rule — not memorize the rule. Why is implicit deprecated? Because fragment-embedded tokens are exposed to browser history and injected scripts. Why is PKCE required for public clients? Because the code alone isn't sufficient interception protection. Real requirements sometimes legitimately push you off the standard path — an embedded device with no browser uses the device-authorization grant instead of a redirect flow; an enterprise customer may require SAML even though you'd prefer OIDC. The discipline is to **deviate on purpose, document why, name the threat-model delta, and compensate for it explicitly** — "we skipped PKCE because it felt like extra complexity" is an accidental, unexamined gap; "we evaluated PKCE and added it anyway for defense in depth despite being a confidential client" is a deliberate decision. Three non-negotiables admit *zero* deviation, ever: never roll your own crypto primitives, never hand-implement JWT validation from scratch, never invent your own password hashing scheme (bcrypt/scrypt/Argon2id — that's the list).

**Defense in depth** means no single layer is ever trusted to be perfect — each layer assumes the others might fail:
- **MFA and step-up authentication** — a second factor (TOTP, push, hardware key) raises the cost of impersonation past a single phished/reused password; step-up requires *re*-verification at the moment of a high-value action (changing email, admin access) rather than trusting a stale login-time assurance level forever.
- **Sender-constrained tokens** (DPoP, mTLS) — turn the bearer-token weakness ("possession = access") into proof-of-possession: the client must demonstrate it holds a private key bound to the token at issuance, so a stolen token value alone is useless to a thief.
- **Device binding and anomaly detection** — device binding (passkeys/FIDO2/WebAuthn) ties a credential to hardware that's much harder to exfiltrate than a password; anomaly detection is the detective backstop, watching for behavior that doesn't fit a baseline (impossible-travel logins, token replay from two IPs) to shorten the gap between breach and discovery, since it can't prevent one.
- **Least-privilege scopes and short TTLs** — the OAuth2-native implementation of least privilege: request only the narrow scope needed, and keep access tokens minutes-long so a stolen one is only briefly useful. Broad scopes and long TTLs are, in the guide's own words, "the identity equivalent of leaving your keys in the car."
- **Disciplined secret and key management with rotation** — keys must never live in source code, must support rotation without downtime (multiple active keys via JWKS during a transition window), and rotation must happen on a *schedule*, not only in a panic after a suspected leak. "Build the boring."
- **Audit logging** — immutable logs of auth events, token issuance, MFA challenges, and admin actions are what make incident response possible at all; without this layer, you're blind when something goes wrong.

The master-level move, closing the loop back to Level 1: walk back up the ladder deliberately for any system you own or inherit. Where does it authenticate? How does it keep that alive? Where do tokens live, and what does that expose? Is JWT validation complete? Is the stateful/stateless choice deliberate with a named revocation story? Is delegated authorization done via a standard grant with `state` and exact redirect-URI matching? Is PKCE present for every public client, and is the `id_token` — not the access token — used for identity? Are tokens short-lived with real rotation, and is logout actually real? Is SSO standard, and is a BFF protecting browser token exposure? And finally: is build-vs-buy explicit and justified, are the defense-in-depth layers named and motivated, and are any deviations from standards intentional rather than accidental? The mark of mastery isn't memorized answers — it's knowing exactly which questions to ask, in order, and recognizing when an answer is simply missing.

**Prove it:** Write a one-page identity-architecture decision memo: make and justify a build-vs-buy call against explicit criteria, list the defense-in-depth layers you'd require and what each defends, and name two places a real requirement might justify deviating from standard guidance — and how you'd de-risk doing so.

---

## Glossary

- **Access token**: A short-lived credential presented to a resource server proving authorization was granted. Bearer semantics — possession equals use. Says nothing by itself about who the user is.
- **Algorithm confusion**: Tricking a server expecting RS256 into verifying with HS256 using its own public key as the HMAC secret, producing a forgeable signature. Closed by pinning the expected algorithm server-side.
- **alg:none attack**: Exploiting naive libraries that honor `"alg":"none"` and skip signature verification entirely. Fix: never accept it; pin expected algorithms.
- **Anomaly detection**: Flagging auth/token-use patterns that deviate from baseline (impossible travel, failed-login bursts) as a compensating, detective control.
- **Assertion (SAML)**: The signed XML document a SAML IdP issues as proof of identity — SAML's rough equivalent of an OIDC `id_token`.
- **Authentication**: Verifying who someone is. Distinct from authorization.
- **Authorization**: Determining what an authenticated identity may do.
- **Authorization code**: A short-lived, single-use code the authorization server returns via redirect, exchanged server-to-server for tokens.
- **Authorization-code grant**: The recommended OAuth2 flow for web (and, with PKCE, public) clients: redirect → consent → code → server-side exchange.
- **Authorization server**: Authenticates the resource owner, gets consent, issues tokens (e.g., Google's auth infrastructure).
- **aud (audience claim)**: Who a token is intended for; must be checked to reject tokens meant for a different service/app.
- **Back-channel logout**: IdP-to-RP server-to-server logout notification, independent of the browser — more reliable than front-channel.
- **Backend-for-Frontend (BFF)**: A server-side component holding OAuth tokens on the browser's behalf; the browser gets only an opaque HttpOnly session cookie.
- **Base64url**: URL-safe variant of base64 encoding (not encryption) used for JWT segments.
- **Bearer token**: A token usable by whoever holds it, with no further proof required.
- **Best current practice (BCP)**: IETF documents distilling security consensus, e.g. the OAuth 2.0 Security BCP and OAuth2 for Browser-Based Apps.
- **Blast radius**: The scope of damage if a control or credential is compromised.
- **Build-vs-buy**: The decision to implement identity yourself vs. delegate to a managed provider — a risk-allocation call, not just a cost one.
- **Claims**: Key-value assertions inside a JWT payload — signed, not secret.
- **Client (OAuth2)**: The application requesting access on the resource owner's behalf (confidential or public).
- **code_challenge / code_verifier**: PKCE's hashed commitment and its secret preimage, binding the token exchange to whoever started the flow.
- **Confidential client**: A client that can securely hold a secret (typically server-side).
- **Consent**: The user's explicit approval of requested scopes.
- **Content Security Policy (CSP)**: A header limiting which script/resource sources a page may load, reducing XSS's exfiltration channels.
- **Cookie / Set-Cookie**: The mechanism by which the server stores small data in the browser that's auto-resent on matching requests.
- **Credential**: A one-time secret proving identity at login (classically a password).
- **Cross-domain cookie**: A cookie shared across origins; increasingly restricted by browsers, reshaping legacy SSO patterns.
- **CSRF (Cross-site request forgery)**: Tricking a browser into sending an authenticated request via auto-attached cookies, without ever reading them.
- **CSRF token**: A server-validated secret embedded in requests that a cross-origin attacker cannot forge.
- **Defense in depth**: Layering independent controls so no single failure is catastrophic.
- **Delegated authorization**: Granting a client limited, scoped access without sharing the owner's credentials — OAuth2's core model.
- **Denylist (token)**: A revoked-token-ID store checked per request; restores revocability to JWTs at the cost of a lookup.
- **Device binding**: Tying a credential to specific hardware (passkeys/FIDO2) so a stolen value alone is unusable.
- **Domain / Path (cookie attributes)**: Scope a cookie to a domain-and-subdomains or a URL-path prefix, respectively.
- **DPoP**: An application-layer sender-constraining mechanism binding an access token to a client-held key pair via a per-request signed proof.
- **ES256 / RS256 / HS256**: Asymmetric (EC), asymmetric (RSA), and symmetric (HMAC) JWT signing algorithms, respectively.
- **exp / nbf / iat (claims)**: Expiration, not-before, and issued-at timestamps in a JWT.
- **Exfiltration**: Stealing and transmitting data (often a token) out of the victim's browser.
- **Front-channel logout**: Browser-mediated (iframe/redirect) propagation of logout to other apps — simpler but less reliable than back-channel.
- **Horizontal scaling**: Running multiple service instances; complicates stateful sessions (need shared storage), trivial for stateless tokens.
- **HttpOnly**: A cookie attribute hiding it from JavaScript — the primary defense against cookie theft via XSS.
- **id_token**: An OIDC JWT proving authentication, addressed to the client app; never sent to APIs as an access credential.
- **Identity provider (IdP)**: The system authenticating users and asserting identity to relying parties.
- **Idle / absolute timeout**: Session-expiry policies based on inactivity vs. maximum wall-clock lifetime.
- **Implicit grant**: A deprecated flow returning tokens directly in the URL fragment — exposed to history/referrer/scripts.
- **iss (issuer claim)**: Who issued a token; must be checked against the expected issuer exactly.
- **JWT (JSON Web Token)**: A compact signed (not encrypted) header.payload.signature token format.
- **JWKS (JSON Web Key Set)**: A published document of an issuer's public signing keys, enabling per-`kid` verification and key rotation.
- **kid (key ID)**: A header hint identifying which JWKS key signed a token.
- **Key rotation**: Periodically replacing signing keys; requires supporting multiple active keys during the transition.
- **Least privilege**: Granting only the minimum necessary permission/scope/TTL.
- **localStorage**: Browser key-value storage fully readable by any same-origin JavaScript — fatally exposed to XSS, immune to CSRF.
- **Login / Logout**: Presenting credentials to receive ongoing proof; and the (harder-than-it-looks) act of destroying that proof everywhere it lives.
- **Max-Age**: Cookie lifetime attribute in seconds; `0` deletes immediately.
- **MFA**: Requiring more than one independent proof-of-identity factor.
- **mTLS**: Transport-layer sender-constraining via mutual certificate authentication.
- **nonce**: A random OIDC value echoed in the `id_token` to prevent replay across sessions.
- **OAuth2**: A delegated-authorization framework (RFC 6749); does not itself define authentication.
- **OpenID Connect (OIDC)**: The identity layer on OAuth2, adding `id_token`, UserInfo, and `openid` scope.
- **Opaque token**: A meaningless-by-itself identifier requiring a server-side lookup (session IDs, reference tokens).
- **Origin**: Scheme+host+port; the browser's core security boundary.
- **Password grant**: A deprecated grant collecting the user's password directly, reintroducing the antipattern OAuth2 was built to remove.
- **Password hashing**: A slow, salted one-way transform (bcrypt/scrypt/Argon2) so stored values can't be reversed even if leaked.
- **PKCE**: An OAuth2 extension binding the code exchange to whoever started the flow via a hash-commit/reveal pattern; now recommended for all clients.
- **Proof of possession**: Demonstrating you hold a cryptographically bound secret, not merely presenting a value.
- **Public client**: A client (SPA, native app) that cannot securely hold a secret — must use PKCE.
- **Redirect URI**: The pre-registered exact URL the authorization server sends the user back to.
- **Refresh token**: A longer-lived credential used only at the token endpoint to mint new access tokens.
- **Refresh-token rotation**: Invalidating a refresh token on use and issuing a new one, limiting each token's usable window.
- **Relying party**: An app delegating authentication to an IdP.
- **Resource owner / Resource server**: The user granting access; the API enforcing and serving protected data.
- **Reuse detection**: Flagging replay of an already-redeemed refresh token as a theft signal, triggering family-wide revocation.
- **Revocation**: Invalidating a credential before natural expiry.
- **RP-initiated logout**: A relying party redirecting the user to the IdP's end-session endpoint.
- **SAML**: An XML-based enterprise federation standard predating OIDC, using signed assertions.
- **SameSite**: A cookie attribute (`Strict`/`Lax`/`None`) controlling cross-site sending — the primary browser-native CSRF mitigation.
- **Scope**: A string naming a specific requested permission.
- **Secure (cookie attribute)**: Restricts a cookie to HTTPS transport.
- **Self-contained token**: A token (JWT) carrying everything needed to validate it without an external lookup.
- **Sender-constrained token**: A token cryptographically bound to its holder's key, defeating pure bearer-token theft.
- **Server-side session**: Server-held state keyed by an opaque client-held ID.
- **Session fixation**: Pre-planting a known session ID that gets "upgraded" to authenticated at login; fixed by regenerating the ID on login.
- **Session ID**: The random, unguessable key into the session store.
- **Signed vs encrypted**: Signed = tamper-evident and readable by anyone with the token; encrypted = unreadable without a decryption key. Standard JWTs are signed-only.
- **Single logout (SLO)**: Propagating logout across all relying parties sharing an IdP session.
- **Single sign-on (SSO)**: Authenticating once and being recognized across many relying parties.
- **state parameter**: A random value round-tripped through the OAuth2 redirect to prevent CSRF on the callback.
- **Stateful / Stateless**: Requiring server-side lookup state per request vs. each request being self-sufficient.
- **Step-up authentication**: Requiring stronger re-verification at the moment of a high-risk action.
- **sub (subject claim)**: The stable identifier a token is about.
- **Symmetric vs asymmetric signing**: One shared secret vs. a private-signs/public-verifies key pair.
- **Threat model**: A structured mapping of adversaries, assets, and attack paths driving control selection.
- **Token**: Broadly, any credential representing an identity/permission assertion — opaque or self-contained.
- **Token endpoint**: The authorization server's HTTPS endpoint for code exchange, refresh, and revocation.
- **Token family**: The lineage of refresh tokens descended from one login, revoked together on reuse detection.
- **TTL**: How long a credential remains valid — the primary lever for bounding damage from theft.
- **UserInfo endpoint**: An OIDC endpoint returning supplemental profile claims, called with the access token.
