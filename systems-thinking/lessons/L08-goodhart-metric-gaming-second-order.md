# Lesson 8 — Goodhart, Metric Gaming & Second-Order Consequences: "And Then What?"

> **The system always responds**: Every metric, incentive, and rule you install is a signal the system will optimize against — usually in ways you did not intend and sometimes in ways that make the original problem worse.

**Tier:** Advanced  ·  **Lesson handle:** An "and then what?" forecast table: one metric or incentive traced through its intended first effect, the second-order gaming or killed behavior, the third-order ripple, and one defensive design change that makes the gaming visible.

---

## Intuition

Picture a customer-support team. Leadership is watching the ticket queue balloon and decides to act: from now on, agents earn a weekly bonus for the number of tickets they close. The reasoning is tight and sensible. Closing tickets is what we want. Rewarding closing tickets will produce more of it. Problem solved.

Watch what happens next, one ripple at a time.

**First order — the intended effect:** Ticket closures rise immediately. The dashboard looks great. Leadership feels validated.

**Second order — the adaptation:** Agents are rational people inside a system that now rewards closures. The fastest path to a closure is not always resolving the customer's actual problem — it is marking the ticket closed. So agents start closing tickets that are technically addressed but practically unresolved: "I sent you a link to the FAQ." Customers, still stuck, write back. Re-opened tickets begin to climb. A new metric — time-to-reopen — would show the rot, but no one is tracking it. The dashboard still looks fine because the dashboard only measures what it was designed to measure.

**Third order — the trust erosion:** Customers who have been closed-without-resolution and bounced back into the queue once, twice, three times learn something about this support channel: it is a runaround. Call volume drops not because problems are being solved but because customers stop believing the channel is worth their time. They go to social media or they churn quietly. The metric that kicked this off — closure rate — is now healthier than ever. The business is sicker than ever.

This is not a story about bad people. Every agent who closed a premature ticket was responding sensibly to the incentive in front of them. The manager who designed the bonus had a legitimate problem and reached for a plausible tool. The damage is a property of the structure, not the intentions. The system responded, as systems always do, and the response traveled two full hops beyond where anyone was looking.

This lesson is about learning to look further.

---

## What's Actually Happening

### Second-order consequences: the ripples after the obvious one

When you change something in a system — install a metric, flip an incentive, add a rule — you set off a causal chain. The first link in that chain is the intended effect: the thing you were trying to produce. Almost everyone thinks clearly about the first link. Very few people think about the second.

A **second-order consequence** is what happens as a direct result of the first-order effect. A **third-order consequence** is what happens as a result of the second-order effect. The chain does not stop there, but first-through-third already covers most of the catastrophic surprises in organizational life.

The reason the second order is so reliably missed is cognitive, not informational. When we design an intervention, we are picturing a world in which the system is passive — a billiard table where we strike the ball and it rolls to the pocket we aimed at. But systems are not passive. They contain people who adapt, feedback loops that amplify or dampen, delays that hide the consequences until they are large, and stocks of trust, reputation, and morale that accumulate or drain invisibly while the visible dashboard numbers look healthy.

The habit that corrects this is simple and teachable: after stating the intended first effect of any proposed change, ask **"and then what?"** — and follow the chain for at least two more hops before you decide the analysis is complete.

This is not pessimism. Most changes do produce their intended first effect. The question is what rides along with it.

### Goodhart's Law: why the proxy decouples the moment you incentivize it

Economist Charles Goodhart observed a regularity in macroeconomic policy that has since been recognized everywhere: **when a measure becomes a target, it ceases to be a good measure.**

To understand why, you need to understand what a measure is doing before it becomes a target.

A well-chosen measure is a **proxy** — it correlates with something you care about and cannot easily measure directly. Test scores correlate with learning. Lines of code written per week correlates (loosely) with engineering activity. Closed tickets correlates with support effectiveness. Call-handling time correlates with throughput. Arrest counts correlate with crime reduction activity. Test-coverage percentage correlates with how thoroughly a codebase has been exercised.

The proxy works as a proxy because, in the background, no one is specifically optimizing it. People are trying to do the underlying thing — learn, write useful software, resolve customer problems, conduct good policing — and the proxy tracks their success at it, imperfectly but usefully.

