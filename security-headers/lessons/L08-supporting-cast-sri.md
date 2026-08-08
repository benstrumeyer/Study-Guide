# Rung 8 — The Supporting Cast and Subresource Integrity: The Headers Behind the Headlines

> **Every attack needs a supporting scene**: the headers in this lesson quietly erase the stage directions the attacker depends on — information leaks, unused browser features, cross-origin memory access, MIME confusion, and unverified third-party code.

**Tier:** Advanced  ·  **Lesson handle:** A supporting-headers sheet for one real app (Referrer-Policy choice + rationale, Permissions-Policy disabling at least three features with justification, COOP/COEP/CORP applicability decision, nosniff rule) plus an SRI hash pinned to one third-party script tag with a written note on what it protects and one named limit.

---

## Intuition

Think about a heist film. The headline roles are obvious: the safecracker, the wheelman, the inside contact. But every successful heist also depends on a dozen smaller enabling conditions — the guard who steps away for coffee at exactly the right moment, the janitor who left a side door propped open, the front-desk phone call that buys thirty seconds of distraction. Take away any one of those supporting pieces and the heist either fails outright or gets dramatically harder.

The security headers you have covered so far — HSTS, frame-ancestors, CORS, SameSite, CSP — are the big roles. But attackers also depend on supporting conditions: the browser leaking your session's URL in a `Referer` header to a third-party analytics host. A browser feature like geolocation that an injected script can call even though your app never touches it. A cross-origin window that can probe your document's timing side-channels. A resource returned with the wrong content type that the browser kindly re-interprets as executable script. A third-party CDN file that ships one hash today and — after a supply-chain compromise — a different payload tomorrow without anyone noticing.

None of these is "the main attack." All of them are the supporting scene the attacker absolutely needs.

The headers in this lesson each remove one of those supporting scenes. Individually they are not glamorous. Collectively they make a large class of attacks either impossible or so conspicuous and fragile that an attacker cannot rely on them. And unlike cargo-culted headers from a copy-pasted gist, each one in this lesson can be justified by pointing to the exact scene it is erasing — which means you can explain it to a skeptical colleague, tune it to your app's actual surface, and know when it does not apply.

---

## What's actually happening

### Referrer-Policy — controlling the URL you hand to strangers

Every time a user clicks a link on your page, or your page loads a resource from a third party, the browser sends a `Referer` request header to the destination. (The original HTTP spec misspelled it; the misspelling is now permanent.) That header contains the URL of the page that initiated the request.

For a marketing landing page at `https://example.com/pricing`, the `Referer` value on an outbound click is probably harmless — the destination already knows you have a pricing page. But consider what happens when the URL is `https://app.example.com/reset-password?token=abc123`, or `https://app.example.com/admin/users`, or `https://app.example.com/search?q=confidential+project+name`. Every third-party analytics script, every CDN font request, every embedded image hosted elsewhere receives that full URL as a gift. Password reset tokens delivered in query strings are the canonical horror story, but internal path names, user IDs in URLs, and search terms are all genuinely sensitive in many applications.

`Referrer-Policy` is the knob that controls how much of the current URL the browser includes. The spectrum runs from `no-referrer` (send nothing, ever) through `strict-origin-when-cross-origin` (the current browser default — send the full URL within your own origin, but only the bare origin when crossing to a third party) to `unsafe-url` (always send the full URL, the worst option, the name is a clue).

```mermaid
flowchart LR
    A["no-referrer<br/>(send nothing, ever)"] --> B["strict-origin-when-cross-origin<br/>(browser default: full URL same-origin,<br/>bare origin cross-origin)"] --> C["unsafe-url<br/>(always send the full URL)"]
```

*Least leakage on the left, most on the right — the browser default sits in the middle, not at either end.*

For most applications the right choice is `strict-origin-when-cross-origin`, because it preserves useful analytics signals within your own domain while stripping query strings and paths from any cross-origin destination. Applications that handle particularly sensitive URLs — healthcare portals, financial tools, anything with tokens in query strings — should consider `no-referrer-when-downgrade` or `strict-origin`, which further limit what leaks. `no-referrer` is the maximally private option and is appropriate for highly sensitive applications that do not need cross-origin referral analytics at all.

