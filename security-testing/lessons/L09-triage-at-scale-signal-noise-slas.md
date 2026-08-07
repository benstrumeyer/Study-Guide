# L09 — Triage at Scale: Signal, Noise, and SLAs

## Intuition

An ER doesn't treat patients in the order they walk in. It sorts them by how fast they'll die without intervention, and it does that sorting *before* a doctor ever sees them — a triage nurse with a protocol, not a queue. That's the jump this lesson is about.

Up through L08 you were reading reports. One SAST run, one dependency scan, one pentest writeup — a human being could open the file and reason about each finding individually. That stops working somewhere around a few hundred open findings, and it definitely stops working at 1,000+ findings streaming in continuously from five different tools (SAST, SCA, secrets, DAST, IAST/fuzzing) across dozens of repos and services.

At that scale, "review each finding" isn't a task, it's a fantasy. What replaces it is a *system*: automated dedup and correlation, a scoring model that turns raw severity into a priority, a queue with SLA clocks attached to each priority tier, an exception process for things that will never be fixed, and a dashboard that tells you whether the system is actually working or just generating motion. Triage at scale is an engineering problem in its own right — you're building a pipeline whose product is *attention*, spent on the smallest possible set of findings that captures the largest possible share of real risk.

The core tension this lesson resolves: every tool from L02–L07 is individually tuned to maximize *recall* (don't miss a real vulnerability), which necessarily sacrifices *precision* (a lot of what it reports isn't real, or isn't worth fixing right now). Triage-at-scale is the precision layer you build on top, because nobody downstream — not a developer, not a ticket queue, not an auditor — can consume raw tool output directly.

## What's actually happening

Five tools, running on a schedule, produce a firehose. A realistic mid-size org — say 40 services, nightly SAST, SCA on every PR, weekly secrets re-scan of full git history, DAST against staging, IAST/fuzzing on two crown-jewel services — generates numbers like this:

| Tool | Typical monthly finding volume (org of 40 services) | Typical false-positive rate |
|---|---|---|
| SAST (Semgrep/CodeQL-class) | 600–900 | 30–60% (taint-tracking false paths, test code flagged as prod) |
| SCA (Snyk/Dependabot-class) | 400–700 | 10–25% "wrong," but 40-70% are *unreachable* (vulnerable function never called) |
| Secret scanning | 20–80, bursty | 15–40% (rotated keys, test/dummy fixtures, low-entropy false matches) |
| DAST | 100–250 | 20–35% (session/auth artifacts misread as vulns) |
| IAST/fuzzing | 50–150 crashes/traces | 10–20% (dedup collapses most of these; see L06) |

Sum that and you're at 1,200–2,000+ raw findings a month, every month, forever, on top of whatever backlog already exists. If your remediation capacity is (realistically) a few dozen fixed findings per engineering team per sprint, the queue grows monotonically unless triage removes noise faster than tools add it.

Three things have to happen to that firehose before a human should ever see an item in their queue:

**1. Deduplication and correlation.** The same underlying issue shows up over and over: SAST flags the same taint path on every nightly run until it's fixed; SCA flags the same CVE in every service that imports the vulnerable package; a re-scan after a merge re-reports findings that never actually changed. Without a stable identity for "this is the same finding as yesterday," every scan run looks like a new incident. The fix is a **fingerprint** — a deterministic hash computed from stable attributes of the finding (rule ID, normalized file path, code-sink location, CVE+package for SCA) — used as the dedup key so a finding has one lifecycle across many scans, not one ticket per scan run.

**2. Auto-triage before human triage.** A layer of rules — not ML, just rules, at least to start — disposes of the easy cases automatically: known test fixtures, unreachable dependency paths, findings in deprecated/archived repos, low-severity findings under an established suppression. This is the difference between a human reviewing 1,600 raw findings a month and reviewing the 150–250 that actually need a judgment call.

**3. Severity becomes priority.** CVSS score, or whatever severity the tool assigns, is an input, not the output. The output — priority — also has to account for exploitability in *your* context (is this internet-facing, is the code path reachable, is there a public exploit) and business impact (what does this service touch — PII, payments, nothing). Two findings with identical CVSS 9.8 can have wildly different real urgency; a scoring model that ignores that produces an SLA policy nobody trusts, and an untrusted SLA policy gets gamed or ignored.

Once findings are deduped, auto-triaged, and prioritized, they get an **SLA clock** — a deadline tied to priority tier that starts the moment the finding is confirmed (not the moment it's first seen — see the runbook below for why that distinction matters) — and the *system's* job becomes making sure that clock is visible, escalating when it's about to breach, and measuring, in aggregate, whether the org is actually closing the gap between findings-in and findings-fixed.

## The workflow

The end-to-end pipeline, from raw scanner output to a closed ticket:

```
[Tool output: SAST, SCA, secrets, DAST, IAST]
        │
        ▼
1. Ingest & normalize  ──► common schema (severity, tool, rule_id, location, CVSS, evidence)
        │
        ▼
2. Fingerprint & dedup  ──► collapse re-detections into one finding lifecycle
        │
        ▼
3. Auto-triage rules    ──► suppress known-noise, flag unreachable, auto-escalate criticals
        │
        ▼
4. Risk-adjusted priority ──► CVSS + exploitability + asset criticality → P0/P1/P2/P3
        │
        ▼
5. Human triage queue   ──► confirm real / mark false-positive / accept-risk / needs-more-info
        │
        ▼
6. Ticket + owner + SLA clock starts ──► routed to the owning team's tracker
        │
        ▼
7. Remediation, verification, close   ──► re-scan confirms fix; ticket closes; metrics update
```

### Step 2–3 in practice: a rules layer

The auto-triage layer is code, and it should be reviewed like code, because a bad rule silently drops real vulnerabilities. A minimal version looks like this:

```yaml
# triage-rules.yaml — runs on every ingested finding before a human ever sees it
rules:
  - name: suppress-test-fixtures
    when:
      tool: gitleaks
      file_path_matches: ["**/test/**", "**/fixtures/**", "**/*.spec.ts"]
    action: suppress
    reason: "test fixture, not a live credential"
    requires_review: false

  - name: suppress-unreachable-sca
    when:
      tool: snyk
      reachability: "no-path"      # static call-graph: vulnerable function is never invoked
      severity_in: ["low", "medium"]
    action: suppress
    reason: "unreachable per call-graph analysis"
    requires_review: true          # one human sign-off required, then it's on the clock
    expires_after_days: 90         # forces re-check — reachability can change on refactor

  - name: escalate-critical-internet-facing
    when:
      cvss_gte: 9.0
      asset_tag: "internet-facing"
    action: page
    channel: pagerduty:security-oncall
    sla_hours: 72

  - name: dedup-by-fingerprint
    when: always
    action: correlate
    fingerprint: "{tool}:{rule_id}:{normalized_file_path}:{sink_line_hash}"
```

Two things to notice. First, `suppress` and `escalate` are asymmetric in risk: auto-suppressing wrongly hides a real vulnerability, so every suppress rule that isn't dead-simple (test fixtures) carries `requires_review: true` and an `expires_after_days` — nothing gets suppressed forever without someone re-looking. Second, the fingerprint rule is what makes "backlog age" mean anything: without it, every nightly re-scan looks like 900 new findings instead of 3 new ones and 897 recurrences of ones you already know about.

### Step 4: risk-adjusted priority, not raw CVSS

| CVSS band | + Internet-facing & reachable | + Internal only, reachable | + Not reachable / dev-only | Priority |
|---|---|---|---|---|
| 9.0–10.0 | Critical | High | Medium | Context decides P0 vs P2 |
| 7.0–8.9 | High | Medium | Low | |
| 4.0–6.9 | Medium | Low | Low/backlog | |
| 0.1–3.9 | Low | Backlog | Suppress/accept | |

This table is the artifact of a real decision the security team has to own: what counts as "internet-facing," what counts as "reachable" (static call-graph? actual runtime coverage from IAST?), and who has authority to move something down a column. Skipping this step and SLA-ing on raw CVSS alone is the single most common reason triage programs collapse under their own backlog — every dependency bump gets treated with the same urgency as an unauthenticated RCE, engineers learn to ignore the queue, and the SLA becomes theater.

### Step 5–6: the human queue and ticket routing

Humans only see what survives steps 2–4. Each item in the queue gets one of four dispositions:

- **Confirmed** → ticket created in the owning team's tracker, SLA clock starts now, assignee is the service owner (from a CODEOWNERS-style mapping, not "whoever's free").
- **False positive** → disposition recorded with a reason, fed back to the tool/rule owner (this is how you tune the SAST ruleset over time — see L02).
- **Risk accepted** → a formal exception: requires a named approver (usually a security lead or the service's eng manager for anything below Critical, and a VP/CISO sign-off for Critical), a written justification, and — critically — an expiration date. An exception without an expiration date is a permanent suppression wearing a fig leaf.
- **Needs more info** → bounced back to the finding owner with a specific question; doesn't stop the SLA clock, it just runs in parallel with a shorter internal check-in.

## Produce the artifact

Three linked documents. In a real org these live together — the runbook and SLA policy are what the security team operates by, the dashboard spec is what a data/platform engineer builds against.

### 1. Triage Runbook

```
TRIAGE RUNBOOK — Security Findings
Owner: AppSec Team | Reviewed: quarterly | Applies to: SAST, SCA, secrets, DAST, IAST findings

WHEN THIS RUNS
  - Continuously, driven by the ingestion pipeline (step 1-4 automated).
  - Human triage queue reviewed daily by the on-call AppSec triager (rotation, 1 week).

STEP 1 — Confirm identity
  - Every finding must carry a fingerprint before it reaches the queue. If it doesn't
    (new tool, new rule with no fingerprint template yet), route to #appsec-eng, do not
    triage manually — fix the pipeline first. Manual triage without dedup creates
    duplicate tickets that poison the metrics.

STEP 2 — Validate the finding is real
  - Reproduce for SAST/DAST/IAST where feasible (run the PoC, hit the endpoint).
  - For SCA: confirm reachability if the tool's call-graph analysis is inconclusive
    (grep for the vulnerable function/import across the repo).
  - For secrets: confirm the credential is live (check against the secret's own service,
    e.g., does this AWS key still authenticate) — never by trying to *use* it against a
    third party.
  - Time-box this to 10 minutes per finding. If it takes longer, disposition as
    "needs more info" and route to the service owner rather than burning triager time.

STEP 3 — Assign priority (see SLA policy doc for the full table)
  - Pull CVSS/tool severity, cross-reference asset_tag (internet-facing / internal /
    dev-only) from the service registry, cross-reference reachability.
  - When automated asset tagging is missing or stale, default to the HIGHER priority band
    — never guess down.

STEP 4 — Disposition
  - Confirmed → create ticket in owning team's tracker via the routing config (below).
    SLA clock starts at ticket creation, not at first detection.
  - False positive → record reason in the tool's suppression list with fingerprint,
    triager name, date. No expiration needed if the FP is structural (e.g. rule
    definitionally can't apply to this codebase); 90-day expiration if it's
    situational (may not hold after a refactor).
  - Risk accepted → open an exception request (separate 1-page form: finding,
    justification, compensating control if any, approver, expiration — max 12 months,
    renewal requires re-justification not rubber-stamp).
  - Needs more info → tag service owner, set 3-business-day internal check-in.

STEP 5 — Escalation
  - Any Critical finding untriaged after 4 business hours auto-pages AppSec on-call.
  - Any confirmed finding within 24 hours of SLA breach auto-notifies the assignee's
    manager (see SLA policy doc, escalation column).
  - Any exception request for a Critical finding requires CISO sign-off before it's valid.

TICKET ROUTING (owning-team mapping, excerpt)
  payments-service      → JIRA project PAY, default assignee: payments-oncall
  auth-service           → JIRA project AUTH, default assignee: identity-team-lead
  *-internal-tools       → JIRA project TOOLS, default assignee: platform-oncall
  unmapped repos         → JIRA project APPSEC-UNOWNED, weekly review to find an owner
```

### 2. Severity-Based Remediation SLA Policy

```
REMEDIATION SLA POLICY — v1

Priority   CVSS/Risk band            Example                                Fix SLA     Escalation on breach
P0/Critical CVSS ≥9.0 AND             Unauthenticated RCE on an              72 hours    Immediate page to on-call +
            internet-facing/reachable internet-facing payments API                       manager + VP Eng notified

P1/High     CVSS 7.0-8.9, reachable,  SQLi in an internal admin tool;         14 days     Slack #sec-escalations +
            OR any confirmed          live credential committed to a                     assignee's manager cc'd
            leaked live secret       private repo

P2/Medium   CVSS 4.0-6.9, or High     Reflected XSS with low-impact          45 days     Included in weekly AppSec
            severity but not         payload; SCA finding reachable but                  report to eng leadership
            reachable/internet-facing behind auth in an internal tool

P3/Low      CVSS <4.0, or any        Missing security header; verbose        90 days OR  None — batched into
            finding in a dev-only/    error message in a non-prod env;        next        quarterly cleanup sprint
            non-production asset      style-level SAST finding                 planned refactor

EXCEPTIONS (risk acceptance)
  - Any finding may be risk-accepted instead of fixed, but requires:
      1. Written justification (why remediation isn't happening in-SLA)
      2. Compensating control, if any (WAF rule, network segmentation, monitoring)
      3. Named approver: P2/P3 → eng manager; P1 → AppSec lead; P0 → CISO
      4. Expiration date, max 12 months, auto-reopens on expiry for re-triage
  - Exceptions do not stop the finding counting against "backlog age" metrics —
    they stop it counting against "SLA breach" metrics. This distinction is
    deliberate: leadership should still see the risk exists, just not see it
    misclassified as "the team is failing to fix things."

SLA CLOCK RULES
  - Starts at ticket creation (post human-confirmation), not at first tool detection.
  - Pauses only for "needs more info" state, max 3 business days per pause.
  - Re-opened findings (regression after a fix that didn't hold) restart the clock
    from zero and are flagged separately in metrics — this is a different failure mode
    (verification gap) than a slow initial fix.
```

### 3. Metrics Dashboard Spec

```
METRICS DASHBOARD — Security Findings
Refresh: hourly ingest, dashboard cache TTL 15 min
Data source: findings table (see schema below) + tickets table (join on ticket_id)

Schema (findings table, minimum viable columns):
  fingerprint, tool, rule_id, severity_raw, priority, status
  (open/confirmed/false_positive/risk_accepted/fixed/reopened),
  asset_tag, first_seen_at, triaged_at, ticket_created_at, resolved_at,
  sla_days, disposition_reason

PANEL 1 — Backlog age by severity (stacked histogram)
  Buckets: 0-7d, 8-14d, 15-30d, 31-60d, 61-90d, 90d+
  Filter: status = 'confirmed', excludes risk_accepted
  Purpose: surfaces findings quietly aging past their SLA before they show as "breached"

PANEL 2 — SLA compliance % (scorecard, one per priority tier)
  = (findings resolved within sla_days) / (all findings due for resolution this period)
  Rolling 30-day and 90-day views side by side — 30-day catches recent regressions,
  90-day smooths out sprint-to-sprint noise

PANEL 3 — MTTR trend by severity (line chart, weekly buckets, 6-month window)
  MTTR = AVG(resolved_at - ticket_created_at) for status = 'fixed'
  Split reopened findings into a separate line — blending them hides verification gaps

PANEL 4 — False-positive rate by tool (bar chart, 90-day rolling)
  = COUNT(disposition = 'false_positive') / COUNT(triaged) GROUP BY tool
  Purpose: this is the feedback signal for tuning tool configs (L02-L07); a tool
  trending upward in FP rate over time means its ruleset needs pruning, not that
  triagers need to work faster

PANEL 5 — Findings by source, open vs closed trend (stacked area, monthly)
  Shows whether the org is gaining or losing ground per tool — if SCA's open count
  climbs every month, either remediation capacity or the auto-suppress rules need
  attention

PANEL 6 — Exception register (table, not chart)
  All risk_accepted findings with approver, justification, expiration date, days
  until expiry sorted ascending — this is the list someone reviews every month so
  exceptions don't silently become permanent

Example queries backing Panels 1 & 3:

  -- Panel 1: backlog age past SLA
  SELECT severity, tool,
         DATE_DIFF('day', ticket_created_at, CURRENT_DATE) AS age_days,
         sla_days,
         DATE_DIFF('day', ticket_created_at, CURRENT_DATE) - sla_days AS days_over_sla
  FROM findings
  WHERE status = 'confirmed'
  ORDER BY days_over_sla DESC;

  -- Panel 3: MTTR by severity, fixed findings, last 90 days
  SELECT severity,
         AVG(DATE_DIFF('hour', ticket_created_at, resolved_at)) AS mttr_hours,
         COUNT(*) AS n_resolved
  FROM findings
  WHERE resolved_at >= CURRENT_DATE - INTERVAL '90 days'
    AND status = 'fixed'
  GROUP BY severity;
```

Together these three documents are the operating system for everything upstream: the runbook says what a human does with a finding, the SLA policy says how fast, and the dashboard says whether the whole apparatus is actually working — the deliverable this lesson asks for isn't "write some queries," it's "define the system well enough that two different AppSec engineers, six months apart, triage the same finding the same way."

## Pitfalls

- **Alert fatigue disguised as thoroughness.** Routing every raw tool finding straight into an engineer's ticket queue with no dedup or auto-suppress layer trains engineers to ignore the security label entirely — by the time something truly critical shows up, it's findings item #400 that week.
- **SLA gaming.** Once SLA compliance is a metric leadership watches, tickets get closed as "fixed" or "false positive" under deadline pressure without real remediation or real verification. Counter: re-scan must confirm the fix before a ticket closes (automated, not self-attested), and reopened findings get tracked as a distinct, visible metric.
- **Suppression without an expiration date.** A "false positive" or "risk accepted" disposition that never gets revisited is how a real vulnerability sits unaddressed for years under a label that says it's handled. Every suppression needs a review date, full stop.
- **Severity ratings that ignore business context.** Treating a CVSS 9.8 in a dead internal tool the same as a CVSS 9.8 in the public payments API burns the same 72-hour SLA on both, which either exhausts the team or trains them to quietly ignore the SLA. Reachability and asset criticality aren't optional inputs — they're what make the priority band trustworthy.
- **Tool sprawl without correlation.** The same CVE, reported by SCA on 12 different services that all import the same vulnerable shared library, looks like 12 separate findings without a shared fingerprinting scheme — and gets triaged, ticketed, and tracked 12 separate times instead of once with 12 affected assets.
- **Metrics that measure activity, not risk reduction.** "Number of tickets closed this month" goes up even if the team is closing 200 trivial Low findings and ignoring three aging Criticals. MTTR and SLA-compliance-by-severity, not raw throughput, are the numbers that matter.
- **No clear ownership model.** A finding without a mapped owning team sits in an "unowned" bucket indefinitely — this is often the largest hidden chunk of the backlog, and it's an org-design failure (see L10), not a tooling failure.
- **Exception approval with no seniority gate.** If any engineer can self-approve a risk acceptance on their own Critical finding, the exception process is a rubber stamp, not a control — approval authority has to scale with severity.
- **Auto-suppress rules that are too broad.** A rule meant to catch test fixtures written as `file_path_matches: ["**/test/**"]` will also suppress a real credential accidentally committed to a directory named `test-data-migration/` in production code. Suppress rules need the same code review rigor as the scanners themselves.

## Terms used

- **Fingerprint / dedup key** — a deterministic hash of a finding's stable attributes (tool, rule, normalized location, CVE+package) used to recognize "this is the same finding as last scan," not a new one.
- **MTTR (Mean Time To Remediate)** — average time from ticket creation (post-triage) to verified fix, usually tracked per severity tier.
- **MTTD (Mean Time To Detect)** — average time from a vulnerability existing in the codebase to a tool first flagging it; a separate metric from MTTR, upstream of triage.
- **SLA (Service-Level Agreement) clock** — the deadline attached to a finding's priority tier; when it starts, pauses, and what breaching it triggers are policy decisions, not defaults.
- **False-positive rate** — the share of triaged findings a human disposition as not-real, tracked per tool as a feedback signal for tuning that tool's ruleset.
- **Reachability analysis** — for SCA specifically, whether the vulnerable function in a dependency is actually called by your code (via static call-graph or dynamic coverage), used to downgrade priority on findings that can't be exploited as shipped.
- **Backlog age** — how long a confirmed, open finding has existed past its SLA clock start; the leading indicator that predicts SLA breaches before they happen.
- **Risk acceptance / exception** — a formal, time-boxed, approved decision not to fix a finding within its normal SLA, distinct from ignoring it.
- **Asset criticality / asset tag** — a service-level attribute (internet-facing, handles PII, internal-only, dev-only) used alongside CVSS to compute risk-adjusted priority.
- **Suppression** — marking a finding as not requiring action (false positive or accepted noise), which should always carry a reason and, for anything non-structural, an expiration.

## Going deeper

- Ladder context for what a "finding" actually is: [[../owasp-top-10/_index.md]], [[../software-quality-metrics/_index.md]]
- Where these findings come from: `./L02-reading-a-sast-report.md`, `./L03-dependencies-are-attack-surface.md`, `./L04-secrets-dont-belong-in-git-history.md`, `./L05-attacking-your-own-app-dast.md`, `./L06-instrumented-testing-iast-fuzzing.md`, `./L07-human-layer-pentesting-red-teaming.md`
- Where triage output plugs into the delivery pipeline: `./L08-wiring-into-the-pipeline.md`, [[../cicd-pipelines/_index.md]], [[../release-management/_index.md]]
- Ticketing/ownership mechanics: [[../code-review/_index.md]], [[../risk-management/_index.md]]
- What happens when a Critical finding turns out to be actively exploited rather than just theoretically dangerous: [[../incident-response/_index.md]]
- Compliance-driven SLA requirements (some regimes mandate remediation timelines by law): [[../privacy-compliance-law/_index.md]]
- Scaling this system across an entire org rather than one team's queue — tool strategy, risk tiering, culture: `./L10-architect-org-wide-security-program.md`
