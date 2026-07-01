# Idempotency — The Property That Lets You Re-Run Without Wrecking Data

> Networks deliver at-least-once, so the same event will arrive twice — idempotency makes doing it twice identical to doing it once.

**Tier:** Novice · **Lesson handle:** Redesign one write operation to be idempotent — name the key, the storage, the check-before-write.

---

## Intuition

Think about an elevator button. You press the button for floor 7. The elevator does not arrive. You press it again. And then again. What happens? The elevator comes once, stops at floor 7 once, and delivers you exactly where you asked to go — no matter how many times you pressed. That button is idempotent. Pressing it ten times has the same effect as pressing it once.

Now imagine a different kind of button — one that, every time you press it, dispatches a courier to deliver a package to your home. Press it once: one delivery. Press it ten times because your internet was laggy and you weren't sure it registered: ten deliveries, ten charges on your card. That button is *not* idempotent. And in integration work, almost every write operation you build starts out looking like the second button.

The reason this matters at Interpret is not abstract. The GEG panel is made up of real people who agreed to participate in research in exchange for real money. When a survey completion event fires a payment to the incentives/payments satellite, the question you must be able to answer is: "If that event arrives twice — because a webhook re-delivered, because a retry ran, because a sync job re-processed a row — do we send this person two payments?" If your system is not explicitly designed to prevent that, the answer is almost certainly yes. Idempotency is the engineering discipline that changes that answer to no.

---

## What's actually happening

**At-least-once delivery is the rule, not the exception.** Every message queue, every webhook platform, every retry mechanism is designed around a simple guarantee: the event will be delivered at least once. Not exactly once. Not at most once. *At least once.* The reason is that "exactly once" requires a level of distributed coordination between sender and receiver that is genuinely hard — the sender can't know the receiver processed the message successfully without acknowledgment, and that acknowledgment can itself be lost. So every serious delivery system defaults to: "I will keep trying until you acknowledge, which means you might see it more than once."

This is not a bug in those systems. It is a rational design choice. The burden of handling duplicates is placed on the receiver — on you. Your integration, sitting on the receiving end of the Survey Tool webhook or the incentives platform event stream, will see the same event delivered twice. Sometimes it will arrive twice within milliseconds of each other (a sender timeout while your handler was slow). Sometimes a copy will arrive hours later (a platform retry after a transient network blip). Your handler needs to be ready for both.

**A blind INSERT creates duplicates.** The most common mistake is writing the handler as: "event arrives → write to database → done." In SQL terms this is an `INSERT INTO panelists (...) VALUES (...)` with no guard on uniqueness. The first delivery creates the record. The second delivery creates a second record with the same panelist's PII, same external ID, same everything — except it is now a phantom duplicate that will corrupt counts, double-trigger downstream workflows, and potentially send a second payment. In a system holding consented research participants' data, a duplicate record is not just a data quality issue; it's a compliance and trust breach.

**The fix is a keyed upsert, not a blind insert.** An upsert says: "If a record with this key already exists, update it to these values. If it does not exist, insert it." No duplicate is created. The operation is safe to run twice because the second run either finds the existing record and leaves it identical, or — in the case of a payment — finds the "already paid" marker and skips the payout. This is idempotency: the same operation, run N times, produces the same state as running it once.

**Idempotency keys make deduplication explicit.** An upsert on a business field (panelist ID, for instance) works when the data itself carries a stable natural key. But sometimes the event payload does not map cleanly onto a single database column. The more general pattern is an *idempotency key*: a stable, unique identifier for this specific event or request, agreed on by sender and receiver. Stripe popularized this for payments — you send a request to create a charge, and you attach an `Idempotency-Key` header. If your network drops and you retry, you send the exact same key. Stripe looks it up, sees it already processed that key, and returns the same charge result without creating a second charge.

You implement the same pattern in your own integrations. When the Survey Tool fires a webhook for event `evt_123` (panelist `p_789` completed survey `s_456`), that event ID *is* your idempotency key. Your receiver stores `evt_123` in a small deduplication table when it processes the event. Next time `evt_123` arrives, you check the table first. Seen? Return the cached result, do nothing. Not seen? Process it, then store it. This transforms at-least-once delivery into an exactly-once *effect*.

