# Queues vs Logs — Two Different Shapes

> **The most clarifying distinction in the whole domain**: a queue destroys a message the moment it is consumed; a log keeps every message and lets each reader track where it left off.

**Tier:** Novice  ·  **Lesson handle:** A one-page shape-decision document picking queue or log for two concrete scenarios, justified by remove-on-read vs retain-and-replay and single vs many consumers.

---

## Intuition

Picture two ways of running a ship.

The first is a **to-do pile on the navigator's desk**. Every time the captain has a job — "check the starboard light," "refill the coffee urn," "re-tie the mizzen line" — she writes it on a scrap of paper and drops it on the pile. A crew member walks over, picks up the top note, does the job, and throws the note away. A second crew member arrives a moment later and picks up the next note. Nobody ever sees a note twice. Nobody can go back and ask "what jobs did we handle between noon and two o'clock?" The note is gone. That is a **queue**.

The second is the **ship's logbook**. Every significant event — a squall sighted, a course correction, a crew member reporting sick — gets written in ink, in sequence, at the bottom of the last page written. Nobody tears pages out of a logbook. When the first mate wants to know what happened this morning, she opens the book to this morning's first entry and reads forward. When the second mate wants to know the same thing, she opens to the same page. Both of them read the same entries. Neither one consumes the entries in a way that prevents the other from reading them. A week from now, if the captain suspects an error was made at sea, she rewinds to the relevant entry and reads from there. That is a **log**.

These two mental models — the to-do pile and the logbook — are not just analogies. They describe real structural differences in how data flows, how consumers interact with the system, and what you can and cannot do after the fact. Every message-passing product in common use is built on one of these two shapes. Choosing the wrong shape for your problem is not a configuration mistake you fix later; it is a fundamental mismatch that requires rearchitecting the system. This lesson is about making that choice clearly and early.

---

## What's actually happening

### The queue: destructive read, work distribution

A queue is an ordered data structure with a specific contract: **a message is removed from the queue when it is successfully consumed**. The act of reading is also the act of deleting. This is called a **destructive read** or **destructive dequeue**.

Here is the lifecycle of a message in a queue:

1. A **producer** sends a message to the broker. The broker stores it durably (if the queue is configured for durability) and acknowledges receipt to the producer.
2. One or more **consumers** are polling or listening. The broker delivers the message to exactly one of them — whichever one is available. This is the **competing consumers** pattern. Consumers compete for messages; each job goes to one worker.
3. The chosen consumer processes the message. If processing succeeds, the consumer sends an **acknowledgment** (ack) back to the broker. The broker then removes the message from the queue permanently.
4. If the consumer crashes before acknowledging, the broker eventually re-delivers the message to another consumer. This is **redelivery** — it happens after a visibility timeout or similar mechanism.
5. After the ack, the message is gone. There is no record of it in the queue. There is no way to ask "show me everything this queue handled in the last hour" by querying the queue itself.

The key word is *permanently*. Once a message is acknowledged, the queue has no memory of it. If you realize tomorrow that your order-processing logic had a bug today, you cannot go back to the queue and replay those orders. They were consumed, acknowledged, and discarded.

This destructive behavior is not a flaw — it is the point. The queue's job is work distribution. It knows about pending work, not historical work. It excels at questions like "which of my workers should handle this task next?" It has nothing to say about questions like "what work did we do last Tuesday?"

**Products in this shape:** RabbitMQ and Amazon SQS are the canonical examples. Both implement a queue contract where messages disappear on acknowledgment. They differ considerably in their specifics — delivery guarantees, routing mechanisms, visibility windows, maximum message sizes, and a range of configuration options — and you should consult their official documentation rather than rely on any particular detail here. What matters for this lesson is that both share the destructive-read shape. (A note on nuance: RabbitMQ has a Streams feature that gives it log-like capabilities, and SQS has some behaviors around visibility timeouts that can feel log-adjacent; these are worth reading about once you have the base shapes firmly in your head. Start with the core model first.)

**When a queue fits well:**

- **Task distribution**: you have a pool of workers that should each handle a different job. Email sends, image resizes, payment authorizations, report generation — any workload where you want each item processed once by one worker. The queue naturally parallelizes and load-balances across consumers.
- **One-and-done processing**: the semantics of the problem are "did we handle this?" not "what happened in what order?" The downstream system does not need to replay history.
- **Resource-bounded consumption**: you have expensive consumers (database writers, external API callers) and you want the queue to absorb spikes so consumers work at a steady, controlled rate.

