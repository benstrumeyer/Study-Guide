# L05 — Synchronous vs Asynchronous Communication

> **The checkout that failed because loyalty points were down**: a non-critical dependency taking down a critical path is the clearest possible argument for choosing your communication style deliberately.

**Tier:** Intermediate  ·  **Lesson handle:** For three interactions: a sync-vs-async decision with justification (temporal coupling, consistency, failure tolerance), a command-vs-event label each, and REST-vs-gRPC chosen for the synchronous ones.

---

## Intuition

Imagine you need to get two things done at work: you need a colleague's approval to proceed with an order, and you want to let the marketing team know the order shipped.

For the approval, you walk over to your colleague's desk and wait. You cannot move forward without their answer. If they are at lunch, you sit there doing nothing. If they are in a three-hour meeting, your whole afternoon is blocked. This is a **phone call** — both parties must be present and available at the same moment. The caller's availability is bounded by the callee's availability. This is synchronous communication.

For the shipping notification, you post a note on the shared notice board: "Order #4821 shipped at 2:04 PM." You drop the note and walk away. You have no idea who reads it, or when, or whether the marketing team acts on it today or tomorrow. You do not wait. If the marketing team is at lunch, the note sits there and they read it later. You are free. This is **leaving a voicemail, posting a notice board** — drop the message and move on. This is asynchronous communication.

Now transplant this into software. Your checkout service needs the payment service to authorize the charge before it can continue. That is a phone call: synchronous, wait for answer, block if unavailable. The checkout service wants to notify the loyalty-points service that a purchase happened so it can credit points later. That is a notice board: asynchronous, drop a message, move on.

The disaster that opens this lesson happened because someone wired the loyalty-points notification as a phone call. The checkout service called the loyalty-points service synchronously and waited. When the loyalty-points service went down for a routine database migration at 11 PM, checkout went down with it. Revenue stopped. A non-critical "nice to have" feature took out the core revenue path, not because of a bug, but because of a communication style choice.

This lesson is about making that choice deliberately, interaction by interaction, before you write a line of code.

---

## What's actually happening

### Synchronous request/response and the problem of temporal coupling

When Service A calls Service B synchronously, something subtle but consequential happens: A's availability is now bounded by B's availability. This is called **temporal coupling** — two services that should be independently deployable and independently operable are now joined at the hip in time.

The chain of implications is worth following all the way down.

First, **latency multiplies**. If A calls B which calls C which calls D, the total response time is at minimum the sum of all four hops plus processing time at each node. In practice it is worse, because network calls have variance (sometimes they are fast, sometimes slow), and you are adding that variance across every link. A checkout flow that chains through payment, inventory, fraud-check, and loyalty-points synchronously has a response-time distribution that is the convolution of four independent latency distributions — the tail gets very long very fast.

Second, **failure probability multiplies**. If each service is 99.9% available (three nines, a respectably high target), a synchronous chain of five services has a combined availability of roughly 99.5% — because any one of them being unavailable makes the whole chain fail. The more services you chain synchronously, the harder it becomes to hit an overall availability target.

Third, **deployment becomes choreographed**. If B has a breaking change, A must be updated at the same time or it will fail at runtime. The promise of independent deployability starts to erode. You find yourself saying "we need to deploy B and A together" — which is the distributed monolith smell from rung 4.

Fourth, **slow is worse than down**. A service that is completely down fails fast: the connection is refused, the caller gets an error quickly, and it can handle it. A service that is up but responding slowly is far more dangerous in a synchronous chain, because callers are blocked waiting, threads accumulate, connection pools fill, and upstream services start backing up. This is the beginning of a cascading failure — covered at rung 7 — but the root cause is often a synchronous chain where nobody designed for slowness.

None of this means synchronous communication is wrong. It means it carries a cost that you should choose to pay only when the interaction genuinely needs it.

