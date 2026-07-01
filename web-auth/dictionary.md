# Web Auth & Identity — OAuth2/OIDC, Sessions & JWT — Dictionary

Every term used across all ten rungs of this guide, defined in plain English. Use this as a lookup reference while working through the lessons.

---

- **Access token**: A credential, usually a short-lived string, that a client presents to a resource server to prove it has been granted permission to act. It says "you may do X" but does not by itself prove who you are — it proves only that authorization was granted, and it expires quickly so a stolen copy has limited shelf life.

- **Algorithm confusion**: An attack where an adversary exploits a JWT library's willingness to accept a different signing algorithm than the one the server intended. The classic form tricks a server expecting RS256 (asymmetric) into verifying a token with HS256 (symmetric) using the server's own public key as the secret, producing a forgeable signature. Pinning the expected algorithm server-side closes the gap.

- **alg:none attack**: A JWT forgery technique that exploits libraries that honor the `"alg": "none"` header value, which the JWT spec allows to signal an unsigned token. An attacker strips the signature and sets `alg` to `none`; a naive library accepts the unsigned token as valid. Fix: never accept `alg:none` in production and reject tokens whose algorithm does not match what you expect.

- **Anomaly detection**: A security layer that flags authentication or token-use patterns that deviate from a baseline — a refresh token used from two different continents in ten minutes, a sudden burst of failed logins, or an access token used after the account was suspended. It is a compensating control for threats that valid credentials alone cannot stop.

- **Assertion (SAML)**: The XML document that a SAML identity provider signs and delivers to a service provider as proof of a user's identity and attributes. It is SAML's rough equivalent of an OIDC id_token — a signed, time-bounded statement saying "this user authenticated successfully and here are their attributes."

- **Authentication**: The act of verifying that something or someone is who it claims to be — answering "who are you?" A password check, a biometric scan, or validating a signed token are all authentication mechanisms. It is a prerequisite for authorization but a separate concern.

- **Authorization**: The decision about what an authenticated identity is allowed to do — answering "what may you do?" Even after you know who someone is, authorization determines which resources and actions they can access. OAuth2 is an authorization framework; OIDC extends it to also cover authentication.

- **Authorization code**: A short-lived, single-use code that an authorization server returns to the client's redirect URI after the user consents. The client exchanges this code at the token endpoint for actual tokens. Its brevity and single-use nature mean that even if it is intercepted in the URL, it is nearly useless without the client secret (or PKCE verifier) required to redeem it.

- **Authorization-code grant**: The OAuth2 flow in which the authorization server redirects the user's browser back to the client with an authorization code, which the client then exchanges server-side for tokens. It keeps tokens out of the browser's URL and is the recommended grant for web apps; with PKCE it is also correct for public clients.

- **Authorization server**: The OAuth2 component that authenticates the resource owner, obtains their consent, and issues tokens. In "Login with Google," Google is the authorization server. It owns the token endpoint, the authorization endpoint, and the JWKS endpoint.

- **aud (audience claim)**: A JWT claim declaring the intended recipient(s) of the token. A resource server must reject any token whose `aud` does not include its own identifier — otherwise a token issued for service A could be replayed against service B.

- **Back-channel logout**: A logout mechanism in which the identity provider sends a signed logout token directly to registered service endpoints over a server-to-server HTTP call, without involving the browser. Because it does not rely on the user's browser, it is more reliable than front-channel logout but requires each service to expose an HTTPS endpoint.

- **Backend-for-Frontend (BFF)**: An architectural pattern in which a server-side component sits between a browser-based app and downstream APIs, handling the OAuth2/OIDC flow itself and storing tokens server-side behind a session cookie. The browser never sees a token, eliminating the XSS token-theft risk entirely. The BFF acts as a confidential OAuth2 client on the browser's behalf.

- **Base64url**: A variant of Base64 encoding that replaces `+` with `-` and `/` with `_`, and omits padding `=` characters, making the output safe to embed in URLs and HTTP headers without percent-encoding. JWT headers, payloads, and signatures are all Base64url-encoded.

- **Bearer token**: A token where possession alone is sufficient to use it — whoever "bears" it can present it, with no additional proof of identity or ownership required. Access tokens are usually bearer tokens, which is why short lifetimes and HTTPS transport are essential: a stolen bearer token is immediately usable.

