# The Two Generals, Exactly-Once, and Honest Guarantees

> **Every "exactly-once" badge on a messaging product is either lying or quietly means something narrower**: the Two Generals Problem proves that guaranteed common knowledge is impossible over an unreliable channel — so the honest move is to name which of the three real semantics you actually provide.

**Tier:** Intermediate  ·  **Lesson handle:** A one-page "guarantees we actually make" statement for a two-flow system — per flow: the delivery semantic, the user-visible consequence, the enforcing mechanism, and one guarantee explicitly NOT made.

---

## Intuition

Picture two generals — General Amber and General Blue — camped on hilltops on opposite sides of a valley held by an enemy army. The plan: attack at dawn, simultaneously, and they win. Either one attacking alone loses. They need to agree on a time.

They can only communicate by sending messengers through the valley. Any messenger can be captured, and neither general knows whether a given messenger got through.

Amber writes "Attack at dawn" and sends a messenger. The messenger might arrive; Amber does not know. So she cannot commit until she gets confirmation.

Blue receives the message. Now Blue knows the plan — but cannot attack without knowing Amber is also going, so Blue sends back: "Confirmed, attacking at dawn." That messenger might also be captured. Blue cannot commit until she knows Amber got the confirmation.

Amber gets Blue's confirmation. Now Amber knows Blue knows. But Blue sent that messenger not knowing if it would arrive — so Blue is still waiting. Amber must send another confirmation. Which might be captured.

```mermaid
sequenceDiagram
    participant A as General Amber
    participant B as General Blue
    A->>B: "Attack at dawn" (may be captured)
    Note over A: Can't commit — did it arrive?
    B->>A: "Confirmed" (may be captured)
    Note over B: Can't commit — did my ack arrive?
    A->>B: "Got your confirmation" (may be captured)
    Note over A: Can't commit — did THAT arrive?
    Note over A,B: ...the last sender is always uncertain. The regress never ends.
```

**No finite sequence of messages lets both parties become certain — the last message's fate is always unknown to its sender.**

This is the Two Generals Problem. It is not a puzzle with a clever solution. It is a proof that over an unreliable channel, two parties cannot achieve guaranteed common knowledge about anything — including the fact that they have agreed.

Now translate this to your systems. "General Amber" is your order service. "General Blue" is your payment service. "Attack at dawn" is "charge this card." The messenger is your message broker or HTTP call. "Did the charge happen?" is exactly the question the Two Generals cannot answer with certainty. Not with retries, not with acknowledgments, not with more messages. The limitation does not disappear because you named your infrastructure "Kafka" or "exactly-once delivery."

This is not pessimism. It is the beginning of honesty — and honesty, as you will see, is entirely workable.

---

## What's actually happening

### The impossibility is real, but it has a shape

The Two Generals Problem maps directly onto a real theorem: you cannot guarantee that two parties reach common knowledge over an unreliable network. The proof is worth internalizing.

Suppose some protocol achieves common knowledge in a finite number of messages. That protocol has a last message, M. Either M is necessary or it is not. If not, remove it — the protocol still works and is now shorter, contradicting "last message." If M is necessary, its sender acts differently depending on whether M arrived — but the sender cannot know whether it did. So they cannot both be certain. The protocol fails. The argument applies to any finite message sequence, no matter how many rounds you add.

The practical consequence: distributed commit — getting two systems to atomically agree that both committed or both rolled back — is an instance of this problem. This is why two-phase commit has a coordinator-failure failure mode, why three-phase commit does not fully solve it either, and why real systems reach for compensation and sagas rather than pretending they have achieved distributed atomicity.

### The three honest delivery semantics

Once you accept the impossibility, your job is choosing an approximation and being honest about it. There are exactly three honest options.

**At-most-once**: the system may lose a message but never delivers it more than once. Fire and forget — no retry. Consequence: some fraction of messages vanish. For most flows this is unacceptable, but where a duplicate is catastrophically worse than a loss — "fire this missile" — it is the correct choice. Logging and metrics pipelines also often choose it, because dedup costs more than occasional sample loss.

**At-least-once**: the system never loses a message but may deliver it more than once. The sender retries until acknowledged — and because it cannot know whether a lost response was the message or the acknowledgment, the receiver may see duplicates. Fine for idempotent operations; for non-idempotent ones — incrementing a counter, charging a card, sending an email — the consumer must handle duplicates explicitly. This is the honest default for any broker advertising "reliable delivery."

