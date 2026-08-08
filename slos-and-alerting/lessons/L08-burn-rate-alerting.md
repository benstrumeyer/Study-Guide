# Burn-Rate Alerting on the Error Budget

> **The gauge that matters is not how full the tank is — it's how fast you're draining it**: burn-rate alerting replaces fixed error-rate thresholds with a multiplier on budget consumption speed, and uses multiple window-pairs in parallel to catch both catastrophic spikes and quiet, steady leaks.

**Tier:** Advanced  ·  **Lesson handle:** A multi-window, multi-burn-rate alert scheme for one SLO — at least two alerts with burn-rate multiplier, window(s), page/ticket routing, target failure mode, plus a written tradeoff paragraph on detection time, budget consumed, and false-alarm rate.

---

## Intuition

Picture a road trip. You have a full tank of gas before you leave. Your car's gauge has two pieces of information: how much fuel remains, and — less obviously — how fast you're burning it. Most people drive by watching the needle drop toward empty. That works well enough when the needle moves slowly. But imagine your fuel injector springs a small leak and you're losing gas ten times faster than normal. The needle is still in the "safe" zone when you leave. It looks fine for the first hour. Then, without warning, you're stranded at the side of the highway, fifty miles short of your destination.

Now imagine your car had a second gauge: not a fuel-level gauge, but a burn-rate gauge. It watches how quickly the level is dropping over the last few minutes, compares that rate to the expected rate for a normal drive, and computes a multiplier. If you're burning fuel at one times the normal rate, you'll arrive with the expected amount left — no problem. If the burn-rate multiplier climbs to two, you'll run out halfway through. If it climbs to ten, you'll be stranded in less than an hour. The gauge doesn't wait for the tank to hit empty. It warns you early, while you still have time to pull over, diagnose the injector, and get moving again.

That is exactly what burn-rate alerting does for your error budget.

Your SLO defines a budget of allowed failures over a window — say, 0.1% of requests can fail over a rolling thirty-day period. That budget translates to a finite number of allowed bad events, or equivalently, a finite fraction of the total window's time. Spending the budget at exactly 1x the normal rate means you'll exhaust it precisely when the window rolls over, by design — you've used your full allowance but no more. Spending it at 2x means you'll exhaust it in fifteen days. At 10x, three days. At 100x, less than eight hours.

A fixed error-rate threshold — "page if error rate exceeds 2%" — is blunt in a way that matters. It fires the same alarm whether the rate has been at 2.1% for thirty seconds (a blip, probably noise, might self-heal) or has been at 2.1% for six hours (a genuine slow leak that has consumed a substantial fraction of your monthly budget). It's indifferent to urgency. Burn-rate alerting is not indifferent: it asks "given how fast I'm spending the budget right now, when will it be gone?" That question anchors the alarm to actual user impact and actual operational urgency.

The final piece of the intuition is why you need more than one alert. A single fast-burn alert — "if the burn rate is extremely high over the last five minutes, page immediately" — catches the catastrophic bad deploy. The service is on fire, the alert fires in minutes, you page the on-call engineer. But a slow, steady degradation — say, a misbehaving dependency that causes 0.3% extra errors, all day, every day — will never exceed that fast threshold. It looks fine every five minutes. Over a month, though, it drains your budget almost completely. A second alert watching a longer window at a more modest sustained-burn threshold catches it. The two alerts are not redundant; they are complementary. They cover different failure shapes.

---

## What's Actually Happening

### The Math Behind Burn Rate

The error budget for an SLO is straightforward to compute. If your target is 99.9% availability over a thirty-day rolling window, your allowed failure fraction is 0.001. Applied to the total number of requests in that window — or to the total minutes in that window if you're working with time-based budgets — you get your allowed failure count.

Burn rate is defined as: how fast is budget being consumed right now, divided by the rate that would exactly exhaust the budget over the full window? A burn rate of 1 is perfectly sustainable: keep this up for the full window and you'll end at exactly zero budget remaining. A burn rate of 2 means you're spending twice as fast — keep this up and you run out in half the window's duration. A burn rate of N means you run out in (1/N) of the window.

Concretely: if your SLO window is thirty days and you currently have a burn rate of 10, the budget will be exhausted in three days at the current error rate. If the burn rate is 60, it's exhausted in twelve hours. These numbers are not magic — they fall directly out of the definition. Burn rate is not a mysterious quantity that requires vendor tooling; it's a ratio, and you can compute it from any observability system that lets you query error rate over a time range.

