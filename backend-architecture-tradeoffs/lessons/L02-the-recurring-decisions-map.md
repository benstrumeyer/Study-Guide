# The Map of Recurring Decisions
> **Learn the terrain before you pick a path**: Every backend faces the same ~10 forks. This lesson names them, tells you what is actually being traded at each one, and gives you the single smell that tells you the fork is in front of you right now.

**Tier:** Beginner  ·  **Lesson handle:** A one-line-per-decision cheat sheet — name, the question it answers, and the smell that signals you need to decide it now.

---

## Intuition

Imagine you are driving across an unfamiliar country. You have not yet decided on a route, but you know — because someone handed you a map at the border — that you will encounter roughly ten types of terrain: mountain passes, river crossings, toll roads, ferry terminals. You do not need to know right now which pass you will take or which ferry line is fastest. You just need to know that the Alps exist, that the Rhine must be crossed somewhere, and that ferry terminals require you to book in advance. With that map in hand, when you hit the first mountain village and see road signs, you recognize the situation. You are not surprised. You know what kind of decision is coming.

Backend architecture works the same way. There are roughly ten recurring decision forks that appear, in some form, in nearly every non-trivial system. They are not exotic. They are the Alps and the river crossings of distributed software. Engineers who have built a few systems recognize them instantly. Engineers who have not built enough systems get surprised by them — and because they are surprised, they often make the decision reflexively, based on the last thing they read on a blog, rather than on the actual constraints of their situation.

This lesson is the map. It does not tell you which road to take. That comes in later rungs. It tells you what the roads are, what is actually being traded at each fork, and — most practically — what the early symptom looks like when that fork is approaching in your own system.

Read this lesson actively. For each decision, ask yourself: "Have I seen this fork before? What did the system I was working on actually decide? Was that decision made on purpose, or did it just happen by default?"

The defaults are the traps. Every one of these decisions has a default — the thing you get when you do not decide. The defaults are not always wrong, but they should never be invisible. This lesson makes them visible.

---

## What's Actually Happening

Each recurring decision is a point in a system's design where two fundamentally different approaches are available, each optimizing for different goals — and those goals genuinely conflict. That is what makes them decisions rather than implementation details. Implementation details have one clearly correct answer given the requirements. Decisions are where the requirements themselves pull in different directions.

There is a structure common to all of them:

1. **A resource that is scarce or has a cost** — latency, developer time, operational complexity, money, consistency, throughput, deployment independence.
2. **Two strategies that trade against each other across that resource** — one optimizes X at the cost of Y; the other optimizes Y at the cost of X.
3. **A context that determines which trade is acceptable** — which is why the same decision can have different right answers in different organizations building different products.

When you see a recurring decision, what you are really seeing is a specific resource scarcity expressing itself. The monolith-vs-microservices decision is really about deployment independence and operational complexity. The sync-vs-async decision is really about coupling and latency tolerance. The build-vs-buy decision is really about time and control. Naming the resource makes the tradeoff concrete. It converts "it depends" into "it depends on how much deployment independence we need relative to how much operational complexity we can absorb."

That conversion — from vague dependency to named resource — is the skill this lesson is training. Later rungs will teach you how to measure the resource and make the call. This rung teaches you to name the fork when you see it.

---

## The Workflow (Copy This)

Run this procedure whenever you join a new system, inherit a codebase, or start a greenfield design. It takes about thirty minutes with a whiteboard and produces a fast orientation to where the real architectural decisions live.

**Step 1: List the system's main responsibilities.**
Write down, in one sentence each, what the system does. "Accepts ride requests from riders." "Dispatches drivers in real time." "Stores ride history for billing." Keep these at the capability level, not the code level.

**Step 2: For each responsibility, scan the cheat sheet below.**
Ask: "Which of the ten recurring decisions is most live for this capability?" A responsibility might touch several, but usually one fork dominates. Note it.

