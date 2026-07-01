# Agile & Team Delivery Process — How Teams Actually Ship, Beyond the Framework — Dictionary

Every term used across the ten-rung ladder, defined in plain English so you can read any lesson without stopping to look things up.

---

- **#NoEstimates**: A stance (and hashtag community) that rejects story-point estimation in favor of counting completed work items and using that count to forecast. The argument is that the cost of estimation exceeds its value, and that throughput history is a more honest forecast input than negotiated numbers.

- **Acceptance criteria**: The specific, observable conditions that must be true for a user story to be considered complete. They are written before development begins, serve as the contract between product and engineering, and make "done" testable rather than subjective.

- **Action item**: A concrete, assigned, time-bounded commitment that comes out of a retrospective. An action item has an owner and a deadline; a vague intention ("we should communicate better") is not an action item.

- **Agile values**: The four paired preferences stated in the Agile Manifesto — individuals and interactions over processes and tools; working software over comprehensive documentation; customer collaboration over contract negotiation; responding to change over following a plan. They describe what to prioritize when trade-offs arise, not what to ignore entirely.

- **Anchoring**: A cognitive bias in estimation where the first number heard pulls subsequent estimates toward it. In planning poker, anchoring is why cards are revealed simultaneously — so one person's guess doesn't set the psychological floor for everyone else.

- **Asynchronous collaboration**: Work coordination that does not require participants to be present at the same time — written updates, recorded demos, comments in a shared doc. It preserves focus time and works across time zones but requires clear written communication norms.

- **Autonomy vs alignment**: The tension between giving a team freedom to decide how they work (autonomy) and ensuring their decisions point in the same direction as the broader organization (alignment). Neither extreme works: full autonomy without alignment produces fragmentation; full alignment without autonomy produces micromanagement and slow decisions.

- **Backlog**: The ordered list of all work a team might do, from which they pull items into active development. It is never fully exhausted — new items arrive continuously — and its value comes from being prioritized, not merely comprehensive.

- **Backlog refinement (grooming)**: The ongoing activity of reviewing, clarifying, estimating, and re-ordering backlog items before they are pulled into a sprint. Refinement keeps the top of the backlog ready to work on without requiring a long planning session to figure out what a story means.

- **Board (task board)**: A visual representation of work items organized by status — typically columns like To Do, In Progress, Done. It makes the state of all active work visible at a glance and reveals flow problems like pileups or abandoned work.

- **Bottleneck**: The stage in a workflow where work accumulates because that stage processes items more slowly than upstream stages feed them in. The bottleneck sets the throughput ceiling for the entire system; speeding up non-bottleneck stages does not increase overall output.

- **Bug**: A defect — a behavior the software exhibits that differs from the intended or specified behavior. Bugs are distinct from stories (new value) and tasks (supporting work), and tracking them separately helps a team see quality trends over time.

- **Burndown chart**: A graph that shows remaining work (usually story points or item count) plotted against time within a sprint or release. When the burndown line falls faster than the ideal line, the team is ahead; when it flattens or rises, work is stalling or being added.

- **Cadence**: The regular, predictable rhythm of a team's ceremonies — every two weeks, every Monday morning, every Friday afternoon. Cadence reduces coordination overhead because participants internalize the schedule and can plan around it without renegotiating each time.

- **Capacity**: How much work a team can realistically complete in a given timebox, accounting for vacations, meetings, on-call rotations, and other commitments that reduce available development time. Capacity is distinct from velocity: velocity is what the team historically delivers; capacity is what they have available this sprint.

- **Cargo-cult agile**: The practice of running agile ceremonies and using agile vocabulary without adopting the underlying values or empirical mindset — standups that are status reports to a manager, sprints that are just renamed two-week waterfall phases, retrospectives that produce no real change. Named after cargo cults that replicated the form of something without understanding its function.

- **Ceremony**: A scheduled, structured team event — planning, standup, review, retrospective. The word is neutral; ceremonies are valuable when they produce decisions or shared understanding, and wasteful when they are ritual without purpose.

- **Command-and-control**: A management style in which a central authority makes decisions and issues directives for others to execute, with little autonomy delegated to those doing the work. It is effective when tasks are well-understood and repetitive; it tends to slow teams down on uncertain, creative work.

- **Context-switching**: The cognitive cost of stopping one task and picking up another. Each switch requires reloading mental state, and research consistently shows it degrades the quality and speed of both tasks. High WIP almost always means high context-switching.

