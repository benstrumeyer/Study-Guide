# Choosing Metrics That Drive the Behavior You Want

> **A metric is a slope you've tilted the floor toward**: people roll downhill toward what's rewarded — not because they're bad, but because attention is scarce and directed attention is a gift.

**Tier:** Intermediate  ·  **Lesson handle:** A metric-design pair sheet: two metrics, each with the behavior it should drive, the perverse behavior it could drive, and the guardrail metric chosen to catch the perverse path — plus a written argument for why you'd refuse to fuse them into one team score.

---

## Intuition

Imagine a building where the floors are perfectly level. A marble placed anywhere just sits there, indifferent. Now imagine a building contractor has been quietly tilting each room a few degrees — the conference room slopes toward the coffee machine, the lobby slopes toward the elevator, the open office slopes toward the windows. People don't consciously choose to drift; they just end up where the geometry leads them. After a few weeks, the patterns look like choices. They're not. They're physics.

Metrics work the same way. When you announce that you're tracking a number, you tilt the floor. The team doesn't suddenly become different people — they're still trying to do good work — but their attention lands where the floor is lowest. Improvement, recognition, relief from anxiety: these flow toward the number. The effort that used to go toward things you didn't measure now competes for oxygen with the effort that moves the metric.

This is not cynicism. It's the most useful possible lens on measurement design. The question isn't whether the floor will tilt; it will, the moment you announce you're watching. The question is whether you're tilting it in a direction you actually want people to roll. A badly chosen metric doesn't give you a dishonest team. It gives you a perfectly honest team working diligently toward the wrong end. That's almost harder to fix, because no one is doing anything wrong.

Rung 5 showed you how to name and price technical debt. Rung 6 asks a harder question: now that you have measurements in hand, how do you choose which ones to adopt so that the behavior they incentivize is the behavior you actually want?

---

## What's Actually Happening

### Choosing a metric is choosing a behavior

Every metric selection is two decisions disguised as one. The first decision is obvious: what do we care about? The second is invisible until damage is done: what's the cheapest way to improve this number? Those two paths don't always go to the same place. When they diverge, people under pressure — and all teams are sometimes under pressure — will find the cheap path. This isn't moral failure; it's rational behavior in a tilted room.

So before you adopt any metric, run this thought experiment: imagine a team member who is smart, slightly overloaded, and genuinely wants to look good in the next review cycle. What's the fastest path from their current number to a better one? If that fast path is also the correct path — if the shortcut and the right answer overlap — you have a well-designed metric. If the fast path degrades the underlying goal while improving the number, you have a trap.

A concrete example. Say you decide to track test coverage. The goal you care about is confidence in the codebase — fewer surprises in production. The metric is a proxy for that goal. Now ask: what's the cheapest way to improve coverage? One correct path: write meaningful tests for untested logic. One cheap path: write tests that execute branches without actually asserting anything useful, or write tests for trivially obvious code to run up the percentage. The cheap path can raise coverage from 60% to 80% without a single additional second of protection in production. The metric improved. The goal didn't.

This isn't hypothetical. It happens in every codebase that tracks coverage without also tracking escaped-defect rate or assertion density.

### The design question is about the gradient, not the number

When you're evaluating a candidate metric, the question is not "does this number correlate with quality?" Most metrics do, under honest conditions. The question is: **if this team optimizes this metric, does the optimization path lead to the outcome we want?**

A good metric has what you might call a favorable gradient: the least-effort direction and the most-valuable direction are roughly the same. Lead time for changes is a good metric by this test. If you want to lower lead time, you generally need to do things that also improve delivery health: smaller batches, fewer hand-off steps, reduced integration friction, faster feedback cycles. There isn't a cheap shortcut to genuinely lower lead time that also makes your software worse. (There are tricks — we'll get to them in rung 7 — but they require more effort than actually fixing the system.) The gradient is favorable.

Compare that to raw story-point velocity. If you want to increase velocity, one legitimate path is to improve process efficiency and reduce rework. The cheap path is to inflate estimates. Teams that are measured on velocity routinely drift toward estimation inflation without anyone deciding to cheat. The points-per-sprint number goes up; the actual throughput doesn't. The gradient is unfavorable.

