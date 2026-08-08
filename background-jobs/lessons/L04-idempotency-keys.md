# Rung 4 — Idempotency: A Write Safe to Repeat

> **The real defense against at-least-once delivery**: making the work safe to repeat means a duplicate run is a boring no-op, not a disaster.

**Tier:** Novice  ·  **Lesson handle:** An on-paper conversion of one non-idempotent job to idempotent — the key and its derivation, the recording store, the exact atomicity/ordering, and a walkthrough of the concurrent double-run showing how one attempt loses cleanly.

---

## Intuition

Picture a nightclub with a hand-stamp at the door. The first time you walk in, the bouncer stamps the back of your hand with a violet ink circle. You pay your cover. You go inside. Later in the night you step outside for air, and when you try to walk back in, the bouncer glances at your hand, sees the stamp, and waves you through immediately — no cover charge, no argument. It doesn't matter whether you ask once or a dozen times. The stamp is the record. The result is always "you're in."

Now imagine the bouncer had no stamp, no list, no memory — just your verbal assurance. "I already paid." Maybe he believes you, maybe he doesn't. If two bouncers are working the door and you talk to both at once, you might pay twice. Or one bouncer might charge you while the other is already waving you through, and you end up half-inside with two contradictory outcomes.

The stamp is your idempotency key. The bouncer's ink is a uniqueness constraint. The nightclub's state — you being inside — is the effect. Once the stamp exists, every subsequent attempt to create that same effect is detected, stopped, and answered with the same "you're already in." The effect happened once. It will never happen twice.

This is the deal you make when you design an idempotent job. You stop asking "did I already do this?" as a free-form memory question and start asking "does the ink exist?" The answer to that question is a database record, and you check it not by reading-then-writing but by writing into a uniqueness constraint and letting the constraint do the checking for you. That shift — from a read-check-then-write pattern to a write-that-fails-gracefully — is the whole lesson.

---

## What's actually happening

### What idempotent means

The mathematical definition is clean: an operation is idempotent if applying it multiple times produces the same result as applying it once. More precisely, for an effect `f` and an input `x`, `f(f(x)) = f(x)`. The second application changes nothing.

The important word is *effect*. You are not promising that the function returns the same value every time — you are promising that the *state of the world* ends up in the same place whether you ran the operation once or ten times. A job that sends a welcome email is idempotent if the user ends up with exactly one welcome email in their inbox no matter how many times the job runs. A job that increments a counter is not idempotent by this standard, because running it ten times leaves the counter ten higher than running it once.

This distinction matters enormously in a background job system because, as Rung 3 established, at-least-once delivery is the default. The queue will re-deliver. The worker will re-run. The only question is whether the re-run is safe. If it is, a duplicate is a non-event. If it isn't, a duplicate is a bug.

### Naturally idempotent operations

Some operations are idempotent by their structure, without any extra machinery.

**Set-to-fixed-value.** If a job sets a record's `status` field to `"verified"`, running it ten times leaves `status` as `"verified"`. The tenth write is redundant but harmless. Compare this to a job that sets `status` based on a calculation that could produce a different answer on the second run — that is no longer naturally idempotent.

**Upsert by ID.** An upsert (insert-or-update keyed on a stable identifier) either creates the row or overwrites it with the same data. Running it twice creates one row, exactly as running it once does. This is why upserts are a go-to tool for idempotent jobs. If a job's whole purpose is to ensure a record exists with certain values, an upsert usually does that cleanly.

**Delete by ID.** Deleting a record that doesn't exist is typically a no-op (or at most a benign "not found"). Once the record is gone, it stays gone. Running the delete twice leaves the world in the same state.

What these share: the operation's definition already encodes "what the state should be," not "how to move the state by some delta." Set-to-value, not increment-by-one. Ensure-this-row-exists, not add-a-row.

### Operations that are not naturally idempotent

**Increment and decrement.** A job that runs `UPDATE accounts SET balance = balance - 50 WHERE id = 42` changes the world differently on the second run than on the first. Re-delivery means a double charge.

**Append.** A job that inserts a new row into a ledger table, adds an item to a list, or appends a line to a log creates two records if run twice. Even if both records are individually valid, their combined presence is wrong.

**Send.** A job that fires an email, sends an SMS, pushes a notification, or calls an external webhook applies an effect outside your database — one you cannot roll back. Running it twice sends twice. This is the class of operation where duplicate protection matters most, and also where it is hardest, because you cannot atomically write a dedup record and fire the external API in the same transaction.

