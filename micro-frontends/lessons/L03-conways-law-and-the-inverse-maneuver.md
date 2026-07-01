# L03: Conway's Law and the Inverse Maneuver

> **The org chart is the architecture**: micro-frontends pay off only when the UI's deployment structure matches the team structure — so you shape teams to get the architecture, not the reverse.

**Tier:** Novice  ·  **Lesson handle:** A short analysis of a real or realistic 3–5 team org: what UI architecture Conway's Law predicts it produces today, and what team-boundary change (the Inverse Conway Maneuver) would make a clean MFE split fall out naturally.

---

## Intuition

Picture two engineering teams at the same company. Team A sits in San Francisco. Team B sits in Berlin. They work a nine-hour time-zone gap. Their primary communication channel is a shared Slack thread and a weekly video call. They are jointly responsible for a single-page application.

Watch what happens over the following year. Whenever Team A needs something from the part of the codebase Team B owns, a formal request goes in. A ticket is filed. The interface between the two code areas hardens — not because anyone designed it that way, but because neither team wants to break the other one's half in a late-night deploy. Comments appear above certain functions: *"don't touch this, Berlin owns it."* Eventually someone extracts those functions into a shared module with a stable API. The seam in the software has crystallized exactly where the seam between the people already was.

Now picture the opposite. A four-person squad in one open office. They write a React component that does routing, data fetching, rendering, and form validation all in one file. Nobody imposed that decision. It happened because all four people can lean over and ask "is it okay if I put this here?" The answer is usually yes. The code is tangled because the communication is frictionless.

This is Conway's Law — not a hypothesis, not a framework, just a dry empirical observation: **organizations that design systems are constrained to produce designs that copy the communication structure of those organizations.** Melvin Conway stated it in 1968 and it has been re-confirmed so many times since that it stopped being controversial. It is closer to a physical constraint than a best practice.

The practical consequence for micro-frontends is stark. If you have three genuinely autonomous product teams, each owning a distinct slice of business value, each deploying on its own schedule, each with its own roadmap — then a three-remote MFE architecture is not a design choice, it is the gravitational destination. Your codebase will drift toward that shape whether you plan for it or not, because the three teams will stop talking across boundaries and start treating the integration seam as a contract. You may as well make it explicit.

If, on the other hand, you have a single tightly coupled product team that happens to be large — if everyone is in the same sprint planning, the same retrospective, the same Slack channel — then you do not have a team boundary, you have a headcount. A multi-remote MFE architecture imposed on that team does not split the UI; it splits nothing. You end up with the full operational tax of distributed systems and none of the independence. The seam you drew in the software does not correspond to any real gap between the people, so the two sides stay coupled anyway, just now across an API boundary that costs more to change.

This is the whole lesson. Everything else is detail.

---

## What's actually happening

### Conway's Law stated plainly

Conway's observation is sometimes reduced to a bumper sticker — "code looks like the org chart" — but it is more specific than that. The claim is about *communication paths*, not reporting lines. Two teams that talk constantly will produce tightly coupled code even if they appear on different branches of the org chart. Two people on the same nominal team who never talk will produce loosely coupled code in their respective areas, with a hardened interface at the point where they hand off.

What this means in practice is that **you cannot read the architecture you want from the org chart; you have to read it from the actual communication patterns.** Who sits in whose planning meeting? Who can approve a pull request into which areas of the repo? Who gets paged when a service goes down? Who pairs with whom? Those maps are the real communication structure, and the code will eventually reflect them.

Conway's Law also works in the other direction, which is slower and stranger: if you reorganize the code but not the people, the people will gradually re-couple the code, because their coordination patterns haven't changed. You cannot sustain an architecture that fights the communication topology. This is not a warning about developer discipline; it is a structural inevitability. The code is the output of conversations, and it converges toward the shape of those conversations over time.

### Why this makes MFEs an org decision first

A micro-frontend is defined by its deployment independence: a team can build, test, and ship their remote without coordinating with any other team. That independence only exists if the team actually *has* the autonomy to decide when to deploy. And that autonomy only exists if the team owns a sufficiently self-contained slice of value that nobody else needs to approve or sign off on their change.

The technical machinery — Module Federation, import maps, a shell with a remote contract, separate CI pipelines — is the implementation of that autonomy, not the source of it. If two teams are still in each other's sprint reviews, still sharing a single feature roadmap, still requiring cross-team approval to change the data model that underpins their respective UIs, then no amount of runtime composition makes them independent deployers. They are a distributed monolith. They have the coordination cost of a distributed system without the delivery speed of independent teams.

