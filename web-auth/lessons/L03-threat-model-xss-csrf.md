# Lesson 3 — The Threat Model: XSS, CSRF, and Where Credentials Live

> **You can't choose where to put a token until you know who's trying to take it.**

**Tier:** Novice  ·  **Lesson handle:** A one-page threat-model comparison table of token-in-HttpOnly-cookie vs token-in-localStorage across XSS exposure, CSRF exposure, required mitigation, and failure-if-missing — ending with a default recommendation and the condition that would change it.

---

## Intuition

Picture your web app as a house. Inside that house, valuables are lying around: a session token in a drawer (localStorage), a key hanging by the front door (a non-HttpOnly cookie), whatever. Now imagine two completely different kinds of criminal.

**The XSS attacker is a thief who gets inside your house.** They don't pick your lock from outside. They trick you into letting them in — maybe by slipping a note into a book you trusted, or by hijacking a helper you already invited. Once they're inside and standing in your living room, they can read every sticky note on your desk, look in every open drawer, photograph every document lying flat on the counter. They have the run of the place. Anything your JavaScript can read, they can read. The session token you stored in `localStorage`? They just `JSON.stringify`'d it and sent it to their server. The cookie you forgot to mark `HttpOnly`? Same result. The thief is inside, and they're walking around your origin.

**The CSRF attacker never sets foot in your house.** They don't need to. They know your loyal butler — the browser — follows a simple rule: whenever the butler is asked to deliver a letter to a particular address, he automatically attaches all the credentials for that address, no questions asked. The CSRF attacker sends you a cleverly written letter (a forged cross-site request). You open it — maybe just by viewing a page, maybe by clicking something innocent-looking — and the butler dutifully carries the letter to your bank's server with your cookies already attached. The attacker never read your cookies. They never touched them. They just caused the butler to carry out an order that looked legitimate because it was wearing the right credentials.

These two criminals have almost perfectly opposite capabilities. The XSS thief can read credentials but needs to be inside your origin. The CSRF forger can cause authenticated requests but can't read anything. And the two main places people store tokens — `localStorage` and `HttpOnly` cookies — have almost perfectly mirrored defenses. One is immune to the thief; the other is immune to the forger. Understanding this mirror image is the entire point of this lesson.

---

## What's actually happening

### XSS: the attacker who got inside

Cross-site scripting (XSS) is not really about "scripts from another site." It's about attacker-controlled JavaScript executing in your origin. When that happens, the same-origin policy — the browser's primary isolation mechanism — offers no protection, because the malicious code is already running at your origin. From the browser's perspective, it's your code.

There are three traditional variants, which differ in where the attacker payload is stored and when it runs:

**Reflected XSS** puts the payload in a URL parameter. A victim clicks a crafted link; the server reflects the input back into the HTML response without proper encoding; the browser executes it. The attack is one-shot: it only runs for that request.

**Stored XSS** (also called persistent XSS) puts the payload in a database. An attacker submits malicious content — a forum post, a profile bio, a product review — that the server faithfully stores and later renders to other users. Every person who views that content executes the attacker's script. This is the high-value variant because the attack persists and runs against many victims.

**DOM-based XSS** never goes through the server at all. The payload lives in the URL fragment or some other client-side source (like `window.location.hash`), and vulnerable JavaScript on the page reads it and writes it to the DOM without sanitization. The server's logs don't show anything unusual, which makes it harder to detect.

In all three variants, the relevant question for token storage is the same: once the attacker's JavaScript is running in your origin, what can it reach? It can reach anything your own JavaScript can reach. `localStorage.getItem('access_token')` works just as well from attacker code as from yours. `document.cookie` exposes every cookie that isn't marked `HttpOnly`. A `fetch` call to your API will be sent with whatever headers or cookies are normally attached. The attacker can read, exfiltrate, and replay.

**Exfiltration** is the key word. The attacker's payload typically looks something like: steal the interesting strings, make an outbound request (an image `src` attribute, a `fetch` to an attacker-controlled server, a WebSocket) carrying those strings, and optionally plant a backdoor script for persistence. All of this happens in milliseconds, invisibly, before the user has any idea.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant S as Your Server
    participant V as Victim Browser
    participant X as Attacker Server

    A->>S: Submit malicious content (stored XSS payload)
    S->>S: Store content without sanitization
    V->>S: Request the page
    S->>V: HTML including attacker's script
    V->>V: Execute script, read localStorage/cookie
    V->>X: Send stolen token (image src or fetch)
    Note over V,X: Happens in milliseconds, invisibly
