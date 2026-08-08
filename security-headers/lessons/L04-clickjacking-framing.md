# Clickjacking and Framing Control: Who May Put Your Page in a Frame

> **The invisible hand attack**: A victim clicks exactly what they intend to click — only the attacker has slid your real authenticated button under a decoy, so the honest click lands somewhere the victim never meant.

**Tier:** Novice  ·  **Lesson handle:** An application's pages bucketed into never-framed / self-only / named-partner-embeddable, each with the exact `frame-ancestors` (and `X-Frame-Options` where kept) value.

---

## Intuition

Picture a street magician doing a shell game. Three cups, one ball. Your eyes track the cup on the left. The magician's patter and hand movement pull your gaze for a fraction of a second, and when you point at the left cup, the ball isn't there — it migrated while you were misdirected.

Clickjacking is that shell game, run in a browser tab.

The attacker builds a page that looks like something harmless: a survey, a fake prize claim, a "click here to claim your reward" button on a page they control. But directly beneath that decoy — transparent, zero opacity, pixel-perfectly positioned — sits your real application page, loaded inside an `<iframe>`. The victim's cursor is hovering over the bait. When they click, their click punches through the invisible frame and lands on your real control: "Confirm wire transfer," "Grant OAuth permission," "Delete account," "Post to all followers." The victim never saw your page. They clicked nothing they understood. And yet their real, authenticated session executed a real action.

The magician's art is misdirection. The attacker's art is layering. Nothing is injected into your page. No credential is stolen. The victim's own trust in their own session is turned against them — they were already logged in, and the browser dutifully attached their cookie to the real request that their misdirected click just triggered.

The defense is not complicated: tell the browser which origins are allowed to put your page inside a frame. If nobody is allowed, no attack can be assembled. The browser checks the rule and refuses to render your page inside any unauthorized frame, so the invisible layer simply never appears.

That rule lives in two places in the HTTP response — a legacy header and a modern CSP directive — and learning to read and write them correctly is what this lesson is about.

---

## What's actually happening

### The anatomy of a clickjacking attack

To understand the control, you have to feel the attack first.

The attacker registers a domain — let's say `free-prizes.example` — and builds a page. The core of their HTML is something like:

```html
<div class="bait">
  <p>Click the button to claim your prize!</p>
  <button>Claim Now</button>
</div>

<iframe
  src="https://yourbank.example/transfer?to=attacker&amount=5000"
  style="opacity: 0; position: absolute; top: 60px; left: 120px; width: 300px; height: 200px; z-index: 999;">
</iframe>
```

The `iframe` is invisible: `opacity: 0`. It is absolutely positioned so the "Confirm Transfer" button inside your bank app sits directly under the "Claim Now" decoy. The attacker spends a few minutes in their own browser resizing and repositioning the frame to align perfectly. When a victim who is already logged into their bank visits `free-prizes.example` and clicks "Claim Now," the browser:

1. Sees the click land at a specific screen coordinate.
2. Finds the topmost clickable element at that coordinate — which is, because `z-index` stacking is controlled by the attacker's page, the frame's content.
3. Routes the click into the `iframe`.
4. The bank's `/transfer` endpoint receives a form submission from the victim's authenticated session.

```mermaid
sequenceDiagram
    participant Victim
    participant Bait as free-prizes.example
    participant Browser
    participant Bank as yourbank.example

    Victim->>Bait: Clicks "Claim Now"
    Bait->>Browser: Click lands at screen coordinates
    Browser->>Browser: Finds topmost element at that point (the invisible iframe)
    Browser->>Bank: Routes click into the frame, submits transfer form
    Bank->>Browser: Processes transfer using the victim's authenticated session
```

*The victim clicks the decoy, but the browser routes the click to whatever sits on top at that coordinate — the invisible bank frame.*

The victim sees "Claim Now" and clicks it. The bank sees a legitimate POST from a logged-in user. The attacker needed no password, no session token, no code injection. They needed only that the bank's page could be loaded in a frame by a foreign origin.

### What the browser doesn't do by default

By default, a browser will happily embed any URL in an `iframe`. There is no opt-in required. Any page on the internet can frame any other page on the internet unless the framed page explicitly objects via a response header. This default-open behavior is a historical accident — iframes predate the modern threat model — and it means every application is opt-out, not opt-in.

