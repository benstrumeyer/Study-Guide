# Cloud Design Patterns & Well-Architected — Dictionary

**ambassador pattern** — A helper service deployed alongside a client (often as a sidecar) that proxies network calls to remote services, handling concerns like retries, monitoring, and TLS on the client's behalf so the client code stays simple.

**anti-corruption layer** — A translation layer placed between a new system and a legacy or external system so each side can keep its own model; it prevents the legacy system's data model and semantics from "leaking" into and corrupting the new system's design.

**anti-pattern** — A common response to a recurring problem that looks like a reasonable solution but is ineffective or counterproductive, typically producing more problems than it solves; the mirror image of a design pattern.

**auto-healing** — The automated detection and remediation of unhealthy instances (e.g., via health checks) by restarting, replacing, or rerouting traffic away from them without human intervention.

**backpressure** — A mechanism by which a downstream consumer signals an upstream producer to slow down or stop sending work when the consumer cannot keep up, preventing resource exhaustion or unbounded queue growth.

**big-bang rewrite** — Replacing an entire legacy system with a new system in one large, all-at-once cutover rather than incrementally; contrasted with incremental approaches like the strangler fig pattern because of its high risk and long time-to-value.

**bulkhead** — A pattern that isolates elements of an application into pools so that if one fails, the others continue to function; named after the sectioned compartments of a ship's hull that keep a breach in one section from sinking the whole vessel.

**cache-aside** — A caching pattern where the application code is responsible for loading data into the cache on a miss (read from the store, then populate the cache) and for invalidating or updating the cache on writes.

**cache invalidation** — The process of removing or marking stale entries in a cache so that subsequent reads fetch fresh data from the source of truth instead of returning outdated values.

**cargo-culting** — Adopting a practice, pattern, or tool because others use it or because it worked in a different context, without understanding why it works or whether it fits the current problem.

**cascading failure** — A failure that propagates from one component to others, often because a failing or slow dependency causes callers to exhaust their own resources (threads, connections, memory), taking down otherwise-healthy parts of the system.

**choreography** — A style of coordinating a distributed workflow (such as a saga) where each service publishes and reacts to events independently, with no central coordinator directing the sequence.

**circuit breaker** — A pattern that stops an application from repeatedly attempting an operation likely to fail (e.g., calling a failing downstream service), allowing it to continue without waiting for the fault to be fixed or wasting resources while the fault persists.

**command-query separation** — A design principle stating that a method should either perform an action (a command that changes state) or return data (a query that reads state), but not both; the conceptual root of CQRS.

**commodity hardware failure** — The expectation, foundational to distributed system design, that ordinary (non-specialized) hardware will fail regularly at scale, so software must be designed to tolerate and route around individual machine failures rather than assume reliable hardware.

**competing consumers** — A pattern where multiple consumers read from the same message queue concurrently, each processing a different message, to distribute work and increase throughput and availability.

**compensating transaction** — An operation that undoes the effect of a previously completed step in a distributed transaction (such as a saga) when a later step fails, since a true rollback across services isn't possible.

**cost optimization** — One of the Well-Architected Framework pillars: the ability to run workloads that deliver business value at the lowest price point, avoiding unnecessary spend and matching supply to demand.

**CQRS (Command Query Responsibility Segregation)** — A pattern that separates the models used to update data (commands) from the models used to read data (queries), allowing each side to be optimized, scaled, and evolved independently.

**cross-cutting concern** — A functionality (such as logging, authentication, retries, or monitoring) that applies across many parts of a system rather than belonging to a single module, often factored out into shared infrastructure like a sidecar or ambassador.

**deep health check** — A health check that verifies not just that a service process is running but that its critical dependencies (database, downstream services, etc.) are also reachable and functioning.

**design pattern** — A reusable, named solution to a commonly occurring problem within a given context, capturing proven structure and tradeoffs so it can be applied without re-deriving the solution from scratch.

**eventual consistency** — A consistency model in which, given no new updates, all replicas of a piece of data will eventually converge to the same value, but may return stale or divergent reads in the meantime.

**exponential backoff** — A retry strategy that increases the delay between successive retry attempts exponentially (e.g., doubling each time), reducing load on a struggling service and lowering the chance of synchronized retry storms.

**Fallacies of Distributed Computing** — A set of assumptions engineers new to distributed systems often mistakenly believe to be true (e.g., "the network is reliable," "latency is zero," "bandwidth is infinite," "the network is secure"), each of which leads to fragile designs when it inevitably proves false.

**facade** — A pattern that provides a single, simplified interface to a more complex subsystem or set of interfaces, hiding internal complexity from the consumer.

**health endpoint monitoring** — A pattern where an application exposes an endpoint that external tools can poll to check its status, enabling automated detection of unhealthy instances.

**horizontal scaling** — Increasing capacity by adding more instances/machines running in parallel, as opposed to vertical scaling, which increases the resources of a single instance.

**idempotency** — A property of an operation such that performing it multiple times has the same effect as performing it once, which is essential for safely retrying operations in the presence of failures or duplicate messages.

**jitter** — Random variation added to retry delay intervals (often combined with exponential backoff) to prevent many clients from retrying in synchronized waves, which would otherwise overwhelm a recovering service.

**liveness check** — A health check that answers "is this instance still running/alive," used to detect and restart instances that have hung or crashed, distinct from readiness.

