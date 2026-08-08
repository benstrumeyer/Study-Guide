# L08 — Communicate Slippage Before the Deadline: Raise the Flag While There's Still Time

> **The cardinal sin of estimation is not being wrong — it is being silent about being wrong**: Track actuals continuously so the slip shows in the trend, then raise it the moment the range breaks — with a revised forecast, the specific cause, and a menu of options with trade-offs.

**Tier:** Advanced  ·  **Lesson handle:** A drafted slip-communication containing a revised range, a specific cause, and at least three options with trade-offs, plus the leading indicator that surfaced it early.

---

## Intuition

Imagine you are driving across a state you have never driven through before. You pulled up the route before leaving and the map said: six hours of highway, one fuel stop. You planned accordingly. You left with a full tank.

About two hours in, you glance at the fuel gauge and notice it is sitting at the halfway mark. That seems right — two hours of driving, half a tank gone. You keep going. An hour later you look again. The needle is at a quarter. That is faster than the math said it would go. Maybe there was more uphill than expected, maybe the headwind, maybe you were running at higher RPM. The exact cause does not matter yet. What matters is that the trend is telling you something: at this rate, you will not make your planned fuel stop. You have two options — stop at the next town in fifteen minutes even though it is slightly off-route, or watch the needle fall to empty somewhere on a highway with no exits for thirty miles.

The gauge itself does not make you late. The slip was already baked in the moment the road conditions changed. The gauge just made it visible while you still had options.

Now imagine a different driver — same car, same route, same conditions. But this driver does not look at the gauge. He checks it only when he arrives. He runs out of fuel forty miles from the stop he planned, on a stretch of highway with no cell signal, in the dark.

This is not a story about fuel. It is a story about actuals versus plan, tracked continuously, so that a trend surfaces before you are out of options. Every project has a fuel gauge. The question is whether you are watching it — and whether you are honest with yourself and your passengers about what it says.

---

## What's Actually Happening

### Why projects are always "on track" until suddenly they aren't

The most common pattern in project management is not a catastrophic failure. It is a long, quiet drift. Week after week, the status report says "on track." The standup says "making progress." Nobody raises a flag. Then, in the final week or days, it becomes apparent that the project is nowhere near done.

This pattern has a structural cause: most teams track completion, not rate. They know that Task A is done, Task B is in progress, and Task C hasn't started. They do not track how long Task B has actually been "in progress," whether that duration is consistent with the original estimate, or what the trend says about remaining tasks.

Completion-tracking is a lagging indicator. It tells you what happened. Trend-tracking — comparing actuals against the plan over time — is a leading indicator. It tells you where you are going. A lagging indicator tells you after you run dry. A leading indicator tells you while you can still fill up.

### The mechanics of tracking actuals

Tracking actuals does not mean surveillance. It does not mean asking people how many hours they spent on something every day, or building elaborate time-tracking dashboards. It means answering one question at a regular cadence: is the work moving at the rate the estimate assumed?

The simplest version of this is to look, once or twice a week, at tasks that were supposed to be done by now and are not. Not to assign blame — but to notice the trend. If two tasks in a row took longer than estimated, that is a signal. If a task has been "in progress" for twice as long as it was estimated, that is a signal. If the team has had to re-plan the same work item three times, that is a very loud signal.

The slightly more rigorous version is to compare actual time spent against estimated time, at the task level, as tasks complete. If you estimated ten hours and it took fourteen, your estimation ratio for that task is 1.4. If the last four completed tasks all have ratios above 1.2, the remaining estimates are probably also low by a similar factor. You do not need perfect precision here. You need enough signal to know whether the trend is inside the original range or outside it.

The goal of this tracking is specifically to make the re-forecast possible before the deadline — not after.

### The ninety-percent-done trap

There is a specific failure mode so common it has a name: the ninety-percent-done trap. A task is estimated at, say, five days. After four days, it is "ninety percent done." A week later, it is still ninety percent done. A week after that, still ninety percent. The last ten percent takes longer than the first ninety combined.

Why does this happen? Because the work that people call "ninety percent done" is often the happy path. The main functionality works. The code compiles. The demo looks good. What remains is the unhappy path: the edge cases, the error handling, the integration with the real system instead of the mock, the performance issue that only shows up under real data, the review feedback, the deployment configuration. These are the parts that were either not decomposed during planning (the invisible work from Rung 2) or were genuinely unknown at estimate time and never spiked (Rung 4).

