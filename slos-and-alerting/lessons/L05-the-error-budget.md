# The Error Budget: Unreliability You're Allowed to Spend

> **The central reframe**: an SLO is not a line you must never cross — the gap below it is a budget of allowed failure, and remaining budget is explicit permission to take risk.

**Tier:** Intermediate  ·  **Lesson handle:** The error budget for one SLO computed two ways (allowed bad-event count and equivalent downtime) plus a paragraph on a risky action you'd take with full budget and refuse with none.

---

## Intuition

Imagine you get paid on the first of each month, and you have a personal spending budget of one thousand dollars for discretionary purchases. You do not treat that budget as a line you must never touch. The entire point of the budget is to spend it. You buy groceries, fill the gas tank, go out to dinner. Midmonth, with six hundred dollars left, you feel confident — you might splurge on a concert ticket. With fifty dollars left and two weeks to go, you go quiet. You stop browsing. You pack lunch. You are not in trouble yet, but the signal is clear: the permission to spend freely is gone.

Now flip that frame onto your service.

Your SLO says 99.9% of requests must succeed. That means 0.1% are allowed to fail. That 0.1% is not a mistake in the SLO. It is not a sign of weakness. It is the budget — the discretionary amount of unreliability the team has explicitly decided it can spend in a given window. The whole point of the error budget is to spend it.

This is the hinge that changes how reliability work feels. Before the error budget concept, every incident triggered the same emotional response: something broke, someone is to blame, we must ensure this never happens again. The severity of a ten-minute degradation at 2 AM felt identical in moral weight to a four-hour outage on a Monday morning. Both were failures. Both were bad. Both demanded root cause analysis and preventive action.

After you understand error budgets, the question changes entirely. You stop asking "did something break?" — of course things break — and start asking "how much did that cost, and how much is left?" A ten-minute degradation that consumed two percent of a generous monthly budget is just fine. That is what the budget is for. A bad deploy that burned sixty percent of the budget in an afternoon is serious, not because the deploy was immoral, but because you now have very little runway left and the month is not over.

The emotional temperature drops. The accounting clarity rises.

---

## What's actually happening

### From SLO to budget: the arithmetic

The conversion from SLO to error budget is a single subtraction.

If your SLO is 99.9%, then your allowed failure rate is 100% minus 99.9%, which is 0.1%. That 0.1% is the budget expressed as a ratio. Everything else is just deciding what units to denominate it in.

**Budget as a count of bad events.** If your service handles one million requests per month, then 0.1% of one million is one thousand. You are allowed one thousand bad requests per month before you breach your SLO. Count them. When you have used nine hundred and fifty, you have fifty remaining. That number is real and countable. It can live on a dashboard. It can decrease in front of your eyes.

**Budget as equivalent downtime.** A 30-day month contains 43,200 minutes. 0.1% of 43,200 is 43.2 minutes. If your service is completely unavailable for 43.2 minutes spread across a month, your SLO is exactly met — not breached. This is the "minutes of downtime" framing that is easier for non-engineers to grasp. It connects the abstract percentage to a concrete duration.

Both computations represent the same budget. Neither is more correct. Use whichever one makes the budget feel real and watchable for your team. Some teams use both: the event count for dashboards that engineers watch, and the minute equivalent for conversations with product managers or executives.

On a dashboard, that budget is just a small tracked object that updates as events come in:

```json
{
  "service": "checkout-api",
  "sloTarget": 0.995,
  "windowDays": 28,
  "totalRequests": 5000000,
  "allowedBadEvents": 25000,
  "badEventsConsumed": 8500,
  "budgetRemainingPct": 66.0
}
```

### The worked example

Let us make this concrete with a single realistic service.

Say you run a checkout API. Over a 28-day rolling window, you observe roughly 5 million requests. Your SLO target is 99.5% — you have set it conservatively because checkout is critical but your team is small and your infrastructure has known rough edges.

Allowed failure rate: 100% minus 99.5% = 0.5%.

Allowed bad events (event count): 0.5% of 5,000,000 = 25,000 bad requests.

