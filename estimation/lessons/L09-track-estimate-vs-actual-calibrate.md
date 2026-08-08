# L09 — Track Estimate-vs-Actual to Calibrate: Close the Loop on Your Own Forecasts

> **The tenth project in a row, wrong the same way**: if you never wrote down how wrong you were last time, you can't correct this time — and optimism compounds silently into a pattern you can't even see.

**Tier:** Expert  ·  **Lesson handle:** A table of estimate vs. actual for several completed tasks with per-task ratio, plus a calibration note identifying systematic bias, where you're most optimistic, and the correction you'll apply next.

---

## Intuition

Imagine a competitive rifle shooter preparing for a tournament. She trains for months, dry-fires thousands of rounds, visualizes the perfect shot — and at the range, she still hits three inches left of center, over and over. She could respond by concentrating harder, gripping differently, breathing more carefully. She tries all of that. Still three inches left.

Then a coach watches her and says: "Stop trying to aim right. Look at where your shots actually land. Adjust the sights."

She moves the sights three inches right. Her next group lands dead center. She didn't become a better shooter in that moment. She became a calibrated one.

This is the whole lesson. An estimate is the aim point. The actual outcome is where the bullet lands. The gap between them is not a failure — it is data. And the instinct to aim harder, to try harder, to commit more firmly, to set more aggressive goals next time — that instinct is the problem. What you actually need is to measure where your shots land, adjust the sights, and shoot again.

The analogy extends further. A shooter who has no record of their shots can't distinguish a fluke from a pattern. If the last shot went left, maybe it was wind. If the last ten shots went left by roughly the same amount, it's the sights. But you can only know which it is if you wrote the shots down.

There's a second analogy worth sitting with, because it sharpens something the rifle analogy doesn't: the weather forecaster checking calibration. A good forecaster doesn't just say "I think it'll rain" — they assign probabilities. "Seventy percent chance of rain today." The test of a good forecaster is not whether it rained. It's whether it rained about seventy percent of the times they said seventy percent. If it only rained forty percent of those days, the forecaster is overconfident. If it rained ninety percent of those days, the forecaster is underconfident. Neither of those errors is about a single prediction. Both of them are patterns in the record.

This is what calibration means for estimation. It's not about whether a single estimate was right. It's about whether your eighty-percent-confident ranges actually contain the true answer about eighty percent of the time. Calibration is a property of your whole body of forecasts, not any one of them.

The path to calibration is not discipline or effort or more careful estimation. It's tracking, reviewing the record, identifying the pattern, and adjusting. That's this lesson.

---

## What's actually happening

### The default: no loop

On most teams, estimation is one-directional. You estimate. You do the work. The project ships or it doesn't. You move on.

Nobody sits down with the estimate and the actual and asks: how far off were we, and in which direction? Was that task always going to take longer, or did we hit an unusual snag? Was the integration work systematically harder to estimate than the feature work?

Without that loop, every new estimation session starts from scratch. You carry vague impressions — "we always underestimate backend stuff" — but you can't say by how much, you can't point at the data, and you can't apply a defensible correction. The impression is almost always in the right direction, but it's fuzzy enough that it rarely changes behavior in a concrete way.

The result: you make the same systematic errors on the tenth project that you made on the first. Not because you're careless, but because you never closed the loop.

### What you're actually measuring

When you log an estimate and an actual for a completed task, the interesting number is the ratio:

**Estimation ratio = actual ÷ estimate**

A ratio of 1.0 means you were spot on. A ratio of 2.0 means the work took twice as long as you thought. A ratio of 0.7 means you over-estimated — the work came in faster than expected.

A single ratio tells you almost nothing. A table of twenty ratios starts to show structure.

Look for two things: the center of the distribution, and the spread.

The center tells you about systematic bias. If most of your ratios cluster around 1.5, you are reliably about fifty percent optimistic. That is not a character flaw. It is a fact about your estimation process that you can now correct.

The spread tells you about random noise — the inherent unpredictability in the work. Even a perfectly calibrated estimator will have some spread, because some work genuinely surprises you in ways that couldn't be known at estimation time. A wide spread doesn't mean you estimated badly. It may mean you need wider ranges.

