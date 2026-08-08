# Alerts, Service Levels, and Error Budgets
> **From noise to trust**: Move beyond ad-hoc thresholds to SLO-driven alerting with error budgets that your team will actually act on.

**Tier:** Expert  ·  **Lesson handle:** Define one SLO (with its SLI as a NRQL query) for a real service, then create a multi-signal alert condition that pages on meaningful budget burn — and write a short justification for the threshold/window choices and how you kept it from being noisy.

---

## Intuition

Imagine you run a bakery. You could hang a smoke detector that screams every time the oven gets hot — but ovens are supposed to get hot, and now your staff ignores the detector. Or you could define what "good" baking looks like (temperature steady, bread rising, no char smell), track that continuously, and only sound an alarm when the day's batch is on track to be inedible before closing time.

That second bakery is running on Service Level Objectives.

The first bakery is how most teams start with alerting. They pick a threshold that feels dangerous ("error rate above 5%"), fire off a PagerDuty call at 2 a.m., the on-call engineer logs in and finds it was a ten-second blip during a deploy, resolves the alert, and goes back to bed. Three nights later, the same thing happens. Within a month, the on-call rotation has learned to silence that alert in their sleep — which means the one time it's real, nobody moves.

The antidote is a deliberate progression:

1. **Define what "good" means for a user** — that's your SLI (Service Level Indicator).
2. **Decide how often "good" must be true** — that's your SLO (Service Level Objective).
3. **Budget the allowed badness** — that's your error budget.
4. **Alert on meaningful consumption of that budget** — that's burn-rate alerting.
5. **Let everything else — noisy thresholds, deploy spikes, expected patterns — stay quiet**.

New Relic's alerting system gives you every primitive needed for this: NRQL alert conditions with static, baseline, and anomaly thresholds; signal handling (gap filling, loss-of-signal); FACET for multi-signal conditions; policies and workflows that route issues to the right place; and a native Service Level Management feature that computes SLIs, error budgets, and burn rates directly from your NRDB data.

---

## What's actually happening

### The alert pipeline, top to bottom

When you create a NRQL alert condition in New Relic, here is what happens under the hood:

**1. Streaming evaluation.** New Relic runs your NRQL query continuously against a sliding aggregation window. Every window produces a value. That value is compared to the threshold you set. If it crosses the threshold for a configured duration, an **incident** opens.

**2. Incidents roll up into issues.** Multiple incidents — whether from the same condition or correlated ones — are grouped by New Relic into a single **issue**. Correlation logic considers time overlap, entity relationships, and metadata. The issue is the unit you act on; the incident is the underlying signal.

**3. Policies and workflows route issues.** A **policy** is a container for conditions that share an incident-grouping strategy. A **workflow** watches for issues matching a filter and sends them to one or more **destinations** (Slack, PagerDuty, email, webhooks, etc.). Policies and workflows are separate: a policy defines grouping behavior; a workflow defines routing behavior.

**4. Destinations receive the notification.** A destination is a configured integration — a specific Slack channel, a PagerDuty service key, a webhook URL. Destinations are reusable across workflows.

```mermaid
flowchart TD
    A["NRQL condition evaluates<br/>on a sliding window"] --> B{"Threshold breached<br/>for configured duration?"}
    B -- No --> A
    B -- Yes --> C["Incident opens<br/>(one per breaching facet value)"]
    C --> D["Policy groups incidents<br/>into an Issue"]
    D --> E["Workflow matches Issue<br/>against its filter"]
    E --> F["Destination notified<br/>(Slack, PagerDuty, webhook)"]
```

*Four handoffs between "a number crossed a line" and "a human's phone buzzes" — each one is a place noise can be filtered or amplified.*

### Three threshold types — choose deliberately

#### Static threshold
The simplest: "alert when error rate exceeds 2% for at least 5 minutes." The number is fixed. Use this when the signal has a hard upper bound that is meaningful regardless of baseline — disk space, error rate on a payment endpoint, security event counts.

**Risk:** If your baseline legitimately varies — traffic is 10x higher on Mondays — a static threshold will either miss real events at low traffic or fire constantly at high traffic.

#### Baseline threshold (dynamic)
New Relic computes a rolling historical baseline for your signal, then alerts when the signal deviates from that baseline by a configured number of standard deviations (you set the multiplier). The baseline window used for the calculation is roughly the past few hours to days of behavior at that time-of-day and day-of-week; the exact lookback is managed internally and adjusts automatically.