**When synchronous is the right choice:**
- The caller cannot proceed without the answer. Payment authorization is the textbook case: you cannot tell the user "your order is placed" before you know whether the charge succeeded.
- The interaction requires strong consistency. Creating a bank account requires that the account either exists or does not — you cannot eventually-consistently create it.
- The latency of async delivery would create a worse user experience than blocking. Fetching a user's profile to render a page is inherently synchronous: the page cannot render without the data.
- The callee is extremely reliable and fast, making the temporal coupling cost low in practice.

### Asynchronous messaging: decoupling availability at the cost of consistency

Asynchronous messaging puts a durable intermediary between the sender and the receiver. The sender writes a message to a queue or event stream and returns immediately. The receiver picks up the message whenever it is ready. Neither party needs to be alive at the same moment.

The benefits are substantial. The sending service is no longer coupled to the receiving service's availability. If the receiving service is down, the message sits in the queue and is delivered when the service comes back up. The sender's availability is now decoupled from the receiver's. You can deploy, restart, or slow down the receiving service without impacting the sender.

Asynchronous messaging also **absorbs spikes**. If you get a burst of ten thousand orders in five minutes, and the downstream inventory service can only process two hundred per minute, the queue absorbs the burst — messages pile up, the inventory service works through them at its own pace, and nothing falls over. Without the queue, the inventory service either needs to be provisioned for peak load (expensive) or it falls over under the spike (bad).

But asynchronous messaging does not come free. The costs are real and worth enumerating.

**Eventual consistency.** When A sends a message to B and returns without waiting for B to process it, A's data and B's data are temporarily inconsistent. The checkout service marks the order as placed; the inventory service has not yet decremented the stock count; the loyalty service has not yet credited the points. For a window of time — milliseconds to seconds usually, longer if the receiving service is backed up — the system as a whole is in a state that does not reflect a single coherent truth. This is generally fine for non-critical paths, but it means you cannot read data from two services and expect them to agree at any given instant.

**Harder debugging.** In a synchronous system, a request has a natural call stack. You can follow it. In an async system, a user action in the UI causes a message to be published, which causes three downstream services to each do work, which may cause each of them to publish their own messages, which fan out further. Following a failure requires distributed tracing (rung 9) — you cannot just read a stack trace.

**Ordering and duplicate concerns.** Most message queues and event streams give you at-least-once delivery: they guarantee the message will arrive, but do not guarantee it will arrive exactly once. If the consumer fails after processing a message but before acknowledging it, the broker will redeliver. Your consumer must be designed to handle receiving the same message twice without doing double work — this is called **idempotency**, and it is non-trivial to design. Separately, many queues give you no ordering guarantee across partitions, which means messages from the same producer may arrive out of order at the consumer.

**Operational overhead.** You now have a message broker in your infrastructure. It needs to be operated, monitored, scaled, and backed up. Dead-letter queues need to be monitored for messages that could not be processed. Consumer lag needs to be tracked. This is real work.

### Commands vs events: two very different things

This is one of the most important distinctions in asynchronous systems, and it is routinely collapsed together in ways that cause real problems.

A **command** is a directed instruction: "do this." It has a specific intended recipient. It is imperative. `ChargePayment`, `SendConfirmationEmail`, `DecrementInventory`. A command has exactly one handler — the service responsible for that action. If you publish a command and two services pick it up and both try to charge the payment, you have a problem. Commands model intent: the sender wants something done.

An **event** is a statement of fact: "this happened." It has no specific intended recipient. It is declarative. `PaymentCharged`, `OrderPlaced`, `UserRegistered`. An event has zero-to-many reactors — any service that cares about the fact can subscribe to it. If the loyalty service subscribes to `PaymentCharged` and the fraud-analytics service also subscribes to `PaymentCharged`, neither of them knows about the other. The payment service that published the event does not know who, if anyone, is listening. Events model history: the sender is recording what occurred.

This distinction has real architectural consequences.

Commands create coupling in the direction of the command. When the checkout service sends a `SendConfirmationEmail` command to the notification service, the checkout service has to know that the notification service exists. It has to know the command format. If the notification service is replaced or renamed, the checkout service must be updated. The checkout service now has a runtime dependency on the notification service even though the communication is async.

