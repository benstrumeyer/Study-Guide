Agile Delivery Process. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/high-level-lesson.md)
5. [Why Iterate Empirical Vs Plan Driven](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L01-why-iterate-empirical-vs-plan-driven.md)
6. [Backlog And User Story](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L02-backlog-and-user-story.md)
7. [The Sprint Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L03-the-sprint-loop.md)
8. [Definition Of Ready And Done](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L04-definition-of-ready-and-done.md)
9. [Splitting Stories Vertical Slices](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L05-splitting-stories-vertical-slices.md)
10. [Estimation Ceremonies Points Velocity Noestimates](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L06-estimation-ceremonies-points-velocity-noestimates.md)
11. [Flow Wip Limits Kanban Thinking](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L07-flow-wip-limits-kanban-thinking.md)
12. [Designing Ceremony Set Async Sync](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L08-designing-ceremony-set-async-sync.md)
13. [Metrics That Dont Lie](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L09-metrics-that-dont-lie.md)
14. [Architect Adapt Not Cargo Cult](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/lessons/L10-architect-adapt-not-cargo-cult.md)
15. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/agile-delivery-process/dictionary.md)


Part 1. Index.

Agile & Team Delivery Process, How Teams Actually Ship, Beyond the Framework.
From "we do Scrum because the calendar says so" to designing a delivery process that actually fits the team, backlogs, cadence, slicing, flow, and honest metrics, vendor neutral and cargo cult free.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: why iterate at all: empirical vs plan driven process
L02: the backlog and the user story: a unit of value, not a spec
L03: the sprint loop: planning, standup, review, retro
L04: definition of ready and definition of done: shared quality gates
L05: splitting stories into vertical slices
L06: estimation ceremonies: points, velocity, and noestimates
L07: flow, wip limits, and kanban thinking
L08: designing the ceremony set: async vs sync
L09: metrics that don't lie
L10: the architect: adapt the process, don't cargo cult it


Part 2. Rubric.

Agile & Team Delivery Process, How Teams Actually Ship, Beyond the Framework: Self Assessment Rubric (1, 10).

Rate yourself honestly. Each level is a concrete capability threshold, not familiarity with the vocabulary, knowing the word "retrospective" is not the same as running one that changes how the team works next week. If you can do the thing described, on a real team, on demand, without a coach or senior lead steering you, you are at that level. If you have sat through the ceremony but never owned producing its outcome under the pressure of a real deadline and real disagreement, you are probably one level below. Process skill is judged by what happens weeks later: whether the work flowed predictably, whether the team adapted instead of cargo culting, and whether the ceremonies earned their cost in calendar time. Be ruthless, a team that "does Scrum" because the calendar invites exist is not the same as a team that delivers.
Note on specifics: Agile frameworks, ceremony names, and metric definitions vary across teams and across the published method guides, and much of the supporting literature is qualitative and contested in its particulars. This rubric intentionally names patterns (empirical process control, vertical slicing, WIP limits, flow metrics, definition of ready/done) rather than prescribing exact sprint lengths, point to hour conversions, ideal WIP numbers, or "correct" velocity figures, because the right values are local to a team's context and history. When a decision hinges on a precise figure, a team's actual cycle time, its real throughput, an appropriate WIP cap, derive it from that team's own recorded flow data rather than a remembered rule of thumb or a framework's default.


Part 3. Concepts.

Agile & Team Delivery Process, How Teams Actually Ship, Beyond the Framework: The CONCEPTS Ladder.

A team is handed a problem, "build the customer portal", and a calendar of meetings appears: planning on Monday, standup every morning, demo and retro on Friday. Most teams inherit this machinery without ever asking what each part is for, and the result is ritual without results: ceremonies performed because the calendar says so, a backlog that's a junk drawer, "done" that isn't, and a velocity number nobody believes. The insight that organizes this ladder is that agile delivery is not a set of meetings, it is empirical process control, the practice of doing work in short cycles so you can inspect a real result and adapt, applied to software where requirements are uncertain and discovery is the whole point. Everything else, backlogs, sprints, points, boards, WIP limits, metrics, is machinery in service of one goal: shorten the feedback loop between deciding to build something and learning whether it was right. This ladder builds the discipline from the ground up: understand why iterate, learn the unit of work and the cadence that processes it, install the quality gates that keep "ready" and "done" honest, slice work so every iteration ships something real, forecast without lying, manage flow rather than busyness, design the ceremony set deliberately, measure in ways that can't be gamed, and finally adapt the whole process to the team instead of cargo culting a framework. Each rung leans on the ones below: you can't manage flow (rung 7) until you can slice work small (rung 5); you can't design the ceremony set (rung 8) until you know what each ceremony is for (rung 3); you can't be an architect of process (rung 10) until you can measure it honestly (rung 9).
Beginner Why Iterate at All: Empirical vs Plan Driven Process.

Cluster: Empirical process control (inspect a real result, adapt) versus plan driven/waterfall (big sequential phases); when each fits, predictable work tolerates a plan, uncertain work needs iteration; agile as a family of values (working software, responding to change, collaboration) with frameworks as means not ends; the cost of iteration (replanning overhead) buying the option to be wrong cheaply.

The first thing to understand about agile delivery has nothing to do with meetings, it's a claim about uncertainty. When you build something nobody has built before, you cannot know the right requirements, the right design, or the right effort up front, because most of what you need to know is only discoverable by building a piece and looking at it. A plan driven approach (often called waterfall) assumes the opposite: that you can specify everything, then design, then build, then test, in big sequential phases, and it works fine when the work genuinely is predictable and well understood, like repaving a road you've paved a hundred times. Empirical process control is the alternative for uncertain work: proceed in short cycles, each ending in a real inspectable result, and use what you learn to adjust the next cycle. The cycle is the unit of learning. This is why iteration costs more in overhead, you replan more often, you hold ceremonies, and that cost is the price of an option: the option to discover you were wrong while the mistake is still one cycle deep instead of one project deep.

The word "agile" names a family of values, not a single procedure, favoring working software over exhaustive documentation, responding to change over following a fixed plan, and close collaboration over contract negotiation. Frameworks like Scrum, Kanban, and XP are concrete machinery built on top of those values, and they are means, not ends. The beginner's most important realization is that a team can perform every ceremony of a framework and still be utterly plan driven and rigid underneath, and another team can hold almost no formal ceremonies and be deeply agile in the way that matters: short loops, honest feedback, real adaptation. Judging a process by whether it iterates and adapts, not by whether it has the right meetings on the calendar, is the foundation everything else rests on.

Handle: Take one real piece of work and write a half page deciding whether it's better served by a plan driven or an iterative approach, naming the specific uncertainties (or lack of them) that drive the choice, and what the "inspectable result" at the end of the first cycle would be.
Beginner The Backlog and the User Story: A Unit of Value, Not a Spec.

Cluster: The user story as a value statement from a user's point of view; the story as a placeholder for a conversation, not a frozen spec; acceptance criteria stating "working" in observable terms; story vs task vs bug; the backlog as a priority ordered list, refined at the top and rough at the bottom; not a junk drawer where every idea lives forever.

If iteration is the engine, the backlog is the fuel line and the user story is the unit of fuel. A user story is a small statement of value written from a user's point of view, "as a billing admin, I want to export invoices so I can reconcile them against my ledger", and its job is not to fully specify the work but to name a slice of value and trigger a conversation. The format itself (the who, the what, the why) is just a forcing function to keep the value in view; the deep idea is that the story is a promise to talk, not a frozen requirements document handed across a wall. To make "working" concrete, a story carries acceptance criteria: observable conditions that say what must be true for the story to count, "the export includes all invoices in the selected date range and downloads as CSV." Those criteria are what the team will check at the end; they turn a vague wish into something testable.

A healthy backlog has structure. It is ordered by priority, so the team always knows what matters most, and it is refined like a funnel, the items near the top are small, clear, and ready to work, while items near the bottom are rough sketches that will be sharpened (or deleted) as they rise. The beginner learns three distinctions that prevent constant confusion: a story is a slice of user visible value, a task is a step the team takes to build a story (and isn't independently valuable), and a bug is broken existing behavior. And the beginner learns the discipline that keeps a backlog usable: it is not a junk drawer where every passing idea lives forever, accumulating until nobody can find anything. Items that won't be done soon and aren't worth refining get cut, because a backlog of a thousand someday maybes is functionally the same as no backlog at all.

Handle: Take one feature idea and write it as a user story with a value statement and three observable acceptance criteria, then add two more backlog items beneath it, labeling each as story, task, or bug, and order the three by priority with a one line reason.
Novice The Sprint Loop: Planning, Standup, Review, Retro.

Cluster: The iteration cadence, planning (pull a believable amount of refined work, agree a goal), daily standup (sync to surface progress and blockers, not a manager status report), review/demo (show real working software, get feedback), retrospective (inspect the process, commit to one or two concrete changes); what each is for and its failure mode; timebox versus a meeting that runs until "done."

The sprint loop is the most recognizable shape of agile delivery: a fixed length iteration (commonly a week or two) bracketed by four ceremonies, each with a distinct purpose. Planning opens the loop, the team pulls a believable amount of already refined work from the top of the backlog and agrees on a goal that makes the iteration cohere ("this sprint, billing admins can export invoices"). The whole skill of planning is honesty about capacity; its failure mode is overcommitment, pulling in more than the team can finish so the sprint ends in a pile of half done work. The daily standup is a short, timeboxed sync for the team to surface progress and, far more importantly, blockers, so someone can clear them today. Its failure mode is the status report: each person reciting yesterday's activities to a manager instead of the team coordinating with each other, which turns a thirty second blocker surfacing into a daily theater of looking busy.

The back half of the loop is about feedback and improvement. The review (or demo) is where the team shows real working software to stakeholders and gets the only feedback that counts, reactions to a thing that actually runs, not to a status slide. Its failure mode is having nothing real to show, which usually means the work was sliced horizontally (rung 5) and nothing is demonstrable yet. The retrospective turns the lens on the team's own process: what helped, what hurt, and, critically, one or two concrete changes to try next iteration. The retro's failure mode is the most insidious in all of agile: surfacing the same complaint every two weeks with no action ever taken, which trains the team that the retro is venting theater and quietly kills its credibility. Underlying all four is the idea of the timebox, a ceremony ends when its time is up, with whatever was accomplished, rather than running until someone declares it "done," because an unbounded meeting is how a team loses its whole day.

Handle: For one real (or realistic) iteration, write the four ceremonies as a one page playbook: the planning goal and the work pulled, three standup style blocker check ins, what you'd demo at review, and a retro that ends in exactly one or two concrete changes, not a list of complaints.
Novice Definition of Ready and Definition of Done: Shared Quality Gates.

Cluster: Definition of Ready as the gate an item passes before being committed (clear value, acceptance criteria, dependencies known, small enough, no blocking unknowns); Definition of Done as the gate an item passes before counting as finished (reviewed, tested, merged, deployed, docs); both as team agreements not universal laws; preventing the two lies ("ready to start" / "it's done"); a DoD missing testing/deploy as hidden invisible work.

A team that doesn't agree on what "ready" and "done" mean will lie to itself constantly, not maliciously, but because those words are slippery and everyone fills them in differently. Two explicit shared agreements fix this. The Definition of Ready is the gate a backlog item must pass before the team commits to working it: the value is clear, acceptance criteria exist, dependencies are known, the item is small enough to finish in one iteration, and there are no blocking unknowns that should have been spiked first. Its purpose is to stop half baked work from entering a sprint and stalling halfway through when someone discovers a question nobody answered. The DoR is what gives the team the standing to say "this isn't ready yet" instead of dutifully starting work that's doomed to stick.

The Definition of Done is the gate at the other end, the checklist an item must pass before it counts as finished: code reviewed, tests written and passing, merged, deployed to the appropriate environment, documentation updated, whatever the team agrees "done" requires. Its purpose is to kill the most expensive lie in software, "it's done" meaning "it works on my machine and I haven't tested, reviewed, or deployed it." The deep idea is that both are team agreements, not universal laws handed down from a methodology, a regulated medical team's DoD includes things a weekend hackathon's never would, and that's correct. The most common and damaging failure is a Definition of Done that omits the invisible but essential steps, testing, review, deployment, because then every "done" item is secretly carrying unfinished work, and the team accumulates a hidden backlog of almost finished things that explodes at release time. A complete DoD makes that hidden work visible as part of the work, where it can be planned and estimated.

Handle: Write a Definition of Ready (5, 7 checks) and a Definition of Done (5, 7 checks) for one real team, then take one backlog item and walk it through both gates, naming exactly where it would currently fail each.
Intermediate Splitting Stories into Vertical Slices.

Cluster: Splitting a too big story into smaller stories that each deliver end to end value (a thin vertical slice through UI, logic, data) versus horizontal layers that deliver nothing demonstrable until the end; real splitting patterns (workflow step, business rule, happy path then edges, data variation, interface); why slices matter (independently shippable, demoable, reversible, real feedback every iteration); recognizing and refusing a fake split.

The single most leveraged skill in iterative delivery is splitting work vertically. A story too big to finish in one iteration has to be broken up, and the wrong way, the intuitive way, is to break it into horizontal layers: "do all the database this sprint, all the backend next, all the UI after." That feels organized but it's a trap, because at the end of every iteration there is nothing to demo, no working slice of value, just inventory of half a system that can't be inspected, can't be shipped, and teaches the team nothing until the big integration at the end (which is exactly when waterfall's risks come roaring back). The right way is a vertical slice: a thin cut that goes all the way through, a sliver of UI, the logic behind it, the data underneath, so that even the smallest slice is a real, working, demonstrable piece of value.

There are well known splitting patterns that make this practical: split by workflow step (build the part where the admin selects the date range before the part that schedules recurring exports), by business rule (handle the simple tax case before the seven special jurisdictions), by happy path then edge cases (make the common case work end to end, then add the error handling and unusual inputs as their own slices), by data variation (one currency before all currencies), or by interface (the API before the polished UI). The skill is picking a pattern that yields slices each of which a user could actually use. Why it matters compounds every iteration: a vertical slice is independently shippable (you can release it alone), demoable (you get real feedback), and reversible (small changes are cheap to undo), so the team learns from reality continuously instead of betting everything on one big integration. The intermediate also learns to refuse a fake split: a "story" that's really just a task ("write the database migration") with no user visible value isn't a smaller story, it's a horizontal layer wearing a costume, and accepting it reintroduces the very problem slicing was meant to solve.

Handle: Take one story too big for a single iteration and split it into 3, 5 vertical slices using a named pattern, where each slice is something you could demo on its own, then write one sentence identifying a fake (horizontal) split you rejected and why.
Intermediate Estimation Ceremonies: Points, Velocity, and NoEstimates.

Cluster: Relative sizing with story points (planning poker, comparing to a reference story, not guessing hours); velocity as a capacity signal not a productivity target; the NoEstimates alternative (slice work small and uniform, forecast by counting throughput); what points are really for (surfacing scope/complexity disagreement in conversation); failure modes (points as hours, velocity weaponized, cross team comparison, inflation under pressure); choosing point based vs count based by work uniformity and forecast need.

Teams need to forecast, "roughly how much of this can we do, and by when?", and several estimation ceremonies exist to produce that forecast, each with a sharp edge. The most common is relative sizing with story points: instead of guessing hours (which humans are terribly calibrated at), the team sizes each story relative to a reference story, "this is about twice the one we did last month", often via planning poker, where everyone reveals an estimate simultaneously to avoid anchoring on the loudest voice. The crucial, almost always missed point is what story points are really for: the disagreement is the product. When two engineers throw a 2 and an 8 for the same story, the conversation that follows, "wait, what are you including?", surfaces a hidden assumption about scope or complexity, and that is the value, far more than the final number. Velocity is then the team's average points completed per iteration, useful purely as a capacity signal for "how much to pull next time," never as a productivity score.

The failure modes are predictable and severe, and almost all stem from treating an abstract, relative, conversational tool as if it were a precise unit of work. Points get treated as hours, collapsing the abstraction that made them useful. Velocity gets weaponized, managed as a number to maximize or compared across teams (which is meaningless, since each team's points are calibrated to its own baseline), and the instant velocity becomes a target, it gets gamed: estimates inflate, "story point inflation" sets in, and the number stops measuring anything. Because of all this friction, many teams adopt the NoEstimates alternative: rather than sizing each item, slice the work small and roughly uniform (which the vertical slicing skill from rung 5 makes possible), then forecast by counting throughput, "we finish about six items a week, there are thirty left, so about five weeks." The intermediate's judgment is choosing between them: point based estimation when work varies a lot in size and the conversation is valuable; count based forecasting when work can be sliced uniformly and the org just needs a credible date without the ceremony overhead.

Handle: Take a small set of stories and forecast them two ways, relative story points with a named reference story, and a NoEstimates count based throughput forecast, then write a short note on which you'd use for this work and the one failure mode (points as hours, weaponized velocity, etc.) you're most exposed to.
Advanced Flow, WIP Limits, and Kanban Thinking.

Cluster: Delivery as a flow of work through stages; work in progress limits (capping items per stage so the team finishes before starting); why limiting WIP raises throughput (exposes bottlenecks, kills context switching and the 90% done pile); reading a board for flow problems (filling columns, aging items, silent blocked work); Kanban's continuous pull based flow vs Scrum's timeboxed batches; when continuous flow beats sprints; lead time and cycle time as the real measures, not busyness.

There's a different lens on delivery than the sprint batch, seeing work as a continuous flow through stages (to do, in progress, in review, done) and managing the flow itself. The central instrument is the work in progress (WIP) limit: a cap on how many items are allowed in a stage at once. It sounds like a constraint that would slow you down, and it's the opposite. When a stage's WIP is capped, you can't start something new until you finish something, which forces the team to swarm on completing work rather than spreading itself across a dozen simultaneously half done items. This raises throughput for three compounding reasons: it exposes bottlenecks (the stage that keeps filling up is your constraint, now visible), it kills context switching (the silent tax of juggling many things at once), and it dissolves the pile of 90% done work that represents enormous invested effort delivering zero value because nothing is actually finished. Limiting how much you start is how you finish more.

This is the heart of Kanban thinking: continuous, pull based flow, a new item is pulled into a stage only when there's capacity, rather than Scrum's timeboxed batches where a fixed scope is committed for a fixed iteration. The advanced practitioner can read a board for flow problems the way a doctor reads a chart: a column that keeps filling is a bottleneck; items that sit untouched for days are aging and probably stuck; blocked work sitting silently with no flag is the most dangerous, because it's invisible decay. And they can judge when continuous flow beats sprints: a team drowning in interrupt driven, unpredictable work (support, ops, incident prone systems) is poorly served by committing a fixed sprint scope that gets blown up on day two, and is far better served by continuous flow with WIP limits. The deepest shift is in what you measure: not how busy everyone looks (a team can be 100% busy and deliver nothing, all of it half done), but lead time (how long from request to delivered) and cycle time (how long from started to delivered), the real, customer felt measures of whether work is actually flowing.

Handle: Take a real team's board (or a realistic one), set WIP limits on each stage with a one line rationale, then diagnose two flow problems visible on it (a bottleneck column, aging items, or silent blocked work) and say what each WIP limit would do about them.
Advanced Designing the Ceremony Set: Async vs Sync.

Cluster: Designing which ceremonies a team runs, how often, in what mode, rather than inheriting a default calendar; deciding what needs synchronous real time collaboration (design debate, contentious prioritization, incident) versus what works async (written standup, recorded demo, continuous refinement); weighing timezones, focus time, seniority; the aggregate focus time cost of recurring meetings; failure modes of too async (drift, silent blockers, decisions nobody made) and too sync (meeting overload, no maker time); defending a ceremony by the decisions it produces.

By this rung you know what each ceremony is for (rung 3), so now you earn the right to design the set rather than inherit it. The default calendar, daily synchronous standup, sync planning, sync review, sync retro, all in real time, is one configuration, not a law, and for many teams it's wrong. The core design question for every ceremony is: does this genuinely need synchronous, real time collaboration, or would it work better asynchronously? Some things truly need everyone present at once: a design debate with rapid back and forth, a contentious prioritization where people need to negotiate live, an incident where coordination must be instant. Other things work as well or better async: a written standup (each person posts progress and blockers in a channel, readable on anyone's schedule), a recorded demo stakeholders watch when they can, a backlog continuously refined in writing rather than in one big meeting. The designer matches mode to need.

This design is constrained by the team's real situation. A team spread across many timezones can't hold a sync standup that isn't 6am for someone, so async becomes a necessity, not a preference. A team of senior engineers who need long unbroken focus time to do deep work is wrecked by a calendar shredded into meeting sized fragments, where the aggregate focus time cost of "just a few recurring meetings" is enormous, every recurring sync meeting is a tax multiplied by attendees by frequency by weeks. But the failure modes run in both directions. Go too async and you get drift (the team slowly diverging with no shared moment to realign), silent blockers (a problem posted in a channel nobody read for two days), and decisions nobody actually made (a thread that petered out with no resolution). Go too sync and you get meeting overload and no maker time, a team that spends its days coordinating and its nights actually building. The advanced skill is holding the tension and defending every ceremony by the decisions it produces: a meeting that doesn't produce a decision or unblock someone is a candidate for deletion or downgrade to async, and the meeting set is a designed system that evolves as the team changes, not a fixed ritual carved at the team's founding.

Handle: Redesign one team's full ceremony set: for each ceremony decide keep/cut/async ify with a one line justification tied to what decision it produces, account for the team's real timezones and focus time needs, and state the one too async and one too sync failure mode you're guarding against.
Expert Metrics That Don't Lie.