The ninety-percent-done trap is a leading indicator with a distinctive shape: a task's status has not changed in an unusually long time relative to its original estimate. If a five-day task has been at "ninety percent" for six days, you are almost certainly looking at an unresolved unknown that was never surfaced. That unknown is eating your schedule right now.

Recognizing this pattern — and having the courage to call it out — is one of the core skills of this rung.

### Leading indicators versus lagging indicators

A **leading indicator** is a signal that predicts where you are going. A **lagging indicator** is a signal that confirms where you have been.

In the context of schedule tracking:

**Leading indicators of slippage** (you should be watching these):
- A task that has been "in progress" significantly longer than its estimate, especially one stuck at a suspiciously round completion percentage like "ninety percent" or "almost done."
- Scope that has grown since the estimate was made — new requirements added, edge cases discovered that weren't in the original decomposition, integration points that turned out to be more complex than assumed.
- Repeated re-planning of the same work — if the team has rescheduled the same task three times, the estimate was almost certainly wrong from the start.
- A team that is spending significant time on work that was not in the original plan — bug fixes from integration, rework from review, dealing with a third-party system that behaved unexpectedly.
- Unresolved dependencies that were assumed to be resolved by now.

**Lagging indicators of slippage** (these confirm what you should already know):
- The deadline passes and the work is not done.
- A retrospective reveals the project ran over.
- The stakeholder asks why the feature isn't in the release.

The entire lesson is about shifting your attention from lagging to leading indicators.

### When to flag a slip

The right moment to flag a slip is the moment the data says the original range no longer holds. Not when you are certain. Not when you have a perfectly polished revised forecast. The moment the trend says the range is broken.

This is uncomfortable for a structural reason: raising a slip early means raising it when you do not have complete information. You know the plan is in trouble, but you may not know exactly how much trouble, or exactly why, or exactly what the right response is. The temptation is to wait until you have more clarity — to do another week of tracking, to try to recover the schedule on your own, to "see how things develop."

This temptation is exactly what produces the silent slip. Each week you wait, the range of available options narrows. A slip flagged six weeks before a deadline leaves time to cut scope, to renegotiate a date, to bring in help if that's genuinely useful. A slip flagged two days before a deadline leaves time for almost nothing — just shock, disappointment, and a scramble.

The rule is: flag it when you see it. You do not need to have a solution ready. You need to show the data, state what you know, and present the options honestly.

```mermaid
flowchart TD
    T["Track actuals weekly"] --> D{"Leading indicator found?<br/>(stalled task, scope growth, re-plan)"}
    D -- No --> T
    D -- Yes --> R["Re-forecast now"]
    R --> A["Assemble revised range, cause, options"]
    A --> F["Raise flag with stakeholder promptly"]
    F --> C["Stakeholder chooses an option"]
```
*The only failure mode is skipping the loop back to the flag — waiting narrows every option that remains.*

### How to flag a slip well

Flagging a slip poorly is almost as bad as not flagging it. A poor flag sounds like this: "We're going to be late." Full stop. No cause, no revised forecast, no options.

This is bad for a practical reason: it leaves the stakeholder with no information to act on. They cannot choose a response if they do not know what responses exist. They cannot understand the cause if you have not explained it. They cannot judge the severity if you have not re-forecast.

A well-formed slip communication has three components.

**1. A revised forecast (a new range, not just "late").**

"We're going to be late" is not a forecast. A revised forecast says: given what we now know, the likely completion is between X and Y, with Z as the worst case. It should be in the same form as the original estimate — a range, not a point. If your original estimate was "three to five weeks," your revised forecast might be "five to seven weeks, with a tail to nine if the authentication integration hits the problems we're monitoring." This gives the stakeholder something to plan against.

**2. The cause — what differed from the estimate.**

The cause is not blame. It is an honest accounting of what the estimate assumed and how reality diverged. "We estimated three days for the payments integration based on the existing pattern from the shipping module. The payments provider's sandbox API has significant differences from their production API, and we discovered this two days in. That discovery itself is a new spike that wasn't in the original plan." That is a cause. It is specific. It points to a knowable unknown (Rung 3) that wasn't identified during the original estimate. It also implicitly suggests a learning — future integrations with external APIs should probably include a spike to validate the sandbox-to-production parity assumption.

**3. Options with trade-offs.**

The moment you raise a flag, you become responsible for having thought about what can actually be done. This is not the stakeholder's job. They may make the final call, but the person closest to the work is in the best position to lay out the menu. The standard options are:

- **Cut scope.** Remove or defer features or requirements that are not load-bearing for the immediate release. This is usually the fastest and cleanest option. The trade-off is that some capability the stakeholder expected will not be in this release. Be specific: "We could defer the export functionality entirely. That recovers about four days and gets us back inside the original range."

- **Extend the date.** Accept that more time is needed and renegotiate the deadline. Be honest about how much time. Give the revised range, not just "a few more weeks." The trade-off is the downstream cost of the delayed release — other work blocked on it, customer commitments, business timing.

- **Add people.** Bring in additional capacity. This option comes with an honest caveat that many teams leave out: adding people to a late project often slows it down in the short term. Onboarding takes time. The existing team has to split attention between doing work and bringing new people up to speed. Integration becomes more complex. The option is real and sometimes the right call, but it should be offered with the caveat stated plainly, not as a magic solution.

- **Accept the risk knowingly.** Sometimes the honest answer is: we can try to hit the date, but only by cutting corners that will create rework later. If the stakeholder understands the trade-off and wants to make that call, that is a legitimate choice. But the decision should be made with eyes open, not by default because nobody raised the flag.

These are not presented as an exhaustive list of everything that might be done. They are the structure that turns a problem report into a decision that can actually be made.

### Why stakeholders forgive a re-forecast but not a surprise

There is a pattern that plays out in organizations constantly: a project lead delivers bad news early, the stakeholder is initially frustrated, adjustments are made, the project recovers or is renegotiated, and everyone moves on. Two months later, a different project lead delivers bad news at the deadline, and the fallout is severe — loss of trust, emergency escalations, sometimes consequences for the person's career.

The difference is not the severity of the slip. It is the timing. A re-forecast, however uncomfortable, gives the organization something it can act on. A deadline surprise gives the organization nothing except a problem it now has to manage reactively, with no runway. Stakeholders are not primarily angry about slippage. They are angry about being put in an impossible position.

There is also a deeper dynamic: silence about a slip, over weeks or months, reads as a choice. It reads as: "I knew things were off, and I decided not to tell you." Whether or not that was the intent, the effect is a significant erosion of trust. The message that silence sends — "I am either not tracking this closely, or I am hiding it from you" — is far more damaging than the message that honest re-forecasting sends.

Honest re-forecasting, delivered while there is still time to act, is one of the most trust-building behaviors a senior engineer or technical lead can demonstrate. It is uncomfortable every time. It gets easier with practice, and it is almost universally respected by stakeholders who have seen the alternative.

### The spectrum from silence to early warning

This is not a binary. There is a spectrum of how and when a slip gets communicated, and each position on the spectrum has a different effect on outcomes and trust.

**Surprise at the deadline.** The team said "on track" until the day the feature was due, then disclosed that it was not done. The stakeholder has no runway to respond. Trust takes a significant hit. This is the cardinal sin.

**Late warning — inside the deadline, but too late for meaningful options.** The team raised the flag one week before a twelve-week project's deadline. Technically the slip was disclosed before the deadline. But with one week left, the only realistic option is "extend the date." Scope cuts of any significance are not feasible. The warning came, but it came too late to be useful.

**Early warning with options.** The team raised the flag at week six of a twelve-week project, when the trend first showed the range was broken. The stakeholder had six weeks to make a real choice: cut three features and hit the original date, extend the date by two weeks and keep scope, or something else. The range of options was wide. The conversation was uncomfortable but productive.

**Proactive risk flagging.** At the start of the project, or at the point where a spike result comes back uncertain, the team says: "This component has a risk profile that could affect the overall schedule. Here is the leading indicator we'll watch. If it turns out the way we're worried it might, we'll flag it by week four." This is the advanced form — it doesn't just communicate slips after they show, it tells the stakeholder what to watch and when to expect a signal.

The goal is to live in the third and fourth positions. The first two are failure modes.

---

## The Workflow (copy this)

This is the tracking and communication cycle for a project currently underway.

**Step 1: Set up a simple actuals-tracking artifact at the start.**

Before the project begins (or, if you are mid-project, right now), create a lightweight table that lists each task, its estimated duration, and columns for actual start, actual end, and actual duration. You do not need a tool for this — a shared spreadsheet or a table in your project doc works fine. The point is to have a place where actuals will be recorded as work completes, so you can see the trend.

**Step 2: At a regular cadence (at minimum weekly), review tasks in flight.**

For each task currently "in progress," ask: how long has this been in progress, and how does that compare to its estimate? Are any tasks stuck at a suspiciously round completion percentage? Are any tasks being re-planned for a second or third time? Has any scope been added to the project since the estimate was made? Note anything that looks like a leading indicator.

