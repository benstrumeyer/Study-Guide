# L10 — Choosing, Blending, and Evolving Architectures — Staff-Level Judgment

> **Architecture is not a destination**: every real system is a snapshot of an ongoing negotiation between what the team needs now and what the business will need next.

**Tier:** Master  ·  **Lesson handle:** Take a real or hypothetical system and write a phased evolution plan from a big ball of mud to its fitting end-state, naming the trigger signal that justifies each migration step and the fitness function that would tell you the step is actually working.

---

## Intuition

Imagine a city that started as a medieval trading post — a single market square where everything happened in one place. As more people arrived, buildings clustered around the square. Some were shops, some were homes, some were both. There was no plan; the city grew by accretion, each new building solving an immediate need. This is the big ball of mud. It works, right up until it doesn't.

As the city prospered, a cathedral went up — built to last centuries, with a clear separation between nave, choir, and transept. Later a train station appeared, designed around the flow of passengers, with arrival platforms logically separated from departure platforms. A financial district formed with its own internal structure. And a freeway bypassed all of it, connecting the city to neighboring towns without penetrating the old quarter at all.

What you now have is not a single unified city-plan. You have zones, each governed by the rules that made sense when it was built, each serving a different kind of activity, all of them coexisting. The cathedral does not need to run train schedules. The freeway does not need to know about the zoning of the financial district. They communicate at their edges — roads, sidewalks, power lines — and each internal zone can evolve without tearing the whole city apart.

Real software systems work exactly like this. You almost never get to design from scratch. You inherit the market square, you add the cathedral wing when the team is large enough to coordinate the construction, and you build the freeway only when the volume of traffic demands it. Staff-level architecture judgment is knowing which zone you are in, what the next zone should be, what signal tells you it is time to move, and how to build the transition without closing the city down.

---

## What's Actually Happening

### Every Real System Is a Hybrid

The catalog of architectural styles — layered/n-tier, hexagonal (ports and adapters), clean/onion, the monolith, the modular monolith, service-oriented architecture, microservices, event-driven architecture, CQRS, event sourcing, serverless/FaaS, and pipeline/pipes-and-filters — is a reference grammar, not a menu you pick one item from. Real systems mix these styles deliberately, often in different parts of the same codebase.

A mature e-commerce platform might be:

- A **modular monolith** for the catalog and inventory domains, deployed as a single process because the team is small and the coupling between catalog rules and inventory rules is genuinely high.
- A set of **microservices** for checkout and payment, because those domains have strict SLA requirements, independent scaling needs, and compliance audit trails that make isolation worth the operational cost.
- **Event-driven** at the seam between the order service and the warehouse service, because those two systems are run by different teams on different release cadences and should not share a synchronous call path.
- **CQRS with event sourcing** inside the order service, because the business needs a complete audit log of every state transition and the query patterns for order history are radically different from the write patterns.
- **Serverless functions** for the email notification pipeline, because it fires infrequently and the operational overhead of a standing service is not justified.
- **Pipes-and-filters** inside the data warehouse ingestion layer, because the data engineering team thinks in terms of transformations and the step-by-step composition of filters is exactly right for that domain.

This is not architectural confusion. This is architectural maturity. Each zone was chosen for reasons that fit its constraints. The skill is making those reasons explicit so that the next engineer — or the future version of you — can understand why a zone looks the way it does and what would have to change before it makes sense to change the architecture.

### The Big Ball of Mud and Why It Exists

A big ball of mud is a system where there is no discernible architecture — any part of the code can call any other part, the domain model is implicit in the database schema, and every change requires understanding a terrifying amount of global context. It is the default outcome of sustained delivery pressure without sustained architectural investment.

The big ball of mud is not stupid. It usually starts as the right call: move fast, ship, iterate. The mistake is failing to recognize the moment when the accumulated coupling starts costing more than it saves. The signals are:

- Feature velocity slows dramatically even though the team is growing.
- Bug fixes in one area reliably break unrelated areas.
- Onboarding a new engineer to make a meaningful contribution takes months.
- You cannot deploy one part of the system without deploying all of it, and full deployment is frightening.
- The team's oral tradition — "don't touch that module, only Dave understands it" — is load-bearing infrastructure.

### The Strangler Fig Migration

The strangler fig is a plant that grows around a host tree. It starts from seeds dropped by birds in the canopy, sends tendrils down the outside of the host, eventually surrounds it, and when the host dies the fig stands independently, hollow in the middle but structurally complete. Martin Fowler named this pattern after observing that you can migrate a legacy system the same way: build the new behavior around the old system, redirect traffic to the new parts incrementally, and eventually the old system is no longer called by anything and can be deleted.

The mechanics are:

1. **Place a facade in front of the legacy system.** Every request hits the facade first. Initially the facade passes everything through to the legacy system unchanged.
2. **Identify a bounded slice of behavior** that can be extracted — a domain, a workflow, a capability. Extract it into the new style (a module, a service, a cleaner layer).
3. **Redirect traffic for that slice at the facade.** The facade now routes some requests to the new implementation. The legacy system still handles everything else.
4. **Validate the new implementation** against the old one. Run them in parallel if necessary, comparing outputs.
5. **Delete the legacy code path** for that slice. The facade's routing table shrinks by one entry.
6. **Repeat** until the legacy system handles nothing and can be removed.

The facade is critical. Without it you end up doing a big-bang rewrite, which is how projects die. With it you always have a working system, the migration is reversible at any slice, and you can stop at any point if priorities shift.

### Evolutionary Architecture and Fitness Functions

An evolutionary architecture is one that can adapt to change because it was designed to be measurable. The term comes from Neal Ford, Rebecca Parsons, and Patrick Kua's book of the same name. The central concept is the **fitness function**: an automated check that tells you whether a structural property you care about is still intact.

Fitness functions are not business tests. They are tests of architectural properties:

- **Coupling:** No module in the catalog domain imports anything from the payment domain. Enforced by an automated import analysis that runs in CI.
- **Cohesion:** The average size of a module's public surface area is below a threshold. Measured by a script that counts exported symbols.
- **Latency:** The p99 latency of the order creation endpoint stays below 200ms under a synthetic load test. Measured in the build pipeline.
- **Blast radius:** A single service outage does not degrade more than one user-facing feature. Verified by chaos engineering runs in a staging environment.
- **Deployability:** Any service can be deployed independently without a coordinated release. Verified by a test that deploys services in random order and runs integration tests.

Fitness functions transform architecture from a document that gets written once and ignored into a living constraint that the codebase enforces. Without them, evolutionary architecture is just a philosophy. With them, it is an engineering discipline.

### Architecture Decision Records

An Architecture Decision Record (ADR) is a short document that captures one architectural decision: the context that made the decision necessary, the options that were considered, the choice that was made, and the consequences — both the benefits and the costs accepted. ADRs are stored alongside the code, typically in a directory called `docs/decisions/` or `adr/`, and they are numbered sequentially.

