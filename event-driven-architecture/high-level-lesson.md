# Event-Driven Architecture — The Whole Ladder, Out Loud

This is a self-contained, ten-part mini-course you can listen to end to end — every rung of the event-driven-architecture ladder, distilled into voice-friendly explanation, one running numeric example, and a quick self-quiz per part. You don't need any other file open while you listen. Canon underneath all of it: Kleppmann's *Designing Data-Intensive Applications*, chapter 11, and Richardson's *Microservices Patterns*.

The whole course leans on one running story so the numbers build on each other instead of resetting every part: a payments platform that takes an order, charges a card, updates a ledger, and tells inventory, shipping, and fraud about it — all asynchronously. By Part 10 you'll have watched that one system get built correctly, rung by rung, and you'll know exactly which mistakes each rung exists to prevent.

**How to listen to this:** top to bottom, once, in order — each part assumes you already have the vocabulary from the ones before it. After that, use it as a reference: ask to go deeper on any part, or to be quizzed cold on a random one.

## The Ten Rungs, At a Glance

| Rung | Name | What you walk away able to do |
|---|---|---|
| 1 | Facts vs Orders | Tell an event from a command by grammar and cardinality, not vibes |
| 2 | The Log | Explain what a Kafka topic actually is, and why reading never deletes |
| 3 | Delivery Truths | Debunk "exactly-once" and name the honest at-least-once-plus-idempotency contract |
| 4 | The Idempotent Consumer | Design a handler that shrugs at duplicates |
| 5 | Atomic Handoff | Kill the dual-write bug with an outbox, relayed by polling or CDC |
| 6 | Order and Its Limits | Pick a partition key that carries exactly the ordering your domain needs |
| 7 | Failure Lanes | Build retries, retry topics, and a DLQ that doesn't quietly eat data |
| 8 | Sagas | Chain local transactions with compensations instead of reaching for 2PC |
| 9 | Two Ways to Share State | Choose between notification, state transfer, and event sourcing on purpose |
| 10 | Contracts and Judgment | Evolve a schema safely, and know when *not* to use events at all |

---

## Part 1 — Facts vs Orders

**Handle:** *An event is a fact about the past; a command is an order about the future. Facts can have any number of listeners — orders need exactly one owner.*

Here's the mechanism, said the way you'd say it out loud to a teammate. Every message flying around an event-driven system is one of two shapes, and the shape tells you everything about how many things are allowed to depend on it. A command is a purchase order — "charge this card for $84.50" — aimed at exactly one recipient, phrased as an imperative, and the sender genuinely needs to know whether it worked, because their own next step depends on the answer. An event is a receipt — "this card was charged $84.50 at 3:04pm" — phrased in the past tense, broadcast to whoever happens to be listening, and utterly indifferent to whether zero, one, or fifty things react to it. You can't reject a receipt. The fact already happened.

The fastest sanity check you have is grammar plus a headcount. Say the message name as a sentence: does it read like an order, or like something that already occurred? Then ask how many correct recipients it has — exactly one whose silence is a bug, or zero-to-many where any number is fine. Get those two answers and you know which shape you're holding, no matter what the topic is actually named.

Why this matters more than it sounds like it should: coupling doesn't disappear when you go async, it relocates. A command creates an honest, tight coupling with its one owner — you know exactly who's handling it and you're entitled to know the outcome. An event creates a deliberately loose coupling with an audience the producer can't see and doesn't need to. That's the entire value of events — new consumers show up next quarter and the producer's code never changes. But it comes with a nasty asymmetry: a broken command screams (the sender is waiting, it notices immediately), while a broken event listener whispers or says nothing at all. If your fraud-detection consumer has been silently dead for three days, nobody finds out from the event side — they find out when fraud losses show up on a dashboard weeks later. That asymmetry is why production event-driven systems treat consumer-lag monitoring as load-bearing, not optional polish — you'll meet the concrete mechanics of that in Part 7.

**Worked example.** Our payments platform has two messages crossing the wire when a customer checks out. First: `ChargeCard { customer_id: 4821, amount_cents: 8450 }` — sent from the order service to exactly one place, the payment service, which either charges the card and returns success, or returns "insufficient funds" and the order service has to react right then. That's a command: one owner, an outcome the sender needs. Second, once the charge succeeds: `PaymentCaptured { payment_id: "pay_9f3", amount_cents: 8450, customer_id: 4821 }` — broadcast, and today it's picked up by three totally independent listeners: the ledger service records it, the fulfillment service starts packing the order, and the fraud-scoring service adds it to that customer's rolling spend total. None of those three know about each other, none of them are required to respond, and the payment service that published the event has no idea how many are listening — nor should it. If a fourth team adds an analytics consumer next quarter, the payment service's code doesn't change at all.

**Self-quiz.**
1. A teammate wants to publish `ValidatePaymentMethod` to a topic where three services can all respond, first one wins. What's wrong with that, in event/command terms?
2. Why can a command be rejected but an event can never be?
3. Two independent services both react to `PaymentCaptured` by trying to update the customer's loyalty points balance, and now points get double-counted. Is the fix "events shouldn't have multiple listeners," or something else?

<details><summary>Answers</summary>
1. Validating a payment method is a specific action with an outcome the sender needs — that's command-shaped work — wired up with event-shaped topology (multiple racing responders). It should be one command to one owning validation service with a real response path, not a broadcast race.
2. A command asks for a future action that genuinely might not succeed — "insufficient funds" is meaningful information the sender needs. An event describes something already settled; there's nothing left to negotiate by the time it's published, so "rejecting" it makes no sense.
3. Something else — events having many listeners is fine and is the whole point. The bug is that "update the loyalty balance" is itself a command-shaped, must-happen-exactly-once action that got treated as if any listener reacting was harmless. The fix is to make exactly one service own "apply loyalty points for this payment," triggered by the event, not to restrict who's allowed to listen to `PaymentCaptured`.
</details>

---

## Part 2 — The Log

**Handle:** *A topic is a book that only grows: partitions are chapters, offsets are page numbers, and each consumer group keeps its own bookmark.*

