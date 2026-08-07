# Work Off the Request Path — Jobs, Queues, and Messaging

Everything you've built so far happens *inside* the request: the client opens a connection, your handler runs synchronously, and the client waits. That model is correct and simple right up until the work inside the handler is slow, unreliable, or too important to lose — then it becomes a liability. This level is about recognizing that boundary and building the machinery on the other side of it: background jobs, the queues that carry them, and the delivery guarantees (and their absence) you have to design around instead of wish away.

This also marks a shift in the kind of problem you're solving. Levels 1–6 were mostly about correctness within a single request. Level 7 introduces *time* and *failure* as first-class design constraints — work that spans multiple attempts, processes, and possibly days, where a crash halfway through is not a hypothetical but a Tuesday. The patterns here — idempotency, acknowledgement, backoff, the outbox — are how you keep correctness when you can no longer guarantee that anything happens exactly once, in order, or without interruption. That's why this level builds on L4 (transactions) and L6 (validated, authorized work): work is only safe to hand off to run later if you already know how to make it atomic and know it was allowed to happen in the first place.

## Why the request path has to stay fast

Start with the constraint, because everything else is a consequence of it. A request handler that takes 30 seconds is not just "slow" — it compounds. The client holds an open connection (and possibly a mobile radio) with no feedback. Your server holds a thread, worker slot, or event-loop turn (depending on your concurrency model, from L2) for the whole 30 seconds, so under load a modest number of slow requests can exhaust your concurrency budget and starve requests that had nothing to do with the slow one. Reverse proxies and load balancers have their own timeouts (commonly in the 30–60 second range) that will kill the connection and hand the client a 502 or 504 regardless of whether your handler would eventually have succeeded. And if the process crashes or is redeployed mid-request — routine in a system with rolling deploys — whatever partial work the handler did is gone, with no record it was ever attempted.

None of this is about "slow" in an absolute sense; a request that reliably takes 50ms is fine. The problem is variance and risk: a third-party API that might hang, a video encode that takes minutes, an email provider that occasionally times out, a report that scans millions of rows. Three properties should trigger you to move work off the request path: it's **slow** (out of proportion to a single click), **bursty** (an email blast or signup spike would overwhelm your web tier if done inline), or it **must survive a crash** (a payment that has to eventually settle even if the accepting process dies). If none of those apply, keep the work synchronous — asynchrony adds a moving part you have to run and monitor, plus a gap between "the user did X" and "X actually happened" that someone now has to observe.

## Synchronous vs. asynchronous work, and the background job

The fix is structural: split the handler in two. The synchronous part does the minimum needed to accept the request safely — validate, authorize, and record *that the work needs to happen* — then returns immediately, typically with a 202 Accepted or a 201 with a resource representing the pending job, not a 200 that implies "done." The asynchronous part is a **background job**: a unit of work described by data (not a live function call) that gets picked up and executed later, by a different process, at that process's choosing.

The process that executes background jobs is a **worker**. Architecturally it's just a loop — fetch a job, run it, mark it done or handle the failure, repeat — but being a *separate process* from your web tier is the entire point. Workers scale independently (ten workers to burn down a backlog of video encodes without touching your web fleet), can run on different hardware (a GPU box for encoding), and can crash or restart without taking your HTTP layer down. The user-facing latency of "click the button" is now decoupled from the actual duration of "the work" — the value proposition of this level in one sentence.

The connective tissue is the **task queue**: a durable place to put a description of work — "encode video 4471," "send welcome email to user 88" — that a worker can retrieve later, even if the enqueuing process (and the eventual dequeuing process) restart in between. That durability is what an in-process background thread or fire-and-forget async call does *not* give you: spawn a thread from your handler and the process dies a moment later, the thread and its work die with it, silently.

> **Common misconception:** "I'll just run it on a background thread" is not background-job infrastructure. A thread shares your process's fate — a crash, deploy, or OOM kill loses the work with no trace. A task queue exists precisely to survive the failures the thread cannot.

## Message brokers: the infrastructure that carries the queue

The task queue has to live somewhere, and that somewhere is a **message broker** — infrastructure whose job is to accept messages from producers and hold them durably until a consumer takes them. The common choices are not interchangeable:

