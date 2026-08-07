# Idempotency: Making Retries Safe

> **The retry button is only as safe as the operation behind it**: retrying a charge is not the same as retrying a page load, and the difference is whether the operation was designed to survive being repeated.

**Tier:** Novice  ·  **Lesson handle:** A one-page idempotency scheme for a dangerous-on-replay operation (e.g., charging a card): key generation, server storage, the atomic check-then-act, retention window, and what a duplicate returns.

---

## Intuition

Picture a hotel elevator bank. You press the up button. Nothing happens. You press it four more times with increasing conviction. When the elevator finally arrives, one elevator arrives — not six. Each additional press does exactly nothing new. The button call is idempotent.

Now imagine a vending machine that charges your card each time you press the button. You press once and the item jams. You press again, thinking it didn't register — two charges. A third press, three charges. Same intent — "give me one candy bar" — but the machine has no memory of having been asked before, so it executes every request fresh.

The vending machine is the model of almost every payment, notification, or state-mutating API that was never designed for retries: it faithfully executes the letter of each request with no awareness that the same logical operation is being repeated. The result is a customer charged three times for one candy bar and a support ticket waiting to happen.

Rung 3 established that every call needs a timeout, timeouts mean retries, and retries use exponential backoff with jitter. The lesson it quietly deferred: retrying is only safe if the operation can handle being run more than once. That deferral ends here.

The concrete pattern is the **idempotency key**. The client decides — before the first attempt — that "this payment to Acme Corp for $49 on behalf of user 9127" is a single logical operation, generates a stable unique identifier for it, and sends that identifier with every attempt. The server checks whether it has already executed this operation; if so, it returns the stored result without doing anything new. If the identifier is fresh, it executes and stores. Either way the caller gets a result, and the effect happens exactly once.

That is the entire pattern. The rest of this lesson is the engineering precision needed to implement it without the subtle traps.

---

## What's actually happening

### Defining idempotency precisely

An operation is **idempotent** if applying it once produces the same state as applying it any number of times: `f(f(x)) = f(x)`. This is a statement about *state*, not about how many times a function was called — the outcome is indistinguishable whether you ran it once or a hundred times.

This is not the same as "side-effect free." A DELETE has a side effect — it removes a record — but deleting the same record twice produces the same final state (the record is absent). The second call might return 404 instead of 204, but the world is in the same shape. DELETE-by-id is idempotent.

It is also not the same as "safe." HTTP GET is safe (no intended side effect) and idempotent, but those are separate properties: an operation can be idempotent with side effects (DELETE, PUT), or neither safe nor idempotent (POST that appends).

> **Common misconception:** "Idempotent means no side effects." No — idempotent means *repeating* it adds no new effect. DELETE and PUT both mutate state and both are idempotent.

### Classifying operations: naturally idempotent vs dangerous-on-replay

Before reaching for an idempotency key, ask whether the operation needs one at all.

**Naturally idempotent operations** reach the same final state no matter how many times they run:

- **Set to a value**: "Set user 99's email to alice@example.com." Ten runs still leave that email. Idempotent as long as you set an absolute value (not incrementing or appending).
- **Delete by id**: "Delete order 8812." The first execution removes it; later ones find nothing to delete.
- **Upsert**: "Create-or-update this record with these fields on this key." By construction, running it twice lands on the same record.
- **Fetch (GET)**: Reads normally don't mutate state, so retrying is safe. The caveat is reads with side effects — a "mark as read" flag, an audit entry, a rate-limit counter — which behave like the dangerous category.

**Dangerous-on-replay operations** mutate state in a way that accumulates:

- **Charge a card**: Two executions mean two charges at the payment processor.
- **Increment a counter**: Two executions add 2; the counter drifts from truth.
- **Append to a log or list**: Two executions record two views; analytics are corrupted.
- **Send a transactional email or SMS**: The user gets duplicate receipts and starts reporting your domain as spam.
- **Transfer funds**: Same as charge, but more obviously catastrophic.
- **Trigger an external webhook or third-party API call**: You have no control over what they do when called twice.

Any dangerous-on-replay operation needs idempotency brought to it deliberately. It will not happen by accident.

### Why at-least-once makes this non-optional

The honest delivery semantic for any reliable messaging system is **at-least-once**: messages will not be permanently lost, but they may be delivered more than once. This is not a bug — it is a direct consequence of the two-army problem (proven in rung 5). To confirm receipt, the sender needs an acknowledgment. If the acknowledgment is lost, the sender must retry — and now the receiver has the message twice. There is no way to avoid this while also promising not to lose messages.

