Web Auth. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/high-level-lesson.md)
5. [Authn Vs Authz](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L01-authn-vs-authz.md)
6. [Sessions And Cookies](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L02-sessions-and-cookies.md)
7. [Threat Model Xss Csrf](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L03-threat-model-xss-csrf.md)
8. [Jwt Anatomy And Verification](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L04-jwt-anatomy-and-verification.md)
9. [Sessions Vs Jwt Strategy](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L05-sessions-vs-jwt-strategy.md)
10. [Oauth2 Roles And Grants](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L06-oauth2-roles-and-grants.md)
11. [Pkce And Oidc](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L07-pkce-and-oidc.md)
12. [Token Lifecycle And Logout](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L08-token-lifecycle-and-logout.md)
13. [Sso Federation Bff](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L09-sso-federation-bff.md)
14. [Identity Architecture Build Vs Buy](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/lessons/L10-identity-architecture-build-vs-buy.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/web-auth/dictionary.md)


Part 1. Index.

Web Auth & Identity, OAuth2/OIDC, Sessions & JWT.
Authentication done right: sessions, tokens, OAuth2/OIDC, and the threat model, climbing from a working login form to architecting identity, where the easy path is the secure path and you never roll your own crypto.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the two questions: authentication vs authorization
L02: sessions and cookies: keeping someone logged in
L03: the threat model: xss, csrf, and where credentials live
L04: jwt: what a signed token actually is
L05: sessions vs jwt: choosing a server side auth strategy
L06: oauth2 roles, grants, and why "login with google" exists
L07: pkce, oidc, and doing the authorization code flow right
L08: token lifecycle: refresh, rotation, revocation, and logout
L09: sso, federation, and the bff pattern
L10: identity architecture: build vs buy, standards judgment, and defense in depth


Part 2. Rubric.

Web Auth & Identity, OAuth2/OIDC, Sessions & JWT: 1, 10 Self Assessment Rubric.

Authentication is the part of an app where a small mistake quietly becomes a breach. The hardest thing about it is that insecure code usually works, login succeeds, the demo passes, the bug only surfaces when someone hostile shows up. This rubric maps the climb from "I can make a login form work" to "I can architect identity for an organization and explain every tradeoff." Rate yourself on what you can do reliably and securely under real conditions and adversarial pressure, not on what you have read about once. The guiding principle throughout: make the easy thing the secure thing, lean on vetted protocols and libraries, and never roll your own crypto.


Part 3. Concepts.

Web Auth & Identity, OAuth2/OIDC, Sessions & JWT: The Route Up.

Authentication is where almost every app stores its most dangerous code: the bug that lets a stranger become you. The trouble is that insecure auth looks identical to secure auth from the happy path, both let the right user in. This ladder climbs from the foundational distinction (who you are vs what you may do) through sessions, the browser threat model, JWTs, OAuth2/OIDC, the full token lifecycle, SSO, the BFF pattern, and finally the architect's judgment about build vs buy and defense in depth. Each rung leans on the one below it. Build the handle at each step before climbing, auth is a domain where understanding by doing is the only kind that survives an attacker. Throughout, hold one rule sacred: make the easy thing the secure thing, lean on vetted protocols and libraries, and never roll your own crypto.
Beginner The Two Questions: Authentication vs Authorization.

Cluster: The bedrock distinction, and why HTTP forces you to prove identity over and over.

Authentication answers "who are you?" and authorization answers "what are you allowed to do?", they are different questions answered by different machinery, and conflating them is the original sin of auth code. HTTP is stateless: each request arrives with no memory of the last, so the server cannot simply "remember" that you logged in a moment ago. Every request must carry proof of identity, and the whole field of web auth is essentially the study of what that proof is (a cookie, a token), how it is created (login), how it is verified, and how it is destroyed (logout). Underneath sits the credential problem: passwords must never be stored in plaintext. They are run through a slow, salted, purpose built password hashing algorithm so that even a stolen database does not hand attackers the passwords, and login is the act of hashing the typed password and comparing it to the stored hash.

The mental model to lock in early is the difference between a credential (a long lived secret like a password that proves identity from scratch), a session (server side state saying "this browser already proved who it is"), and a token (a self contained or referenceable artifact a client presents to be trusted). Beginners blur these three constantly. Getting them crisp now is what makes every later rung legible: sessions, JWTs, and OAuth tokens are all just different answers to "how does request number two know that request number one logged in?"

Handle: Write a one page glossary in your own words defining authentication, authorization, credential, session, token, and password hashing, and for each, give one concrete sentence of "what breaks if you get this wrong." Then sketch the request/response of a single login: what the browser sends, what the server checks, and what comes back.
Beginner Sessions and Cookies: Keeping Someone Logged In.

Cluster: The classic server side session and the cookie security attributes that protect it.

The oldest and still most robust web auth pattern is the server side session. On successful login the server generates a large random opaque session ID, stores the user's session state in a server side store keyed by that ID, and sends the ID to the browser in a header. The browser then attaches that cookie to every subsequent request to the site automatically, and the server looks up the session to know who is calling. The cookie holds no secrets itself, just an unguessable pointer, which is exactly why it is hard to abuse if the attributes are set correctly. Those attributes are the whole game: HttpOnly hides the cookie from JavaScript, Secure restricts it to HTTPS, SameSite controls whether it rides along on cross site requests, and Path/Domain/expiry scope it in time and space.

The cookie carries only an unguessable pointer, the session state itself never leaves the server.

Two subtleties separate a working session from a safe one. First, session fixation: if an attacker can set or predict a victim's session ID before they log in, they can ride the authenticated session afterward, so you must regenerate (rotate) the session ID at the moment of login and at privilege changes. Second, session lifetime: a session cookie dies when the browser closes, while a persistent cookie has an explicit expiry, and you need to decide idle timeout vs absolute timeout policy deliberately. Get this rung right and you already have a secure auth system for a huge class of apps, everything above this is about scale, third parties, and stateless tokens.

Handle: Implement (or fully specify) a login that creates a server side session, sets a cookie with HttpOnly, Secure, and an explicit SameSite value, and regenerates the session ID on login. Write a short table: each cookie attribute, what attack or problem it addresses, and what you chose for it and why.
Novice The Threat Model: XSS, CSRF, and Where Credentials Live.

Cluster: The two dominant browser attacks and the storage tradeoff they force.

You cannot make good auth decisions without a threat model, and in the browser two attacks dominate. Cross site scripting (XSS) is attacker JavaScript running inside your origin, if it runs, it can read anything your JavaScript can read, including tokens in localStorage and any non HttpOnly cookie. Cross site request forgery (CSRF) is a malicious site causing the victim's browser to make an authenticated request to your site by exploiting the fact that browsers attach cookies automatically, the attacker never reads the cookie, they just trigger its use. These two attacks pull in opposite directions, which is why token storage is a genuine tradeoff rather than a settled best practice.

The crux: an HttpOnly cookie is invisible to JavaScript, so XSS cannot steal it, but it is sent automatically, so it is exposed to CSRF (mitigated by SameSite and anti CSRF tokens). Storing a token in localStorage is the mirror image: it is never sent automatically so CSRF is moot, but any XSS reads it instantly and exfiltrates it. "Just put the JWT in localStorage", the most common SPA default, quietly trades a hard to exploit attack (CSRF, well mitigated by modern defaults) for a catastrophic one (token theft via XSS). Understanding this tradeoff is what later motivates the BFF pattern. Defense in depth matters too: a Content Security Policy reduces XSS reach, and input/output handling reduces injection in the first place.

Neither storage location is safe by default, each one trades away the other attack.

Handle: Produce a one page threat model comparison: a two column table of "token in HttpOnly cookie" vs "token in localStorage," with rows for XSS exposure, CSRF exposure, the mitigation each needs, and the failure mode if that mitigation is absent. End with your default recommendation and the one condition that would change it.
Novice JWT: What a Signed Token Actually Is.

Cluster: The anatomy of a JWT and how to verify one without getting owned.

A JSON Web Token is three base64url encoded parts joined by dots: a header (which says how it is signed), a payload of claims (sub, exp, iss, aud, and your own data), and a signature. The single most important fact about a JWT is that it is signed, not encrypted, anyone can decode and read the payload, so a JWT is never a place for secrets. Signing means the issuer can prove the token was minted by them and not tampered with: with a symmetric algorithm (HS256) the same shared secret signs and verifies; with an asymmetric algorithm (RS256/ES256) a private key signs and a widely distributable public key verifies, which is what makes JWTs work across services and identity providers.

Verifying a JWT correctly is a checklist, and skipping any step is a vulnerability. You verify the signature against the correct key, but first you must pin the expected algorithm, the infamous attack and the RS256 verified as HS256 algorithm confusion attack both come from trusting the token's own header about how to verify it. Then you validate exp (not expired) and nbf (not used before its time), and crucially iss (issued by who you expect) and aud (intended for you, not some other service). This is precisely the kind of code you do not write by hand: a vetted JWT library bakes the safe defaults in. Your job is to know what it is doing and to configure it strictly.

Handle: Decode a real JWT by hand into its three parts and label every claim. Then write the verification checklist as ordered steps, expected algorithm, key, signature, exp/nbf, iss, aud, and beside each, the attack that step prevents. Note explicitly which library you would use rather than implementing the crypto yourself.
Intermediate Sessions vs JWT: Choosing a Server Side Auth Strategy.

Cluster: The stateful vs stateless tradeoff and the middle grounds between them.

This is the decision developers argue about most and understand least. Server side sessions are stateful: identity lives on the server, the client holds only an opaque pointer, and revoking access is as simple as deleting a row, but every server that handles a request needs access to the shared session store, which becomes a coordination point as you scale horizontally. Self contained JWTs are stateless: the token carries the claims and any service can verify it with the right key and no lookup, which is wonderful for microservices and third party APIs, but that same self containment means you cannot easily revoke a token before it expires, because no central authority is consulted on each use. The slogan "JWTs don't scale the revocation problem away, they relocate it" captures the trap.

The mature view is that this is rarely binary. The dominant real world pattern is short lived access tokens (minutes) plus longer lived refresh tokens, so a leaked access token expires quickly while the refresh token, held more carefully and revocable, controls long term access. Other middle grounds include a token denylist checked on sensitive operations, a hybrid where a stateless token references a lightweight server record, and simply using shared/sticky session stores when statefulness is acceptable. The right answer depends on the system: a single monolith with a database is often best served by plain sessions, while a fleet of services or a public API leans toward tokens. Choosing well means naming the failure mode you are accepting.

Handle: Write a decision memo that picks an auth strategy for three concrete systems, a server rendered monolith, a microservices backend, and a mobile app hitting a shared API, and for each, state the choice, the revocation story, the scaling story, and the one risk you are knowingly taking on.
Intermediate OAuth2 Roles, Grants, and Why "Login with Google" Exists.

Cluster: Delegated authorization, the four roles, and the authorization code grant.

OAuth2 is not a login system, it is a delegated authorization framework, and internalizing that prevents a year of confusion. Its reason to exist is the password antipattern: in the old world, to let App A read your data in Service B, you would hand App A your Service B password. OAuth2 replaces that with scoped, revocable, password free delegation. It defines four roles: the resource owner (you, the user), the client (the app wanting access), the authorization server (which authenticates the user and issues tokens), and the resource server (the API holding the protected data). The flow that ties them together for web apps is the authorization code grant: the client redirects the browser to the authorization server, the user authenticates and consents, the authorization server redirects back to the client's registered redirect URI carrying a short lived authorization code, and the client exchanges that code at the token endpoint for an access token.

The code passes through the browser, but it is only ever redeemed for a token server to server.

Several supporting concepts make this safe and legible. Scopes bound what the access token can do, so the client requests only what it needs (least privilege). The state parameter is a client generated random value echoed through the redirect to defend against CSRF on the callback. The distinction between confidential clients (a server that can keep a secret) and public clients (a SPA or mobile app that cannot) shapes everything above it, and explains why the once common implicit grant and resource owner password grant are now discouraged in favor of authorization code with PKCE. This rung is the conceptual spine; the next makes it bulletproof.

Handle: Draw the authorization code grant as a sequence diagram with all four roles and every redirect/exchange labeled, including where state and scope appear. Beside it, write three sentences: what problem OAuth2 solves that a password could not, why the code is exchanged server to server rather than returned directly, and what a confidential vs public client changes.
Advanced PKCE, OIDC, and Doing the Authorization Code Flow Right.

Cluster: Closing the public client gap with PKCE, and adding real authentication with OIDC.

The authorization code grant has a weak point for public clients: the authorization code travels back through the browser (and on mobile, through OS URL handling), where a malicious app could intercept it and redeem it. PKCE (Proof Key for Code Exchange) closes this. The client generates a random code verifier, hashes it into a code challenge sent on the initial authorization request, and then presents the original code verifier when exchanging the code, so a stolen code is useless without the verifier that never left the legitimate client. PKCE is now recommended for all clients, public and confidential alike, and is the centerpiece of current best current practice guidance for browser and native apps.

OAuth2 only gets you authorization, an access token says "this bearer may call the API," not "this is Alice." OpenID Connect (OIDC) is the thin authentication layer on top: request the openid scope and the authorization server additionally returns an id token, a JWT whose claims (sub, iss, aud, nonce, iat, exp) assert who logged in and when. You validate the id token like any JWT, signature via the provider's published JWKS, plus iss, aud, and the nonce you sent, and you may call the UserInfo endpoint for additional profile claims. The category error to avoid is treating an access token as proof of identity: it is meant for an API, may be opaque, and was never designed to tell your app who the user is. That is the id token's job.

Handle: Specify a PKCE protected authorization code + OIDC login end to end: how code verifier/code challenge are generated and used, what openid and the id token add, and the full id token validation steps (JWKS signature, iss, aud, nonce). State the exact attack PKCE prevents and why an access token must not be used to identify the user.
Advanced Token Lifecycle: Refresh, Rotation, Revocation, and Logout.

Cluster: Managing tokens after issuance, and treating theft, not just expiry, as the design driver.

Issuing a token is the easy half; the lifecycle is where security is won or lost. Access tokens should be short lived so a leaked one expires fast, which means a refresh token does the long term work of minting new access tokens without re prompting the user. The critical refinement is refresh token rotation with reuse detection: every time a refresh token is redeemed, it is invalidated and a new one issued, and if an already used refresh token is ever presented again, that is the signature of theft, the server then revokes the entire token family, locking out both the attacker and the victim's stolen copy. This turns a silent compromise into a detectable, contained event.

A refresh token presented a second time is not a lookup miss, it is the signature of theft.

Alongside this, asymmetric tokens require fetching the issuer's signing keys from a JWKS endpoint, selecting by kid, caching them, and handling key rotation gracefully so verification does not break when the provider rolls keys.

Logout is genuinely hard precisely because stateless tokens were designed not to need a server consultation. Real logout is a layered operation: clear the session/cookie on your side, revoke the refresh token at the authorization server so it cannot mint more access tokens, and accept that an already issued short lived access token may remain valid until it expires (which is the argument for keeping it short). In an SSO world there is more: OIDC RP initiated logout ends the session at the identity provider, and front channel/back channel logout propagate a single logout across the other apps sharing that identity session. Designing this means asking "what happens when a token is stolen?" as seriously as "what happens when it expires?"

Handle: Design the full lifecycle for one system: access token TTL with rationale, refresh token rotation with reuse detection behavior described step by step, JWKS fetch/cache/kid/rotation handling, and a logout sequence that covers cookie clearing, refresh token revocation, and (if SSO) provider logout. Include the "stolen refresh token" scenario and how your design detects and contains it.
Expert SSO, Federation, and the BFF Pattern.

Cluster: Identity across many apps and providers, and keeping tokens out of the browser entirely.

Single sign on lets a user authenticate once and access many applications, which means designing identity across trust boundaries rather than within one app. OIDC federation is the modern approach, apps (relying parties) delegate authentication to a shared identity provider and receive id tokens, while SAML remains widespread in enterprise contexts and solves the same problem with XML assertions instead of JWTs. The hard parts are the boundaries: how a session at the IdP relates to sessions at each app, how cookies behave across different domains, how logout propagates, and how much damage a single compromised IdP can do (the blast radius of central identity is large, which is the price of its convenience).

For browser apps specifically, current security guidance increasingly steers away from holding OAuth tokens in JavaScript reachable storage at all, because of the XSS exposure established back at rung three. The Backend for Frontend (BFF) pattern is the answer: a server side component owned by the same team holds the OAuth tokens, exchanges and refreshes them, and exposes the API to the browser behind a plain same site HttpOnly session cookie. The browser never sees a token; XSS has nothing to exfiltrate; and the well understood cookie session machinery (with SameSite and CSRF defenses) does the front end work it has always done well. The cost is an extra server tier and the need to handle the cookie and CSRF concerns deliberately, a tradeoff that is increasingly judged worth it, especially as third party cookie deprecation reshapes what cross domain patterns even work.

Handle: Architect SSO for a suite of three apps behind one identity provider, then redesign the browser facing one as a BFF. Produce a diagram and a written rationale covering: where tokens live in each design, how login and logout propagate across the apps, the cross domain cookie considerations, and the specific XSS exposure the BFF removes versus the storage in JS approach.
Master Identity Architecture: Build vs Buy, Standards Judgment, and Defense in Depth.

Cluster: Treating identity as a platform, choosing wisely, and layering defenses.

At the top of the ladder, identity stops being a feature and becomes infrastructure with org wide consequences. The first architect level call is build vs buy: a managed identity provider buys you vetted protocol implementations, MFA, compliance posture, and someone else's on call, at the cost of money, lock in, and surrendering some control; self hosting keeps control and customization at the cost of owning a high stakes security surface forever. The decision turns on compliance requirements, scale, team expertise, and risk appetite, not on preference, and even when you buy, you remain responsible for integrating it without quietly inheriting a weaker threat model than you intended. The master move is to know the standards landscape (OAuth2, OIDC, and the relevant security best current practice guidance) well enough both to apply it and to recognize when a real requirement pushes you off the standard path on purpose.

Defense in depth is the posture that distinguishes mature identity systems. Layers compound: multi factor authentication and step up auth for sensitive actions; sender constrained tokens (DPoP or mTLS, at least conceptually) so a stolen bearer token is useless to the thief; device binding and anomaly detection; least privilege scopes and short token lifetimes everywhere; and disciplined secret and key management with rotation so a single leaked key is recoverable. No single layer is trusted to be perfect, because none is. The throughline of the entire guide lands here as a non negotiable: make the secure path the easy path so engineers fall into safety by default, lean on standardized protocols and audited libraries, and never, at any rung, substitute homemade cryptography for the vetted kind. (Verify current provider endpoints, library behavior, and best current practice details against their documentation before implementing; this landscape shifts.)

Handle: Write a one page identity architecture decision memo for a hypothetical org: make and justify a build vs buy call against explicit criteria, list the defense in depth layers you would require (MFA/step up, token constraints, scopes/TTLs, key/secret rotation, monitoring) and what each defends, and name two places where a real requirement might justify deviating from standard guidance, and how you would de risk doing so.


Part 4. High Level Lesson.

Web Auth & Identity, OAuth2/OIDC, Sessions & JWT: The Route Up.

Authentication is where almost every app stores its most dangerous code: the bug that lets a stranger become you. Insecure auth looks identical to secure auth on the happy path, the login succeeds either way, which is exactly why it's so easy to get wrong quietly. This is a standalone, ten level mini course covering the entire arc: the foundational distinction (who you are vs. what you may do), sessions and cookies, the browser threat model (XSS/CSRF), JWTs, the sessions vs JWT strategy debate, OAuth2, PKCE/OIDC, the full token lifecycle, SSO/federation/BFF, and finally the architect's judgment call of build vs buy and defense in depth. By the end you'll be able to design, implement, and defend a real identity system, and explain every tradeoff you made.

Each level leans on the one below it, the sequence matters. One rule holds at every level: make the easy thing the secure thing, lean on vetted protocols and libraries, and never roll your own crypto.

How to use this lesson: Read it top to bottom once, it's built to be taught aloud and discussed. After each level, try explaining the "Teaching" section back in your own words before moving on; that's the actual test of whether it landed. Use the Glossary at the end as a quick reference anytime a term reappears.

The 10 Level Map.

Level 1, The Two Questions: Authentication vs Authorization.

Capability: You cleanly separate "who are you?" from "what may you do?", understand why HTTP forces every request to re prove identity, and know that passwords are never stored in plaintext.

Cluster: Authentication vs. authorization; HTTP statelessness; the credential problem; password hashing and salting; the credential/session/token trio.

Teaching

Think of a nightclub. The bouncer at the door checks your ID, that's authentication, answering "who are you?" Once you're in, a wristband color tells the bartender and the backstage guard what you're allowed to do, that's authorization, answering "what may you do?" These are different questions, asked by different people, at different moments, using different evidence. Conflating them is the original sin of auth code: if your authorization check secretly re verifies identity, or if you write, you've used authentication as a stand in for authorization, a privilege escalation bug waiting to happen, because any authenticated user gets access regardless of role.

Now the deeper problem: HTTP is stateless. Every request arrives at the server with total amnesia, the server has no memory that you were just here a second ago. This isn't a bug; it's what lets HTTP scale. But it means every request needs some carried proof of "I already proved who I am." That proof takes one of three forms, forming a spectrum: re send the credential every time (costly, risky, think HTTP Basic Auth), present a reference to server held state (a session ID pointing at a server record), or present a self contained proof (a signed token the server can verify without a lookup). Sessions and tokens are the two answers the rest of this course explores in depth.

Before any of that, you need to get through the door once, with a credential, classically a password. Here's the core credential problem: the server must be able to verify a password without ever being able to recover it, because databases get stolen constantly, and users reuse passwords everywhere. The fix is password hashing: run the password through a one way function and store only the output. Critically, use a slow, purpose built function, bcrypt, scrypt, or Argon2, not a fast general purpose hash like SHA 256 or MD5. Fast hashes let an attacker with a stolen database try billions of guesses per second; a properly slow hash limits that to thousands. Salting, a random per user value combined with the password before hashing, ensures two users with the same password get different stored hashes and defeats precomputed rainbow table attacks. Login becomes: look up the salt and hash, hash the typed password with the same slow function, and do a constant time comparison (never a naive, which leaks timing information byte by byte).

Lock in the vocabulary now: a credential is the one time secret used to prove identity at login (a password). A session is server side state, the server holds the truth, the client holds only an opaque pointer (the session ID). A token is a self contained, signed proof the client carries, the server verifies it without needing a lookup, but can't easily revoke it before it expires because there's no record to delete. Every later level is really about the tradeoffs among these three.

Prove it: Write a one page glossary in your own words for authentication, authorization, credential, session, token, and password hashing, with one "what breaks if you get this wrong" sentence each, then sketch the request/response of a single login: what the browser sends, what the server checks, and what comes back.

Level 2, Sessions and Cookies: Keeping Someone Logged In.

Capability: You can implement a classic server side session with the cookie attributes that actually matter, and you understand session fixation and timeout policy.

Cluster: Server side session creation; cookie attributes (HttpOnly, Secure, SameSite, Path, Domain, ); session fixation and ID regeneration; idle vs. absolute timeout; real logout.

Teaching

Picture a coat check counter: you hand over your coat, get a numbered stub, and the stub means nothing to anyone else, the real coat (your identity and permissions) sits behind the counter. On login, the server (1) generates a large, cryptographically random, unguessable session ID, never, never sequential, at least 128 bits of entropy, (2) stores a record keyed by that ID (user ID, roles, timestamps) in a session store (in memory, Redis, or a database), and (3) sends the ID to the browser via. From then on the browser auto attaches the cookie to every request, and the server just looks up the record. The cookie holds a pointer, not the state itself, an attacker who steals the cookie can impersonate the user only until the server deletes that record, and they can't forge a different role because the role lives server side.

The cookie attributes are the entire security surface of this pattern:
HttpOnly, hides the cookie from JavaScript entirely (document.cookie won't show it). This is the primary defense against session theft via XSS. Set it always, no exceptions.
Secure, the cookie is only ever sent over HTTPS, never plaintext HTTP. Always set in production.
SameSite, controls cross site sending. Strict never sends cross site (strongest CSRF defense, but breaks landing on your site from an external link). Lax (the sensible default) allows cookie carrying top level GET navigations but blocks cross site POST/PUT/DELETE, the ones an attacker would forge. None sends everywhere and requires Secure; use only when you genuinely need cross site cookies. Always set this explicitly rather than relying on browser defaults.
Path and Domain scope the cookie in space. Omit Domain to scope it to the exact host (safer); an overly broad Domain means an XSS bug on any subdomain can steal your main app's session cookie.
/Expires control lifetime. No lifetime attribute = a session cookie (dies when the browser closes). A positive = a persistent cookie (survives restarts, "remember me").

Session fixation is a sneaky attack: if an attacker can plant a known session ID on your browser before you log in (via a pre auth cookie or URL param), and your server just "upgrades" that same ID to authenticated status at login, the attacker's pre known ID is now a valid authenticated session. The fix is simple and mandatory: always generate a brand new session ID at the moment of successful login (and at any privilege escalation), destroying the old one.

Two independent server side clocks matter: idle timeout (log out after N minutes of inactivity) and absolute timeout (log out after N hours regardless of activity), tuned to your risk tolerance, banking apps might use single digit minutes of idle time; social apps might allow days. Finally, real logout is two steps, not one: clearing the browser cookie is just convenience (it stops accidental resends); the security relevant step is deleting the session record on the server, so a copied cookie stops working immediately.

Prove it: Implement (or fully specify) a login that creates a server side session, sets a cookie with HttpOnly, Secure, and an explicit SameSite value, and regenerates the session ID on login. Write a table mapping each cookie attribute to the threat it addresses and the value you chose.

Level 3, The Threat Model: XSS, CSRF, and Where Credentials Live.

Capability: You can name the two dominant browser attacks, explain the storage tradeoff they force, and question the "just put the JWT in localStorage" default.

Cluster: Cross site scripting (XSS); cross site request forgery (CSRF); the HttpOnly cookie vs. localStorage tradeoff; SameSite as partial CSRF defense; defense in depth (CSP, output encoding).

Teaching

Two attackers with almost perfectly opposite capabilities dominate browser auth. XSS is a thief who gets inside your house, attacker controlled JavaScript running in your own page's origin, via reflected XSS (payload in a URL parameter), stored XSS (payload persisted in your database and served to many victims, the most dangerous variant), or DOM based XSS (client side only, never touches the server, so server logs show nothing). Once that script runs, it has the run of the place: it can read localStorage, read any non HttpOnly cookie via document.cookie, and make authenticated fetch calls exactly as your own code could. CSRF is a forger who never sets foot inside, a malicious site can't read your cookies, but it can trick your browser into sending an authenticated request, because browsers auto attach cookies to any request to a matching domain regardless of which page triggered it. The attacker never reads the credential; they just cause it to be used (a "confused deputy" attack).

These two attacks pull in opposite directions on the storage question, this is the crux of the whole lesson: an HttpOnly cookie is invisible to XSS but auto sent, so it's exposed to CSRF (mitigated by SameSite and anti CSRF tokens). localStorage is never auto attached, so CSRF is a non issue by construction, but any injected script reads it instantly and exfiltrates it, with no post hoc mitigation possible. This is why "just store the JWT in localStorage," the most common SPA tutorial default, is worth pushing back on: it trades a well understood, well mitigated attack (CSRF) for a catastrophic, essentially unmitigatable one (persistent credential theft via XSS). And crucially, signing a JWT doesn't help here, a JWT is a bearer token: whoever holds it can use it, full stop. The signature proves the issuer minted it; it says nothing about whether the current holder is the legitimate one.

/Strict significantly reduces CSRF risk but isn't a complete defense on its own, Lax still allows cookie carrying cross site GET navigations, older browsers may not enforce it, and OAuth2 flows (Level 6+) often need cross site redirect tolerance that complicates Strict. Anti CSRF tokens (synchronizer token or double submit cookie) remain a robust complement for apps needing broad compatibility. On the XSS side, a strong Content Security Policy (CSP) limits what injected scripts can load or exfiltrate to, and rigorous output encoding at the templating layer is the more fundamental defense, CSP is second line, not first.

The real skill here isn't memorizing "cookies good, localStorage bad", it's sitting with a specific app's actual surface (does it render user content? does it have cross origin flows?) and naming the tradeoff deliberately, then layering defenses so no single control is trusted to hold forever.

Prove it: Produce a one page threat model comparison table: HttpOnly cookie vs. localStorage, across XSS exposure, CSRF exposure, required mitigation, and failure if missing. End with your default recommendation and the one condition that would flip it.

Level 4, JWT: What a Signed Token Actually Is.

Capability: You can decode a JWT's three parts, explain signed vs encrypted, and verify one correctly using a strict, ordered checklist.

Cluster: Header/payload/signature structure; base64url encoding; signed vs. encrypted; symmetric (HS256) vs. asymmetric (RS256/ES256) signing; registered claims (sub, iss, aud, exp, nbf, iat); the verification checklist; and algorithm confusion attacks.

Teaching

A JWT is three base64url encoded segments joined by dots. The header is a small JSON object naming the algorithm (alg) and optionally a key ID (kid). The payload is the claims object, sub (who the token is about, a stable ID), iss (who issued it), aud (who it's meant for), exp/nbf (validity window), iat (issued at), plus any custom claims. The signature is the output of signing the raw bytes of with a key; changing a single character anywhere in the header or payload breaks it.

The single most important fact: a JWT is signed, not encrypted. Base64url is a reversible encoding, not encryption, anyone can decode the payload instantly with no key at all. The signature proves authorship and integrity (nobody tampered with it after minting), not confidentiality. This means: never put a password, private key, or anything embarrassing if leaked into a JWT payload. It's fine for identity assertions and coarse claims, not for secrets.

Symmetric signing (HS256) uses one shared secret for both signing and verifying, fine for a single service, dangerous once multiple services need to verify, because anyone who can verify can also forge. Asymmetric signing (RS256, ES256) uses a private key to sign and a widely distributable public key to verify, the private key never leaves the issuer, so any number of services (or third parties) can verify without gaining forgery power. This is why cross service and IdP issued tokens use RS256/ES256 by default, with public keys published via a JWKS endpoint.

Verification is a strict, ordered checklist, skip a step and you have a vulnerability:
Pin the expected algorithm from your own config, never from the token's header. This is the single most important rule.
Select the key (using kid as a lookup hint, not a security boundary).
Verify the signature against the pinned algorithm and selected key.
Check exp (not expired) and nbf (not premature), with a small clock skew tolerance.
Check iss matches exactly.
Check aud includes your service's identifier.

Only after all six pass do you trust the claims. The two famous footguns both come from trusting the token's own header to drive verification behavior: exploits libraries that honor the spec legal value and skip signature verification entirely, an attacker can forge any payload if this is accepted. Algorithm confusion tricks a server expecting RS256 into verifying with HS256 using its own public key (which is, well, public) as the HMAC secret, since the attacker can compute the same HMAC, the forged signature "verifies." Both are closed the same way: pin the algorithm in your own configuration and reject anything else before doing any other processing. This is exactly why you use a vetted library and never hand roll verification, the correctness risk (timing attacks, base64 padding edge cases, aud as array vs string handling) isn't worth the lines saved.

Prove it: Decode a real JWT by hand into its three parts and label every claim. Write the verification checklist as ordered steps, naming the attack each step prevents, and note which library you'd use rather than hand rolling the crypto.

Level 5, Sessions vs JWT: Choosing a Server Side Auth Strategy.

Capability: You can argue both sides of stateful vs. stateless without dogma, and pick (and defend) a strategy for a concrete system.

Cluster: Stateful sessions vs. stateless JWTs; the revocation problem; short lived access tokens + refresh tokens; denylists; hybrid patterns; system driven choice (monolith / microservices / mobile).

Teaching

A hotel keycard system: every door tap phones the front desk to ask "is this card still valid?", revoke a guest and the very next tap fails. That's a stateful session: identity lives server side, revocation is a single delete, but every server needs access to a shared session store, which becomes a coordination point once you scale past one machine (you need either sticky sessions, hurting load distribution, or a shared store like Redis, a new failure domain to operate).

A festival wristband, by contrast, carries your access tier printed on it, any gate can verify it independently with no phone call to a central office. That's a JWT: fully self contained, verified by pure computation, perfect for many independent services verifying identity with zero shared state coupling. But here's the uncomfortable truth the wristband story exposes: if you discover the wristband was resold, you can't revoke it, it says "valid until 11pm" right there. The best you can do is a denylist at specific gates, which just turns those gates back into session style lookups. JWTs don't remove the revocation problem, they relocate it, someone still has to pay the cost of checking whether a not yet expired credential should actually be honored right now.

The dominant real world resolution is a hybrid: short lived access tokens (minutes) that verify by signature alone with no lookup, plus a longer lived refresh token that is checked/revocable server side. A leaked access token expires fast; the refresh token controls the actual long term access and can be cut off instantly. Other named middle grounds: a denylist checked only on sensitive operations (not every request, you get selective statefulness), a hybrid reference token where the JWT carries basic claims but points at a server record for authoritative state, and simply a well run shared session store with a fast read layer (Redis in front) for high traffic monoliths.

The right choice is a function of your system's shape, not a philosophical stance:
Server rendered monolith, one database: sessions are almost always correct, you already have a database, a sessions table is trivial, revocation is free. Reaching for JWTs here is usually fashion, not engineering need.
Microservices, many independently verifying services: short lived JWTs shine, each service verifies with no coupling to a central store. You accept a short damage window on access token theft as the cost of avoiding that coupling.
Mobile app on a shared API: the client is a public client with no server side session of its own, so JWTs + refresh tokens (stored in the platform's secure credential store) are the natural fit.

The discipline that separates a mature decision from a fashionable one: name the accepted failure mode explicitly. "A stolen access token is usable for up to 15 minutes" or "if Redis goes down, auth fails closed", write it down. If you can't name a failure mode, you haven't finished the decision.

Prove it: Write a decision memo picking a strategy for three systems, a server rendered monolith, a microservices backend, and a mobile app on a shared API, stating for each the choice, the revocation story, the scaling story, and the one risk knowingly accepted.

Level 6, OAuth2 Roles, Grants, and Why "Login with Google" Exists.

Capability: You can name the four OAuth2 roles and walk the authorization code grant end to end, and you understand why OAuth2 is not a login system.

Cluster: The password antipattern; the four roles (resource owner, client, authorization server, resource server); the authorization code grant; scopes; the state parameter; confidential vs. public clients; why implicit/password grants are deprecated.

Teaching

OAuth2 is not an authentication protocol, it's delegated authorization, and internalizing that early prevents a year of confusion. It exists because of the password antipattern: before OAuth2, letting an app access your data elsewhere meant literally typing your real password into that app. That app now permanently held your credential, revoking access meant changing your password (breaking every other integration), and there was no scoping or audit trail. Think of a valet key: it starts your car but won't open your house, a physically distinct, narrowly scoped, independently revocable credential. OAuth2 builds valet keys for the web.

Four roles, precisely distinguished (confusion in OAuth2 always comes from blurring these): the resource owner (you, the user, who owns the data), the client (the whole application wanting access, not just the browser, the backend too), the authorization server (authenticates the user, gets consent, issues tokens, Google's auth infrastructure), and the resource server (hosts the protected API and validates tokens on each request, the Google Calendar API).

The authorization code grant is the flow to know cold:
Registration (one time): the client registers with the authorization server, gets a client id and (for confidential clients) a client secret, and registers exact redirect URIs.
Authorization request: the client redirects the browser to the authorization server with, client id, redirect uri, scope, and a random state value.
User authenticates and consents directly with the authorization server, the client never sees the password.
Authorization code redirect: the authorization server redirects back to the exact registered redirect uri with a short lived, single use code and the echoed state.
Code exchange (back channel): the client's server, not the browser, POSTs the code to the token endpoint along with its client id/client secret, and gets back an access token (and usually a refresh token).
The client uses the access token as against the resource server.

Why exchange server to server rather than returning the token directly? Because that back channel call is authenticated with the client secret, an attacker who intercepts the code from the browser redirect (visible in history, referrer headers) still can't redeem it without also holding the secret, which never touched the browser.

Scopes implement least privilege: the client requests only the narrow permissions it needs, the user sees them on the consent screen, and the issued token carries only those. The state parameter is CSRF protection for the callback: a random value generated and stored by the client before the redirect, echoed back by the authorization server, and checked on return, without it, an attacker could trick a victim into completing the attacker's own OAuth flow, effectively logging the victim into the attacker's account.

Confidential clients (server side apps) can hold a secret and authenticate the code exchange with it. Public clients (SPAs, native/mobile apps) cannot, any embedded secret is extractable by anyone who can inspect the app. This is exactly why the implicit grant (which returned tokens directly in the URL fragment, exposed to browser history and any script on the page) and the password grant (which reintroduces the exact password antipattern OAuth2 was built to kill) are both deprecated. Public clients instead need PKCE, the subject of Level 7.

Prove it: Draw the authorization code grant as a sequence diagram with all four roles and every redirect/exchange labeled, including state and scope. State in three sentences: what problem OAuth2 solves that a password couldn't, why the code exchange is server to server, and what confidential vs public changes.

Level 7, PKCE, OIDC, and Doing the Authorization Code Flow Right.

Capability: You can implement PKCE for public clients and layer OIDC's real authentication on top of OAuth2's authorization only foundation.

Cluster: The public client interception gap; PKCE mechanics (code verifier/code challenge); OIDC as an identity layer; the openid scope; the id token and its claims; nonce; JWKS based id token validation; the UserInfo endpoint; the access token as identity category error.

Teaching

The authorization code from Level 6 travels through the browser (or on mobile, through OS URL scheme handling) before the server to server exchange, and a public client has no client secret to gate that exchange. On mobile specifically, any app can register to handle the same custom URL scheme as your redirect URI; a malicious app could intercept the code and redeem it, since there's no secret check. This is the authorization code interception attack, and PKCE (Proof Key for Code Exchange) exists specifically to close it.

The mechanics, via the strongbox analogy: before redirecting, the client generates a high entropy random code verifier (32 random bytes, base64url encoded) and keeps it locally, never sending it yet. It derives and sends that, the hash, not the secret, with the initial authorization request. The authorization server records the challenge. At code exchange time, the client reveals the raw code verifier; the server recomputes the hash and checks it matches the challenge it stored. An attacker who intercepts the code in transit never had the verifier, so the exchange fails for them. Always use the S256 method, never plain, which sends the verifier itself as the challenge and provides zero protection. PKCE is now recommended for all clients, public and confidential alike, and OAuth 2.1 makes it required.

Separately: OAuth2's access token answers "may this bearer call the API?", it says nothing trustworthy about who the user is. Treating an access token as proof of identity is a category error: its audience is the resource server, not your app; it may be an opaque string with no readable claims at all; and reading sub out of it for login purposes is fragile and wrong. OpenID Connect (OIDC) is the thin, purpose built authentication layer on top of OAuth2 that fixes this gap. Include openid in your scope request, and the authorization server (now acting as an OpenID Provider) additionally issues an id token, a JWT specifically addressed to your application (aud = your client id) whose entire job is asserting "this user authenticated, at this time." Its claims include sub (the right field to use as your user key), iss, aud, exp, iat, nonce, and auth time.

The nonce is generated by your client before the redirect (like the PKCE verifier, but sent in plaintext, not hashed) and echoed inside the id token. Checking it matches prevents an attacker from capturing a legitimate id token from one flow and replaying it into a different session.

Validating an id token follows the same JWT checklist from Level 4, with OIDC specific additions: fetch the provider's JWKS (its published public signing keys) and select by kid, verify the signature, check iss matches exactly, check aud contains your client id (not just any recognized provider, an id token minted for a different app registered with the same provider must be rejected), check exp, and check nonce matches what you stored, then discard the nonce. The UserInfo endpoint supplements the (intentionally small) id token with fuller profile claims, called using the access token as the Bearer credential, note the two tokens doing two different jobs even here: access token authorizes the UserInfo call, id token establishes who the user is.

Prove it: Specify a PKCE protected authorization code + OIDC login end to end, how the verifier/challenge are generated and used, what openid/id token add, and the full id token validation checklist. State the exact attack PKCE prevents and why an access token must never be used to identify the user.

Level 8, Token Lifecycle: Refresh, Rotation, Revocation, and Logout.

Capability: You can design the full lifecycle after issuance, treating theft, not just expiry, as a first class design input.

Cluster: Short lived access tokens and blast radius; refresh tokens; refresh token rotation; reuse detection and token families; JWKS fetch/cache/kid/rotation handling; why logout is architecturally hard; layered logout (cookie clear, refresh revocation, RP initiated/front channel/back channel logout).

Teaching

Issuing a token is the easy half. A picture worth holding onto: a train conductor issues single use paper tickets, tearing up the old one the instant you're handed the next, so if a pickpocket steals your just used ticket, it's already worthless, and if they somehow replay an old one, the conductor knows something is wrong and tears up the entire chain of tickets for that journey, kicking out the thief and the legitimate rider together, forcing a fresh start. That's refresh token rotation with reuse detection, the single most important idea in this level.

Access tokens are bearer tokens, whoever holds it, wins, with no proof of identity beyond possession. If one leaks (log file, XSS, compromised CDN), the resource server has no way to know it's now in hostile hands, because stateless verification deliberately maintains no per token state. The only lever is TTL: a 15 minute access token that leaks is usable for at most 15 minutes; a 24 hour one is a full day of impersonation. Standard practice keeps access tokens in the minutes range, which then requires a refresh token, a longer lived credential sent only to the token endpoint (never to resource servers, so a smaller exposure surface) used to mint new access tokens without re prompting the user.

Rotation adds one rule: every time a refresh token is redeemed, it's invalidated and a fresh one is issued, and the client must store the new one. This alone limits each token's usefulness window. Reuse detection is the payoff: every refresh token belongs to a token family (the chain descending from one login). If a token that was already redeemed is presented again, the server can't tell if that's a client bug or an attacker replaying a stolen copy, so it takes the conservative action and revokes the entire family, logging out the legitimate user and the attacker simultaneously. This turns a silent, potentially months long compromise into a noisy, contained, detectable event. Concretely: without rotation, a stolen refresh token lets an attacker silently mint access tokens for its entire TTL (days to weeks) with the legitimate user none the wiser; with rotation + reuse detection, the very next legitimate refresh (or the attacker's attempted reuse) blows up the whole family and both parties get logged out. This requires some server side state, a pure stateless design can't detect reuse, because you need to know whether a given token has already been spent.

For asymmetric (RS256/ES256) tokens, resource servers verify against the issuer's public keys published at a JWKS endpoint. Fetch the JWKS once (startup or lazily) and cache it, don't fetch per request, that's a latency and availability liability. Select the verification key by the kid in the token header, never by trying every key. When the issuer rotates keys, it publishes both old and new keys simultaneously (distinguished by kid) during a transition window; your resource server should implement one refetch on unknown kid: if a kid isn't in your cache, refetch the JWKS once and retry before rejecting.

Logout is genuinely architecturally hard because stateless bearer tokens were designed precisely to avoid needing a server consultation on each use, clearing a cookie client side does nothing to an access token that's already out in the world. Real logout is layered: (1) clear the client side session/cookie, handles the honest case cleanly; (2) revoke the refresh token at the authorization server's revocation endpoint, this is the most important server side action, since it stops all future renewal even if an attacker has a copy; (3) accept the residual access token window, a revoked refresh token doesn't retroactively invalidate already issued access tokens, which is the strongest argument for keeping their TTL short; some high security systems add a per request denylist check for true immediate revocation, at the cost of re introducing state and latency. In an SSO context there's a fourth layer: RP initiated logout (your app redirects the user to the IdP's end session endpoint), front channel logout (the IdP bounces the browser through logout URLs/iframes on other apps, simple but fragile, increasingly blocked by browser privacy features), and back channel logout (the IdP POSTs a signed logout token server to server to each app's registered endpoint, more reliable, doesn't depend on the browser at all).

Prove it: Design the full lifecycle for one system: access token TTL with rationale, refresh token rotation with reuse detection behavior spelled out step by step, JWKS fetch/cache/kid/rotation handling, and a logout sequence covering cookie clearing, refresh revocation, and (if SSO) provider logout, including how your design detects and contains a stolen refresh token.

Level 9, SSO, Federation, and the BFF Pattern.

Capability: You can architect SSO across multiple apps and providers, compare OIDC federation with SAML, and design the Backend for Frontend pattern to keep tokens out of the browser entirely.

Cluster: Single sign on and the IdP session; OIDC federation vs. SAML; session boundaries and cross domain cookies; logout propagation (front/back channel, RP initiated); IdP blast radius; the Backend for Frontend (BFF) pattern.

Teaching

A theme park with one wristband instead of six separate ride tickets: authenticate once at the gate, and every ride (application) trusts the gate's judgment without re checking your identity. That's single sign on, a UX goal, not a protocol, achieved mechanically by the identity provider (IdP) maintaining its own long lived session cookie. When app A redirects the user to the IdP and that IdP session cookie is already present, the IdP silently re authenticates and issues a fresh code for app A with no password re entry. App B does the same later. Under the hood there are at least three independent session layers to track: the IdP level session, each app's own per app session, and the access/refresh token lifetimes issued to each app, and they can drift out of sync (an app session can outlive the IdP session, or vice versa), which is where most SSO bugs originate.

OIDC federation extends the authorization code + openid flow you already know: the IdP issues a signed id token JWT, relying parties validate it via JWKS. SAML is the older, XML based enterprise standard alternative, the IdP issues a signed XML assertion instead of a JWT, functionally analogous to the id token. You'll meet SAML because an enterprise customer's IT department demands it, not by choice for greenfield work; many identity platforms can broker OIDC on your side / SAML to the enterprise transparently.

The genuinely hard parts of SSO: cross domain cookies, the IdP session cookie needs to travel on the top level redirect to the IdP domain, which works for real browser navigations but is increasingly hostile to older patterns like hidden iframe "silent refresh" checks, which third party cookie restrictions are actively killing (use explicit top level redirects for all authentication, never iframes). Logout propagation, logging out of one app should ideally end the session everywhere, which needs RP initiated logout (redirect to the IdP's end session endpoint) plus back channel logout (server to server, most reliable) and/or front channel logout (browser mediated, simpler but fragile) to actually reach every other app. IdP blast radius, because every app trusts the same IdP, a compromised IdP (stolen signing key, compromised admin console) is catastrophic across the entire federation; mitigate with a reputable managed IdP, scheduled key rotation via JWKS, anomaly monitoring, and step up auth on high privilege operations.

The Backend for Frontend (BFF) pattern answers a question sharpened across Levels 3, 5, and 8: current best practice guidance increasingly says keeping OAuth tokens in any JavaScript reachable browser storage is unacceptable for sensitive apps, full stop, not just localStorage, the whole idea of the browser holding a token at all. The BFF is a server side component you control, sitting between the browser and the OAuth resource servers. It performs the entire OAuth/PKCE flow itself, stores the access token, refresh token, and id token in a server side session, and hands the browser back only a single, opaque, HttpOnly, SameSite session cookie, no token, ever. Every API call from the browser goes to the BFF, which looks up the session, attaches server side, and proxies the call; token refresh happens transparently behind the BFF, invisible to the browser.

What this removes: an XSS payload running in the browser can no longer exfiltrate long lived credentials for offline reuse, there's simply nothing to steal, since the tokens never crossed into the browser. What it does not remove: an XSS or CSRF attack can still ride the active session cookie to trigger requests through the BFF while the tab is open, so CSRF defense (synchronizer tokens or double submit cookies) on every mutating BFF route is still mandatory, and SameSite alone isn't sufficient. The BFF's cost is a real extra server tier that must be deployed, scaled (with a shared session store like Redis if you run multiple instances), and maintained, and the cardinal rule with teeth is: the BFF must never return a token to the browser in any response, ever, for any reason of "convenience." That one exception defeats the entire pattern.

Prove it: Architect SSO for a suite of three apps behind one identity provider, then redesign the browser facing one as a BFF. Produce a diagram and rationale covering where tokens live in each design, how login/logout propagate, cross domain cookie considerations, and the specific XSS exposure the BFF removes.

Level 10, Identity Architecture: Build vs Buy, Standards Judgment, and Defense in Depth.

Capability: You treat identity as long lived infrastructure, making the build vs buy call on real criteria, applying standards with judgment (including knowing when and how to deviate on purpose), and layering defenses so no single control is trusted to hold alone.

Cluster: Build vs buy criteria (compliance, scale, team expertise, cost/lock in, risk appetite, integration risk); what a managed IdP buys you vs. self hosting; standards judgment and intentional deviation; the non negotiables; defense in depth layers (MFA/step up, sender constrained tokens, device binding/anomaly detection, least privilege/short TTLs, key rotation, audit logging).

Teaching

Renting space in a professionally built, audited bank vault vs. building and permanently maintaining your own: neither is obviously right, and the answer depends on how much you're protecting, what your team is actually good at, and what regulations bind you. Build vs buy for identity is a risk allocation question, not a cost question. When you build, you retain all the risk; when you buy, you transfer some of it (protocol correctness, key management, MFA, compliance certs) while accepting new risk (vendor lock in, integration dependency). Real criteria, not preference: compliance requirements (SOC 2/HIPAA/PCI DSS certifications a managed IdP already holds vs. the cost of self certifying), scale and reliability (a managed IdP has already survived traffic spikes and DDoS you haven't imagined), team expertise and attention budget (identity is a deep specialty, OAuth2, OIDC, crypto, MFA, federation, and most product teams shouldn't spend their attention there), cost structure and lock in (managed IdPs are extremely sticky, migrating away means re linking social logins and possibly can't export bcrypt hashes cleanly), and risk appetite (some orgs, government, critical infrastructure, simply cannot put credentials in third party cloud, full stop). The single most commonly missed criterion: the integration risk is yours regardless of what you choose. Buying the best vault on the market doesn't help if your own application leaves the vault door open, where tokens flow, how they're stored, how logout actually terminates sessions is entirely your threat model to own.

A managed IdP buys you a lot out of the box, vetted OAuth2/OIDC, MFA, social login, key rotation, anomaly detection, compliance certs, at the cost of money at scale, lock in, and reduced protocol level customization. Self hosting gives full control and no per user fee, at the cost of owning a high stakes security surface forever: every CVE, every crypto configuration choice, every upgrade is now your on call responsibility. A common and often sensible middle ground: use a managed IdP for the core authentication flows, and build your own authorization layer (fine grained permissions, resource ownership) on top, keeping the highest stakes crypto off your plate while retaining control of the policy logic that varies most by product.

Standards judgment at this level means knowing the best current practice guidance (OAuth2 Security BCP, OAuth2 for Browser Based Apps) well enough to internalize the reasoning behind each rule, not memorize the rule. Why is implicit deprecated? Because fragment embedded tokens are exposed to browser history and injected scripts. Why is PKCE required for public clients? Because the code alone isn't sufficient interception protection. Real requirements sometimes legitimately push you off the standard path, an embedded device with no browser uses the device authorization grant instead of a redirect flow; an enterprise customer may require SAML even though you'd prefer OIDC. The discipline is to deviate on purpose, document why, name the threat model delta, and compensate for it explicitly, "we skipped PKCE because it felt like extra complexity" is an accidental, unexamined gap; "we evaluated PKCE and added it anyway for defense in depth despite being a confidential client" is a deliberate decision. Three non negotiables admit zero deviation, ever: never roll your own crypto primitives, never hand implement JWT validation from scratch, never invent your own password hashing scheme (bcrypt/scrypt/Argon2id, that's the list).

Defense in depth means no single layer is ever trusted to be perfect, each layer assumes the others might fail:
MFA and step up authentication, a second factor (TOTP, push, hardware key) raises the cost of impersonation past a single phished/reused password; step up requires re verification at the moment of a high value action (changing email, admin access) rather than trusting a stale login time assurance level forever.
Sender constrained tokens (DPoP, mTLS), turn the bearer token weakness ("possession = access") into proof of possession: the client must demonstrate it holds a private key bound to the token at issuance, so a stolen token value alone is useless to a thief.
Device binding and anomaly detection, device binding (passkeys/FIDO2/WebAuthn) ties a credential to hardware that's much harder to exfiltrate than a password; anomaly detection is the detective backstop, watching for behavior that doesn't fit a baseline (impossible travel logins, token replay from two IPs) to shorten the gap between breach and discovery, since it can't prevent one.
Least privilege scopes and short TTLs, the OAuth2 native implementation of least privilege: request only the narrow scope needed, and keep access tokens minutes long so a stolen one is only briefly useful. Broad scopes and long TTLs are, in the guide's own words, "the identity equivalent of leaving your keys in the car."
Disciplined secret and key management with rotation, keys must never live in source code, must support rotation without downtime (multiple active keys via JWKS during a transition window), and rotation must happen on a schedule, not only in a panic after a suspected leak. "Build the boring."
Audit logging, immutable logs of auth events, token issuance, MFA challenges, and admin actions are what make incident response possible at all; without this layer, you're blind when something goes wrong.

The master level move, closing the loop back to Level 1: walk back up the ladder deliberately for any system you own or inherit. Where does it authenticate? How does it keep that alive? Where do tokens live, and what does that expose? Is JWT validation complete? Is the stateful/stateless choice deliberate with a named revocation story? Is delegated authorization done via a standard grant with state and exact redirect URI matching? Is PKCE present for every public client, and is the id token, not the access token, used for identity? Are tokens short lived with real rotation, and is logout actually real? Is SSO standard, and is a BFF protecting browser token exposure? And finally: is build vs buy explicit and justified, are the defense in depth layers named and motivated, and are any deviations from standards intentional rather than accidental? The mark of mastery isn't memorized answers, it's knowing exactly which questions to ask, in order, and recognizing when an answer is simply missing.

Prove it: Write a one page identity architecture decision memo: make and justify a build vs buy call against explicit criteria, list the defense in depth layers you'd require and what each defends, and name two places a real requirement might justify deviating from standard guidance, and how you'd de risk doing so.

Glossary.
Access token: A short lived credential presented to a resource server proving authorization was granted. Bearer semantics, possession equals use. Says nothing by itself about who the user is.
Algorithm confusion: Tricking a server expecting RS256 into verifying with HS256 using its own public key as the HMAC secret, producing a forgeable signature. Closed by pinning the expected algorithm server side.
alg:none attack: Exploiting naive libraries that honor and skip signature verification entirely. Fix: never accept it; pin expected algorithms.
Anomaly detection: Flagging auth/token use patterns that deviate from baseline (impossible travel, failed login bursts) as a compensating, detective control.
Assertion (SAML): The signed XML document a SAML IdP issues as proof of identity, SAML's rough equivalent of an OIDC id token.
Authentication: Verifying who someone is. Distinct from authorization.
Authorization: Determining what an authenticated identity may do.
Authorization code: A short lived, single use code the authorization server returns via redirect, exchanged server to server for tokens.
Authorization code grant: The recommended OAuth2 flow for web (and, with PKCE, public) clients: redirect becomes consent becomes code becomes server side exchange.
Authorization server: Authenticates the resource owner, gets consent, issues tokens (e.g., Google's auth infrastructure).
aud (audience claim): Who a token is intended for; must be checked to reject tokens meant for a different service/app.
Back channel logout: IdP to RP server to server logout notification, independent of the browser, more reliable than front channel.
Backend for Frontend (BFF): A server side component holding OAuth tokens on the browser's behalf; the browser gets only an opaque HttpOnly session cookie.
Base64url: URL safe variant of base64 encoding (not encryption) used for JWT segments.
Bearer token: A token usable by whoever holds it, with no further proof required.
Best current practice (BCP): IETF documents distilling security consensus, e.g. the OAuth 2.0 Security BCP and OAuth2 for Browser Based Apps.
Blast radius: The scope of damage if a control or credential is compromised.
Build vs buy: The decision to implement identity yourself vs. delegate to a managed provider, a risk allocation call, not just a cost one.
Claims: Key value assertions inside a JWT payload, signed, not secret.
Client (OAuth2): The application requesting access on the resource owner's behalf (confidential or public).
code challenge / code verifier: PKCE's hashed commitment and its secret preimage, binding the token exchange to whoever started the flow.
Confidential client: A client that can securely hold a secret (typically server side).
Consent: The user's explicit approval of requested scopes.
Content Security Policy (CSP): A header limiting which script/resource sources a page may load, reducing XSS's exfiltration channels.
Cookie / Set Cookie: The mechanism by which the server stores small data in the browser that's auto resent on matching requests.
Credential: A one time secret proving identity at login (classically a password).
Cross domain cookie: A cookie shared across origins; increasingly restricted by browsers, reshaping legacy SSO patterns.
CSRF (Cross site request forgery): Tricking a browser into sending an authenticated request via auto attached cookies, without ever reading them.
CSRF token: A server validated secret embedded in requests that a cross origin attacker cannot forge.
Defense in depth: Layering independent controls so no single failure is catastrophic.
Delegated authorization: Granting a client limited, scoped access without sharing the owner's credentials, OAuth2's core model.
Denylist (token): A revoked token ID store checked per request; restores revocability to JWTs at the cost of a lookup.
Device binding: Tying a credential to specific hardware (passkeys/FIDO2) so a stolen value alone is unusable.
Domain / Path (cookie attributes): Scope a cookie to a domain and subdomains or a URL path prefix, respectively.
DPoP: An application layer sender constraining mechanism binding an access token to a client held key pair via a per request signed proof.
ES256 / RS256 / HS256: Asymmetric (EC), asymmetric (RSA), and symmetric (HMAC) JWT signing algorithms, respectively.
exp / nbf / iat (claims): Expiration, not before, and issued at timestamps in a JWT.
Exfiltration: Stealing and transmitting data (often a token) out of the victim's browser.
Front channel logout: Browser mediated (iframe/redirect) propagation of logout to other apps, simpler but less reliable than back channel.
Horizontal scaling: Running multiple service instances; complicates stateful sessions (need shared storage), trivial for stateless tokens.
HttpOnly: A cookie attribute hiding it from JavaScript, the primary defense against cookie theft via XSS.
id token: An OIDC JWT proving authentication, addressed to the client app; never sent to APIs as an access credential.
Identity provider (IdP): The system authenticating users and asserting identity to relying parties.
Idle / absolute timeout: Session expiry policies based on inactivity vs. maximum wall clock lifetime.
Implicit grant: A deprecated flow returning tokens directly in the URL fragment, exposed to history/referrer/scripts.
iss (issuer claim): Who issued a token; must be checked against the expected issuer exactly.
JWT (JSON Web Token): A compact signed (not encrypted) header.payload.signature token format.
JWKS (JSON Web Key Set): A published document of an issuer's public signing keys, enabling per kid verification and key rotation.
kid (key ID): A header hint identifying which JWKS key signed a token.
Key rotation: Periodically replacing signing keys; requires supporting multiple active keys during the transition.
Least privilege: Granting only the minimum necessary permission/scope/TTL.
localStorage: Browser key value storage fully readable by any same origin JavaScript, fatally exposed to XSS, immune to CSRF.
Login / Logout: Presenting credentials to receive ongoing proof; and the (harder than it looks) act of destroying that proof everywhere it lives.
Max Age: Cookie lifetime attribute in seconds; deletes immediately.
MFA: Requiring more than one independent proof of identity factor.
mTLS: Transport layer sender constraining via mutual certificate authentication.
nonce: A random OIDC value echoed in the id token to prevent replay across sessions.
OAuth2: A delegated authorization framework (RFC 6749); does not itself define authentication.
OpenID Connect (OIDC): The identity layer on OAuth2, adding id token, UserInfo, and openid scope.
Opaque token: A meaningless by itself identifier requiring a server side lookup (session IDs, reference tokens).
Origin: Scheme+host+port; the browser's core security boundary.
Password grant: A deprecated grant collecting the user's password directly, reintroducing the antipattern OAuth2 was built to remove.
Password hashing: A slow, salted one way transform (bcrypt/scrypt/Argon2) so stored values can't be reversed even if leaked.
PKCE: An OAuth2 extension binding the code exchange to whoever started the flow via a hash commit/reveal pattern; now recommended for all clients.
Proof of possession: Demonstrating you hold a cryptographically bound secret, not merely presenting a value.
Public client: A client (SPA, native app) that cannot securely hold a secret, must use PKCE.
Redirect URI: The pre registered exact URL the authorization server sends the user back to.
Refresh token: A longer lived credential used only at the token endpoint to mint new access tokens.
Refresh token rotation: Invalidating a refresh token on use and issuing a new one, limiting each token's usable window.
Relying party: An app delegating authentication to an IdP.
Resource owner / Resource server: The user granting access; the API enforcing and serving protected data.
Reuse detection: Flagging replay of an already redeemed refresh token as a theft signal, triggering family wide revocation.
Revocation: Invalidating a credential before natural expiry.
RP initiated logout: A relying party redirecting the user to the IdP's end session endpoint.
SAML: An XML based enterprise federation standard predating OIDC, using signed assertions.
SameSite: A cookie attribute (Strict/Lax/None) controlling cross site sending, the primary browser native CSRF mitigation.
Scope: A string naming a specific requested permission.
Secure (cookie attribute): Restricts a cookie to HTTPS transport.
Self contained token: A token (JWT) carrying everything needed to validate it without an external lookup.
Sender constrained token: A token cryptographically bound to its holder's key, defeating pure bearer token theft.
Server side session: Server held state keyed by an opaque client held ID.
Session fixation: Pre planting a known session ID that gets "upgraded" to authenticated at login; fixed by regenerating the ID on login.
Session ID: The random, unguessable key into the session store.
Signed vs encrypted: Signed = tamper evident and readable by anyone with the token; encrypted = unreadable without a decryption key. Standard JWTs are signed only.
Single logout (SLO): Propagating logout across all relying parties sharing an IdP session.
Single sign on (SSO): Authenticating once and being recognized across many relying parties.
state parameter: A random value round tripped through the OAuth2 redirect to prevent CSRF on the callback.
Stateful / Stateless: Requiring server side lookup state per request vs. each request being self sufficient.
Step up authentication: Requiring stronger re verification at the moment of a high risk action.
sub (subject claim): The stable identifier a token is about.
Symmetric vs asymmetric signing: One shared secret vs. a private signs/public verifies key pair.
Threat model: A structured mapping of adversaries, assets, and attack paths driving control selection.
Token: Broadly, any credential representing an identity/permission assertion, opaque or self contained.
Token endpoint: The authorization server's HTTPS endpoint for code exchange, refresh, and revocation.
Token family: The lineage of refresh tokens descended from one login, revoked together on reuse detection.
TTL: How long a credential remains valid, the primary lever for bounding damage from theft.
UserInfo endpoint: An OIDC endpoint returning supplemental profile claims, called with the access token.


Part 5. Authn Vs Authz.

Lesson 1, The Two Questions: Authentication vs Authorization.
The dangerous thing about insecure auth: it looks completely identical to secure auth on the happy path, the lock icon is green, the user gets in, nobody notices anything is wrong until someone who shouldn't be there walks through the door.

Tier: Beginner Lesson handle: A one page glossary defining authentication, authorization, credential, session, token, and password hashing, each with a "what breaks if you get this wrong" sentence, plus a sketch of a single login request/response cycle.

Intuition.

Picture a nightclub on a Saturday night.

At the front door, there is a bouncer holding a clipboard and a UV flashlight. You hand over your ID. The bouncer checks the photo matches your face, checks the birthdate to confirm you are old enough, checks the hologram to confirm the ID is not a fake. That entire process, "is this person who they claim to be, and can we verify it?", is authentication. The bouncer is asking one question: Who are you?

You pass the check. The bouncer snaps a wristband onto your wrist, blue for general admission, gold for VIP, red for staff only backstage access. From this point on, nobody at the door cares who you are anymore. What they care about is the color of the wristband. The bartender on the VIP floor glances at it. The security guard at the backstage corridor glances at it. They are asking a completely different question: What are you allowed to do? That is authorization.

Notice how these are two entirely separate jobs, done by different people, at different moments, using different evidence. The bouncer at the door does not follow you around inside. The bartender on the VIP floor does not re examine your driver's license every time you order a drink.

Now here is where HTTP makes everything harder. Imagine the bouncer suffers from a peculiar medical condition: the instant you walk past him, he forgets you exist. Completely. Amnesia, total and immediate. You could turn around one second later, walk back up, and he would have no memory of you whatsoever. He would need to check your ID all over again.

That is HTTP. Every single request the browser sends to the server is, from the server's perspective, a stranger walking up to the door for the first time. The protocol carries no memory between requests. There is no running conversation, no built in notion of "this is the same person who was just here." If you load a page, and then click a link, those are two completely independent events as far as the server is concerned.

This statelessness is not a bug, it is what makes HTTP scale beautifully. But it creates the central problem that the entire field of web authentication is designed to solve: how do you make the amnesiac bouncer remember you, or at least let you carry proof that he already checked you, so you do not have to re prove your identity from scratch on every single request?

The answer is: you carry something. After the first check, the server hands you some kind of proof, a wristband analogue, that you present on every subsequent request. That proof is either a session (the server holds a record; you hold a reference to it) or a token (the proof itself is self contained, travels with you). The whole guide is about how to issue, carry, validate, and eventually revoke that proof safely.

But before any of that is possible, you need to get through the door the first time. And to get through the door, you need a credential.

What's actually happening.

Authentication and authorization are different questions with different machinery.

Authentication asks: Is this entity who they claim to be? It is about identity. The server is trying to establish, with some confidence, that the human (or service) on the other end is a specific, previously registered entity.

Authorization asks: Is this authenticated entity permitted to perform this specific action on this specific resource? It is about permission. The server is consulting a policy, sometimes a simple role table, sometimes an elaborate rules engine, to decide whether the identity that was just established is allowed to do what it is trying to do.

These two questions are completely separable, and in well designed systems they are handled by separate layers of code. You authenticate once, early in the request lifecycle. You authorize on every action, potentially many times per request.

Authentication runs once at ingress; authorization is re checked fresh for every action.

The cost of conflating them is high. A system that checks permissions in a way that secretly re checks identity will get confused in systematic ways. If a user is legitimately authenticated but has lost a particular permission, a conflated check might deny them in a way that looks like an authentication failure, forcing them to log in again rather than showing a clean "you don't have access to this" message. Worse, if you write authorization logic that assumes "if the user is logged in, they can do this," you have skipped authorization entirely and are relying on authentication as a proxy for permission. That is a privilege escalation vulnerability waiting to happen: any authenticated user, regardless of role, gets access.

The habit to build early: before writing any guard or check, ask yourself out loud, am I checking who this is, or am I checking what they may do? Name it. The naming forces clarity.

HTTP statelessness, every request is a stranger.

HTTP is a request/response protocol with no built in session layer. A connection is opened, a request is sent, a response comes back, and the connection may be closed. The server does not retain any state about that exchange. The next request, even from the same browser, one millisecond later, arrives with no automatic link to the previous one.

This is worth sitting with because it is counterintuitive. You experience the web as a continuous session: you log in, you browse around, you feel "logged in." But that subjective continuity is an illusion constructed by the application layer on top of a fundamentally stateless transport. The server does not natively know it is you. It only knows because you are carrying proof.

What kind of proof can you carry? A few options exist, and they form a spectrum from "re proving identity from scratch" to "presenting a pre issued token":
Re send the credential every request. Basic Authentication does this, the browser sends your username and password, encoded, on every single request. This works but is costly and risky: the credential is in flight constantly.
Present a reference to server held state. After login, the server records a session, hands you an opaque ID, and you present that ID on every subsequent request. The server looks it up. This is the classic session cookie approach.
Present a self contained proof. The server issues you a signed token that contains your identity claims. You present it on each request; the server verifies the signature without needing to look anything up. This is the JWT approach.

All three carry proof forward across stateless requests, trading exposure and cost differently.

All of these are answers to the same problem: making the amnesiac bouncer remember you. Rungs 2 through 5 dig into each of these in detail. For now, the important thing is understanding why the problem exists.

The credential problem, never store what you do not need to verify.

A credential is the secret an entity presents to prove their identity. For human users, the classic credential is a password. Here is the fundamental problem: the server needs to be able to verify passwords, but should never be in a position to recover them.

Why? Because databases get stolen. It happens constantly, to large companies with large security budgets and small companies with none. If your database contains plaintext passwords, every user's password is immediately compromised when your database leaks. Users reuse passwords across sites. A breach of your system becomes a breach of their bank, their email, their entire digital life.

The answer is password hashing. Instead of storing the password, you store the output of a one way function applied to the password. One way means: given the output, you cannot computationally reverse it back to the input in any practical timeframe. When a user logs in, you run the same function on the password they typed and compare the output to what you stored. If the outputs match, the password was correct. You never need to store or recover the original.

But not all hash functions are created equal for this purpose. General purpose hash functions, the kind designed for checksumming files or signing messages, are built to be fast. A modern computer can compute billions of them per second. This is catastrophic for password storage, because an attacker who steals your database can run through a dictionary of common passwords at billions of guesses per second until they find matches.

Password hashing functions are deliberately, intentionally slow. They are designed to be computationally expensive, the kind of expensive where even a modern GPU can only evaluate thousands or tens of thousands of them per second, not billions. The slowness is the security property. It makes brute force dictionary attacks impractical. The family of functions designed for this purpose, bcrypt, scrypt, Argon2, and similar, are what you should reach for. The exact cost parameters (how slow to make it) are a calibration question above rung 1; qualitatively, "slow enough that an attacker would need months to crack a stolen database" is the target.

Salting is the companion technique. A salt is a random value generated fresh for each user, stored alongside the hash. Before hashing, you prepend (or append) the salt to the password. This means that two users with the same password produce different stored hashes. It also defeats precomputed rainbow tables, an attacker cannot build a lookup table of "hash becomes password" ahead of time, because they would need a separate table for every possible salt value.

The login operation becomes: look up the user record, retrieve their stored salt and hash, prepend the salt to the typed password, hash it with the same slow function, and do a constant time comparison of the result to the stored hash. Constant time is important: a naive string comparison that short circuits on the first mismatched byte leaks timing information that can be exploited to discover the correct hash one byte at a time. Use the comparison function your hashing library provides.

The credential/session/token trio.

These three concepts form the vocabulary for the rest of the guide, so it is worth being precise:

Credential: The secret that proves identity at login time. Classically a password; also a hardware key, biometric, one time code, etc. Credentials are for initial authentication, the door check. You should not be handing your credential to the server on every request; that is expensive and increases exposure. The credential's job is to get you past the door once.

Session: A server side record that represents an ongoing authenticated context. After verifying your credential, the server creates a session, stores it (in memory, in a database, in a cache), and hands you back an opaque session ID, a random, unguessable identifier with no meaningful content. On every subsequent request, you present this ID, the server looks up the session, and recovers the identity and state associated with it. The session is stateful: the server must hold state. The ID is worthless without the server's record.

Token: A self contained proof of identity or authorization, typically signed by the server. Unlike a session ID, a token carries claims directly, "this is user 42, with these roles, valid until this timestamp." The server does not need to look anything up; it just verifies the signature and reads the claims. Tokens are stateless from the server's perspective. The downside is that you cannot easily revoke a token that has not yet expired, there is no record to delete.

The spectrum these form is: one time proof (credential, used once at login) becomes ongoing proof by reference (session ID, requires server lookup) becomes ongoing proof by value (token, self verifying). Each step along the spectrum trades server side control for scalability. The right choice depends on your system's requirements, a theme rung 5 explores in depth.

The session/token choice is really a choice about where the state, and the revocation power, lives.

The workflow (copy this).

Here is a login flow traced step by step. This is the sequence every web application executes, whether it is written in Python, Go, Node, or anything else. The specific code varies; the logic does not.

Step 1: User submits the login form.
The browser sends a POST request to the login endpoint. The request body contains the username (or email) and the password. The password travels in the request body over HTTPS, the TLS layer encrypts it in transit, so it is not readable by network observers.

Step 2: Server looks up the user record.
The server receives the username, queries the database for a record matching that username. If no record exists, the server should respond with a generic error, "invalid username or password", without distinguishing which was wrong. Distinguishing them would let an attacker enumerate valid usernames.

Step 3: Server retrieves the stored salt and hash.
The user record contains two fields relevant here: the salt (random bytes generated when the user originally set their password) and the password hash (the output of the slow hash function applied to salt + original password).

Step 4: Server hashes the submitted password.
The server takes the password the user just typed, prepends (or combines) the stored salt, and runs it through the same slow password hashing function that was used at registration. This produces a candidate hash.

Step 5: Constant time comparison.
The server compares the candidate hash to the stored hash using a constant time comparison function. If they match, the password is correct. If not, authentication fails.

Step 6: On failure, respond generically.
Return a 401 or redirect back to the login form with a generic "invalid credentials" message. Do not say which field was wrong. Apply rate limiting or account lockout logic here to slow brute force attempts. Do not expose which account exists.

Step 7: On success, establish ongoing proof.
The server now knows who this is. It needs to issue something the user can carry on future requests. Classically: create a server side session record, generate a random opaque session ID, store the session (user ID, issue time, expiry) keyed by that ID, and set a cookie on the response containing the session ID. Future requests present this cookie; the server looks up the session and recovers the identity without repeating steps 2, 5.

Step 8: Return a success response.
The browser follows any redirect, the session cookie is set, and the user is "logged in", meaning: subsequent requests carry the session ID, which the server can look up to remember who they are.

This is the skeleton. Every rung of this guide adds detail, nuance, or alternatives to some part of this skeleton. Rung 2 focuses on step 7 in depth. Rungs 3 and 4 examine the security properties of what you put in that cookie. Rungs 5 through 8 replace the session with tokens and examine the tradeoffs.

Produce the artifact.

Copy this template. Fill in the "what breaks" column from memory first; then come back and check your answers against the definitions above. The login sketch at the bottom forces you to hold the whole flow in one view.

Pitfalls.

Pitfall 1: Conflating authentication with authorization
The tell: you have a function called checkPermissions that, somewhere inside it, re verifies the user's identity (looks them up in the database, checks their password hash, or re validates their token from scratch) rather than consulting a policy about what their already established identity is allowed to do. Or you write, using "is authenticated" as a proxy for "is authorized."
Fix: name which question each guard answers before you write it. The authentication check runs once, at request ingress, and produces an identity object. Every authorization check downstream receives that identity object and consults a policy, it does not re prove identity.

Pitfall 2: Storing passwords reversibly
The tell: your user table has a password column that stores a value you could, in principle, decrypt or display. MD5, SHA 1, or AES encryption of passwords all count as reversible for this purpose (MD5/SHA 1 are not encryption, but they are fast and reversible via rainbow tables; AES can be decrypted if the key is stolen with the DB).
Fix: use a purpose built password hashing function from the bcrypt/scrypt/Argon2 family. These are designed specifically for password storage, not for general purpose hashing. The output is not decryptable; it is only comparable.

Pitfall 3: Using a fast general purpose hash for passwords
The tell: you are hashing passwords with SHA 256, SHA 512, or a similar function you might use to sign a JWT or checksum a file. These functions run in nanoseconds per hash on modern hardware. An attacker with your database and a GPU can evaluate billions of guesses per second.
Fix: use bcrypt, scrypt, or Argon2. The function is intentionally slow, measured in milliseconds, not nanoseconds. The exact cost tuning is a calibration, but "takes roughly 100, 300ms on your server hardware" is a reasonable qualitative target. Your password hashing library will have a recommended default cost factor; start there.

Pitfall 4: Rolling your own hashing or salting
The tell: you are generating a salt by calling or using the current timestamp, or you are implementing the hash iteration yourself with a loop around SHA 256, or you are concatenating salt and password in a way you invented.
Fix: use the salt generation built into your password hashing library. bcrypt generates and embeds the salt for you. Argon2 libraries do the same. The salt needs to come from a cryptographically secure random source. The iteration and memory parameters need to be tuned by people who study these attacks professionally. Do not invent your own; use the library as intended.

Pitfall 5: Treating a successful login as permanent
The tell: you verify credentials once, set a cookie or token, and then never re verify. The session never expires. There is no idle timeout. A stolen session cookie from a year ago still works. Alternatively, you check authentication at the login endpoint but not on subsequent API endpoints, a user who crafts a direct request to can skip the login page entirely.
Fix: every request that requires authentication must check the proof (session or token) on that request, not just trust that the user "logged in at some point." Sessions must have expiry. Sensitive operations should consider step up authentication (re proving identity before doing something destructive). The amnesiac bouncer model is correct, it is not a problem to solve away, it is a feature to embrace: every request must prove its right to be there.

Pitfall 6: Using non constant time comparison for hashes
The tell: after hashing the submitted password, you compare the result to the stored hash with a standard string equality check (, strcmp, etc.). These functions return false the instant they find the first differing byte, which leaks timing information.
Fix: use a constant time comparison function, one that always examines every byte of both strings regardless of where they differ. This is typically provided by your password hashing or cryptographic library (crypto.timingSafeEqual in Node.js, hmac.compare digest in Python, etc.). Your password hashing library's built in verify function will do this correctly; use it instead of extracting the hash and comparing manually.

Terms used.
Authentication: The process of verifying that an entity is who they claim to be. Answers "who are you?" Distinct from authorization.
Authorization: The process of determining what a verified identity is permitted to do. Answers "what may you do?" Consults a policy, not a credential.
Credential: A secret presented to prove identity at login time. The classic example is a password. Credentials are consumed at authentication and should not travel on every request.
Session: A server side record representing an ongoing authenticated context. The server stores the session (keyed by a random opaque session ID); the client carries only the ID. The ID is meaningless without the server's backing record.
Token: A self contained proof of identity or authorization. Claims are encoded inside the token, which is cryptographically signed so the server can verify its integrity without a database lookup. Cannot easily be revoked before expiry.
Password hashing: The practice of running a password through a one way, deliberately slow function before storing it, so the original password cannot be recovered even if the stored value is stolen.
Salt: A random value generated per user and combined with their password before hashing. Makes each stored hash unique even when two users share the same password. Stored alongside the hash and is not secret.
Stateless (HTTP sense): A property of a protocol that retains no memory of previous requests. Each request is self contained. HTTP is stateless by design; sessions and tokens are the application layer solutions layered on top.
Login: The end to end process of a user presenting a credential, the server verifying it, and the server issuing ongoing proof (a session or token) for future requests.

Going deeper.

Read:
OWASP publishes an Authentication Cheat Sheet that covers credential handling, session management, and common implementation mistakes in plain language. It is qualitative enough to be useful at this rung. Look for it on owasp.org under "Cheat Sheet Series." Similarly, their Password Storage Cheat Sheet explains why bcrypt/scrypt/Argon2 exist and what properties to look for, without requiring you to implement them.

Practice:
Produce the artifact above from memory, without looking at this lesson. Define each term in your own words. Write the "what breaks" column for a term you find slippery. Then sketch the login flow on a blank page, server on the right, browser on the left, and trace what moves between them and when. If you can draw it from memory, you understand the foundation.

Reflect on the nightclub analogy:
Where does it break down? (Hint: the wristband analogy for tokens suggests they are not revokable once issued, if you leave the club and come back in through a different door, the wristband still works even if you were thrown out. That exact problem is what rung 8 is about.)

Bridge to Rung 2, Sessions and Cookies:
The login flow above ends with "set a session cookie." But how exactly does that cookie work? What makes it safe or unsafe? The server just issued an opaque ID, what stops someone from forging one, stealing it, or reusing it? Rung 2 goes inside the session mechanism: how cookies are structured, which attributes (HttpOnly, Secure, SameSite) provide which protections, why session IDs must be regenerated at login, and how sessions are invalidated at logout. The amnesiac bouncer gave you a wristband, rung 2 is about what that wristband is made of.


Part 6. Sessions And Cookies.

Rung 2, Sessions and Cookies: Keeping Someone Logged In.
The oldest web auth pattern is still one of the best: a random opaque ID in a cookie, pointing at server side state, gives you login persistence without ever putting secrets in the browser.

Tier: Beginner Lesson handle: A login route that creates a server side session, sets a cookie with HttpOnly, Secure, and an explicit SameSite value, regenerates the session ID on login, plus a table mapping each cookie attribute to the problem it solves and the value you chose.

Intuition.

Picture a coat check counter at a busy restaurant. You hand the attendant your coat, and she gives you a small numbered ticket, stub 4471. The stub means nothing to anyone else. It has no coat sewn into it. If someone pickpockets the ticket while you are at the table, all they have is a number; the real coat is still behind the counter, and the counter staff decide who gets it back.

That is exactly how a server side session works.

When you log in, the server:
Verifies your credentials.
Creates a record in its own memory (or a database, or Redis) that says "this session belongs to user Alice, she has the admin role, she last acted at 14:32."
Generates a random stub, the session ID, and sends it to your browser in a cookie.

From that point on, every request your browser makes to the same site automatically includes the cookie (your ticket stub). The server looks up the stub in its session store, finds Alice's record, and knows who you are, without you re entering your password.

The session ID is opaque: it is not your username, not your role, not your email. It is a random number that maps to those things only on the server. A thief who intercepts it gets a key, but only as long as the lock exists. When the server destroys the session record on logout, the key opens nothing.

Now add one more piece to the coat check analogy: the ticket lives in a pocket that your table companions cannot reach into. That pocket is the HttpOnly flag on the cookie. JavaScript running in the page, including any malicious script injected by an attacker, cannot read an HttpOnly cookie. The ticket is yours; nobody at the table can copy it.

Carry this picture through the whole lesson. Every security attribute we add to the cookie is another physical constraint on how the ticket can be handled.

What's actually happening.

Session creation: from credentials to cookie.

The moment a user submits their login form and the server confirms their password (via a slow hash comparison, that is rung 1's job), the session lifecycle begins.

Step 1, Generate a session ID. The server generates a long, random, unpredictable string. This string must come from a cryptographically secure random source, not, not a sequential counter, not a timestamp. Most frameworks do this for you. The randomness matters because if an attacker can guess or enumerate session IDs, they can hijack sessions without ever stealing a cookie. A good session ID is at least 128 bits of entropy, encoded as a hex or URL safe base64 string.

Step 2, Store session data server side. The server creates a record keyed by that session ID. The record holds whatever you need about the session: user ID, roles, CSRF token, creation time, last active time. This record lives on the server, in process memory for the simplest setups, in Redis or a database for anything that runs on more than one server. The client never sees this record. The client only ever sees the key.

Step 3, Send the session ID in a header. The HTTP response includes a header like:

The browser reads this header, stores the cookie in its cookie jar, and from that moment on will attach to every matching request automatically.

Step 4, Every subsequent request. The browser sends the cookie. The server receives it, looks up the session ID in its store, retrieves the session record, and proceeds as the authenticated user. No credentials are re sent. No user data is stored in the browser.

The cookie only ever carries a pointer, the record it points to never leaves the server.

The cookie holds a pointer, not a secret.

This distinction is worth dwelling on. Compare two approaches:
Store the user's role in the cookie. The server reads it directly. An attacker who intercepts or forges the cookie can escalate their privileges by editing the value.
Store an opaque session ID in the cookie. The server looks up the role in its own store. An attacker who intercepts the session ID can impersonate the user, but only until the server invalidates the session. And they cannot forge a different role, because the role lives on the server.

The indirection is the security property. The cookie is a pointer into server state, not the state itself.

Cookie attributes, one by one.

This is the heart of the lesson. A cookie without the right attributes is like a coat check ticket printed on wet paper, functional, but easy to destroy or steal.

HttpOnly.

When this flag is set, the browser will not expose the cookie to JavaScript. document.cookie will not show it. fetch from the page cannot read it. XSS attacks that inject JavaScript into your page cannot exfiltrate it.

Without HttpOnly, any JavaScript running in the page, including code injected by an attacker through a comment field, a third party ad script, or a supply chain compromise, can read document.cookie and send the session ID to an attacker's server. The user's session is then completely hijacked.

Set it on every session cookie. Always. No exceptions.

Secure.

When this flag is set, the browser will only send the cookie over HTTPS. It will refuse to attach it to plain HTTP requests.

Without Secure, if a user visits your site over HTTP, even once, even accidentally, their session cookie travels over the wire in plaintext. Anyone on the same network (coffee shop Wi Fi, corporate proxy, ISP) can read it. This is a passive network attack, requiring no JavaScript injection.

Set it on every session cookie in production. You can omit it in local HTTP development, but your deployment configuration must add it.

SameSite.

This attribute controls whether the browser sends the cookie on requests that originate from a different site. It has three values:
Strict: The cookie is never sent on cross site requests, period. If the user is on attacker.com and that page makes a request to yourapp.com, no cookie is sent. This fully prevents CSRF but breaks one common user flow: if someone clicks a link from an external site to your app, the first request arrives without the session cookie, so the user appears logged out until they navigate again.
Lax (the modern browser default for cookies without an explicit SameSite): The cookie is sent on cross site requests that result from top level navigation using a "safe" HTTP method (GET). So clicking a link from attacker.com to yourapp.com works fine. But cross site POST, PUT, or DELETE requests, the ones an attacker would forge, do not carry the cookie. This is a good default for most web apps.
None: The cookie is sent on all cross site requests. Required for legitimate cross site use cases like embedded iframes or third party integrations. Must be combined with Secure or browsers will reject it.

Always set SameSite explicitly. Relying on browser defaults is a recipe for surprises when users are on older browsers or when behavior changes between browser versions. For a standard login session, Lax is almost always the right choice. Use Strict if your app has no legitimate cross site navigation entry points and you want maximum CSRF protection. Use None only when you genuinely need cross site cookie sharing and know what you are doing.

SameSite is not the only CSRF defense, rung 3 goes deeper into the full threat model, but it significantly raises the bar.

Path.

This attribute scopes the cookie to a URL path prefix. The browser only sends the cookie on requests whose path starts with the specified value.

means the cookie applies to the entire domain. means it only applies to requests under. This matters in multi application setups where different paths are served by different backends. For a typical single application login, is correct.

Domain.

This attribute scopes the cookie to a domain and its subdomains. If you set, the cookie is sent to example.com, api.example.com, admin.example.com, any subdomain.

If you omit Domain, the cookie applies only to the exact host that set it. This is the safer default.

Do not set Domain to a value broader than necessary. If your session cookie is scoped to all of example.com and a subdomain has an XSS vulnerability, that subdomain can read or steal session cookies for the main app. Scope cookies as narrowly as your architecture permits.

and Expires.

These attributes control cookie lifetime.: The cookie expires N seconds from now. Preferred over Expires because it is relative to the current time and does not depend on the client clock being correct.: The cookie expires at an absolute date/time. Slightly less reliable because it depends on the client's clock.
No lifetime attribute: The cookie is a session cookie, it lives in the browser's memory and disappears when the browser is closed (or the browser session ends, per browser behavior). It is not persisted to disk.

A cookie with or Expires is a persistent cookie, it is saved to disk and survives browser restarts. This is the "remember me" behavior.

Which to use? For sensitive applications (banking, health), session cookies with short server side timeouts are safer. The cookie vanishes when the browser closes and the server kills idle sessions after minutes or hours. For lower stakes apps where convenience matters, a persistent cookie with a longer (days to weeks) combined with server side session expiry is common. Always combine a persistent cookie with both an idle timeout and an absolute timeout on the server, more on that below.

Session fixation: why you regenerate the session ID at login.

Session fixation is an attack that is elegant in its simplicity. Here is how it works:
An attacker loads your login page before authenticating. The server (if poorly designed) creates an unauthenticated session and sets a cookie with a session ID.
The attacker tricks a victim into using that same session ID, perhaps by injecting it via a URL parameter or a subdomain XSS.
The victim logs in. The server upgrades the session from "anonymous" to "authenticated as Alice", but keeps the same session ID.
The attacker, who knew the session ID before login, now has an authenticated session.

The attacker never needs to steal a cookie, they just need the victim to log in under an ID they already know.

The fix is simple and mandatory: always generate a brand new session ID at the moment of successful login (and at any privilege change, such as sudo/step up auth). Destroy the old session. Issue a new one. The attacker's prior knowledge of the session ID becomes worthless.

Most well maintained frameworks do this automatically. Verify that yours does. If you are using a lower level HTTP library, you must do it yourself.

Idle timeout vs absolute timeout.

Two independent clocks should govern every session.

Idle timeout: How long can the session go without activity before expiring? If the user closes their laptop and comes back four hours later, should they still be logged in? The answer depends on your risk appetite. Banking apps use 5, 15 minutes. E commerce might use 30, 60 minutes. Social apps might use days. The server tracks the last active timestamp in the session record and compares it on every request.

Absolute timeout: How long can a session live regardless of activity? Even if the user keeps clicking, should an eight hour old session still be valid? An absolute timeout forces re authentication after a maximum window, which limits the damage from long lived stolen sessions. Common values are 8, 24 hours for most apps, shorter for high security contexts.

Both timers live on the server, not in the cookie. A cookie with controls when the browser forgets the cookie. The server's session record expiry controls when the session actually stops working. These two must be coordinated, a cookie that outlives its session record is harmless (the server will just find nothing when it looks up the ID), but a session record that outlives its cookie is unreachable dead state.

A session is only ever in one of these states, and every path back to means the server side record is gone.

What logout actually means.

Logout is not just "delete the cookie in the browser." That leaves the session record alive on the server, an attacker who copied the session ID can still use it until the server side record expires naturally.

Real logout has two steps:
Delete the cookie on the client: Send a header with the same name, (or an expired Expires date), and the same Path and Domain. The browser will delete the cookie.
Destroy the session record on the server: Remove the entry from the session store. Any subsequent request bearing that session ID will find nothing and be treated as unauthenticated.

Step 2 is the one that actually provides security. Step 1 is convenience, it removes the cookie from the browser so it stops being sent, which prevents accidental reuse. But if an attacker has already copied the cookie, only step 2 stops them.

The workflow (copy this).

Here is the complete lifecycle of a safe session login and logout, as numbered steps you can implement in any language or framework:

On login (POST /login):
Receive credentials (username + password) over HTTPS.
Look up the user record by username. If not found, return a generic error. Do not reveal whether the username or the password was wrong.
Verify the password against the stored hash using a slow hashing function (bcrypt, argon2, scrypt). Do not compare plain passwords.
On success: generate a new session ID using a cryptographically secure random source. This must be fresh, do not reuse any existing session ID.
Destroy any pre existing session associated with this browser (if you issued an anonymous pre session). This prevents fixation.
Create a session record in the session store.
Send the response with.
Redirect to the authenticated area or return a success response.

On every authenticated request:
Read the session cookie from the request.
Look up the session ID in the session store.
If not found or expired: treat as unauthenticated (redirect to login or return 401).
Check idle timeout: if, destroy the session and treat as unauthenticated.
Check absolute timeout: if, destroy the session and treat as unauthenticated.
Update in the session store.
Proceed with session.userId as the authenticated identity.

On logout (POST /logout):
Read the session cookie from the request.
Look up and delete the session record from the session store.
Send to delete the cookie in the browser.
Redirect to the logged out page or return a success response.

On privilege change (sudo, step up, password change):
Complete the privilege verification.
Read the current session data you want to preserve (user ID, etc.).
Generate a new session ID. Store the session data under the new ID. Delete the old session record.
Issue the new session cookie.

Produce the artifact.

Cookie attribute table.

This table should live in your implementation notes or README. Fill in the "Chosen value" column for your specific application.

Note on prefix: If your application lives on a single host (not shared across subdomains), naming the cookie instead of session causes browsers to enforce that the cookie has no Domain attribute, has, and has Secure. It is an extra mechanical lock. Framework support varies, so check before relying on it.

Login route skeleton (language agnostic pseudocode).

Session middleware skeleton.

Logout route skeleton.

Pitfalls.

Pitfall 1: Forgetting HttpOnly
The tell: opening DevTools, going to the Application becomes Cookies panel (or running document.cookie in the console), and seeing your session cookie listed in plain text, or seeing it show up in JavaScript's document.cookie output.
Fix: Add HttpOnly to your header. Verify in DevTools that the cookie row has a checkmark in the HttpOnly column. Test by running document.cookie in the browser console after login, the session cookie must not appear.

Pitfall 2: Missing Secure in production
The tell: users on HTTP (even via a redirect) have their session cookies sent in plaintext. You might not notice until someone on a shared network reports a stolen session. Network captures (Wireshark on the same Wi Fi) would show the header.
Fix: Set Secure on all session cookies. Enforce HTTPS at the load balancer or web server level. Use HSTS  to prevent browsers from ever making an HTTP request to your domain. In your local dev environment, you can use a self signed cert or a tool like mkcert to work over HTTPS.

Pitfall 3: Leaving SameSite to browser defaults
The tell: your app works fine, but you have not thought about what happens when a user navigates to your app from an external link after clicking something in an email, a search result, or another site. In some older browsers, the default was, which sends the cookie on all cross site requests and gives you no CSRF mitigation at all.
Fix: Always set SameSite explicitly. Start with Lax. Test that clicking external links to your app lands the user in their authenticated session (it should, since top level navigation with GET is permitted under Lax). If your app has no cross site navigation entry points at all, use Strict.

Pitfall 4: Not regenerating the session ID at login
The tell: after a successful login, document.cookie (or a network capture) shows the same session ID that existed before the user typed their credentials, possibly an ID that was set when the user first visited the page, before authentication.
Fix: On every successful login, generate a new session ID. Delete the old session record. Issue the new cookie. Most mature frameworks do this automatically with a call like, find the equivalent in yours and call it before setting any post login session data.

Pitfall 5: Session store that doesn't actually invalidate on logout
The tell: after clicking logout, if you manually restore the old cookie (using DevTools or a browser extension that saves cookies), you can make requests and the server still treats you as authenticated. The cookie was deleted from the browser, but the server side record was never removed.
Fix: Your logout handler must call (or equivalent) before or at the same time as clearing the cookie. Write a test: log in, copy the session cookie value, log out, manually re inject the cookie, make an authenticated request, you must get a 401.

Pitfall 6: Overly broad Domain attribute
The tell: your session cookie is scoped to. Your main app is at app.example.com, but there is also a legacy tool at old.example.com with poor security practices. If old.example.com has an XSS vulnerability, JavaScript there can read cookies that are scoped to example.com, including your session cookie from app.example.com.
Fix: Omit the Domain attribute unless you have a specific reason to share the cookie across subdomains. Without Domain, the cookie is scoped to the exact host that set it. If you genuinely need cross subdomain sessions (e.g., sharing auth between app.example.com and api.example.com), scope deliberately and ensure all subdomains are equally hardened.

Terms used.
Server side session: A record stored on the server (in memory, Redis, or a database) that holds state associated with a user's current authenticated interaction. The client holds only a pointer to this record, not the record itself.
Session ID: A random, cryptographically unpredictable string that serves as the key into the server side session store. It is meaningless outside of the server's lookup table.
Cookie: A small piece of data the server sends to the browser via a response header, which the browser stores and automatically re sends on matching requests via a Cookie request header.
Set Cookie: The HTTP response header used by the server to create or update a cookie in the browser. Its value contains the cookie name=value pair plus any attributes (HttpOnly, Secure, SameSite, etc.).
HttpOnly: A cookie attribute that tells the browser not to expose the cookie to JavaScript (e.g., via document.cookie). Protects against session hijacking via XSS.
Secure: A cookie attribute that tells the browser to only send the cookie over encrypted HTTPS connections, never over plain HTTP.
SameSite: A cookie attribute that controls whether the browser sends the cookie on cross site requests. Values: Strict (never on cross site), Lax (only on safe top level navigation), None (always, requires Secure).
Path (cookie attribute): Scopes a cookie to requests whose URL path starts with the specified prefix. applies to the entire site.
Domain (cookie attribute): Scopes a cookie to a domain and all its subdomains. Omitting it scopes the cookie to the exact host that issued it.
Max Age: A cookie attribute that sets the cookie's lifetime in seconds from the time it is received. A value of causes the browser to delete the cookie immediately.
Session fixation: An attack where an attacker causes a victim to authenticate using a session ID the attacker already knows, allowing the attacker to take over the now authenticated session. Defeated by generating a new session ID at login.
Persistent cookie: A cookie with a or Expires attribute, causing it to survive browser restarts by being saved to disk.
Session cookie (cookie lifetime sense): A cookie with no or Expires attribute. It lives in browser memory and is discarded when the browser session ends (typically when the browser is closed).
Idle timeout: A server side policy that invalidates a session after a period of inactivity (no requests made). Measured from lastActiveAt.
Absolute timeout: A server side policy that invalidates a session after a maximum wall clock duration regardless of activity. Measured from createdAt.
Login: The process by which a user presents credentials, the server verifies them, and a new authenticated session is created.
Logout: The process by which both the server side session record is destroyed and the browser cookie is cleared, ending the authenticated session.
Opaque token: A value (like a session ID) whose meaning is known only to the issuer. The holder of an opaque token cannot decode or inspect it, they can only present it.
Stateful: A system that stores session state in a central location (the server or session store) and requires that location to be consulted on every request.

Going deeper.

Read:
MDN Web Docs, Set Cookie: the authoritative reference for every attribute covered in this lesson, with browser compatibility notes and edge cases.
MDN Web Docs, SameSite cookies explained: detailed breakdown of the three SameSite values with examples of which requests each one blocks.
OWASP, Session Management Cheat Sheet: the comprehensive practitioner reference covering session ID entropy requirements, timeout guidance, and implementation patterns.

Practice:
Implement the cookie attribute table as a living doc for a real or toy project. For each attribute, write one sentence stating not just the value you chose but the threat it addresses.
Build a minimal login/logout with a real session store (Express + + Redis, or Django's built in sessions, or Rails sessions). Verify each attribute in DevTools. Try to read the session cookie via document.cookie, confirm it is hidden.
Write a test that simulates session fixation: set a cookie manually before login, then verify the post login cookie has a different ID.

Bridge to rung 3:
You now know how to keep someone logged in safely. But you have introduced two attack surfaces that deserve their own reckoning. First: even though HttpOnly hides the cookie from JavaScript, a sufficiently severe XSS attack can still make authenticated requests on the user's behalf, the attacker does not need to read the cookie to abuse the session. Second: even though reduces CSRF exposure, it does not eliminate it entirely, and your app may have legitimate cross site contexts that require. Rung 3 builds the explicit threat model: what exactly can XSS do (and can it do anything with HttpOnly cookies?), what exactly can CSRF do (and what stops it?), and why the storage choice, HttpOnly cookie vs localStorage, is a tradeoff between two different failure modes, not a free lunch.


Part 7. Threat Model Xss Csrf.

Lesson 3, The Threat Model: XSS, CSRF, and Where Credentials Live.
You can't choose where to put a token until you know who's trying to take it.

Tier: Novice Lesson handle: A one page threat model comparison table of token in HttpOnly cookie vs token in localStorage across XSS exposure, CSRF exposure, required mitigation, and failure if missing, ending with a default recommendation and the condition that would change it.

Intuition.

Picture your web app as a house. Inside that house, valuables are lying around: a session token in a drawer (localStorage), a key hanging by the front door (a non HttpOnly cookie), whatever. Now imagine two completely different kinds of criminal.

The XSS attacker is a thief who gets inside your house. They don't pick your lock from outside. They trick you into letting them in, maybe by slipping a note into a book you trusted, or by hijacking a helper you already invited. Once they're inside and standing in your living room, they can read every sticky note on your desk, look in every open drawer, photograph every document lying flat on the counter. They have the run of the place. Anything your JavaScript can read, they can read. The session token you stored in localStorage? They just JSON.stringify'd it and sent it to their server. The cookie you forgot to mark HttpOnly? Same result. The thief is inside, and they're walking around your origin.

The CSRF attacker never sets foot in your house. They don't need to. They know your loyal butler, the browser, follows a simple rule: whenever the butler is asked to deliver a letter to a particular address, he automatically attaches all the credentials for that address, no questions asked. The CSRF attacker sends you a cleverly written letter (a forged cross site request). You open it, maybe just by viewing a page, maybe by clicking something innocent looking, and the butler dutifully carries the letter to your bank's server with your cookies already attached. The attacker never read your cookies. They never touched them. They just caused the butler to carry out an order that looked legitimate because it was wearing the right credentials.

These two criminals have almost perfectly opposite capabilities. The XSS thief can read credentials but needs to be inside your origin. The CSRF forger can cause authenticated requests but can't read anything. And the two main places people store tokens, localStorage and HttpOnly cookies, have almost perfectly mirrored defenses. One is immune to the thief; the other is immune to the forger. Understanding this mirror image is the entire point of this lesson.

What's actually happening.

XSS: the attacker who got inside.

Cross site scripting (XSS) is not really about "scripts from another site." It's about attacker controlled JavaScript executing in your origin. When that happens, the same origin policy, the browser's primary isolation mechanism, offers no protection, because the malicious code is already running at your origin. From the browser's perspective, it's your code.

There are three traditional variants, which differ in where the attacker payload is stored and when it runs:

Reflected XSS puts the payload in a URL parameter. A victim clicks a crafted link; the server reflects the input back into the HTML response without proper encoding; the browser executes it. The attack is one shot: it only runs for that request.

Stored XSS (also called persistent XSS) puts the payload in a database. An attacker submits malicious content, a forum post, a profile bio, a product review, that the server faithfully stores and later renders to other users. Every person who views that content executes the attacker's script. This is the high value variant because the attack persists and runs against many victims.

DOM based XSS never goes through the server at all. The payload lives in the URL fragment or some other client side source (like window.location.hash), and vulnerable JavaScript on the page reads it and writes it to the DOM without sanitization. The server's logs don't show anything unusual, which makes it harder to detect.

In all three variants, the relevant question for token storage is the same: once the attacker's JavaScript is running in your origin, what can it reach? It can reach anything your own JavaScript can reach. works just as well from attacker code as from yours. document.cookie exposes every cookie that isn't marked HttpOnly. A fetch call to your API will be sent with whatever headers or cookies are normally attached. The attacker can read, exfiltrate, and replay.

Exfiltration is the key word. The attacker's payload typically looks something like: steal the interesting strings, make an outbound request (an image src attribute, a fetch to an attacker controlled server, a WebSocket) carrying those strings, and optionally plant a backdoor script for persistence. All of this happens in milliseconds, invisibly, before the user has any idea.

Once attacker JavaScript runs in your origin, it reads whatever your own JavaScript can reach, then quietly ships it out.

The severity of XSS depends enormously on what's reachable. If the attacker can steal a long lived token from localStorage, they have a window of persistent impersonation. If they can only trigger actions (because the real credential is in an HttpOnly cookie they can't read), the damage is bounded to what actions they can cause during the victim's session, serious, but meaningfully narrower.

CSRF: the attacker who forged the order.

Cross site request forgery (CSRF) exploits the browser's automatic credential attachment behavior. Cookies are scoped to a domain and path; the browser attaches matching cookies to every request to that domain, regardless of which page triggered the request. This was a design choice that made the web convenient, you can embed an image from a site, link to it, make forms that POST to it, but it has the side effect of making cross origin requests carry the victim's authentication.

A classic CSRF attack looks like this. The victim is logged into bank.example.com and their session cookie is live. They visit evil.example.com, which contains a hidden form or an auto submitting page that fires a POST to. The browser attaches the victim's session cookie because the request goes to bank.example.com. The server receives what looks like an authenticated transfer request from the legitimate user and processes it.

The attacker never read the cookie. They couldn't, the response from bank.example.com is blocked by the same origin policy; cross origin reads are prohibited. All they did was cause a state changing request to ride the victim's existing credentials. This is why CSRF is sometimes described as a confused deputy attack: the browser (the deputy) is confused into using the victim's authority on the attacker's behalf.

The forger never touches the credential, they just get the butler to deliver a forged letter with it already attached.

CSRF only works for cookies (and other credentials the browser attaches automatically, like HTTP Basic auth). It does not work for tokens stored in localStorage, because nothing automatically attaches a localStorage value to outgoing requests. Your JavaScript has to explicitly read the token and put it in a header like. An attacker's forged cross origin form POST doesn't get to set custom headers, that's blocked by CORS and the same origin policy. So a localStorage stored token is completely immune to classic CSRF: the attacker's forged request simply doesn't carry the credential.

The storage tradeoff laid out.

Here is the core tension in one sentence: HttpOnly cookies resist XSS but are exposed to CSRF; localStorage resists CSRF but is fatally exposed to XSS. Neither is universally safer. Each trades one attack surface for the other.

The two storage options are near perfect mirrors: each is immune to exactly the attack the other is exposed to.

HttpOnly cookies:
The HttpOnly attribute tells the browser not to expose the cookie to JavaScript. document.cookie won't show it. Neither will any XSS payload running in the page. The credential lives in a part of browser storage that your JavaScript, and therefore attacker JavaScript, can't reach.
However, the browser still attaches the cookie to cross origin requests when the CSRF conditions are met. The XSS thief can't steal the cookie, but the CSRF forger can still cause it to be sent.
Mitigation path: add the SameSite attribute (more on this in a moment) and implement an anti CSRF token (also called a synchronizer token or double submit cookie). These are well understood, well supported mitigations. They add a bit of complexity but they work.

localStorage:
localStorage values are never automatically attached to requests. A cross origin attacker cannot trigger their inclusion in any request. CSRF is a non issue by construction.
However, any JavaScript running in your origin can call. XSS gives an attacker full, direct access to every token you've stored there. They can steal the token, exfiltrate it, and use it from another machine entirely. The session theft is persistent and completely out of band, your server has no idea the token left the browser.
Mitigation path: there is no real mitigation. CSP reduces the probability of XSS, and output encoding reduces injection vectors, but these are imperfect defenses that you cannot guarantee. If XSS happens and a token is in localStorage, that token is compromised. The attacker doesn't even need to keep running in your page; they have the credential and can use it forever (until expiry).

Why "JWT in localStorage" is the wrong default.

A common pattern promoted by many tutorials goes like this: receive a JWT from your login endpoint, store it in localStorage, attach it as a Bearer token on every API request. This is CSRF immune by construction, which is nice. And JWTs look trustworthy because they're signed, the server can verify the signature hasn't been tampered with.

But here's the thing: signing a JWT doesn't help when it's stolen. A JWT is a bearer token. Whoever holds it can use it. The signature just proves the issuer granted it; it says nothing about whether the current holder is the intended recipient. If an XSS attacker reads your JWT from localStorage and sends it from their own machine, the server verifies the signature, sees a valid token, and serves the protected resource. Your app has been compromised for the lifetime of that token.

The practical question is: which attack are you better equipped to mitigate, CSRF or XSS? With cookies, CSRF is a known problem with well tested solutions. With localStorage, XSS becomes a catastrophic credential theft problem with no reliable post hoc mitigation. Given that XSS is one of the most common vulnerability classes in web applications, this is a bad trade. You are exchanging a well mitigated attack (CSRF) for a catastrophic one (token theft via XSS) in exchange for slightly simpler implementation.

SameSite: a significant improvement, but not a complete defense.

The SameSite cookie attribute was introduced to directly address CSRF. It has three values: the cookie is only sent if the request originates from the same site as the cookie domain. Never sent cross site.: the cookie is sent on top level navigations (like clicking a link) but not on cross origin sub resource loads or form POSTs. This is the browser default in most modern browsers when SameSite is not specified.: the cookie is sent cross site, but requires Secure.

or on a session cookie substantially reduce CSRF risk. For many apps, they're enough. But there are important caveats:
still allows cookies on cross site GET navigations. If your app performs state changing operations via GET (which it shouldn't, but legacy code sometimes does), Lax is insufficient.
SameSite is a browser enforced defense. Older browsers without SameSite support (still a real world concern in enterprise environments) fall back to sending cookies freely.
If your auth flow involves cross site redirects (common in OAuth2 flows, which we'll examine in Rung 6), breaks those flows. Many real apps need Lax or more careful cookie management.

SameSite alone is not a complete CSRF defense for all apps. Anti CSRF tokens remain a robust complement, particularly for apps that need broad browser compatibility or have complex cross origin flows.

Defense in depth.

The right posture is not to pick one storage mechanism and assume you're safe, it's to layer multiple defenses so that no single failure is catastrophic.

For a cookie based auth flow:
Mark cookies HttpOnly to remove JavaScript access.
Mark cookies Secure so they only travel over TLS.
Set (or Strict if your flow allows it) to reduce cross site sending.
Implement an anti CSRF token for state changing requests.
Deploy a meaningful Content Security Policy (CSP) to reduce the XSS attack surface.
Apply output encoding rigorously throughout your templating to prevent injection.

For a localStorage based flow (if you must use it, and sometimes you must, for example in native like SPAs with complex cross origin API needs):
Deploy the strongest CSP you can maintain. This won't prevent XSS entirely but limits what injected scripts can do.
Keep token lifetimes short, so a stolen token degrades quickly.
Use refresh token rotation so that a stolen refresh token can be detected and revoked.
Accept that the XSS risk is elevated and harden your app's injection surface accordingly.

The real professional skill here is not memorizing "cookies good, localStorage bad", it's being able to sit with a specific app, identify its threat model, and name the tradeoff you're making.

The spectrum: not a binary.

Apps exist on a spectrum of XSS exposure and CSRF exposure. An app that:
Renders mostly static HTML with no user generated content has lower XSS risk.
Has no state changing cross origin flows has lower CSRF risk.
Serves many users who submit and view content has high XSS risk.
Supports third party embeds, OAuth flows, or cross domain features has complex CSRF considerations.

A very tight, server rendered app with no user content and HttpOnly cookies plus can have a genuinely strong security posture with minimal complexity. A complex SPA that renders user markdown, embeds third party widgets, and talks to cross origin APIs faces a very different surface and needs a more layered approach.

The answer to "which storage should I use?" is always: "tell me more about your app."

The workflow (copy this).

Use this process whenever you're evaluating or revisiting your app's token storage strategy.
Name what you're storing and where. List every credential or token your app holds in the browser: session cookies, access tokens, refresh tokens, CSRF tokens. For each, note its current storage location (cookie with which attributes, localStorage, sessionStorage, in memory JS variable).
Assess your XSS surface. Does your app render user supplied content? Do you use a templating engine, and is auto escaping on? Do you import third party scripts? Are any scripts loaded over HTTP (mixed content)? Do you have a CSP? Rate your XSS surface: low, medium, high.
Assess your CSRF surface. Do you have state changing endpoints? Are they reachable via GET? Do your auth cookies carry SameSite? Do you have an anti CSRF token in place and validated server side? Do you have cross origin flows (OAuth redirects, embedded iframes, third party POSTs)?
Map attack to storage. For each storage location: if XSS fires, what credential is reachable? If CSRF fires, what credential is auto attached? What is the worst case outcome in each scenario?
Name the mitigations you have. For cookies: HttpOnly yes / no, Secure yes / no, SameSite value, anti CSRF token yes / no. For localStorage: CSP header yes / no, output encoding enforced yes / no, token TTL.
Name the mitigations you're missing. Be honest. Missing HttpOnly on a cookie storing a token is a critical gap. Missing an anti CSRF token on a cookie based app with state changing POSTs is a critical gap. Missing CSP on a localStorage based app is a significant gap.
State your default recommendation and its one flip condition. Something like: "We use HttpOnly session cookies with SameSite=Lax and a synchronizer CSRF token on all POSTs. We would reconsider this default if we needed to support cross origin API consumers that can't share our cookie domain."
Document it. The artifact below is your deliverable.

Produce the artifact.

Copy this template and fill in the cells for your specific app. The blank cells are prompts, fill them before merging any auth related PR.

Pitfalls.

Pitfall 1: "We use cookies, so we're safe from XSS."
The tell: your app has HttpOnly on the session cookie, but you also store a separate access token or user object in localStorage, "just for convenience." That token is fully accessible to XSS. Marking one thing HttpOnly doesn't protect everything else.
Fix: audit every piece of auth adjacent data in client storage. localStorage, sessionStorage, non HttpOnly cookies, all of it. If XSS fires, the attacker walks through the whole house, not just the room you locked.

Pitfall 2: "We use localStorage, so we're safe from CSRF."
The tell: the team chose localStorage to avoid the "complexity of CSRF tokens" and now treats CSRF as a solved problem. Meanwhile, XSS risk receives minimal attention, no CSP, liberal use of innerHTML, third party scripts loaded without integrity checks.
Fix: recognize that CSRF immunity in localStorage is a narrow tradeoff. You've traded a well understood mitigatable attack for a catastrophic unmitigatable one. Double down on XSS defenses: CSP, output encoding, no dynamic HTML construction from user data, subresource integrity on third party scripts.

Pitfall 3: "The JWT is signed, so it's safe in localStorage."
The tell: someone explains that the JWT "can't be tampered with because it's signed," as justification for localStorage storage. This confuses integrity (the token hasn't been modified) with confidentiality and bearer semantics (anyone who holds the token can use it).
Fix: understand the bearer token model. The signature proves the server issued the token with those claims. It does not prove that the current sender is the original recipient. A stolen JWT is still a fully valid JWT. XSS token theft from localStorage is not mitigated by signing.

Pitfall 4: "SameSite alone is enough CSRF protection."
The tell: the team deployed and removed all anti CSRF token logic. No fallback for older browsers. OAuth callback URLs are GET requests that set state. Cross site embedding is used.
Fix: treat SameSite as a valuable defense in depth layer, not a complete CSRF solution. Keep anti CSRF tokens for any app that needs to support broad browser compatibility or has complex cross origin flows. Lax still allows cross site GET navigation, which matters if you have state changing GETs.

Pitfall 5: "Our CSRF token is in the form, it's validated."
The tell: a CSRF token is generated per session and embedded in every form as a hidden field. However, the server side validation code was never actually wired up, it checks for the field's presence but not its value. Or the token is the same across all sessions.
Fix: test CSRF protection explicitly. Make a cross origin request without the CSRF token and verify the server rejects it with a 403. Make a request with a wrong CSRF token value and verify rejection. A CSRF token that isn't actually validated server side is decorative.

Pitfall 6: "CSP will protect us from XSS."
The tell: the team deployed CSP as the primary XSS control and made the localStorage storage choice more casually as a result.
Fix: CSP is a meaningful defense in depth measure. It reduces the channels through which XSS can exfiltrate data and can block many injection attacks outright. But CSP is complex to configure correctly, a single or exception can undermine significant portions of the policy. Output encoding at the rendering layer is a more fundamental defense. Treat CSP as a second line, not a first.

Terms used.
XSS (Cross site scripting): An attack where attacker controlled JavaScript executes within a victim's browser origin, granting access to everything that origin's scripts can reach, including localStorage, non HttpOnly cookies, and the ability to make authenticated requests.
CSRF (Cross site request forgery): An attack where a malicious page causes a victim's browser to make a state changing request to another site, riding the victim's automatically attached credentials (cookies). The attacker never reads the credentials; they only cause them to be used.
Origin: The combination of protocol, hostname, and port that defines a browser security boundary (e.g., ). Same origin policy restricts cross origin reads; CSRF exploits the fact that cross origin writes (requests) are permitted.
Bearer token: A credential that grants access to whoever presents it, without proving that the presenter is the intended recipient. JWTs used as auth tokens are bearer tokens. Possession equals access.
SameSite: A cookie attribute controlling whether the browser sends the cookie on cross site requests. Strict blocks all cross site sending; Lax allows cross site top level navigations; None allows all cross site sending (requires Secure).
CSRF token (synchronizer token / double submit cookie): A secret value tied to a user's session and embedded in requests, which the server validates. Because a cross origin attacker cannot read your origin's cookies or DOM, they cannot forge a request that includes a valid CSRF token.
Content Security Policy (CSP): An HTTP response header (or tag) that tells the browser which sources of scripts, styles, and other resources are legitimate. A strong CSP can block injected scripts from loading or making outbound requests, limiting XSS damage.
localStorage: A browser provided key value store accessible to all JavaScript running in the same origin, with no expiry. Persistent across browser sessions. Not sent automatically with HTTP requests. Fully accessible to XSS.
Defense in depth: A security strategy that layers multiple independent mitigations so that failure of one layer does not immediately lead to compromise. No single control is relied upon to be perfect.
Exfiltration: The act of sending stolen data (like a token) out of the victim's browser to an attacker controlled server. Typically done via forged image URLs, fetch calls, or WebSocket connections from injected JavaScript.
Threat model: A structured analysis of who might attack a system, what they want, and how they could get it. In the context of token storage, it means asking: given my app's XSS and CSRF surface, which attack vector is most likely to succeed and most damaging?

Going deeper.

Read:
OWASP XSS Prevention Cheat Sheet, the canonical reference for output encoding rules per context (HTML body, attribute, JavaScript, CSS, URL). Read the "why" behind each rule, not just the rules.
OWASP CSRF Prevention Cheat Sheet, covers synchronizer token, double submit cookie, SameSite, and the tradeoffs between them in detail.
MDN's documentation on the response header, work through every attribute (HttpOnly, Secure, SameSite, Path, Domain, ) and understand what each actually does.

Practice:
Take an existing toy app (or build a trivial login form) and do a threat model pass using the workflow above. Fill in the artifact table for real. The exercise of writing down "CSRF surface: medium, we have state changing POSTs and no SameSite yet" forces clarity that abstract reading doesn't.
Set up a minimal CSP header on a local project and observe how the browser console reports violations. See how quickly becomes tempting, and why resisting it matters.
If you have access to browser developer tools, observe cookie attributes on a real login flow. Note which cookies carry HttpOnly and SameSite, and which don't. Guess what each cookie is for and whether it should be more restricted.

Bridge to Rung 4:
Rung 3 ends with a question that practitioners hit immediately: if localStorage is dangerous and HttpOnly cookies carry CSRF risk, why do so many tutorials recommend "store your JWT in localStorage"? The answer partly lies in a misunderstanding of what a JWT actually is and what its signature does and doesn't guarantee.

Rung 4 answers this directly. You'll decode a JWT's three parts, header, payload, signature, understand that it's signed but not encrypted (so anyone who reads it can see the claims), and learn how to verify one correctly. You'll also encounter two famous JWT vulnerabilities, and algorithm confusion, that arise specifically because developers assume "signed" means "secure" without understanding the verification algorithm. After Rung 4, you'll be equipped to make a fully informed decision about JWTs: not just where to store them, but whether the properties they provide match what your app actually needs.


Part 8. Jwt Anatomy And Verification.

Rung 4, JWT: What a Signed Token Actually Is.
Most developers can read a JWT but can't safely verify one: knowing how to decode the three parts is less than half the job, the other half is a strict verification checklist that closes the footguns vetted libraries were built to slam shut.

Tier: Novice Lesson handle: A decoded real JWT labeled part by part and claim by claim, plus an ordered verification checklist (expected algorithm becomes key becomes signature becomes exp/nbf becomes iss becomes aud) annotated with the attack each step prevents and the library chosen instead of hand rolled crypto.

Intuition.

Picture a government issued letter sealed in a special envelope. The envelope has a transparent window, you can read every word of the letter without opening it. Nothing inside is hidden. But stamped across the flap is a wax seal embossed with the sender's unique crest. If anyone tampers with the letter after it was sealed, changes a word, swaps the recipient's name, extends the expiry date, the wax seal cracks or the embossing no longer matches, and any trained official can spot the forgery instantly.

A JSON Web Token works exactly like that envelope. The payload, the part that says who you are, what your permissions are, and when the token expires, is readable by anyone who intercepts it, because it is encoded in base64url, not encrypted. There is no secret protecting the contents from being read. The signature is only there to prove that a specific party with a specific key produced those exact bytes, and that nothing has been changed since.

This has an immediate consequence that surprises a lot of developers: a JWT is not a safe place to store sensitive information. If you put a user's medical history, their plaintext password, or a private API key into a JWT payload, anyone who ever sees that token in a network log, a browser history entry, a server access log, or a JavaScript variable can read it without any key at all. The signature proves authorship and integrity, not confidentiality.

The second surprise is how easy it is to verify a JWT incorrectly. The token itself contains a header that tells you which algorithm was used to sign it. If you naively trust that header and use whichever algorithm it names, rather than pinning the algorithm you expect from your own configuration, you have handed an attacker the keys to forge tokens. The two most notorious footguns in JWT land, and algorithm confusion, both exploit exactly this trust. Vetted libraries close these holes by design; hand rolled verification code almost always leaves them open.

By the end of this lesson you will be able to decode any JWT, label every field, explain what the signature does and does not protect, and produce a strict verification checklist that names the attack each step prevents.

What's Actually Happening.

The three part structure.

A JWT looks like this in the wild:

Three base64url encoded segments separated by dots. The dots are the boundary markers. That's it. The whole format is.

The header decodes to a small JSON object that describes the token itself, its type and how it was signed:
alg names the signing algorithm. Common values are HS256, RS256, and ES256. We will cover what these mean shortly.
typ is almost always. It identifies the token type.
kid (key ID) is an optional but important hint: it tells the verifier which specific key was used to sign the token, so the verifier can look it up from a set of keys without trying them all. You will see this paired with JWKS endpoints in rung 8.

The payload decodes to the claims object, the actual data the token carries:

Claims are just key value pairs. Some are registered, meaning the JWT spec (RFC 7519) defines their names and semantics. Others, like role here, are custom claims your application adds for its own purposes. We will go through every registered claim in the list above.

The signature is not JSON. It is the raw output of the signing operation, itself base64url encoded. To produce it, the issuer takes the exact bytes of (the first two segments, as they appear in the token string), runs a signing algorithm over those bytes using a key, and appends the result as the third segment. To verify, you do the same computation over the same bytes with the appropriate key and check that the result matches. If a single character in the header or payload has been changed, the signature will not match.

This is why the structure is so elegant and so tricky: the signature covers the header too. Changing the exp claim in the payload breaks the signature. Changing the alg claim in the header also breaks the signature, unless the attacker has access to the signing key. We will return to this when we discuss the footguns.

The signature is computed over the header and payload bytes together, so tampering with either one breaks it.

Signed, not encrypted, and why that matters every day.

Base64url is an encoding, not encryption. It is a reversible mapping from binary bytes to URL safe ASCII characters. Any tool or one liner can decode it in milliseconds, with no key required. The payload of every JWT you have ever issued is readable right now by anyone who has a copy of the token.

The practical rules that follow from this:
Never put a password in a JWT. Not a hashed one, not a plaintext one.
Never put a private key, API secret, or internal system credential in a JWT.
Never put anything that would embarrass you or your users if read by a stranger.

If you need to transmit confidential data inside a token structure, the spec does define JSON Web Encryption (JWE), which actually encrypts the payload. But JWE is a separate, much less common format. When someone says "JWT" in practice, they almost always mean a signed only token, and the payload is plain.

The things JWTs are fine for: user identity assertions (sub, email), coarse role or scope claims, token metadata (exp, iss, aud). These are not secrets, they are structured claims that the recipient needs to make authorization decisions.

Symmetric vs asymmetric signing.

There are two fundamentally different ways to sign a JWT, and the choice between them has architectural consequences.

Symmetric signing (HS256, HS384, HS512) uses a single shared secret. The issuer uses the secret to produce the HMAC (Hash based Message Authentication Code), and the verifier uses the same secret to recompute it and compare. If the two match, the token is valid.

The, and numbers refer to the SHA hash variant used inside the HMAC, SHA 256, SHA 384, SHA 512. HS256 is the most common.

The implication: every party that needs to verify a symmetric JWT must hold the secret. If you have a single authorization server and a single API service and they are operated by the same team, this is fine. But if you want multiple independent services, or a third party service, to verify tokens without giving them the ability to forge new ones, symmetric signing breaks down. Anyone who can verify can also forge, because verifying and signing use the same key.

Asymmetric signing (RS256, ES256, and variants) uses a key pair: a private key to sign and a corresponding public key to verify. The signer holds the private key. Anyone can hold a public key copy, verify tokens with it, and confirm they came from the private key holder, but they cannot forge new tokens because they do not have the private key.
RS256 (RSA + SHA 256) uses RSA key pairs. RSA keys tend to be larger and slower to operate on than elliptic curve keys, but RSA is extremely widely supported across languages and runtimes.
ES256 (ECDSA + P 256 curve + SHA 256) uses elliptic curve key pairs. Shorter keys, faster operations, smaller signatures. ES384 and ES512 use larger curves.

For anything involving an external identity provider (Google, Auth0, Okta, your own IdP) or cross service token verification, asymmetric signing is the right default. The IdP publishes its public keys at a well known JWKS endpoint; any service can fetch those keys, verify tokens with them, and be confident that only the IdP's private key could have produced them. The private key never leaves the IdP.

For a tightly controlled single service setup where both the issuer and verifier are the same codebase, HS256 is simpler and not wrong, as long as the shared secret is strong and kept out of the codebase (environment variable, secrets manager).

The registered claims, one by one.

Every registered claim has a short three letter name because JWTs were designed to be compact for network transmission.

sub (subject): Who the token is about. Usually a stable user ID, not an email address, because email addresses change. In a system with multiple entity types, you might see namespaced subjects like or.

iss (issuer): Who issued the token. Usually a URL identifying the authorization server. The verifier should check that this value matches exactly what it expects. A token issued by a different issuer, even if it has a valid signature, should be rejected.

aud (audience): Who the token is intended for. Usually a URL or identifier for the service that should accept it. The verifier should check that its own identifier is listed in aud. A token issued for service A should not be accepted by service B, even if both services trust the same issuer and the signature is valid. Skipping this check is a real vulnerability class.

exp (expiration time): A Unix timestamp (seconds since epoch) after which the token must be rejected. The verifier must check that the current time is strictly before exp. Failing to check exp means tokens never expire from the verifier's perspective, a stolen token is valid forever.

nbf (not before): A Unix timestamp before which the token must also be rejected. Less commonly used, but useful for tokens that should activate at a future time, or as a defense against clock skew issues. The verifier checks that the current time is at or after nbf.

iat (issued at): The Unix timestamp when the token was created. This is informational, the spec does not require verifiers to act on it. But it is useful for logging, auditing, and implementing your own max age policies independent of exp.

Custom claims like role, email, permissions, or org id live alongside these in the same JSON object. There is no structural difference, they are just additional key value pairs the issuer chose to include.

Verification as a strict, ordered checklist.

This is the most important subsection in this lesson. Verification is not a single operation, it is a sequence of checks, and the order matters.

Step 1: Pin the expected algorithm.
Before you examine the token at all, decide from your own configuration which algorithm(s) you will accept. This is not read from the token. It is written into your code or configuration. If your IdP signs with RS256, your verifier accepts only RS256, period. Anything else is rejected immediately, no further processing.

Why first? Because the algorithm determines which key material you use for verification. If you let the token tell you the algorithm, an attacker can manipulate it.

Step 2: Select the key.
Using your pinned algorithm and, if present, the kid claim (which you may choose to trust for key lookup purposes, it is not a security boundary, just a hint), find the right key from your key store or from your pre fetched JWKS. If no key matches, reject.

Step 3: Verify the signature.
Run the algorithm over using the selected key. If the signature does not match, the token has been tampered with or forged, reject immediately.

Step 4: Check exp and nbf.
Compare current time against exp. If now = exp, the token is expired, reject. If nbf is present, check now = nbf. Allow a small clock skew tolerance (a minute or less) in your library configuration rather than implementing your own.

Step 5: Check iss.
Compare the iss claim against the exact issuer URL you expect. String comparison, no fuzzy matching. Reject if it does not match.

Step 6: Check aud.
Compare your service's identifier against the aud claim (which may be a string or a JSON array of strings). Reject if your identifier is not present.

Only after all six steps pass do you trust the claims in the token and act on them.

Any failed step rejects immediately, no further processing continues.

The footguns: alg:none and algorithm confusion.

These two vulnerabilities are famous enough to have been independently rediscovered in multiple production systems and CVEs. Both exist because naive implementations trust the token's header to determine verification behavior.

The JWT spec, in an early and now regretted decision, defined as a valid value meaning "this token is unsecured, no signature." The intent was for situations where the channel itself provides integrity guarantees. The effect in practice is that any system that naively reads alg from the header and acts on it will, when handed a token with, skip signature verification entirely.

An attacker who knows your system accepts tokens can take any token, decode the payload, change the exp to a date far in the future, change the sub to an admin user, re encode everything, append an empty signature (or no third segment), and present the result. If your verifier reads from the header and says "no signature needed, trusted," you have just granted the attacker admin access.

Fix: maintain an explicit allowlist of algorithms in your configuration. If the token's alg is not in your allowlist, reject before doing anything else. none should never appear in a production allowlist.

Algorithm confusion (RS256 verified as HS256)

This one is subtler. Suppose a server uses RS256 with an RSA key pair. The public key is, as the name suggests, public, it is published at a JWKS endpoint for anyone to download. The server's verification logic, written naively, reads alg from the token header, sees RS256, and verifies using the public key asymmetrically.

Now an attacker downloads the public key. They craft a token with in the header and the payload they want. They sign it using the RSA public key as if it were an HMAC secret (because HS256 is symmetric, it takes any byte string as the secret). They send this token to the server.

The server reads from the header. It knows its public key. It knows the public key is "the key for this token type." A naive implementation might then try to verify the token as HS256 using the public key bytes as the HMAC secret. The attacker computed the HMAC with the same bytes, so verification passes. Arbitrary token forgery.

The server let the token's own header pick the verification method instead of pinning it from config.

The fix is exactly the same as for: pin the algorithm in your configuration, not in the token. Never let the token choose its own verification algorithm. If you expect RS256, only ever run RS256 verification, regardless of what alg says.

Skipping aud

Less dramatic but just as real. If service A and service B both trust the same IdP, and tokens for service A do not have their audience checked by service A, then a token legitimately obtained for service B is also accepted by service A. This opens cross service token replay: an attacker who compromises service B (or simply registers as a user of service B) can use their legitimate token to call service A's APIs.

Not checking exp

A stolen token is valid forever if exp is never checked. This is rare in mature libraries used correctly, but custom or minimal implementations sometimes skip it. Check it.

Why this is library territory.

The checks above are not complicated to describe, but they are easy to implement badly. The subtle bugs are in the details: handling of the base64url padding edge cases, constant time comparison to prevent timing attacks during signature verification, correct handling of the aud claim when it is an array vs a string, correct Unix timestamp arithmetic with clock skew tolerance.

Every major language ecosystem has one or more mature, audited JWT libraries that handle these details correctly when configured properly. The key phrase is "configured properly", even a good library will exhibit the and algorithm confusion vulnerabilities if you call it in a mode that reads the algorithm from the token. You must pass your expected algorithm(s) as configuration, not let the token decide.

Use a library. Read its configuration docs. Specifically look for: how to pin algorithms, how to pass expected issuer and audience, whether clock skew tolerance is configurable. If the library's quick start example does not show you setting an expected algorithm, iss, and aud, it is incomplete documentation, not an invitation to skip those parameters.

The Workflow (copy this).

This is the step by step you follow when adding JWT verification to a service. It is technology agnostic, fill in your runtime's library names.

Step 1, Gather your configuration values before writing any code.

You need:
The expected algorithm (e.g., RS256). Get this from your identity provider's documentation or your own auth service's code. Write it down.
The expected issuer URL. Usually the base URL of your auth server.
The expected audience. Usually the identifier or URL of the service you are writing.
The key or key source. For asymmetric: your IdP's JWKS endpoint URL (preferred) or the raw public key. For symmetric: the shared secret, pulled from an environment variable or secrets manager, never hardcoded.

Step 2, Choose a vetted library.

Do not write your own verification logic. Find the recommended JWT library for your language/framework. Look at its GitHub stars and issue tracker. Confirm it is actively maintained. Read its README for whether it has had security audits or CVE fixes.

Step 3, Configure the library with your values from Step 1.

This looks different in every library, but you are always looking to set:
Allowed algorithms (an array/list, not a single string, some libraries allow multiple for key rotation transitions)
Expected issuer
Expected audience
Key material (inline or via a JWKS fetcher)

If the library has a "verify" or "decode" function that takes only the token string with no other configuration, you are probably using it wrong.

Step 4, Call verify, not decode.

Many libraries have both a decode function (which just base64 decodes with no verification) and a verify function (which does the full checklist). Always use verify. decode is for debugging and tooling, not for making authorization decisions.

Step 5, Handle the result, not the error.

A successful verification returns the claims object. Use those claims for your authorization decisions. An unsuccessful verification throws an error or returns an error type. Catch it generically, do not distinguish between "expired," "bad signature," and "wrong audience" in responses to callers, because that information can help an attacker understand what part of the forgery attempt failed.

Step 6, Log the meaningful claims, never the raw token.

When logging for audit or debugging, log sub, iss, aud, and exp from a successfully verified token. Never log the full token string, it is a credential, and logs are often less protected than your secrets store.

Produce the Artifact.

Below is the artifact for this rung: a decoded JWT annotated part by part, and a verification checklist annotated with the attack each step prevents. Copy this into your notes and fill it in for your own system.

Pitfalls.

Pitfall 1: Trusting the token's own alg header to choose the verification algorithm.

The tell: your verification code reads token.header.alg and passes that value to the library's verify function, or the library is called with no algorithm parameter and defaults to "whatever the token says."

Fix: find where in your code or library configuration the algorithm is specified and confirm it is set from your own config, not from the token. In most libraries this is a required parameter to the verify call or a configuration option on the verifier instance. If you cannot find it, read the docs again, you are missing it.

Pitfall 2: Storing sensitive data in the payload.

The tell: the JWT payload contains fields like password, ssn, credit card, private key, or any user data that would cause harm if read by an unauthorized party. You can confirm this by base64 decoding the middle segment of any token your system issues.

Fix: audit what you put in tokens. The payload should contain only the claims needed for authorization decisions (sub, role, scope, etc.) and token metadata (exp, iss, aud). If you need to transmit confidential data, keep it out of tokens and fetch it server side from a data store using the sub as a key.

Pitfall 3: Skipping the aud check.

The tell: your service verifies signatures and expiry but does not compare the aud claim against its own identifier. Often found in early stage systems where there is only one service and the developer did not anticipate expansion.

Fix: always configure the expected audience in your verifier, even in single service setups. It costs nothing and prevents a class of cross service attacks you will want protection from as soon as you add a second service.

Pitfall 4: Not checking exp.

The tell: tokens issued years ago are still accepted. Or: the verification call uses a decode function rather than a verify function, because the developer wanted "just the claims."

Fix: use your library's verify function. If you are in a context where you deliberately want to read claims from an expired token (for logging or debugging purposes only, not for authorization decisions), be explicit about it and never use the result to make access control decisions.

Pitfall 5: Implementing JWT verification from scratch.

The tell: your codebase contains custom base64url decoding routines, HMAC or RSA operations, and hand written claim comparisons for JWT verification.

Fix: delete it and use a maintained library. The risks of custom crypto code, timing attacks in signature comparison, off by one errors in base64 padding, subtle mistakes in the algorithm pinning logic, are not worth the lines of code saved. This is not a performance sensitive path; the correctness risk is the entire concern.

Pitfall 6: Reflecting the full token in logs or error responses.

The tell: server logs contain lines like or API error responses include the token the caller submitted.

Fix: log the outcome and the relevant claims (sub, iss, aud, exp) when a token is accepted. On rejection, log a reason code and timestamp. Never echo the token string anywhere outside a dedicated secrets or audit system, because logs are routinely accessible to more people and more systems than your secrets store.

Terms Used.

JWT (JSON Web Token): A compact, URL safe token format defined in RFC 7519, consisting of three base64url encoded parts (header, payload, signature) separated by dots.

Header: The first part of a JWT; a JSON object describing the token type and signing algorithm (alg, typ, optionally kid).

Payload: The second part of a JWT; a JSON object containing claims about the subject and token metadata. Encoded in base64url, readable by anyone, not encrypted.

Claims: Key value pairs in the JWT payload. Some are registered and defined by the spec (sub, iss, aud, exp, nbf, iat); others are custom to the application.

Signature: The third part of a JWT; the output of signing with a key using the named algorithm, base64url encoded. Proves authorship and integrity of the header and payload.

Base64url: A variant of base64 encoding that replaces with and with, and omits padding, making it safe for use in URLs and HTTP headers. It is an encoding, not encryption.

Signed vs encrypted: Signed means the contents are readable but tamper evident, the signature proves who produced the data and that it has not changed. Encrypted means the contents are unreadable without the key. A standard JWT is signed only.

HS256: HMAC SHA256. A symmetric signing algorithm, the same secret is used to both sign and verify. "Symmetric" means anyone who can verify can also forge.

RS256: RSA SHA256. An asymmetric signing algorithm, a private key signs, a corresponding public key verifies. Anyone with the public key can verify but not forge.

ES256: ECDSA with the P 256 curve and SHA 256. An asymmetric signing algorithm using elliptic curve cryptography; produces shorter signatures than RSA for equivalent security.

Symmetric vs asymmetric signing: Symmetric uses one shared key for both operations (HS256). Asymmetric uses a key pair: private to sign, public to verify (RS256, ES256). Asymmetric enables cross service and IdP verification without sharing signing capability.

exp (expiration time): A registered claim containing a Unix timestamp. Tokens must be rejected at or after this time.

nbf (not before): A registered claim containing a Unix timestamp. Tokens must be rejected before this time.

iat (issued at): A registered claim recording when the token was created. Informational; not verified by default but useful for auditing and custom max age policies.

iss (issuer): A registered claim identifying who issued the token. Verifiers must check this matches the expected issuer exactly.

aud (audience): A registered claim identifying who the token is intended for (string or array of strings). Verifiers must check that their own identifier is present.

sub (subject): A registered claim identifying who the token is about. Typically a stable, unique user or entity ID.

kid (key ID): An optional header parameter that hints which key from a key set was used to sign the token. Used to look up the right key from a JWKS endpoint.

alg:none attack: An attack where a token's alg header is set to, causing naive verifiers to skip signature verification entirely, accepting any payload.

Algorithm confusion: An attack where an adversary changes a token's alg header from an asymmetric algorithm (e.g., RS256) to a symmetric one (e.g., HS256), causing a naive verifier to attempt HMAC verification using the public key as the secret, which the attacker can compute, enabling token forgery.

Going Deeper.

Read:
RFC 7519 (the JWT spec), read the introduction and the claims registry section. You do not need to implement it; you need to understand the contract.
The security considerations appendix of RFC 7519 and the companion RFC 8725 ("JWT Best Current Practices"), RFC 8725 is short and is exactly the list of pitfalls in codified form.
Your chosen JWT library's documentation, specifically its configuration options for algorithm pinning, issuer, and audience. Any parameter you do not set explicitly is a decision the library makes for you.

Practice:
Take any JWT you have received (from an OAuth2 flow, a test login, or an online JWT generator) and manually decode the header and payload using base64url decoding in your terminal or browser console. Label every field.
Write the verification checklist from the artifact section for that specific token: what are the real expected values for alg, iss, aud? Which attack does each step prevent?
Find the JWT library for your primary language. Write a minimal verification snippet, not decode, verify, that pins the algorithm, sets iss and aud, and logs the sub of a valid token.

Bridge to Rung 5:

You now know how to decode and verify a JWT correctly. The next question is whether you should use JWTs at all, and if so, for what. Rung 5 is where the stateful/stateless debate lives. Server side sessions and JWTs are not just two implementations of the same thing; they have genuinely different failure modes. A session can be revoked instantly; a JWT cannot (without adding infrastructure that partially re introduces statefulness). Understanding JWT anatomy and verification as deeply as you now do is the prerequisite for that argument, because "just use short expiry" and "just add a denylist" are the two main responses to the revocation problem, and you cannot evaluate them without knowing what a JWT actually is and how it is verified.


Part 9. Sessions Vs Jwt Strategy.

Rung 5, Sessions vs JWT: Choosing a Server Side Auth Strategy.
The auth debate developers argue about most and understand least: stateful sessions and stateless JWTs solve different problems, and the fight between them is really a fight about where you park the revocation cost.

Tier: Intermediate Lesson handle: A decision memo picking an auth strategy for three concrete systems (server rendered monolith, microservices backend, mobile app on a shared API), each with the choice, revocation story, scaling story, and the one knowingly accepted risk.

Intuition.

Picture a hotel keycard system. When you check in, the front desk issues you a plastic card. That card has a random looking number printed on its magnetic stripe, it means nothing by itself. Every time you tap it against your door, the door's reader phones the front desk computer and asks: "Is card 4719 currently valid for room 312?" The front desk checks its database and answers yes or no. If the front desk wants to kick you out right now, because you've been throwing room service trays at other guests, a clerk deletes your entry in the database. The next time you tap, the door says no. Revocation is instant, total, and unambiguous. This is a server side session. The credential you carry is a meaningless opaque pointer. All the real state lives back at the front desk.

Now imagine a music festival with wristbands. You buy a ticket and the booth puts a wristband on your wrist, a physical band printed with your name, your access tier (general admission vs backstage), and a holographic expiry sticker that says "valid until 11 PM." Every gate attendant can look at your wrist and verify you're allowed in. They check the hologram, they glance at your tier, and they wave you through. Nobody calls a central office. The festival could have ten thousand gates scattered across a hundred acre site and every one of them works independently. This is a JWT. The credential carries all the claims. Any service that knows the signing key can verify it without any shared state.

Now here's the uncomfortable part of the wristband story. Say you bought a general admission wristband and resold your extra backstage wristband to a scalper on the way in. The festival discovers this at 8 PM. They cannot revoke that wristband. It says "valid until 11 PM" right there on the band. They could patrol and physically cut it off, but that only works if they can find the scalper in a crowd of ten thousand. What they can do instead is institute a denylist: someone at the backstage gate now has a tablet showing "wristband serial 8847 is banned." But now that gate is making a database call. The gate that was fully independent just became a session gate wearing a wristband costume.

This is the truth that gets buried in the JWT hype cycle: JWTs relocate the revocation problem, they do not remove it. If you need instant revocation, the user logs out, an admin bans an account, a token is stolen, you must add a mechanism outside the token itself. That mechanism has a cost. Sometimes that cost is lower than the cost of a session store. Sometimes it's higher. The choice between sessions and JWTs is really a conversation about where you want that cost to land, and what failure modes you're willing to accept.

What's actually happening.

Stateful sessions: identity lives on the server.

In a classic server side session, the authentication event produces a session record on the server. That record lives in some storage, originally in process memory, more commonly a database table or a fast in memory store like Redis. The server generates a random, unguessable session ID, a string that has no embedded meaning, and sends it to the browser in a header. The browser stores it and sends it automatically on every subsequent request.

When a request arrives, the server takes the session ID out of the cookie, looks it up in the session store, and fetches the associated identity and permission data. The request is then processed as that user. No signature to verify. No claims to decode. Just a database read.

The power of this model is revocation: destroying a user's session is a single delete or update in the session store. It takes effect on the very next request. If you want to force logout all active sessions for a compromised account, you delete or invalidate all rows belonging to that user. Done. Instant. The session ID in the user's cookie now points at nothing.

Revocation is a single row deletion, and it takes effect on the very next lookup.

The cost is the shared session store as a coordination point. A single server running its own in process session store works fine for a monolith. But as soon as you have two servers behind a load balancer, requests from the same user might hit different servers on different requests. If each server has its own in memory session store, those stores don't know about each other. You either need sticky sessions (the load balancer routes a given user to the same server every time, which hurts your ability to distribute load freely) or a shared session store (all servers read and write from the same Redis or database instance, which gives you a single coordination point and a new failure domain). Neither option is catastrophic, but both require deliberate architecture. The shared session store becomes a component you have to operate, monitor, back up, and scale.

There is also a subtle session lifecycle complexity. Sessions accumulate. Abandoned sessions, the user closed the tab without logging out, sit in the store consuming space until their TTL expires. You need to think about session cleanup, TTL tuning, and what you do when the session store is unreachable (fail open is dangerous, fail closed means an outage).

Stateless JWTs: identity travels in the token.

A JWT (JSON Web Token) is a signed, self contained package of claims. When a user authenticates, the server mints a JWT containing claims like sub (user ID), iss (who issued it), exp (when it expires), and whatever application specific data you need, roles, plan tier, tenant ID. The server signs this with its private key (for RS256) or a shared secret (for HS256) and hands it to the client. The client stores it somewhere and presents it on each request, typically in the header.

When any service receives the request, it verifies the JWT: check the signature, check exp, check iss, check aud. If all checks pass, the service trusts the claims without consulting any external store. Verification is a pure computation. No database round trip, no network call, no shared state required.

This is attractive in a microservices topology. You have a user service, an order service, a payment service, a recommendation service. With sessions, each service either needs to call a central session store or delegate auth checks to a dedicated service, adding latency and coupling. With JWTs, each service can verify independently. You deploy the public key to each service (or pull it from a JWKS endpoint), and from that point on each service handles auth autonomously.

The cost is revocation. A JWT is valid until exp. If the user logs out, you can delete the token from the client's storage, but if an attacker already copied that token, it remains valid. If an admin disables an account, any JWT that user holds continues to work until expiration. If you discover a privilege escalation bug and need to invalidate all tokens that carry an outdated role claim, you cannot. The token is signed and the claims are immutable.

Short lived tokens are the first order mitigation. If your access token expires in five minutes, the damage window from a stolen token is five minutes. This is tolerable for many threat models. The tradeoff is that five minute tokens expire aggressively, so you need a refresh token flow, a longer lived credential the client can use to obtain a new access token without re authenticating. This push revocation cost into the refresh token boundary: you can revoke refresh tokens (they're usually stored server side), so you can cut off the renewal pipeline even if an outstanding access token has a few minutes left on it.

Verification stays lookup free until the token expires, revocation lands on the refresh boundary instead.

The second mitigation is a denylist: a fast store (typically Redis) where you record revoked token IDs (jti claim) and check on each request. But now you're doing a Redis lookup on every request, and you've essentially rebuilt sessions using JWTs as the key. You've added the complexity of JWT verification on top of the complexity of a lookup store, getting the costs of both and the benefits of neither in terms of revocation.

The real spectrum: named hybrids between the poles.

The industry has converged on several middle ground patterns that are more commonly right than either pure pole.

Short lived access token + longer lived refresh token. The access token lives for minutes to a few hours and is validated by signature alone, no lookups. The refresh token lives for days to weeks and is stored server side (or checked against a server side record on each use). When the access token expires, the client exchanges the refresh token for a new access token. Revocation at the access token level requires waiting for expiry (or a denylist for the rare case); revocation at the refresh token level is instant. Most OAuth2 and OIDC implementations use this pattern. It pushes the per request lookup cost off the hot path and reserves lookup for the much less frequent token refresh event.

Denylist for sensitive operations. Rather than checking the denylist on every request, you only check it on operations that matter, password changes, payment initiations, permission changes. High traffic read requests pass on signature alone. This is a selective stateful check grafted onto a stateless baseline.

Hybrid stateless token referencing a light record. The JWT carries basic claims but also a reference to a server side record (a session or a user record) that holds the authoritative state (roles, flags, ban status). Services that need to trust only basic identity check the JWT signature. Services that need authoritative permission state fetch the record. This adds back a lookup for sensitive services while keeping the common case fast.

Shared session store with a fast read layer. Classic sessions but with Redis in front of the session store and read replicas to handle horizontal scale. This is sessions done right for a high traffic monolith or a small number of services that all trust the same session store.

System driven choice: what the architecture tells you.

There is no universally correct answer. There are architectures that favor one approach and failure modes you choose to accept.

Server rendered monolith with a single database. Sessions are almost always the right default here. You already have a database. A sessions table is trivial. Revocation is instant and free. You have no cross service token passing problem. The only scaling concern is if you grow to multiple servers, and at that point you add Redis for the session store, a well understood operation. The main reason developers reach for JWTs in a monolith is fashion, not engineering need.

Microservices backend with multiple independent services. JWTs (specifically short lived access tokens from an authorization server) start to shine here. Each service can verify independently. You avoid coupling every service to a central session store. The accepted tradeoff is that access tokens cannot be instantly revoked, you accept a short damage window (however long access tokens live) as the cost of avoiding per request shared store coupling. You close the refresh token boundary tightly.

Mobile app consuming a shared API. Mobile clients are public clients, they cannot keep a server side session of their own in any meaningful sense. JWTs with refresh tokens are the natural fit. The client stores the tokens (carefully, in the platform's secure credential store), presents the access token on API calls, and refreshes when it expires. The API server verifies JWT signatures with no per request lookup. Revocation works at the refresh token level.

These aren't the only three architectures in the world, but they illustrate that the choice is a function of the system's shape, not a philosophical stance.

The workflow (copy this).

Use this sequence when you need to commit to an auth strategy for a new system.
List your constraints explicitly. Write down answers to: How many servers will this run on? How many distinct services need to verify identity? What are the clients (browsers, mobile apps, other services)? What is the consequence of a compromised credential not being revocable immediately? Do you have an existing session store or database? What is your peak request rate?
Identify your revocation requirement. Ask: "If an admin disables this user's account at 2:14 PM, when is it acceptable for that user to still have access?" If the answer is "immediately", sessions (or a denylist on JWTs) are required. If the answer is "within five minutes", short lived JWTs with no denylist may be acceptable. If the answer is "within 24 hours", you have a lot of flexibility.
Count the service verification boundaries. If one service verifies identity, a centralized session store is manageable. If ten services independently verify identity, each one coupling to a central store starts to add latency and failure surface. More services push you toward self contained tokens.
Choose a strategy from the spectrum. Place yourself at one of these points: (a) server side sessions with a shared store; (b) sessions with a Redis read layer; (c) short lived JWTs with refresh tokens and no denylist; (d) short lived JWTs with a selective denylist on sensitive ops; (e) hybrid reference tokens. You do not need to invent something new.

The revocation requirement and the number of verifying services are the two questions that actually decide this, everything else is a variant.
Name your accepted failure mode explicitly. Write it down. "We accept that a stolen access token is valid for up to N minutes." Or: "We accept that our shared Redis session store is a single coordination point and if it fails, authentication fails." Or: "We accept that logout only removes the local token; a stolen token is usable until expiry." This is the most important step. If you cannot name a failure mode, you have not finished the decision.
Design the token or session lifecycle to bound your failure mode. Short access TTLs, refresh token rotation, session TTL settings, and graceful degradation on store unavailability are all tools for making your accepted failure mode as small as possible.

Produce the artifact.

Below is the template for the three system decision memo. Copy this, fill it in for your actual systems, and store it somewhere your team can find it, ideally alongside your architecture decision records.

Pitfalls.

Pitfall 1: Choosing JWT for a monolith out of fashion

The tell: you implement JWT for your single server Django or Rails app because everyone on the internet says JWTs are modern. Six months later, you discover you need real logout (users expect clicking "log out" to actually log them out), and you build a denylist table that you check on every request. Now you're doing a database lookup per request, which is what sessions do, except sessions do it with far less per request CPU overhead (no base64 decode, no JSON parse, no HMAC verify) and give you a simpler mental model.

Fix: default to sessions for monoliths. JWT is not an upgrade from sessions; it is a different tradeoff. If you have one service that already has a database, sessions are almost always the lower complexity choice.

Pitfall 2: Assuming JWT equals scalability with zero revocation cost

The tell: the architecture document says "we use JWTs so we don't need a shared state store", but the access tokens have a 24 hour TTL, and there's no denylist, and the security policy says compromised accounts must be locked immediately.

Fix: recognize that long lived JWTs with no revocation mechanism are only acceptable when the consequence of a credential being valid for its full lifetime after compromise is tolerable. For most applications, it isn't. Shorten TTLs. Add refresh token revocation. Name the failure mode you accept.

Pitfall 3: Long lived access tokens with no refresh mechanism

The tell: you issue access tokens with 7 day or 30 day expiry because you want to avoid the complexity of refresh tokens. Users stay logged in for weeks, you never see auth errors, and it feels clean.

Fix: long lived access tokens maximize the damage window on theft. They also mean you can't easily push out claim updates (new roles, changed permissions), the old claims ride in the token until expiry. Short lived access tokens with a refresh flow are the industry standard mitigation. The refresh flow adds a small amount of complexity; it buys you a damage window measured in minutes rather than weeks.

Pitfall 4: Ignoring the shared store failure domain when scaling sessions

The tell: you've moved from one server to three servers and you've set up a Redis session store. You've never tested what happens when Redis goes down. In production, Redis has a fifteen minute incident. Every single logged in user is logged out and cannot log back in for the duration.

Fix: treat the session store as a first class reliability concern. Plan for Redis unavailability explicitly: fail closed (auth fails during outage, safer, harder on users) or graceful degradation (short window of session data cached in process with a stale data risk). Use replication and health checks. Set appropriate Redis connection timeouts so a hung Redis doesn't cascade into your web servers stalling.

Pitfall 5: Never naming the accepted failure mode

The tell: the architecture document describes the token strategy but doesn't say what happens when a token is stolen or a session is hijacked. The team has a vague sense that JWTs are "more secure" or that sessions are "tried and true" without having thought through the actual risk profile.

Fix: write it down. "A stolen access token is usable for N minutes." "A leaked session ID is usable until the session TTL of N hours expires or until we detect and revoke it." Naming the failure mode forces the team to decide whether that window is acceptable for the system's threat model, and it forces the right conversations about TTL tuning and incident response.

Pitfall 6: Storing JWTs in localStorage without thinking through XSS

The tell: you store access tokens in localStorage for convenience, it's easy to read in JavaScript and survives page refreshes. The threat model section of your design doc doesn't mention XSS.

Fix: localStorage is readable by any JavaScript running on your origin. A single XSS vulnerability exfiltrates every stored token. For browser clients, HttpOnly cookies are the standard defense, they're sent automatically and can't be read by JavaScript. The tradeoff (revisited from rung 3) is CSRF exposure, mitigated by SameSite and CSRF tokens. Where possible, keep tokens out of JavaScript accessible storage. If you must use non cookie storage (e.g., a cross origin API where cookies won't fly), acknowledge the XSS exposure and invest heavily in Content Security Policy.

Terms used.
Stateful: a system design where the server holds meaningful state between requests (session records, user data) that subsequent requests depend on. Revocation is easy; shared state is the cost.
Stateless: a system design where each request carries everything needed for the server to process it independently, with no per user state on the server. Horizontal scaling is easy; revocation without additional mechanisms is impossible.
Server side session: the canonical stateful auth mechanism, the server creates a session record on login, issues an opaque session ID to the client (typically via a cookie), and looks up the record on each request. All identity state lives server side.
Self contained token: a credential (typically a JWT) that embeds all identity claims within itself and can be verified by any party with the signing key, without consulting any external store.
Revocation: the act of invalidating a credential before its natural expiry. Trivial for sessions (delete the record); requires extra mechanisms for self contained tokens.
Denylist (token): a server side list of token identifiers (jti values) that have been explicitly invalidated. Checked on each request to catch revoked tokens that haven't yet expired. Adds back a lookup cost, making stateless tokens partially stateful.
Access token: a short lived credential (often a JWT) presented with each request to prove the bearer's identity and permissions. Intended to live for minutes to a few hours.
Refresh token: a longer lived credential used to obtain new access tokens without requiring the user to re authenticate. Typically stored server side (or checked against a server side record) to enable revocation.
Horizontal scaling: running multiple instances of a service in parallel to handle increased load. Sessions complicate horizontal scaling because session state must be shared across instances; stateless token verification scales horizontally with no additional coordination.
Sticky session: a load balancing configuration that routes a given client to the same server instance on every request, allowing in process session stores to work. Reduces load balancing flexibility and makes individual server failures more disruptive to affected users.
Shared session store: a single external data store (commonly Redis) that all server instances read and write for session data. Enables proper horizontal scaling of sessions but introduces a coordination point and a new failure domain.
TTL (time to live): the maximum lifespan of a credential, a session record, an access token, or a refresh token. After TTL, the credential is no longer valid regardless of explicit revocation. TTL tuning is the primary lever for bounding damage windows.
Opaque token: a credential (such as a session ID) that has no embedded meaning on its own; its validity and associated data must be looked up in a store. Contrast with a self contained token.
Token: broadly, any credential that represents an assertion of identity or permission. The term covers session IDs, JWTs, refresh tokens, and API keys depending on context.
Horizontal scaling: (see above)
Claims: the assertions embedded in a JWT, sub, exp, iss, aud, roles, permissions, tenant ID, etc. Claims are signed but (in a standard JWT) not encrypted; anyone can read them.

Going deeper.

Read:
The OAuth 2.0 Bearer Token spec (RFC 6750) and the Token Revocation spec (RFC 7009), even if you're not using OAuth2, these documents sharpen thinking about what it means to present and revoke tokens.
Your session store's documentation on TTL, replication, and eviction policies. Redis has multiple eviction modes; understanding them prevents surprise behavior when the store fills up.
Literature on the "logout problem" in stateless tokens, there are several published approaches (denylist, short TTL + silent expiry, user session version counter) and each has a named tradeoff.

Practice:
Write the three system memo from the artifact section for a real or hypothetical project you're working on. The act of writing "accepted failure mode" is often where the real clarity arrives.
Implement both patterns in a toy project: a simple Express or FastAPI app with server side sessions backed by a session table, and the same app with short lived JWT access tokens and a refresh endpoint. Observe the difference in logout behavior. Try revoking a credential immediately in each system.
Stress test your mental model: for each system you pick, write down the incident response playbook for "a credential was compromised." Sessions: delete the row. JWT with no denylist: wait for expiry, or add a denylist. This exercise surfaces whether your TTLs and revocation mechanisms are actually fit for purpose.

Bridge to Rung 6:
Everything on this rung assumed your application is issuing the credentials. But what happens when your users want to log in with Google, or your API needs to act on behalf of a user across services from a different company? Now the party issuing the token (Google's auth server) is separate from the party consuming it (your application). You need a protocol for delegated authorization, for one party to grant another party limited access on its behalf, without handing over a password. That protocol is OAuth2. Rung 6 covers the four OAuth2 roles, the authorization code grant from start to finish, and why "Login with Google" is not actually about authentication at its core.


Part 10. Oauth2 Roles And Grants.

OAuth2 Roles, Grants, and Why "Login with Google" Exists.
OAuth2 is not a login system: it is a delegated authorization protocol, and mistaking one for the other is the most expensive confusion in modern web auth.

Tier: Intermediate Lesson handle: A sequence diagram of the authorization code grant with all four roles and every redirect/exchange labeled (including state and scope), plus three sentences explaining the problem OAuth2 solves, why the code is exchanged server to server, and what confidential vs public clients changes.

Intuition.

Imagine you pull up to a fancy hotel in your own car. You hand the keys to a valet. But here is the thing, you do not hand over your house keys, your office keycard, and your gym locker combination along with the car keys. You hand over a valet key: a physically different key that unlocks the driver's door and starts the engine, but will not open the glovebox, will not open the trunk, and will not start anything in your house. The valet can do exactly one thing, move your car, and nothing else.

Now suppose you want to revoke the valet's access tomorrow. You just tell the hotel: "that key no longer works." You did not change your house locks. You did not reset your office card. The valet key was always a scoped, revocable delegation, separate from your actual credentials.

OAuth2 is the protocol that lets you build valet key systems on the web. Your user (the car owner) grants a third party application (the valet) limited access to a resource (the car) on their behalf, without ever sharing the actual password (the house keys). The scope of the access is explicit and narrow. The grant can be revoked without touching the underlying credential. And critically, the user authenticates to the service that holds the real keys (the hotel, acting as the authorization server), not to the valet at all.

When you click "Login with Google" on some app, you are not giving that app your Google password. You are handing it a valet key for a specific parking space: maybe just enough to see your name and email address. Google is the hotel. The app is the valet. You are the car owner. The valet never sees your house keys.

The year of confusion this lesson prevents: OAuth2 is not an authentication protocol. It says nothing about who the user is. It only says "this token is authorized to do these scoped things on behalf of this user." Authentication, the layer that proves identity, is the job of OpenID Connect (OIDC), which sits on top of OAuth2 and is the topic of Rung 7. Hold that thought.

What's Actually Happening.

The Problem OAuth2 Was Built to Solve.

Before OAuth2, the dominant pattern for third party integrations was catastrophically bad: you gave an app your actual username and password so it could act on your behalf. A fitness app wanted to read your Google Calendar? You typed your Gmail password into the fitness app. The fitness app now had full access to your entire Google account, forever, with no way to scope it, no way to revoke it without changing your password, and no way to audit which apps had it.

This is called the password antipattern (or credential sharing antipattern), and it had several compounding failure modes:
The third party app now stored your password (or a hash of it), another breach surface.
Revoking one app's access required changing your password, which broke every other integration.
There was no way to limit what the app could do once it had your credentials.
There was no audit trail: the provider (Google) could not tell the difference between you logging in and the fitness app logging in.
Phishing became trivial, every integration trained users to type their password into third party forms.

OAuth2 dissolves all of these at once. The user authenticates to the authorization server (Google) directly, in a browser context they control. They never type their password into the third party app. The authorization server issues a scoped, time limited access token that can be revoked independently without touching the user's password. The provider can now tell which app is making requests, what scope it requested, and when the grant was issued.

The Four Roles.

OAuth2 defines four roles that must be distinguished precisely, because every confusion in OAuth2 flows from conflating them.

Resource Owner, the entity who owns the data or can authorize access to it. Usually this is the human user. When you click "Login with Google," you are the resource owner authorizing the app to access some of your Google data.

Client, the application requesting access on behalf of the resource owner. Confusingly, "client" in OAuth2 does not mean "browser" or "frontend." It means the application as a whole, including its backend. The fitness app is the client. The client is what registers with the authorization server and receives credentials (client ID, possibly a client secret).

Authorization Server, the server that authenticates the resource owner, obtains their consent, and issues tokens. Google's auth infrastructure is an authorization server. Auth0, Okta, Cognito, and your own custom auth service can all play this role.

Resource Server, the server that hosts the protected resource (the actual data or API). The Google Calendar API is a resource server. It accepts and validates the access token the client presents. In many architectures the authorization server and resource server are run by the same organization, but they are logically distinct roles, and in federated architectures they may be physically separate services.

A single provider often plays both the authorization server and resource server roles (Google issues tokens and also hosts the Calendar API), but the distinction matters when you are building your own OAuth2 protected API: your backend API is the resource server, and it needs to validate tokens issued by some authorization server.

The Authorization Code Grant, End to End.

The authorization code grant is the cornerstone of OAuth2 and the only grant you should use for new applications in almost every case. Walk through it once carefully and the whole protocol clicks into place.

Step 0: Registration.
Before any flow happens, the client registers with the authorization server. It gets a client id (a public identifier, fine to embed in frontend code) and, for confidential clients, a client secret (treat this like a password, never expose it). The client also registers one or more redirect URIs, the exact URL(s) where the authorization server will send the user after they authorize or deny the request. The registration of redirect URIs is a critical security control; we will return to this in Pitfalls.

Step 1: The Authorization Request.
The user clicks a button in the client ("Connect with Google"). The client constructs an authorization URL and redirects the user's browser to it:

Key parameters, asking for the authorization code flow (not implicit).
client id, who is asking.
redirect uri, where to send the user back. Must match a registered URI exactly.
scope, what the client wants permission to do. Scopes are space separated strings that the authorization server defines. The user will see these on the consent screen.
state, a random, unguessable value the client generated and stored (in session or a cookie). This is CSRF protection; we cover it fully below.

Step 2: User Authentication and Consent.
The user is now on the authorization server's UI (Google's login page). Two things happen here:
The user authenticates to the authorization server (enters their Google password, completes MFA, etc.). Note: the user's password never goes to the client app.
The authorization server shows a consent screen: "YourApp is requesting access to your email and profile. Allow or deny?" The user consents (or denies, in which case the flow stops with an error redirect).

This is the moment that OAuth2's design achieves something profound: the authorization server is the only entity that ever sees the user's password. The client never touches it.

Step 3: The Authorization Code Redirect.
After consent, the authorization server redirects the user's browser back to the client's redirect uri with a short lived, single use authorization code in the URL:

This code is not an access token. It is a temporary, opaque ticket that can only be exchanged once and expires quickly (typically in seconds to a minute). It travels through the browser, which means it passes through browser history, HTTP referrer headers, and potentially logs. The design deliberately makes the code short lived and single use to limit the blast radius of interception.

The client's server receives this request. It immediately checks that the state value in the callback matches what it stored before Step 1 (CSRF validation, see Pitfalls).

Step 4: The Code Exchange (Back Channel).
This is the critical security step that distinguishes the authorization code grant from the (deprecated) implicit grant. The client's server makes a direct, server to server HTTP POST to the authorization server's token endpoint, it does not go through the browser:

The authorization server validates:
The code is authentic, unexpired, and has not been used before.
The redirect uri matches the one that was used in the authorization request.
The client id and client secret match a registered confidential client.

If everything checks out, the token endpoint responds with an access token (and usually a refresh token):

Why server to server? Because the code exchange happens over a direct HTTPS connection authenticated with the client secret, not through the browser. The access token never appears in a URL, browser history, or referrer header. An attacker who intercepted the code in transit (from the redirect URL) cannot exchange it without also having the client secret, which was never sent to the browser. This is the architectural insight that makes the authorization code grant so much stronger than implicit.

Step 5: Using the Access Token.
The client stores the access token (server side, in a session, ideally never in the browser). When it needs to call the resource server (e.g., Google Calendar API), it includes the token as a Bearer token in the Authorization header:

The resource server validates the token (by verifying a JWT signature or by calling the authorization server's introspection endpoint) and serves the response if the token has the right scope and has not expired.

The code travels through the browser, but the exchange for a token happens server to server.

Scopes: Least Privilege by Design.

Scopes are the mechanism OAuth2 uses to implement least privilege. When the client requests authorization, it specifies the scopes it needs. The user sees those scopes on the consent screen. The access token is issued with exactly those scopes (or a subset if the authorization server restricts them).

Scopes are defined by the authorization server and resource server together, they are not standardized by OAuth2 itself (though OIDC standardizes a few like openid, email, profile). A scope might be something like calendar.readonly, drive.file, repos, or. The resource server enforces scope claims on every request.

The lesson for developers: request the minimum scopes you actually need. Requesting overly broad scopes is not just bad practice, it expands your blast radius if the token is stolen, reduces user trust (users see aggressive scope requests and deny them), and may violate platform policies.

The State Parameter: CSRF Protection on the Callback.

The state parameter deserves its own section because it is often omitted and the consequences are serious.

Here is the attack without state. Mallory wants to access your account on YourApp. She starts an OAuth2 flow from her own browser, gets as far as generating an authorization URL, but does not actually visit it. Instead, she sends that URL to you (the victim), tricking you into clicking it. When you visit the authorization server and consent, your browser gets redirected to the callback URL with a code. But Mallory has engineered the flow so that the code corresponds to her authorization session. If YourApp's callback handler simply accepts any valid code and logs the user in, your browser just logged Mallory into your account on YourApp.

The fix is the state parameter:
Before redirecting to the authorization server, the client generates a random unguessable string and stores it bound to the user's session (in a session store, or in a cookie).
The client includes this value as state in the authorization request.
The authorization server echoes the state back in the callback redirect.
The client checks that the returned state matches what it stored. If it does not match, the callback is rejected.

Because Mallory cannot read your session cookie (same origin policy), she cannot know what state value your browser is expecting, so her crafted callback will fail validation.

Mallory cannot read the victim's session cookie, so she cannot forge the state value the callback checks against.

State validation is not optional. Many OAuth2 libraries do it for you, but verify that yours does, and that you are storing state bound to a session rather than globally.

Confidential vs Public Clients.

This distinction shapes the entire security posture of an OAuth2 integration.

Confidential clients are applications that can genuinely keep a secret, typically, a server side web application where the code runs on infrastructure you control. The client secret is stored as an environment variable, never shipped to the user's browser or device. A confidential client authenticates itself to the token endpoint with client id + client secret. This authentication step is what completes the security guarantee in Step 4 above: the code interception attack is neutralized because the attacker also needs the secret.

Public clients are applications that cannot keep a secret, single page applications running in the browser, or native mobile apps installed on a user's device. In both cases, any secret embedded in the application is accessible to anyone who can run the application or inspect its source. There is no server side component that can hold a client secret. For public clients:
The authorization code flow is still used, but the token endpoint request does not include a client secret.
This means code interception is a genuine threat, an attacker who intercepts the authorization code from the redirect could potentially exchange it.
The mitigation for public clients is PKCE (Proof Key for Code Exchange), which is the topic of Rung 7. PKCE dynamically proves that the entity exchanging the code is the same one that initiated the flow, without requiring a static shared secret.

Recognizing which type of client you have determines which security controls are available to you.

The one question can this client hold a secret decides which control seals the code exchange.

Why Implicit and Password Grants Are Discouraged.

The OAuth2 specification originally defined four grant types, and two of them, the implicit grant and the resource owner password credentials grant, were deprecated by the OAuth 2.0 Security Best Current Practice (BCP).

Implicit grant was designed for SPAs before PKCE existed. Instead of returning a code and having the client exchange it server to server, it returned the access token directly in the URL fragment after the redirect. The reasoning was that SPAs had no server to do the back channel exchange. The problem: the access token is now in the URL, visible in browser history, HTTP referrer headers, and accessible to any JavaScript on the page including third party scripts. There is no code exchange, so there is no opportunity to authenticate the client. With PKCE available and widely supported, there is no reason to use implicit for new applications.

Resource owner password credentials grant (password grant) asked the user to type their username and password directly into the client application, which would then post them to the authorization server to receive tokens. This reintroduces the password antipattern that OAuth2 was built to eliminate. There are narrow legacy use cases (a first party app that fully controls both client and authorization server), but the security BCP recommends against it for new work.

For any new OAuth2 integration: use the authorization code grant. For confidential clients, add the client secret. For public clients, add PKCE (Rung 7).

Grant Types by Client Type, A Spectrum.

Rather than a binary choice, think of this as a spectrum of trust and capability:

The client credentials grant (not covered in this lesson) is for machine to machine scenarios where there is no user involved, a backend service authenticating to another service. It does not involve a resource owner or consent screen.

The Workflow (Copy This).

Use this when designing or auditing an authorization code integration from scratch.

1. Identify your roles.
Write down explicitly: who is the resource owner (the user), what is the client (your app), what is the authorization server (Google/Auth0/your own), and what is the resource server (the API you want to call). If the same service plays multiple roles, name them separately anyway.

2. Determine client type.
Is your client confidential (server side, can store a secret securely) or public (SPA/mobile, cannot)? This determines whether you use a client secret and whether you need PKCE (Rung 7).

3. Register the client.
Register your application with the authorization server. Obtain a client id. For confidential clients, obtain a client secret and store it in a secret manager or environment variable, never in source code. Register all your redirect URIs. Be as specific as possible: full URL including scheme, hostname, port, and path. Never use wildcards.

4. Define your scopes.
List the exact scopes your application needs to function. Start with the smallest possible set. Consult the authorization server's and resource server's documentation for the specific scope strings they define.

5. Implement the authorization request.
When the user initiates the flow, generate a cryptographically random state value. Store it bound to the user's session. Construct the authorization URL with, your client id, your redirect uri, your scopes, and the state. Redirect the user's browser.

6. Implement the callback handler.
At your redirect URI:
Read the state from the callback. Compare it to what you stored. If mismatch or missing, reject the request.
If the callback has an error parameter, handle it gracefully (user denied, etc.).
Extract the code.

7. Exchange the code.
From your server, POST to the token endpoint with, the code, your redirect uri (must match exactly), and your client id + client secret (confidential) or PKCE verifier (public). Handle errors from the token endpoint explicitly.

8. Store and use the access token.
Store the access token server side (in session, not in the browser). Use it as a Bearer token in requests to the resource server. Store the refresh token securely for later use.

9. Plan for expiry.
Access tokens are short lived. Plan how you will detect expiry and use the refresh token to obtain a new access token. This is token lifecycle management (Rung 8).

10. Design for revocation.
Know how the authorization server supports revocation. When users disconnect the integration or log out, call the revocation endpoint. Do not just discard the token locally.

Produce the Artifact.

Your handle for this lesson is the sequence diagram below, plus three sentences. Annotate this diagram in your own notes/docs with your actual values.

Three required sentences:
OAuth2 solves the password antipattern by allowing a resource owner to grant a client scoped, revocable access to a resource server through an authorization server, without the client ever seeing the resource owner's credentials.
The authorization code is exchanged server to server (not in the browser) because that back channel request is authenticated with the client secret, so an attacker who intercepts the code from the redirect URL cannot exchange it without also possessing the secret.
Confidential clients (server side apps that can store a secret) authenticate the code exchange with a client secret, while public clients (SPAs and native apps that cannot) must use PKCE instead, a dynamic per flow proof that closes the same interception gap without relying on a static shared secret.

Pitfalls.

Pitfall 1: Treating the Access Token as Proof of Identity

The tell: your application reads the user's ID or email from the access token's payload (or from a JWT's sub claim issued by the authorization server) and uses it to authenticate the user, logging them in, creating their session, deciding who they are.

Fix: OAuth2's access token only says "this bearer is authorized to do these scoped things." It says nothing about who the current user is in a way the client can trust directly. For identity, you need an OIDC id token, a separate, specifically structured JWT that the authorization server issues as an authentication assertion. Reading user identity from an access token works until it does not, and the failure modes are subtle. This is exactly what Rung 7 covers.

Pitfall 2: Omitting or Not Validating the State Parameter

The tell: your authorization request does not include a state parameter, or your callback handler does not compare the returned state to what you stored before the redirect.

Fix: Generate a cryptographically random state value before every authorization request (at least 128 bits from a secure random source). Store it bound to the user's session (not globally). In the callback handler, validate state before doing anything else with the code. Return an error and do not proceed if validation fails. Some OAuth2 libraries handle this automatically, verify that yours does.

Pitfall 3: Loose or Unregistered Redirect URIs

The tell: your client registration uses a wildcard redirect URI (e.g., ), a prefix match, or multiple near duplicate URIs; or your callback handler accepts a redirect uri from a request parameter and forwards the user there after login.

Fix: Register the exact, full redirect URIs you need. Configure your authorization server to require exact match validation, no wildcard, no prefix, no partial match. Never redirect the user to a URL derived from request parameters. Loose redirect URIs enable authorization code interception via open redirect and are a common source of OAuth2 vulnerabilities documented in the security BCP.

Pitfall 4: Requesting Overly Broad Scopes

The tell: your application requests admin, write, or full access scopes when it only needs to read one resource type; or you request all scopes "in case we need them later."

Fix: Request the minimum scopes required for your current feature set. Scope requests are visible to users on the consent screen, broad scopes reduce trust and may cause authorization failures. If you need more scope later, you can request an incremental authorization. The principle is least privilege: an access token with a narrow scope limits the blast radius if it is stolen or misused.

Pitfall 5: Using the Implicit Grant for New Work

The tell: your authorization request uses (the implicit grant), or your SPA is receiving an access token directly in the URL fragment.

Fix: Migrate to with PKCE (Rung 7). The implicit grant puts the access token in the URL (visible in browser history and referrer headers) and provides no mechanism for client authentication. It was deprecated in the OAuth 2.0 Security BCP because PKCE gives public clients equivalent or better security without these exposures. No new OAuth2 implementation should use implicit.

Pitfall 6: Embedding a Client Secret in a Public Client

The tell: your SPA or mobile app source code, build output, or binary contains the client secret; or you ship a client secret in an environment variable that gets bundled into frontend JavaScript.

Fix: Recognize that any secret accessible to client side code or an installed app is not a secret. For SPAs and mobile apps, you are building a public client, use PKCE instead of a client secret. Audit your build pipeline to ensure that secrets used in server side code are not accidentally bundled into client side assets. If a client secret has been exposed, rotate it immediately.

Terms Used.
OAuth2, An authorization framework (RFC 6749) that enables a resource owner to grant a client limited, scoped, revocable access to a resource server through an authorization server, without sharing credentials.
Delegated authorization, The act of granting a third party permission to act on your behalf within a defined scope, without giving them your credentials. OAuth2 is the standard mechanism for delegated authorization on the web.
Resource owner, In OAuth2, the entity (typically the user) who owns the resource being protected and can grant or revoke access to it.
Client, In OAuth2, the application requesting access to a resource on behalf of the resource owner. Not the browser, the entire application, including its server component.
Authorization server, The server that authenticates the resource owner, obtains their consent, and issues tokens (access tokens, refresh tokens). Examples: Google's auth service, Auth0, Okta, Cognito.
Resource server, The server hosting the protected resource. It validates access tokens on incoming requests and enforces scope. Examples: Google Calendar API, your own backend API.
Authorization code grant, The OAuth2 grant type where the authorization server issues a short lived code to the browser, which the client then exchanges server to server for an access token. The recommended grant for almost all use cases.
Redirect URI, The URL registered with the authorization server where the user is sent after authorization (with the authorization code). Must be registered exactly and validated exactly on every request.
Authorization code, A short lived, single use opaque value returned to the client's redirect URI after user consent. It has no value on its own, it must be exchanged at the token endpoint for an access token.
Token endpoint, The authorization server's HTTP endpoint that accepts code exchange requests and issues tokens. The code exchange is a server to server back channel call, not a browser request.
Access token, A credential issued by the authorization server that the client presents to the resource server to access protected resources. Scoped to specific permissions and typically short lived.
Scope, A string representing a specific permission or capability the client is requesting. Scopes are defined by the authorization server and resource server. Examples: email, calendar.readonly, repos.
State parameter, A random, unguessable value included in the authorization request and stored by the client, then validated when it is echoed back in the callback. Protects against CSRF attacks on the OAuth2 callback.
Consent, The authorization server's UI step where the resource owner explicitly approves the client's scope request. A key security and transparency mechanism, the user sees exactly what they are authorizing.
Confidential client, An OAuth2 client capable of securely storing a client secret (e.g., a server side web application). Authenticates itself to the token endpoint with client id + client secret.
Public client, An OAuth2 client that cannot securely store a client secret (e.g., a SPA or native mobile app). Uses PKCE instead of a client secret for the token exchange.
Implicit grant, A deprecated OAuth2 grant type that returned the access token directly in the redirect URL fragment. Superseded by authorization code + PKCE for public clients.
Password grant, A deprecated OAuth2 grant type (resource owner password credentials) where the client collects the user's username and password directly. Reintroduces the password antipattern OAuth2 was built to eliminate.

Going Deeper.

Read:
RFC 6749 (the OAuth2 spec), read the introduction and the authorization code grant sections conceptually. Do not try to memorize parameters; read to understand the design intent.
The OAuth 2.0 Security Best Current Practice (BCP), the IETF document that deprecated implicit and password grants and formalized PKCE requirements. The introduction is accessible even if the full spec is dense.
The Threat Model section of the BCP in particular: it is a practical enumeration of the attacks OAuth2 flows face and the mitigations.

Practice:
Draw the sequence diagram from memory, all four roles, every redirect and HTTP call, including state, scope, and the server to server token exchange. If you can draw it cleanly, you understand the flow.
Build a minimal authorization code integration against a real provider (GitHub, Google) using your language of choice. Pay specific attention to: state generation and validation, the exact redirect uri match, and where the client secret lives.
Audit an existing integration: what grant type is it using? Is state validated? Are redirect URIs exact match registered? Are scopes minimal?

Bridge to Rung 7:
Rung 6 ends with a gap deliberately left open. The authorization code travels through the browser, in the redirect URL, before the server to server exchange. For confidential clients, the client secret seals this gap: an attacker with the code still cannot exchange it. But for public clients (SPAs, mobile apps), there is no client secret. That gap is exactly what PKCE (Proof Key for Code Exchange) closes, it gives public clients a dynamic, per flow proof without a static secret.

And there is a second gap this lesson deliberately avoided: OAuth2's access token says "authorized to do X" but does not say "this is Alice" in a way the client can cryptographically verify. Knowing who the user is, authentication, not just authorization, requires the id token that OIDC adds on top of OAuth2. Rung 7 brings both PKCE and OIDC together into a complete picture of the authorization code flow done right.


Part 11. Pkce And Oidc.

Rung 7, PKCE, OIDC, and Doing the Authorization Code Flow Right.
The authorization code grant has a soft spot exactly where it is most used, public clients: PKCE closes the interception gap, and OIDC adds real authentication on top of OAuth2's authorization only foundation.

Tier: Advanced Lesson handle: An end to end spec of a PKCE protected authorization code + OIDC login: how code verifier/code challenge are generated and used, what the openid scope and id token add, and the full id token validation checklist (JWKS signature, iss, aud, nonce), naming the attack PKCE prevents.

Intuition.

Imagine you need to mail a stranger a locked strongbox containing a secret. You are worried that someone might intercept the box in transit, pop it open, and steal the secret before it reaches you. One obvious defense: put a padlock on the box whose key never leaves your hands.

Here is the twist, you have to send the box through an untrusted courier before you even know who will try to intercept it. So you do something clever. The day before you ship the box, you mail the courier company a photo of the padlock, just the photo, not the key. The courier company writes that photo number on the outside of the box. When the box arrives at the other end and someone wants to exchange it for the secret contents, they have to prove they hold the actual physical key that matches the photo. A thief who snatched the box in transit can wave the box around all they like, but without the key they get nothing.

That is PKCE in one paragraph.
The strongbox is the authorization code that the provider redirects back to your app.
The padlock photo you sent ahead of time is the code challenge, a cryptographic hash of a random secret.
The key that never left your hands is the code verifier, the original random secret.
The courier company is the authorization server; it records the code challenge on the authorization request and demands the matching code verifier at the token exchange step.

An attacker who intercepts the authorization code during the redirect, through a malicious app registered to the same custom URL scheme, through a browser extension, through a compromised redirect URI, gets a useless box. The real client holds the only key.

Now add one more layer. OAuth2 was designed for delegated authorization, letting an app call an API on your behalf. It was never designed to tell the app who you are. An access token says "the bearer may call the Photos API." It says nothing about whether the bearer is Alice or Bob or a script running at 3 a.m. OpenID Connect fixes this omission by defining a second token, the id token, whose entire purpose is to make an authenticated identity claim. Think of the access token as a hotel key card (it opens doors, it doesn't name you) and the id token as a passport (it names you and the issuing authority vouches for the name).

Putting it together: PKCE makes the code exchange proof of possession so that the public client that started the flow is the only one that can finish it. OIDC makes the resulting login carry a cryptographically verifiable identity assertion. Together they turn the authorization code flow from "pretty good" into "actually correct."

What's actually happening.

The public client gap.

Rung 6 described the authorization code grant: the authorization server redirects the user back to your app with a short lived code, and your app exchanges that code for tokens at the token endpoint. This exchange requires a client secret to prove the app is who it claims to be, but only for confidential clients. A confidential client is a server side app that can keep a secret: it runs in an environment the end user never touches, so storing a secret there is meaningful.

A public client cannot keep a secret. A single page app ships its entire source to the browser; any secret embedded there is readable by anyone who opens DevTools. A native mobile app ships its binary; secrets embedded in binaries can be extracted with modest effort. Because neither can use a client secret, neither can prove to the token endpoint that the exchange request is coming from the legitimate application rather than an attacker who stole the authorization code.

The attack goes like this:
The legitimate SPA or mobile app redirects the user to the authorization server and registers a redirect URI.
The authorization server authenticates the user and redirects the authorization code back to that URI.
On mobile, the redirect URI is often a custom URL scheme (like ). Any app on the device can register to handle a given custom scheme. A malicious app registered to receives the authorization code instead of the legitimate one.
The malicious app sends the code to the token endpoint. Because there is no client secret check (public client), the server happily exchanges it for tokens.

This is the authorization code interception attack. PKCE was designed specifically to prevent it.

A public client has no client secret to check, so whoever's app catches the redirect can cash in the code.

PKCE mechanics.

PKCE, Proof Key for Code Exchange, adds a cryptographic binding between the authorization request and the token exchange. The binding is a one way function: you commit to a value on the way in, and you prove you knew the preimage on the way out.

Step 1, Generate the code verifier.
Before the app redirects the user, it generates a high entropy random string. The spec calls for at least 43 characters and at most 128 characters from an unreserved character alphabet. In practice you generate 32 random bytes and base64url encode them, giving you a 43 character string with strong entropy. This value is the code verifier. It is stored locally (in memory for SPAs, in the OS keychain or in memory for mobile) and never sent over the network until the exchange step.

Step 2, Derive the code challenge.
Compute. This is the code challenge. The transformation method is S256. There is a plain method (no hashing) that exists for legacy compatibility but should never be used because it provides no security, the challenge is the verifier, so an interceptor has everything they need. Always use S256.

Step 3, Include the challenge in the authorization request.
The redirect to the authorization server includes two extra query parameters:

The authorization server records these values alongside the pending authorization code.

Step 4, Receive the authorization code.
The flow proceeds normally. The user authenticates, the authorization server redirects back with the code.

Step 5, Exchange the code by proving possession.
The token endpoint request includes the code verifier:

The authorization server recomputes and compares it to the code challenge it stored in step 3. If they match, the exchange proceeds. If they do not match, because an attacker has the code but never had the code verifier, the request is rejected.

The intercepted code is useless without the verifier, and the verifier was never sent over the network at the interception point.

The verifier never crosses the network until the token exchange, which travels over TLS to the server directly, not through the browser redirect.

PKCE is now recommended for all client types, not just public clients. Even confidential clients benefit from the extra binding. The current OAuth 2.1 draft elevates PKCE from an optional extension to a required component of the authorization code flow.

Spectrums, not binaries: how strong is the protection?.

PKCE is strong when the code verifier is genuinely random and sufficiently long, and when the authorization server enforces that a challenge submitted with the authorization request must be satisfied at token exchange. It is weakened when:
The verifier is generated with a weak random source (predictable or low entropy).
The authorization server accepts the plain challenge method, letting an attacker who intercepts the authorization request also have the verifier.
The verifier is persisted insecurely (written to a log, stored in localStorage where an XSS payload could read it before the exchange completes).

PKCE addresses the redirect phase interception attack. It does not protect against a compromised authorization server, a stolen device with an active session, or token theft after issuance. Defense in depth still matters.

OAuth2 only authorizes, the identity gap.

This bears repeating because the mistake is made so frequently in production systems that it deserves its own section.

An OAuth2 access token answers the question: may the bearer call this API right now? It is issued by an authorization server and consumed by a resource server. Its claims, if it has any, describe the scope of permission. Its subject (sub) is typically present but the resource server is not the intended audience for identity decisions, it is the intended audience for authorization decisions.

When your application receives an access token after the user logs in, and you inspect the token's contents to learn who the user is, you are committing a category error. You are reading an authorization artifact as if it were an authentication artifact. The problems:
The access token's audience is the resource server (the API), not your application. If it is a JWT, the aud claim names the API, not you. Validating it as if it were meant for your app is semantically wrong.
Access tokens may be opaque strings, no JWT structure at all, in which case you cannot read anything out of them.
Even if the access token is a JWT containing a sub, the authorization server may rotate signing keys, change token formats, or issue the same sub value across different authentication contexts in ways that your application is not equipped to handle, because you are not supposed to be inspecting that token.
An attacker who obtains an access token intended for an API can present it to your "identify the user from the token" logic and potentially impersonate the user.

The right artifact for identity is the id token that OpenID Connect defines.

OIDC: layering authentication onto OAuth2.

OpenID Connect is a thin identity layer built on top of OAuth2. It defines:
A standard scope, openid, that signals "I want to authenticate the user, not just authorize API access."
A new token type, the id token, that contains claims about the authentication event.
A UserInfo endpoint where your application can fetch additional profile claims.
A discovery document  that lets clients find the provider's endpoints and JWKS URL without hardcoding them.
A standard set of parameters including nonce for replay protection.

When your application includes (optionally alongside other scopes like profile or email) in the authorization request, the authorization server, now acting as an OpenID Provider, issues an id token alongside the access token at the token endpoint.

Your application, in OIDC terminology, is the relying party (RP). You rely on the OpenID Provider to vouch for the user's identity.

The id token.

The id token is a JWT. Its payload contains a defined set of claims:
sub, the subject: a stable, unique identifier for the user within the issuer's namespace. This is the right field to use as a user identifier in your database.
iss, the issuer: the URL of the OpenID Provider that issued this token. Must match what you expect.
aud, the audience: your application's client id. Must match your client id exactly. This is what distinguishes the id token from the access token, the id token is explicitly addressed to your app.
exp, expiration timestamp. Reject expired tokens.
iat, issued at timestamp.
nonce, if you sent a nonce in the authorization request, it must appear here with the same value. This is replay protection, without it, an attacker who captures an id token from one flow could replay it in another.
auth time, when the user actually authenticated (distinct from when the token was issued).

The id token may also contain profile claims directly if the provider includes them, or they can be fetched from the UserInfo endpoint.

The nonce.

The nonce is a random value your application generates before the authorization request, just like the code verifier. Unlike the code verifier it is sent in plaintext in the authorization request (not hashed). The provider binds it into the id token. When your app receives the id token it checks that the nonce matches what it originally sent. This prevents an attacker from capturing a legitimate id token and injecting it into a different user's session, the nonce for the second session would be different and the check would fail.

Store the nonce the same way you store the PKCE code verifier, in short lived, session scoped memory (or a short lived HttpOnly cookie if you need it to survive a page reload), and discard it immediately after the check.

id token validation via JWKS.

Because the id token is a JWT, validating it means verifying its signature. The OpenID Provider signs id tokens with a key from its JSON Web Key Set (JWKS). The JWKS is a JSON document published at a URL that the discovery document advertises (typically something like ).

Each key in the JWKS has a kid (key ID) claim. The id token header also carries a kid. Your validation logic:
Fetch the provider's JWKS (cache it per the HTTP cache headers; re fetch on unknown kid).
Find the key whose kid matches the id token header's kid.
Use that key to verify the JWT signature using the algorithm specified in the token header.
Check iss matches the expected issuer.
Check aud contains your client id.
Check exp is in the future.
Check nonce matches what you stored.

Rung 4 covered JWT validation in detail. The additions here are: always validate aud against your client id (the issuer can serve many apps; an id token meant for a different app should be rejected), and always validate nonce.

Never skip the JWKS based signature check. Never accept an id token whose iss you do not recognize. Both checks are easy to add and protect against entire classes of confusion attack.

Any single failed check anywhere in the chain rejects the token, there's no partial trust.

The UserInfo endpoint.

The id token intentionally carries only the core authentication claims, it is supposed to be small because it travels in URLs and tokens. Profile data (name, email, avatar, phone number) belongs at the UserInfo endpoint. After validating the id token, your app makes a GET request to the UserInfo endpoint using the access token as a Bearer credential. The response is a JSON object of claims.

Note: you still use the access token to authorize the UserInfo API call, that is exactly what access tokens are for. But you use the id token to establish who the user is. These are two different artifacts doing two different jobs.

The complete picture: what each token does.

These roles do not blur. An access token is not evidence of who the user is. An id token should not be sent to APIs as a Bearer credential. A refresh token should never leave the backend.

The workflow (copy this).

This is the step by step for a PKCE protected authorization code flow with OIDC. Follow it in order.

Before you start: Load the provider's discovery document from. From it, read authorization endpoint, token endpoint, userinfo endpoint, and jwks uri. Cache these.

Step 1, Generate secrets.
Generate a cryptographically random code verifier: 32 random bytes, base64url encoded (no padding). Generate a random nonce: 16, 32 random bytes, base64url encoded. Store both in short lived session storage (memory preferred; a short lived HttpOnly session cookie is acceptable for page reload resilience).

Step 2, Derive the code challenge.
Compute. Method: S256.

Step 3, Build the authorization URL.
Compose a redirect to the authorization endpoint with:

Redirect the user's browser to this URL.

Step 4, User authenticates.
The authorization server handles authentication and consent. Your app waits.

Step 5, Receive the callback.
The authorization server redirects to your redirect uri with code and state. Validate state matches what you stored (prevents CSRF on the callback). Retrieve your stored code verifier and nonce.

Step 6, Exchange the code.
POST to the token endpoint:

(Confidential clients also send client secret or a client assertion; public clients do not.)

Step 7, Receive tokens.
The token endpoint responds with access token, id token, optionally refresh token, and expires in.

Step 8, Validate the id token.
(Full checklist in the next section.)

Step 9, Establish the session.
Extract sub from the validated id token. Look up or create the user in your database keyed on iss + sub (the combination is globally unique). Issue your own application session. Discard the nonce and code verifier, they are single use.

Step 10, Fetch profile if needed.
If you need profile claims not in the id token, call the UserInfo endpoint with the access token as a Bearer credential. Treat the response as supplemental; sub is still the authoritative identifier.

Produce the artifact.

This is the spec you hand to a reviewer, a teammate, or your future self. Fill in the provider specific values.

Pitfalls.

Pitfall 1: Skipping PKCE on public clients
The tell: a SPA or mobile app's authorization request URL contains no code challenge or code challenge method parameter.
Fix: Always generate a code verifier and code challenge before the redirect. Modern authorization servers will reject public client requests that lack PKCE; if yours does not, file that as a server misconfiguration. There is no legitimate reason for a public client to omit PKCE.

Pitfall 2: Using the access token to identify the user
The tell: your application decodes the access token's JWT payload and reads sub or email from it to know who is logged in, or your application sends the access token to your own backend to verify identity.
Fix: Use the id token to establish identity. The id token is addressed to your application (aud = your client id), carries a validated nonce, and is specifically designed for this purpose. Store iss + sub from the validated id token as your internal user key. The access token goes to APIs; the id token goes to your session logic.

Pitfall 3: Not validating the nonce, replay vulnerability
The tell: your id token validation code checks iss, aud, exp, and signature but does not check the nonce claim; or you do not generate a nonce at all.
Fix: Generate a cryptographically random nonce before every authorization request. Include it as a parameter. Validate that the id token carries the same value. Discard the stored nonce immediately after the check, it must not be reusable. Without nonce validation, a captured id token can be injected into a different session.

Pitfall 4: Not validating id token aud and iss
The tell: your validation code verifies the signature and expiry but treats any id token from a recognized provider as valid for your application.
Fix: iss must exactly match the expected issuer string. aud must contain your specific client id. An OpenID Provider may serve many clients; an id token issued to a different application is not valid for yours even if the signature checks out. An attacker controlling a different client registered with the same provider could craft a confusion attack if you skip aud validation.

Pitfall 5: Using the plain code challenge method
The tell: the authorization request includes, which means the code challenge is literally the code verifier, no hashing.
Fix: Always use S256. With plain, an attacker who intercepts the authorization request (before the redirect, visible in browser history or server logs) also has the verifier. S256 means the challenge is a one way hash, the verifier itself never appears until the token exchange, and by then it is being sent directly to the token endpoint over TLS, not through the browser.

Pitfall 6: Treating an opaque access token as a JWT
The tell: your code calls on the access token to read claims, without first verifying that it is actually a JWT.
Fix: Decide up front whether the access token from your provider is a JWT or opaque. Many providers issue opaque access tokens even when they issue JWT id tokens. An opaque access token has no readable payload. If you need user identity, use the id token or the UserInfo endpoint, never rely on the internal structure of the access token, which is an implementation detail of the authorization server that can change without notice.

Terms used.
PKCE (Proof Key for Code Exchange), an extension to the authorization code grant that binds the token exchange to the party that started the authorization request, by requiring proof of a secret that was committed (as a hash) upfront.
code verifier, a high entropy random string generated by the client before the authorization request. It is the secret that proves possession. It is never sent over the network at the point of interception (the redirect); only presented at the token endpoint over TLS.
code challenge, the hash of the code verifier, sent as a parameter in the authorization request so the server can verify possession later.
Proof of possession, a protocol property where the requester must demonstrate they hold a secret that was cryptographically committed earlier, not merely present a token they could have stolen.
Public client, an OAuth2 client that cannot maintain the confidentiality of a client secret: single page apps and native mobile apps. Because they cannot authenticate themselves to the token endpoint, PKCE provides the binding that a client secret would otherwise provide.
OpenID Connect (OIDC), an identity layer built on top of OAuth2. It defines the openid scope, the id token, the UserInfo endpoint, and a discovery mechanism. It answers "who is this user?", a question OAuth2 deliberately did not answer.
id token, a JWT issued by an OpenID Provider alongside (or instead of) the access token when the openid scope is requested. Its audience is the client application. It contains authentication claims: sub, iss, aud, exp, iat, nonce, and optionally profile data.
openid scope, the OAuth2 scope value that signals an OIDC request. Without it, the token endpoint returns only an access token. With it, the provider also returns an id token and makes the UserInfo endpoint available.
nonce, a random, single use value the client generates and includes in the authorization request. The OpenID Provider binds it into the id token. The client validates that the id token's nonce matches what it originally sent, preventing replay attacks.
UserInfo endpoint, an OIDC defined API endpoint, protected by the access token, that returns additional profile claims about the authenticated user. Used when the id token alone does not carry all the profile data your application needs.
JWKS (JSON Web Key Set), a JSON document published by a token issuer containing the public keys used to verify token signatures. Clients fetch the JWKS to validate id token signatures. Keys are identified by kid.
Claims, the key value assertions inside a JWT or UserInfo response. In OIDC, standard claims include sub, iss, aud, exp, iat, nonce, name, email, etc.
Relying party, in OIDC terminology, the application that relies on the OpenID Provider to authenticate the user. Equivalent to the OAuth2 client in most flows.
Access token vs id token, the access token authorizes API calls; it is addressed to the resource server. The id token asserts user identity; it is addressed to the relying party. They are different artifacts with different audiences and must not be substituted for each other.

Going deeper.

Read:
The OAuth 2.0 Security Best Current Practice (BCP) and the OAuth 2.0 for Browser Based Apps BCP (both from the IETF OAuth working group) describe why PKCE is now required for all clients and how to handle the specific challenges of SPAs, where to store tokens, how to handle iframes and silent refresh, and what the current best practice is for public clients in browsers. Read them conceptually; the normative language is dense but the reasoning is accessible.
The OpenID Connect Core 1.0 specification defines the id token, all standard claims, the UserInfo endpoint, and the validation algorithm. Section 3.1 (the basic flow) and Section 3.1.3.7 (ID Token Validation) are the most directly applicable to this rung.

Practice:
Write out the full id token validation steps from memory, without looking at this lesson. Then run a real PKCE + OIDC flow against a provider (Auth0, Okta, or any provider with a free tier), capture the id token with browser DevTools or a proxy, and manually decode and validate it. Confirm your nonce appears in the payload. Confirm aud is your client id.
Write a small function that takes an id token string, a JWKS endpoint URL, an expected issuer, and an expected client ID, and returns validated claims or throws. Cover all seven checklist items. Test it against a token where each check fails.

Bridge to Rung 8:
Issuing the id token and access token is only half the job. You now hold tokens that will expire, may be stolen, and need to be revoked when the user logs out or their device is compromised. Rung 8, Token Lifecycle: Refresh, Rotation, Revocation, and Logout, picks up exactly here: how short lived access tokens pair with refresh tokens, why refresh token rotation with reuse detection matters, how to handle the authorization server's signing key rotating under you (JWKS cache invalidation), and what real layered logout looks like when you have access tokens, refresh tokens, a server side session, and possibly an upstream IdP session all in play simultaneously. The move from "I know how to get tokens" to "I know how to manage tokens across their entire lifetime" is the step from good to robust.


Part 12. Token Lifecycle And Logout.

Token Lifecycle: Refresh, Rotation, Revocation, and Logout.
Issuing a token is the easy half: the lifecycle, how tokens age, renew, get stolen, and die, is where authentication security is actually won or lost.

Tier: Advanced Lesson handle: A full lifecycle design for one system: access token TTL with rationale, step by step refresh token rotation with reuse detection, JWKS fetch/cache/kid/rotation handling, and a logout sequence covering cookie clearing, refresh revocation, and SSO provider logout, including the stolen refresh token scenario.

Intuition.

Picture a train network that uses one time use paper tickets. Every time you board a train, you hand the conductor your ticket and they punch it. But instead of keeping the punched ticket, the conductor hands you a brand new one for your next leg of the journey, and tears the old one in half right in front of you. Your old ticket is now worthless. Only the new ticket in your hand can get you onto the next train.

This works smoothly as long as one assumption holds: each ticket can only ever be presented once. Now imagine a pickpocket lifts your ticket after the conductor hands it back to you, but before you board the next train. You've already got the new ticket, but so does the thief. At the next station, both of you show up with what looks like a valid ticket. The conductor doesn't know which of you is legitimate.

Here's the clever part. The conductor's rule is: if I ever see a ticket that I already punched, I don't just refuse this traveler. I assume the entire journey has been compromised. I cancel every ticket in this chain, the one you're holding, the one the thief is holding, all of them. The only way to board again is to start fresh at the ticket counter with proper ID.

That is refresh token rotation with reuse detection. Each refresh token is single use. Redeeming it invalidates it and issues a new one. If an old refresh token is replayed, one that was already redeemed, the authorization server treats it as a theft signal and revokes the entire token family. The attacker and the legitimate user are both kicked out simultaneously. A silent, months long compromise becomes a contained, detectable incident.

The access token, meanwhile, is more like a day pass. Once issued, it lets you through turnstiles for a short window, say, fifteen minutes, without anyone calling back to the ticket office. If it's copied and stolen, it works until it expires. The shorter that window, the smaller the blast radius. You can't revoke a day pass mid day (unless you're at a venue with real time lookups), so you keep the window short enough that losing one isn't catastrophic.

The rest of this lesson builds outward from that core picture: how asymmetric token verification works at scale, why logout is architecturally hard, and how to propagate a logout signal across an entire SSO ecosystem.

What's actually happening.

Short lived access tokens: containing the blast radius.

An access token is a bearer token. "Bearer" means exactly what it sounds like: whoever holds it, wins. There is no challenge response, no proof of identity, no device binding involved in the basic case. The resource server sees a valid signature and a non expired exp claim and it lets the request through.

That property is also the core problem. If a bearer token leaks, through a log file, a misconfigured error response, a compromised CDN, an XSS payload that exfiltrated it from memory, the attacker can impersonate the user until the token expires. There is no practical way for the resource server to know the token is in hostile hands, because the resource server deliberately does not maintain state about tokens. That is the whole point of stateless verification.

The only lever you have is TTL. A fifteen minute access token that leaks is usable for at most fifteen minutes. A twenty four hour access token is a full day of impersonation. The standard practice in well designed systems is access tokens measured in minutes, not hours. Typical values cluster between five and thirty minutes depending on how sensitive the resource is and how much network overhead another refresh costs.

Short TTLs mean clients need a mechanism to renew without forcing the user to log in again every fifteen minutes. That mechanism is the refresh token.

Refresh tokens: the long term credential.

A refresh token is a different kind of credential. It is not sent to resource servers. It goes only to the authorization server's token endpoint, for the sole purpose of getting a new access token. Because it never touches your API servers, it has a smaller exposure surface. It typically lives longer, hours, days, weeks, or until the user explicitly revokes it.

The classic architecture is:
User authenticates. Authorization server issues both an access token (short TTL) and a refresh token (long TTL).
Client stores the refresh token somewhere durable (an HttpOnly cookie, secure server side storage, or, on mobile, the OS keychain).
Client uses the access token for API calls until it expires.
When the access token is near expiry (or has expired), the client presents the refresh token to the token endpoint.
Authorization server verifies the refresh token, issues a new access token.
User never sees any of this. The session feels seamless.

Without rotation, this is still an improvement over long lived access tokens, but it introduces a new attack surface. A stolen refresh token can silently mint access tokens indefinitely, for as long as the refresh token's own TTL holds. The user might not notice for weeks.

Refresh token rotation with reuse detection.

Rotation adds one rule to the exchange in step 4 above: when the client redeems a refresh token, that refresh token is immediately invalidated, and the authorization server issues a new refresh token alongside the new access token. The client must store the new refresh token and discard the old one.

This alone is a security improvement, it limits each refresh token's window of usefulness. But the real power is reuse detection.

Every refresh token belongs to a token family. The family is the chain of tokens that descend from the original login event. The authorization server tracks, for each refresh token: whether it has been redeemed, and if so, which new refresh token was issued in its place.

When a refresh token arrives at the token endpoint, the server checks:
Not yet redeemed: Normal. Invalidate this token, issue new access + refresh token, return them. Done.
Already redeemed: Abnormal. This token was already used. Either the legitimate client is sending an old token (a bug), or an attacker is replaying a token they stole after the legitimate client had already used it. The authorization server cannot distinguish these cases, so it takes the conservative action: revoke the entire token family. Every refresh token in this chain, including the one the legitimate client is currently holding, is invalidated.

From the user's perspective, their next request will fail, and they will be prompted to log in again. Annoying, but far better than silent, indefinite compromise. The attacker is also kicked out simultaneously.

Redeeming an already spent refresh token is treated as a theft signal, not a bug, the whole family dies at once.

The practical implication: you need to store enough family metadata server side to implement this. A pure stateless approach cannot do reuse detection, because you need to know whether a given refresh token has already been spent. Some implementations use a simple database row per refresh token. Others use a signed token with a generation counter and store only the latest generation per session. The details vary, but some server side state is required.

JWKS handling for asymmetric tokens.

When your access tokens are JWTs signed with an asymmetric key (RS256 or ES256), resource servers need the authorization server's public key to verify signatures. Instead of distributing keys out of band, the authorization server publishes them at a well known endpoint in JWKS format, a JSON object containing an array of public keys with metadata.

A typical JWKS document contains objects with fields like:
kty, key type (RSA, EC)
kid, key ID, a short identifier for this specific key
alg, intended algorithm
use, intended use (sig for signing)
n, e, the RSA modulus and exponent (for RSA keys)

Fetching and caching. Resource servers should not fetch the JWKS on every request. That would add a network round trip to every single API call, creating latency and a hard dependency on the authorization server's availability. The standard practice is:
Fetch the JWKS at startup (or lazily on the first request).
Cache it locally for a reasonable duration, often something in the range of one to twelve hours, depending on how frequently the provider rotates keys.
Verify incoming JWTs against the cached key set.

Selecting the right key with kid. A JWKS endpoint can publish multiple keys simultaneously, this is intentional and important during key rotation. The JWT's header contains a kid claim identifying which key was used to sign it. Your verification logic should:
Read the kid from the JWT header.
Find the matching key in the cached JWKS.
Verify the signature with that key.

If you ignore kid and just try every key until one works, you are wasting CPU and, more importantly, leaving yourself open to confusion attacks where the wrong key happens to verify a forged token. Always select by kid first.

Handling key rotation. The authorization server will eventually rotate its signing keys. It might do this on a schedule, after a suspected compromise, or as a routine security hygiene measure. The rotation procedure from the server side is typically:
Generate a new keypair.
Publish both the old and new public keys in the JWKS (with different kid values).
Start signing new tokens with the new private key.
Wait long enough for all tokens signed with the old key to expire.
Remove the old key from the JWKS.

From the resource server's side, key rotation can cause verification failures if the cache is stale: you have cached the old JWKS, a new token signed with the new key arrives, and your cached key set does not contain the matching kid. The standard recovery is:
On kid not found in cache: refetch the JWKS immediately and retry.
If the kid is still not found after refetch: reject the token. Something is wrong.
Do not blindly accept a token whose kid is absent without finding a matching key.

This one refetch on miss pattern handles the gap between when the authorization server starts signing with a new key and when your resource server's cache catches up. Without it, every key rotation causes a brief period of failed verifications.

Select by kid first; only refetch once on a miss, don't loop over every key in the set.

Why logout is architecturally hard.

Logout sounds trivial. The user clicks "Sign out." You clear the cookie. Done, right?

Not if you are using stateless bearer tokens.

Consider the sequence: the user logs in, receives an access token valid for thirty minutes, uses your app for ten minutes, then clicks "Sign out." You clear their session cookie. Their browser no longer has the token. But if the access token was somehow exfiltrated, copied by an XSS payload, captured in a log, forwarded by a malicious browser extension, the attacker still has a valid bearer token with twenty minutes remaining. Clearing the cookie didn't touch the token.

This is the fundamental tension in token based auth: stateless verification is efficient and scalable, but it means the authorization server has no mechanism to reach into every resource server and say "stop accepting this token." You gave up that control in exchange for horizontal scalability.

The practical resolution involves several layers.

Real logout: the layered approach.

Layer 1: Clear the session and cookie. Whatever client side state holds the refresh token, an HttpOnly cookie, in memory storage, clear it. The user's browser can no longer make new requests. This handles the honest but logged out case perfectly.

Layer 2: Revoke the refresh token. Most authorization servers expose a token revocation endpoint (the OAuth2 revocation endpoint is described in RFC 7009). Send a revocation request for the refresh token. The authorization server marks it as revoked. Even if an attacker stole the refresh token, they can no longer use it to mint new access tokens.

This is the most important server side action on logout. Revoking the refresh token stops the bleeding at the renewal point. An attacker who has the refresh token gets one more access token at most, whatever one they already have, and then they're cut off.

Layer 3: Accept the access token residual window. A revoked refresh token does not magically invalidate all access tokens already issued from it. Those access tokens continue to work until their exp claim. This is the cost of stateless verification.

The argument for short access token TTLs comes into full focus here. If your access tokens expire in fifteen minutes, the worst case on logout is fifteen minutes of residual access for a stolen token. If your access tokens expire in twenty four hours, logout is nearly meaningless for an attacker who already has one.

Some high security systems add a denylist: a fast lookup (often Redis) that the resource server checks on every request. Any token ID on the denylist is rejected regardless of its exp. This allows true immediate revocation of access tokens, but it re introduces server side state per token and creates a performance dependency. It is a deliberate tradeoff. Most applications accept the short TTL + refresh revocation approach instead.

Layer 4: SSO logout propagation. If your application is part of an SSO ecosystem, multiple apps sharing an identity provider, logging out of one application should ideally log the user out of all of them, or at minimum signal to the identity provider that the SSO session is ending.

SSO logout: RP initiated, front channel, back channel.

OIDC specifies several mechanisms for propagating logout across the SSO ecosystem.

RP initiated logout is the simplest. When the user clicks "Sign out" in your application (the Relying Party), your app sends the browser to the identity provider's end session endpoint, optionally passing the id token hint (the original ID token) and a post logout redirect uri to return to when done. The identity provider terminates its own SSO session and can optionally notify other applications.

Front channel logout uses iframes or redirects to notify other applications that the SSO session has ended. The identity provider, after receiving the RP initiated logout request, redirects the browser through a series of logout URLs belonging to other registered applications. Each application sees the logout request, clears its local session, and the browser bounces from one to the next. The advantage is simplicity, no server to server communication needed. The disadvantages are reliability (the user's browser must successfully visit each URL, which fails if the user navigates away or has network issues) and the fact that it relies on third party cookies and iframes, which modern browser privacy features increasingly block.

Back channel logout is more robust for production systems. The identity provider sends an HTTP POST directly to each registered application's back channel logout endpoint, passing a signed logout token (a JWT containing the sub and/or sid, session ID, of the terminated session). The application looks up the affected session, invalidates it, and returns a success response. This happens server to server, invisible to the browser, and is not affected by browser cookie restrictions. The tradeoff is that each application must expose a publicly reachable HTTPS endpoint and implement the logout token verification.

The right choice depends on your ecosystem. For a single application with a single identity provider, RP initiated logout alone is often sufficient. For a large SSO deployment with many relying parties and strict security requirements, back channel logout is the correct approach.

The stolen refresh token scenario, end to end.

It is worth narrating the theft scenario concretely, because this is what your design is actually defending against.

The user has authenticated. The authorization server has issued:
Access token A1, expires in 15 minutes.
Refresh token R1, valid for 30 days.

The user's session cookie holds R1. An attacker, through some vulnerability (XSS, server side log exposure, a compromised third party script), exfiltrates R1.

With rotation + reuse detection:

The user continues using the app. After 15 minutes, their client presents R1 to the token endpoint. The server issues A2 and R2, and marks R1 as redeemed.

The attacker, some time later, also presents R1. The server sees that R1 has already been redeemed. It immediately revokes the entire family: R1, R2, and any subsequent tokens. It returns an error.

The legitimate user's next refresh attempt (with R2) also fails, because R2 was revoked. The user is logged out. They log in again.

From the attacker's perspective, they got no access, R1 was already spent when they tried it, and the family was blown. From the user's perspective, they experienced an unexpected logout. This is the signal that something went wrong.

Both the thief and the legitimate user get locked out, the noisy failure is the point.

Without rotation:

The user continues using the app normally. The attacker also continues using R1 to silently mint access tokens. Both are fully operational. The compromise is silent and indefinitely persistent. It ends only when the refresh token's TTL expires (30 days) or the user changes their password or explicitly revokes sessions.

The contrast is stark. Rotation turns a silent indefinite compromise into a noisy contained event.

Spectrum: expiry only thinking vs. theft aware design.

Most developers initially think about token security in terms of expiry: "Is the token expired? No? It's valid." This is expiry only thinking. It is correct as far as it goes, but it treats theft as an out of scope problem.

Theft aware design adds a second question: "Even if this token is not expired, is there any reason to believe it has been compromised?" The mechanisms that answer this question are rotation with reuse detection, revocation endpoints, and denylist lookups. None of these are required by the basic OAuth2 spec, but all of them are described in the security BCP (Best Current Practice) and implemented by mature authorization servers.

Moving from expiry only to theft aware does not require abandoning stateless verification. It requires:
Short access token TTLs (so leaks expire fast without extra infrastructure).
Refresh token rotation with reuse detection (so theft of a refresh token produces a detectable signal).
Refresh revocation on logout (so deliberate session termination is enforced at the renewal layer).
SSO logout propagation where applicable.

These four together form a practical, deployable theft aware lifecycle.

The workflow (copy this).

Designing the token lifecycle for a system:
Set access token TTL. Choose a TTL in minutes, not hours. Write down the rationale: what is the worst case impact of a leaked access token at this TTL? If the answer is uncomfortable, shorten it.
Enable refresh tokens. Confirm the authorization server supports refresh token issuance. Identify where the client will store the refresh token: server side session (best for web), OS keychain (mobile), HttpOnly cookie (SPA with backend).
Enable rotation. In the authorization server configuration, enable refresh token rotation. Verify that the token endpoint, on a successful refresh, issues a new refresh token alongside the new access token, and that the old refresh token is immediately invalidated.
Enable reuse detection. In the authorization server configuration, enable reuse detection (sometimes called "refresh token reuse detection" or "automatic reuse detection"). Identify what happens on a detected replay: does it revoke just the family, or the entire user's sessions? Document the behavior.
Implement client side rotation handling. Ensure the client always stores the new refresh token from each token response, and discards the old one. Race conditions matter here: if two concurrent requests both try to refresh simultaneously, only one will succeed; the other will get a reuse detection error. Design your client to handle this gracefully, typically by retrying the failed request after a successful concurrent refresh.
Configure JWKS handling. Point the resource server at the authorization server's JWKS URI. Implement fetch on startup with caching. Implement select by kid. Implement one refetch on miss for unknown kids.
Build the logout sequence:
a. Clear the client side session state and cookie.
b. Send a revocation request to the token revocation endpoint for the refresh token.
c. If SSO: redirect to the identity provider's end session endpoint (RP initiated logout).
d. Log the logout event server side.
Test the stolen token scenario. Manually: complete a login, capture the refresh token, use it once to get a new pair, then present the original refresh token again. Verify the server revokes the family and returns an error on the second use.
Document the residual access token window. Record that access tokens already issued at logout time remain valid until their exp. Confirm this is acceptable given the TTL. If not, implement a denylist.
Review and communicate. Share the lifecycle design with the team. Ensure everyone understands the stolen token scenario and the expected behavior on reuse detection.

Produce the artifact.

Pitfalls.

Pitfall 1: Long lived access tokens
The tell: an access token TTL measured in hours or days; a leaked token found in a log file is usable all day. Engineers often set long TTLs to reduce refresh overhead, or because the system was initially designed without refresh tokens.
Fix: Set access token TTL to minutes. Add refresh token support if not present. The overhead of a refresh is one extra HTTP request every fifteen minutes, negligible compared to the hours of impersonation window you eliminate.

Pitfall 2: Refresh tokens that do not rotate
The tell: the token endpoint always returns the same refresh token on successful use; a stolen refresh token mints access tokens silently until its own TTL expires. You cannot detect this compromise. The user may be victimized for weeks with no signal.
Fix: Enable rotation. Every redemption must issue a new refresh token and invalidate the old one. Confirm by inspecting the token endpoint response, the refresh token field should be different on every call.

Pitfall 3: Not handling JWKS key rotation
The tell: after the authorization server rotates its signing keys, resource servers start returning 401s for all tokens; the error is "invalid signature" or "unknown kid"; everything worked yesterday.
Fix: Implement one refetch on unknown kid. When a JWT's kid is not found in the cached JWKS, immediately refetch the JWKS from the issuer and retry. If the kid is still missing, reject the token. Cache with a reasonable TTL, short enough to pick up rotations quickly, long enough to avoid hammering the JWKS endpoint.

Pitfall 4: Ignoring kid and trying all keys
The tell: the verification code iterates over all keys in the JWKS and tries each one; performance degrades as the key set grows; a forged token signed with a key that happens to verify against an unrelated key in the set would pass.
Fix: Always select keys by kid. Read the kid from the JWT header first, find exactly that key in the JWKS, and verify with only that key. If no matching key is found, trigger the one refetch on miss flow.

Pitfall 5: Logout that only clears the cookie
The tell: "Sign out" clears the browser cookie; the refresh token in that cookie was never sent to the revocation endpoint; an attacker who captured the cookie value can continue minting access tokens indefinitely.
Fix: Revoke the refresh token at the authorization server as part of every logout flow. Treat cookie clearing as the client side step and revocation as the server side step; both are required. If the revocation request fails due to a network error, log the failure and continue with local logout, but monitor for revocation failures.

Pitfall 6: Not propagating SSO logout
The tell: the user signs out of App A, but App B (which shares the same identity provider session) still has an active session; the user believes they are fully logged out but any app in the SSO ring can still make requests on their behalf until its tokens expire.
Fix: Implement RP initiated logout at minimum, redirect to the identity provider's end session endpoint on logout. For high security deployments, implement back channel logout so the identity provider can actively revoke all relying party sessions. Register a back channel logout URI with the identity provider and verify incoming logout tokens by checking the iss, sub, and sid claims.

Terms used.
Access token, A short lived credential (often a JWT) presented to resource servers to prove authorization. Bearer: whoever holds it can use it. Should have a TTL in minutes.
Refresh token, A longer lived credential presented only to the authorization server's token endpoint, used to obtain new access tokens without re authenticating the user.
TTL (time to live), How long a token is valid. Encoded in the JWT as the exp (expiration) claim, or tracked server side for opaque tokens.
Refresh token rotation, A security practice where redeeming a refresh token simultaneously invalidates the old token and issues a new one. Each refresh token is single use.
Reuse detection, A server side check that detects when an already redeemed refresh token is presented again. On detection, the entire token family is revoked as a theft signal.
Token family, The chain of refresh tokens descended from a single login event. Reuse detection revokes the entire family, not just the replayed token.
Revocation, The act of marking a token as invalid server side, so it cannot be used even if it has not yet expired. Supported by OAuth2's revocation endpoint (RFC 7009).
JWKS (JSON Web Key Set), A JSON document published by an authorization server containing its public signing keys. Resource servers fetch this to verify JWT signatures.
kid (key ID), A claim in a JWT header identifying which specific key was used to sign the token. Used to select the correct key from a JWKS.
Key rotation, The process of replacing a signing keypair with a new one. The JWKS publishes both old and new keys simultaneously during the transition window.
RP initiated logout, An OIDC flow where the relying party (your app) redirects the user to the identity provider's end session endpoint, signaling that the SSO session should be terminated.
Front channel logout, An OIDC single logout mechanism that propagates logout through the user's browser via iframes or redirects to each relying party's logout URL.
Back channel logout, An OIDC single logout mechanism where the identity provider sends a signed logout token via direct HTTP POST to each relying party's back channel endpoint, independent of the browser.
Single logout (SLO), The capability of an SSO ecosystem to terminate a user's sessions across all participating applications when they sign out from any one of them.
Bearer token, A token where possession is sufficient proof of authorization. No additional proof (signature, binding, challenge) from the presenter is required.

Going deeper.

Read:
The OAuth 2.0 Security Best Current Practice (BCP), specifically the sections on refresh token rotation, reuse detection, and token lifetime recommendations. This is the authoritative source for the threat model this lesson addresses.
Your identity provider's documentation on logout: look for "RP initiated logout," "back channel logout endpoint," and "end session endpoint." Each provider implements these differently.
RFC 7009 (OAuth 2.0 Token Revocation), short and readable; covers the revocation endpoint mechanics.

Practice:
Implement the stolen token scenario test as an automated test in your auth test suite: complete a login, capture a refresh token, use it once, replay the original, and assert that the server revokes the family.
Instrument your token endpoint to emit a metric or log event on reuse detection. In a real system, a cluster of these events for a single user is a high confidence theft signal worth alerting on.
Deliberately trigger a JWKS key rotation in a staging environment and verify that resource server verification recovers within one request (the refetch on unknown kid path).

Bridge to Rung 9:
This lesson treated a single application authenticating with a single identity provider. Rung 9 asks: what happens when one login must span many applications, or when the identity provider is a third party like an enterprise's corporate IdP? You need SSO and federation, OIDC federation, SAML assertions, and the relationships between them. And once you have tokens flowing across multiple applications, the question of where those tokens live in the browser becomes critical. The Backend for Frontend (BFF) pattern answers that question by keeping tokens out of the browser entirely, behind a server side session and a same site cookie, combining the stateless token model with the browser safety properties of classic server side sessions. Rung 9 is where those two worlds meet.


Part 13. Sso Federation Bff.

Lesson 9, SSO, Federation, and the BFF Pattern.
Identity stops living inside one app: when users span multiple services, you need a single gate that all of them trust, and a way to keep tokens out of JavaScript's reach entirely.

Tier: Expert Lesson handle: An SSO architecture diagram for three apps behind one identity provider, then a redesign of the browser facing app as a BFF, annotated with where tokens live in each design, how login and logout propagate, cross domain cookie considerations, and the XSS surface the BFF removes.

Intuition.

Picture a theme park with half a dozen rides. At the old version of the park, each ride had its own ticket booth. You bought a separate ticket for the roller coaster, another for the log flume, another for the carousel. Every time you wanted to try something new you joined a new queue, paid again, and proved who you were again. It was tedious, error prone, and if you lost one ticket you lost access to that ride, but only that ride.

The modern park replaced all of that with a single wristband. You prove your identity at the main gate once. A staff member scans your wrist at each ride entrance. The rides themselves never handled money, never verified your age, never stored your name. They just trust the gate's judgment, encoded in the wristband. If the park's security team decides your wristband is invalid, maybe it was reported stolen, every ride stops admitting you simultaneously. One gate. One truth. Every ride is a relying party.

That is single sign on. The "gate" is the identity provider. The "rides" are your applications. The "wristband" is a signed id token issued by the IdP after authentication. The applications trust the IdP's signature and never re prompt for credentials.

Now add a second problem. Your theme park mobile app runs in a browser. Somewhere in that browser, in JavaScript memory, in localStorage, or tucked away in a cookie, your OAuth access tokens have to live so the app can make API calls on your behalf. The trouble is that the app also loads third party ad scripts, analytics libraries, and a customer chat widget. All of that code runs in the same JavaScript origin. If any of it is compromised or injected, it can reach into localStorage and steal your access tokens. You've read the wristband, but left it on the gift shop counter.

The Backend for Frontend pattern solves this with a concierge desk. Instead of handing the access token directly to the browser, the browser facing backend (the "BFF") acts as a concierge: it holds all the OAuth tokens in server side session storage, makes API calls on the browser's behalf, and sends the browser only a plain opaque session cookie. If a pickpocket (XSS script) rifles through the browser's pockets, there is nothing worth stealing. The session cookie is HttpOnly, JavaScript cannot read it. The OAuth tokens never crossed the browser boundary at all.

What's Actually Happening.

a. Single Sign On: authenticate once, access many.

SSO is a user experience goal, not a protocol. It means a user who authenticates to one application is recognized as already authenticated when they navigate to a second application, without being asked to type a password again. Underneath that goal several technical mechanisms are possible, but the dominant current approach in web architecture is OIDC federation.

The core mechanism is simple: the IdP maintains an IdP level session (a cookie at idp.example.com). When application A redirects the user to the IdP for login, the IdP checks whether that IdP level session cookie is already present. If it is, the IdP authenticates the user silently, or with a very lightweight "you are already logged in" confirmation, and issues a new authorization code for application A. Application A exchanges that code for tokens. Application B, when it later needs to authenticate the same user, does the same redirect. The IdP again finds the session cookie present, skips the password prompt, and issues tokens for application B.

This means each application still runs its own per app session (its own cookies, its own server side session store, its own concept of "logged in"). The IdP session is a layer above all of that. You have at minimum three session boundaries to reason about:
The IdP session, the long lived cookie at the IdP's domain, created at first login.
Per app sessions, each relying party's own HttpOnly cookie and server side session.
Token lifetimes, the short lived access token and the longer lived refresh token the RP obtained from the IdP.

These layers are mostly independent. A user can be "logged into" application A (per app session alive) even after the IdP session has timed out. Conversely, the IdP session can be alive while app A's own session has expired due to idle timeout. Most SSO bugs come from confusing these layers.

App B never shows a login prompt because the IdP session cookie is already there, but it still runs its own token exchange and starts its own session.

b. OIDC federation vs SAML, the same problem, different lineage.

OIDC federation and SAML are both answers to the question: "how does one trust domain (an application) delegate authentication to a foreign trust domain (an IdP) and receive a cryptographically verifiable assertion of who the user is?"

OIDC federation uses the OAuth2 authorization code flow extended with the openid scope. The IdP issues an id token, a signed JWT, alongside the access token. The relying party validates the id token's signature against the IdP's published JWKS endpoint, checks iss, aud, exp, and nonce, and extracts the user's identity from the sub claim. The protocol is JSON and HTTP native, works well in modern web and mobile contexts, and the tooling is mature.

SAML (Security Assertion Markup Language) is an older XML based standard that dominated enterprise identity federation for over a decade and is still pervasive in corporate environments. Instead of a JWT, SAML issues an XML document called an assertion, signed with XML digital signatures. The relying party receives the assertion, either directly via HTTP POST to a callback endpoint or via a redirect, and validates the signature against the IdP's public certificate. SAML's service provider (SP) corresponds to OIDC's relying party; SAML's identity provider (IdP) is the same concept. The core flows differ in mechanics but accomplish the same thing: the SP gets a verified claim about who the user is.

When should you care about SAML? When integrating with enterprise customers who use Microsoft Active Directory Federation Services, Okta's SAML interface, or legacy HR systems that only speak SAML. Many identity platforms (Auth0, Okta, Azure AD B2C, Keycloak) can act as a SAML SP while being an OIDC IdP, brokering between the two worlds so your application only speaks OIDC while your enterprise customer's ADFS only speaks SAML. From your application's perspective, OIDC is the right default for greenfield work. SAML is something you support because your enterprise buyer's IT department demands it, not because you chose it.

c. The hard parts of SSO: session boundaries, cross domain cookies, logout propagation, blast radius.

Session boundaries. Because each app runs its own session independent of the IdP session, you cannot simply check "is the IdP session alive?" to determine whether a given app session is valid. The app session might be alive past IdP session expiry (user's password was changed at the IdP), or the IdP session might be alive but the app session was explicitly invalidated (admin revoked the user's access in just one app). You need to be explicit about which layer you are inspecting when you ask "is this user authenticated?"

Cross domain cookie behavior. SSO relies on the user's browser sending the IdP session cookie when it redirects to the IdP domain. This works only if the browser allows third party cookies (cookies sent on cross site requests). For years, the SSO redirect flow was immune to this because the user's browser is actually navigating (a top level redirect), not just making a subresource request, and first party navigation has traditionally been outside the scope of third party cookie restrictions. However, browser policy in this area is evolving. Older SSO "silent refresh" patterns that used hidden iframes to check IdP session status relied on the browser loading the IdP's cookie in a cross site iframe, and that pattern is being actively killed by browser vendors. The reliable pattern is explicit top level redirect for all authentication, with PKCE, even for "silent" re authentication.

Logout propagation. Logout in an SSO system has at least three distinct operations: logging out of the per app session, logging out of the IdP session, and, ideally, propagating the logout signal to all other relying parties that may have active sessions for the same user. The third step is hard. Two mechanisms exist:
Front channel logout: the IdP redirects the user's browser to a logout endpoint on each RP sequentially (or via embedded iframes). The RP responds by clearing its own session. This is fragile: it relies on the browser being available and willing to follow all the redirects, and iframes are increasingly blocked.
Back channel logout: the IdP sends an HTTP POST directly from the IdP's server to a registered logout endpoint on each RP, out of band from the browser. The RP receives a signed logout token and must invalidate the session corresponding to the sub and sid claims in that token. This is more reliable because it does not depend on the user's browser and works even when the user cleared their cookies or is on a different device.

Most production SSO deployments want both: front channel for user visible immediate feedback, back channel as the reliable backstop.

Back channel logout works server to server, so it still reaches app B even if the user's browser never opens that tab.

RP initiated logout is the complement: when the user explicitly clicks "log out" in one RP, that RP should redirect to the IdP's end session endpoint, causing the IdP to clear its own session and optionally propagate back channel logout tokens to all registered RPs. Without RP initiated logout, a user who "logs out" of one app has cleared only that app's session, the IdP session (and therefore silent re authentication for all other apps) is still active.

Blast radius. Because every application in your SSO ecosystem trusts the same IdP, a compromise of the IdP is catastrophic. If an attacker can issue valid tokens from the IdP, by compromising the IdP's signing key, the IdP's admin console, or a privileged user account at the IdP, they have access to every application in the federation. This is the IdP blast radius. Mitigations include: using a reputable managed IdP (Auth0, Okta, Azure AD, Keycloak with hardened ops) rather than a homegrown one; rotating signing keys regularly and publishing them via JWKS; monitoring for unusual token issuance patterns; and implementing step up authentication for high privilege operations so that even a compromised session cannot reach the most sensitive functions without re verification.

d. The browser storage problem revisited.

Rung 3 established the core tension: HttpOnly cookies protect against XSS but require CSRF defense; localStorage is CSRF immune but XSS fatal. Rung 5 noted that JWTs in localStorage are convenient but mean a successful XSS can exfiltrate long lived credentials. Rung 8 pushed toward short lived access tokens and refresh rotation.

Current best practice guidance (reflected in documents like OAuth2 for Browser Based Apps and the work of the OAuth Security BCP) goes further: for browser based applications, keeping OAuth tokens in JavaScript reachable storage at all is increasingly considered unacceptable for sensitive contexts. The BFF pattern is the architectural answer.

e. The Backend for Frontend pattern.

The BFF pattern places a server side component, the "backend for frontend", between the browser and the OAuth resource servers. The BFF is under your control, runs server side, and is a first class part of your application architecture. The user's browser interacts only with the BFF. The BFF holds OAuth tokens in server side memory or a server side session store. The browser holds a single, opaque, HttpOnly, SameSite=Strict (or Lax) session cookie that points to the BFF's server side session.

Here is the full flow:
The browser navigates to your app and discovers it is not authenticated. The BFF redirects the browser to the IdP with a PKCE authorization request.
The user authenticates at the IdP. The IdP redirects back to the BFF's callback endpoint with an authorization code.
The BFF (server side) exchanges the code for tokens using the PKCE code verifier. The BFF stores the access token, refresh token, and id token in a server side session.
The BFF sets an HttpOnly session cookie on the browser's response. No token is returned to the browser.
Subsequent browser requests include the session cookie. The BFF looks up the session, retrieves the access token, and proxies the request to the resource server with the header added server side.
When the access token expires, the BFF refreshes it silently using the refresh token, updates the server side session, and continues proxying. The browser is unaware.
When the user logs out, the browser calls the BFF's logout endpoint. The BFF invalidates the server side session, clears the cookie, and initiates an RP initiated logout redirect to the IdP's end session endpoint.

The access token and refresh token never cross into the browser at any point in this exchange, only the opaque session cookie does.

What does this remove from the browser's attack surface? Everything. An XSS script running in the browser's JavaScript context can read localStorage, can read non HttpOnly cookies, and can make requests using the session cookie (which is why CSRF defense is still necessary). It cannot, however, read the access token or refresh token because those never left the server. Even if the XSS script successfully makes an authenticated request through the BFF via the session cookie, the BFF can apply rate limiting, anomaly detection, and additional authorization checks that a pure client side token holder cannot. The blast radius of a successful XSS narrows from "attacker has your access and refresh tokens and can impersonate you independently of your browser session" to "attacker can make requests through your current browser session until you close the tab."

What the BFF does not remove: the ability to make requests via an active session cookie. A CSRF attack or an XSS driven request can still perform actions using the session cookie. CSRF mitigation on every mutating endpoint remains mandatory. The BFF is not a silver bullet; it shifts the attack from long lived credential theft to session riding, which is meaningfully harder and more detectable.

The cost of the BFF. The BFF is an extra tier: it must be deployed, scaled horizontally (with a shared session store, typically Redis, if you run multiple instances), and maintained. Its cookie must be SameSite=Strict or Lax so the browser sends it on same site navigations; if your BFF and your API live on different top level domains the architecture gets more complex. Typically, the BFF and the browser facing app share a domain (e.g., app.example.com for the BFF, api.example.com for the resource server), keeping the session cookie first party and SameSite=Lax compatible.

Third party cookie deprecation and the BFF. As browsers reduce support for third party cookies, architectures that relied on cross domain cookie sharing for SSO or for the BFF pattern face pressure. The BFF pattern responds well: the session cookie is between the browser and the BFF (same site), not cross site. Third party cookie deprecation strengthens the case for BFF over patterns that relied on iframes or cross domain cookie access.

f. Putting it together: three apps, one IdP, one BFF.

Consider three applications:
Portal, a browser based React SPA (public facing)
Admin, a browser based internal dashboard
API, a backend REST service that Portal and Admin call

All three are in the same organization and should share the same identity. The identity provider is a centrally managed OIDC IdP.

Without BFF: Portal and Admin each do the authorization code+PKCE flow and store access tokens in memory or localStorage. API validates the Bearer token on each request.

With BFF: Portal's JavaScript only talks to the Portal BFF. The Portal BFF holds Portal's access tokens for the API. Admin is architecturally identical with its own BFF. The API still validates Bearer tokens, but now the token in the Authorization header comes from the BFF, not from the browser. The browser has no token. Admin could also be implemented as a traditional server rendered app (SSR), in which case the SSR server is the BFF by default.

The Workflow (copy this).

Part 1: Design the SSO architecture
Name your trust boundaries. List every application that will share the same identity. Designate one OIDC IdP (managed service or self hosted). Decide whether any apps need SAML support (usually: yes if enterprise customers, no for greenfield web).
Map the session layers. For each app, document: the IdP session (long lived, IdP domain), the per app session (app's HttpOnly cookie), and the token lifetimes (access: short, refresh: longer). Draw these as three horizontal layers.
Define login flow. When an unauthenticated user hits any app, that app redirects to the IdP with PKCE. IdP checks its own session. If present: silent re authentication (SSO). If absent: login prompt. Either way the IdP issues an authorization code back to the app's registered redirect URI.
Define logout flow. Clicking "log out" in any app must:
Clear the per app session (server side session invalidated, cookie cleared).
Redirect to the IdP end session endpoint (RP initiated logout), clearing the IdP session.
Register back channel logout endpoints on every RP so the IdP can push logout signals server to server when any RP initiates a logout.
Optionally add front channel logout as a supplementary mechanism.
Document cross domain cookie risks. If any app is on a different registrable domain from the IdP, flag which cookie behaviors are relied upon. Confirm that all redirects are top level navigations (not iframes). Eliminate any silent refresh via iframe patterns.
Identify the IdP blast radius. List every app and data tier that trusts the IdP. Document what an attacker with the IdP's signing key could access. Record key rotation policy and JWKS endpoint. Confirm that JWKS is cached with TTL and that key rotation does not cause hard failures.

Part 2: Redesign the browser facing app as a BFF
Add a BFF server tier. If your browser app is a pure SPA today, introduce a server process (Node/Express, Go, whatever fits your stack) on the same domain as the SPA. This is your BFF.
Move the OAuth flow to the BFF. The BFF holds the OAuth client credentials (client ID, client secret if confidential; PKCE only if public). The BFF performs the authorization code+PKCE exchange server side. The browser initiates the flow by calling a BFF endpoint (e.g., ); the BFF builds the redirect URL and sends it to the browser.
Store tokens server side. After the token exchange, the BFF stores access token, refresh token, and id token in a server side session (Redis backed if horizontally scaled). The BFF creates an HttpOnly, Secure, SameSite=Lax session cookie and sets it on the browser response. No token is returned in the response body or in a non HttpOnly cookie.
Build API proxy routes. For every resource server endpoint the browser needs to call, add a proxy route in the BFF. The BFF reads the session, retrieves the access token, and forwards the request with. Handle token refresh transparently in this layer.
Add CSRF defense. Because the browser holds a cookie, mutating BFF routes need CSRF protection. Use the double submit cookie pattern or the synchronizer token pattern on all state changing endpoints.
Implement the logout endpoint. on the BFF must invalidate the server side session, clear the session cookie, then redirect the browser to the IdP's end session endpoint with post logout redirect uri pointing back to the app.
Verify XSS surface reduction. Run your browser's developer tools. Confirm that document.cookie shows the session cookie is HttpOnly (not readable). Confirm there is no access token in localStorage, sessionStorage, or any readable cookie.

Produce the Artifact.

Pitfalls.

Pitfall 1: Ignoring logout propagation
The tell: a user clicks "log out" in Portal, sees the Portal login screen, then opens Admin and is still logged in, and vice versa. More dangerously, an admin who terminates a user's account sees the user still active in other apps because per app sessions outlive the IdP session.
Fix: implement RP initiated logout (redirect to IdP end session on every logout click) and register back channel logout endpoints on every RP. Test logout by logging in on two apps, logging out of one, and verifying the other's session is invalidated within seconds without any browser action on the second app.

Pitfall 2: Underestimating IdP blast radius
The tell: the security review focuses entirely on individual app hardening while the IdP is a single managed service with shared credentials and no key rotation schedule.
Fix: treat your IdP as critical infrastructure. Rotate signing keys on a schedule (most managed IdPs automate this via JWKS). Monitor for anomalous token issuance (spike in tokens issued, tokens issued for blocked users). Enable MFA for all IdP admin accounts. Document which downstream systems trust the IdP and what data an attacker could reach with a valid token from each system.

Pitfall 3: Relying on third party cookies for cross domain session checks
The tell: SSO "silent refresh" uses a hidden iframe pointed at the IdP's check session iframe endpoint. Works in Firefox today; silently breaks in any browser with strict third party cookie blocking; already broken in Safari.
Fix: eliminate all iframe based session checks. Rely on explicit top level redirect for authentication. If you need to detect an expired IdP session proactively (for UX), use short lived per app sessions and let the redirect naturally trigger; or use the IdP's session management endpoint via a server to server call from the BFF rather than a browser side check.

Pitfall 4: A BFF that forwards tokens to the browser
The tell: the BFF is introduced as an architectural upgrade, but somewhere a developer adds a endpoint on the BFF that returns the access token to the browser for "convenience" (to avoid adding a proxy route for one special API call). The entire security property of the BFF is now defeated.
Fix: establish a rule with teeth: the BFF never returns tokens in response bodies. Every API call goes through a BFF proxy route. Code reviews should flag any endpoint that returns anything containing token, access token, or Bearer. If a third party API truly cannot be proxied, evaluate whether it belongs in the BFF's surface at all.

Pitfall 5: Forgetting CSRF defense on the BFF's session cookie
The tell: the team correctly notes that tokens are no longer in the browser, concludes "CSRF is an OAuth problem and we've solved OAuth," and ships mutating BFF routes with no CSRF protection. An attacker's page embeds and auto submits it. The browser sends the session cookie. The BFF honors it.
Fix: CSRF defense is required on every mutating route on the BFF, same as any cookie authenticated server. Use the synchronizer token pattern (CSRF token in a non HttpOnly readable cookie or in the initial HTML, sent back as a header on mutations) or the double submit cookie pattern. SameSite=Strict provides meaningful CSRF defense in modern browsers, but SameSite=Lax is the realistic minimum (Strict breaks some navigation flows), and Lax does not cover all POST cases. Rely on an explicit CSRF token, not SameSite alone.

Pitfall 6: Conflating per app session expiry with IdP session expiry
The tell: a user's password is changed at the IdP (or their account is suspended). All per app sessions remain active because they have their own TTL. Hours later, the user still has access to every app.
Fix: use back channel logout as described above to push invalidation signals. Additionally, for sensitive applications, keep per app session TTLs short and force re authentication via the IdP when the session renews, rather than silently extending sessions indefinitely from a refresh token the BFF holds. This way, even without back channel logout, per app access expires within the session TTL.

Terms Used.
Single sign on (SSO): An authentication arrangement where a user who has authenticated to one application in a set is recognized as already authenticated by other applications in the same set, without re entering credentials.
Identity provider (IdP): The central authority in a federated identity system. It authenticates users, maintains the authoritative IdP level session, and issues signed tokens or assertions that relying parties trust.
Relying party (RP): An application that delegates authentication to an IdP. It receives a signed id token (OIDC) or assertion (SAML) and trusts it rather than verifying the user's credentials itself.
OIDC federation: Using OpenID Connect as the mechanism for SSO. Each relying party participates in the authorization code flow with the shared IdP and receives an id token as the proof of authentication.
SAML (Security Assertion Markup Language): An older XML based standard for SSO and identity federation, common in enterprise environments. The IdP issues a signed XML assertion; the service provider (equivalent to RP) validates it. Functionally similar goal to OIDC federation; different protocol mechanics.
Assertion (SAML): The XML document issued by a SAML IdP that contains the authenticated user's identity claims, signed by the IdP's private key. Analogous to the id token in OIDC.
Blast radius: The scope of systems and data that would be compromised if a single component is attacked. In SSO, the IdP's blast radius is every application and data tier that trusts its tokens.
Backend for Frontend (BFF): A server side component owned by the application team that sits between the user's browser and OAuth resource servers. It holds OAuth tokens in server side session storage and proxies API calls, so the browser holds only an opaque HttpOnly session cookie.
Same site cookie: A cookie whose SameSite attribute is set to Strict or Lax, restricting when browsers include it in cross site requests. A foundational CSRF mitigation and a key property of the BFF's session cookie.
Cross domain cookie: A cookie attempted to be read or set across different registrable domains. Third party cookie restrictions in modern browsers increasingly block these, affecting older SSO patterns that relied on cross domain cookie access (e.g., iframe based session checks).
Third party cookie deprecation: The ongoing browser vendor effort to restrict or eliminate cookies sent by sites other than the one the user is actively visiting. Motivated by privacy concerns; reshapes cross domain SSO and tracking patterns.
Session vs token boundary: The conceptual distinction between a session (a server side record tied to a cookie, stateful, explicitly revocable) and a token (a self contained signed artifact, stateless until the BFF or resource server checks a denylist). The BFF pattern uses a session boundary in the browser and keeps the token boundary server side.
Logout propagation: The process of ensuring that a logout action in one application cascades to clear the IdP session and the per app sessions of all other relying parties the user has accessed.
Single logout (SLO): The SSO ecosystem level mechanism for propagating logout across all relying parties, typically via back channel or front channel logout signals from the IdP.
RP initiated logout: A logout flow initiated by a relying party, which redirects the user to the IdP's end session endpoint to clear the IdP level session and trigger propagation to other RPs.
Back channel logout: Server to server logout notification from the IdP to each registered RP's logout endpoint. Does not rely on the user's browser being available; more reliable than front channel logout.
Front channel logout: Browser mediated logout notification where the IdP redirects the user's browser (or loads iframes) to logout endpoints on each RP. Less reliable than back channel; increasingly blocked for iframe variants.
Cross site request forgery (CSRF): An attack where a malicious page causes the user's browser to make an authenticated request to a target site using the user's existing session cookie. The BFF's session cookie is subject to CSRF; mutating endpoints require CSRF tokens.
HttpOnly: A cookie attribute that prevents JavaScript from reading the cookie via document.cookie. Essential for the BFF's session cookie; means XSS cannot steal it directly.
Session (concept): A server side record associating a session ID (stored in a browser cookie) with user state and, in the BFF, with OAuth tokens. Stateful and explicitly revocable.
id token: A signed JWT issued by an OIDC IdP as proof of authentication. Contains identity claims (sub, iss, aud, exp, nonce). Validated by the relying party. Not intended for use as an API access credential.

Going Deeper.

Read:
The OAuth 2.0 for Browser Based Applications BCP (IETF draft), the canonical current guidance on BFF pattern, token storage, and why JS accessible token storage is discouraged for sensitive apps. Read for the rationale, not just the rules.
The OAuth 2.0 Security Best Current Practice (RFC 9700), covers threat model, PKCE requirement, token injection, mix up attacks; the underlying security reasoning for many choices in this lesson.
A conceptual SAML vs OIDC comparison from any reputable identity vendor (Okta, Auth0, or Cloudentity all publish good ones), understand the assertion structure and binding types without needing to implement SAML from scratch.
OIDC Session Management and Back Channel Logout specifications at openid.net, the normative specs for the logout propagation mechanisms described here.

Practice:
Take a simple SPA with client side PKCE token handling and migrate it to a BFF. Concretely: add an Express (or equivalent) server, move the token exchange there, introduce a Redis session store, switch the browser to a session cookie, and add a proxy route. Verify with browser DevTools that no token appears in storage or readable cookies.
Set up two apps behind a single Keycloak or Auth0 tenant. Log in to app A, open app B, and observe SSO. Then implement back channel logout: log out of app A, observe that app B's server side session is cleared without any browser interaction on app B.
Attempt a CSRF attack on your BFF before and after adding CSRF token validation. Use a simple HTML form from a different origin. Confirm it is blocked after the fix.

Bridge to Rung 10:
You have now seen identity spanning trust boundaries (SSO, federation) and the architectural answer for keeping tokens out of the browser (BFF). Rung 10 asks the governance and depth of defense questions that architects face: should you build this IdP yourself or buy a managed service, and on what criteria? How do you layer MFA, sender constrained tokens, and least privilege scopes on top of what you have built? How do you stay current as standards evolve, not by blindly upgrading but by understanding which properties each standard was designed to provide? The theme park analogy gets a final upgrade: you are no longer designing one park's entry system, you are advising a park consortium on whether to build a shared gate authority or hire an outside security company, and how to defend the gate itself.


Part 14. Identity Architecture Build Vs Buy.

Rung 10, Identity Architecture: Build vs Buy, Standards Judgment, and Defense in Depth.
Identity is no longer a feature, it's infrastructure: every decision you make about how your system authenticates users and delegates authority carries org wide blast radius, and the architect who treats it as an afterthought is the one who ends up in the incident postmortem.

Tier: Master Lesson handle: A one page identity architecture decision memo: a justified build vs buy call against explicit criteria, the required defense in depth layers with what each defends, and two places a real requirement might justify deviating from standard guidance with a named de risking approach for each.

Intuition.

Picture a bank vault. You need somewhere safe to store extremely valuable, extremely sensitive assets, in this case, the proof that your users are who they say they are, the tokens that let them act across your systems, and the keys that underpin all of it.

You have two options.

Option one: rent space in someone else's vault. The vault is professionally built, rated by independent auditors, maintained by specialists whose entire job is vault security. The guards are on a rotation you don't manage. The alarm systems are tested continuously. If there's a new attack technique against vault hinges, someone on staff already knows about it and is patching it. You pay rent every month, you accept that the vault layout is not entirely yours to decide, and you agree to the landlord's rules about what you can and cannot do inside. If the landlord goes bankrupt or changes their pricing, you have a problem. But day to day, the vault is more secure than most tenants could build themselves.

Option two: build your own vault. You control every bolt, every lock, every access log. You can design the layout exactly as your workflow demands. You owe no rent. But you are now permanently responsible for every weld in the walls. When a new attack technique emerges, your team needs to already know about it, already have a patch cycle, and already have someone awake at 3am to deploy it. You cannot outsource the expertise you forgot to hire. The vault is only as secure as the least informed decision your team ever made about it.

Neither option is obviously right. The choice depends on how many assets you're storing, what kind of attacks you face, what your team is good at, what regulations you operate under, and how much you trust any single vendor with a critical dependency.

This is the build vs buy question for identity. And it is the first question an identity architect must answer with evidence, not instinct.

Now extend the analogy. Even after you've chosen your vault, you need a full security posture around it. The vault protects the assets inside, but a criminal doesn't have to break into the vault if they can trick a legitimate employee into opening it for them (phishing, session hijack), or if they can follow an authorized person through the door (token theft), or if the employee has keys to rooms they don't need (overly broad scopes). A single vault, however good, is not a security strategy. A security strategy is concentric layers: the moat that slows attackers down, the wall that stops most of them, the guards who challenge anyone who gets through, the vault that holds out even if someone gets past the guards, the audit logs that detect the breach after the fact. Each layer is designed with the assumption that the other layers might fail. No single layer is trusted to be perfect.

This is defense in depth applied to identity. And it is the second major concept of this rung.

What's Actually Happening.

(a) The Build vs Buy Decision, Real Criteria.

The phrase "build vs buy" is often treated as a cost question. It is actually a risk allocation question. When you build, you retain the risk. When you buy, you transfer some risk to the vendor and accept new risks in return (vendor dependency, integration risk, lock in). The right call is the one that results in the least total risk for your organization given your constraints.

Here are the criteria that actually matter:

Compliance and certification requirements. Some industries require that user authentication meet specific standards, SOC 2, FedRAMP, HIPAA, PCI DSS. A managed identity provider that already holds these certifications can dramatically accelerate your compliance posture. Building an equivalent in house means either getting those certifications yourself (expensive, slow) or arguing to auditors that your homegrown system is equivalent (difficult, sometimes impossible). If your target market demands these certifications, the calculus often swings toward a managed IdP simply because self certifying is prohibitively slow.

Scale and reliability requirements. A managed IdP has almost certainly handled traffic spikes you have not imagined yet. Their uptime SLAs, their global CDN for authentication endpoints, and their DDoS mitigation are all pre built. If your authentication system goes down, every user facing feature in your product goes down with it. Managing that reliability yourself is non trivial at scale.

Team expertise and attention budget. Identity is a deep specialty. OAuth2, OIDC, token cryptography, session management, MFA, federation, each is its own world. Most product engineering teams do not have, and should not need to maintain, deep expertise in all of these. Managed IdPs employ teams of people who do nothing but this. The question is not "can we figure it out?", the question is "is this what we want our team's attention budget spent on?" For most teams building a product, the answer is no.

Cost structure and lock in. Managed IdPs charge by monthly active users at scale. At large scale, tens of millions of users, this can become significant. More importantly, identity is extremely sticky. Your users' accounts, credentials, and linked social logins live in the IdP. Migrating away is painful: you can migrate hashed passwords only if the IdP exports them (many do for bcrypt/scrypt/argon2, but not always), you lose linked social accounts unless you re link them, and your entire integration surface changes. You must understand this lock in cost before you sign a contract, not after you've grown to depend on it.

Risk appetite and control requirements. Some organizations, government agencies, security critical infrastructure, highly regulated financial institutions, have requirements or threat models that mean they cannot put user credential management in a third party cloud. Full stop. For them, self hosting is not optional regardless of cost. Knowing your own threat model is prerequisite to this conversation.

The integration risk that remains regardless of what you choose. This is the most commonly missed criterion. Even if you buy the best managed IdP on the market, you still own the integration. The tokens flow into your application. Your backend validates them. Your frontend stores the session. Your API enforces scopes. Your logout flow terminates sessions correctly. Buying a secure vault does not protect you if your application leaves the vault door open. The threat model of the integration layer is entirely yours to own. Architects who forget this inherit breaches.

Every path still ends the same way: the integration layer is yours to threat model regardless of which branch you take.

(b) What Managed IdP Buys You, and the Costs.

A mature managed identity provider gives you, more or less out of the box: vetted OAuth2 and OIDC implementation, MFA including TOTP, push, and hardware keys, social login federation, user management UI and APIs, compliance certifications, key management and rotation, anomaly detection and brute force protection, audit logs, and usually a recovery and account linking flow that took years of edge case handling to get right. This is genuinely a lot. The cost is money (especially at scale), lock in, and a reduced ability to customize behavior at the protocol layer. You also inherit whatever bugs or limitations the vendor has, and you are subject to their API changes and deprecation cycles.

Self hosting an open source identity server gives you full control, no per user fee at scale, and the ability to customize deeply. The cost is that your team now owns a high stakes security surface with a real on call obligation. Every CVE in the identity server is yours to patch. Every cryptographic primitive is yours to configure correctly. Every upgrade is yours to test. This is not necessarily the wrong call, for organizations with the expertise and the compliance requirements that demand it, self hosting is correct. But it must be entered with clear eyes.

The hybrid is common in practice: use a managed IdP for the core authentication flows (login, MFA, token issuance), and build the authorization layer, fine grained permissions, resource ownership, role management, in your own application. This keeps the highest stakes crypto and protocol work off your plate while retaining control over the policy logic that varies most by product.

(c) Standards Judgment, Applying and Deviating with Intent.

By rung 10, you know the OAuth2 and OIDC specifications well enough to implement them. The master level skill is knowing them well enough to apply them appropriately and to recognize when a real requirement pushes you off the standard path, and to handle that deviation deliberately rather than accidentally.

The security best current practice documents that exist in the OAuth2 ecosystem, the OAuth 2.0 Security BCP and the OAuth 2.0 for Browser Based Apps document, among others, consolidate hard won lessons from real world attacks into guidance. Following them is not bureaucratic box ticking. It is learning from other people's breaches without having to experience your own. A senior identity architect reads these documents not to memorize them but to internalize the reasoning: why is the implicit grant deprecated? Because tokens in the fragment are visible to the browser history and injected scripts. Why is PKCE required for public clients? Because the authorization code alone is not sufficient protection against interception. The reasoning is the specification; the spec text is just the summary.

Where you may legitimately deviate: real product requirements sometimes push against standard flows. An embedded device with no browser cannot do an authorization code redirect flow in the normal way; the device authorization grant exists for exactly this reason and is a standards sanctioned deviation. An enterprise customer may require SAML federation even though you'd prefer OIDC; SAML is a legitimate standard even if it's more operationally complex. A mobile application running on a secure enclave may have device binding requirements that go beyond what basic OAuth2 specifies.

The discipline is: deviate on purpose, document why, understand the threat model delta introduced by the deviation, and compensate for it explicitly. "We added a nonstandard claim to the JWT because our API gateway needs it" is fine if you've thought through whether that claim could be forged and whether the gateway validates the signature. "We skipped PKCE because it felt like extra complexity" is not fine, that's an accidental deviation with an unexamined threat model.

The same "we did X instead of Y" sentence is either a defensible architecture decision or a latent vulnerability, depending only on whether the right two questions were asked.

The absolute non negotiables that never admit deviation:
You do not roll your own cryptographic primitives. You use audited libraries. The number of teams that have broken their own token signing by reimplementing HMAC SHA256 incorrectly is not zero.
You do not implement your own JWT validation from scratch. The number of subtle bugs in JWT validation, alg:none acceptance, algorithm confusion between RS256 and HS256, failure to validate aud, is high enough that every language ecosystem has a well tested library. Use it.
You do not invent your own password hashing scheme. bcrypt, scrypt, or argon2id. That is the list.

(d) Defense in Depth, The Layers.

Defense in depth in identity means designing the system so that the compromise of any single layer does not result in a complete breach. Each layer is named, motivated by a specific threat, and implemented explicitly.

Layer 1, Multi factor authentication and step up authentication.

MFA addresses the threat that a password alone is insufficient proof of identity. Passwords are phished, reused, leaked in third party breaches, and brute forced. A second factor, TOTP, a push notification to a registered device, a hardware security key, significantly raises the cost of impersonation because the attacker must compromise two independent channels simultaneously.

Step up authentication extends this: rather than requiring MFA at every login, you require it at the moment a user attempts a high value action. Changing an email address, initiating a large financial transaction, accessing an admin panel, deleting an account. The session remains authenticated at the baseline level, but the system demands re verification before crossing the high value threshold. This is the right balance between friction and security for most consumer products. The mechanism is typically a claim in the id token or session indicating the authentication method and time, your application checks this and redirects for re authentication if the claim is insufficient for the action being requested.

Layer 2, Sender constrained tokens.

The standard OAuth2 bearer token has one serious weakness: anyone who possesses it can use it. If an access token is stolen, intercepted in transit, exfiltrated from a log, captured via an XSS attack, the attacker has full access for the token's remaining lifetime. Bearer semantics mean possession equals authorization.

Sender constrained tokens bind the token to the client that is authorized to use it. The two major mechanisms are DPoP (Demonstrating Proof of Possession) and mTLS (mutual TLS). In both cases, the client proves at the time of use that it holds the private key that was registered when the token was issued. A stolen token is useless to an attacker who does not also have the private key. At the conceptual level: the token is no longer a bus pass that anyone can present, it is a signed check that only clears if the presenter's signature matches the account holder's.

DPoP is an application layer mechanism where the client generates an asymmetric key pair, binds the public key to the token during issuance, and then signs a small proof object on every request that includes the HTTP method, the URI, and a nonce. The resource server verifies both the access token and the DPoP proof. mTLS is a transport layer mechanism where the client certificate presented during the TLS handshake is bound to the token. Both mechanisms significantly raise the bar for token theft being useful to an attacker.

A stolen bearer token is a usable credential, a stolen DPoP bound token by itself is not.

These are not universally deployed yet, but they represent the direction the standards are moving for high value and regulated use cases. An identity architect should know they exist, understand why they exist, and be able to articulate when the additional complexity is warranted.

Layer 3, Device binding and anomaly detection.

Even with MFA and sender constrained tokens, a determined attacker who has fully compromised a legitimate user's device can still act as that user. Device binding, registering a device fingerprint or a device specific credential at enrollment time and requiring it at authentication time, adds a layer of "something you have" that is harder to exfiltrate than a password or TOTP secret. Passkeys (FIDO2/WebAuthn) are the current standards backed expression of device binding and deserve serious attention for any product targeting users at high risk of credential phishing.

Anomaly detection is the detective layer: assuming that all your preventive layers might fail, you watch for behavior that doesn't fit the pattern. A login from a new country three minutes after a login from the user's usual location. A burst of API requests with the same access token from two different IP addresses. A sequence of failed MFA attempts followed by a success. These signals don't prove an attack, but they raise the probability enough to trigger additional verification or session termination. This layer does not prevent breaches, it shortens the window between breach and detection.

Layer 4, Least privilege scopes and short token TTLs.

The authorization code and OAuth2 scopes exist precisely to implement least privilege: the access token should carry the minimum permissions required for the task at hand, nothing more. An application that only reads a user's profile should not hold a token that can also write to their account or access their billing information. An internal service that only reads from one database table should not hold credentials that can write to all tables.

Short TTLs implement temporal least privilege: access tokens that expire in minutes rather than days dramatically limit the window in which a stolen token is useful. The corresponding cost is the need for refresh token infrastructure, but that cost is worth paying. Broad scopes and long TTLs are the identity equivalent of leaving your keys in the car, convenient, and occasionally disastrous.

Layer 5, Disciplined secret and key management with rotation.

Keys and secrets are the cryptographic foundation of everything else in identity. The private key that signs JWTs. The client secret that authenticates your server to the authorization server. The symmetric key that encrypts refresh tokens at rest. If any of these are compromised, an attacker may be able to forge tokens, impersonate your service, or decrypt stored credentials.

Key management has three non negotiable properties. First, keys must never be hardcoded in source code or committed to version control. They live in secrets management systems, environment variables at minimum, dedicated secret stores at best. Second, keys must be rotatable without service downtime. This means your JWT validation must support multiple active public keys (via JWKS) so that you can issue tokens signed with a new key while still validating tokens signed with the old one during the rotation window. Third, rotation must actually happen on a schedule, not only after a suspected compromise. Rotation under pressure, after you suspect a key has leaked, is operationally chaotic. Rotation on a routine schedule is boring. Build the boring.

Layer 6, Audit logging and the ability to answer "what happened."

Authentication events, token issuance, MFA challenges, permission grants, admin actions, all of these should produce immutable audit logs that can be queried after the fact. This is not primarily a compliance requirement (though it satisfies many of them). It is the layer that makes recovery possible: when an incident occurs, you need to be able to reconstruct the sequence of events, identify the first indicator of compromise, and scope the blast radius. Without this layer, you are blind.

The Workflow (Copy This).

Use this sequence when you are making or auditing an identity architecture decision for a real system.

Step 1, Write down your threat model before any other decision.
Who are your users? What are they protecting? Who are your adversaries? What do those adversaries gain if they compromise an account? What is the blast radius of a compromised admin credential vs a compromised end user credential? You cannot evaluate security decisions without this context. A single page is enough; it does not need to be a formal document.

Step 2, Inventory your compliance and regulatory requirements.
Do you need SOC 2, FedRAMP, HIPAA, PCI DSS, or other certifications? Are there data residency requirements? Are there audit trail requirements with specific retention periods? These constraints may eliminate entire categories of options before you evaluate any of them.

Step 3, Assess your team's identity expertise honestly.
Not "can we learn this", that answer is always yes given infinite time. The question is "do we currently have, or can we staff for, someone who will own identity security as a specialty and be available for incidents?" If the answer is no, lean toward managed IdP for the core protocol work.

Step 4, Make the build vs buy call explicitly, naming your top three criteria.
Write it down. "We are choosing managed IdP / self hosted / hybrid primarily because criterion 1, secondarily because criterion 2, accepting the trade off of the main cost of this choice." This forces you to have a rationale rather than a preference.

Step 5, Map your defense in depth layers to your threat model.
For each threat you identified in step 1, identify which layer or layers defend against it. If a threat has no defending layer, you have a gap. Name it explicitly and decide whether to address it now or accept the risk and document it.

Step 6, Identify any deviations from standard guidance and justify them.
Walk through the relevant best current practice guidance for your stack. For each place where your design differs from standard guidance, ask: is this an intentional deviation with a named reason, or is it an accidental gap? For intentional deviations, document the reason and the compensating control.

Step 7, Write down your key rotation and secret management plan.
Where do secrets live? How are they rotated? Who has access? What is the runbook if you suspect a key has been compromised? "We'll figure it out if it happens" is not a plan.

Step 8, Define your observability requirements for identity events.
What events do you log? Where are they stored? How long are they retained? Who gets alerted on anomalies? Does your team have runbooks for common identity incidents?

Produce the Artifact.

The output of this rung is a one page identity architecture decision memo. Copy and fill in this template:

A good memo is readable in five minutes and contains no vague language. "We will handle security properly" is not a statement in a good memo. "Access tokens expire in 15 minutes; refresh tokens rotate on use with reuse detection triggering revocation of the entire token family" is.

Pitfalls.

Pitfall 1: Buying an IdP and treating security as "handled."
The tell: your team has no threat model for the integration layer. No one can answer "where do tokens go after issuance?" or "what happens if our redirect URI is misconfigured?" The integration of even the best managed IdP into a real application has a significant attack surface that is entirely your team's responsibility. Tokens flow into your app, get stored somewhere, get validated somewhere, get forwarded to downstream services. Every one of those steps carries risk.
Fix: after integrating any managed IdP, write out a data flow diagram for a full authentication cycle and trace every place a token exists in memory, in a cookie, in a header, in a log. For each location, ask: who can access this? What happens if it's stolen? Then own the answers.

Pitfall 2: Rolling your own cryptography or protocol to feel in control.
The tell: a comment in the codebase that says something like "we implemented our own token validation because we needed more flexibility." Or a homegrown session token format that uses a custom HMAC implementation "because the library felt like overkill." Or a bespoke login flow that resembles OAuth2 but predates the team's familiarity with it.
Fix: there is no fix that doesn't involve replacing the homegrown component with a standardized, audited implementation. The cost of this is real. The cost of not doing it is a latent vulnerability with a timer attached. This is the cardinal sin of security engineering; it compounds over time as the homegrown system accumulates undocumented behavior that no one dares change.

Pitfall 3: Single factor authentication for high value actions.
The tell: an admin panel accessible with just a password. A payment flow that requires no re authentication. A credential change endpoint that asks only for the current password without a second factor.
Fix: enumerate your high value actions explicitly and require step up authentication at each. The re authentication requirement should not be silently skippable by a long lived session. The claim in the session or token indicating the authentication method must be checked at the action boundary, not assumed from the fact that the user is logged in.

Pitfall 4: Long lived, broadly scoped tokens.
The tell: access tokens that expire in hours or days. A single API token with admin scope used for all service to service communication. A "super token" that a developer provisioned months ago that grants access to everything and has never been rotated.
Fix: default to short access token TTLs, fifteen minutes is a reasonable starting point for most use cases. Default to the narrowest scope that satisfies the use case. Audit all long lived credentials in your system periodically; many organizations are surprised by how many "temporary" tokens are still active years later.

Pitfall 5: Secrets and keys with no rotation plan.
The tell: the private key that signs your JWTs was generated at initial setup and has never been changed. The client secret for your server to IdP integration is the one that was generated at account creation. No one on the team knows the rotation procedure, or whether the system even supports rotation without downtime.
Fix: make rotation testable and routine before you need it under pressure. Build JWKS support so that your validation layer can handle multiple active keys. Document the rotation runbook. Schedule a rotation drill. The goal is that rotating a key is a boring operational task, not an emergency operation.

Pitfall 6: Deviating from standards by accident rather than on purpose.
The tell: someone asks "why don't we use PKCE?" and the answer is "I wasn't sure we needed it for our use case" rather than "we evaluated it and our confidential server side client makes it unnecessary, though we added it anyway for defense in depth." Or: your JWT validation does not check the aud claim because the developer who wrote it didn't know that was important.
Fix: treat standards as the default and deviations as requiring explicit justification. For any JWT validation, run through the required checks as a checklist: signature, alg, exp, nbf, iss, aud. For any OAuth2 integration, walk through the relevant BCP checklist. Gaps found by this process are almost always accidental rather than intentional, and they are usually easy to fix once identified.

Terms Used.
Identity provider (IdP): A system responsible for authenticating users and issuing identity and access tokens. Can be a managed third party service or a self hosted system.
Build vs buy: The architectural decision of whether to implement a capability in house or procure it from a vendor. In identity, this is a risk allocation decision as much as a cost decision.
Managed IdP: An identity provider operated by a third party vendor. The vendor handles protocol implementation, MFA, key management, and compliance certifications; the customer integrates via standard protocols.
Self hosted: Running an identity server on infrastructure you control. You retain full control and full responsibility.
Lock in: The degree to which switching away from a vendor is difficult due to data migration, integration changes, or protocol dependencies. Identity systems have high lock in because user credentials and account linkages live in the IdP.
Defense in depth: A security strategy that layers multiple independent controls so that the failure of any one layer does not result in a complete breach. Each layer is designed to assume the others might fail.
Multi factor authentication (MFA): Requiring proof of identity from two or more independent categories: something you know (password), something you have (device or hardware key), something you are (biometric). Mitigates credential theft by requiring multiple independent compromises.
Step up authentication: Requiring additional or stronger authentication at the moment a high value action is attempted, even if the user has an existing authenticated session. The session remains valid at a lower assurance level; the sensitive action requires a higher assurance level.
Sender constrained token: An access token cryptographically bound to the client that requested it, so that mere possession of the token is insufficient to use it, the client must also prove possession of an associated key on each request.
DPoP (Demonstrating Proof of Possession): An application layer sender constraining mechanism. The client generates a key pair, binds the public key to the token at issuance, and signs a proof object on every request. The resource server verifies both the token and the proof.
mTLS (mutual TLS): A transport layer sender constraining mechanism. The client presents a certificate during the TLS handshake; the token is bound to that certificate's thumbprint. Both ends of the connection authenticate each other.
Device binding: Associating authentication with a specific registered device, so that a credential stolen from one device cannot be used from another. Passkeys/FIDO2 are the current standards expression of this.
Least privilege: The principle that any credential, token, or account should have only the permissions required for its specific task, no more. Applied to tokens via narrow scopes and short TTLs.
Key rotation: The practice of periodically replacing cryptographic keys with new ones and retiring old ones, limiting the damage window if a key is compromised. Requires systems to support multiple active keys during a transition window.
Secret management: The discipline of storing, accessing, distributing, and rotating credentials and cryptographic keys without exposing them in source code, logs, or untrusted systems.
Best current practice (BCP): A category of standards documents that codify the current community consensus on how to apply a protocol securely, based on accumulated real world experience. In the OAuth2 ecosystem, the relevant BCP documents consolidate known attacks and recommended mitigations.
Threat model: A structured analysis of what assets you are protecting, who might attack them, how they might do so, and what the impact of a successful attack would be. The prerequisite to any security architecture decision.
Blast radius: The scope of damage that results from a successful attack. A compromised end user account has a smaller blast radius than a compromised admin credential or signing key.
Anomaly detection: The practice of monitoring authentication and authorization events for patterns that deviate from a user's or system's normal behavior, and treating those deviations as signals of potential compromise.

Going Deeper.

Read (conceptual, no specific URLs required):
The OAuth 2.0 Security Best Current Practice document and the OAuth 2.0 for Browser Based Apps document are the primary references for applying OAuth2 securely. Read them not to memorize every line but to internalize the reasoning behind each recommendation, the "why" behind the mitigations is what you need to retain.
Your managed IdP's integration security guidance. Every major provider publishes recommendations for how to integrate their system securely into your application. These are often underread by the teams that most need them.
The FIDO Alliance's documentation on passkeys and WebAuthn for a grounded understanding of where device binding and phishing resistant authentication is heading.

Practice:
Fill in the decision memo template for a real system you own or have worked on. Even if the system is already built, doing the retrospective is valuable, you will almost certainly find at least one gap or one accidental deviation.
Run a tabletop exercise: given your current identity architecture, what is the attacker's path if they compromise a single end user credential? An admin credential? The signing key? For each path, identify which defense in depth layer stops them and what the impact is if that layer fails.
Audit all long lived tokens and secrets in one of your systems. Count them, note their scopes, and check whether a rotation plan exists for each.

Bridge, returning to rung 1 as a designer:
You started this ladder by separating two questions: who are you, and what may you do? Every system you have built or integrated since then encodes some answer to those questions, whether you designed it deliberately or not. The master level move is to walk back up the ladder consciously. Find each system you own. Ask: where does it authenticate? Rung 1. How does it keep that authentication alive? Rung 2. Where are the tokens stored, and what attacks does that expose? Rung 3. If it uses JWTs, is the validation complete? Rung 4. Is the strategy stateful or stateless, and is the revocation model adequate? Rung 5. Is delegated authorization done via a standard grant with proper state and redirect handling? Rung 6. Is PKCE in place for any public client? Is the id token used for authentication rather than the access token? Rung 7. Are tokens short lived with proper refresh rotation? Is logout real? Rung 8. Is SSO federation via a standard mechanism? Is there a BFF pattern protecting token exposure in the browser? Rung 9. And finally: is the build vs buy call explicit and justified? Are the defense in depth layers named and motivated? Are deviations from standards intentional? Rung 10.

The ladder is not a curriculum to complete and set aside. It is the design checklist you run every time you inherit a system or start a new one. The mark of a master is not that you have memorized the answers, it is that you know exactly which questions to ask, in which order, and what it means when the answer is missing.


Part 15. Debug.

Web Auth & Identity: Debugging at Staff Level.
How auth actually fails, the taxonomy, the first 15 minutes triage order, how to bisect a redirect chain, the nightmare bugs (clock skew, key rotation, SameSite, refresh races), the false trails that eat afternoons, and when a staff engineer stops root causing and just stabilizes the login.

Auth is the layer where "it works" and "it's exploitable" look the same from the happy path, and where "it's broken" and "it's correctly rejecting you" also look the same. That double ambiguity is what makes auth debugging its own discipline. A failing login is not like a failing API call, the request often succeeded, and something downstream chose not to trust it. Your job is almost never to find a crash. It's to find the exact place where two parties, browser, authorization server, your verifier, disagreed about what a request meant: whose token it was, whether it was still valid, whether the cookie should have come along for the ride.

How this layer fails.

The characteristic failure modes of web auth are specific, and naming them is half the battle:
The cookie that wasn't sent. The server set it; the browser stored it; the next request didn't carry it. Cause is almost always a scope/attribute mismatch, SameSite suppressing it on a cross site hop, Secure dropping it on a plain HTTP leg behind a TLS terminating proxy, or a Domain/Path that doesn't cover the request. The symptom is "randomly logged out" or "login loops forever."
The token that's valid but not for you. It verifies, exp is fine, signature checks, but aud names a different resource server, or iss is an issuer you shouldn't trust. The audience confusion class from L04: a real token, wrong door.
The verification that trusts the attacker's header. and RS256 verified as HS256 algorithm confusion (L04), the verifier believed the token's own claim about how to verify it. This one doesn't look like a bug; it looks like everything working, including for the attacker.
The key the verifier can't find. A kid in the token header that isn't in the cached JWKS, because the provider rotated keys (L08) and your cache is stale. Symptom: all logins break at once, no deploy.
The clock disagreement. exp/nbf are absolute timestamps; if your server's clock and the issuer's drift, tokens expire "too soon" or are "not yet valid." Intermittent, environment specific, maddening.
The redirect that derailed. In the authorization code grant (L06), a redirect uri that doesn't exactly match what's registered, a missing/echoed wrong state, or a code that's never exchanged. The flow visibly stops mid chain.
The refresh race. Two tabs redeem the same refresh token near simultaneously; with rotation + reuse detection (L08) the second redemption looks like theft and nukes the whole family, logging out a legitimate user. A correct security control firing on a benign race.
The session that isn't shared. Stateful sessions (L05) where server B can't see the session server A created, a store coordination failure that presents as "logged in, then not, then back."
The logout that didn't. A "logged out" user whose short lived access token still works until it expires (L08), or an SSO session still live at the identity provider (L09) that silently re logs them in.

The triage sequence, the first 15 minutes.

Order matters because each step cheaply eliminates a whole category, so you never do expensive work to rule out something a ten second check could have.
Read the actual failure, not the user's summary. "I can't log in" spans ten of the failures above. Get the exact symptom: rejected at login, or logged out after? A loop, or a hard error? One user or everyone? One environment or all? This single distinction, scope, routes everything that follows.
Is it everyone, or one user? Everyone at once with no deploy screams the other party: key rotation (JWKS), cert expiry, clock, a provider outage. One user points at that user's state: their cookie, their token, their session, their session store row. You are cutting the universe in half before touching code.
Is it new, or newly noticed? "Started at 3:14am, no deploy" is a time triggered failure, an expiry, a rotation, a threshold crossing. "Started when we shipped" is a code/config change. Different investigations entirely; don't mix them.
Decode the token / inspect the cookie, the cheap read. If tokens are involved, decode one offline (see tools) and read alg/kid/exp/iss/aud as a checklist, that alone usually names the failing check. If it's cookie/session, open DevTools and confirm the cookie's real attributes and whether it's being sent. This is the highest information, lowest cost move; do it before forming theories.
Isolate browser vs server. Replay the failing request with curl (no auto cookies, no auto redirects). If it fails identically outside the browser, the server is rejecting it, go to verification. If it works outside the browser, the bug lives in the browser's cookie/SameSite/CORS machinery, go to DevTools and the redirect chain.

Only after these five do you start reading verification code. The point of the order is that steps 1, 3 cost seconds and eliminate most of the taxonomy; steps 4, 5 localize what remains to server side verification or browser side transport, two very different afternoons.

Localizing the fault, how to cut the search space in half.

Auth flows are chains, and chains bisect beautifully.
Bisect the redirect chain. The authorization code grant is a sequence of hops: app becomes authorization server becomes consent becomes callback becomes token exchange becomes API. Turn off auto redirect and walk it one 302 at a time. At each hop ask: did the expected parameters (state, code, redirect uri, scope) arrive intact? The first hop where something is missing or wrong is your fault site. You've gone from "login is broken" to "the callback dropped state" in a handful of requests.
Bisect the verification checklist. A token rejection is a specific step failing: signature, alg, exp, nbf, iss, aud, or kid lookup. Instrument or decode to find which, don't debug "the token is bad," debug "the audience check rejected it." Each answer points somewhere completely different (wrong key vs wrong clock vs wrong provider vs stale JWKS).
Bisect the trust boundary. Everyone vs one user (triage step 2) is itself a bisection: it cleaves shared infrastructure faults (keys, certs, clock, provider, store) from per principal faults (this cookie, this token, this session). Never investigate both at once.
Bisect by environment. Works in staging, fails in prod = something environmental, and auth's environmental surface is small and well known: the TLS termination topology (Secure cookies), the domain layout (SameSite, cookie Domain), the registered redirect URIs, and the provider/tenant. Diff those four between environments and the bug usually falls out.
Bisect time. For "expired too soon"/"not yet valid," compare your server's clock, the issuer's clock, and the token's iat/exp/nbf. If the gap explains the rejection, you've found it without reading a line of auth logic.

The hard bugs.

Clock skew (the intermittent that isn't). exp and nbf are absolute instants, so a verifier whose clock drifts ahead sees valid tokens as expired and one that drifts behind sees future dated tokens as nbf invalid. It's intermittent (only near the threshold), environment specific (only the drifting host), and invisible to the token itself. How you corner it: stop treating it as a token bug and treat it as an infrastructure bug, check NTP/clock sync across every verifying host and the issuer, and compare the token's timestamps against each host's wall clock, not "the clock." A small, deliberate leeway is the standard mitigation, but the root fix is clock discipline.

JWKS key rotation (the "we changed nothing" outage). The provider rolls its signing key; new tokens carry a new kid; your verifier's cached JWKS still has only the old key, so it rejects every fresh token, a total login outage triggered by someone else's routine maintenance (L08). How you corner it: it announces itself as all users at once with no deploy (triage steps 2, 3). Confirm by pulling the current JWKS and comparing its kids to your token's kid and your cache's contents. The real fix is a JWKS cache that refetches on an unknown kid rather than only on a timer.

SameSite and the cross site cookie (the browser only ghost). A /Lax cookie is correctly not sent on a cross site request, including some OAuth callbacks and embedded/cross domain contexts, so the session vanishes on exactly the hop that needs it, and only in a real browser navigation, never in curl. Third party cookie deprecation makes this worse over time (L09). How you corner it: reproduce in DevTools (it won't reproduce in curl, that mismatch is the fingerprint), then read the cookie's SameSite against the cross site nature of the failing hop. The fix is architectural (often the BFF pattern from L09), not a bigger cookie.

The refresh token race (the security control that fires on the innocent). Two tabs, one expiring access token, both trigger a refresh; with rotation + reuse detection the second redemption presents an already used refresh token, the exact signature of theft, so the server revokes the whole family and logs out a legitimate user (L08). How you corner it: the tell is a reuse detection/family revocation event without other theft indicators, correlated with concurrent requests from the same user. You don't want to weaken the control; you fix the client to serialize refreshes (single flight, so concurrent callers await one in flight refresh) so benign concurrency stops looking like an attack.

Algorithm confusion / (the bug that looks like success). The verifier trusts the token's own header about how to verify it, so an attacker downgrades to none or gets an RS256 verifier to treat the public key as an HS256 secret, and forged tokens sail through (L04). This is a nightmare precisely because nothing looks broken; the system happily authenticates the attacker. How you corner it: you don't find this by watching failures, you find it by auditing. Confirm the verifier pins the expected algorithm and never derives it from the token header, and that it uses a vetted library configured strictly. Treat any accepted token with an unexpected alg as a live incident, not a curiosity.

False trails.
"The token decodes fine, so it's valid." Decoding ignores the signature by design (L04). A perfectly readable, sensible looking payload can be forged, expired, or for the wrong aud. Decoding tells you what the token claims, never whether to trust it, chasing "the claims look right" is chasing nothing.
"We didn't deploy, so it's not us." Auth is a two party protocol. Key rotation, cert expiry, clock drift, and provider changes break your system with zero changes on your side. "Nothing changed" is a clue pointing outward, not an alibi.
"It's a permissions problem." A 403 sends people down the authorization rabbit hole when the real fault is authentication, the identity never got established (cookie not sent, token rejected), so there's no principal to authorize. Confirm who the server thinks you are before debugging what you're allowed to do; the authn/authz split from L01 is a debugging tool, not just a concept.
"Add a longer expiry / disable SameSite / relax the check and it works." These "fixes" work because they remove the security control that was doing its job. The cookie wasn't sent for a reason; the token expired for a reason. Loosening the constraint hides the real transport or clock or architecture bug and ships a vulnerability. Treat "it works when I weaken it" as confirmation you found the right control, then fix the actual cause.
"It's flaky, must be the network." Intermittent auth failures are more often clock skew near a threshold, a load balanced session store miss (L05), or a refresh race than genuine network flakiness. "Flaky" is a symptom to explain, not a diagnosis to accept.

When to stop debugging.

Auth outages have an unusual property: the mitigation is often cleaner than the fix, because the failure is frequently a stale cache, a rotated key, or a drifting clock, state, not code. A staff engineer reads the room and stabilizes first when:
It's all users down (total login outage). This is a revenue and trust emergency; you restore login now and root cause after. For a stale JWKS, forcing a cache refetch restores service in seconds. For a bad deploy to the verifier, roll back, a rollback is a hypothesis test and a mitigation at once, and it's almost always the right first move for a login regression that started with a ship.
A security control is misfiring on real users (e.g. refresh reuse detection logging people out). You stabilize the user impact without disabling the control, a targeted client side serialization or a scoped rollback of the change that introduced the concurrency, never "turn off reuse detection," which would blind you to actual theft.
You suspect active exploitation (unexpected alg, forged tokens, anomalous reuse). Here "stabilize" means contain: rotate the affected keys/secrets, revoke the suspect token families, and tighten verification, you stop the bleeding before you fully understand it.

Preserving evidence while you stabilize is the part juniors skip and staff never do. Before you rotate a key, refresh a cache, or roll back: capture the failing token(s) (into a secure store, never a log or a chat), snapshot the current JWKS and your cache state, record the exact timestamps and affected user/tenant scope, and pull the relevant auth logs before they roll off retention. Rotation and rollback destroy the state that caused the bug, if you don't snapshot it first, you fix the outage and permanently lose the ability to explain it, which guarantees a repeat. Mitigate fast; capture first.

See also.
Tools, the instruments this playbook reaches for at each step
Concepts ladder (the route up), the terminology and rungs every failure mode here builds on
Threat modeling, reasoning about attackers before they're the bug you're chasing
OWASP Top 10, the injection/XSS/misconfiguration context behind these auth failures
Incident response, the mitigate first, preserve evidence discipline generalized


Part 16. Tools.

Web Auth & Identity: Tools.
The staff engineer's instrument panel for auth, what to inspect a cookie with, how to read a token without leaking it, and what to wire up before the 2am login outage so the answer is already on the dashboard.

Auth has a cruel property, established back on rung one of the concepts ladder: a broken auth flow and a working one look identical from the happy path. Both let the right user in. The difference only shows up at the edges, the cross domain redirect, the token that expired mid request, the cookie that silently wasn't sent. So the tools that matter here are the ones that make the invisible parts of the exchange visible: the exact bytes of a header, the claims inside a JWT, the redirect chain of an authorization code grant, the keys behind a signature. You are almost never debugging your business logic. You are debugging what the browser, the authorization server, and your verifier each believed about a request.

The toolbox at a glance.

Core tools, deeply.

Browser DevTools, the Network and Application tabs.

What it is. The browser's own record of every request, response header, cookie, and redirect. For auth this is not a convenience, it is the source of truth, because the browser is a participant in every flow (it stores cookies, it follows redirects, it decides whether SameSite lets a cookie ride along).

How a staff engineer actually uses it. Not by glancing at status codes. You enable Preserve log first, because auth flows are a chain of redirects (login becomes authorization server becomes callback becomes app), and without preserve log the interesting requests scroll away the instant the page navigates. Then you read the flow as a story: does the on the login response carry the attributes you intended? On the next request, does the Cookie header actually come back, and if not, which attribute suppressed it? In the Application tab you confirm the cookie's real HttpOnly/Secure/SameSite/Domain/Path as the browser parsed them, which is frequently not what you thought you sent. This is how you catch the classic from L03: a token quietly living in localStorage where any XSS can read it.

One power move. When a cookie mysteriously "isn't sent," compare the Domain/Path/SameSite the browser recorded against the exact scheme+host+path of the request that should have carried it. Nine times out of ten the answer is right there, a cookie on a cross site callback, or a Secure cookie on a plain HTTP hop behind a proxy that terminated TLS upstream.

Its blind spot. DevTools shows you your browser's view. It cannot tell you what the server did with the token, whether verification passed, which key was used, why the claim was rejected. It also cannot see an HttpOnly cookie's value (by design), so it will show you that the cookie exists and rides along, but not what the server decoded from it.

A JWT decoder, used offline, deliberately.

What it is. A JWT is three base64url segments (header, claims, signature) per L04. A decoder splits and base64url decodes them so you can read the header's alg/kid and the payload's sub/iss/aud/exp/nbf.

How a staff engineer actually uses it. The tutorial move is "paste it into jwt.io." The staff move is to never paste a production or user token into a website you don't control, a JWT is signed, not encrypted, so its payload is readable, and pasting a live token into a third party page is an exfiltration you performed on yourself. You decode locally (a base64url split, or your language's JWT library in decode without verify mode) and you read the claims as a checklist: is exp in the past (expired too soon bug)? Is aud your service or someone else's (audience confusion, the token was minted for a different resource server)? Is iss the issuer you actually trust? Is alg what you pinned, or did something hand you none?

One power move. When a token is "rejected for no reason," decode the header alone and look at alg and kid before touching the signature. An alg you didn't expect is the algorithm confusion/ family from L04; a kid your verifier can't find in the JWKS is a key rotation problem, not a code problem. You've split the search space in two in ten seconds.

Its blind spot. Decoding proves nothing about validity, the whole point of a JWT is that the signature is what matters, and a decoder deliberately ignores it. A token that decodes to beautiful, correct looking claims can still be forged, expired, or for the wrong audience. Decoding tells you what the token says; only verification tells you whether to believe it.

curl (or any scriptable HTTP client).

What it is. An HTTP client with no cookie jar, no automatic redirect following, and no JavaScript, unless you explicitly ask for them. That absence is exactly what makes it a diagnostic instrument: it strips away all the browser's helpful magic so you can see the raw server behavior underneath.

How a staff engineer actually uses it. To answer one question: is this bug the browser or the server? You replay the failing request by hand, verbose mode  to see the real request and response headers, redirect following  to walk an authorization code chain step by step, and an explicit cookie jar ( to save, to send) to control precisely which cookie goes where instead of trusting the browser's SameSite decisions. When a bearer token "works in Postman but not in the app," you send the exact same header with curl and watch whether the resource server accepts it, isolating token validity from everything the front end wraps around it.

One power move. Turn off auto redirect and inspect one hop at a time. Auth bugs hide between redirects, a missing state on the callback, a code that never gets exchanged, a Location pointing at the wrong registered redirect URI. Following the chain one 302 at a time is how you find the exact hop where the flow derails.

Its blind spot. curl is not a browser: it won't run the SPA's JS, won't honor SameSite the way a real navigation does, and won't reproduce a bug that only manifests through the browser's cookie or CORS machinery. It proves what the server does; it can mislead you about what a user's browser will do.

The OIDC discovery document and the JWKS endpoint.

What it is. OIDC providers publish a discovery document at a well known path  listing the real authorization, token, and userinfo endpoints, the supported algorithms, and the jwks uri, which in turn serves the provider's public signing keys, each tagged with a kid.

How a staff engineer actually uses it. As the antidote to hardcoded assumptions. Before debugging a verification failure you fetch the discovery document to confirm you're even calling the endpoints the provider currently advertises (they drift, especially across environments). Then you fetch the JWKS and match the kid from your failing token's header against the keys on offer. This is the concrete machinery behind L08's key rotation story: when a provider rolls keys, tokens signed by the new key carry a new kid, and a verifier caching the old JWKS will reject every fresh token until it refetches.

One power move. When "all logins suddenly break" at a specific time with no deploy, suspect provider key rotation: pull the current JWKS, compare its kids to what your verifier cached, and check your cache's refresh behavior. A stale JWKS cache is the single most common "it broke and we changed nothing" auth incident.

Its blind spot. Discovery tells you what the provider offers, not what your app chose to trust. If your verifier is pinned to the wrong aud, the wrong issuer, or a stale key cache, the discovery document looks perfectly healthy while your verification keeps failing. It describes the provider, not your integration.

Structured auth logs and the session store.

What it is. Your own record of auth events, logins, token issuance, refreshes, revocations, reuse detection triggers, plus the ability to inspect the server side session store directly (the Redis/DB rows behind opaque session IDs from L02).

How a staff engineer actually uses it. Logs turn "a user says they got logged out" into a timeline: was a refresh token reused (the theft signature from L08, which should have revoked the whole family)? Did the session get regenerated at login (fixation defense) or not? Inspecting the session store directly answers "logged in on server A but not server B", the shared store coordination problem from L05, by showing whether the session row actually exists where the second server looks.

One power move. Log the decision, not just the event: on every auth failure, record which check failed (bad signature vs expired vs wrong audience vs unknown kid). That one discipline collapses most future investigations from an hour to a minute, the log already says which branch of the verification checklist rejected the request.

Its blind spot. Logs only contain what you thought to record, and they must never contain the secrets themselves, a token, session ID, or password in a log line is a breach waiting to be grepped. So the log can tell you that verification failed and why in the abstract, but if you logged the raw token to "make debugging easier," you've created a worse problem than the one you were solving.

Choosing under pressure.
"Login works locally but fails in production." Browser DevTools first, on the failing environment, with Preserve log on. Almost always a cookie attribute (Secure behind a TLS terminating proxy, SameSite on a cross domain callback) or a redirect URI that doesn't match what's registered. You are looking for the hop where a header changed.
"This token is being rejected." Offline JWT decode first, read alg, kid, exp, iss, aud before anything else. That single decode routes you to the right cause: expiry (clock/TTL), audience (wrong resource server), or kid (key rotation becomes go to the JWKS). Don't touch code until the decode tells you which check is failing.
"It broke at 3:14am and we didn't deploy." Suspect the other side: provider key rotation (fetch JWKS, compare kids and your cache), a certificate expiry, or a clock skew threshold crossing. Auth is a two party protocol; "we changed nothing" often means they did.
"Works in Postman/curl, fails in the browser." The delta is the browser's cookie/CORS/SameSite machinery. Reproduce in DevTools and compare the request the browser actually sent against the one curl sent, the missing header is your bug.

Setup that pays rent.

The staff move is that the incident is not the time to add logging, by then the evidence you needed has already scrolled past. Wire these up while things are calm:
Log every auth decision with its failure reason, issued, refreshed, revoked, and which verification check rejected a request, while scrubbing the secrets themselves. This is the single highest leverage instrument; it makes future triage a lookup instead of an investigation.
Emit a distinct, alertable event when refresh token reuse detection fires. That event is a probable token theft (L08). If it's buried in a log nobody watches, your best security signal is invisible exactly when it matters.
Monitor your JWKS cache freshness and your signing cert/key expiries as first class metrics. Both are silent, time triggered failures that take down all logins at once with no deploy to blame.
Instrument clock skew between your services and the authorization server. A surprising share of "expired too soon" / "not yet valid" (nbf) bugs are just drifting clocks crossing a threshold.
Keep a safe, non production JWT decode path and a discovery/JWKS fetch runbook ready, so triage doesn't start with someone improvising and pasting a live token into a random website.
Make sure your session store and structured logs are queryable by user and by time before you need to reconstruct one user's session timeline under incident pressure.

See also.
Debugging at Staff Level, the playbook that uses these instruments
Concepts ladder (the route up), the terminology every tool here assumes
Threat modeling, deciding what to instrument against before you build
Security headers, the cookie/CSP/SameSite machinery these tools inspect
Authorization, the "what may you do" half, once "who are you" is settled


Part 17. Dictionary.

Web Auth & Identity, OAuth2/OIDC, Sessions & JWT, Dictionary.

Every term used across all ten rungs of this guide, defined in plain English. Use this as a lookup reference while working through the lessons.
Access token: A credential, usually a short lived string, that a client presents to a resource server to prove it has been granted permission to act. It says "you may do X" but does not by itself prove who you are, it proves only that authorization was granted, and it expires quickly so a stolen copy has limited shelf life.
Algorithm confusion: An attack where an adversary exploits a JWT library's willingness to accept a different signing algorithm than the one the server intended. The classic form tricks a server expecting RS256 (asymmetric) into verifying a token with HS256 (symmetric) using the server's own public key as the secret, producing a forgeable signature. Pinning the expected algorithm server side closes the gap.
alg:none attack: A JWT forgery technique that exploits libraries that honor the header value, which the JWT spec allows to signal an unsigned token. An attacker strips the signature and sets alg to none; a naive library accepts the unsigned token as valid. Fix: never accept in production and reject tokens whose algorithm does not match what you expect.
Anomaly detection: A security layer that flags authentication or token use patterns that deviate from a baseline, a refresh token used from two different continents in ten minutes, a sudden burst of failed logins, or an access token used after the account was suspended. It is a compensating control for threats that valid credentials alone cannot stop.
Assertion (SAML): The XML document that a SAML identity provider signs and delivers to a service provider as proof of a user's identity and attributes. It is SAML's rough equivalent of an OIDC id token, a signed, time bounded statement saying "this user authenticated successfully and here are their attributes."
Authentication: The act of verifying that something or someone is who it claims to be, answering "who are you?" A password check, a biometric scan, or validating a signed token are all authentication mechanisms. It is a prerequisite for authorization but a separate concern.
Authorization: The decision about what an authenticated identity is allowed to do, answering "what may you do?" Even after you know who someone is, authorization determines which resources and actions they can access. OAuth2 is an authorization framework; OIDC extends it to also cover authentication.
Authorization code: A short lived, single use code that an authorization server returns to the client's redirect URI after the user consents. The client exchanges this code at the token endpoint for actual tokens. Its brevity and single use nature mean that even if it is intercepted in the URL, it is nearly useless without the client secret (or PKCE verifier) required to redeem it.
Authorization code grant: The OAuth2 flow in which the authorization server redirects the user's browser back to the client with an authorization code, which the client then exchanges server side for tokens. It keeps tokens out of the browser's URL and is the recommended grant for web apps; with PKCE it is also correct for public clients.
Authorization server: The OAuth2 component that authenticates the resource owner, obtains their consent, and issues tokens. In "Login with Google," Google is the authorization server. It owns the token endpoint, the authorization endpoint, and the JWKS endpoint.
aud (audience claim): A JWT claim declaring the intended recipient(s) of the token. A resource server must reject any token whose aud does not include its own identifier, otherwise a token issued for service A could be replayed against service B.
Back channel logout: A logout mechanism in which the identity provider sends a signed logout token directly to registered service endpoints over a server to server HTTP call, without involving the browser. Because it does not rely on the user's browser, it is more reliable than front channel logout but requires each service to expose an HTTPS endpoint.
Backend for Frontend (BFF): An architectural pattern in which a server side component sits between a browser based app and downstream APIs, handling the OAuth2/OIDC flow itself and storing tokens server side behind a session cookie. The browser never sees a token, eliminating the XSS token theft risk entirely. The BFF acts as a confidential OAuth2 client on the browser's behalf.
Base64url: A variant of Base64 encoding that replaces with and with, and omits padding characters, making the output safe to embed in URLs and HTTP headers without percent encoding. JWT headers, payloads, and signatures are all Base64url encoded.
Bearer token: A token where possession alone is sufficient to use it, whoever "bears" it can present it, with no additional proof of identity or ownership required. Access tokens are usually bearer tokens, which is why short lifetimes and HTTPS transport are essential: a stolen bearer token is immediately usable.
Best current practice (BCP): IETF documents (designated BCP rather than standards track RFC) that distill community consensus on operational or security guidance. OAuth 2.0 Security Best Current Practice (BCP 212) and OAuth 2.0 for Browser Based Apps are the key BCPs governing how OAuth2 should be deployed safely today.
Blast radius: The scope of damage if a security control fails or a credential is compromised. Designing for small blast radius means scoping tokens narrowly, expiring them quickly, and partitioning access so one stolen token cannot unlock everything.
Build vs buy: The decision whether to implement identity infrastructure yourself or delegate to a managed identity provider or auth platform. Because auth is both security critical and full of subtle edge cases, the default recommendation is to buy (or use a well audited open source identity server) unless you have strong, specific reasons to build.
Claims: Key value pairs inside a JWT payload that assert facts about the subject or the token itself, sub, exp, email, roles, and so on. Claims are signed but not secret; anyone with the token can read them. The signing only ensures they have not been tampered with after issuance.
Client (OAuth2): The application requesting access to a resource on behalf of the resource owner. In "Login with Google," your app is the client. Clients are either confidential (can keep a secret) or public (cannot).
code challenge: The value the client sends to the authorization server at the start of a PKCE flow, it is a Base64url encoded SHA 256 hash of the code verifier. The authorization server stores it and later verifies the real verifier matches, preventing an intercepted authorization code from being redeemed by anyone other than the original client.
code verifier: A cryptographically random string generated fresh for each PKCE authorization request. The client sends only its hash (code challenge) to the authorization server up front, then reveals the raw verifier when exchanging the authorization code for tokens. An attacker who intercepts the code cannot redeem it without the verifier.
Confidential client: An OAuth2 client that can securely store a client secret, typically a server side web application. Confidential clients authenticate to the token endpoint with their secret, adding a layer of assurance that token requests come from the legitimate application and not an impostor.
Consent: The step in an OAuth2 flow where the authorization server presents the requested scopes to the resource owner and asks them to approve. Consent is what makes OAuth2 "delegated", the user explicitly approves what the client may access, and the authorization server records that decision.
Content Security Policy (CSP): An HTTP response header that tells the browser which origins may load scripts, styles, images, and other resources. A strict CSP substantially reduces the ability of injected scripts (XSS) to exfiltrate data or tokens, making it an important defense in depth layer alongside secure cookie attributes.
Cookie: A small piece of data the server sends to the browser via the header, which the browser then echoes back on every subsequent request to the same origin. Cookies are the standard transport for session IDs and, in the BFF pattern, for same site session tokens.
Credential: Any secret used to prove identity or authorization, a password, a private key, a session token, a client secret, a certificate. Credentials must be stored and transmitted carefully because their compromise directly enables impersonation or unauthorized access.
Cross domain cookie: A cookie shared across different origins, typically used in third party or federated contexts. Browsers increasingly restrict cross domain cookies (ITP, privacy sandbox), which complicates legacy SSO designs that relied on them and accelerates adoption of redirect based federation.
Cross site request forgery (CSRF): An attack where a malicious site tricks a logged in user's browser into sending a state changing request to another site that the browser's cookies automatically authenticate. Because cookies are sent automatically, the target site cannot distinguish a legitimate request from a forged one without an additional check such as a CSRF token or SameSite cookie attribute.
Cross site scripting (XSS): An attack where an adversary injects malicious script into a page that runs in a victim's browser origin. XSS can read cookies that are not HttpOnly, exfiltrate tokens from localStorage, or make authenticated API calls on the user's behalf, making it the primary driver of secure token storage decisions.
CSRF token: A secret value the server embeds in forms or custom request headers that the browser cannot send cross origin, breaking the CSRF attack. The server rejects any request that does not include the correct token. Unlike cookies, scripts on a different origin cannot read or forge this value.
Defense in depth: A security principle that applies multiple independent controls so that the failure of any single one does not cause a catastrophic breach. In auth, this means combining short lived tokens, HttpOnly cookies, CSP, CSRF tokens, anomaly detection, MFA, and scope restrictions, no single layer is assumed to hold forever.
Delegated authorization: The OAuth2 model where a resource owner grants a client limited access to their resources on a resource server, mediated by an authorization server, without sharing their credentials with the client. "Delegated" emphasizes that the owner is choosing to delegate a narrow capability, not hand over full control.
Denylist (token): A server side store of revoked token identifiers (JTIs or opaque token IDs). When a client presents a token, the server checks the denylist and rejects any match. Denylists restore revocability to otherwise stateless JWTs but reintroduce the per request lookup cost that JWTs were often meant to eliminate.
Device binding: A technique that ties a credential or token to a specific device or hardware key so that stealing the token value without also having physical access to the device renders it unusable. Hardware backed keys (TPM, Secure Enclave) and proof of possession token schemes like DPoP implement forms of device binding.
Domain (cookie attribute): The Domain attribute on a header controls which hostnames the browser will send the cookie to. Omitting it scopes the cookie to the exact host that set it; setting it to allows all subdomains to receive it. Overly broad domain scoping expands the attack surface.
DPoP (Demonstration of Proof of Possession): An OAuth2 mechanism in which the client generates a fresh asymmetric key pair, attaches a proof of possession header to each token request and API call, and the server verifies that the caller holds the private key. This turns the access token into a sender constrained token, stealing the token value alone is not enough to replay it.
ES256: A JWT signing algorithm that uses ECDSA with the P 256 curve and SHA 256. Like RS256 it is asymmetric, so the private key signs and the public key verifies, but ES256 produces shorter signatures and is generally faster than RS256. It is a common choice for JWKS published tokens.
exp (expiration claim): A JWT claim containing a Unix timestamp after which the token must not be accepted. Servers must reject tokens whose exp is in the past. Short exp values limit the window in which a stolen token can be misused.
Exfiltration: The act of stealing and transmitting data outside a system's security boundary, in auth contexts, most commonly stealing tokens or session cookies via XSS, network interception, or log exposure. Storage and transport choices (HttpOnly cookies, TLS, short TTLs) are the primary mitigations.
Front channel logout: A logout mechanism that loads logout URLs for all active sessions in hidden iframes or redirects, relying on the user's browser to send those requests. It is simpler to deploy than back channel logout but unreliable: if the browser is closed or a frame is blocked, sessions may not actually terminate.
Horizontal scaling: Running multiple instances of a service in parallel to handle load. Stateful session stores require shared external storage (Redis, database) to work across instances; stateless JWT based auth avoids that coordination but trades it for the revocation complexity described in Rung 5.
HS256: A JWT signing algorithm using HMAC SHA256 with a shared symmetric secret. Both signing and verifying use the same key, so every party that can verify tokens can also forge them, acceptable for a single service system but dangerous in multi service architectures where the key must be distributed widely.
HttpOnly: A cookie attribute that prevents client side JavaScript from reading the cookie value. An HttpOnly session cookie is invisible to XSS payloads that call document.cookie, making it the primary defense against cookie theft via script injection. It does not protect against CSRF.
iat (issued at claim): A JWT claim containing the Unix timestamp when the token was created. Used to calculate token age, enforce maximum lifetime policies, and detect tokens that predate a password change or logout event.
id token: An OIDC specific JWT issued alongside the access token that carries verified claims about the authenticated user, sub, email, name, and so on. The id token is proof of authentication; it must be validated by the client (signature, iss, aud, exp, nonce) and must never be sent to APIs as an access credential.
Identity provider (IdP): The system that authenticates users and asserts their identity to relying parties. Google, Microsoft Entra, Auth0, and Okta are all identity providers. In OAuth2/OIDC terms the IdP is the authorization server; in SAML it is the SAML IdP.
Idle timeout: A session expiry policy that terminates a session after a period of inactivity, regardless of the absolute session lifetime. It reduces risk from unattended browsers without forcing users to re authenticate during active use.
Implicit grant: A legacy OAuth2 flow that returned tokens directly in the URL fragment without a code exchange step, designed for single page apps before CORS was reliable. It is deprecated in OAuth 2.1 because tokens in URL fragments are exposed to the browser history, referrer headers, and any script on the page; the authorization code flow with PKCE replaces it.
iss (issuer claim): A JWT claim identifying who issued the token, typically the authorization server's URL. Clients and resource servers must verify that iss matches the expected issuer and reject tokens from unknown issuers.
JSON Web Token (JWT): A compact, URL safe token format consisting of a Base64url encoded header, payload, and signature separated by dots. The header declares the algorithm; the payload carries claims; the signature lets any party with the right key verify authenticity and integrity. JWTs are self contained, meaning the recipient does not need to call the issuer to validate them.
JWKS (JSON Web Key Set): A JSON document published at a well known URL by an authorization server, listing its public signing keys. Resource servers fetch the JWKS to verify JWT signatures without contacting the issuer per request. JWKS enables key rotation: the server publishes new keys in the set before retiring old ones, and clients pick the right key by kid.
kid (key ID): A hint in the JWT header that tells the verifier which key in a JWKS to use for signature validation. When an authorization server rotates keys, both old and new keys can coexist in the JWKS set distinguished by kid, allowing in flight tokens signed with the old key to remain valid during the transition.
Key rotation: The practice of periodically replacing signing keys with new ones to limit the window of damage if a private key is ever compromised. In JWKS based systems, the authorization server publishes the new public key before switching, so verifiers can cache both during the overlap window.
Least privilege: The principle that every component, user, and token should be granted only the minimum permissions needed for the task at hand. In OAuth2, this means requesting the narrowest scopes that satisfy the use case and issuing tokens scoped to specific resources rather than sweeping grants.
localStorage: A browser API that stores key value string data with no expiry, accessible to any JavaScript running on the same origin. Storing tokens in localStorage makes them readable by XSS payloads, which is why security guidance generally recommends HttpOnly cookies over localStorage for session credentials.
Login: The user facing process of presenting credentials to an authentication system and receiving a session or token in return. Technically, login involves authentication (verifying identity) followed by session creation or token issuance. Implementations should regenerate session IDs on login to prevent session fixation.
Logout: The act of terminating an authenticated session, destroying the server side session record, clearing the session cookie, revoking or expiring tokens, and optionally triggering single logout across all federated services. Logout is harder than login to implement correctly because tokens already issued remain valid until expiry unless explicitly revoked.
Max Age (cookie attribute): A attribute that sets the cookie's lifetime in seconds from the time it is received. A positive value makes it a persistent cookie; immediately deletes it. Prefer over the older Expires attribute because it is relative to the client clock rather than an absolute date.
Multi factor authentication (MFA): Requiring more than one independent factor to authenticate, typically something you know (password), something you have (TOTP app, hardware key), or something you are (biometric). MFA substantially raises the cost of account takeover because stealing a password alone is insufficient.
mTLS (mutual TLS): A TLS variant in which both the client and server present certificates, so each side authenticates the other at the transport layer. In OAuth2, mTLS can be used for client authentication at the token endpoint and for sender constrained tokens (RFC 8705), where the access token is cryptographically bound to the client's certificate.
nbf (not before claim): A JWT claim specifying a Unix timestamp before which the token must not be accepted. Used when a token is issued ahead of when it should become active, for example, a token that kicks in after a delay. Servers must reject tokens whose nbf is in the future.
nonce: A random, single use value included in an OIDC authorization request and echoed back in the id token. The client verifies the nonce in the returned token matches the one it sent, preventing replay attacks where an attacker captures and reuses a valid id token in a different session.
OAuth2: An authorization framework (RFC 6749) that lets a resource owner delegate limited access to their resources on a resource server to a client application, mediated by an authorization server, without the client ever seeing the owner's credentials. It defines roles, grant types, token types, and endpoints; it does not by itself define how users are authenticated (that is OIDC's job).
OpenID Connect (OIDC): An identity layer built on top of OAuth2 (specified at openid.net) that adds the id token, the UserInfo endpoint, and a standard set of claims to deliver verified authentication information. Where OAuth2 answers "may this client access this resource?", OIDC additionally answers "who is the authenticated user?"
openid scope: The OAuth2 scope value that signals an OIDC request. Including openid in the scope causes the authorization server to issue an id token alongside the access token and to interpret the request as an authentication event, not just an authorization event.
Opaque token: A token that carries no intrinsic meaning to the recipient, it is just a random identifier that must be looked up against a server side store to determine its associated claims and validity. Session IDs and reference tokens are opaque. Opaque tokens are trivially revocable (just delete the record) but require a network round trip to validate.
Origin: In web security, the combination of scheme, host, and port that defines a security boundary. Browsers enforce the same origin policy: scripts on one origin cannot read responses from another without explicit CORS permission. Cookie SameSite and CORS headers both operate on the origin concept.
Password grant (Resource Owner Password Credentials): A legacy OAuth2 grant where the client collects the user's username and password directly and sends them to the token endpoint. It is deprecated in OAuth 2.1 because it requires the user to trust the client with their credentials, the opposite of the delegated authorization model, and it prevents MFA.
Password hashing: Transforming a plaintext password into a stored value using a slow, salted one way function (bcrypt, Argon2, scrypt) so that even if the database is stolen, recovering passwords is computationally expensive. Never store plaintext passwords or fast hash them (MD5, SHA 1), use a purpose built password hashing function.
Path (cookie attribute): The URL path prefix for which the browser will send the cookie. Setting sends the cookie with all requests to the host; narrowing it limits cookie exposure to specific parts of the app. This is a weak control, JavaScript on the same origin can still read cookies outside the path, so it is not a security boundary.
Persistent cookie: A cookie with a future or Expires attribute, meaning it survives the browser being closed and is sent on the user's next visit. Session cookies (no expiry attribute) disappear when the browser session ends. Persistent cookies enable "remember me" functionality but extend the window of risk if a device is shared or stolen.
PKCE (Proof Key for Code Exchange): An OAuth2 extension (RFC 7636) that defends the authorization code flow for public clients against authorization code interception attacks. The client generates a random code verifier, sends its hash as code challenge to the authorization server, and proves possession of the verifier when exchanging the code for tokens. PKCE is required for all public clients and recommended for all clients.
Proof of possession: A property of tokens or auth schemes where the presenter must demonstrate they hold a private key or secret that is cryptographically bound to the credential, rather than merely presenting a bearer value. DPoP and mTLS bound tokens are proof of possession mechanisms that make stolen token values useless without the associated key material.
Public client: An OAuth2 client that cannot securely store a client secret, a single page app or native mobile app where source code or network traffic is inspectable. Public clients must use PKCE to secure the authorization code flow, and they cannot use grants that require a client secret.
Redirect URI: The URL to which the authorization server sends the user's browser (with the authorization code) after the authorization step. It must be pre registered with the authorization server; any mismatch causes the request to be rejected to prevent authorization codes from being delivered to attacker controlled endpoints.
Refresh token: A long lived credential issued alongside an access token that the client uses to obtain new access tokens after the current one expires, without requiring the user to re authenticate. Refresh tokens must be stored securely, rotated on use, and revocable; their compromise gives an attacker extended access.
Refresh token rotation: A policy where using a refresh token to obtain a new access token also invalidates the old refresh token and issues a fresh one. This limits the useful lifetime of a stolen refresh token to the next use, after which it is replaced with a token the attacker does not have.
Relying party: In OIDC and SAML, the application or service that relies on an identity provider to authenticate its users. The relying party trusts assertions from the IdP and uses them to make access control decisions. In OAuth2 terminology, the relying party maps roughly to the client plus resource server.
Resource owner: The OAuth2 role played by the entity (typically the end user) who owns the data and grants a client permission to access it. The resource owner authenticates with the authorization server and provides (or denies) consent.
Resource server: The OAuth2 component that hosts the protected resources (your API). It validates access tokens on each request and enforces scopes, returning the requested resource only if the token is valid, unexpired, and has the appropriate scopes.
Reuse detection: A security mechanism that flags when a refresh token that has already been redeemed is presented again. Since rotation means a legitimately used refresh token is immediately superseded, a second attempt to use the same token strongly suggests theft, the correct response is to revoke the entire token family.
Revocation: The act of invalidating a token before its natural expiry. For opaque tokens and sessions, revocation is immediate (delete from store). For JWTs, revocation requires either a denylist lookup per request, a very short TTL, or accepting a lag window during which revoked tokens remain usable.
RP initiated logout: An OIDC logout flow where the relying party redirects the user to the authorization server's end session endpoint to terminate the IdP session. The client includes the id token hint so the IdP knows which session to end, and optionally a post logout redirect uri to return the user afterward.
RS256: A JWT signing algorithm using RSA with PKCSnumber 1 v1.5 padding and SHA 256. The private key signs the token; any party with the public key (published via JWKS) can verify the signature without the private key. Asymmetric algorithms like RS256 allow the authorization server to be the only entity that can issue tokens, which is safer in multi service architectures than symmetric HS256.
Salt: A random value generated per credential and combined with a password before hashing. Salts ensure that two users with the same password produce different stored hashes, defeating precomputed rainbow tables and making per password brute force the only attack option. Salts are stored alongside the hash, their value is in being unique, not secret.
SAML (Security Assertion Markup Language): An XML based federation standard for exchanging authentication and authorization assertions between identity providers and service providers, widely used in enterprise SSO. SAML predates OAuth2/OIDC and carries assertions as signed XML documents (assertions) rather than JSON tokens; it is common in corporate environments but heavier than OIDC for modern apps.
SameSite: A cookie attribute (Strict, Lax, or None) that controls whether the browser sends the cookie on cross site requests. Strict withholds the cookie on all cross site navigations; Lax (the modern default) allows top level navigations; None sends it everywhere but requires Secure. Setting or Strict is the primary CSRF mitigation for cookie based auth.
Scope: A string identifying a specific permission or set of permissions that a client is requesting access to, openid, email. Scopes are requested by the client, presented to the user during consent, and embedded in the issued access token. The resource server checks scopes to decide what the token may access.
Secure (cookie attribute): A cookie attribute that instructs the browser to send the cookie only over HTTPS connections. Without Secure, the cookie can be transmitted in plaintext over HTTP and intercepted. All authentication cookies must be Secure in production.
Self contained token: A token (like a JWT) that carries all information needed to validate it, claims, expiry, issuer, signature, without requiring the recipient to query an external store. Self contained tokens are fast to verify and enable stateless architectures but are not revocable until expiry without additional mechanisms.
Sender constrained token: An access token cryptographically bound to a specific client so that possession of the token value alone is insufficient to use it, the caller must also prove they hold the associated private key (via DPoP header or mTLS certificate). Sender constrained tokens eliminate the "bearer" vulnerability.
Server side session: An auth pattern where the server stores session state (user identity, permissions, expiry) keyed by an opaque session ID, and the client holds only that ID in a cookie. The server does the actual auth check on each request by looking up the ID in the session store. Trivially revocable but requires shared storage across instances.
Session (concept): The period of continued interaction between a user and a service following authentication, within which re authentication is not required. Sessions are bounded by absolute timeout, idle timeout, and explicit logout. The term applies both to classic server side sessions and to the logical auth continuity maintained via token refresh in modern OAuth2 systems.
Session cookie: A cookie with no or Expires attribute, meaning it exists only in memory and is deleted when the browser session ends. Session cookies are appropriate for short lived auth because they automatically expire when the browser closes, though they are vulnerable to theft via XSS like any other cookie unless marked HttpOnly.
Session fixation: An attack where an adversary pre plants a known session ID on a victim's browser (via URL parameter or an unauthenticated cookie) and waits for the victim to log in, upgrading that session to an authenticated one the attacker can reuse. Fix: always regenerate the session ID on successful login.
Session ID: The opaque random identifier stored in the client's cookie that the server uses to look up session state. A good session ID is cryptographically random, sufficiently long (128+ bits), and never predictable or sequential.
Set Cookie: The HTTP response header through which a server instructs the browser to store a cookie, including its value and attributes (HttpOnly, Secure, SameSite, Domain, Path). The security posture of cookie based auth is largely determined by which attributes are included in this header.
Signed vs encrypted: A distinction in JWT handling: a signed JWT (JWS) has its payload integrity protected and the signature is verifiable by anyone with the public key, but the payload is visible to anyone who Base64url decodes it. An encrypted JWT (JWE) has its payload ciphertext, readable only by the holder of the decryption key. Most JWTs in practice are signed only; use encryption only when claims must remain confidential to intermediaries.
Single logout (SLO): The federation level guarantee that logging out of one relying party propagates logout to all other relying parties sharing the same IdP session. Achieving true SLO is difficult, it requires either front channel or back channel logout notifications to every registered service, and network or browser failures can leave stale sessions.
Single sign on (SSO): The property that a user who authenticates once with an identity provider gains access to multiple relying parties without re entering credentials for each one. SSO is enabled by the IdP maintaining a session and issuing fresh tokens (OIDC) or assertions (SAML) to each relying party that trusts it.
state parameter: A random, unguessable value the client generates, sends to the authorization server in the authorization request, and expects to see returned unchanged in the redirect. The client verifies the returned state matches before proceeding. This is the primary CSRF defense in the OAuth2 authorization code flow, it prevents an attacker from injecting their own authorization code into a victim's session.
Stateful: An architecture or design that requires server side storage to function, classic session based auth is stateful because the session store must be consulted on every request. Stateful auth is easy to revoke but requires shared infrastructure for horizontal scaling.
Stateless: An architecture in which each request is self sufficient, the server does not need to query external state to authenticate it. JWT based auth is stateless because the token carries all necessary claims and the server only needs to verify the signature. Stateless auth scales easily but complicates revocation.
Step up authentication: The practice of requiring additional or stronger authentication factors mid session when the user attempts a high risk action (e.g., changing a password, initiating a large transfer) rather than at login. It keeps the UX smooth for routine actions while protecting sensitive ones.
sub (subject claim): A JWT claim containing the unique, stable identifier for the principal the token represents, typically a user ID. The sub is the primary key the resource server uses to identify who is making a request. It must be opaque enough that guessing one does not expose another user's ID.
Symmetric vs asymmetric signing: Symmetric signing (HS256) uses a single shared secret for both signing and verification, all parties must know the secret. Asymmetric signing (RS256, ES256) uses a private key to sign and a public key to verify, the signing key stays secret with the issuer, and the public key can be freely distributed via JWKS. Asymmetric is preferred in multi service systems.
Threat model: A structured analysis of who might attack a system, what they want, and which paths they could use to get it. In web auth, a threat model maps attacker positions (network, browser, compromised server) to assets (session cookies, tokens, passwords) and drives security control selection, you defend against your actual threats, not every possible attack.
Token: A credential in string form that represents a fact, permission, or identity claim. In OAuth2/OIDC, "tokens" include access tokens, refresh tokens, id tokens, and authorization codes. Tokens may be opaque (random identifiers) or self contained (JWTs).
Token endpoint: The authorization server URL (typically ) where clients exchange authorization codes for tokens, use refresh tokens, or perform client credentials grants. It is a server to server endpoint protected by client authentication and must be served over HTTPS.
Token family: A set of refresh tokens that share a common lineage, the original token and all its rotated descendants. When reuse detection triggers (an already redeemed token is presented again), revoking the entire family invalidates the attacker's copy and the legitimate client's current token simultaneously, forcing re authentication.
TTL (time to live): The duration a token or session remains valid. Short TTLs (minutes for access tokens, hours for sessions) limit the damage from credential theft. The right TTL is a tradeoff between UX friction (re authentication frequency) and the acceptable window of exposure if a credential is stolen.
UserInfo endpoint: An OIDC defined protected resource endpoint that returns claims about the authenticated user when called with a valid access token that has the openid scope. Useful for fetching profile data that was not included in the id token, but the id token itself (not the UserInfo response) is the authoritative proof of authentication.
