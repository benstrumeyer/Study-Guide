# L08: Backend Architecture — Monolith to Microservices to Event-Driven

By now you can build every individual part of a backend: routes and contracts (L03), relational modeling and transactions (L04), alternative stores and caches (L05), authorization (L06), and queues and workers (L07). Every one of those is a *component* skill — a thing you build inside a boundary someone else already drew. This level is about drawing the boundary. The question changes from "how do I build this piece correctly" to "where does this piece end, what talks to it, how, and why there instead of somewhere else."

That question has an entire discipline behind it, and it is the most bikeshedded, trend-driven, and consequential topic in backend engineering. People change jobs and write conference talks over "monolith vs. microservices" as though it were a religious question. It isn't. It's an engineering tradeoff with real forces on both sides, and a staff engineer's job is to see through the fashion to the forces underneath. This level gives you that vision: what architecture actually optimizes for, how to structure code so boundaries are meaningful before you ever touch a network, the real (narrow) set of signals that justify going distributed, the tax you pay when you do, and event-driven design as an alternative shape for the whole conversation. The shape you choose here also determines what "fast" and "reliable" even mean in L09.

## Architecture is about managing the cost of change

Start with the reframe, because it organizes everything that follows. Architecture is the set of decisions about how a system is divided into parts and how those parts communicate — and the entire point of making those decisions well is to manage **the cost of change**.

Every system changes forever. Requirements shift, teams grow, scale increases, mistakes get discovered. The question architecture answers is: when the next change comes, how much of the system does it disturb? Good architecture means "add a field," "fix a bug," "swap a database," or "add a new team" each touch a small, predictable, well-bounded piece. Bad architecture means the same changes ripple unpredictably through code nobody remembers writing.

The two forces that determine this are **coupling** and **cohesion**, and you need both as working vocabulary.

**Coupling** is how much one part of the system depends on the internals of another. High coupling means: to change module A, you also have to understand and probably change B, C, and maybe D. Coupling is not inherently evil — everything in a running system is coupled to something, or it couldn't cooperate — but *uncontrolled, implicit* coupling is what makes systems brittle. The classic smells: two supposedly independent modules both read and write the same database table directly, so a schema change in one silently breaks the other; or module A calls private helpers buried inside module B instead of a declared interface, so B can never refactor its internals without grepping the whole codebase for callers.

**Cohesion** is the flip side: how focused a single module is on one coherent purpose. A highly cohesive module does one thing and has one reason to change. A module that handles user authentication, sends marketing emails, and calculates shipping tax is low-cohesion — three unrelated reasons to change in one place, so each deploy of "fix the tax calculation" carries incidental risk to login.

The goal: **low coupling, high cohesion**. Every architectural style in this lesson — layering, hexagonal architecture, modular monoliths, microservices, event-driven systems — is a different strategy for achieving that same goal at a different scale. None of them is "the more advanced one." They are tools that trade different amounts of complexity for different amounts of independence, and the discipline is matching the tool to the actual forces in your system.

## The monolith, correctly understood

Say "monolith" in a room of engineers and you'll get a wince. That reaction is mostly cultural damage from a decade of "microservices or die" marketing, and undoing it is the first job of this level.

A monolith is a **deployment style**: the entire application ships as one build artifact, runs as one process (or identical replicas of it), calls between internal parts happen in-process (a function call, not a network hop), and a single database can back the whole thing with real ACID transactions spanning everything it touches.

That's the complete definition. Notice what it does *not* say: anything about code quality. A monolith can be beautifully organized, or it can be a **big ball of mud** — a system with no discernible internal architecture where everything depends on everything. The ball of mud is a *code quality* failure. Being deployed as one artifact is a *deployment* choice. These are orthogonal axes.

> **Common misconception:** "Monolith" means "legacy mess" and "microservices" means "well-engineered." These are orthogonal: deployment style says nothing about internal quality. You can absolutely ship a poorly organized set of microservices — in fact that's the *default* outcome if you distribute before doing the boundary work (the "distributed monolith" trap named below).

Once you separate those axes, the monolith looks very different: it's the version of your system with the fewest moving parts. One thing to build, test, deploy, and monitor. Refactoring across the whole codebase is a local operation — rename a function, your IDE finds every caller, in-process, atomically. A business transaction that touches three "modules" (charge the customer, decrement inventory, create an order record) is a single database transaction with real ACID guarantees: it all commits or none of it does, no compensating logic required. This is enormously valuable and it evaporates the instant those three things live in separate services with separate databases — a fact you'll feel sharply when sagas show up later in this lesson.

