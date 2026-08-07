# Metrics That Don't Lie

> **The bathroom scale you trick by holding the towel rack still shows a lower number — but you haven't lost a gram**: a metric you can game while standing still isn't measuring you, it's measuring your relationship with the measurement.

**Tier:** Expert  ·  **Lesson handle:** For one real team: three flow metrics to track, one output proxy deliberately NOT used as a target (with the Goodhart reason written out), plus a written read of a CFD or cycle-time scatterplot naming a bottleneck or predictability problem, and a probabilistic forecast stated as a confidence interval.

---

## Intuition

Imagine you weigh yourself every morning. Your doctor says your weight is a key health indicator and she'll review it at your next appointment. Within a week you've discovered that if you exhale fully, stand on one foot slightly forward, weigh yourself before drinking anything, and hold the towel rack at a precise gentle angle, you can reliably show a number that's two kilograms lower than a neutral reading. Your weight has not changed. Your health has not changed. But the number — the thing your doctor will see — has changed exactly as much as you wanted it to change.

You haven't cheated. You haven't lied outright. You have simply responded to incentives in a completely predictable human way: when a number becomes consequential, people route around it. The scale stopped being a mirror the moment it became a scoreboard.

This is the central problem of software delivery metrics. Every number that a team tracks in good faith — velocity, commits, tickets closed, lines of code shipped — was originally someone's genuine attempt to see something real. Most of them work fine as a private mirror for the team to inspect its own system. The moment any of them become a target for reporting, ranking, or performance review, the same thing happens to each one: the team optimizes the number rather than the underlying reality the number was meant to reflect.

The lesson at this rung is not that metrics are bad. It is that you have to understand which metrics resist that game, why they resist it, and how to read them honestly. You also have to understand why certain classes of metrics — the ones that measure individuals or outputs rather than systems and outcomes — are structurally doomed the moment a stakeholder starts watching them.

---

## What's actually happening

### The trap of output proxies

An output proxy is a number that counts activity rather than value. The canonical list in software delivery:

- **Velocity** (story points completed per sprint)
- **Commits per day** (or week, or sprint)
- **Lines of code** written or changed
- **Tickets closed** in a period
- **Pull requests merged**
- **Features shipped** (when "shipped" means merged, not deployed and validated)

None of these are inherently dishonest. All of them have a surface plausibility as signals — a team that ships nothing is clearly not delivering, and these numbers would show that. The problem is not that they measure nothing. The problem is that they share one fatal structural property: they can go up without the underlying thing getting better, and they will go up when people are pressured to make them go up, because people are smart and systems are gameable.

Velocity can be inflated by re-estimating stories at higher point values without changing what you build — a phenomenon called story point inflation or estimation inflation. Once velocity-as-target is established in an organization, this is not a hypothetical: it is a documented, common, and almost automatic response. Teams do not do this maliciously. They do it because the organization has created a system where velocity going up is rewarded and velocity going down is questioned. Rational people respond to incentives.

Commits per day can be gamed by splitting commits into smaller pieces. Lines of code is almost useless as a target — the most valuable refactors delete lines, the most harmful bloat adds them. Tickets closed can be gamed by closing and reopening, or by splitting tickets, or by closing work that isn't fully done and calling the remainder a new ticket.

The point is not to accuse teams of bad faith. The point is that output proxies measure the wrong layer. They measure what people produced, not whether that production actually moved an outcome. They measure individual or subteam activity, not whether the overall system — the process from request to delivered value — is healthy.

### Goodhart's Law: a mechanical phenomenon, not a moral one

In the 1970s, the economist Charles Goodhart observed a pattern in monetary policy: any statistical regularity will tend to collapse once pressure is placed on it for control purposes. This observation, generalized, has become known as Goodhart's Law. The common modern formulation is: **when a measure becomes a target, it ceases to be a good measure**.

