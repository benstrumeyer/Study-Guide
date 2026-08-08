# L08 — Dead-Letter Queues, Retries, and Backpressure

> **Real consumers fail; the art is failing well**: wrap every consumer in a failure envelope — retry the fixable, quarantine the poison, and push back before the queue swallows your system.

**Tier:** Advanced  ·  **Lesson handle:** A full failure envelope for one consumer: retry policy, DLQ trigger and metadata, alert and replay procedure, and a chosen backpressure stance.

---

## Intuition

Picture a busy customer-service returns desk at a department store. Hundreds of customers arrive each day with items they want to exchange or refund.

Most problems are fixable. The payment terminal goes offline for thirty seconds — you wave the customer to a waiting chair and try again in a minute. The system comes back up, the transaction goes through, the customer leaves happy. That is a **transient failure**: real, but temporary. The right response is patience with limits.

Some problems are not fixable by waiting. A customer walks up with a receipt for a product your store stopped carrying three years ago — no manager override will fix this. You cannot process it, and you certainly cannot make the forty people behind this customer wait while you try the same failing lookup over and over. You put the receipt in a special **problem-orders bin** — a separate box that a supervisor checks each morning, figures out what happened, and resolves. That is a **dead-letter queue**.

And sometimes the desk itself is overwhelmed. When the line stretches out the door and new customers keep arriving faster than you can serve them, you have three choices: post a sign that says "Closed — come back tomorrow" (load shedding), have someone at the door ask customers to slow their arrival (slow producers), or open a second waiting area with more chairs (buffer). Each choice has a cost. The one you never get to make is "ignore it and hope" — that just means customers pack the aisles until the store can't function. That is what an **unbounded queue** does to your system.

This lesson is about building the failure envelope that wraps every consumer you write: the retry policy, the dead-letter queue, the alert and replay procedure, and the backpressure stance. Together they turn a consumer that occasionally panics into one that degrades gracefully.

---

## What's actually happening

### Transient vs permanent failure

The first decision you make when a consumer throws an error is: could this resolve itself if I try again?

**Transient failures** have external causes that may change on their own: a downstream HTTP service returned a 503, a database connection pool was momentarily exhausted, a network hiccup caused a timeout. The message itself is fine. Given another attempt in a few seconds, processing may succeed.

**Permanent failures** — often called **poison messages** — are different in kind. The message itself is the problem. Maybe it is malformed JSON that your deserializer will never accept. Maybe it references a foreign key that does not exist and never will. Maybe there is a bug in your code that causes it to crash deterministically on this message's shape. Retrying a poison message is not patience; it is a loop. You will burn CPU, accumulate errors, and — in a queue system where one partition processes messages head-to-head — you will block every subsequent message from being processed at all. A single poison message can halt a partition forever if nothing promotes it out of the way.

In practice you cannot always know which kind you have when you first catch an error. The practical heuristic: treat every failure as potentially transient for a bounded number of attempts, then treat it as permanent and route it to the DLQ. You are not asserting you know it is poison; you are asserting you will not let uncertainty block the line forever.

```mermaid
flowchart TD
    A["Message processing fails"] --> B{"Classified as<br/>transient or permanent?"}
    B -->|transient| C{"Attempts < max?"}
    C -->|yes| D["Retry with backoff + jitter"]
    D --> A
    C -->|no| E["Route to DLQ"]
    B -->|permanent| E
    E --> F["Alert on-call, fix root cause,<br/>then redrive"]
```
*The retry-or-quarantine decision every failed message goes through.*

### Retry with exponential backoff and jitter

Retry is not "try again immediately." Trying again immediately after a failure is usually useless — if a database just refused a connection, it will almost certainly refuse the next one a millisecond later. You need time to pass.

**Exponential backoff** means each subsequent retry waits longer than the last, growing multiplicatively: attempt 1 after 1 second, attempt 2 after 2 seconds, attempt 3 after 4 seconds, attempt 4 after 8 seconds, and so on up to some configured ceiling (common ceilings: 30 seconds, 60 seconds, a few minutes depending on your SLA). This is the right shape because it gives the dependency progressively more time to recover while still retrying early enough to avoid unnecessary latency on the happy path.

But backoff alone has a subtle catastrophic failure mode: **the thundering herd**. Imagine a dependency goes down at 14:03:00. All your consumers fail at approximately the same moment. They all schedule their first retry at 14:03:01. They all fail again. They all schedule their second retry at 14:03:03. The dependency comes back up at 14:03:02.5 — and immediately gets slammed by a wall of synchronized retries from every consumer simultaneously, which can kill a system that just barely recovered. Every consumer is doing the same math and arriving at the same wall of traffic.

