# L05 — Attacking Your Own Running App: DAST

One-line: Automated black-box testing against a live app finds what static analysis structurally can't see.

## Intuition

SAST is a building inspector reading the blueprints. It can tell you a load-bearing wall is missing a stud, that a wire is under-gauge, that a pipe was routed through a wall it shouldn't touch — all without ever visiting the site. DAST is different: it's a locksmith who shows up at the finished building at night and tries every door, every window, every vent. It doesn't know or care what the blueprints say. It only cares what's actually reachable, right now, from outside, with nothing but the building's exterior to work with.

That distinction matters because some classes of vulnerability are structurally invisible to a tool that only reads source:

- A misconfigured reverse proxy that strips the `Authorization` header on retries, silently letting requests through as anonymous.
- A session cookie that's missing `Secure` and `HttpOnly` because of a deploy-time config flag, not a code path.
- An API gateway that enforces auth on `/api/orders` but not on the identical route behind a trailing slash, `/api/orders/`.
- A business-logic flaw where changing `quantity=-1` in a checkout request produces a negative charge and a positive account credit.

None of these live in a single function you could grep for. They emerge from the running system: its config, its middleware chain, its deployed topology, the actual bytes going over the wire. DAST is the category of testing built to see exactly that — it sends real HTTP requests at a real running instance and judges the app purely by what comes back, the same vantage point an external attacker has on day one, before they've seen a single line of your code.

The trade a team makes for that vantage point: DAST can't tell you *why* something is broken (no file, no line number, no stack trace pointing at the bug), and it can only find what it can reach. Coverage is bounded by the crawler's map of the app, not by the app's actual surface area. Lesson 2 covered SAST's failure mode (structurally-blind-but-precise); this lesson is its mirror image (structurally-sighted-but-shallow).

## What's actually happening

A DAST scan is two phases bolted together: **map the attack surface**, then **attack it**.

**Phase 1 — surface mapping (crawling / spidering).** The scanner acts like a browser with no fixed itinerary. It requests the seed URL, parses the response for links, forms, and script-referenced endpoints, follows them, and repeats — building a graph of every URL, parameter, header, cookie, and form field it can find. Modern scanners supplement this with:

- **OpenAPI/Swagger or GraphQL introspection import** — instead of guessing, hand the scanner your API spec directly so it knows every route and parameter type without discovery.
- **Traffic-driven seeding** — point a proxy at a manual click-through or an existing Playwright/Selenium test suite, and the scanner builds its map from real recorded traffic instead of link-following (essential for JS-heavy single-page apps where a classic spider sees an empty `<div id="root">`).

Everything found in this phase is the **attack surface**: the enumerated set of entry points where untrusted input crosses into the app. This is the same concept whether you're doing DAST, threat modeling, or incident response — it's just that DAST is the only technique in this ladder that discovers it empirically, by touching it, rather than by reading a diagram or the source.

**Phase 2 — active attack.** For every entry point found, the scanner substitutes known-bad payloads for legitimate values and inspects the response for an **oracle** — a signal that the payload did something it shouldn't have:

| Vulnerability class | Payload example | Oracle (what confirms it) |
|---|---|---|
| Reflected XSS | `<script>alert(1)</script>` in a query param | Payload echoed back unescaped in HTML response body |
| SQL injection | `' OR '1'='1`, `'; WAITFOR DELAY '0:0:5'--` | DB error string in response, or a 5-second response delay (time-based blind) |
| SSRF | URL param set to `http://169.254.169.254/latest/meta-data/` | Cloud metadata contents reflected back, or scanner's own callback server receives a hit (out-of-band) |
| Path traversal | `../../../../etc/passwd` in a file param | `root:x:0:0:` appears in response |
| IDOR / BOLA | Swap `id=1001` for `id=1002` under the same session | A different user's record returned with 200, not a 403/404 |
| Open redirect | `?next=https://evil.example.com` | 3xx response with attacker domain in `Location` header |
| XXE | Malicious `<!DOCTYPE>` in an XML body | External entity content reflected, or OOB callback fires |