So duplicates are routine, not exceptional. They happen when:

- A request times out after the server finished but before the response arrived.
- A client crashes after sending but before receiving the acknowledgment.
- A load balancer retries a request to a second instance before the first responded.
- A message queue re-delivers because the consumer processed the message but its acknowledgment failed.
- A scheduled job runs concurrently on two workers due to clock skew.
- A human clicks "submit" twice before the browser disables the button.

Each is a normal event in production. At-least-once delivery means your business logic *will* see duplicates; the only question is whether it was designed for them.

### The idempotency-key pattern

The full protocol:

**Client side:**

1. Before the first attempt of a logical operation, generate a key that uniquely identifies it. The key must be stable across retries — same key for the same logical intent. A UUID4 generated fresh per logical operation is the common choice.
2. Send the key with every attempt, typically in a request header (`Idempotency-Key: <value>`) or a top-level field in the body.
3. On retry, send the exact same key. A new key means the server treats it as a fresh operation.
4. Accept the server's response whether it is the live result or the replayed stored result — they should be indistinguishable.

**Server side:**

1. Extract the idempotency key from the request.
2. Look it up in a durable deduplication store.
3. **If found**: return the stored result immediately. Do not re-execute anything.
4. **If not found**: execute the operation, store the result under the key, return the result.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as Dedup store

    C->>C: Generate key K (once, before first attempt)
    C->>S: POST /charge, Idempotency-Key: K
    S->>D: INSERT key K (atomic claim)
    D-->>S: insert OK — fresh operation
    S->>S: Execute charge, store result under K
    S--xC: 200 OK (response lost in transit)
    Note over C: Timeout — did it work?
    C->>S: Retry: POST /charge, Idempotency-Key: K
    S->>D: INSERT key K
    D-->>S: unique violation — already executed
    S->>D: Read stored result for K
    S-->>C: 200 OK (identical stored response)
    Note over C,S: One charge, despite two requests
