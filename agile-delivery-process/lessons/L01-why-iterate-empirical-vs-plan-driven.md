# L01 — Why Iterate at All: Empirical vs Plan-Driven Process

> **The fog problem**: Software work is mostly done in conditions of genuine uncertainty — and the only way to learn what you don't know is to build something real and look at it.

**Tier:** Beginner  ·  **Lesson handle:** A half-page decision for one real piece of work: plan-driven or iterative, naming the specific uncertainties driving the choice and what the first cycle's inspectable result would be.

---

## Intuition

Picture two kinds of work a civil engineer might take on.

The first is paving a road between two known towns. The route has been surveyed. The terrain is mapped. The soil conditions have been tested. There is a mature body of knowledge about how long it takes to lay asphalt per kilometer, how much it costs, what equipment is required. The engineer can write a complete plan before a single shovel turns. Surprises happen — weather, equipment breakdowns — but the fundamental unknowns are small. The plan is the right tool.

The second is exploring a cave system. Nobody has been inside. Nobody knows how deep it goes, whether there is water, whether the passages are navigable, or whether what looks like a main chamber on the entrance survey is actually a dead end two hundred meters in. The explorer cannot plan the whole route up front because the route doesn't exist yet in any knowable form. The right tool is a headlamp, a rope, a partner, and a decision rule: go a safe distance, stop, look around, and then decide whether to go deeper or turn back. The cave exploration is done in short cycles. Each cycle ends with a real inspection — standing somewhere inside the cave with new information — and that inspection drives the next decision.

Most software work is cave exploration wearing a road-paving hat.

The requirements feel like a road plan. The timeline spreadsheet feels like a construction schedule. But underneath, the domain is usually unfamiliar, the user's real needs are only partially understood (sometimes even by the user), the technical approach will throw surprises, and the competitive landscape will shift. The moment you build the first real thing and show it to a human being, you learn things that no amount of upfront analysis could have told you.

Iterative development is the systematic application of the cave explorer's instinct to software work. You go a safe distance — one short cycle — you produce something real and inspectable, you look at it with honest eyes, and you use what you learned to plan the next short distance. The cycle is the unit of learning. Everything else in agile delivery — the backlog, the standup, the review, the retrospective — is machinery in service of that loop.

```mermaid
stateDiagram-v2
    [*] --> Build
    Build --> Inspect: cycle ends with a working increment
    Inspect --> Adapt: honest evaluation by someone outside the team
    Adapt --> Build: updated plan for the next short cycle
    Adapt --> [*]: uncertainty resolved / work complete
```

**The cycle is build, inspect, adapt — the loop itself is the mechanism, not the meeting calendar around it.**

---

## What's actually happening

### The two process models and their underlying assumptions

Every software delivery process sits somewhere on a spectrum between two extremes. Understanding the extremes makes the middle legible.

**Plan-driven (waterfall) development** assumes that you can divide software delivery into sequential phases — requirements gathering, system design, detailed design, build, integration, test, deployment — and that you can substantially complete each phase before moving to the next. The mental model is a factory production line: raw materials (requirements) enter one end, finished product exits the other, and each workstation adds value in turn. The plan is stable because the work is understood. Changes after the requirements phase are expensive not because of stubbornness, but because rework cascades: if you change a requirement after the design is done, the design must change; if you change the design after the code is written, the code must change. The cost of change grows roughly as a function of how late in the sequence you are.

This model works well when the assumptions hold. Building a payroll engine to a precise legal specification, adding a well-understood integration to an existing system, porting a working application to a new runtime — these can be planned because the domain is known, the requirements are stable, and the team has done similar work before. In these conditions, the overhead of ceremony and replanning in iterative development is real cost with no corresponding benefit. A good plan, followed well, is simply faster.

**Empirical process control** assumes the opposite: that for complex, novel work, the requirements, the design, and the effort are all discovered in the process of building, not knowable up front. It substitutes frequent inspection and adaptation for a comprehensive plan. Each short cycle ends with a real, working increment — not a document, not a prototype, not a PowerPoint, but software that runs and can be evaluated. That evaluation produces learning. The learning updates the plan for the next cycle. The plan is always short — one cycle ahead — and is always provisional.

The word "empirical" is deliberately borrowed from science. Empirical reasoning starts with observation, not deduction from first principles. You form a hypothesis (the user wants feature X in form Y), you run an experiment (build a thin version of it), and you observe the result (users actually use it differently, or the technical approach turned out to be twice as complex). The next hypothesis is better because you have real evidence. A team doing empirical process control is not winging it; it is applying the most reliable epistemology humans have developed for reducing uncertainty.

