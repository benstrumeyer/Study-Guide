# L09 — Assume Breach: Making Every Layer's Failure Visible

## Intuition

Every lesson before this one taught you to build a control: a WAF rule, an authz check, an encrypted column, a locked-down network segment, a signed build artifact. Each one is designed not to fail. But "designed not to fail" and "will never fail" are different claims, and by L08 you should be suspicious of anyone who conflates them. Controls fail. They fail from misconfiguration, from a dependency update that silently changes behavior, from an engineer who commented out a check "just for this one debug session," from an attacker who found the one input that wasn't validated. The question defense in depth was always quietly asking is: when a layer fails, does anyone find out?

Assume breach is the mindset that answers that question on purpose instead of by accident. It says: stop budgeting all your effort into prevention, and spend a deliberate share of it on detection — because a control that fails silently is worse than no control at all. No control at all at least tells you where you're exposed. A silently failed control tells you you're safe when you aren't, which is how a single missed authz check in an internal service turns into a six-month undetected breach instead of a five-minute page.

This lesson is not about adding a logging library. It's about wiring the layers together so that a signal too weak to matter on its own — a WAF block, a failed login, a slightly-too-slow query — becomes loud when it shows up correlated with two other weak signals in the same time window from the same identity. Individually they're Tuesday. Together they're an incident.

## What's actually happening

"Assume breach" comes out of the same lineage as zero trust: instead of asking "how do we keep the attacker out," you also ask "given that the attacker is already partway in, how fast do we know." The two questions aren't in tension — they're the two halves of a mature security posture. Prevention buys you time and raises cost for the attacker. Detection is what actually bounds your damage, because prevention against a sufficiently motivated or lucky attacker eventually fails, and time-to-detect is the only lever left.

Concretely, this means three things have to exist and be wired together, not just exist in isolation:

**1. Every layer emits a structured, correlatable signal.** Not "logs exist somewhere" — logs in a consistent schema, tagged with a correlation ID (also called a trace ID or request ID) that is generated at the edge and threaded through every hop: WAF/CDN → load balancer → API gateway → service → database. If the WAF logs `client_ip=1.2.3.4` and the auth service logs `user=alice` with no shared identifier connecting the two records, you can eyeball a correlation after the fact if you're lucky, but you can't alert on it in real time, and you definitely can't automate the join. OpenTelemetry trace context (`traceparent` header, W3C Trace Context spec) is the standard mechanism for this today; a homegrown `X-Request-Id` header works too as long as every layer actually reads it, logs it, and forwards it — which is the part that quietly breaks when a new service gets added and nobody wires it up.

```javascript
// shared/correlation.js — generate at the edge, forward on every hop
function correlationMiddleware(req, res, next) {
  req.correlationId = req.headers['x-correlation-id'] || crypto.randomUUID();
  res.setHeader('x-correlation-id', req.correlationId);
  next();
}

// A downstream call to another service must carry the same ID —
// this is the line that silently goes missing when a new call site
// gets added and nobody remembers to forward it.
async function callBillingService(req, orderId) {
  return fetch(`https://billing.internal/orders/${orderId}/eligibility`, {
    headers: { 'x-correlation-id': req.correlationId },
  });
}
```

**2. Signals are aggregated somewhere queryable in near-real-time.** Logs sitting in per-instance disk files or cold S3 buckets with a six-hour ingestion lag are not observability, they're archaeology. You need a central store (a SIEM like Splunk/Elastic/Sentinel, or a logging platform like Datadog/CloudWatch Logs Insights/BigQuery) that can be queried within seconds to minutes of an event happening, because detection value decays fast — the whole point is to act before the attacker finishes what they started.

**3. Correlation rules turn multi-layer noise into a single actionable signal.** This is the part most teams skip. They ship logs, they even set up alerts, but every alert fires on a single layer's event in isolation — "WAF blocked a request" — and because that happens thousands of times a day from automated scanners, the alert gets muted within a week. The move that actually works is writing rules that require agreement across layers: not "WAF blocked something" but "WAF blocked something from IP X, and within 15 minutes IP X also triggered 5 failed logins, and within the next 5 minutes an account that just logged in from IP X ran a query pattern it's never run before." Each clause alone is background noise. The conjunction, scoped to a shared IP/identity and a tight time window, is a page.

The underlying reason this works is that a real attack has to touch multiple layers to accomplish anything — recon at the edge, credential abuse at auth, and value extraction at the data layer, per L01's whole premise about layered controls. If it has to cross multiple layers to succeed, it has to leave a trace at multiple layers. Assume breach just means you go collect and join those traces on purpose instead of hoping someone notices in a post-incident log dive three weeks later.

```mermaid
sequenceDiagram
    participant Attacker
    participant WAF
    participant Auth as Auth Service
    participant Data as Billing DB
    participant SIEM

    Attacker->>WAF: SQLi-shaped request, blocked
    WAF->>SIEM: log block event, actor 203.0.113.44
    Attacker->>Auth: 5 failed login attempts
    Auth->>SIEM: log auth failure burst, actor 203.0.113.44
    Attacker->>Data: anomalous query via stolen session
    Data->>SIEM: log query event, actor svc_billing_readonly
    SIEM->>SIEM: join events by actor within 10-minute window
    Note over SIEM: any one event alone is noise,<br/>the joined chain pages security on-call
