Event Driven Architecture. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/high-level-lesson.md)
5. [Events Vs Commands](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L01-events-vs-commands.md)
6. [The Log Kafka Mechanics](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L02-the-log-kafka-mechanics.md)
7. [Delivery Guarantees](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L03-delivery-guarantees.md)
8. [Idempotent Consumer](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L04-idempotent-consumer.md)
9. [Outbox And Cdc](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L05-outbox-and-cdc.md)
10. [Ordering Limits](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L06-ordering-limits.md)
11. [Poison Pills And Dlqs](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L07-poison-pills-and-dlqs.md)
12. [Sagas And Compensation](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L08-sagas-and-compensation.md)
13. [Event Sourcing Vs State Transfer](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L09-event-sourcing-vs-state-transfer.md)
14. [Schema Evolution And Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/lessons/L10-schema-evolution-and-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/event-driven-architecture/dictionary.md)


Part 1. Index.

Event Driven Architecture, The Route Up.
Ten rungs from "what is an event" to architect level judgment about async correctness.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

Event Driven Architecture, Rate Yourself 1 10.
Read each level top to bottom. Your level is the highest one where every descriptor is true without looking anything up. Be honest, the ladder only works if you start on the right rung. This guide covers the correctness side of async (the message queues guide covers transport).

Level 1, Facts vs Orders.
You can explain the difference between an event ("OrderPlaced", a fact about the past) and a command ("PlaceOrder", a request to do something) without conflating them.
You can say in one sentence why a service emitting events is more loosely coupled than a service calling another service's API.
You can name one real system you've touched that publishes or consumes messages, even if you've never written a producer or consumer yourself.

Level 2, The Log.
You can sketch a Kafka style topic as an append only log split into partitions, and explain what an offset is.
You can explain what a consumer group is and what happens when you add a second consumer to a group on a 4 partition topic.
You can say what log compaction keeps and what it throws away, and why a compacted topic is not a full history.

Level 3, Delivery Truths.
You can define at most once, at least once, and exactly once delivery, and state which one real systems actually give you end to end (at least once) and why.
You can explain why "exactly once" marketing claims usually mean "effectively once processing inside one system's boundary," not exactly once delivery across systems.
You can walk through the specific failure (consumer crashes after processing but before committing its offset) that makes duplicates unavoidable.

Level 4, The Idempotent Consumer.
You can design a consumer that survives redelivery: you can explain idempotency keys, where they come from, and where the dedup record must be stored relative to the side effect.
You can spot non idempotent handlers on sight ("increment balance", "send email", "append row") and say how you'd make each safe.
You know why storing "processed message IDs" in a separate store from the business write reintroduces the very race you were fixing.

Level 5, Atomic Handoff.
You can explain the dual write problem (write to DB and publish to broker, one can fail) and why "publish inside the transaction" or "publish then write" both break.
You can describe the transactional outbox pattern end to end: outbox table, same transaction insert, relay, at least once publish.
You can explain qualitatively how CDC tools like Debezium tail the database's write ahead log to turn committed rows into events, and when you'd pick CDC over a polling relay.

Level 6, Order and Its Limits.
You can state exactly what ordering Kafka guarantees (within a partition, per producer) and everything it does not (across partitions, across topics, across retries with multiple in flight batches).
You can choose a partition key for a real domain (per order, per customer) and explain the hot partition and repartitioning consequences of that choice.
You can describe at least one strategy for a consumer that receives events out of order (version numbers, buffering, designing events to commute).

Level 7, Failure Lanes.
You can explain what a poison pill is and why naive retry on one halts an entire partition (head of line blocking).
You can design a retry policy with backoff and a dead letter queue, and say what metadata a DLQ'd message must carry to be diagnosable and replayable.
You have an answer for "what happens to ordering when one message goes to the DLQ and its successors don't?", and you know it's a trade, not a free fix.

Level 8, Sagas.
You can explain why 2PC across services is a dead end and how a saga replaces one distributed transaction with a sequence of local transactions plus compensations.
You can design both a choreographed saga (events, no coordinator) and an orchestrated saga (central state machine) for the same flow, and argue when each wins.
You can explain why compensation is not rollback (the email was sent; you can only send a correction) and identify the steps in a flow that cannot be compensated.

Level 9, Two Ways to Share State.
You can contrast event carried state transfer (fat events, consumers keep local replicas) with event notification (thin events, consumers call back) and with event sourcing (the event log is the source of truth), and place a real system in the right bucket.
You can explain projections/read models and what replaying an event sourced aggregate actually involves, including why snapshots exist.
You can articulate the real costs of event sourcing (schema evolution over an immutable log, replay time, querying) well enough to have talked someone out of it at least once, or know you could.

Level 10, Contracts and Judgment.
You can run schema evolution for events in production: backward vs forward compatibility, what a schema registry enforces, and which changes are safe when consumers deploy before or after producers.
You can review a proposed event driven design and find the dual writes, the non idempotent consumers, the ordering assumptions that break under rebalancing, and the saga steps with no compensation, from the diagram, before any code exists.
You can argue against event driven architecture for a given problem, you know when a synchronous call or a shared database is the simpler, more correct choice, and you can defend that to a room that wants Kafka.


Part 3. Concepts.

Event Driven Architecture, The Route Up.
Ten rungs from "what is an event" to architect level judgment about async correctness. Transport (brokers, protocols, throughput) lives in the message queues guide; this ladder is about staying correct when everything is asynchronous, retried, and out of order. Canon: Kleppmann, Designing Data Intensive Applications ch. 11; Richardson, Microservices Patterns.

Each rung assumes only the rungs below it. Read the lesson, produce the artifact, self check against the rubric, then climb.

Rung 1, Facts vs Orders.

Cluster: what event driven architecture is; events vs commands vs queries; messages as the unit of communication; event notification as the entry level pattern; coupling, why "I announce what happened" decouples differently than "I tell you what to do"; producers, consumers, brokers at the vocabulary level.

Handle: An event is a fact about the past; a command is an order about the future. Facts can have any number of listeners, orders need exactly one owner.

Lesson: L01, Events vs Commands

Rung 2, The Log.

Cluster: Kafka style log mechanics as the substrate everything else stands on: topics as append only logs; partitions; offsets; consumer groups and rebalancing; committed offsets vs current position; retention vs log compaction and tombstones; why a log is not a queue (reading doesn't delete).

Handle: A topic is a book that only grows: partitions are chapters, offsets are page numbers, and each consumer group keeps its own bookmark.

Lesson: L02, The Log: Kafka Mechanics

Rung 3, Delivery Truths.

Cluster: at most once, at least once, exactly once as delivery semantics; the crash between process and ack window that makes duplicates inevitable; why exactly once delivery across independent systems is a myth; what "exactly once" actually means in Kafka's transactions (effectively once within the Kafka to Kafka boundary); the honest contract: at least once delivery + idempotent processing = effectively once outcomes.

Handle: You can't have exactly once delivery; you can only fake it, with at least once delivery plus a consumer that doesn't care about duplicates.

Lesson: L03, Delivery Guarantees and the Exactly Once Myth

Rung 4, The Idempotent Consumer.

Cluster: idempotency as a property of the handler, not the transport; natural idempotency (set to value) vs manufactured idempotency (dedup); idempotency keys, who mints them, what scope they cover; the processed messages table and why the dedup check and the business write must commit in the same local transaction; TTLs on dedup state; idempotency at the edges (payment APIs, email).

Handle: Design every consumer so being told the same fact twice changes nothing, the second delivery should bounce off.

Lesson: L04, Idempotency Keys and the Idempotent Consumer

Rung 5, Atomic Handoff.

Cluster: the dual write problem, updating your database and publishing an event are two systems, and no ordering of the two is safe; the transactional outbox pattern (outbox table written in the same local transaction, relay publishes later, at least once by design); polling relay vs log tailing; CDC qualitatively, Debezium style tools reading the database's write ahead log so committed changes become the event stream; outbox vs raw table level CDC as the contract.

Handle: Never write to two systems and hope. Write once, to your database, and let something reliable copy the fact out afterward.

Lesson: L05, The Transactional Outbox and CDC

Rung 6, Order and Its Limits.

Cluster: what ordering is actually guaranteed (within one partition) and what is not (across partitions, topics, or after DLQ detours); partition keys as the ordering lever, same key, same partition, same order; choosing keys for real domains and the hot partition tax; what rebalancing and repartitioning do to your assumptions; consumers that tolerate disorder: version/sequence numbers, last write wins on versions, buffering, commutative event design.

Handle: Ordering is a per key promise, not a global one, pick the key that carries the ordering your domain actually needs, and design consumers to shrug at everything else.

Lesson: L06, Ordering Guarantees and Their Limits

Rung 7, Failure Lanes.

Cluster: poison pills, messages that fail deterministically forever; head of line blocking when a partition retries one message in place; retry taxonomy (transient vs permanent failures, in place retry vs retry topics with backoff); dead letter queues, what metadata a dead lettered message must carry (source, offset, error, attempt count) to be diagnosed and replayed; the ordering cost of sidelining one message while its successors proceed; alerting on DLQ depth.

Handle: Give every message two exits: the happy path and a well lit failure lane. A message with nowhere to fail to will block everyone behind it.

Lesson: L07, Poison Pills, Retries, and DLQs

Rung 8, Sagas.

Cluster: why distributed transactions (2PC) don't survive contact with services; sagas, a sequence of local transactions, each publishing the trigger for the next; compensating transactions and why compensation is a new forward action, not a rollback; choreography (each service reacts to events, no coordinator) vs orchestration (a central state machine issues commands) and the trade, coupling and visibility vs single point complexity; pivot steps and non compensatable actions; countermeasures for saga anomalies (semantic locks, commutative updates, re reads).

Handle: A saga trades one big transaction for a chain of small ones plus an apology plan, and you must write the apologies before you ship the chain.

Lesson: L08, Sagas: Choreography, Orchestration, Compensation

Rung 9, Two Ways to Share State.

Cluster: the spectrum of "how consumers learn state": event notification (thin event, call back for details) vs event carried state transfer (fat event, consumers keep local replicas) vs event sourcing (the log is the truth; current state is a fold over events); projections and read models; replay, snapshots, and aggregate rehydration; eventual consistency of replicas; the honest costs of event sourcing, evolving an immutable history, replay time, ad hoc queries, and why most systems want state transfer, not sourcing.

Handle: Notification says "something happened, come look"; state transfer says "here's everything you need"; event sourcing says "the happenings ARE the database." Each step buys autonomy and pays in consistency.

Lesson: L09, Event Sourcing vs Event Carried State Transfer

Rung 10, Contracts and Judgment.

Cluster: events as published contracts; schema evolution, backward vs forward vs full compatibility, and which changes are safe when consumers deploy before or after producers; schema registries as the enforcement point; expand migrate contract for events; versioning strategies (new fields with defaults, upcasting, new topic versions); reviewing an event driven design for the classic defects (hidden dual writes, non idempotent handlers, cross partition ordering assumptions, compensation gaps); and the architect's veto, recognizing when synchronous calls or a shared database are the simpler correct answer.

Handle: An event schema is an API you published to consumers you can't see and can't redeploy, evolve it like a public contract, and reach for events only when the decoupling is worth that contract.

Lesson: L10, Schema Evolution and Architect Judgment


Part 4. High Level Lesson.

Event Driven Architecture, The Whole Ladder, Out Loud.

This is a self contained, ten part mini course you can listen to end to end, every rung of the event driven architecture ladder, distilled into voice friendly explanation, one running numeric example, and a quick self quiz per part. You don't need any other file open while you listen. Canon underneath all of it: Kleppmann's Designing Data Intensive Applications, chapter 11, and Richardson's Microservices Patterns.

The whole course leans on one running story so the numbers build on each other instead of resetting every part: a payments platform that takes an order, charges a card, updates a ledger, and tells inventory, shipping, and fraud about it, all asynchronously. By Part 10 you'll have watched that one system get built correctly, rung by rung, and you'll know exactly which mistakes each rung exists to prevent.

How to listen to this: top to bottom, once, in order, each part assumes you already have the vocabulary from the ones before it. After that, use it as a reference: ask to go deeper on any part, or to be quizzed cold on a random one.

The Ten Rungs, At a Glance.

Part 1, Facts vs Orders.

Handle: An event is a fact about the past; a command is an order about the future. Facts can have any number of listeners, orders need exactly one owner.

Here's the mechanism, said the way you'd say it out loud to a teammate. Every message flying around an event driven system is one of two shapes, and the shape tells you everything about how many things are allowed to depend on it. A command is a purchase order, "charge this card for $84.50", aimed at exactly one recipient, phrased as an imperative, and the sender genuinely needs to know whether it worked, because their own next step depends on the answer. An event is a receipt, "this card was charged $84.50 at 3:04pm", phrased in the past tense, broadcast to whoever happens to be listening, and utterly indifferent to whether zero, one, or fifty things react to it. You can't reject a receipt. The fact already happened.

The fastest sanity check you have is grammar plus a headcount. Say the message name as a sentence: does it read like an order, or like something that already occurred? Then ask how many correct recipients it has, exactly one whose silence is a bug, or zero to many where any number is fine. Get those two answers and you know which shape you're holding, no matter what the topic is actually named.

Why this matters more than it sounds like it should: coupling doesn't disappear when you go async, it relocates. A command creates an honest, tight coupling with its one owner, you know exactly who's handling it and you're entitled to know the outcome. An event creates a deliberately loose coupling with an audience the producer can't see and doesn't need to. That's the entire value of events, new consumers show up next quarter and the producer's code never changes. But it comes with a nasty asymmetry: a broken command screams (the sender is waiting, it notices immediately), while a broken event listener whispers or says nothing at all. If your fraud detection consumer has been silently dead for three days, nobody finds out from the event side, they find out when fraud losses show up on a dashboard weeks later. That asymmetry is why production event driven systems treat consumer lag monitoring as load bearing, not optional polish, you'll meet the concrete mechanics of that in Part 7.

Worked example. Our payments platform has two messages crossing the wire when a customer checks out. First, sent from the order service to exactly one place, the payment service, which either charges the card and returns success, or returns "insufficient funds" and the order service has to react right then. That's a command: one owner, an outcome the sender needs. Second, once the charge succeeds, broadcast, and today it's picked up by three totally independent listeners: the ledger service records it, the fulfillment service starts packing the order, and the fraud scoring service adds it to that customer's rolling spend total. None of those three know about each other, none of them are required to respond, and the payment service that published the event has no idea how many are listening, nor should it. If a fourth team adds an analytics consumer next quarter, the payment service's code doesn't change at all.

Self quiz.
A teammate wants to publish ValidatePaymentMethod to a topic where three services can all respond, first one wins. What's wrong with that, in event/command terms?
Why can a command be rejected but an event can never be?
Two independent services both react to PaymentCaptured by trying to update the customer's loyalty points balance, and now points get double counted. Is the fix "events shouldn't have multiple listeners," or something else?

Answers
Validating a payment method is a specific action with an outcome the sender needs, that's command shaped work, wired up with event shaped topology (multiple racing responders). It should be one command to one owning validation service with a real response path, not a broadcast race.
A command asks for a future action that genuinely might not succeed, "insufficient funds" is meaningful information the sender needs. An event describes something already settled; there's nothing left to negotiate by the time it's published, so "rejecting" it makes no sense.
Something else, events having many listeners is fine and is the whole point. The bug is that "update the loyalty balance" is itself a command shaped, must happen exactly once action that got treated as if any listener reacting was harmless. The fix is to make exactly one service own "apply loyalty points for this payment," triggered by the event, not to restrict who's allowed to listen to PaymentCaptured.

Part 2, The Log.

Handle: A topic is a book that only grows: partitions are chapters, offsets are page numbers, and each consumer group keeps its own bookmark.

Forget the mental model of a queue for a second, put it away entirely, because it's actively wrong for how Kafka works and the wrongness matters for everything above this rung. A queue is a to do pile: something arrives, a worker takes it, it's gone. A Kafka topic is a log: an append only, ordered sequence of records that sits on disk and does not get shorter when you read it. Reading a log is like reading a logbook, you can start on page one, start on page four hundred, read it twice, and none of that changes what's printed on the page.

A topic is actually a set of independent, ordered logs called partitions, each with its own offset sequence starting at zero, an offset is nothing more than a record's page number within its partition. Producers usually pick a partition by hashing a key, so every record with the same key lands on the same partition in write order, forever, that's the mechanism; which key to actually choose is Part 6's whole subject. Ordering is guaranteed within one partition. It is not guaranteed across partitions, and there's no clock reconciling them, that's not a bug, it's the price of parallelism.

The single biggest departure from "queue" thinking: reading doesn't delete. The broker doesn't track who's read what, that's the consumer's own job. A consumer holds an in memory current position (where it's reading from right now) and periodically commits that position back to Kafka as a durable checkpoint. Those two things, current position and committed offset, are different, and the gap between them is exactly where at least once delivery is born: crash after advancing your in memory position but before committing, and you reprocess those records on restart. Multiple independent consumer groups can each read the same topic from the beginning, at their own pace, and none of them affects what any other group sees, that's fan out, and it's free on a log in a way it's never free on a queue.

Old data leaves only two ways: time or size based retention (delete whole segments past an age), or log compaction, which keeps only the latest record per key, turning the log into something closer to a durable key value store you can replay to rebuild current state. A tombstone, a record with a null value, is how compaction expresses "delete this key."

Worked example. The payments platform has a topic called, six partitions, keyed by account id. Every event for account 4821, PaymentCaptured, RefundIssued, ChargebackFiled, hashes to the same partition and arrives at any consumer in exactly that order. Two separate consumer groups read this topic completely independently, which needs full history and never deletes anything, so the topic uses time based retention at 400 days; and, which only ever wants "the latest balance fact per account" and could in principle be rebuilt entirely from a compacted view. Ledger service commits its offset after every batch of ten records; if it crashes between processing record 40,001 and committing that batch's offset, on restart it picks up back at 40,000 and reprocesses a handful of records it already handled, which is exactly why Part 4 exists.

Self quiz.
Why is "Kafka deletes a message once it's consumed" wrong, and what two mechanisms actually remove records?
Two events for are published ten seconds apart. What ordering guarantee do you have, and what has to be true about the producer's key choice for it to hold?
What's the difference between a consumer's "current position" and its "committed offset," and why does the gap matter after a crash?

Answers
Reading never removes anything from a partition. Records disappear only via retention (age/size cutoff) or compaction (superseded by a newer record sharing the same key).
Guaranteed in order, as long as both events were produced with the same key (, in this case) so they hash to the same partition, same partition order is preserved regardless of the time gap between them.
Current position is the in memory "next offset I'll fetch," updated continuously but not durable. Committed offset is the last position durably checkpointed back to Kafka. On crash, anything advanced in current position but not yet committed gets redelivered on restart, that gap is the literal mechanical reason at least once delivery exists.

Part 3, Delivery Truths.

Handle: You can't have exactly once delivery; you can only fake it, with at least once delivery plus a consumer that doesn't care about duplicates.

Three things can happen to a message: it's delivered zero or one times and anything uncertain just gets dropped (at most once); it's delivered one or more times because the sender retries on any doubt (at least once); or it's delivered precisely once, always, no drops and no duplicates (exactly once). The first two are real and achievable. The third one, across two independent systems talking over an unreliable network, is not, and it's worth understanding exactly why, because "exactly once" shows up constantly in vendor marketing and you need to know when to distrust it.

Walk the failure window. A consumer receives a message, processes it, say, charges a card, and then sends an acknowledgment back. What happens if it crashes between "processed" and "acknowledged"? The sender never got confirmation, so its only safe assumption is "might not have happened, resend." But the work already happened. Resend, and you get a duplicate. Don't resend to avoid the duplicate, and if the crash actually happened before processing, you've silently lost the message instead. There is no timeout, no protocol trick, no cleverness that lets the sender reliably ask "did you actually finish?" because the acknowledgment itself can be lost too, recursively, forever. Every real system has to pick a side: drop on doubt, or retry on doubt. That's the whole menu.

This is exactly why "Kafka supports exactly once, so I don't need to think about duplicates" is a trap. Kafka's exactly once semantics, an idempotent producer plus transactions, genuinely deliver exactly once processing for a pipeline that reads from Kafka, transforms, and writes back to Kafka, and stays entirely inside that boundary. The instant your handler's last step reaches outside Kafka, an HTTP call to a payments API, a write to a separate Postgres database, you're back outside that transactional boundary, and the crash between process and ack window is back in play, no matter what the broker's marketing page says.

So production systems converge on something narrower and more honest: at least once delivery at the transport layer, paired with a handler that's safe to run twice. If both halves hold, the observable outcome, the customer was charged exactly once, is indistinguishable from true exactly once, even though duplicates were flying around underneath and got suppressed by the handler. That combination has a name: effectively once. It's not a delivery guarantee, it's a property of the whole system once you account for what the handler does with repeats. This is the pivot the entire rest of the ladder stands on, idempotency isn't a hardening step you bolt on later, it's the other half of the only delivery strategy that actually works.

Worked example. The payment service processes. It successfully charges the card through the payment gateway, then crashes before it can commit its own database row recording that fact. The order service, having received no confirmation within its timeout, retries the exact same charge request. If the payment service (or the gateway) has no way of recognizing "I already did this one," the customer is now charged $84.50 twice, $169.00 total instead of $84.50. That's the concrete cost of at least once without idempotency: not an abstract risk, a real double charge on a real card, for the most ordinary reason imaginable, a process crashing at an inconvenient millisecond.

Self quiz.
In your own words, why is exactly once delivery across two independent systems structurally impossible, not just hard?
What does Kafka's "exactly once semantics" actually cover, and where does that coverage stop?
A telemetry pipeline drops the occasional "button clicked" ping under load with no retry, while the payments pipeline retries aggressively on any timeout. Name each one's delivery semantic and say whether the choice is defensible.

Answers
A receiver can never distinguish "seeing this for the first time" from "already processed this, and my ack got lost", and the ack itself is subject to the exact same loss. There's no protocol that closes that gap with a finite number of messages, so every system must choose between risking loss or risking duplication.
It covers a consume transform produce pipeline that reads from Kafka and writes back to Kafka, using an idempotent producer plus transactions spanning the writes and the offset commit. It stops the moment a side effect leaves Kafka, an external API call or a non Kafka database write.
Telemetry is at most once, defensible, because losing an occasional click is cheap and duplicating it (double counting an interaction) is arguably worse for analytics. Payments is at least once, defensible for avoiding silent loss of a charge, but it obligates the handler to be idempotent, or customers get double charged on retries.

Part 4, The Idempotent Consumer.

Handle: Design every consumer so being told the same fact twice changes nothing, the second delivery should bounce off.

Part 3 left you with an uncomfortable but honest deal: duplicates are not a rare edge case, they're a certainty you plan for. So the question here is mechanical, given that duplicates will arrive, how do you make sure they're harmless? The word for that property is idempotent: applying an operation twice produces the same result as applying it once. is idempotent, run it a hundred times, balance is 500. is not, run it twice, balance is wrong by exactly 500, silently, with no error anywhere.

Some operations are naturally idempotent and need nothing extra, an absolute value set, an upsert keyed by a stable ID, a delete of something that might already be gone. If your whole handler is built from operations like these, you're done. Everything else needs manufactured idempotency: you attach a stable, business meaningful identifier to the unit of work, an idempotency key, and remember which keys you've already seen. The key has to identify the fact, not the delivery attempt: a Kafka offset is broker plumbing that doesn't survive a topic recreation or a republish through a different channel. An order ID, a payment intent ID, a client generated UUID that survives every retry of the same logical request, those are real idempotency keys, minted exactly once per real occurrence, not regenerated on every retry attempt.

The mechanism that actually enforces this is a processed messages table: on each delivery, in one local database transaction, check whether the key is already present, if so, do nothing, it's a duplicate; if not, do the real business write and insert the key into the table, in that same transaction. That "same transaction" clause is the entire crux of this rung. Check then write as two separate transactions reopens the exact race you were trying to close: the consumer writes the business row, crashes before recording the key, gets redelivered, and duplicates the write anyway, dedup theater that doesn't dedup under the failure mode it exists to prevent. One local transaction means the database's own atomicity guarantees you: either both the fact of processing and the effect land, or neither does. Only after that commit do you acknowledge the message, acking first reopens the whole problem.

TTLs on that dedup table are a pragmatic, bounded tradeoff, not a correctness guarantee, keep every key forever and storage grows unbounded; expire too aggressively and a legitimately late redelivery slips through unrecognized. Size the window to the longest realistic redelivery gap you'd actually see, and accept explicitly that anything beyond it is unprotected. And idempotency at the edges, a payment API, an email provider, is where you don't control the other side. Good payment APIs accept a client supplied idempotency key and guarantee retries return the original result. Email is often the honest exception: many providers have no such concept at all, and an occasional duplicate "your order shipped" email is sometimes an accepted business risk rather than a problem worth more infrastructure.

Worked example. The ChargeCard handler processes. First delivery: the handler's transaction checks processed messages for chg ord4821 v1, finds nothing, charges the card through the gateway, inserts the key, commits, acks. A rebalance later redelivers the exact same message. Second delivery: same transaction checks the table, finds chg ord4821 v1 already recorded, skips the charge entirely, commits a no op, acks. The customer's card shows one $84.50 charge, not two, not because the broker guaranteed anything, but because the handler was built to shrug at repeats.

Self quiz.
Why can't the broker solve duplicate delivery for you, no matter how strong its guarantees are?
Why must the dedup check and the business write happen inside the same local transaction?
Give one naturally idempotent write and one that needs manufactured idempotency, and say what makes the difference.

Answers
The broker's guarantee stops at delivery, it can promise a message arrives at least once, but it has no visibility into your handler's side effects. Only the handler knows what "already done" means for its own effect.
If they're separate transactions, a crash between them, write succeeds, key recording doesn't, means a redelivery duplicates the write anyway, the exact failure the pattern exists to prevent. One transaction makes both changes atomic: both land or neither does.
Naturally idempotent, an absolute set; replay leaves the same state. Needs manufacturing, an increment; replay compounds the effect unless a dedup key blocks the repeat. The difference is whether the operation's own shape absorbs repetition or needs bookkeeping to detect it.

Part 5, Atomic Handoff.

Handle: Never write to two systems and hope. Write once, to your database, and let something reliable copy the fact out afterward.

You just charged a card. Now you need to tell the rest of the system, so you write the obvious code: insert the order row, commit, then publish PaymentCaptured to Kafka. This looks fine until you ask what happens if the process dies between the commit and the publish. The order exists. No event ever goes out. The ledger never hears about it. Flip the order, publish first, then commit, and a database failure after publish leaves the ledger reacting to a payment that doesn't officially exist. This is the dual write problem: two systems, each with their own idea of "committed," and no way to make one atomic operation span both. You cannot roll back a Kafka publish. You cannot two phase commit a database transaction against a broker. Whichever order you write in, there's a crash window where the two disagree.

Trying to be careful about ordering doesn't fix it, retry logic just narrows the window, it doesn't close it, because the retry itself can fail mid attempt. The actual fix changes what you're committing, not how carefully you sequence the commits. Don't publish to Kafka in the same breath as the business write. Instead, write the fact that you need to publish into a table in the same database, in the same local transaction, as the business write itself, an outbox table. Both inserts are ordinary rows in the same database, and a single ACID transaction either commits both or neither, because relational transactions are the one thing your database already guarantees atomically for free. You haven't touched Kafka yet. You've turned a cross system atomicity problem into a single system one.

A separate process, the relay, reads unpublished outbox rows and actually publishes them to Kafka, marking each one done only once the broker acknowledges. If the relay crashes mid publish, it just resumes later; unpublished rows are still sitting in the table. This gives you at least once delivery to Kafka, with the crash safety coming from the database transaction rather than careful network call sequencing, and it's exactly why Part 4's idempotent consumers still matter downstream: the relay can publish a row twice if it crashes right after a successful publish but before marking the row done. The outbox removes the possibility of losing the event; it does not remove the need for idempotency.

Two ways to build the relay. A polling relay is a background job querying the table on a schedule, simple, but it adds latency and continuous read load. Change Data Capture, Debezium is the standard tool, instead tails the database's own write ahead log, the same log Postgres uses for replication and crash recovery, and turns each committed row change into an event the instant the transaction commits, with no polling delay. The important distinction underneath both: the outbox table is the deliberate, versioned, public contract you designed, not a mirror of your internal orders table. Point CDC at your business tables directly and you've exposed your internal schema as the event contract, so any rename or refactor for unrelated reasons breaks every consumer. Point CDC at the outbox and you can refactor orders freely as long as the outbox writing code keeps producing the same event shape.