- **Best current practice (BCP)**: IETF documents (designated BCP rather than standards-track RFC) that distill community consensus on operational or security guidance. OAuth 2.0 Security Best Current Practice (BCP 212) and OAuth 2.0 for Browser-Based Apps are the key BCPs governing how OAuth2 should be deployed safely today.

- **Blast radius**: The scope of damage if a security control fails or a credential is compromised. Designing for small blast radius means scoping tokens narrowly, expiring them quickly, and partitioning access so one stolen token cannot unlock everything.

- **Build-vs-buy**: The decision whether to implement identity infrastructure yourself or delegate to a managed identity provider or auth platform. Because auth is both security-critical and full of subtle edge cases, the default recommendation is to buy (or use a well-audited open-source identity server) unless you have strong, specific reasons to build.

- **Claims**: Key-value pairs inside a JWT payload that assert facts about the subject or the token itself — `sub`, `exp`, `email`, `roles`, and so on. Claims are signed but not secret; anyone with the token can read them. The signing only ensures they have not been tampered with after issuance.

- **Client (OAuth2)**: The application requesting access to a resource on behalf of the resource owner. In "Login with Google," your app is the client. Clients are either confidential (can keep a secret) or public (cannot).

- **code_challenge**: The value the client sends to the authorization server at the start of a PKCE flow — it is a Base64url-encoded SHA-256 hash of the `code_verifier`. The authorization server stores it and later verifies the real verifier matches, preventing an intercepted authorization code from being redeemed by anyone other than the original client.

- **code_verifier**: A cryptographically random string generated fresh for each PKCE authorization request. The client sends only its hash (`code_challenge`) to the authorization server up front, then reveals the raw verifier when exchanging the authorization code for tokens. An attacker who intercepts the code cannot redeem it without the verifier.

- **Confidential client**: An OAuth2 client that can securely store a client secret — typically a server-side web application. Confidential clients authenticate to the token endpoint with their secret, adding a layer of assurance that token requests come from the legitimate application and not an impostor.

- **Consent**: The step in an OAuth2 flow where the authorization server presents the requested scopes to the resource owner and asks them to approve. Consent is what makes OAuth2 "delegated" — the user explicitly approves what the client may access, and the authorization server records that decision.

- **Content Security Policy (CSP)**: An HTTP response header that tells the browser which origins may load scripts, styles, images, and other resources. A strict CSP substantially reduces the ability of injected scripts (XSS) to exfiltrate data or tokens, making it an important defense-in-depth layer alongside secure cookie attributes.

- **Cookie**: A small piece of data the server sends to the browser via the `Set-Cookie` header, which the browser then echoes back on every subsequent request to the same origin. Cookies are the standard transport for session IDs and, in the BFF pattern, for same-site session tokens.

- **Credential**: Any secret used to prove identity or authorization — a password, a private key, a session token, a client secret, a certificate. Credentials must be stored and transmitted carefully because their compromise directly enables impersonation or unauthorized access.

- **Cross-domain cookie**: A cookie shared across different origins, typically used in third-party or federated contexts. Browsers increasingly restrict cross-domain cookies (ITP, privacy sandbox), which complicates legacy SSO designs that relied on them and accelerates adoption of redirect-based federation.

- **Cross-site request forgery (CSRF)**: An attack where a malicious site tricks a logged-in user's browser into sending a state-changing request to another site that the browser's cookies automatically authenticate. Because cookies are sent automatically, the target site cannot distinguish a legitimate request from a forged one without an additional check such as a CSRF token or `SameSite` cookie attribute.

- **Cross-site scripting (XSS)**: An attack where an adversary injects malicious script into a page that runs in a victim's browser origin. XSS can read cookies that are not `HttpOnly`, exfiltrate tokens from `localStorage`, or make authenticated API calls on the user's behalf — making it the primary driver of secure token storage decisions.

- **CSRF token**: A secret value the server embeds in forms or custom request headers that the browser cannot send cross-origin, breaking the CSRF attack. The server rejects any request that does not include the correct token. Unlike cookies, scripts on a different origin cannot read or forge this value.

- **Defense in depth**: A security principle that applies multiple independent controls so that the failure of any single one does not cause a catastrophic breach. In auth, this means combining short-lived tokens, HttpOnly cookies, CSP, CSRF tokens, anomaly detection, MFA, and scope restrictions — no single layer is assumed to hold forever.

