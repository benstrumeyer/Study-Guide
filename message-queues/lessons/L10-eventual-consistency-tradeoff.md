# Designing — and Defending — the Eventual-Consistency Tradeoff

> **The final rung is not a new trick**: it is composition and an honest bill — every pattern woven into one coherent design, every cost named and owned.

**Tier:** Master  ·  **Lesson handle:** An end-to-end design dossier covering shape, keys, semantics, idempotency, outbox, DLQ/backpressure, schema versioning, and a candid "what this costs us" section.

---

## Intuition

Imagine a busy office building with a single, brilliantly-lit hallway. When the CEO needs a document from Legal, she walks down the hall, knocks on the door, waits while the paralegal finds the file, takes it, and walks back. One trip. One clear path. If Legal is closed, she knows immediately — her walk hits a locked door. If the document gets lost, there is exactly one hallway to search.

Now imagine the same company has grown into a city. The CEO is in Tower A. Legal is in Tower B across town. Accounting is in a warehouse district. Engineering lives in a campus three neighborhoods away. She can't walk everywhere anymore. So the company hires a fleet of independent couriers. She drops a sealed envelope into a collection box. A courier picks it up, logs it, ferries it across town, drops it in Legal's inbox. Legal processes it, maybe generates a reply envelope of their own, and the whole cycle starts again.

This city is resilient. If a courier gets sick, another takes the route. If Legal is temporarily closed, envelopes pile in the inbox and drain when it reopens. Tower A can drop five hundred requests simultaneously without waiting for Legal to catch up. The architecture scales naturally to the geography of the organization.

But follow one specific envelope. Where is it right now? It left Tower A at 2:14 PM. Was it picked up? Which courier has it? Has it reached Tower B? Has it been opened? You have no single hallway to check. You have a city of couriers, inboxes, relay stations, and drop points, spread across time as well as space. To answer "what happened to envelope 12345?" you must stitch together logs from Tower A's outbox, the courier dispatch system, the relay station on Fifth Street, and Legal's inbox. Each is a fragment of the truth. None is the whole truth.

That is the core tradeoff of event-driven architecture. You gain resilience, decoupling, independent scaling, and cheap fan-out. You sell away the single, traceable call stack — the well-lit hallway where a stack trace tells you exactly where a request is and exactly what happened to it. You also sell away the guarantee that every corner of the city sees the same truth at the same moment. Legal might process the envelope while Accounting still thinks the request is pending. For a few minutes — or a few hours — two parts of the city disagree. That is eventual consistency, and it is not a bug to be engineered away. It is the price of the architecture, and a master designer names that price clearly before collecting any of the benefits.

---

## What's Actually Happening

### What Event-Driven Buys You

Let's name the gains concretely, because you will need to articulate them when defending this design to a skeptical principal.

**Temporal decoupling.** The producer and consumer no longer need to be alive at the same time. An order-placement service can publish an `OrderPlaced` event and return a 200 to the customer even if the fulfillment service is momentarily restarting. The event waits in the broker. This transforms availability from a joint property ("both services must be up") into an individual property ("each service need only be up when processing its own work").

**Resilience through buffering.** A queue or log absorbs spikes. A flash sale that generates ten times normal traffic doesn't kill the fulfillment service; it builds a backlog that drains at the service's natural processing rate. Without a queue, that spike either causes the downstream to crash or forces the producer to implement complex client-side throttling.

**Independent scaling.** Because the producer deposits work and walks away, you can scale producers and consumers independently. If fulfillment is slow, add more consumer instances. If the event volume is high, increase partition count. The services are not coupled by their throughput.

**Cheap fan-out.** A single `OrderPlaced` event can be consumed by fulfillment, by the email notification service, by the analytics pipeline, and by the fraud detection system — all without the order service knowing any of them exist. Adding a new consumer doesn't touch the producer at all. In a synchronous world, this requires the order service to call each downstream explicitly, coupling it to every consumer and making each consumer's latency directly felt by the customer.

### What Event-Driven Costs You

These are not edge cases. They are structural properties of the architecture.

**Strong consistency becomes eventual consistency.** When an order is placed and the event is published, the inventory service will update its stock count — but not yet. The warehouse dashboard will reflect the new order — but not yet. The customer's own order history page will show the order — but perhaps not for a second or two. In a synchronous world, the HTTP call returns only after all of this has happened. In an event-driven world, it returns after the event is written to the broker, and downstream effects trail behind.

