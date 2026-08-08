# Lesson 9 — SSO, Federation, and the BFF Pattern

> **Identity stops living inside one app**: when users span multiple services, you need a single gate that all of them trust — and a way to keep tokens out of JavaScript's reach entirely.

**Tier:** Expert  ·  **Lesson handle:** An SSO architecture diagram for three apps behind one identity provider, then a redesign of the browser-facing app as a BFF, annotated with where tokens live in each design, how login and logout propagate, cross-domain cookie considerations, and the XSS surface the BFF removes.

---

## Intuition

Picture a theme park with half a dozen rides. At the old version of the park, each ride had its own ticket booth. You bought a separate ticket for the roller coaster, another for the log flume, another for the carousel. Every time you wanted to try something new you joined a new queue, paid again, and proved who you were again. It was tedious, error-prone, and if you lost one ticket you lost access to that ride — but only that ride.

The modern park replaced all of that with a single wristband. You prove your identity at the main gate once. A staff member scans your wrist at each ride entrance. The rides themselves never handled money, never verified your age, never stored your name. They just trust the gate's judgment, encoded in the wristband. If the park's security team decides your wristband is invalid — maybe it was reported stolen — every ride stops admitting you simultaneously. One gate. One truth. Every ride is a relying party.

That is single sign-on. The "gate" is the identity provider. The "rides" are your applications. The "wristband" is a signed id\_token issued by the IdP after authentication. The applications trust the IdP's signature and never re-prompt for credentials.

Now add a second problem. Your theme-park mobile app runs in a browser. Somewhere in that browser — in JavaScript memory, in localStorage, or tucked away in a cookie — your OAuth access tokens have to live so the app can make API calls on your behalf. The trouble is that the app also loads third-party ad scripts, analytics libraries, and a customer-chat widget. All of that code runs in the same JavaScript origin. If any of it is compromised or injected, it can reach into localStorage and steal your access tokens. You've read the wristband, but left it on the gift shop counter.

The Backend-for-Frontend pattern solves this with a concierge desk. Instead of handing the access token directly to the browser, the browser-facing backend (the "BFF") acts as a concierge: it holds all the OAuth tokens in server-side session storage, makes API calls on the browser's behalf, and sends the browser only a plain opaque session cookie. If a pickpocket (XSS script) rifles through the browser's pockets, there is nothing worth stealing. The session cookie is HttpOnly — JavaScript cannot read it. The OAuth tokens never crossed the browser boundary at all.

---

## What's Actually Happening

### a. Single Sign-On: authenticate once, access many

SSO is a user-experience goal, not a protocol. It means a user who authenticates to one application is recognized as already authenticated when they navigate to a second application, without being asked to type a password again. Underneath that goal several technical mechanisms are possible, but the dominant current approach in web architecture is OIDC federation.

The core mechanism is simple: the IdP maintains an IdP-level session (a cookie at `idp.example.com`). When application A redirects the user to the IdP for login, the IdP checks whether that IdP-level session cookie is already present. If it is, the IdP authenticates the user silently — or with a very lightweight "you are already logged in" confirmation — and issues a new authorization code for application A. Application A exchanges that code for tokens. Application B, when it later needs to authenticate the same user, does the same redirect. The IdP again finds the session cookie present, skips the password prompt, and issues tokens for application B.

This means each application still runs its own per-app session (its own cookies, its own server-side session store, its own concept of "logged in"). The IdP session is a layer above all of that. You have at minimum three session boundaries to reason about:

1. **The IdP session** — the long-lived cookie at the IdP's domain, created at first login.
2. **Per-app sessions** — each relying party's own HttpOnly cookie and server-side session.
3. **Token lifetimes** — the short-lived access token and the longer-lived refresh token the RP obtained from the IdP.

These layers are mostly independent. A user can be "logged into" application A (per-app session alive) even after the IdP session has timed out. Conversely, the IdP session can be alive while app A's own session has expired due to idle timeout. Most SSO bugs come from confusing these layers.