Use baseline alerting for signals that have legitimate cyclical patterns — request throughput, cache hit rates, queue depths — where you care about "unusual" rather than "above X."

**Risk:** Baseline alerts can be slow to fire on gradual degradations. If your service slowly gets worse over two weeks, the baseline slowly follows it. Use error budget burn rates (see below) to catch slow burns.

#### Anomaly threshold
Anomaly detection extends baseline alerting with upper/lower bound controls. You can set the condition to fire only on upper deviations (your error rate jumped up), only lower (your throughput dropped), or both. This is the same mechanism as baseline but surfaced in the UI with more direction control. In the NerdGraph API both appear under `baseline` type with direction parameters.

### FACET: one condition, many signals

When your NRQL query includes a `FACET` clause, New Relic creates one tracked signal per unique facet value. A single condition like:

```sql
SELECT count(*) FROM TransactionError
WHERE appName = 'checkout-service'
FACET host
```

...will open individual incidents per host that violates the threshold. This is enormously more efficient than creating one condition per host manually. However, it has an important implication: **at high cardinality, a single condition can open hundreds of incidents simultaneously**, which can be worse than the problem you were monitoring.

Rule of thumb: FACET is excellent for service-level groupings (`FACET service.name`, `FACET environment`, `FACET httpResponseCode`). Be cautious with high-cardinality dimensions like `FACET userId` or `FACET traceId`.

### Signal handling: gaps and loss-of-signal

Two failure modes trip up almost every team eventually.