```

*Once attacker JavaScript runs in your origin, it reads whatever your own JavaScript can reach, then quietly ships it out.*

The severity of XSS depends enormously on what's reachable. If the attacker can steal a long-lived token from `localStorage`, they have a window of persistent impersonation. If they can only trigger actions (because the real credential is in an `HttpOnly` cookie they can't read), the damage is bounded to what actions they can cause during the victim's session — serious, but meaningfully narrower.

### CSRF: the attacker who forged the order

Cross-site request forgery (CSRF) exploits the browser's automatic credential-attachment behavior. Cookies are scoped to a domain and path; the browser attaches matching cookies to every request to that domain, regardless of which page triggered the request. This was a design choice that made the web convenient — you can embed an image from a site, link to it, make forms that POST to it — but it has the side effect of making cross-origin requests carry the victim's authentication.

A classic CSRF attack looks like this. The victim is logged into `bank.example.com` and their session cookie is live. They visit `evil.example.com`, which contains a hidden form or an auto-submitting page that fires a POST to `bank.example.com/transfer?to=attacker&amount=5000`. The browser attaches the victim's session cookie because the request goes to `bank.example.com`. The server receives what looks like an authenticated transfer request from the legitimate user and processes it.

The attacker never read the cookie. They couldn't — the response from `bank.example.com` is blocked by the same-origin policy; cross-origin reads are prohibited. All they did was cause a state-changing request to ride the victim's existing credentials. This is why CSRF is sometimes described as a confused-deputy attack: the browser (the deputy) is confused into using the victim's authority on the attacker's behalf.

```mermaid
sequenceDiagram
    participant V as Victim Browser
    participant Bank as bank.example.com
    participant Evil as evil.example.com

    V->>Bank: Log in, receive session cookie
    V->>Evil: Visit evil.example.com
    Evil->>V: Hidden auto-submitting form
    V->>Bank: POST /transfer (cookie auto-attached)
    Bank->>Bank: Verifies cookie, request looks legitimate
    Bank->>V: Transfer processed
    Note over V,Bank: Attacker never reads the cookie, only causes it to be used
```

*The forger never touches the credential — they just get the butler to deliver a forged letter with it already attached.*

CSRF only works for cookies (and other credentials the browser attaches automatically, like HTTP Basic auth). It does not work for tokens stored in `localStorage`, because nothing automatically attaches a `localStorage` value to outgoing requests. Your JavaScript has to explicitly read the token and put it in a header like `Authorization: Bearer ...`. An attacker's forged cross-origin form POST doesn't get to set custom headers — that's blocked by CORS and the same-origin policy. So a `localStorage`-stored token is completely immune to classic CSRF: the attacker's forged request simply doesn't carry the credential.

### The storage tradeoff laid out

Here is the core tension in one sentence: **HttpOnly cookies resist XSS but are exposed to CSRF; localStorage resists CSRF but is fatally exposed to XSS.** Neither is universally safer. Each trades one attack surface for the other.

```mermaid
flowchart TD
    Q{"Where does the token live?"}
    Q -->|HttpOnly Cookie| C1["XSS: cannot read the token"]
    Q -->|HttpOnly Cookie| C2["CSRF: browser auto-attaches it cross-site"]
    Q -->|localStorage| L1["XSS: fully readable and stealable"]
    Q -->|localStorage| L2["CSRF: never auto-attached, immune"]
