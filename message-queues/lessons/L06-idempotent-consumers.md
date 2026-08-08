# Lesson 6 — Idempotent Consumers

> **The practical reply to "we run at-least-once":** design every handler so that receiving the same message twice produces exactly the same outcome as receiving it once.

**Tier:** Intermediate  ·  **Lesson handle:** A non-idempotent handler rewritten to be idempotent — idempotency key chosen, dedup mechanism selected, check placed relative to the side effect, retention window set.

---

## Intuition

Picture a subway turnstile at rush hour. Each passenger has a single-use paper ticket with a unique barcode. When you scan it, the gate opens and a record of that barcode is written to a log. If the scanner glitches and reads your ticket a second time before the gate swings shut, nothing bad happens — the system looks up the barcode, sees it already processed, and simply does not open the gate again. You do not get charged twice. You do not get two rides. The second scan is a no-op.

Now imagine the turnstile had no memory. The second scan would open the gate a second time. Your account would be debited twice. A free rider could walk behind you and save a fare. Every scan is independent; there is no sense of "I already handled this one."

Your message consumers are those turnstiles. The broker — whether it is RabbitMQ, SQS, or Kafka — promises at-least-once delivery. That promise is a polite way of saying: under certain perfectly ordinary conditions (network hiccup, consumer restart, rebalance, long processing time causing a visibility timeout to expire) the broker will hand you the same message more than once. It does not do this to be malicious. It does this because the only alternative — guaranteeing at-most-once — would mean discarding messages on uncertainty, which is almost always worse.

So the turnstile analogy is not a metaphor for exotic edge cases. It is the description of how your system will behave every day in production. The question is not whether a message will be delivered twice. The question is whether your handler is the kind of turnstile that remembers.

---

## What's actually happening

### The two families of operations

Before writing a single line of idempotency code, you need to classify the operation your handler performs. There are two families, and they require completely different levels of effort.

**Naturally idempotent operations** are those where applying the same change multiple times leaves the system in the same state as applying it once. The poster child is a status update: `UPDATE orders SET status = 'PAID' WHERE order_id = 'ord-123'`. If this runs five times, the row ends up with `status = 'PAID'`. Same result every time. Similarly, an upsert keyed on a stable business ID — `INSERT INTO user_profiles ... ON CONFLICT (user_id) DO UPDATE SET ...` — is naturally idempotent because the second run finds the row and updates it to the same values. Deleting a resource by ID is naturally idempotent; the second delete either finds nothing or finds the same row and removes it. Setting a configuration flag to `true` is naturally idempotent. These operations require no special machinery. If your entire handler is composed of naturally idempotent operations, you are already done. Write a brief comment noting that fact and move on.

**Non-idempotent operations** are those where applying the same change multiple times diverges from applying it once. The damage accumulates. An `UPDATE accounts SET balance = balance + 50 WHERE account_id = 'acc-7'` run twice credits the account by a hundred dollars. An `INSERT INTO order_items (order_id, sku, qty) VALUES (...)` run twice creates two rows — possibly without a constraint to catch the duplicate. Sending a transactional email run twice triggers two emails landing in the customer's inbox, making your product look broken. Calling a third-party payment gateway with the same charge twice results in a double charge. These operations require active idempotency engineering. The rest of this lesson is about how to do that.

### The core move: stable ID, memory, skip

Every idempotency scheme reduces to three steps regardless of implementation:

1. Attach a stable, unique identifier to the unit of work.
2. Remember which identifiers have already been processed.
3. When a message arrives, check the memory before acting. If the ID is already there, skip the side effect and acknowledge the message.

This sounds simple. The engineering lives entirely in the details of each step.

### Choosing the right idempotency key

The idempotency key is the stable, unique identifier from step one. There are two sources for it.

