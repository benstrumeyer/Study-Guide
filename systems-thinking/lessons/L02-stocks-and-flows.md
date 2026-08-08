# Rung 2 — Stocks and Flows: What Piles Up, and What Fills or Drains It

> **The bathtub law**: a stock can only change through its flows — no amount of wanting, urgency, or willpower moves a level; only a rate does.

**Tier:** Beginner  ·  **Lesson handle:** A completed bathtub worksheet — one named stock, its labeled inflows and outflows as distinct rates, a note on which flow is currently larger, and one sentence predicting the direction of change this month.

---

## Intuition

Picture a bathtub. Not a dramatic one — just the ordinary porcelain kind with a faucet at one end and a drain at the other.

The water level in the tub is the thing you can see at any single instant. Take a photograph: the photograph captures a level. It does not tell you whether the faucet is on or whether the drain is open. It just shows you how much water is there right now. That level is a **stock**.

The faucet is a **flow**. Specifically, it is an **inflow** — it adds water to the tub over time. If the faucet runs at two liters per minute, that rate is not the same thing as the level. You cannot photograph a rate. You can only observe it over an interval: two liters arrived in the last minute, ten liters will arrive in the next five. The drain is the other flow — an **outflow** — removing water at its own rate.

Now here is the one rule that the entire rung rests on: **the water level rises when inflow exceeds outflow, falls when outflow exceeds inflow, and holds steady when the two are equal.** Nothing else governs it. Not how desperately you want the level lower. Not a memo to the faucet. Not positive thinking. The level responds — slowly, patiently, inexorably — only to the arithmetic difference between what flows in and what flows out.

That sounds obvious. It is, in the bathtub. But humans are remarkably bad at keeping the analogy alive when the tub is a ticket backlog, a bank balance, a reputation, a team's morale, or a codebase's technical debt. We manage those things as if a strong desire to lower the level were itself a lever. It is not. The levers are always the flows.

Everything in this lesson is the bathtub, restated and extended until the insight is durable.

```mermaid
flowchart LR
    Inflow(["Inflow<br/>faucet"]) --> Stock[("Stock<br/>water level")]
    Stock --> Outflow(["Outflow<br/>drain"])
```

*The level only moves through the flows on either side of it — there is no third arrow into the tub labeled "willpower."*

---

## What's Actually Happening

### Stocks: What You Can Photograph

A stock is any quantity that **accumulates** over time and has a measurable level at any instant. The defining test: could you take a snapshot of it right now and read off a number? If yes, it is probably a stock.

Concrete examples across domains:

- **Cash in a bank account.** At 11:47 a.m. today, the balance is $84,200. That is the stock. Revenue flowing in and operating costs flowing out are the flows.
- **Ticket backlog.** At the end of sprint planning, 237 tickets sit in the queue. That is the stock. New tickets arriving from stakeholders are the inflow; resolved and closed tickets are the outflow.
- **Technical debt.** The codebase contains some accumulated mass of expedient shortcuts, undocumented hacks, and absent tests. You cannot photograph it with a single number the way you photograph a bank balance, but it accumulates, it has a level at any moment, and it changes only through flows (debt-adding shortcuts in; debt-paying refactors out). Stocks do not have to be perfectly quantifiable to be real.
- **Trust between a team and its users.** Accumulated over time through reliability, transparency, and delivered promises. Eroded by outages, surprises, and broken commitments. At any moment, that accumulated trust sits at some level — and it changes only through flows.
- **Users on a platform.** Total registered active users right now. Growing through signups; shrinking through churn and deletion.
- **Headcount.** The number of people employed by a team today. Grows through hiring; shrinks through attrition, layoffs, and transfers out.
- **Inventory.** Units of a product sitting in a warehouse. Grows as manufacturing produces; shrinks as orders ship.

A stock's shape, once you strip away the prose, is just a level plus a list of named rates — the kind of thing you'd log to a metrics system:

```json
{
  "stock": "open_engineering_tickets",
  "level": 340,
  "unit": "tickets",
  "inflows": [
    { "source": "stakeholder_requests", "rate": 55, "unit": "tickets/week" },
    { "source": "bug_reports", "rate": 10, "unit": "tickets/week" }
  ],
  "outflows": [
    { "source": "resolved_closed", "rate": 40, "unit": "tickets/week" },
    { "source": "expired_wont_fix", "rate": 5, "unit": "tickets/week" }
  ]
}
```

