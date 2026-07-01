# Microservices — Service Boundaries & Inter-Service Communication — Dictionary

Every term used across the ten lessons of this guide, defined in plain English, roughly alphabetical.

---

- **Anticorruption layer**: A translation layer a service places between itself and an external system (or another bounded context) whose model it does not want to pollute its own. It converts the foreign model's concepts into the service's own ubiquitous language, acting as a protective membrane.

- **API gateway**: A single entry point that sits in front of all services and handles requests arriving from outside the system (north-south traffic). It owns cross-cutting concerns such as authentication, TLS termination, rate limiting, and request routing so that individual services don't each have to re-implement them.

- **At-least-once delivery**: A message-delivery guarantee where the broker ensures every message reaches its consumer but may deliver it more than once if an acknowledgement is lost. Consumers must be idempotent to handle duplicate deliveries safely.

- **At-most-once delivery**: A message-delivery guarantee where the broker fires and forgets — the message is delivered zero or one times, never retried on failure. Appropriate when losing an occasional message is acceptable and duplicates are more harmful than losses.

- **Asynchronous communication**: A communication style in which the caller sends a message (to a queue or event stream) and continues without waiting for a response. Removes temporal coupling and improves resilience at the cost of eventual consistency and added complexity around ordering and error handling.

- **Backend for frontend (BFF)**: A specialised API gateway built for one specific client type (mobile app, web app, third-party partner). Rather than one generic gateway serving all clients, each BFF shapes responses and aggregates calls to fit exactly what its client needs.

- **Backpressure**: A mechanism by which a downstream consumer signals to an upstream producer that it cannot keep up, slowing or pausing the inflow of work. Without backpressure, a fast producer can overwhelm a slow consumer, filling queues until the system fails.

- **Big-bang rewrite**: Replacing an entire legacy system in one large cutover rather than incrementally. Widely considered high-risk because the old system continues to evolve while the rewrite is in progress, and there is no safe rollback path once the switch is thrown.

- **Bounded context**: A named boundary within a domain model in which a particular ubiquitous language is consistent and precise. The same word ("Order") can mean different things in different bounded contexts; the boundary is where the meaning changes.

- **Bulkhead**: A resilience pattern, named after the watertight compartments in a ship's hull, that isolates pools of resources (threads, connections) per downstream dependency. A slow or failing dependency exhausts only its own pool rather than starving the entire service.

- **Business capability**: A stable, technology-agnostic description of something the organisation can do — "process a payment," "manage inventory," "send notifications." Business capabilities change more slowly than organisational structures and are a reliable axis for slicing service boundaries.

- **Cascading failure**: A failure mode in which one slow or unavailable service causes its callers to block, exhausting their thread pools, which then makes them unavailable to their callers, and so on up the call chain until a large portion of the system is down.

- **Change data capture (CDC)**: A technique that reads a database's internal transaction log (e.g., Postgres WAL) to detect every row-level insert, update, or delete and publishes those changes as events to downstream consumers. Allows the transactional outbox pattern to be implemented without polling, and is the reliable mechanism for keeping derived data stores in sync.

- **Choreography**: A saga coordination style in which each service listens for events and decides what to do next, with no central controller. The overall workflow emerges from the chain of reactions; it is loosely coupled but harder to visualise holistically.

- **Circuit breaker**: A resilience wrapper that tracks failure rates for calls to a dependency and, once a threshold is exceeded, "opens" to stop sending requests for a cool-down period. This gives the failing dependency time to recover and prevents the caller from wasting resources on calls it knows will fail.

- **Client-side load balancing**: A load-balancing approach in which the calling service itself holds a list of available instances (from a service registry) and chooses which instance to send each request to. Removes the need for a dedicated load-balancer hop on every east-west call.

- **Cohesion**: The degree to which the responsibilities inside a service belong together — how related and focused its code and data are. High cohesion means a service does one thing well; low cohesion means it is a grab-bag of unrelated concerns that should probably be split.

- **Command**: A message that tells another service to do something specific — it carries intent and expects an outcome. Unlike an event, a command is addressed to a specific recipient and implies a request for action, not a notification that something has happened.

- **Compensating transaction**: A business-level action that semantically reverses a previously completed step in a saga when a later step fails. Because the earlier step's database transaction is already committed, you cannot roll it back — you instead execute a new operation that undoes its business effect (e.g., issue a refund to reverse a charge).

