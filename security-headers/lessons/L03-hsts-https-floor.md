# Lesson 3 — HSTS and the HTTPS Floor: Committing the Browser to Encryption

> **The floor before the ceiling**: every security header on this ladder stands on top of a transport layer that is either trustworthy or already compromised — HSTS is the mechanism that keeps the browser on the trustworthy path even when the network beneath it is hostile.

**Tier:** Novice  ·  **Lesson handle:** A staged HSTS rollout plan for one real site — including pre-lengthening checks, the conditions for adding `includeSubDomains`, the preload decision with its rollback cost documented, and an explicit note on the first-visit gap.

---

## Intuition

Imagine you live in a city where your bank has two delivery options. The first is an armored car: bulletproof, locked, the driver carries ID, and the contents are sealed in a tamper-evident case. The second is an ordinary open mail truck: anyone standing on the sidewalk can read your statements as they pass, swap a letter for a forgery, and wave the truck on its way. Your bank defaults to the armored car, but there is a legacy footnote in their system: if someone flags your account as "can accept mail truck," they will quietly switch you over.

A network attacker on the same coffee-shop Wi-Fi as you is that person flagging your account. They do it invisibly, before you see anything. You type your bank's address; the browser sends a plain HTTP request; the attacker intercepts it, forwards it to the bank over HTTPS on your behalf, and relays a plain HTTP response back to you. You see the padlock — or you think you do — but the channel between you and the attacker is completely open. The attacker is reading your session cookie in real time and has been for the last twenty minutes.

HSTS is a standing order you give the browser — not a request, an order. It says: *for this house, only ever use the armored car. Never the open mail truck. And remember that order for a long time.* After the browser receives a valid HTTPS response carrying the `Strict-Transport-Security` header, it writes that order into a local registry keyed to your host. From that moment forward, it does not even attempt plain HTTP to you. Any URL that starts with `http://` gets silently rewritten to `https://` before a single byte leaves the machine. The attacker never gets the first request to intercept.

That standing order expires after a countdown you set — the `max-age` — which is why staging matters. Set it too long before you are ready, and you have committed yourself to HTTPS for months or years with no escape hatch. Set it just right, verify everything, then lengthen it deliberately.

---

## What's actually happening

### What a network attacker does to plain HTTP

Before talking about the fix, sit with the threat for a moment, because a lot of developers treat HTTP→HTTPS redirects as "good enough" without understanding exactly where they fall short.

When you load a page over plain HTTP, every byte of that transaction is visible to anyone on the same network segment. That includes anyone on the same Wi-Fi access point, anyone controlling a router between you and the server, anyone who has compromised a DNS resolver upstream, and anyone running a transparent proxy at a corporate gateway. "Network attacker" does not mean some exotic threat; it means the teenager at the next table who has run a tool against the local access point.

What can that attacker actually do? Three things, and each is worse than the last.

**Reading traffic.** Session cookies sent over HTTP are transmitted in plaintext request headers. The attacker sees them immediately and can replay them to your server to act as the authenticated user. They see every URL the user visits, every form value submitted, every piece of content the server responds with. There is no subtlety required. A cookie labeled `session=abc123` is just sitting there in the headers.

**Rewriting responses.** Because HTTP has no integrity protection, the attacker can modify the response in transit. They can inject JavaScript into an HTML page, swap an image for a different one, add a hidden form field, or replace a file download with a malicious binary. The user's browser receives the modified response and has no way to detect the change — there is no signature, no checksum, nothing.

**The SSL-stripping downgrade.** This is the elegant, devastating version of the attack, and it is the one that made HSTS necessary. Here is the sequence:

1. The user types `example.com` or clicks a bookmark with `http://example.com`.
2. The browser sends a plain HTTP GET to the server.
3. Before that request reaches the server, the attacker intercepts it.
4. The attacker forwards the request to the real server over HTTPS — they have a perfectly valid HTTPS connection.
5. The server responds with a `301 Redirect` to `https://example.com`. The attacker intercepts that too.
6. The attacker rewrites the redirect to point to `http://example.com` (plain), or just strips the Location header entirely and serves the HTTPS response content back over plain HTTP.
7. The user's browser is now talking to the attacker over HTTP. The attacker is talking to the real server over HTTPS. The user never sees the redirect to HTTPS. Their browser never gets the chance to upgrade.