```

**The key protocol in one picture: the retry after a lost response replays the stored result instead of re-executing the charge.**

That is the happy path. The engineering is in making the server side correct under concurrent load and partial failure.

### Where the dedup record must live

A critical and commonly misunderstood constraint: the deduplication record must be **at least as durable as the effect it guards**.

If the effect is a row in a Postgres database, the dedup record should be written in the same transaction as that row — they commit together or neither commits. If the effect commits but the dedup record is lost (say, it lived in an in-memory cache that crashed), the next retry finds no record, concludes the operation is fresh, and executes again — a double charge.

If the effect lives in an external payment processor's system, you can't include it in your transaction. The best you can do is durably record the idempotency key and the processor's transaction ID in your own database before or atomically with confirming success, and check for that record before every call to the processor.

The general rule: **the dedup store must survive any failure scenario that could cause a retry**. If your service crashes and restarts, will the dedup record still be there? If it was in memory and is now gone, you have a durability gap. Fill it.

### The retention window

You cannot keep dedup records forever; storage has cost. Keep them **long enough to outlive any retry the client could send**. If your retry budget is 3 attempts over 30 seconds, the record must survive at least 30 seconds after the first attempt. In practice, production systems keep records much longer — hours to days — to handle:

- Slow human-initiated retries (someone refreshes the page 10 minutes later)
- Delayed delivery from a message queue with a long visibility timeout
- Retry storms that take longer than expected to resolve
- Operations handed to an async job queue whose retry window is hours

The tradeoff is storage cost versus safety. A payment system might keep keys for 24 hours; a real-time messaging system might keep them for 10 minutes. Be generous enough that no legitimate retry could arrive after the record expires — because when one does, the server has no choice but to treat it as fresh, which may charge the user again.

This is also the motivation for semantically meaningful keys. If a key is "user:9127:order:8812:payment:v1", a late-arriving duplicate after expiry can still be caught, because the server can see from the semantic content that this user and order were already charged. Pure UUID keys lose this fallback but are simpler to generate without race conditions.

### The atomic check-then-act: the most important implementation detail

Here is the failure mode that trips teams who understand the pattern but implement it naively:

```
Thread A: Look up key X → not found
Thread B: Look up key X → not found
Thread A: Execute operation → write key X with result
Thread B: Execute operation → write key X with result (overwrite or conflict)
```

Two concurrent requests with the same key both found it absent and both executed. The check-then-act was not atomic, so the race let two executions through.

The check and the write must be an **atomic check-and-act**: the storage layer must enforce that only one writer can claim a given key. Two standard mechanisms:

**Unique constraint on the key column (relational databases):** Insert a row with the idempotency key as a unique-constrained column. The first insert succeeds; the second gets a unique constraint violation, does not execute the operation, and instead reads back the stored result. The database engine makes the atomicity guarantee.

**Conditional write (NoSQL / distributed stores):** Write with a condition like "only if this key does not already exist" (compare-and-swap, conditional put, `IF NOT EXISTS`). The first write succeeds; the second fails the condition and reads the existing result.

In both cases, the storage engine enforces atomicity, not application code. Any application-level gap between check and write is a race window. The insert is **atomic with respect to the key**: the transition from not-existing to existing is a single indivisible step.

> **Common misconception:** "I check for the key before executing, so I'm safe." A SELECT-then-INSERT is exactly the race above. Only an atomic primitive — unique constraint or conditional write — closes the window between checking and claiming.

### Exactly-once effect vs exactly-once delivery

At-least-once delivery plus idempotent dedup gives you **exactly-once effect**: the business action happens exactly once, even though the delivery machinery may have carried the message several times.

This differs from **exactly-once delivery** — the message itself being carried exactly once — which would require coordinated acknowledgment from both parties simultaneously. Rung 5 (The Two Generals Problem) proves rigorously that no amount of acknowledgment achieves this over an unreliable channel. It is a mathematical impossibility, not an engineering gap.

So when a system advertises "exactly-once semantics," read carefully. A messaging system almost certainly means exactly-once effect (at-least-once delivery + dedup at the consumer), not exactly-once delivery. The distinction matters for where you place dedup logic and which failure modes you're actually protected from.

The design goal is not to prevent duplicate messages — you cannot. It is to ensure duplicate messages do not cause duplicate effects. That property is achievable, and it lives entirely on the server side as an atomic check-then-act.

> **Common misconception:** "Our message broker gives us exactly-once, so we don't need idempotency." The broker gives at-least-once delivery plus, at best, its own dedup within its own boundaries. Any effect outside those boundaries — your database, an email, a payment — still needs your own dedup keyed to that effect.

### The response side

When the server detects a duplicate key, what should the response look like?

**The same response the original execution returned**, or something indistinguishable from it: same HTTP status code, same body shape, same data. The client retried because it didn't know whether the first attempt succeeded; "I already did this, here's the result" should look like a successful response the client can process identically to a fresh success.

If the server instead returns a "you already did this" error code, the client needs special-case logic — and if it lacks it, it may treat the response as a failure and retry again with the same key, in a loop. Returning the stored result as a success sidesteps all of this.

---

## The workflow (copy this)

Use this decision tree for every write operation you design or review:

```mermaid
flowchart TD
    A[Write operation to design or review] --> B{Does a second execution<br/>cause harm?}
    B -- No: set / upsert / delete-by-id --> C[Naturally idempotent<br/>retry freely]
    B -- Yes: charge / increment / append / send --> D[Client generates key<br/>UUID4, once per logical op]
    D --> E[Attach key to every attempt<br/>Idempotency-Key header or dedup_id field]
    E --> F[Server: atomic check-then-act<br/>unique constraint or conditional write]
    F --> G[Pick retention window<br/>comfortably exceeds max retry window]
    G --> H[Duplicate returns stored result<br/>same status, same body]
    H --> I{Can dedup record be lost<br/>while effect survives?}
    I -- Yes --> J[Durability gap — commit dedup<br/>record with the effect]
    I -- No --> K[Scheme complete]
    J --> K