**Exactly-once effect** is the achievable outcome. It is not a transport-layer delivery guarantee. It is a system-level property: at-least-once delivery composed with idempotent deduplication at the consumer. The message may arrive twenty times; because the consumer checks a dedup key before acting, the operation happens once.

> **Common misconception:** "Our broker provides exactly-once delivery, so we don't need consumer-side dedup." When a broker's "exactly-once" label actually holds, it means the broker deduplicates on your behalf within its own cluster and commit log — the same exactly-once-effect mechanism, moved inside the broker. The label changes; the mechanism does not. And it typically does not cover your consumer crashing after acting but before committing its offset.

### The crucial gap: delivered is not performed

An acknowledgment tells you the message arrived at the broker, or the consumer's inbox, or some hop along the way. It does not tell you the downstream action was performed.

Imagine your payment service receives a "charge card" message, calls the payment processor, and the card is charged. Then your service crashes before writing "charged = true" and before acknowledging. The caller sees silence, retries, and the card is charged twice. This is not a broker failure or a network failure. It is the inherent gap between "message arrived" and "action performed."

No broker can close this gap. It can tell you it received the message. It cannot tell you your database write committed or your third-party API call succeeded. Only the endpoints — the actual participants performing the action — can know that.

This is the end-to-end argument applied to delivery semantics: correctness properties must be enforced at the endpoints, not at intermediate hops.

> **Common misconception:** a broker acknowledgment means the action happened. It means the *message* reached some hop. "Delivered" and "performed" are separated by every crash window in your consumer.

### Bridging patterns: how to build exactly-once effect

The patterns that reliably produce exactly-once effect share one structure: absorb duplicates before acting, and verify outcomes at the endpoints.

**Acknowledgments.** The minimum viable pattern. The consumer acknowledges only after the action is durably complete; if it crashes mid-processing, the broker redelivers. This ensures no message is lost unprocessed but creates duplicate deliveries. Combined with idempotent operations, sufficient. Without idempotency, it just moves the problem.

**Deduplication keys.** Covered in rung 4, restated in context: every message carries a producer-generated idempotency key. Before acting, the consumer checks its seen-keys store: seen → skip and ack; new → act, store the key, ack. The check-and-act must be atomic. A key stored before the action means replays act again if the action failed; a key stored after the action but before a crash means the action repeats on retry. The atomic commit of "action + key recorded" is the invariant to protect.

**Inbox pattern.** A consumer-side dedup table in the same database as the business data. The consumer writes the message ID into the inbox *in the same transaction* as the business action, so "action succeeded, key not recorded" and "key recorded, action not taken" are both impossible. On redelivery, check the inbox first; if present, return the original result. Works even if the broker provides no dedup at all.

**Outbox pattern.** The producer side of the gap. A service that must update its own database *and* send a message cannot do both reliably in sequence: crash after the DB write and the message is never sent; crash after the send and local state is inconsistent. The outbox writes the business change and the outgoing message intent in one transaction; a separate relay reads the outbox and delivers to the broker, retrying until acknowledged. The relay may deliver duplicates — the consumer must be idempotent (inbox pattern).

Concretely:

1. A "place order" request arrives.
2. The service opens a database transaction.
3. Within it: insert the order row, and insert an `outbox` row `(id=uuid, topic='order-placed', payload={...}, sent=false)`.
4. Commit. Either both rows exist or neither does.
5. A background relay (separate process, scheduled job, or CDC listener) reads unsent outbox rows and publishes them to the broker.
6. On broker acknowledgment, the relay marks the row `sent=true`.
7. The payment service receives the message and checks its inbox table. New ID: process the payment, write the inbox record, acknowledge — one transaction. Already present: acknowledge and return the stored result.

```mermaid
sequenceDiagram
    participant O as Order service
    participant DB as Orders DB
    participant R as Relay
    participant BR as Broker
    participant P as Payment service
    O->>DB: TX: order row + outbox row (atomic)
    R->>DB: read unsent outbox rows
    R->>BR: publish (retries, may duplicate)
    BR->>P: deliver (at-least-once)
    P->>P: TX: check inbox → act once + record ID (atomic)
    P->>BR: ack after durable commit
```

**The transport stays at-least-once end to end; the two atomic transactions at the endpoints are what make the effect exactly-once.**

At no point does this system guarantee exactly-once delivery at the transport layer. It guarantees the payment action happened exactly once regardless of how many times the message arrived. That is exactly-once effect.