### Why software work tends toward the empirical end

Software is unusual among engineering disciplines because the cost of copying a working thing is essentially zero. What's expensive is the design — figuring out what to build and how. And design work is irreducibly exploratory when the domain is new. Three forces consistently push software work toward genuine uncertainty:

**Requirements are discovered, not collected.** Users know what problems they have. They rarely know what software solutions they want, because they haven't used the solutions yet. The product manager's job is to help users articulate latent needs, but the most reliable way to do that is to show a working thing and observe the reaction. "I thought I wanted X, but seeing it I realize I actually need Y" is not a failure of requirements gathering — it is requirements gathering working as it should, through iteration.

**Technical complexity compounds unexpectedly.** Effort estimates are notoriously difficult because small increases in system complexity produce large increases in interaction effects. A feature that looked straightforward in isolation becomes complicated when it touches authentication, existing data models, third-party APIs, and performance constraints simultaneously. You often don't know which interactions will bite you until you start building.

**The domain changes.** Even a well-understood requirements set can be invalidated by competitive moves, regulatory changes, or shifts in user behavior. A plan that was accurate when written becomes inaccurate over the months it takes to execute. Iterative delivery limits the blast radius: when you are one cycle deep into a wrong direction, the cost of changing course is one cycle's worth of work, not the full project.

### The cycle as the unit of learning

The most important structural commitment in iterative delivery is this: every cycle must end with a real, inspectable result. Not a status report. Not a percentage complete. A working increment of software that can be demonstrated to a human being who was not involved in building it, who can evaluate it against reality, and whose reaction generates information.

This requirement is harder than it sounds. Teams under pressure are tempted to end a cycle with "90% done" — the feature is coded but not tested, or tested but not deployed, or deployed but not integrated. These outputs look like progress but do not generate the feedback that makes iteration valuable. A cycle that ends in a partial result teaches you nothing you couldn't have learned by reading the original requirements.

The discipline of ending each cycle with a genuinely working increment is the discipline that separates empirical process control from a plan-driven project that happens to be broken into sprints. The meeting calendar is irrelevant. What matters is whether you have something real to look at, and whether you are genuinely willing to change course based on what you see.

### 'Agile' is a family of values, not a procedure

In 2001, a group of practitioners published the Agile Manifesto — a short statement of four value pairs and twelve principles. The value pairs are:

- Individuals and interactions over processes and tools
- Working software over comprehensive documentation
- Customer collaboration over contract negotiation
- Responding to change over following a plan

Each pair is a priority statement, not an either/or. The manifesto explicitly says the right-hand side still has value; the left-hand side is valued more. The values are deliberately abstract. They say nothing about standups, story points, or sprint lengths. They say nothing about Scrum boards or burndown charts.

Scrum, Kanban, and Extreme Programming (XP) are frameworks — specific sets of practices, roles, and ceremonies that operationalize the values in a particular way. Scrum uses fixed-length sprints, three roles, and four ceremonies. Kanban uses a continuous flow board with work-in-progress limits and no fixed sprint cadence. XP focuses intensely on technical practices: pair programming, test-driven development, continuous integration. Each framework is a means, not the end. The end is a team that produces working software incrementally, learns from each increment, and adapts.

This distinction matters enormously in practice. A team can run every Scrum ceremony by the book — daily standup at 9am, backlog refinement on Wednesdays, sprint review on Friday — and still be delivering in a fundamentally plan-driven way if the sprint contents were locked down three months ago and nobody has the authority or desire to change them based on what they learn. Conversely, a two-person team with no ceremonies at all, who deploy every morning and have a standing conversation with their user every afternoon, may be practicing genuinely empirical development with no framework overhead whatsoever.

Judge a team's process by its behavior: Do they inspect a real result at the end of each cycle? Do they genuinely adapt based on what they see? The ceremony calendar is evidence, not proof.

### The cost of iteration is real — it is the price of an option

Nothing is free. Iterative development has costs that plan-driven development avoids, and being honest about them is part of choosing the right tool.

**Replanning overhead.** In a plan-driven project, planning happens once, up front, and then execution follows. In iterative development, you replan constantly — every cycle, every retrospective, every backlog refinement session. This is real time and real cognitive load. A team running sprints will spend somewhere between ten and twenty percent of its capacity on planning and ceremony, depending on how well the ceremonies are run.

