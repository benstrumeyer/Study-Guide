# Backend Architecture Patterns — From Monolith to Event-Driven

Backend architecture is the set of decisions about how a system's code is structured internally (layers, modules, boundaries) and how it is deployed (one process or many). Every style in this lesson is a strategy for the same underlying goal: keep coupling low and cohesion high so that change stays cheap as a system grows. By the end of Level 10 you will be able to diagnose why a codebase is painful to change, choose and combine the right structural and deployment patterns for a given system, and plan a safe, staged migration between styles instead of chasing fashion.

The ten levels build on each other. Levels 1-2 give you the vocabulary of coupling, cohesion, and layering. Levels 3-4 examine deployment (the monolith) and the dependency-inversion trick that keeps a monolith's core clean. Level 5 shows how to carve that clean monolith into enforced internal boundaries. Level 6 crosses the network into services, and Levels 7-9 layer increasingly sophisticated communication and persistence models on top (events, serverless, CQRS/event sourcing). Level 10 is the synthesis: real systems blend all of this, and staff-level judgment is knowing which piece fits where and when to change it.

**How to use this lesson:** Read it top to bottom once for the full arc, then treat each level's "Prove it" line as a self-test — if you can do that exercise cold, you own that level. Use the glossary at the end as a quick-reference during the voice Q&A.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why mixing concerns (the "fat controller") makes change expensive; distinguish essential vs. accidental complexity |
| 2 | Beginner | Split code into presentation/business/data-access layers with a strict downward dependency rule |
| 3 | Novice | Treat "monolith" as a deployment choice, orthogonal to code quality; know its real technical strengths |
| 4 | Novice | Invert dependencies so the domain owns its contracts (hexagonal/clean/onion); test business logic with no infrastructure |
| 5 | Intermediate | Carve a monolith into enforced modules with narrow public APIs and hidden internals |
| 6 | Intermediate | Judge SOA vs. microservices, extract a service for a real signal, and name the operational tax honestly |
| 7 | Advanced | Redesign synchronous chains as event-driven flows; choose choreography vs. orchestration; solve dual-write and idempotency |
| 8 | Advanced | Match workloads to serverless/FaaS using cold-start, cost, statefulness, and runtime-limit reasoning |
| 9 | Expert | Apply CQRS and event sourcing independently or together; know when they are overkill |
| 10 | Master | Compose and migrate architectural styles deliberately, with trigger signals, fitness functions, and ADRs |

---

## Level 1 · Why Architecture Exists and the Big Ball of Mud

**Capability:** Explain in plain English why tangling unrelated concerns into one unit makes a system expensive to change, and point to exactly which future change will hurt and why.

**Concept cluster:** Coupling, cohesion, separation of concerns, the big ball of mud, essential vs. accidental complexity, the cost of change, why structure beats cleverness, the fat controller anti-pattern.

### Teaching

Every architectural conversation is ultimately about the **cost of change**. Software rarely starts as a mess — it starts as one function that works, and each new feature gets added next to the last one because that's where the cursor already is. Six months of this produces a **Big Ball of Mud** (Foote & Yoder, 1997): a system where every part quietly depends on every other part and no piece has a clear job.

Two structural properties are in tension throughout this whole ladder. **Coupling** is how much one piece of code depends on the internals of another — tight coupling means a change to B forces a change to A; loose coupling means A only knows B's thin, stable interface. **Cohesion** is how much the things inside one module actually belong together — an `OrderCalculator` that only prices orders has high cohesion; an `OrderController` that also emails, logs, and updates inventory has low cohesion. The goal is always high cohesion, low coupling.

**Separation of concerns** (Dijkstra) operationalizes this: a piece of code should be responsible for exactly one nameable concern, and concerns that change for different reasons should live apart. In a web app the clearest split is HTTP parsing (changes with the API contract) vs. business logic (changes with product rules) vs. data access (changes with your database or schema). Mix them and every one of those independent reasons to change collides.

The **fat controller anti-pattern** is what happens when nothing is built to hold this separation: an HTTP handler that parses the request, checks business rules, runs SQL, and sends an email, all in one function. It "works" — every line does something real — but a one-line-sounding business rule (say, capping a coupon discount at $50) actually requires reading the whole function, understanding implicit behaviors (silently ignoring an invalid coupon), touching the database write, and possibly updating email copy. That is the cost of coupling made concrete.

Before diagnosing a mess, separate **essential complexity** (the irreducible difficulty of the problem domain — you cannot architect this away) from **accidental complexity** (difficulty your code created for itself through poor structure — this is what architecture attacks). Engineers often blame "a hard domain" when the real problem is accidental.

Finally: structure beats cleverness. A clever metaprogramming trick or an over-abstracted "handles all future cases" design is harder to change than simple, boring code, because you must fully understand the cleverness before touching it. The deepest form of cleverness in software is carving a hard problem into simple pieces.

**Prove it:** Take a real "everything in the controller" endpoint and annotate where it mixes HTTP parsing, business rules, and database access; then describe one likely future change and explain, line by line, why it would hurt.

---

## Level 2 · Layered and N-Tier Architecture

**Capability:** Split a tangled endpoint into presentation, business, and data-access layers under a strict one-directional dependency rule, and name the one dependency that still feels backwards.

**Concept cluster:** Presentation/business/data-access layers, the downward dependency rule, layers vs. tiers (logical vs. physical), three-tier deployment, leaky layers, separation of concerns made concrete, the business-layer-depends-on-the-database weakness.

