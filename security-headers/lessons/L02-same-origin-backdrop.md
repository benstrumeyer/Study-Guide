# Lesson 2 — The Same-Origin Backdrop: The Wall Every Header Tightens or Opens

> **Every security header is a decision about one wall**: either you are reinforcing it, punching a deliberate hole in it, or deciding what is allowed to pass through it.

**Tier:** Beginner  ·  **Lesson handle:** Five URL-pair origin comparisons plus a cross-origin partner map for one real app

---

## Intuition

Picture a large apartment building. Each tenant has a locked unit. The building has a rule baked into its foundation: nobody enters another tenant's apartment without a key, and nobody reads another tenant's mail unless it was addressed to them. Tenants cannot see through each other's walls. They cannot reach across the hallway and open a neighbour's door. This is simply how the building works — it is not a feature you enable. It is the default.

Now picture what happens when a tenant wants to let something in or out. They hand a key to a trusted visitor. They leave a note at the front desk saying "please allow deliveries from this courier." They post a slot in their door for mail from a specific sender. Every one of those decisions is an *exception* to the locked-building rule. And every exception must be made deliberately, documented, and as narrow as possible, because the whole security model of the building depends on the default being locked.

Your browser is that building. Each website you have open lives in its own apartment. The browser's same-origin policy is the default lock on every door. When you visit your bank in one tab and some random blog in another, the blog cannot reach into the bank's tab, read its DOM, intercept its responses, or send requests that ride the bank's session cookie. The lock holds.

Security response headers are how you make deliberate exceptions — or how you add extra bolts to a door that is already locked. Some headers say "my lock is the default; here is an extra deadbolt" (Content-Security-Policy, X-Frame-Options). Some say "I am handing a specific key to a specific visitor" (CORS headers). Some govern *what crosses the threshold* even when a visitor has a key (SameSite cookies). None of them make sense unless you first understand the lock that already exists.

This lesson builds that understanding. Once you can see the same-origin wall clearly — exactly where it sits, exactly what it blocks — every subsequent header in this guide will be immediately obvious: it either hardens the wall or deliberately relaxes it for a justified reason.

---

## What's actually happening

### Origin is a triple, not just a domain

The word "origin" has a precise meaning in browser security, and it is narrower than most people assume. An origin is the combination of exactly three things:

1. **Scheme** — the protocol: `http` or `https`
2. **Host** — the exact domain name: `example.com`, not just `example`
3. **Port** — the network port: `443` for HTTPS, `80` for HTTP, or an explicit number like `3000`

Two URLs share an origin if and only if all three components match. Not two of three. All three.

This has immediate consequences that trip people up:

- `http://example.com` and `https://example.com` are **different origins** because the scheme differs.
- `https://example.com` and `https://www.example.com` are **different origins** because the host differs.
- `https://example.com` and `https://example.com:8443` are **different origins** because the port differs.
- `https://example.com/page` and `https://example.com/other-page` are the **same origin** because only the path differs. The path is not part of the origin.
- `https://api.example.com` and `https://example.com` are **different origins** because the host differs. A subdomain is not an exception.

The port rule has a subtlety: `https://example.com` and `https://example.com:443` are actually the same origin, because port 443 is the implied default for HTTPS. The browser normalises it. But `http://example.com` (implied port 80) and `http://example.com:80` are also the same, while `http://example.com:8080` is different. The important thing is that any *non-default* port creates a distinct origin.

Write this down and remember it. The origin triple is the single most important concept in browser security.

```mermaid
flowchart TD
    A["Compare URL A and URL B"] --> B{"Scheme matches?<br/>(http vs https)"}
    B -- No --> X["Different origins"]
    B -- Yes --> C{"Host matches exactly?<br/>(no subdomain slack)"}
    C -- No --> X
    C -- Yes --> D{"Port matches?<br/>(default port implied)"}
    D -- No --> X
    D -- Yes --> Y["Same origin"]
```

*All three axes have to agree, one mismatch and the pair is cross-origin regardless of the path.*

### The same-origin policy: what it actually blocks

The same-origin policy (SOP) is a rule the browser enforces on JavaScript. It says: script running on origin A cannot freely read responses from requests to origin B.

Notice two important qualifications in that sentence. First, "JavaScript" — the SOP governs script access to responses. It does not govern all network traffic. Second, "freely read" — the browser may still *send* a request and *receive* a response; what it blocks is the script's ability to *inspect* that response.

