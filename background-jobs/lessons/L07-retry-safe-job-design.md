# L07 — Designing Jobs So a Retry Can't Corrupt Data

> **The crash is not a bug, it's the weather**: partial failure is the normal operating condition of any background job system, and your job design is the raincoat.

**Tier:** Advanced  ·  **Lesson handle:** A rewrite of one multi-step job to be re-entrant (steps ordered, each marked idempotent-or-guarded with its key, worst crash point shown surviving a re-run) plus an outbox redesign of one dual-write (outbox row contents, what commits together, idempotent relay).

---

## Intuition

Imagine you are following a recipe for a dinner party. It is a big recipe — twelve steps, some of them irreversible. You crack the eggs, you fold in the chocolate, you pour the batter, you slide the pan into the oven. Halfway through, your phone rings and you get yanked out of the kitchen entirely. Maybe the power cuts out. Maybe you just black out from excitement about the dinner party. Either way, you come back later with no memory of exactly where you were.

Now you face a choice. You can start the whole recipe over from the top — which means cracking eggs you already cracked, adding flour you already measured, doing everything twice and ending up with a completely wrong ratio. Or you can have a system: after every completed step, you put a checkmark next to it in the margin of the cookbook. When you come back, you scan down to the first unchecked step and pick up exactly there. You do not crack the eggs again. You do not add the sugar twice. You resume.

That is re-entrancy. And the checkmarks are checkpoints.

There is a second problem in the recipe metaphor that is even trickier. At step nine, you have to call the catering company to order more napkins, AND you have to write the order in your house ledger so you remember you owe them money. You write it in the ledger. The phone rings again — pulled away before you dial. Now your ledger says you ordered napkins, but you never actually called. Your local record and the outside world are out of sync, and the gap between them is going to cause a problem at the dinner party.

This is the dual-write problem. You cannot make "update the ledger" and "call the caterer" happen atomically. They are two separate things. The only solution is to write your intent in the ledger first, as part of the ledger update, and have someone else — a reliable assistant who checks the ledger regularly — make the call on your behalf. If the assistant gets interrupted, they just call again. As long as the caterer's system is idempotent (ordering the same napkins twice does nothing extra), everyone ends up in the right state.

That assistant checking the ledger is the relay. The intent row they read from is the outbox. This lesson is about both of these tools.

---

## What's actually happening

### Partial failure as the normal case

When you write a background job, the mental model most developers carry is a straight line: the job starts, runs every step, and finishes. The reality is that this straight line is only one of many possible outcomes, and in production systems over time it is not even the most common one.

Workers get killed by their orchestrator doing a rolling deploy. The machine running the worker is preempted by the cloud provider. A downstream database takes too long to respond and the job's own timeout fires. The process hits an out-of-memory condition on step three and the OS terminates it. The network between the worker and the queue drops for ten seconds, long enough for the visibility timeout to expire, and a second worker picks up the same job while the first is still mid-flight.

In every one of these scenarios, the queue sees an unacknowledged job and re-delivers it. The job starts again from the top. If your job is five steps long and you were on step four when you died, you now run steps one through three again before you get back to where you were. If any of those early steps have side effects — a charge to a payment provider, an email to a user, a record insert — you run those side effects twice.

This is not edge-case territory. In a system processing thousands of jobs per day, re-delivery happens regularly. Designing jobs that break on re-delivery is designing jobs that break in production. You have to flip the mental model: partial failure is normal. Re-runs are expected. Your job must be designed with re-runs in mind from the first line.

### Re-entrancy: every step earns its checkmark

A job is re-entrant when running it from the beginning, at any point in its lifecycle, is safe. The two mechanisms that give you re-entrancy are natural idempotency and guarded checkpoints.

**Natural idempotency** means the step itself cannot produce a harmful duplicate, no matter how many times you run it. Setting a status field to a fixed value is naturally idempotent — calling `UPDATE orders SET status = 'processing' WHERE id = ?` ten times in a row leaves the row in exactly the same state as calling it once. Deleting a record by ID is naturally idempotent — if it is already gone, the delete is a no-op. Upserting by a unique key is naturally idempotent. These steps need no special protection; you can run them freely.