```

*Three single-layer events that are each background noise on their own become a page only when the SIEM joins them by actor and time window.*

It's also worth separating this from a related but weaker thing organizations often mistake for it: **audit logging for compliance.** SOC 2 and ISO 27001 auditors want to see that access events are logged and retained — that's a checkbox, and it's necessary, but it is not the same claim as "we would detect an attack in progress." A system can pass a compliance audit on its logging posture and still have zero correlation rules, zero paging, and a nine-month gap between breach and discovery, because the audit only checked that the records exist somewhere, not that anyone is watching them in time to matter. Assume breach is the operational half of what compliance logging is only the paperwork half of.

A distinction worth being precise about: **fail-open vs. fail-closed**, and how that interacts with observability. A control that fails closed (denies by default when it errors) is safer but if it fails silently you get a wave of legitimate-user lockouts and a support queue, not a security incident — annoying but self-reporting. A control that fails open (allows by default when it errors, e.g., an authz middleware that catches an exception and calls `next()` instead of `res.status(403)`) is the dangerous one, because it fails exactly when someone doesn't want it to be visible, and by definition nothing downstream notices unless you're watching for the absence of the check having run at all, not just its outcome. This is why "did the authz check even execute" is sometimes a more valuable log line than "did the authz check pass" — the exception that skipped it never gets logged as a security-relevant event unless you deliberately instrument for it.

## The workflow

1. **Inventory what each layer currently emits.** Walk L02 through L08 for this system and, per layer, write down: does this layer log security-relevant events at all (auth failures, authz denials, WAF blocks, schema-validation rejects, unusual query shapes, secrets access, anomalous egress)? Most systems have gaps here — the network layer (L07) and the pipeline (L08) are the most commonly unlogged because "nobody attacks CI" is a comforting lie people tell themselves.

2. **Pick and propagate one correlation ID end to end.** Generate it at the edge (CDN/WAF or load balancer) on first contact, and require every downstream hop — API gateway, service, background job triggered by the request, DB audit log if your DB supports one (e.g., Postgres `application_name` or a session-scoped comment) — to log it. This is infrastructure work, not a logging-library config flag; it means auditing your service mesh / HTTP client wrappers to confirm the header survives every internal call, including service-to-service calls that people assumed were "internal, so it doesn't matter" (a direct violation of no-single-point-of-trust, now showing up as a detection blind spot instead of an authz blind spot).

3. **Centralize and normalize.** Ship every layer's logs to one aggregator with a shared minimal schema: `timestamp`, `layer`, `service`, `correlation_id`, `actor` (IP, user ID, service account, whichever applies), `resource`, `action`, `outcome`, `severity`. You don't need every field on every log line, but `correlation_id` and `timestamp` are non-negotiable or the join in step 5 is impossible.

4. **Classify signal types per layer**, roughly matching each earlier lesson:
   - Edge/perimeter (L03): WAF blocks, rate-limit trips, TLS downgrade attempts, anomalous geographic bursts.
   - API boundary (L04): schema-validation rejects, authz denials at the gateway, malformed-token attempts.
   - App logic (L05): in-code authorization denials, privilege-escalation attempts (user tries to act on a resource they don't own), business-rule violations that smell adversarial rather than user-error.
   - Data (L06): access to sensitive columns outside normal query patterns, service accounts running queries a human should be running, bulk exports.
   - Network/infra (L07): unexpected egress destinations, a container reaching a segment it has no business reaching, lateral movement between segments.
   - Pipeline/supply chain (L08): unsigned or unexpected build artifacts, dependency changes outside a PR review, secrets touched by CI outside a deploy.

The table below shows why step 4's classification matters — the same event type reads completely differently alone versus in a correlated chain, which is the whole argument for step 5:

| Layer | Example signal | Meaning alone | Meaning correlated with 2 other layers, same actor, tight window |
|---|---|---|---|
| Perimeter (L03) | WAF blocks a SQLi-shaped request | Background noise — automated scanners trigger this constantly | First move of a probing sequence |
| Boundary (L04) | 5 failed logins from one IP | Someone forgot their password, or a scanner is credential-stuffing | Confirms the actor is actively trying to get past auth, not just scanning |
| App logic (L05) | Authz denial on a resource-ownership check | A user clicked a stale link, or a bug in the UI | Confirms the actor got past auth and is now probing for access they don't have |
| Data (L06) | A service account runs a query shape it's never run before | Could be a new report someone shipped without updating the baseline | Confirms the actor (or something acting as them) reached the data layer |
| Network (L07) | A container makes an egress connection to an unfamiliar host | Could be a new SaaS integration nobody documented | Confirms exfiltration is in progress, not just probing |
| Pipeline (L08) | A build pulls a dependency version that wasn't in the lockfile diff | Could be a floating-version mistake in a PR | Confirms the compromise reached the build system, the highest-severity case |

No single row in that table justifies paging anyone by itself — every one of those events happens for innocent reasons multiple times a week in a real system. The conjunction, scoped to one actor within one time window, is what's rare enough to trust.

5. **Write correlation rules that require ≥2 layers to agree**, scoped by shared identity (IP, user, service account, or correlation ID) within a bounded time window. This is the step that converts "noisy single-layer alert nobody trusts" into "rare multi-layer alert everybody trusts," which is the entire reason detection engineering is a discipline and not just "turn on logging."

6. **Attach a written incident-response trigger to every correlation rule** — not "someone should look into this" but a specific first action, a specific owner/on-call rotation, and a specific containment step available without waiting on a change-management ticket (revoke session, block IP at the edge, disable the account, rotate the credential). An alert with no attached action is a log line with extra steps.

7. **Test the rule against a simulated attack path**, not just against synthetic log lines. Actually run (in staging, or carefully in prod with a scoped test account) the sequence of actions the rule is supposed to catch, and confirm the page fires end to end — correlation ID survives every hop, the aggregator ingests in time, the rule matches, the on-call gets paged. Logging code existing and an alert actually firing are different claims; only one of them has ever been verified by anyone until you do this.

8. **Track mean-time-to-detect (MTTD) and mean-time-to-respond (MTTR)** for this class of event going forward, and treat a rising MTTD as a signal the rule has drifted (schema change broke the join, threshold too loose, on-call rotation gap) the same way you'd treat a failing test as a signal code drifted.

## Produce the artifact

The artifact is a cross-layer correlation rule plus its incident-response trigger doc. Below is a worked example using the three-layer scenario named in the brief: a WAF block, an auth failure, and an anomalous DB query, joined on client IP and a narrow time window, escalated further if they also share an authenticated identity.

**Step 1 — the three raw signals, each in the shared schema:**

```json
{"timestamp":"2026-07-01T14:02:11Z","layer":"perimeter","service":"waf","correlation_id":"req-8f21","actor":"203.0.113.44","resource":"/api/invoices/query","action":"block","outcome":"blocked","rule_id":"sqli-union-select","severity":"medium"}