**Scope ambiguity.** Plan-driven projects give stakeholders a fixed scope, timeline, and budget. Iterative projects do not — they give stakeholders a fixed cadence and a prioritized backlog, with the understanding that the actual scope delivered will be adjusted as learning accumulates. Some stakeholders find this deeply uncomfortable and will interpret it as a lack of commitment rather than an honest acknowledgment of uncertainty.

**Integration and quality debt risk.** If "working increment" discipline is not maintained rigorously, iterative projects accumulate technical debt faster than plan-driven projects, because each cycle's partial work must be integrated with the previous cycles' partial work in a continuous stream rather than in a planned integration phase.

These costs are not arguments against iteration. They are the price of an option: the option to be wrong one cycle deep instead of one project deep. In conditions of genuine uncertainty, that option is almost always worth the price. But in conditions of low uncertainty — the payroll engine, the known integration, the well-understood port — the option may not be worth buying. The planning cost is overhead, and the "surprises" the iteration was designed to absorb never materialize.

The skill is honest assessment of which condition you are actually in.

### The fit test: a practical spectrum

Rather than asking "waterfall or agile?", ask four questions about the work in front of you:

**How well understood are the requirements?** If you can write a complete, unambiguous requirements document right now and be confident it will not change materially, the work is on the plan-driven end. If the requirements will be discovered as you build, it is on the empirical end.

**How much prior experience does the team have with this type of work?** A team that has built the same class of system five times can estimate accurately and plan reliably. A team encountering a new domain, stack, or user population has less to anchor on.

**How stable is the context?** If the competitive environment, user base, and regulatory constraints are stable over the project timeline, a plan made at the start will still be valid at the end. If any of these are in flux, the plan will drift.

**What is the cost of discovering a wrong assumption late?** If you can change course cheaply throughout the project, iteration's advantage shrinks. If late changes are catastrophically expensive (because of hardware dependencies, regulatory approval cycles, or large downstream integrations), the argument for front-loading discovery through iteration strengthens.

Most real software work falls somewhere in the middle of this spectrum. A mature SaaS product team adding features to an existing system may plan-drive well-understood integrations while iterating on new user-facing functionality. A startup building in a new market should iterate almost everything. A compliance team rebuilding a legacy system to a fixed regulatory spec may plan-drive most of it.

The goal is to match the process to the uncertainty profile of the actual work, not to adopt a universal stance.

---

## The workflow (copy this)

Use this four-step sequence every time you are starting a meaningful piece of work — a project, a major feature, or a sprint goal.

**Step 1 — Name the uncertainties.**
Before choosing a process, list every meaningful thing you do not know about this work. Be specific. Not "the requirements might change" but "we don't know whether users will prefer the tabular view or the card view" or "we have never integrated with this payment provider before and don't know what its error modes look like."

**Step 2 — Assess predictability.**
For each uncertainty, ask: is this something we can resolve through analysis and research before building, or does it require building something real and observing the result? Uncertainties that require building to resolve push you toward iteration. Uncertainties that can be resolved by reading documentation, talking to users, or doing a technical spike before committing to a design push you toward a more plannable approach.

**Step 3 — Decide: plan-driven, iterative, or hybrid.**
If your list has few uncertainties and they are all resolvable without building, plan-drive the work. If your list has significant uncertainties that require building to resolve, iterate. Many real pieces of work are hybrid: plan-drive the parts you understand, iterate on the parts you don't.

**Step 4 — Define the first cycle and its inspectable result.**
If you are iterating, commit to what you will have built and demonstrated by the end of the first cycle. Be specific: not "make progress on the feature" but "a user can log in with their email address and see a dashboard with their three most recent items." This is the result you will inspect. It is not a deliverable in the project-management sense; it is evidence that will update your understanding of what to build next.

```mermaid
flowchart TD
    A["Step 1: Name the uncertainties"] --> B["Step 2: Assess predictability —\nresolvable by research, or only by building?"]
    B --> C{"Step 3: Decide"}
    C -->|"all resolvable without building"| D["Plan-driven"]
    C -->|"significant uncertainties require building"| E["Iterative"]
    C -->|"some of each"| F["Hybrid: plan-drive the known parts,\niterate the unknown parts"]
    E --> G["Step 4: Define first cycle's\ninspectable result"]
    F --> G
```

**Step 2's answer — resolvable by research vs. only by building — is what actually decides plan-driven, iterative, or hybrid in Step 3.**

---

## Produce the artifact

