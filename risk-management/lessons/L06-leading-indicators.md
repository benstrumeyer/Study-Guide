# Leading Indicators: Watching for the Risk to Wake Up

> **A risk in your register is still passive**: naming a danger with no system for noticing it start is just an organized list of things that can still blindside you.

**Tier:** Intermediate  ·  **Lesson handle:** For three top risks: one concrete leading indicator each, how it is watched (metric/alert or recurring check), and a pre-decided threshold-and-action ("if X then Y"); plus one sentence distinguishing a leading indicator from the lagging indicator of the same risk.

---

## Intuition

Picture the smoke detector in your kitchen. Its entire job is to notice something before the situation is already a crisis. It does not wait until the countertop is on fire and the curtains are burning. It detects the early, invisible precursor — smoke — while you still have time to respond: turn off the burner, open a window, call for help. The fire marshal reviewing the damage report after the fact is the other kind of measurement. That report is perfectly accurate. It tells you exactly what burned and how much it cost. But it arrives too late to help you. The situation is already over.

Risk registers, without any additional instrumentation, are built around the equivalent of fire marshal reports. You list what might burn. You rate how likely and how bad. You assign an owner. But unless you explicitly attach some equivalent of a smoke detector — an observable signal that the bad thing is starting to stir — all you have done is organize your blindness. The danger is named. You still have no system for seeing it move.

This lesson is about building the smoke detectors. Specifically, it is about attaching **leading indicators** to your top risks, pre-deciding what level of smoke means "act now," and writing down what the action is before the adrenaline kicks in. The combination of those three things — an observable signal, a threshold, and a pre-decided response — is what turns a passive register entry into an early-warning system.

A second analogy reinforces why the timing matters. Structural engineers have known for a long time that a bridge announces its failure long before it collapses. Metal fatigue produces hairline cracks. Bolts work loose. The deck develops a micro-vibration that wasn't there before. A trained inspector with the right instruments picks up these signals weeks or months in advance. The disaster does not arrive without warning; it arrives without *monitored* warning. The creak comes before the collapse. The question is always whether anyone was listening for it.

Your risks work the same way. Almost every risk that ever fired on a real project gave off signals first. The question is whether your team was set up to hear them.

---

## What's actually happening

### The lagging indicator: measuring what already happened

A **lagging indicator** is a measurement that confirms the outcome after the fact. It is accurate by definition — it measures something real — but it is always backward-looking.

Examples in engineering:

- A deadline slips. The slip itself is the lagging indicator that schedule risk materialized.
- An outage page fires. The page is the lagging indicator that a reliability risk materialized.
- A key engineer submits their resignation. The resignation is the lagging indicator that a people/knowledge risk materialized.
- A vendor sends a notice that they are deprecating the API you depend on with 90 days' warning. The notice is the lagging indicator that dependency risk materialized.
- A customer reports that the feature they expected in this release is missing. The report is the lagging indicator that scope risk materialized.

Lagging indicators are not useless. Post-incident reviews are built entirely on lagging indicators, and they are essential for learning. But lagging indicators for an active, in-flight risk are largely too late to help. By the time the signal fires, you are already in incident response, recovery, or damage control. Your options have narrowed drastically. The cost of response has risen.

### The leading indicator: catching the risk as it begins to move

A **leading indicator** is an observable signal that the conditions for a risk are developing — or that the risk is beginning to materialize — while there is still time to intervene.

The key word is *observable*. A leading indicator has to be a thing you can actually measure or check, on a regular cadence, before the risk fires. It cannot be a vague feeling that something is off. It has to be specific enough that two people would look at the same evidence and agree on whether the signal is present.

Good leading indicators for common risk types:

**Technical risk (reliability or performance):**
- Error rate on a key API endpoint, measured over a rolling window, trending upward.
- P99 latency creeping past a known threshold before it crosses the user-visible threshold.
- The count of flaky test failures in CI increasing week over week.
- Memory or disk utilization on a service climbing steadily toward a ceiling.

**Schedule risk:**
- Burndown chart flattening while scope is unchanged — velocity is dropping.
- The number of stories that have been "in progress" for more than N days without moving.
- Actual integration work taking longer than estimated, early in the sprint.
- Team members starting to mention in standup that a dependency hasn't landed yet.