The server's own redirect never reaches the user. The attacker sits in the middle of a fully decrypted channel, and neither side knows it. This is called an SSL stripping attack, and it was first demonstrated publicly over fifteen years ago. It remains a practical, real-world attack today because the fundamental problem — that the very first request is unprotected — has not gone away.

```mermaid
sequenceDiagram
    participant U as User Browser
    participant A as Attacker
    participant S as Real Server

    U->>A: GET http, plain HTTP request
    A->>S: GET https, attacker upgrades on the server side
    S->>A: 301 Redirect to https
    A->>U: Plain HTTP response, redirect stripped or rewritten
    Note over U,A: User's browser never sees the HTTPS redirect
    U->>A: Session cookie sent in plaintext headers
    A->>S: Forwarded over the attacker's own HTTPS connection
    S->>A: Encrypted response from the real server
    A->>U: Decrypted, relayed back over plain HTTP
```
*The server's redirect to HTTPS never reaches the user — the attacker intercepts it in both directions.*

### HSTS mechanics: what the header actually does

The `Strict-Transport-Security` header is sent in an HTTPS response. It looks like this:

```
Strict-Transport-Security: max-age=300
```

That is the minimal, cautious first form. When the browser sees this header on a successful HTTPS response, it writes an entry into an internal HSTS registry: "for this host, enforce HTTPS for 300 seconds." Every time a new response arrives with the header, the timer resets to the new `max-age`. Every time the user visits the site over HTTPS, the clock resets. The entry only expires if the user goes 300 seconds — in this case a mere five minutes — without receiving a refresh.

What "enforce HTTPS" means concretely: any attempt to load the host over `http://` is silently upgraded to `https://` by the browser before any network activity happens. The HTTP request is never sent. The attacker never sees the first request, because there is no first plain HTTP request. The SSL stripping attack has no opening move.

```mermaid
flowchart TD
    A["User navigates to a URL for this host"] --> B{"HSTS registry has<br/>an unexpired entry?"}
    B -- "No, first visit or entry expired" --> C["Browser sends a plain HTTP request"]
    C --> D["Attacker on the network can intercept it<br/>SSL stripping is possible"]
    B -- "Yes" --> E["http:// silently rewritten to https://<br/>before any network activity"]
    E --> F["Only the HTTPS request is ever sent"]
```
*Everything hinges on whether the registry entry exists yet — this is the first-visit gap the next section names directly.*

There are two optional directives that extend this commitment:

**`includeSubDomains`** extends the promise to every subdomain of the registered host. If your HSTS entry is for `example.com` with `includeSubDomains`, then `api.example.com`, `mail.example.com`, `legacy.internal.example.com`, and every other subdomain is also required to be HTTPS for `max-age` seconds. This is powerful — it closes a bypass where an attacker might exploit a subdomain that was accidentally left on HTTP — but it is dangerous if any subdomain cannot serve HTTPS. If `old-app.example.com` only speaks HTTP, adding `includeSubDomains` will make it unreachable to any browser that has the HSTS entry.

**`preload`** is a different beast entirely and deserves its own section.

### The first-visit gap and how preload closes it

Here is the fundamental limitation of HSTS that every practitioner must internalize: **HSTS only applies after the first HTTPS response is seen.**

The browser's HSTS registry starts empty. For a brand-new user who has never visited your site before — or for any user whose HSTS entry has expired — the very first visit is unprotected. If they type `http://example.com`, that plain HTTP request goes out on the wire. The attacker can intercept it. HSTS only kicks in after the browser has successfully received an HTTPS response carrying the header and written the registry entry. Everything before that moment is exactly as vulnerable as a site with no HSTS at all.

For most applications serving a general population of users, this gap is an acceptable residual risk. Most returning users will have a fresh HSTS entry. But for high-security applications — banking, healthcare, authentication — even that first visit matters.

Preload closes the gap by a different mechanism. There is a maintained list of domains that have opted into HSTS with very long max-ages and includeSubDomains — the HSTS preload list. Chrome, Firefox, Safari, and Edge ship this list baked into the browser binary. When a user installs a browser, that list is already there. For a domain on the preload list, the browser enforces HTTPS from the very first visit, before any server is ever contacted.

Submitting to the preload list requires the header to include both `includeSubDomains` and `preload`, and a sufficiently long `max-age` (the submission site specifies current minimums — verify against the current submission requirements rather than memorizing a number). The domain is then reviewed and added to a future browser release.

