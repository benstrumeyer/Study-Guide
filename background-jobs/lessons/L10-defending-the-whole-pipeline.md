# Rung 10 — Designing and Defending the Whole Pipeline

> **The capstone**: Every mechanism you learned across nine rungs only earns its keep when it fits into a coherent system whose failure modes are all accounted for and whose gaps are consciously accepted.

**Tier:** Master  ·  **Lesson handle:** An end-to-end design dossier for one non-trivial pipeline: substrate choice + justification, per-job retry/idempotency/DLQ specs, scheduling design, outbox for emit steps, dedup/effectively-once design, an observability section (signals + SLO + alerts), a failure-mode → mechanism table, and a written defense of accepted residual risks with revisit triggers.

---

## Intuition

Picture a conductor standing in front of a full orchestra. The conductor has not invented any of the instruments. Every section — strings, brass, percussion, woodwinds — was built by craftspeople long before this performance. The conductor's job is not to play a new instrument. It is to make every section enter at the right moment, at the right volume, without one section drowning another, and to have a clear, rehearsed answer for what happens if the first violin drops her bow mid-movement.

That is exactly what a senior engineer does when designing a background-job pipeline from scratch. You are not inventing queues, or retry logic, or idempotency keys, or the dead-letter queue. Every one of those instruments was covered in rungs one through nine. What you are doing now is conducting. You are making the substrate choice that matches the durability the team can operate. You are specifying retry budgets that exhaust at a rate the DLQ can absorb without burying the on-call. You are writing idempotency guarantees that hold up when two workers race on the same job. You are defining an SLO so that "eventually" is not a euphemism for "we will never be held accountable for this."

And critically: you are pointing, section by section, to who covers each moment. When the database crashes mid-job, who handles it? (Rung 3 and 5: re-delivery plus backoff.) When a job's payload references a deleted record, who handles it? (Rung 6: fail-fast into DLQ.) When the email-send step succeeds but the database-commit fails, who handles it? (Rung 7: transactional outbox.) When the scheduler fires twice in the same window after a DST transition, who handles it? (Rung 8: window-idempotency.) When a message arrives fifteen minutes late with the same idempotency key? (Rung 9: dedup retention window.)

A conductor who can answer every one of those questions at the whiteboard, in plain English, without bluffing, has mastered this subject. A conductor who also knows which risks they chose *not* to defend — and can say out loud what the trigger is to revisit that choice — is ready to staff an incident, run a design review, or write the architecture decision record.

That is this rung. Let's build the whole thing.

---

## What's actually happening

### Substrate on the merits

The first decision in any pipeline design is choosing what the queue is actually built on. This is not a preference question. It is a question about the guarantees your system needs and the operational surface the team can carry.

**Redis-backed queues** (the pattern used by libraries like BullMQ or Sidekiq) give you fast enqueue and dequeue, low latency, and a simple mental model. The durability tradeoff is real: Redis persistence is append-only-file or snapshot-based, and a hard crash between a write and the next fsync can lose recent jobs unless you run Redis with synchronous persistence or replication. Redis-backed queues are a strong choice when throughput is high, jobs are short-lived, and the application can tolerate very rare job loss in exchange for low-latency processing. They are a poor choice when jobs represent financial transactions, regulatory events, or any outcome that must be reconcilable to a database audit trail.

**Database-backed queues** (a jobs or queue table in your relational database, polled by workers) give you something different: transactional membership. Because the job row lives in the same database as your application state, you can enqueue a job inside the same transaction that commits the state change triggering it. That is the natural home for the transactional outbox pattern from rung 7. The tradeoffs are real in the other direction: polling intervals introduce latency, and at high throughput a jobs table becomes a hot spot that can degrade the rest of your database. Database-backed queues are a strong choice when job volume is modest, transactional consistency with application state matters, and the team already operates the database well. They are a poor choice when you need to process tens of thousands of jobs per second, or when polling latency is unacceptable.

**Managed brokers** (hosted services that provide queue or pub/sub semantics) let you offload the operational burden of running a durable queue substrate. The tradeoffs shift: you gain durability and availability guarantees backed by a provider's SLA, but you take on network latency to an external service, cost at scale, and a dependency on the provider's API and outage profile. They are a strong choice when the team lacks the experience or bandwidth to operate Redis or a job database at the required reliability, or when the system is already deeply integrated with a cloud ecosystem. They are a poor choice when strict latency requirements, data-residency rules, or cost at very high volume make the provider model untenable.