It is worth sitting with the word "mechanical" here. Goodhart's Law is not a claim about human dishonesty. It is a claim about the structure of complex adaptive systems — systems that contain agents who observe the rules and respond to them. The moment the measurement becomes the thing that matters, the system reorganizes around producing that measurement. This is not peculiar to software development. It happens in healthcare (readmission rates gaming), education (teaching to the test), finance (compliance checkbox theater), and every other domain where measurement is tied to consequence.

In software delivery, the Goodhart failure mode for velocity looks like this: leadership says velocity needs to go up by ten percent this quarter. The team does not suddenly become ten percent more capable. They re-estimate existing stories at slightly higher point values, they break large stories into more pieces (so each piece looks faster to complete), and they defer some items just past the sprint boundary so the next sprint shows a completion. Velocity goes up. Delivery does not go up. The measurement has become a performance of health rather than a reflection of it.

The implication for how you choose metrics is direct: prefer metrics that are expensive or structurally difficult to game even under pressure, over metrics that require only behavioral adjustment to improve. Flow metrics — measuring the system's behavior rather than individuals' outputs — are in the first category.

```mermaid
flowchart TD
    A[Metric starts as an honest signal] --> B{Tied to a consequence?<br/>target, ranking, performance review}
    B -- No, stays private --> C[Remains a mirror:<br/>reflects the underlying reality]
    B -- Yes, becomes a target --> D[Agents in the system<br/>optimize the number directly]
    D --> E[The number improves]
    E --> F[Underlying reality stays flat<br/>or gets worse]
    F --> G[Measure decouples from reality:<br/>Goodhart's Law]
```

**A metric only stays honest as long as nothing depends on it — the instant it becomes a target, the number and the reality it was tracking start moving in different directions.**

### Flow metrics that resist gaming

Flow metrics measure how work moves through the system. They are harder to game because they are not about what any individual did — they are about the system's overall behavior, which requires collective action to distort. They also tend to surface problems that output proxies actively hide.

**Cycle time** is the duration from when an item started active work to when it was done. "Started" means the moment the team actually picked it up and began working — not when it was created, not when it was committed to a sprint. "Done" means genuinely done: tested, deployed, accepted, meets the Definition of Done. Cycle time is a direct signal of how long the system takes to turn started work into finished work. When cycle times are short and consistent, the team has a predictable system. When cycle times are long or wildly variable, something is wrong — too much WIP, a hidden bottleneck, unspiked unknowns blowing up mid-item.

**Lead time** measures from the moment a request was made — the item entered the backlog — to the moment it was done. Lead time is what customers and stakeholders actually experience as "how long did that take." Cycle time is shorter because it excludes queue time. Tracking both matters: a team with short cycle times but long lead times has a queue problem, not a delivery problem. The work moves quickly once it starts; it just sits waiting to start for a long time.

**Throughput** is the count of items completed per unit of time — typically per week or per sprint. This is emphatically not story points. It is the raw count of items. Throughput is the correct metric for forecasting: "how many items does this team finish per week, historically?" If throughput is relatively stable, you can make honest probabilistic statements about how many more items the team will finish in the next N weeks. Throughput is harder to inflate than velocity because you cannot inflate an item count by changing estimates — an item either finished or it didn't.

**Work-item aging** measures how long currently in-progress items have been in their current state. This is a real-time alarm. An item that has been in "In Progress" for twelve days, when the team's average cycle time is three days, is a signal that something is quietly wrong. Work-item aging catches the slow disasters — the items that don't get done this sprint, or next sprint, or the sprint after that, while everyone technically says they're "in progress." Aging items are often the ones nobody wants to talk about: the ones with unclear requirements, the ones that surfaced an unexpected dependency, the ones that require a conversation no one has had yet.