- **Continuous flow**: A delivery approach, associated with Kanban, where work items are pulled and completed one at a time as capacity opens, with no fixed-length sprint boundary. It suits work that arrives unpredictably or that doesn't naturally batch into two-week chunks.

- **Cumulative flow diagram (CFD)**: A stacked area chart that shows how many work items are in each stage of the workflow at each point in time. Widening bands indicate growing queues; a healthy CFD shows bands that stay roughly parallel as work flows smoothly from left to right.

- **Cycle time**: The elapsed time from when a team begins actively working on an item to when it is delivered. Unlike lead time, cycle time excludes the wait before work starts. Shorter, more consistent cycle times are a sign of healthy flow.

- **Cycle-time scatterplot**: A chart that plots each completed work item as a dot at its cycle time. The scatter shows the distribution — most items cluster near the median, but outliers reveal items that got stuck. It is the foundation for probabilistic delivery forecasting.

- **Demo**: The act of showing working software to stakeholders at the sprint review. A good demo uses the real product in realistic conditions; a slide deck describing what was built is not a demo.

- **Definition of Done**: A shared, team-level checklist of conditions every increment must meet before it counts as complete — tested, reviewed, deployed to the appropriate environment, documented, and so on. It prevents "done" from meaning different things to different people.

- **Definition of Ready**: A shared checklist of conditions a story must meet before the team will pull it into a sprint — clear acceptance criteria, no unresolved dependencies, small enough to complete in one sprint. It stops half-baked work from entering the sprint and wasting planning time.

- **Distributed team**: A team whose members work in different physical locations, whether different offices, cities, or time zones. Distributed teams face coordination challenges that co-located teams don't, and need explicit decisions about which ceremonies are synchronous, which are asynchronous, and how written communication replaces hallway conversation.

- **Domain risk**: The uncertainty that comes from working in a problem space the team doesn't fully understand — unfamiliar regulations, new user behaviors, novel technical terrain. High domain risk argues for shorter cycles and more frequent validation rather than long up-front plans.

- **Done-done**: Informal shorthand for work that meets the full Definition of Done and is genuinely shippable — not just code-complete, not just merged, but tested, reviewed, and deployable. The double word signals that "done" has been diluted enough that teams need to emphasize the real standard.

- **Drift**: The gradual, unnoticed divergence of a team's actual practices from what they agreed to do. Retros are the primary mechanism for catching and correcting drift before it becomes the new normal.

- **Edge case**: An input, condition, or user behavior that falls at the boundary of normal operation — empty fields, maximum-length strings, concurrent actions, network failure mid-request. Edge cases are often where bugs live and where acceptance criteria need to be explicit.

- **Empirical process control**: A management philosophy that bases decisions on observation of actual outcomes rather than up-front predictions. The three pillars are transparency (making work visible), inspection (regularly examining results), and adaptation (changing course based on what you observe). Scrum is built on this philosophy.

- **Epic**: A large body of work — a theme, a major feature, a multi-sprint initiative — that is too big to be a single story and needs to be broken down before development begins. Epics are useful for planning horizons and roadmaps but are not directly deliverable.

- **Estimation**: The act of forecasting how much effort, time, or complexity a work item requires. In agile contexts, estimation is usually relative (comparing items to each other) rather than absolute (predicting exact hours), and is treated as a planning input, not a commitment.

- **Estimation inflation**: The tendency for story-point estimates to creep upward over time — teams assign larger numbers to protect themselves from looking slow, or because past stories that overran anchor future estimates higher. Inflation makes velocity comparisons across time meaningless.

- **Extreme Programming (XP)**: An agile methodology focused on engineering practices — test-driven development, pair programming, continuous integration, small releases, and refactoring. XP complements Scrum's process structure with concrete technical practices that keep code quality high under the pressure of short cycles.

- **Fake split**: A story split that looks like decomposition but is actually a horizontal layer — "front end for login" and "back end for login" as separate stories. Fake splits do not each deliver independent user value and cannot be demoed or shipped separately.

- **Feedback loop**: The mechanism by which the output of a system is fed back as input, allowing correction. In software delivery, a sprint review is a feedback loop between the team and stakeholders; a test suite is a feedback loop between a developer and the codebase. Shorter, tighter feedback loops reduce the cost of being wrong.

- **Flow**: The movement of work through a system from inception to delivery. A team with good flow completes items steadily and predictably; poor flow looks like large batches, long waits, and unpredictable delivery times.