- **Redis-backed queues** (via Sidekiq, Bull/BullMQ, RQ, or Celery with a Redis backend) are the pragmatic default for teams already running Redis for caching (L5). Simple to operate, fast, good enough for the common case — but Redis's durability is weaker than a purpose-built broker's unless you've deliberately configured persistence (AOF/RDB). A Redis instance that loses data on restart quietly turns "durable job queue" into "best-effort job queue."
- **RabbitMQ** is a dedicated broker built around AMQP, with queues, exchanges (routing logic deciding which queue a message lands in), acknowledgements, and dead-letter routing as native concepts. The classic choice for proper queue semantics — one job, one consumer, done once — with strong operational tooling.
- **Kafka** is architecturally different in a way you must actually understand: it's a distributed, append-only, partitioned commit log, not a queue that deletes messages once consumed. Multiple independent consumer groups each read the entire stream at their own pace, and messages are retained for a configured period regardless of consumption. Kafka fits when multiple independent downstream systems all need to see the same stream of facts (order placed, payment settled) — that's a pub/sub log, not a work queue.
- **Cloud-managed queues** like AWS SQS (or equivalents on other clouds) give you a managed, at-least-once, horizontally scalable queue with no broker to operate — a strong default when you're already in that cloud.

The point isn't a feature matrix — it's that a staff engineer picks based on the actual requirement: "each job done once by one worker" (a queue — RabbitMQ, SQS, Redis-backed) or "every one of several independent systems reacts to every fact" (a log — Kafka, or SQS/SNS fan-out). Picking the wrong shape produces designs that fight the tool, like bolting consumer-group semantics onto a queue or trying to make a log delete messages once "processed."

## Queue vs. pub/sub log — work-done-once vs. fact-broadcast-to-many

This is the conceptual fork in the road, and both ways of getting it backward are common. A **queue** models *work to be done*: a message is a task, and the correct outcome is that exactly one consumer performs it and it disappears. Three workers pulling from a "send welcome email" queue should produce one email per signup, not three. A **pub/sub log** models *a fact that happened*: "OrderPlaced" isn't a task assigned to one handler, it's an announcement several independent systems care about — inventory decrements stock, analytics records a data point, notifications sends a confirmation — and none of them should "steal" the event from the others. Every subscriber gets its own full copy of the stream.

```mermaid
flowchart TD
    A[Message to deliver] --> B{Is it correct for two<br/>different systems to<br/>both process it?}
    B -- "No — that's a bug<br/>(task: send email, charge card)" --> Q[Queue<br/>RabbitMQ / SQS / Redis-backed<br/>one consumer, then gone]
    B -- "Yes — each reacts<br/>independently<br/>(fact: OrderPlaced)" --> P[Pub/sub log<br/>Kafka / SNS fan-out<br/>every subscriber gets a copy]
```

**If two systems both processing the message is correct behavior, it's a fact for a pub/sub log; if it's a bug, it's a task for a queue.**

This distinction is why Kafka has **consumer groups**: within one group, partitions are divided so each message is handled by one member (queue-like behavior for scaling a single logical consumer); across groups, every group sees every message (pub/sub behavior). That's Kafka's trick — both shapes from one log, depending on how you organize consumer groups — and also why people reach for it when they only need one shape and end up carrying operational complexity they don't need.

## Producers, consumers, and delivery semantics — the load-bearing idea of this level

A **producer** puts messages onto the broker; a **consumer** (your worker) takes them off and processes them. The part that actually matters — the part every other concept in this level exists to manage — is: how many times does a consumer see a given message?

Three theoretical options; only two exist in practice.

**At-most-once** means zero or one deliveries — never duplicated, but possibly lost. This sounds safer than it is; it's actually the *riskier* default, because "the job silently vanished" is usually worse than "the job ran twice." Acceptable only for genuinely disposable work — a metrics ping, a best-effort cache warm.

**At-least-once** means one or more deliveries — never silently lost, but you will, with certainty, sometimes see the same message twice. This is the practical default for essentially every real broker (SQS, RabbitMQ with manual acks, Kafka with committed offsets), because the mechanism that guarantees "never lost" — redeliver when unsure — is exactly the mechanism that occasionally causes "handled twice." A network blip between the worker finishing the work and telling the broker "done" triggers a redelivery of an already-processed message.