Here is the canonical example of what the SOP prevents. You are logged into your webmail at `https://mail.example.com`. You navigate to a different tab and visit `https://evil-site.com`. The attacker's page runs JavaScript. That JavaScript tries to use `fetch("https://mail.example.com/api/messages")`. Your browser *does* send that request (because your mail cookies ride along), and the mail server *does* return your inbox. But the attacker's script on `https://evil-site.com` cannot read the response. The browser intercepts it. The SOP says: you are on `evil-site.com`; this response came from `mail.example.com`; those are different origins; you do not get to read it.

```mermaid
sequenceDiagram
    participant Script as evil-site.com JS
    participant Browser
    participant Mail as mail.example.com

    Script->>Browser: fetch("https://mail.example.com/api/messages")
    Browser->>Mail: GET /api/messages (with mail session cookie)
    Mail-->>Browser: 200 OK, inbox contents
    Browser-->>Browser: Compare response origin to script origin, mismatch
    Browser--xScript: Response withheld, SOP blocks the read
```

*The request is sent and answered, the cookie rides along either way, only the read is blocked.*

Without this policy, every malicious page you visited could silently read your email, your banking balance, your private messages — anything hosted at any origin where your browser has an active session.

This is worth sitting with for a moment, because it reveals something important: **the SOP is already doing enormous work for you, before any header is set.** The reason your bank account is not trivially raided every time you visit a suspicious page is not because of a clever header you configured. It is because of a policy that has been built into browsers for decades.

### What the SOP does not block

Understanding the limits of the SOP is as important as understanding what it stops.

**The SOP does not prevent sending cross-origin requests.** A page on `evil.com` can cause your browser to make a GET or POST to `bank.com`. The bank will process that request, and it will arrive with your session cookie. What the SOP prevents is the attacker *reading the response*. This is why CSRF attacks (which we will cover in Rung 6) are still possible despite the SOP: the attacker does not need to read the response; they just need the side effect of the request (a fund transfer, a settings change, a password reset) to happen.

**The SOP does not apply to server-to-server communication.** If an attacker runs a backend that talks to your API, there is no browser, no SOP, no origin concept at all. The SOP is purely a browser-enforced constraint on JavaScript running inside a browser tab. A `curl` command, a Python script, a mobile app — none of these are affected by SOP. This is a common confusion worth addressing now, because it will come up repeatedly in later lessons.

**The SOP does not apply to simple navigations or form submissions.** If you click a link, the browser navigates to the new origin and loads it fresh. The SOP governs read access, not navigation. Similarly, a form POST to a cross-origin URL is *sent*, but the attacker's page cannot read what comes back — which is why classic CSRF exploits the sending, not the reading.

**The SOP does not apply to embedding.** Images, scripts, stylesheets, iframes — these can be loaded from cross-origin sources as a matter of how the web has always worked. A page on `example.com` can embed an image from `cdn.example.net`. What it cannot do is read the *pixel data* of that image programmatically, because that would cross origins. The embedding happens; the reading is blocked.

### The opaque response: the middle ground

The SOP creates a spectrum, not a binary on/off switch. At one end you have fully same-origin reads (script can read everything). At the other end you have fully blocked cross-origin reads (no response content is accessible). But there is a middle state worth knowing: the **opaque response**.

When a page makes a cross-origin fetch without CORS headers, the browser may still complete the request and store the response — it just will not expose the contents to the page's JavaScript. The script receives a response object with a type of `"opaque"`, a status of `0`, and empty headers and body. The response arrived; the script just cannot see inside it.

Opaque responses matter primarily in the context of service workers and `fetch()` with `mode: 'no-cors'`. For now, the key insight is: the SOP does not always hard-stop a request. Sometimes it lets the request complete but withholds the payload from the requesting script. This is still protective — the attacker cannot read your webmail — but it means the request *did reach the server*, and any side effects (state changes, logging) did occur.

### Sorting headers by their relationship to the wall

Now that you understand the wall, you can see every security header in this guide for what it is. There are three relationships:

**Headers that tighten the wall** add restrictions on top of what the SOP already provides. `Content-Security-Policy` with `frame-ancestors` says: not only does the browser default to isolating origins, but specifically this page may not be embedded in a frame at all — or only by a specific set of origins. `X-Frame-Options` does the same thing with less flexibility. These headers are adding extra locks. Without them, the SOP does not prevent framing (since embedding is allowed by default). So these headers extend the model.

