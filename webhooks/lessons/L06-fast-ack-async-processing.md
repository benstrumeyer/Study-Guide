# Fast-Ack, Async Processing
> Answer the provider in milliseconds, do the real work later — because the HTTP response and the business logic are not the same commitment.

**Tier:** 6/10 - Fast-Ack, Async Work | **Lesson handle:** `fast-ack-async-processing`

## Intuition

Picture a restaurant host stand. A guest walks in — that's your webhook POST. If the host insists on personally cooking the guest's meal before saying "welcome, I've got you," the line backs up out the door. Everyone waits behind whoever's order is slowest. What a good host does instead: write the name down, say "you're on the list," and walk it back to the kitchen. The guest got their acknowledgment in two seconds. The cooking happens on its own timeline.

Your webhook endpoint is the host stand, not the kitchen. By lesson 5 you can verify a signature, reject replays, and dedupe by event ID — but everything you did was still inside the HTTP request handler, blocking the response. That was fine for learning. It is not fine in production, and the reason isn't about your code being slow — it's about a much darker force under your control by only one lever: the provider's retry-and-timeout policy.

## What's actually happening

Every webhook provider sets a timeout on the delivery request — commonly somewhere in the single-digit seconds, though the exact number varies by provider and isn't something you should hardcode assumptions around. If your endpoint hasn't responded by then, the provider treats the delivery as failed, closes the connection, and — because providers commit to at-least-once delivery — retries it. Now you have two problems stacked on one root cause:

1. **Your handler is slow**, so the provider times out and disconnects before you can send 200.
2. **The provider retries**, so the same event lands on you again while your first attempt might *still be running* — you didn't fail, you just weren't done, but from the provider's perspective a timeout looks identical to a crash.

The fix is a strict separation of concerns: the HTTP handler's only job is to authenticate the request (signature, timestamp, dedupe check from lesson 4-5) and *durably record* that the event arrived. Nothing else. The instant that record is safely written, you return 200 — before a single line of your actual business logic (charging a card, provisioning a resource, sending a notification, updating a downstream system) has executed. A separate process, decoupled from the HTTP request/response cycle entirely, picks the event up off that durable record and does the real work on its own schedule.

This is the classic "fast-ack" pattern, and it splits your webhook consumer into two halves with very different jobs and very different failure tolerances:

| | Ingest handler (sync) | Worker (async) |
|---|---|---|
| Triggered by | Provider's HTTP POST | Polling or subscribing to the queue |
| Must finish in | Milliseconds, well under the provider's timeout | Whatever the actual work takes — seconds, minutes |
| On failure | Provider retries the whole delivery | Your own retry/backoff logic, invisible to the provider |
| Idempotency concern | Duplicate *deliveries* (same event ID sent twice) | Duplicate *processing* (same event picked up twice, or two workers grab it at once) |
| What "done" means | Row exists in durable storage | Business effect has actually happened |

Notice the idempotency concern shows up twice, at two different layers, for two different reasons. Lesson 5 covered deduping the *delivery* — a provider re-POSTing an event you already have a row for. This lesson introduces a second, easily-missed idempotency boundary: deduping the *processing* — a queue redelivering a message to a worker, or two worker instances racing to claim the same row. You need both. Fixing one doesn't fix the other.

Why does the queue redeliver at all, if you already wrote the row durably? Because the hand-off from "row exists" to "row is fully processed" is itself not atomic unless you design it to be. A worker can pick up a job, start executing your business logic, crash halfway through, and never mark the job done. Something has to notice that and try again — which means your worker-side processing needs to be idempotent too, exactly like the provider-side delivery needed to be idempotent in lesson 5. You're applying the same principle at a second layer.

There's a second consequence of decoupling ingest from processing that's easy to gloss over: **you lose ordering guarantees you never actually had, but now you can see it.** When everything happened synchronously in the request handler, events that arrived close together tended to get processed in roughly the order they arrived, purely by accident of network timing — HTTP requests from the same source, over the same connection pool, often complete in submission order. The moment you fan work out to a queue with multiple workers, that accidental ordering evaporates. Worker A might finish event #2 before worker B finishes event #1, especially if #1 does more work. The provider itself may not guarantee ordering across retries — a redelivered event #1 can physically arrive after event #3's first delivery. Async processing doesn't cause this problem so much as it makes visible a problem that was always latent in at-least-once delivery. If your business logic ever assumed "these arrive in order," this is where that assumption breaks loudly instead of quietly.