The word "future browser release" is the key phrase. Getting onto the list takes time. Getting off the list is slower — the domain must be removed from the list, which then has to ship in a browser release, which then has to propagate to users. If you submit to the preload list and then discover that one of your subdomains cannot serve HTTPS, you are in genuine trouble. Users with that browser version will be unable to reach that subdomain until the removal propagates, which can take a year or more in practice for long-lived browser installs.

### The spectrum: from no encryption to full preload

It helps to see this as a continuous commitment dial rather than a binary on/off switch:

**No HTTPS at all.** Every transaction is fully readable and rewritable by any network observer. Session cookies, form data, and content are all exposed. This is indefensible for any authenticated or sensitive application in the current year.

**HTTPS available, no forced redirect.** The server accepts HTTPS connections, but users who type `http://` or follow an old HTTP link get a plain response. HSTS is irrelevant here because a valid HTTPS response with the header may never be delivered.

**HTTPS with HTTP→HTTPS redirect, no HSTS.** Better. Most users will land on HTTPS. But the first request for each new URL goes out over HTTP, the redirect itself is in plaintext and rewritable, and SSL stripping defeats the whole mechanism for a motivated attacker.

**Short `max-age` HSTS (minutes to hours).** Now the browser enforces HTTPS for returning users, and the commitment can be quickly unwound if you discover a problem. This is the right first step when rolling out HSTS.

**Long `max-age` HSTS (months to years).** The commitment is durable enough that an attacker cannot just wait for it to expire. Returning users are well protected. The first-visit gap remains.

**Long `max-age` + `includeSubDomains`.** The protection extends to every subdomain. The risk of breaking a non-HTTPS subdomain is real and must be checked before deployment.

**Long `max-age` + `includeSubDomains` + `preload`.** The first-visit gap is closed for users on browsers that carry the updated list. Rollback is very slow and expensive. Only commit to this with full understanding of the rollback cost.

```mermaid
flowchart LR
    S1["No HTTPS"] --> S2["HTTPS available<br/>no forced redirect"]
    S2 --> S3["HTTP to HTTPS redirect<br/>no HSTS"]
    S3 --> S4["Short max-age HSTS<br/>minutes to hours"]
    S4 --> S5["Long max-age HSTS<br/>months to years"]
    S5 --> S6["Long max-age<br/>+ includeSubDomains"]
    S6 --> S7["Long max-age<br/>+ includeSubDomains<br/>+ preload"]
```
*Moving right buys more protection but costs more to unwind — by the last step, rollback is measured in months.*

### Mixed content: the quiet way to undermine everything

There is one more concept that belongs in this lesson because it is the most common way teams successfully deploy HSTS and still end up with a broken posture: mixed content.

Mixed content is when an HTTPS page loads some of its subresources — images, scripts, stylesheets, iframes, API requests — over plain HTTP. The page itself arrived encrypted, but the browser is making unprotected requests to fetch pieces of it. A network attacker can intercept those subresource requests and do everything described above: read their content, rewrite their responses, inject malicious code into a script or stylesheet that then runs on your "HTTPS" page.

Modern browsers will block or warn on mixed content for active resources like scripts and iframes. But the configuration must be checked explicitly. A common failure mode is: HSTS is deployed, everything looks fine in testing, and then an analytics snippet or a third-party widget uses `http://` URLs that the developer never noticed because the browser silently upgraded them in some contexts or blocked them in others.

Before lengthening your `max-age` or adding `includeSubDomains`, you should verify that your pages have no mixed content. Browser dev tools will surface it in the console. There are also automated scanners that crawl for it.

---

## The workflow (copy this)

This is the deliberate, staged rollout. Do not skip stages. Do not rush the timeline. Each stage is short because each stage is verifiable before the next commitment is made.

**Step 1: Ensure HTTPS is solid before touching HSTS.**
Before emitting any HSTS header, confirm that your TLS certificate is valid, covers all hostnames in use, and is set up for automatic renewal. Confirm that your server redirects all HTTP traffic to HTTPS with a proper `301`. Confirm that the redirect itself is correct — it should go to the exact HTTPS equivalent of the requested URL, not just the homepage. Open the browser's network tab and walk through a real user session to verify the redirect is working and HTTPS is the actual channel throughout.

**Step 2: Check for mixed content.**
Load your site over HTTPS and open the browser console. Look for any warnings about mixed content — insecure subresources loaded on a secure page. Fix every one. This is not optional; HSTS with mixed content is a false sense of security. Check your main page, your most-visited pages, any page that loads third-party widgets.

