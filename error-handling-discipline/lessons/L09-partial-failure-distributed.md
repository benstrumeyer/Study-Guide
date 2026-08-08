# L09 — Partial Failure in a Distributed World

One-line: Across network calls and queues, "it failed" isn't binary — design for partial failure, poison messages, and compensating actions instead of pretending transactions are atomic.

## Intuition

Every lesson before this one lived inside a single process. A function called another function, an error came back up the stack, you caught it or you didn't. That world has a comforting property: if the call stack unwinds, everything before it can be assumed to still be true. Memory is memory. If step 3 throws, steps 1 and 2 are still valid state sitting right there in RAM, and you can decide what to do about them with full information.

Distributed systems throw that comfort away. The moment a workflow crosses a network call, a queue, or a second service, "it failed" stops being a boolean. A payment call can fail because the card was declined (you know this, cleanly), or because the request never arrived (you don't know this), or because the request arrived, the charge succeeded, and the *response* got lost on the way back (you very much don't know this, and if you retry, you double-charge someone). The single most dangerous sentence in distributed systems is "let's wrap it in a transaction." You can't. There is no database that spans your service, the payment processor, the shipping carrier's API, and a queue broker. The ACID guarantees you lean on inside one process do not exist across process boundaries, and the failure site can't even always tell you whether the far side's state changed.

So the job changes. Instead of asking "did this succeed or fail," you have to ask "what state is the *world* in right now, across every system involved, and what does it cost to reconcile that state if any one piece didn't finish?" That's what this lesson is about: sagas (multi-step workflows with an undo path per step), poison messages (the one malformed request that can wedge an entire queue forever), and idempotency (the property that makes "just retry it" a safe answer instead of a dangerous one). These three ideas are really one idea wearing different hats: assume every step can fail independently of every other step, and design the compensation before you need it, not after an incident forces you to invent one at 2am.

## What's actually happening

**The CAP-adjacent truth nobody puts on the diagram.** A distributed workflow — order placed → payment charged → inventory reserved → shipment created — is a sequence of independent state transitions, each owned by a different system, connected by network calls that can fail in four distinct ways, not one:

1. **The request never left.** Client-side failure before the wire. Safe to retry — nothing happened on the far side.
2. **The request never arrived.** Network partition, DNS failure, timeout before the server received bytes. Safe to retry.
3. **The request arrived and was processed, but the response was lost.** The far side did the work. Retrying without idempotency protection means doing the work *again*.
4. **The request arrived and is *still being processed*** when your timeout fires. You genuinely do not know the outcome yet.

From the caller's point of view, cases 2, 3, and 4 are indistinguishable — they all look like "the call timed out." This is the core fact that the rest of this lesson exists to handle. You cannot fix it by trying harder to detect which case you're in; you fix it by designing every step so that the *action of retrying* is always safe regardless of which case actually occurred. That's idempotency, and it's not optional decoration — it's the load-bearing property that makes retries possible at all.

**Sagas: giving up atomicity on purpose.** A saga is a sequence of local transactions, each with a matching **compensating action** that semantically undoes it if a later step fails. It's not a rollback in the database sense — you can't un-charge a credit card by reversing a log entry, you have to issue a *refund*, which is a new, forward-moving action, not a reversal. That distinction matters: compensations are business operations, not database operations. "Cancel the shipment" and "release the inventory reservation" and "refund the payment" are all new events, and they might themselves fail, need retrying, or need a human.

Two ways to coordinate a saga:

- **Orchestration** — a central coordinator (an "order saga" service or workflow engine) calls each step in order and explicitly invokes the corresponding compensation if a later step fails. Easy to reason about, easy to see the whole workflow in one place, but the orchestrator is now a thing that itself can crash mid-workflow (so it needs to persist its own progress).
- **Choreography** — each service reacts to events from the previous one and emits its own event on completion or failure; there's no central brain. Scales better organizationally (no one team owns the god-service) but the failure paths become implicit — you have to read five services' event handlers to reconstruct "what happens if payment fails," instead of reading one saga definition.

Neither is "correct" — orchestration is usually right for workflows with a clear owner and a bounded number of steps (order checkout); choreography is usually right for loosely coupled domains where many independent consumers react to the same event (inventory, analytics, notifications all listening to `OrderPlaced`).