```mermaid
sequenceDiagram
    participant User as Browser
    participant A as App A
    participant B as App B
    participant IdP

    User->>A: visit app A
    A->>IdP: redirect to /authorize
    IdP-->>IdP: check IdP session cookie, absent
    IdP->>User: show login prompt
    User->>IdP: submit credentials
    IdP-->>IdP: set IdP session cookie
    IdP->>A: authorization code
    A->>A: exchange code for tokens, start app A session

    User->>B: later, visit app B
    B->>IdP: redirect to /authorize
    IdP-->>IdP: check IdP session cookie, present
    IdP->>B: authorization code, no login prompt
    B->>B: exchange code for tokens, start app B session
```
*App B never shows a login prompt because the IdP session cookie is already there, but it still runs its own token exchange and starts its own session.*

### b. OIDC federation vs SAML — the same problem, different lineage

OIDC federation and SAML are both answers to the question: "how does one trust domain (an application) delegate authentication to a foreign trust domain (an IdP) and receive a cryptographically verifiable assertion of who the user is?"

**OIDC federation** uses the OAuth2 authorization-code flow extended with the `openid` scope. The IdP issues an id\_token — a signed JWT — alongside the access token. The relying party validates the id\_token's signature against the IdP's published JWKS endpoint, checks `iss`, `aud`, `exp`, and `nonce`, and extracts the user's identity from the `sub` claim. The protocol is JSON and HTTP-native, works well in modern web and mobile contexts, and the tooling is mature.

**SAML** (Security Assertion Markup Language) is an older XML-based standard that dominated enterprise identity federation for over a decade and is still pervasive in corporate environments. Instead of a JWT, SAML issues an XML document called an assertion, signed with XML digital signatures. The relying party receives the assertion — either directly via HTTP POST to a callback endpoint or via a redirect — and validates the signature against the IdP's public certificate. SAML's service-provider (SP) corresponds to OIDC's relying party; SAML's identity-provider (IdP) is the same concept. The core flows differ in mechanics but accomplish the same thing: the SP gets a verified claim about who the user is.

When should you care about SAML? When integrating with enterprise customers who use Microsoft Active Directory Federation Services, Okta's SAML interface, or legacy HR systems that only speak SAML. Many identity platforms (Auth0, Okta, Azure AD B2C, Keycloak) can act as a SAML SP while being an OIDC IdP — brokering between the two worlds so your application only speaks OIDC while your enterprise customer's ADFS only speaks SAML. From your application's perspective, OIDC is the right default for greenfield work. SAML is something you support because your enterprise buyer's IT department demands it, not because you chose it.

### c. The hard parts of SSO: session boundaries, cross-domain cookies, logout propagation, blast radius

**Session boundaries.** Because each app runs its own session independent of the IdP session, you cannot simply check "is the IdP session alive?" to determine whether a given app session is valid. The app session might be alive past IdP session expiry (user's password was changed at the IdP), or the IdP session might be alive but the app session was explicitly invalidated (admin revoked the user's access in just one app). You need to be explicit about which layer you are inspecting when you ask "is this user authenticated?"

**Cross-domain cookie behavior.** SSO relies on the user's browser sending the IdP-session cookie when it redirects to the IdP domain. This works only if the browser allows third-party cookies (cookies sent on cross-site requests). For years, the SSO redirect flow was immune to this because the user's browser is actually navigating (a top-level redirect), not just making a subresource request — and first-party navigation has traditionally been outside the scope of third-party-cookie restrictions. However, browser policy in this area is evolving. Older SSO "silent refresh" patterns that used hidden iframes to check IdP session status relied on the browser loading the IdP's cookie in a cross-site iframe — and that pattern is being actively killed by browser vendors. The reliable pattern is explicit top-level redirect for all authentication, with PKCE, even for "silent" re-authentication.

**Logout propagation.** Logout in an SSO system has at least three distinct operations: logging out of the per-app session, logging out of the IdP session, and — ideally — propagating the logout signal to all other relying parties that may have active sessions for the same user. The third step is hard. Two mechanisms exist:

- **Front-channel logout:** the IdP redirects the user's browser to a logout endpoint on each RP sequentially (or via embedded iframes). The RP responds by clearing its own session. This is fragile: it relies on the browser being available and willing to follow all the redirects, and iframes are increasingly blocked.
- **Back-channel logout:** the IdP sends an HTTP POST directly from the IdP's server to a registered logout endpoint on each RP, out of band from the browser. The RP receives a signed logout token and must invalidate the session corresponding to the `sub` and `sid` claims in that token. This is more reliable because it does not depend on the user's browser and works even when the user cleared their cookies or is on a different device.