**Exactly-once** delivery, as a transport-level guarantee, does not exist in the general case — treat any vendor claiming it with skepticism about the attached asterisks. What you *can* build is at-least-once delivery plus an idempotent consumer, which achieves "exactly-once **effect**" even though the message may arrive more than once. That's not a workaround or a lesser substitute; it *is* the solution — and understanding that is the single most important mental shift in this level.

> **Common misconception:** "We'll use a broker with exactly-once delivery so we don't need idempotency." No transport can distinguish "consumer crashed before working" from "consumer finished, then crashed before acking" — so duplicates are structural, not a quality-of-implementation issue. Systems marketed as exactly-once (e.g., Kafka transactions) work within narrow boundaries and still require idempotent handling at the edges.

## Idempotent consumers — not optional, foundational

Given that at-least-once is the default and duplicates *will* happen (under enough volume and time, "eventually" arrives), the consumer must be **idempotent**: processing the same message twice has no additional effect beyond processing it once. This extends the idempotency keys from L3 (safe API retries) and is the load-bearing assumption under every retry, redelivery, and at-least-once guarantee you rely on.

Concrete techniques — reach for whichever fits the operation's shape:

- **Natural idempotency.** Some operations are idempotent by construction: `SET status = 'shipped'` produces the same end state no matter how many times it runs. Prefer this whenever the domain allows.
- **Dedup keys / idempotency tokens.** Attach a unique id to each *logical* unit of work (not each delivery attempt) and record processed ids in a table with a uniqueness constraint before doing the effectful part. The duplicate's insert fails or the lookup finds the id, and you skip the work — the L3 idempotency-key pattern applied to a queue.
- **Conditional writes.** "Insert this row only if one with this order_id doesn't exist," enforced by a unique constraint (L4) rather than an application-level check-then-act — which itself races if two duplicate deliveries are processed concurrently by two workers.

The trap: doing the idempotency check and the effectful work as two separate, non-atomic steps — check the dedup table, then later charge the card. A crash between those steps reintroduces the exact bug you were preventing. Make the check and the effect part of the same transaction or the same conditional write.

Concretely: a "send confirmation email" job that just calls the provider's send API on every delivery is *not* idempotent — a redelivery double-sends. A version that atomically checks (unique constraint on `(user_id, email_type)` in an `emails_sent` table, in the same transaction as recording the send) and only calls the provider if unsent, is. That's the shape of the Handle exercise for this level.

## Acknowledgement and visibility timeouts — how the broker knows a message is "done"

The broker needs a signal that a message was handled so it can stop delivering it: the **acknowledgement (ack)**. Typical flow: the consumer pulls a message, the message becomes invisible to other consumers for a **visibility timeout** window (SQS's term; RabbitMQ's unacked state is the equivalent), the consumer processes it, then explicitly acks, which deletes it permanently. If the consumer crashes, hangs, or is killed before acking, the timeout expires and the broker makes the message visible again for another consumer.

```mermaid
sequenceDiagram
    participant B as Broker
    participant W1 as Worker A
    participant W2 as Worker B
    B->>W1: deliver message (now invisible to others)
    W1->>W1: process job... ✔ done
    W1--xB: ack lost (crash / network blip)
    Note over B: visibility timeout expires —<br/>broker can't tell "never worked"<br/>from "worked, ack lost"
    B->>W2: redeliver same message
    W2->>W2: process again → duplicate unless idempotent
    W2->>B: ack → message deleted
```

**At-least-once isn't magic — it's "no ack in time, try again," and the broker structurally cannot tell a pre-work crash from a post-work ack loss, which is why duplicates are unavoidable and idempotency is mandatory.**

Get the visibility timeout wrong in either direction and you create a real bug. Too short relative to actual job duration, and the broker redelivers to a *second* consumer while the *first* is still legitimately working — two workers processing the same job *simultaneously*, a nastier version of the duplicate problem than sequential redelivery. Too long, and a message whose consumer genuinely crashed sits invisible and unprocessed far longer than necessary. For jobs of unpredictable duration, have the worker periodically extend ("heartbeat") the visibility timeout while actively working, rather than picking one static value and hoping.

## Retries with exponential backoff, and dead-letter queues