Worked example. The order service's checkout handler runs one transaction: and, both committed together or not at all. A Debezium connector tailing the database's write ahead log sees that outbox insert the moment the transaction commits and publishes it to within milliseconds, marking the row published. If the connector crashes right after Kafka acknowledges but before it marks the row done, it republishes the same row on restart, a genuine duplicate delivery, which the ledger service's idempotent consumer (Part 4, key = payment id) absorbs without a second entry ever landing in the ledger.

Self quiz.
Why doesn't wrapping the database write and the Kafka publish in a try/catch with a retry actually solve the dual write problem?
Does the outbox pattern give you exactly once delivery to Kafka? What does it actually give you?
Why is pointing raw CDC directly at your orders table a worse idea than pointing it at a dedicated outbox table?

Answers
The crash window doesn't disappear, it just narrows, the process can still die between the two writes or mid retry. You need the two writes to become one atomic write to one system, which is exactly what moving the event into the same database transaction does.
No, it gives you at least once delivery, the same honest contract from Part 3. The relay can crash after Kafka acks a publish but before marking the row done, causing a duplicate publish on resume. Idempotent consumers downstream are still required.
Raw CDC on a business table exposes your internal schema as the event contract, any rename or refactor for unrelated reasons becomes a breaking change for every consumer. A dedicated outbox table is a deliberately designed, stable payload decoupled from the internal schema, so you can refactor the business table freely.

Part 6, Order and Its Limits.

Handle: Ordering is a per key promise, not a global one, pick the key that carries the ordering your domain actually needs, and design consumers to shrug at everything else.

Kafka's ordering guarantee is real, strong, and completely local: within a single partition, messages arrive at a consumer in the exact order they were written. Across partitions there's no guarantee at all, not "usually," not "unless something goes wrong," genuinely none. Two messages sent to different partitions can and eventually will arrive out of order relative to each other. Since only one rail actually gets ordering, the design question that matters is: which rail does each fact belong on?

A producer doesn't choose a partition directly, it chooses a key, and Kafka hashes that key to pick the partition, so every message sharing a key lands on the same partition in write order, forever. The design question this creates is really a key selection question: what identity do two events need to share in order for their relative order to actually matter? Key by the aggregate whose internal state transitions must stay consistent, an order, an account, a device, not by something coarser "to be safe." Two different orders don't need ordering relative to each other; they're independent stories. Two debits against the same account absolutely must apply in the order they occurred, or the balance is wrong.

Ordering and load balancing pull in opposite directions, and that tension is the whole game here. Finer grained keys spread load evenly and buy concurrency; coarser keys buy a stronger ordering guarantee and risk a hot partition, one key so busy its single partition becomes a bottleneck no amount of adding consumers can fix, because only one consumer per group can ever read one partition at a time. There's no trick that dissolves this; it's real judgment about what your domain's causal dependencies actually are, not what you assumed out of caution. Narrow the key to what genuinely needs ordering, or accept the hot key and size for it deliberately, those are the two honest options.

Rebalancing, reassigning which consumer instance owns which partition, doesn't touch a partition's contents; it's a liveness concern, not an ordering one. Repartitioning, changing the partition count, is the one that actually breaks assumptions, because it changes the hash to partition mapping for essentially every key. A key that used to always land on partition 2 might now land on partition 5, silently splitting one ordered stream's history across two partitions with no defined relationship between them. This is why production topics are usually over provisioned up front rather than resized reactively.

And even with a perfect key, disorder still happens, a retry pulls a message out of sequence, a redelivery lands late. A mature consumer treats "this arrived out of order" as expected, not exceptional, using version or sequence numbers to detect it, last write wins to resolve it cheaply for current state projections, a bounded reordering buffer when every intermediate state actually matters, or, the deepest fix, commutative event design, where applying events in any order produces the same result.

Worked example. The topic is keyed by account id, six partitions. Account 4821's events, PaymentCaptured, then two days later RefundIssued, both hash to partition 3 and are guaranteed to arrive at the ledger consumer in that exact order: capture, then refund, balance correctly nets to zero. But account 4821's PaymentCaptured and account 9002's unrelated PaymentCaptured, landing on partitions 3 and 5 respectively, have no defined relative order at all, a consumer computing "total platform revenue this second" cannot assume it saw them in wall clock order. Now say one big enterprise customer, account 1001, generates 40% of total platform payment volume, its partition becomes a serial bottleneck no amount of adding ledger service consumers can relieve, because that one account's events can only ever be read by one consumer at a time. The team's mitigation: keep account id as the key (account level ordering genuinely matters for reconciliation), but size that one partition's throughput ceiling deliberately rather than fighting it, since narrowing the key below "account" would break the very ordering guarantee reconciliation depends on.

Self quiz.
A topic has eight partitions. Two events for the same account id are produced twelve seconds apart. What ordering guarantee do you have?
Why does adding partitions to a live topic put existing ordering assumptions at risk, even though no partition's own contents get reordered?
A team keys everything by region "to keep things simple," and one region is 70% of volume. What's going wrong, and what's one fix that doesn't abandon ordering where it's actually needed?

Answers
Guaranteed in order, same key means same partition, and within a partition Kafka preserves send order regardless of the time gap, as long as both sends stayed on the happy path.
The key to partition hash mapping depends on partition count. Changing the count changes where new messages for a given key land while old messages for that key stay on their original partition, a consumer reading "all events for this key" now has to reconcile two partitions' histories with no defined relative order between them.
The hot region key collapses onto one partition and becomes a throughput ceiling nothing can relieve. Fix: narrow the key to the actual ordering sensitive unit, e.g. account id within a region, if region wide ordering was never truly required, keeping the coarser key only where cross entity ordering within it is a genuine requirement.

Part 7, Failure Lanes.

Handle: Give every message two exits: the happy path and a well lit failure lane. A message with nowhere to fail to will block everyone behind it.

Two kinds of failure exist, and they need opposite responses. A transient failure, a database timeout, a network blip, a rate limit that clears in a second, deserves a retry; the message wasn't the problem, the environment was, momentarily. A permanent failure, a payload that will never deserialize, a foreign key that will never exist, a bug that throws identically on every attempt, is a poison pill, and no amount of retrying changes the outcome. The trouble is your consumer usually can't tell which one it's looking at from a single failed attempt, so the practical answer isn't "detect poison pills up front," it's "retry a bounded number of times with growing patience, and once that budget is spent, stop guessing and quarantine it."

The reason this matters at all is head of line blocking. A Kafka partition is an ordered log a consumer reads sequentially, committing its offset as it goes. If message five thousand is a poison pill and the policy is "retry in place until it succeeds," the consumer never advances past 4,999, everything behind it, even messages for entirely unrelated customers, sits stuck. One bad order for one customer delays every other customer sharing that partition. Retrying in place inside the main consumer loop makes this worse, not better: it blocks the partition for the sleep duration, and exponential backoff wants delays that grow into minutes or hours, you cannot hold a partition hostage that long hoping a downstream service recovers.

The standard fix moves retries out of the main topic entirely: on failure, publish to a separate retry topic, sometimes staged, thirty second, five minute, one hour delays, and commit the main offset anyway. A retry consumer waits out the delay and re attempts, or republishes to the next stage. The main partition never blocks. The tradeoff you've explicitly accepted: the retried message lands back in processing later and out of its original sequence relative to whatever came after it on the main topic, a deliberate, named cost, not an accident.

After a bounded number of attempts, three, five, ten, there's no universal right number, only a tradeoff between giving transient failures real time to clear and letting bad messages loiter unaddressed, a message that still fails gets dead lettered: published to a DLQ and removed from the retry cycle. This is a parking lot, not a trash can, and it's useless for debugging unless it carries the source topic/partition/offset, the error and ideally a stack trace, the attempt count and history, timestamps, and the untouched original payload. Without that metadata a DLQ is a graveyard someone has to reverse engineer. And a DLQ nobody watches is a slow, silent data loss mechanism wearing a safety net's clothing, it only keeps its promise if depth and age are actively alerted on and there's a real, owned replay procedure.

Worked example. fails processing three times: first attempt times out reaching the ledger database (transient, the DB was mid failover), gets published to the 30 second retry topic; second attempt, at t+30s, succeeds against the now healthy database, done, no DLQ needed. Contrast a different message the same day, a negative refund amount that will never validate, ever, no matter how many times you retry it. It burns through all five configured attempts over four hours of staged backoff, each one failing identically on the same validation check, and lands in the DLQ carrying its source offset, the validation error ("refund cents must be positive"), five timestamped attempts, and the original payload, ready for an engineer to look at, realize it's a data bug upstream, fix the producer, and replay the corrected payload back through.

Self quiz.
Why does retrying a poison pill in place, on the main partition, cause problems beyond wasting time on that one message?
What's the minimum metadata a dead lettered message needs to carry, and why does each piece matter?
Why isn't "we have a DLQ" enough to claim "we never lose messages"?

Answers
It blocks the consumer's offset from advancing past the stuck message, so everything behind it on that partition, possibly for entirely unrelated entities, is delayed indefinitely. One bad message becomes an outage for everyone sharing that partition.
Source (topic/partition/offset) to locate it in context; the error to know what went wrong; attempt history to distinguish "failed fast on a bug" from "genuinely retried and never recovered"; timestamps to gauge staleness; the untouched original payload so it can be replayed once fixed. Missing any of these forces a human to reconstruct context that existed at failure time but is gone afterward.
A DLQ only prevents silent loss if something monitors its depth and age and there's an actual replay procedure. An unmonitored DLQ that grows unbounded, or ages past a retention window nobody tracked, means messages are still effectively lost, just later and more quietly than being dropped outright.

Part 8, Sagas.

Handle: A saga trades one big transaction for a chain of small ones plus an apology plan, and you must write the apologies before you ship the chain.

In a monolith with one database, a multi step business operation is trivial, wrap it in a transaction, and if step four fails, the database rolls back steps one through three for free. The moment payment, inventory, and shipping become separate services with separate databases, that free rollback disappears, there's no ambient mechanism that undoes "reserve inventory" when "charge the card" fails five services later. Two phase commit exists as the classic fix from the single database world, but it doesn't survive contact with real microservices: it requires every participant to be reachable and to hold locks open for the duration of a coordinator's vote, which is exactly the tight coupling and availability risk splitting into services was meant to avoid, a payment gateway you don't operate isn't going to hold a lock open for your convenience.

The saga pattern is the honest replacement: instead of one atomic transaction spanning five services, you write five separate local transactions, each committing immediately in its own service, each publishing something that triggers the next. If everything succeeds, you're done, no coordinator needed. If a step fails, you run compensating transactions, new, forward moving operations that semantically undo the effect of steps that already committed. The single most important correction here: compensation is a new fact, not a rollback. "Reserve inventory" doesn't get erased; "release inventory" runs as a brand new transaction, possibly after other services or humans have already observed and acted on the original. CancelOrder doesn't make OrderPlaced un happen, it says the order that did happen is now cancelled.

Two ways to coordinate. Choreography: no central coordinator, each service reacts to events and publishes the next one itself, maximally decoupled, but the saga's shape is smeared across every service's subscriptions, so answering "what happens when payment fails" means tracing handlers across the whole system. Orchestration: a dedicated component issues commands and tracks the saga as an explicit state machine, the logic lives in one readable place, at the cost of every participant now being coupled to the orchestrator's commands, and the risk of that orchestrator accreting business logic that participants should own. Two or three linear steps, low branching, choreography is usually fine. Many steps, real branching, a flow likely to change, orchestration wins as soon as you need to reason about the saga as a whole.

Not every step is compensatable, the ones that aren't are pivot steps, the point of no return. Order the saga so genuinely irreversible actions happen as late as possible, after the cheaper, more failure prone steps have already cleared, put "charge the customer" near the end, not the start, so an easy to compensate late failure never has to un charge a card. And because each local transaction commits immediately and is visible to concurrent readers before the whole saga finishes, you get anomalies a single ACID transaction never has: dirty reads, where another process acts on a saga's intermediate state right before it aborts and compensates, and lost updates, where a concurrent change gets silently overwritten by a compensation that didn't know about it. Countermeasures, semantic locks (a business level "this order is PENDING" flag), commutative updates (append only ledger entries instead of a mutable total), re reads before compensating, don't restore the isolation a single transaction had for free; they're deliberate per step decisions you make because you already know isolation is gone.

Worked example. Placing an order runs a four step saga: ChargeCard ($84.50, payment service, local commit), ReserveInventory (SKU 119, inventory service, local commit), ScheduleShipment (shipping service, local commit), then finally SendConfirmationEmail, deliberately last, because it's the pivot: emails can't be un sent, so it's placed after everything reversible has already succeeded. Say ReserveInventory fails because SKU 119 is out of stock. The saga has already committed ChargeCard, so it runs one compensation, a new forward transaction, not a database rollback, the original charge stays in the payment service's history, forever, as a fact that happened and was later reversed. No compensation for ScheduleShipment or SendConfirmationEmail runs, because neither ever executed. The order ends in a Cancelled state, and the customer's statement shows a charge followed by a refund, not a charge that silently vanished.

Self quiz.
Why doesn't 2PC survive contact with real microservices, even though it would give true cross service atomicity?
Why is a compensating transaction not the same thing as a rollback?
What is a pivot step, and how should its position in the saga be chosen?

Answers
2PC requires every participant to be reachable and to hold locks on its resources for the duration of the coordinator's vote, that couples every participant's availability to every other's, exactly the tight coupling splitting into services was meant to avoid. A third party service you don't operate generally won't hold a lock open for your vote at all.
A rollback undoes a change that was never durably visible to anyone else, as if it never happened. A compensating transaction runs after the original already committed and possibly was observed or acted on elsewhere, so it's a new forward fact layered on top of history, not an erasure of the original.
A pivot step is the point after which the saga can no longer be aborted by compensation, it must complete or be handled out of band. Place it as late as possible, after the cheaper, more failure prone, easily compensatable steps have already succeeded, so irreversible actions are the last thing that can fail.

Part 9, Two Ways to Share State.

Handle: Notification says "something happened, come look"; state transfer says "here's everything you need"; event sourcing says "the happenings ARE the database." Each step buys autonomy and pays in consistency.

Everything through Part 8 answered "how do I get a fact from A to B without losing or duplicating it." This rung asks a different question: once B has the fact, what does B actually keep, and where does the truth live? Three answers sit on one axis, not a menu of unrelated choices.

Event notification, the cheapest end: the event is thin, "payment 9f3 changed", and any consumer that cares calls back to the source service for the details. There's exactly one copy of the truth, so a consumer can never be looking at stale data, but it's re coupled at read time, if the producer is down, a consumer needing details is stuck even though the event itself arrived fine.

Event carried state transfer, the middle: the event is fat, it carries the customer ID, the amount, the status, everything a consumer needs, and the consumer materializes its own local replica, often called a projection or read model, by folding the event stream. Once built, the consumer serves reads with zero calls back to the producer, at any latency it wants, even if the producer goes completely offline. The cost: the replica is only as fresh as the last event it processed, a straightforward instance of eventual consistency, the same idea you've already seen with idempotency and ordering, now showing up as "your read model versus the live source."

Event sourcing, the far end, is a different claim entirely, not "replicate the state," but "there is no other state, the log is the only source of truth." You don't store a current balance directly; you store AccountOpened, FundsDeposited, FundsWithdrawn, and the balance is a computed fact, fold every event for that account, in order, and it falls out. This inverts the normal relationship: in a conventional system the current row is primary and the event, if you even keep one, is a byproduct. In event sourcing the event history is primary and the current row, if you materialize one at all, is a derived, disposable cache, delete it and rebuild it from the log with nothing lost. Real reasons to want this: a perfect audit trail by construction rather than discipline, natural temporal queries ("what was the balance on March 3rd" is just "replay up to March 3rd"), and the ability to build a brand new read model from history you never explicitly planned to keep for that purpose.

And the honest costs, because this is the part that gets skipped: you can never edit the past, so a schema mistake from five years ago is still being folded today, forcing upcasting or versioned event types rather than a simple table migration. Replay time grows with history, which is why real event sourced systems add snapshots, a saved "state as of event N" so rehydration only replays what's after it. Ad hoc queries against a raw event log are painful, "every account over $10,000" means rehydrating every single aggregate, so event sourced systems almost always pair the log with a projection anyway, which quietly reintroduces state transfer style eventual consistency inside your own system. Most systems should stop at event carried state transfer. Reach for event sourcing only when the domain itself is fundamentally about a sequence of things happening, ledgers, audit critical systems, "what was true when" as a first class business question, not because a log sounds more architecturally serious than a table.

Worked example. The payments platform's consumer is event carried state transfer: it listens to fat PaymentCaptured and RefundIssued events and keeps a local table of, serving instant reads with no call back to the ledger service, accepting that during a brief lag window (typically under a second) it might show a slightly stale balance. The ledger service itself, though, is event sourced: account 4821's true balance is never a stored number at all, it's the fold of, then later for the refund, computed on demand as $0.00 net. If a bug is ever suspected in that account's history, the team can rehydrate account 4821 from event zero and get the exact balance at any point in time, a query "current balance cache" was never built to answer, because it only ever kept the latest fact, not the sequence.

Self quiz.
What's the actual difference in claim between event carried state transfer and event sourcing, not "fat vs thin event," but what each says about where the truth lives?
Why do event sourced systems need snapshots?
Given a domain that just needs "let other services know my current state without calling me every time," which pattern fits, and why is event sourcing usually the wrong reach?

Answers
ECST says the producer's own state is still the source of truth, and the fat event is just how a replica gets copied to consumers. Event sourcing says there is no separate source of truth elsewhere, the log itself is the truth, and any "current state" table is a derived, rebuildable cache of it.
Rehydrating an aggregate means replaying its full event history, and replay time grows with the number of events. A snapshot is a periodically saved "state as of event N" so rehydration only replays events after the snapshot, bounding replay time instead of letting it grow forever.
Event carried state transfer fits, a fat event and a local replica solve exactly that problem at moderate cost. Event sourcing answers a different question ("is what happened when itself the business truth?") and imposes costs, immutable history evolution, replay/snapshot complexity, harder ad hoc queries, that a "just give me a fresh local copy" requirement doesn't justify.

Part 10, Contracts and Judgment.

Handle: An event schema is an API you published to consumers you can't see and can't redeploy, evolve it like a public contract, and reach for events only when the decoupling is worth that contract.

Every rung before this assumed the event's shape was fixed and asked how to move it safely. This one asks what happens when the shape itself needs to change, and whether you should have used events at all. An event schema is worse than a public REST API in one specific way: there's usually no version pinned in a URL, no request response cycle where a caller immediately notices breakage. A consumer team deploys new code against a topic you've published to for two years, and it either works or it silently drops fields or misinterprets a repurposed one, and you will not be in the room when that happens.

Compatibility is defined by who deploys when, not by what changed. Backward compatibility: new consumer code can read old shaped data, this is what lets consumers upgrade before every producer has finished rolling out. Forward compatibility: old consumer code can read new shaped data without crashing, this is what lets producers upgrade first. Full compatibility, both holding at once, is the real target for any topic whose consumers you don't control the release schedule of, which in practice is almost every topic, because independent teams deploy independently and you cannot force a global cutover.

Mapped onto that: adding a new optional field with a default is always safe, old consumers ignore what they don't know, new consumers reading old messages get the default. Removing an already unused optional field, or widening a type, is usually safe with care. Renaming a field, changing its meaning while keeping the name, or removing a field consumers still read, always breaking, never a silent in place edit. A schema registry enforces this mechanically at publish time, rejecting an unsafe change before any consumer ever sees it, turning a production incident discovered weeks later into a deploy time rejection.

When a change genuinely can't be additive, a rename, a field split, you run it in three separately shippable steps: expand (add the new field alongside the old, producer writes both, nothing breaks), migrate (consumers switch to the new field on their own release schedule, both are being written so both work), contract (once telemetry confirms nobody reads the old field, the producer stops writing it and it's retired). Skip the contract step, which teams routinely do, and five years later two fields exist with nobody sure which is authoritative. For a genuine semantic break, not just a shape change but a meaning change, upcasting at a thin translation layer or, as the expensive last resort, a whole new topic version, are your two real options.

Before signing off on any event driven design, run it against four recurring defects, each a callback to an earlier rung: a hidden dual write (Part 5), a non idempotent handler (Parts 3 and 4), a cross partition ordering assumption (Part 6), a compensation gap in a saga (Part 8). And the least technical, most senior judgment call in the whole ladder: the architect's veto. Events buy decoupling, but that decoupling costs an immediate answer, costs eventual rather than immediate consistency, and costs a permanent schema obligation to consumers you can't see. Reach for events when multiple, independently evolving consumers genuinely need the same fact and none needs an instant answer back. Reach for a plain synchronous call, or don't split the service at all, when there's exactly one caller and one callee and the caller needs the answer right now to proceed. A design that's technically correct event driven code, clean schemas, idempotent consumers, well compensated sagas, solving a problem a function call would have handled with less machinery is still the wrong design.

