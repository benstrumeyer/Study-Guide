# Leveling the Load: Queue, Competing Consumers, Throttling
> A queue turns a spike into a line, many consumers drain it in parallel, and throttling is the bouncer when the buffer overflows.

**Tier:** 6/10 - The Line | **Lesson handle:** `queue-based-load-leveling`

## Intuition

Picture a coffee shop with one barista and a rush of forty people arriving in the same two minutes. Two ways to handle it. Option one: hire forty baristas standing idle all day so nobody ever waits — expensive, most of the day wasted capacity. Option two: put a line at the door. People still get served in roughly the same order, the barista works at a sustainable pace, and nobody actually *needs* to wait more than a few minutes because the rush is only two minutes long — the line just absorbs the shape of the spike and lets the barista drain it steadily.

That line is a queue. The barista is a consumer. If the rush is bad enough that even a line isn't fair — say a fire alarm sends 500 people through the door in ten seconds — the shop puts up a sign: "we can only let in 10 at a time, please wait outside." That's throttling: refusing or delaying admission on purpose, instead of letting the queue grow without bound or the barista collapse.

Queue-based load leveling is the coffee-shop line applied to two software components that don't talk directly. Competing consumers is hiring more than one barista to work the same line. Throttling is the "please wait outside" sign. All three exist because producers and consumers rarely produce and consume at the same rate, and coupling them directly means the slower one's bad day becomes the faster one's outage.

## What's actually happening

Without a queue, a producer (say, a web API handling image uploads) calls a consumer (an image-resizing service) directly and synchronously. If the producer's request rate spikes — a marketing email goes out, a batch job kicks off — the consumer has to scale instantly to match, or every caller waiting on it starts timing out. This is *temporal coupling*: the producer's pace and the consumer's pace are forced to be identical, in real time, or the system fails.

**Queue-based load leveling** breaks that coupling by inserting a durable, ordered (or at least FIFO-ish) buffer between producer and consumer. The producer writes a message and returns immediately — it doesn't know or care how fast the consumer works. The consumer reads messages at whatever pace it can sustain and acknowledges each one after processing. The queue's depth becomes the shock absorber: it grows during a spike, shrinks during the lull, and the consumer never sees anything worse than "keep working," never "handle 50x normal load in the next second."

This is a *rate-decoupling* pattern, not a *scale-avoidance* pattern. It doesn't mean the consumer never needs more capacity — if the average arrival rate permanently exceeds the average service rate, the queue grows forever and you have a real capacity problem no buffer will fix. The pattern buys you time and smooths bursts; it does not manufacture throughput from nothing. This is where it connects to [resilience-failure-handling](../../resilience-failure-handling/_index.md): a queue is itself a form of resilience against burst failure, but it has to be paired with actual capacity planning, not used as a substitute for it.

**Competing consumers** is the next move once you have a queue: instead of one consumer draining it, run a pool of identical consumer instances, all pulling from the same queue. Each message is delivered to exactly one consumer (this is the contract most queue systems give you — competing, not broadcasting). This buys you two things. First, parallelism — drain the queue faster by adding workers, which is usually cheaper and faster to scale than trying to make one worker instance handle more per second. Second, availability — if one consumer instance crashes mid-message, a well-built queue makes that message visible again for another consumer to pick up (this is the "visibility timeout" or "lock" mechanism most managed queues implement), so a single consumer death doesn't lose work.

Competing consumers only work cleanly when message processing is safe to retry and doesn't depend on strict global ordering. If message order across the whole queue matters (not just within one producer's stream), competing consumers actively breaks that guarantee, because two consumers can finish out of order. Some queue systems solve this with partitioning — a partition key ensures all messages for a given key go to the same consumer in order, while different keys parallelize freely.

**Throttling** is what happens when leveling isn't enough — when the queue itself is at risk of growing unbounded (cost, memory, or the queue service's own limits) or when the real constraint is a downstream system that must never see more than N requests per second no matter how many workers you throw at it (a third-party API with a rate limit, for instance). Throttling means the system deliberately says no — rejecting, delaying, or degrading incoming requests — rather than accepting everything and hoping the queue or consumer absorbs it. It's a pressure-relief valve applied further upstream than the queue, often right at the producer's front door.