A **natural key** comes from the business domain and is already meaningful. A payment event naturally carries an `order_id` or `payment_id` that the upstream system generated. A user-signup event carries a `user_id`. An inventory-reservation event carries a `reservation_id`. Natural keys are preferable when they exist because they are semantically meaningful (you can answer "have I processed payment for order 123?" in plain English), they survive retry scenarios where the message envelope changes, and they often map directly to database constraints you would have anyway.

A **synthetic key** is generated specifically for message-level deduplication, typically by the producer or broker, and carried in a message header or envelope field. Many brokers allow or encourage producers to set a `message_id` field. This is a UUID or other high-entropy identifier that the producer commits to re-using if it retransmits. Synthetic keys are a fallback when no meaningful business key exists, or when the same business event can legitimately trigger the same downstream operation multiple times (for example, a "send daily digest" event that should only result in one email per day per user — the key might be `user_id + date` rather than the message envelope ID).

The critical failure mode is a key that is not actually stable across retries. If the producer generates a fresh UUID for every publish attempt — even retransmits of the same logical event — the consumer's dedup table will see a new key every time and the duplicate protection will never fire. Confirm with the team that the key is stable before trusting it.

### The dedup table

The most general-purpose dedup mechanism is a small table (or set, or cache entry) that records every processed key. In a relational database the table might look like:

```
processed_messages (
  message_id   TEXT        PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

The logic:

```
BEGIN;
  SELECT 1 FROM processed_messages WHERE message_id = $1;
  -- if found: COMMIT; return (skip)
  -- if not found:
  perform_side_effect();
  INSERT INTO processed_messages (message_id) VALUES ($1);