### The log: append-only, offset-tracked, retained

A log is a fundamentally different data structure. It is an **append-only, ordered sequence of records**. Nobody modifies or removes individual entries. New entries arrive at the end. Consumers do not delete entries; instead, each consumer tracks its own **offset** — a number indicating how far through the log it has read.

Here is the lifecycle of a message in a log:

1. A producer appends a record to the end of the log. The record gets a sequence number (its offset position). The log retains it.
2. Any number of consumers can independently read the log. Each one maintains its own offset. Consumer A might be at position 1,000. Consumer B might be at position 800 because it started later or is running slower. Neither one affects the other.
3. A consumer reads a batch of records starting from its current offset, processes them, and then advances its offset to reflect what it has processed. The records remain in the log untouched.
4. A record is only removed when it ages out of the log's **retention window** — a time-based or size-based policy (for example, "keep records for seven days" or "keep the last 500 gigabytes"). Before that window closes, any consumer — including a brand-new one that didn't exist when the record was written — can read it.

The critical difference is that **reading does not destroy**. The log is permanent (within its retention window) regardless of how many consumers have read it or how many times.

**Apache Kafka** is the defining example of the log shape. Kafka calls its logs "topics," stores them in partitioned segments on disk, and lets consumer groups track offsets. Similar designs exist — AWS Kinesis, Azure Event Hubs, and others — but Kafka is the reference point that made this shape famous. Again, consult official documentation for specifics rather than relying on any number or configuration detail given here.

```javascript
const consumer = kafka.consumer({ groupId: 'analytics-ingest' });
await consumer.subscribe({ topic: 'order-events', fromBeginning: false });
await consumer.run({
  eachMessage: async ({ partition, message }) => {
    await handleEvent(message.value);           // do the work
    await consumer.commitOffsets([               // advance our own offset
      { topic: 'order-events', partition, offset: (Number(message.offset) + 1).toString() },
    ]);
  },
});
```
*Reading does not destroy — the consumer just moves its own offset forward.*

### The consequences that follow from these shapes

Once you understand the structural difference, several important behaviors fall out automatically. You do not need to memorize these as separate facts — they are just consequences of the shape.

#### Fan-out is free on a log

Because reading does not destroy the record, you can have many independent consumers all reading the same data without any coordination between them. One consumer might be updating a search index. Another might be building an audit trail. A third might be feeding a fraud-detection model. All three read from the same log at their own pace. None of them interfere with each other. This is **fan-out** — one event reaching many downstream consumers.

Achieving true fan-out on a queue requires explicit duplication: you copy the message into multiple queues, one per consumer type. The broker can do this for you (it is called a fanout exchange in RabbitMQ), but it is a layer of indirection added on top of the destructive-read shape. On a log, fan-out is the default behavior, not a workaround.

#### Replay is possible on a log, impossible on a queue

This is perhaps the most practically significant difference.

Suppose your analytics pipeline has been running for three weeks, consuming events from a log. Today you discover a bug in the aggregation logic — numbers were computed incorrectly for the entire period. On a log (if your retention window covers three weeks of data), you can rewind your consumer's offset to the beginning of that window, fix the logic, and reprocess every event. The underlying data is still there. This is **replay**.

On a queue, replay is simply not possible. The messages were acknowledged and removed. There is nothing to replay from. If you want to reprocess historical work, you need to have saved that data somewhere else — a database, an archive — and rebuild a pipeline from there. The queue itself is not an option.

Replay is enormously valuable for:
- Recovering from bugs in consumer logic
- Bootstrapping a new consumer that needs historical data to build initial state
- Auditing what actually happened at a given point in time
- Backfilling new derived data stores

If any of these use cases sounds like something your system needs, that is strong evidence you want a log, not a queue.

#### Retention is bounded, not infinite

Before you conclude that logs are strictly more powerful than queues, internalize this: **the log is not an infinite archive**. Retention is bounded by a policy. After seven days (or whatever your retention window is), records are deleted. A consumer that falls too far behind — that doesn't advance its offset before records age out — will lose data. There is a gap between its last-processed offset and the earliest offset still available in the log.

This is a real operational concern. Queues also lose messages (if they overflow or if the broker fails without durability configured), but the failure mode is different. On a log, the failure mode is "consumer fell behind and data aged out." On a queue, the failure mode is "message was destroyed and you have no trace of it." Neither is infinite retention. If you need genuine long-term storage of every event, you need an external archive (object storage, a data warehouse, a cold log store) that explicitly maintains it.