**Step 3: As tasks complete, record the actual against the estimate.**

When a task closes, record how long it actually took. Compute the ratio (actual divided by estimate). Do this consistently. After four or five tasks, you will have a rough picture of whether your team's estimates for this type of work are running light, heavy, or roughly accurate.

**Step 4: When you see a leading indicator, re-forecast immediately.**

The moment a leading indicator shows up — a stalled task, a ratio pattern that is consistently above 1.0, scope additions that weren't in the original plan — do not wait for more data. Re-forecast right now. Multiply the remaining estimated work by the ratio you have observed, add it to the actual time elapsed, and see where that puts your completion. Does the result fall within the original range? If not, the range is broken.

**Step 5: Assemble the slip communication before you send it.**

Before raising the flag, spend twenty to thirty minutes assembling the three components. Write out the revised range. Write a specific cause — not "things took longer than expected," but what specific assumption in the estimate differed from reality. Write at least three options, with honest trade-offs for each. The options do not need to be polished. They need to be real.

**Step 6: Raise the flag with the stakeholder promptly.**

Communicate the slip as soon as your slip communication is assembled. Do not wait for your next scheduled check-in if that check-in is a week away. Send it or request a short conversation. The longer you wait between recognizing the slip and communicating it, the more the available options narrow.

**Step 7: Present the options and let the stakeholder choose.**

Your job in the conversation is to present the options honestly, including the trade-offs you may not love (like the caveats on adding people). It is not your job to advocate for a particular option, unless you have a strong technical opinion that one option creates risks the stakeholder may not see. Let them choose. Make sure the choice and its rationale are documented somewhere.

**Step 8: Update the plan based on the chosen adjustment, and restart the tracking cycle.**

Once the adjustment is agreed, update the task list and estimates to reflect the new state. The tracking cycle starts fresh from the new baseline. Continue tracking actuals against the revised plan.

---

## Produce the Artifact

This is the slip-communication template. Fill in the bracketed sections. The goal is a document you could send to a stakeholder in an email or present in a ten-minute conversation.

```
SLIP COMMUNICATION — [Project Name]
Date: [Today's date]
Author: [Your name]

--- SITUATION ---

Originally estimated completion: [Original range, e.g., "Week of March 10–14"]
Current revised estimate: [New range, e.g., "Week of March 24–28, with a tail to April 4 if [specific risk] materializes"]

--- LEADING INDICATOR THAT SURFACED THIS ---

[Describe the specific signal. E.g.: "Task: 'Implement webhook retry logic' has been in progress for 8 days against a 3-day estimate, and is currently at ~90% completion with the retry-with-backoff edge cases still unresolved. This is the second consecutive backend task to run at roughly 2.5× its estimate."]

--- CAUSE ---

What the estimate assumed: [E.g., "We assumed the webhook integration would follow the same pattern as the email notification system, which we had built before."]

What was different: [E.g., "The third-party service requires idempotency keys with a format we had not seen before. Implementing this correctly required reading through their documentation and running tests against their sandbox, neither of which was in the original estimate."]

--- OPTIONS ---

Option 1 — [Scope cut]
Description: [What would be deferred or removed]
Trade-off: [What the stakeholder gives up, and what they recover]
Schedule impact: [How much time this recovers, and new estimated range if taken]

Option 2 — [Extend the date]
Description: Extend the target date to [revised range].
Trade-off: [Downstream costs — blocked work, customer commitments, business timing]
Schedule impact: Absorbs the current overrun. New range: [revised range].

Option 3 — [Add people]
Description: [What additional capacity would be brought in and what it would do]
Trade-off: There is an onboarding cost. New contributors will need ramp-up time, which will consume some of the existing team's bandwidth in the short term. This option is most effective if the added work is highly parallelizable and the new contributor has context on the system. If neither is true, this option may not recover time net of onboarding.
Schedule impact: [Best case if it works, and caveat on uncertainty]

Option 4 — [Accept risk, attempt to hit date]
Description: Cut the remaining corner — [specifically, what would be done differently, e.g., "skip the retry-with-backoff edge cases and ship with a manual-retry workaround for now"].
Trade-off: This creates known technical debt and an explicit risk that [specific failure mode] happens in production. The rework cost later is estimated at [rough range].
Schedule impact: Keeps original target. Increases post-release risk.

--- RECOMMENDATION (OPTIONAL) ---

[If you have a strong opinion on which option minimizes overall damage, state it and why. If not, leave blank and let the stakeholder choose.]

--- NEXT STEP ---

[Identify the decision needed and when. E.g.: "I'd like to agree on an option by end of week so we can update the plan and communicate to downstream teams."]
```

