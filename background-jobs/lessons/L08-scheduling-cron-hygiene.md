# L08 — Scheduling and Cron Hygiene

> **The clock is not your friend by default**: periodic work carries its own failure modes — overlap, missed ticks, double-counts, and DST surprises — that have nothing to do with the job's business logic, and each one requires a deliberate design decision.

**Tier:** Advanced  ·  **Lesson handle:** A scheduling design for one recurring job: the overlap-preventing lock and its expiry, the explicit missed-tick policy with justification, the time-window key, the schedule-tick-enqueues-only split, and one clock hazard with its mitigation.

---

## Intuition

Picture a town clock tower in the center of a village square. It chimes on the hour, every hour, reliably enough that people set their pocket watches by it. Now imagine the gears jam for twenty minutes at noon — no chimes during the jam. When the mechanism finally clears, what should it do? Strike noon once and move on? Strike noon twelve times to make up for every missed minute? Chime once for each of the hours between noon and now, so the village gets twelve, one, and two in quick succession? Or just wait quietly until one o'clock and resume the normal pattern?

There is no universally correct answer. A town that uses the chime only to know the rough time of day is fine with any policy. A town that uses the chimes to synchronize shift changes at a mill had better backfill. A town that uses them to signal the opening of the daily market should never backfill — striking noon at 12:48 would be actively misleading. The right policy depends entirely on what the chimes mean to the people listening.

Now add a second complication: the clock tower has a twin in the next village, and on certain ceremonial days both towers are supposed to chime together. If neither tower knows the other exists, you get a cacophony. This is the overlap problem — two copies of the same job running simultaneously because the first one ran long, or a second scheduler came up while the first was still alive.

And then there is the spring-forward night. The local clockmaker adjusts the tower at two in the morning by jumping straight to three. Any job scheduled for 2:30 simply never fires. In the autumn, when three o'clock becomes two o'clock again, a job scheduled for 2:30 fires twice. Your software doesn't live in a physics-respecting universe where time is monotone; it lives in a timezone-aware one, and timezone-aware time is political.

Finally, mechanical gears drift. A tower that ran perfectly for a year is off by two minutes by spring. On a single machine this rarely matters. On a fleet of machines, each with its own slightly skewed clock, the job that "runs at 00:00" on host A may fire four seconds after it fires on host B, and if both think they're the authoritative runner, you have two concurrent invocations.

All four problems — overlap, missed ticks, double-counts, clock hazards — are solved not by being clever about timing, but by treating scheduling hygiene as a set of explicit, documented design decisions backed by durable machinery. That is what this lesson is about.

---

## What's actually happening

### Overlap: the run that outlasts its interval

A scheduled job fires at interval T. If the job takes longer than T to complete, the next tick arrives while the first run is still alive. In a naive setup — where the scheduler just fires a new run on every tick regardless — you now have two copies of the job executing concurrently. In a well-designed system the fact that jobs are idempotent and retryable is no substitute for preventing this: two concurrent rollups can race each other on the same database rows, double-charge a ledger, or produce twice the records in an output table. Idempotency of repeated sequential runs does not protect you from concurrent runs, because both copies are interleaving their reads and writes against the same state at the same time.

The other version of overlap is multi-host scheduling. If you deploy your application to three instances and each instance has a scheduler running, you can have three fires per tick — every tick — because each host thinks it is the only scheduler. Many teams discover this the hard way after a deployment that went from one instance to three.

### The distributed lock and why it must expire

The standard tool for preventing overlap is a distributed lock (sometimes called a lease). Before doing any work, the scheduler attempts to acquire a lock with a well-known name — something like `cron:daily-rollup`. Only one holder can hold that lock at a time. If another runner tries to acquire it while it is held, the acquisition fails and that runner walks away without doing the work. Simple enough.

The critical detail, and the one most often omitted, is that the lock must have a finite expiry — sometimes called a TTL (time-to-live). Here is why: if the process that holds the lock crashes, is killed by the OS, or gets network-partitioned away from the lock store, it will never explicitly release the lock. Without an expiry, the lock is now held forever by a dead process and no future run can ever acquire it. The job stops firing permanently, silently. Nobody notices until something downstream complains that data hasn't been refreshed in three days.

Setting the expiry is its own design decision. It should be long enough that a normal run — even a slow one — will complete and release the lock before the expiry fires. But it should be short enough that a crashed holder doesn't block the job for an intolerably long time. A good starting heuristic: set the expiry to two to three times the 99th-percentile observed runtime of the job, with a floor that is comfortably above the maximum expected runtime under heavy load. Then monitor the actual runtime. If jobs start approaching the expiry threshold, you have a problem regardless of the locking strategy — a job that might run past its lock expiry can race itself.

