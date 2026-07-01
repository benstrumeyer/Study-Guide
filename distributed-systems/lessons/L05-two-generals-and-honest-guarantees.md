# The Two Generals, Exactly-Once, and Honest Guarantees

> **Every "exactly-once" badge on a messaging product is either lying or quietly means something narrower**: the Two Generals Problem proves that guaranteed common knowledge is impossible over an unreliable channel — so the honest move is to name which of the three real semantics you actually provide.

**Tier:** Intermediate  ·  **Lesson handle:** A one-page "guarantees we actually make" statement for a two-flow system — per flow: the delivery semantic, the user-visible consequence, the enforcing mechanism, and one guarantee explicitly NOT made.

---

## Intuition

Picture two generals — call them General Amber and General Blue — camped on hilltops on opposite sides of a valley. Between them, in the valley, is an enemy army. The plan: attack at dawn, simultaneously, and they win. Either one attacking alone loses. They need to agree on a time.

They can only communicate by sending messengers through the valley. The valley is hostile. Any messenger can be captured. Neither general knows whether a given messenger got through.

General Amber writes "Attack at dawn" and sends a messenger. The messenger might arrive. General Amber does not know. So she cannot commit to attacking until she gets confirmation.

General Blue receives the message. Now Blue knows the plan. But Blue cannot attack without knowing Amber is also going — so Blue sends a messenger back: "Confirmed, attacking at dawn." That messenger might also be captured. Blue cannot commit until she knows Amber got the confirmation.

Amber gets Blue's confirmation. Now Amber knows Blue knows. But Amber realizes Blue sent that messenger not knowing if it would arrive — so Blue is still sitting there waiting. Amber must send another confirmation: "Got your confirmation." That messenger might be captured.

You can already feel where this is going. No matter how many messages they exchange, the last messenger's fate is always unknown to the sender. The last sender is always uncertain. There is no sequence of messages — however long — that lets both generals simultaneously become certain enough to commit. The regress never terminates.

This is the Two Generals Problem. It is not a puzzle with a clever solution. It is a proof that over an unreliable channel, two parties cannot achieve guaranteed common knowledge about anything — including the fact that they have agreed.

Now translate this to your systems. "General Amber" is your order service. "General Blue" is your payment service. "Attack at dawn" is "charge this card." The valley messenger is your message broker or HTTP call. The question "did the charge happen?" is exactly the question the Two Generals cannot answer with certainty. Not with retries. Not with acknowledgments. Not with more messages. The fundamental limitation does not disappear because you named your infrastructure "Kafka" or "exactly-once delivery."

This is not pessimism. This is the beginning of honesty. And honesty, as you will see, is entirely workable.

---

## What's actually happening

### The impossibility is real, but it has a shape

The Two Generals Problem is a thought experiment that maps directly onto a real theorem in distributed systems: you cannot guarantee that two parties reach common knowledge over an unreliable network. The proof is elegant and worth internalizing.

Suppose some protocol exists that achieves common knowledge in a finite number of messages. That protocol has a last message. Call it message M. M is either necessary for the outcome or it is not. If M is not necessary, remove it — the protocol still works and is now shorter, contradicting "last message." If M is necessary, then the sender of M is waiting to learn whether M arrived. If M is lost, the sender acts differently than if M arrived. But the receiver cannot know which happened. So they cannot both be certain. The protocol fails.

This argument applies to any fixed finite message sequence. It does not matter how many rounds you add. The last message is always unknown to its sender.

The practical consequence: a distributed commit — getting two separate systems to atomically agree that both sides either committed or both rolled back — is fundamentally hard because it is an instance of this problem. This is why two-phase commit has a "coordinator failure" failure mode, why three-phase commit does not fully solve it either, and why real systems reach for compensation and sagas rather than pretending they have achieved distributed atomicity.

### The three honest delivery semantics

