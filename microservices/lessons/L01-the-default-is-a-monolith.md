# L01 — The Default Is a Monolith

> **The architecture that woke you up at 2am**: a single call to "the other service" is not a function call — it is a network hop that can be slow, lost, or never answered, and your system had no plan for any of those.

**Tier:** Beginner  ·  **Lesson handle:** A half-page note contrasting a function call vs a network call across speed / reliability / transactionality / observability, plus a one-paragraph statement of what microservices buy and who should not adopt them yet.

---

## Intuition

Imagine a company of twenty people all sitting in one large open-plan room. The accountant needs a number from the engineer. She swivels her chair, says "hey, what's the Q3 infra spend?", and gets an answer in three seconds. The engineer can hand over the spreadsheet physically. If they need to finalize a contract together, they can do it at the same desk, both looking at the same document, signing in the same moment. If something goes wrong mid-transaction — someone spills coffee on the paper — they both know it immediately. Nothing was "lost in transit."

Now imagine that company has grown to five hundred people spread across twelve buildings on opposite sides of a city. The accountant cannot shout across buildings. Instead, she writes a letter, puts it in an envelope, hands it to the courier service, and waits. The courier might deliver it today, tomorrow, or — if there is a transit strike — never. The engineer in building seven might be away sick when the letter arrives. The letter might arrive twice if the first courier reported it lost. If the accountant and the engineer need to finalize a contract together, they cannot both hold the pen at the same moment — they have to send drafts back and forth, each carrying the risk that the other party changes something in between. Any "transaction" spanning both buildings is a negotiation protocol, not a single atomic act.

That is the entire story of microservices in one analogy. The open-plan room is a monolith. The twelve buildings connected by courier mail are a microservices system. Neither is wrong. The twelve-building setup is the *only sensible answer* once you genuinely have five hundred people who cannot all sit together. But if you are a twenty-person company, building twelve buildings "for scale" is not forward-thinking — it is paying the courier bill, the lease on eleven extra buildings, and the management overhead of inter-building logistics, in exchange for exactly zero benefit, because you have not yet hit the problem those buildings solve.

This lesson is about understanding that exchange rate clearly enough to make the right call.

---

## What's actually happening

### What a microservice actually is

The word "microservice" gets used loosely enough that it is worth pinning down. A microservice has three defining properties, and all three must hold simultaneously:

**It is independently deployable.** You can take the code for this service, build it, and put a new version into production without touching, rebuilding, or redeploying any other service. If deploying your "order" service requires you to also deploy your "inventory" service at the same time because they share a library or a database schema, you do not have two independent microservices — you have one distributed monolith that just happens to run in two processes.

**It owns its data privately.** No other service reaches directly into its database. No other service reads or writes its tables. The only way to get data into or out of the service is through the API or events the service exposes. This is the rule that feels the most inconvenient, and it is the most important one. We will spend an entire lesson on it at rung 4.

**It is reachable only through a well-defined interface.** That interface is usually an HTTP API, a gRPC interface, or a message channel — something that could, in principle, be consumed by a completely different programming language or runtime. There is no "just import the class directly."

When all three hold, you have something genuinely useful: a unit of software that a small team can understand completely, deploy on its own schedule, and evolve without negotiating with every other team in the company. When even one does not hold, you are paying the distributed-systems tax without collecting the organizational benefit.

### The real benefit is organizational, not technical

This is the insight that most introductions to microservices bury or omit entirely: **microservices solve a people-coordination problem, not a code-quality problem.**

A monolith, even a well-structured one, eventually creates a deployment bottleneck. Team A wants to ship a new feature on Thursday. Team B has a half-finished refactor in the same codebase. Team C just introduced a bug that breaks the CI pipeline. Nobody ships until the pipeline is green, and the pipeline cannot be green until Team C fixes their bug, which takes until Monday. Meanwhile, Team A's Thursday deadline slips, Team B's refactor sits in a branch for a week accruing merge conflicts, and everyone is frustrated.

Microservices dissolve this bottleneck by making deployment boundaries match team boundaries. If each team owns one service (and only one team touches that service), then Team A deploying their service has no dependency on Teams B or C at all. Team A ships Thursday. Team C fixes their bug on their own schedule. The deployment pipeline for each service is small, fast, and owned by one team who can keep it green.

