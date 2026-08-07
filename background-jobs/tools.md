# Background Jobs & Idempotency: Tools

> The instrument panel for asynchronous work — what to reach for when a queue is backing up, a job ran twice, or a scheduled tick silently didn't fire, and what to wire in *before* any of that happens.

A background-job system is opaque by default. The work has already left the request (see [L01](./lessons/L01-work-leaves-the-request.md)), so the user who triggered it is long gone, and the failure — if there is one — lands minutes or hours later on a worker you weren't watching. The tools below exist to make that invisible layer legible: to answer *is work piling up?*, *did this specific job run, and how many times?*, *why did it die?*, and *is the schedule actually firing?*. None of them is exotic. What separates a staff engineer is knowing which question each tool truly answers, which it only pretends to, and having them all instrumented before the incident rather than after.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Queue metrics (depth, oldest-job age, throughput) | Is work arriving faster than it's leaving? How far behind are we? | First glance, always — the single most load-bearing signal in this domain |
| The dead-letter queue as a surface | What work gave up entirely, and why? | When error rates rise, or on a schedule to catch slow-bleeding failures |
| Structured job logs (with a correlation/job id) | What did *this one job* do, step by step, across its retries? | Chasing one duplicated charge, one stuck order, one specific bad outcome |
| The dedup / idempotency store | Did this unit of work already run? Did the key collide as designed? | Investigating a suspected double-effect, or verifying idempotency works |
| Distributed tracing | Where in a multi-step or multi-service flow did the time or the failure go? | When a job spans services and the fault could be anywhere in the chain |
| The queue/broker admin console | What is the live state of jobs, workers, and retries right now? | Live incident triage; manually retrying or draining specific jobs |
| Scheduler / cron observability | Did the tick fire on time, and did exactly one instance run? | Suspected missed run, overlap, or a recurring job that "sometimes" skips |
| Load / soak testing | How does the pipeline behave at 3x volume before real traffic finds out? | Before a launch, a migration, or trusting a new retry policy |

---

## Core tools, deeply

### Queue metrics — depth, age, and throughput

**What it is.** Three numbers your queue substrate can expose: how many jobs are waiting (*depth*), how old the oldest waiting job is (*oldest-job age*), and how fast jobs are being completed (*throughput*). Backends differ in how you read them — a Redis-backed system like BullMQ or Sidekiq tracks counts per queue state, a database-backed queue is a `COUNT(*)` and a `MIN(created_at)` away — but the three signals are universal.

**How a staff engineer actually uses it.** The tutorial move is to graph queue depth and alert when it's "high." That's a trap: depth alone lies in both directions. A depth of 50,000 that's draining fast is fine; a depth of 200 that hasn't moved in ten minutes is a fire. The signal a staff engineer trusts is **oldest-job age**, because it directly measures the promise you actually made — "this work happens *eventually*" — and turns "eventually" into a number you can put an SLO on. Depth answers "how much," age answers "how late," and *rate of change of depth* answers "are we winning or losing." You watch all three as a set: rising depth + rising age + flat throughput means workers are stuck or starved; rising depth + flat age + high throughput means a legitimate traffic spike the workers are keeping pace with.

**One power move.** Chart *arrival rate against completion rate* on the same axis. The instant arrivals cross above completions, you have a backlog that will grow without bound until something changes — and you can see it forming long before depth looks alarming, because the gap between the two lines *is* the backlog's growth rate. This is the earliest possible warning and it's almost never on the default dashboard.

**Its blind spot.** Queue metrics are aggregate and they cannot tell you *correctness*. A queue draining beautifully at high throughput can be running every job twice, corrupting data on each pass, and the depth graph will look pristine. Depth and age measure flow, never truth. For truth you need the dedup store and the logs.

### The dead-letter queue as an operational surface

**What it is.** The holding pen where a job lands after it exhausts its retry budget instead of vanishing or looping forever (see [L06](./lessons/L06-poison-pills-dead-letter.md)). Treated correctly it's not storage — it's a *tool*, a queryable record of everything the system tried and failed to do.

