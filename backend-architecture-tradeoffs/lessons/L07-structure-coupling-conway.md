# L07 — Structure, Coupling, and Conway

> **Your org chart is your architecture**: where you draw service boundaries and how you wire them together is inseparable from how your teams are shaped.

**Tier:** Advanced · **Lesson handle:** Produce a service-boundary proposal for a sample domain that justifies the boundaries from team topology and coupling, picks sync-vs-async per interaction, names the API style with a reason, and gives a ship-faster cut (start modular-monolith) alongside the hardened distributed version.

---

## Intuition

Imagine a newspaper. The editorial team, the ad sales team, and the printing team all work under one roof. They share a building, a cafeteria, and a Wi-Fi network — but they have separate chains of command, separate budgets, and separate rhythms. Editorial doesn't need to ask Ad Sales for permission to change a headline. Printing doesn't interrupt Editorial to report a paper jam. Each group has clear ownership, defined handoffs, and room to move independently within their lane.

Now imagine that management decides to physically separate the three groups into three buildings across the city. Nothing about the actual *work* changed. But now every handoff that was a hallway conversation becomes a scheduled phone call. Every shared printer becomes a dispatch request with a ticket number. Every informal "hey, can you just tweak that?" becomes a cross-building coordination. The work is the same. The cost of coordination just tripled.

This is the central tension in system structure decisions. Distribution is not free. Every time you draw a line between two services, you are converting what was a cheap, reliable function call into a costly, failure-prone network hop. You get something in return — independent deployability, isolated failure domains, the ability to scale one piece without the other — but you pay a very real operational tax every single day.

The newspaper analogy also contains Conway's Law: the communication structure of the organization will be reflected in the system's architecture, whether you intended it or not. If your three teams share a single codebase but can barely coordinate a shared deployment, the codebase will slowly develop hidden friction zones at the boundaries of team ownership. If you split into microservices before your team topology is ready, you will end up with a distributed monolith — all the pain of network calls, none of the independence, because the services are still deeply coupled in their data and deployment cadence.

The skill this lesson builds is the ability to look at a domain, look at a team shape, and propose a structure that fits both — along with a fast path to start and a hardened path to finish.

---

## What's Actually Happening

### Cohesion and Coupling

These two terms have precise meanings and they run in opposite directions:

**Cohesion** is how strongly the things *inside* a module belong together. High cohesion means everything in a module exists to serve the same responsibility. An `OrderService` that handles creating orders, pricing orders, applying discounts, and managing inventory has low cohesion — it has been stuffed with things that don't naturally belong together. An `OrderService` that only handles the lifecycle of an order (create, confirm, cancel, complete) has high cohesion.

**Coupling** is how strongly a module depends on other modules. Low coupling means you can change one module without touching another. High coupling means a change in `InventoryService` breaks `OrderService` because `OrderService` imported `InventoryService`'s internal data types, called its internal methods, or shared its database tables.

The structural goal is always: **high cohesion within a boundary, low coupling across boundaries.** Both halves matter. A system of 50 loosely coupled modules with no internal cohesion is a mess of "utils" folders and catch-all services. A tightly cohesive module with high coupling to everything around it is a bottleneck that nothing can change without your permission.

### The Four Structural Options

When designing a system, you are always choosing somewhere on a spectrum. The major stops are:

**1. The monolith.** One deployable artifact. Modules are just directories or namespaces. All calls are in-process function calls. The database is shared. This is the fastest to build and the most dangerous to neglect — because without discipline, a monolith becomes a big ball of mud where everything imports everything and nobody knows what anything does.

**2. The modular monolith.** Still one deployable artifact, but internal structure is enforced: each module has a public API and owns its own data slice. Other modules cannot reach into the database tables of a sibling module or call its internal functions. The module boundary is enforced in code (by package visibility, by architectural fitness functions, by strict linting rules). This gives you most of the organizational clarity of microservices with almost none of the operational cost. It is frequently the right starting point.

**3. Microservices.** Multiple deployable artifacts, each with its own process and ideally its own database. Calls cross network boundaries. This buys you independent deployability and isolated failure domains, but it bills you immediately: you need service discovery, distributed tracing, retry logic, circuit breakers, network authentication between services, and a deployment pipeline that can handle many artifacts. These are not optional extras — they are the price of entry.

