# Events vs Commands

> An event is a fact about the past; a command is an order about the future — and that one distinction decides how many listeners a message can safely have.

**Tier:** 1/10 - Facts vs Orders | **Lesson handle:** `events-vs-commands`

## Intuition

Picture two very different pieces of paper crossing your desk.

The first is a receipt. It says "Order #4821 was placed at 3:04pm, for $58.20, shipping to a Denver address." Nobody wrote that receipt *to* you. It just describes something that already happened, and it landed on your desk because you're one of several people who might care — maybe you're in fulfillment, maybe you're in fraud review, maybe you're in the loyalty-points team. The receipt doesn't know or care who reads it. It would be exactly as true if nobody ever read it. If you're out sick today, the receipt just sits there; nothing breaks. If three more people start caring about receipts next quarter, you clip a copy for them too — the receipt writer never finds out and never needs to.

The second piece of paper is a purchase order sent to a specific supplier: "Ship 200 units of SKU-119 to warehouse B by Friday." This one is not a description of the past — it's an instruction aimed at exactly one recipient, demanding exactly one outcome. If the supplier is out of business, someone has to notice and act — the order can't just evaporate into "well, somebody will probably handle it." If two suppliers both receive the same purchase order and both ship 200 units, that's not redundancy, that's a bug — you now have 400 units and a very confused warehouse.

That's the whole distinction underneath this lesson. An **event** is the receipt: a fact about something that already happened, broadcast to whoever finds it relevant, with zero expectation placed on any particular reader. A **command** is the purchase order: an instruction aimed at one specific owner, who is expected to either do the thing or explicitly fail trying.

Every event-driven system you will ever look at is, underneath the Kafka topics and the queue names and the schema registries, made of these two kinds of paper. Get this distinction wrong at design time — treat a command like an event, or an event like a command — and you build a system that's subtly broken in ways that don't show up until production traffic finds the crack. This is rung 1 because literally everything above it — logs, delivery guarantees, idempotency, sagas — is really just "how do we move facts and orders around reliably." You have to know which one you're holding before any of that machinery makes sense.

## What's actually happening

### The three message shapes, precisely

Event-driven systems move information around using **messages** — the generic term for "a chunk of data sent from one part of a system to another without a direct function call." Within that broad category, there are three shapes worth telling apart, because they carry different obligations.

**A command** names an action and targets a specific handler. It is phrased like an imperative verb: `PlaceOrder`, `ChargeCard`, `CancelSubscription`, `SendWelcomeEmail`. A command has exactly one intended recipient — the service that owns the capability to do the thing. The sender expects the action to actually happen, or to be told clearly that it didn't. A command can be rejected: `ChargeCard` can come back with "insufficient funds" or "card declined." That rejection is meaningful and the sender needs to know about it, because the sender was depending on the outcome.

**A query** asks for information without changing anything: `GetOrderStatus`, `GetUserProfile`. Queries are the odd one out for this lesson — they're synchronous by nature, targeted at one owner like commands, but they carry no side effect. We mention them mainly to rule them out: this lesson, and the whole event-driven ladder above it, is not about queries. Queries belong in the request/response world (see the REST and API-design guides). We're drawing a border, not building a wall.

**An event** names something that already happened, phrased in the past tense: `OrderPlaced`, `PaymentFailed`, `UserSignedUp`, `SubscriptionCancelled`. An event has zero specific intended recipient. It is broadcast into the world, and whoever is listening — zero listeners, one listener, or fifty listeners — gets a copy. The event cannot be rejected, because it isn't a request. It already happened. There is nothing to negotiate. A consumer of `OrderPlaced` can decide not to act on it, or to act on it differently, but it cannot tell the order service "no, that order wasn't placed." The fact is settled.

That grammatical tell — imperative verb versus past-tense verb — is not a style nitpick. It is the whole design decision compressed into a naming convention, and it's the fastest sanity check you have. If you find yourself naming something `ProcessPayment` and routing it to five different consumers who each react differently, stop: you've built a command with the topology of an event, and you're about to discover why that's a problem.

### Why the number of listeners is not incidental

The deep reason this distinction matters is about **coupling** — specifically, what each message shape implies about how many things can safely depend on it, and how.