**Step 3: Audit your subdomains before touching `includeSubDomains`.**
List every subdomain of your domain that is in active use or could receive user traffic. Confirm that each one either serves HTTPS correctly or is no longer pointed at anything. Subdomains you forgot about that still run on HTTP will be unreachable if you add `includeSubDomains`.

**Step 4: Deploy a short `max-age` HSTS header.**
Start with a `max-age` in the range of minutes to a few hours. This gives HSTS protection to returning users within that window but allows you to remove the header entirely and have the commitment expire quickly if you discover a problem. Deploy, monitor, wait. Verify that the header is being served correctly on HTTPS responses and not on HTTP responses (where it is ignored anyway, but indicates a misconfiguration in your delivery logic). Watch your error dashboards for any unexpected redirect loops or connection failures.

**Step 5: Extend to a longer `max-age` after a clean soak period.**
After operating with the short max-age for a period without incident — a week is a reasonable minimum for most sites — extend the max-age to something in the range of days to a few weeks. This is still reversible within a reasonable operational window. Continue monitoring.

**Step 6: Add `includeSubDomains` only after verifying every subdomain.**
Return to the subdomain audit you did in Step 3. If every subdomain is confirmed HTTPS-capable, add `includeSubDomains`. If even one subdomain cannot serve HTTPS, do not add this directive until it can. There is no partial `includeSubDomains`. It covers everything.

**Step 7: Consider preload as a deliberate, final decision.**
Preload is not the next obvious step — it is a separate strategic decision. Ask: Do we have users for whom even the first visit must be protected? Are we confident that every subdomain, including any we might create in the future, will always be able to serve HTTPS? Are we prepared to go through a slow removal process if our situation changes? If the answer to the first question is yes and the answers to the last two are also yes, proceed with `max-age` at the submission-required minimum, `includeSubDomains`, and `preload`, then submit to the preload list. Document this decision formally, because future engineers on the project will need to understand why this commitment was made and what it costs to undo.

---

## Produce the artifact

The artifact for this lesson is a staged rollout plan. Fill in the blanks with your site's specifics. Keep it as a living document — as each stage completes, check off the verifications and record the date.

```
HSTS STAGED ROLLOUT PLAN
Site: ___________________________
Date started: ___________________

STAGE 0 — PRE-CONDITIONS (must be true before any HSTS is deployed)
[ ] TLS certificate is valid and covers all hostnames in use
[ ] Certificate renewal is automated (or a calendar reminder is in place for manual renewal)
[ ] All HTTP requests are redirected to HTTPS with a 301
[ ] Redirect verified by loading http:// URLs and inspecting network tab
[ ] No mixed content on main user flows (verified via browser console)
[ ] Mixed content scan run across high-traffic pages
[ ] All subdomains listed and their HTTPS status confirmed:
    Subdomain                      HTTPS status
    ______________________________ _______________
    ______________________________ _______________
    ______________________________ _______________
    (add rows as needed)

STAGE 1 — SHORT MAX-AGE
Header to deploy:
  Strict-Transport-Security: max-age=300
Deployed on: ___________
[ ] Header confirmed present on HTTPS response (network tab)
[ ] No unexpected errors in first 24 hours
[ ] Soak period complete (recommended: 1-3 days with monitoring)

STAGE 2 — MEDIUM MAX-AGE
Header to deploy:
  Strict-Transport-Security: max-age=86400
  (24 hours — still reversible within a day)
Deployed on: ___________
[ ] No HTTPS breakage observed
[ ] Soak period complete (recommended: 1-2 weeks)

STAGE 3 — LONG MAX-AGE
Header to deploy:
  Strict-Transport-Security: max-age=2592000
  (30 days — now a meaningful commitment)
Deployed on: ___________
[ ] All mixed content confirmed clear
[ ] Certificate auto-renewal confirmed working
[ ] Soak period complete (recommended: 2-4 weeks)

STAGE 4 — ADD includeSubDomains (conditional)
Pre-conditions:
[ ] Every subdomain from Stage 0 audit confirmed HTTPS-capable
[ ] No subdomain exists that serves content over HTTP only
[ ] Any new subdomains created since Stage 0 audit also verified
Header to deploy:
  Strict-Transport-Security: max-age=2592000; includeSubDomains
Deployed on: ___________
[ ] Verified no subdomain unreachable after deployment
[ ] Soak period complete (recommended: 2-4 weeks)

STAGE 5 — PRELOAD (deliberate final decision, slow to reverse)
Decision criteria:
[ ] We have confirmed first-visit protection is required for our user population
[ ] We accept that preload removal is slow (potentially 1+ year for full propagation)
[ ] We accept the includeSubDomains constraint applies to all future subdomains too
[ ] Rollback cost documented and acknowledged by: _______________
Header to deploy:
  Strict-Transport-Security: max-age=<submission-minimum>; includeSubDomains; preload
  NOTE: Verify current max-age minimum at the preload submission site before deploying.
Deployed on: ___________
[ ] Submitted to preload list on: ___________
[ ] Preload entry confirmed in browser list (may take weeks to months)

FIRST-VISIT GAP NOTE:
Stages 1–4 do not protect first-time visitors or users whose HSTS entry has expired.
During this gap, SSL stripping remains a theoretical risk. For most applications this
is an acceptable residual risk. Stage 5 (preload) is the only full mitigation.
Document whether this risk is accepted or whether preload is required:
  Decision: ____________________________________________
  Accepted by: _________________________________________
```