**Guarded checkpoints** are what you need for steps that are not naturally idempotent. The guard is a recorded marker: before executing the step, check whether a completion record exists for it. If it does, skip the step and move on. If it does not, execute the step and then write the completion record — ideally in the same atomic operation (a database transaction that does the work and records the checkpoint together). On a re-run, the step checks the record, finds it, and short-circuits without duplicating the side effect.

The checkpoint record can live anywhere that survives the crash: the primary database, a Redis key with an appropriate expiry, a row in a dedicated job-steps table. The key insight is that the check-and-record must be atomic. If you execute the step and then write the checkpoint in a second operation, a crash between the two leaves you without the checkpoint, and the next re-run duplicates the side effect. Always commit the "this step happened" evidence at the same moment you commit the step's effect.

A practical form of the checkpoint key is `{job_id}:{step_name}`. The job ID is already stable and unique per logical unit of work (not per worker execution — if the same logical job is re-queued and given a new execution ID, use the logical ID, not the execution ID). The step name makes it specific. Together they give you a slot that a re-run can probe before touching the outside world.

### Ordering: put expensive and irreversible effects last

Within a re-entrant job, ordering matters. You have steps that are cheap and easily reversed, and steps that are expensive, irreversible, or have side effects visible to the outside world. Your goal is to make the most dangerous steps as late as possible in the sequence, and the most reversible steps first.

Here is why: if a crash happens, the job re-runs from the top. Every step that ran before the crash runs again. The steps that ran before the expensive/irreversible effect are therefore the ones most likely to be re-run. If those early steps are all cheap and naturally idempotent (load the record, validate the state, compute derived values), re-running them costs almost nothing. If you put the charge-the-credit-card step first and the write-to-database step second, a crash after the charge but before the write means you charged the card, have no record of it, and will charge it again on re-run.

The heuristic: arrange steps roughly in this order.
1. Read and validate (cheap, naturally idempotent — you are only reading).
2. Prepare and compute (no side effects, deterministic, cheap to redo).
3. Write to your own database (guarded by a uniqueness constraint or checkpoint).
4. Call external services or publish events (the most dangerous, most guarded, last).

Calling an external service is dangerous because you do not control what happens on their end. They may charge money, send messages, trigger their own workflows. If that call succeeds but you crash before acknowledging the job, you will call them again. This is why external calls must always be guarded by an idempotency key that you include in the request, and why that key must be stable across re-runs — derived from the job's logical identity, not generated fresh on each execution.

Putting the external call last also minimizes the blast radius of the worst scenario: even if you do end up calling the external service twice, every database write that your own system depends on has already happened and been committed. Your internal state is consistent. The duplicate external call is the only thing to clean up.

### The dual-write problem

There is a specific pattern that trips up even careful engineers: writing to your database and then publishing a message or calling an external API as two separate operations, with no shared transaction spanning both.

The code looks innocent. You update the order record to "shipped." Then you publish a `order.shipped` event to your message queue so downstream services can react. Two lines of code, clear and straightforward. But those two lines are not atomic. Between them is a gap. Into that gap, a crash can fall.

If the crash happens after the database write but before the publish: your database says "shipped," your downstream services never hear about it. They are out of sync indefinitely, until something manually reconciles them or someone notices the discrepancy.

If you try to solve this by publishing first and writing second: now the inverse is possible. Downstream services react to an event for a shipment that your database does not yet reflect. Worse — if the database write fails, you have already told the world about something that did not actually happen.

There is no ordering that makes two separate operations atomic. This is not a question of trying harder. It is a consequence of the fact that a database commit and a network publish are two fundamentally different operations that cannot be made to succeed or fail together.

The only escape is to not have two separate operations in the first place.

### You cannot make a commit and a network publish atomic

It is worth sitting with this constraint for a moment, because the temptation to paper over it is strong. You might think: what if I wrap both in a distributed transaction? Distributed transactions exist (two-phase commit and similar protocols), but they carry enormous complexity, can stall when participants fail, and are generally not supported between a relational database and a message broker. Most production systems do not and cannot use them.

You might think: what if I use the message broker's transactional API, which some brokers offer? Some brokers do allow you to participate in a distributed commit, but this only works if your database driver also participates, and the operational complexity tends to be severe.

