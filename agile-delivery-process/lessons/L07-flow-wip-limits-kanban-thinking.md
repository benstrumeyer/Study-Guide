# Flow, WIP Limits, and Kanban Thinking

> **The highway insight**: adding more cars past a critical density doesn't move more people — it creates a jam; the fix isn't a bigger road, it's fewer cars on-ramp at once.

**Tier:** Advanced  ·  **Lesson handle:** A real (or realistic) team board with WIP limits set per stage and rationale, plus a written diagnosis of two flow problems visible on that board and what each WIP limit does about them.

---

## Intuition

Picture a six-lane highway at 6 a.m. on a Tuesday. Cars flow smoothly at seventy miles an hour. Each driver gets full use of their lane. Nobody is braking. The system moves a lot of people in a short time even though the road is not packed.

Now picture the same highway at 5 p.m. on a Friday before a long weekend. The lanes are full. Nobody is moving. The vehicles have not disappeared — they are all still there — but the total number of people arriving at destinations per hour has collapsed. The highway looks maximally utilized. It is producing almost nothing.

The counterintuitive fix is not to add more lanes. More lanes fill up too, and merging traffic makes things worse. The fix is to meter the on-ramp — to limit how many cars enter per minute so that density never crosses the threshold where flow breaks down. The highway moves more people per hour at seventy percent full than at a hundred percent full. This feels wrong until you see it work.

Software teams hit the same physics. A team of eight with thirty items in progress is the Friday highway. Every engineer is "busy." Nobody is finishing anything. The standup is a list of in-progress items that have not moved in three days. The sprint review has nothing to demo. The deployment queue is full of things that are ninety percent done and have been ninety percent done for two weeks.

Work-in-progress limits — WIP limits — are the on-ramp meter. They say: before you start something new, you must finish something already in flight. That constraint feels like a slowdown. It is actually the thing that makes the whole system move faster, for the same reason the on-ramp meter moves more people per hour than an open merge at full saturation. This lesson is about why, and about reading a board well enough to see the jam before it buries the team.

---

## What's actually happening

### Delivery as flow, not as batches

A sprint is a batch: the team selects a set of items, commits to delivering them by a fixed date, and the clock runs. The sprint model is useful — it creates a rhythm, a forcing function to demo, a natural moment to inspect and adapt. But the sprint model can obscure whether work is actually flowing. A sprint can be "on track" while seven items are stuck at review, two engineers are blocked waiting for feedback, and one story has been in development for nine days straight. The burndown might look fine until the last three days.

Kanban thinking — and more broadly, flow thinking — shifts the lens. Instead of asking "how much did we commit and how much did we burn," it asks: "is work moving through the system continuously, and how fast?" The unit of health is not the sprint — it is the work item. Is this item moving? How long has it been sitting in this column? What is blocking it?

Work flows through stages. The exact stage names vary by team, but a typical board for a software team might have: **Backlog → Ready → In Development → In Review → In Test → Done**. Each column represents a state a work item can be in. The question flow thinking asks is not "is the team busy" but "is work moving left to right, and where is it stalling.

```mermaid
flowchart LR
    A[Backlog] --> B[Ready]
    B --> C[In Development]
    C --> D[In Review]
    D --> E[In Test]
    E --> F[Done]
```

**Flow thinking asks whether work is moving left to right through these stages, not whether people look busy.**

This is a genuinely different question. A team can be maximally busy — every engineer with a full plate — while work is not moving. The engineers are busy because they are each juggling four items, not because they are finishing items. Busyness is a property of individuals. Flow is a property of the system.

### WIP limits defined

A WIP limit is a cap on the number of items allowed in a given column at the same time. If the "In Development" column has a WIP limit of four, the fifth item cannot be pulled into development until one of the four moves to review. That is the whole mechanical definition. It is simple to state and surprisingly hard for teams to follow in practice, because the natural instinct when you are blocked on item A is to start item B rather than to sit with the discomfort of being blocked.