```

**Every dangerous-on-replay operation walks this path; the two failure gates are atomicity and durability alignment.**

**Step 1: Classify the operation.**
Ask: "If this executes twice, does the second execution cause harm?" If no — naturally idempotent (set, upsert, delete-by-id) — proceed. If yes, continue.

**Step 2: Choose a key generation strategy.**
The client generates a UUID or similarly unique value before the first attempt. The key must:
- Be unique per logical operation (not per attempt; all retries share one key)
- Be stable across retries (generate once, store it, reuse it)
- Be long enough to be globally unique (UUID4 has 122 bits of randomness; collision probability is negligible at any practical scale)

**Step 3: Attach the key to every request.**
Same field each time. For HTTP APIs, the `Idempotency-Key` header is the widely-used convention; for message queues, a `message_id` or `dedup_id` field in the envelope is common.

**Step 4: On the server, implement atomic check-then-act.**
1. Attempt to insert the key into the dedup table (or perform a conditional put).
2. On unique violation (or failed condition): the operation already ran. Read and return the stored result.
3. On success: execute the operation, write its result to the dedup record, commit both atomically, return the result.

**Step 5: Decide on a retention window.**
Pick a window that comfortably exceeds your retry timeout and worst-case retry latency. For most systems, 24 hours is conservative and safe; tune downward for high-throughput systems where storage is a concern.

**Step 6: Define what a duplicate response looks like.**
Document that the server returns the stored result — same shape, same status code. Ensure calling code handles it identically to a fresh success.

**Step 7: Verify durability alignment.**
Can the dedup record be lost while the effect survives? If yes, you have a durability gap. The dedup record must commit at the same time as the effect it guards.

---

## Produce the artifact

For every dangerous-on-replay operation, produce a one-page idempotency scheme. Copy this template:

```
IDEMPOTENCY SCHEME — <Operation Name>
===============================================================

OPERATION
  Name:        <e.g., Charge payment method>
  Type:        dangerous-on-replay
  Why harmful: <e.g., Creates a new charge at the payment processor on each call>

KEY GENERATION
  Who generates: Client (before first attempt)
  Format:      UUID4, e.g., "f47ac10b-58cc-4372-a567-0e02b2c3d479"
  Scope:       One key per logical operation (all retries share the same key)
  Stability:   Caller MUST reuse this key on all retries; MUST NOT generate a new key on retry

REQUEST PROTOCOL
  Field name:  Idempotency-Key (HTTP header) or idempotency_key (request body)
  Required:    Yes — server rejects requests missing this field for this operation
  Format:      UUID4 string, 36 characters

SERVER DEDUP STORE
  Store:       <e.g., idempotency_keys table in PostgreSQL, same database as orders>
  Schema:      idempotency_key (UUID, PRIMARY KEY), created_at, expires_at,
               operation_type, result_status, result_body (JSON)
  Durability:  Same transaction as the effect (both commit or neither commits)
  Atomicity:   Unique constraint on idempotency_key column enforces single execution

DUPLICATE HANDLING
  Detection:   Unique constraint violation on INSERT
  Response:    Return stored result_status and result_body unchanged
  Client UX:   Caller receives same response as original success — no special handling needed

RETENTION WINDOW
  Duration:    24 hours from first attempt
  Rationale:   Exceeds max retry window of <X minutes> with comfortable margin
  On expiry:   Key is deleted; late-arriving duplicate after expiry treated as new operation

WHAT A DUPLICATE RECEIVES
  HTTP status:  <same as original, e.g., 200 OK>
  Body:         Identical to original response — includes transaction ID, amount, timestamp
  Differs from: A true fresh execution would have the same shape; caller cannot distinguish

FAILURE MODES GUARDED AGAINST
  - Timeout after server committed but before client received response
  - Client crash after send, retry on restart
  - Load balancer retrying to second instance
  - Human double-click on submit button
  - Message queue re-delivery after consumer crash

FAILURE MODES NOT GUARDED AGAINST
  - Key expires before a very late retry arrives
  - Client generates a new key on retry (misconfiguration)
  - Dedup store is less durable than the effect store (misconfiguration)