**People/knowledge risk:**
- A key contributor's PTO requests increasing unusually (this is a weak but real signal of potential departure risk, to be read carefully and never weaponized — it is one data point among several).
- Questions about a system component are all going to one person, with no one else able to answer.
- Documentation for a critical area hasn't been touched in a long time, and the original author is heads-down on a new team.

**Dependency risk (external vendors or services):**
- The vendor's status page shows an increase in the frequency of minor incidents.
- Response times from a third-party API degrading in the vendor's own published metrics.
- A vendor's forums or changelog going quiet for an unusual period (can signal internal instability, though you must read this with care).
- Your bill from a managed service climbing past a known threshold — a usage signal that the service is becoming more central to your operation than originally planned.

**Scope risk:**
- Stakeholder requests in weekly meetings are consistently expanding the goal from what was agreed.
- The acceptance criteria for a feature have been rewritten more than twice without a formal scope-change process.
- The number of open questions in a feature spec isn't shrinking as implementation progresses.

### Why this distinction buys you time

The gap between a leading indicator firing and the risk actually landing is your action window. It may be hours, days, or weeks depending on the risk type. The point is that it is *nonzero*, and you can only use it if you were watching.

Consider two scenarios for the same risk — "third-party payment API degrades and affects checkout completion rate."

**Scenario A (lagging only):** You find out when customer support starts getting calls about failed checkouts. By the time those calls aggregate into a coherent signal, reach a product manager, and surface to engineering, the checkout failure rate has been elevated for hours. You are now scrambling to diagnose, contact the vendor, and decide whether to roll back to a fallback path — all under pressure, with customers already affected.

**Scenario B (leading indicator attached):** You have an alert on the P99 latency of your outbound payment API call. When it crosses a defined threshold — not yet user-visible failure, just elevated latency — an automated alert fires. Your on-call engineer sees it. The vendor's status page is already showing a yellow status on the same service. You have perhaps twenty minutes before latency turns into timeouts. You execute the pre-decided response: route new checkout attempts to the backup payment provider while the primary recovers. Most users never experience a failure.

The difference is not smarter engineers in scenario B. It is an early signal attached to a risk that was already in the register.

### Two flavors of watching: metrics and human checks

Not every indicator needs an automated alert. There are two practical mechanisms:

**Monitored metric or automated alert.** This is the right tool when the indicator is something you can measure continuously — an error rate, a latency percentile, a queue depth, a cost figure from a billing API. You define the signal, the threshold, and the alert, and the system does the watching. This is cheap to maintain once set up and immune to humans forgetting to check.

A watch-it-tier alert rule for the payment-latency example below might look like this in an alerting system's rule syntax:

```yaml
- alert: PaymentApiLatencyDegraded
  expr: histogram_quantile(0.99, payment_api_latency_seconds) > 0.8
  for: 5m
  labels:
    severity: watch-it
  annotations:
    action: "Notify on-call; act-now threshold is 1.5s for two windows"
```

**Recurring human check.** This is the right tool when the indicator requires judgment, context, or access to qualitative information — reviewing a vendor's changelog, checking in with a team member, scanning a status page manually, asking a question in sprint planning. You put it on a calendar or a recurring agenda item. The cadence should match the pace at which the risk can develop. A fast-moving technical risk might need a daily check; a slow-burning people risk might be monthly.

The mistake is neither. A risk that has no mechanism — automated or human — for its indicator to be observed is just a named worry on a document no one is reading.

### Pre-deciding the response: the threshold-action pair

This is the most underestimated part of the whole system, and it is the one teams skip most often.

Once you have a leading indicator and a watch mechanism, you need to define in advance: "If this indicator crosses this value, we do this thing." The technical name for this is a **pre-decided response**, and the unit is a **threshold-action pair**.

Why does this need to be decided in advance? Because when the indicator fires, you are no longer calm. You are in the middle of something else. The situation is not yet a crisis, but it feels like it might become one. That is exactly the wrong moment to deliberate about whether to escalate, roll back, contact the vendor, or add it to the next planning meeting agenda. The deliberation itself takes time you may not have. More subtly, people under stress default to optimism — "maybe it will recover on its own" — and the decision to act gets deferred until the lagging indicator fires.

When the threshold-action pair is pre-decided, the engineer looking at the alert does not have to make a judgment call under pressure. They follow the response that was agreed upon by the team in a calm moment. This is identical to the principle behind a fire evacuation plan: you do not figure out the exit route when the building is filling with smoke. You decided it beforehand, you practiced it, and you follow it.

