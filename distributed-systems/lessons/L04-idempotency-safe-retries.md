# Idempotency: Making Retries Safe

> **The retry button is only as safe as the operation behind it**: retrying a charge is not the same as retrying a page load, and the difference is whether the operation was designed to survive being repeated.

**Tier:** Novice  ·  **Lesson handle:** A one-page idempotency scheme for a dangerous-on-replay operation (e.g., charging a card): key generation, server storage, the atomic check-then-act, retention window, and what a duplicate returns.

---

## Intuition

Picture a hotel elevator bank at checkout time. You press the up button. Nothing happens. You press it again. Still nothing. You press it four more times in rapid succession, jabbing with increasing conviction. When the elevator finally arrives, one elevator arrives — not six. It doesn't matter how many times you pressed the button; the system was designed so that each additional press does exactly nothing new. The button call is idempotent.

Now imagine a different machine: a vending machine that charges your card each time you press the button. You press once and the item doesn't drop (jammed). You press again, thinking it didn't register. The machine charges you twice. You press a third time. Three charges. Same intent — "give me one candy bar" — but the machine has no memory of having been asked before, so it executes the request fresh every time.

The vending machine is the model of almost every payment, notification, or state-mutating API that was never designed for retries. It faithfully executes the letter of each request with no awareness that this is the same logical operation being repeated. The result is a customer charged three times for one candy bar, three confirmation emails in their inbox, and a support ticket waiting to happen.

The lesson of rung 3 was: every call needs a timeout, and timeouts mean retries, and retries use exponential backoff with jitter. But the lesson rung 3 quietly deferred was: retrying is only safe if the operation can handle being run more than once. That deferral ends here.

The concrete pattern is called **idempotency key**. The client decides — before the first attempt — that "this payment to Acme Corp for $49 on behalf of user 9127" is a single logical operation. It generates a stable, unique identifier for that operation and sends it along with every attempt. The server sees the identifier, checks whether it has already executed this operation, and if it has, returns the stored result without doing anything new. If the identifier is fresh, it executes and stores. Either way, the caller gets back a result. Either way, the effect happens exactly once.

That is the entire pattern, in full. The rest of this lesson is the engineering precision needed to implement it without any of the several subtle traps that eat teams alive.

---

## What's actually happening

### Defining idempotency precisely

An operation is **idempotent** if applying it once produces the same state as applying it any number of times. The formal framing: `f(f(x)) = f(x)` for all valid inputs. Notice this is a statement about *state*, not about the number of network round trips or the number of times a function was called. The outcome is indistinguishable whether you ran it once or a hundred times.

This is not the same as "side-effect free." A DELETE request has a side effect — it removes a record — but deleting the same record twice produces the same final state (the record is absent). The second call might return a 404 instead of a 204, but the world is in the same shape. That makes DELETE-by-id idempotent by this definition.

It is also not the same as "safe." HTTP GET is considered safe (no intended side effect) and is idempotent. But those are two separate properties. An operation can be idempotent with side effects (DELETE, PUT) and an operation can be neither safe nor idempotent (POST that appends).

### Classifying operations: naturally idempotent vs dangerous-on-replay

Before reaching for an idempotency key, ask whether the operation needs one at all.

**Naturally idempotent operations** achieve the same final state no matter how many times they run:

- **Set to a value**: "Set user 99's email to alice@example.com." Running it ten times still leaves the email as alice@example.com. This is a PUT-style overwrite, and it is idempotent as long as you're setting to an absolute value (not incrementing or appending).
- **Delete by id**: "Delete order 8812." The first execution removes it; subsequent executions find nothing to delete. The state is the same.
- **Upsert**: "Create-or-update this record with these fields on this key." The semantics explicitly handle both the new-and-existing cases. By construction, running it twice lands on the same record with the same fields.
- **Fetch (GET)**: Reads do not mutate state (under normal conditions). Retrying a read is almost always safe. The caveat is reads that have side effects — a "mark as read" flag, an audit log entry, a rate-limit counter — which makes them behave more like the dangerous category.

