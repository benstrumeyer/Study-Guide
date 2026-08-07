# Poison Pills, Retries, and DLQs
> A message that can never succeed will happily retry forever — unless you give it, and everything queued behind it, somewhere else to go.

**Tier:** 7/10 - Failure Lanes | **Lesson handle:** `poison-pills-and-dlqs`

## Intuition

Picture a single-file checkout line. Most customers scan their items, pay, and move on. One customer's card is broken — not "insert it again" broken, but genuinely, permanently broken. If the cashier's rule is "nobody advances until this transaction succeeds," the entire line stops. It doesn't matter that the next fifty people have valid cards. They're stuck behind one customer who is never going to check out.

That's a poison pill: a message your consumer will never successfully process, no matter how many times you retry it. The failure isn't transient — it's not "the database was briefly down," it's "this message is malformed," or "it references an entity that doesn't exist," or "it triggers a bug that throws on every attempt." Retrying it is not hope, it's a loop.

The fix in the checkout analogy is obvious: pull that customer out of line, wave the rest through, and deal with the broken card separately. In event-driven systems that "pull aside" lane is the dead letter queue (DLQ). This lesson is about telling transient failures from permanent ones, retrying the former with patience, and giving the latter a well-lit exit that doesn't block anyone else.

## What's actually happening

You already know (rung 3) that at-least-once delivery means your consumer will sometimes get redelivered a message it already succeeded on, and idempotency (rung 4) is how you make that safe. This lesson is the mirror case: what happens when your consumer *fails* to process a message, possibly forever.

**Two kinds of failure, and they need opposite responses.**

- **Transient failure**: the downstream database timed out, a network blip happened, a rate limit briefly kicked in. Try again in a moment and it'll probably work. The message isn't the problem — the environment was, momentarily.
- **Permanent failure**: the message's payload doesn't deserialize, it references a foreign key that will never exist, or processing it hits a genuine bug that will throw the same way every time. Retrying doesn't change the outcome. This is the poison pill.

The trouble is your consumer usually can't *tell* which kind of failure it's looking at from a single attempt. A timeout could be transient (retry works) or it could be the first sign of a message that will never process (say, it triggers an infinite loop or an out-of-memory condition downstream). So the practical answer isn't "detect poison pills up front" — it's "retry a bounded number of times with growing patience, and if you're still failing after that, stop guessing and quarantine it."

**Head-of-line blocking is the reason this matters at all.**

Recall from rung 2 that a Kafka partition is an ordered log, and a consumer reads it sequentially, committing its offset as it goes. If message #5000 in a partition is a poison pill and your consumer's policy is "retry in place until it succeeds," the consumer never advances its offset past 4999. Messages 5001 through 6000 — which might be perfectly healthy, unrelated to whatever's wrong with 5000 — sit there un-consumed. If that partition carries orders for thousands of different customers, one bad order for customer A now delays every other customer sharing that partition. The queue metaphor breaks down here in an instructive way: skipping one message in a queue is trivial (pop it and move on), but skipping one message in a log while preserving your ability to *retry* it later, in order, without losing track of it, is the actual design problem this lesson solves.

**Retry taxonomy: in-place vs. retry topics.**

The naive retry — catch the exception, sleep, try the same message again, right there in the main consumer loop — has two costs. First, it blocks the partition for the sleep duration (more head-of-line blocking, now self-inflicted). Second, exponential backoff wants retry delays that grow into seconds, minutes, sometimes hours — you cannot hold a partition hostage for an hour hoping a downstream service recovers.

The common pattern is to move retries out of the main topic entirely: on failure, publish the message to a separate **retry topic** (sometimes staged — retry-topic-30s, retry-topic-5m, retry-topic-1h) and commit the offset on the main topic anyway. A retry consumer reads that topic, waits out the delay, and either re-attempts processing or republishes to the next, longer-delay retry topic. This unblocks the main partition immediately — the main consumer's job becomes "process, or hand off to retry," never "process, or sit and wait." The tradeoff: you've now spent your ordering guarantee. The retried message will land back into normal processing *later* and *out of its original sequence* relative to whatever came after it on the main topic. That's a deliberate trade — covered further in rung 6's ordering discussion, revisited here because retries are one of the concrete ways ordering gets broken in practice.

