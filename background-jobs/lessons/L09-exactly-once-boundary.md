# L09 — The Exactly-Once Boundary

> **The promise nobody can keep**: exactly-once *delivery* is mathematically impossible over an unreliable network, but effectively-once *effect* is absolutely achievable — by combining at-least-once delivery, idempotent processing, and a dedup store with a thoughtfully sized retention window.

**Tier:** Expert  ·  **Lesson handle:** A one-page effectively-once design for one critical effect: why exactly-once delivery is impossible here, the three ingredients (at-least-once source, idempotent processing, dedup store with key/store/retention window including late-duplicate behavior), and every boundary crossing with whose dedup covers it.

---

## Intuition

Picture two generals on opposite hills, separated by a valley full of enemy soldiers. They need to coordinate a simultaneous attack — if only one attacks, they lose. General A sends a messenger through enemy territory: "Attack at dawn." The messenger might be captured. General A doesn't know if the message arrived. So General A sends another messenger. And another. General B receives the first one and sends a confirmation back: "Understood, dawn it is." But that confirmation messenger might also be captured. General B doesn't know if the confirmation arrived. So General B sends another confirmation. And another.

Here is the problem: no finite sequence of messages can give both generals certainty at the same time. Whatever the last message is, the sender of that last message can never know it arrived. The very act of confirming introduces a new uncertainty. The protocol can converge toward confidence — each message reduces the probability of catastrophic miscoordination — but it can never reach mathematical certainty while the channel remains unreliable.

This is the Two Generals problem, and it is not a puzzle with a clever solution. It is a proof that the solution does not exist.

Now map this onto a queue and a worker. Your queue sends a job to a worker. Did the worker receive it? The worker processes it and sends an acknowledgement back. Did the queue receive the ack? The queue could have crashed between delivery and ack. The worker could have crashed between processing and ack. The network could have dropped the ack while the work was already done. Every handshake introduces a gap where uncertainty lives.

The practical conclusion every serious distributed systems engineer eventually reaches is this: you do not aim for exactly-once delivery. You aim for at-least-once delivery (because dropping work is usually worse than repeating it) and then you make the processing side safe to repeat. The generals stop chasing the impossible guarantee and instead agree: "We attack at dawn. If we get confused, we attack again. We've planned so that a double-attack doesn't hurt us."

That is the shift from exactly-once delivery to effectively-once effect. It is not a compromise. It is an engineering discipline that is actually achievable.

---

## What's Actually Happening

### Exactly-once delivery is provably impossible over an unreliable network

The Two Generals problem is the informal framing. The formal result behind it is the FLP impossibility theorem and the broader CAP theorem family, but you do not need to memorize acronyms. What you need to internalize is the structural reason: any handshake protocol over a lossy channel has a final message, and the sender of the final message cannot distinguish "they got it" from "they didn't."

Practically, this means: a queue cannot guarantee that a job runs exactly once. It can guarantee at-most-once (acknowledge before processing — if the worker crashes, the work is lost and never retried) or at-least-once (acknowledge after processing — if the ack is lost, the work runs again). Both of these are real, useful guarantees. Exactly-once is not a real delivery guarantee. It is a marketing claim.

When you hear "our broker supports exactly-once delivery," what is almost always meant is something narrower and scoped: a read-process-write loop that is internally atomic within the broker's own storage. Kafka's exactly-once semantics, for example, mean that if you consume a message, process it, and produce an output message to another Kafka topic, that produce-and-commit can be made atomic with the consume-and-commit inside Kafka's own transaction protocol. The effect of the processing lands in Kafka exactly once. The moment you step outside that closed loop — writing to a database, calling a payment API, sending an email — the exactly-once guarantee stops at the broker's edge.

This is not a criticism of those systems. It is a precise description of what scope the guarantee covers. An engineer who understands this boundary can use Kafka transactions for exactly what they're good for. An engineer who doesn't understand it will assume their email got sent exactly once and will be wrong.

### Effectively-once = at-least-once delivery + idempotent processing + deduplication

This is the constructive alternative to exactly-once delivery. It has three ingredients, and you need all three.

