# Backend Architecture Patterns — From Monolith to Event-Driven — Dictionary

Plain-English definitions for every term a learner meets across the ten rungs of the Backend Architecture Patterns guide, ordered alphabetically within thematic groups.

---

## A

**Accidental complexity** — Complexity introduced by the tools, languages, frameworks, or decisions a team makes, rather than by the problem itself. Unlike essential complexity, accidental complexity can be reduced by better choices. (Contrast: *essential complexity*.)

**ACID transactions** — A database guarantee: Atomicity (all-or-nothing), Consistency (invariants hold), Isolation (concurrent transactions don't interfere), Durability (committed data survives crashes). A single-database monolith can wrap a full business operation in one ACID transaction; distributed systems must give this up or approximate it.

**Architecture Decision Record (ADR)** — A short document that captures a single architectural decision: the context, the options considered, the choice made, and the consequences. ADRs build a durable log of *why* the system looks the way it does, which is invaluable when the team changes.

**At-least-once delivery** — A message-broker guarantee that every message will be delivered to consumers at least one time, but possibly more than once if a failure occurs before acknowledgment. Consumers must be idempotent to handle duplicates safely. (See also: *idempotent consumer*.)

**Audit trail** — A complete, immutable record of every change that occurred in a system and when. Event sourcing produces an audit trail automatically because the event log *is* the source of truth.

---

## B

**Backend-as-a-Service (BaaS)** — A cloud offering that replaces a custom-built backend with managed hosted services for common concerns (auth, database, file storage, push notifications). Typically paired with FaaS for custom logic. Firebase and Supabase are common examples.

**Big Ball of Mud** — A system with no recognizable structure: dependencies run in every direction, business logic is scattered everywhere, and no one can change one part without breaking another. The most common pattern in long-lived systems that grew without deliberate architecture.

**Blast radius** — The scope of harm caused when a component fails or a bad deployment goes out. Good architecture minimizes blast radius so that a failure in one module or service does not take down the whole system. (Covered in depth in the tradeoffs guide.)

**Bounded context** — A boundary within which a particular domain model is internally consistent and the same words mean the same things. A concept from Domain-Driven Design; in a modular monolith or microservices architecture, a module or service typically maps to one bounded context. (See the DDD guide for full treatment.)

**Business layer** — The middle layer in a layered architecture that contains domain logic, rules, and workflows. It sits between the presentation layer (above) and the data-access layer (below) and should have no knowledge of HTTP, SQL, or any specific I/O technology.

---

## C

**Cargo-cult architecture** — Adopting an architectural style (microservices, event sourcing, CQRS) because it is fashionable or because a famous company uses it, without understanding whether it solves an actual problem in your context. A leading cause of unnecessary operational pain.

**Choreography** — An event-driven coordination style where each service reacts to events published by other services and decides independently what to do next. There is no central coordinator; the workflow emerges from the sum of reactions. (Contrast: *orchestration*.)

**Clean Architecture** — An architecture style by Robert Martin (Uncle Bob) that organizes code in concentric rings: Entities at the center, then Use Cases, then Interface Adapters, then Frameworks and Drivers at the outermost ring. The Dependency Rule states that source code dependencies must point inward only. Functionally equivalent to hexagonal and onion architecture.

**Cold start** — The latency penalty a FaaS function pays when it is invoked for the first time or after having been idle long enough for the runtime to be torn down. The platform must spin up a new container or execution environment before running your code. A significant concern for latency-sensitive APIs.

**Command** — In CQRS and event-driven architecture, an instruction to the system to *do something* (create an order, cancel a subscription). A command may succeed or fail and typically targets a specific handler. (Contrast: *event*, *query*.)

**Command Query Responsibility Segregation (CQRS)** — An architectural pattern that uses separate models for reads (queries) and writes (commands). The write model handles state changes; the read model (often a denormalized projection) is optimized for query performance. CQRS and event sourcing are complementary but independent choices.

**Concentric layers** — The visual metaphor for Clean and Onion architectures: the most stable, framework-free domain code sits at the center; the most volatile infrastructure code sits at the outer edge. Dependencies always point inward, toward the center.

**Conway's Law** — The observation (Mel Conway, 1967) that organizations design systems that mirror their own communication structure. A corollary: if you want a microservices architecture, you need teams organized around the same service boundaries, or the architecture will drift back toward the team structure.

**Coupling** — The degree to which one component depends on the internals of another. Tight coupling means changing one component forces changes in others; loose coupling means components can evolve independently. Reducing coupling is a primary goal of almost every architectural pattern.

**Cost of change** — A measure of how much effort it takes to make a typical modification to a codebase. Well-structured code has a low cost of change; a big ball of mud has a high one, because every change ripples unpredictably.

---

## D

**Data-access layer (DAL)** — The bottom layer in a layered architecture, responsible for all communication with persistent storage (SQL queries, ORM calls, file I/O). It exposes a clean interface to the business layer and hides the specifics of storage technology.

**Data ownership per service** — A microservices principle: each service is the single authoritative owner of its data and exposes that data only through its API. No other service may read or write the database directly. This enforces loose coupling but requires careful design of cross-service queries.

**Dependency Inversion Principle (DIP)** — One of the SOLID principles: high-level modules should not depend on low-level modules; both should depend on abstractions. In hexagonal/clean architecture this means the domain core depends on interfaces (ports), not on concrete infrastructure (adapters).

**Dependency Rule** — In Clean Architecture specifically, the rule that source code dependencies must point inward only — from outer rings toward the inner rings, never the reverse. This prevents infrastructure concerns from polluting the domain.

**Deployment topology** — The physical or cloud arrangement of how software is run: how many processes, on how many machines, behind what load balancers, in what regions. Distinct from internal code structure; a monolith and a microservices system can share deployment topologies, and vice versa.

**Domain core** — The innermost, framework-free part of the codebase that contains business entities, rules, and use cases. In hexagonal/clean/onion architecture, the domain core has no dependency on databases, HTTP frameworks, or any external system.

**Downward dependency rule** — In layered architecture, the rule that each layer may only depend on the layer directly below it: presentation → business → data-access. Skipping layers or reversing the direction creates a leaky layer.

**Driven (secondary) adapter** — In hexagonal architecture, an adapter that the application drives outward to interact with secondary systems like databases, email providers, or message queues. It implements a port interface defined by the domain core.

**Driving (primary) adapter** — In hexagonal architecture, an adapter that receives input from the outside world (an HTTP controller, a CLI handler, a test harness) and calls into the application through a port. Also called the left-side or inbound adapter.

**Dual-write problem** — The hazard that arises when a service must write to two systems (its database and a message broker) in a single operation. If the first write succeeds but the second fails, the systems fall out of sync. Solved by the outbox pattern.

---

## E

**Enterprise Service Bus (ESB)** — The central integration hub in classic SOA: a single piece of middleware that routes messages between services and often applies transformations, enrichments, and routing logic. Criticized as a bottleneck and a place where business logic leaks into infrastructure ("smart pipes"). Microservices replaced ESBs with "dumb pipes" (simple brokers).

**Essential complexity** — Complexity inherent to the problem domain itself, which cannot be eliminated by better tools or design. All software must deal with some essential complexity; the goal of architecture is to contain it without piling on accidental complexity on top.

**Event** — A fact about something that already happened ("OrderPlaced", "PaymentFailed"). Events are immutable and past-tense. In event-driven architecture they decouple producers from consumers; in event sourcing they are the source of truth for state.

**Event-driven architecture (EDA)** — An architectural style where components communicate by publishing and reacting to events rather than calling each other directly. Enables temporal decoupling: the producer does not need the consumer to be running at the same moment.

**Event schema versioning** — The practice of managing changes to the structure of event payloads over time. Because events in an event store are immutable historical facts, adding, removing, or renaming fields requires a versioning strategy (envelope versioning, upcasting, or a schema registry) so old events remain readable.

**Event sourcing** — A persistence pattern in which the state of an entity is not stored directly, but derived by replaying a sequence of immutable domain events. The event log is the system of record; current state is a computed projection. Produces a natural audit trail and enables temporal queries.

**Event store** — The durable, append-only log that holds all domain events in an event-sourced system. Events are never updated or deleted; new events are always appended. The store must support ordered reads of all events for a given stream.

**Eventual consistency** — A consistency model where, after an update, all replicas or projections will converge to the same state *eventually*, but may be temporarily out of sync. Common in event-driven and microservices systems. (Contrast with the strong consistency of ACID transactions.)

**Evolutionary architecture** — An approach to architecture that treats structure as something that must adapt over time, guided by fitness functions that verify architectural properties automatically. Coined by Neal Ford, Rebecca Parsons, and Patrick Kua.

---

## F

**Fat controller anti-pattern** — A code smell in layered architecture where a presentation-layer controller or handler grows to contain business logic that should live in the business layer. The controller "knows too much," making the logic hard to test and reuse.

**Fitness function** — An automated check that verifies an architectural property is still satisfied as the codebase evolves. Examples: a test that fails if any module imports across a boundary, a performance test that asserts a p99 latency, a dependency analysis that enforces the dependency rule. Fitness functions make architectural constraints enforceable.

**Function-as-a-Service (FaaS)** — A serverless compute model where a developer deploys individual functions that are invoked by events (HTTP requests, queue messages, scheduled triggers, storage events). The platform handles provisioning, scaling, and teardown. AWS Lambda, Google Cloud Functions, and Azure Functions are the dominant offerings.

---

## G

**Granularity spectrum** — The range of possible service sizes, from a coarse-grained service covering a large business domain to a fine-grained microservice handling a single narrow operation. Choosing the wrong granularity is one of the most common microservices mistakes; too fine produces too much network overhead and operational complexity.

---

## H

**Hexagonal architecture** — Also called "ports and adapters." An architecture style where the application core (domain) sits at the center and interacts with the outside world only through explicitly defined ports (interfaces). All external concerns (database, HTTP, messaging) are implemented as adapters that plug into those ports. Invented by Alistair Cockburn.

**Hybrid architecture** — A real-world system that blends more than one architectural style. Most production systems are hybrids: a modular monolith with one or two extracted services, an event-driven core with synchronous endpoints for reads, etc.

---

## I

**Idempotent consumer** — A message consumer designed so that processing the same message more than once produces the same result as processing it once. Required for correctness under at-least-once delivery. Common techniques: deduplicate by message ID, use conditional database upserts, or make side effects naturally idempotent.

**In-process call** — A function or method call that stays within the same running process (no network hop, no serialization). Calls between modules in a monolith are in-process; calls between services are not. In-process calls are orders of magnitude faster and cannot produce partial failures due to network issues.

**In-process module communication** — The way modules within a modular monolith talk to each other: by calling public APIs across module boundaries, entirely in memory. This is the key advantage over microservices — no network, no serialization, no distributed-systems failure modes.

---

## L

**Layered architecture** — An architectural style that organizes code into horizontal layers (presentation, business, data-access) with a strict top-to-bottom dependency rule. Each layer knows only about the layer beneath it.

**Layers vs. tiers** — Layers are a *logical* concept (how code is organized); tiers are a *physical* concept (how processes are deployed). A three-layer application can be deployed as a single-tier monolith or as a three-tier distributed system. The confusion between these two axes is a common source of design errors.

**Leaky layer** — A layer that violates the downward dependency rule by exposing or depending on the concerns of the wrong layer — for example, a business layer that contains SQL, or a presentation layer that calls the database directly.

**Load balancer** — Infrastructure that distributes incoming traffic across multiple instances of a service. A stateless monolith can be scaled horizontally by running multiple replicas behind a load balancer, which requires externalizing all state (sessions, cache) so any replica can handle any request.

---

## M

**Managed ephemeral runtime** — The execution environment in serverless/FaaS: the cloud provider creates it on demand, runs your function, and can destroy it when idle. Developers do not provision or patch servers; the platform handles all lifecycle management.

**Materialized view** — A pre-computed, stored result of a query that is updated as the underlying data changes. In CQRS, read-side projections are often implemented as materialized views, optimized for specific query patterns without the overhead of joining normalized tables at query time.

**Message broker** — Middleware that receives messages from producers and delivers them to consumers, decoupling the two sides in time and space. Brokers provide durability, delivery guarantees, and fan-out. Kafka, RabbitMQ, and AWS SQS/SNS are common examples.

**Microservices** — An architectural style where a system is composed of many small, independently deployable services, each owning its own data and communicating over the network (typically HTTP/REST or async messaging). Each service can be built, deployed, and scaled independently.

**Modular monolith** — A single deployable unit whose internal code is organized into strongly bounded modules with enforced public APIs and hidden internals. Combines the deployment simplicity of a monolith with the structural discipline of service-oriented thinking. The recommended default before reaching for microservices.

**Module** — A logical unit of code with a clear responsibility, a stable public interface, and hidden internal implementation. In a modular monolith, modules are enforced by build tools or package structure so that cross-module access can only happen through the declared API.

**Module public API** — The narrow, intentionally exposed surface of a module through which other modules may interact with it. Everything else inside the module is an implementation detail. Keeping the public API small reduces coupling.

**Monolith** — A system deployed as a single executable or process. The term describes a *deployment topology*, not an internal structure; a monolith can be beautifully structured or a big ball of mud. Monolith strengths include operational simplicity, whole-codebase refactoring, no network failure modes, and atomic transactions.

---

## N

**N-tier architecture** — The physical deployment of a layered application across multiple separate processes or machines (e.g., a web server tier, an application server tier, a database tier). N-tier is a deployment style; layered architecture is the corresponding code organization style.

---

## O

**Onion Architecture** — An architecture style by Jeffrey Palermo similar to Clean and Hexagonal: concentric rings with the domain model at the center, domain services next, then application services, then the outer infrastructure ring. All dependencies point inward.

**Operational tax** — The ongoing cost of running and maintaining distributed services: container orchestration, service discovery, distributed tracing, monitoring, CI/CD pipelines per service, on-call burden for network failures. This tax is the primary reason not to decompose prematurely.

**Orchestration** — A coordination style where a central orchestrator (a workflow engine or a dedicated service) directs each step in a multi-service process, telling each participant what to do. Easier to reason about than choreography but creates a central coupling point. (Contrast: *choreography*.)

**Outbox pattern** — A solution to the dual-write problem: instead of writing directly to a message broker, a service writes its messages into an "outbox" table in the same database transaction as its domain data. A separate relay process reads the outbox and forwards messages to the broker, guaranteeing eventual delivery without distributed coordination.

---

## P

**Pay-per-use** — The billing model for serverless/FaaS: you pay only for the compute time your functions actually consume, not for idle capacity. At low or bursty traffic this is very cost-effective; at sustained high throughput, always-on servers often become cheaper.

**Pipeline / Pipes-and-Filters** — An architectural style where data flows through a sequence of processing steps (filters) connected by channels (pipes). Each filter reads from its input pipe, transforms the data, and writes to its output pipe. Common in ETL, data processing, build systems, and stream processing.

**Port** — In hexagonal architecture, an interface defined by the domain core that describes how it needs to interact with the outside world. Driving ports are called by the outside world; driven ports are called by the domain core to reach outward. Adapters implement ports.

**Ports and adapters** — The alternative name for hexagonal architecture. Ports are the interfaces; adapters are the pluggable implementations that connect the domain to real infrastructure.

**Presentation layer** — The outermost layer in a layered architecture, responsible for handling user input and displaying output. In a web application this is typically the HTTP controllers or GraphQL resolvers. It should delegate all business logic to the business layer.

**Publish/subscribe (pub/sub)** — A messaging pattern where producers publish events to a topic or channel, and multiple consumers subscribe independently. The producer has no knowledge of who is listening or how many consumers there are.

---

## Q

**Query** — In CQRS, a request for data that does not change state. Queries are handled by the read model, which is optimized for fast retrieval. (Contrast: *command*.)

---

## R

**Read projection** — A denormalized, query-optimized view of data, built by consuming a stream of events or commands and projecting them into a shape convenient for a specific UI or API. In event sourcing + CQRS, projections are rebuilt by replaying events.

**Resume-driven architecture** — Choosing technologies or patterns because they look impressive on a CV, not because they solve the actual problem. A close cousin of cargo-cult architecture.

**Reversibility** — The property of an architectural decision that measures how easily it can be undone or changed later. Preferring more reversible decisions reduces risk. (Covered in depth in the tradeoffs guide.)

---

## S

**Scale-to-zero** — A FaaS property where no compute resources are consumed (and no cost is incurred) when a function has not been invoked recently. The platform tears down the runtime; the next invocation pays a cold start penalty to bring it back up.

**Separation of concerns** — The principle that different responsibilities should live in different places in a codebase, so that each concern can change independently. The foundation of every architectural pattern in this guide.

**Service contract** — In SOA and microservices, the publicly committed interface of a service: its API shape, message formats, SLAs, and versioning policy. Other services depend on the contract, not on internal implementation details.

**Service orientation** — A design philosophy (underlying SOA and microservices) that structures systems as a collection of services with defined contracts, discoverable interfaces, and loose coupling. Services communicate over standard protocols.

**Serverless** — A cloud execution model where the developer writes functions or application code and the provider manages all server infrastructure, scaling, and runtime lifecycle. The term is slightly misleading — servers exist, but the developer does not manage them.

**Single deployable unit** — The defining characteristic of a monolith: the entire application is packaged and deployed as one artifact (a JAR, a binary, a container image). All code runs in a single process.

**Smart pipes vs. dumb pipes** — A design axis for inter-service communication. ESB-style SOA used "smart pipes" (the middleware transformed, routed, and enriched messages). Microservices prefers "dumb pipes" (brokers that simply transport bytes) and "smart endpoints" (services contain the logic).

**Snapshot** — In event sourcing, a periodic checkpoint that captures the current projected state of an entity so that replaying the entire event history from the beginning is not required on every load. Snapshots are a performance optimization, not a replacement for the event log.

**SOA (Service-Oriented Architecture)** — An enterprise architectural style from the 2000s that organized systems as loosely coupled services communicating over standard protocols, often mediated by an ESB. Microservices is a more fine-grained, decentralized evolution of SOA.

**Stateless replicas** — Multiple identical copies of an application that hold no local state between requests. Any replica can handle any request, making horizontal scaling (adding more replicas behind a load balancer) straightforward. Statelessness is a prerequisite for easy scaling of both monoliths and services.

**Step function / state machine** — In serverless architectures, a managed service (e.g., AWS Step Functions) that orchestrates sequences of FaaS function invocations, handling retries, timeouts, branching, and parallel execution. Necessary because individual functions are stateless and short-lived.

**Strangler-fig migration** — A migration pattern (named after the strangler fig tree) where you incrementally replace parts of an existing system by building new functionality alongside the old, gradually routing traffic away from the legacy until it can be removed. Safer than a big-bang rewrite.

**Stream processing** — Continuous, real-time processing of a sequence of events or records as they arrive, rather than in batches. Kafka Streams, Apache Flink, and Spark Streaming are common tools. A natural fit for event-driven architectures.

---

## T

**Team topology** — The way engineering teams are structured and how they interact. Per Conway's Law, team topology strongly influences system architecture; architecture and team design must be co-evolved. The *Team Topologies* book (Skelton & Pais) formalizes stream-aligned, platform, enabling, and complicated-subsystem team types.

**Temporal decoupling** — The property of an event-driven system where a message producer and its consumers do not need to be running at the same time. The broker durably stores the message until the consumer is ready to process it.

**Temporal query** — A query that asks "what was the state of this entity at a specific point in the past?" Event sourcing makes temporal queries straightforward: replay events up to a given timestamp.

**Three-tier deployment** — A physical architecture where an application is split across three tiers: a client (browser or mobile app), an application server, and a database server. The classic web application deployment model.

---

## V

**Vendor lock-in** — Dependence on a specific cloud provider's proprietary services or APIs in a way that makes switching providers costly. Serverless/FaaS architectures are particularly exposed to lock-in because function triggers, bindings, and managed services differ significantly between AWS, Azure, and GCP.

---

## W

**Well-structured monolith** — A monolith whose internals are organized with clear modules, enforced boundaries, and separation of concerns — as opposed to a big ball of mud. A well-structured monolith is often the correct starting point for a new system, and a prerequisite for successful later decomposition into services.

**Whole-codebase refactoring** — A refactoring operation that spans the entire codebase in a single atomic change (e.g., renaming a shared type, restructuring a module). Possible in a monolith because all code lives in one repository and deploys together. Extremely difficult in a microservices system where services are versioned and deployed independently.
