# L06 — Estimation Techniques and Their Failure Modes: Pick the Right Tool, Know How It Breaks

> **Four people estimate the same feature four ways and get four different numbers — and every one of them is using a legitimate technique**: the question is which tool fits this situation, what each one systematically gets wrong, and how to correct for the optimism that poisons all of them.

**Tier:** Intermediate  ·  **Lesson handle:** One feature estimated two different ways, the two numbers compared, and a note on which is trusted more and which failure mode is most live here.

---

## Intuition

Imagine you need to estimate how long a road trip will take. You have four friends give you their gut reads.

The first friend says: "I drove to that same city two summers ago and it took me six hours." That is analogy estimation. She is borrowing a past data point and transplanting it onto the current situation. Fast, grounded, and instantly credible — until you notice she drove in October and you are going in July, through a different corridor, in a car that needs a longer fuel stop every three hours.

The second friend pulls up a map and starts adding legs. "It is ninety miles to the first junction, then sixty to the state border, then another forty to downtown, plus two fuel stops at fifteen minutes each, and probably lunch." He sums the pieces. That is bottom-up estimation. More thorough than the first friend, and more accurate if the breakdown is complete — but he forgot that the last twenty miles are through downtown at 5 PM, and he has never driven that stretch.

The third friend says: "I have done a bunch of road trips. This one feels like a medium trip. Not as long as the beach trip, shorter than the mountain one." She is sizing it relative to known references. That is relative sizing. She is not pretending to know the hour count; she is placing it in a ranked order. The weakness is that her mental scale of "medium" may be completely different from yours, and it drifts over time as her reference set of past trips changes.

The fourth friend opens a travel forum and looks up what people who drove that exact route, at that time of year, in that type of car, actually reported. "Trips like this have historically taken seven to nine hours when you account for summer traffic." That is reference-class forecasting — the outside view. She is ignoring her inside story about why your trip will be special and anchoring instead on how this class of trip has actually gone for the general population. It is the most uncomfortable technique because it tells you to stop trusting your own narrative, but it is also the most reliably accurate one.

Four techniques. Four numbers. None of them is "the" method. The craft is knowing which one to reach for, which blind spot each one carries, and how to cross-check them against each other to get to a number you can actually defend.

---

## What's Actually Happening

### The four techniques as a spectrum from inside view to outside view

All estimation techniques sit on a spectrum. At one end is the pure inside view: you look at the specific work in front of you, your specific plan, your specific team, and you reason from the inside out. At the other end is the pure outside view: you ignore the specifics and ask how things like this have typically gone for people who were not you.

Inside-view techniques (analogy, bottom-up) are intuitive and feel precise. They let you reason about your situation's particulars. But they are systematically biased toward optimism because you are reasoning from your best-case mental model of the work, not from the distribution of how that work has actually gone in practice.

Outside-view techniques (reference-class forecasting) are uncomfortable and feel imprecise. They force you to say "I am not special" and anchor to a historical base rate. But they are more accurate on average precisely because they do not let your inside narrative override reality.

Relative sizing (story points, t-shirt sizes) lives somewhere in the middle. It is inside-view in the sense that you are reasoning about the specific feature, but it borrows a calibration from your team's actual past delivery patterns — which gives it a partial outside-view anchor.

The practical move is this: use an inside-view technique to do the work of understanding the feature, then sanity-check against the outside view before you report a number.

---

### Analogy estimation

Analogy estimation means finding a past piece of work that is similar to the current one and borrowing its actual duration as a starting point, then adjusting for the known differences.

The technique is fast and grounded. Because it anchors to something that actually happened, it sidesteps the blank-canvas optimism of pure imagination. When you say "this is basically the same as the auth module we built in Q2," you are implicitly loading all the messy reality of that Q2 work — the back-and-forth with design, the edge cases that surprised you, the code review cycles.

The failure mode is false analogy: the two things look similar on the surface but differ in exactly the dimension that determines how hard they are. The auth module you built in Q2 used a library you knew cold; the new one requires OAuth with a third-party provider you have never integrated. On the surface: "both are auth." In practice: one is familiar execution of known code and the other is a spike into unfamiliar territory. If you do not identify the dimension of difference, the analogy estimate will be wrong by a factor that feels inexplicable afterward.

