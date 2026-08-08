# Lesson 7 — Domain Events & Decoupling the Seams

> **The notice on the board**: Past-tense domain events let bounded contexts react to each other without synchronous coupling; once an event crosses a context boundary it becomes a versioned integration contract, and idempotency plus the outbox pattern handle duplicate delivery and the dual-write trap.

**Tier:** Advanced  ·  **Lesson handle:** A cross-context event-driven interaction design: a past-tense event with a stable payload contract, the aggregate that emits it in one transaction, an idempotent downstream handler, and the dual-write risk addressed by the outbox pattern.

---

## Intuition

Picture a medium-sized office building that does not have email. When something important happens — a new client signs a contract — the person who handled the signing walks physically to the billing department and tells them. Then to shipping. Then to analytics. Then to legal. Each department stops what it is doing, listens, asks its questions, and the messenger waits. The whole chain is synchronous. If billing is in a meeting, the messenger waits outside the door. If shipping's floor is evacuated for a fire drill, the message never gets through that afternoon. The fate of every downstream concern is lashed to the moment of the event itself.

Now picture the same building with a cork board mounted in the lobby. When the contract is signed, the person who handled it writes a short notice — "Contract #4471 was signed with Acme Corp at 2:14 PM" — pins it to the board, and goes back to work. Billing comes by at their own pace and reads it. Shipping reads it. Analytics reads it. Each department consults the notice and does whatever it needs to do, completely independently. If billing is in a meeting, they read the board when they come out. If shipping is evacuated, the notice is still there when they return. The originating person's job ended the moment the pin went in.

That notice is a domain event. The cork board is your message broker or event store. The departments are bounded contexts. The originating person is the aggregate that owns the fact.

This analogy carries further than it might seem. Notice that the sign says "Contract #4471 **was signed**" — past tense, accomplished fact — not "Sign Contract #4471," which would be a command. The event records history; it does not issue orders. Notice also that the sign gives just enough information for any interested party to act without needing to stop and interrogate the originating person: a contract number, a timestamp, a counterparty name. It does not paste the entire contents of every related file cabinet onto the board. And notice that the board is public: anyone can subscribe by walking past. No one department needs to know which other departments care.

Where the analogy will need to stretch is at the seam between internal notes and public broadcasts. Within your own floor, you might scribble a quick sticky note with internal shorthand your team understands. That is the in-process domain event, fine to change whenever your team needs. The moment you pin something to the lobby board that the whole building reads, you have implicitly committed to a format that other departments depend on. Changing the format without warning would break their workflows. That is the integration event, a versioned contract.

---

## What's actually happening

### Domain events are records of facts, not triggers for commands

A domain event answers the question: "What just happened that the business cares about?" The naming convention — past tense, noun phrase — is not aesthetic decoration. It enforces a conceptual discipline. `OrderPlaced`, `PaymentCaptured`, `ShipmentDispatched`, `InventoryReserved`, `CustomerAccountClosed`. Each name announces a completed fact. The system records that it happened; what any observer does with that fact is entirely the observer's concern.

Compare this to a command, which requests that something happen: `PlaceOrder`, `CapturePayment`, `DispatchShipment`. Commands can be refused. Events cannot be un-happened. This is not just a naming pedantry. When you name an event in the imperative, you begin designing for a single expected consumer who is supposed to "do the thing." You start building the coupling back in. When you name in the past tense, you acknowledge that the thing is done, and that any number of parties can react in any number of ways, none of which the originating context needs to know about.

An event typically carries a small, stable payload. At minimum it carries the identity of the aggregate involved, a timestamp, and whatever attributes the observing contexts need to do their jobs without having to call back and ask. A `PaymentCaptured` event might carry the order ID, the payment reference, the amount, and the currency. It does not need to carry the customer's full profile, the full order line items, or anything else that the downstream contexts could look up themselves if needed. Lean payloads are easier to version and harder to accidentally break.