A command creates a strong, explicit contract with its one recipient. The sender of `ChargeCard` knows exactly who's going to handle it (the payments service), knows what success and failure look like, and is architecturally *entitled* to know the outcome, because the sender's own logic can't proceed correctly without it. This is a tight coupling, but it's an honest one — it's coupling that reflects a real dependency. You cannot place an order without knowing whether the card was charged. Pretending otherwise doesn't remove the dependency; it just hides it and makes the failure mode worse (we'll come back to this).

An event creates a deliberately weak, implicit contract with an unbounded number of listeners. The order service that publishes `OrderPlaced` does not know, and must not need to know, who's listening. Today it might be the fulfillment service and the analytics pipeline. Next quarter someone adds a fraud-detection consumer and a loyalty-points consumer. The order service's code does not change. This is the entire value proposition of events: **producers and consumers can be added, removed, and evolved independently**, because the producer made no promise to any specific consumer — it just told the truth about what happened and walked away.

This is why the cardinality question — "how many things are allowed to receive this?" — is the single fastest diagnostic for whether you're looking at an event or a command. A message with exactly one correct recipient, where "nobody handled it" is a bug, is a command no matter what you named it. A message where "zero, one, or a hundred things react to it" is all equally fine is an event no matter what you named it.

### The pattern with a name: event notification

The simplest, most common way of using events is called **event notification**. The producer publishes a small event — often little more than "this thing happened, here's its ID" — and interested consumers, upon receiving it, go fetch whatever additional detail they need (often by calling back to the producer's API, or a query service). `OrderPlaced { order_id: 4821 }` is event notification: it tells you a fact and a pointer, not the whole order.

Event notification is rung 1's home base because it's the shape that most clearly demonstrates decoupling with the least additional machinery. You don't need to think yet about whether consumers should get a fat payload with everything they need (that's **event-carried state transfer**, rung 9) or whether the event log itself should become the system of record (that's **event sourcing**, also rung 9). At rung 1, just notice: a thin fact, broadcast, consumed by however many parties care, each fetching more detail if and when they need it.

### The one-owner rule for commands, and why breaking it hurts

Because a command has exactly one correct recipient, a system with two services both listening for the same command and both attempting to execute it is not "extra resilient" — it's a bug waiting to fire. Picture `ChargeCard` delivered to two payment workers because someone wired up two consumers "for redundancy." The customer gets charged twice. This is not a hypothetical; it's the single most common failure pattern in systems that don't respect the one-owner rule, and it's exactly why later rungs spend so much energy on idempotency and exactly-once semantics — those are the tools that make *retrying* a command safe, not the tools that make *duplicating* a command's ownership safe. Ownership is a design decision made at rung 1; retries are a delivery-mechanics problem solved much further up the ladder.

### The failure-visibility asymmetry

Here is the part that trips people up in practice: commands and events fail differently, and that difference isn't a technical detail — it changes who is responsible for noticing.

When a command fails — the recipient is down, or rejects it — the sender is, by definition, waiting to find out. `PlaceOrder` calls `ChargeCard`; if `ChargeCard` can't be reached, `PlaceOrder` finds out synchronously (or via a well-defined async response) and can decide what to do: retry, fail the whole order, alert a human. The failure is visible exactly where it needs to be, because the sender had a real stake in the outcome.

When an event has no listeners — or all its listeners crash silently — *nobody automatically finds out*. The producer published `OrderPlaced` and moved on; it was never watching for a response, because events don't have responses. If the fraud-detection consumer has been down for three days and silently missing every `OrderPlaced` event, the order service has no idea, the fraud team has no idea until someone notices fraud losses climbing, and there is no natural moment in the code where this failure surfaces. This isn't a flaw in events — it's the direct, unavoidable cost of the decoupling that makes events valuable in the first place. You bought "producer doesn't need to know who's listening" and you paid for it with "producer can't tell you if listening stopped."

This is why production event-driven systems build deliberate monitoring — consumer lag, dead-letter queue depth, alerting on stalled consumer groups — as a first-class concern rather than an afterthought. You will meet the concrete mechanics of this in rung 7 (poison pills, retries, DLQs). For now, the important thing is to feel the asymmetry: a broken command screams. A broken event listener whispers, or says nothing at all.

```mermaid
flowchart TD
    subgraph Command["Command: ChargeCard"]
        direction LR
        C1[Order Service] -->|"exactly one target,\nexpects an outcome"| C2[Payment Service]
        C2 -->|success or explicit failure| C1
    end
    subgraph Event["Event: OrderPlaced"]
        direction LR
        E1[Order Service] -->|broadcast, no reply expected| E2[Fulfillment]
        E1 --> E3[Fraud Detection]
        E1 --> E4[Analytics]
        E1 -.->|could be zero listeners| E5["(nobody, and that's fine)"]
    end
```
**One correct owner and an expected answer versus any number of listeners and no answer at all.**

### Coupling is not eliminated, it's relocated

A tempting but wrong conclusion from all this is "events have no coupling." They do — it just moves from the *call site* to the *schema*. A consumer of `OrderPlaced` is coupled to the shape of that event: its field names, its types, what "placed" is guaranteed to mean. Change the event's shape and every consumer, seen or unseen, can break — and because the producer doesn't know who's listening, it can't even warn them. This is the seed of rung 10 (schema evolution): once you publish an event, you've published a contract to an audience you can't see and can't coordinate with. Event-driven design trades *temporal* coupling (must be alive right now) and *ownership* coupling (must know exactly who to call) for *schema* coupling (must not silently change the shape of the truth you're broadcasting). That's usually a good trade. It is never a free one.

> **Common misconception:** "Events are just async commands — pick whichever transport is convenient and the choice doesn't matter." It matters enormously, because the *shape of the guarantee* is different, not just the *timing*. A command implies "someone owns making this happen, and I need to know if it didn't." An event implies "this is now true, react to it however many of you want, or don't." Sending a command over a broadcast topic (many workers race to grab and execute the same charge) or treating an event like a command (blocking on exactly one consumer's acknowledgment before you consider the fact "true") both produce systems that fail in ways their authors didn't predict, because the code no longer matches the guarantee it's implicitly making.

## The workflow (copy this)

Use this checklist any time you're about to introduce a new message into a system — before you pick a topic name, a queue, or a transport.

1. **Write the message name as a sentence.** Does it read as an imperative ("charge the card," "send the email") or as something that already happened ("the card was charged," "the order was placed")? If you have to force it into past tense, it's probably a command wearing a disguise.

2. **Ask: how many correct recipients does this have?** Exactly one, whose non-response is a bug? That's a command. Zero-to-many, all equally valid? That's an event.

3. **Ask: does the sender need to know the outcome to proceed?** If the sender's own next step depends on success/failure of this specific message, it's a command (or the sender needs to redesign so it doesn't depend on it). If the sender is done the moment it's published, it's an event.

4. **Ask: can this message be legitimately rejected?** "Insufficient funds," "invalid input," "not authorized" are rejections a command can carry back. An event cannot be rejected — it's already true. If you're tempted to give your "event" a rejection response, you've actually got a command.

5. **Name the owner (for commands) or the audience (for events).** For a command, write down the one service that owns this capability. For an event, don't try to enumerate consumers — that's the point — but do write down who's *expected* to eventually consume it, for your own sanity and for monitoring purposes later.

6. **Decide who watches for silence.** For a command, the sender already watches (it's waiting for a response). For an event, explicitly assign ownership of "what if nobody processes this" — even if the honest answer today is "nobody, we'll add monitoring later." Write that down rather than leaving it implicit.

## Produce the artifact

Take three real (or realistic) interactions from a system you know, and classify each one using the table below. This is deliberately small — the goal is to build the reflex, not write an essay.

```
| Message name          | Verb tense | # correct recipients | Sender needs outcome? | Can be rejected? | Verdict (event/command) |
|------------------------|-----------|-----------------------|------------------------|-------------------|--------------------------|
| e.g. SendInvoiceEmail  | imperative| exactly one (Email Svc)| yes (must know sent)  | yes (bad address) | Command                  |
| e.g. InvoiceEmailSent  | past      | zero-to-many           | no                     | no                | Event                    |
|                        |           |                       |                        |                   |                          |
|                        |           |                       |                        |                   |                          |
|                        |           |                       |                        |                   |                          |
```

For each row you classify as a **command**, name its one owner and what a rejection looks like. For each row you classify as an **event**, name at least one real or plausible consumer, and write one sentence on who would notice if that consumer silently stopped processing it.

If you get stuck on a message that seems to have both properties — a specific intended action *and* multiple parties who want to know about it — that's not a bug in the exercise. It's a sign the interaction is actually two messages wearing one name: a command to the owner, plus an event announcing that the owner did it. `PlaceOrder` (command, to Order Service) followed by `OrderPlaced` (event, to everyone) is the standard resolution, and you'll see this exact split constantly once you start looking for it.

## Pitfalls

**Pitfall 1: Naming a command like an event to make it feel "more decoupled"**
The tell: Something called `PaymentProcessed` is actually published *before* anything has processed payment, and exactly one consumer is expected to pick it up and do the charging. Renaming a command to past tense doesn't change its topology — it just hides, from the next engineer reading the code, that there's a single point of failure and an unaddressed "what if nobody's listening" gap.
Fix: Name it for what it is — `ProcessPayment`, a command — and route it explicitly to its one owner with a real response path.

**Pitfall 2: Multiple consumers racing to execute the same command**
The tell: Two instances of a worker both subscribe to the same command topic "for redundancy" or "for scale," and both attempt the action — the customer gets charged twice, the email gets sent twice.
Fix: Commands need exactly one *logical* owner even if that owner is horizontally scaled. Scaling out a command handler means multiple workers competing for the *same* stream of work (each command handled once, by whichever worker grabs it) — not multiple independent consumer groups each getting their own full copy. This is a load-balancing shape, not a broadcast shape; the queue vs. log distinction in rung 2 is exactly about this.

**Pitfall 3: Treating an event's "delivery" as proof the fact is now safely acted on**
The tell: The order service publishes `OrderPlaced` and the team considers the fulfillment step "handled" because the event was published successfully. Three weeks later someone discovers a batch of orders were never fulfilled because the fulfillment consumer had a silent bug.
Fix: Publishing an event only proves the fact was announced, not that anyone acted on it. If a downstream action absolutely must happen, either make it a command with a real owner and response path, or build explicit monitoring (consumer lag, DLQ depth — rung 7) so silence is visible instead of invisible.

**Pitfall 4: Making a command block on every downstream listener as if it were an event**
The tell: `PlaceOrder`'s handler is written to wait for the fraud check, the loyalty-points update, and the analytics pipeline to all confirm before it returns — because "we want to be sure everything happened." Now a slow analytics consumer makes checkout slow, and an analytics outage makes checkout fail.
Fix: Only genuine command dependencies (the ones the sender's own logic actually needs to proceed) belong in a synchronous, blocking chain. Everything else — the things that merely *want to know* — should be listening to an event, asynchronously, on its own schedule, with its own failure handling that doesn't touch checkout.

**Pitfall 5: Assuming an event can be "un-sent" or corrected by publishing a rejection**
The tell: A team publishes `OrderPlaced`, later discovers the order was invalid, and tries to publish some kind of `OrderPlacedRejected` or mutates the original event's meaning after the fact, expecting consumers to reconcile.
Fix: Events are immutable facts about the past — you cannot retroactively make something not have happened. Model correction as a *new* fact: `OrderCancelled` or `OrderInvalidated`, published after the original, which consumers fold in on top of what they already know. This is the same discipline that makes event sourcing (rung 9) coherent — the log only grows, it never rewrites.

## Terms used

- **Message**: The generic term for a unit of data sent asynchronously between parts of a system, without a direct function call. Events and commands are both messages; they differ in intent and topology.

- **Event**: A message describing a fact that has already happened, named in the past tense, with zero, one, or many valid consumers. Cannot be rejected — the fact is settled by the time it's published.

- **Command**: A message instructing a specific, single owner to perform an action, named in the imperative. Has exactly one correct recipient. Can be legitimately rejected, and the sender is expected to learn the outcome.

- **Query**: A request for information with no side effect, targeted at one owner, synchronous by nature. Mentioned here to distinguish it from both events and commands — it belongs to the request/response world, not the async messaging world this ladder covers.

- **Producer**: The component that creates and publishes a message (event or command) into the system.

- **Consumer**: The component that receives and acts on a message. For commands, there is exactly one intended consumer; for events, there can be any number.

- **Event notification**: The pattern of publishing a thin event — often just an identifier and a small amount of context — and letting interested consumers fetch further detail on their own if they need it. The starting pattern for event-driven systems; contrasted with event-carried state transfer and event sourcing at rung 9.

- **Coupling**: The degree to which one part of a system depends on the specifics of another. This lesson distinguishes temporal coupling (must be available at the same instant — mostly a command/synchronous-call concern), ownership coupling (must know exactly who to address — a command property), and schema coupling (must agree on the shape of the data — a property both events and commands have, but which events can't renegotiate after the fact since there's no single consumer to negotiate with).

## Going deeper

Kleppmann's *Designing Data-Intensive Applications*, chapter 11 ("Stream Processing"), opens with exactly this distinction before getting into log mechanics — it's worth reading the first few pages of that chapter alongside this lesson, because Kleppmann frames events as the natural unit of "something happened" in a way that will make rung 2's log mechanics click faster. Richardson's *Microservices Patterns* covers the command side in more depth when discussing service-to-service communication styles, including where synchronous commands and asynchronous events sit relative to each other in a typical microservices topology — useful once you're ready to see this rung applied to a real service boundary.

As you move to rung 2, hold onto one open question: once you've decided something is an event, *where does it live* while it waits to be consumed — and what does it mean for a consumer to "come back later" and read events that happened while it was offline? That's the log.

## Check yourself

1. A teammate proposes publishing `ValidateShippingAddress` to a topic where three different services can subscribe, and whichever one responds first wins. What's wrong with this design, in terms of the event/command distinction?

<details><summary>Answer</summary>
This is a command (validating a shipping address is a specific action with an expected outcome the sender needs) wired up with event topology (multiple potential responders, race-to-respond). A command needs exactly one owner with a defined response path — racing three services to validate the same address is nondeterministic, wastes work, and makes "who's authoritative" ambiguous. It should be a direct command to one address-validation service, not a broadcast.
</details>

2. Why can't an event be "rejected" the way a command can?

<details><summary>Answer</summary>
An event describes something that has already happened — it's a fact about the past, not a request for permission. There's nothing left to negotiate by the time it's published. A consumer can choose not to act on an event, or to disagree with how it will react to it, but it cannot tell the producer "that didn't happen." Contrast with a command, which is a request for a future action that genuinely might not succeed (insufficient funds, invalid input) — that failure is meaningful information the sender needs.
</details>

3. Two services both react to `OrderPlaced` by attempting to charge the customer's card. Is this a violation of the one-owner rule for events, for commands, or is it fine because events can have many listeners?

<details><summary>Answer</summary>
This is a design bug, but not because events can't have many listeners — they can, and should. The bug is that "charge the card" is a command-shaped action (exactly one correct owner, must not happen twice) that got attached to an event as if any listener reacting was fine. The fix isn't to restrict who can listen to `OrderPlaced` — it's to make sure only one service (the payment service) treats hearing that event as its cue to issue the `ChargeCard` command, and that command itself has a single owner.
</details>

4. Why is "the producer doesn't know who's listening" both the main benefit of events and the source of one of their biggest operational risks?

<details><summary>Answer</summary>
It's the benefit because it's what allows consumers to be added, removed, and evolved without ever touching the producer's code — true decoupling. It's the risk because it means the producer has no natural way to detect when a listener silently stops working; nobody is "waiting for a response" the way a command sender is, so a dead or broken consumer can go unnoticed until someone observes the downstream symptom (missing fulfillments, missing fraud checks) rather than the direct cause.
</details>

5. A new engineer says: "Async and event-driven are the same thing — a command sent over a queue instead of an HTTP call is basically an event." What's the flaw in that statement?

<details><summary>Answer</summary>
Transport (sync HTTP vs. async queue) and message semantics (command vs. event) are independent axes. You can send a command asynchronously (queue up `ChargeCard`, still exactly one owner, still expects a definite outcome the sender eventually needs to learn) without it becoming an event. What makes something an event is the fact/broadcast/no-rejection shape, not the wire it travels over. Conflating the two leads to designing async commands as if "fire and forget, whoever picks it up is fine" were acceptable — which reproduces Pitfall 2's double-charge bug.
</details>

## TL;DR

An **event** is a fact about the past — past-tense name, broadcast to zero-to-many listeners, immutable, and un-rejectable, because it's already true. A **command** is an order about the future — imperative name, aimed at exactly one owner, and capable of failing in a way the sender needs to know about. The fastest diagnostic is grammar (past tense vs. imperative) backed by two questions: how many correct recipients does this have, and does the sender need the outcome to proceed? Get the shape right at design time — don't let a command masquerade as an event to feel "more decoupled," and don't let an event get treated like it has a guaranteed, single responder. Everything from here up the ladder — the log a message lives in, delivery guarantees, idempotency, sagas — is machinery for moving these two shapes around correctly, so the shape has to be right first.