**Charge.** Payment operations are the nightmare case. A double-charge is not just a data inconsistency; it is a customer-trust incident. These require explicit, deliberate idempotency design — and most payment APIs offer their own idempotency key mechanism for exactly this reason.

The pattern: non-naturally-idempotent operations move the world by a relative delta or trigger an irreversible external effect. To make them idempotent, you have to layer on machinery that detects "I already did this specific instance of work."

### The idempotency key

An idempotency key is a stable identifier that names one logical unit of work. Given the same key, the work should always be the same work. Given a different key, even if the inputs are nearly identical, it is different work.

Good keys come from the *business identity of the request*, not from anything generated at execution time:

- An **order ID** is a good key for a job that charges a customer and sends a confirmation. The order is the unit of work. Regardless of how many times the job is queued or re-delivered, the order ID is stable.
- A **request_id** provided by the caller at the time the work was initiated is a good key for an API-triggered job. The request_id was generated once, when the user's action happened, and it travels with every re-delivery.
- A **hash of the meaningful inputs** works when no natural ID exists. If you're sending a notification that a specific user reached a specific milestone on a specific date, `sha256(user_id + milestone_name + date)` is a stable key that will be the same on every re-delivery.

Bad keys are generated at the moment of execution:

- A **timestamp** is bad. The first attempt and the second attempt happen at different times and therefore generate different keys. Both will be treated as new work.
- A **random UUID generated per attempt** is bad for the same reason. Every run generates a fresh key, so every run looks like a new unit of work, and the dedup store never matches.
- A **random UUID generated once and stored on the job payload** is fine — the key was generated once at enqueue time and rides with every re-delivery unchanged.

The rule of thumb: if generating the key twice gives you the same string, it is a good key. If generating the key a second time could give you a different string, it is a bad key.

### Record the key as part of the effect

Here is the most important principle of the lesson, and the one most often violated in practice: **the idempotency key record is not a separate step you do before or after the real work. It is part of the real work.**

Many implementations try something like:

1. Look up the key in a dedup table.
2. If found, return early.
3. Do the real work.
4. Insert the key into the dedup table.

This looks reasonable. It is not. Step 1 and step 3 are not atomic. Between "not found" and "do the work," another worker can complete the same check, arrive at the same "not found" conclusion, and proceed to the same work. You get a double run. Between step 3 and step 4, the process can crash, leaving no dedup record even though the work was done — so the next re-delivery will do it again.

The correct design places the key insertion inside the same transaction as the effect (or uses an atomic operation that performs both). The key and the effect land together or not at all. There is no in-between state.

For database-backed effects, this is straightforward: open a transaction, write the effect, insert the key into the dedup table with a uniqueness constraint on the key column, and commit. If the key was already there, the commit fails with a unique constraint violation. The work did not happen (the transaction was atomic). You handle the violation as "already done" and return the prior result.

For external side effects — API calls, emails, payment charges — this atomicity is not available. You cannot wrap an HTTP call in a database transaction. This is the crack in the foundation that Rung 9 examines in depth. For now: the best you can do is record the key *before* firing the external effect, accept the risk of a crash between record and fire (which causes a no-op re-delivery), and accept the inverse risk of fire succeeding but the record failing (which causes a double-fire). Idempotency APIs on the external service are your protection against the second case.

### The read-then-write race and why a uniqueness constraint wins

Suppose you try the naive approach: before doing work, read the dedup table to check if the key exists.

```
Worker A: SELECT FROM dedup WHERE key = 'order-99' → not found
Worker B: SELECT FROM dedup WHERE key = 'order-99' → not found
Worker A: charge the card, insert key
Worker B: charge the card, insert key
```

Both workers read "not found" before either has written. Both proceed. The card is charged twice.

This is a classic **read-check-then-write race condition**, and it is a fundamental problem with any approach that separates the check from the write. You cannot fix it by reading "more carefully" or by adding a flag. The race is structural.

The fix is to move the check into the write by using a **uniqueness constraint**. The key column in your dedup table has a `UNIQUE` constraint (or is the primary key). Now:

```
Worker A: INSERT INTO dedup (key) VALUES ('order-99') → succeeds
Worker B: INSERT INTO dedup (key) VALUES ('order-99') → fails with unique constraint violation
```

The database's constraint enforcement is atomic. Exactly one INSERT succeeds. The other fails. The one that fails knows it lost the race and can return the prior result without doing any work. No double charge. No double send.

