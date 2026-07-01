# Background Jobs & Idempotency — Work That Survives Being Retried — Dictionary

Every term used across the ten lessons of this guide, defined in plain English in roughly alphabetical order.

---

- **Acknowledgement (ack)** — the signal a worker sends to the queue after it has finished processing a job, telling the queue it is safe to delete that job. The gap between completing the work and the ack actually landing is the window in which a crash forces re-delivery, which is the root cause of at-least-once behavior.

- **Asynchronous** — a pattern where the caller is told "accepted, I'll handle it later" and immediately walks away with a ticket or job ID, rather than waiting for the finished result. The work happens out-of-band, decoupled from the original request.

- **At-least-once** — a delivery guarantee that ensures a job is never silently dropped but may be executed more than once. This is the default for almost every production queue because it requires the ack to arrive before deletion, meaning any crash before the ack forces re-delivery.

- **At-most-once** — a delivery guarantee that acknowledges the job before doing the work, so a crash drops the job permanently but never causes a duplicate run. Appropriate for truly disposable work where skipping is safer than repeating.

- **Backfill** — running a scheduled job once for each interval that was missed while the scheduler was down, rather than skipping all missed ticks or collapsing them into a single run. Requires an explicit missed-tick policy and idempotent jobs to be safe.

- **Backpressure** — the practice of bounding concurrency and queue size so a traffic spike or slow downstream dependency degrades gracefully rather than growing memory and in-flight jobs without limit until the system collapses.

- **Blast radius** — how much damage a wrong outcome — here, a duplicate run or an unhandled failure — causes in practice. A higher blast radius (e.g., double-charging a card) means the job needs stronger idempotency and retry controls than a low-blast-radius job (e.g., re-sending a welcome email).

- **Checkpoint** — a recorded marker of progress within a multi-step job, written durably after each step completes, so that a re-run after a crash can resume from the last completed step instead of restarting from the beginning.

- **Clock drift** — the gradual divergence of machine clocks across multiple hosts over time, a hazard for time-based scheduling because two nodes may disagree on whether a scheduled window has opened yet.

- **Concurrency limit** — a configured cap on how many jobs, or how many jobs of a particular type, may run simultaneously. This is one of the primary backpressure controls available to a queue operator.

- **Cron** — a time-based scheduler that fires jobs at fixed intervals or times, specified by a cron expression. Cron semantics say "fire at this time," not "fire once per interval if you missed one," so missed-tick policy must be handled explicitly.

- **Daylight saving (DST) hazard** — a clock transition that skips or repeats an hour, causing a job scheduled at an affected local time to fire zero times or twice on the affected night. The safe remedy is scheduling against UTC rather than a local timezone.

- **Dead-letter queue (DLQ)** — a separate, monitored holding area where a job lands after exhausting its retry budget, removing it from the hot queue path so it cannot block other work. Jobs in the DLQ must be inspectable, replayable after a fix, and alertable.

- **Deduplication (dedup)** — the act of recognizing that a unit of work has already been submitted or completed and dropping the repeat so its effect lands only once. Dedup is the mechanism; idempotency is the property it enforces.

- **Dedup store** — the durable storage layer — a unique index, a Redis SETNX, or a dedicated table — that records seen idempotency keys and rejects or no-ops on duplicates. Must survive restarts and must be written atomically with the work it guards.

- **Delivery semantics** — the formal guarantee a queue gives about how many times a consumer will see each message: at-most-once, at-least-once, or the mythical exactly-once delivery. Understanding which semantic your substrate provides is the first thing to nail down.

- **Distributed lock** — a lock held across processes or machines, used to ensure only one worker instance runs a given job at a time. It must carry an expiry time so a crashed lock-holder does not block the job forever.

- **Dual-write problem** — the hazard of writing to a database and then publishing a message or calling an external API as two separate, non-atomic operations. A crash between the two leaves them inconsistent; the transactional outbox pattern solves this.

- **Durability** — the property that enqueued work survives crashes and restarts because it is written to persistent storage, not held only in process memory. A queue without durability is not a queue — it is fire-and-forget.

- **Effectively-once** — the practical substitute for the impossible exactly-once delivery: achieve exactly-once *effect* by combining at-least-once delivery with idempotent processing and deduplication. The message may arrive more than once; the visible outcome does not repeat.

- **Enqueue** — the act of serializing a job and placing it onto the queue, performed by the producer. A durable enqueue means the job is persisted before the producer returns control to the caller.

