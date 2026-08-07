# Backend Engineering — From First Request to Whole-System Judgment: Dictionary

> Alphabetical glossary of every term used across the ladder. Definitions are 1-3 sentences in the guide's own voice, with brief examples where they help.
> Verify version-specific limits, defaults, and pricing against current official docs.

---

## A

**ABAC (Attribute-Based Access Control)**
An authorization model where access is decided by evaluating attributes of the user, the resource, and the context (department, resource owner, time of day) against policies, rather than by fixed roles. More flexible than RBAC but harder to reason about and audit.

**ACID**
The four guarantees a relational transaction provides: Atomicity (all writes commit or none do), Consistency (constraints hold before and after), Isolation (concurrent transactions do not corrupt each other), and Durability (a committed write survives a crash). The properties that let you treat a multi-step change as a single indivisible operation.

**Acknowledgement (ack)**
A consumer's signal to a message broker that a message has been successfully processed and can be deleted. If the consumer crashes before acking, the broker redelivers the message after a timeout, which is the mechanism behind at-least-once delivery.

**Adapter**
In ports-and-adapters architecture, the concrete implementation of a port — the code that actually talks to Postgres, an HTTP client, or a queue. Adapters live on the outside of the system and depend inward on the domain; swapping one (Postgres for SQLite) touches no business logic.

**API (Application Programming Interface)**
The contract by which one program calls another — for a backend, usually the set of HTTP endpoints it exposes, with their methods, paths, request shapes, and response shapes. A good API is designed as a stable contract, not an accidental byproduct of the code behind it.

**API Gateway**
A single entry point in front of one or more backend services that handles cross-cutting concerns — routing, authentication, rate limiting, TLS termination — so individual services do not each reimplement them.

**Atomicity**
The "A" in ACID: a transaction's writes either all take effect or none do, with no partial state left behind if something fails midway. What makes a two-step bank transfer safe.

**At-least-once delivery**
A messaging guarantee that every message is delivered one or more times — never lost, but possibly duplicated. The practical default for most brokers, and the reason consumers must be idempotent.

**At-most-once delivery**
A messaging guarantee that a message is delivered zero or one times — never duplicated, but possibly lost. Acceptable only when losing an occasional message is harmless.

**Authentication (authn)**
Establishing who a caller is — verifying identity via credentials, a token, or a trusted identity provider. Distinct from and prior to authorization.

**Authorization (authz)**
Deciding what an already-identified caller is allowed to do. Enforced through a model like RBAC or ownership checks, applied consistently at a deliberate layer.

---

## B

**Backpressure**
A mechanism by which a system under load signals upstream producers to slow down rather than accepting more work than it can handle. Without it, a queue grows unbounded or memory is exhausted; with it, load is absorbed or rejected cleanly.

**BASE**
An informal counterpart to ACID describing many NoSQL systems: Basically Available, Soft state, Eventually consistent. A deliberate trade of strong consistency for availability and scale.

**bcrypt**
A deliberately slow, salted password-hashing function designed so that guessing a password is computationally expensive even with a leaked database. One of the acceptable choices (with scrypt and argon2) for storing passwords; a fast hash like SHA-256 is not.

**Big ball of mud**
A system with no discernible architecture, where every part depends on every other, so a change in one place breaks something unrelated elsewhere. Orthogonal to deployment style — a monolith can be a ball of mud, and so can a set of microservices.

**Blast radius**
The extent of damage when a component fails or is deployed badly — how much of the system, and how many users, are affected. A key thing to bound when choosing where to put boundaries.

**Blue-green deploy**
A zero-downtime deployment strategy that runs two identical environments (blue and green); traffic is switched from the old to the new all at once, with instant rollback by switching back.

**Bounded context**
From domain-driven design, a boundary within which a particular domain model and its terms have a single consistent meaning. Good module and service boundaries align to bounded contexts, which makes them semantically meaningful rather than arbitrary.

**Bulkhead**
A reliability pattern that isolates resources (thread pools, connection pools) per dependency so that one failing or slow dependency cannot consume all capacity and sink the whole service. Named after a ship's watertight compartments.

---

## C

**Cache**
A copy of data stored somewhere faster or closer to the reader than its source of truth, to reduce latency and load. The power is speed; the difficulty is always invalidation — knowing when the copy has gone stale.