**Jitter** breaks the synchronization. Instead of waiting exactly `base * 2^attempt` milliseconds, each consumer waits `random(0, base * 2^attempt)` — a value drawn uniformly from zero to the ceiling. Now the retries spread across the window rather than spiking at the same instant. The dependency recovers into a trickle, not a wave. Jitter is not optional cosmetics; it is the difference between a system that recovers and one that re-kills its dependency every time it comes back up.

A common variant is "full jitter": `sleep = random(0, min(cap, base * 2^attempt))`. Another is "decorrelated jitter" which randomizes differently across attempts. The exact formula matters less than the presence of randomness. Pick one and use it everywhere.

```javascript
function backoffMs(attempt, base = 1000, cap = 60000) {
  const ceiling = Math.min(cap, base * 2 ** attempt);
  return Math.random() * ceiling; // full jitter: uniform between 0 and the ceiling
}
```
*Full jitter in four lines — the randomness is what keeps retries from arriving in lockstep.*

### Bounded retries and the DLQ trigger

You must put a number on the maximum retry count. "Retry up to 5 times" or "retry up to 10 times" — the exact number is less important than the fact that it is finite. After N attempts have all failed, you stop retrying and route the message to the **dead-letter queue**.

The DLQ is a separate queue or topic dedicated to messages that have exhausted their retry budget. The word "dead" is misleading — a well-operated DLQ is more like a quarantine ward than a morgue. The patient is not discarded; it is set aside for careful examination and, once the underlying problem is fixed, returned to normal processing via a **redrive** (also called a replay).

What metadata should accompany a message into the DLQ? At minimum:

- The **original message payload**, exactly as received, without modification.
- The **error** that caused the final failure — exception type, message, and ideally a stack trace.
- The **attempt count** — how many times was this tried before being dead-lettered?
- **Timestamps** for the original receipt and the final failure.
- The **source queue or topic** and partition/offset where the message came from, so you know where to replay it.
- Any **correlation IDs** or trace IDs that were on the original message.

This metadata is what allows an engineer to open the DLQ, read one entry, understand exactly what went wrong and where, and reproduce the failure locally. Without it, a DLQ is just a pile of opaque blobs that nobody can act on.

### Poison messages and head-of-line blocking

In a queue that processes messages strictly in order — or in a Kafka partition, which has a hard ordering guarantee — a single unprocessable message at the head can block everything behind it. This is called **head-of-line blocking**.

The symptom is a consumer that keeps reprocessing the same offset, failing, committing nothing, and making no forward progress. Lag accumulates on everything behind that message, even messages that would succeed perfectly. The solution is exactly what was described above — a finite retry budget followed by a DLQ move — but the urgency is higher in ordered systems. In a partitioned log, one poison message does not just slow you down; it stops you entirely on that partition until the message is moved out of the way.

Some systems provide a native DLQ facility (Amazon SQS has a first-class dead-letter queue concept; RabbitMQ has a dead-letter exchange). Others require you to implement the pattern yourself: catch the exception, check the attempt count, and if exhausted, publish to a separate DLQ topic before acknowledging the original. Either way, the pattern is the same.

### The DLQ as a human inbox, not a graveyard

The DLQ only has value if someone is watching it. A DLQ that silently fills and is never checked is worse than useless — it creates false confidence that failures are "handled" while actually discarding work.

The operational contract for a DLQ:

1. **Alert on non-zero depth.** Any message arriving in the DLQ should trigger an alert to an on-call rotation. Not a low-priority ticket — an alert. Something failed more than N times and a human needs to look at it.

2. **Inspect the message and the error.** The metadata you stored tells you what went wrong. Root-cause the failure: is it a data bug (a malformed message that a publisher sent), a code bug (your consumer crashes on a valid message shape), or an infrastructure problem (a dependency was unavailable for longer than your retry window)?

3. **Fix the cause first.** This is the trap most teams fall into: they replay the DLQ before fixing what caused the failures. If you redrive twenty messages into a consumer that still has the same bug, all twenty will fail again and return to the DLQ. The DLQ is not a retry mechanism; it is a quarantine. Fix the code or data issue, deploy the fix, then replay.