**The call stack disappears.** In a synchronous system, a single stack trace captures the complete causal history of a request: who called what, in what order, with what arguments, returning what values. When something goes wrong, you read the trace. In an event-driven system, a customer's order touches the order service, the broker, the fulfillment consumer, perhaps a second broker topic, an inventory consumer, another topic, an email consumer. Each is a separate process, a separate log file, a separate deployment. There is no single "stack trace for order 12345." You must reconstruct the story from fragments.

**Debugging becomes harder by default.** "Why is order 12345 stuck?" might require checking the broker lag for the fulfillment topic, the DLQ for poison messages, the structured logs of three consumers, and the distributed trace timeline — all before you can even form a hypothesis. In a synchronous system you attach a debugger or read a single exception.

**Operational complexity increases.** You now operate a broker (with its own failure modes, capacity planning, and version upgrades), multiple consumer groups, DLQs, a schema registry, and a monitoring system capable of tracking lag across partitions. The synchronous alternative is two services and an HTTP client.

### Eventual Consistency Made Concrete

Abstract assurances that "the system will converge" obscure the real UX problem. Here are three concrete scenarios that occur in production.

**Read-your-own-writes.** A user submits a form to change their email address. The change event is published. The user is redirected to their profile page. The profile page fetches from a read replica that has not yet consumed the event. The page shows the old email address. The user, reasonably, thinks the change failed. They submit again. Now the event is published twice.

This is not exotic. It is the first consistency hazard most teams hit. The standard mitigations are: route reads for a brief window post-write to the primary/leader rather than the replica; use a version or etag in the client and refuse to display a response that is older than the version the user just wrote; or, simplest of all, don't redirect to the data you just changed — show a "your change is being processed" screen that makes the latency visible rather than lying about it.

**Stale reports and dashboards.** An operations dashboard shows current inventory levels. Inventory is updated by consuming `OrderPlaced` and `ReturnProcessed` events. If the consumer is lagging by thirty seconds due to a processing spike, the dashboard shows inventory that is thirty seconds stale. A human seeing that dashboard makes decisions on wrong data. This is not a system bug — it is an honest consequence of the architecture. The dashboard should display its data freshness timestamp and an indicator when consumer lag exceeds a threshold.

**Two services briefly disagreeing.** An order is placed. The order service publishes `OrderPlaced`. The email service and the warehouse system both consume from the same topic. The email service processes the event in 50 milliseconds and sends a confirmation email. The warehouse system is under load and processes the event 8 seconds later. During those 8 seconds, if a warehouse supervisor queries "what orders do we have to pick today?", the order is missing. If they query again 10 seconds later, it appears. This transient disagreement is not a failure. It is the expected behavior of an eventually-consistent system. The design must account for it at the UX and operational process level.

### Mitigations Are Design Decisions, Not Patches

The correct response to these hazards is not to pretend they don't exist and not to try to make the async system behave synchronously (that way lies distributed transaction complexity that exceeds the original problem). The correct response is to design for the gap:

- **Optimistic UI.** Show the user the state they requested immediately in the interface, before the backend has confirmed it, on the assumption the write will succeed. If it fails, roll back visually and display an error. This is the correct tradeoff when failures are rare and the write path is well-understood.
- **Pending state.** Show the user that their action is in-flight rather than lying that it is complete. "Your order is being confirmed" with a spinner is honest. Redirecting to a profile page that shows the old email is a lie.
- **Version/etag checks.** Propagate the version that the writer observed into subsequent reads so the system can route around stale replicas for that specific user for a brief window.
- **Read-your-writes routing.** For a configurable short window after a write, sticky-route that user's reads to the primary to guarantee freshness. This is a cost in primary load, and it should be scoped narrowly.

Design these mitigations explicitly. Write them into your design dossier. If you don't, the engineers building the UX will discover the problem in staging or, worse, in production.

### The Lost Call Stack: Provenance as First-Class Design

If the call stack is gone, you have to build its replacement deliberately. This is not an afterthought. If you do not design provenance infrastructure before launch, you will add it under incident pressure, half-heartedly, and it will never be complete enough to trust.

**Correlation IDs.** When a request enters your system — an HTTP call, a user action, a scheduled job — stamp it with a globally unique correlation ID. That ID must be propagated onto every message, every log line, and every downstream event that the request causes. Every consumer that processes a message must extract the correlation ID and include it in its own log lines and in any new events it publishes. This is mechanical, but it must be enforced by convention or tooling (middleware, a base consumer class, a shared library) — if it's left to each developer's discretion, some will skip it and your provenance will have gaps.