- **Context map**: A diagram or document that shows all the bounded contexts in a system, their relationships, and the integration patterns used between them (shared kernel, anticorruption layer, customer-supplier, etc.). It makes inter-team dependencies explicit.

- **Conway's Law**: The observation that system designs tend to mirror the communication structures of the organisations that build them. Teams building microservices should therefore be organised around business capabilities (the "Inverse Conway Maneuver"), so that the resulting team communication boundaries align with desired service boundaries.

- **Correlation ID**: A unique identifier attached to a request at its entry point and propagated through every service call that request triggers. It links all the logs, spans, and events for one logical operation together, making distributed debugging possible.

- **Coupling**: The degree to which one service depends on the internals of another. Low coupling means services can be deployed, changed, and scaled independently; high coupling means changing one service risks breaking another.

- **Cross-cutting concern**: A behaviour needed by many services — authentication, logging, tracing, rate limiting, TLS — that is unrelated to any service's own business logic. These are best handled once, at the API gateway or service mesh, rather than duplicated across every service.

- **Cross-service JOIN**: Combining data from two services' data stores in a single query. In a microservices architecture this is forbidden at the database layer; services must either denormalise data, materialise views via events, or accept that some queries require multiple API calls followed by application-level assembly.

- **Data duplication**: Intentionally storing a copy of data in a service that does not own it, so that service can answer queries without calling across a boundary. Accepted as a necessary trade-off in microservices; consistency is maintained through events rather than shared tables.

- **Data ownership**: The principle that exactly one service is the authoritative source of truth for a given piece of data. All other services that need that data read it via the owning service's API or a published event — never by reaching into its database directly.

- **Database per service**: The pattern where each service has its own private data store, inaccessible to other services. This enforces data ownership, allows each service to choose the best storage technology for its needs, and prevents tight deployment coupling through a shared schema.

- **Denormalization**: Storing redundant or pre-joined copies of data to make reads faster or to avoid cross-service calls. Accepted practice in microservices and event-sourced systems, where normalisation would require joins across service boundaries.

- **Distributed monolith**: A system deployed as multiple separate processes that are nonetheless so tightly coupled — through a shared database, synchronous chains, or shared libraries with business logic — that they must be deployed together and fail together. The worst of both worlds: the operational complexity of microservices with none of the independence.

- **Distributed tracing**: A technique for following a single request across multiple services by propagating trace context (trace ID and span IDs) in every inter-service call. A tracing backend assembles the individual spans into a waterfall view, revealing exactly where time is spent and where failures occur.

- **Distributed transaction**: A transaction that spans multiple services or databases and must be atomic across all of them. Classical mechanisms (two-phase commit) are available but introduce blocking and failure modes that make them impractical in most microservices architectures; sagas are the preferred alternative.

- **Domain-driven design (DDD)**: A software design approach that centres the domain model and the language of domain experts as the primary drivers of design decisions. It introduces concepts such as bounded contexts, ubiquitous language, aggregates, and context maps, which directly inform how microservice boundaries should be drawn.

- **Dual-write problem**: The problem of needing to update two separate systems (e.g., a database and a message queue) atomically, without a distributed transaction. If the first write succeeds and the second fails, the two systems are inconsistent. The transactional outbox pattern is the standard solution.

- **East-west traffic**: Service-to-service communication within the system's internal network. As opposed to north-south traffic (external client to gateway), east-west calls are typically higher volume, lower latency, and handled by service meshes or internal load balancers.

- **Eight fallacies of distributed computing**: A classic list of assumptions that programmers new to distributed systems falsely make: the network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology doesn't change; there is one administrator; transport cost is zero; the network is homogeneous. Each fallacy represents a real failure mode that synchronous microservice calls must plan for.

- **Event**: A message that records something that has already happened — a fact about the past ("OrderPlaced," "PaymentFailed"). Events are broadcast to any interested subscriber; unlike commands, they do not tell a specific service what to do and do not presume a particular receiver.

- **Event stream**: An ordered, durable, append-only log of events (as in Apache Kafka or a similar log-structured broker) that consumers can read from any offset. Unlike a queue, events are not removed after consumption, allowing multiple independent consumers to process the same event at their own pace.

- **Exactly-once delivery**: A guarantee that a message is delivered and processed precisely once. True exactly-once semantics are extremely hard and expensive to achieve end-to-end in distributed systems; most practical systems aim for at-least-once delivery combined with idempotent consumers.