```

*The two storage options are near-perfect mirrors: each is immune to exactly the attack the other is exposed to.*

**HttpOnly cookies:**

- The `HttpOnly` attribute tells the browser not to expose the cookie to JavaScript. `document.cookie` won't show it. Neither will any XSS payload running in the page. The credential lives in a part of browser storage that your JavaScript — and therefore attacker JavaScript — can't reach.
- However, the browser still attaches the cookie to cross-origin requests when the CSRF conditions are met. The XSS thief can't steal the cookie, but the CSRF forger can still cause it to be sent.
- Mitigation path: add the `SameSite` attribute (more on this in a moment) and implement an anti-CSRF token (also called a synchronizer token or double-submit cookie). These are well-understood, well-supported mitigations. They add a bit of complexity but they work.

**localStorage:**

- `localStorage` values are never automatically attached to requests. A cross-origin attacker cannot trigger their inclusion in any request. CSRF is a non-issue by construction.
- However, any JavaScript running in your origin can call `localStorage.getItem(...)`. XSS gives an attacker full, direct access to every token you've stored there. They can steal the token, exfiltrate it, and use it from another machine entirely. The session theft is persistent and completely out-of-band — your server has no idea the token left the browser.
- Mitigation path: there is no real mitigation. CSP reduces the probability of XSS, and output encoding reduces injection vectors, but these are imperfect defenses that you cannot guarantee. If XSS happens and a token is in `localStorage`, that token is compromised. The attacker doesn't even need to keep running in your page; they have the credential and can use it forever (until expiry).

### Why "JWT in localStorage" is the wrong default

A common pattern promoted by many tutorials goes like this: receive a JWT from your login endpoint, store it in `localStorage`, attach it as a `Bearer` token on every API request. This is CSRF-immune by construction, which is nice. And JWTs look trustworthy because they're signed — the server can verify the signature hasn't been tampered with.

But here's the thing: signing a JWT doesn't help when it's stolen. A JWT is a bearer token. Whoever holds it can use it. The signature just proves the issuer granted it; it says nothing about whether the current holder is the intended recipient. If an XSS attacker reads your JWT from `localStorage` and sends it from their own machine, the server verifies the signature, sees a valid token, and serves the protected resource. Your app has been compromised for the lifetime of that token.

The practical question is: which attack are you better equipped to mitigate — CSRF or XSS? With cookies, CSRF is a known problem with well-tested solutions. With `localStorage`, XSS becomes a catastrophic credential theft problem with no reliable post-hoc mitigation. Given that XSS is one of the most common vulnerability classes in web applications, this is a bad trade. You are exchanging a well-mitigated attack (CSRF) for a catastrophic one (token theft via XSS) in exchange for slightly simpler implementation.

### SameSite: a significant improvement, but not a complete defense

The `SameSite` cookie attribute was introduced to directly address CSRF. It has three values:

- `SameSite=Strict`: the cookie is only sent if the request originates from the same site as the cookie domain. Never sent cross-site.
- `SameSite=Lax`: the cookie is sent on top-level navigations (like clicking a link) but not on cross-origin sub-resource loads or form POSTs. This is the browser default in most modern browsers when `SameSite` is not specified.
- `SameSite=None`: the cookie is sent cross-site, but requires `Secure`.

`SameSite=Strict` or `SameSite=Lax` on a session cookie substantially reduce CSRF risk. For many apps, they're enough. But there are important caveats:

- `SameSite=Lax` still allows cookies on cross-site `GET` navigations. If your app performs state-changing operations via `GET` (which it shouldn't, but legacy code sometimes does), `Lax` is insufficient.
- `SameSite` is a browser-enforced defense. Older browsers without `SameSite` support (still a real-world concern in enterprise environments) fall back to sending cookies freely.
- If your auth flow involves cross-site redirects (common in OAuth2 flows, which we'll examine in Rung 6), `SameSite=Strict` breaks those flows. Many real apps need `Lax` or more careful cookie management.

`SameSite` alone is not a complete CSRF defense for all apps. Anti-CSRF tokens remain a robust complement, particularly for apps that need broad browser compatibility or have complex cross-origin flows.

### Defense in depth

The right posture is not to pick one storage mechanism and assume you're safe — it's to layer multiple defenses so that no single failure is catastrophic.

For a cookie-based auth flow:
- Mark cookies `HttpOnly` to remove JavaScript access.
- Mark cookies `Secure` so they only travel over TLS.
- Set `SameSite=Lax` (or `Strict` if your flow allows it) to reduce cross-site sending.
- Implement an anti-CSRF token for state-changing requests.
- Deploy a meaningful Content Security Policy (CSP) to reduce the XSS attack surface.
- Apply output encoding rigorously throughout your templating to prevent injection.

For a `localStorage`-based flow (if you must use it — and sometimes you must, for example in native-like SPAs with complex cross-origin API needs):
- Deploy the strongest CSP you can maintain. This won't prevent XSS entirely but limits what injected scripts can do.
- Keep token lifetimes short, so a stolen token degrades quickly.
- Use refresh token rotation so that a stolen refresh token can be detected and revoked.
- Accept that the XSS risk is elevated and harden your app's injection surface accordingly.

The real professional skill here is not memorizing "cookies good, `localStorage` bad" — it's being able to sit with a specific app, identify its threat model, and name the tradeoff you're making.

### The spectrum: not a binary

Apps exist on a spectrum of XSS exposure and CSRF exposure. An app that:
- Renders mostly static HTML with no user-generated content has lower XSS risk.
- Has no state-changing cross-origin flows has lower CSRF risk.
- Serves many users who submit and view content has high XSS risk.
- Supports third-party embeds, OAuth flows, or cross-domain features has complex CSRF considerations.

A very tight, server-rendered app with no user content and HttpOnly cookies plus `SameSite=Strict` can have a genuinely strong security posture with minimal complexity. A complex SPA that renders user markdown, embeds third-party widgets, and talks to cross-origin APIs faces a very different surface and needs a more layered approach.

The answer to "which storage should I use?" is always: "tell me more about your app."

---

## The workflow (copy this)

Use this process whenever you're evaluating or revisiting your app's token storage strategy.

1. **Name what you're storing and where.** List every credential or token your app holds in the browser: session cookies, access tokens, refresh tokens, CSRF tokens. For each, note its current storage location (cookie with which attributes, `localStorage`, `sessionStorage`, in-memory JS variable).

2. **Assess your XSS surface.** Does your app render user-supplied content? Do you use a templating engine — and is auto-escaping on? Do you import third-party scripts? Are any scripts loaded over HTTP (mixed content)? Do you have a CSP? Rate your XSS surface: low, medium, high.

3. **Assess your CSRF surface.** Do you have state-changing endpoints? Are they reachable via `GET`? Do your auth cookies carry `SameSite`? Do you have an anti-CSRF token in place and validated server-side? Do you have cross-origin flows (OAuth redirects, embedded iframes, third-party POSTs)?

4. **Map attack to storage.** For each storage location: if XSS fires, what credential is reachable? If CSRF fires, what credential is auto-attached? What is the worst-case outcome in each scenario?

5. **Name the mitigations you have.** For cookies: HttpOnly ✓/✗, Secure ✓/✗, SameSite value, anti-CSRF token ✓/✗. For localStorage: CSP header ✓/✗, output encoding enforced ✓/✗, token TTL.

6. **Name the mitigations you're missing.** Be honest. Missing `HttpOnly` on a cookie storing a token is a critical gap. Missing an anti-CSRF token on a cookie-based app with state-changing POSTs is a critical gap. Missing CSP on a `localStorage`-based app is a significant gap.

7. **State your default recommendation and its one flip condition.** Something like: "We use HttpOnly session cookies with SameSite=Lax and a synchronizer CSRF token on all POSTs. We would reconsider this default if we needed to support cross-origin API consumers that can't share our cookie domain."

8. **Document it.** The artifact below is your deliverable.

---

## Produce the artifact

Copy this template and fill in the cells for your specific app. The blank cells are prompts — fill them before merging any auth-related PR.

```
# Token Storage Threat Model — [App Name]
# Date: [YYYY-MM-DD]  Author: [name]