**Flow efficiency** is the ratio of active work time to total elapsed time in the system. If an item takes twenty calendar days from start to done, and someone touched it for a total of three days of actual work, the flow efficiency is fifteen percent. In most software teams this number is surprisingly low — work spends the vast majority of its calendar life sitting in queues, waiting for review, waiting for a dependency, waiting for a meeting that hasn't been scheduled yet. Flow efficiency forces a team to look at where time is actually going. The denominator is not "how long did we work on this" — it is "how long did this sit in our system."

None of these metrics encourage inflation the way velocity does. You cannot make cycle time look shorter by re-estimating. You cannot make throughput go up by splitting items into smaller pieces without actually finishing more things. You cannot make aging items disappear by calling them done when they aren't — the Definition of Done enforces that boundary. They measure the behavior of the system, and you would need to change the system's actual behavior to change the numbers.

That said: no metric is absolutely immune. A sufficiently pressured team can close items prematurely, restart aging items to reset their clock, or do other distortions. The defense against this is the same as always: metrics used as a mirror by the team itself, not as a scoreboard reported upward.

| Metric | What it counts | Can one person distort it alone? | Goodhart risk |
|---|---|---|---|
| Velocity | Story points per sprint | Yes — re-estimate points | High |
| Commits per day | Commit activity | Yes — split commits | High |
| Lines of code | Code volume | Yes — pad or thin trivially | High |
| Tickets closed | Ticket count | Yes — split, reopen, or close early | High |
| Cycle time | Start-to-done duration | No — requires the whole system to move faster | Low |
| Throughput | Items completed per week | No — an item either finished or it didn't | Low |
| Work-item aging | Time stuck in current state | Hard — resetting the clock is a visible act | Low |
| Flow efficiency | Active time ÷ elapsed time | Hard — requires actually reducing queue time | Low |

**Output proxies bend to individual behavior alone; flow metrics only move when the system itself changes — that asymmetry is why one category survives being watched and the other doesn't.**

### Reading a cumulative flow diagram

A cumulative flow diagram (CFD) plots the count of items in each workflow stage over time. The horizontal axis is time. The vertical axis is cumulative item count. Each stage — backlog, in progress, in review, done, for instance — is a band of color stacked on the others.

Reading a CFD well is a skill worth developing, because it makes certain problems visible that are completely invisible in a sprint burndown or a velocity chart.

**Healthy flow** looks like bands that are roughly parallel and move steadily to the right. The "done" band grows steadily. The "in progress" band maintains roughly constant height. Nothing balloons.

**Growing WIP** shows as the "in progress" band widening over time — the top of the band and the bottom of the band are diverging. More work is entering the in-progress stage than is leaving it. This is the visual signature of a WIP problem. The team is starting more than it is finishing. Cycle times will be getting longer, though the sprint report may not show this directly.

**A bottleneck forming** appears as one particular band widening and the bands downstream of it narrowing or flattening. If the "in review" band is ballooning while the "done" band flattens, the review stage is the constraint — things are completing development and stacking up waiting for review, but review is not keeping pace. This is a valuable diagnostic because it tells you exactly where to intervene. You do not need to make development faster. You need to improve review throughput.

**A commitment gap** — where items are committed but not started — appears as the backlog band widening without a corresponding increase in the in-progress band. The team is accepting more work into the committed state than it is beginning work on, which is a form of invisible WIP.

**A stepped or staircase pattern** in the done band, rather than smooth growth, signals batch delivery — perhaps items are only released at the end of each sprint, or deployment is not continuous, or the team reviews and accepts work in batches rather than individually. This is not inherently bad, but it makes lead time longer than it needs to be.

```mermaid
flowchart TD
    Start[Look at the band shapes on the CFD] --> Q1{Bands roughly parallel,<br/>all moving steadily right?}
    Q1 -- Yes --> Healthy[Healthy flow]
    Q1 -- No --> Q2{Which band is misbehaving?}
    Q2 -- "In-progress" band widens --> WIP[Growing WIP:<br/>starting more than finishing]
    Q2 -- Backlog widens,<br/>in-progress stays flat --> Gap[Commitment gap:<br/>invisible WIP]
    Q2 -- One band balloons,<br/>downstream bands flatten --> Bottleneck[Bottleneck at that stage:<br/>intervene there specifically]
    Q2 -- "Done" band is<br/>stepped/staircase --> Batch[Batch delivery pattern:<br/>lead time longer than needed]
```