COMMIT;
```

Notice that the check and the insert happen inside a single database transaction, and the side effect happens inside that same transaction if the side effect is itself a database write. This is not a stylistic preference — it is a correctness requirement. If you check outside a transaction, then act, then record, another thread or process could race through the same gap and both would conclude "not yet processed" and both would act.

The uniqueness constraint on `message_id` is your backstop. Even if two threads simultaneously pass the `SELECT` check (because the row doesn't exist yet), only one will succeed on the `INSERT` — the other will receive a unique-constraint violation, which you catch, treat as "already processed," and acknowledge without further action. This is the database doing the mutex work for you, which is the right division of labor.

### Conditional writes as first-class idempotency

Rather than maintaining a separate dedup table, you can often express idempotency directly in your write operation. This is the **conditional write** pattern, and it is often cleaner.

**Insert-if-not-exists** (also called an upsert or `ON CONFLICT DO NOTHING`): if your handler's primary effect is inserting a row keyed on a business identifier, the insert itself rejects duplicates without a separate check. The second attempt finds the key already present and silently does nothing. You acknowledge the message and move on.

**Compare-and-set** (also called optimistic concurrency or conditional update): before writing, assert that a version column or expected state matches what you saw when you started processing. If the state has already been advanced (because a previous delivery of the same message succeeded), the assertion fails and you recognize this as a replay rather than a conflict.

**Unique database constraints** are the most durable form of conditional write because they survive application restarts, deployments, and horizontal scaling. If you have a table with `UNIQUE (order_id, event_type)` and your handler inserts a row for every payment event, the constraint will reject the second insert even if your application-level dedup table is empty. Constraints at the storage layer cannot be circumvented by a racing thread, a pod restart, or a code bug.

The mental model for conditional writes is to make the storage layer your gatekeeper rather than your application. Storage systems are designed to handle concurrent writes with correctness guarantees your application logic typically cannot match.

### Where the check sits relative to the side effect

For fully transactional handlers — where the side effect is a database write — the placement is clear: the dedup check and the side effect happen in the same atomic transaction. The database handles the concurrency.

The difficult case is **non-transactional side effects**: sending an email, calling a payment gateway, triggering a push notification, invoking a third-party webhook. These cannot participate in a database transaction. You cannot roll back a sent email.

The recommended pattern for non-transactional side effects is:

1. Open a transaction.
2. Record your **intent** — insert a row saying "I am about to send email for message X."
3. Commit the transaction.
4. Perform the non-transactional side effect (send the email).
5. Open a second transaction.
6. Mark the intent row as **confirmed** (or delete it).
7. Commit.

If the process crashes between steps 3 and 5, you know from the intent record that the email has not been sent and needs to be retried. If the process crashes between steps 4 and 6, the email was sent but not confirmed. On retry, you detect the uncommitted intent and must decide: is the side effect safe to call again? For email, you may use the provider's own idempotency key if it supports one (many transactional email providers do). For payment gateways, most have an idempotency key parameter in their API — pass your business key there. The intent-plus-confirmation pattern does not eliminate the problem for non-transactional side effects; it gives you the visibility to handle it per-case rather than hoping it doesn't happen.

The absolute worst pattern is: perform the side effect first, then write to the dedup table. If the process crashes after the effect and before the write, you have an unrecorded success that will be retried — a genuine duplicate. Always record first, act second, confirm third.

### Retention: how long to remember

A dedup table that grows forever eventually becomes a problem — either in storage cost or query latency. You need a retention policy that balances two risks:

- **Too short**: a message that is legitimately redelivered after an unusually long delay (broker restart, extended consumer downtime, manual replay from a dead-letter queue) arrives after the key has been garbage-collected. The duplicate is processed as if it were new.
- **Too long**: the dedup table grows without bound, queries slow down, and storage bills climb.

The right retention window is roughly the maximum realistic redelivery window plus a safety margin. For most systems with standard retry policies this is measured in hours to days, not weeks. If your broker retries for at most 24 hours before dead-lettering, and your dead-letter replay process runs within 48 hours, a 72-hour retention window covers the case with a comfortable buffer.

For very high-throughput systems you may additionally want to size the dedup table by cardinality — if you process a million events per day and retain for 3 days, the table will hold roughly three million rows, which is manageable in any modern database with a proper index. Partition the table by `processed_at` date so you can drop old partitions in a single DDL operation rather than row-by-row deletes, which are slow and generate write amplification.

The key insight is that retention is a business decision disguised as a technical parameter. You are trading storage cost against the risk of processing a late duplicate. Make the tradeoff explicitly, document the window, and set up monitoring to alert if the table's oldest row approaches the retention limit (indicating the GC job is not running).

### Concurrency and the check-then-act race

The check-then-act race deserves its own section because it is the source of most idempotency bugs in production systems. The race happens whenever:

1. Two concurrent consumers both receive the same message (possible in competing-consumers configurations when a visibility timeout expires and the broker redelivers while the first consumer is still working).
2. Both perform the "is this message already processed?" check.
3. Both find "no" and both proceed to the side effect.

```mermaid
sequenceDiagram
    participant C1 as Consumer 1
    participant C2 as Consumer 2
    participant DB as Dedup Table

    C1->>DB: SELECT message_id (not found)
    C2->>DB: SELECT message_id (not found)
    C1->>C1: perform side effect
    C2->>C2: perform side effect
    C1->>DB: INSERT message_id (succeeds)
    C2->>DB: INSERT message_id (constraint violation)
    Note over C2: Second insert fails,<br/>but the side effect already ran twice