Not every failure should be retried the same way, and none should be retried forever. A **transient failure** — a downstream 503, a connection blip, a timeout — often succeeds on the next attempt, so retry it. But immediate, repeated retries are their own hazard: if the dependency is struggling because it's overloaded, a wave of instant retries from every failed job can turn a hiccup into a sustained outage (this connects directly to L9's reliability patterns — retries and circuit breakers are the same family of idea). The fix is **exponential backoff**: wait before the first retry, wait longer before the next, growing the delay each time, so a struggling dependency gets breathing room. Add **jitter** — small random variation in the delay — so jobs that all failed at the same moment don't retry in a synchronized wave and hit the dependency again simultaneously.

But backoff without a limit just delays the inevitable: some jobs will never succeed because the failure isn't transient — malformed payload, deleted record, closed third-party account. Retrying those forever wastes worker capacity and can block the queue behind a poison message. The answer is a **dead-letter queue (DLQ)**: after a configured number of failed attempts, the message is routed to a separate queue instead of retried again. That both unclogs the main queue and *preserves* the message so an engineer can inspect it and, if fixable, replay it. An empty DLQ is a healthy sign; a DLQ nobody looks at is a silent-failure machine — alert on DLQ depth as standard practice, not an afterthought.

```mermaid
stateDiagram-v2
    [*] --> Enqueued
    Enqueued --> Processing: worker pulls (invisible)
    Processing --> Done: success → ack
    Processing --> Enqueued: transient failure →<br/>retry after backoff + jitter
    Processing --> DeadLetter: attempts exhausted
    DeadLetter --> Enqueued: engineer fixes cause,<br/>replays manually
    Done --> [*]
```

**A message's life: retried with growing delays while failure looks transient, dead-lettered — preserved, not dropped — once retries are exhausted.**

## Ordering, partitioning, and consumer groups

A plain queue makes no strong ordering promise across its whole message set once you have more than one consumer — two workers pulling concurrently can finish in either order, and even a single consumer can process an older message after a newer one if the older one was retried. If your business logic genuinely needs "process these in the order they happened" (a sequence of updates to the same account balance), an arbitrary pool of workers on a shared unordered queue cannot give you that.

This is where **partitioning** earns its keep (Kafka's term; SQS FIFO queues with message groups are the analogous concept). Assign each message a partition key — typically the id of the entity whose order matters — and the broker guarantees ordering *within* a partition while allowing full parallelism *across* partitions. All updates for account 42 land in one partition and are processed in order by one consumer; account 43's updates proceed independently and concurrently. **Consumer groups** are the unit of parallel consumption: each partition is owned by exactly one member of a group at a time, so scaling out means adding consumers up to the number of partitions — beyond that, extra consumers sit idle, a very common Kafka sizing mistake. The rule of thumb: don't ask for global ordering you don't need (it caps parallelism); identify the actual unit that needs ordering — usually "per entity," not "globally" — and partition on that key.

## The dual-write problem and the transactional outbox

This is the subtlest trap in the level, precisely because the naive code looks completely reasonable. Your handler needs to save a record *and* publish a message announcing it — "save the order, then publish OrderPlaced." The obvious code does two separate operations: write to Postgres, then call the broker's publish API. But those are two independent systems with no shared transaction, so there is a window where one succeeds and the other fails. The commit succeeds, then the process crashes before publishing: an order exists that no downstream system ever hears about — no confirmation, no inventory decrement, no fulfillment. Or the reverse order: you publish first, the database write rolls back, and you've announced an order that doesn't exist. This is the **dual-write problem**. It's a correctness bug, not an edge case — it happens at a rate proportional to traffic and infrastructure flakiness, and it doesn't announce itself with an error; it just quietly produces missing events.

> **Common misconception:** "The publish call is right after the commit — the window is a few milliseconds, it'll basically never happen." Multiply that window by millions of requests and routine deploy restarts and it happens on schedule. Dual-write bugs are invisible until someone asks why an order has no confirmation email.

The fix is the **transactional outbox pattern**, and the trick is worth sitting with because it's an elegant reuse of a tool you already have: instead of writing to the database *and* separately publishing, you write the order *and* a row representing the outgoing message into an "outbox" table, inside the *same* database transaction. By L4's atomicity, both rows commit or neither does — no window where the order exists without its outbox row. A separate **relay** process (a simple poller, or change-data-capture reading the write-ahead log) reads new outbox rows, publishes them to the broker, and marks them published. If the relay crashes first, the row just sits there waiting for the relay to come back — nothing lost.

```mermaid
sequenceDiagram
    participant H as Handler
    participant DB as Database
    participant R as Relay
    participant MB as Broker
    H->>DB: BEGIN
    H->>DB: INSERT order
    H->>DB: INSERT outbox row (OrderPlaced)
    H->>DB: COMMIT (atomic: both or neither)
    R->>DB: poll outbox for unpublished rows
    R->>MB: publish OrderPlaced
    R->>DB: mark row published
    Note over R,MB: relay crash before publish?<br/>row still there — retried later.<br/>Duplicates handled by idempotent consumers.
```

**The outbox routes "two systems must agree" back through the one system that already gives you atomicity, leaving only an at-least-once publishing problem you already know how to solve with idempotent consumers.**

## Scheduled and cron jobs

Not all background work is triggered by a user action — some happens on a schedule regardless: nightly report generation, hourly reconciliation against a third-party ledger, daily cleanup of expired sessions. These **scheduled (cron) jobs** are structurally just background jobs whose trigger is a clock instead of an API call — a scheduler enqueues (or invokes) the job at the configured time, and the same worker infrastructure, idempotency, and retry discipline apply. The cron-specific pitfall: run more than one scheduler instance (which you will, for redundancy) and the same job can fire N times at the same moment, once per instance. The standard solutions are a distributed lock or designating one instance as the active scheduler (a leader) rather than letting all fire independently.

## Backpressure and fan-out

**Backpressure** protects the queue itself — and everything behind it — from being overwhelmed. If producers enqueue faster than consumers process indefinitely, the queue grows without bound: either the broker's storage exhausts, or — more insidiously — the delay between "enqueued" and "run" grows until the async work arrives too late to be useful (a report nobody's checking for anymore, a confirmation email hours after the action). Backpressure pushes back deliberately: bound queue depth and reject or throttle new work past it, monitor depth as a scale-up signal for workers, or rate-limit producers so a burst doesn't outrun downstream capacity. "Just let the queue absorb it" is only true up to a point — past that point the queue isn't absorbing the spike, it's *hiding* it, which is worse, because you find out only when users ask why their background work never finishes.