**4. The distributed monolith.** This is what you get when you split into microservices before the seams are clean. The services are deployed separately but they are tightly coupled: they share a database, they make synchronous chains of calls where one service cannot respond until three others have responded, or they are deployed in lockstep because a schema change in Service A requires Service B to update simultaneously. This is the worst of all worlds. It is the failure mode to avoid above all others.

### Transactional vs. Distributed Boundaries

This is where the cost of distribution becomes viscerally real. Inside a single process with a single database, you can wrap a dozen operations in a transaction and get atomicity for free. If anything fails, the whole thing rolls back. The data is always consistent.

Across service boundaries, you have no such luck. If `OrderService` calls `InventoryService` to reserve stock, and then calls `PaymentService` to charge the card, and the payment fails — you now have reserved stock that nobody paid for. Rolling that back requires compensating transactions (explicit undo operations that must be designed and implemented) or a saga pattern (a sequence of local transactions with compensating actions for each step). Neither is free. Neither is invisible. Both require careful design.

The rule of thumb: **if two operations must succeed or fail together, they belong inside the same transactional boundary.** That almost always means the same service or the same database. When you are drawing a service boundary, ask: "What breaks if I can guarantee eventual consistency here but not immediate consistency?" If the answer is "the core business invariant is violated," the boundary is in the wrong place.

```mermaid
sequenceDiagram
    participant Client
    participant OrderFulfillment
    participant InventoryManagement
    participant PaymentProcessing
    Client->>OrderFulfillment: place order
    OrderFulfillment->>InventoryManagement: reserve stock
    InventoryManagement-->>OrderFulfillment: reservation confirmed
    OrderFulfillment->>PaymentProcessing: charge card
    PaymentProcessing-->>OrderFulfillment: charge declined
    OrderFulfillment->>InventoryManagement: release reservation, compensating action
    OrderFulfillment-->>Client: order failed
```
*A saga: no distributed transaction spans the three services, so a late failure needs an explicit compensating step to undo the earlier reservation.*

### Sync vs. Async

Every interaction between two components is either synchronous (the caller waits for a response) or asynchronous (the caller fires a message and continues; the response, if any, arrives later through a different channel). These are not just implementation choices — they encode fundamentally different assumptions about time and coupling.

**Synchronous** interactions are appropriate when:
- The caller genuinely cannot proceed without the response (a price lookup before displaying a checkout total)
- The latency requirement is tight (a login authentication cannot wait 30 seconds for an event to be processed)
- The failure mode must be immediate (if inventory reservation fails, the caller must know *now* so it can tell the user)

**Asynchronous** interactions are appropriate when:
- The caller can proceed without waiting (an order confirmation email can be sent minutes after the order is placed)
- The interaction crosses a bounded context and you want to decouple deployment timelines (the analytics system should not need to be running for orders to be placed)
- You need natural buffering against load spikes (payment processing can queue up during a flash sale without the order service needing to wait for each payment to complete)

The risk of async is that failure becomes invisible. If the email queue goes down, orders still succeed, and nobody sees an error until a customer complains they never got a confirmation. Observability — alerting on queue depth, dead letter queues, processing lag — is not optional when you adopt async.

### API Style as a Coupling Decision

The choice between REST, gRPC, and GraphQL is not a religious preference. Each one makes different bets about who controls the contract, how tightly the client and server are coupled, and what the primary communication pattern is.

**REST** (HTTP + JSON, resource-oriented): Loose coupling, wide tooling support, human-readable payloads, easy to cache. The tradeoff is that REST has no enforced schema by default — you are relying on documentation and convention unless you add OpenAPI. Over-fetching (getting more fields than you need) and under-fetching (needing multiple requests to assemble one view) are endemic problems as systems grow. REST is the right default for external APIs where client diversity is high and you don't control the callers.

**gRPC** (HTTP/2 + Protocol Buffers, procedure-oriented): Tight coupling by design — the `.proto` file *is* the contract, and both client and server are generated from it. This is a strength (schema drift is impossible) and a weakness (changing the contract requires coordinated regeneration). gRPC gives you strongly-typed, high-throughput, low-latency calls with streaming support. It is the right choice for internal service-to-service communication where both sides are owned by the same organization and performance matters. The operational cost: browser clients cannot call gRPC directly, the `.proto` files must be versioned carefully, and debugging requires tooling (the binary encoding is not human-readable).