**Step 3: Check the smell column.**
For each fork you flagged, read the smell. Is that smell present in the system right now? If yes, the decision is active — the system is in the middle of the fork whether it knows it or not. Mark it "active."

**Step 4: Check what the current system decided — or defaulted to.**
Most systems have made these decisions implicitly. "We use Postgres" is an implicit SQL decision. "Everything is one Django app" is an implicit monolith decision. Write down what the current answer is for each active fork.

**Step 5: Note whether the decision was intentional.**
If there is an ADR (Architecture Decision Record), a design doc, or even a Slack message explaining why — the decision was intentional. If you cannot find a reason, it was probably a default. Defaults are not always wrong, but they are worth examining.

You will not resolve any of these forks in this exercise. The goal is a populated map: which forks are live, what the current implicit answer is, and which ones might be worth revisiting.

---

## The Recurring Decisions — Full Treatment

### 1. Monolith vs. Service Decomposition

**What is actually being chosen:** How many independently deployable units the system is made of, and therefore who can deploy what without coordinating with whom.

In a monolith, all the code lives in one deployable artifact. Deploying a fix to the billing module means deploying the entire application. The teams that own user authentication, the ride-dispatch engine, and the billing reports all ship together. That creates coupling at the deployment level — and coupling at the deployment level eventually becomes coupling at the organization level, because every team has to coordinate every release.

In a service-decomposed architecture (ranging from a handful of services to the extreme of microservices), each service deploys independently. The billing team ships billing without waiting for the dispatch team. But now the dispatch service and the billing service have to communicate over a network, which means latency, serialization, partial failure, and distributed tracing. You traded deployment coupling for operational complexity.

**The one symptom that tells you this fork is live:** Your release process has a "coordination tax" — a recurring multi-team meeting, a shared release calendar, or a rule like "deployments freeze on Fridays because too many teams are touching prod." That tax is the deployment coupling becoming visible. The question is whether decomposing the most contentious seams would reduce the tax more than it would increase operational overhead.

**The default you get if you do not decide:** Monolith. You start with one Django app, one Rails app, one Spring Boot application, and you keep adding to it. This is a perfectly reasonable default for the first two years of almost any product. The monolith default stops being free when the coordination tax starts exceeding the operational cost of a seam.

---

### 2. Synchronous vs. Asynchronous Communication

**What is actually being chosen:** Whether a caller waits for the result before moving on, or whether it fires the work and continues — and consequently, how tightly the availability of two components is coupled.

When Service A calls Service B synchronously, A is blocked until B responds. If B is slow, A is slow. If B is down, A fails. The call graph of a synchronous system is a chain of dependencies, and the weakest link sets the availability ceiling for the whole chain. The upside is simplicity: the caller always knows whether the work succeeded before it continues.

When A sends a message to a queue and B processes it asynchronously, A and B are decoupled in time. B can be down for ten minutes and A never notices, because the messages are buffered. But now A does not know when the work completed, and it may never learn whether B succeeded or failed without a separate notification mechanism. The upside is resilience and throughput; the downside is operational complexity and the need to design for eventual state.

**The one symptom that tells you this fork is live:** You catch yourself writing code that says "call Service B, wait for it to finish, then call Service C, wait for it to finish, then respond to the user" — and the total latency is adding up to multiple seconds. Or the converse: you realize that a failure in one step is causing the entire user-facing operation to fail, when the user could have gotten a "we will process this in the background" response and moved on. Either symptom means you are at the sync/async fork.

**The default you get if you do not decide:** Synchronous HTTP. REST over HTTP is the path of least resistance for service-to-service communication. It is not wrong, but it silently installs the coupling. The queue-based decoupling default costs more to set up and requires more operational care. Most teams reach for sync first and add async when the coupling bites them — which is reasonable, but better when it is a conscious decision.

---

### 3. SQL vs. NoSQL (Relational vs. Non-Relational Storage)

