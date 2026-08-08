# L06 — Crossing the Network — SOA and Microservices

> **The network is not free**: Every service boundary you draw is a distributed-systems problem you just volunteered to solve.

**Tier:** Intermediate  ·  **Lesson handle:** Take one module from your modular monolith and write a one-page extraction proposal: the service boundary, the data it owns, its API contract, and the three new failure modes you just bought by moving it across the network.

---

## Intuition

Picture a restaurant kitchen. A single chef handles everything — prep, sauté, plating, dessert. Orders come in, food goes out. The chef is the monolith. She knows where everything is. Handing a dish from the prep station to the sauté station costs nothing: it's a turn and a pivot.

Now the restaurant gets busy enough to hire specialists. A prep cook handles cold work. A sauté cook handles the fire. A pastry chef handles desserts. Each specialist is faster at their own job than the generalist chef was, and you can hire more sauté cooks on a Friday night without touching the pastry station. This is the microservices vision: independent specialists, each excellent at one thing, each scalable on its own.

But now there is coordination overhead. The prep cook has to call out to the sauté cook: "Salmon for table seven is ready." What if the sauté cook is in the weeds and doesn't hear? What if the pass is backed up? What if the salmon sits in the window and gets cold before it moves? These are network problems dressed in kitchen clothes. The dish has to cross a boundary — a "network call" — and that boundary can fail in ways that a single chef never experienced.

Service-oriented architecture (SOA) and microservices are both answers to the same question: "When my system is too big or too busy for one process, how do I split it into pieces that cooperate?" They answer that question at different granularities and with different tooling philosophies, but they share the same founding insight and the same founding tax.

The insight: **independent deployment is extremely valuable**. The tax: **you now own distributed systems**.

Understanding both, in depth, is what this rung is about.

---

## What's Actually Happening

### The Root Problem: Why We Leave the Monolith

Before understanding SOA and microservices, you have to be honest about what they cost — because the temptation is to reach for them too early, seduced by the architecture diagrams and the job postings.

You left the monolith because one or more of these pressures became real:

**Deployment coupling.** Your team releases on a two-week cycle because merging, testing, and deploying everything together takes that long. One broken feature in the payment module blocks a hotfix in the user profile module. You want the payment team and the profile team to ship independently.

**Scale mismatch.** Your image-processing pipeline needs twenty CPU cores at peak load, but your user-authentication code needs almost nothing. Scaling the whole monolith to serve the image pipeline wastes money on auth resources you didn't need to scale.

**Team autonomy.** You have five teams, each responsible for a different business domain. When all five teams commit to the same codebase, every Friday afternoon is a merge conflict fire drill. Conway's Law says your system architecture will mirror your communication structure — lean into it by giving each team its own deployable unit.

**Technology fit.** Your real-time recommendation engine wants Python and NumPy. Your transaction processing wants Go's concurrency model. Your legacy reporting module is written in C# and will never be rewritten. A monolith forces one language and runtime. Services let each component pick the best tool.

If none of these pressures are real for you yet — if your team is small, your traffic is modest, your release cycle is already smooth — you have no business crossing the network yet. The modular monolith you built in L05 is the right answer. Come back to this rung when the pressure arrives.

### Service-Oriented Architecture: The Enterprise Ancestor

SOA emerged in the early 2000s, primarily in large enterprise contexts — banks, insurers, telecoms — where organizations had dozens of existing systems (mainframes, package software, custom apps) that needed to interoperate. The core idea was sound: define services with published contracts, and let systems communicate through those contracts rather than through proprietary integrations.

SOA introduced vocabulary that still matters:

**Service contract.** A formal description of what a service does, what it accepts, and what it returns. In the early SOA world, this was often a WSDL (Web Services Description Language) document describing SOAP (Simple Object Access Protocol) endpoints. The contract was the source of truth, not the implementation.

**Loose coupling.** Services depend on each other's contracts, not their internals. If I change how my payment service calculates fees internally, any service that calls it through the contract should be unaffected.

**Service registry.** A directory where services advertised themselves and consumers could discover them. Think of it as a phonebook for your system.

The enterprise SOA era produced useful ideas and also produced something that became a cautionary tale: the **Enterprise Service Bus**, or ESB.

### The Enterprise Service Bus: Smart Pipes, Dumb Endpoints

An ESB is a middleware platform that sits between services and handles routing, transformation, orchestration, protocol translation, and error handling. In theory it sounds elegant: centralize the complexity of integration. In practice, the ESB became the god object of infrastructure.