The instant you make the proxy a high-stakes target, you change the game. Now people are incentivized to produce the proxy directly, whether or not it coincides with the underlying thing. Because the proxy is always easier to optimize than the underlying thing — that is why it was a proxy, after all — rational actors will find the path to the number. The correlation that made the proxy useful collapses.

Consider each of these qualitatively:

**Lines of code.** Before it becomes a target, more lines of code does loosely track more engineering work. Once it becomes a target, the rational response is verbose code, dead code, copied blocks, and the systematic elimination of terse but correct solutions. The codebase grows. Output does not.

**Story points.** Before they become a target, story points are a rough planning signal. Once velocity becomes the thing management watches, teams inflate estimates, break work into smaller chunks than the problem warrants, and carry incomplete features across sprint boundaries to hit the number. The velocity line on the chart rises. Delivered capability does not.

**Call-handling time.** The faster you get customers off the phone, the more calls you can take — a sensible throughput logic. When average handle time becomes the target, agents learn to transfer calls rather than resolve them, to ask for call-backs, to declare resolution before the customer agrees. Handle time drops. Unresolved problems spike. The metric is healthy. The service is not.

**Test-coverage percentage.** High coverage correlates with a well-tested codebase — when no one is optimizing the coverage number. The moment coverage becomes a gate or a target, the obvious move is to write tests that execute code paths without asserting anything meaningful. Coverage climbs to ninety-something percent. Confidence that the code is correct does not move at all.

**Response-time SLAs.** Responding within four hours is a reasonable service standard. Once it becomes a contractual obligation, the system learns to send a holding reply — "Thanks, we received your request" — within four hours and then take days to actually help. SLA compliance is perfect. Customer experience is unchanged.

**Exam scores.** Scores on standardized tests are proxies for learning. Optimize schools around test scores and you get intensive drilling on tested formats, strategic de-emphasis of untested subjects, and in some cases outright manipulation of results. Scores rise. The knowledge and capability the test was designed to measure may not.

**Arrest counts.** Arrest activity is a proxy for effective policing of crime. Optimize around arrest counts and you get incentives to make arrests that are easy rather than arrests that address serious harm — high-volume low-consequence stops, over-policing of minor visible infractions, and pressure that discourages reporting crimes that would require investigative effort to close.

The pattern is identical in every case. The proxy was legitimate. The correlation was real. The incentive broke the correlation because the proxy was always easier to hit than the underlying thing. Goodhart's Law is not a criticism of metrics. It is a structural description of what happens when you turn a signal into a target.

### Surrogation: the deeper cognitive trap

Goodhart names the mechanism in the system. Surrogation names the mechanism in the mind.

**Surrogation** is the cognitive slip of no longer distinguishing the proxy from the thing it represents — of managing the dashboard as if it were the business, optimizing the coverage number as if it were actual confidence, watching the response-time SLA as if it were customer satisfaction.

Surrogation happens because measures are vivid and present — you can see them, track them, put them in a slide — while the underlying things they represent are often diffuse, slow-moving, or impossible to directly observe. The coverage number is right there on the CI dashboard. Whether the team actually understands what the code does is distributed across dozens of people's heads and takes weeks of usage data to observe. The mind naturally gravitates toward the vivid and present.

The tell for surrogation is the sentence "we improved our test coverage" said in the same tone as "we improved our actual test quality," or "our SLA compliance is up" said in the same tone as "our customers are happier." The speaker has lost the distinction between the proxy and the goal. They are not lying. They have genuinely begun to think the measure is the thing.

This is distinct from Goodhart in the following way: Goodhart can happen even when everyone knows the difference. Rational actors can knowingly optimize a proxy they understand is a proxy, because the proxy is what they are rewarded for. Surrogation happens when the actor genuinely forgets the distinction. Both are destructive. They often co-occur. Goodhart corrupts the behavior; surrogation corrupts the mental model.

The corrective for surrogation is to keep the original goal statement alive alongside every metric. Not "we track coverage" but "we track coverage as a proxy for whether we can change this code safely — and we verify periodically that those two things are still correlated."

### The cobra effect: when the incentive worsens the problem

The cobra effect is a special case, and it is worth naming separately because it has a recognizable signature that shows up repeatedly.

The name comes from an apocryphal story about colonial-era India: a government concerned about the density of venomous cobras offered a bounty for every dead cobra brought in. At first, people hunted wild cobras and the population fell. Then someone realized it was more efficient to breed cobras, kill them, and collect the bounty. When the government discovered this and cancelled the program, the breeders released their now-worthless snakes. The cobra population ended up larger than before the incentive.