**Log-based queues** (systems built on an append-only, ordered, replayable log) change the fundamental consumer model: jobs are not deleted on ack, they are read by consumers that track their own position. This enables replay and fan-out that delete-on-ack queues cannot offer. The tradeoff is higher operational complexity, a different mental model for workers, and the need to manage consumer-group offsets, compaction, and retention. Log-based systems are a strong choice when multiple consumers need independent views of the same event stream, when replay is a first-class operational need, or when audit trails are mandatory. They are a poor choice when the team is not familiar with offset management, or when the job model is simply "do this once and forget it."

**The rule of thumb**: pick the substrate that matches the durability your jobs actually require, the throughput they actually generate, and the operational skills the team actually has — in that order. A team that reaches for a log-based system because it sounds impressive, but has no one who can explain compaction policy during an incident, has made a substrate choice that will hurt them at 2am.

### Observability: the backlog you cannot see

A queue with no instrumentation is a black box. Jobs pile up. Workers fall behind. The backlog grows. The user-visible symptom — emails not arriving, reports not generating, notifications not firing — appears hours after the root cause. By the time the on-call notices, the queue is tens of thousands of jobs deep and the DLQ is full.

The signals that prevent this are not complex, but they must be treated as first-class infrastructure metrics, not afterthoughts.

**Queue depth** is the count of pending jobs waiting to be processed. A queue depth that is stable or declining is healthy. A queue depth that grows monotonically means workers are not keeping up, which could mean the job volume increased, the jobs became slower, a dependency is responding slowly, or workers crashed and are not restarting. Queue depth alone does not tell you which — but it tells you something is wrong before the users do.

**Oldest-job age** is the timestamp of the oldest job currently sitting unprocessed, expressed as a duration from now. This is often more actionable than depth. A queue could have ten thousand jobs but be processing them at a rate that will drain in thirty seconds. Or it could have one hundred jobs but the oldest has been sitting for forty minutes because a worker deadlocked on it. Oldest-job age surfaces that second scenario when depth does not.

**Processing latency** is the distribution of time from enqueue to completion for successfully processed jobs. Tracking the median and tail latencies (p95, p99) tells you whether the happy path is getting slower — a signal that often precedes worker exhaustion or substrate pressure.

**Retry rate** is the fraction of job executions that are retries rather than first attempts. A healthy system has a low, stable retry rate. A rising retry rate is an early warning that a dependency is struggling, that a code change introduced a new failure mode, or that a class of new jobs is hitting a permanent error that should be fail-fast but is being retried uselessly.

**DLQ growth** is the rate at which jobs arrive in the dead-letter queue. A DLQ that grows slowly is normal — some fraction of jobs will always be poison pills. A DLQ growing rapidly means either a widespread transient failure is exhausting retry budgets too aggressively, or a code deploy introduced a bug that breaks a whole class of jobs. Either way, it is a high-priority signal.

None of these signals is useful if it sits in a dashboard that nobody looks at. Each one should have a corresponding alert with a defined threshold and a clear owner.

### SLOs for "eventually"

One of the most common failures of background-job systems is that "eventually" is never defined. The job will be processed eventually. The email will be sent eventually. The report will be generated eventually. Without a stated bound, there is no contract, no alert threshold, and no way to know when "eventually" has become "never."

An SLO for eventually-processed work is a stated bound: "ninety-nine percent of jobs will be processed within five minutes of enqueue under normal operating conditions." That sentence has three load-bearing parts. The percentile (99%) acknowledges that outliers happen but sets a standard for the bulk. The time bound (five minutes) creates a concrete threshold to alert on. The operating condition qualifier ("normal") allows you to describe what happens under degraded conditions without claiming a guarantee you cannot keep.

Setting this SLO requires thinking through the business context of the job. A job that sends a password-reset email has a different SLO than a job that generates a monthly analytics report. The password-reset job should probably be measured in seconds; users click "forgot password" and expect an email in under a minute. The analytics report might reasonably take thirty minutes. If you treat them with the same SLO, one is overspecified and the other is dangerously underspecified.

The SLO is enforced by alerting on oldest-job age. If your SLO says ninety-nine percent of jobs complete within five minutes, you alert when the oldest-job age crosses four minutes — giving the on-call a minute to react before the SLO breach lands. The alert should fire in a way that gets looked at during business hours without waking someone up at 3am unless the breach is severe; tiered alerting (warning at four minutes, page at ten minutes) is common.

