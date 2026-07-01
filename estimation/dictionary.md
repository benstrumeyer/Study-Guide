# Estimation & Work Breakdown — From Vague Feature to Credible Plan — Dictionary

Every term used across the ten lessons, defined in plain English and sorted roughly alphabetically.

---

- **Actuals**: The real time or effort recorded after work is complete. Actuals are the raw material for calibration — you compare them to your original estimates to discover whether you are systematically fast, slow, or well-calibrated.

- **Adding people to a late project**: The phenomenon, named by Fred Brooks, where assigning new developers to a schedule-slipping project makes it later, not earlier. New people consume existing team members' time through onboarding and coordination, adding communication overhead faster than they add capacity.

- **Analogy estimation**: Sizing a task by comparing it to a past task you remember well. You recall that "building the user profile page took two weeks" and reason that the new settings page is roughly similar, then adjust for known differences. Accuracy depends entirely on how similar the analogy actually is.

- **Baseline drift**: The gradual, unacknowledged expansion of a task's scope after the original estimate was made. Scope creeps in via small decisions and undiscussed requirements; the original estimate never gets revised; the gap between estimate and cost grows invisibly.

- **Best case**: The outcome if nearly everything goes right — no unexpected complications, dependencies arrive on time, and the work is at the simple end of the range. Best case is not "if I'm lucky"; it is the realistic lower bound if luck is ordinary.

- **Bottom-up estimation**: Building a total estimate by estimating every individual sub-task and summing them. More accurate than guessing the whole, because fine-grained tasks are easier to reason about, though it requires good decomposition first.

- **Buffer**: An explicit, named time reserve set aside at the project level to absorb risk. Unlike padding, buffer is visible, sized against specific named risks, and spent intentionally when those risks materialize.

- **Buy down uncertainty**: To invest effort in resolving an unknown before committing. Running a spike, a prototype, or a quick research session "buys down" the uncertainty that would otherwise force you to add a wide range or a large buffer.

- **Calibration**: The degree to which your stated confidence matches your actual accuracy. A well-calibrated forecaster who says "I'm 80% confident" is right about 80% of the time, not 95% or 50%. Calibration is measured over many estimates and improved through deliberate feedback loops.

- **Can-I-picture-the-steps test**: A practical check on whether a task is small enough to estimate. If you can mentally walk through the specific actions required to complete the task, it is probably well-scoped. If the steps are hazy, the task needs further decomposition.

- **Commitment**: A promise to deliver a specific outcome by a specific date. Unlike an estimate or forecast, a commitment carries accountability — the person making it accepts the consequences of missing it. Commitments should only be made on work that is understood well enough to estimate reliably.

- **Cone of uncertainty**: The observation that forecast accuracy improves as work progresses. Early in a project the range of possible outcomes is wide; as unknowns are resolved and scope is locked down, the cone narrows. Making a tight date commitment while still in the wide end of the cone is a common source of failure.

- **Contingency**: Reserved time or budget held against a specific identified risk, as distinct from buffer held against general uncertainty. "We have two days of contingency in case the third-party API integration is harder than expected" is contingency; a generic week added to feel safer is buffer.

- **Death-march commitment**: A deadline accepted under pressure that everyone privately knows is unachievable. The team attempts it anyway, burns out, ships late or under quality, and the estimate-trust relationship is damaged for future projects.

- **De-risking**: Any action that reduces the probability or impact of an identified risk before the main work begins. Running a spike, building a small proof of concept, or getting an explicit answer from a dependency owner are all forms of de-risking.

- **Decomposition**: The act of breaking a large, vague piece of work into smaller, more concrete pieces. Good decomposition produces tasks that can be estimated independently and that surface hidden work that the original description omitted.

- **Double-counting buffer**: The mistake of adding padding to individual tasks and then adding a project-level buffer on top of those already-padded tasks. The result is excessive total reserve, which destroys schedule credibility and invites Parkinson's Law.

