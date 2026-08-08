# L03 — Idempotency: Making Repetition Safe

## Intuition

A light switch is idempotent. Flip it "on" once, or flip it "on" ten times in a row — the room ends up in exactly one state, lit. The switch doesn't care how many times you pressed it; it only cares what position you asked it to be in. Now compare that to dropping a coin into a vending machine. Drop one coin, get one candy bar. Drop the "same" coin twice because the machine looked like it jammed the first time — you now own two candy bars and you're out twice the money, and the machine has no way to know that the second coin wasn't a second, separate purchase. The switch and the vending machine are running the same customer intent — "make this true" — but only one of them survives being asked twice.

Every write your system exposes is either a light switch or a vending machine, and the difference is invisible until someone retries. L01 introduced the reflex of asking "what happens when this fails," and one of its worked examples was a charge-card call that times out *after* the payment gateway may have already processed the charge — the caller genuinely cannot tell whether the money moved. L02 gave you a way to bound how long you wait before giving up. Neither of those lessons tells you what's safe to do next. If the answer to "should I retry this" is "sure, go ahead," you need to already know the retry can't turn one candy bar into two. That proof is what this lesson is about, and it has to exist *before* L04's retry policies, L05's circuit-breaker recoveries, or any message queue's redelivery are allowed to touch a write. Idempotency isn't a nice-to-have alongside retries — it's the permission slip retries need before they're allowed to run.

The uncomfortable fact underneath all of this is that networks do not give you "exactly once." They give you **at-least-once delivery** at best — a client that doesn't get a response has no way to distinguish "my request never arrived" from "my request arrived, succeeded, and the response got lost on the way back." Those two situations look byte-for-byte identical from the caller's side of the wire. Faced with that ambiguity, a system has exactly three honest choices: never retry anything (and eat every transient failure as a hard failure), retry and risk duplicate effects, or make duplication provably harmless. This lesson is about earning the third option, because the first two are both worse in practice than they sound.

## What's actually happening

**The formal shape.** An operation is idempotent if performing it *n* times produces the same end state and the same observable result as performing it once, for any *n* ≥ 1. In notation: `f(f(x)) = f(x)`. Note what this does *not* require — it doesn't require the operation to do nothing on the second call, and it doesn't require the second call to be free. It only requires that the *outcome* — the state the world ends up in, and ideally the response the caller sees — is identical whether this is attempt one or attempt eleven.

**Natural idempotency.** Some operations get this property for free, from their own semantics, with zero extra machinery:

- `GET /orders/42` — reading never changes state, so repeating it is trivially safe.
- `PUT /orders/42 { "status": "shipped" }` — a PUT that replaces a resource with an absolute value is idempotent by construction. Setting `status` to `"shipped"` twice leaves it exactly as `"shipped"` as setting it once.
- `DELETE /orders/42` — the first call removes the resource; every subsequent call finds it already gone. Some teams return `404` on the repeat, some return `204` again — either is defensible, but neither one *deletes anything a second time*, which is the property that matters.
- `UPDATE orders SET status = 'shipped' WHERE id = 42` — an absolute-value SQL update, keyed on a stable identity, is idempotent for the same reason as the PUT above.
- `UPSERT` (`INSERT ... ON CONFLICT (user_id, date) DO UPDATE ...`) keyed on a natural uniqueness constraint — replaying it converges to the same row.

**Operations that are not naturally idempotent** are the ones that describe a *delta* or a *creation* rather than an absolute state:

- `POST /charges` — creates a new charge resource. Called twice, it (absent any protection) creates two charges and moves money twice.
- `UPDATE accounts SET balance = balance + 10 WHERE id = 1` — a relative update. Run it twice and the balance moved by 20, not 10.
- `INSERT INTO orders (...) VALUES (...)` with no uniqueness constraint — two calls, two rows, two orders that were meant to be one.
- Sending an email, publishing an analytics event, incrementing a counter, appending to a log of "things that happened" — each call is a new fact by definition; there is no absolute state to converge to.

The dividing line is worth stating plainly: **operations that say "set this to X" tend to be naturally idempotent; operations that say "add," "create," or "do this thing" tend not to be.** When an operation lands in the second category and it still needs to survive a retry, you have to *build* the idempotency it doesn't have for free. That's **enforced idempotency**, and the standard mechanism is the **idempotency key**.