This is the central thesis: **MFEs are valuable exactly when they let the UI's deploy structure match the team structure.** Every other benefit — parallel delivery, isolated failures, stack flexibility — is downstream of that match.

### The Inverse Conway Maneuver

If Conway's Law says "you'll get the architecture that mirrors your org," the Inverse Conway Maneuver says "then deliberately shape the org so you get the architecture you want."

The move is simple to state: before you split the UI, split the teams. Draw the team boundaries along the same lines you intend to draw the deployment boundaries. Give each team end-to-end ownership of its slice. Protect that ownership. Then let the architecture follow from how the teams naturally communicate — which will be mostly within each team, with formal contracts at the integration points.

The key word is *before*. Most organizations try it the other way. An architect produces a diagram of five remotes. The teams are told to implement it. But the teams still share standup, share backlog, share deploys. The architecture doesn't take hold because the underlying communication structure hasn't changed. The Inverse Conway Maneuver demands that you change the org first — or at minimum simultaneously — because the org is the thing the architecture will eventually reflect.

This does not mean a big reorg is always the answer. Sometimes the maneuver is subtle: move one senior engineer to own the boundary, give one team explicit veto power over the interface contract, create a separate Slack channel and meeting cadence for a new capability area. The goal is to create genuine communication isolation, not just a new box on an org chart. What matters is that the new team operates with real autonomy — they plan their own work, they own their own incidents, they decide when to ship.

### Team Topologies as working vocabulary

Team Topologies (the framework developed by Matthew Skelton and Manuel Pais) gives a useful vocabulary for describing the org side of this. Two archetypes matter here.

A **stream-aligned team** is organized around a continuous flow of value to a user or customer. They own a slice of the product end-to-end: the UI, the backend, the data, the on-call rotation for their domain. They are the fundamental unit of delivery. In a healthy MFE architecture, each remote maps to one stream-aligned team. That team is the reason the remote exists. The remote's deployment cadence is the team's deployment cadence.

A **platform team** provides internal products that other teams use. In the MFE context, this is the team that owns the shell, publishes the shell-remote contract, maintains the CI/CD infrastructure, manages the design system, and sets the version policy for shared dependencies. The platform team's job is to reduce the cognitive load on stream-aligned teams — to make it easier for a product team to build and ship their remote without knowing how the shell works or how the deploy pipeline is wired.

**Cognitive load** is the real budget being managed. Every system, tool, process, and responsibility a team must hold in mind has a cost. A stream-aligned team that must understand the shell's internals, the platform team's deploy process, three other teams' APIs, and their own domain logic is overloaded. An overloaded team slows down, makes mistakes, and starts accumulating technical debt defensively. The goal of the MFE architecture — and of the team structure that makes it work — is to let each team hold one domain clearly in mind and trust that the boundaries will hold at the edges.

This reframes the question architects usually ask. Instead of "how many remotes should we have?" the right question is "how many stream-aligned teams do we have, and what cognitive load does each one carry?" The remotes should map to the former, and the architecture should be designed to minimize the latter.

### The payoff condition and when the split backfires

The split pays off when it **reduces** cross-team coordination. If Team A currently can't ship without waiting for Team B to review their shared module, separate them. If Team B's slow deploys are blocking Team A from getting their features out, separate them. The MFE architecture crystallizes the independence that both teams want and mostly already have.

The split backfires when it **imposes** a boundary that doesn't correspond to any real independence. If Teams A and B are still in the same sprint, still share a data model that both need to migrate simultaneously, still require a joint sign-off on any UX change that crosses the boundary — then the technical separation adds cost without adding freedom. You now have separate pipelines, separate versioning, separate contract management, separate observability, and you're still doing joint standups to coordinate them. That is the worst outcome: full tax, zero benefit.

The concrete signs that org pressure is real enough to justify a split:

- **Merge queue contention.** Two teams are stepping on each other's pull requests, blocking each other's CI runs, or spending hours resolving conflicts in code neither team fully understands.
- **Release train coupling.** One team is ready to ship but has to wait because another team's feature isn't ready, even though the two features are unrelated.
- **Cross-team bug blocking.** Team A's production incident is blocked on Team B being available to investigate their module, even though Team A could diagnose and fix it with ownership.
- **Fear-driven interface hardening.** Teams are putting explicit "do not touch" comments and defensive wrapper APIs around code because they don't trust other teams not to break them. The interface is already forming — it's just not explicit.
- **Separate roadmaps with forced synchronization.** Each team has its own backlog and priorities, but they have to negotiate merge windows and coordinated releases. The independence exists in planning but is blocked at the deploy layer.

When several of these are true simultaneously and consistently, the org chart is already producing team-level autonomy. The architecture just hasn't caught up yet. That is the moment to do the Inverse Conway Maneuver.

When none of these are true — when the team is one or two squads with a shared backlog, shared release process, and fluid pair rotation across the whole codebase — the honest default is a **modular monolith**. Well-structured modules, clear internal boundaries, a good monorepo with enforced ownership rules. You get most of the architectural clarity at a fraction of the operational cost, and you can extract a remote later if the org genuinely splits.

### The reverse-causation trap

There is a seductive but wrong version of this reasoning that goes: "We have a coordination problem. MFEs will fix our coordination problem. Therefore we should adopt MFEs."

This is backwards. MFEs crystallize team independence; they don't create it. If the coordination problem is caused by accidental team coupling — a single shared backlog, a release process that requires everyone to sign off, a shared oncall rotation for the whole frontend — then the right fix is to change those things. Change the planning process. Give each team ownership. Create a real release contract. That's cheaper, faster, and more durable than splitting the UI.

If you split the UI before fixing the team structure, you'll find that the coordination problem has migrated from the codebase to the MFE contract boundary. Teams that used to fight over pull requests will now fight over breaking changes to the shell contract. Teams that used to step on each other's commits will now step on each other's shared-dependency versions. You have moved the friction, not removed it.

The rule of thumb: if you can describe the coordination problem you're solving, check first whether it's a team boundary problem or a tooling/process problem. MFEs solve the former. For the latter, invest in the team structure first. If genuine team autonomy exists or is achievable, the MFE architecture will follow naturally. If it doesn't, the architecture will be a band-aid on a structural wound.

This point foreshadows Rung 10 (the architect call), where the anti-patterns around using MFEs as a coordination band-aid get named and priced explicitly. For now, hold the principle: fix the org, and the architecture tends to follow. Don't fix the architecture hoping it will fix the org.

---

## The workflow (copy this)

Use this four-step process whenever you're evaluating whether a UI codebase should be split into MFEs, or trying to understand why an existing split is working or failing.

**Step 1: Draw the team and communication map.**

List every team that contributes to the UI. For each pair of teams, characterize the actual communication pattern: Are they in the same sprint planning? Do they share an oncall rotation? Do they review each other's code? Do they need to coordinate to ship? Mark pairs with heavy coordination as tightly coupled. Mark pairs that communicate only through formal interfaces (published contracts, Slack channels with a request/response rhythm, async APIs) as loosely coupled.

The output is a rough graph. Nodes are teams. Edges are communication channels, weighted by coupling intensity. You're not looking for the org chart; you're looking for the real communication topology.

**Step 2: Predict the architecture Conway's Law implies.**

Now read the graph. Areas of tight coupling will produce tightly integrated code — you should expect one cohesive module or deployment unit per tightly coupled cluster. Areas of loose coupling will produce naturally hardened interfaces. The architecture the codebase is drifting toward is just the graph you drew, expressed in code.

Ask: does this predicted architecture match the current codebase? If the codebase is already structured the way the communication graph implies, Conway's Law is in equilibrium. If the codebase is fighting the communication graph — if tightly coupled teams are trying to maintain independent deployments, or if loosely coupled teams are forced into a single release — something is wrong and will keep producing friction.

**Step 3: Decide if the predicted architecture matches your desired UI structure.**

You have a product goal: what does the UI architecture need to look like to let the product evolve the way you want? Compare that to what Conway's Law predicts.

If the predicted architecture and the desired architecture match, you can proceed with confidence. The team structure and the product structure are aligned.

If they don't match, you have a choice to make in Step 4.

**Step 4: Decide whether to apply the Inverse Conway Maneuver or stay monolithic.**

Option A: **Change the team structure.** If you want independent deployments for three product areas, and today you have one cross-cutting team, restructure into three stream-aligned teams. Give each one clear ownership. Create (or strengthen) a platform team to own the shell and contract. Then let the architecture follow. This is the Inverse Conway Maneuver. It requires leadership buy-in, a real reorganization, and time — but it produces durable architectural independence.