**Cache-aside (lazy loading)**
A caching strategy where the application checks the cache first, and on a miss loads from the database and populates the cache itself. The most common pattern; its weakness is the first-request miss and the risk of stale data until the TTL expires.

**Cache penetration**
A failure mode where requests for keys that do not exist bypass the cache and hit the database every time. Mitigated by caching negative results or using a bloom filter.

**Cache stampede (thundering herd)**
When a popular cached key expires and many concurrent requests all miss and hit the database at once, potentially overwhelming it. Mitigated by locking, early recomputation, or staggered TTLs.

**Canary deploy**
A deployment strategy that routes a small fraction of traffic to the new version first, watches its metrics, and rolls forward or back based on what it sees. Limits the blast radius of a bad release.

**CAP theorem**
The observation that a distributed data store, when a network partition occurs, must choose between consistency (every read sees the latest write) and availability (every request gets a response). You cannot have both during a partition; you design for which one you sacrifice.

**Choreography**
An event-driven coordination style where each service independently reacts to events and emits its own, with no central coordinator. The flow is emergent and decoupled but harder to see end to end. Contrast with orchestration.

**Circuit breaker**
A reliability pattern that stops calling a failing dependency after a threshold of failures, "opening" to fail fast for a cool-down period before cautiously retrying. Prevents a struggling dependency from being hammered and from tying up the caller's resources.

**Client**
The party that initiates a request — a browser, mobile app, or another server. In the request/response model it asks; the server answers.

**Cohesion**
How focused a module is on a single, coherent purpose. High cohesion (a module does one thing) is a goal of good architecture, in tension with and complementary to low coupling.

**Command**
An instruction directed at a specific recipient to do something ("ProcessPayment"). Contrast with an event, which is a broadcast fact. The distinction drives event-driven design choices.

**Compensating action**
In a saga, the operation that undoes a previously completed step when a later step fails, since there is no distributed transaction to roll back automatically (e.g., refunding a charge after shipping fails).

**Connection pooling**
Reusing a fixed set of open database connections across many requests instead of opening a new one each time. The pool is finite, so holding connections too long (often via long transactions) exhausts it and stalls the whole service.

**Consistency (data)**
The property that reads reflect a coherent, agreed-upon state of the data. Ranges from strong (every read sees the latest write) to eventual (reads may lag writes for a while), a spectrum you choose deliberately per use case.

**Constraint**
A rule enforced by the database itself — NOT NULL, UNIQUE, CHECK, foreign-key — that refuses to store data violating it. Pushing invariants into constraints makes illegal states unrepresentable rather than merely discouraged.

**Content negotiation**
The mechanism by which client and server agree on the representation format of a resource, via headers like `Accept` and `Content-Type` (e.g., `application/json`).

**Conway's law**
The observation that a system's structure tends to mirror the communication structure of the organization that builds it. Used prescriptively: shape the teams to produce the system boundaries you want, rather than fighting the resulting gravity.

**Correlation ID (trace ID)**
A unique identifier attached to a request and propagated through every log line, service hop, and trace span it touches, so a single logical request can be reconstructed across an entire distributed system.

**Coupling**
How much one module depends on the internals of another. Low coupling is a goal of good architecture because tightly coupled parts must change together; every architectural style is a strategy for keeping it low.

**CQRS (Command Query Responsibility Segregation)**
An architectural pattern that serves reads and writes through separate models — the write side accepts commands, the read side serves purpose-built projections updated asynchronously. Lets each side be optimized independently at the cost of eventual consistency between them.

**CRUD**
Create, Read, Update, Delete — the four basic operations on a persistent resource, mapped in REST to POST, GET, PUT/PATCH, and DELETE.

**CSRF (Cross-Site Request Forgery)**
An attack where a malicious site tricks a logged-in user's browser into making an unwanted authenticated request to your site. Defended with anti-CSRF tokens and the `SameSite` cookie attribute.

**Cursor pagination**
Paging through a large result set using an opaque pointer to the last item seen ("give me the next 20 after this cursor") rather than an offset. More stable and efficient than offset pagination when data changes underneath you.

---

## D

**Dead-letter queue (DLQ)**
A separate queue where messages are sent after they fail processing too many times, so they stop blocking the main queue and can be inspected or replayed later.

**Delivery semantics**
The guarantee a messaging system makes about how many times a message reaches its consumer: at-most-once, at-least-once, or the practically-unattainable exactly-once. Determines whether consumers must be idempotent.

