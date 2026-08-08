# Delivery Semantics and the Exactly-Once Myth

> **Red flag on the marketing page**: when a vendor says "exactly-once delivery," the right response is a sharp question, not a sigh of relief.

**Tier:** Intermediate  ·  **Lesson handle:** A half-page write-up that defines the three delivery semantics, walks through the lost-acknowledgment impossibility argument, and restates any "exactly-once" claim you encounter as the narrowly scoped guarantee it actually is.

---

## Intuition

Imagine you owe a friend money. You mail them a check. A week later you haven't heard anything. Did the check arrive? Did it arrive and they just haven't called? Did it get lost in the mail? You have no way to know.

You're standing at a fork with two bad roads. Road one: resend the check. If the first one did arrive, your friend now has two checks and you've paid twice. Road two: do nothing. If the first one was lost, your friend never gets paid and you've broken your word.

There is no third road that guarantees exactly one payment without your friend's cooperation. The only way to land at exactly-one-paid is to agree on a protocol: your friend will text you a confirmation the moment the check is deposited, and if you don't receive that text within a week, you'll call before resending. But notice what that protocol requires — it requires your friend to also do something, it requires a shared definition of "deposited," and it requires the phone network to be reliable enough to deliver at least one confirmation. You've moved the problem around, not eliminated it.

This is, at its core, the situation every distributed messaging system faces. A producer sends a message. The broker stores it. The consumer reads it and does some work. Somewhere in that chain, an acknowledgment has to travel back upstream. Any time that acknowledgment is lost — network blip, crash, timeout — the sender is left in exactly the same position you were with the check. It must guess. And guessing wrong means either a duplicate or a loss.

That's the whole lesson. Everything else is vocabulary and consequences.

---

## What's actually happening

### The three semantics, precisely defined

Before arguing about which guarantee is achievable, you need a shared vocabulary. The industry uses three terms, and they are precise enough to be worth memorizing exactly.

**At-most-once** means a message is delivered zero or one times. It will never be delivered twice, but it may be dropped entirely. A system achieves at-most-once by simply never retrying. If the send succeeds, great. If it fails or times out, the message is discarded and no attempt is made to resend. The guarantee sounds weak — and it is — but it is a real guarantee: the receiver will never see the same message more than once.

**At-least-once** means a message is delivered one or more times. The system guarantees it will eventually be delivered, but it may deliver it multiple times as a side effect of the retry logic used to enforce that guarantee. This is the dominant model in production systems. The producer keeps trying until it gets an acknowledgment. The broker keeps redelivering until the consumer explicitly acknowledges. The price of "it will definitely arrive" is "it might arrive more than once."

**Exactly-once** means a message is delivered precisely one time — not zero times, not two times. This sounds like the obvious target. It is also, in the strict sense, impossible to guarantee across independently operating systems connected by a network.

### Why at-least-once is the practical default

When you're choosing a delivery semantic for a real system, you're really asking: which failure mode can my downstream code handle more easily — a missing message or a duplicate message?

Missing messages are usually catastrophic. An order that never reaches the fulfillment service means a customer paid for something they'll never receive. A payment event that never reaches the ledger service means money moved but the books don't reflect it. A log entry that never reaches the analytics pipeline means a decision gets made on incomplete data. The work was real; the record of it is gone.

Duplicate messages are annoying but manageable. An order that arrives twice at the fulfillment service might mean the same item gets picked twice — but a competent fulfillment system can check for that. A payment event that arrives twice might trigger two ledger writes — but a ledger that checks for duplicate transaction IDs can reject the second. The work arrives more than once, but the receiving system has the information it needs to sort it out.

At-most-once is essentially fire-and-forget. You send the message and immediately move on, whether the network succeeded or not. The only scenarios where this is acceptable are ones where a lost message genuinely doesn't matter: telemetry you're just sampling, real-time game state updates where a stale frame is fine, metrics where losing one data point doesn't affect the aggregate. The moment the work in the message has meaningful business value, at-most-once is usually a mistake.