{"timestamp":"2026-07-01T14:04:47Z","layer":"boundary","service":"auth","correlation_id":"req-8f39","actor":"203.0.113.44","resource":"/login","action":"authenticate","outcome":"failed","attempts_in_window":5,"severity":"medium"}

{"timestamp":"2026-07-01T14:07:02Z","layer":"data","service":"billing-db","correlation_id":"req-8f52","actor":"svc_billing_readonly","resource":"invoices","action":"query","outcome":"success","query_shape":"UNION SELECT ... FROM users","expected_for_actor":false,"severity":"medium"}
```

Each of these on its own is exactly the kind of event that gets muted after a week of pager fatigue: WAF blocks fire constantly from routine scanning, five failed logins happen every time someone forgets a password, and "unexpected query shape" alone is often just a new report someone wrote. None of these alone justifies a page.

**Step 2 — the correlation rule** (expressed as a Sigma-style detection; the exact engine is SIEM-dependent but the shape generalizes to Splunk SPL, Elastic detection rules, or a scheduled query against your log warehouse):

```yaml
title: Multi-layer attack chain — perimeter block + auth failure + anomalous query
id: xlayer-001
description: >
  Correlates a WAF block, a burst of auth failures, and an anomalous
  DB query pattern from the same source within a 10-minute window.
  Any single event is noise; the conjunction is not.
