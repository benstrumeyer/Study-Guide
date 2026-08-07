# Background Jobs & Idempotency — Work That Survives Being Retried

Background job systems let an application defer slow or fragile work out of the request/response cycle so it can be retried, scaled, and made durable. The catch — the one fact this whole lesson orbits — is that real queues deliver work *at least once*, never exactly once. So the discipline isn't "prevent duplicates," it's "design work that survives being run twice." By the end of Level 10 you'll be able to design, defend, and narrate the failure behavior of a complete asynchronous pipeline: substrate choice, retries, idempotency, dead-lettering, scheduling, the outbox pattern, and the precise boundary of what "exactly-once" can mean.

The levels build strictly on each other. Levels 1–2 establish the vocabulary (why defer work, what a queue/job/worker actually are). Level 3 delivers the load-bearing fact: at-least-once is the default. Level 4 gives you the core defense (idempotency). Levels 5–6 build failure handling around it (retries, dead-letter queues). Level 7 scales the discipline to multi-step jobs and the dual-write problem. Level 8 adds time as a failure axis. Level 9 gives you the precise vocabulary for what "exactly-once" can and cannot mean. Level 10 is composition — assembling everything into one defensible system.

**How to use this lesson**: Read it top to bottom once for the throughline, then use it as a reference during voice Q&A — ask to go deeper on any level's concept, or to walk through the worked "Handle" exercises aloud. Every technical term is in the Glossary at the end if you need a quick refresher mid-conversation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Recognize which work belongs in the request/response cycle vs. deferred to a background job |
| 2 | Beginner | Name the four parts of a job system (producer, queue, worker, job) and trace a job's lifecycle |
| 3 | Novice | Explain why at-least-once delivery is the default and enumerate the ordinary causes of duplicate runs |
| 4 | Novice | Make a write idempotent — safe to repeat — using an atomically-recorded idempotency key |
| 5 | Intermediate | Design a deliberate retry policy: transient vs. permanent classification, backoff, jitter, budget, timeout |
| 6 | Intermediate | Contain poison-pill jobs with a monitored, replayable dead-letter queue and a triage workflow |
| 7 | Advanced | Design multi-step jobs to be re-entrant, and solve the dual-write problem with a transactional outbox |
| 8 | Advanced | Run scheduled/cron jobs safely under overlap, missed ticks, and clock hazards |
| 9 | Expert | State precisely what "exactly-once" can and cannot mean; design the effectively-once dedup layer |
| 10 | Master | Compose every mechanism into one pipeline and defend its failure behavior, including accepted residual risk |

---

## Level 1 — Work That Leaves the Request

**Capability:** Recognize which work belongs in the request/response cycle vs. deferred to a background job.

**Concepts in this level's cluster:** the cost of inline work (latency, tied-up web workers, fragile in-process work); synchronous vs. asynchronous as a spectrum; the "does the user need this to proceed, and would a false answer cause harm" test; `202 Accepted` as a first-class semantic; fire-and-forget as a false solution.

### Teaching

A web request is a promise to answer quickly. Doing slow or fragile work inside it — sending an email, transcoding a video, calling a sluggish third party — costs you in three concrete ways. First, **latency**: the user watches a spinner for however long that work takes. Second, **worker capacity**: your web server has a finite pool of workers, and a request that takes 800ms instead of 50ms means your server handles roughly sixteen times fewer requests per second — the slow work of one caller degrades the experience of everyone else waiting for a worker. Third, **durability**: a request has a lifecycle that starts and ends; if the process restarts or the connection drops mid-handler, any work in flight is simply gone, with no mechanism to resume.

This is the **synchronous vs. asynchronous** distinction, and it's better understood as a spectrum than a binary. Synchronous means the caller waits for the real answer — standing at a counter until the sandwich is made. Asynchronous means the caller is handed a ticket ("accepted, we'll handle it") and walks away, like checking a coat. Nearly every real endpoint is a mixture: some steps must complete before you can honestly respond, others can happen after. The test for which is which: **does the user need this result to proceed, and would giving them a false answer cause real harm?** Validation, authentication, and payment authorization must stay synchronous — the user is watching, and a false "success" produces real damage (an account that doesn't exist, an order confirmed after a payment that failed). Sending a confirmation email, updating a denormalized count, or running a background spam filter can be deferred — the user doesn't need those results to proceed, and a short delay does no harm.

HTTP has a status code for exactly this situation: `202 Accepted`. It's not a hack, it's first-class protocol semantics: "I have received your request, I have not told you it's done, I have committed to doing it." A `200` says "here's the result"; a `202` says "here's a ticket." Systems that respond `200` when they mean `202` are lying — if the deferred work later fails, the user was misinformed.

The crucial pitfall here is confusing "deferred" with "fire-and-forget." A raw thread, a `setTimeout`, a `process.nextTick` spun up inside the request handler is not a background job system — it's a gamble. If the process restarts, that work vanishes silently, with no retry, no record, no alert. Real deferred work requires **durability**: the job must be written to persistent storage (a queue) before the request returns, so a crash doesn't lose it. A second common mistake is leaking request context into deferred work — the job should carry only serializable, stable identifiers, because the request's database transaction, session, and in-memory state will all be gone by the time a separate worker process picks the job up.

**Prove it:** Take one endpoint you know that does something slow inline. Write a half-page note splitting it into the part that must happen before the response (so the user sees success or failure) and the part that can happen after (so it can be retried out of band). For each deferred piece, name what the user loses by not getting it synchronously and what the system gains.