### Balanced pairs: the guardrail pattern

Since even well-chosen metrics have some abuse path, the professional answer isn't to search for the perfect ungameable metric — no such thing exists — but to pair every primary metric with a guardrail that catches the perverse optimization.

The pattern works like this: identify the most plausible way your primary metric gets gamed or optimized at the expense of the goal. Then pick a second metric that degrades when that happens. Publish both. Treat the guardrail as an alarm, not a punishment: it tells you the primary metric has been decoupled from its goal and needs investigation.

Some canonical pairs:

**Lead time / deployment frequency ↔ change failure rate.**
If you optimize throughput by skipping review, skipping tests, or deploying untested code, lead time and frequency go up — and so does change failure rate. The guardrail catches the shortcut. Teams that win on both pairs simultaneously are actually improving delivery health; teams that win on speed while losing on stability have gamed it.

**Test coverage ↔ escaped-defect rate.**
If coverage rises while defects keep escaping, the coverage number has been decoupled from its goal. Either the tests aren't asserting meaningfully, or they're testing the wrong things. The escaped-defect rate is the guardrail that asks: "did all that coverage actually protect production?"

**Throughput / tickets closed ↔ on-call load.**
If a team closes tickets faster by shipping bugs that generate incidents, the on-call load rises. Throughput looks great; the people living with the consequences know it isn't. On-call load is the guardrail.

Note what guardrails are not: they are not penalties. They are not additional targets that must also be hit. They are detectors. If the guardrail is healthy, the primary metric is working. If the guardrail degrades, the conversation shifts from "how do we hit the number?" to "what happened to the relationship between this metric and the goal it's supposed to represent?"

A registered pair is small enough to live right next to wherever the primary metric is published:

```json
{
  "primaryMetric": "deploymentFrequency",
  "guardrailMetric": "changeFailureRate",
  "altitude": "team",
  "gates": false,
  "informs": ["sprint-retro", "quarterly-review"]
}
```

### Altitude: where the metric lives matters as much as what it measures

Even a well-designed metric pair becomes harmful at the wrong altitude. Altitude here means: how directly does the metric tie to a reward or punishment, and for whom?

At the highest altitude — used as input to a thoughtful engineering conversation — almost any metric is useful. Aggregate numbers, trends, anomalies: they surface topics. A tech lead sees that coverage has been falling for three sprints and brings it up in retrospective. That's metrics working.

At a medium altitude — used to track team health and spot systemic problems — metrics still work well if they're measuring the system, not grading the people inside it. A team dashboard that shows DORA bands over time, with the team itself as the audience, is informational. It creates shared awareness without creating anxiety spirals.

At a low altitude — used to evaluate individual performance, trigger bonuses, or decide promotions — most quality metrics collapse. The metric-to-goal correlation that holds at the team level often breaks at the individual level. Individual commit frequency tells you nothing reliable about individual quality; it tells you whether someone is working in small increments or large ones. Individual coverage contribution tells you almost nothing about whether that person's tests are useful. Worse, individual-level metrics create the strongest possible incentive to game, because the stakes are personal and immediate.

The practical rule: almost never reduce a team to a single score, and almost never reduce an individual to a metric. Both collapse the complexity of software work into a number too thin to carry the weight of a judgment.

### Measure the system to learn; don't measure the people to grade

There's a reorientation that distinguishes intermediate practitioners from the advanced, and it's this: the purpose of measurement is to understand the system so you can improve it, not to establish blame or rank contributors.

When you frame a metric as "learning about the system," the design questions change. You ask: does this number reveal something true about how work flows, where friction accumulates, or where quality is leaking? You ask: what decision would I make differently if this number moved? If you can't answer the second question, the metric is probably measuring the easy thing — the thing you can count — rather than the thing you need to understand.

When you frame a metric as "grading the team," the design questions are about fairness, defensibility, and political survival. The conversations shift from "what does this tell us?" to "can we dispute this?" That's a different, worse conversation, and the metric almost always loses fidelity in the process of becoming a verdict.

---

## The Workflow (Copy This)

Follow these eight steps every time you're considering adopting a new metric.