Notice the units discipline the object enforces for you: `level` has no time denominator, every `rate` does.

Notice what all of these have in common. They are **nouns**. They are things. They can be measured at a point in time. They have **units** — dollars, tickets, people, units of product — not "dollars per month" or "tickets per day." The per-time phrasing is the tell that you have shifted from stock to flow.

### Flows: What You Can Only Observe Over an Interval

A flow is a **rate** — a quantity per unit of time. Revenue is dollars per month. Hiring is people per quarter. Ticket arrivals are tickets per week. Churn is users per month.

The critical feature of a flow: you cannot photograph it. If someone shows you the bank balance at this exact instant, you know the stock. You do not know the flow. To know the flow, you need two snapshots and the time between them, or you need to directly measure the rate of movement (gallons per minute through the faucet). Flows require time; stocks do not.

This distinction sounds pedantic. It is not. The moment you confuse a stock for a flow — or vice versa — your predictions fail.

**Example:** A manager says, "We have 500 tickets in the queue" and another says "We're getting 50 tickets a week." The first statement is about the stock. The second is about an inflow. They are measuring fundamentally different things with different units (tickets vs. tickets/week). A plan that treats them as equivalent — say, planning to "resolve the 500 tickets" at 50 resolutions per week, without accounting for the 50 new arrivals per week — will be wrong by a factor of two.

### The Law: A Stock Changes Only Through Its Flows

State this clearly, because it is easy to accept intellectually and then violate in practice:

**You cannot directly change a stock. You can only change a stock by changing one or more of its flows.**

If the backlog is too high, the only levers you have are:
- Increase the resolution rate (outflow up)
- Decrease the arrival rate (inflow down)
- Both simultaneously

Telling the team to "get the backlog down" is not a lever. Assigning a project manager to "own" the backlog number is not a lever. Both of those are expressions of intent aimed at the stock. They do nothing unless they translate into actual changes in one of the flows.

This is not a subtle point. It is the operational content of the bathtub analogy. Every actionable implication of this rung comes back here.

### Stocks as Buffers and Memory

Stocks play two roles that are easy to miss.

**First, a stock acts as a buffer.** It decouples inflow from outflow. Consider a warehouse. A retailer does not need their factory to produce exactly as many units as customers buy on any given day. The warehouse absorbs the difference. When manufacturing runs ahead of sales, inventory builds. When sales spike faster than manufacturing can respond, inventory draws down. Without the warehouse (the stock), the retailer would have to either turn customers away or run the factory at perfectly variable rates — both costly. The warehouse makes the system more robust to variability.

The same applies everywhere. Cash in a bank account is a buffer between the rate at which revenue arrives and the rate at which expenses must be paid. A queue of pre-written content is a buffer between the rate at which writers produce and the rate at which readers consume. A ticket backlog (when it is not exploding) is a buffer that lets the engineering team prioritize rather than react to every request instantaneously.

Buffers are not inherently bad. They are one of the most fundamental reasons systems can function under variable conditions. The danger is when a buffer grows without bound because inflow persistently exceeds outflow, or when the stock behind the buffer is something undesirable — like technical debt or unresolved bugs.

**Second, a stock is the system's memory.** It records the accumulation of all past flows. Today's trust level between a team and its users is the integral of every reliability incident, every delivered promise, every transparent communication, and every broken commitment that has occurred since the relationship began. The current codebase health is the integral of every careful design decision and every rushed shortcut going back to the first line of code. The current headcount is the integral of every hire and every departure in the company's history.

This makes stocks inertial. They do not forget. A company that built a reputation for quality over fifteen years does not lose it overnight. Conversely, a codebase that accumulated fifteen years of shortcuts does not become clean overnight either. The memory in the stock persists until flows gradually revise it.

### Error 1 — Confusing Stock with Flow

This error is astonishingly common in practice.

A team is evaluating their financial situation. Someone says "we're burning $200,000 a month." That is a flow — the outflow rate of cash. Another person says "we have $600,000 in the bank." That is a stock — the current level. These two facts together give you the runway: at current burn with no new inflow, the stock runs to zero in three months.

But plans often treat the two as interchangeable. "We need to raise $2 million" — is that a stock target (a new level of cash in the bank) or a statement about future flows (we need enough inflow to sustain a certain outflow for two years)? Getting that wrong leads to plans that achieve the number but miss the constraint.