---

## Pitfalls

**Pitfall 1: The silent slip** — "We'll figure it out before anyone notices."

The tell: Status reports consistently say "on track" while the actuals are quietly showing tasks running 1.5× to 2× their estimates. The team is aware something is wrong but is hoping to recover before they have to say anything. The deadline arrives and the project isn't done.

Fix: Treat a silent slip as a structural choice with consequences. Every week you stay silent, the option space shrinks. The discomfort of raising the flag early is small compared to the discomfort of a deadline surprise. Build the habit of flagging the moment the trend breaks the range — before you have a solution ready.

---

**Pitfall 2: Ninety-percent-done theater** — "We're almost there, just finishing up."

The tell: A task has been at "ninety percent" or "almost done" or "just needs cleanup" for longer than the original estimate for the entire task. Nobody questions it because it sounds like good news. Weeks pass.

Fix: Treat any task that has been "almost done" for more than half its original estimate as a leading indicator of an unresolved unknown. Ask directly: what specifically remains? What is the known completion criteria? If the answer is vague, the task is not ninety percent done — it is in an unknown state. Bring it out of the shadows.

---

**Pitfall 3: Bad news with no options** — "We're going to be late." [End of communication.]

The tell: The slip is communicated, but it's communicated as a problem report without any options attached. The stakeholder is left to either generate options themselves (doing the work you should have done) or react emotionally to bad news with nothing to act on.

Fix: Never raise a slip without at least three options and their trade-offs. You do not need perfect information. You need enough to give the stakeholder a real choice. Even rough options — "here's what we could cut, here's the rough time that recovers, here's the downstream cost of an extension" — are vastly more useful than nothing.

---

**Pitfall 4: Flagging too late to act** — Raising the flag one week before the deadline on a twelve-week project.

The tell: The flag is technically raised before the deadline, so the team feels they did the right thing. But with one week left, there are no meaningful options left. The slip communication is mostly theater.

Fix: Calibrate the urgency of flagging to the horizon of options. For a three-month project, a slip that narrows to one option should have been flagged at the six-to-eight-week mark, not the twelve-week mark. The test: "If I raise this now, what choices does the stakeholder have?" If the answer is "basically none," you waited too long.

---

**Pitfall 5: Cause stated as blame rather than analysis** — "The other team didn't deliver the API on time."

The tell: The cause section of the slip communication identifies a person or team as the reason for the slip, without further analysis. This is accurate in the narrow sense but not useful — it tells the stakeholder who to be angry at, not what assumption failed and what could be done differently.

Fix: State the cause as an estimation assumption that turned out to be wrong. "We assumed the API would be ready by week three, as discussed. It was ready at week five. We did not have a contingency plan for this delay, and we did not flag it when the risk became visible at week two." This is honest, it includes the team's own role, and it points to a process improvement.

---

**Pitfall 6: Reflexively adding people as the first option** — "We'll just put two more engineers on it."

The tell: The first option presented in the slip communication — or the first suggestion from a stakeholder under pressure — is "add more people." This is offered as though it obviously recovers schedule, without the caveats.

Fix: When adding people appears as an option, include the honest trade-off: the ramp-up cost, the communication overhead, the specific conditions under which it helps versus hurts. A late project with highly sequential work, a complex codebase, and tight integration requirements is often made later by adding people in the short term. Say this clearly. Let the stakeholder make an informed choice rather than reaching for a lever that may not do what they think.

---

## Terms Used

- **Actuals**: The real time (or effort) a task or project consumed, recorded after the work is done — as opposed to the estimated time. Actuals are the raw material for both tracking and calibration.

- **Leading indicator**: A signal that predicts where a project is heading, visible before the outcome arrives. A task running significantly longer than its estimate is a leading indicator of schedule slippage. Compare to lagging indicator.

- **Lagging indicator**: A signal that confirms what has already happened. Missing a deadline is a lagging indicator — it tells you the project slipped, but it tells you after the damage is done.

- **Ninety-percent-done trap**: The phenomenon where a task declared "almost complete" stalls at that state for longer than the original estimate for the entire task, because the remaining work turned out to be the hardest and least-understood part. Often caused by unknown-unknowns that were never surfaced during estimation.

