# Alerting That Doesn't Lie

> Most alerting systems lie in two directions at once: they page you for things that don't matter, and they stay quiet for the thing that does. The fix is a single discipline — alert on **symptoms your users actually feel**, tie the page to your error budget burning, and treat every page as a debt against a human's attention. An alert set that cries wolf is not a safety net; it's the reason the real incident gets missed. This rung is where you stop collecting alerts and start *curating* them.

**Tier:** Operate
**Lesson handle:** alerting-that-doesnt-lie

## Intuition

Here's the trap, stated plainly: you wire up a monitoring tool, it offers a hundred built-in checks, you enable most of them because each one *sounds* important, and within a month your phone buzzes so often that you've muted it. Then a real outage happens at 2am, the page goes off, and it looks exactly like the other forty pages you ignored this week. You sleep through it. The system was "monitored" the entire time.

The mistake is treating alerting as *coverage* — "alert on everything so nothing slips through." Coverage is the wrong goal. Attention is finite, and every alert spends it. The right goal is **signal**: a small number of alerts where the page going off reliably means *a human needs to act now*. If a page can be ignored without consequence, it should not be a page. If it can't be acted on, it should not be a page. Everything else is a dashboard or a ticket.

The single most useful reframing: **alert on what the user is experiencing, not on what the machine is doing.** Your user does not care that a CPU is at 90% — plenty of healthy services run hot. They care that their requests are failing or slow. So page on "requests are failing or slow." CPU at 90% is a *clue* you look at *after* the symptom fires, not a reason to wake someone. This is symptom-based vs. cause-based alerting, and it's the spine of this whole lesson.

## What's actually happening

There are two failure modes, and they're the same disease.

**Cause-based alerts are noisy by construction.** A symptom (users see errors) has few signals but high meaning. A cause (CPU, memory, disk, queue depth, connection count, replica lag…) has *many* signals, most of which are fine most of the time. CPU spikes to 95% and recovers on its own constantly. Disk crosses 80% and sits there for weeks harmlessly. Each cause-based alert is a near-certain future false alarm, because the cause can be "bad" while the user is perfectly happy. Stack twenty of these and you've built a noise machine. Worse, causes are *unbounded* — there are a hundred ways to be unhealthy, and you'll never enumerate them, so cause-based coverage is a fool's errand. But there's only a handful of *symptoms* (slow, erroring, unavailable, wrong data), and they catch the hundred causes for free, because every cause that matters eventually shows up as a symptom.

**This connects directly to your SLO.** From [SLIs, SLOs & error budgets](./L02-slis-slos-error-budgets.md): your SLI already *is* a symptom measured from the user's side (fraction of requests fast and successful). Your SLO is the line. So the most honest possible alert is: **"we are burning the error budget fast enough to miss the SLO."** That's a burn-rate alert, and it's the gold standard because it's defined entirely in terms of user pain plus the budget you agreed to protect.

A burn rate is how fast you're consuming budget relative to "even" spend. Burn rate 1 means you'd exactly exhaust the budget over the whole SLO window. Burn rate 14 means you'd exhaust a 30-day budget in roughly two days — a real fire. The trick is using **multiple windows at multiple rates** so you page appropriately:

- **Fast burn** (high rate, short window): e.g. budget burning at 14× over the last hour → *page now*, something is actively breaking.
- **Slow burn** (low rate, long window): e.g. burning at 2× over the last 6 hours → a *ticket*, a leak that will matter by next week but doesn't need a human out of bed.