### Backpressure

A background-job system that can accept unbounded work but has finite processing capacity will eventually exhaust some resource. The job queue grows. Workers consume memory holding in-progress job state. A downstream dependency receives more requests per second than it can handle and starts returning errors, which causes retries, which adds more load, which makes the errors worse — a positive feedback loop that ends in a melted dependency or out-of-memory workers.

Backpressure is the set of controls that prevent unbounded growth. The most direct control is a **concurrency limit**: a hard ceiling on how many jobs execute simultaneously across all workers. If a slow downstream starts taking ten seconds per job instead of one second, a concurrency limit of twenty means you are making two jobs' worth of progress per second instead of twenty. Without a concurrency limit, workers spin up threads or coroutines without bound, each blocking on the slow downstream, each consuming memory, until the process crashes.

A second control is a **bounded queue**: capping the number of enqueued jobs the system will hold. When the queue is full, the producer must either wait, drop, or route to an overflow store. Bounded queues force backpressure upstream to the point of production, which is often the right behavior — better to slow down acceptance than to accept work the system cannot process in a reasonable time.

A third control is **per-job-type concurrency limits**, which let you isolate a slow job class so it cannot starve faster ones. If a class of jobs hits a rate-limited external API and must process slowly, capping that class at five concurrent runs means the other forty-five concurrency slots remain available for work that can proceed normally.

Backpressure design requires accepting that the answer to "what happens when we receive more work than we can process" is not "process it all quickly enough." The answer is "degrade gracefully in a way that is visible, controllable, and recoverable."

### The failure-mode catalogue mapped to mechanisms

A system is only as defensible as its explicit answers to the question: what happens when X goes wrong? The failure-mode table is the concrete record of that conversation. Each row names a failure mode, the mechanism that contains it, and the observable signal that tells you the mechanism fired.

The full catalogue of failure modes this system must address, drawn from rungs one through nine:

**Crash before ack.** A worker accepts a job and crashes before acknowledging completion. Mechanism: re-delivery via visibility timeout expiry. The queue re-delivers the job to another worker after the timeout elapses. Observable: retry rate rises; job completion latency rises for affected jobs.

**Duplicate delivery.** The queue delivers the same job twice, either from a crash-before-ack or from a visibility timeout that expired while the first worker was still running slowly. Mechanism: idempotency key checked on each run; second run detects prior completion and returns a no-op. Observable: idempotency hits logged; effect not applied twice.

**Transient failure.** The job's work fails due to a temporary condition — a downstream timeout, a 503, a transient database deadlock. Mechanism: exponential backoff with jitter up to the retry budget. The job is retried with increasing delay; jitter prevents thundering herd. Observable: retry rate rises temporarily; recovers when downstream recovers.

**Permanent failure.** The job fails due to a condition retrying cannot fix — a missing record, a validation error, a 400 from a downstream API, a code bug. Mechanism: fail-fast (often by inspecting the error type) and route to DLQ rather than consuming the retry budget on attempts that cannot succeed. Observable: DLQ growth; alert fires.

**Poison pill.** A job never succeeds regardless of retries — bad payload, deleted record, code bug, permanently broken downstream. Mechanism: bounded retry count (from retry budget) exhausts, job lands in DLQ, monitor alerts, on-call triages and either fixes-and-replays or drops. Observable: DLQ growth; DLQ age grows if not triaged.

**Multi-step partial completion.** A job completes steps one and two, then crashes. On re-delivery, it re-runs from the beginning. Mechanism: re-entrant job design with checkpoints; completed steps are either naturally idempotent or guarded by the same idempotency-key pattern. Observable: checkpoint state recorded in durable store; no double-effect on re-run.

**Dual-write inconsistency.** A job writes to the database and then tries to call an external API or publish an event. A crash between the two leaves them inconsistent — the database shows the change, the downstream never heard about it (or vice versa). Mechanism: transactional outbox — the intent to call the downstream is written to an outbox table in the same database transaction as the state change; a separate relay publishes it at-least-once. Observable: outbox relay lag; relay error rate.

**Scheduled job overlap.** A cron job is scheduled every five minutes but each run takes six minutes. Two runs execute simultaneously, processing the same data twice. Mechanism: expiring distributed lock acquired at job start; the second invocation fails to acquire the lock and exits cleanly. Observable: lock acquisition failures counted; lock holder identity logged.