**The shape of the misbehaving band tells you exactly where to intervene — a bottleneck fix and a WIP fix are different interventions, and the CFD tells you which one you need before you guess.**

### Reading a cycle-time scatterplot

A cycle-time scatterplot plots each completed item as a dot: the horizontal axis is the completion date, the vertical axis is the cycle time in days. Each dot represents one finished item.

**A tight, low cloud** — dots clustered near the bottom of the chart with modest vertical spread — means the team's cycle times are short and consistent. Work is predictable. When a stakeholder asks "how long will this take," the scatterplot gives an honest range: most of the dots are between two and five days, so if the item is reasonably typical, you can say honestly that it will probably finish within five days, with some probability of taking longer.

**High outliers** — individual dots far above the main cloud — are where the most valuable diagnosis lives. An item that took thirty-five days when most items take four to seven days is not a data error. It is a story. Usually it is one of a small number of stories: an unspiked unknown that surfaced midway (a technical assumption that turned out to be wrong, a dependency on a system nobody fully understood), a requirement that changed substantially after work started, an item that sat idle in a handoff queue for a long time, or an item that suffered from the "ninety-percent-done pile" problem where the last ten percent was implicitly deprioritized because something more urgent arrived.

The outliers are where you learn. If you can read back the story of each high outlier, you will usually find a pattern: things take a very long time when they contain unspiked unknowns, or when they require external dependencies, or when they cross team boundaries. This gives you actionable intervention points that a velocity chart would never surface.

**A widening cloud over time** — where the spread of dots increases as you move right on the time axis — means predictability is getting worse. The team's cycle times are becoming more variable. This is an early warning that WIP is growing, that technical debt is slowing things down inconsistently, or that the work is getting more complex in ways the process is not handling.

**A rising floor over time** — where even the fast items are getting slower — means the baseline is degrading. The whole system is slowing down. This is different from widening spread: here even the "easy" items are taking longer than they used to.

### Probabilistic forecasting over false precision

This is where a lot of teams who have internalized the right metrics still make a mistake. They compute their throughput, they read their cycle times, and then they give a single-date forecast: "this will be done by June 23rd."

That date is almost certainly wrong. Not because the team is bad at estimation, but because all estimation of future work contains irreducible uncertainty. The June 23rd answer is false precision: it sounds confident, it satisfies a stakeholder's desire for a plan, and it will be wrong in ways that damage trust when it is wrong.

The honest alternative is a probabilistic forecast: "Based on historical throughput, there is roughly an eighty-five percent chance this set of work finishes within twelve weeks, and a fifty percent chance it finishes within nine weeks." This is not a weaker answer — it is a more accurate answer. It communicates what is actually known: a distribution of possible outcomes, with some outcomes more likely than others.

The mechanics of a probabilistic forecast are not mystical. You look at historical throughput — how many items finished per week over the last ten or fifteen weeks, excluding obvious anomalies like team vacations. You count the items remaining. You run a Monte Carlo simulation (or a simpler percentile analysis) over the historical throughput distribution to ask: given that our throughput has historically ranged from three to seven items per week, and given that we have forty items remaining, what does the distribution of completion dates look like? The answer will be a range with associated probabilities, not a point.

This is honest. It also creates better conversations with stakeholders than false precision does. A stakeholder who understands that there is a fifty percent probability of finishing by week nine and an eighty-five percent probability of finishing by week twelve can make real decisions: do they want to reduce scope to push that fifty-percent date earlier? Do they want to add capacity? Do they understand what "fifty percent probability" means and plan accordingly? These are the real conversations that delivery teams should be having. The single-date forecast forecloses them.