**Poison messages: the one message that never dies.** In a queue-based system, a "poison message" is a message that a consumer can never successfully process — malformed payload, a bug that null-refs on this specific shape of data, a reference to an entity that was deleted before the message was picked up. Without a plan, poison messages do one of two bad things: they get retried forever (burning CPU, spamming logs, sometimes taking down the consumer with them via crash-loop), or the naive retry-then-requeue-at-the-front logic **head-of-line blocks** — the poison message sits at the front of the queue, every message behind it waits, and your entire pipeline stalls on one bad record from three days ago. The fix is a **dead-letter queue (DLQ)**: after N delivery attempts, move the message to a separate queue/topic for inspection, and let the main queue keep flowing. The DLQ is not a graveyard — it needs an owner, an alert, and a runbook, or it's just where failures go to be silently ignored, which is L07's "swallowed error" problem wearing a queue costume.

**Idempotency: what makes retry safe.** An operation is idempotent if calling it N times has the same effect as calling it once. `SET status = 'shipped'` is idempotent. `balance += 10` is not — do it twice and you've credited someone twice. The standard mechanism is an **idempotency key**: the caller generates a unique key per logical operation (not per HTTP request — per *intent*, e.g., "this exact checkout attempt"), and the server stores a record of "I've seen this key, here's what I did, here's the result" so that a retry with the same key returns the cached result instead of redoing the work. Stripe, for example, requires an `Idempotency-Key` header on payment creation for exactly this reason — you're allowed to retry a network failure without fear of double-charging, as long as you reuse the key.

```typescript
// Server-side idempotency check in front of a non-idempotent write.
async function chargeCard(orderId: string, amount: number) {
  const existing = await idempotencyStore.get(orderId);
  if (existing) return existing.result; // replay cached result, don't recharge

  const result = await paymentGateway.charge(amount, { idempotencyKey: orderId });
  await idempotencyStore.set(orderId, result);
  return result;
}
```

## The workflow

Use this sequence whenever you're designing (or retrofitting) a multi-step process that crosses service or network boundaries.

1. **Draw the steps as a chain, not a function call.** List each state transition in the workflow and which system owns it. Order → Payment → Inventory → Fulfillment. Each arrow is a network hop, and each hop can independently fail.

2. **For every step, ask: is this operation idempotent as written?** If a retry after a timeout would double-execute it (double-charge, double-ship, double-decrement), it isn't. Fix it before anything else — add an idempotency key, use a conditional write (`UPDATE ... WHERE status = 'pending'`), or make the operation naturally idempotent (`SET`, not `+=`).

3. **For every step, define the compensating action.** What forward-moving business operation semantically undoes this step if a *later* step fails? Payment charged, inventory failed to reserve → refund the payment. Inventory reserved, fulfillment failed to create the shipment → release the inventory hold. Write these down even for steps that "almost never fail" — almost never is where 3am incidents live.

4. **Decide orchestration vs. choreography for this workflow**, and write down who owns the saga state. If orchestration, where does saga progress get persisted so a crashed orchestrator can resume instead of losing track mid-flight? If choreography, which event is the source of truth for "this step happened," and can a consumer replay it safely?

5. **Classify every failure at every step as retryable or terminal**, and for retryable ones, define the retry policy: backoff schedule, max attempts, and what happens after max attempts is exhausted (this is where DLQ / poison-message handling plugs in).

6. **For every queue consumer, define the DLQ path explicitly.** After N failed delivery attempts, where does the message go, who is alerted, and what's the runbook for triaging it (replay after fix / discard / manual resolution)?

7. **Produce the failure-mode map** (the artifact) — every partial-failure state the workflow can land in, and the compensation or dead-letter path for each one. This is the thing that turns "we'll figure it out if it happens" into "here's exactly what happens."

## Produce the artifact

**The artifact: a failure-mode map for one real multi-step distributed workflow.** Below is a worked example for `order → payment → inventory → fulfillment`. Build the same table for a workflow in your own system — the shape transfers directly.

**Step 1 — the happy path, annotated with what "done" means at each hop:**

```
OrderPlaced (order-service, DB write, idempotent by order_id)
    -> ChargePayment (payment-service, external call to processor)
        -> ReserveInventory (inventory-service, DB write)
            -> CreateShipment (fulfillment-service, external call to carrier)
                -> OrderComplete
```

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service
    participant I as Inventory Service
    O->>P: ChargePayment(order_id)
    P-->>O: charge succeeded
    O->>I: ReserveInventory(order_id)
    I-->>O: out of stock
    O->>P: RefundPayment(order_id)
    P-->>O: refund issued
    Note over O: order marked cancelled_oos