Most production SSO deployments want both: front-channel for user-visible immediate feedback, back-channel as the reliable backstop.

```mermaid
sequenceDiagram
    participant User as Browser
    participant A as App A
    participant IdP
    participant B as App B

    User->>A: click "log out"
    A-->>A: clear app A session
    A->>IdP: redirect to end-session endpoint
    IdP-->>IdP: clear IdP session
    IdP->>B: back-channel logout POST, signed logout token, out of band
    B-->>B: look up session by sub and sid, invalidate it
    IdP->>User: redirect back to app A
    Note over User,B: App B's session is gone even though the<br/>user's browser never visited app B
```
*Back-channel logout works server-to-server, so it still reaches app B even if the user's browser never opens that tab.*

**RP-initiated logout** is the complement: when the user explicitly clicks "log out" in one RP, that RP should redirect to the IdP's end-session endpoint, causing the IdP to clear its own session and optionally propagate back-channel logout tokens to all registered RPs. Without RP-initiated logout, a user who "logs out" of one app has cleared only that app's session — the IdP session (and therefore silent re-authentication for all other apps) is still active.

**Blast radius.** Because every application in your SSO ecosystem trusts the same IdP, a compromise of the IdP is catastrophic. If an attacker can issue valid tokens from the IdP — by compromising the IdP's signing key, the IdP's admin console, or a privileged user account at the IdP — they have access to every application in the federation. This is the IdP blast radius. Mitigations include: using a reputable managed IdP (Auth0, Okta, Azure AD, Keycloak with hardened ops) rather than a homegrown one; rotating signing keys regularly and publishing them via JWKS; monitoring for unusual token issuance patterns; and implementing step-up authentication for high-privilege operations so that even a compromised session cannot reach the most sensitive functions without re-verification.

### d. The browser storage problem revisited

Rung 3 established the core tension: HttpOnly cookies protect against XSS but require CSRF defense; localStorage is CSRF-immune but XSS-fatal. Rung 5 noted that JWTs in localStorage are convenient but mean a successful XSS can exfiltrate long-lived credentials. Rung 8 pushed toward short-lived access tokens and refresh rotation.

Current best-practice guidance (reflected in documents like OAuth2 for Browser-Based Apps and the work of the OAuth Security BCP) goes further: for browser-based applications, keeping OAuth tokens in JavaScript-reachable storage at all is increasingly considered unacceptable for sensitive contexts. The BFF pattern is the architectural answer.

### e. The Backend-for-Frontend pattern

The BFF pattern places a server-side component — the "backend for frontend" — between the browser and the OAuth resource servers. The BFF is under your control, runs server-side, and is a first-class part of your application architecture. The user's browser interacts only with the BFF. The BFF holds OAuth tokens in server-side memory or a server-side session store. The browser holds a single, opaque, HttpOnly, SameSite=Strict (or Lax) session cookie that points to the BFF's server-side session.

Here is the full flow:

1. The browser navigates to your app and discovers it is not authenticated. The BFF redirects the browser to the IdP with a PKCE authorization request.
2. The user authenticates at the IdP. The IdP redirects back to the BFF's callback endpoint with an authorization code.
3. The BFF (server-side) exchanges the code for tokens using the PKCE `code_verifier`. The BFF stores the `access_token`, `refresh_token`, and `id_token` in a server-side session.
4. The BFF sets an HttpOnly session cookie on the browser's response. No token is returned to the browser.
5. Subsequent browser requests include the session cookie. The BFF looks up the session, retrieves the access token, and proxies the request to the resource server with the `Authorization: Bearer` header added server-side.
6. When the access token expires, the BFF refreshes it silently using the refresh token, updates the server-side session, and continues proxying. The browser is unaware.
7. When the user logs out, the browser calls the BFF's logout endpoint. The BFF invalidates the server-side session, clears the cookie, and initiates an RP-initiated logout redirect to the IdP's end-session endpoint.

```mermaid
sequenceDiagram
    participant User as Browser
    participant BFF
    participant IdP
    participant RS as Resource server

    User->>BFF: request, not authenticated
    BFF->>User: redirect to IdP, PKCE authorization request
    User->>IdP: authenticate
    IdP->>BFF: redirect to callback with authorization code
    BFF->>IdP: exchange code for tokens, code_verifier, server-to-server
    IdP->>BFF: access_token, refresh_token, id_token
    BFF-->>BFF: store tokens in server-side session
    BFF->>User: set HttpOnly session cookie

    User->>BFF: request, with session cookie
    BFF-->>BFF: look up session, get access token
    BFF->>RS: proxy request, Authorization Bearer token
    RS->>BFF: response
    BFF->>User: response, no token included
```
*The access token and refresh token never cross into the browser at any point in this exchange, only the opaque session cookie does.*