```protobuf
service InventoryManagement {
  rpc ReserveStock (ReserveStockRequest) returns (ReserveStockResponse);
}

message ReserveStockRequest {
  string order_id = 1;
  string sku = 2;
  int32 quantity = 3;
}

message ReserveStockResponse {
  bool reserved = 1;
  string reservation_id = 2;
}
```
*Client and server are both generated from this file — a field renamed here fails the build on both sides rather than at runtime.*

**GraphQL**: The client specifies the exact shape of the data it needs. This solves over/under-fetching by design and is excellent for product APIs where many different clients (mobile, web, third-party) need to compose data differently. The tradeoff: query complexity is moved to the client, caching is harder (every query is a POST to the same endpoint), and naive resolvers produce N+1 database query problems at scale. GraphQL is not a replacement for a well-designed internal API — it is a translation layer, typically at the BFF (backend-for-frontend) level.

The coupling insight: REST and GraphQL are contract-light (flexibility, looser coupling), gRPC is contract-heavy (rigidity, tighter but explicit coupling). Choose based on who controls both sides and how often the contract changes.

### Conway's Law and Team Topology

Melvin Conway's 1967 observation: "Organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations."

The practical consequence is not just that your system will look like your org chart — it is that *if you fight Conway's Law, you will lose*. If three teams own one shared service, that service will have three competing design philosophies, three different release cadences trying to coordinate, and three sets of priorities creating a bottleneck. If two services are owned by one team, those services will drift toward tight coupling because the team communicates informally and the cost of a cross-service dependency feels zero.

The modern response to Conway's Law is **Inverse Conway Maneuver**: design the team structure you want, then let the architecture follow. If you want a clean boundary between `Orders` and `Inventory`, form a team that owns `Orders` and a team that owns `Inventory`. Their communication will be formal and deliberate (API contracts, event schemas, SLAs), which will enforce the seam.

**Team Topologies** (the framework from Skelton and Pais) names four team types:
- **Stream-aligned teams** own a product flow end-to-end (the Orders team, the Checkout team)
- **Platform teams** build internal tooling that stream-aligned teams consume (the infrastructure team, the data platform team)
- **Enabling teams** help other teams level up on a capability (a security guild, a performance consulting team)
- **Complicated-subsystem teams** own areas of deep technical specialization (a machine learning team, a real-time pricing engine team)

Each team type implies a different interaction mode. Stream-aligned teams consuming a platform service should interact via a self-service API — not via tickets and meetings. Complicated-subsystem teams expose clean interfaces so stream-aligned teams don't need to understand the internals.

The architecture implication: when you are drawing service boundaries, you are also drawing team boundaries. Ask not just "is this a cohesive domain?" but "is this a thing one team can own completely, including its database, its deployment, and its on-call rotation?"

### The Operational Tax of Distribution

This is the rung where many engineers underestimate the bill. Distributing a system is not just adding network calls. The moment you have two separately-deployed services, you now need:

- **Service discovery**: how does Service A find Service B's address? (DNS, a service mesh, a load balancer)
- **Distributed tracing**: a single request that touches five services produces five separate log streams. Without correlation IDs and a trace aggregator (Jaeger, Zipkin, Honeycomb), debugging an incident means stitching logs together by hand.
- **Retry and timeout logic**: network calls fail transiently. You need timeouts (a hung downstream cannot hang your service indefinitely), retries with exponential backoff, and circuit breakers (to avoid hammering a struggling downstream with retries)
- **Authentication between services**: internal service-to-service calls should not bypass auth. mTLS (mutual TLS), service accounts, or a service mesh handles this.
- **Schema versioning for async messages**: when you publish an event on a queue, every consumer must understand it. Changing the event schema requires backward compatibility, versioned schemas (Avro + Schema Registry is the standard in Kafka-based systems), or a consumer upgrade ceremony.
- **Deployment complexity**: a deploy that was a single artifact is now a coordinated release across N services, each with its own rollout, readiness probe, and rollback procedure.

None of this is insurmountable. But it is a minimum of several engineer-months of platform work before a microservices system is production-ready. Starting as a modular monolith defers this entire tax until you know the seams are real and the team is ready to own them.

---

## The Workflow (copy this)

Run this procedure every time you are deciding where to draw boundaries and how to wire them together.

**Step 1: Map the domain into candidate bounded contexts.**