Forget the mental model of a queue for a second — put it away entirely, because it's actively wrong for how Kafka works and the wrongness matters for everything above this rung. A queue is a to-do pile: something arrives, a worker takes it, it's gone. A Kafka topic is a log: an append-only, ordered sequence of records that sits on disk and does not get shorter when you read it. Reading a log is like reading a logbook — you can start on page one, start on page four hundred, read it twice, and none of that changes what's printed on the page.

A topic is actually a set of independent, ordered logs called partitions, each with its own offset sequence starting at zero — an offset is nothing more than a record's page number within its partition. Producers usually pick a partition by hashing a key, so every record with the same key lands on the same partition in write order, forever — that's the mechanism; which key to actually choose is Part 6's whole subject. Ordering is guaranteed within one partition. It is not guaranteed across partitions, and there's no clock reconciling them — that's not a bug, it's the price of parallelism.

The single biggest departure from "queue" thinking: reading doesn't delete. The broker doesn't track who's read what — that's the consumer's own job. A consumer holds an in-memory current position (where it's reading from right now) and periodically commits that position back to Kafka as a durable checkpoint. Those two things — current position and committed offset — are different, and the gap between them is exactly where at-least-once delivery is born: crash after advancing your in-memory position but before committing, and you reprocess those records on restart. Multiple independent consumer groups can each read the same topic from the beginning, at their own pace, and none of them affects what any other group sees — that's fan-out, and it's free on a log in a way it's never free on a queue.

Old data leaves only two ways: time or size-based retention (delete whole segments past an age), or log compaction, which keeps only the latest record per key — turning the log into something closer to a durable key-value store you can replay to rebuild current state. A tombstone — a record with a null value — is how compaction expresses "delete this key."

**Worked example.** The payments platform has a topic called `payment-events`, six partitions, keyed by `account_id`. Every event for account 4821 — `PaymentCaptured`, `RefundIssued`, `ChargebackFiled` — hashes to the same partition and arrives at any consumer in exactly that order. Two separate consumer groups read this topic completely independently: `ledger-service`, which needs full history and never deletes anything, so the topic uses time-based retention at 400 days; and `current-balance-cache`, which only ever wants "the latest balance fact per account" and could in principle be rebuilt entirely from a compacted view. Ledger-service commits its offset after every batch of ten records; if it crashes between processing record 40,001 and committing that batch's offset, on restart it picks up back at 40,000 and reprocesses a handful of records it already handled — which is exactly why Part 4 exists.

**Self-quiz.**
1. Why is "Kafka deletes a message once it's consumed" wrong, and what two mechanisms actually remove records?
2. Two events for `account_id=4821` are published ten seconds apart. What ordering guarantee do you have, and what has to be true about the producer's key choice for it to hold?
3. What's the difference between a consumer's "current position" and its "committed offset," and why does the gap matter after a crash?

<details><summary>Answers</summary>
1. Reading never removes anything from a partition. Records disappear only via retention (age/size cutoff) or compaction (superseded by a newer record sharing the same key).
2. Guaranteed in order, as long as both events were produced with the same key (`account_id=4821`, in this case) so they hash to the same partition — same-partition order is preserved regardless of the time gap between them.
3. Current position is the in-memory "next offset I'll fetch," updated continuously but not durable. Committed offset is the last position durably checkpointed back to Kafka. On crash, anything advanced in current position but not yet committed gets redelivered on restart — that gap is the literal mechanical reason at-least-once delivery exists.
</details>

---

## Part 3 — Delivery Truths

**Handle:** *You can't have exactly-once delivery; you can only fake it — with at-least-once delivery plus a consumer that doesn't care about duplicates.*

Three things can happen to a message: it's delivered zero-or-one times and anything uncertain just gets dropped (at-most-once); it's delivered one-or-more times because the sender retries on any doubt (at-least-once); or it's delivered precisely once, always, no drops and no duplicates (exactly-once). The first two are real and achievable. The third one, across two independent systems talking over an unreliable network, is not — and it's worth understanding exactly why, because "exactly-once" shows up constantly in vendor marketing and you need to know when to distrust it.

Walk the failure window. A consumer receives a message, processes it — say, charges a card — and then sends an acknowledgment back. What happens if it crashes between "processed" and "acknowledged"? The sender never got confirmation, so its only safe assumption is "might not have happened, resend." But the work already happened. Resend, and you get a duplicate. Don't resend to avoid the duplicate, and if the crash actually happened before processing, you've silently lost the message instead. There is no timeout, no protocol trick, no cleverness that lets the sender reliably ask "did you actually finish?" because the acknowledgment itself can be lost too, recursively, forever. Every real system has to pick a side: drop on doubt, or retry on doubt. That's the whole menu.

This is exactly why "Kafka supports exactly-once, so I don't need to think about duplicates" is a trap. Kafka's exactly-once semantics — an idempotent producer plus transactions — genuinely deliver exactly-once processing for a pipeline that reads from Kafka, transforms, and writes back to Kafka, and stays entirely inside that boundary. The instant your handler's last step reaches outside Kafka — an HTTP call to a payments API, a write to a separate Postgres database — you're back outside that transactional boundary, and the crash-between-process-and-ack window is back in play, no matter what the broker's marketing page says.

So production systems converge on something narrower and more honest: at-least-once delivery at the transport layer, paired with a handler that's safe to run twice. If both halves hold, the observable outcome — the customer was charged exactly once — is indistinguishable from true exactly-once, even though duplicates were flying around underneath and got suppressed by the handler. That combination has a name: effectively-once. It's not a delivery guarantee, it's a property of the whole system once you account for what the handler does with repeats. This is the pivot the entire rest of the ladder stands on — idempotency isn't a hardening step you bolt on later, it's the other half of the only delivery strategy that actually works.

**Worked example.** The payment service processes `ChargeCard { customer_id: 4821, amount_cents: 8450 }`. It successfully charges the card through the payment gateway, then crashes before it can commit its own database row recording that fact. The order service, having received no confirmation within its timeout, retries the exact same charge request. If the payment service (or the gateway) has no way of recognizing "I already did this one," the customer is now charged $84.50 twice — $169.00 total instead of $84.50. That's the concrete cost of at-least-once without idempotency: not an abstract risk, a real double charge on a real card, for the most ordinary reason imaginable — a process crashing at an inconvenient millisecond.