A good threshold-action pair has three properties:

1. **The threshold is specific and measurable.** Not "if error rate gets high" but "if the 5-minute error rate on the payment API endpoint exceeds 2% for two consecutive measurement windows."
2. **The action is concrete.** Not "escalate" but "page the on-call engineer and open a bridge call; on-call engineer checks vendor status page and activates the fallback payment provider if the primary SLA is marked degraded."
3. **The action was agreed on by the people who have to execute it.** A pre-decided response that the on-call engineer doesn't know about is not actually pre-decided. It is a surprise.

### Watch-it tier vs act-now tier

Not all leading indicators should trigger the same urgency. Most risks that generate any sort of early signal fall into one of two tiers:

**Watch-it tier.** The indicator is above your baseline but below your intervention threshold. Something is moving, but it is not yet alarming. You note it, you increase your monitoring frequency, and you make sure the risk owner knows. You do not yet execute the response. The value of defining this tier is that it prevents two failure modes: ignoring early signals entirely (because nothing bad has happened yet), and panicking at every small deviation (which produces alert fatigue). Watch-it is "this warrants attention and a conversation," not "page everyone."

**Act-now tier.** The indicator has crossed the intervention threshold. You execute the pre-decided response. You do not negotiate with yourself about whether it is really that bad. The threshold was set when you were calm, by people who understood the risk. Trust it.

The practical mechanism for this is simple: your threshold-action pair can have two levels. "If X reaches A, move to watch-it. If X reaches B, execute the response." Many teams with mature monitoring systems will recognize this as roughly the distinction between a warning alert and a critical alert, with a defined runbook for the latter.

```mermaid
flowchart TD
  A["Leading indicator observed"] --> B{"Crosses watch-it threshold?"}
  B -->|"No"| A
  B -->|"Yes"| C["Watch-it tier<br/>increase monitoring, notify owner"]
  C --> D{"Crosses act-now threshold?"}
  D -->|"No"| C
  D -->|"Yes"| E["Act-now tier<br/>execute pre-decided response"]
```
*Two thresholds on the same indicator, not one — the gap between them is your action window.*

---

## The workflow (copy this)

Use this workflow once for each risk that lands in the top tier of your register — typically the risks rated high likelihood × high impact or medium likelihood × high impact.

**Step 1: Pick the risk.**
Pull one risk from the top tier of your register. Read the cause-and-effect statement for it: "If [cause], then [bad outcome]."

**Step 2: Ask the question.**
"What would I see *before* this fires?" Brainstorm freely. Think about precursors, not symptoms. What is the earliest signal that the cause is starting to develop, before the bad outcome has happened? Write down everything you can think of. Do not self-censor at this step.

**Step 3: Filter for observability.**
Look at your list. Cross out anything that is not measurable or checkable on a regular cadence. What remains is your candidate leading indicator list. Pick the one that is earliest (maximum warning time), most reliable (least likely to produce false positives), and cheapest to watch.

**Step 4: Choose the watch mechanism.**
Is this indicator something you can instrument and alert on? If so, define the metric, the measurement window, and who the alert goes to. If not, define a recurring human check: who checks it, how often, and where they record the result.

**Step 5: Define the threshold-action pair.**
Write this sentence: "If [indicator] crosses [specific measurable threshold] [for how long or how many times], we will [specific action], and [name] is responsible for executing it." Add a watch-it level if the risk warrants a two-level response.

**Step 6: Write one sentence distinguishing your leading indicator from the lagging indicator.**
This forces clarity. "The leading indicator is [X]; the lagging indicator of the same risk would be [Y], which arrives too late because [Z]." This sentence belongs in your register row for this risk.

**Step 7: Repeat for your next top-tier risk.**
Do this for at least your three highest-priority risks. More is better but only if you can actually sustain the watch mechanisms.

**Step 8: Book the review.**
Leading indicators are not permanent. A threshold that was right three months ago may be wrong after a traffic doubling or a system change. Put a note in your risk review cadence to re-examine and recalibrate indicators every quarter, or whenever the underlying system changes materially.

---

## Produce the artifact

The output for this lesson is the **indicator/threshold table** — one row per top risk, three to five risks at a minimum. It belongs as a section in your existing risk register, or as an appended view if your register lives in a spreadsheet or project-management tool.