**Why this is the rung that unlocks all the others.** Retries (Rung 5) only become safe when your writes are idempotent. Dead-letter queues (Rung 6) only make replay safe if replaying is safe. Reconciliation (Rung 8) only makes sense if you can trust that re-running a count won't inflate it. Idempotency is the property that makes re-running anything safe. Without it, reliability engineering devolves into one-shot, never-retry, hold-your-breath execution — which is the opposite of reliable.

---

## The workflow (copy this)

Here is the sequence that makes duplicate delivery harmless. The diagram shows exactly what happens when the Survey Tool fires the same event twice.

```mermaid
sequenceDiagram
    participant ST as Survey Tool
    participant RX as Receiver
    participant IS as Idempotency Store
    participant CP as CRM / Payments

    Note over ST,CP: First delivery (evt_123)
    ST->>RX: POST /webhook  {event_id: "evt_123", panelist: "p_789", action: "pay_incentive"}
    RX->>IS: GET evt_123
    IS-->>RX: NOT FOUND
    RX->>CP: Create payment for p_789 ($15)
    CP-->>RX: payment_id: "pay_001"
    RX->>IS: STORE evt_123 → {result: "pay_001", status: "paid"}
    RX-->>ST: 200 OK

    Note over ST,CP: Duplicate delivery (same evt_123, network retry)
    ST->>RX: POST /webhook  {event_id: "evt_123", panelist: "p_789", action: "pay_incentive"}
    RX->>IS: GET evt_123
    IS-->>RX: FOUND → {result: "pay_001", status: "paid"}
    RX-->>ST: 200 OK  (prior result returned, no write to Payments)
```

*Duplicate delivery of evt_123 produces exactly one payment — the Idempotency Store short-circuits the second write before it reaches the Payments satellite.*

The implementation in code follows four steps:

1. **Extract the key.** Every incoming event should carry a stable unique ID. For webhooks this is typically a field like `event_id`, `id`, or `messageId` in the payload. If the platform does not provide one, concatenate fields that together are unique: `{panelist_id}:{survey_id}:{completion_timestamp}`. Document which field you use and why.

2. **Check before acting.** Before you touch any downstream system, query your idempotency store: `SELECT result FROM processed_events WHERE event_id = $1`. If it returns a row, you are done — return 200, return the cached result, move on.

3. **Act, then store.** If the key is not present, do the work: insert the panelist, trigger the payment, update the profile. *Then* — atomically if possible, or at minimum immediately after success — write the key and the outcome to your store: `INSERT INTO processed_events (event_id, result, processed_at) VALUES ($1, $2, NOW())`.

4. **Handle the race.** Two copies of the same event can arrive simultaneously and both pass the "not seen" check at the same moment. Protect against this with a unique constraint on `event_id` in your store. The second writer will get a constraint violation, which you catch and treat as "already processed." This is the correct behavior.

---

## Produce the artifact

Take one write operation from any integration in Interpret's estate — real or hypothetical — and redesign it to be idempotent. Write it up as a short design note covering:

- **The operation:** What does it do? (e.g., "Create a panelist record in the CRM when the behavior-profile satellite fires a `participant_enrolled` event.")
- **The idempotency key:** Which field(s) from the event payload form the stable unique key? Why is this field stable? Could it collide across different events?
- **The storage:** Where does the dedup table live? Same Postgres instance as the application? A shared cache? Write the `CREATE TABLE` statement (or equivalent) for `processed_events`.
- **The check-before-write logic:** Write pseudocode or actual SQL for the check, the action, and the store step.
- **The race condition guard:** How does your schema prevent two concurrent deliveries from both "winning" the not-seen check?
- **The stakes:** What would have happened if this operation were not idempotent and the event arrived twice? (Name the concrete harm — duplicate panelist record, double payment, double email, inflated survey count, etc.)

This artifact is something you can walk through in an interview to show you understand not just the concept but the implementation topology: where the key comes from, where it is stored, and what failure modes remain after the fix.

---

## Pitfalls

**Choosing an unstable key.** An idempotency key only works if it is stable across retries of the same logical event. A timestamp, a random UUID generated by your receiver, or a sequence number that resets — these are all wrong. The key must come from the *sender* and must be the same on retry. If the Survey Tool's webhook payload does not include a stable event ID, you need to work with the vendor to add one, or derive a deterministic key from immutable fields.

