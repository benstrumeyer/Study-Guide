# Background Jobs & Idempotency — Work That Survives Being Retried

A guided ladder from first principles to architect-level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle — a small deliverable that forces you to do the thinking rather than just read about it. Work them in order; every rung assumes the vocabulary and mechanisms of the ones below it. The spine of the whole guide is one uncomfortable fact: real queues deliver work *at least once*, so the unit of work, not the delivery channel, is where correctness has to live.

---

## Rung 1 — [Beginner] Work That Leaves the Request

**Cluster: Why some work does not belong in the request/response cycle**

A web request is a promise to answer quickly. When you do slow or fragile work inside it — transcoding an upload, emailing a receipt, calling a sluggish third-party API, fanning out a hundred notifications — you make the user wait for something they did not ask to watch, you tie up a web worker that could be serving someone else, and you bet the work on the request surviving: if the connection drops or the process restarts mid-handler, the work is simply gone. Moving that work *out* of the request changes the deal. The handler does the cheap part (validate, record intent, hand off a description of the work) and returns immediately; a separate process does the expensive part later. You trade the ability to return the result inline for responsiveness and a place to retry when things fail.

This is the synchronous-versus-asynchronous distinction made concrete. Synchronous means the caller waits for the real answer, like standing at a counter until your sandwich is made. Asynchronous means the caller is handed a ticket — "accepted, we'll handle it" — and walks away, like dropping film at a photo lab and coming back later. The asynchronous deal is strictly more resilient (the work outlives the request) and strictly less immediate (you cannot hand back the finished result on the spot). Getting clear on which work each request actually *needs* synchronously is the first judgment call.

**Handle:** Take one endpoint you know that does something slow inline (e.g., "sign up" that also sends a welcome email and provisions an account). Write a half-page note splitting it into the part that must happen *before* the response (so the user sees success or failure) and the part that can happen *after* (so it can be retried out of band). For each deferred piece, name what the user loses by not getting it synchronously and what the system gains.

---

## Rung 2 — [Beginner] Anatomy of a Queue and a Job

**Cluster: The moving parts and the lifecycle of a single job**

A background-job system has four nameable parts. The *producer* is the code that enqueues a job — usually your request handler. The *queue* is durable storage that holds pending jobs, commonly backed by Redis (as in BullMQ or Sidekiq-style systems) or by a plain database table. The *worker* is a long-running process that pulls a job off the queue and executes it. The *job* itself is not a live object — it is a small, serialized message: a job name plus its arguments. The cardinal rule of the payload follows from this: pass an *identifier*, not the loaded record, because by the time the worker runs, the record may have changed, and because the worker cannot share your memory, your open database transaction, or your request context. It is a different process, possibly on a different machine.

A single job has a lifecycle worth picturing as states: it is *enqueued* (waiting), then *picked up* by a worker and *running*, then either *completed* or *failed*. That last transition is where all the later danger lives, because "failed" and "the worker vanished before it could say either way" look identical from the queue's side. For now, walk the happy path cleanly: producer serializes a job and pushes it, the queue persists it, a worker claims it, runs it to completion, and tells the queue it is done so it can be removed.

**Handle:** Draw the lifecycle of one job as a labeled diagram or numbered list: producer → queue → worker claims → running → (completed | failed) → acknowledged/removed. Annotate each arrow with *who* performs it (producer, queue, or worker) and *where it lives* (which process). Write one sentence on why the payload carries an ID rather than the object.

---

## Rung 3 — [Novice] At-Least-Once Is the Default

**Cluster: Why duplicate runs are normal, not exceptional**

Here is the fact the rest of the guide is built on: almost every production queue gives you *at-least-once* delivery, not exactly-once. The reason is mechanical and unavoidable. A worker finishes the work, then sends an acknowledgement so the queue can delete the job. If the worker crashes, is killed during a deploy, or the network drops *after* the work is done but *before* the ack arrives, the queue has no way to distinguish "completed and lost the ack" from "never finished." Its only safe choice is to re-deliver. So the same job runs again. The ordinary causes are worth memorizing because you will see all of them: worker crash mid-job, a job timeout that triggers a requeue while the original is secretly still running, a redeploy that interrupts in-flight work, a producer that retried its own enqueue, and a blip on the acknowledgement path.

The consequence is not academic. A job that charges a card will, given enough volume and enough deploys, charge it twice. A job that sends an email will send two. A job that increments a balance will over-count. The three delivery semantics name the spectrum: *at-most-once* (the queue deletes the job before running it, so a crash loses work but never repeats it), *at-least-once* (the queue keeps the job until acked, so a crash repeats work but never loses it), and *exactly-once*, which as a *delivery* guarantee across a network is a myth. Almost everyone runs at-least-once on purpose, because losing work silently is usually worse than doing it twice — *provided* you designed the work to tolerate twice.