A command and an event carrying the same fact look different on the wire, and the difference is the point:

```json
// Command — directed, one intended handler, imperative
{ "command": "ChargePayment", "orderId": "ord_501", "amountCents": 4250 }

// Event — broadcast fact, zero-to-many reactors
{ "event": "PaymentCharged", "orderId": "ord_501", "amountCents": 4250, "occurredAt": "2026-08-07T14:32:04Z" }
```

Events invert this. When the checkout service publishes an `OrderPlaced` event, it knows nothing about who will react. The notification service subscribes and sends the email. The analytics service subscribes and records the event. The inventory service subscribes and starts fulfillment. If the loyalty service is added six months later, it subscribes to `OrderPlaced` and starts crediting points — without changing a single line in the checkout service. The checkout service is the most important service in this flow and it is the least coupled of all of them.

This is the pub/sub decoupling that makes event-driven architectures powerful. The publishing service is the source of truth for what happened. Consuming services are free to react in any way they choose, completely independently.

**The critical pitfall:** if you use an event topic but you assume exactly one consumer, you have blurred the line between a command and an event in a dangerous way. You are using the infrastructure of events but the semantics of commands. If you say "when `OrderPlaced` is published, the notification service will send the email" you have implicitly made the notification service a required subscriber. If it crashes and falls behind, nobody sends emails. If you add a second subscriber accidentally, emails might be sent twice. Design with the semantics first: is this a directed instruction or a broadcast fact?

**Mapping to infrastructure:**
- Commands map to **synchronous calls** (the caller knows exactly who should handle it and needs the result) or to **point-to-point queues** (directed, one-to-one, the message goes to exactly one consumer).
- Events map to **pub/sub** (one publisher, multiple independent subscribers, each getting their own copy of the message).

### REST vs gRPC on the merits

When you have decided that an interaction should be synchronous, you still need to choose the protocol. The two dominant choices for service-to-service calls are REST over HTTP and gRPC.

**REST over HTTP** is the default for most teams and carries significant advantages. It is universally supported. Every HTTP client, every load balancer, every proxy, every debugging tool understands it. You can curl a REST endpoint from your terminal. You can read a REST response in a browser. REST responses can be cached by intermediaries — a GET that returns a product catalog can be cached by your API gateway and your CDN, reducing load on the service. REST is discoverable: a well-designed REST API tells you what resources exist and what you can do with them. For any interaction that crosses a trust boundary (exposing to external clients or other teams) or where human debuggability matters, REST's strengths are real and practical.

REST's weaknesses emerge at scale. There is no built-in schema enforcement — JSON has no IDL, so callers and callees can drift out of sync silently, and you discover the mismatch at runtime. HTTP/1.1 is text-based, which means larger payloads than binary formats. Request/response is the natural model; streaming is bolted on.

**gRPC** is built on HTTP/2 and uses Protocol Buffers (protobuf) as its IDL and serialization format. The schema is defined in a `.proto` file, and both client and server code is generated from it — the client and server are guaranteed to agree on the contract at compile time. Binary serialization is faster and more compact than JSON. HTTP/2 multiplexes multiple requests over a single connection, reducing connection overhead. gRPC natively supports four communication modes: unary (request/response), server streaming, client streaming, and bidirectional streaming. For internal services communicating at high volume — a data pipeline, a real-time analytics feed, a service calling another service hundreds of times per second — gRPC's efficiency advantages are meaningful.

gRPC's weaknesses are also real. It is significantly less human-debuggable: binary protocol buffers are not readable without tooling. HTTP/2 is not supported by all load balancers and proxies out of the box; you may need to configure infrastructure. The `.proto` schema is a harder coupling point — schema evolution requires care (additive changes are safe; removing or renaming fields breaks consumers). Browser support is limited without gRPC-Web. For teams without strong schema discipline, the proto file can become a coordination bottleneck.

**A practical heuristic:** use REST by default. Reach for gRPC when you have tight typed internal contracts that you want to enforce at compile time, when you need streaming, or when per-call efficiency genuinely matters at your scale. Do not choose gRPC because it sounds more sophisticated; choose it when a specific constraint it solves is actually present in your system.

