# Dictionary: Backend Architecture Tradeoffs — Evaluating Before You Commit

An exhaustive, alphabetically-sorted glossary of terms used when evaluating, selecting, and documenting backend architecture decisions. Each entry is defined plainly and precisely. Brief analogies appear where they add clarity.

---

## A

**ADR** — See *Architecture Decision Record*.

**Architecture Decision Record (ADR)**
A short, structured document that captures a single architectural decision: the context that forced the choice, the options considered, the decision made, and the consequences. ADRs create an auditable trail so future engineers understand *why* the system is the way it is, not just *what* it is. A common format is Michael Nygard's template: Title / Status / Context / Decision / Consequences.

**At-least-once delivery**
A messaging guarantee in which the infrastructure ensures every message is delivered to a consumer at least one time, but may deliver it more than once if an acknowledgment is lost or a retry fires. Consumers must therefore be *idempotent* — processing the same message twice must produce the same result as processing it once.

**Asynchronous messaging**
A communication pattern in which the sender emits a message and continues without blocking, rather than waiting for a response. The receiver processes the message independently, decoupling the two parties in time. Compare with *synchronous request/response*.

**Availability**
In the CAP theorem sense, the guarantee that every request to a non-failing node receives a response (though that response may not reflect the most recent write). High availability systems keep serving traffic even during network partitions or partial failures.

---

## B

**Backfill**
A one-time data-migration job that populates a new column, table, or store with historical records that existed before the new schema or service was introduced. Backfills run in parallel with live traffic and require care to avoid overloading the database or producing inconsistent intermediate states.

**Blast radius**
The maximum scope of damage a single failure, bug, or bad deployment can cause. A monolith has a large blast radius (one bad deploy can take down everything); a well-scoped microservice has a smaller one. Reducing blast radius is a primary reason to decompose systems.

**Build vs. buy**
The decision to develop a capability in-house versus purchasing or licensing an existing product or managed service. Building gives control and differentiation; buying (or using open-source) reduces time-to-market and shifts maintenance burden — but may introduce *vendor lock-in* or capability gaps.

---

## C

**CAP theorem**
Eric Brewer's theorem stating that a distributed data store can guarantee at most two of three properties simultaneously: **C**onsistency (every read reflects the latest write), **A**vailability (every request gets a response), and **P**artition tolerance (the system continues operating despite network partitions). Because partitions are unavoidable in practice, real systems must choose between CP (sacrifice availability) and AP (sacrifice strong consistency). See also *PACELC*.

**Cache invalidation**
The process of marking or removing a cached entry when the underlying data changes, so stale data is not served. Often cited as one of the two hard problems in computer science ("cache invalidation and naming things"). Strategies include TTL expiry, event-driven invalidation, and write-through updates.

**Cache-aside (lazy loading)**
A caching pattern where the application code checks the cache first; on a miss, it fetches from the database, writes the result into the cache, and returns it. The cache is populated on-demand rather than proactively. Easy to implement but risks a thundering herd on cold start.

**Cohesion**
The degree to which the elements inside a module or service belong together and serve a single, well-defined purpose. High cohesion means a service does one thing well; low cohesion (a "god service") mixes unrelated concerns and becomes hard to reason about. High cohesion and low *coupling* are the twin goals of good decomposition.

**Consistency**
In distributed systems, the guarantee that all nodes see the same data at the same time. *Strong consistency* means a read always returns the latest committed write. *Eventual consistency* means replicas will converge to the same value given enough time with no new writes. Not to be confused with the C in ACID, which means data transitions leave the database in a valid state.

**Constraint**
A hard boundary that a solution must not violate — regulatory requirements, budget caps, existing contracts, or team skill sets. Unlike criteria, constraints are binary: a design either satisfies them or is disqualified. Identifying constraints early prevents wasted evaluation effort.

**Conway's Law**
Melvin Conway's observation that organizations design systems that mirror their own communication structure. A company with three backend teams will tend to produce a system with three subsystems, regardless of whether that decomposition is technically ideal. The corollary: if you want a certain architecture, align your team structure to match.

