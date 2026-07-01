# Alerting That Pages Only on Real Signal

> **An alert that fires on noise gets muted, and a muted alert is worse than none**: You learn the two alert families and when each fits, then build alerts scoped by environment and threshold so paging correlates with real user pain — the core of an on-call setup people actually trust.

**Tier:** Expert  ·  **Lesson handle:** Build one issue alert (page on a brand-new high-frequency error in prod only) and one metric alert (warn then critical as error rate or p95 crosses thresholds), route each to the right place, and justify why neither will fire on routine noise.

---

## Intuition

Imagine a hospital with two kinds of alarms. The first kind fires whenever a specific patient's heart monitor crosses a threshold — that patient, that device, that condition. The second kind fires when the aggregate stats for the whole ward deteriorate — average O2 saturation is falling, or the number of patients in distress has climbed above three. Both alarms are valid. But if you wired them badly — the per-patient alarm blaring for every routine blood-pressure reading, the ward alarm muted because nurses silenced it two years ago after too many false positives — neither would save lives.

Sentry alerting works the same way. There are exactly two families:

**Issue alerts** fire on a specific issue matching specific conditions — the equivalent of the per-patient alarm. They ask: "Did this one grouped problem just cross a threshold I care about?" They are event-driven: every time Sentry receives an event, it checks whether the issue that event belongs to now satisfies your rule's conditions.

**Metric alerts** fire when an aggregate measurement across all events in a project crosses a threshold over a rolling time window — the ward-level alarm. They ask: "Is the overall health of this project degrading right now?" They are time-series–driven: Sentry computes the metric continuously and fires when the value exceeds your critical or warning threshold.

The alert that wakes you at 3 AM had better be the patient whose heart stopped, not a nurse clicking a call button. That means you must know which family to reach for, how to scope the rule tightly, and how to set thresholds that separate real pain from routine variance.

---

## What's actually happening

### Issue alerts under the hood

When Sentry receives an incoming event it:

1. Fingerprints the event and routes it into an issue (the grouping machinery from L03).
2. Evaluates every active issue alert rule for that project, in order.
3. For each rule it checks the **When** condition (the trigger), then the **If** conditions (the filters), then fires the **Take these actions** block if both match.

The three-part structure is important to understand precisely:

**When (trigger) — what change in the issue's state or count causes evaluation:**
- *A new issue is created* — fires exactly once, the moment Sentry first sees an issue. This is the most common source of alert fatigue; unconstrained, it fires for every trivial error.
- *The issue is seen more than N times in interval* — fires when the per-issue event count crosses a threshold within a window (1m, 5m, 15m, 1h, 1d, 1w, 30d).
- *The issue is seen by more than N users in interval* — same shape but counts affected users rather than raw events.
- *The issue changes state* — fires on transitions like *resolved → unresolved* (regression) or when an issue is first seen again after resolution.
- *Issue priority changes* — a newer addition; Sentry's AI-powered priority system can change an issue's priority automatically, and this trigger lets you act on that.

**If (filters) — predicates that narrow which events qualify:**
- *Issue is older/newer than N days* — exclude ancient issues from frequency alerts.
- *The issue has happened N or more times* — a cumulative floor, separate from the windowed trigger.
- *The event's tags match* — e.g., `environment:production`, `release:2.4.1`, or any custom tag from your SDK.
- *The event's attribute matches* — e.g., error message contains a string.
- *The issue is assigned / unassigned* — useful for routing to the owning team.

**Take these actions — what happens when the rule fires:**
- Notify a Slack channel, PagerDuty service, email, webhook, or an owner defined by code ownership rules.
- Create a ticket in Jira, Linear, or similar.
- You can configure whether ANY one condition or ALL conditions must be met (AND vs. OR logic across filters).

**An important subtlety:** Issue alert rules have a per-issue cooldown. After firing for a given issue, the rule will not fire again for that same issue until the cooldown expires (by default around one hour for frequency-based rules, though this can vary). This prevents a single noisy issue from spamming you every minute. The cooldown is tied to the issue, not to the rule globally.

### Metric alerts under the hood

Metric alerts are architecturally different. They do not care about individual issues at all. They aggregate raw events across your project — or a filtered subset — and compute a function over a rolling time window. The result is compared against your threshold continuously.

**The anatomy of a metric alert rule:**

