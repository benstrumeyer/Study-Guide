# Rung 10 — Consistency Across Services, and the Schema as Lasting Contract

> **The schema and its events are the most durable contract in the system**: they outlive the framework, the language, the team, and the original authors' intentions — so write them like the law, not like a draft.

**Tier:** Master  ·  **Lesson handle:** An end-to-end consistency dossier for a multi-service operation — the saga as ordered local transactions each with a compensation, an orchestration-vs-choreography choice with its partial-failure states, an outbox design, a consumer idempotency scheme, a plain-English eventual-consistency contract, and a versioning rule for the schema and events.

---

## Intuition

Imagine a relay race at the Olympics. Four runners. One baton. The race rules say the baton must travel the whole distance — but here is the twist: there is no single runner who carries it end to end. Each runner owns exactly one leg of the track. When they finish their leg, they hand off. If they drop the baton, the relay is disqualified — but there is no magic button that rewinds the race to its starting state. The runners who already finished their legs do not un-run them. What the team does instead is practice a recovery: they know exactly what each runner was supposed to accomplish, and they know the reverse action — stop, re-group, hand back — for each leg in case the next leg cannot begin.

A multi-service operation is this relay race. Each service is one runner. Each local database transaction is one leg. The "baton" is the business intent — "charge the customer, reserve the inventory, dispatch the shipment." No single ACID transaction spans all three legs, because the three databases are in three different services, possibly on three different continents. If the shipment dispatch fails after the charge has already committed and the inventory has already been reserved, the race is not automatically replayed from the start. You must run the compensating legs in reverse: un-reserve the inventory, then refund the charge.

The second half of the analogy covers events. When runner two finishes her leg, she does not simply shout across the stadium to runner three, hoping he hears her. She physically hands the baton. In software, that physical handoff is the transactional outbox: the act of finishing the leg and signaling the next one is a single atomic move, so the baton cannot be lost between fingers.

And the relay rules themselves — the distances, the exchange zones, the baton spec — those are the schema and event contracts. The rules were written long before this year's team was assembled, and they will govern teams long after the current runners retire. You do not redefine "exchange zone" in the middle of a race because your current runner finds it inconvenient. You version the rules, you announce the change in advance, and you ensure the old-format baton still fits the hand of any runner who hasn't yet upgraded.

---

## What's Actually Happening

### One ACID transaction cannot span service boundaries