WIP limits work per column, and the right number for each column is something a team has to discover. A common starting heuristic is to set the limit at roughly the number of people who work that stage, sometimes plus one as a buffer. A team with three developers might start with a WIP limit of four on "In Development." But the actual useful number comes from watching the board over a few weeks and noticing where things pile up.

### Why WIP limits work: three compounding mechanisms

**First: they make bottlenecks visible.**

Without WIP limits, work piles up everywhere, so everywhere looks broken. With WIP limits, work piles up at the constraint. When the "In Review" column is constantly at its limit while "In Development" is empty and reviewers are overloaded, the board is showing you that review capacity is the bottleneck — the stage that is processing work more slowly than the stage feeding it. That diagnosis is valuable. Without flow thinking, the team might respond to "we're slow" by asking engineers to start more things in parallel, which makes the bottleneck worse. With flow thinking, they look at the filled column and ask: what does the review stage need — more reviewers, smaller reviews, a different review process?

The filled column is not the problem. The filled column is the board showing you where the constraint lives. Don Reinertsen, who wrote extensively on product development flow, uses the term "constraint" in exactly this sense: the stage that limits the throughput of the whole system. You cannot move more work through the system than the constraint allows, regardless of how fast every other stage runs. Making non-constraint stages faster just means work piles up faster at the constraint. The only thing that raises throughput is improving the constraint itself.

**Second: they kill context-switching.**

Context-switching has a real cognitive cost. When a developer is pulled off a task mid-flow to pick up something urgent, they pay a cost to re-establish mental context when they return. Research on this is consistent enough directionally to trust the qualitative finding even without precise numbers: the cost is real, it is not trivial, and it compounds when a person is juggling multiple half-done things simultaneously.

WIP limits attack this by making it structurally harder to start new work. If the "In Development" column is at its limit, the engineer who would normally pick up a new card is instead asked to help clear the existing work — review something, test something, pair on something stuck. This keeps individuals more focused and keeps the team moving in the same direction rather than everyone pulling their own thread.

**Third: they dissolve the 90%-done pile.**

This is perhaps the most insidious problem in software delivery, and the one that WIP limits address most directly. A work item that is ninety percent done is delivering zero value to users. It cannot be deployed. It cannot be tested in production. It cannot be demoed to a real customer. All the effort invested in it is locked up, unrealized, until the last ten percent finishes.

Teams without WIP limits accumulate these items naturally. An engineer finishes the hard part of a story, files a pull request, and then — because they need to stay busy and there is no structural reason not to — picks up the next story. Now they have two stories in progress. The first one is in review, slowly, while the second one is starting. Then something else comes in. The sprint ends with four stories at ninety percent and two delivered. All the effort invested in those four stories is invisible to the user.

WIP limits create pressure to finish before starting. The engineer who just filed a pull request, instead of immediately picking up the next card, is nudged by the limit to help unblock things that are stuck. Maybe they review someone else's PR. Maybe they help test something in staging. The goal is to clear the column, not to start new work. This is the "stop starting, start finishing" slogan that appears frequently in Kanban writing, and it is not a slogan — it is the mechanical consequence of enforcing a WIP limit.

### Kanban: pull-based continuous flow

The word "Kanban" comes from Toyota's manufacturing system — it originally referred to a signal card that authorized upstream production to create more of something only when downstream had consumed what was already made. The idea is a pull system: work is pulled into a stage only when that stage has capacity, rather than pushed in because it is ready.

In software, a pull-based board means that an engineer picks up the next card from "Ready" only when they have finished what they were working on and development capacity exists. Nobody assigns them work. Nobody pushes a card onto their plate. They pull from the ready queue when they have room. This is the Kanban mental model.

Compare that to Scrum's sprint planning: the team selects a batch of stories, commits to them as a set, and works through that batch over a fixed timebox. Both approaches can use a board. Both can have WIP limits. They are not mutually exclusive — many teams run sprints for planning rhythm while applying WIP limits inside the sprint to keep flow healthy. But the underlying philosophy differs: sprints commit to a batch and measure burn, while continuous Kanban flow measures throughput and lead time without batch commitments.