4. **Replay (redrive) selectively.** Once the fix is deployed, move the dead-lettered messages back to the original queue for reprocessing. Most managed queue services provide a redrive operation. For Kafka-backed systems, replaying from a DLQ topic is a matter of re-publishing the original payloads.

5. **Verify the replay succeeded.** Watch the consumer logs and metrics as the redriven messages are processed. Confirm they succeed now. Confirm the DLQ drains to zero.

### The tie-back trap: retries without idempotency

There is a dependency between this lesson and Rung 6 (Idempotent Consumers) that must be made explicit. Every retry is a potential duplicate delivery. When a consumer processes a message, fails partway through (after writing to one system but before acknowledging), and then retries, it will process the same message again. If the consumer is not idempotent, the retry produces a duplicate side effect — a double charge, a double-sent email, a record inserted twice.

Retries are safe only when your consumer is idempotent. If you add a retry policy to a non-idempotent consumer, you have not reduced failure; you have multiplied it. The failure mode is now silent: the consumer appears to succeed (it processes the retry successfully) while corruption accumulates in your data store.

Before setting up a retry policy, confirm: is this consumer idempotent? If not, build idempotency first (idempotency keys, dedup tables, conditional writes — covered in Rung 6), then layer retries on top.

### Backpressure end-to-end

Everything discussed so far is about handling individual message failures. Backpressure is about what happens when the consumer is simply too slow — when messages arrive faster than they are processed, and the queue grows without bound.

An **unbounded queue** does not solve the problem; it relocates it. If a queue can grow indefinitely, it absorbs arrival spikes without resistance — but the queue depth grows, latency climbs (messages sit waiting longer and longer), and eventually the broker itself runs out of memory or disk. The problem does not go away; it defers until it becomes catastrophic.

The correct mental model: a **bounded queue** is an honest system. When it fills up, something has to give. That "something" is a policy decision you make intentionally, before the queue fills, rather than having the system make it for you in the worst possible way (OOM crash, broker unavailable) at the worst possible time.

When a bounded queue is full and a new message arrives, you have three coherent responses:

**Load shedding** — reject the new message immediately. Return an error to the producer, drop the message, or route it to an overflow bucket. This is fast and protects the consumer, but it is lossy. Work is discarded. This is appropriate when messages have low individual value and high volume, when freshness matters more than completeness (real-time telemetry, live metrics), or when your SLA explicitly allows best-effort delivery.

**Slow producers** — apply backpressure upstream. The consumer signals to the broker, which signals to the producer: "slow down, I am not ready." In practice this might mean the producer's publish call blocks or returns a throttle error; the producer is expected to back off. This is the correct response for systems where no work should be lost and the producer can tolerate reduced throughput. It requires cooperation from the producer and from every layer of the pipeline. In distributed systems across team or organizational boundaries, this cooperation is often unavailable.

**Buffer** — accept the message into additional in-memory or on-disk buffer space. This smooths over short spikes without dropping or blocking, but the buffer has a limit too, and you are still betting that the consumer catches up before the buffer fills. A buffer is not a solution to a sustained throughput deficit; it is a solution to transient spikes.

These are not exclusive. Real systems combine them: buffer up to a threshold, then slow producers, then shed load at the extreme. The key is that you choose the combination deliberately, document it, and make the tradeoffs visible. "We shed load above N messages in queue" is an explicit, defensible decision. "Our queue is unbounded" is an implicit decision that will eventually be made for you by an outage.

### Consumer controls: prefetch and concurrency limits

Two configuration knobs on the consumer side directly affect backpressure behavior and are worth understanding explicitly.

**Prefetch** (also called "max in-flight" in some systems) controls how many unacknowledged messages the broker will deliver to a consumer at one time before requiring acknowledgments. A high prefetch means the consumer has many messages in its local buffer, can process them quickly in parallel, and achieves high throughput — but if the consumer crashes, all those in-flight messages must be redelivered and may be duplicated. A low prefetch means the consumer requests messages one or a few at a time, reducing in-flight duplication risk but potentially leaving the broker underutilized. Setting prefetch to a value appropriate to your processing latency and durability requirements is a tuning decision, not a set-and-forget default.

**Bounded concurrency** means limiting how many goroutines, threads, or async tasks the consumer runs simultaneously. If each message spawns an unbounded task, a burst of messages spawns a burst of tasks that compete for the same downstream database connections, memory, and CPU — the consumer itself becomes the thundering herd. Limiting concurrency (a semaphore, a worker pool, a bounded channel) ensures the consumer's load on downstream systems is predictable, and that one consumer does not starve sibling consumers sharing the same host.