What does this remove from the browser's attack surface? Everything. An XSS script running in the browser's JavaScript context can read localStorage, can read non-HttpOnly cookies, and can make requests using the session cookie (which is why CSRF defense is still necessary). It cannot, however, read the access token or refresh token because those never left the server. Even if the XSS script successfully makes an authenticated request through the BFF via the session cookie, the BFF can apply rate limiting, anomaly detection, and additional authorization checks that a pure-client-side token holder cannot. The blast radius of a successful XSS narrows from "attacker has your access and refresh tokens and can impersonate you independently of your browser session" to "attacker can make requests through your current browser session until you close the tab."

**What the BFF does not remove:** the ability to make requests via an active session cookie. A CSRF attack or an XSS-driven request can still perform actions using the session cookie. CSRF mitigation on every mutating endpoint remains mandatory. The BFF is not a silver bullet; it shifts the attack from long-lived credential theft to session-riding, which is meaningfully harder and more detectable.

**The cost of the BFF.** The BFF is an extra tier: it must be deployed, scaled horizontally (with a shared session store — typically Redis — if you run multiple instances), and maintained. Its cookie must be SameSite=Strict or Lax so the browser sends it on same-site navigations; if your BFF and your API live on different top-level domains the architecture gets more complex. Typically, the BFF and the browser-facing app share a domain (e.g., `app.example.com` for the BFF, `api.example.com` for the resource server), keeping the session cookie first-party and SameSite=Lax compatible.

**Third-party cookie deprecation and the BFF.** As browsers reduce support for third-party cookies, architectures that relied on cross-domain cookie sharing for SSO or for the BFF pattern face pressure. The BFF pattern responds well: the session cookie is between the browser and the BFF (same site), not cross-site. Third-party cookie deprecation strengthens the case for BFF over patterns that relied on iframes or cross-domain cookie access.

### f. Putting it together: three apps, one IdP, one BFF

Consider three applications:
- **Portal** — a browser-based React SPA (public-facing)
- **Admin** — a browser-based internal dashboard
- **API** — a backend REST service that Portal and Admin call

All three are in the same organization and should share the same identity. The identity provider is a centrally managed OIDC IdP.

Without BFF: Portal and Admin each do the authorization-code+PKCE flow and store access tokens in memory or localStorage. API validates the Bearer token on each request.

With BFF: Portal's JavaScript only talks to the Portal BFF. The Portal BFF holds Portal's access tokens for the API. Admin is architecturally identical with its own BFF. The API still validates Bearer tokens, but now the token in the Authorization header comes from the BFF, not from the browser. The browser has no token. Admin could also be implemented as a traditional server-rendered app (SSR), in which case the SSR server is the BFF by default.

---

## The Workflow (copy this)

**Part 1: Design the SSO architecture**

1. **Name your trust boundaries.** List every application that will share the same identity. Designate one OIDC IdP (managed service or self-hosted). Decide whether any apps need SAML support (usually: yes if enterprise customers, no for greenfield web).