**The idempotency key mechanism.** The client generates a unique token — a UUID is the common choice — once per *logical* operation, and attaches it to the request (Stripe and most payment APIs use an `Idempotency-Key` header; this guide's L04 retry example already assumed this header exists). The server, on receiving a request with that key, checks whether it has seen the key before:

- **Never seen it** → execute the operation for real, store the key alongside the result, return the result.
- **Seen it, and the earlier attempt completed** → skip execution entirely, return the *stored* result. No charge happens a second time; the caller gets back the same charge ID as the first attempt.
- **Seen it, and the earlier attempt is still in flight** → this is the case most naive implementations miss (see Pitfalls) — the server needs to either make the second caller wait for the first to finish, or reject it outright, rather than racing both attempts through the charge logic at once.

The single most important discipline this depends on, and the one most retry implementations get wrong on day one: **the key is generated once, by the client, per logical attempt at the operation — not once per HTTP request.** If a client times out and regenerates a *new* UUID for the retry, it has just defeated the entire mechanism; the server sees two different keys and dutifully executes both. The key has to survive across the retry loop, not be born fresh inside it.

**Dedup storage.** The server needs somewhere to remember "key K produced result R," and that store has real design constraints:

- **What to store**: the key, a hash of the request body (so a key reused with a *different* payload is detectable as a bug or an attack, not silently honored), the operation's status (`in_progress` / `completed` / `failed`), and the response to replay on a duplicate.
- **Atomicity**: the "check if this key exists, and if not, claim it" step has to be a single atomic operation — a unique constraint on the key column plus an `INSERT ... ON CONFLICT DO NOTHING`, or a Redis `SETNX` — not a `SELECT` followed by an `INSERT`, because two concurrent duplicate requests can both pass the `SELECT` before either finishes the `INSERT`. This is the classic time-of-check-to-time-of-use race, and it's exactly the gap enforced idempotency exists to close, so it can't be allowed to reopen inside the mechanism itself.
- **TTL**: dedup records can't live forever — unbounded storage growth is a real operational cost — but the TTL has to outlast every realistic retry window (L04's backoff schedules, a queue's redelivery policy, a human refreshing a stuck page and trying again twenty minutes later) plus margin for a client that was offline during a network partition and replays a queued action once connectivity returns. Stripe's default is 24 hours; that number isn't magic, it's a judgment call about how long "the same logical attempt" can plausibly still be in flight for their traffic pattern.

```mermaid
stateDiagram-v2
    [*] --> in_progress: claim inserted, first request with this key
    in_progress --> in_progress: concurrent duplicate arrives, rejected 409
    in_progress --> completed: charge succeeds
    in_progress --> failed: charge permanently declined
    completed --> [*]: TTL expires, row deleted
    failed --> [*]: TTL expires, row deleted
```
*A dedup record's status lifecycle — only a `completed` or `failed` key is ever replayed to a duplicate; a key still `in_progress` gets a 409, not a race.*

**At-least-once delivery, and why "exactly once" isn't actually available.** Every mechanism that redelivers work — an HTTP client retrying after a timeout, an SQS or Kafka consumer that crashes after processing a message but before acknowledging it, a load balancer routing a request to a second backend after the first one didn't respond in time — guarantees *at least* one delivery, never *exactly* one. This is a consequence of the same ambiguity from the intuition section: a system cannot always tell the difference between "not delivered yet" and "delivered, but the acknowledgment was lost," so the only safe default is to redeliver and let the receiver sort it out. "Exactly-once delivery" as a phrase shows up in vendor marketing sometimes, but what's usually actually implemented is **at-least-once delivery plus idempotent processing**, which produces an *effectively-once* outcome from the caller's point of view — the delivery mechanism doesn't get more precise, the processing gets more forgiving. That reframing matters: if a message queue's documentation promises "exactly once," the question to ask in review is "idempotent on the consumer side, or actually transactionally exactly-once at the broker level?" — the former is far more common and is exactly what this lesson builds.

| Operation | Naturally idempotent? | Why |
|---|---|---|
| `GET /users/7` | Yes | Read, no state change |
| `PUT /users/7 {name: "Ana"}` | Yes | Absolute value, converges regardless of repeat count |
| `DELETE /users/7` | Yes (with care on response code) | Resource ends up absent either way |
| `PATCH /users/7 {credits: +50}` | No | Relative delta — compounds on repeat |
| `POST /charges` | No | Creates a new resource / moves money each call |
| `POST /orders` | No | Creates a new order each call |
| SQS/Kafka consumer processing a message | No, unless the handler is written to be | Redelivery is guaranteed at-least-once by the broker |
| `INSERT ... ON CONFLICT (email) DO NOTHING` | Yes | Uniqueness constraint makes the insert converge |
| "Send confirmation email" | No | Each call is a new send; needs its own idempotency key or a send-log check |

## The workflow

1. **List every write in the call chain, and classify each as naturally idempotent or not**, using the "sets an absolute value" vs. "adds/creates/does" test above. Don't guess from the HTTP verb alone — a `PUT` handler that internally does `balance += amount` is not idempotent no matter what the verb suggests.
2. **For anything not naturally idempotent, confirm it's actually reachable by a retry, redelivery, or replay mechanism.** If nothing ever retries this call, enforced idempotency is speculative work — skip it for now, but note it, because L04's retry policy or a future queue consumer will need it the moment retries are added.
3. **Design the key**: who generates it (the client, once per logical attempt), what scope it's unique within (per-tenant, per-user — a global keyspace risks collision or cross-tenant leakage), and how it's carried (header, request body field, message attribute).
4. **Design the dedup store**: schema, the atomic claim operation, and the TTL — sized to outlast the realistic retry/redelivery window, not just the happy-path latency.
5. **Decide what a duplicate request gets back.** Usually: the exact response from the original attempt, replayed verbatim, so the caller genuinely cannot tell whether this was the first execution or the fifth.
6. **Decide what happens to a duplicate that arrives while the original is still in progress** — block, reject with a "try again shortly," or queue behind it. Silently letting both race through the business logic is the one option that isn't on the table.
7. **Name the specific double-execution bug this closes**, concretely, in terms of what would happen without it — this is what makes the artifact below real instead of theoretical.

## Produce the artifact

Continuing the `order-service → payments-gateway` charge call from L01 and L04 — this is the same `POST /v1/charges` endpoint, now specified for idempotency rather than just retries.

**Endpoint:** `POST /v1/charges` (order-service, called by the checkout flow)
**Naturally idempotent?** No — creates a new charge record and moves money on every execution.
**Enforced idempotency required because:** L04's retry policy retries this call on timeout and on `5xx`/`504`, both of which include the ambiguous case where the gateway processed the charge but the response never arrived (L01's `ChargeStatusUnknown`).