```javascript
const correlationId = req.headers['x-correlation-id'] || crypto.randomUUID();
await producer.send({
  topic: 'order-events',
  messages: [{ value: JSON.stringify(event), headers: { 'x-correlation-id': correlationId } }],
});
logger.info('order placed', { correlationId, orderId: order.id });
```
*Every message, every log line, every downstream event carries the same ID — that's the whole mechanism.*

**Distributed tracing.** A distributed tracing system (such as OpenTelemetry, which is the de facto open standard for instrumentation) builds a timeline called a trace from individual spans. A span is one unit of work: one HTTP handler invocation, one consumer processing one message, one database call. Spans link to each other via parent-span references, forming a directed acyclic graph of causality. When every producer stamps a trace context onto the message header and every consumer extracts it and creates a child span, the tracing system can reconstruct "what happened to order 12345" as a single visual timeline, showing which services touched it, in what order, with what latency at each hop.

Design tracing propagation as a first-class requirement. Define which headers carry trace context. Build the extraction and injection into your base producer and consumer classes so teams don't have to think about it. Choose a trace context propagation standard — W3C TraceContext is the current industry standard for this — and enforce it across service boundaries.

**Structured logging.** Every log line that touches a message must carry the correlation ID, the message ID, the topic or queue name, the consumer group, and the outcome. These are not optional fields. They are the raw material from which you reconstruct "what happened" after the trace viewer isn't enough. A log query like "show me all log lines for correlation ID abc-123" should return a complete narrative of the request's journey, in chronological order, across every service.

The combination of correlation IDs, distributed tracing, and structured logging gives you something genuinely powerful: the ability to answer "what happened to order 12345?" without ever touching a production database or the broker itself.

### Knowing When Not to Go Async

This is the lesson that separates senior from mid-level thinking. The patterns in this guide — queues, logs, outbox, idempotency, DLQ, schema registry — are tools, not dogma. Applied indiscriminately, they produce complexity that outweighs the benefits. A master designer can articulate, for each async boundary in their design, why async is the right choice there, and they can also identify the places where a synchronous call is correct.

When is sync the right answer?

**When the caller needs the result to proceed.** A payment authorization cannot be fire-and-forget. The merchant's checkout page cannot tell the customer "we'll let you know if your card worked." The response is needed synchronously. An event can be published after a successful authorization to notify fraud detection, analytics, and the ledger service — but the authorization itself is a synchronous call.

**When the latency budget is tight and the call is simple.** If a service needs to look up a user's account tier to gate a feature, the lookup is a simple read that takes a few milliseconds. Making it async adds broker overhead, consumer lag, and eventual-consistency hazards for no resilience benefit. Call the account service directly.

**When the failure mode matters more than the throughput.** In some domains, it is more important to fail loudly and immediately than to buffer work and process it eventually. A medical device command is not a great candidate for an async queue. An audit trail event is.

**When the operational complexity of async is not justified.** Two microservices with a total of three developers and modest traffic do not need a distributed message broker. They need an HTTP call and a retry loop. The broker becomes justified when you need fan-out, when the throughput mismatch is real, when you need replay, or when the temporal decoupling is genuinely valuable. Until then, it is overhead.

Saying "this boundary should be synchronous" in a design review is not a failure of imagination. It is honest engineering judgment. Include at least one deliberate synchronous boundary in your design dossier, with your reasoning, and be ready to defend it.

### Composing the Patterns

The nine rungs before this one are not independent decisions. They are a system, and their choices interact. Here is how to compose them so the decisions reinforce each other rather than fight.

**Start with shape.** For each event boundary, decide first: queue or log? If consumers need to compete for work items (job processing, email sends), use a queue shape. If you need replay, multiple independent consumer groups, or a durable audit trail, use a log shape. This decision constrains the rest.

**Choose partition keys before you choose partition counts.** A hot partition — where one key concentrates disproportionate traffic — is a scaling failure that cannot be easily fixed after data is flowing. Choose keys that distribute load. Understand that ordering holds only within a partition. If cross-partition ordering matters, you do not have it without additional coordination.

**Pick your delivery semantics honestly.** At-most-once is appropriate only when losses are tolerable (some telemetry, some metrics). At-least-once is the correct default for most systems; it requires idempotent consumers. Exactly-once delivery across independent systems is not achievable without distributed transactions; aim for exactly-once processing via idempotency instead.

**Back at-least-once with real idempotency.** For each consumer, identify the idempotency key. It should be a natural key from the business domain where possible (order ID, payment ID), not a synthetic message ID that the consumer wouldn't naturally have. Implement the dedup table or conditional-write pattern and test it explicitly by replaying messages in your integration test suite.

