# Alerting on Symptoms, Not Causes

> **The smoke alarm principle**: page humans when users are hurting, not when a machine metric looks interesting.

**Tier:** Advanced  ·  **Lesson handle:** A classified audit of at least six alerts (symptom vs. cause) with a keep/demote/delete decision per alert, justified against the four page properties.

---

## Intuition

Picture a house at 2 a.m. There is a smoke alarm on the ceiling of the hallway — wired directly to a siren that wakes everyone. There is also a small thermometer zip-tied to the back of the refrigerator compressor, a thermocouple glued to the dishwasher motor, and a thermal probe stuck to the back of the oven. These four sensors are quietly logging to a notebook on the kitchen counter.

When a fire starts, the smoke alarm screams. You wake up, get everyone out, call the fire department. That is the right response. After the fire is out — or after a false alarm — you flip through the notebook. The oven probe spiked thirty minutes before the smoke alarm. That tells you something useful about cause. But you would never wire the oven probe to the siren directly. A hot oven is normal. Most of the time, a hot oven is dinner. Wiring every thermal probe to the siren means the siren goes off twelve times a night — every time the fridge compressor cycles, every time the dishwasher runs its heated dry. After a week of that, nobody gets out of bed anymore when the siren sounds. One night the siren means a real fire. Nobody moves.

This is the exact failure mode that kills on-call rotations.

The smoke alarm is a **symptom-based alert**: something is affecting the user right now. The thermal probes are **cause-based signals**: internal machine behavior, useful for diagnosis, dangerous as wake-up sirens. The principle for SLO-based alerting follows directly: page on symptoms, diagnose with causes. The rest of this lesson is unpacking what that means in practice and giving you the tools to audit every alert you own.

---

## What's actually happening

### The symptom-versus-cause line

A **symptom-based alert** fires when the user's experience has already deteriorated — or is deteriorating fast enough that you must act now to prevent it getting worse. It answers the question: *Is the user hurting?* The canonical examples are:

- Your availability SLI drops below a threshold derived from your SLO (more requests are failing than your budget allows at this rate).
- Your latency SLI shows p99 response time climbing past a threshold users actually feel.
- Your checkout flow is returning errors for a detectable fraction of sessions.

Notice what all three have in common: they are measured at the user's vantage point, or as close to it as you can get. They are framed in the language of the SLI — good events over valid events, percentiles over means, the thing users asked you to do rather than the machinery you used to do it.

A symptom alert wired directly to the SLI, in the alerting config, looks like this:

```yaml
- alert: CheckoutAvailabilitySLOBreach
  expr: |
    (sum(rate(http_requests_total{service="checkout",code=~"5.."}[5m]))
      / sum(rate(http_requests_total{service="checkout"}[5m]))) > 0.001
  for: 5m
  labels:
    severity: page
  annotations:
    summary: "Checkout error rate exceeds SLO burn threshold"
    runbook_url: "https://runbooks.internal/checkout-availability"
```

A **cause-based alert** fires when an internal resource or component crosses some threshold. It answers the question: *Is something inside the system running hot?* Examples:

- CPU utilization on a web-server fleet exceeds 85%.
- A message queue depth climbs above ten thousand items.
- A database connection pool is 90% exhausted.
- Disk on a log host is 80% full.

These are all real signals. They are worth monitoring. They belong on a dashboard and they may eventually feed into automated remediation. But they are terrible reasons to page a human being at 3 a.m., for a reason that becomes obvious once you think it through: the vast majority of the time, any one of these conditions resolves itself without user impact. The CPU spike lasts forty seconds and subsides. The queue backs up during a batch job and drains. The disk fills because of a log rotation hiccup that self-corrects. If you page on every one of these, you are paging on events that require no human action most of the time. Your on-call engineer learns — correctly, given the data — that these pages are usually noise.