The correction is to ask explicitly: "In what dimension does past-work differ from current-work that would change the estimate?" Write down the answer. If the dimension is significant — unfamiliar technology, different scale, a stakeholder with different review habits — adjust the estimate or flag that the analogy is weak.

A secondary failure mode: you anchor to the most memorable past project rather than the most representative one. If your most salient analogue was the one that went unusually smoothly, you will produce an optimistic estimate. This is a variant of the planning fallacy: you are sampling the distribution of past experience from the upside tail.

---

### Bottom-up estimation

Bottom-up estimation means decomposing the feature into the smallest tasks you can enumerate, estimating each task, and summing them. If the decomposition is complete and the task estimates are accurate, the sum is accurate.

The technique earns its precision from specificity. When you have listed every subtask, you have forced yourself to think through the work concretely. The act of decomposition often surfaces work that would otherwise have been invisible — it is a forcing function for thinking rather than assuming.

The failure modes are systematic and persistent.

**Integration glue.** Each task estimate covers that task in isolation, but tasks must be joined together. The code for feature A has to actually work with the data layer built in task B, and that integration surface is its own work. Bottom-up estimates consistently undercount the glue because the glue does not naturally appear on any task's list — it lives in the gap between tasks. The experienced estimator explicitly adds integration tasks to the breakdown; the inexperienced one adds them to none and discovers them in week three.

**The completeness problem.** A bottom-up estimate is exactly as good as the completeness of the breakdown. If you forget to enumerate writing the migration script, updating the documentation, cross-browser testing, or a round of stakeholder review, those things do not exist in your estimate — but they will exist in reality. The breakdown feels complete because it feels complete; there is no signal telling you what you missed.

**The happy-path breakdown.** Most decompositions describe the happy path: "implement the API endpoint, write the unit tests, integrate with the frontend." They do not decompose the unhappy paths: "investigate why the endpoint returns 500 intermittently in staging, fix the race condition, update the tests to cover the edge case." Unhappy-path work is real work. It is just invisible until it happens.

**Summation bias.** Even if each individual task estimate is unbiased, people tend to round each one up slightly. When you sum fifty tasks each rounded up by ten percent, the sum is materially higher than the true expected duration. This is the opposite of the integration-glue problem; they partially cancel, but you should be aware of both.

The correction for bottom-up: after completing your decomposition, run a final pass asking "what invisible work am I about to discover?" Add those categories explicitly: integration, review cycles, bug investigation, deployment, runbook updates. This does not make the estimate perfect, but it reduces the most systematic omissions.

---

### Relative sizing: story points and t-shirt sizes

Relative sizing deliberately avoids translating effort into time units. Instead of saying "this will take three days," you say "this is a medium — bigger than the last checkout-page fix, smaller than the user-profile redesign." The team calibrates its scale against a shared set of past work items.

The strength of this technique is that it resists false precision. Hours and days feel concrete, which encourages people to commit to them as if they were fact. "Medium" communicates appropriate uncertainty while still enabling prioritization and planning. Teams that use relative sizing often discover that their estimates are more stable over time because they are not pretending to predict calendar time — they are expressing relative complexity.

The technique also enables a team to derive velocity: by tracking how many points of sized work actually complete per sprint, the team gets an empirical feedback signal rather than a theoretical one. The points themselves never meant "this many hours" — the historical delivery rate does the conversion.

The failure modes are real and worth naming carefully.

**Baseline drift.** A "medium" means something only relative to the items the team has previously called medium. As team composition changes, as the codebase matures (in either direction — sometimes it gets cleaner, often it gets more entangled), and as the nature of the work shifts, what a medium means drifts. If you have not re-calibrated against a stable reference item in months, your mediums from six months ago and your mediums today may not be comparable.

**Cross-team meaninglessness.** A five-point story on your team is not comparable to a five-point story on another team. Different codebases, different standards, different paces. This matters the moment someone tries to compare team velocity or derive deadlines from one team's point scale for planning that spans multiple teams. Points do not travel. Do not let them be used as if they do.