The clean solution is something different entirely. Instead of trying to make two systems agree atomically, you reduce the problem to one atomic operation: the database write. Then you let a separate process handle the publishing, without requiring the original transaction to be open.

### The transactional outbox

The transactional outbox is the pattern that solves the dual-write problem without distributed transactions.

The idea is simple. You add an `outbox` table to your database. When your business logic wants to publish an event or trigger an external call, instead of publishing directly, it inserts a row into the outbox table describing the intent. This insert happens inside the same database transaction as the state change it corresponds to. The transaction commits both the state change and the outbox row together, or rolls back both. The two are now atomic — because they are both local database operations.

The outbox row contains everything needed to publish the event later: the topic or queue to publish to, the message payload, the idempotency key for the publish, and a `sent_at` column that starts null.

A separate process — the relay — runs independently and continuously. It queries the outbox for rows where `sent_at IS NULL`. For each such row, it publishes the message to the external system, then marks the row `sent_at = now()`. If the relay crashes between publishing and marking, it will re-read the unsent row on the next run and publish again. This is at-least-once publish. The consumer of those messages must be idempotent, just as any consumer of an at-least-once queue must be.

The relay should mark the row sent using a conditional update: `UPDATE outbox SET sent_at = now() WHERE id = ? AND sent_at IS NULL`. This is naturally idempotent — if two relay instances race, the second update affects zero rows and produces no double-mark.

The result is a system with a clear safety property: the state change and the event intent are always consistent, because they committed together. The publish is eventually consistent — there is a lag between the state change and the downstream notification — but the lag is bounded and the system is never permanently inconsistent.

This is why the outbox is worth the added complexity. Without it, you are one crash away from a permanent, silent divergence between your database and your downstream systems. With it, the worst case is a delayed publish, not a missed one.

```json
{
  "id": "5b1e2f0a-...",
  "topic": "order.shipped",
  "payload": { "orderId": "ord_9f13", "shippedAt": "2026-08-07T14:02:00Z" },
  "idempotencyKey": "ord_9f13:shipped",
  "sentAt": null
}
```

One common implementation variation uses change-data-capture (CDC): rather than polling the outbox table with queries, a CDC tool reads the database's replication log and emits events for every insert into the outbox table. This removes the polling overhead and reduces latency. However, polling works correctly and is simpler to set up and reason about; CDC is an optimization worth considering once the polling approach is working well.

---

## The workflow (copy this)

Use this process whenever you are writing or auditing a multi-step background job.

**Step 1: List every step.**
Write out each step the job takes, in the order it currently runs, as a numbered list. Be specific — "validate the order" and "write the order to the DB" and "charge the payment method" are three steps, not one.

**Step 2: Mark each step idempotent or guarded.**
For each step, decide: is it naturally idempotent (upsert, set-to-fixed-value, read-only)? Or does it require a checkpoint guard? For guarded steps, name the checkpoint key you will use, which should be `{job_logical_id}:{step_name}` or equivalent.

**Step 3: Find the worst crash point and verify resume behavior.**
Imagine the worker is killed after each step, one at a time. For each crash point, trace what happens on re-run: which steps are skipped (checkpoint found), which are re-executed (idempotent), which would be dangerous (no checkpoint, not idempotent). Any step that lands in the dangerous column must be fixed before you move on.

**Step 4: Reorder steps by reversibility.**
Reads and validations first. Internal database writes next. External calls and publishes last. If you find an external call early in the sequence with no idempotency guard, move it later and add the guard.

**Step 5: Locate any dual writes.**
Search the job code for patterns where a database write is followed by a publish, an HTTP call to an external service, or any operation that has an effect outside your database. Each of these is a potential dual-write.

**Step 6: Move the emit into an outbox row sharing the state-change commit.**
For each dual write you found, refactor the publish into an outbox insert. Define the outbox row: what table it goes into, what columns it carries (topic, payload, idempotency key, sent_at), and that it is inserted inside the same transaction as the state change. Remove the direct publish from the job.

**Step 7: Define the relay.**
Specify how the relay runs (separate process, triggered on a schedule or continuously), how it queries for unsent rows, how it publishes, and how it marks rows sent idempotently. Specify what the consumer must do to handle at-least-once delivery from the relay.

---

## Produce the artifact

Below are two templates. Fill them in for the job you are making re-entrant.