#### Competing consumers on a log require thought

On a queue, competing consumers are the native model. You spin up ten workers, they all connect to the queue, and the broker distributes jobs across them — each job to one worker. It works immediately, naturally, and correctly.

On a log, if you naively connect ten consumer processes to the same log, all ten will read every record. That might be fine (if they are all independent consumers doing different things), or it might be a disaster (if they are ten workers that should each handle a different record, not all handle every record). Kafka's answer to this is the **consumer group** — a named group of consumers that collectively share consumption of a topic's partitions. Each partition is assigned to at most one consumer in the group, so records in a given partition go to exactly one worker. This works well, but it has implications for scaling: you cannot have more active consumers in a group than you have partitions. That is the topic of Rung 4. For now, just hold onto the fact that distributing work across multiple workers on a log requires deliberate design, not automatic behavior.

---

## The workflow (copy this)

Before you choose a product — before you even think about RabbitMQ vs Kafka vs SQS — answer these two questions about your specific use case. Answering them tells you the shape you need. The product choice follows.

**Step 1: Is the message "work to be done once" or "an event others need to know about"?**

If the message represents a discrete unit of work — send this email, resize this image, charge this card, generate this report — and the semantics are "one worker picks it up and handles it," you are describing queue semantics. The message is a task. Once the task is done, the message has no further value.

If the message represents something that happened — a user signed up, an order was placed, a sensor reading arrived, a payment was processed — and multiple different parts of your system might need to react to that event independently, you are describing log semantics. The message is a fact. Multiple consumers might need that fact. You might need to re-examine that fact later.

**Step 2: Does any consumer need to replay historical messages?**

Will you ever need to:
- Reprocess past messages due to a bug fix?
- Bootstrap a new consumer with historical data?
- Run an audit of what events occurred in a time window?

If yes to any of these, you need a log. A queue cannot give you this.

**Step 3: Count your consumer types.**

If you have exactly one consumer type (or one pool of identical workers doing the same job), a queue is often simpler. If you have multiple independent consumer types — search indexer, analytics pipeline, audit logger — a log lets all of them read the same stream without coordination overhead.

**Step 4: State the shape explicitly before picking a product.**

Write one sentence: "This is a queue because messages are work-to-be-done, consumed once, with no replay requirement." Or: "This is a log because multiple independent consumers need this stream and we require replay after bugs."

Only after writing that sentence, look at product options.

```mermaid
flowchart TD
    A["Message represents: task-to-be-done<br/>or fact-that-happened?"] -->|task| B["QUEUE shape"]
    A -->|fact| C{"Replay needed?<br/>(reprocess, bootstrap, audit)"}
    C -->|yes| D["LOG shape"]
    C -->|no| E{"Multiple independent<br/>consumer types?"}
    E -->|yes| D
    E -->|no| B
```
*The four-step decision procedure above, reduced to its branches.*

---

## Produce the artifact

Write a **shape-decision document** for two concrete scenarios from your own work or the examples below. Use this template exactly. One page total, both scenarios on the same page.

```
Shape-Decision Document
=======================

Scenario A: [Name your scenario]
---------------------------------
What the messages represent:
  [One sentence: are they tasks or facts?]

Consumer types:
  [List each distinct consumer and what it does with the message]

Replay required?
  [Yes / No — and why]

Retention window matters?
  [Does your use case care if messages older than N days are gone?]

Competing-consumers pattern needed?
  [Yes, multiple workers should share load / No, each consumer reads everything]

SHAPE: [ QUEUE / LOG ]

Justification (2-3 sentences):
  [Explain: remove-on-read vs retain-and-replay. Mention the key factor that
   drove your decision. If log: call out fan-out or replay. If queue: call out
   work-distribution semantics.]

Product to evaluate:
  [Name a product consistent with your shape and note you'd consult its docs
   for specifics before committing]

---

Scenario B: [Name your scenario]
---------------------------------
[Same fields as Scenario A]
```

**Example: completed scenario A**