### The spectrum: from pure sync to fully event-driven

Communication style is not binary. There is a spectrum between pure synchronous and fully asynchronous, and many real-world interactions fall somewhere in the middle.

**Pure synchronous**: the caller blocks until the callee responds. Used for interactions where the caller needs the answer to proceed. Payment authorization. Fetching user profile for page render.

**Sync with async fire-and-forget**: the caller makes a synchronous call for the critical part and fires an async message for the non-critical parts. Checkout synchronously calls payment, and after payment succeeds, asynchronously publishes `OrderPlaced` for everything downstream. The caller does not wait for downstream reactions.

```mermaid
sequenceDiagram
    participant UI as Client
    participant Checkout as CheckoutService
    participant Payment as PaymentService
    participant Bus as EventBus
    participant Loyalty as LoyaltyService
    UI->>Checkout: Place order
    Checkout->>Payment: Authorize charge
    Payment-->>Checkout: Charge approved
    Checkout-->>UI: Order placed
    Checkout->>Bus: Publish OrderPlaced
    Bus->>Loyalty: OrderPlaced
    Note over Loyalty: Credits points later, checkout does not wait
```
*The critical leg is synchronous and blocking; the loyalty side effect is fired and forgotten — this is the fix for the opening scenario's outage.*

**Async with synchronous read-back**: the caller publishes a message and then polls or listens for a response. Used when the work is genuinely async (takes seconds or minutes) but the caller eventually needs the result. Background job processing, document export, video transcoding.

**Fully event-driven**: the entire system is modeled as event flows. Services react to events and publish new events. There is no explicit orchestration — the system's behavior emerges from the subscriptions. This is powerful for decoupling but can make it extremely difficult to understand what will happen when an event is published.

Most production systems at intermediate scale are neither pure sync nor fully event-driven. They are a thoughtful mix, interaction by interaction. The discipline is making the choice explicitly rather than defaulting to one style for everything.

### The chained-sync anti-pattern

A concrete code smell to watch for: you are implementing an operation that calls Service B, which calls Service C, which calls Service D, and none of those downstream calls are strictly needed to return a response to the user.

This is the chained-sync anti-pattern. It is extremely common because synchronous calls are easy to write: they look like function calls. Developers add them without thinking about the temporal coupling they are creating.

The fix is usually one of two things. First, **async fan-out**: make the critical synchronous call to get the answer you need, and then publish a single event. Let the downstream services react asynchronously on their own time. The response to the user does not wait for any of them.

Second, **boundary redraw**: sometimes the chained calls signal that you have drawn service boundaries in the wrong place. If Service A must always call B and B must always call C in a synchronous chain to accomplish a unit of work, those three services might be expressing a single business capability that should be one service. The chain exists because you cut along technical lines instead of business capability lines (the lesson from rung 3). Merging them removes the chain and the operational tax.

---

## The workflow (copy this)

For each interaction you are designing, work through these questions in order. The answers determine the communication style.

**Step 1: Does the caller need the answer to proceed?**

Ask yourself: if the callee is unavailable for the next five seconds, should the caller wait or should it do something else? If the caller literally cannot continue — cannot tell the user what to do next, cannot make the next decision — without the callee's response, then the interaction is synchronous by nature. If the caller can continue, enqueue the work, or just record the fact and move on, then async is likely appropriate.

**Step 2: Can this interaction tolerate eventual consistency?**

If the caller needs the callee's data to be immediately consistent — same transaction, same point-in-time view — then async messaging cannot be used without additional complexity. If a brief window of inconsistency is acceptable (the points will be credited within seconds, the email will be sent within a minute), async is safe.

**Step 3: Is this a command or an event?**

Command: the caller wants a specific service to do a specific thing, and the result of that action matters. Points to sync call or point-to-point queue.

Event: the caller is broadcasting that something happened, and zero-to-many other services may care. Points to pub/sub.