Allowed downtime equivalent: 28 days is 40,320 minutes. 0.5% of 40,320 = 201.6 minutes, roughly three and a half hours.

So your monthly statement reads: "We may serve up to 25,000 bad checkout requests this window before we breach our SLO. That corresponds to roughly three hours and twenty minutes of equivalent total downtime."

On day 12, a deploy went sideways for fifteen minutes. Your SLI data shows 3,200 bad requests during that window. You burned 3,200 of your 25,000. You have 21,800 remaining. Budget status: healthy. The incident was real, the customers felt it, and you owe them a postmortem. But the budget absorbs the cost, and you have plenty left.

On day 19, a database failover during a maintenance window caused intermittent errors for forty minutes. Your SLI data shows 8,500 bad requests. You burn 8,500. Balance: 13,300 remaining, roughly 53% of budget consumed with nine days left.

Now the signal changes. You are past the halfway point on budget with nearly a third of the window remaining. That is not catastrophic yet — the budget is not exhausted — but it is a meaningful signal. A prudent team starts watching more closely, maybe delays a risky schema migration, maybe holds off on a new feature that touches the checkout path.

This is the dashboard behavior. The budget is a real countable thing you watch deplete in real time, just like watching a bank account.

### The power: reframing reliability versus velocity as accounting

Before error budgets, reliability and velocity were treated as enemies. Engineering wanted to ship features fast. SRE wanted stability. Every conversation about a risky deploy was a negotiation with no shared currency. The reliability team said "this could cause an outage." The feature team said "we need this in front of customers by Thursday." Nobody could say who was right, because there was no shared unit of measurement.

The error budget provides that unit.

When the budget is full, the conversation changes completely. "We have 21,000 bad events of remaining budget. We want to do a live database migration that historically causes about 2,000 bad events. That costs us about 10% of our remaining budget. Do we want to spend that?" That is a tractable conversation. Both sides are speaking the same language.

When the budget is nearly exhausted, the conversation is also tractable but flips the other direction. "We have 400 bad events remaining and five days left in the window. That migration would cost us 2,000. We would blow the SLO. We should not do it this window." Nobody needs to argue about instincts or risk tolerance. The numbers settle it.

This is the real value of the error budget: it converts the reliability-versus-velocity fight from a values dispute into an accounting decision. And accounting decisions have clear answers.

### Budget remaining as a permission system

Think of remaining budget as a dial that controls how aggressively you should operate.

At **full or nearly-full budget** — say, 90% or more of the window remaining — you have maximum permission to take risk. Ship the experimental feature. Run the chaos experiment that might take a node down. Do the risky live migration you have been putting off. Execute the infrastructure upgrade that has a real chance of causing a brief degradation. This is exactly when you should be doing these things, because if something goes wrong, you have budget to absorb the cost.

At **mid-budget** — somewhere between roughly 40% and 90% remaining — you proceed with normal caution. Most deploys are fine. Major infrastructure changes get a closer look. You start tracking burn rate (how fast is the budget depleting, covered in rung 8) to make sure you are not on a trajectory to exhaust it before the window closes.

At **low budget** — under roughly 40%, and especially under 10% — the permission signal reverses. Stop non-essential deploys. Freeze changes to the code paths that your SLI measures. Prioritize reliability work: fix the known flaky behavior, drain the backlog of reliability-adjacent bugs, write the runbook that does not exist yet. Do not ship features into a service with nearly no error budget remaining, because a bad day could breach the SLO and that has real consequences (especially if the SLO is backed by an SLA with customer commitments).

None of these thresholds are universal laws. They are reasonable starting points that your team should tune based on how your budget actually depletes. Which brings us to rung 6: writing an error-budget policy that makes these thresholds official, pre-agreed, and enforceable before a crisis — not negotiated in the middle of one.

### A bad deploy can burn a week's budget in ten minutes — and that is fine

One of the most freeing realizations about error budgets is that a fast, large burn is not categorically worse than a slow, small one. Both cost the same currency.

A deploy that causes a three-minute outage of completely broken responses might burn the equivalent of several days of budget in one shot. That feels alarming. But if you had four weeks of budget accumulated and this was the first incident of the window, you absorb it and move on. That is what the budget is for. The month is not ruined. Nobody is in trouble.