**Headers that deliberately relax the wall** grant specific exceptions to the SOP. The `Access-Control-Allow-Origin` CORS header is the canonical example. It says: I am a server on origin B, and I am explicitly granting origin A permission to read my responses. Without this header, the SOP would block the read. With it, the browser steps aside. The server has handed a key to a specific visitor.

**Headers that govern what crosses the wall even when a request is permitted** do not change whether a request can be sent or a response can be read, but they control what credentials or context travel along. `SameSite` on a cookie says: even when the browser would ordinarily send this cookie on a cross-site request, do not. The cookie does not cross the wall without explicit permission. This does not change origin matching; it changes what rides along when origins interact.

Understanding which category a header falls into tells you immediately what attack it is preventing and what it costs to enable it.

```mermaid
flowchart TD
    A["What does this header do to the wall?"] --> B{"Does it grant a<br/>cross-origin read that<br/>the SOP would otherwise block?"}
    B -- Yes --> R["Relaxes the wall<br/>(e.g. Access-Control-Allow-Origin)"]
    B -- No --> C{"Does it add a restriction<br/>the SOP does not already provide?<br/>(e.g. framing)"}
    C -- Yes --> T["Tightens the wall<br/>(e.g. frame-ancestors, X-Frame-Options)"]
    C -- No --> D{"Does it control what<br/>credentials ride along<br/>on a permitted request?"}
    D -- Yes --> G["Governs transit<br/>(e.g. SameSite cookies)"]
```

*Same three questions every time: does it open a read, add a restriction, or just decide what travels with the request.*

### The shared threat model

Every attack that security headers defend against starts from the same premise: **the attacker controls a page that runs in the victim's browser, alongside the victim's existing sessions.**

The victim is logged into your app. They also visit a page the attacker controls. That page can do things:

- It can make network requests. Those requests will carry the victim's cookies to your origin.
- It can embed your pages in iframes. The victim's browser will render your real page, but the attacker's page is wrapped around it.
- It can run JavaScript. That JavaScript can try to read cross-origin responses, though the SOP will stop most of this.
- It can try to get the victim to interact with hidden UI elements that are actually your site's UI, using their own session.

The question every security header answers is: given that the attacker has a page running in the victim's browser, what can the attacker's origin *make the victim's browser do* to your origin? The SOP already answers a lot of this. The headers you configure answer the rest.

---

## The workflow (copy this)

This is the workflow you will run whenever you encounter an origin-related question — when you are debugging a CORS error, evaluating a framing risk, or mapping out what headers your app needs.

**Step 1: Identify the two origins involved.**

For every cross-origin interaction you are evaluating, write down both origins in full: scheme, host, port. Do not shorthand it. Write `https://app.example.com:443` and `https://api.example.com:443`. The act of writing them out forces you to see whether they actually differ, and on which axis.

**Step 2: Compare them on all three axes.**

Does the scheme differ? Does the host differ? Does the port differ? If any axis differs, the origins are different, and the SOP applies. Label the pair as same-origin or cross-origin.

**Step 3: Determine what the browser does by default.**

For cross-origin pairs: what does the SOP allow by default? Embedding is generally allowed (images, scripts, iframes). JavaScript reading of responses is blocked. Sending requests is allowed; reading their responses is blocked.

**Step 4: Determine what the app actually needs.**

Does your frontend JavaScript need to read responses from the API origin? That requires CORS headers. Does your page need to be embeddable by a partner site? That requires deliberately relaxing frame controls. Do your session cookies need to ride along on cross-site navigations? That is a SameSite decision.

**Step 5: Map all legitimate cross-origin partners.**

For a real app, list every origin your pages legitimately need to communicate with: the API backend (if on a different subdomain or domain), the CDN for static assets, the authentication domain (if using an external IdP or auth service), any third-party analytics or telemetry endpoints, any embedded iframes (payment widgets, maps). This list is your cross-origin partner map. It is also the exact list of origins you will eventually need to configure CORS allow-lists and CSP source lists for.

**Step 6: Identify what each header decision is — tighten, relax, or govern transit.**

For each origin pair on your map, decide: is the interaction you are enabling a relaxation of the SOP? If so, it needs a CORS header, and that relaxation should be as narrow as possible. Is it an embedded resource? Does it need framing controls? Map each legitimate need to the appropriate header category.

---

## Produce the artifact

The lesson artifact is two tables: an origin-comparison table and a cross-origin partner map. Here is a template you can fill in for any app.

