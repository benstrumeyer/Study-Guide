# Goodhart's Law and Defeating Metric Gaming

> **When a measure becomes a target, it ceases to be a good measure**: the moment real stakes attach to a metric, people stop improving the thing the metric was tracking and start improving the metric itself — because that is almost always cheaper.

**Tier:** Advanced  ·  **Lesson handle:** A gaming audit: a metrics program with 4+ stakes-bearing metrics, each mapped to its cheapest gaming move and the goal it sacrifices; the two worst get a specific non-punitive fix with justification.

---

## Intuition

Picture a stretch of road with a single speed camera bolted to a pole at the 200-metre mark. The council installs it to reduce accidents along the whole road. What happens? Drivers learn exactly where the camera is. They slow to 28 mph as they approach the pole, then accelerate back to 50 mph ten seconds later. The collision statistics at that exact GPS coordinate improve. The collision statistics one kilometre past it do not move. The camera is measuring what it was always measuring — vehicle speed at one point — but because stakes attached (a fine, points on the licence), drivers stopped caring about road safety and started caring about the camera.

The council now has a metric that looks great and a problem that hasn't changed.

This is Goodhart's Law in miniature. The camera was a reasonable proxy for safe driving behaviour before anyone was being fined. Once it became a target, drivers found the cheapest path to satisfying the proxy, and that path did not run through the goal. The proxy-goal gap — which had been small and tolerable — got weaponised.

Software metrics work exactly the same way. Coverage percentages, story-point velocity, bug counts, change-fail rates: every one of them is a proxy for something harder to measure — code reliability, team output, product stability, safe deployments. As long as they are observed signals that inform conversation, they track the goal reasonably well. The moment they become gates, bonuses, or public leaderboards, a rational person will find the cheapest path to the number, and that path is almost never the same as improving the underlying goal.

The rest of this lesson is about recognising that mechanism precisely, cataloguing the patterns it produces in software teams, and fixing the drift without making it worse.

---

## What's actually happening

### The formal statement and the mechanism

Goodhart's Law is usually quoted as: "When a measure becomes a target, it ceases to be a good measure." The economist Charles Goodhart observed this in monetary policy — once a central bank started targeting a particular monetary aggregate, financial actors restructured their behaviour to hit that aggregate without the underlying economic effect the bank was hoping for.

The underlying mechanism is simple:

1. You pick a proxy metric because directly measuring the goal is too expensive or slow.
2. The proxy correlates with the goal reasonably well when behaviour is natural.
3. You attach stakes — the metric blocks a release, feeds into a performance review, determines a team bonus.
4. Everyone in the system now faces a choice: improve the goal (hard, slow, uncertain) or improve the proxy (often cheaper, faster, more certain).
5. Rational actors take the cheaper path. The proxy improves. The proxy-goal correlation collapses.
6. You now have a metric that looks good and a goal that isn't improving — which is strictly worse than before you started measuring, because you have false confidence.

The key word in step 3 is "stakes." A metric that is watched but carries no stakes is relatively safe. People may glance at it and feel mild social pressure, but the incentive to game it is weak. The moment the metric can change someone's career, block a release, or determine a quarterly bonus, the gaming pressure becomes intense. Stakes are proportional to gaming pressure, and gaming pressure is what collapses the proxy-goal correlation.

### The concrete catalog: five patterns you will see in software

Each pattern below has the same structure: a stakeholder finds the cheapest way to improve a number, and the goal the number was supposed to track degrades or stays flat.

**Pattern 1: Coverage gates met with assertion-free tests**

The goal: test coverage is used as a proxy for "we have caught bugs before they escape to production." The assumption is that covered code has been exercised and verified to behave correctly.

The game: a coverage gate blocks a merge if line coverage drops below, say, 80%. A developer under time pressure writes tests that execute every line of the new code but make no assertions — or make only trivially-passing assertions like `assert true`. The lines are touched. The coverage number goes up. No bug-finding happens. The gate turns green.

What is sacrificed: the entire purpose of the test — to verify that the code does what it is supposed to do. You now have 80% line coverage, zero additional confidence in correctness, and the cognitive overhead of maintaining tests that tell you nothing. Worse, the green coverage number actively lulls the team into a false sense of safety.

**Pattern 2: Change-fail rate kept low by never deploying**