**Step 4: If synchronous, REST or gRPC?**

- Is this crossing a trust boundary or used by external clients? REST.
- Is this a tight internal contract at high volume where schema enforcement at compile time matters? Consider gRPC.
- Is streaming required? gRPC.
- Default? REST.

**Step 5: Document the choice and the reasoning.**

Write down which style you chose and why: which question in steps 1-4 drove the decision. This is not bureaucracy — it is the record that lets your future self or a new teammate understand why the system is built the way it is, and change it when the constraints change.

---

## Produce the artifact

For each interaction, fill out this template. Your lesson handle is completing it for three interactions.

```
## Interaction Decision Record

### Interaction: [Name]
**Caller:** [Service]
**Callee:** [Service or Topic]
**Description:** [What is happening]

**Q1 — Does the caller need the answer to proceed?**
[ ] Yes → synchronous candidate
[ ] No  → async candidate

**Q2 — Can this tolerate eventual consistency?**
[ ] No  → synchronous (or sync-only with special handling)
[ ] Yes → async safe

**Q3 — Command or event?**
[ ] Command: directed to a specific handler, caller wants action done
[ ] Event: broadcast fact, zero-to-many reactors

**Decision:** SYNC / ASYNC
**If sync — REST or gRPC?**
[ ] REST  (reason: ________________________________)
[ ] gRPC  (reason: ________________________________)
**Justification (temporal coupling, consistency, failure tolerance):**
[2-4 sentences explaining the choice in terms of consequences]

---

### Example: Checkout → Payment Authorization

**Q1:** Yes — cannot tell the user "order placed" until charge succeeds.
**Q2:** No — must know immediately whether charge succeeded.
**Q3:** Command — directed to the payment service to perform a charge.

**Decision:** SYNC
**REST or gRPC:** REST — the checkout service is a standard internal HTTP service;
human-debuggability and infrastructure simplicity outweigh any efficiency gain.

**Justification:** The caller literally cannot proceed without knowing whether the charge
was authorized. Temporal coupling here is unavoidable and acceptable because payment
authorization is fast and highly available. Eventual consistency would mean telling the
user "your order is placed" before knowing if they were charged — unacceptable for a
financial transaction.

---

### Example: Checkout → Loyalty Points Credit

**Q1:** No — the user can be told "order placed" regardless of when points are credited.
**Q2:** Yes — a few seconds of lag before points appear is perfectly acceptable.
**Q3:** Event — the checkout service records `OrderPlaced`; the loyalty service reacts.
Checkout does not need to know the loyalty service exists.

**Decision:** ASYNC (pub/sub event)
**REST or gRPC:** N/A — async messaging, no direct HTTP call.

**Justification:** The loyalty-points credit is non-critical to the checkout outcome.
Making it synchronous creates temporal coupling that takes down checkout if loyalty is
slow or unavailable — exactly the failure mode in this lesson's opening scenario.
Publishing an `OrderPlaced` event keeps the checkout service's availability independent
of every downstream reactor.

---

### Example: Checkout → Inventory Decrement

**Q1:** Borderline — the user experience is better if we show accurate stock, but we
can optimistically decrement and reconcile. Decision: No, tolerate brief inconsistency.
**Q2:** Yes — eventual consistency is acceptable; overselling is handled by downstream
reconciliation if it occurs.
**Q3:** Command — directed to the inventory service to decrement a specific SKU.

**Decision:** ASYNC (point-to-point queue)
**REST or gRPC:** N/A — async messaging.

**Justification:** Inventory decrement does not need to block the checkout response.
A point-to-point queue ensures exactly one consumer handles the decrement (not pub/sub,
because we do not want multiple consumers each attempting to decrement). The queue
absorbs burst traffic during sales events, protecting the inventory service from spikes.
```

---

## Pitfalls

**Pitfall 1: The async-everywhere cargo cult**

The tell: the team has heard that async event-driven architecture is the modern way to build microservices, and every service-to-service call is implemented as an async message, including things like "fetch the user's profile to render this page."