**Missed tick.** The scheduler was down for a period and the job did not fire. Mechanism: explicit policy — skip (for jobs whose window has passed and running late would be wrong), run-once (for jobs where catching up once is correct), or backfill (for jobs where every missed interval must be processed). Observable: scheduler uptime; gap between expected and actual fire times.

**Late duplicate from dedup window expiry.** A job was processed, its idempotency key was recorded, the key expired from the dedup store, and the same job arrives again (from a very late re-delivery or a producer that retried after a long delay). Mechanism: the dedup retention window is sized to be larger than the expected worst-case re-delivery delay; late duplicates within the window are caught; very late duplicates outside the window are accepted as a residual risk, flagged in the residual-risk section. Observable: dedup hit rate; occasional unexpected re-processing if key is not found.

**Unbounded backlog from traffic spike or slow downstream.** Job volume spikes or a slow downstream reduces throughput, causing the queue to grow without bound and eventually exhaust memory or operator patience. Mechanism: concurrency limit prevents unbounded resource consumption; bounded queue prevents unbounded acceptance; oldest-job age alert fires so the on-call can scale workers or shed load. Observable: queue depth; oldest-job age; concurrency saturation metric.

This table is not written to impress. It is written to answer the question "did you think about that?" for every failure mode a skeptical reviewer can raise. It is the engineering record of the conversation that happened before the system went to production.

### Senior judgment: naming what you chose not to defend

Every system has residual risks — gaps between the failure modes the mechanisms cover and the theoretical completeness a perfectionist would demand. A senior engineer does not pretend these gaps do not exist. They name them, explain why they are acceptable given the current constraints, and state the trigger that would cause them to be revisited.

Common residual risks and their justifications:

The dedup retention window is finite. Jobs arriving after the window expires will be re-processed. This is acceptable when the job is already naturally idempotent, or when the probability of a re-delivery arriving after the window is very low given the substrate's delivery behavior. The trigger to revisit: if operational data shows a material fraction of jobs arriving outside the window, or if the job's effect becomes one where double-processing is unacceptable.

The Redis-backed queue loses jobs on a crash with certain persistence settings. This is acceptable when the job represents work that can be re-triggered (for example, by a user action or a downstream event that will be re-processed), or when the rate of such crashes is extremely low and the cost of the work lost is lower than the cost of stronger durability. The trigger to revisit: if crash-with-data-loss events occur frequently enough to cause user-visible impact, or if the jobs' business value crosses a threshold where loss is unacceptable.

The distributed lock for scheduled jobs does not prevent all races on a heavily clock-drifted cluster. This is acceptable when the jobs are window-idempotent and a double-fire produces the same outcome as a single fire. The trigger to revisit: if the job's effect is not idempotent on the window, or if clock drift on the cluster becomes severe.

Writing down these residual risks is not weakness. It is the evidence that the design was completed by someone who understood its limits, not by someone who stopped thinking when the happy path was covered.

---

## The workflow (copy this)

Follow these six steps in order. Do not skip ahead to observability before the failure-mode table, and do not finalize the failure-mode table before the per-job specs are written. Each step depends on what came before.

**Step 1 — Choose substrate and justify.**

State which substrate you are using: Redis-backed queue, database-backed queue, managed broker, or log-based. Write one paragraph justifying the choice in terms of the three axes: durability requirements of the jobs, throughput the system will generate, and operational capabilities of the team. Name the tradeoff you are explicitly accepting. If the choice is Redis-backed, state the persistence settings and acknowledge what loss scenarios are possible. If the choice is database-backed, state the polling interval and acknowledge the latency floor. Write this down before writing any other section.

**Step 2 — Write per-job specs.**

For each distinct job type in the pipeline, write a short specification block covering:
- Job name and description of what it does
- Payload shape (what identifiers it carries)
- Idempotency key construction (how it is built, where it is recorded)
- Retry policy: max attempts, backoff strategy (exponential with jitter), timeout per attempt
- Failure classification: which errors are transient (retry), which are permanent (fail-fast to DLQ)
- DLQ routing: does this job land in a shared DLQ or a job-type-specific DLQ
- Re-entrant design note: if the job has multiple steps, which steps are checkpointed and how

**Step 3 — Add scheduling, outbox, and dedup as needed.**