```
*Without a single atomic check-and-write, two concurrent consumers both pass the check before either records success.*

The transaction-plus-unique-constraint approach described above closes this race for database-backed side effects. The transaction means that only one of the two concurrent writes will succeed; the other will see the constraint violation and back off. But this only works if both consumers are using the same transactional boundary — typically the same database.

For distributed systems where consumers run in different processes or different data centers, the dedup mechanism must itself be distributed and consistent. A Redis `SET NX` (set-if-not-exists) with an appropriate TTL is a common choice for lightweight dedup, accepting that Redis's persistence guarantees are softer than a relational database's. For stronger guarantees you use the relational database with the unique constraint and accept the cost of a round-trip per message.

There is no universal answer here because the right tradeoff depends on the cost of a duplicate versus the cost of the dedup check. For financial transactions, use the strongest mechanism available. For analytics event counting, a lightweight probabilistic approach may be acceptable. Name your choice explicitly in the handler documentation.

---

## The workflow (copy this)

For every message handler you write or review, walk through these steps in order.

**Step 1 — Ask "what if this runs twice?"**
Write down the side effect your handler produces. Then ask: if this handler runs for the same logical event at 10:00 and again at 10:01, what is the state of the world at 10:02? Is it the same as if it had run only once? If yes, you have a naturally idempotent operation. Document that explicitly and stop here for this handler.

**Step 2 — Choose the idempotency key.**
If the operation is not naturally idempotent, identify the most stable, narrowly-scoped business identifier for this unit of work. Prefer a natural business key (order ID, payment ID, user ID + date) over a synthetic message envelope ID. Verify with the team or the producer contract that the key is stable across retransmits — if the producer generates a new UUID on every publish attempt, the key is useless. Document where the key comes from (message field name or derivation rule).

**Step 3 — Choose the dedup mechanism.**
Pick the mechanism appropriate to your side effect type and consistency requirements:

- Database write, same DB as dedup table → transaction with unique constraint on a dedup/inbox table or on the target table itself.
- Database write, want cleaner semantics → `ON CONFLICT DO NOTHING` / upsert directly on the target table.
- Non-database side effect (email, third-party API) → intent record pattern; check whether the third party offers its own idempotency key parameter.
- High-throughput, softer guarantees acceptable → Redis `SET NX` with TTL.

**Step 4 — Place the check relative to the side effect.**
Draw out the order of operations: record intent → perform side effect → confirm. Never perform the side effect before recording intent. Ensure the check and the critical write are in the same atomic operation (transaction or conditional write).

**Step 5 — Set the retention window.**
Identify the maximum realistic redelivery window for this consumer. Add a safety margin. Document the retention policy and confirm that a GC job or table partition drop will enforce it.

**Step 6 — Rewrite the handler.**
Produce the artifact below. Include it in the PR description or ADR so reviewers can verify idempotency was thought through rather than assumed.

---

## Produce the artifact

The deliverable for this lesson is a handler spec that documents the idempotency design. Fill in each section for a handler you are building or reviewing.

```
Handler Idempotency Spec
========================

Handler name:        <e.g., payment-settled-consumer>
Message type:        <e.g., PaymentSettledEvent>
Broker / queue:      <e.g., SQS payment-settled-queue>

Side effect(s):
  [ ] Describe every observable effect: DB writes, external API calls, emails sent, etc.

Naturally idempotent? (Y/N):
  If Y: explain why (e.g., "sets status=PAID, safe to run multiple times").
  If N: continue below.

Idempotency key:
  Source:        <message field name or derivation rule>
  Example value: <e.g., "ord-00291">
  Stable across retransmits? (Y/N — confirm with producer):
  Scope:         <what uniqueness does this key assert? e.g., "one payment per order">

Dedup mechanism:
  Type:          <dedup table | unique constraint on target | upsert | Redis SET NX | intent record>
  Location:      <DB name / table name / Redis key pattern>
  Transaction:   <are check and write atomic? explain>
  Constraint:    <what storage-level constraint backs this up? e.g., UNIQUE(message_id)>

Check placement:
  [ ] Describe the order: check → act → confirm (or explain deviation)
  [ ] For non-transactional side effects: describe intent-record pattern

Non-transactional side effects (if any):
  Side effect:     <e.g., "sends email via SendGrid">
  Provider idempotency key: <field name and value, if supported>
  Fallback:        <what happens if process crashes after send, before confirm?>

Retention window:
  Max redelivery window: <e.g., "24h SQS visibility timeout * 3 retries = ~72h">
  Retention policy:      <e.g., "rows older than 7 days deleted nightly by GC job">
  GC mechanism:          <cron job name / partition drop / TTL>