The attacker does not need any special capability. They need a victim who is logged in to the target site, a browser that doesn't prevent the embedding, and enough skill to align some CSS. That is a very low bar.

### X-Frame-Options: the original control

The first defense shipped as a proprietary header in Internet Explorer before it was standardized. It looks like this:

```
X-Frame-Options: DENY
X-Frame-Options: SAMEORIGIN
```

`DENY` tells the browser: nobody may embed this page in a frame, anywhere, ever. A frame from the same origin, a frame from a partner, a frame from the attacker — all refused.

`SAMEORIGIN` tells the browser: only a frame originating from the same origin as this page may embed it. If your app is at `https://app.example`, a frame at `https://app.example/dashboard` may embed your page. A frame at `https://free-prizes.example` may not.

That is the entire vocabulary of `X-Frame-Options`. It has no allow-list syntax. You cannot say "allow `https://partner.example` but nobody else." You can say DENY or SAMEORIGIN and nothing in between. This simplicity was fine for the original threat model but quickly became limiting as legitimate embedding use cases emerged.

There is also a third value, `ALLOW-FROM`, that attempted to add a single-origin allow-list. Browser support was inconsistent and it is now obsolete. Do not use it. It is mentioned here only so you recognize it and know to replace it.

### CSP frame-ancestors: the modern replacement

Content Security Policy is a rich header with many directives. `frame-ancestors` is the one that governs framing. It looks like this in the `Content-Security-Policy` response header:

```
Content-Security-Policy: frame-ancestors 'none';
Content-Security-Policy: frame-ancestors 'self';
Content-Security-Policy: frame-ancestors 'self' https://partner.example;
Content-Security-Policy: frame-ancestors https://trusted-a.example https://trusted-b.example;
```

`'none'` means: no origin may frame this page. Equivalent to `X-Frame-Options: DENY` in effect, stronger in specification.

`'self'` means: only the same origin as this page may frame it. Equivalent to `SAMEORIGIN`.

An explicit origin list means: exactly those origins, and nothing else. `https://partner.example` in the list means that exact scheme-host-port triple. `http://partner.example` is a different origin. `https://sub.partner.example` is a different origin. The matching is exact, not suffix-based.

You can combine `'self'` with additional origins: `frame-ancestors 'self' https://embed.partner.example` means your own origin plus that specific partner origin. This is the capability `X-Frame-Options` cannot express.

### How they interact when both are present

Here is where teams stumble: some browsers implement `X-Frame-Options`, some implement `frame-ancestors`, and some implement both but with different precedence rules. Modern browsers that understand CSP treat `frame-ancestors` as authoritative and ignore `X-Frame-Options` when both are present. Older browsers that do not understand CSP fall back to `X-Frame-Options`.

```mermaid
flowchart TD
    A["Response carries both<br/>frame-ancestors and X-Frame-Options"] --> B{"Does the browser<br/>understand CSP?"}
    B -->|Yes, modern browser| C["frame-ancestors is authoritative<br/>X-Frame-Options is ignored"]
    B -->|No, old browser| D["Falls back to X-Frame-Options"]
```

*Modern and old browsers read different headers, so both must express the same intent.*

This means the safe pattern for teams who need backward compatibility is to send **both headers**, where `frame-ancestors` is the primary rule and `X-Frame-Options` is the fallback for browsers that do not understand CSP. They should express the same intent. If you intend DENY, send both `X-Frame-Options: DENY` and `CSP: frame-ancestors 'none'`. The modern browser uses the CSP rule; the old browser uses the `X-Frame-Options` rule; they agree.

If you only send `frame-ancestors` and a very old browser encounters the page, the framing protection is invisible to it. If you only send `X-Frame-Options`, a modern browser honors it but you lose the expressiveness of an allow-list. The safest state is both, redundantly agreeing.

One important clarification: `frame-ancestors` is a CSP directive, not a standalone header. It lives inside a `Content-Security-Policy` header value, separated from other directives by semicolons. You might have a CSP that looks like:

```
Content-Security-Policy: default-src 'self'; img-src 'self' data:; frame-ancestors 'none';
```