**How a staff engineer actually uses it.** The naive relationship with a DLQ is to notice it exists when someone complains. The staff move is to treat DLQ growth as a first-class alerting signal and to *read the shape of the pile*, not just its size. You group dead jobs by their last error and by their job type, because the histogram tells you the failure class immediately: a hundred different payloads all failing with the same downstream timeout is an outage (fix the dependency, replay the batch); a hundred copies of one payload is a poison pill (fix the data or the code, replay the one); a scatter of distinct parse errors is a producer that started emitting malformed jobs (fix upstream, then decide which are salvageable). The DLQ is where you *classify* before you *act*.

**One power move.** Before you replay a fixed batch, confirm the jobs are idempotent and replay a *single* dead job first, then watch its downstream effect land exactly once. Replaying a thousand non-idempotent jobs to "recover" is how a recovery becomes a second, larger incident. The DLQ's replay button is only safe on work you designed to survive a repeat.

**Its blind spot.** The DLQ only contains jobs that *failed loudly enough to give up*. It is silent about the far more dangerous failure: a job that "succeeded" while doing the wrong thing, or that ran twice and returned success both times. Nothing that reports completion ever reaches the DLQ, so it can be empty while your worst bug runs freely.

### Structured job logs with a correlation id

**What it is.** Log lines emitted from inside the job, each stamped with a stable identifier — the job id, and ideally the idempotency key and the original request id — so that every line from every attempt of one unit of work can be pulled together.

**How a staff engineer actually uses it.** The difference between a tutorial log and a useful one is the *key*, and the willingness to log the retry boundary. When a job runs at-least-once (see [L03](./lessons/L03-at-least-once-default.md)), the story you need to reconstruct is "attempt 1 charged the card then the worker died before ack; attempt 2 saw the idempotency key and skipped the charge; attempt 2 finished the rest." You can only tell that story if attempts share a correlation id and each attempt logs which idempotency guards it *hit* versus *skipped*. A staff engineer logs the decision points, not just the outcomes: "key already present, treating as done" is worth more at 2am than "job completed."

**One power move.** Log the idempotency-key check result explicitly — *inserted* (I am the first) versus *collided* (someone beat me). That one line turns the hardest question in this domain, "did this run once or twice?", from a forensic investigation into a search.

**Its blind spot.** Logs are per-process and per-attempt. They cannot, on their own, show you a *race between two workers* on the same job, because each worker only narrates its own side and their clocks may disagree by enough to scramble the order. To see a concurrent double-run as a single event you need the dedup store's atomic outcome, or a trace that spans both.

### The dedup / idempotency store

**What it is.** The durable record — a unique index on a `processed_jobs` table, a Redis key set under a uniqueness primitive, a dedicated dedup table — that remembers which units of work have already been applied (see [L04](./lessons/L04-idempotency-keys.md) and [L09](./lessons/L09-exactly-once-boundary.md)). It's usually thought of as a *mechanism*, but it is also your best *diagnostic*.

**How a staff engineer actually uses it.** As an instrument, this store answers the correctness question the flow metrics can't: querying it tells you definitively whether a given key was ever recorded, and when. During a "did this charge twice?" investigation, the presence of exactly one row for the key is proof of a single effect; two effects with one key present is proof the effect happened *outside* the guarded path. A staff engineer also watches the *collision rate* — how often a second attempt loses the uniqueness race — as a live measure of how much duplication your system is actually absorbing. A collision rate near zero means retries are rare; a rising one means something upstream is re-delivering hard, and it's a signal, not just plumbing.

**One power move.** Track the store's size against its retention window. The window has to outlast your worst realistic re-delivery delay, or a genuinely late duplicate arrives after its key expired and slips through as a fresh run — the quietest data-corruption bug in the whole domain. Graphing "keys expiring per hour" next to "max observed re-delivery delay" catches this before it bites.

**Its blind spot.** The store only knows about keys you actually wrote. It is blind to any effect that bypassed the guarded path — a code path that charged the card without recording the key, or an external side effect the store never covered. It proves what it recorded, and is silent on everything it didn't.

### Distributed tracing

**What it is.** A trace stitches one logical operation into a tree of timed spans across process and service boundaries, so you can see the request that enqueued the job, the queue wait, the worker run, and every downstream call it made as one connected picture.