**Dangerous-on-replay operations** mutate state in a way that accumulates:

- **Charge a card**: Each execution contacts the payment processor and initiates a new transaction. Two executions mean two charges. The customer is billed twice.
- **Increment a counter**: "Add 1 to this user's message count." Two executions add 2. The counter drifts away from truth.
- **Append to a log or list**: "Record that user 9127 viewed this page." Two executions record two views. Analytics are corrupted.
- **Send a transactional email or SMS**: "Email the user their receipt." Two executions send two emails. The user gets duplicate receipts and starts reporting your domain as spam.
- **Transfer funds**: Same as charge, but more obviously catastrophic.
- **Trigger an external webhook or third-party API call**: You have no control over what they do when called twice.

Any time you have a dangerous-on-replay operation, you need to bring idempotency to it deliberately. It will not happen by accident.

### Why at-least-once makes this non-optional

Rung 3 made the case for retries. This rung makes the case that retries without idempotency are a bug waiting to manifest.

The honest delivery semantic for any reliable messaging system is **at-least-once**: messages will not be permanently lost, but they may be delivered more than once. This is not a bug in the messaging system — it is a direct consequence of the two-army problem (previewed here, proven in rung 5). To confirm a message was received, the sender needs an acknowledgment. But what if the acknowledgment is lost? The sender must retry. Now the receiver has the message twice. There is no way to avoid this while also promising not to lose messages, without coordination that costs more than most systems want to pay.

So duplicates are not exceptional. They are routine. They happen when:

- A network request times out after the server finished but before the response arrived.
- A client crashes after sending but before receiving the acknowledgment.
- A load balancer retries a request to a second instance before the first instance responded.
- A message queue delivers a message, the consumer processes it, but acknowledgment of the consumer's side commit fails, so the broker re-delivers.
- A scheduled job runs concurrently on two workers due to clock skew.
- A human clicks "submit" twice before the browser disables the button.

Each of these is a normal, non-pathological event in a production system. At-least-once delivery means your business logic will see these duplicate events. The question is only whether your business logic was designed for it.

### The idempotency-key pattern

The idempotency-key pattern is the standard answer. Here is the full protocol:

**Client side:**

1. Before the first attempt of a logical operation, generate a key that uniquely identifies this operation. The key must be stable across retries — the same key for the same logical intent. A UUID4 generated fresh for each logical operation is the common choice.
2. Send the key with every attempt, typically in a request header (`Idempotency-Key: <value>`) or as a top-level field in the request body.
3. On retry (after timeout, error, or network failure), send the exact same key. Do not generate a new one; generating a new key means the server treats it as a fresh operation.
4. Accept the server's response whether it is the live result or the replayed stored result — they should be identical from the caller's perspective.

**Server side:**

1. On receiving a request, extract the idempotency key.
2. Look it up in a durable deduplication store.
3. **If found**: return the stored result immediately. Do not re-execute any logic. Do not charge the card, send the email, or touch the database row again.
4. **If not found**: execute the operation, store the result under the key, return the result.

That is the happy path. The engineering is in making steps 2 through 4 correct under concurrent load and partial failure.

### Where the dedup record must live

A critical and commonly misunderstood constraint: the deduplication record must be **at least as durable as the effect it guards**.

If the effect is a row written to a Postgres database, the dedup record should be written in the same transaction as that row. They commit together or neither commits. If the effect commits but the dedup record is lost (say, stored in an in-memory cache that crashed), then the next retry will find no dedup record, conclude it is a fresh operation, and execute again — a double charge.

If the effect is in a payment processor's system (external, not in your database), the dedup record must be written to your own durable storage before or atomically with confirming success to the caller. Because the payment processor is external, you can't include them in your transaction; the best you can do is record the idempotency key and the processor's transaction ID durably in your own database, then check for this record before making any call to the processor.

The general rule: **the dedup store must survive any failure scenario that could cause a retry**. If your service crashes and restarts, will the dedup record still be there? If the answer is "it was in memory and is now gone," you have a durability gap. Fill it.