## Storage Option A: Token in HttpOnly Cookie

| Dimension             | Assessment                                                   |
|-----------------------|--------------------------------------------------------------|
| XSS can read token?   | No — HttpOnly blocks JS access                               |
| XSS can abuse token?  | Yes — XSS can still trigger authenticated requests via fetch |
| CSRF can use token?   | Yes — browser auto-attaches cookie cross-site (if unmitigated)|
| Required mitigations  | SameSite=[Strict|Lax], anti-CSRF token on state-changing requests, Secure attribute |
| Failure if missing    | CSRF = attacker causes authenticated requests; if SameSite alone and old browser, still vulnerable |
| Our SameSite setting  | [value — and why]                                            |
| Our CSRF defense      | [synchronizer token | double-submit cookie | none — explain] |
| XSS reach if it fires | Can trigger API calls; cannot steal the cookie itself        |

## Storage Option B: Token in localStorage

| Dimension             | Assessment                                                   |
|-----------------------|--------------------------------------------------------------|
| XSS can read token?   | YES — localStorage is fully accessible to any JS in origin  |
| XSS can steal token?  | YES — exfiltration to external server, token used elsewhere  |
| CSRF can use token?   | No — localStorage is not auto-attached to requests           |
| Required mitigations  | Strong CSP, rigorous output encoding, short token TTL, refresh rotation |
| Failure if missing    | XSS = complete, persistent, out-of-band credential theft    |
| Our CSP policy        | [header value — or "none, not deployed"]                    |
| Token TTL             | [value — access token lifetime]                             |
| XSS reach if it fires | CRITICAL — full token exfiltration, persistent impersonation |

