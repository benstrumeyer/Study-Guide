# Lesson 6 — Estimation Ceremonies: Points, Velocity, and #NoEstimates

> **The number is not the point**: estimation rituals exist to surface hidden disagreement about scope and complexity — the conversation the number forces is more valuable than the number itself.

**Tier:** Intermediate  ·  **Lesson handle:** A small set of stories forecast two ways — relative story points with a named reference story, and a count-based throughput forecast — plus a note on which fits this work and the failure mode you're most exposed to.

---

## Intuition

Imagine you are helping a friend move apartments. They hand you two boxes and ask: "How long will it take to carry all forty boxes down three flights of stairs?"

You could try to answer in absolute units. You stare at the first box and think: lift, carry to stairwell, navigate three flights, set down, return — maybe ninety seconds? But you have never done this particular staircase at this particular load. Your friend is slower than you. One box is full of books; another holds a lamp and some air. Your ninety-second estimate is a fiction dressed up as a number.

Now your friend asks a different question: "Is that box heavier or lighter than this one?" You answer instantly and accurately. You pick them both up, feel the difference, and say "that one's about twice as heavy." You do not need to know the absolute weight in kilograms to make that judgment confidently. Relative comparison is something humans do well. Absolute measurement of unfamiliar work is something humans do terribly.

Story points exploit the thing humans do well and sidestep the thing humans do badly. You are not asked to estimate hours — you are asked to compare this story to that story and say whether it feels bigger, smaller, or about the same. The team calibrates against a shared reference ("remember that login page story we did three weeks ago? that's a 3") and sizes everything relative to it. The resulting numbers are unitless — they are ratios, not durations.

But here is where the analogy gets sharper. Suppose you and your friend disagree: you think box A is heavier, they think box B is heavier. That disagreement is useful. It means you are perceiving something different — maybe you noticed the books, they noticed the lamp. You talk it out. You learn something. The conversation is the point, not the final agreed weight.

That is exactly what planning poker does. It forces simultaneous reveal of estimates precisely so that disagreements surface immediately, triggering "what are you including that I'm not?" That question, and the answer it produces, is where the real value lives.

The #NoEstimates alternative follows the same physical intuition from a different angle: instead of ranking boxes by weight, you just make all the boxes roughly the same size before you start. Then you stop weighing altogether and just count. Forty boxes, two boxes per trip, twenty trips. No scale required.

Both approaches are legitimate. The choice between them depends on how uniform your work items are and how much the conversation-per-story is worth to your team.

---

## What's Actually Happening

### Story Points: Relative Sizing Against a Reference Story

A story point is a unitless number from a discrete scale — the Fibonacci-like sequence (1, 2, 3, 5, 8, 13, 20) is common — that expresses the relative size of a work item compared to a shared reference point.

The reference story is a real, completed piece of work that the team has previously shipped and remembers well. It anchors the scale. "The login page story, including all the validation and error states we ended up doing, is a 3. Use that as your calibration." Every new story gets sized relative to that anchor: roughly the same complexity (3), clearly simpler (1 or 2), clearly larger (5 or 8), much larger (13 or 20, and probably needs splitting).

The sizing captures a blend of effort, complexity, and uncertainty together — teams vary on exactly what blend, but the key property is that the number is *relative*, not absolute. It does not mean "three hours" or "three days." It means "about as hard as that login story, whatever that turned out to cost."

**Why Fibonacci-like gaps?** The increasing gaps between values (1, 2, 3, 5, 8, 13...) encode honest uncertainty. You can confidently distinguish a 3 from a 5. But trying to decide between a 13 and a 15 implies a precision that does not exist for complex work. The scale forces you to round to the nearest meaningful distinction. If a story feels like a 13 but maybe a 20, you should probably split it.

### Planning Poker: Simultaneous Reveal as a Forcing Function

Planning poker is the ceremony that operationalizes relative sizing. Each team member holds cards (or uses a digital equivalent) and simultaneously reveals their estimate when the facilitator calls it.

The simultaneous reveal is not theater. It is an anti-anchoring mechanism. If estimates are called out one by one, the first number said aloud anchors the rest of the room. The second person adjusts toward what they heard. By the third person, you have a converged opinion that reflects the first speaker's confidence more than the team's actual range of views. Simultaneous reveal prevents this. Everyone commits before they see what others think.