### Teaching

Layering is the oldest structural answer to coupling: divide the system into horizontal slices and enforce one rule — **dependencies flow only downward**. The **presentation layer** (HTTP parsing, response formatting, auth token checks) calls the **business/service layer** (domain rules — "an order cannot be placed if the account is suspended"), which calls the **data-access layer** (DAL — the only place allowed to touch a database, ORM, or third-party API). Nothing calls upward. "Depends on" means imports, instantiates, or calls; an upward import is a structural bug.

Why does direction matter? Because it bounds the change-propagation graph. Modify a lower layer and a change can ripple up through everything that depends on it; modify a higher layer and it cannot ripple down, because lower layers don't know the higher ones exist. Allow both directions and you're back to the ball of mud.

A crucial, frequently confused distinction: a **layer** is a logical grouping (how code is organized); a **tier** is a physical deployment boundary (a process or machine boundary). You can run a three-layer design in one process, or spread a two-layer design across a dozen servers. The classic **three-tier deployment** — client, application server, database server — became the dominant web-app model for two decades, but "three-tier" in casual speech often just means "three logical layers," which is a different claim entirely.

**Leaky layers** are the most common failure in practice: a database entity object surfacing directly in an API response (now your schema is your public contract, and any password-hash column leaks straight to clients), or SQL fragments appearing in a controller. The fix is to translate at every boundary — the DAL returns domain objects, not ORM rows; the presentation layer converts domain objects to response DTOs (Data Transfer Objects).

The layered model's real weakness, though, is structural and doesn't go away with discipline alone: **the business layer still depends on the data-access layer**. `OrderService.create()` calls `OrderRepository.save()`, so testing your business rules requires either a real database or a mock of it. Your most important code — the domain rules — is coupled to an infrastructure detail. You can mitigate this by keeping repository interfaces thin and injecting them as dependencies (**dependency injection**), but you cannot eliminate the coupling within pure layering. Naming this crack out loud — "my service depends on my database" — is the setup for Level 4's fix.

You can add more layers than three (an application layer for use-case orchestration, an infrastructure layer, an anti-corruption layer translating a third-party model into yours) as domain complexity grows, at the cost of more boilerplate. Layering also only cuts horizontally; it says nothing about organizing by feature, which becomes relevant again at Level 5.

**Prove it:** Refactor the Level 1 mud endpoint into presentation, service/business, and data-access layers, and state the single dependency rule each layer must obey — then point to the one dependency that still feels backwards.

---

## Level 3 · The Monolith as a Deployment Style

**Capability:** Explain that "monolith" describes deployment topology, not code quality, and articulate the monolith's genuine technical strengths and its real scaling story.

**Concept cluster:** Single deployable unit, deployment topology vs. internal structure (orthogonal axes), in-process calls, single-database ACID transactions, the well-structured monolith vs. the big ball of mud, monolith strengths (simplicity, whole-codebase refactoring, no network failure), scaling a monolith with stateless replicas behind a load balancer.

### Teaching

"Monolith" is one of the most abused words in software — commonly used as a synonym for "mess," when the two are orthogonal. A monolith is a **deployment topology**: one artifact, one process, one deployable unit. Think of it as a 2×2 grid: deployment topology (single vs. multiple deployables) crossed with internal structure (well-organized vs. big ball of mud). You can have a well-organized monolith, a messy monolith, a well-organized distributed system, or — arguably worst of all — a messy distributed system. When a team says "our monolith is the problem" they usually mean "our code is a mess," and splitting into services will not fix that; it will spread the same mess across a network and add latency on top.

The well-structured monolith has genuine strengths that distribution simply throws away. **In-process calls** are nanoseconds-fast, cannot partially fail, need no serialization format, and have no versioning problem between caller and callee because they compile and deploy together. A single shared database lets you wrap an entire business operation — inventory deduction, order creation, payment reservation — in one **ACID transaction** (Atomicity, Consistency, Isolation, Durability); if any step fails, the whole thing rolls back with no compensating logic required. A distributed system doing the same operation across separate databases needs a **saga** — a much more complex, hand-written coordination pattern with explicit rollback (compensating transaction) logic for every step. The monolith also lets you refactor the whole codebase atomically in one commit, trace a request end-to-end with one debugger and one log stream, and ship one deploy artifact with one rollback story.

A pervasive myth is that monoliths can't scale. False — the correct statement is they can't independently scale individual components. A **stateless** monolith (no session data held in memory; all state externalized to a database or Redis) can be horizontally scaled by running multiple identical replicas behind a **load balancer**; any replica can handle any request. The real bottleneck is almost always the database, and database-scaling techniques (read replicas, connection pooling, caching) apply regardless of whether your app tier is monolithic or distributed. **Sticky sessions** — routing a user always to the same instance because that instance holds their session in memory — are a symptom of accidentally-stateful design and complicate both scaling and failover.

The well-structured monolith is not merely a stepping stone to something else — it is a valid destination, and many successful systems (Basecamp, Stack Overflow, Shopify for most of its history) ran that way for years. The distinction between a chaotic and a disciplined monolith is exactly the topic of Level 5.

**Prove it:** List five concrete operations (a multi-step checkout, a schema migration, a cross-feature refactor, a debugging session, a deploy) and explain why each is simpler inside one deployable than spread across a network.