**What is actually being chosen:** Whether the data model is normalized, queryable by arbitrary joins, and strongly consistent — or whether it is denormalized, pre-shaped for specific access patterns, and horizontally scalable at the cost of weaker consistency and fewer query-time flexibility options.

This fork is widely misunderstood because it gets framed as "old vs. new" or "worse vs. better." Neither is accurate. A relational database gives you: a schema enforced by the engine, arbitrary multi-table joins, ACID transactions that span multiple rows, and decades of operational tooling. A document store (MongoDB, DynamoDB, Firestore) gives you: a flexible schema that can evolve without migrations, pre-shaped data retrieval in a single read for the common access pattern, and horizontal scalability that is genuinely difficult to achieve with relational engines. The cost of the document store is that joins become your problem — you denormalize deliberately, which means you think hard about access patterns upfront and you pay a write amplification cost when the same data needs to exist in multiple shapes.

The practical summary: SQL is the right default for most business data, because the access patterns are not fully known upfront and you will want to ask questions of the data you did not anticipate. NoSQL makes sense when you have a known, stable access pattern and the query volume is high enough that horizontal sharding is a real requirement — or when the data is genuinely document-shaped and you would be fighting the relational model.

**The one symptom that tells you this fork is live:** You are writing a query that joins five tables and it runs in three seconds, or you find yourself adding a read replica just to handle reporting queries, or you realize your data is a JSON blob that you are awkwardly storing in a TEXT column. All of these are the relational-vs-document fork becoming visible.

**The default you get if you do not decide:** Postgres (or MySQL). This is actually a good default for most use cases. The fork becomes live when scale or schema flexibility specifically requires revisiting it.

---

### 4. Strong Consistency vs. Eventual Consistency

**What is actually being chosen:** Whether every reader sees the most recent write immediately, or whether the system guarantees convergence eventually but allows stale reads in the interim — and consequently, how much coordination overhead the system pays at write time.

Strong consistency means: after a write completes, any subsequent read by any node or client will see that write. Achieving this across multiple servers requires coordination — typically a leader, a quorum, or a two-phase commit — which adds latency and creates a single point of contention. For data where stale reads cause real harm — bank balances, inventory counts, seat reservations — strong consistency is the price of correctness.

Eventual consistency means: after a write, different nodes may temporarily return different values, but they will converge to the same value without further writes. This buys significant throughput and availability improvements — a system that does not need to coordinate writes across replicas can handle much higher write rates. For data where stale reads are tolerable — a social media like count, a product's view count, a search index that lags by a few seconds — eventual consistency is often the right trade.

The mistake is choosing globally. Real systems need strong consistency for some data and can tolerate eventual consistency for others. The user's bank balance needs strong consistency. The number of users currently viewing a product page can be eventually consistent. Applying one model globally either over-pays (strong consistency everywhere is slow) or under-pays (eventual consistency everywhere causes anomalies in places they really hurt).

**The one symptom that tells you this fork is live:** You are building a feature where two users can modify the same record concurrently — an inventory item that two buyers are purchasing simultaneously, a document that two editors are updating, a shared counter. Or you are considering read replicas for a hot table. Either situation puts you at the consistency fork.

**The default you get if you do not decide:** Whatever your database default is. Postgres gives you strong consistency by default on a single node. The moment you add a read replica, you have introduced eventual consistency for reads that hit the replica — often without the team realizing it.

---

### 5. Cache or Not (and What to Cache)

**What is actually being chosen:** Whether to trade memory and cache-invalidation complexity for lower latency and reduced load on the origin — and at which layer of the stack to make that trade.

Caching is a spectrum. HTTP response caching at the CDN layer, in-process memory caching with a TTL, a shared Redis cache, query-result caching, full-page caching — these are all different tools with different invalidation semantics and different failure modes. What they share: you are storing a computed result somewhere faster than the source of truth, and you accept that the cached value may be stale for some window of time.