The structure: you have a problem. You install an incentive designed to reward solving it. The incentive is gamed in a way that worsens the original problem.

You can find this structure everywhere:

A company wants to **reduce reported safety incidents**, so managers are evaluated on keeping their incident count low. Incidents fall in the reporting. They do not fall in reality. Near-misses go unreported because reporting them creates a record that hurts the manager's number. The underlying safety of the workplace deteriorates because the feedback that would have caught problems has been suppressed.

A platform wants to **reduce bug counts** and installs a bug-bounty program that rewards engineers for finding and fixing bugs. The incentive creates a subtle pull toward introducing subtle bugs in order to find and fix them and collect the reward. The bug count may fall on paper while the underlying codebase becomes less sound.

A government wants to **reduce a specific crime statistic**, so it instructs police to prioritize that stat. Officers learn that re-classifying a crime into a category not being measured clears the number without requiring more work. The measured crime falls. The underlying harm does not.

The signature of the cobra effect is: **the problem metric improves while the underlying problem worsens or stays the same, because the system found a path to the metric that bypasses solving the problem.** It is Goodhart's Law in its most pernicious form, because the gaming actively damages the thing the metric was supposed to protect.

The cobra effect is especially common when the metric measures reporting rather than underlying incidence. Any time you incentivize not-reporting, you will see this signature.

### The pre-mortem stance: treating proposals as systems under pressure

A pre-mortem is a technique from project management: before a project launches, you imagine it has already failed and ask what went wrong. The same structure applies to metrics and incentives.

Before installing any measure as a target, treat it as a system under pressure and ask:

1. **How will this be gamed?** Who will be incentivized to optimize the proxy, and what is the easiest path to the number that does not involve achieving the underlying goal?

2. **What currently-healthy behavior will this kill?** Every incentive directs attention and energy somewhere. What currently gets done naturally, without an incentive, that will be crowded out or penalized once this measure dominates? In the support ticket example, the currently-healthy behavior was spending time on hard tickets that genuinely needed it.

3. **What does the cobra-effect version look like here?** Is there a path by which gaming this metric worsens the original problem?

4. **Who will surrogation affect first?** Whose job will shift from doing the thing to hitting the number, and when does that shift happen?

This is not a reason to avoid metrics. It is a reason to be humble about them and to build in the visibility you will need to detect the gaming before it becomes entrenched.

### Designing measures defensively

Once you understand Goodhart, the natural response is to design around it rather than abandon measurement altogether. Several principles help.

**Pair metrics so gaming one shows up in another.** This is the most practical tool in the kit. If you measure ticket closures, also measure reopen rate. If you measure velocity, also measure escaped defects. If you measure test coverage, also watch production incident rates. The game becomes harder to play invisibly when moving one number in the wrong direction shows up in another number that someone is also watching. No single metric can be gamed without cost to its pair. In a monitoring config, the pairing is just a second field next to the first:

```json
{
  "primary_metric": {
    "name": "tickets_closed_per_week",
    "attached_to": "weekly_bonus"
  },
  "paired_guardrail": {
    "name": "reopen_rate_7d",
    "alert_threshold": 0.15
  }
}
```

**Watch the behavior alongside the number.** Metrics are summaries. Summaries lose information. Keep some window into the underlying behavior — periodic sampling of actual support calls, occasional code review that looks at test quality not just coverage, periodic customer interviews alongside NPS scores. The number will mislead you before the behavior does, because the number is being optimized.

**Keep judgment in the loop.** High-stakes decisions should never be entirely handed to an algorithm or a single metric. The metric surfaces candidates for judgment; it does not replace judgment. This is not inefficiency — it is the necessary maintenance of the connection between the proxy and the thing it represents.

**Assume adaptation.** The moment a measure becomes visible and consequential, assume that the system will begin to find paths to it. Design as if the gaming has already started. Ask: what does the system look like after one full year of intense optimization toward this metric? Is that still a system I want?

**Prefer many weak signals over one strong target.** A balanced scorecard of moderately-weighted measures is harder to game than a single dominant KPI, because gaming any one of them only helps modestly. This comes with its own costs — complexity, diffuse accountability — but the tradeoff is worth it in high-stakes contexts.