**Self-quiz.**
1. In your own words, why is exactly-once delivery across two independent systems structurally impossible, not just hard?
2. What does Kafka's "exactly-once semantics" actually cover, and where does that coverage stop?
3. A telemetry pipeline drops the occasional "button clicked" ping under load with no retry, while the payments pipeline retries aggressively on any timeout. Name each one's delivery semantic and say whether the choice is defensible.

<details><summary>Answers</summary>
1. A receiver can never distinguish "seeing this for the first time" from "already processed this, and my ack got lost" — and the ack itself is subject to the exact same loss. There's no protocol that closes that gap with a finite number of messages, so every system must choose between risking loss or risking duplication.
2. It covers a consume-transform-produce pipeline that reads from Kafka and writes back to Kafka, using an idempotent producer plus transactions spanning the writes and the offset commit. It stops the moment a side effect leaves Kafka — an external API call or a non-Kafka database write.
3. Telemetry is at-most-once — defensible, because losing an occasional click is cheap and duplicating it (double-counting an interaction) is arguably worse for analytics. Payments is at-least-once — defensible for avoiding silent loss of a charge, but it obligates the handler to be idempotent, or customers get double-charged on retries.
</details>

---

## Part 4 — The Idempotent Consumer

**Handle:** *Design every consumer so being told the same fact twice changes nothing — the second delivery should bounce off.*

Part 3 left you with an uncomfortable but honest deal: duplicates are not a rare edge case, they're a certainty you plan for. So the question here is mechanical — given that duplicates will arrive, how do you make sure they're harmless? The word for that property is idempotent: applying an operation twice produces the same result as applying it once. `balance = 500` is idempotent — run it a hundred times, balance is 500. `balance += 500` is not — run it twice, balance is wrong by exactly 500, silently, with no error anywhere.

Some operations are naturally idempotent and need nothing extra — an absolute-value set, an upsert keyed by a stable ID, a delete of something that might already be gone. If your whole handler is built from operations like these, you're done. Everything else needs manufactured idempotency: you attach a stable, business-meaningful identifier to the unit of work — an idempotency key — and remember which keys you've already seen. The key has to identify the fact, not the delivery attempt: a Kafka offset is broker plumbing that doesn't survive a topic recreation or a republish through a different channel. An order ID, a payment intent ID, a client-generated UUID that survives every retry of the same logical request — those are real idempotency keys, minted exactly once per real occurrence, not regenerated on every retry attempt.

The mechanism that actually enforces this is a processed-messages table: on each delivery, in one local database transaction, check whether the key is already present — if so, do nothing, it's a duplicate; if not, do the real business write and insert the key into the table, in that same transaction. That "same transaction" clause is the entire crux of this rung. Check-then-write as two separate transactions reopens the exact race you were trying to close: the consumer writes the business row, crashes before recording the key, gets redelivered, and duplicates the write anyway — dedup theater that doesn't dedup under the failure mode it exists to prevent. One local transaction means the database's own atomicity guarantees you: either both the fact-of-processing and the effect land, or neither does. Only after that commit do you acknowledge the message — acking first reopens the whole problem.

TTLs on that dedup table are a pragmatic, bounded tradeoff, not a correctness guarantee — keep every key forever and storage grows unbounded; expire too aggressively and a legitimately late redelivery slips through unrecognized. Size the window to the longest realistic redelivery gap you'd actually see, and accept explicitly that anything beyond it is unprotected. And idempotency at the edges — a payment API, an email provider — is where you don't control the other side. Good payment APIs accept a client-supplied idempotency key and guarantee retries return the original result. Email is often the honest exception: many providers have no such concept at all, and an occasional duplicate "your order shipped" email is sometimes an accepted business risk rather than a problem worth more infrastructure.

**Worked example.** The `ChargeCard` handler processes `{ idempotency_key: "chg_ord4821_v1", customer_id: 4821, amount_cents: 8450 }`. First delivery: the handler's transaction checks `processed_messages` for `chg_ord4821_v1`, finds nothing, charges the card through the gateway, inserts the key, commits, acks. A rebalance later redelivers the exact same message. Second delivery: same transaction checks the table, finds `chg_ord4821_v1` already recorded, skips the charge entirely, commits a no-op, acks. The customer's card shows one $84.50 charge, not two — not because the broker guaranteed anything, but because the handler was built to shrug at repeats.

**Self-quiz.**
1. Why can't the broker solve duplicate delivery for you, no matter how strong its guarantees are?
2. Why must the dedup check and the business write happen inside the same local transaction?
3. Give one naturally idempotent write and one that needs manufactured idempotency, and say what makes the difference.

<details><summary>Answers</summary>
1. The broker's guarantee stops at delivery — it can promise a message arrives at least once, but it has no visibility into your handler's side effects. Only the handler knows what "already done" means for its own effect.
2. If they're separate transactions, a crash between them — write succeeds, key-recording doesn't — means a redelivery duplicates the write anyway, the exact failure the pattern exists to prevent. One transaction makes both changes atomic: both land or neither does.
3. Naturally idempotent: `status = "captured"` — an absolute set; replay leaves the same state. Needs manufacturing: `balance += amount_cents` — an increment; replay compounds the effect unless a dedup key blocks the repeat. The difference is whether the operation's own shape absorbs repetition or needs bookkeeping to detect it.
</details>

---

## Part 5 — Atomic Handoff

**Handle:** *Never write to two systems and hope. Write once — to your database — and let something reliable copy the fact out afterward.*

You just charged a card. Now you need to tell the rest of the system, so you write the obvious code: insert the order row, commit, then publish `PaymentCaptured` to Kafka. This looks fine until you ask what happens if the process dies between the commit and the publish. The order exists. No event ever goes out. The ledger never hears about it. Flip the order — publish first, then commit — and a database failure after publish leaves the ledger reacting to a payment that doesn't officially exist. This is the dual-write problem: two systems, each with their own idea of "committed," and no way to make one atomic operation span both. You cannot roll back a Kafka publish. You cannot two-phase-commit a database transaction against a broker. Whichever order you write in, there's a crash window where the two disagree.

