# Designing Observability Across a Fleet of Services
> **The architect's deliverable**: Signal only becomes actionable at scale when every service speaks the same language, costs are governed, and alerts route to the person who can actually fix the problem.

**Tier:** Master  ·  **Lesson handle:** Produce an observability architecture doc for a multi-service system: project/team layout, a standardized instrumentation wrapper, a global sampling and quota budget, fleet-wide PII policy, and an alert-routing + triage runbook — defensible to a skeptical staff engineer.

---

## Intuition

Imagine a hospital with fifty departments. Each department keeps patient records in a different format, uses different terminology for the same conditions, and files incident reports to whichever supervisor happens to be nearby. A patient passes through cardiology, radiology, and surgery in a single visit, but no one can reconstruct the full picture because the handoffs are invisible.

Now imagine that hospital hires a chief medical officer whose job is not to treat any individual patient, but to design the *system*: standardized record formats, shared terminology, clear department ownership, triage protocols, and cost controls for expensive equipment.

That is your job at rung 10. You are not writing another `Sentry.init()` call. You are designing the system that makes fifty `Sentry.init()` calls collectively useful. The hard problems at fleet scale are not SDK mechanics — they are consistency, ownership, cost, and governance.

The concrete symptoms of a poorly designed system look like this:
- Engineers search for an error and find it in three different projects with three different names for the same environment.
- A critical alert fires at 2 AM for a team that doesn't own the service.
- The monthly quota runs out by the 20th because one runaway service is emitting thousands of duplicate events.
- Legal finds a GDPR audit trail that includes user email addresses stored in Sentry breadcrumbs.
- An SRE tries to trace a slow request across five services and the trace breaks at service three because that team set `tracesSampleRate: 0` independently.

Each of those is a design failure, not a configuration mistake. This lesson is about preventing all of them before any single service writes its first event.

---

## What's actually happening

### The Sentry data model at org scale

Sentry's hierarchy is: **Organization → Teams → Projects → DSNs**. Understanding how these map to your fleet determines almost everything else.

**Organization** is the billing and governance boundary. One organization gets one quota pool. All projects inside it share that quota. This means quota is a cross-cutting concern — a badly instrumented service in team A can starve team B's quota. The organization is also the boundary for user management, SSO, and data-residency decisions.

**Teams** are the ownership primitive. A team owns projects, and project ownership determines who gets paged, who sees the issue in their queue, and whose on-call rotation an alert routes to. Teams map most naturally to product or infrastructure squads — not to individual engineers and not to individual microservices.

**Projects** are the signal-grouping primitive. All events in a project share grouping logic, rate limits, and alert rules. A project should correspond to a single deployable unit: one service, one app, one worker process. Do not put multiple services in one project (grouping becomes meaningless) and do not split one service across multiple projects (traces fragment). The rule: *one project per deployment artifact*.

**DSNs** (Data Source Names) are credentials that route events to a project. A project can have multiple DSNs — one per environment is a common pattern — and each DSN can carry its own rate limit. The DSN rate limit is the cheapest safety valve you have: it drops at the SDK level before events ever hit your quota.

### Environments and releases as first-class dimensions

Every event in Sentry carries an `environment` tag and optionally a `release` identifier. At fleet scale these are not optional niceties — they are the dimensions that separate signal from noise. If your production alert fires on a staging error, someone gets paged for nothing. If your crash-free rate chart includes test traffic, your SLO is meaningless.

The environment value must be consistent across every service. If half your fleet says `production` and the other half says `prod`, your org-level dashboards will show two separate populations that are actually the same thing. This is why you need a shared initialization wrapper rather than letting each team set their own strings.

### Distributed tracing and head-based sampling

Sentry uses head-based sampling: the decision to sample a trace is made at the *originating* service (the head of the trace) and propagated to every downstream service via the `sentry-trace` and `baggage` HTTP headers. When a downstream service receives these headers, it inherits the sampling decision from the parent rather than making a new one.

This is critical for fleet design. If service A decides to sample a trace and passes the decision to service B, but service B has `tracesSampleRate: 0`, service B will ignore the parent decision and drop its spans. The trace is now broken — you can see service A's spans but not service B's. The fix is that every service must respect the parent sampling decision, which means every service must implement `tracesSampler` (not just `tracesSampleRate`) and check whether a parent sampling decision was passed in before applying its own rate. The Sentry SDKs provide a `samplingContext` object inside `tracesSampler` that includes the parent's decision; the canonical pattern is to inherit when a parent decision exists and apply your own rate only for trace heads.