**Step 1: Name the behavior you want.**
Write a sentence — not a metric, a behavior. "We want engineers to ship small, well-tested changes frequently." "We want the codebase to be easier to change over time." If you can't write the behavior sentence, you don't yet know what you're measuring for.

**Step 2: Pick a candidate metric.**
Choose the most direct proxy for that behavior. Remember that directness matters: the closer the measurement is to the actual behavior, the less room there is for the proxy-goal gap to open up. Don't optimize for measurability yet — start with what's true.

**Step 3: Brainstorm the abuse paths.**
Ask: how would a smart, slightly stressed engineer improve this number without actually achieving the behavior? Spend five genuine minutes on this. Write down every path you can find — trivial and non-trivial. If you can't find any, you haven't looked hard enough; every metric has at least one cheap path.

**Step 4: Add the guardrail.**
For the most plausible abuse path, pick a second metric that degrades when that abuse is happening. Confirm the guardrail isn't itself easily gamed via the same abuse (that's a common mistake: the guardrail and the primary are so similar that they get gamed together).

**Step 5: Set the altitude.**
Decide explicitly: is this metric for team retrospectives, for leadership health dashboards, for engineering manager 1:1s, or for something else? Document this. "This metric informs team conversation but does not factor into performance reviews." Put it in writing before you publish the number.

**Step 6: Decide if it gates or only informs.**
A metric that gates — blocks a deploy, fails a pipeline, requires an exception — has the highest possible stakes and therefore the strongest gaming incentive. A metric that only informs surfaces information without blocking work. Most quality metrics should inform, not gate, especially when newly introduced. Gates are appropriate when the failure mode is catastrophic and the metric is mature and trusted.

**Step 7: Publish both metric and guardrail together.**
Never announce a metric without announcing its guardrail in the same breath. If you say "we're going to track coverage" without saying "and we'll watch escaped-defect rate as the check," you've told the room the only slope that matters.

**Step 8: Schedule a proxy-goal correlation check.**
Set a date — three or six months out — to ask: is this metric still correlated with the behavior we named in step 1? Correlation decays. Teams adapt. Sometimes the metric drifts because the system improved and the easy wins are gone. Sometimes it drifts because someone found an abuse path you didn't anticipate. Either way, the check is a scheduled conversation, not an indictment.

---

## Produce the Artifact

The deliverable for this lesson is a **metric-design pair sheet**. Fill one out for each metric you're considering adopting. A complete sheet requires two pairs — primary metric plus guardrail — and a written argument against fusing them into a single team score.

```
METRIC-DESIGN PAIR SHEET
========================

PRIMARY METRIC
--------------
Name:
What it measures:
Behavior it should encourage:
  (Write this as a behavior sentence, not a metric sentence.)

ABUSE PATH ANALYSIS
-------------------
Most plausible cheap path to improve this number without achieving the goal:
Second-most plausible cheap path:
Could a team member under deadline find either of these within a sprint? (yes/no)

GUARDRAIL METRIC
----------------
Name:
What degradation looks like when the primary is being gamed:
Is this guardrail itself gameable via the same abuse path? (if yes, choose a different one)

ALTITUDE DECISION
-----------------
Who sees this metric:
What decisions it informs:
Does it gate anything? (yes/no — if yes, name the gate and justify it)
Does it factor into performance evaluations? (yes/no — policy, not aspiration)

PROXY-GOAL CORRELATION CHECK
-----------------------------
Date of next scheduled review:
Question to ask at that review:
  "Is [primary metric] still tracking [behavior sentence]? What's the evidence?"

AGAINST FUSING INTO A TEAM SCORE
---------------------------------
Why these two metrics cannot be combined into a single number:
  (Hint: address what information would be destroyed in the fusion, and what perverse
   optimization the fused number would enable that neither metric alone would.)
```

Fill this out in full before publishing any new metric to the team. The value is not the sheet itself — it's the thinking the sheet forces, especially the abuse-path section, which most teams skip because it feels adversarial. It isn't. It's the most respectful thing you can do for a team: protect them from a metric that will waste their effort.

---

## Pitfalls

