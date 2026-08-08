# Lesson 8 — The Dual-Write Problem and Distributed Data Consistency

> **The order that vanished**: A customer was charged, the payment service wrote its success to the database, and then the process crashed before it could publish the "payment succeeded" event — so inventory was never reserved, the warehouse never picked the item, and the customer waited forever for a shipment that wasn't coming.

**Tier:** Advanced  ·  **Lesson handle:** For one multi-service operation: a saga diagram (each local transaction + compensating action, choreography vs orchestration with reason), the dual-write point marked with its outbox solution, each consumer's idempotency dedup key, and one ordering assumption to avoid.

---

## Intuition

Imagine you owe your landlord rent. You sit down at the kitchen table, write a check, put it in an envelope, and update your personal ledger to show the payment made. These are two separate physical acts — writing the check and writing in the ledger. If you seal the envelope and drop it in the mailbox, then come back inside and update your ledger, you have a window. A small window, but a real one: you could drop dead of a heart attack between the mailbox and the kitchen. The envelope is in the mail. Your ledger says you haven't paid. Now your estate is in trouble.

The right procedure is: update the ledger first, then mail the check. Or mail the check first, then update the ledger. But either way, if you die between the two acts, one record lies. The only way to make this truly atomic is to have a single act that does both — a notary who simultaneously stamps the ledger and hands the envelope to the mail carrier. In the physical world that's impractical. In software we have to engineer that notary ourselves.

This is the dual-write problem in its barest form. In a microservice system, the "ledger" is your database and the "mail" is the message broker. Writing to both as two separate operations with no atomicity guarantee between them is the original sin of distributed consistency. Nearly every data corruption bug in a distributed system — the ghost order, the double charge, the inventory count that drifts negative over weeks — traces back to an unaddressed dual write somewhere in the call graph.

This lesson is about naming the problem precisely, understanding why the obvious fixes don't work, and learning the patterns that actually solve it: the transactional outbox, the saga, and idempotent consumers.

---

## What's Actually Happening

### The Dual-Write Problem, Stated Precisely

Your `OrderService` processes a new order. It needs to do two things:

1. Write a row to the `orders` table (state change).
2. Publish an `OrderPlaced` event to the message broker so `InventoryService` and `ShippingService` know to act.

These are two separate operations against two separate systems. There is no transaction that spans both. You will do them in sequence, and a crash can happen between them.

**Case A — DB write succeeds, publish fails:**
The order exists in the database. No event was ever published. Downstream services have no idea the order happened. The customer was charged (the payment step came first). Nothing ships. This is the silent corruption: the data says "order exists" but the system's behavior says "order never happened."

**Case B — Publish succeeds, DB write fails:**
The event is in the broker. Downstream services start acting on it — reserving inventory, scheduling a courier. But the order row never got committed. Now you have ghost activity: work is being done for an order that, from the database's perspective, doesn't exist. Compensating for this is far harder than Case A.

Both cases are real. The broker is not your database. You cannot wrap a `BEGIN TRANSACTION … COMMIT` around a database write and a broker publish. The broker has its own durability model, its own network path, its own failure modes. The two systems are fundamentally separate, and you cannot get atomicity across them for free.

### Why the Obvious Fixes Don't Work

**"Just publish first, then write the DB."**
This makes Case B (ghost events) the failure mode instead of Case A. You've just swapped which direction the inconsistency goes. Neither direction is safe.

**"Use a distributed transaction / two-phase commit."**
Two-phase commit (2PC) is the classical answer to cross-system atomicity. A coordinator sends a "prepare" message to both participants, waits for both to say "ready," and then sends "commit." If either says "no" or times out, the coordinator sends "abort."

