# Sagas: Choreography, Orchestration, Compensation
> A saga trades one big transaction for a chain of small ones plus an apology plan — and you must write the apologies before you ship the chain.

**Tier:** 8/10 - Sagas | **Lesson handle:** `sagas-and-compensation`

## Intuition

Rungs 1-7 gave you a correct, durable way to move one fact from one service to another: publish reliably (outbox), deliver at-least-once, handle duplicates (idempotent consumer), tolerate disorder within a key, and sideline the messages that can't be processed (DLQ). That machinery answers "how do I get this one event across safely." It does not answer a different, harder question: what do you do when a single *business* operation — "place this order" — has to touch five services that each own their own data, and partway through, one of them says no?

In a monolith with one database, this is trivial: wrap it in a transaction, and if step 4 fails, the database rolls back steps 1-3 for free. You never think about it. The moment order, payment, inventory, and shipping are separate services with separate databases, that free rollback disappears. There is no ambient mechanism that undoes "reserve inventory" when "charge the card" fails five services later. The classic fix from the single-database world — two-phase commit (2PC), a distributed transaction coordinator that locks every participant until all agree to commit — does exist, but it does not survive contact with real microservices: it requires all participants to be reachable and lock resources for the duration of the vote, which is exactly the kind of tight coupling and availability risk that made you split the monolith into services in the first place. A payment gateway you don't operate isn't going to hold a lock open for your coordinator's convenience.

The saga pattern is the honest replacement. Instead of one atomic transaction spanning five services, you write five separate *local* transactions, each committing immediately in its own service, each one publishing something that triggers the next. If everything succeeds, you're done — no coordinator, no distributed lock. If step 4 fails, there is no rollback to reach for. Instead, you run **compensating transactions** — new, forward-moving operations that semantically undo the effect of the steps that already committed. "Reserve inventory" doesn't get erased; you run "release inventory" as a new fact. This is the trade the handle names: you give up atomicity across the whole operation, and in exchange you must design, build, and test the apology for every step that can fail after an earlier step has already committed.

## What's actually happening

**A saga is a sequence of local transactions, chained by events or commands, where every step that isn't the last one has a compensating counterpart.** Step *N* completes (its own local commit, in its own database), and something — either an event it published or a command it sends — triggers step *N+1*. If step *N+1* fails, the saga runs compensations for steps *N* down through 1, in reverse order, each one a normal local transaction in its own right. Nothing about a saga is "transactional" in the ACID sense across the whole chain — it's a sequence of committed facts plus a plan for what to do if the sequence can't complete.

**Compensation is a new forward action, not a rollback.** This is the single most important mental correction this rung makes. A database rollback erases a change that was never durably visible to anyone else — it's as if it never happened. A compensating transaction runs *after* the original has already committed and, quite possibly, after other services and even humans have already observed and acted on it. "CancelOrder" doesn't make "OrderPlaced" un-happen; it's a new fact that says the order that *did* happen is now cancelled. This matters concretely: if `ReserveInventory` succeeded and the warehouse system already queued a picking task, the compensation `ReleaseInventory` has to reach into a world where that picking task might already be in flight, not into a world where the reservation never existed. Compensations have to be designed against "what has this already caused downstream," not against "what state do I need to restore."

**Choreography: no coordinator, each service reacts to events.** In a choreographed saga, every service subscribes to the events it cares about and publishes the next event when it's done. `OrderService` publishes `OrderPlaced`. `PaymentService` hears it, charges the card, publishes `PaymentCharged` (or `PaymentFailed`). `InventoryService` hears `PaymentCharged`, reserves stock, publishes `InventoryReserved` (or `InventoryReservationFailed`). Every service also has to listen for the failure events of steps *after* its own, so it knows when to compensate. This is maximally decoupled — no service holds a map of the whole saga — but that decoupling has a cost: no single place shows you the saga's shape. To answer "what happens when payment fails," you have to trace subscriptions across every service involved, because the saga's logic is smeared across all of them.