### Two governing principles

**Metrics are a mirror for the team, not a scoreboard for management.** The team uses metrics to inspect its own system and decide what to change. This is the empirical process control loop applied to the process itself: measure, inspect, adapt. When metrics flow upward and become the basis for management decisions about the team, the mirror dynamic breaks. The team starts optimizing for what the number looks like, not what it reflects. The safest organizational structure for good metrics is one where the team owns them, presents them at reviews in context, and uses them to drive retro conversations — not one where the metrics are piped directly into a dashboard that management watches to evaluate performance.

**The instant a metric ranks or compares people, it stops measuring anything true.** This is the most important principle in this lesson. Individual velocity tracking, commits-per-developer dashboards, tickets-closed by engineer — these do not measure individual productivity. They measure each individual's relationship with the measurement system. An engineer who works carefully on a hard problem will score worse on all these metrics than an engineer who churns out quick fixes. An engineer who pays down technical debt, reviews carefully, mentors a junior teammate, and unblocks a cross-team dependency will score worse than an engineer who cranks out mediocre code at high volume. Individual metrics create the wrong incentives with mathematical certainty, because all the work that matters most — the collaborative, architectural, unglamorous, difficult work — is invisible to them.

The moment you put these metrics on individual scorecards, you get the outputs the metrics reward and you stop getting the behaviors the system actually needs. Goodhart's Law at the individual scale.

### Vanity metrics: performing health while reality rots

A vanity metric is a number chosen because it almost always looks good, reported upward to demonstrate team health, while the actual health of the flow is invisible or actively worsening.

Common vanity metrics in software delivery: sprint commitment met percentage (you can always hit ninety percent by not committing to anything risky), test coverage percentage (you can write tests that test nothing), deployment frequency reported as "daily deployments" (of trivial things), customer satisfaction scores that are never followed up on. None of these are inherently wrong — in a genuinely healthy system they would be positive signals. But they are chosen precisely because they are easy to make look good, and teams under pressure reach for them because reporting a good number satisfies stakeholders without requiring the team to actually improve.

The tell for a vanity metric is: does this number ever go down and cause a useful conversation? If a metric can never go down, or if everyone would be uncomfortable even measuring it going down, it is probably a vanity metric. Real health indicators fluctuate. Cycle time goes up when the team takes on harder work. Throughput drops when half the team is at a conference. Flow efficiency falls when a team is doing a lot of coordination with external stakeholders. These fluctuations are useful: they cause questions that lead to understanding. A metric that is engineered to never fluctuate downward is not measuring the system — it is decorating the reporting.

---

## The workflow (copy this)

1. **Identify what you actually want to know.** Before choosing metrics, write down the questions the team wants to answer. "Is work moving through our system at a healthy pace?" "Are we getting more or less predictable over time?" "Where is work getting stuck?" These questions point toward flow metrics. "Is our team working hard?" is a different question that points toward output proxies — and it is worth noticing that it is a less useful question.

2. **Choose three to five flow metrics to track continuously.** A minimal, useful set for most teams: cycle time, throughput, and work-item aging. Add lead time if queue-time visibility matters. Add flow efficiency if you suspect handoff delays are the primary bottleneck.

3. **Name one output proxy you will deliberately not use as a target, and write down the Goodhart reason.** This is not about forbidding the number to exist — velocity still gives you useful information when you read it directionally and privately. It is about not making it a target in conversations with stakeholders or management. Write the Goodhart reason explicitly: "We track velocity to see directional trends. We do not report it as a target because any external pressure to increase it would produce estimation inflation, not more delivery."

4. **Set up a weekly CFD and cycle-time scatterplot.** Most modern delivery tools will generate these. If not, they can be built from a simple tracking spreadsheet. The goal is not to have perfect tooling; the goal is to have a visual that the team looks at together in each retrospective.