**Handle:** For three real jobs in a system you know (pick ones with different effects — e.g., "send password-reset email," "post to an audit log," "apply a coupon to an order"), write down: what goes wrong if this job runs twice, and rank the three by blast radius. Then list every concrete way a second run could be triggered for the worst one.

---

## Rung 4 — [Novice] Idempotency: A Write Safe to Repeat

**Cluster: The real defense — make the work survive a repeat, don't try to prevent it**

Once you accept that retries and duplicates are inevitable, the defense becomes obvious: instead of preventing the second run, make it harmless. An *idempotent* operation produces the same end state whether it runs once or five times. Some operations are naturally idempotent — setting a field to a fixed value, an upsert keyed by ID, deleting a specific row — because applying them again changes nothing. Others are inherently not: incrementing a counter, appending to a list, sending a message, charging a card. For those, you add idempotency from the outside. You name the unit of work with an *idempotency key* — a stable identifier derived from the inputs (an order ID, a `request_id`, a hash of the meaningful arguments) — and you record that key in durable storage *as part of applying the effect*. On a repeat, you see the key already present and turn the second attempt into a no-op that returns the first result.

The subtlety that bites people is the race. If you implement the check as "read: is this key done yet? — no — then do the work and write the key," two workers running the same job concurrently can both read "not done" before either writes, and both do the work. The dedup record must be created under a *uniqueness constraint* (a unique index that makes the second insert fail) or behind a lock, so that exactly one writer wins and the loser detects the collision. Idempotency is therefore not just "remember what you did" — it is "remember it atomically, in a way concurrent attempts cannot both miss."

**Handle:** Take one non-idempotent job and make it idempotent on paper. Specify: the idempotency key and how it is derived, the storage that records it, and the exact ordering and atomicity (e.g., "insert into a `processed_jobs` table with a unique constraint on the key inside the same transaction as the effect; on duplicate-key, treat as already done"). Then describe the concurrent-double-run scenario and show how your design makes one of the two attempts lose cleanly.

---

## Rung 5 — [Intermediate] Retries, Backoff, and the Retry Budget

**Cluster: Designing failure handling instead of inheriting a default**

A retry policy is a design decision, not a checkbox. The first cut is classification: *transient* failures (a timeout, a 503, a database deadlock, a rate-limit response) are worth retrying because the next attempt might succeed; *permanent* failures (a validation error, a 400, a referenced record that no longer exists) will never succeed no matter how many times you try, so retrying just wastes attempts and delays the inevitable. Mature jobs fail fast on permanent errors and reserve retries for transient ones. The second cut is *spacing*. Retrying immediately and repeatedly hammers a dependency that is already struggling, so you use *exponential backoff* — each retry waits longer than the last (one second, then two, then four) — to give the downstream room to recover. The third cut is *jitter*: randomize each delay, because a thousand jobs that all failed at the same instant will otherwise all retry at the same instant, a *thundering herd* that re-flattens the dependency the moment it stands up.

The fourth cut is the *retry budget*: a hard ceiling on attempts and/or total elapsed time. Without it, a job that can never succeed retries forever, and one bad job becomes a permanent tax on your workers and your bill. And the whole policy is entangled with the previous rung: retrying a non-idempotent job is how you turn one failure into many duplicate effects, so a sane retry policy *requires* idempotent work. Finally, the job's *timeout* — how long one run may take before the queue presumes it dead and re-delivers it — interacts with retries: set it too short and you re-deliver work that is still running; too long and a wedged job sits undetected.

**Handle:** Write a retry policy for one job as a short spec: the list of error types you classify as transient (retry) vs. permanent (fail fast), the backoff schedule with jitter, the maximum attempts and/or total time budget, the per-run timeout, and one sentence stating why this policy is only safe because the job is idempotent (cross-reference your Rung 4 design).

---

## Rung 6 — [Intermediate] Poison Pills and the Dead-Letter Queue

**Cluster: Containing the job that will never succeed**

Some jobs are not transiently failing — they are *poison*: a malformed payload that throws on parse, a record that was deleted out from under the job, a downstream that is permanently rejecting, a code bug that crashes on one specific input. A poison pill exposes two failure modes. Left unbounded, it retries forever, burning workers and money to no effect. Worse, in a strictly ordered or single-file queue it can sit at the front and block everything behind it — *head-of-line blocking* — so one bad message stalls a whole stream of good ones. The retry budget from the previous rung is what stops the infinite-retry mode; the *dead-letter queue* (DLQ) is what stops the blocking mode. When a job exhausts its budget, instead of vanishing or looping, it is moved to the DLQ — a separate holding pen off the hot path — so the rest of the queue keeps flowing while the poison waits for a human.

