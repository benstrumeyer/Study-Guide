# Delivery Guarantees and the Exactly-Once Myth
> You can't have exactly-once delivery across independent systems — you can only fake the outcome with at-least-once delivery plus a handler that shrugs at duplicates.

**Tier:** 3/10 - Delivery Truths | **Lesson handle:** `delivery-guarantees`

## Intuition

Imagine you text a friend "I'm outside." You don't get a delivery receipt. Do you text again? If you don't, and the first text got lost, your friend never comes out. If you do, and the first text arrived fine, your friend gets two texts — mildly annoying, but not catastrophic.

That's the entire design space of message delivery, compressed into one everyday choice. Send once and hope (you might lose the message). Send until confirmed (you might send twice). There is no third option where you always send exactly once and never lose it — not because engineers haven't tried hard enough, but because of a hard limit on what a network can promise you.

This lesson is about naming that limit precisely, refusing the marketing term "exactly-once" at face value, and describing the actual, honest contract that production systems run on.

## What's actually happening

### The three delivery semantics

When a producer sends a message and a consumer processes it, three things can happen to any given message, from the consumer's point of view:

- **At-most-once** — the message is delivered zero or one times. If anything goes wrong, it's just dropped. Nobody retries.
- **At-least-once** — the message is delivered one or more times. If anything is uncertain, the sender retries, so you might get duplicates, but you never silently lose a message.
- **Exactly-once** — the message is delivered precisely one time, always. No drops, no duplicates.

At-most-once is what you get for free if you do nothing extra: send it, don't wait for confirmation, don't retry. At-least-once is what you get if you add retries on any doubt. Exactly-once is the one everyone wants and the one that, across independent systems, does not exist.

### Why exactly-once delivery is impossible in general

The impossibility isn't a Kafka limitation or a bad-engineering limitation. It comes from a structural fact: a network can lose or delay both requests and their acknowledgments, and a receiver cannot distinguish "this is the first time I've seen this work" from "I already did this work, and my earlier acknowledgment got lost."

Walk through the failure window concretely. A consumer:

1. Receives a message.
2. Processes it (say, charges a credit card, or writes a row).
3. Sends an acknowledgment (an offset commit, an ack, an HTTP 200) back to the sender.

Now ask: what happens if the consumer crashes *between* step 2 and step 3?

From the sender's perspective, no ack arrived, so the safe assumption is "it might not have been processed — resend." From the consumer's perspective, the work *was* done. If the sender resends and the consumer processes again, that's a duplicate. If the sender doesn't resend, hoping to avoid the duplicate, and the work actually was lost (crash happened *before* step 2), you've now silently dropped the message — the at-most-once failure mode, dressed up as caution.

There is no timeout, no retry count, and no protocol tweak that lets the sender ask "did you actually finish, or not?" and get a reliable answer, because the ack itself can be lost too — recursively, forever. This is a special case of a much older, more general result in distributed systems (related to the "Two Generals Problem"): you cannot achieve guaranteed agreement over an unreliable channel with a finite number of messages. Every real system resolves this by picking a side: drop on doubt (at-most-once) or retry on doubt (at-least-once). There is no third side.

> **Common misconception:** "Kafka supports exactly-once, so if I use it I don't need to think about duplicates." Kafka's exactly-once *semantics* (EOS) guarantee exactly-once processing **within Kafka** — for a consume-transform-produce pipeline that reads from Kafka and writes back to Kafka, using transactions and idempotent producers. The moment a side effect crosses the Kafka boundary — an HTTP call, a database write in a different system, an email send — that guarantee stops applying. The boundary you actually care about (did the charge happen exactly once?) is almost never fully inside Kafka.

### What Kafka's "exactly-once" actually buys you

It's worth being precise here because the vocabulary is where the myth hides. Kafka gives you two separate mechanisms that combine into EOS:

- **Idempotent producer** — each producer gets a producer ID and a sequence number per partition. If a produce request is retried (because an ack was lost), the broker recognizes the sequence number it already has and discards the duplicate. This solves duplicate *writes into Kafka* caused by producer-side retries.
- **Transactions** — a set of writes (to one or more partitions) plus a consumer offset commit can be wrapped in a transaction that either all becomes visible to downstream consumers or none does. This is what lets a "read from topic A, write to topic B, commit my offset on A" pipeline behave as one atomic unit, even across a crash and restart.

Put together: a Kafka-to-Kafka streaming job (like Kafka Streams) can genuinely process each input record's effect exactly once, as observed by another Kafka consumer reading with `read_committed` isolation. That is a real, useful guarantee — it is just narrower than the phrase "exactly-once" implies to anyone who hasn't read the fine print. The moment your pipeline's last step is "call the payments API" or "write to Postgres," you are back outside Kafka's transactional boundary, and the crash-between-process-and-ack window from the previous section is back in play.

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    participant D as External DB (outside Kafka)

    P->>B: produce(msg, seq#42)
    Note over P,B: idempotent producer dedups retries here
    B-->>P: ack (lost in transit)
    P->>B: retry produce(msg, seq#42)
    B-->>P: broker recognizes seq#42, no duplicate write
    B->>C: deliver msg
    C->>D: write side effect
    Note over C,D: crash here = Kafka's guarantee<br/>no longer covers this write
    C->>B: commit offset
```
**Kafka's exactly-once machinery covers producer→broker and broker→consumer-offset; it stops at the external system boundary.**

### The honest contract: at-least-once + idempotent handling

Since exactly-once delivery isn't available for anything that leaves Kafka's transactional world, production systems converge on a different, achievable goal: **exactly-once *outcome*, built from at-least-once delivery plus a handler that is safe to run twice.**

The shape of the deal:

- The transport layer (Kafka, SQS, a webhook retrier) is configured for at-least-once: it retries on any doubt, so messages are never silently dropped.
- The consumer is written so that processing the same message twice produces the same result as processing it once — it is *idempotent*.

If both halves hold, the observable outcome — the state of your database, the fact that the customer was charged once — is indistinguishable from true exactly-once, even though the delivery underneath it was at-least-once with duplicates suppressed by the handler. This combination is often called **effectively-once**: not a delivery guarantee, but a property of the system as a whole once you account for what the handler does with duplicates.

This is the pivot point of the whole lesson, and it's why Rung 4 exists immediately after this one: idempotency isn't a nice-to-have hardening step you add later. It is the other half of the only delivery strategy that actually works. At-least-once without an idempotent consumer is just a system that duplicates side effects under load and calls it reliability.

### Choosing at-most-once anyway

At-most-once isn't always wrong. It's the right choice when a dropped message is cheaper than a duplicate and idempotency is hard to build — telemetry pings, best-effort metrics, ephemeral UI notifications where a missed one just means slightly stale data, not a lost fact. The mistake is defaulting to at-most-once by *accident* (no retry logic, because nobody thought about it) rather than choosing it deliberately for a domain that tolerates loss.

## The workflow (copy this)

When you're deciding what delivery guarantee a given message flow needs, walk this checklist in order:

1. **Name the side effect.** What actually happens when this message is processed — a DB write, a charge, an email, a log line? Side effects that are expensive to duplicate (charging money) need a different answer than side effects that are cheap to duplicate (updating a "last seen" timestamp).
2. **Ask: is losing this message worse, or is duplicating it worse?** If losing it is catastrophic and duplicating it is annoying-but-fixable → at-least-once. If duplicating it is catastrophic and losing it is tolerable → you likely need at-least-once *plus* idempotency (not at-most-once — see step 4).
3. **Default to at-least-once at the transport layer.** Nearly every real business fact (an order placed, a payment captured, an inventory decrement) is one where silent loss is worse than a duplicate delivery. Configure producers and consumers to retry on ambiguous failures (timeouts, unclear acks) rather than give up.
4. **Push the "don't duplicate the effect" problem down to the handler, not the transport.** Don't try to solve duplicates by making delivery more clever (there is no cleverness that fixes this at the transport layer, per the impossibility argument above). Make the handler idempotent instead — this is Rung 4's whole job.
5. **Reserve at-most-once for effects where loss is genuinely cheap.** Confirm this with whoever owns the business consequence, not just engineering judgment — "is it OK if we occasionally drop one of these" is a product/business question as much as a technical one.
6. **If you're using Kafka Streams or a Kafka-to-Kafka pipeline, ask whether the entire chain stays inside Kafka.** If yes, EOS transactions are worth turning on — you get a real exactly-once guarantee for free. If any hop leaves Kafka (an API call, a non-Kafka DB), EOS doesn't cover that hop, and you're back to the idempotent-consumer contract for it.

## Produce the artifact

Take one asynchronous flow from a system you know (or are designing) — e.g., "order placed → inventory reserved," "payment captured → receipt emailed," "user signup → welcome sequence triggered." Write a short decision record, in your own words, covering:

1. What is the side effect on the consuming end?
2. Which is worse for this specific effect: losing the message, or duplicating it? Say why in one sentence.
3. What delivery guarantee does the transport give (or will you configure it to give) — at-most-once or at-least-once? Name the mechanism (retry-on-timeout, ack-then-process vs process-then-ack, etc.).
4. If at-least-once: what makes the *handler* safe to run twice? (You don't need the full idempotency design yet — that's Rung 4 — just name whether natural idempotency exists, e.g. "setting quantity to 5" is naturally idempotent, "incrementing quantity by 5" is not.)
5. If this flow ever touches a system outside your message broker (a payment gateway, a third-party email API), explicitly note that no broker-level "exactly-once" setting protects that hop.

Keep it to a few sentences per point. The goal is forcing the at-most-once-vs-at-least-once decision to be a stated, deliberate choice rather than whatever the default library behavior happens to do.

## Pitfalls

- **Treating "exactly-once" in a vendor's marketing as literal end-to-end truth.** Always ask: exactly-once *between which two boundaries*? Kafka-to-Kafka is not the same claim as producer-to-database.
- **Choosing ack-then-process instead of process-then-ack.** If a consumer acknowledges a message *before* finishing the work (common when people want to "clear the queue fast"), a crash after the ack means the message is gone forever with the work half-done — a silent at-most-once failure hiding inside a system that thinks it's at-least-once. The safe order is: do the work, persist its result, *then* acknowledge.
- **Assuming at-least-once means "duplicates are rare, so it's fine."** Duplicates aren't a rare edge case to shrug off — under real failure conditions (broker rebalances, consumer restarts, network blips, retried HTTP calls), they are routine. Design for "this will definitely happen sometimes," not "this could theoretically happen."
- **Building idempotency as an afterthought instead of a day-one requirement for at-least-once flows.** If you ship the happy path first and plan to "add dedup later," every day between now and later is a day duplicates can happen for real, with real consequences (double-charged customers, doubled inventory decrements).
- **Confusing message-level idempotency with transport-level deduplication.** Kafka's idempotent producer dedups retries of the *same producer session writing to the same partition*. It does not dedup two different producers sending logically-the-same business event, or a consumer that reprocesses a message after redeploying with a reset offset. Handler-level idempotency has to cover cases the transport can't see.

## Terms used

- **At-most-once** — a delivery guarantee where a message may be delivered zero or one times; failures result in silent loss, never duplication.
- **At-least-once** — a delivery guarantee where a message may be delivered one or more times; failures result in possible duplication, never silent loss.
- **Exactly-once** — the (generally unachievable across independent systems) guarantee that a message is delivered precisely once, with neither loss nor duplication.
- **Exactly-once semantics (EOS)** — Kafka's specific mechanism (idempotent producer + transactions) that delivers a real exactly-once guarantee for consume-transform-produce pipelines that stay entirely within Kafka.
- **Idempotent producer** — a Kafka producer feature that assigns sequence numbers per partition so the broker can detect and drop duplicate writes caused by producer retries.
- **Effectively-once** — the practical outcome of combining at-least-once delivery with an idempotent consumer: duplicates may be delivered, but processing them has no additional effect, so the observable result matches exactly-once.
- **Idempotent handler/consumer** — a message handler designed so that processing the same message more than once produces the same end state as processing it once (full treatment in Rung 4).
- **Ack (acknowledgment)** — a signal from a consumer (or downstream system) back to a sender confirming a message was received/processed, used to decide whether a retry is needed.
- **Two Generals Problem** — the classical distributed-systems thought experiment showing that two parties cannot reach guaranteed mutual agreement over a channel that can lose messages, using any finite number of messages — the root cause of why exactly-once delivery can't be engineered away.

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 11 ("Stream Processing") — the section on exactly-once semantics lays out precisely which failures EOS does and doesn't cover, and is the canonical source for the "effectively-once" framing used here.
- Confluent's documentation on Kafka's idempotent producer and transactional APIs describes the sequence-number and transaction-coordinator mechanics referenced above in more implementation detail than this lesson covers.
- The Two Generals Problem (a classic distributed-computing result, not tied to any one vendor) is worth reading independently if the impossibility argument in this lesson feels hand-wavy — seeing it proved formally for a simplified case makes the "there is no third option" claim concrete rather than asserted.

## Check yourself

1. Why is "exactly-once delivery" impossible across two independent systems connected by an unreliable network, in your own words?

<details><summary>Answer</summary>A receiver can't distinguish "I'm seeing this for the first time" from "I already processed this and my ack got lost" — and the ack itself can be lost too, recursively. There's no protocol that closes this gap, so every system must choose between risking loss (don't retry on doubt) or risking duplication (retry on doubt). No option delivers a message precisely once, always.</details>

2. What does Kafka's exactly-once semantics (EOS) actually guarantee, and where does that guarantee stop applying?

<details><summary>Answer</summary>EOS guarantees exactly-once processing for a pipeline that reads from Kafka, transforms, and writes back to Kafka, using an idempotent producer plus transactions spanning the writes and the offset commit. It stops applying the moment a side effect leaves Kafka — an external API call, a write to a non-Kafka database — because that hop is outside the transactional boundary EOS controls.</details>

3. What is "effectively-once," and what two ingredients does it require?

<details><summary>Answer</summary>Effectively-once is an outcome, not a delivery guarantee: the observable result looks like exactly-once even though delivery underneath was at-least-once. It requires (1) at-least-once delivery at the transport layer, so nothing is silently lost, and (2) an idempotent consumer/handler, so that duplicate deliveries don't change the end result.</details>

4. Why is "ack-then-process" dangerous in an at-least-once system?

<details><summary>Answer</summary>If the consumer acknowledges before finishing the work, a crash after the ack but before (or during) the work means the sender believes the message was handled and won't retry — but the work never completed. This silently reintroduces loss inside a system that was supposed to guarantee at-least-once. The safe order is do the work, persist the result, then ack.</details>

5. A telemetry pipeline sends "user clicked button" pings and occasionally drops one under load with no retry. A payments pipeline sends "capture this charge" messages and retries aggressively on any timeout. Which delivery semantic is each using, and is that a defensible choice?

<details><summary>Answer</summary>Telemetry is at-most-once (no retry, silent drop) — defensible because losing an occasional click ping is cheap and duplicating it (double-counting an interaction) is arguably worse for analytics. Payments is at-least-once (retry on doubt) — defensible because silently losing a charge is unacceptable, but this now obligates the payment handler to be idempotent, or customers will be double-charged on retries.</details>

## TL;DR

Exactly-once delivery across independent systems is impossible — the failure window between "consumer does the work" and "sender learns it worked" can never be fully closed, so every system must choose between silently dropping messages (at-most-once) or occasionally duplicating them (at-least-once). Kafka's "exactly-once semantics" is real but narrow: it holds only for consume-transform-produce pipelines that never leave Kafka. The production-grade answer everywhere else is at-least-once delivery paired with an idempotent handler, which together produce an effectively-once outcome — the thing people actually mean when they say "exactly-once" and don't realize it.