**Gap filling** handles the case where your query returns no rows for a window — maybe the service is idle at 3 a.m. and produces no transactions. Without gap filling, New Relic has no value to evaluate. You can configure it to fill gaps with:
- The **last known value** (good for metrics that don't change when idle)
- A **static value** (e.g., fill with `0` — useful for error counts where no data means no errors)
- **None** (leave the gap — the condition simply doesn't fire while gapped)

**Loss of signal** is distinct: it fires an alert *because* data stopped arriving, not because a threshold was breached. This is critical for detecting dead services. If your payment processor stops sending spans entirely, a threshold-based alert will never fire (there's nothing to threshold on). A loss-of-signal action will. You configure a "signal expiration time" — how long to wait after the last data point before considering the signal lost — and choose an action: open a new incident, close existing incidents, or both.

The "false silence" anti-pattern: services go dark and no alert fires because nobody configured loss-of-signal. This is among the most dangerous blind spots in observability.

### Evaluation windows and aggregation

Every NRQL condition has an **aggregation window** (how much time each evaluated bucket spans, default 1 minute, configurable from 30 seconds to 120 minutes) and an optional **slide-by interval** for sliding window aggregation.

**Sliding windows** overlap the evaluation buckets, producing smoother values. Instead of one discrete minute-by-minute chart, you get a rolling average across the window. This is particularly valuable for sparse signals or bursty traffic where a standard tumbling window might catch a spike just by being unlucky with timing. When enabled, you set both the window size and the slide-by interval — a 5-minute window with a 1-minute slide re-evaluates every minute but over the past 5.

**Evaluation offset** (now deprecated in favor of explicit aggregation methods) controlled how long New Relic waited for late data. The replacement approach uses `aggregation_method` (event flow, event timer, or cadence) to handle late-arriving data. For most NRQL alert conditions targeting APM or infrastructure data, the defaults handle this correctly. For custom events or infrequent metrics, choose "event timer" with a generous timer window (check current docs for supported values).

### The incident grouping decision

Inside a policy, you choose how incidents from its conditions group into issues:

- **One issue per policy** — all incidents across all conditions in this policy collapse into a single issue. Useful for a "checkout service health" policy that monitors many signals but represents one service.
- **One issue per condition** — each condition creates its own issue. More granular; better when conditions represent independent concerns.
- **One issue per condition and signal** (with FACET) — each facet value gets its own issue. Maximally granular; use when each FACET value genuinely requires independent action.

Getting this wrong is a primary driver of alert fatigue. If you route 40 separate issues to PagerDuty for a single deploy regression, the on-call engineer gets 40 pages. Group them into one.

---

## Service Level Management: the right level of abstraction

New Relic's Service Level Management (SLM) feature builds the SLO machinery directly on top of NRDB. Here is what it actually does:

**SLI (Service Level Indicator):** A ratio — good events divided by total events over a rolling window. You define "good" with a NRQL `WHERE` clause. New Relic stores the ratio using the events-to-metrics pipeline for efficiency and long retention.

**SLO:** A target attainment percentage over a time window (7 days, 28 days, rolling). "99% of requests should complete successfully within 500ms over any 28-day rolling window."

**Error budget:** The inverse. A 99% SLO over 28 days means you can have 1% bad events — about 403 minutes of full outage, or proportionally more if the degradation is partial.

**Burn rate:** How fast you're consuming the error budget *right now*, relative to the rate that would exhaust it exactly at the end of the SLO window. A burn rate of 1.0 means you're consuming budget at exactly the sustainable pace. A burn rate of 14.4 means you'd exhaust a 28-day budget in 2 days (28 / 14.4 ≈ 2 days). The Google SRE book's recommended "fast burn" threshold is approximately 14.4× for a 1-hour alert window.

New Relic pre-configures three alert types in the SLM UI based on these Google SRE recommendations:
- **Fast burn alert** — burn rate exceeds a high multiple over a short window (e.g., 1 hour). Page immediately.
- **Slow burn alert** — burn rate exceeds a moderate multiple over a longer window (e.g., 6 hours). Ticket urgently.
- **Error budget remaining** — a percentage-based threshold that fires when the budget is significantly depleted (e.g., less than 25% remaining at any point in the SLO window).

These are starting points. You should adjust the multipliers based on your SLO window length and your team's incident response capacity. Check current New Relic documentation for the exact default values they apply.

---

## The workflow (copy this)

### Phase 1: Define the SLO

**Step 1.** Navigate to **All Entities** or your APM service, then open **Service Levels** in the left nav (or go directly to **one.newrelic.com → Service Levels**).

**Step 2.** Click **Add a service level**. Select your entity (the APM service, browser app, or synthetic monitor you want to cover). New Relic will suggest SLIs based on the entity type — for an APM service you'll typically see options for request success rate and request latency.

**Step 3.** Review or customize the "good" query. The default for a request success rate SLI looks roughly like:

```sql
-- Valid events (denominator): all non-health-check web transactions
FROM Transaction
SELECT count(*)
WHERE transactionType = 'Web'
AND request.uri NOT LIKE '/health%'

-- Good events (numerator): successful ones under latency threshold
FROM Transaction
SELECT count(*)
WHERE transactionType = 'Web'
AND request.uri NOT LIKE '/health%'
AND httpResponseCode < 500
AND duration < 0.5
```

You write two NRQL queries: one for the denominator (all events that count) and one for the numerator (events that met your definition of good). The SLI attainment is `good / total * 100`.

**Step 4.** Set the SLO target (e.g., `99.5`) and the SLO period (7 days or 28 days). 28 days is the Google SRE recommendation for mature services; 7 days is more appropriate when you're still calibrating.

**Step 5.** Save. Wait ~10 minutes for the events-to-metrics pipeline to populate scores. The SLM dashboard will show current attainment, error budget remaining, and burn rate.

### Phase 2: Create the alert conditions

**Step 6.** In the SLM UI, find the **Alert** tab for your new SLO. Click **Add alert**. You'll see the three pre-configured burn-rate alert types. Select "Fast burn" first.

**Step 7.** Review the generated condition. It will be a NRQL alert condition querying the SLM-generated events-to-metrics data. Note the burn rate threshold and evaluation window. Adjust if needed for your context (see Pitfalls below).

**Step 8.** Assign it to a policy. If you don't have one, create one named `<service>-slo-alerts`. Choose the grouping strategy: for SLO burn alerts, "one issue per condition" is usually right — each alert type (fast burn, slow burn) should create its own issue.

**Step 9.** Repeat for "Slow burn" and optionally "Error budget remaining" alerts.

### Phase 3: Wire up the workflow

**Step 10.** Navigate to **Alerts → Workflows**. Click **Add a workflow**.

**Step 11.** Set the filter to match your policy: `Issue.policyName = '<service>-slo-alerts'`. You can also filter by priority level (Critical vs. Warning).

**Step 12.** Add a notification destination. For a high-priority SLO burn alert, this is typically PagerDuty (critical) or Slack (warning). Configure the destination under **Alerts → Destinations** first if you haven't.

**Step 13.** Set the notification triggers: at minimum, "Issue created" and "Issue resolved". Optionally "Issue acknowledged." Do not add every state transition — this is a noise amplifier.

**Step 14.** Save and test with a synthetic incident or by temporarily lowering the SLO target to force a burn.

### Phase 4: Add a supporting NRQL condition (the multi-signal condition)

The SLM alerts cover the SLO. You also want a supporting condition that catches pathological individual signals — like a single host flooding errors — before they grow into a budget-level problem.

**Step 15.** Create a new NRQL alert condition manually: **Alerts → Alert Conditions → Create a condition**.

**Step 16.** Write a FACET query:

```sql
SELECT percentage(count(*), WHERE httpResponseCode >= 500) AS 'error_rate'
FROM Transaction
WHERE appName = 'checkout-service'
AND transactionType = 'Web'
FACET host
```

**Step 17.** Choose threshold type: **static**. Set a Warning threshold (e.g., 2% for 3 minutes) and a Critical threshold (e.g., 5% for 2 minutes).

**Step 18.** Configure signal handling:
- **Gap filling**: Static value `0` (no requests = no errors).
- **Loss of signal**: Expiration time of 10 minutes; action: open new incident.

**Step 19.** Set the aggregation window to 1 minute with a 3-minute slide-by (sliding window). This smooths deploy-time spikes.

**Step 20.** Add this condition to the same policy. Assign it to a separate workflow that routes to Slack (not PagerDuty) — it's a supporting signal, not a wake-up call.

### Phase 5: Write your justification

Before considering this done, write three sentences:

1. **Why this threshold and window?** Example: "We chose a 5% critical threshold with a 3-minute sliding window because our baseline error rate is 0.1–0.3%, so 5% represents a genuine incident, and the 3-minute slide prevents single-request anomalies from waking anyone up."
2. **How did you prevent noise?** Example: "We excluded health-check URIs from both SLI queries, used gap-fill-with-zero for idle windows, and routed the supporting FACET condition to Slack rather than PagerDuty."
3. **What signals the SLO is untrustworthy?** Example: "If the error budget reads 100% remaining for more than 3 days in a row, the 'good events' query is probably too permissive and we should revisit the definition."

---

## Produce the artifact

Below is a filled-in template. Adapt the service name, numbers, and SLO target to your real service. This is the artifact you walk away from this lesson having produced.

```markdown
## SLO Definition: checkout-service request success

### Service: checkout-service (APM entity)
### SLO window: 28 days rolling
### Target: 99.5% attainment

---

### SLI — Denominator (valid events)
```sql
FROM Transaction
SELECT count(*)
WHERE appName = 'checkout-service'
AND transactionType = 'Web'
AND request.uri NOT LIKE '/health%'
AND request.uri NOT LIKE '/ready%'
```

### SLI — Numerator (good events)
```sql
FROM Transaction
SELECT count(*)
WHERE appName = 'checkout-service'
AND transactionType = 'Web'
AND request.uri NOT LIKE '/health%'
AND request.uri NOT LIKE '/ready%'
AND httpResponseCode < 500
AND duration < 0.8
```

**Latency target rationale:** 800ms p95 is our current measured SLA in contracts.
**Error definition:** HTTP 5xx only. 4xx are client errors, not service failures.

---

### Error budget math
- SLO: 99.5% over 28 days
- Allowed bad events: 0.5% of total
- In time terms (if all traffic is equal): ~201 minutes of full outage per 28-day window

---

### Alert conditions

| Name | Type | Threshold | Window | Destination | Justification |
|---|---|---|---|---|---|
| Fast burn (SLO) | Burn rate (auto) | ~14.4× over 1h | 1 hour | PagerDuty Critical | Exhausts 28-day budget in <48h |
| Slow burn (SLO) | Burn rate (auto) | ~6× over 6h | 6 hours | PagerDuty Warning / Slack | Exhausts budget in ~5 days |
| Per-host error rate | Static FACET | Warn 2%/3min, Crit 5%/2min | 3-min sliding | Slack | Catches host-level failures early |
| Loss of signal | Signal expiry | 10 min no data | N/A | PagerDuty Critical | Catches silent failures |

---

### Noise reduction decisions
1. Health/readiness endpoints excluded from SLI (they are not user requests).
2. Gap fill = 0 on per-host condition (idle hosts produce no errors).
3. FACET is on `host` only — low cardinality, each value is independently actionable.
4. Sliding window on per-host condition absorbs deploy-time blips.
5. Slow burn routes to Slack, not PagerDuty — it's a trending signal, not an emergency.

---

### Justification statement
We chose a 99.5% SLO based on our contractual SLA minus a 0.4% buffer for internal response time before customers notice. The fast-burn threshold (~14.4×) is the Google SRE book recommendation for a 28-day window and 1-hour detection window; it gives us confidence that if it fires, the service is genuinely on track to exhaust the month's budget in days, not weeks. The slow-burn threshold (~6×) catches the "boiling frog" scenario where the service degrades gradually. We route slow-burn to Slack rather than PagerDuty because it requires attention, not an emergency response. The per-host FACET condition exists to catch host-level failures before they accumulate into budget-level damage; it routes to Slack to avoid duplicate pages on the same event that the SLO condition will eventually catch.
```

---

## Pitfalls

### Pitfall 1: Alerting on the same signal twice, differently
**Symptom:** Both a raw error-rate threshold condition and a burn-rate condition fire on the same event, creating two PagerDuty pages for one incident.
**Fix:** Use grouping strategy. Put both conditions in the same policy with "one issue per policy" grouping, or route them to different destinations with different severity. The SLO burn alert is the authoritative page; raw threshold alerts are supporting context.

---

### Pitfall 2: Including infrastructure noise in the SLI denominator
**Symptom:** Your SLO attainment drops during every deploy because 503s during pod restarts count as failures, burning error budget for a planned operation.
**Fix:** Exclude known-noisy conditions from the "valid events" query. Common exclusions: health check endpoints, requests during rolling restart windows (if you can tag them), synthetic monitors. Alternatively, define your SLO as "production user traffic" and make that explicit in the WHERE clause. Burning budget during planned maintenance is a business choice — be explicit about whether you allow that or prefer to pause SLO tracking.

---

### Pitfall 3: Loss-of-signal on a FACET condition
**Symptom:** You enable loss-of-signal on a condition that FACETs by host. When a host scales in normally (autoscaling), every deprovisioned host fires a loss-of-signal incident.
**Fix:** Either disable loss-of-signal on FACET conditions with dynamic membership, or scope the FACET to stable entities (services, environments) that don't come and go. Put loss-of-signal monitoring on a separate, non-faceted condition that monitors the aggregate signal.

---

### Pitfall 4: Setting the SLO target too high before you have baseline data
**Symptom:** You set 99.9% because it "sounds right," but your service historically runs at 99.7%. You're permanently over budget from day one, burning budget continuously, and every alert fires.
**Fix:** Measure first, then target. Run your SLI query against 30–90 days of historical data before setting the target. A good starting SLO is at or just below your historical p50 attainment, then ratchet up as you improve the service. An SLO you can't meet trains your team to ignore it.

---

### Pitfall 5: Not excluding health and readiness endpoints
**Symptom:** Kubernetes liveness probes hit `/health` every few seconds. They're included in your SLI denominator and numerator. They inflate your "good event" count and occasionally fail during restarts, burning budget for a non-user-facing event.
**Fix:** Explicit `AND request.uri NOT LIKE '/health%' AND request.uri NOT LIKE '/ready%'` in both denominator and numerator queries. Do this before you set your SLO target.

---

### Pitfall 6: Using a static threshold where a baseline would serve better
**Symptom:** Your checkout service handles 100 RPS on weekdays and 20 RPS on Sunday mornings. You set a static threshold of 50 errors/minute. It never fires on Sunday (20 × any rate < 50) but fires every busy Friday afternoon (100 × 0.5 = 50, which is only a 0.5% error rate).
**Fix:** For rate-based signals, use percentage rather than count. `SELECT percentage(count(*), WHERE httpResponseCode >= 500)` — now 0.5% is 0.5% regardless of traffic volume. Reserve baseline thresholds for signals where even the percentage is expected to vary cyclically.

---

### Pitfall 7: Every workflow routes to PagerDuty
**Symptom:** On-call rotation receives 200 pages per week, most of which are resolved automatically or require no action within minutes of firing.
**Fix:** Establish a severity contract. Critical (page, SLO fast-burn, loss-of-signal, security events) → PagerDuty. Warning (SLO slow-burn, per-host anomalies, synthetic degradations) → Slack. Informational (deploy events, capacity headroom) → dashboard only or a low-priority Slack channel. Enforce this in workflow filters, not in individual condition settings — it's easier to reason about and audit.

---

### Pitfall 8: Forgetting the "resolved" notification
**Symptom:** Engineers receive a page at 2 a.m. and start investigating. The issue resolves at 2:17 a.m. Nobody gets notified. Engineer continues troubleshooting until 4 a.m.
**Fix:** Always configure "Issue resolved" as a notification trigger in your workflow, in addition to "Issue created." This is an opt-in in New Relic workflows, not a default.

---

### Pitfall 9: Burn rate threshold not calibrated to your SLO window
**Symptom:** You have a 7-day SLO window but kept the default fast-burn threshold that was calculated for a 28-day window. You now require a 4× higher burn rate before alerting, which means your budget can be fully exhausted before you're paged.
**Fix:** Recalculate burn rate thresholds when you change your SLO window. The general formula for a fast-burn threshold (for a 1-hour alert window) is:

```
burn_rate_threshold = (tolerated_budget_consumption_fraction × SLO_period_hours) / alert_window_hours
```

For a 99.5% SLO over 7 days, if you're willing to tolerate consuming 5% of the budget in the first 1-hour window before alerting:
```
(0.05 × 168 hours) / 1 hour = 8.4×
```

Compare with 28-day equivalent: `(0.05 × 672) / 1 = 33.6×`. Very different. New Relic's pre-configured values assume 28 days. Check current documentation for the exact defaults applied.

---

## Terms used

**Aggregation window** — The time bucket duration over which NRQL aggregates data before the result is evaluated against a threshold. Default 1 minute; configurable from 30 seconds to 120 minutes.

**Anomaly threshold** — An alert condition threshold type that fires when a signal deviates from its dynamically computed baseline by a configured number of standard deviations, with optional upper/lower directionality.

**Baseline threshold** — A threshold type where New Relic computes an expected value range from historical data (at matching time-of-day and day-of-week) and alerts on deviations. The ancestor of anomaly detection in New Relic; the two are now largely unified.

**Burn rate** — The rate at which the error budget is being consumed relative to the sustainable pace. A burn rate of 1.0 is exactly sustainable; 14.4 would exhaust a 28-day budget in approximately 2 days.

**Destination** — A configured integration endpoint (Slack channel, PagerDuty service, webhook) that receives notifications from workflows. Reusable across multiple workflows.

**Error budget** — The complement of the SLO target over its window. A 99.5% SLO means 0.5% of events may be "bad" — that 0.5% is the budget. Budget is consumed by bad events and replenished as the window rolls.

**FACET (in alerts)** — A NRQL clause that causes one alert condition to track multiple independent signals, one per unique value of the faceted dimension. Each faceted signal can open its own incident.

**Gap filling** — Configuration on a NRQL alert condition that determines how to handle time windows in which no data points are received: fill with the last known value, a static value, or leave empty.

**Incident** — The atomic unit of alert state in New Relic. An incident opens when a condition's threshold is breached and closes when the signal recovers (or is manually closed). One condition can have multiple simultaneous open incidents if it FACETs.

**Issue** — A grouping of one or more incidents, produced by the correlation and grouping logic inside a policy. The issue is what a workflow routes to a destination.

**Loss of signal** — A condition behavior that fires an alert specifically because data *stopped arriving*, rather than because a threshold was breached. Essential for detecting silently dead services.

**Policy** — A container for alert conditions that defines the incident-grouping strategy: how multiple incidents from the same policy get consolidated into issues.

**SLI (Service Level Indicator)** — A ratio of good events to total valid events, expressed as a percentage. Defined by two NRQL queries: one for the denominator, one for the numerator.

**SLM (Service Level Management)** — New Relic's built-in feature for defining, tracking, and alerting on SLIs, SLOs, error budgets, and burn rates, with an events-to-metrics pipeline backing the score computation.

**SLO (Service Level Objective)** — A target attainment percentage for an SLI over a rolling time window. The contract between your team and your users (or your team and itself).

**Sliding window aggregation** — An aggregation mode where evaluation windows overlap (controlled by a slide-by interval), producing smoother signal values by averaging over a longer period than the evaluation frequency.

**Static threshold** — The simplest alert condition type: alert when the signal is above (or below) a fixed number for a given duration. Best for hard-bounded metrics where the meaningful value doesn't vary with baseline.

**Workflow** — The routing layer in New Relic alerting. A workflow watches for issues matching a filter and sends them to destinations. Separate from the policy layer (which handles grouping).

---

## Going deeper

You've now got the full alert-to-SLO-to-budget stack. A few directions to push further:

**Tighten the SLI definition over time.** Your first SLI is almost certainly too broad. Over the next few months, watch what events fail: timeouts vs. 500s vs. bad payloads. Consider splitting into multiple SLIs per endpoint class (payment vs. catalog vs. auth) so you can track reliability at the service boundary that matters most to each user journey.

**Multi-window burn rate alerting.** The Google SRE book recommends pairing a fast-burn alert (short window, high multiplier) with a slow-burn alert (long window, moderate multiplier) to catch both acute incidents and slow degradations. New Relic's SLM pre-configures this, but read the underlying burn rate formula so you can defend or tune the thresholds during postmortems.

**Muting rules for planned maintenance.** New Relic supports complex muting rules that suppress notifications based on entity attributes, time windows, or NRQL conditions. Before your next planned maintenance window, write a muting rule that targets your SLO conditions — this prevents burning error budget on scheduled downtime and keeps the budget meaningful.

**NerdGraph automation.** Every alert condition, policy, workflow, and SLI you created in the UI is reproducible via NerdGraph (New Relic's GraphQL API) or Terraform (`newrelic` provider). At the scale of dozens of services, the UI doesn't scale. Review the NerdGraph NRQL alert conditions tutorial and the Terraform registry entry to start codifying your alerting as infrastructure.

A minimal NerdGraph mutation for the per-host static condition from the workflow above:

```graphql
mutation {
  alertsNrqlConditionStaticCreate(
    accountId: 1234567
    policyId: "9876"
    condition: {
      name: "checkout-service per-host error rate"
      nrql: { query: "SELECT percentage(count(*), WHERE httpResponseCode >= 500) FROM Transaction WHERE appName = 'checkout-service' FACET host" }
      terms: [{ threshold: 5, thresholdDuration: 120, operator: ABOVE, priority: CRITICAL }]
      signal: { aggregationWindow: 60, fillOption: STATIC, fillValue: 0 }
    }
  ) { id }
}
```

**Alert quality audit.** Periodically query `NrAiIncident` and `NrAiIssue` events in NRDB to measure your own alerting health: mean time to resolve, false positive rate (incidents that close without human action within N minutes), and alert volume per on-call shift. This data lives in New Relic; use it.

**Bridge to Lesson 10.** The final rung of this curriculum examines sampling, cardinality, and cost. Everything you just built — SLI queries, FACET conditions, burn-rate metrics — has a cost in data ingest and query compute. Rung 10 asks: how do you design the observability architecture so you can *afford* to have this level of fidelity? The answer involves tail sampling, cardinality budgets, and retention tiers — the decisions that separate an org that outgrows its observability bill from one that scales with confidence.

---

*Sources consulted for factual verification: [New Relic Alert Conditions docs](https://docs.newrelic.com/docs/alerts/create-alert/create-alert-condition/alert-conditions/), [Create NRQL Alert Conditions](https://docs.newrelic.com/docs/alerts/create-alert/create-alert-condition/create-nrql-alert-conditions/), [Anomaly Detection](https://docs.newrelic.com/docs/alerts/create-alert/set-thresholds/anomaly-detection/), [Streaming Alerts Key Terms](https://docs.newrelic.com/docs/alerts-applied-intelligence/new-relic-alerts/advanced-alerts/understand-technical-concepts/streaming-alerts-key-terms-concepts/), [Loss of Signal and Gap Filling](https://docs.newrelic.com/docs/apis/nerdgraph/examples/nerdgraph-api-loss-signal-gap-filling/), [Service Level Management intro](https://docs.newrelic.com/docs/service-level-management/intro-slm/), [Create SLIs and SLOs](https://docs.newrelic.com/docs/service-level-management/create-slm/), [Alerts on Service Levels](https://docs.newrelic.com/docs/service-level-management/alerts-slm/), [Workflows](https://docs.newrelic.com/docs/alerts/get-notified/incident-workflows), [Muting Rules](https://docs.newrelic.com/docs/alerts/get-notified/muting-rules-suppress-notifications/), [Sliding Window Aggregation](https://newrelic.com/blog/nerdlog/alert-monitoring-aggregation). Exact default values and limits change; verify against current documentation before implementing.*