**Orchestration: a central saga orchestrator issues commands and tracks state.** An orchestrator is a dedicated component (often itself durable and event-sourced) that knows the whole saga as an explicit state machine: it sends `ChargeCard` as a command, waits for the reply, then sends `ReserveInventory`, and so on; on failure, it's the orchestrator that decides which compensations to fire and in what order. The saga's logic lives in one readable place. The cost is the opposite of choreography's: the orchestrator becomes a central point that every participant is now coupled to (via commands it must obey), and if you're not careful it accretes business logic that participants should own, turning into a de facto God object.

**The trade is coupling and visibility vs. single-point complexity, and it scales with saga size.** Two or three steps, low branching, few compensations — choreography is often fine and keeps things simple. A saga with many steps, meaningful branching logic ("if premium customer, skip the credit check"), or steps that need to be added/reordered over time tends to become unmanageable as choreography — the mental map lives nowhere. Richardson's guidance (and most practitioners' lived experience) is that orchestration wins as soon as you need to *reason about* the saga as a whole, not just execute its individual steps.

**Not every step is compensatable, and the ones that aren't are called pivot steps.** A pivot step is the point of no return: once it's executed, the saga can no longer be aborted by compensation — it can only be pushed forward to completion or handled by an out-of-band process (a human, a support ticket). "Send email" and "charge a non-refundable fee" are common examples of steps that are hard or impossible to truly undo. The practical rule: order your saga so that the genuinely irreversible steps happen *last*, after every step that could still fail cheaply has already succeeded. Put "charge the customer" near the end, not the beginning, so a late failure that's easy to compensate (e.g., "email confirmation failed to send") never has to un-charge a card, and so the steps most likely to fail (external validations, availability checks) happen before the pivot.

**Saga anomalies come from the fact that intermediate states are visible to everyone, not just the coordinator.** Because each local transaction commits immediately and is visible to concurrent readers/writers before the saga finishes, you can get interleavings that never occur inside a single ACID transaction. Two textbook anomalies: **lost updates**, where a saga reads a value, a concurrent process changes it, and the saga's later compensation overwrites the concurrent change without knowing about it; and **dirty reads**, where another process reads a saga's intermediate, not-yet-final state (e.g., sees `InventoryReserved` and acts on it) right before that saga aborts and compensates, leaving the other process holding a decision based on a fact that's about to be undone. Countermeasures exist but are not free: **semantic locks** (a business-level flag — "this order is PENDING" — that tells other processes to wait or treat the value as provisional, instead of a database row lock); **commutative updates** (design operations so that running them in either order, or running a compensation after a conflicting update, produces a coherent result, e.g. balances expressed as append-only ledger entries rather than a single mutable number); and **re-reads / version checks** (re-fetch and re-validate a value immediately before compensating, instead of trusting the value you captured when the saga started). None of these give you back the isolation a single transaction had for free — they're deliberate, per-step design decisions you make because you already know isolation is gone.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service
    participant I as Inventory Service

    O->>P: ChargeCard (local txn, commits)
    P-->>O: PaymentCharged
    O->>I: ReserveInventory (local txn, commits)
    I-->>O: InventoryReservationFailed
    Note over O,I: pivot not yet reached — compensate backward
    O->>P: RefundCard (compensating txn)
    P-->>O: CardRefunded
    O->>O: mark order Cancelled (local txn)