**End-to-end checks.** For flows where duplicates or losses are severe — financial transactions, medical records, contractual events — the final verification is not "did the broker acknowledge?" but "does the downstream system show the expected state?" The order service should verify the payment service shows a completed charge for this order ID, synchronously (call back and check) or asynchronously (subscribe to a confirmation event). Either way, the check lives at the endpoints — the only parties that can know whether the action was performed.

### Choosing the right semantic per flow

Not every flow needs exactly-once effect. Requiring it where unneeded adds complexity and latency for no benefit; choosing weaker than necessary causes user-visible harm. Ask three questions per flow:

1. **What happens if the message is lost?** A notification never sent: mild annoyance. A charge never applied: lost revenue. A "cancel surgery" command lost: harm. Loss tolerance varies enormously.

2. **What happens if it is processed twice?** A duplicate notification: mild annoyance. A duplicate charge: revenue fraud and customer fury. A duplicate "cancel surgery": probably a no-op. Duplicate tolerance varies just as much.

3. **Is the operation naturally idempotent?** Setting a status to "verified" is — the tenth application changes nothing. Incrementing a counter and charging a card are not. Naturally idempotent operations get exactly-once effect from at-least-once for free, with no dedup machinery.

Map the answers to the cheapest semantic that covers the requirement. At-most-once is cheapest to implement and most expensive to be wrong about. At-least-once is the workable default. Exactly-once effect requires inbox/outbox and atomic dedup, and is the right call for financial and contractual flows.

```mermaid
flowchart TD
    A[New message flow] --> B{Loss acceptable?}
    B -- yes, and duplicates worse than loss --> C[At-most-once<br/>fire and forget]
    B -- no --> D{Operation naturally idempotent<br/>or duplicates negligible?}
    D -- yes --> E[At-least-once<br/>retry until ack]
    D -- no: duplicates severe --> F[Exactly-once effect<br/>at-least-once + outbox/inbox dedup]
```

**Pick the cheapest semantic that covers the flow's real loss/duplicate consequences — pay the dedup complexity only where duplicates are severe.**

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
Fix: ask the broker's documentation what exactly-once means precisely. It almost always means "within our internal log, under normal operation, with this producer config enabled." It does not mean your consumer will not see duplicates after a crash and reconnect. Add inbox dedup regardless of the label.

**Pitfall 2: Confusing delivery with effect**
The tell: your on-call runbook says "check that the broker shows the message as delivered" as the final step in verifying a critical flow, with no step that checks the downstream service's actual state.
Fix: add an end-to-end verification step. Broker acknowledgment is a signal, not a proof. The proof is querying the system that performed the action and confirming the outcome is present.

**Pitfall 3: Outbox without dedup on the consumer**
The tell: you implemented the outbox on the producer and shipped without the inbox on the consumer, reasoning that the outbox already prevents loss.
Fix: the outbox prevents loss, not duplicates. The relay may publish, crash before marking sent, and publish again — the consumer sees two identical messages and processes both. Outbox and inbox are a pair. Implement both.

**Pitfall 4: Assuming ack means processed**
The tell: your producer waits for a broker acknowledgment and logs "payment confirmed." The broker acknowledged receipt; the payment service has not yet run.
Fix: rename your log line. "Payment message delivered to broker" is accurate; "payment confirmed" is not. Reserve *confirmed* for end-to-end verification. Naming discipline prevents category errors in incident response.

**Pitfall 5: Promising stronger guarantees than implemented**
The tell: your API documentation says "charges are applied exactly once." Your implementation does at-least-once delivery and relies on your payment provider's idempotency key — and you have not tested what happens when the provider's idempotency window expires (many providers expire keys after roughly a day).
Fix: document what you actually implement, not what you aspire to. If you rely on a third-party idempotency key, document its expiry and define behavior after expiry. "Charges are applied exactly once for retries within the provider's idempotency window; after that, duplicate charges may occur and will be refunded" is honest and operable.

**Pitfall 6: Ignoring the severity gap between duplicate-email and duplicate-charge**
The tell: your notification flow and your billing flow use the same at-least-once-without-dedup pattern because "consistent architecture is simpler."
Fix: a duplicate email costs a mildly confused user. A duplicate charge costs a dispute, a potential chargeback, and regulatory exposure. These flows do not share a risk profile and should not share a mechanism. Apply exactly-once effect selectively — pay the complexity cost only where the duplicate consequence justifies it.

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

## Check yourself