**Pitfall 1: The single team score.**
The tell: someone asks "what's our quality score this quarter?" and a single number is expected as the answer. Fix: recognize that any aggregate score that combines throughput, stability, code health, and process compliance into one number has destroyed the information content of all four. Different dimensions of quality trade off against each other legitimately; collapsing them hides the trade-offs. Instead, show a small dashboard — three to five metrics, each labeled with its purpose — and resist the compression. The discomfort of "it's complicated" is the discomfort of a team being described honestly.

**Pitfall 2: Individual leaderboards.**
The tell: a dashboard ranks engineers by commit frequency, tickets closed, lines changed, coverage contributed, or any other individual metric. Fix: remove it. Not reduce it — remove it. Individual leaderboards convert a system-level signal into a personal competition, and almost every individual engineering metric is too noisy and too context-dependent to support that use. A senior engineer spending a week on architecture documentation, mentoring, or removing a tangled system dependency will rank last on lines changed. An engineer gaming story points will rank first on velocity. The leaderboard isn't measuring what you think it's measuring, and it's creating incentives you don't want.

**Pitfall 3: Measuring the easy thing instead of the right thing.**
The tell: you adopted a metric because the tooling already tracked it, or because it's a round number (lines of code, number of PRs, commit count). Fix: go back to step 1 of the workflow — name the behavior. Then ask whether the easy metric is actually a proxy for that behavior, or whether it just happens to be available. If you can't draw a direct line from the metric to the behavior, you're measuring what's convenient, not what matters. This is how teams end up with dashboards full of numbers that correlate with nothing they actually care about.

**Pitfall 4: Adopting a metric without war-gaming its abuse.**
The tell: the metric was announced to the team on the same day it was chosen. Fix: before publishing any metric, run step 3 of the workflow — ideally with people outside your immediate team who are good at finding loopholes. The fact that you designed the metric in good faith doesn't mean its abuse paths are invisible; it means they're invisible to you. Someone who cares about hitting the number will find paths you didn't consider. Better to find them in design than in a quarterly review where you're trying to explain why the metric improved and the outcome didn't.

**Pitfall 5: Attaching big stakes to a thin metric.**
The tell: a metric that's been in production for less than two quarters, or that covers a narrow slice of work, is being used to make hiring, firing, or promotion decisions. Fix: require that any metric used for consequential decisions pass a maturity test — it must have survived at least one proxy-goal correlation check, it must be understood and accepted as fair by the people it measures, and it must have a known confidence level. A metric that's thin — low coverage of actual behavior, high noise, short track record — cannot carry the weight of a consequential judgment. Attach big stakes only to mature, multi-dimensional signals.

**Pitfall 6: A guardrail that's itself gameable via the same path.**
The tell: you paired "test coverage" with "test count" as the guardrail. Both metrics improve when you write assertion-free tests, so they get gamed together and one provides no check on the other. Fix: choose guardrails that are structurally independent of the primary. Escaped-defect rate works as a guardrail for coverage because it's measured in production, not in the test suite — a completely different measurement context. The guardrail needs to live in a part of the system that the abuse path doesn't touch.

---

## Terms Used

- **Proxy metric**: A measurable quantity that stands in for an outcome you can't measure directly; all metrics are proxies to some degree.

- **Goal versus proxy gap**: The distance between what a metric measures and what you actually care about; this gap is where perverse optimization lives.

- **Incentive**: The force that directs behavior toward improving a measured number; announcing a metric creates an incentive whether you intend to or not.

- **Guardrail metric**: A second metric specifically chosen to detect when the primary metric is being optimized at the expense of the underlying goal.

- **Counter-metric**: A metric that moves in the opposite direction when a primary metric is being gamed; guardrail metrics are a specific form of counter-metric.

- **Metric altitude**: How directly a metric ties to a reward, punishment, or evaluation for a specific person or team; high altitude means high stakes.

- **Team score (anti-pattern)**: A single aggregated number meant to represent overall team quality; harmful because it destroys the information content of its component signals.

- **Individual leaderboard (anti-pattern)**: A ranking of individual engineers by any quality or productivity metric; harmful because individual signals are too noisy and context-dependent to support comparison.