The catastrophic failure mode is not that cause-based alerts waste time. It is that they consume attention budget. After a few weeks of cause-alert noise, your on-call engineer has been trained, by repeated negative reinforcement, to treat all pages as probably noise. The one page that is a real latency regression affecting 8% of your users gets the same half-asleep swipe-to-dismiss as the forty-seventh CPU spike of the month. You have not just failed to fix the problem; you have actively broken your ability to respond to it.

### The four properties every page must satisfy

A useful rubric for deciding whether an alert belongs on the paging tier has four parts. Call them the four page properties. Every alert you own should pass all four before it earns the right to interrupt a human.

**1. Urgent.** The situation requires action right now — not in an hour, not in the next business day, not in next sprint's backlog. If the condition could wait until the morning standup without material additional user harm, it should go into a ticket queue, not a pager queue. Urgency is about time-to-harm, not time-to-notice.

**2. Actionable.** There is something a specific human can do about it in the next few minutes. Not "investigate further" in the abstract — a concrete step. Restart this service. Shift traffic to this region. Roll back this deploy. If the honest answer to "what does the responder do when this fires?" is "look at it and see," the alert is not actionable; it is a notification. Notifications belong in dashboards or Slack channels, not pagers.

**3. Requires human judgment.** If the correct response to an alert is always the same mechanical sequence of steps — and those steps are safe to execute without a human deciding anything — then the right answer is to automate the response, not to wake a person up. Auto-scaling a fleet in response to elevated load is automation. Waking someone to manually trigger an autoscale is wasted human time. The reason to interrupt a human is that the situation has enough novelty, ambiguity, or blast radius that a machine should not act unilaterally.

**4. Reflects real user impact.** The condition the alert describes is one that users experience as degraded service. Not a condition that *might*, through a chain of three more failure modes, eventually reach users. Not a leading indicator that *correlates* with past incidents but whose current firing might be coincidental. The connection from the alert condition to user harm must be direct and present, not theoretical and future.

Map any alert you own against these four. An alert that fails on urgency belongs in a ticket. An alert that fails on actionability belongs in a dashboard. An alert that fails on requiring human judgment belongs in an automation runbook. An alert that fails on user impact belongs nowhere near a pager.

```mermaid
flowchart TD
    A[Alert fires] --> B{"Symptom or cause?<br/>(user-facing vs internal)"}
    B -->|Cause| C[Route to dashboard,<br/>diagnostic signal only]
    B -->|Symptom| D{"Passes all four?<br/>Urgent, Actionable,<br/>Judgment, Impact"}
    D -->|Yes| E[KEEP: routes to pager]
    D -->|No| F{Fails which property?}
    F -->|Not urgent| G[DEMOTE: ticket queue]
    F -->|Not actionable| H[DEMOTE: dashboard]
    F -->|No judgment needed| I[Automate the response]
    F -->|No real user impact| J[DELETE]
```

*The triage procedure the audit workflow below walks you through, one alert at a time.*

### Alert fatigue as an active destroyer

Alert fatigue gets talked about as if it is a morale problem — the on-call engineer is tired and grumpy. That framing undersells the damage. Alert fatigue is a reliability-program failure because it degrades the detection mechanism itself.

Consider what happens when on-call engineers receive fifteen pages a night, eight of which turn out to be cause-based noise that required no action. Within a few weeks, the engineers adapt. They check the page, see the familiar signature of a cause alert, and dismiss it. They develop pattern recognition for "probably-noise." That pattern recognition is built from the statistics of their experience: most pages are noise, therefore the prior probability that any given page is noise is high. When a genuinely bad symptom alert fires, it arrives into a mental model where pages are presumed guilty until proven innocent. The response is slower, less focused, and more likely to be aborted before the problem is diagnosed.

A noisy alert set does not merely add overhead. It trains responders to be worse at responding. This is why the audit discipline — demote, merge, delete until every page earns its interruption — is not a nice-to-have cleanup task. It is active maintenance of your incident-response capability.