- **Estimate**: An honest, probabilistic statement about how long work will take or how much it will cost, based on available information and stated uncertainty. An estimate is not a promise; it is your best current belief, subject to revision as new information arrives.

- **Estimate-vs-actual tracking**: The practice of recording both your pre-work estimate and the post-work actual for every task, then comparing them. The resulting dataset reveals systematic bias, identifies which task types you habitually under- or over-estimate, and gives you raw material for recalibration.

- **Estimation cadence**: A team's regular rhythm of creating, reviewing, and updating estimates — for example, estimating at sprint planning, reviewing mid-sprint, and doing a retrospective comparison after delivery. Cadence makes estimation a continuous habit rather than a one-time event.

- **Estimation ratio**: The ratio of actual time to estimated time for a completed task or project. A ratio above 1.0 means the work took longer than estimated; a ratio below 1.0 means it came in under. Tracking ratios over many tasks reveals your personal or team-level calibration pattern.

- **Fat tail**: A probability distribution in which extreme outcomes (much longer than expected) are more likely than a normal distribution would suggest. Software tasks often have fat right tails — they rarely finish far earlier than the most likely case, but they can take far longer. Recognizing fat-tailed tasks changes how you set the worst case.

- **Forecast**: A forward-looking statement about a future outcome, explicitly acknowledging uncertainty. A forecast is updated as new information arrives, whereas a commitment is a fixed promise. Good forecasters treat their forecasts as living documents, not declarations.

- **Happy path**: The flow through a feature where everything works as intended — valid input, no errors, no edge cases, dependencies behave. Happy-path work is usually what developers imagine when they first estimate a task, causing them to underestimate the unhappy paths.

- **Incentive re-engineering**: Changing the rewards and consequences a team faces so that honest, accurate estimates are safer to give than optimistic ones. If people are punished for missing estimates, they pad; if they are rewarded for hitting dates, they sandbag. Incentive re-engineering aligns organizational behavior with calibration goals.

- **Inside view**: Estimating by focusing on the specific details of the task at hand — the code you need to write, the people involved, the current plan. The inside view feels rich and concrete but systematically ignores the base rate of how similar tasks have gone historically, producing optimism bias.

- **Integration glue**: The code, configuration, and coordination work required to make a new component work correctly alongside existing systems. Integration glue is invisible in a feature description and is a leading cause of underestimation.

- **Invisible work**: Work that must be done but is not mentioned in the feature description and is easily forgotten during estimation. Examples include writing tests, updating documentation, code review, deployment, monitoring setup, and fixing edge cases discovered during QA.

- **Known-unknown**: A specific gap in your knowledge that you are aware of. "I don't know how the payment gateway handles partial refunds" is a known-unknown. Known-unknowns can be investigated; they are the target of spikes.

- **Knowable work**: Work that is unfamiliar or time-consuming but whose scope can be determined through a reasonable amount of investigation. Knowable work contrasts with genuinely uncertain work, where the outcome depends on factors that cannot be known in advance.

- **Lagging indicator**: A metric that tells you what has already happened. Task completion count, lines of code merged, and bugs closed are lagging indicators. They confirm past progress but do not warn you of upcoming problems until it is too late to course-correct easily.

- **Leading indicator**: A metric that signals what is about to happen before it fully materializes. A task stuck in "in progress" for three days, a spike that has consumed its budget without a conclusion, or a dependency with no response are leading indicators of slippage.

- **Most likely case**: The single outcome you would bet on if forced to pick one — the mode of your probability distribution, not the average. The most likely case is the center of your three-point estimate and the basis for your planning commitment.

- **Named risk**: A specific, identified threat to schedule or scope that has been written down, assigned a rough probability and impact, and used to justify a portion of the project buffer. Named risks make buffer defensible; un-named risks are why buffer looks like slack to stakeholders.

- **Ninety-percent-done trap**: The tendency for tasks to reach apparent near-completion quickly and then stall. The last ten percent of work often contains the hardest bugs, integration problems, and review cycles, yet progress signals ("it's almost done") give no warning. Treating "90% done" as equivalent to "one day left" is almost always wrong.