When everyone shows the same number, you're done — move on. When there is spread — especially when a 2 and an 8 appear at the same time — you stop and ask both parties to explain their reasoning. This is the moment. The 2-voter might be imagining the happy path only. The 8-voter might be accounting for a third-party API integration and a migration script that the 2-voter forgot was in scope. That conversation updates everyone's mental model of the story. You re-vote. The number that emerges is less important than the shared understanding that now exists.

```mermaid
sequenceDiagram
    participant F as Facilitator
    participant A as Dev A
    participant B as Dev B
    F->>A: Call for estimate
    F->>B: Call for estimate
    A-->>F: Card held face-down (2)
    B-->>F: Card held face-down (8)
    F->>F: Simultaneous reveal
    Note over A,B: Spread detected (2 vs 8)
    F->>A: What are you seeing?
    F->>B: What are you seeing?
    B->>A: I'm including the API integration and migration script
    A->>B: I only priced the happy path
    Note over A,B: Shared understanding of scope updated
    A->>F: Re-vote
    B->>F: Re-vote
```
**The spread is the deliverable — the re-vote number matters less than the scope gap the disagreement exposed.**

### The Real Purpose: Surfacing Hidden Scope

This is worth stating as plainly as possible because it is the thing most teams never hear: **the disagreement in estimates is the product of the estimation ceremony, not a problem to resolve quickly.**

When two team members give different estimates for the same story, they are not both looking at the same thing and computing differently. They are looking at different things. One has mentally included the error handling, the retry logic, the migration, the integration test coverage. The other has imagined the core happy path. The estimate gap is a visible symptom of a hidden scope assumption gap.

If you rush to consensus without surfacing why the gap exists, you ship into the sprint with a story that half the team thinks is small and half the team thinks is large — which means the team does not actually have a shared understanding of what done means. That ambiguity surfaces later, at the worst possible time: during implementation, when someone realizes the full scope of the story and it is too late to split it cleanly.

The forced conversation — "you said 8, I said 2, what are you seeing that I'm not?" — is doing the same work that Rung 4's Definition of Done does: making implicit expectations explicit before work starts.

### Velocity: A Capacity Signal, Not a Score

Velocity is the average number of story points a team completes per iteration, calculated over recent history. It is used for one specific, legitimate purpose: deciding how much work to pull into the next sprint during planning.

If your team has completed roughly 30, 28, 32, and 27 points over the last four sprints, you have a velocity band of roughly 27–32. In the next sprint planning session, you pull work from the top of the backlog until you reach about 28–30 points. You do not commit to more than your throughput history suggests you can complete. This is the right use of velocity.

Notice what velocity is NOT doing in this framing:

- It is not telling you whether the team is working hard enough.
- It is not comparable across teams (each team's point scale is calibrated independently — your 5 is not the same as another team's 5).
- It is not a goal to be maximized.
- It is not a metric that should be reported to management as an output measure.

Velocity is a team-internal planning tool. The moment it escapes that context and becomes an external accountability measure, its value collapses — and worse, active harm begins.

### The Failure Modes

These are not edge cases. They are the default trajectory if you deploy story points without actively guarding against them.

**Failure mode 1 — Points-as-hours.** The team (or management) starts treating 1 point as "roughly a day" or "roughly two hours." Once this translation exists, all the problems of hour-based estimation return, plus the additional distortion of the point layer on top. Points were chosen to avoid the anchoring and false precision of hours; collapsing them back into hours destroys the benefit.

**Failure mode 2 — Velocity as a performance target.** A manager, wanting to understand team productivity, looks at velocity as a throughput metric. They ask: "why did your velocity drop from 32 to 24 this sprint?" or "can you commit to hitting 35 next sprint?" Once the team knows velocity is being watched as a performance measure, they begin optimizing for it instead of for delivering value. They size stories higher than they should. They close out tickets before they're done-done. They avoid taking on stories that feel risky or complex. This is Goodhart's Law in action: when a measure becomes a target, it ceases to be a good measure.