**Denormalization**
Deliberately storing redundant or pre-joined data to make reads faster, accepting the cost of keeping the copies consistent. The eyes-open reversal of normalization, and the normal mode of modeling in many NoSQL stores.

**Distributed monolith**
The worst-of-both-worlds anti-pattern where services are split across the network but remain so tightly coupled (chatty synchronous calls, shared database, lockstep deploys) that you pay the operational tax of distribution without gaining independence.

**Distributed tracing**
Following a single request across multiple services by propagating a trace ID and recording timed spans at each hop, producing an end-to-end picture of where time was spent. One of the three pillars of observability.

**Domain (domain core)**
The part of the system that encodes the business rules and concepts, ideally isolated from infrastructure so it can be understood and tested on its own. In ports-and-adapters it sits at the center and imports nothing from the outside.

**Dual-write problem**
The correctness pitfall of updating your database and publishing a message as two separate operations: a crash between them leaves the two out of sync. Solved by the transactional outbox pattern.

**Durability**
The "D" in ACID: once a transaction commits, its effects survive crashes and restarts, having been written to durable storage.

---

## E

**Error budget**
The amount of unreliability an SLO permits (e.g., if the SLO is 99.9% success, the budget is 0.1% failures). Spending it deliberately balances feature velocity against reliability work.

**Eventual consistency**
A consistency model where, after a write, replicas or derived views converge to the latest value over time but may serve stale data in the interim. The deliberate price of availability, scale, and asynchronous processing.

**Event**
A record of something that has already happened, broadcast to whoever cares ("PaymentProcessed"). Contrast with a command. Events are the currency of event-driven architecture.

**Event-driven architecture**
A style where components communicate by emitting and reacting to events through a broker rather than by calling each other directly. Trades immediate consistency for temporal decoupling and resilience — a down consumer does not fail the producer.

**Exactly-once delivery**
The (largely illusory) guarantee that a message is processed exactly one time. In practice achieved as at-least-once delivery plus idempotent consumers, not as a native transport property.

**EXPLAIN (query plan)**
A database command that shows how the engine will execute a query — which indexes it uses, which tables it scans, how it joins. Reading it is how you diagnose why a query is slow and whether an index would help.

**Exponential backoff**
A retry strategy where the wait between attempts grows (often doubling) each time, usually with random jitter, so a failed dependency is not immediately hammered and recovering services are not stampeded.

---

## F

**Failover**
Automatically switching to a redundant standby component (a replica database, another instance) when the primary fails, to keep the system available.

**Fan-out**
Distributing one incoming message or event to many consumers or downstream tasks. Common in notification systems where one event triggers email, push, and SMS work.

**Fitness function**
An automated check that verifies an architectural property still holds as the system changes — an import-graph test enforcing module boundaries, a latency-budget assertion, a dependency-direction rule. Turns architectural intent into a test that fails the build when violated.

**Foreign key**
A column whose value must match a primary key in another table, enforcing a referential relationship at the database level (an order line must point to a real order).

---

## G

**Graceful degradation**
Designing a system so that when a non-critical dependency fails, it drops that feature or serves a fallback rather than failing the whole request (e.g., hiding recommendations if the recommender is down, but still rendering the page).

**Graceful shutdown**
Stopping a service by first refusing new work, draining in-flight requests and connections, and then exiting — rather than dropping live requests. Essential for zero-downtime deploys.

**GraphQL**
An API query language where the client specifies exactly which fields it wants in a single request against a typed schema. Trades REST's fixed, cacheable endpoints for client-driven flexibility and a different set of performance concerns.

**gRPC**
A high-performance RPC framework using HTTP/2 and binary Protocol Buffers with a strict schema. Trades human-readability for speed and strong typing; common for internal service-to-service calls.

---

## H

**HATEOAS**
The REST constraint that responses include links telling the client what actions are available next, so the client navigates the API by following links rather than hardcoding URLs. Rarely fully implemented in practice.

**Handler**
The application function that a route maps to — the code that actually processes a matched request and produces a response.

**Health check**
An endpoint or probe an orchestrator or load balancer calls to decide whether an instance is alive and ready for traffic. Distinguished into liveness (is it running?) and readiness (can it serve requests now?).