There is a related but distinct failure mode: the alert that is technically symptom-based but fires so often due to a poorly chosen threshold that it becomes background noise. An availability alert that fires for five-minute windows at 4 a.m. every time a batch job runs, every single night, is nominally a symptom alert — requests are failing — but it has been stripped of urgency and actionability by its regularity and its predictable, harmless nature. The fix is not to ignore it; the fix is to either exclude the batch job from the SLI's valid-events window, tighten the threshold so it only fires when the failure rate is anomalous, or acknowledge the batch-job window as expected behavior in the SLO's terms. The point is that a noisy symptom alert is still noisy and still needs to be fixed.

### What to do with cause-based signals instead

Cause-based signals are not garbage. They are essential diagnostic material. The right architecture is:

- **Dashboards:** Cause-based metrics live on dashboards organized by system layer. When a symptom alert fires and an engineer starts investigating, they pull up the dashboard and the cause metrics show them *why* the symptom manifested.
- **Tickets:** If a cause metric indicates a condition that will eventually become a user-facing problem — disk trending toward full over the next two weeks, a queue whose p99 drain time is growing — create a ticket. A human should fix it before it becomes urgent. But not at 3 a.m.
- **Automated remediation:** If a cause condition reliably maps to a safe mechanical response, automate the response. The alert fires, a bot acts, a log entry is written, a human reviews it in the morning.

The on-call engineer does not need to be paged when disk is at 80%. They need to be paged when the service returns errors because the disk hit 100%. The first event is a ticket. The second event is a symptom page.

### The audit workflow in detail

Cleaning up an alert set is a structured exercise, not a feelings-driven purge. The audit has a clear sequence.

**Step one: Inventory.** List every alert configured for the service. Include alert name, the metric or expression it fires on, the current threshold, and the current routing (pager vs. chat vs. ticket).

**Step two: Classify.** For each alert, label it symptom or cause. The classification question is: "Does this alert fire because a user's request just failed or became slow, or does it fire because an internal resource crossed a threshold?" When in doubt, ask whether you could describe the alert condition in terms of your SLI specification. If yes, it is probably a symptom alert. If the alert condition requires knowing internal implementation details to interpret, it is probably a cause alert.

**Step three: Apply the four properties.** For each alert currently routed to the pager, test it against urgent, actionable, requires-judgment, and user-impact. Write down which properties it fails, if any.

**Step four: Decide.** For each alert, make one of three decisions:
- **Keep:** Routes to pager, passes all four properties, correctly classified as symptom-based.
- **Demote:** Routes to dashboard, ticket queue, or chat notification instead of pager. Appropriate for cause-based alerts and symptom alerts that fail urgency or actionability.
- **Delete:** The alert provides no diagnostic value beyond what is captured by other alerts, or it fires on conditions that are reliably harmless. Remove it entirely.

**Step five: Consolidate.** After individual decisions, look for duplicate alerts — multiple alerts that fire for the same underlying incident. Duplicate paging for a single incident multiplies noise and creates coordination overhead. Identify root-symptom alerts and demote or delete the derivative cause alerts that would fire in the same incident.

**Step six: Review thresholds.** For the alerts you keep, verify that the threshold derives from the SLO, not from a number someone typed years ago. An alert threshold that does not connect to the SLO target is arbitrary and likely to be wrong.

---

## The workflow (copy this)

1. **Pull the full alert inventory.** List every alert in your monitoring system for the service. Columns: alert name, metric/expression, threshold, current routing (page/chat/ticket/none).

2. **Classify each alert: symptom or cause.** Symptom = fires because user-facing SLI is violated or rapidly degrading. Cause = fires because an internal resource or metric crossed a threshold. Mark each row.

3. **For every pager-routed alert, score the four properties.**
   - U (Urgent): does this require action faster than the next business day?
   - A (Actionable): is there a concrete step the responder takes?
   - J (Judgment): does this require human decision-making, not automation?
   - I (Impact): is user harm present and direct, not theoretical?
   Mark each property pass/fail.