**The points-to-hours trap.** The moment someone asks "how many hours is a five-point story?", the technique starts to collapse. The answer is "we don't know, and that's the point." Points express relative complexity; calendar time is derived from observed velocity. If you try to fix a conversion rate — "we treat one point as half a day" — you have turned a useful qualitative scale into a false-precision number while keeping none of the benefits of either approach.

**Anchoring on the loudest voice.** In a sizing session, the first person to reveal a number can anchor the rest of the group. If the most senior developer says "medium" before others have thought it through, the group may converge on medium not because they independently assessed it but because they anchored to that first signal. Techniques like planning poker (everyone reveals simultaneously) exist specifically to counteract this.

For this guide: story points and t-shirt sizes are treated qualitatively. No fabricated conversion rates, no invented velocity numbers. The value is in the relative ordering, the team conversation, and the delivery-rate feedback loop — not in treating the number as a day count.

---

### Reference-class forecasting: the outside view

Reference-class forecasting is the practice of stepping outside your specific project and asking: for a class of work like this one — same type, similar size, similar context — what has the historical distribution of outcomes actually looked like?

The key move is choosing the reference class carefully. Too narrow (only past projects in your exact codebase, in your exact quarter) and you have too few data points for the distribution to be meaningful. Too broad (all software projects ever) and the class is so heterogeneous that the distribution tells you little about your specific situation. The craft is landing on a class that is recognizably similar to your current work while being large enough to have statistical meaning.

The technique does not require a formal database. It can be as simple as a team conversation: "Think about the last five times we built a feature of this type and complexity. How long did they actually take? What was the range? What was the median?" That informal reference class is still more accurate than an inside-view estimate constructed from scratch, because it is anchored to actuals rather than plans.

The discomfort of reference-class forecasting is its central virtue. It forces you to say: "I believe this time will be different, but historically, people building this type of thing also believed they were different, and on average they were not." That is hard to say out loud. It feels like a lack of confidence in your team or your plan. It is actually epistemic honesty.

The failure mode of reference-class forecasting is availability bias in the construction of the reference class. If you mentally sample only the projects you remember vividly — which tend to be the dramatic ones, either unusually fast or unusually slow — your informal reference class is biased. The correction is to try to enumerate more systematically: not "the projects I can think of right now" but "the last N projects of this type, regardless of whether they were notable."

A second failure mode is resisting the outside view when the inside view is more flattering, which leads directly to the planning fallacy.

---

### The planning fallacy: the common enemy

The planning fallacy is the documented, robust, cross-cultural human tendency to predict that our own future projects will go better than they actually do — and to do this even when we know that our past projects have routinely gone over time and over budget.

The key word is "own." People can accurately predict how long projects will take for other people. They consistently underestimate how long projects will take for themselves. This asymmetry is not stupidity. It is the natural result of using the inside view: when you imagine your own project, you simulate the smooth execution of your plan. You do not spontaneously generate the off-nominal scenarios — the design review that requires three rounds instead of one, the dependency that turns out to be in a worse state than expected, the illness that takes a key contributor offline for a week.

The planning fallacy is not corrected by trying harder to be accurate. It is corrected by anchoring to the outside view and not allowing your inside narrative about why this time is different to override that anchor. If your reference class says that features of this type typically take twice as long as the initial inside-view estimate, then your estimate should be twice as long — not "twice as long for other teams, but we're different." The whole point is that you are not as different as you feel.

Every estimation technique described in this lesson is vulnerable to the planning fallacy because every technique involves the estimator's own reasoning about their own work. Analogy estimation is biased toward the best-case analogue. Bottom-up estimates omit friction. Relative sizing anchors to the idealized version of past work rather than the actual delivery experience. The planning fallacy runs beneath all of them like an underground current, pulling every number optimistic.

The outside view is the most direct correction. It is not a perfect correction — the planning fallacy is persistent — but it is the most reliable one available.

---

### The spectrum: inside view to outside view

Think of it as a dial with three positions.

At the pure inside-view end: you reason from your plan, your team, your codebase. You are telling a story about how the work will go. This story is coherent and specific and feels accurate. It is systematically optimistic.