**Measure at the outcome level, not just the activity level.** Activity metrics (calls made, tickets closed, lines committed) are closer to the proxy end of the spectrum. Outcome metrics (customer retention, reliable deployments, bug-free releases) are closer to the underlying goal. Outcome metrics are harder to fake because they require the underlying reality to actually change. They are also harder to move quickly, which is why organizations often default to activity metrics — but that default is exactly the trap.

### The connection to local optimization

Goodhart's Law is the engine behind most of what rung 7 called local optimization. When a team or individual is measured on a narrow metric, they optimize that metric — which is rational behavior inside their local system. The team that hits its velocity target is not doing anything wrong from where it stands. The problem is that the local metric they are optimizing does not align with what the global system needs, and the gap between those two things is where the damage accumulates.

This is why rung 7's answer (end-to-end measures, shared goals) is necessary but not sufficient. End-to-end measures still become targets. They still get gamed, just at a higher level. The complement is the pre-mortem stance — designing measures from the beginning with the assumption that they will be gamed, and building in the visibility to catch it.

### The spectrum: measurement is not the enemy

It is important not to walk away from this lesson with a reflexive anti-metric stance. Un-targeted measures — numbers you watch without making them high-stakes goals — remain genuinely useful. They surface patterns, catch anomalies, and support intuition. The danger is calibrated to the stakes of the target. A metric no one's compensation depends on is much harder to game; the incentive to do so is low. A metric that determines bonuses, promotions, or organizational survival will be gamed by rational actors in proportion to those stakes.

The skill being built here is calibration: understanding how hard you are incentivizing any given measure, and designing the surveillance and pairing structure proportionally. Light metrics need light defenses. High-stakes single targets need strong paired guardrails and behavioral watching.

The corollary: if you find yourself unable to pair a metric, or unable to build in any behavioral watching, that is a signal to reduce the stakes attached to that metric, not to add more pressure.

---

## The Workflow (copy this)

Use this five-step sequence any time you are evaluating a proposed metric, incentive, rule, or target:

**Step 1 — State the metric and its intended first effect.**
Write it plainly: "We will measure X. We expect that targeting X will produce Y." Be specific. "We will bonus agents per closed ticket. We expect closure volume to rise and queue depth to fall."

**Step 2 — Ask "and then what?" for the second order.**
Who is incentivized to optimize this metric? What is the easiest path to the number that does not require achieving the underlying goal? What currently-healthy behavior will this crowd out or penalize? Write one to three second-order consequences.

**Step 3 — Ask "and then what?" again for the third order.**
What follows from the second-order consequences? What stocks — trust, morale, quality, reputation — are accumulating or draining as a result? What will the system look like after a year of this incentive running hard? Write one to three third-order consequences.

**Step 4 — Name the gaming path, the killed behavior, and check for cobra and surrogation signatures.**
Gaming path: the rational shortcut to the proxy that bypasses the goal. Killed behavior: the healthy activity that was happening naturally and will be de-prioritized. Cobra check: is there any path by which gaming this metric worsens the original problem? Surrogation check: who will begin to treat this number as if it were the underlying goal, and when?

**Step 5 — Add a defensive design.**
Choose at least one: a paired metric that makes the gaming visible, a behavioral watch (periodic sampling of actual activity), a judgment checkpoint that keeps humans in the loop, or a stake reduction (lower the consequence attached to this single metric).

Write the result as a forecast table (see artifact below). If you cannot complete step 5 — if you cannot find a plausible defensive design — that is a signal the metric should not be a high-stakes target at all.

---

## Produce the Artifact

The "and then what?" forecast table. Fill one row per metric or incentive you are evaluating.

```
## "And Then What?" Forecast Table

Metric / Incentive: [state it plainly]
Proxy for: [the underlying goal this is supposed to track]

| Column               | Content                                                   |
|----------------------|-----------------------------------------------------------|
| Intended first effect | [the outcome you expect from targeting this metric]      |
| Order-2: gaming /     | [the rational shortcut to the proxy that avoids the goal; |
| killed behavior       | AND/OR the healthy behavior this will crowd out]          |
| Order-3 ripple        | [what follows from the order-2 consequence; which         |
|                       | stocks drain or accumulate; what the system looks like    |
|                       | after one year of this running hard]                      |
| Cobra check           | [yes/no + description: does gaming this metric worsen     |
|                       | the original problem?]                                    |
| Surrogation risk      | [who is most likely to conflate the proxy with the goal,  |
|                       | and when does that shift happen?]                         |
| Defensive design      | [paired metric / behavioral watch / judgment checkpoint / |
|                       | stake reduction — choose at least one and be specific]    |
```

