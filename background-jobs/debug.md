# Background Jobs & Idempotency: Debugging at Staff Level

> How to debug work you can't watch happen — where the failure lands minutes after the trigger left, "crashed" and "finished but lost the ack" look identical, and the worst bug is the one the dashboard calls success.

Debugging synchronous code is a conversation: you poke, it answers. Debugging background jobs is archaeology. By the time the symptom surfaces — a double charge, a stuck order, a backlog — the job that caused it ran on some other process, possibly hours ago, and the request context that would explain *why* is long gone. The whole domain is defined by one uncomfortable fact from [L03](./lessons/L03-at-least-once-default.md): queues deliver at-least-once, so *duplicate and delayed execution is normal, not exceptional*. That reframes debugging. You're rarely asking "why did this fail" — the failure was expected and the machinery was supposed to absorb it. You're asking "which absorbing mechanism didn't, and where did the effect escape it." This playbook is how a staff engineer runs that investigation without thrashing.

---

## How this layer fails

The failure modes here are specific to asynchrony, and naming them precisely is most of the battle:

- **Duplicate effects.** The signature failure. A job ran more than once (crash-before-ack, timeout-requeue-while-still-running, deploy interrupting in-flight work, a producer that retried its enqueue) and the work wasn't idempotent, so the card was charged twice, the counter over-counted, two emails went out. The retry was supposed to be free; it wasn't, because [L04](./lessons/L04-idempotency-keys.md)'s guard was missing, misplaced, or racing.
- **The silent backlog.** Nothing errors. Work simply arrives faster than it leaves — a slowed downstream, too few workers, a concurrency cap — and the oldest job ages past the point where "eventually" became "too late." Invisible until measured, because a growing queue throws no exception.
- **The poison pill.** One job that can never succeed (malformed payload, a record deleted out from under it, a code bug on one input) retries forever burning workers, or in an ordered queue sits at the head and blocks everything behind it — *head-of-line blocking* — so one bad message starves a stream of good ones ([L06](./lessons/L06-poison-pills-dead-letter.md)).
- **Partial-failure corruption.** A multi-step job dies between steps and a blind re-run restarts from the top, repeating the steps that already succeeded ([L07](./lessons/L07-retry-safe-job-design.md)). The classic: charge, mark-paid, receipt, decrement-inventory — crash after charge, re-run charges again.
- **The dual-write split.** A DB commit and a separate publish/external call aren't atomic; a crash between them leaves the order paid but the "send receipt" event never emitted, or the reverse. Two systems that should agree, permanently disagreeing.
- **Schedule failures.** A cron that didn't fire (silent — no error), two ticks that overlapped because a run outlasted its interval, or a run skipped/doubled by clock drift or a DST transition ([L08](./lessons/L08-scheduling-cron-hygiene.md)).
- **Retry-storm amplification.** A transient downstream blip triggers every failed job to retry at once — a *thundering herd* with no jitter — re-flattening the dependency the instant it recovers, turning a five-second blip into a twenty-minute outage.
- **The late duplicate.** A job stuck for hours finally re-delivers *after* its dedup key expired, and slips through as a fresh run ([L09](./lessons/L09-exactly-once-boundary.md)). The quietest corruption in the domain: the guard existed and still let it through.
- **The stale-payload bug.** The job carried a loaded object instead of an id, and by the time the worker ran, reality had moved on ([L02](./lessons/L02-queue-and-job-anatomy.md)) — the worker acts on a snapshot that's no longer true.

---

## The triage sequence — the first fifteen minutes

Order matters because the cheapest, most decisive question comes first, and because acting before you've classified the failure is how you turn one incident into two.

1. **Flow or correctness? Read the queue metrics first.** Oldest-job age and arrival-vs-completion rate answer this in one glance. If age is climbing and completions have fallen behind arrivals, this is a *flow* problem (backlog, stalled workers, slow downstream) and you're on the capacity track. If the metrics look healthy but someone's data is wrong, it's a *correctness* problem (duplicate or escaped effect) and metrics are now a distraction. This fork determines every subsequent step, so you make it first and you make it on data, not intuition.

2. **On the flow track: are jobs failing, or just slow?** Check the DLQ growth and the error rate. A rising DLQ means jobs are actively dying — go read the errors. A flat DLQ with a growing backlog means jobs *aren't* failing, they're queuing faster than workers clear them — a capacity or downstream-latency problem, not a bug. These need opposite responses, so you separate them before touching anything.

3. **On the correctness track: one effect or many? Go to the dedup store and keyed logs.** Query the idempotency key for the affected unit of work. One key present but two real effects means the effect escaped the guarded path (a code path that acts without recording the key). Two keys, or a key that expired, means the *dedup design* failed (wrong key derivation, too-short retention). This distinction points at completely different fixes.