Trying to be careful about ordering doesn't fix it — retry logic just narrows the window, it doesn't close it, because the retry itself can fail mid-attempt. The actual fix changes what you're committing, not how carefully you sequence the commits. Don't publish to Kafka in the same breath as the business write. Instead, write the fact that you need to publish into a table in the same database, in the same local transaction, as the business write itself — an outbox table. Both inserts are ordinary rows in the same database, and a single ACID transaction either commits both or neither, because relational transactions are the one thing your database already guarantees atomically for free. You haven't touched Kafka yet. You've turned a cross-system atomicity problem into a single-system one.

A separate process — the relay — reads unpublished outbox rows and actually publishes them to Kafka, marking each one done only once the broker acknowledges. If the relay crashes mid-publish, it just resumes later; unpublished rows are still sitting in the table. This gives you at-least-once delivery to Kafka, with the crash-safety coming from the database transaction rather than careful network-call sequencing — and it's exactly why Part 4's idempotent consumers still matter downstream: the relay can publish a row twice if it crashes right after a successful publish but before marking the row done. The outbox removes the possibility of losing the event; it does not remove the need for idempotency.

Two ways to build the relay. A polling relay is a background job querying the table on a schedule — simple, but it adds latency and continuous read load. Change Data Capture — Debezium is the standard tool — instead tails the database's own write-ahead log, the same log Postgres uses for replication and crash recovery, and turns each committed row change into an event the instant the transaction commits, with no polling delay. The important distinction underneath both: the outbox table is the deliberate, versioned, public contract you designed — not a mirror of your internal `orders` table. Point CDC at your business tables directly and you've exposed your internal schema as the event contract, so any rename or refactor for unrelated reasons breaks every consumer. Point CDC at the outbox and you can refactor `orders` freely as long as the outbox-writing code keeps producing the same event shape.

**Worked example.** The order service's checkout handler runs one transaction: `INSERT INTO orders (...) VALUES (...)` and `INSERT INTO outbox (id, event_type, payload) VALUES (uuid(), 'PaymentCaptured', '{"payment_id":"pay_9f3","amount_cents":8450,"customer_id":4821}')` — both committed together or not at all. A Debezium connector tailing the database's write-ahead log sees that outbox insert the moment the transaction commits and publishes it to `payment-events` within milliseconds, marking the row published. If the connector crashes right after Kafka acknowledges but before it marks the row done, it republishes the same row on restart — a genuine duplicate delivery, which the ledger service's idempotent consumer (Part 4, key = `payment_id`) absorbs without a second entry ever landing in the ledger.

**Self-quiz.**
1. Why doesn't wrapping the database write and the Kafka publish in a try/catch with a retry actually solve the dual-write problem?
2. Does the outbox pattern give you exactly-once delivery to Kafka? What does it actually give you?
3. Why is pointing raw CDC directly at your `orders` table a worse idea than pointing it at a dedicated outbox table?

<details><summary>Answers</summary>
1. The crash window doesn't disappear, it just narrows — the process can still die between the two writes or mid-retry. You need the two writes to become one atomic write to one system, which is exactly what moving the event into the same database transaction does.
2. No — it gives you at-least-once delivery, the same honest contract from Part 3. The relay can crash after Kafka acks a publish but before marking the row done, causing a duplicate publish on resume. Idempotent consumers downstream are still required.
3. Raw CDC on a business table exposes your internal schema as the event contract — any rename or refactor for unrelated reasons becomes a breaking change for every consumer. A dedicated outbox table is a deliberately designed, stable payload decoupled from the internal schema, so you can refactor the business table freely.
</details>

---

## Part 6 — Order and Its Limits

**Handle:** *Ordering is a per-key promise, not a global one — pick the key that carries the ordering your domain actually needs, and design consumers to shrug at everything else.*

Kafka's ordering guarantee is real, strong, and completely local: within a single partition, messages arrive at a consumer in the exact order they were written. Across partitions there's no guarantee at all — not "usually," not "unless something goes wrong," genuinely none. Two messages sent to different partitions can and eventually will arrive out of order relative to each other. Since only one rail actually gets ordering, the design question that matters is: which rail does each fact belong on?

A producer doesn't choose a partition directly — it chooses a key, and Kafka hashes that key to pick the partition, so every message sharing a key lands on the same partition in write order, forever. The design question this creates is really a key-selection question: what identity do two events need to share in order for their relative order to actually matter? Key by the aggregate whose internal state transitions must stay consistent — an order, an account, a device — not by something coarser "to be safe." Two different orders don't need ordering relative to each other; they're independent stories. Two debits against the *same* account absolutely must apply in the order they occurred, or the balance is wrong.

Ordering and load-balancing pull in opposite directions, and that tension is the whole game here. Finer-grained keys spread load evenly and buy concurrency; coarser keys buy a stronger ordering guarantee and risk a hot partition — one key so busy its single partition becomes a bottleneck no amount of adding consumers can fix, because only one consumer per group can ever read one partition at a time. There's no trick that dissolves this; it's real judgment about what your domain's causal dependencies actually are, not what you assumed out of caution. Narrow the key to what genuinely needs ordering, or accept the hot key and size for it deliberately — those are the two honest options.

Rebalancing — reassigning which consumer instance owns which partition — doesn't touch a partition's contents; it's a liveness concern, not an ordering one. Repartitioning — changing the partition count — is the one that actually breaks assumptions, because it changes the hash-to-partition mapping for essentially every key. A key that used to always land on partition 2 might now land on partition 5, silently splitting one ordered stream's history across two partitions with no defined relationship between them. This is why production topics are usually over-provisioned up front rather than resized reactively.