Option B: **Stay monolithic until the org actually splits.** If the team structure isn't going to change — if product constraints, company size, or headcount mean you'll always have one or two tightly coupled squads — then don't impose an MFE architecture. Build a well-modularized monolith with clean internal seams. Revisit when the org genuinely grows into team-level autonomy.

The wrong option: split the UI without changing the team structure, and assume the architecture will enforce independence. It won't. The coupling will re-emerge at the contract boundary.

---

## Produce the artifact

Below is the template for your org analysis. Fill it in for a real team you work with, or for a realistic hypothetical with 3–5 teams. The goal is to make Conway's Law concrete by working through one specific case.

```markdown
# Org Analysis: Conway's Law and MFE Readiness

## The Teams

| Team | What they own (product) | What they own (codebase today) |
|------|------------------------|-------------------------------|
| [Team A] | [e.g., Checkout and payment flows] | [e.g., /src/checkout/*, /src/payment/*] |
| [Team B] | [e.g., Product catalog and search] | [e.g., /src/catalog/*, /src/search/*] |
| [Team C] | [e.g., User account and settings] | [e.g., /src/account/*] |
| [Platform] | [e.g., Shell, design system, CI/CD] | [e.g., /src/shell/*, /packages/*] |

---

## Communication Map

For each pair, rate coupling as: **tight** (shared sprints, shared reviews, coordinate to ship) / **loose** (formal contracts, async requests, independent release) / **none** (no meaningful interaction).

| Team pair | Coupling | Evidence |
|-----------|----------|----------|
| A ↔ B | [e.g., loose] | [e.g., B exposes a product API; A consumes it; they don't share planning] |
| A ↔ C | [e.g., tight] | [e.g., Shared login state; both teams attend the same sprint review] |
| A ↔ Platform | [e.g., loose] | [e.g., A consumes the shell contract; Platform publishes it with a changelog] |
| B ↔ C | [e.g., none] | [e.g., No shared code, no joint releases observed] |
| B ↔ Platform | [e.g., loose] | |
| C ↔ Platform | [e.g., loose] | |

---

## Conway's Law Prediction

Given the communication map above, what architecture does Conway's Law predict this org will eventually produce?

> [e.g., Teams A and C are tightly coupled, so the checkout and account code will drift toward one cohesive deployment unit regardless of any nominal split. Team B is loosely coupled with A and C, so B's code will naturally harden its interfaces and could independently deploy. Platform is already acting like a platform team.]

---

## Desired UI Architecture

What architecture does the product roadmap require?

> [e.g., We want three independent remotes: Checkout, Catalog, and Account — each deployable independently so teams can ship without coordinating.]

---

## Gap Analysis

Does the Conway prediction match the desired architecture?

> [e.g., No. The tight coupling between Teams A and C means a Checkout/Account split would produce a distributed monolith — two remotes that can't actually deploy independently because their shared login-state management requires joint releases.]

---

## Recommendation: Inverse Conway Maneuver or Stay Monolithic?

**Recommendation:** [e.g., Inverse Conway Maneuver — but only if leadership can genuinely separate Teams A and C]

**Maneuver required:**
- [e.g., Move shared login-state ownership entirely to Team C. Define a formal shell-owned token contract so Team A reads auth state from a stable API, not from shared module code.]
- [e.g., Separate Team A and Team C into distinct sprint planning sessions with their own backlogs and release cadences.]
- [e.g., Give Platform explicit ownership of the shell-remote contract and a published versioning policy.]

**Payoff condition:**
> [e.g., Once Teams A and C have shipped independently for two consecutive quarters without joint coordination, a clean Checkout/Account MFE split is justified.]

**If the maneuver isn't feasible:**
> [e.g., Keep Checkout and Account as well-modularized domains within a single deployment until org autonomy is real. Extract Catalog as a remote immediately — the loose coupling is already there.]

---

## Signs of Real Org Pressure (check all that apply)

- [ ] Teams are blocking each other's releases today
- [ ] Merge-queue contention between teams is measurable and recurring
- [ ] One team's production incident is stalling another team's feature work
- [ ] Release train coupling: one team waiting on another's unrelated feature
- [ ] Defensive "do not touch" interface hardening already exists in the code
- [ ] Separate team roadmaps forced into a single coordinated release window

**Count of checked boxes:** __ / 6

> If 3 or more: genuine org pressure exists. The Inverse Conway Maneuver is worth pursuing.
> If fewer than 3: address process/tooling first. MFE architecture is premature.
```