Conversely, a long tail of small degradations — a service that is a little slow, a little flaky, a little wrong — can quietly deplete the same amount of budget over two weeks with no single incident that triggers alarm. That slow bleed is often harder to notice and harder to attribute than a loud, obvious outage. This is part of why instrumenting budget consumption matters: you want to see both the fast burns and the slow leaks. (Burn-rate alerting, which catches exactly these patterns, is the subject of rung 8.)

The mindset shift is: stop treating every incident as equally catastrophic based on how it felt. Start asking only two questions: how much did that cost, and how much is left?

### What counts toward the budget

This seems obvious but trips people up: only bad events against the SLI measurement count. Your SLI is a specific measurement of a specific thing. If your SLI measures checkout request success rate at the API gateway, then:

- A downstream internal microservice being unhealthy counts only if it caused the gateway to return errors to users.
- Planned maintenance windows may or may not count, depending on whether you exclude them from the valid events denominator. (Your SLI definition should make this explicit — see rung 3.)
- Retried requests that eventually succeed may or may not count, depending on whether your measurement captures the first attempt or the final result.

The definition of what counts lives in the SLI spec, not in ad hoc judgment calls during an incident. If you have not written a precise SLI spec, you cannot have a precise error budget. The two are inseparable.

---

## The workflow (copy this)

Follow these steps to go from an SLO target to a living, watchable error budget.

**Step 1: State your SLO target and window.**
Write down the exact number and the exact window. Example: "99.5% of checkout API requests return a 2xx response, measured over a 28-day rolling window."

**Step 2: Compute the allowed failure rate.**
Subtract the SLO target from 100%. Example: 100% minus 99.5% = 0.5% allowed failure rate.

**Step 3: Compute the budget as a bad-event count.**
Estimate or measure your request volume over the window. Multiply by the allowed failure rate. Example: 5,000,000 requests times 0.5% = 25,000 allowed bad events.

**Step 4: Compute the budget as equivalent downtime.**
Calculate the total minutes in the window. Multiply by the allowed failure rate. Example: 28 days times 1,440 minutes/day = 40,320 minutes. Times 0.5% = 201.6 minutes.

**Step 5: Identify where budget consumption is measured.**
Confirm that your monitoring infrastructure actually counts SLI-bad events. If you cannot query "how many bad events have occurred in the last 28 days?", you cannot watch the budget deplete. This is the instrumentation gap that makes budgets abstract rather than real.

**Step 6: Note current consumption and remaining budget.**
Pull the actual count of bad events in the current window. Subtract from your allowed count. State a percentage remaining. Example: "9,700 bad events consumed of 25,000 allowed. 15,300 remaining, 61.2% of budget intact."

**Step 7: Write one paragraph on what you would do with full budget versus near-exhausted budget.**
Name a specific risky action — a schema migration, a capacity test, a live experiment — and describe how your decision changes at each end of the spectrum. This makes the "permission" nature of the budget concrete and personal.

---

## Produce the artifact

Produce this for one real or realistic SLO. Fill in the blanks.

```
ERROR BUDGET COMPUTATION
========================

Service:         [e.g., Checkout API]
SLI:             [e.g., % of POST /orders requests returning HTTP 2xx]
SLO target:      [e.g., 99.5%]
Window:          [e.g., 28-day rolling]

--- Computation ---

Allowed failure rate:     100% - [SLO%] = [X]%

Estimated request volume: [N] requests per window

Budget (bad-event count): [N] × [X]% = [Y] allowed bad events

Window in minutes:        [days] × 1,440 = [M] minutes
Budget (downtime equiv.): [M] × [X]% = [Z] minutes

--- Current state (as of [date]) ---

Bad events consumed:      [C]
Bad events remaining:     [Y - C]
Budget remaining:         [(Y - C) / Y × 100]%

--- Risk permission statement ---

[Write 3-5 sentences: What risky action would you take right now if budget
remaining were above 80%? What would you refuse or defer if budget remaining
were under 10%? Name the specific action (e.g., "live-migrate the orders
table to a new schema") and explain how the budget balance changes the call.]
```

