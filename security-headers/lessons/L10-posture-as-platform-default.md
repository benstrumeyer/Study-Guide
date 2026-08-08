# Rung 10 — Designing the Header Posture as a Platform Default

> **Make secure the path of least resistance**: stop asking every engineer to remember to lock the door — build the platform so doors lock themselves, and propping one open is the conspicuous, reviewed act.

**Tier:** Master  ·  **Lesson handle:** A secure-by-default posture design memo for one platform covering the shared emitting layer, the reviewed-exception process, CI/scanning guardrails, violation-report triage, and a top-residual-risks list ranked by exploitability × blast radius with one deliberately-omitted control.

---

## Intuition

Picture a hotel. Every room has a lock. The hotel does not rely on each guest remembering to engage the deadbolt before they leave — the latch catches automatically as the door swings shut. If a guest wants to prop their door open, they have to fetch the little rubber wedge from the front desk, sign it out, and walk back to the room. Propping is possible. It is just the conspicuous act, the one that requires deliberate effort and a paper trail.

Now picture the opposite model: every room arrives unlocked and each new guest is handed a laminated card that says "remember to lock your room." Most guests lock it. One doesn't. That one unlocked room is the breach.

That is the exact shape of the problem with per-app security headers. You have written nine lessons climbing toward a coherent, mutually reinforcing posture. Every engineer on your platform now knows that HSTS needs `includeSubDomains`, that `unsafe-inline` guts a CSP, that credentialed CORS must never reflect the incoming origin. The knowledge is there. But knowledge held by individuals is not a control. People get tired. Services get forked. A new team joins and nobody tells them about the laminated card. Six months later one service ships without HSTS, or with a wildcard CORS allow-all, or with a CSP so riddled with `unsafe-unsafe` that it is decoration.

The master-level move is architectural: stop relying on memory and start encoding the posture into the platform itself. The secure configuration becomes a property of infrastructure, not of individuals. Any service that inherits the platform gets correct headers, correct TLS, correct HSTS — for free, by default, without any engineer having to think about it. The effort is front-loaded once, into the shared layer. After that, the effort lives in deviation: if a team wants a looser rule, that is the hard path, the reviewed path, the path with a paper trail.

This is exactly how mature platforms handle secrets (centralized vaults, not per-app .env files), authentication (shared identity middleware, not roll-your-own JWT in every service), and rate limiting (gateway-level policy, not per-app counters). Security headers and TLS configuration belong in the same category. Once you see that, you cannot unsee it.

---

## What's actually happening

### The shared emitting layer

The fundamental shift is choosing where headers originate. In an immature posture, each application sets its own headers — through framework middleware, manual route handlers, or copy-pasted configuration. In a platform posture, there is a shared layer that every service is already behind, and that layer emits the headers on behalf of all services.

What that shared layer looks like depends on your stack. Common candidates:

- **A reverse proxy or edge server** (nginx, Caddy, Traefik, HAProxy) terminating TLS and adding headers before a response reaches the internet. Every service sits behind it. Every service gets the headers.
- **An API gateway** that sits at the perimeter and injects response headers as a policy, regardless of what the backend returned.
- **A CDN edge layer** whose response header rules fire on every origin response before delivery to clients.
- **A shared framework middleware** — if all your services are written in the same language and framework, a single middleware package installed at the organization layer and required by default in every new service. This is the weakest form of "shared layer" because it requires each service to adopt it, but it is still much stronger than leaving it to individual developers.

The ideal is a network-level layer that services cannot bypass even accidentally — a proxy or gateway where the only way a response exits is through the layer that sets the headers. A framework middleware can be forgotten. A mandatory proxy cannot.

```mermaid
flowchart LR
    subgraph Immature["Per-app posture"]
        A1[Service A] -->|sets own headers| C1[Client]
        A2[Service B] -->|sets own headers,<br/>maybe forgotten| C1
    end
    subgraph Platform["Shared-layer posture"]
        B1[Service A] --> L["Shared layer<br/>(proxy / gateway / CDN)"]
        B2[Service B] --> L
        L -->|emits headers for all| C2[Client]
    end
```
*The shift is not adding more headers — it is moving where headers originate.*