### The retention window

You cannot keep dedup records forever. Storage has cost. The question is how long to keep them.

The answer is: **long enough to outlive any retry the client could send**. If your retry budget is 3 attempts over 30 seconds, you need the dedup record to survive at least 30 seconds after the first attempt. In practice, production systems keep idempotency records for longer — hours to days — to handle:

- Slow human-initiated retries (someone refreshes the page 10 minutes later)
- Delayed delivery from a message queue with a long visibility timeout
- Retry storms that take longer than expected to resolve
- Operations handed off to an async job queue where the queue's retry window is hours

The tradeoff is storage cost versus safety. A payment system might keep idempotency keys for 24 hours. A real-time messaging system might keep them for 10 minutes. The rule of thumb: be generous enough that no legitimate retry could arrive after the record expires. When a key expires and a late retry arrives, the server has no choice but to treat it as a fresh operation — which may charge the user again.

This is also the motivation for making the key semantically meaningful. If a key is "user:9127:order:8812:payment:v1", a late-arriving duplicate after the key expires will attempt a new charge, and the server can see from the semantic content that this user and order have already been charged, even without the dedup record. Pure UUID keys lose this fallback, but are simpler to generate without race conditions.

### The atomic check-then-act: the most important implementation detail

Here is the failure mode that trips teams who understand the pattern but implement it naively:

```
Thread A: Look up key X → not found
Thread B: Look up key X → not found
Thread A: Execute operation → write key X with result
Thread B: Execute operation → write key X with result (overwrite or conflict)
```

Two concurrent requests with the same idempotency key both checked "is this key present?" and both found it absent. Both proceeded to execute. The check-then-act was not atomic, so the race condition allowed two executions through.

This is why the check and the write must be an **atomic check-and-act**. The storage layer must enforce that only one writer can claim a given key. The two standard mechanisms:

**Unique constraint on the key column (relational databases):** Insert a row with the idempotency key as a unique-constrained column. The first insertion succeeds; the second gets a unique constraint violation. The second thread sees the violation, does not execute the operation, and instead reads back the result stored by the first thread. The database engine makes the atomicity guarantee.

**Conditional write (NoSQL / distributed stores):** Write to the dedup store with a condition like "only write if this key does not already exist." Many distributed stores support this natively (compare-and-swap, conditional put, `IF NOT EXISTS`). The first write succeeds; the second fails the condition and is rejected. The second thread reads the existing result.

In both cases, the storage engine is the enforcer of atomicity, not application code. Application code cannot safely implement a "check if absent, then write" sequence without this primitive, because any gap between the check and the write is a race window. The idiomatic phrase for this in database contexts is that the insert is **atomic with respect to the key**: the key either exists or it doesn't, and the transition from not-existing to existing is a single indivisible step.

### Exactly-once effect vs exactly-once delivery

At-least-once delivery plus idempotent dedup gives you **exactly-once effect**: the business action happens exactly once, even though the delivery machinery may have carried the message several times.

This is a different thing from **exactly-once delivery**, which would mean the message itself is carried exactly once and only once. That guarantee requires coordinated acknowledgment from both parties simultaneously — and rung 5 (The Two Generals Problem) will prove rigorously that no amount of acknowledgment achieves this over an unreliable channel. Two parties cannot simultaneously confirm shared knowledge over a lossy network. It is a mathematical impossibility.

So when you see a system advertised as offering "exactly-once semantics," read carefully. If it is a messaging system, it almost certainly means exactly-once effect (via at-least-once delivery + dedup at the consumer), not exactly-once delivery. The distinction matters when you're choosing where to place your dedup logic and what failure modes you're actually protected from.

The design goal is not to prevent duplicate messages from being sent. You cannot prevent that. The design goal is to ensure that duplicate messages do not cause duplicate effects. That is a property you can achieve, and it lives entirely on the server side in the form of an atomic check-then-act.

### The response side

There is one more dimension that practitioners often overlook. When the server detects a duplicate key and returns the stored result, what should the response look like?