4. **Assign a decision to each alert.**
   - Keep (pager): symptom-based, all four properties pass.
   - Demote (dashboard/ticket/chat): cause-based OR fails one or more page properties.
   - Delete: no diagnostic value, redundant, or reliably harmless.

5. **Identify duplicate chains.** Group alerts that would co-fire during the same incident. Pick the highest-level symptom alert as the keeper. Demote or delete the rest.

6. **Verify thresholds on kept alerts.** Each threshold should connect to the SLO target or the error-budget consumption rate. If the threshold was set arbitrarily, recalibrate or mark it for follow-up.

7. **Document the decisions.** For every demoted or deleted alert, record why in a shared artifact. This prevents the next engineer from re-adding them without seeing the reasoning.

8. **Produce the classified audit artifact** (see next section).

9. **Schedule a recurring review.** Alert sets drift. Services change. New alerts get added informally. Set a quarterly calendar event to re-run the audit.

---

## Produce the artifact

The artifact for this lesson is a classified alert audit table. Below is a template. Populate it with at least six real or realistic alerts from your service. Each row must include the classification, the four-property scores, and the decision with a one-sentence justification.

```markdown
# Alert Audit — [Service Name]
Date: YYYY-MM-DD
Audited by: [Name]

## Classification key
- Type: S = Symptom, C = Cause
- Properties: U = Urgent, A = Actionable, J = Judgment, I = Impact
  - ✓ = passes, ✗ = fails
- Decision: KEEP (pager) | DEMOTE (dashboard/ticket/chat) | DELETE

| Alert Name                        | Type | U | A | J | I | Decision | Justification                                                                                       |
|-----------------------------------|------|---|---|---|---|----------|-----------------------------------------------------------------------------------------------------|
| availability-sli-below-99.5pct    | S    | ✓ | ✓ | ✓ | ✓ | KEEP     | Directly fires when SLI breaches SLO threshold; requires diagnosis and possible rollback decision.  |
| p99-latency-above-800ms           | S    | ✓ | ✓ | ✓ | ✓ | KEEP     | Latency SLI violation; user-facing, requires judgment about rollback vs. scaling.                   |
| cpu-utilization-above-85pct       | C    | ✗ | ✗ | ✗ | ✗ | DEMOTE   | Internal resource metric; historically resolves without user impact; move to dashboard.             |
| queue-depth-above-10000           | C    | ✗ | ✓ | ✗ | ✗ | DEMOTE   | Queue depth is a leading indicator but rarely maps to direct user harm; ticket if trend persists.   |
| disk-usage-above-80pct            | C    | ✗ | ✓ | ✗ | ✗ | DEMOTE   | Has weeks of runway; ticket for scheduled cleanup; no urgency.                                      |
| db-connection-pool-above-90pct    | C    | ✗ | ✗ | ✗ | ✗ | DEMOTE   | Internal; pool has never actually exhausted; move to dashboard, revisit if SLI correlates.         |
| 5xx-error-rate-above-0.1pct       | S    | ✓ | ✓ | ✓ | ✓ | KEEP     | Direct signal of user-visible failures; actionable via rollback or traffic shift.                   |
| nightly-batch-availability-dip    | S    | ✗ | ✗ | ✗ | ✗ | DELETE   | Fires every night during scheduled batch; no user impact; exclude batch window from valid events.   |

## Summary
Pages kept:     3
Pages demoted:  4  (→ dashboard: 3, → ticket queue: 1)
Pages deleted:  1
```

Fill this template for your actual service. If you are in a learning context without a real service, construct six plausible alerts for a hypothetical checkout API (availability, latency, payment-processor error rate, database CPU, cache hit rate, and deployment pipeline duration) and apply the same analysis.

The quality bar for the artifact is: any engineer who reads the justification column can understand why each decision was made without additional context.