There is a subtle failure mode here worth naming: a lock with too short an expiry on a slow job means the expiry fires before the job finishes, a second runner acquires the now-expired lock and starts, and you have two concurrent runs again — exactly what you were trying to prevent. The lock gives you safety only if its expiry exceeds the worst-case honest runtime.

Some implementations use a "fencing token" pattern on top of the lock to detect this scenario: the lock store assigns an incrementing token to each holder, and the job passes that token with every write it makes; the data store rejects writes from an older token. This is robust but requires infrastructure that many teams do not have. For most production schedules, a well-chosen expiry combined with runtime monitoring is sufficient.

```mermaid
sequenceDiagram
    participant S1 as Scheduler A
    participant S2 as Scheduler B
    participant L as Lock Store
    S1->>L: acquire cron:daily-rollup (TTL 10m)
    L-->>S1: lock granted
    S2->>L: acquire cron:daily-rollup
    L-->>S2: already held, denied
    Note over S2: skip this tick, log and exit
    S1->>L: release lock on completion
```
*Only one scheduler instance wins the lock each tick; the loser skips cleanly instead of double-firing.*

### Missed-tick policy: the decision you must make explicitly

When a scheduler restarts after being down, it may discover that one or more ticks fired while it was offline. What it does next should be a documented policy, not whatever the framework happens to do by default.

There are three canonical options.

**Skip.** Treat missed ticks as if they never happened. Resume from the next normal tick. This is the right policy for jobs that represent "do this regularly going forward" rather than "process everything that happened." An hourly cache-warming job should skip. Running it four times in a row because the scheduler was down for three hours would flood the cache with redundant work and accomplish nothing extra.

**Run-once-on-recovery.** Fire the job exactly once when the scheduler recovers, regardless of how many ticks were missed. This is appropriate when the work is edge-triggered rather than interval-triggered — you care that it runs after the outage, not how many times it missed. A daily data-quality report should probably run once on recovery so the team has a fresh report, even if they missed yesterday's.

**Backfill each missed interval.** Enqueue one run per missed tick, in order. This is correct for jobs that are strictly additive over time — if each run processes the events from exactly one time window and those windows must not have gaps, you need backfill. A billing aggregation that sums one hour of transactions per run has to backfill; skipping an hour means a customer's bill is wrong.

The reason you must choose and document this explicitly — rather than accepting the framework default — is that the right answer is different for almost every job, and the wrong answer can cause serious data problems. A backfill policy on a job that is not designed to be safe when run multiple times concurrently can corrupt data. A skip policy on a billing aggregation means revenue disappears from reports. Neither framework knows your business logic; you do.

### Window-idempotency: keying the job on its time window

A properly designed scheduled job is idempotent on its time window. That means if the daily-rollup job for 2024-03-15 runs twice — because the scheduler recovered and fired twice, or because an operator manually triggered a rerun, or because a transient failure caused a retry — the second run detects that the rollup for 2024-03-15 already exists and exits without doing any work. The output is the same as if it had run once.

The mechanism is the same one used throughout this guide: an idempotency key. For scheduled jobs, that key is typically constructed from the job's name and its time window. A daily rollup job uses the calendar date. A five-minute aggregation job uses the start-of-interval timestamp truncated to the nearest five minutes. This is "window-idempotency" — the job is idempotent with respect to the window it covers.

The window key should be derived from the canonical window boundary, not from the wall-clock time when the job happens to fire. A daily rollup that runs at 00:01 and derives its key from `now()` will use a different key on a rerun at 00:03. That defeats the entire purpose. The scheduler (or the job itself, if it receives the window as an argument) must compute the canonical boundary: midnight of the target date, the start of the target five-minute bucket, and so on.

Window-idempotency is what separates "re-runnable without fear" from "touch only with great care." Once you have it, manually triggering a rerun of a scheduled job to recover from a bug becomes a safe, routine operation rather than a risky one that requires careful coordination.

### Clock hazards: drift, local time, and DST

**Machine drift** is the slow, continuous divergence between a machine's local clock and true time. Individually it is rarely significant — a modern server drifted by a few seconds is not going to cause a missed job. Across a fleet of machines, however, drift means that no two machines agree on exactly what time it is. If three machines all think they are the authoritative scheduler and there is no distributed lock, you can see three near-simultaneous fires separated by a few seconds — each firing because "it's now past the scheduled time" according to that machine's clock. The lock solves multi-host firing, but drift is still worth keeping in mind as context for why clock-based scheduling is inherently approximate.