Once you accept the impossibility, your job becomes choosing which approximation to provide and being honest about it. There are exactly three honest options.

**At-most-once** means the system may lose a message but will never deliver it more than once. The sending side fires and forgets. If the message is lost in transit, no retry occurs, no delivery is attempted again. The user-visible consequence: some fraction of messages simply vanish. This sounds terrible, and for most flows it is. But for flows where a duplicate would be catastrophically worse than a loss — think "fire this missile" — at-most-once is the correct choice. Also, logging and metrics pipelines often choose at-most-once because the cost of deduplication exceeds the cost of occasional sample loss.

**At-least-once** means the system will never lose a message but may deliver it more than once. The sending side retries until it gets an acknowledgment. Because the sending side cannot know whether the acknowledgment was lost (not the message, but the acknowledgment), it retries. The receiver may see the same message multiple times. The user-visible consequence: duplicate processing. For idempotent operations this is fine. For non-idempotent operations — incrementing a counter, charging a credit card, sending an email — the consumer must handle duplicates explicitly. At-least-once is the honest default for any broker that advertises "reliable delivery." It is workable. It is not exactly-once.

**Exactly-once effect** is the achievable outcome. It is not a delivery guarantee at the transport layer. It is a system-level property built by composing at-least-once delivery with idempotent deduplication at the consumer. The message may arrive two, five, or twenty times. But because the consumer checks a deduplication key before acting, the underlying operation happens exactly once. This is what every honest "exactly-once" system actually means when it works correctly. The message broker delivers at-least-once. The consumer deduplicates. Together they produce exactly-once effect.

Some brokers advertise "exactly-once delivery" as a transport-layer guarantee. What they mean — when it actually holds — is that within their own cluster, across their own internal commit log, they have implemented something close to this: they deduplicate on your behalf, persisting state so that even if a message is retried it is applied once. This is a valuable abstraction. But it is still exactly-once effect, achieved by exactly the same mechanism. The label changes; the mechanism does not.

### The crucial gap: delivered is not performed

This distinction deserves a dedicated section because it trips up every engineer at least once.

An acknowledgment tells you that the message arrived at the broker, or at the consumer's inbox, or at some hop along the way. An acknowledgment does not tell you that the downstream action was performed.

Imagine your payment service receives a "charge card" message and begins processing. It calls the payment processor. The payment processor charges the card. Then your service crashes before writing "charged = true" to its database and before sending an acknowledgment back to the caller. The caller sees no acknowledgment. The caller retries. The payment processor is called again. The card is charged twice.

The original caller's acknowledgment-wait told it nothing about whether the charge happened. The charge happened — before the crash — but the caller saw only silence. This is not a broker failure. This is not a network failure. This is the inherent gap between "message arrived" and "action performed."

No broker can close this gap for you. The broker can tell you it received the message. It cannot tell you that your database write committed, that your third-party API call succeeded, that your downstream service's state was updated. Only the endpoints — the actual participants performing the action — can know that.

This is the end-to-end argument applied to delivery semantics: correctness properties must be enforced at the endpoints, not at intermediate hops. A broker that says "I delivered it" is telling you something useful. It is not telling you the thing you actually need to know.

### Bridging patterns: how to build exactly-once effect

Given the impossibility, engineers have developed a small set of patterns that reliably produce exactly-once effect. They all share a common structure: absorb duplicates before acting, and verify outcomes at the endpoints.

**Acknowledgments.** The minimum viable pattern. The consumer processes the message and only acknowledges after the action is durably complete. If the consumer crashes mid-processing, the broker redelivers. This creates the possibility of duplicate delivery but ensures no message is lost unprocessed. Combined with idempotent operations, acknowledgments are sufficient. Without idempotency, they just move the problem.