## Our App's Surface

| Factor                         | Rating / Detail                   |
|--------------------------------|-----------------------------------|
| User-generated content?        | [yes/no/type]                     |
| Third-party scripts?           | [list or none]                    |
| CSP deployed?                  | [yes/no/policy]                   |
| Cross-origin auth flows?       | [yes/no — e.g., OAuth redirects]  |
| State-changing GET endpoints?  | [yes/no]                          |
| XSS surface rating             | [low / medium / high]             |
| CSRF surface rating            | [low / medium / high]             |

## Decision

**Default choice:** [HttpOnly cookie | localStorage] — because [one sentence on which
attack we are better equipped to mitigate given our surface].

**Condition that would change this:** [one sentence — e.g., "If we add a cross-origin
native-app API consumer that cannot share our cookie domain, we would move to short-lived
access tokens in memory with refresh tokens in HttpOnly cookies."]

**Mitigations in place today:**
- [ ] Cookies marked HttpOnly
- [ ] Cookies marked Secure
- [ ] SameSite set to [value]
- [ ] Anti-CSRF token implemented and validated server-side
- [ ] CSP header deployed
- [ ] Output encoding enforced in all templates
- [ ] Token TTL reviewed and set appropriately
```

---

## Pitfalls

**Pitfall 1: "We use cookies, so we're safe from XSS."**
The tell: your app has `HttpOnly` on the session cookie, but you also store a separate access token or user object in `localStorage` — "just for convenience." That token is fully accessible to XSS. Marking one thing `HttpOnly` doesn't protect everything else.
Fix: audit every piece of auth-adjacent data in client storage. `localStorage`, `sessionStorage`, non-HttpOnly cookies — all of it. If XSS fires, the attacker walks through the whole house, not just the room you locked.

**Pitfall 2: "We use localStorage, so we're safe from CSRF."**
The tell: the team chose `localStorage` to avoid the "complexity of CSRF tokens" and now treats CSRF as a solved problem. Meanwhile, XSS risk receives minimal attention — no CSP, liberal use of `innerHTML`, third-party scripts loaded without integrity checks.
Fix: recognize that CSRF immunity in `localStorage` is a narrow tradeoff. You've traded a well-understood mitigatable attack for a catastrophic unmitigatable one. Double down on XSS defenses: CSP, output encoding, no dynamic HTML construction from user data, subresource integrity on third-party scripts.

**Pitfall 3: "The JWT is signed, so it's safe in localStorage."**
The tell: someone explains that the JWT "can't be tampered with because it's signed," as justification for localStorage storage. This confuses integrity (the token hasn't been modified) with confidentiality and bearer semantics (anyone who holds the token can use it).
Fix: understand the bearer token model. The signature proves the server issued the token with those claims. It does not prove that the current sender is the original recipient. A stolen JWT is still a fully valid JWT. XSS token theft from localStorage is not mitigated by signing.

**Pitfall 4: "SameSite alone is enough CSRF protection."**
The tell: the team deployed `SameSite=Lax` and removed all anti-CSRF token logic. No fallback for older browsers. OAuth callback URLs are GET requests that set state. Cross-site embedding is used.
Fix: treat `SameSite` as a valuable defense-in-depth layer, not a complete CSRF solution. Keep anti-CSRF tokens for any app that needs to support broad browser compatibility or has complex cross-origin flows. Lax still allows cross-site GET navigation, which matters if you have state-changing GETs.

**Pitfall 5: "Our CSRF token is in the form — it's validated."**
The tell: a CSRF token is generated per-session and embedded in every form as a hidden field. However, the server-side validation code was never actually wired up — it checks for the field's presence but not its value. Or the token is the same across all sessions.
Fix: test CSRF protection explicitly. Make a cross-origin request without the CSRF token and verify the server rejects it with a 403. Make a request with a wrong CSRF token value and verify rejection. A CSRF token that isn't actually validated server-side is decorative.

**Pitfall 6: "CSP will protect us from XSS."**
The tell: the team deployed CSP as the primary XSS control and made the `localStorage`-storage choice more casually as a result.
Fix: CSP is a meaningful defense-in-depth measure. It reduces the channels through which XSS can exfiltrate data and can block many injection attacks outright. But CSP is complex to configure correctly — a single `unsafe-inline` or `unsafe-eval` exception can undermine significant portions of the policy. Output encoding at the rendering layer is a more fundamental defense. Treat CSP as a second line, not a first.

---

## Terms used

- **XSS (Cross-site scripting):** An attack where attacker-controlled JavaScript executes within a victim's browser origin, granting access to everything that origin's scripts can reach — including `localStorage`, non-HttpOnly cookies, and the ability to make authenticated requests.

- **CSRF (Cross-site request forgery):** An attack where a malicious page causes a victim's browser to make a state-changing request to another site, riding the victim's automatically-attached credentials (cookies). The attacker never reads the credentials; they only cause them to be used.

- **Origin:** The combination of protocol, hostname, and port that defines a browser security boundary (e.g., `https://app.example.com:443`). Same-origin policy restricts cross-origin reads; CSRF exploits the fact that cross-origin writes (requests) are permitted.

- **Bearer token:** A credential that grants access to whoever presents it, without proving that the presenter is the intended recipient. JWTs used as auth tokens are bearer tokens. Possession equals access.

- **SameSite:** A cookie attribute controlling whether the browser sends the cookie on cross-site requests. `Strict` blocks all cross-site sending; `Lax` allows cross-site top-level navigations; `None` allows all cross-site sending (requires `Secure`).

- **CSRF token (synchronizer token / double-submit cookie):** A secret value tied to a user's session and embedded in requests, which the server validates. Because a cross-origin attacker cannot read your origin's cookies or DOM, they cannot forge a request that includes a valid CSRF token.

- **Content Security Policy (CSP):** An HTTP response header (or `<meta>` tag) that tells the browser which sources of scripts, styles, and other resources are legitimate. A strong CSP can block injected scripts from loading or making outbound requests, limiting XSS damage.

- **localStorage:** A browser-provided key-value store accessible to all JavaScript running in the same origin, with no expiry. Persistent across browser sessions. Not sent automatically with HTTP requests. Fully accessible to XSS.

- **Defense in depth:** A security strategy that layers multiple independent mitigations so that failure of one layer does not immediately lead to compromise. No single control is relied upon to be perfect.

- **Exfiltration:** The act of sending stolen data (like a token) out of the victim's browser to an attacker-controlled server. Typically done via forged image URLs, `fetch` calls, or WebSocket connections from injected JavaScript.

- **Threat model:** A structured analysis of who might attack a system, what they want, and how they could get it. In the context of token storage, it means asking: given my app's XSS and CSRF surface, which attack vector is most likely to succeed and most damaging?

---

## Going deeper

**Read:**
- OWASP XSS Prevention Cheat Sheet — the canonical reference for output encoding rules per context (HTML body, attribute, JavaScript, CSS, URL). Read the "why" behind each rule, not just the rules.
- OWASP CSRF Prevention Cheat Sheet — covers synchronizer token, double-submit cookie, SameSite, and the tradeoffs between them in detail.
- MDN's documentation on the `Set-Cookie` response header — work through every attribute (`HttpOnly`, `Secure`, `SameSite`, `Path`, `Domain`, `Max-Age`) and understand what each actually does.

**Practice:**
- Take an existing toy app (or build a trivial login form) and do a threat model pass using the workflow above. Fill in the artifact table for real. The exercise of writing down "CSRF surface: medium — we have state-changing POSTs and no SameSite yet" forces clarity that abstract reading doesn't.
- Set up a minimal CSP header on a local project and observe how the browser console reports violations. See how quickly `unsafe-inline` becomes tempting — and why resisting it matters.
- If you have access to browser developer tools, observe cookie attributes on a real login flow. Note which cookies carry `HttpOnly` and `SameSite`, and which don't. Guess what each cookie is for and whether it should be more restricted.

**Bridge to Rung 4:**
Rung 3 ends with a question that practitioners hit immediately: if `localStorage` is dangerous and HttpOnly cookies carry CSRF risk, why do so many tutorials recommend "store your JWT in localStorage"? The answer partly lies in a misunderstanding of what a JWT actually is and what its signature does and doesn't guarantee.

Rung 4 answers this directly. You'll decode a JWT's three parts — header, payload, signature — understand that it's signed but not encrypted (so anyone who reads it can see the claims), and learn how to verify one correctly. You'll also encounter two famous JWT vulnerabilities — `alg:none` and algorithm confusion — that arise specifically because developers assume "signed" means "secure" without understanding the verification algorithm. After Rung 4, you'll be equipped to make a fully informed decision about JWTs: not just where to store them, but whether the properties they provide match what your app actually needs.