5. **Read the diagrams to name specific problems.** Before the retro begins, a designated person (rotating works well) reads both diagrams and names what they see: "The in-progress band widened this week — we took on three new items without finishing any." or "We have two items aging past fifteen days with a median cycle time of four days — let's talk about what's stuck." This is the mirror function.

6. **Give probabilistic forecasts when asked about delivery dates.** When a stakeholder asks when a set of work will be done, answer with a range and a confidence: "Based on our historical throughput of roughly five items per week, the eighty-fifth percentile finish for this twenty-five-item set is around six weeks from now. The fiftieth percentile is closer to five weeks." Explain what that means. Most stakeholders, once they understand, prefer this to a false-precision date that will change.

7. **Keep all metrics off individual performance reviews.** This is non-negotiable. The moment any of these numbers becomes part of how an individual is evaluated, the numbers stop being true. State this explicitly to the team and to management. If management insists on individual metrics, explain Goodhart's Law. If they still insist, document that the numbers will no longer reflect what they believe they reflect.

8. **Review the metrics system itself in each quarterly retrospective.** Metrics can become stale or gameable over time. Ask: "Is this still the right thing to measure? Is anyone optimizing this number rather than the underlying reality?" The metrics are not sacred. They are a means to seeing clearly.

---

## Produce the artifact

The lesson handle is a short written document your team can actually use. It has four parts:

```
## Flow Metrics: [Team Name] — [Date]

### Three flow metrics we track

1. **Cycle time** (started → done)
   - Why: Tells us how long the system takes to finish work once we start it.
     A rising or wildly variable cycle time is the earliest signal that WIP
     or a bottleneck is forming.
   - How we track it: [tool / spreadsheet / board column timestamps]
   - Current baseline: [e.g., median 4 days, 85th percentile 11 days]

2. **Throughput** (items completed per week)
   - Why: The honest input to probabilistic forecasting. Not inflatable by
     re-estimation.
   - How we track it: [count from board at end of each week]
   - Current baseline: [e.g., 4–7 items/week over past 10 weeks]

3. **Work-item aging** (how long current in-progress items have sat)
   - Why: Real-time alarm for work that is quietly stuck. Surfaces the
     slow disasters before they become missed commitments.
   - How we track it: [board aging column / automated alert after N days]
   - Current threshold: [e.g., flag any item in-progress > 8 days]

---

### Output proxy we do NOT use as a target

**Proxy: velocity (story points per sprint)**

We still observe velocity directionally to notice large unexplained swings.
We do not report it as a target, commit to increasing it, or use it in
stakeholder or management conversations.

**Goodhart reason:** Any external pressure to increase velocity would produce
estimation inflation — stories re-estimated at higher point values without
any change in what we build or how fast we deliver it. The velocity number
would go up. Actual delivery speed would not. The measure would stop
reflecting what it is supposed to reflect.

---

### Diagram read: [CFD or cycle-time scatterplot] — [date range]

**Diagram type:** [CFD / cycle-time scatterplot]
**What I see:** [Describe the shape in plain language]

Example (CFD): "The 'In Progress' band widened by approximately 40% between
weeks 3 and 7, while the 'Done' band flattened. This signals a bottleneck
forming at the review stage — items are completing development but not moving
to done. WIP is growing. Recommend: inspect the review queue and consider a
WIP limit on the review column."

Example (scatterplot): "The main cloud sits between 2 and 6 days — reasonable
predictability. There are three outliers above 20 days in the past 8 weeks.
Two of them involve external API dependencies we didn't fully spike before
starting. One involved a requirement change mid-stream. Pattern: unspiked
external dependencies are our primary source of cycle-time variance."

**Named problem:** [one specific, named bottleneck, WIP problem, or
predictability issue — not a vague observation]

---

### Probabilistic forecast

**Scope:** [N items remaining]
**Historical throughput:** [min–max range, last N weeks]
**Forecast:**
- 50th percentile: done by [date / N weeks]
- 85th percentile: done by [date / N weeks]

We are NOT giving a single commitment date. We are saying: if throughput holds,
there is an 85% chance this finishes within [N] weeks. Scope reduction or team
change would shift this.
```