Throttling strategies differ in what they sacrifice:
- **Reject** — return an error (e.g. HTTP 429) immediately once a rate limit is hit. Fast, honest, pushes the retry decision to the caller.
- **Delay** — hold the request and let it through more slowly (a token-bucket or leaky-bucket limiter), smoothing rather than dropping.
- **Degrade** — serve a cheaper or partial response instead of the full one under load, keeping the system responsive at reduced quality.
- **Shed by priority** — drop or delay low-priority traffic first so critical traffic still gets through.

The mental model that ties all three together: **a queue is a buffer in time, competing consumers is a buffer in parallelism, throttling is a boundary in rate.** You use the first two to absorb variability you can afford to absorb, and the third to protect the things you can't let anyone overwhelm — whether that's your own database, a partner API with a contract, or your cloud bill.

```mermaid
flowchart TD
    P["Producer(s)<br/>e.g. upload API"] -->|enqueue, don't wait| Q[("Queue<br/>durable buffer")]
    Q -->|deliver 1 msg to 1 consumer| C1["Consumer 1"]
    Q -->|deliver 1 msg to 1 consumer| C2["Consumer 2"]
    Q -->|deliver 1 msg to 1 consumer| C3["Consumer 3"]
    C1 -->|ack on success| Q
    C2 -->|ack on success| Q
    C3 -->|ack on success| Q
    T["Throttle at the edge<br/>reject / delay / shed"] -.->|guards| P
```
**A producer drops work into a durable queue; a pool of competing consumers drains it in parallel; throttling guards the front door when even the queue can't be allowed to grow.**

## The workflow (copy this)

1. **Confirm you actually have a rate mismatch, not just a slow operation.** If the consumer is uniformly too slow for the steady-state load, a queue delays the pain, it doesn't fix it — fix the consumer or add capacity first.
2. **Pick a queue technology and its delivery contract.** Decide up front: at-least-once or exactly-once delivery, ordering guarantees (global FIFO, per-key FIFO, or none), and max message retention. This decision shapes everything downstream, especially point 4.
3. **Make the producer's enqueue path fire-and-forget from the caller's perspective.** The producer writes to the queue and returns success once the write is durable — it does not wait for the message to be processed.
4. **Design consumers to be idempotent.** Because most queues guarantee at-least-once delivery, the same message can arrive twice (e.g., consumer crashes after processing but before acking). Processing must be safe to repeat — use an idempotency key, a "already processed" check, or a naturally idempotent operation.
5. **Run consumers as a pool (competing consumers), sized to target queue depth, not to eliminate it.** The goal is a queue depth that drains within your acceptable latency SLA during normal operation, with headroom to absorb the expected spike shape. Autoscale consumer count on queue depth or age-of-oldest-message, not on CPU alone — CPU can look idle while the queue backs up if the bottleneck is I/O.
6. **Handle poison messages.** Set a max-retry count per message; after that, move it to a dead-letter queue instead of retrying forever. Alert on dead-letter queue depth — it's a leading indicator of a broken consumer or a malformed producer.
7. **Add throttling at the boundary that must never be overwhelmed** — the producer-facing API if you're protecting your own queue/cost, or a rate limiter in front of a downstream call if you're protecting a third party. Choose reject vs. delay vs. degrade based on what the caller can tolerate.
8. **Instrument queue depth, message age, consumer throughput, and dead-letter count** as first-class metrics — these are the health-endpoint-monitoring equivalent for an async pipeline (see [health-endpoint-monitoring](./L03-health-endpoint-monitoring.md)). A queue with no depth/age dashboard is a queue you're flying blind on.
9. **Load-test the spike shape you actually expect**, not just steady-state throughput — verify the queue absorbs the burst and consumers drain it back to baseline within your SLA.

## Produce the artifact

Take a real (or realistic) burst-prone workflow from your own system — image processing, order confirmation emails, webhook fan-out, batch report generation, anything where requests currently call a slow downstream synchronously. Produce a one-page design note with:

1. **Current state**: producer calls consumer directly/synchronously; what breaks under a 10x spike (be specific: timeouts, retries storming the consumer, cascading failure into other services).
2. **Target state**: draw the queue + competing consumers + throttle diagram (like the one above) for your actual components.
3. **Delivery contract decision**: at-least-once or exactly-once, ordering needs (global, per-key, or none), and why.
4. **Idempotency plan**: exactly how a duplicate delivery of your specific message type is detected and safely no-op'd.
5. **Consumer scaling rule**: the metric and threshold that adds/removes consumer instances (e.g., "add a consumer per 500 messages of queue depth, remove when depth < 100 for 5 minutes").
6. **Poison message policy**: retry count, backoff, and dead-letter destination.
7. **Throttle point**: where in the flow you throttle, what strategy (reject/delay/degrade/priority-shed), and the limit value with its justification (a downstream contract, a cost ceiling, or your own database's write capacity).

This should read like something you'd actually attach to a design review, not a essay — bullets and a diagram are fine.

## Pitfalls

- **Using a queue to paper over a consumer that's permanently too slow.** If average arrival rate > average service rate, the queue grows forever regardless of buffering — you need more or faster consumers, not a bigger buffer.
- **Skipping idempotency because "it usually works."** At-least-once delivery is a *guarantee*, not a rare edge case — duplicate delivery will happen in production, typically during a deploy or a consumer crash, at the worst possible moment.
- **No dead-letter queue, or a dead-letter queue nobody watches.** Without one, a single malformed message can retry forever and starve the consumer pool of capacity for everything else; with one but no alerting, poison messages silently accumulate until someone notices data is missing.
- **Competing consumers when order actually matters.** If downstream logic assumes message A always processes before message B, a naive competing-consumer pool will eventually violate that and produce subtly wrong results — not crashes, wrong answers, which are far harder to catch.
- **Confusing "the queue is empty" with "the system is healthy."** A queue can be empty because nothing is being produced, or because consumers are silently dropping messages. Track throughput and error rate, not just depth.
- **Throttling with a hard reject and no guidance to the caller.** A bare 429 with no `Retry-After` header or backoff hint pushes callers to hammer you immediately again, defeating the purpose — always tell the caller when/how to retry.
- **Sizing consumer autoscaling on CPU when the bottleneck is I/O-bound work** (network calls, disk, a downstream API). Consumers can sit at 5% CPU while queue depth climbs, because they're all blocked waiting on something else — scale on queue depth/age instead.
- **Treating the queue as a database.** Queues are usually not queryable, not great for long-term storage, and often have message-size or retention limits. If you need to search "all messages from user X," you want a real data store, with the queue only carrying a reference to it.
- **Reaching for this pattern when a request truly needs a synchronous answer.** If the caller cannot proceed without the result (e.g., "is this payment approved," where the UI blocks on the answer), queuing just adds latency and complexity for no decoupling benefit — this pattern is for work that can be deferred, not for anything the caller is waiting on the result of.

> **Common misconception:** "A queue means the request eventually succeeds." A queue only guarantees the message will be *delivered* to a consumer (per the delivery contract you chose) — not that processing will *succeed*. A consumer can pull a message and fail every time (bad data, a downstream outage, a bug) — that's exactly what the dead-letter queue and retry policy exist to catch. The queue moves the point of failure; it doesn't remove it.

## Terms used

- **Producer** — the component that creates work and writes it to the queue.
- **Consumer** — the component that reads work from the queue and processes it.
- **Competing consumers** — a pool of consumer instances pulling from the same queue, where each message goes to exactly one consumer.
- **Visibility timeout / lock** — the window during which a delivered-but-unacknowledged message is hidden from other consumers, so it isn't double-processed while being worked on; if the consumer doesn't ack in time, the message becomes visible again.
- **At-least-once delivery** — the queue guarantees every message is delivered at least once, but may deliver the same message more than once.
- **Exactly-once delivery** — a stronger (and often more expensive or limited) guarantee that a message is processed exactly one time; not all queue technologies offer this natively, and it typically requires idempotency support cooperating with the queue.
- **Idempotency** — a property of an operation where performing it multiple times has the same effect as performing it once.
- **Dead-letter queue (DLQ)** — a separate queue where messages that repeatedly fail processing are routed instead of retried forever.
- **Poison message** — a message that cannot be successfully processed no matter how many times it's retried, usually due to malformed data or a bug triggered specifically by its contents.
- **Throttling** — deliberately limiting, delaying, or rejecting incoming work to keep a system within a safe operating rate.
- **Token bucket / leaky bucket** — common rate-limiting algorithms: token bucket allows bursts up to a capacity then refills at a fixed rate; leaky bucket smooths output to a constant rate regardless of input burstiness.
- **Backpressure** — the general concept of a downstream component signaling upstream to slow down, of which throttling is one implementation.
- **Queue depth** — the current number of unprocessed messages in the queue.

## Going deeper

- Microsoft Azure Architecture Center's cloud design pattern catalog documents **Queue-Based Load Leveling**, **Competing Consumers**, and **Throttling** as three separate, related patterns — the framing this lesson draws on. Worth reading each entry directly for their "issues and considerations" sections, which are more exhaustive than this lesson's pitfalls list.
- AWS's Well-Architected Framework and its Reliability Pillar whitepaper discuss queue-based decoupling and throttling under "workload architecture" and "manage demand and supply" — useful for connecting this pattern back to the pillar-level tradeoffs from Tier 2.
- Look up your specific cloud's managed queue offering's delivery-guarantee documentation before committing to an idempotency strategy — the exact at-least-once mechanics (visibility timeout duration, redelivery conditions) differ enough between vendors and even between queue types from the same vendor that it changes your design.
- This lesson connects forward to CQRS and Saga (Tier 9) — a queue is frequently the transport that carries the events or commands in an event-driven or saga-based flow; see [event-driven-architecture](../../event-driven-architecture/_index.md) for the broader messaging picture this pattern is one piece of.
- For the "what happens when a consumer instance is unhealthy and shouldn't receive more messages" question, see Tier 3 on health endpoint monitoring — the two patterns compose: an autoscaler that adds/removes consumer instances needs to know an instance is alive before routing it more queue work.

## Check yourself

1. Why does adding more consumer instances to a queue (competing consumers) not help if the *average* arrival rate permanently exceeds the *average* processing rate?
2. A consumer crashes after finishing work but before acknowledging the message. What happens to that message, and what must the consumer be built to tolerate as a result?
3. You have a downstream third-party API with a hard rate limit of 100 requests/second. Would you solve this with a bigger queue, more competing consumers, or throttling — and why don't the other two options fix it?
4. What's the difference between a queue growing because of a temporary spike (expected, fine) and a queue growing because of a real capacity shortfall (a problem) — what metric would you look at to tell them apart?
5. Why is a dead-letter queue necessary even when your delivery contract already guarantees at-least-once delivery?

<details>
<summary>Answers</summary>

1. Competing consumers add parallelism, which increases the *maximum sustainable processing rate* — but if the true average incoming rate is still higher than what even the scaled-out pool can sustain, the queue depth trends upward indefinitely regardless of how many consumers you add; you've raised the ceiling but the workload exceeds it anyway. The fix is more/faster capacity or reducing arrival rate, not more buffering.
2. The message becomes visible again after the visibility timeout expires (since it was never acknowledged), and another consumer instance will pick it up and process it again. The consumer logic must be idempotent — processing the same message twice must not double-charge, double-send, or otherwise duplicate the real-world effect.
3. Throttling, applied at the point where you call the third-party API — because the limit is a hard external constraint independent of your own scale. A bigger queue just delays the same 100/sec problem and grows unboundedly if your production rate exceeds it long-term. More competing consumers makes it worse, not better — more workers calling the API in parallel means you blow past the rate limit faster, not that the limit goes away.
4. Look at queue depth *trend over time relative to arrival pattern*, not a single snapshot: a spike-driven queue grows during the burst and then drains back toward baseline once the burst passes and consumers catch up; a capacity-shortfall queue keeps climbing (or never returns to a low baseline) even during quiet periods, because processing rate is structurally below arrival rate. Message age (how old is the oldest unprocessed message) is often the clearer signal than raw depth.
5. At-least-once delivery guarantees *delivery* to a consumer, not *successful processing*. A message can be delivered correctly every time and still fail every time it's processed (bad data, a bug, a permanently unavailable downstream dependency) — without a DLQ and a retry cap, that message retries forever, consuming consumer capacity and never resolving; the DLQ is what turns an infinite failure loop into a bounded, observable, actionable one.

</details>

## TL;DR

A queue decouples producer and consumer in time, letting a producer keep moving while a consumer works through a burst at its own sustainable pace — but it only buys time against temporary spikes, it doesn't create capacity a system doesn't have. Competing consumers scale that draining in parallel by running a pool of consumers against the same queue, trading strict ordering for throughput and per-instance-crash resilience — safe only when processing is idempotent and order doesn't need to be global. Throttling is the boundary control for when even a queue shouldn't be allowed to keep absorbing load — whether to protect your own cost/capacity or a downstream system's hard limit — implemented as reject, delay, degrade, or priority-based shedding depending on what the caller can tolerate. Together: queue absorbs bursts in time, competing consumers absorbs them in parallelism, throttling draws the line neither is allowed to cross.