And even with a perfect key, disorder still happens — a retry pulls a message out of sequence, a redelivery lands late. A mature consumer treats "this arrived out of order" as expected, not exceptional, using version or sequence numbers to detect it, last-write-wins to resolve it cheaply for current-state projections, a bounded reordering buffer when every intermediate state actually matters, or — the deepest fix — commutative event design, where applying events in any order produces the same result.

**Worked example.** The `payment-events` topic is keyed by `account_id`, six partitions. Account 4821's events — `PaymentCaptured`, then two days later `RefundIssued` — both hash to partition 3 and are guaranteed to arrive at the ledger consumer in that exact order: capture, then refund, balance correctly nets to zero. But account 4821's `PaymentCaptured` and account 9002's unrelated `PaymentCaptured`, landing on partitions 3 and 5 respectively, have no defined relative order at all — a consumer computing "total platform revenue this second" cannot assume it saw them in wall-clock order. Now say one big enterprise customer, account 1001, generates 40% of total platform payment volume — its partition becomes a serial bottleneck no amount of adding ledger-service consumers can relieve, because that one account's events can only ever be read by one consumer at a time. The team's mitigation: keep `account_id` as the key (account-level ordering genuinely matters for reconciliation), but size that one partition's throughput ceiling deliberately rather than fighting it, since narrowing the key below "account" would break the very ordering guarantee reconciliation depends on.

**Self-quiz.**
1. A topic has eight partitions. Two events for the same `account_id` are produced twelve seconds apart. What ordering guarantee do you have?
2. Why does adding partitions to a live topic put existing ordering assumptions at risk, even though no partition's own contents get reordered?
3. A team keys everything by `region` "to keep things simple," and one region is 70% of volume. What's going wrong, and what's one fix that doesn't abandon ordering where it's actually needed?

<details><summary>Answers</summary>
1. Guaranteed in order — same key means same partition, and within a partition Kafka preserves send order regardless of the time gap, as long as both sends stayed on the happy path.
2. The key-to-partition hash mapping depends on partition count. Changing the count changes where new messages for a given key land while old messages for that key stay on their original partition — a consumer reading "all events for this key" now has to reconcile two partitions' histories with no defined relative order between them.
3. The hot `region` key collapses onto one partition and becomes a throughput ceiling nothing can relieve. Fix: narrow the key to the actual ordering-sensitive unit — e.g. `account_id` within a region — if region-wide ordering was never truly required, keeping the coarser key only where cross-entity ordering within it is a genuine requirement.
</details>

---

## Part 7 — Failure Lanes

**Handle:** *Give every message two exits: the happy path and a well-lit failure lane. A message with nowhere to fail to will block everyone behind it.*

Two kinds of failure exist, and they need opposite responses. A transient failure — a database timeout, a network blip, a rate limit that clears in a second — deserves a retry; the message wasn't the problem, the environment was, momentarily. A permanent failure — a payload that will never deserialize, a foreign key that will never exist, a bug that throws identically on every attempt — is a poison pill, and no amount of retrying changes the outcome. The trouble is your consumer usually can't tell which one it's looking at from a single failed attempt, so the practical answer isn't "detect poison pills up front," it's "retry a bounded number of times with growing patience, and once that budget is spent, stop guessing and quarantine it."

The reason this matters at all is head-of-line blocking. A Kafka partition is an ordered log a consumer reads sequentially, committing its offset as it goes. If message five thousand is a poison pill and the policy is "retry in place until it succeeds," the consumer never advances past 4,999 — everything behind it, even messages for entirely unrelated customers, sits stuck. One bad order for one customer delays every other customer sharing that partition. Retrying in place inside the main consumer loop makes this worse, not better: it blocks the partition for the sleep duration, and exponential backoff wants delays that grow into minutes or hours — you cannot hold a partition hostage that long hoping a downstream service recovers.

The standard fix moves retries out of the main topic entirely: on failure, publish to a separate retry topic — sometimes staged, thirty-second, five-minute, one-hour delays — and commit the main offset anyway. A retry consumer waits out the delay and re-attempts, or republishes to the next stage. The main partition never blocks. The tradeoff you've explicitly accepted: the retried message lands back in processing later and out of its original sequence relative to whatever came after it on the main topic — a deliberate, named cost, not an accident.

After a bounded number of attempts — three, five, ten, there's no universal right number, only a tradeoff between giving transient failures real time to clear and letting bad messages loiter unaddressed — a message that still fails gets dead-lettered: published to a DLQ and removed from the retry cycle. This is a parking lot, not a trash can, and it's useless for debugging unless it carries the source topic/partition/offset, the error and ideally a stack trace, the attempt count and history, timestamps, and the untouched original payload. Without that metadata a DLQ is a graveyard someone has to reverse-engineer. And a DLQ nobody watches is a slow, silent data-loss mechanism wearing a safety net's clothing — it only keeps its promise if depth and age are actively alerted on and there's a real, owned replay procedure.

**Worked example.** `RefundIssued { payment_id: "pay_9f3", refund_cents: 8450 }` fails processing three times: first attempt times out reaching the ledger database (transient — the DB was mid-failover), gets published to the 30-second retry topic; second attempt, at t+30s, succeeds against the now-healthy database — done, no DLQ needed. Contrast a different message the same day: `RefundIssued { payment_id: "pay_bad", refund_cents: -50 }` — a negative refund amount that will never validate, ever, no matter how many times you retry it. It burns through all five configured attempts over four hours of staged backoff, each one failing identically on the same validation check, and lands in the DLQ carrying its source offset, the validation error ("refund_cents must be positive"), five timestamped attempts, and the original payload — ready for an engineer to look at, realize it's a data bug upstream, fix the producer, and replay the corrected payload back through.

**Self-quiz.**
1. Why does retrying a poison pill in place, on the main partition, cause problems beyond wasting time on that one message?
2. What's the minimum metadata a dead-lettered message needs to carry, and why does each piece matter?
3. Why isn't "we have a DLQ" enough to claim "we never lose messages"?