- **Measuring the system**: The practice of using metrics to understand how work flows through a system, rather than to grade the people inside it.

- **Goodhart's law**: The principle that when a measure becomes a target, it ceases to be a good measure; the mechanism by which metrics decouple from their goals under pressure.

- **Stakes (attached to a metric)**: The consequential decisions — compensation, promotion, headcount — that a metric influences; higher stakes create stronger incentives to game.

- **Proxy-goal correlation check**: A scheduled review that asks whether a metric still tracks the behavior it was designed to measure.

- **Block versus inform**: The distinction between a metric that stops work (a gate) and one that surfaces information for a conversation; most quality metrics should inform, not block.

- **Quality gate**: A checkpoint in a pipeline or process where a metric below a threshold stops progress; appropriate only for mature metrics with catastrophic failure modes.

- **Escaped defect**: A defect that reaches production or users; not caught by tests or review.

- **Escaped-defect rate**: The frequency at which defects escape to production; serves as a guardrail for coverage and review quality metrics.

- **On-call load**: The volume and severity of incidents that require engineer response outside normal work; serves as a guardrail for throughput metrics.

- **Test coverage**: The percentage of code executed during the test suite; a useful proxy for test completeness that is easily gamed by assertion-free tests.

- **Assertion-free test**: A test that executes code without making meaningful assertions; raises coverage without providing confidence.

- **Coverage gate**: A pipeline step that blocks a merge or deploy if test coverage falls below a threshold.

- **Velocity**: The quantity of story points completed per sprint; a throughput proxy that degrades when story-point inflation occurs.

- **Story-point inflation**: The gradual drift of story-point estimates upward to satisfy velocity targets; a canonical example of a metric decoupling from its goal.

- **Vanity metric**: A metric that looks impressive but doesn't correlate with outcomes you care about; often chosen because it's easy to measure and easy to improve.

- **Change failure rate**: The proportion of deployments that cause a production failure requiring remediation; the stability guardrail for throughput metrics.

- **Lead time for changes**: The elapsed time from a change being committed to it running in production; a throughput metric with a generally favorable gradient.

- **Deployment frequency**: How often code is deployed to production; a throughput metric paired with change failure rate.

- **DORA metrics**: A framework of four delivery metrics — deployment frequency, lead time, change failure rate, and time to restore — that together measure both throughput and stability.

- **Outcome over metric**: The principle that the goal is the real outcome — quality, reliability, user value — and the metric is only valuable insofar as it tracks that outcome.

- **Single-number temptation**: The organizational pressure to reduce complex team performance to one aggregate score for simplicity; a compression that destroys signal.

- **Favorable gradient**: A property of a metric design in which the easiest path to improving the number is also the path that achieves the underlying goal.

---

## Going Deeper

**Read:** Rung 5 of this guide for the principal-and-interest framing of technical debt — understanding what debt costs over time sharpens your instinct for which behaviors are worth incentivizing.

**Practice:** Take any metric your team currently tracks. Run the full eight-step workflow on it — especially step 3 (brainstorm abuse paths) and step 4 (identify the guardrail). You may find that the metric is already well-paired; you may find that it's been running alone and the guardrail is missing. Either way, writing it down makes the implicit explicit.

**Practice:** Fill out the pair sheet for two metrics: one you believe is well-designed and one you suspect has a weak abuse-path story. Present both to a colleague and ask them to find additional abuse paths you missed. The exercise is most valuable when the colleague is willing to think like someone under pressure.

**Bridge to Rung 7:** Everything in this lesson has been about risk — the theoretical possibility that a metric gets gamed. Rung 6 gives you the design tools to reduce that risk. But theory and practice diverge the moment stakes get attached to the number. When a metric starts influencing performance reviews, budget decisions, or team headcount, the incentive to game it becomes concrete and personal. At that point, Goodhart's law stops being a design consideration and becomes an active force. Rung 7 is about what happens after that: how to recognize that a specific metric has already been captured by gaming, what the common software-specific gaming patterns look like in the wild, and how to respond — by re-measuring, adding counter-metrics, changing altitude, or demoting the metric entirely — rather than by tightening controls in ways that make things worse.