**Protect every dual-write with an outbox.** Any service that must both write to its own database and publish a message has a dual-write problem. The outbox pattern — write the event to an outbox table in the same local transaction as the business write, then relay it asynchronously — is the correct solution. It makes the event publish at-least-once by design, which your idempotent consumer handles. Never skip this for writes that must be consistent.

**Wrap every consumer in the failure envelope.** Define your retry policy (exponential backoff with jitter), your max-attempt bound, and your DLQ destination before the first consumer ships. Alert on DLQ depth as a first-class operational metric. Define the redrive / replay process and practice it. Implement backpressure (bounded queues, prefetch limits, concurrency limits) and decide which stance you take at saturation: block the producer, drop messages, or scale out consumers.

**Govern schemas from day one.** Register every event schema in a schema registry. Enforce that all schema changes are additive (new optional fields, never removing or renaming required fields) and that consumers are forward-compatible (they ignore unknown fields). Any breaking change requires dual-publish and a coordinated migration. The schema contract is the interface your event-driven system exposes to the world; treat it with the same care you would treat a public API.

**Stamp provenance on everything.** Correlation IDs, trace context, structured log fields — these are not optional observability features. They are the replacement for the call stack you gave up. Design them before you build the first service, not after the first incident.

### Defending the Design

A skeptical principal — a VP of Engineering, a staff architect, a security reviewer — will ask hard questions. Here are the questions and the honest answers.

*"You've added a broker, a schema registry, DLQs, and an outbox table. How is this simpler than two services and an HTTP call?"*

It isn't simpler. It is more resilient and more scalable. The question is whether the resilience and scale requirements justify the operational overhead. If they do, this is the right architecture. If they don't — if this is a low-traffic internal tool with one consumer and no fan-out requirements — the synchronous approach is better. State which requirements justify the choice.

*"What happens when the broker goes down?"*

Producers that use the outbox pattern continue to accept writes; events accumulate in the outbox table and are relayed when the broker recovers. Consumers pause processing but do not lose work; messages accumulate in the broker's durable storage (assuming the broker's own storage is intact). The system degrades gracefully rather than failing completely. Name the broker's own HA story — leader election, replica sync, multi-AZ deployment — as a dependency.

*"You've said the system is eventually consistent. How eventually? What's the SLA?"*

This is the most important question and the one most designers deflect. Answer it. Measure your consumer lag under normal load and under peak load. The "eventual" in eventual consistency should be bounded by a real number: "under normal conditions, consumers lag by under 2 seconds; under peak load, up to 30 seconds; under broker failure and recovery, potentially up to the broker's retention window." If those numbers are unacceptable for a given use case, that use case may need a synchronous path.

*"What's your rollback story if a bug in a consumer processes events incorrectly?"*

The log shape (Kafka, Kinesis) enables replay: reset consumer offsets to before the bad deployment, fix the bug, and reprocess. The queue shape does not have this property. If queue messages were acked and deleted, they're gone. This is a strong argument for the log shape when audit correctness matters or when consumer bugs in early iterations are probable. State this tradeoff explicitly.

*"Under what conditions would you reverse this architecture?"*

This is the question that distinguishes a master from someone who has learned a pattern and applies it everywhere. A good answer: "If consumer lag consistently exceeds our SLA for a use case that turns out to require strong consistency; if the DLQ depth is chronically high indicating systematic consumer failures we can't fix; if team operational burden of the broker and schema registry is disproportionate to the scale benefits; or if the product evolves toward a use case where immediate consistency is a hard requirement — in those cases, I would replace an async boundary with a synchronous call, possibly mediated by a transactional step." The architecture should be revisable. Name the conditions that would reverse specific choices.

---

## The Workflow (Copy This)

This is the sequence for producing the design dossier for a new event-driven system or a new event boundary in an existing system. Follow it in order. Each step has a forcing function — a question that reveals when you've rushed.

**Step 1 — Bound the system.** Name every service involved. Draw the data flow: what produces events, what consumes them, what storage backs each service. If you cannot draw it, you are not ready to make technology choices.

**Step 2 — Choose shapes.** For each event boundary, decide queue vs. log. Answer: does any consumer need replay? Does more than one independent consumer group need to read the same events? If yes to either, use a log shape. If it is purely a work-distribution problem, a queue shape is sufficient.

**Step 3 — Choose partition keys.** For log-shaped topics, define the partition key for each topic. Verify that the key distributes load. Write down what ordering guarantee you're providing (within-partition only) and whether any consumer cares about cross-partition ordering (if so, design around it now).

**Step 4 — Declare delivery semantics.** For each consumer, choose at-most-once, at-least-once, or exactly-once processing. Document why. For at-least-once (the default), proceed to Step 5.