<details><summary>Answers</summary>
1. It blocks the consumer's offset from advancing past the stuck message, so everything behind it on that partition — possibly for entirely unrelated entities — is delayed indefinitely. One bad message becomes an outage for everyone sharing that partition.
2. Source (topic/partition/offset) to locate it in context; the error to know what went wrong; attempt history to distinguish "failed fast on a bug" from "genuinely retried and never recovered"; timestamps to gauge staleness; the untouched original payload so it can be replayed once fixed. Missing any of these forces a human to reconstruct context that existed at failure time but is gone afterward.
3. A DLQ only prevents silent loss if something monitors its depth and age and there's an actual replay procedure. An unmonitored DLQ that grows unbounded, or ages past a retention window nobody tracked, means messages are still effectively lost — just later and more quietly than being dropped outright.
</details>

---

## Part 8 — Sagas

**Handle:** *A saga trades one big transaction for a chain of small ones plus an apology plan — and you must write the apologies before you ship the chain.*

In a monolith with one database, a multi-step business operation is trivial — wrap it in a transaction, and if step four fails, the database rolls back steps one through three for free. The moment payment, inventory, and shipping become separate services with separate databases, that free rollback disappears — there's no ambient mechanism that undoes "reserve inventory" when "charge the card" fails five services later. Two-phase commit exists as the classic fix from the single-database world, but it doesn't survive contact with real microservices: it requires every participant to be reachable and to hold locks open for the duration of a coordinator's vote, which is exactly the tight coupling and availability risk splitting into services was meant to avoid — a payment gateway you don't operate isn't going to hold a lock open for your convenience.

The saga pattern is the honest replacement: instead of one atomic transaction spanning five services, you write five separate local transactions, each committing immediately in its own service, each publishing something that triggers the next. If everything succeeds, you're done, no coordinator needed. If a step fails, you run compensating transactions — new, forward-moving operations that semantically undo the effect of steps that already committed. The single most important correction here: compensation is a new fact, not a rollback. "Reserve inventory" doesn't get erased; "release inventory" runs as a brand-new transaction, possibly after other services or humans have already observed and acted on the original. `CancelOrder` doesn't make `OrderPlaced` un-happen — it says the order that did happen is now cancelled.

Two ways to coordinate. Choreography: no central coordinator, each service reacts to events and publishes the next one itself — maximally decoupled, but the saga's shape is smeared across every service's subscriptions, so answering "what happens when payment fails" means tracing handlers across the whole system. Orchestration: a dedicated component issues commands and tracks the saga as an explicit state machine — the logic lives in one readable place, at the cost of every participant now being coupled to the orchestrator's commands, and the risk of that orchestrator accreting business logic that participants should own. Two or three linear steps, low branching — choreography is usually fine. Many steps, real branching, a flow likely to change — orchestration wins as soon as you need to reason about the saga as a whole.

Not every step is compensatable — the ones that aren't are pivot steps, the point of no return. Order the saga so genuinely irreversible actions happen as late as possible, after the cheaper, more failure-prone steps have already cleared — put "charge the customer" near the end, not the start, so an easy-to-compensate late failure never has to un-charge a card. And because each local transaction commits immediately and is visible to concurrent readers before the whole saga finishes, you get anomalies a single ACID transaction never has: dirty reads, where another process acts on a saga's intermediate state right before it aborts and compensates, and lost updates, where a concurrent change gets silently overwritten by a compensation that didn't know about it. Countermeasures — semantic locks (a business-level "this order is PENDING" flag), commutative updates (append-only ledger entries instead of a mutable total), re-reads before compensating — don't restore the isolation a single transaction had for free; they're deliberate per-step decisions you make because you already know isolation is gone.

**Worked example.** Placing an order runs a four-step saga: `ChargeCard` ($84.50, payment service, local commit), `ReserveInventory` (SKU-119, inventory service, local commit), `ScheduleShipment` (shipping service, local commit), then finally `SendConfirmationEmail` — deliberately last, because it's the pivot: emails can't be un-sent, so it's placed after everything reversible has already succeeded. Say `ReserveInventory` fails because SKU-119 is out of stock. The saga has already committed `ChargeCard`, so it runs one compensation: `RefundCard { payment_id: "pay_9f3", amount_cents: 8450 }`, a new forward transaction, not a database rollback — the original charge stays in the payment service's history, forever, as a fact that happened and was later reversed. No compensation for `ScheduleShipment` or `SendConfirmationEmail` runs, because neither ever executed. The order ends in a `Cancelled` state, and the customer's statement shows a charge followed by a refund, not a charge that silently vanished.

**Self-quiz.**
1. Why doesn't 2PC survive contact with real microservices, even though it would give true cross-service atomicity?
2. Why is a compensating transaction not the same thing as a rollback?
3. What is a pivot step, and how should its position in the saga be chosen?

<details><summary>Answers</summary>
1. 2PC requires every participant to be reachable and to hold locks on its resources for the duration of the coordinator's vote — that couples every participant's availability to every other's, exactly the tight coupling splitting into services was meant to avoid. A third-party service you don't operate generally won't hold a lock open for your vote at all.
2. A rollback undoes a change that was never durably visible to anyone else — as if it never happened. A compensating transaction runs after the original already committed and possibly was observed or acted on elsewhere, so it's a new forward fact layered on top of history, not an erasure of the original.
3. A pivot step is the point after which the saga can no longer be aborted by compensation — it must complete or be handled out-of-band. Place it as late as possible, after the cheaper, more failure-prone, easily-compensatable steps have already succeeded, so irreversible actions are the last thing that can fail.
</details>

---

## Part 9 — Two Ways to Share State

**Handle:** *Notification says "something happened, come look"; state transfer says "here's everything you need"; event sourcing says "the happenings ARE the database." Each step buys autonomy and pays in consistency.*

Everything through Part 8 answered "how do I get a fact from A to B without losing or duplicating it." This rung asks a different question: once B has the fact, what does B actually keep, and where does the truth live? Three answers sit on one axis, not a menu of unrelated choices.

Event notification, the cheapest end: the event is thin — "payment 9f3 changed" — and any consumer that cares calls back to the source service for the details. There's exactly one copy of the truth, so a consumer can never be looking at stale data, but it's re-coupled at read time — if the producer is down, a consumer needing details is stuck even though the event itself arrived fine.