- **Delegated authorization**: The OAuth2 model where a resource owner grants a client limited access to their resources on a resource server, mediated by an authorization server, without sharing their credentials with the client. "Delegated" emphasizes that the owner is choosing to delegate a narrow capability, not hand over full control.

- **Denylist (token)**: A server-side store of revoked token identifiers (JTIs or opaque token IDs). When a client presents a token, the server checks the denylist and rejects any match. Denylists restore revocability to otherwise stateless JWTs but reintroduce the per-request lookup cost that JWTs were often meant to eliminate.

- **Device binding**: A technique that ties a credential or token to a specific device or hardware key so that stealing the token value without also having physical access to the device renders it unusable. Hardware-backed keys (TPM, Secure Enclave) and proof-of-possession token schemes like DPoP implement forms of device binding.

- **Domain (cookie attribute)**: The `Domain` attribute on a `Set-Cookie` header controls which hostnames the browser will send the cookie to. Omitting it scopes the cookie to the exact host that set it; setting it to `.example.com` allows all subdomains to receive it. Overly broad domain scoping expands the attack surface.

- **DPoP (Demonstration of Proof-of-Possession)**: An OAuth2 mechanism in which the client generates a fresh asymmetric key pair, attaches a proof-of-possession header to each token request and API call, and the server verifies that the caller holds the private key. This turns the access token into a sender-constrained token — stealing the token value alone is not enough to replay it.

- **ES256**: A JWT signing algorithm that uses ECDSA with the P-256 curve and SHA-256. Like RS256 it is asymmetric, so the private key signs and the public key verifies, but ES256 produces shorter signatures and is generally faster than RS256. It is a common choice for JWKS-published tokens.

- **exp (expiration claim)**: A JWT claim containing a Unix timestamp after which the token must not be accepted. Servers must reject tokens whose `exp` is in the past. Short `exp` values limit the window in which a stolen token can be misused.

- **Exfiltration**: The act of stealing and transmitting data outside a system's security boundary — in auth contexts, most commonly stealing tokens or session cookies via XSS, network interception, or log exposure. Storage and transport choices (HttpOnly cookies, TLS, short TTLs) are the primary mitigations.

- **Front-channel logout**: A logout mechanism that loads logout URLs for all active sessions in hidden iframes or redirects, relying on the user's browser to send those requests. It is simpler to deploy than back-channel logout but unreliable: if the browser is closed or a frame is blocked, sessions may not actually terminate.

- **Horizontal scaling**: Running multiple instances of a service in parallel to handle load. Stateful session stores require shared external storage (Redis, database) to work across instances; stateless JWT-based auth avoids that coordination but trades it for the revocation complexity described in Rung 5.

- **HS256**: A JWT signing algorithm using HMAC-SHA256 with a shared symmetric secret. Both signing and verifying use the same key, so every party that can verify tokens can also forge them — acceptable for a single-service system but dangerous in multi-service architectures where the key must be distributed widely.

- **HttpOnly**: A cookie attribute that prevents client-side JavaScript from reading the cookie value. An `HttpOnly` session cookie is invisible to XSS payloads that call `document.cookie`, making it the primary defense against cookie theft via script injection. It does not protect against CSRF.

- **iat (issued-at claim)**: A JWT claim containing the Unix timestamp when the token was created. Used to calculate token age, enforce maximum lifetime policies, and detect tokens that predate a password-change or logout event.

- **id_token**: An OIDC-specific JWT issued alongside the access token that carries verified claims about the authenticated user — `sub`, `email`, `name`, and so on. The id_token is proof of authentication; it must be validated by the client (signature, `iss`, `aud`, `exp`, `nonce`) and must never be sent to APIs as an access credential.

- **Identity provider (IdP)**: The system that authenticates users and asserts their identity to relying parties. Google, Microsoft Entra, Auth0, and Okta are all identity providers. In OAuth2/OIDC terms the IdP is the authorization server; in SAML it is the SAML IdP.

- **Idle timeout**: A session expiry policy that terminates a session after a period of inactivity, regardless of the absolute session lifetime. It reduces risk from unattended browsers without forcing users to re-authenticate during active use.

- **Implicit grant**: A legacy OAuth2 flow that returned tokens directly in the URL fragment without a code exchange step, designed for single-page apps before CORS was reliable. It is deprecated in OAuth 2.1 because tokens in URL fragments are exposed to the browser history, referrer headers, and any script on the page; the authorization-code flow with PKCE replaces it.