The important thing to hold onto: **burn rate is a present-tense multiplier, not a future prediction.** It tells you "if things continue exactly as they are right now for this measurement window, how long until zero budget?" Things may not continue as they are — the incident may worsen, or it may self-heal. The burn rate gives you urgency information, not a precise deadline.

### Why Fixed Thresholds Fall Short

A fixed threshold on error rate (or on raw error count) has a fundamental problem: it collapses two separate dimensions — how bad is the error rate, and how long has it been bad — into a single number that only captures the first dimension. As a result:

- **It ignores duration.** A 3% error rate for thirty seconds is noise. A 3% error rate for twelve hours is a crisis. A fixed threshold treats them identically the moment the rate exceeds the line.
- **It ignores the SLO target.** A 3% error rate against a 99% SLO target is still within budget. Against a 99.99% target it is catastrophic. The fixed threshold doesn't know which world it's in.
- **It fires on blips.** Short-lived spikes that self-resolve cause pages, wake engineers at 3 a.m., and train the on-call rotation to ignore alerts. This is alert fatigue, and it is one of the most dangerous failure modes in reliability engineering.
- **It misses slow leaks.** A 0.15% error rate on a 99.9% SLO is above budget, but barely. Over a full month it exhausts the budget. A threshold set at 0.5% never fires. The leak drains quietly.

Burn rate solves the duration problem by folding the measurement window into the question it's answering. A very high burn rate over a short window is an emergency. A moderate burn rate sustained over a long window is also serious, just in a different, slower-moving way.

### The Three-Way Tradeoff

Every alerting system lives in a triangle of competing constraints:

**Detection time** is how quickly the alert fires after the incident begins. Shorter is better — you want to know fast.

**Budget consumed before notification** is how much of your error budget is spent before a human is paged. If the alert fires thirty minutes into a 60x burn event, you've already burned half your monthly budget while asleep. Shorter is better.

**False-alarm rate** is how often the alert fires when there is nothing actually wrong. Higher false-alarm rates cause alert fatigue, which causes engineers to tune out real alerts, which causes outages to go unresponded. Lower is better.

These three constraints pull against each other. To improve detection time, you shorten the window — but short windows are noisy, so false alarms go up. To lower false alarms, you raise the burn-rate threshold — but now slow-burn events never trigger, so detection time for slow events gets worse. To reduce budget consumed, you fire earlier — but early firing on incomplete evidence means more noise.

There is no configuration that optimizes all three simultaneously. Every alert scheme involves explicit tradeoffs, and those tradeoffs should be written down as part of the alert's documentation, not left implicit. "We chose a 60-minute window for the fast-burn alert because our traffic is low and a 5-minute window fires on noise; we accept that budget consumption before page may be as much as 5% of the monthly budget for a 14x burn event."

### Fast-Burn Alerts: Catching the Bad Deploy

The fast-burn alert is designed to catch the incident that is actively destroying your service. Think: a bad deploy lands at 2 p.m., error rates jump from 0.05% to 8%, the burn rate climbs to something very high — call it 50x or more. You want a page within minutes.

A fast-burn alert uses a short observation window — on the order of a few minutes to an hour — and a high burn-rate threshold. The short window means you're looking at very recent data. The high threshold filters out noise: a momentary spike from a single retry storm that resolves in 90 seconds won't sustain a 50x burn rate over even a five-minute window.

The failure mode a fast-burn alert catches: **acute, high-severity incidents**. A new deployment that breaks a critical code path. A downstream dependency that goes completely dark. A configuration push that flips a critical feature flag the wrong way.

What it does not catch: anything below its burn-rate threshold. If the threshold is 14x and the actual burn rate is 4x, the fast-burn alert never fires. This is intentional — a 4x burn rate is not an emergency (your budget lasts a week, not hours) — but it means you need something else watching the slower failure shape.

### Slow-Burn Alerts: Catching the Quiet Leak

The slow-burn alert is designed to catch the incident that looks fine every minute but is gradually draining your budget. Think: a new library version introduced a subtle race condition that affects 0.3% of requests. No spike, no obvious anomaly. The p99 latency is fine. The error rate is at 0.3% — above your 0.1% SLO target, but barely visible in a busy dashboard. Burn rate is maybe 3x. It's been this way for four days. You've already spent 12% of your monthly budget on a bug you haven't noticed.