**Fan-out** is one incoming trigger producing multiple downstream tasks — classically, a notification event becoming an email, a push notification, and an SMS, each independently retriable and independently able to fail without blocking the others. Implement it either by publishing once to a pub/sub topic that multiple independent consumers subscribe to, or by having one consumer explicitly enqueue several downstream jobs. The right choice tracks the queue-vs-pub/sub distinction: genuinely independent systems that should evolve independently → pub/sub; one workflow with three steps and one owner → explicit enqueueing, simpler and easier to trace.

## Where the deep dive lives elsewhere, and what doesn't change here

Broker internals — Kafka's log-segment storage, partition replication and leader election, RabbitMQ's exchange types and binding rules, SQS's exact API semantics — belong to specialist material, not this ladder. The working command you need is choosing the right shape (queue vs. log), reasoning correctly about delivery semantics, and building idempotent, retry-safe consumers regardless of the broker underneath. Likewise, the distributed-systems theory of why consensus and exactly-once are hard goes deeper than this level needs — carry forward the practical resolution (at-least-once plus idempotency) and the instinct to be suspicious of anyone claiming to have sidestepped it.

What doesn't change, whichever broker you pick: the request path stays fast because slow or risky work moved off it; the consumer is idempotent because at-least-once delivery guarantees duplicates; failures are retried with backoff and eventually dead-lettered, not retried forever or dropped; and a write that must be atomic with a published event goes through an outbox, not two independent calls hoping for the best. Those four commitments are what the Handle below asks you to build and prove, not just describe.

## Prove it

Add asynchronous processing to the service you've been building across this ladder: move one genuinely slow operation — sending a confirmation email or generating a report is the reference case — off the request path and into a worker via a real queue (Redis-backed, RabbitMQ, or a cloud queue; the broker matters less than the semantics). Make the consumer idempotent, and don't just claim it — deliberately deliver the same message twice (simulate the duplicate a redelivery would produce) and show no double effect: one email sent, one report generated, not two. Configure retries with exponential backoff for transient failures and a dead-letter destination for messages that exhaust their retries, and show a message actually landing in the DLQ after repeated failure. Finally, write up, concretely and against your own flow, where the dual-write problem could occur — the exact place you'd otherwise write to your database and publish a message as two separate, non-atomic steps — and explain how an outbox table in the same transaction closes that gap.

