# Lesson 6 — SameSite Cookies and CSRF: Cutting the Cookie Off at the Cross-Site Border

> **The browser's loyalty problem**: cookies follow the destination, not the sender — SameSite is the fix that teaches the browser to ask "who's sending this?" before it hands over the credentials.

**Tier:** Intermediate  ·  **Lesson handle:** A complete cookie-attribute policy for one session cookie (SameSite + Secure + HttpOnly + Path + prefix, each justified) plus one endpoint that gets an anti-CSRF token layered on top and why.

---

## Intuition

Imagine you have a checking account at First National Bank. Every time you write a check, the bank honors it as long as the check arrives in an official First National envelope and the account number on the stub matches a real account. The bank doesn't ask: was this check written by the account holder, or was it forged by someone who happened to know the account number and had access to a blank envelope?

A cross-site request forgery attack is exactly that: forging a check in your name, mailing it in the right envelope, and watching the bank pay out. The "envelope" is the browser's cookie jar. Whenever your browser fires a request to `bank.example.com`, it looks up all the cookies scoped to that domain and attaches them automatically — without asking who initiated the request. It doesn't matter if the request came from a tab you opened yourself or from a hidden form on `evil.example.net`. The destination gets your cookies either way. The bank sees the right envelope and stamps it paid.

This is ambient authority in action. Your session cookie is a credential, and the browser treats it as a blanket permission slip for any request that lands at the right domain. A malicious page just has to fire the request; the browser does the rest.

SameSite is the fix at the precise mechanical point where the problem lives. It tells the browser: before you attach this cookie to an outgoing request, look at where the request is *coming from*, not just where it's going. If the request originates from a different site than the one that set the cookie — a stranger's domain — leave the cookie at home. The bank now stamps checks only when they arrive from the right mailroom, not from any envelope bearing the right return address on the outside.

That's the whole idea. The rest of this lesson is about making that idea precise, choosing the right SameSite level for your situation, and building the complete cookie-attribute policy around it so that SameSite isn't a single fragile line of defense but the strong center of a coherent, mutually reinforcing set of controls.

---

## What's actually happening

### How the browser attaches cookies

HTTP is stateless. The browser and server have no persistent connection between requests. Cookies solve this by having the server say, once, "remember this token" (via `Set-Cookie`), and the browser dutifully attaches that token to every subsequent request going to the same domain. The decision to attach is based entirely on where the request is *going* — the destination host and path. Not on where the request originated.

That mechanism is intentional and largely correct for the normal case: you load Gmail, the server gives you a session cookie, and the cookie rides along on every subsequent Gmail request. Seamless, invisible session management. The problem is that "every subsequent request going to Gmail" includes requests that a third-party page fires at Gmail on your behalf.

When you're on `attacker.com` and its JavaScript or a hidden form element fires a POST to `gmail.com/account/delete`, the browser looks at the destination (`gmail.com`), finds your Gmail session cookie, and attaches it. Gmail's server receives a fully authenticated, session-bearing DELETE request. If the endpoint doesn't verify that the request came from its own pages, it honors it.

### The anatomy of a CSRF attack

A classic CSRF attack works in three beats:

1. **The victim is authenticated.** The victim has a live session cookie for the target site. They may have the target site open in another tab, or they may have logged in recently and the session cookie hasn't expired.

2. **The attacker lures the victim to a malicious page.** This can be an `<img>` tag whose `src` points to a GET endpoint, a form that auto-submits on load, a fetch call, or an invisible iframe. The attack vector doesn't need to be elaborate.

3. **The browser fires the cross-site request with the session cookie attached.** The target server sees a legitimate-looking authenticated request and acts on it. The state changes — money moves, passwords reset, accounts delete, settings change — without the victim having intended any of it.

The attack works because the browser's ambient authority mechanism (auto-attaching cookies by destination) is the exact thing being abused. The attacker doesn't steal the cookie. They don't need to. They just arrange for the browser to use it for them.

```mermaid
sequenceDiagram
    participant Victim as Victim's Browser
    participant Bank as bank.example.com
    participant Evil as evil.example.net

    Victim->>Bank: Login, receive session cookie
    Victim->>Evil: Visits malicious page
    Evil-->>Victim: Hidden auto-submitting form
    Victim->>Bank: POST /account/delete, cookie auto-attached
    Bank-->>Victim: Request honored, state changed
```