### Systematic bias vs. random noise

This distinction is the engine of calibration, and it's worth slowing down on.

**Systematic bias** is a consistent directional error. "I estimate integration tasks in two hours and they take four." "I estimate bug fixes in an hour and they average ninety minutes." "My week-level estimates land about twenty percent over because I don't account for meetings and context-switching." These patterns have a reliable direction and a roughly predictable magnitude. They are correctable. Once you see the pattern, you can apply a multiplier to the raw estimate before committing to it.

**Random noise** is scatter in all directions with no consistent pattern. One task came in at 0.8x, the next at 2.3x, the next at 1.1x, no apparent reason for the variation. Some of this is genuine unpredictability — the work had unknowns you couldn't have spotted at estimation time, dependencies shifted, the problem turned out to be different than it looked. Random noise isn't fully correctable, but it's actionable in a different way: it tells you that your ranges need to be wider. A task category with high noise should get a larger gap between best and worst case.

In practice, your ratio table will show both. Some categories of work will have both a high center (bias) and high spread (noise). The bias tells you to shift your point estimate up. The noise tells you to widen the range. Both adjustments are useful.

### Where the bias tends to hide

Systematic optimism doesn't distribute evenly across all work. It concentrates in specific places. Common patterns:

**Integration and glue work.** The "connecting it up" tasks are almost always harder to estimate than the feature tasks they connect. Integration surfaces are where assumptions collide, where things that worked in isolation turn out to need adaptation, where hidden dependencies surface. Most engineers are more comfortable estimating feature work than plumbing work, and the plumbing is where the surprises live.

**The first task in a new area.** When you're working in familiar code, you can picture the steps. When you're working in an unfamiliar area — a codebase you haven't touched, a technology you're newer to, an architectural layer you rarely work in — you can't picture the steps as clearly. Estimates in unfamiliar territory tend to be based on how long it would take in familiar territory, which is a systematic undercount.

**Debugging and rework.** These almost never go in the estimate at all, let alone with realistic numbers. When they're included, they're usually sandbagged at "a day or two" based on hope rather than pattern.

**Review cycles and feedback loops.** The first pass of a feature takes a certain amount of time. The cycle of review, revision, clarification, re-review often takes as long again. This is predictable but invisible in most estimates.

When you analyze your ratio table by category — feature work vs. integration, familiar area vs. new area, greenfield vs. rework — the systematic patterns will emerge. That's where you focus the correction.

### Blame is poison

There is a version of "tracking estimates vs. actuals" that destroys teams. It looks like this: estimates are tracked, actuals are tracked, and when actuals exceed estimates, someone is held accountable. The engineer who took three days instead of two is named. The team's accuracy score goes down. Management expresses concern.

The instant estimate tracking becomes a performance measurement tool, the data dies. Engineers learn to inflate their estimates so the actuals look good. Estimates stop being honest forecasts and start being political negotiations. The ratio table fills up with ratios near 1.0 — not because estimation improved, but because estimates are now anchored to what people are willing to be held to rather than what they actually believe.

This is the most important meta-point of the entire lesson: calibration tracking only works in a context where the data is used for learning, not judgment. The question the data must answer is "how do we estimate better?" not "who estimated badly?"

This isn't just a nice sentiment. It's a structural requirement. If the data environment is blame-laden, you won't get honest data. Without honest data, you can't calibrate. The organizational culture is the prerequisite for the technical practice.

One concrete implication: calibration reviews should be held as retrospectives, not performance reviews. The question on the table is "what patterns do we see?" not "who was wrong?" The person who turns in a 3x ratio on an integration task probably surfaced something useful about how the team estimates integration. That's valuable. Framing it as their failure makes the next person less likely to surface the same pattern.

### Feeding your history back in as the outside view

Back in rung 6, you learned about reference-class forecasting — the practice of anchoring an estimate on the actual outcomes of similar past work rather than building up from scratch inside the current task. The inside view (building up from task details) is subject to the planning fallacy: you focus on the plan and ignore the base rate. The outside view (looking at how similar tasks actually went) corrects for this systematically.