This is why most serious messaging infrastructure — RabbitMQ, Amazon SQS, Apache Kafka — defaults to at-least-once. The brokers are built around the assumption that consumers will acknowledge messages, that unacknowledged messages will be redelivered, and that consumers must therefore be prepared to see the same message more than once. The infrastructure is designed for the duplicate case. Idempotent consumers are an expectation, not an exception.

### The impossibility argument

Here is the core problem, stated as plainly as possible.

A producer sends a message to a broker. The broker stores it and sends a confirmation back. The confirmation is lost in transit. The producer times out waiting for it.

Now the producer is in the exact situation from the check story. It has two choices:

- **Resend**: this guarantees the message eventually arrives, but if the broker already stored it, the broker now has two copies, and the consumer may see it twice.
- **Don't resend**: this avoids the duplicate, but if the original send actually failed (not just the confirmation), the message is lost.

There is no third choice available to the producer acting alone. It cannot read the broker's mind to determine whether the original message was stored. The network has destroyed that information by losing the acknowledgment.

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker

    P->>B: send message
    B->>B: store message
    B-->>P: ack
    Note over P,B: Ack is lost in transit
    P->>P: times out, waiting for ack
    Note over P: Two choices, both risky:<br/>resend (risks duplicate) or don't resend (risks loss)
