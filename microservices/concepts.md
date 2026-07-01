# Microservices — Service Boundaries & Inter-Service Communication

A guided ladder from first principles to architect-level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle — a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it. A theme runs the whole way up: the default is a modular monolith, and every step toward distribution must earn its keep against a real operational tax.

---

## Rung 1 — [Beginner] The Default Is a Monolith

**Cluster: What a microservice is, and why you probably don't want one yet**

A microservice is an independently deployable unit that owns its own data and is reachable only through an API — never by another service reaching into its database. That independence is the entire point: it lets many teams ship on their own schedules without coordinating one giant release. But independence is not free. The moment you split one process into many, every former function call that crosses the new boundary becomes a network call, and a network call can be slow, can fail, can succeed while its response is lost, and runs without the transactional safety net you used to get for free. This is the operational tax. For a new system, a single team, or an unclear domain, the right default is a monolith — and specifically a *modular* monolith, where you enforce clean internal boundaries in code so you keep the option to split later without paying the tax today.

The distributed-monolith trap is the failure that haunts this entire topic: you do the work of splitting into services but keep the services so coupled — sharing a database, calling each other synchronously for every operation, deploying in lockstep — that you pay the full operational tax and receive none of the independence benefit. It is worse than the monolith you started with. Recognizing that microservices solve an *organizational* scaling problem, not a code-quality problem, is the foundational move of this guide.

**Handle:** Write a half-page note contrasting a function call and a network call across four axes — speed, reliability, transactionality, observability — with one concrete sentence per cell on what changes when the call crosses a process boundary. End with two or three sentences naming, in your own words, what microservices actually buy and who should *not* adopt them yet.

---

## Rung 2 — [Beginner] The Operational Tax, Named

**Cluster: The eight fallacies and what you pay at every boundary**

Before you can decide where to put a boundary, you need a visceral sense of what a boundary costs. The classic framing is the eight fallacies of distributed computing — the assumptions that quietly bite you: the network is reliable, latency is zero, bandwidth is infinite, the network is secure, topology doesn't change, there's one administrator, transport cost is zero, the network is homogeneous. Each fallacy predicts a concrete failure: assuming the network is reliable means you forgot a timeout; assuming latency is zero means a chatty service-to-service loop that was instant in-process now takes seconds; assuming topology is stable means hardcoded addresses that break the first time an instance moves.

The practical translation is this: an in-process call is fast, reliable, transactional, and trivially observable; a remote call is none of those by default and you must engineer each property back in. This rung is about internalizing that asymmetry so deeply that "just call the other service" stops sounding free. It also sets up everything above: timeouts and retries (Rung 7) exist because the network isn't reliable; the dual-write problem (Rung 8) exists because you lost transactionality; distributed tracing (Rung 9) exists because you lost observability.

**Handle:** Produce a one-line-per-fallacy table for all eight fallacies of distributed computing. For each, write the fallacy, the concrete failure it predicts in a service-to-service system, and the rung/pattern later in this guide that exists to counter it.

---

## Rung 3 — [Novice] Boundaries From Business Capability

**Cluster: Bounded contexts, cohesion, and the layer-service anti-pattern**

A service boundary is a decision about where to cut, and the worst way to cut is along technical layers — a "data service," a "business-logic service," a "presentation service." That guarantees every feature change touches every service and reintroduces tight coupling with extra network hops. The right cut follows business capability: order management, inventory, billing, notifications — each a slice the business would recognize. The conceptual tool is the bounded context from domain-driven design: a region of the domain where each term has exactly one meaning (a "customer" in billing is not the same shape as a "customer" in support), bound by a ubiquitous language that the team and the code share.

The heuristic is high cohesion inside a boundary and low coupling across it. The strongest signal that a boundary is wrong is a single user action that requires a synchronous chain through three services to complete — that means the thing you split was actually one cohesive capability. A context map names how contexts relate: a shared kernel they both depend on, a customer/supplier flow where one serves the other, or an anticorruption layer that translates a messy external model into your clean internal one. You don't need every relationship perfect; you need boundaries that let one capability change without forcing the others to.