2PC sounds appealing until you face reality: it requires both systems to implement the protocol (many message brokers don't), it introduces a blocking protocol where a coordinator crash leaves all participants in doubt indefinitely, it dramatically reduces throughput because participants hold locks during the prepare phase, and it creates a new single point of failure — the coordinator. In practice, distributed transactions across a database and a message broker are infeasible with most modern broker implementations, and even where technically possible, the operational cost is severe enough that teams almost universally avoid them.

**"Use a try-catch: if the publish fails, roll back the DB write."**
This handles the application-crash case only if the publish fails cleanly and synchronously with an exception. It does not handle the cases where the publish appears to succeed but the broker drops the message (network partition, broker crash after receiving but before persisting), or where the process dies after the DB commit but before the publish call is even issued. You're handling a subset of failures, which is more dangerous than handling none — it gives false confidence.

### The Transactional Outbox Pattern

The transactional outbox is the practical, well-established solution to the dual-write problem. The insight is elegant: instead of writing to two separate systems, write everything to one system — your database — and let a reliable relay publish the event afterward.

Here is the pattern:

1. In the same local database transaction that writes your state change, also write a row to an `outbox` table. The row contains the event payload, the destination topic, a timestamp, and a "published" flag (initially false).
2. Commit the transaction. Now both the state change and the outbox row either exist together or neither does. The event's existence is conditional on the state change — they are atomic with respect to each other.
3. A separate relay process (a background thread, a sidecar, a CDC pipeline) reads unprocessed rows from the outbox table and publishes them to the broker. Once published, the row is marked as processed (or deleted).

The critical property: **the event exists if and only if the state change exists**, because they were written in the same transaction. A crash between step 2 and step 3 is survivable — the outbox row is still there when the relay restarts. It will be published eventually. There is no window where the DB has committed but the event is silently lost.

```mermaid
sequenceDiagram
    participant App as OrderService
    participant DB as Orders DB
    participant Relay as Outbox Relay
    participant Bus as EventBus
    App->>DB: BEGIN transaction
    App->>DB: INSERT INTO orders
    App->>DB: INSERT INTO outbox, event=OrderPlaced
    App->>DB: COMMIT
    Relay->>DB: Poll outbox WHERE published_at IS NULL
    DB-->>Relay: OrderPlaced row
    Relay->>Bus: Publish OrderPlaced
    Relay->>DB: UPDATE outbox SET published_at=now
```
*The order row and the outbox row commit atomically — the event's existence is never in doubt, only its delivery timing.*

The relay introduces a new concern: it delivers the event at-least-once (more on this shortly), not exactly-once. The relay might publish an event, crash before marking it as processed, and publish it again on restart. Consumers must handle this. But at-least-once is far better than the alternative of maybe-never-once.

**Outbox table shape (qualitative):**

```
outbox
------
id            UUID, primary key
aggregate_id  the ID of the entity this event is about
event_type    e.g. "OrderPlaced", "PaymentCaptured"
payload       the full event body, serialized (JSON, Avro, etc.)
created_at    timestamp
published_at  nullable timestamp; null means not yet relayed
```

The relay queries for rows where `published_at IS NULL`, ordered by `created_at`, publishes them in order, and sets `published_at` on success. The table grows; you'll want a cleanup job to archive or delete old rows. But the correctness guarantee is rock-solid.

```sql
CREATE TABLE outbox (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  aggregate_id  UUID NOT NULL,
  event_type    TEXT NOT NULL,
  payload       JSONB NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at  TIMESTAMPTZ
);
```

### Change Data Capture as a Relay

One variant: instead of a polling relay that queries the outbox table, use **change data capture (CDC)**. CDC reads the database's replication log (the write-ahead log in Postgres, the binlog in MySQL) and turns every committed row change into a stream of events. A CDC tool watches the outbox table and publishes each new row as an event.

CDC has the advantage that it reacts immediately to committed changes without polling overhead, and it operates at the storage layer, meaning it cannot miss a committed write. The tradeoff is operational complexity: you need to run and manage the CDC tool, and you need access to the replication log.

For most teams, a simple polling relay is the right starting point. CDC is the upgrade when polling latency (the delay before the relay picks up new rows) becomes unacceptable or when the polling load on the database is a concern.

### A Quick Spectrum

It's worth naming the full range of approaches so you can calibrate where you are:

- **Naive dual write** — write DB, then publish, hope for the best. Works until it doesn't. The failure mode is silent corruption.
- **Transactional outbox (polling relay)** — correct, operational, the mainstream solution for most teams.
- **Transactional outbox + CDC** — lower latency, higher operational cost.
- **Event sourcing** — instead of storing state and emitting events, the event log IS the source of truth; state is derived by replaying events. This eliminates the dual-write problem at its root because there is only one system to write to. It also introduces significant complexity in queries, snapshots, and schema evolution. Mention it as an option; don't reach for it unless the event log itself is a domain requirement.

### Sagas: Multi-Step Consistency Without Distributed Transactions

The transactional outbox solves the dual-write problem for a single service emitting a single event. But many business operations span multiple services, each of which needs to do its own local state change. Consider placing an order:

1. `PaymentService` captures payment.
2. `InventoryService` reserves the items.
3. `ShippingService` schedules a courier.

All three steps must succeed, or the whole operation must be rolled back. A customer shouldn't be charged if inventory is unavailable. A reservation shouldn't be held if the courier can't be scheduled.

You cannot wrap all three in a distributed transaction. The answer is the **saga**: a sequence of local transactions, where each step also defines a **compensating transaction** that undoes its work if a later step fails.

The saga does not give you atomicity in the traditional sense. It gives you eventual consistency: either all steps succeed, or the system works backward through the compensations until it reaches a known consistent state. There may be a period during execution where some steps have committed and others haven't — the system is mid-flight, and you have to accept that.

Compensating transactions must be designed carefully:
- A payment capture is reversed by a refund.
- An inventory reservation is reversed by a release.
- A courier scheduling is reversed by a cancellation.

Crucially, compensations are not rollbacks in the database sense — they are new forward-moving transactions that undo the semantic effect of the original step. The original row was committed; the compensation adds a new row or updates a field. This means compensations can also fail, which is a problem we'll return to in the Pitfalls section.

### Choreography vs Orchestration

There are two architectural styles for executing a saga, and they represent a genuine design tradeoff, not one obviously superior to the other.

**Choreography** is the decentralized style. Each service listens for events and reacts by doing its local transaction and emitting its own event. There is no central coordinator. The saga emerges from the chain of reactions:

```
OrderService publishes OrderPlaced
  → InventoryService listens, reserves items, publishes InventoryReserved
    → ShippingService listens, schedules courier, publishes CourierScheduled
      → OrderService listens, marks order confirmed
```

On failure, services emit failure events and other services listen for them to trigger compensations:

```
InventoryService can't reserve → publishes InventoryReservationFailed
  → OrderService listens, issues refund, publishes OrderCancelled
```

Choreography keeps services loosely coupled — no service knows about the others directly, only about the events they emit. It scales well and has no central point of failure.

The cost: the saga's logic is distributed across all the participants. To understand the full flow, you have to read multiple services. When something goes wrong, tracing what happened requires correlating events across all of them. As the number of participants grows, choreography becomes genuinely difficult to reason about. Adding a new step means deciding which service publishes the new event and which new service listens — changes ripple in non-obvious ways.

**Orchestration** is the centralized style. A dedicated `OrderSaga` coordinator (sometimes called an orchestrator or process manager) explicitly drives each step. It knows the full sequence, calls each service, waits for a response, and decides what to do next.

```
OrderSaga:
  1. Call PaymentService.capture() → success
  2. Call InventoryService.reserve() → success
  3. Call ShippingService.schedule() → failure
  4. Call InventoryService.release()  ← compensation
  5. Call PaymentService.refund()     ← compensation
  6. Mark order failed
```

The orchestrator is a new component you have to build and operate. It is a single place where all the saga logic lives — which means it's easy to read and understand, and also means it can become a bottleneck or a point of coupling if every cross-service operation funnels through it.

**How to choose:** Use choreography when the number of participants is small (two or three), the flow is linear with obvious reactions, and loose coupling is the top priority. Use orchestration when the saga has complex branching logic, more than three or four participants, or when visibility into the saga's current state is a business requirement (the coordinator is a natural place to persist saga state). Many mature systems use orchestration for their most critical flows because the observability gain justifies the added component.

### At-Least-Once Delivery and Idempotent Consumers

The transactional outbox relay delivers messages at-least-once. The broker itself typically guarantees at-least-once. In practice, no general-purpose distributed messaging system can guarantee exactly-once delivery end-to-end — the reasons are rooted in the Two Generals problem and the impossibility of knowing whether a sent message was received without a round-trip acknowledgment that can itself be lost.

**At-least-once means: every consumer must be idempotent.**

An idempotent consumer is one where processing the same message twice produces the same result as processing it once. For a read operation this is trivially true. For a write operation it requires explicit design.

The standard mechanism is a **dedup key** (also called an idempotency key): a unique identifier carried in the event that the consumer records when it processes the message. Before processing, the consumer checks whether it has already seen this dedup key. If yes, it skips processing and acknowledges the message. If no, it processes and records the key.

The dedup key should be stable and meaningful: the event ID is the most common choice. For financial operations, the original transaction ID is preferable, because it ties the idempotency directly to the business operation rather than to the message infrastructure.

Where to store the seen-key record: in the same database as the consumer's state, in the same transaction as the state change. This gives you the same atomicity guarantee as the outbox: either both the state change and the dedup-key record were committed, or neither was. You can't process a message, crash, restart, and process it again — the dedup key is already there.

### Message Ordering: Reason About It Explicitly

Most message queues and event streams give you some ordering guarantees, but they are narrower than you might assume. An ordered queue delivers messages in the order they were enqueued, but only if there is a single consumer. With multiple consumers reading in parallel, messages from the same producer can be processed out of order. A partitioned event stream (such as Kafka-style systems) gives you ordering within a partition, but messages from different partitions can interleave.

The rule: **never assume global ordering unless you have specifically engineered for it and understand the cost.** Most systems assume per-entity ordering (events for a given order ID arrive in order) and achieve this by routing events for the same entity to the same partition (using the entity ID as the partition key). Even then, replayed messages during failure recovery can arrive out of order relative to live messages.

An ordering assumption to watch for in the artifact for this lesson: assuming that `InventoryReserved` always arrives at `ShippingService` before `OrderCancelled`. In a system under stress, with retries and dead-letter queues, a cancellation event published later might be processed before the reservation event was retried. Idempotency and explicit state machines on the consumer side are the defenses.

---

## The Workflow (Copy This)

Use this procedure for every multi-service write in your system.

**Step 1 — Map the operation.**
Draw every service involved in the operation. List the state change each service must make. This is your saga map in draft form.

**Step 2 — Find every dual-write point.**
For each service, ask: "After this service commits its local DB write, does it need to publish a message?" Every yes is a dual-write point. Mark them.

**Step 3 — Apply the outbox to each dual-write point.**
For each marked point, add an `outbox` table (or confirm one already exists) in that service's database. Document that the event write goes inside the same transaction as the state change. Document that a relay is responsible for publishing and marking rows.

**Step 4 — Model the saga.**
List each step in the operation as a local transaction:
- Service name
- The action (what state it changes)
- The compensating action (how to undo this step if a later step fails)

Order the steps so that cheaper-to-compensate actions come first (reversing a reservation is cheaper than reversing a completed payment — though often payment must come first for business reasons; document the constraint explicitly).

**Step 5 — Choose choreography or orchestration.**
Apply the heuristic: three or fewer participants in a linear flow → choreography. Complex branching or more participants → orchestration. Document your reason.

If choreography: draw the event-reaction graph. Confirm that every failure path has a corresponding failure event and a listener that triggers the compensation.

If orchestration: name the coordinator. List its steps and decision points. Define where saga state is persisted.

**Step 6 — Assign dedup keys to every consumer.**
For each consumer in the saga, define:
- What is the dedup key? (Usually: the event ID, or the business transaction ID.)
- Where is it stored? (The consumer's own database, same transaction as state change.)
- What does the consumer do on duplicate? (Log and acknowledge; do not reprocess.)

**Step 7 — State one ordering assumption and refute it.**
Identify one place in your design where you might be implicitly assuming events arrive in a particular order. Name the assumption. Then describe what breaks if that order is violated. Then add the defense (idempotent state machine, check-before-act logic, explicit version field on the entity).

**Step 8 — Walk the failure paths.**
For the saga as a whole, trace three scenarios:
- Happy path: all steps succeed.
- Failure at step N: compensations for steps 1 through N-1 fire; final state is consistent.
- Compensation itself fails: what is the retry strategy? Is there a dead-letter process? Is there a human-review queue?

---

## Produce the Artifact

Below is the template artifact for Rung 8. Fill in one multi-service operation from your system (or a realistic hypothetical). The example uses "Place Order" across three services.

```
=============================================================
SAGA + OUTBOX ARTIFACT — [Operation Name]
=============================================================

SERVICES INVOLVED
-----------------
1. OrderService
2. PaymentService
3. InventoryService
4. ShippingService

-----------------------------------------------------------------
SAGA STEPS & COMPENSATIONS
-----------------------------------------------------------------
Step | Service           | Local Transaction           | Compensating Transaction
-----|-------------------|-----------------------------|---------------------------
  1  | OrderService      | Create order (PENDING)      | Mark order CANCELLED
  2  | PaymentService    | Capture payment             | Issue refund
  3  | InventoryService  | Reserve items               | Release reservation
  4  | ShippingService   | Schedule courier            | Cancel courier booking
  5  | OrderService      | Mark order CONFIRMED        | (terminal success; no undo)

Compensation order on failure at step N: reverse steps N-1 down to 1.
-----------------------------------------------------------------

DUAL-WRITE POINTS & OUTBOX SOLUTION
-------------------------------------
Step 2 — PaymentService
  Dual-write: writes payment row to DB AND publishes PaymentCaptured event.
  Solution: PaymentCaptured is written to payment_service.outbox in the same
            transaction as the payment row. Relay publishes asynchronously.

Step 3 — InventoryService
  Dual-write: writes reservation row AND publishes InventoryReserved event.
  Solution: InventoryReserved written to inventory_service.outbox in the same
            transaction as the reservation row.

Step 4 — ShippingService
  Dual-write: writes booking row AND publishes CourierScheduled event.
  Solution: CourierScheduled written to shipping_service.outbox in the same
            transaction as the booking row.

-----------------------------------------------------------------
ORCHESTRATION vs CHOREOGRAPHY
-----------------------------------------------------------------
Choice: ORCHESTRATION
Reason: Four participants, branching failure paths (shipping failure requires
        both inventory and payment compensations), and business requirement
        to expose current saga state to customer support tooling.
        A choreography graph with four participants and four failure events
        would be difficult to audit and extend.

Coordinator: OrderSaga (owned by OrderService)
Saga state table: order_sagas (order_id, current_step, status, updated_at)

-----------------------------------------------------------------
CONSUMER IDEMPOTENCY DEDUP KEYS
-----------------------------------------------------------------
Consumer                 | Dedup Key           | Storage Location
-------------------------|---------------------|-------------------------------
PaymentService           | event.id (UUID)     | payments.processed_event_ids
                         |                     | (same tx as payment row)
InventoryService         | event.id (UUID)     | inventory.processed_event_ids
                         |                     | (same tx as reservation row)
ShippingService          | event.id (UUID)     | shipping.processed_event_ids
                         |                     | (same tx as booking row)
OrderService (saga cb)   | event.id (UUID)     | order_sagas.processed_events
                         |                     | (same tx as saga state update)

On duplicate: log at DEBUG level, acknowledge message, return without processing.

-----------------------------------------------------------------
ORDERING ASSUMPTION TO AVOID
-----------------------------------------------------------------
Assumption: InventoryReserved always arrives at ShippingService before
            any OrderCancelled event for the same order.

Why it can break: Under retry load, InventoryReserved may be retried from
                  the dead-letter queue after a cancellation already
                  propagated. ShippingService could re-reserve for a
                  cancelled order.

Defense: ShippingService checks current order status before acting.
         If order status is CANCELLED, acknowledge and discard.
         Use optimistic concurrency (version field) on reservation rows.

=============================================================
```

---

## Pitfalls

**Pitfall 1: Naive dual write hidden behind a try-catch**
The tell: Code that reads `save(entity); try { broker.publish(event); } catch (e) { log.error(e); }`. The catch logs and moves on. The exception is swallowed. The event is silently lost. This is arguably worse than crashing — it creates invisible corruption with no alert.
Fix: Remove the try-catch around the publish. Use the transactional outbox. The relay handles retries; the application code should not.

**Pitfall 2: Missing compensating transactions**
The tell: A saga diagram where some steps say "N/A" or "manual intervention" for their compensation. This is design debt that will become an incident. "Manual intervention" means a human stays up at 2am fixing corrupted state.
Fix: Every step that changes state must have a compensation defined before the saga ships. If a compensation is genuinely impossible (a step that cannot be undone), it must be explicitly noted and the saga must be designed to prevent that step from being reached if any downstream step might fail — usually by reordering steps so irreversible ones come last.

**Pitfall 3: Assuming exactly-once delivery**
The tell: Consumer code that processes an event and writes to the DB without checking for duplicates, justified by "our broker guarantees exactly-once." Exactly-once is either not actually guaranteed (most broker documentation qualifies this heavily) or requires a specific semantic that was not configured.
Fix: Treat every consumer as if it will receive duplicates. Add dedup key tracking. Run a load test that deliberately delivers each message twice and verify idempotency. The cost of adding dedup is low; the cost of a double-charge or double-shipment is high.

**Pitfall 4: Non-idempotent compensations**
The tell: A compensation (e.g., a refund) that is not itself idempotent. If the compensation is retried (because the first attempt timed out or the relay redelivered), the customer gets two refunds.
Fix: Apply the same dedup-key pattern to compensation events. The refund consumer checks whether a refund for this transaction ID has already been issued before issuing another.

**Pitfall 5: Choreography that becomes untraceable**
The tell: A saga with five or more participants in choreography style, where understanding what triggered a given state requires reading five service codebases and correlating events by correlation ID across logs. Debugging a production incident requires a whiteboard session to reconstruct the sequence.
Fix: Recognize when choreography has outgrown its design point. Move to orchestration for complex flows. At minimum, add a correlation ID to every event that traces back to the originating saga instance, and invest in distributed tracing (the subject of Rung 9) early enough that you can see the full saga in one view before something breaks.

**Pitfall 6: Compensations that can themselves fail — and no fallback**
The tell: A saga that triggers a compensation, the compensation network-times-out, the saga marks itself as "rolled back," but the compensation never actually committed. The system believes it's in a clean state when it isn't.
Fix: Compensations must be retried with the same at-least-once reliability as forward steps — which means they also need outbox rows or equivalent durability. Model compensation failures explicitly: retries with backoff, escalation to a dead-letter saga queue, and a human-review process for cases that cannot be resolved automatically. The saga is not done until compensation is confirmed committed, not just issued.

---

## Terms Used

- **Dual-write problem**: The situation where a service must write to its database and publish a message to a broker as two separate operations, with no atomicity guarantee between them; a crash between the two operations leaves the two systems inconsistent.

- **Transactional outbox**: A pattern that solves the dual-write problem by writing the event payload to an `outbox` table in the same local database transaction as the state change; a relay process reads the outbox and publishes events to the broker, guaranteeing that an event exists if and only if the state change was committed.

- **Change data capture (CDC)**: A technique that reads a database's replication log to detect committed changes in real time and stream them as events; used as a relay mechanism for the transactional outbox to reduce polling latency.

- **Saga**: A pattern for maintaining consistency across multiple services without a distributed transaction; implemented as a sequence of local transactions, each paired with a compensating transaction that semantically undoes the step if a later step fails.

- **Compensating transaction**: A forward-moving transaction (not a database rollback) that undoes the semantic effect of a previously committed local transaction within a saga; for example, issuing a refund to compensate a captured payment.

- **Choreography**: A saga execution style in which each service reacts to events published by other services; there is no central coordinator, and the saga's logic is distributed across all participants.

- **Orchestration**: A saga execution style in which a central coordinator (orchestrator or process manager) explicitly drives each step of the saga, decides what to do based on responses, and triggers compensations on failure.

- **Distributed transaction**: A transaction that spans multiple independent systems (e.g., a database and a message broker); requires a protocol such as two-phase commit (2PC) to coordinate atomicity across participants.

- **Two-phase commit (2PC)**: A distributed transaction protocol in which a coordinator sends a "prepare" message to all participants, waits for acknowledgment, and then sends "commit" or "abort"; in practice rarely used in microservice architectures due to blocking behavior, coordinator-crash risk, and lack of broker support.

- **At-least-once delivery**: A message delivery guarantee in which the broker ensures every message is delivered to a consumer at least one time, but may deliver it more than once; the standard guarantee for most message queues and event streams.

- **At-most-once delivery**: A delivery guarantee in which a message is delivered zero or one times; no retry on failure, so messages can be lost; appropriate only for non-critical, high-volume telemetry.

- **Exactly-once delivery**: A delivery guarantee in which a message is processed exactly one time; difficult or impossible to achieve end-to-end in a general distributed system; what most teams actually need is at-least-once delivery combined with idempotent consumers.

- **Idempotency**: The property of an operation that can be applied multiple times with the same result as applying it once; a prerequisite for safely handling at-least-once message delivery.

- **Idempotency key**: A unique identifier (also called a dedup key) carried in a message that the consumer records after processing; used to detect and skip duplicate messages.

- **Message ordering**: The guarantee that messages are delivered in the order they were produced; typically provided within a partition or queue, but not guaranteed globally across partitions or under failure-and-retry conditions; must be reasoned about explicitly, not assumed.

- **Event sourcing**: An architectural pattern in which the event log itself is the source of truth for an entity's state; current state is derived by replaying events; eliminates the dual-write problem by making the event log the single system of record, at the cost of increased query complexity.

- **Eventual consistency**: A consistency model in which, given no new updates, all replicas or dependent services will converge to the same value over time; the consistency model sagas operate under.

---

## Going Deeper

**Read:**
- Pat Helland's essay "Life Beyond Distributed Transactions" (ACM Queue) is the foundational argument for why 2PC is infeasible at scale and why compensations are the practical alternative. Reading it will reframe how you think about consistency.
- The original "Sagas" paper by Garcia-Molina and Salem (1987) is short and readable; understanding the original formulation clarifies why compensations are not rollbacks.
- Bernd Ruecker's work on process managers and workflow engines (search for his writing on saga orchestration) is the practical guide to building orchestrated sagas in production.

**Practice:**
- Take one real multi-service write in a system you work on (or can imagine). Fill out the saga artifact template from this lesson completely, including compensations for every step. Walk a colleague through the failure-at-each-step scenarios and verify they agree the compensations land in a consistent state.
- Add a dedup key check to one existing consumer in your system. Measure how often (if ever) it fires. This will tell you whether duplicates are a theoretical concern or an active reality in your infrastructure.
- Implement a minimal transactional outbox by hand: a single table, a polling loop that publishes and marks rows, and a test that kills the process between DB commit and publish — then verifies the event is eventually delivered.

**Bridge to Rung 9 — Observability:**
You have now designed systems where a single business operation — one customer placing one order — creates a chain of events flowing through four services, each with its own database, its own saga steps, its own compensations. When something goes wrong in production, you get a support ticket: "Order 8472 never arrived." To diagnose it, you need to answer: Which saga step failed? Was it a compensation that didn't fire, or one that fired twice? Did the relay publish the event? Did the consumer process it idempotently or skip it incorrectly?

Without structured observability, you answer these questions by `grep`-ing logs across four services and trying to reconstruct the timeline in your head. With distributed tracing, a correlation ID that flows through every event, and the RED metrics on each service, you see the full saga in one view — the slow hop, the failed step, the retry that became a duplicate. Rung 9 is about building that view: traces, metrics, logs, and the health signals that tell you which service is the cause and which are the victims.