---

## Level 2 — Anatomy of a Queue and a Job

**Capability:** Name the four parts of a job system (producer, queue, worker, job) and trace a job's lifecycle.

**Concepts in this level's cluster:** producer, queue, worker, job as the four moving parts; the payload rule (pass an ID, not the loaded record); small serializable payloads; the job lifecycle states (enqueued → running → completed/failed); the visibility timeout and its foreshadowing of at-least-once behavior.

### Teaching

Every background-job system, regardless of vendor, is built from four parts. The **producer** is the code that enqueues a job — almost always a request handler. It does very little: constructs a job name and arguments, hands them to the queue, and moves on without waiting. The **queue** is durable storage holding pending jobs between enqueue and pickup — commonly Redis (BullMQ, Sidekiq) or a database table, sometimes a managed broker. "Durable" is the key word: a queue that holds jobs only in memory is not a queue, it's fire-and-forget. The queue doesn't run your code; it only answers two questions — is a job available, and did a worker signal it finished? The **worker** is a long-running process, separate from the producer, whose whole job is to pull work off the queue and execute it — with no access to the producer's memory, open transactions, or request context, because it may be a different process on a different machine. The **job** itself is not a live object — it's a serialized description: a name plus arguments, reconstructable from cold storage by any worker at any time.

The cardinal rule of the payload: **carry an identifier, not the loaded record.** By the time a worker runs — maybe milliseconds later, maybe minutes if the queue has depth — the database row may have changed or been deleted. Pass `{userId: 48291}`, and the worker fetches the current, authoritative state at execution time. There's a sharper reason too: the worker cannot share the producer's open database transaction. If a request handler enqueues a job inside a transaction that hasn't committed yet, an eager worker may fetch by ID and find nothing — the row doesn't exist yet from the worker's perspective. The fix is to enqueue after the transaction commits (or use the outbox pattern from Level 7). Payloads should also stay small: a handful of IDs and primitive values, not fat blobs of data that bloat the queue and go stale the moment they're written.