**Failure mode 3 — Cross-team point comparison.** "Team A delivers 40 points a sprint, Team B delivers 25 — Team B is underperforming." This is meaningless at best and actively corrosive at worst. Each team calibrates their scale independently against their own reference stories. A 5 at Team A might be what Team B calls an 8. There is no shared unit. Comparing velocities across teams is like comparing temperatures in Celsius and Fahrenheit without knowing which scale each thermometer uses.

**Failure mode 4 — Inflation under pressure.** When velocity becomes a target, teams inflate story sizes over time to maintain or improve the number. A story that would have been a 3 becomes a 5. The team's "velocity" climbs while their actual throughput stays flat or declines. The number becomes noise. This inflation is often gradual and unconscious — individual team members rationalize each upsize on its own merits — which makes it hard to detect until the disconnect between points and reality is severe.

**Failure mode 5 — Estimating instead of splitting.** Sometimes a story is estimated as a 13 or 20 not because it is genuinely complex as a unit, but because it contains several separable pieces that have not been teased apart. The right response to a large estimate is often not to accept the story at that size but to ask whether it can be split. Estimation should trigger splitting, not just sizing. Teams that skip rung 5 (story splitting) show up here: they are trying to forecast work that would forecast better if it were first carved into thin slices.

### The #NoEstimates Alternative

#NoEstimates is a label for an approach that rejects per-story estimation in favor of throughput-based forecasting. The argument is roughly: if your stories are small and roughly uniform in size (enabled by good splitting, as in Rung 5), you do not need to estimate individual stories at all. You just need to know how many stories the team finishes per week and how many are left in the backlog.

The forecast becomes: "We have 30 stories in the backlog. We have been completing about 6 stories per week over the last five weeks. At that rate, we expect to be done in roughly 5 weeks, give or take based on historical variance."

This is a throughput forecast. It requires no estimation ceremony, no planning poker, no reference stories, no Fibonacci cards. It does require two things: stories that are genuinely small and roughly similar in size (so that counting them is meaningful), and a backlog that is visible and reasonably stable.

The #NoEstimates name is slightly misleading — you are still making a forecast, which is a form of estimation. What you are eliminating is the per-story relative sizing ritual. The forecast is made from historical counting data rather than from individual story size judgments.

When does this work well? When:
- Your splitting discipline is strong enough that stories are reliably similar in size.
- The work is fairly well-understood (not exploration-heavy).
- The team needs to give stakeholders a credible delivery date without the overhead of story point ceremonies.
- The team has enough history to compute a stable throughput rate.

When does it work less well?
- When work varies significantly in size and complexity (a story that takes a week sitting next to one that takes two hours makes counting misleading).
- When the conversation planning poker forces is genuinely valuable — when the team regularly uncovers hidden scope in estimation that they would miss otherwise.
- When you are early in a product and do not yet have throughput history to draw on.

### Choosing Between the Two Approaches

This is a spectrum, not a binary. Some teams use a hybrid: lightweight sizing (just "small / medium / large" buckets rather than points) to flag stories that need splitting, then count throughput for forecasting.

Use point-based sizing when:
- Your stories vary significantly in size and the forced conversation is frequently productive.
- You are in an early, uncertain domain where hidden scope is common and surfacing it has high value.
- The team genuinely uses the conversation to align on scope, not just to produce a number quickly.

Use count-based throughput forecasting when:
- Your splitting discipline produces genuinely small, roughly uniform stories.
- You need a credible forecast with minimal ceremony overhead.
- The team has at least four to six weeks of throughput history.
- You have detected that your point-based process has drifted into any of the failure modes described above.

Both approaches share one posture: the output of the forecast is a capacity signal and a probabilistic range, not a commitment. We expect to complete this scope in roughly five to seven weeks at current throughput. Not: we commit to delivering this scope in exactly five weeks. The forecast serves planning; it does not replace judgment or create binding contracts.

```mermaid
flowchart TD
    A[Need a forecast] --> B{Stories roughly uniform<br/>in size after splitting?}
    B -- No, sizes vary a lot --> C{Is the forced conversation<br/>surfacing real scope gaps?}
    C -- Yes --> D[Point-based: planning poker]
    C -- No / rarely --> E[Split stories further,<br/>then re-check]
    B -- Yes, small and uniform --> F{4-6+ weeks of<br/>throughput history?}
    F -- Yes --> G[Count-based: throughput forecast]
    F -- No --> H[Hybrid: light S/M/L sizing<br/>until history builds up]
```
**Approach follows story uniformity and history, not preference — the decision is mechanical once those two facts are known.**