Example filled-in risk paragraph:

> With more than 80% of budget remaining, I would proceed with the planned live migration of the orders table to the new schema, even though the migration script has only been tested in staging and carries a real risk of five to ten minutes of elevated error rates. That would cost roughly 3,000–6,000 bad events — between 12% and 24% of the remaining budget — which is a reasonable price for shipping a change we have been deferring for six weeks. With under 10% of budget remaining, I would not touch the orders table at all this window. The migration would wait. The risk of burning the remaining budget and breaching the SLO — and the SLA penalties that follow — outweigh the urgency of the schema change. I would spend that low-budget time instead fixing the flaky health check that has been contributing to sporadic bad events.

---

## Pitfalls

**Pitfall 1: Treating any budget burn as failure**

The tell: engineers apologize for "using budget" as though spending the budget is itself a mistake. The team becomes so protective of the budget that they never ship anything risky, and the budget ends every window almost untouched.

Fix: Restate the point explicitly and often — the budget exists to be spent. If you end a window with 98% of your budget unspent, you were likely too conservative: you either over-invested in reliability at the expense of velocity, or your SLO is set so loosely that it imposes no real discipline. Spending budget on a risky-but-worthwhile action is the whole point of having it.

**Pitfall 2: Never computing the budget so it stays abstract**

The tell: the team knows their SLO percentage but cannot tell you how many bad events they are allowed per month. The budget is a concept they endorse in meetings but cannot look up on a dashboard.

Fix: Do the arithmetic (steps 2–4 in the workflow above) and put the numbers somewhere visible. The budget needs to be a real countable thing, not a ratio people vaguely nod at. A Slack message once a week with "budget remaining: 14,200 of 25,000 (56.8%)" is worth more than any amount of dashboard sophistication you haven't built yet.

**Pitfall 3: Ignoring burn rate until the budget is gone**

The tell: the team only checks budget status when someone asks, typically during or after an incident. The budget drains steadily and nobody notices until it is nearly exhausted — at which point the window is almost over anyway.

Fix: Instrument consumption actively. Look at the rate of depletion, not just the remaining balance. If you are burning budget twice as fast as the window would suggest is normal, that is a signal worth acting on before you are in the red. (Burn-rate alerting, the subject of rung 8, automates this.)

**Pitfall 4: Hoarding budget and shipping nothing**

The tell: the team sees a low-budget warning and freezes everything for the rest of the window, including innocuous bug fixes and low-risk deploys that are extremely unlikely to affect the SLI. The budget becomes an excuse for paralysis rather than a precision risk signal.

Fix: Apply the freeze selectively. A low error budget should freeze changes that touch the code paths your SLI measures, especially anything with a known history of causing bad events. It should not freeze unrelated backend work, documentation, or changes to systems that do not affect your measured SLI. The goal is to protect the budget from likely costs, not to punish the team with general inactivity.

**Pitfall 5: Counting the wrong events into the budget**

The tell: your "bad event count" includes errors from planned maintenance windows, synthetic monitoring probes, or retries that eventually succeeded — things that arguably do not represent a user experiencing a failure.

Fix: Audit what your SLI actually measures and make sure your budget consumption metric matches precisely. Bad events for budget purposes are exactly the events that count as "bad" in your SLI numerator definition. If planned maintenance is excluded from valid events in your SLI, those errors do not count against the budget either. Precision here matters because sloppy counting erodes trust in the budget as a number.

**Pitfall 6: Confusing budget exhaustion with SLA breach**

The tell: someone says "we're about to breach our SLA" when they mean "we're about to exhaust the error budget." Or, the budget is treated as identical to the SLA threshold — any burn at all is treated as a contractual violation.

Fix: Keep the three concepts distinct. The SLI is the measurement. The SLO is your internal target. The SLA is a separate, lower-set contract with external parties. Exhausting the error budget means you have hit your SLO target, which may or may not trigger SLA consequences depending on how the SLA is written. Many SLAs have their own measurement periods, grace clauses, and credit formulas that are deliberately offset from the SLO. Treat SLO breach as an internal quality signal; treat SLA breach as a separate legal and business event.