```markdown
## Origin Comparison Table

| URL A                          | URL B                          | Same origin? | Reason                            |
|-------------------------------|-------------------------------|--------------|-----------------------------------|
| https://app.example.com       | http://app.example.com        | NO           | Scheme differs (https vs http)    |
| https://app.example.com       | https://api.example.com       | NO           | Host differs (app vs api subdomain) |
| https://app.example.com       | https://app.example.com:8443  | NO           | Port differs (443 vs 8443)        |
| https://app.example.com/page  | https://app.example.com/other | YES          | Scheme, host, port all match      |
| https://app.example.com       | https://example.com           | NO           | Host differs (subdomain vs apex)  |

## Cross-Origin Partner Map

| Partner Origin                     | What my app needs from it          | Interaction type       | Header category needed |
|-----------------------------------|-------------------------------------|------------------------|------------------------|
| https://api.example.com           | JSON responses from REST API        | JS fetch with read     | CORS relaxation        |
| https://cdn.example.net           | Images and JS bundles               | Embedded resources     | SRI + CSP source allow |
| https://auth.example.com          | Session redirect after login        | Top-level navigation   | SameSite cookie policy |
| https://maps.partner.com          | Embedded map widget in iframe       | Framing                | frame-ancestors allow  |
| https://analytics.third-party.com | Pixel / telemetry beacon            | img/fetch no-read      | CSP connect-src        |
```

Fill this in for your actual app. The second table — the partner map — is what you will hand to a security reviewer or use to justify every CORS allow-list, every CSP source entry, and every framing exception. Any cross-origin interaction that does not appear on this map is a candidate for being blocked outright.

---

## Pitfalls

**Pitfall 1: Treating subdomains as same-origin**

The tell: A developer says "it's fine, they're on the same domain" when `app.example.com` is trying to read responses from `api.example.com` with no CORS headers. The browser throws a CORS error. The developer is confused.

Fix: Internalize that `app.example.com` and `api.example.com` are different origins. The host component of the origin is the full hostname, not the registrable domain. A subdomain creates a new origin. Once you know this, the CORS error makes sense: the browser is protecting the API's responses from being read by the app without explicit permission — and if they are the same product, you simply add CORS headers to grant that permission explicitly.

**Pitfall 2: Forgetting that http and https are different origins**

The tell: A staging environment uses `http://` but production uses `https://`. CORS headers on the API are configured for the production origin. Everything works on prod but all fetch calls fail on staging, because the staging origin does not match.

Fix: Any time you manage an allow-list of permitted origins (for CORS, for frame-ancestors), include both the HTTP and HTTPS variant if your environments actually use both — or better, eliminate HTTP entirely and make HTTPS the only option. The protocol upgrade itself (from HTTP to HTTPS) is one of the first things covered in Rung 3.

**Pitfall 3: Confusing "site" with "origin"**

The tell: A developer reads about SameSite cookies and assumes that because two URLs are "same-site" (sharing a registrable domain like `example.com`) they are also same-origin. They conclude SameSite=Strict will behave the same as same-origin restrictions. They are surprised when cookies are withheld in cases they did not expect.

Fix: Site and origin are different concepts. "Site" is a broader grouping — roughly the registrable domain, ignoring subdomains and scheme. "Origin" is the full scheme+host+port triple. `https://app.example.com` and `https://api.example.com` are the same site (both under `example.com`) but different origins. The SameSite attribute governs cookie behavior using the site definition, while the SOP uses origin. They can produce different results for the same URL pair. Know which concept a header is using before reasoning about its behavior.

**Pitfall 4: Assuming a CORS error means the server is broken**

The tell: A fetch call returns a CORS error in the browser console. The developer opens Postman, tries the same request, it succeeds. They conclude "the API is working; there must be a browser bug." They spend an hour looking for a browser issue.

Fix: A CORS error in the browser is not the server failing to respond. It is the browser refusing to give the JavaScript access to the response. The server responded — Postman can see this because Postman has no SOP. The CORS error is the browser saying "this response arrived from a different origin, and the server did not send the right headers to permit cross-origin reading." The fix is on the server: add the appropriate `Access-Control-Allow-Origin` header. The browser is working exactly as designed.

**Pitfall 5: Thinking the SOP protects your API from non-browser clients**

The tell: A developer argues that their API does not need authentication or rate limiting because "the SOP prevents cross-origin requests." They believe the browser's origin enforcement is a server-side security control.