Event-carried state transfer, the middle: the event is fat — it carries the customer ID, the amount, the status, everything a consumer needs — and the consumer materializes its own local replica, often called a projection or read model, by folding the event stream. Once built, the consumer serves reads with zero calls back to the producer, at any latency it wants, even if the producer goes completely offline. The cost: the replica is only as fresh as the last event it processed — a straightforward instance of eventual consistency, the same idea you've already seen with idempotency and ordering, now showing up as "your read model versus the live source."

Event sourcing, the far end, is a different claim entirely — not "replicate the state," but "there is no other state, the log is the only source of truth." You don't store a current balance directly; you store `AccountOpened`, `FundsDeposited`, `FundsWithdrawn`, and the balance is a computed fact — fold every event for that account, in order, and it falls out. This inverts the normal relationship: in a conventional system the current row is primary and the event, if you even keep one, is a byproduct. In event sourcing the event history is primary and the current row, if you materialize one at all, is a derived, disposable cache — delete it and rebuild it from the log with nothing lost. Real reasons to want this: a perfect audit trail by construction rather than discipline, natural temporal queries ("what was the balance on March 3rd" is just "replay up to March 3rd"), and the ability to build a brand-new read model from history you never explicitly planned to keep for that purpose.

And the honest costs, because this is the part that gets skipped: you can never edit the past, so a schema mistake from five years ago is still being folded today, forcing upcasting or versioned event types rather than a simple table migration. Replay time grows with history, which is why real event-sourced systems add snapshots — a saved "state as of event N" so rehydration only replays what's after it. Ad-hoc queries against a raw event log are painful — "every account over $10,000" means rehydrating every single aggregate — so event-sourced systems almost always pair the log with a projection anyway, which quietly reintroduces state-transfer-style eventual consistency inside your own system. Most systems should stop at event-carried state transfer. Reach for event sourcing only when the domain itself is fundamentally about a sequence of things happening — ledgers, audit-critical systems, "what was true when" as a first-class business question — not because a log sounds more architecturally serious than a table.

**Worked example.** The payments platform's `current-balance-cache` consumer is event-carried state transfer: it listens to fat `PaymentCaptured` and `RefundIssued` events and keeps a local table of `account_id -> current_balance_cents`, serving instant reads with no call back to the ledger service — accepting that during a brief lag window (typically under a second) it might show a slightly stale balance. The ledger service itself, though, is event-sourced: account 4821's true balance is never a stored number at all, it's the fold of `FundsDeposited(8450)`, then later `FundsWithdrawn(8450)` for the refund, computed on demand as $0.00 net. If a bug is ever suspected in that account's history, the team can rehydrate account 4821 from event zero and get the exact balance at any point in time — a query "current-balance-cache" was never built to answer, because it only ever kept the latest fact, not the sequence.

**Self-quiz.**
1. What's the actual difference in claim between event-carried state transfer and event sourcing — not "fat vs thin event," but what each says about where the truth lives?
2. Why do event-sourced systems need snapshots?
3. Given a domain that just needs "let other services know my current state without calling me every time," which pattern fits, and why is event sourcing usually the wrong reach?

<details><summary>Answers</summary>
1. ECST says the producer's own state is still the source of truth, and the fat event is just how a replica gets copied to consumers. Event sourcing says there is no separate source of truth elsewhere — the log itself is the truth, and any "current state" table is a derived, rebuildable cache of it.
2. Rehydrating an aggregate means replaying its full event history, and replay time grows with the number of events. A snapshot is a periodically saved "state as of event N" so rehydration only replays events after the snapshot, bounding replay time instead of letting it grow forever.
3. Event-carried state transfer fits — a fat event and a local replica solve exactly that problem at moderate cost. Event sourcing answers a different question ("is what-happened-when itself the business truth?") and imposes costs — immutable-history evolution, replay/snapshot complexity, harder ad-hoc queries — that a "just give me a fresh local copy" requirement doesn't justify.
</details>

---

## Part 10 — Contracts and Judgment

**Handle:** *An event schema is an API you published to consumers you can't see and can't redeploy — evolve it like a public contract, and reach for events only when the decoupling is worth that contract.*

Every rung before this assumed the event's shape was fixed and asked how to move it safely. This one asks what happens when the shape itself needs to change — and whether you should have used events at all. An event schema is worse than a public REST API in one specific way: there's usually no version pinned in a URL, no request-response cycle where a caller immediately notices breakage. A consumer team deploys new code against a topic you've published to for two years, and it either works or it silently drops fields or misinterprets a repurposed one, and you will not be in the room when that happens.

Compatibility is defined by who deploys when, not by what changed. Backward compatibility: new consumer code can read old-shaped data — this is what lets consumers upgrade before every producer has finished rolling out. Forward compatibility: old consumer code can read new-shaped data without crashing — this is what lets producers upgrade first. Full compatibility, both holding at once, is the real target for any topic whose consumers you don't control the release schedule of, which in practice is almost every topic, because independent teams deploy independently and you cannot force a global cutover.

Mapped onto that: adding a new optional field with a default is always safe — old consumers ignore what they don't know, new consumers reading old messages get the default. Removing an already-unused optional field, or widening a type, is usually safe with care. Renaming a field, changing its meaning while keeping the name, or removing a field consumers still read — always breaking, never a silent in-place edit. A schema registry enforces this mechanically at publish time, rejecting an unsafe change before any consumer ever sees it — turning a production incident discovered weeks later into a deploy-time rejection.

When a change genuinely can't be additive — a rename, a field split — you run it in three separately-shippable steps: expand (add the new field alongside the old, producer writes both, nothing breaks), migrate (consumers switch to the new field on their own release schedule, both are being written so both work), contract (once telemetry confirms nobody reads the old field, the producer stops writing it and it's retired). Skip the contract step, which teams routinely do, and five years later two fields exist with nobody sure which is authoritative. For a genuine semantic break — not just a shape change but a meaning change — upcasting at a thin translation layer or, as the expensive last resort, a whole new topic version, are your two real options.