`frame-ancestors` is one clause in that policy. It does not get its own header name. Teams sometimes search for a dedicated framing header and miss that it belongs inside the CSP header they may already be sending.

### Per-page judgment, not a global flag

Here is where novices often go wrong: they hear "clickjacking protection" and reach for a global middleware that stamps `X-Frame-Options: DENY` on every response. That is better than nothing, but it breaks legitimate functionality and misses nuance.

Consider the spectrum of framing needs within a single application:

**Never frameable** — the login page, the OAuth consent screen, the "confirm payment" page, the "delete account" modal, the "grant permissions" settings panel. These pages perform irreversible or high-stakes actions with the user's authenticated session. There is no legitimate reason for a foreign origin to embed them. `frame-ancestors 'none'` is correct here. The `X-Frame-Options` counterpart is `DENY`.

**Same-origin frameable only** — an internal dashboard that has a feature where one route embeds another route in a split-pane view. Your own origin needs to frame it; nobody else does. `frame-ancestors 'self'` is correct. The `X-Frame-Options` counterpart is `SAMEORIGIN`.

**Named-partner frameable** — a widget your product deliberately sells as embeddable: a maps widget, a booking calendar, a comment section that third-party sites license and embed. These pages are designed to run inside foreign frames. `frame-ancestors https://licensee-a.example https://licensee-b.example` allows exactly those partners. No `X-Frame-Options` equivalent covers this case; you must use CSP.

**Publicly embeddable** — rare but real: a media player meant to be embedded anywhere on the web, like a YouTube embed. `frame-ancestors *` would achieve this. The risk is accepting that anyone can frame you, including attackers. If the embedded page has no session, no user actions, no state-changing controls — just read-only media — the clickjacking surface is minimal and the tradeoff may be acceptable.

The critical insight is that clickjacking is only dangerous on pages where **the user's authenticated click can cause harm**. A page that renders a static chart with no interactive controls carries low risk when framed. A page that submits a payment or posts content carries high risk. Bucket your pages by the consequence of a misdirected click, not by some abstract category like "internal" vs. "external."

### The spectrum, stated plainly

Frameable by anyone → frameable by any listed origin → frameable by same origin only → not frameable by anyone

The further right on that spectrum, the smaller the clickjacking surface. For state-changing pages, you want to be at the right end unless you have a specific, justified, named-partner need. For intentionally embeddable widgets, you name your partners explicitly and stay in the allow-list zone.

### A note on what framing control does and does not protect

Framing control is a browser-enforced defense. It tells a cooperating modern browser not to render your page inside an unauthorized frame. A browser that honors the header will refuse to display the content. The attacker's invisible layer simply never loads.

This does not protect against:

- Requests from `curl` or automated scripts, which carry no browser enforcement.
- Users on ancient browsers that predate both headers.
- Server-side request forgery, which does not involve a browser at all.
- An attacker who has compromised the victim's browser.

It is a strong, cheap defense against the actual clickjacking threat model — a malicious page attempting to deceive a real user with a real browser — and it costs almost nothing to deploy. Its value-to-effort ratio is among the highest on this entire ladder.

---

## The workflow (copy this)

Follow these steps every time you add framing control to an application.

**Step 1 — Enumerate every route that renders an HTML page.**