This is Conway's Law in action: the architecture of a system tends to mirror the communication structure of the organization that builds it. Microservices architecture is, at bottom, a deliberate choice to make your software structure match your org chart so that team autonomy is preserved at the code level.

The implication is immediate and important: if you have one team, or two teams who collaborate closely and share context freely, you do not have the bottleneck that microservices solve. You are paying the tax without collecting the benefit.

### The operational tax — a preview

When you cross a process boundary and send a message over the network instead of calling a local function, four things that were free become expensive:

**Speed.** A function call within a process completes in nanoseconds or microseconds. A network call, even on a fast internal network, takes milliseconds — often tens of milliseconds under real load. At the scale of a user request that requires chaining five service calls to complete, you have introduced latency that did not exist before.

**Reliability.** A function call either returns or throws an exception — it completes. A network call can fail at any point: the DNS lookup fails, the TCP connection times out, the packet is lost, the remote service is overloaded and drops the request, the response is returned but your read times out before it arrives. A local function call has one failure mode (exception). A network call has dozens.

**Transactionality.** Within a single process with a single database connection, wrapping two operations in a transaction is trivial — either both happen or neither happens. Across two services with two databases, there is no such primitive. If service A writes its record and then calls service B which fails, service A's write has already happened. Rolling it back requires you to know it happened, to have a compensating operation, and to have a mechanism to invoke it. This is an entire discipline (sagas, the transactional outbox) that does not exist in monolith-land because it does not need to.

**Observability.** If a monolith throws an exception, the stack trace tells you exactly where in the code the failure happened. If a request flows through five services and something goes wrong, a stack trace tells you that *this service* failed — but not why it was called, what upstream service triggered the call, or what the overall request was trying to accomplish. Making a distributed system debuggable requires deliberate instrumentation: distributed tracing, correlation IDs, structured logging. None of this is automatically there.

Rung 2 will go through each of these dimensions in depth. For now, the key insight is: none of these costs are zero, and they do not disappear as your system matures. They are structural properties of crossing a process boundary. You pay them every day.

### The modular monolith: the smart default

A modular monolith is a single deployable unit whose internal structure is deliberately divided into well-isolated modules with clean, explicit interfaces between them. Think of it as the open-plan office with a clear desk arrangement: the accounting team sits together, the engineering team sits together, and there is a norm that teams communicate through defined channels rather than shouting across the room randomly. It is still one building, so you can still have impromptu face-to-face conversations. But the structure is clean enough that, if you ever did need to move the accounting team into a separate building, you could do it — because the interface between them and everyone else is already explicit.

This is the critical property: a well-structured modular monolith preserves the **option** to extract a service later. If your module boundaries are clean — no circular dependencies, no "just reach into the other module's database directly," clearly defined public interfaces — then extracting a module into a service is a matter of adding a network transport layer to an interface that already exists. If your module boundaries are a tangle of implicit dependencies, extracting a service requires first untangling that mess, which is often harder than extracting from a well-structured monolith.

The modular monolith is the right default because:
- It costs you nothing extra to build — good module structure is just good engineering.
- It retains the full operational simplicity of a single deployment: one build, one deploy, one database (or a small number of known databases), one observable stack trace.
- It keeps the option open without forcing the hand.

You move right on the spectrum — toward services — when you hit a concrete, named pain point that the monolith genuinely cannot solve and a service genuinely would. Not speculatively. Not because the architecture looks more impressive. Under actual pressure.

### The spectrum, not the binary

It is tempting to think of "monolith" and "microservices" as two boxes you choose between. In practice they are endpoints on a spectrum, and real systems live anywhere on it:

```
Monolith
  → Modular monolith        (one deploy, clean internal module boundaries)
    → A few coarse services  (2–5 services, each substantial, team-sized)
      → Fine-grained microservices  (dozens or hundreds of small services)
```

Most teams should live somewhere in the first two positions for a long time. The "a few coarse services" position is often the right answer for a mid-sized company that has hit genuine team-scaling pain but does not yet have the operational maturity (observability, service discovery, on-call runbooks, etc.) to run dozens of independent deployables.