The goal: change-fail rate (one of the DORA metrics) measures the fraction of deployments that cause a production incident requiring a hotfix or rollback. It is a proxy for deployment safety and the quality of pre-deployment verification.

The game: the cheapest way to reduce change-fail rate is to reduce the denominator — deploy less often. If you deploy once a month instead of once a day, you have fewer events that can fail. A team that fears a bad number on this metric will unconsciously accumulate changes into larger, rarer releases. Each release is scarier (more surface area) but the reported rate may look fine because the sample is small.

What is sacrificed: deployment frequency, the other DORA metric that the change-fail rate is supposed to balance. The team moves toward slow, risky, high-stakes releases — the exact failure mode DORA was designed to detect. The two metrics in the pair are supposed to be tracked together because gaming one at the expense of the other is the obvious failure mode. But if only change-fail rate is staked (say, it feeds into a reliability SLA review and frequency does not), the game is wide open.

**Pattern 3: Lead time slashed by giant unreviewed PRs**

The goal: lead time for changes measures how long it takes from committing code to that code running in production. It is a proxy for team flow — short lead times mean a team can iterate quickly and respond to feedback.

The game: lead time includes review time. The cheapest way to reduce review time is to make the PR impossible to meaningfully review — so large, so dense, or so urgent that reviewers wave it through. A team that is measured on aggregate lead time has an incentive to batch work into big PRs that clear review in an afternoon with rubber-stamp approvals, rather than keeping PRs small and carefully reviewed.

What is sacrificed: review quality and the defect-catching that review is supposed to provide. Large PRs also carry larger deployment risk, so the change-fail rate may then increase — the two metrics fight each other, and both degrade simultaneously.

**Pattern 4: Bug counts dropped by reclassifying bugs as tasks**

The goal: an open bug count (or bug arrival rate) is a proxy for product reliability and customer-impacting defects. Keeping it low means finding and fixing problems.

The game: the tracker has two issue types: "Bug" and "Task." A bug hurts the metric. Reclassifying a known defect as a "product improvement task" or a "known limitation" removes it from the bug count without any change to the customer experience. In environments where the bug count appears in a monthly executive dashboard, product managers and engineering managers face gentle but real pressure to classify ambiguous cases as tasks rather than bugs.

What is sacrificed: visibility into the actual reliability of the product. The bug count becomes a number that reflects how issues were labelled, not how many customers hit problems. Teams then lose the ability to track reliability trends, because the baseline has been corrupted. This is particularly dangerous because it happens gradually and by many individually-reasonable-seeming decisions.

**Pattern 5: Velocity inflated by story-point grade inflation**

The goal: velocity (points completed per sprint) is a proxy for throughput — how much work a team can absorb and ship in a cycle. It is meant to be stable over time, allowing reasonable planning.

The game: teams under pressure to show improvement in velocity will unconsciously — or quite consciously — start estimating tasks at higher point values. A task that used to be a 2 becomes a 3. The team completes the same actual work in the same time but the velocity number climbs. In environments where velocity is reported upward, presented in planning, or compared across teams, this drift happens reliably and fast.

What is sacrificed: the predictability the metric was supposed to provide. Planning based on inflated velocity systematically overcommits teams. The inflated velocity also prevents genuine retrospection about capacity — if the number keeps going up, why would anyone question whether the team is actually becoming more productive?

### The common structure in all five

Every one of these patterns has exactly the same shape:

- There is a proxy metric standing in for a goal.
- Stakes attach to the proxy.
- A rational actor finds the cheapest path to improving the proxy.
- That path does not run through the goal.
- The metric improves. The goal stays flat or degrades.

This is Goodhart, every time.

### Spotting drift: the suspicious improvement and the flat line

Gaming usually leaves one of two signatures in the data.

The first is a suspicious improvement — a metric that climbs unusually fast, especially when it's under the spotlight. Coverage that jumps from 62% to 84% in one sprint, right after leadership asks about it. A bug count that drops by 40% at the start of a new quarter when the team knows it's being reported. A velocity that increases monotonically for six months with no corresponding improvement in delivery pace. Any of these should prompt investigation, not relaxation.

