# Security Headers & Transport Hardening: Tools

> The staff engineer's instrument panel for this layer — how you *see* what your server tells the browser, prove the posture is real, and catch a regression before a user does.

This domain has a peculiar property: the whole control surface is a few lines of text emitted above a response body, yet you can stare at your code for an hour and still not know what the browser actually received. The tools here all exist to close that gap — between what you *think* you're sending and what is genuinely on the wire, interpreted by a real browser, against a real TLS stack. If [concepts.md](./concepts.md) taught you what each header *means*, this page is about the instruments that tell you whether it's *there and working*. Nothing below invents flags: where exact syntax shifts between versions, the capability is described in prose so you can confirm it against current docs rather than trust a memorized incantation.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Browser DevTools — Network panel | "What headers did the browser *actually* receive on this exact response, and did it act on them?" | First look, always. Reading the response the way rung 1 teaches. |
| Browser DevTools — Console & Security/Issues | "Did the browser *block* something, and why — CSP violation, mixed content, blocked frame, CORS refusal?" | When a page half-loads, a script silently didn't run, or a fetch failed cross-origin. |
| `curl -I` / `curl -sD -` | "What does the origin emit to a non-browser client, without cache or extension interference?" | Scripting a check, diffing environments, confirming the *server* not the CDN sets a header. |
| securityheaders.com (Scott Helme) | "What's my at-a-glance header grade and what's missing?" | A fast external sanity check on a public URL; a shareable score for a ticket. |
| Mozilla Observatory | "How does my full posture score against a maintained best-practice ruleset?" | Periodic audit, before/after a hardening sprint, onboarding an unfamiliar service. |
| Google CSP Evaluator | "Is this CSP actually strong, or does it just look busy?" | Any time you write or inherit a Content-Security-Policy and need to know what it truly stops. |
| CSP report / `report-to` endpoint | "What would this policy break in production, on real users, right now?" | Rolling out or tightening a CSP without breaking the app. The single most important instrument here. |
| testssl.sh / SSL Labs (Qualys) | "Is the TLS floor under all these headers actually sound?" | Rung 9 work — protocol/cipher/cert posture, expiry, chain problems. |
| CI header assertion (your own) | "Did a deploy silently drop or weaken a header?" | Continuously. The staff move: make the posture a tested invariant, not a hope. |

## Core tools, deeply

### Browser DevTools — the Network panel

**What it is.** The ground truth. Every other tool is a convenience layered over the one fact that matters: what the browser received and how it interpreted it. Open DevTools, select Network, reload, click the main document request, and read the Response Headers section.

**How a staff engineer actually uses it.** Not "is the header present" — that's the tutorial. You read the *whole set as a system* and cross-check it against intent: is `Strict-Transport-Security` on the response that was actually served over HTTPS (it's ignored over plaintext, so seeing it on an `http://` response tells you nothing)? Is the CSP on the *document* response, not just some sub-resource? Is `Set-Cookie` carrying `Secure; HttpOnly; SameSite` the way the policy says, and is it on the response you think sets the session? You also watch *which layer* set each header — DevTools shows you the response after the CDN, so a header present here but absent in `curl` straight to origin means the edge is adding it, which matters enormously when you're reasoning about who owns the posture (rung 10).

**One power move.** Turn on "Disable cache" and reload, then compare the first (uncached) navigation against a warm one. HSTS, CSP nonces, and cache-varying headers behave differently on first vs. repeat visit, and the first-visit case is exactly the gap that bites (the HSTS pre-preload window, the nonce that must be fresh per response). Watching both states catches bugs that a single reload hides.

**Its blind spot.** It shows you *this* browser, *this* version, with *your* extensions and *your* already-primed HSTS state. It cannot tell you what a first-time visitor on a different browser sees, and a browser that has already cached your HSTS policy will happily upgrade a request even if the header stopped being sent weeks ago. DevTools shows behavior, not always the cause of the behavior.

### Browser DevTools — Console, Security, and Issues

**What it is.** The other half of the browser as an instrument: not what was sent, but what the browser *refused to do* and why. CSP violations, mixed-content blocks, blocked framing, and CORS refusals all surface here as specific messages.

**How a staff engineer actually uses it.** When a page loads but something is subtly wrong — an analytics beacon never fires, a third-party widget is blank, a button does nothing — you don't guess, you read the Console. A CSP violation names the exact directive and blocked URI, which turns "the page is broken" into "`script-src` is missing this CDN." For CORS, the browser's error message is precise about whether the failure was a missing `Access-Control-Allow-Origin`, a credentials mismatch, or a failed preflight — and reading it correctly saves you from the classic mistake of "fixing" CORS on the server that isn't the problem.