**How a staff engineer actually uses it.** Background work shatters the natural request context — the producer and the worker are different processes, often different machines (see [L02](./lessons/L02-queue-and-job-anatomy.md)) — so the single most valuable thing tracing buys you here is *propagating context across the enqueue boundary*: carrying a trace id in the job payload so the worker's spans attach to the producer that created them. With that in place, "the receipt email is slow" becomes a trace that shows the job sat in the queue for eight minutes (a worker-capacity problem) versus ran instantly but the email provider took eight seconds (a downstream problem) — two completely different fixes that look identical from the outside.

**One power move.** Include the *queue wait time* as its own span between enqueue and pickup. That single span separates "we're slow to start jobs" (add workers, raise concurrency) from "jobs are slow to run" (fix the work), which are the two root causes people most often confuse.

**Its blind spot.** Tracing typically samples, so the one pathological job you care about may not have been traced at all. And a trace shows you *one* journey; it's poor at revealing that a job ran *five times* unless every re-delivery happened to be sampled and you think to look across traces. For "how many times," go to the dedup store or the keyed logs.

### The queue / broker admin console

**What it is.** The live control surface your substrate ships — a BullMQ dashboard, Sidekiq's web UI, a managed broker's console — showing current jobs by state, active workers, retry counts, and the DLQ, with buttons to retry, delete, or drain.

**How a staff engineer actually uses it.** In an incident this is your live view and your hands: pausing a queue that's hammering a dying downstream, draining a batch of poison, promoting or deleting specific stuck jobs. The judgment is restraint. Every button here is a manual mutation of production state with no code review, so a staff engineer uses it to *observe and to stabilize*, and treats bulk destructive actions (mass-retry, mass-delete) as things to reason about first — a mass-retry of non-idempotent jobs is an outage, not a fix.

**One power move.** When a downstream is failing, *pause the queue* rather than letting jobs burn through their retry budgets into the DLQ. Pausing preserves the work in place, stops the retry storm from making the downstream's recovery harder, and lets you resume cleanly once the dependency is healthy — no replay required.

**Its blind spot.** The console shows *now*. It has little memory and no trend: it can't tell you the backlog has been growing for an hour or that this is the third time today this queue stalled. Pair it with metrics for history; the console is a live scope, not a flight recorder.

### Scheduler / cron observability

**What it is.** The signals around recurring work: did the scheduled tick fire, did it fire *on time*, and did *exactly one* instance run (see [L08](./lessons/L08-scheduling-cron-hygiene.md)).

**How a staff engineer actually uses it.** Scheduled jobs fail *silently* — a cron that doesn't fire produces no error, just an absence — so the instrumentation has to assert presence, not catch exceptions. The staff pattern is a *heartbeat*: the job records each successful run, and a separate check alerts when the expected run is *missing* within its window. You also instrument the overlap guard: log whether this tick *acquired* the lease or *found it held* (a held lease means the previous run is still going — an overrun worth knowing about). Because the hygienic design splits the cheap scheduler tick (enqueue only) from the worker (do the work), you watch two different things: did the tick enqueue, and did the enqueued job complete.

**One power move.** Alert on the *absence* of a completion, keyed to the schedule — "no successful nightly-rollup for date X by 03:00." Alerting on failures can't catch the run that never happened, which is exactly the cron failure mode that goes undetected for days.

**Its blind spot.** The scheduler knows it *fired*; it does not know the work was *correct* or even that it finished. A tick that enqueues a job which then dies in the queue looks like a successful schedule. And clock hazards — drift, DST transitions that skip or repeat an hour — can make "on time" itself ambiguous; the scheduler's own timestamp is the thing under suspicion.

### Load / soak testing

**What it is.** Deliberately driving the pipeline at multiples of expected volume, and holding it there (soak) to see what accumulates over time.

**How a staff engineer actually uses it.** Not to prove throughput, but to *find the failure mode before production does*. You load-test to watch backpressure engage: does a spike degrade gracefully with bounded queues and concurrency, or does memory climb until something dies? You *soak*-test to surface the slow leaks — a dedup store that grows without bound, a retention window that never evicts, a retry budget that lets a small fraction of poison accumulate into a wedged worker. A staff engineer specifically tests the *recovery* path: kill workers mid-batch and confirm at-least-once re-delivery plus idempotency actually produce single effects at volume, because that guarantee is easy to get right for one job and easy to get wrong for ten thousand concurrent ones.