---

## Level 4 · Dependency Inversion — Hexagonal, Clean, and Onion

**Capability:** Fix the Level 2 crack by having the domain own its interfaces, pushing every infrastructure concern into swappable adapters, and proving the domain is testable with zero real infrastructure.

**Concept cluster:** Dependency inversion principle, ports and adapters, driving (primary) vs. driven (secondary) adapters, domain core independent of frameworks and database, concentric layers (entities, use cases, interface adapters), the dependency rule pointing inward, hexagonal/clean/onion as one idea, testability without infrastructure.

### Teaching

The backwards dependency exposed in Level 2 — business logic importing an ORM — is fixed by one insight: let the domain define the interface it needs, in its own vocabulary, and push every external concern behind an implementation of that interface. This is the **Dependency Inversion Principle** applied architecturally: instead of high-level policy depending on low-level detail, both depend on an abstraction, and the domain owns that abstraction.

A **port** is an interface the domain defines — "give me something that can find a user by ID and save a user" — expressed entirely in domain types, with zero imports from any framework or database library. An **adapter** is a concrete class, living in infrastructure, that implements the port; it is allowed to import SQLAlchemy or Postgres because translation is its entire job. The domain never imports the adapter — the adapter imports the port from the domain. The dependency arrow has been flipped.

Alistair Cockburn's **Hexagonal Architecture** (2005) distinguishes **driving (primary) adapters** — things that call into the app (an HTTP controller, a CLI handler, a queue consumer) — from **driven (secondary) adapters** — things the app calls out to (a Postgres repository, an email sender, a payment client). Robert Martin's **Clean Architecture** (2012) draws the same idea as concentric rings: Entities at the center, then Use Cases, then Interface Adapters, then Frameworks and Drivers at the outer edge, governed by the **Dependency Rule** — source-code dependencies point inward only. Jeffrey Palermo's **Onion Architecture** (2008) draws nearly the same rings under different names. All three are one idea in three pictures: **the domain is the center, and nothing at the center imports anything from the edge** — even though, at runtime, data obviously flows both ways.

The payoff is direct: because the domain has no infrastructure imports, you can write an **in-memory adapter** (a plain dictionary standing in for the port) and unit-test all your business rules in milliseconds, with no database, no network, no environment setup. A **composition root** — usually your startup code — is the one place allowed to know everything; it instantiates the real adapter and injects it wherever a use case needs it (**dependency injection**), rather than the use case reaching for a global registry (a service-locator anti-pattern).

Two failure modes deserve attention. First, **leaking ORM types across the port** — if a port method returns a `UserModel` (the ORM row) instead of a `User` (the domain entity), the domain is still implicitly coupled even without the import; all translation must happen inside the adapter. Second, the **anemic domain model** — entities that are just empty data bags with all logic pushed into use-case classes; put real invariants (a `User` must always have a non-empty email) on the entity itself. And don't over-apply this: wrapping a trivial one-table CRUD settings endpoint in a full ports-and-adapters ceremony adds files and earns nothing. Reach for it when there's real domain complexity or a real need to swap implementations.

**Prove it:** Take the layered design from Level 2 and invert the data-access dependency: define a repository port owned by the domain, push the database into an adapter that implements it, and show that the domain no longer imports the ORM and can be tested in memory.

---

## Level 5 · The Modular Monolith

**Capability:** Carve a single deployable into named modules with enforced boundaries — the structural benefits of microservices without the network.

**Concept cluster:** Modules as enforced boundaries inside one deployable, bounded contexts, module public API vs. hidden internals, in-process module communication, mechanically enforced boundaries (package/build structure, dependency-checking tests), the modern default before microservices, the spectrum monolith → modular monolith → services.

### Teaching

Level 4 solved the *vertical* cut — separating your app from the outside world. It says nothing about the *horizontal* cut — separating your Orders code from your Billing code. Leave that undisciplined and you're back to a ball of mud, just one with clean edges facing outward.

A **module** is a cohesive cluster of code around a single **bounded context** (a Domain-Driven Design term — a slice of the domain with its own language and rules; Billing owns invoices and charges, not order line items). Each module contains its own domain models, business logic, infrastructure adapters (built the Level-4 way), and — critically — a **public interface**: commands (state-changing operations), queries (read-only operations), domain events it raises, and DTOs. Everything else is **hidden internals**: the module's repository interfaces, domain entities, and helpers that no other module may touch, even though they're technically in the same codebase.

The word that makes this real is **enforced**. An unenforced boundary is just a folder suggestion. Enforcement is mechanical: ArchUnit-style tests in Java that fail the build on a forbidden cross-module import; Go's package-level unexported identifiers; TypeScript lint rules or NX module-boundary enforcement; Python's `__all__` plus custom CI checks. Whatever the mechanism, the rule must be checked by the build, not by goodwill.

Because everything still runs in one process, modules talk via three patterns: **direct synchronous calls through the public API** (fast, type-checked, but risks drifting into passing internal domain entities instead of DTOs if undisciplined); **in-process domain events** (Orders raises `OrderPlaced`, Billing and Notifications each react independently — loose coupling with no message broker, at the cost of losing durability if the process crashes mid-delivery); and a tiny, deliberately-scarce **shared kernel** for genuinely shared value types like `Money` or `CustomerId`.