The important point is that you should be choosing consciously, not inheriting whatever the browser defaults happen to be at the moment your users run their browser version.

### Permissions-Policy — switching off the features you never asked for

Modern browsers are extraordinarily capable. They can access the camera, the microphone, geolocation, accelerometers, the clipboard, full-screen mode, payment APIs, ambient light sensors, and a growing list of other hardware and platform features. Your app almost certainly does not need most of them. But if an attacker manages to inject script into your page — via a stored XSS, a supply-chain compromise, or a malicious third-party resource — those features are available to the injected code by default.

`Permissions-Policy` (formerly known as `Feature-Policy`) lets you declare, at the HTTP response level, exactly which features this document may use. A value of `camera=(), microphone=(), geolocation=()` tells the browser: no code running on this page — yours or injected — may request access to the camera, microphone, or location. Not even your own first-party script. If CSP is the rule about which code may run, Permissions-Policy is the rule about what even permitted code is allowed to do.

This is defense in depth operating at the browser capability layer. It does not prevent XSS. But it raises the cost of XSS dramatically: an attacker who injects script hoping to silently record audio will find that the browser refuses the `getUserMedia` call before it ever gets to a permission dialog, and that refusal is not something the injected script can override or hide.

The syntax uses a comma-separated list of feature directives. `()` means "allow nobody." `(self)` means "allow this origin only." `("https://widget.example.com")` means "allow this specific third-party origin." You should start by listing every feature your application demonstrably does use, granting only those and at the most restrictive scope, and denying everything else.

One practical discipline: go through your app's actual feature use. Does your app ever call `navigator.geolocation`? If not, deny it. Does it use `<input type="file">` but never the camera directly? Deny camera. Three or more denied features is a reasonable floor for any non-trivial web application.

### The COOP/COEP/CORP family — cross-origin isolation and its prerequisites

These three headers operate as a coordinated set. They are harder to reason about individually than the others in this lesson because they interact with each other and with browser internals. The conceptual thread running through all three is: which origins are allowed to see which things, and how tightly is your document's process isolated from cross-origin documents?

**Cross-Origin-Resource-Policy (CORP)** is the simplest of the three. It is a response header on a resource — an image, a script, a font, an API response — that declares which origins may embed or fetch it. `Cross-Origin-Resource-Policy: same-origin` says "only my own origin may load this resource." `Cross-Origin-Resource-Policy: same-site` broadens that slightly. `Cross-Origin-Resource-Policy: cross-origin` is the opt-in that says "anyone may load me." Without CORP, cross-origin resources are loadable by any page that knows the URL, which is how many information-leak attacks work: an attacker page embeds your API endpoint's response as an image tag, and even if it cannot read the pixel data it can infer from load-versus-error whether the user is logged in. CORP closes that at the resource level.

**Cross-Origin-Opener-Policy (COOP)** governs a different surface: whether your document shares a browsing-context group with pages that opened it or that it opens. Without COOP, a cross-origin page that does `window.open('https://your-app.com')` maintains a reference to your window object and can call methods on it, probe its properties, and in the presence of certain speculative-execution side-channels, potentially leak data. `Cross-Origin-Opener-Policy: same-origin` tells the browser to place your document in its own isolated browsing-context group, cutting that opener/openee connection for any cross-origin document. The tradeoff is that your own page can no longer directly use `postMessage`-driven window.opener patterns with cross-origin windows — those communication paths have to be redesigned.

**Cross-Origin-Embedder-Policy (COEP)** governs what your document may load. `Cross-Origin-Embedder-Policy: require-corp` means that every cross-origin subresource your page loads must have either an appropriate CORP header or a CORS response granting access. Without this, your page can freely embed cross-origin resources that never opted into being embedded, which is a precondition for certain side-channel attacks.

The combination of `COOP: same-origin` and `COEP: require-corp` achieves **cross-origin isolation**: a hardened browser state in which the document gets its own dedicated process, shared memory (`SharedArrayBuffer`) and high-resolution timers become available (they were disabled after Spectre), and cross-origin leakage through process-sharing is prevented. If your app uses performance-sensitive APIs or wants the most hardened possible isolation, this combination is the path.

