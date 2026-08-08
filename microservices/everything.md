Microservices. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/high-level-lesson.md)
5. [The Default Is A Monolith](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L01-the-default-is-a-monolith.md)
6. [The Operational Tax Named](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L02-the-operational-tax-named.md)
7. [Boundaries From Business Capability](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L03-boundaries-from-business-capability.md)
8. [Data Ownership And The Shared Database Trap](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L04-data-ownership-and-the-shared-database-trap.md)
9. [Synchronous Vs Asynchronous Communication](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L05-synchronous-vs-asynchronous-communication.md)
10. [Discovery Gateways And The Edge](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L06-discovery-gateways-and-the-edge.md)
11. [Resilience Against Partial Failure](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L07-resilience-against-partial-failure.md)
12. [The Dual Write Problem And Distributed Consistency](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L08-the-dual-write-problem-and-distributed-consistency.md)
13. [Observability And Operating The System](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L09-observability-and-operating-the-system.md)
14. [Strangler Fig Migration And The Whole Case](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/lessons/L10-strangler-fig-migration-and-the-whole-case.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/microservices/dictionary.md)


Part 1. Index.

Microservices, Service Boundaries & Inter Service Communication.
Split a system only when the org pressure justifies the operational tax, and when you do, get the boundaries, data ownership, and comms right.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the default is a monolith
L02: the operational tax, named
L03: boundaries from business capability
L04: data ownership and the shared database trap
L05: synchronous vs asynchronous communication
L06: discovery, gateways, and the edge
L07: resilience against partial failure
L08: the dual write problem and distributed data consistency
L09: observability and operating the distributed system
L10: strangler fig migration and the whole case


Part 2. Rubric.

Microservices, Service Boundaries & Inter Service Communication.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, under pressure, without Googling the framework, not by what you've read or could reconstruct with an hour of prep. The levels are capability anchors, not knowledge checklists. This topic punishes confidence more than most: distributed systems fail in ways that look fine in the demo and catastrophic in production, and the single most expensive mistake, splitting too early into a distributed monolith, feels like good engineering while you're doing it. Be honest. Inflating your score here means you'll learn the hard lessons from an incident channel instead of from this ladder.


Part 3. Concepts.

Microservices, Service Boundaries & Inter Service Communication.

A guided ladder from first principles to architect level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle, a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it. A theme runs the whole way up: the default is a modular monolith, and every step toward distribution must earn its keep against a real operational tax.

Rung 1, Beginner The Default Is a Monolith.

Cluster: What a microservice is, and why you probably don't want one yet

A microservice is an independently deployable unit that owns its own data and is reachable only through an API, never by another service reaching into its database. That independence is the entire point: it lets many teams ship on their own schedules without coordinating one giant release. But independence is not free. The moment you split one process into many, every former function call that crosses the new boundary becomes a network call, and a network call can be slow, can fail, can succeed while its response is lost, and runs without the transactional safety net you used to get for free. This is the operational tax. For a new system, a single team, or an unclear domain, the right default is a monolith, and specifically a modular monolith, where you enforce clean internal boundaries in code so you keep the option to split later without paying the tax today.

The distributed monolith trap is the failure that haunts this entire topic: you do the work of splitting into services but keep the services so coupled, sharing a database, calling each other synchronously for every operation, deploying in lockstep, that you pay the full operational tax and receive none of the independence benefit. It is worse than the monolith you started with. Recognizing that microservices solve an organizational scaling problem, not a code quality problem, is the foundational move of this guide.

Handle: Write a half page note contrasting a function call and a network call across four axes, speed, reliability, transactionality, observability, with one concrete sentence per cell on what changes when the call crosses a process boundary. End with two or three sentences naming, in your own words, what microservices actually buy and who should not adopt them yet.

Rung 2, Beginner The Operational Tax, Named.

Cluster: The eight fallacies and what you pay at every boundary

Before you can decide where to put a boundary, you need a visceral sense of what a boundary costs. The classic framing is the eight fallacies of distributed computing, the assumptions that quietly bite you: the network is reliable, latency is zero, bandwidth is infinite, the network is secure, topology doesn't change, there's one administrator, transport cost is zero, the network is homogeneous. Each fallacy predicts a concrete failure: assuming the network is reliable means you forgot a timeout; assuming latency is zero means a chatty service to service loop that was instant in process now takes seconds; assuming topology is stable means hardcoded addresses that break the first time an instance moves.

The practical translation is this: an in process call is fast, reliable, transactional, and trivially observable; a remote call is none of those by default and you must engineer each property back in. This rung is about internalizing that asymmetry so deeply that "just call the other service" stops sounding free. It also sets up everything above: timeouts and retries (Rung 7) exist because the network isn't reliable; the dual write problem (Rung 8) exists because you lost transactionality; distributed tracing (Rung 9) exists because you lost observability.

Handle: Produce a one line per fallacy table for all eight fallacies of distributed computing. For each, write the fallacy, the concrete failure it predicts in a service to service system, and the rung/pattern later in this guide that exists to counter it.

Rung 3, Novice Boundaries From Business Capability.

Cluster: Bounded contexts, cohesion, and the layer service anti pattern

A service boundary is a decision about where to cut, and the worst way to cut is along technical layers, a "data service," a "business logic service," a "presentation service." That guarantees every feature change touches every service and reintroduces tight coupling with extra network hops. The right cut follows business capability: order management, inventory, billing, notifications, each a slice the business would recognize. The conceptual tool is the bounded context from domain driven design: a region of the domain where each term has exactly one meaning (a "customer" in billing is not the same shape as a "customer" in support), bound by a ubiquitous language that the team and the code share.

The heuristic is high cohesion inside a boundary and low coupling across it. The strongest signal that a boundary is wrong is a single user action that requires a synchronous chain through three services to complete, that means the thing you split was actually one cohesive capability. A context map names how contexts relate: a shared kernel they both depend on, a customer/supplier flow where one serves the other, or an anticorruption layer that translates a messy external model into your clean internal one. You don't need every relationship perfect; you need boundaries that let one capability change without forcing the others to.

Handle: Take a sample domain (e.g., an e commerce or ticketing system) and produce a context map: 3, 6 bounded contexts named by business capability, a one line ubiquitous language note per context (the key term and what it means here), and the relationships between them. Mark any boundary you're unsure about and state the user action that would expose it as wrong.

Rung 4, Novice Data Ownership and the Shared Database Trap.

Cluster: Private data per service, and why a shared DB collapses the architecture

The single most important rule in microservices is also the most often violated: each service owns its data privately, and no other service touches that store directly, all access goes through the owning service's API or its published events. A shared database is the classic way a microservices migration quietly becomes a distributed monolith. When two services read the same tables, a schema change in one breaks the other, deploys must be coordinated again, and you can no longer scale or evolve them independently, you've paid the operational tax and kept all the coupling.

Owning data privately forces a tradeoff that beginners find uncomfortable: you must duplicate and denormalize data across services. The inventory service can't JOIN against the user table anymore. Instead, a service keeps a local, read only copy of the slices of other services' data it needs, kept fresh by subscribing to events ("OrderPlaced", "UserAddressChanged") or by periodic sync. A cross service JOIN or a foreign key across a service line is a design smell, it means the boundary isn't real. Accepting controlled duplication is the price of independence, and learning to keep those copies eventually consistent without lying to the user is a skill that recurs all the way up the ladder.

Handle: For the contexts from Rung 3, write a data ownership map: list the core entities, assign each to exactly one owning service, and for every place another service needs that data, specify how it gets it (synchronous API call vs local replica fed by events). Flag every cross service JOIN or foreign key in a naive design and rewrite it as an API or event alternative.

Rung 5, Intermediate Synchronous vs Asynchronous Communication.

Cluster: Request/response vs messaging; REST, gRPC, events, and commands

With boundaries and data ownership settled, the next decision is how services talk. Synchronous request/response (REST over HTTP, or gRPC) is intuitive, the caller waits for an answer, but it creates temporal coupling: the caller is only as available as the callee, and a synchronous chain of three calls multiplies both latency and failure probability. Asynchronous communication (message queues, event streams) breaks that coupling: the sender drops a message and moves on, the system absorbs load spikes, and a downstream outage delays work rather than failing the user. The price is eventual consistency, harder debugging, and having to reason explicitly about ordering and duplicate delivery.

A clarifying distinction is commands versus events. A command is a directed request that something should happen ("ChargePayment"), it has one intended handler and expects to be carried out. An event is a statement that something did happen ("PaymentCharged"), it's broadcast, and any number of services may react or none. Commands often suit synchronous or queued point to point delivery; events suit publish/subscribe and are the backbone of decoupled, eventually consistent systems. Within synchronous choices, pick on the merits: gRPC for tight, fast, strongly typed internal contracts and streaming; REST for broad compatibility, caching, and human debuggable surfaces, not by fashion.

Handle: For three interactions in your sample system, decide synchronous vs asynchronous and justify each from temporal coupling, consistency needs, and failure tolerance. For each, label whether the message is a command or an event, and for the synchronous ones, choose REST or gRPC with a one line reason.

Rung 6, Intermediate Discovery, Gateways, and the Edge.

Cluster: How services find each other and how the outside world gets in

In a system where instances start, stop, scale, and move, hardcoding addresses is a non starter, that's the "topology changes" fallacy made concrete. Service discovery solves it: services register in a registry (or the platform's DNS), and callers look up healthy instances at call time. You'll distinguish client side load balancing (the caller picks an instance from the registry) from server side (a load balancer or platform routes for you), and understand why health information must feed discovery so traffic avoids dead instances.