```json
{
  "eventId": "8f14e...c2b1",
  "type": "PaymentCaptured.v1",
  "occurredAt": "2026-08-07T14:02:11Z",
  "orderId": "ORD-88213",
  "paymentReference": "ch_3P9x2Y",
  "amount": 4899,
  "currency": "USD"
}
```
*A lean, versioned payload — enough for any subscriber to act, nothing that ties them to `Order`'s internal shape.*

### The boundary between a domain event and an integration event

Inside a single bounded context, a domain event can be anything you want it to be. You might fire an in-process event that triggers side effects within the same transaction or within the same process. If you decide to rename `OrderPlaced` to `OrderCreated` internally because your ubiquitous language evolved, you do a refactor across the context's code and you are done. Nobody else was watching.

The moment that event escapes the context boundary — published to a broker, dropped into a queue, written to an event store that another context reads — it becomes a versioned integration contract. You have made an implicit promise about the shape of that message to every subscriber. Breaking that shape, even in ways that feel minor (renaming a field, changing a data type, removing an attribute that someone downstream depended on), will silently break downstream handlers. The breakage may not surface immediately; it may surface at 2 AM when a downstream consumer tries to deserialize an event shape it has never seen.

This asymmetry demands two habits. First, distinguish the two in code and in your architecture: an event that is truly integration-facing deserves a different namespace, a different serialization layer, and explicit versioning from day one. Second, treat integration events with at least as much stability discipline as you would treat a public REST API. Additive changes (adding optional fields) are safe. Non-additive changes (removing fields, changing types, tightening semantics) require a migration strategy: versioned event names (`OrderPlaced.v2`), a transition period where both versions are published, and an explicit sunset.

### Events respect aggregate boundaries

Recall from Rung 4 that an aggregate is a transactional consistency boundary. One business transaction mutates one aggregate and commits atomically. Domain events fit into that model at the seam: the aggregate mutates its state and, within that same transaction, records that an event occurred. From outside the aggregate, the world is told: "this thing happened." What happens next — in other aggregates, in other contexts — happens eventually, not immediately.

This is the concrete manifestation of eventual consistency at the inter-context scale. A customer places an order. The `Order` aggregate in the Sales context is created and an `OrderPlaced` event is emitted. The Inventory context, upon receiving that event, updates its own `StockReservation` aggregate. The Billing context updates its `Invoice` aggregate. These are separate transactions, in separate contexts, possibly on separate services with separate databases. For a brief period — typically measured in milliseconds, but theoretically longer if a consumer is slow — the system is in an intermediate state: an order exists but no stock reservation has been made yet. The business has accepted this as a reasonable tradeoff. The key question every event-driven design must answer is: what are the business consequences of that intermediate state, and are they acceptable?

Sometimes the answer is "no, this particular interaction cannot be eventually consistent." You need to know immediately whether the stock reservation succeeded before confirming the order to the customer. That is a signal to use a synchronous interaction — a direct call from Sales to Inventory, or a synchronous request/response via some form of API — not an event. Forcing every interaction into the event model because events feel modern is exactly the wrong move. Rung 7's core judgment is choosing correctly between these two modes per interaction, not defaulting to one.

### The hard parts: duplicate delivery, ordering, and the dual-write trap

The moment you publish events asynchronously, you face a set of problems that synchronous systems do not have.

**Duplicate delivery** is the most common. Most practical message brokers — queues, event streaming platforms — operate on an at-least-once delivery guarantee. This means they will deliver your event at least once, but they may deliver it more than once. Network failures, broker restarts, consumer crashes mid-processing: all of these can result in the same event being replayed. If your handler simply executes its side effects every time it processes a message, you will apply the same charge twice, create duplicate shipments, or send duplicate emails. The solution is to design handlers to be idempotent: processing the same event a second time produces the same outcome as processing it the first time. A common approach is to record the event's unique identifier in a processed-events table; before processing, check whether this ID has already been seen, and skip if so. Another approach is to design the handler's effect to be naturally idempotent — an upsert rather than an insert, a state-machine transition that is a no-op if the state is already correct.