- **iss (issuer claim)**: A JWT claim identifying who issued the token — typically the authorization server's URL. Clients and resource servers must verify that `iss` matches the expected issuer and reject tokens from unknown issuers.

- **JSON Web Token (JWT)**: A compact, URL-safe token format consisting of a Base64url-encoded header, payload, and signature separated by dots. The header declares the algorithm; the payload carries claims; the signature lets any party with the right key verify authenticity and integrity. JWTs are self-contained, meaning the recipient does not need to call the issuer to validate them.

- **JWKS (JSON Web Key Set)**: A JSON document published at a well-known URL by an authorization server, listing its public signing keys. Resource servers fetch the JWKS to verify JWT signatures without contacting the issuer per request. JWKS enables key rotation: the server publishes new keys in the set before retiring old ones, and clients pick the right key by `kid`.

- **kid (key ID)**: A hint in the JWT header that tells the verifier which key in a JWKS to use for signature validation. When an authorization server rotates keys, both old and new keys can coexist in the JWKS set distinguished by `kid`, allowing in-flight tokens signed with the old key to remain valid during the transition.

- **Key rotation**: The practice of periodically replacing signing keys with new ones to limit the window of damage if a private key is ever compromised. In JWKS-based systems, the authorization server publishes the new public key before switching, so verifiers can cache both during the overlap window.

- **Least privilege**: The principle that every component, user, and token should be granted only the minimum permissions needed for the task at hand. In OAuth2, this means requesting the narrowest scopes that satisfy the use case and issuing tokens scoped to specific resources rather than sweeping grants.

- **localStorage**: A browser API that stores key-value string data with no expiry, accessible to any JavaScript running on the same origin. Storing tokens in `localStorage` makes them readable by XSS payloads, which is why security guidance generally recommends `HttpOnly` cookies over `localStorage` for session credentials.

- **Login**: The user-facing process of presenting credentials to an authentication system and receiving a session or token in return. Technically, login involves authentication (verifying identity) followed by session creation or token issuance. Implementations should regenerate session IDs on login to prevent session fixation.

- **Logout**: The act of terminating an authenticated session — destroying the server-side session record, clearing the session cookie, revoking or expiring tokens, and optionally triggering single logout across all federated services. Logout is harder than login to implement correctly because tokens already issued remain valid until expiry unless explicitly revoked.

- **Max-Age (cookie attribute)**: A `Set-Cookie` attribute that sets the cookie's lifetime in seconds from the time it is received. A positive value makes it a persistent cookie; `Max-Age=0` immediately deletes it. Prefer `Max-Age` over the older `Expires` attribute because it is relative to the client clock rather than an absolute date.

- **Multi-factor authentication (MFA)**: Requiring more than one independent factor to authenticate — typically something you know (password), something you have (TOTP app, hardware key), or something you are (biometric). MFA substantially raises the cost of account takeover because stealing a password alone is insufficient.

- **mTLS (mutual TLS)**: A TLS variant in which both the client and server present certificates, so each side authenticates the other at the transport layer. In OAuth2, mTLS can be used for client authentication at the token endpoint and for sender-constrained tokens (RFC 8705), where the access token is cryptographically bound to the client's certificate.

- **nbf (not-before claim)**: A JWT claim specifying a Unix timestamp before which the token must not be accepted. Used when a token is issued ahead of when it should become active — for example, a token that kicks in after a delay. Servers must reject tokens whose `nbf` is in the future.

- **nonce**: A random, single-use value included in an OIDC authorization request and echoed back in the id_token. The client verifies the nonce in the returned token matches the one it sent, preventing replay attacks where an attacker captures and reuses a valid id_token in a different session.

- **OAuth2**: An authorization framework (RFC 6749) that lets a resource owner delegate limited access to their resources on a resource server to a client application, mediated by an authorization server — without the client ever seeing the owner's credentials. It defines roles, grant types, token types, and endpoints; it does not by itself define how users are authenticated (that is OIDC's job).

- **OpenID Connect (OIDC)**: An identity layer built on top of OAuth2 (specified at openid.net) that adds the id_token, the UserInfo endpoint, and a standard set of claims to deliver verified authentication information. Where OAuth2 answers "may this client access this resource?", OIDC additionally answers "who is the authenticated user?"