The bedrock of correctness in a single-service system is the database transaction. You gather your writes, issue a COMMIT, and the database guarantees atomicity (all or nothing), consistency (constraints hold), isolation (concurrent transactions don't corrupt each other), and durability (a committed write survives crashes). These guarantees hold because a single database owns all the data and controls the lock manager.

The moment you split data across services — Order Service owns `orders`, Inventory Service owns `inventory`, Payment Service owns `accounts` — no single database owns all three tables. A distributed protocol called two-phase commit (2PC) can attempt to coordinate a global commit, but it requires all participants to lock their resources across a network round-trip, meaning a single slow or unavailable participant blocks the entire transaction. In practice, at the scale and availability requirements of most production systems, 2PC is a liability, not a solution. It is the architectural equivalent of requiring all four relay runners to be touching the baton simultaneously before any of them can move.

The answer is not to resurrect distributed transactions. The answer is to accept that you cannot have global atomicity and design explicitly for the failures that follow.

### The saga: a chain of local transactions with compensating actions

A saga is a sequence of local transactions, each owned by one service, that together accomplish a business operation. If step N succeeds and step N+1 fails, the saga does not roll back automatically. Instead, it executes compensating actions for each step that already succeeded, in reverse order, to semantically undo their effects.

The word "semantically" is load-bearing. A compensation is not a database rollback — the original transaction already committed. A compensation is a new transaction that business-undoes the prior one. Refunding a payment is not the same as rolling back the payment row; it is a new `refund` row inserted with a negative amount. Un-reserving inventory is not deleting the reservation record; it might be inserting a `reservation_cancelled` record and incrementing the `available_count` column. The past is immutable; compensations write new present-tense facts that undo the business effect.

This means two things follow directly:

**Compensations must be designed, not discovered.** Every saga step must be written with its compensation alongside it, before the saga ships. A step with no compensation is a step the system cannot safely reverse. If you cannot write the compensation, you need to redesign the step so that reversal is possible, or accept that the step is a point of no return and model it explicitly as such (more on this below).

**Sagas have no automatic rollback; they have forward recovery and compensation.** When step 3 of a 5-step saga fails, the saga engine does not "magically try again from the beginning." It either retries step 3 until it succeeds (forward recovery, appropriate when the failure is transient), or it executes compensations for steps 2, 1 in that order (backward recovery, appropriate when the failure is permanent). Your design must decide, per step, which strategy applies.

### Irrevocable steps and the "pivot"

Some saga steps cannot be compensated once committed. Sending an email is the canonical example: you cannot un-send it. Submitting a trade to an exchange is another. Triggering a physical warehouse action may be another. These are called pivot transactions — steps after which the saga can only go forward.

A well-designed saga explicitly marks its pivot. Steps before the pivot are reversible; steps after it must succeed or be retried indefinitely. Identifying the pivot forces an important conversation: "what happens if we can never succeed at this step?" That question usually reveals an out-of-band recovery path that a human must execute, and it is better to design that path deliberately than to discover it at 2am during an incident.

### Orchestration vs choreography: two styles, two failure modes

Given that a saga is a chain of steps with compensations, you have to decide how the chain is driven. There are two fundamental styles.

**Orchestration** uses a central coordinator — an orchestrator service or a workflow engine — that knows the entire saga sequence. The orchestrator calls service A, waits for success, calls service B, waits for success, and so on. If service B fails, the orchestrator is the entity that decides to call compensations for A. The state of the saga lives in the orchestrator's persistence layer.

The strengths of orchestration: the business logic of the saga is in one place, making it easy to read, test, and evolve. When something goes wrong, there is one place to look. The orchestrator's state machine is a living diagram of what the system is trying to do.

The partial-failure states orchestration leaves are predictable: the orchestrator is running steps 1 through N. If the orchestrator process crashes between step 3 and step 4, the saga is "stuck in step 3" and must be resumed. Because the orchestrator owns the state, a crash or network partition between the orchestrator and a service is a recoverable condition — replay from the last known state. The visible failure mode is: the saga hangs until the orchestrator recovers, at which point it resumes. This is manageable.

**Choreography** has no central coordinator. Instead, each service listens for events and reacts. Service A finishes its step and publishes an event. Service B subscribes to that event and does its step, then publishes its own event. Service C subscribes to B's event, and so on. If service B's step fails, service B publishes a failure event, and service A listens for failure events to execute its compensation.

The strengths of choreography: services are loosely coupled — A doesn't know B exists, it only knows the event schema. Adding a new service to the flow may require no change to existing services, only a new subscriber. In simple flows, choreography is elegant.

The partial-failure states choreography leaves are more insidious. Because no one owns the full saga state, determining "where is the saga right now?" requires reconstructing it from events distributed across multiple logs. If service B's compensation event is never received by service A (because A was down), A never executes its compensation, and the system is left in a partially inconsistent state with no automatic detection. The visible failure mode is silent inconsistency that must be found by a reconciliation job. This is harder to manage. Choreography systems frequently need a "saga tracker" added later — at which point they are converging toward orchestration.

There is no universally correct choice. A useful heuristic: use choreography for simple, linear, event-driven flows where the operational team is comfortable reading distributed event logs. Use orchestration for complex business processes, anything with conditionals or loops, anything where auditability and step-by-step visibility matter, and any time the team is smaller than the flow is complex.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant Pay as Payment Service
    participant Inv as Inventory Service
    participant Ship as Shipping Service

    O->>Pay: charge card (pivot)
    Pay-->>O: charged
    O->>Inv: reserve inventory
    Inv-->>O: reserved
    O->>Ship: dispatch shipment
    Ship-->>O: failure, carrier unavailable
    Note over O: step 3 failed, compensate steps 2 and 1 in reverse
    O->>Inv: compensate, release reservation
    Inv-->>O: released
    O->>Pay: compensate, refund charge
    Pay-->>O: refunded
```
*Orchestration keeps saga state in one place: when the shipment step fails, the orchestrator knows exactly which prior steps to compensate and in what order.*

### The dual-write problem

You've designed your saga. Now you need to actually publish events. The naive implementation is:

```
db.transaction(() => {
  db.update(orders).set({ status: 'reserved' }).where(eq(orders.id, orderId))
})
eventBus.publish('order.reserved', { orderId })
```

This is called a dual-write, and it is broken by design. The database commit and the event publish are two separate operations with no shared atomicity. What can go wrong:

- The database commit succeeds, the process crashes before `eventBus.publish`. The event is never published. Downstream services never learn the order was reserved. The saga stalls silently.
- The database commit succeeds, the publish call fails because the message broker is temporarily unavailable. Same result.
- Theoretically, the publish could succeed but the commit could fail — the event announces a change that was never persisted.

At sufficient scale and over enough time, all of these happen. Relying on them not happening is not a design; it is a prayer.

### The transactional outbox

The fix is the transactional outbox pattern. Instead of publishing directly to the event bus, you write an outbox row — a record of the intended event — in the same local transaction as the domain change. The outbox table lives in the same database as the domain table, so the two writes share one local ACID transaction: either both commit or neither does.

A relay process — a dedicated thread, a polling job, or a change-data-capture (CDC) consumer watching the database's replication log — reads unpublished rows from the outbox table and publishes them to the event bus. Once published, the relay marks the row as sent (or deletes it). If the relay crashes after publishing but before marking, it will publish the event again on recovery. This is fine, because the downstream consumers are idempotent (see below). The relay guarantees at-least-once delivery, which is sufficient when consumers are idempotent.

The outbox table is simple: an id, the event type, the event payload (serialized), a created_at timestamp, and a published_at that is null until the relay processes it. The relay queries for rows where `published_at IS NULL`, publishes each one, and updates `published_at`. In production you also want a `retry_count` and a `last_error` column for observability.

The design point to internalize: the outbox turns a two-system problem (database + event bus) into a one-system write followed by an eventually-consistent relay. The invariant "the event will be published if the domain change commits" becomes provable from first principles rather than a hope.

### At-least-once delivery and idempotency

The outbox relay delivers events at least once. Message brokers, similarly, provide at-least-once (not exactly-once) delivery in most configurations. This means consumers must be prepared to receive the same event more than once without processing it twice.

An idempotent consumer processes the same message multiple times with the same net effect as processing it once. There are two main techniques:

**Natural idempotency**: some operations are naturally idempotent. Setting a status column to a specific value is idempotent — doing it twice is fine. Inserting a row if it doesn't already exist (upsert) is idempotent. When you can design the operation itself to be idempotent, prefer this.

**Dedup key**: for operations that are not naturally idempotent — inserting a new row, sending an email, charging a card — you need an explicit dedup mechanism. Every event carries a unique identifier (the event's own id). The consumer, before processing, checks a `processed_events` table for a row with that event id. If found, it skips processing and returns success. If not found, it processes and inserts the row atomically (again, in the same local transaction, using an outbox for any outgoing events the consumer generates). The `processed_events` table is the dedup key's home.

The dedup key must be stored in the same database as the domain change it guards, so that checking-and-recording are atomic with the domain write. Storing it in a separate cache (Redis, memcached) introduces the same dual-write problem you were trying to avoid.

A common question: how long do you keep the `processed_events` rows? Long enough to cover the delivery window of your message broker plus a safety margin. For most systems, 30 days is sufficient. After that, the event cannot be re-delivered by any broker you'd rely on. Purge older rows in a regular cleanup job.

### Eventual consistency as a UX contract

Eventual consistency is often presented as an apology: "sorry, the data might be stale." This is the wrong frame. Eventual consistency is a promise, not an excuse — a promise that the system will converge, stated with specifics about the timeline and the user-visible effects.

A well-written eventual-consistency contract for a feature sounds like this: "When a user places an order, the order confirmation is immediately visible on their order history page. The inventory count on the product detail page may take up to 30 seconds to reflect the updated quantity. During that window, another user may see a quantity that is one higher than the true available quantity; if they attempt to purchase the last item and the reservation fails at checkout, they will be shown a 'sold out' message and offered alternatives."

Notice what this contract does:

1. It names what is immediately consistent (the user's own order history) and what is eventually consistent (the product inventory count).
2. It quantifies the staleness window (30 seconds).
3. It names the user-visible consequence of the stale window (another user may see a higher count).
4. It names the recovery path (sold-out message with alternatives).

This is not an apology. This is a product decision, written down. The product manager can look at this and decide whether the tradeoff is acceptable. The support team knows what to say when a customer calls about the sold-out message. The SRE team knows what alert threshold to set (if the inventory sync takes more than 60 seconds, page someone).

Writing this contract is a forcing function. If you cannot state the staleness window, you have not measured it. If you cannot name the recovery path, you have not designed one. The act of writing the contract reveals the gaps.

### The schema and events as a lasting contract

All of the above — sagas, outboxes, idempotency, consistency contracts — operates on a substrate: the shape of the data and events that cross service boundaries. This shape is the most durable artifact in the system.

Think about the lifecycle of a production system. The framework changes (Rails to Go, Django to FastAPI, or whatever comes next). The language sometimes changes. The team certainly changes — in a five-year-old system, the original authors may be gone entirely. The deployment infrastructure changes (bare metal to VMs to containers to serverless). Through all of this, the database schema and the event shapes are the things that accumulate the longest history, that the most services depend on, and that are the hardest to change without coordination.

This is why the schema is a contract, not an implementation detail.

A contract has rules. For schemas and events:

**Add fields; never repurpose them.** If a `status` field currently means "one of: pending, approved, rejected" and you want it to also carry "archived," adding "archived" as a new valid value is additive. Changing "approved" to mean "approved or auto-approved" is repurposing — every existing consumer who reads "approved" now has a subtly different meaning, and none of them were notified. Repurposing is the silent breaking change.

**Deprecate before removing.** Mark a field as deprecated in your documentation or schema metadata. Give consuming teams a migration window — typically one full release cycle. Only remove after all known consumers have migrated.

**Version events explicitly.** Every event type should carry a version indicator. The minimum viable form is a `version` field in the payload: `{ "version": 1, "orderId": "...", ... }`. When the shape changes in a backward-incompatible way, increment the version. Consumers that understand version 1 ignore version 2 events until they upgrade their handler. Your relay can publish both version 1 and version 2 events during a transition window, then drop version 1 when all consumers confirm they've migrated.

**Backward compatibility is the default.** A new field with a default value is backward-compatible: old consumers ignore it. Renaming a field is not backward-compatible: old consumers lose it. Removing a required field is not backward-compatible. Changing the type of a field is almost never backward-compatible. If you hold yourself to "every change must be backward-compatible until a versioned breaking change is declared and coordinated," you will avoid the majority of cross-service breakages.

**Treat the schema as a public API.** Internal services that share a schema are implicitly consumers of that schema's public API. The strictness you'd apply to a REST API used by external customers — semantic versioning, deprecation notices, migration guides — applies equally to the event schema used by your own services.

The mindset shift is this: you are not writing a data layout for your current application. You are writing a language that the next team will read, extend, and depend on, possibly years from now, possibly in a programming language that doesn't exist yet. Write it clearly, version it carefully, and document it like it is the most important thing you will leave behind — because it is.

---

## The Workflow (Copy This)

Follow these nine steps whenever you are designing a multi-service operation that requires consistency:

**Step 1: Map the operation into local steps.**
Write out every service involved and exactly what local database transaction each one performs. Be specific: "Payment Service inserts a `payment_attempt` row and charges the card API" is a step. "Handle payment" is not. Name the service, the write, and the external side-effect (if any).

**Step 2: Write the compensation for every reversible step.**
For each step from Step 1, write its compensation: the new transaction that semantically undoes it if a later step fails. Steps that are irrevocable (email sent, physical action taken) are pivot steps — mark them clearly. Steps after the pivot can only go forward; design the retry strategy for them.

**Step 3: Choose orchestration or choreography.**
Decide based on: flow complexity (conditionals, loops favor orchestration), team size and operational capability (smaller teams favor the single-place visibility of orchestration), and coupling tolerance (choreography is more loosely coupled but harder to trace). Document the partial-failure states of your chosen style and how they will be detected and recovered.

**Step 4: Design the outbox.**
For every service that publishes events as part of the saga, design its outbox table: `id`, `event_type`, `payload`, `created_at`, `published_at`, `retry_count`, `last_error`. Specify the relay mechanism (polling interval, or CDC). Specify how delivery failures are handled (retry with backoff, dead-letter after N failures).

**Step 5: Design idempotency for every consumer.**
For every service that consumes saga events, decide: is the operation naturally idempotent? If not, design the dedup table and specify where it lives (same database as the domain write). Specify the dedup key (typically the event id). Specify the retention window for processed-event records.

**Step 6: Write the eventual-consistency contract.**
In plain English, state: what is immediately consistent, what is eventually consistent, the staleness window, the user-visible consequence during the window, and the recovery path when the window yields a conflict. This goes into the feature's documentation and into the product spec.

**Step 7: Write the versioning rule for your schema and events.**
State explicitly: how fields are added (additive only, with a default), how fields are deprecated (marked deprecated, migration window, then removed), how breaking changes are handled (new event version, parallel publishing during migration), and the minimum backward-compatibility window.

**Step 8: Build the consistency dossier.**
Assemble Steps 1-7 into a single document (see the artifact template below). This document is the deliverable. It lives alongside the code, in version control, and is updated whenever the saga changes.

**Step 9: Walk the failure modes.**
For each step in the saga, ask: "what happens if this step fails permanently?" and "what happens if this step succeeds but the message carrying that fact is delayed or duplicated?" Trace both paths and verify that your compensations, outbox, and idempotency design handle them. If you find a gap, return to Step 2 or Step 5.

---

## Produce the Artifact

The consistency dossier for a multi-service operation. Copy this template and fill it in for your operation.

```markdown
# Consistency Dossier: [Operation Name]
_Last updated: [date] · Owner: [team]_

---

## 1. Saga Steps and Compensations

| Step | Service | Local Transaction | External Side-Effect | Reversible? | Compensation |
|------|---------|-------------------|----------------------|-------------|--------------|
| 1    | Payment Service | Insert `payment_attempt`, charge card API | Card charged | No (pivot) | N/A — retry only |
| 2    | Inventory Service | Decrement `available_count`, insert `reservation` | None | Yes | Insert `reservation_cancelled`, increment `available_count` |
| 3    | Order Service | Update `orders.status` = 'confirmed' | None | Yes | Update `orders.status` = 'cancelled' |
| 4    | Notification Service | Insert `notification_outbox` row | Email sent (via relay) | No | N/A — email cannot be un-sent |

_Pivot step: Step 1 (card charge). Steps 2–4 are post-pivot; forward recovery only._

---

## 2. Coordination Style

**Choice:** Orchestration  
**Rationale:** [one sentence explaining why]

**Partial-failure states and recovery:**
- Orchestrator crashes mid-saga: saga resumes from last committed step on recovery (orchestrator state is durable).
- Step N times out: orchestrator retries with exponential backoff up to 3 times, then triggers compensation chain.
- Compensation fails: inserted into a `failed_compensations` table; paged to on-call for manual resolution.

---

## 3. Outbox Design (per service that publishes)

**Payment Service outbox:**
- Table: `payment_outbox` in the `payments` database
- Columns: `id UUID PK`, `event_type VARCHAR`, `payload JSONB`, `created_at TIMESTAMPTZ`, `published_at TIMESTAMPTZ NULL`, `retry_count INT DEFAULT 0`, `last_error TEXT NULL`
- Relay: polling every 5 seconds; CDC if throughput exceeds N events/sec
- Dead-letter threshold: 5 retries; undelivered events move to `payment_outbox_dlq`

_(Repeat for each publishing service.)_

---

## 4. Consumer Idempotency (per service that consumes)

**Inventory Service consuming `payment.charged`:**
- Operation type: decrement + insert — NOT naturally idempotent
- Dedup table: `processed_events` in the `inventory` database
- Dedup key: `event_id` (UUID from event payload)
- Retention: 30 days; purged by nightly cleanup job
- Atomicity: dedup insert + domain write in one local transaction

_(Repeat for each consuming service.)_

---

## 5. Eventual-Consistency Contract

**Immediately consistent:** The placing user's order history and order status page reflect the new order as soon as the order is placed.

**Eventually consistent:** The product detail page's displayed inventory count.

**Staleness window:** Up to 30 seconds under normal load.

**User-visible consequence during window:** Another user browsing the product may see an inventory count that is one higher than the true available quantity.

**Recovery path:** If a concurrent user attempts to purchase the last unit during the window and the reservation fails, they are shown a "this item just sold out" message and offered a waitlist option or alternatives.

---

## 6. Schema and Event Versioning Rules

**Event: `payment.charged` (current version: 1)**

Schema:
```json
{
  "version": 1,
  "eventId": "uuid",
  "orderId": "uuid",
  "amountCents": "integer",
  "currency": "string (ISO 4217)",
  "chargedAt": "ISO 8601 timestamp"
}
```

**Rules for this event:**
- New fields: add with a documented default; no consumer is required to handle missing fields.
- Deprecated fields: marked in schema docs; removed after 60-day migration window.
- Breaking changes (type change, field removal, semantic change): increment version to 2; relay publishes both v1 and v2 during migration window; v1 deprecated on [date].
- Minimum backward-compatibility window: 60 days from deprecation notice.

**Schema contract statement:** This event shape is a public contract. No field meaning may be changed without a version increment and a 60-day migration window. New fields may be added at any time. Consumers MUST ignore unknown fields.
```

---

## Pitfalls

**Pitfall 1: Assuming a distributed transaction will save you.**
The tell: the design document says "we'll use a two-phase commit across the Payment and Inventory databases to ensure atomicity."
Fix: reject this at design review. 2PC at service granularity is a systemic availability hazard and locks you into tight coupling. Model the operation as a saga with compensations, accept local-only atomicity, and design the compensations explicitly. The discomfort of designing compensations is the work 2PC was hiding from you.

**Pitfall 2: Sagas with missing or non-semantic compensations.**
The tell: the saga's step 2 compensation is "delete the reservation row." But the reservation row has downstream foreign key dependencies, and deleting it leaves them dangling. Or the compensation simply doesn't exist ("we'll figure it out if it happens").
Fix: every saga step must have its compensation written and tested before the saga ships, as a first-class unit alongside the step itself. Compensations are not rollbacks; they are new forward-direction transactions that business-undo the prior step. Test compensation paths in integration tests, not just happy paths.

**Pitfall 3: Dual-writing data and events without an outbox.**
The tell: the code commits a domain change to the database and then calls `eventBus.publish(...)` on the next line, outside any transaction.
Fix: introduce an outbox table in the same database as the domain change. Write the event row in the same transaction as the domain change. Let a relay process handle the actual publish. Accept at-least-once delivery as the design constraint, and design consumers accordingly.

**Pitfall 4: Non-idempotent consumers under at-least-once delivery.**
The tell: the consumer that handles `payment.charged` inserts a new `reservation` row every time it sees the event, with no check for whether it already processed this event. In production, a broker retry causes a duplicate reservation.
Fix: for every consumer of every event, either verify that the operation is naturally idempotent, or implement a dedup table keyed on the event id, checked and written atomically in the same local transaction as the domain write.

**Pitfall 5: Hiding eventual consistency from product and users.**
The tell: the API returns HTTP 200 immediately after the order is placed, the frontend shows "inventory updated," and the product manager didn't know that "updated" means "will update within 30 seconds." The first time inventory shows stale data to a user, it is treated as a bug rather than a known tradeoff.
Fix: write the eventual-consistency contract (Step 6 of the workflow) as part of the feature design, before the feature ships. Share it with product, support, and design. Model the UX around the staleness window — show "updating..." states, design recovery flows — rather than pretending the data is synchronous.

**Pitfall 6: Repurposing an existing field's meaning.**
The tell: `orders.status` used to mean "pending / confirmed / cancelled." A new requirement needs "archived." Instead of adding a new `archived_at` timestamp column, the team repurposes `status = 'archived'`. Every existing consumer that pattern-matches on `status` must be updated, but not all of them are known, and some are in services maintained by other teams.
Fix: add fields; never repurpose them. Introducing a new value to an enum is a semantic change; it changes the meaning of `status` for all consumers who read it. Add `archived_at TIMESTAMPTZ NULL` instead. Existing consumers are unaffected. The new meaning lives in a new, clearly named column.

**Pitfall 7: Unversioned events.**
The tell: the `order.placed` event has been in production for two years. The team needs to add a `discountCode` field and change `amountCents` from an integer to an object with `{ value, currency }`. They change the schema in place, deploy, and the Notification Service — which still expects `amountCents` to be an integer — begins throwing type errors and drops every event.
Fix: version events. The current event schema is version 1. The new schema is version 2. The relay publishes both during a transition window. Each consumer declares which version it handles. When all consumers have migrated to version 2, version 1 is deprecated and eventually retired. No consumer is broken without warning or migration time.

---

## Terms Used

- **Saga** — a sequence of local transactions across services, linked by compensating actions, that together accomplish a business operation without requiring a distributed transaction.
- **Compensating action** — an operation that semantically undoes a prior saga step when a later step fails. Not a database rollback; a new forward-direction transaction.
- **Orchestration** — a saga coordination style where a central coordinator drives each step explicitly, making the full saga sequence visible in one place.
- **Choreography** — a saga coordination style where each service reacts to events emitted by the prior step, with no central coordinator.
- **Dual-write problem** — the failure mode of committing a database change but failing to publish its event (or vice versa), because the two writes are not atomic.
- **Transactional outbox** — a pattern where the domain change and the outgoing-event row are written in the same local database transaction, and a relay process publishes the event separately, guaranteeing at-least-once delivery.
- **At-least-once delivery** — a messaging guarantee that an event will be delivered at least once, implying possible duplicates that consumers must handle.
- **Idempotency** — the property that processing the same operation or event multiple times produces the same net effect as processing it once.
- **Dedup key** — a unique identifier (typically the event id) that a consumer records in a processed-events table to detect and skip duplicate deliveries.
- **Eventual consistency** — a consistency model where replicas or services converge to a consistent state after a bounded delay rather than instantaneously.
- **Schema contract** — the durable agreement represented by the schema and its events, which outlives the code that produces or consumes them and must be evolved with backward compatibility.
- **Backward compatibility** — evolving a schema or event such that existing consumers continue to work correctly without modification, achieved by adding rather than repurposing fields.
- **Event versioning** — assigning explicit version identifiers to event shapes so that producers and consumers can evolve independently through breaking changes.
- **ACID** — atomicity, consistency, isolation, durability; the guarantees a local database transaction provides.
- **Aggregate** — a cluster of data that changes together, shares one consistency requirement, and is owned by one local transaction.
- **Aggregate boundary** — the line separating what belongs inside one aggregate from what belongs in a separate aggregate (and therefore a separate service or transaction).

---

## Going Deeper

**Read:**
- The original paper describing the saga pattern (Hector Garcia-Molina and Kenneth Salem, 1987, "Sagas") — not for the formalism, but for the clarity with which it frames long-running transactions and compensation.
- Pat Helland's "Life beyond Distributed Transactions: an Apostate's Opinion" — a durable argument for why embracing the limits of distributed atomicity leads to better designs.
- The microservices patterns catalog (Chris Richardson's work) covers orchestration sagas, choreography sagas, and the transactional outbox in concrete implementation detail.

**Practice:**
- Take a single multi-step operation in a system you own or know well — checkout, user registration, a subscription workflow — and write its full consistency dossier using the template above. Do not skip the compensation column. If you find a step with no writable compensation, that discovery is more valuable than the entire rest of the exercise.
- Deliberately break a consumer's idempotency in a test environment and replay a message ten times. Count the duplicate effects. Then add a dedup table and replay again. Observe the difference not as an abstraction but as a measurable outcome.
- Write an outbox table and a polling relay from scratch, even if your production system uses a library. Understanding the relay loop — query unpublished rows, publish, mark sent, handle publish failure — removes the mystery from the pattern and makes you a sharper evaluator of the libraries that implement it.

**Bridge to the capstone synthesis:**
Rung 10 is the capstone of the ladder because it is where every prior rung converges. The entity-relationship modeling of Rung 1 defines what data the outbox carries. The normalization principles of Rung 2 tell you why the outbox table's design is simple — one event, one row, one fact. The access-pattern thinking of Rung 3 explains why the relay queries `WHERE published_at IS NULL` rather than scanning the full table. The denormalization reasoning of Rung 4 is present in every event payload — a snapshot of data that would otherwise require joining across service boundaries. The aggregate-boundary discipline of Rung 5 tells you where one saga step ends and the next begins. The temporal modeling of Rung 6 is exactly what the outbox's `created_at` and `published_at` columns represent. The transaction and isolation understanding of Rung 8 is what lets you reason about why the dedup table write must be in the same transaction as the domain write. The expand-contract migration discipline of Rung 9 is exactly what backward-compatible event versioning looks like in practice.

A master data modeler does not apply these principles in sequence. They see a new multi-service operation and all of the above arrives simultaneously: the aggregate boundaries, the saga shape, the outbox, the idempotency design, the consistency contract, and the versioning rule. The schema that results is not clever. It is clear. It is the kind of schema that the next team — the ones who will inherit this system when you are gone — will be able to read, understand, and extend without a rewrite.

That is what it means for the schema to be the contract that outlives everything.