- **Flow efficiency**: The ratio of active work time to total elapsed time for a work item. If an item spends two days being actively worked on but ten days in the workflow, flow efficiency is 20%. Most knowledge-work systems have surprisingly low flow efficiency — work spends most of its time waiting, not being worked on.

- **Flow metrics**: Measurements that describe how work moves through a system — cycle time, lead time, throughput, WIP, and flow efficiency. Flow metrics reveal systemic problems; they contrast with output proxies that count activity rather than value delivered.

- **Focus time (maker time)**: Uninterrupted blocks of time for deep, cognitively demanding work — writing code, designing a system, debugging a hard problem. Research on knowledge work consistently shows that focus time is disproportionately productive, and that meetings fragmented into short windows destroy it.

- **Framework**: A structured set of roles, events, and artifacts that operationalizes a set of values. Scrum and SAFe are frameworks; agile is a set of values. Frameworks are means to an end — if the framework is producing worse outcomes than the problem it was meant to solve, adapt it.

- **Genuine agility**: The actual ability to inspect real outcomes and change direction quickly, as opposed to merely performing agile ceremonies. A genuinely agile team ships working software frequently, learns from it, and adjusts course; a cargo-cult agile team runs standups but can't change direction mid-quarter.

- **Goodhart's law**: "When a measure becomes a target, it ceases to be a good measure." In software delivery, once velocity becomes a performance target, teams game it by inflating estimates; once story count becomes a target, teams split stories artificially. The measure loses its signal.

- **Happy path**: The scenario where everything goes as expected — the user enters valid input, the network is available, the payment succeeds. Acceptance criteria that cover only the happy path are incomplete; real users encounter failure conditions regularly.

- **Horizontal slice**: A division of work along technical layers — "build the database schema," then "build the API," then "build the UI." Each horizontal slice is not shippable on its own; no layer delivers value to a user independently. Horizontal splits are the most common form of fake split.

- **Incentive design**: The deliberate structuring of rewards and consequences to shape behavior. In agile contexts, misaligned incentives — rewarding velocity points, punishing missed sprint commitments — produce gaming rather than genuine improvement. Good incentive design rewards outcomes, not activity.

- **Increment**: The sum of all completed work at the end of a sprint — the latest version of the product that meets the Definition of Done. The increment must be usable and potentially shippable regardless of whether the team decides to release it.

- **Independently shippable**: A property of a well-split story — it can be deployed and provide value to users without requiring another story to be completed first. If two stories must always be released together, they are probably one story or one story was horizontally split.

- **Inspect and adapt**: The core empirical loop — regularly examine what is actually happening (inspect), then change behavior based on what you find (adapt). Every agile ceremony is a structured opportunity to inspect and adapt something: the sprint review inspects the product; the retrospective inspects the process.

- **Invisible work**: Work that is real but not represented on the board — answering questions, reviewing PRs, on-call interruptions, addressing production incidents. Invisible work consumes capacity without appearing in velocity, making forecasts unreliable and teams look slower than they are.

- **Iteration**: A fixed-length work cycle in which a team plans, builds, and reviews a slice of work. The purpose of iteration is not to impose artificial deadlines but to create regular forcing functions for feedback, integration, and course correction.

- **Kanban**: A workflow management method that visualizes work on a board, limits work in progress, and focuses on continuous flow rather than fixed-length sprints. Kanban originated in manufacturing (Toyota Production System) and emphasizes pulling work only when capacity is available.

- **Lead time**: The elapsed time from when a work item is requested (or enters the backlog) to when it is delivered. Lead time includes wait time, which cycle time excludes. Stakeholders and customers usually care about lead time; teams often focus on cycle time.

- **Meeting overload**: A condition where the volume of scheduled meetings leaves insufficient focus time for actual development work. It is a common failure mode on teams that mistake coordination activity for delivery progress.

- **Overcommitment**: Taking on more work in a sprint than the team's capacity supports. Overcommitment feels ambitious but consistently produces incomplete work, quality shortcuts, and burnout. It is distinct from stretch goals, which are acknowledged as uncertain.

- **Output proxy**: A metric that measures activity rather than value — story points completed, lines of code written, tickets closed. Output proxies are easy to measure and easy to game, and they tend to crowd out harder-to-measure outcomes like user value delivered or quality improved.

- **Plan-driven development**: An approach that invests heavily in up-front requirements, design, and scheduling, then executes against the plan. It works well when requirements are stable and the problem is well-understood; it breaks down when requirements change or the solution space is uncertain.