- **Metric** — what to measure. Options include:
  - *Number of errors* — raw event count.
  - *Number of unique users affected* — distinct user identities.
  - *Failure rate* — the fraction of transactions that end with an error status.
  - *p50 / p75 / p95 / p99 / p100 latency* — percentile transaction duration.
  - *Apdex* — a normalized score of user satisfaction based on a target latency.
  - *Custom metrics* — if you emit numeric metrics via the Sentry SDK's metrics API.
- **Function** — the aggregation applied: `count()`, `count_unique(user)`, `percentage(sessions_crashed, sessions)`, `p95(transaction.duration)`, `failure_rate()`, etc. For some alert types the function is fixed; for others you choose it.
- **Filter** — optional tag or attribute filters that narrow which events feed the metric. For example, `transaction:/api/checkout` isolates one endpoint; `environment:production` restricts to prod.
- **Time window** — the rolling window over which the aggregation runs. Valid values as of the time of writing: 1m, 5m, 15m, 1h, 1d, 1w, 30d. Shorter windows react faster but are noisier; longer windows are smoother but slower to detect.
- **Triggers** — one critical threshold and optionally one warning threshold. Warning fires first; critical fires if the metric deteriorates further. Recovery happens when the metric falls back below the threshold.
- **Actions** — per trigger. Warning and critical can route to different places (e.g., warning → Slack channel, critical → PagerDuty).

**Resolution:** When the metric drops back below the threshold, Sentry sends a resolution notification automatically. For PagerDuty, if you only set a critical trigger (no warning), the incident auto-resolves in PagerDuty when Sentry resolves. If you have a warning trigger as well, the PagerDuty incident may need manual resolution because the warning state does not map cleanly to PagerDuty's resolved state — check current Sentry docs for the exact behavior, since this integration detail has changed across versions.

**The `is:unresolved` default filter:** When you create a new metric alert, Sentry adds `is:unresolved` by default, meaning archived or resolved issues do not feed the metric. This is almost always what you want, but it is removable if you need to track total event volume regardless of issue state.

### Why the two families exist

The key tension is: issue alerts are *issue-scoped*, metric alerts are *project-scoped*.

If you want to be paged when a specific, newly introduced bug appears and is hitting users rapidly, use an issue alert — you care about that individual problem.

If you want to be paged when the overall error rate of your checkout flow doubles — regardless of which issues are responsible — use a metric alert. You may not care that there are 15 distinct issues; you care that something systemic has gone wrong.

Metric alerts also handle performance monitoring, which has no analog in issue alerts. There is no "issue" for "p95 latency went from 180ms to 900ms across all checkout transactions." That is purely a metric alert use case.

---

## The workflow (copy this)

### Phase 1: Build the issue alert — new high-frequency error in prod only

**Step 1: Navigate to alert creation.**

Go to **Alerts** in the left sidebar of your Sentry project, then **Create Alert Rule**. Select **Issues** as the alert type.

**Step 2: Set the trigger (When).**

Choose: *The issue is seen more than [N] times in [interval]*

Set a threshold that separates signal from noise for your project. For a low-traffic service, "more than 10 times in 5 minutes" may be meaningful. For a high-traffic API, "more than 100 times in 1 minute" may be more appropriate. Start with a threshold that corresponds to roughly 1% of your normal request volume as a rough heuristic, then tune it. Do not leave the trigger as *A new issue is created* — that fires for everything, including development noise.

**Step 3: Set the filters (If).**

Add two filters:
- **The event's tags match**: `environment` equals `production` — this is the single most important filter. Staging and development errors should not page anyone.
- **The issue is newer than**: `7 days` — prevents old, already-known issues from re-firing the alert when they have a traffic spike. You want this alert to surface *newly introduced* bugs, not archaeology.

Optionally: if you have code ownership rules configured, add a filter by assignee or team to narrow the alert to the owning team rather than all project members.

**Step 4: Set the action (Take these actions).**

For a critical new high-frequency error in production, route to your incident response channel immediately:
- Add action: **PagerDuty** → select your on-call service (appropriate for high-severity pages).
- Add action: **Notify a Slack channel** → your `#incidents` or `#eng-alerts-critical` channel.

**Step 5: Set the environment.**

At the top of the rule form there is an **Environment** dropdown (separate from the tag filter). Set it to `production`. This scopes the entire rule's event evaluation to the production environment, as a belt-and-suspenders complement to the tag filter.

**Step 6: Name and save.**

Give it a name that includes context: `[PROD] New High-Frequency Error — page on sight`. Turn it on. Note the rule ID for your records.

---

### Phase 2: Build the metric alert — warn then critical on error rate

**Step 1: Navigate to alert creation.**