**Example completed table — support ticket closure bonus:**

```
Metric / Incentive: Weekly bonus proportional to tickets closed per agent
Proxy for: Effective resolution of customer problems

| Column                | Content                                                        |
|-----------------------|----------------------------------------------------------------|
| Intended first effect | Closure volume rises; queue depth falls                        |
| Order-2: gaming /     | Agents close prematurely to hit the number; complex tickets    |
| killed behavior       | get less time; re-open rate climbs; hard problems are avoided  |
| Order-3 ripple        | Customers who are bounced back lose trust in the channel;      |
|                       | contact volume drops not from satisfaction but from            |
|                       | abandonment; churn accelerates silently                        |
| Cobra check           | Yes — the incentive to close quickly discourages thorough      |
|                       | resolution, increasing the underlying unresolved-problem rate  |
| Surrogation risk      | Support managers will begin to report closure rate as if it    |
|                       | equals customer success; happens within a quarter of launch    |
| Defensive design      | Pair closure rate with 7-day reopen rate; make reopen rate     |
|                       | visible on the same dashboard; weight both equally in the bonus |
```

Produce this table for any real metric or incentive you work with. The act of completing it is the skill.

---

## Pitfalls

**Pitfall 1: Stopping at the intended first effect.**
The tell: your analysis of a proposed metric reads "if we target X, X will rise" and you consider the analysis complete. You have described only the first link in the chain and ignored everything that follows.
Fix: make "and then what?" a mandatory second step, not optional. The analysis is not done until you have followed the chain at least two hops. If you find nothing significant at the second or third order, note that explicitly — do not simply omit the step.

**Pitfall 2: Assuming people will not adapt.**
The tell: you design a metric with the implicit assumption that everyone will continue to pursue the underlying goal using the same methods they used before, just more energetically. This is the passive billiard-table model of the system.
Fix: treat adaptation as a certainty, not a risk. Ask explicitly: given that this incentive is now present, what is the optimal strategy for a rational actor trying to maximize their personal outcome? That strategy will be played. Design around it.

**Pitfall 3: Surrogation — managing the proxy as if it were the goal.**
The tell: team members say "our coverage is at ninety percent, so we're well-tested" or "our SLA compliance is green, so customers are satisfied" without any acknowledgment that these are proxies. The language of the underlying goal has been replaced by the language of the metric.
Fix: keep the goal statement alive alongside every metric. Periodically ask: "Is this metric still correlated with the underlying goal? When did we last check?"

**Pitfall 4: A single high-stakes target with no paired guardrail.**
The tell: one metric drives the primary evaluation — the one number that matters for bonuses, headcount, or organizational survival — and no other metric is attached to it that would surface gaming.
Fix: every high-stakes single target gets at least one paired metric. The pair should be something that typically moves in the opposite direction when the primary metric is gamed. Closure rate pairs with reopen rate. Velocity pairs with escaped defects. Coverage pairs with production incident rate.

**Pitfall 5: Punishing the reporting of a problem.**
The tell: the metric measures incidence of something bad, and the people responsible for that domain are rewarded for low counts. The cobra effect is almost always the result. Problems stop being reported; they do not stop occurring.
Fix: separate the metric for occurrence from the metric for response quality. Reward good reporting and good response, not low counts. Make it safe — and explicitly valuable — to surface problems early.

**Pitfall 6: Believing "this metric is different."**
The tell: you acknowledge Goodhart's Law in the abstract and then describe a proposed metric while explaining why, in this particular case, it won't be gamed. "Our team has good values." "The metric is too important for people to play games with it." "We've communicated the spirit of the metric, not just the letter."
Fix: the law is structural, not moral. Good values slow gaming but do not prevent it, especially under sufficient pressure. The structural defense — pairing, watching, judgment — is required regardless of team character. Values are not a substitute for design.

---

## Terms Used

- **Second-order consequence** — An effect that arises as a direct result of the first-order (intended) effect of a change, one hop further down the causal chain than the intervention you made. Not the thing you meant to cause; the thing that follows from the thing you meant to cause.