### The Bridge to Flow

Throughput forecasting, which lives at the heart of #NoEstimates, is a gateway concept to flow metrics — the subject of Rung 7. When you start thinking about how many items the team completes per week, you are naturally led to ask: what determines that number? Why does it vary? Are there weeks when throughput drops sharply? What causes that?

Those questions point to flow — to the mechanics of how work moves through the system, where it gets stuck, and what constrains the rate. Work-in-progress limits, lead time, cycle time, bottleneck identification: all of these are tools for understanding and improving throughput. If you internalize counting-based forecasting at this rung, you arrive at Rung 7 with the right mental frame already in place.

---

## The Workflow (Copy This)

Follow this sequence when your team needs to forecast a set of stories:

1. **Pick a reference story.** Identify one completed story the whole team remembers well — something of medium complexity that most team members touched or reviewed. Name it explicitly. Write it on a shared card or doc: "Reference: [story name] = 3 points." If you cannot find a good reference, complete a small story first before sizing others.

2. **Decide: point-based or count-based.** Ask two questions:
   - Are these stories roughly uniform in size (post-splitting), or do they vary a lot?
   - Have we detected any of the failure modes (inflation, velocity-as-target, cross-team comparison) in our current process?
   If stories vary significantly and the team has not yet slipped into failure modes: go point-based. If stories are small and uniform, or if failure modes are present: go count-based.

3. **If point-based — run planning poker.** For each story: read the story aloud, allow a brief clarifying question period (cap it), simultaneous reveal, surface and discuss any spread of two sizes or more, re-vote if needed, record the final estimate. Do not skip the discussion when there is spread — that is where the value is.

4. **If count-based — compute throughput.** Pull the last four to six weeks of completed story counts. Compute the average and note the range (low week, high week). State the forecast: "[backlog count] stories remaining, [average throughput] per week, roughly [weeks] at current rate — could be as few as [low] or as many as [high] weeks based on our range."

5. **Load the sprint from the top of the backlog.** If point-based: pull stories until you reach your velocity band. If count-based: pull a week's worth of items (your average throughput) into the next iteration. Do not overload based on optimism.

6. **Guard the forecast.** Before finishing, name the failure mode you are most exposed to given this team and context. Write it down. Revisit it at the retrospective.

7. **Produce the artifact** (see next section).

---

## Produce the Artifact

The artifact for this lesson is a two-way forecast document — point-based and count-based — for a small set of stories, plus a choice note and failure mode flag. Here is a template:

```
## Estimation Artifact — [Date] — [Team Name]

### Reference Story (for point-based sizing)
Story: [story title]
Agreed size: 3 points
Why this is the anchor: [one sentence on what made it medium complexity]

---

### Stories to Forecast

| # | Story Title | Point Estimate | Discussion Notes |
|---|-------------|----------------|------------------|
| 1 | [title]     | [1/2/3/5/8/13] | [any spread/scope note] |
| 2 | [title]     | [1/2/3/5/8/13] | [any spread/scope note] |
| 3 | [title]     | [1/2/3/5/8/13] | [any spread/scope note] |
| 4 | [title]     | [1/2/3/5/8/13] | [any spread/scope note] |
| 5 | [title]     | [1/2/3/5/8/13] | [any spread/scope note] |

Total estimated points: [sum]
Current velocity (avg last 4 sprints): [N] points/sprint
Point-based forecast: ~[total / velocity] sprints

---

### Count-Based Throughput Forecast
Stories in full backlog: [N]
Throughput (avg last 4–6 weeks): [N] stories/week
  Low week: [N] | High week: [N]

Count-based forecast: ~[avg weeks] weeks
  Optimistic (high throughput): ~[N] weeks
  Pessimistic (low throughput): ~[N] weeks

---

### Which Approach Fits This Work?
Choice: [point-based / count-based / hybrid]
Reason: [1–2 sentences — story variability, splitting discipline, team history]

---

### Failure Mode We're Most Exposed To
[Name one: points-as-hours / velocity-as-target / cross-team comparison / inflation under pressure / estimating instead of splitting / treating forecast as commitment]
Guard: [one concrete action to prevent it — e.g., "we will not share velocity with anyone outside the team", "we will challenge any story sized above 8 and attempt a split first"]
```