The monolith is not a placeholder while you're too immature to "do microservices properly." For the overwhelming majority of systems, the monolith is **the correct default**, not a compromise. You should need a specific reason to leave it, not a specific excuse to stay.

## Structuring a monolith well: layers, then dependency inversion, then modules

Deciding to stay a monolith doesn't mean skipping structure. The discipline is to build the *boundaries* first, mechanically, inside the one deployable, so that if you ever do need to split something out, the seam already exists and the extraction is nearly free. Three techniques, each building on the last.

### Layered architecture

The oldest and simplest answer: split the codebase into horizontal layers — typically **presentation** (HTTP handlers, request/response shaping — your L02/L03 work), **business/service** (the domain logic and rules), and **data access** (queries, the ORM — the L04 work) — and enforce one rule: **dependencies flow one direction only, downward.** Presentation may call business logic; business logic may call data access; nothing calls back up, and business logic never reaches past the service layer straight into an HTTP request object.

This is a real improvement over no structure — it stops SQL scattered through route handlers and business rules embedded in JSON-formatting data-access classes. But layered architecture has a specific, well-known weakness: the *business logic layer depends directly on the data-access layer*, which usually means depending on a specific ORM, table shape, and database's semantics. Your domain rules — the actual valuable knowledge in your codebase — become entangled with how you happen to be storing data today. Testing the domain logic means mocking a database or spinning up a real one; changing the ORM or adding a second store for one entity (as L05 might suggest) means editing code that was supposed to be pure business logic.

### Dependency inversion: ports and adapters

The fix is a genuine inversion of the dependency direction, and once you see it you can't unsee it in every well-designed system afterward. Instead of the domain depending on infrastructure, **infrastructure depends on the domain.**

Concretely: the domain core defines an interface stated in its own terms — a **port** — like "something that can find an order by id" or "something that can charge a card." It doesn't know whether that's backed by Postgres, an in-memory map, or a REST call to Stripe. Outside the domain, you write concrete implementations of that port — **adapters** — one that talks to Postgres, one that calls Stripe, and (crucially) one that's an in-memory fake for unit tests. All dependencies point *inward*, toward the domain; the domain imports nothing from any adapter. This pattern goes by several names — hexagonal architecture, clean architecture, onion architecture — which differ in diagram shape and vocabulary but share the same core move: put the domain at the center, owning its own interfaces, and make everything else plug into it from outside.

```mermaid
graph TD
    HTTP[HTTP handler adapter] -->|calls in| D
    subgraph Domain core
        D[Business logic] --> P1[Port: OrderRepository]
        D --> P2[Port: PaymentGateway]
    end
    PG[Postgres adapter] -.implements.-> P1
    MEM[In-memory fake for tests] -.implements.-> P1
    STRIPE[Stripe adapter] -.implements.-> P2
```

**Every arrow points toward the domain: the domain owns its interfaces, and infrastructure plugs in from outside — never the reverse.**

The payoff is concrete: you can unit-test your entire business logic layer with zero database, zero network — swap in the fake adapter, run in milliseconds. You can swap Postgres for a different store by writing a new adapter, touching zero domain code. This is also exactly the boundary shape a microservice extraction wants: if your domain already talks to dependencies only through ports, "the payment adapter is now an HTTP call to a separate service" is a one-file change instead of an archaeology project.

> **Common misconception:** Renaming your repository class to "PostgresOrderAdapter" means you've done ports-and-adapters. The pattern only earns its value when the domain genuinely cannot compile against a concrete infrastructure type — only against the interface it owns. If domain code still imports the Postgres-shaped class directly, you've adopted the vocabulary without the inversion.

### The modular monolith and bounded contexts

Ports and adapters gets one slice of domain logic clean of its infrastructure. The next problem is bigger: as the application grows, how do you stop *different domain concerns* from tangling with each other — billing logic reaching into inventory internals, user-profile code silently depending on the exact shape of the order table?

The answer is the **modular monolith**: carve the single deployable into internal modules, each with an enforced, narrow public interface, and forbid direct access to another module's internals — no reaching into its database tables, no importing its private classes, only its declared public API. Mechanically this is enforced by folder structure plus tooling: a linter rule, an import-graph check, sometimes a full **fitness function** — an automated test that fails the build if module A imports from module B's internals — turning architectural intent into something that can't silently rot.