For any scheduled jobs: state the schedule, the overlap-prevention mechanism (expiring distributed lock or equivalent), the missed-tick policy, and the window-idempotency key.

For any jobs that emit downstream events or call external APIs: state whether the dual-write problem applies and, if so, how the transactional outbox handles it. Name the relay, its polling interval, and its at-least-once delivery guarantee.

For any jobs where late re-delivery or producer-side retries could cause duplicates that the idempotency key alone does not catch: state the dedup store, the retention window, and the reasoning behind the window size.

**Step 4 — Define observability signals, SLO, and alerts.**

For each job type (or the pipeline as a whole, if it is small), define:
- Queue depth signal: where it is measured, what tool surfaces it
- Oldest-job age signal: same
- Retry rate signal: per job type, so a single broken job class stands out
- DLQ growth signal: rate of arrival and current depth
- Processing latency percentiles: p50, p95, p99

Then write the SLO: "X% of jobs of type Y will complete within Z minutes of enqueue under normal operating conditions." State the alert thresholds that enforce it (warning at 80% of the SLO window, page at 100%).

State the backpressure configuration: concurrency limit, whether the queue is bounded, per-job-type isolation if applicable.

**Step 5 — Build the failure-mode to mechanism table.**

Create a table with columns: Failure Mode | Mechanism | Observable Signal. Fill in one row per failure mode from the catalogue above, adapted to your specific pipeline. Add any pipeline-specific failure modes the catalogue does not cover. Remove rows for mechanisms you are not using (for example, if your substrate does not use a distributed lock, remove the overlap row), but flag the removal in the residual-risk section.

**Step 6 — Write the residual-risk defense with triggers.**

List every gap between the failure-mode table and theoretical completeness. For each gap:
- Name the residual risk plainly
- State why it is acceptable given current constraints (cost, probability, business value)
- State the specific trigger that would cause you to revisit and close the gap

This section should take real work to write. If it takes two minutes, you skipped something.

---

## Produce the artifact

The design dossier follows this template. Fill in each section for the pipeline you are designing.

```markdown
# Pipeline Design Dossier — [Pipeline Name]

## 1. Substrate Choice

**Substrate:** [Redis-backed queue / Database-backed queue / Managed broker / Log-based]

**Justification:** [One paragraph: durability needs, throughput estimate, team ops capability]

**Accepted tradeoff:** [What you cannot guarantee because of this choice]

---

## 2. Per-Job Specifications

### Job: [JobName]

- **Description:** [What this job does and why it exists outside the request cycle]
- **Payload:** [Fields carried; identifiers only, no loaded records]
- **Idempotency key:** [How constructed, e.g. "order_id + event_type"; where recorded (unique DB constraint / dedup store)]
- **Retry policy:** max [N] attempts; exponential backoff starting [Xs], capped at [Ys], with jitter
- **Per-attempt timeout:** [Ts]
- **Failure classification:**
  - Transient (retry): [list error types]
  - Permanent (fail-fast to DLQ): [list error types]
- **DLQ:** [shared / job-type-specific]; monitor alert on depth > [N]
- **Re-entrancy:** [Is the job re-entrant by design? Which steps are checkpointed?]

[Repeat for each job type]

---

## 3. Scheduling, Outbox, Dedup

### Scheduled Jobs

| Job | Schedule | Overlap prevention | Missed-tick policy | Window-idempotency key |
|-----|----------|-------------------|-------------------|------------------------|
| [JobName] | [cron expr] | [Expiring distributed lock, TTL = ?] | [skip / run-once / backfill] | [key construction] |

### Outbox

- **Applies to:** [which jobs have downstream emit steps]
- **Outbox table:** [name, fields]
- **Relay polling interval:** [interval]
- **Relay idempotency:** [how relay marks rows as sent]

### Dedup

- **Applies to:** [which jobs need explicit dedup beyond idempotency key]
- **Dedup store:** [unique index / Redis SETNX / dedicated table]
- **Retention window:** [duration and reasoning]

---

## 4. Observability

### Signals

| Signal | Measurement point | Tooling |
|--------|------------------|---------|
| Queue depth | [per queue / per job type] | [metric system] |
| Oldest-job age | [per queue] | [metric system] |
| Retry rate | [per job type] | [metric system] |
| DLQ depth + growth | [per DLQ] | [metric system] |
| Processing latency p50/p95/p99 | [per job type] | [metric system] |

### SLOs

| Job type | SLO | Warning alert threshold | Page threshold |
|----------|-----|------------------------|----------------|
| [JobName] | 99% complete within [Xm] | oldest-job age > [Ym] | oldest-job age > [Zm] |

### Backpressure

- **Global concurrency limit:** [N] concurrent workers
- **Per-job-type limits:** [JobName: N; ...]
- **Queue bound:** [bounded at N / unbounded — if unbounded, state why]

---

## 5. Failure-Mode → Mechanism Table

| Failure Mode | Mechanism | Observable Signal |
|--------------|-----------|------------------|
| Crash before ack | Re-delivery via visibility timeout expiry | Retry rate spike |
| Duplicate delivery | Idempotency key; second run is no-op | Idempotency hit log |
| Transient failure | Exponential backoff + jitter within retry budget | Retry rate; resolves on downstream recovery |
| Permanent failure | Fail-fast; route to DLQ | DLQ growth; alert fires |
| Poison pill | Retry budget exhausted; DLQ; monitor; triage | DLQ depth; DLQ age |
| Multi-step partial completion | Re-entrant design; checkpoints | Checkpoint state; no double-effect |
| Dual-write inconsistency | Transactional outbox; relay publishes at-least-once | Outbox relay lag; relay error rate |
| Scheduled job overlap | Expiring distributed lock; second invocation exits | Lock acquisition failure count |
| Missed tick | Explicit policy: [skip / run-once / backfill] | Scheduler uptime; fire-gap metric |
| Late duplicate (dedup window expired) | Accepted as residual risk (see §6) | Rare unexpected re-processing |
| Unbounded backlog | Concurrency limit + bounded queue + oldest-age alert | Queue depth; oldest-job age; saturation |

[Add pipeline-specific rows here]

---

## 6. Residual Risk Defense

### Risk 1: [Name]

- **Description:** [What gap exists]
- **Why acceptable now:** [Probability, business value, cost of closing]
- **Trigger to revisit:** [Specific, measurable condition]

### Risk 2: [Name]

[Repeat for each residual risk]
```