Completing this demonstrates that you can take work out of the request/response cycle without quietly trading correctness for latency: you understand delivery semantics precisely enough to design for duplicates rather than assume them away, your retry and dead-letter machinery actually protects the queue from a poison message, and you can spot the dual-write problem before it ships rather than after it's produced an order with no confirmation email and a support ticket you can't explain.

## Check yourself

1. Why can't any broker offer true exactly-once *delivery*, and what is the practical construction that achieves exactly-once *effect*?
2. A worker finishes processing a message but crashes before acking. Walk through what the broker does next and why this is indistinguishable, from the broker's side, from a worker that crashed before doing any work.
3. You need "OrderPlaced" to trigger inventory, analytics, and notifications independently. Queue or pub/sub log — and what's the one-sentence gut-check that decides it?
4. Your handler writes an order to Postgres, then publishes OrderPlaced to RabbitMQ. Name the bug, describe both failure orderings, and sketch the outbox fix.
5. A visibility timeout is set to 30s but some jobs take 2 minutes. What goes wrong, and what are the two fixes?

<details><summary>Answers</summary>

1. The redelivery mechanism that prevents loss ("no ack in time → try again") cannot distinguish "never processed" from "processed, ack lost," so any transport that never loses messages must sometimes duplicate them. The practical construction: at-least-once delivery + an idempotent consumer = exactly-once effect. That's the solution, not a stopgap.
2. The message's visibility timeout expires with no ack recorded, so the broker makes it visible again and another consumer processes it — a duplicate. From the broker's perspective both cases are just "delivered, no ack" — it has no visibility into whether the work happened, which is why idempotency is mandatory.
3. Pub/sub log — each system should get its own full copy of the event and none should "steal" it from the others. Gut-check: if two systems both processing the message is *correct*, pub/sub; if it's a bug, queue.
4. The dual-write problem: (a) DB commit succeeds, process crashes before publish → order exists, no event, downstream systems never react; (b) publish succeeds, DB write rolls back → event announces an order that doesn't exist. Fix: write the order and an outbox row in one transaction (atomic by ACID), then a relay publishes outbox rows to the broker at-least-once, with idempotent consumers absorbing relay duplicates.
5. The broker redelivers the message while the first worker is still legitimately working — two workers process the same job *simultaneously*, worse than sequential duplication. Fixes: set the timeout comfortably above real job duration, or (for unpredictable jobs) have the worker heartbeat-extend the timeout while actively working.

</details>

## TL;DR

- Move work off the request path when it's **slow, bursty, or must survive a crash** — otherwise keep it synchronous; queues aren't free.
- Handler accepts fast (validate, authorize, record the job, return 202); a **worker** — a separate, independently scalable process — does the work later via a durable **task queue**. A background thread is not a queue: it dies with the process.
- **Queue** = task done by exactly one consumer (RabbitMQ, SQS, Redis-backed). **Pub/sub log** = fact every subscriber sees (Kafka, SNS fan-out). If double-processing by two systems is correct, it's pub/sub; if it's a bug, it's a queue.
- **At-least-once is the real-world default**; exactly-once delivery doesn't exist as a transport guarantee. Exactly-once *effect* = at-least-once + **idempotent consumer** (natural idempotency, dedup keys, conditional writes — check and effect in one atomic step).
- Duplicates come from the ack mechanism itself: no ack before the **visibility timeout** → redelivery, and the broker can't tell "never worked" from "worked, ack lost." Heartbeat-extend timeouts for long jobs.
- Retry transient failures with **exponential backoff + jitter**; after N attempts, route to a **dead-letter queue** and alert on its depth — a DLQ nobody watches is a silent-failure machine.
- Need ordering? Partition by the entity whose order matters (per-account, per-order); never demand global ordering you don't need — it caps parallelism.
- DB write + broker publish as two calls = **dual-write bug** (missing or phantom events). Fix: **transactional outbox** — message row committed atomically with the data, relayed to the broker afterward.
- Cron jobs are clock-triggered background jobs; with redundant schedulers, use a lock or leader so jobs don't fire N times.
- **Backpressure**: bound queue depth, monitor it, throttle producers — an unbounded queue doesn't absorb a spike, it hides one.