The cost is real: deploying COEP means every embedded third-party resource — analytics scripts, embedded widgets, fonts from a CDN — must send the right CORP or CORS headers. You cannot unilaterally deploy COEP on a page that embeds a third-party chat widget unless that widget's CDN cooperates. This is why COOP/COEP are often deployed first on specific sensitive routes (the app itself) rather than globally.

For many applications the immediate action is: deploy `COOP: same-origin` on the authenticated application shell today (it protects against cross-origin window manipulation without requiring any third-party cooperation), and treat COEP as a goal-state requiring coordination with your third-party vendors.

### X-Content-Type-Options: nosniff — stopping MIME confusion

Browsers have a longstanding habit of trying to be helpful when a server returns a resource with an incorrect or missing `Content-Type`. If the declared type seems wrong, or is absent, the browser will inspect the first bytes of the file and guess what it actually is. This is called MIME sniffing, and it is the category of behavior that has bitten applications for decades.

The canonical attack: your application allows users to upload image files. The server stores them and serves them from a URL like `/uploads/avatar-12345.png`. An attacker uploads a file that begins with valid PNG header bytes but contains HTML and JavaScript in its body. The server sends `Content-Type: image/png` — correct per the stated filename. But older browsers, in certain circumstances, notice the HTML content and re-interpret the file as text/html, executing the embedded script in the context of your origin.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant S as Server
    participant B as Browser
    A->>S: Upload file, PNG header bytes + HTML/JS body
    S->>S: Store as avatar-12345.png
    Note over S: Serves with Content-Type, image/png
    B->>S: GET /uploads/avatar-12345.png
    S-->>B: 200, Content-Type image/png, body contains HTML/JS
    B->>B: Sniff first bytes, notice HTML content
    B->>B: Re-interpret as text/html, execute embedded script
    Note over B: Script now runs with your origin's authority
```

*Without `nosniff`, the browser's own helpfulness is the vulnerability.*

`X-Content-Type-Options: nosniff` is a single-value header with no configuration — either it is present (and has the value `nosniff`) or it is not. When present, the browser must trust the declared `Content-Type` and refuse to re-interpret it. The browser will also refuse to load a script resource if its `Content-Type` is not a JavaScript MIME type, and refuse to load a stylesheet if its type is not CSS.

This means the header has two preconditions to be useful: the server must actually send it, and the server must be sending correct `Content-Type` values for its responses. A server that sends `nosniff` but serves every resource as `application/octet-stream` has solved one problem by creating another — browsers will refuse to execute scripts served with that type. The discipline required is: serve every resource type with the correct content type, and then add `nosniff` to prevent the browser from second-guessing you.

For most modern stacks and browsers this attack class is largely historic — sniffing behavior has been narrowed significantly in current browser versions. But the header is cheap, its precondition (correct content types) is good practice regardless, and removing it from the deployment checklist on the grounds that "modern browsers don't do this" is confusing absence-of-current-exploit with absence-of-reason-for-the-control.

### Subresource Integrity — pinning what you cannot control

Every third-party script tag on your page represents an implicit trust decision: "I trust that host to serve exactly the code I intended, now and forever." For a major CDN hosting a popular library, that trust seems reasonable — right up until the CDN is compromised, the npm package is hijacked, or the library maintainer's account is taken over and a new version is silently pushed to the CDN path your script tag points at.

Supply-chain attacks of this exact shape have happened repeatedly and at scale. An attacker who controls what your CDN-hosted jQuery or analytics library returns controls arbitrary JavaScript executing in your users' sessions with your origin's full authority.

Subresource Integrity (SRI) is the mechanism that breaks this trust dependency. Instead of trusting the host implicitly, you declare the exact cryptographic hash of the file you expect, as an `integrity` attribute on the `<script>` or `<link>` tag. The browser fetches the resource, computes its hash, and compares it against your declaration. If they do not match — because the file was tampered with, replaced, or is a different version than you pinned — the browser refuses to execute it, just as if the request had failed entirely.

```mermaid
sequenceDiagram
    participant P as Your Page
    participant CDN as CDN
    participant Br as Browser
    P->>Br: script tag, src + integrity hash + crossorigin=anonymous
    Br->>CDN: GET library.min.js (CORS request)
    CDN-->>Br: 200, file bytes, Access-Control-Allow-Origin
    Br->>Br: Compute SHA-384 hash of received bytes
    alt hash matches integrity attribute
        Br->>Br: Execute script normally
    else hash does not match
        Br->>Br: Refuse to execute, treat as failed request
    end