**Deduplication keys.** Covered in rung 4, but worth restating here in context. Every message carries a unique identifier — the idempotency key — generated by the producer. The consumer maintains a seen-keys store. Before acting, the consumer checks: have I seen this key? If yes, skip and acknowledge. If no, act, store the key, acknowledge. The check-and-act must be atomic. A key stored before the action means replays act again. A key stored after the action but before a crash means the action happens again on retry. The atomic commit of "action + key recorded" is the invariant to protect.

**Inbox pattern.** The inbox is a consumer-side deduplication table. Before any processing begins, the consumer writes the message's unique identifier into the inbox table — in the same database, in the same transaction as the business action. Because the inbox write and the business action commit together atomically, you cannot have "action succeeded, key not recorded" or "key recorded, action not taken." On redelivery, the consumer checks the inbox first. If the key is present, the action already happened. Return the original result. This pattern works even if the message broker does not provide any deduplication itself.

**Outbox pattern.** This addresses the producer side of the gap. Suppose a service needs to both update its own database and send a message to a downstream service. If it updates the database and then sends the message, a crash between those two steps means the message is never sent. If it sends the message and then updates the database, a crash between those two steps means the message was sent but the local state is inconsistent.

The outbox solves this by writing both the business state change and the outgoing message intent as a single database transaction. The service commits one transaction that says: "Apply this business change AND record in the outbox table that I need to send this message." After the transaction commits, a separate relay process reads the outbox table and delivers the message to the broker. If the relay crashes, it retries — the outbox row is still there. If the message is delivered but the outbox row is not marked sent, the relay retries — the consumer must be idempotent (inbox pattern). The broker may deliver duplicates — the consumer must be idempotent.

The outbox pattern walks through in concrete terms:

1. A "place order" request arrives.
2. The service opens a database transaction.
3. Within the transaction: insert the new order row. Insert a row into the `outbox` table with `(id=uuid, topic='order-placed', payload={...}, sent=false)`.
4. Commit the transaction. Either both rows exist or neither does.
5. A background relay (could be a separate process, a scheduled job, or a CDC listener on the outbox table) reads unsent outbox rows and publishes them to the message broker.
6. On successful broker acknowledgment, the relay marks the outbox row `sent=true`.
7. The downstream "payment" service receives the message. It checks its inbox table. If the message ID is new: process the payment, write the inbox record, acknowledge — all in one transaction. If the message ID is already present: acknowledge and return the stored result.

At no point does this system guarantee that the message was delivered exactly once at the transport layer. What it guarantees is that the payment action happened exactly once, regardless of how many times the message arrived. That is exactly-once effect.

**End-to-end checks.** For flows where the consequence of duplicates or losses is severe — financial transactions, medical records, contractual events — the right final verification is not "did the broker acknowledge?" but "did the downstream system actually show the expected state?" The order service should verify that the payment service shows a completed charge for this order ID before calling the flow done. This verification can happen synchronously (call back and check) or asynchronously (subscribe to a confirmation event). Either way, the check lives at the endpoints — the only parties that can actually know whether the action was performed.

### Choosing the right semantic per flow

Not every flow in your system requires exactly-once effect. Requiring it where you do not need it adds complexity and latency for no user-visible benefit. Choosing a semantic that is weaker than necessary causes user-visible harm. The discipline is matching the semantic to the actual requirement.

Ask three questions for each flow:

1. What happens if the message is lost? If a user notification is never sent: the user is mildly annoyed. If a charge is never applied: revenue is lost. If a "cancel surgery" command is lost: harm. Loss tolerance varies enormously.

2. What happens if the message is processed twice? If a notification is sent twice: the user is mildly annoyed. If a charge is applied twice: revenue fraud and customer fury. If a "cancel surgery" command fires twice: probably fine (second cancel of a cancelled surgery is a no-op). Duplicate tolerance also varies enormously.

3. Is the operation naturally idempotent? Setting a user's status to "verified" is idempotent — the tenth application of that operation changes nothing. Incrementing a view counter is not. Charging a credit card is not. Operations that are naturally idempotent can use at-least-once without any dedup machinery and still produce exactly-once effect for free.

