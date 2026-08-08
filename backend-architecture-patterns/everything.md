Backend Architecture Patterns. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/high-level-lesson.md)
5. [Why Architecture Exists](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L01-why-architecture-exists.md)
6. [Layered N Tier](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L02-layered-n-tier.md)
7. [The Monolith](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L03-the-monolith.md)
8. [Hexagonal Clean Onion](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L04-hexagonal-clean-onion.md)
9. [Modular Monolith](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L05-modular-monolith.md)
10. [Soa And Microservices](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L06-soa-and-microservices.md)
11. [Event Driven And Pipelines](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L07-event-driven-and-pipelines.md)
12. [Serverless Faas](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L08-serverless-faas.md)
13. [Cqrs And Event Sourcing](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L09-cqrs-and-event-sourcing.md)
14. [Composing And Migrating Styles](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/lessons/L10-composing-and-migrating-styles.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-patterns/dictionary.md)


Part 1. Index.

Backend Architecture Patterns, From Monolith to Event Driven.
From "just put it in the controller" to choosing among layered, hexagonal, modular monolith, microservices, event driven, CQRS, and event sourced designs, with staff level judgment about which and when.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: Why Architecture Exists, Coupling, Cohesion, and the Big Ball of Mud
L02: Layered and N Tier Architecture, The Default Structure
L03: The Monolith, One Deployable, and Why It's Underrated
L04: Putting the Domain in the Center, Hexagonal, Clean, and Onion
L05: The Modular Monolith, Boundaries Without the Network
L06: Crossing the Network, SOA and Microservices
L07: Reacting Instead of Calling, Event Driven Architecture and Pipes and Filters
L08: Renting Compute by the Request, Serverless and FaaS
L09: Splitting Reads from Writes and Storing the Why, CQRS and Event Sourcing
L10: Choosing, Blending, and Evolving Architectures, Staff Level Judgment


Part 2. Rubric.

Backend Architecture Patterns, From Monolith to Event Driven: Self Assessment Rubric.

Rate yourself by what you can do on demand, not what you have heard of, skimmed a blog post about, or could describe after a five minute refresher. Read each rung as a complete picture: you belong at a level only when every capability described there feels solid and automatic, not effortful or approximate. Work down from the top until you hit the first rung where something genuinely trips you up. That boundary is your frontier, the honest starting point for your next study session.


Part 3. Concepts.

Backend Architecture Patterns, From Monolith to Event Driven.

The CONCEPTS Ladder.

This ladder maps the terrain from zero to mastery across the catalog of backend architectural styles. Each rung names an idea cluster, pairs it with a proof artifact (the "handle") that makes the concept tangible, and points to the matching lesson. The rungs are ordered so that each one lays ground for the next, skipping ahead means carrying unexamined assumptions into territory where they will quietly mislead you.

Rung 1 Beginner Why Architecture Exists and the Big Ball of Mud.

Concept cluster: Coupling, cohesion, separation of concerns, the big ball of mud, essential vs accidental complexity, the cost of change, why structure beats cleverness, the fat controller anti pattern.

Every architectural conversation is ultimately a conversation about change. Systems that grow organically without deliberate structure tend toward the "big ball of mud", a codebase where every part knows about every other part, where a bug fix in one place breaks something seemingly unrelated three files away. The fat controller is the most common early symptom: a single function or route handler that parses the HTTP request, enforces business rules, queries the database, formats the response, and sends the email, all in one unbroken scroll of code. This is not laziness; it is the natural path of least resistance.

Coupling measures how much one module depends on the internals of another. Cohesion measures how focused a module is on a single purpose. These two forces are in tension, and every architectural style you will encounter on this ladder is a strategy for keeping coupling low and cohesion high. Before you can appreciate those strategies, you need to feel, concretely, what high coupling costs. Essential complexity is the inherent difficulty of your problem domain; accidental complexity is the difficulty you add yourself through poor structure. Good architecture attacks accidental complexity without pretending essential complexity away. See L1.

Handle: Take a real "everything in the controller" endpoint and annotate where it mixes HTTP parsing, business rules, and database access; then describe one likely future change and explain, line by line, why it would hurt.

Rung 2 Beginner Layered and N Tier Architecture.

Concept cluster: Presentation/business/data access layers, the downward dependency rule, layers vs tiers (logical vs physical), three tier deployment, leaky layers, separation of concerns made concrete, the business layer depends on the database weakness.

Layering is the first and oldest structural answer to the coupling problem. You divide the system into horizontal slices, presentation, business logic, data access, and enforce a single rule: dependencies only flow downward. The presentation layer calls the business layer; the business layer calls the data access layer; nothing calls upward. This rule alone eliminates entire categories of coupling. Leaky layers happen when the rule is bent in practice, when a database entity object bleeds all the way up into a view template, or when business logic migrates into a SQL query because it was convenient.

The distinction between layers (logical separation in code) and tiers (physical separation across processes or machines) is frequently confused and matters enormously. You can have a three layer design running in a single process, or a two layer design spread across a dozen servers. Separating the concepts lets you make deployment decisions independently of structural decisions. The main weakness that layering reveals over time is that the business layer ends up depending on the data access layer's abstractions, the ORM model, the database schema, which means the database is silently driving your domain design. That backwards dependency is the setup for Rung 4. See L2.

Handle: Refactor the Rung 1 mud endpoint into presentation, service/business, and data access layers, and state the single dependency rule each layer must obey, then point to the one dependency that still feels backwards.

Rung 3 Novice The Monolith as a Deployment Style.

Concept cluster: Single deployable unit, deployment topology vs internal structure (orthogonal axes), in process calls, single database ACID transactions, the well structured monolith vs the big ball of mud, monolith strengths (simplicity, whole codebase refactoring, no network failure), scaling a monolith with stateless replicas behind a load balancer.

"Monolith" is one of the most abused words in software. In common usage it has become synonymous with "mess," but those two things are orthogonal. A monolith is a deployment style, everything ships as one unit and runs in one process. The internal code can be a big ball of mud, or it can be cleanly layered, or it can be beautifully modular. The deployment topology says nothing about the internal quality. Recognizing this distinction is necessary before any serious architectural conversation.

The well structured monolith has genuine strengths that distribution throws away: in process calls are orders of magnitude cheaper than network calls; ACID transactions span the entire system without coordination overhead; the whole codebase can be refactored atomically; a single debugger can trace a request from entry to exit; deploys are one artifact. Scaling a stateless monolith horizontally, running multiple replicas behind a load balancer with a shared database, handles a surprising amount of real world traffic before distribution becomes necessary. The reflex to distribute early is a costly mistake. The monolith is the sensible default; distribution is the deliberate exception. See L3.

Handle: List five concrete operations (a multi step checkout, a schema migration, a cross feature refactor, a debugging session, a deploy) and explain why each is simpler inside one deployable than spread across a network.

Rung 4 Novice Dependency Inversion, Hexagonal, Clean, and Onion.

Concept cluster: Dependency inversion principle, ports and adapters, driving (primary) vs driven (secondary) adapters, domain core independent of frameworks and database, concentric layers (entities, use cases, interface adapters), the dependency rule pointing inward, hexagonal/clean/onion as one idea, testability without infrastructure.

The backwards dependency that Rung 2 exposed, business logic importing database abstractions, is fixed by a single insight: let the domain define the interfaces it needs, and push every external concern (database, HTTP, email, message broker) into adapters that implement those interfaces. The domain no longer imports the ORM; the ORM implements a repository interface that the domain owns. This is the dependency inversion principle applied architecturally.

Hexagonal architecture (Alistair Cockburn), Clean Architecture (Robert Martin), and Onion Architecture (Jeffrey Palermo) each draw this differently, but they share one structural rule: all dependencies point inward toward the domain core. HTTP handlers, database adapters, queue consumers, and email clients all sit on the outside; entities and use cases sit at the center and import nothing from the outside. The practical payoff is testability: because the domain core has no imports from infrastructure, you can test all of your business rules by passing in in memory fakes, no database, no HTTP server, no network. This discipline is a prerequisite for modularizing cleanly, because each module can be extracted with a well defined boundary. See L4.

Handle: Take the layered design from Rung 2 and invert the data access dependency: define a repository port owned by the domain, push the database into an adapter that implements it, and show that the domain no longer imports the ORM and can be tested in memory.

Rung 5 Intermediate The Modular Monolith.

Concept cluster: Modules as enforced boundaries inside one deployable, bounded contexts (see the domain driven design guide), module public API vs hidden internals, in process module communication, mechanically enforced boundaries (package/build structure, dependency checking tests), the modern default before microservices, the spectrum monolith becomes modular monolith becomes services.

Now that you have a well structured monolith and understand how to place domain cores at the center of their own boundaries, you can carve the system into modules, self contained vertical slices (orders, billing, notifications) that expose a narrow public API and keep everything else hidden. The key word is "enforced": module boundaries only count if the build system or a lint rule actually prevents one module from reaching into another's internals. An unenforced boundary is just a folder.

The modular monolith is increasingly recognized as the right default for most teams, because it gets you the strong boundaries and clear ownership of microservices while keeping the operational simplicity of a monolith. Inter module calls are still in process, so there is no network failure, no distributed tracing setup, no service mesh to maintain. When a module eventually needs to be extracted into its own service, its boundary is already defined and its API is already clean, the extraction is mechanical rather than exploratory. The spectrum from unstructured monolith to modular monolith to selective services is a natural migration path, not a binary choice. See L5.

Handle: Carve a small system (orders, billing, notifications) into modules; for each, write its public interface and name one internal thing the other modules must never reach into directly.

Rung 6 Intermediate SOA and Microservices.

Concept cluster: Service orientation, service contracts, SOA and the enterprise service bus (smart pipes vs dumb pipes), microservices as fine grained independently deployable services, data ownership per service, the operational tax, granularity spectrum, signals that justify extraction (independent scaling/deploy/ownership).

Service Oriented Architecture predates microservices by a decade and is often misremembered as just "microservices with a heavy ESB." The real distinction is where intelligence lives: SOA's enterprise service bus did orchestration, transformation, and routing in the middleware (smart pipes), while microservices push all logic into the services themselves and keep the transport dumb (just a message broker or HTTP). Both are service orientation; the architectural philosophy is what differs.

Microservices are independently deployable services, each owning its own data store, with no shared database. Each service can be scaled, deployed, and failed independently. The price is the full operational tax of distribution: network failure modes, distributed tracing, service discovery, API versioning, eventual consistency across service boundaries, and the cognitive overhead of a multi repo, multi pipeline codebase. These costs are real and substantial. The signals that genuinely justify extraction are narrow: a module needs to scale independently of the rest, a team needs true deployment autonomy, or a component has genuinely different operational requirements (latency SLA, language, runtime). Reach for microservices because the modular monolith has revealed a real constraint, not because services feel more professional. See L6.

Handle: Take one module from your modular monolith and write a one page extraction proposal: the service boundary, the data it owns, its API contract, and the three new failure modes you just bought by moving it across the network.

Rung 7 Advanced Event Driven Architecture and Pipes and Filters.

Concept cluster: Events vs commands, publish/subscribe, message brokers, choreography vs orchestration, temporal decoupling, eventual consistency, pipes and filters / pipeline style, stream processing, the dual write problem and the outbox pattern, at least once delivery and idempotent consumers.

Synchronous service to service calls reintroduce coupling at the network level: service A cannot complete its work until service B responds, and if B is down, A is degraded too. Event driven architecture cuts this temporal dependency by having services emit events into a broker (Kafka, RabbitMQ, SNS/SQS) and letting downstream services consume those events independently, at their own pace. The publisher does not know or care who is listening.

This introduces a critical design question: choreography or orchestration? In choreography, each service reacts to events and emits its own, there is no central coordinator, which makes the flow implicit and emergent. In orchestration, a central process (a saga orchestrator or a workflow engine) directs each step explicitly, the flow is visible but the orchestrator becomes a bottleneck. Eventual consistency is the non negotiable price: because events travel asynchronously, there are windows where different parts of the system hold different views of the truth, and that inconsistency can sometimes be visible to users. The dual write problem, atomically writing to your own database and publishing an event, is the most common correctness pitfall; the outbox pattern solves it by writing the event to a local table in the same transaction, then relaying it asynchronously. At least once delivery means consumers must be idempotent. Pipes and filters is a related style where data flows through a chain of transformation stages, think ETL pipelines or stream processing topologies. See L7.

Handle: Redesign a synchronous "place order becomes charge becomes email becomes ship" call chain as an event driven flow; label each step as a command or an event, choose choreography or orchestration, and identify where eventual consistency now becomes visible to the user.

Rung 8 Advanced Serverless and Function as a Service.

Concept cluster: FaaS (functions triggered by events or HTTP), Backend as a Service, managed ephemeral runtime, statelessness, cold starts, scale to zero and pay per use, event source bindings, execution time and concurrency limits, vendor lock in, orchestrating functions with step/state machines, when serverless fits vs when always on wins.

Serverless takes decomposition to its logical extreme: instead of deploying a service that waits for requests, you deploy a function that is instantiated on demand, runs, and disappears. The platform manages all infrastructure. Scale to zero means you pay nothing during idle periods and scale automatically under load. Event driven architecture is a natural partner, the same events that choreograph services in Rung 7 can trigger serverless functions directly.

The tradeoffs are concrete. Cold starts, the latency of initializing a new function instance, can be hundreds of milliseconds to several seconds depending on runtime and package size, which makes serverless a poor fit for latency sensitive, steady traffic workloads. Execution time limits (typically 15 minutes on AWS Lambda, configurable elsewhere) rule out long running jobs. Vendor lock in is real: function trigger bindings, state machines (AWS Step Functions, Azure Durable Functions), and BaaS integrations couple you to a specific platform's abstractions. The fit signals are spiky, unpredictable, or very low traffic; workloads that are naturally event triggered; and contexts where operational overhead must be near zero. An always on service with predictable high throughput traffic is almost always cheaper and faster to operate on a long running container. Knowing when to reach for each model is the judgment this rung builds. See L8.

Handle: Pick one workload that fits serverless and one that does not (for example, a spiky webhook handler vs a steady high throughput low latency API) and justify each choice using cold start, cost, statefulness, and runtime limit reasoning.

Rung 9 Expert CQRS and Event Sourcing.

Concept cluster: Command/query responsibility segregation, separate read and write models, read projections and materialized views, event sourcing (events as source of truth), the event store, rebuilding state by replay, snapshots, audit trail and temporal queries, costs (eventual consistency, event schema versioning, learning curve), CQRS and event sourcing as independent choices.

Most systems use the same model to read and write data. CQRS challenges that assumption: the write side accepts commands that mutate state; the read side exposes queries that return purpose built projections. Because reads are typically far more frequent than writes and have different performance and shape requirements, separating them lets each be optimized independently. The two sides are eventually consistent, writes update the write model, and a projection rebuilds the read model asynchronously from those changes.