In **Alerts**, click **Create Alert Rule**, then select **Metrics** (or **Number of Errors** as the metric type, depending on your Sentry plan and UI version).

**Step 2: Choose your metric and function.**

Select *Number of Errors* with the `count()` function, or for a rate-based alert, select *Error rate* (which Sentry computes as errors divided by total transactions in the window — check current docs for exact availability since the UI labels change across versions).

If you want a latency alert instead, choose *Throughput / Performance* → *p95(transaction.duration)* and specify a transaction filter like `transaction:/api/checkout`.

**Step 3: Set the time window.**

For error rate: **5 minutes** is a reasonable starting point. It reacts fast enough to catch a bad deploy within one deploy-monitoring cycle, but smooths over brief spikes from cron jobs or batch operations.

For p95 latency: **15 minutes** is often better — latency distributions are noisier, and a 15-minute p95 is a more stable indicator of real degradation than a 1-minute p95.

**Step 4: Set the filter.**

Add `environment:production`. Optionally add a transaction filter if this alert is for a specific critical path.

**Step 5: Set warning and critical thresholds.**

This is the most consequential decision in the alert. Think in terms of baselines:

- Establish your normal error count over a representative 5-minute window during peak traffic. Call this your baseline B.
- Set **Warning** at 2× B — something is going wrong, but it might be transient.
- Set **Critical** at 4× B — this is clearly bad and needs immediate response.

For p95 latency:
- If your normal p95 is 200ms, Warning at 500ms, Critical at 1000ms is a reasonable starting structure. Adjust to your SLO.

The exact numbers depend on your traffic pattern. The point is to establish them from *data*, not intuition, and to revisit them after your first few real incidents to calibrate.

**Step 6: Set actions per threshold.**

- **Warning trigger** → Slack channel (`#eng-alerts-warning`). This is informational — an engineer should look, but no one needs to be woken up.
- **Critical trigger** → Slack channel (`#eng-alerts-critical`) AND PagerDuty on-call service. This is the page.

This two-channel split is the key architectural decision: it preserves the value of both signals. If warning and critical go to the same channel, engineers eventually learn to ignore all of them because most are recoverable without action.

**Step 7: Name and save.**

Something like `[PROD] Error Rate — warn:2x critical:4x (5m window)`. This name encodes enough information that an on-call engineer can understand the rule's intent without opening it.

---

### Phase 3: Validate both alerts before you rely on them