---

## Pitfalls

**Pitfall 1: Paging on every cause metric you can graph**
The tell: your alert list has one-to-one correspondence with your dashboard panels. Every graph has an alert. Most alerts are cause-based (CPU, memory, queue depths, connection counts).
Fix: Audit the full list against the four properties. For each cause-based alert on the pager, ask "What user-facing harm results from this condition?" If the chain requires three or more additional failure steps, the alert belongs on a dashboard, not a pager.

**Pitfall 2: One alert per dashboard graph as a substitute for thinking**
The tell: alerts were set up by exporting thresholds directly from dashboards during an initial monitoring setup. The engineer who set them said "I'll alert on everything and tune later." Later never happened.
Fix: Re-establish that dashboards and alert lists serve different purposes. Dashboards are for diagnosis. Alert lists are for interrupting humans. They should not have the same shape.

**Pitfall 3: Pages with no runbook**
The tell: an alert fires, the responder reads the alert name, has no immediate idea what to do, and spends fifteen minutes searching Slack history for the last time this fired and what someone did about it.
Fix: Every kept alert must have a runbook link in the alert annotation or body. The runbook does not need to be long — even a three-step checklist is better than nothing. No runbook means the alert fails actionability. Demote it until the runbook exists.

**Pitfall 4: Duplicate alerts co-firing for the same incident**
The tell: a single deploy goes bad, and five alerts fire simultaneously — availability alert, error-rate alert, latency alert, dependency-timeout alert, and a cause-level CPU spike. The on-call engineer gets five pages in ninety seconds and wastes the first ten minutes figuring out whether these are five problems or one.
Fix: Identify alert chains that would co-fire for a single incident. Keep the highest-level symptom alert that is actionable. Demote the derivative alerts — they belong on the incident dashboard, not the pager. Some monitoring systems support alert grouping or inhibition rules; use them.

**Pitfall 5: Thresholds disconnected from user impact**
The tell: the alert threshold is a round number — "alert when error rate exceeds 1%" — that nobody can trace back to an SLO target or an error-budget burn rate. The threshold was set at system launch and has never been revisited.
Fix: For every kept symptom alert, answer the question: "At this threshold, how fast is this burning the error budget?" A threshold that fires at a rate that would exhaust the monthly error budget in four hours is probably calibrated correctly for urgency. A threshold that fires at a rate that would exhaust the budget in six months is almost certainly not urgent enough to page on. Recalibrate thresholds to the budget math. (Rung 8 gives you the precise framework for this.)

**Pitfall 6: Keeping a noisy alert "just in case"**
The tell: the team knows the alert fires too often and is usually harmless, but nobody wants to delete it because "what if it's the one time it matters?" The alert has become a security blanket.
Fix: Name the fear directly. Ask: "What user-facing harm would we miss if this alert did not exist, given that we already have these other symptom alerts?" If the answer is "none" — because a genuine user-facing incident would trigger a symptom alert anyway — delete the cause alert. If the answer reveals a genuine coverage gap, fix the gap with a proper symptom alert rather than keeping the noisy cause alert as a proxy.

---

## Terms used

- **Symptom-based alert:** An alert that fires because a user-facing SLI is violated or is degrading fast enough to cause imminent user harm. Measured at the user's vantage point.

- **Cause-based alert:** An alert that fires because an internal system resource or component has crossed a threshold. Measured inside the infrastructure, not at the user boundary.

- **Page:** An interrupt-level notification routed to an on-call engineer's mobile device or pager, intended to require immediate action. Distinct from a chat notification or ticket.

- **Actionable alert:** An alert for which there is a concrete, describable human action that addresses the condition. An alert is not actionable if the only response is "look at it."

- **Alert fatigue:** The degradation of on-call response quality caused by excessive alert volume, particularly from alerts that are noisy or routinely require no action. Alert fatigue trains responders to dismiss pages habitually, reducing response effectiveness.