---

## Pitfalls

**Pitfall 1: Treating Conway's Law as a slogan rather than a constraint**

The most common failure mode is quoting Conway's Law in an architecture review and then proceeding to ignore it. "Yes, yes, the org chart and the architecture should match — anyway, here's our plan for five remotes." Conway's Law is not a style guideline. It is a description of a gravitational force. If you design an architecture that contradicts the communication structure of your org, the org's communication structure will eventually win. The code will re-couple at the boundary you tried to introduce. You can delay it with process and discipline, but you cannot override it indefinitely.

*The tell:* The architecture document contains phrases like "teams will need to coordinate on this boundary" or "joint review required for contract changes." Those phrases are evidence that the boundary you drew does not correspond to a real communication gap.

*Fix:* Before finalizing any split, ask: "If these two teams stopped talking entirely, could each one still ship?" If the answer is no, the split is not supported by the org.

---

**Pitfall 2: Reorganizing teams without leadership buy-in**

The Inverse Conway Maneuver requires changing how teams plan, communicate, and take ownership. That is a management and organizational change, not a technical one. Engineers and architects cannot perform it unilaterally. If leadership hasn't committed to the team restructuring — separate backlogs, separate oncall, separate planning cadences — then the new team boundaries exist only on paper. The old communication patterns will persist, the old coordination will re-emerge, and the MFE architecture will be left holding a boundary that nobody is actually respecting.

*The tell:* The "new team structure" was announced but nothing changed about planning meetings, code review ownership, or release coordination.

*Fix:* Make the org change explicit and contractual before the architecture change. Separate the standups. Separate the backlogs. Give each team a named accountable owner. Only then does the technical split have soil to root in.

---

**Pitfall 3: Splitting the UI while the teams stay entangled**

This is the technical manifestation of Pitfall 2, specific enough to name separately. You ship a Module Federation setup. Remote A is owned by Team A. Remote B is owned by Team B. But Team A still needs to review changes to Remote B before shipping, because their shared state management requires joint approval. Or Team B's contract change requires Team A to update their code before Team B can deploy. The "independent deployments" are coupled at the coordination layer even though they're separate at the build layer.

*The tell:* Release notes for Remote A include entries like "waiting on Remote B to land their contract change before we can ship." Or: the two remotes always appear together in the same sprint's releases.

*Fix:* Treat simultaneous releases as a signal that the split was premature. Either merge the remotes back into one deployment unit and fix the team coupling, or genuinely isolate the teams by enforcing async-only contracts and independent versioning.

---

**Pitfall 4: Ignoring cognitive load so a team owns more than it can hold**

A stream-aligned team that owns its remote also owns its CI/CD pipeline, its observability stack, its test suite, its contract versioning, its dependency update schedule, and its on-call rotation. That is a lot of surface area, especially for a small team. If the cognitive load of owning an MFE is higher than the cognitive load of working in a shared monolith with a good internal module structure, the architecture has made things worse, not better.

*The tell:* Engineers on the team describe feeling like they're "maintaining infrastructure" more than building product features. Oncall incidents are frequently "I don't know what changed in the shell" or "I don't know what version of the design system the other remote is on."

*Fix:* This is the platform team's job. If cognitive load on stream-aligned teams is high, the platform team isn't providing enough abstractions. Invest in better contract tooling, better observability dashboards, better dependency governance — before adding more remotes.

---

**Pitfall 5: Assuming tooling can substitute for org alignment**

Module Federation is a sophisticated tool. Import maps are elegant. Server-side composition at the edge is genuinely powerful. These tools exist to implement team independence that already exists in the org. They cannot create that independence. No amount of webpack configuration makes two tightly coupled teams into two independently deploying teams. The tooling is the expression of the independence, not the source of it.

*The tell:* The architecture discussion spends more time on the technical integration mechanism than on who owns what and what the release process looks like. Engineers can describe the webpack config in detail but struggle to say which team owns which part of the product.

*Fix:* Lead every architecture conversation with the team map and the ownership boundaries. The technical mechanism should feel almost boring once the org structure is clear — you're just encoding what's already true.

---