Worked example. The PaymentCaptured schema needs a new field, settlement currency, because the platform is about to support non USD accounts. That's purely additive, new optional field, defaults to for every existing producer, ships in one deploy, safe under both compatibility directions, no registry rejection. Six months later the team realizes customer id was a bad name, it's really a payer id, since B2B accounts pay on behalf of other customers, and needs to rename it. That's structural: expand (start writing both customer id and payer id with the same value, one deploy), migrate (the ledger service, the fraud service, and the analytics pipeline each switch to reading payer id on their own schedules over the following month), contract (once telemetry shows zero reads of customer id for two weeks straight, the producer stops writing it, a separate, later deploy). Finally, the team debates whether PaymentCaptured should become a synchronous call instead, since fraud scoring technically wants a real time hold decision before the charge finalizes, that's the veto question, and the answer here is no: three independent consumers genuinely want the same fact on their own schedules, and the one consumer that does need an instant answer (fraud's pre charge hold) is correctly implemented as a separate synchronous CheckFraudRisk command that happens before ChargeCard is even attempted, not as a listener on PaymentCaptured after the fact.

Self quiz.
Why does "backward compatible" specifically mean new code reading old data, and what deployment order does it protect?
You need to rename customer id to payer id on a widely consumed topic. Why can't this happen in one deploy?
Name the four classic event driven design defects from the review checklist, and which earlier rung each comes from.

Answers
It protects the case where consumers upgrade before producers finish rolling out, old shaped data is still being written by some producers, so new consumer code must be able to read it. It's named from the consumer's perspective: compatible with data from the past.
A rename is simultaneously a removal (breaks anyone still reading the old field name) and an addition (does nothing until consumers read the new name), no single deploy is safe for both old and new consumers at once, since you don't control when each team redeploys. It has to go through expand, migrate, then contract.
Hidden dual write (Part 5, outbox); non idempotent handler (Parts 3, 4, delivery guarantees and idempotent consumer); cross partition ordering assumption (Part 6, ordering limits); compensation gap (Part 8, sagas).

Glossary.
Event, a fact about the past, broadcast to zero to many listeners, immutable, un rejectable.
Command, an instruction aimed at exactly one owner, capable of failing in a way the sender needs to know about.
Topic / Partition / Offset, a named log made of independent ordered sub logs (partitions); an offset is a record's position within one partition.
Consumer group, a named set of consumers dividing a topic's partitions among themselves; each partition owned by one member at a time.
At most once / At least once / Exactly once, delivered zero or one times, silently dropping on doubt; delivered one or more times, retrying on doubt; delivered precisely once (unachievable across independent systems).
Effectively once, the practical outcome of at least once delivery plus an idempotent handler: duplicates arrive, but change nothing.
Idempotency key, a stable, business meaningful identifier for one real world unit of work, used to detect and skip duplicate processing.
Dual write problem, the impossibility of atomically committing to two independent systems (a database and a broker) with one operation.
Transactional outbox, a table in the same database as your business data, written to in the same local transaction, holding events awaiting relay to a broker.
CDC (Change Data Capture), reading a database's write ahead log to capture committed row changes as an event stream, without polling.
Partition key, the value a producer supplies that determines which partition a message hashes to; same key, same partition, forever.
Hot partition, a partition overloaded because one key (or a small set) dominates volume, creating a bottleneck no added consumers can relieve.
Poison pill, a message that fails deterministically on every attempt; retrying it changes nothing.
Dead letter queue (DLQ), a terminal topic for messages that exhausted their retry budget, holding enough metadata to diagnose and replay them.
Saga, a business operation implemented as a chain of local transactions across services, with compensating transactions defined for undoable steps.
Compensating transaction, a new, forward moving transaction that semantically reverses an earlier committed step; never a rollback.
Pivot step, the point in a saga after which the operation can no longer be aborted by compensation.
Choreography / Orchestration, saga coordination with no central coordinator (each service reacts to events) versus a central state machine issuing commands.
Event notification, a thin event; consumers call back to the producer for details. Single source of truth, synchronous read dependency.
Event carried state transfer (ECST), a fat event; consumers materialize their own local replica. No read time dependency, eventually consistent.
Event sourcing, the append only event log is the sole source of truth; current state, if materialized, is a derived, disposable cache.
Snapshot, a periodically saved "state as of event N," bounding rehydration time in an event sourced system.
Backward / Forward / Full compatibility, new code reads old data / old code reads new data / both hold at once.
Expand migrate contract, a three phase schema evolution pattern: add the new shape, let consumers migrate at their own pace, then remove the old shape.
Schema registry, a service that stores versioned schemas per topic and enforces a compatibility rule at publish time.
Architect's veto, the judgment call to reject an event driven design for an interaction that doesn't actually need decoupling.


Part 5. Events Vs Commands.

Events vs Commands.
An event is a fact about the past; a command is an order about the future, and that one distinction decides how many listeners a message can safely have.

Tier: 1/10 Facts vs Orders Lesson handle:

Intuition.

Picture two very different pieces of paper crossing your desk.

The first is a receipt. It says "Order number 4821 was placed at 3:04pm, for $58.20, shipping to a Denver address." Nobody wrote that receipt to you. It just describes something that already happened, and it landed on your desk because you're one of several people who might care, maybe you're in fulfillment, maybe you're in fraud review, maybe you're in the loyalty points team. The receipt doesn't know or care who reads it. It would be exactly as true if nobody ever read it. If you're out sick today, the receipt just sits there; nothing breaks. If three more people start caring about receipts next quarter, you clip a copy for them too, the receipt writer never finds out and never needs to.

The second piece of paper is a purchase order sent to a specific supplier: "Ship 200 units of SKU 119 to warehouse B by Friday." This one is not a description of the past, it's an instruction aimed at exactly one recipient, demanding exactly one outcome. If the supplier is out of business, someone has to notice and act, the order can't just evaporate into "well, somebody will probably handle it." If two suppliers both receive the same purchase order and both ship 200 units, that's not redundancy, that's a bug, you now have 400 units and a very confused warehouse.

That's the whole distinction underneath this lesson. An event is the receipt: a fact about something that already happened, broadcast to whoever finds it relevant, with zero expectation placed on any particular reader. A command is the purchase order: an instruction aimed at one specific owner, who is expected to either do the thing or explicitly fail trying.

Every event driven system you will ever look at is, underneath the Kafka topics and the queue names and the schema registries, made of these two kinds of paper. Get this distinction wrong at design time, treat a command like an event, or an event like a command, and you build a system that's subtly broken in ways that don't show up until production traffic finds the crack. This is rung 1 because literally everything above it, logs, delivery guarantees, idempotency, sagas, is really just "how do we move facts and orders around reliably." You have to know which one you're holding before any of that machinery makes sense.

What's actually happening.

The three message shapes, precisely.

Event driven systems move information around using messages, the generic term for "a chunk of data sent from one part of a system to another without a direct function call." Within that broad category, there are three shapes worth telling apart, because they carry different obligations.

A command names an action and targets a specific handler. It is phrased like an imperative verb: PlaceOrder, ChargeCard, CancelSubscription, SendWelcomeEmail. A command has exactly one intended recipient, the service that owns the capability to do the thing. The sender expects the action to actually happen, or to be told clearly that it didn't. A command can be rejected: ChargeCard can come back with "insufficient funds" or "card declined." That rejection is meaningful and the sender needs to know about it, because the sender was depending on the outcome.

A query asks for information without changing anything: GetOrderStatus, GetUserProfile. Queries are the odd one out for this lesson, they're synchronous by nature, targeted at one owner like commands, but they carry no side effect. We mention them mainly to rule them out: this lesson, and the whole event driven ladder above it, is not about queries. Queries belong in the request/response world (see the REST and API design guides). We're drawing a border, not building a wall.

An event names something that already happened, phrased in the past tense: OrderPlaced, PaymentFailed, UserSignedUp, SubscriptionCancelled. An event has zero specific intended recipient. It is broadcast into the world, and whoever is listening, zero listeners, one listener, or fifty listeners, gets a copy. The event cannot be rejected, because it isn't a request. It already happened. There is nothing to negotiate. A consumer of OrderPlaced can decide not to act on it, or to act on it differently, but it cannot tell the order service "no, that order wasn't placed." The fact is settled.

That grammatical tell, imperative verb versus past tense verb, is not a style nitpick. It is the whole design decision compressed into a naming convention, and it's the fastest sanity check you have. If you find yourself naming something ProcessPayment and routing it to five different consumers who each react differently, stop: you've built a command with the topology of an event, and you're about to discover why that's a problem.

Why the number of listeners is not incidental.

The deep reason this distinction matters is about coupling, specifically, what each message shape implies about how many things can safely depend on it, and how.

A command creates a strong, explicit contract with its one recipient. The sender of ChargeCard knows exactly who's going to handle it (the payments service), knows what success and failure look like, and is architecturally entitled to know the outcome, because the sender's own logic can't proceed correctly without it. This is a tight coupling, but it's an honest one, it's coupling that reflects a real dependency. You cannot place an order without knowing whether the card was charged. Pretending otherwise doesn't remove the dependency; it just hides it and makes the failure mode worse (we'll come back to this).

An event creates a deliberately weak, implicit contract with an unbounded number of listeners. The order service that publishes OrderPlaced does not know, and must not need to know, who's listening. Today it might be the fulfillment service and the analytics pipeline. Next quarter someone adds a fraud detection consumer and a loyalty points consumer. The order service's code does not change. This is the entire value proposition of events: producers and consumers can be added, removed, and evolved independently, because the producer made no promise to any specific consumer, it just told the truth about what happened and walked away.

This is why the cardinality question, "how many things are allowed to receive this?", is the single fastest diagnostic for whether you're looking at an event or a command. A message with exactly one correct recipient, where "nobody handled it" is a bug, is a command no matter what you named it. A message where "zero, one, or a hundred things react to it" is all equally fine is an event no matter what you named it.

The pattern with a name: event notification.

The simplest, most common way of using events is called event notification. The producer publishes a small event, often little more than "this thing happened, here's its ID", and interested consumers, upon receiving it, go fetch whatever additional detail they need (often by calling back to the producer's API, or a query service). is event notification: it tells you a fact and a pointer, not the whole order.

Event notification is rung 1's home base because it's the shape that most clearly demonstrates decoupling with the least additional machinery. You don't need to think yet about whether consumers should get a fat payload with everything they need (that's event carried state transfer, rung 9) or whether the event log itself should become the system of record (that's event sourcing, also rung 9). At rung 1, just notice: a thin fact, broadcast, consumed by however many parties care, each fetching more detail if and when they need it.

The one owner rule for commands, and why breaking it hurts.

Because a command has exactly one correct recipient, a system with two services both listening for the same command and both attempting to execute it is not "extra resilient", it's a bug waiting to fire. Picture ChargeCard delivered to two payment workers because someone wired up two consumers "for redundancy." The customer gets charged twice. This is not a hypothetical; it's the single most common failure pattern in systems that don't respect the one owner rule, and it's exactly why later rungs spend so much energy on idempotency and exactly once semantics, those are the tools that make retrying a command safe, not the tools that make duplicating a command's ownership safe. Ownership is a design decision made at rung 1; retries are a delivery mechanics problem solved much further up the ladder.

The failure visibility asymmetry.

Here is the part that trips people up in practice: commands and events fail differently, and that difference isn't a technical detail, it changes who is responsible for noticing.

When a command fails, the recipient is down, or rejects it, the sender is, by definition, waiting to find out. PlaceOrder calls ChargeCard; if ChargeCard can't be reached, PlaceOrder finds out synchronously (or via a well defined async response) and can decide what to do: retry, fail the whole order, alert a human. The failure is visible exactly where it needs to be, because the sender had a real stake in the outcome.

When an event has no listeners, or all its listeners crash silently, nobody automatically finds out. The producer published OrderPlaced and moved on; it was never watching for a response, because events don't have responses. If the fraud detection consumer has been down for three days and silently missing every OrderPlaced event, the order service has no idea, the fraud team has no idea until someone notices fraud losses climbing, and there is no natural moment in the code where this failure surfaces. This isn't a flaw in events, it's the direct, unavoidable cost of the decoupling that makes events valuable in the first place. You bought "producer doesn't need to know who's listening" and you paid for it with "producer can't tell you if listening stopped."

This is why production event driven systems build deliberate monitoring, consumer lag, dead letter queue depth, alerting on stalled consumer groups, as a first class concern rather than an afterthought. You will meet the concrete mechanics of this in rung 7 (poison pills, retries, DLQs). For now, the important thing is to feel the asymmetry: a broken command screams. A broken event listener whispers, or says nothing at all.

One correct owner and an expected answer versus any number of listeners and no answer at all.

Coupling is not eliminated, it's relocated.

A tempting but wrong conclusion from all this is "events have no coupling." They do, it just moves from the call site to the schema. A consumer of OrderPlaced is coupled to the shape of that event: its field names, its types, what "placed" is guaranteed to mean. Change the event's shape and every consumer, seen or unseen, can break, and because the producer doesn't know who's listening, it can't even warn them. This is the seed of rung 10 (schema evolution): once you publish an event, you've published a contract to an audience you can't see and can't coordinate with. Event driven design trades temporal coupling (must be alive right now) and ownership coupling (must know exactly who to call) for schema coupling (must not silently change the shape of the truth you're broadcasting). That's usually a good trade. It is never a free one.
Common misconception: "Events are just async commands, pick whichever transport is convenient and the choice doesn't matter." It matters enormously, because the shape of the guarantee is different, not just the timing. A command implies "someone owns making this happen, and I need to know if it didn't." An event implies "this is now true, react to it however many of you want, or don't." Sending a command over a broadcast topic (many workers race to grab and execute the same charge) or treating an event like a command (blocking on exactly one consumer's acknowledgment before you consider the fact "true") both produce systems that fail in ways their authors didn't predict, because the code no longer matches the guarantee it's implicitly making.

The workflow (copy this).

Use this checklist any time you're about to introduce a new message into a system, before you pick a topic name, a queue, or a transport.
Write the message name as a sentence. Does it read as an imperative ("charge the card," "send the email") or as something that already happened ("the card was charged," "the order was placed")? If you have to force it into past tense, it's probably a command wearing a disguise.
Ask: how many correct recipients does this have? Exactly one, whose non response is a bug? That's a command. Zero to many, all equally valid? That's an event.
Ask: does the sender need to know the outcome to proceed? If the sender's own next step depends on success/failure of this specific message, it's a command (or the sender needs to redesign so it doesn't depend on it). If the sender is done the moment it's published, it's an event.
Ask: can this message be legitimately rejected? "Insufficient funds," "invalid input," "not authorized" are rejections a command can carry back. An event cannot be rejected, it's already true. If you're tempted to give your "event" a rejection response, you've actually got a command.
Name the owner (for commands) or the audience (for events). For a command, write down the one service that owns this capability. For an event, don't try to enumerate consumers, that's the point, but do write down who's expected to eventually consume it, for your own sanity and for monitoring purposes later.
Decide who watches for silence. For a command, the sender already watches (it's waiting for a response). For an event, explicitly assign ownership of "what if nobody processes this", even if the honest answer today is "nobody, we'll add monitoring later." Write that down rather than leaving it implicit.

Produce the artifact.

Take three real (or realistic) interactions from a system you know, and classify each one using the table below. This is deliberately small, the goal is to build the reflex, not write an essay.

For each row you classify as a command, name its one owner and what a rejection looks like. For each row you classify as an event, name at least one real or plausible consumer, and write one sentence on who would notice if that consumer silently stopped processing it.

If you get stuck on a message that seems to have both properties, a specific intended action and multiple parties who want to know about it, that's not a bug in the exercise. It's a sign the interaction is actually two messages wearing one name: a command to the owner, plus an event announcing that the owner did it. PlaceOrder (command, to Order Service) followed by OrderPlaced (event, to everyone) is the standard resolution, and you'll see this exact split constantly once you start looking for it.

Pitfalls.

Pitfall 1: Naming a command like an event to make it feel "more decoupled"
The tell: Something called PaymentProcessed is actually published before anything has processed payment, and exactly one consumer is expected to pick it up and do the charging. Renaming a command to past tense doesn't change its topology, it just hides, from the next engineer reading the code, that there's a single point of failure and an unaddressed "what if nobody's listening" gap.
Fix: Name it for what it is, ProcessPayment, a command, and route it explicitly to its one owner with a real response path.

Pitfall 2: Multiple consumers racing to execute the same command
The tell: Two instances of a worker both subscribe to the same command topic "for redundancy" or "for scale," and both attempt the action, the customer gets charged twice, the email gets sent twice.
Fix: Commands need exactly one logical owner even if that owner is horizontally scaled. Scaling out a command handler means multiple workers competing for the same stream of work (each command handled once, by whichever worker grabs it), not multiple independent consumer groups each getting their own full copy. This is a load balancing shape, not a broadcast shape; the queue vs. log distinction in rung 2 is exactly about this.

Pitfall 3: Treating an event's "delivery" as proof the fact is now safely acted on
The tell: The order service publishes OrderPlaced and the team considers the fulfillment step "handled" because the event was published successfully. Three weeks later someone discovers a batch of orders were never fulfilled because the fulfillment consumer had a silent bug.
Fix: Publishing an event only proves the fact was announced, not that anyone acted on it. If a downstream action absolutely must happen, either make it a command with a real owner and response path, or build explicit monitoring (consumer lag, DLQ depth, rung 7) so silence is visible instead of invisible.

Pitfall 4: Making a command block on every downstream listener as if it were an event
The tell: PlaceOrder's handler is written to wait for the fraud check, the loyalty points update, and the analytics pipeline to all confirm before it returns, because "we want to be sure everything happened." Now a slow analytics consumer makes checkout slow, and an analytics outage makes checkout fail.
Fix: Only genuine command dependencies (the ones the sender's own logic actually needs to proceed) belong in a synchronous, blocking chain. Everything else, the things that merely want to know, should be listening to an event, asynchronously, on its own schedule, with its own failure handling that doesn't touch checkout.

Pitfall 5: Assuming an event can be "un sent" or corrected by publishing a rejection
The tell: A team publishes OrderPlaced, later discovers the order was invalid, and tries to publish some kind of OrderPlacedRejected or mutates the original event's meaning after the fact, expecting consumers to reconcile.
Fix: Events are immutable facts about the past, you cannot retroactively make something not have happened. Model correction as a new fact: OrderCancelled or OrderInvalidated, published after the original, which consumers fold in on top of what they already know. This is the same discipline that makes event sourcing (rung 9) coherent, the log only grows, it never rewrites.

Terms used.
Message: The generic term for a unit of data sent asynchronously between parts of a system, without a direct function call. Events and commands are both messages; they differ in intent and topology.
Event: A message describing a fact that has already happened, named in the past tense, with zero, one, or many valid consumers. Cannot be rejected, the fact is settled by the time it's published.
Command: A message instructing a specific, single owner to perform an action, named in the imperative. Has exactly one correct recipient. Can be legitimately rejected, and the sender is expected to learn the outcome.
Query: A request for information with no side effect, targeted at one owner, synchronous by nature. Mentioned here to distinguish it from both events and commands, it belongs to the request/response world, not the async messaging world this ladder covers.
Producer: The component that creates and publishes a message (event or command) into the system.
Consumer: The component that receives and acts on a message. For commands, there is exactly one intended consumer; for events, there can be any number.
Event notification: The pattern of publishing a thin event, often just an identifier and a small amount of context, and letting interested consumers fetch further detail on their own if they need it. The starting pattern for event driven systems; contrasted with event carried state transfer and event sourcing at rung 9.
Coupling: The degree to which one part of a system depends on the specifics of another. This lesson distinguishes temporal coupling (must be available at the same instant, mostly a command/synchronous call concern), ownership coupling (must know exactly who to address, a command property), and schema coupling (must agree on the shape of the data, a property both events and commands have, but which events can't renegotiate after the fact since there's no single consumer to negotiate with).

Going deeper.

Kleppmann's Designing Data Intensive Applications, chapter 11 ("Stream Processing"), opens with exactly this distinction before getting into log mechanics, it's worth reading the first few pages of that chapter alongside this lesson, because Kleppmann frames events as the natural unit of "something happened" in a way that will make rung 2's log mechanics click faster. Richardson's Microservices Patterns covers the command side in more depth when discussing service to service communication styles, including where synchronous commands and asynchronous events sit relative to each other in a typical microservices topology, useful once you're ready to see this rung applied to a real service boundary.

As you move to rung 2, hold onto one open question: once you've decided something is an event, where does it live while it waits to be consumed, and what does it mean for a consumer to "come back later" and read events that happened while it was offline? That's the log.

Check yourself.
A teammate proposes publishing ValidateShippingAddress to a topic where three different services can subscribe, and whichever one responds first wins. What's wrong with this design, in terms of the event/command distinction?

Answer
This is a command (validating a shipping address is a specific action with an expected outcome the sender needs) wired up with event topology (multiple potential responders, race to respond). A command needs exactly one owner with a defined response path, racing three services to validate the same address is nondeterministic, wastes work, and makes "who's authoritative" ambiguous. It should be a direct command to one address validation service, not a broadcast.
Why can't an event be "rejected" the way a command can?

Answer
An event describes something that has already happened, it's a fact about the past, not a request for permission. There's nothing left to negotiate by the time it's published. A consumer can choose not to act on an event, or to disagree with how it will react to it, but it cannot tell the producer "that didn't happen." Contrast with a command, which is a request for a future action that genuinely might not succeed (insufficient funds, invalid input), that failure is meaningful information the sender needs.
Two services both react to OrderPlaced by attempting to charge the customer's card. Is this a violation of the one owner rule for events, for commands, or is it fine because events can have many listeners?

Answer
This is a design bug, but not because events can't have many listeners, they can, and should. The bug is that "charge the card" is a command shaped action (exactly one correct owner, must not happen twice) that got attached to an event as if any listener reacting was fine. The fix isn't to restrict who can listen to OrderPlaced, it's to make sure only one service (the payment service) treats hearing that event as its cue to issue the ChargeCard command, and that command itself has a single owner.
Why is "the producer doesn't know who's listening" both the main benefit of events and the source of one of their biggest operational risks?

Answer
It's the benefit because it's what allows consumers to be added, removed, and evolved without ever touching the producer's code, true decoupling. It's the risk because it means the producer has no natural way to detect when a listener silently stops working; nobody is "waiting for a response" the way a command sender is, so a dead or broken consumer can go unnoticed until someone observes the downstream symptom (missing fulfillments, missing fraud checks) rather than the direct cause.
A new engineer says: "Async and event driven are the same thing, a command sent over a queue instead of an HTTP call is basically an event." What's the flaw in that statement?

Answer
Transport (sync HTTP vs. async queue) and message semantics (command vs. event) are independent axes. You can send a command asynchronously (queue up ChargeCard, still exactly one owner, still expects a definite outcome the sender eventually needs to learn) without it becoming an event. What makes something an event is the fact/broadcast/no rejection shape, not the wire it travels over. Conflating the two leads to designing async commands as if "fire and forget, whoever picks it up is fine" were acceptable, which reproduces Pitfall 2's double charge bug.

TL;DR.

An event is a fact about the past, past tense name, broadcast to zero to many listeners, immutable, and un rejectable, because it's already true. A command is an order about the future, imperative name, aimed at exactly one owner, and capable of failing in a way the sender needs to know about. The fastest diagnostic is grammar (past tense vs. imperative) backed by two questions: how many correct recipients does this have, and does the sender need the outcome to proceed? Get the shape right at design time, don't let a command masquerade as an event to feel "more decoupled," and don't let an event get treated like it has a guaranteed, single responder. Everything from here up the ladder, the log a message lives in, delivery guarantees, idempotency, sagas, is machinery for moving these two shapes around correctly, so the shape has to be right first.


Part 6. The Log Kafka Mechanics.

The Log: Kafka Mechanics.
A topic is a book that only grows: partitions are chapters, offsets are page numbers, and each consumer group keeps its own bookmark.

Tier: 2/10 The Log Lesson handle:

Intuition.

Rung 1 gave you the vocabulary: events are facts, commands are orders. This rung asks a more mechanical question, when you "publish an event," where does it actually go, and what does "reading" it mean?

The everyday mental model for messaging is a queue: you put something in, a worker takes it out, and it's gone. That model is wrong for Kafka, and the wrongness matters. A Kafka topic is not a queue. It's a log, an append only sequence of records that sits on disk and does not get shorter when you read it. Reading a log is like reading a book: you can start on page one, you can start on page 400, you can read it twice, and none of that changes what's printed on the pages. Every pattern in the rest of this guide, replay, idempotent consumers, event sourcing, ordering, is a consequence of that one design choice. If you don't have the log model solid, the later rungs will feel like arbitrary rules instead of things that follow logically.

What's actually happening.

A topic is a named log, split into partitions. When you create a topic, you don't get one file, you get N independent, ordered, append only logs called partitions. Each partition is its own log, on its own set of disks, potentially on a different broker (Kafka server) than its siblings. The topic is just the name that groups those partitions together.

A partition is append only and immutable. Producers write records to the end of a partition. Once written, a record's position never changes. There's no update in place, no delete a specific record. This is the same trick a write ahead log (WAL) or a git commit history uses: append only structures are cheap to write sequentially, cheap to replicate, and trivial to reason about, because history never rewrites itself.

An offset is a record's position within its partition. It's just an integer, 0, 1, 2, 3., assigned in write order, unique within that partition (not unique across the whole topic; partition 0's offset 42 and partition 1's offset 42 are unrelated records). The offset is how you address "give me the record at this exact position," the same way a page number addresses a spot in a book.

Ordering is guaranteed within a partition, not across partitions. Kafka appends records to a partition strictly in arrival order, and any consumer reading that partition sees them in that same order. But two different partitions have no relationship to each other's ordering, they're independent logs being written and read independently. (This becomes the whole subject of Rung 6; for now, just absorb that "ordering" is a per partition promise, never a topic wide one.)

Producers choose a partition per record, usually via a key. If a record has a key (e.g. customer id), Kafka hashes the key to deterministically pick a partition, so every record with that key lands in the same partition, in write order, forever. That's the mechanism, not yet the design question of which key to choose (Rung 6 territory). Keyless records get spread round robin for load balance, with no ordering promise between them at all.

Reading does not delete. This is the single biggest departure from a queue. A traditional message queue (think classic RabbitMQ semantics) treats "delivered and acked" as "gone", the message is removed once a consumer has it. A Kafka partition doesn't care who has read what. The data sits there regardless of how many consumers have looked at it, until retention policy removes it (see below). Multiple independent consumer groups can each read the same topic from the beginning, in parallel, and none of them affects what any other group sees.

Consumers track their own position, the broker doesn't push, consumers pull. Because reading doesn't mutate the log, something has to track "how far has this consumer gotten." That's the consumer's job, not the broker's: a consumer holds a current position in memory (the next offset it will fetch) and periodically commits that offset back to Kafka as a durable checkpoint. The committed offset and the current position are different things, current position is "where I am reading from right now, in this process's memory"; committed offset is "the last position I told Kafka I've durably finished processing." If a consumer crashes after advancing its in memory position but before committing, it will reprocess those in between records on restart. That gap is the origin of at least once delivery, which Rung 3 builds on directly.

Consumer groups share the read load, one partition per consumer at a time. A consumer group is a named set of consumer instances that divide up a topic's partitions among themselves, each partition is assigned to exactly one consumer within the group at a time, so the group as a whole processes every partition, but any single partition is never read concurrently by two members of the same group. Different groups are fully independent of each other; the "same partition, same order" guarantee applies per group, not globally. This is also why you can't usefully have more active consumers in a group than partitions in the topic, the extras sit idle, because there's nothing left to assign them.

Rebalancing reassigns partitions when group membership changes. When a consumer joins or leaves a group (crash, deploy, scale up), Kafka triggers a rebalance: partitions get redistributed among the remaining/new members. During a rebalance, consumption pauses briefly while ownership is resolved. The practical implication: a consumer must expect to lose and gain partitions over its lifetime, and must not assume it "owns" a partition permanently, its committed offsets are what let a different consumer instance pick up a reassigned partition without reprocessing from scratch (mostly, see Rung 3 for why "mostly" is doing real work in that sentence).

Retention decides when old records actually disappear. A log that only grows would eventually fill every disk on earth, so Kafka gives you two retention strategies, and topics can only use one:
Time/size based retention, delete whole segments of the log older than N days (or once the partition exceeds N bytes), regardless of content. This is the default and the right choice for event streams where old facts stop being useful ("orders placed more than 7 days ago").
Log compaction, instead of deleting by age, Kafka keeps only the most recent record for each key, discarding older records with that same key. This turns the log into something closer to a durable key value store: you can replay it from the start and end up with current state, not full history. Compaction is what makes a topic usable as a changelog for a table (this becomes relevant for CDC in Rung 5).

A tombstone is how compaction expresses deletion. Since compaction keeps "latest per key," how do you delete a key entirely? You publish a record with that key and a null value. Compaction treats a null value record as a signal to eventually remove all records for that key, including the tombstone itself, after a grace period. It's the log's equivalent of a delete statement, but it still has to be logged as a fact first, you can't silently rewrite history, you can only publish a new fact that says "this key is gone now."
Common misconception: "Kafka is a message queue, just a faster one." It is not. A queue's job is to hand a message to exactly one worker and discard it. A Kafka partition's job is to preserve an ordered history that any number of independent readers can traverse at their own pace, replay, or ignore. The queue style "one consumer, one delivery, then gone" behavior you might want is something you build on top of the log using consumer groups and offset commits, it isn't what the log does by default.

The workflow (copy this).

When you're handed a new event stream to design or reason about, work through these questions in order, each one only makes sense once the prior one is answered:
What's the topic, and what fact does one record represent? (e.g. topic, one record = "this order transitioned to this status.")
Does this data need a key, and if so, what is it? If you need same entity records to stay in relative order, they need the same key (Rung 6 goes deep on choosing it well; for now, the rule of thumb is "the entity whose history must stay ordered").
How many partitions? More partitions = more parallelism (more consumers can work concurrently), but also weaker cross record ordering and more per partition overhead. Start with a number that gives you real headroom for consumer parallelism without going absurd (tens, not thousands, for most workloads).
Retention or compaction? Ask: "do I need the full history, or just the latest state per key?" History becomes time/size retention. Latest value as changelog becomes compaction.
One consumer group or several? Each independent use of the stream (e.g. "billing reacts to this" vs "analytics ingests this") should be its own consumer group, because groups don't affect each other's read position at all.
What does the consumer do on restart? Decide explicitly whether it resumes from its last committed offset (normal case), or needs to seek to a specific point (start of retention window, a specific timestamp, or the very beginning), this is a real API decision (earliest/latest/explicit seek), not an afterthought.

Two independent consumer groups read the same immutable log at their own pace, reading never removes anything.

Produce the artifact.

Write a one page design note (plain text or markdown, no code needed) for a topic called, covering:
One sentence defining the fact one record represents.
Your partition key choice and a one line justification (what stays ordered, and why that ordering matters to a real consumer).
Partition count with a one line justification tied to expected consumer parallelism.
Retention choice (time/size vs compaction) with a one line justification.
A short table listing every consumer group you'd expect (e.g., ), and for each: does it need history or just latest state, and does it resume from committed offset or need a special seek behavior on first run.

This artifact is deliberately small, the goal is to prove you can walk the six question workflow above on a fresh scenario, not to produce Kafka configuration.

Pitfalls.
Treating offset commit as "processing complete." Committing an offset only tells Kafka "don't redeliver this to me by default." If your commit happens before your business logic finishes (or in a different transaction than your business write), a crash between the two leaves you either skipping work or double processing it. This is exactly the seam Rung 3 and Rung 4 exist to close, don't try to solve it yet, just notice the seam now.
Assuming more partitions is free. Partitions aren't just a "more parallelism" knob; each one is overhead (open file handles, replication traffic, memory on the broker) and each one weakens ordering guarantees relative to fewer partitions. Picking partition count is a real tradeoff, not a maximize it decision.
Choosing a key that creates a hot partition. If 80% of your traffic shares one key value (e.g. keying warehouse events by warehouse id when one warehouse does most of the volume), that one partition becomes a bottleneck no amount of adding consumers can fix, because only one consumer per group can ever read one partition at a time.
Expecting compaction to delete history immediately. Compaction runs periodically on closed log segments, not synchronously on write, "latest value only" is eventually true, not instantly true. A consumer reading mid compaction can still see old values for a key.
Confusing "committed offset" with "current position" when reasoning about failure. They diverge exactly at the moment that matters, a crash. Always ask "what's committed" when asking "what will be redelivered," not "what has this process seen."

Terms used.
Topic, a named stream, implemented as a set of partitions.
Partition, one append only, ordered log within a topic; the unit of ordering and parallelism.
Offset, a record's integer position within its partition.
Producer / Consumer, the process writing records / the process reading them.
Consumer group, a named set of consumers that divide a topic's partitions among themselves; each partition is owned by one member of the group at a time.
Committed offset, the durably recorded "I've finished through here" checkpoint for a consumer group on a partition.
Current position, the in memory next offset to fetch tracked by a running consumer; not yet durable.
Rebalancing, reassignment of partition ownership within a consumer group when membership changes.
Retention, deletion of records after a time/size threshold, regardless of key.
Log compaction, retention strategy that keeps only the latest record per key instead of deleting by age.
Tombstone, a null value record for a key, signaling compaction to eventually remove that key's history.
Broker, a single Kafka server; a cluster is many brokers, each hosting some partitions.

Going deeper.

Kleppmann, Designing Data Intensive Applications, ch. 11 ("Stream Processing") frames the log as a generalization of the write ahead logs used inside databases for replication, the same append only log idea that keeps a database replica in sync is what keeps Kafka consumers in sync with a topic. That framing is worth sitting with: it's why "the log is the source of truth, and a database table is just one materialized view of it" (Rung 9's territory) isn't a metaphor, it's closer to literally what CDC tools do (Rung 5).

If you want to go past this lesson's scope: the actual replication mechanics (leader/follower partitions, ISR, in sync replica sets, and how a cluster tolerates broker failure) live in the message queues guide referenced at the top of this ladder, not here, this rung deliberately stays at "what a single logical partition does," not "how Kafka keeps that partition durable across machines."

Check yourself.
Why is it wrong to say "Kafka deletes a message once it's been consumed"? What actually determines when a record disappears?
Two consumers are in the same consumer group, reading a 4 partition topic. A third consumer joins the group. What happens, and what is that event called?
You publish records for on Monday and Tuesday. Are you guaranteed they're read in that order? What has to be true about your producer's key choice for that guarantee to hold?
What's the difference between a consumer's "current position" and its "committed offset," and why does that gap matter after a crash?
You need a topic that always reflects each customer's current shipping address, replayable from scratch to rebuild that mapping. Retention or compaction, and why?

Answers
It's wrong because reading a partition never removes anything, records disappear only via retention (age/size cutoff) or compaction (superseded by a newer record with the same key). Any number of consumer groups can read the same records independently; consumption has no effect on the log's contents.
A rebalance is triggered: the group's partitions get redistributed among all three consumers (each still owning at most, and now likely fewer, partitions than before), and consumption on affected partitions pauses briefly while the new assignment is settled.
Yes, but only if both records share the same key, same key always hashes to the same partition, and within one partition, write order is preserved and delivered in that order. If they were keyless (round robin partitioning), no ordering guarantee would exist between them.
Current position is the in memory "next offset I'll fetch," updated as the consumer processes records but never persisted until committed. Committed offset is the last position durably checkpointed back to Kafka. On crash, anything advanced in current position but not yet committed gets redelivered on restart, that gap is the mechanical reason at least once delivery exists.
Compaction, you want "latest value per key" (per customer id), not full history, and you want it replayable to rebuild the mapping from scratch, which is exactly compaction's use case (a changelog you can replay into current state).

TL;DR.

A Kafka topic is a set of append only, ordered logs called partitions, not a queue, reading never deletes. Offsets number a record's position within its partition; producers pick a partition (usually via key hashing, which is also your ordering lever); consumers pull and track their own progress, distinguishing an in memory current position from a durably committed offset. Consumer groups split partition ownership among their members and rebalance when membership changes. Old data leaves only through retention (age/size) or compaction (latest per key, with tombstones marking deletion), never through being read.


Part 7. Delivery Guarantees.

Delivery Guarantees and the Exactly Once Myth.
You can't have exactly once delivery across independent systems, you can only fake the outcome with at least once delivery plus a handler that shrugs at duplicates.

Tier: 3/10 Delivery Truths Lesson handle:

Intuition.

Imagine you text a friend "I'm outside." You don't get a delivery receipt. Do you text again? If you don't, and the first text got lost, your friend never comes out. If you do, and the first text arrived fine, your friend gets two texts, mildly annoying, but not catastrophic.

That's the entire design space of message delivery, compressed into one everyday choice. Send once and hope (you might lose the message). Send until confirmed (you might send twice). There is no third option where you always send exactly once and never lose it, not because engineers haven't tried hard enough, but because of a hard limit on what a network can promise you.

This lesson is about naming that limit precisely, refusing the marketing term "exactly once" at face value, and describing the actual, honest contract that production systems run on.

What's actually happening.

The three delivery semantics.

When a producer sends a message and a consumer processes it, three things can happen to any given message, from the consumer's point of view:
At most once, the message is delivered zero or one times. If anything goes wrong, it's just dropped. Nobody retries.
At least once, the message is delivered one or more times. If anything is uncertain, the sender retries, so you might get duplicates, but you never silently lose a message.
Exactly once, the message is delivered precisely one time, always. No drops, no duplicates.

At most once is what you get for free if you do nothing extra: send it, don't wait for confirmation, don't retry. At least once is what you get if you add retries on any doubt. Exactly once is the one everyone wants and the one that, across independent systems, does not exist.

Why exactly once delivery is impossible in general.

The impossibility isn't a Kafka limitation or a bad engineering limitation. It comes from a structural fact: a network can lose or delay both requests and their acknowledgments, and a receiver cannot distinguish "this is the first time I've seen this work" from "I already did this work, and my earlier acknowledgment got lost."

Walk through the failure window concretely. A consumer:
Receives a message.
Processes it (say, charges a credit card, or writes a row).
Sends an acknowledgment (an offset commit, an ack, an HTTP 200) back to the sender.

Now ask: what happens if the consumer crashes between step 2 and step 3?

From the sender's perspective, no ack arrived, so the safe assumption is "it might not have been processed, resend." From the consumer's perspective, the work was done. If the sender resends and the consumer processes again, that's a duplicate. If the sender doesn't resend, hoping to avoid the duplicate, and the work actually was lost (crash happened before step 2), you've now silently dropped the message, the at most once failure mode, dressed up as caution.

There is no timeout, no retry count, and no protocol tweak that lets the sender ask "did you actually finish, or not?" and get a reliable answer, because the ack itself can be lost too, recursively, forever. This is a special case of a much older, more general result in distributed systems (related to the "Two Generals Problem"): you cannot achieve guaranteed agreement over an unreliable channel with a finite number of messages. Every real system resolves this by picking a side: drop on doubt (at most once) or retry on doubt (at least once). There is no third side.
Common misconception: "Kafka supports exactly once, so if I use it I don't need to think about duplicates." Kafka's exactly once semantics (EOS) guarantee exactly once processing within Kafka, for a consume transform produce pipeline that reads from Kafka and writes back to Kafka, using transactions and idempotent producers. The moment a side effect crosses the Kafka boundary, an HTTP call, a database write in a different system, an email send, that guarantee stops applying. The boundary you actually care about (did the charge happen exactly once?) is almost never fully inside Kafka.

What Kafka's "exactly once" actually buys you.

It's worth being precise here because the vocabulary is where the myth hides. Kafka gives you two separate mechanisms that combine into EOS:
Idempotent producer, each producer gets a producer ID and a sequence number per partition. If a produce request is retried (because an ack was lost), the broker recognizes the sequence number it already has and discards the duplicate. This solves duplicate writes into Kafka caused by producer side retries.
Transactions, a set of writes (to one or more partitions) plus a consumer offset commit can be wrapped in a transaction that either all becomes visible to downstream consumers or none does. This is what lets a "read from topic A, write to topic B, commit my offset on A" pipeline behave as one atomic unit, even across a crash and restart.

Put together: a Kafka to Kafka streaming job (like Kafka Streams) can genuinely process each input record's effect exactly once, as observed by another Kafka consumer reading with read committed isolation. That is a real, useful guarantee, it is just narrower than the phrase "exactly once" implies to anyone who hasn't read the fine print. The moment your pipeline's last step is "call the payments API" or "write to Postgres," you are back outside Kafka's transactional boundary, and the crash between process and ack window from the previous section is back in play.

Kafka's exactly once machinery covers producer becomes broker and broker becomes consumer offset; it stops at the external system boundary.

The honest contract: at least once + idempotent handling.

Since exactly once delivery isn't available for anything that leaves Kafka's transactional world, production systems converge on a different, achievable goal: exactly once outcome, built from at least once delivery plus a handler that is safe to run twice.

The shape of the deal:
The transport layer (Kafka, SQS, a webhook retrier) is configured for at least once: it retries on any doubt, so messages are never silently dropped.
The consumer is written so that processing the same message twice produces the same result as processing it once, it is idempotent.

If both halves hold, the observable outcome, the state of your database, the fact that the customer was charged once, is indistinguishable from true exactly once, even though the delivery underneath it was at least once with duplicates suppressed by the handler. This combination is often called effectively once: not a delivery guarantee, but a property of the system as a whole once you account for what the handler does with duplicates.

This is the pivot point of the whole lesson, and it's why Rung 4 exists immediately after this one: idempotency isn't a nice to have hardening step you add later. It is the other half of the only delivery strategy that actually works. At least once without an idempotent consumer is just a system that duplicates side effects under load and calls it reliability.

Choosing at most once anyway.

At most once isn't always wrong. It's the right choice when a dropped message is cheaper than a duplicate and idempotency is hard to build, telemetry pings, best effort metrics, ephemeral UI notifications where a missed one just means slightly stale data, not a lost fact. The mistake is defaulting to at most once by accident (no retry logic, because nobody thought about it) rather than choosing it deliberately for a domain that tolerates loss.

The workflow (copy this).

When you're deciding what delivery guarantee a given message flow needs, walk this checklist in order:
Name the side effect. What actually happens when this message is processed, a DB write, a charge, an email, a log line? Side effects that are expensive to duplicate (charging money) need a different answer than side effects that are cheap to duplicate (updating a "last seen" timestamp).
Ask: is losing this message worse, or is duplicating it worse? If losing it is catastrophic and duplicating it is annoying but fixable becomes at least once. If duplicating it is catastrophic and losing it is tolerable becomes you likely need at least once plus idempotency (not at most once, see step 4).
Default to at least once at the transport layer. Nearly every real business fact (an order placed, a payment captured, an inventory decrement) is one where silent loss is worse than a duplicate delivery. Configure producers and consumers to retry on ambiguous failures (timeouts, unclear acks) rather than give up.
Push the "don't duplicate the effect" problem down to the handler, not the transport. Don't try to solve duplicates by making delivery more clever (there is no cleverness that fixes this at the transport layer, per the impossibility argument above). Make the handler idempotent instead, this is Rung 4's whole job.
Reserve at most once for effects where loss is genuinely cheap. Confirm this with whoever owns the business consequence, not just engineering judgment, "is it OK if we occasionally drop one of these" is a product/business question as much as a technical one.
If you're using Kafka Streams or a Kafka to Kafka pipeline, ask whether the entire chain stays inside Kafka. If yes, EOS transactions are worth turning on, you get a real exactly once guarantee for free. If any hop leaves Kafka (an API call, a non Kafka DB), EOS doesn't cover that hop, and you're back to the idempotent consumer contract for it.

Produce the artifact.

Take one asynchronous flow from a system you know (or are designing), e.g., "order placed becomes inventory reserved," "payment captured becomes receipt emailed," "user signup becomes welcome sequence triggered." Write a short decision record, in your own words, covering:
What is the side effect on the consuming end?
Which is worse for this specific effect: losing the message, or duplicating it? Say why in one sentence.
What delivery guarantee does the transport give (or will you configure it to give), at most once or at least once? Name the mechanism (retry on timeout, ack then process vs process then ack, etc.).
If at least once: what makes the handler safe to run twice? (You don't need the full idempotency design yet, that's Rung 4, just name whether natural idempotency exists, e.g. "setting quantity to 5" is naturally idempotent, "incrementing quantity by 5" is not.)
If this flow ever touches a system outside your message broker (a payment gateway, a third party email API), explicitly note that no broker level "exactly once" setting protects that hop.

Keep it to a few sentences per point. The goal is forcing the at most once vs at least once decision to be a stated, deliberate choice rather than whatever the default library behavior happens to do.

Pitfalls.
Treating "exactly once" in a vendor's marketing as literal end to end truth. Always ask: exactly once between which two boundaries? Kafka to Kafka is not the same claim as producer to database.
Choosing ack then process instead of process then ack. If a consumer acknowledges a message before finishing the work (common when people want to "clear the queue fast"), a crash after the ack means the message is gone forever with the work half done, a silent at most once failure hiding inside a system that thinks it's at least once. The safe order is: do the work, persist its result, then acknowledge.
Assuming at least once means "duplicates are rare, so it's fine." Duplicates aren't a rare edge case to shrug off, under real failure conditions (broker rebalances, consumer restarts, network blips, retried HTTP calls), they are routine. Design for "this will definitely happen sometimes," not "this could theoretically happen."
Building idempotency as an afterthought instead of a day one requirement for at least once flows. If you ship the happy path first and plan to "add dedup later," every day between now and later is a day duplicates can happen for real, with real consequences (double charged customers, doubled inventory decrements).
Confusing message level idempotency with transport level deduplication. Kafka's idempotent producer dedups retries of the same producer session writing to the same partition. It does not dedup two different producers sending logically the same business event, or a consumer that reprocesses a message after redeploying with a reset offset. Handler level idempotency has to cover cases the transport can't see.

Terms used.
At most once, a delivery guarantee where a message may be delivered zero or one times; failures result in silent loss, never duplication.
At least once, a delivery guarantee where a message may be delivered one or more times; failures result in possible duplication, never silent loss.
Exactly once, the (generally unachievable across independent systems) guarantee that a message is delivered precisely once, with neither loss nor duplication.
Exactly once semantics (EOS), Kafka's specific mechanism (idempotent producer + transactions) that delivers a real exactly once guarantee for consume transform produce pipelines that stay entirely within Kafka.
Idempotent producer, a Kafka producer feature that assigns sequence numbers per partition so the broker can detect and drop duplicate writes caused by producer retries.
Effectively once, the practical outcome of combining at least once delivery with an idempotent consumer: duplicates may be delivered, but processing them has no additional effect, so the observable result matches exactly once.
Idempotent handler/consumer, a message handler designed so that processing the same message more than once produces the same end state as processing it once (full treatment in Rung 4).
Ack (acknowledgment), a signal from a consumer (or downstream system) back to a sender confirming a message was received/processed, used to decide whether a retry is needed.
Two Generals Problem, the classical distributed systems thought experiment showing that two parties cannot reach guaranteed mutual agreement over a channel that can lose messages, using any finite number of messages, the root cause of why exactly once delivery can't be engineered away.

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 11 ("Stream Processing"), the section on exactly once semantics lays out precisely which failures EOS does and doesn't cover, and is the canonical source for the "effectively once" framing used here.
Confluent's documentation on Kafka's idempotent producer and transactional APIs describes the sequence number and transaction coordinator mechanics referenced above in more implementation detail than this lesson covers.
The Two Generals Problem (a classic distributed computing result, not tied to any one vendor) is worth reading independently if the impossibility argument in this lesson feels hand wavy, seeing it proved formally for a simplified case makes the "there is no third option" claim concrete rather than asserted.

Check yourself.
Why is "exactly once delivery" impossible across two independent systems connected by an unreliable network, in your own words?

AnswerA receiver can't distinguish "I'm seeing this for the first time" from "I already processed this and my ack got lost", and the ack itself can be lost too, recursively. There's no protocol that closes this gap, so every system must choose between risking loss (don't retry on doubt) or risking duplication (retry on doubt). No option delivers a message precisely once, always.
What does Kafka's exactly once semantics (EOS) actually guarantee, and where does that guarantee stop applying?

AnswerEOS guarantees exactly once processing for a pipeline that reads from Kafka, transforms, and writes back to Kafka, using an idempotent producer plus transactions spanning the writes and the offset commit. It stops applying the moment a side effect leaves Kafka, an external API call, a write to a non Kafka database, because that hop is outside the transactional boundary EOS controls.
What is "effectively once," and what two ingredients does it require?

AnswerEffectively once is an outcome, not a delivery guarantee: the observable result looks like exactly once even though delivery underneath was at least once. It requires (1) at least once delivery at the transport layer, so nothing is silently lost, and (2) an idempotent consumer/handler, so that duplicate deliveries don't change the end result.
Why is "ack then process" dangerous in an at least once system?

AnswerIf the consumer acknowledges before finishing the work, a crash after the ack but before (or during) the work means the sender believes the message was handled and won't retry, but the work never completed. This silently reintroduces loss inside a system that was supposed to guarantee at least once. The safe order is do the work, persist the result, then ack.
A telemetry pipeline sends "user clicked button" pings and occasionally drops one under load with no retry. A payments pipeline sends "capture this charge" messages and retries aggressively on any timeout. Which delivery semantic is each using, and is that a defensible choice?

AnswerTelemetry is at most once (no retry, silent drop), defensible because losing an occasional click ping is cheap and duplicating it (double counting an interaction) is arguably worse for analytics. Payments is at least once (retry on doubt), defensible because silently losing a charge is unacceptable, but this now obligates the payment handler to be idempotent, or customers will be double charged on retries.

TL;DR.

Exactly once delivery across independent systems is impossible, the failure window between "consumer does the work" and "sender learns it worked" can never be fully closed, so every system must choose between silently dropping messages (at most once) or occasionally duplicating them (at least once). Kafka's "exactly once semantics" is real but narrow: it holds only for consume transform produce pipelines that never leave Kafka. The production grade answer everywhere else is at least once delivery paired with an idempotent handler, which together produce an effectively once outcome, the thing people actually mean when they say "exactly once" and don't realize it.


Part 8. Idempotent Consumer.

Idempotency Keys and the Idempotent Consumer.
Being told the same fact twice should change nothing, build handlers that bounce off duplicates instead of trusting the transport to prevent them.

Tier: 4/10 The Idempotent Consumer Lesson handle:

Intuition.

Rung 3 left you with an uncomfortable but honest deal: your broker gives you at least once delivery, which means duplicates are not a bug you can engineer away, they're a certainty you have to plan for. A consumer crashes after writing to its database but before committing its offset. A network blip causes a producer to retry a publish that actually succeeded. A rebalance replays a handful of messages that were "in flight" when a consumer left the group. None of these are exotic failures. They happen constantly, in ordinary operation, on any system that runs long enough.

So the question rung 4 answers is: given that duplicates will arrive, how do you make sure they're harmless?

The answer is not "try harder to avoid duplicates." The answer is to make your handler idempotent, a fancy word for a simple property: applying the same operation twice produces the same result as applying it once. is idempotent. is not. If your handler is built entirely out of operations like the first kind, duplicates are a non event. If it's built out of operations like the second kind, duplicates are silent data corruption, and they will eventually happen to you in production, at the worst possible time, for the smallest possible reason.

This is a property you design into the handler. It has nothing to do with the broker, the topic, or the delivery guarantee. That's the whole lesson in one sentence.

What's actually happening.

Idempotency lives in the consumer, not the transport. Kafka (or any broker) cannot promise you exactly once delivery across independent systems, you covered why in rung 3. What it can promise is at least once delivery. Idempotency is how you convert "the message might arrive more than once" into "it doesn't matter that the message arrived more than once." The broker's job stops at delivery. Correctness under duplication is entirely your handler's responsibility.

Two flavors of idempotency exist, and knowing which one you have changes your design:
Natural idempotency, the operation is idempotent by its own mathematical shape, no extra bookkeeping required. Setting a field to an absolute value, upserting a row by primary key, deleting something that may already be gone, setting a flag that's already set. Replaying the same event ten times leaves the same end state as replaying it once. This is the cheapest and most robust form of idempotency, because there's no dedup state to maintain, expire, or get out of sync, the safety is structural.
Manufactured idempotency (deduplication), the operation is not naturally idempotent (an increment, an append, "charge this card," "send this email," "decrement inventory by 1") so you bolt on a mechanism that remembers "I already did this one" and skips repeats. This is where idempotency keys come in.

An idempotency key is a unique identifier for "this exact unit of work," not for "this message." The distinction matters. A naive implementation might dedup on the Kafka offset, but offsets are broker plumbing; they don't survive a topic being recreated, a producer republishing the same logical event from a different partition, or an upstream system resending the same business event through an entirely different channel (a retried HTTP call, a manual replay). The key needs to identify the fact, not the delivery. Good idempotency keys are usually minted upstream, close to where the real world event originates: an order ID, a payment intent ID, a tuple, or a UUID the client generates once and carries through every retry of the same logical request. Whoever mints the key needs to mint it exactly once per real occurrence, if the producer regenerates a fresh key on every retry, you've just moved the duplication problem upstream and the consumer's dedup table is now useless.

Scope is a design decision, not an implementation detail. Ask: is this key unique per event type? Per consumer? Per tenant? An idempotency key that's merely unique doesn't help if it collides with a key from a different table, or if two different handlers are quietly sharing one dedup table and stepping on each other's keys. The natural approach is to scope the key by the specific operation it protects, often literally a composite of in the dedup table so unrelated handlers don't collide.

The processed messages table is the standard manufactured idempotency mechanism. The pattern:
Maintain a table (processed messages or similar) with the idempotency key as a unique/primary key, maybe plus a timestamp.
On each message: in one local database transaction, (a) check whether the key is already present, and if so, skip, this is a duplicate, do nothing (or return the previously computed result); (b) if not present, do the real business write and insert the key into the processed messages table, in that same transaction.
Commit. Only then acknowledge the message (advance the consumer offset).

Why the dedup check and the business write must be in the same local transaction is the crux of this rung. If you check then write as two separate transactions, you've reintroduced a race: the consumer could write the business row, crash before recording the key, redeliver, and duplicate the write anyway, you've built dedup theater that doesn't actually dedup under the exact failure mode it exists to prevent. Same local transaction means the database's own atomicity guarantees you: either both the fact of processing and the effect land, or neither does. This is the same shape of problem as the transactional outbox you'll meet in rung 5, different direction (consuming vs producing) but identical logic: atomicity has to be enforced by one database transaction, not by hoping two separate operations happen to succeed in order.

TTLs on dedup state are a pragmatic, bounded tradeoff, not a correctness guarantee. A processed messages table that keeps every key forever grows without bound. Most systems expire keys after some window, a day, a week, however long redelivery is plausible for that message type. This is a real risk you're accepting: if a duplicate arrives after the TTL has expired its key, it will be treated as new and reprocessed. You're trading unbounded storage growth for a probabilistic (not absolute) dedup guarantee. Set the TTL by asking "what's the longest realistic gap between an original delivery and its latest possible redelivery?", a rebalance replay might be seconds; a manual replay from an operator six months later is a different animal, and no TTL will save you from that one anyway.

Idempotency at the edges is where this gets sharp, because you don't control the other side. When your handler calls out to a third party payment API or an email provider, the idempotency contract for that external write is exactly this pattern, just now spanning a network boundary you don't own:
Good payment APIs (Stripe is the textbook example) accept a client supplied idempotency key on the request and guarantee that retrying the same key returns the original result instead of double charging. You still have to generate and persist that key correctly on your side, the same "mint once per real occurrence" rule applies.
Email is often the honest exception: many providers have no idempotency key concept at all. If your handler crashes after sending the email but before committing "I sent this," redelivery genuinely resends the email. This is sometimes an accepted business risk (an extra "your order shipped" email is annoying, not corrupting) rather than a problem worth solving with more infrastructure. Knowing when not to build full idempotency machinery is part of the judgment this rung is teaching.

The workflow (copy this).

When you're handed a consumer to build or review, work through this in order:
Identify the effect. What does this handler actually change, a database row, an external API call, a side effect like sending an email? List every write.
Classify each write as naturally idempotent or not. Is it a SET/upsert/absolute value write (safe by construction), or an increment/append/"do a thing" write (needs manufactured idempotency)?
For non natural writes, define the idempotency key. What real world fact does this key identify? Who mints it, and do they mint it exactly once per real occurrence (not once per delivery attempt)?
Put the dedup check and the business write in one local transaction. If the write is a database write, this is one BEGIN.COMMIT covering both the processed messages insert and the business table write. If the write is an external API call, use that API's own idempotency key mechanism if it has one; if it doesn't, decide explicitly whether the residual duplicate risk is acceptable.
Decide a TTL for dedup state, based on the longest plausible redelivery gap for that message type, and document the accepted risk of a duplicate arriving after expiry.
Only ack/commit the offset after the transaction commits. Acking before committing reopens the exact race you just closed.

Produce the artifact.

Take one non naturally idempotent handler from a system you know (or design a plausible one, e.g., "consume OrderPlaced, decrement inventory by the order quantity, and email a confirmation"). Write out:
The idempotency key: what it is, what it identifies, and who mints it.
The scope of the dedup table (what composite key actually goes in the unique constraint).
The transaction boundary in pseudocode, show the dedup check, the business write, and the commit as one atomic unit.
One sentence on the TTL you'd choose and why.
One sentence naming which part of this handler is naturally idempotent (if any) and which part needed manufacturing.

If any step in the handler talks to an external system with no idempotency key support, name that step explicitly as an accepted risk rather than silently ignoring it.

Pitfalls.
Deduping on the broker's offset instead of a business meaningful key. Offsets identify a delivery, not a fact. They don't survive topic recreation, republishing through another channel, or a consumer reading from a different partition layout.
Checking for duplicates and writing the business row in two separate transactions. This is the single most common way teams build a processed messages table that doesn't actually protect against the crash in the middle case it exists for.
Letting the producer mint a fresh idempotency key on every retry. If retries don't reuse the original key, the consumer's dedup table can't recognize them as the same fact, and you've quietly turned a retry into a duplicate.
Acking the offset before the transaction commits. This reorders the two events that must never be reordered: durable local commit, then acknowledgment.
Assuming natural idempotency where there isn't any. looks harmless until the same message is processed twice. Always ask "if this ran twice with the same input, would the end state be identical?", if you have to think about it, it's not naturally idempotent.
Building manufactured idempotency for a case that didn't need it, or skipping it for a case that did. Not every write needs a processed messages table, a naturally idempotent upsert doesn't. But skipping it for a genuine increment/send once operation because "duplicates are rare" is how rare becomes routine at scale.
No TTL policy at all, so the dedup table grows forever, or a TTL set with no thought to the actual redelivery window, so it silently stops protecting you.

One local transaction covers both the dedup check and the business write, so a redelivered duplicate finds its key already recorded and does nothing.
Common misconception: "Kafka's idempotent producer / exactly once semantics means I don't need to worry about duplicates in my consumer." Kafka's producer idempotency and transactional guarantees protect Kafka to Kafka writes within Kafka's own boundary, they stop a producer from double writing to a topic on retry. They say nothing about your consumer's side effects on your database, an email provider, or a payment API, all of which sit outside that boundary. The idempotent consumer pattern in this lesson is what protects those.

Terms used.
Idempotent operation, an operation whose repeated application produces the same result as applying it once.
Natural idempotency, idempotency that follows from the operation's own shape (e.g., upsert by key), with no extra bookkeeping.
Manufactured idempotency / deduplication, idempotency achieved by explicitly tracking which units of work have already been processed and skipping repeats.
Idempotency key, a unique identifier for one real world unit of work, used to detect and skip duplicate processing of that same work.
Processed messages table, a durable record of idempotency keys already handled, checked and updated in the same local transaction as the business write it protects.
TTL (time to live) on dedup state, an expiry policy on stored idempotency keys, trading unbounded storage for a bounded (not absolute) dedup guarantee.

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 11, the exactly once discussion sets up why idempotent processing is the practical answer to duplicate delivery.
Richardson, Microservices Patterns, covers the idempotent consumer pattern directly, including the processed messages table shape used above.
Stripe's API idempotency key documentation is a widely cited real world example of manufactured idempotency exposed as a public contract at a system boundary, worth reading once as a concrete instance of everything in this lesson.

Check yourself.
Why can't the broker solve duplicate delivery for you, no matter how good its guarantees are?
AnswerThe broker's guarantee stops at delivery, it can promise a message arrives at least once, but it has no visibility into your handler's side effects (a database write, an external API call). Only the handler knows what "already done" means for its own effect, so only the handler can make repeats harmless.
What's the difference between deduping on a Kafka offset and deduping on a business meaningful idempotency key, and why does it matter?
AnswerAn offset identifies a specific delivery attempt within the broker's bookkeeping; it doesn't survive topic recreation, a message being republished through a different channel, or the same logical event arriving via another path. A business meaningful key (order ID, payment intent ID, client generated UUID) identifies the real world fact itself, so it correctly recognizes the "same work" regardless of how it was delivered.
Why must the dedup check and the business write happen in the same local transaction?
AnswerIf they're separate transactions, a crash between them (write succeeds, key recording doesn't) means a redelivery will duplicate the write anyway, the exact failure the pattern is meant to prevent. One local transaction makes both changes atomic: either both land or neither does.
Give an example of an operation that's naturally idempotent and one that needs manufactured idempotency, and explain the difference.
AnswerNaturally idempotent: (an absolute value set; replay leaves the same state). Needs manufacturing: (an increment; replay compounds the effect unless a dedup key blocks the repeat). The difference is whether the operation's own mathematical shape absorbs repetition, or whether extra bookkeeping is required to detect and skip repeats.
What real risk does a TTL on dedup state introduce, and how should you size it?
AnswerA key can expire before a legitimate late redelivery arrives, causing that redelivery to be treated as new and reprocessed, a duplicate slips through. Size the TTL to the longest realistic gap between an original delivery and its plausible redelivery for that message type (seconds for a rebalance replay, much longer for manual operator replays), and accept explicitly that anything beyond the TTL is unprotected.

TL;DR.

Duplicates are guaranteed by at least once delivery, so correctness under duplication has to be built into the consumer, not hoped for from the broker. Some operations are naturally idempotent (absolute sets, upserts) and need nothing extra. Others need a business meaningful idempotency key, minted once per real occurrence, checked against a processed messages table in the same local transaction as the business write, that atomicity is the whole trick. TTL the dedup state deliberately, and treat idempotency at external boundaries (payment APIs, email) as a first class design question, not an afterthought.


Part 9. Outbox And Cdc.

The Transactional Outbox and CDC.
Never write to two systems and hope, write once, to your database, and let something reliable copy the fact out afterward.

Tier: 5/10 Atomic Handoff Lesson handle:

Intuition.

You just charged a customer's card. Now you need to tell the rest of the system: publish an OrderPlaced event to Kafka so the warehouse service reserves stock, the email service sends a receipt, and the analytics pipeline counts a sale.

So you write the obvious code:

This looks fine until you ask: what happens if the process dies between the COMMIT and the publish? The order exists. No event ever goes out. The warehouse never hears about it. Or flip it: what if you publish first and the database write fails afterward, now the warehouse is reserving stock for an order that doesn't exist.

This is the dual write problem: you have two systems (a database and a message broker) that each have their own idea of "committed," and there is no way to make one atomic operation span both of them. You cannot roll back a Kafka publish. You cannot two phase commit a Postgres transaction against Kafka. Whatever order you do the two writes in, there's a crash window where they disagree.

Rung 4 solved "what if the same event arrives twice", idempotent consumers. This rung solves a problem one step earlier: how do you guarantee the event gets published at all, exactly once for every commit, with no crash window that loses it or fabricates it. The answer both patterns in this lesson converge on: stop trying to write to two places. Write to one place, your database, and have something else, running after the fact, reliably turn that write into an event.

What's actually happening.

Why "just be careful" doesn't fix it.

Some engineers respond to the dual write problem by trying to order the two writes so that failure is "less bad." Publish then commit means a crash after publish leaves a phantom event with no order behind it, worse, because now downstream systems act on something that never happened. Commit then publish means a crash after commit leaves a real order with no event, quieter, but just as broken, and now you have data silently drifting out of sync with no error anywhere.

Wrapping both in a try/catch and retrying the publish doesn't fix it either, because the retry itself can fail, or the process can die mid retry, and you're back to the same crash window, just narrower. There is no application level trick that closes this gap, because the two writes are fundamentally to two different systems with two different commit protocols. The fix has to change what you're committing, not how carefully you sequence the commits.

The transactional outbox.

The core move: don't publish to Kafka in the same breath as the business write. Instead, write the fact that you need to publish into a table in the same database, in the same local transaction, as the business write.

Both inserts are ordinary rows in the same database. A single ACID transaction either commits both or neither, there is no crash window where one exists without the other, because relational transactions are the one thing your database already guarantees atomically. You haven't touched Kafka at all yet. You've turned a cross system atomicity problem into a single system one, which your database already solves for free.

Now a separate process, the relay, reads rows out of the outbox table and publishes them to Kafka, one at a time, marking or deleting each row once the publish succeeds. If the relay crashes mid publish, it just resumes later: unpublished rows are still sitting in the table. This gives you at least once delivery to Kafka, the same honest contract from rung 3, with the crash safety coming from the database transaction, not from careful ordering of network calls. A message might get published twice if the relay crashes right after the publish succeeds but before it marks the row done, which is exactly why rung 4's idempotent consumer still matters downstream. The outbox does not remove the need for idempotency; it removes the possibility of losing the event.

Two ways to build the relay: polling vs CDC.

Polling relay. The simplest relay is a background job that does, publishes each row, then marks it published (or deletes it). It's easy to build and reason about, but it has real costs: polling introduces latency (events wait for the next poll interval), it puts continuous read load on the production database table, and if you delete rows on publish you're doing a write for every publish, churning the table.

Change Data Capture (CDC). Instead of a job that polls, CDC tools (Debezium is the standard example) read the database's own internal write ahead log, the same log Postgres or MySQL use for replication and crash recovery, and turn each committed row change into an event automatically. Since the outbox INSERT is already a row change that gets written to the WAL as part of the transaction commit, a CDC connector watching that table picks it up the moment the transaction commits, with no polling delay and no extra read load on the table. This is qualitatively the same idea as the outbox but the "relay" is generic infrastructure reading the database's own commit log instead of application code polling a table.

This matters beyond the outbox table specifically: CDC can be pointed at any table, not just an outbox, and stream every row change (insert, update, delete) as an event. That's raw CDC, turning your whole database into an event stream by tailing its transaction log. It sounds like it obsoletes the outbox pattern, but it trades one problem for another.

Outbox vs raw CDC, the contract question.

Raw CDC on your orders table gives consumers a row shaped event: "this row changed from this to that." That event is your internal schema, leaking directly to every consumer. Add a column, rename a column, change a type for an unrelated reason, every downstream consumer parsing that CDC stream can break, because they were never given a contract, just a mirror of your table.

The outbox table is itself the contract. The row you write there, event type, payload, is an event you deliberately designed to be public, versioned, and stable, decoupled from whatever your orders table's internal schema happens to look like this week. You can refactor orders freely as long as the code that writes to the outbox keeps producing the same event shape.

So the honest framing isn't "outbox vs CDC", they're not competitors. CDC is a mechanism for reliably getting committed rows out of a database. The outbox is a design decision about what those rows should mean. The strongest setup combines them: an outbox table as the intentional contract, with CDC (rather than polling) as the low latency, low overhead relay that tails it. Raw CDC on business tables is the pattern to reach for only when you deliberately want a replica or a mirror of internal state (rung 9's event carried state transfer), not when you're trying to publish a stable public event.

The workflow (copy this).

The business write and the outbox write share one transaction; the relay's publish happens later and separately, so it can safely retry.

Steps to apply this to a real system:
Identify the dual write. Find every place your code writes to your database and then separately calls out to a broker, a webhook, or another service in the same request. That's a candidate for this pattern.
Add an outbox table in the same database, same schema as your business tables. Minimum columns: an id, an aggregate/entity id (for partition key choice downstream, see rung 6), event type, a serialized payload, and a created timestamp.
Write to the outbox inside the existing transaction. No new transaction, no new connection, same BEGIN/COMMIT as the business write.
Design the payload as a public contract, not a dump of the row you just wrote. Decide now what fields consumers get and keep that stable (this sets up rung 10's schema evolution).
Build or adopt a relay. Start with a polling job if you need something running today; migrate to CDC (Debezium or your cloud provider's managed equivalent) once latency or database load from polling becomes a real cost.
Confirm the relay's publish is at least once, not best effort, it must not mark a row done until the broker has acked the publish.
Verify every consumer of these events is idempotent (rung 4) since the outbox guarantees delivery, not exactly once delivery.

Produce the artifact.

Take one real dual write in a system you know (or a plausible one: "place order" writing to a database and publishing to a queue). Produce:
A short before/after description: the current code's two separate writes, and what outbox table + relay replaces them.
The outbox table schema you'd actually create (columns, types, at minimum: id, aggregate id, event type, payload, created at, published flag or equivalent).
One paragraph stating which relay you'd start with (polling vs CDC) for this system today, and the one condition that would make you switch.
One paragraph on the payload contract: what fields you'd expose in the event vs what stays internal to the row, and why.

This is a design decision, not a full implementation, the goal is to show you can locate the dual write and design the fix, not to stand up Debezium.

Pitfalls.
Treating the outbox as solved once the row is written. The outbox guarantees the event will be published, not that it's published now. If your relay is down, events queue up in the table, that's fine, but only if you're monitoring for it.
Skipping idempotent consumers because "the outbox makes it exactly once." It doesn't. The relay can publish a row twice (crash between publish ack and mark done). At least once delivery downstream is still the contract; rung 4 still applies.
Making the outbox payload a straight dump of the business table row. That silently recreates the raw CDC contract problem, a schema change to your internal table becomes a breaking change for every consumer.
Polling too aggressively or too rarely. Too aggressive adds real load to a production table; too rare adds latency that shows up as "why didn't the warehouse hear about this order for 30 seconds."
Forgetting to clean up published rows. Whether you delete or mark and archive, an outbox table that grows forever becomes its own operational problem, index bloat, slower polls, slower CDC log replay.
Assuming CDC removes the need to design events. CDC is a delivery mechanism. It has no opinion on what a "good event" looks like, that's still your job, which is why the outbox table (a deliberately shaped row) is usually what you point CDC at, not your live business tables.
Common misconception: "CDC replaces the outbox pattern, just tail the database log and skip the extra table." CDC replaces the relay (polling vs log tailing is an implementation choice). It does not replace the decision to write a deliberately shaped, versioned event row instead of exposing your internal table schema directly to every consumer.

Terms used.
Dual write problem, the impossibility of atomically committing to two independent systems (e.g., a database and a message broker) with a single operation; whichever order you write in, a crash between the two leaves them disagreeing.
Transactional outbox, a table in the same database as your business data, written to in the same local transaction, holding events waiting to be relayed to a broker.
Relay, the process that reads rows from the outbox and publishes them to the broker, marking or removing them once published.
Polling relay, a relay implemented as a scheduled job querying the outbox table directly.
CDC (Change Data Capture), reading a database's write ahead log (WAL) to capture every committed row change as a stream of events, without querying the table.
Debezium, a widely used open source CDC connector framework that tails database WALs (Postgres, MySQL, etc.) and streams changes into Kafka.
Write ahead log (WAL), the internal, ordered log a database writes to before applying changes, used for crash recovery and replication; CDC tools read this rather than the tables themselves.
Raw/table level CDC, streaming changes directly off a business table (not a dedicated outbox), which exposes the table's internal schema as the event contract.

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 11 ("Stream Processing") covers CDC as a mechanism for turning a database into a stream of change events, and discusses the outbox style pattern of making the log the source of truth.
Richardson, Microservices Patterns, covers the transactional outbox explicitly as a named pattern for reliably publishing events from a service that owns its own database, alongside the "event sourcing" alternative (rung 9).
Debezium's own documentation is a good qualitative read on how log based CDC actually works against Postgres/MySQL WALs, without needing to run it yourself.

Check yourself.
Why can't you just wrap the database write and the Kafka publish in a try/catch with a retry and call the dual write problem solved?
AnswerBecause the crash window doesn't disappear, it just narrows, the process can still die between the two writes (or mid retry), and there's no atomic operation spanning both systems. You need the two writes to become one atomic write to one system, which is what the outbox does by moving the "event to publish" into the same database transaction as the business write.
Does the outbox pattern give you exactly once delivery to Kafka?
AnswerNo, it gives you at least once delivery, same as rung 3's honest contract. The relay can crash after the broker acks a publish but before it marks the outbox row done, causing a duplicate publish on resume. Idempotent consumers (rung 4) are still required downstream.
What's the actual difference between a polling relay and a CDC based relay?
AnswerBoth read committed outbox rows and publish them, the difference is mechanism. Polling repeatedly queries the table on a schedule, adding read load and latency. CDC tails the database's write ahead log and reacts the moment a transaction commits, with lower latency and no extra table load, at the cost of needing CDC infrastructure (e.g., Debezium).
Why isn't "just point CDC at my orders table directly" a good substitute for an outbox?
AnswerBecause it exposes your internal table schema as the event contract to every consumer. Any refactor of that table, a rename, a type change, a new column for unrelated reasons, becomes a breaking change downstream. The outbox table is a deliberately designed, stable event payload, decoupled from the internal schema.
Where does the atomicity guarantee in the transactional outbox actually come from?
AnswerFrom the database's own ACID transaction guarantee, the business table insert and the outbox table insert are two ordinary rows committed in one local transaction. The pattern doesn't invent new atomicity; it relocates the problem to a place (a single database) where atomicity is already guaranteed for free.

TL;DR.

Writing to your database and publishing to a broker are two separate commits with no way to make them atomic together, the dual write problem. The transactional outbox fixes this by writing the event as a row in your own database, in the same local transaction as the business write, so the database's own ACID guarantee covers both. A relay, either a polling job or a CDC tool like Debezium tailing the database's write ahead log, then delivers that row to the broker at least once, later and separately, where it can safely retry without losing or fabricating events. CDC is the delivery mechanism; the outbox table is the deliberate, stable contract you point it at, which is why pairing CDC with a dedicated outbox (rather than raw table level CDC) keeps your internal schema from leaking to every consumer. Idempotent consumers (rung 4) are still required, the outbox solves "never losing the event," not "never seeing it twice."


Part 10. Ordering Limits.

Ordering Guarantees and Their Limits.
Ordering is a per key promise, not a global one, pick the key that carries the ordering your domain actually needs, and design consumers to shrug at everything else.

Tier: 6/10 Order and Its Limits Lesson handle:

Intuition.

Picture a busy restaurant kitchen with ten cooks working ten separate ticket rails. Tickets on rail 3 come off in the order they were clipped there, the kitchen guarantees that much. But there is no guarantee that a ticket clipped to rail 3 at 6:01pm finishes before a ticket clipped to rail 7 at 6:00pm. If a customer's appetizer and entrée land on different rails, the entrée might hit the pass before the appetizer. The kitchen isn't broken, it was never promising cross rail ordering in the first place. It was only ever promising within a rail.

Kafka partitions are the rails. A topic's ordering guarantee is real, strong, and completely local: messages within a single partition are delivered to a consumer in the exact order they were written. Across partitions there is no guarantee at all, none, zero, not "usually," not "unless something goes wrong." Two messages sent to different partitions can arrive at their consumers in either order, and will, eventually, arrive out of order if you have enough traffic and enough partitions.

Rung 2 taught you that a partition is an append only log with offsets as page numbers. This rung is about the question that follows immediately from that fact: if only one rail has ordering, which rail does each fact belong on? Get that wrong and you'll ship a system that works perfectly in every test you write, because tests rarely have enough concurrent partitions and enough load to expose the race, and then quietly corrupts state in production the first week real traffic hits it.

What's actually happening.

The guarantee, precisely stated.

Kafka's ordering guarantee is: for a given partition, messages are appended in the order producers send them (once a send is acknowledged), and consumers read them off in that same append order. That's the entire guarantee. It does not extend to:
Across partitions of the same topic. Partition 0 and partition 1 are independent logs. There is no clock synchronizing them.
Across topics. An order placed event on orders and a payment captured event on payments have no defined relative ordering, even if one causally follows the other.
After a message leaves the happy path. A message that gets retried, sent to a retry topic, or dead lettered (rung 7) loses its place in line. Its siblings that didn't fail keep moving.
Across a repartition. If you increase a topic's partition count, the hash to partition mapping for every key changes. History written under the old partition count and new writes under the new count are not guaranteed to interleave the way you'd expect.

The guarantee you do get is strong enough to build real systems on, provided you understand exactly what it covers: same partition, same producer to broker path, no failure detours. That's it.

Partition keys are the ordering lever.

A producer doesn't choose a partition directly (usually), it chooses a key, and Kafka hashes that key to select a partition (, conceptually, the real algorithm is a bit more involved but this is the mental model). Every message with the same key lands on the same partition, and therefore is ordered relative to every other message with that same key.

This means the ordering question in system design is really a key selection question: what identity do two events need to share in order for their relative order to matter?
For an e commerce order, you probably key by order id. OrderPlaced, PaymentCaptured, OrderShipped for the same order need to be seen in that sequence by any consumer building order state. Two different orders don't need ordering relative to each other, they're independent stories.
For a bank account ledger, you key by account id. Two debits against the same account absolutely must be applied in the order they occurred, or the balance is wrong. Two debits against different accounts have no ordering relationship.
For IoT sensor readings, you key by device id. A single device's readings need to arrive in time order to compute deltas correctly; readings from different devices are independent.

The pattern: key by the aggregate whose internal state transitions must stay consistent. If Kleppmann's book has a phrase for this, it's the same idea underlying his discussion of causality, the events that need ordering are the ones with a causal relationship, and the key is how you tell Kafka which events are causally linked.

Pick the wrong key, say, keying orders by customer id when you actually needed order id ordering, or worse, no key at all (round robin, which spreads messages across all partitions for even load but destroys all ordering), and you'll get intermittent, load dependent bugs that are miserable to reproduce.

The hot partition tax.

Ordering and load balancing pull in opposite directions, and this is the central tension of this rung. The finer grained your keys, the more evenly load spreads across partitions, and the more concurrency you get. The coarser your keys, the stronger your ordering guarantee, and the more likely you are to create a hot partition, one key so busy that its partition becomes a bottleneck no amount of adding consumers can fix, because a partition can only be actively read by one consumer per consumer group at a time (rung 2).

Classic case: an e commerce platform keys events by merchant id because merchant level ordering matters for their reconciliation reports. One merchant does 80% of platform volume. That merchant's partition is now a serial bottleneck for a huge share of total traffic, while nine other partitions sit mostly idle. Adding more partitions doesn't help, the hot merchant's key still hashes to one partition.

There is no clever trick that dissolves this tension; it's a real tradeoff and the right answer depends on what ordering the domain truly needs versus what you assumed it needed out of caution. Two escape hatches worth naming honestly:
Narrow the key to what actually needs ordering. If "merchant level ordering" really only means "line items within one invoice must apply in order," key by invoice id, not merchant id, you get far more parallelism and you weren't using the coarser guarantee anyway.
Accept the hot partition and size for it. Sometimes the domain genuinely needs the coarse key (a single sequential audit log for one big account, say). In that case you provision for the one partition's throughput ceiling and stop trying to spread it, rather than fighting the constraint.

There's no rule that resolves this automatically, it is judgment about your domain's actual causal dependencies, and it's exactly the kind of decision that separates "copied a tutorial's partition key" from "understood what needed ordering."

What rebalancing and repartitioning do to your assumptions.

Consumer group rebalancing (rung 2) reassigns which consumer instance owns which partition when the group's membership changes. It does not reorder anything inside a partition, offsets and their sequence are untouched. What it can do is create a window where two different consumer instances briefly process overlapping or reordered work relative to each other if commits aren't handled carefully, and it always creates a pause while the reassignment happens. For this rung, the important fact is narrower: rebalancing does not break within partition ordering. It's a liveness/availability concern, not an ordering one.

Repartitioning (changing a topic's partition count) is the one that actually breaks ordering assumptions, and it's easy to reach for without realizing the cost. The moment you add partitions, changes for essentially every key. A key that used to always land on partition 2 might now land on partition 5. Messages for that key written before the change are stuck on partition 2's history; messages written after go to partition 5. A consumer folding those two partitions together has no guarantee about their relative order anymore, you've silently split one ordered stream into two unordered ones.

This is why production Kafka topics are usually over provisioned with partitions up front (rung 2's "size for headroom" advice) rather than resized reactively, resizing isn't free, and here specifically, it isn't safe for anything relying on key based ordering.

Designing consumers that tolerate disorder.

Even with a well chosen key, disorder happens: retries pull a message out of sequence relative to its neighbors, a producer retries a failed send and it lands later than it would have, a consumer restarts partway through a batch. A mature design treats "this arrived out of order" as an expected event, not an exception. Four real techniques, roughly cheapest to most involved:
Version or sequence numbers. Every event for an aggregate carries a monotonically increasing version (often the aggregate's own version counter, e.g. ). The consumer keeps the highest version it has applied and discards, or holds for later, anything with a version it's already passed. This turns "did this arrive out of order" from a guess into a comparison.
Last write wins on a version or timestamp. For read model projections where you only care about current state, not history, apply an incoming update only if its version/timestamp is newer than what's stored. Cheap, works well for state transfer style events (rung 9's "fat event" pattern), and quietly correct even under reordering, an old update simply loses the comparison and is dropped.
Buffering / reordering windows. The consumer holds recently arrived events in a small window and reorders them by sequence number before applying, tolerating out of order arrival up to some bounded skew. This costs latency and memory and is usually reserved for cases where LWW would lose real information (e.g., you need every intermediate state, not just the final one).
Commutative event design. Design events so that applying them in any order produces the same result, e.g., and as deltas that sum correctly regardless of application order, rather than events whose correctness depends entirely on knowing which one is "last." This is the deepest fix because it removes the ordering dependency instead of working around it, but it only fits domains where the underlying operation is genuinely commutative (counts, sums, set union style state), you can't make "cancel this order" and "ship this order" commute no matter how you phrase them.

None of these are free. Version numbers require the producer to maintain and stamp them correctly, which is its own discipline. Buffering trades latency for correctness. Commutative design constrains your domain model. The point isn't to pick one reflexively, it's to recognize, for each consumer you build, whether it actually needs strict ordering (and therefore needs the partition key discipline above) or whether it can be built to not care, which is usually the more robust and more scalable choice when it's available.

Same key always maps to the same partition, ordering exists inside that lane, not between lanes.

Within partition order is preserved end to end; interleaving between partitions is unspecified.

The workflow (copy this).

When you're deciding how to key a topic (or reviewing someone else's choice), work through this in order:
Name the events that have a causal or sequential dependency. Ask: "if a consumer saw event Y before event X, would it compute something wrong?" If no pair of events in this topic has that property, you don't need a key at all, round robin for max throughput.
Find the smallest identity that covers every such pair. Not "the customer" if "the order" is enough. Not "the account" if "the specific sub ledger" is enough. Smaller identity = more partitions get used = less hot partitioning risk.
Check the skew. Will any single key value dominate volume (a whale customer, a popular SKU, a busy device)? If yes, decide now whether that's acceptable (size for it) or whether the key needs to be split further (e.g., add a time bucket suffix to the key if strict global ordering for that entity isn't actually required, only ordering within a bounded window).
Design the consumer to double check, not assume. Even with a good key, attach a version/sequence number to events for that key so the consumer can detect and handle the rare out of order case (retries, DLQ replays) instead of silently trusting arrival order.
Decide what happens on detected disorder: drop and log (LWW), buffer and reorder, or reject and DLQ. Pick deliberately; don't leave it as undefined behavior.
Write down the ordering assumption where the next engineer will find it, a comment on the producer's key selection, or a line in the topic's schema doc, stating: "events for the same are ordered; nothing else is." This is the single most skipped step and the reason ordering bugs surface as "weird prod only issues" a year later.

Produce the artifact.

Write a one page ordering contract for one real (or realistic) topic you know, pick something like, or a topic from your own system. Include:
Topic name and its events (3 5 event types).
The partition key, and one sentence justifying why that's the smallest identity that covers every ordering sensitive pair of events on this topic.
A named hot key risk: is there a realistic key value that could dominate traffic? What's the mitigation, or is it accepted?
The consumer's disorder policy: which of the four techniques (version comparison, LWW, buffering, commutative design) does the consumer use, and why that one over the others for this domain.
One explicit non guarantee: name a pair of events on this topic (or across topics) that a naive reader might assume are ordered but are not, and state it plainly, e.g. "OrderPlaced on orders and InventoryReserved on inventory have no defined relative order even though inventory reservation is triggered by order placement."

This artifact is what a real system design doc's "ordering" section looks like, it should be checkable by another engineer in under two minutes.

Pitfalls.
Assuming topic level ordering. "It's all one topic, so it's in order" is the single most common mistake. It's only in order per partition, and unless you set (which caps your entire topic's throughput to one consumer), your topic has multiple partitions and therefore no whole topic ordering.
Keying by nothing, then being surprised by disorder. Unkeyed (round robin) production maximizes throughput and spreads load perfectly, and gives you zero ordering. Fine for truly independent events; a footgun if you assumed it would "mostly" preserve order because messages are usually fast.
Keying too coarse "to be safe." Keying everything by a single tenant ID or a constant "just in case" collapses your whole topic onto one partition, which caps throughput at whatever one partition/one consumer can do, you've traded a real design decision for an availability problem.
Trusting repartitioning to be a safe scaling knob. Bumping partition count on a live topic changes the key to partition mapping for everything going forward, silently splitting previously ordered streams. If you must repartition, plan for a cutover (new topic, drain old one, or accept a defined disorder window), don't do it live and hope.
Forgetting that retries and DLQ detours break order too. A message that fails and gets retried via a separate retry topic (rung 7) leaves its partition's sequence, its siblings keep moving while it's parked. If your consumer assumed strict order, a retried message landing later than events that logically followed it will violate that assumption. This is the rung 6/rung 7 seam: design the consumer for disorder because failure handling guarantees it eventually.
Confusing rebalancing with reordering. A rebalance pausing/reassigning partitions is a liveness concern; it does not shuffle a partition's contents. Don't diagnose ordering bugs by blaming rebalances, look at your key selection and repartition history instead.
Common misconception: "Kafka guarantees ordering", full stop, no qualifier, is the trap. Kafka guarantees ordering within a partition, for a given key, on the happy path. Every other axis (across partitions, across topics, after a retry detour, across a repartition) is explicitly unordered. Treat "Kafka preserves order" as always meaning ".for messages sharing a key that never left the happy path," and say that qualifier out loud every time, because it's the part everyone forgets under deadline pressure.

Terms used.
Partition, one append only log within a topic; the unit at which Kafka's ordering guarantee applies (rung 2).
Partition key, the value a producer supplies that determines which partition a message is hashed to; same key, same partition, every time.
Hot partition, a partition receiving disproportionate traffic because its key (or a small set of keys hashing to it) dominates volume, creating a throughput bottleneck no amount of extra partitions or consumers can relieve.
Rebalancing, a consumer group reassigning partition ownership among its members when membership changes; affects liveness/availability, not within partition order.
Repartitioning, changing a topic's partition count, which changes the key to partition hash mapping and can silently split a previously ordered stream across two partitions with no defined relative order between them.
Idempotency key / version number, a monotonically increasing marker on events for the same aggregate, letting a consumer detect and react to out of order arrival (ties to rung 4's idempotent consumer).
Last write wins (LWW), a conflict/ordering resolution strategy that applies an update only if its version or timestamp is newer than the currently stored one, discarding stale out of order updates.
Commutative event, an event whose effect (typically a delta/relative change) produces the same result regardless of the order it's applied in relative to other events on the same entity.
Round robin production, sending messages across all partitions roughly evenly with no key, maximizing throughput and parallelism at the cost of any ordering guarantee.

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 11 ("Stream Processing"), the ordering and causality discussion underpinning this rung; also see his treatment of "total order broadcast" in ch. 9 for why global ordering across partitions is a fundamentally harder (and usually unnecessary) problem than per key ordering.
Richardson, Microservices Patterns, the correlated discussion of message ordering in the context of choreographed sagas (rung 8), where losing per aggregate order can break a saga's state machine.
Kafka's own documentation on partitioning and the producer's default partitioner behavior is worth reading directly once you're picking real keys, the exact hashing algorithm and the behavior of the "sticky" partitioner for null keyed messages have version specific nuances not worth memorizing here but worth knowing exist.

Check yourself.
A topic has 6 partitions. Two events for the same order id are produced 10 seconds apart. What ordering guarantee, if any, do you have about a consumer seeing them?
Why does adding partitions to a live topic put existing ordering assumptions at risk, even though no partition's own contents get reordered?
A team keys all events by tenant id "to keep things simple and consistent." One tenant is 60% of platform volume. What's going wrong, and what's one way to fix it without abandoning tenant level guarantees where they're actually needed?
Name two different techniques a consumer could use to stay correct when it receives events out of order, and describe a scenario where each is the better fit than the other.
True or false, with justification: "If I never repartition and always key consistently, my consumer group rebalancing is safe to ignore for ordering purposes."

Answers
Guaranteed in order, same key means same partition, and within a partition Kafka preserves send order regardless of the time gap, as long as both sends succeeded on the happy path (no retry detour for either).
Because the key to partition hash mapping depends on partition count. Changing partition count changes where new messages for a given key land, while old messages for that key stay on their original partition. A consumer reading "all events for this key" now has to reconcile two partitions' histories with no defined relative order between them, the stream got silently split.
The single hot tenant id collapses onto one partition and becomes a throughput ceiling no added partitions or consumers can relieve for that tenant's traffic. A fix: narrow the key to the actual ordering sensitive unit inside a tenant (e.g., order id or account id) rather than the whole tenant, if tenant wide ordering was never actually required, only re examine and keep the coarse key where cross entity ordering within the tenant is a genuine requirement.
E.g., last write wins on a version number, best for a read model projection that only needs current state and can safely discard stale out of order updates. Vs. buffering/reordering window, best when you need every intermediate state applied in true order (e.g., a financial ledger balance) and dropping "stale" updates would lose real information.
True, for ordering specifically, rebalancing changes which consumer instance is reading a partition, not the sequence of records inside it, so it doesn't disturb the guarantee described in this lesson. (It's not "safe to ignore" for availability/liveness, a rebalance pauses consumption briefly, but that's a different concern from ordering.)

TL;DR.

Kafka orders messages within a single partition, for messages sharing a key, on the happy path, and guarantees nothing else. Partition keys are the design lever: pick the smallest identity that covers every pair of events with a real causal dependency, watch for a key value dominating volume into a hot partition, and never treat repartitioning as a free scaling knob since it silently reshuffles the key to partition mapping. Because retries, DLQ detours, and coarse keys all create real disorder, build consumers that detect and handle out of order arrival on purpose, via version comparison, last write wins, buffering, or commutative event design, rather than consumers that quietly assume arrival order equals truth.


Part 11. Poison Pills And Dlqs.

Poison Pills, Retries, and DLQs.
A message that can never succeed will happily retry forever, unless you give it, and everything queued behind it, somewhere else to go.

Tier: 7/10 Failure Lanes Lesson handle:

Intuition.

Picture a single file checkout line. Most customers scan their items, pay, and move on. One customer's card is broken, not "insert it again" broken, but genuinely, permanently broken. If the cashier's rule is "nobody advances until this transaction succeeds," the entire line stops. It doesn't matter that the next fifty people have valid cards. They're stuck behind one customer who is never going to check out.

That's a poison pill: a message your consumer will never successfully process, no matter how many times you retry it. The failure isn't transient, it's not "the database was briefly down," it's "this message is malformed," or "it references an entity that doesn't exist," or "it triggers a bug that throws on every attempt." Retrying it is not hope, it's a loop.

The fix in the checkout analogy is obvious: pull that customer out of line, wave the rest through, and deal with the broken card separately. In event driven systems that "pull aside" lane is the dead letter queue (DLQ). This lesson is about telling transient failures from permanent ones, retrying the former with patience, and giving the latter a well lit exit that doesn't block anyone else.

What's actually happening.

You already know (rung 3) that at least once delivery means your consumer will sometimes get redelivered a message it already succeeded on, and idempotency (rung 4) is how you make that safe. This lesson is the mirror case: what happens when your consumer fails to process a message, possibly forever.

Two kinds of failure, and they need opposite responses.
Transient failure: the downstream database timed out, a network blip happened, a rate limit briefly kicked in. Try again in a moment and it'll probably work. The message isn't the problem, the environment was, momentarily.
Permanent failure: the message's payload doesn't deserialize, it references a foreign key that will never exist, or processing it hits a genuine bug that will throw the same way every time. Retrying doesn't change the outcome. This is the poison pill.

The trouble is your consumer usually can't tell which kind of failure it's looking at from a single attempt. A timeout could be transient (retry works) or it could be the first sign of a message that will never process (say, it triggers an infinite loop or an out of memory condition downstream). So the practical answer isn't "detect poison pills up front", it's "retry a bounded number of times with growing patience, and if you're still failing after that, stop guessing and quarantine it."

Head of line blocking is the reason this matters at all.

Recall from rung 2 that a Kafka partition is an ordered log, and a consumer reads it sequentially, committing its offset as it goes. If message number 5000 in a partition is a poison pill and your consumer's policy is "retry in place until it succeeds," the consumer never advances its offset past 4999. Messages 5001 through 6000, which might be perfectly healthy, unrelated to whatever's wrong with 5000, sit there un consumed. If that partition carries orders for thousands of different customers, one bad order for customer A now delays every other customer sharing that partition. The queue metaphor breaks down here in an instructive way: skipping one message in a queue is trivial (pop it and move on), but skipping one message in a log while preserving your ability to retry it later, in order, without losing track of it, is the actual design problem this lesson solves.

Retry taxonomy: in place vs. retry topics.

The naive retry, catch the exception, sleep, try the same message again, right there in the main consumer loop, has two costs. First, it blocks the partition for the sleep duration (more head of line blocking, now self inflicted). Second, exponential backoff wants retry delays that grow into seconds, minutes, sometimes hours, you cannot hold a partition hostage for an hour hoping a downstream service recovers.

The common pattern is to move retries out of the main topic entirely: on failure, publish the message to a separate retry topic (sometimes staged, retry topic 30s, retry topic 5m, retry topic 1h) and commit the offset on the main topic anyway. A retry consumer reads that topic, waits out the delay, and either re attempts processing or republishes to the next, longer delay retry topic. This unblocks the main partition immediately, the main consumer's job becomes "process, or hand off to retry," never "process, or sit and wait." The tradeoff: you've now spent your ordering guarantee. The retried message will land back into normal processing later and out of its original sequence relative to whatever came after it on the main topic. That's a deliberate trade, covered further in rung 6's ordering discussion, revisited here because retries are one of the concrete ways ordering gets broken in practice.

The dead letter queue is the terminal exit.

After N retry attempts (a number you choose, 3, 5, 10; there's no universal right answer, only a tradeoff between giving transient failures more time to resolve and letting genuinely bad messages sit unresolved longer) a message that still fails gets dead lettered: published to a DLQ topic and removed from the retry cycle. This is not a delete. It's a parking lot, not a trash can.

A dead lettered message is useless for debugging unless it carries enough metadata to reconstruct what happened:
Source, original topic, partition, and offset, so you can find it in context.
The error, exception type, message, and ideally a stack trace from the failing attempt.
Attempt count / history, how many times it was retried and over what span, so you can tell "failed once, immediately dead lettered by a bug in classification" from "genuinely tried for an hour and never recovered."
Timestamps, when it first failed, when it was finally dead lettered.
The original payload, untouched, so it can be replayed once the underlying issue (a bug, a missing dependency, bad data) is fixed.

Without that metadata, a DLQ is just a graveyard, messages go in, a human has to reverse engineer why, and replay becomes guesswork. With it, a DLQ is a queue of well diagnosed tickets: read the error, fix the cause, replay the payload.

DLQs need eyes on them, or they're a silent data loss mechanism.

A message you dead letter is data you have stopped processing. If nobody alerts on DLQ depth, "poison pills get quarantined" quietly becomes "the system silently drops a growing pile of orders/payments/events and nobody notices until a customer complains." The DLQ pattern only delivers on its promise, no message lost, no partition blocked, if depth and age are monitored (alert on non zero depth, alert harder on depth that's growing, alert on messages that have sat for longer than your SLA allows) and there's an actual replay procedure someone owns.

The workflow (copy this).

One message's failure path from first attempt to human diagnosed replay, the main partition never blocks while this plays out.
Classify the failure, don't just catch the exception. At minimum separate "infrastructure looking" errors (timeout, connection refused, 5xx from a dependency) from "this message looks wrong" errors (deserialization failure, validation failure, missing required reference). Treat the former as retry candidates and consider dead lettering the latter faster, no amount of retrying fixes a malformed payload.
Retry with backoff, off the main partition. Publish to a retry topic (or staged retry topics) rather than blocking in place. Commit the main offset regardless, the message's fate is now tracked by the retry topic, not by holding up the partition.
Bound the retries. Pick a max attempt count and a backoff schedule up front. This is a judgment call, not a formula, balance "give transient failures a real chance to clear" against "don't let a bad message loiter for a day before anyone notices."
Dead letter with full context. On exhausting retries, publish to the DLQ with source topic/partition/offset, the error, attempt history, and the untouched original payload. Never dead letter with just "it failed", that tells the human nothing.
Alert on DLQ depth and age, not just on the fact that a DLQ exists. A DLQ with monitoring is a safety net; a DLQ without monitoring is a slow leak.
Build (or buy) a replay path. Fixing the root cause without a way to feed the DLQ'd payload back into normal processing means you diagnosed the problem but didn't actually recover the data.

Produce the artifact.

Design the failure handling policy for one consumer in a system you know (real or hypothetical, an order processing consumer, a payment webhook handler, whatever you have context for). Write down, concretely:
Failure classification, list 3 4 concrete error types this consumer can hit, and mark each as transient (retry) or permanent (dead letter fast). Be specific: not "database error" but "connection timeout to orders db" vs. "foreign key violation: customer id not found."
Retry policy, max attempts and the backoff schedule (e.g., 5 attempts at 30s, 5m, 30m, 2h, 12h). Justify the ceiling: what's the longest you're willing to let a truly transient failure keep retrying before you'd rather a human looked at it?
DLQ message schema, the exact fields you'll attach (source topic/partition/offset, error type + message, attempt count, first failed and dead lettered timestamps, original payload). Write it as a small JSON shape.
Alerting rule, the specific threshold ("page if DLQ depth 0 for longer than 15 minutes" or "alert if any message has aged past 24h in the DLQ", pick one that fits your consumer's criticality) and who/what gets paged.
Replay procedure, one paragraph on how a dead lettered message gets back into the main flow once the cause is fixed (manual re publish? an admin tool? automatic replay after a schema fix?).

This is a short design doc, not code, the point is to force the classification and the numbers, which is where hand waved DLQ designs usually fall apart.

Pitfalls.
Retrying in place inside the main consumer loop. Sleeping and re attempting the same message on the partition you're consuming blocks every message behind it, you've recreated head of line blocking on purpose, in the name of "handling" it.
No cap on retries. "Retry until it works" is indistinguishable from "block this partition forever" when the message is genuinely a poison pill.
Dead lettering without enough metadata to act on it. A DLQ entry that's just the raw payload and no error forces someone to re run processing manually just to find out why it failed, you've thrown away the one piece of information you had at the moment of failure.
Treating the DLQ as a trash can. If nothing monitors depth, dead lettering silently becomes data loss, the system looks healthy (no blocked partitions, no throughput drop) while dropping messages in the background.
No replay path. Diagnosing and fixing the bug that caused dead lettering is half the job. If there's no mechanism to feed the parked payload back through, the fix doesn't recover the data that already failed.
Treating every exception as permanent (or every exception as transient). Over retrying validation failures wastes cycles and delays visibility into real data problems; dead lettering on the first timeout throws away messages that would have succeeded on attempt two.
Forgetting retries break ordering. A message pulled out to a retry topic and reprocessed later lands out of sequence relative to messages that were behind it on the main partition. If your consumer or domain depends on strict per key ordering, a retried message can arrive after events that logically followed it, plan for that (versioning, idempotent/commutative handlers) rather than being surprised by it.
Common misconception: "A DLQ means no message is ever lost." A DLQ means no message is silently dropped by the transport, but it absolutely can be lost in practice if nobody watches it, nobody diagnoses it, and it ages out past a retention window nobody was tracking. The DLQ is necessary but not sufficient; the alerting and replay procedure are what actually make the "no message lost" promise true.

Terms used.
Poison pill, a message that fails deterministically on every processing attempt; retrying it changes nothing.
Transient failure, a failure caused by momentary environment conditions (timeout, brief outage, rate limit) that a later retry will likely clear.
Permanent failure, a failure caused by something about the message itself (malformed payload, invalid reference, a bug triggered every time) that retrying cannot fix.
Head of line blocking, when one stuck message at the front of an ordered queue/partition prevents everything behind it from being processed.
Retry topic, a separate topic (sometimes several, staged by delay) that holds failed messages awaiting a backoff delayed re attempt, used to avoid blocking the main partition.
Backoff, increasing the delay between successive retry attempts (e.g., 30s, 5m, 1h) to give transient conditions time to clear without hammering a struggling dependency.
Dead letter queue (DLQ), a terminal topic/queue for messages that exhausted their retry budget, holding enough metadata (source, error, attempt history, original payload) to diagnose and replay them.
Replay, re submitting a dead lettered message's original payload back into normal processing after the root cause has been fixed.

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 11, discusses fault handling in stream processing and the tension between at least once delivery and ordered, exactly once feeling outcomes, the backdrop this lesson's retry/DLQ mechanics sit on top of.
Richardson, Microservices Patterns, covers message broker failure handling and retry patterns in the context of service to service messaging.
Kafka's own ecosystem documentation on Kafka Streams / Connect error handling (dead letter queue configuration, retry topics) is worth reading directly if you're implementing this on Kafka specifically, the mechanics here are broker agnostic, but the configuration surface (e.g., errors.deadletterqueue.topic.name in Kafka Connect) is concrete and worth seeing once.
The "retry topic" staged backoff pattern (sometimes called delayed retry queues) shows up under different names across message queue ecosystems (SQS redrive policies, RabbitMQ delayed exchange plugins), the concept transfers even though the mechanism is broker specific.

Check yourself.
Why does retrying a poison pill in place, inside the main consumer loop, on the same partition, cause problems beyond just wasting time on that one message?

Answer
It blocks the consumer's offset from advancing past the stuck message, so every other message behind it on that partition (which may be for entirely unrelated entities) is delayed indefinitely. This is head of line blocking, and it turns one bad message into an outage for everyone sharing that partition.
Why publish failed messages to a separate retry topic instead of sleeping and retrying within the main consumer?

Answer
Sleeping in the main loop holds up the partition for the sleep duration, which grows painfully long with exponential backoff. Publishing to a retry topic lets the consumer commit its main topic offset immediately and move on, while a separate retry consumer handles the delayed re attempt, unblocking the main partition at the cost of processing the retried message out of its original order.
What's the minimum metadata a dead lettered message needs to carry, and why does each piece matter?

Answer
Source (topic/partition/offset) to locate it in context; the error (type, message, ideally trace) to know what went wrong; attempt count/history to distinguish "failed fast on a bug" from "genuinely retried and never recovered"; timestamps to gauge staleness; and the untouched original payload so it can be replayed once fixed. Missing any of these forces a human to reconstruct context that was available at failure time but is gone afterward.
Why is "we have a DLQ" not sufficient to claim "we never lose messages"?

Answer
A DLQ only prevents silent loss if something monitors its depth and age and there's an actual replay procedure. An unmonitored DLQ that grows unbounded, or that ages past a retention window, means messages are still effectively lost, just later and more quietly than if they'd been dropped outright.
A retried message gets reprocessed successfully, but ten minutes after events that were originally queued behind it on the same partition. What does this break, and what's the general mitigation?

Answer
It breaks the ordering guarantee for that partition/key, the retried message's effects can now land after events that logically came later. The general mitigation is designing consumers that don't assume strict delivery order holds under retries: version/sequence numbers, idempotent and ideally commutative handlers, and last write wins semantics where applicable (the same tools rung 6 introduces for cross partition disorder apply here too).

TL;DR.

Not every failure deserves the same response: transient failures deserve patient retries, permanent failures (poison pills) deserve quarantine. Retrying in place on the main partition creates head of line blocking, move retries to a separate, backoff delayed retry topic so the main partition never stalls. After a bounded number of attempts, dead letter the message with full diagnostic metadata (source, error, attempt history, original payload) rather than just discarding it. A DLQ only keeps its promise of "no message lost" if its depth and age are actively monitored and there's a real path to replay fixed messages back into the flow, an unwatched DLQ is silent data loss wearing a safety net's clothing.


Part 12. Sagas And Compensation.

Sagas: Choreography, Orchestration, Compensation.
A saga trades one big transaction for a chain of small ones plus an apology plan, and you must write the apologies before you ship the chain.

Tier: 8/10 Sagas Lesson handle:

Intuition.

Rungs 1 7 gave you a correct, durable way to move one fact from one service to another: publish reliably (outbox), deliver at least once, handle duplicates (idempotent consumer), tolerate disorder within a key, and sideline the messages that can't be processed (DLQ). That machinery answers "how do I get this one event across safely." It does not answer a different, harder question: what do you do when a single business operation, "place this order", has to touch five services that each own their own data, and partway through, one of them says no?

In a monolith with one database, this is trivial: wrap it in a transaction, and if step 4 fails, the database rolls back steps 1 3 for free. You never think about it. The moment order, payment, inventory, and shipping are separate services with separate databases, that free rollback disappears. There is no ambient mechanism that undoes "reserve inventory" when "charge the card" fails five services later. The classic fix from the single database world, two phase commit (2PC), a distributed transaction coordinator that locks every participant until all agree to commit, does exist, but it does not survive contact with real microservices: it requires all participants to be reachable and lock resources for the duration of the vote, which is exactly the kind of tight coupling and availability risk that made you split the monolith into services in the first place. A payment gateway you don't operate isn't going to hold a lock open for your coordinator's convenience.

The saga pattern is the honest replacement. Instead of one atomic transaction spanning five services, you write five separate local transactions, each committing immediately in its own service, each one publishing something that triggers the next. If everything succeeds, you're done, no coordinator, no distributed lock. If step 4 fails, there is no rollback to reach for. Instead, you run compensating transactions, new, forward moving operations that semantically undo the effect of the steps that already committed. "Reserve inventory" doesn't get erased; you run "release inventory" as a new fact. This is the trade the handle names: you give up atomicity across the whole operation, and in exchange you must design, build, and test the apology for every step that can fail after an earlier step has already committed.

What's actually happening.

A saga is a sequence of local transactions, chained by events or commands, where every step that isn't the last one has a compensating counterpart. Step N completes (its own local commit, in its own database), and something, either an event it published or a command it sends, triggers step N+1. If step N+1 fails, the saga runs compensations for steps N down through 1, in reverse order, each one a normal local transaction in its own right. Nothing about a saga is "transactional" in the ACID sense across the whole chain, it's a sequence of committed facts plus a plan for what to do if the sequence can't complete.

Compensation is a new forward action, not a rollback. This is the single most important mental correction this rung makes. A database rollback erases a change that was never durably visible to anyone else, it's as if it never happened. A compensating transaction runs after the original has already committed and, quite possibly, after other services and even humans have already observed and acted on it. "CancelOrder" doesn't make "OrderPlaced" un happen; it's a new fact that says the order that did happen is now cancelled. This matters concretely: if ReserveInventory succeeded and the warehouse system already queued a picking task, the compensation ReleaseInventory has to reach into a world where that picking task might already be in flight, not into a world where the reservation never existed. Compensations have to be designed against "what has this already caused downstream," not against "what state do I need to restore."

Choreography: no coordinator, each service reacts to events. In a choreographed saga, every service subscribes to the events it cares about and publishes the next event when it's done. OrderService publishes OrderPlaced. PaymentService hears it, charges the card, publishes PaymentCharged (or PaymentFailed). InventoryService hears PaymentCharged, reserves stock, publishes InventoryReserved (or InventoryReservationFailed). Every service also has to listen for the failure events of steps after its own, so it knows when to compensate. This is maximally decoupled, no service holds a map of the whole saga, but that decoupling has a cost: no single place shows you the saga's shape. To answer "what happens when payment fails," you have to trace subscriptions across every service involved, because the saga's logic is smeared across all of them.

Orchestration: a central saga orchestrator issues commands and tracks state. An orchestrator is a dedicated component (often itself durable and event sourced) that knows the whole saga as an explicit state machine: it sends ChargeCard as a command, waits for the reply, then sends ReserveInventory, and so on; on failure, it's the orchestrator that decides which compensations to fire and in what order. The saga's logic lives in one readable place. The cost is the opposite of choreography's: the orchestrator becomes a central point that every participant is now coupled to (via commands it must obey), and if you're not careful it accretes business logic that participants should own, turning into a de facto God object.

The trade is coupling and visibility vs. single point complexity, and it scales with saga size. Two or three steps, low branching, few compensations, choreography is often fine and keeps things simple. A saga with many steps, meaningful branching logic ("if premium customer, skip the credit check"), or steps that need to be added/reordered over time tends to become unmanageable as choreography, the mental map lives nowhere. Richardson's guidance (and most practitioners' lived experience) is that orchestration wins as soon as you need to reason about the saga as a whole, not just execute its individual steps.

Not every step is compensatable, and the ones that aren't are called pivot steps. A pivot step is the point of no return: once it's executed, the saga can no longer be aborted by compensation, it can only be pushed forward to completion or handled by an out of band process (a human, a support ticket). "Send email" and "charge a non refundable fee" are common examples of steps that are hard or impossible to truly undo. The practical rule: order your saga so that the genuinely irreversible steps happen last, after every step that could still fail cheaply has already succeeded. Put "charge the customer" near the end, not the beginning, so a late failure that's easy to compensate (e.g., "email confirmation failed to send") never has to un charge a card, and so the steps most likely to fail (external validations, availability checks) happen before the pivot.

Saga anomalies come from the fact that intermediate states are visible to everyone, not just the coordinator. Because each local transaction commits immediately and is visible to concurrent readers/writers before the saga finishes, you can get interleavings that never occur inside a single ACID transaction. Two textbook anomalies: lost updates, where a saga reads a value, a concurrent process changes it, and the saga's later compensation overwrites the concurrent change without knowing about it; and dirty reads, where another process reads a saga's intermediate, not yet final state (e.g., sees InventoryReserved and acts on it) right before that saga aborts and compensates, leaving the other process holding a decision based on a fact that's about to be undone. Countermeasures exist but are not free: semantic locks (a business level flag, "this order is PENDING", that tells other processes to wait or treat the value as provisional, instead of a database row lock); commutative updates (design operations so that running them in either order, or running a compensation after a conflicting update, produces a coherent result, e.g. balances expressed as append only ledger entries rather than a single mutable number); and re reads / version checks (re fetch and re validate a value immediately before compensating, instead of trusting the value you captured when the saga started). None of these give you back the isolation a single transaction had for free, they're deliberate, per step design decisions you make because you already know isolation is gone.

Orchestrated saga: each box is its own local commit; a failure after step 2 triggers a compensation for step 1, run as a new forward transaction, not a rollback.
Common misconception: "A saga's compensating transactions undo the saga, restoring the system to how it was before the saga started." They don't, and can't. Compensation is a new transaction, run after the original already committed and was possibly observed and acted on by others. The end state after a fully compensated saga is "everything that happened, plus explicit reversals of it", not "as if nothing happened." Anyone who read the intermediate state before compensation ran already has stale information, and the saga design has to account for that, not pretend it away.

The workflow (copy this).

When you're handed a multi service business operation to make correct:
List every local transaction the operation touches, across every service, in the order they'd naturally execute.
Identify the pivot step, the first (usually last, by design) step that cannot realistically be compensated. Everything before it must be compensatable; everything after it just has to succeed or be handled out of band.
Reorder steps so irreversible/pivot actions happen as late as possible, after the cheaper, more failure prone steps have already cleared.
Write a compensating transaction for every step before the pivot. For each one, ask: what has this step's success already caused downstream that the compensation must account for (not just "what row do I need to change back")?
Choose choreography or orchestration based on step count and branching complexity, default to choreography for 2 3 linear steps, orchestration once branching or step count grows past what you can hold in your head.
Identify anomaly risk: which steps' intermediate state could be read or concurrently modified by something outside the saga? For each, pick a countermeasure, semantic lock, commutative design, or re read/version check before compensating.
Decide what happens if a compensation itself fails. (It usually needs the same retry/DLQ treatment as any other message from rung 7, a compensation is just another local transaction triggered by an event.)

Produce the artifact.

Take a multi service business operation you know (or design a plausible one, e.g., "book a trip: reserve flight, reserve hotel, charge card, send confirmation"). Write out:
The ordered list of local transactions, one per service.
Which step is the pivot, and why you placed it where you did.
A compensating transaction for every step before the pivot, stated as a forward action ("ReleaseFlightSeat"), not as "rollback X."
Your choice of choreography or orchestration, with one sentence justifying it against the step count/branching guidance above.
One concrete saga anomaly this flow is exposed to (a dirty read or lost update), and which countermeasure (semantic lock, commutative update, or re read) you'd apply.

Pitfalls.
Treating compensation as "undo." A compensating transaction is a new fact layered on top of history, not an eraser. Design it against what the original step already caused, not against restoring prior state.
Putting an irreversible action (charging a non refundable fee, sending an email) early in the saga, forcing every later failure to compensate for something that can't truly be compensated.
Choosing choreography for a large, branchy saga "because it's simpler," then discovering nobody can answer "what happens when step 4 fails" without grepping every service's event handlers.
Letting the orchestrator accumulate business logic that belongs in participants, turning a saga coordinator into a monolith in disguise that every service now depends on.
Ignoring saga anomalies, assuming that because each step is a committed local transaction, the saga as a whole has the isolation properties of a single transaction. It doesn't; intermediate states are visible mid flight.
Forgetting that a compensating transaction can itself fail and needs the same retry/DLQ discipline as any other message, an un landed compensation leaves the system in a state nobody accounted for.
Reaching for 2PC "to make this simpler" instead of accepting the saga trade, 2PC's availability and coupling cost is usually worse than the complexity of writing compensations, especially once a third party service (a payment gateway) is a participant you don't control.

Terms used.
Saga, a business operation implemented as a sequence of local transactions, each in its own service, chained by events or commands, with compensating transactions defined for steps that must be undoable.
Compensating transaction, a new, forward moving transaction that semantically reverses the effect of an earlier committed step; not a rollback.
Choreography, a saga coordination style where each service reacts to events and publishes the next event itself; no central coordinator.
Orchestration, a saga coordination style where a central orchestrator issues commands to participants and tracks the saga's state explicitly.
Pivot step, the step in a saga after which the operation can no longer be aborted by compensation; must proceed to completion or be handled out of band.
Two phase commit (2PC), a distributed transaction protocol requiring all participants to vote and hold locks until a coordinator commits or aborts; largely avoided in microservices for its coupling and availability cost.
Semantic lock, a business level flag (e.g., an order status of "PENDING") used to signal that a value is provisional, standing in for a database row lock that spans a saga's lifetime.
Commutative update, an operation designed so its effect is the same regardless of the order it's applied relative to other updates or compensations (e.g., append only ledger entries instead of a mutable running total).
Saga anomaly, an inconsistency (dirty read, lost update) that arises because a saga's intermediate, not yet final states are visible to concurrent processes, unlike inside a single ACID transaction.

Going deeper.
Richardson, Microservices Patterns, the primary source for the saga pattern as covered here: choreography vs orchestration, compensating transactions, pivot transactions, and the countermeasures for saga anomalies (semantic locks, commutative updates, re reads).
Kleppmann, Designing Data Intensive Applications, ch. 7 and ch. 9, background on why distributed transactions and 2PC are hard to make both correct and available; useful context for why sagas exist as the practical alternative, even though Kleppmann's own saga coverage is lighter than Richardson's.

Check yourself.
Why doesn't 2PC survive contact with real microservices, even though it would give you true cross service atomicity?
Answer2PC requires every participant to be reachable and to hold locks on its resources for the duration of the coordinator's vote. That couples every participant's availability to every other's, and to the coordinator, exactly the tight coupling and availability risk that splitting into services was meant to avoid. A third party service you don't operate (a payment gateway) generally won't support holding a lock open for your vote at all.
Why is a compensating transaction not the same thing as a rollback?
AnswerA rollback undoes a change that was never durably visible to anyone else, as if it never happened. A compensating transaction runs after the original step has already committed and possibly been observed or acted on by other services or people, so it's a new forward fact ("CancelOrder") layered on top of history, not an erasure of the original fact ("OrderPlaced").
When would you choose orchestration over choreography, and what's the risk of orchestration if you're not careful?
AnswerChoose orchestration when the saga has many steps, meaningful branching logic, or is likely to change over time, you want the whole flow readable in one place rather than smeared across services' event subscriptions. The risk is that the orchestrator accretes business logic that participants should own, becoming a de facto monolith everything else depends on.
What is a pivot step, and how should its position in the saga be chosen?
AnswerA pivot step is the point after which the saga can no longer be aborted by compensation, it must complete or be handled out of band. It should be placed as late as possible in the sequence, after the cheaper, more failure prone, easily compensatable steps have already succeeded, so irreversible actions are the last thing that can fail.
Give an example of a saga anomaly and one countermeasure for it.
AnswerA dirty read: another process reads a saga's intermediate state (e.g., "InventoryReserved") and acts on it, right before the saga aborts and compensates, leaving that process holding a decision based on a fact that's about to be undone. A countermeasure is a semantic lock: a business level flag (e.g., order status "PENDING") that signals to other processes the value is provisional and should be treated with caution or waited on, rather than acted on as final.

TL;DR.

A saga replaces one cross service atomic transaction (which 2PC can theoretically give you but at an availability and coupling cost that doesn't survive real microservices) with a chain of local transactions, each committing immediately, each triggering the next. When a step fails, you compensate, run new, forward transactions that semantically undo earlier committed steps, never a rollback, because the earlier steps were already real and possibly observed. Choose choreography (each service reacts to events, no coordinator) for small, stable, linear sagas, and orchestration (a central state machine issuing commands) once branching or step count grows past what's readable as scattered event handlers. Order irreversible pivot steps as late as possible, write a compensation for everything before the pivot, and design explicitly against saga anomalies (dirty reads, lost updates) with semantic locks, commutative updates, or re reads, because a saga never has the isolation a single transaction gave you for free.


Part 13. Event Sourcing Vs State Transfer.

Event Sourcing vs Event Carried State Transfer.
Notification says "something happened, go look"; state transfer says "here's everything you need"; event sourcing says "the happenings ARE the database", each step buys autonomy and pays in consistency.

Tier: 9/10 Two Ways to Share State Lesson handle:

Intuition.

You've spent eight rungs learning how to move facts between services safely, reliably, in order (within limits), without duplication, with a place for failures to go, and with a pattern for chaining local transactions into a saga. All of that machinery answers how do I get a fact from A to B without losing or corrupting it. This rung asks a different question: once B has the fact, what does B actually keep, and where does the truth live?

There are three answers, and they form a spectrum, not a menu of unrelated options.

At one end: event notification. The event is thin, "order 123 changed", and it carries almost no data. Any consumer that cares has to call back to the source service to find out what actually changed. This is what rung 1 called an event as a fact about the past, kept deliberately skeletal.

In the middle: event carried state transfer (ECST). The event is fat, it carries the data the consumer needs, and the consumer stores its own local copy. No callback needed. The consumer built itself a read only replica by listening to a stream of facts.

At the far end: event sourcing. The event stream isn't a notification mechanism about state that lives somewhere else, the event stream is the state. There is no separate "current row" that the events describe; the current row, if it exists at all, is a cache you can throw away and rebuild by replaying the log from the beginning.

These three are not competing patterns you pick one of forever. They're points on an axis of "how much does the consumer trust and depend on the producer being reachable, versus how much consistency risk does the consumer accept by keeping its own copy." Moving right on that axis buys autonomy. It also spends consistency, storage, and, at the far end, a genuinely different way of writing your application. Most systems should stop well before the far end. This lesson is about knowing where you are on that axis, and why.

What's actually happening.

Event notification is the cheapest and most consistent of the three, because there's only one copy of the truth. The producer owns the data; the event just says "check now." Any consumer that acts on the event reads fresh from the producer's API, so it can never be looking at stale data, at the cost of a synchronous dependency at read time. If the producer is down, consumers that need details are stuck, even though the async event itself arrived fine. You've decoupled the write path but re coupled the read path. This is often the right trade for low volume, low latency tolerant consumers who don't want to own a replica.

Event carried state transfer trades that synchronous read dependency for a local, always available replica, and pays for it in staleness and duplicated storage. The consumer subscribes to a stream of fat events and materializes its own copy of whatever slice of the producer's data it needs, often called a read model or projection. Once built, the consumer can serve reads with zero calls to the producer, at any latency it wants, even if the producer is completely offline. The cost: the replica is only as fresh as the last event it processed. There's a lag, and during that lag the consumer's copy can disagree with the producer's live state. This is a straightforward instance of eventual consistency, a term you should already recognize from the ordering and idempotency rungs, now showing up in the shape of "your read model versus the source of truth" instead of "your database versus another database."

ECST also means the event schema has become a bigger contract. A thin notification event barely changes shape over time. A fat state transfer event carries most of the producer's domain model on the wire, which is exactly the problem rung 10 exists to manage. For now, just notice: the fatter the event, the more surface area you've committed to as a public contract.

Event sourcing is a different claim entirely: not "replicate the state," but "there is no other state, the log is the only source of truth." In a normal system, you write to a table, and maybe also emit an event describing the write (that's the outbox pattern from rung 5, event as a side effect of a state change). In event sourcing, you don't store the current state directly at all. You store an append only sequence of domain events, AccountOpened, FundsDeposited, FundsWithdrawn, and the "current balance" is not a stored fact, it's a computed fact: fold every event for that account, in order, and the balance falls out. This computation is usually called rehydration, reconstructing an aggregate's current state by replaying its full event history from the log.

This inverts the normal relationship between state and audit trail. In a conventional system, the current row is primary and the event (if you keep one) is a byproduct, an afterthought, sometimes lossy, sometimes just an audit log nobody trusts. In event sourcing, the event history is primary, and the current row, if you materialize one at all, is a derived cache, disposable and rebuildable. Delete every materialized "current state" table in an event sourced system and you've lost nothing except query convenience; the truth is intact in the log. Delete the event log and you've lost everything, no matter how many current state tables survive.

Why would anyone want this? A few real reasons, not hand waving:
Perfect audit trail, by construction, not by discipline. You don't have to remember to log changes, the "log" is the storage mechanism. Every state the system was ever in is reconstructable.
Temporal queries become natural. "What was this account's balance on March 3rd?" is just "replay events up to March 3rd", a query that's awkward to impossible against a system that only keeps current state.
New read models for free, after the fact. If a new requirement shows up, "we now need a report we never anticipated", you can build a brand new projection by replaying the existing history, without having tracked that requirement from day one. A state transfer consumer built today only has data from today forward; an event sourced system can answer with history it never explicitly planned to keep for that purpose.
It matches domains that are naturally event shaped. Financial ledgers, inventory movements, order lifecycles, domains where "what happened, in what order" is closer to the actual business reality than "what is true right now."

And the honest costs, because this is the part marketing material skips:
Evolving an immutable history is genuinely hard. You can never edit the past, AccountOpened events from five years ago are still being folded today, in their original shape, forever. If your understanding of the domain changes (a field was wrong, a rule was different back then), you can't just migrate a table. You need upcasting (transforming old event shapes into new ones at read time) or versioned event types, and both add real, permanent complexity that a conventional CRUD table doesn't carry.
Replay time grows with history. Rehydrating an aggregate with ten events is instant. Rehydrating one with ten million events is not, which is why real event sourced systems almost always add snapshots: a periodically saved "state as of event N," so rehydration means "load the nearest snapshot, then replay only the events after it," not "replay everything since the beginning of time."
Ad hoc queries are painful. "Give me every account with a balance over $10,000" is a trivial SELECT against a current state table. Against a pure event log, it means rehydrating every single aggregate. This is why event sourced systems almost always pair the log with a projection (a materialized read model) for querying, which means you've reintroduced ECST style eventual consistency inside your own system, between the log and its projections.
It's a bigger commitment than it looks. Once your write model is "append events, don't overwrite rows," that decision is structural. Retrofitting event sourcing onto an existing CRUD system, or backing out of it later, is a rewrite, not a config change.

The judgment call this rung is actually testing: most systems should not reach for event sourcing. It solves a specific set of problems (audit, temporal query, arbitrary future projections) that most domains don't have, at a cost (immutable history evolution, replay complexity, harder ad hoc queries) that most domains can't afford to carry for a benefit they don't need. Event carried state transfer, fat events, local replicas, eventual consistency, solves the far more common problem ("I want to read this data without calling you every time") at a much lower cost. Reach for event sourcing when the domain itself is fundamentally about a sequence of things happening (ledgers, audit critical systems, domains where "what was true when" is a first class business question), not because event logs sound more architecturally sophisticated than a table.

Three answers to "how does a consumer learn state," ordered by how much autonomy they buy and how much consistency/complexity they cost.

Projections tie ECST and event sourcing back together. In both patterns, a "read model" is a materialized, queryable view built by folding a stream of events into a queryable shape. The difference is only what the stream represents: in ECST, the stream is a copy of someone else's already current state (the source of truth is elsewhere, mutable, and the events are just how it gets replicated). In event sourcing, the stream is the source of truth (nothing else is more authoritative), and the projection is a derived cache of it. Same mechanical pattern, fold events into a table for fast reads, different ontological status of the events themselves.

The workflow (copy this).

When you're deciding how a consumer should learn and hold state from another service:
Ask whether the consumer needs its own copy at all. If reads are rare, latency tolerant, and the producer is reliably reachable, event notification (thin event + callback) is simpler and keeps you at a single source of truth. Don't build a replica you don't need.
If a local copy is needed, default to event carried state transfer. Design the fat event's schema as the contract it is. Build a projection/read model that folds the event stream into whatever shape the consumer's queries need. Accept and document the eventual consistency lag.
Ask the event sourcing question separately and skeptically: is "what happened, in what order" the actual business truth for this domain, not merely "would an audit trail be nice"? Ledgers, inventory movements, and domains with real temporal query or replay from scratch requirements qualify. "It would be neat to have full history" does not, by itself.
If event sourcing is warranted, plan for its costs up front, not as an afterthought: a snapshot strategy for rehydration performance, an upcasting/versioning strategy for evolving event shapes, and at least one projection for the ad hoc queries the raw log can't answer efficiently.
Never conflate "we emit an event when we write" (rung 5's outbox) with "we ARE event sourced." Emitting an event alongside a state change is a notification/transfer concern. Only call it event sourcing if the event log, not a table, is the actual source of truth that state is rebuilt from.

Produce the artifact.

Take one piece of shared state in a system you know (or a plausible one, e.g., "a Shipment whose status other services need to know"). Write out:
Which of the three patterns (notification, ECST, event sourcing) fits it best, and one sentence on why.
If you chose ECST: sketch the fat event's fields, and name the projection/read model a consumer would build from it.
If you chose event sourcing: name three or four domain events that make up its full history (e.g., ShipmentCreated, ShipmentDispatched, ShipmentDelivered), and describe in one sentence how "current status" would be computed by folding them.
One sentence stating the consistency cost you're accepting (a callback dependency, a replication lag, or a rebuild from log cost), every choice here has one; name yours explicitly.

Pitfalls.
Reaching for event sourcing because it sounds more rigorous, not because the domain needs it. Most systems that adopt it end up fighting the immutable history evolution problem for a benefit (perfect audit trail) they never actually use.
Building an ECST replica and forgetting it's eventually consistent. Code that reads the local projection and assumes it's as fresh as a live call to the producer will occasionally be wrong, and "occasionally" becomes "at the worst moment" at scale.
Treating a fat ECST event's schema casually, as if it were a thin notification event. A fat event is a bigger public contract; changing its shape breaks every consumer holding a replica built from the old shape. This is rung 10's problem showing up early if you're not paying attention here.
Skipping snapshots in an event sourced system "until it's a problem." Rehydration time grows with event count silently, then becomes a production incident the day an aggregate crosses whatever threshold makes replay too slow.
Confusing "we publish an event after every write" (a notification or outbox pattern) with "we are event sourced." These are different claims about where the truth lives. The first is compatible with a normal CRUD table being the source of truth; the second says there is no other source of truth.
Under planning for event shape evolution in an event sourced system. Because old events can never be rewritten, a schema mistake made early lives forever in the log. Get the upcasting/versioning strategy in place before you have millions of old shape events depending on it.
Using event sourcing's log as your only query surface. Ad hoc analytical queries against raw event streams are a performance and complexity trap; pair the log with at least one projection for querying.

Terms used.
Event notification, a thin event that signals "something changed"; consumers call back to the producer for details. Single source of truth, synchronous read dependency.
Event carried state transfer (ECST), a fat event that carries the data consumers need; consumers materialize and keep their own local replica. No read time dependency on the producer; eventually consistent.
Event sourcing, a pattern where the append only event log is the sole source of truth; current state (if materialized at all) is a derived, disposable cache computed by replaying events.
Rehydration, reconstructing an aggregate's current state by replaying its full (or snapshot plus recent) event history.
Snapshot, a periodically saved "state as of event N," used to bound rehydration time by replaying only events after the snapshot instead of from the beginning.
Projection / read model, a materialized, queryable view built by folding a stream of events (ECST or event sourced) into a shape suited to a consumer's queries.
Upcasting, transforming an old shape event into a newer shape at read/replay time, so evolving event schemas don't require rewriting immutable history.
Eventual consistency, the property that a replica (an ECST local copy, or an event sourced projection) will converge to match its source given enough time with no new writes, but may lag behind it at any given instant.

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 11, covers event sourcing and CQRS directly, including the "log as source of truth, state as derived view" framing used throughout this lesson, and the honest tradeoffs of keeping only an event log.
Richardson, Microservices Patterns, treats event carried state transfer as a first class pattern alongside event sourcing, and is a good source for concrete projection/read model examples in a microservices context.
Martin Fowler's writing on event sourcing (widely cited, not exclusive to any one book) is a common secondary reference for the snapshot and rehydration mechanics described above.

Check yourself.
What is the actual difference in claim between event carried state transfer and event sourcing, not "fat event vs thin event," but what each says about where the truth lives?
AnswerECST says the producer's own state is still the source of truth, and the fat event is just how a replica of it gets copied to consumers. Event sourcing says there is no separate source of truth elsewhere, the event log itself is the truth, and any "current state" table is a derived, rebuildable cache of it.
Why does event notification avoid the eventual consistency problem that ECST and event sourcing both have, and what does it pay for that?
AnswerEvent notification never stores a local copy, it always reads fresh from the producer at the moment it's needed, so there's no replica to go stale. It pays for this by creating a synchronous read time dependency on the producer being reachable, which ECST and event sourcing avoid by keeping local, independently available copies.
Why do event sourced systems need snapshots, and what specifically do snapshots fix?
AnswerRehydrating an aggregate means replaying its full event history, and replay time grows with the number of events. A snapshot is a periodically saved "state as of event N" so rehydration only has to replay events after the snapshot, bounding replay time instead of letting it grow unboundedly with history.
Why is evolving an event schema harder in an event sourced system than changing a column in a conventional table?
AnswerA conventional table's rows can be migrated, you can rewrite existing data to match a new schema. An event sourced system's history is immutable by design; old events in the log can never be rewritten, so a schema change requires upcasting old shape events at replay time or explicit versioning, rather than a one time migration.
Given a domain that just needs "let other services know my current state without them calling me every time," which of the three patterns fits, and why is event sourcing usually the wrong reach for that requirement?
AnswerEvent carried state transfer fits, a fat event and a local replica solve exactly that problem at a moderate cost (eventual consistency, a bigger schema contract). Event sourcing is usually the wrong reach because it answers a different question ("is the sequence of what happened when itself the business truth?") and imposes costs, immutable history evolution, replay/snapshot complexity, harder ad hoc queries, that aren't justified by a requirement that's really just "give consumers a fresh local copy of current state."

TL;DR.

Three patterns sit on one axis: event notification (thin event, callback to producer, single source of truth, synchronous read dependency), event carried state transfer (fat event, local replica, eventually consistent, no read time dependency), and event sourcing (the log itself is the only source of truth; current state is a disposable fold over events, rehydrated via replay and bounded with snapshots). Moving right buys autonomy and pays in consistency and complexity, event sourcing especially, since its immutable history can never be rewritten, only upcast. Most systems should stop at event carried state transfer; reach for event sourcing only when the domain's actual business truth is "what happened, in what order," not because a log sounds more rigorous than a table.


Part 14. Schema Evolution And Judgment.

Schema Evolution and Architect Judgment.
An event schema is an API you published to strangers you can't see and can't redeploy, evolve it like a public contract, and only reach for events when the decoupling is worth signing that contract.

Tier: 10/10 Contracts and Judgment Lesson handle:

Intuition.

Every lesson before this one assumed the event's shape was fixed and asked how to move it safely, exactly once, ordering, idempotency, sagas. This lesson asks a different question: what happens when the shape itself needs to change, and when should you have used events at all?

Think about the difference between changing a function signature and changing a public HTTP API. If you rename a parameter in a private helper function, you grep, fix every call site, run the build, done, the compiler is your safety net and every caller is visible to you in the same repo. If you rename a field in a public REST API that mobile apps three App Store releases behind are still calling, you can't just fix every call site. You don't know who's calling. You can't force them to upgrade. You have to keep the old field working, or version the endpoint, or accept that some fraction of callers break.

An event schema is the second case, except worse, there's usually no version pinned in a URL path, no request/response cycle where a caller immediately notices breakage. A consumer team deploys a new version of their service six weeks from now, points it at a topic you've been publishing to for two years, and it either works or it silently drops fields, throws deserialization exceptions, or worse, misinterprets a repurposed field and corrupts data. You will not be in the room when that happens. This is why schema evolution deserves its own rung: it's the idempotent consumer problem (design for the version you can't see) applied to the shape of the message instead of its delivery.

The second half of this lesson is different in kind. Rungs 1, 9 taught you how to build event driven systems correctly. This rung asks whether you should have built one. Architect judgment here isn't a technique, it's the discipline of running a design through a checklist of known event driven failure modes before you commit to the pattern, and the willingness to say "a synchronous call is the correct answer here" when a queue would just be latency with extra steps.

What's actually happening.

Compatibility is defined by who deploys when, not by what changed. There are three standard compatibility modes, and they only make sense once you fix the deployment order they're solving for:
Backward compatibility: a consumer running the new schema can read data written with the old schema. This is what lets you upgrade consumers before producers finish rolling out, the new consumer code must tolerate old shaped messages still in flight.
Forward compatibility: a consumer running the old schema can read data written with the new schema. This is what lets you upgrade producers before every consumer has caught up, old consumer code must tolerate new shaped messages without crashing.
Full compatibility: both hold. This is the target for any topic with consumers you don't control the release schedule of, which in a real event driven system is almost every topic.

Because producers and consumers deploy independently and you cannot force a global stop the world cutover, at any moment on a live topic there is a mix of old schema and new schema messages, and a mix of old code and new code consumers reading them. The compatibility mode isn't a nice to have property, it's the thing that determines whether that mixed period is safe or a live incident.

Safe changes vs unsafe changes. Mapped onto that framework, changes fall into three buckets:
Always safe (additive): adding a new optional field with a default. Old consumers ignore the field they don't know about (this is why forward compat requires consumers to ignore unknown fields rather than reject them). New consumers reading old messages get the default.
Usually safe with care: removing a field that was already optional and unused, or widening a type (int32 becomes int64). Requires checking no consumer actually reads that field, and that the type widening doesn't overflow anything downstream.
Breaking, full stop: renaming a field, changing a field's meaning while keeping its name, changing a required field's type, removing a field consumers still read, or repurposing an enum value. These require either a coordinated migration or a new schema version, never a silent edit to the existing one.

The failure mode to internalize: JSON with no enforced schema will happily let you make a breaking change with zero compile time or even runtime signal, the producer ships, the field is gone, and the first sign of trouble is a consumer NPE or, worse, a silent misread that pollutes a database. This is the whole argument for a schema registry: a service (Confluent Schema Registry is the canonical example, used with Avro or Protobuf) that stores every version of every topic's schema and enforces a compatibility rule at publish time, a producer that tries to push a breaking change gets rejected before the message ever reaches a consumer. It moves the failure from "discovered in production weeks later" to "rejected at deploy time." The registry doesn't make evolution free; it makes unsafe evolution loud instead of silent.

The expand migrate contract sequence. When a change genuinely can't be additive, you need to rename a field, split one field into two, or change a fundamental type, you don't do it in one step. You do it in three, each one independently safe and independently deployable:
Expand: add the new field/shape alongside the old one. Producer writes both. Nothing consuming the old field breaks; nothing depends on the new field yet.
Migrate: consumers switch to reading the new field, at their own pace, on their own release schedule. During this window some consumers read old, some read new, both are being written, so both work.
Contract: once telemetry (or an explicit deprecation deadline) confirms no consumer reads the old field anymore, the producer stops writing it and the field is retired.

This is the same shape as an expand contract database migration (add column becomes backfill and dual write becomes switch reads becomes drop old column) for exactly the same reason: you can't atomically flip every reader and writer of a shared resource at once, so you widen the contract, let consumers migrate on their own schedule, then narrow it back down once nobody's watching the old shape.

Versioning strategy is the fallback for changes that aren't expand migrate contract able at all, a genuine semantic break in what the event means, not just its shape. Options, roughly in order of how much they cost the ecosystem:
New field with sensible default (cheapest, this is just "additive").
Upcasting: the consuming layer (or a transformation step before it) knows how to translate an old version event into the current shape on read, so business logic only ever sees one shape. Pushes the versioning cost into a thin translation layer instead of scattering checks through domain code.
New topic per breaking version (orders.v1, orders.v2): the nuclear option, full isolation, but now you're running parallel infrastructure, dual publishing during migration, and eventually deprecating a whole topic, which is a bigger lift than deprecating a field.

The review checklist, the four classic defects. When judging someone else's event driven design (or your own, six months from now), these are the recurring ways these systems break, each one a callback to an earlier rung:

A design review that doesn't check for these four is checking style, not correctness.

The architect's veto: when NOT to use events. This is the least technical and most senior judgment call in the entire ladder. Events buy you decoupling, producers and consumers don't need to know about each other, don't need to be up at the same time, don't need to agree on a synchronous protocol. But that decoupling isn't free: it costs you the ability to get an immediate answer, it costs you eventual (not immediate) consistency, and, as this whole lesson has shown, it costs you a permanent schema contract obligation to consumers you can't see. Reach for events when:
Multiple, evolving independently consumers genuinely need the same fact, and none of them needs an instant answer back.
The producer shouldn't be blocked or fail because a consumer is down.
The workflow is inherently a sequence of independent steps across service boundaries (this is the saga case).

Reach for a synchronous call, or don't split the service at all, and use a shared database or an in process function call, when:
There's exactly one caller and one callee, and the caller needs the answer now to proceed (e.g., "is this payment authorized" gating a checkout button).
The two pieces of logic always change together and are owned by the same team, that's not a service boundary, that's an over eager refactor wearing a service boundary's clothes.
You'd be introducing eventual consistency, a schema contract, and DLQ/retry machinery to solve a problem a function call already solves correctly and more simply.

The failure mode on this side is subtler than a technical bug: it's an architecture that's "correctly" event driven, good schemas, idempotent consumers, clean sagas, for a problem that never needed decoupling in the first place, paying complexity tax for autonomy nobody asked for.

A schema change is either additive (ship it), structural (expand migrate contract), or semantic (version it), never a silent in place edit.
Common misconception: "We use JSON, so schema evolution isn't really our problem, there's no schema to evolve." JSON's lack of an enforced schema doesn't remove the contract, it just removes your ability to detect when you've broken it. The consumers still have implicit expectations about which fields exist and what they mean; you've just traded a compile time or registry time error for a production incident.

The workflow (copy this).

When you're about to change an event schema, or reviewing someone else's proposal to:
Classify the change. Is it purely additive (new optional field, widened type)? If yes, ship it, it's backward and forward compatible by construction. If it renames, removes a read field, or changes meaning, it's structural or semantic, go to step 2.
Check compatibility mode against actual deploy order. Ask: which side (producer or consumer) is guaranteed to deploy first in practice? If you can't guarantee an order, assume you can't, because independent teams deploy independently, you need full compatibility, which means both backward and forward have to hold during the transition.
If it's structural, run expand migrate contract. Add the new field/shape without removing the old one. Ship. Let consumers migrate individually. Only after confirming (via consumer logs, metrics, or a deprecation deadline with explicit sign off) that nothing reads the old field, remove it in a separate, later change.
If it's semantic (the meaning changed, not just the shape), version it. Prefer upcasting at a translation boundary over scattering version checks through business logic; reserve a whole new topic for changes too large to translate cleanly.
Gate it through a registry if you have one, or a manual review if you don't. The registry check ("does this pass backward/forward/full compatibility against the last N versions?") should run in CI before the producer's new version can ship, not be discovered by a consumer crashing.
Before finalizing any event driven design (new or changed), run the four defect checklist: hidden dual write, non idempotent handler, cross partition ordering assumption, compensation gap. Each is a one sentence check against a specific piece of the design, not a deep audit.
Ask the veto question first, honestly: does this boundary need decoupling, or does it need an answer right now from exactly one place? If the latter, don't build the event path, call the function or the endpoint.

Produce the artifact.

Take a real (or realistic) event schema you'd publish from a service you know, pick something concrete, e.g. OrderPlaced or UserEmailChanged. Write a one page schema evolution note covering:
The current schema (list the fields, types, and which are required vs optional).
One additive change you can foresee needing (a new optional field), confirm in one sentence why it's safe under both backward and forward compatibility.
One structural change you can foresee needing (a rename or field split), walk it through expand/migrate/contract as three concrete, separately shippable steps, each with what "done" looks like for that step.
One semantic change that would require a version bump, state whether you'd upcast or spin a new topic, and why.
Run your own design against the four defect checklist and note, honestly, whether any apply.
Answer the veto question for this specific event in one paragraph: is this event pulling its weight, or would a synchronous call have been simpler and just as correct?

This artifact is the actual deliverable an architect produces before signing off on a schema change in review, it's meant to be short enough to write in fifteen minutes and complete enough that a reviewer trusts the change.

Pitfalls.
Treating "we haven't broken anything yet" as proof the schema is safe. Compatibility bugs surface only when the old code/new data or new code/old data combination actually occurs in production, which can be weeks after the schema change ships, during a slow consumer rollout you don't control.
Skipping the contract step of expand migrate contract. Teams add the new field, migrate most consumers, and then never come back to remove the old one, five years later nobody remembers why both fields exist or which is authoritative, and a new hire picks the wrong one.
Assuming a schema registry's compatibility check is a substitute for the migration discipline, not a supplement to it. The registry will happily let you add an optional field, it won't tell you that three consumers still silently depend on the field you're about to remove after "contract."
Renaming a field and calling it "just a naming cleanup." From the consumer's perspective a rename is a removal plus an addition, both the breaking parts of a change, at once, with none of the safety of either.
Using events reflexively because the codebase is "microservices" and events are the house style, without asking whether this particular interaction needs decoupling. This is the veto failure mode: technically correct event driven code solving a problem a function call would have solved with less machinery and no eventual consistency.
Deploying a schema change without knowing your own consumer list. If you can't answer "who reads this topic today," you cannot responsibly judge whether a change is safe, go find out before you ship.

Terms used.
Backward compatibility, new consumer code can correctly read old schema data.
Forward compatibility, old consumer code can correctly read new schema data (typically requires ignoring unknown fields).
Full compatibility, both backward and forward hold simultaneously.
Schema registry, a service (e.g., Confluent Schema Registry) that stores versioned schemas per topic and enforces a compatibility rule at publish time.
Expand migrate contract, a three phase evolution pattern: add the new shape alongside the old, let consumers migrate at their own pace, then remove the old shape once unused.
Upcasting, translating an old version event into the current shape at read time, so downstream logic only ever handles one shape.
Topic versioning, publishing breaking changes to a new topic (orders.v2) rather than mutating the existing one.
Dual write, writing to two systems (e.g., a database and a message broker) without atomicity between them; a classic hidden defect (Rung 5).
Pivot step / compensation gap, a saga step with no defined compensating (undo) action, leaving a partial failure unrecoverable (Rung 8).
Architect's veto, the judgment call to reject an event driven design for an interaction that doesn't actually need decoupling.

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 4 ("Encoding and Evolution") for the general theory of backward/forward compatibility that this lesson applies specifically to event topics, and ch. 11 for how it interacts with log based systems.
Richardson, Microservices Patterns, for the broader architectural judgment of when a service boundary, and therefore an event contract, is warranted at all.
Confluent's documentation on Schema Registry compatibility modes (BACKWARD, FORWARD, FULL, and their transitive variants) is the concrete, vendor specific version of the abstract rules in this lesson, worth reading once you're actually configuring a registry, not before.

Check yourself.
Why does "backward compatible" specifically mean new code reading old data, and not the other way around? What deployment order does it protect?

Answer
Backward compatibility protects the case where consumers upgrade before producers finish rolling out, the old schema is still being written by some producers, so new consumer code must be able to read old shaped data. It's named from the consumer's perspective: it's compatible with data from the past ("backward" in time).
You need to rename a field from customerId to buyerId on a widely consumed topic. Why can't you just make this change in one deploy?

Answer
A rename is simultaneously a removal (breaks anyone reading the old field name) and an addition (does nothing for anyone until they read the new name), there's no single deploy that's safe for both old and new consumers at once, since you don't control when each consumer team redeploys. It has to go through expand (write both fields) becomes migrate (consumers switch to the new field on their own schedule) becomes contract (drop the old field once nothing reads it).
A schema registry rejects your producer's new schema version. What is it actually checking, and why is that check running at publish time rather than being left to fail at the consumer?

Answer
It's checking whether the new schema maintains the compatibility mode configured for that topic (backward/forward/full) against prior versions. It runs at publish time so an unsafe change is caught before any consumer ever sees it, turning a would be production incident (discovered by a crashing or silently corrupting consumer weeks later) into a deploy time rejection.
Name the four classic event driven design defects from the review checklist, and which earlier rung each one comes from.

Answer
Hidden dual write (Rung 5, outbox); non idempotent handler (Rungs 3, 4, delivery guarantees / idempotent consumer); cross partition ordering assumption (Rung 6, ordering limits); compensation gap (Rung 8, sagas).
Give an example of an interaction where the "architect's veto" applies, where events would be the wrong choice even though the codebase is otherwise event driven.

Answer
Any single caller, single callee interaction where the caller needs an immediate answer to proceed, e.g., a checkout flow calling "authorize this payment" and needing a yes/no before it can show the confirmation screen. Publishing an event and waiting for an eventual response would add latency, eventual consistency, and a schema contract to a problem a direct synchronous call already solves correctly.

TL;DR.

An event schema is a contract with consumers you can't see and can't force to redeploy, treat every change as either purely additive (safe, ship it), structural (needs expand migrate contract: add the new shape, let consumers migrate at their own pace, then remove the old shape), or semantic (needs a version, via upcasting or a new topic). A schema registry makes unsafe changes fail loudly at publish time instead of silently in production. Before signing off on any event driven design, run it against the four classic defects, hidden dual write, non idempotent handler, cross partition ordering assumption, compensation gap, each a callback to an earlier rung. And the judgment call underneath all of it: events buy decoupling at the cost of eventual consistency and a permanent schema obligation, so reserve them for interactions that actually need that decoupling, and veto them, in favor of a plain synchronous call, when they don't.


Part 15. Debug.

Event Driven Architecture: Debugging at Staff Level.
Debugging async isn't reading a stack trace, it's reconstructing a crime that happened in another service, minutes ago, out of order, possibly twice. This is the playbook for cornering bugs that leave no trace on your side of the wire.

Everything you learned about debugging synchronous code betrays you here. There's no call stack spanning the failure, because the producer that caused it returned successfully and went home. There's no single "here's where it threw," because the message that broke you was correct when it was sent and only wrong by the time it arrived. The bug reproduces on Tuesday and not on Wednesday because it depends on the interleaving of retries and rebalances, not on the input. You are always debugging after the fact, across a boundary, with partial evidence, so the whole discipline shifts from stepping through to reconstructing a timeline. This guide assumes the vocabulary and instruments of concepts.md and tools.md.

How this layer fails.

The failures here are specific to asynchrony, duplication, and disorder. Learn to recognize them by silhouette:
The silent dead consumer. A consumer stops, crashed, deadlocked, rebalanced into limbo, and nothing screams, because a broken event listener whispers (L01). The producer is fine, the broker is fine, the log keeps growing. You find out days later when someone notices fraud scores are stale or a report is empty. The defining trait: the symptom surfaces far downstream and far later than the cause.
Duplicate processing. At least once delivery guarantees you will see the same message twice (L03), the only question is whether your handler cared. When it didn't, you get double charges, double emails, double ledger entries. The tell: the effect happened N+1 times, the event was emitted once.
The dual write ghost. The database changed but the event never published (or vice versa) because someone wrote to two systems and hoped (L05). Downstream lives in a reality that never happened, or missed one that did. The tell: producer and consumer disagree about whether an event exists.
Head of line blocking behind a poison pill. One message fails deterministically forever, and because ordering is preserved in place within a partition, every message behind it in that partition is frozen too (L07). The tell: one partition's lag climbs to the sky while its siblings sit at zero.
Cross partition ordering violations. Two events that "obviously" happen in order, AccountCreated then AccountUpdated, landed on different partitions and got processed out of order, because ordering is a per key promise, never a global one (L06). The tell: an update arrives for a thing that "doesn't exist yet."
The stalled saga. A multi step business transaction got halfway, card charged, nothing shipped, and sits there, because a step failed and either the compensation never fired or the next trigger event was lost (L08). The tell: a business entity stuck in an intermediate state that no UI shows.
The deserialization storm. A producer shipped a schema change consumers can't parse, and now an entire consumer group is crash looping on every message of that type (L10). The tell: sudden, total, correlated with a deploy.

The triage sequence.

The first fifteen minutes decide whether you spend one hour or six. The order below is not arbitrary, each step cuts the search space so the next step is cheaper, and each front loads the cheapest, highest information check.
Read consumer group lag first, always. One glance separates three completely different investigations: stalled (lag climbing, committed offset frozen, the consumer is dead or wedged), slow (lag climbing, offset still advancing, a throughput problem), or fine (lag flat, the bug is not "can't keep up," it's correctness, look elsewhere). You look here first because it's one query and it eliminates two thirds of the possibility space instantly.
Read the per partition shape. If lag is bad, is it one partition or all of them? One partition screaming while the rest sleep is head of line blocking behind a poison pill, or a hot partition, a fundamentally different bug than all partitions climbing, which is a slow or overwhelmed consumer. You do this second because it's free (same view as step 1) and it forks the entire rest of the investigation.
Split at the broker: did the event even exist? For any "downstream didn't react" symptom, check the outbox / producer side before diving into consumers. No outbox row = dual write bug on the producer; unpublished old row = broken relay; cleanly published = the bug is downstream. You do this third because it's cheap and it decides which half of the system you're debugging, there's no point tracing a consumer for an event that was never sent.
Locate the fault on the wire. Now that you know it's a consumer problem on a specific partition, seek to the exact offset it's stuck on and read the raw record. Malformed? Wrong key? Missing header? This is the first step that costs real attention, which is why it's fourth, you've already narrowed to one partition and one offset.
Follow the trace across the hop. For multi service sagas, pull the trace id and find where the chain goes dark. The last successful hop before the gap is your fault location.

The through line: cheapest and most eliminating checks first. Lag before wire reading, producer side before consumer side, narrow before deep. Staff engineers resist the urge to jump straight to reading message payloads, that's step four, not step one, and doing it first means reading thousands of correct messages looking for the one that isn't.

Localizing the fault, bisection in an async system.

You can't set a breakpoint, so you bisect by cutting the pipeline in half and asking which side the fault lives on. The moves that halve the search space here:
Bisect at the broker. The single most powerful cut: is the bad message on the topic or not? Read the topic directly. If the event is present and correct on the wire, the producer is exonerated, the entire upstream half is clean, and you debug consumers. If it's absent or malformed on the wire, the consumer is exonerated, debug the producer and its outbox. One read splits the system.
Bisect by offset, replay a window. Because a log doesn't delete on read (L02), you can point a throwaway consumer group at a range of offsets and replay it in a safe environment. Narrow the window: does the bug reproduce in offsets 0, 1000? 500, 1000? 750, 1000? You're binary searching the exact message that triggers it, the log is your recording, and replay is your rewind button.
Bisect by partition. If one partition misbehaves and others don't, the fault correlates with whatever routes messages to that partition, a key range, a hot tenant, a specific customer. The partition boundary is a natural cut line; the shared attribute of that partition's traffic is your suspect.
Bisect by consumer version. DLQ entries and structured logs carrying the consumer's commit sha let you ask: did failures start at a specific deploy? A DLQ spike that begins exactly at one version localizes the bug to that diff without touching the messages at all.
Bisect the saga by step. A stalled saga is a state machine; find the last completed local transaction. Everything up to it worked, everything after didn't, the fault is in the transition out of that state, either the step that should have fired next or the event that should have triggered it.

The hard bugs.

These are the nightmares, the ones that eat afternoons. Each needs a specific cornering technique, because brute force doesn't work on any of them.

The duplicate that only sometimes duplicates. At least once means duplicates are rare but inevitable, appearing only when a consumer crashes in the window between doing the work and committing the offset (L03). You can't reproduce it on demand because it needs a crash at exactly the wrong microsecond. How to corner it: don't try to reproduce, interrogate the idempotency table. Query for keys processed more than once, or effects with no dedup row. The evidence of the race is durably recorded even though the race itself is unrepeatable. Then check the one thing that matters: are the dedup write and the business write in the same local transaction? If not, you've found it, and no amount of retrying will "fix" it, the fix is atomicity (L04).

The out of order heisenbug. AccountUpdated processed before AccountCreated, but only in prod, only under load, never when you step through it. The cause is that the two events took different partitions and raced (L06); load makes the interleaving worse. Debugging by adding logs changes the timing and hides it, the classic heisenbug. How to corner it: stop trying to observe the race live. Reconstruct the order from the data, compare the event timestamps or sequence/version numbers against the offsets they landed on. If a higher version event sits at a lower offset in the partition your consumer read in order, you've proven cross partition disorder. The fix is a key change (co locate the ordered events on one partition) or a consumer that tolerates disorder via version checks, not more logging.

The prod only deserialization storm. Works in staging, explodes in prod, because staging's producer and consumer deployed together while prod's didn't, a schema change reached consumers that hadn't updated (L10). How to corner it: read the offending offset with a raw deserializer, your typed consumer can't show you the message it's dying on. Compare the schema version in the header against what the consumer expects. The mismatch is the whole bug. Then check the registry's compatibility mode: a properly configured registry would have rejected this at publish time, so its absence or misconfiguration is the deeper root cause.

The silent consumer that was dead for three days. No error, no DLQ entry, no alert, the consumer simply stopped and the log grew past it. How to corner it: this one is caught by setup, not debugging. If you're discovering it by hand, the committed offset is your evidence: it froze at a timestamp, and that timestamp is your time of death. Everything after that offset is unprocessed backlog. The real lesson is that this bug should have paged you on day one via lag derivative alerting, you're not debugging it, you're doing an autopsy, and the fix is the alert that would have made the autopsy unnecessary.

The stalled saga with a missing compensation. A step failed, the forward chain stopped, and the money's already gone because compensation is a new forward action that has to be explicitly written, it is not an automatic rollback (L08). How to corner it: find the last completed step via the saga's state and the trace. Then ask the sharp question: was the compensation for the failed step ever authored and triggered? Half of these bugs are not "compensation broke" but "compensation was never written for this branch", a design gap, not a runtime fault. Cornering it means auditing the apology plan, not the happy path.

False trails.

These symptoms reliably point people at the wrong cause. Recognizing them saves hours of digging in the wrong service.
"The consumer is slow" becomes blaming the consumer. High lag looks like a slow consumer, but check the per partition shape first. If it's one partition pinned while others idle, the consumer isn't slow at all, it's blocked on a poison pill, or drowning a hot partition. Optimizing the handler does nothing; the message or the key is the problem.
"We're getting duplicates, so delivery is broken." Duplicates aren't a broker bug, at least once promises them (L03). Chasing "why is Kafka sending twice" is a dead end; the broker is behaving exactly as designed. The real defect is a non idempotent handler. The fix is downstream of the duplicate, not upstream.
"The event is wrong, so the consumer is buggy." A malformed or wrong valued event on the wire exonerates the consumer entirely, it's faithfully processing garbage. The bug is in the producer's logic or a broken dual write. Reading the wire (bisect at the broker) prevents you from debugging the innocent half of the system.
"It's a broker/infrastructure problem." The reflex under pressure is to blame Kafka. It's almost never Kafka. The broker delivered the message; your handler, your ordering assumption, your dual write, or your schema change is the fault. Reaching for "infra is flaky" is how afternoons get wasted staring at healthy broker metrics.
"Reprocessing fixed it, so it was transient." Replaying the DLQ and having it succeed can mean the failure was transient, or it can mean you fixed nothing and the poison pill will be back the moment the same input recurs. A "fix" that's really just a retry of a deterministic failure is a false all clear.

When to stop debugging.

Staff level judgment is knowing that root causing and stabilizing are different jobs, and the incident is not the time for the first one. When customers are being double charged or a partition has been wedged for twenty minutes, your obligation is to stop the bleeding, not to understand it. The rule: mitigate first, root cause later, but preserve the evidence on your way out.

Concretely, stop root causing and stabilize when:
A poison pill is blocking a partition. Don't debug it in place while everything behind it starves. Route it to the DLQ (or manually advance past it) to unblock the partition now, then diagnose the dead lettered message at leisure. The DLQ is precisely the mechanism that lets you separate "unblock production" from "understand the failure."
A bad deploy is causing a deserialization storm. Roll back the producer (or consumer) first. A schema incompatibility is a deploy problem; the fastest correct action is to return to the last compatible version, not to hotfix the schema under fire.
A saga is stranding money or inventory. Trigger the compensation or manually complete/abort the stuck instances to return entities to a consistent state before you investigate why the automation didn't.

Preserving evidence while you mitigate is the part amateurs skip and staff engineers never do, because the log is your recording. Before you skip a poison pill, capture its offset and payload (the record stays on the log, but note where it is). Before you roll back, note the offending offset and schema version so you can reproduce in staging. Before you replay a DLQ, snapshot the DLQ contents so a botched replay doesn't destroy the failure set. The whole reason the log based substrate is forgiving (L02) is that mitigation rarely destroys evidence, the messages are still there, offsets are stable, replay is available. Use that. Stabilize fast, knowing the crime scene is preserved on disk and you can come back to solve it once the customers stop hurting.

See also.
tools.md, the instruments this playbook reads
concepts.md, the ten rung ladder and its vocabulary
resilience failure handling, retries, timeouts, and failure design in the large
incident response, running the incident, comms, and blameless postmortems
distributed systems, the deeper why behind ordering, duplication, and partial failure


Part 16. Tools.

Event Driven Architecture: Tools.
The staff engineer's instrument panel for async correctness, what each instrument reads, where it lies to you, and what to wire in before the pager goes off.

Tools in this domain are not a "learn Kafka's CLI" checklist. They are the small set of lenses that turn an invisible, asynchronous, retried, out of order system into something you can see. The failure you are chasing already happened, in another service, minutes ago, and left no stack trace on your side. These are the instruments that reconstruct it. Every one of them answers a specific question, and, this is the part tutorials skip, every one of them is blind to something important. Knowing the blind spot is what separates reading a dashboard from actually understanding the system.

Terminology here is the ladder's: topics, partitions, offsets, committed offset vs current position, consumer groups, lag, DLQs, the outbox, idempotency keys. If any of those are fuzzy, the instruments below won't mean much, climb concepts.md first.

The toolbox at a glance.

Core tools, deeply.

Consumer group lag, the single most load bearing gauge you own.

What it is. For every consumer group, per partition, the broker can tell you three numbers: the log end offset (how far the log has grown), the committed offset (how far this group has durably acknowledged), and the difference between them, lag. Standard tooling exposes this directly; the Kafka distribution ships, which lists each partition's current committed offset, the log end offset, and the lag between them.

How a staff engineer actually uses it. The tutorial reads lag as one number and calls it "healthy" or "behind." You read the shape across partitions and the derivative over time. Flat lag that's non zero but stable means the consumer is keeping pace at a steady backlog, annoying, not an incident. Lag climbing linearly on every partition means the consumer got slower or the producer got faster, a throughput problem. Lag climbing on one partition while the others sit at zero is the tell you actually care about: that partition is blocked, almost always by head of line blocking behind a poison pill (see L07), or you have a hot partition from a bad key choice (L06). The distribution across partitions is the diagnosis; the single aggregate number hides it.

One power move. Alert on lag derivative and time to drain, not absolute lag. "Lag 10,000" fires constantly during normal backfills and trains everyone to ignore it. "Lag has increased for 10 consecutive minutes with no partition making forward progress" catches a stalled consumer while it still matters, and the "no forward progress" clause (committed offset not advancing) is what distinguishes a genuinely stuck consumer from a merely busy one.

Its blind spot. Lag cannot tell you the consumer is wrong. A handler that reads every message, throws it away, and commits the offset shows perfect zero lag while silently dropping data. Lag measures keeping up, never correctness. Recall the asymmetry from L01: a broken event consumer whispers. Zero lag on a broken consumer is the loudest whisper there is.

Topic and offset inspection, reading the wire directly.

What it is. A console consumer that lets you print raw records from a topic, key, value, headers, partition, offset, timestamp, including replaying from the beginning or seeking to a specific offset without disturbing your production consumer groups (use a throwaway group id so you never commit over real progress).

How a staff engineer actually uses it. Not to "watch messages go by", that's noise. You use it surgically: a consumer failed at partition 3, offset 88,412, so you seek to exactly that offset and read the one record that broke it. Is the payload malformed? Is the key null when your handler assumes it isn't? Is a header (schema version, trace id, idempotency key) missing? On a log, this is repeatable, the record is still there, reading doesn't delete (L02), so you can inspect the exact byte sequence that a poison pill choked on, as many times as you need.

One power move. When a consumer is crash looping on deserialization, read the offending offset with a raw bytes / string deserializer instead of your typed schema. The typed consumer can't even show you the message, it dies deserializing it. Raw mode reveals the truth: a producer shipped a version your consumers can't parse, or a non JSON byte slipped into a JSON topic. You cannot diagnose a deserialization failure with the deserializer that's failing.

Its blind spot. It shows you the message, never why it was produced that way. The wire is downstream of the bug. A perfectly formed event carrying wrong data looks identical to a correct one, the fault is in the producer's logic or a broken dual write, and no amount of staring at the topic reveals it.

The DLQ as a diagnostic instrument, not a graveyard.

What it is. The dead letter queue is usually described as "where failed messages go." Reframe it: it's your structured failure log for the async layer, and it's only as useful as the metadata you attach. A dead lettered message that carries its source topic, original partition and offset, the exception, and the attempt count (L07) is a complete incident report. One that carries only the bare payload is a mystery you can't solve.

How a staff engineer actually uses it. DLQ depth over time is a first class signal, a sudden spike means a class of messages started failing deterministically, and the shared attribute of everything in the DLQ (same schema version? same customer? same code path?) is your root cause staring back at you. You group the DLQ, you don't read it linearly. And you treat replay as a deliberate act: fix the handler, then replay from the DLQ, re entering through the idempotency layer so replayed messages that did partially succeed the first time don't double apply.

One power move. Put the schema version and the deploy/commit sha of the consumer into every DLQ entry. When a DLQ spike correlates perfectly with one consumer version, you've found the regression without bisecting anything, the instrument named the culprit.

Its blind spot. The DLQ only knows about failures loud enough to route there. A message that was silently dropped, swallowed exception, catch that logs nothing, a consumer that committed past it, never reaches the DLQ. The most dangerous data loss is invisible to the very tool built to catch it.

The idempotency / processed messages table.

What it is. The table your idempotent consumer writes to in the same local transaction as its business effect (L04): one row per processed idempotency key. As an instrument, it answers the retro question "did we already handle this?" with a definitive yes/no per key.

How a staff engineer actually uses it. In a double effect investigation (customer charged twice, two shipping labels), this table is the arbiter. Two rows for one logical key means your key scope is wrong, you thought the key was unique per business action but it wasn't. Zero rows for a key that clearly ran means the dedup write and the business write were not in the same transaction, so a crash between them re ran the effect, the exact bug the same transaction rule exists to prevent. The table doesn't just dedupe; it records the ground truth of what was processed and when.

One power move. When you suspect a duplicate processing bug, don't reason about it, query this table for keys with a count greater than one, or for business rows that have no matching processed key row. The discrepancy is the bug, localized to a key you can then trace end to end.

Its blind spot. It's blind to messages that never reached the handler at all. If the producer never emitted the event (a broken outbox), there's no key, no row, and nothing here looks wrong, the table faithfully reports that it processed everything it saw. For the "event never arrived" class you need the outbox, below.

The outbox table and relay/CDC lag.

What it is. The outbox (L05) is the table you write in the same transaction as your state change, which a relay (polling or CDC/log tailing) later publishes. As an instrument, its unpublished row age tells you whether the publish path is healthy: rows should be written and drained within seconds.

How a staff engineer actually uses it. "The event never arrived" splits cleanly into two questions this table answers. Is there an outbox row for the business action? If no, the bug is upstream, the write path didn't insert the outbox row in the same transaction, i.e. someone reintroduced a dual write. If yes but old/unpublished, the relay is broken or lagging, the fact was captured correctly but nothing is copying it out. That single lookup cuts the search space in half before you touch the broker.

One power move. Monitor the age of the oldest unpublished outbox row as a standing metric. A rising oldest age means your relay stalled, and you learn it from the producer side, minutes before consumers start alerting that their world went stale.

Its blind spot. The outbox proves a fact was captured and handed off; it says nothing about whether consumers processed it correctly downstream. It's the on ramp instrument, blind to everything past the broker.

Distributed tracing across the async hop.

What it is. Trace context (a trace id, propagated in message headers) that stitches one business action's journey across every service it touches, the synchronous call that started it, the event published, the consumer that picked it up, the next event, the saga step after that. Without it, each service has its own logs and no shared thread. (See the opentelemetry guide for the propagation mechanics.)

How a staff engineer actually uses it. A saga stalled halfway (L08), the order was charged but never shipped. Tracing is the instrument that shows you which hop is missing: the trace lights up through payment, shows PaymentCaptured published, and then simply stops, the fulfillment consumer never picked it up, or picked it up and died before the next step. The gap in the trace is the location of the fault. Without tracing you're grepping five services' logs by timestamp and praying.

One power move. Propagate the trace id (and the idempotency key) in message headers, not the payload body. Headers survive schema evolution, are readable without deserializing the whole event, and let your console consumer and DLQ entries carry the thread even when the body can't be parsed.

Its blind spot. Tracing shows you where the chain broke, rarely why. The trace ends at the fulfillment consumer, it can't tell you the consumer OOM'd, hit a poison pill, or was rebalanced away mid batch. It localizes; it doesn't diagnose. Hand off from trace to lag/DLQ/logs at the broken hop.

Choosing under pressure.

The instinct under an incident is to open every dashboard at once. Don't. Each of these situations has a correct first instrument, and reaching for it first saves you ten minutes of thrashing.
"Downstream data is stale / the consumer seems stuck." becomes Consumer group lag, first. One glance tells you stalled (lag climbing, committed offset frozen) vs slow (lag climbing, offset still advancing) vs fine (lag flat). And the per partition shape immediately points you at head of line blocking vs a throughput problem. Everything else is premature until you know which of those you have.
"An event never arrived / a downstream never reacted." becomes Outbox table, first. Split the world at the broker before you dive in: no outbox row means the bug is a dual write on the producer; an old unpublished row means the relay is broken. Only if the row was published cleanly do you move to the consumer's lag and DLQ.
"Something happened twice, double charge, double email, double ship." becomes Idempotency / processed messages table, first. It's the arbiter of what was actually processed. Two rows per key = key scope bug; a re run with no dedup row = the same transaction rule was violated. This beats reasoning about the race in your head.
"A consumer is crash looping or a partition is wedged." becomes The offending offset on the wire, then the DLQ. Seek to the exact offset the consumer died on and read it raw. It's a poison pill until proven otherwise, a message that fails deterministically forever and blocks everyone behind it in that partition (L07). The DLQ (if you wired one) already caught siblings of it and grouped them for you.

Setup that pays rent.

The staff move that everything above depends on: the incident is not the time to add instrumentation. Every tool in this guide is only available if you wired it before you needed it. Async systems leave no stack trace on your side of the wire, the evidence has to be captured continuously or it's gone. Configure these while it's calm:
Consumer lag monitoring with a derivative based alert, per group, ideally per partition. Not "lag high", "lag climbing and committed offset not advancing." This is the single highest leverage thing to set up, because the whole class of "silent broken consumer" failures (L01) is invisible without it.
A DLQ on every consumer, carrying full diagnostic metadata: source topic, partition, offset, exception, attempt count, schema version, consumer commit sha. A DLQ with just the payload is a graveyard; a DLQ with metadata is an incident report that writes itself. Alert on DLQ depth rate of change, and treat a spike as a page.
Trace context propagated in message headers across every producer and consumer, from day one. You cannot retrofit a trace onto a message that already flowed. Put the trace id and idempotency key in headers so they survive schema changes and are visible without deserializing.
Outbox oldest unpublished row age as a standing metric. This gives you producer side warning of a broken publish path, minutes ahead of consumer side staleness alerts.
A schema registry with a compatibility mode set on purpose (backward, forward, or full, chosen against your actual deploy order; see L10). This turns "we shipped a breaking event change and consumers started throwing" from a production incident into a rejected CI check. It's the cheapest incident you'll ever prevent.
Structured consumer logs that always include key, partition, offset, and idempotency key on every processed message. When live tracing wasn't enough, these logs are how you reconstruct one message's timeline after the fact, but only if the fields are there. A log line that says "processed order" without the offset is a log line that can't be joined to anything.

The pattern across all six: they cost almost nothing to add during quiet time and are impossible to add during an incident. That asymmetry, cheap now, unavailable later, is the whole reason a staff engineer sets them up before the system has ever misbehaved.

See also.
debug.md, the debugging playbook these instruments feed into
concepts.md, the ten rung ladder and its vocabulary
message queues, the transport layer underneath (brokers, protocols, throughput)
opentelemetry, trace propagation mechanics across the async hop
incident response, running the incident these tools surface


Part 17. Dictionary.

Event Driven Architecture, Dictionary.

Every term used across the ten rungs, defined in plain English in roughly alphabetical order.
At least once delivery: A delivery guarantee where the broker keeps retrying until it receives an acknowledgment, so a consumer may see the same message more than once. Combined with an idempotent consumer, this is the honest, achievable path to an effectively once outcome.
At most once delivery: A delivery guarantee where a message is sent once with no retry on failure, no duplicates, but messages can be silently lost. Rarely acceptable outside of best effort telemetry.
Aggregate rehydration: In event sourcing, the process of reconstructing an aggregate's current state by replaying its full event history (or a snapshot plus the events since it) from the log.
Broker: The middleware component that receives messages from producers, stores them durably, and delivers them to consumers, decoupling the two in time and space.
Choreography: A saga coordination style where each service reacts to events from other services with no central coordinator. Trades a single point of complexity for distributed coupling and reduced visibility into the overall flow.
Command: A message that is an order about the future, addressed to exactly one owner who is expected to carry it out. Contrasted with an event, which is a fact with any number of listeners.
Commutative event design: Designing events so that processing them in a different order than they were produced still yields the same final state, reducing a consumer's sensitivity to disorder.
Compensating transaction: A new forward action that semantically undoes the effect of an earlier step in a saga. Not a database rollback, the original transaction already committed, so the compensation must actively counteract it (e.g., issuing a refund rather than deleting a payment).
Consumer: A process that reads messages from a broker or log and acts on them.
Consumer group: A set of consumers that share the work of reading a topic, with each partition assigned to exactly one consumer within the group at a time. Kafka's mechanism for parallelizing consumption while preserving per partition ordering.
Coupling: The degree to which one system's design depends on another's. Event notification decouples producers from consumers more loosely than commands do, because the producer doesn't need to know who is listening or what they'll do.
Dead letter queue (DLQ): A holding area for messages that failed processing (typically after exhausting retries), carrying enough metadata, source, offset, error, attempt count, that an operator can diagnose and replay them without blocking the messages behind them.
Dedup(lication) check: The lookup a consumer performs against its processed messages record to determine whether an incoming message (by idempotency key) has already been handled, so it can be discarded rather than reprocessed.
Distributed transaction (2PC): A protocol (two phase commit) for atomically committing a transaction across multiple independent systems. Doesn't survive contact with real microservices because it requires all participants to be simultaneously available and holds locks across a network round trip, sagas exist specifically to avoid it.
Dual write problem: The hazard of writing to two separate systems (e.g., a database and a message broker) as if they were one operation, when no ordering of the two writes can be made safe, one write can succeed while the other fails, leaving the systems inconsistent.
Effectively once: The practical outcome of pairing at least once delivery with an idempotent consumer: duplicates may arrive, but they have no additional effect, so the observed result looks like exactly once processing even though the delivery mechanism isn't.
Event: A fact about something that has already happened, published without knowledge of who, if anyone, is listening. Any number of consumers can subscribe to the same event.
Event carried state transfer: An event style where the event payload itself carries enough data (a "fat" event) for consumers to keep a local, usable replica of the relevant state, without calling back to the source for details.
Event notification: The thin event style where a message announces that something happened but carries little data, expecting interested consumers to call back to the source system for details if they need them.
Event sourcing: An architecture where the event log is the system of record and current state is derived by folding over the full history of events, rather than being stored directly.
Eventual consistency: The property that replicas or projections built from an event stream will converge to a correct state over time, but may be temporarily stale or out of sync immediately after a change.
Exactly once delivery: A delivery guarantee that a message is delivered and processed exactly one time, with no duplicates and no loss. Considered a myth across independently operated systems; Kafka's "exactly once semantics" only hold within the boundary of Kafka to Kafka transactions.
Expand migrate contract: A schema evolution strategy for events: first expand the schema to support both old and new shapes, migrate producers and consumers over incrementally, then contract by removing support for the old shape once nothing depends on it.
Forward compatibility: A property of a schema change where consumers built against the new schema can still process messages encoded with the old schema.
Full compatibility: A schema change that satisfies both backward and forward compatibility simultaneously, so producers and consumers can be deployed in any order without breaking each other.
Handler idempotency: The design property, owned by the consumer's processing logic rather than by the transport layer, that ensures reprocessing the same message produces no additional effect.
Head of line blocking: A situation where a failed message stuck at the front of a partition (being retried in place) prevents every message behind it in that partition from being processed until it is resolved.
Idempotency key: A unique identifier attached to a message or request that lets a consumer recognize it has already processed that exact operation, enabling it to safely discard duplicates.
Idempotent consumer: A consumer designed so that receiving and processing the same message more than once has the same effect as processing it exactly once.
Log compaction: A Kafka retention strategy that, instead of deleting messages after a fixed time window, retains only the latest message for each key, discarding superseded older versions.
Manufactured idempotency: Idempotency achieved deliberately through mechanisms like a dedup check and idempotency keys, as opposed to natural idempotency that falls out of the operation's own semantics.
Message: The general unit of communication between producers and consumers in an event driven system; both events and commands are kinds of messages.
Natural idempotency: Idempotency that arises automatically from an operation's own semantics, for example, a "set to value" write, which produces the same end state no matter how many times it's applied.
Offset: A per partition, monotonically increasing pointer that identifies a message's position in a Kafka log. Consumers track which offset they've processed up to (their committed offset) independent of the log's own retention.
Orchestration: A saga coordination style where a central state machine or coordinator issues commands to each participating service and tracks progress, trading distributed coupling for a single, more visible point of control (and complexity).
Outbox table: A database table written in the same local transaction as a business change, holding the event to be published; a separate relay process reads and publishes rows from it, giving reliable, at least once event publication without a dual write.
Partition: A subdivision of a Kafka topic that is itself an ordered, append only log. Ordering guarantees hold only within a single partition, not across partitions.
Partition key: The value used to decide which partition a message is routed to; messages with the same key always land in the same partition, which is what makes per key ordering possible.
Pivot step: The point in a saga after which the outcome is decided and earlier steps can no longer be compensated, before the pivot, failures trigger compensation; after it, the saga must move forward to completion.
Poison pill: A message that fails deterministically no matter how many times it is retried, because the failure is in the message itself or the handler logic rather than a transient condition.
Polling relay: An implementation of the outbox pattern where a background process periodically queries the outbox table for unpublished rows and publishes them to the broker.
Processed messages table: The durable record a consumer uses to track which idempotency keys it has already handled; the dedup check against this table and the corresponding business write must commit in the same local transaction to avoid a race.
Producer: A process that creates and sends messages (events or commands) into a broker or log.
Projection: A read optimized view built by consuming and folding over a stream of events, kept separate from the event log itself, which remains the source of truth in event sourcing.
Rebalancing: The process by which a Kafka consumer group reassigns partitions among its active consumers, typically triggered when consumers join, leave, or fail.
Repartitioning: Changing the number of partitions on a topic, which can change which partition a given key maps to and thereby disrupt previously relied upon per key ordering.
Retry taxonomy: The classification of failures into transient (worth retrying, often with backoff) versus permanent (will never succeed no matter how many retries, and should be dead lettered instead).
Retry topic: A separate topic used to hold messages that failed processing, so they can be retried later, often with increasing backoff, without blocking the main topic's throughput the way in place retries do.
Saga: A sequence of local transactions, each publishing the trigger for the next, used in place of a single distributed transaction; failures are handled by running compensating transactions for the steps already completed.
Schema evolution: The practice of changing an event's shape over time in a way that accounts for producers and consumers being deployed independently and at different times.
Schema registry: A central service that stores and enforces the schemas events must conform to, checking compatibility rules before a new schema version is allowed to be published.
Snapshot: A saved copy of an aggregate's state at a particular point in its event history, used to avoid replaying the entire log from the beginning during rehydration.
Tombstone: A special marker message (typically a key with a null value) in a compacted Kafka topic that signals the key's prior value should be considered deleted and eventually removed during compaction.
Topic: A named, append only log in Kafka to which producers write and from which consumers read, subdivided into partitions.
Transactional outbox: See Outbox table, the pattern of writing an event to a table in the same local transaction as the business change it describes, so publication can be made reliable without a dual write.
TTL (time to live) on dedup state: An expiration policy on entries in a processed messages table, bounding how long duplicate detection state is retained so it doesn't grow unbounded.
Upcasting: Transforming an older version of an event's schema into a newer version at read time, so consumers only need to understand the current schema even when reading historical events.