On the database question, the pragmatic default is **one database, schema-per-module**: each module owns a schema or table prefix, cross-schema foreign keys are discouraged (store an ID and resolve it via a module call instead), and when a module is later extracted into a real service, its schema is promoted to its own database — an operational move, not a rewrite.

Think of the whole thing as a dial, not a binary: unstructured monolith → layered monolith (Level 2's cut, but still no per-feature boundary) → modular monolith (this level, vertical + enforced) → services (Level 6). Industry experience consistently shows teams reach for microservices before they've learned their own domain boundaries. The modular monolith is the **modern default**: you get the boundary discipline of microservices — narrow public APIs, hidden internals, clear ownership — while deferring the network's operational tax until a concrete signal (independent scaling, independent deploy cadence, a dedicated team) actually appears.

**Prove it:** Carve a small system (orders, billing, notifications) into modules; for each, write its public interface and name one internal thing the other modules must never reach into directly.

---

## Level 6 · SOA and Microservices

**Capability:** Justify crossing the network from a real, specific signal — not fashion — and name honestly the operational tax you are buying.

**Concept cluster:** Service orientation, service contracts, SOA and the enterprise service bus (smart pipes vs. dumb pipes), microservices as fine-grained independently deployable services, data ownership per service, the operational tax, granularity spectrum, signals that justify extraction (independent scaling/deploy/ownership).

### Teaching

**Service-Oriented Architecture** predates microservices by a decade, born in large enterprises (banks, telecoms) needing dozens of existing systems to interoperate via published **service contracts** rather than proprietary integrations. Its most consequential artifact was the **Enterprise Service Bus (ESB)** — middleware doing routing, transformation, and orchestration centrally. In practice the ESB accumulated business logic (transforming message formats means knowing both services' data models) and became a bottleneck and single point of failure: **smart pipes, dumb endpoints**. Fowler and Lewis's 2014 microservices article flipped this to **dumb pipes, smart endpoints** — the network (HTTP, a queue) should just carry bytes; all intelligence lives inside the services themselves. That philosophical reversal is the clearest line between the two styles; both are "service orientation," but they differ on where the brains live.

A **microservice** is small, independently deployable, encapsulates one bounded context, and — the hardest and most non-negotiable rule — **owns its own data store**, exposing it only through its API. Sharing a database between two "microservices" is the most common way teams accidentally build a **distributed monolith**: all the network tax, none of the deployment independence, because a migration on the shared schema now requires coordinating both services. The corollary cost is **distributed queries**: joining Orders with Products, trivial as a SQL JOIN inside a monolith, now requires either two network calls joined in application code, or a locally-maintained **read-model** synced via events — both introduce staleness and failure-handling decisions a JOIN never had.

Granularity is a spectrum: coarse-grained SOA-era services covering a whole domain, fine-grained microservices with a handful of endpoints per small team, and — an anti-pattern — **nano-services** so small that deployment pipeline overhead and on-call burden dwarf the isolation gained. Useful heuristics: fit inside one team's cognitive load, align with bounded contexts, extract things that change at different rates, and extract for genuine fault-isolation value.

The **operational tax** is real and substantial: service discovery (how does A find B when B scales or restarts?), distributed tracing (a request touching eight services needs a correlation ID and tools like Jaeger to reconstruct what happened), health monitoring times N, per-service CI/CD pipelines, network failure handling (timeouts, retries with backoff, **circuit breakers** that fail-fast after N failures to stop cascading), distributed transactions (**sagas** with compensating transactions instead of a database transaction), and configuration/secrets management at scale. None of this is insurmountable, but it costs dedicated platform engineering and years of accumulated tooling — a five-person startup is paying this tax out of time it does not have.

The signals that genuinely justify extraction are narrow and specific: a measurable independent-scaling win, a measurable independent-deployment blocker (lost sprints to conflicts, not "it would be nice"), a real fault-isolation requirement, a genuine technology-fit need, or clear team-ownership friction. If you can't write the specific-pain sentence, the modular monolith from Level 5 is still correct. When you do extract, do it via the **Strangler Fig** pattern (detailed fully in Level 10): harden the module's boundary first, build the service alongside the monolith, route traffic gradually, never big-bang cut over.

**Prove it:** Take one module from your modular monolith and write a one-page extraction proposal: the service boundary, the data it owns, its API contract, and the three new failure modes you just bought by moving it across the network.

---

## Level 7 · Event-Driven Architecture and Pipes-and-Filters

**Capability:** Redesign a synchronous call chain as an event-driven flow, choosing choreography or orchestration deliberately, and solving the correctness traps that async communication introduces.

**Concept cluster:** Events vs. commands, publish/subscribe, message brokers, choreography vs. orchestration, temporal decoupling, eventual consistency, pipes-and-filters/pipeline style, stream processing, the dual-write problem and the outbox pattern, at-least-once delivery and idempotent consumers.

### Teaching

Synchronous service calls (Level 6) reintroduce coupling at the network level: A cannot finish until B responds, and if B is degraded, A is too. Event-driven architecture cuts this by having services publish **events** — immutable, past-tense facts ("`OrderPlaced`") — to a **message broker**, with consumers reacting independently at their own pace. This is distinct from a **command** ("`ChargeCard`"), a directed instruction to a specific receiver that expects a response. Naming something an event but treating it like a command (or vice versa) produces the worst of both worlds — name events in the past tense, always.

Brokers come in two shapes: **queue-based** (RabbitMQ, SQS) deliver each message to exactly one consumer — work-queue semantics, good for load distribution. **Log-based** (Kafka, Kinesis) store an ordered, append-only log where each consumer group tracks its own **offset** and can replay independently — better when multiple distinct services all need to see the same event history.

The central design choice is **choreography vs. orchestration**. In choreography, no central controller exists — each service reacts to events it cares about and emits its own; adding a new participant (a fraud check listening to `OrderPlaced`) requires zero changes to existing services, but the overall process becomes invisible and hard to debug, and error handling is scattered. In orchestration, a central **saga coordinator** issues commands and reacts to responses; the flow is visible in one place and compensations are centralized, but the orchestrator becomes a coupling point and risks becoming a "god object" holding logic that belongs in services. Practical rule: choreography for simple, independent reactions (analytics, audit logs); orchestration for complex multi-step processes needing failure compensation (checkout, fulfillment).

**Temporal decoupling** — producer and consumer don't need to run at the same moment — buys resilience but costs **eventual consistency**: after the producer returns, downstream state (inventory decremented, email sent) lags behind, sometimes visibly to the user. Some processes tolerate this fine (an email arriving 500ms late); others (a bank transfer) cannot, and must be designed differently.

Two correctness traps catch nearly every team's first event-driven system. The **dual-write problem**: writing to your database and publishing to the broker are two separate I/O operations, not atomic — a crash between them leaves the two systems out of sync. The **outbox pattern** solves it: write your domain data and an event row to an `outbox` table in the *same database transaction*, and have a separate relay process poll the outbox and publish to the broker, marking rows sent. (**Change data capture**, tailing the DB's write-ahead log with a tool like Debezium, is a more automated evolution of the same idea.) Second, brokers typically guarantee only **at-least-once delivery** — duplicates happen — so every consumer must be an **idempotent consumer**: naturally idempotent operations, an idempotency-key table checked before processing, or conditional updates ("`UPDATE ... WHERE status = 'pending'`").

The **Saga pattern** formalizes multi-service transactions as a sequence of local transactions, each with a **compensating transaction** to undo it if a later step fails — this maintains application-level consistency, not true ACID.

A closely related style is **pipes-and-filters**: data flows through a chain of independent transformation stages (filters) connected by channels (pipes) — Unix pipelines are the classic example, and modern ETL and **stream processing** (Kafka Streams, Flink) are the backend equivalent, adding concepts like event-time vs. processing-time and **windows** for aggregating an unbounded stream.

**Prove it:** Redesign a synchronous "place order → charge → email → ship" call chain as an event-driven flow; label each step as a command or an event, choose choreography or orchestration, and identify where eventual consistency now becomes visible to the user.

---

## Level 8 · Serverless and Function-as-a-Service

**Capability:** Match a workload shape to serverless or an always-on service using cold-start, cost, statefulness, and runtime-limit reasoning — not vibes.

**Concept cluster:** FaaS (functions triggered by events or HTTP), Backend-as-a-Service, managed ephemeral runtime, statelessness, cold starts, scale-to-zero and pay-per-use, event-source bindings, execution-time and concurrency limits, vendor lock-in, orchestrating functions with step/state machines, when serverless fits vs. when always-on wins.

### Teaching

**Function-as-a-Service** (AWS Lambda, Cloudflare Workers, Azure Functions) takes decomposition to its extreme: instead of a service waiting for requests, you deploy a function instantiated on demand, run once, and torn down. The platform (a **managed ephemeral runtime**) provisions the environment, runs your handler on a trigger, then either keeps it warm briefly or reclaims it — **scale to zero**, meaning you pay nothing while idle (**pay-per-use** billing). Your function is stateless by design — anything you need across invocations must live externally (a database, cache, or queue), since each invocation may run in an entirely fresh, isolated environment.

The central physical cost is the **cold start**: provisioning a new execution environment (a microVM like AWS Firecracker, or a lighter V8 isolate for Cloudflare Workers), initializing the language runtime (JVM startup is notorious; Go/Rust are fastest), and running any module-level initialization code. Cold starts range from single-digit milliseconds to several seconds depending on runtime and dependencies; they only hit requests that can't reuse a warm instance, so bursty/irregular traffic pays this tax more than steady traffic. **Provisioned concurrency** pre-warms a fixed instance count to eliminate cold starts for that slice — but at the cost of paying for idle capacity again, sliding back toward the always-on model.

**Backend-as-a-Service (BaaS)** is FaaS's complement: managed auth, database, and storage (Firebase, Supabase) accessed directly by clients via SDK, with FaaS handling only custom logic — the "server" hasn't vanished, it's been absorbed into managed services.

Functions are wired to the world through **event-source bindings**: HTTP/API Gateway, queue/broker messages (a natural pairing with Level 7's event-driven world), object-storage events, database change streams, or cron schedules.

Every platform imposes hard, non-negotiable **execution limits**: maximum duration (15 minutes on Lambda), memory ceilings (with CPU scaling proportionally to memory on Lambda — under-allocating memory can silently make functions both slower and pricier), payload size caps, and account/function **concurrency limits**. These aren't bugs; design within them — a 20-minute task becomes several chained short functions. For workflows spanning multiple invocations over time with retries and branching, use a **step/state machine** (AWS Step Functions, Azure Durable Functions) rather than fragile direct chaining.

**Vendor lock-in** is a real, underestimated cost: proprietary trigger bindings, BaaS SDKs, and step-function DSLs make migrating expensive not because the logic is hard to move but because all the glue must be rewritten. Mitigate by keeping business logic framework-agnostic and the FaaS layer a thin wrapper, while accepting some lock-in deliberately where the operational payoff is worth it.

The fit signals are concrete: spiky/bursty/very-low traffic (scale-to-zero is a clear win), naturally event-triggered glue code, and contexts demanding near-zero operational overhead. The poor-fit signals are equally concrete: steady high throughput (always-warm containers are cheaper), ultra-low consistent latency requirements (a cold start would blow the SLA), long-running computation exceeding time limits, or logic needing complex in-memory state across requests (a WebSocket-based real-time game server, for instance, can't tolerate a 15-minute forced disconnect or per-request cold starts). The crossover point where scale-to-zero stops being cheaper than an always-on container requires profiling a specific workload — there is no universal rule of thumb.

**Prove it:** Pick one workload that fits serverless and one that does not (for example, a spiky webhook handler vs. a steady high-throughput low-latency API) and justify each choice using cold-start, cost, statefulness, and runtime-limit reasoning.

---

## Level 9 · CQRS and Event Sourcing

**Capability:** Apply Command/Query Responsibility Segregation and event sourcing — independently or together — and state plainly when the whole approach is overkill.

**Concept cluster:** Command/query responsibility segregation, separate read and write models, read projections and materialized views, event sourcing (events as source of truth), the event store, rebuilding state by replay, snapshots, audit trail and temporal queries, costs (eventual consistency, event-schema versioning, learning curve), CQRS and event sourcing as independent choices.

### Teaching

Most systems use one model for both reading and writing — a `BankAccount` class fetched, mutated, and returned in API responses alike. This breaks down as reads and writes diverge: writes are narrow, rule-heavy, and touch little data at a time; reads are often broad, joined, and shaped for a specific UI. **CQRS (Command/Query Responsibility Segregation)** draws a sharp line: **commands** (intents to change state — `DepositMoney`) go through a write path that validates against the minimal domain model needed; **queries** (`GetAccountSummary`) are served from a purpose-built, denormalized **read model** — often a **materialized view** — that is optimized purely for retrieval speed, independent of how the write side is shaped. The read model is kept current by listening to write-side changes, and is thus **eventually consistent** with the write side — acceptable for a social feed, unacceptable for a user expecting to see their own bank transfer land instantly (a case requiring explicit read-your-own-writes handling).

**Event Sourcing** is a separate, complementary decision: instead of storing current state (a `balance` column overwritten on every update), you store the immutable, append-only sequence of events that produced it (`AccountOpened`, `MoneyDeposited`, `MoneyWithdrawn`). Current state becomes a *derived* value, computed by replaying the stream from the start (or from a **snapshot** — a periodic saved checkpoint, purely a performance optimization for long streams, added only once replay is actually slow). This is applied at the level of an **aggregate** — a bounded cluster with one root identity, like a bank account or shopping cart — whose lifecycle is fully reconstructable from its own **stream** of versioned events. The aggregate's `apply()` method is a pure state-transition function with no business logic; validation and event-raising happen in the command handler, which loads the aggregate by replay, validates, and appends new events to the **event store** with an **optimistic concurrency** check (reject the append if another writer already advanced the stream version).

**Read projections** are independent consumers of the event stream, each building exactly the view a specific query needs — an account-balance table, a monthly-statement table, a suspicious-activity list — and, crucially, **new projections can be built at any time by replaying all historical events**, answering questions you never anticipated when the events were first recorded. This replay capability is the "killer feature": it lets you fix a buggy projection by rebuilding it from scratch, recover a corrupted read database by wiping and replaying, and answer **temporal queries** ("what was the state at 3pm Tuesday?") by replaying only up to that point. It also gives you a complete, immutable **audit trail** for free — often a hard regulatory requirement in finance, healthcare, or legal domains.

The costs are equally real and must be weighed honestly. **Event schema versioning** is an ongoing burden: events live forever and cannot be edited, so evolving your understanding of the domain requires **upcasting** (transforming old-format events to new format at load time), versioned event type names, or schema-tolerant serialization — there is no clean universal answer. **Eventual consistency** must be designed into the UX explicitly. **Operational complexity** is significant: an event store to run, multiple read-model databases, projection workers that can lag or crash (and must track their processed position durably and idempotently). And the **learning curve** is steep for teams used to CRUD.

State this plainly and often: **CQRS and event sourcing are independent choices** — you can use CQRS with a conventional database and in-process events with no event store at all, or use event sourcing with a single combined read/write model (unusual but valid). Reach for event sourcing only when *all* of these are true: a genuine audit/regulatory requirement, domain history that is itself a first-class business concern, a team with the operational maturity to run it, and a clear plan for eventual consistency. For a blog platform or simple CRUD admin tool, use a database with an `updated_at` column and move on — adopting this pattern because it "sounds powerful" without the matching need is the classic mistake.

**Prove it:** Design an event-sourced aggregate (e.g., a bank account or shopping cart): list its events, show how current state is rebuilt by replaying them, design one read projection, and then state plainly when this whole approach would be overkill.

---

## Level 10 · Composing, Evolving, and Migrating Between Styles

**Capability:** Look at a real system in its full context and choose, blend, and sequence architectural styles with genuine judgment — then plan the migration with named triggers and verifiable fitness functions.

**Concept cluster:** Hybrid architectures (real systems blend styles), the strangler-fig migration, evolutionary architecture and fitness functions, architecture decision records, Conway's law and team topology, reversibility and blast radius, migration paths (mud → modular monolith → selective services → events), avoiding resume-driven and cargo-cult architecture.

### Teaching

No real production system lives entirely inside one style from this ladder. A mature system might run a **modular monolith** at its core for tightly related domains, a couple of **microservices** extracted where an independent-scaling or compliance signal was unambiguous, an **event-driven** seam between components owned by different teams, a **serverless** function for bursty webhook ingestion, and **CQRS with event sourcing** on the one aggregate that genuinely needs an audit trail. This is not confusion — it's maturity, provided the reasoning behind each zone is made explicit.

The **Big Ball of Mud** usually starts as the right short-term call (move fast, ship) and becomes wrong when specific signals appear: feature velocity collapsing despite team growth, fixes in one area breaking unrelated areas, onboarding taking months, and "only Dave understands that module" becoming load-bearing.

The safe path out is the **Strangler Fig migration** (Fowler, after the tree that grows around and eventually replaces its host): place a **facade** in front of the legacy system so all requests hit it first; extract one bounded slice of behavior into the new style; redirect that slice's traffic at the facade while the rest still goes to legacy; validate the new implementation (run in parallel if needed); delete the legacy path for that slice; repeat. Never big-bang rewrite — the facade keeps the system always working and the migration always reversible slice by slice.

**Evolutionary architecture** (Ford, Parsons, Kua) makes structural properties enforceable rather than aspirational via **fitness functions** — automated checks verifying a specific architectural property still holds: an import-graph test asserting no catalog-domain class imports from payments, a p99 latency assertion in the build pipeline, a chaos-engineering check that one service's outage doesn't degrade more than one user-facing feature. A fitness function should check something that could plausibly be violated under real pressure — checking file-naming conventions is architecture-fitness theater, not a real constraint.

**Architecture Decision Records (ADRs)** — short documents capturing context, options considered, the decision, and consequences (Michael Nygard's format: Title, Status, Context, Decision, Consequences) — force explicit reasoning now and preserve *why* the system looks the way it does for the engineer who inherits it in eighteen months, after everyone in the original room has moved on.

**Conway's Law** (1967): organizations design systems that mirror their own communication structure. If two teams share ownership of a module, it will be pulled in two directions and grow incoherent; if you want a modular architecture, you need a matching modular org — the **inverse Conway maneuver** is to deliberately restructure teams first so the target architecture follows. **Team Topologies** (Skelton & Pais) names four team shapes — stream-aligned (owns a product slice end-to-end), platform (reduces cognitive load for stream-aligned teams), enabling (temporary, teaches a new capability then dissolves), complicated-subsystem (owns something requiring deep specialism) — as a prescriptive vocabulary for this alignment.

Every architectural decision should be sized by two questions: **reversibility** — is this a cheap "two-way door" (rename a module) or an expensive "one-way door" (commit to a wire protocol other systems now depend on)? — and **blast radius** — how much of the system is affected if this decision turns out wrong? Decisions with large blast radius and low reversibility deserve proportionally more upfront rigor and more fitness functions watching them.

The well-worn **migration path** most systems travel (not every system needs to go all the way): Big Ball of Mud → Layered Monolith (cheap, meaningful first improvement) → Modular Monolith (where most teams should live — most of microservices' ownership benefit at a fraction of the cost) → Selective Service Extraction (one or two modules, for a compelling, specific reason) → Event-Driven Seams (where extracted services need to communicate without synchronous coupling risk) → Full Service Mesh with CQRS/ES where justified (genuinely expensive, needed only at real scale).

The master-level failure modes are all about false justification: **resume-driven architecture** (choosing a technology because it's exciting or CV-friendly, not because it solves your actual problem), **cargo-cult architecture** (copying a famous company's architecture without its scale or constraints — Netflix's microservices exist because of Netflix's specific organizational scale, not because microservices are inherently superior), and the **distributed monolith** (extracting services from an unstructured codebase without cleaning the coupling first, buying all the network tax with none of the autonomy). Architectural sophistication is not knowing more patterns — it is knowing which pattern fits *now*, what the next migration step looks like when it stops fitting, and having the discipline to name the trigger signal, define the fitness function, and write the ADR before you build anything.

**Prove it:** Take a real or hypothetical system and write a phased evolution plan from a big ball of mud to its fitting end-state, naming the trigger signal that justifies each migration step and the fitness function that would tell you the step is actually working.

---

## Glossary

**Accidental complexity** — Difficulty introduced by tools, frameworks, or poor decisions, as opposed to the problem itself; reducible through better architecture.

**ACID transaction** — Atomicity, Consistency, Isolation, Durability: a database guarantee a single-database monolith can wrap around a whole business operation; distributed systems must approximate it with sagas.

**Adapter** — A concrete class implementing a port, allowed to import external frameworks; translates between the domain's language and the outside world's.

**Aggregate** — A bounded cluster of domain objects with one root identity, treated as a consistency boundary; the unit of event sourcing.

**Architecture Decision Record (ADR)** — A short document capturing the context, options, decision, and consequences of one architectural choice.

**At-least-once delivery** — A broker guarantee that a message is delivered one or more times; requires idempotent consumers.

**Big Ball of Mud** — A system with no discernible structure; any part may depend on any other part.

**Bounded context** — A DDD boundary within which a domain model is internally consistent; typically maps to one module or service.

**Business layer** — The layer holding domain rules, between presentation and data-access.

**Choreography** — Event-driven coordination with no central controller; each service reacts and emits independently.

**Circuit breaker** — Tracks failure rate of a dependency; "opens" after a threshold to fail fast and let the dependency recover.

**Cohesion** — The degree to which the contents of one module belong together.

**Cold start** — The latency penalty of provisioning a fresh FaaS execution environment.

**Command** — A directed instruction to change state, expecting success/failure (contrast: event).

**Composition root** — The one place (usually startup code) that wires concrete adapters to abstract ports.

**Conway's Law** — Systems mirror the communication structure of the organizations that build them.

**Coupling** — The degree to which one component depends on another's internals.

**CQRS** — Command Query Responsibility Segregation: separate models for writes (commands) and reads (queries).

**Data ownership per service** — Each microservice exclusively owns its data store; no cross-service database access.

**Dependency Inversion Principle** — High-level modules should depend on abstractions they own, not on low-level details.

**Dependency Rule** — In Clean Architecture, source-code dependencies point inward only, toward the domain.

**Distributed monolith** — Services split across a network but still tightly coupled (shared DB, synchronous chains) — worst of both worlds.

**Domain core / entity** — The framework-free center of the codebase containing business rules and invariants.

**Driving / driven adapter** — Adapters that call into the app (primary) vs. adapters the app calls out to (secondary).

**Dual-write problem** — The hazard of writing to a database and a broker as two non-atomic operations.

**ESB (Enterprise Service Bus)** — SOA-era middleware that centralizes routing/transformation; criticized as a bottleneck ("smart pipes").

**Essential complexity** — Complexity inherent to the problem domain, not removable by better structure.

**Eventual consistency** — Different parts of a system may temporarily disagree, converging over time.

**Event** — An immutable, past-tense fact ("OrderPlaced"); contrast with command.

**Event sourcing** — Persisting an aggregate's state as an append-only log of events, deriving current state by replay.

**Event store** — The append-only, ordered database of domain events, supporting append (with optimistic concurrency) and load-by-stream.

**Fat controller** — An anti-pattern where a route handler absorbs business logic, data access, and side effects.

**Fitness function** — An automated check verifying an architectural property still holds.

**Hexagonal architecture (Ports and Adapters)** — Cockburn's model: domain at center, ports as interfaces, adapters plugging in from outside.

**Hybrid architecture** — A real system blending more than one architectural style.

**Idempotent consumer** — A consumer for which processing the same message twice produces the same result as once.

**In-process call** — A function call within one process; fast, cannot partially fail, needs no serialization.

**Layer vs. tier** — Layer is logical code organization; tier is physical deployment boundary.

**Leaky layer** — A layer exposing implementation details of the layer below it (e.g., ORM entities in an API response).

**Load balancer** — Distributes traffic across multiple stateless replica instances.

**Materialized view** — A precomputed, stored query result kept current as data changes; the typical shape of a CQRS read projection.

**Message broker** — Middleware (Kafka, RabbitMQ, SQS) decoupling producers from consumers in time and space.

**Microservice** — A small, independently deployable service owning its own data, communicating via defined contracts.

**Modular monolith** — A single deployable with enforced internal module boundaries and hidden internals.

**Monolith** — A system deployed as one process; describes deployment topology, not code quality.

**Onion Architecture** — Palermo's concentric-ring model, equivalent to hexagonal/clean.

**Operational tax** — The ongoing cost of running distributed services: discovery, tracing, pipelines, on-call burden.

**Orchestration** — Event-driven coordination via a central controller (saga coordinator) directing each step.

**Outbox pattern** — Solves the dual-write problem: write domain data and a pending event to the same DB transaction; a relay publishes to the broker.

**Port** — A domain-owned interface describing what the domain needs from the outside world.

**Projection** — A function/consumer that turns an event stream into a read model.

**Repository pattern** — A class encapsulating persistence logic behind a collection-like interface (find, save).

**Reversibility / blast radius** — How easily a decision can be undone, and how much of the system is affected if it's wrong.

**Saga** — A sequence of local transactions with compensating transactions, replacing a single ACID transaction across services.

**Scale to zero** — A FaaS platform tearing down all instances (and cost) when idle.

**Separation of concerns** — Each unit of code should have exactly one clear reason to change.

**Service contract** — The published, stable interface (API shape, SLAs, versioning) that consumers depend on.

**Snapshot** — A periodic checkpoint of computed aggregate state, avoiding full replay from the beginning.

**SOA** — Service-Oriented Architecture: enterprise services communicating via contracts, historically via an ESB.

**Strangler-fig migration** — Incrementally replacing a legacy system behind a facade, slice by slice, never a big-bang rewrite.

**Stream (event stream)** — The ordered sequence of all events for one aggregate instance.

**Team Topology** — A framework (Skelton & Pais) naming stream-aligned, platform, enabling, and complicated-subsystem teams.

**Temporal decoupling** — Producer and consumer of an event need not run at the same time.

**Temporal query** — Asking what an aggregate's state was at a past point in time, answered by replaying events up to it.

**Vendor lock-in** — Dependence on a cloud provider's proprietary APIs/bindings, making migration costly.