The choice between them is not ideological. Sprint batches are useful when the team needs the ceremony structure to stay coordinated and when the work is reasonably predictable. Continuous flow is more appropriate when the work is interrupt-driven, unpredictable in size, or when the overhead of sprint ceremonies is not worth it for the team's context. More on this below.

### Reading a board for flow problems

A board with WIP limits will show you problems if you know what to look for. There are three patterns worth recognizing.

```mermaid
flowchart TD
    Start[Look at the board] --> Q1{Column at or above WIP limit,\nwith items waiting upstream?}
    Q1 -->|Yes| P1[Filling column: bottleneck.\nFix the stage, don't raise the limit]
    Q1 -->|No| Q2{Item sitting in the same\ncolumn for many days?}
    Q2 -->|Yes| P2[Aging item: surface it.\nSwarm on it or cut it loose]
    Q2 -->|No| Q3{Item marked 'in progress'\nbut not actually moving?}
    Q3 -->|Yes| P3[Silent blocked work: flag it.\nAssign someone to resolve it]
    Q3 -->|No| Healthy[Board looks healthy]
```

**Three board symptoms point to three different fixes — none of them is "raise the WIP limit."**

**The filling column.** If a column is consistently at or above its WIP limit while the column to its left is waiting to push work in, that column is a bottleneck. The column is filling because it cannot process work as fast as it receives it. The response is not to raise the WIP limit — that just allows more items to pile up at the same constraint. The response is to ask what is making that stage slow and address the underlying cause: not enough reviewers, reviews too large, unclear review criteria, a single person who is the only one able to approve.

**Aging items.** An item that has been sitting in the same column for multiple days — or multiple sprints, in the extreme — is either blocked, forgotten, or has grown so large that nobody knows how to make progress. Most boards can show item age through color coding or a visible date. An old item sitting in "In Development" might mean the developer hit a problem they haven't surfaced. An old item in "In Review" might mean the review has been deprioritized. Either way, age is a signal. The right response is to surface the item explicitly: what is this, why is it stuck, do we need to swarm on it or cut it loose?

**Silent blocked work.** This is the most dangerous pattern. An item is blocked — it cannot progress because it is waiting for a decision, an API, a dependency, an approval — but there is no visible flag on the board indicating this. The item looks like it is in progress. It is not in progress. It is sitting there consuming a WIP slot, making the column appear full, while delivering nothing and hiding the fact that capacity is locked up on something immovable.

Silent blocked work is dangerous because it is invisible. The team does not discuss it in standups because the card says "In Development" and the developer does not want to admit they are stuck. The column fills up and others cannot pull new work in. The underlying blocker festers unaddressed. The fix is to make blocking a first-class event: a visible flag on the card, a standup mention, an explicit convention that blocked items do not consume WIP limit — they get flagged and someone is immediately assigned to resolve the block.

### When continuous flow beats sprints

The sprint model assumes a certain shape of work: stories that are sized reasonably, a team that can commit to a batch at the start of a cycle, and a delivery cadence that maps naturally to two-week windows. Many teams have this shape. Many do not.

Support teams, operations teams, incident-response teams, and platform teams with a heavy inbound request load often face work that is entirely interrupt-driven. The work arrives unpredictably, varies enormously in size, and frequently needs to be addressed within hours rather than two weeks. Trying to run sprints on this kind of work creates a recurring conflict: the team commits to a sprint goal, then three production incidents and eight urgent requests arrive during the sprint, and the sprint review is a series of explanations for why the committed work was not done. The sprint ceremony is generating overhead and friction without providing the planning and coordination benefits it is supposed to provide.

For genuinely interrupt-driven work, a continuous flow model with clear WIP limits, a well-ordered incoming queue, and explicit escalation rules works better. There are no sprint commitments to break. Work arrives, gets triaged into the queue in priority order, gets pulled as capacity opens, and gets measured by how long it takes to flow from arrival to resolution. Lead time and cycle time are the measures that matter, not sprint velocity.