---

## Pitfalls

**Pitfall 1: Choosing substrate by familiarity, not guarantees.**
The tell: the justification section reads "we use Redis everywhere" or "we already have Postgres" with no mention of durability requirements or throughput estimates.
Fix: Make the justification answer three questions explicitly — what durability does this job require, what throughput will it generate, and what can this team operate reliably? If the familiar choice does not satisfy the first two, name that tension and decide consciously rather than by default.

**Pitfall 2: No observability — the backlog you cannot see.**
The tell: the design has a queue, retry logic, and a DLQ, but no defined metrics, no dashboards, and no alerts. The team finds out the pipeline is broken when users complain.
Fix: Treat queue depth, oldest-job age, retry rate, and DLQ growth as first-class signals from day one. Define alert thresholds before the pipeline goes to production, not after the first incident.

**Pitfall 3: No SLO for "eventually."**
The tell: the design says jobs are processed "eventually" or "in the background" with no stated time bound. Nobody can answer the question "how late is too late?"
Fix: Write a concrete SLO for each job type that matters to the user. Even a generous SLO ("99% complete within thirty minutes") is better than none, because it creates an alert threshold and a shared understanding of what failure looks like.

**Pitfall 4: No backpressure — spike causes OOM or melted downstream.**
The tell: the design has unlimited concurrency, an unbounded queue, and no mention of what happens when job volume triples or when a downstream starts taking ten times as long.
Fix: Define a concurrency limit before launch. Define a bounded queue (or an explicit "unbounded by design, because..." justification). Add a saturation alert. The question "what happens when we get three times normal volume?" should have a concrete answer in the design, not a shrug.

**Pitfall 5: Mechanisms that fight each other.**
The tell: the design has aggressive retries (retry every second, up to fifty times), a small retry budget (five attempts), and no DLQ — so permanent failures exhaust the budget in five seconds and vanish silently. Or: the design has window-idempotency on a scheduled job but no distributed lock, so a double-fire for the same window processes twice and the idempotency key is recorded only at the end (after the work is done), so a concurrent run does not see it in time.
Fix: Walk the failure-mode table mechanism by mechanism and ask: does anything I've specified undermine what another mechanism depends on? Retries and DLQs must be paired. Idempotency keys must be recorded atomically, not after the work. Locks must expire. These mechanisms compose; verify that each one's assumptions are satisfied by the others.