- **openid scope**: The OAuth2 scope value that signals an OIDC request. Including `openid` in the scope causes the authorization server to issue an id_token alongside the access token and to interpret the request as an authentication event, not just an authorization event.

- **Opaque token**: A token that carries no intrinsic meaning to the recipient — it is just a random identifier that must be looked up against a server-side store to determine its associated claims and validity. Session IDs and reference tokens are opaque. Opaque tokens are trivially revocable (just delete the record) but require a network round-trip to validate.

- **Origin**: In web security, the combination of scheme, host, and port that defines a security boundary. Browsers enforce the same-origin policy: scripts on one origin cannot read responses from another without explicit CORS permission. Cookie `SameSite` and CORS headers both operate on the origin concept.

- **Password grant (Resource Owner Password Credentials)**: A legacy OAuth2 grant where the client collects the user's username and password directly and sends them to the token endpoint. It is deprecated in OAuth 2.1 because it requires the user to trust the client with their credentials — the opposite of the delegated-authorization model — and it prevents MFA.

- **Password hashing**: Transforming a plaintext password into a stored value using a slow, salted one-way function (bcrypt, Argon2, scrypt) so that even if the database is stolen, recovering passwords is computationally expensive. Never store plaintext passwords or fast-hash them (MD5, SHA-1) — use a purpose-built password hashing function.

- **Path (cookie attribute)**: The URL path prefix for which the browser will send the cookie. Setting `Path=/` sends the cookie with all requests to the host; narrowing it limits cookie exposure to specific parts of the app. This is a weak control — JavaScript on the same origin can still read cookies outside the path — so it is not a security boundary.

- **Persistent cookie**: A cookie with a future `Max-Age` or `Expires` attribute, meaning it survives the browser being closed and is sent on the user's next visit. Session cookies (no expiry attribute) disappear when the browser session ends. Persistent cookies enable "remember me" functionality but extend the window of risk if a device is shared or stolen.

- **PKCE (Proof Key for Code Exchange)**: An OAuth2 extension (RFC 7636) that defends the authorization-code flow for public clients against authorization-code interception attacks. The client generates a random `code_verifier`, sends its hash as `code_challenge` to the authorization server, and proves possession of the verifier when exchanging the code for tokens. PKCE is required for all public clients and recommended for all clients.

- **Proof of possession**: A property of tokens or auth schemes where the presenter must demonstrate they hold a private key or secret that is cryptographically bound to the credential, rather than merely presenting a bearer value. DPoP and mTLS-bound tokens are proof-of-possession mechanisms that make stolen token values useless without the associated key material.

- **Public client**: An OAuth2 client that cannot securely store a client secret — a single-page app or native mobile app where source code or network traffic is inspectable. Public clients must use PKCE to secure the authorization-code flow, and they cannot use grants that require a client secret.

- **Redirect URI**: The URL to which the authorization server sends the user's browser (with the authorization code) after the authorization step. It must be pre-registered with the authorization server; any mismatch causes the request to be rejected to prevent authorization codes from being delivered to attacker-controlled endpoints.

- **Refresh token**: A long-lived credential issued alongside an access token that the client uses to obtain new access tokens after the current one expires, without requiring the user to re-authenticate. Refresh tokens must be stored securely, rotated on use, and revocable; their compromise gives an attacker extended access.

- **Refresh-token rotation**: A policy where using a refresh token to obtain a new access token also invalidates the old refresh token and issues a fresh one. This limits the useful lifetime of a stolen refresh token to the next use, after which it is replaced with a token the attacker does not have.

- **Relying party**: In OIDC and SAML, the application or service that relies on an identity provider to authenticate its users. The relying party trusts assertions from the IdP and uses them to make access-control decisions. In OAuth2 terminology, the relying party maps roughly to the client plus resource server.

- **Resource owner**: The OAuth2 role played by the entity (typically the end user) who owns the data and grants a client permission to access it. The resource owner authenticates with the authorization server and provides (or denies) consent.

- **Resource server**: The OAuth2 component that hosts the protected resources (your API). It validates access tokens on each request and enforces scopes, returning the requested resource only if the token is valid, unexpired, and has the appropriate scopes.