**Storing the key without storing the result.** If you only record that you saw `evt_123` but not what the outcome was, you cannot safely return the prior result on a second delivery. The caller (especially Stripe-style APIs that return idempotent responses) may need the original `payment_id` back. Store both the key and the result. If the operation failed the first time, decide in advance: do you retry (don't store the key), or do you mark it as a permanent failure (store the key with an error status)?

**The window between act and store.** If your process crashes after creating the payment but before storing the key, the next delivery will re-create the payment. This is the hardest edge case. Options: use a database transaction that wraps both the downstream write and the key insertion (only possible if downstream is the same database), use an outbox pattern (Rung 6 territory), or accept that this window exists and make the downstream operation itself idempotent too (idempotency in depth). For payments specifically, Stripe's own idempotency key support on their API is exactly this — you pass your idempotency key to Stripe, and they deduplicate on their end, so even if you call them twice you only get charged once.

**Letting the dedup table grow forever.** Processed event records accumulate. Decide on a retention policy — events older than 30 days almost certainly will not be re-delivered, so you can purge them. But be careful: if you are re-processing a historical sync job, you may replay events with old IDs and need the old records to still exist. Match your retention window to your actual worst-case re-delivery lag.

**Assuming idempotency at one layer means idempotency everywhere.** Your receiver might be idempotent, but if it triggers downstream webhooks or queued jobs to other systems, those systems need idempotency too. A panelist created once in the CRM should not trigger two "welcome" emails from the customer-service satellite. Idempotency is a property you must trace through the entire call chain, not just the entry point.

---

## Terms used

**At-least-once delivery** — A delivery guarantee that promises an event will be delivered a minimum of one time, but may be delivered more than once. The norm in production messaging and webhook systems.

**Blind INSERT** — A database insert that does not check for prior existence of the record. Creates a duplicate if the same data is inserted twice.

**Deduplication (dedup)** — The process of detecting and discarding duplicate events or records so that only one copy is processed.

**Exactly-once effect** — The outcome where, despite at-least-once delivery, each logical event produces exactly one side effect. Achieved by combining at-least-once delivery with idempotent receivers.

**Idempotency** — The property of an operation such that performing it multiple times produces the same result as performing it once. From mathematics: f(f(x)) = f(x).

**Idempotency key** — A stable, unique identifier sent by the caller and stored by the receiver to detect duplicate requests. If a request with the same key has already been processed, the receiver returns the previous result without re-executing.

**Idempotency store** — The storage layer (database table, cache) where processed event IDs and their outcomes are recorded for deduplication lookup.

**Natural key** — A field that is inherently unique by domain semantics (e.g., a panelist's external ID from the survey platform). Contrast with a surrogate key generated by the database.

**Race condition** — A situation where two concurrent operations interleave in a way that produces an incorrect result. In idempotency, two simultaneous deliveries of the same event can both pass the "not seen" check before either writes the key.

**Unique constraint** — A database constraint that rejects any insert or update that would create two rows with the same value in the constrained column(s). The correct backstop for the idempotency-key race condition.

**Upsert** — A write operation that inserts a record if it does not exist, or updates it if it does, based on a key. Atomic alternative to check-then-insert.

---

## Going deeper

**Stripe's idempotency key documentation** is the best single public reference on how a production payment system implements this pattern. Read it for the design rationale, especially the section on what happens when the original request is still in-flight versus when it already completed.

**The outbox pattern** is the robust solution to the "act-then-store" gap: instead of writing to the downstream system and then storing the key, you write a pending record to an outbox table in the same database transaction, and a separate process sends it and marks it done. This eliminates the crash window at the cost of infrastructure. Worth understanding before Rung 6 (Dead-Letter Queues).

**Two-phase commit (2PC)** is the academic solution to cross-system atomicity — but it is rarely used in modern SaaS integrations because it requires both systems to support a coordinator protocol. Know it exists; do not reach for it in practice.

**Postgres `INSERT ... ON CONFLICT DO NOTHING`** is the most direct SQL idiom for idempotent inserts. If your idempotency store is Postgres (as Interpret's Supabase-hosted data likely is), this is the one-liner: `INSERT INTO processed_events (event_id, result, processed_at) VALUES ($1, $2, NOW()) ON CONFLICT (event_id) DO NOTHING`. A returned row count of zero tells you the key was already there.

**Designing Data-Intensive Applications** by Martin Kleppmann, Chapter 11 ("Stream Processing"), is the authoritative treatment of exactly-once semantics, idempotency, and the fundamental limits of distributed delivery guarantees. If you read one technical book before this interview, read Chapter 11.