```
*The lost-acknowledgment scenario behind the two-generals impossibility argument.*

This is a variant of the Two Generals Problem, a classic result in distributed systems theory. Two armies need to coordinate an attack. They can only communicate via messengers that may be captured. Neither general can ever be certain the other received their last message, because any "I got it" confirmation is itself subject to capture. The problem proves that perfect agreement over an unreliable channel is impossible — you can get arbitrarily close with enough rounds of confirmation, but you can never eliminate the final uncertainty.

Applied to messaging: the producer and broker are the two generals. The acknowledgment is the messenger. You can add more rounds of confirmation, add sequence numbers, add deduplication IDs — but you cannot eliminate the window of uncertainty without both sides sharing state through a mechanism that is not the unreliable channel itself.

Notice what that caveat opens up: if both sides share state through a reliable, transactional mechanism — a single database that both the message send and the ack are written to atomically — you can get exactly-once behavior. But now you're no longer talking about two independent systems coordinating over a network. You're talking about a single transactional boundary that happens to do messaging inside it.

### Delivery versus processing — the crux

This distinction is the most practically important thing in the lesson, and it's the thing marketing pages collapse together.

**Exactly-once delivery** means the message is transmitted and received exactly once at the network/broker level. This is what is impossible across independently operating systems. The network can drop acks. Brokers can crash mid-write. Producers can time out and retry. Nothing about the physical reality of distributed networking allows you to guarantee exactly-one transmission.

**Exactly-once processing** means the effect of the message — the state change it causes, the business action it triggers — happens exactly once, regardless of how many times the message is delivered. This is achievable, and this is what you should actually care about.

The bridge between at-least-once delivery and exactly-once processing is idempotency. If processing the same message twice produces exactly the same result as processing it once, then duplicates don't matter. The fulfillment service that checks whether order ID 7821 has already been picked before picking it again is implementing exactly-once processing on top of at-least-once delivery. The payment ledger that checks whether transaction ID T-9944 already exists before writing it is doing the same thing.

Idempotency is the subject of the next rung. But it's worth naming clearly here: the goal is not to make the delivery layer give you exactly-once. The goal is to make your processing layer not care that delivery is at-least-once.

### Scoped exactly-once — what vendors actually mean

When a messaging system claims to offer exactly-once semantics, read the fine print. Almost always, the claim is scoped to a specific transactional boundary: a read-process-write operation where both the offset commit and the output write happen atomically within the broker's own storage.

This is a real and useful guarantee. Within that boundary, you can rely on it. The problem is what happens the moment you step outside it.

Consider a streaming pipeline that reads from a source topic, transforms the message, and writes to a destination topic — all within the same broker cluster with transactional support enabled. Inside that pipeline, exactly-once semantics hold. The offset advances and the output write commit together. A crash and restart replays from exactly where it left off, with the output write either having committed or not, no ambiguity.

```
enable.idempotence = true
transactional.id    = "order-service-producer-1"
acks                 = "all"
```
*Configuration that buys exactly-once semantics — but only within this broker's own transactional boundary.*

Now add one step: after writing to the destination topic, the pipeline also makes an HTTP call to an external payment API. That API is outside the transactional boundary. The broker cannot participate in the API call's atomicity. The pipeline might write to the destination topic, crash before confirming to the payment API, restart, and call the payment API again — and now the payment has been initiated twice even though the within-broker processing was exactly-once.

The transactional boundary ends at the broker's storage layer. Every external system — a separate database, an HTTP API, a file system, a different broker cluster — is outside that boundary. The exactly-once guarantee does not extend to them, and pretending it does is how bugs get introduced.

The right question to ask when you see an exactly-once claim is: exactly-once within what boundary, and what happens at the edge of that boundary? A precise answer to that question is useful. A vague assurance that the system "handles duplicates for you" is not.

### The posture that survives contact with reality

The rest of this guide is built on one assumption: duplicates will happen. Not as an edge case, not as a failure mode to be eliminated, but as a routine event that your system architecture needs to accommodate.

At-least-once delivery is the foundation. Brokers redeliver. Networks retry. Consumers crash between processing and acknowledging. These events are normal. The code you write should be designed so that when a message arrives a second time, the result is exactly the same as when it arrived the first time.

This posture — design for duplicates, not against them — is simpler to build and easier to reason about than any alternative. Trying to prevent duplicates at the infrastructure level requires distributed transactions that are brittle, expensive, and still fail at their own boundaries. Designing processing logic that doesn't care about duplicates requires you to write one check or one database constraint per message type, and then you're done.

That check — the idempotency check — is Rung 6. Finish this lesson first.

---

## The workflow (copy this)

Use this workflow whenever you're picking up a new system, reading a new vendor's documentation, or designing a new message-driven component.

**Step 1: Identify what the broker or library claims.**
Find the documentation section on delivery guarantees. Write down the claim verbatim. Common phrasings: "at-least-once delivery," "exactly-once semantics," "at-most-once with persistence." If no claim is made, assume at-least-once.

**Step 2: Find the transactional boundary.**
Ask: under what conditions does this guarantee hold? What components must all be within the same system for the guarantee to apply? Look for language like "within a single partition," "when using transactional producers," "within the same broker cluster." If the documentation doesn't name the boundary, treat the guarantee as weaker than stated.

**Step 3: Map your data flow against that boundary.**
Draw (even informally, on paper or a whiteboard) the path a message takes from producer to consumer. Mark every system it touches: the broker, your consumer's database, any downstream APIs, any secondary databases. Now ask: which of these are inside the transactional boundary the broker named in Step 2? Which are outside?

**Step 4: For everything outside the boundary, plan for at-least-once.**
Every external system your consumer touches is outside the guarantee. For each one, decide: is this operation naturally idempotent (writing the same row twice with the same key), or do I need to add explicit idempotency logic (a dedup check, a conditional write, a transaction ID column)?

**Step 5: Translate any exactly-once claims.**
If the vendor's documentation says "exactly-once," rewrite that claim in your own notes as: "exactly-once processing within [named boundary], at-least-once at the edges." This translation keeps you honest when designing the rest of the system.

**Step 6: Choose your error handling posture.**
Decide explicitly: for messages that fail processing, will you retry (at-least-once posture, requires idempotency), discard (at-most-once posture, acceptable only for low-stakes data), or route to a dead-letter queue for manual review (Rung 8 topic)? Make this decision per message type, not globally.

---

## Produce the artifact

The lesson handle is a write-up of roughly half a page. Write it in plain prose, as if explaining to a new engineer joining the team who just read a vendor's "exactly-once" documentation and is now confused about why the team bothers with idempotency checks.

The write-up has three parts:

```
---
DELIVERY SEMANTICS WRITE-UP
System / context: [name the broker, queue, or pipeline you're analyzing]
Author: [your name]
Date: [date]
---

## Part 1: The three semantics

At-most-once: [define in one sentence. State: when would you use this? What do you lose?]

At-least-once: [define in one sentence. State: what is the tradeoff? Why is this the default?]

Exactly-once: [define in one sentence. State: what does "exactly-once" actually mean here, and within what boundary?]

## Part 2: The lost-acknowledgment argument

Walk through the scenario where our broker acknowledges a message but the ack is lost in transit.
Cover:
  - What the producer knows (nothing certain)
  - What the producer's two choices are (resend / don't resend)
  - What each choice risks (duplicate / loss)
  - Why no third option exists without a shared transactional mechanism