- **Exactly-once delivery** — the theoretically appealing but practically impossible guarantee that a message is delivered to a consumer precisely once over an unreliable network, per the Two Generals problem. Production systems pursue effectively-once instead.

- **Exponential backoff** — a retry strategy that multiplies the wait between successive attempts by a fixed factor (e.g., 1 s, 2 s, 4 s, 8 s) to give a struggling dependency room to recover between attempts rather than hammering it at full rate.

- **Fail-fast** — the discipline of abandoning a job immediately on a permanent error — one that retrying will never fix — instead of wasting the entire retry budget on attempts that cannot possibly succeed. Requires classifying error types before retrying.

- **Fire-and-forget** — launching work with no durability guarantee, no tracking, and no retry; the work is lost if the process crashes. Not a real queue and not acceptable for work that must complete.

- **Head-of-line blocking** — the situation where a single failing job at the front of a strictly-ordered queue stalls every job behind it. Poison pills cause head-of-line blocking; bounded retries and dead-lettering exist to break it.

- **Idempotency** — the property of an operation where running it more than once has exactly the same effect as running it once. An idempotent job can be retried freely without fear of double effects, which is what makes at-least-once delivery safe.

- **Idempotency key** — a stable, unique identifier — an order ID, a request_id, a hash of the inputs — that names one unit of work so that repeated submissions of the same key can be recognized as duplicates and turned into no-ops.

- **Jitter** — randomized variation added to retry delays so that many simultaneously-failed jobs do not retry in lockstep, which would stampede a dependency that just recovered. Jitter spreads load over time and prevents thundering herds.

- **Job** — a serialized description of work: a name identifying what to do plus the arguments needed to do it. A job is not a live object; it is a durable record the worker can execute from cold storage.

- **Job lifecycle** — the sequence of states a job moves through: enqueued (waiting in the queue), running (claimed by a worker), then either completed and acknowledged (removed) or failed (retried, dead-lettered, or dropped).

- **Job timeout** — the maximum wall-clock time a single job run is allowed before the queue presumes the worker has died or hung and re-delivers the job to another worker. Setting this shorter than the visibility timeout prevents silent duplicates.

- **Latency** — the delay a user experiences waiting for a response. Doing slow or unreliable work inline inflates latency directly, which is the primary user-facing reason to move that work to a background job.

- **Log-based queue** — a queue substrate that stores work as an append-only, ordered, replayable log, allowing consumers to replay from any offset. The log is not deleted on ack; consumer position is tracked separately.

- **Managed broker** — a hosted message-queue service used as the queue substrate, trading self-hosted operational burden for cost, vendor constraints, and provider-managed durability and scaling.

- **Missed tick** — a scheduled fire that did not happen because the scheduler was down during that interval. The three common policies for handling a missed tick are: skip it, run it once, or backfill one run per missed interval.

- **Naturally idempotent** — describes an operation — such as setting a field to a fixed value, upserting by ID, or deleting by ID — that is safe to repeat without any extra dedup machinery because the second execution produces the same state as the first.

- **No-op** — a second attempt that detects via the idempotency key that the work was already done and returns the prior result without re-applying the side effect. The correct behavior for a duplicate job in a well-designed system.

- **Oldest-job age** — an observability metric tracking how long the longest-waiting job has sat in the queue. A rising oldest-job age is a leading indicator of a growing backlog before queue depth itself becomes alarming.

- **Outbox (transactional outbox)** — a database table written in the same transaction as a business state change to record the intent to emit a side-effect (a message, an event). A separate relay process later reads the outbox and publishes at-least-once, solving the dual-write problem.

- **Partial failure** — the normal condition of a multi-step job that crashes partway through, leaving some steps complete and others not. Robust job design treats partial failure as the expected case and uses checkpoints or idempotent steps to handle it safely.

- **Payload** — the serialized arguments a job carries. Payloads should be small and carry stable identifiers rather than loaded objects, so the worker fetches fresh data and stale snapshots do not cause silent bugs.

- **Permanent failure** — an error that retrying cannot fix: a validation error, a 400-class response, a missing record, or a logic bug. Permanent failures should be failed fast and dead-lettered rather than consumed by retry attempts.

- **Poison pill** — a job that can never succeed regardless of how many times it is retried, due to bad payload, a deleted dependency, a code bug, or a permanently-failing downstream. Must be bounded by a retry budget and quarantined in the DLQ.

- **Producer** — the code — typically a web request handler — that enqueues a job. The producer's job ends at enqueue; it does not do the work itself.