The real decision is not "cache or not" but "cache what, at which layer, with what TTL, and how does invalidation work when the source data changes?" The invalidation question is the hard one. Phil Karlton's famous quip — "There are only two hard things in computer science: cache invalidation and naming things" — is funny because it is true. A cache that does not invalidate correctly does not make the system faster; it makes it faster and wrong.

**The one symptom that tells you this fork is live:** A specific endpoint or query is appearing at the top of your slow-query log repeatedly with the same inputs, or a single database table is absorbing a disproportionate share of read load. That is the pattern of cacheable data. The fork is live the moment you notice the repetition.

**The default you get if you do not decide:** No cache. This is correct for systems where data mutates frequently and staleness is not acceptable. The default becomes expensive when the same expensive computation is repeated thousands of times per minute for the same inputs.

---

### 6. REST vs. gRPC vs. GraphQL

**What is actually being chosen:** The contract format and transport protocol for a communication boundary — and consequently, who has power over the contract, how hard versioning is, and what the client's query flexibility looks like.

REST (typically JSON over HTTP/1.1) is the lingua franca of web APIs. Every HTTP client speaks it. The browser, the mobile app, the third-party integration — all of them can call a REST API without special tooling. The cost is: there is no enforced schema (unless you add OpenAPI separately), the client gets whatever shape the server decided to return (which may be too much or too little), and versioning is entirely managed by convention.

gRPC uses Protocol Buffers and HTTP/2. The schema is enforced at compile time — if client and server disagree on a field, the build fails. Binary serialization is significantly faster and smaller than JSON. Bidirectional streaming is first-class. The cost: not every client can speak gRPC easily (browsers especially), and the tooling is more complex. gRPC is the right choice for high-throughput, latency-sensitive service-to-service communication where both ends are under your control.

GraphQL gives the client the power to specify exactly what data it wants in a single request. The client asks for the fields it needs; the server assembles the response. This eliminates over-fetching (the server returns too many fields) and under-fetching (the client needs multiple round trips to assemble data from several endpoints). The cost: caching is harder (the query is a POST body, not a URL), and the server must implement a resolver architecture that is operationally more complex than a simple REST controller.

**The one symptom that tells you this fork is live:** You have a mobile app that is calling five separate REST endpoints to assemble a single screen (under-fetching) — GraphQL. You have two internal services calling each other ten thousand times a second and JSON serialization is showing up in your profiler (high-volume internal service) — gRPC. You are building a public API that third-party developers will call from any language or browser — REST. Each of these smells points to a different option.

**The default you get if you do not decide:** REST over JSON. This is a reasonable default for almost all cases. The fork becomes live when either performance (gRPC) or client flexibility (GraphQL) is a concrete, measured pain point.

---

### 7. Single-Tenant vs. Multi-Tenant

**What is actually being chosen:** Whether each customer gets their own isolated instance of the system, or whether all customers share one system with logical isolation — and consequently, how you isolate data, how you handle noisy neighbors, and how you price and operate the product.

Single-tenancy means each customer has their own deployment: their own database, their own application servers, their own VPC. The data isolation is total. A bug that corrupts one customer's data cannot affect any other customer. But operating one deployment per customer does not scale gracefully — at a hundred customers you have a hundred databases to migrate, a hundred deployments to monitor, a hundred versions to keep in sync.

Multi-tenancy means all customers share infrastructure, with a `tenant_id` column in every table (or a separate schema per tenant in Postgres, or a separate RLS policy). Operational efficiency is high: you run one database migration and all customers are upgraded. The risk is that a bug in the tenant isolation logic allows Customer A to see Customer B's data — a catastrophic security failure — and that a heavy customer (the noisy neighbor) can degrade performance for everyone else.

The middle path is increasingly common: shared application tier, separate database per tenant. This gives operational efficiency at the application layer while maintaining strong data isolation. It is more complex to set up but avoids the nightmare of multi-tenant data leakage.