The short window makes the page fast to fire and fast to clear (so a 5-minute blip doesn't ruin your night unless it persists). The long window catches the slow bleed that a short window would miss. Together they replace a dozen static threshold alerts with two that are both sensitive and quiet. The deep mechanics — exact windows, dual-window-dual-rate setups, picking thresholds — live in the dedicated guide ([SLOs, Error Budgets & Alerting](../../slos-and-alerting/_index.md)); for this rung the principle is enough: *the page is keyed to the budget, not to a raw resource number.*

A fast-burn rule keyed to the budget, not a raw resource, looks like this:

```yaml
alert: CheckoutErrorBudgetBurnFast
expr: |
  (1 - sum(rate(http_requests_total{service="checkout",status!~"5.."}[1h]))
       / sum(rate(http_requests_total{service="checkout"}[1h])))
    > (14 * 0.001)
for: 5m
labels:
  severity: page
annotations:
  runbook: https://runbooks.internal/checkout-burn-fast
```

### The severity ladder

Not every signal deserves the same response. Sort every alert onto exactly one of three rungs:

1. **Page now (wake a human).** A symptom is actively hurting users *and* it won't fix itself *and* a person must act. This is the only tier allowed to interrupt sleep. Burn-fast alerts and "service is down" live here. Keep this list short enough to recite from memory.
2. **Ticket (handle in business hours).** Something is wrong or trending wrong but has slack — slow budget burn, a cert expiring in 20 days, a disk that'll fill next week. It goes in a queue and gets done during the day. No interruption.
3. **Dashboard-only (look when you look).** Context you want *while investigating*, not a notification: CPU, memory, queue depth, cache hit rate, per-endpoint latency. These are how you find the *cause* once a symptom has paged you. They never notify anyone on their own.

The discipline is the demotion: most things people instinctively make pages belong on rung 2 or 3. If you can't answer "what does the responder *do* in the next ten minutes?", it isn't a page.

### Alert fatigue is the actual risk

This is the part people underweight. **The number-one reason real incidents get missed is not gaps in coverage — it's alert fatigue.** When pages are mostly noise, the human response is rational: you start ignoring them. You mute the channel, you skim the subject line and dismiss, you stop trusting the pager. The system is technically alerting and effectively silent. A noisy alert set is *worse* than a sparse one, because it actively trains the responder to disregard the signal you most need them to catch.

So noise isn't a nuisance to tolerate — it's a reliability defect. A false page costs real attention, erodes trust in the whole system, and (when it lands at night) degrades the judgment of the one person you're counting on tomorrow. Every alert you can't justify is borrowing against the responder's ability to catch the one that counts.

### On-call health is a reliability metric

Because of that, you measure the *humans*, not just the machines. A healthy on-call rotation has a few properties worth tracking like any other SLI:

- **Sustainable page volume.** A rough sanity line: more than ~2 pages per on-call shift, or pages that routinely break sleep, means the alert set is broken — fix the alerts, don't just endure them.
- **Actionability.** Every page corresponds to something the responder can *do*. "FYI, traffic is high" is not a page.
- **Every page has a runbook.** A linked, current [runbook](../dictionary.md) so response doesn't depend on one person's memory at 3am. No runbook → either write one or demote the alert.
- **Low false-positive rate.** Track what fraction of pages led to real action. If half your pages are "no action needed," half your alerts are lying.

On-call health rolls up into the through-line of this whole guide: protecting the humans *is* part of engineering reliability. A burned-out responder who's stopped trusting the pager is a reliability risk exactly like an un-tested backup. (Where this meets the actual response — runbooks, comms, postmortems — see [Incident Response & Blameless Postmortems](../../incident-response/_index.md).)

## The workflow (copy this)

How to audit an existing noisy alert set and cut it down, one alert at a time:

1. **Inventory every alert that can notify a human.** List them with: what it fires on, what tier it's pretended to be, and how often it fired in the last 30 days.
2. **For each alert, ask the three killer questions.**
   - *Does this fire on a symptom a user feels, or a cause that may not matter?* Cause → candidate for demotion to dashboard.
   - *When it fires, does a human take an action in the next ten minutes?* No → demote to ticket or dashboard.
   - *In the last 30 days, what fraction of its fires led to real action?* Low → it's noise; demote or delete.

```mermaid
flowchart TD
    A[Alert fires] --> Q1{"Symptom users feel,<br/>or a cause that may not matter?"}
    Q1 -->|cause| D[Dashboard only]
    Q1 -->|symptom| Q2{"Human acts in<br/>next 10 minutes?"}
    Q2 -->|no| T[Ticket]
    Q2 -->|yes| Q3{"Last 30 days:<br/>fired but no action taken?"}
    Q3 -->|mostly| T
    Q3 -->|rarely| P["Page (rung 1)"]
```

*The three killer questions, applied in order, sort every alert onto exactly one rung of the severity ladder.*

3. **Sort survivors onto the severity ladder.** Be ruthless about rung 1. If it doesn't need to wake someone, it isn't a page.
4. **Re-express the page-tier alerts as symptom/burn-rate alerts where you can.** Replace "CPU > 90%", "memory > 85%", "queue > 1000" with one budget-burn alert on the user-facing SLI. The causes become dashboard panels you consult *after* the page.
5. **Attach a runbook to every surviving page.** One link, current, with the first three things to check. No runbook is itself a finding.
6. **Set a noise budget and review it.** Pick a tolerable page volume; review fired-pages on a cadence and demote/delete the repeat offenders. Alert hygiene is ongoing, not a one-time purge.

### Worked examples: bad → good

- **Bad:** *Page when CPU > 90% for 5 min.* Healthy services run hot; this fires constantly and means nothing on its own.
  **Good:** *Page when the request-success SLI is burning the 30-day error budget at ≥14× over the last hour.* CPU becomes a dashboard panel you check after the page.

- **Bad:** *Page when any host's disk > 80%.* Fires for weeks before anything breaks; pure noise at night.
  **Good:** *Ticket when projected days-to-full < 14; page only when < 1 day.* Slack becomes a daytime task, not a 2am wake.

- **Bad:** *Page on each individual 5xx (alert per error).* A blip floods you; a real outage is indistinguishable from background noise.
  **Good:** *Page when the 5xx rate breaches the burn-rate threshold over a 5-min and 1-hr window.* Blips self-clear; sustained breakage pages once.

- **Bad:** *Page when the nightly job's host load is high.* A cause, on a thing users never see.
  **Good:** *Ticket if the job hasn't reported success by its SLA time.* Alerts on the outcome (did the job deliver?), not the machine.

### If you're the only pager

As a solo or first engineer, this isn't optional polish — it's survival. There's no rotation to absorb noise and no one else to catch what you sleep through; the pager *is* you, every night. A bloated alert set will train *you* specifically to ignore your own phone, and then you'll miss the one outage that matters with no backup. Ruthless alert hygiene matters *more* when you're alone, not less. Practically: keep rung 1 to the two or three things that genuinely justify waking *you* up, push everything else to a daytime ticket queue, and write the runbook now — because future-you at 3am won't remember, and there's no one to ask.

## Produce the artifact

Pick one real service you own or have owned. Write **three symptom-based, page-tier alerts** for it. For each, capture:

- **What it fires on** — stated as a symptom the user feels (slow / erroring / unavailable / wrong data), ideally tied to an SLI and a burn-rate condition.
- **A one-line runbook** — the first thing the responder does when it fires.

Format:

```
ALERT 1
  Fires on:  <symptom + condition, e.g. "request-success SLI burning 30-day budget ≥14×/hr">
  Runbook:   <one line: first action, e.g. "check deploy timeline; roll back last release if it correlates">

ALERT 2
  ...

ALERT 3
  ...
```

Constraint that does the teaching: **none of the three may be a raw resource threshold** (no "CPU > X", no "memory > Y"). If you can't phrase it as something a user feels, it doesn't belong on the page tier — which is exactly the muscle this rung builds.

## Pitfalls

- **Confusing coverage with safety.** "We alert on everything" is the disease, not the cure. More alerts means *less* signal, because each one spends finite attention.
- **Paging on causes.** CPU/memory/disk/queue-depth pages are near-certain future false alarms. They're dashboard panels, not pages.
- **No severity ladder.** When everything is a page, nothing is. If you can't say what the responder *does* in ten minutes, it isn't a page.
- **Tolerating noise as "just how on-call is."** Noise is a reliability defect that trains people to ignore the pager. Track false-positive rate and cut the liars.
- **Pages with no runbook.** A page nobody knows how to action is just anxiety. No runbook → write one or demote.
- **Static thresholds where burn rate belongs.** A flat "errors > N/min" can't tell a harmless blip from a real fire. Tie the page to the budget instead.
- **Never re-auditing.** Alert sets rot — new alerts get added, old ones stop mattering. Without a recurring review, you drift back to noise.

## Terms used

See the [dictionary](../dictionary.md) for full definitions: **alerting**, **symptom-based vs. cause-based alerting**, **alert fatigue**, **SLI**, **SLO**, **error budget**, **golden signals**, **on-call**, **runbook**, **MTTR / MTTD**.

## Going deeper

- [SLIs, SLOs & error budgets](./L02-slis-slos-error-budgets.md) — the contract this lesson's burn-rate alerts are built on; read it first if budgets are fuzzy.
- [SLOs, Error Budgets & Alerting](../../slos-and-alerting/_index.md) — the deep-dive sibling: exact burn-rate windows, dual-window-dual-rate setups, threshold math.
- [Incident Response & Blameless Postmortems](../../incident-response/_index.md) — what happens *after* a good page fires: triage, mitigate, comms, and the postmortem that feeds back into your alert set.
- [Observability — metrics, logs, traces](./L03-observability-metrics-logs-traces.md) — the dashboards you reach for *after* a symptom pages, to find the cause.