Fill this in for a real backlog segment. The two forecasts do not need to agree — they often will not, especially if your stories vary in size. The gap between them tells you something about your splitting discipline.

---

## Pitfalls

**Pitfall 1: Points-as-hours**
The tell: someone says "a 3 is about a day, right?" or the team multiplies points by a constant to produce a delivery date. Story sizes start correlating suspiciously with person-days.
Fix: explicitly re-anchor to the reference story at every planning session. "A 3 means 'about as hard as the login page story,' not 'about a day.'" When you hear time language, redirect to relative language. If the team genuinely cannot stop thinking in hours, consider switching to count-based forecasting entirely — the points layer is not helping.

**Pitfall 2: Velocity weaponized as a performance target**
The tell: management asks why velocity dropped, or sets a sprint velocity goal, or uses velocity to compare team performance. Team members start inflating estimates preemptively.
Fix: keep velocity inside the team. It lives in sprint planning and nowhere else. If asked to report on team productivity externally, reframe toward outcomes delivered (features shipped, bugs resolved) or toward flow metrics (lead time). If the pressure persists, name the Goodhart dynamic explicitly: "If we optimize for the number, the number stops measuring what you care about."

**Pitfall 3: Cross-team point comparison**
The tell: a chart comparing Team A's velocity (40) to Team B's velocity (25) appears in a leadership deck. Teams start "benchmarking" against each other.
Fix: explain, patiently, that point scales are not shared units. Two teams sizing independently against their own reference stories are using different yardsticks. If leadership needs a shared productivity proxy, redirect to absolute outcomes: number of features shipped, cycle time, customer metrics. Points cannot serve this purpose — they were never designed to.

**Pitfall 4: Estimation inflation under pressure**
The tell: your team's velocity climbs over months while your actual delivery rate feels flat. Stories that used to be 3s are routinely becoming 5s without obvious justification. The team cannot name a reference-story anchor confidently.
Fix: re-calibrate the reference story periodically (every few months at minimum). Run a sizing exercise where the team re-estimates five or ten recent completed stories and checks whether the numbers have drifted upward relative to how hard those stories actually were. If drift is detected, hold a calibration session and reset the anchor.

**Pitfall 5: Estimating instead of splitting**
The tell: stories regularly come out at 13 or 20, and the team accepts them at that size rather than asking whether they can be split. The backlog has a cluster of very large items that sit un-started because they feel overwhelming.
Fix: treat any estimate of 8 or above as a splitting trigger, not a final answer. Ask: "What is the thinnest slice of this that would deliver demonstrable value?" Apply the vertical slice patterns from Rung 5. A story you can split into three 3-point stories will forecast more reliably and will move through the sprint more visibly than a single 13-point story that appears stuck at 90% done for a week.

**Pitfall 6: Treating the forecast as a commitment**
The tell: a sprint forecast becomes a delivery deadline. Stakeholders plan other work around the specific date the forecast produced. The team feels pressure to hit the number regardless of what they learn during the sprint.
Fix: communicate every forecast as a range with a stated basis. "Based on our current throughput of six stories per week and twenty-four stories remaining, we expect to complete this in roughly four weeks — but that could shift as we learn more." Frame forecasts as inputs to planning, not outputs to hold the team accountable to. A forecast that changes when reality changes is working correctly, not failing.

---

## Terms Used

- **Story point**: A unitless number from a relative sizing scale (typically Fibonacci-like) representing the size of a work item relative to a reference story, blending effort, complexity, and uncertainty. Does not mean hours or days.

- **Relative sizing**: Estimating work by comparison to other work rather than in absolute units. "This story is about twice as complex as that one" rather than "this story will take ten hours."

- **Reference story**: A completed, well-remembered story the team uses as the anchor for their point scale. Everything else is sized relative to it.

