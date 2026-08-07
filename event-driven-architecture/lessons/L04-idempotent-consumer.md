# Idempotency Keys and the Idempotent Consumer
> Being told the same fact twice should change nothing — build handlers that bounce off duplicates instead of trusting the transport to prevent them.

**Tier:** 4/10 - The Idempotent Consumer | **Lesson handle:** `idempotent-consumer`

## Intuition

Rung 3 left you with an uncomfortable but honest deal: your broker gives you at-least-once delivery, which means duplicates are not a bug you can engineer away — they're a certainty you have to plan for. A consumer crashes after writing to its database but before committing its offset. A network blip causes a producer to retry a publish that actually succeeded. A rebalance replays a handful of messages that were "in flight" when a consumer left the group. None of these are exotic failures. They happen constantly, in ordinary operation, on any system that runs long enough.

So the question rung 4 answers is: given that duplicates *will* arrive, how do you make sure they're harmless?

The answer is not "try harder to avoid duplicates." The answer is to make your handler **idempotent** — a fancy word for a simple property: applying the same operation twice produces the same result as applying it once. `account.balance = 500` is idempotent. `account.balance += 500` is not. If your handler is built entirely out of operations like the first kind, duplicates are a non-event. If it's built out of operations like the second kind, duplicates are silent data corruption, and they will eventually happen to you in production, at the worst possible time, for the smallest possible reason.

This is a property you design into the *handler*. It has nothing to do with the broker, the topic, or the delivery guarantee. That's the whole lesson in one sentence.

## What's actually happening

**Idempotency lives in the consumer, not the transport.** Kafka (or any broker) cannot promise you exactly-once *delivery* across independent systems — you covered why in rung 3. What it can promise is at-least-once delivery. Idempotency is how you convert "the message might arrive more than once" into "it doesn't matter that the message arrived more than once." The broker's job stops at delivery. Correctness under duplication is entirely your handler's responsibility.

**Two flavors of idempotency exist, and knowing which one you have changes your design:**

1. **Natural idempotency** — the operation is idempotent by its own mathematical shape, no extra bookkeeping required. Setting a field to an absolute value (`status = "shipped"`), upserting a row by primary key, deleting something that may already be gone, setting a flag that's already set. Replaying the same event ten times leaves the same end state as replaying it once. This is the cheapest and most robust form of idempotency, because there's no dedup state to maintain, expire, or get out of sync — the safety is structural.

2. **Manufactured idempotency (deduplication)** — the operation is *not* naturally idempotent (an increment, an append, "charge this card," "send this email," "decrement inventory by 1") so you bolt on a mechanism that remembers "I already did this one" and skips repeats. This is where **idempotency keys** come in.

**An idempotency key is a unique identifier for "this exact unit of work," not for "this message."** The distinction matters. A naive implementation might dedup on the Kafka offset — but offsets are broker plumbing; they don't survive a topic being recreated, a producer republishing the same logical event from a different partition, or an upstream system resending the same business event through an entirely different channel (a retried HTTP call, a manual replay). The key needs to identify the *fact*, not the *delivery*. Good idempotency keys are usually minted upstream, close to where the real-world event originates: an order ID, a payment intent ID, a `(aggregate_id, event_type, sequence_number)` tuple, or a UUID the client generates once and carries through every retry of the same logical request. Whoever mints the key needs to mint it exactly once per real occurrence — if the *producer* regenerates a fresh key on every retry, you've just moved the duplication problem upstream and the consumer's dedup table is now useless.

**Scope is a design decision, not an implementation detail.** Ask: is this key unique per event type? Per consumer? Per tenant? An idempotency key that's merely unique doesn't help if it collides with a key from a different table, or if two different handlers are quietly sharing one dedup table and stepping on each other's keys. The natural approach is to scope the key by the specific operation it protects — often literally a composite of `(consumer_name, idempotency_key)` in the dedup table so unrelated handlers don't collide.

**The processed-messages table is the standard manufactured-idempotency mechanism.** The pattern:

- Maintain a table (`processed_messages` or similar) with the idempotency key as a unique/primary key, maybe plus a timestamp.
- On each message: in one local database transaction, (a) check whether the key is already present, and if so, skip — this is a duplicate, do nothing (or return the previously-computed result); (b) if not present, do the real business write *and* insert the key into the processed-messages table, **in that same transaction**.
- Commit. Only then acknowledge the message (advance the consumer offset).

**Why the dedup check and the business write must be in the same local transaction is the crux of this rung.** If you check-then-write as two separate transactions, you've reintroduced a race: the consumer could write the business row, crash before recording the key, redeliver, and duplicate the write anyway — you've built dedup theater that doesn't actually dedup under the exact failure mode it exists to prevent. Same local transaction means the database's own atomicity guarantees you: either both the fact-of-processing and the effect land, or neither does. This is the same shape of problem as the transactional outbox you'll meet in rung 5 — different direction (consuming vs producing) but identical logic: atomicity has to be enforced by one database transaction, not by hoping two separate operations happen to succeed in order.