**"Every 24 hours" versus "at 02:00 local"** is a common source of confusion. A job configured as "run every 86,400 seconds starting from first boot" will drift against wall-clock time because the intervals accumulate with the process's uptime rather than being anchored to calendar time. A job configured as "run at 02:00 in America/New_York" is anchored, but is exposed to DST transitions.

**Daylight saving time** creates two specific failure modes for calendar-anchored jobs.

In the spring-forward transition, the clock jumps from 2:00 to 3:00 directly. Any job scheduled for 2:30 on that night does not fire — there is no 2:30. This is easy to miss because it happens once a year and the job simply silently does not run. If the job has a backfill policy and recovers, you might not notice until the next morning when data is stale.

In the fall-back transition, the clock goes from 2:00 to 1:00, meaning 2:30 happens twice. A job scheduled for 2:30 may fire twice on that night. If the job is not window-idempotent, this means two runs against the same data window, potentially double-counting.

The mitigation is to schedule sensitive jobs in UTC, not local time, and to convert only at display/reporting boundaries. UTC has no daylight saving transitions. A daily rollup scheduled to run at 06:00 UTC will fire at 01:00 Eastern in winter and 02:00 Eastern in summer, which is fine as long as the job operates on UTC-anchored time windows. For jobs that must operate on local calendar days (a nightly report for a single-timezone business), use the canonical wall-clock offset for that timezone and explicitly test the DST transition nights.

### The hygiene rule: separate scheduling from work

The single most important structural decision in cron hygiene is this: the scheduler's only job is to enqueue. It should not do the actual work.

A tick fires. The scheduler acquires the lock. The scheduler enqueues a job with the time-window argument attached. The scheduler releases the lock. Done. The actual work — querying, transforming, writing, notifying — happens in a separate worker process, through your normal job queue with all its retry, idempotency, and dead-letter machinery.

The reasons this separation matters are compounding.

First, a heavy job running inside the scheduler blocks the scheduler from firing other jobs on time. If you have ten scheduled jobs and one of them takes eleven minutes when the interval is ten, the scheduler thread is occupied and all other jobs are delayed.

Second, if the heavy work crashes or throws, you want the retry machinery to handle it — exponential backoff, a retry budget, eventually a dead-letter queue. None of that exists in a raw cron expression. A job running directly in the scheduler either crashes the scheduler process or gets retried in some ad-hoc way that doesn't integrate with your observability.

Third, and most importantly: the "work" part of a scheduled job has identical durability requirements to any other background job. It needs to be persisted, retried, and observed. Moving it into the job queue gives you all of that for free. The scheduler becomes a thin, fast, reliable tick generator.

The architecture looks like this: your scheduler process holds a distributed lock, fires a tick, enqueues a job with a payload like `{ "job": "daily-rollup", "window": "2024-03-15" }`, and releases the lock. The worker picks up that job, checks its idempotency key, does the work, and acks. If the worker crashes mid-run, the queue re-delivers. If the job fails permanently, it lands in the DLQ. The scheduler itself is simple and reliable because it does almost nothing.

---

## The workflow (copy this)

Follow these five steps when designing any new scheduled job.

**Step 1: Add an expiring distributed lock.**

Before the scheduler does any work on a tick, it acquires a lock named after the job (for example, `cron:<job-name>`). The lock's expiry should be set to at least two times the longest observed runtime of the job, or — if no history exists — a conservative upper bound based on the data volume involved. Record the chosen expiry value and the reasoning in the job's design document. If you cannot acquire the lock (another instance holds it), log that fact and return without doing anything. Do not silently swallow the skip — observability matters.

**Step 2: Choose and justify the missed-tick policy.**

Look at what the job does and ask: if I missed three ticks, should I run three times, once, or zero times? Write down the policy and the reason. "Skip — this job warms a cache; multiple runs provide no additional value and would cause redundant load." or "Run-once — this generates a daily report; one recovery run gives operators a fresh report, repeated runs are wasteful." or "Backfill — this aggregates hourly billing events; a gap in runs means a gap in the ledger." Configure your scheduler accordingly, or implement the policy manually if your scheduler does not support it natively.

**Step 3: Define the time-window key.**

Identify the canonical time boundary that defines one unit of the job's work. For a daily job, this is the calendar date in UTC (or in the local timezone if the business logic demands it — document which). For a five-minute aggregation, this is the start-of-interval timestamp truncated to the nearest five minutes in UTC. The scheduler should pass this value explicitly to the job as a payload argument. The job constructs its idempotency key from its name plus this value, records it in the dedup store before doing any work, and exits as a no-op if the key is already present.