- **Planning poker**: A simultaneous-reveal estimation ceremony where each team member shows their size estimate at the same moment, preventing anchoring on the first voice and surfacing disagreement for productive discussion.

- **Anchoring**: The cognitive bias where the first number heard in a discussion disproportionately influences subsequent estimates. Planning poker's simultaneous reveal is designed to prevent it.

- **Velocity**: The average number of story points a team completes per iteration, used as a capacity signal for sprint planning. Not a productivity score and not comparable across teams.

- **#NoEstimates**: An approach that replaces per-story relative sizing with throughput-based forecasting — slice work small and roughly uniform, then forecast by counting how many items the team completes per week.

- **Throughput forecasting**: Predicting delivery timelines by dividing remaining work items by the historical rate at which the team completes items per unit time. Requires no per-story size estimation.

- **Estimation inflation**: The gradual upward drift of story sizes over time, usually caused by velocity being used as a performance target. The measure appears to improve while actual delivery rate stays flat or declines.

- **Story point inflation**: Synonym for estimation inflation; the specific pattern where individual story estimates creep higher across sprints as team members subconsciously optimize for a higher-velocity number.

- **Goodhart's Law**: The principle that when a measure becomes a target, it ceases to be a good measure. Highly relevant to velocity: the moment teams are held accountable to velocity as a number, they optimize for the number rather than for delivery.

- **Capacity**: The amount of work a team can realistically complete in a given period, based on their history. Velocity and throughput are proxies for capacity.

- **Estimation**: In agile contexts, the activity of gauging the relative size or complexity of work items. Distinct from a commitment — an estimate is a probabilistic judgment, not a promise.

- **Spike**: A time-boxed research or exploration task used when a story is too uncertain to estimate meaningfully. The output is knowledge, not software. Sizing a spike differently from a feature story is appropriate.

- **Independently shippable**: A property of a well-split story: it can be completed and demonstrated without depending on other in-flight stories. Relevant here because independently shippable stories are easier to count as units in throughput forecasting.

- **Flow**: The movement of work items through the delivery system from start to done. Throughput (items completed per unit time) is a key flow metric and the conceptual bridge from this lesson to Rung 7.

- **Work-in-progress (WIP)**: The number of work items that have been started but not yet completed at any point in time. High WIP constrains flow and throughput — the subject of Rung 7.

- **Probabilistic forecasting**: Expressing a forecast as a range with stated confidence rather than as a single date. "We expect to finish in four to seven weeks" is a probabilistic forecast. It is more honest and more useful than a point estimate.

---

## Going Deeper

**Read:**
- Ron Jeffries' writing on the original intent of story points (available on ronjeffries.com) gives the design reasoning from someone who was in the room when they were invented — and explains why he now questions whether they were a good idea.
- Vasco Duarte's work on #NoEstimates lays out the counting-based alternative in full, including the conditions that make it work and the conditions that don't.
- Mike Cohn's writing on planning poker and relative estimation is the canonical practitioner reference for the point-based approach.

**Practice:**
- Take a real backlog of five to eight stories and run both forecasts in this lesson's template. Do not just do the point-based one — force yourself through the count-based version too, even if you have to estimate throughput based on gut feel. The exercise of running both will make the tradeoff concrete in a way that reading cannot.
- At your next planning poker session, deliberately pause when you see spread and make the discussion last longer than feels comfortable. Track whether the conversation surfaces a genuine scope gap. After a few sessions, you will have direct evidence of whether the conversation is producing value for your team.
- Watch for any of the six pitfalls appearing in your current process. Name them aloud. The act of naming them makes them discussable.

**Bridge to Rung 7 — Flow, WIP Limits, and Kanban Thinking:**
Throughput forecasting introduces a question this lesson does not answer: what determines the rate? Why does throughput vary week to week? Why do some sprints finish with a clean done column while others have five stories "90% done" on Friday afternoon? The answer lives in flow — in WIP limits, in bottlenecks, in the mechanics of how work moves rather than how it is sized. Rung 7 picks up exactly there. If you have internalized count-based forecasting, you arrive at Rung 7 already asking the right questions: not "how do we estimate better?" but "how do we finish more reliably?" That is the flow mindset, and it is where real delivery leverage lives.