**TTLs on dedup state are a pragmatic, bounded tradeoff, not a correctness guarantee.** A processed-messages table that keeps every key forever grows without bound. Most systems expire keys after some window — a day, a week, however long redelivery is plausible for that message type. This is a real risk you're accepting: if a duplicate arrives *after* the TTL has expired its key, it will be treated as new and reprocessed. You're trading unbounded storage growth for a probabilistic (not absolute) dedup guarantee. Set the TTL by asking "what's the longest realistic gap between an original delivery and its latest possible redelivery?" — a rebalance replay might be seconds; a manual replay from an operator six months later is a different animal, and no TTL will save you from that one anyway.

**Idempotency at the edges is where this gets sharp, because you don't control the other side.** When your handler calls out to a third-party payment API or an email provider, the idempotency contract for that external write is exactly this pattern, just now spanning a network boundary you don't own:
- Good payment APIs (Stripe is the textbook example) accept a client-supplied idempotency key on the request and guarantee that retrying the same key returns the original result instead of double-charging. You still have to *generate and persist* that key correctly on your side — the same "mint once per real occurrence" rule applies.
- Email is often the honest exception: many providers have no idempotency key concept at all. If your handler crashes after sending the email but before committing "I sent this," redelivery genuinely resends the email. This is sometimes an accepted business risk (an extra "your order shipped" email is annoying, not corrupting) rather than a problem worth solving with more infrastructure. Knowing when *not* to build full idempotency machinery is part of the judgment this rung is teaching.

## The workflow (copy this)

When you're handed a consumer to build or review, work through this in order:

1. **Identify the effect.** What does this handler actually change — a database row, an external API call, a side effect like sending an email? List every write.
2. **Classify each write as naturally idempotent or not.** Is it a `SET`/upsert/absolute-value write (safe by construction), or an increment/append/"do a thing" write (needs manufactured idempotency)?
3. **For non-natural writes, define the idempotency key.** What real-world fact does this key identify? Who mints it, and do they mint it exactly once per real occurrence (not once per delivery attempt)?
4. **Put the dedup check and the business write in one local transaction.** If the write is a database write, this is one `BEGIN...COMMIT` covering both the `processed_messages` insert and the business table write. If the write is an external API call, use that API's own idempotency-key mechanism if it has one; if it doesn't, decide explicitly whether the residual duplicate risk is acceptable.
5. **Decide a TTL for dedup state**, based on the longest plausible redelivery gap for that message type, and document the accepted risk of a duplicate arriving after expiry.
6. **Only ack/commit the offset after the transaction commits.** Acking before committing reopens the exact race you just closed.

## Produce the artifact

Take one non-naturally-idempotent handler from a system you know (or design a plausible one — e.g., "consume `OrderPlaced`, decrement inventory by the order quantity, and email a confirmation"). Write out:

- The idempotency key: what it is, what it identifies, and who mints it.
- The scope of the dedup table (what composite key actually goes in the unique constraint).
- The transaction boundary in pseudocode — show the dedup check, the business write, and the commit as one atomic unit.
- One sentence on the TTL you'd choose and why.
- One sentence naming which part of this handler is naturally idempotent (if any) and which part needed manufacturing.

If any step in the handler talks to an external system with no idempotency key support, name that step explicitly as an accepted risk rather than silently ignoring it.

## Pitfalls

- **Deduping on the broker's offset instead of a business-meaningful key.** Offsets identify a *delivery*, not a *fact*. They don't survive topic recreation, republishing through another channel, or a consumer reading from a different partition layout.
- **Checking for duplicates and writing the business row in two separate transactions.** This is the single most common way teams build a processed-messages table that doesn't actually protect against the crash-in-the-middle case it exists for.
- **Letting the producer mint a fresh idempotency key on every retry.** If retries don't reuse the original key, the consumer's dedup table can't recognize them as the same fact, and you've quietly turned a retry into a duplicate.
- **Acking the offset before the transaction commits.** This reorders the two events that must never be reordered: durable local commit, then acknowledgment.
- **Assuming natural idempotency where there isn't any.** `balance += amount` looks harmless until the same message is processed twice. Always ask "if this ran twice with the same input, would the end state be identical?" — if you have to think about it, it's not naturally idempotent.
- **Building manufactured idempotency for a case that didn't need it, or skipping it for a case that did.** Not every write needs a processed-messages table — a naturally idempotent upsert doesn't. But skipping it for a genuine increment/send-once operation because "duplicates are rare" is how rare becomes routine at scale.
- **No TTL policy at all, so the dedup table grows forever** — or a TTL set with no thought to the actual redelivery window, so it silently stops protecting you.

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    participant DB as Database (1 local txn)

    P->>B: publish OrderPlaced (key=order-123)
    B->>C: deliver (attempt 1)
    C->>DB: BEGIN
    C->>DB: check processed_messages for key=order-123
    DB-->>C: not found
    C->>DB: insert processed_messages(order-123)
    C->>DB: apply business write
    C->>DB: COMMIT
    C->>B: ack offset
    Note over B,C: crash or rebalance before ack
    B->>C: redeliver (attempt 2, same key)
    C->>DB: BEGIN
    C->>DB: check processed_messages for key=order-123
    DB-->>C: found — skip business write
    C->>DB: COMMIT (no-op)
    C->>B: ack offset