```mermaid
sequenceDiagram
    participant Provider
    participant Handler as Ingest Handler
    participant Store as Durable Store
    participant Worker
    participant System as Downstream System

    Provider->>Handler: POST /webhook (event)
    Handler->>Handler: verify signature + timestamp
    Handler->>Store: INSERT event (status=pending)
    Store-->>Handler: write confirmed
    Handler-->>Provider: 200 OK (milliseconds)
    Note over Provider,Handler: Provider considers delivery done. No more retries for this event.
    Worker->>Store: claim next pending event
    Store-->>Worker: event row (status=processing)
    Worker->>System: do the actual work
    System-->>Worker: success
    Worker->>Store: mark event status=done
```
**The 200 is a receipt for "I have it durably," not a receipt for "I did it" — those are two separate promises made at two separate times.**

> **Common misconception:** "I returned 200, so I'm safe from retries — I can do the real work now and the provider won't bother me again." The 200 only stops *provider* retries. It does nothing about *your own* infrastructure retrying the job — a worker crash, a queue redelivery, an at-least-once message broker doing exactly what it promises to do. Fast-ack doesn't eliminate retries; it moves them from the provider's clock (seconds, opaque to you) to your own clock (as long as you need, fully visible and controllable by you). You still need idempotent processing on the worker side. The provider's retry problem and your queue's retry problem are two separate problems that happen to look similar.

## The workflow (copy this)

1. **In the HTTP handler, verify and persist — nothing else.** Signature check, timestamp/replay check, dedupe-on-event-ID check (all from lessons 3-5), then a single write of the raw event to durable storage with a status column (`pending`, `processing`, `done`, `failed`). This write must complete before you touch anything downstream.
2. **Return 200 the instant that write is confirmed.** Not before — an unconfirmed write means you told the provider "got it" about something you might not actually have if your process crashes a moment later. Not meaningfully after, either — every extra millisecond in the handler eats into the provider's timeout budget.
3. **Hand off to a queue or a polling worker, decoupled from the request.** This can be as heavy as a message broker (SQS, RabbitMQ, Kafka) or as light as a background job puller that polls the `pending` rows in your own database on an interval — the mechanism matters far less than the decoupling. The handler must not wait on this step.
4. **Worker claims a job atomically.** "Atomically" is the operative word: if two workers can both read `status=pending` and both start processing, you've built a race condition into your own architecture. Use a claim pattern your storage actually supports — an atomic `UPDATE ... SET status='processing' WHERE status='pending' RETURNING *` in a relational database, a visibility timeout in a queue like SQS, a consumer group in Kafka. Whatever you pick, verify it guarantees single-claim semantics, don't assume it.
5. **Worker does the business logic idempotently.** Same discipline as lesson 5's downstream writes: upserts, not blind inserts; conditional updates keyed on state, not "set X"; check-then-skip where a duplicate processing attempt should genuinely be a no-op.
6. **Worker marks the job done — or lets it fail loudly.** On success, flip the status. On failure, do *not* silently retry forever inside the worker itself — that's a job for the retry-budget machinery in lesson 8. For now, just make sure failure is visible: log it, mark the row `failed`, don't swallow the exception and mark it done anyway.
7. **Design every step assuming out-of-order arrival.** Don't let your processing logic depend on "event N always arrives before event N+1." If your business logic needs a strict sequence (e.g., "can't apply a refund before the original charge exists"), that ordering has to be enforced explicitly — by checking the referenced state exists, or by re-queuing an event that arrived too early — not assumed from delivery order.

## Produce the artifact

Build the two-stage pipeline for a single event type (pick something concrete: `order.created`). You want three pieces, kept genuinely separate:

**Ingest handler** — accepts the POST, does lesson 3-5's checks, writes one row to an `events` table (columns roughly: `id`, `event_id`, `payload`, `status`, `received_at`), returns 200. Time this handler under load — it should stay in the low milliseconds even if you artificially slow down the "processing" step elsewhere. That's the proof the decoupling actually worked.