**Ordering** is harder. Some brokers guarantee ordering within a partition; many do not guarantee it across partitions. An event that your system produces in a logical sequence may arrive at a consumer in a different order. A `ShipmentDispatched` event might arrive before the `OrderPlaced` event that preceded it. Robust designs either select a broker and configuration that guarantees the ordering they need, or they design handlers to cope with out-of-order delivery — typically by writing to an idempotent state machine that can accept events in any order and converge correctly.

**The dual-write trap** is the least obvious problem and the most dangerous. Consider the sequence: your service processes a request, updates its database, then publishes an event to a broker. These are two separate writes to two separate systems. If the database write succeeds but the broker publish fails — a network timeout, a broker restart — you have committed state that no downstream consumer will ever learn about. The event is silently lost. Conversely, if you try to publish first and then write to the database, the event may be consumed by downstream contexts before your own state is persisted. Either way, you have a consistency gap that will be very difficult to detect and very confusing to debug.

### The outbox pattern: closing the dual-write gap

The outbox pattern solves the dual-write problem by eliminating it structurally. Instead of writing to the database and publishing to the broker as two separate operations, you write to the database and write the event to an outbox table in the same database, in the same transaction. These two writes are atomically consistent — if the database transaction commits, both the state change and the event record exist; if it rolls back, neither does.

A separate process — a relay, a background worker, a database change-data-capture pipeline — reads from the outbox table and publishes to the broker. This relay operates independently of the business transaction. If the broker is temporarily unavailable, the relay retries. If the relay crashes, it restarts from the last unpublished event. The outbox row is marked or deleted once the broker confirms receipt.

The consequence is that delivery becomes at-least-once (the relay might publish an event, crash before marking it done, and publish it again on restart), which brings you back to requiring idempotent handlers. Idempotency is not optional in this architecture; it is the unavoidable price of reliable delivery without distributed transactions.

The outbox pattern adds operational complexity: you need the relay process, you need the outbox table in your schema, and your database must support transactional writes. But for any context where a lost event causes a real business problem, this complexity is the correct price to pay.

```mermaid
sequenceDiagram
    participant Order as Order aggregate
    participant DB as Orders DB (outbox table)
    participant Relay as Outbox relay
    participant Broker as Message broker
    participant Inv as Inventory handler

    Order->>DB: commit state change and outbox row, same transaction
    Relay->>DB: poll for unpublished rows
    Relay->>Broker: publish OrderPlaced.v1
    Broker->>Inv: deliver OrderPlaced.v1
    Inv->>Inv: check event ID against processed-events table
    Inv->>Inv: skip if already seen, else apply and record ID
```
*State change and event write are atomic in one transaction; delivery downstream is at-least-once, so the handler dedupes by event ID.*

### The spectrum: synchronous request/response versus asynchronous events

These two integration modes are not opposites with events winning and synchronous calls losing. They are different tools with different tradeoffs.

Synchronous request/response creates temporal coupling: both caller and callee must be available at the same moment. If the downstream service is slow, the caller is slow. If the downstream service is down, the caller fails. But synchronous calls are simple to reason about: the result comes back immediately, errors surface in the call stack, and you do not need to think about idempotency or message brokers. For interactions where the caller needs the result before it can proceed — looking up the current price before displaying a quote, checking stock availability before confirming an order — synchronous is often the right choice.

Asynchronous events decouple availability: the publisher finishes its transaction and moves on regardless of whether any consumer is ready. Consumers process at their own pace. A slow or failed consumer does not affect the publisher. But the tradeoff is real: the system's state is temporarily inconsistent across contexts, errors surface in a different execution context (possibly hours later), and reasoning about the overall flow requires understanding an asynchronous graph of interactions rather than a linear call chain.

The decision for each interaction should be driven by two questions. First: does the caller need the result before it can proceed? If yes, synchronous is often cleaner. Second: can the business tolerate the intermediate inconsistency that async implies? If no, synchronous or a saga with compensating transactions is required. Defaulting to async because it sounds like better architecture without answering these questions produces systems that are harder to debug and offer no real isolation benefit.