The canonical structure (from Michael Nygard's original proposal):

- **Title:** Short noun phrase, e.g. "Use the outbox pattern for cross-service events."
- **Status:** Proposed / Accepted / Deprecated / Superseded By ADR-042.
- **Context:** What is the situation that forced this decision? What constraints and forces are at play?
- **Decision:** What exactly did we decide?
- **Consequences:** What becomes easier? What becomes harder? What new obligations do we accept?

ADRs serve two purposes. In the present, they force you to make your reasoning explicit, which often reveals that the reasoning is shaky and the decision needs more thought. In the future, they tell a new team member — or a senior engineer doing a code review eighteen months later — why the code looks the way it does. Without ADRs, that context lives only in the memory of the people who were in the room, and it leaks away as people leave the team.

### Conway's Law and Team Topology

Melvin Conway observed in 1967 that "organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations." This is Conway's Law, and it is one of the most reliable empirical observations in software engineering.

The implication is profound: if you want a modular architecture, you need a modular organization. If two teams share ownership of a module, that module will be pulled in two directions and will become incoherent over time. If a team owns multiple disconnected modules, the modules will develop hidden coupling because the team finds it convenient. The architecture reflects the team's daily communication patterns, not the ideal diagram on a whiteboard.

Team Topology (Matthew Skelton and Manuel Pais) turns this into a prescriptive framework. It names four fundamental team types:

- **Stream-aligned teams** own a product slice end-to-end and are responsible for delivering value continuously. These teams own services or domains.
- **Platform teams** provide internal infrastructure (deployment pipelines, observability, databases-as-a-service) that reduces the cognitive load of stream-aligned teams.
- **Enabling teams** are temporary structures that help stream-aligned teams adopt a new capability — a new technology, a new practice — and then dissolve.
- **Complicated-subsystem teams** own a component that requires deep specialist knowledge (a machine learning model, a custom database engine) and whose complexity justifies a dedicated team.

The inverse Conway maneuver is the practical advice that follows: before you redesign the architecture, redesign the team structure to mirror the target architecture, and the architecture will follow. If you want a microservices architecture with clear service ownership, first give each service a clear team owner. The architecture will evolve to match.

### Reversibility and Blast Radius

Two questions every architectural decision should be able to answer:

**How reversible is this?** Some decisions are cheap to reverse: you can rename a module, extract a class, change a configuration value. Some are expensive: you have committed to a database engine, a wire protocol, or a physical deployment model that other systems now depend on. Expensive-to-reverse decisions deserve proportionally more analysis before you make them. Cheap-to-reverse decisions can be made quickly and corrected if they are wrong.

The useful mental model is Jeff Bezos's "two-door" distinction: a one-way door is a decision you cannot walk back through; a two-way door is a decision you can reverse easily. Make one-way door decisions slowly and carefully. Make two-way door decisions fast and empirically.

**What is the blast radius?** If this decision is wrong, how much of the system does it affect? A choice of sorting algorithm inside a single function has a blast radius of one function. A choice of event schema in a shared event bus has a blast radius of every system that consumes that event. Decisions with large blast radii deserve more rigor: more alternatives considered, more review, more explicit documentation, more fitness functions to detect if the decision is aging poorly.

### Migration Paths: The Standard Progression

There is a well-worn path that successful systems travel. Not every system needs to travel the whole road, and the right stopping point depends on the system's actual characteristics. But understanding the path helps you recognize where you are and what the next move looks like.

```mermaid
stateDiagram-v2
    [*] --> BigBallOfMud
    BigBallOfMud --> LayeredMonolith: onboarding takes months
    LayeredMonolith --> ModularMonolith: cross-feature changes<br/>keep colliding
    ModularMonolith --> SelectiveServices: one module has a<br/>real scaling or team reason
    SelectiveServices --> EventDrivenSeams: cross-service calls<br/>couple availability
    EventDrivenSeams --> ServiceMeshCQRS: scale and audit<br/>needs justify the cost
```

*Each transition is earned by a named trigger signal, not a default progression — most systems should stop well before the last state.*

**Stage 1: Big Ball of Mud**
One process, one database, no enforced boundaries, fast to build, slow to change. The right architecture for a proof of concept or an early-stage product where the domain is not yet understood.

**Stage 2: Layered Monolith**
The code is organized into layers — typically presentation, application, domain, and infrastructure — with dependencies pointing in one direction. Changes are still easier to reason about because you know where business logic lives. This is a meaningful improvement over the ball of mud that costs almost nothing to achieve. It is the right baseline for any new project.

**Stage 3: Modular Monolith**
The monolith is divided into modules with explicit, enforced interfaces. Each module owns its own data (or at least its own schema). Cross-module calls go through the module's public API, never directly to its internals. The system is still one process and one deployment, but the internal structure mirrors the domain. This is where most teams should live: it captures most of the organizational benefits of microservices (clear ownership, explicit interfaces, independent evolution of internals) at a fraction of the operational cost.

**Stage 4: Selective Service Extraction**
One or two modules are extracted into separate services, because those specific modules have a compelling reason: genuinely different scaling requirements, a need for a different technology stack, compliance isolation, or a separate team that cannot share a deployment cadence. The rest of the system remains a modular monolith. The extracted services communicate with the monolith via well-defined APIs. This is not microservices — it is a pragmatic hybrid.

**Stage 5: Event-Driven Seams**
Where extracted services need to communicate but coupling is a risk — because the services are owned by different teams, or because the interaction is high-volume and synchronous coupling would create fragility — event-driven communication replaces synchronous calls. The service publishes a domain event; interested consumers react. Neither service knows about the other directly.

**Stage 6: Full Service Mesh with CQRS/ES where justified**
At very large scale and with very mature engineering, services proliferate, a service mesh handles the operational complexity of inter-service communication, and domains that have compelling audit or query-separation needs adopt CQRS and event sourcing locally. This stage is genuinely expensive to reach and maintain. Most systems do not need to go here. The ones that do are usually operating at a scale where the cost is justified by necessity.

---

## The Workflow (copy this)

Use this procedure when you are evaluating an existing system's architecture or planning an evolution.

**Step 1: Map the current architecture honestly.**
Draw the actual system, not the ideal one. What are the modules, services, or layers that currently exist? What are the actual dependencies — not the intended ones, but the ones that exist in the code today? Tools like dependency analysis scripts, import graphs, or database query logs can help. Be willing to be embarrassed by what you find.

**Step 2: Name the style (or styles) that currently predominate.**
Is this a layered monolith? A ball of mud with a layered facade? A modular monolith with a few extracted services? A distributed monolith that was meant to be microservices? Name it honestly. You cannot improve what you cannot describe.

**Step 3: Identify the pain signals.**
What is actually hurting right now? Slow feature velocity? Deployment fear? Incident blast radius? Inability to scale a specific component? On-call alerts that cross team boundaries in confusing ways? Be concrete. Architecture migrations are expensive; they need to be justified by real, specific pain, not aesthetic preference.

**Step 4: Identify the next migration step — only one.**
Given the current style and the current pain, what is the minimum architectural change that would address the most acute pain? One step at a time. Extract one module. Introduce one event-driven seam. Add one fitness function. Do not plan a five-year architectural transformation; plan the next move.

**Step 5: Name the trigger signal.**
What observable condition would tell you that it is time to take this step? Not "when we feel like it," but a specific, measurable threshold. Feature lead time over X weeks. Incident count in a zone over Y per quarter. Deployment failure rate above Z percent. Teams blocking each other more than N times per sprint. The trigger signal makes the decision objective and legible to everyone on the team.

**Step 6: Design the fitness function.**
What automated check would tell you, after the migration step is complete, that the step is actually working? Define this before you start the migration. If you cannot define a fitness function for the step, you do not yet understand clearly enough what you are trying to achieve.

**Step 7: Write the ADR.**
Before you build anything, write an Architecture Decision Record. State the context, the options you considered, the decision, and the consequences. Store it in the repository. Review it with the team. If you cannot defend the decision in writing, do more thinking before building.

**Step 8: Execute the strangler fig.**
Place the facade, extract one slice, validate, delete the legacy path, repeat. Never do a big-bang rewrite. Never build the new system from scratch while the old system runs and then cut over. Always migrate incrementally.

**Step 9: Monitor the fitness functions.**
After each migration step, verify that the fitness functions pass. If they do not, the step is not done. If new pain signals emerge, add new fitness functions.

**Step 10: Revisit and repeat.**
Architecture is never done. Set a recurring review cadence — quarterly, or after each major product milestone — where you re-examine the map, re-evaluate the pain signals, and decide whether the next migration step is now warranted.

---

## Produce the Artifact

The lesson handle for this rung is: **take a real or hypothetical system and write a phased evolution plan from a big ball of mud to its fitting end-state, naming the trigger signal that justifies each migration step and the fitness function that would tell you the step is actually working.**

Here is how to actually produce it.

**Choose a system.** If you have a real system at work, use it. If not, use a classic hypothetical: an e-commerce platform, a social media feed, a ride-sharing backend, a hospital patient-records system. Choose something with enough moving parts to be interesting.

**Write Phase 0: Honest current state.** Describe the system as it actually is. Do not describe the intended architecture — describe what exists. Use the style vocabulary from this guide: "this is a big ball of mud organized roughly around the database schema, with approximately 40 tables that are accessed by every module, no enforced domain boundaries, and a single deployment artifact."

**Write Phase 1: Layered Monolith.** Describe what you would do first. Introduce a layered structure. Name the layers. State the rule that enforces the layering (e.g., "business logic is forbidden from importing anything in the infrastructure layer directly; it uses repository interfaces"). Name the trigger signal: "we will do this when onboarding a new engineer to make a bug fix takes more than two days." Name the fitness function: "an automated import graph analysis confirms that no class in the domain layer imports a class from the infrastructure layer; this runs in CI on every pull request."

**Write Phase 2: Modular Monolith.** Describe how you would introduce explicit module boundaries. Name two or three modules corresponding to domain concepts. State the rule enforcing the module boundary. Name the trigger signal: "we will do this when two different features in the same sprint are blocked waiting for each other because they touch the same areas of code." Name the fitness function: "an automated check confirms that no module imports the internal packages of another module; only public API packages are permitted as cross-module dependencies."

**Write Phase 3 (if warranted): Selective Service Extraction.** Choose one module that has a genuine reason to be a separate service. Be honest about the reason — not "because microservices are modern" but because this specific module has a different scaling profile, requires a different technology, or is owned by a team that cannot share a deployment cadence. Name the trigger signal and the fitness function.

**Write the end-state.** Describe what the system looks like when it has reached the architecture that fits it best. For many systems, this is a modular monolith with one or two extracted services and a handful of event-driven seams. For others, it might go further. The end-state should be justified by the system's actual requirements, not by architectural fashion.

**Sanity-check against Conway's Law.** For each phase, ask: does the team structure support this architecture? If the modular monolith has three modules, are there three teams or sub-teams with clear ownership? If not, note the organizational change required alongside the technical change.

A finished artifact for a typical mid-size SaaS might look like four or five phases, each with two or three sentences of context, a named trigger signal, a named fitness function, and a brief note on the team structure implication. It should fit on two or three pages. If it is longer, you are being too prescriptive about implementation details; if it is shorter, you are glossing over the hard parts.

---

## Pitfalls

1. **Resume-driven architecture.** Choosing a technology or style because it is exciting or because it would look good on a resume, rather than because it solves a real problem. Microservices, event sourcing, and Kubernetes are all excellent technologies — and all genuinely wrong for most early-stage teams. The question is never "is this a good technology?" but "does my team's actual problem require this?"
*Fix:* Before adopting any new architectural style, write down the specific pain it will address. If you cannot name the pain concretely and show data that it exists, do not adopt the style.

2. **Cargo-cult architecture.** Copying the architecture of a company you admire without understanding the constraints that drove it. Netflix's microservices architecture exists because Netflix operates at a scale where the operational cost of hundreds of services is cheaper than the cost of coupling across teams of thousands of engineers. Below that scale, the same architecture is a massive liability.
*Fix:* When you read an architecture case study, ask "what was the scale, team size, and specific constraint that made this the right answer?" If those conditions do not match your situation, the architecture probably does not match either.

3. **The distributed monolith.** Splitting a ball of mud into services without first establishing clean domain boundaries, so the services are tightly coupled to each other — sharing databases, making synchronous calls across every boundary, needing coordinated deployments. This is worse than the original monolith: you have all the operational complexity of microservices with none of the autonomy benefits.
*Fix:* The modular monolith is the prerequisite for microservices. If your modules are not cleanly separated in the monolith, extracting them into services will not fix the coupling; it will just make the coupling a network call instead of a function call.

4. **Architecture by PowerPoint.** Designing the ideal target architecture in a beautiful diagram and then attempting to migrate the real system to it in a single big-bang effort. The diagram never survives contact with the reality of a decade-old codebase.
*Fix:* The strangler fig. Always. One slice at a time. The architecture diagram is a target, not a plan. The plan is the incremental migration path.

5. **Fitness functions as theater.** Writing fitness functions that check obvious things that no one would ever violate, or that check properties of the code rather than properties of the running system. An import rule that says "do not import from another module" is valuable. A fitness function that checks that a file is named correctly is noise.
*Fix:* A fitness function should check a property that has actually been violated in the past, or that you have a specific reason to believe could be violated in the future under pressure. If you cannot imagine a scenario where the function would fail, it is probably not checking a real constraint.

6. **Ignoring Conway's Law.** Designing a modular architecture without designing the corresponding team structure, then wondering why the module boundaries keep getting violated. Boundaries that are not enforced by team ownership and incentives will erode under the pressure of delivery deadlines.
*Fix:* For every major architectural boundary, name the team that owns each side. Make the ownership explicit in the ADR. Review it at the regular architecture cadence.

7. **Treating all migration steps as equal urgency.** Not every step on the migration path needs to happen now. Prematurely extracting services or introducing event sourcing before the team has the operational maturity to manage them will create more problems than it solves.
*Fix:* Use the trigger signal discipline. Each migration step is justified by a specific observable condition. Do not take the step before the trigger fires.

8. **Skipping the ADR.** Making a significant architectural decision in a Slack thread or a verbal conversation, with no written record. Eighteen months later, no one remembers why the system is structured the way it is, and the next architect makes the same mistake the previous one avoided.
*Fix:* Any decision that would take more than a sprint to reverse is worth an ADR. The ADR does not need to be long; it needs to be written down and stored where future engineers can find it.

---

## Terms Used

- **Big ball of mud:** A system with no discernible architecture — any part of the code can call any other part, boundaries are implicit or absent, and global context is required to understand any change.
- **Strangler fig pattern:** An incremental migration strategy in which new behavior is built around the legacy system behind a facade, traffic is redirected slice by slice to the new implementation, and the legacy code is deleted when it is no longer called.
- **Evolutionary architecture:** An architecture designed to change — characterized by explicit fitness functions that enforce desired structural properties automatically over time.
- **Fitness function:** An automated check that measures whether a specific architectural property is intact. Runs in CI or as a scheduled test. Analogous to a unit test, but for architectural constraints rather than business logic.
- **Architecture Decision Record (ADR):** A short document stored in the repository that captures the context, options considered, decision made, and consequences of a single architectural choice.
- **Conway's Law:** The empirical observation that a system's architecture tends to mirror the communication structure of the organization that built it.
- **Inverse Conway maneuver:** The deliberate strategy of designing the team structure to mirror the desired target architecture, so that the architecture will evolve to match.
- **Team Topology:** A framework (Skelton and Pais) that categorizes teams as stream-aligned, platform, enabling, or complicated-subsystem, and prescribes interaction modes between them to minimize cognitive load.
- **Modular monolith:** A monolithic deployment in which the codebase is divided into modules with explicit, enforced interfaces and (ideally) per-module data ownership. A pragmatic intermediate between the ball of mud and microservices.
- **Distributed monolith:** The antipattern of extracting a ball of mud into services without first cleaning up the coupling, resulting in services that are tightly coupled to each other and must be deployed in coordination.
- **Blast radius:** The scope of impact if an architectural decision proves wrong, or if a component fails. A key input to how much rigor a decision deserves.
- **Reversibility:** The ease with which an architectural decision can be undone. One-way-door decisions are expensive to reverse and deserve more up-front analysis.
- **Resume-driven architecture (RDA):** The antipattern of adopting a technology or style for career reasons rather than because it solves a real problem.
- **Cargo-cult architecture:** Copying the architecture of an admired organization without understanding the specific constraints that made that architecture appropriate for them.
- **Trigger signal:** A specific, measurable observable condition that justifies taking the next migration step. Makes the decision to migrate objective rather than taste-driven.
- **Strangler facade:** The proxy layer placed in front of a legacy system during a strangler fig migration. All traffic enters through the facade, which routes some slices to the new implementation and the rest to the legacy system.
- **Domain event:** A record of something that happened in the domain, used as the unit of communication in event-driven architectures. Named in past tense (OrderPlaced, PaymentFailed).
- **Hexagonal architecture (ports and adapters):** An architectural style in which the application core is isolated from the outside world by ports (interfaces) and adapters (concrete implementations). Neither the database nor the HTTP layer is visible to the core domain logic.
- **CQRS (Command Query Responsibility Segregation):** Separating the write model (commands that change state) from the read model (queries that return data). Allows each to be optimized independently.
- **Event sourcing:** Persisting the state of a system as an append-only log of domain events, from which the current state is derived by replaying. Provides a complete audit trail and enables time-travel queries.
- **Pipes and filters:** An architectural style in which data flows through a sequence of processing steps (filters), each connected by channels (pipes). Naturally compositional and easy to test in isolation.
- **Serverless / FaaS:** A deployment model in which individual functions are deployed and invoked on demand, with the platform handling provisioning, scaling, and billing per invocation.

---

## Going Deeper

### Practice before you stop

**Read and implement:**
- Read *Building Evolutionary Architectures* by Ford, Parsons, and Kua. Do not just read — pick one fitness function from your current project and implement it in CI before you put the book down.
- Read *Team Topologies* by Skelton and Pais. Draw your current team structure. Draw your current architecture. Compare them. The gaps are your risk surface.
- Read Michael Nygard's original ADR post and then write three ADRs for decisions already made in a system you work on. The act of writing them retroactively will teach you what information future engineers will need.
- Study the strangler fig pattern in Martin Fowler's catalog (martinfowler.com/bliki/StranglerFigApplication.html). Then find one thing in a system you work on that could be strangled and sketch the migration.

**Practice producing the artifact:**
- Take a system you know well — ideally one with some accumulated messiness — and produce the full phased evolution plan described in the Produce the Artifact section. Write it in a document, not just in your head. Show it to a senior engineer and ask them to challenge the trigger signals and fitness functions.

**Develop your intuition for when to stop:**
- The hardest judgment at this rung is knowing which stage on the migration path is the right stopping point for a given system. Practice by reading architecture post-mortems — both "we migrated to microservices and regretted it" and "we stayed with a monolith and regretted it." Stack Overflow Engineering Blog, Shopify Engineering, and the USENIX/ACM digital libraries are good sources. The pattern you are looking for: what were the specific conditions under which each choice became the wrong one?

### You are now your own coach

You have covered the full arc: from the first principles of layering, through the flexibility of hexagonal design, through the isolation of service boundaries, through the asynchrony of event-driven systems, through the read/write separation of CQRS and the auditability of event sourcing, and finally to the master-level skill of knowing when and how to combine, evolve, and migrate between all of these.

There is no Rung 11. What comes next is not a higher rung — it is a wider field. You will encounter systems where the right answer is not on any rung of this ladder, and you will have to construct the answer from first principles. You will encounter organizational constraints that make the technically correct choice impossible and force you to find the best solution within real constraints. You will encounter legacy systems where the strangler fig is the only path and the facade itself is a multi-year project.

The practice that makes a master is not reading more architecture books. It is building the habit of explicit reasoning — naming the style, naming the pain, naming the trigger, naming the fitness function, writing the ADR — every time you make a significant choice. And then revisiting those records, honestly, six months later, to ask: was I right? What did I miss? What would I tell myself if I were starting this decision over?

The engineers who grow beyond master level are the ones who treat their own past decisions as data. Not as things to be defended, but as experiments whose results are now available. Your architecture decisions are a corpus of evidence about your own judgment. Read that corpus critically. The patterns you find there — the assumptions you consistently get right, the constraints you consistently underestimate — are the private curriculum of your continued growth.

Build systems that are honest about what they are. Migrate them when the evidence is clear. Document why. And keep reading the evidence.