---

## Terms used

- **Reliability**: The property of a system that describes how consistently it does what users expect. In this lesson, reliability is always quantitative — a ratio of good interactions to total interactions.

- **Service Level Indicator (SLI)**: A quantitative measurement of one aspect of the service's behavior from the user's perspective. The SLI produces the ratio that the SLO target is applied to.

- **Service Level Objective (SLO)**: The internal target for the SLI. An SLO of 99.5% means you aim to keep the SLI at or above 99.5% over the specified window. It is a chosen target, not a contractual commitment.

- **Service Level Agreement (SLA)**: A contract with customers or users that includes reliability commitments and consequences for breach. The SLA target is typically set below the SLO to provide a buffer.

- **Good events**: Requests or interactions that the SLI definition counts as successful. The numerator of the SLI ratio.

- **Valid events**: All requests or interactions that the SLI definition counts as eligible measurements. The denominator of the SLI ratio.

- **Allowed failure**: The fraction of valid events that are permitted to be bad without breaching the SLO. Equal to 100% minus the SLO target.

- **Error budget**: The total count (or equivalent duration) of allowed bad events within a given measurement window. Computed as: allowed failure rate times total valid events (or total window minutes).

- **Budget consumption**: The number of bad events that have already occurred in the current window. The amount of the error budget that has been spent.

- **Budget remaining**: The error budget minus consumed bad events. The amount of allowed failure still available. When this reaches zero, the SLO is breached for the window.

- **Velocity vs reliability tradeoff**: The tension between shipping new features or changes quickly (which risks introducing failures) and maintaining stable, reliable service. The error budget converts this from a values argument into a quantified accounting decision.

- **Measurement window**: The time period over which the SLI is computed and the budget is denominated. Common choices are 28-day rolling, 30-day rolling, or calendar month.

- **Rolling window**: A measurement window that slides forward continuously, always covering the most recent N days, rather than resetting at a fixed calendar boundary.

- **SLO target**: The specific percentage chosen as the reliability goal for a given SLI. The SLO target determines the allowed failure rate and thus the size of the error budget.

- **Number of nines**: A shorthand for expressing reliability targets (99.9% = "three nines," 99.99% = "four nines"). More nines means a smaller error budget and tighter constraints on the team.

- **Burn rate**: How fast the error budget is being consumed relative to the rate at which the window is elapsing. A burn rate greater than 1 means you are spending budget faster than the window replenishes, putting you on a trajectory to exhaust it.

- **Error-budget policy**: A pre-written set of rules that specifies what the team does at each budget tier (healthy, low, exhausted). Covered in rung 6. A budget without a policy attached is information without action.

---

## Going deeper

**Read:**
The original public framing of error budgets comes from Google's Site Reliability Engineering book (freely available online). Chapter 3 covers the SLO/error-budget philosophy at length. Read it not for specific tooling details but for the philosophical arguments about why treating reliability as a budget changes organizational behavior.

**Practice:**
Pick a service you operate or know well. Estimate its request volume over a month. Set a hypothetical SLO (or use the real one if it exists). Produce both computations from the artifact template — bad-event count and equivalent downtime. Then write the risk paragraph. The exercise of naming a specific risky action and explaining how the budget balance changes the decision is the fastest way to internalize what the budget actually governs.

For the instrumentation side: look at whatever monitoring tool your team uses and find a way to query the count of SLI-bad events over the last 28 days. If you cannot find it, that is your first reliability project — without this number, your budget is conceptual, not operational.

**Bridge to rung 6:**
You now understand what an error budget is, how to compute it, and why remaining budget is permission to take risk. But a budget without a policy is just a number. Left to interpretation, the same budget balance will mean "freeze everything" to one engineer and "ship aggressively" to another. Rung 6 covers error-budget policy: the pre-agreed, tiered ruleset — healthy, low, exhausted — that specifies exactly what the team does at each level. A policy turns the budget from an interesting metric into something that actually governs team behavior. It is the difference between accounting and accountability.