Together, prefetch and concurrency limits let you make a precise claim: "this consumer will have at most N messages in flight and at most M concurrent processing tasks at any time." That claim is the foundation of capacity planning for your downstream dependencies.

---

## The workflow (copy this)

Follow these steps when wrapping a new consumer in a failure envelope.

**Step 1: Classify failures for this consumer.**
List the error conditions your consumer can encounter. For each one, decide: transient or permanent? A 503 from a downstream API: transient. A JSON parse error on a fixed-schema message: permanent. A foreign-key constraint violation on a well-formed message: depends — is the referenced record expected to exist and was just slow to propagate (transient) or is this message fundamentally invalid (permanent)? Write the classification down. Ambiguous cases default to transient for a short retry window, then DLQ.

**Step 2: Set the retry policy.**
Choose a maximum attempt count (common range: 3–10). Choose a base backoff interval (common: 1–5 seconds). Choose an exponential multiplier (typically 2). Choose a ceiling (so backoff does not grow to hours). Add full jitter. Write it out explicitly: "Retry up to 5 times. Backoff: `random(0, min(60s, 1s * 2^attempt))`. Transient failures only."

**Step 3: Confirm idempotency.**
Before enabling retries, verify the consumer is idempotent (Rung 6). If not, add idempotency first. Retries without idempotency are net-negative.

**Step 4: Configure the DLQ.**
Create the DLQ (a separate queue, topic, or exchange). Configure the retry-exhaustion rule: after N failed attempts, route to DLQ with full metadata (original payload, error, attempt count, timestamps, source location). Test this by synthetically triggering N+1 failures and verifying the message lands in the DLQ with correct metadata.

**Step 5: Set up a DLQ alert.**
Wire a metric or event to your alerting system: "DLQ depth > 0 for more than X minutes → page on-call." The threshold and urgency depend on your SLA. Document the runbook: what does on-call do when the alert fires? Where is the DLQ? How do they inspect it? How do they replay after a fix?

**Step 6: Bound the queue.**
Determine the maximum acceptable queue depth for this consumer (back-calculate from acceptable latency and processing rate). Configure the broker-side bound. Choose a saturation response: load shed, slow producers, or buffer. Document the choice and the rationale.

**Step 7: Set prefetch and concurrency limits.**
Decide on in-flight and parallelism limits. Document them alongside the retry policy as part of the failure envelope.

**Step 8: Document the full failure envelope.**
Produce the artifact (see next section). Put it in the same location as the consumer code — a comment block, a runbook file, or a design doc. It should be findable by the next engineer.

---

## Produce the artifact

The failure envelope for a single consumer. Copy this template and fill every field before shipping the consumer to production.

```
## Failure Envelope: <Consumer Name>

### Consumer purpose
<One sentence: what work does this consumer do?>

### Source queue / topic
<Name of the queue or topic this consumer reads from>

### Idempotency confirmation
[ ] Consumer is idempotent via: <describe mechanism — idempotency key + dedup table / conditional write / natural key upsert>

### Failure classification
| Error condition                  | Classification | Rationale                          |
|----------------------------------|----------------|------------------------------------|
| <e.g. HTTP 503 from Payments API>| Transient      | <Dependency may recover>           |
| <e.g. JSON parse failure>        | Permanent      | <Message shape is fixed>           |
| <e.g. FK violation for user_id>  | Permanent      | <User always exists at publish>    |
| (add rows as needed)             |                |                                    |

### Retry policy
- Max attempts: <N>
- Backoff formula: random(0, min(<ceiling>, <base> * 2^attempt))
- Base interval: <e.g. 2 seconds>
- Ceiling: <e.g. 60 seconds>
- Jitter: full jitter (uniform random in [0, cap])
- Retry scope: transient failures only (permanent failures route to DLQ immediately)

### Dead-letter queue
- DLQ name / topic: <name>
- Trigger: after <N> failed attempts OR on any permanent failure
- Metadata carried to DLQ:
  - Original payload (verbatim)
  - Final error type and message
  - Stack trace or error code
  - Attempt count
  - First-received timestamp
  - Final-failure timestamp
  - Source queue + partition/offset (if applicable)
  - Correlation ID / trace ID

### DLQ alert and runbook
- Alert condition: DLQ depth > 0 for more than <X> minutes
- Alert severity: <P1 / P2 / etc.>
- Runbook location: <link>
- Runbook summary:
  1. Inspect DLQ messages and classify the failure root cause.
  2. Fix the root cause (code deploy, data correction, dependency fix).
  3. Verify fix in staging or via a single test redrive.
  4. Replay (redrive) full DLQ batch.
  5. Monitor consumer until DLQ depth returns to zero.
  6. Close the alert. Post incident summary if P1.

### Backpressure
- Queue depth bound: <max messages> (basis: <latency target> at <throughput> msgs/sec)
- Saturation response: <load shed / slow producers / buffer + explanation of tradeoff>
- Overflow behavior: <what happens to a message that arrives when queue is full>

### Consumer limits
- Prefetch / max in-flight: <N messages>
- Max concurrent processing tasks: <M>
- Downstream dependencies protected by this limit: <list>

### Reviewed by
- Author: <name>
- Date: <date>
- Last updated: <date>
```