**Horizontal scaling (scale out)**
Handling more load by running more instances of a service, typically behind a load balancer. Requires statelessness; the preferred way to scale because it is roughly linear and fault-tolerant.

**HTTP**
The stateless, text-based request/response protocol that backends speak: a client sends a request (method, path, headers, body) and the server returns a response (status code, headers, body). The foundation of the web backend.

**HttpOnly**
A cookie flag that prevents JavaScript from reading the cookie, mitigating theft of session cookies via XSS.

---

## I

**Idempotency**
The property that performing an operation more than once has the same effect as performing it once. Makes retries safe; essential for at-least-once messaging (idempotent consumers) and for safe API retries (via idempotency keys).

**Idempotency key**
A client-supplied unique identifier attached to a non-idempotent request (like a payment) so the server can detect and ignore duplicates, making retries safe.

**Index**
An auxiliary data structure (usually a B-tree) the database maintains to find rows by a column's value quickly, without scanning the whole table. Speeds reads at the cost of slower writes and extra storage; the right index turns a slow query fast.

**Injection**
A class of attack where untrusted input is interpreted as code or query structure — SQL injection being the canonical case. Prevented by parameterized queries and never concatenating user input into a query or command.

**Isolation**
The "I" in ACID: the degree to which concurrent transactions are shielded from each other's uncommitted changes. Tuned via isolation levels, which trade consistency for concurrency.

**Isolation level**
A setting (read uncommitted, read committed, repeatable read, serializable) controlling which concurrency anomalies — dirty reads, non-repeatable reads, phantoms, lost updates — a transaction may observe. Higher levels are safer but reduce concurrency.

---

## J

**Jitter**
Small randomization added to retry delays so that many clients failing at once do not all retry in synchronized waves that re-overwhelm a recovering service.

**JWT (JSON Web Token)**
A signed, self-contained token carrying claims (user id, roles, expiry) that a server can verify without a database lookup. Scales well because it is stateless, but is hard to revoke before it expires — its central tradeoff against server-side sessions.

---

## L

**Latency**
How long a single request takes end to end. A different axis from throughput; measured meaningfully in percentiles rather than averages.

**Layered architecture**
Structuring code into horizontal layers — presentation, business/service, data access — with dependencies flowing one direction only, downward. The oldest and simplest structural answer to coupling.

**Least privilege**
The security principle of granting each user, service, or credential only the permissions it actually needs, so a compromise does the least possible damage.

**Little's Law**
The queuing relationship that the average number of concurrent requests in a system equals arrival rate times average latency. Intuitively: if requests get slower, more pile up at once, which is why latency spikes cascade into resource exhaustion.

**Liveness probe**
A health check that asks whether an instance is running at all; failing it typically triggers a restart. Contrast with readiness.

**Load balancer**
A component that distributes incoming requests across multiple service instances, enabling horizontal scaling and routing around failed instances. Strategies include round-robin, least-connections, and hashing.

**Load shedding**
Deliberately rejecting some requests when overloaded (returning 503) to keep the system responsive for the rest, rather than degrading everything toward collapse.

**Lost update**
A concurrency anomaly where two transactions read the same value and both write back, so one overwrites the other's change unnoticed. Prevented with higher isolation or optimistic/pessimistic locking.

---

## M

**Message broker**
Infrastructure that accepts messages from producers and delivers them to consumers, decoupling the two in time — examples include RabbitMQ, Kafka, Redis-backed queues, and cloud queues like SQS.

**Metrics**
Numeric time-series measurements of a system (request rate, error rate, latency, CPU) aggregated for dashboards and alerts. One of the three pillars of observability; see RED and USE.

**Microservice**
A small, independently deployable service that owns its own data and can be scaled and released on its own. Justified by a real signal (independent scaling, deploy cadence, or team ownership), and paid for with the operational tax of distribution.

**Middleware**
Code that runs before and/or after every request handler in a pipeline, handling cross-cutting concerns like logging, body parsing, authentication, and error handling.

**Migration (schema)**
A versioned, repeatable change to a database schema. Done safely with an expand/contract approach — add the new shape, migrate data, switch code, then remove the old shape — so deploys stay backward-compatible.

**Modular monolith**
A single deployable whose internal code is carved into modules with enforced boundaries and narrow public APIs, giving microservice-grade separation without the network. The recommended default before distributing.