The second is a metric that has stopped moving entirely — flat for months, perhaps even suspicious in its steadiness. A change-fail rate that sits at exactly 2.3% through volatile periods. A lead time that doesn't budge when the team adds and removes engineers. Flat metrics in noisy systems are often a sign that someone learned how to control the number. A metric that reflects a real signal should exhibit natural variation.

In both cases the right response is to go back to the goal and measure it more directly. If coverage climbed, are escaped defects actually declining? If the bug count dropped, are customer complaints declining, or is the support queue growing? The proxy-goal correlation is a fact about the world, not a permanent constant — and once stakes have attached, it needs to be rechecked periodically.

### Correcting drift without making it worse

This is the part most teams get wrong. The intuitive response to discovering gaming is to increase punishment for gaming. Add more auditing. Make the consequences of a bad metric more severe. Name the people who are gaming it.

This makes things worse for several reasons.

First, raising stakes on a metric that is already gameable intensifies gaming pressure. You have identified that the metric is thin and fakeable — the appropriate response is to reduce its stakes, not to increase them. Making a fakeable metric more important is like discovering that a speed camera can be fooled and responding by doubling the fine. The fine will be avoided more aggressively, not more honestly.

Second, punishing the people who gamed the metric confuses the rational response to an incentive with a moral failure. If you build a gate that a developer can clear by writing assertion-free tests, and they write assertion-free tests, they have responded logically to the system you designed. The error is in the system design. Blaming the individual for the system's flaw teaches people to hide gaming rather than eliminating the incentive to game.

The corrective toolkit has four moves, and none of them involve punishment:

**Move 1: Re-measure the goal more directly.** If coverage is being gamed, instrument mutation testing or defect escape rates. Make the goal harder to fake than the proxy. This is often expensive, which is why you used a proxy in the first place — but it may be worth the cost if the proxy has been corrupted.

**Move 2: Add the counter-metric that exposes the shortcut.** Every gaming move sacrifices something. Track the thing being sacrificed. If coverage is gamed with assertion-free tests, count flaky tests and test-to-assertion ratio as companion metrics. If change-fail rate is gamed by reducing deployment frequency, track deployment frequency as a required companion. If velocity is inflated, track actual shipped features per cycle separately from points. The counter-metric makes the shortcut visible without requiring anyone to detect gaming intentionally — the numbers will tell the story.

**Move 3: Move the metric from individual to team altitude.** Individual metrics create much stronger gaming pressure than team metrics. A developer whose personal coverage number is staked has a clear individual incentive to game it. A team whose collective trend is watched in a retrospective has weaker incentive and stronger peer accountability. Most quality metrics belong at team altitude or above. Individual leaderboards on quality metrics are almost always counterproductive.

**Move 4: Demote the metric from target to watched signal.** Not every metric needs to be a gate. A metric that informs conversation is safer than one that blocks releases. If a metric has been gamed and you cannot immediately replace it with a more direct measurement, the right interim move is to demote it — keep watching it, stop staking it. This doesn't give up the information entirely; it removes the incentive to corrupt it.

The governing principle underneath all four moves: gaming pressure is proportional to stakes attached. The fix for a gamed metric is to change the game, not to penalise players for playing it.

### Why re-checking the proxy-goal correlation is not optional

The proxy-goal correlation is a fact about the world at a point in time. It is not eternal. Even without active gaming, the correlation can decay:

- The codebase changes and the metric stops covering the things that actually matter.
- The team's working patterns shift and the metric starts measuring something different than intended.
- The technology environment changes (a new framework, a different deployment model) and the old definition no longer maps onto the goal.

A mature quality program schedules explicit proxy-goal correlation checks — not every sprint, but at meaningful intervals. The check is simple: pick a sample of recent instances where the metric looked good. Go look at the goal directly for those same instances. Does it look good too? If not, the proxy has drifted and needs to be reconsidered regardless of whether anyone is gaming it.

This is also why demoting a metric is a real option and not a cop-out. A metric whose proxy-goal correlation you can no longer verify is worse than no metric, because it produces false confidence. Better to watch it loosely while you find a better proxy than to block releases on a number you don't trust.

---

## The workflow (copy this)

This is the gaming audit. Run it on any metrics program that has stakes-bearing metrics.

**Step 1: List every metric that currently carries stakes.**