Moving right on this spectrum should be driven by named, observable pressure — a specific team whose deploys are reliably blocked by another team, a specific component whose scaling needs are genuinely different from the rest of the system, a specific domain that is so stable and well-understood that extracting it into a contract is low-risk. Moving right speculatively, before those pressures are felt, is paying the tax early.

### The distributed monolith: the recurring villain

The worst outcome — and the most common one for teams who adopt microservices without understanding what they are buying — is the **distributed monolith**. This is a system that has all the operational complexity of microservices (network calls, independent processes, separate deployments) and none of the organizational benefit (you still have to deploy everything at once, because the services are tightly coupled).

The distributed monolith emerges in recognizable patterns:
- Services share a database: Team A's service writes directly to Team B's tables.
- Services share a code library that contains business logic, not just utilities, and must be versioned together.
- Deploying service A reliably requires also deploying service B, because they have implicit behavioral contracts not expressed in an API.
- A synchronous call chain runs through three or four services to complete a single user request — if any one is slow or down, the entire chain is affected.

The distributed monolith is the guide's recurring villain because it is what you get when you draw service boundaries too early, without understanding the domain, or when you enforce "microservices" as a structural rule without enforcing data ownership as its necessary companion. We will name it every time it appears.

### Greenfield decisions: the questions to ask

When you sit down with a new system and someone asks "should this be microservices?", the right move is not to look at the domain complexity and imagine the architecture. The right move is to ask three questions:

**How many teams will work on this system, and will they regularly block each other on deploys?** If it is one team, or two teams who share a sprint and a standup, the answer is almost certainly no — the bottleneck microservices solve does not exist yet. If it is six teams who already ship to different schedules, the conversation changes.

**How well is the domain understood?** This one is underrated. Microservices are hard to undo. If you cut service boundaries in month two of a new product, before you know which entities will be stable and which will churn, you will almost certainly cut them wrong. You will end up with services whose responsibilities overlap, or with synchronous chains that signal a wrong boundary (a single user action has to traverse three services because the concepts were incorrectly separated). Extracting from a modular monolith after six months of domain learning is far cheaper than re-merging services whose boundaries were wrong.

**What is the real scaling pressure?** "We might need to scale" is not a scaling pressure. "This specific component processes video and needs GPU-backed machines while everything else runs on commodity instances" is a scaling pressure. Real scaling pressures — the ones that make a service extraction worth the cost — are specific, measurable, and not solvable by vertical scaling or database optimization.

If none of those three pressures are present, the answer is: start with a modular monolith.

---

## The workflow (copy this)

When you are handed a greenfield system or asked to weigh in on an architecture decision, run through these steps before drawing any service boxes:

1. **Count the teams.** How many teams will independently own and ship parts of this system? Write that number down. If it is one or two, flag that the primary benefit of microservices (team deploy autonomy) is not yet in play.

2. **Assess domain clarity.** How long has the domain been understood? Is this a well-explored problem space (e-commerce, payments, user authentication) with known entity boundaries, or a new product where the data model will change significantly in the next six months? For new/unclear domains, write: *"Domain is not yet stable enough to cut service boundaries safely."*

3. **Name the real scaling pressures.** List every component someone claims "needs to scale independently." For each one, ask: can this be solved by adding an instance of the whole monolith, or by a read replica, or by an async worker process that is still part of the monolith's deployment? If yes, it is not a service extraction driver.

4. **Locate the deployment bottleneck.** Has the team actually experienced a deploy being blocked by another team's unrelated change? If not yet, note that this is the pain point to watch for, not to preempt.

5. **Default to modular monolith.** State the module structure you will use and the rules that will keep it clean: no cross-module database access, explicit public interfaces, no circular dependencies between modules.

6. **State the extraction trigger.** Write one sentence: "We will extract [Module X] into a service when [specific named condition]." That condition should be one of: a deploy bottleneck that has actually been experienced, a scaling need that cannot be met at the monolith level, or a security/compliance isolation requirement.

7. **Name the distributed-monolith risks.** If there is pressure to add services early, identify the most likely way the system becomes a distributed monolith — usually shared database access or implicit deploy coupling — and note it as a risk to guard against.

---

## Produce the artifact

Your deliverable for this lesson is a half-page comparison note. Use this template:

```
FUNCTION CALL vs NETWORK CALL — Comparison Note
================================================

                    | Function Call          | Network Call
--------------------|------------------------|----------------------------------
Speed               | Nanoseconds to         | Milliseconds; under load,
                    | microseconds           | tens of milliseconds per hop
--------------------|------------------------|----------------------------------
Reliability         | Completes or throws;   | Can time out, be lost, arrive
                    | one failure mode       | twice, or never be acknowledged;
                    |                        | dozens of failure modes
--------------------|------------------------|----------------------------------
Transactionality    | Wrap in a DB           | No primitive; both sides have
                    | transaction; atomic    | separate databases; failure mid-
                    |                        | operation requires compensating
                    |                        | logic (sagas, outbox)
--------------------|------------------------|----------------------------------
Observability       | Stack trace shows      | Stack trace shows only this
                    | exact call site and    | service; must instrument
                    | full call chain        | distributed tracing + correlation
                    |                        | IDs to reconstruct full request
--------------------|------------------------|----------------------------------

What microservices buy:
  Independent deployability for multiple teams. Each team ships their service
  on their own schedule without waiting for other teams' unrelated changes to
  stabilize. This is an org-scaling solution, not a code-quality solution.

Who should NOT adopt microservices yet:
  - Single teams, or two teams with a shared sprint
  - Systems in domains that are not yet well-understood (< 6-12 months old)
  - Systems with no real team-level deploy bottleneck
  - Teams without operational maturity to run distributed observability,
    on-call runbooks for N independent services, and service-level SLOs

Default recommendation for new/small systems:
  Modular monolith — one deploy, clean internal module boundaries, no
  cross-module database access. Preserves the option to extract later
  without paying the distributed-systems tax now.
```

Fill in or annotate any row based on what you observed in your own system. Add a sentence for each "what microservices buy" and "who should not adopt" entry that names a concrete example from your context.

---

## Pitfalls

**Pitfall 1: Resume-driven microservices**
The tell: the argument for microservices in the design doc is "it is the modern way" or "it will look good" — there is no named team bottleneck, no named scaling pressure, and the domain is new.
Fix: Require every service boundary decision to cite a specific named pain point. "Modern" is not a pain point. Ask: what is the deploy bottleneck we are solving, and when did we last experience it?

**Pitfall 2: Splitting before the domain is understood**
The tell: service boundaries are drawn in the first sprint, before the team has run a single full end-to-end flow in production. Months later, a user action has to traverse three services, each owned by a different team, and any schema change requires a coordinated multi-team release.
Fix: Treat the first version as a domain-learning exercise. Use a modular monolith to discover the natural joints in the domain. Extract services after you have evidence about what is stable and what changes together.

**Pitfall 3: Conflating microservices with good architecture**
The tell: a team adopts microservices and simultaneously stops caring about internal code quality, because "each service is small so it does not matter." Each service becomes a mini-monolith of its own with no tests, no module structure, and business logic scattered across handlers.
Fix: The principles of good software design — cohesion, low coupling, clear interfaces, tests — apply inside a service exactly as they apply inside a monolith. Microservices determine the deployment unit; they say nothing about code quality within that unit.

**Pitfall 4: Mistaking a deployment count for an architecture**
The tell: "We have twelve services, so we have a microservices architecture" — but four of them share a database, three of them are always deployed together, and one of them directly calls internal methods of another via a shared library.
Fix: Count the number of services that can be deployed independently, with no coordinated deploy required, and no shared database. That number is your real microservices count. The rest are a distributed monolith wearing a microservices costume.

**Pitfall 5: The distributed monolith by committee**
The tell: each team is told to own a service, so they each build one. But nobody owns the rule about data isolation, so naturally teams start querying each other's tables for convenience. Six months later, every service reads from three databases it does not own, and changing any schema requires coordinating every team simultaneously.
Fix: Data ownership is not optional. Establish — and enforce — the rule that a service's database is private to that service before the first cross-database query gets merged. Convenience queries are the distributed monolith's entry vector.