**Step 4: Split tick from work.**

The scheduler should only enqueue. The tick handler acquires the lock, computes the time-window argument, enqueues one job onto the durable queue, and releases the lock. The job queue, workers, retry policy, DLQ, and observability all handle the rest. If your current implementation does the work inline in the scheduler tick, refactor it: extract the work into a job class, and replace the inline execution with a single enqueue call.

**Step 5: Name one clock hazard and its mitigation.**

For each scheduled job, identify the most relevant clock hazard and document how you handle it. Common choices: "DST double-fire — mitigated by scheduling in UTC." or "Multi-host duplicate fire — mitigated by distributed lock in step 1." or "Drift across fleet — acceptable; lock ensures single execution per tick." This step is brief, but writing it down forces you to think about which hazard is most dangerous for this specific job.

---

## Produce the artifact

Below is the scheduling design block. Fill one out for every recurring job in your system and keep it alongside the job's code.

```
## Scheduling Design: <Job Name>

### Description
<One sentence: what this job does and for what time window.>

### Interval / Schedule
<e.g., "Daily at 00:05 UTC" or "Every 5 minutes">

### Overlap prevention
Lock name:    cron:<job-name>
Lock expiry:  <value and units>
Reasoning:    <Why this expiry is long enough for the worst-case runtime.>
On skip:      Log at WARN level: "tick skipped — lock held by another instance"

### Missed-tick policy
Policy:       < skip | run-once-on-recovery | backfill-each-interval >
Justification: <Why this policy is correct for this job's semantics.>

### Time-window key
Window unit:    <date | hour | 5min | ...>
Window anchor:  <UTC | America/Chicago | ...>
Key format:     <job-name>:<window-boundary-value>
Example key:    daily-rollup:2024-03-15
Dedup check:    Before doing any work, insert key; exit as no-op if already present.

### Scheduler/worker split
Scheduler tick does: acquire lock → compute window → enqueue job → release lock
Worker job does:     dedup check → full work → ack

### Clock hazard and mitigation
Hazard:     <e.g., DST double-fire on fall-back night>
Mitigation: <e.g., schedule in UTC; job is window-idempotent so double-fire is harmless>

### Observability
Metric: <job-name>.tick_skipped   — increment when lock not acquired
Metric: <job-name>.enqueued       — increment on successful enqueue
Metric: <job-name>.completed      — increment on worker ack
Metric: <job-name>.failed         — increment on worker error
Alert:  if completed == 0 for > <2 × interval>, page on-call
```

---

## Pitfalls

**Pitfall 1: No overlap lock**
The tell: two or more workers are processing the same scheduled job concurrently, resulting in duplicate output rows, double-charges, or inflated metrics. Often first noticed not as an error but as data that looks "too big" by exactly a factor of two or three.
Fix: add a named distributed lock acquired before any work begins. Verify it is in place before deploying to a multi-instance environment, because a single-instance test will never catch this failure.

**Pitfall 2: A lock with no expiry**
The tell: after a deployment, restart, or crash of the scheduler, the scheduled job silently stops firing entirely. The queue stays empty. Downstream consumers see stale data. The only way to recover is to manually clear the lock from the lock store.
Fix: every distributed lock for a scheduled job must have a finite expiry. Set it, document it, and add a metric that fires when the lock was acquired via expiry rather than via explicit release — this tells you that a previous run crashed without cleaning up.

**Pitfall 3: Doing heavy work in the scheduler tick**
The tell: scheduled jobs are delayed relative to their configured interval. Adding more scheduled jobs makes all of them run later. The scheduler log shows ticks firing at irregular intervals. Timeouts inside the scheduler start appearing.
Fix: the scheduler tick does only three things — acquire the lock, enqueue a job, release the lock. All actual work moves to a worker job on the durable queue. This is the schedule-from-work split. It takes roughly an hour to refactor and pays dividends immediately.

**Pitfall 4: No missed-tick decision**
The tell: after an outage or deployment, the system behaves unpredictably. Sometimes jobs run multiple times for past intervals; sometimes they skip silently; sometimes they backfill. The behavior depends on which scheduler framework version is deployed and which configuration flags are set. Operators can't predict what will happen after a restart.
Fix: make the missed-tick policy explicit in configuration and in documentation. Test it by deliberately stopping the scheduler for a few intervals in a staging environment and observing what happens on restart. Do this once per job, not once per system.