Event sourcing takes this further by making events the source of truth. Instead of storing the current state of an aggregate (a bank account balance, a cart's contents), you store the sequence of events that produced that state (AccountOpened, MoneyDeposited, MoneyWithdrawn). Current state is derived by replaying the event log from the beginning, or from the most recent snapshot, which is a performance optimization. The event store becomes a complete, immutable audit trail, and temporal queries ("what did this account look like at 3pm on Tuesday?") are trivially answerable. The costs are real: event schema evolution requires careful versioning strategy, the replay model adds conceptual complexity, and eventual consistency on the read side must be designed for explicitly. CQRS and event sourcing are independent choices, you can have one without the other, and both are frequently over applied. Before reaching for them, be honest about whether your system actually needs the audit trail, the temporal power, or the read/write performance independence they provide. See L9.

Handle: Design an event sourced aggregate (e.g., a bank account or shopping cart): list its events, show how current state is rebuilt by replaying them, design one read projection, and then state plainly when this whole approach would be overkill.

Rung 10 Master Composing, Evolving, and Migrating Between Styles.

Concept cluster: Hybrid architectures (real systems blend styles), the strangler fig migration, evolutionary architecture and fitness functions, architecture decision records, Conway's law and team topology, reversibility and blast radius (see the tradeoffs guide), migration paths (mud becomes modular monolith becomes selective services becomes events), avoiding resume driven and cargo cult architecture.

No real system lives entirely inside one architectural style. A well designed system might have a modular monolith at its core, a handful of extracted microservices where independent scaling justified it, event driven integration between a few of those services, a serverless function handling webhook ingestion, and CQRS on the one aggregate that genuinely needs an audit trail. The ability to compose these styles deliberately, applying each where it fits, keeping the rest simple, is the staff level judgment this ladder was built toward.

Migration is where this judgment is most tested. The strangler fig pattern is the canonical safe migration: rather than rewriting the existing system, you incrementally replace it by routing slices of behavior to a new implementation, running both in parallel, and retiring the old piece by piece. Evolutionary architecture formalizes this with fitness functions, automated checks that verify an architectural property is still holding as the system changes (a dependency direction test, a module boundary violation scanner, a latency budget assertion). Architecture decision records capture why a choice was made, under what constraints, so the next engineer understands whether those constraints still apply. Conway's law reminds you that your system's structure will tend to mirror your team's communication structure, changing the architecture without changing the team topology is fighting gravity. The master lesson is this: architectural sophistication is not knowing more patterns; it is knowing which pattern fits now, what the migration path looks like when it stops fitting, and how to avoid the organizational performance art of applying a complex style because it sounds impressive. See L10.

Handle: Take a real or hypothetical system and write a phased evolution plan from a big ball of mud to its fitting end state, naming the trigger signal that justifies each migration step and the fitness function that would tell you the step is actually working.


Part 4. High Level Lesson.

Backend Architecture Patterns, From Monolith to Event Driven.

Backend architecture is the set of decisions about how a system's code is structured internally (layers, modules, boundaries) and how it is deployed (one process or many). Every style in this lesson is a strategy for the same underlying goal: keep coupling low and cohesion high so that change stays cheap as a system grows. By the end of Level 10 you will be able to diagnose why a codebase is painful to change, choose and combine the right structural and deployment patterns for a given system, and plan a safe, staged migration between styles instead of chasing fashion.

The ten levels build on each other. Levels 1 2 give you the vocabulary of coupling, cohesion, and layering. Levels 3 4 examine deployment (the monolith) and the dependency inversion trick that keeps a monolith's core clean. Level 5 shows how to carve that clean monolith into enforced internal boundaries. Level 6 crosses the network into services, and Levels 7 9 layer increasingly sophisticated communication and persistence models on top (events, serverless, CQRS/event sourcing). Level 10 is the synthesis: real systems blend all of this, and staff level judgment is knowing which piece fits where and when to change it.

How to use this lesson: Read it top to bottom once for the full arc, then treat each level's "Prove it" line as a self test, if you can do that exercise cold, you own that level. Use the glossary at the end as a quick reference during the voice Q&A.

The 10 Level Map.

Level 1 Why Architecture Exists and the Big Ball of Mud.

Capability: Explain in plain English why tangling unrelated concerns into one unit makes a system expensive to change, and point to exactly which future change will hurt and why.

Concept cluster: Coupling, cohesion, separation of concerns, the big ball of mud, essential vs. accidental complexity, the cost of change, why structure beats cleverness, the fat controller anti pattern.

Teaching.

Every architectural conversation is ultimately about the cost of change. Software rarely starts as a mess, it starts as one function that works, and each new feature gets added next to the last one because that's where the cursor already is. Six months of this produces a Big Ball of Mud (Foote & Yoder, 1997): a system where every part quietly depends on every other part and no piece has a clear job.

Two structural properties are in tension throughout this whole ladder. Coupling is how much one piece of code depends on the internals of another, tight coupling means a change to B forces a change to A; loose coupling means A only knows B's thin, stable interface. Cohesion is how much the things inside one module actually belong together, an OrderCalculator that only prices orders has high cohesion; an OrderController that also emails, logs, and updates inventory has low cohesion. The goal is always high cohesion, low coupling.

Separation of concerns (Dijkstra) operationalizes this: a piece of code should be responsible for exactly one nameable concern, and concerns that change for different reasons should live apart. In a web app the clearest split is HTTP parsing (changes with the API contract) vs. business logic (changes with product rules) vs. data access (changes with your database or schema). Mix them and every one of those independent reasons to change collides.

The fat controller anti pattern is what happens when nothing is built to hold this separation: an HTTP handler that parses the request, checks business rules, runs SQL, and sends an email, all in one function. It "works", every line does something real, but a one line sounding business rule (say, capping a coupon discount at $50) actually requires reading the whole function, understanding implicit behaviors (silently ignoring an invalid coupon), touching the database write, and possibly updating email copy. That is the cost of coupling made concrete.

Before diagnosing a mess, separate essential complexity (the irreducible difficulty of the problem domain, you cannot architect this away) from accidental complexity (difficulty your code created for itself through poor structure, this is what architecture attacks). Engineers often blame "a hard domain" when the real problem is accidental.

Finally: structure beats cleverness. A clever metaprogramming trick or an over abstracted "handles all future cases" design is harder to change than simple, boring code, because you must fully understand the cleverness before touching it. The deepest form of cleverness in software is carving a hard problem into simple pieces.

Prove it: Take a real "everything in the controller" endpoint and annotate where it mixes HTTP parsing, business rules, and database access; then describe one likely future change and explain, line by line, why it would hurt.

Level 2 Layered and N Tier Architecture.

Capability: Split a tangled endpoint into presentation, business, and data access layers under a strict one directional dependency rule, and name the one dependency that still feels backwards.

Concept cluster: Presentation/business/data access layers, the downward dependency rule, layers vs. tiers (logical vs. physical), three tier deployment, leaky layers, separation of concerns made concrete, the business layer depends on the database weakness.

Teaching.

Layering is the oldest structural answer to coupling: divide the system into horizontal slices and enforce one rule, dependencies flow only downward. The presentation layer (HTTP parsing, response formatting, auth token checks) calls the business/service layer (domain rules, "an order cannot be placed if the account is suspended"), which calls the data access layer (DAL, the only place allowed to touch a database, ORM, or third party API). Nothing calls upward. "Depends on" means imports, instantiates, or calls; an upward import is a structural bug.

Why does direction matter? Because it bounds the change propagation graph. Modify a lower layer and a change can ripple up through everything that depends on it; modify a higher layer and it cannot ripple down, because lower layers don't know the higher ones exist. Allow both directions and you're back to the ball of mud.

A crucial, frequently confused distinction: a layer is a logical grouping (how code is organized); a tier is a physical deployment boundary (a process or machine boundary). You can run a three layer design in one process, or spread a two layer design across a dozen servers. The classic three tier deployment, client, application server, database server, became the dominant web app model for two decades, but "three tier" in casual speech often just means "three logical layers," which is a different claim entirely.

Leaky layers are the most common failure in practice: a database entity object surfacing directly in an API response (now your schema is your public contract, and any password hash column leaks straight to clients), or SQL fragments appearing in a controller. The fix is to translate at every boundary, the DAL returns domain objects, not ORM rows; the presentation layer converts domain objects to response DTOs (Data Transfer Objects).

The layered model's real weakness, though, is structural and doesn't go away with discipline alone: the business layer still depends on the data access layer. calls, so testing your business rules requires either a real database or a mock of it. Your most important code, the domain rules, is coupled to an infrastructure detail. You can mitigate this by keeping repository interfaces thin and injecting them as dependencies (dependency injection), but you cannot eliminate the coupling within pure layering. Naming this crack out loud, "my service depends on my database", is the setup for Level 4's fix.

You can add more layers than three (an application layer for use case orchestration, an infrastructure layer, an anti corruption layer translating a third party model into yours) as domain complexity grows, at the cost of more boilerplate. Layering also only cuts horizontally; it says nothing about organizing by feature, which becomes relevant again at Level 5.

Prove it: Refactor the Level 1 mud endpoint into presentation, service/business, and data access layers, and state the single dependency rule each layer must obey, then point to the one dependency that still feels backwards.

Level 3 The Monolith as a Deployment Style.

Capability: Explain that "monolith" describes deployment topology, not code quality, and articulate the monolith's genuine technical strengths and its real scaling story.

Concept cluster: Single deployable unit, deployment topology vs. internal structure (orthogonal axes), in process calls, single database ACID transactions, the well structured monolith vs. the big ball of mud, monolith strengths (simplicity, whole codebase refactoring, no network failure), scaling a monolith with stateless replicas behind a load balancer.

Teaching.

"Monolith" is one of the most abused words in software, commonly used as a synonym for "mess," when the two are orthogonal. A monolith is a deployment topology: one artifact, one process, one deployable unit. Think of it as a 2 no 2 grid: deployment topology (single vs. multiple deployables) crossed with internal structure (well organized vs. big ball of mud). You can have a well organized monolith, a messy monolith, a well organized distributed system, or, arguably worst of all, a messy distributed system. When a team says "our monolith is the problem" they usually mean "our code is a mess," and splitting into services will not fix that; it will spread the same mess across a network and add latency on top.

The well structured monolith has genuine strengths that distribution simply throws away. In process calls are nanoseconds fast, cannot partially fail, need no serialization format, and have no versioning problem between caller and callee because they compile and deploy together. A single shared database lets you wrap an entire business operation, inventory deduction, order creation, payment reservation, in one ACID transaction (Atomicity, Consistency, Isolation, Durability); if any step fails, the whole thing rolls back with no compensating logic required. A distributed system doing the same operation across separate databases needs a saga, a much more complex, hand written coordination pattern with explicit rollback (compensating transaction) logic for every step. The monolith also lets you refactor the whole codebase atomically in one commit, trace a request end to end with one debugger and one log stream, and ship one deploy artifact with one rollback story.

A pervasive myth is that monoliths can't scale. False, the correct statement is they can't independently scale individual components. A stateless monolith (no session data held in memory; all state externalized to a database or Redis) can be horizontally scaled by running multiple identical replicas behind a load balancer; any replica can handle any request. The real bottleneck is almost always the database, and database scaling techniques (read replicas, connection pooling, caching) apply regardless of whether your app tier is monolithic or distributed. Sticky sessions, routing a user always to the same instance because that instance holds their session in memory, are a symptom of accidentally stateful design and complicate both scaling and failover.

The well structured monolith is not merely a stepping stone to something else, it is a valid destination, and many successful systems (Basecamp, Stack Overflow, Shopify for most of its history) ran that way for years. The distinction between a chaotic and a disciplined monolith is exactly the topic of Level 5.

Prove it: List five concrete operations (a multi step checkout, a schema migration, a cross feature refactor, a debugging session, a deploy) and explain why each is simpler inside one deployable than spread across a network.

Level 4 Dependency Inversion, Hexagonal, Clean, and Onion.

Capability: Fix the Level 2 crack by having the domain own its interfaces, pushing every infrastructure concern into swappable adapters, and proving the domain is testable with zero real infrastructure.

Concept cluster: Dependency inversion principle, ports and adapters, driving (primary) vs. driven (secondary) adapters, domain core independent of frameworks and database, concentric layers (entities, use cases, interface adapters), the dependency rule pointing inward, hexagonal/clean/onion as one idea, testability without infrastructure.

Teaching.

The backwards dependency exposed in Level 2, business logic importing an ORM, is fixed by one insight: let the domain define the interface it needs, in its own vocabulary, and push every external concern behind an implementation of that interface. This is the Dependency Inversion Principle applied architecturally: instead of high level policy depending on low level detail, both depend on an abstraction, and the domain owns that abstraction.

A port is an interface the domain defines, "give me something that can find a user by ID and save a user", expressed entirely in domain types, with zero imports from any framework or database library. An adapter is a concrete class, living in infrastructure, that implements the port; it is allowed to import SQLAlchemy or Postgres because translation is its entire job. The domain never imports the adapter, the adapter imports the port from the domain. The dependency arrow has been flipped.

Alistair Cockburn's Hexagonal Architecture (2005) distinguishes driving (primary) adapters, things that call into the app (an HTTP controller, a CLI handler, a queue consumer), from driven (secondary) adapters, things the app calls out to (a Postgres repository, an email sender, a payment client). Robert Martin's Clean Architecture (2012) draws the same idea as concentric rings: Entities at the center, then Use Cases, then Interface Adapters, then Frameworks and Drivers at the outer edge, governed by the Dependency Rule, source code dependencies point inward only. Jeffrey Palermo's Onion Architecture (2008) draws nearly the same rings under different names. All three are one idea in three pictures: the domain is the center, and nothing at the center imports anything from the edge, even though, at runtime, data obviously flows both ways.

The payoff is direct: because the domain has no infrastructure imports, you can write an in memory adapter (a plain dictionary standing in for the port) and unit test all your business rules in milliseconds, with no database, no network, no environment setup. A composition root, usually your startup code, is the one place allowed to know everything; it instantiates the real adapter and injects it wherever a use case needs it (dependency injection), rather than the use case reaching for a global registry (a service locator anti pattern).

Two failure modes deserve attention. First, leaking ORM types across the port, if a port method returns a UserModel (the ORM row) instead of a User (the domain entity), the domain is still implicitly coupled even without the import; all translation must happen inside the adapter. Second, the anemic domain model, entities that are just empty data bags with all logic pushed into use case classes; put real invariants (a User must always have a non empty email) on the entity itself. And don't over apply this: wrapping a trivial one table CRUD settings endpoint in a full ports and adapters ceremony adds files and earns nothing. Reach for it when there's real domain complexity or a real need to swap implementations.

Prove it: Take the layered design from Level 2 and invert the data access dependency: define a repository port owned by the domain, push the database into an adapter that implements it, and show that the domain no longer imports the ORM and can be tested in memory.

Level 5 The Modular Monolith.

Capability: Carve a single deployable into named modules with enforced boundaries, the structural benefits of microservices without the network.

Concept cluster: Modules as enforced boundaries inside one deployable, bounded contexts, module public API vs. hidden internals, in process module communication, mechanically enforced boundaries (package/build structure, dependency checking tests), the modern default before microservices, the spectrum monolith becomes modular monolith becomes services.

Teaching.

Level 4 solved the vertical cut, separating your app from the outside world. It says nothing about the horizontal cut, separating your Orders code from your Billing code. Leave that undisciplined and you're back to a ball of mud, just one with clean edges facing outward.

A module is a cohesive cluster of code around a single bounded context (a Domain Driven Design term, a slice of the domain with its own language and rules; Billing owns invoices and charges, not order line items). Each module contains its own domain models, business logic, infrastructure adapters (built the Level 4 way), and, critically, a public interface: commands (state changing operations), queries (read only operations), domain events it raises, and DTOs. Everything else is hidden internals: the module's repository interfaces, domain entities, and helpers that no other module may touch, even though they're technically in the same codebase.

The word that makes this real is enforced. An unenforced boundary is just a folder suggestion. Enforcement is mechanical: ArchUnit style tests in Java that fail the build on a forbidden cross module import; Go's package level unexported identifiers; TypeScript lint rules or NX module boundary enforcement; Python's all plus custom CI checks. Whatever the mechanism, the rule must be checked by the build, not by goodwill.

Because everything still runs in one process, modules talk via three patterns: direct synchronous calls through the public API (fast, type checked, but risks drifting into passing internal domain entities instead of DTOs if undisciplined); in process domain events (Orders raises OrderPlaced, Billing and Notifications each react independently, loose coupling with no message broker, at the cost of losing durability if the process crashes mid delivery); and a tiny, deliberately scarce shared kernel for genuinely shared value types like Money or CustomerId.

On the database question, the pragmatic default is one database, schema per module: each module owns a schema or table prefix, cross schema foreign keys are discouraged (store an ID and resolve it via a module call instead), and when a module is later extracted into a real service, its schema is promoted to its own database, an operational move, not a rewrite.

Think of the whole thing as a dial, not a binary: unstructured monolith becomes layered monolith (Level 2's cut, but still no per feature boundary) becomes modular monolith (this level, vertical + enforced) becomes services (Level 6). Industry experience consistently shows teams reach for microservices before they've learned their own domain boundaries. The modular monolith is the modern default: you get the boundary discipline of microservices, narrow public APIs, hidden internals, clear ownership, while deferring the network's operational tax until a concrete signal (independent scaling, independent deploy cadence, a dedicated team) actually appears.

Prove it: Carve a small system (orders, billing, notifications) into modules; for each, write its public interface and name one internal thing the other modules must never reach into directly.

Level 6 SOA and Microservices.

Capability: Justify crossing the network from a real, specific signal, not fashion, and name honestly the operational tax you are buying.

Concept cluster: Service orientation, service contracts, SOA and the enterprise service bus (smart pipes vs. dumb pipes), microservices as fine grained independently deployable services, data ownership per service, the operational tax, granularity spectrum, signals that justify extraction (independent scaling/deploy/ownership).

Teaching.

Service Oriented Architecture predates microservices by a decade, born in large enterprises (banks, telecoms) needing dozens of existing systems to interoperate via published service contracts rather than proprietary integrations. Its most consequential artifact was the Enterprise Service Bus (ESB), middleware doing routing, transformation, and orchestration centrally. In practice the ESB accumulated business logic (transforming message formats means knowing both services' data models) and became a bottleneck and single point of failure: smart pipes, dumb endpoints. Fowler and Lewis's 2014 microservices article flipped this to dumb pipes, smart endpoints, the network (HTTP, a queue) should just carry bytes; all intelligence lives inside the services themselves. That philosophical reversal is the clearest line between the two styles; both are "service orientation," but they differ on where the brains live.

A microservice is small, independently deployable, encapsulates one bounded context, and, the hardest and most non negotiable rule, owns its own data store, exposing it only through its API. Sharing a database between two "microservices" is the most common way teams accidentally build a distributed monolith: all the network tax, none of the deployment independence, because a migration on the shared schema now requires coordinating both services. The corollary cost is distributed queries: joining Orders with Products, trivial as a SQL JOIN inside a monolith, now requires either two network calls joined in application code, or a locally maintained read model synced via events, both introduce staleness and failure handling decisions a JOIN never had.

Granularity is a spectrum: coarse grained SOA era services covering a whole domain, fine grained microservices with a handful of endpoints per small team, and, an anti pattern, nano services so small that deployment pipeline overhead and on call burden dwarf the isolation gained. Useful heuristics: fit inside one team's cognitive load, align with bounded contexts, extract things that change at different rates, and extract for genuine fault isolation value.

The operational tax is real and substantial: service discovery (how does A find B when B scales or restarts?), distributed tracing (a request touching eight services needs a correlation ID and tools like Jaeger to reconstruct what happened), health monitoring times N, per service CI/CD pipelines, network failure handling (timeouts, retries with backoff, circuit breakers that fail fast after N failures to stop cascading), distributed transactions (sagas with compensating transactions instead of a database transaction), and configuration/secrets management at scale. None of this is insurmountable, but it costs dedicated platform engineering and years of accumulated tooling, a five person startup is paying this tax out of time it does not have.

The signals that genuinely justify extraction are narrow and specific: a measurable independent scaling win, a measurable independent deployment blocker (lost sprints to conflicts, not "it would be nice"), a real fault isolation requirement, a genuine technology fit need, or clear team ownership friction. If you can't write the specific pain sentence, the modular monolith from Level 5 is still correct. When you do extract, do it via the Strangler Fig pattern (detailed fully in Level 10): harden the module's boundary first, build the service alongside the monolith, route traffic gradually, never big bang cut over.

Prove it: Take one module from your modular monolith and write a one page extraction proposal: the service boundary, the data it owns, its API contract, and the three new failure modes you just bought by moving it across the network.

Level 7 Event Driven Architecture and Pipes and Filters.

Capability: Redesign a synchronous call chain as an event driven flow, choosing choreography or orchestration deliberately, and solving the correctness traps that async communication introduces.

Concept cluster: Events vs. commands, publish/subscribe, message brokers, choreography vs. orchestration, temporal decoupling, eventual consistency, pipes and filters/pipeline style, stream processing, the dual write problem and the outbox pattern, at least once delivery and idempotent consumers.

Teaching.

Synchronous service calls (Level 6) reintroduce coupling at the network level: A cannot finish until B responds, and if B is degraded, A is too. Event driven architecture cuts this by having services publish events, immutable, past tense facts ("OrderPlaced"), to a message broker, with consumers reacting independently at their own pace. This is distinct from a command ("ChargeCard"), a directed instruction to a specific receiver that expects a response. Naming something an event but treating it like a command (or vice versa) produces the worst of both worlds, name events in the past tense, always.

Brokers come in two shapes: queue based (RabbitMQ, SQS) deliver each message to exactly one consumer, work queue semantics, good for load distribution. Log based (Kafka, Kinesis) store an ordered, append only log where each consumer group tracks its own offset and can replay independently, better when multiple distinct services all need to see the same event history.

The central design choice is choreography vs. orchestration. In choreography, no central controller exists, each service reacts to events it cares about and emits its own; adding a new participant (a fraud check listening to OrderPlaced) requires zero changes to existing services, but the overall process becomes invisible and hard to debug, and error handling is scattered. In orchestration, a central saga coordinator issues commands and reacts to responses; the flow is visible in one place and compensations are centralized, but the orchestrator becomes a coupling point and risks becoming a "god object" holding logic that belongs in services. Practical rule: choreography for simple, independent reactions (analytics, audit logs); orchestration for complex multi step processes needing failure compensation (checkout, fulfillment).

Temporal decoupling, producer and consumer don't need to run at the same moment, buys resilience but costs eventual consistency: after the producer returns, downstream state (inventory decremented, email sent) lags behind, sometimes visibly to the user. Some processes tolerate this fine (an email arriving 500ms late); others (a bank transfer) cannot, and must be designed differently.

Two correctness traps catch nearly every team's first event driven system. The dual write problem: writing to your database and publishing to the broker are two separate I/O operations, not atomic, a crash between them leaves the two systems out of sync. The outbox pattern solves it: write your domain data and an event row to an outbox table in the same database transaction, and have a separate relay process poll the outbox and publish to the broker, marking rows sent. (Change data capture, tailing the DB's write ahead log with a tool like Debezium, is a more automated evolution of the same idea.) Second, brokers typically guarantee only at least once delivery, duplicates happen, so every consumer must be an idempotent consumer: naturally idempotent operations, an idempotency key table checked before processing, or conditional updates ("").

The Saga pattern formalizes multi service transactions as a sequence of local transactions, each with a compensating transaction to undo it if a later step fails, this maintains application level consistency, not true ACID.

A closely related style is pipes and filters: data flows through a chain of independent transformation stages (filters) connected by channels (pipes), Unix pipelines are the classic example, and modern ETL and stream processing (Kafka Streams, Flink) are the backend equivalent, adding concepts like event time vs. processing time and windows for aggregating an unbounded stream.

Prove it: Redesign a synchronous "place order becomes charge becomes email becomes ship" call chain as an event driven flow; label each step as a command or an event, choose choreography or orchestration, and identify where eventual consistency now becomes visible to the user.

Level 8 Serverless and Function as a Service.

Capability: Match a workload shape to serverless or an always on service using cold start, cost, statefulness, and runtime limit reasoning, not vibes.

Concept cluster: FaaS (functions triggered by events or HTTP), Backend as a Service, managed ephemeral runtime, statelessness, cold starts, scale to zero and pay per use, event source bindings, execution time and concurrency limits, vendor lock in, orchestrating functions with step/state machines, when serverless fits vs. when always on wins.

Teaching.

Function as a Service (AWS Lambda, Cloudflare Workers, Azure Functions) takes decomposition to its extreme: instead of a service waiting for requests, you deploy a function instantiated on demand, run once, and torn down. The platform (a managed ephemeral runtime) provisions the environment, runs your handler on a trigger, then either keeps it warm briefly or reclaims it, scale to zero, meaning you pay nothing while idle (pay per use billing). Your function is stateless by design, anything you need across invocations must live externally (a database, cache, or queue), since each invocation may run in an entirely fresh, isolated environment.

The central physical cost is the cold start: provisioning a new execution environment (a microVM like AWS Firecracker, or a lighter V8 isolate for Cloudflare Workers), initializing the language runtime (JVM startup is notorious; Go/Rust are fastest), and running any module level initialization code. Cold starts range from single digit milliseconds to several seconds depending on runtime and dependencies; they only hit requests that can't reuse a warm instance, so bursty/irregular traffic pays this tax more than steady traffic. Provisioned concurrency pre warms a fixed instance count to eliminate cold starts for that slice, but at the cost of paying for idle capacity again, sliding back toward the always on model.

Backend as a Service (BaaS) is FaaS's complement: managed auth, database, and storage (Firebase, Supabase) accessed directly by clients via SDK, with FaaS handling only custom logic, the "server" hasn't vanished, it's been absorbed into managed services.

Functions are wired to the world through event source bindings: HTTP/API Gateway, queue/broker messages (a natural pairing with Level 7's event driven world), object storage events, database change streams, or cron schedules.

Every platform imposes hard, non negotiable execution limits: maximum duration (15 minutes on Lambda), memory ceilings (with CPU scaling proportionally to memory on Lambda, under allocating memory can silently make functions both slower and pricier), payload size caps, and account/function concurrency limits. These aren't bugs; design within them, a 20 minute task becomes several chained short functions. For workflows spanning multiple invocations over time with retries and branching, use a step/state machine (AWS Step Functions, Azure Durable Functions) rather than fragile direct chaining.

Vendor lock in is a real, underestimated cost: proprietary trigger bindings, BaaS SDKs, and step function DSLs make migrating expensive not because the logic is hard to move but because all the glue must be rewritten. Mitigate by keeping business logic framework agnostic and the FaaS layer a thin wrapper, while accepting some lock in deliberately where the operational payoff is worth it.

The fit signals are concrete: spiky/bursty/very low traffic (scale to zero is a clear win), naturally event triggered glue code, and contexts demanding near zero operational overhead. The poor fit signals are equally concrete: steady high throughput (always warm containers are cheaper), ultra low consistent latency requirements (a cold start would blow the SLA), long running computation exceeding time limits, or logic needing complex in memory state across requests (a WebSocket based real time game server, for instance, can't tolerate a 15 minute forced disconnect or per request cold starts). The crossover point where scale to zero stops being cheaper than an always on container requires profiling a specific workload, there is no universal rule of thumb.

Prove it: Pick one workload that fits serverless and one that does not (for example, a spiky webhook handler vs. a steady high throughput low latency API) and justify each choice using cold start, cost, statefulness, and runtime limit reasoning.

Level 9 CQRS and Event Sourcing.

Capability: Apply Command/Query Responsibility Segregation and event sourcing, independently or together, and state plainly when the whole approach is overkill.

Concept cluster: Command/query responsibility segregation, separate read and write models, read projections and materialized views, event sourcing (events as source of truth), the event store, rebuilding state by replay, snapshots, audit trail and temporal queries, costs (eventual consistency, event schema versioning, learning curve), CQRS and event sourcing as independent choices.

Teaching.

Most systems use one model for both reading and writing, a BankAccount class fetched, mutated, and returned in API responses alike. This breaks down as reads and writes diverge: writes are narrow, rule heavy, and touch little data at a time; reads are often broad, joined, and shaped for a specific UI. CQRS (Command/Query Responsibility Segregation) draws a sharp line: commands (intents to change state, DepositMoney) go through a write path that validates against the minimal domain model needed; queries (GetAccountSummary) are served from a purpose built, denormalized read model, often a materialized view, that is optimized purely for retrieval speed, independent of how the write side is shaped. The read model is kept current by listening to write side changes, and is thus eventually consistent with the write side, acceptable for a social feed, unacceptable for a user expecting to see their own bank transfer land instantly (a case requiring explicit read your own writes handling).

Event Sourcing is a separate, complementary decision: instead of storing current state (a balance column overwritten on every update), you store the immutable, append only sequence of events that produced it (AccountOpened, MoneyDeposited, MoneyWithdrawn). Current state becomes a derived value, computed by replaying the stream from the start (or from a snapshot, a periodic saved checkpoint, purely a performance optimization for long streams, added only once replay is actually slow). This is applied at the level of an aggregate, a bounded cluster with one root identity, like a bank account or shopping cart, whose lifecycle is fully reconstructable from its own stream of versioned events. The aggregate's apply method is a pure state transition function with no business logic; validation and event raising happen in the command handler, which loads the aggregate by replay, validates, and appends new events to the event store with an optimistic concurrency check (reject the append if another writer already advanced the stream version).

Read projections are independent consumers of the event stream, each building exactly the view a specific query needs, an account balance table, a monthly statement table, a suspicious activity list, and, crucially, new projections can be built at any time by replaying all historical events, answering questions you never anticipated when the events were first recorded. This replay capability is the "killer feature": it lets you fix a buggy projection by rebuilding it from scratch, recover a corrupted read database by wiping and replaying, and answer temporal queries ("what was the state at 3pm Tuesday?") by replaying only up to that point. It also gives you a complete, immutable audit trail for free, often a hard regulatory requirement in finance, healthcare, or legal domains.

The costs are equally real and must be weighed honestly. Event schema versioning is an ongoing burden: events live forever and cannot be edited, so evolving your understanding of the domain requires upcasting (transforming old format events to new format at load time), versioned event type names, or schema tolerant serialization, there is no clean universal answer. Eventual consistency must be designed into the UX explicitly. Operational complexity is significant: an event store to run, multiple read model databases, projection workers that can lag or crash (and must track their processed position durably and idempotently). And the learning curve is steep for teams used to CRUD.

State this plainly and often: CQRS and event sourcing are independent choices, you can use CQRS with a conventional database and in process events with no event store at all, or use event sourcing with a single combined read/write model (unusual but valid). Reach for event sourcing only when all of these are true: a genuine audit/regulatory requirement, domain history that is itself a first class business concern, a team with the operational maturity to run it, and a clear plan for eventual consistency. For a blog platform or simple CRUD admin tool, use a database with an updated at column and move on, adopting this pattern because it "sounds powerful" without the matching need is the classic mistake.

Prove it: Design an event sourced aggregate (e.g., a bank account or shopping cart): list its events, show how current state is rebuilt by replaying them, design one read projection, and then state plainly when this whole approach would be overkill.

Level 10 Composing, Evolving, and Migrating Between Styles.

Capability: Look at a real system in its full context and choose, blend, and sequence architectural styles with genuine judgment, then plan the migration with named triggers and verifiable fitness functions.

Concept cluster: Hybrid architectures (real systems blend styles), the strangler fig migration, evolutionary architecture and fitness functions, architecture decision records, Conway's law and team topology, reversibility and blast radius, migration paths (mud becomes modular monolith becomes selective services becomes events), avoiding resume driven and cargo cult architecture.

Teaching.

No real production system lives entirely inside one style from this ladder. A mature system might run a modular monolith at its core for tightly related domains, a couple of microservices extracted where an independent scaling or compliance signal was unambiguous, an event driven seam between components owned by different teams, a serverless function for bursty webhook ingestion, and CQRS with event sourcing on the one aggregate that genuinely needs an audit trail. This is not confusion, it's maturity, provided the reasoning behind each zone is made explicit.

The Big Ball of Mud usually starts as the right short term call (move fast, ship) and becomes wrong when specific signals appear: feature velocity collapsing despite team growth, fixes in one area breaking unrelated areas, onboarding taking months, and "only Dave understands that module" becoming load bearing.

The safe path out is the Strangler Fig migration (Fowler, after the tree that grows around and eventually replaces its host): place a facade in front of the legacy system so all requests hit it first; extract one bounded slice of behavior into the new style; redirect that slice's traffic at the facade while the rest still goes to legacy; validate the new implementation (run in parallel if needed); delete the legacy path for that slice; repeat. Never big bang rewrite, the facade keeps the system always working and the migration always reversible slice by slice.

Evolutionary architecture (Ford, Parsons, Kua) makes structural properties enforceable rather than aspirational via fitness functions, automated checks verifying a specific architectural property still holds: an import graph test asserting no catalog domain class imports from payments, a p99 latency assertion in the build pipeline, a chaos engineering check that one service's outage doesn't degrade more than one user facing feature. A fitness function should check something that could plausibly be violated under real pressure, checking file naming conventions is architecture fitness theater, not a real constraint.

Architecture Decision Records (ADRs), short documents capturing context, options considered, the decision, and consequences (Michael Nygard's format: Title, Status, Context, Decision, Consequences), force explicit reasoning now and preserve why the system looks the way it does for the engineer who inherits it in eighteen months, after everyone in the original room has moved on.

Conway's Law (1967): organizations design systems that mirror their own communication structure. If two teams share ownership of a module, it will be pulled in two directions and grow incoherent; if you want a modular architecture, you need a matching modular org, the inverse Conway maneuver is to deliberately restructure teams first so the target architecture follows. Team Topologies (Skelton & Pais) names four team shapes, stream aligned (owns a product slice end to end), platform (reduces cognitive load for stream aligned teams), enabling (temporary, teaches a new capability then dissolves), complicated subsystem (owns something requiring deep specialism), as a prescriptive vocabulary for this alignment.

Every architectural decision should be sized by two questions: reversibility, is this a cheap "two way door" (rename a module) or an expensive "one way door" (commit to a wire protocol other systems now depend on)?, and blast radius, how much of the system is affected if this decision turns out wrong? Decisions with large blast radius and low reversibility deserve proportionally more upfront rigor and more fitness functions watching them.

The well worn migration path most systems travel (not every system needs to go all the way): Big Ball of Mud becomes Layered Monolith (cheap, meaningful first improvement) becomes Modular Monolith (where most teams should live, most of microservices' ownership benefit at a fraction of the cost) becomes Selective Service Extraction (one or two modules, for a compelling, specific reason) becomes Event Driven Seams (where extracted services need to communicate without synchronous coupling risk) becomes Full Service Mesh with CQRS/ES where justified (genuinely expensive, needed only at real scale).

The master level failure modes are all about false justification: resume driven architecture (choosing a technology because it's exciting or CV friendly, not because it solves your actual problem), cargo cult architecture (copying a famous company's architecture without its scale or constraints, Netflix's microservices exist because of Netflix's specific organizational scale, not because microservices are inherently superior), and the distributed monolith (extracting services from an unstructured codebase without cleaning the coupling first, buying all the network tax with none of the autonomy). Architectural sophistication is not knowing more patterns, it is knowing which pattern fits now, what the next migration step looks like when it stops fitting, and having the discipline to name the trigger signal, define the fitness function, and write the ADR before you build anything.

Prove it: Take a real or hypothetical system and write a phased evolution plan from a big ball of mud to its fitting end state, naming the trigger signal that justifies each migration step and the fitness function that would tell you the step is actually working.

Glossary.

Accidental complexity, Difficulty introduced by tools, frameworks, or poor decisions, as opposed to the problem itself; reducible through better architecture.

ACID transaction, Atomicity, Consistency, Isolation, Durability: a database guarantee a single database monolith can wrap around a whole business operation; distributed systems must approximate it with sagas.

Adapter, A concrete class implementing a port, allowed to import external frameworks; translates between the domain's language and the outside world's.

Aggregate, A bounded cluster of domain objects with one root identity, treated as a consistency boundary; the unit of event sourcing.

Architecture Decision Record (ADR), A short document capturing the context, options, decision, and consequences of one architectural choice.

At least once delivery, A broker guarantee that a message is delivered one or more times; requires idempotent consumers.

Big Ball of Mud, A system with no discernible structure; any part may depend on any other part.

Bounded context, A DDD boundary within which a domain model is internally consistent; typically maps to one module or service.

Business layer, The layer holding domain rules, between presentation and data access.

Choreography, Event driven coordination with no central controller; each service reacts and emits independently.

Circuit breaker, Tracks failure rate of a dependency; "opens" after a threshold to fail fast and let the dependency recover.

Cohesion, The degree to which the contents of one module belong together.

Cold start, The latency penalty of provisioning a fresh FaaS execution environment.

Command, A directed instruction to change state, expecting success/failure (contrast: event).

Composition root, The one place (usually startup code) that wires concrete adapters to abstract ports.

Conway's Law, Systems mirror the communication structure of the organizations that build them.

Coupling, The degree to which one component depends on another's internals.

CQRS, Command Query Responsibility Segregation: separate models for writes (commands) and reads (queries).

Data ownership per service, Each microservice exclusively owns its data store; no cross service database access.

Dependency Inversion Principle, High level modules should depend on abstractions they own, not on low level details.

Dependency Rule, In Clean Architecture, source code dependencies point inward only, toward the domain.

Distributed monolith, Services split across a network but still tightly coupled (shared DB, synchronous chains), worst of both worlds.

Domain core / entity, The framework free center of the codebase containing business rules and invariants.

Driving / driven adapter, Adapters that call into the app (primary) vs. adapters the app calls out to (secondary).

Dual write problem, The hazard of writing to a database and a broker as two non atomic operations.

ESB (Enterprise Service Bus), SOA era middleware that centralizes routing/transformation; criticized as a bottleneck ("smart pipes").

Essential complexity, Complexity inherent to the problem domain, not removable by better structure.

Eventual consistency, Different parts of a system may temporarily disagree, converging over time.

Event, An immutable, past tense fact ("OrderPlaced"); contrast with command.

Event sourcing, Persisting an aggregate's state as an append only log of events, deriving current state by replay.

Event store, The append only, ordered database of domain events, supporting append (with optimistic concurrency) and load by stream.

Fat controller, An anti pattern where a route handler absorbs business logic, data access, and side effects.

Fitness function, An automated check verifying an architectural property still holds.

Hexagonal architecture (Ports and Adapters), Cockburn's model: domain at center, ports as interfaces, adapters plugging in from outside.

Hybrid architecture, A real system blending more than one architectural style.

Idempotent consumer, A consumer for which processing the same message twice produces the same result as once.

In process call, A function call within one process; fast, cannot partially fail, needs no serialization.

Layer vs. tier, Layer is logical code organization; tier is physical deployment boundary.

Leaky layer, A layer exposing implementation details of the layer below it (e.g., ORM entities in an API response).

Load balancer, Distributes traffic across multiple stateless replica instances.

Materialized view, A precomputed, stored query result kept current as data changes; the typical shape of a CQRS read projection.

Message broker, Middleware (Kafka, RabbitMQ, SQS) decoupling producers from consumers in time and space.

Microservice, A small, independently deployable service owning its own data, communicating via defined contracts.

Modular monolith, A single deployable with enforced internal module boundaries and hidden internals.

Monolith, A system deployed as one process; describes deployment topology, not code quality.

Onion Architecture, Palermo's concentric ring model, equivalent to hexagonal/clean.

Operational tax, The ongoing cost of running distributed services: discovery, tracing, pipelines, on call burden.

Orchestration, Event driven coordination via a central controller (saga coordinator) directing each step.

Outbox pattern, Solves the dual write problem: write domain data and a pending event to the same DB transaction; a relay publishes to the broker.

Port, A domain owned interface describing what the domain needs from the outside world.

Projection, A function/consumer that turns an event stream into a read model.

Repository pattern, A class encapsulating persistence logic behind a collection like interface (find, save).

Reversibility / blast radius, How easily a decision can be undone, and how much of the system is affected if it's wrong.

Saga, A sequence of local transactions with compensating transactions, replacing a single ACID transaction across services.

Scale to zero, A FaaS platform tearing down all instances (and cost) when idle.

Separation of concerns, Each unit of code should have exactly one clear reason to change.

Service contract, The published, stable interface (API shape, SLAs, versioning) that consumers depend on.

Snapshot, A periodic checkpoint of computed aggregate state, avoiding full replay from the beginning.

SOA, Service Oriented Architecture: enterprise services communicating via contracts, historically via an ESB.

Strangler fig migration, Incrementally replacing a legacy system behind a facade, slice by slice, never a big bang rewrite.

Stream (event stream), The ordered sequence of all events for one aggregate instance.

Team Topology, A framework (Skelton & Pais) naming stream aligned, platform, enabling, and complicated subsystem teams.

Temporal decoupling, Producer and consumer of an event need not run at the same time.

Temporal query, Asking what an aggregate's state was at a past point in time, answered by replaying events up to it.

Vendor lock in, Dependence on a cloud provider's proprietary APIs/bindings, making migration costly.


Part 5. Why Architecture Exists.

L01, Why Architecture Exists, Coupling, Cohesion, and the Big Ball of Mud.
Structure is not bureaucracy: every hour you spend on architecture is buying back hours you would otherwise spend untangling code that was never designed to change.

Tier: Beginner Lesson handle: Take a real "everything in the controller" endpoint and annotate where it mixes HTTP parsing, business rules, and database access; then describe one likely future change and explain, line by line, why it would hurt.

Intuition.

Picture a kitchen drawer. You know the one. It has rubber bands, a dead battery, three pens that don't work, a takeout menu for a restaurant that closed in 2019, a USB cable whose other end is lost forever, and somewhere at the back, the scissors you actually needed. Everything is technically in one place, so in a narrow sense it is "organized." But finding anything takes excavation. Moving anything risks avalanche. You cannot tell what belongs there and what doesn't. Nothing has a reason for being next to anything else.

Now picture a kitchen where knives live with knives, baking tools with baking tools, and the spatula is always in the drawer next to the stove. You reach without thinking. Someone new to your kitchen can find things without asking. If you get a new spatula, you know exactly where it goes.

That is architecture. Not elegance for its own sake. Not theory. The concrete, practical difference between "I can find and change anything in ten minutes" and "I'm afraid to touch anything because I don't know what else I'll break."

Software without architecture does not start ugly. It starts completely fine. One file. One function. It works. You ship it. Then someone wants a new feature. You add it, right next to the first thing, because that's where your cursor already is. Then another. Then a bug fix that touches the same block of code as the feature. Then a performance optimization that needs to know about the database, so you put the query right there. Then a new developer joins and doesn't know where anything "should" go, so they put it wherever seems closest to what they're working on.

Six months later you have the drawer. You have what the software world calls a Big Ball of Mud: a system where every part quietly depends on every other part, where no piece has a clear responsibility, and where changing anything requires understanding everything.

This lesson is about why that happens, what forces drive it, and how recognizing those forces is the first step toward doing something about them.

What's Actually Happening.

Essential Complexity vs. Accidental Complexity.

Before we talk about solutions, we need an honest diagnosis.

Building software is inherently hard. The business problem you are solving, booking an appointment, processing a payment, matching a buyer to a seller, has real complexity. There are edge cases, rules, constraints, and states that genuinely exist in the domain whether you like it or not. This is called essential complexity. You cannot engineer it away. You can only make sure your code reflects it clearly.

But there is a second kind of difficulty: the difficulty that your code creates for itself. The confusion that comes from mixing unrelated concerns in the same place. The fragility that comes from functions that know too much about each other. The fear that comes from not understanding what a piece of code is supposed to do. This is accidental complexity: complexity you added, usually without meaning to. The good news is you can reduce accidental complexity. That is most of what software architecture is about.

When a codebase becomes painful to work in, engineers often blame the domain. "This is just a hard problem." Sometimes that's true. But often the pain is accidental. The domain isn't that hard, the code just never had a structure that matched it.

What Is Coupling?.

Coupling is the degree to which one piece of code depends on another piece of code.

Tight coupling means piece A cannot do its job without knowing a lot about piece B, its internal structure, how it's implemented, what shape its data is. If B changes, A probably needs to change too.

Loose coupling means A depends on B only through a thin, stable interface. A knows what B does, not how it does it. If B changes its internals, A doesn't care.

Here is a concrete example. Imagine a function that sends a notification:

This function knows about your database brand (Postgres), your database connection details, your SQL schema (there is a users table with an email column), your email vendor (SendGrid), and your environment variable naming. That's six things it depends on, six reasons it might need to change, and six things that break if any of them shift.

Now the function knows almost nothing about the outside world. You pass it what it needs. It does one job. You can test it without a real database. You can swap the email service. If the SQL schema changes, this function is untouched.

Coupling is not binary, it's a spectrum. The goal is not zero coupling (that is impossible; your code has to talk to something). The goal is intentional coupling: knowing where your dependencies are and keeping them at the boundaries of your system, not scattered through the middle.

What Is Cohesion?.

Cohesion is the degree to which the things inside a single module or class or file belong together.

High cohesion means: everything in this file is here because it genuinely relates to the same job. An OrderCalculator class that computes order totals, applies discounts, and calculates tax has high cohesion. All three things are part of the same job: pricing an order.

Low cohesion means: this file does several unrelated jobs and the only reason they're together is historical accident. An OrderController that calculates totals, sends emails, writes to the audit log, updates inventory, and validates the user's session has low cohesion. Those concerns don't really belong together. They ended up together because they all needed to happen when an order was placed, and "when an order is placed" is not a concept, it's an event that triggers many separate concerns.

The goal is high cohesion and low coupling: each piece of your system has a clear, focused job, and the pieces talk to each other only through clean, minimal interfaces.

Separation of Concerns.

Separation of concerns is the principle that a piece of code should be responsible for exactly one concern, one clear, nameable thing, and that things with different concerns should be kept apart.

In a web application, the clearest example is the separation between:
HTTP parsing, reading the request, extracting parameters, validating that required fields exist, returning the right HTTP status codes.
Business logic, applying the rules of your domain. What is an order? When is a discount valid? What happens if stock runs out?
Data access, talking to the database. How do you query for a user? How do you persist an order?

These are genuinely different concerns. They change for different reasons. HTTP parsing changes when your API contract changes. Business logic changes when the product team wants new rules. Data access changes when you migrate databases, add caching, or change your schema.

When they are mixed together, when your HTTP handler is also running SQL queries and implementing business rules, those changes collide. You cannot change one without touching the others. You cannot test them in isolation. You cannot understand any one of them without understanding all of them.

The Fat Controller Anti Pattern.

In MVC style web frameworks (Rails, Django, Laravel, Express with a router, Spring MVC), the controller is the layer that handles HTTP requests and coordinates a response. It's supposed to be thin: receive the request, call something else to do the work, send the response.

The fat controller is what happens when the "something else" never gets built. The controller expands to fill the vacuum. It becomes the place where HTTP parsing lives alongside business logic alongside SQL queries alongside error handling alongside logging. It is not a controller anymore. It is a drawer.

Here is a realistic, if painful, fat controller endpoint:

This function is about 60 lines. In a real codebase this pattern produces controllers that run 300, 500, or even 1000 lines. Every line does something real. The function "works." But look at how many distinct jobs it is doing simultaneously.

The Cost of Change.

Here is why this matters. Software is not written once and left alone. Software changes. Products evolve. Requirements shift. Business rules update. New vendors get chosen. Databases get migrated. What architecture is really about is the cost of future change.

In the fat controller above, consider what happens when the following business requirement comes in:
"We're adding a loyalty points system. When a user places an order, they should earn one point per dollar spent. Points should be shown on the order confirmation page."

Where does this go? It goes in the controller. Next to the coupon logic. Inside the same function. Now the controller is 80 lines. It knows about users, products, coupons, orders, email, and loyalty points. Next month: a new requirement. And the month after that.

Or consider: "We're moving from SendGrid to Postmark." Every place your codebase directly instantiates SendGrid has to change. If that instantiation lives in controllers, you're hunting through every controller. If it lives in one EmailService class, you change one file.

Or: "We need to write tests for the coupon discount logic." To test the fat controller, you need a real database (or a complete mock of one), a real HTTP request/response cycle, and a real email service. The test setup is so painful that most teams don't write it. The coupon logic never gets tested in isolation. Bugs hide there.

This is the cost of change: not just the work of making the change, but the archaeology required to understand what you're changing, the fear of breaking something else, the inability to test anything in isolation, and the eventual paralysis where the team moves slower the older the codebase gets.

Good architecture does not make software immune to change. It makes change cheap. It gives change a place to go.

Why the Big Ball of Mud Grows.

The Big Ball of Mud is not the result of bad engineers. It is the result of rational short term decisions compounding over time.

The shortest path to getting a feature working is usually to put the new code next to the old code that is almost doing what you need. That is always true. Introducing a new abstraction, a OrderService, a CouponRepository, a UserAuthorizationPolicy, costs time now in exchange for flexibility later. When there is deadline pressure, later never comes. The ball gets a little muddier.

This is sometimes called technical debt: borrowing from the future to deliver faster today. A little technical debt is fine. Software shipped imperfectly beats perfect software never shipped. The problem is debt you never pay back. Interest compounds. Eventually the team is spending more time managing the debt than building new things.

Architecture is not about never taking on debt. It's about knowing when you are taking it on, approximately what it will cost, and having a plan to manage it.

Why Structure Beats Cleverness.

There is a temptation, especially for skilled engineers, to solve complexity with cleverness. A smart metaprogramming trick. A carefully tuned regular expression that does something remarkable. An abstraction so abstract it handles all possible future cases simultaneously.

These solutions have a fundamental problem: they are harder to change than simple code, not easier. You cannot change a clever piece of code without deeply understanding the cleverness first. If the person who wrote it is gone, or if you wrote it six months ago and have forgotten the context, clever code is hostile.

Simple, structured code can be understood by a new team member in ten minutes. It can be tested piece by piece. It can be changed in one place without breaking another. "Clever" is a competitive advantage for the day you write it and a liability for every day after.

The deepest form of cleverness in software is structure: carving the system up so cleanly that each piece is simple, even if the overall problem is hard.

The Workflow (copy this).

Use this procedure any time you are looking at a piece of code and asking yourself "is this well architected?" It applies to code reviews, refactoring sessions, and your own new work.

1. Find the outermost entry point.
In a web application this is usually the route handler or controller function. Start there.

2. List every distinct concern you see in that function.
Write them down. Be specific. "Database query to get user" is more useful than "data access." "Validate that the user is not banned" is more useful than "business logic." Aim for ten to twenty words per concern.

3. Ask: "For what reason would each concern change?"
HTTP parsing changes when your API contract changes. Business rules change when the product team changes requirements. Data access changes when you change databases or add caching. If two concerns would change for the same reason, they might belong together. If they would change for different reasons, they should probably be separated.

4. Draw lines.
Physically or mentally draw lines between the groups of concerns. Each group should become, eventually, a separate module, class, or service. For now, just naming the groups is progress.

5. Pick one future change and trace it.
Choose a plausible future requirement. Walk through the code line by line and mark every line that would need to change to implement it. The more lines you mark, and the more they are scattered through unrelated concerns, the higher the cost of change.

6. Ask: "Could I test each concern in isolation right now?"
If testing the business logic requires spinning up a real database and an HTTP server, the answer is no. That is a design smell. Note it.

7. Write down what the ideal structure would look like.
Not a full refactoring plan, just the shape. "There should be a UserRepository that owns all user queries. There should be an OrderPricingService that owns all discount and coupon logic. The controller should call both and return the result." This is the seed of an architectural intention.

Produce the Artifact.

The lesson handle for L01 is: take a real "everything in the controller" endpoint, annotate where it mixes HTTP parsing, business rules, and database access, and then describe one likely future change and explain, line by line, why it would hurt.

Here is how to do it, using the fat controller from earlier.

Step 1: Copy the code somewhere you can annotate it.

In a real session this might be a file in your editor, a doc, a notebook. Anywhere you can write inline comments.

Step 2: Add category tags to each significant block.

Go through the function and mark each section. Use consistent labels. Here is the annotated version:

Now you can see it clearly: HTTP, DB, BIZ, and SIDE EFFECT concerns are woven together throughout the function. There is no way to read the business logic without reading the SQL. There is no way to change the email vendor without opening this file. There is no way to test the coupon calculation without a live database.

Step 3: Pick a future change.

Let's say the product team comes to you and says:
"We need to add a maximum coupon discount. No coupon should be able to reduce an order by more than $50, no matter what percentage it is."

This sounds like a one line change. Here is what it actually requires.

Lines that must change or be carefully read:

That is the code you actually change. But here is what you must understand before you can safely change it:
Lines 1 8 (HTTP parsing): You must read these to know whether total has been correctly initialized before the coupon block. If validation changes in the future and items can be empty, total might be zero, and the $50 cap interacts unexpectedly with a zero total.
Lines 15 25 (pricing loop): You must understand how total is computed, what rounding, what assumptions, to know what value you are capping.
Lines 27 38 (coupon block): You are changing this. But you must understand the silent ignore behavior for invalid coupons (line 36 implicit). Is the cap also applied silently, or should an invalid coupon after the cap be surfaced?
Lines 40 43 (DB write): The total you insert into the database is now post cap. Does the database schema store the discount separately? If it does, you now need to store discountAmount too, which means adding a column, which means a migration, which ripples out.
Lines 45 50 (email): The email says "for $X." If the display was showing pre cap totals before and now shows post cap totals, the copy might need to change.

A one line business rule change requires understanding the entire function, touching the database schema, and potentially updating email copy, because everything is in the same place and nothing is independent. That is the cost of coupling.

Step 4: Write your annotation.

Your deliverable is a document (could be a code comment, a doc, a review note) that says:
Here is the function.
Here are the three (or four, or five) concerns mixed together, labeled.
Here is one future change.
Here is why it's more expensive than it looks: these lines must be understood, these lines might need to change, and these are the risks.

If you can write that document clearly, you have internalized the lesson. You can see coupling. You can measure the cost of change. You are ready to learn how to reduce it.

Pitfalls.

1. Assuming the problem is the language or framework.
"Express doesn't enforce any structure" or "Django's views make it easy to put everything in one place." Frameworks don't cause big balls of mud, habits and time pressure do. Any framework can be used with or without discipline.

Fix: Treat the framework as a host for your code, not a blueprint for your architecture. The framework handles HTTP; you handle structure.

2. Thinking "it's only small right now, I'll fix it later."
Every big ball of mud started small. The habits you establish in a 200 line codebase are the habits you carry into a 200,000 line codebase.

Fix: Practice structure on small projects. The overhead is low, the learning is high.

3. Refactoring before you understand.
The temptation, having seen the fat controller, is to immediately start splitting it into services. But if you don't understand the business rules hidden in the code, you will split them wrong and introduce bugs.

Fix: Annotate first, understand second, refactor third. Your annotation exercise is not a warm up, it is a prerequisite.

4. Over engineering the first version.
The opposite of the fat controller is an over architected system with seventeen layers, three abstraction boundaries, and dependency injection for everything, applied to a service that handles ten requests a day. That is equally bad: the cost of change is now "understand the entire framework before touching anything."

Fix: Match the structure to the size and complexity of the problem. A startup's MVP needs less architecture than a bank's payments system. Grow structure as complexity grows.

5. Confusing "separation" with "many files."
Splitting one 200 line file into four 50 line files that all import each other freely and call each other's internals is not separation of concerns. It is rearranging deck chairs.

Fix: The question is not "how many files?" but "would a change to A require a change to B?" If yes, they are still coupled, regardless of how many files they live in.

6. Treating architecture as a one time decision.
Architecture is not a diagram you draw at the beginning of a project and then implement. It evolves. Good teams revisit it regularly, identify where coupling has crept back in, and pay down the debt incrementally.

Fix: Make "does the code still match the intended structure?" a regular conversation, in code review, in sprint retrospectives, as part of how you onboard new engineers.

Terms Used.
Architecture, the set of structures that make up a system: how its parts are divided, how they communicate, and the principles that guide these decisions over time.
Big Ball of Mud, a system with no discernible structure, where any part may depend on any other part and responsibilities are undefined. Coined by Brian Foote and Joseph Yoder in their 1997 paper of the same name.
Coupling, the degree to which one component depends on the internals of another. Tight coupling means changes to one force changes to the other. Loose coupling means changes are contained.
Cohesion, the degree to which the things inside a single component belong together. High cohesion means everything in a module serves the same purpose. Low cohesion means unrelated things have been lumped together.
Separation of concerns, the principle that each piece of code should address exactly one concern, and that different concerns should live apart. Attributed to Edsger Dijkstra, 1974.
Essential complexity, the inherent difficulty of the problem being solved. Cannot be architected away; can only be made legible.
Accidental complexity, difficulty introduced by the implementation, not the problem. The target of good architecture.
Fat controller, an anti pattern where a web framework's controller or route handler grows to absorb business logic, data access, and side effects that should live elsewhere.
Technical debt, a metaphor for the implied cost of cutting corners: the work deferred now that must be done later, with interest.
Business logic / business rules, the rules specific to the domain your software operates in. "A coupon can reduce an order by at most $50" is a business rule. "SELECT FROM coupons" is not.
HTTP parsing, the work of reading an HTTP request: extracting headers, path parameters, query strings, and body; validating that required fields are present; mapping the result to a well typed structure.
Data access, the work of reading from and writing to persistent storage: databases, caches, object stores. Distinct from the business logic that decides what to read or write.
Side effects, actions that reach beyond the current computation to change the outside world: sending an email, publishing an event, writing a file. Should be explicit and isolated.
Cost of change, the total effort required to implement a modification to the system, including understanding what to change, making the change safely, testing it, and deploying it.
Module, a discrete, independently addressable unit of code. In different languages this might be a class, a file, a package, or a namespace.

Going Deeper.

Before Moving to L02.

Do this with at least one piece of code you have actually written or maintained:
Find a controller, view, or handler that has grown fat. (If you don't have a personal codebase, any open source repository with an "examples" or "tutorial" section usually has at least one.)
Produce the annotation artifact: label every line with its concern, identify the mixing, pick one future change, and trace its blast radius.
Write a paragraph, not code, prose, describing what the ideal structure would look like. What would you name the separable pieces? What would each one own?

Don't refactor it yet. The point of this exercise is to train your eye to see the mixing. Refactoring before you can reliably see the problem leads to refactoring that does not actually fix it.

A Note on Scale.

Everything in this lesson applies to a single endpoint. But the same forces, coupling, cohesion, the cost of change, operate at every scale of a system. A fat controller is the small scale version of the same problem that produces a monolith that can't be deployed independently, or a "services mesh" where every service calls every other service directly. The vocabulary and the intuition you build here will apply all the way up the ladder.

Bridging to L02.

You have seen the problem: everything in one place, concerns mixed, change expensive. The natural question is: where should things go instead?

The oldest and most widely understood answer is the layered architecture (sometimes called N Tier architecture): divide the system into horizontal layers, where each layer has a specific kind of responsibility and can only talk to the layer below it. The top layer handles HTTP. The layer below it handles business logic. The layer below that handles data access. Nothing reaches across layers; everything goes through its neighbor.

L02 is about how that model works, where it fits, where it breaks down, and how to apply it in a real backend. You will build the structured version of the fat controller we annotated here, and you will be able to measure exactly what you gained.


Part 6. Layered N Tier.

L02, Layered and N Tier Architecture, The Default Structure.
The blueprint everyone starts with: Layered architecture is the pattern you are already using, even if you have never heard the name, understanding it consciously is what turns instinct into craft.

Tier: Beginner Lesson handle: Refactor the Rung 1 mud endpoint into presentation, service/business, and data access layers, and state the single dependency rule each layer must obey, then point to the one dependency that still feels backwards.

Intuition.

Imagine a restaurant. When you sit down and order, your interaction is entirely with the waiter. You never walk into the kitchen. You certainly never descend into the basement to retrieve your own wine from the cellar. The waiter takes your order, translates it into kitchen language, and hands food back to you. The kitchen takes orders from waiters, cooks the food, and coordinates with the cellar for ingredients. The cellar just stores things and responds to requests from the kitchen.

Now notice the rule that makes this work: communication only flows downward, and responses flow back up. You do not shout through the wall at the chef. The chef does not call you to ask if you want salt. The cellar does not text the waiter directly. Each layer talks only to the layer directly below it. If that rule breaks, if the cellar starts calling diners directly, or if a waiter skips the kitchen and plates food himself, the restaurant descends into chaos. Orders get lost. Food comes out wrong. Nobody knows who is responsible for what.

Layered architecture applies exactly this restaurant logic to software. You divide your application into horizontal bands, each with a single responsibility, and you enforce a rule: a layer may only depend on the layer directly below it. Never upward. Never skip layer. This one constraint, absurdly simple on paper, is what separates maintainable code from the Big Ball of Mud you met in L01.

What's Actually Happening.

The Three Layer Model.

The version you will encounter most often in textbooks, job interviews, and production codebases has three layers:

1. Presentation Layer, also called the UI layer, the interface layer, or (in web APIs) the controller layer. This is everything that touches the outside world: HTTP request parsing, input validation (structural, not business), response formatting, authentication token verification, and routing. The presentation layer knows about HTTP status codes, JSON serialisation, and how to turn a into a sensible error message. It knows nothing about your database, your business rules, or how an order gets fulfilled. It only knows how to receive a call, hand it inward, and format whatever comes back.

2. Business Layer, also called the service layer, the domain layer, or the application layer depending on which tradition you are reading. This is where the rules of your problem domain live. "An order cannot be placed if the user's account is suspended." "A transfer between accounts must be atomic." "A discount applies if the cart total exceeds fifty dollars." None of these rules belong in your HTTP handlers, and none of them belong in your SQL queries. They live here, in plain code, expressed as methods on service classes or domain objects. The business layer calls downward into the data access layer to read and write data, but it has no idea whether that data lives in Postgres, Redis, or a flat file.

3. Data Access Layer, also called the persistence layer, the repository layer, or the DAL. This is the only place in the application that is allowed to speak directly to a database, a file system, a remote API, or any other external storage. It translates between the language of your application (domain objects, plain structs, typed records) and the language of storage (SQL queries, ORM calls, HTTP calls to a third party service). The data access layer does not make business decisions. It just reads and writes.

Here is what that looks like in pseudocode for a simple "create order" endpoint:

Each layer is doing exactly one kind of thing. If you need to change how orders are stored, you touch OrderRepository and nothing else. If you need to add a new business rule (say, a maximum order size), you touch OrderService and nothing else. If you need to change the API response format, you touch the handler and nothing else.

The Downward Dependency Rule.

The rule is exact: dependencies flow only downward. The presentation layer depends on the business layer. The business layer depends on the data access layer. The data access layer depends on nothing inside your application (only on external libraries like database drivers).

"Depends on" means: imports from, instantiates, or calls. If your business layer imports an HTTP library to make a web request, that is fine, it depends on an external tool, not on a higher layer. But if your business layer imports a class from your controller layer, you have inverted a dependency and broken the rule.

Why does the direction matter? Because of the change propagation graph. When you modify a lower layer, the change can ripple upward to every layer that depends on it. When you modify a higher layer, the change cannot ripple downward, lower layers do not know the higher layers exist. If you let dependencies go in both directions, a change anywhere can ripple anywhere, which is the Big Ball of Mud again.

The one legal direction of dependency, nothing below ever imports from above.

Layers vs. Tiers: A Crucial Distinction.

Here is a source of confusion that trips up even experienced developers: the word "tier" technically means something different from "layer."

A layer is a logical grouping, a way of organising code. Layers are about responsibility and dependency, not about where code runs. Your three layers might all live in the same process, the same file, or even the same class (though that last one defeats the purpose).

A tier is a physical deployment boundary, a process, a machine, or a network hop. When your presentation layer runs as a browser application, your business layer runs as an application server, and your data access layer runs as a database server, you have a three tier deployment. But when your presentation, business, and data access layers all run inside a single Node.js process, you have a single tier deployment of a three layer architecture.

The confusion is that people use "n tier" as a synonym for "n layer" in casual speech. When someone says "this is a three tier app," they usually mean three logical layers, not necessarily three separate physical machines. The distinction starts to matter when you are making deployment decisions, a topic that will be central in L03 when you look at monoliths. For now, carry both definitions: logical (layer) and physical (tier).

The classic three tier deployment, browser on the client, application server in the middle, database at the back, became the dominant model for web applications in the late 1990s and remained so for over two decades. When people in the industry talk about "the traditional architecture," this is usually what they mean.

Separation of Concerns Made Concrete.

"Separation of concerns" is one of those principles that sounds obvious until you try to apply it and discover you have no idea where the lines go.

Here is a concrete test: look at a piece of code and ask yourself, "what reason would I have to change this?" If the answer has multiple independent motivations, you have mixed concerns.

Consider this code in a handler:

Why might you change this function?
The API response format changes (presentation concern)
The database schema changes (data access concern)
The business rule about suspended accounts changes (business concern)
The HTTP library changes (presentation concern)

Four independent reasons. Each one affects a different stakeholder: your API consumers, your DBA, your product manager, your platform team. When all four concerns are tangled in one function, any of the four can break the others. Separate them, and each concern becomes independently changeable.

The Business Layer Depends on the Database: The Weakness.

Here is the awkward truth about the three layer model as most people implement it: the business layer knows it is talking to a database. It calls and, functions that exist because there is a database underneath. The business layer does not directly write SQL, but it still depends on the data access layer.

Why is this a problem? Suppose you want to test your business rules. To run, you need to work, and save requires a real database connection. You cannot run a unit test of your business logic without a database. Or you have to set up a test database, populate it with fixtures, and tear it down after each test. That is slow, fragile, and annoying.

The deeper issue: your business rules, the most important, most carefully designed part of your application, depend on an infrastructure detail. The database is infrastructure. Business rules should not need to know it exists.

This is the crack in the layered model. It is not fatal, and the layered model remains enormously useful. But it is the motivating problem for the next wave of architectural patterns, hexagonal architecture, the ports and adapters model, clean architecture, onion architecture, all of which exist primarily to invert or eliminate this dependency. Those patterns are the subject of higher rungs. For now, name the weakness clearly: the business layer depends on the data access layer, which means it depends on your database technology.

You can mitigate this in the layered model by keeping your repository interfaces thin and consistent, by defining interfaces/contracts for your repositories and injecting them as dependencies, and by writing integration tests that cover the data access layer separately. But you cannot eliminate the dependency without moving to a more sophisticated architecture.

Leaky Layers.

A leaky layer is one that lets implementation details from a lower layer bleed through into a higher layer.

The most common example: database objects surfacing in the presentation layer. If your handler returns an ORM entity directly as a JSON response, the shape of your database table is now part of your public API. Change the column name, and you break your API. Add a column with sensitive data (say, password hash), and it shows up in your API responses. The database has leaked through every layer and is touching your users.

The fix is to translate between representations at each layer boundary. The data access layer returns a domain object. The business layer works with domain objects. The presentation layer transforms domain objects into API response shapes (sometimes called DTOs, Data Transfer Objects). Each layer speaks its own language internally and translates at the boundary.

Leaky layers are the most common failure mode of layered architecture in practice. The layered model does not prevent leaking, it only establishes the rule that should prevent it. Enforcement is a human discipline, supported over time by code review culture, linting, and sometimes module boundary tooling.

What About Four, Five, or N Layers?.

The three layer model is the canonical version, but nothing prevents you from adding layers. Common additions:
Application layer (between presentation and business): handles use case orchestration, "run the create order use case", separate from the domain rules themselves. This is the distinction that Domain Driven Design makes between Application Services and Domain Services.
Infrastructure layer: a catch all for everything external, email sending, payment gateways, message queues, caches. The data access layer is often one part of a broader infrastructure layer.
Anti corruption layer: a thin adapter layer that translates between your domain model and a third party system's model, preventing the third party's concepts from leaking into your domain.

More layers mean more precision about where each concern lives, at the cost of more boilerplate and more crossing of boundaries. For a small application, three layers is almost always the right choice. For a large domain with many external integrations, more granularity starts to pay.

The Horizontal vs. Vertical Dimension.

One thing the three layer model does not give you out of the box is a way to organise code by feature. Your UserService, OrderService, and PaymentService all live in the business layer together. Your UserRepository, OrderRepository, and PaymentRepository all live in the data access layer. As the application grows, the layers become landfills, every new feature dumps code into each layer, and the layers themselves become hard to navigate.

The standard response is to organise within each layer by feature or domain area. Instead of a flat directory, you might have. This helps, but you are still cutting horizontally first (by layer) and then vertically (by feature). Architectures that cut vertically first, the modular monolith, microservices, become relevant when horizontal layers get unwieldy. That is a topic for much later rungs.

The Workflow (copy this).

When you are building a new feature or untangling existing code into a layered structure, follow this process:

1. Identify what the feature touches.
Write down: What does the user send in? What decisions need to be made? What gets read or written? This maps roughly to: presentation (input/output), business (decisions), data access (reads/writes).

2. Start with the data access layer.
Define what you need to read and write. Write repository functions with clear, boring names: find by id, save, list by user. Do not put any conditional logic here. The repository should be dumb.

3. Write the business layer next.
Call your repositories. Put every business rule here. Write a function per use case: create order, cancel order, apply discount. If a function is getting long, ask whether it is mixing multiple use cases that should be separate functions.

4. Write the presentation layer last.
Parse the request. Call the service function. Format the response. Handle errors from the service by translating them into appropriate HTTP status codes. The handler should be short, often ten to fifteen lines.

5. Check the dependency direction.
Read every import statement. Each import should point downward or outward (to external libraries). If you find an upward import, it is a bug in your structure.

6. Check for leaks.
Trace a response from the database to the API consumer. Does any raw database object or SQL level concept reach the presentation layer? If yes, add a translation step at the right boundary.

7. Write a unit test for the business layer in isolation.
You will probably need to mock or stub your repositories. If mocking is painful, that is the data dependency weakness showing itself, note it, and do not fight the friction right now. The friction is real information.

Produce the Artifact.

You are going to take the Big Ball of Mud endpoint from L01 and refactor it into three layers. If you did not write a specific endpoint in L01, use this representative example, a "submit comment" endpoint that does everything in one place:

Step 1: Write the data access layer.

Pull out every database call. Give each its own function in a repository:

No business logic here. Just SQL wrapped in descriptive function names.

Step 2: Write the business layer.

Pull out every decision. The business layer calls repositories; it does not write SQL:

Notice that CommentService calls UserRepository and PostRepository, it depends on the layer below. That is correct and expected.

Step 3: Write the presentation layer.

The handler's only job is to translate the HTTP request into a service call, and translate the result (or error) back into HTTP:

Step 4: State the dependency rule for each layer.

Write out these three sentences, in your own words, from memory:
The presentation layer may only call into the business/service layer. It must not call repositories or the database directly.
The business layer may only call into the data access layer. It must not import HTTP libraries, parse request bodies, or know about response formats.
The data access layer may only call external storage (database drivers, HTTP clients to third party APIs). It must not contain business rules or know about HTTP.

Step 5: Identify the backwards dependency.

Now look at CommentService.submit comment. It calls UserRepository.find by id. That means the business layer, the heart of the application, the place where your domain rules live, depends on UserRepository, which is a data access concern. If you wanted to test submit comment in isolation, you would need a database (or a mock of the repository).

This is the dependency that still feels backwards: the business layer depends on the data access layer. Your most important code depends on your most infrastructural code. The business rules, which should be the stable, permanent core of the application, are coupled to a storage detail that might change.

Name it out loud: "My CommentService depends on UserRepository, which depends on my Postgres database. I cannot test my business rules without a database, and I cannot swap my database without modifying my service." That tension is real. Note it. You do not solve it at this rung, you solve it when you reach hexagonal and clean architecture in later lessons.

Pitfalls.

1. Putting business logic in the handler.
The handler grows to fifty lines because it feels faster to just add right there, next to the other validation.
Fix: Any conditional that involves your domain rules, not just "is this field present" but "does this action make sense given the current state of the world", belongs in the service layer. Move it. The pain of the refactor now will save three times the pain later.

2. Putting database calls in the handler.
You just need to check one thing, so you import the ORM directly in the handler. Saves creating a repository.
Fix: Create the repository. Even a one line wrapper. The discipline of never letting the handler touch the database is what keeps the separation intact. The moment you allow one exception, the rule erodes.

3. Making the repository do business decisions., the repository is doing domain filtering.
Fix: The repository fetches by identifier. The service decides what to do with what comes back. Split the find active non banned user into find by id in the repository and in the service.

4. Returning ORM objects from the repository into the presentation layer.
Your SQLAlchemy model / Hibernate entity / Prisma model comes back from the repository, gets passed through the service unchanged, and gets JSON serialised in the handler. Now your database schema is your API contract.
Fix: Define separate return types at each boundary. The repository returns a domain object (a plain struct or a typed record). The service works with domain objects. The handler transforms the domain object into a response DTO. Each boundary has its own translation step.

5. Skipping layers because it is "just a simple read."
A GET endpoint that just needs to return a list of comments goes directly from handler to repository, skipping the service.
Fix: For genuinely trivial reads where there are zero business rules, going handler becomes repository is a pragmatic trade off many teams accept. But be explicit about the exception, do not let it become the default. The risk is that "trivial" reads later acquire business rules (pagination limits, permission checks, filtering) and nobody moves them to the service layer because the pattern was never established.

6. Layer to layer coupling through concrete classes instead of interfaces.
CommentService directly instantiates. You cannot swap the repository for a test double or a different implementation.
Fix: Inject the repository as a dependency. The service takes a repository in its constructor (or as a function parameter). This is dependency injection, a foundational technique that makes layered architecture testable and flexible. Many frameworks provide DI containers to handle this automatically.

7. Organizing by layer instead of by feature.
All repositories in, all services in. As the app grows, you navigate across three directories to make one coherent change.
Fix: Within each layer, organise by feature or domain area. Or, as the app matures, consider whether a feature first organisation (where each feature folder contains its own presentation/service/repository files) suits you better. The layered model is about dependency rules, not about directory structure.

Terms Used.
Presentation layer: The layer responsible for receiving external input, formatting output, and handling communication protocols (HTTP, gRPC, WebSocket). Also called the controller layer or interface layer.
Business layer: The layer containing domain rules and use case logic. Also called the service layer, application layer, or domain layer. The "why" of your application lives here.
Data access layer (DAL): The layer responsible for reading and writing external storage, databases, file systems, third party APIs. Also called the persistence layer or repository layer.
Tier: A physical deployment boundary, a process, a machine, a network hop. Distinct from a layer (which is logical).
Layer: A logical grouping of code by responsibility and dependency level. Layers may or may not correspond to physical tiers.
Three tier architecture: The classic deployment pattern with a client tier, an application server tier, and a database tier.
Downward dependency rule: The constraint that each layer may only depend on layers below it, never above or sideways.
Separation of concerns: The principle that each unit of code should have a single, clearly bounded reason to change.
Leaky layer: A layer that exposes implementation details from the layer below it to the layer above, for example, an ORM entity surfacing in an HTTP response.
DTO (Data Transfer Object): A plain object used to carry data across a layer boundary, with a shape optimised for that boundary rather than for internal logic.
Dependency injection: The practice of providing a component's dependencies from the outside (via constructor, method, or container) rather than having the component instantiate them itself. Makes layers swappable and testable.
Repository pattern: A data access pattern in which a class encapsulates all persistence logic for a given domain entity, presenting a collection like interface (find, save, delete) to the layer above.
Domain object: A plain, in memory representation of a business entity, not tied to any specific database schema or serialisation format.
Anti corruption layer: A translation layer that sits between your domain and an external system, preventing the external system's data model and concepts from bleeding into your domain.

Going Deeper.

Before you move to L03, practice these:
Take a real codebase you have access to, a side project, an open source repo you have used. Find one route handler or controller action. Without touching the code, classify every line: is it presentation, business, or data access? If a line defies classification, it is almost certainly doing more than one thing.
Refactor the comment endpoint from the artifact section, but this time, add a fourth concern: sending a notification email to the post author when a comment is submitted. Where does the email call go? The service layer calls into an infrastructure layer (or a notification service). Notice that the question "where does this go" has a clear answer once the layers exist. In the mud, the answer was "wherever there is space."
Write a unit test for CommentService.submit comment that does not touch a real database. You will need to pass in mock versions of your repositories. This exercise will make the data dependency problem visceral rather than theoretical.
Read Martin Fowler's Patterns of Enterprise Application Architecture (2002), specifically the chapters on Layering and the Repository pattern. It is dated in its examples but precise in its definitions. The vocabulary in this lesson comes largely from that book.
Look up "dependency inversion principle", the D in SOLID. It is the theoretical grounding for why the business depends on data access feeling is backwards, and it is the hinge on which hexagonal and clean architectures turn.

The bridge to L03:

You now have a codebase organised into three layers, presentation, business, and data access, all running inside a single application process. Everything compiles together, deploys together, and starts together. When you deploy a new version, all three layers go live at once. When the application crashes, all three layers die together. When traffic spikes, you scale all three together.

This deployment strategy, everything in one process, has a name: the monolith. The word carries a vaguely negative connotation in 2020s engineering culture, but that reputation is largely undeserved. A well layered monolith is a mature, capable system, and most successful software products start as one. L03 will take the layered code you just wrote and examine it as a deployment unit, what its properties are, where its real limits are, and why it dominated software for decades before anyone seriously entertained the alternatives.


Part 7. The Monolith.

L03, The Monolith, One Deployable, and Why It's Underrated.
The monolith is not an accident: it is the simplest possible deployment topology, and understanding it deeply is a prerequisite for knowing when to leave it.

Tier: Novice Lesson handle: List five concrete operations (a multi step checkout, a schema migration, a cross feature refactor, a debugging session, a deploy) and explain why each is simpler inside one deployable than spread across a network.

Intuition.

Picture a restaurant kitchen. Every station, the grill, the saute pan, the fryer, the cold station, shares the same physical space. If the saute cook needs a ladle from the grill station, he reaches over and picks it up. No radio call, no waiting for a courier, no risk that the ladle is unavailable because the grill station crashed. Communication is fast, failure is localized, and the head chef can look left and right and see the entire operation at once.

Now imagine splitting that kitchen across three buildings connected by walkie talkies. The food might taste the same if the coordination is perfect, but every handoff now involves a radio call that might not go through, a walk across the parking lot that takes non zero time, and a failure mode (building two is on fire) that was impossible before.

A monolith is the one kitchen version of your software. Everything that needs to happen in response to a request lives in the same process, shares the same memory, and calls each other with ordinary function calls. A distributed system is the multi building version. The multi building version is sometimes the right answer, but only after you have genuinely outgrown the kitchen.

What's Actually Happening.

What "deployable unit" actually means.

When engineers talk about a monolith, they mean a single deployable artifact: one JAR file, one compiled binary, one Node.js process started with, one Python application run by gunicorn. The word "monolith" describes the deployment topology, how many separately running processes make up your system, not the internal structure of the code.

This distinction matters enormously and causes enormous confusion. A monolith can be internally well organized or a total disaster. An application built with clean layers, careful module boundaries, and sensible abstractions is still a monolith if it deploys as a single unit. An application with tangled spaghetti code is also a monolith. The word "monolith" says nothing about code quality. It says only: this is one process.

Two orthogonal axes: deployment topology vs. internal structure.

Think of it as a two by two grid:
Axis 1, Deployment topology: single deployable (monolith) vs. multiple deployables (distributed)
Axis 2, Internal structure: well organized (modules, layers, clear boundaries) vs. poorly organized (big ball of mud)

You can have any combination:
Well organized monolith (the modular monolith, see L05)
Poorly organized monolith (the ball of mud)
Well organized distributed system (microservices done right)
Poorly organized distributed system (a distributed ball of mud, arguably the worst of all worlds)

L02 introduced the idea of layered internal structure. That layering is an internal structure choice. It is completely compatible with, and often desirable inside, a monolith. When someone says "we need to move away from the monolith because the code is a mess," they are confusing the two axes. The code being a mess is an internal structure problem; splitting into services will not fix it, it will spread it across a network and add latency.

In process calls: what you give up when you leave.

Inside a monolith, when the OrderService needs to call the InventoryService, it calls a function. This sounds trivial. It is not.

A function call in a modern language runtime is measured in nanoseconds. It cannot partially fail, it either returns a value, throws an exception, or never returns (a bug). There is no network timeout. The call does not require a serialization format (JSON, protobuf). There is no versioning problem between caller and callee, they are compiled and deployed together. If the InventoryService changes its function signature, the compiler or type system tells you immediately, before anything ships.

When you split into two services communicating over HTTP or a message queue, every single one of those properties reverses. The call takes milliseconds. It can fail in a dozen new ways: connection refused, timeout, 500, malformed response, network partition. You must agree on a wire format. You must version your API. Breaking changes become deployment coordination problems.

None of that means you should never split. It means you should know exactly what you are trading away.

The shared database and ACID transactions.

A monolith typically uses a single database, and this gives you something distributed systems fight to recover: genuine ACID transactions spanning your entire domain.

ACID stands for Atomicity, Consistency, Isolation, Durability. When you place an order, you might need to:
Deduct items from inventory
Create an order record
Charge the customer's payment method (or at least reserve the funds)
Send a confirmation email record to a queue

Steps 1, 2, and 4 touch the database. In a monolith with a single database, you can wrap all of them in a single database transaction. If step 3 fails, the transaction rolls back. No order record exists. No inventory was deducted. The system remains consistent. You never need to write compensating logic to undo a partial operation.

In a distributed system with separate services each owning their own database, this is simply not possible. You cannot have a database transaction that spans two different database servers. You must instead implement a saga, a two phase commit, or some other distributed coordination protocol, all of which are substantially more complex, have failure modes of their own, and require you to write explicit rollback logic for every step.

For the checkout example: in a monolith, the checkout is one database transaction. In a distributed system, it is an orchestrated multi service saga with compensating transactions. The monolith version is not "worse" just because it is simpler.

The well structured monolith vs. the big ball of mud.

The big ball of mud is what happens when a monolith grows without discipline. Every module imports every other module. Business logic leaks into controllers. The database schema grows without any governing principle. Adding a feature requires understanding the whole system because the whole system is one tangled dependency graph. This is genuinely painful.

The well structured monolith has the same deployment topology but applies internal discipline. Modules have defined public interfaces. A User module exports only what the rest of the system should be allowed to use. The Order module does not reach into the internals of the Payment module, it calls the payment module's public API. Circular dependencies are prohibited. In languages with package access control (Java's package private, Python's convention of leading underscores, TypeScript's explicit barrel exports), you can even enforce these boundaries at the language level.

The well structured monolith is not a stepping stone to microservices. It is a destination in its own right. Many successful systems have run at significant scale as well structured monoliths for years: Basecamp, Stack Overflow, Shopify (for most of its history). The architectural pattern that formalizes this is the modular monolith, which we will cover in L05. For now, understand that the choice is not "messy monolith or microservices", it is "messy monolith, well structured monolith, or microservices," and the second option is underused.

Scaling a monolith: stateless replicas behind a load balancer.

One of the most persistent myths about monoliths is that they cannot scale. This is false. The correct statement is that they cannot independently scale individual components. The distinction matters.

A stateless monolith, one that holds no user session data in memory, stores all state in the database, and treats each request as independent, can be horizontally scaled by running multiple identical copies behind a load balancer. You deploy three instances of your application server. The load balancer distributes incoming requests across all three. Each instance is identical; any instance can handle any request. When traffic spikes, you spin up more instances. When traffic drops, you spin down.

This is not a theoretical claim. It is how many high traffic applications run. The bottleneck in this model is almost always the database, not the application tier. And database scaling techniques (read replicas, connection pooling, caching layers) are well understood and work regardless of whether the application tier is a monolith or a distributed system.

The scenario where a monolith genuinely struggles is when different parts of the system have wildly different resource profiles. If your image processing pipeline needs GPU memory and your API server needs none, running them in the same process forces every instance to pay the GPU cost even when processing no images. That is a real problem, but it is worth noting that it requires a very specific operational circumstance, and many systems never reach it.

The Workflow (copy this).

This is a practical checklist for evaluating whether a system you are working on (or designing) is using the monolith well or fighting it.
Identify the deployment artifact. What ships? One binary? One container? Multiple containers from a single? This tells you the deployment topology.
Audit the internal structure separately. Open the codebase. Can you draw a dependency diagram without it becoming a hairball? Are there clear module boundaries? Does anything import anything? Record what you find without conflating it with the deployment decision.
Locate the database usage. Is there one shared database? Multiple schemas in one server? Multiple servers? If one database, confirm whether cross entity operations use database transactions.
Check for statelessness. Does the application server store any session state in memory? If yes, does the load balancer use sticky sessions? Sticky sessions create hidden state that complicates scaling, note this.
Trace one end to end request. Pick a business critical operation (checkout, user registration, a report generation). Trace every step. Count the number of process boundaries crossed. In a monolith, this count should be zero or one (only the database call crosses a process boundary). If it is higher, you have a distributed system even if you think you have a monolith.
Identify the real pain. If the team is frustrated, ask: is the pain in the deployment topology (can't deploy this part without that part) or the internal structure (the code is too coupled to change safely)? The remedies are different.
Consider load characteristics. What is the peak request rate? Can the bottleneck (usually the DB) handle it with connection pooling and read replicas? If yes, horizontal scaling of stateless instances is available. If no, understand why before assuming microservices will help.

Produce the Artifact.

The lesson handle for this rung is: list five concrete operations and explain why each is simpler inside one deployable than spread across a network.

Work through each operation below. Write a short paragraph for each, two to five sentences. The goal is not to memorize a list but to build the reflex of asking "what exactly gets harder at a network boundary?" so that the question becomes automatic.

Operation 1: Multi step checkout

Describe what happens when a user completes a purchase. In a monolith: inventory check, payment reservation, order creation, and confirmation queue entry all happen inside one database transaction. If any step fails, the transaction rolls back atomically. In a distributed system: each step is a separate service call, any of which can fail independently, requiring a saga with compensating transactions written by hand. Write out the specific failure modes that the monolith eliminates.

Operation 2: Schema migration

A schema migration changes the database structure, adding a column, renaming a table, backfilling data. In a monolith: there is one database and one application. You run the migration, then deploy the new application code, usually in a coordinated sequence. In a distributed system: multiple services share interest in the affected tables (or each service has its own schema that must be migrated separately and kept in sync). Write out: who needs to be coordinated, what order the steps must happen in, and what breaks if they happen out of order.

Operation 3: Cross feature refactor

You discover that the User concept is represented three different ways in three different parts of the codebase, as a database row, as a session object, and as a DTO in the API layer, and you want to unify them. In a monolith: you can change all three representations in one pull request. The type system checks the change everywhere simultaneously. You see every broken caller at compile time. In a distributed system: if these representations span service boundaries, changing one requires a versioned API change, a migration plan, and coordination across teams who own different services. Write out the steps required in each case.

Operation 4: Debugging a production issue

A user reports that their order is showing as "pending" even though they paid. In a monolith: you attach a debugger or add logs, trace the execution path from the HTTP handler through the service layer into the database query, and see exactly what happened, all in one codebase, one log stream, one process. In a distributed system: the trail crosses multiple services, each with its own logs, potentially requiring distributed tracing infrastructure (Jaeger, Zipkin, or similar) to stitch the request together. Write out the specific steps required to find the bug in each case, and what additional infrastructure the distributed version requires.

Operation 5: A deploy

Deploying a new version of the application. In a monolith: you ship one artifact. Your CI pipeline builds one thing, your deployment system replaces one thing, your rollback is "redeploy the previous artifact." In a distributed system: you must manage the deployment ordering of potentially many services, ensure backward compatibility of APIs during the transition period, handle the case where service A is on version 2 while service B is still on version 1, and decide whether to deploy with a rolling update, blue green, or canary strategy for each service independently. Write out what "a deploy" actually involves in each case.

Once you have written all five, read them back and ask: could you answer the question "why would you ever build a monolith?" confidently to a skeptical colleague who had only heard that microservices are modern? If yes, you own this rung.

Pitfalls.

1. Confusing internal structure with deployment topology.

Teams say "our monolith is a problem" when what they mean is "our code is a mess." They split into microservices and are surprised when the mess follows them, now as a distributed mess with added network failure modes.

Fix: Before any deployment topology change, audit the internal structure independently. If the root cause is poor module boundaries, fix that first. A well structured monolith is a genuine, valid endpoint. L05 (the modular monolith) teaches this directly.

2. Assuming a monolith cannot scale.

The belief that "monolith = can't scale" leads teams to add distributed complexity before they have a scaling problem.

Fix: Verify the actual bottleneck with load testing. Stateless application tier replicas behind a load balancer scale horizontally. The database is almost always the real limit, and it requires the same attention whether your application tier is monolithic or distributed.

3. Storing session state in memory, then being surprised that replicas fail.

You scale to three instances but users randomly get logged out, because their session is in the memory of instance one and the load balancer sent them to instance two.

Fix: Store all session state externally (Redis, a database table, a signed cookie). Make the application tier genuinely stateless so that any instance can handle any request.

4. Treating "one database" as automatically meaning "good schema design."

A single database shared by a sloppy monolith can become a nightmare of undocumented dependencies, every table joins to every other table, schema changes break unexpected things, and nobody knows what is safe to delete.

Fix: Apply the same modularity discipline to the database schema that you apply to the code. Group tables by domain concept. Prefer explicit foreign keys over implicit join conventions. Even in a shared database, you can maintain logical ownership of tables by module.

5. Never questioning whether the monolith has become the wrong tool.

Some teams grow attached to the monolith and resist splitting even when the pain is genuine: independent deployment cadences, wildly different scaling needs, organizational boundaries that create merge conflicts.

Fix: Know the signals that genuinely indicate it is time to split: different teams stepping on each other in the same codebase, components with radically different resource profiles that cannot share a process efficiently, or regulatory/compliance boundaries that require genuine isolation. The monolith is the right default; departing from defaults requires a specific reason, not a general preference for what sounds modern.

Terms Used.
Monolith, a system packaged and deployed as a single executable unit: one process, one artifact. The word describes deployment topology, not code quality.
Deployable unit, the artifact that ships and runs as a self contained process: a JAR, a binary, a Docker image launched as one container, a Node process.
Deployment topology, how many separately running processes make up your system and how they relate to each other.
Internal structure, how code is organized inside a deployable: into layers, modules, packages, classes. Orthogonal to deployment topology.
In process call, a function call between two pieces of code running in the same process and memory space. Nanoseconds fast, cannot partially fail, requires no serialization.
Network call, communication between two processes over a network interface (HTTP, gRPC, a message queue). Milliseconds slow, can fail in many new ways, requires a wire format.
ACID transaction, a database operation (or group of operations) guaranteed to be Atomic (all or nothing), Consistent (leaves the database in a valid state), Isolated (concurrent transactions don't interfere), and Durable (committed data survives crashes).
Saga, a distributed coordination pattern that chains a sequence of local transactions across services, each with a compensating transaction to undo if a later step fails. The distributed alternative to a single ACID transaction.
Stateless application tier, an application server that holds no user specific state in memory between requests. All state lives in external storage (database, cache). Enables horizontal scaling with identical replicas.
Horizontal scaling, adding more identical instances of a process to handle more load, with a load balancer distributing requests across them.
Load balancer, a piece of infrastructure (hardware or software) that distributes incoming requests across multiple backend instances.
Sticky sessions, a load balancer configuration that always routes a given user to the same backend instance, required when the instance holds per user state in memory. Complicates scaling and failover.
Big ball of mud, a monolith (or any codebase) with no discernible internal structure: modules import each other freely, concerns are tangled, and changes ripple unpredictably.
Modular monolith, a monolith with enforced internal module boundaries, clear public interfaces between modules, and no circular dependencies. The deployment topology is monolithic; the internal structure is disciplined. Covered in L05.
Schema migration, a versioned change to the database structure (adding a column, renaming a table, backfilling data), typically run as part of a deployment.
Distributed tracing, infrastructure (Jaeger, Zipkin, OpenTelemetry) that correlates log events and spans across multiple services into a single request trace, compensating for the loss of a single unified log stream.

Going Deeper.

Before moving to the next rung, practice these:
Take any CRUD application you have written or worked on and draw its dependency graph: which modules import which. Does it look like a tree (healthy) or a web (tangled)?
Find a checkout or order creation flow in an open source project (Rails has many, Django has many). Trace whether it uses a database transaction. If it does, locate exactly which operations are wrapped in the transaction and think about what failure scenarios it prevents.
Read Martin Fowler's short post "MonolithFirst" (available on martinfowler.com). His argument, that you should build a monolith first and extract services only when you have learned where the boundaries are, is the practical application of everything in this lesson.
If you are working on a real project, run it and confirm whether it is truly stateless. Add a second instance locally (if feasible) and send two requests from the same session. Do both work? If not, find where the state lives.

Bridge to L04:

Everything in this lesson has treated the monolith as a black box from the outside. We have talked about what it looks like at the process boundary, one deployable, one database, stateless replicas, without saying much about how to structure the code inside that box so that it stays healthy as it grows.

That question is the subject of L04. Dependency Inversion, and the architectural styles built on it, namely Hexagonal (Ports and Adapters), Clean Architecture, and Onion Architecture, are the primary tools for keeping a monolith's internals from decaying into a ball of mud. They do this by establishing a rule about which direction dependencies are allowed to flow: high level business logic must not depend on low level infrastructure details. The database adapter, the HTTP handler, the email sender, these must depend on the domain, not the other way around.

Once you have that rule in place, your monolith's internal structure becomes something you can reason about, test in isolation, and change with confidence. The layer model from L02 told you to separate concerns horizontally. L04 will tell you to do something more precise: invert the dependency direction so that the center of your application, the part that encodes what your business actually does, is free of any dependency on how it is deployed, what database it uses, or what framework it runs on. That is what makes a monolith resilient enough to last.


Part 8. Hexagonal Clean Onion.

L04, Putting the Domain in the Center, Hexagonal, Clean, and Onion.
The inside should not know the outside exists: flip your dependencies so the domain owns its contracts, and every framework, database, and HTTP handler becomes a replaceable plug in.

Tier: Novice Lesson handle: Take the layered design from Rung 2 and invert the data access dependency: define a repository port owned by the domain, push the database into an adapter that implements it, and show that the domain no longer imports the ORM and can be tested in memory.

Intuition.

Picture a portable generator, the kind you bring camping. The generator produces electricity. It does not care whether you plug in a lamp, a phone charger, or a coffee maker. It exposes a standard socket (the port), and anything that fits the plug shape (the adapter) can draw from it. The generator's internals, the engine, the alternator, the fuel tank, have no knowledge of what is plugged in. If the lamp breaks you swap it out. If you want to move from propane to gasoline you replace the engine, but the sockets on the outside stay exactly the same.

Now flip the mental model inward. Your business logic is the generator, the thing that matters, the thing that produces value. HTTP handlers, SQL databases, message queues, email services, and third party APIs are the appliances. In a naive layered architecture you wire those appliances directly into the generator's guts. The generator's alternator has a USB cable hard soldered to a specific phone. It can never charge a different phone. You can never test the alternator without that specific phone present.

Hexagonal Architecture (also called Ports and Adapters), Clean Architecture, and Onion Architecture are three names for one central insight: the domain core should own the contract, not depend on it. The domain defines what shape a plug must have (the port). Infrastructure code is the plug (the adapter). If you want to swap Postgres for SQLite, or swap a real email service for a fake one in tests, you swap the adapter. The domain never changes.

This is the Dependency Inversion Principle in its most architectural expression. Instead of high level policy depending on low level detail, you flip it: both depend on an abstraction, and the abstraction is owned by the high level module, the domain.

What's Actually Happening.

The Problem With Naive Layering.

In Rung 2 you learned about the classic three layer stack: Presentation becomes Business Logic becomes Data Access. The layers create some order, but there is a hidden assumption baked in: each layer imports and depends on the layer below it. Business logic imports the ORM. The ORM knows about your database schema. If you want to run a unit test on a piece of business logic, the ORM tries to open a database connection. The test either needs a real database or a complex mock of the ORM. The dependency arrow runs downward, and the database is at the bottom of the arrow, meaning everything above it is implicitly coupled to it.

Here is what that coupling looks like in code:

To test get user display name you need a database. The domain has leaked its own identity down into the data layer.

Ports: The Domain's Vocabulary for the Outside World.

A port is an interface, a description of what the domain needs, expressed in the domain's own language. The domain does not say "I need a SQLAlchemy session." It says "I need something that can find a User by ID and save a User." That description is written in terms the domain already understands: the User entity from your domain model.

This file lives inside your domain package. It has no imports from SQLAlchemy, no imports from Django, no imports from anything external. It is pure Python (or pure Go, or pure TypeScript, whatever your language is). It describes a contract in the domain's own terms.

Adapters: The Outside World Speaking the Domain's Language.

An adapter is a concrete class that implements the port. It lives in an infrastructure layer and it is allowed to import external frameworks because that is literally its job.

Notice the direction of imports. The adapter imports UserRepository from the domain (the domain owns the contract). The domain never imports the adapter. The arrow has been flipped.

The Domain Core Is Now Free.

With the port defined, the business logic can be rewritten to depend only on the abstraction:

The use case does not know what repo is at runtime. It could be Postgres. It could be MySQL. It could be an in memory dictionary. The domain does not care, and, crucially, the domain does not import anything that would prevent you from running it in isolation.

Testing without any infrastructure is now trivial:

No database. No network. No configuration files. The test runs in milliseconds.

Driving vs. Driven Adapters.

Alistair Cockburn, who named the Hexagonal pattern in the early 2000s, made a useful distinction between the two sides of the hexagon.

Driving adapters (also called primary adapters) are the things that call into your application. An HTTP controller, a CLI handler, a message queue consumer, a gRPC server endpoint, these are all driving adapters. They translate an external signal (an HTTP request, a command line argument, a queue message) into a call to a use case or domain service. They initiate the conversation.

Driven adapters (also called secondary adapters) are the things your application calls out to. A Postgres repository, a Redis cache, an email sender, an S3 file store, a payment gateway client, these are all driven adapters. Your application initiates the call, and the adapter fulfills it.

Every driven adapter implements a port owned by the domain. Every driving adapter depends on a use case or application service owned by the domain (not the other way around, the domain has no idea what HTTP is).

The hexagon in the name is not meant to be taken literally, it just conveys the idea that there are multiple sides through which external things can interact with the core. You could draw it as a circle with any number of entry and exit points.

Import arrows point only toward the domain; the concrete adapter is handed in, never imported.

Three Names, One Idea.

You will encounter three architecture names that all express the same core insight with slightly different visual metaphors.

Hexagonal Architecture (Ports and Adapters), Alistair Cockburn, 2005. The domain is a hexagon. Ports are the faces of the hexagon. Adapters plug into the faces from outside. The key distinction is driving vs. driven sides.

Onion Architecture, Jeffrey Palermo, 2008. The domain is the center of a set of concentric rings. Moving outward: Domain Model becomes Domain Services becomes Application Services becomes Infrastructure/UI. Each ring can only depend on rings closer to the center. The domain model in the very center has no outward dependencies at all.

Clean Architecture, Robert C. Martin (Uncle Bob), 2012. The center is Entities (enterprise business rules). Surrounding it: Use Cases (application business rules). Then: Interface Adapters (controllers, presenters, gateways). Outermost: Frameworks and Drivers (DB, web, UI). The Dependency Rule states that source code dependencies can only point inward. Nothing in an inner ring knows anything about an outer ring.

All three say the same thing in different pictures: the domain is the center, dependencies point inward, and the inner rings know nothing about the outer rings. You can mix vocabulary from all three, most practitioners do.

The Dependency Rule.

The Dependency Rule is the single sentence that explains everything: source code dependencies must always point toward the center.

This is not about the direction data flows at runtime, data flows in both directions. It is about which module imports which. An HTTP controller may call a use case. At runtime, data flows from the HTTP layer inward to the use case. But in source code, the use case does not import the HTTP controller. The HTTP controller imports the use case interface. The arrow in source code points inward, even though the data flow goes both ways.

When people violate this rule, they usually do it in one of two ways. Either they import a framework class directly into a domain entity (the domain knows about Spring, or Django, or SQLAlchemy), or they import an infrastructure class directly into a use case (the use case knows about Postgres specifically, not just "a repository"). Both corruptions make the domain untestable without starting the whole stack.

The Role of Dependency Injection.

The domain defines the port (an interface). The infrastructure implements the adapter. But something has to hand the adapter to the use case at runtime. That something is a dependency injection container or, in simpler setups, a composition root, a single place at the edge of the system (usually the startup code) where you wire the concrete adapters to the abstract ports and pass them in.

The composition root is the one place that is allowed to know about everything, it is the wiring diagram. Everything else only knows about its immediate neighbors.

What Lives Where.

The Workflow (copy this).

This is the procedure for inverting a single dependency in an existing layered application. Run it once for data access; then apply it to every other external dependency.

1. Identify the coupling.
Find a use case or service class that directly imports an ORM model, a database session, an HTTP client, or any other infrastructure class. Write it down.

2. Describe what the domain actually needs.
Ignore the implementation entirely. Ask: "What operations does my domain need to perform, expressed in domain terms?" For a user repository this might be: find a user by ID, find all users with a given role, persist a user. Write those as method signatures using domain types only.

3. Define the port.
Create an abstract base class (Python), an interface (TypeScript/Java/Go), or whatever your language uses for contracts. Place it inside your domain package, not in an infrastructure package. The domain owns this file.

4. Rewrite the use case to depend on the port.
Change the import in your use case from the concrete ORM class to the abstract port. Inject the port as a constructor argument or function parameter rather than creating it inside the use case.

5. Create the concrete adapter.
In your infrastructure package, create a class that implements the port. This class may freely import the ORM, database drivers, or any external library. Map between infrastructure types (ORM rows) and domain types (domain entities) inside this class.

6. Move the mapping logic into the adapter.
If your use case was doing any ORM specific transformation (converting a UserModel row into a User entity), pull that into the adapter. The use case should never see a UserModel.

7. Create the in memory adapter.
Write a second implementation of the port using an in memory data structure (a dictionary, a list). This is your test double. It should take no constructor arguments beyond the initial data.

8. Update the composition root.
In your startup code (or DI container configuration), instantiate the concrete adapter and inject it wherever the use case is constructed. The use case itself never calls.

9. Write a unit test using the in memory adapter.
Confirm the use case behaves correctly with no database. The test should be fast (under 10 ms), require no environment setup, and cover the business rules, not the SQL.

10. Write an integration test using the real adapter.
Confirm the real adapter talks to the database correctly. This test may be slower and require a running database. Keep it separate from your unit tests (different test suite, different CI job if needed).

Produce the Artifact.

Take the three layer design you built in Rung 2, the one with Presentation, Business Logic, and Data Access layers, and perform the inversion on the data access dependency. Here is the checklist for your self check:

Step 1: Find the violation.
Open your business logic file. Find the import that pulls in an ORM model or database session. Note it: what class is imported, what method calls it makes.

Step 2: Write the port.
Create a file at (or the equivalent for your language and domain). Define an abstract interface with at least two methods: one for reading a user, one for persisting a user. Use only domain types (User, not UserModel). Do not import anything from SQLAlchemy, Django ORM, Mongoose, Prisma, or any other ORM.

Step 3: Invert the use case.
Modify the business logic class so it receives a UserRepository (the port) as a constructor argument. Remove the ORM import. The use case should now import only from.

Step 4: Build the Postgres adapter.
Create. Implement the port. Import the ORM here. Map ORM rows to domain entities and back. Verify that the file in has no import from.

Step 5: Build the in memory adapter.
Create. Implement the port using a plain dictionary. No database, no ORM.

Step 6: Run a domain only test.
Write one test. Import the use case and the in memory adapter only. Assert the business logic is correct. Run it: it should pass without any database connection string in your environment. Confirm the test time is under a second (ideally under 50 ms).

Step 7: Check the import graph.
Open your domain files. Search for any import that originates outside the domain package. There should be none. If you find one, that is the next dependency to invert.

When you can say "my domain package has zero imports from infrastructure, and I have a passing test that runs without a database," you have delivered the artifact.

Pitfalls.

1. Putting the port in the infrastructure package.
It is tempting to define the UserRepository interface inside alongside its implementations. This defeats the inversion, the domain would now have to import from infrastructure to get the interface it depends on, and the dependency arrow would still point outward.

Fix: The port lives in the domain. The adapter imports the port from the domain to implement it. Never the other way.

2. Leaking ORM types across the boundary.
You define a UserRepository port, but one of its methods returns a UserModel (the ORM row class) instead of a User (the domain entity). The use case is now implicitly coupled to the ORM even though the import is gone.

Fix: Every method signature on the port uses only types defined inside the domain. The adapter is responsible for all translation between ORM types and domain types. The domain never sees a UserModel.

3. Anemic domain objects.
You move the ORM out of the domain, but the domain entities become empty data bags, just fields with no methods and no invariants. All logic stays in the use case layer. This is sometimes called the Anemic Domain Model anti pattern. The entities carry data but enforce nothing.

Fix: Put business invariants on entities. If a User must always have a non empty email address, enforce that in the User constructor or in a factory method on User. The use case should orchestrate, not validate primitive data.

4. Over abstracting every single external call.
Some teams create ports for everything, a port for the random number generator, a port for the system clock, a port for logging. This is not wrong in principle (the system clock port is actually useful for deterministic testing), but it can become mechanical abstraction for its own sake.

Fix: Create a port when you have a real reason: you want to swap implementations, you want to test without the real thing, or the external thing has significant complexity you want to hide. Do not create ports for things that will never be swapped and that are trivial to call directly.

5. Fat adapters with business logic.
The Postgres adapter starts doing more than translating: it calculates derived fields, enforces business rules, or decides when to call one SQL query vs. another based on application level conditions.

Fix: Adapters translate and communicate. They do not decide. Any logic that says "if this condition, do X differently" belongs in the use case or the domain, not the adapter. Move it inward.

6. Confusing the in memory adapter with the domain.
You build an InMemoryUserRepository and start putting business logic into it, sorting, filtering, computing totals, so that it behaves exactly like the production SQL queries. Now the in memory adapter is doing application work.

Fix: The in memory adapter should be as dumb as possible, a thin wrapper around a dictionary or list. If the production adapter does server side filtering, your test should pass data to the use case in a form that exercises the domain logic, not rely on the adapter to filter it.

7. Skipping the composition root and using a service locator.
Instead of injecting dependencies at construction time, the use case calls some global or internally. This hides the dependency and makes the code harder to reason about and test.

Fix: Inject through the constructor or a function parameter. Make dependencies explicit. The composition root is the only place that calls the registry.

8. Not separating unit tests from integration tests.
You build the in memory adapter and write tests. You also write tests against the real database. But they run in the same suite, so every test run requires a database, and developers stop running tests locally.

Fix: Put integration tests in a separate directory (e.g., ) and mark them to be skipped unless an environment variable is set. Unit tests (using in memory adapters) should be runnable with a single command and no environment setup.

Terms Used.
Dependency Inversion Principle (DIP): One of the SOLID principles. High level modules should not depend on low level modules. Both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions.
Port: An interface or abstract type that the domain defines to describe what it needs from the outside world. The domain owns the port. It is expressed in domain vocabulary.
Adapter: A concrete class that implements a port. Lives in the infrastructure layer. Allowed to import external libraries. Responsible for translating between the domain's language and the outside world's language.
Driving adapter (primary adapter): An adapter that calls into the application. Examples: HTTP controller, CLI handler, gRPC endpoint, message queue consumer.
Driven adapter (secondary adapter): An adapter that the application calls out to. Examples: Postgres repository, email sender, S3 file store, payment API client.
Hexagonal Architecture (Ports and Adapters): Alistair Cockburn's name for this pattern. The domain is a hexagon; adapters plug into its faces. Emphasizes the distinction between driving and driven sides.
Clean Architecture: Robert C. Martin's name for a similar pattern. Four concentric circles: Entities, Use Cases, Interface Adapters, Frameworks and Drivers. The Dependency Rule states all source code dependencies must point inward.
Onion Architecture: Jeffrey Palermo's name. Same concentric idea: Domain Model at center, surrounded by Domain Services, Application Services, and Infrastructure. Each ring may only depend on inner rings.
Dependency Rule: The axiom of Clean Architecture, source code import arrows can only point toward the center. Inner rings do not know outer rings exist.
In memory adapter (fake/test double): A concrete implementation of a port that stores data in memory (a dictionary or list) instead of in a real database. Used in unit tests so tests run without infrastructure.
Composition root: The single place in an application (usually startup code) where concrete adapters are instantiated and injected into use cases. The only place that is allowed to know about every layer.
Dependency injection (DI): Passing dependencies into a class from the outside (via constructor, method parameter, or DI container) rather than having the class create them itself.
Anemic domain model: An anti pattern where domain entities are empty data bags with no methods or invariants. All logic ends up in service or use case classes, which then operate on the data like a procedural script.
Repository pattern: A design pattern where data access operations (find, save, delete) are encapsulated behind an interface that looks like an in memory collection. In Hexagonal terms, the repository interface is a port; the SQL implementation is a driven adapter.
Domain entity: An object in the domain model that has both data and identity. It enforces its own invariants (e.g., "email must be valid," "price must be positive"). Distinct from ORM model classes.
Use case (application service): A single piece of application level behavior, "place an order," "register a user," "send a weekly digest." It orchestrates domain entities and calls out to ports to do infrastructure work.
Interface Adapter layer: In Clean Architecture, the layer that translates between the format most convenient for use cases/entities and the format most convenient for external agents (HTTP, databases, UIs).

Going Deeper.

Practice before moving on:
Take a second dependency in your application, not the database, but something else: an email service, a file storage call, an external HTTP API. Apply the same five step inversion: define the port in the domain, build the real adapter in infrastructure, build an in memory fake for tests, inject via the composition root. Notice how the pattern repeats identically regardless of what the external thing is.
Draw the import graph for your domain package. Use a tool like pydeps (Python), madge (Node.js/TypeScript), or (Go), or just grep for import statements. Count the number of files in that import anything from outside. Your target is zero.
Write a test that exercises an entire use case flow, create a user, update their email, retrieve them, using only the in memory adapter. Time it. It should feel instant. Compare that to running the same flow against a real database. Notice how much of your test suite could be this fast.
Find a colleague's codebase (open source works too) and look at its test setup. Count how many tests require a running database. Then identify which of those tests are actually testing business logic rather than SQL queries. Those business logic tests are the candidates for conversion to unit tests using in memory adapters.

Recommended reading and watching:
Alistair Cockburn's original "Hexagonal Architecture" article (2005, available on his website alistair.cockburn.us), short, foundational, worth reading even if the vocabulary has evolved.
Robert C. Martin's Clean Architecture (book, 2017), verbose but thorough; chapters 17, 23 are the core architecture material.
Jeffrey Palermo's original Onion Architecture blog posts (2008), a useful complement to Cockburn because Palermo makes the concentric ring diagram explicit.
The "Screaming Architecture" concept from Martin, the idea that your folder structure should reveal your domain (e.g., an invoicing system's top level directories should be named invoices, customers, payments, not controllers, models, views). This is the natural extension of what you've learned here.

Bridging to Rung 5, The Modular Monolith:

You now know how to protect the domain from infrastructure. The domain core is isolated. Adapters are swappable. Tests are fast.

But notice something: in the system you just built, everything is still one deployable unit. There is one process, one build, one set of tables. And the business capabilities, users, orders, invoices, notifications, are probably all mixed together inside that one domain. The repository ports for User and Order are siblings in the same package. The use cases for "place an order" and "send a notification" can call each other freely.

That freedom is a trap. As the codebase grows, use cases start depending on each other in tangled ways. The "place an order" use case begins importing from the notifications module, which imports from the billing module, which imports back from the orders module. You have dependency inversion at the infrastructure boundary, but no boundary at all between your business capabilities.

Rung 5 introduces the Modular Monolith: still one deployable unit, but organized so that business capabilities are vertical slices with hard boundaries between them. Each module owns its own domain model, its own ports, its own adapters. Modules communicate only through defined interfaces, not by importing each other's internals. The monolith stays a monolith (simple to deploy, simple to run locally, simple to debug), but now it is structured so that any one module could, in principle, be extracted into a separate service later, because the boundary is already there. The lesson you just learned, define the contract, point dependencies inward, keep the domain clean, is exactly the skill that makes the modular monolith work.


Part 9. Modular Monolith.

L05, The Modular Monolith, Boundaries Without the Network.
One deployable, many kingdoms: A modular monolith gives you the clean internal separation of microservices without paying the distributed systems tax until you actually need it.

Tier: Intermediate Lesson handle: Carve a small system (orders, billing, notifications) into modules; for each, write its public interface and name one internal thing the other modules must never reach into directly.

Intuition.

Picture a large hospital. It has a cardiology wing, an oncology wing, a pharmacy, a radiology department, and an emergency room. Each wing has its own staff, its own procedures, its own filing cabinets. The cardiology team does not wander into radiology and rummage through patient films uninvited. They submit a request, "please send us films for patient 4471", and radiology hands back exactly what was asked for through an agreed channel.

But here is the thing: it is still one building. The electricity, the plumbing, the fire suppression system, all shared. There is no network call between cardiology and oncology. They walk down the hall and knock on the door. When the head of cardiology needs to talk to the pharmacy director, they pick up the internal phone, not a satellite link.

That is a modular monolith. One process, one deployment, one database connection pool (usually), but internally carved into wings, modules, that only talk to each other through deliberate, well defined doorways. Each wing owns its own filing cabinets and guards them jealously. No other department roots through them directly.

The contrast with a chaotic monolith is sharp. In a chaotic monolith the cardiology nurse can walk into radiology's back room, pull any film, scribble on it, and stuff it back without anyone knowing. The contrast with microservices is equally sharp. In a microservices system, cardiology and radiology are in entirely different buildings across town. Every request is a courier delivery: slow, potentially lost, and requiring both buildings to be open at the same time.

The modular monolith sits in the productive middle: strong internal discipline, low operational cost.

What's Actually Happening.

The Problem That Justifies It.

In L04 you learned how to separate your application from external concerns using ports and adapters, Hexagonal, Clean, and Onion architecture. Those patterns protect you from infrastructure churn: swap Postgres for MySQL without touching business logic; swap REST for gRPC without touching domain models.

But those patterns deal with the vertical cut, the cut between your application and the world outside it. They say very little about the horizontal cut, the cut between the Orders part of your code and the Billing part of your code.

Leave that horizontal cut undisciplined and you get what the industry calls a Big Ball of Mud: a codebase where any file can import any other file, where the function that processes an order also queries billing tables directly, where changing a discount rule breaks the notification emails in a way nobody predicted. The codebase becomes load bearing mud. Every change risks the whole structure.

The modular monolith applies strict discipline to the horizontal cut while keeping the vertical simplicity of a single deployable.

What a Module Actually Is.

A module is a cohesive cluster of code organized around a single bounded context, a slice of the business domain that has its own language, its own rules, and its own data. Bounded contexts are a concept from Domain Driven Design (there is a dedicated guide for that topic); here you just need the intuition: a "billing" bounded context owns everything that billing people care about, invoices, payment methods, charge attempts, refund policies. It does not own order line items or notification templates. Those belong to other contexts.

A module in code maps closely to a bounded context. It contains:
Domain models: The entities, value objects, and aggregates the module cares about.
Business logic: The services, use cases, and rules that operate on those models.
Infrastructure adapters: The repository implementations, message publishers, and so on that connect the module to the outside world, following the patterns from L04.
A public interface: The narrow, deliberate surface through which other modules may interact with this one.
Hidden internals: Everything else, unreachable from outside.

The public interface is the doorway. The hidden internals are the filing cabinets.

Public Interface vs Hidden Internals.

This distinction is the heart of the lesson, so let it breathe.

The public interface of a module is a small set of things deliberately exposed to the rest of the system. In most languages this is expressed through access modifiers, package/namespace visibility, or explicit re export lists. What goes in the public interface?
Commands: Operations that cause a state change. "Place this order." "Issue a refund." "Subscribe this user."
Queries: Operations that return data without side effects. "What is the current balance for customer X?" "Has invoice 99 been paid?"
Events raised: Domain events the module publishes when something meaningful happens. "OrderPlaced", "PaymentFailed", "SubscriptionRenewed."
DTOs or value types: The data shapes that cross the boundary, plain data containers with no business logic attached.

What does not go in the public interface?
Database table schemas. Nobody outside the module should write a SQL join against a billing table just because it is convenient.
Internal domain model classes. Other modules do not get to call directly.
Repository interfaces. Other modules do not get to query the billing module's repository. They ask the billing module a question; the billing module runs the query internally and returns an answer.
Internal helpers, validators, factories, mappers, all private.

The rule of thumb: if you can imagine extracting this module into its own service someday, would this thing need to cross the network? If yes, it belongs in the public interface. If it would stay entirely internal, hide it.

Enforcing the Boundaries Mechanically.

The discipline of a modular monolith is meaningless if it lives only in documentation and good intentions. Enforcement must be mechanical, the build system, the test suite, or the language itself must make it impossible (or at least immediately visible) to violate a boundary.

Different languages and ecosystems offer different tools:

Java uses package level visibility  plus tools like ArchUnit, which lets you write test assertions such as "no class in com.example.orders may depend on any class in com.example.billing that is not in the com.example.billing.api package." These tests run in CI and fail the build if anyone violates the rule. Alternatively, Java 9+ Platform Module System (JPMS) enforces visibility at the JVM level, modules explicitly exports packages, and anything not exported is simply invisible to other modules.

Go uses packages as the boundary unit. Unexported identifiers (lowercase names) are invisible outside their package. You structure your module directories so that only the public facing package is importable from outside.

TypeScript / Node.js lacks enforced access control at the language level, but tools like with custom boundary rules, NX with its lint rule, or simply a consistent barrel file pattern (index.ts re exports only the public surface) can enforce the convention in CI. The key insight is: without tooling, TypeScript boundaries are aspirational, not real.

Python uses leading underscore convention ( internal.py) and, more strictly, explicit all lists in init.py. The Python ecosystem is more reliant on convention than enforcement, which means CI checks or custom linters are important.

Regardless of language, the pattern is the same: draw a bright line at the module boundary, express it in the build system or test suite, and fail loudly when someone crosses it.

In Process Module Communication.

Because everything runs in one process, modules can communicate by calling each other's public interfaces directly, a regular function call or method invocation. No serialization, no network timeout, no retry policy, no circuit breaker. This is both the great advantage and the great discipline test of the modular monolith.

The three common communication patterns are:

Direct synchronous call through the public API. The Orders module calls and gets back a value. Simple, fast, type safe at compile time if your language supports it. The risk: if you are not disciplined, this drifts into direct coupling, Orders starts passing around Invoice objects that belong to Billing's internals. Prevent this by ensuring the public API returns only DTOs defined in or near the API layer, not internal domain entities.

Domain events published in process. The Orders module raises an OrderPlaced event. Billing and Notifications both listen for it independently and do their own work. The publisher knows nothing about the subscribers. This is the same pattern you will later see in event driven architecture (L07), but without the message broker, the event bus is just an in memory publish/subscribe mechanism. Many frameworks have first class support for this: Spring's ApplicationEventPublisher in Java, MediatR's notifications in.NET, a simple event emitter in Node. In process events give you loose coupling between modules without operational complexity. The tradeoff: you lose the durability that a real message broker provides, if the process crashes after OrderPlaced is published but before Billing processes it, the event is gone. For most early stage systems, this is an acceptable tradeoff; you will introduce a broker later if the need arises.

Shared kernel (use sparingly). Sometimes two modules share a small set of concepts, perhaps CustomerId or Money, that cannot reasonably be duplicated. A shared kernel is a tiny, carefully bounded library that both modules depend on. It contains only pure value types, no behavior, and it is owned jointly. The rule: the shared kernel must be kept tiny and stable. If it starts growing, something is wrong.

The Spectrum: Monolith becomes Modular Monolith becomes Services.

It helps to see these as points on a dial rather than three distinct categories.

At one extreme, the unstructured monolith (the Big Ball of Mud). Everything can touch everything. Fast to start, catastrophic at scale, both the scale of the codebase and the scale of the team. Changes ripple unpredictably. Deployments become terrifying.

One step in: the layered monolith. You have layers, controllers, services, repositories, but the layers cut horizontally across all features. The Orders service, the Billing service, and the Notifications service all live in the same layer directory, all sharing the same database session, often importing each other freely. Better than chaos, but still no feature level boundaries.

Further in: the modular monolith. Now you have feature level (vertical) slices enforced as hard boundaries. Each module is its own kingdom. Communication is through deliberate APIs. This is where you gain the benefits of separation without the distributed systems tax.

At the far extreme: services, either SOA or microservices, the subject of L06. Each module becomes a separate deployable process. Communication crosses a network. You gain independent deployability and fault isolation; you pay with latency, serialization cost, distributed transaction complexity, and operational burden.

The modular monolith is not a stepping stone you should feel embarrassed about. It is the modern default for teams that have not yet established a reason to split. Industry experience, from thoughtful practitioners like Sam Newman, the author of Building Microservices, and teams at companies like Shopify, Stack Overflow, and Basecamp, consistently shows that teams jump to microservices too early, before they understand their domain boundaries well enough. A modular monolith lets you learn your domain, refine your module boundaries, and then extract modules into services when there is a concrete, operational reason to do so (different scaling profiles, team autonomy, technology heterogeneity). Extracting a well bounded module into a service is straightforward. Extracting a tangled ball of mud is an archaeological dig.

The Database Question.

One of the most common, and most important, questions about the modular monolith is: what about the database?

In a microservices architecture, the standard prescription is database per service: each service owns its schema and no other service touches it directly. This prevents the worst form of coupling, the shared database anti pattern where any team can write a join against any other team's tables.

In a modular monolith, you have options on a spectrum:

One database, schema per module (recommended starting point). Each module owns a schema or a set of tables prefixed with the module name. The application level code enforces that the Billing module only queries billing prefixed tables, the Orders module only queries order prefixed tables, and so on. This is enforced by the repository pattern from L04, repositories are internal to each module, invisible to others. At the database level, foreign keys across schemas are discouraged; if you need a relationship, you store an identifier (like customerId) and make a module level call to resolve it. This approach keeps the database operationally simple, one connection pool, one migration tool, easy joins for analytics, while preserving logical separation. When the time comes to extract a module into its own service, you promote that schema to its own database. The work is mostly operational, not a code rewrite.

One database, no enforced schema separation (acceptable for small teams). You rely entirely on application level discipline. Riskier, but workable for small teams where everyone knows the rules. You should still use naming conventions and run ArchUnit style checks against your ORM query files.

Separate databases per module from day one. Purists argue for this. The operational cost is higher (multiple connection pools, no easy cross module joins, need to handle eventual consistency even in process), but you get the full isolation that makes future service extraction trivial. This is worth doing if you are confident the system will grow to microservices; it is over engineering if you are not.

The pragmatic default for most teams: one database, schema per module, enforced at the application layer, with a migration path to separate databases when extraction happens.

The Modular Monolith as the Default Before Microservices.

Let this sink in: the modular monolith is not a compromise. It is the correct architecture for the vast majority of backend systems at the stage where developers usually reach for microservices.

Microservices impose costs that are only worth paying when you have specific reasons: teams that need to deploy independently without coordinating, components with wildly different scaling profiles (your image processing is CPU bound while your API is I/O bound), components that need different technology stacks. Without those drivers, microservices add complexity, distributed tracing, service discovery, network timeouts, distributed transactions, container orchestration, that a modular monolith does not require.

The modular monolith's superpower is: it gives you the boundary discipline of microservices (clean APIs, hidden internals, enforced separation) while deferring the operational cost until you actually need it. And if you never need it, if your system stays at a size where one team can own it all, you never pay that cost.

The Workflow (copy this).

Use this procedure whenever you are starting a new backend system or refactoring an existing one toward modular structure.
Identify your bounded contexts. List the major business capabilities. For each, ask: "Does this have its own language, its own set of rules, its own data that it exclusively owns?" Common examples: Orders, Catalog, Billing, Inventory, Notifications, Identity, Shipping. At this step you are doing lightweight Domain Driven Design, you do not need to go deep, just enough to identify the major seams.
Draw the boundary map. Sketch (even on paper) which contexts you have and what information flows between them. Which events does Orders publish that Billing cares about? When Billing needs to know a customer's email, does it ask Identity, or does it store it itself? These questions reveal the communication contracts before you write any code.
Create a directory structure that reflects the modules. For example:

The folder contains only what other modules may use. Everything else is module internal.
Define each module's public interface explicitly. Write out, in code or in a design document, the commands, queries, and events each module exposes. Do this before you implement the internals. This is the "design the door before building the room" discipline.
Add boundary enforcement to your build / CI. Write lint rules, ArchUnit tests, or use your language's module system to mechanically prevent cross module imports of internal packages. Run these in CI so violations are caught immediately.
Implement the internals, hiding everything by default. The rule: internal by default, public only when explicitly promoted. If you are not sure whether something should be public, make it internal first and promote it when there is a real need.
Use in process events for loose coupling between modules. When a module does something that other modules might care about, publish a domain event. Let other modules subscribe. The publishing module stays ignorant of its subscribers.
Audit cross module dependencies regularly. Every few sprints, run your dependency analysis tool and look at the inter module import graph. If the graph is getting dense, if Billing has 12 imports from Orders internals, that is a smell worth investigating. Good modular design produces a sparse, intentional dependency graph.
Plan the extraction seam before you need it. For each module, maintain a note: "To extract this into its own service, I would need to: introduce an HTTP or gRPC client in place of the direct call; add a message broker for the in process events; promote this schema to its own database." Keeping this list current means extraction is a known project, not an improvised crisis.

Produce the Artifact.

Your lesson handle: Carve a small system (orders, billing, notifications) into modules; for each, write its public interface and name one internal thing the other modules must never reach into directly.

Walk through it now. Take the following toy system: a user places an order, billing is charged, and a confirmation email is sent. In a naive codebase, all three might be tangled in one service class. Here is how to carve it.

Step 1, Identify the modules.

Three obvious candidates map to three bounded contexts:
Orders: Owns the concept of an order, what was purchased, by whom, at what price, in what state (pending, confirmed, cancelled).
Billing: Owns the concept of payment, charges, invoices, refunds, payment methods, tax calculations.
Notifications: Owns the concept of outgoing communication, email templates, SMS configs, delivery tracking.

Step 2, Write each module's public interface.

Orders module, public interface

Commands (things you can ask Orders to do):

Queries (things you can ask Orders to know):

Events raised (things Orders announces to whoever is listening):

What OrderPlaced actually looks like on the in process event bus:

DTOs crossing the boundary:

Notice what is not on this list: the Order entity class itself, the OrderRepository interface, the internal OrderLineItem value object, the PricingCalculator service. Those are all internal. Billing and Notifications will never see them.

Billing module, public interface

Commands:

Queries:

Events raised:

DTOs:

Internal thing other modules must never reach into: The PaymentGatewayClient class and anything it touches, the raw gateway API credentials, retry logic, idempotency key generation, gateway specific error codes. Billing translates all of this into its own vocabulary (ChargeStatusDTO, failure reasons) before anything leaves the module. Orders must never query the payment gateway response directly, even indirectly through a Billing internal class.

Notifications module, public interface

Commands:

Queries:

Events raised:

DTOs:

Internal thing other modules must never reach into: The email template engine, the raw Handlebars (or Jinja, or whatever) template files and the rendering logic. The fact that a confirmation email uses a specific HTML layout with certain variables is entirely an internal concern of Notifications. Other modules pass in data (orderId, customerEmail); Notifications decides how to present it. Orders must never construct an email template or touch the template renderer.

Step 3, Wire the interactions.

Now describe how these three modules talk to each other:
A user request arrives at the Orders module. PlaceOrder is called.
Orders creates the order internally, confirms it is valid, persists it, and publishes OrderPlaced.
The in process event bus delivers OrderPlaced to two subscribers independently:
Billing hears OrderPlaced, calls its internal logic to initiate a charge, then publishes either PaymentSucceeded or PaymentFailed.
Notifications does nothing yet, it is waiting for a payment event.
When PaymentSucceeded is published, Notifications hears it, looks up the customer email (maybe by calling to get context, or by having received enough data in the event), and calls its own internal template renderer to send the confirmation email.
When PaymentFailed is published, Notifications sends the failure alert.

At no point does Orders call. At no point does Notifications call externally. Every cross module interaction goes through a public API or event.

Each module reacts only to events it subscribes to, no module calls another module's internals directly.

Step 4, Self check.

Ask yourself these questions for each module:
"If I completely rewrite the internals of this module, change the database schema, switch the ORM, restructure the domain model, do the other modules need to change?" If the answer is "only if the public interface changes," you have a good boundary.
"Could I replace this module's implementation with a stub during testing without touching the other modules?" If yes, the boundary is working.
"If I were to extract this module into its own service, what would the API surface look like?" It should look almost exactly like the public interface you already defined.

Pitfalls.

1. "I'll just make this one internal class public, it's a tiny exception."
Every violated boundary started as a tiny exception. The word "just" is the smell. One exception trains the team that boundaries are negotiable, and the next exception is easier to justify.
Fix: Treat boundary violations as bugs. Block them in CI with lint rules or ArchUnit tests. If a module genuinely needs something from another module, add it to the public interface deliberately and consciously, not as a backdoor.

2. Defining the public interface as a dump of all internal classes.
Some teams add an folder but put every class in it. The public interface is then as large as the module itself, and the boundary is meaningless.
Fix: Start with an empty public interface and add to it only when there is a concrete, justified need. Defaulting to internal forces you to think before exposing.

3. The anemic public interface, just the data, no behavior.
The public interface exposes all the DTOs but no commands or queries. Other modules end up fetching the data and doing logic on it themselves, effectively running the billing module's business logic in the orders module.
Fix: The public interface must include both behavioral operations (commands, queries) and data shapes. If another module is computing something that "feels like billing," that computation belongs inside Billing, exposed as a query.

4. Sharing domain entities across modules.
The Order entity gets passed to Billing. Billing starts calling and. Now Billing depends on Orders' internal domain model. When the Order entity changes, Billing breaks.
Fix: Module boundaries are crossed only with DTOs, plain data containers with no behavior and no identity tied to a module's domain model. Map at the boundary; pass only what the receiver needs.

5. Letting the shared database become the integration layer.
One module writes directly to another module's table because it is faster than going through the API.
Fix: Treat cross module database access as strictly as you treat cross module code access. Use schema level permissions if your database supports them, and run SQL analysis lint tools that can detect queries against another module's tables.

6. Using the modular monolith structure but skipping event driven internal communication.
Every module interaction is a synchronous direct call. This creates a dependency graph that is correct on paper but brittle in practice, the call chain is deep, errors propagate across modules, and testing requires wiring up every module together.
Fix: Prefer in process domain events for anything that crosses a module boundary and does not need an immediate return value. Synchronous calls are for queries; events are for reactions.

7. Never revisiting module boundaries as the domain evolves.
You carved modules at project start. Two years later the domain has shifted, what was one "orders" context is now two distinct contexts (B2B bulk orders and B2C retail orders), but the code still treats them as one module.
Fix: Treat module boundaries as living design decisions. Schedule a periodic review of the module map, every quarter or so, and be willing to split or merge modules as the domain clarifies.

8. Confusing the modular monolith with the end state.
Treating the modular monolith as permanent regardless of scaling signals.
Fix: Track the signals that indicate a module is ready to be extracted: the module is owned by a distinct team, it has a dramatically different scaling profile from the rest of the system, it needs a different deployment cadence. The modular monolith is the right home until those signals appear. When they do, the extraction is the right move.

Terms Used.
Modular monolith: A single deployable application internally divided into modules with enforced boundaries between them. Each module has a public interface and hidden internals; communication happens through those interfaces or via in process events.
Module: A cohesive cluster of code organized around a single bounded context. Contains its own domain models, business logic, infrastructure adapters, and a deliberate public interface.
Bounded context: A slice of a business domain with its own language, rules, and data ownership. Borrowed from Domain Driven Design. One module typically implements one bounded context.
Public interface (of a module): The narrow, deliberate surface through which other modules may interact, commands, queries, events, and DTOs. Everything not on this surface is internal.
Hidden internals: All code, data structures, and database schemas inside a module that are not part of its public interface. Other modules must not access these directly.
Enforced boundary: A boundary backed by the build system, language visibility rules, or automated tests, not just convention or documentation. Violations cause the build to fail.
ArchUnit: A Java library that lets you write architectural rules as unit tests, e.g., "package A may not depend on package B." Similar tools exist for other languages (Deptrac for PHP, Dependency Cruiser for JavaScript/TypeScript, py dep audit for Python).
In process event bus: A publish subscribe mechanism that lives inside the process. Publishers raise domain events; subscribers handle them. No external message broker involved. Provides loose coupling without network overhead; lacks durability.
DTO (Data Transfer Object): A plain data container, no business logic, no identity tied to a domain model, used to carry information across a boundary. The shape of data that crosses a module boundary should be a DTO, not a domain entity.
Shared kernel: A tiny library of pure value types shared between two modules. Kept deliberately small and stable. Growing the shared kernel is a warning sign.
Schema per module: A database organization where each module's tables are grouped under a named schema or a consistent naming prefix, with application level enforcement that a module only reads and writes its own tables.
Big Ball of Mud: An architectural anti pattern describing a codebase with no meaningful structure, any code can depend on any other code, boundaries exist only in comments (if at all). The natural trajectory of a codebase that starts without architectural discipline.
Domain event: A record of something meaningful that happened within a module's domain, "OrderPlaced", "PaymentFailed". Events are past tense, immutable facts. They are the primary mechanism of loose coupling between modules.
Command: A request to a module to perform an action that changes state. May succeed or fail. Returns either a result or nothing. Commands are part of a module's public interface.
Query: A request to a module to return information without changing state. Pure read; no side effects. Queries are part of a module's public interface.

Going Deeper.

Before you move to the next rung, practice these:
Take an existing codebase, your own or an open source project, and audit it for module structure. Draw the actual dependency graph (many IDEs and tools like Dependency Cruiser or ArchUnit reports can generate one). Count the cross feature imports. How many of them bypass what would be a clean boundary?
Write at least one boundary enforcement test. In whichever language you prefer, write a test that asserts "no class in module A depends on any non API class in module B" and make it fail by introducing a violation, then fix it.
Design the public interface for a module you know well before looking at how it is currently implemented. Compare your designed interface to what actually leaks out of the code. The gap between the two is your technical debt.
Read Martin Fowler's article "MonolithFirst" (martinfowler.com) and Sam Newman's chapter on migrating monoliths in Building Microservices. Both argue for exactly the approach this lesson teaches: get your domain boundaries right inside a monolith before attempting the network hop.
Study a real modular monolith in the wild. Shopify's Rails monolith, which uses Rails Engines as modules, is well documented in their engineering blog. The Ruby/Rails concepts are transferable, the boundary discipline is language agnostic.

The bridge to L06:

Everything you have built in this lesson, deliberate public interfaces, hidden internals, in process events, schema per module, is preparation for a specific future operation: the lift and shift of one module out of the process and into its own service.

When you do that, the public interface becomes an HTTP or gRPC contract. The in process event bus becomes a message broker, Kafka, RabbitMQ, or a cloud equivalent. The schema per module becomes a database per service. The DTO that crossed an in process function call boundary starts crossing the wire as JSON or Protobuf.

If your boundaries are clean, this is engineering work, maybe a few weeks per module. If your boundaries are muddy, this is archaeology, and it can take months of untangling before you can even start the extraction.

L06 takes you into that world: Service Oriented Architecture and Microservices. You will see what happens when modules become processes, the capabilities you gain, the new failure modes you must manage, and the concrete signals that tell you the modular monolith is no longer enough. The vocabulary you built here, public interface, bounded context, domain event, carries over directly. You are not starting over; you are turning up the dial.


Part 10. Soa And Microservices.

L06, Crossing the Network, SOA and Microservices.
The network is not free: Every service boundary you draw is a distributed systems problem you just volunteered to solve.

Tier: Intermediate Lesson handle: Take one module from your modular monolith and write a one page extraction proposal: the service boundary, the data it owns, its API contract, and the three new failure modes you just bought by moving it across the network.

Intuition.

Picture a restaurant kitchen. A single chef handles everything, prep, sauté, plating, dessert. Orders come in, food goes out. The chef is the monolith. She knows where everything is. Handing a dish from the prep station to the sauté station costs nothing: it's a turn and a pivot.

Now the restaurant gets busy enough to hire specialists. A prep cook handles cold work. A sauté cook handles the fire. A pastry chef handles desserts. Each specialist is faster at their own job than the generalist chef was, and you can hire more sauté cooks on a Friday night without touching the pastry station. This is the microservices vision: independent specialists, each excellent at one thing, each scalable on its own.

But now there is coordination overhead. The prep cook has to call out to the sauté cook: "Salmon for table seven is ready." What if the sauté cook is in the weeds and doesn't hear? What if the pass is backed up? What if the salmon sits in the window and gets cold before it moves? These are network problems dressed in kitchen clothes. The dish has to cross a boundary, a "network call", and that boundary can fail in ways that a single chef never experienced.

Service oriented architecture (SOA) and microservices are both answers to the same question: "When my system is too big or too busy for one process, how do I split it into pieces that cooperate?" They answer that question at different granularities and with different tooling philosophies, but they share the same founding insight and the same founding tax.

The insight: independent deployment is extremely valuable. The tax: you now own distributed systems.

Understanding both, in depth, is what this rung is about.

What's Actually Happening.

The Root Problem: Why We Leave the Monolith.

Before understanding SOA and microservices, you have to be honest about what they cost, because the temptation is to reach for them too early, seduced by the architecture diagrams and the job postings.

You left the monolith because one or more of these pressures became real:

Deployment coupling. Your team releases on a two week cycle because merging, testing, and deploying everything together takes that long. One broken feature in the payment module blocks a hotfix in the user profile module. You want the payment team and the profile team to ship independently.

Scale mismatch. Your image processing pipeline needs twenty CPU cores at peak load, but your user authentication code needs almost nothing. Scaling the whole monolith to serve the image pipeline wastes money on auth resources you didn't need to scale.

Team autonomy. You have five teams, each responsible for a different business domain. When all five teams commit to the same codebase, every Friday afternoon is a merge conflict fire drill. Conway's Law says your system architecture will mirror your communication structure, lean into it by giving each team its own deployable unit.

Technology fit. Your real time recommendation engine wants Python and NumPy. Your transaction processing wants Go's concurrency model. Your legacy reporting module is written in C and will never be rewritten. A monolith forces one language and runtime. Services let each component pick the best tool.

If none of these pressures are real for you yet, if your team is small, your traffic is modest, your release cycle is already smooth, you have no business crossing the network yet. The modular monolith you built in L05 is the right answer. Come back to this rung when the pressure arrives.

Service Oriented Architecture: The Enterprise Ancestor.

SOA emerged in the early 2000s, primarily in large enterprise contexts, banks, insurers, telecoms, where organizations had dozens of existing systems (mainframes, package software, custom apps) that needed to interoperate. The core idea was sound: define services with published contracts, and let systems communicate through those contracts rather than through proprietary integrations.

SOA introduced vocabulary that still matters:

Service contract. A formal description of what a service does, what it accepts, and what it returns. In the early SOA world, this was often a WSDL (Web Services Description Language) document describing SOAP (Simple Object Access Protocol) endpoints. The contract was the source of truth, not the implementation.

Loose coupling. Services depend on each other's contracts, not their internals. If I change how my payment service calculates fees internally, any service that calls it through the contract should be unaffected.

Service registry. A directory where services advertised themselves and consumers could discover them. Think of it as a phonebook for your system.

The enterprise SOA era produced useful ideas and also produced something that became a cautionary tale: the Enterprise Service Bus, or ESB.

The Enterprise Service Bus: Smart Pipes, Dumb Endpoints.

An ESB is a middleware platform that sits between services and handles routing, transformation, orchestration, protocol translation, and error handling. In theory it sounds elegant: centralize the complexity of integration. In practice, the ESB became the god object of infrastructure.

Teams would stuff business logic into the ESB because it was "just routing." The ESB would transform message format A into format B, which means it now knows about the internal data models of both services. It would orchestrate multi step workflows, which means it now encodes the business rules of a process that spans three teams. The ESB became a single point of failure, a bottleneck, and a place where changes required coordination from a central infrastructure team rather than the domain teams themselves.

This is what practitioners mean by smart pipes, dumb endpoints, the SOA anti pattern. All the intelligence is in the middleware (the pipes), and the services themselves (the endpoints) are just execution engines.

Martin Fowler and James Lewis, in their landmark 2014 article defining microservices, flipped this: dumb pipes, smart endpoints. The network should be dumb, just carry bytes from A to B. HTTP, message queues, gRPC: these are postal services, not brains. The intelligence belongs inside the services. Each service owns its logic, its rules, its decisions.

This philosophical shift is the clearest line between classical SOA and microservices.

Microservices: Fine Grained, Independently Deployable.

A microservice is a small, independently deployable service that:
Encapsulates a single bounded context (a term borrowed from Domain Driven Design)
Owns its own data store and exposes that data only through its API
Can be deployed, scaled, and restarted without coordination with other services
Communicates with the outside world through well defined interfaces (REST, gRPC, message queues)
Is small enough that a small team can fully understand and own it

The "micro" in microservices is about focus and cohesion, not about lines of code. A microservice might be three hundred lines or thirty thousand. The test is not size, the test is whether it has a single coherent responsibility and whether it can be deployed independently.

Data Ownership Per Service: The Hardest Rule.

The rule that separates real microservices from "distributed monoliths" is data ownership. Each service owns its data and never lets other services touch it directly.

In a modular monolith, you might have two modules sharing a database, each accessing the other's tables through an agreed upon set of queries. That's tolerable in a monolith because the coupling is contained within one process. The moment you split those modules into separate services, shared database access becomes catastrophic coupling. If the Orders service and the Inventory service both write to the same database, you have not gained independent deployability, you've gained the distributed systems tax without the deployment independence benefit.

Each service gets its own database (or its own schema, at minimum). If the Orders service needs to know a product's name, it either calls the Products service API to ask, or it maintains a local read model of product data that it syncs via events. It does not reach into the Products database.

This creates a new class of problem: distributed queries. In a monolith, joining orders with products is a single SQL query. In a service oriented world, you need to either make two network calls and join in your application layer, or you need to pre denormalize data by consuming events from other services. Neither is as simple as a JOIN. Both require decisions about consistency, staleness, and failure handling.

This is not a reason to avoid data ownership per service. It is a reason to understand it clearly before you commit.

The Granularity Spectrum.

Not all services are the same size. There is a spectrum:

Coarse grained services (SOA era) might encompass an entire business domain. A "Customer Service" might handle registration, authentication, profile management, preferences, and communication history. It has fifty endpoints and a team of fifteen. It is independently deployable, but it is still a fairly large unit.

Fine grained microservices decompose further. Authentication is one service. Profile management is another. Preferences is another. Each has a handful of endpoints and a team of two to four.

Nano services (an anti pattern) go too far. A service that handles only "validating an email address format" is now so small that the network overhead, the deployment pipeline, the monitoring setup, and the on call rotation cost more than the isolation gained. The integration tax dwarfs the service's value.

Finding the right granularity is more art than formula, but a few heuristics help:
Team ownership. A service should fit inside a team's cognitive load. If understanding the service requires understanding four other services first, it might be too small. If one service requires three different teams to coordinate every release, it might be too big.
Bounded context. Let domain concepts drive the cut. Where the domain language changes, where "account" means something different to billing than it does to authentication, is often where a service boundary belongs.
Change rate. Parts of the system that change frequently and independently from other parts are good candidates for their own service.
Failure isolation value. If one part failing should not bring down the rest, that part is a candidate for extraction.

The Operational Tax: What You Owe When You Cross the Network.

This is the section that the conference talks often skip over because it is less exciting than the deployment independence story. But you need to hear it plainly: microservices are hard to operate, and the tax is real.

When you split your modular monolith into ten services, you have bought:

Service discovery. How does Service A find Service B? In a monolith, it is a function call. In a distributed system, you need DNS, a service registry, a load balancer, or some combination. If Service B moves, scales up, or restarts, Service A must still find it.

Distributed tracing. When a user request touches eight services before returning a response, and something goes wrong, how do you figure out where? A stack trace from one service tells you nothing about what happened in the others. You need trace IDs that propagate across network calls, and you need tooling (Jaeger, Zipkin, Datadog APM) to visualize the distributed trace.

Health monitoring times ten. Each service needs its own health checks, dashboards, alert thresholds, and runbooks. Your on call rotation now fields incidents that span multiple services. Debugging a latency issue in Service A might require reading logs from Services B, C, D, and E simultaneously.

Deployment pipeline multiplication. Each service needs its own CI/CD pipeline: build, test, containerize, deploy, smoke test. Managing ten independent pipelines is a real engineering job.

Network failure handling. In a monolith, function calls do not time out, do not return 503, do not drop packets. Across the network, all of these happen. Every service to service call must handle timeouts, retries (with backoff and jitter), circuit breakers, and graceful degradation. This code is not glamorous and it is easy to get wrong.

Distributed transactions. When an operation must atomically update state in two services, you cannot use a database transaction. You need sagas, two phase commit, or eventual consistency patterns. These are significantly harder to implement correctly than a BEGIN/COMMIT block.

Configuration management. Each service has its own configuration, database connection strings, feature flags, upstream service URLs, secret keys. At ten services you need a configuration management story (environment variables, Kubernetes ConfigMaps, a secrets manager) or you will drown in config drift.

None of these costs are insurmountable. Large companies run systems with hundreds of services successfully. But they do it with dedicated platform engineering teams, mature observability tooling, and years of accumulated operational experience. If you are a five person startup, you are paying this tax out of engineering time that you cannot afford to spend.

Signals That Justify Extraction.

Given the tax, when does extraction actually make sense? Look for these specific signals:

Independent scaling requirement. One part of your system genuinely needs to scale to a different degree than everything else, and the cost of scaling the whole monolith is measurable and significant. "We could save forty percent on our compute bill by scaling the image processor independently" is a real signal. "We might need to scale this someday" is not.

Independent deployment requirement. One team is blocked from shipping because another team's changes are always in flight. The deployment coupling is causing actual, measurable delay to business outcomes. Not "it would be nice to deploy independently", "we lost two sprints last quarter to deployment conflicts."

Fault isolation requirement. Your reporting module crashing should not take down your checkout flow. If a single process failure is genuinely causing unacceptable blast radius, extraction for fault isolation is justified.

Technology requirement. You genuinely need a different runtime or language for this component, and the operational cost of running two runtimes is lower than the cost of not having that capability.

Team ownership clarity. You have two distinct teams with distinct roadmaps, and their shared codebase is causing constant coordination friction. Extraction gives each team a clear domain and a clear API surface.

If you cannot point to specific, current pain in one of these categories, the modular monolith is still the right answer. Do not extract services in anticipation of scale you do not have.

The Migration Path: Modular Monolith to Microservices.

The modular monolith you built in L05 is not a stepping stone you discard, it is the ideal staging point for future extraction. Here is how responsible extraction looks:

Step 1: Harden the module boundary. Before extracting a module into a service, ensure its boundary is clean: no other module reaches into its internal data, all interactions go through its public interface, and its tests exercise it through that interface only. If the boundary is messy, clean it up in the monolith first, this is much cheaper than discovering the messiness after you have a service boundary with network calls in the way.

Step 2: Identify the data it owns. List every database table, cache key, and file storage path that this module reads and writes. This becomes the service's private data store. Any tables that are shared with other modules must be resolved, either the table stays with one service and the other gets a read model, or you split the table and accept some denormalization.

Step 3: Define the API contract. Write down the endpoints or message schemas this service will expose. Be conservative: expose less than you think you need, because it is easier to add API surface than to remove it once consumers depend on it. Semantic versioning matters here.

Step 4: Build the service alongside the monolith. Use the Strangler Fig pattern: stand up the new service, route a subset of traffic to it, and keep the monolith running the same code path. When you are confident in the service, cut the monolith code path and remove it. Never do a big bang cutover.

Step 5: Implement the failure handling before you go live. Every call from remaining monolith code (or other services) to your new service needs timeouts, retry logic, and a fallback. Do not ship without these. "We'll add the circuit breaker later" becomes "we had an outage because the new service was slow and the monolith piled up threads waiting for it."

Step 6: Validate operational readiness. Can you deploy the service independently without coordination? Do you have logs, metrics, and traces flowing? Do you have a runbook for the most likely failure modes? Can your on call engineer roll back the service in under five minutes?

The Workflow (copy this).

Use this procedure whenever you are evaluating whether to extract a module into a service.
Name the pain. Write one sentence describing the specific, current problem that extraction would solve. If you cannot write this sentence with specifics, stop, you are not ready to extract.
Map the module boundary. List every public method or interface in the module. These become candidate API endpoints. List every database table or external resource the module touches. These become candidate owned data.
Identify shared data. Cross reference the module's data against all other modules. Anywhere another module reads or writes the same data is a coupling point. Resolve each one: either it stays with one service and the other reads through the API, or you accept data duplication with event driven sync.
Draft the API contract. For each candidate endpoint, write the request shape (fields, types, required vs. optional) and the response shape. If you are using REST, name the resources and HTTP verbs. If you are using gRPC, sketch the protobuf messages. If you are using a message queue, define the event schema. Be specific, this is your compatibility guarantee.
Enumerate the new failure modes. For every call site that will now cross the network, ask: what happens if this call times out? What if it returns 500? What if the service is down for ten minutes? Write down the answer for each. This list is your failure mode catalog, which feeds directly into the lesson artifact.
Estimate the operational tax. How many pipelines does this add? How many dashboards? How many runbooks? Does your team have the infrastructure to support another service today, or does infrastructure need to come first?
Make the go/no go call. If the pain in step 1 outweighs the tax in step 6, proceed. If not, document your analysis and revisit in six months.
Execute via Strangler Fig. Never big bang migrate. Build alongside, route gradually, validate at each step, retire the monolith code path last.

Produce the Artifact.

Your lesson handle is a one page extraction proposal for one module from your modular monolith. Here is how to produce it.

Choose the module. Pick something non trivial, not a utility library, but a real domain module. Good candidates: a notification module, a billing module, a user authentication module, an image processing pipeline.

Write four sections, one each for:

1. The Service Boundary
Name the service (use the domain language, not technical names, "NotificationService" not "EmailSender"). Describe in one paragraph what responsibility it owns and what it explicitly does not own. State which team would own it.

Example: The Notification Service owns the responsibility of delivering messages to users via email, SMS, and push. It does not decide when to notify, that is the responsibility of the calling domain (Orders, Auth, etc.). It does not own user contact preferences, those belong to the User Profile Service.

2. The Data It Owns
List every data entity this service would own exclusively. If you are migrating from a shared database, identify which tables move into this service's schema and which do not. Name any data that other services currently share with this module and explain how you will resolve the sharing (API call, read model via events, or explicit denormalization).

Example: Owns: notifications table (id, user id, channel, body, sent at, status). Does NOT own: users.email, users.phone, the service will call UserProfileService.getContactInfo(userId) at send time. Notification templates are owned by this service as a markdown store, not a database table.

3. The API Contract
Describe the external interface. Two or three key endpoints or events is enough for a one page proposal. Include the method, resource path (for REST) or message name (for queues), the request fields, and the success response. Note any versioning strategy.

Example:

4. The Three New Failure Modes
This is the most important section. Every network call you added to the system is a new failure domain. Identify the three most consequential failure modes introduced by this extraction.

For each failure mode, state: what fails, what the user visible impact is, and what your mitigation is.

Example:
Failure mode 1: NotificationService is down when Orders calls it to confirm a purchase email. Impact: order confirmation email is silently dropped. Mitigation: Orders publishes an event to a durable queue; NotificationService consumes from the queue when healthy. No synchronous call.
Failure mode 2: NotificationService's call to UserProfileService.getContactInfo times out. Impact: notification fails with no contact details. Mitigation: circuit breaker with 2 second timeout; on failure, log and move notification to a retry queue with exponential backoff.
Failure mode 3: Notification delivery vendor (SendGrid, Twilio) returns 429 rate limited. Impact: notification dropped or delayed. Mitigation: vendor responses are wrapped in a retry layer with vendor specific backoff; delivery status is tracked in the notifications table so failures are retryable.

When you can write these four sections with specificity, not "we'll figure out the failure modes later" but actual named failure modes with actual mitigations, you understand what you are buying. That is the point of the exercise.

Pitfalls.

1. Extracting before the module boundary is clean.
You start with a module that other parts of the monolith call in seventeen places, some of them reading its internal tables directly. You wrap it in a service container and now you have seventeen cross service data dependencies. The service is a distributed monolith in disguise, not a real service boundary.

Fix: Before extracting, spend a sprint hardening the boundary in the monolith. All access must go through the module's public interface. All internal data must be unreachable from outside. Extract only after the boundary is already clean.

2. Sharing the database.
Two services, one Postgres instance, tables interleaved. This is the most common "microservices" anti pattern. It preserves deployment independence on paper while eliminating it in practice, if both services write to the same schema, a migration required by one service blocks the other.

Fix: Each service gets its own schema (or, at scale, its own database instance). Enforce this at the infrastructure level, not just by convention.

3. Synchronous chains.
Service A calls Service B synchronously, which calls Service C synchronously, which calls Service D. The response time of A is now the sum of B, C, and D. The failure rate of A is now 1 (1 failure rate B) (1 failure rate C) (1 failure rate D). With three dependencies each at 99.9% availability, A is at best 99.7% available.

Fix: Use asynchronous communication (message queues, events) wherever strict real time consistency is not required. Reserve synchronous calls for truly synchronous semantics, queries where the answer must be current.

A synchronous chain multiplies availability: three 99.9% dependencies leave A at roughly 99.7%.

4. No timeouts, no circuit breakers.
Service A calls Service B with no timeout configured. Service B gets slow (a slow query, a GC pause, a network hiccup). Service A threads pile up waiting. Service A's connection pool exhausts. Service A starts returning 503 to all its callers. A slowdown in B has become a failure in A.

Fix: Every outbound network call has a configured timeout (measured in milliseconds, not seconds for synchronous paths). Circuit breakers prevent cascading: after N failures, the breaker opens and calls fail fast for a configured interval, allowing the downstream to recover.

5. Services too small (nano services).
You extract a service for every database table, every function, every tiny capability. Deploying a change requires coordinating twenty services. Debugging a request requires reading logs from fourteen of them. The operational tax has swallowed the team alive.

Fix: Let business domains drive granularity. If two things always change together, always deploy together, and always fail together, they belong in the same service. Cohesion beats granularity.

6. Distributed monolith via chatty synchronous APIs.
Your "microservices" make dozens of synchronous calls to each other during every user request. The services are independently deployable but cognitively and operationally coupled. A change to Service B's API ripples through eight consumers simultaneously.

Fix: Minimize inter service calls. Prefer events for cross domain state changes. Consider whether two services that are constantly calling each other actually belong in the same service.

7. Skipping the Strangler Fig.
You decide the modular monolith needs to become ten services. You spend three months building all ten services in parallel. You cut over in a weekend. Three of them have subtle bugs. Two have data migration issues. One is missing in the failure handling. You spend the next month firefighting.

Fix: Extract one service at a time. Route traffic gradually. Validate thoroughly. The Strangler Fig pattern is not optional caution, it is the responsible path.

Terms Used.
SOA (Service Oriented Architecture): An architectural style where software components expose functionality through defined service contracts and communicate through those contracts, promoting reuse and interoperability across an organization.
Service contract: A formal description of a service's capabilities, inputs, and outputs. The contract is the stable interface that consumers depend on, independent of the service's internal implementation.
ESB (Enterprise Service Bus): A middleware platform that mediates communication between services, handling routing, transformation, protocol translation, and orchestration. Associated with the SOA era; criticized for accumulating business logic and becoming a bottleneck.
Smart pipes, dumb endpoints: The SOA anti pattern where intelligence (routing logic, transformation logic, orchestration logic) lives in the middleware rather than in the services themselves.
Dumb pipes, smart endpoints: The microservices philosophy that the network should just carry bytes, and all business logic should live inside the services (the endpoints).
Microservice: A small, independently deployable service that encapsulates a single bounded context, owns its own data, and communicates through well defined interfaces.
Bounded context: A term from Domain Driven Design. A boundary within which a particular domain model is consistent and authoritative. Where a concept like "account" means something different in two parts of the system, you likely have two different bounded contexts.
Data ownership: The principle that each service exclusively controls its own data store and exposes data only through its API. No other service reads or writes the service's data directly.
Distributed monolith: The worst of both worlds, a system deployed as multiple services but so tightly coupled (through shared databases, synchronous chains, or shared internal knowledge) that it cannot be operated or evolved independently.
Strangler Fig pattern: A migration technique where a new service is built alongside the existing system, traffic is gradually routed to the new service, and the old code path is retired only after the new one is validated. Named after the fig tree that grows around an existing tree, eventually replacing it.
Circuit breaker: A failure handling pattern that tracks the failure rate of calls to a dependency; when failures exceed a threshold the breaker "opens," causing subsequent calls to fail fast without hitting the dependency, allowing it time to recover.
Operational tax: The collective overhead introduced by distributing a system, service discovery, distributed tracing, per service CI/CD pipelines, health monitoring, distributed transaction handling, and configuration management.
Saga pattern: A pattern for managing distributed transactions without two phase commit; a saga is a sequence of local transactions where each step publishes an event or message to trigger the next, and compensating transactions are used to undo completed steps if a later step fails.
Read model: A local copy of data from another service's domain, maintained by consuming events from that service. Allows a service to query data without synchronously calling another service, at the cost of eventual consistency.
Granularity spectrum: The range of possible service sizes from coarse grained (encompassing whole business domains) to fine grained (single cohesive capabilities) to nano services (too small services where the operational overhead exceeds the isolation benefit).

Going Deeper.

Before the next rung, practice these:
Take your modular monolith from L05 and do the extraction proposal exercise for two different modules. Compare the proposals, one will likely be a better candidate than the other. Understand why.
Implement a simple circuit breaker by hand. It is a state machine with three states: Closed (calls pass through), Open (calls fail fast), and Half Open (one trial call passes through to test recovery). Writing it from scratch teaches you what libraries like Resilience4j, Polly, or Hystrix are actually doing.
Read Martin Fowler's "Microservices" article (2014) and his "Microservice Trade offs" follow up. Fowler is careful about when to recommend microservices, and his caution is instructive. Then read his "Strangler Fig Application" pattern.
Study one real postmortem from a company that migrated to microservices. Segment's "Goodbye Microservices" article (returning to a monolith) is essential reading, not because microservices are wrong, but because it shows what happens when the operational tax is underestimated.
If you have access to a Kubernetes cluster, deploy two services and implement proper health checks, structured logging with a shared trace ID, and a simple circuit breaker. Do not skip this, reading about operational concerns is not the same as feeling them.

Bridging to L07, Event Driven Architecture:

The biggest unsolved problem in what you just built is communication. Synchronous HTTP calls between services work, but they couple availability, if the downstream is slow or down, the upstream suffers immediately. The failure modes you catalogued in your extraction proposal are mostly failures of synchronous coupling.

The natural evolution is to reduce synchronous coupling wherever possible by making services communicate through events rather than direct calls. Instead of "call NotificationService when an order is placed," you emit an order.placed event, and NotificationService consumes it asynchronously. Services become producers and consumers of events, decoupled in time and in availability.

This is Event Driven Architecture: a system where services react to things that have already happened rather than calling each other to make things happen. It solves many of the synchronous coupling problems but introduces a new class of complexity around ordering, idempotency, and eventual consistency. That is precisely where L07 begins.


Part 11. Event Driven And Pipelines.

L07, Reacting Instead of Calling, Event Driven Architecture and Pipes and Filters.
Stop asking. Start listening. Event driven systems announce what happened and let every interested party react in their own time, turning a fragile chain of direct calls into a resilient web of independent responders.

Tier: Advanced Lesson handle: Redesign a synchronous "place order becomes charge becomes email becomes ship" call chain as an event driven flow; label each step as a command or an event, choose choreography or orchestration, and identify where eventual consistency now becomes visible to the user.

Intuition.

Imagine a city newsroom in the era of print. A breaking story arrives. The editor does not personally walk to the crime desk, then the photography desk, then the layout desk, then the press room, handing each one their instructions and waiting for a thumbs up before moving to the next. That would be absurdly slow, and one bad conversation would stall the whole paper.

Instead, the editor pins the story to a shared bulletin board, the wire service, and goes back to work. The crime desk reads it and starts calling sources. The photography desk reads it and dispatches a shooter. Layout reads it and clears column space. The press room checks the board when it's time to run. Each desk acts on the same announcement, in its own time, without coordinating with the others. If the photography desk runs late, the press room doesn't freeze; it works on other stories until the photos arrive.

That bulletin board is a message broker. The announcement is an event. The desks are consumers. The editor never needed to know who was listening.

This is the core idea of event driven architecture (EDA): a producer announces what happened, and any number of subscribers react independently. No direct coupling. No waiting in line. The bulletin board absorbs the timing mismatch between producer and consumer, a property called temporal decoupling.

Contrast this with the synchronous newsroom where the editor makes phone calls: she must know exactly which desk to call, what to ask, and she blocks until she gets an answer. That is a command, a direct instruction to a specific receiver that expects a result. Commands are fine for tight, synchronous interactions. Events are better when you want multiple, independent reactions, when you want the producer to be ignorant of its consumers, or when the consumers might not even exist yet.

Knowing when to use each is the craft of rung 7.

What's Actually Happening.

Events vs. Commands: Not Just Naming.

The distinction is more than vocabulary. A command says do this and implies intent toward a specific receiver. is a command. The sender cares who receives it and expects a success/failure response. Commands create tight coupling, the sender must know the receiver exists and what interface it exposes.

An event says this happened and implies nothing about who cares. is an event. The sender has no idea whether one subscriber or fifty will act on it. Events model facts about the world; they are immutable records of something that occurred. A fact cannot be "cancelled", you can only publish a compensating fact later (OrderCancelled).

This distinction matters deeply for system design. Commands map well to request/response APIs. Events map well to publish/subscribe systems. Mixing them carelessly, naming something an event but treating it like a command, or vice versa, produces the worst of both worlds.

Publish/Subscribe and Message Brokers.

The machinery that makes events flow is a message broker (also called a message queue or event bus, depending on the semantics). Producers publish messages to the broker. Consumers subscribe to receive messages. The broker handles routing, buffering, and delivery.

Brokers come in two broad shapes:

Queue based brokers (RabbitMQ, Amazon SQS) deliver each message to exactly one consumer. This is work queue semantics: if five worker processes subscribe, each message goes to one of them. Great for distributing load across identical workers. Less useful when multiple different services all need to see the same event.

Log based brokers (Apache Kafka, Amazon Kinesis, Redpanda) store messages in an ordered, append only log. Each consumer (or consumer group) maintains its own read pointer, called an offset, and reads the log at its own pace. A message is not deleted after one consumer reads it; it stays in the log for a configurable retention period. Every consumer group can independently replay from any offset. This makes log based brokers ideal for events that multiple distinct services all need to process, and it enables powerful patterns like replaying history.

The tradeoff: queues are simpler and often cheaper for simple work distribution. Logs are more complex to operate but more powerful, they support multiple independent consumers, replay, and stream processing.

Choreography vs. Orchestration.

Once you have services communicating via events, you need a coordination strategy. Two approaches dominate, and choosing between them is one of the most consequential decisions in distributed systems design.

Choreography is the "emergent" approach. No central controller exists. Each service listens for events it cares about and publishes its own events when it finishes. The overall business process emerges from each service knowing its own role. In the order flow: the Inventory service listens for OrderPlaced, reserves stock, and publishes StockReserved. The Payment service listens for StockReserved, charges the card, and publishes PaymentSucceeded. The Shipping service listens for PaymentSucceeded, queues fulfillment, and publishes OrderShipped. The Notification service listens for OrderShipped and sends the email. Nobody is in charge; the flow just works.

Choreography strengths: services are maximally decoupled, each owns its own logic, adding a new participant (say, a fraud detection service listening for OrderPlaced) requires zero changes to existing services. It scales easily.

Choreography weaknesses: the overall business process is invisible. To understand the full flow, you have to read every service's subscription list. When something goes wrong, OrderPlaced was published but no email arrived three hours later, debugging requires tracing through distributed logs across multiple services. There is no single place to ask "what is the current state of order 42?" Error handling becomes a puzzle: who is responsible for compensating when a step fails?

Orchestration uses a central controller, called an orchestrator or saga coordinator, that explicitly drives the process. The orchestrator publishes commands (, ) and listens for response events. It knows the whole sequence, handles failures, and can trigger compensation steps. In the Saga pattern (more on this shortly), the orchestrator publishes compensating commands when a downstream step fails.

Orchestration strengths: the business process is visible in one place, debugging is simpler, error handling and compensation are centralized.

Orchestration weaknesses: the orchestrator becomes a coupling point. If you want to add a new step, you touch the orchestrator. It can become a bottleneck or a single point of failure if poorly designed. It also risks becoming a distributed monolith, all the logic sucked into one place.

In practice, teams often combine both: choreography for simple, independent reactions (notifications, analytics, audit logs), orchestration for complex multi step transactions that need failure recovery (checkout, order fulfillment, account creation).

Temporal Decoupling and Eventual Consistency.

In a synchronous system, every step in a chain must succeed before the next begins, and the whole chain completes before the user gets a response. The user is waiting for all of it.

In an event driven system, the producer returns immediately after publishing an event to the broker. The consumer processes that event asynchronously, it might happen a millisecond later or a second later depending on load. This is temporal decoupling: producer and consumer do not share the same moment in time.

The consequence for users is eventual consistency: the system's parts reach agreement eventually, not simultaneously. When a user places an order, the system might immediately show "order confirmed" (it wrote the order to the database and published the event). But the inventory has not yet been decremented, the email has not yet been sent, and the shipping label has not yet been queued, those happen asynchronously. Eventually, all parts of the system agree on the new state.

For most business processes, eventual consistency is perfectly acceptable and users do not notice it, an email arriving 500ms after the confirmation page is fine. But for some operations it is not acceptable: a bank transfer must not show "confirmed" until both accounts are updated. Designing event driven systems means knowing which parts of your domain can tolerate eventual consistency and which cannot, and using different mechanisms for those that cannot.

The Dual Write Problem.

Here is a trap that catches almost every team building their first event driven system.

You have a service that, when an order is placed, must both: (a) write the order record to its database, and (b) publish an OrderPlaced event to the broker. You write the code naively:

The problem: these are two separate I/O operations. The database write and the broker publish are not atomic. If the database write succeeds but the broker publish fails (network blip, broker restart, process crash), the order exists in the database but no downstream service ever sees the event. If you reverse the order:

Now the event flies before the data is committed. A consumer might try to load the order from the database and find nothing.

You cannot solve this with a regular database transaction because the broker is a different system. This is the dual write problem: reliably writing to two systems at once without a distributed transaction.

The Outbox Pattern.

The canonical solution is the outbox pattern. Instead of writing to both the database and the broker in one step, you write only to the database, but you write to two tables within a single transaction:
The orders table (your domain data).
An outbox table, a queue of events to be published, stored alongside your domain data.

Because both writes happen in one database transaction, they are atomic: either both succeed or neither does. No dual write inconsistency.

A separate background process, sometimes called the relay or dispatcher, polls the outbox table, publishes events to the broker, and marks them as sent. If the relay crashes mid publish, on restart it republishes any events not marked as sent. Consumers may receive the same event more than once, but that is a solvable problem (idempotent consumers, below).

An evolution of the outbox pattern is change data capture (CDC), where instead of polling a dedicated outbox table, you tail the database's own write ahead log (Postgres WAL, MySQL binlog) using a tool like Debezium. Any committed change in the database automatically generates an event stream. CDC eliminates the need for application code to manage the outbox table, though it introduces infrastructure complexity.

At Least Once Delivery and Idempotent Consumers.

Most reliable message brokers guarantee at least once delivery: the broker will deliver the message at least once, but may deliver it more than once (due to retries, crashes, network timeouts). The corollary is that your consumers must handle receiving the same message multiple times without incorrect side effects.

A consumer that can safely process the same message multiple times is called an idempotent consumer.

Achieving idempotency typically involves one of these strategies:

Natural idempotency: some operations are naturally safe to repeat. Setting a value is idempotent; incrementing a counter is not. Design domain operations to be idempotent where possible.

Idempotency keys: include a unique ID in every event (a UUID generated at event creation). Before processing, the consumer checks a processed events table. If the event ID is already there, skip. If not, process and insert the ID. This check and process should be done in a single transaction so crashes mid processing do not leave the event un recorded.

Conditional updates: use database level conditions. "Update shipping status to 'shipped' WHERE current status = 'pending'", running this twice does nothing on the second run.

Idempotency is not optional in event driven systems. Every consumer should assume it will receive duplicates.

The Saga Pattern for Distributed Transactions.

When a business operation spans multiple services and requires consistency, you need a way to handle partial failures gracefully. The Saga pattern breaks a long running transaction into a sequence of local transactions, each publishing an event or command when it completes. If one step fails, the saga executes compensating transactions, actions that undo the effects of already completed steps.

In the order example: if payment succeeds but inventory reservation fails, the saga must issue a refund. If shipping queuing fails after payment, it must refund and release inventory. Compensating transactions are domain specific and often imperfect, a refund is not the same as if the charge never happened (bank processing delays, etc.), which is why sagas are said to maintain application level consistency rather than true ACID consistency.

Sagas can be choreography based (each service publishes events that trigger the next) or orchestration based (an explicit saga coordinator drives the steps and compensations). Orchestration based sagas are generally easier to reason about when the failure/compensation logic is complex.

Pipes and Filters / Pipeline Architecture.

A closely related architectural style is pipes and filters (also called pipeline architecture). Here, a stream of data flows through a sequence of processing stages, filters, connected by pipes that carry data between them. Each filter reads input, transforms it, and writes output. Filters are independent; they do not call each other directly.

If you have worked with Unix shell pipelines, you have used pipes and filters. Each command is a filter; the operator is the pipe.

In modern backend systems, pipeline architecture appears in:
ETL pipelines: extract data from a source, transform it (clean, join, aggregate), load it into a destination.
Stream processing: tools like Apache Flink, Apache Spark Streaming, or Kafka Streams process infinite streams of events through ordered filter stages, windowing, joining, aggregating.
Data ingestion pipelines: a document enters as raw JSON, passes through a validation filter, an enrichment filter (add geo IP data), a classification filter (spam/not spam), and lands in a search index.
Image/media processing: upload an image, pass it through resize becomes watermark becomes CDN upload becomes thumbnail generation filters.

Pipes and filters and event driven architecture share the same core idea: data flows through independent stages without direct coupling between them. The broker IS the pipe. The consumers ARE the filters. The terminology differs, but the principle is identical. When people say "event driven," they usually mean the reactive, notification focused flavor. When they say "pipeline," they usually mean a structured, sequential data transformation. In practice, modern stream processing systems blend both.

Stream Processing.

Stream processing is the use of pipeline style processing on unbounded, real time event streams. Instead of loading a batch of records into memory and processing them (batch processing), stream processors handle events one by one (or in small windows) as they arrive.

Key concepts:
Event time vs. processing time: an event might have occurred at 3:00pm (event time) but arrive at the processor at 3:02pm (processing time) due to network lag. Stream processors track both.
Windows: to compute aggregates (sum, count, average) over an infinite stream, you slice the stream into finite chunks, fixed time windows ("every 5 minutes"), sliding windows ("trailing 5 minutes, updated every 1 minute"), or session windows ("group events until there's a 30 second gap").
Watermarks: a signal to the processor that all events up to a given timestamp have likely arrived, enabling the processor to finalize windowed computations without waiting forever for late arrivals.

Apache Kafka with Kafka Streams or ksqlDB, Apache Flink, and Google Dataflow are the major stream processing platforms. Each has its own tradeoffs in throughput, latency, consistency guarantees, and operational complexity.

The Workflow (copy this).

Follow this procedure any time you are designing or redesigning a flow for event driven architecture.

Step 1: Identify the domain events.
Walk the business process end to end and name every significant state change as a past tense fact. Not "place order" (an action) but OrderPlaced (a fact). Not "charge card" but PaymentSucceeded or PaymentFailed. Write each as a noun phrase in past tense, include the data it naturally carries.

Step 2: Identify the commands.
Anything that is a deliberate, directed instruction to a specific service is a command. is a command, it comes from the user, directed at the Order service. may be a command or may be triggered by an event depending on your design. Label each flow element explicitly as either a command or an event.

Step 3: Draw the flow as a swimlane diagram.
One lane per service. Time runs left to right. Commands appear as arrows between lanes (caller becomes receiver). Events appear as arrows into a broker (lane becomes shared channel becomes lane). This makes coupling visible.

Step 4: Choose choreography or orchestration for each business process.
If the process is simple (3 or fewer steps, failures don't require complex compensation), choreography is usually simpler. If the process has many steps, complex error paths, or business critical consistency, lean toward orchestration or a saga coordinator.

Step 5: Identify every dual write site.
Anywhere a service writes to its own database AND publishes an event, you have a potential dual write. Plan to use the outbox pattern or CDC for each.

Step 6: Plan for idempotency.
For each consumer, define its idempotency strategy: natural, idempotency key table, or conditional update. Write this down, it is easy to forget.

Step 7: Identify where eventual consistency surfaces to the user.
After the producer publishes and returns, what does the user see? What does it say? What does it show? Is there a loading state, a polling mechanism, a websocket push? Document each point where the user might see state that has not yet propagated.

Step 8: Define your compensation paths.
For each step that has side effects (charge card, send email, reserve stock), write down what the compensating action is and who is responsible for triggering it.

Produce the Artifact.

Here is how to walk through the lesson handle: redesigning the synchronous chain as an event driven flow.

The Synchronous Starting Point.

In the original synchronous design, the Order service does all of this in one HTTP request:

This takes as long as the slowest step. If the email service is slow, the user waits. If the Fulfillment service is down, the whole order fails. Every service must be up simultaneously. Maximum coupling.

Step 1, Name Every Domain Event.

Walk the chain and extract facts:
OrderPlaced, the order record exists in the database; customer intent is captured.
PaymentSucceeded, the card was charged successfully.
PaymentFailed, the card was declined.
ConfirmationEmailSent, the user received their confirmation email.
ShipmentQueued, the fulfillment system has the order in its queue.
OrderShipped, (later, when the package leaves the warehouse).

Step 2, Label Commands vs. Events.
becomes command from the client to the Order service. ("Place this order for me.")
OrderPlaced becomes event published by the Order service. ("An order happened.")
PaymentSucceeded / PaymentFailed becomes events published by the Payment service.
ConfirmationEmailSent becomes event published by the Notification service.
ShipmentQueued becomes event published by the Fulfillment service.

Note: internally, the Payment service might receive a command (ChargeCard) from an orchestrator, or it might listen for the OrderPlaced event. That depends on whether you choose choreography or orchestration, next step.

Step 3, Choose the Coordination Strategy.

For this flow, let's think through both options.

Choreography option:

This is elegant for the happy path. But consider: if payment fails, the Order service needs to know to mark the order as failed. Who tells it? The Payment service publishes PaymentFailed. The Order service must also subscribe to that. Now the Notification service needs to listen for PaymentFailed to send a "sorry, your payment failed" email. The logic is scattered across all services.

Choreography: no service knows the whole flow, each just reacts to the event it cares about.

Orchestration option (saga coordinator):

Orchestration: one coordinator knows the whole sequence and can trigger compensation if any step fails.

For this particular flow, orchestration is the better choice. The order fulfillment process has a clear sequence, has failure handling that requires compensation (if payment fails, nothing else should happen), and the business cares deeply about the consistency of the outcome. The orchestrator gives you visibility and control.

Use choreography for the simple, fire and forget reactions: analytics events, audit log writes, cache invalidations, things that don't require compensation and don't need to be sequenced.

Step 4, Apply the Outbox Pattern.

The Order service now writes to the database and publishes an event. That's a dual write. The fix:

The Payment service and Notification service have similar dual write concerns, the same pattern applies to each.

Step 5, Plan Idempotency.

The Saga Coordinator might send ChargeCard twice (crash after publish, retry on restart). The Payment service must handle this: include orderId as an idempotency key. Before charging, check if an orderId already appears in payment attempts. If so, return the existing result.

The Fulfillment service receives QueueShipment. If received twice, it might try to create two shipments. Fix: unique constraint on order id in the shipments table. The second insert fails silently.

Step 6, Identify Eventual Consistency Visible to the User.

This is where you must be honest about what the user sees versus what is actually complete:

The user sees eventual consistency at the order status page. You have two options for keeping it fresh: periodic polling (the frontend polls every 2 seconds) or a websocket/SSE channel where the saga coordinator pushes status updates as each step completes. The latter is more elegant but more complex to build.

This is the UX cost of eventual consistency: you must design the UI to communicate uncertainty gracefully. "Order confirmed" actually means "we have your request; payment is being processed." Whether to be fully transparent about this or to hide it behind optimistic UI is a product decision, but the architect must surface this tradeoff to the team.

Pitfalls.

1. Naming events like commands.
You call your event SendEmail instead of OrderConfirmed. Now every subscriber must know your intent. When a new subscriber (analytics) reads SendEmail, it wonders: was an email actually sent? What do we track?
Fix: Name all events in past tense, describing what happened in the domain. OrderConfirmed, PaymentSucceeded, UserDeactivated. Reserve imperative names for actual commands.

2. Putting too much logic in events.
Your OrderPlaced event contains a pre computed discountedTotal that only makes sense to the Payment service. Now every other subscriber gets confusing data, and the Payment service is beholden to the Order service's calculation logic.
Fix: Events should carry only factual state, the raw data about what happened. Let each consumer derive the domain logic it needs from that raw data. If a consumer needs enriched data, consider an event carried state transfer: include all the fields consumers are likely to need, but avoid embedding one service's business logic.

3. Skipping the outbox pattern on the first write.
"The broker is reliable enough; we'll add the outbox later if it becomes a problem."
Fix: There is no "later" for data loss. The dual write window is tiny but real, and when production data goes missing it is an emergency. The outbox is a 30 line addition to the service at write time. Do it from the start.

4. Not planning for idempotency until duplicates appear in production.
Every event driven system with at least once delivery will eventually deliver duplicates. If consumers are not idempotent, the result is double charges, duplicate emails, or double shipped orders.
Fix: For every consumer you build, explicitly decide and implement its idempotency strategy before going to production. Idempotency key tables add one indexed lookup per message, the cost is negligible.

5. Choreography for complex multi step processes.
You choose choreography for a 7 step order fulfillment saga because it feels cleaner. Six months later, the business wants to add a fraud check between payment and shipping. You now have to find every service that listens for PaymentSucceeded and figure out which ones should now wait for FraudCheckPassed instead.
Fix: For processes where sequence matters, failure handling is complex, or the business will frequently need to insert new steps, choose orchestration. Save choreography for genuinely independent reactions.

6. Ignoring the observability problem.
You build a choreographed system and a customer calls support: "My order says confirmed but I never got an email." Where do you look? Which service? Which log?
Fix: Add a correlation ID to every event and command, a single UUID generated when the original action occurs (the HTTP request, the user's click) and threaded through every downstream message. With a good correlation ID and centralized log aggregation, you can reconstruct the full history of any request across services.

7. Letting the saga coordinator become a God object.
Your saga coordinator starts handling payment logic, inventory rules, and notification templates because it is already orchestrating everything.
Fix: The coordinator should only know the sequence and error handling. All business logic stays in its respective service. The coordinator sends commands and reacts to events; it does not do the work itself.

8. Overlooking consumer group management.
You add a new service that should receive OrderPlaced events. You create its consumer, but forget to create a dedicated consumer group for it. It accidentally joins an existing consumer group and only receives a fraction of the events.
Fix: Every distinct service that consumes from a topic gets its own consumer group, ensuring it sees a full, independent stream of messages.

Terms Used.
Event: An immutable record of something that happened in the domain. Past tense, factual, no implied receiver. Example: OrderPlaced.
Command: A directed instruction to a specific service requesting an action. Has an implied receiver and expects a response. Example: ChargeCard.
Message broker: Infrastructure that receives messages from producers and delivers them to consumers. Handles routing, buffering, and delivery guarantees. Examples: RabbitMQ, Apache Kafka, Amazon SQS/SNS.
Queue: A broker primitive that delivers each message to exactly one consumer. Work queue semantics.
Topic / log: A broker primitive (Kafka's model) that stores an ordered, append only log readable by multiple independent consumer groups.
Publish/subscribe (pub/sub): A messaging pattern where producers publish to a topic and any number of consumers subscribe independently.
Consumer group: A set of consumers sharing a subscription to a topic. Each message is delivered to one member of the group. Different groups each receive all messages independently.
Offset: In log based brokers, a consumer's read position in the topic's log. Each consumer group tracks its own offset.
Temporal decoupling: The property of a pub/sub system where producers and consumers do not need to operate at the same time.
Eventual consistency: A consistency model where, given no new updates, all parts of a distributed system will eventually reach agreement, but intermediate states may be inconsistent.
Choreography: A coordination approach where no central controller exists; each service reacts to events and publishes its own.
Orchestration: A coordination approach where a central orchestrator directs other services by issuing commands and listening for their responses.
Dual write problem: The challenge of atomically writing to two different systems (e.g., database and message broker) without a distributed transaction.
Outbox pattern: A solution to the dual write problem: write domain data and pending events to the same database in one transaction; a relay process then publishes events from the outbox table to the broker.
Change data capture (CDC): A technique that reads a database's write ahead log to generate a stream of change events, eliminating the need for an explicit outbox table.
At least once delivery: A message broker guarantee that a message will be delivered one or more times; duplicates are possible.
Exactly once delivery: A stronger guarantee (rare and expensive) that a message is delivered precisely once. Kafka Transactions provide exactly once semantics within the Kafka ecosystem.
Idempotent consumer: A consumer that can safely process the same message multiple times without incorrect side effects.
Idempotency key: A unique identifier included with a message, used by the consumer to detect and skip already processed messages.
Saga pattern: A design pattern for managing distributed transactions by breaking them into a sequence of local transactions with corresponding compensating transactions for failure scenarios.
Compensating transaction: A business operation that undoes the effects of a previously completed step in a saga.
Pipes and filters: An architectural style where data flows through a sequence of independent processing stages (filters) connected by pipes (channels).
Stream processing: Real time processing of an unbounded stream of events, typically through pipeline style filter stages.
Event time: The time at which an event actually occurred in the domain.
Processing time: The time at which an event is processed by the stream processor.
Window: A bounded slice of a stream used to compute aggregates over finite subsets of an infinite stream.
Watermark: A signal in stream processing indicating that all events up to a given event timestamp have likely arrived, enabling finalization of windowed computations.
Correlation ID: A UUID threaded through all events and commands that stem from a single originating action, enabling end to end request tracing across services.
Consumer group offset: The tracked read position of a consumer group within a topic partition, used for at least once resumption after restart.

Going Deeper.

Before moving to the next rung, practice these:
Implement the outbox pattern end to end. Build a minimal service that writes to a Postgres database and an outbox table in a single transaction. Write a relay process that polls the outbox and publishes to a local Kafka or RabbitMQ instance. Deliberately crash the service mid publish and verify the relay retries correctly.
Build a choreographed vs. orchestrated version of the same flow. Take any three step business process. Build it both ways. Notice what the saga coordinator code looks like vs. the individual service subscription handlers. Which was easier to add a new step to?
Force yourself to handle duplicates. Set your broker or relay to re deliver every message at least twice. Write a consumer with no idempotency guard and watch it fail. Then add an idempotency key table and watch it handle duplicates cleanly.
Trace a flow end to end. Add a correlation ID to every message in your test system. Write a query that reconstructs the full timeline of a single order by joining log lines on the correlation ID.
Read: "Enterprise Integration Patterns" by Hohpe and Woolf, the canonical taxonomy of messaging patterns (many of the patterns you used today were named here). For Kafka specifically, "Designing Event Driven Systems" by Ben Stopford is concise and practical.

You now understand why systems react instead of calling, how to route that reaction safely through brokers and pipelines, and how to handle the consistency and delivery guarantees that make async systems trustworthy. The concepts here, events as first class domain facts, temporal decoupling, safe delivery, idempotency, apply at every scale from a two service side project to a platform serving millions.

The next rung, Serverless and Function as a Service (L08), takes the event driven ideas you just mastered and pushes them to their logical extreme. If a consumer is just a function that reacts to an event, what if you didn't have to manage the process that runs that function? What if the infrastructure scaled that function from zero to ten thousand instances and back to zero, and you paid only for the milliseconds it ran? Serverless is event driven architecture with the operational model stripped down to its barest form, you bring the function, the cloud brings everything else. L08 will show you where that model shines, where it falls apart, and how it interacts with the stateful, brokered systems you designed here.


Part 12. Serverless Faas.

L08, Renting Compute by the Request, Serverless and FaaS.
You do not own a server; you rent a moment of execution: Serverless flips the deployment model from "keep a process alive" to "run this code once, then disappear."

Tier: Advanced Lesson handle: Pick one workload that fits serverless and one that does not (for example, a spiky webhook handler vs a steady high throughput low latency API) and justify each choice using cold start, cost, statefulness, and runtime limit reasoning.

Intuition.

Imagine two ways to get coffee in the morning.

The first way: you hire a barista full time. They stand behind the counter all day. When you walk in at 7 a.m. they are already there, warmed up, ready to pull your shot in three seconds flat. When you don't show up for six hours they stand there anyway, because you're paying them whether they're busy or not. They remember your usual order because they've been chatting with you for months.

The second way: you call a staffing agency each morning. Within thirty seconds a barista materializes, makes your coffee, hands it over, and disappears. You pay only for the time they spent making the coffee. If ten thousand people call the agency at once, ten thousand baristas materialize simultaneously. When no one orders, you pay nothing.

The first model is a traditional always on server, a process that boots once and stays alive, holding your state in memory, ready to respond instantly, costing you money around the clock. The second model is serverless. There is still a server, of course, there is always a server, but you don't manage it, you don't reserve it, and you don't pay for idle time. You describe a function, upload it, and the cloud provider takes care of the rest: scaling, patching, load balancing, health checks, and billing by the millisecond.

The catch with the staffing agency model is obvious: that thirty second materialization delay is the cold start. When your barista has to drive across town to get to your kitchen, the first cup is slow. Subsequent cups, if you order quickly enough, are fast because the barista is still in the building. But leave it too long and they go home, and the next order triggers another cold start. Almost every nuance in serverless architecture flows from this single tradeoff: you give up persistent process state and guaranteed instant response in exchange for infinite elastic scale and zero idle cost.

What's Actually Happening.

The Execution Model.

A Function as a Service (FaaS) platform, AWS Lambda, Google Cloud Functions, Azure Functions, Cloudflare Workers, Vercel Functions, accepts a bundle of code and a trigger definition. When the trigger fires, the platform:
Finds (or creates) an execution environment, a lightweight container or microVM.
Loads your function code into it.
Passes the event payload to your handler function.
Runs your function to completion.
Returns the result (for synchronous invocations) or acknowledges delivery (for async).
Keeps the environment alive for a short window in case the next invocation arrives soon (the warm instance window).
Eventually reclaims the environment if no further invocations arrive, scale to zero.

Your function is stateless by design. Whatever you write to local memory or the local filesystem is gone when the environment is reclaimed. Across concurrent invocations, each gets its own isolated environment, there is no shared process memory between two parallel function executions. If you need state to survive across invocations you must push it somewhere external: a database, a cache, a blob store, a message queue.

An execution environment is in exactly one of these states at any moment, traffic shape decides how often you pay the cold start cost.

Cold Starts: The Physics.

A cold start is the latency cost of provisioning a new execution environment from scratch. It has several components:
Environment provisioning: spinning up the microVM or container (tens to hundreds of milliseconds for most platforms; AWS Lambda's Firecracker microVMs are typically sub 100ms at the hypervisor level).
Runtime initialization: starting the language runtime, JVM startup is notorious here, Python and Node.js are lighter, compiled Go or Rust binaries are fastest.
Your initialization code: anything you run outside the handler function (importing libraries, opening database connection pools, reading configuration) executes on cold start and not on subsequent warm invocations.

In practice, cold starts range from a few milliseconds for a simple Node.js function to several seconds for a large Java/JVM function with heavy dependencies. Cloudflare Workers, which runs V8 isolates rather than full containers, achieves sub millisecond cold starts for many workloads, a fundamentally different tradeoff. The cold start penalty is not paid on every request, only when the platform needs to provision a new instance because no warm one is available. At steady moderate traffic, the majority of requests hit warm instances. At bursty or irregular traffic, cold starts bite more.

Mitigations include provisioned concurrency (pre warming a fixed number of instances, AWS Lambda offers this) and keeping functions small with few dependencies. Provisioned concurrency effectively slides you back toward the always on model for the pre warmed slots, complete with the idle cost.

Scale to Zero and the Pay Per Use Contract.

The defining economic property of serverless is scale to zero: when nothing is calling your function, you pay nothing. The platform deallocates all instances. This makes serverless extraordinarily cheap for low or irregular traffic, a webhook handler that fires ten times a day costs almost nothing, whereas a small VM running around the clock costs real money regardless.

The flip side: very high sustained traffic can make serverless more expensive than a reserved fleet of servers, because you are paying a per invocation premium for the convenience of not managing infrastructure. The break even point depends on the platform, the workload shape, and how efficiently you use compute inside each function. For many workloads the operational savings (no infrastructure team, no patching, no capacity planning) outweigh the per unit cost premium. For high throughput low latency APIs processing millions of requests per minute around the clock, reserved or spot instances often win on pure cost.

Backend as a Service (BaaS).

Backend as a Service is the complementary half of the serverless picture. Where FaaS handles your custom compute logic, BaaS platforms provide managed backend capabilities, authentication (Auth0, Firebase Auth, Supabase Auth), databases (Firebase Firestore, Supabase Postgres, PlanetScale), file storage (S3, Firebase Storage), push notifications, and more, all accessible via SDKs directly from clients without you writing server code at all. In a fully serverless architecture you might have a mobile client that talks directly to a BaaS for auth and data, triggers FaaS functions for custom business logic, and never talks to a traditional server process. The "server" in "serverless" has not disappeared; it has been absorbed into managed services.

Event Source Bindings.

FaaS platforms expose your function to the world through trigger bindings. Common triggers include:
HTTP / API Gateway: an HTTP request arrives, your function handles it and returns an HTTP response. This is the most familiar trigger for web developers.
Queue / message broker: a message lands in an SQS queue, a Pub/Sub topic, or a Kafka topic; the platform delivers it to your function. This connects FaaS naturally to the event driven architecture you studied in L07.
Object storage events: a file is uploaded to S3 or GCS; your function fires to process it (resize an image, parse a CSV, trigger a pipeline).
Database change streams: a record changes in DynamoDB or Firestore; your function reacts.
Scheduled triggers (cron): the platform invokes your function on a schedule, like a managed cron job.
Streaming sources: Kinesis or Kafka streams deliver batches of records to your function for processing.

This tight integration with event sources makes FaaS a natural runtime for the event driven pipelines from L07, each stage of a pipes and filters pipeline can be a separate function triggered by the previous stage's output queue.

Execution Limits: The Hard Edges.

Every FaaS platform imposes hard limits you cannot negotiate away:
Maximum execution duration: AWS Lambda allows up to 15 minutes per invocation. Azure Functions Consumption Plan allows up to 10 minutes. Cloudflare Workers allows 30 seconds (CPU time) on most plans. If your function runs longer, the platform kills it.
Memory limits: Lambda allows up to 10 GB; CPU allocation scales proportionally with memory. Cloudflare Workers allows up to 128 MB.
Payload size limits: the event payload passed to your function and the response it returns both have maximum sizes (Lambda: 6 MB synchronous, 256 KB async; varies by trigger type).
Concurrency limits: platforms impose account level and per function concurrency limits. Hitting the concurrency limit means requests start queuing or failing with throttling errors.
Ephemeral storage: Lambda provides up to 10 GB of ephemeral storage per instance, but it is wiped when the instance is reclaimed.

These limits are not bugs; they are the shape of the contract. Designing for serverless means designing within them. If a task takes 20 minutes, you split it into stages connected by queues, which is often better architecture anyway.

Orchestrating Functions: State Machines.

Pure FaaS is stateless and short lived. Complex workflows, multi step approval flows, retry with backoff pipelines, saga patterns, require coordination across multiple function invocations over time. This is where step/state machines come in: AWS Step Functions, Azure Durable Functions, and Google Cloud Workflows let you define a workflow as a graph of states, transitions, and function invocations. The orchestrator manages state durably between steps, handles retries, timeouts, and branching, and gives you a visual audit trail. This pattern is the serverless answer to long running processes, instead of one function running for twenty minutes (illegal under most limits), you have twenty functions each running for one minute, with the state machine stitching them together.

Vendor Lock In: The Real Cost.

When you use a BaaS database with its own query API, a proprietary event binding, or a platform specific step function DSL, you are writing code that only runs on one vendor's platform. Migrating later is expensive, not because the compute logic is hard to move, but because all the glue (triggers, bindings, IAM policies, proprietary SDK calls) has to be rewritten. The degree of lock in scales with how deeply you use platform native features. Mitigation strategies include:
Keeping business logic in plain framework agnostic code and limiting the FaaS adapter layer to a thin wrapper.
Using open standards where possible (standard HTTP, standard Postgres protocol, OTEL for observability).
Accepting some lock in deliberately because the operational value is worth it, but naming that choice explicitly.

Frameworks like the Serverless Framework, SST, and AWS SAM reduce the configuration lock in by letting you define infrastructure as code portably, but the runtime APIs of the underlying platform remain.

The Workflow (copy this).

Here is a concrete process for evaluating and deploying a workload to FaaS. Work through these steps in order.
Characterize the traffic pattern. Is the workload spiky (webhook, file upload trigger, overnight batch) or steady (main API, real time game server)? Plot expected requests per minute across a 24 hour window. If the ratio of peak to trough is greater than about 10:1, serverless is a strong candidate. If the load is flat and high, do the math before committing.
Check the runtime constraints. Does the workload complete in under the platform's maximum duration? Can it run statelessly (or can state be externalized)? Is the payload within size limits? If any answer is no, reconsider or redesign the workload into smaller stages.
Identify the trigger type. HTTP call? Queue message? File upload? Scheduled job? Choose the appropriate trigger binding. Prefer queue based triggers for workloads that don't need a synchronous response, they decouple caller from callee and give you built in retry and backpressure.
Isolate initialization code. Move anything that should run only once (database connection setup, loading config, SDK initialization) outside the handler function into the module initialization scope. On warm invocations this code is skipped, reducing latency significantly.
Write the handler as a pure function of the event. Accept the event, do the work, return the result or write to an external store. Do not rely on in memory state persisting between invocations. If you must share state (rate limiting, deduplication), use an external cache (Redis, DynamoDB) with a short TTL.
Set memory and timeout conservatively, then tune. Start with more memory than you think you need, on Lambda, CPU scales with memory, so under allocating memory can make functions slower and more expensive. Profile with real traffic and right size.
Configure concurrency limits and dead letter queues. Cap concurrency to protect downstream dependencies (databases, third party APIs) from being overwhelmed. Route failed invocations to a dead letter queue for inspection and replay.
Add observability from day one. Structured logs with correlation IDs, distributed traces spanning multiple function invocations, and a dashboard for cold start rate, duration p99, and error rate. Debugging a silent failure across five chained functions without traces is a nightmare.
Test locally before deploying. Most frameworks support local invocation (SAM local, Serverless Framework's ). Use it. Catching a missing environment variable locally is free; catching it in production costs you.
Define your deployment pipeline. Immutable deployable artifacts, environment specific configuration via environment variables or a parameter store, and blue green or canary traffic shifting for zero downtime deploys.

Produce the Artifact.

The lesson handle asks you to pick one workload that fits serverless well and one that does not, then justify each choice using cold start, cost, statefulness, and runtime limit reasoning.

Work through this exercise as if you were presenting it to a technical lead who will push back on weak reasoning. Here is a template to fill in:

Workload A, fits serverless: name it
What it does: one sentence
Traffic pattern: spiky / irregular / low volume
Cold start: acceptable because., e.g., the caller is an async webhook, latency tolerance is high, or invocation frequency keeps most instances warm
Cost: cheap because., e.g., fires only on events, idles for free, or peak load is short lived
Statefulness: stateless because., or: state is externalized to X
Runtime limit: fits within N seconds because., each invocation completes quickly
Conclusion: Serverless is a good fit because one synthesizing sentence.

Workload B, does not fit serverless: name it
What it does: one sentence
Traffic pattern: steady / high throughput / latency sensitive
Cold start: problematic because., e.g., p99 latency SLA is 50ms, cold start can add 500ms
Cost: expensive because., e.g., constant high RPS means per invocation billing exceeds reserved instance cost
Statefulness: stateful because., e.g., holds in memory connection pool, session cache, or long lived WebSocket
Runtime limit: violated because., or: architecturally awkward because the operation spans minutes
Conclusion: An always on server (or container fleet) is better because one synthesizing sentence.

A well executed example might look like this:

Workload A, fits serverless: GitHub webhook handler that triggers a CI lint check on pull request events.

Traffic is deeply spiky: quiet for hours, then a burst when engineers push code. Each invocation completes in a few seconds. The caller (GitHub) does not require a sub 100ms response, it just needs an HTTP 200 acknowledgment within a few seconds, and the actual lint work can be queued. Cold starts of a few hundred milliseconds are invisible. The function is stateless, it reads the payload, enqueues a job, returns. Cost is essentially zero at off hours. This is a textbook serverless workload.

Workload B, does not fit serverless: A real time multiplayer game server maintaining authoritative state for active game rooms.

Traffic is steady and high. The server holds in memory game state (player positions, scores, room lifecycle) that must survive across thousands of tightly coupled messages per second from WebSocket connections. You cannot externalize this state to a database without adding latency that breaks the gameplay feel. WebSocket connections are long lived, the platform's 15 minute execution limit would forcibly disconnect players mid game. Cold starts would introduce visible latency spikes for players. At sustained load, per invocation billing exceeds the cost of a small dedicated VM. A containerized always on process (or a dedicated game server process on a VM) is the right model.

Run your own two examples from your domain. The exercise is not about picking the "right" answer from a list, it is about training your judgment to apply the four axes (cold start, cost, statefulness, runtime limit) fluently to any new workload you encounter.

Pitfalls.
Treating the function as a long running process. You write a function that opens a database connection inside the handler on every invocation, runs a twenty step pipeline, closes the connection, and returns. It works locally but in production it is slow, expensive, and hits timeout limits under load.
Fix: Move connection setup outside the handler (initialization scope, runs once per warm instance). Break long pipelines into stages connected by queues, with each stage as its own short function.
Ignoring cold starts for latency sensitive workloads. You deploy a customer facing API as a FaaS function and wonder why p99 latency spikes to 800ms at off peak hours.
Fix: Use provisioned concurrency for the minimum baseline of always warm instances on latency sensitive endpoints, or accept that this workload belongs on an always on server.
Storing state in the global scope and assuming it persists. You cache a large dataset in a module level variable and assume it will be there on the next invocation. It usually is, until the platform recycles your instance, which happens unpredictably.
Fix: Treat in scope state as a best effort cache, not reliable storage. Always be prepared to re initialize it. For data that must persist, use an external store.
Over sharing a single function across many unrelated responsibilities. One Lambda handler has thirty branches covering email sending, payment webhooks, user creation, and report generation. It has a huge deployment package, long cold starts, and is impossible to reason about.
Fix: One function, one responsibility. Keep functions small and focused. The deployment artifact should be the smallest possible bundle that satisfies that single purpose.
Neglecting downstream concurrency limits. Your function scales to 500 concurrent instances, each opening a database connection. Your database has a connection limit of 100. Everything falls over.
Fix: Use a connection pooler (PgBouncer, RDS Proxy) between your functions and the database. Set function concurrency limits to a number your downstream dependencies can actually absorb.
No dead letter queue for async invocations. An event fails processing, the platform retries it three times, then silently discards it. You never know.
Fix: Configure a dead letter queue (SQS, SNS) for all async function triggers. Alert on DLQ depth. Build a replay mechanism.
Shipping secrets as environment variables without rotation. You hard code database passwords and API keys in function environment variables and never rotate them because it is annoying.
Fix: Use a secrets manager (AWS Secrets Manager, HashiCorp Vault) and fetch secrets at initialization time. Wire rotation to automatic function redeployment or dynamic secret fetching with caching.
Skipping distributed tracing because "it's just a function." Your five function pipeline fails silently on 0.1% of requests. Without trace IDs linking log lines across invocations you spend days debugging.
Fix: Propagate a correlation/trace ID through every invocation, inject it into the event payload and log it on every line. Use an observability platform (Datadog, Honeycomb, AWS X Ray) that understands distributed traces.

Terms Used.
FaaS (Function as a Service): A cloud execution model where you deploy individual functions and the provider handles the runtime, scaling, and infrastructure. You are billed per invocation and per unit of execution time.
Serverless: Broad term covering FaaS plus BaaS, any architecture where you do not manage server processes or infrastructure directly. "Serverless" does not mean no servers; it means you do not see or pay for idle servers.
BaaS (Backend as a Service): Managed cloud services (auth, database, file storage, push notifications) that replace entire backend subsystems, accessible via SDK without writing server code.
Cold start: The latency penalty incurred when a FaaS platform must provision a new execution environment from scratch because no warm instance is available. Includes environment boot time, runtime startup, and initialization code.
Warm instance: An execution environment that was used recently and has not yet been reclaimed. Subsequent invocations to a warm instance skip the cold start penalty.
Scale to zero: The property of FaaS platforms that allows the number of running instances to drop to zero when there are no invocations, eliminating idle cost.
Pay per use: The billing model of FaaS, you pay only for the compute consumed by actual invocations, not for reserved or idle capacity.
Ephemeral runtime: An execution environment that is created on demand and reclaimed when idle; any in process state is lost on reclamation.
Trigger / event source binding: The mechanism that connects a FaaS function to an event source, HTTP gateway, message queue, object storage event, database stream, or cron schedule.
Provisioned concurrency: A FaaS feature (notably on AWS Lambda) that pre warms a specified number of instances, eliminating cold starts for those instances at the cost of paying for idle pre warmed capacity.
Concurrency limit: The maximum number of function instances that can execute simultaneously, either at account level or per function.
Dead letter queue (DLQ): A queue where failed events are deposited after exhausting retry attempts, allowing later inspection and replay.
Step function / state machine: An orchestration service (AWS Step Functions, Azure Durable Functions, Google Cloud Workflows) that coordinates multiple FaaS invocations over time, managing state durably between steps.
Execution time limit: The hard maximum duration a single function invocation is allowed to run before the platform kills it (e.g., 15 minutes on AWS Lambda).
Idempotency: The property of an operation that produces the same result whether it is executed once or many times. Required for safe retries in async FaaS triggers.
Vendor lock in: The degree to which your code, configuration, and data are coupled to a specific cloud provider's proprietary APIs, making migration costly.
Microvm: A lightweight virtual machine (e.g., AWS Firecracker) used to provide fast, isolated execution environments for FaaS functions. More isolated than a container, much lighter than a full VM.
V8 isolate: A lightweight JavaScript execution context used by Cloudflare Workers. Because isolates share a process, they start far faster than containers but are restricted to the V8 runtime.

Going Deeper.

Practice before moving on:
Deploy a minimal HTTP triggered function on a FaaS platform of your choice (AWS Lambda + API Gateway, Vercel Functions, or Cloudflare Workers). Measure the cold start latency by invoking it after a long idle period and comparing to a warm invocation.
Add a queue triggered function: put a message on SQS (or any queue), have your function pick it up, and write the result to a database or log. Notice how the coupling between producer and consumer disappears.
Deliberately hit the execution time limit: write a function that sleeps longer than the platform allows and observe the error. Then refactor it into two functions connected by a queue.
Price out a realistic workload on both serverless and a small always on VM. The AWS Lambda Pricing Calculator and the equivalent for your chosen platform make this concrete.
Read your chosen platform's documentation on cold starts, provisioned concurrency, and connection pooling. The details vary enough that generic advice will mislead you.

Suggested reading:

Yan Cui's blog (theburningmonk.com) is the most practical deep dive on Lambda behavior available. The AWS Well Architected Serverless Lens is dense but authoritative. For Cloudflare Workers' isolate model, the Cloudflare blog explains the architecture clearly. For step functions, the AWS Step Functions documentation's pattern library covers saga, parallel, map, and wait patterns.

Bridge to L09, CQRS and Event Sourcing:

Notice what serverless has done to your system's shape: by the time you are orchestrating multiple functions with queues and state machines, you have already separated the act of receiving a command from the act of processing its effects. A webhook arrives (the command), a function validates it and writes an event to a queue (the record), a downstream function reads that event and updates a read model (the projection). You have been inching toward Command Query Responsibility Segregation and Event Sourcing without necessarily naming it. In L09 we make that pattern explicit, separating the write side (commands that change state) from the read side (queries that report state), and storing state as an append only log of events rather than a mutable snapshot. CQRS and Event Sourcing are the natural completion of the event driven thinking you developed in L07 and the stateless, event triggered function model you practiced here. The question shifts from "how do I handle this request?" to "what happened, and how do I let every part of the system learn from it?"


Part 13. Cqrs And Event Sourcing.

L09, Splitting Reads from Writes and Storing the Why, CQRS and Event Sourcing.
Most systems throw away the most valuable data they produce: instead of saving what happened, they only save what is, CQRS and Event Sourcing are the architectural patterns that fix that.

Tier: Expert Lesson handle: Design an event sourced aggregate (e.g., a bank account or shopping cart): list its events, show how current state is rebuilt by replaying them, design one read projection, and then state plainly when this whole approach would be overkill.

Intuition.

Picture a bank. When you deposit $200, the teller does not open your account file, erase the old balance, and write a new one. That would be malpractice, a bank must keep a ledger of every transaction. The ledger is not a cache or a convenience. It is the primary record. The balance shown on your statement is derived from the ledger; it is a computed summary, not the truth itself.

Most software systems work the opposite way. They store the current state, the balance, and throw away the transaction history. The balance is "the truth," and when it changes, the old value is overwritten and gone forever. This works fine until someone asks "why is the balance what it is?" or "what was the balance last Tuesday?" or "did this customer ever go negative?" You cannot answer those questions from a single number. You needed the ledger.

Event Sourcing is the architectural decision to be the bank: store the ledger (the sequence of events that happened), not just the current state. Current state becomes a derived view, rebuilt on demand by replaying the ledger.

CQRS, Command/Query Responsibility Segregation, is a related but independent idea. It says that the model you use to change state (the write side) should be different from the model you use to read state (the read side). They are separate code paths, optimized for different concerns. CQRS does not require Event Sourcing, and Event Sourcing does not require CQRS, but they are frequently combined because they solve complementary problems and pair together naturally.

This lesson explains both, shows where they fit, and is honest about the substantial costs.

What's Actually Happening.

CQRS: Separating Reads and Writes.

In a conventional CRUD application, you have one model, say, a BankAccount class with an id, owner, and balance, and you use it for both reading and writing. You fetch it from the database, mutate it, save it back, and also return it in your API responses.

This works until the reading and writing needs diverge, which they almost always do in complex systems:
Write operations are complex, involve validation and business rules, and touch a small slice of data at a time.
Read operations are often shaped completely differently, they join many entities, aggregate data, and need to serve very specific UI requirements that do not map cleanly onto the write model.

The classic symptom is a single endpoint that returns a bloated response combining ten tables worth of joined data just to satisfy the dashboard, data that has nothing to do with the business object you'd validate a deposit against.

CQRS draws a sharp line. You have Commands (intents to change state: DepositMoney, WithdrawMoney, OpenAccount) and Queries (requests for information: GetAccountSummary, ListTransactionsForMonth). These go through separate code paths and can use completely separate models.

The write side handles Commands. It loads the minimal domain model needed to apply business rules, validates, and persists the change. Its job is correctness.

The read side handles Queries. It serves data from a read model, a denormalized, query optimized data store that is purpose built for what the UI needs. Its job is performance and ergonomics. The read model might be a set of materialized views in PostgreSQL, a Redis hash, an Elasticsearch index, or a combination of all three. Each read model is shaped exactly for the query it serves.

The read model is kept up to date by listening to changes on the write side and updating accordingly. In a system without Event Sourcing, this update might happen synchronously in the same transaction, or asynchronously via a database trigger or an application level event. In a system with Event Sourcing, the read model is updated by subscribing to the event stream, which is the more common pattern, and the reason the two ideas are so often combined.

The Asymmetry of Reads and Writes.

Why separate them at all? The load profile of reads and writes is almost never the same. For most applications, reads outnumber writes by a large margin, sometimes ten to one, sometimes a thousand to one. The optimization strategies are also different.

For writes, you want atomicity, consistency, and careful locking. You want to be slow and careful. You are often happy with normalized data because you're only touching one record.

For reads, you want speed and flexibility. Normalization is the enemy of read performance. You want pre joined, pre aggregated, denormalized views that can be served from memory or a fast index. You do not want locking.

CQRS lets you tune each side independently. Scale your read replicas without touching your write infrastructure. Add a new read model for a new feature without refactoring the core domain model. Rewrite your query layer in a completely different technology without touching your command handlers. These are real, practical benefits, but they come at the cost of more code, more infrastructure, and eventual consistency between the write side and the read models.

What is Eventual Consistency Here?.

When you accept a command and write the event (or update the write side database), your read models are not updated instantly unless you force it. If you update them asynchronously, which is the common choice, because it decouples the write path from the read path, there is a window of time, usually milliseconds to seconds, where a read will return stale data.

This is eventual consistency. The read model will eventually be consistent with the write side, but it is not guaranteed to be consistent at the moment a query arrives.

For many use cases, this is completely acceptable. If you post a tweet, you do not need to see it in your timeline the instant you hit "post." For others, it is unacceptable. If you submit a bank transfer, you need to see the updated balance immediately. Managing these tradeoffs is a major part of the operational complexity CQRS introduces.

The write path and the read path are separate trips through the system, the gap between them is where eventual consistency lives.

Event Sourcing: Events as the Source of Truth.

Now let us go deeper. Event Sourcing is the decision to make the event log the primary source of truth, rather than the current state snapshot.

In a conventional system, you persist state:

In an event sourced system, you persist what happened:

The current balance is not stored. It is derived by replaying these events in order: start at zero, apply AccountOpened (set owner), apply MoneyDeposited (+1000.00), apply MoneyWithdrawn ( 150.00). Result: 850.00. If the events are correct, the current state is always derivable.

This is the fundamental shift: events are immutable facts. Once written, they are never updated or deleted. The history is append only, just like a ledger.

The Aggregate.

Event Sourcing is almost always applied at the level of an aggregate, a bounded cluster of domain objects that changes together and has a single root entity as its identity. In Domain Driven Design (covered in its own guide), the aggregate is the consistency boundary. For our purposes, think of it as "the thing whose lifecycle we're tracking."

A BankAccount is a good aggregate. A ShoppingCart is another. The aggregate's current state is fully reconstructable from its own event stream.

Here is what the lifecycle looks like in pseudocode:

The deposit method on the aggregate does not set this.balance directly. It validates (is the amount positive? is the account open?), raises a MoneyDeposited event, and calls apply on itself with that event. The apply method is the only place that actually mutates state. This separation is important: apply is a pure state transition; the business logic lives in the command handling methods.

The Event Store.

The event store is the persistence layer for Event Sourcing. Conceptually, it is a database optimized for append only sequential writes and sequential reads of all events for a given aggregate.

Key operations:
Append: Write one or more events for a given aggregate stream. Usually includes an optimistic concurrency check: "only append these events if the current version of this stream is N." This prevents two concurrent commands from both succeeding and producing conflicting events.
Load: Read all events for a given aggregate stream, in order.
Subscribe: Listen to new events as they are appended, for updating read models or triggering side effects.

You can build a basic event store on top of any relational database with a table like. Purpose built event stores like EventStoreDB provide richer subscription and projection primitives, but they are not required to get started.

Read Projections and Materialized Views.

A projection is a function that takes a stream of events and builds a view. The view is the output of replaying some or all events through a handler that understands what each event means and updates some state accordingly.

Projections answer queries. You might have:
A AccountBalanceProjection that maintains a simple table in PostgreSQL, updated whenever a MoneyDeposited or MoneyWithdrawn event arrives.
A MonthlyStatementProjection that maintains a table, updated by the same events but aggregating differently.
A SuspiciousActivityProjection that maintains a list of accounts that have had more than five withdrawals in a single day, something that would be expensive to compute on demand from raw transaction data.

Each projection is an independent consumer of the event stream. It only cares about the event types relevant to it. New projections can be built at any time by replaying all historical events, this is one of the most powerful properties of Event Sourcing. You can answer questions today that you did not know you would need to ask when you wrote the original code, as long as you saved the events.

This is also called building a materialized view: a precomputed, stored result of a query, kept up to date as new data arrives. The difference from a database materialized view is that the source here is an event stream, not a table.

Rebuilding State by Replay.

Replay is the killer feature and the source of most operational complexity.

What replay lets you do:
Fix a bug in your projection logic, then rebuild the projection from scratch by replaying all historical events through the corrected code. The projection is completely reconstructed with correct values. No manual data migration.
Add a brand new projection that needs historical data. Just replay from the beginning. The projection catches up to the present and then tails the live event stream.
Audit exactly what happened to any aggregate at any point in time. Load the events up to timestamp T, replay, and you have the exact state at T.
Recover from a corrupted read database. Wipe it, replay, done.

The cost of replay: If you have millions of events, replaying from the beginning takes time, potentially a long time. You need to manage this carefully in production: run rebuilds offline against a separate database, use event range subscriptions, and don't block your live system on a full replay.

Snapshots.

Replay has a performance problem: loading an aggregate that has thousands of events means fetching and applying thousands of events every time. For most aggregates, the event stream is short (dozens of events), and this is fine. For long lived aggregates, a bank account open for ten years, a shopping cart that's been restored dozens of times, it can become slow.

Snapshots are the solution. Periodically, you serialize the current computed state of the aggregate and store it alongside the event stream. When you load the aggregate, you find the most recent snapshot and only replay events after the snapshot's version number. If the snapshot is at version 950 and there are 1000 total events, you only replay events 951 through 1000.

Snapshots are an optimization, not a requirement. Do not add them until you actually have a performance problem. The logic for creating and loading snapshots adds code complexity, and the snapshot format must be versioned alongside the event format.

Audit Trail and Temporal Queries.

Event Sourcing gives you a complete, immutable audit trail for free, as a side effect of the core architecture.

Every change to every aggregate is recorded as an event with a timestamp, a version number, and whatever metadata you choose to include (who issued the command, their IP address, a correlation ID). Auditors, regulators, and debugging sessions all benefit enormously from this.

Temporal queries, "what was the state at time T?", become trivially answerable: load all events up to T and replay. In a conventional system, answering this question requires either having built a separate history table, or mining log files, or admitting you cannot answer it.

For financial, medical, legal, or compliance heavy domains, this is not a nice to have. It is often a regulatory requirement.

Event Schema Versioning.

Here is one of the hardest problems in Event Sourcing: events are immutable and live forever, but your understanding of the domain changes. What happens when you rename a field? When you split one event type into two? When you realize an event is missing a critical piece of data?

Since you cannot change historical events, you need strategies for handling schema evolution:

Upcasting: When you load an event from the store, transform old format events into the new format before passing them to the aggregate's apply method. The event store still contains the original bytes; the transformation happens in memory during deserialization. This works well for minor field renames and additions.

Versioned event types: Name events with a version suffix: MoneyDeposited v1, MoneyDeposited v2. Your apply method handles both versions. This is explicit but leads to sprawling handler logic over time.

Weak schema / schema tolerant serialization: Store events as JSON (or similar) and make your code tolerant of missing fields. Use defaults for fields that didn't exist in old events.

New event streams / migration events: In extreme cases, write a migration process that reads old events, produces new events on a new stream, and marks the old stream as migrated.

There is no universally clean answer here. This is real operational complexity that you must plan for before committing to Event Sourcing. The longer lived your events and the faster your domain evolves, the more painful schema versioning becomes.

CQRS and Event Sourcing as Independent Choices.

This deserves to be stated plainly because it is commonly misunderstood:

You can use CQRS without Event Sourcing. Your write model commits to a regular relational database. After committing, you publish domain events in process (or via database triggers) and update your read models. The read models are kept in sync with the write side database, but the write side database stores current state, not events. This is a common, practical pattern that captures many of CQRS's benefits without the full weight of Event Sourcing.

You can use Event Sourcing without CQRS. You store events and rebuild state from them, but you have a single model that handles both reads and writes. This is unusual in practice because once you have an event store, building separate read projections is the natural next step, but it is architecturally valid.

Using both together is the most powerful combination and the most complex. Commands go to the write side, which validates against the current aggregate state (rebuilt from events), appends new events to the event store, and returns. Projections listen to the event stream and update read models asynchronously. Queries hit the read models. The write side and read models are only loosely coupled through the event stream.

The Real Costs.

Let us be direct about what you are paying for all of this.

Eventual consistency is unavoidable if your read models are updated asynchronously. Users will sometimes see stale data. You must design your UI and your user experience around this, showing last updated timestamps, using optimistic UI updates, avoiding situations where immediate consistency is a hard requirement on an asynchronously updated read model.

Learning curve is steep. CQRS and Event Sourcing require a team to think differently about persistence. Developers used to CRUD patterns find the paradigm shift disorienting. Onboarding new engineers is slower.

Operational complexity is significant. You now have an event store to run, multiple read model databases to maintain, projection workers that can fall behind or fail, replay infrastructure, snapshot management, and monitoring for projection lag. A conventional CRUD system running one PostgreSQL database is simpler to operate.

Event schema versioning is an ongoing maintenance burden, as described above. It does not go away; it accumulates.

Debugging is different. The current state of an aggregate is not directly visible in any database row, you have to replay events to see it. Debugging projections that are misbehaving requires understanding the full event stream. Tooling helps, but it is a different debugging mental model.

The Workflow (copy this).

This is the procedure for designing and implementing an event sourced aggregate with a CQRS read side.
Identify the aggregate. Name the thing whose lifecycle you are tracking. Define its identity (e.g., account id). Ask: what changes about this thing over time? What business operations are performed on it? What questions need to be answered about it?
List the domain events. For each operation that changes the aggregate, name a past tense event that records what happened. Events are facts: AccountOpened, MoneyDeposited, MoneyWithdrawn, AccountSuspended, AccountClosed. Do not name them after commands, commands are intents that may fail; events are facts that already occurred.
Define the event payloads. For each event, decide what data to include. Include everything a reader of that event alone would need to understand what happened, without looking at other events. Err on the side of including more data, you cannot add it later.
Implement the aggregate's apply method. Map each event type to a state mutation. This method must be a pure function of (current state, event), no side effects, no I/O.
Implement command handlers. Each command handler loads the aggregate (by replaying its events), validates the command against current state, raises one or more new events, and hands them to the apply method to update state. The new events are then appended to the event store.
Implement the event store persistence. At minimum: an append operation with optimistic concurrency, and a load operation that returns all events for a stream in order.
Design your read projections. For each query the system needs to answer, define a projection: what events does it listen to? What does it update when each event arrives? What is its schema?
Implement projection workers. These subscribe to the event stream (either by polling the event store or via a message broker) and apply events to update the read models. Include error handling, position tracking (so the worker can resume after a crash), and monitoring for lag.
Expose queries against read models. Your query handlers simply read from the appropriate read model. They do not touch the event store or the aggregate.
Plan for schema evolution from day one. Document each event's version and your current upcasting policy. As soon as you modify an event schema, write the upcast before you merge the change.

Produce the Artifact.

Walk through this to prove you own the pattern.

Step 1: Name the Aggregate and its Events.

Choose a bank account aggregate. Its identity is account id.

Here are the events in its lifecycle:

Step 2: Rebuild State by Replay.

Imagine account has this event stream in the store:

Replay the apply function step by step:

The current balance is $2,350.00. This is never stored anywhere, it is always derived from the event stream.

Step 3: Design One Read Projection.

The UI needs an account summary page showing the owner, current balance, and the last five transactions with their descriptions and running balances.

Design a AccountSummaryProjection that maintains two tables:

account summaries

account recent transactions

The projection worker listens to all BankAccount events. When a relevant event arrives:
Update balance in account summaries.
Insert a new row in account recent transactions and delete rows where to keep only the last five.
Update event version so the worker knows its position.

The query handler for the summary page simply does two SELECTs, one on each table. No aggregation, no replay, no joins across the event store. Fast and simple.

Step 4: State When This is Overkill.

Be honest with yourself: this pattern is overkill in most situations.

Reach for Event Sourcing specifically when all of the following are true:
You have a legal, regulatory, or product requirement for a complete, immutable audit trail, not just "we'd like logs" but "we must be able to reconstruct exact historical state."
You have genuinely complex, rapidly evolving domain logic where the history of changes is itself a first class business concern (financial transactions, medical records, supply chain movements, legal documents).
Your team has the experience and operational maturity to run an event store, manage projection workers, and handle schema evolution correctly.
You have thought carefully about eventual consistency and your product UX can tolerate it, or you have a plan for the parts that cannot.

If you are building a content management system, a simple SaaS product, a CRUD heavy admin tool, or anything where "what is the current state?" is the only question that matters, use a conventional database. Add an updated at column, maybe a simple audit log table, and call it done. You will ship faster, operate more easily, and your junior engineers will not be confused.

The classic mistake is adopting Event Sourcing because it sounds powerful and then spending months fighting the complexity without receiving commensurate business value.

Pitfalls.
Treating commands and events as the same thing.
You name your event WithdrawMoney (a command name) instead of MoneyWithdrawn (a past tense fact). Events describe what happened, not what was requested. A command can fail; an event is already true.
Fix: All event names must be past tense. If you find yourself writing WithdrawMoney as an event, stop and rename it MoneyWithdrawn.
Storing too little in event payloads.
You record and later realize you need the merchant name or the category for a budgeting projection, but you cannot add it to historical events.
Fix: Include all context available at the time the event occurs. It is far cheaper to store a few extra fields now than to realize later you are missing them forever. Treat event payloads as immutable public contracts.
Skipping optimistic concurrency on the event store.
Two concurrent commands both load the aggregate at version 5, both produce events, and both succeed. Now the event stream has two conflicting events at version 6.
Fix: Always pass the expected version when appending. The event store should reject the append if the current version does not match, causing the second command handler to retry.
Not planning for projection failures.
A projection worker crashes mid stream. When it restarts, it does not know where it left off, so it either replays from the beginning (creating duplicates in the read model) or starts at the current position (creating a gap).
Fix: Projection workers must track their position (the last event version they successfully processed) in a durable, transactional manner, ideally in the same database as the read model, so the position update and the read model update happen atomically.
Using Event Sourcing as an audit log bolt on to a CRUD system.
You keep the accounts table as the source of truth and also write events to a separate log. Now you have two sources of truth and they drift.
Fix: If you are doing Event Sourcing, the event store is the only source of truth for that aggregate. Remove the CRUD table or make it a projection. Do not run both in parallel as co equal truths.
Replaying in production against the live event store.
You have a bug in a projection and trigger a full replay during business hours. The event store is hammered, projection lag grows, and queries against the stale read model mislead users.
Fix: Run projection rebuilds against a separate read replica of the event store, and point the new projection at a separate staging read database. Swap over once the rebuild is complete and verified.
Ignoring eventual consistency in the UX.
A user deposits money, the command succeeds, and they immediately see the old balance in the dashboard, because the AccountSummaryProjection has not yet processed the MoneyDeposited event.
Fix: Use optimistic UI updates (show the new balance the moment the command is confirmed), or add a read your own writes mechanism (query the event store directly for the current aggregate after a write), or communicate clearly to users that dashboards refresh on a delay.
Adopting Event Sourcing for a simple domain.
Your application is a blog platform. Posts are created, edited, published, and deleted. Nothing about this domain benefits from a full event history.
Fix: Use CRUD. Add an updated at column. Move on. Event Sourcing is not a universal upgrade.

Terms Used.
CQRS (Command/Query Responsibility Segregation): The architectural pattern of separating the code path for state changing operations (commands) from the code path for data retrieval (queries), often using separate models for each.
Command: An intent to change state. A command can be rejected if it fails validation. Named in the imperative: OpenAccount, DepositMoney.
Query: A request for data that does not change state. Handled by the read side against read models.
Event: An immutable record of something that happened in the past. Named in the past tense: AccountOpened, MoneyDeposited. In Event Sourcing, events are the primary artifact persisted to the event store.
Event Sourcing: The persistence strategy of storing a sequence of immutable events as the primary source of truth for an aggregate, deriving current state by replaying those events.
Event Store: The append only database that persists domain events. Provides append (with optimistic concurrency) and load by stream operations, and usually a subscription mechanism for projections.
Aggregate: A cluster of domain objects with a single identity, treated as a consistency boundary. In Event Sourcing, each aggregate has its own event stream.
Stream: The ordered sequence of all events for a single aggregate instance (e.g., all events for account ).
Version / Sequence Number: A monotonically increasing integer assigned to each event within a stream, used for ordering and optimistic concurrency checks.
Optimistic Concurrency: A conflict prevention strategy where an append operation includes the expected current version. If the actual version differs (another writer has already appended), the operation fails and the caller must retry.
Apply (method): The pure function on an aggregate that takes an event and updates the aggregate's in memory state. Contains no business logic or validation, only state mutation.
Replay: The process of loading all events for a stream (or for all streams) and processing them through an apply function or projection handler to reconstruct current state or build a view.
Projection: A function that processes a stream of events and produces a derived view (read model). May handle a single aggregate type or aggregate across all event types.
Read Model: A denormalized, query optimized data structure maintained by a projection. Can be a database table, a Redis hash, an Elasticsearch index, or anything else suited to the query.
Materialized View: A precomputed, stored result of a query, kept up to date as new events arrive. The read model produced by a projection is a materialized view.
Snapshot: A periodically saved serialization of an aggregate's current computed state, used to avoid replaying the full event history on load. The aggregate is loaded from the snapshot and only events after the snapshot's version are replayed.
Projection Worker: The background process (or service) that subscribes to the event stream and updates read models as new events arrive.
Projection Lag: The delay between an event being appended to the event store and the projection worker processing it to update the read model. The source of eventual consistency.
Eventual Consistency: The guarantee that, given no new writes, all read models will eventually reflect the latest state, but may be stale for some window of time after a write.
Upcasting: The practice of transforming old format events into a current format during deserialization, so that aggregate apply methods only need to handle the current schema.
Temporal Query: A query for the state of an aggregate at a specific past point in time, answered by replaying events up to that timestamp.
Audit Trail: The complete, immutable record of all changes to an aggregate, provided naturally by the event store in an event sourced system.

Going Deeper.

Before you move to L10.

To genuinely own this rung, work through at least two of these:
Build a minimal event store from scratch using a relational database (PostgreSQL or SQLite). Implement the append with version check operation and the load stream operation. Connect it to a simple aggregate (a shopping cart is perfect). Do not use a framework, build the machinery yourself once so you know how it works.
Build a projection and break it. Create a projection that reads from your event store and maintains a read model. Then simulate a failure mid replay. Implement position tracking in the same transaction as the read model update. Verify that the projection is idempotent (replaying the same event twice produces the same result).
Introduce a schema change. Modify one of your events, rename a field or add a required field. Write an upcast that transforms old events into the new format. Replay the entire history and confirm the aggregate loads correctly.
Explore EventStoreDB (a purpose built open source event store). Pay particular attention to persistent subscriptions and how projection catch up and live streaming subscriptions work. Compare the primitives it provides to the ones you built by hand.
Read Greg Young's "CQRS Documents", the original canonical exposition of these patterns by the person who named and popularized them. They are freely available online and have aged well.
Study how projections handle idempotency. What happens if your projection worker processes the same event twice (due to a restart)? Design your read model updates to be idempotent: applying the same event twice produces the same outcome as applying it once.

Bridge to L10.

You have now catalogued eight major architectural styles, from the layered monolith through serverless and into the sophisticated territory of CQRS and Event Sourcing. Each style solves specific problems and carries specific costs. You know what they are, when to reach for each, and what the migration paths between them look like.

But real systems do not sit neatly inside one box. A production system might be a modular monolith at its core, with a handful of microservices extracted for scaling hotspots, an event driven integration bus tying them together, and one critical subdomain using CQRS with Event Sourcing for audit requirements. The art is in composing these styles deliberately, migrating incrementally without breaking what works, and evolving the architecture as the product grows.

That is the final rung: composing, evolving, and migrating between styles, how experienced architects think about mixing patterns, how they plan incremental migrations (strangler fig, anti corruption layers, parallel runs), and how they recognize when the current architecture has become the bottleneck that is holding the product back. L10 is where the individual rungs become a coherent toolkit.


Part 14. Composing And Migrating Styles.

L10, Choosing, Blending, and Evolving Architectures, Staff Level Judgment.
Architecture is not a destination: every real system is a snapshot of an ongoing negotiation between what the team needs now and what the business will need next.

Tier: Master Lesson handle: Take a real or hypothetical system and write a phased evolution plan from a big ball of mud to its fitting end state, naming the trigger signal that justifies each migration step and the fitness function that would tell you the step is actually working.

Intuition.

Imagine a city that started as a medieval trading post, a single market square where everything happened in one place. As more people arrived, buildings clustered around the square. Some were shops, some were homes, some were both. There was no plan; the city grew by accretion, each new building solving an immediate need. This is the big ball of mud. It works, right up until it doesn't.

As the city prospered, a cathedral went up, built to last centuries, with a clear separation between nave, choir, and transept. Later a train station appeared, designed around the flow of passengers, with arrival platforms logically separated from departure platforms. A financial district formed with its own internal structure. And a freeway bypassed all of it, connecting the city to neighboring towns without penetrating the old quarter at all.

What you now have is not a single unified city plan. You have zones, each governed by the rules that made sense when it was built, each serving a different kind of activity, all of them coexisting. The cathedral does not need to run train schedules. The freeway does not need to know about the zoning of the financial district. They communicate at their edges, roads, sidewalks, power lines, and each internal zone can evolve without tearing the whole city apart.

Real software systems work exactly like this. You almost never get to design from scratch. You inherit the market square, you add the cathedral wing when the team is large enough to coordinate the construction, and you build the freeway only when the volume of traffic demands it. Staff level architecture judgment is knowing which zone you are in, what the next zone should be, what signal tells you it is time to move, and how to build the transition without closing the city down.

What's Actually Happening.

Every Real System Is a Hybrid.

The catalog of architectural styles, layered/n tier, hexagonal (ports and adapters), clean/onion, the monolith, the modular monolith, service oriented architecture, microservices, event driven architecture, CQRS, event sourcing, serverless/FaaS, and pipeline/pipes and filters, is a reference grammar, not a menu you pick one item from. Real systems mix these styles deliberately, often in different parts of the same codebase.

A mature e commerce platform might be:
A modular monolith for the catalog and inventory domains, deployed as a single process because the team is small and the coupling between catalog rules and inventory rules is genuinely high.
A set of microservices for checkout and payment, because those domains have strict SLA requirements, independent scaling needs, and compliance audit trails that make isolation worth the operational cost.
Event driven at the seam between the order service and the warehouse service, because those two systems are run by different teams on different release cadences and should not share a synchronous call path.
CQRS with event sourcing inside the order service, because the business needs a complete audit log of every state transition and the query patterns for order history are radically different from the write patterns.
Serverless functions for the email notification pipeline, because it fires infrequently and the operational overhead of a standing service is not justified.
Pipes and filters inside the data warehouse ingestion layer, because the data engineering team thinks in terms of transformations and the step by step composition of filters is exactly right for that domain.

This is not architectural confusion. This is architectural maturity. Each zone was chosen for reasons that fit its constraints. The skill is making those reasons explicit so that the next engineer, or the future version of you, can understand why a zone looks the way it does and what would have to change before it makes sense to change the architecture.

The Big Ball of Mud and Why It Exists.

A big ball of mud is a system where there is no discernible architecture, any part of the code can call any other part, the domain model is implicit in the database schema, and every change requires understanding a terrifying amount of global context. It is the default outcome of sustained delivery pressure without sustained architectural investment.

The big ball of mud is not stupid. It usually starts as the right call: move fast, ship, iterate. The mistake is failing to recognize the moment when the accumulated coupling starts costing more than it saves. The signals are:
Feature velocity slows dramatically even though the team is growing.
Bug fixes in one area reliably break unrelated areas.
Onboarding a new engineer to make a meaningful contribution takes months.
You cannot deploy one part of the system without deploying all of it, and full deployment is frightening.
The team's oral tradition, "don't touch that module, only Dave understands it", is load bearing infrastructure.

The Strangler Fig Migration.

The strangler fig is a plant that grows around a host tree. It starts from seeds dropped by birds in the canopy, sends tendrils down the outside of the host, eventually surrounds it, and when the host dies the fig stands independently, hollow in the middle but structurally complete. Martin Fowler named this pattern after observing that you can migrate a legacy system the same way: build the new behavior around the old system, redirect traffic to the new parts incrementally, and eventually the old system is no longer called by anything and can be deleted.

The mechanics are:
Place a facade in front of the legacy system. Every request hits the facade first. Initially the facade passes everything through to the legacy system unchanged.
Identify a bounded slice of behavior that can be extracted, a domain, a workflow, a capability. Extract it into the new style (a module, a service, a cleaner layer).
Redirect traffic for that slice at the facade. The facade now routes some requests to the new implementation. The legacy system still handles everything else.
Validate the new implementation against the old one. Run them in parallel if necessary, comparing outputs.
Delete the legacy code path for that slice. The facade's routing table shrinks by one entry.
Repeat until the legacy system handles nothing and can be removed.

The facade is critical. Without it you end up doing a big bang rewrite, which is how projects die. With it you always have a working system, the migration is reversible at any slice, and you can stop at any point if priorities shift.

Evolutionary Architecture and Fitness Functions.

An evolutionary architecture is one that can adapt to change because it was designed to be measurable. The term comes from Neal Ford, Rebecca Parsons, and Patrick Kua's book of the same name. The central concept is the fitness function: an automated check that tells you whether a structural property you care about is still intact.

Fitness functions are not business tests. They are tests of architectural properties:
Coupling: No module in the catalog domain imports anything from the payment domain. Enforced by an automated import analysis that runs in CI.
Cohesion: The average size of a module's public surface area is below a threshold. Measured by a script that counts exported symbols.
Latency: The p99 latency of the order creation endpoint stays below 200ms under a synthetic load test. Measured in the build pipeline.
Blast radius: A single service outage does not degrade more than one user facing feature. Verified by chaos engineering runs in a staging environment.
Deployability: Any service can be deployed independently without a coordinated release. Verified by a test that deploys services in random order and runs integration tests.

Fitness functions transform architecture from a document that gets written once and ignored into a living constraint that the codebase enforces. Without them, evolutionary architecture is just a philosophy. With them, it is an engineering discipline.

Architecture Decision Records.

An Architecture Decision Record (ADR) is a short document that captures one architectural decision: the context that made the decision necessary, the options that were considered, the choice that was made, and the consequences, both the benefits and the costs accepted. ADRs are stored alongside the code, typically in a directory called or, and they are numbered sequentially.

The canonical structure (from Michael Nygard's original proposal):
Title: Short noun phrase, e.g. "Use the outbox pattern for cross service events."
Status: Proposed / Accepted / Deprecated / Superseded By ADR 042.
Context: What is the situation that forced this decision? What constraints and forces are at play?
Decision: What exactly did we decide?
Consequences: What becomes easier? What becomes harder? What new obligations do we accept?

ADRs serve two purposes. In the present, they force you to make your reasoning explicit, which often reveals that the reasoning is shaky and the decision needs more thought. In the future, they tell a new team member, or a senior engineer doing a code review eighteen months later, why the code looks the way it does. Without ADRs, that context lives only in the memory of the people who were in the room, and it leaks away as people leave the team.

Conway's Law and Team Topology.

Melvin Conway observed in 1967 that "organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations." This is Conway's Law, and it is one of the most reliable empirical observations in software engineering.

The implication is profound: if you want a modular architecture, you need a modular organization. If two teams share ownership of a module, that module will be pulled in two directions and will become incoherent over time. If a team owns multiple disconnected modules, the modules will develop hidden coupling because the team finds it convenient. The architecture reflects the team's daily communication patterns, not the ideal diagram on a whiteboard.

Team Topology (Matthew Skelton and Manuel Pais) turns this into a prescriptive framework. It names four fundamental team types:
Stream aligned teams own a product slice end to end and are responsible for delivering value continuously. These teams own services or domains.
Platform teams provide internal infrastructure (deployment pipelines, observability, databases as a service) that reduces the cognitive load of stream aligned teams.
Enabling teams are temporary structures that help stream aligned teams adopt a new capability, a new technology, a new practice, and then dissolve.
Complicated subsystem teams own a component that requires deep specialist knowledge (a machine learning model, a custom database engine) and whose complexity justifies a dedicated team.

The inverse Conway maneuver is the practical advice that follows: before you redesign the architecture, redesign the team structure to mirror the target architecture, and the architecture will follow. If you want a microservices architecture with clear service ownership, first give each service a clear team owner. The architecture will evolve to match.

Reversibility and Blast Radius.

Two questions every architectural decision should be able to answer:

How reversible is this? Some decisions are cheap to reverse: you can rename a module, extract a class, change a configuration value. Some are expensive: you have committed to a database engine, a wire protocol, or a physical deployment model that other systems now depend on. Expensive to reverse decisions deserve proportionally more analysis before you make them. Cheap to reverse decisions can be made quickly and corrected if they are wrong.

The useful mental model is Jeff Bezos's "two door" distinction: a one way door is a decision you cannot walk back through; a two way door is a decision you can reverse easily. Make one way door decisions slowly and carefully. Make two way door decisions fast and empirically.

What is the blast radius? If this decision is wrong, how much of the system does it affect? A choice of sorting algorithm inside a single function has a blast radius of one function. A choice of event schema in a shared event bus has a blast radius of every system that consumes that event. Decisions with large blast radii deserve more rigor: more alternatives considered, more review, more explicit documentation, more fitness functions to detect if the decision is aging poorly.

Migration Paths: The Standard Progression.

There is a well worn path that successful systems travel. Not every system needs to travel the whole road, and the right stopping point depends on the system's actual characteristics. But understanding the path helps you recognize where you are and what the next move looks like.

Each transition is earned by a named trigger signal, not a default progression, most systems should stop well before the last state.

Stage 1: Big Ball of Mud
One process, one database, no enforced boundaries, fast to build, slow to change. The right architecture for a proof of concept or an early stage product where the domain is not yet understood.

Stage 2: Layered Monolith
The code is organized into layers, typically presentation, application, domain, and infrastructure, with dependencies pointing in one direction. Changes are still easier to reason about because you know where business logic lives. This is a meaningful improvement over the ball of mud that costs almost nothing to achieve. It is the right baseline for any new project.

Stage 3: Modular Monolith
The monolith is divided into modules with explicit, enforced interfaces. Each module owns its own data (or at least its own schema). Cross module calls go through the module's public API, never directly to its internals. The system is still one process and one deployment, but the internal structure mirrors the domain. This is where most teams should live: it captures most of the organizational benefits of microservices (clear ownership, explicit interfaces, independent evolution of internals) at a fraction of the operational cost.

Stage 4: Selective Service Extraction
One or two modules are extracted into separate services, because those specific modules have a compelling reason: genuinely different scaling requirements, a need for a different technology stack, compliance isolation, or a separate team that cannot share a deployment cadence. The rest of the system remains a modular monolith. The extracted services communicate with the monolith via well defined APIs. This is not microservices, it is a pragmatic hybrid.

Stage 5: Event Driven Seams
Where extracted services need to communicate but coupling is a risk, because the services are owned by different teams, or because the interaction is high volume and synchronous coupling would create fragility, event driven communication replaces synchronous calls. The service publishes a domain event; interested consumers react. Neither service knows about the other directly.

Stage 6: Full Service Mesh with CQRS/ES where justified
At very large scale and with very mature engineering, services proliferate, a service mesh handles the operational complexity of inter service communication, and domains that have compelling audit or query separation needs adopt CQRS and event sourcing locally. This stage is genuinely expensive to reach and maintain. Most systems do not need to go here. The ones that do are usually operating at a scale where the cost is justified by necessity.

The Workflow (copy this).

Use this procedure when you are evaluating an existing system's architecture or planning an evolution.

Step 1: Map the current architecture honestly.
Draw the actual system, not the ideal one. What are the modules, services, or layers that currently exist? What are the actual dependencies, not the intended ones, but the ones that exist in the code today? Tools like dependency analysis scripts, import graphs, or database query logs can help. Be willing to be embarrassed by what you find.

Step 2: Name the style (or styles) that currently predominate.
Is this a layered monolith? A ball of mud with a layered facade? A modular monolith with a few extracted services? A distributed monolith that was meant to be microservices? Name it honestly. You cannot improve what you cannot describe.

Step 3: Identify the pain signals.
What is actually hurting right now? Slow feature velocity? Deployment fear? Incident blast radius? Inability to scale a specific component? On call alerts that cross team boundaries in confusing ways? Be concrete. Architecture migrations are expensive; they need to be justified by real, specific pain, not aesthetic preference.

Step 4: Identify the next migration step, only one.
Given the current style and the current pain, what is the minimum architectural change that would address the most acute pain? One step at a time. Extract one module. Introduce one event driven seam. Add one fitness function. Do not plan a five year architectural transformation; plan the next move.

Step 5: Name the trigger signal.
What observable condition would tell you that it is time to take this step? Not "when we feel like it," but a specific, measurable threshold. Feature lead time over X weeks. Incident count in a zone over Y per quarter. Deployment failure rate above Z percent. Teams blocking each other more than N times per sprint. The trigger signal makes the decision objective and legible to everyone on the team.

Step 6: Design the fitness function.
What automated check would tell you, after the migration step is complete, that the step is actually working? Define this before you start the migration. If you cannot define a fitness function for the step, you do not yet understand clearly enough what you are trying to achieve.

Step 7: Write the ADR.
Before you build anything, write an Architecture Decision Record. State the context, the options you considered, the decision, and the consequences. Store it in the repository. Review it with the team. If you cannot defend the decision in writing, do more thinking before building.

Step 8: Execute the strangler fig.
Place the facade, extract one slice, validate, delete the legacy path, repeat. Never do a big bang rewrite. Never build the new system from scratch while the old system runs and then cut over. Always migrate incrementally.

Step 9: Monitor the fitness functions.
After each migration step, verify that the fitness functions pass. If they do not, the step is not done. If new pain signals emerge, add new fitness functions.

Step 10: Revisit and repeat.
Architecture is never done. Set a recurring review cadence, quarterly, or after each major product milestone, where you re examine the map, re evaluate the pain signals, and decide whether the next migration step is now warranted.

Produce the Artifact.

The lesson handle for this rung is: take a real or hypothetical system and write a phased evolution plan from a big ball of mud to its fitting end state, naming the trigger signal that justifies each migration step and the fitness function that would tell you the step is actually working.

Here is how to actually produce it.

Choose a system. If you have a real system at work, use it. If not, use a classic hypothetical: an e commerce platform, a social media feed, a ride sharing backend, a hospital patient records system. Choose something with enough moving parts to be interesting.

Write Phase 0: Honest current state. Describe the system as it actually is. Do not describe the intended architecture, describe what exists. Use the style vocabulary from this guide: "this is a big ball of mud organized roughly around the database schema, with approximately 40 tables that are accessed by every module, no enforced domain boundaries, and a single deployment artifact."

Write Phase 1: Layered Monolith. Describe what you would do first. Introduce a layered structure. Name the layers. State the rule that enforces the layering (e.g., "business logic is forbidden from importing anything in the infrastructure layer directly; it uses repository interfaces"). Name the trigger signal: "we will do this when onboarding a new engineer to make a bug fix takes more than two days." Name the fitness function: "an automated import graph analysis confirms that no class in the domain layer imports a class from the infrastructure layer; this runs in CI on every pull request."

Write Phase 2: Modular Monolith. Describe how you would introduce explicit module boundaries. Name two or three modules corresponding to domain concepts. State the rule enforcing the module boundary. Name the trigger signal: "we will do this when two different features in the same sprint are blocked waiting for each other because they touch the same areas of code." Name the fitness function: "an automated check confirms that no module imports the internal packages of another module; only public API packages are permitted as cross module dependencies."

Write Phase 3 (if warranted): Selective Service Extraction. Choose one module that has a genuine reason to be a separate service. Be honest about the reason, not "because microservices are modern" but because this specific module has a different scaling profile, requires a different technology, or is owned by a team that cannot share a deployment cadence. Name the trigger signal and the fitness function.

Write the end state. Describe what the system looks like when it has reached the architecture that fits it best. For many systems, this is a modular monolith with one or two extracted services and a handful of event driven seams. For others, it might go further. The end state should be justified by the system's actual requirements, not by architectural fashion.

Sanity check against Conway's Law. For each phase, ask: does the team structure support this architecture? If the modular monolith has three modules, are there three teams or sub teams with clear ownership? If not, note the organizational change required alongside the technical change.

A finished artifact for a typical mid size SaaS might look like four or five phases, each with two or three sentences of context, a named trigger signal, a named fitness function, and a brief note on the team structure implication. It should fit on two or three pages. If it is longer, you are being too prescriptive about implementation details; if it is shorter, you are glossing over the hard parts.

Pitfalls.
Resume driven architecture. Choosing a technology or style because it is exciting or because it would look good on a resume, rather than because it solves a real problem. Microservices, event sourcing, and Kubernetes are all excellent technologies, and all genuinely wrong for most early stage teams. The question is never "is this a good technology?" but "does my team's actual problem require this?"
Fix: Before adopting any new architectural style, write down the specific pain it will address. If you cannot name the pain concretely and show data that it exists, do not adopt the style.
Cargo cult architecture. Copying the architecture of a company you admire without understanding the constraints that drove it. Netflix's microservices architecture exists because Netflix operates at a scale where the operational cost of hundreds of services is cheaper than the cost of coupling across teams of thousands of engineers. Below that scale, the same architecture is a massive liability.
Fix: When you read an architecture case study, ask "what was the scale, team size, and specific constraint that made this the right answer?" If those conditions do not match your situation, the architecture probably does not match either.
The distributed monolith. Splitting a ball of mud into services without first establishing clean domain boundaries, so the services are tightly coupled to each other, sharing databases, making synchronous calls across every boundary, needing coordinated deployments. This is worse than the original monolith: you have all the operational complexity of microservices with none of the autonomy benefits.
Fix: The modular monolith is the prerequisite for microservices. If your modules are not cleanly separated in the monolith, extracting them into services will not fix the coupling; it will just make the coupling a network call instead of a function call.
Architecture by PowerPoint. Designing the ideal target architecture in a beautiful diagram and then attempting to migrate the real system to it in a single big bang effort. The diagram never survives contact with the reality of a decade old codebase.
Fix: The strangler fig. Always. One slice at a time. The architecture diagram is a target, not a plan. The plan is the incremental migration path.
Fitness functions as theater. Writing fitness functions that check obvious things that no one would ever violate, or that check properties of the code rather than properties of the running system. An import rule that says "do not import from another module" is valuable. A fitness function that checks that a file is named correctly is noise.
Fix: A fitness function should check a property that has actually been violated in the past, or that you have a specific reason to believe could be violated in the future under pressure. If you cannot imagine a scenario where the function would fail, it is probably not checking a real constraint.
Ignoring Conway's Law. Designing a modular architecture without designing the corresponding team structure, then wondering why the module boundaries keep getting violated. Boundaries that are not enforced by team ownership and incentives will erode under the pressure of delivery deadlines.
Fix: For every major architectural boundary, name the team that owns each side. Make the ownership explicit in the ADR. Review it at the regular architecture cadence.
Treating all migration steps as equal urgency. Not every step on the migration path needs to happen now. Prematurely extracting services or introducing event sourcing before the team has the operational maturity to manage them will create more problems than it solves.
Fix: Use the trigger signal discipline. Each migration step is justified by a specific observable condition. Do not take the step before the trigger fires.
Skipping the ADR. Making a significant architectural decision in a Slack thread or a verbal conversation, with no written record. Eighteen months later, no one remembers why the system is structured the way it is, and the next architect makes the same mistake the previous one avoided.
Fix: Any decision that would take more than a sprint to reverse is worth an ADR. The ADR does not need to be long; it needs to be written down and stored where future engineers can find it.

Terms Used.
Big ball of mud: A system with no discernible architecture, any part of the code can call any other part, boundaries are implicit or absent, and global context is required to understand any change.
Strangler fig pattern: An incremental migration strategy in which new behavior is built around the legacy system behind a facade, traffic is redirected slice by slice to the new implementation, and the legacy code is deleted when it is no longer called.
Evolutionary architecture: An architecture designed to change, characterized by explicit fitness functions that enforce desired structural properties automatically over time.
Fitness function: An automated check that measures whether a specific architectural property is intact. Runs in CI or as a scheduled test. Analogous to a unit test, but for architectural constraints rather than business logic.
Architecture Decision Record (ADR): A short document stored in the repository that captures the context, options considered, decision made, and consequences of a single architectural choice.
Conway's Law: The empirical observation that a system's architecture tends to mirror the communication structure of the organization that built it.
Inverse Conway maneuver: The deliberate strategy of designing the team structure to mirror the desired target architecture, so that the architecture will evolve to match.
Team Topology: A framework (Skelton and Pais) that categorizes teams as stream aligned, platform, enabling, or complicated subsystem, and prescribes interaction modes between them to minimize cognitive load.
Modular monolith: A monolithic deployment in which the codebase is divided into modules with explicit, enforced interfaces and (ideally) per module data ownership. A pragmatic intermediate between the ball of mud and microservices.
Distributed monolith: The antipattern of extracting a ball of mud into services without first cleaning up the coupling, resulting in services that are tightly coupled to each other and must be deployed in coordination.
Blast radius: The scope of impact if an architectural decision proves wrong, or if a component fails. A key input to how much rigor a decision deserves.
Reversibility: The ease with which an architectural decision can be undone. One way door decisions are expensive to reverse and deserve more up front analysis.
Resume driven architecture (RDA): The antipattern of adopting a technology or style for career reasons rather than because it solves a real problem.
Cargo cult architecture: Copying the architecture of an admired organization without understanding the specific constraints that made that architecture appropriate for them.
Trigger signal: A specific, measurable observable condition that justifies taking the next migration step. Makes the decision to migrate objective rather than taste driven.
Strangler facade: The proxy layer placed in front of a legacy system during a strangler fig migration. All traffic enters through the facade, which routes some slices to the new implementation and the rest to the legacy system.
Domain event: A record of something that happened in the domain, used as the unit of communication in event driven architectures. Named in past tense (OrderPlaced, PaymentFailed).
Hexagonal architecture (ports and adapters): An architectural style in which the application core is isolated from the outside world by ports (interfaces) and adapters (concrete implementations). Neither the database nor the HTTP layer is visible to the core domain logic.
CQRS (Command Query Responsibility Segregation): Separating the write model (commands that change state) from the read model (queries that return data). Allows each to be optimized independently.
Event sourcing: Persisting the state of a system as an append only log of domain events, from which the current state is derived by replaying. Provides a complete audit trail and enables time travel queries.
Pipes and filters: An architectural style in which data flows through a sequence of processing steps (filters), each connected by channels (pipes). Naturally compositional and easy to test in isolation.
Serverless / FaaS: A deployment model in which individual functions are deployed and invoked on demand, with the platform handling provisioning, scaling, and billing per invocation.

Going Deeper.

Practice before you stop.

Read and implement:
Read Building Evolutionary Architectures by Ford, Parsons, and Kua. Do not just read, pick one fitness function from your current project and implement it in CI before you put the book down.
Read Team Topologies by Skelton and Pais. Draw your current team structure. Draw your current architecture. Compare them. The gaps are your risk surface.
Read Michael Nygard's original ADR post and then write three ADRs for decisions already made in a system you work on. The act of writing them retroactively will teach you what information future engineers will need.
Study the strangler fig pattern in Martin Fowler's catalog (martinfowler.com/bliki/StranglerFigApplication.html). Then find one thing in a system you work on that could be strangled and sketch the migration.

Practice producing the artifact:
Take a system you know well, ideally one with some accumulated messiness, and produce the full phased evolution plan described in the Produce the Artifact section. Write it in a document, not just in your head. Show it to a senior engineer and ask them to challenge the trigger signals and fitness functions.

Develop your intuition for when to stop:
The hardest judgment at this rung is knowing which stage on the migration path is the right stopping point for a given system. Practice by reading architecture post mortems, both "we migrated to microservices and regretted it" and "we stayed with a monolith and regretted it." Stack Overflow Engineering Blog, Shopify Engineering, and the USENIX/ACM digital libraries are good sources. The pattern you are looking for: what were the specific conditions under which each choice became the wrong one?

You are now your own coach.

You have covered the full arc: from the first principles of layering, through the flexibility of hexagonal design, through the isolation of service boundaries, through the asynchrony of event driven systems, through the read/write separation of CQRS and the auditability of event sourcing, and finally to the master level skill of knowing when and how to combine, evolve, and migrate between all of these.

There is no Rung 11. What comes next is not a higher rung, it is a wider field. You will encounter systems where the right answer is not on any rung of this ladder, and you will have to construct the answer from first principles. You will encounter organizational constraints that make the technically correct choice impossible and force you to find the best solution within real constraints. You will encounter legacy systems where the strangler fig is the only path and the facade itself is a multi year project.

The practice that makes a master is not reading more architecture books. It is building the habit of explicit reasoning, naming the style, naming the pain, naming the trigger, naming the fitness function, writing the ADR, every time you make a significant choice. And then revisiting those records, honestly, six months later, to ask: was I right? What did I miss? What would I tell myself if I were starting this decision over?

The engineers who grow beyond master level are the ones who treat their own past decisions as data. Not as things to be defended, but as experiments whose results are now available. Your architecture decisions are a corpus of evidence about your own judgment. Read that corpus critically. The patterns you find there, the assumptions you consistently get right, the constraints you consistently underestimate, are the private curriculum of your continued growth.

Build systems that are honest about what they are. Migrate them when the evidence is clear. Document why. And keep reading the evidence.


Part 15. Debug.

Backend Architecture Patterns: Debugging at Staff Level.
Debugging here does not mean chasing a null pointer, it means diagnosing when the architecture itself is failing: boundaries eroding, distribution biting back, consistency windows leaking, and the wrong style quietly strangling a system. This is the playbook for cornering those failures.

Most debugging guides teach you to find the broken line. At the architectural layer the broken line is often correct, the fault lives in the shape of the system, in a boundary that was drawn wrong or has since dissolved, in an assumption about consistency or ordering that the design silently violated. These bugs don't sit in one file. They live in the gaps between components, which is precisely why they are the hardest to see and the most expensive to fix. A staff engineer debugging architecture is doing something closer to detective work than to stepping through code: reconstructing a causal chain that no single stack trace can show you, across boundaries that were built to hide each other's internals.

The instruments this playbook assumes, tracing, correlation IDs, dependency graphs, broker dashboards, are covered in tools.md. If they aren't already installed, that is your first finding: you cannot debug distributed behavior you never instrumented, and the incident is not the time to add them.

How this layer fails.

Architectural failures are not random. They fall into recognizable families, each tied to a rung of the concepts ladder:
Boundary erosion. A module boundary or layer rule that was clean at design time has been quietly bypassed, a direct reach into another module's internals, an upward dependency, a database entity that leaked into a view. The symptom is not a crash; it is that changes which should be isolated keep rippling outward. The big ball of mud is boundary erosion in its terminal stage.
Distribution failure modes. The moment you crossed the network you inherited a new physics: partial failure (some services up, some down), network partitions, timeouts, retries amplifying load, and cascading failure where one slow service backs up its callers until the whole system stalls. These do not exist in a monolith and cannot be reasoned about with monolith intuitions.
Consistency and ordering bugs. In event driven and CQRS systems, the truth is temporarily different in different places. Bugs appear as stale reads, out of order events, duplicate processing (from at least once delivery), and the dual write gap where a database commit succeeded but its event was never published.
Coupling that reintroduces itself. You distributed to decouple, but synchronous service to service calls put the coupling back at the network layer, now service A is down whenever B is down, except it is worse than a monolith because the failure is intermittent and remote instead of a clean in process exception.
Style fit failures. The architecture is doing exactly what it was designed to do, and that is the bug, serverless cold starts killing a latency sensitive path, event sourcing drowning a team that only ever needed a CRUD table, microservices imposing their operational tax on a three person team that never needed independent deploys. The code is fine; the choice was wrong.
Emergent topology surprises. The runtime call graph does not match the diagram. A service call hidden inside a loop, a fan out nobody designed, an accidental cycle between two services that makes them un deployable independently. Nobody wrote this shape; it emerged.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or hands you the context the next step needs. Do them in this sequence, and resist the pull to start guessing.

First: establish blast radius and recent change. Before touching a trace, answer two questions, how much is broken (one endpoint, one service, one tenant, everything?) and what changed (a deploy, a config flip, a traffic spike, a dependency's incident?). The overwhelming majority of architectural incidents are change triggered. Correlating the failure's start time against your deploy and config timeline is the single highest yield move you can make, and it takes sixty seconds. A failure that began at the exact minute of a deploy has told you where to look.

Second: locate the boundary the failure crosses. Architectural bugs live between components, so your job is to find which seam. Pull the distributed trace for a failing request and read the waterfall: where does the causal chain break, slow down, or error? The span that fails, or the gap where the trace goes dark, names the boundary. This is why tracing is first among the distributed tools: it converts "something is wrong out there" into "the fault is at this edge."

Third: read the vital sign for that boundary's style. Now that you know which seam, read its characteristic metric. If it is a synchronous call, look at latency and error rate at that hop. If it crosses a broker, look at consumer lag and DLQ depth, a widening lag is the consistency bug, made visible. If it is a database boundary, look at connection pool saturation and lock contention. The vital sign for the specific style tells you whether the boundary is failing (errors), saturating (latency/lag climbing), or lying (metrics green but data wrong, the hardest case, which sends you to semantics).

Why this order: blast radius plus recent change scopes the search space before you spend effort; tracing localizes to a boundary before you drown in per service logs; the style specific vital sign diagnoses how that boundary is failing before you form a hypothesis. Skip step one and you debug the whole system at once. Skip step two and you read the wrong service's logs for an hour. Skip step three and you fix the symptom at the wrong layer.

Localizing the fault, cutting the search space in half.

The distributed layer punishes linear searching. You need to bisect, and the bisections here are specific to architecture.

Bisect the request path, not the code. In a monolith you bisect by commenting out code; across services you bisect by hop. Take the failing request's trace and ask: is the fault upstream or downstream of the midpoint of the call chain? A trace that is healthy through service C and broken at D has just halved your suspects. Then bisect within D's own downstream calls. You are doing binary search over the topology, and the trace waterfall is your ordered array.

Bisect by time against the change log. If the failure is new, you don't need to understand the whole system, you need to find what changed when it started. Line up the failure's onset against deploys, feature flag flips, config changes, and dependency incidents. Bisect that timeline: was the system healthy at the deploy before? This converts an open ended architectural investigation into a git bisect shaped problem over your release history.

Bisect sync vs async. In a hybrid system, first determine whether the fault is on a synchronous path (request blocking, shows up immediately as a slow or failed response) or an asynchronous one (event driven, shows up as data that is eventually wrong or never updated). These two halves are debugged with entirely different instruments, tracing and latency for sync, broker lag and consumer logs for async, so deciding which half you're in first stops you using the wrong toolset.

Bisect the data flow for consistency bugs. When a read is stale or wrong, walk the write to read path backward: was the write committed? Was the event published (or lost to a dual write gap)? Was it consumed? Was the projection updated? Each of those four is a checkpoint; find the last point where the data was correct and the first where it was wrong, and the bug is in the segment between them.

Shrink the boundary set with the dependency graph. For "changes keep rippling" bugs, the dependency graph analyzer draws you the exact set of edges into the component that keeps breaking. You don't have to audit the whole codebase, only the modules with an edge into the blast zone can be causing the ripple.

The hard bugs.

These are the classics, the ones that eat days. Each has a signature and a way a staff engineer corners it.

The dual write ghost (lost event). A write commits to the database, but the event announcing it never reaches the broker, the process crashed between the two, or the publish failed after the commit. The downstream world never learns the change happened. It is a nightmare because it leaves no trace: the database is correct, the broker shows nothing wrong (the message simply never existed), and the only symptom is a downstream state that is permanently, silently out of sync. You corner it by not debugging it reactively at all, you look for whether the outbox pattern is in place, because the outbox is the structural fix that makes this class of bug impossible. If it isn't, the ghost is your root cause until proven otherwise, and reconciliation (comparing source of truth against downstream projections) is how you both find the divergence and measure how long it's been happening.

Duplicate processing under at least once delivery. A consumer processes the same event twice, a redelivery after a timeout, a rebalance, a retry, and the effect is not idempotent: a customer charged twice, a counter double incremented. It is a heisenbug because it only fires under the specific timing of a redelivery, so it passes every test and appears "randomly" in production. You corner it by checking the consumer for an idempotency key or dedup guard; its absence is the smoking gun, and the DLQ/redelivery metrics tell you how often delivery is actually happening more than once.

The cascading failure / retry storm. One downstream service slows down; its callers' requests pile up waiting; the callers' thread pools or connection pools exhaust; their callers back up; retries pile more load onto the already struggling service, accelerating its death. The whole system falls over, and the service everyone blames, the one showing the most errors, is often the victim at the top of the pile, not the culprit at the bottom. You corner it by reading the trace for where latency first began to climb, which points at the originating slow dependency beneath the noise, and by checking whether retries have backoff and whether resilience patterns (circuit breakers, bulkheads, timeouts) were in place to contain it.

The prod only ordering bug. Events that arrive in the "right" order in every test arrive out of order in production because of partitioning, parallel consumers, or network timing, and a consumer that assumed ordering does the wrong thing (applies an update before the create it depends on). It is a classic prod only heisenbug: single partition dev never reproduces it. You corner it by asking whether the consumer requires ordering and whether the broker actually guarantees it for the relevant key (ordering is usually only guaranteed within a partition, and only if related events share a partition key). The mismatch between assumed and guaranteed ordering is the bug.

Boundary erosion (the slow rot). Not a single incident but a trend: over months, changes that should be local keep causing distant breakage, velocity drops, and every estimate grows. The dependency graph analyzer's cycle detector and cross boundary edge count expose it, you are looking for the edges that violate the dependency rule and the cycles that mean two "separate" modules are secretly one. You corner it not with a debugger but with a fitness function that first stops the rot from worsening (the ratchet), then guides the incremental untangling.

False trails.

These symptoms reliably point people at the wrong cause. Knowing them saves the hours everyone else loses.
The service with the most errors is the root cause. Usually false. In a cascading failure, the loudest service is the victim, errors bloom at the top of the pileup while the actual culprit, a slow dependency at the bottom, may be showing merely elevated latency and no errors at all. Chase latency onset, not error volume.
"It's a database problem." The database is the universal scapegoat because everything touches it, so it shows symptoms of everyone's problems. High DB load is often an effect, a retry storm hammering it, an N+1 introduced three services away, a missing cache. Confirm the database is the cause and not just the place where an upstream architectural fault becomes visible.
"It works in staging, so the code is fine." For architectural bugs this is nearly worthless. Cold starts, consumer rebalances, partition crossing event order, connection pool exhaustion, and cascading failure are all scale and timing phenomena that staging's single partition, low traffic, and warm instances never reproduce. Staging passing tells you the logic is fine; it tells you almost nothing about the architecture under load.
"The event was published, so the consumer must be broken." Not necessarily, check whether it was published and delivered in the expected order, and whether this consumer is the one falling behind (lag) versus applying it wrong (semantics). "Published" and "correctly processed" are separated by several failure points.
The recent deploy is innocent because "it was just a config change." Config and feature flag flips cause as many architectural incidents as code deploys and are twice as easy to overlook because they don't show in the commit log. Treat every timeline change, config, flags, infra, dependency versions, as a suspect, not just code.
Adding more retries will fix the flakiness. Often it makes it catastrophically worse: retries without backoff are the fuel of a retry storm. A symptom that "retrying helps a little" can be luring you toward the change that turns a brownout into a full outage.

When to stop debugging.

The staff level discipline is knowing that root cause is not the priority during an incident, restoring service is. Root causing a live distributed failure while users suffer is a junior instinct dressed up as rigor. Here is the judgment.

Mitigate or roll back first when the failure is change correlated and user facing. If the failure began at a deploy or config flip, you do not need to understand why before you act, you roll back or flip the flag, restore service, and root cause afterward from the preserved evidence. Reversibility is exactly why you value it (Rung 10): a fast, safe rollback buys you the right to debug calmly instead of under fire. The instinct to "just find the bug first" while the system bleeds is the instinct to resist.

Stabilize before root causing when the system is actively cascading. In a retry storm or cascading failure, the priority is to break the cascade, shed load, trip a circuit breaker, scale the drowning dependency, pause the offending consumer, then investigate. A system in cascade gives you noisy, misleading signals anyway (everything looks broken), so stabilizing also improves your evidence.

But preserve evidence while you stabilize, this is the part juniors skip. Before you roll back, roll a pod, or clear a queue: capture the traces of failing requests, snapshot the broker state (lag, DLQ contents), grab the logs for the affected window, and note the exact timeline. A DLQ you drain to restore service is evidence you just destroyed; copy the poison messages somewhere first. The goal is to stop the bleeding and keep the crime scene, so the post incident root cause has something to work from. Mitigating without preserving evidence means you will very likely be back here next week, debugging the same bug from scratch because you erased its footprints to make the pain stop.

Know when the bug is the architecture, not a defect. Sometimes the honest finding is that the system is behaving exactly as designed and the design is the fault, the wrong style for the load, a boundary that should never have crossed the network, an event sourced aggregate that a team can't operate. No amount of debugging fixes a fit problem. At that point you stop debugging, write the ADR that names the mismatch, and treat it as a migration, a strangler fig away from the ill fitting style, rather than a bug hunt.

See also.
tools.md, the instrument panel this playbook assumes is already installed
concepts.md, the ten rung ladder every failure family maps back to
resilience failure handling, circuit breakers, bulkheads, and taming cascading failure
distributed systems, partial failure, ordering, and consistency from first principles
incident response, the mitigate first, preserve evidence discipline in full


Part 16. Tools.

Backend Architecture Patterns: Tools.
The staff engineer's instrument panel for backend architecture, the concrete instruments you use to see structure, enforce boundaries, observe distributed behavior, and record the decisions that got you here.

Architecture is not a thing you can point at. It is the shape of dependencies, the placement of boundaries, and the flow of messages, all of which are invisible until you instrument them. The mistake juniors make is treating architecture as a diagram drawn once and forgotten. Staff engineers treat it as a measured, enforced, and observable property of a running system. The tools below are how you make the invisible visible. None of them are optional at scale; the only question is whether you install them before the pain or after.

A note before the panel: this domain spans the whole ladder in concepts.md, from the big ball of mud to event sourcing. Some instruments (dependency analyzers, ADRs) apply everywhere. Others (distributed tracing, broker consumer lag dashboards) only earn their keep once you have crossed the network. Reach for what the current rung actually needs, instrumenting a well structured monolith as if it were a service mesh is its own anti pattern.

The toolbox at a glance.

Core tools, deeply.

Dependency graph analyzer.

What it is. A tool that parses your codebase and produces the directed graph of who imports whom, at the package, module, or component level. Examples span the ecosystem: dependency cruiser and madge in JavaScript, import linter in Python, ArchUnit and jdepend in the JVM world, NetArchTest in.NET, go cleanarch and the standard graph in Go. Many IDEs render a dependency matrix natively.

How a staff engineer actually uses it. The tutorial usage is "look at a pretty graph." The staff usage is trend and enforcement. You do not care what the graph looks like today; you care about its derivative, is coupling increasing release over release? You capture the number of cross boundary edges as a metric and watch it climb. A single upward pointing dependency in a layered design, or a single reach into another module's internals in a modular monolith, is not a code review nit, it is the first crack of a boundary that will be load bearing in six months. You use the analyzer to find the cycles especially: a dependency cycle between two modules means they are secretly one module, and no amount of folder structure will save you when you try to extract one.

One power move. Feed the analyzer's output into a graph cycle detector and fail CI on any new cycle. Not all cycles, that would drown you in legacy debt, but any cycle that did not exist on the base branch. This turns "we should really clean up our dependencies someday" into "you cannot merge the thing that would have made it worse."

Blind spot. It sees static imports only. It is blind to coupling that travels through runtime wiring, a shared database table two modules both read, an event that one service emits and another silently depends on, a config flag that couples deploy order. The most dangerous coupling in a distributed system is exactly the kind a static analyzer cannot see. It also cannot tell you whether a dependency is appropriate, it reports structure, not intent. A dependency pointing the "right" way can still be a design mistake.

Architecture fitness functions.

What it is. An automated test that asserts an architectural property and fails the build when the property is violated. The canonical form is ArchUnit (JVM) and its ports (ArchUnitNET, PHPArkitect, Python's import linter contracts, ESLint boundary plugins): tests that say "nothing in the domain package may import anything in the infrastructure package," or "controllers may not call repositories directly." Fitness functions generalize beyond dependencies, a latency budget assertion in a load test is a fitness function; a check that no service shares another's database is a fitness function.

How a staff engineer actually uses it. The insight from Rung 10 is that an unenforced boundary is just a folder. A fitness function is how a boundary stops being aspirational. The staff move is to write the fitness function at the same moment you draw the boundary, not after it has already eroded. When you carve a module, the very first commit includes the test that forbids other modules from reaching into its internals. You are encoding the architecture decision as an executable, so that the next engineer, who has never read your design doc, is stopped by a red build instead of a stern comment.

One power move. Write a fitness function that permits the current known violations via an explicit, dated allow list, then forbid all new ones. This is the "ratchet": you inherit a mud codebase, you cannot fix it all today, but you can guarantee it never gets worse, and every allow listed exception is now a visible, countable piece of debt with a name attached.

Blind spot. A fitness function only checks the properties you thought to assert. It gives false confidence: a green suite means "the rules I wrote are satisfied," not "the architecture is sound." It cannot catch the boundary you should have drawn but didn't, and it cannot judge whether a rule still makes sense. Fitness functions also tend to check structure over behavior, they will happily pass a system where every dependency points inward but the domain model is anemic and all the real logic leaked into services.

Architecture Decision Records (ADRs).

What it is. A short, immutable, numbered document capturing one decision: the context and constraints in force, the options considered, the choice made, and the consequences accepted. ADRs live in the repo next to the code, in version control, so they evolve with the system rather than rotting in a wiki.

How a staff engineer actually uses it. The junior reads an ADR as documentation. The staff engineer uses it as a reversibility ledger. The most valuable line in any ADR is the one recording the constraint that forced the decision, "we chose synchronous calls because we had no broker and a two week deadline." Two years later, when someone asks "why is this synchronous, it should obviously be an event," the ADR answers instantly: the constraint was time and infrastructure, both of which may now have changed. ADRs turn architecture from folklore into an auditable trail. You write them not to justify yourself but to free your successor, including your future self, to revisit a choice knowing exactly which assumptions it rested on. See the sibling design docs adrs guide for the craft of writing them well.

One power move. When you reject a tempting pattern, you decided not to go microservices, not to add CQRS, write the ADR anyway. The "we deliberately stayed a modular monolith because our real constraint was team size, not scale" record is worth ten times its weight, because it preempts the resume driven re litigation of a settled question every time a new engineer arrives excited about services.

Blind spot. An ADR records what you believed at decision time. It cannot tell you the belief has expired. Nothing in the tool alerts you when a constraint dissolves; a superseding ADR only gets written if a human notices. ADRs also capture intent, not reality, a decision recorded and then quietly not implemented looks identical on paper to one that was honored.

Distributed tracing.

What it is. Instrumentation (OpenTelemetry is the vendor neutral standard, with backends like Jaeger, Zipkin, Tempo, or a commercial APM) that stitches together the spans of a single logical request as it hops across processes, threads, and async boundaries, giving you one waterfall view of where the request went and how long each leg took.

How a staff engineer actually uses it. In a monolith you have a stack trace; the instant you cross the network, the stack trace ends at the process boundary and the causal chain vanishes into other people's logs. Tracing is how you get the stack trace back for a distributed system. The staff usage is not "find the slow endpoint", it is understanding the true call graph, which almost never matches the architecture diagram. You will discover the fan out you didn't know about: one user request quietly triggering forty downstream calls because someone put a service call inside a loop three services deep. Tracing is the only tool that reveals emergent topology, the shape the system actually has at runtime, as opposed to the shape you designed.

One power move. Propagate a single correlation/trace ID from the very edge (the load balancer or API gateway) through every synchronous call and into every event you publish, carrying it in message headers so an async consumer three hops later still logs the originating request's ID. This bridges the gap tracing normally can't cross, the temporal decoupling of event driven flows, and lets you reconstruct a causal chain that spans both synchronous and asynchronous boundaries.

Blind spot. Tracing shows you what happened, not what should have happened. A perfectly traced request can still be architecturally wrong. It is also sampled, to control cost you usually trace a fraction of requests, so the one pathological request that caused the incident may not have been captured. And tracing across async/event boundaries only works if every producer and consumer cooperates in propagating context; one uninstrumented hop and the trace goes dark.

Message broker observability.

What it is. The dashboards and metrics around your broker (Kafka, RabbitMQ, SNS/SQS, Pub/Sub): consumer lag (how far behind real time each consumer group is), dead letter queue depth, publish and consume throughput, partition distribution, and redelivery counts.

How a staff engineer actually uses it. In an event driven system, consumer lag is your primary vital sign, it is the async equivalent of a synchronous system's latency. A growing lag means a downstream consumer is falling behind, which means the eventual consistency window is widening in real time and users are increasingly seeing stale data. The staff engineer watches lag the way an SRE watches error rate. Dead letter queue depth is the second vital: a DLQ filling up means messages are failing repeatedly, which in an at least once system usually points at a non idempotent consumer or a poison message that will re fail forever.

One power move. Alert on the rate of change of consumer lag, not just its absolute value. A steady lag of ten thousand messages might be fine for a batch consumer; a lag climbing by a thousand per second on a consumer that was at zero a minute ago is an incident in progress, and the derivative catches it a full outage earlier than a static threshold would.

Blind spot. Broker metrics tell you messages are moving, not that they are correct. A consumer can happily process every event, keep lag at zero, and be silently applying them wrong, dropping fields, double counting, violating an invariant. The broker cannot see semantics. It also cannot see the dual write gap: an event that was never published because the producer's transaction committed and then the publish failed leaves no trace at all in broker metrics, because from the broker's perspective it simply never existed.

Choosing under pressure.

You rarely have time to reach for everything. Here is what to grab first in the situations that actually recur.
"The codebase is turning to mud, everything breaks everything." Reach for the dependency graph analyzer first, and specifically its cycle detector. Mud is coupling made concrete, and the analyzer draws you the exact map of which boundaries are already gone. Then install a fitness function ratchet so it stops getting worse while you decide what to fix. Diagrams and ADRs come after you can see the shape.
"A request is slow / failing somewhere across our services and nobody knows where." Reach for distributed tracing first, it is the only tool that reconstructs the cross process causal chain. If tracing is sampled and missed the request, fall back to correlation IDs in structured logs to stitch the chain by hand. Do not start reading individual service logs in isolation; that is the trap that burns the first hour of every distributed incident.
"We're about to extract a service (or split a module)." Reach for the dependency graph analyzer to confirm the boundary is actually clean (no cycles across it), contract tests to pin the API so consumers don't break, and a load test to verify the boundary holds under real traffic before you commit to the network hop. Write the ADR capturing why you're extracting, the specific constraint from Rung 6 that justified buying the operational tax.
"Users are seeing stale or inconsistent data in an event driven system." Reach for broker observability first, check consumer lag (widening consistency window) and DLQ depth (failing consumers). If lag is zero and messages are flowing, the bug is semantic (a consumer applying events wrong, or a missing event from a dual write gap), and you escalate to tracing plus the debugging playbook.

Setup that pays rent.

The defining staff move in this domain is this: the incident is not the time to add the instrument. You cannot install distributed tracing while a distributed request is failing; you cannot reconstruct a causal chain from logs that never carried a correlation ID. Everything below must exist before you need it, because each one is useless retroactively.

Correlation IDs from day one of the second deployable. The moment you have more than one process, generate a request ID at the edge and thread it through every call and every message header. Retrofitting this during an incident is impossible, the requests you need to trace have already happened without IDs. This is the single cheapest, highest leverage thing you can instrument, and it costs almost nothing to add early.

Tracing wired in before you distribute. Adopt OpenTelemetry instrumentation as part of the same change that introduces the first network hop, not as a follow up ticket. The follow up ticket never ships until the first outage, and the first outage is exactly when you needed the trace.

Fitness functions written with the boundary, not after it. Every time you draw a boundary that matters, a layer rule, a module wall, a "no shared database" invariant, commit the test that enforces it in the same PR. A boundary defended only by good intentions and code review has a half life measured in weeks.

ADRs as a standing habit, not a heroic effort. Keep the template trivial and the barrier low, so writing one is a five minute reflex on every hard to reverse decision. The value compounds silently: you won't feel the payoff until the day someone asks "why is this like this," and the answer is one file away instead of lost with the engineer who left.

Broker dashboards and lag alerts provisioned with the first consumer. Consumer lag and DLQ alerts should exist before the first event flows in production. A DLQ with no alert is a silent graveyard where failed messages, and the correctness bugs they represent, accumulate invisibly until a customer notices.

Structured logging over string logging, everywhere. Logs you can query by field (service, request ID, event type) are an instrument; logs you can only grep are archaeology. Structured logging is nearly free to adopt early and brutally expensive to retrofit across a fleet of services mid incident.

See also.
concepts.md, the ten rung ladder these tools serve
debug.md, the staff level debugging playbook that puts these instruments to work
design docs adrs, the craft of the decision records referenced above
distributed systems, the failure theory behind the distributed instruments
observability, tracing, metrics, and structured logging in depth


Part 17. Dictionary.

Backend Architecture Patterns, From Monolith to Event Driven, Dictionary.

Plain English definitions for every term a learner meets across the ten rungs of the Backend Architecture Patterns guide, ordered alphabetically within thematic groups.

A.

Accidental complexity, Complexity introduced by the tools, languages, frameworks, or decisions a team makes, rather than by the problem itself. Unlike essential complexity, accidental complexity can be reduced by better choices. (Contrast: essential complexity.)

ACID transactions, A database guarantee: Atomicity (all or nothing), Consistency (invariants hold), Isolation (concurrent transactions don't interfere), Durability (committed data survives crashes). A single database monolith can wrap a full business operation in one ACID transaction; distributed systems must give this up or approximate it.

Architecture Decision Record (ADR), A short document that captures a single architectural decision: the context, the options considered, the choice made, and the consequences. ADRs build a durable log of why the system looks the way it does, which is invaluable when the team changes.

At least once delivery, A message broker guarantee that every message will be delivered to consumers at least one time, but possibly more than once if a failure occurs before acknowledgment. Consumers must be idempotent to handle duplicates safely. (See also: idempotent consumer.)

Audit trail, A complete, immutable record of every change that occurred in a system and when. Event sourcing produces an audit trail automatically because the event log is the source of truth.

B.

Backend as a Service (BaaS), A cloud offering that replaces a custom built backend with managed hosted services for common concerns (auth, database, file storage, push notifications). Typically paired with FaaS for custom logic. Firebase and Supabase are common examples.

Big Ball of Mud, A system with no recognizable structure: dependencies run in every direction, business logic is scattered everywhere, and no one can change one part without breaking another. The most common pattern in long lived systems that grew without deliberate architecture.

Blast radius, The scope of harm caused when a component fails or a bad deployment goes out. Good architecture minimizes blast radius so that a failure in one module or service does not take down the whole system. (Covered in depth in the tradeoffs guide.)

Bounded context, A boundary within which a particular domain model is internally consistent and the same words mean the same things. A concept from Domain Driven Design; in a modular monolith or microservices architecture, a module or service typically maps to one bounded context. (See the DDD guide for full treatment.)

Business layer, The middle layer in a layered architecture that contains domain logic, rules, and workflows. It sits between the presentation layer (above) and the data access layer (below) and should have no knowledge of HTTP, SQL, or any specific I/O technology.

C.

Cargo cult architecture, Adopting an architectural style (microservices, event sourcing, CQRS) because it is fashionable or because a famous company uses it, without understanding whether it solves an actual problem in your context. A leading cause of unnecessary operational pain.

Choreography, An event driven coordination style where each service reacts to events published by other services and decides independently what to do next. There is no central coordinator; the workflow emerges from the sum of reactions. (Contrast: orchestration.)

Clean Architecture, An architecture style by Robert Martin (Uncle Bob) that organizes code in concentric rings: Entities at the center, then Use Cases, then Interface Adapters, then Frameworks and Drivers at the outermost ring. The Dependency Rule states that source code dependencies must point inward only. Functionally equivalent to hexagonal and onion architecture.

Cold start, The latency penalty a FaaS function pays when it is invoked for the first time or after having been idle long enough for the runtime to be torn down. The platform must spin up a new container or execution environment before running your code. A significant concern for latency sensitive APIs.

Command, In CQRS and event driven architecture, an instruction to the system to do something (create an order, cancel a subscription). A command may succeed or fail and typically targets a specific handler. (Contrast: event, query.)

Command Query Responsibility Segregation (CQRS), An architectural pattern that uses separate models for reads (queries) and writes (commands). The write model handles state changes; the read model (often a denormalized projection) is optimized for query performance. CQRS and event sourcing are complementary but independent choices.

Concentric layers, The visual metaphor for Clean and Onion architectures: the most stable, framework free domain code sits at the center; the most volatile infrastructure code sits at the outer edge. Dependencies always point inward, toward the center.

Conway's Law, The observation (Mel Conway, 1967) that organizations design systems that mirror their own communication structure. A corollary: if you want a microservices architecture, you need teams organized around the same service boundaries, or the architecture will drift back toward the team structure.

Coupling, The degree to which one component depends on the internals of another. Tight coupling means changing one component forces changes in others; loose coupling means components can evolve independently. Reducing coupling is a primary goal of almost every architectural pattern.

Cost of change, A measure of how much effort it takes to make a typical modification to a codebase. Well structured code has a low cost of change; a big ball of mud has a high one, because every change ripples unpredictably.

D.

Data access layer (DAL), The bottom layer in a layered architecture, responsible for all communication with persistent storage (SQL queries, ORM calls, file I/O). It exposes a clean interface to the business layer and hides the specifics of storage technology.

Data ownership per service, A microservices principle: each service is the single authoritative owner of its data and exposes that data only through its API. No other service may read or write the database directly. This enforces loose coupling but requires careful design of cross service queries.

Dependency Inversion Principle (DIP), One of the SOLID principles: high level modules should not depend on low level modules; both should depend on abstractions. In hexagonal/clean architecture this means the domain core depends on interfaces (ports), not on concrete infrastructure (adapters).

Dependency Rule, In Clean Architecture specifically, the rule that source code dependencies must point inward only, from outer rings toward the inner rings, never the reverse. This prevents infrastructure concerns from polluting the domain.

Deployment topology, The physical or cloud arrangement of how software is run: how many processes, on how many machines, behind what load balancers, in what regions. Distinct from internal code structure; a monolith and a microservices system can share deployment topologies, and vice versa.

Domain core, The innermost, framework free part of the codebase that contains business entities, rules, and use cases. In hexagonal/clean/onion architecture, the domain core has no dependency on databases, HTTP frameworks, or any external system.

Downward dependency rule, In layered architecture, the rule that each layer may only depend on the layer directly below it: presentation becomes business becomes data access. Skipping layers or reversing the direction creates a leaky layer.

Driven (secondary) adapter, In hexagonal architecture, an adapter that the application drives outward to interact with secondary systems like databases, email providers, or message queues. It implements a port interface defined by the domain core.

Driving (primary) adapter, In hexagonal architecture, an adapter that receives input from the outside world (an HTTP controller, a CLI handler, a test harness) and calls into the application through a port. Also called the left side or inbound adapter.

Dual write problem, The hazard that arises when a service must write to two systems (its database and a message broker) in a single operation. If the first write succeeds but the second fails, the systems fall out of sync. Solved by the outbox pattern.

E.

Enterprise Service Bus (ESB), The central integration hub in classic SOA: a single piece of middleware that routes messages between services and often applies transformations, enrichments, and routing logic. Criticized as a bottleneck and a place where business logic leaks into infrastructure ("smart pipes"). Microservices replaced ESBs with "dumb pipes" (simple brokers).

Essential complexity, Complexity inherent to the problem domain itself, which cannot be eliminated by better tools or design. All software must deal with some essential complexity; the goal of architecture is to contain it without piling on accidental complexity on top.

Event, A fact about something that already happened ("OrderPlaced", "PaymentFailed"). Events are immutable and past tense. In event driven architecture they decouple producers from consumers; in event sourcing they are the source of truth for state.

Event driven architecture (EDA), An architectural style where components communicate by publishing and reacting to events rather than calling each other directly. Enables temporal decoupling: the producer does not need the consumer to be running at the same moment.

Event schema versioning, The practice of managing changes to the structure of event payloads over time. Because events in an event store are immutable historical facts, adding, removing, or renaming fields requires a versioning strategy (envelope versioning, upcasting, or a schema registry) so old events remain readable.

Event sourcing, A persistence pattern in which the state of an entity is not stored directly, but derived by replaying a sequence of immutable domain events. The event log is the system of record; current state is a computed projection. Produces a natural audit trail and enables temporal queries.

Event store, The durable, append only log that holds all domain events in an event sourced system. Events are never updated or deleted; new events are always appended. The store must support ordered reads of all events for a given stream.

Eventual consistency, A consistency model where, after an update, all replicas or projections will converge to the same state eventually, but may be temporarily out of sync. Common in event driven and microservices systems. (Contrast with the strong consistency of ACID transactions.)

Evolutionary architecture, An approach to architecture that treats structure as something that must adapt over time, guided by fitness functions that verify architectural properties automatically. Coined by Neal Ford, Rebecca Parsons, and Patrick Kua.

F.

Fat controller anti pattern, A code smell in layered architecture where a presentation layer controller or handler grows to contain business logic that should live in the business layer. The controller "knows too much," making the logic hard to test and reuse.

Fitness function, An automated check that verifies an architectural property is still satisfied as the codebase evolves. Examples: a test that fails if any module imports across a boundary, a performance test that asserts a p99 latency, a dependency analysis that enforces the dependency rule. Fitness functions make architectural constraints enforceable.

Function as a Service (FaaS), A serverless compute model where a developer deploys individual functions that are invoked by events (HTTP requests, queue messages, scheduled triggers, storage events). The platform handles provisioning, scaling, and teardown. AWS Lambda, Google Cloud Functions, and Azure Functions are the dominant offerings.

G.

Granularity spectrum, The range of possible service sizes, from a coarse grained service covering a large business domain to a fine grained microservice handling a single narrow operation. Choosing the wrong granularity is one of the most common microservices mistakes; too fine produces too much network overhead and operational complexity.

H.

Hexagonal architecture, Also called "ports and adapters." An architecture style where the application core (domain) sits at the center and interacts with the outside world only through explicitly defined ports (interfaces). All external concerns (database, HTTP, messaging) are implemented as adapters that plug into those ports. Invented by Alistair Cockburn.

Hybrid architecture, A real world system that blends more than one architectural style. Most production systems are hybrids: a modular monolith with one or two extracted services, an event driven core with synchronous endpoints for reads, etc.

I.

Idempotent consumer, A message consumer designed so that processing the same message more than once produces the same result as processing it once. Required for correctness under at least once delivery. Common techniques: deduplicate by message ID, use conditional database upserts, or make side effects naturally idempotent.

In process call, A function or method call that stays within the same running process (no network hop, no serialization). Calls between modules in a monolith are in process; calls between services are not. In process calls are orders of magnitude faster and cannot produce partial failures due to network issues.

In process module communication, The way modules within a modular monolith talk to each other: by calling public APIs across module boundaries, entirely in memory. This is the key advantage over microservices, no network, no serialization, no distributed systems failure modes.

L.

Layered architecture, An architectural style that organizes code into horizontal layers (presentation, business, data access) with a strict top to bottom dependency rule. Each layer knows only about the layer beneath it.

Layers vs. tiers, Layers are a logical concept (how code is organized); tiers are a physical concept (how processes are deployed). A three layer application can be deployed as a single tier monolith or as a three tier distributed system. The confusion between these two axes is a common source of design errors.

Leaky layer, A layer that violates the downward dependency rule by exposing or depending on the concerns of the wrong layer, for example, a business layer that contains SQL, or a presentation layer that calls the database directly.

Load balancer, Infrastructure that distributes incoming traffic across multiple instances of a service. A stateless monolith can be scaled horizontally by running multiple replicas behind a load balancer, which requires externalizing all state (sessions, cache) so any replica can handle any request.

M.

Managed ephemeral runtime, The execution environment in serverless/FaaS: the cloud provider creates it on demand, runs your function, and can destroy it when idle. Developers do not provision or patch servers; the platform handles all lifecycle management.

Materialized view, A pre computed, stored result of a query that is updated as the underlying data changes. In CQRS, read side projections are often implemented as materialized views, optimized for specific query patterns without the overhead of joining normalized tables at query time.

Message broker, Middleware that receives messages from producers and delivers them to consumers, decoupling the two sides in time and space. Brokers provide durability, delivery guarantees, and fan out. Kafka, RabbitMQ, and AWS SQS/SNS are common examples.

Microservices, An architectural style where a system is composed of many small, independently deployable services, each owning its own data and communicating over the network (typically HTTP/REST or async messaging). Each service can be built, deployed, and scaled independently.

Modular monolith, A single deployable unit whose internal code is organized into strongly bounded modules with enforced public APIs and hidden internals. Combines the deployment simplicity of a monolith with the structural discipline of service oriented thinking. The recommended default before reaching for microservices.

Module, A logical unit of code with a clear responsibility, a stable public interface, and hidden internal implementation. In a modular monolith, modules are enforced by build tools or package structure so that cross module access can only happen through the declared API.

Module public API, The narrow, intentionally exposed surface of a module through which other modules may interact with it. Everything else inside the module is an implementation detail. Keeping the public API small reduces coupling.

Monolith, A system deployed as a single executable or process. The term describes a deployment topology, not an internal structure; a monolith can be beautifully structured or a big ball of mud. Monolith strengths include operational simplicity, whole codebase refactoring, no network failure modes, and atomic transactions.

N.

N tier architecture, The physical deployment of a layered application across multiple separate processes or machines (e.g., a web server tier, an application server tier, a database tier). N tier is a deployment style; layered architecture is the corresponding code organization style.

O.

Onion Architecture, An architecture style by Jeffrey Palermo similar to Clean and Hexagonal: concentric rings with the domain model at the center, domain services next, then application services, then the outer infrastructure ring. All dependencies point inward.

Operational tax, The ongoing cost of running and maintaining distributed services: container orchestration, service discovery, distributed tracing, monitoring, CI/CD pipelines per service, on call burden for network failures. This tax is the primary reason not to decompose prematurely.

Orchestration, A coordination style where a central orchestrator (a workflow engine or a dedicated service) directs each step in a multi service process, telling each participant what to do. Easier to reason about than choreography but creates a central coupling point. (Contrast: choreography.)

Outbox pattern, A solution to the dual write problem: instead of writing directly to a message broker, a service writes its messages into an "outbox" table in the same database transaction as its domain data. A separate relay process reads the outbox and forwards messages to the broker, guaranteeing eventual delivery without distributed coordination.

P.

Pay per use, The billing model for serverless/FaaS: you pay only for the compute time your functions actually consume, not for idle capacity. At low or bursty traffic this is very cost effective; at sustained high throughput, always on servers often become cheaper.

Pipeline / Pipes and Filters, An architectural style where data flows through a sequence of processing steps (filters) connected by channels (pipes). Each filter reads from its input pipe, transforms the data, and writes to its output pipe. Common in ETL, data processing, build systems, and stream processing.

Port, In hexagonal architecture, an interface defined by the domain core that describes how it needs to interact with the outside world. Driving ports are called by the outside world; driven ports are called by the domain core to reach outward. Adapters implement ports.

Ports and adapters, The alternative name for hexagonal architecture. Ports are the interfaces; adapters are the pluggable implementations that connect the domain to real infrastructure.

Presentation layer, The outermost layer in a layered architecture, responsible for handling user input and displaying output. In a web application this is typically the HTTP controllers or GraphQL resolvers. It should delegate all business logic to the business layer.

Publish/subscribe (pub/sub), A messaging pattern where producers publish events to a topic or channel, and multiple consumers subscribe independently. The producer has no knowledge of who is listening or how many consumers there are.

Q.

Query, In CQRS, a request for data that does not change state. Queries are handled by the read model, which is optimized for fast retrieval. (Contrast: command.)

R.

Read projection, A denormalized, query optimized view of data, built by consuming a stream of events or commands and projecting them into a shape convenient for a specific UI or API. In event sourcing + CQRS, projections are rebuilt by replaying events.

Resume driven architecture, Choosing technologies or patterns because they look impressive on a CV, not because they solve the actual problem. A close cousin of cargo cult architecture.

Reversibility, The property of an architectural decision that measures how easily it can be undone or changed later. Preferring more reversible decisions reduces risk. (Covered in depth in the tradeoffs guide.)

S.

Scale to zero, A FaaS property where no compute resources are consumed (and no cost is incurred) when a function has not been invoked recently. The platform tears down the runtime; the next invocation pays a cold start penalty to bring it back up.

Separation of concerns, The principle that different responsibilities should live in different places in a codebase, so that each concern can change independently. The foundation of every architectural pattern in this guide.

Service contract, In SOA and microservices, the publicly committed interface of a service: its API shape, message formats, SLAs, and versioning policy. Other services depend on the contract, not on internal implementation details.

Service orientation, A design philosophy (underlying SOA and microservices) that structures systems as a collection of services with defined contracts, discoverable interfaces, and loose coupling. Services communicate over standard protocols.

Serverless, A cloud execution model where the developer writes functions or application code and the provider manages all server infrastructure, scaling, and runtime lifecycle. The term is slightly misleading, servers exist, but the developer does not manage them.

Single deployable unit, The defining characteristic of a monolith: the entire application is packaged and deployed as one artifact (a JAR, a binary, a container image). All code runs in a single process.

Smart pipes vs. dumb pipes, A design axis for inter service communication. ESB style SOA used "smart pipes" (the middleware transformed, routed, and enriched messages). Microservices prefers "dumb pipes" (brokers that simply transport bytes) and "smart endpoints" (services contain the logic).

Snapshot, In event sourcing, a periodic checkpoint that captures the current projected state of an entity so that replaying the entire event history from the beginning is not required on every load. Snapshots are a performance optimization, not a replacement for the event log.

SOA (Service Oriented Architecture), An enterprise architectural style from the 2000s that organized systems as loosely coupled services communicating over standard protocols, often mediated by an ESB. Microservices is a more fine grained, decentralized evolution of SOA.

Stateless replicas, Multiple identical copies of an application that hold no local state between requests. Any replica can handle any request, making horizontal scaling (adding more replicas behind a load balancer) straightforward. Statelessness is a prerequisite for easy scaling of both monoliths and services.

Step function / state machine, In serverless architectures, a managed service (e.g., AWS Step Functions) that orchestrates sequences of FaaS function invocations, handling retries, timeouts, branching, and parallel execution. Necessary because individual functions are stateless and short lived.

Strangler fig migration, A migration pattern (named after the strangler fig tree) where you incrementally replace parts of an existing system by building new functionality alongside the old, gradually routing traffic away from the legacy until it can be removed. Safer than a big bang rewrite.

Stream processing, Continuous, real time processing of a sequence of events or records as they arrive, rather than in batches. Kafka Streams, Apache Flink, and Spark Streaming are common tools. A natural fit for event driven architectures.

T.

Team topology, The way engineering teams are structured and how they interact. Per Conway's Law, team topology strongly influences system architecture; architecture and team design must be co evolved. The Team Topologies book (Skelton & Pais) formalizes stream aligned, platform, enabling, and complicated subsystem team types.

Temporal decoupling, The property of an event driven system where a message producer and its consumers do not need to be running at the same time. The broker durably stores the message until the consumer is ready to process it.

Temporal query, A query that asks "what was the state of this entity at a specific point in the past?" Event sourcing makes temporal queries straightforward: replay events up to a given timestamp.

Three tier deployment, A physical architecture where an application is split across three tiers: a client (browser or mobile app), an application server, and a database server. The classic web application deployment model.

V.

Vendor lock in, Dependence on a specific cloud provider's proprietary services or APIs in a way that makes switching providers costly. Serverless/FaaS architectures are particularly exposed to lock in because function triggers, bindings, and managed services differ significantly between AWS, Azure, and GCP.

W.

Well structured monolith, A monolith whose internals are organized with clear modules, enforced boundaries, and separation of concerns, as opposed to a big ball of mud. A well structured monolith is often the correct starting point for a new system, and a prerequisite for successful later decomposition into services.

Whole codebase refactoring, A refactoring operation that spans the entire codebase in a single atomic change (e.g., renaming a shared type, restructuring a module). Possible in a monolith because all code lives in one repository and deploys together. Extremely difficult in a microservices system where services are versioned and deployed independently.