**Step 5 — Design idempotency.** For each at-least-once consumer, identify the idempotency key and the idempotency mechanism (dedup table, conditional write, unique constraint). Write a prose description of what "processing the same message twice" does and verify it is harmless.

**Step 6 — Apply the outbox.** For every service that writes to its own database and publishes a message, apply the transactional outbox pattern. Choose between a polling publisher and change data capture based on your database capabilities and performance constraints. Document the relay's delivery guarantee.

**Step 7 — Define the failure envelope.** For each consumer, specify: retry policy (exponential backoff, jitter, max attempts), DLQ destination, DLQ alert threshold, and redrive process. Specify bounded queue / prefetch / concurrency limits. Name the backpressure stance at saturation.

**Step 8 — Register schemas.** For each event type, define the schema in your registry. Mark each field as required or optional. Write the forward-compatibility rule (consumers ignore unknown fields). Document what changes are additive and what changes require a dual-publish migration.

**Step 9 — Design provenance.** Specify the correlation ID header name, the trace context propagation standard, and the structured log fields required on every log line that touches a message. Decide where extraction/injection is enforced (middleware, base class, shared library). Name your tracing system and your log aggregation system.

**Step 10 — Write the cost section.** This is the step most designers skip. Write a plain-English section titled "What this costs us" that enumerates: the eventual-consistency hazards in this specific system, the mitigations designed for each, the synchronous boundaries retained and why, the operational overhead introduced, and the conditions that would cause you to reverse specific choices. This section is the proof that you have internalized the tradeoffs rather than cargo-culted the patterns.

---

## Produce the Artifact

The design dossier. Fill in every section. Do not abbreviate the cost section.