**Cost of delay**
The economic value lost per unit of time by not delivering a capability. Explicitly quantifying cost of delay forces prioritization to account for time value — a medium-effort feature with high urgency may be worth more than a low-effort feature with no time pressure.

**Coupling**
The degree to which one module or service depends on the internals of another. Tight coupling means a change in one component forces a change in another; loose coupling means components interact only through stable, narrow interfaces. High coupling is the primary enemy of independent deployability.

**Criteria weighting**
The assignment of relative importance scores to evaluation criteria before scoring options in a *decision matrix*. Weighting forces explicit acknowledgment that not all criteria matter equally (e.g., operational cost may matter more than developer ergonomics for a given team).

---

## D

**Decision matrix**
A tabular tool for comparing architectural options against a set of weighted criteria. Each option receives a score per criterion; scores are multiplied by weights and summed to produce a total. The matrix surfaces tradeoffs visibly and makes implicit assumptions explicit. The numbers are aids to discussion, not oracles.

**Dedup key**
A unique identifier attached to a message or operation so that a consumer can detect and discard duplicate deliveries. Common in *at-least-once delivery* systems to achieve *idempotent* processing. Often implemented as a client-generated UUID stored in a "processed messages" table or cache.

**Dual write**
A migration technique in which an application writes to both the old and new data stores simultaneously, keeping them in sync during a transition period. It enables gradual cutover but introduces complexity around write ordering, partial failures, and consistency between stores.

---

## E

**Event-driven architecture**
An architectural style where components communicate by producing and consuming events — records of something that happened — rather than calling each other directly. Publishers emit events without knowing who (if anyone) will consume them, enabling loose coupling and easy extension. The tradeoff is increased operational complexity and harder end-to-end tracing.

**Eventual consistency**
A consistency model where writes propagate asynchronously to all replicas, and the system guarantees that, in the absence of new updates, all replicas will eventually converge to the same value. Suitable for workloads where stale reads are tolerable (shopping cart, social feed counts) but problematic where correctness depends on latest state (bank balances, inventory reservation).

**Evolutionary architecture**
An approach that treats architecture as something that changes incrementally over time in response to new information, rather than something designed completely upfront. Relies on *fitness functions* to detect architectural drift and on reversible, incremental changes to avoid big-bang rewrites.

**Expand-contract migration**
A zero-downtime schema or API change pattern with three phases: (1) *expand* — add the new column, endpoint, or field while keeping the old one; (2) migrate traffic and data to the new form; (3) *contract* — remove the old form once nothing depends on it. Ensures backward compatibility throughout.

**Exactly-once delivery**
A messaging guarantee that every message is delivered to the consumer exactly one time — no duplicates, no losses. True exactly-once is extremely difficult to achieve across distributed systems and usually relies on idempotency plus transactional commit coordination (e.g., Kafka transactions). In practice, most systems aim for at-least-once delivery plus idempotent consumers rather than true exactly-once.

---

## F

**Feature flag (feature toggle)**
A configuration mechanism that enables or disables a code path at runtime without a deployment. Flags allow dark launches, gradual rollouts, A/B tests, and instant kill-switches for problematic features. They accumulate as tech debt if not cleaned up after rollout.

**Fitness function**
An automated check — typically a test, metric threshold, or architectural analysis — that verifies the system continues to satisfy a specific architectural characteristic over time. Borrowed from evolutionary computation. Examples: a test that fails if a service's p99 latency exceeds 200ms, or a linting rule that prevents circular dependencies between modules.

---

## G

**GraphQL**
A query language and runtime for APIs in which clients specify exactly the shape and depth of data they need in a single request. Reduces over-fetching and under-fetching common in REST. Tradeoffs include complex caching (queries are dynamic), N+1 query risk on the server, and a steeper schema-design learning curve.