### Event-driven theater: the antipattern that looks like decoupling

There is a failure mode worth naming explicitly because it is both common and seductive. You introduce a message queue between two services. You congratulate yourself on decoupling them. But the producer blocks, synchronously waiting for the consumer to finish, or the consumer cannot do its job without a piece of data that it still fetches synchronously from the producer. Or there is a business process invariant that requires the two services to be at the same state at all times, which means every event failure triggers an immediate compensating call. You have added the latency and operational complexity of a message broker without removing any of the coupling.

This is event-driven theater. The queue is a prop. The real dependency is hidden behind it, and now it is harder to see, harder to trace, and harder to debug. A queue is not a decoupling mechanism. A true domain event decouples because the emitting context genuinely does not care what happens downstream — it has published a fact about itself and its job is done. If the publishing context must wait for confirmation, must compensate on consumer failure, or must guarantee that consumer state matches its own, the dependency exists regardless of whether there is a queue in the middle.

---

## The workflow (copy this)

Follow these steps each time you design a cross-context event-driven interaction.

1. **Identify the fact.** Ask: "What just happened in this context that another context would need to know about?" The answer should be a completed business fact, not a technical side-effect. "An order was placed" — yes. "The database was written" — no.

2. **Name it in the past tense.** Write the event name as a noun phrase describing an accomplished fact: `OrderPlaced`, `PaymentCaptured`, `ShipmentDispatched`. If your instinct is to use an imperative verb, you are naming a command, not an event. Rethink.

3. **Define the stable payload.** List the attributes any subscriber needs to act without calling back to the emitting context. Lean toward minimal — include the aggregate's identity, a timestamp, and whatever is necessary and sufficient. If downstream contexts need additional data, let them fetch it (pull model) or include it in the payload (push model), but make the choice deliberately. This payload is your published contract.

4. **Identify the owning aggregate and the transaction.** Confirm that the event can be emitted within the same transaction that mutates the owning aggregate. If emitting the event requires reading from a second aggregate or a second database, you have a boundary problem to resolve first.

5. **Design the outbox.** Decide whether a lost event is acceptable. For most inter-context integrations, it is not. If a lost event would cause a real business inconsistency, implement the outbox pattern: add an outbox table to the aggregate's database, write event rows in the same transaction as the state change, and design a relay process.

6. **Design idempotent handlers.** For every downstream context that will consume this event, define what the handler does and confirm that it is safe to execute twice with the same event. Record processed event IDs or design the mutation to be naturally idempotent.

7. **Draw the integration boundary.** Confirm that this is genuinely an integration event crossing a context boundary, not an in-process side-effect that does not need the full machinery. If it is crossing a boundary, assign it a version number from the start.

8. **Validate the coupling assumption.** Ask: "Does the emitting context need to know whether any consumer succeeded?" If yes, the interaction is synchronous at heart and an event is the wrong tool. Resolve the coupling or accept synchronous integration for this seam.

---

## Produce the artifact

Your deliverable for this lesson is a cross-context event interaction design document. Fill out one of these for each event-driven seam you design.

```
## Event Interaction Design: [EventName]

### Fact statement
[Plain English: what happened, from whose perspective, in the emitting context's language]

### Event name
[PastTenseNounPhrase — e.g., OrderPlaced]

### Version
[v1]

### Owning context
[Name of the bounded context that owns and emits this event]

### Emitting aggregate
[The aggregate root that changes state in this transaction]

### Payload fields
| Field         | Type    | Description                              |
|---------------|---------|------------------------------------------|
| eventId       | UUID    | Unique event identifier (for idempotency)|
| occurredAt    | UTC ISO | Timestamp of the fact                    |
| [aggregateId] | UUID    | Identity of the affected aggregate       |
| [field]       | [type]  | [why downstream needs this]              |

### Consuming contexts
| Context       | Handler action                          | Idempotency mechanism                  |
|---------------|-----------------------------------------|----------------------------------------|
| [ContextName] | [what it does on receipt]               | [event-ID dedupe / upsert / state gate]|

### Dual-write risk
[ ] Lost event causes real business inconsistency → outbox pattern required
[ ] Lost event is acceptable → direct publish acceptable

### Outbox design (if required)
- Outbox table: [database / schema / table name]
- Relay mechanism: [polling / CDC / background worker]
- Relay retry behavior: [unlimited with backoff / max N retries]

### Coupling check
- Does emitting context need consumer confirmation? [Yes → reconsider / No → event is appropriate]
- Can the business tolerate intermediate inconsistency? [Yes → proceed / No → synchronous or saga required]

### Versioning contract
- Additive changes (adding optional fields): safe without version bump
- Non-additive changes (removing fields, changing types): requires v[N+1] name, transition period, sunset plan
```