Teams would stuff business logic into the ESB because it was "just routing." The ESB would transform message format A into format B, which means it now knows about the internal data models of both services. It would orchestrate multi-step workflows, which means it now encodes the business rules of a process that spans three teams. The ESB became a single point of failure, a bottleneck, and a place where changes required coordination from a central infrastructure team rather than the domain teams themselves.

This is what practitioners mean by **smart pipes, dumb endpoints** — the SOA anti-pattern. All the intelligence is in the middleware (the pipes), and the services themselves (the endpoints) are just execution engines.

Martin Fowler and James Lewis, in their landmark 2014 article defining microservices, flipped this: **dumb pipes, smart endpoints**. The network should be dumb — just carry bytes from A to B. HTTP, message queues, gRPC: these are postal services, not brains. The intelligence belongs inside the services. Each service owns its logic, its rules, its decisions.

This philosophical shift is the clearest line between classical SOA and microservices.

### Microservices: Fine-Grained, Independently Deployable

A microservice is a small, independently deployable service that:

- Encapsulates a single bounded context (a term borrowed from Domain-Driven Design)
- Owns its own data store and exposes that data only through its API
- Can be deployed, scaled, and restarted without coordination with other services
- Communicates with the outside world through well-defined interfaces (REST, gRPC, message queues)
- Is small enough that a small team can fully understand and own it

The "micro" in microservices is about focus and cohesion, not about lines of code. A microservice might be three hundred lines or thirty thousand. The test is not size — the test is whether it has a single coherent responsibility and whether it can be deployed independently.

### Data Ownership Per Service: The Hardest Rule

The rule that separates real microservices from "distributed monoliths" is **data ownership**. Each service owns its data and never lets other services touch it directly.

In a modular monolith, you might have two modules sharing a database, each accessing the other's tables through an agreed-upon set of queries. That's tolerable in a monolith because the coupling is contained within one process. The moment you split those modules into separate services, shared database access becomes catastrophic coupling. If the `Orders` service and the `Inventory` service both write to the same database, you have not gained independent deployability — you've gained the distributed systems tax without the deployment independence benefit.

Each service gets its own database (or its own schema, at minimum). If the `Orders` service needs to know a product's name, it either calls the `Products` service API to ask, or it maintains a local read-model of product data that it syncs via events. It does not reach into the `Products` database.

This creates a new class of problem: **distributed queries**. In a monolith, joining orders with products is a single SQL query. In a service-oriented world, you need to either make two network calls and join in your application layer, or you need to pre-denormalize data by consuming events from other services. Neither is as simple as a JOIN. Both require decisions about consistency, staleness, and failure handling.

This is not a reason to avoid data ownership per service. It is a reason to understand it clearly before you commit.

### The Granularity Spectrum

Not all services are the same size. There is a spectrum:

**Coarse-grained services (SOA-era)** might encompass an entire business domain. A "Customer Service" might handle registration, authentication, profile management, preferences, and communication history. It has fifty endpoints and a team of fifteen. It is independently deployable, but it is still a fairly large unit.

**Fine-grained microservices** decompose further. Authentication is one service. Profile management is another. Preferences is another. Each has a handful of endpoints and a team of two to four.

**Nano-services** (an anti-pattern) go too far. A service that handles only "validating an email address format" is now so small that the network overhead, the deployment pipeline, the monitoring setup, and the on-call rotation cost more than the isolation gained. The integration tax dwarfs the service's value.

Finding the right granularity is more art than formula, but a few heuristics help:

- **Team ownership.** A service should fit inside a team's cognitive load. If understanding the service requires understanding four other services first, it might be too small. If one service requires three different teams to coordinate every release, it might be too big.
- **Bounded context.** Let domain concepts drive the cut. Where the domain language changes — where "account" means something different to billing than it does to authentication — is often where a service boundary belongs.
- **Change rate.** Parts of the system that change frequently and independently from other parts are good candidates for their own service.
- **Failure isolation value.** If one part failing should not bring down the rest, that part is a candidate for extraction.

### The Operational Tax: What You Owe When You Cross the Network

This is the section that the conference talks often skip over because it is less exciting than the deployment independence story. But you need to hear it plainly: **microservices are hard to operate, and the tax is real**.

When you split your modular monolith into ten services, you have bought:

**Service discovery.** How does Service A find Service B? In a monolith, it is a function call. In a distributed system, you need DNS, a service registry, a load balancer, or some combination. If Service B moves, scales up, or restarts, Service A must still find it.