Map these answers to the cheapest semantic that covers the requirement. At-most-once is cheapest to implement and most expensive to be wrong about. At-least-once is the workable default. Exactly-once effect requires inbox/outbox and atomic dedup but is the right call for financial and contractual flows.

---

## The workflow (copy this)

For each significant message flow in your system, work through these steps in order.

**Step 1 — Name the flow.**
Give it a concrete name: "User places order → payment charged." One sender, one logical action, one receiver. Decompose compound flows before proceeding.

**Step 2 — Assess loss consequence.**
Write one sentence: "If this message is never delivered, the consequence is ___." Rank it: negligible / user-visible / severe / catastrophic.

**Step 3 — Assess duplicate consequence.**
Write one sentence: "If this message is delivered twice and both are processed, the consequence is ___." Rank it the same way.

**Step 4 — Assess natural idempotency.**
Is the receiving operation naturally idempotent? Yes/No. If yes, at-least-once gives you exactly-once effect for free.

**Step 5 — Choose the semantic.**
- Loss: negligible → at-most-once is acceptable.
- Duplicates: catastrophic, loss: acceptable → at-most-once.
- Loss: unacceptable, duplicates: negligible or operation is idempotent → at-least-once.
- Loss: unacceptable, duplicates: severe → exactly-once effect (at-least-once + dedup).

**Step 6 — Choose the mechanism.**
- At-most-once: fire and forget, no retry, no ack wait.
- At-least-once: ack-before-dequeue, retry with backoff until acked.
- Exactly-once effect: outbox on producer, inbox (dedup table) on consumer, both within atomic transactions.

**Step 7 — Name what you are NOT guaranteeing.**
Every guarantee statement is incomplete without its boundary. Write explicitly: "We do not guarantee ___." This is the sentence your team will thank you for when the incident hits.

**Step 8 — Verify at the endpoint.**
For flows ranked severe or catastrophic, add an end-to-end verification: after the expected processing window, confirm the downstream state reflects the expected outcome. Do not trust broker acknowledgments as proof of effect.

---

## Produce the artifact

The "guarantees we actually make" statement. Fill this out for each significant flow.

```
SYSTEM: <Your system name>
DATE: <Date>
AUTHOR: <Your name>

─────────────────────────────────────────────────────────────────────────────
FLOW 1: <Flow name, e.g. "Order Placed → Payment Charged">
─────────────────────────────────────────────────────────────────────────────

Delivery semantic:     [ ] at-most-once  [x] at-least-once  [ ] exactly-once effect

User-visible consequence of this choice:
  Duplicates handled by: <inbox dedup table in payments DB keyed on order_id>
  Losses prevented by:   <outbox pattern; relay retries until broker acks>
  Residual risk:         <if payments DB is unavailable, message is re-queued
                          and retried; no charge occurs until DB recovers>

Enforcing mechanism:
  Producer side: <outbox table in orders DB; CDC relay publishes to broker>
  Consumer side: <inbox table in payments DB; check before charge; atomic commit>
  Broker role:   <at-least-once delivery only; broker dedup NOT relied upon>

End-to-end check:
  <Order service polls payments service for charge status after 30s;
   alerts if status != COMPLETED after 5 minutes>

Guarantee explicitly NOT made:
  <We do not guarantee that the charge and the order record commit atomically
   at a single instant. There is a window (typically <1s) where the order
   exists but the charge has not yet been initiated. Downstream systems
   must tolerate this window.>

─────────────────────────────────────────────────────────────────────────────
FLOW 2: <Flow name, e.g. "Order Placed → Confirmation Email Sent">
─────────────────────────────────────────────────────────────────────────────

Delivery semantic:     [ ] at-most-once  [x] at-least-once  [ ] exactly-once effect

User-visible consequence of this choice:
  Duplicates handled by: <email service is idempotent on order_id; second call
                          returns 200 but does not re-send>
  Losses prevented by:   <standard broker retry; no outbox needed>
  Residual risk:         <if email provider is down for extended period,
                          user may never receive confirmation; no fallback>

Enforcing mechanism:
  Producer side: <direct broker publish after order commit; no outbox>
  Consumer side: <email provider's own idempotency key on order_id>
  Broker role:   <at-least-once; duplicate publish acceptable>

End-to-end check:
  <None. Email delivery is best-effort. Loss consequence: negligible.>

Guarantee explicitly NOT made:
  <We do not guarantee email delivery. If the email provider rejects the
   message or the user's inbox is full, no retry occurs beyond the
   broker's redelivery window. Email is not a reliable notification channel
   for legally required communications.>
```