A slow-burn alert uses a long observation window — on the order of several hours — and a lower burn-rate threshold. The long window smooths out noise: a 3x burn rate sustained over six hours is a genuine signal, not a blip. The lower threshold means it can fire on moderate, sustained degradation that a fast-burn alert would never catch.

The failure mode a slow-burn alert catches: **chronic, moderate-severity degradation**. Memory leaks that gradually increase error rates over hours. Dependency degradation that causes elevated timeouts at a low but sustained level. Infrastructure drift (disk filling, connection pool exhaustion slowly approaching) that slightly elevates errors for days before reaching crisis.

What it does not catch: anything shorter than its window. A thirty-minute bad deploy that then rolls back will barely register on a six-hour window. That's fine — the fast-burn alert already caught it.

### Multi-Window Confirmation: Reducing False Alarms on the Fast Alert

One sophisticated refinement is to require that both a short window and a slightly longer window agree before paging. For example: the fast-burn condition requires that the burn rate over the last five minutes AND the burn rate over the last thirty minutes both exceed the threshold. This means a thirty-second spike that resolves itself doesn't fire the alert — the five-minute window might show the spike, but the thirty-minute window will have diluted it. A real incident that starts five minutes ago and is still burning will show up on both windows.

This confirmation logic trades a small amount of detection time (you wait for the longer window to also register) against a meaningful reduction in false alarms. For services with moderate or high traffic, the tradeoff is usually worth it. For low-traffic services, even the longer confirmation window may be noisy, and you may need to rely more on the slow-burn alert.

The key insight: the multi-window structure is not about redundancy — it's about signal quality. The short window gives you speed; the long window gives you confidence. Requiring both gives you fast response to real events and patience for noise.

A fast-burn rule that requires both windows to agree, expressed against pre-aggregated error-ratio metrics:

```yaml
- alert: CheckoutFastBurn
  expr: |
    (
      checkout:error_ratio_rate5m > (14 * 0.001)
      and
      checkout:error_ratio_rate30m > (14 * 0.001)
    )
  labels:
    severity: page
  annotations:
    summary: "Burning 14x error budget - exhausted in ~2 days at this rate"
```

### Choosing Your Thresholds: Illustrative Reasoning, Not Canonical Numbers

There is a common temptation — especially after reading reliability engineering literature — to copy specific numbers from examples and use them directly. Resist this. The right burn-rate thresholds and window lengths for your service depend on:

- **Your SLO window length.** A thirty-day window gives you very different math than a seven-day window. Burn rates compound differently.
- **Your traffic volume.** Low-traffic services need wider windows and higher thresholds to avoid noise; very high-traffic services can use narrow windows reliably.
- **Your release cadence.** A team that deploys hourly needs to catch bad deploys faster than a team that deploys weekly.
- **Your incident response capability.** If your on-call rotation takes thirty minutes to respond, a five-minute detection window doesn't help much — and a high false-alarm rate from a short window actively hurts you.
- **Your tolerance for budget consumption before page.** A startup with a single on-call engineer might accept spending more budget before waking someone up. An infrastructure team supporting hundreds of dependent services might need tighter detection.

Use the burn-rate concept as a framework for reasoning about these tradeoffs, then calibrate the numbers to your actual conditions. The right approach is: start with thresholds that reflect the urgency level you want (this burn rate would exhaust the budget in X hours — is that urgent enough to page?), observe false-alarm rates in practice, and tune.

---

## The Workflow (copy this)

**Step 1: Confirm your SLO parameters.**
Write down: the SLO target (e.g., 99.9%), the window (e.g., 30-day rolling), and the allowed failure fraction (1 minus the target, e.g., 0.001). Also note what "bad event" means for your SLI — a failed HTTP request, a latency breach, etc.

**Step 2: Compute the budget.**
Express the budget in whichever unit your alerting system uses. If you're working with request counts, your budget is (allowed failure fraction × total requests in window). If you're working with time, your budget is (allowed failure fraction × total minutes in window). For a 99.9% SLO over 30 days: 0.001 × 43,200 minutes = 43.2 minutes of allowed downtime.

**Step 3: Design your fast-burn alert.**
Ask: "What burn rate would exhaust the budget in a timeframe I consider a genuine emergency — something that warrants waking an engineer right now?" Think in terms of hours: if the budget would run out in two to four hours, that is an emergency. Compute the burn rate that corresponds to that urgency level given your window. Choose a short observation window (minutes to one hour) — short enough to detect quickly, long enough to survive brief spikes. Document: burn-rate threshold, observation window, what failure shape it catches, how much budget is consumed before the page fires at this threshold and window length, and the estimated false-alarm rate from your traffic patterns.