Pull your route list, framework config, or sitemap. You want every URL that a browser could load and display, not API endpoints that return JSON (those don't get framed). Document them in a table with columns: path pattern, authenticated (yes/no), state-changing actions (list them), embeddability need (none / self / partner / public).

**Step 2 — Identify state-changing pages.**

Go through your list. For each page, ask: if a victim clicked the primary action on this page without intending to, what happens? If the answer is "money moves," "data is deleted," "permissions are granted," "account is modified," "post goes out," "email is sent" — mark it as high-consequence. These pages get `frame-ancestors 'none'` by default unless a specific embedding need overrides.

**Step 3 — Identify legitimately embeddable pages.**

Go through the list again. For each page, ask: does your product intentionally support this page being embedded in another site? Write down the exact origins that need to embed it. Be specific: full scheme, exact hostname, port if non-default. "Our partner embeds it" is not specific enough — get the actual origin string.

**Step 4 — Assign each page to a bucket.**

Using the consequence and embeddability findings:

- High-consequence + no embedding need → **never-framed** (`frame-ancestors 'none'`)
- Low-consequence + no embedding need → **self-only** (`frame-ancestors 'self'`) as a safe default
- Any consequence + named partner list → **named-partner** (`frame-ancestors 'self' <partner-origins>`)
- Read-only + public embed need → **public** (`frame-ancestors *`) with documented justification

```mermaid
flowchart TD
    A{"High-consequence action<br/>if click is hijacked?"}
    A -->|Yes| B{"Named partner<br/>embedding need?"}
    B -->|No| C["never-framed<br/>frame-ancestors 'none'"]
    B -->|Yes| D["named-partner<br/>frame-ancestors 'self' + partner origins"]
    A -->|No| E{"Embedding need?"}
    E -->|None| F["self-only<br/>frame-ancestors 'self'"]
    E -->|Named partner| D
    E -->|Public, read-only| G["public<br/>frame-ancestors *"]
```

*When in doubt, the "no embedding need" branch on the high-consequence side is the default landing spot: never-framed.*

When in doubt, default to never-framed. Loosening is easy; tightening after something breaks is stressful.

**Step 5 — Write the directives per bucket.**

For never-framed pages:
```
Content-Security-Policy: frame-ancestors 'none';
X-Frame-Options: DENY
```

For self-only pages:
```
Content-Security-Policy: frame-ancestors 'self';
X-Frame-Options: SAMEORIGIN
```

For named-partner pages (no `X-Frame-Options` equivalent — CSP only):
```
Content-Security-Policy: frame-ancestors 'self' https://partner.example;
```
Add `X-Frame-Options: SAMEORIGIN` here as a fallback if old-browser support is a concern (it will be stricter than `frame-ancestors` on old browsers, but that is the safe direction).

**Step 6 — Deliver the headers per page, not globally.**

Most web frameworks and reverse proxies support conditional header logic. Configure your CSP middleware or edge layer to check the requested path and emit the appropriate `frame-ancestors` value. A single global middleware with one value will either over-deny (breaking widgets) or under-deny (leaving state-changing pages under-protected).

**Step 7 — Test with a real browser.**

Build a minimal test HTML file on a different origin — even a `file://` URL or a localhost port — containing an `<iframe src="https://your-app/the-page">`. Load it in a browser. If the framing control is working, the browser's console will show a refusal and the frame will be blank. If it loads, the header is missing, wrong, or not being matched to that route.

**Step 8 — Integrate into CI.**

Add a header-presence check to your test suite: for each page-path, issue an HTTP GET and assert the `frame-ancestors` value in the response matches the bucket. This catches regressions when routes are added or middleware is restructured.

---

## Produce the artifact

The deliverable is a page-framing bucket table for your application. Fill it in honestly. Paste it into your team wiki, your security runbook, or your pull request description.

```
## Page Framing Decisions — [App Name]
Date reviewed: ___________
Reviewed by:  ___________

| Route pattern              | Authenticated | Consequence of hijacked click | Embedding need        | Bucket          | frame-ancestors value                          | X-Frame-Options fallback |
|----------------------------|---------------|-------------------------------|-----------------------|-----------------|------------------------------------------------|--------------------------|
| /login                     | No            | Session established           | None                  | never-framed    | frame-ancestors 'none'                         | DENY                     |
| /oauth/authorize            | Yes           | Permissions granted           | None                  | never-framed    | frame-ancestors 'none'                         | DENY                     |
| /payment/confirm           | Yes           | Money moved                   | None                  | never-framed    | frame-ancestors 'none'                         | DENY                     |
| /settings                  | Yes           | Account modified              | None                  | never-framed    | frame-ancestors 'none'                         | DENY                     |
| /dashboard                 | Yes           | None (read-only)              | None                  | self-only       | frame-ancestors 'self'                         | SAMEORIGIN               |
| /reports/*                 | Yes           | None (read-only)              | None                  | self-only       | frame-ancestors 'self'                         | SAMEORIGIN               |
| /widget/booking            | No            | Booking created               | Partner: https://a.ex | named-partner   | frame-ancestors 'self' https://a.example       | SAMEORIGIN (fallback)    |
| /embed/player              | No            | None (read-only media)        | Public                | public          | frame-ancestors *                              | (none — documented)      |

Notes:
- /widget/booking creates a booking — treat as state-changing; partner allow-list is exhaustive.
- /embed/player is read-only media with no session actions; public embedding accepted with sign-off from [name].
- All never-framed and self-only routes receive both frame-ancestors and X-Frame-Options for old-browser fallback.
- Named-partner routes receive frame-ancestors only; no X-Frame-Options equivalent covers the allow-list case.
```

Customize the route patterns for your application. The discipline is in filling in the "Consequence of hijacked click" column honestly — that column drives the bucket decision more than any other factor.

---

## Pitfalls

**Pitfall 1: Blanket DENY breaks a legitimate widget.**

The tell: your embedded booking widget, comment section, or media player stops loading on partner sites after a global framing header is deployed. Support tickets start arriving. Engineers conclude "the security header is too strict" and remove it entirely rather than fixing it per-route.

Fix: never deploy a global `DENY` without first running through the framing bucket exercise. When you find a legitimate embeddable page, give it a named-partner `frame-ancestors` value before the global rollout. The sequence matters: bucket first, configure per-route, ship.

**Pitfall 2: Relying only on X-Frame-Options on a modern stack.**

The tell: you added `X-Frame-Options: SAMEORIGIN` globally, checked a compliance scanner, saw a green tick, and shipped. But you have a route that needs to be embedded by a partner, so you exempted it from the header. The scanner sees the header on the homepage and passes. The partner-embed route has no framing control at all.

Fix: `X-Frame-Options` cannot express an allow-list, so any route that needs named-partner embedding must use `frame-ancestors`. Do not rely on the legacy header as your only control on a stack that serves embeddable widgets.

**Pitfall 3: Forgetting that frame-ancestors lives inside the CSP header.**

The tell: a developer adds a `frame-ancestors` value to a new standalone `Frame-Ancestors` response header and wonders why the browser ignores it. The browser developer console shows no CSP enforcement.

Fix: `frame-ancestors` is a directive inside `Content-Security-Policy`, not its own header name. The correct form is:

```
Content-Security-Policy: frame-ancestors 'none';
```

If the application already sends a CSP for other directives, append `frame-ancestors` as an additional semicolon-separated clause rather than sending two separate `Content-Security-Policy` headers (behavior for duplicate headers is inconsistent across browsers).

**Pitfall 4: Assuming an unframeable-looking page is safe without the header.**

The tell: "nobody would want to frame our settings page — it's complicated and specific." No header is deployed because the threat feels theoretical.

Fix: attackers don't need to make the embedded page look normal to the victim. They can size the frame to show only the confirmation button, clip the rest, and overlay their own instructions. Any page with a state-changing action is a candidate for framing even if it seems unmotivated. The header is cheap. Deploy it.

**Pitfall 5: Mismatched X-Frame-Options and frame-ancestors.**

The tell: `X-Frame-Options: DENY` and `Content-Security-Policy: frame-ancestors 'self' https://partner.example` are both sent. The intent is that old browsers block all framing while modern browsers allow the partner. But the team's internal dashboard (which runs on the same origin) breaks on old browsers because DENY forbids even same-origin framing, while the developer was thinking only about the partner exemption.

Fix: when both headers are sent, they must express the same intent — or the intent must be understood. `frame-ancestors` supersedes `X-Frame-Options` in modern browsers; `X-Frame-Options` is the fallback for old browsers. If your `frame-ancestors` allows `'self'` and a partner, but your `X-Frame-Options` says `DENY`, old browsers will honor the stricter rule and break your same-origin usage. Keep them coherent, or document deliberately why they differ.

**Pitfall 6: Treating frame-ancestors as a complete anti-clickjacking solution in isolation.**

The tell: framing headers are deployed, the security checklist says "clickjacking — done," and the team moves on. Later, a page that was supposed to be in the never-framed bucket gets added by a new developer who doesn't know about the bucket system. No CI check fails because the CI suite only checks a handful of existing paths.

Fix: the bucket table is a living document, not a one-time artifact. Add a CI test that iterates over every HTML-returning route and asserts the expected `frame-ancestors` value. When a new route is added without a bucket assignment, the CI test fails and forces the developer to make a conscious decision.

---

## Terms used

- **Clickjacking (UI redressing)** — An attack that loads your real page invisibly in an `iframe` and tricks the victim into clicking a hidden control with their own session. The victim's honest click is routed to an action they never intended.

- **iframe** — An HTML element that embeds one page inside another; the vehicle for clickjacking. The attacker controls the outer page and its CSS; the browser loads the inner page from whatever origin the `src` attribute names.

- **X-Frame-Options** — The original framing-control response header with two values: `DENY` (no origin may frame this page) or `SAMEORIGIN` (only the same origin as the page itself may frame it). It has no allow-list capability and is superseded by `frame-ancestors` in modern browsers.

- **DENY** — The `X-Frame-Options` value that prevents any origin, including the same origin, from embedding the page in a frame.

- **SAMEORIGIN** — The `X-Frame-Options` value that permits only the same scheme-host-port origin as the page itself to embed it in a frame.

- **frame-ancestors** — The modern CSP directive specifying which origins may embed a page in a frame. It accepts `'none'`, `'self'`, specific origin strings, and combinations thereof. It supersedes `X-Frame-Options` in browsers that understand CSP.

- **Embedding origin** — The origin of the page that contains the `<iframe>` element pointing at your page. `frame-ancestors` allow-lists exactly these origins.

- **Browser-enforced** — A control the server merely declares in a response header and a cooperating modern browser applies. A browser that understands and honors the header refuses to render the page inside an unauthorized frame. It does not protect against non-browser clients or compromised browsers.

- **Origin** — The triple of scheme, host, and port. `https://app.example:443` and `http://app.example:80` are different origins despite sharing a hostname. `frame-ancestors` matching is exact on all three components.

- **Content-Security-Policy (CSP)** — A response header with many directives governing where resources may load from and which behaviors are permitted. `frame-ancestors` is one directive inside this header, not a standalone header.

- **Directive** — A single named rule inside a CSP header value. `frame-ancestors`, `default-src`, and `script-src` are each directives.

- **Allow-list** — A set of explicitly permitted values matched exactly. `frame-ancestors` allow-lists work this way: only origins listed are permitted; everything else is denied.

- **UI redressing** — Another name for clickjacking; the attacker redresses the visual presentation so the victim sees a harmless decoy while the real, sensitive controls are hidden beneath.

---

## Going deeper

**Read:**
- The CSP specification's section on `frame-ancestors` is authoritative on how origin matching works and how the directive interacts with `X-Frame-Options`. The MDN Web Docs page for `frame-ancestors` is a good starting point for syntax and browser compatibility notes.
- OWASP's Clickjacking Defense Cheat Sheet covers historical defenses (frame-busting JavaScript) and explains why header-based controls are more reliable than script-based ones.

**Practice:**
- Build a two-page local test: one page is your "target" with `frame-ancestors 'none'`, served from `localhost:3000`. The second is your "attacker" at `localhost:3001`, containing an iframe pointed at the first. Observe the browser refusing to render it. Then change the target's `frame-ancestors` to `'self' http://localhost:3001` and see it render. This concretely demonstrates the control and its allow-list behavior.
- Take your application's route list and fill in the bucket table from the artifact section. Even if you don't ship the headers yet, having the table forces the per-page judgment this lesson asks for.
- Check your application's current `Content-Security-Policy` header in the browser network tab. Does it include a `frame-ancestors` directive? If not, it is absent, not defaulting to safe.

**Bridge to Rung 5 — CORS, the deliberate relaxation:**
Framing control is about who may embed your page. CORS is about who may read your API responses from script running in a foreign page. In clickjacking, the attacker's page never needed to read your response — it just needed the user's click to land on your control. In CORS, the attacker's goal is different: get JavaScript on their page to fetch your authenticated API endpoint and read the data. These are two different attack shapes, which is why they have two different defenses. Rung 5 traces the CORS preflight flow and shows how the most dangerous CORS misconfiguration — reflecting the caller's origin back verbatim when credentials are involved — silently opens authenticated data to any origin on the internet.