**Monolith**
A deployment style where the whole application ships as one artifact and runs in one process, with in-process calls and single-database transactions. A deployment choice orthogonal to internal code quality, and the correct default for most systems.

---

## N

**N+1 query problem**
A performance bug where code runs one query to fetch a list and then one additional query per item (N+1 total) instead of a single join or batch. A leading cause of slow endpoints; fixed by eager loading or batching.

**Non-repeatable read**
A concurrency anomaly where a transaction reads the same row twice and gets different values because another transaction committed a change in between.

**Normalization**
Organizing relational data so each fact is stored exactly once (via 1NF, 2NF, 3NF), eliminating redundancy so data cannot contradict itself. Deliberately reversed by denormalization when reads demand it.

**NoSQL**
A broad family of non-relational data stores — key-value, document, wide-column, graph — that trade the relational model's rigidity and joins for scale, flexible schemas, or specific access patterns. Usually implies modeling around your queries rather than your entities.

---

## O

**Observability**
The property of being able to understand a system's internal state from its external outputs, built on three pillars: structured logs, metrics, and distributed traces. What turns a running black box into something you can operate and debug.

**OAuth2**
A delegation framework that lets an application obtain limited access to a user's account on another service without handling their password, by exchanging authorization codes for access tokens. The basis for "Sign in with Google" and third-party API access.

**OIDC (OpenID Connect)**
An identity layer built on top of OAuth2 that adds an ID token, standardizing authentication (proving who the user is) rather than just authorization. What you actually use for single sign-on.

**Offset pagination**
Paging with `LIMIT`/`OFFSET` ("skip 40, take 20"). Simple but degrades on large offsets and can skip or repeat rows when data changes; cursor pagination is more robust.

**Optimistic locking**
Concurrency control that lets transactions proceed without locks and detects conflicts at commit time (often via a version column), retrying on conflict. Good when contention is rare.

**Orchestration**
An event-driven coordination style where a central process (a saga orchestrator or workflow engine) explicitly directs each step. The flow is visible and controllable but the orchestrator is a coupling point and potential bottleneck. Contrast with choreography.

**OWASP Top 10**
A widely referenced list of the most critical web application security risks (injection, broken access control, cryptographic failures, and so on). Best treated as concrete, exploitable threats to design against rather than a checkbox exercise.

**Outbox pattern (transactional outbox)**
The fix for the dual-write problem: write the outgoing message into a table within the same database transaction as the business data, then a separate relay reads that table and publishes to the broker, guaranteeing the two never diverge.

---

## P

**PACELC**
An extension of CAP: during a Partition, choose Availability or Consistency; Else (normal operation), choose between Latency and Consistency. A more complete framing of the everyday tradeoff, since partitions are rare but the latency-vs-consistency choice is constant.

**Pagination**
Returning a large result set in bounded pages rather than all at once, via offset or cursor schemes. Essential for any list endpoint over data that can grow.

**Parameterized query (prepared statement)**
Sending SQL with placeholders and passing user values separately so they are treated strictly as data, never as query structure. The primary defense against SQL injection.

**Percentile (p50/p95/p99)**
A latency measure describing the value below which that fraction of requests fall — p99 is the latency the slowest 1% experience. Percentiles reveal the tail that averages hide, and the tail is what falls over first.

**Pessimistic locking**
Concurrency control that locks rows before modifying them so no other transaction can touch them until commit. Safe under high contention but reduces concurrency and risks deadlocks.

**Phantom read**
A concurrency anomaly where a transaction re-runs a query and finds new rows that another transaction inserted and committed in between. Prevented only at the serializable isolation level.

**Port**
In ports-and-adapters architecture, an interface the domain core owns and defines in terms of its own needs ("find an order by id"), which adapters implement. Dependencies point inward toward the port, inverting the usual direction.

**Ports and adapters (hexagonal architecture)**
An architectural style (also expressed as clean and onion architecture) where the domain core defines ports and all infrastructure lives in adapters on the outside, so every dependency points inward. Makes the business logic testable without any real database or network.

**Primary key**
The column (or set of columns) that uniquely identifies each row in a table and by which other tables reference it.

**Producer / Consumer**
The two ends of a message queue: the producer puts messages onto the queue, the consumer (worker) takes them off and processes them, decoupled in time by the broker.

**Pub/sub (publish/subscribe)**
A messaging pattern where publishers emit messages to a topic and any number of subscribers each receive a copy, as opposed to a work queue where each message is handled by exactly one consumer.