---

## Pitfalls

**Pitfall 1: The infinite retry-in-place loop**
The tell: your consumer has retry logic, but the retry happens synchronously inside the message handler — it retries in a tight loop before ever returning to the broker, so the message is never acknowledged and the broker never knows it failed. The consumer log shows thousands of retries per message; the DLQ is always empty; nothing ever makes forward progress. Fix: implement retry at the consumer-broker interaction level, not inside the handler. Acknowledge the message with a nack (or do not acknowledge), let the broker redeliver with a delay, and count broker-level attempts. Alternatively, push a retry message to a separate delayed-retry queue and ack the original. Never busy-loop inside a handler.

**Pitfall 2: No jitter (the thundering herd)**
The tell: a dependency goes down and comes back up, but your metrics show it immediately getting hammered again with a spike equal to the backlog of retrying consumers. Recovery is followed by another failure. Retry logs show all consumers scheduling their nth attempt at almost identical timestamps. Fix: add full jitter to every backoff formula. This is a one-line code change that entirely eliminates synchronized retry waves. There is no valid reason to use pure exponential backoff without jitter in a system with multiple consumers.

**Pitfall 3: Unbounded queue hiding the problem**
The tell: queue depth climbs slowly and nobody notices until the broker runs out of disk at 3 AM. By the time the alert fires, days of backlog have accumulated. Processing latency (time from publish to processing) has grown from milliseconds to hours. Fix: set an explicit depth bound and a depth-based alert well below the catastrophic limit. An alert at 20% of the bound gives you time to react. The alert should fire long before the queue is full. Unbounded queues are not a performance feature; they are a deferred failure.

**Pitfall 4: A DLQ that nobody monitors**
The tell: the DLQ has messages in it. The DLQ depth metric exists. But there is no alert. Nobody checks the DLQ in the course of normal operations. Months later, someone notices tens of thousands of messages have silently accumulated and that a data pipeline has been subtly incomplete for all that time. Fix: the DLQ depth alert is not optional. It is as important as a consumer lag alert. Wire it on day one and include it in your team's runbook.

**Pitfall 5: Replaying a DLQ before fixing the cause**
The tell: the on-call engineer sees a DLQ alert, finds the dead-lettered messages, runs the redrive operation to "clear" the alert, and closes the incident. The same messages fail again within minutes and land back in the DLQ. The alert fires again. Fix: the redrive is the last step, not the first. The sequence is always: understand → fix → verify fix → replay. Replaying without a fix is not remediation; it is recycling failures.

**Pitfall 6: Retries without idempotency**
The tell: your system shows duplicated records, double-sent notifications, or over-charged customers in proportion to your consumer error rate. Each retry that succeeds after a partial failure has committed a duplicate side effect. The consumer appears to be working correctly — it processes messages and acknowledges them — but the data it produces is wrong. Fix: build idempotency before enabling retries. An idempotent consumer makes retries safe. A non-idempotent consumer makes retries dangerous. Audit every consumer that has a retry policy against the idempotency checklist from Rung 6.

---

## Terms used

- **Transient failure** — An error caused by a temporary external condition (network blip, brief dependency outage, momentary resource exhaustion) that may resolve itself. The message is valid; retrying after a delay may succeed.

- **Permanent failure / poison message** — An error caused by the message itself or a deterministic code bug, such that retrying will always produce the same failure. The message will never be successfully processed by the current consumer logic without a code or data fix.

- **Retry** — Reprocessing a failed message after a delay, in the expectation that a transient condition has resolved. Should always be bounded (finite attempt count) and combined with backoff and jitter.