A job moves through a small number of **lifecycle states**: **enqueued** (persisted, waiting for a worker), **running** (a worker has claimed it — and in most systems, claimed jobs are hidden from other workers for a bounded window called the **visibility timeout**, so nobody else picks up the same job while it's in flight), then **completed** (the worker sent an acknowledgement, or "ack," and the queue can delete the job) or **failed** (the handler threw, or the visibility timeout expired with no ack).

Here's the foreshadowing that the rest of the guide is built on: from the queue's perspective, "the worker crashed before acking" and "the worker finished but the ack never arrived" look *identical*. Both cause the job to become visible again and get redelivered. This means any real job can run more than once — not as an edge case, but as designed, expected behavior. That single mechanical fact is the subject of Level 3.

**Prove it:** Draw the lifecycle of one job as a labeled diagram: producer → queue → worker claims → running → (completed | failed) → acknowledged/removed. Annotate each arrow with *who* performs it and *where it lives*. Write one sentence on why the payload carries an ID rather than the object.

---

## Level 3 — At-Least-Once Is the Default

**Capability:** Explain why at-least-once delivery is the default and enumerate the ordinary causes of duplicate runs.

**Concepts in this level's cluster:** the ack gap; the Two Generals problem; ordinary causes of re-delivery (crash, visibility-timeout expiry while still running, redeploy, producer retry, ack-path blip, manual replay); the three delivery semantics (at-most-once, at-least-once, the myth of exactly-once); why teams choose at-least-once on purpose (noisy duplicate vs. silent drop).

### Teaching

Picture the timeline of a single job execution as three acts: the worker **claims** the job (the queue marks it in-flight), the worker does the **work**, and the worker sends an **ack**. The **ack gap** is the interval between finishing the work and the queue actually recording that ack — and it isn't instantaneous. It involves serialization, a network round trip, persistence on the queue's side. A crash or network blip anywhere in that gap is invisible to the queue: it cannot distinguish "worker never started" from "worker finished but the ack got lost." Both look like silence. The only safe response to that ambiguity is to **re-deliver** — better a duplicate than a silent loss. This is not a design flaw; it is the honest, mechanical consequence of the **Two Generals problem**, the classic distributed-systems result that two parties cannot achieve guaranteed agreement over an unreliable channel. No finite handshake protocol can give both sides certainty at the same time.

The ordinary causes of a second run are not exotic — they're the background noise of a normally operating system: a **worker crash or OOM kill** after work completes but before the ack lands; the **visibility timeout expiring while the original worker is still alive** (a job just took longer than the configured window, so the queue redelivers to a second worker while the first is still mid-flight — the "silent double-runner," dangerous because neither worker errors); a **rolling redeploy** that interrupts an in-flight job; a **producer retrying its own enqueue** call after what looked like a failure (this is a *producer-side* duplicate, distinct from consumer re-delivery, but the effect is the same — the job runs twice); an **ack-path blip**; or a **manual re-enqueue/replay** by an operator. None of these require rare, simultaneous hardware failures — they are Tuesday.

The three **delivery semantics** sit on a spectrum. **At-most-once** acks before doing the work — a crash silently drops the job, never repeats it, appropriate only for genuinely disposable work. **At-least-once** acks after the work — a crash causes re-delivery, never silent loss. **Exactly-once delivery** is a myth over an unreliable network; it would require an atomic, uninterruptible "delete the job and confirm the work" operation that the same impossibility result rules out. Vendors who claim it are almost always scoping the guarantee to a closed loop.

Almost every production queue defaults to at-least-once, and teams choose it *on purpose*, because the failure modes aren't symmetric: a duplicate is usually a **noisy** signal — a unique-constraint violation, a visible anomaly you can investigate — while a silent drop leaves **no trace at all**, discovered weeks later when a customer complains that something never happened. Most teams would rather deal with a detectable duplicate than an invisible loss — provided (and this is the whole point of the rest of the guide) the job is designed to tolerate being run twice.

**Prove it:** For three real jobs with different effects, write down what breaks if each runs twice, rank them by blast radius, then list every concrete trigger that could cause a second run of the worst one.

---

## Level 4 — Idempotency: A Write Safe to Repeat

**Capability:** Make a write idempotent — safe to repeat — using an atomically-recorded idempotency key.

**Concepts in this level's cluster:** idempotency defined on effect, not return value; naturally idempotent operations (set-to-fixed-value, upsert, delete-by-ID) vs. ones that aren't (increment, append, send, charge); deriving a good idempotency key; recording the key as *part of* the effect, not before or after; the read-check-then-write race and why a uniqueness constraint resolves it; returning the prior result as a no-op.

### Teaching

Once you accept that duplicates are inevitable, the defense is obvious: stop trying to prevent the second run and make it harmless instead. An operation is **idempotent** if `f(f(x)) = f(x)` — running it multiple times leaves the *state of the world* exactly where running it once would. Note the emphasis on effect, not return value: a job is idempotent if the user ends up with exactly one welcome email, no matter how many times the job runs.

Some operations are **naturally idempotent**: setting a field to a fixed value, an **upsert** keyed by ID, a delete by ID — because their definition already encodes "what the state should be," not "how far to move it by a delta." Others are **not naturally idempotent**: incrementing a counter, appending to a list, sending a message, charging a card — because they move the world by a relative amount or trigger an irreversible external effect. These need machinery layered on top: an **idempotency key** — a stable identifier naming one logical unit of work, derived from the *business identity* of the request (an order ID, a caller-supplied `request_id`, a hash of meaningful inputs) — never from anything generated fresh at execution time like a timestamp or a per-attempt random UUID (a UUID generated once at enqueue time and carried in the payload is fine; one generated inside the job body on each execution is not, because it won't match between attempts).

The most important and most-often-violated principle: **the key must be recorded as part of applying the effect, not as a separate step before or after it.** The naive pattern — check if the key exists, if not do the work, then write the key — has a fatal race: two concurrent workers can both read "not found" before either writes, and both proceed. This is a classic **read-check-then-write race condition**, and it cannot be fixed by reading "more carefully." The fix is a **uniqueness constraint**: the key insertion happens inside the same transaction as the effect (or via an atomic primitive like Redis `SETNX`), so the database's constraint enforcement — not application logic — resolves the race. Exactly one insert succeeds; the other fails with a constraint violation and is treated as "already done," not as an error — it should return the stored prior result and ack cleanly, not raise an exception (which would trigger a retry loop against a record that will never clear).

For database effects, this atomicity is straightforward: `BEGIN; do the work; INSERT key ON CONFLICT DO NOTHING; COMMIT`. For external side effects (an API call, an email) true atomicity isn't available — you can't wrap an HTTP call in a database transaction. The best you can do is record the key as "pending" before firing the effect, accept the residual risk of a crash between record and fire, and lean on the provider's own idempotency-key mechanism where one exists. This crack — external effects can't share your transaction — is the exact problem Level 9 addresses head-on.

**Prove it:** Take one non-idempotent job and make it idempotent on paper: the idempotency key and its derivation, the storage that records it, the exact ordering/atomicity, and a walkthrough of the concurrent double-run showing how one attempt loses cleanly.

---

## Level 5 — Retries, Backoff, and the Retry Budget

**Capability:** Design a deliberate retry policy: transient vs. permanent classification, backoff, jitter, budget, timeout.

**Concepts in this level's cluster:** transient vs. permanent failure classification and fail-fast; exponential backoff; jitter and the thundering herd; the retry budget (max attempts and/or max elapsed time); job timeout and its interaction with retries and re-delivery; why the whole policy presupposes idempotency.

### Teaching

A retry policy is a design decision, not a library default. The first cut is classification. A **transient failure** — a timeout, a 503, a database deadlock, a rate-limit 429 — carries the implicit message "not right now, try again shortly," and retrying is correct. A **permanent failure** — a 400, a validation error, a record that was deleted, a definitive payment decline — will never succeed no matter how many times you try; retrying it is pure waste that burns your budget and delays the job reaching a human. The discipline is to **fail fast** on permanent errors and reserve retries for transient ones. A rough HTTP heuristic: 5xx is usually transient, 4xx is usually permanent, with exceptions (429 is a transient 4xx) — but build your classification from the real behavior of each dependency, not the status-code range alone.

Once you know a failure is transient, **exponential backoff** spaces out the retries: 1s, 2s, 4s, 8s… — because retrying immediately just adds load to an already-struggling dependency, while a growing gap gives it room to recover. But backoff alone creates a new problem if many jobs fail together: without randomization, they all retry at the same instant, a **thundering herd** that re-flattens the dependency the moment it stands back up. **Jitter** — randomizing each delay, e.g., "full jitter" (uniform random between 0 and the computed delay) — scatters the retries across the recovery window instead.

None of this works without a **retry budget** — a hard ceiling on max attempts and/or max elapsed time. Without one, a job that can never succeed retries forever, becoming a permanent tax on workers and money, with no observable signal that anything is wrong. The budget is what converts an invisible problem into an explicit one: once exhausted, the job moves to the dead-letter queue (Level 6).

The **job timeout** (sometimes called the visibility timeout) — how long a single run may take before the queue presumes the worker dead and redelivers — interacts dangerously with retries. Too short, and you redeliver work that's still legitimately running, producing a silent double-run. Too long, and a genuinely wedged worker holds the job for an unreasonable time before anyone notices. The practical rule: set the timeout to roughly the P99 observed execution time plus a 50–100% safety margin, and make sure it's shorter than the retry budget's total elapsed-time ceiling.

The whole apparatus rests on one assumption that must be stated explicitly: **retrying a job is only safe because the job is idempotent.** Every retry-budget number you pick implicitly assumes a second (or fifth) run is harmless. If it isn't, the correct fix is to make the job idempotent first (Level 4), not to tune retry knobs and hope. There's a subtler wrinkle too: a ten-step job that fails on step seven has already run steps one through six — if a retry re-runs the whole job from scratch and those early steps aren't idempotent, the retry itself corrupts data. This is exactly the problem Level 7 solves with re-entrant, checkpointed job design.

**Prove it:** Write a retry policy spec for one job: the error-classification table, the backoff schedule with jitter, the max attempts and/or time budget, the per-run timeout, and one sentence stating why the policy is only safe because the job is idempotent.

---

## Level 6 — Poison Pills and the Dead-Letter Queue

**Capability:** Contain poison-pill jobs with a monitored, replayable dead-letter queue and a triage workflow.

**Concepts in this level's cluster:** the poison pill and its four common shapes; head-of-line blocking vs. unbounded retry as the two uncontained failure modes; the DLQ as an operational surface (inspectable, monitorable, alertable, replayable — not a graveyard); the triage loop (bad data / resolved outage / worker bug); why replay is only safe because the job is idempotent.

### Teaching

Some jobs are not transiently failing — they're **poison**: a job that will never succeed no matter how many times it's retried. The four common shapes: a **malformed payload** that throws on parse every time; a **deleted or invalid record** the job depends on that will never come back; a **permanently-rejecting downstream** (an HTTP 400/422, "I understand your request and it's wrong," as opposed to a 503 that means "try later"); and a **bug on a specific input** — code that's fine 99.9% of the time but crashes reliably on this one payload.

Left uncontained, a poison pill produces one of two failure modes depending on the queue's ordering model. In an unordered queue: **unbounded retry** — the job cycles claim/fail/backoff/redeliver forever, wasting workers and money with no observable signal that anything's wrong. In an ordered or entity-scoped queue (where job N+1 can't be processed until job N is acked): **head-of-line blocking** — the poison pill sits at the front and stalls every job behind it, so an entire stream goes silent even though only one message is bad.

The **retry budget** from Level 5 stops the first failure mode; the **dead-letter queue (DLQ)** stops the second. Once a job exhausts its budget, instead of vanishing or looping, it moves to a separate holding pen off the hot path — quarantined, so the main queue keeps flowing. But the critical, most-often-missed ingredient: **the DLQ must be watched.** Think of it as an inbox, not a morgue. It needs four properties: **inspectability** (you can read the original payload and the failure reason, not just "an error occurred"); **monitorability** (a metric on depth and, more importantly, rate of growth — ten stable dead-letter jobs is fine, ten in five minutes is an active incident); **alertability** (a threshold that pages someone while the problem is still small and diagnosable, not after it's a hundred thousand items deep); and **replayability** (a tested path to re-enqueue a fixed job onto the main queue).

The **triage loop**, applied to every job that lands in the DLQ: read the failure and its metadata (payload, error, attempt count, timestamps), then classify the root cause into one of three buckets — **bad data** (drop the job if irrelevant, or repair the data and replay), **resolved downstream outage** (replay directly, no code change needed — the cleanest case), or **bug in the worker** (fix the bug, deploy, confirm it's live, *then* replay — never replay before fixing, or you'll watch the same jobs march straight back into the DLQ).

The thread that ties this back to Level 4: **replay is only safe because the job is idempotent.** Re-enqueuing a dead-lettered job means re-running work that may have partially executed before it died. If the job isn't idempotent, replay corrupts data exactly the way an uncontrolled retry would — a duplicate charge, a duplicate email, a double inventory decrement.

**Prove it:** Design the dead-letter handling for one queue: the move-to-DLQ condition, the metadata a dead job carries, the alert (metric + threshold), the replay procedure, and the three-way triage checklist (drop / fix-and-replay / repair-data-and-replay).

---

## Level 7 — Designing Jobs So a Retry Can't Corrupt Data

**Capability:** Design multi-step jobs to be re-entrant, and solve the dual-write problem with a transactional outbox.

**Concepts in this level's cluster:** partial failure as the normal case; re-entrancy via natural idempotency and guarded checkpoints; ordering steps so the riskiest/most-irreversible effect is last; the dual-write problem; why a commit and a network publish cannot be made atomic; the transactional outbox and its relay.

### Teaching

The mental model most developers carry — a job starts, runs every step, finishes — is only one of many outcomes, and in a production system running at volume it isn't even the most common one over time. Workers get killed mid-deploy, machines get preempted, downstreams time out, visibility timeouts expire while a worker is still mid-flight. Every one of these causes the queue to redeliver the job, and it **restarts from the top** — if you were on step four of five when you died, steps one through three run again. **Partial failure is the normal case, not the exception**, and job design has to assume it from the first line.

A job is **re-entrant** when starting it over from the beginning, at any point, is safe. Two mechanisms give you this. **Natural idempotency** (Level 4) needs no extra machinery: a status update to a fixed value, an upsert, a delete-by-ID can run any number of times harmlessly. **Guarded checkpoints** cover everything else: before executing a non-idempotent step, check whether a completion record for it already exists; if so, skip; if not, execute the step *and* write the completion record in the same atomic operation. The check-and-record must be atomic — commit "this step happened" at the same moment you commit the step's effect, or a crash between the two leaves the step done with no evidence, and the next run re-executes it. A practical checkpoint key: `{job_logical_id}:{step_name}` (using the job's stable logical identity, not a fresh per-execution ID).

Within a re-entrant job, **ordering matters**: put cheap, reversible, naturally-idempotent steps (reads, validation) first, and expensive or irreversible effects (external API calls, charges, publishes) last, each guarded by its own idempotency key. The reasoning: a crash re-runs everything from the top, so the steps most likely to be re-executed are the early ones — make those cheap. Putting the dangerous step last also minimizes the blast radius of the worst case: if you do end up calling an external service twice, at least all of your own internal state has already committed consistently.

The sharpest version of partial failure is the **dual-write problem**: writing to your database and then separately publishing a message (or calling an external API) as two non-atomic operations. A crash between them leaves the two permanently out of sync — your database says "shipped" but nobody downstream ever heard about it, or vice versa. There is no ordering trick that fixes this, because a database commit and a network publish are fundamentally different kinds of operations that cannot be made to succeed or fail together — not without heavyweight, rarely-used distributed-transaction machinery.

The escape is the **transactional outbox**: instead of publishing directly, your business logic inserts a row describing the intended side effect into an `outbox` table, in the *same database transaction* as the state change it corresponds to. Both commit together or neither does — because now both are local database operations, genuinely atomic. A separate process, the **relay**, polls the outbox for unsent rows, publishes each one, and marks it sent with a conditional update (`WHERE sent_at IS NULL`) so a crash mid-relay just causes a harmless re-publish rather than a double-mark. This makes the publish **at-least-once** — which means, just like everywhere else in this guide, the *consumer* of those events must be idempotent on its own. The outbox solves the dual-write inconsistency; it does not make the downstream delivery exactly-once.

**Prove it:** Rewrite one multi-step job to be re-entrant: list steps, mark each idempotent-or-guarded with its key, show the worst crash point surviving a re-run. Then redesign one dual-write with a transactional outbox: the outbox row's contents, what commits together, and how the relay publishes idempotently.

---

## Level 8 — Scheduling and Cron Hygiene

**Capability:** Run scheduled/cron jobs safely under overlap, missed ticks, and clock hazards.

**Concepts in this level's cluster:** overlap and the expiring distributed lock; missed-tick policy (skip / run-once / backfill); window-idempotency; clock drift, "every 24h" vs. "at 02:00 local," and DST hazards; separating scheduling (enqueue-only) from work.

### Teaching

Periodic jobs add a new failure axis on top of everything so far: **time**. A naive cron firing every five minutes will, if a run takes longer than five minutes, start the next tick before the first finishes — an **overlap**, with two copies racing on the same data. This isn't fixed by idempotency of sequential re-runs; two *concurrent* copies are interleaving reads and writes against the same state simultaneously. Overlap also happens across hosts: if your app runs on three instances and each has its own scheduler, you may get three fires per tick, every tick.

The standard fix is an **expiring distributed lock** (lease): before doing work, acquire a well-known lock; if another runner already holds it, walk away. The critical, most-often-omitted detail is that the lock **must expire** — if the holder crashes without releasing it, an unbounded lock blocks the job forever, silently, until someone notices data hasn't refreshed in days. Size the expiry to comfortably exceed the worst-case honest runtime (a common heuristic: two to three times the P99 observed runtime) — too short an expiry and a second runner can acquire an already-expired lock while the first is still legitimately working, recreating the overlap you were trying to prevent.

When a scheduler comes back up after downtime, it may find it missed one or more ticks. The **missed-tick policy** must be a deliberate, documented choice among three options: **skip** (treat missed ticks as if they never happened — right for "keep doing this going forward" work like cache warming, where running four times in a row wastes effort for no benefit); **run-once-on-recovery** (fire exactly once regardless of how many ticks were missed — right for edge-triggered work like a daily report, where you care that it ran, not how many times it was due); or **backfill** (one run per missed interval — required when work is strictly additive over time, like an hourly billing aggregation, where skipping an hour means real revenue disappears from the ledger). No framework default is correct for every job; you have to choose based on what the schedule actually *means* for that job's business logic.

The technique that makes all of this safe is **window-idempotency**: key the job's idempotency check not on a fresh timestamp at execution time, but on the *canonical time window it covers* — the calendar date for a daily rollup, the truncated five-minute bucket for a finer-grained one. A daily rollup for 2024-03-15 that somehow fires twice detects the existing rollup for that date and exits as a no-op. Get this wrong by deriving the key from `now()` inside the worker, and every re-run generates a fresh key that never collides with anything — defeating the whole purpose.

**Clock hazards** compound the problem. Machine clocks **drift** slowly out of sync across a fleet — mostly harmless if a lock is in place, but worth knowing about. "Every 24 hours" and "at 02:00 local time" are meaningfully different specifications: the former drifts against wall-clock accumulation, the latter is anchored but exposed to **DST transitions** — spring-forward skips an hour (a job scheduled for the skipped time never fires that night), fall-back repeats an hour (the job can fire twice). The standard mitigation is to schedule sensitive jobs in **UTC**, which has no DST transitions, and convert only at display boundaries.

Finally, the structural hygiene rule that absorbs most of this complexity: **separate scheduling from work.** The scheduler's only job is to acquire the lock, compute the time-window argument, **enqueue** a job, and release the lock — it should never do the actual heavy work inline. That way a slow or failing job never wedges the scheduler, and the "work" part gets all the retry/idempotency/DLQ machinery you already built in earlier levels, for free.

**Prove it:** Design one recurring job's scheduling: the lock/lease and its expiry, the explicit missed-tick policy and why it's safe given window-idempotency, the time-window key, the split between scheduler tick (enqueue-only) and worker (do the work), and one clock hazard your design tolerates.

---

## Level 9 — The Exactly-Once Boundary

**Capability:** State precisely what "exactly-once" can and cannot mean; design the effectively-once dedup layer.

**Concepts in this level's cluster:** the Two Generals problem formalized; exactly-once delivery as impossible vs. exactly-once *effect* ("effectively-once") as achievable; the dedup store (key, backing store, atomicity); the retention window trade-off and late-duplicate behavior; system boundaries — where your idempotency ends and the provider's/consumer's begins.

### Teaching

Level 3 introduced the Two Generals problem informally; here it becomes load-bearing. **Exactly-once delivery over an unreliable network is provably impossible** — any handshake protocol has a final message whose receipt the sender can never confirm. When a broker claims "exactly-once," what's almost always meant is something narrower: an internally atomic read-process-write loop within the broker's own storage (e.g., consume-and-produce inside one system's transaction). The moment a side effect leaves that closed loop — a database write, a payment API call, an email — the guarantee evaporates at the boundary.

What *is* achievable is exactly-once **effect**, called **effectively-once**, built from three ingredients you already have: **at-least-once delivery** (the queue never silently drops work — the default for essentially every production queue), **idempotent processing** (Levels 4 and 7 — the internal state converges to the same value no matter how many times the job runs), and **deduplication** — the active ingredient that's new here. Idempotent processing alone is necessary but not sufficient: it guarantees your *database* ends up correct on a repeat, but it doesn't by itself stop a repeat from firing an *external* side effect a second time. Dedup is the filter that catches the repeat before any effect — including external ones — fires again.

The **dedup store** has three parts you must specify together. The **key**: a stable identifier set once by the producer at enqueue time and carried in the payload — never computed independently by different worker instances, because they might disagree, and never recomputed per-attempt, because it must match the value stored on the first delivery. The **store**: a unique index on a processed-jobs table (transactionally coupled to other DB writes — good when the effect is also a DB write), a Redis `SETNX` (fast, but not transactionally coupled to your relational DB), or a dedicated dedup table (gives you visibility and easy TTL management). Whichever you choose, check-and-record must be atomic — the same uniqueness-constraint discipline from Level 4, because concurrent workers processing the same redelivered job is a real scenario, not a hypothetical.

The **retention window** — how long you remember a key — is a genuine trade-off, not a formula. Remember forever, and the dedup store grows unbounded, eventually becoming a storage and query-performance problem. Expire too soon, and a genuinely late redelivery (a job that sat in a DLQ for a week before manual replay, say) arrives after its key has expired and slips through as if fresh. Size the window against your **maximum realistic re-delivery delay** across every source — retry budget's max elapsed time, DLQ replay SLA, manual-replay turnaround — with a safety multiplier, weighed against storage cost. When in doubt, be generous: storage is cheap, a duplicate charge is not. And decide explicitly what happens to a **late duplicate** that does slip past the window — for purely internal effects, natural idempotency or an upsert usually saves you; for external effects, there is no automatic safety net, and you need either the provider's own idempotency mechanism or an explicit "have I already done this?" check against your own records.

The final, most commonly misunderstood piece is **system boundaries**: your idempotency guarantee ends at *your* edge. When your job calls an external payment or messaging API, many of them offer their own idempotency-key header (`Idempotency-Key` or similar) — pass your stable key through it; if they don't offer one, you must fall back to a local "already did this?" check against your own records. And critically: **your at-least-once output is someone else's at-least-once input.** Any downstream consumer of your events must run its own dedup — your idempotency does not propagate automatically across a queue boundary or an outbox relay. Well-designed event pipelines stamp every event with a stable ID precisely so each hop can deduplicate independently.

**Prove it:** Write a one-page effectively-once design for one critical effect: why exactly-once delivery is impossible here, the three ingredients (at-least-once source, idempotent processing, dedup store with key/store/retention window and late-duplicate behavior), and every system-boundary crossing with whose mechanism covers it.

---

## Level 10 — Designing and Defending the Whole Pipeline

**Capability:** Compose every mechanism into one pipeline and defend its failure behavior, including accepted residual risk.

**Concepts in this level's cluster:** substrate choice on the merits (Redis-backed, database-backed, managed broker, log-based); observability signals (queue depth, oldest-job age, processing latency, retry rate, DLQ growth); SLOs for "eventually"; backpressure (concurrency limits, bounded queues); the failure-mode-to-mechanism table; naming accepted residual risk with a revisit trigger.

### Teaching

Level 10 introduces no new mechanism — it's composition. You're the conductor, not another instrument-builder: every tool (queue, retries, idempotency, DLQ, scheduling, outbox, dedup) was built in earlier levels, and the job now is making them enter at the right moment, without one drowning another, with a rehearsed answer for every possible failure.

**Substrate choice** is made on the merits, not familiarity. A **Redis-backed queue** gives fast, simple, at-least-once delivery with modest durability — right when throughput is high and rare loss is tolerable, wrong for financial or regulatory work needing audit-trail reconciliation. A **database-backed queue** gives transactional membership with your application state (the natural home for the outbox pattern), at the cost of polling latency and potential hot-spot pressure at high volume. A **managed broker** offloads operational burden onto a provider's SLA, in exchange for network latency, cost, and vendor dependency. A **log-based queue** (append-only, replayable, consumers track their own offset rather than delete-on-ack) enables replay and fan-out that other substrates can't, at the cost of real operational complexity (offset management, compaction). The rule of thumb: match the substrate to the durability your jobs actually need, the throughput they actually generate, and the operational skill the team actually has — in that order, not by what's familiar.

A backlog is invisible until measured, so **observability** treats five signals as first-class infrastructure: **queue depth** (pending job count — rising monotonically means workers aren't keeping up), **oldest-job age** (often more actionable than depth — a queue can have ten thousand jobs draining fine, or a hundred jobs with one stuck for forty minutes; age catches the second case), **processing latency** (p50/p95/p99 — creeping tails often precede worker exhaustion), **retry rate** (a rising rate is an early warning of a struggling dependency or a new bug), and **DLQ growth** (rate of arrival, not just absolute count — ten items stable for a week is fine, ten in five minutes is an active incident).

An **SLO for "eventually"** turns a vague promise into an enforceable contract: "99% of jobs of type X complete within 5 minutes under normal operating conditions." The percentile acknowledges outliers exist; the time bound gives you a concrete alert threshold (commonly tiered — warn at 80% of the window, page at 100%); the "normal conditions" qualifier lets you be honest about degraded-mode behavior without over-promising.

**Backpressure** is the set of controls that stop unbounded work from exhausting a finite resource: a **concurrency limit** (a hard ceiling on simultaneous jobs, preventing memory or thread explosion when a downstream slows down), a **bounded queue** (capping accepted work, forcing the producer to slow down rather than accepting infinite backlog), and **per-job-type concurrency limits** (isolating one slow job class so it can't starve the others). The honest answer to "what happens under 3x traffic" has to be "degrades visibly and controllably," never "we'll process it all eventually."

The **failure-mode-to-mechanism table** is the concrete record of every "what happens when X goes wrong" conversation: crash-before-ack → re-delivery via visibility timeout; duplicate delivery → idempotency key detects and no-ops; transient failure → backoff with jitter inside the retry budget; permanent failure → fail-fast to DLQ; poison pill → bounded retries, DLQ, monitored, triaged; multi-step partial completion → re-entrant checkpoints; dual-write inconsistency → transactional outbox; scheduled overlap → expiring distributed lock; missed tick → an explicit, window-idempotent policy; late duplicate past the dedup window → an accepted, named residual risk; unbounded backlog → concurrency limit + bounded queue + oldest-age alert.

And the mark of senior judgment: naming what you **chose not to defend**. Every real system has gaps between its mechanisms and theoretical completeness — a finite dedup window, a Redis substrate that can lose recent writes on a hard crash, a distributed lock that doesn't survive severe clock drift. The discipline isn't pretending these gaps don't exist; it's naming each one plainly, explaining why it's acceptable given current cost/probability/business-value trade-offs, and stating the specific, observable trigger that would force you to revisit it. A residual-risk section that takes two minutes to write means something was skipped.

**Prove it:** Produce an end-to-end design dossier for one non-trivial pipeline: substrate choice with justification; per-job retry/idempotency/DLQ specs; scheduling design for recurring work; outbox for any state-change-plus-emit step; the effectively-once dedup design for critical effects; an observability section (signals, SLO, alerts); a failure-mode table; and a written defense of accepted residual risks with revisit triggers — the kind you could present to a skeptical principal engineer.

---

## Glossary

- **Acknowledgement (ack)** — the signal a worker sends after finishing a job so the queue can delete it; the gap between finishing work and the ack landing is why crashes cause re-delivery.
- **Asynchronous** — the caller is told "accepted, I'll handle it later" and walks away with a ticket rather than waiting for the finished result.
- **At-least-once** — a delivery guarantee that never silently drops a job but may execute it more than once; the default for almost every production queue.
- **At-most-once** — a delivery guarantee that acks before doing the work, so a crash drops the job but never repeats it.
- **Backfill** — running a scheduled job once per missed interval rather than skipping or collapsing them.
- **Backpressure** — bounding concurrency and queue size so a traffic spike or slow downstream degrades gracefully instead of growing unbounded.
- **Blast radius** — how much damage a wrong outcome (duplicate run, unhandled failure) causes in practice.
- **Checkpoint** — a durably recorded marker of progress in a multi-step job, so a re-run resumes rather than restarts.
- **Clock drift** — the gradual divergence of machine clocks across hosts, a hazard for time-based scheduling.
- **Concurrency limit** — a configured cap on simultaneous job execution; a primary backpressure control.
- **Cron** — a time-based scheduler firing at fixed intervals or times; says "fire at this time," not "fire once per missed interval."
- **Daylight saving (DST) hazard** — a clock transition that skips or repeats an hour, causing a job to fire zero or twice on the affected night.
- **Dead-letter queue (DLQ)** — a monitored holding area for jobs that exhausted their retry budget; must be inspectable, alertable, replayable.
- **Deduplication (dedup)** — recognizing a repeated unit of work and dropping it so its effect lands once.
- **Dedup store** — durable storage (unique index, Redis SETNX, dedicated table) recording seen idempotency keys.
- **Delivery semantics** — the formal guarantee a queue gives about repeat delivery: at-most-once, at-least-once, or mythical exactly-once.
- **Distributed lock** — a lock held across processes/machines ensuring only one instance runs a job at a time; must have an expiry.
- **Dual-write problem** — writing to a database and then publishing/calling externally as two non-atomic operations; a crash between leaves them inconsistent.
- **Durability** — enqueued work surviving crashes and restarts because it's persisted, not held only in memory.
- **Effectively-once** — the achievable substitute for exactly-once delivery: at-least-once delivery + idempotent processing + deduplication.
- **Enqueue** — placing a serialized job onto the queue, performed by the producer.
- **Exactly-once delivery** — the impossible guarantee that a message is delivered precisely once over an unreliable network (Two Generals problem).
- **Exponential backoff** — a retry strategy multiplying the wait between attempts by a fixed factor to give a dependency room to recover.
- **Fail-fast** — abandoning a job immediately on a permanent error instead of wasting the retry budget.
- **Fire-and-forget** — launching work with no durability, tracking, or retry; not a real queue.
- **Head-of-line blocking** — a single failing job at the front of a strictly-ordered queue stalling everything behind it.
- **Idempotency** — the property that running an operation more than once has the same effect as running it once.
- **Idempotency key** — a stable, unique identifier naming one unit of work so repeats can be recognized and no-op'd.
- **Jitter** — randomized variation added to retry delays so many simultaneously-failed jobs don't retry in lockstep.
- **Job** — a serialized description of work: a name plus arguments, not a live object.
- **Job lifecycle** — enqueued → running → completed/failed → acknowledged/removed.
- **Job timeout** — the max wall-clock time a run is allowed before the queue presumes the worker dead and redelivers.
- **Latency** — the delay a user experiences waiting for a response; inflated by doing slow work inline.
- **Log-based queue** — a queue storing work as an append-only, replayable log; consumers track their own position.
- **Managed broker** — a hosted message-queue service, trading operational burden for cost and vendor constraints.
- **Missed tick** — a scheduled fire that didn't happen because the scheduler was down.
- **Naturally idempotent** — an operation (set-to-value, upsert, delete-by-ID) safe to repeat with no extra machinery.
- **No-op** — a duplicate attempt that detects the work was already done and returns the prior result without re-applying the effect.
- **Oldest-job age** — how long the longest-waiting job has sat in the queue; a leading indicator of backlog trouble.
- **Outbox (transactional outbox)** — a table written in the same transaction as a state change to record intent to emit a side-effect, later published by a relay.
- **Partial failure** — the normal condition of a multi-step job crashing partway through.
- **Payload** — the serialized arguments a job carries; should be small and carry identifiers, not loaded objects.
- **Permanent failure** — an error retrying cannot fix; should be failed fast and dead-lettered.
- **Poison pill** — a job that can never succeed regardless of retries.
- **Producer** — the code (typically a request handler) that enqueues a job.
- **Queue** — durable storage holding pending jobs.
- **Queue depth** — the count of jobs currently waiting; a first-order backlog signal.
- **Re-delivery** — the queue handing the same job to a worker again after a missing ack.
- **Re-entrant** — a job designed so restarting it from the beginning at any point is safe.
- **Redis-backed queue** — a queue substrate using Redis for fast, at-least-once delivery with modest durability.
- **Relay (dispatcher)** — the process reading the outbox and publishing events at-least-once, marking them sent idempotently.
- **Replay** — re-enqueuing dead-lettered jobs after the underlying cause is fixed; safe only if the job is idempotent.
- **Request/response cycle** — the synchronous handling of a web request that should stay fast.
- **Retention window** — how long the dedup store remembers a seen idempotency key.
- **Retry budget** — a hard ceiling on attempts and/or elapsed time before a job is declared permanently failed.
- **Serialization** — converting a job's name and arguments into a storable, transmittable form.
- **SLO for "eventually"** — a stated, measurable bound on how long a job may sit before it's a problem, backed by an alert.
- **Substrate** — the underlying technology backing the queue (Redis, DB table, managed broker, log).
- **Synchronous** — the caller waits for the real, finished result before proceeding.
- **Thundering herd** — many workers/clients retrying simultaneously, re-overwhelming a recovering dependency.
- **Transient failure** — a temporary error a later retry has a real chance of succeeding past.
- **Triage** — the loop of reading a failed/dead job, classifying its cause, and deciding drop / fix-and-replay / repair-data-and-replay.
- **Two Generals problem** — the classic result proving reliable agreement is impossible over an unreliable channel.
- **Uniqueness constraint** — a database constraint making a second insert of the same key fail atomically, resolving concurrent duplicate runs to one winner.
- **Upsert** — an insert-or-update keyed by a unique identifier; the canonical naturally-idempotent write.
- **Visibility timeout** — the interval a claimed job is hidden from other workers; expiry without an ack triggers re-delivery.
- **Web worker** — a process serving HTTP requests; tying it up with slow inline work reduces concurrent request capacity.
- **Window-idempotency** — keying a scheduled job's idempotency check on its canonical time window rather than execution-time timestamp.
- **Worker** — a long-running process that pulls jobs off the queue and executes them.