Fill this template out for a real team — even a past or hypothetical team you can reason about concretely. The value is in the reasoning you write down, not in perfect numbers.

---

## Pitfalls

**Pitfall 1: Using output proxies as targets (Goodhart failure)**
The tell: velocity is reported to management as a measure of team health, or a manager asks why velocity was lower this sprint. Fix: explicitly reframe velocity as a private directional signal and remove it from stakeholder reporting. Replace with throughput and cycle-time trends as the shared health picture.

**Pitfall 2: Comparing velocity across teams or people**
The tell: "Team A has velocity 48 and Team B has velocity 31, so Team A is more productive." Story points are not a currency. They are relative to the reference stories a team calibrated against, and those differ between teams. Comparing them is meaningless at best, destructive at worst — it pressures the lower team to inflate. Fix: never compare velocity numbers between teams. If you need cross-team comparisons, use throughput (items per week) with a note about item size distribution.

**Pitfall 3: Vanity metrics performing health upward**
The tell: the metrics that get reported to leadership always look good and never prompt a real question. The team would be embarrassed to report the metrics that actually tell the truth. Fix: ask explicitly: "What metric, if we reported it honestly, would make us look bad right now?" Then consider whether that is the metric that should be in the report.

**Pitfall 4: False-precision single-date forecasts**
The tell: the team gives a single completion date ("we'll be done by the 15th") with no range or confidence level. Two weeks later the date has shifted. Trust erodes. Fix: replace point forecasts with range forecasts. "The 85th percentile finish is week nine; the 50th percentile is week seven." Invest one conversation in explaining what this means to stakeholders — it pays back every time a date would otherwise slip.

**Pitfall 5: Metrics as performance ranking**
The tell: individual developer metrics exist anywhere in the system — commits, tickets closed, story points attributed to an individual. Fix: remove individual attribution from all delivery metrics. These numbers will be optimized rather than truthful the moment an engineer knows they are being watched. If performance evaluation is needed, it should be based on qualitative assessment, code review, peer feedback, and observed behavior — not gameable proxies.

**Pitfall 6: Measuring busyness instead of flow**
The tell: the team tracks utilization ("everyone is at ninety percent capacity") and celebrates high utilization as healthy. Cycle times are actually long. Fix: high utilization and high flow are not the same thing, and in complex knowledge work they often trade off against each other. A team at one hundred percent utilization has no slack for the unexpected, and unexpected things arrive constantly in software development. Track whether work is moving, not whether people are busy.

---

## Terms used

- **Flow metrics**: Measurements that describe how work moves through the delivery system — cycle time, lead time, throughput, work-item aging, flow efficiency. Measure the system, not individuals.

- **Output proxy**: A metric that counts activity or production rather than value or flow — velocity, commits, lines of code, tickets closed. Susceptible to Goodhart's Law when used as a target.

- **Goodhart's Law**: "When a measure becomes a target, it ceases to be a good measure." The structural principle that any metric tied to consequence will be optimized directly, causing it to decouple from the underlying reality it was meant to reflect.

- **Cycle time**: The elapsed time from when an item started active work to when it was genuinely done. Measures how long the system takes to process work once it begins.

- **Lead time**: The elapsed time from when a request was made (item entered the backlog) to when it was done. Includes queue time before work starts. What stakeholders experience as "how long that took."

- **Throughput**: The count of items completed per unit of time. The honest basis for probabilistic forecasting; not inflatable by re-estimation.

- **Work-item aging**: How long currently in-progress items have been in their current workflow state. A real-time alarm for work that is quietly stuck.

- **Flow efficiency**: The ratio of active work time to total elapsed time for an item. Usually surprisingly low; surfaces where time is lost in queues and handoffs rather than active work.

