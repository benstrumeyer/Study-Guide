# OAuth2 Roles, Grants, and Why "Login with Google" Exists

> **OAuth2 is not a login system**: it is a delegated authorization protocol — and mistaking one for the other is the most expensive confusion in modern web auth.

**Tier:** Intermediate  ·  **Lesson handle:** A sequence diagram of the authorization-code grant with all four roles and every redirect/exchange labeled (including state and scope), plus three sentences explaining the problem OAuth2 solves, why the code is exchanged server-to-server, and what confidential vs public clients changes.

---

## Intuition

Imagine you pull up to a fancy hotel in your own car. You hand the keys to a valet. But here is the thing — you do not hand over your house keys, your office keycard, and your gym locker combination along with the car keys. You hand over a **valet key**: a physically different key that unlocks the driver's door and starts the engine, but will not open the glovebox, will not open the trunk, and will not start anything in your house. The valet can do exactly one thing — move your car — and nothing else.

Now suppose you want to revoke the valet's access tomorrow. You just tell the hotel: "that key no longer works." You did not change your house locks. You did not reset your office card. The valet key was always a scoped, revocable delegation, separate from your actual credentials.

OAuth2 is the protocol that lets you build valet-key systems on the web. Your user (the car owner) grants a third-party application (the valet) limited access to a resource (the car) on their behalf — without ever sharing the actual password (the house keys). The scope of the access is explicit and narrow. The grant can be revoked without touching the underlying credential. And critically, the user authenticates to the service that holds the real keys (the hotel, acting as the authorization server) — not to the valet at all.

When you click "Login with Google" on some app, you are not giving that app your Google password. You are handing it a valet key for a specific parking space: maybe just enough to see your name and email address. Google is the hotel. The app is the valet. You are the car owner. The valet never sees your house keys.

The year of confusion this lesson prevents: **OAuth2 is not an authentication protocol**. It says nothing about who the user is. It only says "this token is authorized to do these scoped things on behalf of this user." Authentication — the layer that proves identity — is the job of OpenID Connect (OIDC), which sits on top of OAuth2 and is the topic of Rung 7. Hold that thought.

---

## What's Actually Happening

### The Problem OAuth2 Was Built to Solve

Before OAuth2, the dominant pattern for third-party integrations was catastrophically bad: you gave an app your actual username and password so it could act on your behalf. A fitness app wanted to read your Google Calendar? You typed your Gmail password into the fitness app. The fitness app now had full access to your entire Google account, forever, with no way to scope it, no way to revoke it without changing your password, and no way to audit which apps had it.

This is called the **password antipattern** (or credential sharing antipattern), and it had several compounding failure modes:

- The third-party app now stored your password (or a hash of it) — another breach surface.
- Revoking one app's access required changing your password, which broke every other integration.
- There was no way to limit what the app could do once it had your credentials.
- There was no audit trail: the provider (Google) could not tell the difference between you logging in and the fitness app logging in.
- Phishing became trivial — every integration trained users to type their password into third-party forms.

OAuth2 dissolves all of these at once. The user authenticates to the **authorization server** (Google) directly, in a browser context they control. They never type their password into the third-party app. The authorization server issues a scoped, time-limited **access token** that can be revoked independently without touching the user's password. The provider can now tell which app is making requests, what scope it requested, and when the grant was issued.

### The Four Roles

OAuth2 defines four roles that must be distinguished precisely, because every confusion in OAuth2 flows from conflating them.

**Resource Owner** — the entity who owns the data or can authorize access to it. Usually this is the human user. When you click "Login with Google," you are the resource owner authorizing the app to access some of your Google data.

**Client** — the application requesting access on behalf of the resource owner. Confusingly, "client" in OAuth2 does not mean "browser" or "frontend." It means the application as a whole, including its backend. The fitness app is the client. The client is what registers with the authorization server and receives credentials (client ID, possibly a client secret).

**Authorization Server** — the server that authenticates the resource owner, obtains their consent, and issues tokens. Google's auth infrastructure is an authorization server. Auth0, Okta, Cognito, and your own custom auth service can all play this role.

**Resource Server** — the server that hosts the protected resource (the actual data or API). The Google Calendar API is a resource server. It accepts and validates the access token the client presents. In many architectures the authorization server and resource server are run by the same organization, but they are logically distinct roles — and in federated architectures they may be physically separate services.