- **Optimism bias**: The well-documented human tendency to underestimate the time, cost, and difficulty of future work while overestimating the likelihood of success. Optimism bias is not a character flaw — it is a cognitive default. Countering it requires deliberate techniques such as reference-class forecasting and pre-mortems.

- **Outside view**: Estimating by first asking "how long do tasks like this typically take?" before examining the specifics of the current task. The outside view uses historical base rates to anchor the estimate and is a primary corrective for optimism bias.

- **Padding**: Hidden time added to an individual task estimate to create a private safety margin. Padding is invisible to the project, so it cannot be managed, traded, or removed when it becomes unnecessary. It also tends to be consumed by Parkinson's Law rather than banked as real savings.

- **Parkinson's Law**: The observation that work expands to fill the time available for its completion. When tasks are padded, the extra time tends to be spent rather than saved, because there is no external pressure to finish early. This is one reason project-level buffer outperforms per-task padding.

- **Planning fallacy**: The systematic underestimation of the time, cost, and risk of future actions, combined with overestimation of benefits, even when the estimator knows that similar past projects have overrun. The planning fallacy is a specific manifestation of optimism bias and the inside view.

- **Point estimate**: A single number given as the answer to "how long will this take?" — for example, "three days." Point estimates are easy to communicate but hide all information about uncertainty, making them dangerous when used for high-stakes commitments.

- **Precision vs. cost trade-off**: The recognition that more accurate estimates require more investigation, which itself costs time. A rough estimate costs minutes; a highly precise one may require a spike taking days. Good estimators match the precision of their estimate to the importance and risk of the decision it informs.

- **Probabilistic estimate**: An estimate expressed as a distribution of possible outcomes, often summarized as a range with associated confidence levels. "Two to five days, with five days covering ninety percent of scenarios" is a probabilistic estimate. It is more honest and more useful than a point estimate for planning purposes.

- **Range estimate**: An estimate expressed as a lower and upper bound — for example, "three to seven days." A range communicates uncertainty explicitly, though without specifying the shape of the distribution within the range.

- **Re-forecast**: A revised estimate made after new information changes your belief about the remaining work. A good re-forecast includes the revised completion date, the reason the original estimate was wrong, and options for responding. It is distinct from a silent slip.

- **Reference class**: The set of past projects or tasks that are genuinely similar to the one being estimated. Choosing the right reference class is the hardest part of reference-class forecasting — too narrow and you have no data; too broad and the comparison is meaningless.

- **Reference-class forecasting**: An estimation technique where you anchor on the actual outcomes of a reference class of similar past work before adjusting for the specifics of the current situation. It is the primary statistical corrective for optimism bias and the inside view.

- **Relative sizing**: Estimating tasks not in absolute units but relative to each other — "this task is twice as big as that one." Relative sizing sidesteps the difficulty of predicting absolute durations and is the foundation of story points and T-shirt sizing.

- **Rigor matched to context**: The principle that estimation effort should be proportional to the stakes and uncertainty of the decision. A throwaway prototype needs a rough guess; a six-month roadmap commitment needs systematic decomposition and reference-class review.

- **Right-sizing**: Splitting tasks that are too large to estimate reliably into smaller pieces, or combining tasks that are too trivially small to estimate individually. Right-sized tasks pass the can-I-picture-the-steps test and are typically completable within one to a few days.

- **Sandbagging**: Intentionally inflating an estimate to make it easier to hit — the opposite of optimism bias. Sandbagging destroys business trust, wastes capacity, and is usually motivated by an incentive environment that punishes misses more than it rewards efficiency.

- **Scope cut**: Removing features or requirements from a release to bring schedule back in line with reality. A scope cut is a legitimate and often correct response to slippage; it preserves quality and honesty at the cost of delivering less. It is the primary lever available once a project is in trouble.

- **Shoot-the-messenger**: The organizational dynamic in which the person who reports bad news (a late estimate, a discovered risk, a re-forecast) is penalized rather than thanked. Shoot-the-messenger cultures cause silent slips, sandbagging, and chronic underestimation because honesty is dangerous.