The answer is: **the same response the original execution returned**, or something indistinguishable from it. The client retried because it didn't know whether the first attempt succeeded. The server returning "I already did this, here's the result" should look to the client like a successful response — the same HTTP status code, the same body shape, the same data. The client should be able to process it identically to a fresh success.

If the server returns a "you already did this" error code, the client has to write special-case logic to handle it. Worse, if the client doesn't handle it and treats it as an error, it might retry again — with the same key — and get the same "already done" response, potentially in a loop. Returning the stored result as a success response sidesteps all of this. The client gets its answer; it moves on.

---

## The workflow (copy this)

Use this decision tree for every write operation you design or review:

**Step 1: Classify the operation.**
Ask: "If this operation executes twice, does the second execution cause harm?" If no — it's naturally idempotent (a set, upsert, or delete-by-id) — proceed. If yes — it's dangerous-on-replay — continue to step 2.

**Step 2: Choose a key generation strategy.**
The client generates a UUID or similarly unique value before the first attempt. The key must:
- Be unique per logical operation (not per attempt; all retries of the same operation share one key)
- Be stable across retries of that operation (generate once, store it, reuse it)
- Be long enough to be globally unique (UUID4 is 122 bits of randomness; collision probability is negligible at any practical scale)

**Step 3: Attach the key to every request.**
Send it in the same request body or header field each time. Document the field name — for HTTP APIs, `Idempotency-Key` is the widely-used convention. For message queues, a `message_id` or `dedup_id` field in the message envelope is common.

**Step 4: On the server, implement atomic check-then-act.**
Use a unique constraint in your database or a conditional write in your store. The sequence:
1. Attempt to insert the key into the dedup table (or perform a conditional put).
2. If the insert fails with a unique violation (or the conditional put fails), the operation was already executed. Read and return the stored result.
3. If the insert succeeds, execute the operation, write its result to the dedup record, commit both atomically (same transaction or same write batch), and return the result.

**Step 5: Decide on a retention window.**
Pick a window that comfortably exceeds your retry timeout and the maximum observable latency in your retry logic. For most systems, 24 hours is conservative and safe. For high-throughput systems where storage is a concern, tune downward based on your actual retry budget.

**Step 6: Define what a duplicate response looks like.**
Document that the server returns the stored result — same shape, same status code — on a duplicate. Ensure calling code handles this response identically to a fresh success.

**Step 7: Verify durability alignment.**
Confirm: can the dedup record be lost while the effect survives? If yes, you have a durability gap. The dedup record must commit at the same time as the effect it guards.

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

Fill this out before writing a single line of implementation code for any dangerous-on-replay operation. The template forces every design decision into the open before they become production bugs.

---

## Pitfalls

**Pitfall 1: Dedup store less durable than the effect**

The tell: the idempotency key is written to an in-memory cache (Redis without persistence, or a local map), while the effect is written to a durable relational database. After a crash and restart, the cache is empty but the database row is committed.

Fix: the dedup record must survive everything the effect survives. If the effect is in Postgres, the dedup record goes in Postgres, in the same transaction. If the effect is in an external payment processor, the dedup record goes in your database, committed before or atomically with confirming success. Mismatched durability between the dedup record and the effect is the single most dangerous implementation error in this pattern.

**Pitfall 2: Non-atomic check-then-act**

The tell: server code reads "SELECT id FROM dedup_keys WHERE key = ?", checks the count, and if zero, proceeds to execute. Two concurrent requests with the same key both read zero and both execute.

Fix: replace the SELECT-then-INSERT with a single INSERT with a unique constraint. Let the database enforce exclusivity. The unique constraint violation is not an error to log as unexpected — it is the normal signal that this operation was already handled. Catch it, read the stored result, return it.

**Pitfall 3: Client reusing keys across logically distinct operations**

The tell: the client has a static idempotency key (hardcoded, or generated once per session and reused for every call). The first operation succeeds and stores its result. The second, different operation sends the same key. The server finds the key, returns the first operation's result, and the second operation never executes.