```
**One local transaction covers both the dedup check and the business write, so a redelivered duplicate finds its key already recorded and does nothing.**

> **Common misconception:** "Kafka's idempotent producer / exactly-once semantics means I don't need to worry about duplicates in my consumer." Kafka's producer idempotency and transactional guarantees protect Kafka-to-Kafka writes within Kafka's own boundary — they stop a *producer* from double-writing to a topic on retry. They say nothing about your consumer's side effects on your database, an email provider, or a payment API, all of which sit outside that boundary. The idempotent consumer pattern in this lesson is what protects those.

## Terms used

- **Idempotent operation** — an operation whose repeated application produces the same result as applying it once.
- **Natural idempotency** — idempotency that follows from the operation's own shape (e.g., `SET x = v`, upsert by key), with no extra bookkeeping.
- **Manufactured idempotency / deduplication** — idempotency achieved by explicitly tracking which units of work have already been processed and skipping repeats.
- **Idempotency key** — a unique identifier for one real-world unit of work, used to detect and skip duplicate processing of that same work.
- **Processed-messages table** — a durable record of idempotency keys already handled, checked and updated in the same local transaction as the business write it protects.
- **TTL (time-to-live) on dedup state** — an expiry policy on stored idempotency keys, trading unbounded storage for a bounded (not absolute) dedup guarantee.

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 11 — the exactly-once discussion sets up why idempotent processing is the practical answer to duplicate delivery.
- Richardson, *Microservices Patterns* — covers the idempotent consumer pattern directly, including the processed-messages table shape used above.
- Stripe's API idempotency-key documentation is a widely-cited real-world example of manufactured idempotency exposed as a public contract at a system boundary — worth reading once as a concrete instance of everything in this lesson.

## Check yourself

1. Why can't the broker solve duplicate delivery for you, no matter how good its guarantees are?
<details><summary>Answer</summary>The broker's guarantee stops at delivery — it can promise a message arrives at least once, but it has no visibility into your handler's side effects (a database write, an external API call). Only the handler knows what "already done" means for its own effect, so only the handler can make repeats harmless.</details>

2. What's the difference between deduping on a Kafka offset and deduping on a business-meaningful idempotency key, and why does it matter?
<details><summary>Answer</summary>An offset identifies a specific delivery attempt within the broker's bookkeeping; it doesn't survive topic recreation, a message being republished through a different channel, or the same logical event arriving via another path. A business-meaningful key (order ID, payment intent ID, client-generated UUID) identifies the real-world fact itself, so it correctly recognizes the "same work" regardless of how it was delivered.</details>

3. Why must the dedup check and the business write happen in the same local transaction?
<details><summary>Answer</summary>If they're separate transactions, a crash between them (write succeeds, key-recording doesn't) means a redelivery will duplicate the write anyway — the exact failure the pattern is meant to prevent. One local transaction makes both changes atomic: either both land or neither does.</details>

4. Give an example of an operation that's naturally idempotent and one that needs manufactured idempotency, and explain the difference.
<details><summary>Answer</summary>Naturally idempotent: `status = "shipped"` (an absolute-value set; replay leaves the same state). Needs manufacturing: `inventory -= 1` (an increment; replay compounds the effect unless a dedup key blocks the repeat). The difference is whether the operation's own mathematical shape absorbs repetition, or whether extra bookkeeping is required to detect and skip repeats.</details>

5. What real risk does a TTL on dedup state introduce, and how should you size it?
<details><summary>Answer</summary>A key can expire before a legitimate late redelivery arrives, causing that redelivery to be treated as new and reprocessed — a duplicate slips through. Size the TTL to the longest realistic gap between an original delivery and its plausible redelivery for that message type (seconds for a rebalance replay, much longer for manual operator replays), and accept explicitly that anything beyond the TTL is unprotected.</details>

## TL;DR

Duplicates are guaranteed by at-least-once delivery, so correctness under duplication has to be built into the consumer, not hoped for from the broker. Some operations are naturally idempotent (absolute sets, upserts) and need nothing extra. Others need a business-meaningful idempotency key, minted once per real occurrence, checked against a processed-messages table in the *same local transaction* as the business write — that atomicity is the whole trick. TTL the dedup state deliberately, and treat idempotency at external boundaries (payment APIs, email) as a first-class design question, not an afterthought.