Fix: The SOP is a browser-enforced policy. It protects users inside browsers. It does nothing for a server receiving requests from a script, a mobile app, a `curl` command, a compromised browser extension, or a backend service. Any client that is not a standard browser with SOP enforcement is completely unaffected. An API that relies on SOP for its security is an API with no security. Authentication, authorization, and rate limiting must live on the server, independent of any browser policy.

**Pitfall 6: Treating origin comparison as a domain-matching problem**

The tell: A developer writes an origin allow-list check that does a string contains or suffix match — something like "if the incoming origin ends with `.example.com`, allow it." This seems to cover all subdomains.

Fix: Origin matching must be exact. A suffix check like `.example.com` would also allow `evil.example.com` if an attacker were able to get a subdomain (through a subdomain takeover, for example), and it would allow `notexample.com` if the pattern were written carelessly. CORS allow-lists should be exact string matches against a known list of explicitly approved origins. When you get to Rung 5, you will see that imprecise origin matching is one of the most common CORS misconfigurations that leads to real data exfiltration.

---

## Terms used

- **Origin** — The triple of scheme, host, and port. Two URLs share an origin only if all three components match exactly.

- **Same-origin policy** — The browser's built-in rule that JavaScript running on one origin cannot freely read responses from another origin. The foundational wall that most security headers either reinforce or deliberately open.

- **Scheme** — The protocol part of a URL: `http` or `https`. One of the three components of an origin. Changing scheme changes origin.

- **Host** — The exact domain name in a URL, including any subdomain. One of the three components of an origin. Subdomains are distinct hosts and therefore distinct origins.

- **Port** — The network port in a URL. One of the three components of an origin. The default port for a given scheme (80 for HTTP, 443 for HTTPS) is treated as implicit; any other explicit port creates a distinct origin.

- **Site vs origin** — A "site" is a broader grouping than an origin, based roughly on the registrable domain and scheme. `https://app.example.com` and `https://api.example.com` are different origins but the same site. SameSite cookies use the site definition; the same-origin policy uses origin.

- **Cross-origin** — A request or resource access that spans two different origins — anything where scheme, host, or port differs between the requestor and the target.

- **Opaque response** — A cross-origin response the browser allows to be received but withholds from the requesting script. The script gets a response object with status 0 and empty body. The request completed; the content is hidden.

- **Browser-enforced** — A control that a cooperating modern browser applies on the page's behalf. It protects users inside standard browsers and has no effect on non-browser clients like curl, Postman, or backend services.

- **CORS (Cross-Origin Resource Sharing)** — The mechanism by which a server deliberately grants specific other origins the right to read its responses, relaxing the same-origin policy for that interaction. Implemented via `Access-Control-Allow-Origin` and related response headers.

- **frame-ancestors** — A CSP directive specifying which origins are permitted to embed the current page in an iframe. A tightening control, adding restrictions on top of the default browser behavior.

- **X-Frame-Options** — An older response header controlling whether a page may be embedded in a frame. Less flexible than `frame-ancestors` but widely supported. A tightening control.

- **SameSite** — A cookie attribute governing whether the cookie is sent on cross-site requests. One of the controls governing what crosses the wall when origins interact.

---

## Going deeper

**Read:** The WHATWG URL spec defines the origin concept formally. The MDN article on the same-origin policy is the most practical reference for how browsers apply it.

**Practice:** Open your browser's developer tools on any web app you work on. In the Network tab, find a cross-origin request (look for requests going to a different domain than the page). Examine the request headers — you will see an `Origin` header the browser attached automatically. Examine the response headers — note whether `Access-Control-Allow-Origin` is present. Now trace through the workflow above: write out both origins in full, compare them on all three axes, and classify the interaction. Do this for five request/response pairs.

**Practice:** Pick any app you are building or have access to. List every distinct origin it communicates with. Classify each one as: same-origin (no CORS needed), cross-origin with CORS needed, embedded resource, or framed page. This is your cross-origin partner map — the artifact for this lesson.

**Bridge to Rung 3:** Everything in this lesson assumes the browser's origin enforcement is meaningful. But there is a scenario in which the SOP's wall is hollow: if the attacker can intercept the network and strip HTTPS down to HTTP, they can rewrite responses and inject script — at which point no browser-side policy protects the victim. The SOP's wall stands only when the scheme is `https` and the connection is genuinely encrypted and authenticated. This is why the very next rung — HSTS and the HTTPS floor — is not optional infrastructure; it is the foundation the SOP itself depends on. A correctly computed origin triple requires a trustworthy scheme. If HTTP is allowed at all, that trustworthiness is in question.