**metered cost** — A pricing model in which usage is measured and billed based on actual consumption (e.g., compute-hours, requests, storage), as opposed to a fixed cost regardless of usage; central to cloud cost optimization.

**operational excellence** — One of the Well-Architected Framework pillars: the ability to run and monitor systems to deliver business value and to continually improve supporting processes and procedures.

**orchestration** — A style of coordinating a distributed workflow (such as a saga) where a central coordinator directs each participant through the sequence of steps, as opposed to choreography's decentralized event reactions.

**paved road** — An officially supported, well-documented, easy default path (tooling, infrastructure, patterns) that teams are encouraged to use, making the recommended approach also the easiest one to adopt.

**performance efficiency** — One of the Well-Architected Framework pillars: the ability to use computing resources efficiently to meet requirements and to maintain that efficiency as demand and technology evolve.

**pillar tradeoff** — The recognition within the Well-Architected Framework that optimizing for one pillar (e.g., cost) can come at the expense of another (e.g., reliability or performance), requiring deliberate, context-specific balancing rather than maximizing every pillar simultaneously.

**queue-based load leveling** — A pattern that uses a queue as a buffer between a task and a service it invokes, smoothing intermittent heavy loads so the service processes work at a manageable, sustainable rate.

**read model** — In CQRS, the data representation optimized for queries, often denormalized or shaped specifically for how the data will be read, separate from the write model.

**read-through cache** — A caching pattern where the cache itself is responsible for loading data from the underlying store on a miss, so the application always talks to the cache rather than managing the load logic itself.

**readiness check** — A health check that answers "is this instance ready to receive traffic," used (e.g., by load balancers or orchestrators) to avoid routing requests to instances that are alive but not yet able to serve, distinct from liveness.

**reference architecture** — A documented, vetted template or blueprint for solving a class of problems, showing recommended components and their relationships to guide consistent, proven implementations.

**reliability pillar** — One of the Well-Architected Framework pillars: the ability of a workload to perform its intended function correctly and consistently, including recovering from failures and meeting demand.

**retry pattern** — A pattern where an application transparently retries a failed operation, on the expectation that the cause of failure may be transient and the operation could succeed on a subsequent attempt.

**retry storm** — A cascading overload condition where many clients simultaneously and repeatedly retry failed requests against a struggling service, amplifying load and delaying or preventing its recovery.

**rolling deployment** — A deployment strategy that gradually replaces instances of the previous version of an application with the new version, a few at a time, to minimize downtime and allow early detection of problems.

**saga pattern** — A pattern for managing data consistency across services in a distributed transaction by breaking it into a sequence of local transactions, each with an associated compensating transaction to undo its effect if a later step fails.

**security pillar** — One of the Well-Architected Framework pillars: the ability to protect data, systems, and assets while delivering business value through risk assessments and mitigation strategies.

**service mesh** — A dedicated infrastructure layer (often implemented via sidecars) that manages service-to-service communication, providing traffic management, observability, and security uniformly across a set of services.

**shallow health check** — A health check that only verifies the service process itself is running and responsive, without checking the health of its downstream dependencies; faster but less thorough than a deep health check.

**sidecar pattern** — A pattern that deploys components of an application into a separate process or container running alongside the main application on the same host, providing supporting features (like logging, config, or networking) without being tightly coupled to the primary component's code.

**staleness** — The degree to which cached or replicated data has diverged from the current true value in the source of truth, typically as a result of caching or eventual consistency.

**strangler fig pattern** — A pattern for incrementally migrating a legacy system by gradually replacing specific pieces of functionality with new services, routing traffic to the new implementation piece by piece until the legacy system can be retired; named after the strangler fig vine that grows around and eventually replaces its host tree.

**sustainability pillar** — One of the Well-Architected Framework pillars: the ability to minimize the environmental impacts of running cloud workloads, including energy efficiency and resource utilization.

**throttling** — A pattern that limits the rate of requests a client or component can make (or a service will accept), protecting a system from being overwhelmed and ensuring fair resource usage across consumers.

**timeout pattern** — A pattern where an operation is bounded by a maximum wait time, so a caller does not block indefinitely waiting on a slow or unresponsive dependency and can instead fail fast or fall back.

**two-phase commit** — A distributed transaction protocol in which a coordinator first asks all participants to prepare (vote) and then, if all agree, tells them to commit (or aborts if any disagree), ensuring atomicity across multiple resources at the cost of blocking and reduced availability.

**Well-Architected Framework** — A set of guidelines (with pillars such as operational excellence, security, reliability, performance efficiency, cost optimization, and sustainability) for evaluating and improving the design of cloud workloads.

**Well-Architected Review** — A structured evaluation of a workload against the pillars of the Well-Architected Framework, typically conducted via a set of standard questions, to identify risks and areas for improvement.

**write model** — In CQRS, the data representation optimized for handling commands and enforcing business rules and consistency on updates, separate from the read model.

**write-through cache** — A caching pattern where writes are made to the cache and the underlying data store synchronously (as part of the same operation), keeping the cache consistent with the store at the cost of added write latency.

**YAGNI ("You Aren't Gonna Need It")** — A principle advising against implementing functionality until it is actually needed, to avoid the cost and complexity of speculative features that may never be used.