**Distributed tracing.** When a user request touches eight services before returning a response, and something goes wrong, how do you figure out where? A stack trace from one service tells you nothing about what happened in the others. You need trace IDs that propagate across network calls, and you need tooling (Jaeger, Zipkin, Datadog APM) to visualize the distributed trace.

**Health monitoring times ten.** Each service needs its own health checks, dashboards, alert thresholds, and runbooks. Your on-call rotation now fields incidents that span multiple services. Debugging a latency issue in Service A might require reading logs from Services B, C, D, and E simultaneously.

**Deployment pipeline multiplication.** Each service needs its own CI/CD pipeline: build, test, containerize, deploy, smoke test. Managing ten independent pipelines is a real engineering job.

**Network failure handling.** In a monolith, function calls do not time out, do not return 503, do not drop packets. Across the network, all of these happen. Every service-to-service call must handle timeouts, retries (with backoff and jitter), circuit breakers, and graceful degradation. This code is not glamorous and it is easy to get wrong.

**Distributed transactions.** When an operation must atomically update state in two services, you cannot use a database transaction. You need sagas, two-phase commit, or eventual consistency patterns. These are significantly harder to implement correctly than a BEGIN/COMMIT block.

**Configuration management.** Each service has its own configuration — database connection strings, feature flags, upstream service URLs, secret keys. At ten services you need a configuration management story (environment variables, Kubernetes ConfigMaps, a secrets manager) or you will drown in config drift.

None of these costs are insurmountable. Large companies run systems with hundreds of services successfully. But they do it with dedicated platform engineering teams, mature observability tooling, and years of accumulated operational experience. If you are a five-person startup, you are paying this tax out of engineering time that you cannot afford to spend.

### Signals That Justify Extraction

Given the tax, when does extraction actually make sense? Look for these specific signals:

**Independent scaling requirement.** One part of your system genuinely needs to scale to a different degree than everything else, and the cost of scaling the whole monolith is measurable and significant. "We could save forty percent on our compute bill by scaling the image processor independently" is a real signal. "We might need to scale this someday" is not.

**Independent deployment requirement.** One team is blocked from shipping because another team's changes are always in flight. The deployment coupling is causing actual, measurable delay to business outcomes. Not "it would be nice to deploy independently" — "we lost two sprints last quarter to deployment conflicts."

**Fault isolation requirement.** Your reporting module crashing should not take down your checkout flow. If a single process failure is genuinely causing unacceptable blast radius, extraction for fault isolation is justified.

**Technology requirement.** You genuinely need a different runtime or language for this component, and the operational cost of running two runtimes is lower than the cost of not having that capability.

**Team ownership clarity.** You have two distinct teams with distinct roadmaps, and their shared codebase is causing constant coordination friction. Extraction gives each team a clear domain and a clear API surface.

If you cannot point to specific, current pain in one of these categories, the modular monolith is still the right answer. Do not extract services in anticipation of scale you do not have.

### The Migration Path: Modular Monolith to Microservices

The modular monolith you built in L05 is not a stepping stone you discard — it is the ideal staging point for future extraction. Here is how responsible extraction looks:

**Step 1: Harden the module boundary.** Before extracting a module into a service, ensure its boundary is clean: no other module reaches into its internal data, all interactions go through its public interface, and its tests exercise it through that interface only. If the boundary is messy, clean it up in the monolith first — this is much cheaper than discovering the messiness after you have a service boundary with network calls in the way.

**Step 2: Identify the data it owns.** List every database table, cache key, and file storage path that this module reads and writes. This becomes the service's private data store. Any tables that are shared with other modules must be resolved — either the table stays with one service and the other gets a read-model, or you split the table and accept some denormalization.

**Step 3: Define the API contract.** Write down the endpoints or message schemas this service will expose. Be conservative: expose less than you think you need, because it is easier to add API surface than to remove it once consumers depend on it. Semantic versioning matters here.

**Step 4: Build the service alongside the monolith.** Use the Strangler Fig pattern: stand up the new service, route a subset of traffic to it, and keep the monolith running the same code path. When you are confident in the service, cut the monolith code path and remove it. Never do a big bang cutover.

**Step 5: Implement the failure handling before you go live.** Every call from remaining monolith code (or other services) to your new service needs timeouts, retry logic, and a fallback. Do not ship without these. "We'll add the circuit breaker later" becomes "we had an outage because the new service was slow and the monolith piled up threads waiting for it."