2. **Map the session layers.** For each app, document: the IdP session (long-lived, IdP domain), the per-app session (app's HttpOnly cookie), and the token lifetimes (access: short, refresh: longer). Draw these as three horizontal layers.

3. **Define login flow.** When an unauthenticated user hits any app, that app redirects to the IdP with PKCE. IdP checks its own session. If present: silent re-authentication (SSO). If absent: login prompt. Either way the IdP issues an authorization code back to the app's registered redirect URI.

4. **Define logout flow.** Clicking "log out" in any app must:
   - Clear the per-app session (server-side session invalidated, cookie cleared).
   - Redirect to the IdP end-session endpoint (RP-initiated logout), clearing the IdP session.
   - Register back-channel logout endpoints on every RP so the IdP can push logout signals server-to-server when any RP initiates a logout.
   - Optionally add front-channel logout as a supplementary mechanism.

5. **Document cross-domain cookie risks.** If any app is on a different registrable domain from the IdP, flag which cookie behaviors are relied upon. Confirm that all redirects are top-level navigations (not iframes). Eliminate any silent-refresh-via-iframe patterns.

6. **Identify the IdP blast radius.** List every app and data tier that trusts the IdP. Document what an attacker with the IdP's signing key could access. Record key-rotation policy and JWKS endpoint. Confirm that JWKS is cached with TTL and that key rotation does not cause hard failures.

**Part 2: Redesign the browser-facing app as a BFF**

7. **Add a BFF server tier.** If your browser app is a pure SPA today, introduce a server process (Node/Express, Go, whatever fits your stack) on the same domain as the SPA. This is your BFF.

8. **Move the OAuth flow to the BFF.** The BFF holds the OAuth client credentials (client ID, client secret if confidential; PKCE only if public). The BFF performs the authorization-code+PKCE exchange server-side. The browser initiates the flow by calling a BFF endpoint (e.g., `GET /auth/login`); the BFF builds the redirect URL and sends it to the browser.

9. **Store tokens server-side.** After the token exchange, the BFF stores `access_token`, `refresh_token`, and `id_token` in a server-side session (Redis-backed if horizontally scaled). The BFF creates an HttpOnly, Secure, SameSite=Lax session cookie and sets it on the browser response. No token is returned in the response body or in a non-HttpOnly cookie.

10. **Build API proxy routes.** For every resource-server endpoint the browser needs to call, add a proxy route in the BFF. The BFF reads the session, retrieves the access token, and forwards the request with `Authorization: Bearer <token>`. Handle token refresh transparently in this layer.

11. **Add CSRF defense.** Because the browser holds a cookie, mutating BFF routes need CSRF protection. Use the double-submit cookie pattern or the synchronizer token pattern on all state-changing endpoints.

12. **Implement the logout endpoint.** `POST /auth/logout` on the BFF must invalidate the server-side session, clear the session cookie, then redirect the browser to the IdP's end-session endpoint with `post_logout_redirect_uri` pointing back to the app.

13. **Verify XSS surface reduction.** Run your browser's developer tools. Confirm that `document.cookie` shows the session cookie is HttpOnly (not readable). Confirm there is no access token in localStorage, sessionStorage, or any readable cookie.

---

## Produce the Artifact

```
SSO + BFF Architecture — Three Apps, One IdP
==============================================

IDENTITY PROVIDER (idp.example.com)
  - OIDC authorization endpoint
  - Token endpoint
  - JWKS endpoint
  - End-session endpoint (RP-initiated logout)
  - Back-channel logout endpoint registrations for each RP
  - IdP-level session: HttpOnly cookie at idp.example.com

          |         |         |
          | OIDC    | OIDC    | OIDC
          | authz   | authz   | authz
          | code    | code    | code
          |         |         |
    ┌─────▼──┐  ┌───▼────┐  ┌▼────────────┐
    │ PORTAL │  │ ADMIN  │  │ API SERVER  │
    │  BFF   │  │  BFF   │  │  (resource  │
    │(server)│  │(server)│  │   server)   │
    └────┬───┘  └───┬────┘  └─────────────┘
         │          │             ▲     ▲
  HttpOnly          │             │     │
  session           │    Bearer   │     │ Bearer
  cookie            │    token    │     │ token
         │          │  (server-   │     │ (server-
    ┌────▼──┐   ┌───▼────┐  side, │     │ side)
    │Portal │   │ Admin  │  never  │     │
    │Browser│   │Browser │  in     │     │
    │ (SPA) │   │ (SPA)  │  browser│     │
    └───────┘   └────────┘         │     │
         │                         │     │
         └─────── API calls ───────┘     │
           (via BFF proxy)               │
                                         │
    Admin BFF ───── API calls ───────────┘
           (via BFF proxy, Bearer added server-side)


WHERE TOKENS LIVE
─────────────────
  IdP session cookie    → idp.example.com, HttpOnly (browser, IdP domain only)
  Portal access token   → Portal BFF server-side session (Redis)
  Portal refresh token  → Portal BFF server-side session (Redis)
  Admin access token    → Admin BFF server-side session (Redis)
  Admin refresh token   → Admin BFF server-side session (Redis)
  Browser (Portal)      → HttpOnly session cookie only — NO tokens
  Browser (Admin)       → HttpOnly session cookie only — NO tokens

XSS SURFACE
───────────
  Without BFF: XSS in Portal browser JS can steal access_token + refresh_token
               from localStorage/sessionStorage/memory → full offline impersonation
  With BFF:    XSS in Portal browser JS finds only an HttpOnly cookie it cannot read
               → XSS can only ride the active session; exfiltration of tokens is impossible

LOGIN FLOW (Portal, SSO active)
────────────────────────────────
  1. Browser → Portal BFF: GET /protected (no session cookie)
  2. Portal BFF → Browser: 302 redirect to IdP /authorize?...&code_challenge=...
  3. Browser → IdP: GET /authorize (IdP-session cookie present → silent auth)
  4. IdP → Browser: 302 redirect to Portal BFF /callback?code=...
  5. Portal BFF → IdP: POST /token (code + code_verifier) [server-to-server]
  6. IdP → Portal BFF: { access_token, refresh_token, id_token }
  7. Portal BFF: store tokens in Redis session; set HttpOnly session cookie
  8. Portal BFF → Browser: 302 redirect to /protected (with Set-Cookie)
  9. Browser → Portal BFF: GET /protected (with session cookie)
  User sees their dashboard. No token ever in browser JS context.

LOGOUT FLOW (RP-initiated + back-channel)
──────────────────────────────────────────
  1. Browser → Portal BFF: POST /auth/logout (with CSRF token)
  2. Portal BFF: invalidate Redis session, clear session cookie
  3. Portal BFF → Browser: 302 redirect to IdP /end_session?
                           id_token_hint=...&post_logout_redirect_uri=...
  4. IdP: clears IdP session; sends back-channel logout POST to all registered RPs
  5. Admin BFF receives back-channel logout token: invalidates matching session
  6. IdP → Browser: 302 redirect to post_logout_redirect_uri (Portal login page)
  User is logged out everywhere. Admin session cleared server-side even without
  user visiting Admin during logout.

CROSS-DOMAIN COOKIE NOTES
──────────────────────────
  Portal BFF domain:  app.example.com       → session cookie: SameSite=Lax, first-party
  Admin BFF domain:   admin.example.com     → session cookie: SameSite=Lax, first-party
  IdP domain:         idp.example.com       → IdP session cookie: first-party to IdP
  API domain:         api.example.com       → no browser cookies; Bearer token from BFF only

  Cross-domain concern: IdP redirect is a top-level navigation (not iframe),
  so IdP session cookie is sent. Do NOT use hidden iframes for silent refresh —
  blocked by modern browsers. Use explicit redirect-based refresh only.

SAML NOTE (enterprise customers)
──────────────────────────────────
  If an enterprise customer's IdP speaks only SAML:
  - Deploy an OIDC-to-SAML broker (your managed IdP acts as SAML SP, OIDC IdP)
  - Portal and Admin still speak OIDC to your IdP
  - Your IdP federates to the customer's ADFS/Okta via SAML assertion
  - Browser-facing architecture (BFF pattern) is unchanged
```

---

## Pitfalls

**Pitfall 1: Ignoring logout propagation**
The tell: a user clicks "log out" in Portal, sees the Portal login screen, then opens Admin and is still logged in — and vice versa. More dangerously, an admin who terminates a user's account sees the user still active in other apps because per-app sessions outlive the IdP session.
Fix: implement RP-initiated logout (redirect to IdP end-session on every logout click) and register back-channel logout endpoints on every RP. Test logout by logging in on two apps, logging out of one, and verifying the other's session is invalidated within seconds without any browser action on the second app.

**Pitfall 2: Underestimating IdP blast radius**
The tell: the security review focuses entirely on individual app hardening while the IdP is a single managed service with shared credentials and no key-rotation schedule.
Fix: treat your IdP as critical infrastructure. Rotate signing keys on a schedule (most managed IdPs automate this via JWKS). Monitor for anomalous token issuance (spike in tokens issued, tokens issued for blocked users). Enable MFA for all IdP admin accounts. Document which downstream systems trust the IdP and what data an attacker could reach with a valid token from each system.

**Pitfall 3: Relying on third-party cookies for cross-domain session checks**
The tell: SSO "silent refresh" uses a hidden iframe pointed at the IdP's `check_session_iframe` endpoint. Works in Firefox today; silently breaks in any browser with strict third-party cookie blocking; already broken in Safari.
Fix: eliminate all iframe-based session checks. Rely on explicit top-level redirect for authentication. If you need to detect an expired IdP session proactively (for UX), use short-lived per-app sessions and let the redirect naturally trigger; or use the IdP's session-management endpoint via a server-to-server call from the BFF rather than a browser-side check.

**Pitfall 4: A BFF that forwards tokens to the browser**
The tell: the BFF is introduced as an architectural upgrade, but somewhere a developer adds a `/auth/token` endpoint on the BFF that returns the access token to the browser for "convenience" (to avoid adding a proxy route for one special API call). The entire security property of the BFF is now defeated.
Fix: establish a rule with teeth: the BFF never returns tokens in response bodies. Every API call goes through a BFF proxy route. Code reviews should flag any endpoint that returns anything containing `token`, `access_token`, or `Bearer`. If a third-party API truly cannot be proxied, evaluate whether it belongs in the BFF's surface at all.

**Pitfall 5: Forgetting CSRF defense on the BFF's session cookie**
The tell: the team correctly notes that tokens are no longer in the browser, concludes "CSRF is an OAuth problem and we've solved OAuth," and ships mutating BFF routes with no CSRF protection. An attacker's page embeds `<form action="https://app.example.com/transfer" method="POST">` and auto-submits it. The browser sends the session cookie. The BFF honors it.
Fix: CSRF defense is required on every mutating route on the BFF, same as any cookie-authenticated server. Use the synchronizer token pattern (CSRF token in a non-HttpOnly readable cookie or in the initial HTML, sent back as a header on mutations) or the double-submit cookie pattern. SameSite=Strict provides meaningful CSRF defense in modern browsers, but SameSite=Lax is the realistic minimum (Strict breaks some navigation flows), and Lax does not cover all POST cases. Rely on an explicit CSRF token, not SameSite alone.

**Pitfall 6: Conflating per-app session expiry with IdP session expiry**
The tell: a user's password is changed at the IdP (or their account is suspended). All per-app sessions remain active because they have their own TTL. Hours later, the user still has access to every app.
Fix: use back-channel logout as described above to push invalidation signals. Additionally, for sensitive applications, keep per-app session TTLs short and force re-authentication via the IdP when the session renews, rather than silently extending sessions indefinitely from a refresh token the BFF holds. This way, even without back-channel logout, per-app access expires within the session TTL.

---

## Terms Used

- **Single sign-on (SSO):** An authentication arrangement where a user who has authenticated to one application in a set is recognized as already authenticated by other applications in the same set, without re-entering credentials.

- **Identity provider (IdP):** The central authority in a federated identity system. It authenticates users, maintains the authoritative IdP-level session, and issues signed tokens or assertions that relying parties trust.

- **Relying party (RP):** An application that delegates authentication to an IdP. It receives a signed id\_token (OIDC) or assertion (SAML) and trusts it rather than verifying the user's credentials itself.

- **OIDC federation:** Using OpenID Connect as the mechanism for SSO. Each relying party participates in the authorization-code flow with the shared IdP and receives an id\_token as the proof of authentication.

- **SAML (Security Assertion Markup Language):** An older XML-based standard for SSO and identity federation, common in enterprise environments. The IdP issues a signed XML assertion; the service provider (equivalent to RP) validates it. Functionally similar goal to OIDC federation; different protocol mechanics.

- **Assertion (SAML):** The XML document issued by a SAML IdP that contains the authenticated user's identity claims, signed by the IdP's private key. Analogous to the id\_token in OIDC.

- **Blast radius:** The scope of systems and data that would be compromised if a single component is attacked. In SSO, the IdP's blast radius is every application and data tier that trusts its tokens.

- **Backend-for-Frontend (BFF):** A server-side component owned by the application team that sits between the user's browser and OAuth resource servers. It holds OAuth tokens in server-side session storage and proxies API calls, so the browser holds only an opaque HttpOnly session cookie.

- **Same-site cookie:** A cookie whose `SameSite` attribute is set to `Strict` or `Lax`, restricting when browsers include it in cross-site requests. A foundational CSRF mitigation and a key property of the BFF's session cookie.

- **Cross-domain cookie:** A cookie attempted to be read or set across different registrable domains. Third-party cookie restrictions in modern browsers increasingly block these, affecting older SSO patterns that relied on cross-domain cookie access (e.g., iframe-based session checks).

- **Third-party cookie deprecation:** The ongoing browser-vendor effort to restrict or eliminate cookies sent by sites other than the one the user is actively visiting. Motivated by privacy concerns; reshapes cross-domain SSO and tracking patterns.

- **Session vs token boundary:** The conceptual distinction between a session (a server-side record tied to a cookie, stateful, explicitly revocable) and a token (a self-contained signed artifact, stateless until the BFF or resource server checks a denylist). The BFF pattern uses a session boundary in the browser and keeps the token boundary server-side.

- **Logout propagation:** The process of ensuring that a logout action in one application cascades to clear the IdP session and the per-app sessions of all other relying parties the user has accessed.

- **Single logout (SLO):** The SSO ecosystem-level mechanism for propagating logout across all relying parties, typically via back-channel or front-channel logout signals from the IdP.

- **RP-initiated logout:** A logout flow initiated by a relying party, which redirects the user to the IdP's end-session endpoint to clear the IdP-level session and trigger propagation to other RPs.

- **Back-channel logout:** Server-to-server logout notification from the IdP to each registered RP's logout endpoint. Does not rely on the user's browser being available; more reliable than front-channel logout.

- **Front-channel logout:** Browser-mediated logout notification where the IdP redirects the user's browser (or loads iframes) to logout endpoints on each RP. Less reliable than back-channel; increasingly blocked for iframe variants.

- **Cross-site request forgery (CSRF):** An attack where a malicious page causes the user's browser to make an authenticated request to a target site using the user's existing session cookie. The BFF's session cookie is subject to CSRF; mutating endpoints require CSRF tokens.

- **HttpOnly:** A cookie attribute that prevents JavaScript from reading the cookie via `document.cookie`. Essential for the BFF's session cookie; means XSS cannot steal it directly.

- **Session (concept):** A server-side record associating a session ID (stored in a browser cookie) with user state and, in the BFF, with OAuth tokens. Stateful and explicitly revocable.

- **id\_token:** A signed JWT issued by an OIDC IdP as proof of authentication. Contains identity claims (`sub`, `iss`, `aud`, `exp`, `nonce`). Validated by the relying party. Not intended for use as an API access credential.

---

## Going Deeper

**Read:**
- The OAuth 2.0 for Browser-Based Applications BCP (IETF draft) — the canonical current guidance on BFF pattern, token storage, and why JS-accessible token storage is discouraged for sensitive apps. Read for the rationale, not just the rules.
- The OAuth 2.0 Security Best Current Practice (RFC 9700) — covers threat model, PKCE requirement, token injection, mix-up attacks; the underlying security reasoning for many choices in this lesson.
- A conceptual SAML vs OIDC comparison from any reputable identity vendor (Okta, Auth0, or Cloudentity all publish good ones) — understand the assertion structure and binding types without needing to implement SAML from scratch.
- OIDC Session Management and Back-Channel Logout specifications at openid.net — the normative specs for the logout propagation mechanisms described here.

**Practice:**
- Take a simple SPA with client-side PKCE token handling and migrate it to a BFF. Concretely: add an Express (or equivalent) server, move the token exchange there, introduce a Redis session store, switch the browser to a session cookie, and add a proxy route. Verify with browser DevTools that no token appears in storage or readable cookies.
- Set up two apps behind a single Keycloak or Auth0 tenant. Log in to app A, open app B, and observe SSO. Then implement back-channel logout: log out of app A, observe that app B's server-side session is cleared without any browser interaction on app B.
- Attempt a CSRF attack on your BFF before and after adding CSRF token validation. Use a simple HTML form from a different origin. Confirm it is blocked after the fix.

**Bridge to Rung 10:**
You have now seen identity spanning trust boundaries (SSO, federation) and the architectural answer for keeping tokens out of the browser (BFF). Rung 10 asks the governance and depth-of-defense questions that architects face: should you build this IdP yourself or buy a managed service, and on what criteria? How do you layer MFA, sender-constrained tokens, and least-privilege scopes on top of what you have built? How do you stay current as standards evolve — not by blindly upgrading but by understanding which properties each standard was designed to provide? The theme-park analogy gets a final upgrade: you are no longer designing one park's entry system, you are advising a park consortium on whether to build a shared gate authority or hire an outside security company, and how to defend the gate itself.