**Step 4: Decide whether to add multi-window confirmation to the fast-burn alert.**
If your traffic is high enough that the short window is reliable, single-window is simpler. If you have enough false alarms from noise, add a second, slightly longer window as a confirmation gate: both must breach the threshold to fire. Document the detection-time cost of this choice.

**Step 5: Design your slow-burn alert.**
Ask: "What sustained burn rate would I want to know about even if it's not an emergency right now — something I should address during business hours before it drains my budget?" Think in terms of days: a burn rate that would exhaust the budget in two to five days might warrant a ticket, not a page. Choose a long observation window (several hours) and a lower burn-rate threshold. Document: burn-rate threshold, observation window, target failure shape, page vs. ticket routing, and budget-consumed estimate.

**Step 6: Assign page vs. ticket routing.**
Fast-burn alerts nearly always warrant a page — they represent acute emergencies. Slow-burn alerts may warrant a ticket or low-urgency notification routed to a queue, escalating to a page only if the burn rate climbs further. Be explicit: "This alert creates a ticket in the reliability backlog. If the burn rate climbs above X over the short window, the fast-burn alert takes over."

**Step 7: Name the failure each alert catches.**
Write one sentence per alert: "This alert fires when [failure shape] — for example, a bad deploy, a dependency outage — causes the budget to burn at [N]x or faster over [window], and the budget would be exhausted within [time] if the rate continued." This makes the alert self-documenting and helps the on-call engineer understand what they're looking at.

**Step 8: Write the tradeoff paragraph.**
For the overall scheme, write a short paragraph (or structured table) recording: detection time for a representative incident at each alert's threshold, budget consumed before page at that detection time, and the known false-alarm characteristics. This is the artifact that lets you revisit and tune the scheme deliberately rather than reactively.

---

## Produce the Artifact

```
SLO: [service name] — [SLI description]
Target: [e.g., 99.9%]  |  Window: [e.g., 30-day rolling]
Allowed failure fraction: [e.g., 0.001]
Budget in window terms: [e.g., 43.2 minutes, or N requests]

────────────────────────────────────────────────────────────────
ALERT 1: Fast-Burn
────────────────────────────────────────────────────────────────
Burn-rate threshold:   [e.g., "≥ 14x"]
Observation window(s): [e.g., "5 min AND 30 min both above threshold"
                        OR just "60 min"]
Routing:               [PAGE on-call immediately]
Target failure shape:  [e.g., "Bad deploy, major dependency outage —
                        acute, high-severity; budget exhausted in < N hours
                        at this rate"]
Budget consumed        [e.g., "~5% of monthly budget consumed before
before page:           page fires for a 14x burn event detected at 60 min"]
Detection time:        [e.g., "< 60 min from incident start for events
                        at or above threshold"]
Known noise risk:      [e.g., "Low; traffic volume makes 60-min window
                        reliable. Would revisit if traffic drops."]

────────────────────────────────────────────────────────────────
ALERT 2: Slow-Burn
────────────────────────────────────────────────────────────────
Burn-rate threshold:   [e.g., "≥ 3x sustained"]
Observation window:    [e.g., "6 hours"]
Routing:               [TICKET — reliability backlog; review within
                        one business day]
Target failure shape:  [e.g., "Quiet degradation — subtle regression,
                        dependency partial failure, infrastructure drift;
                        budget would exhaust in < N days at this rate"]
Budget consumed        [e.g., "~75% of daily budget consumed (budget
before ticket:         still has ~N days remaining at detection)"]
Detection time:        [e.g., "≤ 6 hours from sustained degradation start"]
Known noise risk:      [e.g., "Low for sustained events; will not fire
                        on single-hour spikes that self-resolve."]

────────────────────────────────────────────────────────────────
TRADEOFF SUMMARY
────────────────────────────────────────────────────────────────
Detection vs. damage:
  The fast-burn alert trades [N]% of monthly budget consumed
  before page for [M]-minute detection of acute incidents.
  We accept this because [reason — e.g., "below-threshold events
  are not urgent enough to wake someone"].

False-alarm risk:
  The fast-burn window length was chosen based on [traffic volume /
  historical noise characteristics]. If false-alarm rate exceeds
  [X per week], we will [widen the window / add confirmation gate /
  raise threshold] and re-document.

Gap between alerts:
  Events with burn rates between [slow threshold] and [fast threshold]
  are caught by the slow-burn alert and routed to ticket. We consider
  this appropriate because budget exhaustion at [slow threshold]x
  takes [Y days] — not urgent enough to page.

Review cadence:
  This scheme will be reviewed after [e.g., "any postmortem where
  budget was exhausted without a page firing" or "quarterly"].
```