**Step 6: Validate operational readiness.** Can you deploy the service independently without coordination? Do you have logs, metrics, and traces flowing? Do you have a runbook for the most likely failure modes? Can your on-call engineer roll back the service in under five minutes?

---

## The Workflow (copy this)

Use this procedure whenever you are evaluating whether to extract a module into a service.

1. **Name the pain.** Write one sentence describing the specific, current problem that extraction would solve. If you cannot write this sentence with specifics, stop — you are not ready to extract.

2. **Map the module boundary.** List every public method or interface in the module. These become candidate API endpoints. List every database table or external resource the module touches. These become candidate owned data.

3. **Identify shared data.** Cross-reference the module's data against all other modules. Anywhere another module reads or writes the same data is a coupling point. Resolve each one: either it stays with one service and the other reads through the API, or you accept data duplication with event-driven sync.

4. **Draft the API contract.** For each candidate endpoint, write the request shape (fields, types, required vs. optional) and the response shape. If you are using REST, name the resources and HTTP verbs. If you are using gRPC, sketch the protobuf messages. If you are using a message queue, define the event schema. Be specific — this is your compatibility guarantee.

5. **Enumerate the new failure modes.** For every call site that will now cross the network, ask: what happens if this call times out? What if it returns 500? What if the service is down for ten minutes? Write down the answer for each. This list is your failure mode catalog, which feeds directly into the lesson artifact.

6. **Estimate the operational tax.** How many pipelines does this add? How many dashboards? How many runbooks? Does your team have the infrastructure to support another service today, or does infrastructure need to come first?

7. **Make the go/no-go call.** If the pain in step 1 outweighs the tax in step 6, proceed. If not, document your analysis and revisit in six months.

8. **Execute via Strangler Fig.** Never big-bang migrate. Build alongside, route gradually, validate at each step, retire the monolith code path last.

---

## Produce the Artifact

Your lesson handle is a one-page extraction proposal for one module from your modular monolith. Here is how to produce it.

**Choose the module.** Pick something non-trivial — not a utility library, but a real domain module. Good candidates: a notification module, a billing module, a user-authentication module, an image-processing pipeline.

**Write four sections, one each for:**

**1. The Service Boundary**
Name the service (use the domain language, not technical names — "NotificationService" not "EmailSender"). Describe in one paragraph what responsibility it owns and what it explicitly does not own. State which team would own it.

Example: *The Notification Service owns the responsibility of delivering messages to users via email, SMS, and push. It does not decide when to notify — that is the responsibility of the calling domain (Orders, Auth, etc.). It does not own user contact preferences — those belong to the User Profile Service.*

**2. The Data It Owns**
List every data entity this service would own exclusively. If you are migrating from a shared database, identify which tables move into this service's schema and which do not. Name any data that other services currently share with this module and explain how you will resolve the sharing (API call, read-model via events, or explicit denormalization).

Example: *Owns: `notifications` table (id, user_id, channel, body, sent_at, status). Does NOT own: `users.email`, `users.phone` — the service will call UserProfileService.getContactInfo(userId) at send time. Notification templates are owned by this service as a markdown store, not a database table.*

**3. The API Contract**
Describe the external interface. Two or three key endpoints or events is enough for a one-page proposal. Include the method, resource path (for REST) or message name (for queues), the request fields, and the success response. Note any versioning strategy.

Example:
```
POST /v1/notifications
Body: { userId: string, channel: "email"|"sms"|"push", templateId: string, variables: object }
Response 202: { notificationId: string }

GET /v1/notifications/{notificationId}
Response 200: { notificationId, status: "queued"|"sent"|"failed", sentAt?: datetime }
```

**4. The Three New Failure Modes**
This is the most important section. Every network call you added to the system is a new failure domain. Identify the three most consequential failure modes introduced by this extraction.

For each failure mode, state: what fails, what the user-visible impact is, and what your mitigation is.

Example:
- *Failure mode 1: NotificationService is down when Orders calls it to confirm a purchase email. Impact: order confirmation email is silently dropped. Mitigation: Orders publishes an event to a durable queue; NotificationService consumes from the queue when healthy. No synchronous call.*
- *Failure mode 2: NotificationService's call to UserProfileService.getContactInfo times out. Impact: notification fails with no contact details. Mitigation: circuit breaker with 2-second timeout; on failure, log and move notification to a retry queue with exponential backoff.*
- *Failure mode 3: Notification delivery vendor (SendGrid, Twilio) returns 429 rate-limited. Impact: notification dropped or delayed. Mitigation: vendor responses are wrapped in a retry layer with vendor-specific backoff; delivery status is tracked in the `notifications` table so failures are retryable.*