In the middle: you use inside-view techniques to understand the work, then explicitly ask "how does this compare to past work of this type?" You are blending the specificity of the inside view with a partial outside-view correction. This is where most well-run estimation conversations land.

At the pure outside-view end: you ignore the specifics almost entirely and anchor to base rates. This is most useful as a sanity check — "even if our plan is sound, projects of this type have historically taken X; does our estimate pass that test?" If it is far below the historical base rate, you need a credible explanation for why, not just the assertion that you are different.

The advice is not to abandon the inside view — understanding the specific work is genuinely informative. The advice is to ensure that the outside view always gets a seat at the table and that you require a real argument to override it rather than letting it be silently overridden by optimism.

---

## The Workflow (copy this)

1. **State the feature clearly before touching any technique.** Write one sentence saying what the feature does, who it is for, and what done means. You cannot estimate what you have not understood; this step is not ceremonial.

2. **Pick your primary technique based on what you know.** If you have a close past analogue, start with analogy. If the feature is complex enough that you need to understand the pieces before you can assess the whole, start with bottom-up. If your team has a sizing calibration and the feature fits that vocabulary, start with relative sizing. Whichever you pick, use it fully — do not half-apply it.

3. **Cross-check with a second technique.** Apply a different technique and note the number it produces. The purpose of the cross-check is not to average the two numbers; it is to surface where they diverge and ask why. Divergence is information. If your analogy estimate says two weeks and your bottom-up says five weeks, that gap is telling you something — probably that your analogue is not as close as it seemed, or that your breakdown revealed work the analogy hid.

4. **Name the failure mode you are most exposed to.** Which of this technique's specific weaknesses is most likely to bite you here? False analogy? Integration glue? Baseline drift? Points-to-hours confusion? Write it down. Naming it makes it visible and actionable; leaving it unnamed means it stays as unexamined optimism.

5. **Apply the outside-view check.** Ask: for work of this type and size, what has the actual delivery history looked like? Your own team's history is the most relevant reference class. If your estimate is materially below that base rate, you need a specific reason — not a general assertion that this time is different.

6. **Correct for optimism explicitly.** If your inside-view estimate is below the outside-view anchor and you do not have a compelling specific reason why this case is different, adjust toward the outside view. Write down that adjustment and why you made it. This record is useful both for communication and for your own calibration later.

7. **Report the estimate with technique and failure mode attached.** Do not deliver a number alone. Deliver: "We estimated this with bottom-up; our primary risk is integration glue that we may have undercounted; the cross-check with analogy came in lower, but the analogy is imperfect because of the third-party OAuth dependency."

---

## Produce the Artifact

The lesson handle is: one feature estimated two different ways, the two numbers compared, and a note on which is trusted more and which failure mode is most live here.

Use this template:

```
TECHNIQUE COMPARISON — [Feature Name]
Dated: [YYYY-MM-DD]
Author: [You]

FEATURE STATEMENT
One sentence: what it does, who it is for, what done means.
---

TECHNIQUE 1: [Analogy / Bottom-Up / Relative Sizing / Reference-Class]

Inputs used:
  - [Describe what you used: past project, breakdown, comparison items, historical data]

Estimate produced:
  - [Number, range, or size]

Key assumptions:
  - [List 2-3 assumptions this estimate rests on]

Primary failure mode for this technique here:
  - [Be specific to this situation, not generic]

---

TECHNIQUE 2: [A different technique]

Inputs used:
  - [Describe what you used]

Estimate produced:
  - [Number, range, or size]

Key assumptions:
  - [List 2-3 assumptions]

Primary failure mode for this technique here:
  - [Be specific to this situation]

---

COMPARISON

Technique 1 says: [X]
Technique 2 says: [Y]
Gap: [Z — describe direction and magnitude]

Why they differ:
  - [Your explanation for the divergence]

Which number is trusted more:
  - [Name the technique and explain why — more complete breakdown? closer analogue? better outside-view anchor?]

Outside-view check:
  - Reference class used: [describe the historical comparison set]
  - What the reference class says: [base rate or range]
  - Does our trusted estimate pass this check? [Yes / No / Marginal]
  - If no or marginal: what specific reason do we have to believe we are different?

Optimism correction applied:
  - [Yes / No — if yes, describe what you adjusted and why]

FINAL ESTIMATE GOING FORWARD
[The number or range you will report, which technique it is grounded in, and what the known failure mode is]
```