At the system's edge sits the API gateway: a single, stable front door over a shifting internal topology. It terminates client TLS, authenticates and rate limits, routes requests to the right service, and can aggregate responses, so each individual service doesn't reimplement those cross cutting concerns. This is where the north south / east west distinction earns its keep: north south traffic flows between clients and the system through the gateway (untrusted, needs heavy auth and throttling); east west traffic flows service to service inside the trust boundary (different security model, often a service mesh's job). Two cautions define maturity here: the gateway is a single point of failure you must make highly available, and it must stay thin, the moment business logic accumulates in the gateway, you've built a new monolith at the worst possible place.

Handle: Draw the edge and discovery picture for your sample system: show the API gateway and list the cross cutting concerns it owns; mark north south vs east west paths; and describe how an internal service locates another (registry/DNS, client vs server side balancing). Note one thing you are deliberately keeping out of the gateway and why.

Rung 7, Advanced Resilience Against Partial Failure.

Cluster: Timeouts, retries, circuit breakers, bulkheads, graceful degradation

The defining reality of distributed systems is partial failure: at any moment some dependencies are down or, worse, slow, while the rest are healthy. The whole resilience toolkit exists to keep a partial failure from becoming a total one. Every remote call needs a timeout, a call that can wait forever is a latent outage that will eventually consume all your threads. Retries with exponential backoff and jitter recover from transient blips, but they're only safe on idempotent operations (or you must make the operation idempotent first), and a naive retry can turn a hiccup into a self inflicted denial of service. The circuit breaker watches failure rates and "trips" to stop sending calls to a dependency that's clearly down, giving it room to recover and failing fast instead of piling up.

Bulkheads isolate resource pools, separate thread/connection pools per dependency, so one slow downstream can't exhaust everything and sink the whole service, the way watertight compartments keep a breached hull afloat. Graceful degradation and fallbacks let a non critical dependency's outage produce a cached value or a sensible default instead of a hard error. The advanced skill is seeing how these interact: a too loose circuit breaker plus aggressive retries is a retry storm; the most dangerous state isn't "down" (fast, obvious, breaker friendly) but "slow," which sails past naive health checks and silently drains capacity upstream. You design against latency, not just errors.

Handle: Write a resilience spec for one synchronous call path from Rung 5: timeout value with rationale, retry policy (count, backoff, jitter, and an idempotency note), circuit breaker thresholds, the bulkhead/isolation choice, and the fallback behavior when the dependency is unavailable. Add a sentence on the "slow, not down" failure and how your spec handles it.

Rung 8, Advanced The Dual Write Problem and Distributed Data Consistency.

Cluster: Outbox, sagas, idempotency, and life without distributed transactions

Once a service must both change its own data and tell the rest of the system, the dual write problem appears: updating the database and publishing an event are two separate operations, and a crash between them leaves the system lying, either the data committed but no event fired (downstream never learns) or the event fired but the transaction rolled back (downstream acts on something that never happened). You can't wrap both in one transaction because the message broker isn't in your database. The transactional outbox pattern solves it: write the event into an outbox table in the same local transaction as the state change, then a separate relay reliably publishes outbox rows. The atomic local transaction guarantees the event exists if and only if the data changed.

Across services, a single business operation that spans several services (place order becomes reserve inventory becomes charge payment) can't use one ACID transaction. The saga pattern replaces it with a sequence of local transactions, each with a compensating action to undo the prior step on failure (refund the charge, release the reservation). Choreography wires this through events, each service reacts to the previous one's event, decentralized but harder to follow; orchestration uses a central coordinator that drives the steps explicitly, easier to reason about but a new component to own. Because the realistic delivery guarantee is at least once, every consumer must be idempotent, processing the same message twice yields the same result, typically via dedup keys. And you reason about ordering explicitly rather than assuming messages arrive in the order they were sent.

Handle: Take one multi service operation in your sample system. Diagram it as a saga: list each local transaction, its compensating action, and whether you'd use choreography or orchestration (with a reason). Mark the one place a dual write occurs and specify the outbox solution. State how each consumer is made idempotent (the dedup key) and one ordering assumption you must not make.

Rung 9, Expert Observability and Operating the Distributed System.

Cluster: Tracing, metrics, logs, health checks, and finding the slow hop

When a request fans out across many services, the question "why was this slow?" has no answer from any single machine's logs. Observability is what makes a distributed system debuggable. Distributed tracing propagates a trace/correlation context across every hop so one request's journey through N services becomes a single connected timeline, you can see exactly which span was slow. Tracing is one of three complementary signals: traces answer "what happened to this request," metrics answer "what's the aggregate rate/error/health right now," and logs answer "what discrete event occurred here." Knowing which to reach for is the core operating skill, you don't grep logs across ten services for a latency problem a trace would show in seconds.

Health checks come in two flavors the platform treats differently: liveness ("is the process wedged and in need of a restart?") and readiness ("is it ready to receive traffic right now?"), confusing them causes both needless restarts and traffic sent to cold instances. The RED method (rate, errors, duration) per service gives a fast read on health, but only if you watch percentiles: averages hide the tail, and tail latency is what users feel and what propagates backpressure upstream as one slow dependency fills every caller's queues. Expert operation means catching a cascading failure early, reading a flame of spans down to the offending hop, and moving from a metric anomaly to a root cause without blame and without guessing.

Handle: Design the observability plan for your sample system: how trace context is propagated across hops; the top metrics per service (frame them as RED, with percentiles, not averages); what goes in structured logs vs a trace; and your liveness vs readiness checks. Then write a short "given a slow request, here's the order in which I'd consult traces/metrics/logs" runbook.

Rung 10, Master Strangler Fig Migration and the Whole Case.

Cluster: Extracting from a monolith safely, or deciding not to

The capstone is taking a real monolith and laying out a safe path to services, or deciding with evidence that it shouldn't be split at all. The big bang rewrite, pause features, rebuild as microservices, switch over, is the pattern that reliably fails, and you should be able to argue against it from first principles (you carry all the risk to the end and ship nothing in between). The strangler fig pattern is the alternative: put a façade in front of the monolith, peel off one capability at a time behind it, run the old and new paths in parallel, verify, then route traffic to the new service, shrinking the monolith gradually while it keeps serving. The sequencing matters enormously: untangle data ownership first (the hardest, least reversible part, a capability still reading the monolith's tables isn't really extracted), then settle communication contracts, then cut over with expand contract migrations and feature flags that allow rollback at every step.

Mastery is holding the entire picture at once and defending its size: boundaries drawn from business capability (Rung 3), strictly private data per service (Rung 4), a deliberate sync/async mix (Rung 5), discovery and a thin gateway at the edge (Rung 6), resilience patterns sized to the failure modes that actually exist (Rung 7), the dual write and saga solutions where operations span services (Rung 8), and end to end observability (Rung 9), all composed so the pieces reinforce rather than fight. And the senior judgment that ties it together: knowing which parts to deliberately leave as a modular monolith because the organizational pressure that justifies the operational tax isn't there yet. The architect's answer to "why isn't this more microservices?" is as important as the answer to "why is this one a service?"

Handle: Produce a migration dossier for a sample monolith: a strangler fig plan that extracts at least two capabilities (façade, parallel run, data ownership first sequencing, expand contract steps, rollback at each stage); a one paragraph argument against doing it as a big bang rewrite; and a synthesis section showing how your boundaries, data ownership, communication mix, edge, resilience, consistency, and observability decisions cohere. End with an explicit defense of one capability you are keeping in the monolith and the trigger that would change that.


Part 4. High Level Lesson.

Microservices, Service Boundaries & Inter Service Communication.

Microservices are a way of building a system as many small, independently deployable units instead of one big process. Each unit owns its own data and is reachable only through an API. That's the whole architecture in one sentence, but the sentence hides an enormous amount of engineering cost, and this guide's central theme is learning to see that cost clearly before you pay it. By the end of level 10 you'll be able to: decide whether a system should be a monolith or services at all; draw service boundaries that hold up under pressure; decide what data each service owns and how others get at it; choose sync vs async communication deliberately; wire up discovery and a gateway at the edge; design for partial failure; solve the dual write and multi service transaction problem; make a distributed system debuggable; and migrate a real monolith safely, or argue convincingly that you shouldn't.

The ten levels build on each other in a strict line. Levels 1, 2 build the foundational mental model (what you're trading away when you distribute). Levels 3, 4 decide where the cuts go and who owns what data, the two decisions that are hardest to undo. Levels 5, 6 decide how services talk and find each other. Levels 7, 9 are the operating discipline once things are live: resilience, consistency, observability. Level 10 is synthesis, taking a real monolith through the whole framework, or defending why parts of it should stay put.

How to use this lesson: Read it top to bottom once for the full arc, then use it as a live reference, when you're about to draw a boundary, choose sync vs async, or design a resilience policy, jump to that level's "Teaching" section and use the "Prove it" prompt as a real exercise. Ask questions out loud as you go; this was built to be talked through.

The 10 Level Map.

Level 1, The Default Is a Monolith.

Capability: Explain what a microservice actually is, and why you probably don't want one yet. Know the default for a new system or small team is a single deployable (ideally a modular monolith), and that microservices buy organizational scaling at the price of an operational tax. Name the distributed monolith trap even before you can diagnose it.

Cluster: microservice (three defining properties), monolith, modular monolith, distributed monolith, operational tax, Conway's Law, the coarseness spectrum, greenfield decision criteria.

Teaching.

A microservice has three properties that must all hold simultaneously: it is independently deployable (you can ship a new version without redeploying anything else); it owns its data privately (no other service reaches into its database, API or events only); and it is reachable only through a well defined interface (HTTP, gRPC, or messaging, never "just import the class"). Miss any one of these and you don't have a microservice, you have a piece of a distributed monolith that happens to run in its own process.

The insight most introductions skip: microservices solve a people coordination problem, not a code quality problem. A monolith eventually creates a deployment bottleneck, one team's half finished refactor or broken CI blocks everyone else's ship date. Microservices dissolve this by making deployment boundaries match team boundaries, so one team's release has zero dependency on another's. This is Conway's Law in action: system architecture mirrors the organization's communication structure, and microservices deliberately exploit this by making service boundaries track team boundaries (the "inverse Conway maneuver"). The direct implication: if you have one team, or two teams sharing a sprint, the bottleneck microservices solve doesn't exist yet, and you're paying the tax for nothing.

That tax, previewed here and unpacked fully at Level 2, hits four properties that a function call gives you for free: speed (nanoseconds becomes milliseconds), reliability (one failure mode becomes dozens), transactionality (automatic becomes requires sagas/outbox), and observability (one stack trace becomes distributed tracing required).

The smart default is the modular monolith: one deployable, internally divided into modules with clean explicit interfaces and no cross module database access. It costs nothing extra to build (good module structure is just good engineering), keeps full operational simplicity (one build, one deploy, one observable stack trace), and, critically, preserves the option to extract a service later without first untangling a mess. Moving right on the monolith becomes services spectrum should be driven by named, observed pressure (a real deploy bottleneck you've experienced, a specific component with genuinely different scaling needs), never by "it's the modern way" or unclear domain speculation.

The recurring villain of the entire guide is the distributed monolith: a system that runs as multiple processes (paying the full network/deployment/observability tax) but is so coupled, shared database, synchronous chains, implicit deploy dependencies, that it captures none of the independence benefit. It is worse than the monolith you started with, and it is the single most common outcome of splitting before the domain or the team pressure is understood. Three greenfield questions catch this before it happens: how many teams will actually block each other on deploys; how well is the domain understood (cutting boundaries before you know what's stable guarantees wrong cuts); and what is the specific, named scaling pressure (not "we might need to scale"). If none of the three are present, default to a modular monolith and set an explicit extraction trigger for later.

Prove it: Write a half page note contrasting a function call and a network call across speed, reliability, transactionality, and observability, one concrete sentence per cell on what changes when the call crosses a process boundary. End with two or three sentences naming what microservices actually buy and who should not adopt them yet.

Level 2, The Operational Tax, Named.

Capability: Enumerate, in plain English, exactly what you pay when a function call becomes a network call. Describe all eight fallacies of distributed computing and point to a concrete failure each one predicts.

Cluster: the eight fallacies of distributed computing, the four property asymmetry (speed/reliability/transactionality/observability), tax by distance, partial failure, idempotency (introduced), correlation ID (introduced).

Teaching.

An in process call is fast (nanoseconds), reliable (executes or throws, one failure mode), transactional (shares the caller's transaction context automatically), and observable (one stack trace, chronological logs). None of this survives a network hop for free. The eight fallacies of distributed computing are the specific false assumptions that quietly cost you each of these properties:
The network is reliable, it isn't; packets drop, connections get torn down mid request. Failure mode: an unbounded wait blocks a caller's thread pool until the whole service is unresponsive. Countered by Level 7 (timeouts, retries, circuit breakers).
Latency is zero, round trips cost single digit ms same datacenter, tens cross AZ, 50, 200ms cross region. Failure mode: an N+1 loop of remote calls that was instant locally becomes a multi second operation. Countered by Level 3/4 (boundary and data design, if you're making N remote calls to answer one question, the boundary may be wrong).
Bandwidth is infinite, payloads cost real money and latency; returning "everything" instead of what's needed compounds at scale. Countered by lean, intentional response contracts (Level 6's BFF pattern).
The network is secure, the internal perimeter is not a fortress; unauthenticated east west calls let one compromised service impersonate any other. Countered by mTLS / zero trust, typically via a service mesh (Level 6).
Topology doesn't change, containers get rescheduled, IPs change on every deploy; hardcoded addresses break silently. Countered by service discovery (Level 6).
There is one administrator, independently deployed teams drift out of sync on schema; a field rename can silently null out data downstream. Countered by backward compatible, additive only schema evolution and contract testing (Level 5/8).
Transport cost is zero, serialization, TLS handshakes, and connection setup are real overhead at volume. Countered by connection pooling and binary protocols like gRPC where it matters (Level 5).
The network is homogeneous, polyglot services disagree on serialization/date formats; a Go epoch int parsed as an ISO string silently zeroes every timestamp. Countered by explicit versioned schemas and anticorruption layers (Level 3/5).

These distribute across the four property asymmetry: speed (fallacies 2, 7), reliability (1, 5), transactionality (1, combined with separate databases, no free distributed transaction, hence sagas and the outbox at Level 8), and observability (8, broadly, requires distributed tracing at Level 9).

The tax also varies by distance: same process (nothing lost) becomes same machine different process (sub millisecond, still needs serialization) becomes same datacenter (the typical microservices case, full tax applies) becomes cross AZ (climbing latency) becomes cross region (50, 200ms, qualitatively different, pushes you toward async and eventual consistency). Same datacenter and global microservices are genuinely different engineering problems.

Two concepts to carry forward: idempotency, an operation is safe to retry only if repeating it produces the same result as doing it once (this becomes essential at Level 7 and 8), and partial failure, the defining reality that some parts of a distributed system are down or slow while others are fine, unlike a monolith's all or nothing crash.

Prove it: Produce a one line per fallacy table for all eight fallacies: the fallacy, the concrete failure it predicts in your system, and the rung/pattern that counters it.

Level 3, Boundaries From Business Capability.

Capability: Take a domain and propose service boundaries that follow business capability and bounded context, not technical layers. Use the cohesion/coupling heuristic and the synchronous chain smell to validate a cut.

Cluster: business capability, layer service anti pattern, bounded context, ubiquitous language, cohesion/coupling, the synchronous chain wrong boundary signal, context map (shared kernel, customer/supplier, anticorruption layer), the coarseness spectrum, event storming lite.

Teaching.

The worst way to cut a service boundary is along technical layers, a "database service," a "logic service," a "UI service." This guarantees every feature touches every layer service, because business capabilities inherently span all layers; you get lockstep deploys forever. The right cut is along business capability, order management, inventory, billing, notifications, each a slice the business itself would recognize. When a service owns a full capability, its layers (data, logic, interface) become internal implementation details rather than boundary lines, and a feature like "on order placement, decrement inventory and email the customer" becomes one service acting and two others reacting to an event, no coordinated deploy required.

The precision tool underneath this is the bounded context (from domain driven design): a region of the system where every term has exactly one meaning. "Customer" in Billing (a legal entity with a payment method) is not "Customer" in Support (a person with a ticket history), they're allowed to be different models of the same real world thing because they serve different concerns. The ubiquitous language, the vocabulary the team and the code share within a context, is your seam finder: when the same real world concept starts being called something different, or a shared word starts meaning something different, in different parts of the business conversation, that's a boundary. Trying to unify it into one canonical entity (a 47 field "Customer" everyone fights over) is fighting the domain.

The validating heuristic is high cohesion inside, low coupling across: ask how many services you'd have to touch to change how orders are taxed. One = probably right. Four = probably wrong. The single strongest wrong boundary signal is a synchronous chain through three or more services to complete one user action, it means what you split was actually one cohesive capability, now forced to coordinate synchronously to reassemble itself.

A context map documents relationships between bounded contexts: shared kernel (two teams deliberately co own a small stable slice of model, use sparingly), customer/supplier (the downstream customer consumes the upstream supplier's published contract, the most common relationship), and anticorruption layer (a translation membrane a downstream context builds so a messy upstream/external model can't corrupt its own clean language).

On granularity: start coarse, split later. Splitting a well bounded coarse service is a deliberate refactor along a clear seam; merging fine grained services that turn out wrong requires dismantling contracts and re migrating data, vastly more expensive. Conway's Law again: the right granularity of services tracks the right granularity of independent teams, not entity count. A lightweight technique for finding capability clusters is event storming lite: narrate the domain as past tense events ("Order was placed," "Payment was confirmed"), then group events that share ownership and language, the groupings are candidate bounded contexts, and the points where a concept's name changes as it crosses groups are candidate seams.

Prove it: Produce a context map for a sample domain: 3, 6 bounded contexts named by business capability, a one line ubiquitous language note per context, the relationships between them, and one boundary you're unsure about plus the user action that would expose it as wrong.

Level 4, Data Ownership and the Shared Database Trap.

Capability: State and defend the rule that each service owns its data privately; recognize a shared database as the classic way microservices quietly become a distributed monolith; know how to keep replicas fresh and when a synchronous call is required instead.

Cluster: data ownership, database per service, the shared database trap, denormalization/duplication as a deliberate tradeoff, event fed local replicas, eventual consistency, cross service JOINs and soft vs hard foreign keys, schema per service (transitional).

Teaching.

The single most important, and most often violated, rule: exactly one service owns each piece of data; no other service reads or writes that store directly. All access goes through the owning service's API or its published events. A shared database is the classic silent path back to a distributed monolith: a schema change in one team's table breaks another team's queries, deploys must be coordinated again, and independent scaling dies because the resource being scaled is shared. The blast radius of any problem becomes the entire database, not one service.

Accepting this rule forces something that feels wrong to anyone trained on normalized relational design: you must duplicate and denormalize data across services, deliberately, as a feature, not a bug. Once Orders and Customers are separate services with separate databases, the old JOIN is gone. You have exactly two options for cross boundary data: a synchronous API call (fresh, authoritative, but creates runtime coupling to the owning service's availability) or a local, event fed replica (query without a network call, at the cost of staleness, the consuming service subscribes to events like CustomerAddressUpdated and updates its own private projection). Neither is free, but both are far better than sharing a database because the dependency becomes explicit, versioned, and negotiable, the owning service can change its internals freely as long as its API/event contract holds.

The decision between the two mechanisms is driven by one question: how bad is it if this data is a few seconds/minutes/hours stale for this specific use case? Displaying a shipping address on an order can tolerate staleness; checking whether a payment method is currently valid before charging cannot, that's a synchronous call case. This is eventual consistency in practice, and it demands honesty: know, for every field you show, whether it's authoritative or a replica, and never treat a replica as a source of truth for a consequential write (charging a card, committing inventory).

A cross service JOIN or a hard foreign key crossing a service boundary is always a design smell, it means either the data is still effectively shared, or the boundary itself is wrong (if two services constantly need to join their data, maybe they're one capability cut wrong, per Level 3). The fix is always one of: move the query to whichever service actually owns the combined need, maintain a local replica and "join" in application code, or expose a purpose built API endpoint. A soft foreign key, storing another service's ID with no DB level constraint, is fine; a hard FK constraint across services is not. The strict target is full database per service; schema per service within one instance is an acceptable transitional stop, but discipline erodes under deadline pressure, so it shouldn't be permanent.

Prove it: Write a data ownership map: list core entities, assign each exactly one owning service, and for every cross service need specify the mechanism (sync call vs event fed replica). Flag every cross service JOIN or foreign key in a naive design and rewrite it.

Level 5, Synchronous vs Asynchronous Communication.

Capability: Choose sync vs async per interaction and justify it from temporal coupling, consistency needs, and failure tolerance. Distinguish commands from events. Choose REST vs gRPC on the merits.

Cluster: temporal coupling, synchronous request/response, asynchronous messaging (queues, event streams), commands vs events, pub/sub, REST vs gRPC, the chained sync anti pattern, at least once delivery (introduced), message ordering (introduced).

Teaching.

Synchronous request/response creates temporal coupling: the caller's availability becomes bounded by the callee's. This has compounding costs, latency multiplies across a chain (a checkout that syncs through payment becomes inventory becomes fraud becomes loyalty pays the sum, plus variance, of all four); failure probability multiplies (five services at 99.9% availability chained synchronously combine to roughly 99.5%); deployment becomes choreographed (a breaking change in B forces A to update in lockstep, the distributed monolith smell again); and critically, slow is worse than down, a hard failure fails fast, but a slow but up dependency lets callers block, drain thread pools, and cascade the failure upward. Sync is still the right choice when the caller genuinely cannot proceed without the answer (payment authorization), needs strong consistency (creating an account), or the callee is fast and reliable enough that the coupling cost is low in practice.

Asynchronous messaging decouples the sender's availability from the receiver's, the sender drops a message and moves on, absorbing traffic spikes that would otherwise overwhelm a downstream service. The cost is real: eventual consistency (a window where the system wide state doesn't reflect one coherent truth), harder debugging (no natural call stack, requires distributed tracing, Level 9), and the need to explicitly design for at least once delivery (most brokers guarantee delivery but not exactly once, so duplicate delivery is normal) and for message ordering not being globally guaranteed (only within a partition/queue at best).

The command vs event distinction is one of the most important and most blurred concepts here. A command is directed intent, "do this" (ChargePayment), with exactly one intended handler; sending it still creates coupling (the sender must know the recipient exists). An event is a broadcast fact, "this happened" (PaymentCharged), with zero to many reactors; the publisher doesn't know or care who's listening, which is what makes event driven pub/sub genuinely decoupling, a new subscriber can be added six months later without touching the publisher. The critical pitfall is using event infrastructure with command semantics (assuming exactly one consumer of a broadcast topic), if that consumer crashes or a second one accidentally subscribes, behavior becomes unpredictable.

For synchronous choices, pick REST vs gRPC on the merits, not fashion. REST (HTTP, JSON): universal tooling, cacheable, human debuggable, no compile time schema enforcement, verbose payloads, the right default, especially crossing trust boundaries. gRPC (HTTP/2, protobuf): compile time enforced typed contracts, binary efficiency, native streaming, but far less human debuggable and requires infrastructure that supports HTTP/2, reach for it when you have tight internal contracts at real volume or need streaming, not because it "sounds more sophisticated."

The chained sync anti pattern: a request that fans out through several unnecessary synchronous hops for work the user doesn't need to wait on. The fix is either async fan out (do the one synchronous call that matters, then publish a single event for everything downstream to react to on its own time) or a boundary redraw (if A must always synchronously call B must always call C, maybe they're one capability cut wrong, Level 3's diagnostic resurfaces).

Prove it: For three interactions in a sample system, decide sync vs async with justification, label command or event, and for synchronous ones choose REST or gRPC with a one line reason.

Level 6, Discovery, Gateways, and the Edge.

Capability: Explain how services find each other without hardcoded addresses, and the API gateway's role as the system's one stable front door. Distinguish north south from east west traffic and know why the gateway must stay thin.

Cluster: service discovery, service registry, health checks (liveness vs readiness), client side vs server side load balancing, API gateway, cross cutting concerns, north south vs east west traffic, Backend for Frontend (BFF), service mesh, gateway as SPOF, the fat gateway anti pattern.

Teaching.

Hardcoding an address is a bet against reality: instances scale, restart on new IPs, or get rescheduled during rolling deploys, the "topology doesn't change" fallacy made concrete, and it breaks silently at the worst time. Service discovery solves it via two halves: registration (an instance announces its address and health on startup; deregisters on shutdown or crash) and lookup (a caller asks a service registry, or the platform's own DNS, "give me a healthy instance of X" rather than reading a hardcoded value). Health information must feed discovery, an unhealthy instance still in the pool is actively harmful. This is where liveness ("is the process alive?") and readiness ("is it ready for traffic right now?") diverge: an instance can be alive but still warming a cache and thus not ready. Discovery should route only to instances that are both.

Once the registry returns multiple healthy instances, someone picks which one gets a given call, client side load balancing (the caller holds the instance list and picks, more control but every client needs the logic) vs server side load balancing (caller hits one stable address; a load balancer or platform VIP decides, simpler callers, an extra hop). Modern container platforms usually provide server side balancing via DNS/VIPs for free.

The API gateway solves a different problem: how the outside world reaches the system at all. Without it, every service duplicates TLS termination, auth, rate limiting, and CORS handling, inconsistently. The gateway owns these cross cutting concerns once, centrally: TLS termination, authentication, rate limiting, request routing, and sometimes response aggregation. None of this is domain logic, the gateway doesn't know what an order is.

This maps directly to the north south vs east west distinction. North south is client to system traffic crossing the perimeter, untrusted by definition, heavy auth and rate limiting, the gateway's home turf. East west is service to service traffic inside the trust boundary, different security model, higher volume, lower latency, and it should bypass the gateway entirely and use discovery directly; routing internal calls through the gateway adds latency, creates a bottleneck, and blows up the blast radius of any gateway problem. East west concerns (mTLS, retries, observability) at scale are handled by a service mesh (sidecar proxies), additional infrastructure worth adding only once east west reliability/observability is a genuine, felt pain, not by default.

Two maturity markers close this level. First: the gateway must stay thin. The moment routing rules start referencing business concepts (customer tier, order state), you've built a new monolith at the single worst possible location, the entry point for all external traffic. When different clients need meaningfully different shapes of the same data, the answer is a Backend for Frontend (BFF), a thin, client specific composing service, not gateway logic. Second: the gateway is a potential single point of failure (SPOF) and must be treated as critical infrastructure from day one, multiple stateless instances, a load balancer in front, zero downtime deploys.

Prove it: Draw the edge and discovery picture for a sample system: the gateway with its cross cutting concerns listed, north south vs east west paths marked, how an internal service locates another, and one thing you're deliberately keeping out of the gateway and why.

Level 7, Resilience Against Partial Failure.

Capability: Design for partial failure using timeouts, retries with backoff/jitter, circuit breakers, bulkheads, and graceful degradation, and understand how these interact, especially around the "slow, not down" failure mode.

Cluster: partial failure, timeout, retry + exponential backoff + jitter, idempotency key, circuit breaker (closed/open/half open), bulkhead, graceful degradation and fallback, retry storm, the slow vs down asymmetry, backpressure.

Teaching.

Partial failure, some dependencies down or slow while others are healthy, is the defining reality of distributed systems, and the most dangerous version isn't "down," it's slow: a naive health check reports "alive" while a hanging dependency drains your caller's thread pool one blocked request at a time until the whole service goes dark, silently, because nothing looked like an error until it was total.

Four interlocking patterns form the defense, and they must be tuned together, not independently.

Timeout is the mandatory first line: a maximum wait, after which you give up and handle the failure yourself. Without one, you're implicitly promising to wait forever, handing a thread to a dependency permanently. Derive the value from the dependency's own P99 latency plus a buffer (roughly 2, 3x), not from a framework default, which is usually absent or absurdly long. Set both a connect timeout and a read timeout; a connection can succeed and then hang before the first response byte.

Retries recover transient blips (a dropped packet, a momentary restart) but amplify load if done naively, many callers retrying a struggling dependency simultaneously can turn a slowdown into a full outage (a retry storm). The fix is exponential backoff with jitter: each retry waits longer than the last (doubling, capped), and jitter randomizes the wait so callers don't retry in synchronized waves. Retries are only safe on idempotent operations, repeating them must produce the same outcome, enforced via a server side idempotency key the client attaches so the server can detect and discard duplicates. Cap retries at two or three; more suggests you're papering over a structural problem.

The circuit breaker wraps a dependency and tracks its recent failure rate across three states: closed (normal, passing through, counting failures), open (tripped, fails every call immediately without a network attempt, deliberately, to free threads and give the dependency room to recover), and half open (a probe state after a cool down that tests with a few real requests and either closes again or re opens). Thresholds need real calibration, too sensitive trips on noise; too loose never protects anything, commonly a minimum request volume combined with a failure rate threshold over a rolling window. A breaker still needs the timeout underneath it, because a hanging call only becomes a countable "failure" once its timeout fires.

Bulkheads contain the blast radius by isolating resource pools (thread pools, connection pools, or concurrency limits) per dependency, named after a ship's watertight compartments, so a slow dependency can drain only its own allocation, not every thread in the service. The cost is deliberate over provisioning in exchange for isolation.

Graceful degradation and fallbacks apply to non critical dependencies: return a cached value, a static default, or simply omit a feature rather than propagate a hard error. This requires explicitly classifying each dependency as critical (fail fast, clear error) or non critical (define the fallback), and naming the correctness tradeoff a fallback makes (a stale cache silently shown for hours is a trap, not free correctness).

The interactions matter most: retries should only fire while the circuit is closed, otherwise retry storms race against the breaker's own recovery logic. Timeout size and bulkhead size compound, a longer timeout times a larger pool equals more total thread seconds of exposure, so tune the timeout tighter to make a given bulkhead more effective. Beyond the basic toolkit lies backpressure and adaptive load shedding, a service actively signaling upstream that it's overloaded, expert level territory reserved for very high traffic.

Prove it: Write a resilience spec for one synchronous call: timeout value with rationale, retry policy (count/backoff/jitter/idempotency), circuit breaker thresholds, bulkhead/isolation choice, fallback behavior, and one sentence on how the spec handles the "slow, not down" case.

Level 8, The Dual Write Problem and Distributed Data Consistency.

Capability: Recognize and solve the dual write problem with the transactional outbox pattern. Design a saga (choreography or orchestration) for multi service operations, with idempotent consumers and explicit ordering assumptions.

Cluster: dual write problem, transactional outbox, change data capture (CDC), distributed transactions and two phase commit (why they're avoided), saga, compensating transaction, choreography vs orchestration, at least once delivery + idempotent consumers + dedup key, message ordering.

Teaching.

The dual write problem: a service that must both change its own database and tell the rest of the system (publish an event) is doing two separate operations against two separate systems with no shared transaction. A crash between them leaves the system lying: either the data committed with no event ever published (downstream never learns something happened), or the event fired but the transaction rolled back (downstream acts on a fiction). You cannot wrap both in one transaction, the message broker isn't in your database, and reordering ("publish first" or wrapping a try catch around the publish) just moves the failure mode without eliminating it. Two phase commit (2PC), the classical distributed transaction answer, is generally infeasible in practice: it requires broker support most brokers lack, blocks on a coordinator that becomes a new single point of failure, and kills throughput by holding locks during the prepare phase.

The transactional outbox pattern is the standard, well established fix: write the event payload into an outbox table in the same local database transaction as the state change, then commit. The event's existence is now conditional on the state change, atomic with respect to each other by construction. A separate relay (a polling process, or change data capture (CDC) reading the database's own write ahead log) reads unpublished outbox rows and publishes them to the broker afterward, marking them done. A crash at any point is survivable: the outbox row is still there and will eventually be published. The relay delivers at least once, never exactly once, which is why every consumer must be idempotent (below).

Across services, one business operation that spans several of them (place order becomes reserve inventory becomes charge payment becomes schedule shipping) can't use a single ACID transaction at all. The saga pattern replaces it with a sequence of local transactions, each paired with a compensating transaction that semantically undoes it if a later step fails (a refund undoes a charge; a release undoes a reservation, these are new forward moving operations, not database rollbacks, because the original commit already happened). Two coordination styles: choreography, each service reacts to events with no central controller, loosely coupled but hard to trace once participants exceed three or four, since the logic is scattered across every service's code; and orchestration, a central coordinator explicitly drives each step and tracks saga state, easier to reason about and gives you a natural place to expose "where is this order in its lifecycle" to support tooling, at the cost of a new component that can itself become a bottleneck. Choose choreography for small, linear, loosely coupled flows; orchestration for complex branching, more participants, or when saga state visibility is a real requirement.

Because at least once is the realistic default (not a corner case, the honest ceiling of what distributed messaging can promise), every consumer must be idempotent: processing the same message twice must produce the same result as processing it once. The mechanism is a dedup key (usually the event ID or the business transaction ID) that the consumer records, in the same transaction as its own state change, before acting, check then skip on a repeat. Compensating transactions need this too; a retried refund without a dedup check refunds twice.

Finally: never assume global message ordering unless you've specifically engineered for it. Most brokers guarantee ordering only within a partition or single consumer queue; under retries, redeliveries, and dead letter reprocessing, events can arrive out of the order they were produced. Defend with explicit state checks (does the consumer verify current status before acting?) and version fields, not sequence assumptions.

Prove it: For one multi service operation, diagram it as a saga: each local transaction, its compensating action, choreography vs orchestration with a reason. Mark the dual write point and its outbox solution. State each consumer's dedup key and one ordering assumption you must not make.

Level 9, Observability and Operating the Distributed System.

Capability: Make a many service system debuggable. Propagate trace context across every hop, use RED metrics with percentiles rather than averages, design correct liveness/readiness checks, and run a symptom to root cause investigation in the right order.

Cluster: distributed tracing (trace, span, trace context), the three signals (traces/metrics/logs) and when each answers your question, RED method, percentile latency and tail latency, liveness vs readiness probes, cascading failure, correlation ID, exemplars.

Teaching.

In a monolith, one stack trace tells the whole story. The moment a request fans out across services, each writes its own logs with no shared identifier, ten disconnected diary entries, not one story, and reconstructing what happened becomes archaeology, not debugging. The fix is a shared envelope every service agrees to read, stamp, and forward: distributed tracing. A trace is the full record of one request's journey; a span is one service's segment of work within it (name, start time, duration, status, attributes), linked parent to child as the request moves. The propagation mechanism, trace context (a trace ID + parent span ID carried in headers on every outbound call), must cross every hop, synchronous HTTP/gRPC calls and asynchronous message envelopes alike. The single most commonly dropped stitch in real systems is failing to propagate context across an async boundary, the moment that happens, the trace snaps into two unconnected fragments.

Three signals answer three different questions, and the operating skill is knowing which to reach for first: traces answer "what happened to this request" (per request, for finding a specific slow/failing hop); metrics answer "what's the aggregate health right now" (time series, for alerting and trend detection); logs answer "what discrete event happened here" (per event, ground level detail once you already know where to look). The correct investigative order is metrics becomes trace becomes log: confirm the anomaly is real and scope which service first shows it via metrics, pull a representative trace to find the exact slow span, then use that span's service/timestamp to pull the narrow slice of logs that explain why. Starting with logs on a latency problem affecting thousands of requests is the converse mistake, you cannot grep your way out of a percentile problem.

The RED method frames per service health as Rate, Errors, and Duration, but Duration must be expressed as percentiles (p50/p95/p99), never averages, because averages actively lie: a service can show an 80ms average while its p99 sits at 620ms, and that slow 1% is exactly who feels the product as broken (tail latency). Worse, tail latency propagates upstream, if a leaf service's p99 is 800ms and a caller hits it three times per request, the caller's own p99 is now at least 800ms, compounded. A rising p99 on a leaf service combined with a rising in flight request count on its caller is the early warning sign of a cascading failure, the same thread pool drain mechanism from Level 7, now visible on a dashboard before the cascade completes, if you're watching the right numbers.

Health checks split into two contracts that must never be conflated: a liveness probe answers only "is this process alive and not wedged?", checking dependencies here is a critical error, because a downstream outage will then trigger a restart loop across every instance of a perfectly healthy service. A readiness probe answers "is this instance fit for traffic right now?" and may check dependencies, failure here removes the instance from load balancer rotation without restarting anything, the correct graceful response to a temporary dependency problem.

The maturity spectrum runs from logs only (breaks at scale) through structured logs with a correlation ID (grep able but no timing data) through metrics dashboards (aggregate health, no single request view) to full distributed tracing, and finally to correlated traces + metrics + logs with exemplars (a trace ID embedded directly in a metric data point, letting you click straight from an alerting anomaly to a representative trace).

Prove it: Design an observability plan: how trace context propagates across every hop; top RED metrics per service with percentile framing; what goes in logs vs traces; liveness vs readiness definitions; then a short runbook giving the order you'd consult traces/metrics/logs for a slow request.

Level 10, Strangler Fig Migration and the Whole Case.

Capability: Take a real monolith and lay out a safe, incremental extraction path, or decide with evidence it shouldn't be split at all. Hold every prior level's decisions simultaneously and defend the system's actual size.

Cluster: big bang rewrite (and why it fails), strangler fig pattern, façade, data ownership first sequencing, expand contract migration, parallel run / shadow read, feature flags and rollback windows, the synthesis of Levels 3, 9, the senior judgment of what stays a modular monolith.

Teaching.

A big bang rewrite, pause features, rebuild everything as services, cut over once, reliably fails from first principles: it defers all risk to a single terminal event while the old system keeps evolving underneath it (the moving target problem widens the gap between old and new every week), and the team gets zero feedback loop until the moment of cutover, when the gap between what they built and what the business actually needs is finally visible, too late to correct incrementally. The strangler fig pattern is the alternative, named for the vine that grows around a host tree and slowly takes over every function the host performed while the host keeps standing and photosynthesizing the entire time.

It starts with a façade, a pass through routing layer in front of the monolith that, on day one, forwards 100% of traffic unchanged. Its only future job is to be the seam through which traffic gets progressively rerouted; the moment it accumulates business logic (routing decisions based on user tier or request content) it has become a fat gateway, a new monolith at the worst possible location.

The sequencing insight that makes or breaks a migration: data ownership goes first, because it's the hardest and least reversible part. A capability extracted at the logic level that still reads the monolith's shared database isn't extracted, it's been split into two things secretly still one thing (the distributed monolith outcome again, arriving via migration instead of greenfield design). The mechanism for moving data safely without downtime is the expand contract migration: in the expand phase, add the new structure alongside the old and dual write to both (this is the dual write problem from Level 8, handled the same way, outbox or CDC); in the contract phase, after verified parity, remove the old structure. Collapsing expand and contract into one migration (renaming a column in the same deploy that switches code) destroys the rollback path, which is the entire point of doing it in two phases.

Verification comes from a parallel run: shadow reads send a copy of live traffic to the new service while only the monolith's response is served to users, comparing outputs to build confidence before any real traffic depends on the new path. Cutover then proceeds via feature flags, routing an increasing percentage of real traffic to the new service while watching RED metrics on both paths, with a rollback window held open (hours for low risk extractions, weeks for something like payments) during which the old code path stays alive and healthy, so rollback is a flag flip, not an incident. Only after that window closes does the old structure actually get removed, that step is the first one that carries real cost if you have to reverse it.

This capstone level is where every prior level composes at once, and none of them is optional: boundaries chosen for genuinely low coupling to what remains (Level 3); the shared database test applied honestly before declaring victory (Level 4); a deliberate sync/async mix for each new dependency on the still live monolith (Level 5); the façade evolving into a thin gateway, discovery wired for the new service (Level 6); timeouts and circuit breakers on any lingering synchronous call back into the monolith, because it will sometimes be slow (Level 7); the outbox and saga machinery for the dual write inherent in expand contract and any saga spanning old and new (Level 8); and observability as the actual mechanism that makes a parallel run meaningful rather than a guess (Level 9), without a divergence/error/latency dashboard before shadow traffic starts, cutover becomes a confidence vote instead of a data driven decision.

The senior judgment that separates a master from someone who just knows the patterns: you are allowed to stop extracting before the monolith is empty. The only real argument for further extraction is organizational, does a team need independent deploy cadence badly enough to justify the operational tax? If the answer for a given capability is no (one team owns it, it changes slowly, shared release cadence is fine), it belongs in the modular monolith, and extracting it anyway is waste, not ambition. The deliverable of a mature architect isn't a fully decomposed system, it's one where every service exists for a documented organizational reason, and every part left in the monolith has a documented reason for staying, with a named trigger for revisiting that decision.

Prove it: Produce a migration dossier: a strangler fig plan extracting at least two capabilities (façade, parallel run, data ownership first sequencing, expand contract, rollback at each stage); a paragraph arguing against a big bang rewrite; a synthesis section showing how your boundary, ownership, communication, edge, resilience, consistency, and observability decisions cohere; and an explicit defense of one capability you're keeping in the monolith, plus the trigger that would change that.

Glossary.
Anticorruption layer: A translation layer a downstream service/context places between itself and a messy upstream or external model, converting foreign concepts into its own ubiquitous language so the foreign model can't corrupt its own.
API gateway: The single entry point for external (north south) traffic; owns TLS termination, authentication, rate limiting, and routing so individual services don't reimplement them.
At least once delivery: The realistic default delivery guarantee, a message will arrive, but possibly more than once. Requires idempotent consumers.
At most once delivery: Fire and forget delivery, zero or one deliveries, never retried. Appropriate when losing a message is more acceptable than duplicating it.
Backend for Frontend (BFF): A thin, client type specific service that composes responses from internal services, sitting between the gateway and domain services, rather than putting client shaping logic in the gateway.
Backpressure: A downstream signal telling an upstream producer to slow down because it can't keep up.
Big bang rewrite: Replacing an entire system in one large cutover; high risk because the old system keeps evolving during the rewrite and there's no incremental feedback or rollback.
Bounded context: A region of the system where a domain term has exactly one meaning; the natural DDD unit for a service boundary.
Bulkhead: Isolating resource pools (threads/connections) per dependency so one slow dependency can't exhaust everything.
Business capability: A stable, technology agnostic thing the business does ("manage inventory"); the correct axis for slicing services.
Cascading failure: One slow/failed service exhausts its callers' resources, which then fail their own callers, propagating upward.
Change data capture (CDC): Reading a database's transaction log to detect row changes and publish them as events, without polling application tables.
Choreography: Saga coordination where each service reacts to events with no central controller.
Circuit breaker: Tracks failure rate to a dependency and trips "open" to fail fast and give it recovery room.
Client side load balancing: The caller holds the instance list and picks which to call itself.
Cohesion: How well the things inside a service belong together and change together.
Command: A directed message telling a specific service to do something; has exactly one intended handler.
Compensating transaction: A new forward moving operation that semantically undoes a committed saga step.
Context map: A document/diagram of bounded contexts and their relationships (shared kernel, customer/supplier, ACL).
Conway's Law: System architecture mirrors the organization's communication structure.
Correlation ID: An identifier attached at request entry and propagated through every hop, linking logs/spans/events for one logical operation.
Coupling: The degree to which one service depends on another's internals.
Cross cutting concern: A behavior needed by many services (auth, TLS, rate limiting) best handled once at the gateway/mesh.
Cross service JOIN: Combining two services' data stores in one query; always a boundary violation.
Data duplication / denormalization: Deliberately storing a copy of another service's data so you can avoid a cross service call; the accepted price of independence.
Data ownership: Exactly one service is authoritative for a given piece of data.
Database per service: Each service's data store is physically separate and inaccessible to others.
Dead letter queue (DLQ): Where messages that fail processing after retries are deposited for inspection.
Denormalization: See data duplication.
Distributed monolith: Multiple deployed processes so tightly coupled (shared DB, sync chains, coordinated deploys) they can't be deployed independently, all the tax, none of the benefit.
Distributed tracing: Following one request across services via propagated trace context, assembled into a waterfall of spans.
Distributed transaction: A transaction spanning multiple services/databases; generally infeasible via 2PC in microservices, replaced by sagas.
Domain driven design (DDD): Structuring software around the domain's own language and concepts; source of bounded contexts and context maps.
Dual write problem: Needing to atomically update a database and publish a message with no shared transaction between them; solved by the transactional outbox.
East west traffic: Service to service traffic inside the trust boundary; bypasses the gateway, handled by discovery/mesh.
Eight fallacies of distributed computing: The false assumptions (network reliable, latency zero, bandwidth infinite, network secure, topology stable, one administrator, transport free, network homogeneous) that a network call violates by default.
Event: A broadcast statement that something happened, with zero to many reactors and no specific intended recipient.
Event stream: A durable, ordered, append only log of events multiple independent consumers can read at their own pace.
Exactly once delivery: A guarantee that's extremely hard to achieve end to end; most systems settle for at least once + idempotent consumers.
Expand contract migration: Add the new schema/endpoint alongside the old, migrate consumers, then remove the old, avoiding breaking changes.
Exponential backoff: Retry delay that grows multiplicatively, reducing load on a struggling dependency.
Façade: A pass through routing layer in front of a monolith in a strangler fig migration, used later to reroute traffic capability by capability.
Fallback: A degraded but acceptable response (cache, default) returned when a dependency fails or a breaker is open.
Feature flag: A runtime toggle for gradually routing traffic to a new implementation, enabling rollback without redeploy.
Graceful degradation: Returning a reduced but useful response instead of a hard failure when a non critical dependency is down.
gRPC: Binary, contract first RPC over HTTP/2 using protobuf; strong typing, streaming, lower overhead, favored for tight internal contracts.
Health check: An endpoint reporting whether an instance is alive/ready, feeding discovery and load balancing.
Idempotency / idempotency key: An operation safe to repeat; a client supplied identifier letting the server detect and dedupe repeats.
Independently deployable: Releasing one service without requiring any other to redeploy simultaneously.
Jitter: Random noise added to retry/backoff delays to prevent synchronized retry waves.
Liveness probe: "Is the process alive?", failure triggers a restart. Must never check dependencies.
Logs: Timestamped records of discrete events; need correlation IDs to be useful across services.
Message ordering: The (often partition scoped, never assume global) guarantee that messages arrive in production order.
Message queue: A durable point to point buffer between producer and consumer(s); messages typically removed once consumed.
Metrics: Aggregate numeric measurements (rate, errors, duration) answering "is the system healthy right now."
Microservice: An independently deployable unit owning its own data, reachable only via API/events.
Modular monolith: A single deployable, internally divided into clean modules with no cross module DB access, preserves the option to split later.
Monolith: A single process, single deploy application. Not inherently bad; often the right default.
Network call vs function call: The root distinction, a function call is fast/reliable/transactional/observable for free; a network call is none of those by default.
North south traffic: External client to system traffic through the gateway; untrusted, heavily authenticated.
Observability: The degree to which internal state can be inferred from traces, metrics, and logs.
Operational tax: The ongoing complexity cost of every microservice boundary, network failure modes, lost transactionality, distributed observability needs.
Orchestration: Saga coordination via a central coordinator that explicitly drives each step and tracks state.
Parallel run: Running old and new implementations simultaneously to validate the new one before cutover.
Partial failure: Some components down/slow while others are healthy, the defining reality of distributed systems.
Percentile latency: Latency at a specific point in the distribution (p50/p95/p99); reveals the tail that averages hide.
Publish/subscribe (pub/sub): Producers publish without knowing subscribers; subscribers subscribe without knowing producers.
Rate limiting: Capping how many requests a client can make in a window, typically enforced at the gateway.
Read replica: A read only, possibly stale copy of data kept in sync with an owning source.
Readiness probe: "Is this instance ready for traffic?", failure removes it from rotation without restarting it.
Request/response: The synchronous pattern; the requester blocks until a response arrives.
REST: HTTP based architectural style; resources addressed by URL, universal tooling, cacheable, human debuggable.
Retry: Re attempting a failed call; safe only combined with idempotency, backoff, and jitter.
Retry storm: Many simultaneous retries flooding an already struggling dependency, preventing its recovery.
Rollback: Reverting to a known good state via code version, feature flag, or compensating transaction.
Saga: A multi step business operation implemented as local transactions with compensating actions instead of one distributed transaction.
Server side load balancing: The caller hits a stable address; an intermediary picks the backend instance.
Service boundary: What a service owns, exposes, and depends on from outside.
Service discovery: How a service finds a healthy instance of another at runtime, without hardcoded addresses.
Service mesh: Sidecar proxy infrastructure handling east west mTLS, retries, circuit breaking, observability without app level code.
Service registry: The directory tracking live instances, addresses, and health.
Shadow read: Duplicating read traffic to both old and new paths for comparison, serving only the old path's result to users.
Shared database trap: Multiple services reading/writing one database, recreating tight coupling despite apparent service decomposition.
Shared kernel: Two bounded contexts deliberately co owning a small, stable shared model slice.
Single point of failure (SPOF): A component whose failure takes down the whole system; the gateway must be made redundant to avoid being one.
Span: One timed unit of work within a distributed trace, belonging to one service.
Strangler fig pattern: Incrementally growing new services around a monolith and rerouting traffic to them capability by capability, until the monolith shrinks or is retired.
Synchronous communication: The caller blocks waiting for a response; creates temporal coupling.
Tail latency: Latency at the high end of the distribution (p99+); what users actually feel, and what propagates upstream through fan out calls.
Temporal coupling: Two services must both be available simultaneously for an operation to succeed; created by synchronous calls, broken by async.
Timeout: The maximum duration a caller waits before giving up; mandatory on every remote call.
TLS termination: Decrypting inbound HTTPS at the gateway/load balancer before passing traffic internally.
Trace context: The trace ID + parent span ID propagated on every hop, enabling full trace reconstruction.
Transactional outbox: Writing an event to an outbox table in the same local transaction as a state change, then relaying it reliably, solves the dual write problem.
Two phase commit (2PC): A classical distributed transaction protocol; generally impractical for microservices due to blocking and coordinator failure risk.
Ubiquitous language: The shared, precise vocabulary of a bounded context, used identically in code and conversation.


Part 5. The Default Is A Monolith.

L01, The Default Is a Monolith.
The architecture that woke you up at 2am: a single call to "the other service" is not a function call, it is a network hop that can be slow, lost, or never answered, and your system had no plan for any of those.

Tier: Beginner Lesson handle: A half page note contrasting a function call vs a network call across speed / reliability / transactionality / observability, plus a one paragraph statement of what microservices buy and who should not adopt them yet.

Intuition.

Imagine a company of twenty people all sitting in one large open plan room. The accountant needs a number from the engineer. She swivels her chair, says "hey, what's the Q3 infra spend?", and gets an answer in three seconds. The engineer can hand over the spreadsheet physically. If they need to finalize a contract together, they can do it at the same desk, both looking at the same document, signing in the same moment. If something goes wrong mid transaction, someone spills coffee on the paper, they both know it immediately. Nothing was "lost in transit."

Now imagine that company has grown to five hundred people spread across twelve buildings on opposite sides of a city. The accountant cannot shout across buildings. Instead, she writes a letter, puts it in an envelope, hands it to the courier service, and waits. The courier might deliver it today, tomorrow, or, if there is a transit strike, never. The engineer in building seven might be away sick when the letter arrives. The letter might arrive twice if the first courier reported it lost. If the accountant and the engineer need to finalize a contract together, they cannot both hold the pen at the same moment, they have to send drafts back and forth, each carrying the risk that the other party changes something in between. Any "transaction" spanning both buildings is a negotiation protocol, not a single atomic act.

That is the entire story of microservices in one analogy. The open plan room is a monolith. The twelve buildings connected by courier mail are a microservices system. Neither is wrong. The twelve building setup is the only sensible answer once you genuinely have five hundred people who cannot all sit together. But if you are a twenty person company, building twelve buildings "for scale" is not forward thinking, it is paying the courier bill, the lease on eleven extra buildings, and the management overhead of inter building logistics, in exchange for exactly zero benefit, because you have not yet hit the problem those buildings solve.

This lesson is about understanding that exchange rate clearly enough to make the right call.

What's actually happening.

What a microservice actually is.

The word "microservice" gets used loosely enough that it is worth pinning down. A microservice has three defining properties, and all three must hold simultaneously:

It is independently deployable. You can take the code for this service, build it, and put a new version into production without touching, rebuilding, or redeploying any other service. If deploying your "order" service requires you to also deploy your "inventory" service at the same time because they share a library or a database schema, you do not have two independent microservices, you have one distributed monolith that just happens to run in two processes.

It owns its data privately. No other service reaches directly into its database. No other service reads or writes its tables. The only way to get data into or out of the service is through the API or events the service exposes. This is the rule that feels the most inconvenient, and it is the most important one. We will spend an entire lesson on it at rung 4.

It is reachable only through a well defined interface. That interface is usually an HTTP API, a gRPC interface, or a message channel, something that could, in principle, be consumed by a completely different programming language or runtime. There is no "just import the class directly."

When all three hold, you have something genuinely useful: a unit of software that a small team can understand completely, deploy on its own schedule, and evolve without negotiating with every other team in the company. When even one does not hold, you are paying the distributed systems tax without collecting the organizational benefit.

The real benefit is organizational, not technical.

This is the insight that most introductions to microservices bury or omit entirely: microservices solve a people coordination problem, not a code quality problem.

A monolith, even a well structured one, eventually creates a deployment bottleneck. Team A wants to ship a new feature on Thursday. Team B has a half finished refactor in the same codebase. Team C just introduced a bug that breaks the CI pipeline. Nobody ships until the pipeline is green, and the pipeline cannot be green until Team C fixes their bug, which takes until Monday. Meanwhile, Team A's Thursday deadline slips, Team B's refactor sits in a branch for a week accruing merge conflicts, and everyone is frustrated.

Microservices dissolve this bottleneck by making deployment boundaries match team boundaries. If each team owns one service (and only one team touches that service), then Team A deploying their service has no dependency on Teams B or C at all. Team A ships Thursday. Team C fixes their bug on their own schedule. The deployment pipeline for each service is small, fast, and owned by one team who can keep it green.

This is Conway's Law in action: the architecture of a system tends to mirror the communication structure of the organization that builds it. Microservices architecture is, at bottom, a deliberate choice to make your software structure match your org chart so that team autonomy is preserved at the code level.

The implication is immediate and important: if you have one team, or two teams who collaborate closely and share context freely, you do not have the bottleneck that microservices solve. You are paying the tax without collecting the benefit.

The operational tax, a preview.

When you cross a process boundary and send a message over the network instead of calling a local function, four things that were free become expensive:

Speed. A function call within a process completes in nanoseconds or microseconds. A network call, even on a fast internal network, takes milliseconds, often tens of milliseconds under real load. At the scale of a user request that requires chaining five service calls to complete, you have introduced latency that did not exist before.

Reliability. A function call either returns or throws an exception, it completes. A network call can fail at any point: the DNS lookup fails, the TCP connection times out, the packet is lost, the remote service is overloaded and drops the request, the response is returned but your read times out before it arrives. A local function call has one failure mode (exception). A network call has dozens.

Transactionality. Within a single process with a single database connection, wrapping two operations in a transaction is trivial, either both happen or neither happens. Across two services with two databases, there is no such primitive. If service A writes its record and then calls service B which fails, service A's write has already happened. Rolling it back requires you to know it happened, to have a compensating operation, and to have a mechanism to invoke it. This is an entire discipline (sagas, the transactional outbox) that does not exist in monolith land because it does not need to.

Observability. If a monolith throws an exception, the stack trace tells you exactly where in the code the failure happened. If a request flows through five services and something goes wrong, a stack trace tells you that this service failed, but not why it was called, what upstream service triggered the call, or what the overall request was trying to accomplish. Making a distributed system debuggable requires deliberate instrumentation: distributed tracing, correlation IDs, structured logging. None of this is automatically there.

Rung 2 will go through each of these dimensions in depth. For now, the key insight is: none of these costs are zero, and they do not disappear as your system matures. They are structural properties of crossing a process boundary. You pay them every day.

The modular monolith: the smart default.

A modular monolith is a single deployable unit whose internal structure is deliberately divided into well isolated modules with clean, explicit interfaces between them. Think of it as the open plan office with a clear desk arrangement: the accounting team sits together, the engineering team sits together, and there is a norm that teams communicate through defined channels rather than shouting across the room randomly. It is still one building, so you can still have impromptu face to face conversations. But the structure is clean enough that, if you ever did need to move the accounting team into a separate building, you could do it, because the interface between them and everyone else is already explicit.

This is the critical property: a well structured modular monolith preserves the option to extract a service later. If your module boundaries are clean, no circular dependencies, no "just reach into the other module's database directly," clearly defined public interfaces, then extracting a module into a service is a matter of adding a network transport layer to an interface that already exists. If your module boundaries are a tangle of implicit dependencies, extracting a service requires first untangling that mess, which is often harder than extracting from a well structured monolith.

The modular monolith is the right default because:
It costs you nothing extra to build, good module structure is just good engineering.
It retains the full operational simplicity of a single deployment: one build, one deploy, one database (or a small number of known databases), one observable stack trace.
It keeps the option open without forcing the hand.

You move right on the spectrum, toward services, when you hit a concrete, named pain point that the monolith genuinely cannot solve and a service genuinely would. Not speculatively. Not because the architecture looks more impressive. Under actual pressure.

The spectrum, not the binary.

It is tempting to think of "monolith" and "microservices" as two boxes you choose between. In practice they are endpoints on a spectrum, and real systems live anywhere on it:

Most teams should live somewhere in the first two positions for a long time. The "a few coarse services" position is often the right answer for a mid sized company that has hit genuine team scaling pain but does not yet have the operational maturity (observability, service discovery, on call runbooks, etc.) to run dozens of independent deployables.

Moving right on this spectrum should be driven by named, observable pressure, a specific team whose deploys are reliably blocked by another team, a specific component whose scaling needs are genuinely different from the rest of the system, a specific domain that is so stable and well understood that extracting it into a contract is low risk. Moving right speculatively, before those pressures are felt, is paying the tax early.

The distributed monolith: the recurring villain.

The worst outcome, and the most common one for teams who adopt microservices without understanding what they are buying, is the distributed monolith. This is a system that has all the operational complexity of microservices (network calls, independent processes, separate deployments) and none of the organizational benefit (you still have to deploy everything at once, because the services are tightly coupled).

The distributed monolith emerges in recognizable patterns:
Services share a database: Team A's service writes directly to Team B's tables.
Services share a code library that contains business logic, not just utilities, and must be versioned together.
Deploying service A reliably requires also deploying service B, because they have implicit behavioral contracts not expressed in an API.
A synchronous call chain runs through three or four services to complete a single user request, if any one is slow or down, the entire chain is affected.

The distributed monolith is the guide's recurring villain because it is what you get when you draw service boundaries too early, without understanding the domain, or when you enforce "microservices" as a structural rule without enforcing data ownership as its necessary companion. We will name it every time it appears.

Greenfield decisions: the questions to ask.

When you sit down with a new system and someone asks "should this be microservices?", the right move is not to look at the domain complexity and imagine the architecture. The right move is to ask three questions:

How many teams will work on this system, and will they regularly block each other on deploys? If it is one team, or two teams who share a sprint and a standup, the answer is almost certainly no, the bottleneck microservices solve does not exist yet. If it is six teams who already ship to different schedules, the conversation changes.

How well is the domain understood? This one is underrated. Microservices are hard to undo. If you cut service boundaries in month two of a new product, before you know which entities will be stable and which will churn, you will almost certainly cut them wrong. You will end up with services whose responsibilities overlap, or with synchronous chains that signal a wrong boundary (a single user action has to traverse three services because the concepts were incorrectly separated). Extracting from a modular monolith after six months of domain learning is far cheaper than re merging services whose boundaries were wrong.

What is the real scaling pressure? "We might need to scale" is not a scaling pressure. "This specific component processes video and needs GPU backed machines while everything else runs on commodity instances" is a scaling pressure. Real scaling pressures, the ones that make a service extraction worth the cost, are specific, measurable, and not solvable by vertical scaling or database optimization.

If none of those three pressures are present, the answer is: start with a modular monolith.

The workflow (copy this).

When you are handed a greenfield system or asked to weigh in on an architecture decision, run through these steps before drawing any service boxes:
Count the teams. How many teams will independently own and ship parts of this system? Write that number down. If it is one or two, flag that the primary benefit of microservices (team deploy autonomy) is not yet in play.
Assess domain clarity. How long has the domain been understood? Is this a well explored problem space (e commerce, payments, user authentication) with known entity boundaries, or a new product where the data model will change significantly in the next six months? For new/unclear domains, write: "Domain is not yet stable enough to cut service boundaries safely."
Name the real scaling pressures. List every component someone claims "needs to scale independently." For each one, ask: can this be solved by adding an instance of the whole monolith, or by a read replica, or by an async worker process that is still part of the monolith's deployment? If yes, it is not a service extraction driver.
Locate the deployment bottleneck. Has the team actually experienced a deploy being blocked by another team's unrelated change? If not yet, note that this is the pain point to watch for, not to preempt.
Default to modular monolith. State the module structure you will use and the rules that will keep it clean: no cross module database access, explicit public interfaces, no circular dependencies between modules.
State the extraction trigger. Write one sentence: "We will extract Module X into a service when specific named condition." That condition should be one of: a deploy bottleneck that has actually been experienced, a scaling need that cannot be met at the monolith level, or a security/compliance isolation requirement.
Name the distributed monolith risks. If there is pressure to add services early, identify the most likely way the system becomes a distributed monolith, usually shared database access or implicit deploy coupling, and note it as a risk to guard against.

Produce the artifact.

Your deliverable for this lesson is a half page comparison note. Use this template:

Fill in or annotate any row based on what you observed in your own system. Add a sentence for each "what microservices buy" and "who should not adopt" entry that names a concrete example from your context.

Pitfalls.

Pitfall 1: Resume driven microservices
The tell: the argument for microservices in the design doc is "it is the modern way" or "it will look good", there is no named team bottleneck, no named scaling pressure, and the domain is new.
Fix: Require every service boundary decision to cite a specific named pain point. "Modern" is not a pain point. Ask: what is the deploy bottleneck we are solving, and when did we last experience it?

Pitfall 2: Splitting before the domain is understood
The tell: service boundaries are drawn in the first sprint, before the team has run a single full end to end flow in production. Months later, a user action has to traverse three services, each owned by a different team, and any schema change requires a coordinated multi team release.
Fix: Treat the first version as a domain learning exercise. Use a modular monolith to discover the natural joints in the domain. Extract services after you have evidence about what is stable and what changes together.

Pitfall 3: Conflating microservices with good architecture
The tell: a team adopts microservices and simultaneously stops caring about internal code quality, because "each service is small so it does not matter." Each service becomes a mini monolith of its own with no tests, no module structure, and business logic scattered across handlers.
Fix: The principles of good software design, cohesion, low coupling, clear interfaces, tests, apply inside a service exactly as they apply inside a monolith. Microservices determine the deployment unit; they say nothing about code quality within that unit.

Pitfall 4: Mistaking a deployment count for an architecture
The tell: "We have twelve services, so we have a microservices architecture", but four of them share a database, three of them are always deployed together, and one of them directly calls internal methods of another via a shared library.
Fix: Count the number of services that can be deployed independently, with no coordinated deploy required, and no shared database. That number is your real microservices count. The rest are a distributed monolith wearing a microservices costume.

Pitfall 5: The distributed monolith by committee
The tell: each team is told to own a service, so they each build one. But nobody owns the rule about data isolation, so naturally teams start querying each other's tables for convenience. Six months later, every service reads from three databases it does not own, and changing any schema requires coordinating every team simultaneously.
Fix: Data ownership is not optional. Establish, and enforce, the rule that a service's database is private to that service before the first cross database query gets merged. Convenience queries are the distributed monolith's entry vector.

Pitfall 6: Preemptive fine grained splitting
The tell: on a greenfield system, the initial design has twenty three services, each responsible for one entity type. The team of four engineers now has to set up twenty three repositories, twenty three CI pipelines, twenty three deployment configurations, and twenty three on call runbooks before a single user can sign up.
Fix: If you are extracting services, err far on the side of coarse. Two or three large, well scoped services are almost always better than twenty small ones for a team that has not yet built the operational muscle to run a distributed system. You can split a coarse service later; merging fine grained services that turn out to be wrong is painful.

Terms used.
Microservice: A unit of software that is independently deployable, owns its own data privately, and is reachable only through a well defined API or message interface.
Monolith: A system deployed as a single unit, one build artifact, one process (or a small number of identical processes for load). Not inherently bad; the default is appropriate for small teams and unclear domains.
Modular monolith: A monolith whose internal structure is divided into well isolated modules with explicit interfaces between them, making future extraction possible without tangled dependencies.
Distributed monolith: A system that runs as multiple separate processes (looking like microservices) but has the tight coupling of a monolith, shared databases, coordinated deploys, implicit inter service behavioral contracts. Pays the distributed tax without collecting the organizational benefit.
Operational tax: The ongoing cost of running a distributed system: slower and less reliable network calls, loss of transactionality, need for distributed observability, more complex deployment and on call burden.
Independently deployable: A service can be built and put into production without requiring any other service to be rebuilt or redeployed at the same time.
Service boundary: The line that separates one service from another, defined by what each service owns (its data, its logic, its API) and what it does not.
Network call vs function call: A function call is local, completes in nanoseconds, has one failure mode, is transactional if the process has a database connection, and is directly observable in a stack trace. A network call crosses a process boundary, takes milliseconds, has many failure modes including partial completion, cannot participate in a local transaction, and requires explicit instrumentation to observe.
Data ownership: The principle that each service has exclusive control over its own data store; no other service reads or writes its data directly.
Conway's Law: The observation that the architecture of a system tends to reflect the communication structure of the organization that builds it. Microservices use this deliberately: team boundaries become service boundaries.
Business capability: A cohesive chunk of business function, "manage orders," "process payments," "track inventory", as distinct from a technical layer like "database access" or "UI." Service boundaries drawn along business capabilities tend to be stable.
Cohesion: The degree to which the things inside a module or service belong together and change for the same reasons. High cohesion means "if I need to change how orders work, I change one place."
Coupling: The degree to which a change in one component forces a change in another. Low coupling means services can evolve independently.
Domain driven design (DDD): A body of practice for structuring software around the business domain's own concepts, language, and logic, a vocabulary and toolbox for finding natural service boundaries.

Going deeper.

Read:
If the idea of the operational tax is starting to feel concrete, move directly to Rung 2: The Operational Tax, Named, which works through each of the four dimensions, speed, reliability, transactionality, observability, in full detail and introduces the eight fallacies of distributed computing. Rung 2 is the foundation on which every later resilience and consistency lesson builds.
For the organizational argument, look into Conway's Law in its original and modern forms. The "inverse Conway maneuver", deliberately shaping your org structure to produce the architecture you want, is a useful frame for understanding why microservices require org design, not just technical design.

Practice:
Take a system you know well (or a public open source project). Draw its current architecture. Ask: could each component be deployed independently today? Does any component reach into another's database? What would block an independent deploy? This exercise reliably surfaces hidden coupling that was not visible before asking the question.
Write the artifact from this lesson for a real or hypothetical system you work on. Fill in each cell of the function call vs network call table with an example from that system. Write the "who should not adopt yet" section as if you were presenting it to a team that wants to adopt microservices this quarter.

Bridge to Rung 2:
Rung 2 picks up exactly where the "operational tax, a preview" section left off. It names and unpacks the eight fallacies of distributed computing, the implicit assumptions that engineers carry from writing local code that are all false when the call crosses a network boundary. By the end of Rung 2 you will be able to look at any synchronous service to service call and name the specific failure modes it is exposed to that a function call would not be. That is the mental model you need before Rungs 3 and 4 ask you to design the boundaries and data ownership rules that determine how many of those calls your system will contain.


Part 6. The Operational Tax Named.

Lesson 2, The Operational Tax, Named.
What feels like a rename costs nine seconds: every assumption you didn't notice you were making about a function call collapses the moment you cross a process boundary.

Tier: Beginner Lesson handle: A one line per fallacy table listing each of the eight fallacies of distributed computing, the concrete service to service failure it predicts, and the rung/pattern that counters it.

Intuition.

Imagine you're running a restaurant. Your head chef, the sous chef, and the pastry chef all share one kitchen. When the head chef needs a sauce reduced, she turns around and asks the sous chef, who is three feet away. No miscommunication. No delay. If the sous chef burns the sauce, the head chef sees it immediately and corrects course. If the pastry chef accidentally salts the dessert cream instead of sweetening it, the head chef can stop the plate before it leaves the pass. Every exchange is instant, reliable, and observable, because they all share the same physical space.

Now imagine you expand. You open three locations across the city. The head chef at Location A phones Location B to ask what sauces they have ready. Location B might be mid service and not pick up. The call might drop. When they do connect, Location B describes their inventory in a slightly different vocabulary because they were trained by a different chef. The phone call itself takes time. The head chef at A cannot see Location B's kitchen, cannot see the pots boiling over, cannot know whether the line cook who answered actually checked the walk in or just guessed. The information that arrives at Location A is stale by the time it's used. And if Location A sends a special order that Location B starts preparing but then the connection drops before confirmation, who knows if it'll be made?

Nothing about the work itself changed. Sauce reduction is sauce reduction. But the moment it crossed a physical boundary, a dozen invisible assumptions exploded.

Microservices work exactly the same way. An in process function call is the single kitchen. Two services communicating over a network are the restaurants across the city. The work is the same; the physics of coordination is completely different. The eight fallacies of distributed computing are simply a named list of the assumptions that every engineer carries over from the single kitchen world, and that will eventually break them in the multi location world.

The lesson here is not "don't use microservices." It is: name the tax before you spend it. Once you can name each assumption, you can engineer around it deliberately rather than discovering it at 2 a.m. when production is down.

What's Actually Happening.

The baseline: what an in process call gives you for free.

Before enumerating what you lose, it helps to be precise about what you silently have when two pieces of code call each other inside the same process.

Speed. An in process call is on the order of nanoseconds to microseconds. It's a CPU instruction that jumps to another memory address. There is no serialization, no socket, no kernel involvement, no routing.

Reliability. If the function exists and the process is running, the call reaches it. There is no packet loss, no connection refused, no timeout. The only failures are programmer errors (null dereference, stack overflow) or hardware failure of the entire machine, and if the machine fails, your caller goes down with it anyway, so there is no partial failure to handle.

Transactionality. Both the caller and the callee share the same database connection, the same transaction context. If you call a function that writes to the database and then your caller rolls back, the callee's write rolls back too. Consistency is automatic; you don't have to design for it.

Observability. A stack trace tells you exactly what happened, in what order, with what arguments. A debugger can step through it line by line. Logs from caller and callee are interleaved in perfect chronological order in the same output stream. There is no mystery about which service handled a request.

When you distribute, you lose all four of these properties. They do not come back automatically. Each one must be re engineered, and the eight fallacies are the map of exactly where the losses appear.

The eight fallacies, each grounded in a concrete failure.

These were originally articulated as a list of false assumptions that developers new to distributed systems make. The point is not historical, the point is that each one describes a real category of production incident. Here they are, taken seriously.

Fallacy 1: The network is reliable.

What the assumption looks like: You call a remote service and expect a response, the same way you'd call a function and expect a return value. You write no timeout. You write no retry. You write no handling for "I called it and never heard back."

What actually happens: Networks drop packets. Load balancers time out idle connections. A deployment restarts the target process mid request. A container gets OOM killed between receiving your request and sending a response. The TCP connection gets established, your payload crosses, the remote service starts processing, and then a GC pause on the remote end causes the connection to be torn down before it responds. From your perspective: you sent a request and the universe swallowed it.

The concrete failure: Your service calls the inventory service to check stock before completing a purchase. It waits. And waits. And waits. Because there's no timeout, the calling thread (or goroutine, or event loop slot) sits blocked. Eventually every worker in your thread pool is blocked waiting for inventory. Your service is now unresponsive, not because your code is broken, but because the network was unreliable and you assumed it wasn't.

The caller cannot tell "never received" apart from "received, processed, response lost", both look identical without a timeout.

The counter: Rung 7, timeouts, retries, circuit breakers. The pattern is: treat every remote call as if the network might swallow it.

Fallacy 2: Latency is zero.

What the assumption looks like: You design a loop that calls a remote service once per item. In local development, you run the service on the same laptop, so the round trip is a millisecond or two. You iterate over a hundred items. It feels fine.

What actually happens: In production, the two services might be in the same datacenter but different machines. A single round trip might be two to five milliseconds. Across availability zones, ten to twenty milliseconds. Across regions, fifty to two hundred milliseconds. A loop of one hundred items that did one hundred remote calls is now a ten second operation that was a hundred millisecond operation locally.

The concrete failure: The classic N+1 pattern, distributed. You fetch a list of orders from the order service, then for each order you call the customer service to look up the customer name. One hundred orders, one hundred sequential remote calls. Each call is twenty milliseconds. That's two seconds, for what was a single JOIN in the monolith.

The counter: Rung 3 and 4, boundary design. If you are making N remote calls to answer one question, you may have cut your service boundaries in the wrong place. The medium term answer is batching, caching, or denormalization. The root answer is questioning whether those two things should be separate services at all.

Fallacy 3: Bandwidth is infinite.

What the assumption looks like: You design a service that returns a full entity, every field, every nested object, everything the database row contains, because that's what you'd return from a function. The caller only needs three fields, but the contract returns everything.

What actually happens: Bandwidth has a real cost in both dollars and latency. A payload that is 200 KB instead of 2 KB is two orders of magnitude more expensive to transmit. On a hot path called thousands of times per second, this adds up to measurable latency and real cloud bills.

The concrete failure: A user profile object grows over time. New engineers add fields. The profile endpoint now returns the user's entire event history embedded in the response because it was convenient for one consumer. Other consumers now pay to receive and deserialize a large payload they discard. Response times for user profile lookups start creeping upward in a way that is hard to trace because "it's just a profile lookup."

The counter: Design lean interfaces. Return only what the consumer needs. If different consumers need different shapes, consider backend for frontend patterns (Rung 6). Compression helps but is not a substitute for intentional payload design.

Fallacy 4: The network is secure.

What the assumption looks like: You design the external API with authentication, JWTs, API keys, OAuth. But the internal services talk to each other without credentials because "they're internal." You assume that anything inside the network perimeter is trusted.

What actually happens: The network perimeter is not as solid as assumed. Misconfigured firewalls, compromised services, insider threats, SSRF vulnerabilities in one service that let an attacker reach others, the internal network is not a fortress. If east west traffic (service to service) is unauthenticated, a compromised service can impersonate any other service, read data it should not see, and trigger operations it should not trigger.

The concrete failure: A vulnerability in your public facing web service lets an attacker issue arbitrary HTTP requests from inside your network. Because the payment service trusts any caller on the internal network without authentication, the attacker calls the payment service directly and triggers refunds to an account they control.

The counter: Mutual TLS (mTLS) for service to service calls, handled at the infrastructure layer by a service mesh (Rung 6). Zero trust networking as a principle: authenticate every call regardless of origin.

Fallacy 5: Topology doesn't change.

What the assumption looks like: You hardcode the address of a service, an IP address, a hostname, a specific port, because it was easier than setting up service discovery. It works. You move on.

What actually happens: Containers restart and get new IPs. Kubernetes assigns new pod IPs on every deploy. Services scale horizontally and now there are five instances, not one. The instance you hardcoded goes away during a rolling deploy. Auto scaling adds instances whose addresses you never knew.

The concrete failure: You deploy a new version of Service A. During the rolling deploy, half the old instances shut down. Service B, which had three of those IP addresses hardcoded into its configuration file, starts failing because two of its three hardcoded targets no longer exist, and the new instances have different IPs it doesn't know about.

The counter: Service discovery and service registries (Rung 6). Services register their addresses on startup and discover each other by name, not IP. DNS, environment variable injection by an orchestrator, or a dedicated service registry are all valid implementations.

Fallacy 6: There is one administrator.

What the assumption looks like: You build a company internal protocol, a custom JSON shape, a specific field naming convention, a version of protobuf, and you assume everyone will upgrade together, because you control everything.

What actually happens: In a microservices system, teams deploy independently. This is the whole point. Service A is on version 3 of the shared schema. Service B, owned by a different team, is still on version 2 because they haven't had time to upgrade. Service C is using a slightly different serialization library that interprets a null field differently than the reference implementation.

The concrete failure: Team A renames a field in the order event schema from customerId to customer id (switching from camelCase to snake case) because they're standardizing. They deploy. Service B, which was parsing customerId, now receives events where that field is missing, interprets the customer as null, and silently writes null to its database for every order processed in the next four hours.

Nothing threw an exception, customerId was simply absent, and the field silently defaulted to null.

The counter: Backward compatible schema evolution. Consumer driven contract testing. Explicit versioning of interfaces. Additive only changes: add new fields, never remove or rename old ones until all consumers have migrated. This touches Rung 5 (communication contracts) and Rung 8 (event schema evolution).

Fallacy 7: Transport cost is zero.

What the assumption looks like: You treat a remote call the same as a function call, there's the operation you want done, and that's all you think about. You don't think about the envelope: serialization, deserialization, HTTP headers, TLS handshake, connection establishment, middleware execution.

What actually happens: Every remote call carries an overhead layer that the function call doesn't. JSON serialization and deserialization, while fast, is not free, particularly for large payloads or at high request volumes. TLS handshakes require cryptographic computation. HTTP/1.1 with per request connection setup adds round trips. At very high throughput, these overheads become measurable.

The concrete failure: A high frequency internal call, say, a cache lookup service called on every page render, is implemented over HTTP with a fresh connection per request (no connection pooling). Under modest load this is fine. As traffic scales, the cost of establishing thousands of TCP connections per second becomes a visible CPU and latency cost on both sides. The "simple HTTP call" is burning 15% of CPU on TLS overhead alone.

The counter: Connection pooling. Binary protocols like gRPC where performance matters. Batching. Caching aggressively at the call site. Understanding where your hottest paths are and being deliberate about transport choice on those paths (Rung 5).

Fallacy 8: The network is homogeneous.

What the assumption looks like: You build your services in one language, using one serialization library, communicating over one protocol. You assume all services will stay this way, or at least that any new service will interoperate seamlessly.

What actually happens: Microservices invite polyglotism. A team adds a Python service. A third party vendor provides a service that speaks a different version of the protocol. A legacy service that predates the standardization effort speaks XML where everything else speaks JSON. A new team uses a slightly different date format (RFC 3339 vs Unix epoch) for the same timestamp field.

The concrete failure: A Go service sends a timestamp as a Unix epoch integer. A Python consumer, assuming ISO 8601 format, tries to parse it as a string and fails silently, storing every timestamp as zero. The bug is invisible in unit tests (each service tests in isolation), invisible in integration tests (they used a mock), and only surfaces when real data flows end to end.

The counter: Explicit, versioned, schema enforced contracts. Anticorruption layers at integration points with legacy or third party systems. Shared schema registries. Consumer driven contract testing. This bridges into Rung 3 (boundary design) and Rung 5 (contract discipline).

The four property asymmetry, stated precisely.

The eight fallacies distribute across four lost properties. It's worth naming these cleanly because they map directly forward to later rungs.

Speed (Fallacies 2 and 7). A function call is sub microsecond. A network call in a well run datacenter is single digit milliseconds at best. Cross region can be one hundred milliseconds or more. This is not an optimization problem; it is a physics difference of three to six orders of magnitude. The implication is that the number of remote calls you make matters enormously. An architecture that requires five sequential remote calls to serve one user request has a floor latency of five times the round trip time of the slowest call. You cannot optimize your way out of that without rethinking the call graph.

Reliability (Fallacies 1 and 5). An in process call either works or it doesn't, and you know immediately. A remote call can: succeed, fail cleanly (connection refused, HTTP 500), or, most dangerously, fail ambiguously. The ambiguous case is: you sent the request, you don't know if it arrived, you don't know if it was processed, you don't know if the response just got lost. This is the "lost response" problem and it is the root of most distributed correctness bugs. Reliability must be re engineered with timeouts (so you stop waiting), retries (so you try again), and idempotency (so retrying is safe).

Transactionality (Fallacy 1, combined with the distributed data model). In a monolith, two writes in the same transaction either both commit or both roll back. In a distributed system, you make two separate network calls to two separate services, each with their own database. There is no global transaction manager. If the first succeeds and the second fails, you have inconsistent state. Re engineering transactionality requires sagas and the transactional outbox pattern, the subject of Rung 8.

Observability (Fallacy 8, broadly). When something goes wrong in a monolith, you have one log stream, one stack trace, one process to attach a debugger to. In a distributed system, a single user request fans out across multiple services. The logs are in different places. The error might have originated three hops back from where it surfaced. Re engineering observability requires distributed tracing: propagating a unique identifier through every hop so you can reconstruct the full call chain after the fact. This is the subject of Rung 9.

The tax varies by distance.

Not all network calls carry the same tax. It helps to think of it as a spectrum.

Same process, different threads: No network at all. The function call model applies fully. The baseline.

Same machine, different processes (e.g., sidecar container in a pod): Loopback traffic. Latency is sub millisecond. Reliability is very high, machine failure takes both down together. Still involves serialization overhead. TCP or Unix domain sockets. Partial failure is theoretically possible but uncommon.

Same datacenter, different machines: This is the typical microservices case. Round trip latency is in the low single digit milliseconds. Reliability is high but not perfect, machines fail, NICs malfunction, switches have bugs. The full tax applies: timeouts are necessary, the lost response case is real, observability must be engineered.

Same cloud region, different availability zones: Latency climbs to the range of single digit to low double digit milliseconds. Network reliability is somewhat lower. This is common for systems that span AZs for redundancy.

Cross region: Latency is fifty to two hundred milliseconds depending on physical distance. This is a qualitatively different regime. Anything that requires synchronous cross region calls on a hot path will be slow. Cross region architectures typically push toward async communication and accept eventual consistency rather than paying the synchronous latency tax.

The implication: same datacenter microservices and global microservices are very different engineering problems. The fallacies apply to both, but the severity of each fallacy's consequences scales with distance.

How the losses map forward through the guide.

You do not need to solve all of these at Rung 2. The value of naming them now is that every subsequent rung is, in part, a targeted answer to one of these losses.

Carrying this table in your head means you can look at a proposed remote call and immediately ask: which fallacy is most likely to bite here, and have I designed a counter?

The Workflow (copy this).

Use this workflow every time you propose adding a new service to service call. It takes about three minutes and prevents hours of production debugging.

Step 1: Name the call.
Write down: what service is calling what service, what operation, and whether it is synchronous (caller waits for a response) or asynchronous (caller fires and moves on).

Step 2: Walk the fallacy checklist.
For each of the eight fallacies, ask: does this call assume the fallacy is false? Specifically:
Reliability, What happens if this call never gets a response? Is there a timeout? Is there retry logic?
Latency, Is this call on a hot path? Is it inside a loop? What is the expected round trip time at p99, not p50?
Bandwidth, How large is the payload? Is the consumer using all of it?
Security, Is this call authenticated? What can a caller do if they can reach this endpoint unauthenticated?
Topology, Is the target's address hardcoded anywhere? How does the caller discover the target?
Administration, Who owns the target service? What is the process for evolving the schema?
Transport cost, How frequently is this called? Is connection pooling in place?
Homogeneity, Are caller and callee using the same protocol version and serialization format? Is this verified by a contract test?

Step 3: Identify the top two risks.
You don't have to solve everything now. Pick the two fallacies most likely to cause an incident for this specific call, and write down what you'll do about each.

Step 4: Note the forward references.
If you're deferring a solution (e.g., "we'll add circuit breakers in Rung 7"), make a note so it doesn't get forgotten.

Step 5: Make the decision explicit.
Synchronous or asynchronous? Why? This forces you to think about temporal coupling before you write code. If the answer is synchronous, you are accepting that the caller's availability is bounded by the callee's availability. Name that tradeoff.

Produce the Artifact.

The handle for this lesson is a fallacy table. Here is the template, fill in the "specific failure" column for your system, and the "our counter" column as you build out rungs 5, 9.

The power of this artifact is not in filling it out once, it's in revisiting it every time you propose a new integration point. Over time, it becomes a living map of the operational risks your architecture carries.

Pitfalls.

Pitfall 1: Assuming retries are free
The tell: a service adds retry logic to a POST endpoint and sees occasional duplicate records in the database. Retries are not safe unless the target operation is idempotent, meaning that calling it twice produces the same result as calling it once. A retry on a "create order" endpoint that is not idempotent creates two orders. The fix: either make the endpoint idempotent (accept an idempotency key in the request, deduplicate on the server side) or use the HTTP method semantics correctly (GET and PUT are idempotent by definition; POST is not). Never add retries to a call without first asking whether the callee can safely receive the same request twice.

Pitfall 2: Ignoring the lost response case
The tell: your error handling has two branches, "success" and "error response from the server." What it doesn't handle: the case where you sent the request, the server received and processed it, but the response never made it back (network partition, crash mid response). From the caller's perspective, this looks identical to "the server never got the request", but the server did process it. If you retry, you may be sending a duplicate. If you don't retry, you may have a silent partial write. The fix: design for at least once delivery with idempotent consumers, or use the transactional outbox pattern (Rung 8). The lost response case is the hardest part of distributed correctness.

Pitfall 3: Treating slow as down
The tell: a service starts responding slowly instead of failing. Callers that only handle "connection refused" or "HTTP 500" keep waiting. Threads pile up. Eventually the caller goes down too. Slow is more dangerous than down because it's contagious, a slow downstream infects your thread pool and propagates the failure upstream. The fix: timeouts on every outbound call (Rung 7). A call that doesn't respond within your SLA budget should be failed fast, not waited on indefinitely. Circuit breakers then prevent you from hammering a slow service repeatedly.

Pitfall 4: Measuring averages instead of tails
The tell: your dashboard shows average response time for service calls is 12ms, looks fine. But 1% of calls are taking 3 seconds. That 1% doesn't move the average much, but it means 1 in 100 user requests is slow. At moderate traffic, that's a noticeable UX issue. At high traffic, tail latency can dominate, many users hit a slow request, and if slow requests hold threads, the 1% becomes a 10% or 50% incident. The fix: measure and alert on percentile latency, specifically p99 and p999. Average latency is a vanity metric for distributed systems. This is explored in depth at Rung 9.

Pitfall 5: Assuming the network failure you tested is the only network failure
The tell: your integration tests mock the target service to return HTTP 500, and your error handling handles it gracefully. But the real network doesn't just return 500, it also drops connections silently, closes them mid stream, returns responses with partial bodies, and causes DNS to time out before the TCP connection is even established. Your mock only tested clean failures; production has messy failures. The fix: chaos engineering tools (even simple ones, randomly delay or drop calls in staging) and a design philosophy that treats every failure mode as eventually possible, not just the ones you've seen.

Pitfall 6: Letting the fallacy table live only in your head
The tell: a new engineer joins the team, adds a synchronous call inside a loop to a third party API, and ships it. They didn't know about the Fallacy 2 issue that bit the team six months ago. The institution's knowledge of the operational tax is not in the codebase. The fix: make the fallacy table (or a version of it appropriate to your system) part of the architecture decision record. New integrations require explicitly naming which fallacies they might trigger and how they're mitigated. Institutional knowledge about distributed systems should be written down, not carried only in senior engineers' heads.

Terms Used.
Operational tax: The additional engineering complexity incurred by distributing a system across process boundaries, timeouts, retries, partial failure handling, observability, schema evolution, that is not present in an in process call.
Eight fallacies of distributed computing: A list of eight false assumptions that engineers commonly make when first building distributed systems: (1) the network is reliable, (2) latency is zero, (3) bandwidth is infinite, (4) the network is secure, (5) topology doesn't change, (6) there is one administrator, (7) transport cost is zero, (8) the network is homogeneous.
Network call vs function call: A function call is a CPU instruction within a single process, sub microsecond, fully reliable, fully observable, sharing the caller's transaction context. A network call crosses a process boundary via a network stack, millisecond or higher latency, subject to packet loss and topology change, requiring explicit serialization, authentication, and failure handling.
Partial failure: A failure mode unique to distributed systems where one component fails while others continue operating. In a monolith, failure of one component typically brings down the whole process. Distributed systems can have one service fail while its callers remain up, requiring callers to handle the absent dependency gracefully.
Temporal coupling: When a caller must wait for a callee to be available and responsive in order to complete its own operation. Synchronous remote calls create temporal coupling: if the callee is slow or down, the caller is blocked.
Idempotency: The property of an operation where executing it multiple times produces the same result as executing it once. An idempotent operation is safe to retry. Example: setting a value to a specific amount is idempotent; incrementing a value is not.
Idempotency key: A unique identifier included in a request by the caller that allows the server to detect and deduplicate duplicate requests caused by retries.
Timeout: A duration after which a caller gives up waiting for a response. Essential on every outbound network call to prevent indefinite blocking.
Retry: The action of re issuing a failed or timed out request. Safe only when the target operation is idempotent.
At least once delivery: A messaging guarantee where the system ensures a message is delivered at least once, accepting that it may be delivered more than once. Requires idempotent consumers.
East west traffic: Network traffic between services inside the same system or datacenter, service to service. Distinguished from north south traffic (client to system). East west traffic is often less secured by default and is a distinct security concern.
Circuit breaker: A pattern that stops calling a failing or slow downstream service after a threshold of failures, giving it time to recover. Analogous to an electrical circuit breaker, it trips open to protect the rest of the circuit.
Tail latency: The latency experienced by requests at the high end of the distribution, p99, p999. Tail latency is often far higher than average latency and is the metric that affects real user experience in a distributed system.
Distributed tracing: A technique for tracking a request as it propagates through multiple services, by propagating a unique trace identifier and recording timing and metadata at each hop. Allows reconstruction of the full call path after the fact.
Correlation ID: A unique identifier attached to a request at the entry point of a system and propagated through every service that handles it. Allows all log entries related to one request to be found and correlated across services.
Schema: The formal definition of the structure of data exchanged between services, field names, types, and constraints. Schema evolution compatibility (backward/forward) is essential when services deploy independently.
Anticorruption layer: An adapter that translates between the model of one service (or external system) and the model of another, preventing the assumptions and vocabulary of one from leaking into the other.
Consumer driven contract testing: A testing approach where each consumer of a service defines the subset of the service's API it depends on, and those contracts are verified automatically on every deploy of the provider service.
Service mesh: Infrastructure layer that handles service to service communication concerns (mTLS, retries, circuit breaking, observability) transparently, without requiring application level code in each service.

Going Deeper.

Read:
The original list of the eight fallacies is widely attributed to Peter Deutsch (with James Gosling often cited as adding the eighth). Any treatment of them in the context of Java distributed systems history gives useful color.
"Designing Distributed Systems" (Burns) covers reliability patterns in depth.
"Release It!" (Nygard) is the canonical treatment of stability patterns in production: timeouts, circuit breakers, bulkheads. It predates the microservices term but is entirely applicable.

Practice:
Take a system you know, a monolith, a side project, anything, and fill in the fallacy table for one integration point it has or might have. You don't need a microservices system to do this. Any HTTP call to an external API exercises all eight fallacies.
Find the slowest RPC or HTTP call in any system you work in. Measure its p50, p95, and p99 latency. Notice the gap between p50 and p99. That gap is the tail latency, the part that affects real users disproportionately.

Bridge to Rung 3:
The operational tax has a specific consequence for how you draw service boundaries: every remote call you create pays the tax. Therefore, you want remote calls to be fewer, not more. But how do you minimize remote calls without collapsing back into a monolith? The answer is to draw boundaries along business capabilities and bounded contexts, so that the data and operations that are needed together are co located in the same service, minimizing cross boundary calls. A service boundary that requires a synchronous chain through three services to complete one business operation is a signal that the boundary is wrong. Rung 3 gives you the tools to find the right boundary in the first place.


Part 7. Boundaries From Business Capability.

Lesson 3, Boundaries From Business Capability.
The seam you draw is the system you get: cut services along business capabilities and bounded contexts, and every future change lands in one service; cut along technical layers, and every future change touches all of them.

Tier: Novice Lesson handle: A context map for a sample domain, 3, 6 bounded contexts named by capability, a ubiquitous language note per context, the relationships between them, and a flagged uncertain boundary with the user action that would expose it.

Intuition.

Picture a professional kitchen at a busy restaurant. The kitchen is divided into stations: the grill station, the cold prep and salad station, the pastry station, the sauce station. Each station is staffed by cooks who own their work end to end. The grill station takes in a raw protein and produces a plated, cooked protein. The pastry station takes in raw ingredients and produces desserts. When a ticket comes in for a steak dinner with a side salad and a chocolate tart, each station works on its part simultaneously and independently. The expediter assembles the final plate. No station needs to reach into another station's workspace to get its work done.

Now imagine an alternative kitchen organized by tool type instead of by output. There is a Knife Room where all cutting happens, a Pan Room where all frying and sautéing happens, a Bowl Room where all mixing happens. To prepare a single salad, a cook must walk to the Knife Room to chop vegetables, then carry the vegetables to the Bowl Room to dress them, then walk back to the Knife Room to cut the garnish, then back to the Bowl Room again. Nothing owns a dish end to end. The rooms are optimized for tool consolidation, not for producing food. Every ticket requires a choreographed march through the whole kitchen.

This is precisely the difference between services cut by business capability and services cut by technical layer. The Kitchen organized by station is high cohesion, low coupling: each station owns its domain completely. The kitchen organized by tool type has low cohesion and high coupling: every output requires coordination across every room, and changing the way salads are made requires you to negotiate with the Knife Room, the Bowl Room, and whoever manages the refrigerators.

When teams build a "database service," a "business logic service," and a "UI service," they have built the Knife Room, Pan Room, and Bowl Room. And they pay for it with every single feature.

What's Actually Happening.

The layer based anti pattern and why it guarantees lockstep change.

The most natural decomposition for a developer who thinks in terms of the tech stack is to split along technical concerns: the persistence layer, the application layer, the presentation layer. It feels principled. It matches the architecture diagrams we drew in school. But it produces a failure mode that is almost mathematically guaranteed.

Consider a feature request: "When an order is placed, deduct the item from inventory and send the customer a confirmation email." In a layer cut system, this change touches the database service (add the order row, decrement the stock row, log the email event), the logic service (add the orchestration that calls those writes and decides when to send the email), and possibly the UI service (expose the confirmation). You cannot ship this feature without coordinating a deploy across all three services simultaneously. That coordination cost is not a one time price. It is the permanent price of every feature, forever, because every business capability inevitably involves all three layers.

This is what is meant by "lockstep change." The services cannot be deployed independently because they are not independently capable. They are fragments of capability, not complete capabilities. The technical seam guarantees coupling because business capabilities naturally span all layers.

Business capability as the correct cut.

A business capability is a thing the business does, something that has meaning to a non technical stakeholder. Order management is a business capability. Inventory tracking is a business capability. Billing and payments is a business capability. Notification delivery is a business capability.

Each capability naturally owns its full stack: its data, its logic, its interface. The Order Management service knows everything about orders, it persists them, enforces their rules, and exposes them. It does not ask permission from a "database service" to write a row. It writes its own rows to its own data store. This is the key insight: when you align a service with a capability, the service naturally wants to own all of the layers within its domain. The layers become internal implementation details, not service boundaries.

When you think of the system this way, the feature "when an order is placed, deduct inventory and send email" becomes: the Order Management service records the order and publishes an event; the Inventory service listens for that event and decrements its count; the Notification service listens and sends the email. Order Management did not need a simultaneous deploy of two other services. It did its job. The other services reacted. Each service is independently deployable because each owns one complete capability.

Bounded context: where a word means exactly one thing.

Business capabilities give you the gross cut. Bounded contexts from Domain Driven Design (DDD) give you the precise intellectual tool for drawing the seam.

A bounded context is a region of your system, a region of your codebase, your team's responsibility, your data model, inside which every term in your domain language has a single, unambiguous meaning. The word "customer" inside your Billing context means a legal entity with a payment method, a billing address, and a credit status. The word "customer" inside your Support context means a person with a communication history, a timezone, a satisfaction score. These are not the same thing. They happen to refer to the same human being in the world, but inside each context they carry completely different data, different rules, and different behaviors.

If you model a single "Customer" entity that tries to satisfy both contexts, you get an object that is simultaneously too big (carries fields irrelevant to each context) and fragile (a billing rule change forces a redeploy of everything that touches Customer). The bounded context says: define "customer" once inside Billing, define "customer" once inside Support, and let them be different. The contexts are allowed to contain different models of the same real world concept because they have different concerns.

Same customerId, two unrelated shapes, each context only carries what it actually needs.

This matters for service boundaries because bounded contexts are natural service boundaries. A bounded context already has the property of high cohesion (every concept inside it is coherent with every other concept inside it) and low coupling (concepts outside the context are represented by simplified translation objects, not by direct references to the foreign model). Drawing a service boundary around a bounded context is often the right first move.

Ubiquitous language as the seam finder.

How do you know where one bounded context ends and another begins? Listen for language shifts.

Ubiquitous language is the shared vocabulary that the development team and the domain experts use within a bounded context. It is the language of the code: class names, method names, field names, event names all use the same words the business uses. When you are talking with a product manager about the Order Management context, the words "order," "line item," "fulfillment status," and "shipping address" flow naturally and mean the same thing to everyone in the room.

Now walk over to the billing team and listen to how they talk. They say "invoice," "line item," "payment status," "billing address." The words are different. "Line item" might even look the same but mean something subtly different, a billing line item has a tax code and a payment terms modifier, while a fulfillment line item has a warehouse SKU and a pick priority.

The language shift is the seam. When you notice that the same concept starts carrying different names and different rules in different parts of the business conversation, you have found a boundary. Code that tries to unify these concepts under a single canonical model is fighting the domain. A service boundary at the language shift stops the fight.

A practical way to do this: sit in on cross team meetings, especially handoffs. The moment someone says "oh, when you say X, you mean the billing X, not the fulfillment X", draw a line there.

The cohesion/coupling heuristic.

Two complementary forces tell you when a boundary is right:

High cohesion inside means that the code, data, and concepts inside a service belong together. They change together. They are owned by the same team. They speak the same language. When you add a feature inside this service, the work stays mostly inside this service. You are not constantly reaching out to other services to make the change complete.

Low coupling across means that services communicate through stable, intentional interfaces. One service does not know about the internals of another. It calls an API or consumes an event and trusts the published contract. When the internals of Service A change, Service B does not notice, because B only depends on A's contract, not its implementation.

The useful mental test: if you need to change how orders are taxed, how many services do you need to touch? If the answer is one, the Billing or Order Management service, your boundaries are probably right. If the answer is four, your boundaries are almost certainly wrong.

The strongest wrong boundary signal: the synchronous chain.

There is one signal that should make you stop, back up, and reconsider your boundaries more urgently than any other: a single user action that requires a synchronous chain through three or more services.

A user clicks "Place Order." Your frontend calls the Order service. The Order service synchronously calls the Inventory service to check stock. The Inventory service synchronously calls the Pricing service to confirm the price. The Pricing service synchronously calls the Discount service to apply any active promotions.

Each hop adds latency. Each hop adds a failure mode. But more importantly, this chain is telling you something about your boundaries: these services are not independently capable. They are fragments of the "place order" capability, carved up in a way that forces them to work together synchronously to complete a single logical operation. That is almost the definition of wrong boundaries.

A single user action forced through four synchronous hops, the strongest signal these boundaries were cut wrong.

The right response is not to optimize the chain. The right response is to ask: should some of these services be merged into one? Or should the communication be made asynchronous so the chain is not a blocking path? In Rung 5 we will look at sync vs async in depth, but even at this rung the diagnostic is clear: a three service synchronous chain for one user action is a smell that something was cut wrong.

Context map relationships.

Once you have drawn your bounded contexts, you need to describe how they relate to each other. A context map is a diagram (or even just a list) that documents those relationships. Three relationships are worth knowing at this level:

Shared kernel. Two teams agree to share a small, explicitly defined piece of their domain model. This is a deliberate coupling: both teams own the shared piece, both must agree before changing it. It reduces translation work but creates coordination overhead. Use it sparingly and only when the overlap is genuinely small and stable.

Customer/supplier. The downstream context (the customer) depends on the upstream context (the supplier). The supplier publishes a contract; the customer consumes it. The supplier has the power and the responsibility to not break the customer. This is the most common relationship in practice: the Order service is a customer of the Inventory service, consuming its API to check availability.

Anticorruption layer. When a downstream context needs to integrate with an upstream context whose model is messy, legacy, or badly aligned with the downstream's language, the downstream builds a translation layer, an anticorruption layer (ACL), that converts the upstream's concepts into the downstream's language before letting any of that data into its own model. The ACL prevents the upstream's model from "leaking" into and corrupting the downstream's clean model. If you are integrating with an external payments provider whose API uses concept names that clash with your own domain language, the ACL translates at the boundary.

The coarseness spectrum: start coarse, split later.

One of the most consequential decisions you will make early in a microservices decomposition is how fine grained to cut. The temptation is to cut finely, small services feel clean, focused, and micro. But fine grained cuts made too early are one of the most common and painful mistakes in the field.

Think of the spectrum as going from "coarse" (a few large services, each owning a substantial capability) to "fine" (many small services, each owning a narrow operation). The right starting point is almost always coarser than your instincts suggest.

Here is why: splitting is easy, merging is hard. If you start with an Order Management service and later realize it is too large, you can extract a Fulfillment service from it with a well defined event stream and a clear data ownership split. The split is a deliberate refactor with a clear seam to cut along. But if you start with seventeen fine grained services and discover that five of them always change together, always deploy together, and are always in each other's synchronous call paths, merging them back together requires dismantling contracts, migrating data stores, and re orchestrating teams. The operational cost of that merge is enormous.

The coarseness spectrum also interacts with team size. Conway's Law, the observation that organizations produce systems that mirror their communication structures, tells you that the right granularity of services is roughly the right granularity of teams. If you have four engineers who all know the whole domain, you probably want two or three services, not twelve. If you have twelve engineers split into four independent teams each owning a capability, four or five services starts to make sense. Fine grained services require fine grained independent teams to maintain them without coordination overhead eating all your gains.

The practical advice: start with contexts that correspond to organizational capabilities as they exist today. You can always split a service when a team grows and a seam becomes clear. The seam will be obvious when it arrives because the language will have shifted and two sub teams will already be arguing over the model.

Event storming lite: finding capabilities by following the verbs.

Event storming is a facilitated workshop technique where you map out a domain by writing down domain events on sticky notes, things that have happened, expressed in past tense, and then organizing them by the business flows they belong to. It is a rich, full day process when done thoroughly.

A lighter version is enough to find service seams. The idea: gather everyone who understands the business and ask them to describe what happens in the system, told as a series of events in past tense. "Order was placed." "Payment was confirmed." "Inventory was decremented." "Shipment was dispatched." "Customer was notified." Write each one down. Then look for natural groupings: which events are owned by the same team? Which events are triggered by the same actor? Which events speak the same language?

The clusters that emerge, the groups of events that share ownership, share language, and share a natural lifecycle, are candidate bounded contexts. The places where you have to translate a concept as it moves from one cluster to another, where "order" becomes "invoice," where "customer" becomes "recipient", are candidate seam locations.

You do not need to be exhaustive. Even a thirty minute whiteboard session using this approach will surface more boundary insight than hours of architectural theorizing from first principles.

The Workflow (copy this).

Use this process when you are decomposing a new domain or re evaluating existing service boundaries.
Gather the domain experts. This means product managers, domain experts, and at minimum one engineer who has worked in each area. The goal is to capture the real language of the business, not the language of the code.
Run an event storming lite session. Ask participants to narrate what the system does as a sequence of past tense events. Write each event on a card or sticky note. Do not debate structure yet, just get the events on the table. Aim for 20, 40 events for a medium complexity domain.
Look for language shifts. Go through the events and mark every place where the same real world concept is described with a different word, or where the same word is used but seems to carry different meaning in different parts of the flow. Circle these moments. They are your candidate seams.
Group events into clusters by ownership and language. Physically move the event cards into groups where the language is consistent and the ownership is clear. Each group is a candidate bounded context. Name each cluster with a business capability noun: "Order Management," "Inventory," "Billing," "Notifications," not "Service A."
Write a ubiquitous language note for each context. For each cluster, list three to five key terms and their precise meanings within that context. "Customer in Billing: a legal entity with a payment method and a credit status." This is a one paragraph note, not a full glossary. It exists to make implicit language differences explicit.
Draw the relationships. Between each pair of contexts that communicate, label the relationship: customer/supplier, shared kernel, or anticorruption layer. Note which direction the dependency flows, which context depends on which.
Flag uncertain boundaries. Identify any seam you are not confident about. For each uncertain boundary, name the specific user action or workflow that crosses it and ask: "Does this workflow require a synchronous chain across both sides of this boundary?" If yes, that is your evidence to either merge the contexts or redesign the communication to be asynchronous.
Sanity check granularity. Count your contexts. If you have more than one context per engineer on your team, you are probably too fine. If you have fewer contexts than you have genuinely independent teams, check whether a large context is hiding two distinct capabilities that should be separated.
Document the context map. Produce the artifact below.

Produce the Artifact.

A context map for a sample e commerce domain. Fill in the bracketed sections with your actual domain terms.

Pitfalls.

Pitfall 1: The Entity Service, "We have a User Service and everything depends on it"

The tell: Your team names a service after a core domain entity ("User Service," "Product Service," "Order Service") and then every other service calls it constantly. The User Service becomes a synchronous dependency for authentication, profile lookup, permission checks, and notification preferences, all in one.

Fix: Ask what capability owns each of these concerns. Authentication is a security capability. Profile management is a user settings capability. Notification preferences belong in the Notifications context. The "User Service" is not a capability; it is an entity in disguise. Break it apart by asking "what does this service do for the business?" not "what does it store?"

Pitfall 2: Splitting by noun rather than capability

The tell: You have a "Product Service" that handles catalog display, a "Pricing Service" that computes prices, and an "Inventory Service" that tracks stock, but every single product page load requires synchronous calls to all three. You have split the "browse the catalog" capability into three fragments.

Fix: Consider whether catalog browsing, pricing, and inventory availability belong together in a single "Catalog" bounded context, even if they eventually split when the team grows. The test is: does completing the primary user action (displaying a product page) require reaching outside this context? If yes, the context may be too narrow.

Pitfall 3: Ignoring the language shift

The tell: You have a "Customer" model that is shared across five services. It has 47 fields. Billing needs tax IDs and payment methods. Support needs ticket history and sentiment scores. Shipping needs delivery preferences and address validation flags. Every team argues about which fields belong in Customer and the model grows without bound.

Fix: Let the language shift guide you. "Customer" in Billing is a billing entity. "Customer" in Support is a support subject. "Customer" in Shipping is a recipient. Define each one separately in its own bounded context. They will share an identifier (the same customer ID) but not a model. Translation happens at the boundary, not inside a mega entity.

Pitfall 4: Too fine boundaries that create chatty chains

The tell: You have a "CreateOrder" service, a "ValidateOrder" service, a "PriceOrder" service, and a "ConfirmOrder" service. These were cut along the steps of the order workflow, each step in its own service. To place an order, the request passes through all four in sequence, synchronously.

Fix: Step of a workflow is not a capability. The whole workflow is the capability. Order Management owns the entire lifecycle of an order from placement through handoff. The steps are internal, methods, not services. Merge them. Split again only if a genuine team and language boundary emerges later.

Pitfall 5: Skipping the context map and going straight to code

The tell: The team spends two weeks building services without drawing the relationships, and then discovers that two services are talking to each other in circular ways, Service A calls Service B, which calls Service A in a different flow. No one drew this out before coding.

Fix: The context map is a thirty minute whiteboard exercise, not a weeks long architecture astronaut project. Draw it first, even roughly. The act of drawing it forces the questions that will save you from circular dependencies: "Why does Billing need to call Order Management? Shouldn't it just consume an event?" That question, asked before coding, costs thirty seconds. Asked after two weeks of implementation, it costs two weeks of rework.

Pitfall 6: Treating the context map as permanent

The tell: The team draws the context map at the start of the project and treats it as fixed. Six months later, the Notifications context has grown to include personalization logic, A/B testing, and campaign management. It is now owning a business capability (marketing) that is distinct from transactional messaging, but no one re examines the boundary.

Fix: The context map is a living document. Review it when a context's team grows significantly, when a context starts owning concepts from a clearly different part of the business conversation, or when a new capability emerges. The map should be updated at least at each major product milestone.

Terms Used.
Bounded context: A region of the system, code, data, and team, inside which every domain term has a single, unambiguous meaning. The natural unit of decomposition in Domain Driven Design.
Business capability: A thing the business does that has value and meaning to non technical stakeholders. The correct unit for naming and sizing a microservice.
Cohesion: The degree to which the elements inside a service belong together and change together. High cohesion means a service owns one complete capability.
Context map: A document or diagram that names each bounded context and describes the relationships between them, including which direction dependencies flow.
Conway's Law: The observation that organizations design systems that mirror their communication structures. A useful constraint: the right granularity of services roughly matches the right granularity of teams.
Coupling: The degree to which one service depends on the internals of another. Low coupling means services depend only on each other's published contracts, not their implementations.
Anticorruption layer (ACL): A translation layer built by a downstream bounded context to convert an upstream context's model into its own language, preventing the upstream model from leaking into and distorting the downstream model.
Domain driven design (DDD): A software design approach centered on building a model of the domain in close collaboration with domain experts, using the domain's language as the language of the code.
Independently deployable: The property of a service that can be built, tested, and released without requiring simultaneous deployment of any other service.
Service boundary: The explicit interface, API, event contract, or both, that defines what a service exposes and what it keeps private.
Shared kernel: A context map relationship in which two bounded contexts share a small, explicitly agreed upon piece of their domain model, with both teams responsible for maintaining it.
Customer/supplier (context map relationship): A relationship in which a downstream context (customer) consumes the API or events published by an upstream context (supplier).
Ubiquitous language: The shared vocabulary used by developers and domain experts within a bounded context, reflected directly in the names of code entities, methods, events, and fields.
Microservice: An independently deployable unit of software that owns a single bounded business capability, including its own data storage, and communicates with other services only through published interfaces.
Distributed monolith: A system deployed as multiple services that are so tightly coupled, through shared databases, synchronous chains, or shared code, that they cannot be deployed independently, combining the operational complexity of microservices with none of the organizational benefits.

Going Deeper.

Read:
Eric Evans, Domain Driven Design (2003), Chapters 2, 4 on the ubiquitous language, and Chapter 14 on bounded contexts and context maps. These are the source concepts for everything in this lesson.
Vaughn Vernon, Implementing Domain Driven Design, More practical and example driven than Evans; the context maps chapter is particularly concrete.
Alberto Brandolini's writing on Event Storming, the originator of the technique; his material explains how to run the full workshop, not just the lite version used here.

Practice:
Take a domain you already know well, your day job, a side project, a hobby, and run a twenty minute event storming lite session with yourself. Write ten to twenty past tense events. Group them. Name the groups. See if a language shift appears.
Draw a context map for a system you have worked on. Identify one boundary that was drawn wrong by the criteria in this lesson. What would the correct boundary have been? What would have been different about the codebase?

Bridge to Rung 4:
This lesson established where to draw the boundary, along capability and language. The next lesson asks what happens inside that boundary: who owns the data? The answer is that each bounded context owns its own data store exclusively and exposes that data only through its public interface. Once you have named your contexts, the question becomes: what does it mean that Billing has its own database, Order Management has its own database, and neither can see the other's? Rung 4 is the data ownership story, and the cautionary tale of what happens when teams share a database across context boundaries and slide back into a distributed monolith.


Part 8. Data Ownership And The Shared Database Trap.

Lesson 4: Data Ownership and the Shared Database Trap.
The silent reversion: Keeping a shared database after splitting your services doesn't give you microservices, it gives you a distributed monolith with all the pain of the network and none of the independence you came for.

Tier: Novice Lesson handle: A data ownership map, each core entity assigned one owning service, every cross boundary data need labeled with its access mechanism (sync API call or local event fed replica), and all naive cross service JOINs and foreign keys flagged and rewritten.

Intuition.

Picture four roommates sharing one bank account.

The idea made sense at move in: pool the money, pay rent from one place, no messy transfers. But the moment one roommate wants to buy a couch, she has to check with the other three. One of them is traveling and unreachable. Another disagrees on the budget. The third just made a large purchase nobody knew about. Every financial decision, including small ones, requires a group meeting, because the account is the single point of coordination. Nobody can act independently. Change one person's deposit schedule and you've changed the financial behavior of everyone else in the house.

Now imagine each roommate has their own bank account. They agree, upfront, on how shared costs are handled: rent is transferred to the person on the lease on the first of the month; groceries are split via a weekly Venmo. The interface between them is small and explicit. Each person can otherwise spend, save, and change their own habits without needing anyone else's permission. The agreements are the API. The private account is the private data store.

That is the entire lesson.

A shared database is the shared bank account. Every service that reads and writes to it is a roommate with a debit card. When one team needs to rename a column, add a NOT NULL constraint, or restructure a table to fit their new domain model, every other service is affected, whether they wanted to be or not. The "microservices" label on your architecture diagram is irrelevant. The database is where the coupling actually lives, and the database is still shared.

The fix is not to pretend you can share a database carefully. The fix is the same one the roommates used: each service owns its own data, and any cross boundary access happens through an explicit, agreed upon interface, either an API call to the owning service, or a locally maintained replica kept fresh by listening to the owning service's events.

What's actually happening.

The core rule, stated plainly.

Every piece of data in your system has exactly one owning service. That service is the only thing that writes to that data. It is the only thing that defines the schema for that data. External services do not read from that service's database directly. They ask the service for what they need, through an API, or they maintain their own local copy of whatever subset of the data they care about, kept up to date by listening to events.

This rule sounds simple. It is also one of the most consistently violated principles in real world microservices migrations, and the violations are almost always invisible until something breaks.

Why the shared database is such a trap.

When teams start splitting a monolith into services, the database is usually the last thing to move. The application layer gets decomposed first, new services get deployed, API calls replace in process function calls, but the services all continue pointing at the same relational database. This is understandable. Moving data is hard. Schema ownership is contested. The safest short term choice is to leave the database alone.

The problem is that "we'll migrate the data later" becomes "we never migrated the data." And so the system runs for months or years in this half migrated state, accumulating patterns that depend on the shared database and making the migration progressively harder.

Here is what the shared database does to you in practice:

Schema changes become coordinated deploys. If the Orders service wants to rename customer id to buyer id in the orders table, because their domain model evolved, they have to check every other service that reads from that table and coordinate a simultaneous update. The database has become an implicit contract between every service that touches it, with no versioning, no deprecation, and no clear ownership. A change that should be an internal Orders concern becomes an org wide event.

Deploy independence disappears. The Orders service and the Inventory service are both reading from the same products table. Orders uses columns A, B, and C. Inventory owns columns A through H and wants to do a migration. Now Inventory cannot deploy its migration without also deploying a version of Orders that handles the new schema. The services are independently deployable in name only. In practice, they move together. This is the distributed monolith: you have the network overhead and operational complexity of distributed systems, but the deployment coupling of a monolith.

Independent scaling dies. If the Orders service generates ten times the read load of the Inventory service, but they share a database, you cannot scale their data tiers independently. Every scaling decision is a compromise, because the resource being scaled is shared.

Failures cross service lines unexpectedly. A long running analytical query from a reporting process that happens to have direct database access can hold locks that block the Orders service's writes. An index that one service added to optimize its own queries can slow down writes that another service depends on. The blast radius of a problem is the entire database, not a single service.

All of this happens not because the services themselves are poorly designed, but because they are sharing the resource that should be their most private concern.

The uncomfortable consequence: duplication and denormalization.

Accepting the data ownership rule means accepting something that feels deeply wrong to anyone trained in relational database design: you are going to duplicate data. Deliberately. On purpose. As a feature, not a bug.

In a monolith backed by a single normalized database, foreign keys and JOINs are the natural way to assemble data from multiple entities. An order has a customer id that points to a row in the customers table. When you need to display an order with the customer's current address, you JOIN the two tables. The data lives in one place; you reach it via relational machinery.

Once you split Orders and Customers into separate services with separate databases, that JOIN is no longer available. The Orders database does not have a customers table. You have two options for every piece of customer data that the Orders service needs:
Make a synchronous API call to the Customers service at query time to fetch whatever customer data you need right now. This gives you fresh data, the customer's current address, their current account status, but it means the Orders service is temporarily coupled to the Customers service at runtime. If the Customers service is slow or unavailable, the Orders service experiences that pain.
Maintain a local replica of the customer fields you care about, kept up to date by subscribing to events published by the Customers service, events like CustomerAddressUpdated, CustomerAccountDeactivated. The Orders service keeps its own private projection of this data. It can query it without any network call to the Customers service. But the data might be slightly stale: if a customer changed their address ten seconds ago and the event hasn't propagated yet, the Orders service is still working with the old address.

Neither option is free. Both represent a real cost that you did not pay in the monolith. But both are far better than sharing the database, because they make the dependency explicit, versioned, and negotiable. The Customers service can change its internal schema however it likes, as long as it keeps publishing the same events and honoring its API contract.

The key mindset shift: denormalization is not a mistake in a microservices system. It is the price of independence. You are trading storage space and some data freshness for the ability to deploy, scale, and change services independently.

How a service keeps a local replica fresh.

When a service decides to maintain a local replica of data owned by another service, it needs a mechanism to keep that replica current. The standard approach is event driven:

The owning service publishes events whenever its data changes. CustomerAddressUpdated, ProductPriceChanged, InventoryLevelAdjusted. The consuming service subscribes to these events. When it receives an event, it updates its local replica accordingly.

This is an eventually consistent system. There is always a window, often very small, sometimes longer under load, between when data changes in the owning service and when that change is reflected in every consuming service's replica. The consumer is always working with a snapshot of the data as it existed at some point in the recent past.

This is fine for a large class of use cases. If the Orders service is displaying the customer's shipping address for a new order, a replica that is a few seconds stale is completely acceptable. The customer entered that address hours ago, and they expect to see it on their order.

It is not fine for all use cases. If the Orders service needs to check whether a customer's payment method is currently valid before accepting a new order, working from a stale replica is risky. That is a case where a synchronous call to the owning service, fetching the current, authoritative value, is the right choice, even at the cost of runtime coupling.

The decision between replica and synchronous call should always be driven by the question: how bad is it if the data I use is a few seconds, a few minutes, or a few hours old for this specific use case?

The freshness question, not habit or convenience, decides which mechanism you reach for.

An event published by the owning service to keep that replica fresh has a concrete shape, enough for the consumer to update its local copy without calling back:

Cross service JOINs and foreign keys as design smells.

When you see a cross service JOIN in a code review, a query that starts in one service's database and pulls in a table owned by a different service, you are looking at a boundary violation. The same is true of a hard foreign key constraint in one service's database that references a table in another service's database.

These patterns mean one of two things: either the data is still shared (the databases are the same database, or have direct access to each other), or the service that is doing the JOIN has stolen read access to another service's database. Both are violations of data ownership.

The fix is almost always one of:
Identify which of the two services actually owns the combined data need, and move the query logic there.
Have the consuming service maintain a local replica of the foreign data it needs, and do the "JOIN" in application code against local data.
Expose an API endpoint on the owning service that handles the combined query and returns what the consumer needs.

A cross service JOIN is also sometimes a signal that the service boundary itself is wrong. If Service A and Service B are constantly joining their data together, they may belong in the same service, or you may have cut the boundary through a single business capability rather than between capabilities. (This is the Rung 3 lesson asserting itself again.)

Eventual consistency and honesty with users.

If your service is working from an eventually consistent replica, your users are, whether they know it or not, sometimes seeing slightly stale data. This is not a problem you can hide. It is a constraint you have to design around.

Honest system design means knowing, for each piece of data you display, whether you are showing the authoritative current value or a recent replica. It means designing UIs and user flows that set correct expectations. If a user just changed their address in their profile and immediately goes to checkout, and the checkout page shows the old address, that is a bad experience. You need either a synchronous fetch for that specific field, or a mechanism to prefer the freshly entered value over the replica until the event has had time to propagate.

It also means not treating a replica as a source of truth for consequential writes. If you are about to deduct from a customer's credit balance, do not base that decision on a replica of their balance that might be stale. That is a case for either a synchronous call to the authoritative service, or a design that defers the write until consistency can be confirmed (the distributed transaction problem, which is Rung 8's territory).

The spectrum: how strict does the isolation need to be?.

The principle of database per service, every service has its own completely separate database instance, possibly even a different database technology, is the strict end of the spectrum. It gives you the hardest guarantee of isolation: it is physically impossible for Service A to do a JOIN against Service B's tables, because they are on different database servers.

This is the right target for a mature microservices architecture, but it is not always where you start. Two transitional positions are worth knowing:

Schema per service in one database instance. Each service gets its own schema (in the sense of a named namespace, a PostgreSQL schema, a SQL Server schema, separate tables with strict ownership conventions). They share the database server and potentially the connection pool. This reduces operational overhead while enforcing ownership conventions in code review and CI checks. A shared server means you still have some risk of cross schema queries and some shared failure surface, but it is a reasonable transitional step.

Separate database instances on shared infrastructure. Services each get their own database, but those databases run on shared infrastructure (shared cloud database service, shared host). This gives you the isolation benefits of separate schemas but adds some operational complexity. It is a common stopping point for teams that have committed to the principle but are managing costs.

The target is full database per service. The transitional positions are acceptable stages on the way there, not permanent stopping points, because the enforcement of ownership conventions is only as strong as your team's discipline, and discipline erodes under deadline pressure.

The workflow (copy this).

Use this workflow when you are designing a new system, auditing an existing one, or planning a migration.

Step 1: List every significant entity in your system.

Write down the nouns: Order, OrderLineItem, Customer, Product, InventoryLevel, PaymentMethod, Shipment, Review, Coupon, Warehouse. Do not worry yet about which service owns what. Just enumerate the things.

Step 2: For each entity, name the single service that owns it.

Ask: which service is responsible for the lifecycle of this entity, creating it, updating it, deleting it, defining what fields it has? There must be exactly one answer. If you want to say "both Orders and Inventory own Product," you are wrong, one of them owns the Product's core identity and price, and the other might own the inventory level for that product. Split the entity if needed. But every entity (or sub entity after splitting) must have exactly one owner.

If two teams fight over who owns an entity, that is a signal you may have a wrong service boundary. Ownership disputes usually mean the two services are actually one service that got split along the wrong line.

Step 3: For each service, identify what data from other services it needs.

Go service by service. Ask: what data does this service need that it does not own? Write it down: "Orders service needs customer shipping address (owned by Customers service)." "Orders service needs product name and price at time of purchase (owned by Products service)."

Step 4: For each cross boundary data need, decide the mechanism.

For each item in Step 3, make a deliberate choice:
Synchronous API call: Use when you need the authoritative, current value right now, and you can tolerate a runtime dependency on the owning service being available. The call blocks until it returns.
Local event fed replica: Use when the data does not need to be perfectly fresh for your use case, or when you need to query it at high volume or without network round trip overhead. You subscribe to events from the owning service and maintain a local projection.

Label each cross boundary need with the mechanism you chose and why.

Step 5: Flag every cross service JOIN and hard foreign key.

Scan your current data model or query code for queries that cross service boundaries, either explicit JOINs or application layer "JOIN in code" patterns that depend on direct database access to another service's tables. Mark each one. These are debts.

Step 6: Rewrite each flagged pattern.

For each flagged JOIN or foreign key, apply the appropriate fix from Step 4: expose an API endpoint on the owning service, replace the JOIN with a replica lookup, or reconsider the service boundary.

Step 7: Document the result as your data ownership map.

The output of steps 1, 6 is your data ownership map (the artifact at the end of this lesson). Keep it current as the system evolves.

Produce the artifact.

Your data ownership map. Copy and fill this template for your system. A small e commerce example is shown.

The completed map becomes a living document. Any pull request that introduces a new cross service data access pattern should update this map and get explicit review.

Pitfalls.

Pitfall 1: The "it's just reference data" exception

Teams often carve out an exception for so called reference data: country codes, currency codes, product categories, tax classifications. "Everyone needs it, it barely changes, let's just put it in a shared table."

The tell: the "reference data" table grows. First it's country codes. Then it's status enumerations. Then it's config values. Then it's something that does change and now requires coordination. The shared reference data table becomes a grab bag that every service depends on.

Fix: reference data still has an owner. A CountryService or a ConfigurationService publishes it. Consumers who need it either call that service or, more commonly, cache it aggressively (even embedding a static copy in their own service at deploy time). Static reference data that truly never changes can be bundled as a library or configuration artifact. But it still has an owner, and the ownership is explicit.

Pitfall 2: Hidden foreign keys

Your service stores a customer id column. Perfectly fine, that's a soft reference, just an identifier. But then, under deadline pressure, someone adds a JOIN in the application layer that fetches the customer row from the shared database using that ID. No FK constraint in the database schema, it's not "really" a foreign key, but it's functionally identical.

The tell: a JOIN in application code between a table your service owns and a table it does not own. Or a raw database connection string in Service A's config that points to Service B's database.

Fix: treat application layer cross service JOINs with the same severity as schema level FK violations. Make cross service data access go through an API or an explicit replica. Add a CI check or code review gate for raw connection strings pointing to another service's database.

Pitfall 3: Syncing data by direct database access

A consuming service needs to keep a replica of the Orders data. The quick solution is to poll the Orders database directly every five minutes and copy any rows that have changed since the last poll.

The tell: a scheduled job (often a cron or a background worker) that reads directly from another service's database. Also visible as a replication job that uses the source database's user credentials.

Fix: this is as bad as sharing the database at write time, it creates the same coupling on reads. The owning service should publish events when its data changes. Consuming services subscribe to those events. If event publishing is not yet implemented, a change data capture mechanism on the database's own transaction log (rather than polling application tables directly) is a more decoupled transitional approach, but the target is explicit event publishing.

Pitfall 4: Treating a replica as a source of truth

A service maintains a replica of customer account status. It receives events and updates its local copy. Over time, the team forgets the replica is a replica. They start treating it as authoritative. When a customer dispute arises, they cite the replica's value as the definitive account status at the time of a transaction.

The tell: the consuming service is making consequential write decisions (charging a card, committing inventory) based on the replica value without validating against the owning service. The consuming team cannot tell you the maximum staleness their replica might have.

Fix: know, for each replica you maintain, what the maximum acceptable staleness is for the use case. For consequential writes, make a synchronous call to the owning service. If a replica is being treated as authoritative, promote it: either make it the actual owner, or build an explicit consistency check.

Pitfall 5: Analytics and reporting dragging you back to cross service JOINs

The hardest case. Your CFO needs a report that combines order totals, customer segments, product categories, and inventory movement. All of those entities live in different services with different databases. The tempting solution is to give the reporting tool read access to all of them and write a big cross service JOIN query.

The tell: a reporting database or analytics warehouse that has direct read connections to multiple services' production databases. Or a "read replica" that is actually a copy of multiple services' databases, accessed with cross database queries.

Fix: this is one of the few legitimate reasons to maintain a purpose built read model. An analytics pipeline, using event streams from all the owning services to build a denormalized reporting database, lets you do cross entity queries without coupling the operational services. The key distinction: the analytics store is downstream of the events, not a shared operational database. It has no write path back to any service. It is explicitly and exclusively a read model for analytics. This is acceptable. Giving your reporting tool direct read access to Service B's production database is not.

Pitfall 6: No owner assigned, so everyone writes

An entity exists in the system, say, a "tag" or a "label", and when you try to assign ownership, the answer is "well, multiple services create tags." Nobody wanted to own it, so nobody does, and now every service writes directly to a shared tags table.

The tell: a table in the shared database that has no obvious single owner and shows write activity from multiple services.

Fix: assign an owner. If the entity genuinely needs to be created by multiple services, it still has one owner for schema and lifecycle purposes. Other services create tags by calling the owner's API. The owner applies its business rules and writes to its own database. Distributed creation does not require distributed ownership.

Terms used.
Data ownership: The principle that each piece of data in a distributed system has exactly one service responsible for writing, evolving, and defining the schema for that data.
Database per service: The architectural pattern in which each microservice has its own dedicated database (or schema) that no other service accesses directly.
Shared database trap: The anti pattern in which multiple services all read from and write to the same database, recreating tight coupling at the data tier despite apparent service decomposition.
Distributed monolith: A system that has been split into multiple deployed units (services) but retains tight coupling, typically through a shared database or synchronous chains, such that they cannot be deployed, scaled, or changed independently.
Denormalization: The deliberate introduction of redundant data (duplicating a value in multiple places) in order to avoid cross service JOINs. In microservices, this is a feature that buys independence, not a database design mistake.
Read replica: In this context, a service's local copy of data owned by a different service, maintained by consuming the owning service's events and used for local queries without cross service calls.
Eventual consistency: A consistency model in which, after a data change propagates through an event driven system, all consuming services will eventually reflect the current state, but there is a window during which some services may hold a stale copy.
Cross service JOIN: A query (in SQL or application code) that joins data from a table owned by one service with data from a table owned by a different service. Always a boundary violation in a proper microservices architecture.
Soft foreign key: Storing the identifier of an entity owned by another service (e.g., customer id as a UUID column) without a database level FK constraint enforcing referential integrity. This is acceptable. A hard FK constraint crossing a service boundary is not.
Synchronous communication: A communication pattern in which the caller sends a request and waits, blocking, for a response before continuing. Gives you fresh data; creates runtime coupling.
Asynchronous communication: A communication pattern in which the caller sends a message and does not wait for a response. The consumer processes the message independently. Decouples services at runtime; introduces eventual consistency.
Event: A fact that something happened in the owning service's domain, OrderPlaced, CustomerAddressUpdated. Published for anyone who cares; the publisher does not know or care who subscribes.
Schema per service: A transitional isolation level in which each service has its own named schema (namespace) within a shared database instance. Weaker than full database per service but enforces ownership conventions in code.
Service boundary: The explicit interface through which services communicate. Within a boundary, a service is free to change its internals. Across a boundary, changes must respect the interface contract.
Bounded context: A DDD concept, a part of the system in which a particular domain model applies and the terms of that model have consistent meaning. Service boundaries should align with bounded context boundaries.

Going deeper.

Read:
Part II of Sam Newman's Building Microservices (specifically the chapters on service decomposition and data management) gives a thorough treatment of data ownership patterns in production systems.
Martin Fowler's "DatabasePerService" article on martinfowler.com covers the spectrum of isolation options with concrete tradeoffs.
Vaughn Vernon's Implementing Domain Driven Design has an extended treatment of aggregates and bounded contexts that underpins the data ownership rule, specifically why the aggregate (the consistency boundary within a service) should map to the unit of ownership.

Practice:
Take an existing monolith you know (or a small side project). Draw a table of every entity and try to assign ownership. Where ownership is contested, write down why, that's your boundary ambiguity.
Find a place in an existing codebase where a service reads from another service's database or does a cross service JOIN. Trace the code path and write down what an event driven replica for that data need would look like: what event would be published, what fields the replica would store, and what the maximum tolerable staleness is.

Bridge to Rung 5:
This lesson established the rule: data stays private; cross boundary access goes through the interface. What it intentionally left open is the mechanics of that interface. When the Orders service needs customer data right now, freshness matters, it makes a synchronous call. When it needs to query at volume without coupling to the Customers service being available, it uses a replica fed by events. But what exactly does a synchronous call look like, and what does an event driven replica setup look like? What are the protocols (REST, gRPC), the message patterns (queues, streams), and the deeper tradeoffs between synchronous and asynchronous communication? That is Rung 5: Synchronous vs Asynchronous Communication. You now know why you sometimes need each; next you learn how to choose and implement them.


Part 9. Synchronous Vs Asynchronous Communication.

L05, Synchronous vs Asynchronous Communication.
The checkout that failed because loyalty points were down: a non critical dependency taking down a critical path is the clearest possible argument for choosing your communication style deliberately.

Tier: Intermediate Lesson handle: For three interactions: a sync vs async decision with justification (temporal coupling, consistency, failure tolerance), a command vs event label each, and REST vs gRPC chosen for the synchronous ones.

Intuition.

Imagine you need to get two things done at work: you need a colleague's approval to proceed with an order, and you want to let the marketing team know the order shipped.

For the approval, you walk over to your colleague's desk and wait. You cannot move forward without their answer. If they are at lunch, you sit there doing nothing. If they are in a three hour meeting, your whole afternoon is blocked. This is a phone call, both parties must be present and available at the same moment. The caller's availability is bounded by the callee's availability. This is synchronous communication.

For the shipping notification, you post a note on the shared notice board: "Order number 4821 shipped at 2:04 PM." You drop the note and walk away. You have no idea who reads it, or when, or whether the marketing team acts on it today or tomorrow. You do not wait. If the marketing team is at lunch, the note sits there and they read it later. You are free. This is leaving a voicemail, posting a notice board, drop the message and move on. This is asynchronous communication.

Now transplant this into software. Your checkout service needs the payment service to authorize the charge before it can continue. That is a phone call: synchronous, wait for answer, block if unavailable. The checkout service wants to notify the loyalty points service that a purchase happened so it can credit points later. That is a notice board: asynchronous, drop a message, move on.

The disaster that opens this lesson happened because someone wired the loyalty points notification as a phone call. The checkout service called the loyalty points service synchronously and waited. When the loyalty points service went down for a routine database migration at 11 PM, checkout went down with it. Revenue stopped. A non critical "nice to have" feature took out the core revenue path, not because of a bug, but because of a communication style choice.

This lesson is about making that choice deliberately, interaction by interaction, before you write a line of code.

What's actually happening.

Synchronous request/response and the problem of temporal coupling.

When Service A calls Service B synchronously, something subtle but consequential happens: A's availability is now bounded by B's availability. This is called temporal coupling, two services that should be independently deployable and independently operable are now joined at the hip in time.

The chain of implications is worth following all the way down.

First, latency multiplies. If A calls B which calls C which calls D, the total response time is at minimum the sum of all four hops plus processing time at each node. In practice it is worse, because network calls have variance (sometimes they are fast, sometimes slow), and you are adding that variance across every link. A checkout flow that chains through payment, inventory, fraud check, and loyalty points synchronously has a response time distribution that is the convolution of four independent latency distributions, the tail gets very long very fast.

Second, failure probability multiplies. If each service is 99.9% available (three nines, a respectably high target), a synchronous chain of five services has a combined availability of roughly 99.5%, because any one of them being unavailable makes the whole chain fail. The more services you chain synchronously, the harder it becomes to hit an overall availability target.

Third, deployment becomes choreographed. If B has a breaking change, A must be updated at the same time or it will fail at runtime. The promise of independent deployability starts to erode. You find yourself saying "we need to deploy B and A together", which is the distributed monolith smell from rung 4.

Fourth, slow is worse than down. A service that is completely down fails fast: the connection is refused, the caller gets an error quickly, and it can handle it. A service that is up but responding slowly is far more dangerous in a synchronous chain, because callers are blocked waiting, threads accumulate, connection pools fill, and upstream services start backing up. This is the beginning of a cascading failure, covered at rung 7, but the root cause is often a synchronous chain where nobody designed for slowness.

None of this means synchronous communication is wrong. It means it carries a cost that you should choose to pay only when the interaction genuinely needs it.

When synchronous is the right choice:
The caller cannot proceed without the answer. Payment authorization is the textbook case: you cannot tell the user "your order is placed" before you know whether the charge succeeded.
The interaction requires strong consistency. Creating a bank account requires that the account either exists or does not, you cannot eventually consistently create it.
The latency of async delivery would create a worse user experience than blocking. Fetching a user's profile to render a page is inherently synchronous: the page cannot render without the data.
The callee is extremely reliable and fast, making the temporal coupling cost low in practice.

Asynchronous messaging: decoupling availability at the cost of consistency.

Asynchronous messaging puts a durable intermediary between the sender and the receiver. The sender writes a message to a queue or event stream and returns immediately. The receiver picks up the message whenever it is ready. Neither party needs to be alive at the same moment.

The benefits are substantial. The sending service is no longer coupled to the receiving service's availability. If the receiving service is down, the message sits in the queue and is delivered when the service comes back up. The sender's availability is now decoupled from the receiver's. You can deploy, restart, or slow down the receiving service without impacting the sender.

Asynchronous messaging also absorbs spikes. If you get a burst of ten thousand orders in five minutes, and the downstream inventory service can only process two hundred per minute, the queue absorbs the burst, messages pile up, the inventory service works through them at its own pace, and nothing falls over. Without the queue, the inventory service either needs to be provisioned for peak load (expensive) or it falls over under the spike (bad).

But asynchronous messaging does not come free. The costs are real and worth enumerating.

Eventual consistency. When A sends a message to B and returns without waiting for B to process it, A's data and B's data are temporarily inconsistent. The checkout service marks the order as placed; the inventory service has not yet decremented the stock count; the loyalty service has not yet credited the points. For a window of time, milliseconds to seconds usually, longer if the receiving service is backed up, the system as a whole is in a state that does not reflect a single coherent truth. This is generally fine for non critical paths, but it means you cannot read data from two services and expect them to agree at any given instant.

Harder debugging. In a synchronous system, a request has a natural call stack. You can follow it. In an async system, a user action in the UI causes a message to be published, which causes three downstream services to each do work, which may cause each of them to publish their own messages, which fan out further. Following a failure requires distributed tracing (rung 9), you cannot just read a stack trace.

Ordering and duplicate concerns. Most message queues and event streams give you at least once delivery: they guarantee the message will arrive, but do not guarantee it will arrive exactly once. If the consumer fails after processing a message but before acknowledging it, the broker will redeliver. Your consumer must be designed to handle receiving the same message twice without doing double work, this is called idempotency, and it is non trivial to design. Separately, many queues give you no ordering guarantee across partitions, which means messages from the same producer may arrive out of order at the consumer.

Operational overhead. You now have a message broker in your infrastructure. It needs to be operated, monitored, scaled, and backed up. Dead letter queues need to be monitored for messages that could not be processed. Consumer lag needs to be tracked. This is real work.

Commands vs events: two very different things.

This is one of the most important distinctions in asynchronous systems, and it is routinely collapsed together in ways that cause real problems.

A command is a directed instruction: "do this." It has a specific intended recipient. It is imperative. ChargePayment, SendConfirmationEmail, DecrementInventory. A command has exactly one handler, the service responsible for that action. If you publish a command and two services pick it up and both try to charge the payment, you have a problem. Commands model intent: the sender wants something done.

An event is a statement of fact: "this happened." It has no specific intended recipient. It is declarative. PaymentCharged, OrderPlaced, UserRegistered. An event has zero to many reactors, any service that cares about the fact can subscribe to it. If the loyalty service subscribes to PaymentCharged and the fraud analytics service also subscribes to PaymentCharged, neither of them knows about the other. The payment service that published the event does not know who, if anyone, is listening. Events model history: the sender is recording what occurred.

This distinction has real architectural consequences.

Commands create coupling in the direction of the command. When the checkout service sends a SendConfirmationEmail command to the notification service, the checkout service has to know that the notification service exists. It has to know the command format. If the notification service is replaced or renamed, the checkout service must be updated. The checkout service now has a runtime dependency on the notification service even though the communication is async.

A command and an event carrying the same fact look different on the wire, and the difference is the point:

Events invert this. When the checkout service publishes an OrderPlaced event, it knows nothing about who will react. The notification service subscribes and sends the email. The analytics service subscribes and records the event. The inventory service subscribes and starts fulfillment. If the loyalty service is added six months later, it subscribes to OrderPlaced and starts crediting points, without changing a single line in the checkout service. The checkout service is the most important service in this flow and it is the least coupled of all of them.

This is the pub/sub decoupling that makes event driven architectures powerful. The publishing service is the source of truth for what happened. Consuming services are free to react in any way they choose, completely independently.

The critical pitfall: if you use an event topic but you assume exactly one consumer, you have blurred the line between a command and an event in a dangerous way. You are using the infrastructure of events but the semantics of commands. If you say "when OrderPlaced is published, the notification service will send the email" you have implicitly made the notification service a required subscriber. If it crashes and falls behind, nobody sends emails. If you add a second subscriber accidentally, emails might be sent twice. Design with the semantics first: is this a directed instruction or a broadcast fact?

Mapping to infrastructure:
Commands map to synchronous calls (the caller knows exactly who should handle it and needs the result) or to point to point queues (directed, one to one, the message goes to exactly one consumer).
Events map to pub/sub (one publisher, multiple independent subscribers, each getting their own copy of the message).

REST vs gRPC on the merits.

When you have decided that an interaction should be synchronous, you still need to choose the protocol. The two dominant choices for service to service calls are REST over HTTP and gRPC.

REST over HTTP is the default for most teams and carries significant advantages. It is universally supported. Every HTTP client, every load balancer, every proxy, every debugging tool understands it. You can curl a REST endpoint from your terminal. You can read a REST response in a browser. REST responses can be cached by intermediaries, a GET that returns a product catalog can be cached by your API gateway and your CDN, reducing load on the service. REST is discoverable: a well designed REST API tells you what resources exist and what you can do with them. For any interaction that crosses a trust boundary (exposing to external clients or other teams) or where human debuggability matters, REST's strengths are real and practical.

REST's weaknesses emerge at scale. There is no built in schema enforcement, JSON has no IDL, so callers and callees can drift out of sync silently, and you discover the mismatch at runtime. HTTP/1.1 is text based, which means larger payloads than binary formats. Request/response is the natural model; streaming is bolted on.

gRPC is built on HTTP/2 and uses Protocol Buffers (protobuf) as its IDL and serialization format. The schema is defined in a file, and both client and server code is generated from it, the client and server are guaranteed to agree on the contract at compile time. Binary serialization is faster and more compact than JSON. HTTP/2 multiplexes multiple requests over a single connection, reducing connection overhead. gRPC natively supports four communication modes: unary (request/response), server streaming, client streaming, and bidirectional streaming. For internal services communicating at high volume, a data pipeline, a real time analytics feed, a service calling another service hundreds of times per second, gRPC's efficiency advantages are meaningful.

gRPC's weaknesses are also real. It is significantly less human debuggable: binary protocol buffers are not readable without tooling. HTTP/2 is not supported by all load balancers and proxies out of the box; you may need to configure infrastructure. The schema is a harder coupling point, schema evolution requires care (additive changes are safe; removing or renaming fields breaks consumers). Browser support is limited without gRPC Web. For teams without strong schema discipline, the proto file can become a coordination bottleneck.

A practical heuristic: use REST by default. Reach for gRPC when you have tight typed internal contracts that you want to enforce at compile time, when you need streaming, or when per call efficiency genuinely matters at your scale. Do not choose gRPC because it sounds more sophisticated; choose it when a specific constraint it solves is actually present in your system.

The spectrum: from pure sync to fully event driven.

Communication style is not binary. There is a spectrum between pure synchronous and fully asynchronous, and many real world interactions fall somewhere in the middle.

Pure synchronous: the caller blocks until the callee responds. Used for interactions where the caller needs the answer to proceed. Payment authorization. Fetching user profile for page render.

Sync with async fire and forget: the caller makes a synchronous call for the critical part and fires an async message for the non critical parts. Checkout synchronously calls payment, and after payment succeeds, asynchronously publishes OrderPlaced for everything downstream. The caller does not wait for downstream reactions.

The critical leg is synchronous and blocking; the loyalty side effect is fired and forgotten, this is the fix for the opening scenario's outage.

Async with synchronous read back: the caller publishes a message and then polls or listens for a response. Used when the work is genuinely async (takes seconds or minutes) but the caller eventually needs the result. Background job processing, document export, video transcoding.

Fully event driven: the entire system is modeled as event flows. Services react to events and publish new events. There is no explicit orchestration, the system's behavior emerges from the subscriptions. This is powerful for decoupling but can make it extremely difficult to understand what will happen when an event is published.

Most production systems at intermediate scale are neither pure sync nor fully event driven. They are a thoughtful mix, interaction by interaction. The discipline is making the choice explicitly rather than defaulting to one style for everything.

The chained sync anti pattern.

A concrete code smell to watch for: you are implementing an operation that calls Service B, which calls Service C, which calls Service D, and none of those downstream calls are strictly needed to return a response to the user.

This is the chained sync anti pattern. It is extremely common because synchronous calls are easy to write: they look like function calls. Developers add them without thinking about the temporal coupling they are creating.

The fix is usually one of two things. First, async fan out: make the critical synchronous call to get the answer you need, and then publish a single event. Let the downstream services react asynchronously on their own time. The response to the user does not wait for any of them.

Second, boundary redraw: sometimes the chained calls signal that you have drawn service boundaries in the wrong place. If Service A must always call B and B must always call C in a synchronous chain to accomplish a unit of work, those three services might be expressing a single business capability that should be one service. The chain exists because you cut along technical lines instead of business capability lines (the lesson from rung 3). Merging them removes the chain and the operational tax.

The workflow (copy this).

For each interaction you are designing, work through these questions in order. The answers determine the communication style.

Step 1: Does the caller need the answer to proceed?

Ask yourself: if the callee is unavailable for the next five seconds, should the caller wait or should it do something else? If the caller literally cannot continue, cannot tell the user what to do next, cannot make the next decision, without the callee's response, then the interaction is synchronous by nature. If the caller can continue, enqueue the work, or just record the fact and move on, then async is likely appropriate.

Step 2: Can this interaction tolerate eventual consistency?

If the caller needs the callee's data to be immediately consistent, same transaction, same point in time view, then async messaging cannot be used without additional complexity. If a brief window of inconsistency is acceptable (the points will be credited within seconds, the email will be sent within a minute), async is safe.

Step 3: Is this a command or an event?

Command: the caller wants a specific service to do a specific thing, and the result of that action matters. Points to sync call or point to point queue.

Event: the caller is broadcasting that something happened, and zero to many other services may care. Points to pub/sub.

Step 4: If synchronous, REST or gRPC?
Is this crossing a trust boundary or used by external clients? REST.
Is this a tight internal contract at high volume where schema enforcement at compile time matters? Consider gRPC.
Is streaming required? gRPC.
Default? REST.

Step 5: Document the choice and the reasoning.

Write down which style you chose and why: which question in steps 1 4 drove the decision. This is not bureaucracy, it is the record that lets your future self or a new teammate understand why the system is built the way it is, and change it when the constraints change.

Produce the artifact.

For each interaction, fill out this template. Your lesson handle is completing it for three interactions.

Pitfalls.

Pitfall 1: The async everywhere cargo cult

The tell: the team has heard that async event driven architecture is the modern way to build microservices, and every service to service call is implemented as an async message, including things like "fetch the user's profile to render this page."

Fix: async is not inherently better than sync. Async introduces eventual consistency, harder debugging, and operational overhead. Use it where temporal decoupling and availability independence are genuinely valuable, non critical side effects, spike absorption, broadcast notifications. Use sync where the caller needs the answer. Match the tool to the constraint, not to the zeitgeist.

Pitfall 2: Using events as commands (the single consumer event trap)

The tell: an event is published to a topic, but the system only works correctly if exactly one specific service consumes it. The publishing service was designed with a specific consumer in mind, and operational runbooks describe "the consumer" as a single thing.

Fix: if you have a specific intended handler, use a command, either a synchronous call or a point to point queue with explicit routing. Events are for broadcast facts with zero to many reactors. Conflating the two means your system secretly depends on exactly once consumption semantics that your pub/sub infrastructure does not guarantee. If a second consumer accidentally subscribes, or if the intended consumer is slow and your at least once delivery causes a replay, the results are unpredictable.

Pitfall 3: Synchronous chains for non urgent work

The tell: tracing a request shows a synchronous chain of four or five service calls, and at least two or three of them are doing work that the user does not need completed to see the response, sending analytics events, crediting loyalty points, triggering audit logs.

Fix: identify which calls are on the critical path (needed for the response) and which are side effects. Convert side effects to async: publish an event after the critical synchronous work is done, and let side effect services react. This reduces end to end latency, eliminates temporal coupling for non critical dependencies, and makes the system more resilient.

Pitfall 4: Choosing REST vs gRPC by fashion rather than by constraint

The tell: the team chose gRPC for all internal service calls because "it is faster and more modern," even for services that call each other a handful of times per second, have simple request/response contracts, and are debugged by curling them from the terminal.

Fix: choose based on constraints, not aesthetics. gRPC's advantages, binary efficiency, compile time schema enforcement, streaming, matter at scale and in specific scenarios. Its disadvantages, binary debuggability, infrastructure configuration, proto schema evolution complexity, are real costs. REST's advantages, universality, tooling, caching, human readability, are underrated by engineers who have not yet had to debug a production incident at 2 AM.

Pitfall 5: Ignoring delivery and ordering guarantees until production

The tell: the system is designed as if every message will be delivered exactly once and in order. Consumers do not handle duplicate messages. Event handlers are not idempotent. Nobody has documented which queue or stream offers which delivery guarantee.

Fix: understand the delivery semantics of your message broker before you write consumer code. Most brokers offer at least once delivery. Design every consumer to be idempotent from day one, processing the same message twice should produce the same result as processing it once. If ordering matters, understand how your broker partitions and sequences messages and design your data model to handle out of order delivery (e.g., with timestamps or version numbers, not assumptions about sequence).

Pitfall 6: No record of why the communication style was chosen

The tell: a new engineer asks "why is this call async?" and nobody knows. The code just does it that way. When a new requirement comes in, nobody can tell whether the communication style is still appropriate.

Fix: document the decision, even briefly. A comment in the code, an ADR (architecture decision record), the interaction decision records this lesson's artifact produces. The reasoning matters more than the decision: if the constraint that drove the choice changes, the documentation tells you the decision should be revisited.

Terms used.
Temporal coupling, Two services are temporally coupled when the availability of one is bounded by the availability of the other. In a synchronous call, if B is down, A cannot complete its operation. Async messaging breaks temporal coupling.
Synchronous communication, A communication pattern where the caller sends a request and blocks, waiting for a response before continuing. Both parties must be available at the same time.
Asynchronous communication, A communication pattern where the caller sends a message and returns immediately, without waiting for the callee to process it. The parties do not need to be available at the same time.
Request/response, The synchronous pattern: one party sends a request, the other sends a response. The requester waits for the response.
Message queue, A durable intermediary that holds messages published by a sender until a consumer picks them up. Queues typically route each message to one consumer (point to point).
Event stream, A durable, ordered log of events. Consumers read events at their own pace, and multiple independent consumers can each read the full stream. Kafka is the canonical example.
Publish/subscribe (pub/sub), A messaging pattern where a publisher emits events to a topic, and zero to many independent subscribers each receive a copy. Publishers and subscribers do not know about each other.
Command, A directed message instructing a specific service to perform an action. Has exactly one intended handler. Models intent: "do this." Examples: ChargePayment, SendEmail.
Event, A broadcast statement of fact: "this happened." Has zero to many reactors. Models history. Examples: PaymentCharged, OrderPlaced. The publisher does not know who, if anyone, is listening.
REST (Representational State Transfer), An architectural style for HTTP APIs based on resources, standard HTTP verbs, and stateless interactions. Human readable, universally supported, cacheable.
gRPC, A high performance RPC framework using Protocol Buffers as its schema/serialization format and HTTP/2 as its transport. Offers compile time schema enforcement, binary efficiency, and native streaming.
Eventual consistency, A consistency model where, after a period of time without new updates, all replicas of a piece of data will converge to the same value. Data may be transiently inconsistent between services immediately after an async operation.
Idempotency, The property of an operation where applying it multiple times produces the same result as applying it once. Critical for consumers of at least once delivery systems.
At least once delivery, A delivery guarantee where the message broker ensures the message will be delivered, but may deliver it more than once (e.g., if the consumer crashes after processing but before acknowledging). The most common guarantee in real world brokers.
Cascading failure, A failure mode where one slow or failing service causes upstream services to back up, consuming their threads and connection pools, propagating the failure outward. Often triggered by synchronous chains.
Distributed monolith, A system deployed as multiple services but coupled so tightly (shared database, synchronous chains, coordinated deploys) that the operational independence of microservices is lost while all the operational complexity is retained.
Point to point queue, A queue where each message is delivered to exactly one consumer. Contrast with pub/sub, where each message is delivered to all subscribers.
Dead letter queue (DLQ), A queue where messages that could not be successfully processed (after retries) are deposited for manual inspection and remediation.

Going deeper.

Read:
The original paper on the eight fallacies of distributed computing (Arnon Rotem Gal Oz's write up is the most accessible), rung 2 in this guide grounds these, and synchronous chains violate fallacies 1 and 2 most directly.
"Enterprise Integration Patterns" (Hohpe & Woolf), the canonical reference for messaging patterns. The command/event distinction, point to point vs pub/sub, and idempotent receivers all have deep treatment here.
Martin Fowler's bliki posts on event driven architecture, particularly "What do you mean by 'Event Driven'"?, a precise taxonomy of event notification, event carried state transfer, event sourcing, and CQRS that prevents the terminology collapse that causes the single consumer event trap.

Practice:
Take a feature you have built or are familiar with. List every service to service call. For each, work through the four step decision workflow and classify it as sync or async, command or event. How many are sync calls for work that could tolerate async? How many could become event publications that the sending service does not need to know about?
Introduce a message broker into a side project (RabbitMQ and Redis Streams are easy to run locally). Implement one command as a point to point queue and one event as pub/sub. Observe the difference in consumer code structure.
Deliberately break your consumer: process a message, then crash before acknowledging. Observe that the broker redelivers. Now make your consumer idempotent so that processing the same message twice produces the same result.

Bridge to Rung 6:
This lesson assumed that Service A knows how to reach Service B, knows its hostname, its port, its URL. In a real distributed system running on dynamic infrastructure (containers, cloud instances, auto scaling groups), that assumption is almost never safe. Services come and go; their network addresses change. Rung 6 covers how services find each other: service discovery, service registries, and the API gateway that gives the outside world one stable address even as the interior topology shifts. Understanding how sync calls are made in dynamic infrastructure is the natural next question after understanding whether to make them sync at all.


Part 10. Discovery Gateways And The Edge.

L06, Discovery, Gateways, and the Edge.
The hardcoded IP that worked until 3am: The moment a container is rescheduled, that address is wrong, discovery and a stable gateway are how distributed systems stop breaking silently at the worst time.

Tier: Intermediate Lesson handle: An edge and discovery diagram for the sample system: the gateway with its cross cutting concerns listed, north south vs east west paths marked, the internal discovery mechanism described, and one thing deliberately kept out of the gateway.

Intuition.

Picture a large company that has moved offices three times in the last two years. Every time someone in another building tries to call a colleague, they look up the number in the company directory. That directory doesn't care which floor Sarah sits on today, it just knows her name and whatever current extension the IT team assigned her this morning. The directory is always fresh because when Sarah's desk moves, her extension is updated automatically. Nobody rewrites their personal notebook of phone numbers every time the floor plan changes.

The building's front desk is a different thing. It sits at the main entrance, checks visitor badges, knows how to route someone to the right department without knowing the internal layout in detail, and is the only address published to the outside world. Couriers bring packages there. External guests sign in there. The receptionist handles the formality of first contact, identity check, access check, direction, so that the employees inside don't each have to deal with every stranger who walks in. What the front desk emphatically does not do is write code for the accounting team or approve purchase orders. It is thin and operational, not strategic.

Service discovery is the company directory. The API gateway is the front desk.

Your services are like employees who change desks whenever a new server starts or a container is rescheduled. Hardcoding an IP address is like writing Sarah's old extension in permanent marker. It works until it doesn't, and in a production environment that's autoscaling or doing rolling deployments, "doesn't" can happen at 3am without warning.

What's actually happening.

The problem with hardcoded addresses.

When you write a microservice that calls another service, you need an address. In the earliest stage of a system that has maybe two services and one developer, you set an environment variable to and move on. That works. What breaks it is reality: the target service starts running on multiple instances for load, it gets moved to a different host by a scheduler, it crashes and restarts on a new IP, or it undergoes a rolling deployment that brings instances up and down in sequence.

This is not a hypothetical edge case. In any container orchestrated environment, the IP of a given container is an implementation detail of that specific run of that container. The next time it starts, even if nothing changed in the code, the IP is potentially different. Any service that hardcoded the old IP is now broken until someone manually updates a config value. At scale, "someone manually updates a config value" is a fire drill, not a workflow.

The fallacy at play here is one of the eight fallacies of distributed computing: the assumption that topology doesn't change. Topology changes constantly. Discovery is the mechanism that absorbs those changes automatically so that neither service developers nor operations teams have to track them by hand.

Service discovery: the mechanism.

Service discovery has two sides: registration and lookup.

Registration means that when a service instance starts, it announces itself, its name, its current address, and its health status, to a central registry or to a platform level naming system. When the instance shuts down cleanly, it deregisters. When it crashes, a health check timeout causes the registry to deregister it automatically.

Lookup means that when service A wants to call service B, it asks the registry "give me a healthy instance of service B" rather than reading a hardcoded address. The registry returns a current address. The connection proceeds.

In practice, registration and lookup are often provided by the deployment platform itself rather than a separate piece of infrastructure you operate. In a Kubernetes environment, for example, every service gets a stable DNS name tied to a logical service object, and the platform manages which pods are currently healthy and should receive traffic. You call and the platform resolves that to a healthy pod. You didn't hardcode anything, and when pods are rescheduled, the DNS entry stays stable.

In environments without that level of platform support, teams use purpose built service registries. Services register on startup and send periodic heartbeats; the registry tracks health; clients query the registry at call time.

Health information feeding discovery.

Discovery without health awareness is dangerous. A registry that includes unhealthy instances is actively harmful, your client will try to connect to an instance that can't handle requests, the call will fail or time out, and you'll get errors that look like a bug in your service but are actually a routing problem.

The health signal that feeds discovery is a health check, a lightweight endpoint on each service instance that the registry (or platform) polls regularly. If the health check stops responding, or responds with an error code, the registry stops routing new traffic to that instance. It is effectively removed from the pool while it recovers. This is the mechanism that makes rolling deployments safe: new instances are only admitted to the pool when they pass health checks, and old instances are drained before being removed.

This connects health checks to two distinct concepts: liveness (is the process alive at all?) and readiness (is this instance ready to serve traffic?). A service can be alive, the process is running, but not ready, perhaps it's still loading a large cache or waiting for a database connection to establish. Discovery should only route traffic to instances that are both alive and ready.

Registration, health polling, and lookup, the mechanics behind "call the service by its logical name."

A readiness response is small and specific, it says whether the instance is fit for traffic, not whether the process is merely running:

Client side vs server side load balancing.

Once the registry can return multiple healthy instances for a service, someone has to decide which one a given request goes to. That decision is load balancing, and it happens in one of two places.

Client side load balancing means the calling service itself holds the list of healthy instances (retrieved from the registry) and picks one using a load balancing algorithm, round robin being the simplest, with variations that account for latency or current load. The caller makes the choice and connects directly to the chosen instance.

The tradeoff: client side balancing is simpler in terms of infrastructure (no extra hop) and gives the client low latency control over its routing decisions. The cost is that every client needs to implement balancing logic, every client needs to talk to the registry, and the registry client library needs to be updated and maintained across multiple services in potentially multiple languages.

Server side load balancing means the caller connects to a single stable address, typically a load balancer or platform managed VIP, and that intermediary makes the routing decision. The caller doesn't know how many instances exist or which one it hit. The platform handles instance selection.

The tradeoff: simpler callers (they just make an HTTP call to a stable address), but an extra network hop, and the load balancer itself becomes infrastructure you have to operate and scale.

In modern containerized environments, server side load balancing is the dominant approach for service to service communication because the platform provides it for free via DNS and virtual IPs. Client side balancing is more common in environments where the team is managing their own infrastructure and wants precise control over routing.

Neither is inherently better. The choice follows your operational context.

The API gateway: one stable front door.

Discovery solves the problem of services finding each other inside the system. It does not solve a different problem: how should the outside world reach your system at all?

If you expose your internal services directly to the internet, several things go wrong. Every service needs to terminate TLS. Every service needs to authenticate incoming requests. Every service needs to rate limit callers to prevent abuse. Every service needs to handle CORS if it's being called from a browser. Every service needs to deal with the impedance mismatch between your internal API design (optimized for service to service communication) and what your external clients actually want. You end up with a large amount of duplicated cross cutting logic spread across every service, implemented slightly differently each time, with inconsistent behavior.

The API gateway is the solution. It is the single address that external clients connect to. It is the only surface your system exposes publicly. Everything behind it is, from the outside world's perspective, an implementation detail.

The gateway handles cross cutting concerns that apply to all incoming traffic:
TLS termination: inbound connections are HTTPS; the gateway terminates TLS at the edge and may communicate internally over unencrypted channels within the trust boundary (with the appropriate network security controls in place)
Authentication: the gateway verifies the identity of the caller, validating a token, calling an auth service, checking an API key, before routing the request downstream
Rate limiting: the gateway enforces limits on how many requests a given client can make in a time window, protecting backend services from overload
Request routing: the gateway maps an external path like to an internal service's address
Response aggregation (in some implementations): a single external call can fan out to multiple internal services and the results composed before returning to the caller, reducing round trips for the client

These are all operational and cross cutting. None of them are domain logic. The gateway doesn't know what an order is, doesn't calculate prices, doesn't apply business rules. It moves traffic and enforces policies.

North south vs east west traffic.

The distinction that makes the gateway's role clearer is the direction of traffic.

North south traffic is the traffic that crosses the perimeter of your system: external clients calling into the system, and the system responding. "North" is conventionally the outside world; "south" is your services. This traffic is untrusted by definition. You don't know who the caller is, you can't assume they have good intentions, and you have to apply the full weight of authentication, authorization, rate limiting, and input validation. This is where the API gateway lives.

East west traffic is service to service communication inside the system. Service A calling service B. This traffic stays inside the perimeter, on your internal network or within your cluster. The trust model is different. The services know each other. The traffic is generally considered trusted from a network standpoint (though defense in depth suggests you still verify service identity, which is what a service mesh handles).

Because the trust models are different, the infrastructure handling them is different. The gateway is heavy and security conscious because north south traffic needs it to be. East west traffic generally does not go through the API gateway, routing every internal call through the gateway would add latency, create a bottleneck, and couple services that should communicate directly.

This is a critical distinction that gets blurred in practice. If you route east west traffic through the API gateway, you've made the gateway a hub for internal communication, which means every service to service failure now routes through (and potentially involves) the gateway. You've also introduced unnecessary latency and a very large blast radius if the gateway has a problem. Keep the gateway at the edge where it belongs.

East west traffic is instead handled by the service mesh (Linkerd, Istio, and similar tools), which operates at a lower level, typically as a sidecar proxy alongside each service instance, and provides service to service reliability, observability, and mutual TLS without requiring services to implement those concerns themselves. The mesh is a more advanced topic, but the key mental model is: gateway handles the boundary, mesh handles the interior.

The gateway must stay thin.

The most dangerous thing you can do with a gateway is put business logic in it. It starts small: a field that one client needs transformed, a response that needs a minor filter, a routing rule that depends on a business concept. The next week, another transformation goes in. A month later, the gateway has accumulated enough conditional logic that deploying a new external API feature requires changing the gateway.

You have now built a monolith at the worst possible place: the single entry point to your entire system. Every deployment is a risk. Every change to a business rule touches the thing that handles all external traffic.

The rule is simple: if the logic is in terms of business concepts, orders, customers, products, rules, it belongs in a service. If the logic is purely operational, routing, authentication policy, rate limits, protocol translation, it belongs in the gateway. When you feel the pull to add business logic to the gateway, the right answer is almost always to push that logic into the appropriate service and have the gateway route to it.

A corollary: when different external clients (a mobile app, a web frontend, a third party API consumer) need meaningfully different views of the same underlying data, the right pattern is often a Backend for Frontend (BFF), a thin service that composes responses for a specific client type, rather than piling client specific logic into the gateway. The gateway routes to the BFF; the BFF knows what the mobile app needs and calls the relevant internal services.

The gateway as a single point of failure.

The flip side of having one stable front door is that if the door is locked, nothing gets in. An API gateway that goes down takes your entire externally visible system down with it, regardless of whether all your services are healthy and running.

The mitigation is obvious but must be stated: the gateway must be highly available. In practice this means running multiple instances of the gateway, with a load balancer in front of them, across multiple availability zones. The gateway must be stateless (or minimize state) so that any instance can handle any request. Its configuration must be deployable without downtime.

This is not a reason to avoid a gateway, it's a reason to treat the gateway as critical infrastructure and invest in its reliability from the start. The same argument applies to any system boundary: the front door of your house needs a good lock and a spare key, not just one lock.

The spectrum: no gateway to mesh.

It helps to think of this as a spectrum rather than a binary choice.

At one end: direct exposure. Each service is accessible from the internet on its own port. Clients know which service to call. There is no shared perimeter. This is only appropriate for very early internal tooling or development environments, it provides no security boundary and no unified surface.

The next step: reverse proxy. A single nginx or similar process sits in front and handles TLS termination and basic routing by hostname or path. No application layer concerns like authentication. Suitable for simple systems where services handle their own auth.

Beyond that: full API gateway. A purpose built gateway handles TLS, auth, rate limiting, routing, and potentially response aggregation. This is the standard choice for systems with real external traffic.

For complex frontend needs: BFF per client. Each major client type (mobile, web, third party) gets its own thin service that orchestrates calls to internal services and composes a response. The gateway routes to the correct BFF.

And for east west traffic at scale: service mesh. The mesh handles mutual TLS between services, retry policies, circuit breaking, and observability at the network level, without requiring services to implement these concerns. This is additional infrastructure with its own operational cost, worth it when east west reliability and observability have become genuine operational pain points.

Most systems don't need the full mesh. Most systems with real external traffic do need at least a gateway with auth and rate limiting.

The workflow (copy this).

When designing the edge and discovery layer for a service system, follow these steps:
List every external client type. Mobile app, web frontend, third party partners, internal tooling. For each, note what they need: which operations, what data shape, what auth mechanism.
Identify cross cutting concerns. Walk through: TLS termination, authentication, authorization, rate limiting, CORS, request logging, request ID injection. For each: should this happen at the gateway once, or does each service need to do it? Everything that applies uniformly to all external traffic is a gateway concern.
Identify north south paths. Draw the paths from each external client type to the internal services they ultimately need. These paths cross the gateway.
Identify east west paths. Draw the paths between internal services. These paths do not go through the gateway. Mark them separately.
Choose a discovery mechanism. If you're in a container orchestration platform, identify what it provides: DNS based service names, virtual IPs, health check integration. If you're operating your own infrastructure, specify how services register and look up each other. Document the health check contract: what endpoint, what it checks, what constitutes a healthy response.
Decide on one thing deliberately excluded from the gateway. This is the discipline check. Find something that might feel tempting to put there, a response transformation, a business rule, a routing condition that depends on domain concepts, and explicitly note that it belongs in a service, with a reason.
Draw the diagram. One box for the external world. One box for the gateway with its cross cutting concerns listed inside. Arrows from the gateway to internal services (north south). Arrows between internal services (east west). The discovery mechanism labeled on east west paths. The one excluded thing noted with where it actually lives.
Check for gateway thickness. If the gateway configuration has conditionals that reference business concepts (customer tier, order state, product type), move that logic into a service.
Check for SPOF risk. Is the gateway deployed as multiple instances? Is there a load balancer in front of it? Can it be deployed without downtime?

Produce the artifact.

This is the edge and discovery diagram for a sample e commerce system with three services: Order Service, Inventory Service, and Notification Service.

Reading this diagram:
The gateway box lists every cross cutting concern it owns. If something isn't in that list, it lives in a service.
North south arrows cross the gateway. East west arrows bypass it entirely.
The "deliberately NOT here" note is the discipline check: discount logic is a business rule and belongs inside the Order Service, even if it was tempting to add a routing condition to the gateway.
The discovery mechanism is named: platform DNS with readiness probes. Any engineer reading this knows how services find each other.

Pitfalls.

Pitfall 1: The fat gateway
The tell: the gateway configuration has if statements that reference concepts like "premium customer", "trial account", or "product category". Engineers start routing to different backends based on business rules, or the gateway is transforming response payloads to reshape domain objects for clients.
Fix: every piece of logic that refers to a domain concept belongs in a service. The gateway's routing rules should be structural, path prefix, hostname, method, not semantic. Move business logic to a BFF or to the relevant domain service, and keep the gateway purely operational.

Pitfall 2: Gateway as single point of failure
The tell: one gateway instance, no load balancer, a deployment that takes the gateway down for thirty seconds during updates. Everything fails whenever the gateway is touched.
Fix: treat the gateway as critical infrastructure from day one. Run multiple stateless instances, put a load balancer in front, deploy with rolling updates or blue green. The gateway needs at least the same availability guarantees as the most critical service behind it.

Pitfall 3: Each service re implementing auth
The tell: every service has its own token validation code, its own user lookup, its own permission check. When the auth scheme changes, ten services need updates. Auth bugs appear in unexpected places because implementations diverge.
Fix: authentication belongs at the gateway. The gateway validates the token, extracts the caller's identity, and passes it downstream as a trusted header (after verifying the token's signature, don't trust caller supplied identity claims). Services trust that if a request reached them through the gateway, the identity header is authentic. They may still do fine grained authorization ("does this user have permission to do this specific thing?") but the authentication step, verifying the caller is who they claim to be, happens once at the edge.

Pitfall 4: Exposing internal services directly
The tell: there's a gateway, but some services also have ports open to the internet for "convenience" during development, and those ports were never closed. Or: partner integrations were given direct URLs to internal services to avoid gateway configuration.
Fix: the gateway is the only public address. Internal services should not be reachable from outside the trust boundary. This is not only a routing concern, it's a security boundary. Remove direct exposure and route everything through the gateway, even if it requires gateway configuration work.

Pitfall 5: Routing east west traffic through the gateway
The tell: service A calls service B by going out to the gateway's external address and back in. The gateway logs show internal service names as callers. Latency for internal calls is higher than expected and depends on gateway health.
Fix: east west traffic should use the discovery mechanism directly, platform DNS or a service registry, and bypass the gateway entirely. The gateway is for the perimeter, not the interior. Internal calls should be direct service to service, using logical service names that resolve via discovery.

Pitfall 6: Service mesh sprawl with no clear payoff
The tell: a team adds a service mesh because it sounds like the right architecture, but east west reliability isn't a genuine operational pain point. The mesh adds operational complexity, a new failure mode (the sidecar proxy), and a steep learning curve, but the actual benefit, automatic retries, mutual TLS, traffic splitting, isn't being used or isn't needed.
Fix: add the mesh when east west observability or reliability has become a real operational problem, not as infrastructure for its own sake. Most systems can go a long way with application level resilience patterns and good service discovery without a mesh. Choose infrastructure when the pain is real, not when the diagram looks sophisticated.

Terms used.
Service discovery: the mechanism by which a service locates a healthy instance of another service at runtime, without relying on a hardcoded address.
Service registry: the central store that holds the current set of healthy service instances, updated as instances start and stop.
Client side load balancing: the calling service retrieves a list of healthy instances from the registry and selects one itself, using a load balancing algorithm.
Server side load balancing: the calling service connects to a stable address (a load balancer or platform VIP) and the intermediary selects the backend instance.
API gateway: a single entry point for all external traffic into a system, responsible for TLS termination, authentication, rate limiting, routing, and other cross cutting concerns.
Backend for Frontend (BFF): a thin service dedicated to a specific external client type (mobile, web, partner), composing responses from internal services to match what that client needs, sitting between the gateway and the domain services.
North south traffic: traffic that crosses the system's external perimeter, from external clients into the system and back out. Untrusted; handled by the gateway.
East west traffic: traffic between services inside the system's perimeter. Generally trusted from a network standpoint; should bypass the gateway and use discovery directly.
Service mesh: infrastructure (typically sidecar proxies alongside each service instance) that handles east west reliability, mutual TLS, observability, and traffic management at the network level, without requiring services to implement these concerns.
Cross cutting concern: a behavior that applies uniformly across multiple services and is best handled in one place rather than duplicated in each service, TLS termination, authentication, and rate limiting are examples.
TLS termination: the process of decrypting inbound HTTPS traffic at the gateway so that internal services can communicate over unencrypted channels within the trust boundary.
Rate limiting: enforcing a maximum number of requests a caller can make within a time window, protecting backend services from overload and abuse.
Single point of failure (SPOF): a component whose failure causes the entire system to fail. The gateway must be made highly available to avoid being a SPOF.
Health check: a lightweight endpoint on a service instance that reports whether the instance is healthy and ready to serve traffic, used by discovery and load balancing to route only to healthy instances.
Liveness probe: a health check that answers "is this process alive?", used to decide whether to restart the instance.
Readiness probe: a health check that answers "is this instance ready to serve traffic?", used to gate traffic admission in rolling deployments.
Eight fallacies of distributed computing: a classic list of false assumptions engineers make about distributed systems, including that the network is reliable and that topology doesn't change. Discovery directly addresses the topology fallacy.
Correlation ID: a unique identifier injected at the gateway on every incoming request and propagated through all downstream service calls, allowing the full path of a request to be traced across services in logs.

Going deeper.

Read:
The "strangler fig" literature discusses gateways in the context of migration: you can route some paths to a legacy system and others to new services, which makes the gateway central to incremental extraction. That's rung 10.
The original "Release It!" by Michael Nygard covers stability patterns, circuit breakers, timeouts, bulkheads, in the context of the same distributed systems mindset this lesson covers.

Practice:
Take your edge and discovery diagram and mark every east west call. For each one, write down what happens if the target service is healthy but responding slowly, not down, just slow. Does your caller wait indefinitely? Does it have a timeout? What does the caller do when the timeout fires?
This is the specific question that drives rung 7.

Bridge to rung 7:
This lesson assumed the services behind the gateway are responsive. Rung 7 removes that assumption. When service B is up and passing health checks but taking ten seconds to respond instead of one hundred milliseconds, discovery still routes traffic to it, the gateway still forwards the request, and now service A is blocked waiting for a response. That blocking propagates: A holds a connection, A's thread pool fills up, other callers of A start timing out too. A single slow dependency cascades into a system wide slowdown. The patterns that prevent this, timeouts, retries with backoff and jitter, circuit breakers, bulkheads, are the subject of rung 7: resilience against partial failure.


Part 11. Resilience Against Partial Failure.

L07, Resilience Against Partial Failure.
The slow dependency is more dangerous than the dead one: a downstream service that stops responding within milliseconds lets callers fail fast and move on, but one that hangs for thirty seconds quietly drains every thread in your pool until the whole service goes dark.

Tier: Advanced Lesson handle: A resilience spec for one synchronous call path: timeout with rationale, retry policy (count / backoff / jitter / idempotency note), circuit breaker thresholds, bulkhead choice, fallback behavior, and how it handles "slow, not down."

Intuition.

Imagine a large ocean liner, the kind built in the early twentieth century before naval architects learned their lessons. The hull is one continuous hollow space. A single breach anywhere along the waterline floods the entire hull; the ship goes down in minutes. Now imagine the redesigned ship: the hull is divided into watertight compartments. Water gets in, yes, but it fills only the compartment it entered. The doors seal. The rest of the ship stays buoyant. The vessel limps into port rather than sinking in open ocean.

That is a bulkhead. Naval engineers named the internal walls after the concept, and distributed systems engineers borrowed the word whole.

Now picture the electrical panel in the basement of an older house. You plug in too many appliances on the same circuit. The wire starts to overheat. Without a breaker, the wire would eventually start a fire, a slow, catastrophic failure that consumes the whole house because the current kept flowing. The circuit breaker trips. The circuit goes dark, yes, but the house stands. You replace the fuse, find the overloaded circuit, redistribute the load. The breaker did not fix the problem; it contained it and gave you time to fix it safely.

That is a circuit breaker in software: not a solution to a downstream outage, but a fast, deliberate decision to stop sending requests into a failing dependency so that the failure does not cascade upward and take out everything that depends on you.

Both analogies share the same core idea: a system designed for partial failure accepts that some parts will be compromised at any moment, and builds walls so that the compromised part cannot flood the healthy parts. The alternative, a seamless, open interior, is elegant in good weather and lethal in a storm.

What's actually happening.

Partial failure as the defining reality of microservices.

When you split a system across process boundaries, you lose something that monolithic code takes for granted: the guarantee that a function call either returns or throws. In a monolith, if hangs, it hangs inside your own process. You notice immediately; the whole process is stuck. In a distributed system, hangs inside some other service on some other machine on the other side of a load balancer. Your service keeps receiving new requests. It dutifully makes new calls to the user service. Each call consumes a thread (or a connection, or a goroutine, or whatever your runtime uses to model concurrent work). The user service is still running, its health check is green, but it is just very, very slow. One by one your thread pool fills up. New requests queue. Eventually no thread is free to do anything, including serve requests that have nothing to do with the user service. Your service fails completely because of someone else's slowness.

This is the partial failure problem in its most treacherous form. The dependency is not down. It is slow. Naive health checks, "can I open a TCP connection?", report it as healthy. Your monitoring shows no errors, only latency creeping up. By the time you notice, every downstream caller of your service is experiencing the same drain.

The engineering response is a toolkit of four interlocking patterns: timeouts, retries, circuit breakers, and bulkheads. They are not alternatives; they are layers of a single defense. You need all of them, tuned to work together.

Timeouts: the mandatory first line.

A timeout is a decision you make in advance: "I am willing to wait at most N milliseconds for this dependency. After that, I give up and handle the failure myself." Without a timeout, you are implicitly saying "I am willing to wait forever," which in a thread per request model means you are willing to hand that thread to the dependency permanently.

Every network call must have a timeout. This is not a suggestion; it is an architectural constraint the same way "every service owns its own data" is an architectural constraint. There is no correct timeout that applies universally. You derive it from the dependency's normal latency distribution: look at the 99th or 99.9th percentile of response time in healthy conditions, add a reasonable buffer, and use that. If a dependency normally responds in 50 milliseconds but occasionally takes 200 milliseconds, a 500 millisecond timeout is defensible. A 30 second timeout is not, unless you have a very specific contractual reason to wait that long.

Two common mistakes: setting timeouts too large (they become useless because threads drain before the timeout fires), and setting a single "connect timeout" without also setting a "read timeout." A connection can be established quickly and then the server can hang before writing the first byte of its response. Both need a bound.

Be aware that most HTTP client libraries default to no timeout, or to a very long one. The default is the wrong default. Override it explicitly in every configuration.

Retries: recovering transient blips without causing storms.

Networks are not reliable. A packet gets lost; a server restarts behind a load balancer; a connection pool briefly exhausts and then frees up. These are transient faults, they will resolve themselves in milliseconds or seconds. A caller that gives up immediately on the first transient error loses availability for no reason. Retries recover this availability.

But retries have a dark side. Done naively, they amplify load on a struggling dependency at exactly the worst time. Imagine five upstream services each retrying three times with no delay when the payment service slows down. The payment service is now receiving fifteen times its normal traffic from that cohort alone, plus it is receiving retries from every other upstream caller. You have turned a slowdown into a cascade failure triggered by the callers trying to help.

The solution is exponential backoff with jitter. After the first failure, wait a base interval before retrying, say, 100 milliseconds. After a second failure, double it, 200 milliseconds. After a third, double again, 400 milliseconds. The doubling caps at some maximum (often a few seconds). This spreading out in time means retries do not all arrive simultaneously.

Jitter is equally important: instead of every caller waiting exactly 100 milliseconds, each waits for a random amount in the range 0 to 100 milliseconds (or some fraction thereof). Without jitter, all callers that got an error at the same moment will retry at the same moment, creating a synchronized thundering herd that overwhelms the recovering dependency in a fresh wave. Jitter desynchronizes them. The load arrives spread over time, giving the dependency room to recover.

Idempotency is not optional when you retry. If you retry a non idempotent operation, you may execute it twice: once in the original call (which actually succeeded but whose response was lost in the network), and once in the retry. A payment that was charged twice. An email sent twice. A row inserted twice with a different primary key. Retries are only safe on operations where repeating them produces the same outcome. For read operations, this is free. For writes, you must design idempotency in: use an idempotency key (a unique client generated ID passed with the request), and let the server detect and discard duplicate calls. If you cannot make an operation idempotent, you must not retry it automatically, or you must be explicit about the risk and accept it.

The retry budget also needs to be finite and small. Three retries is usually enough to handle transient network blips. More than five suggests you are trying to paper over a structural problem rather than retry a transient one.

Circuit breakers: protecting the circuit from sustained failure.

A circuit breaker wraps calls to a dependency and watches the recent history of those calls. It operates in three states.

Closed is the normal, passing through state. Requests go out, responses come back, the breaker counts successes and failures in a rolling window. When the failure rate (or the absolute count of consecutive failures, depending on the implementation) crosses a configured threshold, the breaker trips to open.

Open means the breaker is no longer forwarding requests. It is failing fast, immediately returning an error (or a fallback) to every caller, without attempting a network call at all. This is counterintuitive: the breaker is making things fail faster, on purpose. The reason is that the dependency is evidently not handling requests; continuing to send load only makes its recovery slower. Failing fast also means threads are not held. The caller gets an error in microseconds instead of waiting for a timeout, so the thread is free to serve other requests. Open state also gives the downstream dependency a quieter period in which it might recover.

Half open is a recovery probe state. After the breaker has been open for a configured reset interval (say, 30 seconds), it allows a small number of requests through as a test. If those requests succeed, the breaker closes, normal operation resumes. If they fail, the breaker re opens and resets the interval. This is the mechanism that lets the system heal automatically when the dependency recovers, without requiring a human to manually reset anything.

The probe in half open is what lets the system heal without a human touching a reset button.

A retry policy and a circuit breaker are usually configured as two composed layers around the same call, not hand rolled:

Calibrating the thresholds requires thought. If you trip on three consecutive failures, you will trip constantly on any system with even small error spikes, causing false positives that cascade into unnecessary failures across your service. If you require a 50% failure rate sustained over 100 requests, a low traffic path may never accumulate enough requests to trip even when the dependency is clearly struggling. Real implementations commonly use a hybrid: minimum request volume (do not trip if you have only seen five requests) combined with a failure percentage over a rolling time window.

Note that a circuit breaker does not eliminate the need for timeouts. In open state the breaker fails immediately without a network call, which is fast. But to know that a request failed (and thus update the failure counter), you need it to fail, and a hanging request only fails when its timeout fires. The timeout is what converts "infinitely slow" into "failure," which is what the breaker measures.

Bulkheads: containing the blast radius.

Even with timeouts, a slow dependency consumes threads for the duration of the timeout. If your service has a single shared thread pool of 100 threads, and your user service calls have a 500 millisecond timeout, an outage in the user service means every request that touches user service work will hold a thread for 500 milliseconds. At high enough traffic, that can still drain the pool.

The bulkhead pattern says: do not let one dependency drain the shared pool. Give each dependency its own bounded pool. The user service caller gets, say, twenty threads. The payment service caller gets twenty threads. The inventory service caller gets twenty threads. You still have forty threads for other work.

Now when the user service goes slow, it can drain at most twenty threads. Payment and inventory remain fully functional. Requests that only need payment or inventory keep getting served at normal latency. The ship is flooding in one compartment; the others are sealed.

Bulkheads can be expressed in terms of thread pools (most common in blocking, thread per request runtimes) or in terms of connection pool limits (for database connections or HTTP connection pools). In reactive/non blocking runtimes, where a small number of threads handles all I/O concurrently, the bulkhead may instead be a concurrency limit: no more than N in flight requests to this dependency at once.

The cost of bulkheads is resource overhead and configuration complexity. You are over provisioning total threads to get isolation. This is a deliberate tradeoff: you spend some capacity headroom to buy blast radius containment.

Graceful degradation and fallbacks.

Not every dependency is equally critical. Some are in the direct path of core functionality: if the payment service is down, you cannot complete a purchase, full stop. Others are in supporting paths: if the recommendation service is down, you can still show the user their cart. If the review count service is down, you can show the product listing without a review count. If the personalization service is down, you can show a default sort order.

For non critical dependencies, failing hard, propagating an error to the user, is worse than degrading gracefully. The fallback can be a cached value from the last successful call, a static default, a simplified version of the response, or simply an omission ("recommendations not available right now"). The user experience degrades, but it does not break.

Designing fallbacks requires explicit classification of dependencies: for each one, ask "what is the correct behavior when this is unavailable?" If the answer is "we can still serve a meaningful response," you have a non critical dependency. Define the fallback. If the answer is "we literally cannot do our job," you have a critical dependency. Your resilience goal there is fast failure with a clear error, not silent degradation.

There is a trap here: fallbacks can mask correctness problems. If you always fall back to a stale cache and the cache is days old, users may see information that is confidently wrong. A fallback is not free correctness; it is a deliberate choice to accept some staleness or incompleteness in exchange for continued operation. Name that tradeoff explicitly in your design. Set a cache TTL that makes the staleness window visible and acceptable.

How the patterns interact, and how they conflict.

These four patterns are not independent dials you tune separately. They compose, and they can compose badly.

The most dangerous interaction is between circuit breakers and retries. If a breaker is too slow to open (high threshold), retries have already amplified the load on the struggling dependency before the breaker kicks in. If a breaker opens and then your retry logic retries across different instances (each with their own breaker), the retry that is supposed to find a healthy instance may instead be triggering a cascade of circuit breaker trips across a fleet.

A useful discipline: retries should only be attempted while the circuit is closed. If the breaker is open, do not retry; fail immediately. This prevents retry storms from racing against the breaker's recovery logic.

The interaction between timeouts and bulkheads matters too. If your timeout is five seconds and your bulkhead is ten threads, you can accumulate ten threads each waiting five seconds, fifty thread seconds of latency exposure. If you have 100 requests per second, you can accumulate debt faster than threads drain. A tighter timeout makes the bulkhead more effective.

The rule of thumb: tune these patterns together, not independently. A reasonable starting point is: timeout at roughly 2, 3x the 99th percentile latency; retry two or three times with exponential backoff and jitter, only on idempotent operations; circuit breaker trips at something like 50% failure rate over a minimum of 20 requests in a 10 second window; bulkhead sized to the expected concurrency at the timeout boundary plus a small buffer.

The spectrum from no resilience to adaptive load shedding.

This is not a binary. Teams do not go from nothing to full toolkit overnight.

No resilience: every call uses the framework default (often no timeout, no retry). The first sustained downstream degradation brings down the caller.

Timeouts only: better. You cannot hold threads indefinitely. But every timeout is a failure handed back to the user. The user experience degrades fully rather than partially.

Timeouts plus retries: you recover transient blips automatically. Risk: non idempotent retries and retry storms if not careful.

Full toolkit (timeouts + retries + circuit breaker + bulkhead + graceful degradation): this is the target for any service operating at meaningful scale. Failures are contained, fast, and often invisible to users for non critical paths.

Adaptive / load shedding: beyond the basic toolkit. A service monitors its own queue depth and latency; when it detects it is overloaded, it actively sheds lower priority requests rather than queue them indefinitely. The server proactively pushes backpressure upstream. This is the domain of expert level resilience engineering and is not necessary for most services until traffic is very high.

The workflow (copy this).

Use this procedure each time you are adding a synchronous call to an external dependency in your service.
Name the call and its dependency. Write it down: "This is on the Inventory Service, called during checkout flow."
Classify the dependency: critical or non critical? Ask: "If this call fails entirely, can we still serve a meaningful, correct response to the user?" If yes, it is non critical; you will define a fallback in step 7. If no, it is critical; failure is failure, but you still owe fast failure.
Measure or estimate normal latency. Look at metrics (or, for a new integration, the dependency's SLA documentation). What does the 50th percentile look like? The 99th? The 99.9th? You need this to set your timeout.
Set the timeout. Choose a value that is high enough to cover the 99th percentile under normal load with a reasonable buffer, but low enough to contain thread exposure. Write down the rationale: "P99 is 120 ms; we set 400 ms to cover load spikes with a 3x buffer."
Decide on retries. Is this call idempotent, or can you make it idempotent with an idempotency key? If yes, configure retries: pick a count (two or three), a base backoff interval, a maximum backoff, and enable jitter. If no, mark it no retry and document why.
Configure the circuit breaker. Set a minimum request volume below which the breaker will not trip (to avoid false positives on low traffic paths), a failure rate threshold, and a reset interval. Write down these numbers and their rationale.
Allocate or configure a bulkhead. Decide whether this dependency shares a thread/connection pool with others or gets its own. For any dependency that could meaningfully disrupt your service if slow, isolate it. Size the pool by expected max concurrency at your timeout boundary.
Define the fallback. For non critical dependencies: what do you return when the circuit is open or the call fails? Cached last known value? A static default? A null/empty that the UI handles gracefully? For critical dependencies: what error do you surface, and how quickly?
Write down the "slow, not down" scenario explicitly. Describe in one paragraph what happens if the dependency starts responding in twice its normal time. Walk through each layer: the timeout fires at step 4's threshold; retries (if any) apply backoff; the circuit breaker monitors the failure rate; the bulkhead limits thread exposure. Confirm the behavior is acceptable.
Capture everything in the resilience spec artifact below. This becomes part of the service's architecture documentation.

Produce the artifact.

Copy this template and fill in one block per synchronous external call your service makes.

Pitfalls.

Pitfall 1: No timeout (or timeout too large), "The Polite Wait"
The tell: you see threads accumulating in dashboards, service latency climbing slowly, and eventually the service stops responding, but the downstream dependency's health check shows green. Grep your HTTP client configuration: if you see no explicit timeout, or a timeout measured in tens of seconds, this is the problem.
Fix: add an explicit read timeout to every HTTP (and database, and queue) client. Size it at roughly 2, 3x your dependency's P99 latency in healthy conditions. Default framework timeouts are almost universally wrong; override them.

Pitfall 2: Retrying non idempotent writes, "The Double Charge"
The tell: you see duplicate records in a database, duplicate events in an event stream, or customers reporting that an action happened twice. Often discovered only when something financially significant is doubled.
Fix: before enabling automatic retries on any call, verify the operation is idempotent. For writes that are not inherently idempotent (POST /orders, POST /payments), implement server side idempotency via an idempotency key. The server stores the key and result; a duplicate request returns the stored result. Only then enable retries.

Pitfall 3: Retry storms, "Helpful Until It Isn't"
The tell: a dependency degrades, triggering retries from multiple callers simultaneously. Instead of recovering, the dependency falls further behind; latency climbs across all upstream services. Metrics show request rate to the dependency spiking 3, 5x at the moment of degradation.
Fix: always combine retries with exponential backoff and jitter. Cap the retry count at two or three. Consider a retry budget at the service level (a global counter that limits retries when the system is already stressed). Ensure the circuit breaker trips before retry amplification becomes catastrophic, the breaker and retry policy must be tuned as a unit.

Pitfall 4: Circuit breaker thresholds copied blindly, "The Miscalibrated Breaker"
The tell: either the breaker trips constantly on normal traffic (too sensitive, high false positive rate, causing degradation even when the dependency is healthy) or it never trips during obvious outages (too loose, not protecting anything).
Fix: thresholds are derived from the specific call's traffic volume and normal error rate, not from a copied example. Set a minimum request volume so the breaker doesn't trip on a single error at 3 AM on a low traffic path. Set the failure percentage above your normal baseline error rate with meaningful headroom. Test the breaker deliberately: take a dependency down in a non production environment and verify the breaker trips, then verify it recovers on half open probe.

Pitfall 5: No bulkhead, one slow dependency takes all threads
The tell: a single downstream service goes slow, and your monitoring shows your entire service's thread pool saturated. Calls that have nothing to do with the slow dependency start timing out too. Requests that should succeed are failing.
Fix: isolate thread/connection pools per dependency. This is configuration level work in most frameworks (Hystrix, Resilience4j, Polly, etc.). Even a coarse split, one pool for "external third party APIs" and one pool for "internal services", is dramatically better than a single shared pool.

Pitfall 6: Treating fallbacks as free correctness, "The Stale Cache Trap"
The tell: a non critical dependency has been down for six hours. Your service is serving users happily. But the data served is six hours stale, and nobody knows because there are no alerts and no UI signal. Users are making decisions on old data.
Fix: fallbacks are a deliberate tradeoff, not a silent fix. Name the tradeoff: "we serve data that may be up to X minutes old." Set a cache TTL that makes the staleness window visible and acceptable to the business. Alert when the fallback is actively in use (circuit open, serving stale data) for longer than the agreed upon window. Surface it in the UI if the staleness is meaningful to users.

Terms used.
Partial failure: a condition where some services or dependencies in a distributed system are unavailable or degraded while others are healthy. The norm in distributed systems, not the exception.
Timeout: a configured maximum duration a caller will wait for a response before giving up and treating the call as failed. Prevents indefinite thread/resource hold.
Retry: re attempting a failed call, usually with a delay, to recover from transient faults. Only safe on idempotent operations.
Exponential backoff: a retry delay strategy where the wait time between retries doubles after each failure (e.g., 100 ms, 200 ms, 400 ms), reducing load on a struggling dependency.
Jitter: random variation added to backoff delays so that multiple callers experiencing simultaneous failures do not retry in synchronized waves. Prevents the thundering herd.
Idempotency: the property of an operation where performing it multiple times has the same effect as performing it once. A prerequisite for safe automatic retries.
Idempotency key: a client generated unique identifier attached to a request. The server uses it to detect and discard duplicate requests, enabling safe retries of non naturally idempotent operations.
Circuit breaker: a pattern that wraps calls to a dependency, monitors the failure rate, and trips to "open" (fail fast) state when failure exceeds a threshold, protecting both the caller and the dependency during outages.
Closed state (circuit breaker): normal operating state; requests pass through; failures are counted.
Open state (circuit breaker): failure mode; requests fail immediately without a network call; dependency gets recovery time.
Half open state (circuit breaker): recovery probe state; a small number of test requests are allowed through to check if the dependency has recovered.
Bulkhead: a pattern that isolates resources (thread pools, connection pools) per dependency so that exhaustion of one pool cannot drain resources needed for other dependencies.
Graceful degradation: serving a reduced but still meaningful response when a non critical dependency is unavailable, rather than failing the entire request.
Fallback: the value, behavior, or response returned when a call to a dependency fails or is short circuited by a breaker. May be a cached value, a static default, or an omission.
Retry storm: a self inflicted load spike caused by many callers retrying simultaneously against an already stressed dependency, amplifying the failure rather than resolving it.
Cascading failure: a failure that propagates from a degraded dependency upward through callers, causing healthy services to fail because they cannot isolate themselves from the degraded one.
Backpressure: a signal from a downstream system to an upstream one indicating it is overwhelmed and the upstream should slow its request rate. An explicit mechanism for propagating load limits.
Temporal coupling: the dependency of one service on another being available and responsive at the moment of the call. Synchronous communication creates temporal coupling; asynchronous communication breaks it.

Going deeper.

Read:
The material on the Netflix Hystrix library (now in maintenance, but the design rationale documents remain definitive explanations of circuit breakers and bulkheads in practice) and its successor Resilience4j are worth reading for their design decision writeups, not just their APIs.
Michael Nygard's Release It! is the canonical treatment of stability patterns: timeouts, circuit breakers, bulkheads, and several more. The examples are production war stories, which makes the stakes concrete.
The Google SRE book's chapters on handling overload and cascading failures apply directly here, even if you are not running Google scale infrastructure.

Practice:
Pick one synchronous external call your current service (or a service you are familiar with) makes. Fill out the resilience spec artifact completely. Notice which fields you cannot fill in because you do not know the P99 latency, or because you are not sure if the operation is idempotent. Those gaps are the real work.
In a staging or development environment, introduce artificial latency into a downstream dependency (a sleep in a mock, a traffic shaping tool, a proxy that adds delay). Watch what happens to your service without resilience patterns. Then add a timeout and watch the behavior change. Add a circuit breaker and watch it trip. This direct observation is worth ten times reading about it.

Bridge to Rung 8:
This lesson assumed you can retry safely if the operation is idempotent. Rung 8 confronts the underlying problem directly: what if you need to write to your own database and call a downstream service in the same logical operation? Now retrying the downstream call may mean your local write has already committed but the downstream one has not, or vice versa. This is the dual write problem. The patterns that solve it, the transactional outbox, sagas (choreography and orchestration), and compensating transactions, are the advanced data consistency toolkit that sits directly beneath the resilience toolkit you now have. The key insight bridging the two lessons: the circuit breaker and retry policies you just learned are necessary but insufficient; they protect your calls from failure, but they say nothing about the data on either side of those calls when partial failure occurs mid workflow.


Part 12. The Dual Write Problem And Distributed Consistency.

Lesson 8, The Dual Write Problem and Distributed Data Consistency.
The order that vanished: A customer was charged, the payment service wrote its success to the database, and then the process crashed before it could publish the "payment succeeded" event, so inventory was never reserved, the warehouse never picked the item, and the customer waited forever for a shipment that wasn't coming.

Tier: Advanced Lesson handle: For one multi service operation: a saga diagram (each local transaction + compensating action, choreography vs orchestration with reason), the dual write point marked with its outbox solution, each consumer's idempotency dedup key, and one ordering assumption to avoid.

Intuition.

Imagine you owe your landlord rent. You sit down at the kitchen table, write a check, put it in an envelope, and update your personal ledger to show the payment made. These are two separate physical acts, writing the check and writing in the ledger. If you seal the envelope and drop it in the mailbox, then come back inside and update your ledger, you have a window. A small window, but a real one: you could drop dead of a heart attack between the mailbox and the kitchen. The envelope is in the mail. Your ledger says you haven't paid. Now your estate is in trouble.

The right procedure is: update the ledger first, then mail the check. Or mail the check first, then update the ledger. But either way, if you die between the two acts, one record lies. The only way to make this truly atomic is to have a single act that does both, a notary who simultaneously stamps the ledger and hands the envelope to the mail carrier. In the physical world that's impractical. In software we have to engineer that notary ourselves.

This is the dual write problem in its barest form. In a microservice system, the "ledger" is your database and the "mail" is the message broker. Writing to both as two separate operations with no atomicity guarantee between them is the original sin of distributed consistency. Nearly every data corruption bug in a distributed system, the ghost order, the double charge, the inventory count that drifts negative over weeks, traces back to an unaddressed dual write somewhere in the call graph.

This lesson is about naming the problem precisely, understanding why the obvious fixes don't work, and learning the patterns that actually solve it: the transactional outbox, the saga, and idempotent consumers.

What's Actually Happening.

The Dual Write Problem, Stated Precisely.

Your OrderService processes a new order. It needs to do two things:
Write a row to the orders table (state change).
Publish an OrderPlaced event to the message broker so InventoryService and ShippingService know to act.

These are two separate operations against two separate systems. There is no transaction that spans both. You will do them in sequence, and a crash can happen between them.

Case A, DB write succeeds, publish fails:
The order exists in the database. No event was ever published. Downstream services have no idea the order happened. The customer was charged (the payment step came first). Nothing ships. This is the silent corruption: the data says "order exists" but the system's behavior says "order never happened."

Case B, Publish succeeds, DB write fails:
The event is in the broker. Downstream services start acting on it, reserving inventory, scheduling a courier. But the order row never got committed. Now you have ghost activity: work is being done for an order that, from the database's perspective, doesn't exist. Compensating for this is far harder than Case A.

Both cases are real. The broker is not your database. You cannot wrap a around a database write and a broker publish. The broker has its own durability model, its own network path, its own failure modes. The two systems are fundamentally separate, and you cannot get atomicity across them for free.

Why the Obvious Fixes Don't Work.

"Just publish first, then write the DB."
This makes Case B (ghost events) the failure mode instead of Case A. You've just swapped which direction the inconsistency goes. Neither direction is safe.

"Use a distributed transaction / two phase commit."
Two phase commit (2PC) is the classical answer to cross system atomicity. A coordinator sends a "prepare" message to both participants, waits for both to say "ready," and then sends "commit." If either says "no" or times out, the coordinator sends "abort."

2PC sounds appealing until you face reality: it requires both systems to implement the protocol (many message brokers don't), it introduces a blocking protocol where a coordinator crash leaves all participants in doubt indefinitely, it dramatically reduces throughput because participants hold locks during the prepare phase, and it creates a new single point of failure, the coordinator. In practice, distributed transactions across a database and a message broker are infeasible with most modern broker implementations, and even where technically possible, the operational cost is severe enough that teams almost universally avoid them.

"Use a try catch: if the publish fails, roll back the DB write."
This handles the application crash case only if the publish fails cleanly and synchronously with an exception. It does not handle the cases where the publish appears to succeed but the broker drops the message (network partition, broker crash after receiving but before persisting), or where the process dies after the DB commit but before the publish call is even issued. You're handling a subset of failures, which is more dangerous than handling none, it gives false confidence.

The Transactional Outbox Pattern.

The transactional outbox is the practical, well established solution to the dual write problem. The insight is elegant: instead of writing to two separate systems, write everything to one system, your database, and let a reliable relay publish the event afterward.

Here is the pattern:
In the same local database transaction that writes your state change, also write a row to an outbox table. The row contains the event payload, the destination topic, a timestamp, and a "published" flag (initially false).
Commit the transaction. Now both the state change and the outbox row either exist together or neither does. The event's existence is conditional on the state change, they are atomic with respect to each other.
A separate relay process (a background thread, a sidecar, a CDC pipeline) reads unprocessed rows from the outbox table and publishes them to the broker. Once published, the row is marked as processed (or deleted).

The critical property: the event exists if and only if the state change exists, because they were written in the same transaction. A crash between step 2 and step 3 is survivable, the outbox row is still there when the relay restarts. It will be published eventually. There is no window where the DB has committed but the event is silently lost.

The order row and the outbox row commit atomically, the event's existence is never in doubt, only its delivery timing.

The relay introduces a new concern: it delivers the event at least once (more on this shortly), not exactly once. The relay might publish an event, crash before marking it as processed, and publish it again on restart. Consumers must handle this. But at least once is far better than the alternative of maybe never once.

Outbox table shape (qualitative):

The relay queries for rows where, ordered by created at, publishes them in order, and sets published at on success. The table grows; you'll want a cleanup job to archive or delete old rows. But the correctness guarantee is rock solid.

Change Data Capture as a Relay.

One variant: instead of a polling relay that queries the outbox table, use change data capture (CDC). CDC reads the database's replication log (the write ahead log in Postgres, the binlog in MySQL) and turns every committed row change into a stream of events. A CDC tool watches the outbox table and publishes each new row as an event.

CDC has the advantage that it reacts immediately to committed changes without polling overhead, and it operates at the storage layer, meaning it cannot miss a committed write. The tradeoff is operational complexity: you need to run and manage the CDC tool, and you need access to the replication log.

For most teams, a simple polling relay is the right starting point. CDC is the upgrade when polling latency (the delay before the relay picks up new rows) becomes unacceptable or when the polling load on the database is a concern.

A Quick Spectrum.

It's worth naming the full range of approaches so you can calibrate where you are:
Naive dual write, write DB, then publish, hope for the best. Works until it doesn't. The failure mode is silent corruption.
Transactional outbox (polling relay), correct, operational, the mainstream solution for most teams.
Transactional outbox + CDC, lower latency, higher operational cost.
Event sourcing, instead of storing state and emitting events, the event log IS the source of truth; state is derived by replaying events. This eliminates the dual write problem at its root because there is only one system to write to. It also introduces significant complexity in queries, snapshots, and schema evolution. Mention it as an option; don't reach for it unless the event log itself is a domain requirement.

Sagas: Multi Step Consistency Without Distributed Transactions.

The transactional outbox solves the dual write problem for a single service emitting a single event. But many business operations span multiple services, each of which needs to do its own local state change. Consider placing an order:
PaymentService captures payment.
InventoryService reserves the items.
ShippingService schedules a courier.

All three steps must succeed, or the whole operation must be rolled back. A customer shouldn't be charged if inventory is unavailable. A reservation shouldn't be held if the courier can't be scheduled.

You cannot wrap all three in a distributed transaction. The answer is the saga: a sequence of local transactions, where each step also defines a compensating transaction that undoes its work if a later step fails.

The saga does not give you atomicity in the traditional sense. It gives you eventual consistency: either all steps succeed, or the system works backward through the compensations until it reaches a known consistent state. There may be a period during execution where some steps have committed and others haven't, the system is mid flight, and you have to accept that.

Compensating transactions must be designed carefully:
A payment capture is reversed by a refund.
An inventory reservation is reversed by a release.
A courier scheduling is reversed by a cancellation.

Crucially, compensations are not rollbacks in the database sense, they are new forward moving transactions that undo the semantic effect of the original step. The original row was committed; the compensation adds a new row or updates a field. This means compensations can also fail, which is a problem we'll return to in the Pitfalls section.

Choreography vs Orchestration.

There are two architectural styles for executing a saga, and they represent a genuine design tradeoff, not one obviously superior to the other.

Choreography is the decentralized style. Each service listens for events and reacts by doing its local transaction and emitting its own event. There is no central coordinator. The saga emerges from the chain of reactions:

On failure, services emit failure events and other services listen for them to trigger compensations:

Choreography keeps services loosely coupled, no service knows about the others directly, only about the events they emit. It scales well and has no central point of failure.

The cost: the saga's logic is distributed across all the participants. To understand the full flow, you have to read multiple services. When something goes wrong, tracing what happened requires correlating events across all of them. As the number of participants grows, choreography becomes genuinely difficult to reason about. Adding a new step means deciding which service publishes the new event and which new service listens, changes ripple in non obvious ways.

Orchestration is the centralized style. A dedicated OrderSaga coordinator (sometimes called an orchestrator or process manager) explicitly drives each step. It knows the full sequence, calls each service, waits for a response, and decides what to do next.

The orchestrator is a new component you have to build and operate. It is a single place where all the saga logic lives, which means it's easy to read and understand, and also means it can become a bottleneck or a point of coupling if every cross service operation funnels through it.

How to choose: Use choreography when the number of participants is small (two or three), the flow is linear with obvious reactions, and loose coupling is the top priority. Use orchestration when the saga has complex branching logic, more than three or four participants, or when visibility into the saga's current state is a business requirement (the coordinator is a natural place to persist saga state). Many mature systems use orchestration for their most critical flows because the observability gain justifies the added component.

At Least Once Delivery and Idempotent Consumers.

The transactional outbox relay delivers messages at least once. The broker itself typically guarantees at least once. In practice, no general purpose distributed messaging system can guarantee exactly once delivery end to end, the reasons are rooted in the Two Generals problem and the impossibility of knowing whether a sent message was received without a round trip acknowledgment that can itself be lost.

At least once means: every consumer must be idempotent.

An idempotent consumer is one where processing the same message twice produces the same result as processing it once. For a read operation this is trivially true. For a write operation it requires explicit design.

The standard mechanism is a dedup key (also called an idempotency key): a unique identifier carried in the event that the consumer records when it processes the message. Before processing, the consumer checks whether it has already seen this dedup key. If yes, it skips processing and acknowledges the message. If no, it processes and records the key.

The dedup key should be stable and meaningful: the event ID is the most common choice. For financial operations, the original transaction ID is preferable, because it ties the idempotency directly to the business operation rather than to the message infrastructure.

Where to store the seen key record: in the same database as the consumer's state, in the same transaction as the state change. This gives you the same atomicity guarantee as the outbox: either both the state change and the dedup key record were committed, or neither was. You can't process a message, crash, restart, and process it again, the dedup key is already there.

Message Ordering: Reason About It Explicitly.

Most message queues and event streams give you some ordering guarantees, but they are narrower than you might assume. An ordered queue delivers messages in the order they were enqueued, but only if there is a single consumer. With multiple consumers reading in parallel, messages from the same producer can be processed out of order. A partitioned event stream (such as Kafka style systems) gives you ordering within a partition, but messages from different partitions can interleave.

The rule: never assume global ordering unless you have specifically engineered for it and understand the cost. Most systems assume per entity ordering (events for a given order ID arrive in order) and achieve this by routing events for the same entity to the same partition (using the entity ID as the partition key). Even then, replayed messages during failure recovery can arrive out of order relative to live messages.

An ordering assumption to watch for in the artifact for this lesson: assuming that InventoryReserved always arrives at ShippingService before OrderCancelled. In a system under stress, with retries and dead letter queues, a cancellation event published later might be processed before the reservation event was retried. Idempotency and explicit state machines on the consumer side are the defenses.

The Workflow (Copy This).

Use this procedure for every multi service write in your system.

Step 1, Map the operation.
Draw every service involved in the operation. List the state change each service must make. This is your saga map in draft form.

Step 2, Find every dual write point.
For each service, ask: "After this service commits its local DB write, does it need to publish a message?" Every yes is a dual write point. Mark them.

Step 3, Apply the outbox to each dual write point.
For each marked point, add an outbox table (or confirm one already exists) in that service's database. Document that the event write goes inside the same transaction as the state change. Document that a relay is responsible for publishing and marking rows.

Step 4, Model the saga.
List each step in the operation as a local transaction:
Service name
The action (what state it changes)
The compensating action (how to undo this step if a later step fails)

Order the steps so that cheaper to compensate actions come first (reversing a reservation is cheaper than reversing a completed payment, though often payment must come first for business reasons; document the constraint explicitly).

Step 5, Choose choreography or orchestration.
Apply the heuristic: three or fewer participants in a linear flow becomes choreography. Complex branching or more participants becomes orchestration. Document your reason.

If choreography: draw the event reaction graph. Confirm that every failure path has a corresponding failure event and a listener that triggers the compensation.

If orchestration: name the coordinator. List its steps and decision points. Define where saga state is persisted.

Step 6, Assign dedup keys to every consumer.
For each consumer in the saga, define:
What is the dedup key? (Usually: the event ID, or the business transaction ID.)
Where is it stored? (The consumer's own database, same transaction as state change.)
What does the consumer do on duplicate? (Log and acknowledge; do not reprocess.)

Step 7, State one ordering assumption and refute it.
Identify one place in your design where you might be implicitly assuming events arrive in a particular order. Name the assumption. Then describe what breaks if that order is violated. Then add the defense (idempotent state machine, check before act logic, explicit version field on the entity).

Step 8, Walk the failure paths.
For the saga as a whole, trace three scenarios:
Happy path: all steps succeed.
Failure at step N: compensations for steps 1 through N 1 fire; final state is consistent.
Compensation itself fails: what is the retry strategy? Is there a dead letter process? Is there a human review queue?

Produce the Artifact.

Below is the template artifact for Rung 8. Fill in one multi service operation from your system (or a realistic hypothetical). The example uses "Place Order" across three services.

Pitfalls.

Pitfall 1: Naive dual write hidden behind a try catch
The tell: Code that reads. The catch logs and moves on. The exception is swallowed. The event is silently lost. This is arguably worse than crashing, it creates invisible corruption with no alert.
Fix: Remove the try catch around the publish. Use the transactional outbox. The relay handles retries; the application code should not.

Pitfall 2: Missing compensating transactions
The tell: A saga diagram where some steps say "N/A" or "manual intervention" for their compensation. This is design debt that will become an incident. "Manual intervention" means a human stays up at 2am fixing corrupted state.
Fix: Every step that changes state must have a compensation defined before the saga ships. If a compensation is genuinely impossible (a step that cannot be undone), it must be explicitly noted and the saga must be designed to prevent that step from being reached if any downstream step might fail, usually by reordering steps so irreversible ones come last.

Pitfall 3: Assuming exactly once delivery
The tell: Consumer code that processes an event and writes to the DB without checking for duplicates, justified by "our broker guarantees exactly once." Exactly once is either not actually guaranteed (most broker documentation qualifies this heavily) or requires a specific semantic that was not configured.
Fix: Treat every consumer as if it will receive duplicates. Add dedup key tracking. Run a load test that deliberately delivers each message twice and verify idempotency. The cost of adding dedup is low; the cost of a double charge or double shipment is high.

Pitfall 4: Non idempotent compensations
The tell: A compensation (e.g., a refund) that is not itself idempotent. If the compensation is retried (because the first attempt timed out or the relay redelivered), the customer gets two refunds.
Fix: Apply the same dedup key pattern to compensation events. The refund consumer checks whether a refund for this transaction ID has already been issued before issuing another.

Pitfall 5: Choreography that becomes untraceable
The tell: A saga with five or more participants in choreography style, where understanding what triggered a given state requires reading five service codebases and correlating events by correlation ID across logs. Debugging a production incident requires a whiteboard session to reconstruct the sequence.
Fix: Recognize when choreography has outgrown its design point. Move to orchestration for complex flows. At minimum, add a correlation ID to every event that traces back to the originating saga instance, and invest in distributed tracing (the subject of Rung 9) early enough that you can see the full saga in one view before something breaks.

Pitfall 6: Compensations that can themselves fail, and no fallback
The tell: A saga that triggers a compensation, the compensation network times out, the saga marks itself as "rolled back," but the compensation never actually committed. The system believes it's in a clean state when it isn't.
Fix: Compensations must be retried with the same at least once reliability as forward steps, which means they also need outbox rows or equivalent durability. Model compensation failures explicitly: retries with backoff, escalation to a dead letter saga queue, and a human review process for cases that cannot be resolved automatically. The saga is not done until compensation is confirmed committed, not just issued.

Terms Used.
Dual write problem: The situation where a service must write to its database and publish a message to a broker as two separate operations, with no atomicity guarantee between them; a crash between the two operations leaves the two systems inconsistent.
Transactional outbox: A pattern that solves the dual write problem by writing the event payload to an outbox table in the same local database transaction as the state change; a relay process reads the outbox and publishes events to the broker, guaranteeing that an event exists if and only if the state change was committed.
Change data capture (CDC): A technique that reads a database's replication log to detect committed changes in real time and stream them as events; used as a relay mechanism for the transactional outbox to reduce polling latency.
Saga: A pattern for maintaining consistency across multiple services without a distributed transaction; implemented as a sequence of local transactions, each paired with a compensating transaction that semantically undoes the step if a later step fails.
Compensating transaction: A forward moving transaction (not a database rollback) that undoes the semantic effect of a previously committed local transaction within a saga; for example, issuing a refund to compensate a captured payment.
Choreography: A saga execution style in which each service reacts to events published by other services; there is no central coordinator, and the saga's logic is distributed across all participants.
Orchestration: A saga execution style in which a central coordinator (orchestrator or process manager) explicitly drives each step of the saga, decides what to do based on responses, and triggers compensations on failure.
Distributed transaction: A transaction that spans multiple independent systems (e.g., a database and a message broker); requires a protocol such as two phase commit (2PC) to coordinate atomicity across participants.
Two phase commit (2PC): A distributed transaction protocol in which a coordinator sends a "prepare" message to all participants, waits for acknowledgment, and then sends "commit" or "abort"; in practice rarely used in microservice architectures due to blocking behavior, coordinator crash risk, and lack of broker support.
At least once delivery: A message delivery guarantee in which the broker ensures every message is delivered to a consumer at least one time, but may deliver it more than once; the standard guarantee for most message queues and event streams.
At most once delivery: A delivery guarantee in which a message is delivered zero or one times; no retry on failure, so messages can be lost; appropriate only for non critical, high volume telemetry.
Exactly once delivery: A delivery guarantee in which a message is processed exactly one time; difficult or impossible to achieve end to end in a general distributed system; what most teams actually need is at least once delivery combined with idempotent consumers.
Idempotency: The property of an operation that can be applied multiple times with the same result as applying it once; a prerequisite for safely handling at least once message delivery.
Idempotency key: A unique identifier (also called a dedup key) carried in a message that the consumer records after processing; used to detect and skip duplicate messages.
Message ordering: The guarantee that messages are delivered in the order they were produced; typically provided within a partition or queue, but not guaranteed globally across partitions or under failure and retry conditions; must be reasoned about explicitly, not assumed.
Event sourcing: An architectural pattern in which the event log itself is the source of truth for an entity's state; current state is derived by replaying events; eliminates the dual write problem by making the event log the single system of record, at the cost of increased query complexity.
Eventual consistency: A consistency model in which, given no new updates, all replicas or dependent services will converge to the same value over time; the consistency model sagas operate under.

Going Deeper.

Read:
Pat Helland's essay "Life Beyond Distributed Transactions" (ACM Queue) is the foundational argument for why 2PC is infeasible at scale and why compensations are the practical alternative. Reading it will reframe how you think about consistency.
The original "Sagas" paper by Garcia Molina and Salem (1987) is short and readable; understanding the original formulation clarifies why compensations are not rollbacks.
Bernd Ruecker's work on process managers and workflow engines (search for his writing on saga orchestration) is the practical guide to building orchestrated sagas in production.

Practice:
Take one real multi service write in a system you work on (or can imagine). Fill out the saga artifact template from this lesson completely, including compensations for every step. Walk a colleague through the failure at each step scenarios and verify they agree the compensations land in a consistent state.
Add a dedup key check to one existing consumer in your system. Measure how often (if ever) it fires. This will tell you whether duplicates are a theoretical concern or an active reality in your infrastructure.
Implement a minimal transactional outbox by hand: a single table, a polling loop that publishes and marks rows, and a test that kills the process between DB commit and publish, then verifies the event is eventually delivered.

Bridge to Rung 9, Observability:
You have now designed systems where a single business operation, one customer placing one order, creates a chain of events flowing through four services, each with its own database, its own saga steps, its own compensations. When something goes wrong in production, you get a support ticket: "Order 8472 never arrived." To diagnose it, you need to answer: Which saga step failed? Was it a compensation that didn't fire, or one that fired twice? Did the relay publish the event? Did the consumer process it idempotently or skip it incorrectly?

Without structured observability, you answer these questions by grep ing logs across four services and trying to reconstruct the timeline in your head. With distributed tracing, a correlation ID that flows through every event, and the RED metrics on each service, you see the full saga in one view, the slow hop, the failed step, the retry that became a duplicate. Rung 9 is about building that view: traces, metrics, logs, and the health signals that tell you which service is the cause and which are the victims.


Part 13. Observability And Operating The System.

L09, Observability and Operating the Distributed System.
The debugging crisis: When a request touches ten services and something goes slow, you cannot grep your way to the answer, you need a connected story, not ten disconnected diary entries.

Tier: Expert Lesson handle: An observability plan covering trace context propagation across every hop, top RED method metrics with percentile framing per service, a log/trace/metric triage policy, liveness vs readiness check definitions, and a from symptom to root cause runbook.

Intuition.

Picture a parcel courier network that spans a dozen depots, a handful of sorting hubs, and a final mile crew. When a customer calls and says "my package was supposed to arrive three hours ago, what happened?" you have three fundamentally different ways to investigate.

The first is the tracking number. Someone stamped a unique ID on the parcel at the origin, and every depot that touched it scanned the barcode and wrote a timestamped entry. You pull up that one number and you see a complete timeline: arrived at hub A at 09:14, left at 09:31, arrived at hub B at 10:58, sat there until 13:40, left at 13:41. The delay happened at hub B. You know exactly which building to call. This is distributed tracing, a single identifier that travels with the request through every service, letting you reconstruct its full journey as one connected timeline of spans.

The second is the depot throughput dashboard. It doesn't tell you about any single parcel. It tells you that hub B has processed 4,200 parcels today, that its scan rate dropped 60% between 10:00 and 14:00, and that its average dwell time is usually four minutes but was 47 minutes during that window. This is metrics, aggregate numbers that tell you the health and rate of a system right now, or over a window of time. They can tell you something is wrong before any individual customer calls.

The third is the worker's incident note, a sticky on paper that one handler left in the parcel's sleeve: "conveyor belt jammed at 10:43; package diverted to manual sort." That's not aggregate, and it's not a full journey: it's a discrete fact attached to a specific moment at a specific place. This is a log entry, a structured record of a particular event that happened, useful when you already know where to look and need the ground level detail.

All three are essential. The art is knowing which one to reach for first, and making sure they can talk to each other.

What's actually happening.

The core problem: ten logs and no way to connect them.

In a monolith, a slow request produces one stack trace from one process. You open the log, find the timestamp, scroll up a few lines, and the problem is usually visible. The moment you distribute that request across services, each service writes its own logs to its own log collector with no shared identifier. You have ten independent diaries describing different parts of the same story, but there's no sentence in any of them that says "this is the same story." You end up doing archaeology: line up timestamps, guess at causation, argue about which service was responsible. This is not debugging. This is blame assignment theater.

The fix is not better grep. The fix is a shared envelope that every service agrees to read, stamp, and forward.

Distributed tracing: the shared envelope.

A trace is the full record of one end to end request as it moves through services. A span is one service's segment of work inside that trace. Every span records its service name, operation, start time, duration, status, and a handful of key attributes. Spans are linked in a parent child tree: the API gateway creates the root span, calls Service A and passes along identifiers, Service A creates a child span, calls Service B, which creates a grandchild span, and so on.

The propagation mechanism is called trace context. In practice, it's two small headers (a trace ID and a parent span ID) added to every outbound HTTP call, every gRPC call, and every message envelope. The receiving service reads those headers, creates a child span that knows its parent, does its work, and writes its span to a tracing backend.

The result is that when you query the tracing backend for one trace ID, you get a waterfall diagram: time on the X axis, service/operation on the Y axis. You can see at a glance that the overall request took 2.3 seconds, and that 1.9 seconds of it was Service C's database query. You didn't grep ten log files. You looked at one chart and the slow hop lit up.

The same trace ID travels on every hop; only the parent span ID changes, letting the backend reassemble one connected waterfall.

The header carrying that trace ID is a real, standardized value, not an internal convention each team invents:

The critical detail is that trace context must propagate everywhere: across synchronous HTTP and gRPC hops, but also across asynchronous message queue boundaries. A message published to a queue should carry the trace ID in its metadata or headers, so the consumer can create a child span that connects back to the producer's trace. This is the single most commonly dropped stitch in real systems. The moment trace context crosses an async hop without propagation, the trace breaks into two unconnected fragments and you're back to archaeology.

The three signals and what question each answers.

These three signals are complementary, not substitutes. The skill isn't picking one, it's using them in the right order for the right purpose.

When a customer reports slowness, you don't start with logs. You start with metrics to confirm the signal is real and to scope which services are behaving abnormally right now. Once you've identified the abnormal service or time window, you pull a trace from that window to find the exact slow span. Once you have the slow span, you use the span's attributes, service name, trace ID, timestamp, to pull logs from exactly that service, at exactly that timestamp, for context on why the operation was slow. Metrics becomes Trace becomes Log. The order matters because each signal scopes the next search.

The converse mistake: starting with logs when you have latency degradation affecting thousands of requests. You cannot grep your way out of a percentile problem. Log volume under load is enormous, and individual log lines don't tell you about the distribution of latency across the request population. A trace shows you one representative slow request; metrics show you the aggregate shape of the problem.

Why averages lie and percentiles tell the truth.

Suppose your "User Profile" service has an average response time of 80ms. That sounds fine. What the average hides: 90% of requests complete in 20ms, and 10% complete in 620ms. Those slow 10% are the users who feel the product is broken. They are also often the users whose requests are retried, meaning they generate more load, which makes the problem worse. The average is 80ms. The p99 is 620ms. These are different universes.

The RED method frames three questions per service:
Rate: How many requests per second is this service handling?
Errors: What fraction of those requests are returning errors (explicitly or implicitly)?
Duration: How long are requests taking, expressed as percentiles, not averages?

Percentile framing, specifically p50, p95, p99, and sometimes p99.9 for high traffic systems, is the baseline expectation at the expert level. An alert on average latency will fail to fire until things are catastrophically bad. An alert on p99 latency will catch the tail degradation early, when the problem is still localized.

Tail latency has a second property: it propagates upstream. If Service B has a p99 of 800ms, and Service A calls Service B three times per request, then Service A's p99 latency is at least 800ms (and in practice higher, because it's the worst of three independent draws from that distribution). Upstream callers fan in the tail latency of their dependencies. This means a slow leaf service makes every service above it in the call chain slower. You detect it early by watching per service RED metrics, the degradation appears at the leaf first, then travels up the dependency graph.

Cascading failure and catching it early.

Tail latency is the early warning. What follows, if you ignore it, is cascading failure. When Service B is slow, Service A's calls to it start taking longer. Service A has a thread pool (or connection pool, or concurrency semaphore). Those threads are now held for 800ms per call instead of 30ms. The pool fills up. New requests from Service A's callers start queuing. Queues fill. Callers time out. Timeouts trigger retries. Retries increase load on an already slow Service B. The system locks up from the inside out.

The observability signal that catches this before it becomes a cascade: a rising p99 duration on Service B's outbound metric panel, combined with a rising queue depth or in flight request count on Service A. Both of those are numeric signals on a dashboard. You can alert on them. If your alert fires on p99 threshold, you have a window to act, scale Service B, circuit break Service A's calls to it, shed load, before the cascade completes.

This is why observability is not a nice to have. Without it, you find out about the cascade when users start reporting errors. With it, you find out thirty seconds after the tail starts climbing.

Health checks: liveness vs readiness (and the cost of confusing them).

Every service in a container orchestration system like Kubernetes exposes health check endpoints. There are two, and they serve fundamentally different purposes.

A liveness probe answers the question: "Is this process alive and not wedged?" It should be dead simple, check that the process can respond at all, maybe check that internal locks or goroutines haven't deadlocked. If the liveness probe fails, the orchestrator assumes the process is stuck and restarts the container. The contract is: failure means "I am broken in a way I cannot recover from; please restart me."

A readiness probe answers the question: "Is this service ready to receive production traffic right now?" It can check more: is the database connection pool initialized? Has the service finished loading its configuration or caching its startup data? Is the service's upstream dependency responding? If the readiness probe fails, the orchestrator stops routing traffic to this instance, but it does not restart it. The contract is: failure means "I am alive but temporarily not fit for traffic; remove me from load balancing rotation until I recover."

Confusing these two has predictable failure modes. If you put dependency checks in a liveness probe, and the dependency goes down, every instance of your service will be restarted in a loop, even though the service itself is perfectly healthy and the dependency will return on its own. You've turned a degraded service situation into a full outage of your service, triggered by your own orchestration. This is a restart loop, and it's one of the most avoidable self inflicted wounds in a microservices deployment.

The rule: liveness probes should be trivially cheap and test only the process itself. Readiness probes may check dependencies, but should fail gracefully (route traffic away) rather than catastrophically (restart).

The observability spectrum.

Teams don't arrive at full observability overnight. The spectrum runs roughly:

Logs only: Every service writes text logs. You grep. Works for one service with low request volume. Breaks completely for latency diagnosis at scale.

Logs + structured IDs: Services emit structured JSON logs with a correlation id that's threaded through from the entry point. You can grep all services for one ID. Better, but still labor intensive, and doesn't give you timing data per hop.

Logs + metrics dashboards: You add per service counters and histograms (request rate, error rate, duration distribution). You can alert on RED signals. You can see aggregate health. You still can't trace a single request through the system.

Full distributed tracing: You add trace context propagation. Every request is a waterfall. Slow hops are visible immediately. This is the threshold for expert level operation.

Correlated traces + metrics + logs with exemplars: The fullest form. An exemplar is a specific trace ID embedded in a metric data point. When your p99 metric fires an alert, you can click on the alerting data point and jump directly to a representative trace from that window. From the trace, you can jump to logs for the slow span. The three signals are linked. Investigation that used to take forty minutes of hypothesis generating takes five minutes of navigation.

Most production systems at scale are somewhere between "metrics dashboards" and "full distributed tracing." The direction of travel is always toward the correlated end.

The workflow (copy this).

This is the from symptom to root cause order. Execute it in sequence; do not skip to logs.
Receive the symptom. A user report, an alert firing, or a dashboard anomaly. Define it precisely: which endpoint, which time window, what behavior (slow? erroring? both?).
Check metrics first. Go to your RED dashboard. Look at Rate, Error rate, and p99 Duration for the entry point service in the affected time window. Confirm the anomaly is real and measurable. If error rate is elevated, you may have a different problem than latency, branch accordingly.
Fan out the metric view. Look at RED for every service in the call path, not just the entry point. You are looking for the service where Duration p99 first starts climbing or Error rate first spikes. The service where the signal appears earliest in the causal chain is your candidate.
Pull a representative trace. In your tracing UI, filter for traces from the affected endpoint, in the affected time window, with high duration. Open one. You should see a waterfall of spans. Find the span with the longest duration or the error status. That is the slow hop.
Read the span's attributes. The span will record the operation (e.g., a database query name, an external API call, a queue publish). It records service name and any key attributes that were set at instrumentation time. This tells you what the service was doing when it was slow.
Correlate to logs. Using the span's service name, timestamp, and ideally the trace ID as a log filter, pull logs from that service in that narrow window. You are looking for error messages, slow query warnings, lock contention notices, dependency timeout messages, the ground level discrete events.
Form a hypothesis and verify. Based on what the span attributes and logs tell you, form a cause hypothesis. Can you verify it in the metrics? (E.g., "the database is slow" becomes check database level metrics if available. "The dependency is returning 503s" becomes check the dependency's error rate metric.)
Document and act. Write a brief timeline: symptom observed, metric confirmed at T+N, trace pinpointed slow hop, logs identified root cause. This is the blamelessly written incident record. It makes the next investigation faster.

Produce the artifact.

Pitfalls.

Pitfall 1: Dropping trace context at an async hop
The tell: your tracing UI shows traces that end at a queue publish, with no connected consumer spans, even though the consumer clearly processed the message. The investigation breaks in two and you're back to guessing.
Fix: treat message headers/metadata as a first class propagation channel. Extract the trace context in the consumer the same way you extract HTTP headers in a synchronous server, and create a child span. Write an integration test that asserts the consumer's span has a valid parent trace ID.

Pitfall 2: Dashboards of averages
The tell: your latency dashboard looks fine until users are already reporting widespread problems. The average has been stable for hours while the tail was climbing.
Fix: replace every average latency panel with p50/p95/p99 panels. Add an alert on p99, not on mean. The axiom is: the average hides the tail, and the tail is what users feel.

Pitfall 3: No correlation IDs on logs, relying on timestamp alignment
The tell: when diagnosing a problem, you're filtering logs from five services to the same two second window and reading them in parallel, making educated guesses about which entries belong to the same request. Under load, dozens of requests overlap in any two second window.
Fix: assign a correlation ID at the system boundary (API gateway, event consumer entry) and thread it through every downstream call as a log field. Even without full distributed tracing, this reduces multi service log debugging from hours to minutes.

Pitfall 4: Liveness/readiness confusion causing restart loops
The tell: when a downstream dependency (database, third party API) goes down, all instances of your service begin restarting in a loop. The orchestrator shows "CrashLoopBackOff" or equivalent. The service is perfectly healthy, but it restarts because its liveness probe checks the dependency and fails.
Fix: liveness probes must check only the process itself. Move dependency checks to readiness probes. The readiness probe failing removes instances from rotation (graceful degradation); the liveness probe failing triggers restarts (reserved for genuine process wedge scenarios). These are different failure responses and must not be conflated.

Pitfall 5: Logging everything and finding nothing
The tell: log storage costs are enormous. Grepping logs is slow because the volume overwhelms search tooling. Engineers stop looking at logs because there's too much noise and nothing is actionable.
Fix: log events, not state. An event is something that happened and is worth knowing: "payment rejected," "circuit breaker opened," "config reload completed." State snapshots ("request received," "about to call service X") logged on every request create noise without insight. Use sampling or dynamic log levels for high volume trace level logging in production. Structured fields make logs filterable; freeform prose does not.

Pitfall 6: Alerting on causes, not symptoms
The tell: your on call engineer receives an alert that the database connection pool is at 90% capacity. They investigate the database. Nothing is wrong with the database. Twenty minutes later, they realize a cache missed and requests are hitting the database ten times more often than usual.
Fix: alert on symptoms that users experience, latency, error rate, availability. These are the signals that matter. Alert on internal indicators (pool size, queue depth, cache hit rate) as supporting diagnostics, not as pages. If no user is affected, it is not an emergency.

Terms used.
Observability: The property of a system that allows you to understand its internal state from its external outputs, traces, metrics, and logs. A system is "observable" if you can answer novel questions about its behavior without deploying new code.
Distributed tracing: A technique for following a single request across multiple services by propagating a shared trace context (trace ID, span ID) through every hop, producing a tree of spans that together describe the request's full journey.
Trace context: The small set of identifiers, minimally a trace ID and a parent span ID, that are propagated from one service to the next, enabling spans from different services to be assembled into one connected trace.
Span: A single unit of work within a distributed trace, representing one service's contribution to the overall request. A span records service name, operation name, start time, duration, status, and arbitrary key value attributes.
Correlation ID: A single identifier (simpler than full trace context) threaded through all log entries belonging to one logical request, allowing multi service log correlation without a full tracing system.
Metrics: Numeric measurements of system behavior captured over time, typically as counters and histograms. Metrics are aggregated, they describe populations of requests, not individual ones.
Logs: Discrete, timestamped records of events that occurred within a service. Logs are per event, per service, and typically text or structured JSON. They are not aggregated; each entry describes one thing that happened.
RED method: A framework for defining per service operational metrics: Rate (requests per second), Errors (error fraction of requests), Duration (response time distribution, expressed as percentiles).
Percentile latency: A latency value below which a given percentage of requests complete. The p99 latency is the value below which 99% of requests fall; the top 1% are slower. Percentiles reveal tail behavior that averages conceal.
Tail latency: The latency experienced by the slowest fraction of requests (typically the p95, p99.9 range). Tail latency matters disproportionately because it is what users with slow connections or complex requests experience, and because it propagates upstream through service dependencies.
Health check: An endpoint a service exposes so that an orchestration system (or load balancer) can determine whether the service is alive and/or fit for traffic.
Liveness probe: A health check that answers "is this process alive and not wedged?" Failure causes the orchestrator to restart the container. Should test only the process, not dependencies.
Readiness probe: A health check that answers "is this service ready to receive traffic right now?" Failure removes the instance from load balancing rotation without restarting it. May check dependencies.
Cascading failure: A failure mode in which the slowness or failure of one service causes its callers to exhaust their thread/connection pools, which makes them slow or unavailable, which propagates the failure further upstream. Often triggered or accelerated by retry storms.
Backpressure: The signal propagated upstream when a downstream service is saturated and cannot accept more work at the current rate. A well designed system surfaces backpressure explicitly and uses it to throttle callers rather than collapsing.
Exemplar: A trace ID embedded in a metric data point, linking an aggregate measurement to a representative concrete trace from the same time window. Enables navigation from a metric alert directly to a trace without a manual search.

Going deeper.

Read:
Read: The conceptual section on "The Three Pillars of Observability" in any modern site reliability engineering reference, you'll recognize everything from this lesson, now with production operational context.
Read: The W3C Trace Context specification (w3.org/TR/trace context), it's short and tells you exactly what traceparent and tracestate headers carry and why. Knowing the wire format demystifies propagation.
Read: "Site Reliability Engineering" (Google), chapters on monitoring distributed systems and alerting philosophy. The symptom vs cause alerting distinction comes from that tradition.

Practice:
Take a system with at least two services (even toy services) and instrument them with an open source tracing library (OpenTelemetry is the current standard abstraction; it exports to many backends). Make one service call the other. Introduce an artificial delay. Open the trace waterfall and confirm you can see the slow span without reading a single log line.
Write a readiness probe that checks a database connection, then deliberately take the database down and observe that instances go out of rotation but do not restart. Then move that check to the liveness probe, bring the database back down, and observe the restart loop. You'll never confuse them again.
Build a RED dashboard for a service you operate. Add p99 duration. Look at it alongside mean duration. Find a request that's in the tail but not visible in the mean. Ask why.

Bridge to Rung 10:
Everything in this lesson assumes you're operating a system that is already in microservices form. Rung 10 addresses a question that almost every team eventually faces going the other direction: how do you get to this shape incrementally from a monolith you're already running? And how do you honestly assess whether you should? The strangler fig pattern, extract capability by capability, behind a facade, with parallel run validation and rollback at each step, is the answer to the first question. The answer to the second question is harder. Rung 10 walks through both, and the observability machinery you built here is what makes the incremental migration safe: you run old and new paths in parallel and let the metrics tell you when the new path is behaving equivalently.


Part 14. Strangler Fig Migration And The Whole Case.

Lesson 10, Strangler Fig Migration and the Whole Case.
The canopy never goes dark: Extract capabilities from a monolith one branch at a time, data ownership first, parallel run to verify, rollback at every step, or defend with evidence why the remaining core stays put.

Tier: Master Lesson handle: A migration dossier: a strangler fig plan extracting at least two capabilities (façade, parallel run, data ownership first, expand contract, rollback), an argument against a big bang rewrite, a synthesis showing the decisions cohere, and a defense of one capability kept in the monolith with its change trigger.

Intuition.

There is a species of fig that begins its life as a seed dropped high in the canopy of a tall forest tree, deposited there by a bird, not planted from the ground. The fig germinates in the crook of a branch. It sends roots down the outside of the host trunk, slowly and from many directions at once, each root thin and harmless looking on its own. Over years the roots thicken and fuse. The fig grows its own canopy, leafing out above and around the host's. The host tree continues to stand and photosynthesize through all of this, it never stops working. Eventually the fig's structure has taken over every function the host tree once performed: sunlight interception, water transport, structural support. At that point the host, no longer exposed to light and no longer needed, dies and rots away. The fig is left standing, hollow at its core where the host used to be, but fully functional, strong, and entirely its own thing. The canopy never went dark.

That is the strangler fig pattern applied to software. Your monolith is the host tree. You do not cut it down. You do not stop it from serving traffic while you build the replacement. You grow the new system around it, one capability at a time, rerouting each slice of responsibility through the fig's own branches as soon as that slice is verified. The monolith continues to handle everything you have not yet extracted. Eventually it handles nothing, and you remove it. Or, and this is the mature insight, you recognize that some core will never be worth extracting, and you leave it alive deliberately, as a modular monolith inside a distributed system.

The alternative is a big bang rewrite: chop the host tree down, plant a sapling, and wait two years for it to grow to the same height. In the meantime, nothing sits in the forest.

What's actually happening.

The big bang rewrite failure mode, argued from first principles.

A big bang rewrite defers all risk to the end. While the rewrite is in progress, the old system continues to accumulate business logic. Bugs get fixed in production. Edge cases get discovered. New requirements arrive. Every one of those changes is a moving target problem: either someone also applies the change to the rewrite branch (doubling work, introducing drift), or they do not (and the rewrite ships already out of date). The longer the rewrite takes, the wider the gap grows.

The team running the rewrite has no feedback loop. They build against a requirements document and their memory of how the old system behaved, but memory is lossy and requirements documents lie by omission. The old system's behavior is the specification, and they are not running against it continuously. When they finally deploy, the mismatch between what they built and what the business actually needed only becomes visible at that moment, not incrementally, not correctable along the way.

There is also a psychological trap. The decision to do a big bang rewrite is usually made by people who are frustrated with the old system. That frustration generates energy and optimism at the start, which is why the project gets greenlit. But twelve months in, the new system has all the same accidental complexity as the old one, because the team still does not fully understand the domain, and the frustration energy has been consumed. The project stalls. When it is eventually cancelled, and these projects are cancelled more often than they ship, the team has spent a year or more building nothing the business could use.

The strangler fig pattern is the engineering answer to this failure mode. It keeps value flowing to users at every point in the migration. Each extraction is a small, verifiable unit of risk. Each extraction leaves the system in a deployable, rollback able state. The "rewrite" never happens as a single event; it happens as a sequence of incremental improvements that each ship.

The façade: the routing seam.

The strangler fig pattern starts by placing a façade in front of the monolith. This façade is not a reimplementation; it is a pass through. Every request that comes in goes to the monolith exactly as before. The façade is simply the point at which you will later reroute traffic, one capability at a time, as new services come online.

In HTTP terms, this might be a reverse proxy or API gateway that, on day one, forwards 100% of traffic to the monolith unchanged. In event driven terms, it might be a topic or queue that the monolith still consumes. The critical thing is that the façade exists before you extract anything, so that you have a routing mechanism in place when the time comes. Installing a façade as step zero is cheap; adding one mid extraction is dangerous because it is a change to the serving path while an extraction is already in flight.

The façade must not accumulate business logic. The moment your façade starts making routing decisions based on user IDs, request content, or time of day, it has become a fat gateway, a new form of monolith that couples all your services to it. The façade's only job is to forward and reroute.

Sequencing: data ownership is the least reversible step.

The most important sequencing insight in a strangler fig migration is this: a service that has been extracted at the logic level but still reads from the monolith's database is not extracted. It has been split into two things that are secretly one thing. You have not reduced coupling; you have made it invisible. The data ownership boundary is the actual boundary, not the network boundary.

This is why you sequence data ownership first. Before you route any live traffic to the new service, you must answer: where does this capability's data live, and who owns it? If the answer is still "in the shared database," the extraction is not complete and you should not cut over.

The practical sequence for a single capability extraction:
Identify the capability's data. Which tables, columns, or document collections does this capability read and write? Are those tables also written by other capabilities in the monolith? If yes, you have a coupling that needs to be resolved before you can own the data privately.
Run an expand contract migration on the schema. In the expand phase, you introduce the new data structure (a new table, a new schema, a new datastore) alongside the old one. Both old and new structures exist simultaneously. The old code continues to write to the old structure. You begin dual writing to both. In the contract phase, after you have verified parity, you remove the old structure and the old writes.
Shadow read from the new service against the new datastore, comparing results to the monolith's output. This is the parallel run: both systems run, but only the monolith's output is served to users. You are verifying correctness before the stakes are real.
Use a feature flag to route a small percentage of traffic to the new service. Monitor for divergence, errors, and latency differences. Expand the percentage incrementally.
Cut over to 100%. Leave the monolith's code path alive but dormant for a rollback window. Then remove it.

Each of these steps is reversible until step 5. That reversibility is not an accident, it is the entire point.

Every state except the final one has a path back to the monolith, that reversibility is the whole point of the sequence.

The feature flag that drives the partial cutover stage carries the rollback trigger as data, not as a judgment call made live:

At every point in this sequence, the system is deployable and the monolith is still serving.

Expand contract migrations in depth.

Expand contract is the database migration strategy that makes rollback possible at every step. The key constraint it respects is that you can almost never take your database offline to run a migration, the system must serve traffic throughout.

In the expand phase, you add the new structure without removing the old one. You deploy new code that writes to both. Because old code is still running (rolling deployments are not instantaneous), you need both the old and new structures to be writable simultaneously during the transition. You do not rename columns; you add new ones and copy data. You do not delete tables; you add new tables and keep them in sync via dual write or change data capture.

In the contract phase, after you have deployed the new service and verified it against the new structure, you remove the old writes. You then run a cleanup migration to remove the old structure. This cleanup migration is lower risk because by the time you run it, no code is writing to the old structure, you can verify this before deploying the cleanup.

The common mistake is to collapse expand and contract into a single migration: rename the column in the same deployment that switches the code. This breaks the rollback path because rolling back the code requires rolling back the migration, which is often destructive.

Rollback at every stage.

A strangler fig migration has a rollback strategy at every step because each step is designed to be reversible:
Before the façade is installed: the system is unchanged; nothing to roll back.
After the façade, before any extraction: remove or bypass the façade.
During expand contract: roll back to the old structure (old code never stopped writing to it).
During shadow reads: shadow traffic has no user impact; simply stop it.
During partial feature flag cutover: route 100% back to the monolith via the flag.
During full cutover, rollback window open: flip the flag, route back to monolith.
After rollback window closes: rollback requires an incident response, not a flag flip, this is the first step that carries real cost.

The rollback window is a business decision. A low risk extraction might hold the window open for 48 hours. A high risk extraction (payments, authentication) might hold it for two weeks. The window costs you operational overhead (the old code path must remain healthy), and it costs you the mental overhead of running two systems. Close it deliberately, not out of impatience.

The synthesis: every prior rung composed.

This is the capstone lesson precisely because an architect extracting a capability from a monolith must hold every prior rung simultaneously. The decisions are not independent.

Boundaries from business capability (Rung 3). You pick which capability to extract first based on high cohesion and low coupling to the remaining monolith. A capability that touches fifteen tables and is called from every other capability in the monolith is a poor first extraction, it is tightly coupled and the data untangling is enormous. You start with something at the edge: a capability with its own bounded context, its own natural language (ubiquitous language), and data that is mostly its own. An anticorruption layer at the boundary of the new service protects it from the monolith's data model bleeding in.

Private data ownership (Rung 4). You do not declare the extraction complete until the new service owns its data privately. The shared database trap is the single most common way a strangler fig migration produces a distributed monolith instead of a real extraction. If two things share a database, they share a deploy fate; you have gained the operational tax of distribution without gaining the independence.

Sync/async communication mix (Rung 5). When the new service needs data that other capabilities own, you make a design decision: does it call the monolith synchronously (temporal coupling, but simple), does it consume events that the monolith publishes (async, looser coupling, eventual consistency), or does it maintain a local read replica of what it needs (data duplication, but full autonomy)? Each choice has a cost, and you choose per interaction, not per service.

Discovery and thin gateway (Rung 6). The façade in front of the monolith is your API gateway during migration. It is also the place where cross cutting concerns live: TLS termination, rate limiting, authentication token validation. The new service registers itself with the service registry as it comes online. North south traffic (from users) goes through the gateway. East west traffic (between services) goes through discovery. You do not add business logic to the gateway as extraction proceeds.

Resilience sized to real failure modes (Rung 7). The monolith, during migration, is a dependency of the new service, the façade may fall back to it, or the new service may call it synchronously during a transitional period. That dependency needs timeouts and a circuit breaker. If the monolith is slow (and it will sometimes be slow, it is the old system), the new service must not let that slowness cascade into a bulkhead failure. Graceful degradation means the new service has a fallback behavior when the monolith is unavailable.

Dual write and sagas (Rung 8). During the expand phase of a data migration, you are by definition dual writing: the monolith writes to the old structure, and you are writing to the new one. This is the dual write problem in practice. The transactional outbox pattern, write to the new structure in the same transaction as the old, then publish a change event, is how you keep the two in sync without losing data. Once the extraction is complete, if an operation spans the new service and something still in the monolith, you need a saga: compensating transactions, not distributed locks.

Observability to verify (Rung 9). The parallel run produces value only if you can compare the two outputs. Distributed tracing lets you see a single user request flowing through the façade, into both the monolith and the new service, and compare results. Metrics on the RED method (rate, errors, duration) on both paths tell you whether the new service is performing comparably before you commit to cutover. Liveness and readiness probes ensure the new service is healthy before traffic is routed to it. Without observability, the parallel run is a guess, not a verification.

The senior judgment: deliberately leaving the rest as a modular monolith.

The strangler fig pattern has a natural endpoint that most treatments underemphasize: you are allowed to stop extracting before the monolith is empty. In fact, stopping early is often the right call.

The argument for further extraction is always about organizational scaling: independent deployability, team autonomy, the ability for two squads to release without coordinating. That argument has weight when the teams exist and when the coupling is actually costing you velocity. It has no weight when the capability in question is owned by one team, changes slowly, and has no need to deploy independently of the rest.

The correct question to ask of every remaining capability in the monolith is: "Does this capability have organizational pressure that justifies the operational tax?" If the answer is no, the team is small, the domain is stable, the release cadence is shared, then the capability belongs in the modular monolith. Extracting it anyway is not ambitious architecture; it is waste. You have taken on the distributed systems problems of Rungs 5 through 9 for a capability that gained nothing from the extraction.

Conway's Law is the honest framing here. Your architecture will, over time, reflect your communication structure. If you have one team owning authentication, one team owning billing, and five teams owning different parts of your core product, those boundaries will emerge naturally. But if you have two full stack teams each owning half the product, splitting their work into a dozen services does not change how they collaborate, it just adds network calls to what were previously function calls.

The deliverable of a mature architect is not a fully decomposed system. It is a system where every service exists because there is an organizational reason for it to be independent, and every part that remains in the monolith has a documented reason for staying there, with a named trigger for when that might change.

The spectrum of end states.

Rethink the goal from "microservices" to "the right amount of distribution for this organization right now."

At one end: a single modular monolith with clean internal module boundaries. Zero operational tax. All the benefits of simplicity: easy transactions, easy joins, easy tracing, easy deploy. The right choice for a small team, a new product, or a stable bounded domain.

In the middle: a small set of services extracted along genuine organizational seams. A payments service extracted because PCI compliance requires it to be isolatable. An authentication service extracted because every team needs it and no team should own it. A notifications service extracted because it has genuinely different scaling behavior from the core product. The remaining product logic stays in a modular monolith that the two or three product teams deploy together. This is the most common healthy end state for a medium sized product.

At the other end: fine grained services, one per bounded context, potentially dozens. Appropriate for a very large organization where dozens of teams need full autonomy and the operational overhead has been absorbed into a platform engineering team with a mature service mesh, automated service provisioning, and self service observability. Not appropriate, and actively harmful, for an organization that does not have that infrastructure or those team sizes.

"More services" is never automatically the goal. The goal is the minimum distribution that gives you the organizational independence you actually need.

The workflow (copy this).

Phase 0: Assess the monolith
Map every capability in the monolith to a business capability or bounded context. Name each one in its own language (ubiquitous language per context).
Score each capability on two axes: coupling (how many other capabilities touch its data or call its logic) and organizational pressure (does a team need to own and deploy this independently?).
Identify capabilities with low coupling and high organizational pressure. These are your first extraction candidates.
Identify capabilities that have high coupling, low organizational pressure, or both. Mark them as "stays in modular monolith unless trigger fires."
Document the trigger for each "stays" capability: what business or organizational change would make extraction worth it?

Phase 1: Install the façade
Place a routing layer in front of the monolith. On day one it forwards 100% of traffic unchanged.
Verify that the façade adds no meaningful latency overhead. This is baseline.
Add observability to the façade: trace context injection, request logging, metrics. You need this before extraction starts.

Phase 2: First extraction, data ownership first
Pick the first capability. Audit its data: which tables/documents does it own? Which are shared with other capabilities?
For shared data, plan the expand contract migration: new structure alongside old, dual write period, then cleanup.
Run the expand phase. Deploy code that writes to both old and new structures simultaneously.
Validate parity: read from both structures and diff the results. Fix divergences before proceeding.
Stand up the new service. Wire it to the new data structure only. It does not read from the monolith's tables.
Add the new service to the service registry. The façade does not route to it yet.

Phase 3: Parallel run
Enable shadow reads: route a copy of production traffic to the new service, but serve the monolith's response to users. Log both responses.
Compare outputs systematically: rate of divergence, error rate, latency distribution. Set a threshold for acceptable divergence before cutover (ideally zero for correctness critical paths).
Tune until the threshold is met.

Phase 4: Incremental cutover
Use a feature flag to route a small percentage of traffic to the new service (start with internal users, then a small percentage of real traffic).
Monitor RED metrics on both paths. Watch error rates, latency percentiles, and business level metrics.
Expand the percentage incrementally. At each step, verify before proceeding.
Cut over to 100%.

Phase 5: Rollback window and cleanup
Keep the monolith's code path alive and health checked for the rollback window period. Document the rollback procedure.
After the window closes, remove the monolith's code path for this capability.
Run the contract phase of the schema migration: remove the old data structure.
Update the architecture documentation. One capability extracted.

Phase 6: Repeat or stop
Return to the capability assessment. Pick the next extraction candidate, or declare the remaining core a deliberate modular monolith.
For the remaining core: document why it stays, name the change trigger, and stop.

Produce the artifact.

The migration dossier. Fill this out for each capability you are extracting, plus one capability you are defending as "stays monolith."

Pitfalls.

Pitfall 1: The big bang temptation disguised as a strangler fig
The tell: the team is extracting ten capabilities simultaneously, each in an early stage of parallel run, while the monolith continues to receive all production writes. The migration board has thirty items in progress and nothing in "done."
Fix: one capability at a time, all the way to done. "Done" means the monolith's code path for that capability has been removed, the rollback window has closed, and the old schema has been cleaned up. Starting the next extraction before the first is fully done creates compounding risk.

Pitfall 2: Extracting logic but not data
The tell: the new service exists as a deployed binary, has its own API, but its data store is the monolith's shared database, accessed via a separate connection string. The service's README says "owns the notifications capability" but its ORM models point at the same Postgres instance as everything else.
Fix: the shared database test: if the new service and the monolith are in the same database, they share a deploy fate. Until the data ownership boundary is real, the extraction is not real. Do not declare victory or close the rollback window until expand contract is complete.

Pitfall 3: No rollback path
The tell: the team cuts over at 100% on a Friday afternoon, removes the monolith's code path the same day, and runs the contract migration (dropping the old columns) in the same deployment.
Fix: expand and contract are separate deployments separated by a rollback window. The old code path stays alive and health checked during the window. The contract migration runs only after the window closes, in a separate deployment, after verifying no code is writing to the old structure.

Pitfall 4: The façade that becomes a fat gateway
The tell: three months into the migration, the façade contains routing logic based on user tier, A/B test cohort, and request payload. It calls three services to assemble a response before returning it. The team calls it an "orchestrating gateway."
Fix: the façade's only job is to forward and reroute. Aggregation logic belongs in a Backend for Frontend (BFF) layer that is explicitly a product component, not in the routing infrastructure. When you notice business logic accumulating in the façade, extract it into its own service immediately.

Pitfall 5: Over extraction into a distributed monolith
The tell: the system has been fully extracted from the original monolith. There are forty services. No service can deploy without coordinating with three others. Services share a database by giving each other direct connection strings "temporarily." The on call rotation is a nightmare because no single engineer can trace a request end to end.
Fix: re apply the organizational pressure test at each extraction decision. The distributed monolith is what you get when you apply the strangler fig pattern without stopping at the right point. Services that have no reason to deploy independently should not exist independently.

Pitfall 6: Migrating without the observability to verify
The tell: the parallel run has been running for a week. The team asks "are the results matching?" and nobody knows, because the shadow responses are being logged to a bucket that nobody has queried. The team decides to cut over based on confidence, not data.
Fix: observability is a prerequisite to the parallel run, not a follow up task. Before you run shadow traffic, you need a dashboard showing divergence rate, error rate, and latency distribution for both paths. Cutover is a data driven decision, not a confidence vote.

Terms used.
Strangler fig pattern: A migration technique in which a new system is grown around an existing one, taking over its functions incrementally and in parallel, until the original can be decommissioned without downtime.
Big bang rewrite: A migration strategy in which the existing system is replaced entirely by a new system built in parallel, with a single hard cutover event. Defers all risk to the end and suffers from the moving target problem.
Façade: A routing layer placed in front of the monolith that initially passes all traffic through unchanged, providing the seam through which traffic is later rerouted to new services as they come online.
Modular monolith: A single deployable unit whose internal code is organized into well defined modules with clear interfaces, achieving high cohesion without the operational tax of distribution.
Distributed monolith: A system that has been split into multiple deployed services but retains tight coupling through shared databases, synchronous chains, or coordinated deploys, gaining the operational tax of distribution without the independence.
Expand contract migration: A two phase schema migration strategy. In the expand phase, new structures are added alongside old ones and both are written simultaneously. In the contract phase, after new code is verified, old structures are removed. Preserves rollback at every step.
Parallel run: A verification technique in which both the old and new systems process the same input simultaneously, with only the old system's output served to users. Results are compared to verify equivalence before committing to cutover.
Shadow read: A specific parallel run technique where read traffic is duplicated and sent to both the old and new paths; the new path's response is logged for comparison but not served to the user.
Feature flag: A runtime configuration toggle that controls which code path is active for a given request or user cohort. Used in strangler fig migrations to route traffic incrementally to new services and to enable fast rollback.
Rollback: Returning to the previous working state after a deployment or migration step. In a well sequenced strangler fig migration, rollback is possible at every step until the rollback window closes.
Data ownership: The principle that each service has exclusive write authority over its own data, reached by other services only through the owning service's API or published events.
Bounded context: A named, explicitly scoped part of a domain model in which a particular ubiquitous language applies and within which terms have unambiguous meaning. The natural unit of service boundary design.
Ubiquitous language: The shared vocabulary used by both domain experts and engineers to describe a bounded context, embedded in code, schemas, and conversation.
Anticorruption layer: A translation boundary between two bounded contexts that prevents one context's data model or language from leaking into another's, typically implemented as an adapter or mapper at the new service's inbound interface.
Operational tax: The additional complexity, infrastructure, tooling, and failure modes introduced by running code across a network boundary instead of in process.
Conway's Law: The observation that organizations design systems that mirror their own communication structure. Applied to microservices: service boundaries that do not reflect organizational boundaries will be eroded by Conway's Law over time.
Business capability: A bounded, named thing the business does, not a technical component. The preferred unit of service decomposition.
Temporal coupling: A dependency between two services that requires them to be available simultaneously for a request to succeed. Synchronous communication creates temporal coupling; asynchronous communication reduces it.
Transactional outbox: A pattern for reliable event publishing in which events are written to an outbox table in the same local transaction as the business data, then delivered by a separate process, eliminating the dual write problem.
Dual write problem: The impossibility of atomically writing to two separate data stores in a single operation, creating the risk that one write succeeds and the other fails, leaving the stores in an inconsistent state.
Saga: A pattern for coordinating a multi step operation that spans service boundaries, using a sequence of local transactions each with a compensating transaction that can undo its effect if a later step fails.
Compensating transaction: A business level operation that reverses or neutralizes the effect of a previously committed local transaction, used in sagas when a later step in a multi service operation fails.
Change data capture (CDC): A technique for propagating data changes from a source database to other systems by observing the database's write ahead log or change stream, rather than relying on application level dual writes.
API gateway: A single entry point for external traffic that routes requests to internal services and owns cross cutting concerns such as authentication, rate limiting, and TLS termination.
Service mesh: Infrastructure that manages east west (service to service) traffic, providing service discovery, load balancing, mTLS, retries, and observability without application code changes.
Distributed tracing: An observability technique that assigns a unique trace ID to a request at its entry point and propagates it through all services, allowing a complete picture of a request's path and the latency of each hop.
RED method: A metrics framework for services: Rate (requests per second), Errors (error rate), Duration (latency distribution, especially percentiles). Provides the minimum viable signal for service health.
Circuit breaker: A resilience pattern that monitors failures on a dependency and, after a threshold is crossed, stops sending requests to that dependency for a cooling off period, preventing cascading failures.
Bulkhead: A resilience pattern that isolates resources (thread pools, connection pools) used by different dependencies, so that a slow or failed dependency consumes only its allocated resources and does not starve others.
Idempotency: The property of an operation that produces the same result whether applied once or many times. Required for safe retry behavior in at least once delivery systems.
At least once delivery: A message delivery guarantee in which a message will be delivered a minimum of one time but may be delivered more than once. Requires consumers to be idempotent.
Graceful degradation: The ability of a system to continue serving a reduced but useful response when a dependency is unavailable, rather than failing completely.
Domain driven design (DDD): A software design approach that centers the model on the business domain, using techniques such as bounded contexts, ubiquitous language, context maps, and aggregates to align software structure with business structure.

Going deeper.

Read:
Martin Fowler's writing on the strangler fig application pattern (martinfowler.com) is the canonical reference. His patterns catalog also covers the expand contract database migration pattern explicitly.
Sam Newman's Building Microservices (O'Reilly) dedicates a full chapter to migration strategies and sequences them in exactly the data first order described here.
Eric Evans' Domain Driven Design (Addison Wesley) is the foundation for bounded context identification, the skill that determines whether a strangler fig migration produces genuine independence or a distributed monolith.

Practice:
Take any codebase you know well (or a public open source monolith) and fill out the migration dossier for the two most obvious extraction candidates plus one "stays monolith" defense. The discipline of writing the change trigger is especially valuable, it forces you to articulate what would actually justify the operational tax.
Implement an expand contract migration on a personal project database. Add a new column, dual write to both old and new for a sprint, verify parity, then run the cleanup migration. The muscle memory matters.
Run a shadow read experiment: for any query in a side project, run it against two code paths and log the divergence. The instrumentation work alone will teach you more than reading about it.

Bridge (re assess against the rubric):
You have now completed the full ladder. Return to the rubric in rubric.md and re score yourself honestly. The Rung 10 description asks for an observable behavior: can you walk into a room with an existing monolith, assess it against the full framework, produce a coherent migration plan or a coherent defense of the status quo, and defend either position under technical pressure?

If the answer is yes, the ladder has done its job. If parts of the rubric still feel soft, resilience sizing from Rung 7, saga sequencing from Rung 8, observability implementation from Rung 9, return to those lessons. The synthesis only holds if each rung holds.

The mark of the master is not a fully decomposed system. It is a system where every distribution decision is justified, every non decision is documented, and the architecture can be explained to a new engineer in a single conversation.


Part 15. Debug.

Microservices: Debugging at Staff Level.
In a distributed system the bug is rarely in a service, it lives in the space between them: a timeout that never fired, an event that never arrived, a copy that went stale. Debug the boundaries, not the boxes.

The monolith debugging instinct, set a breakpoint, read the stack trace, watch the variable, mostly fails here, and understanding why is the whole game. When you split one process into many, you didn't just distribute the code; you distributed the failure. There is no single stack trace that spans a request's journey, no single clock all the machines agree on, no transaction that rolls the whole thing back. The operational tax is paid most painfully at debug time. This playbook is about the moves a staff engineer makes when a distributed system misbehaves, and, just as important, when to stop debugging and stabilize.

How this layer fails.

Distributed systems don't fail like programs; they fail like ecosystems. The characteristic failure modes of this domain:
Partial failure. The defining reality: at any instant some dependencies are down or slow while the rest are healthy. The system is never cleanly "up" or "down", it's degraded in a specific place, and your job is to find which place before the degradation spreads.
"Slow, not down." The most dangerous state, because it defeats your instincts. A dead dependency fails fast, trips breakers, and screams in your error rate. A slow one sails past health checks, holds every caller's thread hostage, and drains capacity upstream silently until queues fill and the whole system tips. You will chase the service that fell over when the real culprit is the one that got slow and took everyone's threads.
Cascading failure / retry storms. One struggling dependency, plus aggressive retries with no budget, becomes a self inflicted denial of service, every caller hammers the wounded service, guaranteeing it never recovers. The symptom is everything red at once, which hides the one thing that started it.
Eventual consistency lag surfacing as "wrong data." A user updates their address, the order still ships to the old one, and nothing errored anywhere. A local replica fed by events is stale, or an event is delayed, or the consumer is lagging. It reads like a data corruption bug; it's a timing bug.
The dual write divergence. A service committed its state but the event never fired (or fired without the commit). Now two services disagree about reality and both think they're right, the order exists but inventory was never reserved, forever, with no error in any log.
Duplicate / out of order delivery. At least once delivery means the payment got charged twice, or the "cancel" arrived before the "create." A non idempotent consumer turns the broker's honest guarantee into a data bug.
Poison messages and stuck queues. One malformed message a consumer can't process blocks the partition behind it or loops forever on redelivery, and a queue that should drain instead grows without bound, throughput quietly goes to zero while every service reports "healthy."
Topology drift. An instance moved, DNS is stale, a registry entry points at a dead host, the "topology changes" fallacy made concrete, and calls fail or hang against ghosts.

The triage sequence, the first fifteen minutes.

Order matters, and the reasoning behind the order is the skill. You move from is there a problem and where down to this exact request down to the local detail, never the reverse.
Metrics first, at p99, to establish scope. Is error rate up, latency up, or both? One service or many? A single glance at RED dashboards tells you whether you're chasing an error (fast, obvious) or a latency problem (the tail is climbing but errors are flat, that's "slow, not down," and it's more urgent than it looks). This answers how big and roughly where in seconds, before you've formed a single theory. Resist every urge to open a log file yet.
The dependency map, for blast radius and origin. If many services are red, the map tells you which one went red first in call order, that's your source, and which are downstream bystanders reporting symptoms. This is the step that stops you from debugging the five innocent services and missing the one guilty one. If the map isn't lit by live telemetry, correlate the start times of the anomalies across services: the earliest one is usually the origin.
A trace of one representative bad request. Now, and only now, you go from aggregate to individual. Pull a slow or errored request and read the waterfall for the longest span or the error tagged span. This converts "the system is slow" into "the call from order to inventory is spending 4 seconds, and it's retrying three times." You now have a specific hop to interrogate.
Logs of the guilty service, joined by correlation ID. Last, not first. The trace named the service and the request; now you read that service's structured logs for that trace ID to get the local why, the exception, the pool exhausted message, the branch it took. You've spent your attention where the evidence pointed instead of grepping ten services blind.

The reason this order is non negotiable: in a distributed system the aggregate view is the only thing that tells you where to point the expensive tools. Start with logs and you're reading a diary from a random machine hoping it's the right one. Start with metrics and the system tells you where to look.

Localizing the fault.

Distributed debugging is a search space bisection problem, and the domain gives you specific cuts:
Cut the call chain in half with a trace. A fan out across six services is six places the time could go. The trace waterfall collapses that instantly, the one long span is the bisection. Don't reason about the chain; read it.
Caller side vs callee side: split at the wire. The single sharpest cut in this domain. Compare the caller's outbound latency for a dependency against that dependency's inbound latency for the same call. If they match, the problem is inside the callee, go deeper there. If the caller sees 4 seconds and the callee sees 40ms, the problem is between them: the network, the connection pool, the queue, the mesh sidecar. This one comparison eliminates half the system in a single look, and it's the check most people skip.
Edge vs internal. Is the failure on north south traffic (client becomes gateway becomes system) or east west (service becomes service)? Reproduce against the internal service directly, bypassing the gateway. If it's fine internally, your bug is in the gateway or its cross cutting concerns, auth, rate limiting, routing, not the service.
Sync vs async: split at the broker. For a "data is wrong / action didn't happen" bug, determine whether the event was published and whether it was consumed. Check the producer's outbox/publish log and the consumer's offset/lag. This cuts the problem cleanly into "the message was never sent" (a producer/dual write bug) versus "the message was sent but not processed" (a consumer/lag/poison bug), two completely different investigations you must not conflate.
One instance or all of them? Pin the failing requests to instances. If one pod is bad and its siblings are fine, you have a local problem, a bad host, a memory leak, a stuck event loop, and the fix is to drain that instance, not debug the code. If all instances are equally bad, it's the code, the config, or a shared downstream.

The hard bugs.

These are the nightmares that define the domain. Each needs a specific cornering technique.

The stale replica ghost (eventual consistency heisenbug). Data is "wrong" but nothing errored, and it fixes itself if you look a few seconds later, which is exactly what makes it maddening and what makes people call it flaky. A local replica is lagging behind the events that feed it. Cornering it: stop treating it as corruption. Measure consumer lag on the feeding event stream and compare the replica's last applied event timestamp to the source's latest. If the lag spikes match the "wrong data" reports, you've found it, the bug is the lag, and the fix is either reducing it, reading through to the source for that field, or designing the UX to not lie about freshness. Trying to "fix the data" is chasing a symptom that heals on its own.

The dual write divergence. Two services permanently disagree, an order exists that inventory never reserved, with no error anywhere, because the crash happened between the local commit and the event publish. Cornering it: you can't find this in real time; you find it with a reconciliation query that compares the two services' views and surfaces the mismatches. Then you trace one mismatched entity back and find the gap, a commit with no corresponding outbox row, or an outbox row that never relayed. The permanent fix is the transactional outbox; the immediate move is reconciliation to quantify the damage and repair the diverged records.

The retry storm / cascading collapse. Everything goes red within seconds and it's impossible to tell what started it because the symptom is total. Cornering it: find the first thing to turn red, the earliest anomaly timestamp on the dependency map or in the metrics, because everything after it is amplification, not cause. Look at retry counts climbing across many callers against one dependency; that pattern is the storm. The insidious part is that the originating dependency may have recovered already and the storm is now self sustaining on retries alone. Cornering it in the moment usually means shedding load, shorten timeouts, pull the retry budget, shed traffic, to let the wounded service breathe, then root cause the original trigger afterward.

The duplicate processing bug (at least once bites). A charge happened twice, or a side effect fired twice, intermittently and unreproducibly. Cornering it: this is almost always a non idempotent consumer meeting a redelivery. Look for the same message ID or business key processed more than once in the consumer's logs. The fix isn't "make delivery exactly once" (you can't), it's a dedup key so the second processing is a no op. Reproduce it deliberately by redelivering a message in a test and watching whether the second delivery double acts.

The poison message / stuck partition. Throughput on one queue silently drops to zero while every service reports healthy, and a backlog grows. Cornering it: one message the consumer can't handle is either looping on redelivery or blocking everything behind it in an ordered partition. Find the consumer's oldest un acked message and inspect it, the poison is at the head of the line. The fix is a dead letter path so the bad message steps aside; the lesson is that "all services healthy" and "the system is working" are different claims, and only queue depth / consumer lag distinguishes them.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The service that fell over is the problem." Usually it's the victim, not the culprit. The service that crashed often did so because an upstream slow dependency held its threads until it collapsed. Debug the one that got slow first, not the one that died loudest.
"Errors are flat, so we're fine." The "slow, not down" trap. Rising p99 with flat error rate is a system about to cascade, and an error rate only dashboard will show green until the moment queues fill and everything fails at once. Latency is the leading indicator; errors are the lagging one.
"The data is corrupted." Far more often it's eventual consistency lag or a stale replica, a timing problem that heals itself, not corruption. Reaching for a data repair script treats a symptom that would have resolved on its own and masks the real lag.
"The callee is slow", when the callee's own metrics say it's fast. If the caller sees seconds and the callee sees milliseconds, the callee is innocent; the time is on the wire, in the pool, or in the queue. People burn hours profiling a service that was never slow.
"It's a network problem." Sometimes. But "network" is where investigations go to die because it's unfalsifiable hand waving. Force it to be specific with the caller vs callee latency split: prove the time is between the services before you blame the network, or you'll escalate to the platform team and be sent right back.
"Retries will fix the flakiness." Retries cause the next outage as often as they mask the last one. A retry without a budget and a backoff with jitter is a storm generator, and adding retries to paper over an intermittent failure is how a hiccup becomes a self inflicted DoS.

When to stop debugging.

The senior judgment that separates a staff engineer from a very good debugger: root cause is not the goal during an incident, recovery is. You stop root causing and start stabilizing when the failure is ongoing and user facing and you have a mitigation in hand, because every minute spent understanding why is a minute users stay broken.

The triggers to switch from investigate to mitigate:
The blast radius is growing (a cascade in progress), shed load and shorten timeouts now, understand later.
A recent deploy correlates with the onset, roll back first, diagnose the rolled back build in calm. The expand contract and feature flag discipline from Rung 10 exists precisely so this rollback is safe and boring.
You have a mitigation (fail over, disable the feature flag, drain the bad instance, open the breaker manually) that stops the bleeding without needing to understand the cause, take it.

But mitigation is not amnesia, and the staff move is preserving evidence while you stabilize. Before you roll back or restart the wedged instance, capture what dies with it: pull the traces of failing requests, snapshot the current metrics window, grab the logs and any thread/heap dump from the instance you're about to kill, note the queue depths and consumer lag, and screenshot the dependency map at peak. A restart that clears the wedged process also clears the only copy of the evidence, the classic loss is killing the pod that would have told you why, and never being able to reproduce it. Restart the second instance for recovery; freeze the first for forensics if you possibly can. Then stabilize, and root cause from the evidence in the blameless review, where the goal shifts back from recover to understand and prevent.

The whole discipline in one line: find where fast (metrics becomes map becomes trace becomes logs), decide mitigate or continue honestly, and never let a restart destroy the evidence that explains the next incident.

See also./tools.md, the instrument panel these moves depend on: tracing, RED metrics, dependency maps, mesh telemetry./concepts.md, the ladder these failures map back to: partial failure, dual write, eventual consistency, the operational tax./distributed systems/ index.md, the deeper theory beneath these failure modes./resilience failure handling/ index.md, the patterns (timeouts, breakers, bulkheads) that prevent what this playbook debugs./incident response/ index.md, the mitigate first, preserve evidence discipline as a practice in its own right


Part 16. Tools.

Microservices: Tools.
The staff engineer's instrument panel for a system that runs across many processes, because in a distributed system, no single machine's logs hold the answer, and the incident is not the time to start instrumenting.

In a monolith, your debugger and a stack trace are usually enough, the whole story lives in one process. The moment you split into services, that story fragments across N machines, and the tools that matter change completely. The instruments here are not "nice to have observability." They are the only way you can answer basic questions, where did this request go, which hop was slow, why did the order never ship, because the operational tax you pay at every boundary is precisely the loss of the free, in process observability you used to take for granted. This page is about the panel you watch and the moves a staff engineer actually makes with it.

The toolbox at a glance.

Core tools, deeply.

Distributed tracing.

What it is. A trace stitches one request's journey across every service into a single connected timeline. Each hop is a span with a start, a duration, and a parent; a shared trace context is propagated from the edge inward so the gateway, the order service, the inventory service, and the payment call all report spans under one trace ID. The result is a waterfall you can read top to bottom.

How a staff engineer actually uses it. Not "turn on tracing and browse." You sample aggressively but keep tail based retention for the requests that matter, the slow ones and the errored ones, because the 99th percentile request is the one you'll be paged about, and head based sampling throws it away. You go straight to a trace for a specific bad request (pulled from a customer complaint, a log line, or a metric anomaly) and read the waterfall for the longest span or the span that carries an error tag. In a fan out, you look for the span that's serial when it should have been parallel, or the one downstream call that's quietly retrying three times inside its parent.

One power move. Attach business meaningful attributes to spans, order ID, tenant, endpoint, "cache hit/miss", so a trace search can answer "show me every slow request for this one enterprise customer" instead of "show me slow requests." That turns tracing from a latency tool into a targeted forensics tool.

Blind spot. Tracing tells you where time went, never why. A span that took 900ms tells you the hop was slow; it does not tell you the GC paused, the connection pool was exhausted, or a lock was contended. And an un instrumented hop is invisible, the trace shows a gap you'll mistake for the caller being slow. Tracing also can't see the request that never started because the caller's circuit breaker was already open.

Metrics and the RED dashboard.

What it is. Aggregate time series counters and histograms per service. The house framing from Rung 9 is RED, Rate, Errors, Duration, the three numbers that tell you a service's health at a glance.

How a staff engineer actually uses it. You watch percentiles, never averages. The average hides the tail, and the tail is what users feel and what propagates backpressure upstream as one slow dependency fills every caller's queues. p50 tells you the typical experience; p99 and p99.9 tell you whether you're about to cascade. You watch duration as a distribution over time, so a widening gap between p50 and p99 warns you of the "slow, not down" failure long before an error rate alert would fire. You alert on symptoms users feel (error rate, latency SLO burn) rather than causes (CPU), because the causes are many and the symptoms are few.

One power move. Put the client's view of a dependency next to the dependency's own view on one board. When the payment service reports p99 of 40ms but the order service's outbound call to payment reports p99 of 4 seconds, the gap is the network, the connection pool, or the queue, and you've localized the fault to the wire in one glance instead of an afternoon.

Blind spot. Metrics are aggregates; they can tell you that 2% of requests error but never which request or why this one. You cannot drill from a spiked counter to a single failing call, for that you need a trace or a log. Metrics also lie by omission: a cardinality you didn't think to label (per tenant, per endpoint) simply isn't there when you need it at 3am.

Structured logs.

What it is. Log lines emitted as machine parseable records (key/value fields), not free text prose, every line carrying the correlation/trace ID so it can be joined to a request's journey.

How a staff engineer actually uses it. Logs are the tool of last resort in a distributed latency problem, not the first, you don't grep ten services for a slow request a trace would show in seconds. You reach for logs once tracing or metrics have already pointed you at a service, and you want the local detail the span didn't carry: the exact exception, the SQL that ran, the branch taken. The discipline is deciding in advance what belongs in a log (a discrete, high value event with rich local fields) versus a trace (the shape and timing of the request path) versus a metric (anything you'll want to count or graph).

One power move. Log the decision, not just the outcome, "circuit breaker for payments OPEN, tripped at 51% error over 30s window, will half open in 20s." A log line that records why the system chose to do something collapses a future debugging session, because the hardest distributed bugs are about which branch the system took under load, and that reasoning is otherwise gone forever.

Blind spot. Logs are per service and per instance; without a correlation ID they are ten disconnected diaries with no shared timeline, and reconstructing a fan out from them by hand is exactly the misery tracing exists to prevent. Log volume also explodes under incident load, the moment you most need them, they're the most expensive and the slowest to search.

Service dependency map and topology view.

What it is. A graph of who calls whom, ideally generated from live trace/mesh data rather than a stale wiki diagram, showing traffic and error rates on the edges.

How a staff engineer actually uses it. For blast radius reasoning. When payments starts erroring, the map tells you instantly which services sit downstream and are about to feel it, and which upstream callers are the real origin of a cascade versus innocent bystanders reporting symptoms. It's also the fastest way to catch the distributed monolith smell in the wild: a single user action that lights up a synchronous chain through five services means the boundary is wrong, and the map shows that chain as a straight line where you expected a star.

One power move. Overlay error and latency on the edges and watch the map during an incident, the edge that turns red first is your source, and everything red after it in call order is downstream noise. That single visual reorders your whole investigation.

Blind spot. A live map shows synchronous call edges beautifully and asynchronous (event/queue) coupling terribly, the order service and the service that reacts to OrderPlaced look unrelated on the graph even though they're deeply coupled through the broker. For event driven paths, the map will lull you into thinking two services are independent when they aren't.

Service mesh and sidecar telemetry.

What it is. A layer (typically a sidecar proxy beside each service) that carries east west traffic and reports on it, retries, timeouts, connection state, mTLS, per route latency, from outside your application code.

How a staff engineer actually uses it. To see the things application metrics structurally cannot: whether the proxy is retrying under you, whether mutual TLS handshakes are failing, whether load is actually balancing across instances or piling onto one. When app level metrics say "the call succeeded in 20ms" but the user waited two seconds, the mesh often holds the missing time, queued in the proxy, or spent on connection setup. It's also where you enforce timeouts and retry budgets uniformly rather than trusting every service to implement Rung 7 resilience correctly by hand.

One power move. Read retry and timeout behavior from the mesh to catch a retry storm forming, when the mesh shows outbound retries climbing across many callers against one struggling dependency, you're watching a self inflicted denial of service assemble itself, and you can pull the retry budget before it completes.

Blind spot. The mesh sees the envelope, never the contents, it knows a call to took 4 seconds and returned 200, but not that the response body said "insufficient funds" in a field your business logic cares about. It also adds its own latency and its own failure modes; a sick sidecar looks exactly like a sick dependency until you think to check.

Health checks: liveness vs readiness.

What it is. Two distinct signals the platform treats differently. Liveness answers "is this process wedged and in need of a restart?" Readiness answers "is it ready to receive traffic right now?"

How a staff engineer actually uses it. You keep them separate and honest, because conflating them causes two opposite disasters. A liveness check that fails on a slow dependency restart loops a perfectly healthy process (it wasn't wedged, its database was slow), amplifying an outage. A readiness check that returns healthy before caches are warm and connections are pooled sends traffic to a cold instance that promptly times out. The staff move is: liveness checks only truly local wedged ness (can the event loop respond at all), while readiness reflects "can I actually serve", and readiness is what you flip to drain an instance gracefully before a deploy.

One power move. Make readiness dependency aware but shallow, fail readiness when a hard dependency is unreachable so the platform stops routing to you, but never make liveness depend on anything remote, so a downstream blip can never trigger a restart storm across your whole fleet.

Blind spot. A health check reports the instance's opinion of itself at one instant; it says nothing about tail latency, correctness, or a slow leak. An instance can pass every health check while serving 5% of requests wrong or drifting toward an out of memory death ten minutes out.

Load and chaos testing.

What it is. Deliberately applying production shaped load, and deliberately breaking dependencies (killing an instance, injecting latency, dropping a broker), to observe behavior before reality does it for you.

How a staff engineer actually uses it. To prove the resilience spec from Rung 7 rather than believe it. Anyone can write "timeout: 2s, circuit breaker trips at 50%." The staff engineer injects 3 seconds of latency into that dependency in a controlled test and watches whether the timeout actually fires, whether the breaker actually trips, whether the bulkhead actually contains the damage, or whether threads pile up and the whole service sinks. The most valuable chaos experiment is injecting slowness, not failure, because "slow, not down" is the failure mode that sails past naive health checks and is the one nobody's design survives by accident.

One power move. Run the load test at the edge and watch a trace of a single request while the system is saturated, the waterfall under load looks nothing like the waterfall at rest, and the hop that becomes the bottleneck at 10x traffic is almost never the one you'd have guessed at 1x.

Blind spot. A test harness generates the load you thought to model. It cannot produce the real correlation of traffic, the specific cache cold cutover, or the thundering herd retry pattern that a real incident brings. Passing chaos tests proves the failures you imagined are handled; it says nothing about the one you didn't.

Choosing under pressure.

The instinct to "check the logs" is a monolith reflex and it will cost you twenty minutes in a distributed system. Match the tool to the question:
"A specific request was slow or failed" becomes trace first. One request, one waterfall, one slow or red span. Logs only after the trace names the service.
"Is something wrong right now, or is this noise?" becomes RED metrics first, at p99. If the tail is climbing but errors are flat, you have a "slow, not down" problem forming, go to traces for the offending hop before it cascades.
"Service X is erroring, what else is about to break?" becomes dependency map first, for blast radius, then metrics on the downstream services to confirm the spread and find the upstream origin.
"The call succeeds but the user waited forever" becomes compare the caller's outbound metric to the callee's inbound metric; the gap is the wire. Then the mesh/sidecar telemetry for the connection or retry detail the app can't see.

The through line: in a distributed system you move from the aggregate (metrics: is there a problem, and roughly where) to the individual (trace: this exact request's path) to the local detail (logs: what happened inside the guilty service). Reaching for logs first inverts that and drowns you.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation. Every tool above is worthless if it wasn't wired in before the pager went off. What you configure in calm:
Propagate trace context from day one, at the edge. If the gateway doesn't inject a trace/correlation ID and every service doesn't forward it, you have ten disconnected log piles the day you need one timeline. This is the single highest leverage thing to get right, and it's nearly impossible to retrofit under fire.
Instrument RED per service with percentiles, and label the cardinality you'll want at 3am, per endpoint, per tenant, per dependency. You cannot add a label retroactively to data that was never recorded, and "we can't slice by customer" is the sentence you'll say during the incident where it mattered most.
Emit structured logs with the correlation ID on every line, and decide the log/trace/metric split deliberately, so the local detail is joinable to the request and you're not paying to log things you'll only ever count.
Separate liveness from readiness before your first real deploy, and make readiness the thing that drains an instance, so rollout and rollback (the Rung 10 safety net) don't send traffic to cold or dying pods.
Stand up the dependency map from live telemetry, not a wiki drawing, because the diagram in Confluence is wrong within a month and the one thing you need during a cascade is an accurate picture of who feeds whom.
Wire timeouts, retry budgets, and circuit breakers as defaults (ideally at the mesh) rather than per team folklore, and rehearse a dependency failure with a chaos test so the first time you watch your breaker trip is not in production.

The reasoning under all of it: observability and resilience are properties you engineer back in after distribution took them away. They are not emergent. The team that instruments in calm debugs in minutes; the team that instruments in the incident is still guessing an hour later.

See the debugging playbook./debug.md, for how you actually use this panel when a request is on fire.


Part 17. Dictionary.

Microservices, Service Boundaries & Inter Service Communication, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English, roughly alphabetical.
Anticorruption layer: A translation layer a service places between itself and an external system (or another bounded context) whose model it does not want to pollute its own. It converts the foreign model's concepts into the service's own ubiquitous language, acting as a protective membrane.
API gateway: A single entry point that sits in front of all services and handles requests arriving from outside the system (north south traffic). It owns cross cutting concerns such as authentication, TLS termination, rate limiting, and request routing so that individual services don't each have to re implement them.
At least once delivery: A message delivery guarantee where the broker ensures every message reaches its consumer but may deliver it more than once if an acknowledgement is lost. Consumers must be idempotent to handle duplicate deliveries safely.
At most once delivery: A message delivery guarantee where the broker fires and forgets, the message is delivered zero or one times, never retried on failure. Appropriate when losing an occasional message is acceptable and duplicates are more harmful than losses.
Asynchronous communication: A communication style in which the caller sends a message (to a queue or event stream) and continues without waiting for a response. Removes temporal coupling and improves resilience at the cost of eventual consistency and added complexity around ordering and error handling.
Backend for frontend (BFF): A specialised API gateway built for one specific client type (mobile app, web app, third party partner). Rather than one generic gateway serving all clients, each BFF shapes responses and aggregates calls to fit exactly what its client needs.
Backpressure: A mechanism by which a downstream consumer signals to an upstream producer that it cannot keep up, slowing or pausing the inflow of work. Without backpressure, a fast producer can overwhelm a slow consumer, filling queues until the system fails.
Big bang rewrite: Replacing an entire legacy system in one large cutover rather than incrementally. Widely considered high risk because the old system continues to evolve while the rewrite is in progress, and there is no safe rollback path once the switch is thrown.
Bounded context: A named boundary within a domain model in which a particular ubiquitous language is consistent and precise. The same word ("Order") can mean different things in different bounded contexts; the boundary is where the meaning changes.
Bulkhead: A resilience pattern, named after the watertight compartments in a ship's hull, that isolates pools of resources (threads, connections) per downstream dependency. A slow or failing dependency exhausts only its own pool rather than starving the entire service.
Business capability: A stable, technology agnostic description of something the organisation can do, "process a payment," "manage inventory," "send notifications." Business capabilities change more slowly than organisational structures and are a reliable axis for slicing service boundaries.
Cascading failure: A failure mode in which one slow or unavailable service causes its callers to block, exhausting their thread pools, which then makes them unavailable to their callers, and so on up the call chain until a large portion of the system is down.
Change data capture (CDC): A technique that reads a database's internal transaction log (e.g., Postgres WAL) to detect every row level insert, update, or delete and publishes those changes as events to downstream consumers. Allows the transactional outbox pattern to be implemented without polling, and is the reliable mechanism for keeping derived data stores in sync.
Choreography: A saga coordination style in which each service listens for events and decides what to do next, with no central controller. The overall workflow emerges from the chain of reactions; it is loosely coupled but harder to visualise holistically.
Circuit breaker: A resilience wrapper that tracks failure rates for calls to a dependency and, once a threshold is exceeded, "opens" to stop sending requests for a cool down period. This gives the failing dependency time to recover and prevents the caller from wasting resources on calls it knows will fail.
Client side load balancing: A load balancing approach in which the calling service itself holds a list of available instances (from a service registry) and chooses which instance to send each request to. Removes the need for a dedicated load balancer hop on every east west call.
Cohesion: The degree to which the responsibilities inside a service belong together, how related and focused its code and data are. High cohesion means a service does one thing well; low cohesion means it is a grab bag of unrelated concerns that should probably be split.
Command: A message that tells another service to do something specific, it carries intent and expects an outcome. Unlike an event, a command is addressed to a specific recipient and implies a request for action, not a notification that something has happened.
Compensating transaction: A business level action that semantically reverses a previously completed step in a saga when a later step fails. Because the earlier step's database transaction is already committed, you cannot roll it back, you instead execute a new operation that undoes its business effect (e.g., issue a refund to reverse a charge).
Context map: A diagram or document that shows all the bounded contexts in a system, their relationships, and the integration patterns used between them (shared kernel, anticorruption layer, customer supplier, etc.). It makes inter team dependencies explicit.
Conway's Law: The observation that system designs tend to mirror the communication structures of the organisations that build them. Teams building microservices should therefore be organised around business capabilities (the "Inverse Conway Maneuver"), so that the resulting team communication boundaries align with desired service boundaries.
Correlation ID: A unique identifier attached to a request at its entry point and propagated through every service call that request triggers. It links all the logs, spans, and events for one logical operation together, making distributed debugging possible.
Coupling: The degree to which one service depends on the internals of another. Low coupling means services can be deployed, changed, and scaled independently; high coupling means changing one service risks breaking another.
Cross cutting concern: A behaviour needed by many services, authentication, logging, tracing, rate limiting, TLS, that is unrelated to any service's own business logic. These are best handled once, at the API gateway or service mesh, rather than duplicated across every service.
Cross service JOIN: Combining data from two services' data stores in a single query. In a microservices architecture this is forbidden at the database layer; services must either denormalise data, materialise views via events, or accept that some queries require multiple API calls followed by application level assembly.
Data duplication: Intentionally storing a copy of data in a service that does not own it, so that service can answer queries without calling across a boundary. Accepted as a necessary trade off in microservices; consistency is maintained through events rather than shared tables.
Data ownership: The principle that exactly one service is the authoritative source of truth for a given piece of data. All other services that need that data read it via the owning service's API or a published event, never by reaching into its database directly.
Database per service: The pattern where each service has its own private data store, inaccessible to other services. This enforces data ownership, allows each service to choose the best storage technology for its needs, and prevents tight deployment coupling through a shared schema.
Denormalization: Storing redundant or pre joined copies of data to make reads faster or to avoid cross service calls. Accepted practice in microservices and event sourced systems, where normalisation would require joins across service boundaries.
Distributed monolith: A system deployed as multiple separate processes that are nonetheless so tightly coupled, through a shared database, synchronous chains, or shared libraries with business logic, that they must be deployed together and fail together. The worst of both worlds: the operational complexity of microservices with none of the independence.
Distributed tracing: A technique for following a single request across multiple services by propagating trace context (trace ID and span IDs) in every inter service call. A tracing backend assembles the individual spans into a waterfall view, revealing exactly where time is spent and where failures occur.
Distributed transaction: A transaction that spans multiple services or databases and must be atomic across all of them. Classical mechanisms (two phase commit) are available but introduce blocking and failure modes that make them impractical in most microservices architectures; sagas are the preferred alternative.
Domain driven design (DDD): A software design approach that centres the domain model and the language of domain experts as the primary drivers of design decisions. It introduces concepts such as bounded contexts, ubiquitous language, aggregates, and context maps, which directly inform how microservice boundaries should be drawn.
Dual write problem: The problem of needing to update two separate systems (e.g., a database and a message queue) atomically, without a distributed transaction. If the first write succeeds and the second fails, the two systems are inconsistent. The transactional outbox pattern is the standard solution.
East west traffic: Service to service communication within the system's internal network. As opposed to north south traffic (external client to gateway), east west calls are typically higher volume, lower latency, and handled by service meshes or internal load balancers.
Eight fallacies of distributed computing: A classic list of assumptions that programmers new to distributed systems falsely make: the network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology doesn't change; there is one administrator; transport cost is zero; the network is homogeneous. Each fallacy represents a real failure mode that synchronous microservice calls must plan for.
Event: A message that records something that has already happened, a fact about the past ("OrderPlaced," "PaymentFailed"). Events are broadcast to any interested subscriber; unlike commands, they do not tell a specific service what to do and do not presume a particular receiver.
Event stream: An ordered, durable, append only log of events (as in Apache Kafka or a similar log structured broker) that consumers can read from any offset. Unlike a queue, events are not removed after consumption, allowing multiple independent consumers to process the same event at their own pace.
Exactly once delivery: A guarantee that a message is delivered and processed precisely once. True exactly once semantics are extremely hard and expensive to achieve end to end in distributed systems; most practical systems aim for at least once delivery combined with idempotent consumers.
Expand contract migration: A safe schema or API migration strategy: first expand (add the new field/endpoint alongside the old), wait until all consumers have migrated to the new version, then contract (remove the old). Avoids breaking changes by ensuring backward compatibility during the transition period.
Exponential backoff: A retry strategy where the wait time between successive attempts grows multiplicatively (e.g., 1 s, 2 s, 4 s, 8 s). This reduces load on a struggling downstream service by spacing out retries rather than hammering it continuously.
Façade: In the strangler fig pattern, a routing layer placed in front of the legacy system that intercepts calls and progressively redirects them to the new implementation as features are extracted. The façade hides the migration from clients, giving them a stable interface throughout.
Fallback: A degraded but acceptable response returned when a service call fails or a circuit breaker is open. A fallback might be a cached result, a default value, or a simplified response, anything that keeps the calling service functional rather than failing entirely.
Feature flag: A configuration switch that enables or disables a behaviour at runtime without a code deployment. Used in migrations and parallel runs to route a percentage of traffic to a new implementation, enabling gradual rollout and instant rollback if problems arise.
Graceful degradation: The ability of a service to return a reduced but still useful response when a dependency is unavailable, rather than failing entirely. For example, a product page that omits live reviews rather than returning a 500 when the reviews service is down.
gRPC: A high performance, binary, contract first RPC framework that uses Protocol Buffers for serialisation and HTTP/2 for transport. Offers strong typing, generated client code, bidirectional streaming, and lower overhead than JSON/REST, commonly used for east west synchronous calls between services.
Health check: An endpoint (or probe) that a service exposes so that infrastructure (a load balancer, Kubernetes) can determine whether the service instance is alive and ready to serve traffic. Typically returns a simple status code and, optionally, diagnostic information.
Idempotency: The property of an operation that can be applied multiple times without changing the outcome beyond the first application. An idempotent consumer can safely receive the same message more than once (as happens with at least once delivery) without producing duplicate side effects.
Idempotency key: A unique identifier (usually provided by the caller) that a service stores so it can detect and deduplicate repeated requests. On receiving a request whose key it has already processed, the service returns the original result without re executing the operation.
Independently deployable: The ability to release a new version of one service into production without coordinating a simultaneous deployment of any other service. This is the defining property of a true microservice; if services must be deployed together, a coupling problem exists.
Jitter: Random noise added to retry delays or circuit breaker timeouts to prevent multiple clients from retrying in lockstep, which would recreate the original spike of traffic. Typically implemented as a random fraction of the computed backoff delay.
Liveness probe: An infrastructure check that answers "Is this process still alive?" A failing liveness probe causes the orchestrator (e.g., Kubernetes) to kill and restart the container. Contrasted with readiness: a process can be live but not yet ready to serve traffic.
Logs: Timestamped, human readable (or structured) records of discrete events emitted by a service. The oldest form of observability; in a distributed system, logs must carry correlation IDs to be useful across service boundaries.
Message ordering: The guarantee (or lack thereof) that messages are delivered to consumers in the order they were produced. Total ordering across all partitions is expensive; most brokers offer ordering within a partition or key. Services that require strict ordering must design their partitioning strategy carefully.
Message queue: A durable buffer between a producer and one or more consumers. Messages are placed on the queue by the producer and pulled off by a consumer; once consumed, a message is typically removed from the queue (unlike an event stream's log).
Metrics: Numeric measurements collected over time about a service's behaviour, request rates, error counts, durations, queue depths. Metrics are the primary tool for alerting and dashboarding; they answer "is the system healthy right now?"
Microservice: A small, independently deployable service that owns a single business capability and its own data. It communicates with other services over the network, can be deployed, scaled, and replaced independently, and is typically owned end to end by a small team.
Modular monolith: A single deployable unit that is internally structured into well defined modules with clear interfaces and no direct cross module data access. It preserves the simplicity of a monolith while imposing the kind of boundary discipline that makes a later migration to microservices tractable.
Monolith: A single process application in which all components are compiled and deployed together. Not inherently bad, for small teams and early products it is often the right choice, but it becomes a constraint when independent team scaling or deployment velocity is needed.
Network call vs function call: A function call is in process: near zero latency, guaranteed execution, and part of the same transaction. A network call crosses a process boundary: it can be slow, fail silently, time out, or succeed on the remote side but appear to fail on the caller's side. This distinction is the root of nearly all distributed systems complexity.
North south traffic: Traffic flowing between external clients (browsers, mobile apps, third party systems) and the system's edge (API gateway or load balancer). Typically lower volume, higher latency, and subject to stronger authentication and rate limiting policies than east west traffic.
Observability: The degree to which the internal state of a distributed system can be inferred from the outputs it produces, traces, metrics, and logs. A highly observable system lets engineers diagnose a failure without modifying the code or deploying a new version.
Operational tax: The ongoing cost in complexity, deployment pipelines, network configuration, service discovery, distributed tracing, eventual consistency, that every microservice boundary introduces. The benefits must outweigh this tax, which is why small teams should default to a monolith.
Orchestration: A saga coordination style in which a central orchestrator service explicitly tells each participant what to do next and tracks the overall state of the saga. Easier to visualise and debug than choreography, but introduces a new central component that can become a bottleneck or coupling point.
Parallel run: Running the old implementation and the new implementation simultaneously for the same traffic, comparing their outputs. Allows validation of the new implementation under real load before cutting over, and provides a safety net for rollback.
Partial failure: The condition in which some components of a distributed system are functioning while others are not. Unlike an in process crash, a partial failure can leave a system in an ambiguous, degraded state; designing for it explicitly (with timeouts, circuit breakers, fallbacks) is essential.
Percentile latency: Latency measured at a specific percentile of the distribution (e.g., p50, p95, p99) rather than the average. The 99th percentile (p99) represents the experience of the slowest 1% of requests; important because averages hide the long tail.
Publish/subscribe (pub/sub): A messaging pattern in which producers publish events to a topic without knowing who will consume them, and consumers subscribe to topics of interest without knowing who produced the events. Decouples producers from consumers in both time and identity.
Rate limiting: A control mechanism that caps how many requests a client (or service) can make in a given time window, protecting downstream services from being overwhelmed. Typically enforced at the API gateway for inbound traffic.
Read replica: A read only copy of a database that is kept in sync with the primary (usually asynchronously). Used to offload read traffic from the primary, but introduces replication lag, reads from the replica may be slightly stale.
Readiness probe: An infrastructure check that answers "Is this service ready to accept traffic?" A service can be live (passing liveness) but not yet ready, still warming up caches, running migrations, or waiting for dependencies. A failing readiness probe removes the instance from the load balancer without killing it.
Request/response: The synchronous communication pattern where one service sends a request and blocks waiting for a reply. Simple and easy to reason about but introduces temporal coupling, if the responder is slow or down, the caller is directly affected.
REST (Representational State Transfer): An architectural style for distributed systems, typically implemented over HTTP, where resources are addressed by URLs and manipulated with standard HTTP verbs (GET, POST, PUT, DELETE). Widely understood and well supported, but text/JSON payloads are verbose compared to binary alternatives like gRPC.
Retry: Repeating a failed request in the hope that the failure was transient. Retries must be combined with idempotency (to avoid duplicate side effects), exponential backoff (to avoid hammering a struggling service), and jitter (to avoid synchronised retry spikes).
Retry storm: A failure amplification pattern where many clients simultaneously retry failed requests, flooding a recovering service with more traffic than it can handle, preventing it from recovering. Avoided with exponential backoff, jitter, and circuit breakers.
Rollback: Reverting to a previous known good state, either a previous code version, a feature flag toggle, or a compensating transaction in a saga. Safe rollback at each step is a key property of a healthy strangler fig migration.
Saga: A pattern for managing a long running, multi step business process that spans multiple services, using a sequence of local transactions and compensating transactions instead of a single distributed transaction. Sagas can be coordinated via choreography or orchestration.
Server side load balancing: A load balancing approach in which a dedicated infrastructure component (hardware load balancer, cloud load balancer, or a service mesh sidecar) distributes traffic across available instances. The calling service knows only the single address of the load balancer, not the individual instances.
Service boundary: The interface line around a service, what it owns, what it exposes, and what it depends on from outside. Well drawn boundaries produce high cohesion inside and low coupling across; poorly drawn boundaries lead to chatty synchronous chains and hidden data dependencies.
Service discovery: The mechanism by which services find the network addresses of other services at runtime. Because instances start and stop dynamically, addresses cannot be hardcoded; instead, services register themselves and look up their dependencies in a service registry.
Service mesh: An infrastructure layer (typically implemented as sidecar proxies alongside each service instance) that handles east west communication concerns, mTLS, retries, timeouts, circuit breaking, observability, without requiring each service to implement them. The mesh makes service to service policies configurable and observable at the infrastructure level.
Service registry: A directory that tracks the live instances of every service, their addresses, and health status. Services register on startup and deregister on shutdown; discovery clients query the registry to find a healthy instance.
Shadow read: A migration technique where both the old and new data stores are queried for the same read, but only the old store's result is returned to the caller. The new store's result is compared in the background to validate correctness before cutting over.
Shared database trap: The anti pattern of having multiple services read from and write to the same database schema. It creates hidden coupling, changing a table schema can break other services, and deployments must be coordinated, effectively turning a distributed system into a distributed monolith.
Shared kernel: A DDD integration pattern where two bounded contexts agree to share a small, carefully controlled subset of the domain model. Both teams own and co maintain this shared code; it requires close coordination and is appropriate only when the shared model is genuinely stable.
Single point of failure (SPOF): A component whose failure brings down the entire system. SPOFs are eliminated through redundancy (multiple instances), failover, and circuit breakers. An API gateway or centralised service registry that runs as a single instance is a common accidental SPOF.
Span: The unit of work in a distributed trace, a named, timed operation within one service. Spans have a start time, duration, and status, and can be nested (parent span containing child spans). A full trace is a tree of spans across all services that handled a request.
Strangler fig pattern: An incremental migration strategy where new functionality is built as separate services alongside the legacy monolith, and traffic is progressively redirected via a façade as features are extracted. Named after the strangler fig vine, which grows around a host tree and eventually replaces it. The monolith shrinks incrementally rather than being replaced all at once.
Synchronous communication: A communication style in which the caller sends a request and blocks, waiting for a response before continuing. The simplest mental model, but it creates temporal coupling: the caller's availability is tied to the callee's.
Tail latency: The latency at the high end of the distribution, typically p99 or p999. In a system that makes fan out calls (calling multiple services and waiting for all to respond), the overall latency is determined by the slowest call, making tail latency a critical metric.
Temporal coupling: A form of coupling where two services must both be available at the same moment for an operation to succeed. Synchronous (request/response) communication creates temporal coupling; asynchronous messaging breaks it, at the cost of eventual consistency.
Timeout: A maximum duration a caller is willing to wait for a response before giving up and returning an error. Setting timeouts is mandatory for every network call; without them, slow dependencies cause caller threads to block indefinitely, leading to cascading failure.
TLS termination: The process of decrypting inbound TLS (HTTPS) traffic and passing plaintext onward to internal services. Typically performed at the API gateway or load balancer, so that internal east west traffic can use lighter weight mutual TLS (mTLS) via a service mesh, rather than each service managing its own certificates.
Trace context: The set of identifiers (trace ID, parent span ID) propagated in request headers from service to service, enabling a tracing backend to reconstruct the full call tree. W3C Trace Context is a standard format for this propagation.
Transactional outbox: A pattern that solves the dual write problem by writing the event to an "outbox" table in the same database transaction as the business data update. A separate process then reads the outbox and publishes the events to the message broker, guaranteeing that the event is emitted if and only if the database write committed.
Two phase commit (2PC): A classic distributed transaction protocol in which a coordinator asks all participants to prepare (phase one) and then, if all agree, tells them all to commit (phase two). Provides strong atomicity but requires all participants to be available simultaneously and can leave participants blocked if the coordinator fails.
Ubiquitous language: The shared, precise vocabulary agreed upon by the development team and domain experts within a bounded context. Code, conversations, and documentation all use the same terms; when the language drifts from the model, it signals that boundaries may need revisiting.