**One power move.** Inject failure during load — kill a worker mid-job, make a downstream time out — and verify the numbers: N jobs in, exactly N effects out, despite M re-deliveries. That's the only test that actually exercises the idempotency you're betting correctness on.

**Its blind spot.** Synthetic load rarely reproduces the *shape* of real data — the one malformed payload, the specific record deleted mid-flight, the pathological ordering — so it validates capacity and mechanics far better than it validates correctness on real-world edge cases. A clean load test is necessary, never sufficient.

---

## Choosing under pressure

- **"The queue is backing up right now."** Oldest-job age and the arrival-vs-completion chart *first* — they tell you whether workers are stalled (age climbing, throughput flat: go find the stuck workers or the failing downstream) or you're simply under a spike (throughput high, keeping pace: add capacity or wait). Then the admin console to see live worker state. Do not start reading individual job logs until the metrics have told you *which* failure this is.

- **"A customer got charged / emailed twice."** Structured logs keyed by the idempotency key *first*, to reconstruct the two attempts and see which guard was skipped. Then the dedup store to confirm whether one key or two exist — that pins the effect as *outside* the guarded path versus a guard that didn't fire. Metrics are useless here; this is a correctness bug, and correctness lives in the key store and the logs.

- **"A scheduled job didn't run."** Scheduler observability *first* — did the tick fire at all? If no tick, it's a scheduler/clock problem (drift, DST, a downed scheduler, a stuck lease). If the tick fired but no completion, it's a normal job failure and you drop into the queue metrics and logs. Distinguishing "never enqueued" from "enqueued but died" is the entire diagnosis and it's the first fork.

- **"Everything looks healthy but data is wrong."** Ignore the flow metrics — they're the tool that's lying to you here — and go straight to the dedup store and keyed logs to check whether effects are landing more than once, then to tracing to see whether a side effect is escaping the guarded path at a system boundary.

---

## Setup that pays rent

The incident is not the time to add logging. Every tool above is far more valuable configured *before* you need it, and several are nearly impossible to add mid-incident because the evidence they'd show is already gone. Wire these in while it's calm:

- **Stamp a correlation id — job id plus idempotency key — into every job's logs from day one.** Retrofitting this during a double-charge investigation is too late; the runs you needed to correlate have already happened un-keyed.
- **Propagate trace context across the enqueue boundary now.** If the producer doesn't put a trace id in the payload today, no trace will ever connect a worker to the request that spawned it, and you can't add that link retroactively to jobs already in flight.
- **Emit oldest-job age and arrival-vs-completion rate as standing metrics with an SLO on age.** "Eventually" is not a spec until there's a number and an alert on it. Depth alone is the default and the default misleads.
- **Make the DLQ alertable on growth, and build the replay path before you need it.** A DLQ you can't safely replay from is a slower way to lose work; discovering during an incident that replay isn't wired up costs you the recovery.
- **Add a heartbeat + missing-run alert to every scheduled job.** Alerting on failures can't catch the tick that never fired — instrument *presence*, keyed to the schedule, or silent misses go undetected for days.
- **Log the idempotency check outcome (inserted vs. collided) and expose the collision rate.** This is the cheapest possible insurance: it turns your hardest recurring question into a metric and a log search instead of a forensic dig.
- **Watch dedup-store size against its retention window continuously.** The late-duplicate-past-expiry bug is silent by construction; the only warning you'll get is a graph that shows keys expiring faster than your worst re-delivery delay.

---

## See also

- [Concepts ladder](./concepts.md) — the ten-rung route these tools serve
- [Debugging at staff level](./debug.md) — the playbook that uses this instrument panel
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — SLOs, alerting, and the operational discipline the DLQ and queue metrics plug into
- [../message-queues/_index.md](../message-queues/_index.md) — the substrates these tools observe, in depth
- [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md) — turning "eventually" into a defended number