**Handle:** Take a sample domain (e.g., an e-commerce or ticketing system) and produce a context map: 3–6 bounded contexts named by business capability, a one-line ubiquitous-language note per context (the key term and what it means *here*), and the relationships between them. Mark any boundary you're unsure about and state the user action that would expose it as wrong.

---

## Rung 4 — [Novice] Data Ownership and the Shared-Database Trap

**Cluster: Private data per service, and why a shared DB collapses the architecture**

The single most important rule in microservices is also the most often violated: each service owns its data privately, and no other service touches that store directly — all access goes through the owning service's API or its published events. A shared database is the classic way a microservices migration quietly becomes a distributed monolith. When two services read the same tables, a schema change in one breaks the other, deploys must be coordinated again, and you can no longer scale or evolve them independently — you've paid the operational tax and kept all the coupling.

Owning data privately forces a tradeoff that beginners find uncomfortable: you must duplicate and denormalize data across services. The inventory service can't `JOIN` against the user table anymore. Instead, a service keeps a local, read-only copy of the slices of other services' data it needs, kept fresh by subscribing to events ("OrderPlaced", "UserAddressChanged") or by periodic sync. A cross-service `JOIN` or a foreign key across a service line is a design smell — it means the boundary isn't real. Accepting controlled duplication is the price of independence, and learning to keep those copies eventually-consistent without lying to the user is a skill that recurs all the way up the ladder.

**Handle:** For the contexts from Rung 3, write a data-ownership map: list the core entities, assign each to exactly one owning service, and for every place another service needs that data, specify how it gets it (synchronous API call vs local replica fed by events). Flag every cross-service `JOIN` or foreign key in a naive design and rewrite it as an API-or-event alternative.

---

## Rung 5 — [Intermediate] Synchronous vs Asynchronous Communication

**Cluster: Request/response vs messaging; REST, gRPC, events, and commands**

With boundaries and data ownership settled, the next decision is how services talk. Synchronous request/response (REST over HTTP, or gRPC) is intuitive — the caller waits for an answer — but it creates temporal coupling: the caller is only as available as the callee, and a synchronous chain of three calls multiplies both latency and failure probability. Asynchronous communication (message queues, event streams) breaks that coupling: the sender drops a message and moves on, the system absorbs load spikes, and a downstream outage delays work rather than failing the user. The price is eventual consistency, harder debugging, and having to reason explicitly about ordering and duplicate delivery.

A clarifying distinction is commands versus events. A command is a directed request that something *should* happen ("ChargePayment") — it has one intended handler and expects to be carried out. An event is a statement that something *did* happen ("PaymentCharged") — it's broadcast, and any number of services may react or none. Commands often suit synchronous or queued point-to-point delivery; events suit publish/subscribe and are the backbone of decoupled, eventually-consistent systems. Within synchronous choices, pick on the merits: gRPC for tight, fast, strongly-typed internal contracts and streaming; REST for broad compatibility, caching, and human-debuggable surfaces — not by fashion.

**Handle:** For three interactions in your sample system, decide synchronous vs asynchronous and justify each from temporal coupling, consistency needs, and failure tolerance. For each, label whether the message is a command or an event, and for the synchronous ones, choose REST or gRPC with a one-line reason.

---

## Rung 6 — [Intermediate] Discovery, Gateways, and the Edge

**Cluster: How services find each other and how the outside world gets in**

In a system where instances start, stop, scale, and move, hardcoding addresses is a non-starter — that's the "topology changes" fallacy made concrete. Service discovery solves it: services register in a registry (or the platform's DNS), and callers look up healthy instances at call time. You'll distinguish client-side load balancing (the caller picks an instance from the registry) from server-side (a load balancer or platform routes for you), and understand why health information must feed discovery so traffic avoids dead instances.