Produce a table: metric name, what it measures, what stakes are attached (gate, bonus, dashboard, ranking, SLA). Be specific about the stakes. "It appears in the monthly report" counts. "It blocks a merge" counts. "It feeds into performance review" counts.

**Step 2: For each metric, find the cheapest gaming move.**

Ask: if someone wanted to improve this number without improving the underlying goal, what is the single easiest thing they could do? Write it down in plain language. Be honest — if you can think of it, so can your team.

**Step 3: For each metric, name the goal that gaming move sacrifices.**

The goal is not the metric. It is the thing the metric was supposed to stand in for. Write it down. This step forces you to articulate the proxy-goal gap explicitly, which makes gaming visible.

**Step 4: Assess severity.**

For each row, ask: how easy is the gaming move? How invisible would it be? How badly does it sacrifice the goal? Rate each on a simple scale — high, medium, low — across all three dimensions. The worst offenders are the ones that are easy to game, hard to detect, and sacrifice the goal severely.

**Step 5: For the two worst offenders, design a specific non-punitive fix.**

Choose from the four moves (re-measure the goal, add the counter-metric, move to team altitude, demote to signal). For each fix, write one sentence of justification: why this fix addresses the root cause rather than papering over the symptom.

**Step 6: Document the proxy-goal correlation assumption for every staked metric.**

For each metric, write down: what observable fact would falsify the assumption that this metric tracks the goal? Schedule a check against that fact at a meaningful interval (quarterly is a reasonable default for most quality metrics).

---

## Produce the artifact

```
GAMING AUDIT — [Team / Program Name] — [Date]

PART 1: ALL STAKED METRICS

| # | Metric | What it measures | Stakes attached | Cheapest gaming move | Goal sacrificed | Ease | Detectability | Goal damage |
|---|--------|-----------------|-----------------|---------------------|-----------------|------|---------------|-------------|
| 1 | Test coverage % | Lines/branches exercised by test suite | Merge gate: blocks merge below 80% | Write tests with no assertions | Defect catching and code verification | Easy | Hard | High |
| 2 | Change-fail rate | % of deploys causing a production incident | Reliability SLA review, monthly dashboard | Reduce deployment frequency | Deployment throughput; iterative delivery | Easy | Medium | High |
| 3 | Open bug count | Known defects in the tracker | Executive dashboard; sprint review pressure | Reclassify bugs as tasks or enhancements | True product reliability visibility | Easy | Very hard | High |
| 4 | Velocity (story points) | Team throughput per sprint | Sprint planning baseline; quarterly reporting | Inflate point estimates for future work | Planning accuracy; genuine capacity signal | Easy | Hard | Medium |


PART 2: WORST OFFENDERS AND FIXES

WORST OFFENDER #1: Test coverage %

Why it is worst: Easy to game with assertion-free tests, nearly invisible to detect without manual test review, and the goal sacrificed (defect catching) is the entire purpose of the coverage requirement.

Fix chosen: Add counter-metric — track test assertion density (assertions per test) and mutation score alongside coverage.

Justification: The gaming move for coverage is to exercise lines without verifying behaviour. A mutation score directly measures whether tests can detect changes to the code under test — the exact thing assertion-free tests cannot do. Pairing coverage with mutation score closes the shortcut without removing the coverage requirement or punishing anyone.

Proxy-goal correlation assumption: Coverage tracks defect escape rates. Falsified if: coverage is high but escaped defects are not declining over the same period.
Correlation check scheduled: Quarterly — compare escaped-defect rate trend against coverage trend for the same codebase areas.

---

WORST OFFENDER #2: Open bug count

Why it is worst: Reclassification is invisible in the metric, requires no technical work, and corrupts the historical baseline used for trend analysis — once the baseline is dirty, the metric loses its signal permanently.

Fix chosen: Move from individual/product team target to an org-wide watched signal; demote from dashboard metric to retrospective input; add escaped-defect rate from support queue as the primary reliability signal.

Justification: Bug count is easy to control by labelling. Escaped defects reaching the support queue are much harder to suppress — customers report them regardless of how the tracker categorises them. Demoting the tracker count and elevating the support-derived signal removes the incentive to reclassify while preserving reliability visibility.

Proxy-goal correlation assumption: Tracker bug count tracks customer-impacting reliability. Falsified if: bug count falls while support ticket volume and severity hold flat or rise.
Correlation check scheduled: Quarterly — overlay tracker bug trend against support queue trend for the same period.
```