### The ingestion pipeline and where quota is spent

Understanding where Sentry counts against quota tells you where to drop noise cheaply:

1. **SDK filtering** (`beforeSend`, `beforeSendTransaction`, `ignoreErrors`) — drops before any network call. Free. No quota spent.
2. **DSN rate limits** — enforced server-side at ingestion, but events are dropped before quota counting. Effectively free for quota purposes, though the event is still sent over the wire.
3. **Inbound filters** (server-side, in Project Settings → Ingest Filters) — Sentry drops the event at ingest before counting it against quota. Includes filters for known bot traffic, localhost events, legacy browser events, and custom glob patterns.
4. **Spike Protection** — a per-project automatic ceiling that activates when event volume spikes significantly above a baseline. Sentry drops events above the threshold for the remainder of the protection window. As of current documentation this applies to errors, transactions/spans, and attachments.
5. **Event quotas and pay-as-you-go limits** — once past the above, events consume quota. This is the expensive layer.

The design principle: **drop noise at the earliest, cheapest stage**. SDK filtering costs nothing. Quota spending costs money and can starve other projects.

### Ownership rules and alert routing

Sentry's ownership system works on two levels:

**Ownership Rules** (configured per-project under Settings → Ownership Rules) match incoming events to teams or users using path patterns, module patterns, URL patterns, or tag patterns. Example: `path:src/payments/* #payments-team` routes any error whose stack trace touches `src/payments/` to the payments team.

**Code Owners** extends this by importing your GitHub or GitLab `CODEOWNERS` file directly. Sentry maps file paths in error stack traces against the CODEOWNERS entries and assigns the issue to the matching team. This keeps ownership definitions in your source repository as the source of truth, with Sentry consuming them automatically after each import.

Ownership assignment feeds into **Issue Alerts**: you can configure an alert action to "notify the issue owner" rather than hardcoding a specific team, so as CODEOWNERS evolves, alert routing evolves with it without reconfiguring alert rules.

One current limitation worth knowing: as of mid-2025, Sentry does not support using code ownership as a *condition* in Issue Alerts (only as an action target). This means you cannot say "alert only when the owner is team X and the error rate is above Y" purely through the UI — that routing logic still requires separate per-project alert rules or a webhook-based middleware layer.

### Relay for data residency and PII enforcement

Sentry Relay is a standalone proxy process that sits between your services and Sentry's ingest endpoint. In **Managed mode** (the default and current recommended mode — Static mode was deprecated in Relay 25.9.0), Relay fetches project configs from Sentry and applies PII scrubbing rules before forwarding events onward. This means scrubbing happens inside your network perimeter: sensitive fields are stripped before they ever leave your infrastructure.