```
Shape-Decision Document
=======================

Scenario A: Thumbnail generation for uploaded photos
------------------------------------------------------
What the messages represent:
  Tasks — each message is a job: "generate a 200x200 thumbnail for photo ID 8821."

Consumer types:
  One pool of thumbnail-worker processes, all doing the same job.

Replay required?
  No. If a thumbnail fails to generate, we re-enqueue the job. We do not need
  to replay historical thumbnail requests from weeks ago.

Retention window matters?
  No. Once the thumbnail is generated and the message is acked, the message
  has no further value.

Competing-consumers pattern needed?
  Yes — multiple workers should share load so thumbnails process in parallel.

SHAPE: QUEUE

Justification:
  Each message is a discrete task to be completed once by one worker. Remove-
  on-read matches the semantics: once a thumbnail is generated, there is
  nothing to replay. Fan-out or multi-consumer log semantics add complexity
  we don't need. A queue distributes load across workers naturally.

Product to evaluate:
  Amazon SQS — well-managed, scales to high throughput; would consult AWS
  documentation for visibility timeout, dead-letter, and retention settings
  before finalizing.
```

---

## Pitfalls

**Pitfall 1: Calling everything "a queue" — including Kafka**

The word "queue" is used loosely in engineering conversation to mean "any messaging system." Engineers say "throw it on the Kafka queue" when Kafka is not a queue in the structural sense — it is a log. This linguistic sloppiness causes real confusion: people expect queue behaviors (work distribution, message removal on read) and are surprised when Kafka doesn't deliver them automatically. Use precise language. Call it a queue when it is a queue and a log when it is a log. The tell: someone says "we'll just use Kafka as a queue for this task distribution" without accounting for partition-to-consumer assignment. Fix: ask explicitly whether the system needs remove-on-read semantics or retain-and-replay semantics before choosing the product.

**Pitfall 2: Expecting replay from a destroyed queue message**

A team runs into a bug in their order-processing consumer. They want to reprocess all orders from the last week. They discover the orders were on an SQS queue, were consumed and acknowledged, and are completely gone. The instinct to "just replay from the queue" hits a wall. The tell: an incident postmortem that says "we couldn't reprocess because the messages were already consumed." Fix: any time someone says "we might need to replay this later," that requirement should be surfaced before the shape is chosen. If replay is even a possibility, default to a log or build an explicit archive at the same time you build the queue consumer.

**Pitfall 3: Expecting automatic work distribution from a partitioned log**

A team is used to SQS: spin up ten workers, they all connect, each job goes to one worker, perfect load distribution. They migrate to Kafka and spin up ten consumer processes in the same consumer group. It works, but they notice some partitions are heavily loaded and others are idle. Or they spin up more consumers than partitions and discover the extra consumers sit idle — Kafka will not assign two consumers in the same group to the same partition. The tell: confusion about why some workers are idle or why work isn't distributing evenly. Fix: understand that on a log, work distribution requires deliberate partition design. The number of partitions bounds parallelism within a consumer group. This is covered in depth in Rung 4.

**Pitfall 4: Assuming the log keeps data forever**

A team chooses Kafka specifically for replay capability — great decision. Then they configure a retention window of two days and don't think about it again. Three weeks later, they need to replay an event from ten days ago and discover it is gone. Or a consumer goes down for a long maintenance window, comes back up, and its offset now points before the earliest available record. The tell: a consumer that starts seeing "offset out of range" errors, or a replay attempt that fails because the data was evicted. Fix: explicitly decide on a retention window during design. Consider whether you need a separate long-term archive (object storage, data warehouse) for events that outlive the log's retention window.

**Pitfall 5: Choosing the product before the shape**

The most common mistake in this domain: a team hears that Kafka is what you use for "serious" messaging, or that SQS is what you use on AWS, and adopts one without asking whether the structural shape matches the problem. A task-distribution workload lands on Kafka; now someone has to build machinery to simulate competing consumers across partitions. A multi-consumer event stream lands on SQS; now someone has to set up fanout exchanges to duplicate messages into N queues, and replay is still impossible. The tell: the team discovers, weeks in, that the system isn't behaving how they expected and trace it back to shape mismatch. Fix: answer the two shape questions (work-or-event, replay-needed) before evaluating any product. Document the answer. Make it a line item in the design document.

**Pitfall 6: Treating fan-out as the tiebreaker for everything**

Fan-out is a genuinely attractive property of the log, and it's easy to overcorrect: "we might add more consumers someday, so let's use a log for everything." This ignores the operational overhead. Log-based systems require thinking about partition counts, consumer group management, offset tracking, and retention policies. A simple task queue for a single worker pool is often much easier to operate than a partitioned log. The tell: a Kafka cluster running a single consumer group with one consumer type, doing simple work distribution, with no replay requirement. Fix: match the shape to the actual requirements, not to hypothetical future requirements. If fan-out and replay aren't needed, the queue's simplicity is a feature.

---