**Pitfall 6: Preemptive fine-grained splitting**
The tell: on a greenfield system, the initial design has twenty-three services, each responsible for one entity type. The team of four engineers now has to set up twenty-three repositories, twenty-three CI pipelines, twenty-three deployment configurations, and twenty-three on-call runbooks before a single user can sign up.
Fix: If you are extracting services, err far on the side of coarse. Two or three large, well-scoped services are almost always better than twenty small ones for a team that has not yet built the operational muscle to run a distributed system. You can split a coarse service later; merging fine-grained services that turn out to be wrong is painful.

---

## Terms used

- **Microservice**: A unit of software that is independently deployable, owns its own data privately, and is reachable only through a well-defined API or message interface.

- **Monolith**: A system deployed as a single unit — one build artifact, one process (or a small number of identical processes for load). Not inherently bad; the default is appropriate for small teams and unclear domains.

- **Modular monolith**: A monolith whose internal structure is divided into well-isolated modules with explicit interfaces between them, making future extraction possible without tangled dependencies.

- **Distributed monolith**: A system that runs as multiple separate processes (looking like microservices) but has the tight coupling of a monolith — shared databases, coordinated deploys, implicit inter-service behavioral contracts. Pays the distributed tax without collecting the organizational benefit.

- **Operational tax**: The ongoing cost of running a distributed system: slower and less reliable network calls, loss of transactionality, need for distributed observability, more complex deployment and on-call burden.

- **Independently deployable**: A service can be built and put into production without requiring any other service to be rebuilt or redeployed at the same time.

- **Service boundary**: The line that separates one service from another — defined by what each service owns (its data, its logic, its API) and what it does not.

- **Network call vs function call**: A function call is local, completes in nanoseconds, has one failure mode, is transactional if the process has a database connection, and is directly observable in a stack trace. A network call crosses a process boundary, takes milliseconds, has many failure modes including partial completion, cannot participate in a local transaction, and requires explicit instrumentation to observe.

- **Data ownership**: The principle that each service has exclusive control over its own data store; no other service reads or writes its data directly.

- **Conway's Law**: The observation that the architecture of a system tends to reflect the communication structure of the organization that builds it. Microservices use this deliberately: team boundaries become service boundaries.

- **Business capability**: A cohesive chunk of business function — "manage orders," "process payments," "track inventory" — as distinct from a technical layer like "database access" or "UI." Service boundaries drawn along business capabilities tend to be stable.

- **Cohesion**: The degree to which the things inside a module or service belong together and change for the same reasons. High cohesion means "if I need to change how orders work, I change one place."

- **Coupling**: The degree to which a change in one component forces a change in another. Low coupling means services can evolve independently.

- **Domain-driven design (DDD)**: A body of practice for structuring software around the business domain's own concepts, language, and logic — a vocabulary and toolbox for finding natural service boundaries.

---

## Going deeper

**Read:**
- If the idea of the operational tax is starting to feel concrete, move directly to Rung 2: *The Operational Tax, Named*, which works through each of the four dimensions — speed, reliability, transactionality, observability — in full detail and introduces the eight fallacies of distributed computing. Rung 2 is the foundation on which every later resilience and consistency lesson builds.
- For the organizational argument, look into Conway's Law in its original and modern forms. The "inverse Conway maneuver" — deliberately shaping your org structure to produce the architecture you want — is a useful frame for understanding why microservices require org design, not just technical design.

**Practice:**
- Take a system you know well (or a public open-source project). Draw its current architecture. Ask: could each component be deployed independently today? Does any component reach into another's database? What would block an independent deploy? This exercise reliably surfaces hidden coupling that was not visible before asking the question.
- Write the artifact from this lesson for a real or hypothetical system you work on. Fill in each cell of the function-call vs network-call table with an example from that system. Write the "who should not adopt yet" section as if you were presenting it to a team that wants to adopt microservices this quarter.

**Bridge to Rung 2:**
Rung 2 picks up exactly where the "operational tax — a preview" section left off. It names and unpacks the eight fallacies of distributed computing — the implicit assumptions that engineers carry from writing local code that are all false when the call crosses a network boundary. By the end of Rung 2 you will be able to look at any synchronous service-to-service call and name the specific failure modes it is exposed to that a function call would not be. That is the mental model you need before Rungs 3 and 4 ask you to design the boundaries and data ownership rules that determine how many of those calls your system will contain.