4. **Read the actual error, grouped, not individually.** Whether from the DLQ or the logs, group failures by their last error and by job type *before* reading any single one. The histogram classifies the incident instantly: same error across many payloads is a downstream outage; same payload many times is a poison pill; scattered distinct errors is a bad producer. You've now named the failure class before spending a minute on any individual job.

5. **Only now, read one representative job end-to-end.** With the class known, pull the full keyed log for one job — across all its attempts — and reconstruct what each attempt did and which guards it hit or skipped. This is where the root cause actually lives, but you arrive here having already ruled out three-quarters of the search space, so the read is fast and targeted.

The discipline is that steps 1-4 are *classification*, and only step 5 is *diagnosis*. Engineers who invert this — diving into one job's logs immediately — waste the first fifteen minutes reading a job that turns out to be a symptom of a downstream outage they'd have seen in the metrics in ten seconds.

---

## Localizing the fault — cutting the search space

The producer and worker are different processes ([L02](./lessons/L02-queue-and-job-anatomy.md)), which gives you natural seams to bisect along:

- **Bisect the enqueue boundary.** The first cut: did the job get *enqueued* correctly, or did it *execute* wrong? Check whether the payload on the queue is well-formed and carries an id rather than a stale object. A malformed or stale payload localizes the bug to the *producer* and you never need to read worker code. A clean payload that produced a wrong result localizes it to the *worker*. This one cut halves the codebase you're searching.

- **Bisect the pipeline stages.** For a multi-step job, the keyed logs tell you the *last step that logged success*. The fault is between that step and the next expected one. If the job is properly checkpointed you can see exactly where the re-entrancy broke; if it's not, the absence of checkpoints *is* the finding — you can't bisect a job that doesn't record its progress, which is itself the bug to fix.

- **Bisect by time against a deploy.** Duplicate-effect incidents cluster around deploys, because a redeploy interrupts in-flight work and triggers re-delivery. Overlay the incident's timestamps on your deploy timeline. A tight correlation says "in-flight jobs got interrupted and re-ran" — you're looking for missing idempotency on whatever was running during the restart, not a logic bug that exists at all times.

- **Bisect flow with a targeted pause.** When you suspect a specific queue or downstream is the bottleneck, pause *that* queue and watch whether the rest of the system recovers. If it does, you've isolated the culprit to that stream without guessing. If it doesn't, the bottleneck is shared (workers, database, a common downstream) and you've eliminated the per-queue hypotheses.

- **Bisect single vs. concurrent.** If a bug only appears under load, the fault is almost certainly a *race*, not logic — a dedup check that reads-then-writes instead of inserting under a uniqueness constraint. Reproduce with two workers on the same job before you suspect the logic; concurrency is the axis to cut along.

---

## The hard bugs

**The concurrent double-run (the race).** Two workers claim variants of the same unit of work and both check "is this key done? — no" before either writes, so both do the work ([L04](./lessons/L04-idempotency-keys.md)). It's a heisenbug: it vanishes under a debugger, single-stepping, or low load, because it needs two workers interleaving in a narrow window. A staff engineer stops trying to *catch it live* and instead *reads the guard for the pattern*: if the dedup is a read-then-write rather than an atomic insert under a unique constraint (or a lock), the race is proven by inspection — no reproduction needed. You corner it in the code, not in the act. The fix is to make one writer win structurally (unique index, the loser detects the collision), and then you verify under deliberate two-worker load.

**The late duplicate past the retention window.** A job wedges for hours, its dedup key expires on schedule, then it finally re-delivers and runs clean as a "new" job, double-applying an effect ([L09](./lessons/L09-exactly-once-boundary.md)). This is a nightmare because *every mechanism worked as designed* — the guard was there, it just forgot in time. It's also rare and non-reproducible on demand. You corner it by reasoning about *windows*, not by catching it: compare the dedup retention against the maximum realistic re-delivery delay (worst timeout × max attempts, plus any manual-replay lag). If retention is shorter, the bug is latent and you've found it by arithmetic. The tell in production is a duplicate whose two effects are separated by more than the retention window — a gap no live-fire race could produce.

**The prod-only poison pill.** A job fails on exactly one real payload that never appears in test data — a specific record deleted mid-flight, a unicode edge case, a null a fixture never has ([L06](./lessons/L06-poison-pills-dead-letter.md)). It's prod-only by nature: the trigger is real-world data you can't synthesize. You corner it by *capturing the payload from the DLQ* — the dead job carries its original payload precisely so you can replay it into a local worker and reproduce deterministically. The DLQ turns an un-reproducible prod bug into a fixture. Without a DLQ that preserves the payload, this bug is nearly uncatchable; with one, it's a two-minute local repro.