---

## Pitfalls

**Pitfall 1: Adding `includeSubDomains` before every subdomain is HTTPS-ready.**
The tell: a subdomain goes unreachable after the HSTS change is deployed. Users and internal services attempting to reach `old-app.example.com` or `legacy.internal.example.com` over HTTP get a connection failure, because the browser refuses to send the request and there is no HTTPS server there to connect to.
Fix: Do the subdomain audit in Stage 0 and again in Stage 4. List every subdomain explicitly. If even one cannot serve HTTPS, either migrate it before adding `includeSubDomains` or decommission it. There is no partial `includeSubDomains`.

**Pitfall 2: Jumping straight to a long `max-age` without a soak period.**
The tell: you deploy `max-age=31536000` (one year) on day one, immediately discover that your CDN has an HTTPS misconfiguration on one edge region, and your users in that region cannot reach your site for the duration of the `max-age` — because their browsers refuse to try HTTP and the HTTPS endpoint is broken.
Fix: Start short. A `max-age` of 300 (five minutes) or 3600 (one hour) commits you to nothing meaningful while still giving you production signal that the HSTS header is being delivered correctly and that HTTPS is solid everywhere. Lengthen in stages after clean soak periods. A short `max-age` with a problem costs hours. A long `max-age` with a problem costs months.

**Pitfall 3: Submitting to the preload list without understanding rollback.**
The tell: six months after preloading, you acquire a small legacy service that only runs HTTP on a subdomain of your preloaded domain. You cannot migrate it quickly. You submit for removal from the preload list. The removal is processed, but it ships in a future browser release and propagates to users gradually. Users on older browser installs continue to have the preload entry for a year or more. The legacy service remains unreachable to them.
Fix: Treat preload submission as a one-way door and document it as such. The decision must be made deliberately, with explicit sign-off, and future engineers on the project must be able to find and understand it. Before submitting, confirm that `includeSubDomains` can be maintained indefinitely across all current and plausible future subdomains.

**Pitfall 4: Ignoring mixed content after deploying HSTS.**
The tell: the browser console shows warnings like "Mixed Content: The page at 'https://example.com' was loaded over HTTPS, but requested an insecure resource." Your HSTS header is set. Your HTTPS redirect is working. But an analytics tag, a widget, or an image is being loaded over `http://` from a third party. An active resource loaded this way can execute attacker-controlled code on your "secure" page.
Fix: Mixed content audit is not a one-time step. It needs to be repeated whenever third-party scripts are added or updated, whenever content migrations happen, and whenever new page templates are deployed. Automate it as part of your deployment pipeline if possible.

**Pitfall 5: Assuming HSTS protects the very first visit.**
The tell: you have HSTS deployed with a long max-age and you believe your site is fully protected against SSL stripping. A new user visits for the first time. Their browser has no HSTS entry. Their first HTTP request goes out plain. An attacker on their network intercepts it. HSTS did nothing for this user on this visit.
Fix: Understand the first-visit gap and document it explicitly in your posture assessment. For most applications, this is an acceptable residual risk — the vast majority of your users are returning users with a valid HSTS entry. For applications that require first-visit protection for new users, preload is the only technical mitigation available.

