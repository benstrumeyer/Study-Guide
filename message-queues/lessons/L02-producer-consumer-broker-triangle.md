# L02 — The Producer / Consumer / Broker Triangle

> **The message is reliable precisely because the broker assumes you will crash**: every design decision in this lesson flows from that single, uncomfortable assumption.

**Tier:** Beginner  ·  **Lesson handle:** A sequence diagram of one message's lifecycle annotated with a crash-before-ack and a crash-after-ack failure point and their outcomes.

---

## Intuition

Picture a courier service. You hand a package to the driver and go back inside. The driver does not consider that package delivered the moment it leaves your doorstep. The driver carries a redelivery slip — a stub that says "I have this package, and I have not yet confirmed it reached the recipient." That slip stays in the courier company's system until the recipient opens the door, checks the contents, and **signs for it**. Only then does the courier company tear up the slip, mark the job done, and move on.

Now imagine the recipient takes the package inside, trips over the dog, drops it, and never signs. The driver comes back. The package gets delivered again. The recipient is annoyed — "I already got this!" — but the alternative is far worse: a world where the courier destroys the slip the moment someone buzzes them in, before the package is actually in hand. That world loses packages silently.

This is the producer / consumer / broker triangle in its most human form. The **producer** is you, handing off the package. The **broker** is the courier company — it accepts custody, writes down that the package exists, and holds the redelivery slip. The **consumer** is the recipient. And the **acknowledgment** — the signature — is the one signal that closes the loop.

Every other complexity in message queue design is a refinement of this triangle. Where does the broker store the slip (disk vs memory)? What happens if the broker's building burns down (replication)? How many recipients can one package have (fan-out)? How long before the courier gives up and knocks again (visibility timeout)? What happens when the recipient is overwhelmed with deliveries (backpressure)? All of those questions live downstream of the triangle. This lesson is about understanding the triangle so thoroughly that you can reason about all of them.

---

## What's Actually Happening

### The five stages of a message's life

A message doesn't teleport from producer to consumer. It moves through a precise sequence of states, each with its own failure modes. Understanding each state is the core skill this lesson builds.

**Stage 1 — Publish.** The producer calls something like "send message" and hands a payload to the broker. From the producer's perspective, the work is done. It doesn't wait. It doesn't block on the consumer being ready. This is the whole point of Rung 1's lesson: the producer and consumer are decoupled in time. The producer has no idea whether there are zero consumers running right now or a hundred. It doesn't care. It handed off the package.

One subtlety: "publish" is not instantaneous from the broker's perspective. The broker receives the bytes over a network connection. A crash at this exact moment — after the producer sends but before the broker persists — means the message is simply gone. The producer's network call would typically return an error or time out, so the producer knows to retry. This is a well-understood failure and most client libraries handle it automatically. But it's worth knowing the window exists.

**Stage 2 — Persist (durable storage).** This is the broker's most important job. When the broker responds "I got it," that response is a promise: even if the broker process crashes and restarts right now, the message will still exist. To make that promise credible, the broker writes the message to disk before acknowledging the producer. In many production systems, "written to disk" means "written to disk on at least two machines," because a single disk can fail. This is durability, and it is what separates a message broker from a guy shouting across a hallway.

The exact mechanics vary. Some brokers use a write-ahead log. Some use a journal. Some let you tune the durability guarantee (e.g., "flush to disk every 100ms" instead of every write, trading some durability for throughput). For now, the mental model is simple: the broker's ack to the producer means "I have this, I'm not losing it."

**Stage 3 — Fetch (or push).** The consumer either polls ("give me the next message") or the broker pushes it. Either way, a message moves from "sitting in the broker" to "in the consumer's hands." At this moment the message is called **in-flight**. It has left the broker's confirmed-safe-storage and entered the consumer process's memory. The broker still has its copy, still holds the redelivery slip — but the consumer is now on the clock.

Most brokers implement a **visibility timeout** or **lock timeout**: after handing a message to a consumer, the broker starts a timer. If the consumer doesn't acknowledge within that window, the broker assumes the consumer crashed or is stuck, and makes the message visible again for redelivery. The broker does not know whether the consumer is still processing or is dead. It only knows the clock.

**Stage 4 — Process.** The consumer does the actual work. This might be inserting a row into a database, calling an external API, sending an email, updating a cache, running a calculation. Whatever it is, this is the step that the entire system exists to perform. Notice that from the broker's perspective, this step is invisible. The broker doesn't know if the consumer is halfway through an important database write or sleeping in a loop. The broker just sees the clock.