```
# Event-Driven Design Dossier
# System: [Name]
# Author: [Name]  Date: [Date]

---

## 1. System Boundary

Services involved:
- [Service A] — produces: [event types] | consumes: [event types]
- [Service B] — produces: [event types] | consumes: [event types]
- [Service C] — consumes: [event types]

Data stores:
- [Service A]: [database type, e.g. PostgreSQL]
- [Service B]: [database type]

---

## 2. Shape Decisions

| Topic / Queue        | Shape | Rationale                                     |
|----------------------|-------|-----------------------------------------------|
| orders               | log   | Three independent consumer groups need replay |
| email-sends          | queue | Work distribution; no replay needed           |
| inventory-updates    | log   | Audit trail; replayable on consumer bug       |

---

## 3. Partition Key Decisions

| Topic             | Partition Key | Ordering Guarantee        | Known Skew Risk  |
|-------------------|---------------|---------------------------|------------------|
| orders            | customer_id   | Per-customer ordering     | VIP customers    |
| inventory-updates | product_id    | Per-product ordering      | None anticipated |

Hot-partition mitigation for orders: [describe if VIP accounts justify composite key]

---

## 4. Delivery Semantics

| Consumer              | Semantics     | Justification                              |
|-----------------------|---------------|--------------------------------------------|
| fulfillment           | at-least-once | Duplicate fulfillment blocked by idempotency |
| email-notification    | at-least-once | Duplicate suppressed by send dedup table   |
| analytics-ingest      | at-most-once  | Occasional loss acceptable; no idempotency cost |

---

## 5. Idempotency Design

**fulfillment consumer:**
- Idempotency key: order_id (natural key from the OrderPlaced event)
- Mechanism: unique constraint on fulfillment_records(order_id); INSERT ... ON CONFLICT DO NOTHING
- Double-processing behavior: second insert is silently dropped; fulfillment state is unchanged
- Test: replay five copies of the same OrderPlaced event; verify exactly one fulfillment record exists

**email-notification consumer:**
- Idempotency key: composite (order_id, email_type)
- Mechanism: dedup table email_sends(order_id, email_type, sent_at); check before send
- Double-processing behavior: second send is suppressed; customer receives one email
- Test: replay; verify customer's inbox shows one email

---

## 6. Outbox Configuration

**order-service:**
- Trigger: every successful INSERT into orders table
- Outbox table: orders_outbox (id, event_type, payload, published_at, created_at)
- Same transaction as: INSERT into orders
- Relay mechanism: [polling publisher every 500ms | CDC via Debezium]
- Relay delivery guarantee: at-least-once (relay may retry; consumers are idempotent)

---

## 7. Failure Envelope

**fulfillment consumer:**
- Retry policy: exponential backoff starting at 1s, factor 2, jitter ±20%, max 5 attempts
- Transient vs permanent classification: HTTP 5xx from warehouse API = transient; schema parse error = permanent (skip retry, DLQ immediately)
- DLQ topic: fulfillment-dlq
- DLQ alert: page on-call if depth > 0 for > 5 minutes
- Redrive process: [describe manual or automated replay procedure]
- Prefetch: 10 messages
- Max concurrent goroutines/threads: 20
- Backpressure stance: block (slow down broker reads) — do not drop

---

## 8. Schema Registry

**OrderPlaced event — v1:**
```json
{
  "event_type": "OrderPlaced",
  "schema_version": 1,
  "order_id": "string (required)",
  "customer_id": "string (required)",
  "line_items": "array (required)",
  "placed_at": "ISO8601 timestamp (required)"
}
```
Forward-compatibility rule: all consumers must ignore unknown fields.
Additive changes allowed: new optional fields.
Breaking changes (never without dual-publish): rename/remove required fields, change field types.
Migration process for breaking changes: publish v1 and v2 simultaneously for [N] weeks; coordinate consumer upgrades; retire v1.

---

## 9. Provenance Design

Correlation ID header: `X-Correlation-Id`
Generation: at ingress (API gateway or HTTP handler on first request entry)
Propagation: extracted by every consumer from message header; re-stamped on every outgoing message and every new event; included in every structured log line
Trace context: W3C TraceContext (`traceparent` / `tracestate` headers)
Enforcement: shared consumer base class handles extraction/injection; code review checklist verifies all new consumers extend it
Tracing system: [OpenTelemetry collector + your backend]
Log aggregation: [your log system]
Required structured log fields on every message-processing log line:
  - correlation_id
  - message_id
  - topic
  - partition
  - offset
  - consumer_group
  - outcome (processed | skipped_dedup | dlq | error)

---

## 10. What This Costs Us

### Eventual Consistency Hazards

**Read-your-own-writes on profile/order pages:**
After a user places an order and is redirected to their order history, the history page may not yet reflect the new order (consumer lag up to ~2s under normal conditions).
Mitigation: show "Order confirmed — it will appear in your history shortly" rather than redirecting directly to the history page.

**Inventory dashboard staleness:**
The operations inventory dashboard reflects consumer lag. Under peak load, this may reach 30 seconds.
Mitigation: display data-freshness timestamp and a lag indicator when consumer lag exceeds 10 seconds.

**Order service and warehouse briefly disagree:**
Between OrderPlaced publish and warehouse consumer processing, the warehouse system does not know about the order.
Mitigation: warehouse queries use "orders placed before T-60s" to avoid the ambiguous window. Supervisors are trained on this behavior.

### Synchronous Boundaries Retained

**Payment authorization — synchronous:**
The checkout flow requires an immediate authorization result. Fire-and-forget is not appropriate here. The authorization service is called synchronously; the successful authorization then triggers an async OrderPlaced event. Reasoning: the customer cannot proceed without knowing whether payment succeeded. If authorization latency becomes a UX problem, the correct fix is making authorization faster, not making it async.

**Account tier lookup — synchronous:**
Feature gating logic reads the user's account tier on every request. The lookup is a simple, fast read. Making it async would introduce eventual-consistency hazards in feature access with no throughput benefit. Reasoning: the call is simple, the latency is acceptable, and the fan-out benefit is absent.

### Operational Overhead Introduced

- Broker cluster: capacity planning, version upgrades, multi-AZ HA, monitoring for partition lag and broker health
- Schema registry: uptime dependency for producers (can be configured to fail-open or fail-closed on registry unavailability; document the choice)
- DLQ monitoring and redrive procedures: on-call runbook required
- Outbox relay: an additional process per service that writes events; must be monitored for lag
- Distributed tracing infrastructure: collector, backend, retention policy

### Conditions That Would Reverse Specific Choices

- If consumer lag for the fulfillment consumer consistently exceeds 5 seconds during normal operation and the fulfillment SLA cannot be met, evaluate: add partitions, add consumer instances, or — if the system is fundamentally over-queued — replace with a direct synchronous call.
- If the DLQ receives more than 1% of order events over a 30-day window, the consumer has a systemic bug, not a transient-failure problem. Fix the consumer; don't just redrive.
- If schema breaking changes become frequent due to a rapidly-evolving domain model, evaluate whether the event contract is too fine-grained and whether a thinner event (notification-style) with consumers doing their own reads would reduce schema coupling.
- If team operational burden of the broker exceeds value at current traffic scale (below ~10,000 events/day), consider replacing with a simpler queue-as-a-service or direct HTTP calls with async patterns handled in-process.
```

---

## Pitfalls