List the major nouns in your system. Cluster nouns that change together, are owned by the same business function, and would need to be deployed together if a rule changed. These clusters are your candidate bounded contexts. Name each one with a business verb: `OrderFulfillment`, `InventoryManagement`, `CustomerIdentity`, `PaymentProcessing`.

Do not use technical nouns at this stage. "DatabaseService" and "CacheLayer" are not bounded contexts. Business capabilities are.

**Step 2: For each candidate boundary, ask the transactional question.**

"What operations must succeed or fail atomically?" Draw a table:

| Operation A | Operation B | Must be atomic? | Implication |
|---|---|---|---|
| Create order | Reserve inventory | Yes → same transaction | Same service or shared DB |
| Place order | Send confirmation email | No → eventual is fine | Can be async, different service |
| Charge payment | Mark order paid | Yes | Same saga step, compensating action needed |

Operations that must be atomic cannot be casually split across service boundaries. Operations that are eventually consistent are good candidates for async decoupling.

**Step 3: Check each boundary against team topology.**

For each proposed service, ask:
- Which team would own this?
- Does that team currently exist or would it need to be formed?
- Can one team own the database, the API contract, the deployment, and the on-call rotation?
- Is the team size appropriate (the "two-pizza rule" is a heuristic, not a law — but a service owned by 15 people will have coordination overhead)?

If a proposed service would be jointly owned by two teams with different priorities and release cadences, that is a warning sign. Either the boundary is wrong, or the team structure needs to change first.

**Step 4: For each interaction across a boundary, choose sync or async.**

For every place where one context needs something from another, answer:
- Does the caller need an immediate response to proceed?
- Is the latency budget compatible with a synchronous call (including retry overhead)?
- What is the failure mode if the callee is down — does the caller fail too, or queue and retry?

If the answer is "the caller can proceed without the response" or "we want to decouple availability," choose async. Document the event name, payload schema, and consumer expectations.

**Step 5: Choose the API style for each interaction.**

For each synchronous interaction:
- External/third-party callers → REST (with OpenAPI spec)
- Internal service-to-service, performance-sensitive → gRPC (with versioned .proto)
- BFF layer aggregating multiple services for a product client → GraphQL

For async interactions, name the event schema, the broker (Kafka, RabbitMQ, SQS), and the delivery guarantee (at-least-once almost always; exactly-once only when you have a specific idempotency design).

**Step 6: Run the ship-vs-harden dial on each seam.**

For each boundary you drew, ask:
- If we started as a modular monolith with this boundary enforced in code, what would we lose?
- At what scale or team-size does distribution become worth the operational tax?
- What is the cost of extracting this boundary later once the modular monolith is running?

Produce two rows in your proposal: a **fast cut** (modular monolith, same deployment, boundary enforced in code) and a **hardened build** (separate deployable, own database, async via queue). Document the trigger that would cause you to upgrade from cut to build.

**Step 7: Write the debt down.**

Every seam that starts as a modular monolith boundary is a tracked deferral. Write it as a loan: "We are deferring extraction of `InventoryManagement` into its own service. Trigger to revisit: team size crosses 8 engineers, or independent deploy becomes a monthly bottleneck, or inventory throughput requirements diverge from order throughput requirements."

---

## Produce the Artifact

Below is a worked example and a skeleton to fill in for your own domain.

### Worked Example: E-Commerce Platform

**Domain:** An e-commerce platform with orders, inventory, payments, notifications, and customer accounts.

**Team shape:** 4 squads, 6–8 engineers each.
- Squad A: Checkout (owns the purchase flow)
- Squad B: Catalog and Inventory (owns products and stock)
- Squad C: Payments (owns payment processing and reconciliation)
- Squad D: Platform (owns auth, notifications, infrastructure)

---

#### Proposed Boundaries

| Context | Owner | Core Data | Boundary Rationale |
|---|---|---|---|
| `OrderFulfillment` | Squad A | orders, order_items, order_status | Owns the purchase lifecycle; changes frequently with product requirements |
| `InventoryManagement` | Squad B | products, sku_inventory, reservations | Independent stock ledger; catalog changes don't affect order logic |
| `PaymentProcessing` | Squad C | payment_intents, ledger_entries, refunds | PCI scope isolation; regulatory boundary; different release cadence |
| `CustomerIdentity` | Squad D | users, sessions, auth_tokens | Owned by platform; consumed by all other contexts via thin auth middleware |
| `NotificationService` | Squad D | notification_templates, send_log | Pure fanout; no business logic; async-only consumer |