This is the crucial gap: **delivered does not mean processed**. A message being in-flight is not work being done. It's work being attempted. A lot of bugs come from conflating these two states — writing a metric that increments on message fetch instead of on successful completion, or logging "processed" at the start of the handler instead of the end.

**Stage 5 — Acknowledge.** The consumer tells the broker "I'm done, this message can be removed from the queue." The broker deletes (or marks as consumed) the message and tears up the redelivery slip. The cycle is complete. Only at this point is it safe to say the message was both delivered and processed.

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer

    P->>B: publish message
    B->>B: persist to durable storage
    B-->>P: ack (message is safe)
    Note over B,C: Failure Point A here means no loss,<br/>broker still holds the message
    B->>C: fetch (message goes in-flight)
    C->>C: process (do the work)
    Note over C,B: Failure Point B here means a duplicate,<br/>visibility timeout expires, broker redelivers
    C->>B: acknowledge
    B->>B: remove message from queue
```
*The five-stage lifecycle of one message, with the two failure points this lesson's handle asks you to annotate.*

### The acknowledgment is the heartbeat of reliability

Why is the ack so important? Because it's the only signal the broker has. The broker cannot reach into the consumer's process and check whether the database write committed. It cannot observe the consumer's internal state. The ack is a one-bit signal — "I'm done" — and the entire reliability contract is built on it.

An unacknowledged message is a redelivered message, eventually. That's not a bug in the broker. That's the feature. You want the broker to redeliver if it doesn't hear back, because silence from a consumer usually means something went wrong. The broker assumes the worst, just like a good courier assumes the package isn't delivered until someone signs.

The only pathological case is a consumer that successfully processes a message but then crashes before it can send the ack. The broker redeliver, another consumer picks it up, and the work happens twice. This is **not a broker failure**. It is the expected behavior of an at-least-once delivery system, and it is the problem Rung 6 (Idempotent Consumers) is designed to solve. For now, just recognize that it's an inherent consequence of the design, not a defect.

### The ack placement spectrum: your first design decision

Where you place the ack in your consumer code is the single most consequential design decision at this rung. There is a spectrum, and both ends have costs.

**Ack before work (risk: silent loss).** The consumer fetches the message, sends the ack immediately, then does the work. If the consumer crashes between the ack and the completion of the work, the broker has already torn up the redelivery slip. The message is gone. The work never happened. No retry, no alarm — just silent loss. The system proceeds as if everything is fine, and you discover the gap later when a user complains or a reconciliation job finds missing data. This is dangerous, and the only legitimate reason to do it is when processing the same message twice is *so much worse* than losing it that you'd rather have loss. That scenario is rare and usually points to a design problem upstream.

**Ack after work (risk: duplicate processing).** The consumer fetches the message, does the work, then sends the ack. If the consumer crashes between completing the work and sending the ack, the broker redeliver. Another consumer (or the same one after restart) picks it up and does the work again. This is the standard model, and the standard expectation is that your processing logic is designed to handle it — or at least that you know duplicates can happen and you account for them. This is what "at-least-once delivery" means in practice: you will process it once in the happy path, and more than once when things go sideways.

**The invisible third option: auto-ack.** Many client libraries have a mode where the ack is sent automatically as soon as the message is handed to your callback, before your callback has even started running. This is sometimes called "auto-ack" mode. It is an ack-before-work model under the hood, and it often surprises developers who assume the library is smart enough to wait. Always check what your client library's default behavior is. Assuming it waits until your handler returns, when it actually acks on delivery, is one of the most common silent-loss bugs in production message queue code.

```javascript
channel.consume('orders', async (msg) => {
  await processOrder(JSON.parse(msg.content.toString())); // do the work first
  channel.ack(msg);                                        // ack only after it succeeds
}, { noAck: false });                                       // noAck: false disables auto-ack
```
*Manual acknowledgment with amqplib — the ack fires only after the handler's work has completed.*

### Durability: why the broker bothers writing to disk

At this point you might ask: why not just keep the message in memory? Memory is fast. Disk is slow. If the consumer is always running and always healthy, in-memory delivery would work perfectly well.

The answer is that the broker can't know those things. It can't know if the consumer will be healthy in 30 seconds. It can't know if its own process will be killed by an out-of-memory event. It can't know if the machine will lose power. The broker's job is to accept custody of a message and hold it reliably until delivery is confirmed — and "reliably" means surviving failures that the broker did not anticipate and cannot predict.

Writing to disk is the broker's way of materializing its promise. When it tells the producer "I have this," the disk write is what backs that statement up. In a replicated setup, the message is written to multiple machines before the ack goes back to the producer, so even a full machine failure doesn't break the promise.

This has a performance cost. Disk writes are slower than memory operations, and replication adds network round-trips. This is a genuine tradeoff, not a free lunch. Systems that need very high throughput sometimes relax durability guarantees (e.g., accept loss of the last few seconds of messages if the broker crashes) in exchange for performance. That's a legitimate choice — but it has to be a conscious choice, made with full knowledge of what you're trading away.

### Backpressure preview: when the pile grows

There is one more dynamics worth naming here, even though it gets its own full treatment in Rung 8. If the producer sends messages faster than the consumer processes them, the broker's queue grows. This is not immediately catastrophic — the broker is absorbing the spike, which is exactly what it's designed for. But unbounded growth is a problem. Memory fills up. Disk fills up. The broker starts dropping messages or slowing down producers.

This situation is called **backpressure**. The queue depth is a signal: a growing pile means the system is out of balance. Healthy queues are roughly stable in size. A queue that only ever grows is a queue on its way to a crisis. We'll revisit this properly at Rung 8, but start training your intuition now: queue depth is not just a metric, it's a diagnosis.

---

## The Workflow (copy this)

Use this workflow whenever you're reasoning about a new message queue system, debugging a reliability issue, or reviewing someone else's consumer code.

**Step 1 — Draw the three roles.**
Identify who is the producer (what system or service publishes messages), who is the broker (what technology or service holds and routes them), and who is the consumer (what system or service processes them). Write these down explicitly. In complex systems there can be multiple producers and many consumers; always start with one representative flow.

**Step 2 — Trace one message through the five stages.**
Walk through: publish → persist → fetch → process → ack. For each stage, write one sentence describing what actually happens in your system. Don't skip stages. "Fetch" and "process" are different things.

**Step 3 — At each stage, ask: what happens if a crash occurs here?**
Work through the five crash points:
- Crash during publish (before broker receives): producer gets an error or timeout, can retry safely. Result: message may not exist yet.
- Crash after broker receives but before broker persists: depends on broker durability settings. With strong durability, broker either committed or it didn't, producer knows which via ack/nack. With weak durability, potential loss.
- Crash during fetch (broker delivers to consumer, consumer crashes immediately): message is in-flight, visibility timeout expires, redelivered. Result: no loss, potential duplicate.
- Crash during processing (consumer is mid-work): same as above — visibility timeout, redelivery, potential duplicate.
- Crash after processing but before ack: broker redeliver, work happens twice. Result: duplicate.

**Step 4 — Classify each crash as: loss, duplicate, or neither.**
Map each crash scenario to its outcome. A crash before the broker persists risks loss. A crash after the consumer receives but before it acks risks duplication. A crash after the ack is neither — the message is safely done.

**Step 5 — Find the ack placement in your consumer code.**
Read the actual consumer code. Where is the ack? Is it before the database write? After? Is the client library auto-acking? Label it on the diagram.

**Step 6 — Ask: is this ack placement intentional?**
If the ack is before the work, is there a documented reason? If it's auto-ack, does the team know that? If it's after the work, is the processing logic designed to handle duplicates? Label the intent alongside the placement.

---

## Produce the Artifact

Your artifact is a sequence diagram of one message's lifecycle, annotated with two labeled failure points. You can draw this by hand, use a text-based sequence diagram format, or use any diagramming tool you prefer. The important thing is that every stage appears and both failure points are named with their outcome.

Here is a plain-text template. Copy it, fill in the system names for your context, and add the failure annotations.

```
SEQUENCE DIAGRAM: One Message's Lifecycle
==========================================