Passive checks run alongside without injecting anything destructive: missing security headers (`Content-Security-Policy`, `Strict-Transport-Security`), verbose error stack traces, cookies missing `Secure`/`HttpOnly`/`SameSite`, server version banners. These are cheap, safe to run against anything including production, and catch a surprising fraction of real findings — this is why every serious scan runs a passive pass before it ever fires an active payload.

**What a "finding" actually is.** A raw scanner alert is not a finding until it's classified. The two axes every finding needs:

- **CWE (Common Weakness Enumeration)** — *what kind* of bug this is, structurally. CWE-79 is Cross-Site Scripting, CWE-89 is SQL Injection, CWE-639 is Authorization Bypass Through User-Controlled Key (the formal name for IDOR), CWE-918 is SSRF. This is the taxonomy; it's what lets you say "we've had 40 CWE-79 findings this quarter" and mean something comparable across a hundred different endpoints.
- **CVSS (Common Vulnerability Scoring System)** — *how bad* this specific instance is, on a 0–10 scale, computed from a vector of metrics: Attack Vector (network vs local), Attack Complexity, Privileges Required, User Interaction, and Impact to Confidentiality/Integrity/Availability. Two findings with the same CWE can land at wildly different CVSS scores depending on what's actually reachable — an XSS in an internal admin tool behind SSO is not the same severity as the identical payload on a public signup form.

CWE tells you the shape of the bug; CVSS tells you how loudly to yell about it. Every finding in this lesson's artifact gets both.

## The workflow