Fill out this document before writing any code. Post it where both the emitting team and the consuming teams can review it. It is a contract negotiation, not an internal design note.

---

## Pitfalls

**Pitfall 1: Imperative event names — the command hiding as an event.**
The tell: your event is named `CreateOrder`, `SendEmail`, `UpdateInventory`, or anything else that reads like an instruction. You have modeled a command dressed in event clothes. Downstream handlers feel like they are "being told what to do" rather than "reacting to what happened." When the semantics of the event need to change, you are changing a command interface, not a fact record, and every consumer breaks.
Fix: rename to the past-tense fact: `OrderCreated`, `EmailSent`, `InventoryUpdated`. Then ask why the emitting context knows or cares what the consumer should do. If it does, the coupling was never removed.

**Pitfall 2: Fat events that carry the whole aggregate.**
The tell: your event payload is a serialized dump of the full aggregate, including every field, every nested object, every relationship. It is convenient to produce — just serialize the aggregate — but every schema change to the aggregate now breaks every consumer of the event. Consumers depend on implementation details of an aggregate they do not own.
Fix: design the event payload independently of the aggregate's internal structure. Ask what downstream contexts actually need. Extract only those fields. If a consumer genuinely needs the full state, consider whether a pull model (consumer fetches the aggregate on receipt of a notification event) is more stable.

**Pitfall 3: Breaking a published event's schema without a migration strategy.**
The tell: you need to rename a field in an event for clarity, or remove a field you thought nobody used, and you do it in a single deploy. Downstream consumers, who may be owned by a different team or deployed on a different cadence, start silently failing — deserializing null where they expected a value, or crashing on unexpected field names.
Fix: treat integration event schemas with the same stability discipline as public REST APIs. Version event names from the start. For breaking changes, introduce `EventName.v2`, run both versions in parallel during a transition window, and decommission v1 only after all consumers have migrated and confirmed.

**Pitfall 4: Non-idempotent handlers.**
The tell: your handler for `OrderPlaced` inserts a row unconditionally, increments a counter directly, or sends a notification on every execution. When the event is delivered a second time — due to relay retry, broker redelivery, or consumer crash-restart — the handler creates a duplicate row, over-counts, or sends a duplicate email.
Fix: every handler for an integration event must be designed for at-least-once delivery from day one. Record the event's unique ID in a processed-events table and skip execution on re-seen IDs. Or design the handler's mutation to be naturally idempotent: upsert on the primary key, use a state machine that gates on current state, or make the side effect a no-op when applied twice.

**Pitfall 5: Publishing events without an outbox.**
The tell: your service writes to the database in one line, then publishes to the message broker in the next line, with no transactional guarantee linking them. You have a comment saying "this should be fine in practice." Six months later, a production incident reveals that a class of orders silently never had their `OrderPlaced` event published because the broker was briefly unavailable during a deploy.
Fix: if a lost event causes a real business problem, close the dual-write gap with the outbox pattern. Write the event to an outbox table in the same database transaction as the state change. Have a relay process publish from the outbox asynchronously. Accept that this makes delivery at-least-once and ensure your handlers are idempotent.