- **Expand-contract migration**: A safe schema or API migration strategy: first expand (add the new field/endpoint alongside the old), wait until all consumers have migrated to the new version, then contract (remove the old). Avoids breaking changes by ensuring backward compatibility during the transition period.

- **Exponential backoff**: A retry strategy where the wait time between successive attempts grows multiplicatively (e.g., 1 s, 2 s, 4 s, 8 s). This reduces load on a struggling downstream service by spacing out retries rather than hammering it continuously.

- **Façade**: In the strangler-fig pattern, a routing layer placed in front of the legacy system that intercepts calls and progressively redirects them to the new implementation as features are extracted. The façade hides the migration from clients, giving them a stable interface throughout.

- **Fallback**: A degraded but acceptable response returned when a service call fails or a circuit breaker is open. A fallback might be a cached result, a default value, or a simplified response — anything that keeps the calling service functional rather than failing entirely.

- **Feature flag**: A configuration switch that enables or disables a behaviour at runtime without a code deployment. Used in migrations and parallel runs to route a percentage of traffic to a new implementation, enabling gradual rollout and instant rollback if problems arise.

- **Graceful degradation**: The ability of a service to return a reduced but still useful response when a dependency is unavailable, rather than failing entirely. For example, a product page that omits live reviews rather than returning a 500 when the reviews service is down.

- **gRPC**: A high-performance, binary, contract-first RPC framework that uses Protocol Buffers for serialisation and HTTP/2 for transport. Offers strong typing, generated client code, bidirectional streaming, and lower overhead than JSON/REST — commonly used for east-west synchronous calls between services.

- **Health check**: An endpoint (or probe) that a service exposes so that infrastructure (a load balancer, Kubernetes) can determine whether the service instance is alive and ready to serve traffic. Typically returns a simple status code and, optionally, diagnostic information.

- **Idempotency**: The property of an operation that can be applied multiple times without changing the outcome beyond the first application. An idempotent consumer can safely receive the same message more than once (as happens with at-least-once delivery) without producing duplicate side effects.

- **Idempotency key**: A unique identifier (usually provided by the caller) that a service stores so it can detect and deduplicate repeated requests. On receiving a request whose key it has already processed, the service returns the original result without re-executing the operation.

- **Independently deployable**: The ability to release a new version of one service into production without coordinating a simultaneous deployment of any other service. This is the defining property of a true microservice; if services must be deployed together, a coupling problem exists.

- **Jitter**: Random noise added to retry delays or circuit-breaker timeouts to prevent multiple clients from retrying in lockstep, which would recreate the original spike of traffic. Typically implemented as a random fraction of the computed backoff delay.

- **Liveness probe**: An infrastructure check that answers "Is this process still alive?" A failing liveness probe causes the orchestrator (e.g., Kubernetes) to kill and restart the container. Contrasted with readiness: a process can be live but not yet ready to serve traffic.

- **Logs**: Timestamped, human-readable (or structured) records of discrete events emitted by a service. The oldest form of observability; in a distributed system, logs must carry correlation IDs to be useful across service boundaries.

- **Message ordering**: The guarantee (or lack thereof) that messages are delivered to consumers in the order they were produced. Total ordering across all partitions is expensive; most brokers offer ordering within a partition or key. Services that require strict ordering must design their partitioning strategy carefully.