Another version: weight is a stock. Calories consumed per day and calories burned per day are flows. People routinely plan diets by stating a stock target ("I want to weigh 175 pounds") without specifying the flow change that will produce it. Worse, they sometimes treat the stock target as if it were itself a lever — "I want to be 175 pounds" is not a plan; "I will reduce my daily caloric intake by 500 calories" is the beginning of a plan, because it names a flow change.

**The tell in language:** stocks are nouns with units of things (dollars, people, tickets). Flows are rates with units of things per time (dollars/month, people/quarter, tickets/week). When someone states a goal in stock-units, ask what flow change they intend. When someone proposes an action in flow-units, ask how long it will take to move the stock to the desired level.

### Error 2 — The Bathtub Intuition Failure

Suppose your bathtub is filling and you want the level to drop. You reduce the faucet flow. The level does not drop. It keeps rising — just more slowly. The level will not drop until the outflow exceeds the inflow.

This is not confusing in a bathtub. It is confusing everywhere else, constantly.

**The backlog scenario:** A team has 400 open tickets. The inflow is 60 per week; the outflow is 40 per week. The manager decides to reduce incoming requests by asking stakeholders to batch their submissions — inflow drops to 45 per week. The manager, having "addressed" the backlog problem, is puzzled when two months later there are still more than 400 tickets. Of course there are. Inflow is still above outflow. The level is still rising, just more slowly. To actually reduce the stock, outflow must exceed inflow.

**The spending scenario:** A company is losing money — outflow of cash exceeds inflow. They cut costs, reducing the outflow rate. The bank balance continues to fall — just more slowly. Cutting costs, unless it brings outflow below inflow, does not reverse the trend; it only slows it. A company can cut costs dramatically and still run out of money, because the stock continues to drain as long as outflow remains above inflow.

**The hiring scenario:** A team is underwater. They hire two people. The new hires take months to become productive — but even if they were immediately productive, adding two people to a team of twenty increases the resolution rate by perhaps ten percent. If the arrival rate of work is growing faster than ten percent, the stock of work continues to accumulate. Hiring does not feel like it helps because the stock keeps growing. The response is to hire more, which increases costs, which creates budget pressure, which often ends in a reduction that undoes the capacity gain.

The underlying error is treating "I changed a flow" as equivalent to "I changed the stock." The stock responds to the flow change — but only gradually, and only in the direction of change only after the flows cross over. Until outflow exceeds inflow, the stock continues to grow. This insight foreshadows the topic of delays (rung 5): there is always a gap between when you change a flow and when the stock reaches the level you want, and that gap is a structural feature of how stocks work, not a failure of execution.

### Asymmetry of Fast-In / Slow-Out

Some stocks have a notable asymmetry: they fill quickly but drain slowly. This is one of the most important structural features to notice early.

**Trust** is the canonical example. Building trust between an engineering team and its users requires months or years of consistent delivery, responsive communication, and transparent handling of failures. A single major outage, a coverup, or a surprise deprecation can slash that trust level in a day. The inflow rate (trust-building behavior) is slow. The outflow rate (trust-destroying events) can be sudden and large. The net result: the stock is hard to build and easy to drain. Organizations that fail to understand this are perpetually baffled that a "minor" incident triggered a "disproportionate" loss of user confidence. It was not disproportionate — it was the fast-out behavior of a slow-to-fill stock.

**Technical debt** has a similar structure. A single sprint of cutting corners — skipping tests, duplicating logic, hardcoding values — can add months of future cleanup to the stock. Paying it down requires dedicated refactoring time where no new features ship, which is politically costly, so it often gets deferred, and the outflow is chronically lower than the inflow.

**Reputation** follows the same pattern. Brands that took decades to build can lose significant value in a short news cycle.

When you identify a stock with slow-out / fast-in asymmetry, the operational implication is: protect the stock. The cost of depletion is far higher than the cost of maintaining the inflow, because restoration requires a long slow climb from a low level. Letting trust, reputation, or morale drain to zero is not a recoverable position in the near term.

Conversely, stocks with fast-in / slow-out asymmetry can be dangerous in the other direction. Technical debt accrues quickly and depletes slowly. The stock can fill to a level that makes the system fragile before anyone has reacted.

### Why People Still Get This Wrong

The bathtub model is not complicated. So why does the error persist?