**Worker** — a separate process (a different script, a cron-triggered function, a queue consumer — your choice) that:
- claims one `pending` row atomically,
- sleeps for a few seconds to simulate real work (so you can *see* the decoupling — the handler already returned long before this finishes),
- writes the "business effect" somewhere observable (append to a log file, write to a second table — anything you can inspect),
- marks the row `done`.

**Chaos test** — write a small script that fires the same event at your ingest handler twice in quick succession (simulating a provider retry), and fires two worker instances against the same `pending` row at once (simulating a queue redelivery race). Verify:
- the business effect happened exactly once, not twice,
- both ingest calls got 200,
- only one worker actually did the work; the other either found nothing to claim or found the row already `processing`/`done`.

If your chaos test shows the effect happening twice, you've found exactly the layer-two idempotency gap this lesson is about — go fix the claim step or the business-logic upsert, not the ingest handler (which is likely already correct from lesson 5).

## Pitfalls

- **Doing "just one quick thing" synchronously.** "I'll just validate against the database before acking" or "I'll just send one notification inline" is how fast-ack erodes back into slow-ack. Any I/O beyond the durable write belongs in the worker, no exceptions, no matter how quick it seems today — today's quick call is tomorrow's flaky third-party API with a five-second timeout.
- **Treating the queue hand-off as reliable by default.** If your process crashes between "wrote the row" and "enqueued the job," and your queueing step isn't itself transactional with the write (or isn't recoverable via a poller that just scans for `pending` rows), that event is stuck forever with no one told. Prefer polling your own durable store over a separate enqueue step when you can — it collapses this failure mode because "pending in the table" *is* the queue.
- **Assuming a "claim" is atomic when it isn't.** A `SELECT` followed by an `UPDATE` in two separate statements is not atomic — two workers can both `SELECT` the same pending row before either `UPDATE`s it. Use a single atomic claim statement, or a broker feature (visibility timeout, consumer group) built for exactly this.
- **Silently marking failed work as done.** If the worker's business logic throws and you catch the exception just to avoid a scary log line, you've converted a recoverable failure into silent data loss — the event is gone, nothing will ever retry it, and you won't know until a customer complains.
- **Forgetting the effect of your own worker crashing mid-job.** If a worker claims a job (`status=processing`) and then the process dies, that row is stuck in limbo forever unless something times out `processing` rows back to `pending` after a while. This is the same "visibility timeout" concept queues implement natively — if you're rolling your own, you need the equivalent.
- **Assuming decoupling fixes ordering.** It doesn't — it removes the accidental ordering you had by luck. If your business logic secretly depended on arrival order, async processing is where that bug surfaces, usually under load, usually in production, rarely in your happy-path test.
- **Sizing the worker pool without a plan for backpressure.** If events arrive faster than workers can drain them, `pending` rows pile up. That's not itself a bug — bounded, monitored queueing is fine — but an *unbounded, unmonitored* pile is how you find out about a problem three days after it started instead of three minutes after.

## Terms used

- **Fast-ack** — returning a success response (200) to the caller as soon as the minimum durable commitment is made, before the real work is done.
- **Durable store** — storage (a database, a persistent queue) whose writes survive a process crash; the opposite of an in-memory queue that vanishes on restart.
- **Worker** — a process separate from the HTTP request handler that picks up recorded work and executes it, on its own schedule.
- **Claim (atomic claim)** — a single indivisible operation that marks a job as "being worked on" such that no two workers can claim the same job simultaneously.
- **Visibility timeout** — a queue mechanism (notably in SQS-style systems) that hides a message from other consumers for a window after it's claimed, then makes it visible again if the claiming worker never confirms completion — protects against a crashed worker losing a job silently.
- **Out-of-order arrival** — when events reach the worker (or even the ingest handler, via retries) in a different sequence than the provider originally sent them.
- **Backpressure** — the condition where incoming work outpaces processing capacity, causing a queue to grow; a system property to monitor, not necessarily to eliminate.
- **Idempotent processing** — worker-side logic where executing the same job twice produces the same end state as executing it once, distinct from delivery-side dedupe covered in lesson 5.

## Going deeper