- **Silent slip**: A schedule overrun that is not communicated to stakeholders until the deadline passes or is imminent — either because the team was unaware of the slip, or because they hoped to recover it without disclosure. The cardinal sin of estimation and project management.

- **Re-forecast**: A revised estimate produced mid-project, based on actuals collected so far, replacing the original estimate with a new range that reflects current knowledge. A re-forecast should include a range, a cause, and options.

- **Slippage / Slip**: The condition where a project or task is running beyond its estimated completion, or where the current trend indicates it will.

- **Scope cut**: An adjustment that removes or defers work from the current plan in order to recover schedule. The cleanest and usually fastest response to a confirmed slip.

- **Adding people to a late project**: The option of bringing in additional contributors to a project that is running late. Often slows the project in the short term due to onboarding costs, communication overhead, and the existing team's reduced bandwidth while ramping up new contributors.

- **Estimation ratio**: Actual time divided by estimated time for a completed task. A ratio above 1.0 means the task took longer than estimated. Tracking this across multiple completed tasks reveals whether estimates are systematically optimistic.

- **Forecast**: A forward-looking prediction of when work will complete, expressed as a range. A forecast incorporates actuals-to-date; it is not merely the original estimate.

- **Range estimate**: An estimate expressed as a span (best case to worst case) rather than a single number. Re-forecasts should maintain range form — "five to seven weeks" rather than "six weeks."

- **Systematic bias**: A consistent directional error in estimation — for example, estimates that are almost always too low. Systematic bias is correctable through calibration (Rung 9). It is different from random noise, which does not trend in one direction.

- **Scope creep**: The gradual, often undisclosed addition of requirements or work to a project after the estimate was made, without a corresponding revision to the schedule or budget. Scope creep is a leading indicator of slippage.

- **Happy path**: The main, expected flow of a feature — the path through the system when everything works as intended. Estimates that cover only the happy path systematically underestimate, because the unhappy path (edge cases, error handling, failure modes) often takes as long or longer.

- **Spike**: A fixed-budget investigation of an unknown, whose deliverable is a better estimate (from Rung 4). When a stalled task reveals an unresolved unknown, the right response is often a spike — a focused effort to understand the unknown before committing to a new completion date.

- **Named risk**: An explicitly identified uncertainty that could affect the schedule, documented by name and associated with a trigger condition that would indicate it is materializing. Named risks enable proactive monitoring rather than reactive surprise.

- **Death-march commitment**: A project commitment that the team knows (or should know) is not achievable without unsustainable effort, but which is agreed to under pressure. Often produces the silent slip pattern as the team works heroically, falls short, and discloses only at the deadline.

---

## Going Deeper

**Read:**
- Any writing by Tom DeMarco on project dynamics — his work on why software projects slip and what signals are predictive remains highly relevant, even decades after publication.
- The original research on optimism bias and planning fallacy (Kahneman and Tversky's work on forecasting) is worth reading in its primary form if you haven't; it clarifies why even experienced estimators are not immune.
- Literature on earned value management offers a more formal version of the actuals-vs-plan tracking described here. You do not need the full methodology — the concept of "schedule performance index" (how efficiently the project is consuming its planned time) is the signal worth understanding.

**Practice:**
- On your current project, build the simple actuals-tracking table from Step 1 of the workflow. Record the estimate and actual for every task that closes for the next four weeks. At the end of week four, compute the estimation ratio for each. Is the pattern random, or is there a systematic direction?
- Write a slip communication for a project that is currently in flight, even if you do not yet need to send it. Go through the three components — revised range, cause, options. Notice which parts are hard to fill in. The hard parts reveal what you have not been tracking.
- Practice the language of options. Next time you raise a risk or concern in a meeting, follow it immediately with "and here are the ways I see us responding to that." This builds the habit before you are under pressure.

**Bridge to Rung 9 — Track Estimate-vs-Actual to Calibrate:**

The actuals you have been collecting to detect slippage are also the raw material for something longer-term: calibrating your future estimates. After this project ends, the gap between what you estimated and what actually happened is data. It will tell you whether your estimates are systematically too optimistic, too pessimistic, or roughly accurate. It will tell you which types of work are hardest for you to estimate, and which unknowns you tend to miss. Rung 9 is about building that learning loop deliberately — recording estimate and actual, separating systematic bias from random noise, and adjusting future estimates so that when you say "eighty percent confident," you are actually right about eighty percent of the time. The tracking you built in Rung 8 is the foundation. Rung 9 is what you do with the data once the project is over.