**At-least-once delivery** means the job will run at least once, and may run again if something goes wrong before acknowledgement. You accept that repetition is possible. This is the default behavior of essentially every production queue: BullMQ, Sidekiq, Celery, SQS, RabbitMQ, and most managed brokers default to at-least-once. The queue holds the job until the worker explicitly acks it, so a crash before the ack causes re-delivery.

**Idempotent processing** means the work the job does has been designed so that running it twice has the same final state as running it once. This was covered in depth in Rung 4 (idempotency keys, naturally-idempotent writes, atomic recording) and Rung 7 (re-entrant multi-step jobs, checkpoints, the transactional outbox). At Rung 9 you are building on those foundations. The key insight here is that idempotent processing is necessary but not sufficient for effectively-once. Idempotency alone says "if the same work happens twice, the database ends up in the same state." That's great. But it does not prevent the duplicate from triggering side effects (like an external API call) that are outside your database and not natively idempotent. Which is why you also need the third ingredient.

**Deduplication** is the active filter that detects a repeat attempt and short-circuits it before any effect — including external side effects — is applied. The dedup mechanism checks whether this job has already been processed, and if so, returns the stored result without doing the work again. This is what makes the "once" in effectively-once precise: not just "the database state converges to the same value," but "the downstream effects fire exactly once."

Together: the at-least-once source says "I will deliver this work at least once, possibly more." The idempotent processing says "my internal state is safe to write multiple times." The dedup store says "I have already processed this — here is the prior result, nothing new fires." The combination means the observable effect lands once.

### The dedup store

The dedup store is the concrete implementation of the deduplication filter. It has three components that must be specified together:

**The key.** The dedup key is a stable identifier for one unit of work. "Stable" means it does not change between the original delivery and any re-delivery. It must be derived from the inputs that define the work, not from anything mutable or runtime-generated. Good sources: a UUID generated by the producer and stored in the job payload, a hash of the canonical inputs (e.g., `sha256(user_id + order_id + event_type)`), or a composite natural key (e.g., `charge:{order_id}:{currency}:{amount_cents}`). Bad sources: a timestamp generated by the worker, a database auto-increment, anything that changes per attempt.

The key must be set at enqueue time by the producer and carried in the job payload. It cannot be computed by the worker, because different worker instances would compute it independently and might not agree — or, if the job is being re-delivered, the worker on the second run needs to look up the same key the first run stored.

**The store.** This is where seen keys are recorded. Three common implementations:

A *unique index on a processed-jobs table* in your relational database. You insert a row with the idempotency key when the job begins (or completes); a second insert with the same key fails with a unique constraint violation, which the worker catches and interprets as "already done." This has the advantage of being atomic with other database writes (you can use a transaction), which is important when the effect itself is a database write.

A *Redis SETNX* (set-if-not-exists). The worker attempts to set the key; if it succeeds, it proceeds with the work and records the result; if it fails (key already exists), it treats the job as a duplicate and returns the cached result. Redis SETNX is fast and low-latency, which matters if your dedup check is on the hot path. The disadvantage is that Redis is not transactionally coupled to your relational database, so you have a potential gap where you've set the Redis key but the work hasn't completed yet (a crash here leaves you stuck).

A *dedicated dedup table* (dedup_log, seen_keys, idempotency_keys). A purpose-built table with columns for key, result (serialized), created_at, expires_at. This gives you query visibility, easy TTL management (delete WHERE expires_at < NOW()), and the ability to store the result alongside the key so cache lookups are unified with dedup lookups.

All three approaches share the same requirement: the check-and-record must be atomic. If two workers process the same job concurrently (which happens — queue brokers are not guaranteed to deliver to exactly one worker at any instant), both must not proceed. The unique index handles this via the database's constraint enforcement. SETNX handles this via Redis's single-threaded command execution. You do not implement this with a SELECT then INSERT — that is a race condition. Rung 4 covered this in depth.

**The retention window.** This is the amount of time you keep a key in the dedup store before expiring it. It is the site of a genuine engineering tradeoff.

If you keep keys forever, your dedup store grows without bound. For a high-volume system processing millions of jobs per day, an unbounded dedup table will eventually become a storage and query-performance problem.