**The one symptom that tells you this fork is live:** You are selling B2B software. The moment your first enterprise customer says "we need to know our data is isolated from other customers" — or the moment you have a prospect who is a direct competitor of one of your existing customers — you are at the multi-tenancy fork. If you built single-tenant and the operational burden of managing hundreds of deployments is becoming real, the fork is live from the other direction.

**The default you get if you do not decide:** Depends on the origin story. B2C products built quickly default to full multi-tenancy because it is operationally simple. B2B products built for enterprise default to single-tenancy because the sales conversation demands it. The fork is live when the default is misaligned with what the customers actually need.

---

### 8. Build vs. Buy (or Managed vs. Self-Hosted)

**What is actually being chosen:** Whether to solve a problem by writing custom code (or running open-source software yourself), or by paying for a service that solves the problem for you — and consequently, how much control and customization you have versus how much time and operational overhead you save.

This fork appears in disguise constantly. "Should we build our own authentication system or use Auth0?" is build vs. buy. "Should we run our own Kafka cluster or use Confluent Cloud?" is build vs. buy. "Should we write our own PDF generation service or use a third-party API?" is build vs. buy.

The buy option trades money for time and operational simplicity. The build option trades time and operational complexity for control, customization, and (at very high scale) cost reduction. The mistake is evaluating only the build cost and forgetting the operational cost: running your own Kafka cluster is not free after you write the code to set it up. It requires ongoing maintenance, version upgrades, capacity planning, incident response. Every "build" decision installs a hidden recurring operational tax.

The right question is: "Is this problem a core differentiator for our product, or is it infrastructure?" Authentication, PDF generation, email delivery, payment processing, and search are rarely differentiators. The email infrastructure does not make Stripe better than its competitors. Stripe's core payment logic does. Stripe should build the payment logic and buy the email delivery.

**The one symptom that tells you this fork is live:** You are about to write code to solve a problem that is not specific to your product's core logic. Someone on the team says "let's just build a simple version of X" — and X is something that has mature commercial or open-source solutions. That is the smell.

**The default you get if you do not decide:** Engineers default to building. Building is what engineers do, and it is satisfying. The buy option requires someone to push back and say "this is not the thing we should be spending time on." That push-back is the decision.

---

### 9. Stateless vs. Stateful Services

**What is actually being chosen:** Whether a service instance holds no per-request or per-user state in memory (stateless), so any instance can handle any request, or whether it holds state in memory that must be preserved across requests from the same client (stateful).

Stateless services scale horizontally without coordination. If you need to handle more load, you add instances. A load balancer can send any request to any instance because all instances are equivalent. Horizontal scaling is cheap and operational complexity is low.

Stateful services bind a client to a specific instance — either through sticky sessions, or because in-memory state is required for correct operation. WebSocket connections are inherently stateful: a client is connected to a specific server, and if that server dies, the connection dies with it. Gaming servers that hold the live state of a match in memory are stateful. Real-time collaborative editing servers that hold a document's operational transform log in memory are stateful.

The practical advice: make services stateless wherever possible. Push state to an external store — a database, a cache, a queue — so the application tier can remain stateless and therefore horizontally scalable without coordination. Reserve stateful services for cases where the latency of external state access is genuinely incompatible with the latency requirement.

**The one symptom that tells you this fork is live:** You are building a real-time feature — a chat connection, a live dashboard, a collaborative tool — and you realize the server needs to "remember" something about a connected client between messages. Or you are debugging a load-balancing problem and you discover that certain requests only work on certain servers because of in-memory state. Both are the stateful service fork.

**The default you get if you do not decide:** Stateless, for most HTTP services. The fork becomes live the moment WebSockets, streaming, or low-latency in-memory state enter the picture.

---

### 10. Vertical Scaling vs. Horizontal Scaling