- **Planning poker**: An estimation technique in which each team member privately selects a card representing their effort estimate, then all cards are revealed simultaneously. Simultaneous reveal prevents anchoring; outliers trigger discussion that surfaces assumptions and risks.

- **Predictability vs adaptability**: The core tension in delivery process design. Predictability — knowing what will be done and when — requires stability and advance commitment. Adaptability — being able to change direction — requires slack and short commitments. Teams and organizations must consciously choose where on this spectrum they need to operate.

- **Prioritization**: The act of ordering backlog items by value, risk, cost, or strategic importance so that the most important work is done first. Prioritization is a product discipline; a backlog without genuine prioritization is just a list.

- **Probabilistic forecasting**: Using historical throughput or cycle-time data and statistical methods (often Monte Carlo simulation) to answer questions like "how likely is it that we finish these ten stories in the next six weeks?" rather than giving a single deterministic date. It communicates uncertainty honestly.

- **Process adaptation**: The deliberate modification of how a team works — its ceremonies, tools, agreements, or workflow — based on what they've learned about what is and isn't serving them. Process adaptation is the whole point of the retrospective and the hallmark of genuine agility.

- **Product backlog**: The master ordered list of all work considered for a product — features, bugs, technical improvements, research spikes. Owned by the product owner, the product backlog is the single source of truth for what the team might work on.

- **Pull system**: A workflow where workers take the next item when they have capacity, rather than having work assigned or pushed to them. Pull systems naturally limit WIP because no one picks up new work until they finish what they have.

- **Quality gate**: A defined checkpoint that work must pass before moving to the next stage. Definition of Ready and Definition of Done are the two most important quality gates in Scrum; CI/CD pipelines implement automated quality gates in the delivery pipeline.

- **Reference story**: A previously completed story that a team uses as a benchmark when estimating new work. "This new story feels about the same size as the login page story we built last quarter, which we called a 3." Reference stories anchor relative sizing in shared experience rather than abstract numbers.

- **Relative sizing**: Estimating work by comparing items to each other rather than assigning absolute time values. "This story is about twice as complex as that one" is a relative size claim. Relative sizing is faster and more consistent than hour-based estimation for uncertain work.

- **Retrospective**: A ceremony at the end of each sprint in which the team examines their process and relationships — what went well, what didn't, and what one or two things they will change next sprint. It is the team's primary tool for self-improvement and catching drift.

- **Reversibility**: The degree to which a decision or action can be undone if it turns out to be wrong. Reversible decisions should be made quickly and cheaply; irreversible decisions warrant more deliberation. In story splitting, preferring reversible increments reduces the cost of learning that a direction was wrong.

- **SDLC (Software Development Lifecycle)**: The end-to-end process by which software is conceived, developed, tested, deployed, and maintained. Different SDLCs — waterfall, iterative, agile, continuous delivery — make different trade-offs about when requirements are locked, when testing happens, and how frequently software is released.

- **Scrum**: An agile framework structured around fixed-length sprints, three roles (product owner, scrum master, development team), and four ceremonies (sprint planning, daily scrum, sprint review, retrospective). Scrum is one of the most widely adopted agile frameworks and is built explicitly on empirical process control.

- **Spike**: A time-boxed research or investigation task whose output is knowledge rather than shippable software. A spike is appropriate when a team needs to explore a technical approach or clarify requirements before they can meaningfully estimate or implement a story.

- **Sprint**: A fixed-length timebox — typically one to four weeks — during which the team builds a potentially shippable increment. The sprint provides a forcing function for integration, feedback, and planning.

- **Sprint backlog**: The subset of the product backlog the team has committed (or forecasted) to complete during a sprint, plus the tasks required to build it. The sprint backlog is owned by the development team and changes only within the sprint's rules.

- **Sprint goal**: A single, concise statement of the purpose of the sprint — what problem the team is solving or what outcome they are working toward. The sprint goal aligns the team when individual stories need to be adjusted mid-sprint and provides a success criterion beyond "did we close all the tickets."

- **Sprint planning**: The ceremony that opens a sprint, during which the team selects work from the product backlog, clarifies acceptance criteria, sets a sprint goal, and agrees on a forecast of what they can complete. Good planning is a conversation, not a list of assignments.

- **Sprint review**: The ceremony at the end of a sprint in which the team demonstrates the completed increment to stakeholders and collects feedback. The sprint review is an inspect-and-adapt event for the product; its output often reshapes the product backlog.