- **Silent slip**: A schedule overrun that a developer or team knows about internally but does not surface to stakeholders until the deadline has already passed. Silent slips are the worst kind because they eliminate options — scope cuts, re-prioritization, and resource decisions all require lead time.

- **Slip / Slippage**: Any situation in which a task or project is running later than its original estimate or commitment. Slippage is normal; the harm comes from discovering it late or hiding it.

- **Spike**: A time-boxed investigation whose purpose is to reduce a specific known-unknown enough to produce a better estimate. A spike has a fixed budget, a clear question it is trying to answer, and a deliverable that is a finding or a revised estimate — not working production code.

- **Story points**: A unit of relative effort used in agile teams, intentionally divorced from hours or days. A story-point estimate expresses size and complexity relative to a baseline story, not a prediction of calendar duration. Points become useful for forecasting only when correlated with a team's historical velocity.

- **Systematic bias**: A consistent directional error across many estimates — for example, always estimating 60% of actual time. Systematic bias is correctable by applying a multiplier based on historical ratios. It is distinct from random noise, which is not directional and cannot be corrected by a simple multiplier.

- **Random noise**: Estimation error that is unsystematic — sometimes you're high, sometimes low, with no predictable direction. Random noise reflects genuine uncertainty and can be reduced by better decomposition and more information, but not by calibration alone.

- **T-shirt sizing**: A relative sizing technique using labels (XS, S, M, L, XL) instead of numbers or hours. T-shirt sizing is fast, resists false precision, and works well for early backlog grooming where fine-grained estimates are not yet meaningful.

- **Target**: A date or outcome the business wants, derived from strategy, market windows, or stakeholder expectations. A target is external to the engineering estimate and may or may not be achievable given the actual scope. Confusing a target with an estimate or commitment is a frequent source of unhealthy pressure.

- **Three-point estimate**: An estimate expressed as three numbers — best case, most likely case, and worst case. Three-point estimates force the estimator to think about the distribution of outcomes rather than anchoring on a single number, and they make tail risk visible.

- **Time-box**: A fixed, non-extendable budget of time assigned to a task, especially a spike. A time-box prevents open-ended investigation from consuming more than its allocated share of the schedule. When the box expires, the work stops and a finding is reported whether or not the question is fully answered.

- **Uncertain work**: Work whose scope or approach cannot be determined in advance because it depends on discoveries made during execution. Uncertain work requires a spike before estimation, a wide range when forced to estimate early, or explicit acknowledgment that the estimate is a placeholder.

- **Unknown-unknown**: A risk or complexity you are not aware that you don't know — a gap in your knowledge you haven't yet discovered. Unknown-unknowns cannot be spiked directly, but they can be partially managed through techniques like pre-mortems, reference-class review, and building buffer for surprises.

- **Unhappy path**: Every flow through a feature where something goes wrong — invalid input, failed dependency, partial data, timeouts, permission errors. Unhappy paths are where the real work lives and where beginners most underestimate effort.

- **Velocity**: The average amount of work (often in story points) a team completes per iteration, measured over several past iterations. Velocity is useful for forecasting because it incorporates all the overhead, interruptions, and miscellaneous work that bottom-up estimates tend to omit.

- **Well-calibrated forecaster**: Someone whose stated confidence levels match their observed accuracy over many predictions. A well-calibrated forecaster is not necessarily always right — they are right at the rate they predict. Calibration is a skill built through deliberate tracking and feedback.

- **Work breakdown**: The document or structure that results from decomposing a feature into all its constituent tasks. A good work breakdown includes both the visible development work and the invisible work, and is detailed enough that each leaf task passes the can-I-picture-the-steps test.

- **Worst case**: The outcome if a meaningful number of things go wrong — dependencies slip, the approach hits a wall, edge cases multiply. Worst case is not "if everything fails catastrophically"; it is the realistic upper bound that covers roughly ninety percent of scenarios, leaving out only genuine disasters.