Write the following half-page decision document for a real piece of work you are about to start or are currently in the middle of. The template is intentionally short — the goal is clarity and honesty, not completeness.

```
# Process Decision: [Work Name]
Date: [date]
Author: [name]

## What we are building
[One paragraph. What is the work? Who is it for? What outcome are we trying to produce?]

## Key uncertainties
[Bulleted list. Name each meaningful unknown specifically. For each one, note whether
it can be resolved before building (research/spike) or requires building to resolve.]

  - [Uncertainty 1] — resolvable before building / requires building to resolve
  - [Uncertainty 2] — resolvable before building / requires building to resolve
  - [Uncertainty 3] — ...

## Process choice
[One of: plan-driven / iterative / hybrid (specify which parts are which)]

Rationale: [2-4 sentences explaining why this choice fits the uncertainty profile above.
Be honest if you are choosing iteration out of preference rather than necessity — that
is a legitimate choice, but name it.]

## First cycle / first milestone
[If iterative: what is the specific inspectable result at the end of cycle one?
State it as something a person outside the team can evaluate.

If plan-driven: what is the first meaningful milestone and how will you know it is done?]

## What we will learn from cycle one / milestone one
[What specific uncertainties will this result resolve? What will you do differently
in cycle two if what you learn surprises you?]
```

A well-filled template is half a page. If it is longer, you are documenting rather than deciding. If it is shorter, you have probably skipped the uncertainties list, which is the most important part.

---

## Pitfalls

**Pitfall 1: Ritual-as-agility — confusing the ceremony calendar with the practice.**
The tell: The team runs all the Scrum meetings on schedule, uses story points, maintains a backlog, and calls itself agile — but the sprint contents have been locked for two months, nobody changes priorities based on what the review surfaces, and the retrospective produces action items that are never acted on.
Fix: Audit for adaptation, not ceremony. At the end of each cycle, ask: did we change anything about our plan or approach based on what we learned? If the answer is consistently no, the ceremonies are theater. Eliminate or redesign them until they produce decisions.

**Pitfall 2: Treating plan-driven as inherently wrong.**
The tell: A team applies iterative process to everything — including replacing a backend dependency to a known API spec, migrating a database schema with precise before-and-after states, or implementing a well-specified regulatory form — and pays replanning overhead with no corresponding learning benefit.
Fix: Apply the fit test honestly. Plan-driven is not a failure of sophistication. It is the right tool when predictability is genuinely high. The scar tissue of "we ran Scrum on a known migration and wasted 20% of our time on ceremonies" damages the team's trust in process thinking generally.

**Pitfall 3: Iterating work that didn't need it.**
The tell: A two-week sprint produces a one-line config change that was specified completely at the start of the sprint. Or a team runs three sprints on a feature that could have been specced and built in a straight line because the domain was fully understood.
Fix: Not every ticket needs a cycle. Distinguish between work that is genuinely exploratory and work that is simply small execution. Save iterative process overhead for the work where discovery is the bottleneck.

**Pitfall 4: Confusing 'agile' the values with a specific framework.**
The tell: "We can't do that — it's not in Scrum." Or "we're not agile because we don't use story points." Or a team switches from Scrum to Kanban and believes they have made a fundamental change in their process, when what actually changed was only the meeting structure.
Fix: Know why each practice exists and what value it serves. Frameworks are hypotheses about what helps teams deliver empirically. Treat them as defaults worth adjusting, not laws worth obeying.

**Pitfall 5: Cycles that end without a real inspectable result (mini-waterfalls).**
The tell: Sprint review day arrives and the team has code that is "done" but not deployed, or deployed but not tested end-to-end, or tested but only against a mock. The demo shows a slide deck of what will be built, or a code walkthrough, rather than a running system a non-engineer can evaluate.
Fix: Establish and enforce a definition of "done" that means genuinely shippable. The cycle's inspectable result must be observable by someone outside the team. If you cannot get to genuinely working software in one cycle, the cycle is too short or the story is too large — adjust one or the other. Never accept "90% done" as a cycle output.

**Pitfall 6: Choosing iteration to avoid the discomfort of committing to a plan.**
The tell: "We're agile, we don't do estimates" is used not as a principled throughput-based forecasting stance but as a way to avoid accountability. Or iteration is used in contexts where stakeholders need a firm commitment (budget approval, regulatory filing, hardware procurement) and the team cannot produce one.
Fix: Iteration is not a license to be unaccountable. Empirical teams can and should produce probabilistic forecasts based on observed throughput. If the work genuinely requires a firm commitment up front, either plan-drive it or use empirical data to produce an honest range and communicate the uncertainty explicitly.

