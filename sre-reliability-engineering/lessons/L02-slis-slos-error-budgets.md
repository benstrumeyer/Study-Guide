# SLIs, SLOs & Error Budgets

> The core SRE contract: measure what users feel (SLI), commit to a target over a window (SLO), and spend the leftover unreliability (error budget) to buy shipping freedom. This is the umbrella version — the deep mechanics live in [../slos-and-alerting/_index.md](../../slos-and-alerting/_index.md).

**Tier:** Foundation
**Lesson handle:** slis-slos-error-budgets

## Intuition

You've shipped a lot of frontend. You've felt the difference between "the site is up" and "the site feels broken" — a page that technically returns 200 but takes nine seconds, a checkout that works for you but throws for one user in fifty. "Up" is a binary that lies. Reliability is not a switch; it's a ratio, measured from the user's seat.

Here's the whole idea in one move. Pick a number that tracks whether users are getting what they came for. Decide what fraction of the time that number must be good. Whatever's left over — the gap between your target and perfection — is a budget you are *allowed to spend*. You spend it by shipping risky things: new features, migrations, dependency bumps, infra changes. When the budget is healthy, you ship fast. When it's gone, you stop shipping and fix reliability until it refills.

That reframing is the entire point of this lesson. Reliability stops being a vibe ("are we stable enough?") and becomes an account with a balance. Engineers argue less, because the number decides. A non-technical exec can understand "we're out of budget, so this quarter we pay down reliability before new features" far more easily than "the p99 latency on the orders service is concerning." You will be the person who can say that sentence and back it with data. That's the fluency the role is hiring for.

The honest part: you haven't owned this end to end, and an interviewer can smell memorized definitions. So this lesson is built to give you the *judgment* underneath the terms — why 99.9 and not 99.99, what to actually do the morning the budget runs out — not just the vocabulary.

## What's actually happening

Four terms. Keep them straight and you're ahead of most people who use them interchangeably.

**SLI — Service Level Indicator.** A measured number, almost always a ratio: `good events / total events`, expressed as a percentage. "Good" is defined from the user's perspective. Examples:

- Availability SLI: `successful requests / total requests`.
- Latency SLI: `requests served faster than 300ms / total requests` (note: this is *also* a ratio of good-to-total, not "the average latency" — you'll see why under Pitfalls).
- Quality/correctness SLI: `responses without a degraded fallback / total responses`.

The discipline is that an SLI is *measured*, continuously, from real traffic. Not estimated. Not "I think it's fine."

**SLO — Service Level Objective.** A target for an SLI over a time window. "99.9% of requests succeed, measured over a rolling 28 days." Two halves matter equally: the *threshold* (99.9%) and the *window* (28 days). A target with no window is meaningless — 99.9% over an hour and 99.9% over a quarter are wildly different promises. The SLO is an internal commitment your team sets and defends.

**SLA — Service Level Agreement.** A *contractual* promise to a customer, with consequences (refunds, credits, penalties) if you miss it. The rule of thumb: your SLA is looser than your SLO. If you contractually promise 99.9%, you internally target 99.95%, so you trip your own alarms and react *before* you breach the contract. The SLA is a business/legal artifact; the SLO is the engineering artifact you operate against day to day. Most internal services have no SLA at all — just SLOs.

**Error budget.** The arithmetic complement of the SLO: `error budget = 1 − SLO`. If your SLO is 99.9%, your error budget is 0.1% of events. Over 28 days, that's a concrete, countable quantity of allowed failure. Translated to time (for a simple always-on service):

| SLO | Error budget | Approx. allowed downtime / 30 days |
|-----|-------------|-------------------------------------|
| 99% | 1% | ~7.2 hours |
| 99.9% ("three nines") | 0.1% | ~43 minutes |
| 99.95% | 0.05% | ~21 minutes |
| 99.99% ("four nines") | 0.01% | ~4.3 minutes |

(Event-ratio budgets are usually better than time-based ones — see Pitfalls — but the time table makes the cost of each extra nine visceral.)

The conceptual leap: **the error budget is a resource you are supposed to spend.** Unspent budget is not a gold star — it's a signal you're being too conservative and could be shipping faster. Spent budget is not failure — it's the cost of doing business. You only have a *problem* when you overspend.

**Burn rate.** How fast you're consuming the budget relative to "even" consumption. Burn rate of 1 means you'll use exactly 100% of your budget by the end of the window — sustainable. Burn rate of 10 means you're spending ten times faster than allowed; at that pace you'll exhaust a 28-day budget in under 3 days. Burn rate is the signal that turns a budget into alerting — fast burn pages a human, slow burn opens a ticket. (The exact multi-window burn-rate alerting math is the heart of [../slos-and-alerting/_index.md](../../slos-and-alerting/_index.md); here just hold the intuition: *rate*, not *level*, is what you alert on.)

A reliability contract, once you've filled in the fill-in-the-blanks version above, is really just this shape underneath:

```json
{
  "service": "checkout-api",
  "sli": {
    "good": "http_requests{status<500,latency_ms<400}",
    "total": "http_requests{}"
  },
  "slo": { "target": 0.999, "windowDays": 28 },
  "errorBudget": { "totalPct": 0.001, "remainingPct": 0.00062, "burnRate1h": 3.1 }
}
```

*The SLO's four moving parts — what's measured, the target, the window, and the live remaining budget — as one object.*

## The workflow (copy this)

This is the sequence for defining the contract for one service. Do it in this order — picking the SLI before you understand the user journey is the classic mistake.

1. **Name the user and the journey.** Who depends on this service, and what does success look like *to them*? "A shopper completes checkout." "A dashboard loads within a couple seconds." Not "the pods are healthy."

2. **Pick the SLI from the golden signals.** The four golden signals are your menu:
   - **Latency** — how long requests take (and split fast-success from slow-failure; a fast error is still an error).
   - **Traffic** — demand on the system (usually context, not an SLI itself).
   - **Errors** — rate of requests that fail.
   - **Saturation** — how full the system is (CPU, memory, queue depth — a *cause* signal, more useful for capacity than for user-facing SLOs).

   For a user-facing SLO, you almost always land on **errors** and/or **latency**, because those are what the user feels. Saturation and traffic tell you *why*, but the user doesn't experience your queue depth — they experience a slow or failed request. Pick the one or two indicators that, if they go bad, the user is genuinely unhappy. Resist measuring everything; an SLO on a metric no user feels is noise.

3. **Define "good" precisely.** Write the exact numerator and denominator. "Good = HTTP requests that return < 500 AND complete in < 400ms, as measured at the load balancer. Total = all HTTP requests except health checks." Ambiguity here poisons everything downstream. Decide *where* you measure (client, edge, load balancer, server) — closer to the user is more honest and harder to instrument.

4. **Set the SLO target — as a cost decision, not an aspiration.** Don't reach for 99.99% because more nines feel better. Each nine is roughly an order of magnitude more expensive: more redundancy, more on-call discipline, more architectural complexity, slower shipping. Ask: *what reliability do users actually need, and what will they tolerate?* A background batch job might be fine at 99%. A login service might need 99.95%. The right target is the loosest one your users won't notice — anything tighter is money and velocity spent for no perceived gain. A defensible SLO sentence sounds like: "99.9% over 28 days, because below that users start filing tickets, and above that we'd be slowing feature work for reliability nobody asked for."

5. **Compute the error budget and the burn-rate thresholds.** `1 − SLO`, expressed in events over the window. Decide what burn rates trigger what response (fast burn → page; slow burn → ticket). Defer the exact thresholds to the deep-dive.

6. **Write the error-budget policy** — what *happens* when the budget is healthy vs. exhausted. This is where the contract gets teeth, and it's the bridge to [./L10-reliability-vs-velocity.md](./L10-reliability-vs-velocity.md). Minimum viable policy:
   - **Budget healthy (plenty left):** ship freely. Take reasonable risks. Unspent budget is permission to move faster.
   - **Budget low (e.g., < 25% remaining):** slow down. Prioritize reliability work, add scrutiny to risky changes, no optional migrations.
   - **Budget exhausted (breached SLO for the window):** feature freeze. Engineering effort redirects to reliability until the budget recovers. This is agreed *in advance*, in writing, so it's not a fight every time — it's just the policy executing.

7. **Review on a cadence.** SLOs are not set-and-forget. Revisit quarterly: is the target still right? Is the SLI still measuring what users feel? Did the product change?

## Produce the artifact

Pick **one real system you've actually built** — a frontend app with an API behind it, a service, even a side project with real users. Write its reliability contract. Keep it to one page. Fill in every blank with a concrete value, not a placeholder:

```
Service: ____________________________________
User & journey: who depends on this, and what does success feel like to them?
  ____________________________________________

SLI #1
  Name (latency / errors / quality): ___________
  Good events  = __________________________________
  Total events = __________________________________
  Measured where (client / edge / LB / server): _______

SLI #2 (optional — only if a second one is genuinely user-felt)
  Name: ___________
  Good  = _________________________________________
  Total = _________________________________________

SLO
  Target: ______%  over a rolling ______-day window
  Why this number and not one nine more or less:
  ____________________________________________

Error budget
  1 − SLO = ______%  of events  ( ≈ ______ failures / window )

Error-budget policy (one line each)
  Healthy:    ______________________________________
  Low:        ______________________________________
  Exhausted:  ______________________________________
```

If you can write this for a system you built and *defend the SLO number out loud* — "99.9, because…" — you have the fluency the founding-engineer role wants. The Director of Systems owns the infra; you want to be the person who can sit in a room and reason about the reliability *contract* on top of it. This one page is exactly that conversation.

## Pitfalls

- **Averages hide the pain.** "Average latency is 120ms" can be true while 5% of users wait 8 seconds. Always express latency SLIs as a *threshold ratio* (requests under Xms / total) and reason in percentiles (p95, p99), never the mean. The mean is the metric that makes a broken service look fine.

- **Chasing nines you don't need.** 99.99% is not "better," it's *more expensive* — in infrastructure, in on-call burden, in shipping speed. Setting an SLO tighter than users can perceive burns money and velocity for nothing. The target is a business decision about cost vs. need, not an engineering ego score.

- **The 100% trap.** A 100% SLO means a zero error budget, which means you can never ship anything risky, ever. It's not a goal, it's a paralysis. Always leave budget to spend.

- **No window = no SLO.** A threshold without a time window is undefined. "99.9%" over what? Always state the window.

- **Hoarding the budget.** Treating unspent budget as success inverts the whole model. Consistently coming in way under budget means you're shipping too cautiously — that's a finding, not a trophy.

- **SLI on a metric users don't feel.** CPU saturation, pod restarts, queue depth — these are valuable *cause* signals for debugging and capacity, but they're poor SLOs because the user doesn't experience them directly. Reserve SLOs for what the user feels.

- **SLA tighter than SLO.** If your contractual promise is stricter than your internal target, you'll breach the contract before your own alarms fire. SLA must be the looser of the two.

- **Measuring server-side and calling it user experience.** A request that succeeds at your server but never reached the user (CDN error, client timeout) is still a bad experience. Know the gap between where you measure and where the user sits, and be honest about it.

## Terms used

See [../dictionary.md](../dictionary.md) for full definitions: SLI, SLO, SLA, error budget, burn rate, golden signals (latency, traffic, errors, saturation), percentile (p95/p99), availability, rolling window.

## Going deeper

- **The mechanics** — burn-rate alerting math, multi-window/multi-burn-rate alerts, how to instrument SLIs without lying: [../slos-and-alerting/_index.md](../../slos-and-alerting/_index.md).
- **The policy in action** — how the error budget actually governs the tradeoff between shipping and stability, and what a freeze really looks like: [./L10-reliability-vs-velocity.md](./L10-reliability-vs-velocity.md).
- **Where the data comes from** — the metrics/logs/traces that let you measure an SLI at all: [./L03-observability-metrics-logs-traces.md](./L03-observability-metrics-logs-traces.md) and the instrumentation deep-dive at [../opentelemetry/_index.md](../../opentelemetry/_index.md).
- **Why reliability is a feature you budget for** at all, the framing this whole rung rests on: [./L01-reliability-is-a-feature.md](./L01-reliability-is-a-feature.md).