Your estimate-vs-actual table is your outside view, grounded. When you're estimating a new integration task, you don't just build up from the pieces. You also check your table: how have integration tasks gone historically? If your ratio for integration work clusters around 1.8x, you start by multiplying your inside-view estimate by 1.8. Then you ask whether anything about this particular task suggests it's more or less complex than average.

This is one of the most concrete payoffs of tracking. The calibration data doesn't just tell you that you're systematically optimistic — it gives you a defensible multiplier to apply. Instead of "I feel like we usually underestimate this stuff," you can say "our last six integration tasks averaged 1.7x our initial estimate, so I'm applying that correction."

### The calibration reframe: goal is reliable ranges, not lucky bullseyes

There's a pervasive misconception about what good estimation looks like. In the misconception, the ideal estimator is someone who says "three days" and it takes three days. Their estimates are precise and accurate. They are rewarded and respected.

This is the wrong target. Here's why.

A task might genuinely have a range of two to five days depending on factors you can't know at estimation time. If you always say "three days" and it usually takes three or four, you look like a good estimator — but you've been lucky. The underlying range was real. If the bad luck hit, you'd be wrong by a lot, and you'd have no warning signal.

A properly calibrated estimator says "two to four days, most likely three." Sometimes it comes in at two. Sometimes it's four. Every so often something goes sideways and it's five. But over time, the actual falls within the stated range at roughly the expected rate. When they say "eighty percent confident it's in this range," the actual falls in that range about eighty percent of the time.

That's calibration: your stated confidence levels are accurate. This is measurable. It's trainable. And it's a much more useful property than the ability to hit lucky bullseyes.

The practical implication: when you're reviewing your ratio table, one thing you're checking is whether your ranges were appropriate. If you quoted best-to-worst ranges of, say, sixty percent, but the actual fell outside those ranges sixty percent of the time — your ranges were too tight. You were overconfident. Widening the ranges is the correction.

### The spectrum: no loop to blame loop to calibration loop

It helps to see the landscape of what's possible:

**No loop.** Estimates are made, work is done, no comparison happens. Every project starts from vague impressions accumulated over time. Systematic errors persist indefinitely because nobody measures them. This is the default state on most teams.

**Blame-driven loop (the dead end).** Estimates and actuals are tracked, but the data is used to evaluate people. Engineers inflate estimates to protect themselves. The data stops being honest. The tracking apparatus exists but produces no learning. This is worse than no loop because it's actively corrupting: it makes estimates less honest, which makes planning worse, while creating the illusion of accountability.

**Blame-free calibration loop.** Estimates and actuals are tracked. The data belongs to the team, not to performance review. Reviews are retrospectives: what patterns do we see, what categories are we most optimistic about, what correction should we apply next time. Over time, the team's forecast reliability improves in measurable ways. This is the target.

The difference between the second and third isn't the data collection. It's what happens to the data after collection.

### Keeping tracking light enough to actually happen

The enemy of calibration tracking is overhead. If logging requires a formal ticket update, a time-tracking system, a weekly report, and manager approval — it won't happen. The activation energy is too high. Tracking has to be light enough to be a habit, not a ceremony.

The minimum viable tracking artifact is a table with five columns:
1. Task name (brief, enough to identify it)
2. Estimate (the number you gave before starting)
3. Actual (how long it actually took)
4. Ratio (actual ÷ estimate)
5. Note (one line: why the gap? unexpected complexity, scope creep, external dependency, found a bug in an assumption?)

That's it. Fill it in when the task completes. Takes two minutes. A dozen entries gives you enough to start pattern-finding. A few dozen gives you robust signal.

```typescript
interface EstimateLogRow {
  task: string;
  estimateHours: number;
  actualHours: number;
  ratio: number;   // actualHours / estimateHours
  note: string;    // one line: why the gap
}
```
*The whole tracking system is this one row, repeated — no ticketing integration required to start.*

Periodically — every couple of weeks, or after each sprint or project — do a brief review. Look at the ratios. Do they cluster? In which direction? Are there categories that consistently run high? Is the spread getting narrower over time (suggesting you're improving), or staying wide (suggesting there are genuine unknowns you can't eliminate)?