**Pitfall 6: Using MFEs as a coordination band-aid**

This is the reverse-causation trap stated as a failure mode. A team is slow. Cross-team coordination is painful. Someone proposes MFEs as the solution. The MFEs are implemented. The coordination is now about the contract boundary instead of the shared codebase, but it hasn't gone away — it's just moved. The team is still slow. The real problem was the team structure, the planning process, or the shared ownership model, none of which the MFE architecture addressed.

*The tell:* The primary stated benefit of adopting MFEs is "faster delivery" or "less coordination," but nobody has changed anything about how the teams plan or own their work. The expectation is that the technical structure will force the org to behave differently.

*Fix:* Name the specific coordination problem. Trace it to its root cause. If the root cause is a team structure or process problem, fix that first. If MFEs are still warranted after the team structure is right, adopt them then. Don't use technical architecture as a proxy for organizational change.

---

## Terms used

- **Conway's Law**: The empirical observation that organizations which design systems are constrained to produce designs whose structure mirrors the communication structure of those organizations. Named for Melvin Conway.

- **Inverse Conway Maneuver**: The deliberate practice of shaping team boundaries so that the desired architecture emerges naturally from how teams communicate, rather than inheriting an accidental architecture from an accidental org structure.

- **Team Topologies**: A framework for organizing engineering teams around flow and cognitive load. Defines archetypes including stream-aligned teams and platform teams. Developed by Matthew Skelton and Manuel Pais.

- **Stream-aligned team**: A team organized around a continuous flow of value to a customer or user. Owns a slice of the product end-to-end — UI, backend, data, and operations — for a specific business domain.

- **Platform team**: A team that provides internal products, tooling, and standards that reduce the cognitive load on stream-aligned teams. In an MFE context, typically owns the shell, the shell-remote contract, the CI/CD platform, and the design system.

- **Cognitive load**: The total mental effort required for a team to understand, operate, and evolve the systems they own. The central resource being managed by team structure decisions. High cognitive load leads to slower delivery and more errors.

- **Modular monolith**: A single deployable unit whose internal code is organized into clean, well-bounded modules with explicit interfaces, but which deploys as one artifact. The default architecture before genuine org-level team autonomy justifies a split.

- **Independently deployable**: A property of a system component meaning it can be built, tested, and released without coordinating with or waiting on other components. The defining property of a micro-frontend in practice.

- **Micro-frontend**: An independently deployable, team-owned slice of a user interface. The unit of deployment and team ownership, not of file size or component scope.

- **Seam**: A boundary in a system at which two parts meet and can be changed independently. In MFEs, the integration seam is the boundary between the shell and a remote, or between two independently deployed units.

- **Distributed monolith**: An anti-pattern where a system is split into nominally independent services or remotes, but the parts remain so tightly coupled that they must be deployed together, combining the coordination cost of a distributed system with none of the delivery speed.

- **Shell**: The host application that owns the top-level routing surface and composes one or more remote micro-frontends into a coherent UI. Typically owned by the platform team.

- **Remote**: A micro-frontend application that is composed into the shell at runtime. Owned by a stream-aligned team. Exposes a mount/unmount interface to the shell.

- **Coupling**: The degree to which one component depends on another. High coupling means changes in one component require changes in another. The goal of team and architectural boundaries is to minimize coupling across boundaries.

- **Cohesion**: The degree to which the parts of a component belong together. High cohesion means a module or team owns a self-contained slice of value. The goal of team and architectural design is to maximize cohesion within boundaries.

---

## Going deeper

**Read:** The original paper by Melvin Conway ("How Do Committees Invent?") is short and readable, and it's worth seeing the primary source before engaging with the secondary literature. *Team Topologies* by Skelton and Pais is the best single reference for turning the Conway observation into operational team design. Ruth Malan's writing on Conway's Law and software architecture is worth finding.

**Practice:** Run the workflow from this lesson on your own org. Draw the team communication map with real names and real Slack channels. Predict the architecture Conway implies. Compare it to the codebase as it actually exists. The gap between prediction and reality is almost always diagnostic of something.

**Bridge to Rung 4:** Once you know *that* the team structure implies a split, you need to know *where* exactly the seams should fall within the product's domain. Rung 4 addresses this: how to find the natural seams by cutting along business-domain and team-ownership lines — high cohesion, loose coupling, stable contract — and how to recognize when the right conclusion is that there is no seam worth cutting at all.