Fix: async is not inherently better than sync. Async introduces eventual consistency, harder debugging, and operational overhead. Use it where temporal decoupling and availability independence are genuinely valuable — non-critical side effects, spike absorption, broadcast notifications. Use sync where the caller needs the answer. Match the tool to the constraint, not to the zeitgeist.

**Pitfall 2: Using events as commands (the single-consumer event trap)**

The tell: an event is published to a topic, but the system only works correctly if exactly one specific service consumes it. The publishing service was designed with a specific consumer in mind, and operational runbooks describe "the consumer" as a single thing.

Fix: if you have a specific intended handler, use a command — either a synchronous call or a point-to-point queue with explicit routing. Events are for broadcast facts with zero-to-many reactors. Conflating the two means your system secretly depends on exactly-once consumption semantics that your pub/sub infrastructure does not guarantee. If a second consumer accidentally subscribes, or if the intended consumer is slow and your at-least-once delivery causes a replay, the results are unpredictable.

**Pitfall 3: Synchronous chains for non-urgent work**

The tell: tracing a request shows a synchronous chain of four or five service calls, and at least two or three of them are doing work that the user does not need completed to see the response — sending analytics events, crediting loyalty points, triggering audit logs.

Fix: identify which calls are on the critical path (needed for the response) and which are side effects. Convert side effects to async: publish an event after the critical synchronous work is done, and let side-effect services react. This reduces end-to-end latency, eliminates temporal coupling for non-critical dependencies, and makes the system more resilient.

**Pitfall 4: Choosing REST vs gRPC by fashion rather than by constraint**

The tell: the team chose gRPC for all internal service calls because "it is faster and more modern," even for services that call each other a handful of times per second, have simple request/response contracts, and are debugged by curling them from the terminal.

Fix: choose based on constraints, not aesthetics. gRPC's advantages — binary efficiency, compile-time schema enforcement, streaming — matter at scale and in specific scenarios. Its disadvantages — binary debuggability, infrastructure configuration, proto schema evolution complexity — are real costs. REST's advantages — universality, tooling, caching, human-readability — are underrated by engineers who have not yet had to debug a production incident at 2 AM.

**Pitfall 5: Ignoring delivery and ordering guarantees until production**

The tell: the system is designed as if every message will be delivered exactly once and in order. Consumers do not handle duplicate messages. Event handlers are not idempotent. Nobody has documented which queue or stream offers which delivery guarantee.

Fix: understand the delivery semantics of your message broker before you write consumer code. Most brokers offer at-least-once delivery. Design every consumer to be idempotent from day one — processing the same message twice should produce the same result as processing it once. If ordering matters, understand how your broker partitions and sequences messages and design your data model to handle out-of-order delivery (e.g., with timestamps or version numbers, not assumptions about sequence).

**Pitfall 6: No record of why the communication style was chosen**

The tell: a new engineer asks "why is this call async?" and nobody knows. The code just does it that way. When a new requirement comes in, nobody can tell whether the communication style is still appropriate.

Fix: document the decision, even briefly. A comment in the code, an ADR (architecture decision record), the interaction decision records this lesson's artifact produces. The reasoning matters more than the decision: if the constraint that drove the choice changes, the documentation tells you the decision should be revisited.

---

## Terms used

- **Temporal coupling** — Two services are temporally coupled when the availability of one is bounded by the availability of the other. In a synchronous call, if B is down, A cannot complete its operation. Async messaging breaks temporal coupling.

- **Synchronous communication** — A communication pattern where the caller sends a request and blocks, waiting for a response before continuing. Both parties must be available at the same time.

- **Asynchronous communication** — A communication pattern where the caller sends a message and returns immediately, without waiting for the callee to process it. The parties do not need to be available at the same time.

- **Request/response** — The synchronous pattern: one party sends a request, the other sends a response. The requester waits for the response.

- **Message queue** — A durable intermediary that holds messages published by a sender until a consumer picks them up. Queues typically route each message to one consumer (point-to-point).