This is the recalibration cadence. Not surveillance. Not reporting. A periodic check of the sights, followed by an adjustment.

```mermaid
stateDiagram-v2
    [*] --> Estimated
    Estimated --> Actual: task completes
    Actual --> Logged: record ratio and note
    Logged --> Reviewed: after 8-12 entries
    Reviewed --> Corrected: bias or noise identified
    Corrected --> Estimated: apply correction next task
```
*Calibration is a loop, not a one-time fix — each completed task feeds the correction applied to the next.*

---

## The workflow (copy this)

1. **Before any task, log the estimate.** Write it down before you start. The act of starting immediately distorts your memory of the estimate. If you're already mid-task, your recalled "estimate" will anchor on how it's going. Log it before the first keystroke.

2. **When the task is complete, log the actual.** "Complete" means the thing is done — reviewed, merged, deployed to wherever it needs to be. Don't log when you think you're done. Log when you're actually done.

3. **Compute the ratio.** Actual ÷ estimate. A ratio above 1.0 means you were optimistic. Below 1.0 means you were pessimistic (rare, but it happens). 

4. **Write a one-line note.** What drove the gap? "Found an undocumented API quirk." "Scope widened during review." "Dependency was blocked for a day." "Came in under because task was familiar." This note is what turns a ratio into a lesson.

5. **After eight to twelve completed tasks, do a calibration review.** Look at the full table. Ask:
   - What is the median ratio? If it's consistently above 1.0, you have systematic optimism.
   - Which categories of work have the highest ratios? (Integration? New areas? Bug fixes?)
   - Which ratios have notes indicating unknowns you couldn't have anticipated vs. knowable things you missed?
   - What is the spread? Wide spread = widen your ranges. Narrow spread = your ranges may already be reasonable.

6. **Identify the systematic bias.** Write down: "I am reliably optimistic on [category] by about [rough multiplier]." This is your correction for next time.

7. **Apply the correction on the next estimate.** When estimating a task in your identified high-bias category, multiply your inside-view estimate by the correction factor. When estimating a high-noise category, widen the range.

8. **Track whether the correction helped.** After another eight to twelve tasks, run the review again. Is the median ratio moving toward 1.0? Is the spread narrowing? This is how you know the calibration is working.

9. **Repeat.** Calibration is not a one-time fix. Work changes. Technology changes. Team composition changes. Your biases evolve. The loop runs indefinitely.

---

## Produce the artifact

```
## Estimate-vs-Actual Tracking Table

| # | Task | Estimate | Actual | Ratio | Note |
|---|------|----------|--------|-------|------|
| 1 | [task name] | [e.g. 4h] | [e.g. 7h] | [1.75] | [one-line reason for gap] |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |

---

## Calibration Note (fill in after 8–12 entries)

**Median ratio (this period):** ___
(above 1.0 = systematically optimistic; below 1.0 = systematically pessimistic)

**Spread:**
- Tightest ratios (most predictable tasks): ___
- Widest ratios (most unpredictable tasks): ___

**Systematic bias identified:**
I am reliably optimistic on: ___
Typical ratio in that category: ___
Correction to apply next time: multiply raw estimate by ___

**Where ranges need widening:**
The following categories have high noise (wide spread), so I should widen best-to-worst ranges:
- ___

**What drove the worst gaps this period:**
1. ___
2. ___

**What this changes about how I estimate next time:**
- ___

---

## Notes on data hygiene

- Log the estimate BEFORE starting the task.
- Log the actual when the task is truly done (reviewed, merged, done-done).
- Do not adjust or rationalize the estimate retroactively.
- The goal of this table is calibration, not accountability. 
  Data that punishes people stops being honest. Use it for learning only.
```

---

## Pitfalls

**Pitfall 1: No tracking at all**
The tell: you have a strong sense that "we always underestimate integration work" but when pressed, you can't say by how much. Your corrections are vibes, not data.
Fix: Start a tracking table today. It doesn't need to be a formal system. A shared spreadsheet, a text file, a note in your project wiki — the format is irrelevant. What matters is that there's a record. Eight to twelve entries gives you enough to find the first pattern.

