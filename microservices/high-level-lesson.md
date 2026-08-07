# Microservices — Service Boundaries & Inter-Service Communication

Microservices are a way of building a system as many small, independently deployable units instead of one big process. Each unit owns its own data and is reachable only through an API. That's the whole architecture in one sentence — but the sentence hides an enormous amount of engineering cost, and this guide's central theme is learning to see that cost clearly before you pay it. By the end of level 10 you'll be able to: decide whether a system should be a monolith or services at all; draw service boundaries that hold up under pressure; decide what data each service owns and how others get at it; choose sync vs async communication deliberately; wire up discovery and a gateway at the edge; design for partial failure; solve the dual-write and multi-service-transaction problem; make a distributed system debuggable; and migrate a real monolith safely — or argue convincingly that you shouldn't.

The ten levels build on each other in a strict line. Levels 1–2 build the foundational mental model (what you're trading away when you distribute). Levels 3–4 decide *where* the cuts go and *who owns what data* — the two decisions that are hardest to undo. Levels 5–6 decide *how* services talk and find each other. Levels 7–9 are the operating discipline once things are live: resilience, consistency, observability. Level 10 is synthesis — taking a real monolith through the whole framework, or defending why parts of it should stay put.

**How to use this lesson:** Read it top to bottom once for the full arc, then use it as a live reference — when you're about to draw a boundary, choose sync vs async, or design a resilience policy, jump to that level's "Teaching" section and use the "Prove it" prompt as a real exercise. Ask questions out loud as you go; this was built to be talked through.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain what a microservice is, and why you probably don't want one yet |
| 2 | Beginner | Enumerate what crossing a process boundary actually costs — the eight fallacies |
| 3 | Novice | Draw service boundaries from business capability and bounded context, not technical layers |
| 4 | Novice | Assign data ownership per service; avoid the shared-database trap |
| 5 | Intermediate | Choose sync vs async communication per interaction, and REST vs gRPC on the merits |
| 6 | Intermediate | Design service discovery and a thin API gateway at the system's edge |
| 7 | Advanced | Design for partial failure: timeouts, retries, circuit breakers, bulkheads, fallbacks |
| 8 | Advanced | Solve the dual-write problem and design sagas for cross-service consistency |
| 9 | Expert | Make the distributed system observable: tracing, metrics, logs, health checks |
| 10 | Master | Migrate a monolith safely with the strangler-fig pattern, or defend keeping it whole |

---

## Level 1 — The Default Is a Monolith

**Capability:** Explain what a microservice actually is, and why you probably don't want one yet. Know the default for a new system or small team is a single deployable (ideally a *modular* monolith), and that microservices buy organizational scaling at the price of an operational tax. Name the distributed-monolith trap even before you can diagnose it.

**Cluster:** microservice (three defining properties), monolith, modular monolith, distributed monolith, operational tax, Conway's Law, the coarseness spectrum, greenfield decision criteria.

### Teaching

A **microservice** has three properties that must *all* hold simultaneously: it is **independently deployable** (you can ship a new version without redeploying anything else); it **owns its data privately** (no other service reaches into its database — API or events only); and it is **reachable only through a well-defined interface** (HTTP, gRPC, or messaging — never "just import the class"). Miss any one of these and you don't have a microservice — you have a piece of a distributed monolith that happens to run in its own process.

The insight most introductions skip: **microservices solve a people-coordination problem, not a code-quality problem.** A monolith eventually creates a deployment bottleneck — one team's half-finished refactor or broken CI blocks everyone else's ship date. Microservices dissolve this by making deployment boundaries match team boundaries, so one team's release has zero dependency on another's. This is **Conway's Law** in action: system architecture mirrors the organization's communication structure, and microservices deliberately exploit this by making service boundaries track team boundaries (the "inverse Conway maneuver"). The direct implication: if you have one team, or two teams sharing a sprint, the bottleneck microservices solve doesn't exist yet, and you're paying the tax for nothing.

That tax, previewed here and unpacked fully at Level 2, hits four properties that a function call gives you for free: **speed** (nanoseconds → milliseconds), **reliability** (one failure mode → dozens), **transactionality** (automatic → requires sagas/outbox), and **observability** (one stack trace → distributed tracing required).

The smart default is the **modular monolith**: one deployable, internally divided into modules with clean explicit interfaces and *no cross-module database access*. It costs nothing extra to build (good module structure is just good engineering), keeps full operational simplicity (one build, one deploy, one observable stack trace), and — critically — **preserves the option** to extract a service later without first untangling a mess. Moving right on the monolith→services spectrum should be driven by *named, observed* pressure (a real deploy bottleneck you've experienced, a specific component with genuinely different scaling needs), never by "it's the modern way" or unclear domain speculation.

The recurring villain of the entire guide is the **distributed monolith**: a system that runs as multiple processes (paying the full network/deployment/observability tax) but is so coupled — shared database, synchronous chains, implicit deploy dependencies — that it captures none of the independence benefit. It is worse than the monolith you started with, and it is the single most common outcome of splitting before the domain or the team pressure is understood. Three greenfield questions catch this before it happens: how many teams will actually block each other on deploys; how well is the domain understood (cutting boundaries before you know what's stable guarantees wrong cuts); and what is the *specific, named* scaling pressure (not "we might need to scale"). If none of the three are present, default to a modular monolith and set an explicit extraction trigger for later.

**Prove it:** Write a half-page note contrasting a function call and a network call across speed, reliability, transactionality, and observability — one concrete sentence per cell on what changes when the call crosses a process boundary. End with two or three sentences naming what microservices actually buy and who should *not* adopt them yet.

---

## Level 2 — The Operational Tax, Named

**Capability:** Enumerate, in plain English, exactly what you pay when a function call becomes a network call. Describe all eight fallacies of distributed computing and point to a concrete failure each one predicts.

**Cluster:** the eight fallacies of distributed computing, the four-property asymmetry (speed/reliability/transactionality/observability), tax-by-distance, partial failure, idempotency (introduced), correlation ID (introduced).

### Teaching

An in-process call is fast (nanoseconds), reliable (executes or throws — one failure mode), transactional (shares the caller's transaction context automatically), and observable (one stack trace, chronological logs). None of this survives a network hop for free. The **eight fallacies of distributed computing** are the specific false assumptions that quietly cost you each of these properties:

1. **The network is reliable** — it isn't; packets drop, connections get torn down mid-request. Failure mode: an unbounded wait blocks a caller's thread pool until the whole service is unresponsive. Countered by Level 7 (timeouts, retries, circuit breakers).
2. **Latency is zero** — round trips cost single-digit ms same-datacenter, tens cross-AZ, 50–200ms cross-region. Failure mode: an N+1 loop of remote calls that was instant locally becomes a multi-second operation. Countered by Level 3/4 (boundary and data design — if you're making N remote calls to answer one question, the boundary may be wrong).
3. **Bandwidth is infinite** — payloads cost real money and latency; returning "everything" instead of what's needed compounds at scale. Countered by lean, intentional response contracts (Level 6's BFF pattern).
4. **The network is secure** — the internal perimeter is not a fortress; unauthenticated east-west calls let one compromised service impersonate any other. Countered by mTLS / zero-trust, typically via a service mesh (Level 6).
5. **Topology doesn't change** — containers get rescheduled, IPs change on every deploy; hardcoded addresses break silently. Countered by service discovery (Level 6).
6. **There is one administrator** — independently deployed teams drift out of sync on schema; a field rename can silently null out data downstream. Countered by backward-compatible, additive-only schema evolution and contract testing (Level 5/8).
7. **Transport cost is zero** — serialization, TLS handshakes, and connection setup are real overhead at volume. Countered by connection pooling and binary protocols like gRPC where it matters (Level 5).
8. **The network is homogeneous** — polyglot services disagree on serialization/date formats; a Go epoch int parsed as an ISO string silently zeroes every timestamp. Countered by explicit versioned schemas and anticorruption layers (Level 3/5).

These distribute across the **four-property asymmetry**: speed (fallacies 2, 7), reliability (1, 5), transactionality (1, combined with separate databases — no free distributed transaction, hence sagas and the outbox at Level 8), and observability (8, broadly — requires distributed tracing at Level 9).

The tax also **varies by distance**: same-process (nothing lost) → same-machine different-process (sub-millisecond, still needs serialization) → same-datacenter (the typical microservices case, full tax applies) → cross-AZ (climbing latency) → cross-region (50–200ms, qualitatively different — pushes you toward async and eventual consistency). Same-datacenter and global microservices are genuinely different engineering problems.

Two concepts to carry forward: **idempotency** — an operation is safe to retry only if repeating it produces the same result as doing it once (this becomes essential at Level 7 and 8) — and **partial failure** — the defining reality that some parts of a distributed system are down or slow while others are fine, unlike a monolith's all-or-nothing crash.

**Prove it:** Produce a one-line-per-fallacy table for all eight fallacies: the fallacy, the concrete failure it predicts in your system, and the rung/pattern that counters it.

---

## Level 3 — Boundaries From Business Capability

**Capability:** Take a domain and propose service boundaries that follow business capability and bounded context, not technical layers. Use the cohesion/coupling heuristic and the synchronous-chain smell to validate a cut.

**Cluster:** business capability, layer-service anti-pattern, bounded context, ubiquitous language, cohesion/coupling, the synchronous-chain wrong-boundary signal, context map (shared kernel, customer/supplier, anticorruption layer), the coarseness spectrum, event-storming-lite.

### Teaching

The worst way to cut a service boundary is along technical layers — a "database service," a "logic service," a "UI service." This guarantees every feature touches every layer-service, because business capabilities inherently span all layers; you get lockstep deploys forever. The right cut is along **business capability** — order management, inventory, billing, notifications — each a slice the business itself would recognize. When a service owns a full capability, its layers (data, logic, interface) become *internal* implementation details rather than boundary lines, and a feature like "on order placement, decrement inventory and email the customer" becomes one service acting and two others *reacting to an event* — no coordinated deploy required.

The precision tool underneath this is the **bounded context** (from domain-driven design): a region of the system where every term has exactly one meaning. "Customer" in Billing (a legal entity with a payment method) is not "Customer" in Support (a person with a ticket history) — they're allowed to be different models of the same real-world thing because they serve different concerns. The **ubiquitous language** — the vocabulary the team and the code share within a context — is your seam-finder: when the same real-world concept starts being called something different, or a shared word starts meaning something different, in different parts of the business conversation, that's a boundary. Trying to unify it into one canonical entity (a 47-field "Customer" everyone fights over) is fighting the domain.

The validating heuristic is **high cohesion inside, low coupling across**: ask how many services you'd have to touch to change how orders are taxed. One = probably right. Four = probably wrong. The single strongest wrong-boundary signal is a **synchronous chain through three or more services to complete one user action** — it means what you split was actually one cohesive capability, now forced to coordinate synchronously to reassemble itself.

A **context map** documents relationships between bounded contexts: **shared kernel** (two teams deliberately co-own a small stable slice of model — use sparingly), **customer/supplier** (the downstream customer consumes the upstream supplier's published contract — the most common relationship), and **anticorruption layer** (a translation membrane a downstream context builds so a messy upstream/external model can't corrupt its own clean language).

On granularity: **start coarse, split later.** Splitting a well-bounded coarse service is a deliberate refactor along a clear seam; merging fine-grained services that turn out wrong requires dismantling contracts and re-migrating data — vastly more expensive. Conway's Law again: the right granularity of services tracks the right granularity of *independent teams*, not entity count. A lightweight technique for finding capability clusters is **event-storming-lite**: narrate the domain as past-tense events ("Order was placed," "Payment was confirmed"), then group events that share ownership and language — the groupings are candidate bounded contexts, and the points where a concept's name changes as it crosses groups are candidate seams.

**Prove it:** Produce a context map for a sample domain: 3–6 bounded contexts named by business capability, a one-line ubiquitous-language note per context, the relationships between them, and one boundary you're unsure about plus the user action that would expose it as wrong.

---

## Level 4 — Data Ownership and the Shared-Database Trap

**Capability:** State and defend the rule that each service owns its data privately; recognize a shared database as the classic way microservices quietly become a distributed monolith; know how to keep replicas fresh and when a synchronous call is required instead.

**Cluster:** data ownership, database-per-service, the shared-database trap, denormalization/duplication as a deliberate tradeoff, event-fed local replicas, eventual consistency, cross-service JOINs and soft vs hard foreign keys, schema-per-service (transitional).

### Teaching

The single most important — and most often violated — rule: **exactly one service owns each piece of data; no other service reads or writes that store directly.** All access goes through the owning service's API or its published events. A shared database is the classic silent path back to a distributed monolith: a schema change in one team's table breaks another team's queries, deploys must be coordinated again, and independent scaling dies because the resource being scaled is shared. The blast radius of any problem becomes the entire database, not one service.

Accepting this rule forces something that feels wrong to anyone trained on normalized relational design: you must **duplicate and denormalize data across services, deliberately, as a feature, not a bug.** Once Orders and Customers are separate services with separate databases, the old `JOIN` is gone. You have exactly two options for cross-boundary data: a **synchronous API call** (fresh, authoritative, but creates runtime coupling to the owning service's availability) or a **local, event-fed replica** (query without a network call, at the cost of staleness — the consuming service subscribes to events like `CustomerAddressUpdated` and updates its own private projection). Neither is free, but both are far better than sharing a database because the dependency becomes explicit, versioned, and negotiable — the owning service can change its internals freely as long as its API/event contract holds.

The decision between the two mechanisms is driven by one question: **how bad is it if this data is a few seconds/minutes/hours stale for this specific use case?** Displaying a shipping address on an order can tolerate staleness; checking whether a payment method is currently valid before charging cannot — that's a synchronous-call case. This is **eventual consistency** in practice, and it demands honesty: know, for every field you show, whether it's authoritative or a replica, and never treat a replica as a source of truth for a consequential write (charging a card, committing inventory).

A **cross-service JOIN** or a hard foreign key crossing a service boundary is always a design smell — it means either the data is still effectively shared, or the boundary itself is wrong (if two services constantly need to join their data, maybe they're one capability cut wrong, per Level 3). The fix is always one of: move the query to whichever service actually owns the combined need, maintain a local replica and "join" in application code, or expose a purpose-built API endpoint. A **soft foreign key** — storing another service's ID with no DB-level constraint — is fine; a **hard FK constraint across services is not.** The strict target is full **database-per-service**; **schema-per-service** within one instance is an acceptable transitional stop, but discipline erodes under deadline pressure, so it shouldn't be permanent.

**Prove it:** Write a data-ownership map: list core entities, assign each exactly one owning service, and for every cross-service need specify the mechanism (sync call vs event-fed replica). Flag every cross-service JOIN or foreign key in a naive design and rewrite it.

---

## Level 5 — Synchronous vs Asynchronous Communication

**Capability:** Choose sync vs async per interaction and justify it from temporal coupling, consistency needs, and failure tolerance. Distinguish commands from events. Choose REST vs gRPC on the merits.

**Cluster:** temporal coupling, synchronous request/response, asynchronous messaging (queues, event streams), commands vs events, pub/sub, REST vs gRPC, the chained-sync anti-pattern, at-least-once delivery (introduced), message ordering (introduced).

### Teaching

Synchronous request/response creates **temporal coupling**: the caller's availability becomes bounded by the callee's. This has compounding costs — latency multiplies across a chain (a checkout that syncs through payment→inventory→fraud→loyalty pays the sum, plus variance, of all four); failure probability multiplies (five services at 99.9% availability chained synchronously combine to roughly 99.5%); deployment becomes choreographed (a breaking change in B forces A to update in lockstep — the distributed-monolith smell again); and critically, **slow is worse than down** — a hard failure fails fast, but a slow-but-up dependency lets callers block, drain thread pools, and cascade the failure upward. Sync is still the right choice when the caller genuinely cannot proceed without the answer (payment authorization), needs strong consistency (creating an account), or the callee is fast and reliable enough that the coupling cost is low in practice.

**Asynchronous messaging** decouples the sender's availability from the receiver's — the sender drops a message and moves on, absorbing traffic spikes that would otherwise overwhelm a downstream service. The cost is real: **eventual consistency** (a window where the system-wide state doesn't reflect one coherent truth), harder debugging (no natural call stack — requires distributed tracing, Level 9), and the need to explicitly design for **at-least-once delivery** (most brokers guarantee delivery but not exactly-once, so duplicate delivery is normal) and for **message ordering** not being globally guaranteed (only within a partition/queue at best).

The **command vs event** distinction is one of the most important and most-blurred concepts here. A **command** is directed intent — "do this" (`ChargePayment`) — with exactly one intended handler; sending it still creates coupling (the sender must know the recipient exists). An **event** is a broadcast fact — "this happened" (`PaymentCharged`) — with zero-to-many reactors; the publisher doesn't know or care who's listening, which is what makes event-driven pub/sub genuinely decoupling — a new subscriber can be added six months later without touching the publisher. The critical pitfall is using event infrastructure with command semantics (assuming exactly one consumer of a broadcast topic) — if that consumer crashes or a second one accidentally subscribes, behavior becomes unpredictable.

For synchronous choices, pick **REST vs gRPC** on the merits, not fashion. REST (HTTP, JSON): universal tooling, cacheable, human-debuggable, no compile-time schema enforcement, verbose payloads — the right default, especially crossing trust boundaries. **gRPC** (HTTP/2, protobuf): compile-time-enforced typed contracts, binary efficiency, native streaming, but far less human-debuggable and requires infrastructure that supports HTTP/2 — reach for it when you have tight internal contracts at real volume or need streaming, not because it "sounds more sophisticated."

The **chained-sync anti-pattern**: a request that fans out through several unnecessary synchronous hops for work the user doesn't need to wait on. The fix is either **async fan-out** (do the one synchronous call that matters, then publish a single event for everything downstream to react to on its own time) or a **boundary redraw** (if A must always synchronously call B must always call C, maybe they're one capability cut wrong — Level 3's diagnostic resurfaces).

**Prove it:** For three interactions in a sample system, decide sync vs async with justification, label command or event, and for synchronous ones choose REST or gRPC with a one-line reason.

---

## Level 6 — Discovery, Gateways, and the Edge

**Capability:** Explain how services find each other without hardcoded addresses, and the API gateway's role as the system's one stable front door. Distinguish north-south from east-west traffic and know why the gateway must stay thin.

**Cluster:** service discovery, service registry, health checks (liveness vs readiness), client-side vs server-side load balancing, API gateway, cross-cutting concerns, north-south vs east-west traffic, Backend for Frontend (BFF), service mesh, gateway as SPOF, the fat-gateway anti-pattern.

### Teaching

Hardcoding an address is a bet against reality: instances scale, restart on new IPs, or get rescheduled during rolling deploys — the "topology doesn't change" fallacy made concrete, and it breaks silently at the worst time. **Service discovery** solves it via two halves: **registration** (an instance announces its address and health on startup; deregisters on shutdown or crash) and **lookup** (a caller asks a **service registry**, or the platform's own DNS, "give me a healthy instance of X" rather than reading a hardcoded value). Health information must feed discovery — an unhealthy instance still in the pool is actively harmful. This is where **liveness** ("is the process alive?") and **readiness** ("is it ready for traffic right now?") diverge: an instance can be alive but still warming a cache and thus not ready. Discovery should route only to instances that are both.

Once the registry returns multiple healthy instances, someone picks which one gets a given call — **client-side load balancing** (the caller holds the instance list and picks, more control but every client needs the logic) vs **server-side load balancing** (caller hits one stable address; a load balancer or platform VIP decides — simpler callers, an extra hop). Modern container platforms usually provide server-side balancing via DNS/VIPs for free.

The **API gateway** solves a different problem: how the *outside world* reaches the system at all. Without it, every service duplicates TLS termination, auth, rate limiting, and CORS handling, inconsistently. The gateway owns these **cross-cutting concerns** once, centrally: TLS termination, authentication, rate limiting, request routing, and sometimes response aggregation. None of this is domain logic — the gateway doesn't know what an order is.

This maps directly to the **north-south vs east-west** distinction. North-south is client-to-system traffic crossing the perimeter — untrusted by definition, heavy auth and rate limiting, the gateway's home turf. East-west is service-to-service traffic inside the trust boundary — different security model, higher volume, lower latency, and it should **bypass the gateway entirely** and use discovery directly; routing internal calls through the gateway adds latency, creates a bottleneck, and blows up the blast radius of any gateway problem. East-west concerns (mTLS, retries, observability) at scale are handled by a **service mesh** (sidecar proxies) — additional infrastructure worth adding only once east-west reliability/observability is a genuine, felt pain, not by default.

Two maturity markers close this level. First: **the gateway must stay thin.** The moment routing rules start referencing business concepts (customer tier, order state), you've built a new monolith at the single worst possible location — the entry point for all external traffic. When different clients need meaningfully different shapes of the same data, the answer is a **Backend for Frontend (BFF)** — a thin, client-specific composing service — not gateway logic. Second: **the gateway is a potential single point of failure (SPOF)** and must be treated as critical infrastructure from day one — multiple stateless instances, a load balancer in front, zero-downtime deploys.

**Prove it:** Draw the edge-and-discovery picture for a sample system: the gateway with its cross-cutting concerns listed, north-south vs east-west paths marked, how an internal service locates another, and one thing you're deliberately keeping out of the gateway and why.

---

## Level 7 — Resilience Against Partial Failure

**Capability:** Design for partial failure using timeouts, retries with backoff/jitter, circuit breakers, bulkheads, and graceful degradation — and understand how these interact, especially around the "slow, not down" failure mode.

**Cluster:** partial failure, timeout, retry + exponential backoff + jitter, idempotency key, circuit breaker (closed/open/half-open), bulkhead, graceful degradation and fallback, retry storm, the slow-vs-down asymmetry, backpressure.

### Teaching

**Partial failure** — some dependencies down or slow while others are healthy — is the defining reality of distributed systems, and the most dangerous version isn't "down," it's **slow**: a naive health check reports "alive" while a hanging dependency drains your caller's thread pool one blocked request at a time until the whole service goes dark, silently, because nothing looked like an error until it was total.

Four interlocking patterns form the defense, and they must be tuned together, not independently.

**Timeout** is the mandatory first line: a maximum wait, after which you give up and handle the failure yourself. Without one, you're implicitly promising to wait forever, handing a thread to a dependency permanently. Derive the value from the dependency's own P99 latency plus a buffer (roughly 2–3x) — not from a framework default, which is usually absent or absurdly long. Set both a connect timeout and a read timeout; a connection can succeed and then hang before the first response byte.

**Retries** recover transient blips (a dropped packet, a momentary restart) but amplify load if done naively — many callers retrying a struggling dependency simultaneously can turn a slowdown into a full outage (a **retry storm**). The fix is **exponential backoff with jitter**: each retry waits longer than the last (doubling, capped), and jitter randomizes the wait so callers don't retry in synchronized waves. Retries are **only safe on idempotent operations** — repeating them must produce the same outcome, enforced via a server-side **idempotency key** the client attaches so the server can detect and discard duplicates. Cap retries at two or three; more suggests you're papering over a structural problem.

The **circuit breaker** wraps a dependency and tracks its recent failure rate across three states: **closed** (normal, passing through, counting failures), **open** (tripped — fails every call immediately without a network attempt, deliberately, to free threads and give the dependency room to recover), and **half-open** (a probe state after a cool-down that tests with a few real requests and either closes again or re-opens). Thresholds need real calibration — too sensitive trips on noise; too loose never protects anything — commonly a minimum request volume combined with a failure-rate threshold over a rolling window. A breaker still needs the timeout underneath it, because a hanging call only becomes a countable "failure" once its timeout fires.

**Bulkheads** contain the blast radius by isolating resource pools (thread pools, connection pools, or concurrency limits) per dependency — named after a ship's watertight compartments — so a slow dependency can drain only its own allocation, not every thread in the service. The cost is deliberate over-provisioning in exchange for isolation.

**Graceful degradation and fallbacks** apply to non-critical dependencies: return a cached value, a static default, or simply omit a feature rather than propagate a hard error. This requires explicitly classifying each dependency as critical (fail fast, clear error) or non-critical (define the fallback) — and naming the correctness tradeoff a fallback makes (a stale cache silently shown for hours is a trap, not free correctness).

The interactions matter most: **retries should only fire while the circuit is closed** — otherwise retry storms race against the breaker's own recovery logic. **Timeout size and bulkhead size compound** — a longer timeout times a larger pool equals more total thread-seconds of exposure, so tune the timeout tighter to make a given bulkhead more effective. Beyond the basic toolkit lies **backpressure** and adaptive load shedding — a service actively signaling upstream that it's overloaded — expert-level territory reserved for very high traffic.

**Prove it:** Write a resilience spec for one synchronous call: timeout value with rationale, retry policy (count/backoff/jitter/idempotency), circuit-breaker thresholds, bulkhead/isolation choice, fallback behavior, and one sentence on how the spec handles the "slow, not down" case.

---

## Level 8 — The Dual-Write Problem and Distributed Data Consistency

**Capability:** Recognize and solve the dual-write problem with the transactional outbox pattern. Design a saga (choreography or orchestration) for multi-service operations, with idempotent consumers and explicit ordering assumptions.

**Cluster:** dual-write problem, transactional outbox, change data capture (CDC), distributed transactions and two-phase commit (why they're avoided), saga, compensating transaction, choreography vs orchestration, at-least-once delivery + idempotent consumers + dedup key, message ordering.

### Teaching

The **dual-write problem**: a service that must both change its own database *and* tell the rest of the system (publish an event) is doing two separate operations against two separate systems with no shared transaction. A crash between them leaves the system lying: either the data committed with no event ever published (downstream never learns something happened), or the event fired but the transaction rolled back (downstream acts on a fiction). You cannot wrap both in one transaction — the message broker isn't in your database, and reordering ("publish first" or wrapping a try-catch around the publish) just moves the failure mode without eliminating it. **Two-phase commit (2PC)**, the classical distributed-transaction answer, is generally infeasible in practice: it requires broker support most brokers lack, blocks on a coordinator that becomes a new single point of failure, and kills throughput by holding locks during the prepare phase.

The **transactional outbox pattern** is the standard, well-established fix: write the event payload into an `outbox` table **in the same local database transaction** as the state change, then commit. The event's existence is now conditional on the state change — atomic with respect to each other by construction. A separate **relay** (a polling process, or **change data capture (CDC)** reading the database's own write-ahead log) reads unpublished outbox rows and publishes them to the broker afterward, marking them done. A crash at any point is survivable: the outbox row is still there and will eventually be published. The relay delivers **at-least-once**, never exactly-once — which is why every consumer must be idempotent (below).

Across services, one business operation that spans several of them (place order → reserve inventory → charge payment → schedule shipping) can't use a single ACID transaction at all. The **saga** pattern replaces it with a sequence of local transactions, each paired with a **compensating transaction** that semantically undoes it if a later step fails (a refund undoes a charge; a release undoes a reservation — these are new forward-moving operations, not database rollbacks, because the original commit already happened). Two coordination styles: **choreography** — each service reacts to events with no central controller, loosely coupled but hard to trace once participants exceed three or four, since the logic is scattered across every service's code; and **orchestration** — a central coordinator explicitly drives each step and tracks saga state, easier to reason about and gives you a natural place to expose "where is this order in its lifecycle" to support tooling, at the cost of a new component that can itself become a bottleneck. Choose choreography for small, linear, loosely-coupled flows; orchestration for complex branching, more participants, or when saga-state visibility is a real requirement.

Because at-least-once is the realistic default (not a corner case — the honest ceiling of what distributed messaging can promise), **every consumer must be idempotent**: processing the same message twice must produce the same result as processing it once. The mechanism is a **dedup key** (usually the event ID or the business transaction ID) that the consumer records, in the same transaction as its own state change, before acting — check-then-skip on a repeat. Compensating transactions need this too; a retried refund without a dedup check refunds twice.

Finally: **never assume global message ordering** unless you've specifically engineered for it. Most brokers guarantee ordering only within a partition or single-consumer queue; under retries, redeliveries, and dead-letter reprocessing, events can arrive out of the order they were produced. Defend with explicit state checks (does the consumer verify current status before acting?) and version fields, not sequence assumptions.

**Prove it:** For one multi-service operation, diagram it as a saga: each local transaction, its compensating action, choreography vs orchestration with a reason. Mark the dual-write point and its outbox solution. State each consumer's dedup key and one ordering assumption you must not make.

---

## Level 9 — Observability and Operating the Distributed System

**Capability:** Make a many-service system debuggable. Propagate trace context across every hop, use RED metrics with percentiles rather than averages, design correct liveness/readiness checks, and run a symptom-to-root-cause investigation in the right order.

**Cluster:** distributed tracing (trace, span, trace context), the three signals (traces/metrics/logs) and when each answers your question, RED method, percentile latency and tail latency, liveness vs readiness probes, cascading failure, correlation ID, exemplars.

### Teaching

In a monolith, one stack trace tells the whole story. The moment a request fans out across services, each writes its own logs with no shared identifier — ten disconnected diary entries, not one story — and reconstructing what happened becomes archaeology, not debugging. The fix is a shared envelope every service agrees to read, stamp, and forward: **distributed tracing**. A **trace** is the full record of one request's journey; a **span** is one service's segment of work within it (name, start time, duration, status, attributes), linked parent-to-child as the request moves. The propagation mechanism, **trace context** (a trace ID + parent span ID carried in headers on every outbound call), must cross *every* hop — synchronous HTTP/gRPC calls and asynchronous message envelopes alike. The single most commonly dropped stitch in real systems is failing to propagate context across an async boundary — the moment that happens, the trace snaps into two unconnected fragments.

Three signals answer three different questions, and the operating skill is knowing which to reach for first: **traces** answer "what happened to *this* request" (per-request, for finding a specific slow/failing hop); **metrics** answer "what's the aggregate health right now" (time-series, for alerting and trend detection); **logs** answer "what discrete event happened here" (per-event, ground-level detail once you already know where to look). The correct investigative order is **metrics → trace → log**: confirm the anomaly is real and scope which service first shows it via metrics, pull a representative trace to find the exact slow span, then use that span's service/timestamp to pull the narrow slice of logs that explain *why*. Starting with logs on a latency problem affecting thousands of requests is the converse mistake — you cannot grep your way out of a percentile problem.

The **RED method** frames per-service health as Rate, Errors, and Duration — but Duration must be expressed as **percentiles (p50/p95/p99)**, never averages, because averages actively lie: a service can show an 80ms average while its p99 sits at 620ms, and that slow 1% is exactly who feels the product as broken (**tail latency**). Worse, tail latency **propagates upstream** — if a leaf service's p99 is 800ms and a caller hits it three times per request, the caller's own p99 is now at least 800ms, compounded. A rising p99 on a leaf service combined with a rising in-flight-request count on its caller is the early warning sign of a **cascading failure** — the same thread-pool-drain mechanism from Level 7, now visible on a dashboard *before* the cascade completes, if you're watching the right numbers.

**Health checks** split into two contracts that must never be conflated: a **liveness probe** answers only "is this process alive and not wedged?" — checking dependencies here is a critical error, because a downstream outage will then trigger a restart-loop across every instance of a perfectly healthy service. A **readiness probe** answers "is this instance fit for traffic right now?" and *may* check dependencies — failure here removes the instance from load-balancer rotation without restarting anything, the correct graceful response to a temporary dependency problem.

The maturity spectrum runs from logs-only (breaks at scale) through structured logs with a **correlation ID** (grep-able but no timing data) through metrics dashboards (aggregate health, no single-request view) to full distributed tracing, and finally to correlated traces + metrics + logs with **exemplars** (a trace ID embedded directly in a metric data point, letting you click straight from an alerting anomaly to a representative trace).

**Prove it:** Design an observability plan: how trace context propagates across every hop; top RED metrics per service with percentile framing; what goes in logs vs traces; liveness vs readiness definitions; then a short runbook giving the order you'd consult traces/metrics/logs for a slow request.

---

## Level 10 — Strangler-Fig Migration and the Whole Case

**Capability:** Take a real monolith and lay out a safe, incremental extraction path — or decide with evidence it shouldn't be split at all. Hold every prior level's decisions simultaneously and defend the system's actual size.

**Cluster:** big-bang rewrite (and why it fails), strangler-fig pattern, façade, data-ownership-first sequencing, expand-contract migration, parallel run / shadow read, feature flags and rollback windows, the synthesis of Levels 3–9, the senior judgment of what stays a modular monolith.

### Teaching

A **big-bang rewrite** — pause features, rebuild everything as services, cut over once — reliably fails from first principles: it defers all risk to a single terminal event while the old system keeps evolving underneath it (the moving-target problem widens the gap between old and new every week), and the team gets zero feedback loop until the moment of cutover, when the gap between what they built and what the business actually needs is finally visible — too late to correct incrementally. The **strangler-fig pattern** is the alternative, named for the vine that grows around a host tree and slowly takes over every function the host performed while the host keeps standing and photosynthesizing the entire time.

It starts with a **façade** — a pass-through routing layer in front of the monolith that, on day one, forwards 100% of traffic unchanged. Its only future job is to be the seam through which traffic gets progressively rerouted; the moment it accumulates business logic (routing decisions based on user tier or request content) it has become a fat gateway, a new monolith at the worst possible location.

The sequencing insight that makes or breaks a migration: **data ownership goes first, because it's the hardest and least reversible part.** A capability extracted at the logic level that still reads the monolith's shared database isn't extracted — it's been split into two things secretly still one thing (the distributed-monolith outcome again, arriving via migration instead of greenfield design). The mechanism for moving data safely without downtime is the **expand-contract migration**: in the *expand* phase, add the new structure alongside the old and dual-write to both (this is the dual-write problem from Level 8, handled the same way — outbox or CDC); in the *contract* phase, after verified parity, remove the old structure. Collapsing expand and contract into one migration (renaming a column in the same deploy that switches code) destroys the rollback path, which is the entire point of doing it in two phases.

Verification comes from a **parallel run**: **shadow reads** send a copy of live traffic to the new service while only the monolith's response is served to users, comparing outputs to build confidence before any real traffic depends on the new path. Cutover then proceeds via **feature flags** — routing an increasing percentage of real traffic to the new service while watching RED metrics on both paths — with a **rollback window** held open (hours for low-risk extractions, weeks for something like payments) during which the old code path stays alive and healthy, so rollback is a flag flip, not an incident. Only after that window closes does the old structure actually get removed — that step is the first one that carries real cost if you have to reverse it.

This capstone level is where every prior level composes at once, and none of them is optional: boundaries chosen for genuinely low coupling to what remains (**Level 3**); the shared-database test applied honestly before declaring victory (**Level 4**); a deliberate sync/async mix for each new dependency on the still-live monolith (**Level 5**); the façade evolving into a thin gateway, discovery wired for the new service (**Level 6**); timeouts and circuit breakers on any lingering synchronous call back into the monolith, because it will sometimes be slow (**Level 7**); the outbox and saga machinery for the dual-write inherent in expand-contract and any saga spanning old and new (**Level 8**); and observability as the actual mechanism that makes a parallel run meaningful rather than a guess (**Level 9**) — without a divergence/error/latency dashboard *before* shadow traffic starts, cutover becomes a confidence vote instead of a data-driven decision.

The senior judgment that separates a master from someone who just knows the patterns: **you are allowed to stop extracting before the monolith is empty.** The only real argument for further extraction is organizational — does a team need independent deploy cadence badly enough to justify the operational tax? If the answer for a given capability is no (one team owns it, it changes slowly, shared release cadence is fine), it belongs in the modular monolith, and extracting it anyway is waste, not ambition. The deliverable of a mature architect isn't a fully decomposed system — it's one where every service exists for a documented organizational reason, and every part left in the monolith has a documented reason for staying, with a named trigger for revisiting that decision.

**Prove it:** Produce a migration dossier: a strangler-fig plan extracting at least two capabilities (façade, parallel-run, data-ownership-first sequencing, expand-contract, rollback at each stage); a paragraph arguing against a big-bang rewrite; a synthesis section showing how your boundary, ownership, communication, edge, resilience, consistency, and observability decisions cohere; and an explicit defense of one capability you're keeping in the monolith, plus the trigger that would change that.

---

## Glossary

- **Anticorruption layer**: A translation layer a downstream service/context places between itself and a messy upstream or external model, converting foreign concepts into its own ubiquitous language so the foreign model can't corrupt its own.
- **API gateway**: The single entry point for external (north-south) traffic; owns TLS termination, authentication, rate limiting, and routing so individual services don't reimplement them.
- **At-least-once delivery**: The realistic default delivery guarantee — a message will arrive, but possibly more than once. Requires idempotent consumers.
- **At-most-once delivery**: Fire-and-forget delivery — zero or one deliveries, never retried. Appropriate when losing a message is more acceptable than duplicating it.
- **Backend for Frontend (BFF)**: A thin, client-type-specific service that composes responses from internal services, sitting between the gateway and domain services, rather than putting client-shaping logic in the gateway.
- **Backpressure**: A downstream signal telling an upstream producer to slow down because it can't keep up.
- **Big-bang rewrite**: Replacing an entire system in one large cutover; high-risk because the old system keeps evolving during the rewrite and there's no incremental feedback or rollback.
- **Bounded context**: A region of the system where a domain term has exactly one meaning; the natural DDD unit for a service boundary.
- **Bulkhead**: Isolating resource pools (threads/connections) per dependency so one slow dependency can't exhaust everything.
- **Business capability**: A stable, technology-agnostic thing the business does ("manage inventory"); the correct axis for slicing services.
- **Cascading failure**: One slow/failed service exhausts its callers' resources, which then fail their own callers, propagating upward.
- **Change data capture (CDC)**: Reading a database's transaction log to detect row changes and publish them as events, without polling application tables.
- **Choreography**: Saga coordination where each service reacts to events with no central controller.
- **Circuit breaker**: Tracks failure rate to a dependency and trips "open" to fail fast and give it recovery room.
- **Client-side load balancing**: The caller holds the instance list and picks which to call itself.
- **Cohesion**: How well the things inside a service belong together and change together.
- **Command**: A directed message telling a specific service to do something; has exactly one intended handler.
- **Compensating transaction**: A new forward-moving operation that semantically undoes a committed saga step.
- **Context map**: A document/diagram of bounded contexts and their relationships (shared kernel, customer/supplier, ACL).
- **Conway's Law**: System architecture mirrors the organization's communication structure.
- **Correlation ID**: An identifier attached at request entry and propagated through every hop, linking logs/spans/events for one logical operation.
- **Coupling**: The degree to which one service depends on another's internals.
- **Cross-cutting concern**: A behavior needed by many services (auth, TLS, rate limiting) best handled once at the gateway/mesh.
- **Cross-service JOIN**: Combining two services' data stores in one query; always a boundary violation.
- **Data duplication / denormalization**: Deliberately storing a copy of another service's data so you can avoid a cross-service call; the accepted price of independence.
- **Data ownership**: Exactly one service is authoritative for a given piece of data.
- **Database per service**: Each service's data store is physically separate and inaccessible to others.
- **Dead-letter queue (DLQ)**: Where messages that fail processing after retries are deposited for inspection.
- **Denormalization**: See data duplication.
- **Distributed monolith**: Multiple deployed processes so tightly coupled (shared DB, sync chains, coordinated deploys) they can't be deployed independently — all the tax, none of the benefit.
- **Distributed tracing**: Following one request across services via propagated trace context, assembled into a waterfall of spans.
- **Distributed transaction**: A transaction spanning multiple services/databases; generally infeasible via 2PC in microservices, replaced by sagas.
- **Domain-driven design (DDD)**: Structuring software around the domain's own language and concepts; source of bounded contexts and context maps.
- **Dual-write problem**: Needing to atomically update a database and publish a message with no shared transaction between them; solved by the transactional outbox.
- **East-west traffic**: Service-to-service traffic inside the trust boundary; bypasses the gateway, handled by discovery/mesh.
- **Eight fallacies of distributed computing**: The false assumptions (network reliable, latency zero, bandwidth infinite, network secure, topology stable, one administrator, transport free, network homogeneous) that a network call violates by default.
- **Event**: A broadcast statement that something happened, with zero-to-many reactors and no specific intended recipient.
- **Event stream**: A durable, ordered, append-only log of events multiple independent consumers can read at their own pace.
- **Exactly-once delivery**: A guarantee that's extremely hard to achieve end-to-end; most systems settle for at-least-once + idempotent consumers.
- **Expand-contract migration**: Add the new schema/endpoint alongside the old, migrate consumers, then remove the old — avoiding breaking changes.
- **Exponential backoff**: Retry delay that grows multiplicatively, reducing load on a struggling dependency.
- **Façade**: A pass-through routing layer in front of a monolith in a strangler-fig migration, used later to reroute traffic capability by capability.
- **Fallback**: A degraded but acceptable response (cache, default) returned when a dependency fails or a breaker is open.
- **Feature flag**: A runtime toggle for gradually routing traffic to a new implementation, enabling rollback without redeploy.
- **Graceful degradation**: Returning a reduced but useful response instead of a hard failure when a non-critical dependency is down.
- **gRPC**: Binary, contract-first RPC over HTTP/2 using protobuf; strong typing, streaming, lower overhead — favored for tight internal contracts.
- **Health check**: An endpoint reporting whether an instance is alive/ready, feeding discovery and load balancing.
- **Idempotency / idempotency key**: An operation safe to repeat; a client-supplied identifier letting the server detect and dedupe repeats.
- **Independently deployable**: Releasing one service without requiring any other to redeploy simultaneously.
- **Jitter**: Random noise added to retry/backoff delays to prevent synchronized retry waves.
- **Liveness probe**: "Is the process alive?" — failure triggers a restart. Must never check dependencies.
- **Logs**: Timestamped records of discrete events; need correlation IDs to be useful across services.
- **Message ordering**: The (often partition-scoped, never assume global) guarantee that messages arrive in production order.
- **Message queue**: A durable point-to-point buffer between producer and consumer(s); messages typically removed once consumed.
- **Metrics**: Aggregate numeric measurements (rate, errors, duration) answering "is the system healthy right now."
- **Microservice**: An independently deployable unit owning its own data, reachable only via API/events.
- **Modular monolith**: A single deployable, internally divided into clean modules with no cross-module DB access — preserves the option to split later.
- **Monolith**: A single-process, single-deploy application. Not inherently bad; often the right default.
- **Network call vs function call**: The root distinction — a function call is fast/reliable/transactional/observable for free; a network call is none of those by default.
- **North-south traffic**: External-client-to-system traffic through the gateway; untrusted, heavily authenticated.
- **Observability**: The degree to which internal state can be inferred from traces, metrics, and logs.
- **Operational tax**: The ongoing complexity cost of every microservice boundary — network failure modes, lost transactionality, distributed observability needs.
- **Orchestration**: Saga coordination via a central coordinator that explicitly drives each step and tracks state.
- **Parallel run**: Running old and new implementations simultaneously to validate the new one before cutover.
- **Partial failure**: Some components down/slow while others are healthy — the defining reality of distributed systems.
- **Percentile latency**: Latency at a specific point in the distribution (p50/p95/p99); reveals the tail that averages hide.
- **Publish/subscribe (pub/sub)**: Producers publish without knowing subscribers; subscribers subscribe without knowing producers.
- **Rate limiting**: Capping how many requests a client can make in a window, typically enforced at the gateway.
- **Read replica**: A read-only, possibly-stale copy of data kept in sync with an owning source.
- **Readiness probe**: "Is this instance ready for traffic?" — failure removes it from rotation without restarting it.
- **Request/response**: The synchronous pattern; the requester blocks until a response arrives.
- **REST**: HTTP-based architectural style; resources addressed by URL, universal tooling, cacheable, human-debuggable.
- **Retry**: Re-attempting a failed call; safe only combined with idempotency, backoff, and jitter.
- **Retry storm**: Many simultaneous retries flooding an already-struggling dependency, preventing its recovery.
- **Rollback**: Reverting to a known-good state via code version, feature flag, or compensating transaction.
- **Saga**: A multi-step business operation implemented as local transactions with compensating actions instead of one distributed transaction.
- **Server-side load balancing**: The caller hits a stable address; an intermediary picks the backend instance.
- **Service boundary**: What a service owns, exposes, and depends on from outside.
- **Service discovery**: How a service finds a healthy instance of another at runtime, without hardcoded addresses.
- **Service mesh**: Sidecar-proxy infrastructure handling east-west mTLS, retries, circuit breaking, observability without app-level code.
- **Service registry**: The directory tracking live instances, addresses, and health.
- **Shadow read**: Duplicating read traffic to both old and new paths for comparison, serving only the old path's result to users.
- **Shared database trap**: Multiple services reading/writing one database, recreating tight coupling despite apparent service decomposition.
- **Shared kernel**: Two bounded contexts deliberately co-owning a small, stable shared model slice.
- **Single point of failure (SPOF)**: A component whose failure takes down the whole system; the gateway must be made redundant to avoid being one.
- **Span**: One timed unit of work within a distributed trace, belonging to one service.
- **Strangler-fig pattern**: Incrementally growing new services around a monolith and rerouting traffic to them capability by capability, until the monolith shrinks or is retired.
- **Synchronous communication**: The caller blocks waiting for a response; creates temporal coupling.
- **Tail latency**: Latency at the high end of the distribution (p99+); what users actually feel, and what propagates upstream through fan-out calls.
- **Temporal coupling**: Two services must both be available simultaneously for an operation to succeed; created by synchronous calls, broken by async.
- **Timeout**: The maximum duration a caller waits before giving up; mandatory on every remote call.
- **TLS termination**: Decrypting inbound HTTPS at the gateway/load balancer before passing traffic internally.
- **Trace context**: The trace ID + parent span ID propagated on every hop, enabling full-trace reconstruction.
- **Transactional outbox**: Writing an event to an outbox table in the same local transaction as a state change, then relaying it reliably — solves the dual-write problem.
- **Two-phase commit (2PC)**: A classical distributed-transaction protocol; generally impractical for microservices due to blocking and coordinator-failure risk.
- **Ubiquitous language**: The shared, precise vocabulary of a bounded context, used identically in code and conversation.