Adapt the number of flows to your system. The key discipline is the last field in each block: the explicit non-guarantee. This is the field your team will read at 2 AM.

---

## Pitfalls

**Pitfall 1: Trusting a broker's "exactly-once" label**
The tell: your architecture document says "we use [broker] which provides exactly-once delivery" and stops there. No inbox. No dedup table. No idempotency key on the consumer.
Fix: ask the broker's documentation what exactly-once means precisely. It almost always means "within our internal log, under normal operation, with this producer config enabled." It does not mean your consumer will not see duplicates after a consumer crash and reconnect. Add inbox dedup regardless of the label.

**Pitfall 2: Confusing delivery with effect**
The tell: your on-call runbook says "check that the broker shows the message as delivered" as the final step in verifying a critical flow. The runbook has no step that checks the downstream service's actual state.
Fix: add an end-to-end verification step. Broker acknowledgment is a signal, not a proof. The proof is querying the system that performed the action and confirming the outcome is present.

**Pitfall 3: Outbox without dedup on the consumer**
The tell: you implemented the outbox pattern on the producer, felt satisfied, and shipped without implementing the inbox on the consumer. You reasoned that the outbox already prevents loss, so you are done.
Fix: the outbox prevents loss but does not prevent duplicates. The relay may publish a message, crash before marking it sent, and publish again. The consumer will see two identical messages. Without an inbox, both will be processed. Outbox and inbox are a pair. Implement both.

**Pitfall 4: Assuming ack means processed**
The tell: your producer waits for a broker acknowledgment and logs "payment confirmed." The broker acknowledged receipt of the message. The payment service has not yet run.
Fix: rename your log line. "Payment message delivered to broker" is accurate. "Payment confirmed" is not. Reserve confirmed for when you have end-to-end verification. This is a naming discipline, but naming disciplines prevent category errors in incident response.

**Pitfall 5: Promising stronger guarantees than implemented**
The tell: your API documentation says "charges are applied exactly once." Your implementation does at-least-once delivery and relies on your payment provider's idempotency key. You have not tested what happens when the provider's idempotency window expires (many providers expire keys after 24 hours).
Fix: document what you actually implement, not what you aspire to. If you rely on a third-party idempotency key, document its expiry and define behavior after expiry. "Charges are applied exactly once for retries within 24 hours; after that window, duplicate charges may occur and will be refunded" is honest and operable.

**Pitfall 6: Ignoring the severity gap between duplicate-email and duplicate-charge**
The tell: your system uses a single delivery semantic across all flows because "consistent architecture is simpler." Your notification flow and your billing flow both use the same at-least-once-without-dedup pattern.
Fix: the cost of a duplicate email is a mildly confused user. The cost of a duplicate charge is a customer dispute, a potential chargeback, and regulatory exposure. These flows do not have the same risk profile and should not have the same mechanism. Apply exactly-once effect selectively, where the duplicate consequence is severe. Pay the complexity cost only where the risk justifies it.

---

## Terms used

- **Two Generals Problem** — the classic result proving two parties cannot achieve guaranteed common knowledge over a lossy channel, no matter how many acknowledgments they exchange. There is no solution; it is a proof of impossibility.