- **Queue** — durable storage holding pending jobs, indexed by arrival order or priority, commonly backed by Redis, a database table, or a managed broker. Jobs wait here until a worker claims them.

- **Queue depth** — the count of jobs currently waiting in the queue. A rising queue depth is the first-order signal of a developing backlog and should trigger alerts before it grows unmanageable.

- **Re-delivery** — the queue handing the same job to a worker again because it did not receive a timely ack. Re-delivery is the mechanism that makes at-least-once delivery possible and the reason all jobs must be idempotent.

- **Re-entrant** — describes a job designed so that restarting it from the beginning at any point is safe, because each step is idempotent or protected by a checkpoint. Re-entrancy is the enabling property for safe retries of multi-step jobs.

- **Redis-backed queue** — a queue substrate using Redis for fast, low-latency at-least-once delivery with modest durability guarantees; the common substrate behind libraries like BullMQ and Sidekiq. Suitable for most workloads that can tolerate rare message loss on hard crashes.

- **Relay (dispatcher)** — the separate background process that reads rows from the transactional outbox and publishes their events at-least-once to the queue or broker, marking each row sent idempotently so it is not re-published on the next poll.

- **Replay** — re-enqueuing dead-lettered jobs after the underlying bug or outage that caused them to fail has been resolved. Safe to do only when the jobs are idempotent, because they may have partially executed before they died.

- **Request/response cycle** — the synchronous handling of a web request, which should return quickly. Slow, unreliable, or non-critical work should be moved out of this cycle and deferred to a background job to protect response latency.

- **Retention window** — how long the dedup store remembers a seen idempotency key. A longer window costs more storage but provides protection against late-arriving duplicates; a shorter window risks letting a duplicate slip through after expiry.

- **Retry budget** — a hard ceiling, expressed as a maximum attempt count or maximum elapsed time, on how many times a job will be retried before it is declared permanently failed and sent to the DLQ. Prevents a bad job from retrying indefinitely.

- **Serialization** — converting a job's name and arguments into a storable and transmittable form (JSON, MessagePack, etc.) so the worker can reconstruct and execute it without sharing the producer's in-process memory.

- **SLO (service-level objective) for "eventually"** — a stated, measurable bound on how long a job may sit in the queue before it is treated as a problem, backed by an alert. Converts the vague promise of "eventually" into an observable commitment.

- **Substrate** — the underlying technology that backs the queue: Redis, a relational database table, a managed broker, or a log-based system. The choice of substrate determines durability, ordering, throughput, and operational burden.

- **Synchronous** — the caller waits for the real, finished result before proceeding, like standing at a counter until an order is complete. Appropriate for fast, reliable work; not appropriate for slow or failure-prone operations.

- **Thundering herd** — the pattern where many workers or clients retry simultaneously at the same instant and collectively re-overwhelm a dependency that just recovered, preventing it from stabilizing. Jitter is the standard countermeasure.

- **Transient failure** — a temporary error — a network timeout, a 503, a database deadlock, a rate-limit response — that a later retry attempt may succeed past once the transient condition resolves.

- **Triage** — the operational loop of reading a failed or dead-lettered job, classifying the failure as bad data, a code bug, or an infrastructure outage, and then deciding whether to drop it, fix the code and replay, or repair the data and replay.

- **Two Generals problem** — the classic distributed-systems result showing that two parties cannot achieve guaranteed consensus over an unreliable channel, which is why exactly-once delivery is provably impossible without additional constraints.

- **Uniqueness constraint** — a database-level constraint that causes a second insert of the same idempotency key to fail with an error, enabling concurrent duplicate job runs to resolve atomically to a single winner without application-level locking.

- **Upsert** — an insert-or-update operation keyed by a unique identifier that produces the same final state regardless of how many times it is executed. The canonical example of a naturally idempotent write.

- **Visibility timeout** — the interval during which a claimed job is hidden from all other workers so they do not also pick it up. If the worker does not ack within this window, the job becomes visible again and is re-delivered — a common source of silent duplicates when jobs run close to or over the timeout.

- **Web worker** — a process whose primary purpose is serving HTTP requests. Tying it up with slow inline work reduces how many concurrent requests it can handle and inflates latency for all other callers.

- **Window-idempotency** — a technique for scheduled jobs where the idempotency key is the job's time window (e.g., the UTC date) rather than a single request ID, ensuring that a double-fire for the same scheduled window produces only one outcome.

- **Worker** — a long-running process whose job is to pull pending work off the queue and execute it. Workers are separate from producers and typically run in a process pool sized to match throughput and resource constraints.