```

Fill this out before writing a single line of implementation code. The template forces every design decision into the open before it becomes a production bug.

---

## Pitfalls

**Pitfall 1: Dedup store less durable than the effect**

The tell: the idempotency key is written to an in-memory cache (Redis without persistence, or a local map), while the effect is written to a durable relational database. After a crash and restart, the cache is empty but the database row is committed.

Fix: the dedup record must survive everything the effect survives. If the effect is in Postgres, the dedup record goes in Postgres, in the same transaction. If the effect is in an external payment processor, the dedup record goes in your database, committed before or atomically with confirming success. Mismatched durability is the single most dangerous implementation error in this pattern.

**Pitfall 2: Non-atomic check-then-act**

The tell: server code reads "SELECT id FROM dedup_keys WHERE key = ?", checks the count, and if zero, proceeds to execute. Two concurrent requests with the same key both read zero and both execute.

Fix: replace SELECT-then-INSERT with a single INSERT against a unique constraint. The unique violation is not an unexpected error — it is the normal signal that this operation was already handled. Catch it, read the stored result, return it.

**Pitfall 3: Client reusing keys across logically distinct operations**

The tell: the client has a static idempotency key (hardcoded, or generated once per session). The first operation succeeds and stores its result. A second, different operation sends the same key; the server returns the first operation's result, and the second never executes.

Fix: keys are per logical operation, not per session or call type. "Charge user 9127 for order 8812" and "charge user 9127 for order 8813" are different operations and need different keys. Generate the UUID4 at the moment the logical operation is created, before the first network attempt.

**Pitfall 4: Keys expiring before retries stop**

The tell: retention window is 60 seconds to save storage. A client experiences a 90-second outage and retries at second 91. The key has expired; the server treats the retry as fresh and charges again.

Fix: set the retention window meaningfully longer than the maximum realistic retry window, including worst-case backoff. If backoff could produce a last retry at 5 minutes, retain for at least 30 minutes (a 6x safety factor is not unreasonable). For payments, 24 hours is a common choice; the storage cost of one row per transaction per day is trivial next to a doubled charge.

**Pitfall 5: Assuming read-only operations are always safe to retry without consideration**

The tell: engineers treat all GETs as free to retry because "they don't write anything" — but the read increments a view counter, records an audit entry, charges a per-read API fee, or triggers "you have viewed this item 5 times" email logic.

Fix: classify operations by their actual semantics, not their HTTP method. If a read has meaningful side effects, treat it as dangerous-on-replay — or decide whether idempotency is even the right tool, versus rate-limiting or deduping the side effect at a different layer.

**Pitfall 6: Returning an error response on a duplicate instead of the stored result**

The tell: the server detects a duplicate and returns HTTP 409 Conflict (or a custom "already processed" error). The client, seeing an error, retries with backoff, gets another 409, and loops until the key expires or it gives up — possibly then generating a new key and executing again.

Fix: on a duplicate, return the same HTTP status and body as the original execution. The client is asking "did this work?" and the answer is "yes, here is the result" — not "you already asked me this, which is an error." Treating duplicate detection as a client error inverts the pattern and creates retry loops.

---

## Terms used

- **Idempotency**: The property that an operation can be applied once or many times and produce the same final state. The defining design requirement for operations that will be retried.

- **Idempotency key**: A unique, client-generated identifier attached to every attempt of a logical operation. The server uses it to detect duplicates and return the stored result without re-executing.

- **At-least-once delivery**: The delivery semantic guaranteeing messages are not permanently lost, while allowing them to be delivered more than once. The honest default for reliable messaging and the reason idempotency is non-optional.

- **Exactly-once effect**: The achievable outcome where a business action occurs exactly once, even over an at-least-once delivery channel, by combining durable at-least-once delivery with idempotent deduplication on the receiving side.

- **Exactly-once delivery**: An impossible guarantee over an unreliable channel. No protocol can ensure a message arrives exactly once without the coordination that is itself subject to loss. Distinguished sharply from exactly-once effect.

- **Deduplication (dedup)**: The process of recognizing and discarding a duplicate request or message, usually by checking for a previously stored key. The server-side complement to the client-side idempotency key.

- **Atomic check-and-act**: Performing the "have I already seen this key?" check and the "record this key and execute the operation" write as one indivisible step, so that concurrent duplicates cannot both pass the check before either writes.

- **Unique constraint**: A database enforcement mechanism ensuring no two rows share the same value in a designated column. When used as the dedup store for idempotency keys, the unique constraint violation is the atomic signal that the key was already claimed.

- **Conditional write**: A write operation that only succeeds if a specified condition holds (e.g., "write only if this key does not already exist"). The distributed-store equivalent of the unique constraint for implementing atomic check-and-act.

- **Upsert**: An insert-or-update operation that creates a record if it does not exist or updates it if it does, keyed on a unique identifier. Naturally idempotent: running it multiple times yields the same final record.

- **Retention window**: The duration for which an idempotency key and its stored result are kept. Must be long enough to outlive any retry the client could send; the tradeoff is storage cost.

---

## Going deeper

**Read:**
The most concrete published treatment of this pattern is in Stripe's engineering documentation and blog. Their API uses `Idempotency-Key` headers extensively, and their writing covers exactly-once semantics, key generation, and response caching with production detail. Even if you do not use Stripe, the design rationale generalizes completely.

The "outbox pattern" (transactional outbox, or inbox/outbox) is the industrial-strength version of the dedup record concept for event-driven systems. Look it up after this lesson — it solves the problem of atomically committing a business state change and a message (or dedup record) in the same transaction when the message broker is external.

**Practice:**
Take any service you work on that has a dangerous-on-replay operation (a payment, an email send, a counter increment). Draw the sequence diagram for: first attempt succeeds, response lost in transit, client retries. Does the second attempt execute the operation again? What would need to change for it not to?

Then fill out the idempotency scheme one-pager for that operation. Even without writing code, completing every field will expose your durability assumptions and likely reveal at least one gap.

**Bridge to rung 5 — The Two Generals and Honest Guarantees:**
This lesson said exactly-once delivery is impossible and deferred the proof. Rung 5 gives it in the form of the Two Generals Problem: two armies cannot coordinate an attack via messengers over a lossy channel, no matter how many acknowledgments they exchange — every acknowledgment requires its own acknowledgment, and the chain never terminates with guaranteed shared knowledge.

The direct implication: no amount of acknowledgment gives both sides certainty a message was received and acted on exactly once; one party always holds residual doubt. This is a mathematical fact about unreliable channels, not a solvable engineering problem. Rung 5 names the three honest delivery semantics (at-most-once, at-least-once, exactly-once effect) and shows why the third is a product of design on top of the second, not a property the channel can deliver.

Understanding this proof changes how you read marketing copy about "exactly-once messaging" and how you challenge designs that promise guarantees no system can provide.

---

## Check yourself

1. A DELETE request returns 204 the first time and 404 on retry. Is it still idempotent? Why?
2. Why must the idempotency key be generated by the *client*, before the *first* attempt, rather than by the server?
3. A team stores idempotency keys in non-persistent Redis while the charge record commits to Postgres. Describe the exact failure sequence that produces a double charge.
4. Why is SELECT-then-INSERT insufficient for the dedup check, and what are the two standard primitives that fix it?
5. What is the difference between exactly-once delivery and exactly-once effect, and which one can you actually build?

<details><summary>Answers</summary>

1. Yes. Idempotency is about final *state*, not response codes: after one or many DELETEs the record is equally absent. The 404 vs 204 difference doesn't change the shape of the world.
2. Only the client knows that a retry is the *same logical operation* as the original attempt. If the server generated the key, a retry would look like a brand-new request and get a new key, defeating dedup. Generating it before the first attempt guarantees all retries carry the same key.
3. First attempt: charge commits to Postgres, key written to Redis, response lost. Redis crashes and restarts empty. Client retries with the same key; server finds no dedup record, treats it as fresh, and charges again. The dedup record was less durable than the effect it guarded.
4. Two concurrent requests can both SELECT, both see the key absent, and both execute — the gap between check and write is a race window. Fixes: a unique constraint on the key column (INSERT, catch the violation) or a conditional write / `IF NOT EXISTS` in a distributed store. The storage engine, not application code, enforces atomicity.
5. Exactly-once delivery means the message is physically carried exactly once — impossible over an unreliable channel (Two Generals). Exactly-once effect means the business action happens exactly once despite possible duplicate deliveries — achievable by combining at-least-once delivery with idempotent dedup on the receiver.

</details>

---

## TL;DR

- Idempotent = repeating the operation leaves the same final state (`f(f(x)) = f(x)`); it's about state, not side effects or response codes.
- Sets, upserts, and delete-by-id are naturally idempotent; charges, increments, appends, sends, and webhooks are dangerous-on-replay and need deliberate protection.
- Reliable delivery is honestly at-least-once, so duplicates are routine — timeouts, crashes, LB retries, queue redelivery, double clicks.
- The idempotency-key pattern: client generates one stable key per logical operation before the first attempt and reuses it on every retry; server executes once and replays the stored result for duplicates.
- The check-and-claim must be atomic — unique constraint or conditional write, enforced by the storage engine, never SELECT-then-INSERT.
- The dedup record must be at least as durable as the effect it guards; ideally they commit in the same transaction.
- Retention window must comfortably outlive the worst-case retry (24 hours is a common payments choice); an expired key means a late retry re-executes.
- A duplicate gets the *same* response as the original success — never a 409/"already done" error, which creates retry loops.
- Exactly-once delivery is mathematically impossible (Two Generals, rung 5); exactly-once *effect* = at-least-once delivery + idempotent dedup, and it's what you build.