```

*The comparison happens entirely in the browser — the CDN never knows whether it passed or failed.*

```html
<script
  src="https://cdn.example.com/library/v2.1.4/library.min.js"
  integrity="sha384-<base64-encoded-hash>"
  crossorigin="anonymous"
></script>
```

The hash is computed over the exact bytes of the file. You generate it once against the canonical file, embed it in your HTML, and from that point forward any deviation from those exact bytes triggers a rejection.

There are two important interactions and limits to understand clearly.

**SRI requires CORS for cross-origin resources.** The browser needs to be able to read the response bytes to compute the hash and compare it. For a resource on a different origin, reading the response normally violates the same-origin policy — the browser would only get an opaque response. The `crossorigin="anonymous"` attribute triggers a CORS request, and the CDN must respond with an `Access-Control-Allow-Origin` header that permits your origin (or the wildcard). Major public CDNs serving libraries for general use typically support CORS. An enterprise CDN or private asset host might not, in which case SRI cannot be applied to that resource without enabling CORS on the CDN side first.

**SRI pins a version.** The hash you embed corresponds to exactly one version of the file at exactly one point in time. If the library maintainer releases a security patch and you want to upgrade, you must also update the hash. This is entirely intentional — the whole point is to prevent silent changes — but it means SRI is not a "set and forget" control. It requires coordination between your deployment process and library updates. The discipline is: when you intentionally upgrade a dependency, regenerate the hash from the new file and deploy the updated hash alongside the updated URL. Treat a failing SRI check in production as an incident, not a nuisance to bypass.

SRI also only covers the resources you explicitly pin. It does nothing about resources loaded dynamically by those scripts after execution, which is a meaningful gap: a supply-chain-compromised version of a script might load additional resources after the initial trusted execution. SRI closes the first-hop load; it does not transitively verify everything that loaded resource may subsequently load.

### The spectrum: from no supporting headers to a justified set

It is useful to think about supporting headers as a spectrum with three zones:

**Zone one — nothing.** No Referrer-Policy, no Permissions-Policy, no CORP/COOP/COEP, no nosniff, no SRI on third-party tags. The app works. Users can be exploited via the supporting scenes attackers depend on. Nobody has explicitly decided not to have these protections; it just never came up.

**Zone two — a copied gist.** Someone found a "security headers checklist" on the internet and added all of them. Including some headers that are deprecated, some that are set to values that do not match the application's actual behavior, some that actively conflict with each other. `Permissions-Policy` disabling features the app requires, causing silent breakage. `nosniff` present but content types wrong, so scripts fail to load in certain contexts. COEP deployed without coordinating with the third-party SDKs, breaking the authentication widget. The headers are there; the application is partially broken; nobody knows why.

**Zone three — a deliberate, justified set.** Each header is chosen by answering: "What is the specific attack this erases, and is that attack relevant to my application's threat model?" Headers are absent only because they were considered and consciously deferred or excluded. Values are tuned to the application's actual behavior. Breakage from COEP was discovered in staging, not production, because the deployment was staged. SRI hashes are in a deployment checklist that updates them when dependencies are intentionally upgraded.

The goal of this lesson is to give you the reasoning to get from zone two to zone three — or to skip zone two entirely.

### A note on deprecated and no-op headers

A few headers that appear on older security checklists no longer do meaningful work on modern browsers and should not be added as cargo cult:

`X-XSS-Protection` was a header that enabled a reflective XSS filter in older browsers. Current major browsers have removed that filter entirely (it was causing more harm than good) and ignore this header. Adding it does nothing except add noise to your response headers and give auditors a false sense of XSS protection.

`Expect-CT` was a mechanism for enforcing Certificate Transparency logging. Browsers now enforce CT requirements natively without needing this header. It is not harmful to include but it is meaningless.

The discipline is: know why each header is present. If you cannot state the attack it prevents, it probably should not be in your default response.

---

## The workflow (copy this)

Work through each header in order. For each one, answer the question before writing the value.

**Step 1 — Referrer-Policy: map your URL surface.**

Walk through your application and list URL patterns that contain sensitive information: tokens, IDs, search terms, internal path names. If any exist, list every cross-origin resource your pages load (analytics, fonts, embeds). For each, ask: "Would this third party receiving the full URL of the page that loaded them be a problem?" If yes, choose `strict-origin-when-cross-origin` at minimum. If your URL surface is genuinely sensitive (medical, financial, anything with tokens in query strings), consider `strict-origin` or `no-referrer`. Document the choice and the reasoning.

**Step 2 — Permissions-Policy: inventory your feature use.**

List every browser API your application explicitly calls. Go through the categories: geolocation, camera, microphone, fullscreen, payment, clipboard, display capture, ambient light, battery, accelerometer, gyroscope. For each, mark: "we use this" or "we do not use this." For each "we do not use this," add a `()` denial to your Permissions-Policy. For each "we use this," decide whether only your own origin needs it (`self`) or whether a specific embedded third party needs it too (name them explicitly). Aim for at least three denials — if you have fewer, you probably missed something.

**Step 3 — COOP/COEP/CORP: decide your isolation tier.**

Answer three questions:

- Does your app use `window.open` or `window.opener` in cross-origin ways that would break if cut? If not, deploy `Cross-Origin-Opener-Policy: same-origin` now.
- Does your app embed significant third-party resources (widgets, payment iframes, analytics scripts loaded via script tags)? If yes, audit whether those resources send CORP or CORS headers before deploying COEP — this requires coordination. Mark COEP as a goal-state with a timeline.
- Do any of your app's own API responses or assets need to declare who may embed them? If so, add `Cross-Origin-Resource-Policy: same-origin` to sensitive endpoints.

**Step 4 — X-Content-Type-Options: nosniff + content type audit.**

Verify that your server sets explicit, correct `Content-Type` headers on every response type: HTML is `text/html; charset=utf-8`, JavaScript is `text/javascript` or `application/javascript`, CSS is `text/css`, JSON is `application/json`. Then add `X-Content-Type-Options: nosniff` globally. If any responses have missing or incorrect content types, fix those first — `nosniff` anchors on the declared type, so wrong types just fail differently.

**Step 5 — SRI: identify and pin third-party script and style tags.**

List every `<script src="...">` and `<link rel="stylesheet" href="...">` in your HTML that loads from a domain you do not control. For each:

a. Download the exact file the tag currently points to.
b. Generate its hash. Use a trusted tool — `openssl dgst -sha384 -binary <file> | openssl base64 -A` is a common approach.
c. Confirm the CDN serves this resource with CORS enabled (check for `Access-Control-Allow-Origin` in the response).
d. Add `integrity="sha384-<hash>"` and `crossorigin="anonymous"` to the tag.
e. Add the hash to your deployment checklist with a note: "If this dependency is updated, regenerate this hash."

**Step 6 — Document your sheet.**

Fill in the supporting-headers artifact below. This is the deliverable. Keep it somewhere reviewable — ideally committed alongside the code that sets the headers.

---

## Produce the artifact

```
SUPPORTING HEADERS SHEET
Application: [name]
Date: [date]
Author: [name]