Cluster: Choosing and interpreting flow metrics (cycle time, lead time, throughput, work item aging, flow efficiency) over output proxies (velocity, commits); why output proxies get gamed once they become targets (Goodhart's law); reading a cumulative flow diagram or cycle time scatterplot to diagnose bottleneck/growing WIP/unpredictability; probabilistic forecasting ("85% finish within N days") over false precision; metrics for the team to inspect its own system; metrics as ranking destroying their truth; spotting a vanity metric performing health upward.

At the expert level you stop trusting metrics that feel like progress and start using ones that reveal the system. The trap is output proxies, velocity, commit counts, lines of code, tickets closed, which measure activity, not value, and which share a fatal property: the moment any of them becomes a target, it gets gamed. This is Goodhart's law, "when a measure becomes a target, it ceases to be a good measure", and it's not a moral failing, it's mechanical: tell people their velocity must go up and velocity will go up, by inflating estimates, not by delivering more. The metrics that resist this are flow metrics, because they measure the system's behavior rather than individual output: cycle time (started to done), lead time (requested to done), throughput (items finished per period), work item aging (how long in progress items have been sitting), and flow efficiency (the fraction of cycle time that was actual work versus waiting). You can't fake a low cycle time without actually finishing work faster.

The expert can read these metrics as diagnostics. A cumulative flow diagram shows each stage as a band over time, a widening band means growing WIP and a forming bottleneck; parallel bands mean healthy flow. A cycle time scatterplot shows every completed item by how long it took, a tight low cloud means predictable delivery, a few wild outliers high above mean something occasionally goes very wrong (usually an unspiked unknown). From the scatterplot you can forecast probabilistically: not the false precision lie "it'll be done in 9 days," but "85% of items historically finished within N days, so plan around that," which honestly communicates the uncertainty. Two principles govern all of this. First, metrics exist for the team to inspect its own system and improve it, they're a mirror, not a scoreboard. Second, and absolutely load bearing: the instant a metric is used to compare or rank people, it stops measuring anything true, because everyone starts optimizing the number instead of the work. The expert can also spot the vanity metric, a number chosen because it always looks good and gets reported upward to perform health, while the real flow (the cycle time, the aging blocked items) quietly rots underneath.

Handle: For one team, pick three flow metrics to track and name one output proxy you're deliberately not using as a target (with the Goodhart reason); then read a cumulative flow diagram or cycle time scatterplot (real or sketched) and write the one bottleneck or predictability problem it reveals plus a probabilistic forecast you'd give from it.
Master The Architect: Adapt the Process, Don't Cargo Cult It.

Cluster: Diagnosing how a team actually delivers and redesigning its process from values and constraints rather than installing a brand name framework wholesale; distinguishing genuine agility (short loops, real adaptation, working software, honest metrics) from cargo cult agile (ceremonies as ritual, nothing adapts, label hides command and control); assembling the right mix for a given team (size, distribution, domain risk, regulation, maturity) and evolving it; naming why a struggling team's process fails; re engineering incentives and feedback loops; explicit trade offs (predictability vs adaptability, ceremony cost vs coordination, autonomy vs alignment); the framework as a starting template to adapt, never a law to obey.

The architect's job is to make good delivery the default behavior of a team, and that requires treating process as something you design from first principles, the team's values and constraints, rather than something you install from a box. The defining diagnostic skill is telling genuine agility from cargo cult agile. Genuine agility is recognizable by outcomes: short feedback loops, the team actually changing course based on what it learns, working software shipped continuously, and honest metrics the team uses on itself. Cargo cult agile is the imitation, every ceremony performed on schedule, the right words used in every meeting, story points and burndown charts everywhere, while nothing actually adapts, the backlog is dictated from above, and the "agile" label is a costume over an unchanged command and control reality. (The name comes from the post war cargo cults that built mock airstrips and control towers out of straw, performing the rituals of the airfields they'd seen, and waited for the planes to land. The planes did not land. Ritual without the underlying system produces nothing.) An architect refuses to be fooled by the rituals and judges only by whether the team learns and delivers.

From there, the architect assembles the right mix for the team actually in front of them, because there is no universal correct process. A small co located team building a low risk product needs almost no ceremony, lightweight backlog, continuous flow, a quick weekly sync. A large, distributed team in a regulated domain needs heavier quality gates in its Definition of Done, more deliberate async coordination, and stronger traceability. The variables are real: size, distribution, domain risk, regulatory constraint, and maturity all push the design in different directions, and the design must evolve as the team learns, what fits a five person startup breaks at fifty people. The capstone is diagnosis and cure: when a team is struggling, the architect can name why, chronic overcommitment in planning, no Definition of Done so work is never truly finished, velocity weaponized until it's gamed, meeting overload with no maker time, retrospectives that surface the same pain forever with no follow through, horizontal slicing so nothing's ever demoable, and then re engineer the incentives and feedback loops so the healthy behavior becomes the path of least resistance rather than an act of heroism. Throughout, the architect holds the trade offs explicit: predictability versus adaptability, the cost of ceremony versus the cost of poor coordination, team autonomy versus organizational alignment. And the deepest principle, the one that separates a process architect from a framework salesperson: the framework is a starting template to be adapted to the team, never a law for the team to obey, the moment the team serves the process instead of the process serving the team, the whole thing has inverted.

Handle: Produce an architect's process blueprint for one real team: its constraints (size, distribution, domain risk, maturity), the mix of backlog discipline, cadence, flow management, quality gates, and metrics you'd assemble, the explicit trade offs you're choosing, and a concrete diagnosis and cure for one real reason this team's delivery is currently failing, plus one symptom of cargo cult agile you'd watch for.


Part 4. High Level Lesson.

Agile & Team Delivery Process, How Teams Actually Ship, Beyond the Framework.

A team gets handed a problem and a calendar of meetings appears: planning Monday, standup every morning, demo and retro Friday. Most teams inherit this machinery without asking what each part is for, the result is ritual without results. The idea that organizes this whole lesson: agile delivery is not a set of meetings, it is empirical process control, doing work in short cycles so you can inspect a real result and adapt, applied to software because requirements are uncertain and discovery is the point. Backlogs, sprints, points, boards, WIP limits, metrics, all of it is machinery in service of one goal: shorten the feedback loop between deciding to build something and learning whether it was right.

By the end of Level 10 you'll be able to: tell whether a piece of work should be planned or iterated; write a backlog and stories that actually trigger useful conversations; run a sprint loop whose four ceremonies each do their job; hold quality gates that keep "ready" and "done" honest; split big stories into thin vertical slices that ship real value every cycle; forecast without lying to yourself or your stakeholders; manage flow instead of busyness; design a ceremony set on purpose instead of inheriting one; measure delivery with numbers that can't be gamed; and diagnose and redesign a team's whole process instead of installing a framework and hoping.

How to use this lesson: it's a self contained ten level course, read it top to bottom once, then use it as a reference. Each level builds on the ones below: you can't manage flow (7) until you can slice work small (5); you can't design ceremonies (8) until you know what each one is for (3); you can't architect a process (10) until you can measure it honestly (9).

The 10 Level Map.

Level 1 Beginner, Why Iterate at All: Empirical vs Plan Driven Process.

Concepts: empirical process control vs. plan driven/waterfall; when each fits; agile as a family of values with frameworks as means; the cost of iteration as the price of an option.

Teaching: Software work is mostly cave exploration wearing a road paving hat. Paving a known road between two towns is fully specifiable up front, the terrain is surveyed, the unknowns are small, so a plan, followed well, beats iteration. Exploring an unmapped cave is different: you can't plan the whole route because it doesn't exist yet in knowable form. You go a safe distance, stop, inspect what's real, and let that inspection decide the next move. Empirical process control is the systematic version of the cave explorer's instinct: proceed in short cycles, each ending in a real, working, inspectable increment, not a status report, not "90% done", and use what you learn to adjust the next cycle. The cycle is the unit of learning.

Plan driven (waterfall) development divides work into sequential phases, requirements, design, build, test, deploy, substantially completing each before the next. It's a factory line: it works when requirements are genuinely stable and the team has done similar work before, because the cost of change grows the later in the sequence you discover you need it. Three forces push real software work toward the empirical end instead: requirements are discovered, not collected (users rarely know what they want until they see something); technical complexity compounds unexpectedly through interaction effects nobody predicted; and the domain itself changes underneath a plan that was accurate when written.

"Agile" names a family of values, working software over comprehensive documentation, responding to change over following a plan, customer collaboration over contract negotiation, individuals/interactions over process/tools, not a procedure. Scrum, Kanban, and XP are frameworks: concrete machinery built on those values, means rather than ends. The critical beginner realization: a team can run every ceremony of a framework and still be plan driven and rigid underneath, while a team with almost no formal ceremony can be deeply agile, short loops, honest feedback, real adaptation. Judge a process by whether it inspects and adapts, not by whether the right meetings are on the calendar.

None of this is free. Iteration costs real overhead, replanning constantly instead of once, scope ambiguity that some stakeholders read as lack of commitment, and a real risk of accumulating technical debt faster if "working increment" discipline slips. That cost is the price of an option: the option to discover you're wrong one cycle deep instead of one project deep. In genuinely low uncertainty work, a known migration, a fully specified regulatory form, that option isn't worth buying, and applying iteration there just burns ceremony overhead with no learning benefit. The skill is honest, work by work assessment of which condition you're actually in, asking how well understood the requirements are, how much prior experience the team has with this class of work, how stable the context is, and how costly a late discovered wrong assumption would be.

Prove it: Take one real piece of work and write a half page deciding whether it's better served by a plan driven or iterative approach, naming the specific uncertainties (or lack of them) driving the choice, and what the inspectable result at the end of the first cycle would be.

Level 2 Beginner, The Backlog and the User Story: A Unit of Value, Not a Spec.

Concepts: user story as a value statement from the user's point of view; story as a placeholder for a conversation, not a frozen spec; acceptance criteria stating "working" in observable terms; story vs. task vs. bug; the backlog as a priority ordered funnel, refined at top and rough at bottom, not a junk drawer.

Teaching: If iteration is the engine, the backlog is the fuel line and the user story is the unit of fuel. A story is a small statement of value from a user's point of view, "as a billing admin, I want to export invoices so I can reconcile them", and its job is not to fully specify the work but to name a slice of value and trigger a conversation. Ron Jeffries' three C model captures this: Card (the thin reminder), Conversation (the back and forth where shared understanding actually forms), Confirmation (the acceptance criteria that settle what "done" means). Treating the card as a frozen spec, wireframes, schema sketches, edge cases baked in before anyone talks, turns a coordination tool into a wall; it suppresses the very conversation the format exists to trigger.

Acceptance criteria make "working" testable rather than a feeling: observable, from the user's perspective, specific enough to test without being a full requirements doc (three to eight per story is a reasonable range). Writing them is often where the real conversation happens, someone starts listing conditions and discovers nobody agrees what happens on an expired email, and that discovery, before code is written, is the entire point.

Three distinctions prevent constant confusion: a story is user visible value; a task ("write the migration script") supports delivery but has no independent value and can't be prioritized against user needs; a bug is broken existing behavior, distinct from new value. Conflating tasks with stories inflates a backlog with work that isn't really commensurable with what users need.

A healthy backlog is ordered by priority as a position, not a label, there is exactly one item at position one, and shaped like a funnel: refined and sprint ready at the top, rough sketches at the bottom that will be sharpened or deleted as they rise. Backlog refinement (grooming) is the continuous activity, reviewing, sharpening criteria, splitting oversized items, reordering, deleting, that keeps the top ready without a discovery session mid sprint. The most common failure is the junk drawer backlog: hundreds of items nobody remembers adding, false comfort that "everything is covered," and refinement sessions wasted triaging noise instead of preparing real work. Pruning is a feature, not a failure, a short list of thirty well understood items beats six hundred where only the first thirty will ever be built.

Prove it: Write one feature as a user story with a value statement and three observable acceptance criteria, then add two more backlog items beneath it labeled story/task/bug and ordered by priority with one line reasons.

Level 3 Novice, The Sprint Loop: Planning, Standup, Review, Retro.

Concepts: the iteration cadence, planning (pull believable work, agree a goal), daily standup (surface progress and blockers, not a status report), review/demo (real working software, real feedback), retrospective (inspect the process, commit to one or two concrete changes); each ceremony's purpose and failure mode; timebox vs. a meeting that runs until "done."

Teaching: A sprint is a heartbeat, not a deadline: four chambers firing in sequence, each answering a different question. Planning answers "can we build something coherent given what we know about scope and capacity?" The team pulls a believable amount of already refined work and agrees a sprint goal, one sentence naming the outcome the sprint serves, not "complete all the stories." A real goal lets the team renegotiate mid sprint ("does this still serve the goal?") when something proves harder than expected; without one, every story is equally load bearing and nothing can flex. The core skill is honesty about capacity, not clever decomposition, most teams face social pressure to fill the sprint to look capable, and the result is overcommitment: a pile of half done work at sprint end that counts as zero against a real Definition of Done.

The daily standup answers "are we on track, and is anything blocking that?" It is a blocker clearance mechanism, not a status report, the audience is teammates, not a manager, and the tell for a corrupted standup is directional: if everyone reports to one person instead of talking to each other, it's theater. Blockers should surface the moment they appear, not wait for the next standup, the ceremony verifies that every blocker already has an owner, it doesn't originate the clearing process.

The sprint review (demo) answers "is what we built actually valuable, from outside the team's perspective?" Every word in "real working software" is load bearing: real means near production infrastructure, working means end to end without hand waving, software means the actual product, not a slide deck. Slide deck feedback is vague; running product feedback ("why does this button do that?") is actionable, and it's the only feedback demoing actually earns. The dominant review failure, nothing real to show, almost always traces to horizontal story slicing (see Level 5).

The retrospective answers "is the way we're working producing good outcomes?" It is the only ceremony with a mandate to change the machine that produces the work, not the work itself. Its output must be one or two concrete, assigned, verifiable action items, not a dozen observations, because attention is finite and trying to fix twelve things fixes nothing. The single most important habit: open every retro by reading last retro's action items and asking whether they happened. Skip that and you get venting theater, the same complaint every two weeks, no action, and the team learns raising problems accomplishes nothing, which quietly kills the retro's credibility (and often surfaces as resignations months later).

The sprint is a repeating loop, not a deadline, each ceremony answers one question and hands off to the next.

Underlying all four is the timebox: a ceremony ends when its time is up, with whatever was accomplished, rather than running until someone declares it done. An unbounded meeting is how a team loses its whole day; timeboxes force the prioritization skill of deciding what must be resolved now versus what gets a separate follow up.

Prove it: For one iteration, write the four ceremonies as a one page playbook: the planning goal and work pulled, three standup style blocker check ins, what you'd demo at review, and a retro ending in exactly one or two concrete changes.

Level 4 Novice, Definition of Ready and Definition of Done: Shared Quality Gates.

Concepts: Definition of Ready as the gate before commitment (clear value, acceptance criteria, dependencies known, small enough, no blocking unknowns); Definition of Done as the gate before "finished" (reviewed, tested, merged, deployed, docs); both as team agreements, not universal law; the two lies ("ready to start" / "it's done") they prevent; DoD gaps as hidden invisible work.

Teaching: "Ready" and "done" are words everyone uses and nobody agrees on until the team writes down exactly what they mean. The Definition of Ready (DoR) is the gate a story passes before commitment, value is clear, acceptance criteria exist, dependencies are known and resolved (or have a path to resolution), the item is small enough for one iteration, and any blocking technical unknown has been resolved via a spike (a timeboxed investigation producing knowledge, not shippable code). DoR gives the team standing to say "this isn't ready" as a shared standard fact rather than a personal judgment call, which is exactly what makes pushing back non adversarial.

The Definition of Done (DoD) is the gate before something counts as finished, typically code reviewed, automated tests written and passing, merged to main (not a long lived branch), deployed to the agreed environment, acceptance criteria manually verified, documentation updated where relevant. It kills the single most expensive lie in software: "it's done" meaning "works on my machine and I haven't tested, reviewed, or deployed it."

Both gates are team agreements, not methodology law, a regulated medical team's DoD legitimately includes things a hackathon's never would. What's not acceptable is a DoD shaped by wishful thinking rather than real standards, or a DoR so exacting nothing is ever ready.

The deepest idea here is the invisible work failure mode: when a DoD omits testing, review, or deployment, that work doesn't vanish, it's just not scheduled. It piles up as a hidden backlog that explodes at release time as a "hardening sprint," and because it was never named, it was never estimated, which is a direct source of velocity looking healthy while forecasts are secretly fiction (this connects straight into Level 6's estimation trap). A complete DoD makes the finishing work visible as part of the work, where it can be planned. Ready and done aren't strictly binary, gray zones exist (ambiguous edge case, docs skipped for a trivial change) and the team's job is to ask "does this situation satisfy the spirit of the check?", make a call, and update the checklist if the gray zone recurs.

Prove it: Write a Definition of Ready (5, 7 checks) and Definition of Done (5, 7 checks) for one real team, then walk one backlog item through both gates, naming exactly where it currently fails each.

Level 5 Intermediate, Splitting Stories into Vertical Slices.

Concepts: vertical slicing (thin end to end cut through UI/logic/data) vs. horizontal layering (delivers nothing demoable until the end); splitting patterns (workflow step, business rule, happy path then edges, data variation, interface); why slices matter (independently shippable, demoable, reversible); recognizing and refusing a fake split.

Teaching: Picture a four layer wedding cake. A horizontal slice is a whole layer, sponge alone, buttercream alone, inedible on its own; you can't feed anyone until the whole cake is assembled, and if you're wrong about one layer, you find out only at final assembly. A vertical slice cuts through all layers at once for one narrow scenario: thin, but a complete, real dessert every time. This is the single most leveraged skill in iterative delivery, because the horizontal instinct ("all the database this sprint, all the API next") feels efficient, you stay in one technical mode, but it's the big bang integration problem smuggled back into agile at a smaller scale, and every completed but unintegrated horizontal layer is inventory: invested effort delivering zero value, at risk of going stale.

A vertical slice is end to end (a real user triggers real behavior against real infrastructure, not a stub) and narrow (it doesn't need to handle every case, just one). The test: could you demo this to a stakeholder and have them confirm they've seen working software, not a wireframe?

Horizontal layers deliver nothing real until final assembly; vertical slices ship a working, demoable result every single cycle.

Six splitting patterns cover almost every case: by workflow step (create the draft before the approval flow); by business rule (simple tax case before seven jurisdictions); happy path then edge cases (valid login before lockout/reset); by data variation (USD before all currencies); by interface (the API before the polished UI); reducing scope within one scenario (keyword search before filters/sort/pagination). Pick by asking: what's the simplest thing that would be demonstrably valuable, and which pattern gets there?

Vertical slices compound every iteration because they're independently shippable (deployable alone), demoable (real feedback from real software, not guesses about a mockup), and reversible (a wrong slice costs one sprint, not the whole feature), closing the empirical feedback loop tightly instead of loosely.

The hardest skill is recognizing and refusing a fake split: a story that looks like decomposition but is really a task or horizontal layer wearing a costume, "write the database migration," "the UI component is built" (with no backend wired), "the backend is complete" (with no UI reaching it). The filter is always: what can a real user do with this that they couldn't before? If the honest answer is "nothing, it's just technical groundwork," it's not a story, demote it to a sub task under a real slice. Two opposite over corrections exist too: slices that are still too big (split again, recursively, there's no rule you stop after one pass) and slices split into meaningless slivers nobody can coherently demo (a slice needs to be thin but complete, not merely small).

Prove it: Take one story too big for a sprint and split it into 3, 5 vertical slices using a named pattern, each independently demoable, then write one sentence naming a fake horizontal split you rejected and why.

Level 6 Intermediate, Estimation Ceremonies: Points, Velocity, and NoEstimates.

Concepts: relative sizing with story points (planning poker, comparison to a reference story, not hours); velocity as a capacity signal, not a productivity target; NoEstimates (slice small and uniform, forecast by counting throughput); what points are really for (surfacing scope/complexity disagreement); failure modes (points as hours, weaponized velocity, cross team comparison, inflation); choosing point based vs. count based by work uniformity and forecast need.

Teaching: Humans are terrible at absolute estimation of unfamiliar work but excellent at relative comparison, you can't confidently say a box takes ninety seconds to carry down stairs, but you can instantly say it's about twice as heavy as another box. Story points exploit exactly this: instead of guessing hours, the team sizes each story relative to a reference story, a real, previously shipped item everyone remembers well ("about the same as the login page story, which was a 3"). The Fibonacci like scale (1, 2, 3, 5, 8, 13, 20) has widening gaps on purpose: it encodes honest uncertainty, forcing you to round to a meaningful distinction instead of pretending false precision between 13 and 15.

Planning poker operationalizes this: everyone reveals a card simultaneously. Simultaneous reveal isn't theater, it's anti anchoring: if numbers are spoken aloud one at a time, the first number pulls everyone else toward it. The crucial, most often missed point: the disagreement is the product. When a 2 and an 8 appear for the same story, that gap means the two people are literally picturing different scopes, one imagined the happy path, the other included the migration and the retry logic. The forced conversation this triggers is worth more than whatever number the team settles on; it does the same job Level 4's Definition of Done does, making implicit scope explicit before work starts, not after.

Velocity is the team's average points completed per iteration, and its only legitimate use is a capacity signal for "how much to pull next sprint." It is not a productivity score, not comparable across teams (each team's scale is calibrated to its own reference stories, comparing them is like comparing Celsius to Fahrenheit without knowing which thermometer is which), and not a target. The failure modes are the default trajectory, not edge cases: points collapse back into hours (destroying the abstraction that made them useful); velocity gets weaponized as a performance metric, at which point Goodhart's law takes over and teams inflate estimates rather than deliver more; cross team comparison treats incompatible scales as if they shared a unit; estimation inflation creeps in gradually and unconsciously once velocity is watched; and teams sometimes estimate instead of splitting, accepting a 13 or 20 rather than asking whether the story should be broken down first (any estimate of 8+ should trigger a re application of Level 5's splitting patterns).

The NoEstimates alternative rejects per story sizing entirely: if your stories are genuinely small and roughly uniform (which good vertical slicing from Level 5 produces), you don't need to weigh each box, you just count. "Thirty stories left, we finish six a week, so about five weeks." This requires real splitting discipline and enough throughput history to be credible; it works less well when work varies wildly in size or when the estimation conversation is genuinely surfacing scope gaps the team would otherwise miss. Choosing between the two approaches is a judgment call based on work uniformity and how much value the forced conversation provides, and both should be communicated as a probabilistic range ("roughly five to seven weeks"), never as a binding commitment.

Prove it: Forecast a small set of stories two ways, relative points with a named reference story, and a NoEstimates count based throughput forecast, then write which you'd use for this work and the one failure mode you're most exposed to.

Level 7 Advanced, Flow, WIP Limits, and Kanban Thinking.

Concepts: delivery as flow through stages; WIP limits (capping items per stage so the team finishes before starting); why limiting WIP raises throughput (exposes bottlenecks, kills context switching, kills the 90% done pile); reading a board for flow problems (filling columns, aging items, silent blocked work); Kanban's pull based continuous flow vs. Scrum's timeboxed batches; when flow beats sprints; lead time and cycle time as the real measures, not busyness.

Teaching: A highway at 6am moves fast because density stays below the threshold where flow breaks down; the same highway at 5pm Friday is full of cars that haven't disappeared, yet almost nobody is arriving anywhere, utilization is maximal, throughput is near zero. The counterintuitive fix isn't more lanes, it's metering the on ramp so density never crosses that threshold. A WIP (work in progress) limit is exactly this on ramp meter for a delivery board: a cap on how many items can occupy a given stage at once. It sounds like it would slow you down; it's the opposite.

Three compounding mechanisms explain why. First, WIP limits expose bottlenecks: without them, work piles up everywhere and everywhere looks broken; with them, work piles up specifically at the constraint, and a filled column is the board telling you exactly where the system's throughput ceiling lives, a diagnosis, not a problem to hide by raising the limit. Second, they kill context switching: the real cognitive cost of juggling several half done things at once, which compounds with every additional item in flight. Third, they dissolve the 90% done pile, work that's mostly finished but delivers zero value because it can't be deployed, tested against production, or demoed; WIP limits create structural pressure to finish before starting ("stop starting, start finishing").

Kanban is the manufacturing derived (Toyota) discipline built on this: a pull system, where work enters a stage only when that stage has capacity, versus Scrum's timeboxed batch commitment. Neither is inherently superior, sprints suit reasonably predictable work where the ceremony structure helps coordination; continuous flow beats sprints for genuinely interrupt driven, unpredictable work (support, ops, incident prone systems), where committing to a fixed sprint scope just gets blown up by day two and every review becomes an explanation of why the plan didn't survive contact with reality.

Reading a board for flow health means recognizing three patterns: a filling column (a stage consistently at its WIP limit while upstream waits, the bottleneck, and the fix is improving that stage, not raising its limit); aging items (something sitting untouched for days, silently stuck or forgotten); and silent blocked work, the most dangerous pattern, because a blocked item still occupies a WIP slot and looks like normal progress while delivering nothing and hiding real capacity loss. The fix is making blocking a first class, flagged event, not a private developer problem.

A filled or filling column marks the bottleneck directly; a blocked item silently eats a WIP slot while delivering nothing.

The deepest measurement shift: stop asking how busy everyone looks (a team can be 100% utilized and ship nothing, everything half done) and start tracking lead time (request to delivery, the customer felt measure) and cycle time (start of active work to delivery, the team's execution measure, excluding queue wait). A long lead time with short cycle time is a prioritization/queue problem; a short lead time with long cycle time is a genuine flow/bottleneck problem, seeing both together gives the real picture no burndown chart shows.

Prove it: Take a real team's board, set WIP limits per stage with a one line rationale each, then diagnose two flow problems visible on it (a bottleneck, aging items, or silent blocked work) and say what each limit does about them.

Level 8 Advanced, Designing the Ceremony Set: Async vs Sync.

Concepts: designing which ceremonies a team runs, how often, in what mode, instead of inheriting a default calendar; deciding sync (design debate, contentious prioritization, incident) vs. async (written standup, recorded demo, continuous refinement); weighing timezones, focus time, seniority; the aggregate focus time cost of recurring meetings; failure modes of too async (drift, silent blockers, decisions nobody made) and too sync (meeting overload, no maker time); defending a ceremony by the decision it produces.

Teaching: A default Scrum calendar, sync standup at 9am, sync planning, sync review, sync retro, is a hand me down suit tailored for a team that no longer exists: a collocated group in one timezone, all needing the same information at the same moment. By this level you already know what each ceremony is for (Level 3), so you've earned the right to design the set instead of inheriting it. The audit question for every ceremony: what decision does this produce, and does making that decision genuinely require synchronous, real time humans in a room?

Some things truly need synchrony: rapid back and forth design debate (iterative, non linear thinking that async threads either kill by never committing in writing, or stretch across days with dead air); contentious prioritization (written threads tend to produce passive agreement or passive non engagement, the live room creates pressure to actually decide); incident coordination (instant, high stakes, no substitute); and the commitment moment of a retro (people agreeing live to change a behavior). Other things work as well or better async: a written standup (posted progress/blockers, read on the reader's own schedule, but only if someone actually reads it and acts on blockers, or it becomes theater); a recorded demo stakeholders watch on their own time; continuous backlog refinement written into the ticket rather than batched into a weekly meeting; and async collection of retro observations before the synchronous discussion of what to do about them.

The design is constrained by real facts about the team: timezone spread (a team with nine hours between earliest and latest member cannot realistically share a synchronous window without imposing a recurring tax on someone's life); focus time needs (senior engineers doing deep technical work are acutely sensitive to fragmentation, the cost of an interruption isn't the meeting's thirty minutes, it's the recovery time on both sides); seniority/autonomy (junior engineers often need more synchronous touchpoints to build mental models and surface blockers they wouldn't write down); and relationship health (new or recently reshuffled teams need more synchrony to build the shared context that lets async work later).

The aggregate focus time cost is worth computing explicitly: attendees no duration no frequency no weeks, then multiplied further for setup/wind down/re entry cost, a forty minute weekly ceremony with ten attendees can be six engineer weeks a quarter, and the question is always whether the decision quality produced is worth that withdrawal from the team's maker time budget.

Failure modes run in both directions. Too async: drift (mental models silently diverging with no shared re alignment moment), silent blockers (a post nobody reads, unlike a synchronous room where a stuck person's discomfort is visible and attracts help), and decisions nobody made (a thread with fourteen messages and no conclusion, so the next person to touch the code just guesses). Too sync: meeting overload and no maker time, engineers doing real work in the evenings because mornings were consumed by ceremony, plus a subtler cost that synchronous rooms anchor on whoever speaks first and converge faster than the actual uncertainty warrants, producing shallower decisions, not better ones.

The defense rule: every ceremony must survive "what decision does this produce, and why does that decision need a real time room?" If it can't, it's a delete or downgrade candidate, and the whole set should be re evaluated roughly quarterly, because the team, its timezone spread, its seniority mix, and the product's maturity all keep changing underneath a calendar that doesn't update itself.

Prove it: Redesign one team's ceremony set: for each ceremony decide keep/cut/async ify with a justification tied to the decision it produces, account for real timezones and focus time, and name the one too async and one too sync failure mode you're guarding against.

Level 9 Expert, Metrics That Don't Lie.

Concepts: flow metrics (cycle time, lead time, throughput, work item aging, flow efficiency) over output proxies (velocity, commits); why output proxies get gamed once they're targets (Goodhart's law); reading a cumulative flow diagram or cycle time scatterplot to diagnose bottleneck/growing WIP/unpredictability; probabilistic forecasting over false precision; metrics for the team to inspect its own system; metrics as ranking destroying their truth; spotting a vanity metric performing health upward.

Teaching: If you weigh yourself daily and your doctor watches the number, within a week you'll discover a posture and breathing trick that reliably shows two kilos lower, your weight hasn't changed, but the number the doctor sees has. You haven't lied; you've simply responded to incentive, and the scale stopped being a mirror the moment it became a scoreboard. This is the entire problem with delivery metrics. Output proxies, velocity, commits, lines of code, tickets closed, count activity, not value, and share one fatal structural property: they can rise without the underlying reality improving, and they will rise under pressure, because people are smart and systems are gameable. This is Goodhart's Law, stated plainly: when a measure becomes a target, it ceases to be a good measure. It's mechanical, not a moral failing, the system reorganizes around producing the measured number the instant the number carries consequence.

Flow metrics resist this because they describe the system's behavior, not any individual's output, and require collective distortion to fake. Cycle time (active work start to done) reveals how long the system takes to finish something once it begins, short and consistent means predictable, long or wildly variable means hidden WIP or unspiked unknowns. Lead time (request to done, including queue wait) is what stakeholders actually feel; short cycle time with long lead time means a queue problem, not a delivery problem. Throughput (items finished per period) is the honest basis for forecasting, you can't inflate an item count by re estimating; an item either finished or it didn't. Work item aging (how long something has sat in its current state) is a real time alarm for the slow disasters nobody wants to talk about. Flow efficiency (active work time ÷ total elapsed time) is usually shockingly low, most work spends most of its life waiting, not being worked on, and this metric forces the team to look at where the time actually goes.

Reading a cumulative flow diagram (CFD), stacked bands per stage over time, turns invisible problems visible: parallel steady bands mean healthy flow; a widening "in progress" band means growing WIP; one band ballooning while downstream bands flatten pinpoints exactly which stage is the bottleneck, telling you precisely where to intervene rather than "somewhere." A cycle time scatterplot, each finished item as a dot at its duration, shows a tight low cloud for predictable delivery, and high outliers are where the real diagnosis lives: they're usually unspiked unknowns, a requirement that changed mid flight, or the 90% done problem, and reading back their stories reveals patterns (external dependencies, cross team handoffs) that a velocity chart would never surface.

Probabilistic forecasting replaces the false precision single date ("done by June 23rd," almost certainly wrong) with an honest distribution: "85% chance this finishes within twelve weeks, 50% chance within nine," derived from historical throughput via Monte Carlo or percentile analysis. This isn't a weaker answer, it communicates what's actually known and lets stakeholders make real trade off decisions instead of planning around a number destined to slip.

Two governing principles hold the whole level together. First: metrics exist for the team to inspect its own system, not for a scoreboard reported upward, the moment they flow into management's dashboard as a performance measure, the mirror breaks and the team starts optimizing the number instead of the work. Second, and most load bearing: the instant a metric ranks or compares individuals, it stops measuring anything true, individual velocity, commits per engineer, tickets closed by person all reward visible, fast, glamorous output and are blind to the collaborative, architectural, mentoring, technical debt work that actually keeps a system healthy; putting these on a scorecard guarantees you get exactly the wrong behaviors, with mathematical certainty. Finally, learn to spot a vanity metric, chosen because it reliably looks good and gets reported upward to perform health while the real flow rots underneath. The tell: does this number ever go down and prompt a useful conversation? If it structurally can't, it isn't measuring the system.

Prove it: For one team, pick three flow metrics to track, name one output proxy you're deliberately not using as a target (with the Goodhart reason), then read a CFD or cycle time scatterplot and write the one bottleneck/predictability problem it reveals plus a probabilistic forecast from it.

Level 10 Master, The Architect: Adapt the Process, Don't Cargo Cult It.

Concepts: diagnosing how a team actually delivers and redesigning its process from values and constraints, not installing a framework wholesale; genuine agility vs. cargo cult agile; assembling the right mix for size, distribution, domain risk, regulation, maturity, and evolving it; naming why a struggling team's process fails; re engineering incentives and feedback loops; explicit trade offs (predictability vs. adaptability, ceremony cost vs. coordination, autonomy vs. alignment); the framework as a starting template, never a law.

Teaching: After World War II, islanders who had watched Allied planes land with cargo built mock runways, bamboo control towers, and wooden headphones, and performed the rituals of the airfields they'd seen, faithfully, sincerely, and waited. The planes never came, because the islanders had copied the surface without the underlying system that produced it. This is cargo cult agile exactly: every ceremony runs on schedule, the vocabulary is right, story points and burndown charts are everywhere, and nothing actually adapts, the backlog is dictated from above, retro action items evaporate, velocity is now a number the team must hit. Genuine agility is recognizable only by outcome: short feedback loops, working software shipped continuously, the team actually changing direction based on what a review or a metric revealed, and metrics used honestly by the team on itself. The diagnostic question is never "which framework is installed", a team with no named framework at all can be genuinely agile, and a team running textbook Scrum can be pure cargo cult.

The architect's job is to design process from two things: values that don't change across context (short feedback loops, working software over documentation, ability to change course, honest information over comfortable fiction) and constraints that are specific to this team, size, distribution, domain risk, regulatory requirement, and team maturity. These constraints don't excuse abandoning the values; they shape what pursuing them looks like. A regulated team can still have short feedback loops, its Definition of Done just includes the compliance step.

From there the architect assembles a mix, treating every rung of this ladder as a design lever to tune rather than install wholesale: backlog discipline (Levels 2, 4, 5) scaled to how formal the team's size and distribution demand; cadence (Level 3) as sprint batches, continuous flow (Level 7), or a hybrid; quality gates (Level 4) whose existence is non negotiable but whose contents are entirely context specific; a ceremony set (Level 8) matched to real coordination needs, not the framework default; and metrics (Level 9) that stay flow based and team owned. There is no universally correct mix, and the right mix for a five person startup breaks at fifty people, the design must evolve as the team learns, which is why the retro's mandate (Level 3) and periodic whole process audits both matter here.

The capstone skill is diagnosis and cure, tracing a visible symptom back to its root incentive rather than exhorting people to behave better: chronic overcommitment traces to external pressure and no real capacity ownership, not weak willpower; a missing Definition of Done traces to no shared standard, not laziness; weaponized velocity traces to management using it as a performance target, not dishonest engineers; meeting overload traces to a ceremony set designed with no accounting for context switching cost; retros with no follow through trace to action items having no real backlog slot or owner; horizontal slicing with nothing demoable traces straight back to Level 5's splitting discipline breaking down. Every chronic delivery problem has an incentive at its root, the broken behavior is the path of least resistance for someone, and you fix it by changing what the easy path is, not by asking for more discipline.

Throughout, the architect keeps trade offs explicit rather than hidden: predictability (reliable dates, more ceremony, more up front commitment) vs. adaptability (faster course correction, less lock in); ceremony cost (real meeting time tax) vs. coordination cost (the same needs handled informally and inconsistently if you cut ceremony without replacing the function); autonomy (local speed, risk of drift) vs. alignment (organizational coherence, risk of slower local decisions). None of these are problems to solve once, they're tensions to name and consciously choose a position on, then revisit as the team's constraints change.

The deepest, unifying principle: the framework is a starting template to be adapted, never a law to obey. The moment you hear "we can't change that, it's the Scrum process," the inversion has happened, the team is now serving the process instead of the other way around. Adaptation is not license to skip the parts that are merely uncomfortable rather than genuinely ill fitting; the honest test is always "are we adapting this because it truly doesn't fit our context, or because it's hard and we want an excuse?"

Prove it: Produce an architect's process blueprint for one real team: its constraints, the mix you'd assemble across backlog discipline, cadence, flow, quality gates, and metrics, the trade offs you're explicitly choosing, a concrete diagnosis and cure for one real reason this team's delivery is failing, and one cargo cult symptom you'd watch for.

Glossary.
NoEstimates: Rejecting per story point estimation in favor of counting completed items and forecasting from throughput history.
Acceptance criteria: Specific, observable conditions that must be true for a story to be considered complete; written before development, testable without knowing the implementation.
Action item: A concrete, assigned, time bounded retro commitment; a vague intention is not one.
Agile values: The four Manifesto pairs, individuals/interactions, working software, customer collaboration, responding to change, each prioritized over its counterpart, not to the exclusion of it.
Anchoring: The bias where the first estimate heard pulls subsequent ones toward it; planning poker's simultaneous reveal exists to prevent it.
Asynchronous collaboration: Coordination that doesn't require simultaneous presence, written updates, recorded video, doc comments.
Autonomy vs. alignment: The tension between team freedom to decide how to work and staying pointed the same direction as the org.
Backlog: The ordered list of all work a team might do; never fully exhausted, valuable only when genuinely prioritized.
Backlog refinement (grooming): Ongoing review, clarification, splitting, and reordering that keeps the top of the backlog ready.
Board (task board): Visual work by status representation; reveals pileups and abandoned work.
Bottleneck: The stage that processes work slower than it arrives, setting the whole system's throughput ceiling.
Bug: A defect in existing behavior, distinct from a story (new value) or task (supporting work).
Burndown chart: Remaining work plotted against time within a sprint.
Cadence: The regular, predictable rhythm of a team's ceremonies.
Capacity: How much work a team can realistically complete in a timebox, distinct from velocity (what it historically has delivered).
Cargo cult agile: Running ceremonies and vocabulary without the underlying values or empirical mindset; ritual with no adaptation underneath.
Ceremony: A scheduled, structured team event; valuable when it produces a decision, wasteful when it's ritual without purpose.
Command and control: Central authority direction with little delegated autonomy; effective for repetitive work, slow for uncertain creative work.
Context switching: The cognitive cost of stopping one task to pick up another; high WIP almost always means high context switching.
Continuous flow: Kanban associated delivery with no fixed sprint boundary; items pulled and completed as capacity opens.
Cumulative flow diagram (CFD): A stacked area chart of items per stage over time; widening bands mean growing queues.
Cycle time: Elapsed time from active work start to delivery; excludes queue wait.
Cycle time scatterplot: Each completed item plotted as a dot at its cycle time; the basis for probabilistic forecasting.
Demo: Showing real working software at review; a slide deck is not a demo.
Definition of Done: The team's checklist for what "complete" means; prevents "done" meaning different things to different people.
Definition of Ready: The team's checklist for what a story must have before sprint entry; stops half baked work from stalling a sprint.
Distributed team: Members working from different locations/timezones; needs explicit decisions about sync vs. async.
Domain risk: Uncertainty from an unfamiliar problem space; high domain risk favors shorter cycles and more frequent validation.
Done done: Shorthand for genuinely meeting the full DoD; its existence as a phrase signals the DoD isn't being enforced.
Drift: Gradual, unnoticed divergence of a team's actual practice from what it agreed to do.
Edge case: An input/condition at the boundary of normal operation; often where bugs live.
Empirical process control: Basing decisions on observation of real outcomes (inspect) and changing course based on them (adapt), rather than up front prediction.
Epic: A body of work too big to be one story; useful for roadmaps, not directly deliverable.
Estimation: Forecasting effort or complexity, usually relative rather than absolute; a planning input, not a commitment.
Estimation inflation: Story point creep upward over time, usually driven by velocity being watched as a target.
Extreme Programming (XP): An agile framework of engineering practices, TDD, pairing, CI, small releases, refactoring.
Fake split: A split that looks like decomposition but is a horizontal layer or task in story clothing; delivers no independent user value.
Feedback loop: The mechanism by which a system's output is fed back as input for correction; shorter loops reduce the cost of being wrong.
Flow: The movement of work through a system from inception to delivery.
Flow efficiency: Ratio of active work time to total elapsed time; usually surprisingly low.
Flow metrics: Measurements of how work moves through a system, cycle time, lead time, throughput, aging, flow efficiency, contrasted with output proxies.
Focus time (maker time): Uninterrupted blocks for deep work; fragmented meetings destroy it disproportionately.
Framework: A structured set of roles/events/artifacts operationalizing values; a means, adaptable, not a law.
Genuine agility: Actual ability to inspect and change direction, observable by outcome, contrasted with cargo cult agile.
Goodhart's law: "When a measure becomes a target, it ceases to be a good measure."
Happy path: The scenario where everything goes as expected; acceptance criteria covering only this are incomplete.
Horizontal slice: A division by technical layer, not independently shippable; the most common form of fake split.
Incentive design: Deliberately structuring rewards/consequences to shape behavior toward outcomes, not activity.
Increment: The sum of completed work at sprint end; must be genuinely usable and potentially shippable.
Independently shippable: A story that can be deployed and deliver value without another story completing first.
Inspect and adapt: The core empirical loop, examine real results, then change behavior based on what you find.
Invisible work: Real work not represented on the board (reviews, on call, incidents); consumes capacity without appearing in velocity.
Iteration: A fixed length cycle producing a working increment; the unit of learning.
Kanban: A workflow method visualizing work, limiting WIP, and optimizing continuous pull based flow.
Lead time: Elapsed time from request to delivery, including wait; the customer felt measure.
Meeting overload: Scheduled meeting volume leaving insufficient focus time for real work.
Overcommitment: Taking on more sprint work than capacity supports; produces incomplete work and burnout.
Output proxy: A metric measuring activity, not value, story points, commits, lines of code, easy to game once it's a target.
Plan driven development: Heavy up front requirements/design/scheduling then execution against the plan; works when requirements are stable.
Planning poker: Simultaneous reveal estimation preventing anchoring; spread triggers productive discussion.
Predictability vs. adaptability: The core process design tension between reliable forecasting and the ability to change direction.
Prioritization: Ordering backlog items by value/risk/cost so the most important work is genuinely first.
Probabilistic forecasting: Using historical throughput/cycle time data to answer "how likely by when" with a range, not a single date.
Process adaptation: Deliberately modifying how a team works based on what's been learned; the point of the retrospective.
Product backlog: The full ordered list of considered work, owned by the product owner.
Pull system: Workers take the next item when they have capacity, rather than having work pushed to them.
Quality gate: A defined checkpoint work must pass before advancing or being counted; DoR and DoD are the two most important.
Reference story: A previously completed, well remembered story used as the sizing benchmark.
Relative sizing: Estimating by comparison to other work rather than absolute time.
Retrospective: The ceremony examining process and committing to one or two concrete changes; the team's self improvement mechanism.
Reversibility: How cheaply a decision can be undone if wrong; reversible decisions should be made quickly.
SDLC: The end to end process by which software is conceived, built, tested, deployed, maintained.
Scrum: An agile framework of fixed sprints, three roles, and four ceremonies, built on empirical process control.
Spike: A timeboxed investigation whose output is knowledge, not shippable software.
Sprint: A fixed length timebox during which a team builds a potentially shippable increment.
Sprint backlog: The subset of work committed to a sprint, plus its supporting tasks.
Sprint goal: A single sentence naming the sprint's purpose; allows mid sprint scope negotiation.
Sprint planning: The opening ceremony selecting work and agreeing a goal and forecast.
Sprint review: The ceremony demonstrating the completed increment and collecting feedback.
Story point: A unitless relative size measure; represents complexity/effort/risk, not hours.
Story splitting: Breaking a large story into smaller, independently valuable, vertically sliced stories.
Splitting pattern: A named technique for vertical decomposition, workflow step, business rule, happy path then edge, data variation, interface, scope reduction.
Synchronous collaboration: Coordination requiring simultaneous presence; enables rapid back and forth but costs shared time.
Task: Technical work supporting a story with no independent user value.
Team maturity: How internalized a team's shared values, trust, and self organization habits are.
Throughput forecasting: Projecting delivery from historical completion rate rather than per item estimates.
Timebox: A fixed maximum duration for an activity; the activity ends when time is up, not when work feels done.
Trade off: A choice where optimizing one desirable property costs another.
User story: A lightweight desired outcome description from a user's perspective; a placeholder for a conversation, not a spec.
Value statement: The "so that" clause of a user story, why the feature matters.
Vanity metric: A metric chosen because it reliably looks good, reported upward to perform health while the real system may be unhealthy.
Velocity: Average story points completed per sprint; a capacity planning input, not a performance score, and not comparable across teams.
Vertical slice: An end to end cut through all layers delivering a thin but complete, demonstrable, shippable behavior.
Waterfall: The classic plan driven SDLC with sequential, signed off phases.
WIP limit: A cap on items allowed in a workflow stage at once; forces finishing before starting, exposes bottlenecks, prevents the 90% done pile.
Work item aging: How long an item has sat in its current stage without progressing; a leading indicator of flow trouble.
Work in progress (WIP): All work started but not yet completed.
Working software: Software that runs, meets acceptance criteria, and delivers real value, the primary measure of agile progress.
90% done pile: The accumulation of mostly complete but unfinished items, consuming capacity and attention while delivering no value.


Part 5. Why Iterate Empirical Vs Plan Driven.

L01, Why Iterate at All: Empirical vs Plan Driven Process.
The fog problem: Software work is mostly done in conditions of genuine uncertainty, and the only way to learn what you don't know is to build something real and look at it.

Tier: Beginner Lesson handle: A half page decision for one real piece of work: plan driven or iterative, naming the specific uncertainties driving the choice and what the first cycle's inspectable result would be.

Intuition.

Picture two kinds of work a civil engineer might take on.

The first is paving a road between two known towns. The route has been surveyed. The terrain is mapped. The soil conditions have been tested. There is a mature body of knowledge about how long it takes to lay asphalt per kilometer, how much it costs, what equipment is required. The engineer can write a complete plan before a single shovel turns. Surprises happen, weather, equipment breakdowns, but the fundamental unknowns are small. The plan is the right tool.

The second is exploring a cave system. Nobody has been inside. Nobody knows how deep it goes, whether there is water, whether the passages are navigable, or whether what looks like a main chamber on the entrance survey is actually a dead end two hundred meters in. The explorer cannot plan the whole route up front because the route doesn't exist yet in any knowable form. The right tool is a headlamp, a rope, a partner, and a decision rule: go a safe distance, stop, look around, and then decide whether to go deeper or turn back. The cave exploration is done in short cycles. Each cycle ends with a real inspection, standing somewhere inside the cave with new information, and that inspection drives the next decision.

Most software work is cave exploration wearing a road paving hat.

The requirements feel like a road plan. The timeline spreadsheet feels like a construction schedule. But underneath, the domain is usually unfamiliar, the user's real needs are only partially understood (sometimes even by the user), the technical approach will throw surprises, and the competitive landscape will shift. The moment you build the first real thing and show it to a human being, you learn things that no amount of upfront analysis could have told you.

Iterative development is the systematic application of the cave explorer's instinct to software work. You go a safe distance, one short cycle, you produce something real and inspectable, you look at it with honest eyes, and you use what you learned to plan the next short distance. The cycle is the unit of learning. Everything else in agile delivery, the backlog, the standup, the review, the retrospective, is machinery in service of that loop.

The cycle is build, inspect, adapt, the loop itself is the mechanism, not the meeting calendar around it.

What's actually happening.

The two process models and their underlying assumptions.

Every software delivery process sits somewhere on a spectrum between two extremes. Understanding the extremes makes the middle legible.

Plan driven (waterfall) development assumes that you can divide software delivery into sequential phases, requirements gathering, system design, detailed design, build, integration, test, deployment, and that you can substantially complete each phase before moving to the next. The mental model is a factory production line: raw materials (requirements) enter one end, finished product exits the other, and each workstation adds value in turn. The plan is stable because the work is understood. Changes after the requirements phase are expensive not because of stubbornness, but because rework cascades: if you change a requirement after the design is done, the design must change; if you change the design after the code is written, the code must change. The cost of change grows roughly as a function of how late in the sequence you are.

This model works well when the assumptions hold. Building a payroll engine to a precise legal specification, adding a well understood integration to an existing system, porting a working application to a new runtime, these can be planned because the domain is known, the requirements are stable, and the team has done similar work before. In these conditions, the overhead of ceremony and replanning in iterative development is real cost with no corresponding benefit. A good plan, followed well, is simply faster.

Empirical process control assumes the opposite: that for complex, novel work, the requirements, the design, and the effort are all discovered in the process of building, not knowable up front. It substitutes frequent inspection and adaptation for a comprehensive plan. Each short cycle ends with a real, working increment, not a document, not a prototype, not a PowerPoint, but software that runs and can be evaluated. That evaluation produces learning. The learning updates the plan for the next cycle. The plan is always short, one cycle ahead, and is always provisional.

The word "empirical" is deliberately borrowed from science. Empirical reasoning starts with observation, not deduction from first principles. You form a hypothesis (the user wants feature X in form Y), you run an experiment (build a thin version of it), and you observe the result (users actually use it differently, or the technical approach turned out to be twice as complex). The next hypothesis is better because you have real evidence. A team doing empirical process control is not winging it; it is applying the most reliable epistemology humans have developed for reducing uncertainty.

Why software work tends toward the empirical end.

Software is unusual among engineering disciplines because the cost of copying a working thing is essentially zero. What's expensive is the design, figuring out what to build and how. And design work is irreducibly exploratory when the domain is new. Three forces consistently push software work toward genuine uncertainty:

Requirements are discovered, not collected. Users know what problems they have. They rarely know what software solutions they want, because they haven't used the solutions yet. The product manager's job is to help users articulate latent needs, but the most reliable way to do that is to show a working thing and observe the reaction. "I thought I wanted X, but seeing it I realize I actually need Y" is not a failure of requirements gathering, it is requirements gathering working as it should, through iteration.

Technical complexity compounds unexpectedly. Effort estimates are notoriously difficult because small increases in system complexity produce large increases in interaction effects. A feature that looked straightforward in isolation becomes complicated when it touches authentication, existing data models, third party APIs, and performance constraints simultaneously. You often don't know which interactions will bite you until you start building.

The domain changes. Even a well understood requirements set can be invalidated by competitive moves, regulatory changes, or shifts in user behavior. A plan that was accurate when written becomes inaccurate over the months it takes to execute. Iterative delivery limits the blast radius: when you are one cycle deep into a wrong direction, the cost of changing course is one cycle's worth of work, not the full project.

The cycle as the unit of learning.

The most important structural commitment in iterative delivery is this: every cycle must end with a real, inspectable result. Not a status report. Not a percentage complete. A working increment of software that can be demonstrated to a human being who was not involved in building it, who can evaluate it against reality, and whose reaction generates information.

This requirement is harder than it sounds. Teams under pressure are tempted to end a cycle with "90% done", the feature is coded but not tested, or tested but not deployed, or deployed but not integrated. These outputs look like progress but do not generate the feedback that makes iteration valuable. A cycle that ends in a partial result teaches you nothing you couldn't have learned by reading the original requirements.

The discipline of ending each cycle with a genuinely working increment is the discipline that separates empirical process control from a plan driven project that happens to be broken into sprints. The meeting calendar is irrelevant. What matters is whether you have something real to look at, and whether you are genuinely willing to change course based on what you see.

'Agile' is a family of values, not a procedure.

In 2001, a group of practitioners published the Agile Manifesto, a short statement of four value pairs and twelve principles. The value pairs are:
Individuals and interactions over processes and tools
Working software over comprehensive documentation
Customer collaboration over contract negotiation
Responding to change over following a plan

Each pair is a priority statement, not an either/or. The manifesto explicitly says the right hand side still has value; the left hand side is valued more. The values are deliberately abstract. They say nothing about standups, story points, or sprint lengths. They say nothing about Scrum boards or burndown charts.

Scrum, Kanban, and Extreme Programming (XP) are frameworks, specific sets of practices, roles, and ceremonies that operationalize the values in a particular way. Scrum uses fixed length sprints, three roles, and four ceremonies. Kanban uses a continuous flow board with work in progress limits and no fixed sprint cadence. XP focuses intensely on technical practices: pair programming, test driven development, continuous integration. Each framework is a means, not the end. The end is a team that produces working software incrementally, learns from each increment, and adapts.

This distinction matters enormously in practice. A team can run every Scrum ceremony by the book, daily standup at 9am, backlog refinement on Wednesdays, sprint review on Friday, and still be delivering in a fundamentally plan driven way if the sprint contents were locked down three months ago and nobody has the authority or desire to change them based on what they learn. Conversely, a two person team with no ceremonies at all, who deploy every morning and have a standing conversation with their user every afternoon, may be practicing genuinely empirical development with no framework overhead whatsoever.

Judge a team's process by its behavior: Do they inspect a real result at the end of each cycle? Do they genuinely adapt based on what they see? The ceremony calendar is evidence, not proof.

The cost of iteration is real, it is the price of an option.

Nothing is free. Iterative development has costs that plan driven development avoids, and being honest about them is part of choosing the right tool.

Replanning overhead. In a plan driven project, planning happens once, up front, and then execution follows. In iterative development, you replan constantly, every cycle, every retrospective, every backlog refinement session. This is real time and real cognitive load. A team running sprints will spend somewhere between ten and twenty percent of its capacity on planning and ceremony, depending on how well the ceremonies are run.

Scope ambiguity. Plan driven projects give stakeholders a fixed scope, timeline, and budget. Iterative projects do not, they give stakeholders a fixed cadence and a prioritized backlog, with the understanding that the actual scope delivered will be adjusted as learning accumulates. Some stakeholders find this deeply uncomfortable and will interpret it as a lack of commitment rather than an honest acknowledgment of uncertainty.

Integration and quality debt risk. If "working increment" discipline is not maintained rigorously, iterative projects accumulate technical debt faster than plan driven projects, because each cycle's partial work must be integrated with the previous cycles' partial work in a continuous stream rather than in a planned integration phase.

These costs are not arguments against iteration. They are the price of an option: the option to be wrong one cycle deep instead of one project deep. In conditions of genuine uncertainty, that option is almost always worth the price. But in conditions of low uncertainty, the payroll engine, the known integration, the well understood port, the option may not be worth buying. The planning cost is overhead, and the "surprises" the iteration was designed to absorb never materialize.

The skill is honest assessment of which condition you are actually in.

The fit test: a practical spectrum.

Rather than asking "waterfall or agile?", ask four questions about the work in front of you:

How well understood are the requirements? If you can write a complete, unambiguous requirements document right now and be confident it will not change materially, the work is on the plan driven end. If the requirements will be discovered as you build, it is on the empirical end.

How much prior experience does the team have with this type of work? A team that has built the same class of system five times can estimate accurately and plan reliably. A team encountering a new domain, stack, or user population has less to anchor on.

How stable is the context? If the competitive environment, user base, and regulatory constraints are stable over the project timeline, a plan made at the start will still be valid at the end. If any of these are in flux, the plan will drift.

What is the cost of discovering a wrong assumption late? If you can change course cheaply throughout the project, iteration's advantage shrinks. If late changes are catastrophically expensive (because of hardware dependencies, regulatory approval cycles, or large downstream integrations), the argument for front loading discovery through iteration strengthens.

Most real software work falls somewhere in the middle of this spectrum. A mature SaaS product team adding features to an existing system may plan drive well understood integrations while iterating on new user facing functionality. A startup building in a new market should iterate almost everything. A compliance team rebuilding a legacy system to a fixed regulatory spec may plan drive most of it.

The goal is to match the process to the uncertainty profile of the actual work, not to adopt a universal stance.

The workflow (copy this).

Use this four step sequence every time you are starting a meaningful piece of work, a project, a major feature, or a sprint goal.

Step 1, Name the uncertainties.
Before choosing a process, list every meaningful thing you do not know about this work. Be specific. Not "the requirements might change" but "we don't know whether users will prefer the tabular view or the card view" or "we have never integrated with this payment provider before and don't know what its error modes look like."

Step 2, Assess predictability.
For each uncertainty, ask: is this something we can resolve through analysis and research before building, or does it require building something real and observing the result? Uncertainties that require building to resolve push you toward iteration. Uncertainties that can be resolved by reading documentation, talking to users, or doing a technical spike before committing to a design push you toward a more plannable approach.

Step 3, Decide: plan driven, iterative, or hybrid.
If your list has few uncertainties and they are all resolvable without building, plan drive the work. If your list has significant uncertainties that require building to resolve, iterate. Many real pieces of work are hybrid: plan drive the parts you understand, iterate on the parts you don't.

Step 4, Define the first cycle and its inspectable result.
If you are iterating, commit to what you will have built and demonstrated by the end of the first cycle. Be specific: not "make progress on the feature" but "a user can log in with their email address and see a dashboard with their three most recent items." This is the result you will inspect. It is not a deliverable in the project management sense; it is evidence that will update your understanding of what to build next.

Step 2's answer, resolvable by research vs. only by building, is what actually decides plan driven, iterative, or hybrid in Step 3.

Produce the artifact.

Write the following half page decision document for a real piece of work you are about to start or are currently in the middle of. The template is intentionally short, the goal is clarity and honesty, not completeness.

A well filled template is half a page. If it is longer, you are documenting rather than deciding. If it is shorter, you have probably skipped the uncertainties list, which is the most important part.

Pitfalls.

Pitfall 1: Ritual as agility, confusing the ceremony calendar with the practice.
The tell: The team runs all the Scrum meetings on schedule, uses story points, maintains a backlog, and calls itself agile, but the sprint contents have been locked for two months, nobody changes priorities based on what the review surfaces, and the retrospective produces action items that are never acted on.
Fix: Audit for adaptation, not ceremony. At the end of each cycle, ask: did we change anything about our plan or approach based on what we learned? If the answer is consistently no, the ceremonies are theater. Eliminate or redesign them until they produce decisions.

Pitfall 2: Treating plan driven as inherently wrong.
The tell: A team applies iterative process to everything, including replacing a backend dependency to a known API spec, migrating a database schema with precise before and after states, or implementing a well specified regulatory form, and pays replanning overhead with no corresponding learning benefit.
Fix: Apply the fit test honestly. Plan driven is not a failure of sophistication. It is the right tool when predictability is genuinely high. The scar tissue of "we ran Scrum on a known migration and wasted 20% of our time on ceremonies" damages the team's trust in process thinking generally.

Pitfall 3: Iterating work that didn't need it.
The tell: A two week sprint produces a one line config change that was specified completely at the start of the sprint. Or a team runs three sprints on a feature that could have been specced and built in a straight line because the domain was fully understood.
Fix: Not every ticket needs a cycle. Distinguish between work that is genuinely exploratory and work that is simply small execution. Save iterative process overhead for the work where discovery is the bottleneck.

Pitfall 4: Confusing 'agile' the values with a specific framework.
The tell: "We can't do that, it's not in Scrum." Or "we're not agile because we don't use story points." Or a team switches from Scrum to Kanban and believes they have made a fundamental change in their process, when what actually changed was only the meeting structure.
Fix: Know why each practice exists and what value it serves. Frameworks are hypotheses about what helps teams deliver empirically. Treat them as defaults worth adjusting, not laws worth obeying.

Pitfall 5: Cycles that end without a real inspectable result (mini waterfalls).
The tell: Sprint review day arrives and the team has code that is "done" but not deployed, or deployed but not tested end to end, or tested but only against a mock. The demo shows a slide deck of what will be built, or a code walkthrough, rather than a running system a non engineer can evaluate.
Fix: Establish and enforce a definition of "done" that means genuinely shippable. The cycle's inspectable result must be observable by someone outside the team. If you cannot get to genuinely working software in one cycle, the cycle is too short or the story is too large, adjust one or the other. Never accept "90% done" as a cycle output.

Pitfall 6: Choosing iteration to avoid the discomfort of committing to a plan.
The tell: "We're agile, we don't do estimates" is used not as a principled throughput based forecasting stance but as a way to avoid accountability. Or iteration is used in contexts where stakeholders need a firm commitment (budget approval, regulatory filing, hardware procurement) and the team cannot produce one.
Fix: Iteration is not a license to be unaccountable. Empirical teams can and should produce probabilistic forecasts based on observed throughput. If the work genuinely requires a firm commitment up front, either plan drive it or use empirical data to produce an honest range and communicate the uncertainty explicitly.

Terms used.
Empirical process control: A process model in which the plan is updated based on frequent inspection of real results, rather than derived from up front analysis. Short cycles, each ending in a working increment, allow the team to learn and adapt.
Plan driven development: A process model in which work is divided into sequential phases (requirements, design, build, test, deploy) that are substantially completed before the next begins. Appropriate when requirements are stable and well understood.
Waterfall: The classic plan driven model, named for the way each phase flows down into the next. Associated with large up front requirements documents, formal phase gates, and sequential handoffs between specialist teams.
Iteration: A fixed length work cycle that produces a working increment of software. The cycle is the unit of learning; the team inspects the result and adapts the plan before the next cycle begins.
Increment: The piece of working software produced at the end of an iteration. It must be genuinely functional, not a partial artifact, so that it can be demonstrated and evaluated.
Feedback loop: The mechanism by which a team learns from what it built. In iterative development, the feedback loop is the cycle: build, inspect, adapt. Without a genuine feedback loop, iteration is just small waterfall.
Inspect and adapt: The two part discipline at the core of empirical process control. Inspect means honestly evaluating the result of the cycle (including things that went wrong). Adapt means changing the plan, approach, or process based on what was learned.
Agile values: The four value pairs from the Agile Manifesto: individuals and interactions, working software, customer collaboration, responding to change, each valued more than its counterpart (processes/tools, documentation, contracts, following a plan). The values are the foundation; frameworks are implementations.
Scrum: A framework for iterative delivery that organizes work into fixed length sprints (typically one to four weeks), defines three roles (Product Owner, Scrum Master, Developers), and prescribes four ceremonies (planning, daily standup, review, retrospective).
Kanban: A continuous flow delivery framework that uses a visible board, explicit work in progress limits, and pull based work assignment. Does not use fixed length iterations; instead optimizes for flow and cycle time.
Extreme Programming (XP): An agile framework focused on technical practices that enable sustainable high quality iterative delivery: test driven development, pair programming, continuous integration, short release cycles, and refactoring.
Framework: A specific set of roles, ceremonies, artifacts, and rules that operationalize agile values in a particular way. Frameworks are means to the end of empirical delivery, not ends in themselves.
SDLC (Software Development Lifecycle): The full process by which software is conceived, designed, built, tested, deployed, and maintained. Iterative and plan driven processes are different SDLC models.
Working software: Software that runs, can be demonstrated, and can be evaluated by someone outside the team. In agile values, "working software over comprehensive documentation" means the primary measure of progress is functional software, not documents or plans.
Predictability vs adaptability: The core tradeoff in process design. Plan driven processes optimize for predictability, given stable requirements, you can forecast time and cost with confidence. Iterative processes optimize for adaptability, given changing requirements, you can incorporate learning without catastrophic rework.

Going deeper.

Read:
The Agile Manifesto and its twelve principles are a four minute read that holds up remarkably well. Read them as values, not rules, and notice how many common "agile" practices are not mentioned at all.
Jeff Sutherland and Ken Schwaber's early writings on Scrum are useful not as prescriptions but as context for why specific practices were chosen, the reasoning is as valuable as the practice.
Mike Cohn's writing on user stories covers the connection between iteration and the backlog that Rung 2 builds on.

Practice:
Take one piece of work you are currently doing or planning. Fill in the artifact template above with genuine answers, not comfortable ones. The discomfort of naming specific uncertainties is the whole point.
Find a past project that did not go as planned. Write a retrospective against the fit test: was it genuinely plan driven work that got iterated badly, genuinely iterative work that got plan driven badly, or something else?

Bridge to Rung 2:
Once you have decided to iterate, you need a place to hold, prioritize, and describe the work for each cycle. That is the product backlog, a prioritized list of user facing descriptions of value, each small enough to be built in a cycle and precise enough to trigger a useful conversation about what "done" means. Rung 2 covers how to read and write a backlog entry that actually works: the user story format, the difference between a story and a task and a bug, and why acceptance criteria exist. The backlog is how you operationalize "short cycle, inspectable result, adapt" into something a team can actually execute against on a Monday morning.


Part 6. Backlog And User Story.

L02, The Backlog and the User Story: A Unit of Value, Not a Spec.
A story is not a spec: it is a named unit of value that promises a conversation will happen before anyone touches a keyboard.

Tier: Beginner Lesson handle: One feature written as a user story with a value statement and three observable acceptance criteria, plus two more backlog items labeled story/task/bug and ordered by priority with reasons.

Intuition.

Picture a restaurant on a busy Saturday night. Tickets are flying in from every table. Each ticket is short, "Table 4: salmon, medium rare, allergy: shellfish", not a recipe. The ticket doesn't say how to poach the fish, what pan to use, or which burner runs hottest. It says what the customer wants and why it matters to them right now. The head chef looks at the rail, reads the tickets in order, and the kitchen works the top ticket before touching the next one.

The kitchen doesn't stop to debate the sequence in the middle of service. Priority was already settled. The ticket at the front of the rail is the most important thing; the ticket at the back is a rough sketch that will get more detail before the night is done. Some tickets that were added early in the evening get crossed off without ever being cooked, the table changed their mind, or the fish ran out.

That rail is your product backlog. Each ticket is a user story. The head chef reading tickets in order is the team working from highest priority to lowest. The moment a ticket becomes uncooked food on a plate that a customer can actually taste, that is your increment: something real, something that can be reacted to.

Now notice what the ticket is not. It is not a procedure manual. It is not an architectural diagram. It is not a list of database columns. It is not a frozen commitment that can never be questioned. It is a short, human readable statement of desire that exists to start a conversation between the person who wants the salmon and the person who is about to cook it. Once the conversation happens and both sides understand each other, the ticket has done its job.

The minute you start treating the ticket as a contract, as a thing that locks in every detail so that nobody has to talk to anyone, you have turned a coordination tool into a wall. The kitchen stops calling out questions ("Can they have cream sauce or is dairy also out?") and just cooks. The customer gets the wrong plate.

That is the whole rung in a single metaphor. Everything else in this lesson is unpacking it carefully.

What's actually happening.

The user story defined: value from the user's point of view.

A user story is a short description of something a person wants to accomplish, written from that person's perspective, paired with a reason the accomplishment matters to them.

The canonical three part format you will see almost everywhere is:
As a type of user, I want to do something, so that I get some value.

This format is not sacred scripture. Teams shorten it, modify it, and sometimes abandon the literal sentence in favor of a plain English title. What matters is not the words "as a / I want / so that", what matters is that somewhere in or near the story you can answer three questions:
Who is affected?
What do they want to do?
Why does it matter to them?

If you cannot answer all three, you probably have a task masquerading as a story, or you have a story whose value nobody has thought through yet.

The "who" keeps you honest about the user. Teams that write stories entirely from an internal perspective ("The system shall store the user's email address") have already drifted from the point. A system storing an email is an implementation fact, not a piece of value. Value lives in what the user can now do differently in their world because the feature exists.

The "what" keeps the story sized appropriately. If the "what" requires three screens, two API integrations, and a new database table, the story is almost certainly too big. The "what" should describe one narrow slice of behavior that a user could complete in a single sitting.

The "why" is the most important part and the most often skipped. It is the part that lets the team make good decisions when reality diverges from the plan mid sprint. If the team knows why a feature exists, they can adapt. If they only know what was written down three weeks ago, they either stop and wait for clarification or guess wrong.

The deep idea: a story is a promise to talk.

Ron Jeffries, one of the original XP practitioners, described user stories using a three C model: Card, Conversation, Confirmation.

The card (or the backlog item, or the ticket) is just the reminder. It says: "there is a thing we need to talk about, and when we talk about it, it will involve something like this." The card is intentionally thin. If you write a five page requirements document, you have already had the conversation with yourself and now you are presenting conclusions to the team. That is not a conversation; that is a lecture. People who receive lectures do not feel ownership of the outcome.

The conversation is the point. It happens during backlog refinement, during sprint planning, when a developer realizes mid implementation that a case was not considered. It is the back and forth between the person who wants the value and the people building it, the moment where the rough sketch becomes shared understanding. Good stories trigger good conversations. Bad stories (either too vague or too detailed) suppress them.

The confirmation is what settles the conversation into something testable: the acceptance criteria. We will get to those in a moment.

The card is not the spec, it's a promise that the conversation still has to happen before the confirmation locks in what "done" means.

This framing matters for a reason that is easy to miss at the beginner level: it changes who is responsible for the story being understood. When a story is a frozen spec, the person who wrote it is responsible for being clear, and the developer is responsible for executing exactly what was written. When a story is a conversation placeholder, both sides are responsible for reaching shared understanding before work begins. That shared ownership changes the dynamic of the team entirely. Developers stop being code machines executing written orders and start being collaborators figuring out the best way to deliver a piece of value.

Acceptance criteria: making "working" observable.

A story without acceptance criteria is an intention without a finish line. The developer ships something, the stakeholder looks at it and says "that's not what I meant," and nobody has any ground to stand on because there was no shared definition of done for this particular piece of work.

Acceptance criteria are the confirmation layer of the three Cs. They are written in plain English as testable conditions: things that are either true or not true at the end of implementation. When every criterion is satisfied, the story is done. When any criterion is not satisfied, the story is not done, regardless of how much code was written.

Good acceptance criteria have several properties:

Observable. You can check whether the criterion is met without knowing how the code works. "A logged in user who clicks 'Forgot Password' receives an email within two minutes containing a reset link that expires after 24 hours" is observable. "The system handles password resets gracefully" is not.

From the user's perspective, not the implementation's. The criterion describes what the user experiences, not what the database does. "The reset link becomes invalid after 24 hours" is a user visible behavior. "The tokens table stores an expiry timestamp" is an implementation detail that may or may not express the actual criterion.

Specific enough to test, not so specific they become a requirements document. Three to eight criteria per story is a reasonable range. A story with fifteen criteria is probably two stories. A story with zero criteria will cause a production argument.

Covering the edges that matter, not every conceivable edge. Acceptance criteria are not an exhaustive test suite. They capture the happy path, the two or three failure modes that people actually disagree about, and any constraints (performance, accessibility, security) that are load bearing for this story. The rest lives in the test suite, not the story card.

The process of writing acceptance criteria is often where the real conversation happens. Someone starts writing criteria and immediately discovers that nobody agrees on what happens when the user enters an expired email address. That discovery, before a line of code is written, is exactly what acceptance criteria are for. They make the hidden disagreements visible while the cost of resolving them is still low.

The three distinctions: story, task, and bug.

Teams that put everything in the same bucket, features, tasks, defects, end up with a board that doesn't tell them what is actually happening. The three types of backlog items are meaningfully different, and mixing them up causes real problems.

A user story is a slice of user visible value. It is something a user can notice and benefit from. When it is delivered, the user can do something they could not do before, or do something faster, more safely, or more pleasantly. Stories are the primary currency of a product backlog.

A task is a unit of work that supports delivering value but is not itself valuable to a user. Upgrading a dependency, writing documentation for a new API, migrating data to a new schema, setting up a deployment pipeline, these are tasks. No user wakes up excited that you upgraded your testing library. Tasks are often necessary; they just are not value in the user's eyes. Conflating tasks with stories is a problem because tasks have no intrinsic priority in terms of user value. They get done because some story requires them, or because the team is managing technical health. Listing a task as a story inflates the backlog with work that cannot be prioritized against user needs.

A bug is a defect in existing behavior, something the system was supposed to do but currently does not. A bug is different from a story because it is not adding new value; it is restoring promised value that broke. This distinction matters for prioritization. A bug in a critical workflow that is blocking paying customers has a different urgency profile than a story for a nice to have feature. A bug that turns out to be intentional behavior that the user simply does not like is actually a story in disguise, it is asking for a change, not a repair.

The practical rule: ask "is this something new, something broken, or something supporting?" Stories are new. Bugs are broken. Tasks are supporting. If you cannot answer that question, you may not understand the work well enough to start it.

One question at a time settles the label: new value is a story, broken value is a bug, everything else supporting is a task.

The backlog as a structure: ordered, not sorted.

A backlog is not a to do list, a wishlist, or a braindump. It is an ordered queue: the top item is the most important thing the team should work on next, the second item is next after that, and so on. Priority is not a tag you apply ("this is high priority"), it is a position in a sequence. There can only be one item at position one.

This matters because it forces a decision. When everything is "high priority," nothing is. When you have to put items in order, you have to make real trade off calls: is fixing the checkout bug more important than building the wishlist feature? You cannot avoid the answer by marking them both urgent.

The backlog also has a characteristic shape, a funnel from top to bottom:

The top of the backlog is refined. Items near the top are small enough to be completed in a sprint, have clear acceptance criteria, are understood by both the product owner and the development team, and have had any blockers resolved. They are ready to be picked up.

The middle of the backlog is partially refined. Items here have been thought about, may have some criteria, but still need work before they are sprint ready.

The bottom of the backlog is rough. Items at the bottom are ideas, notes, possibilities. They might be epics that need to be broken down. They might be half formed hunches that have never been discussed. They do not need to be detailed, they will either rise up as they become relevant and get refined, or they will quietly expire without ever being built.

This funnel shape is healthy and intentional. Teams that try to fully refine every item in the backlog are wasting time on items that will change or disappear before they are ever picked up. Teams that pick up items from the bottom without refinement are starting work they do not understand.

Items earn their way to the top through refinement or fall off the bottom unbuilt, fully detailing every item up front is wasted work.

Refinement as an ongoing practice.

Backlog refinement (sometimes called grooming) is the ongoing activity of keeping the backlog in the right shape. It is not a single big meeting at the start of the project; it is a continuous process, usually a recurring short session once or twice per sprint, plus ad hoc work as new information arrives.

In a refinement session, the team typically:
Reviews items that are approaching the top of the backlog and checks whether they are actually ready
Writes or sharpens acceptance criteria for items that are still fuzzy
Splits large items (epics or stories that are too big) into smaller pieces
Reorders items based on new information, a competitor just shipped something, a customer complaint revealed a new priority, a technical discovery changed the cost of an item
Deletes items that are no longer relevant

Refinement is where the team builds the shared understanding that makes sprint planning fast. A team that does good continuous refinement walks into sprint planning with a queue of well understood, properly sized items and spends the session confirming the sprint goal and making capacity decisions. A team that skips refinement walks into sprint planning and spends it arguing about what items mean, or worse, picks up items nobody understands and discovers the problems mid sprint.

The junk drawer anti pattern.

The most common backlog failure is the infinite junk drawer: a backlog of six hundred items accumulated over years, most of them never looked at after the day they were created, with no clear priority, no acceptance criteria, and no real plan to build most of them.

A junk drawer backlog creates several problems. First, it makes prioritization impossible, you cannot hold six hundred items in your head well enough to order them meaningfully. Second, it creates false comfort. A long backlog feels like you have everything covered, but most of those items are outdated, duplicate, or irrelevant to what the product actually needs right now. Third, it wastes time. Every refinement session requires wading through old items to find the relevant ones.

Pruning is a feature, not a failure. Deleting an old backlog item that nobody will ever build is not giving up, it is keeping the queue honest. A backlog of thirty well understood items with clear priority is more useful than a backlog of six hundred items where the first thirty are actually going to be built and the rest are noise. Many teams set an explicit maximum backlog depth and delete from the bottom whenever the list grows past it.

The discipline to cut things that probably will not get built is one of the clearest signs of a mature product owner. It takes courage to close an item that someone was excited about once. It takes more courage to keep the list short enough to mean something.

The workflow (copy this).

Follow this sequence every time you bring a new piece of work into the backlog.

Step 1: Capture as a value statement.
Write a short description of the user visible outcome. Use the three part format ("As a user, I want capability, so that value ") or a plain English equivalent that still answers who, what, and why. If you cannot answer all three, do not write the story yet, go have the conversation first.

Step 2: Classify it.
Is this new user visible value (story), a defect in existing behavior (bug), or supporting work with no direct user value (task)? Label it. If you are not sure, it is probably a story whose "why" has not been surfaced yet.

Step 3: Write acceptance criteria.
List three to eight specific, observable conditions that, when all true, mean the story is done. Write them from the user's perspective. Make each one testable: someone who did not write the story should be able to look at the running software and determine whether the criterion is met or not. Challenge vague criteria ("it should work correctly"), replace them with specifics.

Step 4: Place it by priority.
Where does this item belong in the ordered sequence relative to what is already in the backlog? Do not add it at the bottom by default. Ask: what does this displace? What is it more important than? What is it less important than? Place it at the correct position. Write a brief reason for the priority call, this will save you time in future refinement sessions when someone asks why it is where it is.

Step 5: Size it (roughly).
Is it small enough to be completed in a sprint? If not, it is probably an epic and needs to be broken down before it can be picked up. You do not need a point estimate at this stage, just a gut check that the story is a reasonable unit of work.

Step 6: Refine or cut.
As the item moves toward the top of the backlog, revisit it. Are the acceptance criteria still accurate? Has the priority changed? Is it still relevant? If the team has not talked about this item in three sprints and it has not moved up in priority, ask whether it belongs in the backlog at all.

Produce the artifact.

The output of this lesson is a three item mini backlog. Use this template:

Worked example (a simple notes application):

Notice what the worked example demonstrates:
The story (Item 1) has a concrete who, what, and why, and criteria a tester could check against the running app without reading any code.
The bug (Item 2) is clearly a defect in existing behavior, not a new feature request.
The task (Item 3) has no user visible value but is legitimate work that belongs in the backlog.
Each item has a priority reason, making the ordering legible to anyone who looks at the backlog later.

Pitfalls.

Pitfall 1: The story as frozen spec

The tell: The story card is three pages long. It contains wireframes, database schema sketches, API field names, and edge case handling for scenarios that have not yet been validated as real. The developer treats the card as a contract and builds exactly what it says, even after discovering mid implementation that a section is wrong or incomplete. The stakeholder reviews the output, points to a part of the card that was misread, and nobody knows whose fault it is.

Fix: Keep the card short enough to fit on an index card (the original format). Put details in the conversation and in the acceptance criteria, not in the card body. If you find yourself writing more than a paragraph of prose on a story card, ask whether you are documenting decisions that should be made collaboratively during refinement instead.

Pitfall 2: Acceptance criteria that are not observable

The tell: Criteria use words like "correctly," "appropriately," "gracefully," "good performance," or "user friendly." None of these can be tested without subjective judgment. Two people can look at the same feature and genuinely disagree about whether it is "user friendly", meaning the acceptance criterion provides no real shared understanding.

Fix: For every criterion, ask: "Could I hand this to someone who has never seen the system, point them at the running software, and have them tell me unambiguously whether this is true or false?" If the answer is no, rewrite the criterion. Replace "loads quickly" with "loads in under two seconds on a standard broadband connection." Replace "handles errors gracefully" with "displays a readable error message when the save fails and preserves the user's unsaved text."

Pitfall 3: Calling tasks stories

The tell: The backlog contains items like "Write unit tests for the payment module," "Upgrade React to the latest version," "Migrate users table to new schema," all labeled as stories. The velocity chart looks healthy, but the product has not visibly changed for weeks.

Fix: Classify explicitly. For any item, ask: "If this is the only thing we build this sprint, can a user tell the difference?" If no, it is a task or a spike, not a story. Tasks belong in the backlog (or attached to the story they enable), but they should not be counted toward velocity as if they were user value.

Pitfall 4: An unprioritized flat list

The tell: The backlog has tags like "P1," "P2," "P3" but forty items share the P1 tag. Or there are swim lanes labeled "must have / should have / nice to have" but nothing within the swim lanes is ordered. When sprint planning starts, the team argues about which item to pick up first.

Fix: Make priority a position, not a label. The backlog should be strictly ordered so that the item at the top is unambiguously the next thing to work on. If two items feel equally important, ask: "If we could only build one of them this sprint, which one?" That is your ordering criterion. You do not have to be certain, you just have to make the call and be willing to revisit it.

Pitfall 5: The infinite junk drawer backlog

The tell: The backlog has hundreds of items. Nobody remembers why most of them were added. The product owner feels guilty about deleting anything because "someone might want it someday." Refinement sessions spend more time triaging old items than preparing upcoming work. The team has lost trust that the backlog represents what the product actually needs.

Fix: Set a maximum depth, pick a number that the team can actually hold in their heads as a coherent roadmap. Anything below that line must earn its place by being actively refined and moved up, or it gets cut. Hold a periodic "backlog pruning" session focused exclusively on deletion. Closing items that will never be built is not failure; it is honesty about what the product is and is not.

Pitfall 6: Story format cargo culted without the "why"

The tell: Every story starts with "As a user, I want a button to." The word "user" is used indiscriminately for every persona. The "so that" clause is either absent or a restatement of the "I want" clause: "As a user, I want to export my data so that I can export my data." The format is present but the thinking is not.

Fix: Treat the "so that" clause as mandatory and non trivial. If you cannot complete it without repeating the "I want" clause, the value of the story has not been identified yet. Stop and ask: what changes in the user's world when this feature exists? What can they do that they could not do before? What risk or pain does this remove? Until you can answer that, the story is not ready to be written.

Terms used.
Backlog: The ordered list of all work the team has identified as potentially worth doing, user stories, bugs, and tasks, with the highest priority item at the top.
Product backlog: The full set of backlog items owned by the product owner, covering everything the team might build across all future iterations.
Sprint backlog: The subset of backlog items the team has committed to completing in a single sprint, plus the tasks required to complete them.
User story: A short description of a piece of user visible value, written from the user's perspective, that names who wants it, what they want to do, and why it matters to them. Intended as a placeholder for a conversation, not a complete specification.
Acceptance criteria: A set of specific, observable conditions that must all be true for a user story to be considered done. Written from the user's perspective and testable without knowing the implementation.
Value statement: The "so that" clause of a user story, the reason the feature matters to the user, expressed in terms of the outcome they get rather than the feature they receive.
Task: A unit of work that supports delivery but has no direct user visible value on its own. Examples: writing tests, upgrading dependencies, setting up infrastructure.
Bug: A defect in existing behavior, something the system was supposed to do but currently does not. Distinct from a story because it represents restoring promised value rather than adding new value.
Epic: A large, coarse grained story that is too big to be completed in a single sprint and must be broken down into smaller stories before it can be picked up.
Backlog refinement (grooming): The ongoing practice of reviewing, sharpening, splitting, reordering, and pruning backlog items so that the top of the backlog is always ready to be worked on.
Prioritization: The act of deciding the order of items in the backlog, which is most important, which comes next, and which can wait or be cut.
Sprint: A fixed length iteration (typically one to four weeks) during which the team works on a selected set of backlog items and produces a potentially shippable increment.
Increment: The sum of all completed work at the end of an iteration, something that exists in the world, has been tested, and could theoretically be shipped.
Working software: Software that actually runs and does what users need, the primary measure of progress in an empirical process, as opposed to documents, plans, or partially built features.
Definition of Ready: A shared checklist of conditions a story must meet before the team will pick it up in sprint planning (covered in depth at Rung 4).
Definition of Done: A shared checklist of conditions that must be true for any story to count as done, test coverage, code review, deployed to staging, etc. (covered in depth at Rung 4).
Spike: A time boxed investigation or experiment, a form of task used to reduce technical or business uncertainty enough to write a real story.
Vertical slice: A thin piece of end to end functionality that touches every layer of the system and delivers observable user value (covered in depth at Rung 5).
Throughput forecasting: Using the team's historical rate of completing items to predict how much work will be finished by a future date, rather than estimating each item individually.

Going deeper.

Read:
User Stories Applied by Mike Cohn is the most thorough treatment of the three C model (Card, Conversation, Confirmation) and the INVEST criteria for well formed stories (Independent, Negotiable, Valuable, Estimable, Small, Testable). Even reading the first four chapters will sharpen your instincts significantly.
Fifty Quick Ideas to Improve Your User Stories by Gojko Adzic and David Evans is a practical companion, each chapter is a short, concrete technique for a specific failure mode.

Practice:
Take three features from a product you use every day and write them as user stories with acceptance criteria. Then deliberately attempt to break Pitfall 6 on each one: make the "so that" clause as specific and concrete as possible. Notice how it changes the story.
Audit an existing backlog you have access to (or make one up). Classify each item as story, task, or bug. Count how many items have observable acceptance criteria. Note how many items you could not explain without reading surrounding context. This audit will tell you more about the backlog's health than any metric.

Bridge to Rung 3, The Sprint Loop:

You now have a well formed backlog: ordered, top refined, with items you can actually pick up. The next question is: what do you do with it in the context of a time boxed iteration? Rung 3 walks through the full sprint loop, planning, standup, review, and retrospective, explaining what each ceremony is actually for, what its failure mode looks like, and how a team moves from "we have a backlog" to "we have a shipped increment and a better process than we had four weeks ago." The backlog is the fuel; the sprint loop is the engine.


Part 7. The Sprint Loop.

L03, The Sprint Loop: Planning, Standup, Review, Retro.
A sprint is a heartbeat, not a deadline: four ceremonies pump work through the team and pump feedback back, skip or corrupt one beat and the whole rhythm degrades.

Tier: Novice Lesson handle: A one page iteration playbook: sprint goal + work pulled, three blocker style standup check ins, what you would demo at review, and a retro ending in exactly one or two concrete changes.

Intuition.

Picture the human heart. It has four chambers, and they fire in a fixed sequence. Atria fill, ventricles contract, blood flows out, blood flows back. The job of the heart is not to pump blood "when it feels ready." It pumps on a cadence, approximately once per second for a lifetime, because the value of a heartbeat comes from its regularity as much as from any individual beat.

A sprint is the same structure. It has four chambers, planning, standup, review, retrospective, and they fire in sequence on a fixed cadence. Work flows in at planning, moves through the system during the week, flows out (as working software) at review, and feedback about the process itself flows back at retro. Then the cycle starts over.

The analogy goes deeper. If one chamber of the heart fires incorrectly, say the atria skip a beat, the whole system is disrupted, not just that one moment. The same is true of the sprint loop. Teams that have no real sprint goal treat planning as a grocery list. Teams that turn standup into a status report lose their blocker clearance mechanism. Teams that have nothing runnable to demo at review learn nothing from stakeholders. Teams that run retros with no follow through generate cynicism, not improvement. Each corrupted ceremony damages the whole.

What makes the heartbeat metaphor useful is that it captures why the timebox matters. A heartbeat that "runs until it's done pumping" is a medical emergency. A ceremony that "runs until the topic is exhausted" is a scheduling emergency. The timebox is not an arbitrary productivity hack, it is the thing that makes the rhythm a rhythm at all.

By the end of this lesson you will be able to run all four ceremonies with their intentions clear, recognize their signature failure modes by feel, and produce a one page playbook that documents a sprint's intent, its daily check ins, its demo commitment, and its retro output, a single artifact that makes the heartbeat legible to anyone who picks it up.

What's actually happening.

The sprint as a unit of learning.

A sprint is not primarily a unit of delivery, though delivery happens inside it. It is primarily a unit of learning. Every sprint answers two questions:
Can we build a coherent increment of the product, given what we know today about scope, complexity, and our own capacity?
Is what we are building actually valuable to stakeholders?

The first question is answered by the planning and standup rhythm. The second is answered by the review. The retrospective answers a third question that teams often forget to ask: is the way we are working producing the results we want, or are we burning energy in friction?

These three questions nest. You cannot improve the way you work (question three) if you do not regularly produce something real to show (question two). You cannot produce something real to show if your commitments are disconnected from your actual capacity (question one). The four ceremonies are, in this sense, not arbitrary Scrum rituals, they are the minimum set of feedback loops for a team doing uncertain knowledge work.

Ceremony 1: Sprint Planning.

Sprint planning is a negotiation. The product owner brings a priority ordered backlog of refined stories. The team brings its honest estimate of capacity. The output is a sprint goal, a one sentence statement of what the sprint is for, and a sprint backlog, the specific set of stories the team believes it can complete to their definition of done within the timebox.

What "refined" means here.

Planning only works if the stories at the top of the backlog are actually ready, meaning the team understands what done looks like, the work has been discussed enough that there are no obvious open questions, and stories have been sized at least roughly. Refinement (sometimes called grooming) is the upstream activity that makes planning fast. Without it, planning becomes a discovery session, which blows the timebox and produces low confidence commitments.

This is why the workflow in this lesson starts with "refine ahead of planning." Planning should feel like confirming a flight you already booked, not like buying a ticket at the gate.

The sprint goal: the most underused practice in the loop.

The sprint goal is a single sentence that explains why this sprint exists, what business or user outcome it advances. "Complete all stories in the backlog" is not a sprint goal. "Enable a user to complete checkout without a registered account" is a sprint goal. The distinction matters enormously in practice. With a real goal, the team can make mid sprint decisions: if a story turns out harder than expected, they can ask "does this story serve the goal?" and sometimes drop or scope it rather than blowing the sprint. Without a goal, every story is equally load bearing and nothing can be negotiated.

The skill is honesty about capacity.

The central discipline of sprint planning is not decomposing stories or estimating points, it is being honest about how much work the team can actually complete. This is harder than it sounds because most teams operate under a social pressure to say yes, to look capable, to fill the sprint to the brim to demonstrate commitment. The result is overcommitment: a pile of half done work at sprint end that counts as zero in a strict definition of done, a review with nothing to show, and a team that is demoralized because they "didn't finish."

The fix is not working harder. It is pulling less. A team that consistently delivers on a modest commitment builds trust and velocity data far faster than a team that consistently overreaches. Underpromise and overdeliver is a cliche precisely because it is true, and most teams get it backwards under pressure.

Overcommitment is the signature failure mode of sprint planning. You will know it is happening when: every sprint ends with two or three stories "almost done"; the team starts negotiating the definition of done at sprint end to count things as finished; stakeholders begin discounting sprint commitments because they know not everything will land. These are all symptoms of the same root cause: the plan did not match reality.

Ceremony 2: The Daily Standup.

The daily standup is a fifteen minute, standing, timeboxed team synchronization. The canonical format has each person answer three questions: What did I complete since last standup? What will I complete before next standup? What is blocking me or the team?

The third question is the one that matters most, and the first two exist mainly to give it context.

What it is actually for.

The standup is a blocker clearance mechanism, not a status report. The distinction is subtle but critical. A status report flows upward, its audience is management, its purpose is accountability, and the natural response is evaluation ("good job" / "why did that take so long?"). A blocker clearance flows laterally, its audience is teammates, its purpose is removing friction, and the natural response is "I can help with that after we're done here."

When the standup becomes a status report, several things happen simultaneously. Developers start reporting to a manager or Scrum Master instead of talking to each other. The team stops listening when it is not their turn. Blockers go unreported because surfacing them feels like admitting failure. The meeting gets longer because people instinctively fill space when being evaluated. None of the actual coordination that standups are supposed to produce occurs.

The tell for a corrupted standup is directional: if everyone is making eye contact with one person (the manager) rather than with each other, you are watching a status report, not a standup.

Blockers should not wait for standup.

One important nuance: the standup is not the only time blockers should surface. It is a forcing function that ensures every blocker is visible at least once a day, but a blocker that arises at 9 AM on a Tuesday should be surfaced immediately, not held until Wednesday's standup. Teams that treat the standup as their only blocker channel develop a 24 hour latency in clearing friction. The healthy pattern is: raise blockers the moment they appear (in chat, in person, immediately), and use standup to verify that every blocker that emerged since last time has been assigned to someone to clear.

Blockers get raised the moment they appear; standup only verifies every one of them has an owner, it doesn't originate the clearing.

The timebox is not optional.

Fifteen minutes for a team of eight is less than two minutes per person. This forces concision. Topics that need deeper discussion ("let's figure out the architecture of this API together") should be "parked", noted, assigned a time and subset of people, and explicitly taken offline. The discipline of parking keeps the standup from expanding into a design session.

Ceremony 3: The Sprint Review (Demo).

The sprint review is the team showing real, working software to stakeholders and getting their reactions. It is the moment when the outside world, product owners, users, customers, executives, encounters what the team built and tells the team whether it is the right thing.

"Real working software" is load bearing.

Every word in that phrase matters. "Real" means it runs on something close to production infrastructure, not on a developer's local machine with mocked data and special flags. "Working" means it does what it is supposed to do, end to end, without narrated hand waving over incomplete sections. "Software" means you are demonstrating the product, not a slide deck about the product.

The reason this matters is that feedback quality is entirely dependent on what you are asking people to react to. A slide deck produces slide deck feedback: vague approval, minor wording suggestions, things that are easy to evaluate in the abstract. A running product produces product feedback: "wait, why does clicking this button take me back to the home page?" or "this flow assumes I remember my account number, most of our users don't." That kind of feedback is actionable. It changes what you build next. A demo from slides never produces it.

The failure mode: nothing real to show.

The most common review failure mode is having no working software to demonstrate. This almost always traces to how stories were sliced. If a two week sprint was spent building database schemas, API endpoints, and UI scaffolding as three separate tracks that converge into a complete feature only in week three, then weeks one and two have reviews with nothing to show. This is the horizontal slicing trap, organizing work by technical layer rather than by user visible behavior. The fix is covered in depth in rung 5 (vertical slicing), but the pattern is worth flagging here: if your review has nothing runnable, look at how your stories are structured, not at how hard your team worked.

Who attends and what they do.

The review is not a demo for the team. It is a demo for stakeholders, product owners, customers, subject matter experts, anyone whose input shapes the direction of the product. Their job is not to applaud. Their job is to react honestly, ask questions, and help update the backlog. A review where stakeholders say "looks great, keep going" every time is almost certainly not producing real feedback. A review where someone says "actually, I just realized that's not how our users think about this" is doing its job.

Ceremony 4: The Retrospective.

The retrospective turns the lens on the team's own process. Where the review asks "did we build the right thing?", the retro asks "did we work in the right way?"

A basic retro structure: team members reflect on what went well, what was difficult or frustrating, and what they would do differently. The facilitator guides the team to patterns, not complaints. The output is one or two concrete, assigned, time bounded action items, not a list of twelve vague observations.

"One or two" is not an arbitrary constraint.

Teams often want to record every observation. This feels productive. It is actually a trap. A list of twelve retro action items will result in zero follow through. Attention and energy are finite. Trying to improve twelve things at once means improving nothing. Choosing one or two forces the team to prioritize: which process problem, if fixed, would have the highest impact on the next sprint?

The one or two items should be concrete and assigned. "Improve communication" is not an action item. "Before closing any ticket, the engineer adds a comment with the deploy step taken" is an action item. The difference is that the second one is verifiable, at next retro, you can check whether it happened.

The failure mode: venting theater.

A retro that produces no follow through is not a retro. It is a venting session. The danger is not just wasted time, it is that repeated venting with no change actively destroys trust in the process. Engineers learn that raising problems in the retro accomplishes nothing, and they stop raising them. The team's ability to self correct atrophies. By the time a serious problem surfaces in an escalation or a resignation, it has been present (and voiced in retros) for months.

The single most important thing a retro facilitator can do is open the next retro by reading last retro's action items and asking: did these happen? If they did not happen, why not? That ten second moment of accountability is what distinguishes a healthy retro from theater.

The retrospective improves the machine.

A useful way to think about the retro's role in the loop is that planning, standup, and review all operate on the work. Only the retro operates on the system that produces the work. You can execute the other three ceremonies perfectly and still be working in a fundamentally inefficient way, poor tooling, dysfunctional dependencies, unclear ownership, a planning process that takes four hours when it should take ninety minutes. The retro is the only ceremony with a mandate to look at those things and change them.

The timebox principle.

Every ceremony has a timebox. The timebox is not a soft guideline, it is the constraint that makes ceremonies reliably schedulable and protects focus time for the rest of the day.

The discipline is: when time is up, the ceremony ends. If you did not finish, you either made a decision with the information you had, or you schedule a separate smaller meeting to resolve the open item. You do not keep going.

This sounds obvious. It is violated constantly. The way it gets violated is through gradual expansion, a planning meeting that "just needs fifteen more minutes" every time, a retro that runs long because the team is finally talking about something important. Each expansion feels locally justified. The cumulative effect is that ceremonies eat unpredictable chunks of the calendar, focus time becomes unreliable, and developers start dreading ceremony days because they cannot predict when they will regain their flow.

The fix is to treat the timebox as a hard constraint and get better at deciding under time pressure. That is itself a skill worth developing. The timebox forces prioritization, you learn to identify what the meeting must accomplish versus what would be nice to resolve.

Common timeboxes (these are guidelines, not laws, calibrate to team size and sprint length):
Sprint planning: two to four hours for a two week sprint; roughly proportional to sprint length
Daily standup: fifteen minutes
Sprint review: one to two hours for a two week sprint
Retrospective: ninety minutes to two hours

How the four ceremonies connect.

The four ceremonies are not independent rituals that happen to share a calendar. They form a closed feedback loop:

Planning sets intent. It answers: what are we trying to accomplish this sprint, and do we have a realistic plan to accomplish it?

Standup steers daily. It answers: are we still on track toward the sprint goal, and is anything blocking that trajectory?

Review gets external feedback. It answers: is what we built actually valuable and right, from the perspective of people who will use it?

Retro improves the machine. It answers: is the way we are working producing good outcomes, and what would we change about it?

Notice that each operates on a different timescale and a different subject. Planning is forward looking about the sprint. Standup is present looking about today. Review is outward looking at the product. Retro is inward looking at the process. Together they cover all four orientations. Remove any one of them and you lose a dimension of feedback entirely.

Each ceremony answers a different question on a different timescale; drop one and the loop loses a whole dimension of feedback.

A note on sync versus async.

Each ceremony has a mode question: should this be synchronous (everyone in a room or video call at the same time) or asynchronous (written updates, comments, recorded walkthroughs)?

The short answer is that synchronous is appropriate when you need real time negotiation, planning (where you are trading commitments) and review (where you want genuine stakeholder reactions). Asynchronous often works for standup (a written post in a channel can surface blockers as efficiently as a call, with better documentation). Retro sits somewhere in the middle, the discussion benefits from synchrony, but the input gathering phase can be async.

This question deserves its own treatment, and it gets one in rung 8 (Designing the Ceremony Set: Async vs Sync). For now, the principle to carry forward is: synchronous time is expensive; use it for decisions that require live negotiation, and protect the rest.

The workflow (copy this).

Follow this sequence every sprint. Each step has a verification condition.

Step 1, Refine ahead of planning
Before the sprint begins, run a backlog refinement session (or ongoing rolling refinement). Verify: the top several stories in the backlog have clear acceptance criteria, the team has discussed them enough to have no obvious open questions, and they are sized.

Step 2, Sprint planning: pull to a goal and a capacity
Open planning with a sprint goal proposed by the product owner. Discuss whether it is the right goal. Then pull stories from the top of the refined backlog until the team's capacity estimate is filled, and stop there, even if it feels conservative. Verify: you have a one sentence sprint goal and a sprint backlog the team genuinely believes it can complete.

Step 3, Daily: blocker sweeps, not status reports
Each working day, run a fifteen minute standup. Each person says what they completed, what they plan to complete, and, most importantly, whether anything is blocking them or the team. Blockers get assigned to someone for clearance today. Verify: every blocker surfaced in the standup has an owner and an expected resolution time before the next standup.

Step 4, Raise blockers immediately, not just at standup
When a blocker emerges between standups, surface it in chat or to the relevant person immediately. Do not hold it for tomorrow's standup. Verify: the team has a shared norm for how to raise a blocker in real time.

Step 5, Demo working slices at review
At sprint end, demo only what is actually done to your definition of done, runnable, end to end, on real infrastructure. Do not narrate slides about features that are not working yet. Gather stakeholder reactions and update the backlog accordingly. Verify: at least one piece of working software ran in front of at least one stakeholder, and their feedback produced at least one backlog change.

Step 6, Retro: commit to one or two concrete changes
Run the retrospective. Gather what went well and what was difficult. Identify patterns. Choose one or two action items that are specific, assigned, and verifiable at next retro. End the retro only when those items are written down with an owner. Verify: you can read the action items aloud and everyone agrees they are specific enough to check at next retro.

Step 7, Verify last retro's changes landed
Open the next retro by reading last sprint's action items and asking whether each one happened. If it did not, treat that as the first retro topic. Verify: the team has a norm of holding itself accountable to its own commitments.

Produce the artifact.

The one page iteration playbook captures the sprint's intent, its daily check ins, its demo commitment, and its retro output on a single page. Fill it in at the corresponding ceremony; use it as a reference and accountability document through the sprint.

Pitfalls.

Pitfall 1: Overcommitment at planning
The tell: by day six of a ten day sprint, the team has eight open stories, four of them "in progress," and no one thinks they will complete more than half. The backlog grows at the end of every sprint with "spill over" items that are perpetually 80% done.
Fix: At the next planning session, cut the backlog pull by 20 30% relative to what your instinct says. Track what you actually complete. Within two or three sprints you will have real data on your throughput, and you will be able to plan to a realistic capacity. The short term discomfort of pulling less is worth the long term reliability gain.

Pitfall 2: Standup as status theater
The tell: the Scrum Master or manager is the focal point; developers report to them rather than to each other; blockers are mentioned glancingly rather than surfaced as requests for help; the meeting consistently runs over fifteen minutes because people pad their updates.
Fix: Reframe who the standup is for. The team is talking to the team. The manager (if present) is an observer. Try physically rearranging the group so no one is at the "head" of the room. Enforce the timebox. After a week of this, the dynamic usually shifts.

Pitfall 3: Nothing runnable at review
The tell: the team demos mockups, slides, or a local build with special flags that would not work in production. Or the team announces that the feature "is mostly done" and skips the demo. Or the product owner cancels the review because "there's nothing to show."
Fix: If you have nothing to demo, hold the review anyway and use the time to discuss why. Almost always the answer is horizontal slicing, work organized by technical layer rather than by user visible behavior. This is a story structure problem, not a work ethic problem. It is addressed directly in rung 5.

Pitfall 4: Retro with no follow through
The tell: the same complaints appear in the retro two, three, four sprints in a row. The team generates a long list of observations but the list never shrinks. When you ask which action items from last retro were completed, there is an awkward silence.
Fix: Make the opening of every retro a reading of last retro's action items. Treat uncompleted actions as the first agenda topic, not as something to quietly drop. This small habit creates accountability without blame and makes the retro's product feel real rather than ceremonial.

Pitfall 5: Meetings that run until "done"
The tell: planning takes four hours because no one is willing to commit to a goal until every question is resolved. Retro runs 90 minutes over because "we're finally having an important conversation." Standup turns into a design session.
Fix: Enforce the timebox even when it is uncomfortable. If a topic is important enough to continue, schedule a separate focused meeting with the right subset of people. The timebox is not the enemy of good decisions, it forces good decisions under realistic constraints.

Pitfall 6: Blockers held until standup
The tell: a developer is stuck for four hours waiting for an answer, and when asked why they didn't reach out, they say "I was going to mention it at standup tomorrow." A blocker that surfaces at 2 PM on Wednesday waits until 9 AM Thursday to get an owner.
Fix: Establish a team norm that blockers are raised the moment they appear, in the team chat, by tapping someone on the shoulder, by posting in a shared channel. Standup verifies that all blockers have owners. It does not originate the clearing process.

Terms used.
Sprint: a fixed length timebox (commonly one or two weeks) during which a team works toward a sprint goal and produces a potentially shippable increment.
Sprint planning: the opening ceremony of a sprint in which the team sets a sprint goal and pulls a believable amount of refined work from the product backlog into the sprint backlog.
Sprint goal: a single sentence describing what the sprint is intended to accomplish, in terms of user or business value; it allows mid sprint scope negotiation.
Sprint backlog: the set of stories the team has committed to completing during the sprint.
Backlog refinement (grooming): the upstream activity of reviewing, clarifying, and sizing stories so that they are ready to enter planning without ambiguity.
Capacity: the amount of work a team can actually complete in a sprint, accounting for holidays, interruptions, part time availability, and realistic throughput based on past performance.
Overcommitment: pulling more work into a sprint than the team can realistically complete, producing a pile of partially done work at sprint end.
Daily standup: a fifteen minute timeboxed daily synchronization ceremony in which team members surface blockers and coordinate toward the sprint goal.
Blocker: anything that prevents a team member or the team from making progress on a story, a missing dependency, an unanswered question, a technical obstacle, a waiting handoff.
Sprint review: the ceremony at sprint end in which the team demonstrates real, working software to stakeholders and collects feedback that informs the next sprint.
Demo: the act of running working software in front of stakeholders as part of the sprint review.
Retrospective: the ceremony at sprint end in which the team inspects its own process, identifies what helped and hurt, and commits to one or two concrete improvements.
Action item: a specific, assigned, verifiable task that emerges from a retrospective; the mechanism by which the retro produces real change.
Timebox: a fixed duration constraint on a meeting or activity; the meeting ends when the time expires, not when the topic is exhausted.
Cadence: the regular, predictable rhythm of a recurring ceremony or event.
Working software: software that runs end to end on real (or near real) infrastructure and can be demonstrated without narration over incomplete sections.
Increment: the sum of all work completed to the definition of done during a sprint; what the team has to show at review.
Ceremony: a structured, timeboxed meeting that serves a specific purpose in the iteration loop; the four main ceremonies are planning, standup, review, and retrospective.
Inspect and adapt: the empirical process control principle of regularly examining real results and adjusting based on what you find.
Vertical slice: a story organized by user visible behavior end to end (relevant here as the precondition for having something to demo at review; covered fully in rung 5).
Horizontal slice: a story organized by technical layer (database, API, UI) rather than by user behavior; typically cannot be demonstrated at review because no layer alone produces user visible value.
Definition of Done: the team's shared quality gate defining what "complete" means for any story; introduced formally in rung 4.

Going deeper.

Read:
The Scrum Guide (free at scrumguides.org) is short and worth reading once to understand what the ceremonies are supposed to be, even if you later modify them.
Esther Derby and Diana Larsen's Agile Retrospectives is the definitive reference on facilitating retros that produce real change rather than venting.
Any writing by Jeff Patton on user story mapping and the review ceremony will sharpen your instinct for what makes a demo valuable.

Practice:
Run a personal sprint: pick a personal project, set a one week timebox, define a goal, hold a solo "review" at the end where you evaluate what you actually built versus what you planned. The overcommitment failure mode will be visible within the first sprint.
In your next team standup, count how many times blockers are surfaced versus how many times the meeting produces only status updates. Note the ratio. A healthy standup is blocker heavy.
At your next retro, read last retro's action items first. Notice what that changes about the room's energy.

Bridge to Rung 4, Definition of Ready and Definition of Done:
This lesson treated "refined" and "done" as terms without pinning their exact content. Rung 4 makes both precise. The Definition of Ready is the team's shared gate for what a story must have before it enters planning, so that planning does not collapse into a discovery session. The Definition of Done is the shared gate for what a story must have before it counts as complete, so that review does not demo half finished work and retro does not spend its time arguing over whether something is "really" done. These two quality gates are what give the sprint loop its structural integrity. Without them, both planning and review are built on sand.


Part 8. Definition Of Ready And Done.

Lesson 4, Definition of Ready and Definition of Done: Shared Quality Gates.
Two words everybody uses and nobody agrees on: "ready" and "done" carry different meanings for every person on a team until the team writes down exactly what those words mean, these two checklists do that work.

Tier: Novice Lesson handle: A Definition of Ready (5, 7 checks) and Definition of Done (5, 7 checks) for one real team, plus a walkthrough of one backlog item through both gates, naming where it fails each.

Intuition.

Imagine a road trip with four people. Someone texts the group chat: "I'm almost ready." One person reads that and thinks five minutes. Another assumes twenty. A third figures the sender means ready to pack, not ready to leave. The fourth decides to grab coffee since there's clearly time.

When the car is supposed to leave at 9:00, three people are standing in the driveway at 9:05 and the fourth is still in the shower, because "almost ready" meant something different to every reader. Nobody lied. Nobody was careless. The word just wasn't pinned down.

Software teams do this constantly. "Is that story ready for the sprint?", "Yeah, pretty much." "Is that ticket done?", "It's done on my end." These answers feel honest to the person giving them. But "pretty much ready" might mean the acceptance criteria are written but nobody knows what the third party API returns on an error. And "done on my end" might mean the code compiles and passes one happy path manual test, while review, automated tests, staging deployment, and documentation are still untouched.

The Definition of Ready and the Definition of Done are the team's written agreement about what those two words mean. They're not methodology law handed down from a framework. They're a shared vocabulary the team writes together so that everyone is reading the same definition when they say the word.

The Definition of Ready (DoR) is the gate a backlog item must pass through before the team commits to it in a sprint. It answers: "Is this story safe to pick up?" The Definition of Done (DoD) is the gate work must pass through before it counts as finished. It answers: "Is this story actually complete, or just mostly complete in someone's head?"

Both gates address the same root problem: invisible work. Work that exists but isn't accounted for. When invisible work surfaces in the middle of a sprint, or worse, in a pile at the end of a quarter, it disrupts flow, erodes trust in estimates, and quietly exhausts the team. Making the gates explicit makes the work visible and plannable.

What's actually happening.

The problem these gates solve.

Every team has a gap between what it says and what it means. In the absence of explicit agreements, each person fills the gap with their own private definition. This isn't a character flaw, it's just how language works when context is assumed but not stated.

The cost of that gap compounds over time. A story enters a sprint without clear acceptance criteria, and midway through a developer realizes they've been building the wrong behavior. A story gets marked "done" before it's been through code review, and review comments surface breaking changes the day before release. A stakeholder sees "12 stories done this sprint" and assumes they're shippable; the team knows three of them still need integration testing, but nobody said that out loud.

Both the Definition of Ready and the Definition of Done are pre commitments. The team agrees, at a calm moment when there's no immediate pressure, what the bar is. Then, when the pressure is on, the checklist holds the line.

Definition of Ready: the gate before commitment.

The Definition of Ready specifies what must be true about a backlog item before the team agrees to pull it into a sprint. Think of it as the intake checklist for a surgical ward: the patient doesn't go into the operating room until the prep work is done, because half prepared patients cause problems during surgery that are far more expensive than delaying admission.

A typical DoR has five to seven checks. The exact list belongs to the team, but here are the categories that almost always belong on it:

Value is clear. The story should explain what user or business need it addresses. If a developer reads it and can't answer "why does this matter?", it's not ready. This isn't bureaucracy, it's the minimum context a person needs to make good decisions while building.

Acceptance criteria exist. The story should specify observable conditions that confirm it's working correctly. "User can reset password" is not acceptance criteria. "User receives a reset email within 60 seconds, the link expires after 24 hours, and submitting an unknown email shows a generic confirmation message rather than disclosing account existence" is acceptance criteria. These don't have to be exhaustive test scripts, but they have to be specific enough to drive a conversation if the developer has a question, and to anchor what "done" means for this particular story.

Dependencies are known. If this story depends on another team's API, a design asset, a legal sign off, or a story not yet completed, those dependencies should be identified and either resolved or have a clear path to resolution before the sprint starts. Discovering a blocked dependency mid sprint is one of the most common causes of sprint failure.

Small enough for one iteration. A story that will take three or four weeks to complete can't be completed in a one or two week sprint. That means the team can never call it done within the timebox, which defeats the whole point of the sprint. Stories that are too big belong back in refinement to be split. The DoR makes "small enough" a named requirement rather than an afterthought. (This connects directly to rung 5, where you'll learn the patterns for splitting well.)

No blocking unknowns. There's a difference between "we know roughly how to do this" and "there's a question about this that could invalidate our approach entirely." If there's a significant technical or business unknown that could send the work sideways, the right move is a spike, a short, timeboxed investigation whose outcome is knowledge, not shippable code, before the story enters a sprint. A spike resolves a specific question ("can we integrate with this third party service?") and produces a conclusion ("yes, here's how / no, here's why not"). The DoR check is: has that spike happened? If yes, carry on. If no, the story isn't ready, add the spike to the backlog, do it first, then re evaluate.

A blocking unknown is not a reason to guess, it's a reason to spike first and re check the DoR after.

These checks are not hoops. They're the team's collective judgment about what information a person needs before they can do the work efficiently. When a story lacks any of these, the work stalls not because the developer is slow but because the answer to a necessary question isn't in the room.

DoR's organizational purpose.

The Definition of Ready gives the team standing to push back. Without it, saying "I don't think this story is clear enough to start" feels like a personal judgment call, maybe even an obstructionist move. With a DoR, it's not personal: "The story doesn't have acceptance criteria yet. Per our DoR, it's not ready. Let's finish defining it in refinement and bring it to the next sprint."

That shift matters enormously. It moves the conversation from "you're being difficult" to "we have a shared standard and this item doesn't meet it yet." The standard was agreed on in advance by everybody in the room, including the person who wrote the story.

The DoR is also what refinement sessions are for. Refinement (sometimes called backlog grooming) is the ongoing team practice of reviewing upcoming stories and pulling them to ready. It's the manufacturing prep work before the sprint begins, making sure the raw materials are actually ready to be worked. Teams that skip refinement consistently find themselves starting sprints with stories that aren't ready, and then losing days to questions that could have been answered before the sprint began.

Definition of Done: the gate before "finished".

The Definition of Done specifies what must be true about a piece of work before the team counts it as complete. It's the quality bar that every story must clear.

A typical DoD also has five to seven checks. Again, the exact list belongs to the team, but the categories that almost always appear:

Code reviewed. Another team member has read the code, understood it, and either approved it or had their comments addressed. Review catches bugs, shares knowledge, and keeps the codebase coherent. A "done" story whose code hasn't been reviewed is a story that may have defects nobody has seen yet.

Automated tests written and passing. Whatever the team's testing strategy is, unit tests, integration tests, a targeted set of end to end tests, the story's tests exist and pass. If the team has a coverage standard, it's met. "It works when I run it manually" is not the same as "the tests run green in CI."

Merged to the main branch. The code isn't done if it's living in a long lived feature branch that hasn't been integrated. Integration debt, branches that have diverged, is a real cost that gets paid when the branch finally merges. Done means merged, not "ready to merge."

Deployed to the appropriate environment. Depending on the team's deployment pipeline, done might mean deployed to a staging environment, to production, or to whatever the agreed upon target is. A story that works locally but hasn't been deployed to staging is a story that might fail in staging for reasons that have nothing to do with the code itself. Done means deployed, not "works on my machine."

Acceptance criteria verified. The conditions written in the story were tested, and they pass. This is a direct link back to the DoR: you wrote the criteria before the story was started, and now you verify them before the story is closed.

Documentation updated (where applicable). If the feature changes user facing behavior, or changes an API contract, or introduces a new configuration option, is the relevant documentation updated? Teams vary on this: some require it for every story, others only for interface facing changes. What matters is that the team has an explicit agreement rather than hoping someone will remember.

DoD's organizational purpose.

The Definition of Done kills the lie that "done" is a feeling rather than a verifiable state.

Without a DoD, "done" means whatever the person closing the ticket thinks it means that day. On a good day, it means thoroughly finished. On a stressful day close to a sprint deadline, it means "I got the feature working and I'll clean up the tests later." The "later" almost never comes. The unfinished work doesn't disappear, it accumulates in a hidden backlog that the team isn't tracking or estimating.

With a DoD, "done" is a checklist. Either all the boxes are checked or the story isn't done. There is no "done on my end." There is no "mostly done." There is done, checklist passed, and not done. That's a much less comfortable place to work in the short term. It means some sprints end with stories that didn't make it across the line. It means having a direct conversation: "This story isn't done. It doesn't have tests." But it produces an honest picture of where things stand, which is the only foundation you can plan and forecast on.

The invisible work failure mode.

This is the most consequential thing to understand about the DoD, and it's worth spending real time on.

When a DoD is incomplete, when it omits testing, or code review, or deployment, the team is not actually skipping that work. They're just not scheduling it. The work doesn't go away. It piles up.

Imagine a sprint where six stories are "done" in the first sense: the features work locally. But none of them have been reviewed, tested properly, or deployed. In sprint terms, the team shipped six stories. In reality, the team has a pile of six untested, unreviewed, undeployed chunks of code that all need the same finishing work at the same time. When the quarter ends and there's a release push, all of that deferred work lands at once. The team suddenly has what looks like a "bug sprint" or "hardening sprint", not because something went wrong, but because the real work was never accounted for in the definition of done.

This is the invisible backlog. Every "done" story that wasn't actually done carried invisible work with it. The team's velocity numbers looked healthy throughout the quarter because they were measuring a fictional definition of done. The crunch at release was predictable, had anyone been looking.

A complete DoD makes that finishing work visible and forces it to be planned. If review, testing, and deployment are part of done, they can't be deferred, they show up in capacity estimates, they block the story from being counted, and they force the team to think about testing infrastructure, deployment pipelines, and review practices as real work rather than assumed background activity.

This connects directly to estimation. Any work omitted from the DoD is work that can't be estimated, because it's not counted. Stories will consistently complete faster in the sprint than they do in reality, because reality includes the hidden work and the sprint didn't. This is one of the most common sources of velocity inflation and forecast unreliability. Rung 6 covers estimation in depth; for now, the principle is: you can't estimate what you don't name.

Both gates are team agreements, not methodology law.

Neither the DoR nor the DoD is handed down by Scrum or any other framework. The frameworks gesture at the concepts, but the content belongs to the team.

This means a startup building an internal prototype might have a DoD that says: code reviewed, manually tested on staging, merged. A team building financial software might have a DoD that adds: security review passed, audit log updated, compliance checklist signed off. A team with a large legacy system and no CI pipeline might have a DoD that includes: deployed manually, smoke test completed, rollback plan documented. None of these is wrong. They're calibrated to context.

The appropriate DoD is the minimum bar that lets the team say, honestly, "a user or the business could rely on this." That bar differs by domain, by deployment frequency, by regulatory requirements, and by team maturity.

What's not acceptable is a DoD shaped by wishful thinking rather than actual quality standards. A DoD that says "code written, seems to work" is not a quality gate, it's a formalization of corner cutting. The team has to be honest about what "done enough to rely on" actually requires in their context, and then name all of it.

Similarly, a DoR that says "a ticket exists" is not a real gate. And a DoR so exacting that it requires design specs, legal sign off, infrastructure pre provisioning, and stakeholder sign off before any story can enter a sprint will mean nothing ever gets in. Both gates need to be calibrated to "the minimum we need to not be blocked or surprised" rather than either perfunctory or aspirational.

The spectrums, not binaries.

Ready and done are not binary in the real world. Teams often find themselves in gray zones:
The story has acceptance criteria but they're ambiguous on one edge case. Ready? Probably, if the team can answer the ambiguity quickly in planning.
The code is reviewed and tested but docs aren't updated for a minor internal change. Done? The team decides.
The deployment is blocked by a downstream dependency outside the team's control. Done? Probably not, but the team might have a "done pending deploy" state for this scenario.

The gates are decision aids, not rigid barriers. The team uses them to have consistent conversations rather than idiosyncratic ones. When a gray zone appears, the conversation to have is: "What's the spirit of this check? Does this situation satisfy it?" And then the team makes a call and records it. If the same gray zone recurs, it becomes a refinement point for the next version of the checklist.

The workflow (copy this).

This is the repeating cycle for introducing and maintaining the two gates.

Step 1: Draft the DoR together as a team (one session, 45 minutes)

Bring the whole team, developers, QA, product owner, anyone who touches stories before or during a sprint. Start with a real backlog item that recently caused confusion or stalled during a sprint. Ask: "What would we have needed to know about this story before starting it to avoid what happened?" Collect answers. Group them. Those groups become your DoR checks. Aim for five to seven. Write them as yes/no questions or binary conditions. ("Do acceptance criteria exist?" rather than "Acceptance criteria are pretty clear.") Post the result somewhere visible, a wiki page, a pinned Slack message, a laminated card above the board.

Step 2: Draft the DoD together (same session or separate, 45 minutes)

Same process, different question: "What work are we consistently deferring that we then have to finish later?" Common answers: tests, review, deployment, documentation. Each named item becomes a DoD check. Be honest about what the team actually relies on to feel confident shipping. Again, five to seven checks, binary, posted visibly.

Step 3: Apply the DoR at refinement

During every refinement session, use the DoR checklist as the exit gate. Stories that pass all checks move to "ready" status. Stories that fail one or more are flagged with the specific check they're failing. Someone, usually the product owner, owns resolving those failures before the next refinement. The team doesn't argue about whether a story is ready; they check the list.

Step 4: Apply the DoD before closing any story

When a developer or pair believes a story is finished, they walk through the DoD before moving the card to "done." If any check isn't green, the card stays in progress. The card moves to done only when every check passes. In code review or CI tools, some of these checks can be automated: a PR can't be merged until tests pass, for instance. Automate what you can; the rest is manual discipline.

Step 5: Revisit both gates at retrospectives

The DoR and DoD are living documents. At each retrospective, spend five minutes asking: "Did our DoR catch what it should have? Did any story enter the sprint and immediately stall on a question that a DoR check would have caught? Did our DoD fully represent what 'done' should mean, or did we find ourselves doing work after the card was closed?" Update the lists when the answer to any of these is yes. The gates should improve as the team learns.

Every story flows through the same two gates, and the gates themselves get revised every retro, the cycle never stops.

Produce the artifact.

Below is a template for the two checklists, followed by a worked walkthrough of a single story through both gates.

Worked walkthrough.

The story:
As a registered user, I want to reset my password via email so that I can regain access if I forget it.

Walking it through the DoR:

Verdict: Not ready. Two hard failures and one partial. The story needs acceptance criteria written, the email provider dependency confirmed, and the session invalidation question answered (either via spike or an explicit "out of scope for this story" decision). Put it back in refinement.

After refinement, assume the story is now properly specified. Walking it through the DoD mid sprint:

Developer says: "I'm done, the feature works. I've tested it manually in my local environment. Pushing to done."

Verdict: Not done. This is "works on my machine, happy path only, unreviewed, untested, undeployed." Marking it done would push four chunks of real work into the invisible backlog. The card stays in progress until all checks pass.

Pitfalls.

Pitfall 1: No gates at all, "done" is vibes
The tell: Teams disagree in sprint reviews about whether a story is really done. The same story gets re opened repeatedly. Velocity numbers look good but releases are chaotic.
Fix: Run a single team session to draft both checklists. Even a rough first draft beats nothing. The gates don't have to be perfect to be useful, they just have to exist.

Pitfall 2: DoR so strict nothing is ever ready
The tell: Stories sit in refinement for weeks because the team keeps finding more criteria to satisfy before they'll commit. Sprints start thin or sprint planning becomes a hunt for anything ready to pull.
Fix: Revisit the DoR and ask for each check: "Has failing this check ever actually caused a sprint problem?" Remove checks that are theoretical rather than empirical. The DoR should block half baked stories, not merely imperfect ones. There's a meaningful difference.

Pitfall 3: DoD omits testing, review, or deployment, the invisible work accumulates
The tell: Sprints look productive by story count but releases require a "hardening sprint" or "bug bash." The team is always surprised by how much work remains at release time.
Fix: Audit the DoD against what actually happens at release: "What do we always end up doing to stories right before we ship?" Each item on that list belongs in the DoD. Make the work visible; then it can be planned.

Pitfall 4: Gates handed down rather than team owned
The tell: Nobody actually uses the checklists. They exist in a Confluence page last updated two years ago. People check them only when a process auditor asks.
Fix: The team has to write the checks themselves. A DoD that a manager imposed feels like bureaucracy. A DoD the team wrote together feels like self protection. Run the drafting session, put the list somewhere everyone can see it during the sprint, and refer to it explicitly in sprint reviews and retros. Ownership comes from authorship.

Pitfall 5: "Done" vs "done done" confusion
The tell: Someone says a story is "done" and a teammate asks "done or done done?", meaning, the colloquial done or the DoD done. The question exists because the two are known to differ.
Fix: "Done done" shouldn't be a separate concept. If the word "done" means two things on the team, the DoD isn't being enforced. Every time a story gets closed without meeting all DoD checks, name it explicitly in the retro. The phrase "done done" is a symptom, the team already knows the bar isn't being held, and they've developed a vocabulary around the gap.

Pitfall 6: Gates never revisited as context changes
The tell: The DoR requires a design spec, but the team moved to a continuous discovery process where designs emerge alongside development. The DoD requires deployment to staging, but the team now has a zero downtime CI/CD pipeline and deploys every merge to production. The checklists describe a team that no longer exists.
Fix: Build a "five minute gate audit" into every retrospective. Two questions: "Did any story enter that shouldn't have? Did any story get closed that wasn't actually done?" If yes, update the lists. The gates are a living document. Outdated gates become noise that the team learns to tune out, and then you're back to no gates at all.

Terms used.
Definition of Ready (DoR): A team authored checklist specifying what must be true about a backlog item before the team commits to it in a sprint. Prevents half baked work from entering the iteration.
Definition of Done (DoD): A team authored checklist specifying what must be true before a story counts as complete. Prevents "done" from meaning anything less than the full quality bar.
Done done: Informal team phrase for work that has met the full Definition of Done, as opposed to "done" in the sense of "developer finished coding." The phrase itself is a signal that the DoD isn't being enforced.
Quality gate: A checkpoint at which work is evaluated against an explicit, agreed upon standard before it can proceed (into a sprint) or be counted (as complete).
Invisible work: Work that must be done to actually finish a story, testing, review, deployment, documentation, that isn't named in the Definition of Done and therefore isn't planned for or estimated. Invisible work accumulates as a hidden backlog.
Spike: A short, timeboxed piece of work whose output is a specific answer to a technical or business question, not shippable code. Used to resolve a blocking unknown before a story is committed to a sprint.
Acceptance criteria: Explicit, observable conditions that must be true for a user story to be considered correctly implemented. Specific enough to verify, general enough not to prescribe the implementation.
Backlog refinement (grooming): The ongoing team practice of reviewing upcoming backlog items, applying the DoR, resolving gaps, and pulling stories to a "ready" state before sprint planning.
Sprint: A fixed length iteration (commonly one or two weeks) during which the team commits to completing a set of stories. The unit of work that DoR governs at entry and DoD governs at exit.
Sprint planning: The ceremony at the start of a sprint in which the team pulls ready stories from the backlog and commits to a sprint goal.
Retrospective: The ceremony at the end of a sprint in which the team reflects on its process and makes specific improvements. The appropriate moment to revisit and update both the DoR and DoD.
Velocity: The number of story points (or stories) a team completes per sprint, used as a capacity signal for future planning. Meaningless or misleading if the Definition of Done is incomplete, because "completed" stories carry hidden work.
Vertical slice: A thin end to end implementation that touches every layer needed to deliver a piece of value, relevant here as the solution to a story that fails the "small enough" DoR check.
Working software: Software that is tested, reviewed, integrated, and deployable, the standard a complete DoD is designed to enforce.
Timebox: A fixed window of time in which a task or ceremony must complete. Sprints are timeboxes; spikes are timeboxes.
Blocker: A dependency or unresolved question that prevents a story from being started or completed. The DoR is specifically designed to surface blockers before they stall a sprint.

Going deeper.

Read:
The Scrum Guide (free at scrumguides.org) defines Done and Product Backlog Refinement in a few concise pages. Read it for the baseline, then notice what it deliberately leaves unspecified, that's the space your team fills with its own DoR and DoD.
"Agile Estimating and Planning" by Mike Cohn has an extended treatment of what belongs in a Definition of Done and how it connects to release planning.

Practice:
Pull three recent stories your team closed as "done" and walk each one through your current DoD. How many pass every check? What was skipped? The gaps in that exercise are the gaps in your DoD.
Audit your last two sprints for any story that got reopened after being closed, or any bug filed against a story that was "done." Each of those is evidence of a DoD check that was missing or not enforced.
Time how long your team's stories actually spend in review and testing versus coding. If the post coding work is significant and your DoD doesn't call it out explicitly, you're underplanning by that amount every sprint.

Bridge to Rung 5, Vertical Slicing:

One of the DoR's checks is that a story must be small enough to complete in one sprint. In practice, this is the check that fails most often for teams working on complex features. The solution isn't to relax the check, it's to learn to split stories well.

Rung 5 teaches the patterns for splitting a too big story into thin, vertical slices that each deliver demonstrable end to end value. The key word is vertical: each slice touches every layer (API, logic, UI, persistence) for a narrow scope, rather than "the back end layer first, the front end later." Horizontal splits, back end now, front end next sprint, are a common trap that produces slices that can't be independently verified, demoed, or shipped. They also obscure whether the integration between layers works until late in the process.

Learning to split well is what makes the "small enough" DoR check passable without just gaming it. If you find yourself either marking half baked stories as ready or struggling to get anything into a sprint, rung 5 is your next step.


Part 9. Splitting Stories Vertical Slices.

Rung 5, Splitting Stories into Vertical Slices.
The highest leverage skill in iterative delivery: split a too big story into thin end to end slices that each ship demonstrable value, and refuse every horizontal layer disguised as a story.

Tier: Intermediate Lesson handle: One too big story split into 3, 5 vertical slices using a named pattern, each independently demoable, plus one sentence naming a fake horizontal split you rejected and why.

Intuition.

Imagine a wedding cake. It has four distinct horizontal layers: a dense sponge base, a layer of lemon curd, a layer of buttercream, and a fondant top. If you're catering a small wedding and you need to feed the first guests right now, you have a problem: none of those layers is edible on its own. The sponge alone is dry and sad. The buttercream alone is just fat and sugar. You cannot hand someone a slice of fondant and call it dessert. You have to assemble the entire cake before a single person gets to eat a single bite. If the kitchen runs out of lemon curd on the day, the whole cake is blocked. If the fondant comes out wrong, the cake is wrong. There is no intermediate point at which anyone is fed.

Now imagine you're cutting vertical slices. Each slice, however narrow, has all four layers. It has the sponge, the curd, the buttercream, the fondant. It is a complete, self contained, edible piece of cake. You can hand the first guest a thin vertical slice right now. If you run out of one ingredient halfway through, every slice already cut was still a real dessert. If you decide the lemon curd was a mistake, you found out on slice one, not after baking eight tiers.

This is the story splitting problem in a single image. Software features are cakes. They have layers: database schema, business logic, API surface, UI components, integration wiring. The horizontal trap is to build each layer as its own sprint deliverable. "Sprint 1: all the schema. Sprint 2: all the API endpoints. Sprint 3: all the UI." It feels organized. The swimlanes look tidy. The Gantt chart loves it. And at the end of sprint 3, and only at the end of sprint 3, does anyone get to taste the cake.

A vertical slice cuts through all the layers at once, but for just one narrow scenario. It is thin and complete. A user can actually use it. You can put it in front of a real person and get real feedback. If you're wrong about the design, you find out after one sprint's worth of work, not after twelve.

This lesson is about how to make that cut.

Horizontal layers produce nothing usable until every layer is finished; vertical slices ship something real every sprint.

What's actually happening.

The horizontal trap, examined.

The horizontal trap is seductive precisely because it maps to how engineers naturally think about technical work. Database migrations, API design, and UI components are genuinely different disciplines. They require different mental modes. Batching all migrations together and all API work together feels efficient, you're in the zone, you build momentum within a discipline, you avoid context switching between layers.

But this efficiency is an illusion, and it carries a hidden cost that compounds over time.

When you build all your database work in sprint 1, you've made a bet: you believe your schema is right. You haven't shown it to anyone yet. There's been no user testing, no real usage, no feedback from the product owner seeing the UI. You've locked in decisions, column names, relationships, constraints, based on assumptions about how the feature will ultimately work. Then in sprint 2, you write API endpoints against that schema. You've doubled down on those assumptions. Then in sprint 3, the UI developer finally wires up the real interface, the product owner sees it for the first time, and says "oh, I meant something different." Now the migration is wrong. The endpoints are wrong. The schema needs to be redone. You have three sprints of inventory, work that was done but never validated, and you have to undo much of it.

This is the big bang integration problem. Every plan driven waterfall project experienced this. You gathered requirements, designed, built all the pieces, then integrated them at the end, and found out that the pieces didn't fit, the requirements were misunderstood, or the users wanted something different. Agile was invented precisely to escape this pattern. But if you allow horizontal splits inside an agile process, you've smuggled waterfall back in, just at a smaller scale. Instead of a six month big bang, you get a six sprint big bang within the feature. The rhythm is faster but the failure mode is identical.

There's a second, quieter cost: horizontal splits generate inventory. Work that is done but not integrated is inventory. It's work that isn't delivering value yet. It's a pile of partially assembled cake sitting in the kitchen while guests are hungry. Inventory carries risk: it can become stale if requirements shift, it can rot if the engineer who built it leaves the team, it can block other work. The lean manufacturing insight, that inventory is waste, applies directly here. Every horizontal layer completed but not yet shippable is inventory you're accumulating, not value you're delivering.

What a vertical slice actually is.

A vertical slice is a complete, end to end implementation of a narrow scenario. "Narrow" is the operative word. Not all scenarios. Not all edge cases. Not all currencies. Not the full admin panel. Just one thing, fully done, from the user's first click all the way through to the database and back.

When we say "end to end" we mean: a real user can trigger the behavior and see a real result. Not a mocked result. Not a stub. Not "the frontend works but the backend is hardcoded." A real, working slice of the system.

When we say "narrow" we mean: it doesn't have to handle every case. A search feature doesn't have to handle empty queries, multiple filters, pagination, and international characters in the first slice. It has to handle a simple query from a logged in user and return results. That's the slice. Everything else comes in later slices.

The test is: can you demo this to a real stakeholder and have them confirm they've seen working software? Not a wireframe. Not a prototype. Not a mocked demo. Running code that a user could actually use, right now, in production.

The splitting toolbox: six patterns.

Story splitting is a skill, and like all skills it has a toolbox. Different patterns apply to different shapes of story. Here are the six patterns you'll reach for most often.

Pattern 1: By workflow step

Many user stories describe a multi step workflow: "As a user, I can submit an expense report." Submitting an expense report might involve: creating a draft, attaching receipts, selecting a category, submitting for approval, receiving a notification when approved. Each step in that workflow is a potential split point.

Slice 1: A user can create an expense report with a title and a single line item, submit it, and see it appear as "pending."
Slice 2: A user can attach a receipt image to an existing expense report.
Slice 3: A manager can see pending expense reports and approve or reject them.
Slice 4: The submitter receives a notification when their report is approved.

Each of these is a real, working feature a real user could use. None is a layer. All are vertical.

Pattern 2: By business rule (simple case before special cases)

Many stories have a core happy path plus a series of business rules that handle exceptions. "As a user I can check out." The simple case is: one item, one standard shipping option, a credit card. The special cases are: coupons, gift cards, expedited shipping, address validation failures, cards that decline, partial refunds.

Split by introducing one rule at a time:
Slice 1: A user can check out with a single item and a credit card (no discount, standard shipping).
Slice 2: A user can apply a discount code at checkout.
Slice 3: A user can choose expedited shipping at checkout.
Slice 4: A user sees a clear error when their card declines and can retry.

You're not shipping a broken feature in slice 1; you're shipping the simplest complete version of the feature. A real user with a valid card and no coupon can check out right now.

Pattern 3: Happy path, then edge cases

This is a close cousin of the business rule pattern. Build the path that works first, then handle the paths that fail or diverge.

Slice 1: A user can log in with a valid username and password.
Slice 2: A user who enters the wrong password sees an error message and can try again.
Slice 3: A user who fails three times is locked out and can reset their password by email.

The happy path is shippable on day one. Every subsequent slice adds robustness to a feature that already works.

Pattern 4: By data variation

If a feature needs to handle multiple types of data, multiple currencies, multiple file formats, multiple languages, you can ship support for one variation first.

Slice 1: Users can view invoice totals in USD.
Slice 2: Users can view invoice totals in EUR.
Slice 3: Users can view invoice totals in any of our supported currencies, with the user's preference saved.

This is not a fake split. A user in the US can genuinely use slice 1. You're not hiding incomplete work; you're shipping incrementally expanding coverage.

Pattern 5: By interface or channel

If a feature needs to be accessible through multiple interfaces, a REST API, a UI, a mobile client, a webhook, you can build one interface at a time.

Slice 1: A developer can create a customer via the API and receive a success response with the customer ID.
Slice 2: An admin can create a customer through the admin UI, using the same underlying logic.
Slice 3: A customer can self register through the public facing signup page.

The API slice is genuinely shippable to developers and automated systems. The UI slices add access channels, each independently valuable.

Pattern 6: By reducing scope within a single scenario

Sometimes a story is too big not because it has multiple scenarios, but because the single scenario it describes is too complex. You can scope it down: instead of the full featured version, build a simpler version that still delivers real value.

"As a user I can search for products with filters, sorting, and pagination" becomes:
Slice 1: A user can search for products by keyword and see a list of matching results (no filters, no sorting, no pagination).
Slice 2: A user can filter results by category.
Slice 3: A user can sort results by price or relevance.
Slice 4: Results are paginated so pages load quickly even with many matches.

Slice 1 is genuinely useful for a store with a small catalog. It is not a fake compromise; it is a real, working search feature, just a simple one.

How to pick a pattern.

You don't need to pick one pattern and stick to it. Look at the story and ask: "What's the simplest thing that would be demonstrably valuable?" Then ask which pattern helps you get there.
If the story describes a workflow with sequential steps, try by workflow step.
If the story has a clear main path plus exceptions, try happy path then edge cases or by business rule.
If the story covers multiple types of data, try by data variation.
If the story needs to work across multiple surfaces, try by interface.
If the story is just scope heavy in a single scenario, try reducing scope.

When in doubt, ask: "What is the very first thing a user could do with this feature that would feel real and useful?" That's your first slice.

Which pattern to reach for follows directly from the shape of the story, work the questions top to bottom.

Why this compounds every iteration.

The value of vertical slicing isn't just in any single sprint. It compounds because each slice does four things at once that horizontal layers cannot.

Independently shippable. A vertical slice can be deployed to production, or at least to a staging environment for a real demo, without depending on any other slice being complete. This means the team can ship value incrementally rather than holding a batch of work until everything is done.

Demoable with real feedback. When you demo a vertical slice, you're showing working software. The product owner, the stakeholder, the user isn't guessing what the finished feature will look like; they're seeing a real piece of it work. This generates feedback that is qualitatively different from reviewing a mockup. People respond differently to something they can click. They notice things they didn't know to specify. They change their minds in productive ways. You want them to change their minds on slice 1, not after slice 10.

Reversible at low cost. A slice that has been shipped but turns out to be wrong represents one sprint's worth of investment in the wrong direction. A full horizontal then integrated feature that turns out to be wrong represents all three or six or ten sprints' worth of investment. The earlier in a slice sequence you find out you're wrong, the cheaper the correction. This is empirical process control in action: you're not trusting a plan; you're testing a hypothesis against reality with each slice.

Continuous learning. As slices ship, the team learns: about the domain, about the users, about their own assumptions. They learn which parts of the system are more complex than expected (adjust the plan). They learn which parts the users care about most (reprioritize). They learn which technical decisions were wrong (correct early). This is the feedback loop that agile is built on, and vertical slicing is what makes that loop tight.

Recognizing and refusing the fake split.

This is where the skill gets hard. Fake splits are everywhere, and they are usually produced in good faith by engineers who are thinking about their work technically rather than in terms of user visible value.

The most common fake split is a task disguised as a story. "Write the database migration for the expense reports table" is a task. It has no user visible value. A user cannot do anything different because this migration exists. It is a horizontal layer with a story label on it. Accepting it as a story in your backlog reintroduces horizontal layering, sprint by sprint.

How to recognize a fake split: ask "what can a user do with this that they couldn't do before?" If the honest answer is "nothing, it's just technical groundwork," it's a fake split. It's a task or a sub task, and it belongs nested under a real story, not as a standalone backlog item.

Other forms of fake splits:
"As a developer I can deploy the new API contract", no user value, this is an infrastructure task.
"The UI component for expense report entry is built", a component without the wiring to a real backend is a horizontal slice in the UI layer.
"The backend for search is complete", a backend no UI reaches is a layer.

Tasks are necessary. Writing migrations is necessary. Building components is necessary. But they are sub steps in the production of a vertical slice, not slices themselves. They live inside a story, on the task board, not as independent backlog items.

The test is always the same: can a real user (or a product owner acting as a stand in for a real user) observe a meaningful change in behavior? If no, it's not a story.

The "thin but complete" test.

Every slice you cut should pass a simple sanity check: is this something a real user could actually use, however narrow?

"A user can search by keyword and see results", a real user with a real search need can use this. Pass.
"A user can see the search results page with placeholder text", no real user is helped by this. Fail.
"A user can check out if they have exactly one item with no discount and a working Visa card", a real (narrow) user can genuinely complete a purchase. Pass.
"The checkout form renders with all fields present", a form with no backend isn't checkout. Fail.

The slice can be narrow. It can cover a small minority of real users in real scenarios. But within that narrow scope, it must be complete, real, and working.

The relationship to estimation and flow.

Small, uniform vertical slices have benefits that extend beyond feedback quality. They become the foundation of two more sophisticated practices you'll encounter in rungs 6 and 7.

When your stories are all roughly similar in size, because you've split them down to thin slices, you gain the ability to forecast delivery by counting stories rather than summing estimates. If you consistently ship four to six slices per sprint, you can project that a feature requiring twenty four slices will take four to six sprints. This count based forecasting (the core of the NoEstimates approach at rung 6) only works if your stories are actually small and uniform. Huge stories that straddle multiple sprints break the model.

When your stories are small and independently shippable, WIP limits (rung 7) become meaningful. You can put a story in progress, finish it, and pull the next one, because each story is genuinely finishable in a day or two of focused work. Big stories that sprawl across a sprint make WIP limits impractical; you can't finish before starting if nothing is ever finished.

Splitting well is not just good discipline for feedback. It is the prerequisite for everything more sophisticated that comes later.

The workflow (copy this).

Use this sequence whenever you encounter a story that might be too big to finish in a single sprint.

Step 1: Read the story and assess size.
Ask: "Could a focused developer finish this story, including tests, review, and deployment, within a single sprint?" If the honest answer is "probably not" or "only if everything goes perfectly," the story is too big. Flag it.

Step 2: Identify the layers.
Write down the layers this feature spans: What does it need in the database? In the business logic? In the API? In the UI? In notifications or integrations? You're drawing a map of the horizontal layers so you can cut vertically across them.

Step 3: Choose a splitting pattern.
Look at the story and decide which pattern fits:
Multi step workflow? becomes split by workflow step.
Core path plus exceptions? becomes split by happy path / business rule.
Multiple data types? becomes split by data variation.
Multiple interfaces? becomes split by interface.
Just large? becomes reduce scope within the single scenario.

Step 4: Name your slices.
Write 3, 5 candidate slices, each phrased as a user story: "As a user, I can do this narrow thing, so that I get this narrow value." Each slice should span all layers (UI, logic, data) for its narrow scenario.

Step 5: Apply the "thin but complete" test to each slice.
For each slice ask: can a real user do something real with just this slice, in production? If the answer is no, it's a fake split or a task. Rewrite it or promote it to a sub task under a real slice.

Step 6: Check for independence.
Each slice should be shippable without the other slices. Slice 2 can build on what slice 1 delivered, that's fine. But slice 2 should not be blocked by slice 3 being incomplete. If they're tightly entangled, you may need to reconsider the cut.

Step 7: Name one fake split you rejected.
Write one sentence: "We considered X as a slice but rejected it because it has no user visible value / it is a horizontal layer / a user cannot use it on its own." This forces conscious awareness of the horizontal temptation and documents the reasoning for the team.

Step 8: Bring slices to refinement.
Present the slice breakdown to the team in backlog refinement. Confirm that each slice fits within a sprint. Write acceptance criteria for each slice. Sequence them: which slice is most valuable to ship first?

Produce the artifact.

Use this template. Fill it in for your story before the next refinement session.

Fill in every section. The discipline of writing "layers touched" for each slice forces you to verify that each is genuinely end to end. The discipline of naming a rejected fake split builds muscle memory for the horizontal trap.

Pitfalls.

Pitfall 1: Horizontal layering with agile labels

The tell: Backlog items that name a technical layer, "implement the reporting database schema," "build the notification service," "create all the API routes for billing." Each item might be a sprint of work, but none of them is a thing a user can use.

Fix: Rewrite every item in the backlog to pass the "thin but complete" test. If an item can't pass, demote it to a sub task under the story it serves. If there's no story it serves yet, the item shouldn't exist in the backlog at all, it's speculative infrastructure.

Pitfall 2: Fake splits, tasks in story clothing

The tell: Stories that begin with "As a developer." or "The system will." or that describe implementation steps rather than user observable outcomes. "As a developer I can call the payment API" has no user value. "The data model supports multiple currencies" is a migration, not a story.

Fix: Apply the "what can a user do?" filter ruthlessly. If the item describes what the engineering team does rather than what a user gains, it is a task. Tasks are valid and necessary, they live inside stories as sub tasks on the task board, not as independent backlog items.

Pitfall 3: Slices that are still too big

The tell: You've split the original story, but your slices are still three or four weeks of work each. The splitting exercise looks correct on paper but hasn't actually changed anything.

Fix: Apply the splitting patterns recursively. A slice that is still too big is just a smaller story, split it again. Keep splitting until each piece could realistically be finished, tested, reviewed, and deployed within a single sprint by a focused developer. There is no rule that says you must stop at the first level of splitting.

Pitfall 4: Over splitting into meaningless slivers

The tell: You've created slices so thin that each one is a single API endpoint, a single UI button, or a single database column, and none of them delivers a coherent user experience that anyone can meaningfully test or demo.

Fix: Re apply the "thin but complete" test from the other direction. The slice doesn't need to be large; it needs to be coherent. A user needs to be able to do a real thing, even if that thing is narrow. If a slice can only be validated by developers reading logs, it's too thin, it's a task, not a story.

Pitfall 5: Losing the end to end thread

The tell: You've split a story using the "by interface" or "by layer" pattern, but each slice only covers part of the stack. Slice 1 is the API without a UI. Slice 2 is the UI without integration testing. You've reintroduced horizontal layers under different names.

Fix: Every slice must run all the way through. An API only slice is only valid if the API is the user interface, i.e., if a real developer integrating against your API is your user. If the end users are human beings using a browser or app, every slice needs UI. The stack participation can be minimal, but it must be complete.

Pitfall 6: Demoing "progress" that isn't usable

The tell: In the sprint review, the team demos a partially working feature: "here's the form, it submits but nothing happens yet" or "the search returns results but they're not filtered or sorted." The stakeholder nods politely but cannot actually validate the feature.

Fix: Only demo slices that pass the thin but complete test. If a slice isn't independently usable, it wasn't ready for the sprint. Demoing incomplete work erodes stakeholder trust and defeats the purpose of the review. Better to not include a slice in the sprint goal than to include it and present a half built artifact as done.

Terms used.
Vertical slice: An end to end implementation of a narrow scenario that touches all layers of the stack (UI, logic, data) and produces something a real user can use. The fundamental unit of agile delivery.
Horizontal slice: A layer of the stack, schema, API, UI, delivered in isolation without the other layers. Not independently usable; creates inventory and defers integration risk.
Story splitting: The practice of decomposing a too large user story into smaller stories that are each independently shippable and demoable.
Splitting pattern: A named technique for decomposing a story into vertical slices. Common patterns include: by workflow step, by business rule, by happy path then edge case, by data variation, by interface.
Fake split: A story that appears to be a slice but is actually a horizontal layer or a task. Fails the "thin but complete" test because no user can do anything real with it alone.
Independently shippable: A story or slice that can be deployed to production, or demoed as working software, without depending on any other in progress story being complete.
Reversibility: The property of small incremental changes that makes them cheap to undo or correct when feedback reveals they were wrong. Vertical slices preserve reversibility; big bang integration destroys it.
Happy path: The core scenario where everything works as expected, no errors, no edge cases, no unusual inputs. Typically the first slice cut when splitting by business rule or happy path then edge cases.
Edge case: A scenario that departs from the happy path, invalid inputs, unusual data, failure modes, boundary conditions. Typically addressed in later slices after the happy path is shipped.
User story: A short description of a feature from the perspective of the user who will use it, expressing what they want to do and why. Format: "As a persona, I can action, so that value."
Acceptance criteria: Observable, testable conditions that define when a story is done. They make the story's success criteria explicit before work begins.
Backlog refinement: The ongoing process of reviewing, clarifying, splitting, and estimating backlog items to ensure the top of the backlog is ready for upcoming sprints.
Task: A unit of technical work that contributes to completing a story but has no user visible value on its own. Tasks live as sub items inside a story, not as independent backlog entries.
Epic: A large body of work that spans multiple sprints and is eventually split into multiple stories. An epic that isn't split is just a deferred big bang delivery.
Increment: A working piece of software that adds to the sum of all previously delivered increments. Each vertical slice produces an increment.
Inventory: Work that has been done but not yet integrated, deployed, or delivering value. Horizontal layers generate inventory; vertical slices minimize it.
Spike: A time boxed exploration to answer a specific technical or design question. A spike produces knowledge, not a feature, and its output is typically used to refine a story before splitting.
Big bang integration: The risk pattern where all components of a system are integrated for the first time at the end of development, concentrating all integration risk into a single late event.
Empirical process control: Managing work by observing real results (inspect) and adjusting plans based on what you learn (adapt), rather than trusting a detailed upfront plan. Vertical slicing produces the observable results that empirical control requires.
Working software: Software that actually runs, passes its tests, and can be deployed, as opposed to documentation, mockups, or partially assembled components. The primary measure of progress in agile delivery.
Feedback loop: The cycle of shipping something, observing how it performs or how users respond, and adjusting based on what you learned. Vertical slices close the feedback loop every sprint.

Going deeper.

Read:
The original INVEST criteria (Independent, Negotiable, Valuable, Estimable, Small, Testable) attributed to Bill Wake are a useful checklist for evaluating whether a story is well formed. Every vertical slice should pass all six.
Richard Lawrence and Gojko Adzic have both written extensively on story splitting patterns. Lawrence's "How to Split a User Story" document has circulated in the agile community for years and is worth finding; it includes a flow diagram for choosing patterns.
Mary Poppendieck's work on lean software development is the intellectual foundation for understanding inventory as waste, the lean lens on why horizontal layers are harmful.

Practice:
Take one backlog item from a real project you're on (or have been on recently) that felt too big or didn't ship cleanly. Apply the splitting worksheet. See how many slices you can identify, which pattern fits, and what fake split you would have been tempted to accept.
In your next refinement session, volunteer to split one story live in front of the team. Use the pattern names explicitly. The act of naming the pattern ("I think this is a workflow step split, let me show you the steps") makes the reasoning visible and teachable.
Look at your last three sprints' completed stories. For each one, ask: was this a genuine vertical slice that a user could use? Or was it a horizontal layer, a component, or a task with a story label? Count the fakes. The ratio tells you something real about the team's splitting discipline.

Bridge to Rung 6, Estimation Ceremonies: Points, Velocity, and NoEstimates:
Rung 6 takes the sliced, manageable stories you've learned to produce here and asks: how do you know how long a batch of them will take? The answer hinges on the shape of your stories. When stories are genuinely small and roughly uniform, as good vertical slicing produces, counting them becomes a viable forecasting method. When stories are large and lumpy, teams reach for story points to capture relative complexity. Rung 6 examines both approaches, teaches you to run relative sizing and read velocity as a capacity signal, and gives you the vocabulary to choose between them, or to recognize when a team is gaming whichever method they use. Everything in rung 6 is easier to understand if your stories are already well split.


Part 10. Estimation Ceremonies Points Velocity Noestimates.

Lesson 6, Estimation Ceremonies: Points, Velocity, and NoEstimates.
The number is not the point: estimation rituals exist to surface hidden disagreement about scope and complexity, the conversation the number forces is more valuable than the number itself.

Tier: Intermediate Lesson handle: A small set of stories forecast two ways, relative story points with a named reference story, and a count based throughput forecast, plus a note on which fits this work and the failure mode you're most exposed to.

Intuition.

Imagine you are helping a friend move apartments. They hand you two boxes and ask: "How long will it take to carry all forty boxes down three flights of stairs?"

You could try to answer in absolute units. You stare at the first box and think: lift, carry to stairwell, navigate three flights, set down, return, maybe ninety seconds? But you have never done this particular staircase at this particular load. Your friend is slower than you. One box is full of books; another holds a lamp and some air. Your ninety second estimate is a fiction dressed up as a number.

Now your friend asks a different question: "Is that box heavier or lighter than this one?" You answer instantly and accurately. You pick them both up, feel the difference, and say "that one's about twice as heavy." You do not need to know the absolute weight in kilograms to make that judgment confidently. Relative comparison is something humans do well. Absolute measurement of unfamiliar work is something humans do terribly.

Story points exploit the thing humans do well and sidestep the thing humans do badly. You are not asked to estimate hours, you are asked to compare this story to that story and say whether it feels bigger, smaller, or about the same. The team calibrates against a shared reference ("remember that login page story we did three weeks ago? that's a 3") and sizes everything relative to it. The resulting numbers are unitless, they are ratios, not durations.

But here is where the analogy gets sharper. Suppose you and your friend disagree: you think box A is heavier, they think box B is heavier. That disagreement is useful. It means you are perceiving something different, maybe you noticed the books, they noticed the lamp. You talk it out. You learn something. The conversation is the point, not the final agreed weight.

That is exactly what planning poker does. It forces simultaneous reveal of estimates precisely so that disagreements surface immediately, triggering "what are you including that I'm not?" That question, and the answer it produces, is where the real value lives.

The NoEstimates alternative follows the same physical intuition from a different angle: instead of ranking boxes by weight, you just make all the boxes roughly the same size before you start. Then you stop weighing altogether and just count. Forty boxes, two boxes per trip, twenty trips. No scale required.

Both approaches are legitimate. The choice between them depends on how uniform your work items are and how much the conversation per story is worth to your team.

What's Actually Happening.

Story Points: Relative Sizing Against a Reference Story.

A story point is a unitless number from a discrete scale, the Fibonacci like sequence (1, 2, 3, 5, 8, 13, 20) is common, that expresses the relative size of a work item compared to a shared reference point.

The reference story is a real, completed piece of work that the team has previously shipped and remembers well. It anchors the scale. "The login page story, including all the validation and error states we ended up doing, is a 3. Use that as your calibration." Every new story gets sized relative to that anchor: roughly the same complexity (3), clearly simpler (1 or 2), clearly larger (5 or 8), much larger (13 or 20, and probably needs splitting).

The sizing captures a blend of effort, complexity, and uncertainty together, teams vary on exactly what blend, but the key property is that the number is relative, not absolute. It does not mean "three hours" or "three days." It means "about as hard as that login story, whatever that turned out to cost."

Why Fibonacci like gaps? The increasing gaps between values (1, 2, 3, 5, 8, 13.) encode honest uncertainty. You can confidently distinguish a 3 from a 5. But trying to decide between a 13 and a 15 implies a precision that does not exist for complex work. The scale forces you to round to the nearest meaningful distinction. If a story feels like a 13 but maybe a 20, you should probably split it.

Planning Poker: Simultaneous Reveal as a Forcing Function.

Planning poker is the ceremony that operationalizes relative sizing. Each team member holds cards (or uses a digital equivalent) and simultaneously reveals their estimate when the facilitator calls it.

The simultaneous reveal is not theater. It is an anti anchoring mechanism. If estimates are called out one by one, the first number said aloud anchors the rest of the room. The second person adjusts toward what they heard. By the third person, you have a converged opinion that reflects the first speaker's confidence more than the team's actual range of views. Simultaneous reveal prevents this. Everyone commits before they see what others think.

When everyone shows the same number, you're done, move on. When there is spread, especially when a 2 and an 8 appear at the same time, you stop and ask both parties to explain their reasoning. This is the moment. The 2 voter might be imagining the happy path only. The 8 voter might be accounting for a third party API integration and a migration script that the 2 voter forgot was in scope. That conversation updates everyone's mental model of the story. You re vote. The number that emerges is less important than the shared understanding that now exists.

The spread is the deliverable, the re vote number matters less than the scope gap the disagreement exposed.

The Real Purpose: Surfacing Hidden Scope.

This is worth stating as plainly as possible because it is the thing most teams never hear: the disagreement in estimates is the product of the estimation ceremony, not a problem to resolve quickly.

When two team members give different estimates for the same story, they are not both looking at the same thing and computing differently. They are looking at different things. One has mentally included the error handling, the retry logic, the migration, the integration test coverage. The other has imagined the core happy path. The estimate gap is a visible symptom of a hidden scope assumption gap.

If you rush to consensus without surfacing why the gap exists, you ship into the sprint with a story that half the team thinks is small and half the team thinks is large, which means the team does not actually have a shared understanding of what done means. That ambiguity surfaces later, at the worst possible time: during implementation, when someone realizes the full scope of the story and it is too late to split it cleanly.

The forced conversation, "you said 8, I said 2, what are you seeing that I'm not?", is doing the same work that Rung 4's Definition of Done does: making implicit expectations explicit before work starts.

Velocity: A Capacity Signal, Not a Score.

Velocity is the average number of story points a team completes per iteration, calculated over recent history. It is used for one specific, legitimate purpose: deciding how much work to pull into the next sprint during planning.

If your team has completed roughly 30, 28, 32, and 27 points over the last four sprints, you have a velocity band of roughly 27, 32. In the next sprint planning session, you pull work from the top of the backlog until you reach about 28, 30 points. You do not commit to more than your throughput history suggests you can complete. This is the right use of velocity.

Notice what velocity is NOT doing in this framing:
It is not telling you whether the team is working hard enough.
It is not comparable across teams (each team's point scale is calibrated independently, your 5 is not the same as another team's 5).
It is not a goal to be maximized.
It is not a metric that should be reported to management as an output measure.

Velocity is a team internal planning tool. The moment it escapes that context and becomes an external accountability measure, its value collapses, and worse, active harm begins.

The Failure Modes.

These are not edge cases. They are the default trajectory if you deploy story points without actively guarding against them.

Failure mode 1, Points as hours. The team (or management) starts treating 1 point as "roughly a day" or "roughly two hours." Once this translation exists, all the problems of hour based estimation return, plus the additional distortion of the point layer on top. Points were chosen to avoid the anchoring and false precision of hours; collapsing them back into hours destroys the benefit.

Failure mode 2, Velocity as a performance target. A manager, wanting to understand team productivity, looks at velocity as a throughput metric. They ask: "why did your velocity drop from 32 to 24 this sprint?" or "can you commit to hitting 35 next sprint?" Once the team knows velocity is being watched as a performance measure, they begin optimizing for it instead of for delivering value. They size stories higher than they should. They close out tickets before they're done done. They avoid taking on stories that feel risky or complex. This is Goodhart's Law in action: when a measure becomes a target, it ceases to be a good measure.

Failure mode 3, Cross team point comparison. "Team A delivers 40 points a sprint, Team B delivers 25, Team B is underperforming." This is meaningless at best and actively corrosive at worst. Each team calibrates their scale independently against their own reference stories. A 5 at Team A might be what Team B calls an 8. There is no shared unit. Comparing velocities across teams is like comparing temperatures in Celsius and Fahrenheit without knowing which scale each thermometer uses.

Failure mode 4, Inflation under pressure. When velocity becomes a target, teams inflate story sizes over time to maintain or improve the number. A story that would have been a 3 becomes a 5. The team's "velocity" climbs while their actual throughput stays flat or declines. The number becomes noise. This inflation is often gradual and unconscious, individual team members rationalize each upsize on its own merits, which makes it hard to detect until the disconnect between points and reality is severe.

Failure mode 5, Estimating instead of splitting. Sometimes a story is estimated as a 13 or 20 not because it is genuinely complex as a unit, but because it contains several separable pieces that have not been teased apart. The right response to a large estimate is often not to accept the story at that size but to ask whether it can be split. Estimation should trigger splitting, not just sizing. Teams that skip rung 5 (story splitting) show up here: they are trying to forecast work that would forecast better if it were first carved into thin slices.

The NoEstimates Alternative.

NoEstimates is a label for an approach that rejects per story estimation in favor of throughput based forecasting. The argument is roughly: if your stories are small and roughly uniform in size (enabled by good splitting, as in Rung 5), you do not need to estimate individual stories at all. You just need to know how many stories the team finishes per week and how many are left in the backlog.

The forecast becomes: "We have 30 stories in the backlog. We have been completing about 6 stories per week over the last five weeks. At that rate, we expect to be done in roughly 5 weeks, give or take based on historical variance."

This is a throughput forecast. It requires no estimation ceremony, no planning poker, no reference stories, no Fibonacci cards. It does require two things: stories that are genuinely small and roughly similar in size (so that counting them is meaningful), and a backlog that is visible and reasonably stable.

The NoEstimates name is slightly misleading, you are still making a forecast, which is a form of estimation. What you are eliminating is the per story relative sizing ritual. The forecast is made from historical counting data rather than from individual story size judgments.

When does this work well? When:
Your splitting discipline is strong enough that stories are reliably similar in size.
The work is fairly well understood (not exploration heavy).
The team needs to give stakeholders a credible delivery date without the overhead of story point ceremonies.
The team has enough history to compute a stable throughput rate.

When does it work less well?
When work varies significantly in size and complexity (a story that takes a week sitting next to one that takes two hours makes counting misleading).
When the conversation planning poker forces is genuinely valuable, when the team regularly uncovers hidden scope in estimation that they would miss otherwise.
When you are early in a product and do not yet have throughput history to draw on.

Choosing Between the Two Approaches.

This is a spectrum, not a binary. Some teams use a hybrid: lightweight sizing (just "small / medium / large" buckets rather than points) to flag stories that need splitting, then count throughput for forecasting.

Use point based sizing when:
Your stories vary significantly in size and the forced conversation is frequently productive.
You are in an early, uncertain domain where hidden scope is common and surfacing it has high value.
The team genuinely uses the conversation to align on scope, not just to produce a number quickly.

Use count based throughput forecasting when:
Your splitting discipline produces genuinely small, roughly uniform stories.
You need a credible forecast with minimal ceremony overhead.
The team has at least four to six weeks of throughput history.
You have detected that your point based process has drifted into any of the failure modes described above.

Both approaches share one posture: the output of the forecast is a capacity signal and a probabilistic range, not a commitment. We expect to complete this scope in roughly five to seven weeks at current throughput. Not: we commit to delivering this scope in exactly five weeks. The forecast serves planning; it does not replace judgment or create binding contracts.

Approach follows story uniformity and history, not preference, the decision is mechanical once those two facts are known.

The Bridge to Flow.

Throughput forecasting, which lives at the heart of NoEstimates, is a gateway concept to flow metrics, the subject of Rung 7. When you start thinking about how many items the team completes per week, you are naturally led to ask: what determines that number? Why does it vary? Are there weeks when throughput drops sharply? What causes that?

Those questions point to flow, to the mechanics of how work moves through the system, where it gets stuck, and what constrains the rate. Work in progress limits, lead time, cycle time, bottleneck identification: all of these are tools for understanding and improving throughput. If you internalize counting based forecasting at this rung, you arrive at Rung 7 with the right mental frame already in place.

The Workflow (Copy This).

Follow this sequence when your team needs to forecast a set of stories:
Pick a reference story. Identify one completed story the whole team remembers well, something of medium complexity that most team members touched or reviewed. Name it explicitly. Write it on a shared card or doc: "Reference: story name = 3 points." If you cannot find a good reference, complete a small story first before sizing others.
Decide: point based or count based. Ask two questions:
Are these stories roughly uniform in size (post splitting), or do they vary a lot?
Have we detected any of the failure modes (inflation, velocity as target, cross team comparison) in our current process?
If stories vary significantly and the team has not yet slipped into failure modes: go point based. If stories are small and uniform, or if failure modes are present: go count based.
If point based, run planning poker. For each story: read the story aloud, allow a brief clarifying question period (cap it), simultaneous reveal, surface and discuss any spread of two sizes or more, re vote if needed, record the final estimate. Do not skip the discussion when there is spread, that is where the value is.
If count based, compute throughput. Pull the last four to six weeks of completed story counts. Compute the average and note the range (low week, high week). State the forecast: " backlog count stories remaining, average throughput per week, roughly weeks at current rate, could be as few as low or as many as high weeks based on our range."
Load the sprint from the top of the backlog. If point based: pull stories until you reach your velocity band. If count based: pull a week's worth of items (your average throughput) into the next iteration. Do not overload based on optimism.
Guard the forecast. Before finishing, name the failure mode you are most exposed to given this team and context. Write it down. Revisit it at the retrospective.
Produce the artifact (see next section).

Produce the Artifact.

The artifact for this lesson is a two way forecast document, point based and count based, for a small set of stories, plus a choice note and failure mode flag. Here is a template:

Fill this in for a real backlog segment. The two forecasts do not need to agree, they often will not, especially if your stories vary in size. The gap between them tells you something about your splitting discipline.

Pitfalls.

Pitfall 1: Points as hours
The tell: someone says "a 3 is about a day, right?" or the team multiplies points by a constant to produce a delivery date. Story sizes start correlating suspiciously with person days.
Fix: explicitly re anchor to the reference story at every planning session. "A 3 means 'about as hard as the login page story,' not 'about a day.'" When you hear time language, redirect to relative language. If the team genuinely cannot stop thinking in hours, consider switching to count based forecasting entirely, the points layer is not helping.

Pitfall 2: Velocity weaponized as a performance target
The tell: management asks why velocity dropped, or sets a sprint velocity goal, or uses velocity to compare team performance. Team members start inflating estimates preemptively.
Fix: keep velocity inside the team. It lives in sprint planning and nowhere else. If asked to report on team productivity externally, reframe toward outcomes delivered (features shipped, bugs resolved) or toward flow metrics (lead time). If the pressure persists, name the Goodhart dynamic explicitly: "If we optimize for the number, the number stops measuring what you care about."

Pitfall 3: Cross team point comparison
The tell: a chart comparing Team A's velocity (40) to Team B's velocity (25) appears in a leadership deck. Teams start "benchmarking" against each other.
Fix: explain, patiently, that point scales are not shared units. Two teams sizing independently against their own reference stories are using different yardsticks. If leadership needs a shared productivity proxy, redirect to absolute outcomes: number of features shipped, cycle time, customer metrics. Points cannot serve this purpose, they were never designed to.

Pitfall 4: Estimation inflation under pressure
The tell: your team's velocity climbs over months while your actual delivery rate feels flat. Stories that used to be 3s are routinely becoming 5s without obvious justification. The team cannot name a reference story anchor confidently.
Fix: re calibrate the reference story periodically (every few months at minimum). Run a sizing exercise where the team re estimates five or ten recent completed stories and checks whether the numbers have drifted upward relative to how hard those stories actually were. If drift is detected, hold a calibration session and reset the anchor.

Pitfall 5: Estimating instead of splitting
The tell: stories regularly come out at 13 or 20, and the team accepts them at that size rather than asking whether they can be split. The backlog has a cluster of very large items that sit un started because they feel overwhelming.
Fix: treat any estimate of 8 or above as a splitting trigger, not a final answer. Ask: "What is the thinnest slice of this that would deliver demonstrable value?" Apply the vertical slice patterns from Rung 5. A story you can split into three 3 point stories will forecast more reliably and will move through the sprint more visibly than a single 13 point story that appears stuck at 90% done for a week.

Pitfall 6: Treating the forecast as a commitment
The tell: a sprint forecast becomes a delivery deadline. Stakeholders plan other work around the specific date the forecast produced. The team feels pressure to hit the number regardless of what they learn during the sprint.
Fix: communicate every forecast as a range with a stated basis. "Based on our current throughput of six stories per week and twenty four stories remaining, we expect to complete this in roughly four weeks, but that could shift as we learn more." Frame forecasts as inputs to planning, not outputs to hold the team accountable to. A forecast that changes when reality changes is working correctly, not failing.

Terms Used.
Story point: A unitless number from a relative sizing scale (typically Fibonacci like) representing the size of a work item relative to a reference story, blending effort, complexity, and uncertainty. Does not mean hours or days.
Relative sizing: Estimating work by comparison to other work rather than in absolute units. "This story is about twice as complex as that one" rather than "this story will take ten hours."
Reference story: A completed, well remembered story the team uses as the anchor for their point scale. Everything else is sized relative to it.
Planning poker: A simultaneous reveal estimation ceremony where each team member shows their size estimate at the same moment, preventing anchoring on the first voice and surfacing disagreement for productive discussion.
Anchoring: The cognitive bias where the first number heard in a discussion disproportionately influences subsequent estimates. Planning poker's simultaneous reveal is designed to prevent it.
Velocity: The average number of story points a team completes per iteration, used as a capacity signal for sprint planning. Not a productivity score and not comparable across teams.
NoEstimates: An approach that replaces per story relative sizing with throughput based forecasting, slice work small and roughly uniform, then forecast by counting how many items the team completes per week.
Throughput forecasting: Predicting delivery timelines by dividing remaining work items by the historical rate at which the team completes items per unit time. Requires no per story size estimation.
Estimation inflation: The gradual upward drift of story sizes over time, usually caused by velocity being used as a performance target. The measure appears to improve while actual delivery rate stays flat or declines.
Story point inflation: Synonym for estimation inflation; the specific pattern where individual story estimates creep higher across sprints as team members subconsciously optimize for a higher velocity number.
Goodhart's Law: The principle that when a measure becomes a target, it ceases to be a good measure. Highly relevant to velocity: the moment teams are held accountable to velocity as a number, they optimize for the number rather than for delivery.
Capacity: The amount of work a team can realistically complete in a given period, based on their history. Velocity and throughput are proxies for capacity.
Estimation: In agile contexts, the activity of gauging the relative size or complexity of work items. Distinct from a commitment, an estimate is a probabilistic judgment, not a promise.
Spike: A time boxed research or exploration task used when a story is too uncertain to estimate meaningfully. The output is knowledge, not software. Sizing a spike differently from a feature story is appropriate.
Independently shippable: A property of a well split story: it can be completed and demonstrated without depending on other in flight stories. Relevant here because independently shippable stories are easier to count as units in throughput forecasting.
Flow: The movement of work items through the delivery system from start to done. Throughput (items completed per unit time) is a key flow metric and the conceptual bridge from this lesson to Rung 7.
Work in progress (WIP): The number of work items that have been started but not yet completed at any point in time. High WIP constrains flow and throughput, the subject of Rung 7.
Probabilistic forecasting: Expressing a forecast as a range with stated confidence rather than as a single date. "We expect to finish in four to seven weeks" is a probabilistic forecast. It is more honest and more useful than a point estimate.

Going Deeper.

Read:
Ron Jeffries' writing on the original intent of story points (available on ronjeffries.com) gives the design reasoning from someone who was in the room when they were invented, and explains why he now questions whether they were a good idea.
Vasco Duarte's work on NoEstimates lays out the counting based alternative in full, including the conditions that make it work and the conditions that don't.
Mike Cohn's writing on planning poker and relative estimation is the canonical practitioner reference for the point based approach.

Practice:
Take a real backlog of five to eight stories and run both forecasts in this lesson's template. Do not just do the point based one, force yourself through the count based version too, even if you have to estimate throughput based on gut feel. The exercise of running both will make the tradeoff concrete in a way that reading cannot.
At your next planning poker session, deliberately pause when you see spread and make the discussion last longer than feels comfortable. Track whether the conversation surfaces a genuine scope gap. After a few sessions, you will have direct evidence of whether the conversation is producing value for your team.
Watch for any of the six pitfalls appearing in your current process. Name them aloud. The act of naming them makes them discussable.

Bridge to Rung 7, Flow, WIP Limits, and Kanban Thinking:
Throughput forecasting introduces a question this lesson does not answer: what determines the rate? Why does throughput vary week to week? Why do some sprints finish with a clean done column while others have five stories "90% done" on Friday afternoon? The answer lives in flow, in WIP limits, in bottlenecks, in the mechanics of how work moves rather than how it is sized. Rung 7 picks up exactly there. If you have internalized count based forecasting, you arrive at Rung 7 already asking the right questions: not "how do we estimate better?" but "how do we finish more reliably?" That is the flow mindset, and it is where real delivery leverage lives.


Part 11. Flow Wip Limits Kanban Thinking.

Flow, WIP Limits, and Kanban Thinking.
The highway insight: adding more cars past a critical density doesn't move more people, it creates a jam; the fix isn't a bigger road, it's fewer cars on ramp at once.

Tier: Advanced Lesson handle: A real (or realistic) team board with WIP limits set per stage and rationale, plus a written diagnosis of two flow problems visible on that board and what each WIP limit does about them.

Intuition.

Picture a six lane highway at 6 a.m. on a Tuesday. Cars flow smoothly at seventy miles an hour. Each driver gets full use of their lane. Nobody is braking. The system moves a lot of people in a short time even though the road is not packed.

Now picture the same highway at 5 p.m. on a Friday before a long weekend. The lanes are full. Nobody is moving. The vehicles have not disappeared, they are all still there, but the total number of people arriving at destinations per hour has collapsed. The highway looks maximally utilized. It is producing almost nothing.

The counterintuitive fix is not to add more lanes. More lanes fill up too, and merging traffic makes things worse. The fix is to meter the on ramp, to limit how many cars enter per minute so that density never crosses the threshold where flow breaks down. The highway moves more people per hour at seventy percent full than at a hundred percent full. This feels wrong until you see it work.

Software teams hit the same physics. A team of eight with thirty items in progress is the Friday highway. Every engineer is "busy." Nobody is finishing anything. The standup is a list of in progress items that have not moved in three days. The sprint review has nothing to demo. The deployment queue is full of things that are ninety percent done and have been ninety percent done for two weeks.

Work in progress limits, WIP limits, are the on ramp meter. They say: before you start something new, you must finish something already in flight. That constraint feels like a slowdown. It is actually the thing that makes the whole system move faster, for the same reason the on ramp meter moves more people per hour than an open merge at full saturation. This lesson is about why, and about reading a board well enough to see the jam before it buries the team.

What's actually happening.

Delivery as flow, not as batches.

A sprint is a batch: the team selects a set of items, commits to delivering them by a fixed date, and the clock runs. The sprint model is useful, it creates a rhythm, a forcing function to demo, a natural moment to inspect and adapt. But the sprint model can obscure whether work is actually flowing. A sprint can be "on track" while seven items are stuck at review, two engineers are blocked waiting for feedback, and one story has been in development for nine days straight. The burndown might look fine until the last three days.

Kanban thinking, and more broadly, flow thinking, shifts the lens. Instead of asking "how much did we commit and how much did we burn," it asks: "is work moving through the system continuously, and how fast?" The unit of health is not the sprint, it is the work item. Is this item moving? How long has it been sitting in this column? What is blocking it?

Work flows through stages. The exact stage names vary by team, but a typical board for a software team might have: Backlog becomes Ready becomes In Development becomes In Review becomes In Test becomes Done. Each column represents a state a work item can be in. The question flow thinking asks is not "is the team busy" but "is work moving left to right, and where is it stalling.

Flow thinking asks whether work is moving left to right through these stages, not whether people look busy.

This is a genuinely different question. A team can be maximally busy, every engineer with a full plate, while work is not moving. The engineers are busy because they are each juggling four items, not because they are finishing items. Busyness is a property of individuals. Flow is a property of the system.

WIP limits defined.

A WIP limit is a cap on the number of items allowed in a given column at the same time. If the "In Development" column has a WIP limit of four, the fifth item cannot be pulled into development until one of the four moves to review. That is the whole mechanical definition. It is simple to state and surprisingly hard for teams to follow in practice, because the natural instinct when you are blocked on item A is to start item B rather than to sit with the discomfort of being blocked.

WIP limits work per column, and the right number for each column is something a team has to discover. A common starting heuristic is to set the limit at roughly the number of people who work that stage, sometimes plus one as a buffer. A team with three developers might start with a WIP limit of four on "In Development." But the actual useful number comes from watching the board over a few weeks and noticing where things pile up.

Why WIP limits work: three compounding mechanisms.

First: they make bottlenecks visible.

Without WIP limits, work piles up everywhere, so everywhere looks broken. With WIP limits, work piles up at the constraint. When the "In Review" column is constantly at its limit while "In Development" is empty and reviewers are overloaded, the board is showing you that review capacity is the bottleneck, the stage that is processing work more slowly than the stage feeding it. That diagnosis is valuable. Without flow thinking, the team might respond to "we're slow" by asking engineers to start more things in parallel, which makes the bottleneck worse. With flow thinking, they look at the filled column and ask: what does the review stage need, more reviewers, smaller reviews, a different review process?

The filled column is not the problem. The filled column is the board showing you where the constraint lives. Don Reinertsen, who wrote extensively on product development flow, uses the term "constraint" in exactly this sense: the stage that limits the throughput of the whole system. You cannot move more work through the system than the constraint allows, regardless of how fast every other stage runs. Making non constraint stages faster just means work piles up faster at the constraint. The only thing that raises throughput is improving the constraint itself.

Second: they kill context switching.

Context switching has a real cognitive cost. When a developer is pulled off a task mid flow to pick up something urgent, they pay a cost to re establish mental context when they return. Research on this is consistent enough directionally to trust the qualitative finding even without precise numbers: the cost is real, it is not trivial, and it compounds when a person is juggling multiple half done things simultaneously.

WIP limits attack this by making it structurally harder to start new work. If the "In Development" column is at its limit, the engineer who would normally pick up a new card is instead asked to help clear the existing work, review something, test something, pair on something stuck. This keeps individuals more focused and keeps the team moving in the same direction rather than everyone pulling their own thread.

Third: they dissolve the 90% done pile.

This is perhaps the most insidious problem in software delivery, and the one that WIP limits address most directly. A work item that is ninety percent done is delivering zero value to users. It cannot be deployed. It cannot be tested in production. It cannot be demoed to a real customer. All the effort invested in it is locked up, unrealized, until the last ten percent finishes.

Teams without WIP limits accumulate these items naturally. An engineer finishes the hard part of a story, files a pull request, and then, because they need to stay busy and there is no structural reason not to, picks up the next story. Now they have two stories in progress. The first one is in review, slowly, while the second one is starting. Then something else comes in. The sprint ends with four stories at ninety percent and two delivered. All the effort invested in those four stories is invisible to the user.

WIP limits create pressure to finish before starting. The engineer who just filed a pull request, instead of immediately picking up the next card, is nudged by the limit to help unblock things that are stuck. Maybe they review someone else's PR. Maybe they help test something in staging. The goal is to clear the column, not to start new work. This is the "stop starting, start finishing" slogan that appears frequently in Kanban writing, and it is not a slogan, it is the mechanical consequence of enforcing a WIP limit.

Kanban: pull based continuous flow.

The word "Kanban" comes from Toyota's manufacturing system, it originally referred to a signal card that authorized upstream production to create more of something only when downstream had consumed what was already made. The idea is a pull system: work is pulled into a stage only when that stage has capacity, rather than pushed in because it is ready.

In software, a pull based board means that an engineer picks up the next card from "Ready" only when they have finished what they were working on and development capacity exists. Nobody assigns them work. Nobody pushes a card onto their plate. They pull from the ready queue when they have room. This is the Kanban mental model.

Compare that to Scrum's sprint planning: the team selects a batch of stories, commits to them as a set, and works through that batch over a fixed timebox. Both approaches can use a board. Both can have WIP limits. They are not mutually exclusive, many teams run sprints for planning rhythm while applying WIP limits inside the sprint to keep flow healthy. But the underlying philosophy differs: sprints commit to a batch and measure burn, while continuous Kanban flow measures throughput and lead time without batch commitments.

The choice between them is not ideological. Sprint batches are useful when the team needs the ceremony structure to stay coordinated and when the work is reasonably predictable. Continuous flow is more appropriate when the work is interrupt driven, unpredictable in size, or when the overhead of sprint ceremonies is not worth it for the team's context. More on this below.

Reading a board for flow problems.

A board with WIP limits will show you problems if you know what to look for. There are three patterns worth recognizing.

Three board symptoms point to three different fixes, none of them is "raise the WIP limit."

The filling column. If a column is consistently at or above its WIP limit while the column to its left is waiting to push work in, that column is a bottleneck. The column is filling because it cannot process work as fast as it receives it. The response is not to raise the WIP limit, that just allows more items to pile up at the same constraint. The response is to ask what is making that stage slow and address the underlying cause: not enough reviewers, reviews too large, unclear review criteria, a single person who is the only one able to approve.

Aging items. An item that has been sitting in the same column for multiple days, or multiple sprints, in the extreme, is either blocked, forgotten, or has grown so large that nobody knows how to make progress. Most boards can show item age through color coding or a visible date. An old item sitting in "In Development" might mean the developer hit a problem they haven't surfaced. An old item in "In Review" might mean the review has been deprioritized. Either way, age is a signal. The right response is to surface the item explicitly: what is this, why is it stuck, do we need to swarm on it or cut it loose?

Silent blocked work. This is the most dangerous pattern. An item is blocked, it cannot progress because it is waiting for a decision, an API, a dependency, an approval, but there is no visible flag on the board indicating this. The item looks like it is in progress. It is not in progress. It is sitting there consuming a WIP slot, making the column appear full, while delivering nothing and hiding the fact that capacity is locked up on something immovable.

Silent blocked work is dangerous because it is invisible. The team does not discuss it in standups because the card says "In Development" and the developer does not want to admit they are stuck. The column fills up and others cannot pull new work in. The underlying blocker festers unaddressed. The fix is to make blocking a first class event: a visible flag on the card, a standup mention, an explicit convention that blocked items do not consume WIP limit, they get flagged and someone is immediately assigned to resolve the block.

When continuous flow beats sprints.

The sprint model assumes a certain shape of work: stories that are sized reasonably, a team that can commit to a batch at the start of a cycle, and a delivery cadence that maps naturally to two week windows. Many teams have this shape. Many do not.

Support teams, operations teams, incident response teams, and platform teams with a heavy inbound request load often face work that is entirely interrupt driven. The work arrives unpredictably, varies enormously in size, and frequently needs to be addressed within hours rather than two weeks. Trying to run sprints on this kind of work creates a recurring conflict: the team commits to a sprint goal, then three production incidents and eight urgent requests arrive during the sprint, and the sprint review is a series of explanations for why the committed work was not done. The sprint ceremony is generating overhead and friction without providing the planning and coordination benefits it is supposed to provide.

For genuinely interrupt driven work, a continuous flow model with clear WIP limits, a well ordered incoming queue, and explicit escalation rules works better. There are no sprint commitments to break. Work arrives, gets triaged into the queue in priority order, gets pulled as capacity opens, and gets measured by how long it takes to flow from arrival to resolution. Lead time and cycle time are the measures that matter, not sprint velocity.

This does not mean sprints are bad or that every team should abandon them. Sprints are excellent for product development teams building features, especially when coordination across multiple engineers on a coherent sprint goal is valuable. The point is that the ceremony structure should match the shape of the work, not be applied uniformly because it is the default.

The measurement shift: lead time and cycle time.

Utilization, how busy everyone looks, is the wrong measure. A team can run at a hundred percent utilization and deliver very little, because the work items are all in flight simultaneously, none finishing, all held up at bottlenecks. The highway at a hundred percent density is the illustration.

The measures that matter for flow are:

Lead time: the elapsed time from when a work item is requested (enters the backlog or queue) to when it is delivered (in production, in users' hands). This is the customer felt measure. When a user requests a feature and asks when it will be ready, lead time is what they care about.

Cycle time: the elapsed time from when a team actively starts working on an item (pulls it into development) to when it is delivered. Cycle time excludes the waiting time in the backlog. It is the team's execution measure, how fast they move work through the system once they engage with it.

Both matter, and they tell different stories. A long lead time with a short cycle time means work sits in the backlog for a long time before being started, a capacity or prioritization problem. A short lead time with a long cycle time means items are being started quickly but finishing slowly, a flow or bottleneck problem. Seeing both together gives the full picture.

These are the measures that connect directly to the board. If you measure cycle time for completed items over a few weeks and plot them, you get a distribution: some items finished in two days, some in twelve. The spread tells you about predictability. A wide spread means your process is noisy, some things fly through, some get stuck, and you cannot easily tell which will be which when you start. A tight distribution means the process is more predictable. Narrowing cycle time variance is a genuine process improvement goal.

The workflow (copy this).
Map your actual stages. List every meaningful state a work item passes through from "someone wants this" to "users have this." Do not invent idealized stages, use what actually happens. Common stages: Backlog, Ready for Development, In Development, In Review, In Test/QA, Ready to Deploy, Done. If your team has an "In Staging" or "Waiting for PM Sign off" step that items actually sit in, put it on the board.
Set a WIP limit for each active stage. Skip the Backlog (it can be large) and Done (items leave there, not pile up). For each active stage, pick a starting limit. A rough heuristic: number of people who work that stage, plus one. Write the limit visibly on the column header. Treat this as a hypothesis to be adjusted, you will calibrate it over time.
Enforce the pull discipline. When a stage is at its WIP limit, the team does not push new work into it. Instead, they swarm: people upstream help clear the bottleneck by reviewing, testing, pairing, whatever moves items out of the full column. This feels unnatural at first and must be made an explicit team agreement.
Make blocked work visible immediately. Define a "blocked" flag (a physical sticker, a label, a card color) and establish that any item blocked must be flagged within one day. Blocked items are discussed at standup. The team assigns someone to resolve the blocker, not just to note it.
Read the board at standup with flow eyes. Instead of asking "what did you do yesterday, what will you do today," ask: what is the oldest item on the board and why is it still there? Which column is closest to its WIP limit? Are there any blocked flags that have been there more than a day?
Measure cycle time for completed items. Every time an item moves to Done, record when it was started and when it finished. After two to three weeks you have a distribution. Note the median and the spread. If an item is taking more than twice the median to get through, flag it as aging.
Adjust WIP limits based on what you observe. If a column never fills, the limit is too high, lower it. If clearing a column requires heroics every time, the limit may be realistic but the upstream process is broken, investigate why so much arrives at once. The limits are not set and forget; they are tuning parameters for the system.
Review the board at a cadence. Whether you run sprints or pure continuous flow, hold a regular retrospective on the board itself. Which bottleneck was most painful this cycle? Did the WIP limits help? What one change would make the most difference to cycle time?

Produce the artifact.

The artifact for this lesson is a board with WIP limits and a written diagnosis. Here is the template:

Adapt the column names, numbers, and diagnosis to your actual team. The important things are: the WIP limit for each active stage is visible and has a written rationale, and the diagnosis names observable facts on the board, a root cause hypothesis, and what the limit is doing about each problem, not just that a problem exists.

Pitfalls.

Pitfall 1: No WIP limits at all, "everything is in progress"
The tell: standups consist of engineers each listing three or four items they are working on. The review or demo has very few completed items despite a busy sprint. The board is full of cards spread across all columns.
Fix: Do not try to set perfect WIP limits on day one. Pick a number for each active stage, even a generous one like six or eight, and enforce it strictly. The discipline of enforcing any limit, even a loose one, builds the habit and surfaces the first bottlenecks. Tighten gradually as the team gets comfortable with the pull discipline.

Pitfall 2: WIP limits set so high they never bind
The tell: the team has WIP limits on the board but nobody ever reaches them. Items flow in and out without the limit ever creating pressure to finish something before starting something new. The board is decoration.
Fix: Audit the actual average items in each column over the last two weeks. If your average is four and your limit is ten, the limit is not doing anything. Lower it to five or six, just above the current average, and watch what happens. The goal is for the limit to occasionally bind and create the "finish before starting" pressure. If it never binds, it is not a limit.

Pitfall 3: Measuring busyness instead of flow
The tell: the team reports progress in terms of how much work was started or how many story points are in progress. Managers ask for "utilization" metrics. Nobody tracks how long items take from start to done.
Fix: Add cycle time tracking to Done items immediately. Even a simple spreadsheet works: started date, done date, elapsed days. After three weeks you have data. Use it in retrospectives. Ask: what was the median cycle time last sprint? What was the slowest item and why? Redirect conversations from "is everyone busy" to "is work flowing."

Pitfall 4: Silent blocked work with no flagging convention
The tell: items sit in a column for days with no blocked indicator. Standups do not surface blockers because nobody asks specifically about aging items. At the end of the sprint, the team discovers that three stories were blocked for most of the sprint.
Fix: Establish a clear blocked convention: a visual indicator on the card, an explicit norm that blocked must be flagged within 24 hours, and a standup habit of asking about the oldest item in each column. Make blocking a first class event, not a private developer problem.

Pitfall 5: Cargo culting Kanban with no actual pull discipline or limits
The tell: the team uses a Kanban board and says they "do Kanban" but engineers still have work assigned to them by managers, WIP limits are not enforced, and "pulling" means "being assigned." The board is a visualization tool, not a flow system.
Fix: Flow thinking requires actual pull, engineers choose what to pull from the ready queue based on capacity, and actual limits, the column cap is enforced, not advisory. If management is assigning work outside the system, the board cannot reflect reality and flow data is meaningless. The structural change is necessary, not just the tooling.

Pitfall 6: Using sprints for genuinely interrupt driven work
The tell: the team commits to a sprint goal at the start of every two weeks, and every sprint ends with a lengthy explanation of why the committed work wasn't done because of production incidents, urgent requests, and emergent priorities. The team feels like they are always failing even though they are doing real and important work.
Fix: Acknowledge that the work's shape does not fit the sprint model. Move to a continuous flow approach with a well ordered queue, explicit SLA tiers for different urgency levels, and WIP limits instead of sprint commitments. Measure lead time instead of sprint completion rate. This is not admitting defeat, it is matching the process to the reality of the work.

Terms used.
Flow: the continuous movement of work items through stages from request to delivery, measured by whether items are moving and how fast, rather than by how busy individuals are.
Work in progress (WIP): all the work that has been started but not yet finished. High WIP means many half done items, which ties up capacity and increases cycle time.
WIP limit: a cap on the maximum number of items allowed in a given board column (or stage) at the same time. When the limit is reached, no new work can be pulled into that stage until an existing item exits.
Pull system: a flow discipline in which work is pulled into a stage only when that stage has capacity, rather than pushed in because upstream work is ready. Prevents overloading stages.
Bottleneck: the stage in a system whose processing rate is the slowest, limiting the throughput of the entire system. In flow thinking, the filled column under WIP limits reveals the bottleneck.
Context switching: the cognitive and time cost of moving between multiple active tasks. Each switch requires reloading mental context and incurs overhead; frequent switching reduces effective throughput.
90% done pile: the accumulation of work items that are largely complete but not finished, not deployed, and not delivering value. Large invested effort producing zero user value until the last piece arrives.
Board (task board): a visual representation of work items arranged by their current state, typically as columns. Used to make work visible and to expose flow problems.
Work item aging: how long a specific work item has been in its current column. Items with high age are likely blocked, stuck, or have grown unexpectedly, a signal for intervention.
Lead time: the elapsed time from when a work item is requested or enters the queue to when it is delivered to users. The customer felt measure of responsiveness.
Cycle time: the elapsed time from when a team actively starts a work item to when it is delivered. The team's internal execution measure, excluding queue wait time.
Flow efficiency: the ratio of active work time to total lead time. If an item takes ten days from request to delivery but only two days of those involved anyone actually working on it, flow efficiency is twenty percent. High wait time means low flow efficiency.
Continuous flow: a delivery model in which work moves through the system item by item as capacity opens, without batch commitments or fixed sprint cycles. Measured by lead time and cycle time.
Kanban: an approach to managing and improving work systems that emphasizes visualizing work, limiting WIP, and managing flow. Originates from Toyota's manufacturing pull system. The software usage is an adaptation of those principles.
Scrum: a framework for iterative product development using fixed length sprints, defined ceremonies, and defined roles. Complements or contrasts with Kanban depending on how it is applied.
Throughput: the rate at which work items are completed and delivered, typically items per week or per sprint. A flow measure.
Sprint: a fixed length iteration (commonly two weeks) in Scrum during which the team commits to delivering a specific set of work and then reviews and retrospects.
Velocity: the team's historical average of story points completed per sprint, used as a capacity signal for sprint planning. A batch measure, not a flow measure.
Blocker: something preventing a work item from progressing, a dependency, an unanswered question, an external approval, a broken environment. Blockers that are not surfaced become silent blocked work.

Going deeper.

Read:
Mary and Tom Poppendieck's Lean Software Development covers the flow and WIP concepts from a lean manufacturing perspective and explains why partially done work is waste.
Donald Reinertsen's The Principles of Product Development Flow is the deep theoretical treatment of why WIP limits, batch size, and flow efficiency work the way they do. It is dense but the underlying logic is airtight.
David Anderson's Kanban: Successful Evolutionary Change for Your Technology Business is the primary text for Kanban applied to software teams.

Practice:
Take your current team board (or construct a realistic one) and apply the artifact template from this lesson. Set a WIP limit for every active column and write one sentence of rationale for each.
For two weeks, track start date and done date for every completed item. At the end, compute median cycle time and note the two slowest items. Ask why they were slow.
Run one standup focused entirely on the board rather than individuals: walk each column right to left (Done becomes Backlog), name the oldest item in each active column, and ask what needs to happen to move it.

Bridge to Rung 8, Designing the Ceremony Set:
This lesson has focused on flow as a lens and WIP limits as a mechanical tool. You have seen that sprint batches and continuous flow are not opposites, they are different tools, each suited to different work shapes, and they can coexist. Rung 8 takes the ceremony question head on: given a real team with real constraints, distributed members, mixed synchronous and asynchronous availability, high interrupt load, strong or weak documentation culture, which ceremonies should this team actually run, and in what mode? The decisions you make about flow and WIP limits (do we run sprints at all? do we need a planning ceremony or just a queue ordering session?) feed directly into ceremony design. When you can read a board for flow problems and choose between continuous flow and sprint batches deliberately, you are ready to design the whole ceremony set from scratch rather than inheriting Scrum by default.


Part 12. Designing Ceremony Set Async Sync.

Designing the Ceremony Set: Async vs Sync.
The default calendar is a hand me down suit: someone cut it for a team that no longer exists, inherit it without thought and you'll spend your best maker hours in meetings that produce nothing but exhaustion.

Tier: Advanced Lesson handle: A redesigned ceremony set for one team: keep/cut/async ify each ceremony with a justification tied to the decision it produces, accounting for real timezones and focus time, plus the one too async and one too sync failure mode the design guards against.

Intuition.

Picture a tailor's shop. On the rack by the door hangs a suit. It is a fine suit, someone measured carefully, chose the fabric with purpose, let the shoulders out just enough for the person who ordered it. But that person left the company two years ago. The team is different now: three people are in Lisbon, one is in Vancouver, two are new graduates who need a lot of synchronous touchpoints, and two are senior engineers who do their best work in four hour unbroken blocks. The suit is still on the rack. Nobody measured anyone for it. It just gets passed down.

Most teams inherit their ceremony set the same way. The default Scrum template says: sprint planning on Monday morning, daily standup at 9am, sprint review on the last Friday, retrospective right after. A previous team or a well meaning Scrum Master set it up, and it has not been reconsidered since. It was built for a collocated team of six who were all in the same timezone, all worked roughly the same hours, and all needed roughly the same information at roughly the same time. That was, at best, the team that existed twelve months ago.

Rung 3 of this guide taught you what each ceremony is for, what question it answers, what failure it guards against. Rung 8 is about earning the right to design the set from scratch. You now know the purpose. The question is: for this team, in this context, which of those purposes needs a room full of synchronous humans talking in real time to achieve it, and which ones can be served better, or at least just as well, by structured writing, recorded video, and an expectation that people respond within a reasonable window?

That is the only question this lesson is about. Get it right and your team gets their mornings back. Get it wrong in one direction and you have a meeting factory that produces exhausted people and shallow decisions. Get it wrong in the other direction and you have an asynchronous ghost town where nobody agrees on anything, blockers fester in unread Slack threads, and the team drifts apart one quiet week at a time.

What's actually happening.

The decision each ceremony exists to produce.

The right way to audit your ceremony set is to start with a simple question for each item on the calendar: what decision does this produce? Not "what information does it share", information can be shared in writing. Not "what does the team see each other", social cohesion is real but it does not require a recurring thirty minute block every morning. The question is: what is the decision that only gets made because this ceremony happened?

Sprint planning: the decision is the sprint goal and the committed slice of the backlog. Without the ceremony, there is no shared commitment, there is just a list of tasks and everyone tackling whatever they feel like.

Daily standup: the decision, at its best, is the coordination move, "I'll hand you that branch before lunch so you can unblock," "I'm going to swap that ticket for this one because the dependency changed." Without that, blockers compound silently.

Backlog refinement: the decision is whether a story is ready, whether it has enough clarity, small enough scope, and shared understanding for someone to pick it up without a half day of re investigation.

Sprint review: the decision is stakeholder feedback that shapes the next sprint. Without it, the team ships into a void.

Retrospective: the decision is one or two concrete process changes the team will actually make. Without it, the same friction happens again next sprint.

Once you name the decision, you can ask: does making that decision require synchronous real time collaboration, or could the same decision happen equally well, or better, through structured asynchronous writing?

What genuinely needs synchronous collaboration.

Synchronous means everyone is present at the same moment, can hear each other or read each other in real time, and can respond within seconds. That capability is expensive, it requires everyone to be available simultaneously, which costs focus time, creates scheduling pressure, and is extremely difficult across time zones. Use it only where its properties are irreplaceable.

Rapid back and forth design debate. When you are trying to figure out the right architecture for something nobody fully understands yet, the conversation is iterative and non linear. Someone says "what if we event source the order state?" and three people immediately say "wait, how does that interact with the refund flow?" and someone draws a box on a whiteboard and erases half of it. This kind of generative, exploratory thinking is genuinely hard to replicate in a document thread. The low latency of synchronous communication lets the group build and discard mental models at the speed of thought. Async threads about design decisions tend to either (a) produce no decision because people don't want to commit in writing or (b) stretch out over days with long gaps between responses.

Contentious prioritization. When product and engineering disagree about what goes in the sprint, or when two stakeholders have competing claims on the team's next two weeks, that negotiation is almost always better handled live. Written prioritization threads tend to either produce passive agreement (nobody wants to argue in writing) or passive non engagement (people don't respond, and the decision gets made by default). The live room creates pressure to actually decide.

Incident coordination. Not a ceremony in the recurring sense, but worth naming: when something is broken in production and five people need to divide up investigation tasks in real time, asynchronous is not an option. This is the pure synchronous case, high stakes, time pressure, rapid state changes, instant coordination required.

Retrospective action item negotiation. Not the whole retro, but the moment of deciding which improvement the team will actually commit to next sprint. This tends to require live agreement because it involves the whole group committing to a behavior change. It can be preceded by async collection of observations and themes, but the commitment tends to need a synchronous moment.

What works, or works better, async.

Asynchronous means the work happens in a shared medium (a document, a ticket, a recorded video, a structured Slack post) and people engage with it on their own schedule, within some agreed response window. Async has powerful advantages: it produces a written record, it gives people time to think before responding, it is timezone agnostic, and it does not fragment the focus blocks of everyone on the team simultaneously.

Written standup. The traditional 9am standup forces everyone to be awake and available at the same moment. In a collocated, same timezone team this is a minor friction. In a distributed team it means someone is posting their update at 6am or 10pm, which is not a ceremony, it is a tax on their personal life. The written standup achieves the same informational goal (what did you do, what are you doing, are you blocked) without requiring simultaneous presence. The catch, and this is important, is that someone needs to read the written standup and act on blockers. If nobody reads them, they become theater. The ceremony only works if the team has agreed on a response window and a blocker protocol.

Recorded demo. A sprint review demo shown to a room of stakeholders who all had to arrange their calendars to be present is a scheduling problem that compounds every sprint. A short recorded walkthrough, ten minutes of a product manager showing the shipped feature, with specific questions in the video description, allows stakeholders to watch when they have bandwidth, and to comment asynchronously. This works well when the feedback needed is not highly contentious or urgency sensitive. It does not work as well when the stakeholder relationship is rocky or the demo reveals something that needs immediate negotiation.

Continuous backlog refinement. The weekly two hour refinement block is often a remnant of a time when the backlog was a managed artifact that required periodic dedicated attention. In a mature team with a disciplined product manager, refinement can happen continuously: a story is written, an engineer comments with a clarifying question in the ticket, the PM responds, the story gets to ready status over a few days without anyone needing to schedule a meeting. This works when the team has established shared writing standards and when the PM is responsive. It breaks down when stories arrive under specified and nobody writes comments because they expect to "just talk about it at refinement."

Async retrospective data collection. Gathering observations for a retro, "what went well, what didn't, what should we try", does not need to happen synchronously. A shared doc or async board tool can collect those inputs over two or three days before the retro, which has two advantages: people have more time to think, and the facilitator can group themes in advance. The synchronous retro then spends its time on the consequential part, discussing and committing to actions, rather than on silent sticky note writing.

The team's real constraints.

The right ceremony set is not the same for every team. It is designed against the team's actual constraints:

Timezone spread. A team with everyone within two or three time zones can realistically share a synchronous window. A team with nine hours of spread between the earliest and latest member cannot. The design question is whether any synchronous ceremony is realistic, and if so, which hours are available. Forcing a 9am Eastern standup when someone is in Berlin and it is 3pm for them is fine. Forcing the same standup on someone in Singapore where it is 9pm is not fine, it is a recurring cost to one person's quality of life, which compounds resentment and reduces their genuine participation.

Focus time needs. Senior engineers doing deep, complex technical work are deeply sensitive to meeting fragmentation. Research on knowledge work has long established that context switching is expensive, returning to deep work after an interruption is not free. The cost is not just the thirty minutes of the standup; it is the recovery time on either side, the mental gear shift, the interrupted flow state. A team with several engineers doing this kind of work should be particularly conservative about synchronous ceremony frequency. Two or three meetings a day is often enough to prevent any sustained focus block from forming.

Seniority and autonomy. Junior team members often need more synchronous touchpoints. They are building their mental models of the codebase, they are less likely to speak up about blockers in writing, and they benefit from seeing how senior engineers think about problems in real time. A team heavy on junior or mid level engineers may need to preserve more synchronous ceremonies than a team of experienced engineers who are self organizing comfortably. This is not a permanent state, as junior engineers grow, the ceremony set should evolve.

Relationship health. Trust is context for communication. A team that has worked together for two years and has strong interpersonal relationships can absorb more asynchronous communication because they have a shared context that fills in the gaps. A new team, or a team that has recently added several members, needs more synchronous time to build that shared context. The ceremony set should weight toward synchronous when the team is young or when trust is low, and can lean toward async as trust and shared context mature.

The aggregate focus time cost.

Here is an exercise that is useful for any team lead or engineering manager: take the recurring calendar for the whole team. For each recurring ceremony, multiply (number of attendees) x (duration in hours) x (occurrences per week) x (number of weeks per quarter). That is the raw person hours spent in that ceremony per quarter. Then consider that the real cost per person is higher, because the meeting also consumes set up time, winding down time, and the recovery cost of re entering deep work afterward. Multiply by something like 1.5 to get a rough true cost.

Now ask: is the decision that ceremony produces worth that cost? Many teams have never done this arithmetic and are surprised by the answer. A forty minute sprint planning that nobody prepared for, attended by ten people, once a week, across a twelve week quarter, is two hundred and forty person hours per quarter, equivalent to six engineer weeks. That is a non trivial investment. It is worth making if the ceremony produces a high quality sprint goal and real shared commitment. It is not worth making if it reliably produces a muddled list and a sprint goal nobody remembers by Wednesday.

Meetings are denominated in maker time. Maker time, uninterrupted blocks in which a skilled engineer can do the deep thinking that makes software good, is the most finite and valuable resource a team has. Every synchronous ceremony is a withdrawal from the team's maker time budget. The question is not whether that withdrawal is justified in principle, but whether the specific ceremony, run in the specific way it is currently run, produces enough decision quality and alignment to pay for itself.

Failure modes in both directions.

Too async: drift, silent blockers, and decisions nobody made.

When a team removes too much synchronous ceremony, or moves to async without the discipline to make it work, three failure modes emerge.

Drift is the slow kind. Without regular shared re alignment moments, individual team members optimize locally for what seems important to them, and the team gradually diverges. After a few weeks, the backend engineer and the frontend engineer have been solving different interpretations of the same feature. After a few more weeks, the PM has been prioritizing based on a mental model of the system that no longer matches reality. Nobody made a bad decision, they just never had the moment where those mental models collided and corrected each other.

Silent blockers are more acute. When a blocker is posted to a written standup thread and nobody reads it, or when someone posts "I'm stuck on X, might need help" and it gets buried in Slack, that person stays stuck. In a synchronous standup, a blocked person's discomfort is visible in real time and tends to attract help. In async, blockers can sit unaddressed for hours or days unless the team has explicitly agreed on a "blocker response SLA", and most teams haven't.

Decisions nobody made are the most subtle. Written threads about important topics, "should we use pattern A or pattern B for this service?", tend to peter out. People comment, then drift. Nobody calls a close. The thread has fourteen messages and no conclusion, and the next engineer to touch the code makes whatever decision feels right to them, without knowing the context. Without a mechanism to force a decision, a synchronous meeting, a DRI with explicit decision authority, or a clear close by date, asynchronous threads frequently produce ambiguity dressed up as progress.

Too sync: meeting overload and no maker time.

When ceremonies are added without discipline, or when "we should probably sync on this" becomes the default response to every question, the calendar fills up. The failure mode is predictable: engineers spend their mornings in meetings, their afternoons trying to catch up on the work they were supposed to do, and their evenings finishing that work on their own time. Deep technical problems get shallow attention because there is no sustained focus time to think them through properly. Architecture decisions get made in thirty minute slots where nobody had time to prepare. Code quality degrades as engineers rush to close tickets between meeting blocks.

The more subtle cost of meeting overload is decision quality. Synchronous meetings have a social dynamic that can work against good decisions: people anchor on the first opinion stated, quieter voices get less airtime, and the group converges toward agreement faster than the actual uncertainty of the question warrants. More meetings does not mean better decisions, it often means faster, shallower, more anchored decisions made by whoever speaks first and most confidently.

The defense rule.

Every ceremony should be able to answer this challenge: what decision does this produce, and why does that decision require a real time synchronous room? If neither question has a satisfying answer, the ceremony is a delete or downgrade candidate.

A ceremony that produces no decision and unblocks no one is overhead. That is a strong claim, it is worth sitting with the discomfort that some ceremonies that feel valuable might not survive this test. The feeling of connection that comes from a team sync is real and worth something. But if connection is the purpose, name it explicitly and design for it explicitly, a short social touchpoint with no work agenda, rather than calling it a planning meeting and pretending it produces decisions it does not.

The ceremony set is not a static policy. It should be re evaluated at least once per quarter, a good topic for a retrospective once every three or four sprints. The team changes. Seniority levels shift as people grow or new people join. Timezone coverage changes if the team hires internationally. The product maturity changes the nature of decisions that need to be made. A ceremony set that was right six months ago may be wrong today, and the only way to know is to keep asking: does this still produce the decision we need it to produce?

The defense rule as a decision tree: name the decision, then test whether it needs a live room, no satisfying answer at either gate means cut, downgrade, or async ify.

The workflow (copy this).

This is the process for redesigning a ceremony set. Walk through it with your team lead, engineering manager, or Scrum Master, ideally as a dedicated retrospective topic rather than a snap decision.
List every recurring ceremony. Write down everything on the team calendar that recurs, standup, planning, refinement, review, retro, any recurring syncs with stakeholders or adjacent teams. Include the duration and attendee count.
For each ceremony, name the decision it produces. Be specific. Not "alignment" or "information sharing", the actual decision that gets made or the specific blocker that gets resolved. If you cannot name one, flag it.
For each ceremony, assess whether the decision genuinely requires synchronous real time collaboration. Apply the tests: does it need rapid back and forth that cannot tolerate an hour of latency? Does it involve live negotiation between parties with competing interests? Does the decision have high time sensitivity or uncertainty that makes pre writing it impractical?
Assess your team's real constraints. What is the actual timezone spread? Where do the senior engineers' focus blocks sit? Are there junior engineers who need more synchronous touchpoints? Is there any current trust deficit that warrants more synchronous time?
For each ceremony, assign a disposition: Keep / Cut / Async ify / Restructure. Keep means the synchronous ceremony is justified as is. Cut means it produces no decision that another ceremony doesn't already handle. Async ify means the decision it produces can be achieved through structured writing with a response SLA. Restructure means the timing, frequency, or format needs to change.
For ceremonies you are async ifying, define the protocol. What is the template for the async artifact? What is the response SLA? Who is responsible for reading written standups and acting on blockers? If you do not define the protocol, async falls apart within two weeks.
Name one too async failure mode you are guarding against and how. What is your early warning signal for drift or silent blockers?
Name one too sync failure mode you are guarding against and how. What is your criterion for refusing to add new recurring meetings?
Set a review cadence. Pick a date, no more than three months out, when the team will revisit the ceremony set and assess whether it is still working.

Produce the artifact.

The output is a redesigned ceremony set table. Here is the template:

Adapt the rows to your team's actual ceremonies. The key discipline is that every row must have a decision named, and every SYNC decision must have a justification for why async would not work. If you cannot write the justification, that is a sign the ceremony should be async ified.

Pitfalls.

Pitfall 1: Inheriting the default calendar unexamined.
The tell: the team has never had a conversation about why the ceremonies exist as they are. The standup is at 9am because it always has been. The refinement is Tuesday afternoon because that's when the Scrum Master could get a room. Nobody could tell you the last time a standup produced an actual coordination move.
Fix: Run the decision audit in this lesson as a dedicated retrospective topic. List every ceremony, name its decision, challenge each one. Some will survive easily. Some will not survive scrutiny for five minutes.

Pitfall 2: Async ifying something that needs synchronous negotiation.
The tell: you moved sprint planning to a written async process and now the sprint "goal" is whatever the PM typed into a doc with no pushback, and engineers privately disagree with the scope. Or refinement moved async and stories arrive in the sprint still half understood.
Fix: Restore synchronous ceremony for anything involving live negotiation between parties with different incentives. Writing flattens negotiation, people either capitulate in silence or don't engage. Contentious decisions need the live room.

Pitfall 3: Async ifying without writing the protocol.
The tell: "we do async standups now" but there is no agreed template, no response SLA, and the EM has not read the last three days of standup posts. Three weeks in, people have stopped posting.
Fix: Before you change the mode, write the protocol. What is the template? What is the response SLA? Who is responsible for acting on blockers? The ceremony only works if the team has agreed on and internalized the protocol.

Pitfall 4: Ignoring timezones and focus time when keeping sync ceremonies.
The tell: the daily standup is at 9am Eastern. One engineer is in Berlin. Their calendar has the standup at 3pm, which cuts their afternoon in two. They leave the company within six months. Or three senior engineers have a standing sync at 10am that fragments the only two hour focus window most of them get in a day.
Fix: Map every team member's timezone before setting any synchronous ceremony time. Find the window that imposes the smallest tax on the most people, and seriously consider async when no good window exists. Protect focus blocks in the schedule design.

Pitfall 5: Going all async into drift and unread threads.
The tell: the team has no regular synchronous touchpoint. Engineers are working on subtly divergent interpretations of the same feature. A blocker sat in the written standup thread for two days before anyone noticed. A Slack thread about an important technical decision has twelve messages and no conclusion.
Fix: Even a heavily async team needs at least one regular synchronous re alignment moment, the retrospective and sprint planning are natural candidates. Establish explicit blocker SLAs. Use a DRI model (one person is explicitly responsible for closing open decisions) on important async threads.

Pitfall 6: Never re evaluating the set.
The tell: the ceremony set was designed a year ago, two new engineers have joined, the product has moved from exploratory to maintenance mode, and the team has hired someone six timezones away. But the ceremonies are still the same.
Fix: Put a ceremony set re evaluation on the calendar every two to three months. Treat it like code: it was right when it was written, but the context has changed and it needs to keep up.

Terms used.
Ceremony: A recurring team ritual structured to produce a specific decision or shared understanding, sprint planning, standup, review, retrospective, and refinement are the classic examples.
Synchronous collaboration: Communication where all parties are present at the same moment and can respond in real time. Required for rapid iterative debate, live negotiation, and incidents.
Asynchronous collaboration: Communication through a shared medium where parties engage on their own schedule within an agreed response window. Produces a written record; timezone agnostic; gives time for reflection.
Written standup: An async substitute for the daily standup in which team members post progress, current focus, and blockers to a shared channel or tool, read by teammates on their own schedule within an agreed SLA.
Focus time (maker time): Uninterrupted blocks of time in which a knowledge worker does deep, concentrated work. Highly sensitive to fragmentation by meetings and context switching.
Meeting overload: The failure mode of excessive synchronous ceremony, in which the calendar is so fragmented that no sustained maker time exists, leading to shallow decisions and degraded output quality.
Drift: The too async failure mode where, in the absence of shared re alignment moments, team members gradually diverge in their understanding of goals, priorities, or technical direction.
Cadence: The rhythm at which a recurring event happens, daily, weekly, per sprint, quarterly.
Sprint planning: The ceremony that produces the sprint goal and the team's committed slice of the backlog for the upcoming sprint.
Sprint review: The ceremony in which the team demonstrates completed work to stakeholders and collects feedback to inform the next sprint.
Retrospective: The ceremony in which the team reflects on its process and commits to one or more concrete improvements for the next iteration.
Backlog refinement (grooming): The process of advancing stories toward a Definition of Ready, clarifying scope, splitting large items, writing acceptance criteria. Can happen as a recurring ceremony or continuously in writing.
Definition of Ready: The shared quality gate that a story must pass before it is eligible to be pulled into a sprint, ensures the team has enough clarity to begin work without a half day of re investigation.
Timebox: A fixed, non negotiable time limit on a ceremony. When the time is up, the ceremony ends, even if all the work is not finished.
Blocker: Any impediment preventing a team member from making progress on their current work item. Requires prompt visibility and active resolution.
Distributed team: A team whose members work from different geographic locations, often across multiple time zones, requiring deliberate communication design.
Flow efficiency: The proportion of a work item's total cycle time spent in active work versus waiting. High ceremony overhead and context switching reduce flow efficiency.
Trade off: A situation where optimizing for one desirable property requires accepting a cost in another, async reduces meeting overhead but increases the risk of drift; sync improves alignment but costs maker time.
Autonomy vs alignment: The team design tension between giving individuals and subgroups the freedom to make decisions locally (autonomy) versus ensuring the whole team moves toward a shared goal (alignment). Ceremony design is one mechanism for managing this tension.

Going deeper.

Read:
The Scrum Guide (scrumguides.org) is short enough to read in an hour. Re read it specifically asking: which ceremonies are specified as synchronous and why? Notice how much latitude the guide actually gives compared to how teams implement it.
"Remote" by Jason Fried and David Heinemeier Hansson (Basecamp) is not an agile text, but its thinking about async first communication is the clearest articulation of the written standup and async decision mindset available. Read the sections on communication.
Cal Newport's "Deep Work" is the best single source on why maker time is worth protecting, and why meeting fragmentation is so expensive. It provides the theoretical grounding for the focus time arguments in this lesson.

Practice:
Run the decision audit on your own team's calendar this week. For each ceremony, write one sentence naming the decision it produces. Share it with your EM or team lead and see where they push back.
Propose one ceremony async ification, pick the easiest candidate, write the protocol (template + SLA + blocker owner), pilot it for two sprints, and present the results at a retrospective.
Calculate the raw person hours your team's ceremony set costs per quarter. Present the number. Watch the reaction.

Bridge to Rung 9: You now know how to design the ceremony set, which meetings happen, how often, and in what mode. Rung 9 asks a harder question: once you have a functioning process, how do you know whether it is actually working? Most teams answer that question with the wrong instruments, story points completed, velocity, sprint commitment percentage, metrics that are easy to game and that measure activity rather than flow. Rung 9 introduces the metrics that do not lie: cycle time, lead time, cumulative flow diagrams, and probabilistic forecasting. These are the instruments you need to read the health of the system you have designed here, and to defend process changes with evidence rather than intuition.


Part 13. Metrics That Dont Lie.

Metrics That Don't Lie.
The bathroom scale you trick by holding the towel rack still shows a lower number, but you haven't lost a gram: a metric you can game while standing still isn't measuring you, it's measuring your relationship with the measurement.

Tier: Expert Lesson handle: For one real team: three flow metrics to track, one output proxy deliberately NOT used as a target (with the Goodhart reason written out), plus a written read of a CFD or cycle time scatterplot naming a bottleneck or predictability problem, and a probabilistic forecast stated as a confidence interval.

Intuition.

Imagine you weigh yourself every morning. Your doctor says your weight is a key health indicator and she'll review it at your next appointment. Within a week you've discovered that if you exhale fully, stand on one foot slightly forward, weigh yourself before drinking anything, and hold the towel rack at a precise gentle angle, you can reliably show a number that's two kilograms lower than a neutral reading. Your weight has not changed. Your health has not changed. But the number, the thing your doctor will see, has changed exactly as much as you wanted it to change.

You haven't cheated. You haven't lied outright. You have simply responded to incentives in a completely predictable human way: when a number becomes consequential, people route around it. The scale stopped being a mirror the moment it became a scoreboard.

This is the central problem of software delivery metrics. Every number that a team tracks in good faith, velocity, commits, tickets closed, lines of code shipped, was originally someone's genuine attempt to see something real. Most of them work fine as a private mirror for the team to inspect its own system. The moment any of them become a target for reporting, ranking, or performance review, the same thing happens to each one: the team optimizes the number rather than the underlying reality the number was meant to reflect.

The lesson at this rung is not that metrics are bad. It is that you have to understand which metrics resist that game, why they resist it, and how to read them honestly. You also have to understand why certain classes of metrics, the ones that measure individuals or outputs rather than systems and outcomes, are structurally doomed the moment a stakeholder starts watching them.

What's actually happening.

The trap of output proxies.

An output proxy is a number that counts activity rather than value. The canonical list in software delivery:
Velocity (story points completed per sprint)
Commits per day (or week, or sprint)
Lines of code written or changed
Tickets closed in a period
Pull requests merged
Features shipped (when "shipped" means merged, not deployed and validated)

None of these are inherently dishonest. All of them have a surface plausibility as signals, a team that ships nothing is clearly not delivering, and these numbers would show that. The problem is not that they measure nothing. The problem is that they share one fatal structural property: they can go up without the underlying thing getting better, and they will go up when people are pressured to make them go up, because people are smart and systems are gameable.

Velocity can be inflated by re estimating stories at higher point values without changing what you build, a phenomenon called story point inflation or estimation inflation. Once velocity as target is established in an organization, this is not a hypothetical: it is a documented, common, and almost automatic response. Teams do not do this maliciously. They do it because the organization has created a system where velocity going up is rewarded and velocity going down is questioned. Rational people respond to incentives.

Commits per day can be gamed by splitting commits into smaller pieces. Lines of code is almost useless as a target, the most valuable refactors delete lines, the most harmful bloat adds them. Tickets closed can be gamed by closing and reopening, or by splitting tickets, or by closing work that isn't fully done and calling the remainder a new ticket.

The point is not to accuse teams of bad faith. The point is that output proxies measure the wrong layer. They measure what people produced, not whether that production actually moved an outcome. They measure individual or subteam activity, not whether the overall system, the process from request to delivered value, is healthy.

Goodhart's Law: a mechanical phenomenon, not a moral one.

In the 1970s, the economist Charles Goodhart observed a pattern in monetary policy: any statistical regularity will tend to collapse once pressure is placed on it for control purposes. This observation, generalized, has become known as Goodhart's Law. The common modern formulation is: when a measure becomes a target, it ceases to be a good measure.

It is worth sitting with the word "mechanical" here. Goodhart's Law is not a claim about human dishonesty. It is a claim about the structure of complex adaptive systems, systems that contain agents who observe the rules and respond to them. The moment the measurement becomes the thing that matters, the system reorganizes around producing that measurement. This is not peculiar to software development. It happens in healthcare (readmission rates gaming), education (teaching to the test), finance (compliance checkbox theater), and every other domain where measurement is tied to consequence.

In software delivery, the Goodhart failure mode for velocity looks like this: leadership says velocity needs to go up by ten percent this quarter. The team does not suddenly become ten percent more capable. They re estimate existing stories at slightly higher point values, they break large stories into more pieces (so each piece looks faster to complete), and they defer some items just past the sprint boundary so the next sprint shows a completion. Velocity goes up. Delivery does not go up. The measurement has become a performance of health rather than a reflection of it.

The implication for how you choose metrics is direct: prefer metrics that are expensive or structurally difficult to game even under pressure, over metrics that require only behavioral adjustment to improve. Flow metrics, measuring the system's behavior rather than individuals' outputs, are in the first category.

A metric only stays honest as long as nothing depends on it, the instant it becomes a target, the number and the reality it was tracking start moving in different directions.

Flow metrics that resist gaming.

Flow metrics measure how work moves through the system. They are harder to game because they are not about what any individual did, they are about the system's overall behavior, which requires collective action to distort. They also tend to surface problems that output proxies actively hide.

Cycle time is the duration from when an item started active work to when it was done. "Started" means the moment the team actually picked it up and began working, not when it was created, not when it was committed to a sprint. "Done" means genuinely done: tested, deployed, accepted, meets the Definition of Done. Cycle time is a direct signal of how long the system takes to turn started work into finished work. When cycle times are short and consistent, the team has a predictable system. When cycle times are long or wildly variable, something is wrong, too much WIP, a hidden bottleneck, unspiked unknowns blowing up mid item.

Lead time measures from the moment a request was made, the item entered the backlog, to the moment it was done. Lead time is what customers and stakeholders actually experience as "how long did that take." Cycle time is shorter because it excludes queue time. Tracking both matters: a team with short cycle times but long lead times has a queue problem, not a delivery problem. The work moves quickly once it starts; it just sits waiting to start for a long time.

Throughput is the count of items completed per unit of time, typically per week or per sprint. This is emphatically not story points. It is the raw count of items. Throughput is the correct metric for forecasting: "how many items does this team finish per week, historically?" If throughput is relatively stable, you can make honest probabilistic statements about how many more items the team will finish in the next N weeks. Throughput is harder to inflate than velocity because you cannot inflate an item count by changing estimates, an item either finished or it didn't.

Work item aging measures how long currently in progress items have been in their current state. This is a real time alarm. An item that has been in "In Progress" for twelve days, when the team's average cycle time is three days, is a signal that something is quietly wrong. Work item aging catches the slow disasters, the items that don't get done this sprint, or next sprint, or the sprint after that, while everyone technically says they're "in progress." Aging items are often the ones nobody wants to talk about: the ones with unclear requirements, the ones that surfaced an unexpected dependency, the ones that require a conversation no one has had yet.

Flow efficiency is the ratio of active work time to total elapsed time in the system. If an item takes twenty calendar days from start to done, and someone touched it for a total of three days of actual work, the flow efficiency is fifteen percent. In most software teams this number is surprisingly low, work spends the vast majority of its calendar life sitting in queues, waiting for review, waiting for a dependency, waiting for a meeting that hasn't been scheduled yet. Flow efficiency forces a team to look at where time is actually going. The denominator is not "how long did we work on this", it is "how long did this sit in our system."

None of these metrics encourage inflation the way velocity does. You cannot make cycle time look shorter by re estimating. You cannot make throughput go up by splitting items into smaller pieces without actually finishing more things. You cannot make aging items disappear by calling them done when they aren't, the Definition of Done enforces that boundary. They measure the behavior of the system, and you would need to change the system's actual behavior to change the numbers.

That said: no metric is absolutely immune. A sufficiently pressured team can close items prematurely, restart aging items to reset their clock, or do other distortions. The defense against this is the same as always: metrics used as a mirror by the team itself, not as a scoreboard reported upward.

Output proxies bend to individual behavior alone; flow metrics only move when the system itself changes, that asymmetry is why one category survives being watched and the other doesn't.

Reading a cumulative flow diagram.

A cumulative flow diagram (CFD) plots the count of items in each workflow stage over time. The horizontal axis is time. The vertical axis is cumulative item count. Each stage, backlog, in progress, in review, done, for instance, is a band of color stacked on the others.

Reading a CFD well is a skill worth developing, because it makes certain problems visible that are completely invisible in a sprint burndown or a velocity chart.

Healthy flow looks like bands that are roughly parallel and move steadily to the right. The "done" band grows steadily. The "in progress" band maintains roughly constant height. Nothing balloons.

Growing WIP shows as the "in progress" band widening over time, the top of the band and the bottom of the band are diverging. More work is entering the in progress stage than is leaving it. This is the visual signature of a WIP problem. The team is starting more than it is finishing. Cycle times will be getting longer, though the sprint report may not show this directly.

A bottleneck forming appears as one particular band widening and the bands downstream of it narrowing or flattening. If the "in review" band is ballooning while the "done" band flattens, the review stage is the constraint, things are completing development and stacking up waiting for review, but review is not keeping pace. This is a valuable diagnostic because it tells you exactly where to intervene. You do not need to make development faster. You need to improve review throughput.

A commitment gap, where items are committed but not started, appears as the backlog band widening without a corresponding increase in the in progress band. The team is accepting more work into the committed state than it is beginning work on, which is a form of invisible WIP.

A stepped or staircase pattern in the done band, rather than smooth growth, signals batch delivery, perhaps items are only released at the end of each sprint, or deployment is not continuous, or the team reviews and accepts work in batches rather than individually. This is not inherently bad, but it makes lead time longer than it needs to be.

The shape of the misbehaving band tells you exactly where to intervene, a bottleneck fix and a WIP fix are different interventions, and the CFD tells you which one you need before you guess.

Reading a cycle time scatterplot.

A cycle time scatterplot plots each completed item as a dot: the horizontal axis is the completion date, the vertical axis is the cycle time in days. Each dot represents one finished item.

A tight, low cloud, dots clustered near the bottom of the chart with modest vertical spread, means the team's cycle times are short and consistent. Work is predictable. When a stakeholder asks "how long will this take," the scatterplot gives an honest range: most of the dots are between two and five days, so if the item is reasonably typical, you can say honestly that it will probably finish within five days, with some probability of taking longer.

High outliers, individual dots far above the main cloud, are where the most valuable diagnosis lives. An item that took thirty five days when most items take four to seven days is not a data error. It is a story. Usually it is one of a small number of stories: an unspiked unknown that surfaced midway (a technical assumption that turned out to be wrong, a dependency on a system nobody fully understood), a requirement that changed substantially after work started, an item that sat idle in a handoff queue for a long time, or an item that suffered from the "ninety percent done pile" problem where the last ten percent was implicitly deprioritized because something more urgent arrived.

The outliers are where you learn. If you can read back the story of each high outlier, you will usually find a pattern: things take a very long time when they contain unspiked unknowns, or when they require external dependencies, or when they cross team boundaries. This gives you actionable intervention points that a velocity chart would never surface.

A widening cloud over time, where the spread of dots increases as you move right on the time axis, means predictability is getting worse. The team's cycle times are becoming more variable. This is an early warning that WIP is growing, that technical debt is slowing things down inconsistently, or that the work is getting more complex in ways the process is not handling.

A rising floor over time, where even the fast items are getting slower, means the baseline is degrading. The whole system is slowing down. This is different from widening spread: here even the "easy" items are taking longer than they used to.

Probabilistic forecasting over false precision.

This is where a lot of teams who have internalized the right metrics still make a mistake. They compute their throughput, they read their cycle times, and then they give a single date forecast: "this will be done by June 23rd."

That date is almost certainly wrong. Not because the team is bad at estimation, but because all estimation of future work contains irreducible uncertainty. The June 23rd answer is false precision: it sounds confident, it satisfies a stakeholder's desire for a plan, and it will be wrong in ways that damage trust when it is wrong.

The honest alternative is a probabilistic forecast: "Based on historical throughput, there is roughly an eighty five percent chance this set of work finishes within twelve weeks, and a fifty percent chance it finishes within nine weeks." This is not a weaker answer, it is a more accurate answer. It communicates what is actually known: a distribution of possible outcomes, with some outcomes more likely than others.

The mechanics of a probabilistic forecast are not mystical. You look at historical throughput, how many items finished per week over the last ten or fifteen weeks, excluding obvious anomalies like team vacations. You count the items remaining. You run a Monte Carlo simulation (or a simpler percentile analysis) over the historical throughput distribution to ask: given that our throughput has historically ranged from three to seven items per week, and given that we have forty items remaining, what does the distribution of completion dates look like? The answer will be a range with associated probabilities, not a point.

This is honest. It also creates better conversations with stakeholders than false precision does. A stakeholder who understands that there is a fifty percent probability of finishing by week nine and an eighty five percent probability of finishing by week twelve can make real decisions: do they want to reduce scope to push that fifty percent date earlier? Do they want to add capacity? Do they understand what "fifty percent probability" means and plan accordingly? These are the real conversations that delivery teams should be having. The single date forecast forecloses them.

Two governing principles.

Metrics are a mirror for the team, not a scoreboard for management. The team uses metrics to inspect its own system and decide what to change. This is the empirical process control loop applied to the process itself: measure, inspect, adapt. When metrics flow upward and become the basis for management decisions about the team, the mirror dynamic breaks. The team starts optimizing for what the number looks like, not what it reflects. The safest organizational structure for good metrics is one where the team owns them, presents them at reviews in context, and uses them to drive retro conversations, not one where the metrics are piped directly into a dashboard that management watches to evaluate performance.

The instant a metric ranks or compares people, it stops measuring anything true. This is the most important principle in this lesson. Individual velocity tracking, commits per developer dashboards, tickets closed by engineer, these do not measure individual productivity. They measure each individual's relationship with the measurement system. An engineer who works carefully on a hard problem will score worse on all these metrics than an engineer who churns out quick fixes. An engineer who pays down technical debt, reviews carefully, mentors a junior teammate, and unblocks a cross team dependency will score worse than an engineer who cranks out mediocre code at high volume. Individual metrics create the wrong incentives with mathematical certainty, because all the work that matters most, the collaborative, architectural, unglamorous, difficult work, is invisible to them.

The moment you put these metrics on individual scorecards, you get the outputs the metrics reward and you stop getting the behaviors the system actually needs. Goodhart's Law at the individual scale.

Vanity metrics: performing health while reality rots.

A vanity metric is a number chosen because it almost always looks good, reported upward to demonstrate team health, while the actual health of the flow is invisible or actively worsening.

Common vanity metrics in software delivery: sprint commitment met percentage (you can always hit ninety percent by not committing to anything risky), test coverage percentage (you can write tests that test nothing), deployment frequency reported as "daily deployments" (of trivial things), customer satisfaction scores that are never followed up on. None of these are inherently wrong, in a genuinely healthy system they would be positive signals. But they are chosen precisely because they are easy to make look good, and teams under pressure reach for them because reporting a good number satisfies stakeholders without requiring the team to actually improve.

The tell for a vanity metric is: does this number ever go down and cause a useful conversation? If a metric can never go down, or if everyone would be uncomfortable even measuring it going down, it is probably a vanity metric. Real health indicators fluctuate. Cycle time goes up when the team takes on harder work. Throughput drops when half the team is at a conference. Flow efficiency falls when a team is doing a lot of coordination with external stakeholders. These fluctuations are useful: they cause questions that lead to understanding. A metric that is engineered to never fluctuate downward is not measuring the system, it is decorating the reporting.

The workflow (copy this).
Identify what you actually want to know. Before choosing metrics, write down the questions the team wants to answer. "Is work moving through our system at a healthy pace?" "Are we getting more or less predictable over time?" "Where is work getting stuck?" These questions point toward flow metrics. "Is our team working hard?" is a different question that points toward output proxies, and it is worth noticing that it is a less useful question.
Choose three to five flow metrics to track continuously. A minimal, useful set for most teams: cycle time, throughput, and work item aging. Add lead time if queue time visibility matters. Add flow efficiency if you suspect handoff delays are the primary bottleneck.
Name one output proxy you will deliberately not use as a target, and write down the Goodhart reason. This is not about forbidding the number to exist, velocity still gives you useful information when you read it directionally and privately. It is about not making it a target in conversations with stakeholders or management. Write the Goodhart reason explicitly: "We track velocity to see directional trends. We do not report it as a target because any external pressure to increase it would produce estimation inflation, not more delivery."
Set up a weekly CFD and cycle time scatterplot. Most modern delivery tools will generate these. If not, they can be built from a simple tracking spreadsheet. The goal is not to have perfect tooling; the goal is to have a visual that the team looks at together in each retrospective.
Read the diagrams to name specific problems. Before the retro begins, a designated person (rotating works well) reads both diagrams and names what they see: "The in progress band widened this week, we took on three new items without finishing any." or "We have two items aging past fifteen days with a median cycle time of four days, let's talk about what's stuck." This is the mirror function.
Give probabilistic forecasts when asked about delivery dates. When a stakeholder asks when a set of work will be done, answer with a range and a confidence: "Based on our historical throughput of roughly five items per week, the eighty fifth percentile finish for this twenty five item set is around six weeks from now. The fiftieth percentile is closer to five weeks." Explain what that means. Most stakeholders, once they understand, prefer this to a false precision date that will change.
Keep all metrics off individual performance reviews. This is non negotiable. The moment any of these numbers becomes part of how an individual is evaluated, the numbers stop being true. State this explicitly to the team and to management. If management insists on individual metrics, explain Goodhart's Law. If they still insist, document that the numbers will no longer reflect what they believe they reflect.
Review the metrics system itself in each quarterly retrospective. Metrics can become stale or gameable over time. Ask: "Is this still the right thing to measure? Is anyone optimizing this number rather than the underlying reality?" The metrics are not sacred. They are a means to seeing clearly.

Produce the artifact.

The lesson handle is a short written document your team can actually use. It has four parts:

Fill this template out for a real team, even a past or hypothetical team you can reason about concretely. The value is in the reasoning you write down, not in perfect numbers.

Pitfalls.

Pitfall 1: Using output proxies as targets (Goodhart failure)
The tell: velocity is reported to management as a measure of team health, or a manager asks why velocity was lower this sprint. Fix: explicitly reframe velocity as a private directional signal and remove it from stakeholder reporting. Replace with throughput and cycle time trends as the shared health picture.

Pitfall 2: Comparing velocity across teams or people
The tell: "Team A has velocity 48 and Team B has velocity 31, so Team A is more productive." Story points are not a currency. They are relative to the reference stories a team calibrated against, and those differ between teams. Comparing them is meaningless at best, destructive at worst, it pressures the lower team to inflate. Fix: never compare velocity numbers between teams. If you need cross team comparisons, use throughput (items per week) with a note about item size distribution.

Pitfall 3: Vanity metrics performing health upward
The tell: the metrics that get reported to leadership always look good and never prompt a real question. The team would be embarrassed to report the metrics that actually tell the truth. Fix: ask explicitly: "What metric, if we reported it honestly, would make us look bad right now?" Then consider whether that is the metric that should be in the report.

Pitfall 4: False precision single date forecasts
The tell: the team gives a single completion date ("we'll be done by the 15th") with no range or confidence level. Two weeks later the date has shifted. Trust erodes. Fix: replace point forecasts with range forecasts. "The 85th percentile finish is week nine; the 50th percentile is week seven." Invest one conversation in explaining what this means to stakeholders, it pays back every time a date would otherwise slip.

Pitfall 5: Metrics as performance ranking
The tell: individual developer metrics exist anywhere in the system, commits, tickets closed, story points attributed to an individual. Fix: remove individual attribution from all delivery metrics. These numbers will be optimized rather than truthful the moment an engineer knows they are being watched. If performance evaluation is needed, it should be based on qualitative assessment, code review, peer feedback, and observed behavior, not gameable proxies.

Pitfall 6: Measuring busyness instead of flow
The tell: the team tracks utilization ("everyone is at ninety percent capacity") and celebrates high utilization as healthy. Cycle times are actually long. Fix: high utilization and high flow are not the same thing, and in complex knowledge work they often trade off against each other. A team at one hundred percent utilization has no slack for the unexpected, and unexpected things arrive constantly in software development. Track whether work is moving, not whether people are busy.

Terms used.
Flow metrics: Measurements that describe how work moves through the delivery system, cycle time, lead time, throughput, work item aging, flow efficiency. Measure the system, not individuals.
Output proxy: A metric that counts activity or production rather than value or flow, velocity, commits, lines of code, tickets closed. Susceptible to Goodhart's Law when used as a target.
Goodhart's Law: "When a measure becomes a target, it ceases to be a good measure." The structural principle that any metric tied to consequence will be optimized directly, causing it to decouple from the underlying reality it was meant to reflect.
Cycle time: The elapsed time from when an item started active work to when it was genuinely done. Measures how long the system takes to process work once it begins.
Lead time: The elapsed time from when a request was made (item entered the backlog) to when it was done. Includes queue time before work starts. What stakeholders experience as "how long that took."
Throughput: The count of items completed per unit of time. The honest basis for probabilistic forecasting; not inflatable by re estimation.
Work item aging: How long currently in progress items have been in their current workflow state. A real time alarm for work that is quietly stuck.
Flow efficiency: The ratio of active work time to total elapsed time for an item. Usually surprisingly low; surfaces where time is lost in queues and handoffs rather than active work.
Cumulative flow diagram (CFD): A chart plotting cumulative item counts per workflow stage over time. Widening bands indicate growing WIP or bottlenecks; parallel bands indicate healthy flow.
Cycle time scatterplot: A chart where each completed item is a dot at its completion date and cycle time duration. Tight low clouds indicate predictability; high outliers indicate occasional large unknowns.
Probabilistic forecasting: Expressing a delivery forecast as a distribution, "85% of items finish within N days," or "85th percentile completion is week nine", rather than a single false precision date.
Vanity metric: A metric chosen because it reliably looks good, reported upward to perform health while real flow problems remain unaddressed.
Story point inflation: The Goodhart failure mode for velocity, teams re estimate stories at higher point values in response to pressure to increase velocity, without any actual increase in delivery speed.
Estimation inflation: The broader phenomenon of estimates growing to meet expected norms rather than reflecting honest assessment of effort or complexity.
WIP (Work in progress): Work that has been started but not yet completed. Excess WIP is the primary cause of long cycle times and poor flow.
Bottleneck: The stage in the delivery system where work accumulates because demand exceeds capacity, constraining overall throughput.
Burndown chart: A chart showing remaining work (items or points) over time within a sprint. Measures sprint level completion but does not reveal flow or bottlenecks in the same way a CFD does.
Velocity: Story points completed per sprint. Useful as a private directional signal; structurally dangerous as a reported target or cross team comparison.
Definition of Done: The shared quality gate that specifies what "done" genuinely means. Enforces the boundary that prevents premature closure distorting throughput or cycle time data.
Spike: A time boxed investigation into an unknown, producing knowledge rather than shippable code. Unspiked unknowns are the most common cause of outlier cycle times.
NoEstimates: An approach that replaces story point estimation with direct throughput forecasting using item counts, avoiding the Goodhart failure modes of story point systems.

Going deeper.

Read:
Troy Magennis's work on probabilistic forecasting and Monte Carlo simulation in software delivery, his public writing on flow based forecasting is the clearest available treatment of replacing false precision dates with honest distributions.
Daniel Vacanti's writing on actionable agile metrics, the most rigorous treatment of cycle time, lead time, and CFD interpretation available for practitioners.
Goodhart's original paper (1975) is readable; the Marilyn Strathern formulation ("when a measure becomes a target, it ceases to be a good measure") is the generalization that matters for practice.

Practice:
Take any backlog you have access to and compute historical throughput over the last eight to twelve weeks. Give a probabilistic forecast for the remaining items expressed as a 50th and 85th percentile range.
Draw a rough CFD by hand from a task board's history, even a three column board over four weeks. Name the shape you see. Is any band widening?
Find one metric currently being reported upward in your organization. Write out the Goodhart analysis: what behavior does reporting this number as a target incentivize? Is that behavior the same as what the metric was meant to measure?
In your next retrospective, bring the cycle time data for the past sprint. Name the three slowest items. For each, tell the story of why it was slow. Look for patterns.

Bridge to Rung 10, The Architect:
Rung 9 teaches you to see clearly. Rung 10 asks: given that you can see clearly, how do you change a delivery system that is not working well, especially when the process problems are entangled with organizational incentives, team maturity, command and control habits, and cargo cult ritual? The metrics you learned to read here are inputs to a diagnosis. The next rung is about what you do with that diagnosis: how you redesign ceremonies, incentives, and working agreements from values rather than from received frameworks, and how you tell the difference between a team that has genuinely internalized agile principles and a team that is performing agile while delivering the same way they always have. The architect role is not about choosing the right framework. It is about understanding what is actually happening in a specific team in a specific context, and rebuilding the process around what that team actually needs.


Part 14. Architect Adapt Not Cargo Cult.

Rung 10, The Architect: Adapt the Process, Don't Cargo Cult It.
Process is not religion: The framework is a starting template to adapt to the team, the moment the team serves the process instead of the process serving the team, the whole thing has inverted.

Tier: Master Lesson handle: An architect's process blueprint for one team: its constraints, the assembled mix (backlog discipline, cadence, flow, gates, metrics), the explicit trade offs chosen, a concrete diagnosis and cure for one real delivery failure, and one cargo cult symptom to watch for.

Intuition.

In the years after World War II, American and Allied forces had set up supply depots and airstrips on remote Melanesian islands. The locals had never seen aircraft before. Then suddenly cargo arrived by the planeload, food, tools, machinery, medicine. The planes landed, the cargo was distributed, and then the war ended and the planes stopped coming.

Some islanders responded by building what they thought would bring the planes back. They cleared jungle to make runways. They fashioned wooden headphones and sat in bamboo control towers. They lit fires along the strips as runway lights. They drilled with wooden rifles in imitation of the military ceremonies they had witnessed. They performed every ritual of the airfield faithfully and waited.

The planes did not come.

This is Richard Feynman's cargo cult science analogy, and it maps with uncomfortable precision onto what happens to agile in most organizations. The ceremonies are all there. Daily standups at 9:15. Two week sprints. Planning poker with story points. Burndown charts on the wall. The words are right. The calendar looks agile.

And nothing adapts. The backlog is dictated from above. The retro produces action items that disappear. Velocity is a number the team is now accountable to hit, so it climbs. The sprint review is attended by no stakeholders. The team ships to the same date the manager always had in mind.

The islanders did not fail for lack of effort or sincerity. They failed because they copied the surface without understanding the underlying system. Agile cargo culters fail the same way, they copied the rituals without the underlying system of inspection, adaptation, short feedback loops, and genuine authority to change course.

The architect's job at this rung is different from every rung below it. Rungs one through nine teach you the levers. This rung teaches you to look at a real team with real history in a real organization and ask: what combination of these levers, tuned how, against these specific constraints, will make good delivery the default behavior, not heroism, not compliance with a framework, but the path of least resistance?

That is the design problem. And like all design problems, it requires first understanding what you actually have.

What's Actually Happening.

The Two Failure Modes at Scale.

Teams fail at delivery in two broad ways, and they look completely different from the outside.

The first failure mode is no process, work starts everywhere, nothing finishes, nobody knows what anyone else is doing, priorities shift daily. This is obvious and everyone can see it. The fix is installing some structure: a backlog, a cadence, some shared gates. Rungs one through six are essentially the fix for this failure mode.

The second failure mode is the wrong process, executed faithfully, the calendar is full, every ceremony runs on time, the vocabulary is correct, and yet the team does not actually improve. Deadlines slip. Quality is inconsistent. The team is tired. Retros generate the same complaints every quarter. Nobody believes the burndown. This failure mode is much harder to diagnose because it looks like discipline and rigor from the outside. In fact it is theater.

The architect has to be able to tell these apart and respond differently to each.

Genuine Agility vs Cargo Cult Agile.

The diagnostic question is simple to state and hard to answer honestly: does the team actually learn and change?

Genuine agility is observable by outcomes. The team ships working software on a short cadence, short enough that real stakeholders can see it and react. When stakeholders react and the product direction needs to change, the team changes it. When the sprint retrospective surfaces a process problem, the team tries something different next sprint and then honestly assesses whether it helped. When flow breaks down, the team sees it in the data and removes the obstacle. The metrics exist to help the team, not to report upward.

Cargo cult agile is observable by the gap between ritual and outcome. Every ceremony runs. The points are tracked. The burndown is updated. But the team's direction is set by a roadmap that arrived from above and will not change regardless of what the sprint reviews surface. The retro has a format and a facilitator but the action items are never picked up because there is no mechanism for them to matter. The velocity is watched by management as a performance metric so it has been quietly inflated to look healthy. The DoD exists in a Confluence page and has no effect on what actually ships. The words are right; the feedback loops are broken.

The difference is not about which framework is installed. It is about whether the team has functioning feedback loops and genuine authority to use what those loops tell them. A team running no named framework at all can be genuinely agile. A team running textbook Scrum ceremony for ceremony can be pure cargo cult.

The Architect's Starting Point: Values and Constraints.

Before assembling any mix, the architect articulates two things.

Values are the first principles the process is trying to serve. These do not change across contexts. They are roughly: short feedback loops over long ones, working software over documentation of planned software, the ability to change course over lock in to early decisions, honest information over comfortable fictions. Every process decision should be traceable to one of these. If you cannot trace it, the decision is probably wrong.

Constraints are everything specific to this team in this organization that shapes what is actually feasible. Constraints include:
Size. A five person team can coordinate over lunch. A fifty person program cannot. Process that works for one will strangle the other.
Distribution. A co located team can rely on ambient communication, fast informal decisions, visual boards. A distributed team across time zones cannot. Everything informal has to be made explicit or it disappears.
Domain risk. Consumer software that ships weekly and gets user feedback immediately has a different risk profile than medical device firmware or financial infrastructure. Higher risk means higher cost of defects, which shifts the value of gates and checks.
Regulatory constraint. Some domains have mandated traceability, audit trails, or approval gates. These are not optional; the process has to incorporate them or the team will be in violation.
Team maturity. A team that has never worked iteratively needs more scaffolding than a team with five years of muscle memory. Installing advanced Kanban optimization on a team that does not yet have a shared DoD is backwards.

These constraints are not excuses to avoid agile values. They are inputs to the design. A regulated team can still have short feedback loops, they may just have a different definition of "done" that includes the regulatory step. A large program can still adapt, it may need explicit program level mechanisms that a small team doesn't. Constraints change the shape of the answer, not whether you pursue the values.

Assembling the Mix.

There is no universally correct process. There is only a mix that is right for a given team's constraints at a given moment in its maturity.

Here is how the rungs map to design levers:

Backlog discipline (Rungs 2, 4, 5): Every team needs a single ordered list of work, stories that name real value, acceptance criteria that define done, and a DoR that stops half baked work from entering. These are nearly universal. The variation is in how formal and explicit they need to be. A five person team working on a single product can manage their backlog informally with lightweight stories. A multi team program needs explicit prioritization governance, clear ownership of the product backlog, and stricter DoR because the cost of ambiguous work entering a sprint is multiplied across teams.

Cadence (Rung 3): The choice is between a fixed sprint timebox or continuous flow with explicit WIP limits (Rung 7). Sprints work well when work is reasonably homogeneous in size, when the team benefits from a forcing function to finish things, and when stakeholders want a predictable review cadence. Kanban style continuous flow works better when work items are highly variable in size, when requests come in continuously (support, platform, maintenance), or when the team is mature enough to manage flow without the sprint boundary as a scaffold. Many teams use a hybrid, a sprint cadence for feature work, a Kanban lane for bugs and interrupts.

Flow and WIP (Rung 7): WIP limits are almost always good regardless of which cadence you use. The question is how explicit to make them and at what granularity. A co located team might manage this informally through daily conversation. A distributed team needs it visible on the board so nobody loses track of how many things are in flight.

Gates (Rung 4): The DoD is non negotiable. Work that is not done done accumulates as a hidden liability. The specific contents of the DoD vary enormously by domain. A consumer web team's DoD might include "deployed to production and monitoring shows no spike." A medical device team's might include "reviewed, tested, traceability documented, and approved." The gate itself is always right; its contents are context specific.

Ceremony set (Rung 8): This is where the most design variation lives. The full Scrum ceremony set (planning, daily standup, review, retro, refinement) makes sense for teams that are co located or nearly so, doing product feature work in a steady sprint cadence. Distributed teams need more asynchronous coordination, written standups, async refinement comments, deliberate overlap time used for decisions rather than status. Smaller simpler teams can reduce ceremony substantially. Larger teams may need additional coordination ceremonies. The test is not "do we have the ceremonies the framework prescribes?" but "do we have the coordination we actually need and nothing more?"

Metrics (Rung 9): Flow metrics (cycle time, throughput, work item aging, CFD) over output proxies. Velocity as a capacity planning tool in the hands of the team, not a performance target for managers. Probabilistic forecasting instead of commitment theater. The moment metrics are used to rank or evaluate individuals, Goodhart's law kicks in and the measure stops being true.

The Process Must Evolve.

The mix that is right for the team today is wrong for the team in eighteen months. Teams change. Products mature. Organizations change. A team that needed heavy scaffolding when it was new and still learning iterative delivery needs that scaffolding stripped away as the behaviors become muscle memory, otherwise the scaffolding becomes bureaucracy. A team that worked fine at eight people needs explicit re design when it grows to thirty.

The architect builds in the mechanism for evolution: retrospectives that actually lead to changes, periodic explicit process reviews (not just sprint retros but "is this entire ceremony set still serving us?"), willingness to run experiments and honestly evaluate them. The process is itself an empirical system. You inspect it and adapt it just like you inspect the product and adapt it.

Diagnosing a Struggling Team.

When a team is failing, the visible symptoms are usually not the root cause. Here is a map of common symptoms to their actual causes.

Chronic overcommitment. Symptoms: sprint after sprint ends with unfinished work, the team is demoralized, nobody believes the plan. Root causes: pressure from outside the team to commit to more than is realistic, no mechanism to push back, velocity used as a target rather than a measurement, stories not truly estimated or sized, interrupts not accounted for in capacity. The fix is not "try harder", it is restoring team ownership of the sprint forecast, protecting capacity from interrupts, and removing the external pressure to over commit. You cannot fix overcommitment with discipline alone; you have to fix the incentive.

No DoD (work never truly finished). Symptoms: "done" stories come back as bugs, technical debt accumulates rapidly, the team feels like it is running to stand still. Root cause: shared definition of done does not exist or does not include the things that actually make software work. The fix is establishing and enforcing a real DoD, including the team in defining it so they own it, and accepting the short term slowdown that comes from actually meeting the standard.

Weaponized velocity. Symptoms: points grow sprint over sprint with no corresponding increase in real output; planning poker is theater because everyone knows what number is expected; the team pads estimates to look safe. Root cause: velocity is being used by management to evaluate team performance. The fix requires changing how velocity is used, not how it is measured, it has to become a team owned capacity signal again. This is an organizational incentive problem, not a technical one.

Meeting overload and no maker time. Symptoms: engineers complain they have no time to code; every day is fragmented by ceremonies; quality is low because nobody has deep focus time. Root cause: the ceremony set was designed without accounting for the cost of context switching for people doing technical work. The fix is redesigning the calendar so ceremonies cluster, protecting blocks of uninterrupted time, and questioning whether every ceremony is genuinely necessary at its current frequency.

Retros with no follow through. Symptoms: the same issues appear in retros quarter after quarter; the team has stopped believing retros matter; participation is low. Root cause: retro action items are not treated as real sprint work, they have no owner, no timebox, no spot in the backlog. The fix is making at least one retro action a real sprint item each sprint, assigning it an owner, and opening the next retro by asking what happened to last retro's action.

Horizontal slicing (nothing demoable). Symptoms: the sprint review has nothing to show; "we're 80% done with the data layer" is what gets said; stakeholders disengage. Root cause: stories were split horizontally into technical layers rather than vertically into thin end to end slices. The fix is going back to story splitting discipline, every sprint goal should produce something a non engineer can react to.

The visible symptom rarely is the root cause, trace each one to the incentive behind it before prescribing a fix.

Re Engineering Incentives.

This is the deepest and hardest part of the architect's job. The broken behavior is almost always the path of least resistance for someone. You will not fix it by asking people to behave differently; you have to change what the path of least resistance is.

If velocity is used as a performance target, developers will find it easier to inflate points than to push back on scope. You cannot fix this by telling developers to estimate honestly. You fix it by changing how velocity is used, taking it out of performance conversations, returning it to the team as a planning tool.

If the DoD requires extra work and nobody enforces it, the easiest path is to skip it. You cannot fix this by reminding people to follow the DoD. You fix it by making incomplete DoD visible (the story does not move to done; it blocks the sprint review from counting that work) so skipping it has a cost.

If retro action items have no mechanism to become real work, the easiest path is to ignore them. You cannot fix this by asking people to care more. You fix it by putting action items in the backlog where they compete for priority and are tracked like any other work.

Every chronic delivery problem has an incentive at its root. Find the incentive, change it, and the behavior changes without anyone having to choose heroism.

Trade offs Held Explicit.

Good process design does not eliminate trade offs. It makes them visible so decisions are conscious.

Predictability vs. adaptability. More ceremony and tighter planning produce more predictability in the short term but make it harder to change direction quickly. Less ceremony and more continuous flow allow faster adaptation but make forecasting harder. Where you sit on this spectrum depends on whether your stakeholders need reliable dates (often true in regulated or contracted environments) or reliable direction (more appropriate for product discovery).

Ceremony cost vs. coordination cost. Every ceremony has a cost in time, context switching, and attention. But removing ceremony does not eliminate the coordination need, it just makes it implicit, which means it gets handled informally and inconsistently, which is its own cost. The design question is: which coordination problems are real and recurrent, and what is the cheapest reliable mechanism for handling each?

Autonomy vs. alignment. Teams with high autonomy move faster locally but can drift from each other and from organizational direction. Teams with heavy alignment mechanisms stay coherent but move more slowly and feel less ownership. The right balance depends on how tightly coupled the work is across teams and how much organizational trust has been built.

These are not problems to solve. They are tensions to manage. The architect names them explicitly so the team understands why certain choices were made and can revisit them as constraints change.

The Inversion Principle.

The deepest principle in this rung, and the one that synthesizes everything below it, is this: process exists to serve the team's delivery, not the other way around.

The moment you hear "we can't change that, it's the Scrum process" or "we have to do this ceremony because that's how Scrum works," the inversion has happened. The team is now serving the process. The framework has become a law.

Frameworks are not laws. Scrum is a set of practices that have been found useful in many contexts, it is a starting template. Kanban is a set of principles and tools, also a template. XP is a collection of engineering practices, also a template. None of them are complete specifications for how your team should work. They are starting points to be adapted, not straitjackets to be worn.

Adaptation is not an excuse for laziness or for avoiding practices that feel uncomfortable. If the retro is uncomfortable because it surfaces real problems, that discomfort is valuable and you should not design it away. If the DoD feels slow because it requires real testing, that friction is the gate working. The question to ask when you want to adapt a practice is: "are we adapting this because it genuinely does not fit our context, or because it is hard and we want to skip the hard thing?" Honest answers to that question lead to genuine evolution. Dishonest ones lead to cargo cult agile dressed up as pragmatism.

Synthesis: Every Rung as a Lever.

At this rung, you can look back at the full ladder and see each rung not as a lesson but as a design lever:
Rung 1 gave you the core model: empirical process control, short loops, inspect and adapt. This is the value system that every subsequent decision should serve.
Rung 2 gave you backlog discipline: a single ordered list, value named stories, honest acceptance criteria. This is the input side of the system.
Rung 3 gave you the cadence: sprint planning, standup, review, retro, and the failure modes of each. This is the heartbeat.
Rung 4 gave you the gates: DoR and DoD. These are the quality controls on both ends of the flow.
Rung 5 gave you story splitting: vertical slices, real patterns for breaking down big work into shippable increments. This is how you keep the feedback loop short even for complex features.
Rung 6 gave you estimation and velocity: relative sizing, throughput based alternatives, and the gaming failure modes. This is the forecasting and capacity planning layer.
Rung 7 gave you flow thinking: WIP limits, pull systems, board reading, cycle time. This is the optimization layer once the basics are working.
Rung 8 gave you ceremony design: sync vs. async, matching coordination mode to team shape. This is the calendar architecture.
Rung 9 gave you honest metrics: flow metrics over output proxies, probabilistic forecasting, Goodhart's law. This is the measurement layer.

Rung 10 adds no new lever of its own, it's where every prior rung becomes a dial the architect tunes together, against one team's real constraints.

As the architect, you tune all of these simultaneously. You do not install them all at once and you do not assume any one of them is fixed. You diagnose which levers are broken, fix the incentive at the root, and watch what happens. Then you do it again.

The Workflow (Copy This).
Audit current delivery against outcomes, not ceremonies. Ignore the calendar. Ask: does the team ship working software regularly? Does the product change direction based on what is learned? Do retros lead to actual changes? Are metrics used by the team or reported to management? Write down what you observe, not what should be happening.
Name the constraints. Fill in the constraint template: size, distribution, domain risk, regulatory requirements, team maturity. Be honest. These are inputs, not excuses.
Identify the one or two biggest delivery failures. Pick the most painful broken loop. Is it overcommitment? No DoD? Weaponized velocity? Meeting overload? Horizontal slicing? Name the symptom, then name the root cause incentive beneath it.
Assemble the mix explicitly. For each lever (backlog, cadence, flow, gates, ceremonies, metrics), make a deliberate choice: what does this team need here, given the constraints? Write it down. Do not default to "standard Scrum", justify each element.
Make the trade offs visible. Name the predictability/adaptability trade off, the ceremony/coordination cost trade off, and the autonomy/alignment trade off as they apply to this team. State where you have landed and why.
Re engineer the failing incentive. For the biggest delivery failure you named, identify what behavior is currently the path of least resistance, design a change that makes the healthy behavior the easy path, and build in a way to see whether it worked.
Identify one cargo cult symptom to watch for. The one sign that tells you the team has started serving the process instead of the process serving the team.
Set an evolution checkpoint. Decide when you will re run this diagnosis, six months, after a major team change, after a doubling in size. The process is not final.

Produce the Artifact.

The architect's process blueprint. Fill this in for a real or hypothetical team.

Pitfalls.

Pitfall 1: Installing a framework wholesale
The tell: "We're doing Scrum" is the answer to every process question, regardless of whether Scrum fits this team's context. Planning poker for a two person team. Full ceremony set for a maintenance team with highly variable work. Nothing is questioned because the framework prescribes it.
Fix: Treat the framework as a starting template. Before keeping any practice, ask what coordination problem it solves and whether that problem is real for this team. Keep the practices that address real problems; drop or adapt the rest.

Pitfall 2: Cargo cult agile
The tell: All ceremonies run on schedule, all the right words are used, but the product does not change based on what is learned, retro action items disappear, and velocity is a management metric. The surface is correct; the feedback loops are broken.
Fix: Test each ceremony against its outcome, not its execution. Does sprint planning produce a realistic forecast the team owns? Does the retro produce changes that stick? If not, fix the feedback loop, not the ritual compliance.

Pitfall 3: One size fits all process
The tell: The same process is applied to a small product team, a large program, a regulated delivery team, and an internal tooling team because "it's company standard." Teams adapt unofficially and feel guilty about it.
Fix: Acknowledge explicitly that different teams need different mixes. Create a shared vocabulary and shared values, but allow ceremony sets to vary by team constraints. The standard should be the values and the outcomes, not the specific rituals.

Pitfall 4: Never evolving as the team changes
The tell: The same process the team adopted two years ago runs unchanged even though the team has doubled, the product has matured, and the engineers now have strong iterative habits. What was scaffolding has become bureaucracy.
Fix: Build in explicit process review checkpoints, not just sprint retros, but periodic whole process audits. Ask "does this still fit us?" with the same empirical rigor applied to the product.

Pitfall 5: Fixing symptoms instead of incentives
The tell: Velocity is inflating, so the team is told to estimate more carefully. Retros produce no action, so the facilitator tries harder. Overcommitment continues sprint after sprint, so the team is asked to be more realistic. Nothing changes.
Fix: For each chronic problem, trace back to the incentive: what behavior is currently the path of least resistance? Change the incentive. If velocity inflation is driven by management using it as a performance target, no amount of estimation coaching will fix it, only changing how velocity is used will.

Pitfall 6: The team serving the process
The tell: Engineers say "we have to do this because it's our process" with no understanding of why, and there is no mechanism to question it. The process has become an end in itself.
Fix: Every process element should be able to answer the question "what delivery problem does this solve?" If nobody can answer it, the element is a candidate for removal or redesign. Make the question safe to ask, the architect's most important cultural move is normalizing "why do we do this?"

Terms Used.
Agile values: The first principles underlying agile methods: working software, customer collaboration, responding to change, individuals and interactions, over their counterparts. The values that process decisions should trace to.
Cargo cult agile: Running the ceremonies and vocabulary of an agile framework without the underlying feedback loops, genuine authority to adapt, or actual inspection and adapt behavior. Ritual without the system.
Ceremony: A recurring structured meeting designed to serve a specific coordination or inspection purpose, sprint planning, standup, review, retrospective, refinement.
Command and control: A management mode in which direction is dictated from above and teams execute without authority to question or adapt. Often the hidden reality beneath agile theater.
Cycle time: The elapsed time from when work starts to when it is done. A key flow metric.
Definition of Done (DoD): The shared, explicit checklist of criteria a work item must meet before counting as complete. The output quality gate.
Definition of Ready (DoR): The shared, explicit checklist of criteria a story must meet before entering a sprint. The input quality gate.
Distributed team: A team whose members work from different locations, often across time zones. Requires making coordination explicit that co located teams handle informally.
Domain risk: The cost of defects in a given domain. High domain risk (medical, financial, safety critical) shifts the economics of quality gates and testing.
Empirical process control: Managing a process by inspecting real outcomes and adapting based on what is learned, rather than following a predetermined plan. The philosophical foundation of agile.
Flow: The movement of work through the delivery system from idea to done. Flow metrics (cycle time, throughput, WIP) measure how well work moves.
Flow efficiency: The ratio of active work time to total elapsed time. Low flow efficiency means work spends most of its time waiting, not being worked on.
Genuine agility: Agile as observable by outcomes: short feedback loops, course changes driven by learning, working software shipped regularly, honest metrics. Contrast with cargo cult agile.
Goodhart's law: When a measure becomes a target, it ceases to be a good measure. The principle behind why output metrics get gamed when used for performance evaluation.
Horizontal slice: Splitting a feature by technical layer (frontend alone, backend alone) rather than by thin end to end value. Produces work that cannot be demoed or shipped independently.
Incentive design: The deliberate shaping of a system so that the behaviors you want are the path of least resistance, not heroism.
Inspect and adapt: The core agile loop: observe a real result, assess it against intent, change the plan or process based on what was learned.
Iteration: A short fixed length cycle of work ending in a real, assessed result, the heartbeat of empirical delivery.
Kanban: A flow based delivery approach emphasizing WIP limits, pull systems, and continuous flow rather than fixed sprints.
Lead time: Total elapsed time from when a request is made to when it is delivered to the requester. Includes wait time.
Maker time (focus time): Blocks of uninterrupted time for technical work. Context switching and fragmented calendars destroy maker time and degrade quality.
Meeting overload: A state where ceremony time and coordination meetings consume enough of the calendar that engineers have insufficient time for deep technical work.
Overcommitment: Taking on more work in a sprint (or plan) than realistic capacity allows. Leads to predictable failure and erodes trust in planning.
Plan driven development: Delivering software by following a detailed predetermined plan, with requirements fixed up front and changes treated as exceptions.
Predictability vs. adaptability: A fundamental trade off in process design between reliable forecasting of dates and the ability to change direction based on new information.
Probabilistic forecasting: Using historical throughput distributions to generate a range of likely completion dates rather than a single point commitment.
Process adaptation: Deliberately changing how a team works based on what has been learned about what does and does not serve delivery. The meta level inspect and adapt.
Regulatory constraint: A legally or contractually mandated requirement on how work must be documented, reviewed, or approved. A hard constraint that process must accommodate.
Retrospective (retro): The ceremony where the team inspects its process and makes specific changes. Only effective if action items become real work with owners.
Scrum: A lightweight framework defining roles, events, and artifacts for iterative product delivery in fixed sprints. A starting template, not a law.
Sprint: A fixed length timebox (typically one or two weeks) in which the team completes a forecast of backlog items.
Story point: A unitless measure of relative size used in estimation. Useful as a team internal planning tool; dangerous when used as a performance metric.
Team maturity: How practiced a team is at iterative delivery. Determines how much scaffolding is needed versus how much structure becomes bureaucracy.
Throughput: The number of work items completed per unit of time. A key flow metric for forecasting.
Trade off: A conscious choice between two competing values where optimizing for one reduces the other. Good process design makes trade offs explicit rather than pretending they do not exist.
Velocity: The average story points completed per sprint. Useful for team internal capacity planning; harmful when used as a performance target.
Vertical slice: A thin end to end implementation of a feature that is shippable and demonstrable independently.
WIP limit (Work in progress limit): A constraint on the number of items allowed in a given stage of the workflow at once. Forces finishing before starting and prevents buildup of in flight work.
Working software: Software that runs, does what it is supposed to do, and can be evaluated by a real user. The primary measure of progress in agile delivery.

Going Deeper.

Read:
The Agile Manifesto and its twelve principles, not as a checklist but as a values document. Every principle has a corresponding failure mode when ignored. Read them asking "where does our team violate this today?"
"The Goal" by Eliyahu Goldratt, a novel about manufacturing constraints that maps directly onto software delivery bottlenecks. The Theory of Constraints is the intellectual ancestor of flow thinking in software.
"Accelerate" by Nicole Forsgren, Jez Humble, and Gene Kim, the research based case for which delivery practices actually predict organizational performance. Use it to ground process arguments in evidence rather than preference.
"An Elegant Puzzle" by Will Larson, engineering management in practice, including how to design team processes that scale across org changes.

Practice:
Pick one team you know or work with. Run the full diagnosis workflow from this lesson. Do not start with what should be happening, start with what you can observe. Write the blueprint. Share it with someone on the team and ask if it matches their experience.
Identify one ceremony on a team you work with and ask "what coordination problem does this solve?" If the answer is vague, that ceremony is a candidate for redesign or removal.
Find one chronic delivery problem on a real team and trace it all the way back to an incentive. Do not stop at "people don't prioritize it", ask why they don't, what they are incentivized to do instead, and what would have to change for the healthy behavior to be the path of least resistance.

Synthesis, this is the capstone:
Rung 10 is not a new topic. It is the same topic as rungs one through nine, seen from above. Every concept in the ladder, empirical process control, the backlog, cadence, gates, slicing, estimation, flow, ceremony design, metrics, is now a design lever in your hands. The master practitioner does not debate frameworks. They diagnose teams, identify the broken loops and misaligned incentives, assemble the right mix from the available levers, hold the trade offs explicit, and evolve the system as the team changes. The framework is a starting point. The team's delivery is the outcome. Everything else is in service of that.


Part 15. Dictionary.

Agile & Team Delivery Process, How Teams Actually Ship, Beyond the Framework, Dictionary.

Every term used across the ten rung ladder, defined in plain English so you can read any lesson without stopping to look things up.
NoEstimates: A stance (and hashtag community) that rejects story point estimation in favor of counting completed work items and using that count to forecast. The argument is that the cost of estimation exceeds its value, and that throughput history is a more honest forecast input than negotiated numbers.
Acceptance criteria: The specific, observable conditions that must be true for a user story to be considered complete. They are written before development begins, serve as the contract between product and engineering, and make "done" testable rather than subjective.
Action item: A concrete, assigned, time bounded commitment that comes out of a retrospective. An action item has an owner and a deadline; a vague intention ("we should communicate better") is not an action item.
Agile values: The four paired preferences stated in the Agile Manifesto, individuals and interactions over processes and tools; working software over comprehensive documentation; customer collaboration over contract negotiation; responding to change over following a plan. They describe what to prioritize when trade offs arise, not what to ignore entirely.
Anchoring: A cognitive bias in estimation where the first number heard pulls subsequent estimates toward it. In planning poker, anchoring is why cards are revealed simultaneously, so one person's guess doesn't set the psychological floor for everyone else.
Asynchronous collaboration: Work coordination that does not require participants to be present at the same time, written updates, recorded demos, comments in a shared doc. It preserves focus time and works across time zones but requires clear written communication norms.
Autonomy vs alignment: The tension between giving a team freedom to decide how they work (autonomy) and ensuring their decisions point in the same direction as the broader organization (alignment). Neither extreme works: full autonomy without alignment produces fragmentation; full alignment without autonomy produces micromanagement and slow decisions.
Backlog: The ordered list of all work a team might do, from which they pull items into active development. It is never fully exhausted, new items arrive continuously, and its value comes from being prioritized, not merely comprehensive.
Backlog refinement (grooming): The ongoing activity of reviewing, clarifying, estimating, and re ordering backlog items before they are pulled into a sprint. Refinement keeps the top of the backlog ready to work on without requiring a long planning session to figure out what a story means.
Board (task board): A visual representation of work items organized by status, typically columns like To Do, In Progress, Done. It makes the state of all active work visible at a glance and reveals flow problems like pileups or abandoned work.
Bottleneck: The stage in a workflow where work accumulates because that stage processes items more slowly than upstream stages feed them in. The bottleneck sets the throughput ceiling for the entire system; speeding up non bottleneck stages does not increase overall output.
Bug: A defect, a behavior the software exhibits that differs from the intended or specified behavior. Bugs are distinct from stories (new value) and tasks (supporting work), and tracking them separately helps a team see quality trends over time.
Burndown chart: A graph that shows remaining work (usually story points or item count) plotted against time within a sprint or release. When the burndown line falls faster than the ideal line, the team is ahead; when it flattens or rises, work is stalling or being added.
Cadence: The regular, predictable rhythm of a team's ceremonies, every two weeks, every Monday morning, every Friday afternoon. Cadence reduces coordination overhead because participants internalize the schedule and can plan around it without renegotiating each time.
Capacity: How much work a team can realistically complete in a given timebox, accounting for vacations, meetings, on call rotations, and other commitments that reduce available development time. Capacity is distinct from velocity: velocity is what the team historically delivers; capacity is what they have available this sprint.
Cargo cult agile: The practice of running agile ceremonies and using agile vocabulary without adopting the underlying values or empirical mindset, standups that are status reports to a manager, sprints that are just renamed two week waterfall phases, retrospectives that produce no real change. Named after cargo cults that replicated the form of something without understanding its function.
Ceremony: A scheduled, structured team event, planning, standup, review, retrospective. The word is neutral; ceremonies are valuable when they produce decisions or shared understanding, and wasteful when they are ritual without purpose.
Command and control: A management style in which a central authority makes decisions and issues directives for others to execute, with little autonomy delegated to those doing the work. It is effective when tasks are well understood and repetitive; it tends to slow teams down on uncertain, creative work.
Context switching: The cognitive cost of stopping one task and picking up another. Each switch requires reloading mental state, and research consistently shows it degrades the quality and speed of both tasks. High WIP almost always means high context switching.
Continuous flow: A delivery approach, associated with Kanban, where work items are pulled and completed one at a time as capacity opens, with no fixed length sprint boundary. It suits work that arrives unpredictably or that doesn't naturally batch into two week chunks.
Cumulative flow diagram (CFD): A stacked area chart that shows how many work items are in each stage of the workflow at each point in time. Widening bands indicate growing queues; a healthy CFD shows bands that stay roughly parallel as work flows smoothly from left to right.
Cycle time: The elapsed time from when a team begins actively working on an item to when it is delivered. Unlike lead time, cycle time excludes the wait before work starts. Shorter, more consistent cycle times are a sign of healthy flow.
Cycle time scatterplot: A chart that plots each completed work item as a dot at its cycle time. The scatter shows the distribution, most items cluster near the median, but outliers reveal items that got stuck. It is the foundation for probabilistic delivery forecasting.
Demo: The act of showing working software to stakeholders at the sprint review. A good demo uses the real product in realistic conditions; a slide deck describing what was built is not a demo.
Definition of Done: A shared, team level checklist of conditions every increment must meet before it counts as complete, tested, reviewed, deployed to the appropriate environment, documented, and so on. It prevents "done" from meaning different things to different people.
Definition of Ready: A shared checklist of conditions a story must meet before the team will pull it into a sprint, clear acceptance criteria, no unresolved dependencies, small enough to complete in one sprint. It stops half baked work from entering the sprint and wasting planning time.
Distributed team: A team whose members work in different physical locations, whether different offices, cities, or time zones. Distributed teams face coordination challenges that co located teams don't, and need explicit decisions about which ceremonies are synchronous, which are asynchronous, and how written communication replaces hallway conversation.
Domain risk: The uncertainty that comes from working in a problem space the team doesn't fully understand, unfamiliar regulations, new user behaviors, novel technical terrain. High domain risk argues for shorter cycles and more frequent validation rather than long up front plans.
Done done: Informal shorthand for work that meets the full Definition of Done and is genuinely shippable, not just code complete, not just merged, but tested, reviewed, and deployable. The double word signals that "done" has been diluted enough that teams need to emphasize the real standard.
Drift: The gradual, unnoticed divergence of a team's actual practices from what they agreed to do. Retros are the primary mechanism for catching and correcting drift before it becomes the new normal.
Edge case: An input, condition, or user behavior that falls at the boundary of normal operation, empty fields, maximum length strings, concurrent actions, network failure mid request. Edge cases are often where bugs live and where acceptance criteria need to be explicit.
Empirical process control: A management philosophy that bases decisions on observation of actual outcomes rather than up front predictions. The three pillars are transparency (making work visible), inspection (regularly examining results), and adaptation (changing course based on what you observe). Scrum is built on this philosophy.
Epic: A large body of work, a theme, a major feature, a multi sprint initiative, that is too big to be a single story and needs to be broken down before development begins. Epics are useful for planning horizons and roadmaps but are not directly deliverable.
Estimation: The act of forecasting how much effort, time, or complexity a work item requires. In agile contexts, estimation is usually relative (comparing items to each other) rather than absolute (predicting exact hours), and is treated as a planning input, not a commitment.
Estimation inflation: The tendency for story point estimates to creep upward over time, teams assign larger numbers to protect themselves from looking slow, or because past stories that overran anchor future estimates higher. Inflation makes velocity comparisons across time meaningless.
Extreme Programming (XP): An agile methodology focused on engineering practices, test driven development, pair programming, continuous integration, small releases, and refactoring. XP complements Scrum's process structure with concrete technical practices that keep code quality high under the pressure of short cycles.
Fake split: A story split that looks like decomposition but is actually a horizontal layer, "front end for login" and "back end for login" as separate stories. Fake splits do not each deliver independent user value and cannot be demoed or shipped separately.
Feedback loop: The mechanism by which the output of a system is fed back as input, allowing correction. In software delivery, a sprint review is a feedback loop between the team and stakeholders; a test suite is a feedback loop between a developer and the codebase. Shorter, tighter feedback loops reduce the cost of being wrong.
Flow: The movement of work through a system from inception to delivery. A team with good flow completes items steadily and predictably; poor flow looks like large batches, long waits, and unpredictable delivery times.
Flow efficiency: The ratio of active work time to total elapsed time for a work item. If an item spends two days being actively worked on but ten days in the workflow, flow efficiency is 20%. Most knowledge work systems have surprisingly low flow efficiency, work spends most of its time waiting, not being worked on.
Flow metrics: Measurements that describe how work moves through a system, cycle time, lead time, throughput, WIP, and flow efficiency. Flow metrics reveal systemic problems; they contrast with output proxies that count activity rather than value delivered.
Focus time (maker time): Uninterrupted blocks of time for deep, cognitively demanding work, writing code, designing a system, debugging a hard problem. Research on knowledge work consistently shows that focus time is disproportionately productive, and that meetings fragmented into short windows destroy it.
Framework: A structured set of roles, events, and artifacts that operationalizes a set of values. Scrum and SAFe are frameworks; agile is a set of values. Frameworks are means to an end, if the framework is producing worse outcomes than the problem it was meant to solve, adapt it.
Genuine agility: The actual ability to inspect real outcomes and change direction quickly, as opposed to merely performing agile ceremonies. A genuinely agile team ships working software frequently, learns from it, and adjusts course; a cargo cult agile team runs standups but can't change direction mid quarter.
Goodhart's law: "When a measure becomes a target, it ceases to be a good measure." In software delivery, once velocity becomes a performance target, teams game it by inflating estimates; once story count becomes a target, teams split stories artificially. The measure loses its signal.
Happy path: The scenario where everything goes as expected, the user enters valid input, the network is available, the payment succeeds. Acceptance criteria that cover only the happy path are incomplete; real users encounter failure conditions regularly.
Horizontal slice: A division of work along technical layers, "build the database schema," then "build the API," then "build the UI." Each horizontal slice is not shippable on its own; no layer delivers value to a user independently. Horizontal splits are the most common form of fake split.
Incentive design: The deliberate structuring of rewards and consequences to shape behavior. In agile contexts, misaligned incentives, rewarding velocity points, punishing missed sprint commitments, produce gaming rather than genuine improvement. Good incentive design rewards outcomes, not activity.
Increment: The sum of all completed work at the end of a sprint, the latest version of the product that meets the Definition of Done. The increment must be usable and potentially shippable regardless of whether the team decides to release it.
Independently shippable: A property of a well split story, it can be deployed and provide value to users without requiring another story to be completed first. If two stories must always be released together, they are probably one story or one story was horizontally split.
Inspect and adapt: The core empirical loop, regularly examine what is actually happening (inspect), then change behavior based on what you find (adapt). Every agile ceremony is a structured opportunity to inspect and adapt something: the sprint review inspects the product; the retrospective inspects the process.
Invisible work: Work that is real but not represented on the board, answering questions, reviewing PRs, on call interruptions, addressing production incidents. Invisible work consumes capacity without appearing in velocity, making forecasts unreliable and teams look slower than they are.
Iteration: A fixed length work cycle in which a team plans, builds, and reviews a slice of work. The purpose of iteration is not to impose artificial deadlines but to create regular forcing functions for feedback, integration, and course correction.
Kanban: A workflow management method that visualizes work on a board, limits work in progress, and focuses on continuous flow rather than fixed length sprints. Kanban originated in manufacturing (Toyota Production System) and emphasizes pulling work only when capacity is available.
Lead time: The elapsed time from when a work item is requested (or enters the backlog) to when it is delivered. Lead time includes wait time, which cycle time excludes. Stakeholders and customers usually care about lead time; teams often focus on cycle time.
Meeting overload: A condition where the volume of scheduled meetings leaves insufficient focus time for actual development work. It is a common failure mode on teams that mistake coordination activity for delivery progress.
Overcommitment: Taking on more work in a sprint than the team's capacity supports. Overcommitment feels ambitious but consistently produces incomplete work, quality shortcuts, and burnout. It is distinct from stretch goals, which are acknowledged as uncertain.
Output proxy: A metric that measures activity rather than value, story points completed, lines of code written, tickets closed. Output proxies are easy to measure and easy to game, and they tend to crowd out harder to measure outcomes like user value delivered or quality improved.
Plan driven development: An approach that invests heavily in up front requirements, design, and scheduling, then executes against the plan. It works well when requirements are stable and the problem is well understood; it breaks down when requirements change or the solution space is uncertain.
Planning poker: An estimation technique in which each team member privately selects a card representing their effort estimate, then all cards are revealed simultaneously. Simultaneous reveal prevents anchoring; outliers trigger discussion that surfaces assumptions and risks.
Predictability vs adaptability: The core tension in delivery process design. Predictability, knowing what will be done and when, requires stability and advance commitment. Adaptability, being able to change direction, requires slack and short commitments. Teams and organizations must consciously choose where on this spectrum they need to operate.
Prioritization: The act of ordering backlog items by value, risk, cost, or strategic importance so that the most important work is done first. Prioritization is a product discipline; a backlog without genuine prioritization is just a list.
Probabilistic forecasting: Using historical throughput or cycle time data and statistical methods (often Monte Carlo simulation) to answer questions like "how likely is it that we finish these ten stories in the next six weeks?" rather than giving a single deterministic date. It communicates uncertainty honestly.
Process adaptation: The deliberate modification of how a team works, its ceremonies, tools, agreements, or workflow, based on what they've learned about what is and isn't serving them. Process adaptation is the whole point of the retrospective and the hallmark of genuine agility.
Product backlog: The master ordered list of all work considered for a product, features, bugs, technical improvements, research spikes. Owned by the product owner, the product backlog is the single source of truth for what the team might work on.
Pull system: A workflow where workers take the next item when they have capacity, rather than having work assigned or pushed to them. Pull systems naturally limit WIP because no one picks up new work until they finish what they have.
Quality gate: A defined checkpoint that work must pass before moving to the next stage. Definition of Ready and Definition of Done are the two most important quality gates in Scrum; CI/CD pipelines implement automated quality gates in the delivery pipeline.
Reference story: A previously completed story that a team uses as a benchmark when estimating new work. "This new story feels about the same size as the login page story we built last quarter, which we called a 3." Reference stories anchor relative sizing in shared experience rather than abstract numbers.
Relative sizing: Estimating work by comparing items to each other rather than assigning absolute time values. "This story is about twice as complex as that one" is a relative size claim. Relative sizing is faster and more consistent than hour based estimation for uncertain work.
Retrospective: A ceremony at the end of each sprint in which the team examines their process and relationships, what went well, what didn't, and what one or two things they will change next sprint. It is the team's primary tool for self improvement and catching drift.
Reversibility: The degree to which a decision or action can be undone if it turns out to be wrong. Reversible decisions should be made quickly and cheaply; irreversible decisions warrant more deliberation. In story splitting, preferring reversible increments reduces the cost of learning that a direction was wrong.
SDLC (Software Development Lifecycle): The end to end process by which software is conceived, developed, tested, deployed, and maintained. Different SDLCs, waterfall, iterative, agile, continuous delivery, make different trade offs about when requirements are locked, when testing happens, and how frequently software is released.
Scrum: An agile framework structured around fixed length sprints, three roles (product owner, scrum master, development team), and four ceremonies (sprint planning, daily scrum, sprint review, retrospective). Scrum is one of the most widely adopted agile frameworks and is built explicitly on empirical process control.
Spike: A time boxed research or investigation task whose output is knowledge rather than shippable software. A spike is appropriate when a team needs to explore a technical approach or clarify requirements before they can meaningfully estimate or implement a story.
Sprint: A fixed length timebox, typically one to four weeks, during which the team builds a potentially shippable increment. The sprint provides a forcing function for integration, feedback, and planning.
Sprint backlog: The subset of the product backlog the team has committed (or forecasted) to complete during a sprint, plus the tasks required to build it. The sprint backlog is owned by the development team and changes only within the sprint's rules.
Sprint goal: A single, concise statement of the purpose of the sprint, what problem the team is solving or what outcome they are working toward. The sprint goal aligns the team when individual stories need to be adjusted mid sprint and provides a success criterion beyond "did we close all the tickets."
Sprint planning: The ceremony that opens a sprint, during which the team selects work from the product backlog, clarifies acceptance criteria, sets a sprint goal, and agrees on a forecast of what they can complete. Good planning is a conversation, not a list of assignments.
Sprint review: The ceremony at the end of a sprint in which the team demonstrates the completed increment to stakeholders and collects feedback. The sprint review is an inspect and adapt event for the product; its output often reshapes the product backlog.
Story point: A unit of relative effort used to size user stories. Story points are dimensionless, they represent relative complexity, effort, and risk compared to other stories, not hours. Their value is in enabling relative comparison and tracking velocity, not in translating to calendar time.
Story splitting: The practice of breaking a large user story into smaller stories that each independently deliver user value. Splitting is a skill because most naive splits are horizontal (by layer) rather than vertical (by behavior), and horizontal splits don't deliver value independently.
Splitting pattern: A named technique for splitting stories vertically, by workflow step, by data type, by happy path then edge case, by CRUD operation, by user role, and so on. Having a vocabulary of patterns makes splitting faster and less ad hoc.
Synchronous collaboration: Work coordination that requires participants to be present at the same time, a meeting, a live pairing session, a call. Synchronous work enables rapid back and forth and relationship building but consumes shared calendar time and is harder to scale across time zones.
Task: A unit of technical work that contributes to completing a user story, "write the migration script," "add the API endpoint," "update the UI component." Tasks have no independent user value; they exist only in service of a story.
Team maturity: The degree to which a team has internalized shared values, built trust, established working agreements, and developed the habits and skills needed to self organize effectively. More mature teams need less prescriptive process; less mature teams often benefit from more explicit structure while they build the underlying capabilities.
Throughput forecasting: Using the number of work items a team completes per period (throughput), rather than estimated points, to project how much work will be done by a given date. It treats the team as a system with a measurable rate rather than relying on pre hoc estimates.
Timebox: A fixed maximum duration for an activity. Timeboxes create a forcing function, work must fit within the box, not the other way around. Sprint planning has a timebox; so does the sprint itself. Respecting timeboxes is harder than it sounds and is a discipline in itself.
Trade off: A choice between two or more options that each offer something valuable at the cost of something else. Most process decisions are trade offs, more synchronous ceremonies improve alignment but cost focus time; shorter sprints increase feedback frequency but increase planning overhead.
User story: A lightweight description of a desired outcome written from the perspective of a user: "As a role, I want action so that benefit." A user story is not a specification; it is a placeholder for a conversation. Its acceptance criteria are where the specification lives.
Value statement: The "so that benefit " clause of a user story, the reason the feature matters to the user or the business. Teams that omit the value statement often build features that satisfy the letter of the request while missing the point.
Vanity metric: A metric that looks impressive but doesn't track outcomes that matter, total registered users without retention data, story points delivered without customer impact, bug count without severity context. Vanity metrics make teams feel good or bad without giving them actionable information.
Velocity: The average number of story points a team completes per sprint, measured over several recent sprints. Velocity is a capacity planning input, not a performance score. It is meaningful only within a single team using consistent sizing over time; comparing velocity across teams is misleading.
Vertical slice: A story or increment that cuts through all technical layers of the application to deliver a thin but complete end to end behavior. A vertical slice is independently demonstrable and deployable. The goal of story splitting is always to produce vertical slices.
Waterfall: A plan driven SDLC in which phases, requirements, design, implementation, testing, deployment, are completed sequentially, with each phase signed off before the next begins. Waterfall is well suited to projects with stable, well understood requirements; it fails when requirements change after a phase is locked.
WIP limit: A rule that caps the number of work items allowed in a given workflow stage at any time. WIP limits force the team to finish work before starting new work, expose bottlenecks, and prevent the 90% done pile from growing.
Work item aging: The length of time a work item has been in its current workflow stage without progressing. Aging reports surface items that are quietly stuck, not blocked in any visible way, just not moving. High aging is a leading indicator of flow problems.
Work in progress (WIP): All work that has been started but not yet completed. High WIP is the primary cause of long cycle times, context switching, and unpredictable delivery. "Stop starting, start finishing" is the WIP limit mantra.
Working software: The primary measure of progress in agile development, software that runs, meets acceptance criteria, and delivers real value to users. Documentation, plans, meeting notes, and slide decks are not working software. The emphasis on working software over comprehensive documentation does not mean documentation is worthless; it means working software is the ground truth.
90% done pile: Informal name for the accumulation of work items that are mostly complete but not finished, waiting for review, waiting for a dependency, waiting for someone to get back to them. Items in the 90% done pile tie up WIP and generate risk because they are not yet delivering value but are consuming attention.