```
**Orchestrated saga: each box is its own local commit; a failure after step 2 triggers a compensation for step 1, run as a new forward transaction, not a rollback.**

| | Choreography | Orchestration |
|---|---|---|
| Who knows the whole flow | No one — smeared across all services' event subscriptions | One orchestrator — the saga is an explicit state machine |
| Coupling | Services coupled loosely to event *names/schemas* only | Participants coupled to the orchestrator's commands |
| Best for | Few steps, little branching, stable flow | Many steps, branching logic, flow likely to change |
| Failure to trace "what happens if X fails" | Requires tracing subscriptions across services | Read the orchestrator's state machine |
| Risk if misused | Logic hidden, hard to onboard/debug | Orchestrator becomes a God object owning business logic |

> **Common misconception:** "A saga's compensating transactions undo the saga, restoring the system to how it was before the saga started." They don't, and can't. Compensation is a *new* transaction, run after the original already committed and was possibly observed and acted on by others. The end state after a fully-compensated saga is "everything that happened, plus explicit reversals of it" — not "as if nothing happened." Anyone who read the intermediate state before compensation ran already has stale information, and the saga design has to account for that, not pretend it away.

## The workflow (copy this)

When you're handed a multi-service business operation to make correct:

1. **List every local transaction the operation touches**, across every service, in the order they'd naturally execute.
2. **Identify the pivot step** — the first (usually last, by design) step that cannot realistically be compensated. Everything before it must be compensatable; everything after it just has to succeed or be handled out-of-band.
3. **Reorder steps so irreversible/pivot actions happen as late as possible**, after the cheaper, more failure-prone steps have already cleared.
4. **Write a compensating transaction for every step before the pivot.** For each one, ask: what has this step's success already caused downstream that the compensation must account for (not just "what row do I need to change back")?
5. **Choose choreography or orchestration** based on step count and branching complexity — default to choreography for 2-3 linear steps, orchestration once branching or step count grows past what you can hold in your head.
6. **Identify anomaly risk**: which steps' intermediate state could be read or concurrently modified by something outside the saga? For each, pick a countermeasure — semantic lock, commutative design, or re-read/version-check before compensating.
7. **Decide what happens if a compensation itself fails.** (It usually needs the same retry/DLQ treatment as any other message from rung 7 — a compensation is just another local transaction triggered by an event.)

## Produce the artifact

Take a multi-service business operation you know (or design a plausible one — e.g., "book a trip: reserve flight, reserve hotel, charge card, send confirmation"). Write out:

- The ordered list of local transactions, one per service.
- Which step is the pivot, and why you placed it where you did.
- A compensating transaction for every step before the pivot, stated as a forward action ("ReleaseFlightSeat"), not as "rollback X."
- Your choice of choreography or orchestration, with one sentence justifying it against the step-count/branching guidance above.
- One concrete saga anomaly this flow is exposed to (a dirty read or lost update), and which countermeasure (semantic lock, commutative update, or re-read) you'd apply.

## Pitfalls

- **Treating compensation as "undo."** A compensating transaction is a new fact layered on top of history, not an eraser. Design it against what the original step already caused, not against restoring prior state.
- **Putting an irreversible action (charging a non-refundable fee, sending an email) early in the saga**, forcing every later failure to compensate for something that can't truly be compensated.
- **Choosing choreography for a large, branchy saga "because it's simpler,"** then discovering nobody can answer "what happens when step 4 fails" without grepping every service's event handlers.
- **Letting the orchestrator accumulate business logic that belongs in participants**, turning a saga coordinator into a monolith-in-disguise that every service now depends on.
- **Ignoring saga anomalies** — assuming that because each step is a committed local transaction, the saga as a whole has the isolation properties of a single transaction. It doesn't; intermediate states are visible mid-flight.
- **Forgetting that a compensating transaction can itself fail** and needs the same retry/DLQ discipline as any other message — an un-landed compensation leaves the system in a state nobody accounted for.
- **Reaching for 2PC "to make this simpler"** instead of accepting the saga trade — 2PC's availability and coupling cost is usually worse than the complexity of writing compensations, especially once a third-party service (a payment gateway) is a participant you don't control.

## Terms used

- **Saga** — a business operation implemented as a sequence of local transactions, each in its own service, chained by events or commands, with compensating transactions defined for steps that must be undoable.
- **Compensating transaction** — a new, forward-moving transaction that semantically reverses the effect of an earlier committed step; not a rollback.
- **Choreography** — a saga coordination style where each service reacts to events and publishes the next event itself; no central coordinator.
- **Orchestration** — a saga coordination style where a central orchestrator issues commands to participants and tracks the saga's state explicitly.
- **Pivot step** — the step in a saga after which the operation can no longer be aborted by compensation; must proceed to completion or be handled out-of-band.
- **Two-phase commit (2PC)** — a distributed transaction protocol requiring all participants to vote and hold locks until a coordinator commits or aborts; largely avoided in microservices for its coupling and availability cost.
- **Semantic lock** — a business-level flag (e.g., an order status of "PENDING") used to signal that a value is provisional, standing in for a database row lock that spans a saga's lifetime.
- **Commutative update** — an operation designed so its effect is the same regardless of the order it's applied relative to other updates or compensations (e.g., append-only ledger entries instead of a mutable running total).
- **Saga anomaly** — an inconsistency (dirty read, lost update) that arises because a saga's intermediate, not-yet-final states are visible to concurrent processes, unlike inside a single ACID transaction.

## Going deeper

- Richardson, *Microservices Patterns* — the primary source for the saga pattern as covered here: choreography vs orchestration, compensating transactions, pivot transactions, and the countermeasures for saga anomalies (semantic locks, commutative updates, re-reads).
- Kleppmann, *Designing Data-Intensive Applications*, ch. 7 and ch. 9 — background on why distributed transactions and 2PC are hard to make both correct and available; useful context for why sagas exist as the practical alternative, even though Kleppmann's own saga coverage is lighter than Richardson's.

## Check yourself

1. Why doesn't 2PC survive contact with real microservices, even though it would give you true cross-service atomicity?
<details><summary>Answer</summary>2PC requires every participant to be reachable and to hold locks on its resources for the duration of the coordinator's vote. That couples every participant's availability to every other's, and to the coordinator — exactly the tight coupling and availability risk that splitting into services was meant to avoid. A third-party service you don't operate (a payment gateway) generally won't support holding a lock open for your vote at all.</details>

2. Why is a compensating transaction not the same thing as a rollback?
<details><summary>Answer</summary>A rollback undoes a change that was never durably visible to anyone else — as if it never happened. A compensating transaction runs after the original step has already committed and possibly been observed or acted on by other services or people, so it's a new forward fact ("CancelOrder") layered on top of history, not an erasure of the original fact ("OrderPlaced").</details>

3. When would you choose orchestration over choreography, and what's the risk of orchestration if you're not careful?
<details><summary>Answer</summary>Choose orchestration when the saga has many steps, meaningful branching logic, or is likely to change over time — you want the whole flow readable in one place rather than smeared across services' event subscriptions. The risk is that the orchestrator accretes business logic that participants should own, becoming a de facto monolith everything else depends on.</details>

4. What is a pivot step, and how should its position in the saga be chosen?
<details><summary>Answer</summary>A pivot step is the point after which the saga can no longer be aborted by compensation — it must complete or be handled out-of-band. It should be placed as late as possible in the sequence, after the cheaper, more failure-prone, easily-compensatable steps have already succeeded, so irreversible actions are the last thing that can fail.</details>

5. Give an example of a saga anomaly and one countermeasure for it.
<details><summary>Answer</summary>A dirty read: another process reads a saga's intermediate state (e.g., "InventoryReserved") and acts on it, right before the saga aborts and compensates — leaving that process holding a decision based on a fact that's about to be undone. A countermeasure is a semantic lock: a business-level flag (e.g., order status "PENDING") that signals to other processes the value is provisional and should be treated with caution or waited on, rather than acted on as final.</details>

## TL;DR

A saga replaces one cross-service atomic transaction (which 2PC can theoretically give you but at an availability and coupling cost that doesn't survive real microservices) with a chain of local transactions, each committing immediately, each triggering the next. When a step fails, you compensate — run new, forward transactions that semantically undo earlier committed steps — never a rollback, because the earlier steps were already real and possibly observed. Choose choreography (each service reacts to events, no coordinator) for small, stable, linear sagas, and orchestration (a central state machine issuing commands) once branching or step count grows past what's readable as scattered event handlers. Order irreversible pivot steps as late as possible, write a compensation for everything before the pivot, and design explicitly against saga anomalies (dirty reads, lost updates) with semantic locks, commutative updates, or re-reads — because a saga never has the isolation a single transaction gave you for free.