---

#### Transactional Boundaries

| Operation pair | Atomic? | Placement |
|---|---|---|
| Create order + reserve inventory | Yes (overselling is a P0 bug) | Same saga: `OrderFulfillment` calls `InventoryManagement` synchronously; reservation rolled back if payment fails |
| Confirm payment + mark order paid | Yes | Within `PaymentProcessing` saga step; `OrderFulfillment` receives event |
| Order confirmed + send email | No | Async event: `order.confirmed` → `NotificationService` |
| Order confirmed + update analytics | No | Async event: `order.confirmed` → analytics pipeline |

---

#### Sync vs. Async Per Interaction

| From | To | Style | Reason |
|---|---|---|---|
| `OrderFulfillment` | `InventoryManagement` | Sync (gRPC) | Must know immediately if stock is available; failure should surface to the user |
| `OrderFulfillment` | `PaymentProcessing` | Sync (gRPC) | Must know immediately if the charge succeeded |
| `OrderFulfillment` | `NotificationService` | Async (event: `order.confirmed`) | Email latency of seconds is acceptable; notification failure must not fail the order |
| `OrderFulfillment` | `InventoryManagement` | Async (event: `order.cancelled`) | Inventory release on cancellation can be eventual |
| Any context | `CustomerIdentity` | Sync (REST/JWT validation) | Auth is a prerequisite; JWT validation is local (no network hop in steady state) |

---

#### API Style Decisions

| Boundary | Style | Reason |
|---|---|---|
| `OrderFulfillment` ↔ `InventoryManagement` (internal) | gRPC | Both owned internally; performance-sensitive (in purchase path); `.proto` contract enforces schema discipline |
| `OrderFulfillment` ↔ `PaymentProcessing` (internal) | gRPC | Same rationale; payment team wants strong typing to prevent accidental schema drift |
| External storefront ↔ `OrderFulfillment` | REST + OpenAPI | Third-party clients, mobile apps; wide tooling support; cacheable catalog reads |
| Product BFF (mobile app) | GraphQL | Mobile client needs composite views (product + inventory + price); query flexibility reduces round trips |
| Async events (all) | Avro + Schema Registry on Kafka | Broker-level schema validation; backward compatibility enforced on publish |

---

#### Ship-vs-Harden Dial

| Seam | Fast Cut | Hardened Build | Upgrade Trigger |
|---|---|---|---|
| `OrderFulfillment` / `InventoryManagement` | Modular monolith: two modules, enforced package boundaries, same Postgres DB with schema-per-module | Separate service + separate DB + gRPC contract | Inventory team hits independent deploy need, or stock throughput diverges from order throughput |
| `OrderFulfillment` / `PaymentProcessing` | Separate from day one (PCI scope forces isolation) | Already hardened | N/A — this boundary is a one-way door |
| Any context / `NotificationService` | In-process event emission via an internal event bus (simple function call list) | Kafka topic + separate consumer service | Fan-out destinations exceed 3, or notification volume triggers independent scaling need |
| External API | REST on a single app server | REST behind an API gateway with rate limiting, auth offload, and versioning | Public traffic, third-party developer ecosystem, or SLA differentiation |

---

#### Tracked Deferrals (Debt Log)

```
[DEFERRED-001] InventoryManagement extraction
  Deferred: physical service split
  Current form: module in OrderFulfillment monolith, schema-isolated in Postgres
  Triggers to revisit:
    - Catalog/Inventory team headcount > 8
    - Inventory deploys blocked by OrderFulfillment release cadence > 1x/month
    - Inventory throughput requirements exceed order throughput by 10x
  Owner: Squad B lead
  Review date: Q4 2026

[DEFERRED-002] NotificationService extraction
  Deferred: Kafka + separate consumer
  Current form: in-process event bus, direct SMTP/push calls
  Triggers to revisit:
    - Fan-out to > 3 downstream channels
    - Notification failures causing order service latency
    - Need for replay or dead-letter handling
  Owner: Squad D lead
  Review date: Q3 2026
```

---

### Skeleton (fill in for your domain)