- **Reuse detection**: A security mechanism that flags when a refresh token that has already been redeemed is presented again. Since rotation means a legitimately used refresh token is immediately superseded, a second attempt to use the same token strongly suggests theft — the correct response is to revoke the entire token family.

- **Revocation**: The act of invalidating a token before its natural expiry. For opaque tokens and sessions, revocation is immediate (delete from store). For JWTs, revocation requires either a denylist lookup per request, a very short TTL, or accepting a lag window during which revoked tokens remain usable.

- **RP-initiated logout**: An OIDC logout flow where the relying party redirects the user to the authorization server's end-session endpoint to terminate the IdP session. The client includes the `id_token_hint` so the IdP knows which session to end, and optionally a `post_logout_redirect_uri` to return the user afterward.

- **RS256**: A JWT signing algorithm using RSA with PKCS#1 v1.5 padding and SHA-256. The private key signs the token; any party with the public key (published via JWKS) can verify the signature without the private key. Asymmetric algorithms like RS256 allow the authorization server to be the only entity that can issue tokens, which is safer in multi-service architectures than symmetric HS256.

- **Salt**: A random value generated per-credential and combined with a password before hashing. Salts ensure that two users with the same password produce different stored hashes, defeating precomputed rainbow tables and making per-password brute-force the only attack option. Salts are stored alongside the hash — their value is in being unique, not secret.

- **SAML (Security Assertion Markup Language)**: An XML-based federation standard for exchanging authentication and authorization assertions between identity providers and service providers, widely used in enterprise SSO. SAML predates OAuth2/OIDC and carries assertions as signed XML documents (assertions) rather than JSON tokens; it is common in corporate environments but heavier than OIDC for modern apps.

- **SameSite**: A cookie attribute (`Strict`, `Lax`, or `None`) that controls whether the browser sends the cookie on cross-site requests. `Strict` withholds the cookie on all cross-site navigations; `Lax` (the modern default) allows top-level navigations; `None` sends it everywhere but requires `Secure`. Setting `SameSite=Lax` or `Strict` is the primary CSRF mitigation for cookie-based auth.

- **Scope**: A string identifying a specific permission or set of permissions that a client is requesting access to — `read:messages`, `openid`, `email`. Scopes are requested by the client, presented to the user during consent, and embedded in the issued access token. The resource server checks scopes to decide what the token may access.

- **Secure (cookie attribute)**: A cookie attribute that instructs the browser to send the cookie only over HTTPS connections. Without `Secure`, the cookie can be transmitted in plaintext over HTTP and intercepted. All authentication cookies must be `Secure` in production.

- **Self-contained token**: A token (like a JWT) that carries all information needed to validate it — claims, expiry, issuer, signature — without requiring the recipient to query an external store. Self-contained tokens are fast to verify and enable stateless architectures but are not revocable until expiry without additional mechanisms.

- **Sender-constrained token**: An access token cryptographically bound to a specific client so that possession of the token value alone is insufficient to use it — the caller must also prove they hold the associated private key (via DPoP header or mTLS certificate). Sender-constrained tokens eliminate the "bearer" vulnerability.

- **Server-side session**: An auth pattern where the server stores session state (user identity, permissions, expiry) keyed by an opaque session ID, and the client holds only that ID in a cookie. The server does the actual auth check on each request by looking up the ID in the session store. Trivially revocable but requires shared storage across instances.

- **Session (concept)**: The period of continued interaction between a user and a service following authentication, within which re-authentication is not required. Sessions are bounded by absolute timeout, idle timeout, and explicit logout. The term applies both to classic server-side sessions and to the logical auth continuity maintained via token refresh in modern OAuth2 systems.

- **Session cookie**: A cookie with no `Max-Age` or `Expires` attribute, meaning it exists only in memory and is deleted when the browser session ends. Session cookies are appropriate for short-lived auth because they automatically expire when the browser closes, though they are vulnerable to theft via XSS like any other cookie unless marked `HttpOnly`.

- **Session fixation**: An attack where an adversary pre-plants a known session ID on a victim's browser (via URL parameter or an unauthenticated cookie) and waits for the victim to log in, upgrading that session to an authenticated one the attacker can reuse. Fix: always regenerate the session ID on successful login.

- **Session ID**: The opaque random identifier stored in the client's cookie that the server uses to look up session state. A good session ID is cryptographically random, sufficiently long (128+ bits), and never predictable or sequential.

