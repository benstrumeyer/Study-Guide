# Distributed Data: CQRS and Saga
> Split reads from writes only when they truly diverge, and run cross-service transactions as local commits with compensations instead of one impossible lock.

**Tier:** 9/10 - Distributed Data | **Lesson handle:** `cqrs-and-saga`

## Intuition

Everything up to this lesson assumed a single database sitting behind your service, and a single transaction that either fully commits or fully rolls back. That assumption is a luxury. It's true inside one service with one schema, and it quietly stops being true the moment you have more than one.

Two separate problems show up as your system grows, and they get conflated constantly even though they're unrelated:

**Problem 1: one model is straining to serve two jobs.** A single "Order" table has to support a fast, form-shaped write ("place this order") and a slow, aggregation-shaped read ("show me this customer's lifetime order history with running totals, filterable six ways, paginated, sorted"). One schema, one set of indexes, one scaling knob — for two workloads that want opposite things. **CQRS** (Command Query Responsibility Segregation) is the answer: stop pretending reads and writes need the same model, and give them separate ones.

- Related to: [Cache-Aside: The Fast Copy](./L05-cache-aside.md) — a read replica optimized for a specific access pattern

**Problem 2: a business operation spans services that each own their own data.** "Place an order" now means: reserve inventory (Inventory service, its own DB), charge the card (Payment service, its own DB), and schedule shipping (Shipping service, its own DB). In a monolith this was one `BEGIN...COMMIT`. Across three services with three databases, there is no single transaction that spans all of them — no ACID lock you can take across a network. **Saga** is the answer: do each step as its own local commit, and if a later step fails, run compensating actions to undo the earlier ones instead of rolling back a lock that never existed.

Both patterns exist because distributed systems took away a tool — the multi-table, cross-service ACID transaction — that used to be free. CQRS and Saga are what you build once that tool is gone. They are not mandatory upgrades; they are the *cost of admission* for splitting a system across service and database boundaries, and you only pay that cost where the split is real.

> **Common misconception:** CQRS means "microservices" or "event sourcing." It doesn't. CQRS is just "the write model and the read model are not required to be the same object." You can do it inside a single service with a single database — one table optimized for writes, one denormalized view (even a SQL view or a second table synced by a trigger) optimized for reads. Event sourcing is a common *companion* to CQRS at scale, not a requirement of it.

## What's actually happening

### CQRS: separating the shape of writing from the shape of reading

In a conventional CRUD service, one model does two jobs:

- **Writes** care about correctness: validation, business invariants, uniqueness, referential integrity. They touch one entity, or a small graph of entities, at a time. They want normalized data so there's exactly one place a fact can live and go stale.
- **Reads** care about shape: joins across many entities, aggregates, sorts, filters, pagination. They want denormalized data so the answer is already assembled and doesn't require joining five tables under load.

Normalized-for-correctness and denormalized-for-speed are opposite goals on the same schema. As a system grows, that tension shows up as: reports that lock the orders table, indexes added for a dashboard that slow down every order-placement write, and a data model nobody can safely change because it serves twelve different read patterns at once.

CQRS splits this into two models:

- The **command side** owns writes. It enforces invariants, stays normalized, and is usually small and boring — this is where the "real" data lives.
- The **query side** owns reads. It's a projection: a copy of the data reshaped for however the read needs to look, updated asynchronously from the command side (often via the same events you'd use for [event-driven architecture](../../event-driven-architecture/_index.md)).

The command side publishes "this changed" events; a projector consumes them and updates one or more read models. Because the read model is a *derived*, disposable copy, you can have several of them — one shaped for a dashboard, one shaped for a search index, one shaped for a mobile summary screen — without touching the write model at all. You can also throw a read model away and rebuild it from the event history, which is a powerful recovery lever event-sourced systems lean on hard.

The tradeoff CQRS buys with real money: **eventual consistency between write and read.** The read model is stale by however long the projection pipeline takes to catch up — milliseconds in a healthy system, longer under load or during an outage. A user who places an order and immediately refreshes their order history may, for a brief window, not see it. That's not a bug; it's the deal you signed up for. If your UI or business logic can't tolerate that window, CQRS is the wrong tool, or you need read-your-writes tricks (route the user's own immediate read back to the command side, or block until the projection confirms) layered on top.

### Saga: transactions without a lock that spans services