```markdown
## Service-Boundary Proposal: [Your System Name]

**Team shape:**
- Squad / Team 1: [name, size, owns]
- Squad / Team 2: ...

---

### Bounded Contexts

| Context | Owner | Core Data | Boundary Rationale |
|---|---|---|---|
| `ContextName` | Squad X | table1, table2 | Why this is a coherent unit |

---

### Transactional Boundary Analysis

| Operation pair | Atomic? | Placement |
|---|---|---|
| Op A + Op B | Yes / No | Same service / saga / eventual |

---

### Sync vs. Async Per Interaction

| From | To | Style | Reason |
|---|---|---|---|
| `ContextA` | `ContextB` | Sync / Async | ... |

---

### API Style Decisions

| Boundary | Style | Reason |
|---|---|---|
| Internal A↔B | gRPC / REST / GraphQL | ... |
| External clients | REST / GraphQL | ... |

---

### Ship-vs-Harden Dial

| Seam | Fast Cut | Hardened Build | Upgrade Trigger |
|---|---|---|---|
| A / B | Modular monolith | Separate service | ... |

---

### Tracked Deferrals

[DEFERRED-XXX] Name
  Deferred: what you're not doing yet
  Current form: what you're doing instead
  Triggers to revisit: measurable conditions
  Owner: [person]
  Review date: [quarter]
```

---

## Pitfalls

**Pitfall 1: Drawing boundaries around technical layers instead of business capabilities.**

"The database service," "the API gateway," "the cache layer" are not service boundaries. They are infrastructure components. A service should own a business capability end to end: its own storage, its own API, its own business logic. If your `UserService` owns users but a `DatabaseService` owns the actual writes, you have split the wrong dimension and introduced a layer of coupling that buys you nothing.

*Fix:* Name your contexts with business verbs. Every context should be explainable in one sentence to a non-technical stakeholder: "The Inventory team owns the real-time count of available stock and the rules for reserving and releasing it."

---

**Pitfall 2: Making every boundary a microservice on day one.**

This is the most common failure mode for teams that have read the microservices literature but not yet paid the operational bill. Six services with three engineers is a recipe for a system where everyone is on call for everything, where deploys require choreographing six pipelines, and where adding a feature requires opening PRs in four repositories.

*Fix:* Start as a modular monolith. Enforce the boundaries in code. Extract to a separate service only when a specific, measurable trigger is hit — not because "that's how Netflix does it."

---

**Pitfall 3: Splitting services before splitting teams.**

If one team owns two services, those services will drift toward coupling. The team will take shortcuts across the boundary because it feels like internal refactoring, not an API contract change. Six months later the two services share a database table, call each other's internal endpoints, and can only be deployed together.

*Fix:* Conway's Law runs in one direction. If you want a clean architectural boundary, put it between two teams first. The architecture will follow the org chart.

---

**Pitfall 4: Choosing sync everywhere because it feels simpler.**

Synchronous chains of calls are brittle. If Service A calls B which calls C which calls D, and D has a 10-second timeout, Service A's P99 latency is now at least 10 seconds. Availability compounds multiplicatively: if each service is 99.9% available, a chain of five synchronous calls is 99.5% available. More services, more calls, lower availability — without anyone intending it.

*Fix:* For every synchronous call, ask: "Does the caller actually need this response to proceed?" If the honest answer is no, make it async. Async does not mean unreliable — it means you are explicit about the delivery guarantee and you build the observability to monitor it.

---

**Pitfall 5: Choosing async everywhere because it feels modern.**

Async introduces its own failure modes: messages can be lost, reordered, or processed multiple times. If a payment-processing step is async and the consumer is down, customers are silently charged without their orders being fulfilled. "Eventual consistency" is not a get-out-of-jail-free card — it is a contract that must be honored, monitored, and designed for.

*Fix:* Use async for interactions where eventual consistency is genuinely acceptable. Document what "eventual" means: "within 30 seconds under normal load." Build dead-letter queues, alerting on processing lag, and idempotent consumers from the start.

---

**Pitfall 6: Treating API style as a technology preference rather than a coupling decision.**

Teams that choose gRPC because "it's faster" without versioning their `.proto` files will break clients on every schema change. Teams that choose REST because "it's simpler" and never add an OpenAPI spec will have API contracts that exist only in institutional memory.

*Fix:* Whatever style you choose, treat the contract as a first-class artifact. Version it, test it, and run contract tests (Pact, Dredd, or schema registry validation) in CI so you know immediately when a change is breaking.

---

**Pitfall 7: Ignoring the distributed monolith failure mode.**