For organizations with strict data-residency requirements (GDPR, HIPAA, regional data sovereignty), Relay is the enforcement point. You configure PII scrubbing rules in the Sentry UI (or via Relay's config file), and Relay applies them at ingest. Running at least two Relay instances behind a load balancer is the production-grade pattern for availability.

Additionally, Sentry offers an EU data region (check current docs for regional availability). If your organization is EU-based and needs data stored in Europe, you configure this at the organization level and use the EU-specific DSN endpoints.

---

## The workflow (copy this)

This is the end-to-end design procedure for establishing observability governance across a fleet.

**1. Audit your existing landscape (day 1)**
- List every service that currently sends events to Sentry or should.
- Document the current project names, team assignments, environment strings, and release values for each.
- Identify inconsistencies: mismatched environment names, projects containing multiple services, services sharing a project, traces that break at service boundaries.

**2. Design the project/team topology (day 2–3)**
- Map each deployable artifact to exactly one project. Name projects with a consistent convention: `{org}-{service-name}-{type}` e.g. `acme-payments-api`, `acme-payments-worker`, `acme-frontend-web`.
- Assign each project to exactly one owning team. If ownership is contested, resolve it before proceeding — contested ownership means no one gets paged or everyone does.
- Standardize environment strings across the org: `production`, `staging`, `development`. Pick these once. Document them. Treat violations as bugs.

**3. Build the shared instrumentation wrapper (day 3–5)**
- Write a thin internal package (e.g. `@acme/observability`) that wraps `Sentry.init()` for each language your fleet uses.
- The wrapper accepts service-specific parameters (DSN, service name, version) and applies org-wide defaults (environment detection logic, standard tags, `release` format, `tracesSampler` that respects parent decisions).
- Publish the package to your internal registry. Every service installs it; no service calls `Sentry.init()` directly.
- The wrapper must be versioned. When you update the global sampling budget, you bump the wrapper version and services upgrade — no hunting through fifty repos.

**4. Set the sampling budget (day 4–6)**
- Define your total acceptable trace volume per billing period across the org.
- Allocate per-service budgets based on traffic share and criticality. High-traffic, low-criticality services (health check endpoints, batch jobs) get low rates; low-traffic, high-criticality services (payment processing, auth) get higher rates.
- Encode these budgets in the shared `tracesSampler`, not in per-service config, so the budget is enforceable.
- Set DSN-level rate limits as a hard backstop per project. The limit should be above normal operating volume but below the level that would cause a quota blowout. Check current Sentry docs for the exact rate-limit syntax for your plan.

**5. Configure spike protection and quota governance (day 5–6)**
- Enable Spike Protection for every project (Settings → Spike Protection at the org level, or per-project).
- Set per-project DSN rate limits as an additional layer.
- Assign a quota owner role — a person or rotation responsible for reviewing the Stats → Usage dashboard monthly and adjusting budgets when a service's share drifts.
- Define an escalation path: if a project hits 80% of its monthly quota by the 20th, the quota owner is paged.

**6. Implement fleet-wide PII policy (day 6–8)**
- Deploy Relay in Managed mode in front of Sentry's ingest endpoint.
- Define scrubbing rules for your known PII fields: email addresses, phone numbers, credit card patterns, IP addresses, auth tokens. Use Sentry's `@email:replace`, `@ip:replace`, `@creditcard:replace` built-in rules plus custom regex for your domain-specific formats.
- Encode these rules in the shared wrapper's `beforeSend` hook as a defense-in-depth layer (SDK-level) and also in the Relay/server-side config (network-level).
- Document which fields are permitted in context vs. which must be scrubbed. Treat this as a data classification policy, not a configuration choice.

**7. Build ownership rules and alert governance (day 8–10)**
- For each project, import the relevant section of your CODEOWNERS file.
- Write path-based ownership rules for any paths not covered by CODEOWNERS.
- Create a standard alert rule template: Issue Alert firing on new issues and regressions, targeting the issue owner, with a minimum 10-minute threshold to suppress transient spikes.
- Create Metric Alerts for user-facing SLOs: error rate above N% over a 5-minute window, p95 latency above threshold, crash-free session rate below target. These alert to the owning team's incident channel, not to individual engineers.
- Document the triage runbook (see the artifact section below) and link it from every alert action.

**8. Validate end-to-end tracing (day 10–12)**
- Generate a synthetic request that traverses the full critical path of your system.
- Confirm the trace is visible in its entirety in Sentry's Trace Explorer with all services' spans present.
- Confirm the sampling decision propagated correctly: either all services sampled the trace or none did.
- If a trace breaks, identify which service is not propagating the `sentry-trace` and `baggage` headers and fix the shared wrapper.

**9. Document and socialize (day 12–15)**
- Write the architecture document (the artifact below).
- Present it in an engineering all-hands or architecture review.
- Establish a quarterly governance review: topology changes, sampling budget adjustments, PII rule updates, CODEOWNERS drift.

---

## Produce the artifact

The deliverable is an **Observability Architecture Document** for your multi-service system. Below is the skeleton with guidance for each section. Fill in the bracketed placeholders.

```markdown
# Observability Architecture: [Org Name]
**Last reviewed:** [Date]  
**Owner:** [Team or role responsible for this document]  
**Status:** [Draft / Approved / Under Review]

---

## 1. Scope and goals

This document defines how [Org Name] instruments, monitors, and triages errors and 
performance problems across [N] services. It is the authoritative reference for:
- Project and team topology decisions
- SDK initialization and tagging standards
- Sampling and quota budget allocation
- PII and data-residency policy
- Alert routing and triage protocol

**Non-goals:** This document does not cover infrastructure metrics (handled by [metrics 
platform]) or log aggregation (handled by [logging platform]).

---

## 2. Project and team topology

### Naming convention
Projects follow the pattern: `{org-slug}-{service-name}-{artifact-type}`

| Project name            | Owning team       | DSN environment | Artifact type      |
|-------------------------|-------------------|-----------------|--------------------|
| acme-auth-api           | platform-team     | production      | HTTP API           |
| acme-payments-api       | payments-team     | production      | HTTP API           |
| acme-payments-worker    | payments-team     | production      | Background worker  |
| acme-frontend-web       | product-team      | production      | Browser SPA        |
| acme-data-pipeline      | data-team         | production      | Batch pipeline     |
| [add rows...]           |                   |                 |                    |

### Environment strings (canonical)
All services MUST use exactly these strings. No variations.

| Stage       | `environment` value |
|-------------|---------------------|
| Production  | `production`        |
| Staging     | `staging`           |
| Development | `development`       |
| CI          | `ci`                |

### Release format
All services use: `{service-name}@{semver}+{git-sha-8}`  
Example: `payments-api@2.4.1+a3f9c112`  
The shared wrapper constructs this automatically from `SENTRY_RELEASE` env var 
(set by your CI/CD pipeline at build time).

---

## 3. Shared instrumentation wrapper

**Package:** `@acme/observability` (internal npm) / `acme-observability` (internal PyPI)  
**Current version:** [X.Y.Z]  
**Changelog:** [link]

### What the wrapper provides
- Standardized `Sentry.init()` with enforced `environment` and `release` values
- `tracesSampler` that respects parent sampling decisions (never breaks distributed traces)
- Default `beforeSend` PII scrubbing hooks
- Standard tags applied to every event: `service`, `region`, `team`, `deployment.id`
- `integrations` defaults appropriate for the runtime (e.g., HTTP integration, DB query spans)

### What services configure themselves
- DSN (from environment variable `SENTRY_DSN`, injected by deployment platform)
- `tracesSampleRate` override (must be approved by quota owner for non-standard values)
- Custom `beforeSend` additions (must not remove existing scrubbing hooks)

### Wrapper skeleton (Node.js / TypeScript)

```typescript
// @acme/observability/src/init.ts
import * as Sentry from '@sentry/node';

interface AcmeObservabilityOptions {
  dsn: string;
  serviceName: string;
  teamName: string;
  // Optional overrides — prefer not to use
  sampleRateOverride?: number;
  additionalIntegrations?: Sentry.Integration[];
}

// Sampling budget table (source of truth; update here, not in services)
const SAMPLE_BUDGET: Record<string, number> = {
  'auth-api':         0.20,   // high-criticality, moderate traffic
  'payments-api':     0.30,   // high-criticality, lower traffic
  'payments-worker':  0.05,   // low-criticality, very high volume
  'frontend-web':     0.10,   // high traffic, captured client-side
  'data-pipeline':    0.02,   // very high volume, low urgency
  // default for unregistered services:
  '_default':         0.05,
};

export function initSentry(options: AcmeObservabilityOptions): void {
  const environment = process.env.SENTRY_ENVIRONMENT ?? process.env.NODE_ENV ?? 'development';
  const release     = process.env.SENTRY_RELEASE;   // set by CI

  Sentry.init({
    dsn: options.dsn,
    environment,
    release,
    integrations: [
      // standard integrations for all Node services
      Sentry.httpIntegration(),
      Sentry.nativeNodeFetchIntegration(),
      ...(options.additionalIntegrations ?? []),
    ],

    tracesSampler(samplingContext) {
      // RULE 1: Always inherit the parent's decision to keep distributed traces whole.
      if (samplingContext.parentSampled !== undefined) {
        return samplingContext.parentSampled;
      }
      // RULE 2: Never sample health-check or readiness endpoints.
      const url = samplingContext.request?.url ?? '';
      if (url.includes('/health') || url.includes('/readiness')) {
        return 0;
      }
      // RULE 3: Apply per-service budget for trace heads.
      if (options.sampleRateOverride !== undefined) {
        return options.sampleRateOverride;
      }
      return SAMPLE_BUDGET[options.serviceName] ?? SAMPLE_BUDGET['_default'];
    },

    beforeSend(event) {
      return scrubPii(event);   // see §5 PII policy
    },

    initialScope: {
      tags: {
        service: options.serviceName,
        team:    options.teamName,
        region:  process.env.DEPLOY_REGION ?? 'unknown',
      },
    },
  });
}
```

```python
# acme_observability/init.py  (Python equivalent)
import os
import sentry_sdk
from sentry_sdk.integrations.logging import LoggingIntegration
from sentry_sdk.integrations.sqlalchemy import SqlalchemyIntegration

SAMPLE_BUDGET = {
    "auth-api":       0.20,
    "payments-api":   0.30,
    "payments-worker": 0.05,
    "data-pipeline":  0.02,
    "_default":       0.05,
}

def init_sentry(*, dsn: str, service_name: str, team_name: str,
                additional_integrations=None):
    environment = os.getenv("SENTRY_ENVIRONMENT", os.getenv("ENV", "development"))
    release = os.getenv("SENTRY_RELEASE")

    def traces_sampler(sampling_context):
        parent_sampled = sampling_context.get("parent_sampled")
        if parent_sampled is not None:
            return parent_sampled
        wsgi_env = sampling_context.get("wsgi_environ", {})
        path = wsgi_env.get("PATH_INFO", "")
        if "/health" in path or "/readiness" in path:
            return 0
        return SAMPLE_BUDGET.get(service_name, SAMPLE_BUDGET["_default"])

    sentry_sdk.init(
        dsn=dsn,
        environment=environment,
        release=release,
        integrations=[
            LoggingIntegration(level=None, event_level="ERROR"),
            SqlalchemyIntegration(),
            *(additional_integrations or []),
        ],
        traces_sampler=traces_sampler,
        before_send=scrub_pii,   # see §5 PII policy
        initial_scope=dict(tags={
            "service": service_name,
            "team":    team_name,
            "region":  os.getenv("DEPLOY_REGION", "unknown"),
        }),
    )
```

---

## 4. Sampling and quota budget

### Total org budget
| Category          | Monthly allocation         | Notes                                   |
|-------------------|----------------------------|-----------------------------------------|
| Errors            | [N] events/month           | See current plan in Sentry billing page |
| Transactions/Spans| [N] events/month           | Check current docs for your plan tier   |
| Attachments       | [N] GB/month               |                                         |

*Exact quota numbers depend on your Sentry plan. Check Settings → Subscription for 
current allocation. This document should reference the number, not embed it, to avoid 
stale documentation.*

### Per-service trace sample rates
Defined in the shared wrapper's `SAMPLE_BUDGET` table (see §3). Rates are set by 
the quota owner; per-service overrides require written approval and a quota impact estimate.

### DSN rate limits (hard backstops)
Each project's DSN has a per-minute rate limit configured at:
Settings → [Project] → Client Keys → [DSN] → Rate Limit

| Project              | Error rate limit   | Transaction rate limit |
|----------------------|--------------------|------------------------|
| acme-auth-api        | [N] events/min     | [N] events/min         |
| acme-payments-api    | [N] events/min     | [N] events/min         |
| acme-payments-worker | [N] events/min     | [N] events/min         |
| [...]                |                    |                        |

### Spike protection
Enabled org-wide. Reviewed under Settings → Spike Protection.  
On spike: quota owner is notified automatically by Sentry. Runbook: [link to §7].

### Quota governance
- **Quota owner:** [Name / rotation]  
- **Review cadence:** Monthly review of Stats → Usage page  
- **Escalation trigger:** Any project reaching 80% of monthly budget by the 20th  
- **Annual renegotiation:** Revisit plan tier in Q4 against growth projections

---

## 5. PII and data policy

### Data classification
| Data type            | Permitted in Sentry?       | Handling                            |
|----------------------|----------------------------|-------------------------------------|
| Error messages       | Yes (scrubbed)             | Auto-scrubbed by wrapper            |
| Stack traces         | Yes                        | No PII expected; reviewed quarterly |
| User ID (opaque)     | Yes                        | Permitted as `user.id`              |
| User email           | No                         | Scrubbed at SDK + Relay             |
| IP address           | No (EU) / Conditional (US) | Scrubbed by default; review per-region |
| Auth tokens / keys   | No                         | Scrubbed by SDK wrapper             |
| Credit card numbers  | No                         | Scrubbed by SDK wrapper + Relay     |
| Free-text user input | No                         | Excluded from breadcrumbs/context   |

### SDK-level scrubbing (defense-in-depth, first layer)
Implemented in `beforeSend` / `before_send` inside the shared wrapper.  
Scrubs: email patterns, credit card patterns, auth header values, custom fields 
listed in `PII_FIELD_BLOCKLIST` (maintained in the wrapper package).

### Relay-level scrubbing (network enforcement, second layer)
Relay runs in Managed mode inside [your network / VPC].  
PII rules configured via Sentry UI under Settings → Security & Privacy → Data Scrubbing:
- `@email:replace` on `$string`
- `@creditcard:replace` on `$string`
- `@ip:replace` on `$string`
- Custom regex patterns for [org-specific formats]

*Note: Relay Static mode was deprecated in Relay 25.9.0. Use Managed mode.*

### Data residency
- Primary region: [US / EU — select in Settings → Organization → Data Residency]
- EU customers: use EU DSN endpoints (check current docs for the exact endpoint URL)
- GDPR deletion requests: handled via Sentry's "Delete All Data for User" API endpoint 
  (Settings → Security & Privacy → User Identity)

### Audit and review
- PII scrubbing rules reviewed: Quarterly
- Owner: [Security team / Privacy officer]
- Last audit: [Date]

---

## 6. Alert routing and ownership

### Ownership rules standard
Every project must have:
1. CODEOWNERS imported (Settings → Code Mappings → Import)
2. Fallback ownership rule: `*   #[owning-team]` so all unmatched issues route to 
   the owning team rather than being unassigned

### Standard alert rule set (applied to every project)

**Alert 1 — New issue / regression**
- Type: Issue Alert
- Trigger: A new issue is created, or a previously resolved issue regresses
- Condition: Event frequency ≥ 1 in 10 minutes (prevents duplicate pages on a burst)
- Action: Notify issue owner (resolves via ownership rules / CODEOWNERS)
- Priority: High

**Alert 2 — Error rate SLO**
- Type: Metric Alert
- Metric: Number of errors (all issues) in project
- Window: 5 minutes
- Warning threshold: [N] errors/5min
- Critical threshold: [N] errors/5min  
- Action (critical): Page [team] PagerDuty rotation
- Action (warning): Post to [team] Slack channel

**Alert 3 — Crash-free session rate**
- Type: Metric Alert (Release Health)
- Metric: Crash-free session rate
- Window: 1 hour
- Critical threshold: < [X]%
- Action: Post to [team] release channel + notify release engineer on-call

**Alert 4 — Latency SLO (for APIs)**
- Type: Metric Alert (Performance)
- Metric: p95 transaction duration for [transaction name]
- Window: 5 minutes
- Critical threshold: > [N]ms
- Action: Page [team] PagerDuty

### Alert fatigue governance
- Any alert that fires more than [N] times per week without producing an engineering 
  action is reviewed within 30 days and either tuned or removed.
- Muting alerts without a linked issue or postmortem is not permitted.
- Quarterly alert review: quota owner + team leads audit all active alerts.

---

## 7. Triage runbook

This runbook is linked from every alert action. Its purpose is to get an on-call 
engineer from "paged" to "routed to the right person / action" in under 10 minutes.

### Step 1: Identify the issue (2 minutes)
- Open the alert link → lands on the Sentry issue or metric alert detail.
- Check: Is this a new issue, a regression, or a sustained volume spike?
- Check: Which project and environment? (Should be pre-filtered by the alert.)
- Check: What is the blast radius? Use the "Users Affected" count on the issue detail.

### Step 2: Check the trace (3 minutes)
- If a transaction ID is available, open it in Trace Explorer.
- Confirm whether the error is isolated to one service or crosses service boundaries.
- If the trace is broken (missing spans from a downstream service), check that 
  service's Sentry project separately — it may have its own alert.

### Step 3: Determine ownership (1 minute)
- The assignee on the issue should already be set by ownership rules.
- If unassigned: check the stack trace file paths against CODEOWNERS, assign manually, 
  file a follow-up to fix the ownership rule.

### Step 4: Assess deployability (2 minutes)
- Open Releases. Is this error appearing in a new release?
- If yes: consider rollback trigger. Check crash-free session rate on the release.
- If the crash-free rate is below [X]%, page the release engineer and initiate 
  rollback protocol.

### Step 5: Route or resolve (2 minutes)
- If you own it: open a [incident tracker] ticket linked from the Sentry issue, 
  set status to "In Progress", begin investigation.
- If it belongs to another team: assign the Sentry issue to that team, post in their 
  Slack channel with a direct link, close your alert notification.
- If it is a known flake: add to ignore list with a comment linking the tracking issue.

### Escalation path
- 0–15 min: On-call engineer for owning team
- 15–30 min: Team lead for owning team
- 30+ min with user impact: [Incident commander role / NOC]

---

## 8. Governance and review schedule

| Item                          | Cadence    | Owner              |
|-------------------------------|------------|--------------------|
| Quota usage review            | Monthly    | Quota owner        |
| Alert audit (fatigue review)  | Quarterly  | Team leads + quota owner |
| PII scrubbing rule review     | Quarterly  | Security/privacy   |
| CODEOWNERS sync               | On every merge | Automated via GitHub Action |
| Topology review (new services)| On service launch | Platform team  |
| Sampling budget re-allocation | Quarterly  | Quota owner        |
| Sentry plan tier review       | Annually (Q4) | Engineering manager |
| Wrapper package upgrade       | On release | Each service team (auto-PR bot recommended) |
```

---

## Pitfalls

**Pitfall 1: Inconsistent environment strings**
*Symptom:* Org-level dashboards show `production` and `prod` as separate environments with half the traffic each. Alerts that filter to `production` miss half of prod errors.
*Fix:* Enforce environment values in the shared wrapper. The wrapper reads from a specific env var (`SENTRY_ENVIRONMENT`) that your deployment platform sets to a canonical value. Individual services cannot override it. Treat any non-canonical value as a deploy-pipeline bug.

**Pitfall 2: Services overriding `tracesSampleRate` to 0**
*Symptom:* Traces break at the service boundary. The Trace Explorer shows spans up to service B then nothing, even though service C received the request.
*Fix:* Remove `tracesSampleRate` from per-service config entirely. All services use `tracesSampler` from the shared wrapper, which always checks `parentSampled` first. The sampling budget table in the wrapper is the only place rates are set.

**Pitfall 3: One project per environment**
*Symptom:* Teams create `payments-api-prod`, `payments-api-staging`, `payments-api-dev` as separate projects. Alert rules, ownership rules, and quota budgets must be maintained three times. Release health comparison across environments is impossible.
*Fix:* One project per service, with environment distinguished by the `environment` tag. Use alert rule environment filters (`Conditions → environment is production`) to ensure prod-only alerts don't fire on staging events.

**Pitfall 4: No quota backstop per project**
*Symptom:* One service encounters a bug that emits 50,000 events in an hour. The org's monthly quota is consumed by the 3rd of the month. All other projects are effectively dark for the rest of the month.
*Fix:* Every project's DSN has a rate limit. Spike Protection is enabled org-wide. The quota owner has a weekly alert when any project reaches 40% of its monthly share in the first half of the month.

**Pitfall 5: PII in breadcrumbs**
*Symptom:* An engineer manually adds `Sentry.addBreadcrumb({ message: "Login attempt for user@example.com" })`. Email addresses are now stored in Sentry events and flow to your US data center, violating your GDPR data processing agreement.
*Fix:* SDK-level `beforeSend` in the shared wrapper runs a regex scrubber over all breadcrumb messages before the event is sent. Relay applies the same rules at the network level as defense-in-depth. Document the data classification policy (§5 above) so engineers know not to put free-text user input into breadcrumbs or context.

**Pitfall 6: Alert routing to the wrong team because CODEOWNERS is stale**
*Symptom:* A module was moved from team A to team B three months ago. The CODEOWNERS file was updated in GitHub, but Sentry's import was never refreshed. Alerts still go to team A.
*Fix:* Automate CODEOWNERS import via a GitHub Action that triggers on changes to the CODEOWNERS file and calls the Sentry API to re-import. The Sentry API endpoint for this is documented in the integrations section of Sentry docs. Check current docs for the exact endpoint, as it may change between API versions.

**Pitfall 7: Treating this architecture document as a one-time deliverable**
*Symptom:* The document is written once, approved, and then diverges from reality as services are added, quotas change, and teams reorganize. After six months it is misleading rather than helpful.
*Fix:* Encode the governance review schedule in §8 above as recurring calendar events. Require that any new service launch includes a PR to the architecture document to add its row to the topology table. Treat documentation drift as a technical debt item with a quarterly deadline.

**Pitfall 8: Relay deployed but not tested for scrubbing**
*Symptom:* Relay is running in Managed mode, PII rules are configured, but no one has verified that the rules actually fire. An email address in a custom tag passes through untouched because the rule selector was misconfigured.
*Fix:* Maintain a scrubbing test fixture: a synthetic event with known PII fields, sent through Relay, verified to arrive at Sentry with those fields replaced. Run this test after any change to scrubbing rules. Check Sentry's Data Scrubbing preview tool (available in the UI) to validate rule selectors before applying them.

---

## Terms used

**Organization (Sentry):** The top-level billing and governance boundary in Sentry. All projects, teams, users, and quota pools live within one organization. Data residency and SSO are configured at this level.

**Team (Sentry):** A group of users that owns one or more projects. Teams are the target for alert routing and the unit of ownership assignment.

**Project (Sentry):** The unit of signal grouping in Sentry. One project receives events from one deployable artifact, shares one quota allocation, and has its own alert rules, ownership rules, and DSNs.

**DSN (Data Source Name):** A URL-format credential that routes SDK events to a specific Sentry project. Can carry per-key rate limits.

**Ownership Rules:** Per-project rules in Sentry that match incoming events (by stack trace path, module, URL, or tag) to teams or users, enabling automatic issue assignment and alert routing.

**Code Owners:** A Sentry feature that imports a GitHub/GitLab CODEOWNERS file and maps file paths in stack traces to the defined owners, keeping Sentry's ownership model synchronized with the repository's.

**Head-based sampling:** A distributed tracing strategy where the sampling decision is made at the first (head) service in a trace and propagated to all downstream services via trace headers, ensuring a trace is either complete or absent — never fragmented.

**`tracesSampler`:** An SDK callback function that receives the sampling context (including the parent service's sampling decision) and returns a sample rate between 0 and 1. Preferred over `tracesSampleRate` for any fleet with distributed tracing because it can honor parent decisions.

**`parentSampled`:** A field in the `samplingContext` object passed to `tracesSampler`, reflecting the upstream service's sampling decision. When defined, the downstream service should return this value to keep the trace whole.

**Relay:** Sentry's open-source proxy process, run within your own infrastructure, that can apply PII scrubbing, rate limiting, and event normalization before forwarding events to Sentry's ingest. Runs in Managed mode (default) or Proxy mode. Static mode was deprecated in Relay 25.9.0.

**Spike Protection:** A per-project Sentry feature that automatically detects and rate-limits event volume when it spikes significantly above the project's baseline, protecting monthly quota from sudden runaway events.

**Inbound Filters:** Server-side filters configured in Sentry's project settings that drop events before they are counted against quota. Includes pre-built filters for bots, legacy browsers, and localhost events, plus custom glob patterns.

**Quota owner:** A designated person or rotation responsible for monitoring org-wide event consumption, adjusting per-project budgets, and escalating when a project approaches its quota limit.

**Metric Alert:** A Sentry alert type that triggers on aggregate metrics (error count, transaction duration, crash-free rate) rather than on individual event patterns. The primary tool for SLO-style alerting.

**Issue Alert:** A Sentry alert type that triggers on individual issue lifecycle events (new issue, regression, first seen in environment). Best for routing ownership and triggering immediate triage.

**Data residency:** The contractual and technical guarantee that event data is stored in a specific geographic region (e.g., EU). Configured at the Sentry organization level; enforced via region-specific DSN endpoints and, on-premises, via Relay.

**PII scrubbing:** The process of detecting and removing or replacing personally identifiable information in Sentry events before they are stored. Applied at the SDK level (`beforeSend`), at the Relay layer, and via server-side scrubbing rules in the Sentry UI.

---

## Going deeper

You have now completed the full ten-rung Sentry curriculum. The architect-level move from here is to operationalize what you've designed: wire the CODEOWNERS import into CI, build the shared wrapper package and ship it to your internal registry, and schedule the first quarterly governance review before you forget.

The adjacent discipline that extends this work is **OpenTelemetry interoperability**. Sentry's SDKs increasingly support the OpenTelemetry protocol (OTLP), which means your shared instrumentation wrapper can emit to Sentry and to other backends (Grafana, Honeycomb, Datadog) from a single trace context. If your organization has heterogeneous observability tooling — Sentry for error monitoring, a separate platform for infrastructure metrics — OpenTelemetry is the unifying layer that lets distributed traces span both worlds without duplicating instrumentation code.

The final rung beyond this course is **incident post-mortem culture**: the practices, tooling, and organizational norms that turn the signal Sentry surfaces into durable improvements in system reliability. Observability is only valuable if it changes what engineers build next.