Adapt column count and wording to your actual program. The goal is honest documentation, not a clean table.

---

## Pitfalls

**Pitfall 1: Punishing the gamer instead of fixing the game.**
The tell: a team discovers that a developer wrote assertion-free tests to clear a coverage gate, and the response is a process audit of that developer's work or a formal note in their review.
Fix: Redirect the conversation to the gate design. Ask how the gate makes assertion-free tests a rational choice and remove that incentive. The individual made a logical response to the system you built; the system is what needs to change.

**Pitfall 2: Raising stakes on a fakeable metric.**
The tell: leadership finds that a metric has been gamed and the response is to tie it to compensation or make it a blocking gate when it previously was just a dashboard number.
Fix: Before raising stakes on any metric, run the gaming audit on it first. A metric you know to be fakeable should have its stakes reduced, not increased. Raising stakes on a thin metric accelerates the proxy-goal correlation collapse.

**Pitfall 3: Trusting a flat metric as reassurance.**
The tell: a metric sits at a stable, comfortable value for months and nobody questions it. In retrospectives it is mentioned as a sign of team maturity.
Fix: Treat suspicious stability as a signal to investigate. Real signals in noisy systems vary. A metric that never moves is either measuring something trivially under control, or has already been gamed into a steady state. Run a proxy-goal correlation check against the flat period.

**Pitfall 4: Gating on something gameable without a counter-metric.**
The tell: a release pipeline has a hard gate on a single metric (coverage, lint score, complexity ceiling) with no companion metric tracking what that gate can sacrifice.
Fix: For every gate you add to a pipeline, write down the cheapest gaming move and add a companion signal that would reveal it. The companion does not need to be a gate itself — a watched signal in a retrospective is often enough. The goal is to close the invisible shortcut.

**Pitfall 5: Never rechecking the proxy-goal correlation.**
The tell: a metric has been in the program for two or three years and nobody can remember the last time anyone asked whether it still tracks what it was supposed to track.
Fix: Schedule an explicit proxy-goal correlation check at a meaningful interval. Write down the observable fact that would falsify the correlation assumption. Put it in the team's quality charter so it survives turnover. A metric whose correlation you cannot verify should be demoted or replaced.

**Pitfall 6: Blaming people for a rational response to incentives.**
The tell: post-mortems about gaming consistently focus on individual intent — who gamed the metric, whether they did it on purpose, what it says about their work ethic.
Fix: Run a blameless analysis focused on system design. The question is not "why did this person optimise the metric rather than the goal?" — the question is "why did the system make optimising the metric cheaper than improving the goal?" Blameless analysis surfaces the structural fix; blame analysis surfaces nothing useful and destroys trust in the numbers by teaching people to hide gaming.

---

## Terms used