- **Common knowledge** — a state where all parties know a fact, know that the others know it, know that the others know they know it, and so on without end. Unattainable over an unreliable network; the regress that terminates the Two Generals' messaging chain.

- **Acknowledgment (ack)** — a confirmation message that a request was received. Necessary but never sufficient to confirm the action was performed. An ack closes the loop for the sender but does not cross the gap between "delivered" and "processed."

- **At-most-once** — delivery semantic where a message may be lost but is never duplicated. The sender fires and forgets. Appropriate when duplication is more harmful than loss, or when loss is genuinely acceptable.

- **At-least-once** — delivery semantic where a message is never lost but may be delivered more than once. The sender retries until acked. The honest default for reliable messaging; requires idempotent consumers to be safe.

- **Exactly-once delivery** — an impossible guarantee at the transport layer over an unreliable channel. What messaging products mean when they use this label is always exactly-once effect, achieved by at-least-once plus dedup.

- **Exactly-once effect** — the achievable outcome where an action happens exactly once regardless of how many times the message arrives. Built from at-least-once delivery plus idempotent deduplication at the consumer endpoint.

- **Inbox/outbox pattern** — a pair of patterns that together produce exactly-once effect. The outbox records outgoing message intent durably in the same transaction as the business change; the inbox deduplicates incoming messages before acting. Producer-side and consumer-side halves of the same guarantee.

- **Message broker** — middleware that transports messages between services. Its delivery guarantees are bounded by at-most-once or at-least-once in honest terms. Any "exactly-once" label from a broker is always implemented as exactly-once effect under the hood.

- **End-to-end argument** — the principle that correctness properties can only truly be guaranteed at the communicating endpoints. Intermediate hops — brokers, proxies, relays — cannot verify that the intended effect was performed. Only the sender and receiver can.

- **End-to-end check** — a verification of the actual outcome at the endpoints, rather than trusting that a delivery acknowledgment implies an action. For severe or catastrophic flows, the endpoint queries downstream state to confirm the effect is present.

---

## Going deeper

**Read:**
- The original Two Generals Problem appears in Jim Gray's 1978 paper "Notes on Data Base Operating Systems." The section on commitment is short and worth reading in full. Gray later won the Turing Award; his framing of why distributed commit is hard has not been improved upon.
- The end-to-end argument was formalized by Saltzer, Reed, and Clark in "End-to-End Arguments in System Design" (1984). The abstract is three paragraphs. Read it.
- Pat Helland's "Life Beyond Distributed Transactions" discusses how real large-scale systems sidestep distributed commit entirely, using compensation and messaging instead.

**Practice:**
- Implement the outbox pattern in a toy system: a single-table SQLite database, an orders table, an outbox table, and a background thread that acts as the relay. Intentionally crash the relay mid-delivery and verify the message is resent. Then implement the inbox on the consumer side and verify that the duplicate delivery does not cause a duplicate action.
- Take any system you currently work on and fill out the guarantees statement template for its two most financially significant flows. The act of writing the "guarantee explicitly NOT made" field will surface at least one assumption your team has never articulated.

**Bridge to rung 6:**
You can now build systems that produce exactly-once effect even when messages duplicate and arrive in unpredictable order. But a new problem is hiding inside "unpredictable order": if two messages arrive in different orders at different replicas, and you resolve the conflict by trusting wall-clock timestamps, you will silently discard writes. Wall clocks drift. They can jump backward. Two events on different machines with timestamps one millisecond apart may have actually occurred in the opposite order than their clocks suggest — and you have no way to tell. Rung 6 is about this: once you accept that messages can duplicate and arrive out of sequence, you need a way to order events that does not rely on physical time. The happened-before relation, Lamport clocks, and vector clocks give you that ordering — causality you can reason about without trusting any machine's clock.