- **Exponential backoff** — A retry delay strategy where each successive attempt waits exponentially longer than the last (e.g., 1s, 2s, 4s, 8s...) up to a configured ceiling. Gives recovering dependencies progressively more time before being retried.

- **Jitter** — Randomness added to the backoff delay so that multiple consumers retrying simultaneously do not all fire at the same instant. Breaks the synchronized retry wave (thundering herd) that can re-kill a recovering dependency.

- **Dead-letter queue (DLQ)** — A separate queue or topic that receives messages after they have exhausted their retry budget or been classified as permanently unprocessable. Intended as a human-inspectable quarantine, not a discard bin. Should be monitored and acted on.

- **Redrive / replay** — The operation of moving dead-lettered messages back to their source queue for reprocessing after the root cause of the failure has been fixed. Also called "replay" in log-based systems. Must not be done before the underlying fix is deployed.

- **Backpressure** — A mechanism by which a slow or saturated consumer signals to its upstream that it cannot accept more work at the current rate. In practice: bounded queues, flow control, or explicit throttle signals.

- **Bounded queue** — A queue with a configured maximum depth. When full, new arrivals trigger a deliberate policy response (shed, block, or overflow). Prevents unbounded memory or disk consumption and makes saturation visible rather than deferred.

- **Load shedding** — A saturation response that rejects or discards new messages when the system is full, rather than buffering them indefinitely. Fast and self-protecting, but lossy. Appropriate when freshness matters more than completeness.

- **Prefetch** — A broker-side setting controlling how many unacknowledged messages the broker will deliver to a consumer before requiring acknowledgments. Higher prefetch improves throughput; lower prefetch reduces in-flight duplicate risk on consumer crash.

- **Concurrency limit** — A consumer-side constraint on how many messages are processed simultaneously (via a worker pool, semaphore, or bounded async task count). Prevents a burst of messages from spawning a burst of downstream requests.

- **Thundering herd** — A failure mode where many processes simultaneously attempt the same operation (e.g., all retry at the exact same moment after a shared dependency recovers), producing a traffic spike that can re-saturate or re-kill the recovering system. Prevented by jitter.

- **Acknowledgment (ack/nack)** — A signal from the consumer to the broker indicating that a message was successfully processed (ack) or should be redelivered (nack). Manual acknowledgment lets the consumer control exactly when a message is considered done.

- **Redelivery** — The broker's action of re-sending a message to a consumer after a nack or after a visibility/lock timeout expires without an ack. The mechanism by which retry logic actually causes a message to be re-processed.

- **In-flight message** — A message that has been delivered to a consumer but not yet acknowledged. It is "in the air" — committed neither to success nor to redelivery.

- **Idempotency** — The property of an operation that produces the same result whether executed once or many times. An idempotent consumer can safely process the same message multiple times (due to retries or redelivery) without producing incorrect or duplicate side effects.

- **Head-of-line blocking** — A situation in an ordered queue or partition where a single unprocessable message at the front prevents all subsequent messages from being processed, because the system cannot skip it without violating ordering.

---

## Going deeper

**Read:**
The key literature here is not academic papers but operational post-mortems. Search for post-mortems involving retry storms, DLQ mismanagement, or queue saturation from any major engineering blog — the patterns described in this lesson appear in nearly all of them. The concepts of backoff and jitter were rigorously laid out in Marc Brooker's "Exponential Backoff And Jitter" (AWS Architecture Blog), which is worth reading alongside the qualitative treatment here.

**Practice:**
Take a consumer you have written or maintained. Walk through the failure-envelope template from this lesson and fill in every field honestly. If any field is blank, that is a gap. Identify the three most likely failure modes for that consumer. For each: is the retry policy appropriate? Does a DLQ exist? Is it monitored? Is the consumer idempotent? The exercise usually surfaces at least one real operational risk.

**Bridge to Rung 9 — Event Schemas, Versioning, and Events vs Commands:**
This lesson assumed that messages arriving in your queue are well-formed and deserializable. But a significant class of permanent failures in real systems comes from schema mismatches: a producer changes a message shape, old consumers deserialize it wrong, and messages pile up in the DLQ not because of a code bug or transient outage but because the contract between producer and consumer was broken invisibly. Rung 9 addresses this directly: how to distinguish events from commands, how to evolve schemas additively without breaking existing consumers, and how a schema registry lets you detect breaking changes before they hit production. Once you have the failure envelope from this lesson, schema governance from Rung 9 is the layer that prevents an entire category of poison messages from ever being created.