A saga replaces one distributed transaction with a sequence of local transactions, each scoped to a single service, each committed independently, with a defined undo (**compensating transaction**) for every step that might need to be reversed if a later step fails.

Two coordination styles:

- **Choreography** — no central coordinator. Each service reacts to events from the previous step and emits its own event when done. `OrderPlaced` → Inventory reserves stock, emits `StockReserved` → Payment charges the card, emits `PaymentCaptured` → Shipping schedules delivery. Simple for a short chain, but the overall flow isn't written down anywhere — you have to read every service's event handlers to reconstruct "what happens when I place an order." Coupling is implicit, via event contracts everyone has to agree on.
- **Orchestration** — a central saga orchestrator explicitly calls each step in order and explicitly triggers compensations on failure. The flow lives in one place, is easy to read and test, but the orchestrator becomes a service that has to know about (and version alongside) every participant, and it's a new component that itself needs to be reliable.

Compensating transactions are not a rollback. There is no undo log spanning services — you write the opposite business action yourself. "Charge card" compensates with "refund card," not "un-charge." "Reserve inventory" compensates with "release inventory." "Send confirmation email" often has no real compensation — you send a follow-up ("that order was actually cancelled") because you cannot un-send an email. This is why saga design is a business-logic exercise, not a plumbing exercise: every step needs someone to answer "what does undoing this actually mean," and some steps genuinely have no clean answer, which limits where they can sit in the sequence (put the hard-to-undo, external-facing steps last).

The other property sagas force on you: every step must be **idempotent**, because retries happen. If the network times out after Payment captured the charge but before it acknowledged, the orchestrator (or the next choreography hop) will retry, and Payment must recognize "I already did this" rather than double-charging. This is the same idempotency discipline from the retry pattern in [The Resilience Quartet](./L04-resilience-quartet.md), now load-bearing across a whole multi-step business transaction instead of one call.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant I as Inventory
    participant P as Payment
    participant S as Shipping

    O->>I: Reserve stock
    I-->>O: Reserved
    O->>P: Charge card
    P-->>O: Failed (card declined)
    O->>I: Compensate: release stock
    I-->>O: Released
    O-->>O: Saga failed, order not placed
```
**A failed step doesn't roll back a lock — it triggers explicit compensations for every step already committed.**

### CQRS and Saga are orthogonal, and often meet in the same system

They solve different problems and neither requires the other, but they compose naturally: a saga orchestrator emits events at each step ("stock reserved," "payment captured," "order shipped"), and those are exactly the events a CQRS read model wants to project into "order status" for the customer to see. That's also why both lean on the same infrastructure as [event-driven architecture](../../event-driven-architecture/_index.md) — an event bus/queue is the substrate both patterns are usually built on.

## The workflow (copy this)

```mermaid
flowchart TD
    A["Reads and writes on one entity: same shape,\nsame scale, same consistency needs?"] -->|yes| B["No CQRS. Single model."]
    A -->|no, they diverge| C["CQRS: separate write model + read projection(s)"]

    D["Does one business operation touch\nmore than one service's data?"] -->|no, one service, one DB| E["Local ACID transaction. No saga."]
    D -->|yes| F["Can every step realistically be undone?"]
    F -->|yes| G["Saga: local commits + compensations.\nChoreography if 2-3 steps, orchestration if more\nor if the flow needs to be visible/testable"]
    F -->|no, e.g. sent an email, called external\nirreversible API| H["Reorder: put irreversible/external\nsteps last, or accept partial failure UX"]