**The dual-write inconsistency.** DB says paid, downstream never got the event (or vice versa), and there's no error anywhere because each half "succeeded" ([L07](./lessons/L07-retry-safe-job-design.md)). The nightmare is that it's invisible until someone notices two systems disagree, often long after. You corner it by looking for the structural pattern — a DB commit followed by a separate publish/external call with no shared transaction — rather than hunting instances, because instances are rare and silent. A reconciliation query (rows in state X that lack the corresponding event) surfaces the existing damage; the transactional outbox is the fix that makes new occurrences impossible.

**The clock/DST scheduling ghost.** A nightly job runs zero times or twice on one specific night a year because a DST transition skipped or repeated the 02:00 hour, or machine clock drift moved "every 24 hours" off "at 02:00 local" ([L08](./lessons/L08-scheduling-cron-hygiene.md)). It's a nightmare because it's un-reproducible except at a calendar boundary and produces no error — just a missing or doubled run buried in normal-looking data. You corner it by making the job *window-idempotent* (keyed to the date it's *for*, so a double-fire is a harmless no-op and a missed fire is detectable as a gap), and by reading the schedule's timezone semantics directly rather than trying to reproduce the transition.

---

## False trails

Symptoms here reliably point people at the wrong cause. Know the traps:

- **"The dashboard is green, so the pipeline is fine."** Flow metrics measure *movement*, never *correctness*. A queue draining beautifully can be running every job twice and corrupting data on each pass. Green depth is not evidence of a healthy system when the complaint is about wrong data — it's the tool lying to you.
- **"Queue depth is high — we're broken."** High depth that's *draining* is fine; the signal is oldest-job *age* and whether completions are keeping pace with arrivals. Chasing depth alone sends you scaling workers when there was never a problem, or ignoring a stalled queue whose depth happens to look modest.
- **"The DLQ is empty, so nothing's failing."** The DLQ only holds jobs that failed *loudly enough to give up*. The worst bugs — duplicate effects, dual-write splits, late duplicates — all report *success* and never touch the DLQ. An empty DLQ is silence about the dangerous class, not proof of health.
- **"It only breaks under load, so it's a capacity problem."** Load-only failures are usually *races*, not capacity. More workers makes a read-then-write dedup race *worse*, not better. The load is exposing a concurrency bug; scaling up amplifies it.
- **"The job logic is wrong."** When the payload was a stale loaded object instead of an id, the logic is correct and the *input* was a lie — the worker faithfully processed a snapshot that reality had moved past. You'll stare at correct logic for an hour if you don't check the payload first.
- **"The downstream is flaky."** A downstream that collapses right after recovering isn't necessarily flaky — your *own* retry storm with no jitter is re-flattening it the moment it stands up. The dependency looks unreliable; the amplifier is you.

---

## When to stop debugging

The senior judgment in this domain is knowing that root cause is a *luxury* and stability is the *obligation*. You stop root-causing and stabilize when the failure is actively spreading, when each minute of investigation costs more than the mitigation, or when the safe mitigation is obvious even though the cause isn't yet.

Concretely: if a poison pill or retry storm is *actively burning* — hammering a downstream, growing a backlog, corrupting data on each pass — you **pause the queue** first and diagnose after. Pausing preserves the work in place, stops the bleeding, and buys unlimited investigation time at the cost of some added latency, which is almost always the right trade. If a bad deploy is generating duplicate effects, you **roll back** first; the deploy is the amplifier and stopping it stops new damage even before you understand the exact mechanism. If a downstream is failing, you **pause the dependent queue** rather than let jobs burn their budgets into the DLQ, so recovery is a resume rather than a mass-replay.

The staff move is to **preserve evidence while you stabilize**, because mitigation often destroys the crime scene. Before you drain a queue, *snapshot the poison payloads* — copy them out of the DLQ, or export the affected job ids and their keyed logs — so that "make it stop" doesn't also erase your only reproduction. Before you roll back, *capture the queue depth, oldest-job age, and the timestamps* so you can correlate against the deploy later. Pausing is evidence-friendly (nothing is lost, everything is frozen); *deleting* is evidence-destroying, so you pause-and-snapshot rather than delete whenever you possibly can. And you write down, in the incident channel, the residual risk you're accepting by mitigating without a root cause — "paused queue X, backlog growing, will drain after we confirm the fix" — so the decision is legible and the follow-up doesn't get lost. Stabilize the system, preserve the evidence, then debug at leisure.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives
- [Concepts ladder](./concepts.md) — the mechanisms each failure mode maps back to
- [../incident-response/_index.md](../incident-response/_index.md) — the mitigate-first, preserve-evidence discipline in full
- [../resilience-failure-handling/_index.md](../resilience-failure-handling/_index.md) — retries, backpressure, and graceful degradation as design, not reaction
- [../debugging/_index.md](../debugging/_index.md) — general systematic-debugging technique this specializes