Fill this out fully for the feature you are estimating. The comparison is the artifact; do not just produce a number.

---

## Pitfalls

**Pitfall 1: Technique dogmatism — "we only use story points" or "we only estimate in hours."**
The tell: a team (or an individual) applies the same technique to every estimation problem regardless of context. A team that exclusively uses story points for features that have no useful historical baseline is flying blind. A team that insists on bottom-up breakdowns for a quick exploratory spike is applying more rigor than the situation warrants.
Fix: explicitly choose the technique based on what you know and what the situation calls for. The technique serves the estimate; the estimate serves the decision. When the situation changes, the technique should too.

**Pitfall 2: False analogy — "it is basically the same as X."**
The tell: the analogue is chosen based on surface similarity (both are API endpoints, both touch the payments module) without examining whether the dimensions that determine difficulty are actually similar.
Fix: for every analogy, ask "in what way does the current feature differ from the analogue in a dimension that affects effort?" Write the answer before accepting the estimate. If you cannot articulate a meaningful similarity in the hard dimensions, the analogy is decorative.

**Pitfall 3: Naive bottom-up — a complete-looking breakdown with invisible work missing.**
The tell: the breakdown lists the obvious development tasks but omits integration work, edge-case handling, review cycles, migration scripts, runbook updates, or any work that does not fit cleanly into a development sub-task.
Fix: after completing your breakdown, run a deliberate pass asking "what categories of work am I about to discover that I did not enumerate?" Common categories: integration glue, error handling, documentation, cross-team coordination, deployment, post-launch monitoring. Add them explicitly even if the estimates for them are rough.

**Pitfall 4: Treating story points as hours.**
The tell: someone asks "how many days is a five-point story?" and instead of the answer being "we derive that from our observed delivery rate," the answer is a fixed conversion. "We treat one point as about four hours" effectively destroys the technique while keeping its vocabulary.
Fix: points express relative complexity. Calendar time comes from observed team velocity — how many points of sized work the team actually completes per sprint. The conversion is empirical and team-specific, not a constant. If someone asks you to convert points to hours, the correct response is "we cannot do that directly; here is how we derive calendar time from our velocity."

**Pitfall 5: Ignoring the planning fallacy — "that is other teams; we are different."**
The tell: the reference-class base rate suggests significantly more time than the inside-view estimate, and the response is to dismiss the outside view rather than examine the inside view. The reasoning goes "yes, other teams have overrun on work like this, but we have a stronger plan / better engineers / a simpler scope." This is the planning fallacy asserting itself in real time.
Fix: treat the reference class as a prior that requires a specific argument to override — not a general assertion of superiority. Write down exactly why this case is different. If you cannot write a specific, concrete reason, do not override the prior.

**Pitfall 6: Using relative sizing across teams or across time without re-calibration.**
The tell: points from one team are compared to points from another team in a planning session, or a velocity from eight months ago is used to forecast without asking whether the team or work type has changed.
Fix: points are meaningful only within a team's own calibration, and only while that calibration remains stable. Re-calibrate against a fixed reference item periodically. When work type shifts significantly, the calibration may need to restart. Never use another team's point scale for your planning.

---

## Terms Used

- **Analogy estimation**: estimating the current work by finding a past piece of work that is similar and borrowing its actual outcome as a starting point, adjusted for known differences.

- **Bottom-up estimation**: decomposing the work into the smallest enumerable tasks, estimating each task, and summing to a total. Accurate when the decomposition is complete; systematically undercounts integration glue and invisible work.

- **Relative sizing**: expressing estimates as a relative scale (story points, t-shirt sizes) anchored to a team's own past work rather than as absolute time units. Avoids false precision; meaningless across teams or without re-calibration.

- **Story points**: a unit of relative sizing used in many agile practices. Points express complexity relative to other items the team has sized; they are not a time unit and should not be converted to hours by a fixed rate.

- **T-shirt sizing**: a relative sizing technique using labels (XS, S, M, L, XL) rather than numbers. Communicates approximate scale without implying precision. Commonly used for high-level roadmap estimation.