When you can write these four sections with specificity — not "we'll figure out the failure modes later" but actual named failure modes with actual mitigations — you understand what you are buying. That is the point of the exercise.

---

## Pitfalls

**1. Extracting before the module boundary is clean.**
You start with a module that other parts of the monolith call in seventeen places, some of them reading its internal tables directly. You wrap it in a service container and now you have seventeen cross-service data dependencies. The service is a distributed monolith in disguise, not a real service boundary.

*Fix:* Before extracting, spend a sprint hardening the boundary in the monolith. All access must go through the module's public interface. All internal data must be unreachable from outside. Extract only after the boundary is already clean.

**2. Sharing the database.**
Two services, one Postgres instance, tables interleaved. This is the most common "microservices" anti-pattern. It preserves deployment independence on paper while eliminating it in practice — if both services write to the same schema, a migration required by one service blocks the other.

*Fix:* Each service gets its own schema (or, at scale, its own database instance). Enforce this at the infrastructure level, not just by convention.

**3. Synchronous chains.**
Service A calls Service B synchronously, which calls Service C synchronously, which calls Service D. The response time of A is now the sum of B, C, and D. The failure rate of A is now 1 - (1 - failure_rate_B) * (1 - failure_rate_C) * (1 - failure_rate_D). With three dependencies each at 99.9% availability, A is at best 99.7% available.

*Fix:* Use asynchronous communication (message queues, events) wherever strict real-time consistency is not required. Reserve synchronous calls for truly synchronous semantics — queries where the answer must be current.

```mermaid
sequenceDiagram
    participant A as Service A
    participant B as Service B
    participant C as Service C
    participant D as Service D

    A->>B: request
    B->>C: request
    C->>D: request
    D--xC: timeout
    C--xB: failure
    B--xA: failure
    Note over A: A is now unavailable too,<br/>even though its own code never failed
```

*A synchronous chain multiplies availability: three 99.9% dependencies leave A at roughly 99.7%.*

**4. No timeouts, no circuit breakers.**
Service A calls Service B with no timeout configured. Service B gets slow (a slow query, a GC pause, a network hiccup). Service A threads pile up waiting. Service A's connection pool exhausts. Service A starts returning 503 to all its callers. A slowdown in B has become a failure in A.

*Fix:* Every outbound network call has a configured timeout (measured in milliseconds, not seconds for synchronous paths). Circuit breakers prevent cascading: after N failures, the breaker opens and calls fail-fast for a configured interval, allowing the downstream to recover.

```typescript
class CircuitBreaker {
  private failures = 0;
  private state: "closed" | "open" = "closed";

  async call<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === "open") throw new Error("circuit open, failing fast");
    try {
      const result = await fn();
      this.failures = 0;
      return result;
    } catch (err) {
      if (++this.failures >= 5) this.state = "open";
      throw err;
    }
  }
}
```

**5. Services too small (nano-services).**
You extract a service for every database table, every function, every tiny capability. Deploying a change requires coordinating twenty services. Debugging a request requires reading logs from fourteen of them. The operational tax has swallowed the team alive.

*Fix:* Let business domains drive granularity. If two things always change together, always deploy together, and always fail together, they belong in the same service. Cohesion beats granularity.

**6. Distributed monolith via chatty synchronous APIs.**
Your "microservices" make dozens of synchronous calls to each other during every user request. The services are independently deployable but cognitively and operationally coupled. A change to Service B's API ripples through eight consumers simultaneously.

*Fix:* Minimize inter-service calls. Prefer events for cross-domain state changes. Consider whether two services that are constantly calling each other actually belong in the same service.

**7. Skipping the Strangler Fig.**
You decide the modular monolith needs to become ten services. You spend three months building all ten services in parallel. You cut over in a weekend. Three of them have subtle bugs. Two have data migration issues. One is missing in the failure handling. You spend the next month firefighting.

*Fix:* Extract one service at a time. Route traffic gradually. Validate thoroughly. The Strangler Fig pattern is not optional caution — it is the responsible path.

---

## Terms Used

- **SOA (Service-Oriented Architecture):** An architectural style where software components expose functionality through defined service contracts and communicate through those contracts, promoting reuse and interoperability across an organization.