The mistake is treating the DLQ as a graveyard you never visit. It is an *operational surface*. It must be monitored (a growing DLQ is a signal something is broken), alertable (a threshold that pages someone before customers feel it), inspectable (you can read why each job died), and *replayable* (once you fix the bug or the downstream recovers, you can re-enqueue the dead jobs). The triage loop is concrete: read the failure, classify it — bad data, downstream outage, or code bug — and decide whether to discard it, fix-and-replay it, or repair the data and replay. A DLQ without monitoring is just a slower way to lose work.

**Handle:** Design the dead-letter handling for one queue. Specify: the condition that moves a job to the DLQ (budget exhausted), what metadata the dead job carries (original payload, last error, attempt count), the alert (metric + threshold that pages), and the replay procedure (how a fixed job gets safely re-enqueued — and why replaying is only safe because the job is idempotent). Write the three-way triage decision (drop / fix-and-replay / repair-data-and-replay) as a checklist.

---

## Rung 7 — [Advanced] Designing Jobs So a Retry Can't Corrupt Data

**Cluster: Partial failure as the normal case; the dual-write problem and the outbox**

Now the discipline scales from one write to a multi-step job, where the danger is *partial failure*: the worker dies between steps and the whole job re-runs from the top. Take a job that charges a card, marks an order paid, sends a receipt, and decrements inventory. If it crashes after charging but before marking paid, a blind re-run charges the card again. The fix is to make every step either naturally idempotent or guarded by a recorded checkpoint, so a re-run *resumes* rather than *repeats*: the second run sees "card already charged for this order" (an idempotency key on the charge), skips it, and continues. You order steps so the most expensive or least-reversible effect is last and most carefully guarded, and you push every non-idempotent side effect behind a key. A job built this way is *re-entrant*: safe to start over from the beginning at any time.

The sharpest version of partial failure is the *dual-write problem*. Writing to your database and *then* publishing a message (or calling an external API) is two operations with no shared transaction, so a crash in between leaves them inconsistent — the order is paid in your DB but the "send receipt" event was never published, or vice versa. You cannot make a database commit and a network publish atomic. The *transactional outbox* sidesteps this: in the same database transaction that changes your state, you also insert a row describing the side effect into an `outbox` table. The transaction commits both or neither. A separate relay process then reads the outbox and publishes each event at-least-once (marking it sent, idempotently). State change and event emission are now crash-safe because they share one commit.

**Handle:** Take one multi-step job and rewrite it to be re-entrant. List the steps in order, mark each as naturally-idempotent or guarded-by-key (and give the key), and identify the single crash point that would be worst, showing how a re-run survives it. Then identify one place the job does a dual write (DB change + publish/external call) and redesign it with a transactional outbox: what goes in the outbox row, what commits together, and how the relay publishes idempotently.

---

## Rung 8 — [Advanced] Scheduling and Cron Hygiene

**Cluster: Periodic work under failure, overlap, and clock hazards**

Scheduled and recurring jobs add a second axis of failure on top of everything so far: *time*. A naive cron that fires a job every five minutes will, if a run takes longer than five minutes, start the next run before the previous one finishes — they *overlap*, and now two copies of a "nightly rollup" race each other. You prevent overlap with a lease or *distributed lock* so only one instance runs at a time — but the lock must *expire*, or a worker that crashes while holding it blocks the job forever. You also have to decide what happens to *missed ticks*: if the scheduler was down when the job should have fired, do you skip it, run it once on recovery, or backfill every interval you missed? There is no universally right answer — there is only the answer your job is *designed* to be safe under, which is why scheduled jobs should be idempotent on their *time window* (a daily rollup keyed by date can run twice for the same date with no double-count).

The clock itself is treacherous. Machine clocks drift; "every 24 hours" and "at 02:00 local time" are different things; and daylight-saving transitions either skip an hour or run it twice, so a 02:30 job can fire zero times or two times on the wrong night. The hygiene rule that absorbs most of this: separate *scheduling* from *work*. The scheduler tick should be cheap and do one thing — *enqueue* a job — rather than performing heavy work inline. That way the schedule is just a producer feeding the same durable queue, retry, idempotency, and DLQ machinery you already built, and a slow or failing job never wedges the scheduler.

**Handle:** Design one recurring job's scheduling. Specify: the lock/lease that prevents overlap and its expiry (so a crash can't block forever), the explicit missed-tick policy (skip / run-once / backfill) and why it's safe given the job's window-idempotency, the time-window key that makes a double-fire harmless, and the split between the scheduler tick (enqueue only) and the worker (do the work). Note one clock hazard (drift or DST) and how your design tolerates it.