- **Event stream** — A durable, ordered log of events. Consumers read events at their own pace, and multiple independent consumers can each read the full stream. Kafka is the canonical example.

- **Publish/subscribe (pub/sub)** — A messaging pattern where a publisher emits events to a topic, and zero-to-many independent subscribers each receive a copy. Publishers and subscribers do not know about each other.

- **Command** — A directed message instructing a specific service to perform an action. Has exactly one intended handler. Models intent: "do this." Examples: `ChargePayment`, `SendEmail`.

- **Event** — A broadcast statement of fact: "this happened." Has zero-to-many reactors. Models history. Examples: `PaymentCharged`, `OrderPlaced`. The publisher does not know who, if anyone, is listening.

- **REST (Representational State Transfer)** — An architectural style for HTTP APIs based on resources, standard HTTP verbs, and stateless interactions. Human-readable, universally supported, cacheable.

- **gRPC** — A high-performance RPC framework using Protocol Buffers as its schema/serialization format and HTTP/2 as its transport. Offers compile-time schema enforcement, binary efficiency, and native streaming.

- **Eventual consistency** — A consistency model where, after a period of time without new updates, all replicas of a piece of data will converge to the same value. Data may be transiently inconsistent between services immediately after an async operation.

- **Idempotency** — The property of an operation where applying it multiple times produces the same result as applying it once. Critical for consumers of at-least-once delivery systems.

- **At-least-once delivery** — A delivery guarantee where the message broker ensures the message will be delivered, but may deliver it more than once (e.g., if the consumer crashes after processing but before acknowledging). The most common guarantee in real-world brokers.

- **Cascading failure** — A failure mode where one slow or failing service causes upstream services to back up, consuming their threads and connection pools, propagating the failure outward. Often triggered by synchronous chains.

- **Distributed monolith** — A system deployed as multiple services but coupled so tightly (shared database, synchronous chains, coordinated deploys) that the operational independence of microservices is lost while all the operational complexity is retained.

- **Point-to-point queue** — A queue where each message is delivered to exactly one consumer. Contrast with pub/sub, where each message is delivered to all subscribers.

- **Dead-letter queue (DLQ)** — A queue where messages that could not be successfully processed (after retries) are deposited for manual inspection and remediation.

---

## Going deeper

**Read:**
- The original paper on the eight fallacies of distributed computing (Arnon Rotem-Gal-Oz's write-up is the most accessible) — rung 2 in this guide grounds these, and synchronous chains violate fallacies 1 and 2 most directly.
- "Enterprise Integration Patterns" (Hohpe & Woolf) — the canonical reference for messaging patterns. The command/event distinction, point-to-point vs pub/sub, and idempotent receivers all have deep treatment here.
- Martin Fowler's bliki posts on event-driven architecture, particularly "What do you mean by 'Event-Driven'"? — a precise taxonomy of event notification, event-carried state transfer, event sourcing, and CQRS that prevents the terminology collapse that causes the single-consumer event trap.

**Practice:**
- Take a feature you have built or are familiar with. List every service-to-service call. For each, work through the four-step decision workflow and classify it as sync or async, command or event. How many are sync calls for work that could tolerate async? How many could become event publications that the sending service does not need to know about?
- Introduce a message broker into a side project (RabbitMQ and Redis Streams are easy to run locally). Implement one command as a point-to-point queue and one event as pub/sub. Observe the difference in consumer code structure.
- Deliberately break your consumer: process a message, then crash before acknowledging. Observe that the broker redelivers. Now make your consumer idempotent so that processing the same message twice produces the same result.

**Bridge to Rung 6:**
This lesson assumed that Service A knows how to reach Service B — knows its hostname, its port, its URL. In a real distributed system running on dynamic infrastructure (containers, cloud instances, auto-scaling groups), that assumption is almost never safe. Services come and go; their network addresses change. Rung 6 covers how services find each other: service discovery, service registries, and the API gateway that gives the outside world one stable address even as the interior topology shifts. Understanding how sync calls are made in dynamic infrastructure is the natural next question after understanding whether to make them sync at all.