──────────────────────────────────────────────────────────────────────
REFERRER-POLICY
──────────────────────────────────────────────────────────────────────
Value:         [e.g. strict-origin-when-cross-origin]
Rationale:     [one sentence: what URL patterns are sensitive, what
                third parties receive referrals, why this value fits]
Sensitive URLs identified:
  - [list any URL patterns with tokens, IDs, or sensitive terms]
  - (none found) ← delete if not applicable

──────────────────────────────────────────────────────────────────────
PERMISSIONS-POLICY
──────────────────────────────────────────────────────────────────────
Value:         [full header value, e.g.:
                camera=(), microphone=(), geolocation=(),
                payment=(), fullscreen=(self)]
Features denied (we do not use these):
  - camera          reason: app never accesses camera
  - microphone      reason: no audio features
  - geolocation     reason: [reason]
  - [add more...]
Features allowed:
  - fullscreen=(self)   reason: [e.g. media player uses fullscreen API]
  - [add more if applicable]

──────────────────────────────────────────────────────────────────────
COOP / COEP / CORP
──────────────────────────────────────────────────────────────────────
COOP:
  Value deployed: [e.g. same-origin | same-origin-allow-popups | omit]
  Rationale:      [does the app use cross-origin window.opener? if not,
                   same-origin is safe]
  Breakage check: [did you audit window.open / window.opener usage?]