- **Goodhart's Law** — The principle that when a measure becomes a target, it ceases to be a good measure; the proxy-goal correlation collapses once real stakes attach to the metric.
- **Metric gaming** — The act of improving a metric number without improving the underlying goal the metric was supposed to track; the rational response to Goodhart dynamics.
- **Proxy metric** — A measurable quantity used as a stand-in for a goal that is harder or more expensive to measure directly.
- **Goal versus proxy gap** — The difference between what a metric actually tracks and the underlying outcome it is supposed to represent; the gap that gaming exploits.
- **Stakes (attached to a metric)** — Any consequence — gate, bonus, ranking, SLA, performance review input — that makes a metric number matter to an individual or team in a way that creates incentive to optimise the number rather than the goal.
- **Proxy-goal correlation check** — An explicit periodic review that asks whether the metric still tracks the goal it was designed for; necessary because the correlation can decay both through gaming and through natural environmental change.
- **Coverage gate** — A hard threshold in a build or merge pipeline that blocks progress if test coverage falls below a specified level; a common site of Goodhart dynamics.
- **Assertion-free test** — A test that executes code without verifying its output or behaviour; the canonical gaming move against coverage-based gates, since it satisfies the coverage metric while providing no defect-catching value.
- **Change failure rate** — A DORA metric measuring the fraction of production deployments that result in an incident requiring a hotfix or rollback; gameable by reducing deployment frequency.
- **DORA metrics** — The four delivery performance metrics (deployment frequency, lead time for changes, change failure rate, mean time to recover) that together characterise software delivery performance; designed to be used as paired throughput and stability indicators.
- **Lead time for changes** — The elapsed time from code commit to that code running in production; gameable by bundling changes into large PRs that clear review quickly without meaningful scrutiny.
- **Story-point inflation** — The gradual upward drift in point estimates over time that inflates velocity without any actual increase in throughput; the canonical gaming move against velocity-based targets.
- **Velocity** — A sprint-level measure of team throughput expressed in story points; meaningful as a relative planning tool within a single stable team but gameable when used as a performance target or cross-team comparison.
- **Counter-metric** — A companion metric specifically chosen because it would reveal the cheapest gaming move against the primary metric; the recommended structural fix for a gameable gate.
- **Demoting a metric** — Removing stakes from a metric (gates, bonuses, rankings) while continuing to observe it as a watched signal; reduces gaming pressure without discarding the information entirely.
- **Individual leaderboard (anti-pattern)** — The use of quality or productivity metrics to rank individual contributors publicly; creates strong individual gaming incentives and is generally counterproductive for team-level quality goals.
- **Blameless analysis** — A post-incident or post-problem review practice that focuses on system and process causes rather than individual fault; essential for diagnosing Goodhart dynamics without driving gaming underground.
- **Incentive** — The consequence structure that shapes rational behaviour; in the Goodhart context, the combination of stakes and proxy-goal gap that makes gaming a rational choice.
- **Guardrail metric** — A secondary metric that bounds acceptable behaviour alongside a primary metric; the mechanism by which the cheaper gaming move is detected or constrained.
- **Escaped defect** — A bug that was not caught before reaching production and was discovered by users or monitoring rather than by the development process; a more direct signal of quality than proxy metrics like coverage.
- **Escaped-defect rate** — The frequency of escaped defects over a period; harder to game than tracker-based bug counts because it depends on customer and monitoring signals rather than internal classification decisions.
- **Trust in the numbers** — The shared confidence that a metric reflects reality rather than a managed appearance; the fragile asset that Goodhart dynamics erode and that the entire measurement system depends on.
- **Outcome over metric** — The principle that the goal — the actual outcome in the world — is always more important than any number used to track it; the corrective orientation when Goodhart dynamics are discovered.

---

## Going deeper

**Read:**
- The original Goodhart formulation appears in monetary economics, but the cleanest software-specific treatment is found in discussions of teaching-to-the-test dynamics in continuous delivery literature. Accelerate (Forsgren, Humble, Kim) discusses the pairing discipline that makes DORA metrics harder to game in isolation — worth reading chapter by chapter with the gaming lens active.
- Austin's *Measuring and Managing Performance in Organizations* gives the formal theory behind Goodhart dynamics in software organisations; it predates the "Goodhart's Law" framing but maps directly to it.

**Practice:**
- Run the gaming audit on your current metrics program before the next planning cycle. The most revealing step is usually Step 2 (finding the cheapest gaming move) — if the whole team can name the gaming move in under a minute, that is the most urgent fix.
- Shadow a sprint retrospective and notice which metrics generate conversation about the number versus conversation about the goal. Metrics that consistently produce number-talk with no goal-talk are good candidates for demotion.
- Pick one staked metric in your program and trace it back to the goal: can you point to a concrete, recent instance where the metric being good confirmed that the goal was good? If not, schedule a proxy-goal correlation check immediately.

**Bridge to Rung 8:**
Goodhart's Law creates a particular problem in technical-debt work. Technical debt is almost impossible to measure directly — you cannot easily attach a number to "how much does this code slow us down." Teams reach for proxies (complexity scores, age, churn) and those proxies are gameable too. But the deeper problem is that debt paydown requires spending real engineering time on work that produces no immediate feature output. If the metrics program is optimising for velocity and deployment frequency, debt paydown will always lose — the numbers punish the team for taking time to pay down debt. Rung 8 is about constructing a debt paydown strategy that actually ships changes to production: how to overlay debt signals onto change frequency to find the highest-ROI paydown targets, how to weave most of the work into normal feature flow rather than a doomed refactoring quarter, and how to make the funding case in terms that survive a metrics-obsessed planning process.