1. Sketch the Two Generals impossibility proof: why can no finite protocol achieve common knowledge over a lossy channel?
2. What are the three honest delivery semantics, and which one is impossible as a transport-layer guarantee?
3. A payment service charges a card, then crashes before persisting "charged = true" or acknowledging. The caller retries. What went wrong, and which two patterns (one producer-side, one consumer-side) prevent the double charge?
4. Why must the inbox write and the business action commit in the same database transaction?
5. Your broker's docs advertise "exactly-once delivery." What should you ask, and what should you build anyway?

<details><summary>Answers</summary>

1. Assume a finite protocol exists; it has a last message M. If M is unnecessary, drop it — contradiction with "last." If necessary, its sender cannot know whether M arrived, so sender and receiver can end in different states. Either way no finite sequence yields mutual certainty.
2. At-most-once (may lose, never duplicates), at-least-once (never loses, may duplicate), and exactly-once *effect* (at-least-once + consumer dedup). Exactly-once *delivery* at the transport layer is the impossible one.
3. The gap between "delivered" and "performed": the action happened but the ack was never sent, so the retry re-performed it. Producer side: outbox pattern (business change + message intent in one transaction, relay retries). Consumer side: inbox pattern (dedup table checked and written atomically with the action).
4. Atomicity rules out both bad states — "action done, key not recorded" (retry acts again) and "key recorded, action not done" (retry skips a never-performed action). Either alone breaks exactly-once effect.
5. Ask precisely what the label covers (usually: within the broker's own log, under specific producer config, not across consumer crash-and-reconnect). Build consumer-side inbox dedup regardless.

</details>

---

## Going deeper

**Read:**
- The original Two Generals Problem appears in Jim Gray's 1978 paper "Notes on Data Base Operating Systems." The section on commitment is short and worth reading in full. Gray later won the Turing Award; his framing of why distributed commit is hard has not been improved upon.
- The end-to-end argument was formalized by Saltzer, Reed, and Clark in "End-to-End Arguments in System Design" (1984). The abstract is three paragraphs. Read it.
- Pat Helland's "Life Beyond Distributed Transactions" discusses how real large-scale systems sidestep distributed commit entirely, using compensation and messaging instead.

**Practice:**
- Implement the outbox pattern in a toy system: a SQLite database with an orders table, an outbox table, and a background thread as the relay. Intentionally crash the relay mid-delivery and verify the message is resent. Then implement the inbox on the consumer side and verify the duplicate delivery does not cause a duplicate action.
- Take any system you currently work on and fill out the guarantees statement template for its two most financially significant flows. The act of writing the "guarantee explicitly NOT made" field will surface at least one assumption your team has never articulated.

**Bridge to rung 6:**
You can now build systems that produce exactly-once effect even when messages duplicate and arrive in unpredictable order. But a new problem hides inside "unpredictable order": if two messages arrive in different orders at different replicas and you resolve the conflict by trusting wall-clock timestamps, you will silently discard writes. Wall clocks drift and can jump backward; two events on different machines with timestamps a millisecond apart may have occurred in the opposite order — and you have no way to tell. Rung 6 is about ordering events without physical time: the happened-before relation, Lamport clocks, and vector clocks give you causality you can reason about without trusting any machine's clock.

---

## TL;DR

- The Two Generals Problem proves guaranteed common knowledge is impossible over a lossy channel — the last message's sender is always uncertain, no matter how many rounds you add.
- Distributed atomic commit is an instance of this impossibility; hence 2PC's coordinator-failure mode, and why real systems use sagas and compensation.
- Three honest semantics: **at-most-once** (may lose, never duplicates), **at-least-once** (never loses, may duplicate), **exactly-once effect** (at-least-once + idempotent dedup at the consumer).
- "Exactly-once delivery" at the transport layer does not exist; every honest use of the label means exactly-once effect.
- A broker ack means *delivered to a hop*, never *action performed* — the end-to-end argument says only the endpoints can verify effect.
- Outbox (producer: business change + message intent in one transaction, relay retries) pairs with inbox (consumer: atomic dedup-check + action) — implement both or neither works.
- Choose per flow by asking: cost of loss? cost of duplicate? naturally idempotent? Then pick the cheapest semantic that covers it.
- Every guarantee statement must name what is explicitly NOT guaranteed — that field is what your team reads at 2 AM.
- For severe/catastrophic flows, add an end-to-end check: query downstream state; never trust the ack as proof.