- **Story point**: A unit of relative effort used to size user stories. Story points are dimensionless — they represent relative complexity, effort, and risk compared to other stories, not hours. Their value is in enabling relative comparison and tracking velocity, not in translating to calendar time.

- **Story splitting**: The practice of breaking a large user story into smaller stories that each independently deliver user value. Splitting is a skill because most naive splits are horizontal (by layer) rather than vertical (by behavior), and horizontal splits don't deliver value independently.

- **Splitting pattern**: A named technique for splitting stories vertically — by workflow step, by data type, by happy-path-then-edge-case, by CRUD operation, by user role, and so on. Having a vocabulary of patterns makes splitting faster and less ad hoc.

- **Synchronous collaboration**: Work coordination that requires participants to be present at the same time — a meeting, a live pairing session, a call. Synchronous work enables rapid back-and-forth and relationship-building but consumes shared calendar time and is harder to scale across time zones.

- **Task**: A unit of technical work that contributes to completing a user story — "write the migration script," "add the API endpoint," "update the UI component." Tasks have no independent user value; they exist only in service of a story.

- **Team maturity**: The degree to which a team has internalized shared values, built trust, established working agreements, and developed the habits and skills needed to self-organize effectively. More mature teams need less prescriptive process; less mature teams often benefit from more explicit structure while they build the underlying capabilities.

- **Throughput forecasting**: Using the number of work items a team completes per period (throughput) — rather than estimated points — to project how much work will be done by a given date. It treats the team as a system with a measurable rate rather than relying on pre-hoc estimates.

- **Timebox**: A fixed maximum duration for an activity. Timeboxes create a forcing function — work must fit within the box, not the other way around. Sprint planning has a timebox; so does the sprint itself. Respecting timeboxes is harder than it sounds and is a discipline in itself.

- **Trade-off**: A choice between two or more options that each offer something valuable at the cost of something else. Most process decisions are trade-offs — more synchronous ceremonies improve alignment but cost focus time; shorter sprints increase feedback frequency but increase planning overhead.

- **User story**: A lightweight description of a desired outcome written from the perspective of a user: "As a [role], I want [action] so that [benefit]." A user story is not a specification; it is a placeholder for a conversation. Its acceptance criteria are where the specification lives.

- **Value statement**: The "so that [benefit]" clause of a user story — the reason the feature matters to the user or the business. Teams that omit the value statement often build features that satisfy the letter of the request while missing the point.

- **Vanity metric**: A metric that looks impressive but doesn't track outcomes that matter — total registered users without retention data, story points delivered without customer impact, bug count without severity context. Vanity metrics make teams feel good or bad without giving them actionable information.

- **Velocity**: The average number of story points a team completes per sprint, measured over several recent sprints. Velocity is a capacity-planning input, not a performance score. It is meaningful only within a single team using consistent sizing over time; comparing velocity across teams is misleading.

- **Vertical slice**: A story or increment that cuts through all technical layers of the application to deliver a thin but complete end-to-end behavior. A vertical slice is independently demonstrable and deployable. The goal of story splitting is always to produce vertical slices.

- **Waterfall**: A plan-driven SDLC in which phases — requirements, design, implementation, testing, deployment — are completed sequentially, with each phase signed off before the next begins. Waterfall is well-suited to projects with stable, well-understood requirements; it fails when requirements change after a phase is locked.

- **WIP limit**: A rule that caps the number of work items allowed in a given workflow stage at any time. WIP limits force the team to finish work before starting new work, expose bottlenecks, and prevent the 90%-done pile from growing.

- **Work-item aging**: The length of time a work item has been in its current workflow stage without progressing. Aging reports surface items that are quietly stuck — not blocked in any visible way, just not moving. High aging is a leading indicator of flow problems.

- **Work-in-progress (WIP)**: All work that has been started but not yet completed. High WIP is the primary cause of long cycle times, context-switching, and unpredictable delivery. "Stop starting, start finishing" is the WIP-limit mantra.

- **Working software**: The primary measure of progress in agile development — software that runs, meets acceptance criteria, and delivers real value to users. Documentation, plans, meeting notes, and slide decks are not working software. The emphasis on working software over comprehensive documentation does not mean documentation is worthless; it means working software is the ground truth.

- **90%-done pile**: Informal name for the accumulation of work items that are mostly complete but not finished — waiting for review, waiting for a dependency, waiting for someone to get back to them. Items in the 90%-done pile tie up WIP and generate risk because they are not yet delivering value but are consuming attention.