- **Third-order consequence** — An effect that arises from the second-order consequence; two hops from the original intervention. Often where systemic damage to slow-moving stocks (trust, morale, quality) becomes visible.

- **Goodhart's Law** — The principle that when a measure becomes a target, it ceases to be a good measure. The proxy that correlated with the goal while no one optimized it decouples the instant it is incentivized, because people optimize the proxy rather than the underlying thing it represented.

- **Measure vs. target** — A measure is a proxy watched passively for information. A target is a measure that has been made into a goal, typically with stakes (compensation, evaluation, survival) attached. The transition from measure to target is where Goodhart's Law activates.

- **Proxy** — A variable that correlates with something you care about but cannot easily measure directly. All metrics are proxies. The correlation is real before incentivization and fragile under incentivization.

- **Surrogation** — The cognitive slip of treating the proxy as if it were the underlying goal — managing the dashboard as if it were the business, believing the coverage number as if it were actual test quality. Distinct from Goodhart (which can happen knowingly); surrogation involves genuinely losing the distinction in one's mental model.

- **Cobra effect** — The specific failure mode where an incentive designed to reduce a problem worsens it, because the rational path to the metric involves making the underlying problem larger or less visible rather than smaller. Named for the colonial bounty on dead cobras that incentivized cobra breeding.

- **Perverse incentive** — Any incentive that reliably produces behavior contrary to the intent of the person who designed it. The cobra effect is a specific, highly pernicious form; Goodhart gaming is a broader category.

- **Metric gaming** — The rational optimization of a metric's number without achieving the underlying goal the metric was intended to track. The hallmark is that the metric moves in the desired direction while the underlying reality does not.

- **Paired metric** — A second metric paired deliberately with a primary metric such that gaming the primary causes a detectable movement in the paired one. The defensive design tool: it makes gaming visible rather than invisible.

- **Guardrail** — A constraint or secondary measure that limits or detects the most obvious gaming paths for a primary metric. A minimum acceptable score on a paired metric is a guardrail. So is a behavioral watch that samples actual activity rather than summarized numbers.

- **Pre-mortem** — A technique in which you imagine a proposed intervention has already failed and ask what went wrong, applied before the intervention launches rather than after. Used here as a stance toward proposed metrics: imagine the worst-case gaming scenario and design defensively.

- **KPI (Key Performance Indicator)** — A metric designated as primary for evaluating performance. KPIs are especially susceptible to Goodhart's Law because of the high stakes typically attached to them.

---

## Going Deeper

**Read:**
- Charles Goodhart's original papers are accessible but technical. The plainest summary of the concept is Marilyn Strathern's formulation: "When a measure becomes a target, it ceases to be a good measure." Search for discussions of Goodhart's Law in the context of management and economics.
- The "cobra effect" is described in Horst Siebert's work on perverse incentives, and variations appear in Steven Levitt and Stephen Dubner's explorations of incentive structures.
- Surrogation has been studied in accounting and management research; look for work on the distinction between measuring performance and managing performance.

**Practice:**
- Take a metric you work with every week — a velocity tracker, a coverage report, an SLA dashboard, an NPS score — and run the full five-step workflow on it. Complete the forecast table. The exercise will feel abstract until you do it with a real number you actually watch; then it will feel uncomfortably revealing.
- Find one historical example — from your organization's past, from a case study, from public record — where a metric was installed and produced second-order consequences that were not anticipated. Trace the causal chain and identify which defensive design, if installed at the outset, would have surfaced the gaming earliest.
- Share the forecast table for one proposed metric with the person who proposed it. Observe what happens. The most common reactions are defensiveness ("we'd never game it like that") and genuine surprise. Both are informative.

**Bridge to Rung 9:**
Goodhart's Law is a specific case of a general problem: you cannot reliably choose a high-leverage point in a system without a map of the whole system. You installed a metric on ticket closures because closures looked like the right lever — but without a map of the whole support system, you could not see that closures and resolution were weakly coupled, that re-open rate was a stock accumulating in the dark, or that customer trust was the slow-draining reservoir the entire support function rested on.

Rung 9 addresses this directly: how do you build a useful map of a system, and once you have one, how do you rank the available interventions by actual leverage rather than apparent proximity to the problem? The answer turns out to be deeply counterintuitive — the highest-leverage points are almost never where they look like they should be — and the map is what makes them findable. The "and then what?" habit you built in this lesson is the engine you will bring to that map.