```
**Ask "do reads/writes diverge" and "does one operation span services" separately — they trigger different patterns and are frequently both "no."**

1. **Prove the write/read divergence is real before reaching for CQRS.** Look at actual query patterns against the actual write model. If reads are simple "get by ID" or "list with one filter," you don't have divergence — you have a single model doing one job fine. CQRS is a cost, not a default.
2. **If it's real, start with the smallest version.** A single read-optimized table or materialized view, synced by a trigger or a simple background job, is CQRS. You do not need an event bus, event sourcing, or a separate database engine to get the benefit. Reach for those only when the sync latency or write volume genuinely demands it.
3. **For saga: map the operation as a sequence of local steps, one per service.** Write down, per step, its forward action and its compensating action. If a step has no sane compensation, that's a design finding, not a detail to skip — it constrains where that step can sit in the sequence.
4. **Choose choreography or orchestration by the shape of the flow**, not by default. 2-3 steps, stable, single team owns most of it → choreography is fine. Longer chains, cross-team, or anyone will ever need to ask "what's the current state of this saga" → orchestration, because that question has one obvious owner: the orchestrator's state.
5. **Make every step idempotent before it ships**, the same way you would for any retried call — dedupe keys, "already processed" checks. A saga step will be retried; design for that from day one, not after the double-charge incident.
6. **Decide, explicitly, what "in progress" looks like to the user.** A saga has a state machine — pending, partially complete, compensating, failed, complete — and someone downstream (support, the UI, an admin dashboard) needs to be able to see which state an in-flight order is in. Don't let that state live only in log lines.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> StepsExecuting: saga starts
    StepsExecuting --> Completed: all steps succeed
    StepsExecuting --> Compensating: a step fails
    Compensating --> Compensated: all prior steps undone
    Compensating --> CompensationFailed: an undo itself fails
    Completed --> [*]
    Compensated --> [*]
    CompensationFailed --> [*]: needs manual/ops intervention
```
**A saga is a state machine with a failure branch that itself can fail — that dead-end state needs a human-visible alert, not a silent retry loop.**

## Produce the artifact

Write a one-page **Distributed Data Decision Record** for one real (or realistic) cross-boundary operation in a system you know — order placement, user signup with provisioning, a multi-step checkout, anything that currently is, or one day will be, spread across services or has a read pattern that doesn't match its write pattern. Structure:

1. **The operation.** One sentence: what business event kicks it off.
2. **CQRS check.** Does any part of this operation have a read pattern that structurally diverges from its write pattern (different shape, different scale, different latency tolerance)? If yes, sketch the write model and the read projection(s) as two boxes with an arrow (the sync mechanism) between them. If no, write "no divergence — single model" and move on; don't force it.
3. **Saga check.** Does the operation span more than one service/database? If yes, list every step in order, and for each step: forward action, compensating action, and whether that compensation is a true undo, a partial mitigation ("refund" isn't quite "uncharge" if there were fees), or impossible (mark these explicitly).
4. **Coordination choice.** Choreography or orchestration, with one sentence of why, tied to the step count and who needs visibility into in-flight state.
5. **The failure state nobody wants to think about.** Name the one step whose compensation is weakest or missing, and write one sentence on what happens operationally when that step fails mid-saga (who gets paged, what the customer sees).

This is deliberately short — the value is in step 5, where most teams discover they've never actually decided what happens when the undo doesn't work.

## Pitfalls

- **Reaching for CQRS because it sounds architecturally sophisticated, not because reads and writes actually diverge.** The overwhelming majority of CRUD entities have no divergence. Adding a second model, a sync pipeline, and eventual consistency to a table that gets ten reads and ten writes a day is pure cost with no offsetting benefit — you've added a distributed-systems problem (staleness) to solve a problem you didn't have.
- **Treating "eventual consistency" as a detail instead of a UX decision.** If a user can act on stale read-model data in a way that matters (place a second order because the first didn't show up yet, see an out-of-date balance and make a decision on it), that's a product conversation, not an implementation footnote. Decide, and design for, the staleness window before shipping.
- **Building a saga where a single-service local transaction would do.** If every piece of state the operation touches lives in one database, you have a transaction, not a saga. Sagas exist because a lock across services is impossible — don't manufacture that impossibility by artificially splitting data that didn't need splitting.
- **Skipping the compensating transaction for the "unlikely" step.** The step that fails in production is disproportionately the one nobody wrote a compensation for because "that basically never fails." Every step needs one, even a degraded one (raise a ticket, alert a human) if a true undo isn't possible.
- **Non-idempotent saga steps.** Without a dedupe check, a retried step (from a timeout, a orchestrator restart, an at-least-once queue redelivery) double-executes: double-charges, double-reserves, double-ships. This is the single most common saga bug and the one that costs real money.
- **No visible state machine.** If "what's currently happening with order #4471" can only be answered by grepping logs across four services, you've built a saga without building the operability that makes a saga safe to run. Persist saga state somewhere queryable.
- **Choreography sprawl.** Choreography is clean for 2-3 steps. Past that, the "what happens when I place an order" answer becomes an archaeology exercise across N services' event handlers, and nobody can safely add a step without reading all of them first. That's the signal to refactor to orchestration.
- **CQRS without a rebuild story.** If the read model is a pure derived projection but there's no way to rebuild it from scratch (replay events, re-run the sync), then a bug in the projector permanently corrupts the read side with no recovery path except manual data surgery.

## Terms used

- **CQRS (Command Query Responsibility Segregation)** — splitting the write model (commands, enforces invariants) from the read model (queries, optimized for retrieval), rather than using one model for both.
- **Command side** — the write-optimized model that owns validation and business invariants.
- **Query side / read model / projection** — a derived, denormalized copy of data shaped for a specific read pattern, kept in sync asynchronously from the command side.
- **Eventual consistency** — the read model may briefly lag the write model; correctness arrives, just not instantly.
- **Saga** — a business transaction implemented as a sequence of local transactions across services, each with a defined compensating action.
- **Compensating transaction** — the explicit "undo" business action for a saga step (e.g., refund for charge); not an automatic rollback.
- **Choreography** — saga coordination via each service reacting to the previous service's events, with no central coordinator.
- **Orchestration** — saga coordination via a central component that explicitly calls each step and triggers compensations.
- **Idempotency** — a step produces the same end state whether executed once or multiple times; required for every saga step because retries happen.
- **Event sourcing** — storing state as an append-only log of events rather than current-state rows; a common (not required) companion to CQRS, since it makes rebuilding read projections from history straightforward.

## Going deeper

- Microsoft Azure Architecture Center, "CQRS pattern" — https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs
- Microsoft Azure Architecture Center, "Saga distributed transactions pattern" — https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga
- Chris Richardson, microservices.io, "Pattern: Saga" — https://microservices.io/patterns/data/saga.html
- Chris Richardson, microservices.io, "Pattern: CQRS" — https://microservices.io/patterns/data/cqrs.html
- Martin Fowler, "CQRS" — https://martinfowler.com/bliki/CQRS.html
- Cross-links in this ladder: [The Resilience Quartet](./L04-resilience-quartet.md) (idempotency under retry, same discipline sagas require), [Cache-Aside: The Fast Copy](./L05-cache-aside.md) (a read-optimized copy at smaller scale than a full CQRS split), [event-driven architecture](../../event-driven-architecture/_index.md) (the event bus most CQRS/saga implementations run on)

## Check yourself

1. A service has a `users` table. Writes are simple profile edits; reads are simple "get user by ID." Should you apply CQRS here? Why or why not?
2. In a saga, what's the difference between "roll back" and "compensate," and why does that difference matter for a step like "sent a confirmation SMS"?
3. Why does every saga step need to be idempotent, when a normal single-service transaction doesn't need that same guarantee?
4. You have a 6-step cross-service checkout saga and a support team that constantly gets asked "where's my order stuck." Choreography or orchestration — and why?
5. What's the actual cost CQRS makes you pay in exchange for separately-scaled, separately-shaped reads and writes?

<details>
<summary>Answers</summary>

1. No — reads and writes don't diverge (same shape, same scale, same simple access pattern). A single model is correct; CQRS would add sync complexity and staleness for no benefit.
2. A rollback undoes a transaction automatically via the database's own mechanism, because it never truly committed. A compensation is a new, explicit business action that reverses the *effect* of an already-committed step — and some effects (an SMS already delivered to a phone) can't be reversed at all, only mitigated with a follow-up message.
3. Because network failures and at-least-once delivery mean saga steps get retried, and a saga has no cross-service lock to prevent a retried step from re-executing a side effect (double charge, double reservation). A local transaction inside one database is atomic and doesn't face this — retries there just retry the whole atomic unit safely.
4. Orchestration — past ~3-4 steps, and especially with a support need to query "current state," a central orchestrator with persisted, queryable state answers that question directly. Choreography would require reconstructing state by correlating events across all 6 services.
5. Eventual consistency: the read model can be briefly stale relative to the write model, so a user might not immediately see the effect of their own write reflected in a query against the read side.

</details>

## TL;DR

CQRS and Saga are the two answers to "the single ACID transaction I used to take for granted no longer exists." CQRS applies when reads and writes on a model genuinely want different shapes, different scale, or different consistency — split them into a write-optimized command model and one or more read-optimized projections, and pay for that split with eventual consistency. Saga applies when one business operation spans multiple services' data — replace the impossible cross-service lock with a sequence of local commits plus explicit, business-defined compensating actions for every step, coordinated by choreography (small, simple chains) or orchestration (longer chains, or anyone needs visibility into in-flight state). Neither pattern is a default; both are costs you accept only where the underlying problem — real divergence, real cross-service spread — actually exists.