At the system's edge sits the API gateway: a single, stable front door over a shifting internal topology. It terminates client TLS, authenticates and rate-limits, routes requests to the right service, and can aggregate responses — so each individual service doesn't reimplement those cross-cutting concerns. This is where the north-south / east-west distinction earns its keep: north-south traffic flows between clients and the system through the gateway (untrusted, needs heavy auth and throttling); east-west traffic flows service-to-service inside the trust boundary (different security model, often a service mesh's job). Two cautions define maturity here: the gateway is a single point of failure you must make highly available, and it must stay thin — the moment business logic accumulates in the gateway, you've built a new monolith at the worst possible place.

**Handle:** Draw the edge-and-discovery picture for your sample system: show the API gateway and list the cross-cutting concerns it owns; mark north-south vs east-west paths; and describe how an internal service locates another (registry/DNS, client- vs server-side balancing). Note one thing you are deliberately keeping *out* of the gateway and why.

---

## Rung 7 — [Advanced] Resilience Against Partial Failure

**Cluster: Timeouts, retries, circuit breakers, bulkheads, graceful degradation**

The defining reality of distributed systems is partial failure: at any moment some dependencies are down or, worse, slow, while the rest are healthy. The whole resilience toolkit exists to keep a partial failure from becoming a total one. Every remote call needs a timeout — a call that can wait forever is a latent outage that will eventually consume all your threads. Retries with exponential backoff and jitter recover from transient blips, but they're only safe on idempotent operations (or you must make the operation idempotent first), and a naive retry can turn a hiccup into a self-inflicted denial-of-service. The circuit breaker watches failure rates and "trips" to stop sending calls to a dependency that's clearly down, giving it room to recover and failing fast instead of piling up.

Bulkheads isolate resource pools — separate thread/connection pools per dependency — so one slow downstream can't exhaust everything and sink the whole service, the way watertight compartments keep a breached hull afloat. Graceful degradation and fallbacks let a non-critical dependency's outage produce a cached value or a sensible default instead of a hard error. The advanced skill is seeing how these interact: a too-loose circuit breaker plus aggressive retries is a retry storm; the most dangerous state isn't "down" (fast, obvious, breaker-friendly) but "slow," which sails past naive health checks and silently drains capacity upstream. You design against latency, not just errors.

**Handle:** Write a resilience spec for one synchronous call path from Rung 5: timeout value with rationale, retry policy (count, backoff, jitter, and an idempotency note), circuit-breaker thresholds, the bulkhead/isolation choice, and the fallback behavior when the dependency is unavailable. Add a sentence on the "slow, not down" failure and how your spec handles it.

---

## Rung 8 — [Advanced] The Dual-Write Problem and Distributed Data Consistency

**Cluster: Outbox, sagas, idempotency, and life without distributed transactions**

Once a service must both change its own data *and* tell the rest of the system, the dual-write problem appears: updating the database and publishing an event are two separate operations, and a crash between them leaves the system lying — either the data committed but no event fired (downstream never learns) or the event fired but the transaction rolled back (downstream acts on something that never happened). You can't wrap both in one transaction because the message broker isn't in your database. The transactional outbox pattern solves it: write the event into an outbox table *in the same local transaction* as the state change, then a separate relay reliably publishes outbox rows. The atomic local transaction guarantees the event exists if and only if the data changed.

Across services, a single business operation that spans several services (place order → reserve inventory → charge payment) can't use one ACID transaction. The saga pattern replaces it with a sequence of local transactions, each with a compensating action to undo the prior step on failure (refund the charge, release the reservation). Choreography wires this through events — each service reacts to the previous one's event, decentralized but harder to follow; orchestration uses a central coordinator that drives the steps explicitly, easier to reason about but a new component to own. Because the realistic delivery guarantee is at-least-once, every consumer must be idempotent — processing the same message twice yields the same result — typically via dedup keys. And you reason about ordering explicitly rather than assuming messages arrive in the order they were sent.

**Handle:** Take one multi-service operation in your sample system. Diagram it as a saga: list each local transaction, its compensating action, and whether you'd use choreography or orchestration (with a reason). Mark the one place a dual-write occurs and specify the outbox solution. State how each consumer is made idempotent (the dedup key) and one ordering assumption you must *not* make.

---

## Rung 9 — [Expert] Observability and Operating the Distributed System

**Cluster: Tracing, metrics, logs, health checks, and finding the slow hop**

When a request fans out across many services, the question "why was this slow?" has no answer from any single machine's logs. Observability is what makes a distributed system debuggable. Distributed tracing propagates a trace/correlation context across every hop so one request's journey through N services becomes a single connected timeline — you can see exactly which span was slow. Tracing is one of three complementary signals: traces answer "what happened to *this* request," metrics answer "what's the aggregate rate/error/health right now," and logs answer "what discrete event occurred here." Knowing which to reach for is the core operating skill — you don't grep logs across ten services for a latency problem a trace would show in seconds.

Health checks come in two flavors the platform treats differently: liveness ("is the process wedged and in need of a restart?") and readiness ("is it ready to receive traffic *right now*?") — confusing them causes both needless restarts and traffic sent to cold instances. The RED method (rate, errors, duration) per service gives a fast read on health, but only if you watch percentiles: averages hide the tail, and tail latency is what users feel and what propagates backpressure upstream as one slow dependency fills every caller's queues. Expert operation means catching a cascading failure early, reading a flame of spans down to the offending hop, and moving from a metric anomaly to a root cause without blame and without guessing.

**Handle:** Design the observability plan for your sample system: how trace context is propagated across hops; the top metrics per service (frame them as RED, with percentiles, not averages); what goes in structured logs vs a trace; and your liveness vs readiness checks. Then write a short "given a slow request, here's the order in which I'd consult traces/metrics/logs" runbook.

---

## Rung 10 — [Master] Strangler-Fig Migration and the Whole Case

**Cluster: Extracting from a monolith safely — or deciding not to**

The capstone is taking a real monolith and laying out a safe path to services, or deciding with evidence that it shouldn't be split at all. The big-bang rewrite — pause features, rebuild as microservices, switch over — is the pattern that reliably fails, and you should be able to argue against it from first principles (you carry all the risk to the end and ship nothing in between). The strangler-fig pattern is the alternative: put a façade in front of the monolith, peel off one capability at a time behind it, run the old and new paths in parallel, verify, then route traffic to the new service — shrinking the monolith gradually while it keeps serving. The sequencing matters enormously: untangle data ownership first (the hardest, least-reversible part — a capability still reading the monolith's tables isn't really extracted), then settle communication contracts, then cut over with expand-contract migrations and feature flags that allow rollback at every step.

Mastery is holding the entire picture at once and defending its *size*: boundaries drawn from business capability (Rung 3), strictly private data per service (Rung 4), a deliberate sync/async mix (Rung 5), discovery and a thin gateway at the edge (Rung 6), resilience patterns sized to the failure modes that actually exist (Rung 7), the dual-write and saga solutions where operations span services (Rung 8), and end-to-end observability (Rung 9) — all composed so the pieces reinforce rather than fight. And the senior judgment that ties it together: knowing which parts to deliberately *leave* as a modular monolith because the organizational pressure that justifies the operational tax isn't there yet. The architect's answer to "why isn't this more microservices?" is as important as the answer to "why is this one a service?"

**Handle:** Produce a migration dossier for a sample monolith: a strangler-fig plan that extracts at least two capabilities (façade, parallel-run, data-ownership-first sequencing, expand-contract steps, rollback at each stage); a one-paragraph argument against doing it as a big-bang rewrite; and a synthesis section showing how your boundaries, data ownership, communication mix, edge, resilience, consistency, and observability decisions cohere. End with an explicit defense of one capability you are *keeping* in the monolith and the trigger that would change that.