1. **Define scope.** Pick the target explicitly — a staging URL, never production for active scans (see Pitfalls). Set include/exclude rules so the scanner doesn't wander into a third-party payment iframe or a marketing CMS you don't own. Scope creep is the single most common way a DAST run turns into an accidental outage.
2. **Provision a scanner identity.** Create a dedicated, low-privilege test account the scanner will authenticate as. Never point a scanner at a shared or personal account — active scans mutate state (create orders, send emails, reset passwords) and you want that blast radius contained and attributable.
3. **Wire up authentication.** This is where most DAST setups actually fail (see Pitfalls) — script the login flow (form POST, OAuth exchange, or a bearer token fetch) so the scanner can re-authenticate mid-scan when its session expires.
4. **Passive scan first.** Crawl and observe without attacking. Fix the free stuff (headers, cookie flags, verbose errors) before spending active-scan budget on it.
5. **Active scan.** Run the injection phase against the mapped surface, scoped to the vulnerability classes relevant to your stack (skip SQLi checks against an app with no SQL database, skip XXE if you don't parse XML anywhere).
6. **Triage.** Every raw alert gets manually confirmed before it's a finding — reproduce it by hand, classify CWE, score CVSS, and only then does it go into a ticket. Un-triaged scanner output is noise, not a security posture (L09 owns this in depth).
7. **Re-scan to close the loop.** After a fix ships, re-run the same scan against the same target and confirm the specific finding no longer reproduces — don't just trust that the code changed; DAST is black-box, so verification has to be black-box too.

## Produce the artifact

**Part 1 — authenticated DAST scan configuration against staging.**

This is an OWASP ZAP Automation Framework config (`zap-staging.yaml`), the free, widely-used reference DAST tool. It scripts login against staging, restricts scope to the app's own domain, runs passive-then-active, and emits a report.

```yaml
env:
  contexts:
    - name: "staging-app"
      urls:
        - "https://staging.internal.example.com"
      includePaths:
        - "https://staging.internal.example.com/.*"
      excludePaths:
        - "https://staging.internal.example.com/logout.*"
        - "https://staging.internal.example.com/static/.*"
      authentication:
        method: "script"
        parameters:
          script: "scripts/login-bearer.js"
          scriptEngine: "ECMAScript / JavaScript"
      sessionManagement:
        method: "headers"
        parameters:
          Authorization: "Bearer {%token%}"
      users:
        - name: "dast-scanner-lowpriv"
          credentials:
            username: "dast-scanner@example.com"
            password: "$DAST_SCANNER_PASSWORD"   # injected from CI secret store, not committed
  parameters:
    failOnError: true
    progressToStdout: true

jobs:
  - type: passiveScan-config
    parameters:
      maxAlertsPerRule: 10

  - type: spider
    parameters:
      context: "staging-app"
      user: "dast-scanner-lowpriv"
      maxDuration: 10   # minutes — bound crawl time in CI

  - type: passiveScan-wait
    parameters:
      maxDuration: 5

  - type: activeScan
    parameters:
      context: "staging-app"
      user: "dast-scanner-lowpriv"
      policy: "staging-safe"   # excludes destructive/DoS-style tests; see note below
    excludePaths:
      - ".*\\/api\\/v1\\/account\\/delete.*"
      - ".*\\/api\\/v1\\/billing\\/charge.*"

  - type: report
    parameters:
      template: "traditional-json"
      reportDir: "reports/"
      reportFile: "dast-staging-{{yyyy-MM-dd}}"
```

Notes that matter more than the YAML itself:

- The `staging-safe` active scan policy explicitly disables scan rules known to be destructive (e.g., ones that hammer rate-limited endpoints or send account-deletion-shaped payloads) — a stock "attack everything" policy against an app with real side effects (email sends, webhook fan-out) will cause real damage.
- `excludePaths` under the active scan job is a second, belt-and-suspenders guard on top of the destructive-rule exclusion — endpoints with irreversible side effects get hard-excluded by URL regardless of policy.
- The login script (`login-bearer.js`) is checked into the repo; the password is not. CI injects `$DAST_SCANNER_PASSWORD` from the secrets manager at scan time (see L04 — this credential is subject to the exact same rotation and no-hardcoding rules as any other secret).
- `maxDuration` bounds are set explicitly so a hung crawl doesn't eat the whole CI job budget — see shift-left placement note in Going Deeper.

**Part 2 — findings write-up for one confirmed issue, with a reproducible curl request.**

```markdown
## Finding: IDOR on order retrieval endpoint

- CWE: CWE-639 (Authorization Bypass Through User-Controlled Key)
- CVSS 3.1: 6.5 (Medium) — AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N
- Endpoint: GET /api/v1/orders/{orderId}
- Environment: staging.internal.example.com (confirmed 2026-06-30)
- Discovered by: ZAP active scan (staging-safe policy), manually confirmed

### Description
`GET /api/v1/orders/{orderId}` returns the full order object — including
shipping address, last four of the payment card, and email — for any
authenticated user, regardless of whether that order belongs to them.
The endpoint checks that a valid session exists but never checks that
`session.userId == order.ownerId`.

### Reproduction
Authenticated as user A (a dedicated test account), request an order
known to belong to user B:

    curl -s -X GET 'https://staging.internal.example.com/api/v1/orders/48213' \
      -H 'Authorization: Bearer <userA_session_token>' \
      -H 'Accept: application/json'

Observed response (200 OK):

    {
      "orderId": 48213,
      "ownerId": "user_B_9f21",
      "email": "userb@example.com",
      "shippingAddress": "119 Birch St, Apt 4, Denver CO 80202",
      "cardLast4": "4242",
      "total": 214.50
    }

User A's token has no relationship to order 48213 or user_B_9f21 — this
should return 403. Sequentially incrementing `orderId` across 50 values
returned 47 other users' orders (spot-checked, not scanned in bulk on
staging to avoid noisy load — see Pitfalls).

### Impact
Any authenticated user can enumerate `orderId` and read every other
customer's name, address, and partial card number. No write access
confirmed (PATCH on the same endpoint correctly returns 403 for a
non-owned order) — this finding is read-only disclosure, which is why
Integrity and Availability are scored None.

### Suggested fix
Add an ownership check in the order-retrieval handler:
`if (order.ownerId !== session.userId) return 403`. Add a regression
test asserting this exact scenario (user A requesting user B's order
ID returns 403, not 200) so this can't silently regress.

### Status
Filed as SEC-1842, severity Medium, SLA 30 days per remediation policy.
```

## Pitfalls

- **Scanning production with an active policy.** Active scans inject real payloads — SQLi probes can write garbage rows, XSS probes can trigger real outbound emails if reflected into a notification template, and a full active scan can look indistinguishable from a fraud attack to downstream systems (rate limiters, WAFs, even law enforcement integrations). Active DAST runs against staging. Only passive/header checks are safe to point at production.
- **Auth drift mid-scan.** The scanner's session expires 20 minutes into a 90-minute crawl, silently downgrades to unauthenticated requests, and the crawl "completes successfully" — except three-quarters of the app was scanned as an anonymous user. The report shows zero findings behind login and nobody notices, because a clean report looks identical to a report that never reached the interesting parts. Fix: script-based re-authentication (as in the config above), and alert if the percentage of 401/403 responses spikes mid-run.

```mermaid
sequenceDiagram
    participant Scanner
    participant App
    Scanner->>App: POST /login, scanner credentials
    App-->>Scanner: session token
    Scanner->>App: GET /orders, with token
    App-->>Scanner: 200 OK
    Note over Scanner,App: 20 minutes into a 90-minute crawl
    App-->>Scanner: session expires
    Scanner->>App: GET /admin/settings, stale token
    App-->>Scanner: 401 Unauthorized
    Note over Scanner: naive crawler logs this as "endpoint rejects the input,"<br/>not "my session died" — scans the rest of the app as anonymous
```
*A clean-looking report and a report that silently stopped being authenticated look identical unless something watches the 401/403 rate mid-crawl.*
- **CSRF tokens and one-time nonces break naive crawlers.** A scanner that fills out a login form once and reuses the same CSRF token on every subsequent POST will get rejected by the app's own CSRF protection — and some scanners silently treat that rejection as "endpoint doesn't accept this input" rather than "my token is stale," undercounting real findings. Use a scripted auth handler that fetches a fresh token per request, not a static form-fill.
- **False positives from a WAF or CDN in front of staging.** The scanner attacks the WAF's block page, not your app — a 403 with a generic "blocked" HTML body can get flagged as a reflected-XSS finding because the scanner's own payload appears in the WAF's diagnostic response. Either scan an internal, un-fronted target, or explicitly allowlist the scanner's IP/user-agent at the WAF so it's actually reaching the app.
- **JS-heavy SPA coverage gaps.** A classic link-following spider against a React/Vue SPA sees one HTML shell and nothing else — every route the client renders after JS execution is invisible. Traffic-driven seeding (proxy-recorded clicks, or feeding it your Playwright suite's network log) or a headless-browser-based crawler is required, otherwise the "scan" only ever covers the login page.
- **Alert fatigue from unfiltered output.** A default policy against a mid-size app easily produces hundreds of raw alerts, the overwhelming majority informational (missing header, cookie flag, banner disclosure) rather than exploitable. Shipping that raw list to engineers as-is trains them to ignore DAST output entirely. Triage down to confirmed, CVSS-scored findings before anything reaches a ticket queue — this is the whole subject of L09.
- **Rate limits and self-inflicted denial of service.** An active scan with no throttling can send thousands of requests a minute at a staging environment sized for a fraction of that, taking it down for everyone else using it, or tripping a third-party API's rate limit from a shared staging integration (e.g., a sandboxed payment provider) and burning the team's quota for the day.
- **Treating a clean report as "no vulnerabilities."** DAST coverage is strictly bounded by what the crawler reached and what payload library it ran. Business-logic flaws — negative-quantity checkout, race conditions on a "redeem coupon" endpoint, price manipulation via a hidden form field a generic scanner doesn't know is meaningful — are usually invisible to it entirely, because there's no generic payload for "this specific business rule is wrong." A zero-findings DAST report answers "did we find any of the vulnerability classes we know to test for," not "is this app secure." That gap is exactly what manual pentesting (L07) exists to close.

## Terms used

- **Attack surface** — the complete set of entry points where untrusted input can reach the running application: every URL, query param, form field, header, cookie, and API operation. DAST's first phase (crawling) exists specifically to discover this empirically, by touching the live app, rather than by reading a spec or source tree.
- **Dynamic analysis / DAST (Dynamic Application Security Testing)** — automated black-box testing that attacks a running instance of the app over the network, judging it purely by request/response behavior, with no access to or knowledge of source code.
- **Vulnerability class and severity (CWE / CVSS)** — CWE (Common Weakness Enumeration) classifies *what kind* of bug a finding is (e.g., CWE-79 XSS, CWE-639 IDOR); CVSS (Common Vulnerability Scoring System) scores *how severe* a specific instance is on a 0–10 scale from a vector of exploitability and impact metrics. Every DAST finding needs both before it's actionable.
- **Spidering / crawling** — the surface-mapping phase: following links, forms, and (via traffic recording or headless rendering) client-side routes to build a map of everything the app exposes.
- **Passive scan** — observation-only checks (headers, cookie flags, error verbosity) that never send attack payloads; safe to run anywhere, including production.
- **Active scan** — the injection phase: sending known-malicious payloads at every mapped entry point and inspecting the response for exploitation evidence. Has real side effects; staging-only.
- **Oracle** — the observable signal that confirms a payload succeeded (an error string, a response-time delay, a reflected value, an out-of-band callback). Different vulnerability classes need different oracles, which is why blind/time-based SQLi and out-of-band SSRF need different detection techniques than simple reflected XSS.
- **False positive** — a scanner alert that doesn't represent a real, exploitable condition (commonly caused by WAF interference, generic error pages, or a check that doesn't apply to this stack). Distinct from a *finding*, which is a manually confirmed, classified issue.
- **IDOR / BOLA (Insecure Direct Object Reference / Broken Object-Level Authorization)** — CWE-639; an endpoint accepts a user-controlled identifier (an ID in a URL or body) and returns or mutates the referenced object without verifying the requester actually owns or is authorized to access it.

## Going deeper

**Within this guide:**
- [[./L02-reading-a-sast-report.md]] — the source-level counterpart; read this to understand what DAST *doesn't* need to see (line numbers, taint paths) and why the two techniques don't compete, they cover different blind spots.
- [[./L06-instrumented-testing-iast-fuzzing.md]] — IAST instruments the running app from the inside (agent in the runtime) to get DAST's live-traffic coverage with SAST's source-level precision; fuzzing generates the malformed inputs DAST's canned payload library doesn't think to try.
- [[./L07-human-layer-pentesting-red-teaming.md]] — picks up exactly where this lesson's last pitfall leaves off: business logic and multi-step attack chains no automated scanner can reason about.
- [[./L08-wiring-into-the-pipeline.md]] — where in CI/CD an active DAST run belongs (hint: rarely blocking, given scan duration and staging dependency) versus where passive checks can run on every build.
- [[./L09-triage-at-scale-signal-noise-slas.md]] — turning a raw scanner alert list into a triaged, SLA'd findings queue; the discipline this lesson's "Produce the artifact" section did by hand for one finding, at scale.
- [[./L10-architect-org-wide-security-program.md]] — where DAST fits in an org-wide tool portfolio, and how to decide scan cadence and blocking policy across dozens of services.

**Existing corpus:**
- `../owasp-top-10/_index.md` — the vulnerability classes a DAST payload library is built to detect map directly onto this list; useful as a checklist for policy coverage.
- `../web-auth/_index.md` — background on session and token mechanics, needed to understand why scripted authentication (not simple form-fill) is required for scanner login.
- `../security-headers/_index.md` — the passive-scan half of this lesson (missing `CSP`, `HSTS`, cookie flags) is entirely about the concepts in that guide.
- `../cicd-pipelines/_index.md` and `../github-actions/_index.md` — for wiring the scan config in this lesson's artifact into an actual pipeline job.
- `../threat-modeling/_index.md` — attack surface as a design-time concept (what *should* be exposed) versus this lesson's runtime, empirical version (what *is* exposed) — reading both closes the loop.
- `../incident-response/_index.md` — what happens when a DAST finding turns out to already be exploited in the wild rather than caught first.