Before signing off on any event-driven design, run it against four recurring defects, each a callback to an earlier rung: a hidden dual-write (Part 5), a non-idempotent handler (Parts 3 and 4), a cross-partition ordering assumption (Part 6), a compensation gap in a saga (Part 8). And the least technical, most senior judgment call in the whole ladder: the architect's veto. Events buy decoupling, but that decoupling costs an immediate answer, costs eventual rather than immediate consistency, and costs a permanent schema obligation to consumers you can't see. Reach for events when multiple, independently-evolving consumers genuinely need the same fact and none needs an instant answer back. Reach for a plain synchronous call — or don't split the service at all — when there's exactly one caller and one callee and the caller needs the answer right now to proceed. A design that's technically correct event-driven code — clean schemas, idempotent consumers, well-compensated sagas — solving a problem a function call would have handled with less machinery is still the wrong design.

**Worked example.** The `PaymentCaptured` schema needs a new field, `settlement_currency`, because the platform is about to support non-USD accounts. That's purely additive — new optional field, defaults to `"USD"` for every existing producer — ships in one deploy, safe under both compatibility directions, no registry rejection. Six months later the team realizes `customer_id` was a bad name — it's really a `payer_id`, since B2B accounts pay on behalf of other customers — and needs to rename it. That's structural: expand (start writing both `customer_id` and `payer_id` with the same value, one deploy), migrate (the ledger service, the fraud service, and the analytics pipeline each switch to reading `payer_id` on their own schedules over the following month), contract (once telemetry shows zero reads of `customer_id` for two weeks straight, the producer stops writing it — a separate, later deploy). Finally, the team debates whether `PaymentCaptured` should become a synchronous call instead, since fraud-scoring technically wants a real-time hold decision before the charge finalizes — that's the veto question, and the answer here is no: three independent consumers genuinely want the same fact on their own schedules, and the one consumer that does need an instant answer (fraud's pre-charge hold) is correctly implemented as a separate synchronous `CheckFraudRisk` command that happens *before* `ChargeCard` is even attempted, not as a listener on `PaymentCaptured` after the fact.

**Self-quiz.**
1. Why does "backward compatible" specifically mean new code reading old data, and what deployment order does it protect?
2. You need to rename `customer_id` to `payer_id` on a widely-consumed topic. Why can't this happen in one deploy?
3. Name the four classic event-driven design defects from the review checklist, and which earlier rung each comes from.

<details><summary>Answers</summary>
1. It protects the case where consumers upgrade before producers finish rolling out — old-shaped data is still being written by some producers, so new consumer code must be able to read it. It's named from the consumer's perspective: compatible with data from the past.
2. A rename is simultaneously a removal (breaks anyone still reading the old field name) and an addition (does nothing until consumers read the new name) — no single deploy is safe for both old and new consumers at once, since you don't control when each team redeploys. It has to go through expand, migrate, then contract.
3. Hidden dual-write (Part 5, outbox); non-idempotent handler (Parts 3–4, delivery guarantees and idempotent consumer); cross-partition ordering assumption (Part 6, ordering limits); compensation gap (Part 8, sagas).
</details>

---

## Glossary

- **Event** — a fact about the past, broadcast to zero-to-many listeners, immutable, un-rejectable.
- **Command** — an instruction aimed at exactly one owner, capable of failing in a way the sender needs to know about.
- **Topic / Partition / Offset** — a named log made of independent ordered sub-logs (partitions); an offset is a record's position within one partition.
- **Consumer group** — a named set of consumers dividing a topic's partitions among themselves; each partition owned by one member at a time.
- **At-most-once / At-least-once / Exactly-once** — delivered zero-or-one times, silently dropping on doubt; delivered one-or-more times, retrying on doubt; delivered precisely once (unachievable across independent systems).
- **Effectively-once** — the practical outcome of at-least-once delivery plus an idempotent handler: duplicates arrive, but change nothing.
- **Idempotency key** — a stable, business-meaningful identifier for one real-world unit of work, used to detect and skip duplicate processing.
- **Dual-write problem** — the impossibility of atomically committing to two independent systems (a database and a broker) with one operation.
- **Transactional outbox** — a table in the same database as your business data, written to in the same local transaction, holding events awaiting relay to a broker.
- **CDC (Change Data Capture)** — reading a database's write-ahead log to capture committed row changes as an event stream, without polling.
- **Partition key** — the value a producer supplies that determines which partition a message hashes to; same key, same partition, forever.
- **Hot partition** — a partition overloaded because one key (or a small set) dominates volume, creating a bottleneck no added consumers can relieve.
- **Poison pill** — a message that fails deterministically on every attempt; retrying it changes nothing.
- **Dead letter queue (DLQ)** — a terminal topic for messages that exhausted their retry budget, holding enough metadata to diagnose and replay them.
- **Saga** — a business operation implemented as a chain of local transactions across services, with compensating transactions defined for undoable steps.
- **Compensating transaction** — a new, forward-moving transaction that semantically reverses an earlier committed step; never a rollback.
- **Pivot step** — the point in a saga after which the operation can no longer be aborted by compensation.
- **Choreography / Orchestration** — saga coordination with no central coordinator (each service reacts to events) versus a central state machine issuing commands.
- **Event notification** — a thin event; consumers call back to the producer for details. Single source of truth, synchronous read dependency.
- **Event-carried state transfer (ECST)** — a fat event; consumers materialize their own local replica. No read-time dependency, eventually consistent.
- **Event sourcing** — the append-only event log is the sole source of truth; current state, if materialized, is a derived, disposable cache.
- **Snapshot** — a periodically saved "state as of event N," bounding rehydration time in an event-sourced system.
- **Backward / Forward / Full compatibility** — new code reads old data / old code reads new data / both hold at once.
- **Expand-migrate-contract** — a three-phase schema evolution pattern: add the new shape, let consumers migrate at their own pace, then remove the old shape.
- **Schema registry** — a service that stores versioned schemas per topic and enforces a compatibility rule at publish time.
- **Architect's veto** — the judgment call to reject an event-driven design for an interaction that doesn't actually need decoupling.