---

## Q

**Query plan**
See EXPLAIN.

**Queue**
A structure holding work to be done, from which each item is processed once by one consumer. Contrast with a pub/sub log, where every subscriber sees every message.

---

## R

**Rate limiting**
Capping how many requests a client may make in a window (often via a token-bucket algorithm) to protect the system from abuse and overload and to enforce fair use.

**RBAC (Role-Based Access Control)**
An authorization model where permissions are attached to roles and users are assigned roles, so access is decided by the user's role rather than per-user rules. Simple and auditable; less flexible than ABAC.

**Readiness probe**
A health check asking whether an instance is ready to receive traffic right now (dependencies connected, warm-up done). Failing it removes the instance from the load balancer without restarting it.

**Read replica**
A read-only copy of a database kept in sync with the primary, used to scale read traffic. Reads from a replica may be slightly stale due to replication lag — the consistency cost of the read/write split.

**RED method**
An observability convention for request-driven services: monitor Rate (requests/sec), Errors (failed requests), and Duration (latency distribution) for each service. Complements USE.

**Redundancy**
Running duplicate components so the failure of one does not take down the system. The basis of failover and high availability; note that a single point of failure can never be fully eliminated, only pushed further out.

**Replication lag**
The delay between a write committing on the primary database and appearing on a read replica, during which a read from the replica returns stale data.

**Request/response model**
The fundamental backend loop: a client sends a request and the server returns a response. Everything a backend does is a variation on this exchange.

**Reverse proxy**
A server that sits in front of your application and forwards requests to it, commonly handling TLS termination, static files, caching, and load balancing. Separates "the web server" from "your app."

**Retry**
Re-attempting a failed operation, ideally only for transient failures and with exponential backoff and jitter. Safe only when the operation is idempotent, or corruption results.

**REST (Representational State Transfer)**
An API style that models the domain as resources addressed by URLs and manipulated through HTTP methods with their standard semantics. The dominant style for web APIs; a deliberate contract, not a framework.

**Rolling update**
A deployment strategy that replaces instances a few at a time so some remain available throughout, achieving zero downtime with configurable surge and unavailability limits.

**Route / Routing**
Matching an incoming request's method and path to the handler function that should process it — the pivotal step where a parsed request becomes a call into your code.

**RPC (Remote Procedure Call)**
Invoking a function on another process or machine as if it were local. A style (gRPC being a modern instance) that can be simpler than REST for service-to-service calls where resource modeling adds no value.

---

## S

**Saga**
A way to achieve a multi-step business transaction across services without a distributed transaction: each step commits locally and emits an event or is directed by an orchestrator, and failures trigger compensating actions to undo prior steps.

**SameSite**
A cookie attribute controlling whether the cookie is sent on cross-site requests (Strict, Lax, None), a primary defense against CSRF.

**Scale-out / Scale-up**
Scale-out (horizontal) adds more instances; scale-up (vertical) makes one instance bigger. Scale-out is preferred for elasticity and fault tolerance but requires stateless services.

**Secrets management**
Handling credentials, API keys, and certificates so they never live in source code or images — injected at runtime via environment variables or a secret store (vault). Compromised secrets are a leading breach cause.

**Serializable**
The strictest isolation level, under which concurrent transactions produce a result equivalent to running them one at a time, eliminating all standard anomalies at the cost of the most concurrency.

**Server**
A program that listens on a port and answers requests. Nothing more mysterious than that; the whole backend is a server (or several).

**Session**
Server-side state identifying a logged-in user, referenced by an id stored in a cookie. Easy to revoke (delete it server-side) but requires shared session storage to scale horizontally — its tradeoff against JWTs.

**Sharding (partitioning)**
Splitting a dataset across multiple database instances by a shard key so each holds a portion, used to scale writes and storage beyond one machine. Powerful but costly — cross-shard queries and transactions become hard — and a last resort after replicas and caching.

**Single point of failure (SPOF)**
A component whose failure takes down the whole system. Reliability work pushes SPOFs further out with redundancy, but one always exists somewhere.

**SLI (Service Level Indicator)**
A precise measurement of some aspect of service quality — e.g., the fraction of requests served successfully under 200ms. The raw signal an SLO is defined against.