---

## Pitfalls

**Pitfall 1: The Single Fixed-Threshold Alert**
The tell: your alerting configuration has one rule: "page if error rate exceeds X%." It has been there since the service launched. Nobody remembers why X was chosen.
Fix: Ask what failure shapes this threshold catches and misses. Map it to a burn rate. Almost always, you'll discover it fires on blips (causing fatigue) and misses slow leaks (causing surprise budget exhaustion). Replace it with at least one burn-rate-based alert. Keep the fixed threshold only as a backstop, labeled as such, and set it high enough that it fires only in truly catastrophic scenarios the burn-rate alerts somehow missed.

**Pitfall 2: Only a Fast-Burn Alert**
The tell: you have one burn-rate alert with a high threshold and a short window. The on-call engineer has never been paged on a slow degradation, but every quarter there's a postmortem where "we didn't notice until the budget was nearly gone."
Fix: Add a slow-burn alert with a long window and a lower threshold routed to a ticket queue. The slow-burn doesn't need to wake anyone at 3 a.m. — it just needs to surface the quiet leak during business hours, early enough to diagnose and fix before the budget is exhausted.

**Pitfall 3: Only a Slow-Burn Alert**
The tell: your alert fires, but only after six hours. By the time the on-call engineer gets the notification, the bad deploy has been running for six hours, the error budget is nearly gone, and customers have been filing complaints for hours.
Fix: Add a fast-burn alert. The fast-burn is your emergency brake for acute incidents. Without it, you're always six hours behind a bad deploy. The slow-burn is still valuable — keep it — but it cannot serve as your early-warning system for spikes.

**Pitfall 4: Windows So Short They Fire on Noise**
The tell: the fast-burn alert fires two to four times per week. Post-incident review almost always finds the error rate spike was self-resolving — a single retry storm, a deployment health-check hiccup, a momentary upstream blip. Engineers stop responding at full urgency.
Fix: Widen the fast-burn window, raise the threshold, or add a multi-window confirmation gate. Measure your baseline noise level — what is the highest burn rate you see over five-minute windows on ordinary days with no incidents? Your threshold should be clearly above that floor. If a 5-minute window is too noisy, try 15 or 30 minutes and re-evaluate.

**Pitfall 5: Paging on Both Windows Independently with No Confirmation Logic**
The tell: you have a five-minute window alert and a thirty-minute window alert, both set to page, and both fire independently. During an incident you get two pages, two acknowledge prompts, and engineers often respond to one thinking the other is covered. During noisy non-incidents you get the five-minute alert firing and resolving before the thirty-minute alert fires, generating a second page for an event that is already over.
Fix: Decide which alert is authoritative for paging. Use multi-window confirmation as a gate: both must fire before a page is sent. Or use the short window as the primary page and the long window as an escalation-or-confirmation signal rather than an independent paging condition. The goal is one clear signal per event, not a cacophony.

**Pitfall 6: Copying Numbers Without Fitting Them to Your Window and Traffic**
The tell: your burn-rate thresholds and window lengths came from a conference talk or a book example. Nobody on the team can explain why those numbers were chosen. They've never been tuned.
Fix: Derive your thresholds from first principles. Start by asking "what budget consumption rate would I consider an emergency, and how long a window do I need to suppress noise at our traffic volume?" Compute the burn rate from those answers. Document the reasoning. Plan to revisit after your first few real incidents — the tradeoff paragraph in the artifact is meant to be a living document, not a one-time exercise.

---

## Terms Used

- **Burn rate** — A multiplier expressing how fast the error budget is being consumed relative to a rate that would exactly exhaust it over the full SLO window. A burn rate of 1 is exactly on budget; a burn rate of N means the budget will be exhausted in (1/N) of the window's remaining duration.

- **Burn-rate multiplier** — The numerical value of the burn rate; the factor by which actual budget consumption exceeds the sustainable rate.