**What is actually being chosen:** Whether to handle more load by making the machine bigger (vertical) or by adding more machines (horizontal) — and consequently, what the ceiling of the approach is and how the system must be architectured to exploit it.

Vertical scaling (bigger instances) is operationally simple. There is one server; you give it more CPU and RAM. The application does not need to change. The ceiling is the largest instance your cloud provider offers, which is significant but finite, and the cost grows nonlinearly — doubling the RAM does not double the price, it more than doubles it.

Horizontal scaling (more instances) has no fixed ceiling in theory — you can always add more servers. But it requires the application to be architectured for it: stateless services, sharded data stores, and an awareness that requests will arrive at different instances. Horizontal scaling is the only realistic option for systems that need to handle global traffic spikes measured in orders of magnitude.

This fork is closely related to the stateless-vs-stateful fork. Stateless services scale horizontally by default. Stateful services require additional engineering to scale horizontally. The decision to scale horizontally is often the forcing function that drives the decision to make services stateless.

**The one symptom that tells you this fork is live:** Your monitoring shows a single instance at CPU or memory saturation during peak load. The first response — "let's upgrade to a bigger box" — is a vertical scaling decision. The question is whether a bigger box is a permanent solution or a short-term bridge before horizontal scaling is needed.

**The default you get if you do not decide:** Vertical, initially. It is operationally simpler. The fork becomes live when the biggest available instance is still not enough, or when the cost curve of vertical scaling becomes unreasonable.

---

## Produce the Artifact

Below is the cheat sheet that is the deliverable for this rung. Copy it, fill in the "Current Answer" and "Intentional?" columns for your own system, and mark each decision Active, Latent, or Resolved.

**Status definitions:**
- **Active**: The smell is present right now. This decision is live.
- **Latent**: The smell is not present yet, but you can see it coming within the next 6–12 months.
- **Resolved**: The decision was made explicitly and the reasoning is documented.

---

### The Recurring Decisions Cheat Sheet

| # | Decision Name | The Question It Answers | The Smell That Signals It Is Live | Current Answer | Intentional? | Status |
|---|---|---|---|---|---|---|
| 1 | **Monolith vs. Service Decomposition** | How many independently deployable units does the system have? | Teams need to coordinate every release; "deployment freeze" is a regular event | | | |
| 2 | **Synchronous vs. Asynchronous Communication** | Does the caller wait for the result, or fire and continue? | Latency adds up across chained calls; one slow dependency fails the whole operation | | | |
| 3 | **SQL vs. NoSQL** | Is the data model relational and queryable by arbitrary joins, or denormalized for known access patterns? | Five-table joins running slow; or JSON blobs awkwardly stuffed into TEXT columns | | | |
| 4 | **Strong vs. Eventual Consistency** | Does every reader see the latest write immediately, or does the system converge over time? | Two users modifying the same record concurrently; or read replicas being added to a hot table | | | |
| 5 | **Cache or Not** | Is a computed result stored closer to the reader to avoid recomputing it? | The same expensive query appears repeatedly at the top of the slow-query log | | | |
| 6 | **REST vs. gRPC vs. GraphQL** | What contract format and transport governs a communication boundary? | Mobile app making five round trips to assemble one screen; or JSON serialization in the profiler for internal calls | | | |
| 7 | **Single-Tenant vs. Multi-Tenant** | Does each customer get their own isolated instance, or do all customers share infrastructure? | Enterprise prospect asking "how is our data isolated?"; or operational overhead per customer becoming unsustainable | | | |
| 8 | **Build vs. Buy** | Is this solved by custom code, or by a commercial/managed service? | Team about to build something that already has mature third-party solutions | | | |
| 9 | **Stateless vs. Stateful Services** | Does the service hold per-client state in memory, or is all state external? | Real-time feature requiring server-side memory of connected clients; or certain requests only working on certain instances | | | |
| 10 | **Vertical vs. Horizontal Scaling** | Do we handle more load with bigger machines or more machines? | Single instance at CPU/memory saturation during peak; cost of the next vertical tier is unreasonable | | | |