**SLO (Service Level Objective)**
A target for an SLI over a window (e.g., 99.9% of requests succeed under 200ms per month). Defines "reliable enough" and, with it, the error budget.

**Socket**
The OS endpoint bound to a port through which a server accepts network connections. Where raw bytes arrive before the web server parses them into a request.

**SQL (Structured Query Language)**
The language for defining and querying relational data — SELECT, INSERT, UPDATE, DELETE, joins, aggregations. Fluency plus the ability to read a query plan is the core relational skill.

**SQL injection**
An injection attack where user input is concatenated into a SQL string and executed as query structure, letting an attacker read or destroy data. Prevented absolutely by parameterized queries.

**Statelessness**
A property whereby a server keeps no per-client state between requests, so any instance can serve any request. HTTP is stateless by default; keeping services stateless is what makes horizontal scaling easy.

**Status code**
The three-digit number in an HTTP response saying how it went: 2xx success, 3xx redirect, 4xx caller's fault, 5xx server's fault. The single most important thing a response communicates.

**Strangler-fig pattern**
A safe migration strategy that incrementally routes slices of behavior from an old system to a new one, running both in parallel and retiring the old piece by piece, rather than a risky big-bang rewrite.

**Structured logging**
Emitting logs as machine-parseable records (key-value/JSON) with consistent fields including a correlation id, rather than free-form strings, so they can be searched, filtered, and correlated across a system.

---

## T

**Throughput**
How much work a system completes per unit time (requests/sec). A different axis from latency — a system can be high-throughput yet high-latency, or vice versa.

**Timeout**
An upper bound on how long you wait for an operation (a query, an external call) before giving up. Without timeouts, one hung dependency ties up resources and cascades into a system-wide stall.

**TLS (Transport Layer Security)**
The protocol that encrypts and authenticates network connections, giving you HTTPS. Non-negotiable for any traffic carrying credentials or user data; often terminated at a reverse proxy.

**Token bucket**
A common rate-limiting algorithm where a bucket refills tokens at a fixed rate and each request spends one; when empty, requests are rejected or delayed. Allows short bursts while bounding the average rate.

**Trace / Span**
A trace is the end-to-end record of one request across services; a span is one timed unit of work within it. Together they reveal where a distributed request spent its time.

**Transaction**
A group of database operations executed as a single atomic unit under ACID guarantees — all commit or all roll back. The tool for keeping multi-step changes consistent.

**TTL (Time To Live)**
An expiry duration after which a cached entry (or record) is considered stale and evicted or refreshed. The simplest, blunt-instrument answer to cache invalidation.

---

## U

**USE method**
An observability convention for resources: monitor Utilization, Saturation, and Errors for each resource (CPU, memory, disk, connection pool). Complements RED, which covers requests.

---

## V

**Versioning (API)**
Evolving an API without breaking existing clients, via version identifiers (in the URI or a header) and backward-compatible change discipline — adding fields rather than changing them, and deprecating on a schedule.

**Vertical scaling (scale up)**
Handling more load by giving a single instance more resources (CPU, memory). Simple but bounded by the biggest available machine and offers no fault tolerance on its own.

**Visibility timeout**
In a queue, the window during which a message a consumer has picked up is hidden from other consumers; if the consumer does not ack within it, the message reappears for redelivery. The mechanism behind crash recovery and at-least-once delivery.

---

## W

**Web server**
The software that accepts network connections on a port and parses raw bytes into HTTP requests it hands to your application — either a dedicated server like Nginx or the HTTP server built into a language runtime. Distinct from your application code.

**Wide-column store**
A NoSQL family (e.g., Cassandra) that stores data in rows keyed for horizontal partitioning, optimized for very high write throughput and scale across many nodes, at the cost of flexible querying.

**Worker**
A process that consumes jobs from a queue and executes them off the request path, so slow or bursty work does not block user-facing requests. Scaled independently of the web tier.

---

## X

**XSS (Cross-Site Scripting)**
An attack where an attacker injects script into a page that other users' browsers then execute, stealing data or session cookies. Prevented by encoding/escaping output and by cookie flags like HttpOnly.

---

## Z

**Zero-downtime deploy**
Releasing a new version without dropping requests, achieved with strategies like rolling, blue-green, or canary deploys combined with graceful shutdown and health checks so traffic only reaches ready instances.

---

*Last updated: 2026-07-04. Verify version-specific behavior, limits, and defaults against current official documentation.*