The classic tell: services are deployed separately but share a database. Or: deploying Service B requires Service A to be deployed first because the schema migration runs in A's deploy pipeline and B reads the new columns. Or: Service A calls Service B which calls Service C which calls Service A in a cycle.

*Fix:* Each service must own its own data. Services communicate only through published APIs or events, never through shared database tables. Before splitting a service, verify the seam is truly clean: no shared tables, no circular dependencies, no coordinated deploys.

---

## Terms Used

- **Cohesion**: The degree to which elements inside a module belong together and serve the same responsibility. High cohesion is a goal.
- **Coupling**: The degree to which a module depends on the internals of other modules. Low coupling is a goal.
- **Bounded context**: A named domain boundary within which a specific model applies and a specific team has ownership. Comes from Domain-Driven Design.
- **Modular monolith**: A single deployable artifact whose internal modules enforce strict API boundaries and data isolation, as if they were separate services.
- **Distributed monolith**: The worst-of-both-worlds failure where services are deployed separately but remain tightly coupled in data, contracts, or deploy cadence.
- **Transactional boundary**: The set of operations that must succeed or fail atomically. Operations within a transactional boundary belong in the same service or database.
- **Saga**: A pattern for managing distributed transactions: a sequence of local transactions, each with a compensating transaction that can undo it if a later step fails.
- **Compensating transaction**: An explicit undo operation that reverses the effect of a completed step in a saga.
- **Sync (synchronous) interaction**: A call where the caller blocks and waits for a response before proceeding.
- **Async (asynchronous) interaction**: A call where the caller sends a message and continues; the response (if any) arrives later through a separate channel.
- **REST**: An HTTP-based API style, resource-oriented, typically using JSON. Contract-light by default; requires OpenAPI or equivalent for enforcement.
- **gRPC**: An RPC framework using HTTP/2 and Protocol Buffers. Contract-heavy by design; high performance; ideal for internal service-to-service calls.
- **GraphQL**: A query language for APIs where the client specifies the exact data shape. Ideal for BFF layers aggregating multiple backend sources.
- **Conway's Law**: The observation that a system's architecture will mirror the communication structure of the organization that built it.
- **Inverse Conway Maneuver**: Deliberately designing the team structure to produce the desired architecture, rather than letting the architecture follow the existing org chart.
- **Team Topologies**: A framework (Skelton and Pais) that names four team types — stream-aligned, platform, enabling, complicated-subsystem — and defines their interaction modes.
- **BFF (Backend for Frontend)**: An API layer purpose-built for a specific client (mobile, web, third-party), typically aggregating multiple backend services.
- **Dead-letter queue**: A queue where messages that fail processing repeatedly are routed, so they can be inspected and reprocessed without blocking the main queue.
- **Operational tax**: The ongoing engineering cost of running distributed infrastructure — tracing, retries, timeouts, deployment complexity, schema versioning.
- **Schema Registry**: A service that stores and validates event schemas (typically Avro), enforcing backward compatibility on produce and consume.
- **Contract test**: A test that verifies a service's API or event conforms to the contract that consumers expect, without running the full integration.

---

## Going Deeper

**Read:**
- *Building Microservices* by Sam Newman — the definitive treatment of service decomposition, data isolation, and the operational tax, with extensive discussion of when not to split.
- *Team Topologies* by Skelton and Pais — the framework behind Inverse Conway Maneuver; essential reading for connecting org design to architecture.
- *Designing Data-Intensive Applications* by Martin Kleppmann — Chapter 9 on consistency and Chapter 11 on stream processing are the best technical treatment of the async/consistency tradeoffs introduced here.
- *Domain-Driven Design* by Eric Evans — the source of bounded context and the vocabulary for drawing domain boundaries before drawing service boundaries.

**Practice:**
- Take a system you know well and draw its actual bounded contexts. Then draw the team boundaries that would be needed to enforce them cleanly. Where do they differ from the current org chart?
- Find one synchronous call in a system you work on and trace its blast radius: what services fail if the callee goes down for 60 seconds? Is that acceptable?
- Run the ship-vs-harden dial on one seam in a real system: write the fast cut, write the hardened build, and write the measurable trigger that separates them.

**Bridge to L08:** You now know where to draw the lines. The next rung goes inside the lines — to the data layer, where the most expensive-to-undo decisions live. Choosing your consistency model, your caching strategy, and your sharding scheme are the decisions that aging systems most regret. L08 gives you the tools to make them with failure modes in view rather than after the fact.