**gRPC**
A high-performance RPC framework from Google that uses Protocol Buffers for schema definition and HTTP/2 for transport. Strongly typed contracts, efficient binary serialization, and built-in streaming make it well-suited for internal service-to-service communication. Less human-readable than REST+JSON and requires more tooling.

---

## H

**Hot partition**
A condition in a partitioned or sharded system where a disproportionate fraction of traffic or data lands on a single shard or partition, exhausting its capacity while other shards sit idle. Common when the *shard key* is poorly chosen (e.g., keying by user ID when one user generates 80% of traffic). Mitigation includes key salting, sub-sharding, or adding per-key rate limits.

---

## I

**Idempotency**
The property of an operation such that applying it multiple times produces the same result as applying it once. Idempotent endpoints and consumers are safe to retry without side effects. Critical in distributed systems where at-least-once delivery, network retries, and timeouts make duplicate execution likely.

---

## M

**Managed service**
A cloud-provider-operated service (database, message queue, identity, etc.) where the provider handles provisioning, patching, scaling, and high availability. Reduces operational burden and *undifferentiated heavy lifting* but may introduce *vendor lock-in* and less fine-grained control.

**Message queue**
A durable intermediary that stores messages produced by one component until a consumer processes them. Decouples producers from consumers in time and rate. Examples: RabbitMQ, Amazon SQS, Redis Streams. Enables buffering, load leveling, and retry logic.

**Microservices**
An architectural style in which an application is structured as a collection of small, independently deployable services, each owning its own data and exposing a well-defined API. Benefits include independent scaling and deployment, technology heterogeneity, and small blast radius. Costs include distributed systems complexity, network overhead, and operational overhead per service.

**Modular monolith**
A single deployable application whose internal codebase is organized into well-defined, loosely coupled modules with enforced boundaries — but without the network boundary of microservices. Offers many of the maintainability benefits of microservices while avoiding distributed-systems complexity. A common stepping stone before (or instead of) full decomposition.

**Monolith**
An application deployed as a single unit, where all components share a process, memory space, and usually a single database. Simple to develop and test initially; becomes harder to scale, deploy safely, and maintain as it grows. Not inherently bad — many successful systems run monoliths at scale.

**Multi-tenancy**
An architecture in which a single running instance of an application serves multiple customers (tenants), with logical (or physical) separation of their data and configuration. Reduces infrastructure cost and operational overhead. Core challenge is ensuring strict *tenant isolation* so one tenant's data or behavior cannot affect another's.

**MVP cut**
The deliberate decision about which capabilities are required for an initial release (Minimum Viable Product) versus deferred to later iterations. Defining the MVP cut forces prioritization against user value, not engineering completeness, and prevents scope creep from delaying learning.

---

## N

**NoSQL**
A broad category of databases that depart from the relational/tabular model, trading some ACID guarantees or querying flexibility for improved scalability, schema flexibility, or specialized access patterns. Subcategories include document stores (MongoDB), key-value stores (Redis, DynamoDB), wide-column stores (Cassandra), and graph databases (Neo4j).

**Non-functional requirement (NFR)**
A requirement that specifies *how* a system behaves rather than *what* it does — performance, availability, security, maintainability, scalability, compliance. NFRs are often unstated until violated; surfacing them explicitly is essential before committing to an architecture.

---

## O

**Observability**
The degree to which the internal state of a system can be inferred from its external outputs. The three pillars are logs (discrete events), metrics (aggregated numeric measurements over time), and traces (end-to-end request paths across services). A system is observable when engineers can ask novel questions about its behavior without deploying new instrumentation.

**One-way door**
A decision that is difficult or impossible to reverse once made — migrating to a proprietary data format, choosing a specific database engine for a critical system, or committing to a particular API contract with external partners. One-way doors deserve disproportionate deliberation. Contrast with *two-way door*.

---

## P

**PACELC**
An extension of the *CAP theorem* by Daniel Abadi that addresses the latency/consistency tradeoff that exists even when the network is *not* partitioned. The theorem states: if there is a **P**artition, choose between **A**vailability and **C**onsistency; **E**lse (no partition), choose between **L**atency and **C**onsistency. More complete than CAP for evaluating real-world database behavior.