Part of the answer is that in everyday language, we conflate levels and rates all the time without consequence. "We're doing well" could refer to either a stock (our situation is good right now) or a flow (things are improving). The sloppiness rarely causes problems in casual conversation.

But in planning and diagnosis, the sloppiness is costly. When someone says "revenue is up," do they mean the stock of cumulative revenue is up (year-to-date total is higher than last year's same period)? Or do they mean the flow rate is up (we are currently earning more per month than we were three months ago)? Both are good news, but they have entirely different implications for what you should do next.

The deeper issue is that stocks are more emotionally salient than flows. When you walk into a messy kitchen, you see the mess — the stock of dirty dishes. You do not directly perceive the rate at which dishes are accumulating. But the practical question is always about the flows: how fast are dishes arriving, how fast are they being washed, and which is currently larger?

---

## The Workflow (Copy This)

Use this five-step sequence whenever you encounter an accumulation — a number that grows or shrinks over time — that you want to understand or change.

**Step 1: Name the accumulation.**
State it as a noun: "open support tickets," "cash on hand," "months of accumulated technical debt," "users active in the last 30 days," "employee headcount," "customer trust." Keep it concrete. Resist the urge to name it as a goal ("fewer tickets") — that is a target, not a stock.

**Step 2: Classify it as a stock.**
Ask: could I photograph this right now and read a number? If yes, it is a stock. Confirm the units — tickets, dollars, people — not tickets/week or dollars/month (those are flows). If you cannot state the units without a "per time" denominator, you have named a flow, not a stock. Back up and restate.

**Step 3: List each inflow and outflow as a rate.**
Inflows: what adds to this stock? Name each one. New ticket submissions. Revenue. New hires. User signups. Give each a rate unit: tickets/week, dollars/month, people/quarter, signups/day.
Outflows: what removes from this stock? Resolved tickets. Expenses. Employee departures. User churn. Give each a rate unit.
Check your list: have you named any flows in stock-units (i.e., without a per-time denominator)? If so, convert or reconsider.
Check for missing flows: is there anything that increases or decreases this stock that is not yet on your list? A common miss is the "natural" outflow — debt that never gets refactored because there is no active process, tickets that expire or get abandoned, users who passively stop engaging without formally churning.

**Step 4: Ask which flow is currently larger.**
You do not need precise measurements. Estimate. Is the weekly inflow above or below the weekly outflow? Is this stock currently growing, shrinking, or roughly stable? If you genuinely do not know, that ignorance is important — it means you cannot predict the behavior of the stock, and you need data before you can intervene intelligently.

**Step 5: Predict the direction of change.**
Write one sentence in plain English: "Because ticket arrivals (55/week) currently exceed resolutions (40/week), the backlog will continue to grow until we either increase resolution rate or reduce arrival rate." This sentence is a prediction, which means it is falsifiable. Check it against what actually happens. If the stock moves the wrong direction, you have a missing flow, a mismeasured rate, or a feedback loop you have not yet identified.

---

## Produce the Artifact

Complete the following bathtub worksheet for one accumulation you actually care about. Fill in every field.

```
╔══════════════════════════════════════════════════════════════════╗
║  BATHTUB WORKSHEET                                               ║
╠══════════════════════════════════════════════════════════════════╣
║  STOCK                                                           ║
║  Name:  ___________________________________________________      ║
║  Units (no "per time"): ___________________________________      ║
║  Current estimated level: _________________________________      ║
╠════════════════════════╦═════════════════════════════════════════╣
║  INFLOWS               ║  OUTFLOWS                               ║
║  (what adds to stock)  ║  (what removes from stock)              ║
║                        ║                                         ║
║  1. __________________ ║  1. ____________________________        ║
║     rate: ___/______   ║     rate: ___/______                    ║
║                        ║                                         ║
║  2. __________________ ║  2. ____________________________        ║
║     rate: ___/______   ║     rate: ___/______                    ║
║                        ║                                         ║
║  3. __________________ ║  3. ____________________________        ║
║     rate: ___/______   ║     rate: ___/______                    ║
╠════════════════════════╩═════════════════════════════════════════╣
║  WHICH FLOW IS CURRENTLY LARGER?                                 ║
║  □ Inflows > Outflows  (stock is currently GROWING)             ║
║  □ Outflows > Inflows  (stock is currently SHRINKING)           ║
║  □ Roughly equal       (stock is currently STABLE)              ║
╠══════════════════════════════════════════════════════════════════╣
║  ONE-SENTENCE PREDICTION:                                        ║
║  "Because [which flow] currently exceeds [which flow],          ║
║   the [stock name] will [grow/shrink] until [what changes]."    ║
║                                                                  ║
║  ____________________________________________________________    ║
║  ____________________________________________________________    ║
╠══════════════════════════════════════════════════════════════════╣
║  ASYMMETRY CHECK:                                                ║
║  Is this a fast-in / slow-out or slow-in / fast-out stock?      ║
║  What are the implications for how carefully I protect it?       ║
║                                                                  ║
║  ____________________________________________________________    ║
╚══════════════════════════════════════════════════════════════════╝
```

**Worked example — engineering ticket backlog:**

```
╔══════════════════════════════════════════════════════════════════╗
║  BATHTUB WORKSHEET                                               ║
╠══════════════════════════════════════════════════════════════════╣
║  STOCK                                                           ║
║  Name:  Open engineering tickets                                 ║
║  Units: tickets (not tickets/week)                               ║
║  Current estimated level: 340 tickets                            ║
╠════════════════════════╦═════════════════════════════════════════╣
║  INFLOWS               ║  OUTFLOWS                               ║
║  (what adds to stock)  ║  (what removes from stock)              ║
║                        ║                                         ║
║  1. Stakeholder reqs   ║  1. Resolved and closed                 ║
║     rate: ~55/week     ║     rate: ~40/week                      ║
║                        ║                                         ║
║  2. Bug reports        ║  2. Expired/won't-fix                   ║
║     rate: ~10/week     ║     rate: ~5/week                       ║
║                        ║                                         ║
║  3. (none currently)   ║  3. (none currently)                    ║
╠════════════════════════╩═════════════════════════════════════════╣
║  WHICH FLOW IS CURRENTLY LARGER?                                 ║
║  ✓ Inflows > Outflows  (65/week in vs. 45/week out)             ║
╠══════════════════════════════════════════════════════════════════╣
║  ONE-SENTENCE PREDICTION:                                        ║
║  "Because ticket arrivals (65/week) currently exceed             ║
║   resolutions (45/week), the backlog will continue to grow      ║
║   by ~20 tickets/week until we increase resolution capacity     ║
║   or reduce the volume of new requests."                        ║
╠══════════════════════════════════════════════════════════════════╣
║  ASYMMETRY CHECK:                                                ║
║  Roughly symmetric — new tickets arrive at a similar rate       ║
║  to closures; no strong fast-in/slow-out pattern. Main risk     ║
║  is inflow accelerating (product planning cycle) without        ║
║  matching outflow increase.                                     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Pitfalls

**Pitfall 1: Labeling a rate as a stock (or vice versa)**
The tell: you state the "stock" with units that include a time denominator — "our revenue is $400,000 per month," "we're hiring at 3 per quarter." Per-time units are flows. Alternatively, you state the "flow" with no time denominator — "we added 200 users" with no timeframe attached.
Fix: Audit units rigorously. Every stock should be statable as a number of things at a moment in time. Every flow should be statable as a number of things per unit of time. If the units do not fit, reclassify.

**Pitfall 2: Forgetting a flow (usually the outflow)**
The tell: your model has one or two inflows and no outflow, or vice versa. Engineers map "new technical debt added per sprint" but never map "debt removed per sprint." Product managers map "user signups per day" but do not map "churn per month." The model predicts the stock only grows, which rarely survives contact with reality.
Fix: For every stock, explicitly ask "what removes from this?" and "what adds to this?" List at least one answer for each side. A stock with no outflow is a warning sign — it is either accurate (the stock can only grow, which is worth knowing) or incomplete.

**Pitfall 3: Expecting the level to respond instantly to a flow change**
The tell: you change a flow — reduce hiring, cut spending, add engineers to the team — and then check the stock a week later and are disappointed. You conclude the intervention "didn't work" and try something more drastic.
Fix: Remember that the stock responds to the accumulated difference between inflow and outflow. It takes time. If you added 10% capacity to your resolution flow, the stock will shrink — but slowly. The timeline is (current stock level) / (net outflow rate). Build in a realistic observation window before concluding the intervention failed. (This is the beginning of the story about delays, which rung 5 picks up in full.)

**Pitfall 4: Ignoring a stock with no natural drain**
The tell: you map a stock but its only outflow is "manual cleanup" or "dedicated effort" — there is no automatic, passive drain. The stock only shrinks when someone actively works on it.
Fix: Recognize this as a high-accumulation-risk structure. Without a persistent outflow, any positive inflow (even a small one) will cause the stock to grow without bound over time. This describes technical debt, legacy code, old documentation, and many organizational process debts. For these stocks, the question is not "will it grow?" but "how fast are we willing to let it grow, and when will we build in a dedicated outflow?"

**Pitfall 5: Conflating the goal with the lever**
The tell: someone says "we need to reduce the backlog" and this is treated as an action item. It names a target for the stock, not a change to a flow.
Fix: Every time a stock-level goal is named, translate it into the flow changes required to achieve it. "Reduce the backlog" becomes "increase resolution rate by X tickets per week, or reduce arrival rate by Y tickets per week, or both." The goal only becomes actionable when stated as a flow change.

**Pitfall 6: Missing asymmetric fast-in / slow-out stocks until it's too late**
The tell: a team has been running on goodwill, past reputation, or accumulated team morale for months without actively refilling the stock. Then a single incident triggers a disproportionate collapse, and the team is blindsided.
Fix: Identify which stocks in your system are slow-to-fill and fast-to-drain. For each one, ask: is the inflow currently active? What is the minimum maintenance inflow required to prevent slow depletion? Treat these stocks as requiring active investment, not passive maintenance.

---

## Terms Used

- **Stock**: An accumulation that can be measured at a single point in time; has units of things (not things per time). The level in the bathtub.

- **Flow**: A rate that adds to or removes from a stock over an interval of time; has units of things per time. Inflows add; outflows remove.

- **Inflow**: A flow that increases a stock — the faucet.

- **Outflow**: A flow that decreases a stock — the drain.

- **Accumulation**: The process by which a stock builds up over time as inflows exceed outflows; also the noun for the result — the pile-up.

- **Rate**: A quantity measured per unit of time (tickets/week, dollars/month). Synonymous with flow in this context.

- **Level**: A synonym for the current value of a stock at an instant in time. "Level" emphasizes the snapshot character of a stock measurement.

- **Buffer**: A stock positioned between an inflow source and an outflow destination, allowing the two rates to be unequal in the short term without causing immediate disruption. Inventory is the canonical buffer; cash is another.

- **Bathtub model**: The standard teaching analogy for stocks and flows: water level = stock, faucet = inflow, drain = outflow. The level changes only through the net of inflow minus outflow.

---

## Going Deeper

**Read:**
The canonical treatment of stocks and flows in accessible book form is Donella Meadows' *Thinking in Systems* (Chelsea Green). The first two chapters establish stocks and flows as the vocabulary of all system dynamics. Read the bathtub sections until the units — always units — feel automatic.

**Practice: draw three bathtubs**
Pick three accumulations from domains you work in. For each, complete the bathtub worksheet: name the stock with proper units, list every inflow and outflow with rate units, estimate which flow is currently larger, and write a one-sentence prediction. Then come back in four weeks and check whether the stock moved in the predicted direction. If it did not, the failure usually reveals a missing flow or a feedback loop you have not yet mapped.

Good candidate stocks:
- Your team's bug count
- Personal savings or a project budget
- A relationship's level of trust (harder to quantify, but the structure is real)
- Monthly active users for a product you own
- The unread count in a communication channel your team uses

**Notice stocks in conversations:**
For one week, when you are in meetings or reading strategy documents, listen for stock-and-flow confusion. Every time someone says "we need to reduce X" (where X is a stock), ask yourself: which flow change are they actually proposing? Every time someone says "we increased Y by Z" (where Z has no time unit), ask whether they are describing a stock level or a flow rate. The goal is to make the distinction automatic.

**Bridge to rung 3 — Reinforcing Loops:**
So far the bathtub has been simple: flows fill or drain the stock, and the flows themselves sit outside the system, just running at whatever rate they run. But in real systems, the stock feeds back into the flows. The level of cash in the bank affects how fast you can hire (inflow to headcount). The level of trust users have affects how quickly they adopt new features (another inflow). The stock does not just passively sit there — it influences the rates that fill and drain it.

When a higher stock drives a higher inflow, which builds the stock higher, which drives an even higher inflow — you have a reinforcing loop. This is the engine of exponential growth and the engine of collapse. It is also where simple bathtubs become genuinely surprising systems. That is rung 3.