```
*Compensating action for failure state F4 — payment already succeeded, so undoing it means a refund, not a rollback.*

**Step 2 — the failure-mode map.** Every row is a state the world can actually be in, not a step in the happy path.

| # | Failure state | What actually happened | Retryable? | Compensation / path |
|---|---|---|---|---|
| F1 | Order write times out | Client doesn't know if order row was created | Yes — idempotent by client-generated `order_id` | Retry `CREATE ORDER` with same `order_id`; server upserts, no duplicate |
| F2 | Payment call times out (case 3/4 above) | Charge may or may not have gone through | Yes — but only with idempotency key | Retry `ChargePayment` with same `idempotency_key = order_id`; processor returns cached result if already charged |
| F3 | Payment declined | Charge definitively failed, card rejected | No — terminal, not a transient fault | Mark order `payment_failed`; no compensation needed, nothing downstream happened yet |
| F4 | Payment succeeded, inventory reservation fails (out of stock) | Money taken, item unavailable | No (inventory step) | **Compensating action:** issue refund via `RefundPayment(order_id)`; mark order `cancelled_oos`; notify customer |
| F5 | Payment succeeded, inventory reserved, fulfillment call times out | Shipment creation status unknown to us | Yes — with idempotency key | Retry `CreateShipment` with same key; carrier API returns existing shipment if already created |
| F6 | Payment succeeded, inventory reserved, fulfillment terminally fails (carrier rejects address) | Two prior steps succeeded, no shipment exists | No | **Compensating actions, in order:** `ReleaseInventory(order_id)`, `RefundPayment(order_id)`; mark order `cancelled_fulfillment_failed` |
| F7 | `InventoryReserved` event published but consumer (fulfillment) never receives it | Choreography gap — event lost or consumer down | N/A — detection problem, not retry | Timeout watchdog: if no `ShipmentCreated` within SLA of `InventoryReserved`, alert + replay event from log |
| F8 | Refund compensation (F4/F6) itself fails | We now owe money back and don't know it failed | Yes, with backoff | Refund job goes to its own retry queue; after 3 attempts, DLQ + page on-call — this is a "money is stuck" incident, not a shrug |
| F9 | Malformed `OrderPlaced` event reaches payment consumer (schema drift, bad deploy) | Consumer throws on every delivery attempt — poison message | No — will never succeed as-is | After 5 delivery attempts, move to `orders-dlq`; alert triggers; on-call inspects payload, fixes bug or manually resolves, replays from DLQ |
| F10 | Orchestrator process crashes mid-saga (between F2 success and F5 dispatch) | Saga state exists but no one is driving it forward | Yes, once orchestrator resumes | Saga state persisted to DB per step; orchestrator restart scans for in-flight sagas past their step timeout and resumes from last completed step |

**Step 3 — call out the two rows that separate a working design from a plausible-looking one:** F8 and F10. Almost every team designs the happy-path compensations (F4, F6). Almost none design what happens when the *compensation itself* fails, or when the thing coordinating the whole saga dies mid-flight. Those two gaps are where real incidents live — "we refunded twice" or "the order sat in `payment_processing` for six days because the orchestrator pod restarted and nothing noticed." A failure-mode map that only covers the forward path is half a map.

**Step 4 — attach the DLQ runbook** for F9 as a short addendum: what the on-call engineer actually does when they open the dead-letter queue (inspect payload → classify: bug vs. bad data vs. stale reference → fix or discard → replay or manually close). Without this, the DLQ becomes exactly the kind of silent graveyard L07 warns about — errors that go somewhere instead of nowhere, but still get ignored.

## Pitfalls

- **Treating a timeout as a definitive failure.** A timeout means "I don't know," not "it didn't happen." Retrying a non-idempotent operation after a timeout is how double-charges and duplicate shipments happen. Assume the far side might have succeeded until proven otherwise.
- **Writing compensations as database rollbacks instead of business operations.** You can't `ROLLBACK` a charge that already hit a customer's card. The compensation for "charged the card" is "issue a refund" — a new, auditable, forward-moving action, not an attempt to pretend the charge never happened.
- **No idempotency key, "but our retries are rare so it's fine."** Retries aren't rare in production — they're the normal response to normal network jitter, load balancer failover, and pod restarts. Idempotency isn't a defense against a rare edge case; it's a defense against Tuesday.
- **Poison messages retried forever with no DLQ.** Without a max-attempts-then-dead-letter path, one malformed message either loops forever burning resources or blocks every message behind it in an ordered queue. Every consumer needs a DLQ path from day one, not added after the first incident.
- **A DLQ with no owner or alert.** A dead-letter queue nobody watches is a silent-failure graveyard — you've moved the swallowed error from the app logs to a queue, which is not the same as fixing it. The DLQ needs: an alert on non-empty, an owner, and a documented triage runbook.
- **Assuming the saga orchestrator itself is infallible.** If the orchestrator persists nothing and crashes between steps, the saga is now stuck with no record of what completed. Persist saga progress at every step transition so a restarted orchestrator can resume, not restart from zero (which risks re-running non-idempotent steps) or abandon (which leaves the workflow half-done forever).
- **Confusing "eventually consistent" with "eventually correct."** A choreographed saga where a downstream consumer never receives an event will sit in an inconsistent state *forever* unless something is watching for it — there's no free lunch where the system self-heals just because you used events. You need explicit reconciliation: timeout watchdogs, periodic consistency-check jobs, or event replay from a durable log.
- **Testing only the happy path and the "and then it fails immediately" path.** The hard bugs live in F5-style states — step 2 of 3 succeeded, step 3 timed out, and now you're retrying into ambiguity. Chaos-test by killing the process or network mid-step, not just before the first call.
- **Ordering compensations wrong.** Compensations often have to run in reverse order of the original steps (undo fulfillment reservation before releasing inventory before refunding payment) because later steps may depend on earlier ones still being "held." Get the compensation order backwards and you can release inventory back to the pool while a shipment is still technically pending against it.

## Terms used

- **Saga** — a sequence of local transactions across services, each with a defined compensating action, used in place of a distributed transaction that can't exist.
- **Compensating action** — a forward-moving business operation (refund, cancel, release) that semantically undoes an earlier saga step; not a database rollback.
- **Orchestration** — a central coordinator explicitly sequences saga steps and invokes compensations.
- **Choreography** — services react to each other's events with no central coordinator; the workflow emerges from independent event handlers.
- **Poison message** — a queue message that a consumer can never successfully process, regardless of retry count, due to malformed data or a code path it always fails.
- **Dead-letter queue (DLQ)** — a separate queue/topic that messages are moved to after exceeding max delivery attempts, so they stop blocking the main queue and can be triaged separately.
- **Idempotency** — the property that performing an operation N times has the same effect as performing it once; the precondition for safe retries.
- **Idempotency key** — a unique identifier per logical operation (client-generated, tied to intent) that a server uses to detect and short-circuit duplicate retries.
- **Partial failure** — a state where some but not all steps of a multi-step distributed workflow have completed, as opposed to the single-process assumption that failure means "nothing after this point happened."
- **Head-of-line blocking** — when a stuck message at the front of an ordered queue prevents all messages behind it from being processed.
- **Reconciliation** — a background process that detects and corrects drift between systems that should agree but may have diverged due to lost events or partial failures.

## Going deeper

- ../distributed-systems/_index.md — the underlying theory (partitions, consensus, consistency models) that makes partial failure inevitable rather than a bug to be engineered away.
- ../message-queues/_index.md — queue semantics (at-least-once vs. exactly-once delivery, visibility timeouts, ordering guarantees) that underpin the DLQ and poison-message mechanics in this lesson.
- ../microservices/_index.md — service boundary design; where you draw the lines determines how many network hops a workflow crosses and therefore how many partial-failure states it has.
- ../sre-reliability-engineering/_index.md and ../incident-response/_index.md — what happens when a saga does get stuck in production: detection, on-call response, and postmortem practice for the F8/F10-style incidents in this lesson.
- ../slos-and-alerting/_index.md — how to instrument DLQ depth, saga-stuck duration, and compensation failure rate as first-class SLIs, not just app error rates.
- ./L08-containing-blast-radius.md — bulkheads, circuit breakers, and timeout budgets that decide *when* a step gives up and hands off to the compensation path described here.
- ./L07-no-error-dies-silently.md — the same "no silent graveyard" principle applied to DLQs: a dead-letter queue with no owner is a swallowed error wearing a different hat.
- ./L10-architect-org-standard.md — where saga patterns, idempotency-key conventions, and DLQ runbooks graduate from one team's discipline into an org-wide standard every service is expected to follow.