## Terms used

- **Queue**: A messaging data structure that delivers each message to exactly one consumer and removes it from the store upon acknowledgment. The defining contract is destructive read.

- **Log**: An append-only, ordered sequence of records retained for a configurable window. Consumers read by tracking their own offset; reading does not remove records. The defining contract is retain-and-replay.

- **Destructive read**: The act of consuming a message in a way that removes it from the system. A queue performs a destructive read; a log does not.

- **Append-only**: A write discipline in which new records are always added at the end of the sequence and existing records are never modified or deleted (until they age out of retention).

- **Offset**: A number that identifies a specific position in a log. A consumer tracks its offset to know where it left off and where to resume reading. Advancing the offset is how a consumer acknowledges progress on a log.

- **Retention**: The policy governing how long records stay in a log before being deleted. Typically expressed as a time duration ("keep records for 7 days") or a storage size limit. Once retention expires, records are gone and cannot be replayed.

- **Replay**: The act of re-reading log records from an earlier offset to reprocess historical events. Only possible when records are still within the retention window and have not been deleted by a queue's destructive read.

- **Fan-out**: One message or event being delivered to multiple independent consumers. Natural on a log (each consumer reads the same records independently). Requires explicit duplication machinery on a queue.

- **Competing consumers**: Multiple consumer instances drawing from the same queue (or partition), where each message goes to exactly one consumer. The pattern enables parallel processing of independent work items.

- **Acknowledgment (ack)**: A signal from a consumer to a broker indicating that a message was successfully processed. On a queue, the broker removes the message after an ack. On a log, the consumer advances its offset.

- **Redelivery**: The re-sending of a message by a broker when the original consumer failed to acknowledge it within a timeout window. Causes at-least-once delivery behavior.

- **Durability / persistence**: The property of a broker storing messages to disk so they survive a broker restart. Both queues and logs can be configured for durability; it is a separate concern from the destructive-vs-retain shape distinction.

- **RabbitMQ**: A widely used open-source message broker implementing queue semantics. Supports routing, exchanges, and (separately) a Streams feature with log-like behavior. Consult official RabbitMQ documentation for current capabilities.

- **Amazon SQS**: Amazon Web Services' managed queue service. Implements destructive-read queue semantics. Consult AWS documentation for current details on visibility timeouts, dead-letter queues, and FIFO vs Standard variants.

- **Apache Kafka**: An open-source distributed event streaming platform implementing log semantics. Records are appended to topics, retained for a configurable window, and consumed via offset-tracked consumer groups. Consult the Apache Kafka documentation for current specifics.

- **Consumer group**: (Kafka-specific term introduced here; covered fully in Rung 4.) A named set of consumer instances that collectively share consumption of a topic's partitions, with each partition assigned to at most one consumer in the group at a time.

- **Producer**: A service or process that sends messages to a broker.

- **Consumer**: A service or process that reads messages from a broker and processes them.

- **Broker**: The middleware that stores and routes messages between producers and consumers.

---

## Going deeper

**Read:**
- The official Apache Kafka documentation's introduction section — specifically the part that describes Kafka as a "distributed commit log" — explains the log shape in Kafka's own words and is accurate in a way no third-party summary can be.
- The RabbitMQ documentation's "AMQP concepts" page explains exchanges, queues, and bindings — the routing layer on top of the queue shape — and makes clear what the broker does to a message once it is acknowledged.
- "The Log: What every software engineer should know about real-time data's unifying abstraction" by Jay Kreps (a blog post, findable via search) is a foundational piece on why the log shape is so powerful. It is qualitative and accessible rather than a manual.

**Practice:**
- Take the shape-decision artifact from this lesson and run it against three more scenarios from your own work or from a system you've used. Practice writing the justification sentence before you know whether you'll land on queue or log. The discipline is in articulating the reason, not just picking the answer.
- Sketch the data flow for a hypothetical bug-fix replay on a log: which offset do you rewind to, what does the consumer do differently on the second pass, and how do you avoid double-writing to downstream systems?

**Bridge to Rung 4:**
Rung 3 left one thread dangling on purpose: if a log doesn't distribute work automatically, how does Kafka actually do it? Rung 4 answers this with topics, partitions, and consumer groups. You'll see that partitions are the unit of both parallelism and ordering — scaling throughput means adding partitions, and ordering only holds within a partition, not across them. The consumer group is the mechanism that assigns partitions to consumers and rebalances when consumers join or leave. All of this flows directly from the log shape you now understand.