Conclude: this system operates at-least-once at the delivery layer, and that is the correct posture.

## Part 3: Restatement of any exactly-once claims

Vendor / documentation claim: "[paste the exact claim]"

Restated: This guarantee holds within [describe boundary]. It covers [describe what is inside].
It does NOT cover [list every external system or API our consumer touches].

For each external system, our approach is: [describe the idempotency or dedup strategy we will use].

Posture: We assume duplicates will arrive. Our processing logic is designed so that receiving
the same message twice produces the same outcome as receiving it once.
---
```

Fill this out for any system you're working with before writing consumer code. It takes fifteen minutes and saves hours of debugging duplicate-processing bugs in production.

---

## Pitfalls

**Pitfall 1: Believing an exactly-once claim applies end-to-end**
The tell: the team skips idempotency logic because "the broker handles exactly-once." Six months later, a consumer crashes after writing to the database but before committing the offset, restarts, re-processes the message, and produces a duplicate record — which the broker's exactly-once guarantee never covered because the database was outside the transactional boundary.
Fix: whenever you read an exactly-once claim, immediately ask "within what boundary?" Map every external system your consumer touches. Everything outside the named boundary is at-least-once territory.

**Pitfall 2: Choosing at-most-once to avoid dealing with duplicates**
The tell: a developer argues that idempotency logic is complex, so let's just use fire-and-forget and "not worry about duplicates." Dropped messages are noticed only after silent data loss makes it to a reporting layer or a customer complaint.
Fix: duplicates are detectable and fixable. Lost messages often are not. At-most-once is appropriate only when the data is genuinely low-stakes and lossy (sampled metrics, heartbeat pings). For any message that represents a business action, accept at-least-once and write the idempotency check.

**Pitfall 3: Assuming transactions across broker and external database are atomic**
The tell: a consumer reads a message, writes to a database, and commits the offset — all in sequence. The assumption is that if the database write succeeds, the offset commit will too. A crash between the database write and the offset commit means the message is redelivered and the database write happens again, producing a duplicate.
Fix: the broker's transaction log and your external database are not in the same transaction. There is no distributed transaction coordinator that makes both atomic. Accept that this seam exists and design the database write to be idempotent.

**Pitfall 4: Conflating delivery and processing**
The tell: a design document says "we use exactly-once delivery, so the downstream API will never be called twice." The API is called via HTTP inside the consumer handler — which is not inside any delivery guarantee the broker offers.
Fix: keep the two concepts sharply separate. Delivery is what the broker does to get bits to your consumer. Processing is what your code does with those bits. Delivery guarantees end at the consumer's input. Processing guarantees are your responsibility to implement.

**Pitfall 5: Thinking exactly-once removes the need for idempotency**
The tell: a broker with transactional exactly-once support is introduced, and the team removes all the idempotency keys and dedup checks from the consumer code, reasoning they're now unnecessary. A later consumer is added that writes to a separate database, and no idempotency logic is added because "the broker handles it."
Fix: even within a transactional boundary, idempotency logic is cheap insurance. At the edges of that boundary — which is where most interesting work happens — it is not optional. Keep idempotency logic in the consumer regardless of the broker's guarantees. It defends against more than just broker redeliveries: it also defends against bugs, replays during debugging, and schema migrations that require reprocessing historical data.

**Pitfall 6: Assuming the problem is solved once you pick the right broker**
The tell: a team switches brokers specifically because the new one advertises stronger delivery guarantees, without changing the consumer code. The bugs they were seeing — duplicate writes, double-charged customers — persist, because those bugs were in the consumer's interaction with external systems, not in the broker's delivery mechanism.
Fix: the broker controls the delivery semantic. Your consumer controls the processing semantic. Changing the broker can change the frequency of duplicates, but it cannot change whether your processing code handles them correctly. That's always the consumer's job.

---

## Terms used

**At-most-once**: A delivery guarantee where a message is transmitted zero or one times. The sender never retries. Messages may be dropped; they will never be duplicated.

**At-least-once**: A delivery guarantee where a message is transmitted one or more times. The sender retries until it receives an acknowledgment. Messages will eventually arrive but may arrive more than once.

**Exactly-once delivery**: The theoretical guarantee that a message is transmitted and received precisely one time at the network or broker level. Unachievable in a strict sense across independently operating systems connected by an unreliable network.

**Exactly-once processing**: The practical guarantee that the business effect of a message — the state change, the API call, the database write — happens precisely once, regardless of how many times the message was delivered. Achievable via idempotency or single-system transactional coordination.

**Delivery guarantee**: The contract a messaging system makes about how many times a message will be delivered to a consumer. One of at-most-once, at-least-once, or (within a bounded scope) exactly-once.

**Acknowledgment (ack)**: A signal sent by the consumer back to the broker confirming that a message has been received and processed. The broker uses the ack to decide whether to redeliver. A lost ack is the root cause of most at-least-once duplicates.

**Two-generals problem**: A thought experiment in distributed systems demonstrating that two independent parties communicating over an unreliable channel can never achieve perfect mutual certainty that a message was received. The result implies that exactly-once delivery over an unreliable network is theoretically impossible.

**Network partition**: A failure mode where two systems cannot communicate — either because a network link is down or because packets are being dropped. A partition makes it impossible for a sender to distinguish "message not received" from "message received, acknowledgment lost."

**Transactional boundary**: The set of systems that participate in a single atomic transaction. A broker's exactly-once guarantee applies only within its own transactional boundary. External systems — separate databases, HTTP APIs, other broker clusters — are outside that boundary.

**Idempotency**: The property of an operation that produces the same result whether it is executed once or many times. An idempotent consumer can receive the same message multiple times without producing incorrect state. (Full treatment in Rung 6.)

**Broker**: The infrastructure component that receives messages from producers, stores them durably, and delivers them to consumers. Examples include RabbitMQ, Amazon SQS, and Apache Kafka.

**Producer**: A system or component that creates messages and sends them to a broker.

**Consumer**: A system or component that reads messages from a broker and performs some action based on them.

**Redelivery**: The act of the broker sending a message to a consumer again, typically because the original delivery was not acknowledged within a timeout period.

**Fire-and-forget**: A messaging pattern where the producer sends a message and does not wait for any acknowledgment. Equivalent to at-most-once delivery semantics.

**Delivered vs processed**: The distinction between a message arriving at a consumer (delivery) and the consumer successfully completing the intended business action (processing). These are separate events, and guarantees about one do not automatically apply to the other.

---

## Going deeper

**Read:** Before writing your next consumer, review the documentation for your specific broker and look for the section on delivery guarantees. Find the exact boundary the guarantee covers. Most brokers have a section specifically on transactional or idempotent producers that names the scope clearly.

**Practice:** Take one consumer you've written recently — or a consumer in the codebase you work in — and fill out the three-part write-up artifact from this lesson. Where does the exactly-once boundary end? What external systems are your consumer touching past that edge? Does the code currently have any dedup or idempotency logic for those systems?

**Think through:** Consider a pipeline where a consumer reads a message, sends an email, and then acknowledges the message. A crash happens after the email is sent but before the ack. The message is redelivered. The email is sent again. Is this acceptable? What would make it acceptable? What would make it unacceptable?

**Bridge to Rung 6:** You now know that at-least-once delivery is the baseline, duplicates will arrive, and exactly-once processing is the practical goal. Rung 6 is entirely about how to achieve that goal in consumer code — the mechanics of idempotency keys, deduplication tables, conditional writes, and natural versus synthetic keys. The posture from this lesson (assume duplicates, design so they don't matter) is the premise Rung 6 builds on. Move to it now.