**Pitfall 5: Keying the dedup check on wall-clock time instead of the canonical window**
The tell: reruns and retries of a scheduled job do not hit the idempotency check and therefore re-execute the work, producing duplicate output. The dedup store accumulates keys like `daily-rollup:2024-03-15T00:01:43Z` and `daily-rollup:2024-03-15T00:03:17Z` — every run gets a unique key and none of them collide.
Fix: the time-window key must be the canonical boundary of the window, computed once by the scheduler and passed as a payload argument — not derived from `now()` inside the worker. The worker uses the argument it received, not the current time.

**Pitfall 6: Ignoring DST and timezone for sensitive schedules**
The tell: once or twice a year, a scheduled job fires twice in the same night, or not at all. Because this happens infrequently, it is rarely caught in testing and often only discovered when downstream data shows an anomaly the morning after the clock change.
Fix: schedule all jobs in UTC unless there is a specific business requirement for local-time firing. For jobs that genuinely must fire at a specific local time, audit the behavior on both DST transition nights in staging. Ensure the job is window-idempotent so a double-fire on fall-back is harmless, and ensure there is a recovery path for the spring-forward skip (typically handled by the missed-tick policy).

---

## Terms used

- **Cron** — a time-based scheduler that fires jobs at fixed intervals or calendar times, typically configured with an expression that encodes the schedule.

- **Scheduler** — the process or component responsible for watching the clock and deciding when to trigger a job; in well-designed systems it does only this and does not execute the work itself.

- **Overlap** — the condition where a new instance of a scheduled job starts before the previous instance has finished, because the job's runtime exceeded the interval.

- **Distributed lock** — a lock held across processes or machines so only one instance of a job can run at a time; must have a finite expiry so that a crashed holder does not block the job permanently.

- **Lease** — another name for a distributed lock that emphasizes its time-bounded nature; the holder "leases" the right to execute for a bounded duration.

- **Lock expiry** — the TTL (time-to-live) set on a distributed lock, after which the lock is automatically released by the lock store even if the holder never explicitly releases it; the primary defense against a crashed holder blocking all future runs.

- **Missed tick** — a scheduled fire that did not happen because the scheduler was down or unavailable during the window when it should have fired.

- **Backfill** — a missed-tick policy in which the scheduler (or the job) runs once for each interval that was missed, in order, to process all skipped work.

- **Window-idempotency** — the property that a scheduled job is safe to run more than once for the same time window, because it keys its dedup check on the canonical window boundary rather than on the current time.

- **Clock drift** — the gradual divergence of a machine's local clock from true time, which across a fleet means no two hosts agree on exactly what time it is; relevant to multi-host scheduling.

- **Daylight saving (DST) hazard** — the clock transition (spring forward or fall back) that either skips an hour, causing a job to fire zero times, or repeats an hour, causing a job to fire twice on the affected night.

---

## Going deeper

**Read:**
- Distributed locks are a deep topic. The Redis documentation on `SET NX PX` explains the simplest implementation. Martin Kleppmann's critique of Redlock (his "How to do distributed locking" essay) is essential reading for understanding the fencing-token pattern and when a simple lock is and is not sufficient. The core insight: a lock without fencing only prevents concurrent runs under normal conditions; it does not prevent a slow, lock-expired run from overlapping with a new holder.
- For DST hazards, the IANA timezone database documentation explains why "local time" is politically defined and why UTC is the only stable anchor for scheduled work.

**Practice:**
- Take a daily job in your current system (or design one on paper) and fill out the scheduling design block completely. Pay particular attention to the missed-tick policy — most teams discover they have never consciously chosen one.
- Design a second job that runs every five minutes. Notice how the time-window key format changes. Notice how the missed-tick policy question feels different at five-minute granularity versus daily granularity.
- Deliberately stop your scheduler in a staging environment for three intervals. Restart it and observe what happens. Does the observed behavior match your documented missed-tick policy?

**Bridge to Rung 9:**
With the overlap lock, the missed-tick policy, window-idempotency, and the scheduler/worker split all in place, you have done everything a responsible system can do to make periodic work reliable. At this point a natural question emerges: for any given job run, can you actually guarantee that its effect lands exactly once in the world? Rung 9 examines the exactly-once boundary — why exactly-once delivery over an unreliable network is provably impossible, how "effectively-once" is constructed in practice by layering at-least-once delivery, idempotent processing, and a deduplication retention window, and precisely where that guarantee stops. The scheduled job, with its window-idempotency key, is a perfect case study: you can achieve effectively-once for the job's database write, but the guarantee does not automatically extend to every external side-effect the job produces. That boundary is what Rung 9 maps.