Known race conditions:
  [ ] Check-then-act race covered by: <transaction / unique constraint / SET NX>
  [ ] Concurrent consumers: <max concurrency and whether dedup handles it>

Reviewer checklist:
  [ ] Key is stable across retransmits (verified with producer contract)
  [ ] Check and write are atomic
  [ ] Non-transactional side effects have explicit duplicate-handling plan
  [ ] Retention window covers realistic redelivery window
  [ ] GC job exists and is monitored
  [ ] Handler tested with replayed message in staging or with a unit test that calls it twice
```

---

## Pitfalls

**Pitfall 1: Check-then-act race without a transaction**
The tell: the dedup check is a `SELECT` executed in application code, followed by the side effect, followed by an `INSERT` into the dedup table — three separate operations with no transaction wrapping them. In a concurrent system, two threads can both pass the `SELECT` before either completes the `INSERT`.
Fix: wrap the `SELECT`, the side effect (if it is a DB write), and the `INSERT` in a single database transaction. Add a unique constraint on the dedup table's key column so that even if two transactions race to insert, only one will succeed and the other will receive a catchable constraint violation.

**Pitfall 2: Choosing a non-unique or unstable key**
The tell: your idempotency key is a timestamp, a sequence number generated at consumer startup, or any value that the producer regenerates on each publish attempt. Two different messages end up with the same key (collision), or the same message ends up with different keys on retransmit (no dedup fires).
Fix: audit the key source. Prefer business identifiers that are assigned once by the originating system. If using a synthetic message ID, confirm in the producer contract that the ID is preserved on retransmit. Test by publishing the same logical event twice and verifying the key is identical both times.

**Pitfall 3: Non-transactional side effects leaking duplicates**
The tell: your handler sends an email or calls a payment API and then records the dedup key. A process crash between the external call and the record means the next retry re-sends the email or re-charges the card, because the dedup table has no record of the previous attempt.
Fix: record intent before acting. Check whether the external service supports its own idempotency key (many transactional email providers and payment processors do — use that parameter). For services that do not, implement the intent-record pattern: write a "pending" row before the external call and a "confirmed" row after. On startup or retry, detect "pending" rows and decide case by case whether the external call was already made.

**Pitfall 4: Never garbage-collecting the dedup store**
The tell: the processed_messages table or Redis key space grows without any cleanup job. After some months the table has hundreds of millions of rows, index scans slow down, storage costs climb, and eventually queries start timing out.
Fix: add a scheduled job that deletes rows older than your retention window. For relational databases, partition the table by date so drops are a DDL operation rather than a row-by-row delete. For Redis, use a TTL on every key so expiry is automatic. Add a monitoring alert if the oldest retained row approaches the retention window limit.

**Pitfall 5: Assuming the broker's "exactly-once" setting makes consumer-side idempotency unnecessary**
The tell: a team adopts a broker feature marketed as exactly-once delivery, concludes that duplicate messages cannot arrive, and skips consumer-side dedup entirely.
Fix: understand what exactly-once delivery means at the broker level — it typically guarantees no duplicates within the broker's own internal state, but does not and cannot guarantee that your consumer processes a message exactly once. A consumer crash after processing but before acknowledgment will trigger redelivery regardless of the broker's delivery guarantee. Exactly-once processing requires idempotency in the consumer. The two concerns are independent.

**Pitfall 6: Idempotency key that changes on retry**
The tell: the producer generates a fresh UUID when it retries a failed publish, treating retransmit as a new message. The consumer's dedup table holds the key from the first attempt, but the second attempt carries a different key. The consumer processes both.
Fix: this is a producer-side bug, but it affects the consumer's correctness. Establish a contract with the producer team: the idempotency key must be derived from the business event's stable identity, not from the publish attempt. If you cannot change the producer, derive the key yourself from the message payload's business fields rather than trusting the envelope ID.

---

## Terms used

- **Idempotency**: the property of an operation whereby applying it multiple times produces the same result as applying it once. A naturally idempotent operation requires no special engineering; a non-idempotent operation requires explicit handling to achieve idempotent behavior.

- **Idempotency key**: the stable, unique identifier attached to a unit of work that the dedup mechanism uses to recognize whether that work has already been performed. Must be identical across all deliveries of the same logical event.

- **Natural vs synthetic key**: a natural key is a business-domain identifier already meaningful in the system (order ID, reservation ID); a synthetic key is a UUID or similar value generated specifically for dedup purposes, typically by the producer or assigned by the broker.

- **Dedup table**: a database table (sometimes called a processed-messages table or inbox) that records the idempotency key of every successfully processed message. A lookup before processing determines whether to act or skip.

- **Conditional write**: a storage operation that succeeds only if a stated precondition holds — for example, insert-if-not-exists or update-if-version-matches. The storage layer enforces uniqueness rather than the application.

- **Compare-and-set**: a conditional write that asserts a current value before overwriting it. If the current value does not match the assertion, the write is rejected, signaling that another process already advanced the state.

- **Unique constraint**: a database-level assertion that no two rows may share the same value in a given column or combination of columns. Used as a backstop for dedup: if two concurrent writes race, only one succeeds.

- **Upsert**: a combined insert-or-update operation. When the row does not exist it is inserted; when it does exist it is updated (or left unchanged with `ON CONFLICT DO NOTHING`). Often naturally idempotent when keyed on a stable business identifier.

- **Check-then-act race**: a concurrency bug where the check ("is this already processed?") and the act ("process it") are not atomic. Two concurrent threads can both pass the check before either records completion, resulting in the side effect executing twice.

- **Retention / GC window**: the duration for which a dedup store retains processed-message records before deleting them. Sized to cover the maximum realistic redelivery window with a safety margin.

- **At-least-once delivery**: a broker delivery guarantee that ensures every message is delivered to at least one consumer at least once, accepting the possibility of duplicate deliveries under failure conditions.

- **Redelivery**: a broker retransmitting a message that was previously delivered but not acknowledged within the visibility timeout, or that was explicitly nacked by the consumer.

- **Transactional boundary**: the scope within which a set of operations is treated as atomic — either all succeed or all are rolled back. Dedup correctness depends on the check and the side-effect write sharing a transactional boundary.

- **Intent record**: a row written to durable storage before a non-transactional side effect is performed, recording that the effect is about to happen. Enables recovery after a crash between the record and the effect.

---

## Going deeper

**Read:** revisit Rung 5 (Delivery Semantics and the Exactly-Once Myth) with fresh eyes. The dedup table you just designed is precisely the mechanism that converts at-least-once delivery into exactly-once processing — the two lessons together form a complete picture.

**Practice:** take a handler you own in production (or a realistic toy). Walk it through the Handler Idempotency Spec template above. Specifically: can you verify that the key is stable across retransmits by reading the producer code or contract? Is the dedup check and write genuinely atomic, or is there a gap? Is there a GC job?

**Write a test that calls the handler twice with the same message and asserts the side effect occurred exactly once.** This test is the most reliable way to prove idempotency holds — more reliable than a code review. If your handler is not structured to make this test easy to write, that is a signal the idempotency seam is in the wrong place.

**Bridge to Rung 7 — The Outbox / Inbox Pattern and Dual-Write:** idempotent consumers solve the replay problem on the read side. But there is a symmetric problem on the write side: what happens when a service needs to both update its own database *and* publish a message, and those two operations cannot participate in the same transaction? A naive implementation does one and then the other — which means under failure, exactly one succeeds. This is the dual-write bug. Rung 7 solves it by writing the message into an outbox table *inside* the local transaction and relaying it asynchronously. The outbox pattern and the idempotent consumer are complementary: the outbox guarantees at-least-once publishing; the idempotent consumer makes at-least-once delivery safe to receive. Together they form a reliable end-to-end message channel.