### Key strategy

- **Generated by:** the client (checkout UI / order-service's own call site), once per checkout attempt — **not** regenerated inside the retry loop. Implementation detail that matters: the key is created the first time `chargeCard()` is called for a given order, stored on the order record, and reused across every retry of that same logical charge.
- **Format:** UUIDv4.
- **Carried as:** `Idempotency-Key` HTTP header.
- **Scope:** unique per `(merchant_id, idempotency_key)` — scoping by merchant prevents two different sellers from colliding on the same UUID space, and prevents a leaked/guessed key from replaying another merchant's charge.
- **Request-hash check:** the server hashes `(order_id, amount_cents, currency)` on every request carrying a given key. If a request arrives with a known key but a *different* hash, that's not a legitimate retry — it's either a client bug (reusing a key across two different logical operations) or a probing attempt, and it's rejected with `422` rather than silently executed or silently replayed.

### Dedup storage

```sql
CREATE TABLE idempotency_keys (
    merchant_id      UUID NOT NULL,
    idempotency_key  UUID NOT NULL,
    request_hash     TEXT NOT NULL,
    status           TEXT NOT NULL CHECK (status IN ('in_progress', 'completed', 'failed')),
    response_body    JSONB,
    charge_id        UUID,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (merchant_id, idempotency_key)
);
```

- **Claim step (atomic):** `INSERT INTO idempotency_keys (merchant_id, idempotency_key, request_hash, status) VALUES ($1, $2, $3, 'in_progress') ON CONFLICT (merchant_id, idempotency_key) DO NOTHING`, then check whether the insert actually landed a row. If it didn't, someone else already claimed this key — read the existing row instead of proceeding.
- **On existing row found:**
  - `status = 'completed'` → return `response_body` verbatim, skip the charge logic entirely.
  - `status = 'in_progress'` → this is a concurrent duplicate (e.g., a user double-clicking "Pay" while the first click is still processing, or a client retrying before its own previous attempt's connection actually closed). Return `409 Conflict` with a "processing, retry shortly" body rather than racing a second charge through.
  - `status = 'failed'` (with a *permanent* failure, e.g., card declined) → return the stored decline response; do not re-attempt the charge against the gateway.
  - `request_hash` mismatch on any of the above → `422`, not a replay.
- **TTL:** 24 hours, matching the gateway's own idempotency window (Stripe documents the same figure) — long enough to cover every retry schedule in L04 (worst case a few seconds) plus a generous margin for a client that queued the request offline and replayed it later. Enforced by a nightly job deleting rows past `created_at + 24h`; a Redis-backed implementation would use `EXPIRE` directly instead of a cleanup job.

### The double-execution bug this prevents

Without this mechanism: the checkout flow calls `chargeCard()`, the request reaches the payment gateway and the card is charged successfully, but the response is lost — a 15-second gap where a load balancer restarted mid-response, say. `order-service`'s client sees a timeout and, per L04's retry policy, retries with a fresh HTTP request. Without an idempotency key, the gateway has no way to recognize this as "the same charge attempt" — it sees a normal, valid, second `POST /v1/charges` and processes it as a second charge. The customer is billed twice for one order. With the key in place: the retry carries the *same* `Idempotency-Key`, the gateway (or, in this design, `order-service`'s own dedup table if it's the one enforcing this in front of the gateway) recognizes the key as already `completed`, and returns the original `charge_id` without moving money a second time. The retry becomes provably free to attempt — which is the entire precondition L04's retry policy was written assuming.

## Pitfalls

- **Regenerating the idempotency key on every retry attempt.** This is the single most common way teams "add idempotency" and get zero protection from it — a fresh UUID per HTTP call means the server never sees a duplicate key, so the dedup logic never fires. The key has to be born once, at the start of the logical operation, and survive the entire retry loop.
- **Check-then-insert instead of an atomic claim.** `SELECT` for an existing key, see nothing, then `INSERT` — two concurrent duplicate requests can both pass the `SELECT` before either commits the `INSERT`, and you've raced two charges through anyway. The claim step must be a single atomic operation (unique constraint + `ON CONFLICT`, or an atomic `SETNX`).
- **No request-hash check on the key.** A key that's honored regardless of what's in the request body means a client bug that accidentally reuses a key across two genuinely different operations gets the *first* operation's result silently returned for the *second* one — wrong amount charged, wrong order marked paid. Bind the key to a hash of the semantically-relevant request fields.
- **TTL mismatched to the actual retry/redelivery window.** Too short, and a legitimate late retry — after a real network partition, or a queue redelivery that got stuck behind a backlog — arrives after the dedup record has already expired, and executes as a fresh, un-deduplicated request: the exact double-execution this was built to prevent. Too long, and the dedup table grows without bound, degrading lookup performance and burning storage for a guarantee nobody needs a week later.
- **Treating a naturally idempotent operation as if it needs a key.** Adding an idempotency-key mechanism to a `PUT` that already converges on repeat is unnecessary complexity — it's not wrong, but it's effort spent on an endpoint that didn't need it, at the cost of one that does.
- **Assuming idempotency also solves ordering.** Two *different* idempotency-keyed requests that both modify the same resource concurrently — "set status to shipped" racing "set status to cancelled" — can still land in the wrong order and leave the resource in the wrong final state. Idempotency makes *repeating the same request* safe; it says nothing about the relative order of *different* requests. That's a concurrency-control problem (optimistic locking, versioned writes) layered on top, not solved by this lesson.
- **Only thinking about idempotency at the HTTP layer.** A queue consumer that processes a message and crashes right before acknowledging it will see that message redelivered by the broker — SQS, Kafka, RabbitMQ, all of them are at-least-once by design. If the consumer's handler isn't idempotent (or doesn't check a processed-message log keyed on the message ID), the redelivery reprocesses it: a second email, a second inventory decrement, a second ledger entry. The same discipline from this lesson applies at the message-handler boundary, not just the request-handler boundary.
- **Letting the idempotency key double as an authorization token.** A key alone should never grant access to a resource or bypass normal auth checks — it's scoped to deduplicating one caller's own retries, not as a bearer credential. Scoping the key by `merchant_id` (or user/tenant) in the design above exists specifically to prevent a leaked or guessed key from being replayed against someone else's data.
- **Skipping the "in-progress" state and only tracking completed/failed.** Without an explicit `in_progress` status, two truly concurrent duplicates (not sequential retries, but a real race — a double-click, or a client and its own background retry firing within milliseconds of each other) both find "no completed record yet" and both proceed to execute. The in-progress claim is what closes that specific gap.

## Terms used

- **Idempotency** — the property that performing an operation multiple times produces the same end state and result as performing it once (`f(f(x)) = f(x)`).
- **Idempotency key** — a unique, client-generated token attached to a write request, used by the server to recognize a retried request as a duplicate of a prior attempt rather than a new operation.
- **Natural idempotency** — idempotency an operation gets for free from its own semantics (setting an absolute value, deleting an already-absent resource) with no extra mechanism required.
- **Enforced idempotency** — idempotency deliberately built on top of an operation that isn't naturally idempotent (typically a create or a relative-delta write), usually via an idempotency key and dedup storage.
- **At-least-once delivery** — the guarantee most retry, redelivery, and message-queue mechanisms actually provide: a message or request will be delivered one or more times, never guaranteed exactly once, because the sender can't always distinguish "never arrived" from "arrived, but the acknowledgment was lost."
- **Effectively-once processing** — the practical outcome of combining at-least-once delivery with idempotent processing on the receiving end; the delivery mechanism stays imprecise, the handler absorbs the duplication.
- **Dedup storage** — the store (database table, Redis, etc.) that records which idempotency keys have been seen, their status, and the result to replay on a duplicate.
- **Dedup window / TTL** — how long a dedup record is retained before expiring, sized to outlast the realistic retry or redelivery window for that operation.
- **Request-hash check** — hashing the semantically relevant fields of a request and binding that hash to the idempotency key, so a key reused with different request contents is detected rather than silently honored.
- **Compare-and-swap / atomic claim** — an atomic "insert only if absent" operation used to claim an idempotency key without a race between concurrent duplicate requests.

## Going deeper

**Within this guide:**

- [L01 Everything Fails: The Assume-Failure Mindset](./L01-assume-failure-mindset.md) — the `charge_card` example that first surfaced the ambiguous-timeout case this lesson closes.
- [L02 Timeouts and Deadline Propagation](./L02-timeouts-deadline-propagation.md) — bounds how long a caller waits before deciding to retry; idempotency is what makes that retry decision safe to act on.
- [L04 Retries With Exponential Backoff and Jitter](./L04-retries-backoff-jitter.md) — the retry policy that depends on this lesson being done first for any write; the same `POST /v1/charges` example continues there with the actual backoff schedule.
- [L05 Circuit Breakers: Fail Fast, Let It Heal](./L05-circuit-breakers-fail-fast.md) — a breaker that trips and later closes again is, in effect, resuming traffic that may re-trigger retries; idempotent writes are what make that resumption safe too.
- [L09 Proving Resilience: Chaos, Game Days, and Watching the Mechanisms](./L09-proving-resilience-chaos-game-days.md) — a real test of this design: kill the response after the charge lands, on purpose, and confirm the retry returns the original charge instead of a second one.
- [L10 The Architect: Resilience as an Organizational Standard](./L10-architect-resilience-standard.md) — how "idempotency key before retry policy" becomes a design-review checklist item instead of one engineer's habit.

**Adjacent corpus guides:**

- `../message-queues/_index.md` — at-least-once delivery, visibility timeouts, and dead-letter queues are the queue-side version of exactly the redelivery problem this lesson solves for HTTP.
- `../distributed-systems/_index.md` — the deeper reason exactly-once delivery isn't achievable across an unreliable network (the two generals problem, consensus costs) — this lesson is the practical answer to that theoretical limit.
- `../api-design/_index.md` and `../rest/_index.md` — where idempotency keys fit as a first-class API contract element (headers, documented semantics for duplicate requests) rather than an internal implementation detail.
- `../backend-architecture-patterns/_index.md` — the outbox pattern and other mechanisms that pair with idempotent consumers to get effectively-once processing across a service boundary.
- `../concurrency/_index.md` — optimistic locking and versioned writes, the tools that solve the *ordering* problem idempotency deliberately leaves untouched.