logsource:
  category: correlation
detection:
  sequence:
    - layer: perimeter
      action: block
      severity: medium
    - layer: boundary
      action: authenticate
      outcome: failed
      attempts_in_window: '>=3'
    - layer: data
      action: query
      expected_for_actor: false
  join_on: actor            # or shared correlation_id where the auth
                             # session ties the DB actor back to the
                             # original source IP
  within: 10m
  condition: all_of(sequence)
level: high
falsepositives:
  - Scheduled internal security scanning tools not yet allow-listed
  - New reporting query rolled out without updating expected_for_actor baseline
```

**Step 3 — the written incident-response trigger** (this is the part most teams skip and the part the artifact spec is actually asking for):

> **Trigger: xlayer-001 — Multi-layer attack chain detected**
>
> **Severity:** High (P2, escalates to P1 if the DB query returned rows outside the actor's normal access scope)
>
> **What fired:** A WAF block, an auth failure burst, and an anomalous data-layer query were all observed from the same source/actor within a 10-minute window. This pattern does not occur from routine scanning or user error — routine noise produces at most one of these three, not a chain.
>
> **Who is paged:** Security on-call (PagerDuty rotation `sec-oncall`), CC'd to the owning service's on-call if the actor is a service account.
>
> **First 3 actions, in order:**
> 1. Pull the correlation ID(s) for the matched events and reconstruct the full request path in the log aggregator — confirm this isn't a false positive from an allow-listed scanner or a newly deployed report.
> 2. If confirmed suspicious: block the source IP at the edge (WAF/CDN allow-list rule) and revoke any active sessions tied to the actor identity — both are pre-authorized containment actions, no change-ticket required.
> 3. If the DB query returned data (`outcome: success` with rows > 0), treat as a confirmed data-access event: rotate the credential/service account key involved, and open a P1 incident per the org's incident-response process for suspected data exposure.
>
> **Escalation:** If containment in step 2 doesn't stop repeat matches within 15 minutes from a different source IP but the same account, escalate to account compromise — force password reset + MFA re-enrollment, not just IP block.
>
> **Owner of this rule:** Security engineering. Review cadence: quarterly, or immediately after any change to the auth service's failed-login logging or the DB layer's query-shape baseline.

That trigger doc, sitting next to the rule, is the deliverable — it's what turns "we have an alert" into "a human knows exactly what to do in the first five minutes," which is the entire value of assume-breach observability over just having logs.

## Pitfalls

- **Logging without alerting.** Logs get written, retention policy is fine, compliance checkbox ticked — and nobody has a rule watching them. This is "log and pray": you'll have a beautiful forensic record of the breach after the fact, three weeks after the fact.
- **Alerting on single layers only.** Every alert fires on one layer's raw event, so the WAF alone generates hundreds of pages a week from routine scanning, the team mutes it within a month, and the one WAF block that actually mattered gets muted along with the rest. Alert fatigue isn't a tooling problem, it's a design problem — fix it by requiring cross-layer agreement, not by turning the volume down.
- **No correlation ID propagated end to end.** Someone adds a new internal service call and forgets to forward the trace header (easy to do — it doesn't break functionality, so nothing catches it in review). Now every correlation rule that needs to join across that hop silently stops working, and nobody notices until an incident post-mortem asks "why didn't this fire" and the answer is "the join key was missing for six months."
- **Alerts with no attached action.** A Slack message that says "anomaly detected" with no owner, no runbook, and no pre-authorized containment step gets acknowledged and then nothing happens, because the on-call engineer doesn't know if they're allowed to block the IP without waking someone up. Write the trigger doc before you ship the rule, not after the first real incident.
- **Only logging failures, never successes.** A successful-but-anomalous event — a service account that normally runs three fixed queries suddenly running a fourth, and it succeeds — is often the more dangerous signal, because failures are what get blocked and successes are what get exfiltrated. Baseline "expected behavior for this actor" and alert on deviation, not just on explicit denials.
- **Logs that exist but aren't queryable in time.** Cold storage with hours of ingestion lag defeats the entire purpose; by the time the query returns, the attacker has finished. If your aggregator can't answer "what did IP X do in the last 15 minutes" in under a minute, you don't have real-time detection, you have an archive.
- **PII and secrets leaking into the logs themselves.** Logging full request bodies "to be thorough" turns your observability pipeline into a new copy of the exact sensitive data L06 spent a whole lesson protecting, now sitting in a less-guarded log aggregator with broader read access. Redact or hash sensitive fields before they leave the service that owns them.
- **Blind spots at the layers people trust most.** Internal service-to-service calls are the classic unlogged path — "it's internal, it's already authenticated at the edge" — which is precisely the no-single-point-of-trust violation from L01/L04 resurfacing as a detection gap instead of an authorization gap. If a layer isn't allowed to trust another layer's enforcement, it also isn't allowed to skip logging on the assumption that layer is watched elsewhere.
- **Rules that are never tested against a real attack simulation.** A correlation rule that's only ever been validated against hand-crafted synthetic log lines can look correct and still fail in production because a schema field got renamed, a service migrated log formats, or the time-window assumption doesn't survive clock skew across regions. Run the actual attack path (purple-team style) at least once and confirm the page fires.
- **Mistaking "we bought a SIEM" for "we have detection."** A SIEM with no tuned correlation rules is an expensive place to store logs you're not looking at. The tool is not the control; the rule plus the runbook is the control.

## Terms used

- **assume-breach-and-observability** — the mindset and mechanism of this lesson: design for the moment a control fails, by making that failure produce a detectable, correlatable signal instead of silence.
- **no-single-point-of-trust (deepened)** — carried forward from earlier lessons, now applied to detection specifically: no layer gets to skip logging on the assumption another layer is already watching it, especially internal/service-to-service calls.
- **trust-boundary** — the point a request crosses zones; also the point where a correlation ID must be generated or forwarded, because that's exactly where a joinable signal needs to start.
- **correlation ID / trace ID** — a single identifier generated at first contact and propagated through every downstream hop, the mechanism that lets independently-logged events at different layers be joined into one story.
- **fail-open vs. fail-closed** — whether a control that errors defaults to allow or deny; fail-open failures are the dangerous, silent ones this lesson exists to catch.
- **signal vs. noise** — a single layer's raw event (noise, too frequent to page on) versus a correlated multi-layer match (signal, rare enough to trust).
- **MTTD / MTTR** — mean time to detect / mean time to respond; the metrics assume-breach mindset optimizes, in explicit contrast to the false comfort of optimizing only for prevention.
- **SIEM / detection engineering** — the discipline and tooling category for writing, tuning, and maintaining correlation rules across aggregated logs, as opposed to just having logs.
- **incident-response trigger / runbook** — the written, specific, pre-authorized set of first actions attached to an alert so a human doesn't have to improvise under pressure.

## Going deeper

Sibling lessons in this guide:
- L06 Data at Rest: The Last Line -> ./L06-data-at-rest-last-line.md (the layer whose failure this lesson's DB signal example is watching for)
- L07 Infra and the Network: Containing the Blast Radius -> ./L07-infra-network-blast-radius.md (segmentation events are a signal source this lesson correlates against)
- L08 The Pipeline and the Supply Chain Are Attack Surface Too -> ./L08-pipeline-supply-chain-attack-surface.md (pipeline/CI events belong in the same correlation fabric, most commonly the gap teams forget)
- L10 The Architect: Budgeting Layers by Risk Across the Org -> ./L10-architect-budgeting-layers-by-risk.md (where detection coverage itself becomes a budgeted, risk-sized decision rather than an afterthought)

Existing corpus guides:
- incident-response -> ../incident-response/_index.md
- opentelemetry -> ../opentelemetry/_index.md
- slos-and-alerting -> ../slos-and-alerting/_index.md
- sre-reliability-engineering -> ../sre-reliability-engineering/_index.md
- threat-modeling -> ../threat-modeling/_index.md