What should a module *be*? Borrow from domain-driven design: the **bounded context** — a boundary within which a particular set of domain terms has one single, consistent meaning. "Customer" inside your billing module might mean a legal entity with a payment method and tax jurisdiction; "customer" inside support might mean a person with an email and a ticket history. Those are genuinely different models of the same real-world thing, and forcing one shared "Customer" class to serve both is a classic source of a bloated, contradictory, everyone-scared-to-touch-it domain model. Aligning module boundaries to bounded contexts means each module owns one coherent piece of the domain language, and the seams fall exactly where the language and rules genuinely change — which is also, not coincidentally, where a future microservice boundary should fall.

The modular monolith is the modern, well-informed default: real, enforced boundaries — the same *shape* of separation microservices give you — while keeping deployment, transactions, debugging, and refactoring in-process and cheap. Most systems that think they need microservices actually need this instead.

## When to actually distribute

Given how strongly this lesson has rehabilitated the monolith: when is splitting into a microservice actually correct? Honestly: rarely, and only for specific, checkable reasons — not vibes, not resume-building, not "that's how the big companies do it" (the big companies that use microservices successfully mostly grew into that need after years at monolith scale, with the boundary work already done as modules).

There are three real signals, and you should be able to name which one applies before you extract anything:

**Independent scaling.** One part of your system has dramatically different, uncorrelated load characteristics from the rest — say, a video-transcoding component that bursts to hundreds of CPU-heavy workers during peak upload hours while the rest of the API sits nearly idle. Scaling the whole monolith to match means paying for hundreds of idle web-tier replicas. Its own service lets it scale on its own axis.

**Independent deploy cadence.** A part of the system needs to ship far more (or less) often than the rest, and coupling its deploys to the monolith's release train is a genuine bottleneck — a fraud-detection ruleset needing same-day updates shouldn't wait behind the full regression suite of an unrelated billing release.

**Autonomous team ownership.** The organization has grown to where a single team can own a slice of the domain end to end — code, data, deploys, on-call — and its own service boundary lets it move without coordinating every change through a shared codebase and deploy calendar. This is Conway's Law used as a design tool rather than an accident: deliberately shaping the system boundary to match a real organizational boundary.

```mermaid
flowchart TD
    A[Proposal: extract a service] --> B{Can you name a concrete signal?<br/>scaling / deploy cadence / team ownership}
    B -- No --> M[Stay a modular monolith]
    B -- Yes --> C{Is the boundary already a clean module<br/>with a narrow interface, no snooping?}
    C -- No --> D[Do the modular-monolith work first<br/>— it's cheap in-process]
    D --> C
    C -- Yes --> E{Plan for the transaction that spans it?<br/>saga + acceptable user-visible consistency gap}
    E -- No --> M
    E -- Yes --> F[Extract — and accept the full network tax]
```

**Extraction requires all three gates: a concrete signal, a boundary already proven clean inside the monolith, and a plan for the transaction the split breaks.**

Notice what's *not* on the signal list: "the codebase feels big," "microservices are the modern way," "we want different languages for different parts" (real but usually minor, rarely justifying the cost alone), or "our monolith is a mess" — that's a code-quality problem; fix it with the modular-monolith techniques above. Distributing a mess produces a distributed mess, just harder to fix.

## The tax you pay for crossing the network

Say a signal genuinely applies and you extract a service. You have not eliminated complexity — you have converted it from *code complexity* (hard to read, fixable with better organization) into *operational and correctness complexity* (inherent to distribution; no amount of clean code removes it). A staff engineer should be able to recite this tax from memory, because it's the bill that arrives regardless of how clean the split is:

- **Network failure is now a normal case, not an edge case.** An in-process call basically always returns. A network call can fail, hang, time out, or return a response that got lost on the way back (so you don't know if the operation actually happened). Every call across the new boundary needs a plan — which pulls forward everything you'll formalize in L09 (timeouts, retries, circuit breakers) as a hard requirement, not an optimization.
- **No cross-service transaction.** The single-database ACID transaction is gone. If "charge the customer" and "decrement inventory" live in two services with two databases, there is no way to wrap both in one atomic commit. You either accept a window of temporary inconsistency and reconcile it, or build a saga (below) with compensating actions. This is arguably the single biggest thing people underestimate when proposing a split.
- **Distributed data.** Data that used to be one join away is now behind a network call to another service's API — if that service even exposes it — and duplicating data for local reads reopens all of L05's consistency questions inside your own system.
- **Tracing.** A single logical request now hops across multiple processes, so "why was this slow" requires distributed tracing infrastructure — correlation IDs, spans — that a monolith gets almost for free from a single stack trace and log file.
- **Versioning.** The two halves of a formerly single deploy can run different versions of their API to each other during any rollout — every contract change between services needs the backward-compatibility discipline of L03, except now it's *internal*, and it's easy to get lax about internal contracts precisely because they feel closer to home.
- **Eventual consistency.** Once you can't do a cross-service transaction, some amount of "this hasn't propagated everywhere yet" becomes a permanent, designed-for feature of your system, not a bug to eliminate.

None of this means "don't do it." It means: distributing is a decision to take on all six of these, permanently, in exchange for the specific benefit named by whichever signal justified the split. If you can't point to the signal, you're buying the tax with nothing to show for it.

## The distributed monolith: the worst of both worlds

There is a specific failure mode when a team distributes without doing the boundary work first, and it deserves its own name because it's extremely common and extremely painful: the **distributed monolith**.

This is what you get when services are split across the network but the *coupling* that should have been resolved first never was. Symptoms: services call each other synchronously and chattily to do anything (rendering one page fans out to eight internal HTTP calls); several services read and write the same underlying database or heavily overlapping tables, so a schema change in one silently breaks others; deploys must happen in lockstep because service A's new field assumes service B already shipped its change.

The result: you pay every item on the network tax list while gaining *none* of the benefits. Services can't scale independently because they're bottlenecked on each other's synchronous calls. They can't deploy independently because they're coupled in lockstep. No team owns anything cleanly because the boundaries don't align with anything real. This is strictly worse than either a well-structured monolith or well-designed microservices, and it is the default outcome of skipping the modular-monolith step. The lesson to internalize: **the boundary work has to happen first, inside the monolith, where it's cheap to get wrong and fix, before you ever pay to cross the network with it.**

## Event-driven architecture: a different shape entirely

Everything above assumed components talk by *calling* each other — request, response, a direct dependency from caller to callee. Event-driven architecture offers a genuinely different shape, and it's the direct architectural payoff of the queues and messaging you built in L07.

The foundational distinction is **commands vs. events**, and getting it precise matters because it changes how you design the whole flow:

A **command** is an instruction directed at a specific recipient telling it to do something — `ProcessPayment`, `ShipOrder`. It names who should act and usually expects a response. It's directive and coupled to its target, even if sent over a queue rather than a direct call.

An **event** is a record of something that has *already happened*, broadcast to whoever cares — `PaymentProcessed`, `OrderShipped`. It names no recipient and asks nothing of anyone; it states a fact. Zero, one, or ten services might react, and the publisher neither knows nor cares which.

That distinction is the whole trick: instead of the order service *calling* the email, inventory, and analytics services directly (three hard dependencies it must know about and three failure points it must handle), it publishes one fact — `OrderPlaced` — to a broker, and each interested service subscribes and reacts independently. This is **pub/sub** in its architectural role, not just its L07 mechanical role: it trades immediate, guaranteed-to-happen-now coupling for temporal decoupling — if the email service is down, the order still gets placed; the email just goes out late, once the service comes back and processes the backlog.

### Choreography vs. orchestration

Once several services react to each other's events, someone has to answer "how does the overall multi-step flow get coordinated?" Two answers, trading off exactly the way coupling and cohesion do elsewhere in this lesson.

**Choreography** has no central coordinator: each service independently listens for the events it cares about and emits its own in response, and the overall business process *emerges* from that web of reactions. `OrderPlaced` triggers the payment service to charge and emit `PaymentProcessed`; that triggers inventory to reserve stock and emit `StockReserved`; that triggers shipping. No single piece of code describes the whole flow — it lives implicitly in the sum of every service's event handlers. The benefit is maximal decoupling: services genuinely don't know about each other. The cost: when something goes wrong, or a new engineer asks "what actually happens when an order is placed," there is no one place to look — you trace the chain across every service's codebase, and adding a step means finding every place a relevant event fires and hoping you found them all.

**Orchestration** puts a central process explicitly in charge: an orchestrator (or workflow engine) sends commands to each service in turn, reacts to results, and holds the entire flow as one visible piece of code or configuration. The benefit is choreography's weakness inverted: the whole flow is readable in one place, easy to test, easy to extend. The cost: the orchestrator becomes a coupling point — every service in the flow now has a dependency it didn't have under choreography — and can become a bottleneck or single point of failure for the whole process.

Neither is universally correct. Pick choreography for simple, stable, loosely related reactions (many things care that an order happened; none need to know about each other) and orchestration for a genuinely complex, business-critical, multi-step process where visibility and control matter more than maximal decoupling (a loan-approval workflow with a dozen conditional steps benefits enormously from being one readable state machine).

### The saga pattern

Here is where the "no cross-service transaction" tax gets paid off concretely. Say a multi-step business transaction spans services — order, charge, reserve inventory, ship — and any step can fail. In a monolith this was one ACID transaction: something fails, everything rolls back. Across services there is no such rollback. The **saga** pattern gets equivalent correctness without a distributed transaction: each step commits locally and independently (its own small transaction, in its own service and database), and the saga defines what happens if a *later* step fails — not a rollback, but a **compensating action** that semantically undoes the earlier step. If the charge succeeds and inventory reservation fails, you don't "un-happen" the charge — you issue a refund. If shipping fails after inventory was reserved, you release the reservation. Sagas can be coordinated either way — choreographed (each service listens for the failure event and runs its own compensation) or orchestrated (a saga orchestrator walks forward through the happy path and, on failure, walks backward issuing compensations) — and the choice follows the same tradeoff as above.

```mermaid
sequenceDiagram
    participant O as Order service
    participant P as Payment service
    participant I as Inventory service
    O->>O: Create order (local commit)
    O->>P: Charge card
    P->>P: Charge succeeds (local commit)
    P->>I: Reserve stock
    I--xP: Reservation FAILS
    Note over P,I: No rollback possible across services
    P->>P: Compensate: issue refund (new fact)
    O->>O: Compensate: mark order failed
```

**When a later step fails, earlier steps aren't rolled back — each is compensated by a new, semantically-inverse action.**

> **Common misconception:** A compensating action is a rollback. It isn't. A refund is not "the charge never happened" — it's a *new*, separate fact a customer might see as two line items on their statement. A saga makes the *business outcome* eventually correct, but the *history* of what happened is real and visible.

That visibility is the eventual-consistency tax showing up as a UX design question, not just a backend one — exactly where you should be asking "where does this become visible to the user," a question this level's Handle asks you to answer explicitly.

## API gateways and service boundaries in practice

One more practical piece, because it shows up the moment more than one deployable talks to the outside world. When you distribute — even just one extracted service alongside a monolith — external clients shouldn't need to know your internal topology. An **API gateway** sits in front of your backend services as a single entry point and absorbs the cross-cutting concerns that would otherwise be duplicated in every service: routing requests to the right backend, terminating TLS, authenticating callers, rate limiting. It's a direct continuation of the reverse-proxy idea from L02, doing more work in front of *several* deployables instead of one. It also gives you a clean seam for evolving your internal architecture — extract a service, merge two back together, move a route from the monolith to a new service — all invisibly to external clients, because the gateway is the only thing they ever see.

## How a staff engineer actually thinks about this

Tie the whole level together with the judgment call. When someone proposes "let's split this into microservices," the senior response is never an immediate yes or no — it's a sequence of questions. What is the specific signal — scaling, deploy cadence, or team autonomy — and can you point to it concretely, not hypothetically? Has the boundary already been proven as a clean module inside the monolith, with a narrow interface and no snooping into its internals? If not, distributing now just relocates the mud to where it's more expensive to clean up — do the modular-monolith work first, for free. If the signal is real and the boundary is clean, what's the plan for the transaction that currently spans it — does it need a saga, and where does the resulting eventual consistency become visible to a user, and is that acceptable? And after all of that: is a synchronous service call the right shape for this interaction at all, or does the new boundary actually want to be an event — should the two sides even know about each other directly, or just react to facts?

That sequence of questions — not a diagram, not a technology choice — is what "architecture" means at this level. The monolith, the modular monolith, the extracted service, and the event bus are not stages of maturity you graduate through. They're tools with different tradeoffs, and the discipline is picking the one the actual forces call for, defending that choice in writing, and being honest about the tax you're accepting either way.

## Prove it

Your Handle for this level: take the service you've been building across this ladder and write a two-page architecture decision record. First, make the real call — keep it a well-structured, modular monolith, *or* extract exactly one microservice — and justify it by naming the *specific* signal (independent scaling, independent deploy cadence, or autonomous team ownership), not a vague sense that it would be "more scalable" or "more modern." If you extract, list the three new failure modes the split actually buys you, chosen from the network tax above, and be concrete about how each would surface in your system specifically.

Second, take one synchronous multi-step flow from your service — order → charge → notify is the canonical shape, but use your domain's equivalent — and redesign it as an event-driven saga. Label every step explicitly as a command or an event, decide whether you're choreographing or orchestrating and say why, and name the compensating action for every step that can fail after an earlier step has committed. Finally, identify the exact point where eventual consistency becomes visible to a user — where what they see on screen doesn't yet match the true, still-settling state — and say what you'd show them in that window so the gap doesn't read as a bug.

Doing this for real, on your own system, demonstrates what this level is actually testing: not that you can define "microservice" or "saga" on a whiteboard, but that you can look at a real, working system and make the boundary decision — and the coordination decision — with the forces named explicitly, instead of by instinct or fashion.

## Check yourself

1. A colleague says "our monolith is a mess, so we should split it into microservices." What's wrong with that reasoning, and what should happen instead?
2. What is the difference between a port and an adapter, and what's the one test that tells you whether you've actually done the dependency inversion?
3. Name the three legitimate signals for extracting a microservice, and at least four items of the "network tax" you accept when you do.
4. What is the difference between a command and an event, and how does that map onto choreography vs. orchestration?
5. Why is a saga's compensating action not a rollback, and why does that matter to the user experience?

<details><summary>Answers</summary>

1. "Mess" is a code-quality problem, and deployment style is orthogonal to code quality. Distributing a mess yields a distributed monolith — all the network tax, none of the benefits. Fix it in-process first with modular-monolith techniques (enforced module boundaries aligned to bounded contexts); only extract if a real signal then applies.
2. A port is an interface the domain defines in its own terms ("something that can charge a card"); an adapter is a concrete implementation outside the domain (Stripe client, Postgres repository, in-memory fake). The test: the domain cannot compile against any concrete infrastructure type — all its dependencies point inward through the interfaces it owns. Renamed classes without that property are vocabulary, not inversion.
3. Signals: independent scaling, independent deploy cadence, autonomous team ownership. Tax: network failure as a normal case; no cross-service ACID transaction; distributed data; distributed tracing burden; internal API versioning/backward compatibility; permanent eventual consistency.
4. A command directs a specific recipient to do something and usually expects a response; an event broadcasts a fact that already happened to whoever cares. Orchestration is command-shaped (a central coordinator tells each service what to do — visible flow, coupling point); choreography is event-shaped (services react to facts independently — maximal decoupling, no single place to read the flow).
5. A compensation is a new, semantically-inverse fact (a refund), not an erasure of the original (the charge still happened and may be visible, e.g., two line items on a statement). The business outcome becomes eventually correct but the history remains, so you must design what the user sees during the still-settling window so it doesn't read as a bug.

</details>

## TL;DR

- Architecture = decisions about parts and their communication, judged by one metric: the cost of the next change. Goal: **low coupling, high cohesion**.
- A monolith is a *deployment style*, orthogonal to code quality; for most systems it's the correct default, with the fewest moving parts and real ACID transactions.
- Structure it in three steps: layers (one-way dependencies) → ports and adapters (domain owns interfaces; infrastructure points inward) → modular monolith (enforced module APIs aligned to bounded contexts).
- Extract a service only for a concrete signal: independent scaling, independent deploy cadence, or autonomous team ownership — and only after the boundary is already a proven clean module.
- The network tax (all six, permanently): failure as normal case, no cross-service transactions, distributed data, tracing, internal versioning, eventual consistency.
- Distributing without boundary work = distributed monolith: full tax, zero benefits, strictly worse than either alternative.
- Commands direct a named recipient; events broadcast facts. Pub/sub trades direct coupling for temporal decoupling.
- Choreography (emergent, decoupled, hard to trace) vs. orchestration (visible, testable, central coupling point) — pick per flow complexity.
- Sagas replace the lost cross-service transaction: local commits plus compensating actions, which are new facts, not rollbacks — making eventual consistency a UX question too.
- An API gateway hides internal topology behind one entry point and absorbs routing, TLS, auth, and rate limiting.