**Pitfall 6: Event-driven theater hiding a synchronous dependency.**
The tell: you have a message queue between two services, but the producer polls for a reply, or the consumer must call back to the producer to get data it needs, or a business invariant requires both services to be consistent before any user-facing response can be sent. The queue is present but the coupling is intact. You have added latency and operational complexity with no isolation gain.
Fix: remove the queue and make the dependency explicit as a synchronous call — or do the harder work of removing the actual coupling by redesigning the interaction. A queue is not a decoupling mechanism. True event-based decoupling requires that the emitting context genuinely does not need to know whether, when, or how any consumer reacts.

---

## Terms used

- **Domain event** — a record that something meaningful happened in the domain, named in the past tense (e.g., `OrderPlaced`); represents an accomplished fact and may be handled in-process within a single context.

- **Integration event** — the published version of a domain event that crosses a bounded context boundary, making it a versioned contract that must not be broken casually; the integration event's schema is a public API.

- **Past-tense naming** — the convention of naming events as accomplished facts (`PaymentCaptured`) rather than commands (`CapturePayment`); enforces the conceptual distinction that an event records history, not intent.

- **Idempotency** — the property that handling the same event more than once produces the same outcome as handling it once; required whenever a message broker delivers with at-least-once semantics.

- **Duplicate delivery** — the situation where the same event is delivered to a handler more than once; arises from broker retries, consumer crash-restart, or relay retries; mitigated by idempotent handler design.

- **Dual-write problem** — the trap where a state change and its event publication are two separate writes to two separate systems; if one succeeds and the other fails, the system's state and its event log diverge silently.

- **Outbox pattern** — the solution to the dual-write problem: write the event into an outbox table in the same database transaction as the state change, then relay it to the broker asynchronously from the outbox; guarantees that state change and event publication are atomically coupled.

- **Temporal coupling** — the dependency created when one component must be available at the same moment as another; synchronous request/response creates temporal coupling; asynchronous events remove it.

- **Eventual consistency** — the acceptance that state across aggregate or context boundaries becomes consistent after a delay rather than instantly; the price of keeping aggregates small and contexts independent.

- **Aggregate** — the cluster of domain objects treated as a single consistency unit, mutated within one transaction; the source of a domain event's emission.

- **Bounded context** — the explicit boundary within which one model and its language are authoritative; the unit of context ownership across which integration events flow.

- **Outbox relay** — the background process (poll loop, change-data-capture pipeline, or worker) that reads unpublished events from the outbox table and publishes them to the message broker.

- **Event-driven theater** — the anti-pattern where a message queue is introduced between two services that remain tightly coupled, adding operational complexity without removing any real dependency.

- **Versioned event contract** — an integration event with an explicit version designation (`OrderPlaced.v2`); allows non-additive schema changes to be introduced without immediately breaking existing consumers during a migration window.

---

## Going deeper

**Read:** Eric Evans's original DDD book addresses domain events in the context of aggregate design. Vaughn Vernon's *Implementing Domain-Driven Design* dedicates substantial space to domain events and their role in aggregate-to-aggregate communication. The chapter on messaging in *Enterprise Integration Patterns* (Hohpe and Woolf) covers the delivery guarantees, idempotency, and routing concerns that underpin the patterns discussed here.

**Practice:** Take a system you are familiar with and identify one business fact that currently propagates as a synchronous call chain. Write the event interaction design document from the Produce the Artifact section. Ask specifically: is the dual-write risk addressed? Are the handlers idempotent? Is the coupling genuinely removed, or is this theater?

**Try the hard question:** For each integration event in your design, ask: "If this event is delivered twice, what breaks?" If the answer is "something breaks," you do not yet have an idempotent handler. Redesign before wiring up the broker.

**Bridge to Rung 8:** You have now worked through a full suite of tactical building blocks — aggregates, value objects, domain events, context maps, integration patterns. Rung 8 asks the strategic question: where should you spend this rigor? The tactical vocabulary is expensive to apply consistently. A core domain with gnarly invariants earns it. A generic subdomain you could have bought off the shelf probably does not. Strategic DDD is the discipline of allocating modeling investment where it returns the most competitive leverage — and recognizing, honestly, when a transaction script or a simple CRUD service is the right answer.