---

## Terms used

- **Empirical process control**: A process model in which the plan is updated based on frequent inspection of real results, rather than derived from up-front analysis. Short cycles, each ending in a working increment, allow the team to learn and adapt.

- **Plan-driven development**: A process model in which work is divided into sequential phases (requirements, design, build, test, deploy) that are substantially completed before the next begins. Appropriate when requirements are stable and well-understood.

- **Waterfall**: The classic plan-driven model, named for the way each phase flows down into the next. Associated with large up-front requirements documents, formal phase gates, and sequential handoffs between specialist teams.

- **Iteration**: A fixed-length work cycle that produces a working increment of software. The cycle is the unit of learning; the team inspects the result and adapts the plan before the next cycle begins.

- **Increment**: The piece of working software produced at the end of an iteration. It must be genuinely functional — not a partial artifact — so that it can be demonstrated and evaluated.

- **Feedback loop**: The mechanism by which a team learns from what it built. In iterative development, the feedback loop is the cycle: build, inspect, adapt. Without a genuine feedback loop, iteration is just small waterfall.

- **Inspect and adapt**: The two-part discipline at the core of empirical process control. Inspect means honestly evaluating the result of the cycle (including things that went wrong). Adapt means changing the plan, approach, or process based on what was learned.

- **Agile values**: The four value pairs from the Agile Manifesto: individuals and interactions, working software, customer collaboration, responding to change — each valued more than its counterpart (processes/tools, documentation, contracts, following a plan). The values are the foundation; frameworks are implementations.

- **Scrum**: A framework for iterative delivery that organizes work into fixed-length sprints (typically one to four weeks), defines three roles (Product Owner, Scrum Master, Developers), and prescribes four ceremonies (planning, daily standup, review, retrospective).

- **Kanban**: A continuous-flow delivery framework that uses a visible board, explicit work-in-progress limits, and pull-based work assignment. Does not use fixed-length iterations; instead optimizes for flow and cycle time.

- **Extreme Programming (XP)**: An agile framework focused on technical practices that enable sustainable high-quality iterative delivery: test-driven development, pair programming, continuous integration, short release cycles, and refactoring.

- **Framework**: A specific set of roles, ceremonies, artifacts, and rules that operationalize agile values in a particular way. Frameworks are means to the end of empirical delivery, not ends in themselves.

- **SDLC (Software Development Lifecycle)**: The full process by which software is conceived, designed, built, tested, deployed, and maintained. Iterative and plan-driven processes are different SDLC models.

- **Working software**: Software that runs, can be demonstrated, and can be evaluated by someone outside the team. In agile values, "working software over comprehensive documentation" means the primary measure of progress is functional software, not documents or plans.

- **Predictability vs adaptability**: The core tradeoff in process design. Plan-driven processes optimize for predictability — given stable requirements, you can forecast time and cost with confidence. Iterative processes optimize for adaptability — given changing requirements, you can incorporate learning without catastrophic rework.

---

## Going deeper

**Read:**
- The Agile Manifesto and its twelve principles are a four-minute read that holds up remarkably well. Read them as values, not rules, and notice how many common "agile" practices are not mentioned at all.
- Jeff Sutherland and Ken Schwaber's early writings on Scrum are useful not as prescriptions but as context for why specific practices were chosen — the reasoning is as valuable as the practice.
- Mike Cohn's writing on user stories covers the connection between iteration and the backlog that Rung 2 builds on.

**Practice:**
- Take one piece of work you are currently doing or planning. Fill in the artifact template above with genuine answers, not comfortable ones. The discomfort of naming specific uncertainties is the whole point.
- Find a past project that did not go as planned. Write a retrospective against the fit test: was it genuinely plan-driven work that got iterated badly, genuinely iterative work that got plan-driven badly, or something else?

**Bridge to Rung 2:**
Once you have decided to iterate, you need a place to hold, prioritize, and describe the work for each cycle. That is the product backlog — a prioritized list of user-facing descriptions of value, each small enough to be built in a cycle and precise enough to trigger a useful conversation about what "done" means. Rung 2 covers how to read and write a backlog entry that actually works: the user story format, the difference between a story and a task and a bug, and why acceptance criteria exist. The backlog is how you operationalize "short cycle, inspectable result, adapt" into something a team can actually execute against on a Monday morning.