```
## Leading Indicators — [Project Name]
Last updated: [Date]  |  Owner: [Name]

| Risk | Leading Indicator | Watch Mechanism | Watch-It Threshold | Act-Now Threshold | Pre-Decided Response | Lagging Indicator (for contrast) |
|------|-------------------|-----------------|-------------------|-------------------|----------------------|----------------------------------|
| [Risk name from register] | [Specific observable signal] | [Metric/alert on X system] or [Weekly human check by Name] | [Threshold A — note and watch] | [Threshold B — execute response] | [Specific action; named responsible person] | [What you would measure after it already fired] |
| | | | | | | |
| | | | | | | |
```

**Filled example (one row):**

| Risk | Leading Indicator | Watch Mechanism | Watch-It Threshold | Act-Now Threshold | Pre-Decided Response | Lagging Indicator (for contrast) |
|------|-------------------|-----------------|-------------------|-------------------|----------------------|----------------------------------|
| Third-party payment API degrades, causing checkout failures | P99 latency of outbound payment API calls, measured over a 5-minute rolling window | Automated alert in observability platform, pages on-call engineer | P99 > 800 ms for one window | P99 > 1500 ms for two consecutive windows, OR error rate > 1% for one window | On-call activates backup payment provider; notifies product lead; opens vendor support ticket | Checkout completion rate drops (measured in analytics); customer support ticket volume rises |

**Annotation on the example:**
The leading indicator fires when latency is elevated but checkouts are still succeeding. The act-now threshold gives two windows to avoid acting on a spike. The pre-decided response names exactly who acts and what they do. The lagging indicator column makes explicit what would have told you if you had no smoke detector — and by then, customers were already failing.

---

## Pitfalls

**Pitfall 1: Tracking only lagging indicators and calling them risk monitoring.**
The tell: your "risk dashboard" shows things like "number of incidents this sprint," "days since last deadline slip," or "open bug count." These are all measurements of things that already happened. They are useful for retrospectives, not for early warning.
Fix: Go to each row in your register and ask "is what I am watching a precursor to the risk firing, or a report of it already having fired?" If it is the latter, replace it with something earlier in the causal chain.

**Pitfall 2: Vague indicators with no threshold.**
The tell: the indicator column says things like "keep an eye on latency" or "watch for signs of burnout" or "monitor vendor stability." There is no number, no observable condition, and no point at which anyone knows whether to act.
Fix: For every indicator, complete the sentence: "If [specific thing] crosses [specific value] for [specific duration], the signal has fired." If you cannot complete that sentence, the indicator is not yet defined well enough to use.

**Pitfall 3: Deciding the response in the heat of the moment.**
The tell: you have indicators and thresholds, but when one fires, there is a meeting to "decide how to respond." The meeting produces a decision after significant delay and often lands on a more conservative action than was warranted because the team is now anxious and tired.
Fix: Write the pre-decided response at the same time you write the indicator and threshold. Make it specific. Get the relevant people to agree on it before any indicator fires. Treat it like an evacuation plan: the value is entirely in the prior agreement.

**Pitfall 4: Alert fatigue from too many low-value indicators.**
The tell: your monitoring system fires alerts frequently. People start ignoring them, routing them to a folder, or turning off notifications entirely. When a real signal fires, it is indistinguishable from noise.
Fix: Curate ruthlessly. Every indicator you add should pass a cost-benefit question: "Is the value of catching this risk early worth the attention cost of maintaining this alert?" Prefer fewer, higher-quality indicators with lower false-positive rates over a comprehensive but noisy set. You can always add more after you have established trust in the ones you have.

**Pitfall 5: Watching but never pre-deciding the action.**
The tell: your team has good metrics and alerts, but when a threshold fires, the on-call engineer's documented response is "escalate to senior engineer" and the senior engineer's documented response is "discuss in next standup." No one has pre-decided what to actually *do*.
Fix: The response must name a concrete action, not just a communication step. "Escalate" is a routing decision, not a response. The response is what happens after the escalation arrives. Write that down.

**Pitfall 6: Setting and forgetting — indicators that stopped being relevant.**
The tell: you are monitoring metrics that made sense when the system was built but have drifted out of relevance as the system evolved. You are watching a queue that is no longer on the critical path. Your thresholds were set at old baseline levels that no longer reflect normal traffic.
Fix: Revisit your indicator table every time you do a regular risk review, or whenever there is a material change to the system or team. Ask: "Is this indicator still the right proxy for this risk? Is the threshold still calibrated correctly?" An outdated smoke detector is almost as dangerous as no smoke detector.