**Pitfall 2: Blame culture killing the data**
The tell: ratios are being tracked, but engineers always estimate a comfortable buffer. Nobody turns in a ratio above 1.5 because the last person who did had an uncomfortable conversation with their manager. Estimates are anchored to what people are willing to be held to.
Fix: Make explicit that the tracking data is a team calibration tool, not a performance metric. The review question is "what patterns can we learn from?" not "who was off?" If the culture doesn't support this, tracking will actively make things worse — inflate estimates, poison the data, create the illusion of accountability while accuracy degrades.

**Pitfall 3: Chasing accuracy instead of calibration**
The tell: the team celebrates when estimates are exact ("nailed it, two days, came in at two days!") and feels shame when they're off, even when the range was honest. The goal has been framed as hit-the-number rather than reliable-ranges.
Fix: Reframe the goal explicitly. A two-day estimate that comes in at two days might have been a lucky bullseye on a task that genuinely had a range of one to four days. An honest range estimate of "one to three days, most likely two" is more valuable even if it comes in at three days. Track whether your stated confidence levels hold, not whether you got lucky on point estimates.

**Pitfall 4: Over-heavy tracking**
The tell: the tracking system requires updating multiple tools, writing a detailed post-mortem after every task, filling out a retrospective template, and presenting at a weekly calibration meeting. Nobody does it consistently because the overhead is too high. The system is thorough in theory and empty in practice.
Fix: Strip to the minimum. Five fields per task, a periodic review, a calibration note. If it takes more than two minutes to log a task, reduce the friction. A lightweight system that's actually used beats a rigorous system that isn't.

**Pitfall 5: Ignoring systematic bias in favor of blaming surprises**
The tell: every time there's a large gap, it's explained as "there was an unexpected dependency" or "this was just harder than it looked." These explanations are always local and always one-off. Nobody notices that the category of tasks generating surprises is consistently the same category.
Fix: When you review the table, deliberately group by task type. If your "unexpected dependency" tasks are mostly integration work, the surprise isn't random — it's a feature of how you estimate integration work. Name the category, own the systematic bias, apply the correction.

**Pitfall 6: Treating noise as correctable bias**
The tell: ratios vary wildly — 0.6, 2.8, 1.1, 3.2, 0.9, 2.0 — and you conclude you need to get much better at estimation. You try to find the pattern. You start adding complex correction factors. The ratios stay noisy.
Fix: Some spread is irreducible. If a category of work has genuine unknowns — the kind that can't be surfaced until you're in the middle of the task — the right response is wider ranges, not tighter point estimates. Accept the noise. Build it into your range. Stop trying to eliminate irreducible uncertainty through effort.

---

## Terms used

- **Actuals** — the real time (or cost, or effort) a task consumed, measured after completion. The ground truth your estimates are compared against.

- **Calibration** — the property of a forecaster whose stated confidence levels are accurate. A well-calibrated forecaster who says "eighty percent confident" is right about eighty percent of the time, over many predictions.

- **Estimation ratio** — actual ÷ estimate for a completed task. A ratio above 1.0 means you were optimistic; below 1.0 means you were pessimistic. The distribution of ratios across many tasks reveals your bias and noise characteristics.

- **Estimate-vs-actual tracking** — the practice of recording both the pre-task estimate and the post-task actual for completed work, so that patterns and corrections can be identified.

- **Systematic bias** — a consistent directional error in estimates. "I reliably underestimate integration tasks by about fifty percent" is a systematic bias. It is correctable by applying a multiplier to raw estimates in that category.

- **Random noise** — scatter in estimation ratios that has no consistent direction or pattern. Caused by genuinely unpredictable variation in the work. Not correctable through better point estimates, but addressable by widening ranges.

- **Well-calibrated forecaster** — a forecaster whose stated probabilities or confidence levels correspond to actual frequencies over a large number of forecasts. Being right eighty percent of the time when you say eighty percent confident.

- **Outside view** — estimating by looking at how similar work has actually gone in the past, rather than building up from the details of the current task. The antidote to the planning fallacy. Your estimate-vs-actual table is your outside view.