- **Multi-window multi-burn-rate alerting** — An alerting architecture that runs at least two alert rules in parallel, each with a different observation window and burn-rate threshold, to catch both fast, acute failure spikes and slow, sustained degradation.

- **Fast-burn alert** — An alert rule configured with a short observation window and a high burn-rate threshold, designed to detect acute, high-severity incidents quickly and page immediately.

- **Slow-burn alert** — An alert rule configured with a long observation window and a lower burn-rate threshold, designed to detect chronic, moderate degradation that would drain the budget over days.

- **Detection time** — The elapsed time between the start of an incident and the moment an alert fires. Shorter is better, but comes with tradeoffs against false-alarm rate and budget consumed.

- **False-alarm rate** — The frequency at which an alert fires when no actual incident is occurring. High false-alarm rates cause alert fatigue.

- **Fixed-threshold alert** — An alert that fires when a metric crosses a static value, independent of the SLO target, window, or how long the threshold has been exceeded. Blunt compared to burn-rate alerting.

- **Budget consumption** — The act of spending down the error budget through actual failures. Measured as a fraction of the total budget over a window.

- **Error budget** — The amount of allowed unreliability implied by an SLO. If the SLO target is 99.9%, the error budget is 0.1% of events (or time, depending on the SLI).

- **Service Level Indicator (SLI)** — A quantitative measurement of service behavior from the user's perspective — typically a ratio of good events to valid events.

- **Service Level Objective (SLO)** — The chosen target for an SLI, set above the SLA, representing the reliability level the team aims to maintain.

- **Rolling window** — A measurement window that continuously shifts forward in time, always covering the most recent N days, as opposed to a fixed calendar period.

- **Alert fatigue** — The state in which on-call engineers stop taking alerts seriously because too many turn out to be noise or low-urgency, increasing the risk that real incidents are ignored.

- **Page** — An alert that interrupts an engineer immediately, typically via phone call or pager, implying the situation requires urgent human action.

- **Ticket** — A lower-urgency alert artifact routed to a queue for review during working hours rather than requiring immediate interrupt response.

- **Actionable alert** — An alert that, when it fires, provides a human with a clear and meaningful action to take. Alerts that fire without clear next steps erode trust.

- **Multi-window confirmation** — A technique in fast-burn alerting where both a short window and a slightly longer window must simultaneously exceed the burn-rate threshold before a page fires, reducing false alarms from brief spikes.

- **Budget tier (healthy/low/exhausted)** — Categories defined in the error-budget policy (Rung 6) that describe the current state of the error budget and govern what behaviors — such as feature work velocity — are permitted.

- **Error-budget policy** — Pre-agreed, written rules that specify what changes to process and velocity are triggered at each budget tier.

---

## Going Deeper

**Read:**
- The SRE Workbook (Google, freely available online) contains a chapter on alerting on SLOs that walks through the multi-window multi-burn-rate approach with worked examples. Read it as a source of reasoning patterns, not as a source of canonical numbers to copy.
- Alex Hidalgo's *Implementing Service Level Objectives* covers burn-rate alerting with particular attention to the tradeoffs for services with different traffic profiles.

**Practice:**
- Take one SLO you own and compute the burn rate that would exhaust the budget in 24 hours, in 3 days, and in 7 days. Write those numbers down. Now look at your existing alerts: which burn-rate tier does each one cover? What gap exists?
- Simulate: take a week of historical error rate data and replay it through your proposed burn-rate thresholds. How many times would each alert have fired? How many would have been real incidents versus noise?
- Write the tradeoff paragraph from the artifact template for at least one existing alert, even if you don't change anything yet. Simply naming the detection time, budget consumed, and false-alarm characteristics of your current scheme makes the next tuning conversation concrete.

**Bridge to Rung 9:**
An alert that fires is the beginning of the story, not the resolution. You've now designed a scheme that pages at the right moment with the right urgency. But a page arriving at 2 a.m. on an on-call engineer who has no runbook, no dashboard, and no context is almost as bad as no page at all. Rung 9 covers the human infrastructure behind the alert: how to design a humane on-call rotation that doesn't burn people out, how to write runbooks that guide the bleary engineer from "something is wrong" to mitigation in minutes, how to build dashboards that answer the specific questions the burn-rate alert is asking (which SLI is burning? where is the failure?) rather than displaying every metric at once, and how to run blameless postmortems that turn each incident into a permanent improvement to all three. The alert fires; Rung 9 is what happens next.