*The browser attaches the cookie because the request's destination matches, never asking where the request came from.*

### SameSite: the three values

The `SameSite` cookie attribute is a direct instruction to the browser: control when you attach this cookie based on the cross-site-ness of the request.

To understand SameSite you have to understand the word "site." A site is a broader concept than an origin. Two URLs share the same site if they have the same registrable domain (roughly, the domain you registered, including its public suffix). `app.example.com` and `api.example.com` are the same site. `evil.example.net` is a different site from `bank.example.com`. SameSite reasons about this site boundary, not the stricter origin boundary.

**`SameSite=Strict`**

Strict is the tightest option. The cookie is never sent on any cross-site request, period. If a user is on `evil.com` and something fires a request to `bank.com`, the bank's session cookie does not go along. If a user is on `news.com` and clicks a link to `bank.com`, the bank's session cookie does not go along on that initial navigation. The user arrives at the bank's site without a session — they'll have to log in, or the page will redirect them to login.

Strict is the correct choice for administrative, financial, or sensitive-action surfaces where arriving from an external link without a session is an acceptable user experience. For most consumer-facing apps it creates friction: links in emails, social shares, and redirects from partner sites all land the user on a logged-out page even when they have a perfectly good session.

**`SameSite=Lax`**

Lax is the middle ground, and since the mid-2020s it has been the browser default when a cookie is set without an explicit SameSite attribute. Lax sends the cookie on cross-site requests only when two conditions are both true: the request is a top-level navigation (the URL in the address bar changes), and the HTTP method is "safe" (GET, HEAD). A user clicking a link to your site from another page gets their session cookie. But a form POST, a fetch, an XHR, an image load, an iframe — none of those get the cookie when they originate cross-site.

Lax defeats the most common CSRF patterns. Most state-changing actions use POST (or PUT/PATCH/DELETE), and Lax blocks those cross-site. The Lax default was a significant improvement over the old "send always" behavior. For most session cookies, `SameSite=Lax` is the sensible baseline.