**The dead letter queue is the terminal exit.**

After N retry attempts (a number you choose — 3, 5, 10; there's no universal right answer, only a tradeoff between giving transient failures more time to resolve and letting genuinely bad messages sit unresolved longer) a message that still fails gets dead-lettered: published to a DLQ topic and removed from the retry cycle. This is not a delete. It's a parking lot, not a trash can.

A dead-lettered message is useless for debugging unless it carries enough metadata to reconstruct what happened:

- **Source** — original topic, partition, and offset, so you can find it in context.
- **The error** — exception type, message, and ideally a stack trace from the failing attempt.
- **Attempt count / history** — how many times it was retried and over what span, so you can tell "failed once, immediately dead-lettered by a bug in classification" from "genuinely tried for an hour and never recovered."
- **Timestamps** — when it first failed, when it was finally dead-lettered.
- **The original payload**, untouched, so it can be replayed once the underlying issue (a bug, a missing dependency, bad data) is fixed.

Without that metadata, a DLQ is just a graveyard — messages go in, a human has to reverse-engineer why, and replay becomes guesswork. With it, a DLQ is a queue of well-diagnosed tickets: read the error, fix the cause, replay the payload.

**DLQs need eyes on them, or they're a silent data-loss mechanism.**

A message you dead-letter is data you have stopped processing. If nobody alerts on DLQ depth, "poison pills get quarantined" quietly becomes "the system silently drops a growing pile of orders/payments/events and nobody notices until a customer complains." The DLQ pattern only delivers on its promise — no message lost, no partition blocked — if depth and age are monitored (alert on non-zero depth, alert harder on depth that's growing, alert on messages that have sat for longer than your SLA allows) and there's an actual replay procedure someone owns.

## The workflow (copy this)

```mermaid
flowchart TD
    A[Message arrives] --> B[Attempt processing]
    B -->|Success| C[Commit offset, done]
    B -->|Failure| D{Attempt count < max?}
    D -->|Yes| E[Publish to retry topic w/ backoff delay]
    E --> F[Commit offset on main topic]
    F --> G[Retry consumer waits out delay]
    G --> B
    D -->|No, exhausted retries| H[Publish to DLQ with error + source + attempt history]
    H --> I[Commit offset]
    I --> J[Alert on DLQ depth]
    J --> K[Human diagnoses, fixes root cause]
    K --> L[Replay payload from DLQ into main topic]
    L --> B
```
**One message's failure path from first attempt to human-diagnosed replay — the main partition never blocks while this plays out.**

1. **Classify the failure, don't just catch the exception.** At minimum separate "infrastructure-looking" errors (timeout, connection refused, 5xx from a dependency) from "this-message-looks-wrong" errors (deserialization failure, validation failure, missing required reference). Treat the former as retry candidates and consider dead-lettering the latter faster — no amount of retrying fixes a malformed payload.
2. **Retry with backoff, off the main partition.** Publish to a retry topic (or staged retry topics) rather than blocking in place. Commit the main offset regardless — the message's fate is now tracked by the retry topic, not by holding up the partition.
3. **Bound the retries.** Pick a max attempt count and a backoff schedule up front. This is a judgment call, not a formula — balance "give transient failures a real chance to clear" against "don't let a bad message loiter for a day before anyone notices."
4. **Dead-letter with full context.** On exhausting retries, publish to the DLQ with source topic/partition/offset, the error, attempt history, and the untouched original payload. Never dead-letter with just "it failed" — that tells the human nothing.
5. **Alert on DLQ depth and age**, not just on the fact that a DLQ exists. A DLQ with monitoring is a safety net; a DLQ without monitoring is a slow leak.
6. **Build (or buy) a replay path.** Fixing the root cause without a way to feed the DLQ'd payload back into normal processing means you diagnosed the problem but didn't actually recover the data.

## Produce the artifact

Design the failure-handling policy for one consumer in a system you know (real or hypothetical — an order-processing consumer, a payment-webhook handler, whatever you have context for). Write down, concretely:

1. **Failure classification** — list 3-4 concrete error types this consumer can hit, and mark each as transient (retry) or permanent (dead-letter fast). Be specific: not "database error" but "connection timeout to orders-db" vs. "foreign key violation: customer_id not found."
2. **Retry policy** — max attempts and the backoff schedule (e.g., 5 attempts at 30s, 5m, 30m, 2h, 12h). Justify the ceiling: what's the longest you're willing to let a truly transient failure keep retrying before you'd rather a human looked at it?
3. **DLQ message schema** — the exact fields you'll attach (source topic/partition/offset, error type + message, attempt count, first-failed and dead-lettered timestamps, original payload). Write it as a small JSON shape.
4. **Alerting rule** — the specific threshold ("page if DLQ depth > 0 for longer than 15 minutes" or "alert if any message has aged past 24h in the DLQ" — pick one that fits your consumer's criticality) and who/what gets paged.
5. **Replay procedure** — one paragraph on how a dead-lettered message gets back into the main flow once the cause is fixed (manual re-publish? an admin tool? automatic replay after a schema fix?).

This is a short design doc, not code — the point is to force the classification and the numbers, which is where hand-waved DLQ designs usually fall apart.

## Pitfalls

- **Retrying in place inside the main consumer loop.** Sleeping and re-attempting the same message on the partition you're consuming blocks every message behind it — you've recreated head-of-line blocking on purpose, in the name of "handling" it.
- **No cap on retries.** "Retry until it works" is indistinguishable from "block this partition forever" when the message is genuinely a poison pill.
- **Dead-lettering without enough metadata to act on it.** A DLQ entry that's just the raw payload and no error forces someone to re-run processing manually just to find out why it failed — you've thrown away the one piece of information you had at the moment of failure.
- **Treating the DLQ as a trash can.** If nothing monitors depth, dead-lettering silently becomes data loss — the system looks healthy (no blocked partitions, no throughput drop) while dropping messages in the background.
- **No replay path.** Diagnosing and fixing the bug that caused dead-lettering is half the job. If there's no mechanism to feed the parked payload back through, the fix doesn't recover the data that already failed.
- **Treating every exception as permanent (or every exception as transient).** Over-retrying validation failures wastes cycles and delays visibility into real data problems; dead-lettering on the first timeout throws away messages that would have succeeded on attempt two.
- **Forgetting retries break ordering.** A message pulled out to a retry topic and reprocessed later lands out of sequence relative to messages that were behind it on the main partition. If your consumer or domain depends on strict per-key ordering, a retried message can arrive after events that logically followed it — plan for that (versioning, idempotent/commutative handlers) rather than being surprised by it.

> **Common misconception:** "A DLQ means no message is ever lost." A DLQ means no message is silently dropped *by the transport* — but it absolutely can be lost in practice if nobody watches it, nobody diagnoses it, and it ages out past a retention window nobody was tracking. The DLQ is necessary but not sufficient; the alerting and replay procedure are what actually make the "no message lost" promise true.

## Terms used

- **Poison pill** — a message that fails deterministically on every processing attempt; retrying it changes nothing.
- **Transient failure** — a failure caused by momentary environment conditions (timeout, brief outage, rate limit) that a later retry will likely clear.
- **Permanent failure** — a failure caused by something about the message itself (malformed payload, invalid reference, a bug triggered every time) that retrying cannot fix.
- **Head-of-line blocking** — when one stuck message at the front of an ordered queue/partition prevents everything behind it from being processed.
- **Retry topic** — a separate topic (sometimes several, staged by delay) that holds failed messages awaiting a backoff-delayed re-attempt, used to avoid blocking the main partition.
- **Backoff** — increasing the delay between successive retry attempts (e.g., 30s, 5m, 1h) to give transient conditions time to clear without hammering a struggling dependency.
- **Dead letter queue (DLQ)** — a terminal topic/queue for messages that exhausted their retry budget, holding enough metadata (source, error, attempt history, original payload) to diagnose and replay them.
- **Replay** — re-submitting a dead-lettered message's original payload back into normal processing after the root cause has been fixed.

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 11, discusses fault handling in stream processing and the tension between at-least-once delivery and ordered, exactly-once-feeling outcomes — the backdrop this lesson's retry/DLQ mechanics sit on top of.
- Richardson, *Microservices Patterns*, covers message broker failure handling and retry patterns in the context of service-to-service messaging.
- Kafka's own ecosystem documentation on Kafka Streams / Connect error handling (dead letter queue configuration, retry topics) is worth reading directly if you're implementing this on Kafka specifically — the mechanics here are broker-agnostic, but the configuration surface (e.g., `errors.deadletterqueue.topic.name` in Kafka Connect) is concrete and worth seeing once.
- The "retry topic" staged-backoff pattern (sometimes called delayed retry queues) shows up under different names across message-queue ecosystems (SQS redrive policies, RabbitMQ delayed exchange plugins) — the concept transfers even though the mechanism is broker-specific.

## Check yourself

1. Why does retrying a poison pill in place — inside the main consumer loop, on the same partition — cause problems beyond just wasting time on that one message?

<details><summary>Answer</summary>
It blocks the consumer's offset from advancing past the stuck message, so every other message behind it on that partition (which may be for entirely unrelated entities) is delayed indefinitely. This is head-of-line blocking, and it turns one bad message into an outage for everyone sharing that partition.
</details>

2. Why publish failed messages to a separate retry topic instead of sleeping and retrying within the main consumer?

<details><summary>Answer</summary>
Sleeping in the main loop holds up the partition for the sleep duration, which grows painfully long with exponential backoff. Publishing to a retry topic lets the consumer commit its main-topic offset immediately and move on, while a separate retry consumer handles the delayed re-attempt — unblocking the main partition at the cost of processing the retried message out of its original order.
</details>

3. What's the minimum metadata a dead-lettered message needs to carry, and why does each piece matter?

<details><summary>Answer</summary>
Source (topic/partition/offset) to locate it in context; the error (type, message, ideally trace) to know what went wrong; attempt count/history to distinguish "failed fast on a bug" from "genuinely retried and never recovered"; timestamps to gauge staleness; and the untouched original payload so it can be replayed once fixed. Missing any of these forces a human to reconstruct context that was available at failure time but is gone afterward.
</details>

4. Why is "we have a DLQ" not sufficient to claim "we never lose messages"?

<details><summary>Answer</summary>
A DLQ only prevents silent loss if something monitors its depth and age and there's an actual replay procedure. An unmonitored DLQ that grows unbounded, or that ages past a retention window, means messages are still effectively lost — just later and more quietly than if they'd been dropped outright.
</details>

5. A retried message gets reprocessed successfully, but ten minutes after events that were originally queued behind it on the same partition. What does this break, and what's the general mitigation?

<details><summary>Answer</summary>
It breaks the ordering guarantee for that partition/key — the retried message's effects can now land after events that logically came later. The general mitigation is designing consumers that don't assume strict delivery order holds under retries: version/sequence numbers, idempotent and ideally commutative handlers, and last-write-wins semantics where applicable (the same tools rung 6 introduces for cross-partition disorder apply here too).
</details>

## TL;DR

Not every failure deserves the same response: transient failures deserve patient retries, permanent failures (poison pills) deserve quarantine. Retrying in place on the main partition creates head-of-line blocking — move retries to a separate, backoff-delayed retry topic so the main partition never stalls. After a bounded number of attempts, dead-letter the message with full diagnostic metadata (source, error, attempt history, original payload) rather than just discarding it. A DLQ only keeps its promise of "no message lost" if its depth and age are actively monitored and there's a real path to replay fixed messages back into the flow — an unwatched DLQ is silent data loss wearing a safety net's clothing.