- **Set-Cookie**: The HTTP response header through which a server instructs the browser to store a cookie, including its value and attributes (`HttpOnly`, `Secure`, `SameSite`, `Max-Age`, `Domain`, `Path`). The security posture of cookie-based auth is largely determined by which attributes are included in this header.

- **Signed vs encrypted**: A distinction in JWT handling: a signed JWT (JWS) has its payload integrity-protected and the signature is verifiable by anyone with the public key, but the payload is visible to anyone who Base64url-decodes it. An encrypted JWT (JWE) has its payload ciphertext, readable only by the holder of the decryption key. Most JWTs in practice are signed-only; use encryption only when claims must remain confidential to intermediaries.

- **Single logout (SLO)**: The federation-level guarantee that logging out of one relying party propagates logout to all other relying parties sharing the same IdP session. Achieving true SLO is difficult — it requires either front-channel or back-channel logout notifications to every registered service, and network or browser failures can leave stale sessions.

- **Single sign-on (SSO)**: The property that a user who authenticates once with an identity provider gains access to multiple relying parties without re-entering credentials for each one. SSO is enabled by the IdP maintaining a session and issuing fresh tokens (OIDC) or assertions (SAML) to each relying party that trusts it.

- **state parameter**: A random, unguessable value the client generates, sends to the authorization server in the authorization request, and expects to see returned unchanged in the redirect. The client verifies the returned `state` matches before proceeding. This is the primary CSRF defense in the OAuth2 authorization-code flow — it prevents an attacker from injecting their own authorization code into a victim's session.

- **Stateful**: An architecture or design that requires server-side storage to function — classic session-based auth is stateful because the session store must be consulted on every request. Stateful auth is easy to revoke but requires shared infrastructure for horizontal scaling.

- **Stateless**: An architecture in which each request is self-sufficient — the server does not need to query external state to authenticate it. JWT-based auth is stateless because the token carries all necessary claims and the server only needs to verify the signature. Stateless auth scales easily but complicates revocation.

- **Step-up authentication**: The practice of requiring additional or stronger authentication factors mid-session when the user attempts a high-risk action (e.g., changing a password, initiating a large transfer) rather than at login. It keeps the UX smooth for routine actions while protecting sensitive ones.

- **sub (subject claim)**: A JWT claim containing the unique, stable identifier for the principal the token represents — typically a user ID. The `sub` is the primary key the resource server uses to identify who is making a request. It must be opaque enough that guessing one does not expose another user's ID.

- **Symmetric vs asymmetric signing**: Symmetric signing (HS256) uses a single shared secret for both signing and verification — all parties must know the secret. Asymmetric signing (RS256, ES256) uses a private key to sign and a public key to verify — the signing key stays secret with the issuer, and the public key can be freely distributed via JWKS. Asymmetric is preferred in multi-service systems.

- **Threat model**: A structured analysis of who might attack a system, what they want, and which paths they could use to get it. In web auth, a threat model maps attacker positions (network, browser, compromised server) to assets (session cookies, tokens, passwords) and drives security control selection — you defend against your actual threats, not every possible attack.

- **Token**: A credential in string form that represents a fact, permission, or identity claim. In OAuth2/OIDC, "tokens" include access tokens, refresh tokens, id_tokens, and authorization codes. Tokens may be opaque (random identifiers) or self-contained (JWTs).

- **Token endpoint**: The authorization server URL (typically `/token`) where clients exchange authorization codes for tokens, use refresh tokens, or perform client-credentials grants. It is a server-to-server endpoint protected by client authentication and must be served over HTTPS.

- **Token family**: A set of refresh tokens that share a common lineage — the original token and all its rotated descendants. When reuse detection triggers (an already-redeemed token is presented again), revoking the entire family invalidates the attacker's copy and the legitimate client's current token simultaneously, forcing re-authentication.

- **TTL (time to live)**: The duration a token or session remains valid. Short TTLs (minutes for access tokens, hours for sessions) limit the damage from credential theft. The right TTL is a tradeoff between UX friction (re-authentication frequency) and the acceptable window of exposure if a credential is stolen.

- **UserInfo endpoint**: An OIDC-defined protected resource endpoint that returns claims about the authenticated user when called with a valid access token that has the `openid` scope. Useful for fetching profile data that was not included in the id_token, but the id_token itself (not the UserInfo response) is the authoritative proof of authentication.