This layer performs **TLS termination**: it handles the encrypted connection from the client, decrypts it, and speaks plaintext to backend services on a trusted internal network. Because all TLS negotiation happens here, TLS configuration — protocol versions, cipher suites, certificate management — is also centralized. Sane cipher preferences, modern protocol version requirements, and HSTS are set once and inherited everywhere. When TLS recommendations shift (and they do — verify current guidance against authoritative sources like Mozilla's Server Side TLS guide or the IETF RFCs rather than relying on anything memorized), you update one place.

### The default posture your shared layer should emit

At a minimum the shared layer should emit, on every response, without any per-service action:

- **HSTS** with a `max-age` calibrated to your rollout stage, `includeSubDomains` when your subdomain inventory is clean, and an eventual path toward preload for high-value properties. The shared layer enforces the HTTPS floor for the entire platform.
- **A baseline CSP** — perhaps a report-only policy initially, hardening over time to a real enforcement policy. This baseline may be intentionally permissive at first, with teams tightening per-service. What matters is that it exists and reports violations.
- **`X-Content-Type-Options: nosniff`** — there is essentially no downside and every service should have it.
- **`Referrer-Policy`** — a sensible default like `strict-origin-when-cross-origin` that limits referrer leakage without breaking most analytics.
- **`X-Frame-Options: DENY`** or a `frame-ancestors 'none'` CSP directive as the platform default, with services that genuinely need to be framed opting in through the reviewed-exception process.
- **`Permissions-Policy`** disabling features the platform does not use — again, services that need camera or microphone access go through the exception process.
- **Appropriate CORS headers absent by default.** The platform layer does not emit `Access-Control-Allow-Origin` at all unless the service has a reviewed, configured exception. No CORS header is not an error — it just means the same-origin policy applies, which is the correct default.

The key insight: you are not trying to write a perfect policy once and never touch it. You are trying to establish a floor that is correct for the common case, with the exception process handling the uncommon cases.

### The inversion: making deviation the awkward path

Right now in most engineering organizations, adding a security header is the extra step. The default is nothing; adding protection requires effort. The platform default inverts this. Headers are emitted automatically. **Removing or weakening** a header requires a deliberate act.

What does the exception process look like in practice? It looks like whatever your organization's other change-management processes look like for risky decisions. Concretely:

- A service that needs CORS open to specific external origins submits a configuration change to the shared layer specifying the explicit allow-list of origins. The change goes through code review. Someone who understands CORS reviews it. If credentials are involved, a flag goes up and the review is more careful.
- A service that hosts embeddable widgets needs `frame-ancestors` relaxed. That is a documented exception naming the specific embedding origin, reviewed, and revisited periodically.
- A service with a complex legacy application that needs `unsafe-inline` in its CSP files a known-exception ticket with a plan and timeline for migrating to nonces or hashes.

None of this is bureaucracy for bureaucracy's sake. The point is that weakening is the conspicuous act. When an exception exists, it is visible. When it is visible, it is auditable. When it is auditable, someone notices when it was granted "temporarily" three years ago and never revisited.

```mermaid
flowchart TD
    Start["Service needs a deviation<br/>(e.g., CORS origin, frame-ancestors, unsafe-inline)"] --> Req[Submit exception request]
    Req --> Review{"Reviewed by someone<br/>who understands the risk"}
    Review -->|Rejected| Start
    Review -->|Approved| Doc[Documented, visible exception]
    Doc --> Periodic[Revisited periodically]
```
*Weakening the default is still possible — it is just the conspicuous, reviewed path.*

### Guardrails in the pipeline

Platform defaults handle the happy path. CI guardrails handle regressions. The goal is catching a weakened posture before it ships, not after it is live.

**Header-presence checks** are the simplest guardrail: after a service builds and starts in a test environment, a smoke test makes an HTTP request and asserts that the expected security headers are present in the response. If HSTS is missing, the check fails and the deployment does not proceed. This catches situations where a service somehow bypassed the shared layer, or where a misconfiguration in the shared layer itself caused headers to stop emitting.

**CSP linting** catches policies that exist but have been degraded. A simple script or a dedicated tool can parse the `Content-Security-Policy` header value and flag: the presence of `unsafe-inline` or `unsafe-eval` without a corresponding nonce or hash strategy; a missing `default-src`; an overly broad source list like `*`; a missing `report-uri` or `report-to` endpoint. This is not about perfect policies — it is about catching the obvious foot-guns.

**CORS linting** watches for the credentialed-origin-reflection misconfiguration: a response that contains both `Access-Control-Allow-Credentials: true` and `Access-Control-Allow-Origin` set to a value derived from the request's `Origin` header rather than a static allow-listed value. This is one of the most dangerous CORS misconfigurations and it is one of the easiest to detect mechanically.

**Certificate automation** is a guardrail of a different kind: not a pipeline check but an operational practice. Manually managed certificates expire. Expiry causes outages, and in the scramble to restore service, security steps get skipped. Automated certificate issuance and renewal — whether through a managed certificate service, ACME protocol automation, or your cloud provider's certificate management — removes the human from the renewal loop and closes the expiry window as a risk vector.

**External security scanning** sits outside your pipeline and periodically probes live endpoints for posture regressions. This catches things that slipped through — a configuration change that was not caught by CI, a service that was deployed outside the normal path, a header that started returning incorrect values due to an upstream bug. Scanning tools (verify current offerings against current sources; they shift) typically check header presence, assess TLS configuration quality, and flag obvious misconfigurations. The output is a dashboard showing current posture across services, ideally integrated with your issue tracker so regressions become tickets.

### Operating on violation reports

CSP violation reports are real signal about what is happening in users' browsers. The mistake is treating them as an inbox you never open, or as an alarm you never tune. The right operating model is a steady triage process.

A new violation report batch arriving from a report-only policy is asking: "Would this rule break real users if enforced?" A violation against `script-src` for a first-party analytics snippet means you need to add that domain to your allow-list before switching to enforcement mode. Ignoring it means you will break users the moment you enforce.

A violation batch arriving from an *enforcement* policy is asking: "Is something attacking your users, or is something broken in your own policy?" A spike of violations for the same external domain that nobody added to the allow-list might be an XSS attempt loading a payload from that domain — the CSP is *working*, blocking the attack. A spike of violations for your own CDN domain after a deploy means you forgot to update the source list — the CSP is *broken*, and real users are affected.

Concretely, triage asks for each violation cluster:

1. Is the blocked resource one of ours or external?
2. Is there a legitimate reason our own resource is blocked (policy needs updating) or is this noise we should not allow-list?
3. Is the blocked resource potentially malicious — an external domain injected by an attacker?
4. How many users are affected, and is it growing?

You do not need perfect answers. You need a regular cadence — weekly, or tied to deploys — where a human looks at the report clusters and makes a judgment. Over time the volume of reports from legitimate sources drops as the policy is tuned, and the remaining reports become more signal-rich.

```mermaid
flowchart TD
    V[Violation report cluster arrives] --> Mode{Policy mode?}
    Mode -->|Report-only| RO["Would this break real users<br/>if enforced?"]
    RO -->|Own resource, legitimate| ROFix[Add to allow-list before enforcing]
    RO -->|Not legitimate| ROIgnore[Leave out, do not allow-list]
    Mode -->|Enforcement| EN{"External domain,<br/>not on the allow-list, spiking?"}
    EN -->|Yes| Attack["Likely attack,<br/>CSP is working, blocking it"]
    EN -->|No, it is our own domain| Broken["Policy is broken,<br/>update the source list"]
```
*Same report format, opposite question — report-only asks what would break, enforcement asks what is already being stopped.*

### Prioritization by exploitability and blast radius, not scanner color

Security scanners are useful. Scanner severity ratings are often misleading. A scanner that flags "missing X-Powered-By removal" as medium severity and a live CORS origin-reflection with credentials as medium severity has given you equal-colored boxes for wildly unequal risks. Acting on scanner color rather than actual risk is how you end up spending a sprint removing informational headers while a critical CORS misconfiguration stays unfixed because nobody had capacity.

Real prioritization uses two axes:

**Exploitability**: How readily can this weakness be turned into an actual attack against an actual user? This is not just "is there a known CVE" — it is about whether an attacker needs network position, whether they need to social-engineer the victim, whether there is meaningful friction. A CORS origin-reflection that requires no special access and returns authenticated API data is highly exploitable. A missing `Permissions-Policy` on a service that does not use any restricted APIs is theoretically a finding but practically unexploitable.

**Blast radius**: If the weakness is exploited, what can an attacker do, and to how many users? A CORS misconfiguration on the primary authenticated API can exfiltrate any user's data — high blast radius. A CSP `unsafe-inline` on a marketing page that contains no authenticated content means XSS could run, but has nowhere interesting to go — lower blast radius (though still worth fixing because marketing pages sometimes grow).

When you rank your residual risks this way, the top of the list looks like: credentialed-CORS misconfigurations on authenticated endpoints; absent or bypassed HSTS on a property handling sessions; CSPs using `unsafe-inline` on pages with access to sensitive user data. The bottom looks like: informational headers that reveal stack details; minor Referrer-Policy looseness on internal tools; browser-compatibility exceptions for very old TLS on non-sensitive public pages.

The deliberately-omitted control is also part of the posture design. A mature architect can say: "We are not deploying HSTS preload on our internal admin portal because the operational cost of reversal outweighs the marginal security gain given the access controls already in place — and we accept that residual risk explicitly." That is different from "we forgot" or "it is on the backlog." Explicit acceptance of a named, ranked residual risk is the difference between a posture and a wishlist.

### Engineering vs theater

The hardest discipline at the master level is the ability to say "this control is theater" out loud, in writing, in a design document, and then not add the theatrical control.

Theater looks like: setting `X-Frame-Options: DENY` on an API endpoint that returns JSON. The header is harmless, but JSON responses are not frameable in meaningful ways — the control protects against clickjacking attacks that target interactive UI, not data endpoints. Listing it in a compliance checklist feels good. It does nothing.

Theater also looks like: setting `Content-Security-Policy: default-src 'self'` on a page that loads a dozen third-party scripts with `unsafe-inline`. The header exists. The policy is circumvented by its own directives. But the scanner color turns green.

The test for whether a control is structural: if an attacker tried the attack this control is meant to stop, would the control actually prevent or significantly hamper it? If yes, it is structural. If no — if the control would be trivially bypassed or simply doesn't address a plausible attack vector for this surface — it is theater. Theater is not neutral: it consumes engineering time, creates maintenance burden, and produces false confidence.

Structural controls on this ladder: HSTS preventing SSL stripping on a property where users have sessions. SameSite cookies preventing CSRF on state-changing authenticated endpoints. A CSP with nonces or hashes on pages that handle authenticated data, genuinely limiting where script can execute. CORS allow-lists that name exactly the origins permitted, not an echo of the incoming Origin.

The master's artifact is a posture design that can justify every control with "this specific attack class is what this prevents, and here is why it works" — and can honestly enumerate the residual risks that remain after all controls are in place.

### The spectrum

It helps to see this as a spectrum, not a binary, because most platforms are somewhere in the middle and the improvement path is incremental:

**Per-app copy-paste** — Each team copies a header configuration from wherever they found it. Some apps have good headers. Many do not. Regressions ship silently. No visibility across services.

**Shared defaults** — A reverse proxy or shared middleware emits a standard set. Services inherit it. New services are automatically covered. Coverage is high, but there is no enforcement and exceptions are informal.

**Shared defaults + CI/scanning** — Pipeline checks fail deploys that lack expected headers. External scanning surfaces regressions. An exception has to survive automated checks. Regressions are caught before they ship or quickly after.

**Shared defaults + CI/scanning + report triage + prioritized risk** — This is the posture. The shared layer, automated verification, violation signal flowing back in, and a maintained list of ranked residual risks with explicit acceptance of omitted controls. The posture is a living document, not a one-time configuration.

Most platforms worth architecting security for should be aiming at the last stage. Getting there is not a single sprint; it is a sequence of improvements. But the direction is clear.

---

## The workflow (copy this)

This is the workflow for designing the posture. It is not one person's afternoon — it is a design process that results in an artifact (the posture design memo) and a set of ongoing operational practices.

**Step 1 — Audit the current emitting topology.**
Before designing a shared layer, understand what is actually in place. For each service or service cluster: where does TLS terminate? What headers are currently set, by what mechanism? Make a table: Service | TLS termination point | Headers currently set | Mechanism. You will find surprising variety. Some services set headers in application code. Some use a proxy that was configured years ago. Some set nothing. This is your baseline.

**Step 2 — Identify or designate the shared emitting layer.**
Look at your topology and find the layer that all services are already behind. In most web platforms this is a reverse proxy, load balancer, CDN edge, or API gateway. If one exists and all services are behind it, that is your candidate. If services have multiple entry points (some directly exposed, some behind a proxy), the design work includes standardizing the topology so there is a single edge. Name the layer and confirm: can it inject response headers? Can it be configured to strip or override headers from backends? Can it do TLS termination with configurable settings?

**Step 3 — Draft the default header set.**
Write out the specific headers and values the shared layer will emit on every response. For each header, write one sentence justifying it: the attack it addresses and why it is appropriate as a universal default. This is not a copy-paste from a template — it is a deliberate decision for your platform. Consider what breaks if you add each header by default. HSTS on a domain with HTTP-only subdomains breaks those subdomains if `includeSubDomains` is set — so stage it. A `frame-ancestors 'none'` default breaks any service that is intentionally embedded — so those services need exceptions. Enumerate the known exceptions before you ship the default.

**Step 4 — Design the reviewed-exception process.**
Write down: how does a service request a deviation from the default? What information must it provide (which header, which value, the attack model and why this surface is different, the owner)? Who reviews it? What is the review cadence for existing exceptions? This does not have to be heavyweight. A PR to a shared exceptions config file, reviewed by a security-aware engineer, with a comment explaining the justification — that is sufficient for most teams. The requirement is that exceptions are visible, documented, and not silent.

**Step 5 — Implement and test the shared layer changes.**
Make the change to the proxy/gateway/CDN configuration that emits the default headers. Verify in a staging environment that the headers appear on all services. Verify that no known-good functionality breaks. If violation reports are already flowing from a CSP, check the first batch from staging for unexpected failures. This step is incremental: HSTS with a short `max-age` first, extending over time. CSP in report-only first, enforcing later. CORS exceptions configured before the no-CORS default is enforced.

**Step 6 — Add CI guardrails.**
Write or configure the header-presence check that runs against every deployed service in the pipeline. At minimum: assert that HSTS, nosniff, X-Frame-Options (or CSP frame-ancestors), and Referrer-Policy are present. Add CSP linting if a CSP is part of your default. Add CORS linting if CORS misconfigurations are a realistic risk for your services. Wire these into the deployment gate: a failing check blocks promotion to production.

**Step 7 — Configure certificate automation.**
Confirm that certificate issuance and renewal is fully automated for every domain and subdomain in scope. Document the automation mechanism and the monitoring that alerts if renewal fails. If any domain is still on manual renewal, remediate it or explicitly accept the risk in your residual-risk list.

**Step 8 — Set up and route violation reports.**
If your CSP emits a `report-uri` or `report-to` endpoint, confirm reports are being received and stored. Set up a basic triage process — even a shared Slack channel or a weekly review of the top violation clusters is better than nothing. Document the triage criteria: what makes a violation worth investigating vs. routine noise.

**Step 9 — Rank your residual risks.**
Make a list of the security weaknesses that remain after the shared layer is in place: controls that are not yet enforced, exceptions that are wider than you would like, attack surfaces with no mitigating header. For each, estimate exploitability (low/medium/high) and blast radius (low/medium/high). Sort by the product. The top items are your engineering backlog. For items you are intentionally not addressing, write one sentence of explicit acceptance: what the risk is, why you are accepting it, and under what conditions you would revisit.

**Step 10 — Write the posture design memo (the artifact).**
Summarize steps 1–9 into a document that any engineer on the platform can read to understand: what the platform defaults are, why each exists, how to request an exception, what the CI guardrails check for, how violation reports are triaged, and what residual risks are explicitly accepted. This document is living — it should be updated when the posture changes, when the threat model shifts, and at least annually as standards evolve.

---

## Produce the artifact

The artifact is a posture design memo. Here is a template you can adapt:

```markdown
# [Platform Name] — Secure Header & Transport Posture Design

**Owner:** [team/person]
**Last reviewed:** [date]
**Status:** [draft / active / under revision]

---

## 1. Shared Emitting Layer

**Layer:** [e.g., nginx reverse proxy at the edge / Cloudflare edge rules / API gateway]
**Covers:** [all external-facing services / all services in production / ...]
**TLS termination:** Performed at this layer. Protocol version and cipher configuration
managed centrally. Certificate issuance and renewal: [automated via ACME / managed service].

---

## 2. Platform Default Headers

Emitted on every response unless an explicit exception is configured.

| Header | Value | Justification |
|--------|-------|---------------|
| Strict-Transport-Security | max-age=...; includeSubDomains | Forces HTTPS, defeats SSL stripping. Staged rollout: short max-age first, extending on confirmed clean subdomain inventory. |
| X-Content-Type-Options | nosniff | Prevents MIME-sniffing of uploads as executable types. Universal default, no downside. |
| X-Frame-Options | DENY | Default: no framing. Services that need to be embeddable go through the exception process with frame-ancestors. |
| Referrer-Policy | strict-origin-when-cross-origin | Limits referrer leakage cross-origin without breaking same-origin analytics. |
| Permissions-Policy | [features]=() for unused features | Disables browser APIs this platform does not use. |
| Content-Security-Policy | [report-only baseline or enforcement policy] | Limits script execution scope; report endpoint: [url]. |

**Not emitted by default:** `Access-Control-Allow-Origin` (CORS is off unless explicitly configured per service).

---

## 3. Reviewed-Exception Process

To deviate from any platform default:

1. Open a PR to `[shared config repo]` modifying `exceptions/[service-name].yaml`.
2. Provide: the header being overridden, the replacement value, the attack model that
   justifies the deviation, and the service owner.
3. Reviewer: [team or role]. Approval required before merge.
4. Exceptions are audited [quarterly / annually].

**Current exceptions:**
| Service | Header overridden | Value | Justification | Approved by | Review date |
|---------|------------------|-------|---------------|-------------|-------------|
| [example] | frame-ancestors | 'self' https://embed.partner.example | Embeddable widget for partner integration | [name] | [date] |

---

## 4. CI Guardrails

Pipeline stage: [post-deploy smoke test / pre-prod gate / ...]

**Header-presence checks:** Assert that all platform default headers are present on
responses from deployed services. Failing check blocks promotion.

**CSP linting:** Flags presence of `unsafe-inline` or `unsafe-eval` without
accompanying nonce/hash strategy, missing `default-src`, wildcard source lists.

**CORS linting:** Flags `Access-Control-Allow-Credentials: true` paired with
a reflected or wildcard `Access-Control-Allow-Origin`.

**Certificate monitoring:** Alert fires if any certificate in scope has fewer
than [N] days remaining and renewal has not confirmed.

---

## 5. Violation Report Triage

**Report endpoint:** [url]
**Triage cadence:** [weekly / on each deploy]
**Triage criteria:**
- Blocked resource is ours, on a path we recognize → likely policy update needed.
- Blocked resource is external, on a path we do not recognize → investigate as
  potential injection. Do not allow-list without investigation.
- Spike correlated with a deploy → probably policy gap, investigate immediately.
- Low-volume, unfamiliar domain → queue for next triage cycle.

---

## 6. Residual Risks (ranked by exploitability × blast radius)

| Risk | Exploitability | Blast radius | Mitigation status | Acceptance rationale |
|------|---------------|-------------|-------------------|----------------------|
| [e.g., Legacy service X has unsafe-inline CSP] | Medium | Medium | In backlog Q[N]; nonce migration planned | Partially mitigated by WAF rule blocking known XSS patterns. Accepted until migration completes. |
| [e.g., HSTS not yet preloaded on primary domain] | Low | Medium | Preload submission planned after 1-year max-age confirmed | First-visit risk only; existing users protected. Accepted pending preload submission. |
| [Deliberately omitted control] | [level] | [level] | Not implemented | [explicit reason: e.g., operational reversal cost outweighs marginal gain given existing access controls] |

---

## 7. Review & Update Cadence

This document is reviewed: [quarterly / after any major platform change / after any
security incident involving transport or headers].

Authoritative sources consulted at each review:
- Mozilla Developer Network (headers, CSP, CORS behavior)
- Mozilla SSL Configuration Generator (TLS settings)
- IETF RFCs for relevant protocols
- OWASP guidance on specific attack classes

*Specifics (header values, directive support, TLS recommendations, browser behavior)
are verified against current sources at review time, not assumed stable.*
```

---

## Pitfalls

**Pitfall 1: Leaving each app to set its own headers**
The tell: you have a security checklist that says "services must set HSTS" and no automated verification that they do. You discover, during an incident or audit, that three services were never updated. The risk was always there; you just could not see it.
Fix: identify the shared emitting layer and move the headers there. If no shared layer exists, creating one is the security work, not writing more documentation for engineers to ignore.

**Pitfall 2: A shared default so rigid that teams bypass it entirely**
The tell: teams route traffic directly to backends to avoid the proxy, or hard-code header values in their apps that override the shared layer's values, because the shared layer's policy is incompatible with a legitimate need and there is no exception process. The shared layer covers only some services, because others found workarounds.
Fix: design the exception process before shipping the shared defaults. The goal is making secure the easy path, not making it the only possible path. Frictionless, well-documented exceptions prevent the workarounds.

**Pitfall 3: No CI check, so a regression ships silently**
The tell: a configuration change to the shared layer accidentally stops emitting HSTS for a service class. No automated check catches it. Users on affected services can be downgraded to HTTP on subsequent visits. You find out weeks later from a security scan or an incident.
Fix: header-presence checks in the pipeline, running against real deployed endpoints. Not against configuration files — against actual HTTP responses. The check is a contract between the shared layer and its consumers.

**Pitfall 4: Certificates managed by hand**
The tell: an engineer has a calendar reminder to renew certificates. The engineer is on vacation. The certificate expires. The site goes down and in the scramble to restore it, shortcuts are taken. Or the certificate was renewed but for the wrong set of domains, and a subdomain is missed.
Fix: automate issuance and renewal entirely. Treat manual certificate management as a risk on your residual-risk list until it is eliminated. Add monitoring that alerts on approaching expiry as a backstop, not as the primary mechanism.

**Pitfall 5: Prioritizing by scanner severity instead of exploitability**
The tell: your security backlog is ordered by the color codes from your scanner output. You spend a sprint remediating medium-severity informational header findings while a high-exploitability credentialed-CORS misconfiguration on your primary API sits at number twelve because the scanner rated it the same severity as everything else.
Fix: after any scan, re-triage the findings manually using exploitability × blast radius before adding them to the backlog. Scanner severity is a starting point, not a final judgment. Ask for each finding: if an attacker acted on this today, what would they get, and how hard would it be?

**Pitfall 6: Piling on redundant headers as theater**
The tell: the posture document lists twenty-three headers. Several are vestigial (old IE-era headers with no effect on modern browsers). Several duplicate protections already provided by other headers in the set. The posture looks thorough but the redundancy provides no incremental security; it just adds noise to audits and configuration maintenance.
Fix: for every header in the default set, write one sentence explaining what specific attack it addresses and why it works. If you cannot write that sentence, the header is a candidate for removal or at least for an honest "belt-and-suspenders" justification. A posture you can justify is worth more than a posture that merely looks comprehensive.

**Pitfall 7: Trusting memorized specifics**
The tell: the posture design memo specifies exact TLS cipher suite names, exact CSP directive syntax, exact HSTS max-age values — all transcribed from memory or from a document written two years ago. The TLS recommendations have since been updated. A CSP directive has been deprecated or renamed. The memo is confidently wrong.
Fix: the memo notes which specifics must be verified against current authoritative sources at review time. TLS configuration in particular shifts — protocol version recommendations, cipher preferences, and related guidance should be checked against current sources (Mozilla SSL Configuration Generator, relevant RFCs, IANA registries) rather than assumed stable. The same applies to newer header directives and browser support tables.

---

## Terms used

- **Platform default** — A secure configuration emitted by a shared layer that every service inherits, making secure the path of least resistance.
- **Shared edge / gateway / middleware** — The reverse proxy, API gateway, CDN config, or framework layer that emits TLS settings and standard headers for all services.
- **TLS termination** — The point (often an edge or gateway) where the encrypted connection is decrypted, where sane defaults and HSTS can be applied centrally.
- **Baseline policy** — The minimum set of headers and TLS settings emitted by the shared layer as a default for all services.
- **Reviewed exception** — A documented, approved deviation from the secure platform default (e.g., a looser CORS rule) rather than a silent omission.
- **CI guardrail** — A pipeline check enforcing the posture, such as header-presence checks or CSP linting.
- **Header-presence check** — A CI test asserting responses carry the expected security headers.
- **CSP linting** — Automated detection of a CSP weakened by `unsafe-inline` or otherwise degraded.
- **Certificate automation** — Automated issuance and renewal of TLS certificates to prevent expiry outages.
- **Security scanning** — Automated external checks that flag a regressed posture or permissive rule before it ships.
- **Violation report** — Browser-sent telemetry (e.g., CSP reports) used to distinguish a policy breaking real users from one blocking real attacks.
- **Exploitability** — How readily a weakness can actually be abused; a prioritization axis over scanner-assigned severity.
- **Blast radius** — The scope of damage if a control fails or an attack succeeds; the other prioritization axis.
- **Structural vs compensating control** — A structural control makes a vulnerability impossible by construction; a compensating one assumes it might exist and limits the damage.
- **Security theater** — Controls that feel reassuring but change nothing real; the opposite of a justified structural control.
- **Residual risk** — The risk that genuinely remains after a control is applied, which an expert names honestly.
- **Posture** — The complete, coherent set of headers and transport settings treated as one mutually reinforcing system rather than independent lines.
- **TLS** — The protocol underneath HTTPS that provides confidentiality, integrity, and server identity; its specific versions and ciphers shift and must be verified against current guidance.
- **HSTS (Strict-Transport-Security)** — A response header instructing the browser to refuse plaintext to this host for max-age seconds and auto-upgrade attempts.
- **CSP (Content-Security-Policy)** — A response header that restricts where resources may load from and whether inline script runs, reducing the blast radius of XSS.
- **CORS** — Cross-Origin Resource Sharing: the mechanism by which a server deliberately grants specific other origins permission to read its responses.
- **Origin reflection** — The dangerous CORS misconfiguration of echoing the incoming Origin header back into Access-Control-Allow-Origin.
- **Preload** — An HSTS option that bakes a host into browsers' shipped lists so even the first visit is protected; slow to reverse.

---

## Going deeper

**Read:**
The authoritative references for this level are not tutorials — they are primary sources. Read the current version of Mozilla's SSL/TLS configuration guidance rather than any blog post summarizing it; the recommendations shift as protocol weaknesses are discovered. Read the MDN reference pages for each header directive — not for the values (those you look up as needed) but for the reasoning about what the header is and is not capable of. Read OWASP's Transport Layer Security cheat sheet and Content Security Policy cheat sheet for current threat-model framing. When you write a posture memo, cite your sources with dates, not just names.

**Practice:**
Take one real platform — something you operate or have access to — and do step 1 of the workflow: audit the current emitting topology. Make the table. You will be surprised what you find. Then do step 9: write the residual-risk list. Being able to enumerate the actual open risks on a real system, ranked honestly, is the core skill this rung is testing.

**Bridge to capstone synthesis:**
This lesson is the capstone. The bridge from here goes outward: the skills practiced across this ladder — reading headers as browser-enforced instructions, reasoning about origin and same-site, staging HSTS, tracing CORS preflight, authoring a real CSP, integrating the supporting cast — are the component parts that a platform-level security design must hold together coherently. The master's synthesis is not knowing more headers. It is knowing which controls are structural, which are compensating, which are theater, and being able to design a system where the secure configuration propagates automatically and the deviations are visible and deliberate. From here, the natural next domains are threat modeling at the platform level, security-by-design in API design and data models, and the operational security practices (incident response, detection) that sit above the controls this ladder has covered.