---

**How to use this cheat sheet:**

1. Print or paste it into a shared doc with your team.
2. Fill in "Current Answer" for each row based on what the system actually does today — not what you wish it did.
3. For each row, mark "Intentional?" as Yes (there is a documented reason), No (it was a default), or Unknown (you cannot find the reasoning).
4. Assign a Status: Active, Latent, or Resolved.
5. Any row that is Active and Intentional: No is a candidate for the deeper evaluation process in later rungs.

The goal is not to second-guess all ten decisions at once. The goal is to make the implicit explicit. Once you can see which decisions were made on purpose and which were defaults, you know where to spend attention.

---

## Pitfalls

### Pitfall 1: Treating these as independent decisions

They are not. The decisions couple to each other in ways that matter. If you decompose into microservices (decision 1), you will immediately need to decide on synchronous vs. asynchronous communication between them (decision 2), and the communication protocol (decision 6). If you choose horizontal scaling (decision 10), you are almost forced toward stateless services (decision 9). If you choose multi-tenancy (decision 7), the consistency question (decision 4) gets much harder.

**The fix:** When one decision becomes active, scan the cheat sheet and ask which other decisions it is pushing you toward. Note the dependencies explicitly.

### Pitfall 2: Deciding all ten at once at the start of a greenfield project

The instinct to "design the whole architecture upfront" is understandable but expensive. Many of these decisions can be deferred safely — the monolith default is fine for two years; the SQL default is fine until you have real query performance data; the synchronous default is fine until you have measured the coupling cost. Deciding early forces you to commit to constraints you do not yet understand.

**The fix:** Separate the decisions into "must decide now" (because the cost of changing later is prohibitive) and "can defer" (because the default is acceptable and the real constraints are not yet visible). Rung 5 of this curriculum — on one-way doors and blast radius — gives you the framework for that triage.

### Pitfall 3: Using the wrong smell to diagnose the fork

The smells in the cheat sheet are heuristics, not proofs. The slow-query symptom might mean you need a cache, or it might mean you need a better index, or it might mean you are running a bad query. The coordination-tax smell might mean you need microservices, or it might mean you need a better release process. Do not jump from smell to solution without ruling out the simpler explanations first.

**The fix:** When a smell appears, write down at least two possible explanations before picking one. Cheap investigations — adding an index, profiling a query, running a load test — are almost always worth doing before committing to an architectural change.

### Pitfall 4: Treating "buy" as always cheaper

The buy option has a sticker price that is visible. The operational cost of "build" is often invisible because it is distributed across engineering time over months. But managed services have their own hidden costs: vendor lock-in, feature constraints, pricing changes, dependency on a third party's reliability. "Buy" is not automatically cheaper.

**The fix:** When evaluating build vs. buy, write down the total cost of ownership for both options over 24 months — not just the initial build or licensing cost. Include the operational tax for build and the lock-in risk for buy.

### Pitfall 5: Applying the same consistency model everywhere

The consistency fork (decision 4) is the one most likely to be applied globally and incorrectly. Teams either default to strong consistency everywhere (because it feels safer) or to eventual consistency everywhere (because it scales better) without asking which data classes actually need which model.

**The fix:** For each consistency decision, name the specific data entity it applies to. "User account balance: strong consistency. Product view count: eventual consistency." Never apply a consistency model to "the system" — always apply it to a specific datum.

---

## Terms Used