This is why the uniqueness constraint is not a performance optimization or a nice-to-have. It is the mechanism by which the concurrent double-run resolves to one winner. Without it, you have a race. With it, you have a clean, deterministic outcome: one winner, one loser, one effect.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant B as Worker B
    participant D as Dedup Store
    A->>D: INSERT key=order-99
    B->>D: INSERT key=order-99
    D-->>A: insert succeeded
    D-->>B: unique constraint violation
    Note over B: treat as done, return prior result
```
*The uniqueness constraint turns a read-check-then-write race into one clean winner and one clean loser.*

A similar atomic primitive exists in caches: `SETNX` in Redis (set-if-not-exists) is the same semantics — write the key only if it does not already exist, and report whether the write succeeded. If it did, you are the winner. If it didn't, you are the loser. One round-trip, no race.

### Returning the first result on the no-op path

When a duplicate attempt is detected, the losing worker should behave exactly as if it had done the work itself: return the same result the first worker returned, or at minimum signal "this work is complete" rather than "an error occurred."

In an HTTP context (an idempotent API endpoint, say), this means returning a 200 or 202 with the original response body, not a 409 or 500. The caller should not be able to tell the difference between "you did the work" and "the work was already done." Both mean "the outcome is the desired outcome."

In a background job context, this means the losing worker should ack the job normally and move on, not raise an exception that causes the job to be re-delivered again. A uniqueness constraint violation is not an error. It is a signal that the job is already done. Treat it that way.

One useful pattern: store the result of the first run alongside the key in the dedup record. When the second run detects a collision, it can retrieve and return that stored result directly. This ensures consistency even when the caller is comparing responses across re-deliveries.

---

## The workflow (copy this)

Follow these steps every time you convert a non-idempotent job to idempotent.

**1. Derive the key.**

Identify the business unit of work. What is the stable identity that says "this is the same logical operation, regardless of how many times it is attempted"? Write down the derivation explicitly:

- Prefer a natural ID already present in the payload (order ID, event ID, request_id).
- If none exists, compute a deterministic hash over the inputs that define uniqueness. Write down which fields go into the hash and in what order.
- Verify the derivation: run it on paper twice with the same inputs. Do you get the same key? Good. Can you get the same key with different logical operations (different orders, different users)? If yes, your key is not selective enough.

**2. Choose the store.**

Decide where dedup records live:

- A **uniqueness-constrained column in your application's main database** is the simplest and most reliable choice for jobs whose effect also lives in that database. Everything goes in one transaction.
- A **dedicated dedup table** (key, result, created_at, expires_at) is slightly more explicit and easier to prune.
- **Redis SETNX with a TTL** works for jobs that don't have a database effect to bundle — cache writes, external API calls, notifications. The TTL sets your retention window.

Think about retention: how old can a re-delivery be? A job re-delivered after a week is unusual but not impossible if a worker was down. Your dedup record needs to live at least as long as the maximum plausible re-delivery window. Prune older records on a schedule.

**3. Write the key inside (or atomically with) the effect.**

For database effects:

```
BEGIN TRANSACTION
  -- do the real work: charge, update, insert, etc.
  INSERT INTO job_dedup (key, result) VALUES (:key, :result)
    ON CONFLICT (key) DO NOTHING RETURNING id
  -- if the RETURNING id is null, a conflict occurred: work is already done
COMMIT
```

The real work and the key insert are in the same transaction. Either both land or neither does.

For effects outside the database (external API calls):

```
1. INSERT INTO job_dedup (key, status) VALUES (:key, 'pending')
   ON CONFLICT (key) DO NOTHING RETURNING id
   -- if no row returned: already done, return prior result, ack the job
2. Call the external API
3. UPDATE job_dedup SET status = 'done', result = :result WHERE key = :key
```

Acknowledge that a crash between steps 1 and 2 leaves a 'pending' record. On re-delivery, you need a policy for 'pending' records: how old is too old? If it's older than your job timeout, the first attempt probably crashed before completing — treat as retriable.

**4. On duplicate-key, treat as done and return the prior result.**

Catch the uniqueness constraint violation specifically (not all database errors). Look up the stored result. Return it. Ack the job. Do not log this as an error. It is normal and expected behavior. Optionally emit a counter metric "dedup_hit" so you can observe how often it happens.

**5. Prove the concurrent case.**

Before shipping, trace through the double-run scenario on paper:

- Two workers receive the same re-delivered job at the same instant.
- Both derive the same key.
- Both attempt to insert the key.
- One INSERT succeeds. The other gets a uniqueness constraint violation.
- The winning worker proceeds, completes the effect, commits.
- The losing worker catches the violation, looks up the result, returns it, acks.
- One effect. Both workers acked. Job removed from queue.

Walk this trace with a teammate or write it as a comment in your code. If you can't trace it cleanly, your atomicity is wrong somewhere.

---

## Produce the artifact

This is the idempotency design block. Fill it out on paper (or in a doc) before writing code for any job you're making idempotent. Keep it next to the implementation.

```
=== IDEMPOTENCY DESIGN BLOCK ===