- **Reference-class forecasting**: estimating the current work by identifying a class of historically similar work and anchoring to the observed distribution of outcomes for that class, rather than reasoning solely from inside the current project.

- **Reference class**: the set of past projects or work items used as the historical comparison group in reference-class forecasting. Should be similar to the current work in the dimensions that determine difficulty.

- **Outside view**: the perspective of asking how work like this has typically gone, ignoring the specifics of the current plan. More accurate on average than the inside view because it is anchored to actuals rather than idealized plans.

- **Inside view**: the perspective of reasoning from the specific details of the current project — this team, this codebase, this plan. Intuitive and specific; systematically optimistic because it simulates the smooth execution of the plan.

- **Planning fallacy**: the documented tendency for people to predict that their own future projects will go better than similar past projects actually went, even when they are aware of that historical track record. Corrected by anchoring to the outside view.

- **Optimism bias**: the broader tendency to overestimate favorable outcomes and underestimate time, cost, and difficulty. The planning fallacy is a specific expression of optimism bias applied to project planning.

- **Integration glue**: work required to connect separately developed pieces of a system — making component A actually work with component B in production. Consistently undercounted in bottom-up estimates because it lives between tasks rather than in any task.

- **Happy path**: the execution path where everything goes as intended. Estimates that only decompose the happy path omit the work of handling errors, edge cases, and unexpected scenarios.

- **Baseline drift**: in relative sizing, the gradual shift in what a given size label means as team composition, codebase complexity, or work type changes over time. Makes old velocity data unreliable without re-calibration.

- **False analogy**: the error of treating two pieces of work as similar for estimation purposes when they differ in exactly the dimension that determines how difficult they are.

- **Point estimate**: a single number given as an estimate, without a range or probability attached. Communicates false precision and obscures uncertainty.

- **Decomposition**: breaking a large unit of work into smaller, more estimable pieces. The foundation of bottom-up estimation and work breakdown.

- **Invisible work**: work that is real and that will consume time but that does not appear on the initial decomposition because it is not obviously part of the feature itself — documentation, review cycles, migration scripts, monitoring setup.

- **Velocity**: the rate at which a team actually completes sized work per unit of time, derived from observed delivery history. Used to convert relative sizes into calendar forecasts; team-specific and not transferable.

- **Precision vs. cost trade-off**: the recognition that more precise estimates require more investigation, which costs time and effort. The appropriate level of rigor should be matched to the size of the decision the estimate is informing.

- **Rigor matched to context**: the principle that estimation effort should be proportional to the stakes of the decision. A rough roadmap item warrants a t-shirt size; a commitment to a hard deadline warrants a detailed bottom-up with outside-view cross-check.

---

## Going Deeper

**Read:**
- Daniel Kahneman's treatment of the planning fallacy and the inside/outside view distinction — the underlying psychology of why estimation goes wrong. His thinking distinguishes between "the inside view" (reasoning from your specific case) and "the outside view" (anchoring to the reference class) in a way that is directly applicable to project work.
- Bent Flyvbjerg's research on reference-class forecasting in large projects — a systematic study of how often expert inside-view estimates underperform simple outside-view anchors.

**Practice:**
- Take the last three features your team completed. For each one, write down: what was the original estimate, what technique produced it, and what actually happened. This is the beginning of a personal reference class and the foundation of the calibration work in Rung 9.
- For your current in-flight or next feature, fill out the technique-comparison template fully before you report a number. Notice which parts of the template are uncomfortable to fill in — those discomforts are the failure modes asserting themselves.

**Bridge to Rung 7:**
You now have a technique for producing a number and a framework for cross-checking it. The next question is harder: what do you do with the uncertainty that remains after you have done all this work carefully? The answer is not to hide it inside your task estimates — per-task padding that is invisible to anyone else. The answer is an explicit project-level buffer, tied to named risks, that is visible and negotiable. Rung 7 is about the difference between sandbagging (hiding slack everywhere so you look good) and honest buffering (naming the uncertainty and holding it explicitly so the team can make real decisions). The same discipline that makes you apply the outside view rather than hoping to be the exception also makes you name the buffer rather than burying it.