**Test the issue alert:**
Deliberately trigger a high-frequency error in production (or a staging environment that mirrors your alert rule's filter). Watch the issue appear in Sentry and confirm the alert fires. If you cannot trigger a real error safely, use the Sentry API to send test events. Confirm the notification arrives in the correct Slack channel and PagerDuty service.

**Test the metric alert:**
Metric alerts can be harder to fire on demand. Sentry provides a **Send Test Notification** option in the alert rule detail view — use it to confirm the routing is wired correctly, even if it does not exercise the threshold logic. For full threshold testing, coordinate a controlled load test or deploy a deliberate error-injection for a short window.

**Check resolution:**
Confirm that when the error rate drops, Sentry sends a resolution notification to the same channels. Resolution notifications are as important as firing notifications — without them, engineers do not know when an incident is over.

---

## Produce the artifact

Below are two reference configurations. Treat these as specifications to fill in with your actual project values.

### Issue alert — new high-frequency error in production

```
Alert type:     Issue Alert
Project:        <your-project>
Environment:    production

WHEN:
  The issue is seen more than [50] times in [5 minutes]

IF (all of these):
  The issue is newer than [7] days
  The event's tags match:  environment = production

TAKE THESE ACTIONS:
  Notify: PagerDuty  →  <your-on-call-service>
  Notify: Slack      →  #eng-alerts-critical

Rule name:  [PROD] New High-Frequency Error — page on sight
Owner:      <owning team>
```

**Why this does not fire on noise:**
- The frequency threshold filters out one-off errors and low-volume issues.
- The "newer than 7 days" filter prevents known issues from re-paging.
- The environment filter prevents dev/staging noise from reaching on-call.
- The per-issue cooldown prevents a single noisy issue from generating repeated pages within an hour.

---

### Metric alert — error rate warn then critical

```
Alert type:     Metric Alert
Project:        <your-project>
Environment:    production

METRIC:
  Number of errors — count()
  [Optional filter: transaction:/api/checkout]

TIME WINDOW:  5 minutes

THRESHOLDS:
  Warning:   [2× baseline errors per 5-min window]
  Critical:  [4× baseline errors per 5-min window]

ACTIONS:
  Warning trigger:
    Notify: Slack → #eng-alerts-warning

  Critical trigger:
    Notify: Slack → #eng-alerts-critical
    Notify: PagerDuty → <your-on-call-service>

RESOLUTION: automatic (Sentry sends when metric drops below threshold)

Rule name:  [PROD] Error Rate — warn:2x critical:4x (5m window)
Owner:      <owning team>
```

**Why this does not fire on noise:**
- Both thresholds are derived from observed baselines, not guesses.
- The 5-minute window smooths single-event spikes (a one-off error does not move the needle).
- Warning and critical are separated by a significant margin, giving engineers time to investigate before critical fires.
- Resolution is automatic, so the channel does not accumulate stale firing notifications.

---

## Pitfalls

**Pitfall 1: Using "A new issue is created" as your primary trigger.**

This is the default trigger in the issue alert UI and the single biggest source of alert fatigue. Every new fingerprinted error fires it — including development noise that slipped past your environment filter, third-party SDKs throwing warnings, and bots probing your app. Unless you apply extremely tight filters (environment + assignee + specific tag values), this trigger will erode trust in your alerting within days.

*Fix:* Replace with "is seen more than N times in interval." The threshold gates out one-off and low-volume errors. Reserve "new issue created" for manual review workflows, not paging.

---

**Pitfall 2: Not scoping to environment.**

An issue alert rule without an environment scope evaluates events from all environments. A developer running the app locally, a CI pipeline running integration tests, and a staging deployment all feed into the same alert rule. You will page on-call for a test error.

*Fix:* Set the Environment dropdown at the top of the issue alert rule form, AND add an environment tag filter in the If block. Two layers of defense, because the dropdown and the filter behave slightly differently in edge cases (particularly when events are sent without an environment tag).

---

**Pitfall 3: Metric alert thresholds set by intuition rather than baseline.**

Setting critical at "more than 100 errors in 5 minutes" without knowing your normal rate means either the alert never fires (threshold too high) or fires constantly during normal traffic spikes (threshold too low). Either outcome destroys trust.

*Fix:* Before creating the alert, look at your error count charts in Sentry for the past two to four weeks. Identify your peak-normal value. Set warning at roughly twice that, critical at roughly four times. Revisit after your first real incident: did the alert fire at the right moment? Too early? Too late?

---

**Pitfall 4: Warning and critical routing to the same channel.**

If warning fires to `#eng-alerts-critical`, engineers learn that messages in `#eng-alerts-critical` are not always critical. Attention drifts. When a real critical fires, it is in a channel already full of warnings that resolved on their own.

*Fix:* Separate channels (or separate PagerDuty escalation policies) per severity. Warning is informational; critical is a page. The moment you conflate them, you have rebuilt the alert-fatigue problem in a new location.

---

**Pitfall 5: No resolution notification configured or noticed.**

Engineers sometimes treat alert channels as append-only logs. An incident fires, gets handled, and then the alert channel still shows the firing notification at the top of their screen the next morning. Without a resolution notification, it is unclear whether the incident is ongoing.

*Fix:* Confirm that resolution notifications are enabled (they are by default for metric alerts). For issue alerts, check whether "Resolve" notifications are enabled under the action configuration. Build a habit of looking for the resolved message before declaring an incident closed.

---

**Pitfall 6: Forgetting the per-issue cooldown on issue alerts.**

Issue alert rules do not fire for the same issue every time a new event comes in — they observe a cooldown period after firing. This is good for noise control, but it can surprise you: if you test your alert rule and then immediately try to trigger it again, it will silently not fire. Engineers sometimes conclude the rule is broken and start debugging the wrong thing.

*Fix:* Know the cooldown exists. After testing, wait for the cooldown to expire before testing again, or create a new issue (different fingerprint) for the second test.

---

**Pitfall 7: Issue alerts on old, known issues.**

A long-standing issue that has always been present at low volume might spike during a traffic event — a product launch, a sale, a viral moment. Without the "issue is newer than N days" filter, your "new high-frequency error" alert fires for an error your team already knows about and has deliberately decided not to fix yet. You wake someone up for a known-acceptable issue.

*Fix:* Add "issue is newer than 7 days" (or a threshold appropriate to your team's triage SLA) to any issue alert meant to surface newly introduced bugs. For regression alerting specifically (re-detecting issues that were marked resolved), use the "issue changes state" trigger instead.

---

**Pitfall 8: Routing all alerts to one person.**

If you configure the action as "email the project owner," you have created a single point of failure and a very tired project owner. Alerts during off-hours will be missed.

*Fix:* Route to a Slack channel that the whole team monitors, and for critical alerts route to a PagerDuty service with an escalation policy — if the primary on-call does not acknowledge within N minutes, it escalates to a secondary. This is the core of a real on-call rotation.

---

## Terms used

**Issue alert** — An alert rule that fires when a specific Sentry issue (a group of related events) matches configured trigger conditions and optional filters. Operates on individual issues, not aggregate project metrics.

**Metric alert** — An alert rule that fires when an aggregate metric computed across all events in a project (or a filtered subset) crosses a threshold over a rolling time window. Operates on project-wide measurements, not individual issues.

**Trigger (issue alert)** — The "When" condition of an issue alert: the state change or count threshold that initiates evaluation. Examples: "a new issue is created," "the issue is seen more than N times in interval," "issue changes state."

**Filter (issue alert)** — The "If" conditions of an issue alert: predicates applied to the issue or its events that must also be true before the alert fires. Examples: environment tag matches, issue is newer than N days, issue is assigned to a specific team.

**Action** — The notification step that fires when an alert's conditions are met. Actions include notifying Slack channels, PagerDuty services, email addresses, webhooks, and code ownership–based routing.

**Warning threshold** — The first, less severe threshold in a metric alert. When the metric crosses this, a lower-urgency notification fires (typically Slack only). Signals "pay attention" without requiring immediate response.

**Critical threshold** — The higher, more severe threshold in a metric alert. When crossed, the highest-urgency notifications fire, including PagerDuty. Signals "respond now."

**Time window** — The rolling interval over which a metric alert aggregates data. Valid values include 1m, 5m, 15m, 1h, 1d, and others (check current docs for the full list). Shorter windows are more reactive but noisier; longer windows are smoother but slower.

**Resolution notification** — An automatic notification sent when a metric alert's metric drops back below its threshold, signaling the incident has ended.

**Per-issue cooldown** — The period after an issue alert fires during which it will not fire again for the same issue. Prevents a single noisy issue from generating repeated pages in rapid succession.

**Environment scope** — The environment setting on an alert rule (separate from tag filters) that limits which events feed into the rule's evaluation. Setting this to `production` is the primary defense against dev/staging noise.

**Failure rate** — The fraction of transactions that end with an error status, computed as `error_transactions / total_transactions`. A core metric alert measurement for API health.

**Apdex** — Application Performance Index. A standardized score (0–1) that measures what fraction of transactions satisfy a target latency threshold, partially satisfy it (within 4× the target), or are frustrating (beyond 4×). Higher is better.

**p95 latency** — The 95th percentile transaction duration: the value such that 95% of transactions complete faster. A common performance SLO target because it captures tail latency without being dominated by rare extreme outliers.

**Code ownership routing** — Sentry's ability to route alert actions to the team or individual assigned to the affected code based on CODEOWNERS-style rules. Ensures alerts go to the team responsible for the breaking code without manual assignment.

---

## Going deeper

**Study next:**

1. **Sentry Alert Rules API** — The UI exposes most options, but understanding the API schema reveals capabilities the UI does not surface, and enables infrastructure-as-code alert management. Read `POST /api/0/projects/{org}/{project}/alert-rules/` and `POST /api/0/organizations/{org}/alert-rules/` in the Sentry API docs.

2. **Ownership Rules and Code Ownership** — Alert routing is only as good as your ownership mapping. Read the Sentry docs on CODEOWNERS integration and ownership rules to make alert routing automatic rather than manual.

3. **Sentry Workflow and Escalation** — Sentry has a workflow feature (separate from alerts) for issue triage and escalation. Understanding how issues move through states (new → in progress → resolved → regressed) and how that interacts with alert triggers unlocks more sophisticated on-call designs.

4. **On-call practices (external)** — The alerting tooling is only one third of an on-call setup. Read Google's SRE book chapters on on-call and alerting philosophy ("My Philosophy on Alerting" by Rob Ewaschuk in particular) to understand how to set thresholds that correlate with SLO burn rate rather than raw counts.

**Bridge to L09:**

You now have alerts that fire reliably and only on real signal. The next problem is upstream: even with perfect alerting, Sentry can burn through your monthly event quota on noise — a single bug loop can ingest millions of events before an alert even fires. L09 (Quotas, Noise Control, and PII Scrubbing) covers the exact order of Sentry's ingestion pipeline so you can drop noise at the cheapest stage, defend your quota budget, and scrub PII before it ever leaves your infrastructure — the complement to alert tuning that keeps the whole system sustainable.