If you expire keys too soon, a genuinely late re-delivery of an old job will slip through the dedup filter. The worker will not find the old key, will treat the job as fresh, and will re-apply the effect. Whether this causes a problem depends entirely on whether that effect was idempotent by other means (your database upsert might save you) or had external side effects (the charge fires twice, the email sends again, the webhook fires again).

Sizing the window is not a formula — it is a judgment call based on two inputs:

- **Max realistic re-delivery delay**: How long can a job sit in a retry queue, a DLQ, or a delayed-requeue before being re-processed? If your retry budget allows 10 attempts with exponential backoff topping out at 24 hours, your max re-delivery delay for a non-dead-lettered job is roughly 24 hours. If you replay DLQ jobs manually and the team might not notice for a week, add another week. Double or triple it for safety.
- **Storage cost per key**: How much space does one key + result take? How many unique jobs per day? Keys-per-day × window-in-days × bytes-per-key = rough storage budget. For most systems, 30-day windows on reasonable key sizes are entirely tractable. For very high throughput systems, you tune based on actual numbers.

A reasonable default starting point for most systems is a 7-to-30-day window, with a bias toward the longer side for jobs with significant external side effects (payments, notifications, third-party API calls). For internal bookkeeping jobs with naturally idempotent writes, a shorter window is fine.

The dedup store is not the only line of defense — idempotent processing catches the duplicates that slip through an expired window — but the dedup store is what prevents external side effects from firing again, and that is what makes the window sizing consequential.

### Late-duplicate behavior

When a duplicate job arrives after the key has expired from the dedup store, your system falls back entirely to the idempotency of the processing itself. Ask: if this job runs again after the window has closed, what happens?

For purely internal effects (database writes), Rung 7's re-entrant checkpoint pattern handles it: the write is an upsert or conditional update, the final state is the same.

For external effects — sending an email, charging a card, calling a webhook — there is no automatic safety net. These need the provider's idempotency key (covered below) or explicit "have I already sent this?" checks in your own records ("has this order already been emailed?").

Late-duplicate behavior should be a deliberate design decision documented in your effectively-once design, not an assumption that "it'll be fine."

### System boundaries: where your guarantee stops

This is the most important and most commonly misunderstood part of the effectively-once model.

Your dedup store covers your system. It knows about job attempts that arrive at your worker. It does not know — and cannot know — about the behavior of the systems you call.

**External API calls.** When your job calls a payment processor, a messaging API, a third-party notification service, or any HTTP endpoint outside your codebase, your idempotency mechanism does not extend to that call. If the HTTP request succeeds but the response is lost in transit (network hiccup), your worker may retry the call. Whether that retry is safe depends entirely on whether the external provider supports idempotency keys.

Many production-grade payment and messaging APIs do support idempotency keys: you pass a header or body parameter (often `Idempotency-Key` or `X-Idempotency-Key`) with a stable identifier, and the provider guarantees that if they have already processed that key, they will return the cached result without executing the operation again. This is the provider's dedup store. When the provider supports this, you must use it. Pass the same idempotency key you derived for the job — or a derivative of it scoped to the specific external call — as the provider's idempotency key. Do not generate a new random key on each attempt. That would defeat the purpose entirely.

```mermaid
sequenceDiagram
    participant Wk as Worker
    participant P as Payment Provider
    Wk->>P: POST /charges (Idempotency-Key charge:ord_9f13)
    P-->>Wk: 200 charged
    Note over Wk: response lost in transit, worker retries
    Wk->>P: POST /charges (Idempotency-Key charge:ord_9f13)
    P-->>Wk: 200 cached result, no second charge
```
*The provider's own idempotency key covers the boundary your dedup store cannot reach.*

When the provider does not support idempotency keys, you must implement a read-before-write check using your own records: "do I have a row in my orders_charges table showing this order was already charged?" This trades the provider's dedup for a local dedup of your own record of the external call. It is imperfect (the charge might have succeeded at the provider but your record write might have failed), which is why provider-supplied idempotency keys are strongly preferable and worth checking for before assuming they don't exist.