- **Message queue**: A durable buffer between a producer and one or more consumers. Messages are placed on the queue by the producer and pulled off by a consumer; once consumed, a message is typically removed from the queue (unlike an event stream's log).

- **Metrics**: Numeric measurements collected over time about a service's behaviour — request rates, error counts, durations, queue depths. Metrics are the primary tool for alerting and dashboarding; they answer "is the system healthy right now?"

- **Microservice**: A small, independently deployable service that owns a single business capability and its own data. It communicates with other services over the network, can be deployed, scaled, and replaced independently, and is typically owned end-to-end by a small team.

- **Modular monolith**: A single deployable unit that is internally structured into well-defined modules with clear interfaces and no direct cross-module data access. It preserves the simplicity of a monolith while imposing the kind of boundary discipline that makes a later migration to microservices tractable.

- **Monolith**: A single-process application in which all components are compiled and deployed together. Not inherently bad — for small teams and early products it is often the right choice — but it becomes a constraint when independent team scaling or deployment velocity is needed.

- **Network call vs function call**: A function call is in-process: near-zero latency, guaranteed execution, and part of the same transaction. A network call crosses a process boundary: it can be slow, fail silently, time out, or succeed on the remote side but appear to fail on the caller's side. This distinction is the root of nearly all distributed systems complexity.

- **North-south traffic**: Traffic flowing between external clients (browsers, mobile apps, third-party systems) and the system's edge (API gateway or load balancer). Typically lower volume, higher latency, and subject to stronger authentication and rate-limiting policies than east-west traffic.

- **Observability**: The degree to which the internal state of a distributed system can be inferred from the outputs it produces — traces, metrics, and logs. A highly observable system lets engineers diagnose a failure without modifying the code or deploying a new version.

- **Operational tax**: The ongoing cost in complexity — deployment pipelines, network configuration, service discovery, distributed tracing, eventual consistency — that every microservice boundary introduces. The benefits must outweigh this tax, which is why small teams should default to a monolith.

- **Orchestration**: A saga coordination style in which a central orchestrator service explicitly tells each participant what to do next and tracks the overall state of the saga. Easier to visualise and debug than choreography, but introduces a new central component that can become a bottleneck or coupling point.

- **Parallel run**: Running the old implementation and the new implementation simultaneously for the same traffic, comparing their outputs. Allows validation of the new implementation under real load before cutting over, and provides a safety net for rollback.

- **Partial failure**: The condition in which some components of a distributed system are functioning while others are not. Unlike an in-process crash, a partial failure can leave a system in an ambiguous, degraded state; designing for it explicitly (with timeouts, circuit breakers, fallbacks) is essential.

- **Percentile latency**: Latency measured at a specific percentile of the distribution (e.g., p50, p95, p99) rather than the average. The 99th percentile (p99) represents the experience of the slowest 1% of requests; important because averages hide the long tail.

- **Publish/subscribe (pub/sub)**: A messaging pattern in which producers publish events to a topic without knowing who will consume them, and consumers subscribe to topics of interest without knowing who produced the events. Decouples producers from consumers in both time and identity.

- **Rate limiting**: A control mechanism that caps how many requests a client (or service) can make in a given time window, protecting downstream services from being overwhelmed. Typically enforced at the API gateway for inbound traffic.

- **Read replica**: A read-only copy of a database that is kept in sync with the primary (usually asynchronously). Used to offload read traffic from the primary, but introduces replication lag — reads from the replica may be slightly stale.

- **Readiness probe**: An infrastructure check that answers "Is this service ready to accept traffic?" A service can be live (passing liveness) but not yet ready — still warming up caches, running migrations, or waiting for dependencies. A failing readiness probe removes the instance from the load balancer without killing it.

- **Request/response**: The synchronous communication pattern where one service sends a request and blocks waiting for a reply. Simple and easy to reason about but introduces temporal coupling — if the responder is slow or down, the caller is directly affected.

- **REST (Representational State Transfer)**: An architectural style for distributed systems, typically implemented over HTTP, where resources are addressed by URLs and manipulated with standard HTTP verbs (GET, POST, PUT, DELETE). Widely understood and well-supported, but text/JSON payloads are verbose compared to binary alternatives like gRPC.

- **Retry**: Repeating a failed request in the hope that the failure was transient. Retries must be combined with idempotency (to avoid duplicate side effects), exponential backoff (to avoid hammering a struggling service), and jitter (to avoid synchronised retry spikes).

- **Retry storm**: A failure amplification pattern where many clients simultaneously retry failed requests, flooding a recovering service with more traffic than it can handle, preventing it from recovering. Avoided with exponential backoff, jitter, and circuit breakers.

- **Rollback**: Reverting to a previous known-good state — either a previous code version, a feature flag toggle, or a compensating transaction in a saga. Safe rollback at each step is a key property of a healthy strangler-fig migration.

- **Saga**: A pattern for managing a long-running, multi-step business process that spans multiple services, using a sequence of local transactions and compensating transactions instead of a single distributed transaction. Sagas can be coordinated via choreography or orchestration.

- **Server-side load balancing**: A load-balancing approach in which a dedicated infrastructure component (hardware load balancer, cloud load balancer, or a service mesh sidecar) distributes traffic across available instances. The calling service knows only the single address of the load balancer, not the individual instances.

- **Service boundary**: The interface line around a service — what it owns, what it exposes, and what it depends on from outside. Well-drawn boundaries produce high cohesion inside and low coupling across; poorly drawn boundaries lead to chatty synchronous chains and hidden data dependencies.

- **Service discovery**: The mechanism by which services find the network addresses of other services at runtime. Because instances start and stop dynamically, addresses cannot be hardcoded; instead, services register themselves and look up their dependencies in a service registry.

- **Service mesh**: An infrastructure layer (typically implemented as sidecar proxies alongside each service instance) that handles east-west communication concerns — mTLS, retries, timeouts, circuit breaking, observability — without requiring each service to implement them. The mesh makes service-to-service policies configurable and observable at the infrastructure level.

- **Service registry**: A directory that tracks the live instances of every service, their addresses, and health status. Services register on startup and deregister on shutdown; discovery clients query the registry to find a healthy instance.

- **Shadow read**: A migration technique where both the old and new data stores are queried for the same read, but only the old store's result is returned to the caller. The new store's result is compared in the background to validate correctness before cutting over.

- **Shared database trap**: The anti-pattern of having multiple services read from and write to the same database schema. It creates hidden coupling — changing a table schema can break other services, and deployments must be coordinated — effectively turning a distributed system into a distributed monolith.

- **Shared kernel**: A DDD integration pattern where two bounded contexts agree to share a small, carefully controlled subset of the domain model. Both teams own and co-maintain this shared code; it requires close coordination and is appropriate only when the shared model is genuinely stable.

- **Single point of failure (SPOF)**: A component whose failure brings down the entire system. SPOFs are eliminated through redundancy (multiple instances), failover, and circuit breakers. An API gateway or centralised service registry that runs as a single instance is a common accidental SPOF.

- **Span**: The unit of work in a distributed trace — a named, timed operation within one service. Spans have a start time, duration, and status, and can be nested (parent span containing child spans). A full trace is a tree of spans across all services that handled a request.

- **Strangler-fig pattern**: An incremental migration strategy where new functionality is built as separate services alongside the legacy monolith, and traffic is progressively redirected via a façade as features are extracted. Named after the strangler fig vine, which grows around a host tree and eventually replaces it. The monolith shrinks incrementally rather than being replaced all at once.

- **Synchronous communication**: A communication style in which the caller sends a request and blocks — waiting for a response before continuing. The simplest mental model, but it creates temporal coupling: the caller's availability is tied to the callee's.

- **Tail latency**: The latency at the high end of the distribution — typically p99 or p999. In a system that makes fan-out calls (calling multiple services and waiting for all to respond), the overall latency is determined by the slowest call, making tail latency a critical metric.

- **Temporal coupling**: A form of coupling where two services must both be available at the same moment for an operation to succeed. Synchronous (request/response) communication creates temporal coupling; asynchronous messaging breaks it, at the cost of eventual consistency.

- **Timeout**: A maximum duration a caller is willing to wait for a response before giving up and returning an error. Setting timeouts is mandatory for every network call; without them, slow dependencies cause caller threads to block indefinitely, leading to cascading failure.

- **TLS termination**: The process of decrypting inbound TLS (HTTPS) traffic and passing plaintext onward to internal services. Typically performed at the API gateway or load balancer, so that internal east-west traffic can use lighter-weight mutual TLS (mTLS) via a service mesh, rather than each service managing its own certificates.

- **Trace context**: The set of identifiers (trace ID, parent span ID) propagated in request headers from service to service, enabling a tracing backend to reconstruct the full call tree. W3C Trace Context is a standard format for this propagation.

- **Transactional outbox**: A pattern that solves the dual-write problem by writing the event to an "outbox" table in the same database transaction as the business data update. A separate process then reads the outbox and publishes the events to the message broker, guaranteeing that the event is emitted if and only if the database write committed.

- **Two-phase commit (2PC)**: A classic distributed transaction protocol in which a coordinator asks all participants to prepare (phase one) and then, if all agree, tells them all to commit (phase two). Provides strong atomicity but requires all participants to be available simultaneously and can leave participants blocked if the coordinator fails.

- **Ubiquitous language**: The shared, precise vocabulary agreed upon by the development team and domain experts within a bounded context. Code, conversations, and documentation all use the same terms; when the language drifts from the model, it signals that boundaries may need revisiting.