- Compare a database-row-as-queue design (poll your own `events` table for `pending` rows) against a dedicated message broker (SQS, RabbitMQ, Kafka). The row-based approach is simpler to reason about and keeps the write and the "queue" transactionally consistent by construction; a dedicated broker gives you built-in visibility timeouts, dead-letter routing, and horizontal scaling of consumers, at the cost of another moving piece and another thing that can be down. Neither is universally right — the tradeoff is complexity now versus scaling headroom later.
- Look at how outbox-pattern designs solve the "wrote the row but crashed before enqueueing" gap by making the write itself the source of truth a poller scans, rather than treating the enqueue as a second, separately-failable step.
- Lesson 8 (Retry Budgets and Backoff) picks up exactly where this lesson's "worker fails loudly" step leaves off — what to do with a job that keeps failing instead of just logging it once and moving on.

## Check yourself

<details>
<summary>Q1: Your ingest handler returns 200 the moment it writes the event row. A user reports their order confirmation email never arrived, even though the event shows up in your `events` table with `status=done`. Where do you look first, and why is it not a webhook-verification bug?</summary>

You look in the worker's business logic, not the ingest layer. `status=done` proves the worker ran and marked completion — the failure is downstream of that, inside whatever step sends the email (maybe it silently swallowed an exception, maybe it's a separate un-idempotent side effect that got skipped on a retry). The ingest handler's job — verify, persist, ack — is already proven correct by the row existing with a terminal status.
</details>

<details>
<summary>Q2: Why doesn't returning 200 to the provider protect you from processing the same event twice?</summary>

The 200 only stops the *provider* from retrying that delivery. It says nothing about your own infrastructure: a queue redelivering a message after a visibility timeout, two worker processes racing to claim the same row, or your own poller running twice. Those are a second, independent source of duplicates that fast-ack doesn't touch — you need idempotent processing on the worker side in addition to delivery dedupe on the ingest side.
</details>

<details>
<summary>Q3: A `SELECT status='pending' LIMIT 1` followed by an `UPDATE ... SET status='processing'` in your worker — two separate statements. What's wrong with this as a claim mechanism, and what's the fix?</summary>

It's not atomic: two worker instances can both run the `SELECT` and get the same row before either has run the `UPDATE`. Both then proceed to process it. The fix is a single atomic statement — e.g., `UPDATE events SET status='processing' WHERE id = (SELECT id FROM events WHERE status='pending' LIMIT 1 FOR UPDATE SKIP LOCKED) RETURNING *` (or the equivalent claim primitive your queue/broker provides) — so exactly one worker can win the claim.
</details>

<details>
<summary>Q4: Why can moving to async processing make out-of-order event arrival a problem, when it wasn't visible before?</summary>

Synchronous, in-request processing tended to preserve rough arrival order by accident of network/connection timing. Once work fans out across multiple independent workers pulling from a queue, that accidental ordering disappears — a worker handling a smaller job can finish after one handling a larger job that arrived earlier. The provider's own retries can also reorder deliveries. Async processing doesn't introduce out-of-order risk; at-least-once delivery always had it — async processing just removes the lucky ordering that was masking it.
</details>

<details>
<summary>Q5: Your worker crashes immediately after claiming a job (row now stuck at `status='processing'`) but before finishing it. What happens to that event, and what do you need in your design to prevent it from being lost forever?</summary>

Without a mechanism to notice, nothing happens — the row sits at `processing` indefinitely and is never retried, because nothing is watching for stuck jobs. You need the equivalent of a visibility timeout: a process that periodically finds rows stuck in `processing` past some threshold and resets them to `pending` (or routes them to a failure path) so another worker attempt can pick them up.
</details>

## TL;DR

- The HTTP handler's only job is: verify, persist durably, return 200 — in milliseconds, before any real business logic runs.
- The 200 only silences the *provider's* retries. Your own queue, broker, or poller can still redeliver — worker-side processing must be idempotent independently of delivery-side dedupe (lesson 5).
- Decoupling means two separate idempotency boundaries to defend: duplicate *deliveries* (event ID, lesson 5) and duplicate *processing* (job claims, this lesson).
- A "claim" must be a single atomic operation — separate read-then-write claim logic is a race condition waiting to happen.
- Async fan-out removes accidental ordering you never actually had a guarantee on — don't let business logic assume events arrive in send order.
- A crashed worker mid-job needs a visibility-timeout-style recovery path, or that job is silently lost forever.
- Failures in the worker should be visible (logged, marked `failed`) — never caught and marked `done` just to keep the log quiet.
- Retrying failed jobs indefinitely inside the worker is the wrong layer for that policy — bounded retry/backoff is lesson 8's job.