**Pitfall 6: Serving the HSTS header over HTTP.**
The tell: your redirect server emits `Strict-Transport-Security` on the `301` response that goes out over plain HTTP. This header is ignored by browsers — a browser only processes HSTS from a valid HTTPS response. But it signals a misunderstanding in your configuration: if you are emitting HSTS on HTTP responses, your configuration may not be doing what you think.
Fix: Confirm that the HSTS header appears only on HTTPS responses. It should be present on every HTTPS response (so the timer refreshes on regular visits), but it is meaningless and slightly confusing when present on HTTP responses. Check your reverse proxy, CDN, and application configuration separately to make sure the header is being applied at the HTTPS layer.

---

## Terms used

- **HTTPS** — HTTP carried over TLS, providing an encrypted, integrity-checked, identity-verified channel; the floor every other security control stands on.

- **TLS** — The protocol underneath HTTPS that provides confidentiality, integrity, and server identity; specific versions and cipher suites must be verified against current guidance — the guidance changes as weaknesses are found.

- **Confidentiality / integrity / server identity** — The three guarantees TLS provides: the conversation is encrypted so observers cannot read it, tampering is detectable so observers cannot quietly rewrite it, and the certificate proves you reached the real host rather than an imposter.

- **Certificate** — A signed document binding a host to a public key, validated up a chain of trust to a trusted certificate authority, proving server identity. Certificates expire and must be renewed.

- **HSTS (Strict-Transport-Security)** — A response header instructing the browser, after a successful HTTPS response, to refuse plaintext connections to this host for `max-age` seconds and automatically upgrade any HTTP attempts to HTTPS.

- **max-age** — The HSTS directive specifying the duration in seconds the browser remembers to enforce HTTPS for a host. The clock resets each time a fresh HSTS response is received.

- **includeSubDomains** — An HSTS directive extending the HTTPS-only commitment to every subdomain of the registered host. All-or-nothing: it cannot be scoped to specific subdomains.

- **preload** — An HSTS directive signaling that the domain has opted into inclusion on the browser's shipped HSTS preload list, so that even first-time visitors are protected before any server is contacted. Removal from the list is slow.

- **SSL stripping / downgrade attack** — A network attack in which the attacker intercepts the user's initial plain HTTP request, forwards it to the real server over HTTPS, and relays a plain HTTP response back, preventing the user's browser from ever seeing the redirect to HTTPS. HSTS defeats this by refusing to send the initial HTTP request in the first place.

- **Mixed content** — Loading HTTP subresources (scripts, images, stylesheets, API calls) on an HTTPS page. Active mixed content like scripts can be intercepted and rewritten by a network attacker, undermining the HTTPS posture even when HSTS is correctly deployed.

- **MITM (man-in-the-middle)** — An attacker positioned on the network path between a client and a server who can read or alter traffic that is not encrypted and integrity-protected. HTTPS with HSTS removes the attacker's ability to position themselves against a returning browser.

- **Residual risk** — The risk that genuinely remains after a control is applied. HSTS's first-visit gap is a residual risk — named honestly and either accepted or closed with preload.

- **Posture** — The complete set of security controls treated as one coherent system. HSTS is one layer of the transport posture; it does not stand alone.

---

## Going deeper

**Read:** The HSTS specification (RFC 6797) is readable for a standards document and explains the exact browser behavior in detail. The HSTS preload list project's website explains submission requirements and the removal process in plain language — read the removal section before submitting, not after.

**Practice:** Take one real project or sandbox site through Stages 1 and 2 of the rollout plan above. Open the browser's network tab on a fresh incognito window and watch the header appear. Then close the incognito window, open a new one, and type `http://` before the domain — watch the browser silently upgrade the request before it leaves the machine. Then reduce the max-age to something short, wait for it to expire (or clear the HSTS entry in browser settings), and observe the difference.

**Also practice:** Install a browser's HSTS inspector (most browsers expose the HSTS registry at a diagnostic URL) and look at which domains are already preloaded. Notice how major banks, government services, and large consumer platforms appear. Consider why those organizations made the preload decision.

**Bridge to Rung 4 — Clickjacking and Framing Control:** HSTS ensures the encrypted channel to your server is trustworthy. But once your page loads in the user's browser, there is another class of attack that operates entirely inside the browser, at the page level: an attacker's page loads your page in an invisible iframe, overlaid on top of a deceptive interface, and tricks the user into clicking buttons on your page that they cannot see. The browser has your page, your session, your authenticated controls — and is being manipulated into using them against the user's intent. The next lesson covers how to close that attack surface with framing controls: `frame-ancestors` and `X-Frame-Options`.