**Pitfall 6: Pretending zero residual risk, or defending everything instead of consciously accepting some.**
The tell: the residual-risk section is either empty ("we handle all failure modes") or exhaustive and performative — a long list of theoretical risks, each marked "mitigated," with no honest acknowledgment that mitigations have limits.
Fix: Write one to three real residual risks — things that could actually happen and that your current design does not fully prevent. For each one, explain why it is acceptable now and what specific, observable condition would cause you to close the gap. This is the section that distinguishes a design that was actually finished from one that was stamped approved.

---

## Terms used

- **Substrate** — the underlying technology backing the queue (Redis, a database table, a managed broker, or a log), chosen on durability, ordering, throughput, and ops-complexity merits rather than familiarity alone.

- **Redis-backed queue** — a queue substrate using Redis for fast, simple at-least-once delivery with modest durability; the persistence model (AOF sync settings, replication) determines what loss scenarios are possible.

- **Database-backed queue** — a queue substrate using a jobs table in the relational database; provides transactional membership with application state (enabling the outbox) at the cost of polling latency and potential hot-spot pressure at high volume.

- **Managed broker** — a hosted queue or pub/sub service; offloads operational burden in exchange for cost, network latency, and provider dependency.

- **Log-based queue** — a queue substrate built on an append-only, ordered, replayable log; consumers track their own position rather than deleting jobs on ack; enables replay and fan-out at the cost of higher operational complexity.

- **Observability** — the property of a system that makes its internal state legible from its external outputs; in a queue pipeline this means queue depth, oldest-job age, retry rate, DLQ growth, and processing latency are all measured, surfaced, and alertable.

- **Queue depth** — the count of pending jobs waiting to be processed; a primary signal for backlog and worker health.

- **Oldest-job age** — how long the longest-waiting job has sat unprocessed; a leading indicator of backlog trouble that depth alone may not surface.

- **SLO (service-level objective) for "eventually"** — a stated bound on how long a job may sit before it counts as a problem, backed by an alert; turns "eventually" from a vague promise into an enforceable contract.

- **Backpressure** — bounding concurrency and queue size so a traffic spike or slow downstream degrades gracefully instead of growing memory without limit or melting a dependency.

- **Concurrency limit** — a cap on how many jobs (or how many of one type) run at once; the primary control for preventing unbounded resource consumption under load.

- **Failure-mode table** — a design artifact listing each known failure mode, the mechanism that contains it, and the observable signal that confirms the mechanism fired; the record that the design was completed, not just the happy path.

- **Residual risk** — a gap between the failure modes the mechanisms cover and theoretical completeness; every system has some; the engineering discipline is naming them, justifying why they are acceptable, and stating the trigger to revisit.

---

## Going deeper

**Read:** Study the literature on queue observability dashboards — how to structure cardinality (per-queue vs per-job-type breakdowns) and which percentiles matter most for oldest-job alerting. The practice of expressing SLOs in error-budget terms (borrowed from site-reliability engineering) applies cleanly here: the SLO budget is the fraction of job-minutes that may exceed the latency bound before an alert fires.

**Read:** Backpressure patterns from distributed systems — the distinction between load shedding (accepting work and dropping it) and demand control (slowing the producer) and flow control (signaling back-pressure upstream) maps directly onto the choices a queue designer makes about bounded queues and producer behavior under saturation.

**Practice:** Present your failure-mode table to a peer who has not seen the design, ask them to try to break it — to name a scenario where two mechanisms conflict, or where a mechanism fails silently, or where a signal does not fire when it should. The exercise of defending each row out loud, in real time, without being able to edit the table mid-conversation, is the closest engineering practice comes to a proof.

**Practice:** Deliberately design a pipeline with a mistake — for example, aggressive retries with no DLQ, or a scheduled job with no lock and a non-idempotent effect — run it against a test harness that simulates crashes and duplicate deliveries, and observe exactly how the corruption propagates. Seeing a mechanism fail concretely is more durable than reading about it abstractly.

**Bridge — this is the capstone.** Rung 10 is the synthesis of rungs one through nine. If you reached this lesson and found any mechanism in the failure-mode table you could not explain from first principles — why re-delivery happens, how the idempotency key prevents double-effect, what the outbox solves that a simple database write-then-publish does not, why exactly-once delivery is impossible — go back to the rung that covers that mechanism and work through it before presenting a design for production. The failure-mode table is only as strong as the engineer's understanding of what each row actually does.