Fix: keys must be generated per logical operation, not per session or per call type. "I want to charge user 9127 for order 8812" is one logical operation; "I want to charge user 9127 for order 8813" is a different logical operation and requires a different key. UUID4 generation at the moment the logical operation is created (before the first network attempt) is the right approach.

**Pitfall 4: Keys expiring before retries stop**

The tell: retention window is set to 60 seconds to save storage. A client experiences a 90-second outage and begins retrying at second 91. The key has expired. The server treats the retry as a fresh operation and charges again.

Fix: set the retention window to be meaningfully longer than the maximum realistic retry window, including worst-case backoff. If exponential backoff with jitter could produce a last retry at 5 minutes, the retention window should be at least 30 minutes (6x safety factor is not unreasonable). For payment operations, 24 hours is the industry norm. The storage cost of a row per transaction per day is trivial compared to the cost of a doubled charge.

**Pitfall 5: Assuming read-only operations are always safe to retry without consideration**

The tell: engineers treat all GETs as free to retry unconditionally, because "they don't write anything." But the operation has side effects: it increments a view counter, records an audit log entry, charges a per-read API fee, or triggers "you have viewed this item 5 times" email logic.

Fix: classify operations by their actual semantics, not their HTTP method. If a read has meaningful side effects, treat it as dangerous-on-replay. Consider whether those side effects should be deduped, or whether idempotency is the wrong tool and instead the side-effect logic should be rate-limited or deduplicated at a different layer.

**Pitfall 6: Returning an error response on a duplicate instead of the stored result**

The tell: the server detects a duplicate key and returns HTTP 409 Conflict (or some custom "already processed" error). The client, encountering a 409, retries with exponential backoff. Gets another 409. Retries again. This loop continues until the key expires or the client gives up, at which point the client either fails the operation or generates a new key and executes again.

Fix: on detecting a duplicate, return the same HTTP status and response body as the original execution. The client is asking "did this work?" and the answer is "yes, here is the result" — not "you already asked me this, which is an error." Treating duplicate detection as a client error inverts the semantics of the pattern and creates retry loops.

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
The most concrete published treatment of this pattern is in Stripe's engineering documentation and blog. Their API uses `Idempotency-Key` headers extensively, and their writing on the subject covers exactly-once semantics, key generation, and response caching with production detail. Even if you do not use Stripe, the design rationale generalizes completely.

The "outbox pattern" (sometimes called the transactional outbox or inbox/outbox pattern) is the industrial-strength version of the dedup record concept for event-driven systems. Look it up after this lesson — it solves the specific problem of atomically committing a business state change and a message (or dedup record) in the same transaction when the message broker is external.

**Practice:**
Take any existing service you work on that has a dangerous-on-replay operation (a payment, an email send, a counter increment). Draw the sequence diagram for: first attempt succeeds, response lost in transit, client retries. Does the second attempt execute the operation again? What would need to change for it not to?

Implement the idempotency scheme one-pager for that operation. Even if you do not implement the code today, filling in every field of the template will expose your current durability assumptions and likely reveal at least one gap.

**Bridge to rung 5 — The Two Generals and Honest Guarantees:**
This lesson said exactly-once delivery is impossible and deferred the proof. Rung 5 gives you that proof in the form of the Two Generals Problem: two armies cannot coordinate an attack via messengers over a lossy channel, no matter how many acknowledgments they exchange. Every acknowledgment requires its own acknowledgment, and the chain never terminates with guaranteed shared knowledge.

The direct implication for your systems: there is no amount of acknowledgment that gives both sides certainty the message was received and acted on exactly once. One party always holds a residual doubt. This is not a solvable engineering problem — it is a mathematical fact about communication over unreliable channels. Rung 5 names the three honest delivery semantics (at-most-once, at-least-once, exactly-once effect) and shows why the third is a product of design on top of the second, not a property the channel can deliver.

Understanding this proof changes how you read marketing copy about "exactly-once messaging" and how you challenge distributed system designs that promise guarantees no system can actually provide.