- **Monolith**: A system where all components are bundled into a single deployable artifact. Deployment of any component requires deploying the whole.
- **Microservices**: An architecture where each component is independently deployable. The boundary between services is enforced at the network level.
- **Service decomposition**: The general practice of splitting a system into independently deployable units, ranging from a handful of services to the microservices extreme.
- **Synchronous communication**: A call pattern where the caller blocks and waits for the callee to return a result before continuing.
- **Asynchronous communication**: A call pattern where the caller sends a message and continues without waiting for the result. The callee processes the message at its own pace.
- **Message queue**: An intermediary that buffers messages between a sender and receiver, enabling asynchronous communication and decoupling availability.
- **Relational database (SQL)**: A database that stores data in tables with enforced schemas, supports multi-table joins, and provides ACID transaction guarantees.
- **Document store (NoSQL)**: A database that stores data as documents (often JSON), with flexible schemas and access patterns optimized for pre-shaped data retrieval.
- **Strong consistency**: A guarantee that any read after a write will return the most recently written value, across all nodes.
- **Eventual consistency**: A guarantee that all nodes will converge to the same value given sufficient time, but reads immediately after a write may return stale data.
- **Cache**: A layer that stores the result of an expensive computation closer to the reader, reducing the need to recompute or re-fetch it from the origin.
- **Cache invalidation**: The process of removing or updating a cached value when the source data changes, to prevent stale reads.
- **TTL (Time To Live)**: A duration after which a cached value is considered stale and must be re-fetched.
- **REST**: Representational State Transfer — an architectural style for APIs using HTTP verbs (GET, POST, PUT, DELETE) and URLs as resource identifiers.
- **gRPC**: A high-performance RPC framework using Protocol Buffers and HTTP/2. Commonly used for internal service-to-service communication.
- **GraphQL**: A query language for APIs where the client specifies the shape of the data it wants, eliminating over-fetching and under-fetching.
- **Single-tenancy**: An architecture where each customer has a dedicated, isolated deployment (database, servers, infrastructure).
- **Multi-tenancy**: An architecture where all customers share infrastructure, with logical isolation implemented in the application layer (e.g., `tenant_id` columns).
- **Noisy neighbor**: In a multi-tenant system, a customer whose heavy usage degrades performance for other customers sharing the same infrastructure.
- **Build vs. buy**: The decision to solve a problem with custom code (build) or a third-party product or managed service (buy).
- **Vendor lock-in**: The dependency that accumulates when a system is tightly coupled to a specific vendor's proprietary API, data format, or feature set.
- **Stateless service**: A service that holds no per-request or per-client state in memory; any instance can handle any request.
- **Stateful service**: A service that holds state in memory that must be preserved across requests from the same client.
- **Vertical scaling**: Increasing capacity by upgrading to a larger, more powerful machine.
- **Horizontal scaling**: Increasing capacity by adding more machines, distributing load across instances.
- **ADR (Architecture Decision Record)**: A short document that records the context, options considered, and reasoning behind a significant architectural decision.
- **Deployment coupling**: The property of a system where changes to one module require the entire system to be re-deployed.

---

## Going Deeper

The best way to internalize this map is to apply it to real systems you have worked on. Take the cheat sheet and fill it out for the last three systems you have touched — not hypothetically, but based on what you actually know. Where you find "Intentional? No" and "Status: Active," you have identified the places where real architecture work is needed.

**To go deeper on any individual fork:**
- Martin Fowler's blog (martinfowler.com) has canonical treatments of most of these decisions — particularly on microservices, event-driven architecture, and NoSQL patterns.
- Designing Data-Intensive Applications by Martin Kleppmann is the definitive technical treatment of decisions 3, 4, and 8 in particular.
- The original Building Microservices by Sam Newman covers decision 1 and 6 in depth.

**Bridge to Rung 3 — Surfacing the Real Criteria:**

You now have a map of the terrain. The next rung teaches you to decide which fork in front of you actually matters right now, and what the real criteria are for choosing a path through it. Most bad architecture decisions are not made at the wrong fork — they are made with the wrong criteria. The next lesson shows you how to extract the criteria before you compare options, so the comparison has something honest to measure against.