**Pitfall 1: Hiding eventual consistency from stakeholders.**
Eventual consistency is not an implementation detail. It is a product behavior. If you don't tell product managers and UX designers that user-facing state can be stale for seconds to minutes, they will design UX that assumes immediate consistency, and users will experience what looks like a broken product.
The tell: UX flows that redirect immediately to freshly-updated data after an async write, with no pending state or staleness acknowledgment.
Fix: involve product and UX in the consistency design. Make the latency window explicit. Design the pending-state UX intentionally. Include the read-your-own-writes hazard in your design dossier as a product-visible behavior.

**Pitfall 2: Bolting on tracing and correlation IDs after launch.**
Provenance infrastructure is much harder to retrofit than to build in. Adding correlation ID propagation to twelve running services means coordinating deployments across teams, tracking down every place that creates a message or a log line, and living with gaps where teams haven't updated yet.
The tell: incident postmortems that say "we couldn't tell what happened to X because we don't have end-to-end tracing."
Fix: design provenance as a first-class requirement before the first service ships. Put correlation ID propagation and trace context injection in shared middleware or base classes so teams can't accidentally omit it.

**Pitfall 3: Going event-driven everywhere as dogma.**
Having learned the patterns, some engineers apply them uniformly. Every service-to-service call becomes an event. Every data change emits five events. The result is a system that is harder to reason about, harder to debug, and no more resilient than its synchronous equivalent for the boundaries that didn't need decoupling.
The tell: async patterns used for interactions that are fundamentally synchronous (payment auth, login, feature flag reads), or where no consumer other than one exists.
Fix: apply the test — does this boundary need fan-out? Temporal decoupling? Independent scaling? If the answer to all three is no, use a synchronous call. Write the justification into your design dossier.

**Pitfall 4: Locally optimal choices that fight globally.**
A team chooses a partition key that is optimal for their consumer but creates a hot partition for a different consumer group on the same topic. A consumer processes at exactly the message rate, leaving no headroom for retry storms. A schema is designed for the producer's convenience and breaks every consumer on the next change.
The tell: a design that was reviewed only by the team that owns the producer, without input from consuming teams.
Fix: treat every event contract as a cross-team API. Hold a schema design review that includes all consumer teams. Review partition key choices against the access patterns of every consumer group. Design for the weakest link, not the strongest.

**Pitfall 5: No statement of when to reverse the architecture.**
A design that doesn't name the conditions under which it should be replaced is a design that will limp along past its useful life. Teams will accumulate workarounds rather than making the architectural change, because there's no shared language for when a reversal is appropriate.
The tell: a design dossier that lists only the benefits of event-driven architecture and none of the reversal conditions.
Fix: explicitly write the reversal conditions in the cost section. Make them observable (lag exceeds X, DLQ rate exceeds Y, team burden metric Z). Review them annually or after significant traffic changes.

**Pitfall 6: Ignoring read-your-own-writes in the UX.**
Of all the eventual-consistency hazards, read-your-own-writes causes the most user-visible bugs because it turns a successful action into an apparent no-op. Users believe the system is broken. Support tickets increase. Users retry, creating duplicate events that your idempotency must absorb.
The tell: any UX flow where a user takes an action and is immediately shown a view of the data they just changed, without any buffering, pending state, or read-your-writes routing.
Fix: audit every user-facing write flow. For each one, answer: "What does the user see in the 5 seconds after this action?" If the answer is "the old state," design a mitigation: pending state, optimistic UI, or read-your-writes routing.

---

## Terms Used

- **Eventual consistency.** A consistency model in which, after all updates stop, all replicas or consumers will converge to the same value — but there is no guarantee of when. During the convergence window, different parts of the system may observe different values. The guarantee is "eventually the same," not "currently the same."

- **Strong consistency.** A consistency model in which every read returns the most recent write. Typically requires synchronous coordination (a single writer, a consensus protocol, or a distributed transaction). Provides a simple programming model at the cost of availability and latency under partition.

- **Read-your-own-writes.** The consistency guarantee that a client who writes a value will subsequently read that value back (not a stale predecessor). In eventually consistent systems, this is not guaranteed by default and must be designed for explicitly.

- **Optimistic UI.** A front-end pattern that immediately renders the user's desired state in the interface without waiting for backend confirmation, assuming the write will succeed. If the write fails, the UI rolls back. Provides a responsive feel while tolerating async backend latency.

- **Lost call stack.** The observation that in an event-driven system, a single business operation spans multiple producers, brokers, and consumers across time. No single stack trace captures the complete causal history. Replaced by correlation IDs, distributed tracing, and structured logs.