### Template A: Re-entrant step table

```
Job: <job name>
Logical job ID field: <e.g. order_id, request_id>

| # | Step name            | Naturally idempotent? | Guard type      | Checkpoint key                        | Safe to re-run? |
|---|----------------------|-----------------------|-----------------|---------------------------------------|-----------------|
| 1 | <step description>   | yes / no              | none / checkpoint / uniqueness | <job_id>:<step_name> or N/A | yes / no → fix  |
| 2 | ...                  |                       |                 |                                       |                 |
...

Worst crash point analysis:
- Crash after step N: re-run behavior is <...>
- Worst case: crash after step <N> — because <reason>. Mitigation: <checkpoint / reorder>.
```

### Template B: Outbox redesign block

```
Dual write identified:
  State change:   <table and operation, e.g. UPDATE orders SET status = 'shipped'>
  Original emit:  <publish to topic X / POST to URL Y>

Refactored transaction (commits atomically):
  Operation 1:    <UPDATE orders SET status = 'shipped' WHERE id = ?>
  Operation 2:    INSERT INTO outbox (id, topic, payload, idempotency_key, sent_at)
                  VALUES (
                    gen_random_uuid(),
                    '<topic name>',
                    '<JSON payload>',
                    '<stable key, e.g. order_id + :shipped>',
                    NULL
                  )
  Commit:         both operations succeed together or neither does.

Relay definition:
  Process type:   <polling loop / CDC consumer>
  Query:          SELECT * FROM outbox WHERE sent_at IS NULL ORDER BY created_at LIMIT <N>
  Publish:        <to topic/queue, using idempotency_key as message dedup key>
  Mark sent:      UPDATE outbox SET sent_at = now() WHERE id = ? AND sent_at IS NULL
  On crash:       re-reads unsent rows, republishes — at-least-once publish.
  Consumer requirement: idempotent on idempotency_key.
```

---

## Pitfalls

**Pitfall 1: Assuming a job runs start-to-finish atomically.**
The tell: a job that has never been tested under a mid-run kill signal, or code that has no checkpoints because "it should only take a second." Developers assume atomicity because the happy path always completes. But the queue's at-least-once delivery guarantee exists precisely because completion is not guaranteed, and every job that lacks re-entrancy is a corruption waiting to happen when the next deploy, OOM, or timeout strikes.
Fix: treat every step as a potential last step. Design the job so that stopping after any step and starting over from step one produces the same final state.

**Pitfall 2: A non-idempotent step with no checkpoint in the middle of the job.**
The tell: a step that calls a third-party service, inserts a record without a uniqueness constraint, or sends a notification, sitting between steps that have checkpoints before and after it. The checkpoints on either side create a false sense of safety — the dangerous step in the middle is still unprotected.
Fix: every non-idempotent step must have its own guard, regardless of what surrounds it. The checkpoint for step three does not protect step three-and-a-half.

**Pitfall 3: Doing the expensive or irreversible effect first.**
The tell: a job that charges a payment, sends an SMS, or updates an external inventory system in its first or second step, then writes its own database record afterward. The reasoning is usually "get the hard part done first," but this puts the most dangerous operation at the point of highest re-run probability.
Fix: reorder so every external call with real-world consequences is the last thing the job does, after all internal state is safely committed and checkpointed.

**Pitfall 4: Dual write with no outbox — database and downstream drift silently.**
The tell: code that does `db.update(...)` followed by `queue.publish(...)` or `http.post(...)` as two sequential lines with no shared transaction and no retry logic on the publish side. This is the most common source of subtle, hard-to-diagnose inconsistencies in job-heavy systems.
Fix: move the publish intent into an outbox row inserted in the same transaction as the state change. Never publish directly from inside a job that also writes to the database in the same logical operation.

**Pitfall 5: A relay that publishes without marking sent — publishes forever.**
The tell: relay code that queries for unsent rows, publishes them, and then does not update `sent_at` — or updates it in a separate, non-atomic step that is easy to skip. The next relay run picks up the same rows again. The consumer receives a stream of duplicates.
Fix: always mark the row sent immediately after a successful publish, using a conditional update (`WHERE sent_at IS NULL`) so a concurrent relay run that also published the same row does not double-mark. The relay loop must be: publish, then mark sent, always.