**One power move.** When debugging CORS, look at whether a *preflight* `OPTIONS` even happened and what it returned, separately from the actual request. Half of all "CORS is broken" incidents are a preflight the server answers wrong (or with a redirect, which browsers won't follow for preflight) while everyone stares at the main request.

**Its blind spot.** The Console tells you the browser blocked something; it does not tell you whether blocking was *correct*. A CSP report of a blocked inline script might be a real attack the policy just stopped — working as intended — or your own analytics you forgot to allow. The message is identical. Judgment, not the tool, decides which.

### `curl` (header dump: `-I` for HEAD, `-sD -` to dump headers)

**What it is.** A browserless HTTP client that shows you exactly what an origin returns, with no cache, no extensions, no service worker, no HSTS memory clouding the picture.

**How a staff engineer actually uses it.** As the tie-breaker when DevTools and reality disagree. Because `curl` talks straight to whatever host you point it at, it's how you answer "does *origin* set this header, or does the CDN?" — hit the origin directly and hit the public URL and diff the two. It's also how you check environments a browser can't easily reach (an internal service, a specific pool member) and how you build the assertion that later becomes a CI check. You follow redirects deliberately, not by default: seeing the `301`/`302` from `http://` to `https://` *as its own response* is how you confirm the redirect exists and that HSTS rides on the HTTPS response after it, not the redirect.

**One power move.** Send a forged `Origin` header on a request and read back the `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials`. If the server reflects your arbitrary origin *and* allows credentials, you've reproduced the catastrophe from rung 5 in one command — the single highest-value probe in this entire domain, because that misconfig silently exfiltrates authenticated user data and no page looks broken.

**Its blind spot.** `curl` is not a browser. It will not enforce CSP, will not honor HSTS, will not run the same-origin policy — it happily fetches and shows you everything. So it proves what the *server sends* but never what a *browser does* with it. A header can be perfectly present in `curl` and still be ineffective because the value is wrong for how browsers interpret it.

### securityheaders.com and Mozilla Observatory

**What they are.** Hosted external scanners that fetch your public URL and grade the header posture against a maintained ruleset — securityheaders.com for a fast letter grade on the header set, Observatory for a broader, scored audit.

**How a staff engineer actually uses them.** As a *starting* signal and a *communication* device, never as the definition of done. The grade is useful for two things: catching an obvious omission you'd be embarrassed by, and giving a non-specialist stakeholder a number that moves when you do the work. You read *past* the grade — an A that was earned by adding a header that does nothing on current browsers is worse than a B that reflects a real, tuned CSP. You use them on the public edge because that's what they can reach; internal services need your own checks.

**One power move.** Run the scan *before* and *after* a hardening change and attach both to the ticket. The delta is the evidence, and it also catches the case where "adding" a header at one layer silently got stripped at another.

**Their blind spot.** They grade *presence and shape*, not *correctness for your app*. A scanner cannot know that your CSP allows a host that shouldn't be trusted, that your CORS allow-list is missing a legitimate partner, or that your `frame-ancestors` is too tight for a page meant to be embedded. High grades on a policy that's wrong for your application are the seductive failure mode.

### Google CSP Evaluator

**What it is.** A tool that parses a Content-Security-Policy and flags the ways it's weaker than it looks — `'unsafe-inline'`, overly broad host allow-lists, missing `object-src`/`base-uri`, and reliance on host allow-listing that a known bypass defeats.

**How a staff engineer actually uses it.** Every time you write, inherit, or review a CSP. The whole point of rung 7 is that a busy-looking policy stuffed with `'unsafe-inline'` is theater; the Evaluator makes that visible mechanically. You paste the policy and read *why* each directive is rated as it is, which trains the judgment to author nonce/hash-based policies instead of host lists.

**One power move.** Run it against a *third party's* published CSP (or an older version of your own) and predict what it stops before reading the verdict. Being able to read someone else's policy and state precisely what it prevents, what it merely appears to prevent, and what it ignores is the expert skill rung 7 is aiming at — this tool is how you rehearse it.

**Its blind spot.** It evaluates the policy string in isolation. It cannot see that your nonces are actually being applied per-response (a static or reused nonce is as good as none), that your reporting endpoint is wired up, or that the policy matches how your app really loads resources. A strong-looking policy with broken nonce plumbing scores well and protects nothing.

### The CSP violation report endpoint (`report-to` / reporting)

**What it is.** Not a third-party product but a capability you stand up: a reporting destination the browser POSTs to when a policy *would have* blocked something. Paired with `Content-Security-Policy-Report-Only`, the browser enforces nothing and just tells you what it would have done.

**How a staff engineer actually uses it.** This is the single most important instrument in the domain, because it's the only one that tells you what a policy will do to *real production traffic* before you enforce it. You deploy report-only first, let real users generate the full map of every inline handler, third-party widget, and beacon your app actually uses, and read the reports to shape the policy — then flip to enforcing with confidence instead of hope. After enforcement, you keep collecting: reports let you tell the difference between a policy breaking real users (tighten more carefully) and a policy blocking real attacks (working exactly as designed).

**One power move.** Keep report-only running *alongside* an enforcing policy, one notch tighter than what you enforce. It becomes a permanent early-warning channel: you see the effect of the next tightening step on live traffic before you commit to it, turning every future ratchet into a measured move rather than a gamble.

**Its blind spot.** Reports are noisy and lie by omission. Browser extensions, injected content, and buggy clients generate violation reports that are not your bug, and you'll drown if you treat every report as actionable. And the absence of reports is not proof of safety — it may mean that code path just wasn't exercised yet.

### testssl.sh and SSL Labs (Qualys) — the transport floor

**What they are.** TLS-focused scanners that inspect the transport your headers ride on: protocol versions offered, cipher categories, certificate validity and chain, expiry, and known configuration weaknesses.

**How a staff engineer actually uses them.** At rung 9's altitude — because a flawless header posture on weak TLS is a deadbolt on a paper door. You use them to confirm the encrypted floor is sound *before* you lean on HSTS (which is meaningless without it) and to catch the boring, self-inflicted outage of a certificate about to expire. testssl.sh runs locally against internal hosts a hosted scanner can't reach; SSL Labs gives the authoritative public-edge grade.

**One power move.** Wire certificate-expiry checking into monitoring so a cert renews or alarms *long* before it lapses. Expiry is the single most common TLS incident and the most preventable — the staff move is that it never surprises you.

**Their blind spot.** They assess the transport, not the application. Perfect TLS says nothing about whether your CORS is reflecting origins or your CSP is theater. And specific "good" protocol versions and cipher names shift over time — read the tool's current guidance, don't hard-code last year's answer.

## Choosing under pressure — which tool first

- **"A header I expect isn't taking effect."** Browser Network panel first, on the exact response, over the exact scheme it applies to. Then `curl` straight to origin to see if the header dies between origin and edge. Comparing those two locates the problem in one or two moves.
- **"CORS is broken" (or worse, suspected too-open).** Console for the precise browser refusal *and* to confirm whether a preflight happened; then `curl` with a forged `Origin` to see exactly what the server allows. The forged-origin probe also catches the far more dangerous inverse — a policy that's too *open* — which no error message will ever surface for you.
- **"We need to turn on / tighten a CSP without breaking the app."** Report-only mode with a live reporting endpoint, always first. Shape the policy from real traffic, run it through CSP Evaluator to confirm it's genuinely strong, then enforce. Never flip straight to enforcing from a policy you reasoned about at your desk.
- **"Is our overall posture actually sound?"** Observatory / securityheaders.com for the header breadth, CSP Evaluator for the CSP specifically, and testssl.sh/SSL Labs for the transport floor underneath — three instruments because the posture is three layers and a single grade hides which one is weak.

## Setup that pays rent

The staff move is that the incident is never the time to add the instrument. You wire these in while it's calm, so that when something breaks the evidence already exists.

- **A reporting endpoint, standing, before you need CSP.** Stand up the violation-report destination and keep a report-only policy flowing on production long before you intend to enforce anything. When you finally tighten, you already have weeks of real-traffic data instead of starting blind mid-incident.
- **Header assertions in CI.** Make the posture a tested invariant: a check on every deploy that the expected headers are present with the expected shape, and a lint that fails the build on the known-fatal patterns — a CSP weakened with `'unsafe-inline'`, a CORS rule that reflects origins, a session cookie missing `Secure`/`HttpOnly`/`SameSite`. This converts "someone will eventually forget" (the exact failure rung 10 is built to prevent) into a red build.
- **Certificate and TLS monitoring.** Automated certificate management plus expiry alerting, so renewal is boring and never an outage. Periodic external TLS scanning so a regressed protocol/cipher posture is caught before a user meets it.
- **A saved baseline of the current posture.** Capture the full header set and TLS scan for each service now, checked in, so that when something changes you can diff against a known-good instead of arguing from memory about what it "used to" send.
- **Know which layer owns each header.** Document, per service, whether each header comes from origin, framework middleware, or the edge/CDN. During an incident this map is the difference between fixing the header in seconds and chasing it through three systems — and it's exactly the inventory that lets rung 10's shared-default layer exist at all.

## See also

- [Debugging at Staff Level](./debug.md) — when the posture is wrong and you have to find out why, fast.
- [Concepts ladder](./concepts.md) — what each header means and the dependency order to learn them in.
- [Dictionary](./dictionary.md) — every term on one page.
- [../owasp-top-10/_index.md](../owasp-top-10/_index.md) — the attack classes these headers blunt, from the attacker's side.
- [../web-auth/_index.md](../web-auth/_index.md) — the sessions and cookies the transport floor protects.
- [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md) — the transport the whole posture rides on.