- **Correlation ID.** A globally unique identifier stamped on a request at its entry point and propagated to every message, log line, and downstream event it causes. Enables reconstruction of the complete causal history of a request from scattered log fragments.

- **Distributed tracing.** An observability technique that tracks the causal path of a request across multiple services by linking individual spans into a trace. A span represents one unit of work; spans reference their parent span, forming a directed acyclic graph of causality.

- **Span / trace.** A span is a single unit of work in a distributed trace (e.g., one consumer processing one message). A trace is the complete set of spans causally linked to a single originating request, forming a timeline of the request's journey across the system.

- **Provenance.** The ability to answer "where did this data come from, and what happened to it along the way?" In event-driven systems, provenance is supplied by correlation IDs, trace context propagation, and structured logging — not by the call stack, which no longer exists.

- **Observability.** The degree to which the internal state of a system can be inferred from its external outputs (logs, metrics, traces). In event-driven systems, observability must be a first-class design concern because the implicit observability of a synchronous call stack is absent.

- **Saga.** A pattern for managing long-running business transactions across multiple services without a distributed lock. A saga is a sequence of local transactions, each publishing an event that triggers the next step. On failure, compensating transactions undo earlier steps. Relevant to event-driven architecture as the standard pattern for multi-service consistency without two-phase commit.

- **Choreography vs orchestration.** Two approaches to coordinating multiple services in an event-driven workflow. Choreography: each service reacts to events and emits its own events; there is no central coordinator. Orchestration: a central saga orchestrator explicitly tells each service what to do and tracks the workflow state. Choreography is more decoupled; orchestration is easier to understand and debug.

- **Producer, Consumer, Broker.** The three roles in a message-passing system. The producer creates and publishes messages. The broker stores and routes them. The consumer reads and processes them. (Defined in full in the guide dictionary.)

- **Outbox pattern.** A technique for solving the dual-write problem: write the event to an outbox table in the same local database transaction as the business write, then relay it asynchronously to the broker. Guarantees at-least-once event delivery without distributed transactions.

- **Dead-letter queue (DLQ).** A destination for messages that have failed processing beyond their retry bound. Prevents poison messages from blocking the main queue indefinitely. Requires an alert and a defined redrive process.

- **Schema registry.** A centralized store of event schema definitions and their version history. Producers validate outgoing events against registered schemas; consumers validate incoming events. Enforces the schema contract as a first-class artifact.

- **Idempotency.** The property of an operation that produces the same result when applied once or multiple times. In message processing, an idempotent consumer can receive the same message more than once without side effects — enabling at-least-once delivery without correctness problems.

- **Partition key.** The field on a message used to determine which partition it is routed to. Messages with the same partition key always go to the same partition, which is the unit within which ordering is guaranteed.

---

## Going Deeper

**Read:**
- The distributed systems literature on consistency models is worth engaging directly. Peter Bailis's blog and the Aphyr (Kyle Kingsbury) "Jepsen" analysis posts provide empirical grounding for what real distributed systems actually do under partition, rather than what they claim.
- The OpenTelemetry documentation describes the W3C TraceContext propagation standard and the span/trace model in concrete detail. Understanding the data model helps you design propagation correctly.
- For the saga pattern and choreography vs orchestration tradeoffs, Chris Richardson's writing on microservices patterns is the canonical reference. The pattern is not covered in depth in this guide but is the natural next topic after you can design and defend a basic event-driven system.

**Practice:**
- Take a past design you've built or reviewed that used synchronous service-to-service calls. Run it through the dossier workflow. At each step, decide whether the async pattern is warranted. Write the cost section honestly. You'll likely discover that some boundaries genuinely benefit from async and others don't.
- Deliberately introduce a read-your-own-writes scenario into a test environment. Observe it from the user's perspective. Then implement one of the mitigations — optimistic UI or a pending state screen — and observe the difference.
- Practice the "defend the design" conversation. Take your dossier and have a colleague ask the six hard questions in the "Defending the Design" section. If you can't answer the reversal-conditions question concretely, your design isn't finished.

**Bridge — this is the capstone:**
Rung 10 has no successor in this guide because it is the synthesis of all prior rungs. The path forward from here is not a new pattern but a wider surface area: applying this design discipline to more complex domains (sagas, CQRS, event sourcing), to different infrastructure shapes (serverless, stream processing engines, edge messaging), and to harder consistency problems (globally distributed systems, cross-datacenter replication, multi-cloud deployments). The foundation is what this guide has built: knowing the shape of each pattern, knowing which problems it solves, knowing what it costs, and being willing to say so out loud.