- **Inside view** — estimating by decomposing the current task and thinking through how you'd execute it. Subject to the planning fallacy: you focus on the plan and ignore the base rate.

- **Planning fallacy** — the consistent human tendency to underestimate how long tasks will take by focusing on the optimistic plan rather than historical base rates. Corrected by outside-view reference data.

- **Reference-class forecasting** — deliberately anchoring an estimate on the actual outcomes of past similar work (the reference class). Your ratio table provides the reference class for your own future estimates.

- **Reference class** — the body of past comparable work whose outcomes you use as a base rate when estimating a new task.

- **Point estimate** — a single number given as an estimate ("three days"). Vulnerable to overconfidence and doesn't communicate uncertainty.

- **Range estimate** — a best-case to worst-case spread, often with a most-likely central value. Communicates uncertainty explicitly.

- **Three-point estimate** — best case, most likely case, and worst case. The three points together describe the distribution better than any single number.

- **Optimism bias** — the tendency to expect that things will go according to plan and to underweight the likelihood of complications. A root cause of systematic under-estimation, especially in early project phases.

- **Shoot-the-messenger** — the dynamic where delivering bad news (including honest estimates of difficult work, or disclosing when estimates are tracking to overrun) results in negative consequences for the person who raised the flag. Destroys calibration tracking data when it operates on estimation accuracy.

- **Incentive re-engineering** — changing the reward and penalty structure so that honest forecasting is rewarded and sandbagging or heroic commitments are discouraged. A prerequisite for effective calibration tracking at the team level.

- **Estimation cadence** — a recurring rhythm for producing, reviewing, and recalibrating estimates. The periodic review of the ratio table is one element of an estimation cadence.

- **Scope cut** — reducing the planned feature set in order to hit a deadline. A legitimate project management option; often appears as the resolution when estimates-vs-actuals show that the original plan isn't achievable.

- **Slippage** — the gap between an expected completion date and the actual completion date; also, the act of falling behind schedule. Slippage discovered through tracking actuals becomes visible early enough to act on.

---

## Going deeper

**Read:**
The calibration concept in this lesson is closely related to the literature on forecasting and epistemic humility. Philip Tetlock's work on forecasting accuracy (described in accessible form in popular books on superforecasting) explores what distinguishes well-calibrated forecasters from overconfident ones — the core insight is that calibration is trainable, and the training method is exactly what this lesson describes: keep score, review, adjust.

For the systematic bias piece, explore any writing on the planning fallacy and outside-view estimation. Daniel Kahneman's explanation of the inside/outside view distinction is the clearest framing for why we underestimate repeatedly despite knowing we underestimate.

For the blame-culture dynamic, any literature on psychological safety in engineering teams will reinforce the structural argument: honest data requires a safe environment for honest reporting.

**Practice:**
Start a tracking table this week for every task larger than a couple of hours. Don't wait for a system or a process change. A text file works. Log the estimate before starting, the actual when done, and one line of note.

After ten completed tasks, do your first calibration review. Write the calibration note from the artifact template. Notice the median ratio. Notice the categories with the highest ratios. Apply the correction on the next estimate in that category.

Run the loop for a full project cycle. At the end, compare your later-cycle ratios to your early-cycle ratios. If the median is moving toward 1.0 and the spread is narrowing, the calibration is working.

**Bridge to Rung 10:**
What you've built in this lesson is a personal calibration loop. You know how to track, review, and correct your own forecasts. Over time, that personal discipline will make you significantly more reliable as an estimator.

But a personal habit doesn't survive team turnover, org change, or the pressures that routinely suspend good practices when deadlines intensify. Rung 10 is about making this loop — and the vocabulary, cadence, incentives, and norms that sustain it — a team-level capability rather than a personal one. It asks: what does the organization need to look like so that calibration tracking is the default, even for engineers who've never thought about it? How do you design the incentives so that honest estimates are rewarded and sandbagging isn't? How do you run a calibration retrospective that a whole team participates in? And when estimates still aren't believed despite improving accuracy — why does that happen, and what do you do about it?

Your personal calibration loop is the foundation. Rung 10 is the architecture that makes it institutional.