**Parallel change (expand-contract)**
See *Expand-contract migration*. "Parallel change" specifically emphasizes running old and new code paths simultaneously so the system remains functional throughout the transition.

**Partitioning**
The division of a dataset into disjoint subsets (partitions) that can be stored, indexed, or processed independently. Horizontal partitioning (splitting rows across nodes) is called *sharding*. Vertical partitioning (splitting columns or features into separate tables or services) is another form. Partitioning enables horizontal scale but requires careful key selection to avoid *hot partitions*.

**Pool vs. silo model**
Two approaches to *multi-tenancy* isolation. In the **pool model**, all tenants share the same database tables and infrastructure, differentiated only by a tenant ID column — operationally efficient but harder to isolate noisy neighbors. In the **silo model**, each tenant gets dedicated infrastructure (separate database, separate schema) — stronger isolation and easier compliance but higher cost and operational complexity.

**Polyglot persistence**
The practice of using multiple different database technologies within a single system, each chosen for the access patterns it serves best. A service might use PostgreSQL for transactional records, Redis for session caching, Elasticsearch for full-text search, and S3 for blob storage. Maximizes fit-for-purpose but increases operational surface area and complicates data consistency across stores.

---

## R

**Read-through cache**
A caching pattern where the cache itself is responsible for fetching from the database on a miss — the application always reads from the cache, and the cache delegates to the backing store as needed. Simplifies application code compared to *cache-aside* but requires a cache that supports this mode (e.g., Redis with a loader plugin, or a caching proxy).

**Replication**
The process of maintaining copies of data on multiple nodes for availability, durability, or read scaling. *Synchronous replication* waits for replicas to acknowledge writes before confirming to the client (stronger durability, higher latency). *Asynchronous replication* confirms immediately and propagates later (lower latency, risk of data loss on primary failure).

**REST (Representational State Transfer)**
An architectural style for HTTP APIs that treats server-side resources as addressable URLs and uses standard HTTP verbs (GET, POST, PUT, DELETE, PATCH) to operate on them. Stateless, widely understood, and easy to cache. Less efficient than *gRPC* for high-throughput internal calls and lacks a machine-readable contract by default (though OpenAPI fills that gap).