COEP:
  Status:         [deployed / deferred / not applicable]
  Rationale:      [list third-party embeds that need CORP/CORS audit
                   before COEP can deploy; or note if clear]
  Target date:    [if deferred]

CORP on sensitive endpoints:
  Endpoints with Cross-Origin-Resource-Policy: same-origin:
    - [e.g. /api/* — no cross-origin embedding intended]
    - [none at this time] ← delete if not applicable

──────────────────────────────────────────────────────────────────────
X-CONTENT-TYPE-OPTIONS
──────────────────────────────────────────────────────────────────────
Value:          nosniff
Applied:        [globally / per-route — specify if per-route and why]
Content-type audit completed: [yes / no — if no, do this first]
Content types verified:
  - HTML:       text/html; charset=utf-8
  - JavaScript: text/javascript
  - CSS:        text/css
  - JSON:       application/json
  - [any other types your app serves]

──────────────────────────────────────────────────────────────────────
SUBRESOURCE INTEGRITY
──────────────────────────────────────────────────────────────────────
Third-party tags pinned:

  Tag 1:
    Resource:      [full URL, e.g. https://cdn.example.com/lib/v2.1.4/lib.min.js]
    Hash:          sha384-[base64 hash]
    CORS verified: [yes — CDN returns Access-Control-Allow-Origin]
    Tag after:     <script src="[url]"
                     integrity="sha384-[hash]"
                     crossorigin="anonymous"></script>
    What SRI protects here: [one sentence — e.g. "prevents a compromised
                              CDN from swapping this analytics script for
                              a credential-harvesting payload"]
    One named limit:         [e.g. "does not cover scripts this file
                              dynamically loads after execution"]
    Update procedure:        [who regenerates the hash, and when]

  Tag 2: (add rows as needed)

Unpinned third-party tags (and reason):
  - [URL / reason pinning is not yet possible, e.g. "no CORS on this CDN"]
  - (none) ← delete if all tags are pinned

──────────────────────────────────────────────────────────────────────
DEPRECATED / NO-OP HEADERS EXPLICITLY EXCLUDED
──────────────────────────────────────────────────────────────────────
  - X-XSS-Protection  — browser filter removed; header is ignored
  - Expect-CT         — CT enforcement now native in browsers; header is no-op
  - [any others considered and excluded]
```

---

## Pitfalls

**Pitfall 1: Leaking full URLs via a too-permissive Referrer-Policy**

The default `strict-origin-when-cross-origin` is better than nothing, but it still sends the full URL — including query strings — on same-origin navigations. If your authenticated app has sensitive tokens or IDs in any URL (including pagination, search, and filter parameters), the full URL is being sent in Referer to any same-origin resource load, and will be captured in your own server logs. Applications with sensitive URL surfaces should consider whether even same-origin referrer sharing is acceptable.

The tell: you audit your server access logs and find password reset tokens, session identifiers, or health query terms appearing in Referer fields.

Fix: for applications with genuinely sensitive URLs, use `no-referrer` or `strict-origin` even for same-origin requests. Accept the loss of internal analytics granularity as the cost of not leaking secrets.

---

**Pitfall 2: Copying a headers gist without understanding what each value does**

The internet is full of "add these headers and be secure" posts. Most of them are written for a generic case and include values that are either wrong for your app or harmful. Permissions-Policy denying `fullscreen=()` will silently break any video player on your site. COEP deployed without coordinating with your payment provider will break checkout. A Referrer-Policy of `no-referrer` on a site that uses cross-origin image hotlinking for CDN analytics will break reporting.

The tell: a staging deployment with the new headers causes confusing breakage — certain widgets stop loading, certain API calls fail with CORS errors, fullscreen stops working — and nobody knows why because nobody documented what was added or why.

Fix: add headers one at a time, in staging, with a documented rationale for each. Test each addition against your actual application's feature surface before combining them.

---

**Pitfall 3: Including deprecated headers as noise**

`X-XSS-Protection` and `Expect-CT` appear on many checklists and are still accepted without error by browsers — they are just ignored. Adding them creates the illusion of additional protection, makes your header audit noisier, and means future engineers will waste time trying to understand their purpose. Worse, a scanner might flag the absence of `X-XSS-Protection` as a finding, and someone might add it to silence the scanner without knowing it does nothing.

The tell: your response headers include `X-XSS-Protection: 1; mode=block` and someone asks what it does. The answer is: nothing, on any current browser.

Fix: keep an explicit list of headers you consciously excluded and the reason. "We considered X-XSS-Protection and excluded it because the browser filter it targeted has been removed from all major browsers." That is the documentation that prevents its accidental re-addition.

---

**Pitfall 4: Sending nosniff without fixing the underlying Content-Type**

`X-Content-Type-Options: nosniff` changes the browser's behavior when content types are wrong — instead of helpfully guessing the real type, the browser now rigidly enforces the wrong type you declared. A server that sends `Content-Type: text/plain` for JavaScript files and then adds `nosniff` will find that its scripts refuse to execute in modern browsers. The header does not make MIME guessing safe; it makes correct content types mandatory.

The tell: after adding `nosniff`, certain scripts or stylesheets stop loading, with console errors indicating a MIME type mismatch.

Fix: audit your content types before deploying `nosniff`. Ensure every response has an explicit, correct `Content-Type`. Deploy `nosniff` only after the audit is clean.

---

**Pitfall 5: Adding SRI without CORS on the subresource**

SRI requires the browser to read the response bytes to verify the hash. For a cross-origin resource, reading response bytes normally violates the same-origin policy. If you add the `integrity` attribute but not `crossorigin="anonymous"`, or if the CDN does not send an appropriate `Access-Control-Allow-Origin` header, the browser will either silently ignore the integrity check or refuse to load the resource entirely, depending on the browser and context.

The tell: adding `integrity` and `crossorigin="anonymous"` causes the script to fail to load with a CORS error in the console, because the CDN does not send CORS headers for that resource.

Fix: before adding SRI to a resource, confirm that the CDN serves it with CORS. Fetch the resource URL directly (or check in the network tab) and look for `Access-Control-Allow-Origin` in the response headers. If CORS is not present, contact the CDN vendor or self-host the resource before applying SRI.

---

**Pitfall 6: Assuming SRI survives a legitimate file update**

SRI pins an exact file version. When the library releases a security patch and you want to upgrade, the new file will have a different hash, and the browser will reject it. This is not a failure of SRI — it is SRI doing its job. But if your deployment process does not include "regenerate the SRI hash when upgrading this dependency," you will ship a broken page to production, or worse, you will bypass SRI by removing the `integrity` attribute to fix the breakage quickly.

The tell: a dependency is upgraded in `package.json` or a CDN URL is updated to a new version, but the `integrity` attribute still contains the old hash. Users see a console error; the script is blocked.

Fix: treat the `integrity` attribute as part of the dependency pin, not a separate decoration. When you update the CDN URL or version, you must update the hash in the same commit. Automate this if possible: tools exist that can generate and update SRI hashes as part of a build step.

---

## Terms used

- **Referrer-Policy** — A response header controlling how much of the current page URL the browser sends in the `Referer` header when navigating away or loading cross-origin resources.

- **Referer header** — The request header the browser sends to a destination containing the URL of the page that originated the request; a leak vector for sensitive URL content controlled by Referrer-Policy.

- **Permissions-Policy** — A response header that disables specific browser features (camera, microphone, geolocation, etc.) for the document and its embedded frames, shrinking the capability surface available to any code running on the page.

- **Cross-Origin-Opener-Policy (COOP)** — A response header controlling whether your document shares a browsing-context group with cross-origin documents that opened it or that it opens, protecting against cross-origin window manipulation and enabling cross-origin isolation.

- **Cross-Origin-Resource-Policy (CORP)** — A response header on a resource declaring which origins are permitted to embed or fetch it, preventing cross-origin information leaks through resource-load probing.

- **Cross-Origin-Embedder-Policy (COEP)** — A response header requiring that all cross-origin resources loaded by a document either provide CORP opt-in or CORS permission; a prerequisite for cross-origin isolation when paired with COOP.

- **Cross-origin isolation** — A hardened browser state achieved by combining `COOP: same-origin` and `COEP: require-corp`, providing dedicated process isolation and enabling access to features like SharedArrayBuffer while preventing cross-origin side-channel leaks.

- **X-Content-Type-Options: nosniff** — A header instructing the browser to trust the declared `Content-Type` and refuse to re-interpret a resource's type, preventing MIME sniffing attacks where a malicious upload is executed as script.

- **MIME sniffing** — The browser behavior of inferring a resource's type from its content bytes rather than its declared `Content-Type`; disabled by `nosniff`.

- **Content-Type** — The response header declaring a resource's media type; must be correct for `nosniff` to anchor on and for browsers to handle the resource appropriately.

- **Subresource Integrity (SRI)** — A browser mechanism that verifies a fetched resource's content against a cryptographic hash declared in the HTML tag's `integrity` attribute, blocking execution if the content has changed.

- **SRI hash / integrity attribute** — The base64-encoded hash placed in a `<script>` or `<link>` tag's `integrity` attribute that the browser computes and compares against the fetched resource before allowing it to execute.

- **Opaque response** — A cross-origin response the browser receives but does not permit the page's script to read, which is why SRI requires CORS on cross-origin resources: SRI verification needs readable response bytes, which an opaque response does not provide.

- **CORS** — Cross-Origin Resource Sharing: the mechanism by which a server explicitly grants specific origins permission to read its responses, required here because SRI needs to read cross-origin response bytes to verify their hash.

- **Browsing-context group** — A set of related browser windows and tabs that can synchronously access each other's window objects; COOP controls whether your document participates in a shared group with cross-origin pages.

- **Supply-chain attack** — A compromise that targets a dependency or upstream provider rather than the application directly, such as injecting malicious code into a CDN-hosted library.

- **Blast radius** — The scope of damage if a control fails or an attack succeeds; Permissions-Policy and SRI both reduce blast radius for injection attacks and supply-chain compromises respectively.

---

## Going deeper

**Read:**

- The WHATWG Fetch specification's sections on MIME type checking and `nosniff` behavior are the authoritative source on exactly when and how sniffing is suppressed.
- The W3C Subresource Integrity specification covers the full SRI algorithm, including how hash mismatches are handled across different resource types.
- The HTML specification's section on browsing context groups explains the COOP isolation model in precise terms if the intuitive description in this lesson is not enough for your use case.
- MDN's documentation on `Permissions-Policy` maintains a current list of supported features; browsers implement features at different rates and some directives in older posts no longer exist or have been renamed.

**Practice:**

- Take one real application you work on. Go through Steps 1 through 6 from the workflow and produce a filled-in supporting-headers sheet. You should be able to state a justification for every value and name at least one thing you decided not to include and why.
- Find one third-party `<script>` tag in a project, fetch the file, generate its SHA-384 hash, verify CORS is enabled on the CDN, and add the `integrity` and `crossorigin` attributes. Confirm it loads correctly. Add a comment in the HTML documenting when the hash was generated and against which version.
- Deploy `Cross-Origin-Opener-Policy: same-origin` on a staging environment and audit for breakage — specifically, does the app use `window.opener` or cross-origin `postMessage` in ways that depend on sharing a browsing-context group?

**Bridge to Rung 9:**

This lesson treats each header individually and justifies it against a specific attack. Rung 9 pulls the lens back and asks: what does the transport layer beneath these headers actually guarantee, and how do the headers and TLS together form one coherent posture rather than a collection of independent controls? You will reason about what TLS provides (confidentiality, integrity, server identity), where HSTS, certificate automation, and protocol version choices sit in relation to the application-layer headers you have spent seven rungs mastering, and how to assemble the whole set — transport and headers together — as a mutually reinforcing, safely-rolled-out system. The supporting-headers sheet from this lesson becomes one input to the full posture document in Rung 9.