The gap in Lax: it permits GET-based state-changing requests. If you have any endpoints that change server state on a GET (and you shouldn't, but they exist), Lax won't protect them. And there is a short window at the start of a new session where some browsers permit the cookie to travel cross-site for the first two minutes on top-level navigations regardless of method (the "Lax+POST" exception some browsers implement for compatibility). Explicit `SameSite=Lax` does not have this exception; the default-Lax behavior might.

**`SameSite=None`**

None means: send this cookie on all requests, including cross-site ones. This is the old pre-SameSite behavior, made explicit. The browser requires `SameSite=None` to be paired with `Secure` — if you try to set `SameSite=None` without `Secure`, modern browsers either reject the cookie silently or treat it as `SameSite=Lax`.

`SameSite=None; Secure` is the right choice for cookies that legitimately need to travel cross-site — embedded widgets, payment iframes, SSO tokens that must persist across a redirect from the identity provider, third-party analytics that need identity. Use it consciously, document it, and ensure the rest of the cookie policy (especially HttpOnly and a tight Path) compensates for the loss of SameSite protection.

### The spectrum from unprotected to defended

It helps to picture a spectrum rather than a binary:

```
Old default (no SameSite set)
  → Cookie travels on every cross-site request
  → Full CSRF surface

Browser Lax default (no explicit attribute, modern browser)
  → Cookie withheld on cross-site POST/XHR/fetch
  → Lax+POST window may exist; GET-based state changes unprotected
  → Better, but implicit and browser-dependent

Explicit SameSite=Lax
  → Behavior is locked in regardless of browser defaults
  → Same protection as above, but you declared it — clear intent

SameSite=Strict
  → Cookie withheld on all cross-site requests including top-level navigations
  → Strongest CSRF protection, navigation friction cost
```

Setting `SameSite=Lax` explicitly is strictly better than relying on browser defaults because the explicit attribute is part of your security contract with the browser. A future browser changing its default doesn't break your declared policy.

### The wider cookie attribute policy

SameSite doesn't stand alone. A complete, coherent session cookie deserves every attribute that reinforces it.

**`Secure`**

The `Secure` attribute tells the browser to transmit this cookie only over HTTPS. Without it, the cookie can travel over a plaintext HTTP connection — where anyone on the network path can read it, steal it, and use it directly. This ties back to Rung 3: HSTS gets the browser to HTTPS in the first place; `Secure` makes the cookie refuse to leave unless the channel is encrypted. They reinforce each other. If you have HSTS deployed, a missing `Secure` attribute is a defense-in-depth gap. If you don't have HSTS, `Secure` alone won't save you because the attacker can still lure the browser to an HTTP version of your URL (SSL stripping), and on that unencrypted request, the `Secure` cookie won't travel — but that's cold comfort if your login page is reachable over HTTP and sets the cookie before HTTPS kicks in.

Rule: every session cookie gets `Secure`. Always.

**`HttpOnly`**

`HttpOnly` tells the browser that client-side JavaScript may not read this cookie. `document.cookie` returns nothing for HttpOnly cookies. The cookie is invisible to script.

This doesn't stop CSRF directly — CSRF doesn't require reading the cookie, it only needs the browser to attach it — but it is a critical defense against the complementary attack class: XSS. When an attacker manages to inject script into your page (covered in depth in Rung 7), one of the most valuable things that script can do is steal the session cookie and exfiltrate it. HttpOnly closes that channel. The attacker's script can't read the cookie, so even a successful XSS injection can't hand the attacker direct session takeover through cookie theft. Combined with SameSite, you get: the cookie can't be attached to attacker-initiated cross-site requests (SameSite), and the cookie can't be read by attacker-injected script (HttpOnly).

Rule: every session cookie gets `HttpOnly`.

**`Path`**

The `Path` attribute scopes the cookie to a URL prefix. Setting `Path=/` means the cookie travels with all requests to the host. Setting `Path=/api` means only requests to URLs starting with `/api` get the cookie. This is a coarse-grained control — it doesn't provide security isolation between paths in the way SameSite provides isolation between sites, because JavaScript on the same origin can still access cookies regardless of their Path. But it does reduce the surface of requests that carry the credential and can limit collateral exposure in specific misconfiguration scenarios.

For a session cookie on a full-stack app, `Path=/` is typical. If you have a subdomain or path-partitioned multi-tenant application, tighter Path settings might be warranted.

**Cookie name prefixes: `__Host-` and `__Secure-`**

Cookie prefixes are an underused but powerful hardening technique. They are naming conventions that browsers enforce mechanically.

`__Secure-` prefix: if a cookie's name begins with `__Secure-`, the browser will only accept it if it was set over HTTPS and the `Secure` attribute is present. This prevents a plaintext HTTP endpoint from setting or overwriting a cookie that then masquerades as a secure one. You gain a guarantee that the `Secure` attribute was honestly enforced at set time.

`__Host-` prefix: this is stricter. The browser will only accept it if the `Secure` attribute is present, it was set over HTTPS, it has no explicit `Domain` attribute (which would allow it to scope to subdomains), and its `Path` is set to `/`. The `__Host-` prefix binds the cookie to the exact host that set it and prevents it from being scoped wider or overwritten by a less-trusted subdomain.

Why does this matter? In complex deployment topologies with multiple subdomains and shared sessions, a subdomain compromise can let an attacker set cookies on the parent domain that then override legitimate session cookies — a "cookie injection" or "cookie tossing" attack. The `__Host-` prefix closes that vector. If your cookie is named `__Host-session`, no subdomain can forge or overwrite it.

Practical naming:
- `__Host-session=...` for a strict, host-bound session cookie
- `__Secure-remember_me=...` for a remember-me token that should be HTTPS-only but may legitimately need to scope to subdomains

The prefix is purely a naming convention in the HTTP header value — no extra syntax, just the name you choose.

### When SameSite is not enough

SameSite is a strong, structural defense — but it has limits that a complete policy must acknowledge.

**Older browser populations.** Browsers that predate SameSite support (or that have partial implementations) don't enforce it. If your application serves users with older browsers in meaningful numbers, SameSite is not a complete solution on its own.

**GET-based state changes.** As noted above, `SameSite=Lax` and the Lax default both permit the cookie to travel on top-level GET navigations. If any of your endpoints change server state on GET, Lax doesn't protect them. Fix the design first (GET should be safe), and add anti-CSRF tokens as a belt-and-suspenders measure.

**Subdomain compromise.** If one of your subdomains is compromised or runs untrusted content, and your session cookie has a broad `Domain` attribute, an attacker controlling that subdomain can set cookies that interfere with your session. SameSite doesn't protect against same-site-but-different-subdomain attacks — both subdomains are on the same site. This is where `__Host-` prefix and tight Domain scoping become relevant.

**Uncontrolled redirects and open redirectors.** An attacker who can cause your site to issue a redirect to their page (via an open redirect on your domain) can sometimes craft navigations that look like same-site top-level navigations. The details are browser-specific and scenario-specific, but the pattern illustrates that SameSite works at the network level and can be undermined by application-level vulnerabilities.

**Highly sensitive actions — the case for anti-CSRF tokens.** For the most critical state-changing operations — transferring funds, changing email or password, deleting an account, purchasing something — you should layer an anti-CSRF token on top of SameSite even if SameSite is correctly set. An anti-CSRF token is an unpredictable, per-session or per-form value that the server embeds in the page and validates on the receiving end of a state-changing request. An attacker firing a cross-site request can cause the browser to send the session cookie (if SameSite=None) or be blocked by SameSite (if Lax/Strict), but they cannot read the anti-CSRF token from your page — the same-origin policy blocks that. Even in the scenario where SameSite is partially defeated (old browser, subdomain issue, or a future browser bug), the token requirement ensures the server won't honor the forged request.

Anti-CSRF tokens are the belt to SameSite's suspenders on critical endpoints.

**Origin and Referer header checks.** A lighter-weight alternative to anti-CSRF tokens is checking the `Origin` or `Referer` request header on the server side to confirm the request came from your own origin. This is less reliable than token-based validation (both headers can be absent in some browser configurations and are sent by the browser, which a server can't control on the send side) but adds a useful layer in multi-tier defenses.

---

## The workflow (copy this)

Follow these steps when hardening a session cookie and its associated critical endpoints.

**Step 1: Classify every cookie your application sets.**

List all your cookies. For each one, ask: does this cookie need to travel cross-site? Session cookies, authentication tokens, and CSRF state cookies almost never should. Third-party widget tokens, SSO-initiated tokens, and payment-flow tokens sometimes must. Write down your classification — this becomes part of your documented policy.

**Step 2: Choose SameSite for each cookie.**

- Session / auth cookie: start with `Strict` if the UX allows, otherwise `Lax`.
- State cookies that must survive an external link (e.g., an email magic link flow): `Lax` with the rest of the policy tightened.
- Cookies that genuinely must travel cross-site: `None`, paired with `Secure` and documented justification.
- No cookie should be left without an explicit SameSite attribute.

```mermaid
flowchart TD
    A{"Does the cookie need to<br/>travel cross-site?"}
    A -- No, session or auth cookie --> B{"Does the UX allow arriving<br/>logged-out from an external link?"}
    B -- Yes --> C["SameSite=Strict"]
    B -- No --> D["SameSite=Lax"]
    A -- Yes, widget, SSO, or<br/>magic-link flow --> E["SameSite=None + Secure<br/>document the justification"]
```

*Every cookie gets an explicit answer; none are left to the browser's default.*

**Step 3: Apply the full attribute set.**

For every cookie, run through the checklist:
- `Secure` — unless the application legitimately runs over HTTP (development is fine; production never).
- `HttpOnly` — unless there is a specific, documented need for JavaScript to read this cookie (rare; preference tokens sometimes qualify; session cookies never do).
- `Path` — set to the minimum necessary path. For most session cookies, `/` is correct; narrower is better where possible.
- Cookie name prefix — rename your session cookie to `__Host-session` or `__Secure-session` as appropriate. If you can't change the name (legacy constraints), document why and what compensating controls apply.
- `Domain` — avoid setting a wildcard `Domain` attribute unless you need the cookie to span subdomains. Omitting `Domain` scopes the cookie to the exact host, which is the stricter default.

**Step 4: Identify critical endpoints for anti-CSRF token coverage.**

Mark every endpoint that performs a privileged state change: password change, email change, account deletion, fund transfer, purchase, privilege escalation. These get an anti-CSRF token regardless of SameSite coverage.

**Step 5: Implement anti-CSRF tokens on marked endpoints.**

The server embeds a token (generated from a cryptographically secure random source, bound to the session, short-lived) in the HTML form or issues it via an API endpoint for JavaScript-driven apps. The server validates the token on every POST/PUT/PATCH/DELETE to the marked endpoint. The token is distinct from the session cookie — it lives in a form field or a custom request header, not the cookie jar, so the browser's ambient authority mechanism can't deliver it automatically.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: GET /api/csrf-token
    Server-->>Client: token, bound to session
    Client->>Server: POST /account/change-password, X-CSRF-Token header, cookie attached
    alt Token valid
        Server-->>Client: 200 OK, action performed
    else Token missing or mismatched
        Server-->>Client: 403 Forbidden
    end
```

*The token travels outside the cookie jar, so a forged cross-site request can carry the cookie but not the token.*

**Step 6: Audit legacy cookies.**

Review any cookie set by third-party scripts, analytics, or embedded widgets. These aren't your security responsibility in the same way, but they are vectors if they leak to an attacker. Understanding what's on your domain is part of knowing your surface.

**Step 7: Test and document.**

Test the cookie policy using browser dev tools: fire a cross-site request (easiest: a separate test page on a different domain or localhost on a different port) and confirm the session cookie does not appear in the request. Confirm the anti-CSRF token check fails on a forged request. Document the policy — what cookie, what attributes, why, and which endpoints carry tokens — so future engineers don't remove the controls without understanding the consequence.

---

## Produce the artifact

Below is the cookie-policy spec and the anti-CSRF-augmented endpoint spec you produce as the lesson handle. Fill in the bracketed fields for your application.

```
===========================================================
COOKIE POLICY SPEC — [APPLICATION NAME]
===========================================================

SESSION COOKIE
  Name:       __Host-session
  Value:      [cryptographically random, opaque session ID]

  Attributes:
    SameSite=Lax      — blocks cross-site POST/XHR/fetch/img CSRF vectors;
                         top-level GET navigations (e.g., email links) preserve session.
                         Upgrade to Strict if no external links to authenticated pages exist.
    Secure            — HTTPS transmission only; pairs with HSTS (Rung 3) for full enforcement.
    HttpOnly          — JavaScript cannot read this cookie; blocks XSS-based session theft.
    Path=/            — Scoped to full application; narrow to /api if backend-only session.
    (no Domain attr)  — Scoped to exact host; prevents subdomain overwrite vectors.

  Prefix justification:
    __Host- prefix enforced by browser: requires Secure, no Domain, Path=/;
    prevents any subdomain or HTTP endpoint from forging or overwriting this cookie.

REMEMBER-ME TOKEN (if applicable)
  Name:       __Secure-remember
  Attributes:
    SameSite=Lax
    Secure
    HttpOnly
    Path=/
    Domain=[exact host only, no leading dot]
    Max-Age=[long-lived, e.g. 30 days in seconds]

  Note: rotated on use; old token invalidated server-side on next use.

PREFERENCE / UI COOKIES (non-auth)
  Name:       theme, locale, etc.
  Attributes:
    SameSite=Lax
    Secure
    (HttpOnly omitted — JavaScript reads these for UI; no auth value)
    Path=/

===========================================================
ANTI-CSRF TOKEN POLICY
===========================================================

ENDPOINTS REQUIRING TOKEN (in addition to SameSite):
  POST /account/change-password
  POST /account/change-email
  POST /account/delete
  POST /payment/initiate
  POST /settings/transfer-privilege

  [Add any endpoint that changes auth credentials, billing, or account structure]

TOKEN GENERATION:
  - Generated server-side using cryptographically secure randomness
  - Bound to the current session (not per-request unless replay risk is high)
  - Stored server-side or HMAC-signed with the session ID + a server secret
  - Minimum entropy: 128 bits

TOKEN DELIVERY:
  For server-rendered forms:
    <input type="hidden" name="csrf_token" value="[token]">

  For JavaScript/SPA clients:
    GET /api/csrf-token  →  { "token": "[token]" }  (endpoint is SameSite-protected itself)
    Token sent as custom request header:  X-CSRF-Token: [token]

TOKEN VALIDATION (server-side, every marked endpoint):
  1. Retrieve expected token from session store or verify HMAC.
  2. Extract submitted token from form field or X-CSRF-Token header.
  3. Compare with constant-time comparison (avoid timing oracle).
  4. Reject with 403 if absent or mismatched.
  5. Log rejection (not the token value) for anomaly detection.

WHY TOKENS HERE IN ADDITION TO SameSite:
  These endpoints change credentials or initiate financial actions.
  Consequence of a forged request is high.
  SameSite=Lax permits GET navigations and is subject to older browser gaps.
  Token validation is a structural control that does not depend on browser enforcement.
===========================================================
```

---

## Pitfalls

**Pitfall 1: SameSite=None without Secure**

The tell: you set `SameSite=None` on a cookie to allow cross-site use (e.g., an embedded widget), but you omit the `Secure` attribute. Modern browsers silently discard the cookie or fall back to Lax behavior, breaking the widget in non-obvious ways. The cookie appears in Set-Cookie in the response but never arrives on subsequent requests from the embedded context.

Fix: `SameSite=None` and `Secure` are a required pair. Always set them together. If the application isn't running on HTTPS, you cannot legitimately use `SameSite=None`.

---

**Pitfall 2: Assuming SameSite=Lax fully stops CSRF**

The tell: you deploy `SameSite=Lax` and remove anti-CSRF tokens from all endpoints, citing "modern browser defaults." Then an older browser user, a legitimate GET-based state change, or a subdomain issue opens an attack path that Lax doesn't cover.

Fix: SameSite=Lax is a very strong layer, not a complete solution. Keep anti-CSRF tokens on endpoints where the consequence of a successful forgery is high. Layer, don't replace.

---

**Pitfall 3: Using Strict where it breaks legitimate inbound navigation**

The tell: you deploy `SameSite=Strict` on the session cookie, and users who click a login link from an email or a partner referral land on the site in a logged-out state, even though their session is valid. Support tickets multiply. Someone removes Strict and replaces it with nothing (or leaves the attribute out entirely).

Fix: evaluate whether Strict friction matches your UX. For consumer apps with email-link flows, `SameSite=Lax` is usually the right default. Reserve Strict for admin panels and internal tools where external inbound links don't exist or aren't expected to carry a session. Document the decision so the next engineer understands why Lax was chosen deliberately.

---

**Pitfall 4: Forgetting HttpOnly on session cookies**

The tell: the session cookie is visible in `document.cookie` in the browser console. An XSS injection anywhere on the site — even a minor one in a rarely visited page — can exfiltrate the session token. The attacker doesn't need to forge a request; they have the token and can use it directly from anywhere.

Fix: every session cookie gets `HttpOnly`. There is almost no legitimate reason for JavaScript to read a session cookie. If you're using a cookie to store a CSRF token for JavaScript access, that's fine — it has no auth value by itself and you intended JavaScript to read it. But the session credential stays behind the `HttpOnly` flag.

---

**Pitfall 5: Ignoring cookie name prefixes**

The tell: your session cookie is named `session` or `sid`, with no prefix. A subdomain that runs less-trusted content (or is compromised, or is used by a tenant in your multi-tenant SaaS) can issue a `Set-Cookie: session=...` response that overwrites or shadows your legitimate session cookie because it has a broader `Domain` attribute. The legitimate session becomes untrusted.

Fix: name session cookies `__Host-session`. The browser enforces that no response can set a `__Host-`-prefixed cookie without the Secure attribute, no Domain attribute, and Path=/. The overwrite vector disappears. This is free — it's a naming change.

---

**Pitfall 6: Leaking a SameSite cookie over plaintext**

The tell: you set `SameSite=Lax` but omit `Secure`. On an HTTP page (development, a misconfigured environment, a mixed-content redirect), the session cookie travels in plaintext. MITM on the network path captures it. The attacker now has the session token outright — no CSRF needed.

Fix: `SameSite` and `Secure` belong together on every session cookie. The `Secure` attribute costs nothing on an HTTPS-only application and is the guarantee that the credential never leaves the encrypted channel. Pair it with HSTS (Rung 3) for belt-and-suspenders transport enforcement.

---

## Terms used

- **CSRF (cross-site request forgery):** An attack where an attacker's page causes the victim's browser to fire an authenticated request at a target site that the user never intended, exploiting the browser's automatic cookie attachment by destination.

- **Ambient authority:** The implicit, automatic credential a cookie confers on any request to its destination domain — the property CSRF abuses. The browser doesn't ask whether you authorized this particular request; it just attaches the credential because the destination matches.

- **SameSite:** A cookie attribute that controls whether the cookie is sent on cross-site requests. Values are Strict, Lax, and None.

- **Strict:** The SameSite value under which the cookie is never sent on any cross-site request, including top-level navigations. Maximum CSRF protection; may cause navigation friction.

- **Lax:** The SameSite value under which the cookie is sent only on top-level same-site navigations and safe (GET) cross-site top-level navigations. Blocks the common CSRF POST patterns; permits cross-site GET navigations. The modern browser default when no SameSite is specified.

- **None:** The SameSite value under which the cookie is sent on all requests, including cross-site ones. Requires the `Secure` attribute. Used for cookies that legitimately need cross-site transmission.

- **Secure:** A cookie attribute restricting the cookie to HTTPS connections only. Prevents credential theft by network observers on plaintext connections.

- **HttpOnly:** A cookie attribute that prevents client-side JavaScript from reading the cookie. Limits XSS-based cookie theft.

- **Path:** A cookie attribute scoping which URL paths the cookie is transmitted to. Narrows the cookie's surface within the host.

- **`__Host-` prefix:** A cookie name prefix the browser enforces by requiring the Secure attribute, no Domain attribute, and Path=/. Binds the cookie to the exact host and prevents subdomain overwrite attacks.

- **`__Secure-` prefix:** A cookie name prefix the browser enforces by requiring the Secure attribute and HTTPS at set time. Lighter than `__Host-`; allows Domain scoping.

- **Anti-CSRF token:** A server-generated unpredictable value embedded in pages and validated on state-changing requests, confirming the request originated from the application's own pages rather than a forged cross-site request. Complements SameSite for high-consequence endpoints.

- **Site vs origin:** A site is the registrable domain (e.g., `example.com`), a broader grouping than an origin (scheme + host + port). SameSite reasons about the site boundary; the same-origin policy reasons about the origin boundary. Two subdomains on the same registrable domain are same-site but distinct origins.

---

## Going deeper

**Read:**
- The OWASP CSRF Prevention Cheat Sheet is the canonical reference for the full defense spectrum: SameSite, token patterns, and origin/referrer checks. Read it to understand where each layer fits and what scenarios each one covers.
- The RFC or browser specification documentation for cookie attributes (the "Cookies: HTTP State Management Mechanism" spec) is dense but precise if you want to understand exactly what browsers are required to enforce versus what they do by convention.

**Practice:**
- Set up a minimal two-origin test environment: your app on `localhost:3000` and a simple attacker page on `localhost:4000` (different port = different origin, same-site for localhost). Fire form submissions from the attacker page to the app. Observe which SameSite values let the session cookie through. This hands-on test makes the spec concrete in a way no description can.
- Rename a session cookie to `__Host-session`, deploy it, and try to set a cookie with the same name from a subdomain or over HTTP. Watch the browser silently reject it in dev tools. That rejection is the prefix enforcement in action.
- Audit the existing cookies in a real project using browser dev tools (Application > Cookies). For each one, note whether SameSite, Secure, and HttpOnly are set. Classify the gaps by severity: a missing HttpOnly on a session cookie is a higher-priority fix than a missing SameSite on an analytics cookie.

**Bridge to Rung 7:**
Rung 6 handled the credential layer: cookies that carry your identity can't be attached by attackers (SameSite) and can't be read by injected scripts (HttpOnly). But injected scripts can do enormous damage beyond stealing cookies — they can exfiltrate data, modify the DOM, forge requests using the page's own origin, and pivot to the user's other tabs. Rung 7, Engineering a Real CSP, tackles that threat head-on. A Content Security Policy is the header that reduces the blast radius of XSS by constraining where scripts can load from and whether inline code runs at all. Having mastered the cookie-attribute policy at Rung 6, you arrive at Rung 7 with a clear view of what SameSite + HttpOnly already protect and what remains for a well-authored CSP to address — making the layered posture coherent rather than a pile of independent headers.