- **Cumulative flow diagram (CFD)**: A chart plotting cumulative item counts per workflow stage over time. Widening bands indicate growing WIP or bottlenecks; parallel bands indicate healthy flow.

- **Cycle-time scatterplot**: A chart where each completed item is a dot at its completion date and cycle-time duration. Tight low clouds indicate predictability; high outliers indicate occasional large unknowns.

- **Probabilistic forecasting**: Expressing a delivery forecast as a distribution — "85% of items finish within N days," or "85th percentile completion is week nine" — rather than a single false-precision date.

- **Vanity metric**: A metric chosen because it reliably looks good, reported upward to perform health while real flow problems remain unaddressed.

- **Story point inflation**: The Goodhart failure mode for velocity — teams re-estimate stories at higher point values in response to pressure to increase velocity, without any actual increase in delivery speed.

- **Estimation inflation**: The broader phenomenon of estimates growing to meet expected norms rather than reflecting honest assessment of effort or complexity.

- **WIP (Work-in-progress)**: Work that has been started but not yet completed. Excess WIP is the primary cause of long cycle times and poor flow.

- **Bottleneck**: The stage in the delivery system where work accumulates because demand exceeds capacity, constraining overall throughput.

- **Burndown chart**: A chart showing remaining work (items or points) over time within a sprint. Measures sprint-level completion but does not reveal flow or bottlenecks in the same way a CFD does.

- **Velocity**: Story points completed per sprint. Useful as a private directional signal; structurally dangerous as a reported target or cross-team comparison.

- **Definition of Done**: The shared quality gate that specifies what "done" genuinely means. Enforces the boundary that prevents premature closure distorting throughput or cycle time data.

- **Spike**: A time-boxed investigation into an unknown, producing knowledge rather than shippable code. Unspiked unknowns are the most common cause of outlier cycle times.

- **#NoEstimates**: An approach that replaces story-point estimation with direct throughput forecasting using item counts, avoiding the Goodhart failure modes of story-point systems.

---

## Going deeper

**Read:**
- Troy Magennis's work on probabilistic forecasting and Monte Carlo simulation in software delivery — his public writing on flow-based forecasting is the clearest available treatment of replacing false-precision dates with honest distributions.
- Daniel Vacanti's writing on actionable agile metrics — the most rigorous treatment of cycle time, lead time, and CFD interpretation available for practitioners.
- Goodhart's original paper (1975) is readable; the Marilyn Strathern formulation ("when a measure becomes a target, it ceases to be a good measure") is the generalization that matters for practice.

**Practice:**
- Take any backlog you have access to and compute historical throughput over the last eight to twelve weeks. Give a probabilistic forecast for the remaining items expressed as a 50th and 85th percentile range.
- Draw a rough CFD by hand from a task board's history — even a three-column board over four weeks. Name the shape you see. Is any band widening?
- Find one metric currently being reported upward in your organization. Write out the Goodhart analysis: what behavior does reporting this number as a target incentivize? Is that behavior the same as what the metric was meant to measure?
- In your next retrospective, bring the cycle-time data for the past sprint. Name the three slowest items. For each, tell the story of why it was slow. Look for patterns.

**Bridge to Rung 10 — The Architect:**
Rung 9 teaches you to see clearly. Rung 10 asks: given that you can see clearly, how do you change a delivery system that is not working well — especially when the process problems are entangled with organizational incentives, team maturity, command-and-control habits, and cargo-cult ritual? The metrics you learned to read here are inputs to a diagnosis. The next rung is about what you do with that diagnosis: how you redesign ceremonies, incentives, and working agreements from values rather than from received frameworks, and how you tell the difference between a team that has genuinely internalized agile principles and a team that is performing agile while delivering the same way they always have. The architect role is not about choosing the right framework. It is about understanding what is actually happening in a specific team in a specific context, and rebuilding the process around what that team actually needs.