- **Ticket vs. page:** A ticket is a work item addressed during business hours; a page is an immediate interrupt. Cause-based alerts and non-urgent conditions should produce tickets. Only urgent, actionable, judgment-requiring, user-impacting conditions should produce pages.

- **Alert audit:** A structured review of every alert in a service's monitoring configuration, classifying each by type (symptom vs. cause), scoring it against the four page properties, and assigning a keep/demote/delete decision.

- **Service Level Indicator (SLI):** A quantitative measurement of some aspect of the service as experienced by users — the ratio of good events to valid events.

- **Service Level Objective (SLO):** The target value or range for an SLI over a defined window. The SLO defines the reliability the team is committed to maintaining.

- **Error budget:** The amount of allowed failure derived from the SLO — the complement of the SLO target. If SLO is 99.9% availability, the error budget is 0.1% of valid events over the window.

- **Availability SLI:** An SLI measuring the fraction of requests that received a successful response.

- **Latency SLI:** An SLI measuring the fraction of requests completed within a defined latency threshold, typically expressed at a high percentile (p99, p99.9).

- **Percentile (p99, p99.9):** The value below which a given percentage of observations fall. p99 latency is the latency threshold that 99% of requests complete within. Percentiles capture tail behavior that averages obscure.

- **Measurement vantage point:** The location in the system from which an SLI is measured. User-side or load-balancer-edge measurements capture more of the user experience than measurements taken deep inside a backend.

- **Burn rate:** How fast the error budget is being consumed relative to the rate at which it replenishes. A burn rate of 1x means the budget will be exactly exhausted at the end of the window. Higher burn rates indicate faster consumption.

- **On-call rotation:** The schedule that assigns which engineer is responsible for responding to pages at any given time, usually cycling through a team with defined handoffs.

- **Runbook:** A document that describes what an on-call engineer should do when a specific alert fires — typically a numbered checklist of investigation steps and potential mitigations.

- **Dashboard that answers questions:** A monitoring dashboard organized around the questions an engineer asks during an incident (top-down from user impact to system cause), rather than a flat collection of all available metrics.

---

## Going deeper

**Read:** Before moving to rung 8, it is worth sitting with a real monitoring system's alert configuration — even a personal project's — and running the audit workflow on it. The exercise of writing down the justification for each keep/demote/delete decision cements the symptom-vs-cause distinction in a way that reading about it does not.

**Practice:** Take a service you operate or are familiar with. List ten alerts (real or plausible). Classify them. Score the four properties. Write the audit table. Then ask: if every demoted alert were removed from the pager tomorrow, which genuine user-facing incident would go undetected? If the answer is none, the demotions are correct. If you find a gap, you have just identified a missing symptom alert — write its specification using the SLI framing from rung 3.

**Practice (alert de-duplication):** Sketch a single failure scenario — say, a database returning errors. List every alert that would fire in that scenario across your monitoring stack. Group them. Ask which single alert, if it were the only alert, would be the right one to page on. That exercise reveals how much redundant noise most alert sets carry.

**Bridge to rung 8:** The audit discipline in this lesson gets you to a clean set of symptom-based pages, but it leaves one design question open: *when* should the symptom alert fire? A naive availability alert fires when the error rate crosses a fixed threshold — say, 1%. But a 1% error rate for thirty seconds is very different from a 1% error rate sustained for four hours. The first may cost almost nothing in budget terms; the second may exhaust your entire monthly allowance. Rung 8 introduces **burn-rate alerting on the error budget** — a framework that fires alerts based on how fast the budget is being consumed, using multiple time windows simultaneously to catch both sharp spikes and slow leaks. Burn-rate alerting is the natural evolution of the symptom-based philosophy: instead of alerting on the symptom's magnitude alone, you alert on the symptom's pace of harm. The classified audit you built in this lesson is the prerequisite — you need a clean, symptom-based alert set before layering burn-rate logic on top of it.