Systems: [Producer] ---> [Broker] ---> [Consumer]

STAGE 1: Publish
  [Producer] sends message payload to [Broker]
  [Broker] receives bytes over network

STAGE 2: Persist
  [Broker] writes message to durable storage (disk / replicated)
  [Broker] sends ack to [Producer]
  *** Producer now knows message is safe ***

  <<< FAILURE POINT A: Consumer crashes here (after broker ack, before fetch) >>>
  Outcome: NO LOSS — broker still holds the message, redeliver on next fetch.
  Classification: neither

STAGE 3: Fetch
  [Consumer] requests next message (poll) OR [Broker] pushes to [Consumer]
  Message moves to IN-FLIGHT state
  Broker starts visibility timeout clock

STAGE 4: Process
  [Consumer] performs work: [describe your actual work here, e.g. DB write, API call]

  <<< FAILURE POINT B: Consumer crashes here (mid-process, before ack) >>>
  Outcome: DUPLICATE — visibility timeout expires, broker redeliver, work runs again.
  Classification: duplicate

STAGE 5: Acknowledge
  [Consumer] sends ack to [Broker]
  [Broker] removes message from queue / marks consumed
  *** Message lifecycle complete ***

ACK PLACEMENT: [after work / before work / auto-ack — circle one]
ACK PLACEMENT INTENT: [document why]