Job name: ___________________________________

What the job does (one sentence):
___________________________________________

--- KEY ---
Key derivation:
  Inputs:       [e.g., order_id from payload]
  Formula:      [e.g., "order-{order_id}" or sha256({user_id}+{event}+{date})]
  Stable?       [yes/no — would running this derivation twice give the same key?]
  Selective?    [yes/no — could two logically different operations produce the same key?]

--- STORE ---
Dedup store:    [main-db table / dedicated dedup table / Redis SETNX]
Schema:         [e.g., key VARCHAR UNIQUE, result JSONB, created_at TIMESTAMP]
Retention:      [how long records live before pruning; e.g., 7 days]

--- ATOMICITY ---
Effect location:   [same DB as dedup? / external API?]
Atomicity method:  [single transaction / pre-insert then external call then update]
"Pending" records: [policy for records stuck in pending state]

--- COLLISION BEHAVIOR ---
On duplicate-key:   [catch which error code/exception?]
Prior result fetch: [how do you retrieve it?]
Return to caller:   [what does the losing worker return/ack?]

--- CONCURRENT DOUBLE-RUN TRACE ---
Step 1 (Worker A): ___________________________
Step 1 (Worker B): ___________________________
Step 2 (Worker A): ___________________________
Step 2 (Worker B): ___________________________
Outcome:           [one effect, both acked? yes/no]
Unsafe state possible? [yes/no — if yes, redesign]
```

Completing this block before coding forces you to think through every decision explicitly rather than discovering gaps at 2am when a job is double-charging customers in production.

---

## Pitfalls

**Pitfall 1: Read-check-then-write instead of atomic insert**

This is the most common mistake. The implementation reads the dedup table first, sees no record, and proceeds to do the work — then inserts the key afterward. As described above, two workers doing this concurrently both read "not found" and both proceed.

The tell: your dedup check is a `SELECT` followed (much later) by an `INSERT`, with real work in between.

Fix: Replace with a single `INSERT ... ON CONFLICT DO NOTHING` (or equivalent atomic primitive) that returns whether the insert succeeded. The check and the claim happen in one atomic operation.

**Pitfall 2: Deriving the key from something unstable**

The key is supposed to identify one logical unit of work. If it is derived from a timestamp, a random value generated per-attempt, or anything that changes between re-deliveries, every attempt gets a fresh key and is treated as new work. Your dedup store fills up with records that never match anything, and duplicates sail through.

The tell: your key derivation includes `Date.now()`, `Math.random()`, `uuid()` (called inside the job body, not stored in the payload), or any value that comes from the execution environment rather than the job payload.

Fix: Generate any random or time-based component of the key exactly once — at enqueue time, in the producer — and store it in the job payload. The key must be a pure function of the payload.

**Pitfall 3: Recording the key in a different transaction than the effect**

The job does its work (commits a database write, charges a card, whatever), and then — in a separate step outside the transaction — inserts the key into the dedup table. If the process crashes between the committed work and the key insert, the effect has happened but no dedup record exists. The next re-delivery will do the work again.

The tell: you see `db.commit()` or equivalent followed by `dedup.insert(key)` as a separate operation.

Fix: For database effects, the key insert goes inside the same `BEGIN ... COMMIT` block as the effect. Either both commit or neither does. For external effects where this isn't possible, accept the asymmetry and design your "pending" policy accordingly (see Step 3 in the workflow above).

**Pitfall 4: Using a non-unique column so both inserts succeed**

The dedup table exists, the key is written, but the `key` column has no uniqueness constraint. Two concurrent inserts of the same key both succeed because nothing stops them. The dedup table now has two rows for the same key, the SELECT that follows finds one of them, and the logic proceeds as if everything is fine — while two workers are both doing the work.

The tell: the dedup table schema lacks `UNIQUE` on the key column, or the `ON CONFLICT` clause is missing.

Fix: Add the uniqueness constraint. This is non-negotiable. The constraint is what makes the insertion atomic and race-free. Without it, the dedup table is decoration.

**Pitfall 5: Assuming idempotency at the app layer covers external side effects**

Your job correctly inserts the key atomically with its database effect. But the job also calls an external payment API or sends an email. You've made the database write idempotent, but the external call fires again on every re-delivery because it happens after the dedup check or the dedup check only gates the database work.

The tell: the job has a dedup check at the top but still makes external calls unconditionally below it — or the dedup check is in a method that wraps only the database writes.

Fix: The dedup check must gate all effects, including external ones. For external calls, use the idempotency-key mechanism the external API provides (pass your key as their idempotency header), and handle their "already processed" response gracefully. Note that true atomicity is impossible here — this is the problem Rung 9 addresses head-on.

**Pitfall 6: Treating a dedup collision as an error**

The job catches the uniqueness constraint violation and re-raises it as an unhandled exception, causing the job to fail and be re-delivered. Now every re-delivery fails with a "duplicate key" error. The dedup record is there, so the key never gets inserted again, but the exception keeps triggering re-delivery. You end up in an infinite failure loop despite having set up idempotency correctly.

The tell: you see a job in the dead-letter queue with error messages about unique constraint violations.

Fix: Catch the specific duplicate-key exception type before your general error handler and treat it as a success path. The losing worker should return the stored prior result and ack the job cleanly.

---

## Terms used

- **Idempotency** — the property that running an operation more than once has the same effect as running it once. The world ends up in the same state whether you ran the job one time or ten.

- **Idempotency key** — a stable identifier derived from the inputs that names one logical unit of work. The key is the same on every re-delivery of the same job, so duplicates can be recognized.

- **Naturally idempotent** — an operation (set-to-fixed-value, upsert by ID, delete by ID) that is safe to repeat with no extra machinery; the operation's structure already encodes "what the state should be" rather than "how much to move it."

- **Upsert** — an insert-or-update keyed by a stable identifier; a naturally idempotent write that either creates a row or overwrites it with the same data.

- **Uniqueness constraint** — a database constraint (UNIQUE index or primary key) that makes a second insert of the same key fail atomically. This is the mechanism that lets concurrent double-runs resolve to one winner without a race condition.

- **Dedup record** — the row inserted into the dedup store when work is first performed, recording that the key has been processed; subsequent attempts detect this record and skip the work.

- **Race condition** — a situation where the outcome depends on the relative timing of two concurrent operations; in this context, two workers both reading "not done" before either has written, then both proceeding to do the work.

- **No-op** — a second attempt that detects the work was already done (finds the dedup record) and returns the prior result without re-applying the effect.

---

## Going deeper

**Read:**

- The concept of idempotency in HTTP is explored in RFC 7231, which distinguishes safe methods from idempotent ones. Reading the RFC definitions (they're short) builds vocabulary that carries over directly to job design.
- Database documentation on `INSERT ... ON CONFLICT` (PostgreSQL calls it an "upsert" with `ON CONFLICT DO NOTHING` or `ON CONFLICT DO UPDATE`). Understanding the semantics at the database level cements why this is atomic in a way that a separate SELECT is not.
- Documentation on Redis `SETNX` and its successor `SET key value NX EX ttl`. The NX (not-exists) flag is the exact same semantics as a uniqueness constraint, applied to a cache store.

**Practice:**

Take three jobs from your current codebase (or invent three realistic ones) and run each through the idempotency design block:

1. A job that sends a "your order has shipped" email given an order ID.
2. A job that increments a user's lifetime purchase count by the order amount.
3. A job that creates a record in an external CRM when a new customer signs up.

For each: identify whether it is naturally idempotent, derive the key, choose the store, design the atomicity, and trace the concurrent double-run. Job 3 will be the hard one — there is no clean atomicity, and you will feel the gap that Rung 9 fills.

**Bridge to Rung 5:**

Idempotency answers the question "what happens if the job runs more than once?" Rung 5 asks the question that comes before: "when should the job run again?" Now that a repeated run is safe, you can design your retry policy with confidence. Rung 5 covers transient versus permanent failures, exponential backoff with jitter (so a flood of failed jobs doesn't stampede a recovering dependency when they all retry at once), and the retry budget — the hard ceiling that eventually stops a job from retrying forever and sends it to the dead-letter queue. Idempotency is the prerequisite for retrying aggressively; without it, every retry is a risk. With it, retrying is just persistence.
