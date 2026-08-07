# Event Sources and Invocation Models
> A function only runs because something woke it up — and *what* woke it up decides whether it's guaranteed to run, how it retries, and how it fails.

**Tier:** 2/10 - Event Sources | **Lesson handle:** `event-sources`

## Intuition

A FaaS function has no front door of its own. It doesn't listen on a port, it doesn't poll a queue in a loop, it doesn't have a `while(true)`. It sits completely dormant until the platform decides to invoke it, hands it one event as an argument, and waits for it to return.

That means the *event source* — the thing that decides to invoke the function — is doing half the architectural work. Change the event source and you change the function's contract: whether the caller waits for an answer, whether a failure gets retried automatically or just vanishes, whether "the event" means one HTTP request or a batch of a hundred queue messages arriving as a single array. You cannot understand a serverless system by reading the handler code alone; you have to read the trigger configuration next to it.

Think of it like the difference between a person who answers the phone (someone is on the line right now, waiting) versus a person who checks a mailbox once a day (nobody's waiting, but if the letter says "no reply needed" and it gets lost, nobody follows up either). Same person, same skills — completely different obligations depending on how the message arrived.

## What's actually happening

Every serverless invocation starts with one of two invocation models, independent of which event source triggered it:

- **Synchronous (push, request/response)** — the caller is on the line. It sent the event and is blocked waiting for the function's return value. The platform does not retry on failure — if the function errors, the error propagates straight back to the caller, and it's the caller's job to decide whether to retry.
- **Asynchronous (push, fire-and-forget)** — the caller handed the event to the platform and moved on; it does not get the return value and often isn't even watching for success. The platform itself takes responsibility for delivery: it queues the event internally and retries the invocation automatically on failure, per a retry policy (attempt count, backoff), before optionally routing the event to a dead-letter destination if all retries are exhausted.

Layered on top of that is a second axis — **push vs. poll**:

- **Push sources** hand the event directly to your function. HTTP requests, and most asynchronous "fire this now" triggers, are push.
- **Poll sources** don't push anything. The platform itself runs a poller that continuously reads from the source (a queue, a stream) and invokes your function with a batch of records it pulled. Your function never sees "the queue" — it only ever sees the batch the poller handed it.

Four event source shapes cover the vast majority of real systems, and each one lands differently on these axes (per AWS Lambda's documented event source model):

**HTTP requests** (an API gateway routing a request to a function) are the textbook synchronous case. A client is waiting on a socket. If your function throws, that error becomes the HTTP response — a 5xx — right now. There is no automatic retry, because retrying an HTTP request that already had a side effect (charged a card, wrote a row) is exactly the kind of thing you don't want a platform doing invisibly on your behalf. Retry, if it happens, is the caller's (or the browser's, or the mobile app's) decision.

**Queue messages** (one message, one logical unit of work sitting in a queue) are the classic poll-based, asynchronous-flavored case. The queue holds messages until a poller invokes your function with a batch. Critically, a message a function fails to process is *not* deleted from the queue — it becomes visible again after a timeout and gets redelivered, up to some maximum-receive-count, after which it's typically routed to a dead-letter queue instead of retried forever. This is a different retry mechanism than the async-invoke retry above: it's the queue's own visibility-timeout/redrive mechanism, not the function platform retrying an invoke.

**Schedules** (a cron-like rule that fires a function every N minutes, or at a fixed time) are push and asynchronous. Nothing is waiting for the output; if the invocation fails, the platform's async retry policy kicks in, then a dead-letter destination if configured. Nobody notices a missed cron tick unless you build monitoring for it — there's no caller staring at a broken response.

**Streams** (an ordered, partitioned log like a change-data-capture stream or an event stream) are poll-based like queues, but with a twist: the poller reads records *in order per partition (shard)* and, on a batch failure, by default it will not skip past the failing record — it retries that batch (up to a configurable retry limit or expiration window) before either giving up on it (with data loss for that batch, if unconfigured) or, with the right configuration, reporting partial failures so only the failed portion of the batch is retried while good records advance. This "stuck shard" behavior is the sharpest edge in streams: a single poison-pill record can block an entire partition's downstream progress until it's handled.

The shared idea underneath all four: **the event source owns the delivery guarantee, not the function.** Your handler code is identical in shape (take an event, do work, return or throw) regardless of source — but what happens when it throws is entirely determined by which source called it. Reading a function's code tells you what it does. Reading its trigger config tells you what happens when it fails, which is usually the more important fact.

```mermaid
flowchart TD
    A[Event occurs] --> B{Push or poll?}
    B -->|Push| C{Sync or async?}
    B -->|Poll| D[Platform poller reads a batch]
    C -->|Sync: HTTP request| E["Caller waits.\nError = caller sees failure now.\nNo platform retry."]
    C -->|Async: schedule, fire-and-forget| F["Caller doesn't wait.\nError = platform retries per policy,\nthen DLQ."]
    D --> G{"Batch item fails?"}
    G -->|Queue| H["Message becomes visible again,\nredelivered up to a limit,\nthen DLQ."]
    G -->|Stream| I["Shard retries the batch in order;\ncan block the partition\nuntil resolved or skipped."]
```
**One event source, one delivery contract — the function's own code never decides how failure is handled.**

> **Common misconception:** "My function has a `catch` block, so I've handled retries." A `catch` block only stops the *current* invocation from throwing — it says nothing about whether the platform or the queue decides to invoke your function again for the same event. Retry behavior lives in the trigger configuration (visibility timeout, max receive count, async retry attempts, DLQ target), not in your code. You can write a perfectly correct handler and still get zero retries (sync HTTP) or infinite-feeling retries (a queue message that always throws, redelivered until it hits the DLQ threshold).

## The workflow (copy this)

When you're handed a new event source, or designing a new trigger, run this checklist before writing a line of handler code:

1. **Classify push vs. poll.** Is something invoking you directly with one event, or is a platform-managed poller handing you a batch it pulled itself? This determines whether "one invocation = one event" even holds.
2. **Classify sync vs. async.** Is a caller blocked waiting for your return value, or did they already move on? This determines who is responsible for retry — you telling the caller to retry (sync) vs. the platform retrying you (async).
3. **Find the retry knob for this specific source.** HTTP: none, it's the caller's problem. Async invoke: retry attempt count + backoff, then a DLQ/failure destination. Queue: visibility timeout + max receive count, then DLQ. Stream: batch retry + bisect-on-error/partial-batch-failure settings + a maximum record age, then either skip or block the shard.
4. **Decide what "poison pill" means for this source, and where it lands.** A single event that always throws — where does it end up if you do nothing? (Silently dropped after N attempts? Blocking a whole partition forever? Returned to the end user as a 500 immediately?) If the honest answer is "I don't know," that's the thing to fix before shipping.
5. **Make the handler idempotent if retries are possible at all.** Anywhere retries exist (async, queue, stream), the same event can invoke your function more than once. Design the handler so processing the same event twice is safe (dedupe key, upsert instead of insert, idempotency token) — don't design for "this only runs once" unless the source is synchronous HTTP with no upstream retry either.
6. **Decide on batch size and partial-failure handling for poll sources.** For queues and streams, you control (within limits) how many records arrive per invocation. A bigger batch is more efficient per invocation but means one bad record can fail — and potentially cause redelivery of — a lot of good ones, unless you report partial batch failures so only the bad items get retried.

## Produce the artifact

Take one function you're designing (or one you already have) and fill this table out completely — if you can't fill a cell, that's the gap to close before you ship:

| Event source | Push or poll | Sync or async | Who retries, and how | Where a poison-pill event ends up |
|---|---|---|---|---|
| *(e.g. "checkout" HTTP endpoint)* | | | | |
| *(e.g. "order-events" queue)* | | | | |
| *(e.g. nightly cleanup schedule)* | | | | |
| *(e.g. "clickstream" stream)* | | | | |

Then write one sentence per row: "If this event fails every time it's attempted, the eventual outcome is ___." If you can't finish that sentence for a row, go configure the DLQ/failure destination for that source before moving on — an event source with no defined failure destination isn't a design decision, it's a bug waiting for a bad day.

## Pitfalls

- **Assuming all failures retry.** Synchronous HTTP invocations get zero platform-level retries. If your handler throws on a transient blip (a downstream timeout), that's a hard failure returned to the caller instantly — no safety net unless the caller itself retries.
- **Assuming retries are exactly-once.** They're not — they're at-least-once. Async retries, queue redelivery, and stream batch retries can all cause the same event to reach your handler more than once (including cases where your function *succeeded* but the success acknowledgment didn't make it back to the source in time). Non-idempotent handlers (e.g., "increment a counter," "charge a card") will double-process under retry.
- **Treating a queue batch as a single event.** A poll-based invocation typically hands you an array of messages, not one. Code that assumes `event` is a single record breaks — or silently only processes the first item — the moment the queue delivers a batch of more than one.
- **Ignoring stream ordering and stuck shards.** Streams process records in order *per partition*. A record that always throws can block everything behind it on that partition until it's handled, ages out, or you configure partial-batch-failure reporting to let the poller skip past it. This is invisible in local testing with single records and only shows up under real, ordered load.
- **No dead-letter destination configured.** If you don't set one, "what happens after N failed attempts" defaults to whatever the platform does by default for that source — which for some sources means the event is simply dropped. Silent data loss is a config decision, even when nobody decided it on purpose.
- **Conflating "async invocation" with "queue/stream poll."** Both retry automatically and both can end in a DLQ, but the retry mechanics are different (invoke-level retry policy vs. source-level visibility timeout / batch retry) and they're configured in different places. Don't assume tuning one tunes the other.

## Terms used

- **Event source** — the thing that causes a function to be invoked (HTTP gateway, queue, scheduler, stream).
- **Push source** — hands the event to your function directly (e.g., HTTP gateway, async invoke).
- **Poll source** — the platform runs a poller that pulls a batch from the source and invokes your function with it (e.g., queue, stream).
- **Synchronous invocation** — caller blocks for the return value; no platform retry on error.
- **Asynchronous invocation** — caller doesn't wait; platform queues internally and retries per policy, then can route to a failure destination.
- **Dead-letter queue / failure destination (DLQ)** — where an event goes after exhausting its retry budget, so it isn't silently lost.
- **Visibility timeout** — (queues) how long a message is hidden from other consumers after being handed out, before it reappears if not acknowledged/deleted.
- **Max receive count** — (queues) how many redelivery attempts before a message is routed to a DLQ.
- **Batch** — the set of records a poll-based invocation hands your function in one call.
- **Poison pill** — an event that fails every time it's processed, threatening to retry forever or block a partition.
- **Partial batch failure reporting** — a mechanism (on queue and stream sources) letting your function report *which* items in a batch failed, so only those get retried instead of the whole batch.
- **Shard / partition** — an ordered subdivision of a stream; ordering guarantees hold within a shard, not across the whole stream.

## Going deeper

AWS Lambda's own documentation is the clearest primary source for this rung — specifically its separate pages on synchronous invocation, asynchronous invocation, and poll-based (event source mapping) invocation, which lay out the exact retry, DLQ, and batching behavior per model. Read those three pages back to back; the retry-policy differences between them are the whole point of this lesson and are easy to blur together from memory. If your platform isn't AWS, the same three-way taxonomy (sync / async / poll) shows up under different names — look specifically for how each platform documents its retry and dead-letter behavior per trigger type, not just its "supported triggers" list.

## Check yourself

1. Your function is triggered by a queue and always throws on one specific malformed message. Walk through, step by step, what happens to that message over time — and where it ends up if you've configured nothing beyond the default.
2. Why does an HTTP-triggered function get no automatic retry, while an async-invoked function does? What's the underlying reason this is the sane default rather than an oversight?
3. What does "poll-based" mean for a queue or stream trigger, and why does that imply your handler might receive more than one event per invocation?
4. Explain why a stream source with ordering guarantees can end up "stuck" in a way a queue source generally doesn't.
5. What's the difference between the async-invocation retry policy and a queue's visibility-timeout/max-receive-count retry mechanism? Why are they configured in different places even though both eventually lead to a DLQ?

<details>
<summary>Answers</summary>

1. First attempt fails, error thrown. Depending on config, the message becomes visible again after the visibility timeout and is redelivered — this repeats up to the max receive count. Once exhausted, if a DLQ is configured, the message moves there for manual inspection; if no DLQ is configured, the message is eventually dropped (default behavior varies by platform, but "configured nothing" is exactly the gap to avoid).
2. Because a synchronous caller is already holding an open connection and often has already caused or is about to cause a side effect tied to *this specific request* — automatically re-invoking on the platform's own initiative could double the side effect without the caller's knowledge or consent. Retry-on-failure is a decision that belongs to whoever initiated the call and can reason about idempotency on their end, not to the platform.
3. It means a platform-managed process is the one calling your function, having pulled records off the source itself, rather than the source pushing directly. The poller batches multiple records into one invocation for efficiency, so `event` may be a list, not a single item — code written assuming one record silently mishandles the rest of the batch.
4. Streams (and their shards/partitions) guarantee ordered delivery within a partition, so the poller can't skip a failing record and move to the next without breaking that guarantee (or you explicitly opting into partial-batch-failure/skip behavior) — meaning a poison-pill record can block everything queued behind it on that shard. A standard queue has no such ordering contract, so a bad message can simply be set aside (via redelivery/DLQ) without holding up unrelated messages.
5. Async-invocation retry governs re-attempting the *invocation itself* (the platform re-calls your function with the same event) and is configured on the function/event trigger as retry attempts + a failure destination. A queue's visibility-timeout/max-receive-count mechanism governs whether a *message* gets redelivered by the queue for any consumer to pick up, and is configured on the queue, independent of the function. They're different systems because one is about "did this invocation succeed" and the other is about "was this message ever successfully consumed" — a distinction that matters once you have multiple consumers or manual acknowledgment logic.

</details>

## TL;DR

A function's behavior on failure is decided entirely by its event source, not by its code. Push sources hand you the event directly; poll sources have the platform pull a batch for you. Synchronous invocations (HTTP) leave retry to the caller and give you zero safety net; asynchronous invocations (schedules, fire-and-forget) get platform-managed retries and a dead-letter destination. Queues redeliver unacknowledged messages up to a max count, then DLQ. Streams process in order per partition and can get stuck on a poison-pill record unless you configure partial-batch-failure handling. Because retries can happen anywhere except plain sync HTTP, and are always at-least-once, handlers should default to idempotent — and every trigger you ship should have an explicit, known answer to "what happens if this event fails forever."