---

## Rung 9 — [Expert] The Exactly-Once Boundary

**Cluster: What "exactly-once" can and cannot mean — and where the guarantee stops**

This rung is about precision: being the person who stops a team from chasing a guarantee that does not exist while still delivering the one that does. Exactly-once *delivery* over an unreliable network is provably impossible — it is the Two Generals problem: the sender can never be certain its message (or its acknowledgement) arrived, so it must either risk losing it or risk repeating it. What *is* achievable is exactly-once *effect*, often called *effectively-once*: combine at-least-once delivery (never lose work) with idempotent processing (a repeat is harmless) and a *deduplication* store (recognize and drop the repeat). The delivery still happens one-or-more times; the *effect* lands once. Naming this distinction correctly is half the skill, because "exactly-once" claims from a message broker are almost always scoped to a closed loop — a single broker's read-process-write transaction, for example — and that guarantee evaporates the instant a side effect (an email, a charge, a call to another service) leaves the closed system.

Designing the dedup layer is the other half. You choose the key (derived from stable inputs), the store (a unique index, a Redis `SETNX`, a dedicated dedup table), and — the part people forget — the *retention window*: how long you remember each key. Remember forever and the store grows without bound; expire too soon and a genuinely late duplicate (a job that was stuck for hours and finally re-delivered) arrives after its key has expired and slips through as a fresh run. You size that window against your maximum realistic re-delivery delay and your storage budget. And you stay honest about boundaries: idempotency you own ends at *your* edge, so an external API call needs *the provider's* idempotency mechanism (many payment and messaging APIs accept an idempotency key header — use it), and any consumer downstream of you must run its own dedup, because your at-least-once *output* is their at-least-once *input*.

**Handle:** Write a one-page "effectively-once" design for one critical effect. State plainly why exactly-once delivery is impossible here, then specify the three ingredients: at-least-once source, idempotent processing (cross-reference Rung 4/7), and the dedup store with its key, backing store, and retention window — including what happens to a duplicate that arrives *after* the window expires. Finally, mark every point where the effect crosses a system boundary (external API, downstream consumer) and name whose idempotency/dedup mechanism covers each crossing.

---

## Rung 10 — [Master] Designing and Defending the Whole Pipeline

**Cluster: Synthesis — composing the system and defending its failure behavior**

The final rung is not a new mechanism; it is composition. You assemble queue, workers, retries with backoff and jitter, idempotency keys, dead-letter handling, scheduling hygiene, the outbox, and the dedup layer into one asynchronous system whose behavior under every failure you can defend at a whiteboard. That starts with substrate choice on the merits: a Redis-backed queue (fast, simple, at-least-once, modest durability), a database-backed queue (transactional with your data, easy outbox, lower throughput), a managed broker, or a log-based system each trade durability, ordering, throughput, and operational burden differently — and the right one is the one whose guarantees match your needs *and* that your team can actually operate. Then you design for *observability*, because a backlog is invisible until measured: queue depth, oldest-job age, processing latency, retry rate, and DLQ growth are first-class signals, and "eventually" needs an SLO — a stated bound on how long a job may sit before it is a problem — backed by an alert. You also design *backpressure*: bounded concurrency and queues so a traffic spike or a slow downstream degrades gracefully instead of growing memory without limit or melting the dependency.

What separates the master is the ability to narrate the failure modes and show, for each, exactly which mechanism contains it: crash-before-ack → at-least-once re-delivery; duplicate run → idempotency key; transient downstream failure → backoff with jitter inside a retry budget; permanent failure → fail-fast then DLQ; poison pill → DLQ with monitoring and replay; multi-step partial failure → re-entrant steps and checkpoints; dual write → transactional outbox; overlapping cron → expiring distributed lock; missed tick → an explicit, window-idempotent policy; late duplicate → dedup store sized to its retention window. And the senior judgment is knowing what you *chose not to defend* — the residual risks you accepted on purpose — and being able to say so plainly, with the trigger that would make you revisit each one.

**Handle:** Produce an end-to-end design dossier for one non-trivial asynchronous pipeline of your choosing. It contains: the substrate choice with its justification; the per-job specs for retries, idempotency, and DLQ; the scheduling design for any recurring work; the outbox for any state-change-plus-emit step; the dedup/effectively-once design for critical effects; an observability section (the signals you'd dashboard and the SLO + alerts for "eventually"); a failure-mode table mapping each failure to the mechanism that contains it; and a short written defense — the accepted residual risks and the trigger that would force a revisit of each — that you could present to a skeptical principal engineer.