ADDITIONAL NOTES:
  - Add FAILURE POINT C here if ack placement is before work (LOSS scenario)
  - Queue depth grows if producer rate > consumer rate (backpressure signal)
```

When you annotate the diagram for your actual system, make sure you:
- Name the specific work in Stage 4 (what does the consumer actually do?)
- Note whether the broker is replicated (does Stage 2 involve multiple machines?)
- Note the visibility timeout duration (how long before a crash triggers redelivery?)
- Note whether the client library uses auto-ack (check the docs for your specific library)

---

## Pitfalls

**Pitfall 1: Acking before the work is durably done (silent loss)**

The tell: The consumer sends an ack, then writes to a database. The database call fails or the process crashes. The message is gone. Downstream systems expect the data, it never appears, and there's no error in the queue system — only in the downstream.

Fix: Always put the ack after every side effect you care about. The rule is: "if the ack goes out, the work is done and observable." If you're writing to a database, the ack goes after the commit. If you're calling an external API, the ack goes after you receive a success response. The ack is the final step, not an intermediate one.

---

**Pitfall 2: Misunderstanding auto-ack mode**

The tell: A developer sets up a consumer, assumes the library waits for their handler to return before acking, but the library actually acks on delivery. Messages are processed at a normal rate in the happy path. Under load or during errors, messages silently disappear. Logs show messages received but outcomes are missing.

Fix: Read the documentation for your specific client library and version. Check what the default ack mode is. Explicitly configure manual ack mode if you need at-least-once processing guarantees. Treat auto-ack as a deliberate choice with known tradeoffs, not the default setting you inherited.

---

**Pitfall 3: Assuming a delivered message was processed**

The tell: A monitoring dashboard shows "messages delivered" as a proxy for "work done." Operations team reports the queue is healthy (low depth, high delivery rate) but the downstream system shows missing data. Post-mortem reveals consumer was crashing mid-handler after acking.

Fix: Instrument the work, not the delivery. Your metrics should record successful processing — "order confirmed," "email sent," "record updated" — not just "message received." Delivered is a starting gun, not a finish line. Track both and watch for divergence.

---

**Pitfall 4: Treating redelivery as a bug instead of the design**

The tell: Engineers see duplicate messages in their consumer and file a bug against the broker. They add code to suppress "the broker's duplicate messages" rather than making the processing logic idempotent. The real cause — a consumer crash before ack — goes unaddressed.

Fix: Redelivery is correct behavior for an at-least-once system. When you see a duplicate, ask why the ack didn't complete on the first delivery. Was it a crash? A timeout? A slow handler? Fix the root cause (speed up processing, increase visibility timeout, improve error handling), and separately make the processing idempotent so duplicates are harmless. Don't paper over a reliability gap with dedup logic that assumes duplicates are rare.

---

**Pitfall 5: Forgetting the consumer can crash mid-process**

The tell: The team tests the happy path extensively (message in, process runs, ack sent, all good) but never tests mid-process failure. The first time the consumer process is killed mid-handler in production — OOM, deployment restart, hardware issue — messages are processed twice and the system behaves incorrectly.

Fix: Explicitly test crash scenarios. Kill the consumer process during processing. Verify that the message is redelivered and processed again. Verify that processing it twice either produces correct results (idempotent) or produces an error that's caught and handled. Treat crash testing as a first-class part of your consumer's test suite, not an edge case.

---

**Pitfall 6: Ignoring queue depth as a signal**

The tell: The system appears healthy — no errors, consumers running, messages delivering. But a chart shows queue depth growing slowly over three weeks. Nobody acts because nothing is "broken." One day the broker runs out of disk, starts dropping messages, and the team scrambles.

Fix: Set alerts on queue depth, not just on error rates. A steadily growing queue is a sign that the consumer is slower than the producer. Act early: add consumers, optimize processing, or throttle the producer. The queue absorbing a spike is expected; the queue never draining is a slow emergency.

---

## Terms Used

**Acknowledgment (ack / nack)**: A signal sent from the consumer to the broker. An ack says "I processed this, remove it." A nack (negative acknowledgment) says "I can't process this, redeliver it or move it to a dead-letter queue." The ack is what closes the reliability loop.

**Auto-ack vs manual ack**: Auto-ack mode sends the acknowledgment as soon as the broker delivers the message to the consumer's callback, before the callback runs. Manual ack mode requires the consumer code to explicitly send the ack after completing work. Manual ack is the correct default for any system where losing a message silently is unacceptable.

**Broker**: The intermediary that accepts messages from producers, stores them durably, and delivers them to consumers. The broker is responsible for holding custody of messages and tracking which ones have been acknowledged. Examples include RabbitMQ, Amazon SQS, and Apache Kafka.

**Consumer**: The service or process that receives messages from the broker and performs work based on them. Consumers are responsible for fetching (or receiving), processing, and acknowledging messages.

**Delivered vs processed**: "Delivered" means the broker handed the message to the consumer's process. "Processed" means the consumer completed the intended work and that work is durably committed. These are distinct states. A message can be delivered but not processed (e.g., consumer crashed mid-handler). Metrics and logging should track both.

**Durability / persistence**: The broker's guarantee that a message will survive crashes. A durable broker writes messages to disk (and often replicates to multiple machines) before acknowledging the producer. Persistence is the property of surviving a restart; durability typically implies replication as well.

**In-flight message**: A message that has been delivered to a consumer but not yet acknowledged. The broker still holds the message and has a visibility timeout running. If the consumer doesn't ack within the timeout, the message becomes visible again for redelivery.

**Producer**: The service or process that creates and publishes messages to the broker. The producer hands off the message and does not wait for the consumer to process it.

**Queue**: A data structure held by the broker that stores messages in order and delivers each message to one consumer. A queue typically removes the message after it is acknowledged (contrast with a log, which retains messages for replay — covered in Rung 3).

**Redelivery**: The act of the broker re-sending a message to a consumer after the visibility timeout expires without an ack. Redelivery is the mechanism that implements at-least-once delivery guarantees. It means a consumer may receive the same message more than once.

**Visibility timeout / lock timeout**: A timer the broker starts when it hands a message to a consumer. If the consumer does not acknowledge within this window, the broker assumes the consumer failed and makes the message visible for redelivery. Setting this too short causes spurious redeliveries for slow-but-healthy consumers; setting it too long delays recovery from actual crashes.

---

## Going Deeper

**Read:**
At this rung, the most important reading is the documentation for whatever broker you're using in practice. Find the section on acknowledgment modes. Read what the default is. Find the section on visibility timeout or lock duration. Read what happens when it expires. This one hour of reading will prevent the most common production bugs.

If you want a conceptual foundation, look up "reliable messaging" in the context of enterprise integration patterns. The patterns from that tradition — the ones about guaranteed delivery and exactly-once processing — are the intellectual ancestors of every modern message broker.

**Practice:**
Write the smallest possible consumer you can. Fetch one message, print it, wait ten seconds, then ack it. Before the ten seconds expire, kill the process. Restart it. Watch the message redeliver. This is the most valuable five minutes of hands-on work you can do at this rung. You will understand redelivery as a felt reality, not just a described concept.

Then modify it: ack immediately on receipt, then do the ten-second "work." Kill the process during the ten seconds. Restart. Observe that the message is gone. You just produced a silent loss. That feeling is what you're guarding against in every consumer you write afterward.

**Bridge to Rung 3:**
You've traced a message through one complete lifecycle. At Rung 3, you'll discover that the data structure holding messages matters as much as the lifecycle. A **queue** removes a message when it's consumed — once it's gone, it's gone, and no other consumer can read it. A **log** works differently: it appends messages and lets each consumer track its own position. Consumers can re-read old messages. Multiple independent consumers can read the same data without competing. This shape difference isn't just an implementation detail — it determines which problems a system is suited for. Rung 3 will show you when to pick each shape and what you lose when you choose wrong.