**Pitfall 6: Treating the outbox relay as exactly-once instead of at-least-once-plus-idempotent-consumer.**
The tell: a relay implementation described as "so the consumer only ever gets each event once," or a downstream consumer that has no deduplication logic because "the outbox handles it." The outbox guarantees at-least-once publish, not exactly-once. A crash between publish and mark-sent will cause a re-publish on the next relay run.
Fix: design consumers of outbox-relayed events to be idempotent, keyed on the same idempotency key the outbox row carries. The outbox eliminates the lost-event problem; it does not eliminate the duplicate problem. That is the consumer's job, and it is a tractable one.

---

## Terms used

- **Partial failure** — a multi-step job dying partway through, leaving some steps done and some not; treated as the normal case, not an exception.
- **Re-entrant** — a job designed so that starting it over from the beginning at any point is safe, via idempotent steps and checkpoints.
- **Checkpoint** — a recorded marker of progress within a multi-step job so a re-run resumes from the last completed step instead of restarting. The marker is committed atomically with the step's effect, and checked before re-executing the step on a re-run.
- **Dual-write problem** — writing to your database and then publishing a message or calling an external API as two non-atomic operations, so a crash between them leaves them inconsistent.
- **Transactional outbox** — a table written in the same transaction as a state change to record a side-effect intent, later published at-least-once by a relay, solving the dual-write problem.
- **Relay (dispatcher)** — the separate process that reads the outbox and publishes its events at-least-once, marking them sent idempotently.
- **Atomicity** — the property that a set of operations either all succeed or all fail together; there is no in-between state visible to observers.
- **At-least-once publish** — the guarantee the relay provides: every outbox row will be published, possibly more than once if the relay crashes between publish and mark-sent.
- **Idempotency key** — a stable identifier (order ID, request_id, hash of inputs) that names a unit of work so repeats can be recognized and made no-ops.
- **Naturally idempotent** — an operation (set-to-fixed-value, upsert by ID, delete by ID) that is safe to repeat with no extra machinery.
- **No-op** — a second attempt that detects the work was already done and returns the prior result without re-applying the effect.
- **Re-delivery** — the queue handing the same job to a worker again because it could not confirm completion.
- **Blast radius** — how much damage a wrong outcome (here, a duplicate run or a failure) causes; used to prioritize which jobs need the most protection.

---

## Going deeper

**Read:**
- Search for "transactional outbox pattern" alongside the name of your database. Postgres implementations often use a dedicated table with `FOR UPDATE SKIP LOCKED` on the relay query to prevent concurrent relay instances from double-publishing. Understanding this locking pattern is important for writing a relay that is both correct and performant.
- Read about change-data-capture (CDC) as an alternative to polling-based relays. CDC tools read the database replication stream and can emit outbox events with much lower latency than a polling interval allows. The tradeoff is operational complexity: you now depend on the replication stream's availability and lag.
- Look into how saga patterns handle long-running multi-step workflows where each step has compensating transactions. Sagas are re-entrant job design taken to its logical conclusion for complex distributed workflows — each step is a separate job, each with its own idempotency key and its own compensating step if the saga must unwind.

**Practice:**
- Take a four-step job from your current codebase (or design a hypothetical one: validate user, create subscription record, charge payment, send welcome email). Fill in Template A above. Find the worst crash point. Now reorder to push the dangerous step as late as possible.
- Identify one place in your codebase or in a design you are familiar with where a database write is followed by a publish or external call. Draft the outbox redesign using Template B. What would the relay query look like? What would the consumer need to check for deduplication?

**Bridge to Rung 8:**
Everything you have built here — re-entrant steps, checkpoints, ordered effects, the outbox — applies to jobs that fire because something happened: an event, a request, a workflow step completing. Rung 8 adds a new failure axis: time. When a job fires on a schedule, you gain new ways to break things. Two instances of the same cron job can overlap and step on each other. The scheduler can go down and come back up with no memory of what it missed. A clock transition can cause a job to fire twice in the same logical window or not at all. All of the re-entrancy thinking from this rung still applies — and you need an additional layer on top: expiring locks to prevent overlapping runs, explicit policies for missed ticks, and time-window idempotency keys so a double-fire in the same hour does not double-count. That is what Rung 8 is about.