This does not mean sprints are bad or that every team should abandon them. Sprints are excellent for product development teams building features, especially when coordination across multiple engineers on a coherent sprint goal is valuable. The point is that the ceremony structure should match the shape of the work, not be applied uniformly because it is the default.

### The measurement shift: lead time and cycle time

Utilization — how busy everyone looks — is the wrong measure. A team can run at a hundred percent utilization and deliver very little, because the work items are all in flight simultaneously, none finishing, all held up at bottlenecks. The highway at a hundred percent density is the illustration.

The measures that matter for flow are:

**Lead time**: the elapsed time from when a work item is requested (enters the backlog or queue) to when it is delivered (in production, in users' hands). This is the customer-felt measure. When a user requests a feature and asks when it will be ready, lead time is what they care about.

**Cycle time**: the elapsed time from when a team actively starts working on an item (pulls it into development) to when it is delivered. Cycle time excludes the waiting time in the backlog. It is the team's execution measure — how fast they move work through the system once they engage with it.

Both matter, and they tell different stories. A long lead time with a short cycle time means work sits in the backlog for a long time before being started — a capacity or prioritization problem. A short lead time with a long cycle time means items are being started quickly but finishing slowly — a flow or bottleneck problem. Seeing both together gives the full picture.

These are the measures that connect directly to the board. If you measure cycle time for completed items over a few weeks and plot them, you get a distribution: some items finished in two days, some in twelve. The spread tells you about predictability. A wide spread means your process is noisy — some things fly through, some get stuck, and you cannot easily tell which will be which when you start. A tight distribution means the process is more predictable. Narrowing cycle time variance is a genuine process improvement goal.

---

## The workflow (copy this)

1. **Map your actual stages.** List every meaningful state a work item passes through from "someone wants this" to "users have this." Do not invent idealized stages — use what actually happens. Common stages: Backlog, Ready for Development, In Development, In Review, In Test/QA, Ready to Deploy, Done. If your team has an "In Staging" or "Waiting for PM Sign-off" step that items actually sit in, put it on the board.

2. **Set a WIP limit for each active stage.** Skip the Backlog (it can be large) and Done (items leave there, not pile up). For each active stage, pick a starting limit. A rough heuristic: number of people who work that stage, plus one. Write the limit visibly on the column header. Treat this as a hypothesis to be adjusted — you will calibrate it over time.

3. **Enforce the pull discipline.** When a stage is at its WIP limit, the team does not push new work into it. Instead, they swarm: people upstream help clear the bottleneck by reviewing, testing, pairing — whatever moves items out of the full column. This feels unnatural at first and must be made an explicit team agreement.

4. **Make blocked work visible immediately.** Define a "blocked" flag (a physical sticker, a label, a card color) and establish that any item blocked must be flagged within one day. Blocked items are discussed at standup. The team assigns someone to resolve the blocker, not just to note it.

5. **Read the board at standup with flow eyes.** Instead of asking "what did you do yesterday, what will you do today," ask: what is the oldest item on the board and why is it still there? Which column is closest to its WIP limit? Are there any blocked flags that have been there more than a day?

6. **Measure cycle time for completed items.** Every time an item moves to Done, record when it was started and when it finished. After two to three weeks you have a distribution. Note the median and the spread. If an item is taking more than twice the median to get through, flag it as aging.

7. **Adjust WIP limits based on what you observe.** If a column never fills, the limit is too high — lower it. If clearing a column requires heroics every time, the limit may be realistic but the upstream process is broken — investigate why so much arrives at once. The limits are not set-and-forget; they are tuning parameters for the system.

8. **Review the board at a cadence.** Whether you run sprints or pure continuous flow, hold a regular retrospective on the board itself. Which bottleneck was most painful this cycle? Did the WIP limits help? What one change would make the most difference to cycle time?

---

## Produce the artifact

The artifact for this lesson is a board with WIP limits and a written diagnosis. Here is the template:

```
TEAM BOARD — [Team Name] — [Date]
===========================================================

COLUMN               WIP LIMIT   RATIONALE
-----------          ---------   ---------
Backlog              (unlimited) Items waiting to be refined and prioritized
Ready for Dev        6           Keeps 1-2 sprints of well-groomed work available
In Development       4           ~= team size (3 devs + 1 buffer); forces finish-first
In Review            3           2 reviewers; limit exposes when review is the bottleneck
In Test / QA         2           1 QA + 1 dev pairing; keeps test load manageable
Ready to Deploy      2           Staging is small; limit forces deployment frequency
Done                 (n/a)       Items exit; no limit needed

===========================================================
CURRENT BOARD STATE (snapshot or realistic scenario):

Backlog:       14 items
Ready:         5 items (limit: 6 — healthy)
In Dev:        4 items (AT LIMIT) — items: Story A (3 days), Story B (1 day),
                                           Story C (5 days), Story D (2 days)
In Review:     3 items (AT LIMIT) — items: Story E (6 days), Story F (1 day),
                                           Story G (4 days)
In Test:       1 item
Ready Deploy:  0 items
Done:          8 items this sprint

===========================================================
FLOW PROBLEM DIAGNOSIS

Problem 1: BOTTLENECK AT REVIEW
Observation: "In Review" is at its WIP limit (3/3). "In Development" is also
at its limit (4/4). Story E has been in review for 6 days. Story G for 4 days.
Development cannot push new items to review because review is full.

Root cause hypothesis: Review capacity is insufficient relative to development
output. Two possible causes: (a) reviews are too large and take too long to
complete; (b) the people who review are also the people developing, so reviews
get deprioritized when development demand rises.

What the WIP limit is doing about it: The Development column cannot accept new
items, which prevents engineers from starting fresh work and allows them to
swarm on review instead. Without the limit, developers would have already
pulled two more items into development, making the review pile larger and the
bottleneck more severe. The limit is surfacing the constraint.

Recommended action: At the next standup, the team should identify who can
review Stories E and G today. If both stories have been sitting due to
unclear review criteria or scope concerns, that is a separate problem —
surface it explicitly. Consider whether PR size is contributing to review
time and whether breaking reviews into smaller units would help.

---

Problem 2: AGING ITEM / SILENT BLOCKER IN DEVELOPMENT
Observation: Story C has been in "In Development" for 5 days. No blocked
flag is visible on the board. The item is consuming one of four development
WIP slots.

Root cause hypothesis: Story C is either silently blocked (the developer is
waiting for something — a design decision, an API endpoint from another team,
a clarification — and has not flagged it) or has grown much larger than
estimated once the developer started.

What the aging signal is doing: Because the board tracks item age (visible
by date), Story C's age is apparent. Without visible age data this item
would be invisible — just "in progress."

Recommended action: At the next standup, ask specifically about Story C.
If it is blocked, flag it immediately and assign someone to resolve the
blocker within 24 hours. If it has grown too large, consider splitting it:
deliver the working slice that exists and create a new story for the rest.
Do not let a 5-day item sit silently for another 5 days.

===========================================================
WIP LIMIT RATIONALE SUMMARY

- Development (4): Forces the team to finish before starting. With 3 developers,
  4 allows a small buffer for async handoffs without enabling everyone to juggle
  two full items simultaneously.

- Review (3): Deliberately tight. Review is historically where items stall on
  this team. A tight limit ensures review pressure surfaces early, forcing
  attention before the pile grows large.

- Test (2): QA is a singleton; limit of 2 allows one item to be actively tested
  and one to be ready, without creating a queue that hides test bottlenecks.
```

Adapt the column names, numbers, and diagnosis to your actual team. The important things are: the WIP limit for each active stage is visible and has a written rationale, and the diagnosis names observable facts on the board, a root cause hypothesis, and what the limit is doing about each problem — not just that a problem exists.

---

## Pitfalls

**Pitfall 1: No WIP limits at all — "everything is in progress"**
The tell: standups consist of engineers each listing three or four items they are working on. The review or demo has very few completed items despite a busy sprint. The board is full of cards spread across all columns.
Fix: Do not try to set perfect WIP limits on day one. Pick a number for each active stage — even a generous one like six or eight — and enforce it strictly. The discipline of enforcing any limit, even a loose one, builds the habit and surfaces the first bottlenecks. Tighten gradually as the team gets comfortable with the pull discipline.

**Pitfall 2: WIP limits set so high they never bind**
The tell: the team has WIP limits on the board but nobody ever reaches them. Items flow in and out without the limit ever creating pressure to finish something before starting something new. The board is decoration.
Fix: Audit the actual average items in each column over the last two weeks. If your average is four and your limit is ten, the limit is not doing anything. Lower it to five or six — just above the current average — and watch what happens. The goal is for the limit to occasionally bind and create the "finish before starting" pressure. If it never binds, it is not a limit.

**Pitfall 3: Measuring busyness instead of flow**
The tell: the team reports progress in terms of how much work was started or how many story points are in progress. Managers ask for "utilization" metrics. Nobody tracks how long items take from start to done.
Fix: Add cycle time tracking to Done items immediately. Even a simple spreadsheet works: started date, done date, elapsed days. After three weeks you have data. Use it in retrospectives. Ask: what was the median cycle time last sprint? What was the slowest item and why? Redirect conversations from "is everyone busy" to "is work flowing."

**Pitfall 4: Silent blocked work with no flagging convention**
The tell: items sit in a column for days with no blocked indicator. Standups do not surface blockers because nobody asks specifically about aging items. At the end of the sprint, the team discovers that three stories were blocked for most of the sprint.
Fix: Establish a clear blocked convention: a visual indicator on the card, an explicit norm that blocked must be flagged within 24 hours, and a standup habit of asking about the oldest item in each column. Make blocking a first-class event, not a private developer problem.

**Pitfall 5: Cargo-culting Kanban with no actual pull discipline or limits**
The tell: the team uses a Kanban board and says they "do Kanban" but engineers still have work assigned to them by managers, WIP limits are not enforced, and "pulling" means "being assigned." The board is a visualization tool, not a flow system.
Fix: Flow thinking requires actual pull — engineers choose what to pull from the ready queue based on capacity — and actual limits — the column cap is enforced, not advisory. If management is assigning work outside the system, the board cannot reflect reality and flow data is meaningless. The structural change is necessary, not just the tooling.

**Pitfall 6: Using sprints for genuinely interrupt-driven work**
The tell: the team commits to a sprint goal at the start of every two weeks, and every sprint ends with a lengthy explanation of why the committed work wasn't done because of production incidents, urgent requests, and emergent priorities. The team feels like they are always failing even though they are doing real and important work.
Fix: Acknowledge that the work's shape does not fit the sprint model. Move to a continuous flow approach with a well-ordered queue, explicit SLA tiers for different urgency levels, and WIP limits instead of sprint commitments. Measure lead time instead of sprint completion rate. This is not admitting defeat — it is matching the process to the reality of the work.

---

## Terms used

- **Flow**: the continuous movement of work items through stages from request to delivery, measured by whether items are moving and how fast, rather than by how busy individuals are.

- **Work-in-progress (WIP)**: all the work that has been started but not yet finished. High WIP means many half-done items, which ties up capacity and increases cycle time.

- **WIP limit**: a cap on the maximum number of items allowed in a given board column (or stage) at the same time. When the limit is reached, no new work can be pulled into that stage until an existing item exits.

- **Pull system**: a flow discipline in which work is pulled into a stage only when that stage has capacity, rather than pushed in because upstream work is ready. Prevents overloading stages.

- **Bottleneck**: the stage in a system whose processing rate is the slowest, limiting the throughput of the entire system. In flow thinking, the filled column under WIP limits reveals the bottleneck.

- **Context-switching**: the cognitive and time cost of moving between multiple active tasks. Each switch requires reloading mental context and incurs overhead; frequent switching reduces effective throughput.

- **90%-done pile**: the accumulation of work items that are largely complete but not finished, not deployed, and not delivering value. Large invested effort producing zero user value until the last piece arrives.

- **Board (task board)**: a visual representation of work items arranged by their current state, typically as columns. Used to make work visible and to expose flow problems.

- **Work-item aging**: how long a specific work item has been in its current column. Items with high age are likely blocked, stuck, or have grown unexpectedly — a signal for intervention.

- **Lead time**: the elapsed time from when a work item is requested or enters the queue to when it is delivered to users. The customer-felt measure of responsiveness.

- **Cycle time**: the elapsed time from when a team actively starts a work item to when it is delivered. The team's internal execution measure, excluding queue wait time.

- **Flow efficiency**: the ratio of active work time to total lead time. If an item takes ten days from request to delivery but only two days of those involved anyone actually working on it, flow efficiency is twenty percent. High wait time means low flow efficiency.

- **Continuous flow**: a delivery model in which work moves through the system item by item as capacity opens, without batch commitments or fixed sprint cycles. Measured by lead time and cycle time.

- **Kanban**: an approach to managing and improving work systems that emphasizes visualizing work, limiting WIP, and managing flow. Originates from Toyota's manufacturing pull system. The software usage is an adaptation of those principles.

- **Scrum**: a framework for iterative product development using fixed-length sprints, defined ceremonies, and defined roles. Complements or contrasts with Kanban depending on how it is applied.

- **Throughput**: the rate at which work items are completed and delivered, typically items per week or per sprint. A flow measure.

- **Sprint**: a fixed-length iteration (commonly two weeks) in Scrum during which the team commits to delivering a specific set of work and then reviews and retrospects.

- **Velocity**: the team's historical average of story points completed per sprint, used as a capacity signal for sprint planning. A batch measure, not a flow measure.

- **Blocker**: something preventing a work item from progressing — a dependency, an unanswered question, an external approval, a broken environment. Blockers that are not surfaced become silent blocked work.

---

## Going deeper

**Read:**
- Mary and Tom Poppendieck's *Lean Software Development* covers the flow and WIP concepts from a lean manufacturing perspective and explains why partially done work is waste.
- Donald Reinertsen's *The Principles of Product Development Flow* is the deep theoretical treatment of why WIP limits, batch size, and flow efficiency work the way they do. It is dense but the underlying logic is airtight.
- David Anderson's *Kanban: Successful Evolutionary Change for Your Technology Business* is the primary text for Kanban applied to software teams.

**Practice:**
- Take your current team board (or construct a realistic one) and apply the artifact template from this lesson. Set a WIP limit for every active column and write one sentence of rationale for each.
- For two weeks, track start date and done date for every completed item. At the end, compute median cycle time and note the two slowest items. Ask why they were slow.
- Run one standup focused entirely on the board rather than individuals: walk each column right to left (Done → Backlog), name the oldest item in each active column, and ask what needs to happen to move it.

**Bridge to Rung 8 — Designing the Ceremony Set:**
This lesson has focused on flow as a lens and WIP limits as a mechanical tool. You have seen that sprint batches and continuous flow are not opposites — they are different tools, each suited to different work shapes, and they can coexist. Rung 8 takes the ceremony question head-on: given a real team with real constraints — distributed members, mixed synchronous and asynchronous availability, high interrupt load, strong or weak documentation culture — which ceremonies should this team actually run, and in what mode? The decisions you make about flow and WIP limits (do we run sprints at all? do we need a planning ceremony or just a queue ordering session?) feed directly into ceremony design. When you can read a board for flow problems and choose between continuous flow and sprint batches deliberately, you are ready to design the whole ceremony set from scratch rather than inheriting Scrum by default.