**Downstream consumers.** Your job publishes a message to another queue, emits an event, or writes to a topic. The downstream system consumes your output. Here is the boundary: your at-least-once output is their at-least-once input. Your dedup store covered the work your worker did. It did not deduplicate the messages you published. If your job ran twice (before your dedup store caught it), the downstream consumer received two messages. If your job ran once but published two messages due to a crash between publishes, the downstream consumer still received two messages.

The downstream consumer needs its own dedup mechanism. This is not an edge case — it is the ordinary consequence of composing at-least-once systems. The advice "make your jobs idempotent" does not propagate downstream automatically. Each consumer in a pipeline is responsible for its own dedup. This is why well-designed event-driven systems include idempotency keys in their event payloads: the producer stamps each event with a stable ID, and each consumer uses that ID to deduplicate independently.

**The transactional outbox boundary.** Rung 7 covered the outbox pattern: instead of writing to the database and then publishing (a dual-write that can crash between the two), you write to an outbox table inside the same transaction as the state change, and a relay publishes from the outbox at-least-once. The dedup guarantee here is: the state change lands exactly once (it's in the transaction). The message published by the relay may land at-least-once at the consumer. The consumer still needs to deduplicate. The outbox solves the dual-write problem — it does not propagate effectively-once semantics to consumers.

### Broker "exactly-once" claims and their scope

To be concrete about what broker-level exactly-once means in practice: some brokers implement atomic transactions over their own internal state. When you read a message, process it, and write the result back into the same broker (Kafka topic to Kafka topic, for example), the broker can make the consume-and-produce atomic within its own transaction protocol. This eliminates duplicate processing within that closed read-process-write loop.

But this is a closed loop. It works because both the input (consumed message) and the output (produced message) are managed by the same system with transactional guarantees. The moment a side effect leaves this loop — a database write to Postgres, a REST call to Stripe, a write to S3 — the broker's transaction does not cover it. The exactly-once guarantee evaporates at the boundary of the broker's own storage.

Understanding this scope prevents a common mistake: assuming that "we use Kafka with exactly-once semantics turned on" means the entire job is protected from duplicates. It means the Kafka-internal part is protected. Everything else still needs the standard at-least-once + idempotency + dedup pattern.

---

## The Workflow (copy this)

Use this six-step sequence when designing effectively-once guarantees for any critical job.

**Step 1: State why exactly-once delivery is impossible here.**

Write one or two sentences for your design doc naming the specific failure modes that cause re-delivery in your system. Examples: "If the worker crashes after processing but before acking SQS, the visibility timeout expires and the message re-delivers." or "If our relay retries a failed HTTP publish, the downstream consumer sees the message more than once." This step forces you to identify your at-least-once source rather than assuming you have a magic exactly-once substrate.

**Step 2: Name the at-least-once source.**

Identify every place in the pipeline where a message or job can be delivered more than once. Common sources: queue re-delivery after visibility timeout, relay re-publishing from the outbox, DLQ replay, manual re-enqueue after an outage. List them explicitly. This is the set of cases your dedup must cover.

**Step 3: Specify idempotent processing.**

Cross-reference Rungs 4 and 7. For each step in your job:
- Is this step naturally idempotent (upsert, set-to-fixed-value, delete by ID)?
- If not, does it use an idempotency key and check-before-apply?
- If it involves a multi-step sequence, is there a checkpoint so a re-run can resume rather than restart?

Write down the answer for each step. "Step 2 (update order status): upsert by order_id — naturally idempotent." "Step 3 (call payment provider): POST /charges with Idempotency-Key header set to charge:{order_id}:{attempt_uuid_from_payload}."

**Step 4: Design the dedup store.**

Specify three things:
- **Key derivation**: How is the idempotency key derived? What inputs? Who generates it (producer at enqueue time)? Where is it carried (job payload)?
- **Store implementation**: unique index on processed_jobs table, Redis SETNX, or dedicated dedup table? Why?
- **Atomicity**: How is the check-and-record made atomic? (Unique constraint, SETNX, or SELECT FOR UPDATE + INSERT in a transaction?)

**Step 5: Decide late-duplicate behavior.**

What happens when a duplicate arrives after the retention window has expired? For each external side effect in the job, answer: "If this fires again after the dedup window, what happens?" If the answer is "bad thing," either extend the window or add a secondary idempotency check (a read from your own records before the external call).

Document the decided window length and the reasoning: max re-delivery delay estimate, safety multiplier, storage cost.

**Step 6: Mark every boundary crossing and whose mechanism covers it.**

Draw a simple flow: Job → [your worker] → [downstream effects]. For each arrow that crosses a system boundary, name whose dedup mechanism covers it:
- Job → your worker: your dedup store (Step 4).
- Your worker → external payment API: provider's idempotency key (what header? what value?).
- Your worker → outgoing event/message: downstream consumer's own dedup (note: you supply a stable event ID in the payload so they can deduplicate).
- Your worker → another internal queue: that queue's consumer follows the same pattern.

Any boundary with no named mechanism is a gap. Either fill it or document the accepted risk.

---

## Produce the Artifact

The artifact for this lesson is an effectively-once one-pager. It fits on one page and is written for the engineer who needs to implement or review this job.

```
EFFECTIVELY-ONCE DESIGN — [Job Name]
=====================================================

CRITICAL EFFECT(S)
  [List the external/non-idempotent side effects this job produces.
   E.g.: "Charge customer via payment provider", "Send confirmation email"]

WHY EXACTLY-ONCE DELIVERY IS IMPOSSIBLE HERE
  [1-2 sentences. Name the specific re-delivery mechanism.
   E.g.: "SQS visibility timeout: if the worker crashes after
   processing but before deleting the message, SQS re-delivers
   after [N] seconds. DLQ replay also causes re-delivery."]

AT-LEAST-ONCE SOURCE(S)
  - [Source 1, e.g.: SQS visibility timeout re-delivery]
  - [Source 2, e.g.: Manual DLQ replay]
  - [Source 3, e.g.: Outbox relay retry on publish failure]

IDEMPOTENT PROCESSING
  Step 1 — [name]: [naturally idempotent / idempotency key / checkpoint]
  Step 2 — [name]: [naturally idempotent / idempotency key / checkpoint]
  Step 3 — [name]: [provider idempotency key — header: X-Idempotency-Key,
                     value: charge:{order_id}:{idempotency_key_from_payload}]
  (cross-ref: Rung 4 for single-step, Rung 7 for multi-step)

DEDUP STORE
  Key:        [Derivation — e.g., sha256(user_id + order_id + "charge")]
              [Generated by: producer at enqueue time]
              [Carried in: job payload field `idempotency_key`]
  Store:      [unique index on processed_jobs(idempotency_key) / Redis SETNX /
               dedup table with columns: key, result, created_at, expires_at]
  Atomicity:  [How concurrent double-runs resolve — e.g., unique constraint
               violation on INSERT; loser catches error, reads stored result]
  Result:     [Stored alongside key? Yes/No. If yes, what is cached?]

RETENTION WINDOW
  Window:     [e.g., 30 days]
  Reasoning:  Max re-delivery delay: [e.g., 7 days (DLQ + manual replay SLA)]
              Safety multiplier: 4×
              Storage cost: [e.g., ~100 bytes/key × 50k jobs/day × 30 days ≈ 150 MB]
  
  Late-duplicate behavior (after window expires):
    Step 3 (charge): Provider idempotency key covers this independently.
    [Any step without secondary coverage: document accepted risk or extend window]

BOUNDARY CROSSINGS
  ┌─────────────────────────────────────────────────────────────────────┐
  │  [Producer] → queue → [this worker]                                 │
  │      Covered by: this dedup store (key from payload)                │
  │                                                                     │
  │  [this worker] → [Payment Provider]                                 │
  │      Covered by: provider's idempotency key                         │
  │      Header: X-Idempotency-Key                                      │
  │      Value:  charge:{order_id}:{idempotency_key_from_payload}       │
  │                                                                     │
  │  [this worker] → [Email Service]                                    │
  │      Covered by: pre-send check (SELECT FROM sent_emails            │
  │      WHERE order_id = ? AND email_type = 'confirmation')            │
  │      [Provider does not support idempotency keys]                   │
  │                                                                     │
  │  [this worker] → [downstream event bus / queue]                     │
  │      Not covered by this worker's dedup.                            │
  │      Consumer responsibility: stable event_id in payload            │
  │      = [idempotency_key_from_payload], consumer deduplicates on it  │
  └─────────────────────────────────────────────────────────────────────┘
```

Fill every field for the specific job you are designing. Leave nothing blank. A blank field is an unexamined assumption.

---

## Pitfalls

**Pitfall 1: Believing a broker's "exactly-once" covers external side effects.**

The tell: An engineer says "we turned on exactly-once in Kafka, so we don't need to worry about duplicate charges." No review of idempotency keys in the payment API call. No dedup store.

Fix: Scope the broker's guarantee precisely. Ask: "What is the read-process-write loop that this exactly-once claim covers?" If any side effect (database write, external API call, email send) leaves that loop, it is not covered. Build the standard at-least-once + idempotent processing + dedup pattern for every uncovered boundary.

**Pitfall 2: An unbounded dedup store.**

The tell: The dedup table has no `expires_at` column and no scheduled cleanup. Six months after launch, the table has hundreds of millions of rows. Query performance has degraded. Storage costs have ballooned. The table was never included in capacity planning because "it's just a dedup log."

Fix: Size the retention window at design time. Add an `expires_at` column populated at insert time. Schedule a periodic cleanup job (a simple DELETE WHERE expires_at < NOW() run nightly, in small batches to avoid lock contention). Include the table in capacity planning.

**Pitfall 3: A retention window shorter than the maximum re-delivery delay.**

The tell: The dedup window is set to 24 hours. The DLQ replay SLA is "we'll get to it within a week." A job processed last Wednesday is replayed on Monday. It's past the window. The charge fires again. The customer gets billed twice.

Fix: Size the window against the maximum realistic re-delivery delay across all sources, including worst-case manual replay scenarios. When in doubt, be generous with the window. Storage is cheap; duplicate charges are not.

**Pitfall 4: Assuming downstream consumers inherit your dedup.**

The tell: The design doc says "effectively-once guaranteed" and lists the dedup store. The downstream consumer has no dedup store of its own and receives events from the at-least-once output of your worker. Nobody has noticed because duplicates are rare and the downstream writes happen to be upserts.

Fix: Explicitly document the at-least-once output boundary at every edge of your system. Include stable event IDs in all published payloads so downstream consumers can deduplicate on them. Never assume dedup propagates downstream automatically.

**Pitfall 5: Not using an external provider's idempotency-key header when offered.**

The tell: The job calls POST /charges on the payment API without an idempotency key. The engineer checked the docs and saw that the endpoint "accepts" idempotency keys but figured it wasn't strictly necessary since the job is "usually fast." Then the network drops the response on a slow request. The worker retries. The charge fires twice.

Fix: When a provider offers an idempotency key mechanism, always use it for non-idempotent operations. Treat it as mandatory, not optional. The idempotency key value should be derived from the job payload (so it is the same on every retry), not generated freshly per attempt.

**Pitfall 6: Conflating exactly-once delivery with effectively-once effect in conversation.**

The tell: In a design review, someone says "we need exactly-once semantics." The team spends an hour debating whether Kafka or RabbitMQ "does exactly-once." Nobody asks what effect must land once or how the processing will be made idempotent.

Fix: When you hear "exactly-once," immediately translate it into the three-ingredient question: "At-least-once from where? Idempotent how? Dedup covering which boundary?" Exactly-once delivery is a transport property that is impossible to guarantee. Effectively-once effect is an application design property that is achievable. Keeping the two distinct in conversation prevents both over-engineering (building elaborate delivery guarantees that can't work) and under-engineering (assuming the broker handles it all).

---

## Terms Used

- **Exactly-once delivery** — The (impossible over an unreliable network) guarantee that a message is delivered once and only once. Cannot be achieved over a lossy channel due to the Two Generals problem; any handshake protocol has a final message whose receipt cannot be confirmed.

- **Effectively-once** — Exactly-once *effect* achieved by combining at-least-once delivery, idempotent processing, and deduplication, even though delivery itself may repeat. The achievable alternative to the impossible exactly-once delivery guarantee.

- **Two Generals problem** — The classic result showing reliable agreement (and thus exactly-once delivery) is impossible over an unreliable channel. Two parties exchanging messages over a lossy network cannot simultaneously be certain the other has received the last message; any final message's receipt is unconfirmable.

- **Deduplication (dedup)** — Recognizing and dropping a repeated unit of work so its effect lands only once. The active filter that prevents duplicate external side effects even when the underlying delivery is at-least-once.

- **Dedup store** — The storage (unique index, Redis SETNX, or a dedicated table) that records seen idempotency keys to detect duplicates. Must support atomic check-and-record to handle concurrent double-runs.

- **Retention window** — How long a dedup store remembers an idempotency key, traded between storage cost and the risk a late duplicate slips through after expiry. Sized against the maximum realistic re-delivery delay across all sources.

- **Idempotency key (external/provider)** — A stable identifier passed to an external API (often as an `X-Idempotency-Key` or `Idempotency-Key` header) so the provider can detect duplicate requests and return the cached result without re-executing the operation. Must be the same value on every retry of the same logical operation.

- **Read-process-write** — The closed loop of consuming an input, performing computation, and producing an output, all within a single system. Broker-level exactly-once claims are scoped to this loop and do not extend to side effects that leave it.

- **System boundary** — The edge between your system and another: an external API, a downstream queue, a different database, a messaging provider. Effectively-once guarantees do not automatically cross system boundaries; each boundary must be explicitly covered by a named mechanism.

- **At-least-once** — Delivery that never drops a job but may run it more than once; the default for almost every production queue. The foundation of the effectively-once pattern: accept that re-delivery happens, and handle it safely rather than trying to prevent it.

---

## Going Deeper

**Read:**

- For the Two Generals problem, look for qualitative overviews in distributed systems literature. The original 1975 paper by Gray is short and worth reading; many blog posts summarize it accurately. Avoid sources that claim to "solve" it — look for sources that explain precisely what it proves impossible and what it leaves open.
- FLP impossibility (Fischer, Lynch, Paterson) is the harder formal result covering consensus in asynchronous systems; you do not need the proof, but understanding the conclusion — that no deterministic consensus protocol can tolerate even one crash in a fully asynchronous network — gives useful intuition for why "exactly-once" is a red flag.
- For provider-level idempotency keys, read the actual documentation for the external APIs your system uses. Payment processors, messaging APIs, and webhook delivery services vary considerably in their idempotency support, key scope, and expiry behavior. This is not a place to generalize from training data.

**Practice:**

- Take one job in your current system that has an external side effect (email, charge, webhook). Walk through the six-step workflow above. Write the effectively-once one-pager for it. How long is your current dedup window? Do you have one? What is your max realistic re-delivery delay? Are you passing provider idempotency keys?
- Model a re-delivery distribution from your queue metrics. What is the 99th-percentile re-delivery delay in your system? What is the 99.9th? Size a window from the actual numbers rather than a guess. Verify the storage implications.
- Deliberately expire a dedup key for a test job and trigger a re-delivery after expiry. What happens? Does your idempotent processing catch it? Do external side effects fire again? Make the late-duplicate path visible in your test suite, not just in production incidents.

**Bridge to Rung 10:**

Rung 9 has given you the boundary-precise model for effectively-once semantics. You know the three ingredients. You know the two failures (unbounded store, window shorter than max delay). You know where your guarantee stops at every boundary crossing.

Rung 10 asks you to compose every mechanism covered in this guide — substrate selection, retry budgets with backoff and jitter, idempotency keys, DLQ with bounded retries and monitored replay, cron hygiene with expiring locks and missed-tick policy, transactional outbox, effectively-once dedup, observability signals, and backpressure — into a single defensible pipeline design and argue for it under adversarial review.

The question at Rung 10 is not "do you understand each piece?" You demonstrated that by reaching Rung 9. The question is: given a real system with real constraints — throughput, latency SLOs, budget, team size, external dependencies — how do you choose which mechanisms to use, how do you compose them without gaps or contradictions, how do you explain the tradeoffs you accepted, and how do you know when the design is finished? That is the master-level synthesis.