---

## Terms used

- **Risk**: An uncertain future event that, if it occurs, would have a negative effect on the project or system. Characterized by likelihood and impact, neither of which are known with certainty.

- **Problem / Incident**: Something that has already gone wrong and requires active response. Distinct from a risk, which is still in the future. A risk that fires becomes a problem or incident.

- **Lagging indicator**: A measurement that confirms an outcome after it has already occurred. Accurate but backward-looking; useful for retrospectives and learning, but arrives too late to enable early intervention.

- **Leading indicator**: An observable signal that indicates the conditions for a risk are developing, or that the risk is beginning to materialize, while the outcome is still in the future and intervention is still possible.

- **Threshold**: A specific, measurable value at which a leading indicator is considered to have crossed from acceptable variation into a signal requiring action. Must be defined in advance to be useful.

- **Pre-decided response**: An action, agreed upon in advance by the people responsible for executing it, that is triggered when a leading indicator crosses its threshold. Eliminates the need for deliberation under pressure.

- **Watch-it tier**: The lower of two alert levels. The indicator is above baseline but below the intervention threshold. Calls for increased vigilance and awareness, not yet execution of the full response.

- **Act-now tier**: The upper alert level. The indicator has crossed the intervention threshold. The pre-decided response is executed immediately.

- **Risk register**: A living document that lists identified risks with their likelihood, impact, owner, response, and last-reviewed date. The indicator/threshold table is an extension of the register, not a replacement for it.

- **Risk owner**: The person responsible for monitoring a given risk, maintaining its leading indicators, and executing or triggering its pre-decided response.

- **Risk review cadence**: The regular schedule on which the team revisits the register, retires risks that have passed, re-rates risks whose likelihood or impact has changed, and recalibrates indicators and thresholds.

- **Trend**: The direction in which a metric is moving over time. A metric near but still below threshold may be more alarming if trending steadily toward it than if it spiked once and recovered.

- **Alert fatigue**: The degradation in responsiveness to alerts caused by too many low-value or false-positive alerts. Makes real signals indistinguishable from noise.

- **Unknown-unknown**: A risk that has not yet been identified — something you do not know you do not know. Leading indicators cannot be attached to unknown-unknowns because the risk has not been named. Addressed at Rung 7 through spikes.

- **Known-unknown**: A risk that has been identified but whose behavior or likelihood is not well understood. These are the risks that benefit most from both leading indicators (to watch them) and spikes (to understand them better).

- **Spike**: A time-boxed investigation whose product is an answer or a better understanding of an unknown, not a deliverable feature. Covered in depth at Rung 7.

---

## Going deeper

**Read:**
- Any engineering team's published post-incident review that includes a "what were the early signals" section. These are illuminating. Almost every significant incident, in retrospect, produced observable leading signals that were present and unmeasured or measured but unthresholded. Search for incident retrospectives from teams whose systems are similar in scale to your own.
- The field of statistical process control has a long tradition of distinguishing common-cause variation (normal noise in a process) from special-cause variation (a signal that something has changed). The logic is directly applicable to setting thresholds on leading indicators so you are not acting on noise.

**Practice:**
- Take the three highest-rated risks in your current register and complete the indicator/threshold table for all three this week. Show the table to the person who is on-call for each risk and ask if they understand and agree with the pre-decided response. If they do not, that is information about the quality of your response, not their preparation.
- For any risk where you cannot identify a leading indicator — where no signal exists before the outcome fires — flag that risk as a candidate for a spike. The inability to define a leading indicator often means you do not understand the risk well enough.

**Bridge to Rung 7:**
At Rung 6, we are building early-warning systems for risks we have already named and sized. But the leading indicator framework has a structural limit: it assumes you understand the risk well enough to know what a precursor looks like. For risks that are opaque — where you cannot even describe the mechanism by which they would materialize — there is no obvious leading indicator to attach, because you do not yet understand the thing you are watching for. These are the known-unknowns that are still too fuzzy to instrument. The tool for that situation is not a better indicator. It is a **spike**: a deliberate, time-boxed investigation that converts opaque uncertainty into understood risk that can be sized, indicatored, and managed. Rung 7 covers how to design and sequence spikes so that project-killing unknowns surface while you still have room to respond.