**Reversibility**
The ease with which an architectural decision can be undone or changed. Highly reversible decisions (swapping a logging library) can be made quickly; low-reversibility decisions (splitting a monolith's database) require more upfront analysis. Reversibility is a first-class input when deciding how much time to spend on a decision.

---

## S

**Second-order effects**
Consequences of an architectural decision that are not immediately obvious — the downstream, indirect, or emergent impacts. Choosing microservices has a first-order effect (independent deployability) and second-order effects (teams must now manage distributed tracing, service discovery, and contract testing). Failure to reason about second-order effects is a primary cause of architecture regret.

**Service boundary**
The explicit interface and contract between two services or modules — the seam where one unit of responsibility ends and another begins. Well-drawn service boundaries align with *domain boundaries* (business capabilities) and minimize the data and behavior that must cross them. Poorly drawn boundaries create chatty communication and tight *coupling* between services.

**Shadow read**
A migration technique in which both the old and new data stores are queried simultaneously; the old store's result is served to the user while the new store's result is compared (logged or shadowed) for correctness validation, without affecting production behavior. Allows testing the new store under real traffic before cutover.

**Shard key**
The field or composite of fields used to determine which shard a given piece of data belongs to. Choosing a good shard key is critical: it must distribute load evenly (avoiding *hot partitions*), align with the most common query patterns, and ideally be immutable. Poor shard key selection is hard to fix after the fact.

**Sharding**
A form of horizontal *partitioning* where data is split across multiple independent database nodes (shards), each responsible for a subset of the data. Enables horizontal scale beyond what a single node can handle. Introduces complexity around cross-shard queries, transactions, and rebalancing.

**SQL**
Structured Query Language — the standard language for relational databases (PostgreSQL, MySQL, SQLite, etc.). Relational databases enforce schemas, support ACID transactions, and enable powerful ad-hoc querying via joins. The right default for most transactional workloads; can be scaled further than commonly assumed before *NoSQL* alternatives are warranted.

**Strong consistency**
A guarantee that after a write completes, any subsequent read (from any node) will return that write's value. Requires coordination across replicas (consensus protocols like Paxos or Raft), which adds latency. Contrast with *eventual consistency*.

**Synchronous request/response**
A communication pattern where the caller sends a request and blocks until it receives a response. Simple to reason about and debug but creates temporal coupling — if the called service is slow or down, the caller is affected. Contrast with *asynchronous messaging*.

---

## T

**Team topology**
The organizational structure and interaction mode of engineering teams, as popularized by Skelton and Pais's book *Team Topologies*. Four fundamental team types (stream-aligned, platform, enabling, complicated-subsystem) and three interaction modes (collaboration, X-as-a-service, facilitating) shape how systems evolve. Closely related to *Conway's Law* — team structure and architecture co-evolve.

**Tech debt**
The accumulated cost of shortcuts, deferred improvements, and suboptimal decisions made to ship faster. Like financial debt, it accrues "interest" in the form of increased development friction, bug rate, and onboarding time. Not inherently bad — taking on intentional, tracked tech debt to meet a deadline is a valid tradeoff; untracked or unacknowledged debt is the problem.

**Tenant isolation**
The guarantee that one tenant in a *multi-tenant* system cannot access, affect, or observe another tenant's data or resources. Can be enforced at the data layer (row-level security, separate schemas), the network layer (separate VPCs or namespaces), or the application layer. Regulatory requirements (HIPAA, SOC 2, GDPR) often define the required isolation level.

**Total cost of ownership (TCO)**
The full lifecycle cost of an architectural choice, including initial build or licensing fees, ongoing operational costs (compute, storage, egress, support contracts), maintenance engineering time, and migration costs if the choice needs to change. Comparing TCO — not just upfront cost — is essential when evaluating *build vs. buy* or *managed service* options.

**Tradeoff**
An exchange in which gaining one desirable property requires sacrificing another. Architectural tradeoffs are unavoidable because desirable properties (consistency vs. availability, simplicity vs. scalability, speed of delivery vs. code quality) are often in tension. Explicitly naming tradeoffs — rather than pretending an option has only upsides — is the foundation of honest architecture evaluation.

**Transactional outbox**
A pattern for reliably publishing events alongside database writes without a distributed transaction. The application writes both its business data and a pending event record to the same local database transaction (the "outbox" table). A separate process (poller or CDC trigger) reads the outbox and publishes events to the message broker, then marks them sent. Guarantees events are never lost even if the broker is temporarily unavailable.

**Two-way door**
A decision that can be easily reversed or changed if it turns out to be wrong — choosing a logging framework, picking an internal variable naming convention, or selecting a pagination style for an internal API. Jeff Bezos popularized this framing: two-way door decisions should be made quickly, by the smallest appropriate group, without lengthy approval cycles. Contrast with *one-way door*.

---

## U

**Undifferentiated heavy lifting**
Operational work that does not contribute to a company's competitive differentiation — managing server patches, configuring load balancers, tuning replication, running a certificate authority. AWS popularized the phrase to justify using *managed services* so engineering effort concentrates on what makes the product unique.

---

## V

**Vendor lock-in**
The state of being so deeply dependent on a specific vendor's proprietary APIs, data formats, or services that switching to an alternative is prohibitively costly. Acceptable when the vendor's capability provides substantial value and the switching cost is understood and accepted upfront. Dangerous when it is accidental or when the vendor's roadmap or pricing diverges from your interests.

---

## W

**Weighted criteria** — See *Criteria weighting*.

---

*Last updated: 2026-06-13*