- **Service contract:** A formal description of a service's capabilities, inputs, and outputs. The contract is the stable interface that consumers depend on, independent of the service's internal implementation.

- **ESB (Enterprise Service Bus):** A middleware platform that mediates communication between services, handling routing, transformation, protocol translation, and orchestration. Associated with the SOA era; criticized for accumulating business logic and becoming a bottleneck.

- **Smart pipes, dumb endpoints:** The SOA anti-pattern where intelligence (routing logic, transformation logic, orchestration logic) lives in the middleware rather than in the services themselves.

- **Dumb pipes, smart endpoints:** The microservices philosophy that the network should just carry bytes, and all business logic should live inside the services (the endpoints).

- **Microservice:** A small, independently deployable service that encapsulates a single bounded context, owns its own data, and communicates through well-defined interfaces.

- **Bounded context:** A term from Domain-Driven Design. A boundary within which a particular domain model is consistent and authoritative. Where a concept like "account" means something different in two parts of the system, you likely have two different bounded contexts.

- **Data ownership:** The principle that each service exclusively controls its own data store and exposes data only through its API. No other service reads or writes the service's data directly.

- **Distributed monolith:** The worst of both worlds — a system deployed as multiple services but so tightly coupled (through shared databases, synchronous chains, or shared internal knowledge) that it cannot be operated or evolved independently.

- **Strangler Fig pattern:** A migration technique where a new service is built alongside the existing system, traffic is gradually routed to the new service, and the old code path is retired only after the new one is validated. Named after the fig tree that grows around an existing tree, eventually replacing it.

- **Circuit breaker:** A failure handling pattern that tracks the failure rate of calls to a dependency; when failures exceed a threshold the breaker "opens," causing subsequent calls to fail fast without hitting the dependency, allowing it time to recover.

- **Operational tax:** The collective overhead introduced by distributing a system — service discovery, distributed tracing, per-service CI/CD pipelines, health monitoring, distributed transaction handling, and configuration management.

- **Saga pattern:** A pattern for managing distributed transactions without two-phase commit; a saga is a sequence of local transactions where each step publishes an event or message to trigger the next, and compensating transactions are used to undo completed steps if a later step fails.

- **Read-model:** A local copy of data from another service's domain, maintained by consuming events from that service. Allows a service to query data without synchronously calling another service, at the cost of eventual consistency.

- **Granularity spectrum:** The range of possible service sizes from coarse-grained (encompassing whole business domains) to fine-grained (single cohesive capabilities) to nano-services (too-small services where the operational overhead exceeds the isolation benefit).

---

## Going Deeper

**Before the next rung, practice these:**

1. Take your modular monolith from L05 and do the extraction proposal exercise for two different modules. Compare the proposals — one will likely be a better candidate than the other. Understand why.

2. Implement a simple circuit breaker by hand. It is a state machine with three states: Closed (calls pass through), Open (calls fail fast), and Half-Open (one trial call passes through to test recovery). Writing it from scratch teaches you what libraries like Resilience4j, Polly, or Hystrix are actually doing.

3. Read Martin Fowler's "Microservices" article (2014) and his "Microservice Trade-offs" follow-up. Fowler is careful about when to recommend microservices, and his caution is instructive. Then read his "Strangler Fig Application" pattern.

4. Study one real postmortem from a company that migrated to microservices. Segment's "Goodbye Microservices" article (returning to a monolith) is essential reading — not because microservices are wrong, but because it shows what happens when the operational tax is underestimated.

5. If you have access to a Kubernetes cluster, deploy two services and implement proper health checks, structured logging with a shared trace ID, and a simple circuit breaker. Do not skip this — reading about operational concerns is not the same as feeling them.

**Bridging to L07 — Event-Driven Architecture:**

The biggest unsolved problem in what you just built is communication. Synchronous HTTP calls between services work, but they couple availability — if the downstream is slow or down, the upstream suffers immediately. The failure modes you catalogued in your extraction proposal are mostly failures of synchronous coupling.

The natural evolution is to reduce synchronous coupling wherever possible by making services communicate through events rather than direct calls. Instead of "call NotificationService when an order is placed," you emit an `order.placed` event, and NotificationService consumes it asynchronously. Services become producers and consumers of events, decoupled in time and in availability.

This is Event-Driven Architecture: a system where services react to things that have already happened rather than calling each other to make things happen. It solves many of the synchronous coupling problems but introduces a new class of complexity around ordering, idempotency, and eventual consistency. That is precisely where L07 begins.