A single provider often plays both the authorization server and resource server roles (Google issues tokens and also hosts the Calendar API), but the distinction matters when you are building your own OAuth2-protected API: your backend API is the resource server, and it needs to validate tokens issued by some authorization server.

### The Authorization-Code Grant, End to End

The authorization-code grant is the cornerstone of OAuth2 and the only grant you should use for new applications in almost every case. Walk through it once carefully and the whole protocol clicks into place.

**Step 0: Registration.**
Before any flow happens, the client registers with the authorization server. It gets a `client_id` (a public identifier — fine to embed in frontend code) and, for confidential clients, a `client_secret` (treat this like a password — never expose it). The client also registers one or more **redirect URIs** — the exact URL(s) where the authorization server will send the user after they authorize or deny the request. The registration of redirect URIs is a critical security control; we will return to this in Pitfalls.

**Step 1: The Authorization Request.**
The user clicks a button in the client ("Connect with Google"). The client constructs an authorization URL and redirects the user's browser to it:

```
https://accounts.google.com/o/oauth2/v2/auth
  ?response_type=code
  &client_id=YOUR_CLIENT_ID
  &redirect_uri=https://yourapp.com/callback
  &scope=openid%20email%20profile
  &state=RANDOM_UNGUESSABLE_VALUE
```

Key parameters:
- `response_type=code` — asking for the authorization-code flow (not implicit).
- `client_id` — who is asking.
- `redirect_uri` — where to send the user back. Must match a registered URI exactly.
- `scope` — what the client wants permission to do. Scopes are space-separated strings that the authorization server defines. The user will see these on the consent screen.
- `state` — a random, unguessable value the client generated and stored (in session or a cookie). This is CSRF protection; we cover it fully below.

**Step 2: User Authentication and Consent.**
The user is now on the authorization server's UI (Google's login page). Two things happen here:
1. The user authenticates to the authorization server (enters their Google password, completes MFA, etc.). Note: the user's password never goes to the client app.
2. The authorization server shows a consent screen: "YourApp is requesting access to your email and profile. Allow or deny?" The user consents (or denies, in which case the flow stops with an error redirect).

This is the moment that OAuth2's design achieves something profound: the authorization server is the only entity that ever sees the user's password. The client never touches it.

**Step 3: The Authorization Code Redirect.**
After consent, the authorization server redirects the user's browser back to the client's `redirect_uri` with a short-lived, single-use authorization code in the URL:

```
https://yourapp.com/callback
  ?code=SplxlOBeZQQYbYS6WxSbIA
  &state=RANDOM_UNGUESSABLE_VALUE
```

This code is not an access token. It is a temporary, opaque ticket that can only be exchanged once and expires quickly (typically in seconds to a minute). It travels through the browser, which means it passes through browser history, HTTP referrer headers, and potentially logs. The design deliberately makes the code short-lived and single-use to limit the blast radius of interception.

The client's server receives this request. It immediately checks that the `state` value in the callback matches what it stored before Step 1 (CSRF validation — see Pitfalls).

**Step 4: The Code Exchange (Back-Channel).**
This is the critical security step that distinguishes the authorization-code grant from the (deprecated) implicit grant. The client's **server** makes a direct, server-to-server HTTP POST to the authorization server's token endpoint — it does not go through the browser:

```
POST https://oauth2.googleapis.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https://yourapp.com/callback
&client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
```

The authorization server validates:
- The code is authentic, unexpired, and has not been used before.
- The `redirect_uri` matches the one that was used in the authorization request.
- The `client_id` and `client_secret` match a registered confidential client.

If everything checks out, the token endpoint responds with an access token (and usually a refresh token):

```json
{
  "access_token": "ya29.A0ARrdaM...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "1//0gLd...",
  "scope": "openid email profile"
}
```

**Why server-to-server?** Because the code exchange happens over a direct HTTPS connection authenticated with the client secret — not through the browser. The access token never appears in a URL, browser history, or referrer header. An attacker who intercepted the code in transit (from the redirect URL) cannot exchange it without also having the client secret, which was never sent to the browser. This is the architectural insight that makes the authorization-code grant so much stronger than implicit.

**Step 5: Using the Access Token.**
The client stores the access token (server-side, in a session, ideally never in the browser). When it needs to call the resource server (e.g., Google Calendar API), it includes the token as a Bearer token in the Authorization header:

```
GET /calendar/v3/calendars/primary/events
Authorization: Bearer ya29.A0ARrdaM...
```

The resource server validates the token (by verifying a JWT signature or by calling the authorization server's introspection endpoint) and serves the response if the token has the right scope and has not expired.

```mermaid
sequenceDiagram
    participant U as Resource Owner
    participant C as Client (Server)
    participant A as Auth Server
    participant R as Resource Server

    U->>C: Click "Connect"
    C->>U: Redirect with response_type=code, client_id, redirect_uri, scope, state
    U->>A: Follow redirect, authenticate and consent
    A->>U: Redirect to callback with code and state
    U->>C: Deliver code and state
    C->>C: Validate state matches stored value
    C->>A: POST /token (back-channel, code + client_id + client_secret)
    A->>C: access_token + refresh_token
    C->>R: GET with Authorization Bearer access_token
    R->>C: Protected resource response
```
*The code travels through the browser, but the exchange for a token happens server-to-server.*

### Scopes: Least Privilege by Design

Scopes are the mechanism OAuth2 uses to implement least privilege. When the client requests authorization, it specifies the scopes it needs. The user sees those scopes on the consent screen. The access token is issued with exactly those scopes (or a subset if the authorization server restricts them).

Scopes are defined by the authorization server and resource server together — they are not standardized by OAuth2 itself (though OIDC standardizes a few like `openid`, `email`, `profile`). A scope might be something like `calendar.readonly`, `drive.file`, `repos`, or `read:user`. The resource server enforces scope claims on every request.

The lesson for developers: request the minimum scopes you actually need. Requesting overly broad scopes is not just bad practice — it expands your blast radius if the token is stolen, reduces user trust (users see aggressive scope requests and deny them), and may violate platform policies.

### The State Parameter: CSRF Protection on the Callback

The `state` parameter deserves its own section because it is often omitted and the consequences are serious.

Here is the attack without `state`. Mallory wants to access your account on YourApp. She starts an OAuth2 flow from her own browser, gets as far as generating an authorization URL, but does not actually visit it. Instead, she sends that URL to you (the victim), tricking you into clicking it. When you visit the authorization server and consent, your browser gets redirected to the callback URL with a code. But Mallory has engineered the flow so that the code corresponds to *her* authorization session. If YourApp's callback handler simply accepts any valid code and logs the user in, your browser just logged Mallory into your account on YourApp.

The fix is the `state` parameter:
1. Before redirecting to the authorization server, the client generates a random unguessable string and stores it bound to the user's session (in a session store, or in a `SameSite=Strict` cookie).
2. The client includes this value as `state` in the authorization request.
3. The authorization server echoes the `state` back in the callback redirect.
4. The client checks that the returned `state` matches what it stored. If it does not match, the callback is rejected.

Because Mallory cannot read your session cookie (same-origin policy), she cannot know what `state` value your browser is expecting, so her crafted callback will fail validation.

```mermaid
sequenceDiagram
    participant M as Mallory
    participant V as Victim (You)
    participant A as Auth Server
    participant Y as YourApp

    M->>A: Start OAuth flow, generate authorization URL
    M->>V: Send crafted authorization URL, do not visit it herself
    V->>A: Visit URL, authenticate and consent
    A->>V: Redirect to callback with Mallory's code and state
    V->>Y: Browser delivers code and state
    Y->>Y: Compare returned state to state stored in victim's session
    Note over Y: Mismatch, callback rejected, attack blocked
```
*Mallory cannot read the victim's session cookie, so she cannot forge the `state` value the callback checks against.*

State validation is not optional. Many OAuth2 libraries do it for you — but verify that yours does, and that you are storing state bound to a session rather than globally.

### Confidential vs Public Clients

This distinction shapes the entire security posture of an OAuth2 integration.

**Confidential clients** are applications that can genuinely keep a secret — typically, a server-side web application where the code runs on infrastructure you control. The client secret is stored as an environment variable, never shipped to the user's browser or device. A confidential client authenticates itself to the token endpoint with `client_id` + `client_secret`. This authentication step is what completes the security guarantee in Step 4 above: the code interception attack is neutralized because the attacker also needs the secret.

**Public clients** are applications that cannot keep a secret — single-page applications running in the browser, or native mobile apps installed on a user's device. In both cases, any secret embedded in the application is accessible to anyone who can run the application or inspect its source. There is no server-side component that can hold a client secret. For public clients:
- The authorization-code flow is still used, but the token endpoint request does not include a client secret.
- This means code interception is a genuine threat — an attacker who intercepts the authorization code from the redirect could potentially exchange it.
- The mitigation for public clients is **PKCE** (Proof Key for Code Exchange), which is the topic of Rung 7. PKCE dynamically proves that the entity exchanging the code is the same one that initiated the flow, without requiring a static shared secret.

Recognizing which type of client you have determines which security controls are available to you.

```mermaid
flowchart TD
    Q1{"Can the client keep a secret<br/>(server-side, never shipped to browser or device)?"}
    Q1 -->|Yes| CC["Confidential client<br/>(server-side web app)"]
    CC --> CC1["Authenticate token exchange with<br/>client_id + client_secret"]
    Q1 -->|No| PC["Public client<br/>(SPA or native mobile app)"]
    PC --> PC1["Use PKCE, no static secret<br/>required for token exchange"]
```
*The one question - can this client hold a secret - decides which control seals the code exchange.*

### Why Implicit and Password Grants Are Discouraged

The OAuth2 specification originally defined four grant types, and two of them — the implicit grant and the resource-owner password credentials grant — were deprecated by the OAuth 2.0 Security Best Current Practice (BCP).

**Implicit grant** was designed for SPAs before PKCE existed. Instead of returning a code and having the client exchange it server-to-server, it returned the access token directly in the URL fragment after the redirect (`#access_token=...`). The reasoning was that SPAs had no server to do the back-channel exchange. The problem: the access token is now in the URL, visible in browser history, HTTP referrer headers, and accessible to any JavaScript on the page including third-party scripts. There is no code exchange, so there is no opportunity to authenticate the client. With PKCE available and widely supported, there is no reason to use implicit for new applications.

**Resource-owner password credentials grant** (password grant) asked the user to type their username and password directly into the client application, which would then post them to the authorization server to receive tokens. This reintroduces the password antipattern that OAuth2 was built to eliminate. There are narrow legacy use cases (a first-party app that fully controls both client and authorization server), but the security BCP recommends against it for new work.

For any new OAuth2 integration: use the authorization-code grant. For confidential clients, add the client secret. For public clients, add PKCE (Rung 7).

### Grant Types by Client Type — A Spectrum

Rather than a binary choice, think of this as a spectrum of trust and capability:

| Client Type | Can Keep Secret? | Recommended Grant | Key Extra Control |
|---|---|---|---|
| Server-side web app | Yes | Authorization-code | Client secret |
| Single-page app (SPA) | No | Authorization-code | PKCE |
| Native mobile app | No | Authorization-code | PKCE |
| Machine-to-machine (no user) | Yes | Client credentials | Client secret |
| Legacy/first-party only | (special case) | (avoid password grant) | — |

The client credentials grant (not covered in this lesson) is for machine-to-machine scenarios where there is no user involved — a backend service authenticating to another service. It does not involve a resource owner or consent screen.

---

## The Workflow (Copy This)

Use this when designing or auditing an authorization-code integration from scratch.

**1. Identify your roles.**
Write down explicitly: who is the resource owner (the user), what is the client (your app), what is the authorization server (Google/Auth0/your own), and what is the resource server (the API you want to call). If the same service plays multiple roles, name them separately anyway.

**2. Determine client type.**
Is your client confidential (server-side, can store a secret securely) or public (SPA/mobile, cannot)? This determines whether you use a client secret and whether you need PKCE (Rung 7).

**3. Register the client.**
Register your application with the authorization server. Obtain a `client_id`. For confidential clients, obtain a `client_secret` and store it in a secret manager or environment variable — never in source code. Register all your redirect URIs. Be as specific as possible: full URL including scheme, hostname, port, and path. Never use wildcards.

**4. Define your scopes.**
List the exact scopes your application needs to function. Start with the smallest possible set. Consult the authorization server's and resource server's documentation for the specific scope strings they define.

**5. Implement the authorization request.**
When the user initiates the flow, generate a cryptographically random `state` value. Store it bound to the user's session. Construct the authorization URL with `response_type=code`, your `client_id`, your `redirect_uri`, your scopes, and the `state`. Redirect the user's browser.

**6. Implement the callback handler.**
At your redirect URI:
- Read the `state` from the callback. Compare it to what you stored. If mismatch or missing, reject the request.
- If the callback has an `error` parameter, handle it gracefully (user denied, etc.).
- Extract the `code`.

**7. Exchange the code.**
From your server, POST to the token endpoint with `grant_type=authorization_code`, the `code`, your `redirect_uri` (must match exactly), and your `client_id` + `client_secret` (confidential) or PKCE verifier (public). Handle errors from the token endpoint explicitly.

**8. Store and use the access token.**
Store the access token server-side (in session, not in the browser). Use it as a Bearer token in requests to the resource server. Store the refresh token securely for later use.

**9. Plan for expiry.**
Access tokens are short-lived. Plan how you will detect expiry and use the refresh token to obtain a new access token. This is token lifecycle management (Rung 8).

**10. Design for revocation.**
Know how the authorization server supports revocation. When users disconnect the integration or log out, call the revocation endpoint. Do not just discard the token locally.

---

## Produce the Artifact

Your handle for this lesson is the sequence diagram below, plus three sentences. Annotate this diagram in your own notes/docs with your actual values.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                  Authorization-Code Grant — Full Flow                    │
│          Resource Owner | Client (Server) | Auth Server | Resource Server│
└──────────────────────────────────────────────────────────────────────────┘

  Resource Owner           Client (App)          Auth Server        Resource Server
       │                       │                      │                    │
       │  1. Clicks "Connect"  │                      │                    │
       │──────────────────────>│                      │                    │
       │                       │                      │                    │
       │  2. Redirect to Auth  │  (generate state,    │                    │
       │     Server with:      │   store in session)  │                    │
       │   - response_type=code│                      │                    │
       │   - client_id         │                      │                    │
       │   - redirect_uri      │                      │                    │
       │   - scope             │                      │                    │
       │   - state             │                      │                    │
       │<──────────────────────│                      │                    │
       │                       │                      │                    │
       │  3. Browser follows redirect to Auth Server  │                    │
       │─────────────────────────────────────────────>│                    │
       │                       │                      │                    │
       │  4. Auth Server shows login + consent screen │                    │
       │<─────────────────────────────────────────────│                    │
       │                       │                      │                    │
       │  5. User authenticates (password to Auth     │                    │
       │     Server only) and grants consent          │                    │
       │─────────────────────────────────────────────>│                    │
       │                       │                      │                    │
       │  6. Redirect back to redirect_uri with:      │                    │
       │   - code (short-lived, single-use)           │                    │
       │   - state (echoed)                           │                    │
       │<─────────────────────────────────────────────│                    │
       │                       │                      │                    │
       │  7. Browser follows redirect to Client       │                    │
       │──────────────────────>│                      │                    │
       │                       │                      │                    │
       │            8. Validate state == stored state │                    │
       │                       │ (reject if mismatch) │                    │
       │                       │                      │                    │
       │            9. POST /token (back-channel, no browser)              │
       │                       │  - grant_type=authorization_code          │
       │                       │  - code                                   │
       │                       │  - redirect_uri                           │
       │                       │  - client_id + client_secret (confidential│
       │                       │    client) OR PKCE verifier (public)      │
       │                       │─────────────────────>│                    │
       │                       │                      │                    │
       │                       │  10. Token response  │                    │
       │                       │   - access_token     │                    │
       │                       │   - refresh_token    │                    │
       │                       │   - expires_in       │                    │
       │                       │   - scope            │                    │
       │                       │<─────────────────────│                    │
       │                       │                      │                    │
       │                       │  11. API call with   │                    │
       │                       │  Authorization:      │                    │
       │                       │  Bearer <access_token>──────────────────>│
       │                       │                      │                    │
       │                       │                      │   12. Validate     │
       │                       │                      │   token (signature │
       │                       │                      │   + scope + expiry)│
       │                       │                      │                    │
       │                       │  13. Protected resource response          │
       │                       │<────────────────────────────────────────  │
       │                       │                      │                    │
       │  14. App renders      │                      │                    │
       │      result to user   │                      │                    │
       │<──────────────────────│                      │                    │
```

**Three required sentences:**

1. OAuth2 solves the password antipattern by allowing a resource owner to grant a client scoped, revocable access to a resource server through an authorization server — without the client ever seeing the resource owner's credentials.

2. The authorization code is exchanged server-to-server (not in the browser) because that back-channel request is authenticated with the client secret, so an attacker who intercepts the code from the redirect URL cannot exchange it without also possessing the secret.

3. Confidential clients (server-side apps that can store a secret) authenticate the code exchange with a client secret, while public clients (SPAs and native apps that cannot) must use PKCE instead — a dynamic per-flow proof that closes the same interception gap without relying on a static shared secret.

---

## Pitfalls

**Pitfall 1: Treating the Access Token as Proof of Identity**

The tell: your application reads the user's ID or email from the access token's payload (or from a JWT's `sub` claim issued by the authorization server) and uses it to authenticate the user — logging them in, creating their session, deciding who they are.

Fix: OAuth2's access token only says "this bearer is authorized to do these scoped things." It says nothing about who the current user is in a way the client can trust directly. For identity, you need an OIDC id_token — a separate, specifically structured JWT that the authorization server issues as an authentication assertion. Reading user identity from an access token works until it does not, and the failure modes are subtle. This is exactly what Rung 7 covers.

**Pitfall 2: Omitting or Not Validating the State Parameter**

The tell: your authorization request does not include a `state` parameter, or your callback handler does not compare the returned `state` to what you stored before the redirect.

Fix: Generate a cryptographically random `state` value before every authorization request (at least 128 bits from a secure random source). Store it bound to the user's session (not globally). In the callback handler, validate `state` before doing anything else with the `code`. Return an error and do not proceed if validation fails. Some OAuth2 libraries handle this automatically — verify that yours does.

**Pitfall 3: Loose or Unregistered Redirect URIs**

The tell: your client registration uses a wildcard redirect URI (e.g., `https://yourapp.com/*`), a prefix match, or multiple near-duplicate URIs; or your callback handler accepts a `redirect_uri` from a request parameter and forwards the user there after login.

Fix: Register the exact, full redirect URIs you need. Configure your authorization server to require exact-match validation — no wildcard, no prefix, no partial match. Never redirect the user to a URL derived from request parameters. Loose redirect URIs enable authorization-code interception via open redirect and are a common source of OAuth2 vulnerabilities documented in the security BCP.

**Pitfall 4: Requesting Overly Broad Scopes**

The tell: your application requests `admin`, `write`, or full-access scopes when it only needs to read one resource type; or you request all scopes "in case we need them later."

Fix: Request the minimum scopes required for your current feature set. Scope requests are visible to users on the consent screen — broad scopes reduce trust and may cause authorization failures. If you need more scope later, you can request an incremental authorization. The principle is least privilege: an access token with a narrow scope limits the blast radius if it is stolen or misused.

**Pitfall 5: Using the Implicit Grant for New Work**

The tell: your authorization request uses `response_type=token` (the implicit grant), or your SPA is receiving an access token directly in the URL fragment `#access_token=...`.

Fix: Migrate to `response_type=code` with PKCE (Rung 7). The implicit grant puts the access token in the URL (visible in browser history and referrer headers) and provides no mechanism for client authentication. It was deprecated in the OAuth 2.0 Security BCP because PKCE gives public clients equivalent or better security without these exposures. No new OAuth2 implementation should use implicit.

**Pitfall 6: Embedding a Client Secret in a Public Client**

The tell: your SPA or mobile app source code, build output, or binary contains the `client_secret`; or you ship a `client_secret` in an environment variable that gets bundled into frontend JavaScript.

Fix: Recognize that any secret accessible to client-side code or an installed app is not a secret. For SPAs and mobile apps, you are building a public client — use PKCE instead of a client secret. Audit your build pipeline to ensure that secrets used in server-side code are not accidentally bundled into client-side assets. If a client secret has been exposed, rotate it immediately.

---

## Terms Used

- **OAuth2** — An authorization framework (RFC 6749) that enables a resource owner to grant a client limited, scoped, revocable access to a resource server through an authorization server, without sharing credentials.

- **Delegated authorization** — The act of granting a third party permission to act on your behalf within a defined scope, without giving them your credentials. OAuth2 is the standard mechanism for delegated authorization on the web.

- **Resource owner** — In OAuth2, the entity (typically the user) who owns the resource being protected and can grant or revoke access to it.

- **Client** — In OAuth2, the application requesting access to a resource on behalf of the resource owner. Not the browser — the entire application, including its server component.

- **Authorization server** — The server that authenticates the resource owner, obtains their consent, and issues tokens (access tokens, refresh tokens). Examples: Google's auth service, Auth0, Okta, Cognito.

- **Resource server** — The server hosting the protected resource. It validates access tokens on incoming requests and enforces scope. Examples: Google Calendar API, your own backend API.

- **Authorization-code grant** — The OAuth2 grant type where the authorization server issues a short-lived code to the browser, which the client then exchanges server-to-server for an access token. The recommended grant for almost all use cases.

- **Redirect URI** — The URL registered with the authorization server where the user is sent after authorization (with the authorization code). Must be registered exactly and validated exactly on every request.

- **Authorization code** — A short-lived, single-use opaque value returned to the client's redirect URI after user consent. It has no value on its own — it must be exchanged at the token endpoint for an access token.

- **Token endpoint** — The authorization server's HTTP endpoint that accepts code-exchange requests and issues tokens. The code exchange is a server-to-server back-channel call, not a browser request.

- **Access token** — A credential issued by the authorization server that the client presents to the resource server to access protected resources. Scoped to specific permissions and typically short-lived.

- **Scope** — A string representing a specific permission or capability the client is requesting. Scopes are defined by the authorization server and resource server. Examples: `email`, `calendar.readonly`, `repos`.

- **State parameter** — A random, unguessable value included in the authorization request and stored by the client, then validated when it is echoed back in the callback. Protects against CSRF attacks on the OAuth2 callback.

- **Consent** — The authorization server's UI step where the resource owner explicitly approves the client's scope request. A key security and transparency mechanism — the user sees exactly what they are authorizing.

- **Confidential client** — An OAuth2 client capable of securely storing a client secret (e.g., a server-side web application). Authenticates itself to the token endpoint with client_id + client_secret.

- **Public client** — An OAuth2 client that cannot securely store a client secret (e.g., a SPA or native mobile app). Uses PKCE instead of a client secret for the token exchange.

- **Implicit grant** — A deprecated OAuth2 grant type that returned the access token directly in the redirect URL fragment. Superseded by authorization-code + PKCE for public clients.

- **Password grant** — A deprecated OAuth2 grant type (resource-owner password credentials) where the client collects the user's username and password directly. Reintroduces the password antipattern OAuth2 was built to eliminate.

---

## Going Deeper

**Read:**
- RFC 6749 (the OAuth2 spec) — read the introduction and the authorization-code grant sections conceptually. Do not try to memorize parameters; read to understand the design intent.
- The OAuth 2.0 Security Best Current Practice (BCP) — the IETF document that deprecated implicit and password grants and formalized PKCE requirements. The introduction is accessible even if the full spec is dense.
- The Threat Model section of the BCP in particular: it is a practical enumeration of the attacks OAuth2 flows face and the mitigations.

**Practice:**
- Draw the sequence diagram from memory — all four roles, every redirect and HTTP call, including state, scope, and the server-to-server token exchange. If you can draw it cleanly, you understand the flow.
- Build a minimal authorization-code integration against a real provider (GitHub, Google) using your language of choice. Pay specific attention to: state generation and validation, the exact redirect_uri match, and where the client secret lives.
- Audit an existing integration: what grant type is it using? Is state validated? Are redirect URIs exact-match registered? Are scopes minimal?

**Bridge to Rung 7:**
Rung 6 ends with a gap deliberately left open. The authorization code travels through the browser — in the redirect URL — before the server-to-server exchange. For confidential clients, the client secret seals this gap: an attacker with the code still cannot exchange it. But for public clients (SPAs, mobile apps), there is no client secret. That gap is exactly what **PKCE** (Proof Key for Code Exchange) closes — it gives public clients a dynamic, per-flow proof without a static secret.

And there is a second gap this lesson deliberately avoided: OAuth2's access token says "authorized to do X" but does not say "this is Alice" in a way the client can cryptographically verify. Knowing who the user is — authentication, not just authorization — requires the id_token that OIDC adds on top of OAuth2. Rung 7 brings both PKCE and OIDC together into a complete picture of the authorization-code flow done right.
