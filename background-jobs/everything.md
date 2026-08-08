Background Jobs. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/high-level-lesson.md)
5. [Work Leaves The Request](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L01-work-leaves-the-request.md)
6. [Queue And Job Anatomy](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L02-queue-and-job-anatomy.md)
7. [At Least Once Default](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L03-at-least-once-default.md)
8. [Idempotency Keys](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L04-idempotency-keys.md)
9. [Retries Backoff Budget](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L05-retries-backoff-budget.md)
10. [Poison Pills Dead Letter](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L06-poison-pills-dead-letter.md)
11. [Retry Safe Job Design](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L07-retry-safe-job-design.md)
12. [Scheduling Cron Hygiene](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L08-scheduling-cron-hygiene.md)
13. [Exactly Once Boundary](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L09-exactly-once-boundary.md)
14. [Defending The Whole Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/lessons/L10-defending-the-whole-pipeline.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/background-jobs/dictionary.md)


Part 1. Index.

Background Jobs & Idempotency, Work That Survives Being Retried.
Real queues deliver at least once, so correctness has to live in the work, not the delivery: a tour from moving work off the request to defending a whole asynchronous pipeline a retry can't corrupt.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: work that leaves the request
L02: anatomy of a queue and a job
L03: at least once is the default
L04: idempotency: a write safe to repeat
L05: retries, backoff, and the retry budget
L06: poison pills and the dead letter queue
L07: designing jobs so a retry can't corrupt data
L08: scheduling and cron hygiene
L09: the exactly once boundary
L10: designing and defending the whole pipeline


Part 2. Rubric.

Background Jobs & Idempotency, Work That Survives Being Retried.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, at a whiteboard, without re reading the queue library's docs, not by what you've skimmed or could reconstruct after an afternoon of prep. The levels are capability anchors, not a reading list. Background jobs punish the gap between "I understand retries" and "I have designed a write that a retry cannot corrupt," so be honest: an inflated score just means the production incident will teach you the level you skipped.


Part 3. Concepts.

Background Jobs & Idempotency, Work That Survives Being Retried.

A guided ladder from first principles to architect level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle, a small deliverable that forces you to do the thinking rather than just read about it. Work them in order; every rung assumes the vocabulary and mechanisms of the ones below it. The spine of the whole guide is one uncomfortable fact: real queues deliver work at least once, so the unit of work, not the delivery channel, is where correctness has to live.

Rung 1, Beginner Work That Leaves the Request.

Cluster: Why some work does not belong in the request/response cycle

A web request is a promise to answer quickly. When you do slow or fragile work inside it, transcoding an upload, emailing a receipt, calling a sluggish third party API, fanning out a hundred notifications, you make the user wait for something they did not ask to watch, you tie up a web worker that could be serving someone else, and you bet the work on the request surviving: if the connection drops or the process restarts mid handler, the work is simply gone. Moving that work out of the request changes the deal. The handler does the cheap part (validate, record intent, hand off a description of the work) and returns immediately; a separate process does the expensive part later. You trade the ability to return the result inline for responsiveness and a place to retry when things fail.

This is the synchronous versus asynchronous distinction made concrete. Synchronous means the caller waits for the real answer, like standing at a counter until your sandwich is made. Asynchronous means the caller is handed a ticket, "accepted, we'll handle it", and walks away, like dropping film at a photo lab and coming back later. The asynchronous deal is strictly more resilient (the work outlives the request) and strictly less immediate (you cannot hand back the finished result on the spot). Getting clear on which work each request actually needs synchronously is the first judgment call.

Handle: Take one endpoint you know that does something slow inline (e.g., "sign up" that also sends a welcome email and provisions an account). Write a half page note splitting it into the part that must happen before the response (so the user sees success or failure) and the part that can happen after (so it can be retried out of band). For each deferred piece, name what the user loses by not getting it synchronously and what the system gains.

Rung 2, Beginner Anatomy of a Queue and a Job.

Cluster: The moving parts and the lifecycle of a single job

A background job system has four nameable parts. The producer is the code that enqueues a job, usually your request handler. The queue is durable storage that holds pending jobs, commonly backed by Redis (as in BullMQ or Sidekiq style systems) or by a plain database table. The worker is a long running process that pulls a job off the queue and executes it. The job itself is not a live object, it is a small, serialized message: a job name plus its arguments. The cardinal rule of the payload follows from this: pass an identifier, not the loaded record, because by the time the worker runs, the record may have changed, and because the worker cannot share your memory, your open database transaction, or your request context. It is a different process, possibly on a different machine.

A single job has a lifecycle worth picturing as states: it is enqueued (waiting), then picked up by a worker and running, then either completed or failed. That last transition is where all the later danger lives, because "failed" and "the worker vanished before it could say either way" look identical from the queue's side. For now, walk the happy path cleanly: producer serializes a job and pushes it, the queue persists it, a worker claims it, runs it to completion, and tells the queue it is done so it can be removed.

Handle: Draw the lifecycle of one job as a labeled diagram or numbered list: producer becomes queue becomes worker claims becomes running becomes (completed failed) becomes acknowledged/removed. Annotate each arrow with who performs it (producer, queue, or worker) and where it lives (which process). Write one sentence on why the payload carries an ID rather than the object.

Rung 3, Novice At Least Once Is the Default.

Cluster: Why duplicate runs are normal, not exceptional

Here is the fact the rest of the guide is built on: almost every production queue gives you at least once delivery, not exactly once. The reason is mechanical and unavoidable. A worker finishes the work, then sends an acknowledgement so the queue can delete the job. If the worker crashes, is killed during a deploy, or the network drops after the work is done but before the ack arrives, the queue has no way to distinguish "completed and lost the ack" from "never finished." Its only safe choice is to re deliver. So the same job runs again. The ordinary causes are worth memorizing because you will see all of them: worker crash mid job, a job timeout that triggers a requeue while the original is secretly still running, a redeploy that interrupts in flight work, a producer that retried its own enqueue, and a blip on the acknowledgement path.

The consequence is not academic. A job that charges a card will, given enough volume and enough deploys, charge it twice. A job that sends an email will send two. A job that increments a balance will over count. The three delivery semantics name the spectrum: at most once (the queue deletes the job before running it, so a crash loses work but never repeats it), at least once (the queue keeps the job until acked, so a crash repeats work but never loses it), and exactly once, which as a delivery guarantee across a network is a myth. Almost everyone runs at least once on purpose, because losing work silently is usually worse than doing it twice, provided you designed the work to tolerate twice.

Handle: For three real jobs in a system you know (pick ones with different effects, e.g., "send password reset email," "post to an audit log," "apply a coupon to an order"), write down: what goes wrong if this job runs twice, and rank the three by blast radius. Then list every concrete way a second run could be triggered for the worst one.

Rung 4, Novice Idempotency: A Write Safe to Repeat.

Cluster: The real defense, make the work survive a repeat, don't try to prevent it

Once you accept that retries and duplicates are inevitable, the defense becomes obvious: instead of preventing the second run, make it harmless. An idempotent operation produces the same end state whether it runs once or five times. Some operations are naturally idempotent, setting a field to a fixed value, an upsert keyed by ID, deleting a specific row, because applying them again changes nothing. Others are inherently not: incrementing a counter, appending to a list, sending a message, charging a card. For those, you add idempotency from the outside. You name the unit of work with an idempotency key, a stable identifier derived from the inputs (an order ID, a request id, a hash of the meaningful arguments), and you record that key in durable storage as part of applying the effect. On a repeat, you see the key already present and turn the second attempt into a no op that returns the first result.

The subtlety that bites people is the race. If you implement the check as "read: is this key done yet?, no, then do the work and write the key," two workers running the same job concurrently can both read "not done" before either writes, and both do the work. The dedup record must be created under a uniqueness constraint (a unique index that makes the second insert fail) or behind a lock, so that exactly one writer wins and the loser detects the collision. Idempotency is therefore not just "remember what you did", it is "remember it atomically, in a way concurrent attempts cannot both miss."

Handle: Take one non idempotent job and make it idempotent on paper. Specify: the idempotency key and how it is derived, the storage that records it, and the exact ordering and atomicity (e.g., "insert into a processed jobs table with a unique constraint on the key inside the same transaction as the effect; on duplicate key, treat as already done"). Then describe the concurrent double run scenario and show how your design makes one of the two attempts lose cleanly.

Rung 5, Intermediate Retries, Backoff, and the Retry Budget.

Cluster: Designing failure handling instead of inheriting a default

A retry policy is a design decision, not a checkbox. The first cut is classification: transient failures (a timeout, a 503, a database deadlock, a rate limit response) are worth retrying because the next attempt might succeed; permanent failures (a validation error, a 400, a referenced record that no longer exists) will never succeed no matter how many times you try, so retrying just wastes attempts and delays the inevitable. Mature jobs fail fast on permanent errors and reserve retries for transient ones. The second cut is spacing. Retrying immediately and repeatedly hammers a dependency that is already struggling, so you use exponential backoff, each retry waits longer than the last (one second, then two, then four), to give the downstream room to recover. The third cut is jitter: randomize each delay, because a thousand jobs that all failed at the same instant will otherwise all retry at the same instant, a thundering herd that re flattens the dependency the moment it stands up.

The fourth cut is the retry budget: a hard ceiling on attempts and/or total elapsed time. Without it, a job that can never succeed retries forever, and one bad job becomes a permanent tax on your workers and your bill. And the whole policy is entangled with the previous rung: retrying a non idempotent job is how you turn one failure into many duplicate effects, so a sane retry policy requires idempotent work. Finally, the job's timeout, how long one run may take before the queue presumes it dead and re delivers it, interacts with retries: set it too short and you re deliver work that is still running; too long and a wedged job sits undetected.

Handle: Write a retry policy for one job as a short spec: the list of error types you classify as transient (retry) vs. permanent (fail fast), the backoff schedule with jitter, the maximum attempts and/or total time budget, the per run timeout, and one sentence stating why this policy is only safe because the job is idempotent (cross reference your Rung 4 design).

Rung 6, Intermediate Poison Pills and the Dead Letter Queue.

Cluster: Containing the job that will never succeed

Some jobs are not transiently failing, they are poison: a malformed payload that throws on parse, a record that was deleted out from under the job, a downstream that is permanently rejecting, a code bug that crashes on one specific input. A poison pill exposes two failure modes. Left unbounded, it retries forever, burning workers and money to no effect. Worse, in a strictly ordered or single file queue it can sit at the front and block everything behind it, head of line blocking, so one bad message stalls a whole stream of good ones. The retry budget from the previous rung is what stops the infinite retry mode; the dead letter queue (DLQ) is what stops the blocking mode. When a job exhausts its budget, instead of vanishing or looping, it is moved to the DLQ, a separate holding pen off the hot path, so the rest of the queue keeps flowing while the poison waits for a human.

The mistake is treating the DLQ as a graveyard you never visit. It is an operational surface. It must be monitored (a growing DLQ is a signal something is broken), alertable (a threshold that pages someone before customers feel it), inspectable (you can read why each job died), and replayable (once you fix the bug or the downstream recovers, you can re enqueue the dead jobs). The triage loop is concrete: read the failure, classify it, bad data, downstream outage, or code bug, and decide whether to discard it, fix and replay it, or repair the data and replay. A DLQ without monitoring is just a slower way to lose work.

Handle: Design the dead letter handling for one queue. Specify: the condition that moves a job to the DLQ (budget exhausted), what metadata the dead job carries (original payload, last error, attempt count), the alert (metric + threshold that pages), and the replay procedure (how a fixed job gets safely re enqueued, and why replaying is only safe because the job is idempotent). Write the three way triage decision (drop / fix and replay / repair data and replay) as a checklist.

Rung 7, Advanced Designing Jobs So a Retry Can't Corrupt Data.

Cluster: Partial failure as the normal case; the dual write problem and the outbox

Now the discipline scales from one write to a multi step job, where the danger is partial failure: the worker dies between steps and the whole job re runs from the top. Take a job that charges a card, marks an order paid, sends a receipt, and decrements inventory. If it crashes after charging but before marking paid, a blind re run charges the card again. The fix is to make every step either naturally idempotent or guarded by a recorded checkpoint, so a re run resumes rather than repeats: the second run sees "card already charged for this order" (an idempotency key on the charge), skips it, and continues. You order steps so the most expensive or least reversible effect is last and most carefully guarded, and you push every non idempotent side effect behind a key. A job built this way is re entrant: safe to start over from the beginning at any time.

The sharpest version of partial failure is the dual write problem. Writing to your database and then publishing a message (or calling an external API) is two operations with no shared transaction, so a crash in between leaves them inconsistent, the order is paid in your DB but the "send receipt" event was never published, or vice versa. You cannot make a database commit and a network publish atomic. The transactional outbox sidesteps this: in the same database transaction that changes your state, you also insert a row describing the side effect into an outbox table. The transaction commits both or neither. A separate relay process then reads the outbox and publishes each event at least once (marking it sent, idempotently). State change and event emission are now crash safe because they share one commit.

Handle: Take one multi step job and rewrite it to be re entrant. List the steps in order, mark each as naturally idempotent or guarded by key (and give the key), and identify the single crash point that would be worst, showing how a re run survives it. Then identify one place the job does a dual write (DB change + publish/external call) and redesign it with a transactional outbox: what goes in the outbox row, what commits together, and how the relay publishes idempotently.

Rung 8, Advanced Scheduling and Cron Hygiene.

Cluster: Periodic work under failure, overlap, and clock hazards

Scheduled and recurring jobs add a second axis of failure on top of everything so far: time. A naive cron that fires a job every five minutes will, if a run takes longer than five minutes, start the next run before the previous one finishes, they overlap, and now two copies of a "nightly rollup" race each other. You prevent overlap with a lease or distributed lock so only one instance runs at a time, but the lock must expire, or a worker that crashes while holding it blocks the job forever. You also have to decide what happens to missed ticks: if the scheduler was down when the job should have fired, do you skip it, run it once on recovery, or backfill every interval you missed? There is no universally right answer, there is only the answer your job is designed to be safe under, which is why scheduled jobs should be idempotent on their time window (a daily rollup keyed by date can run twice for the same date with no double count).

The clock itself is treacherous. Machine clocks drift; "every 24 hours" and "at 02:00 local time" are different things; and daylight saving transitions either skip an hour or run it twice, so a 02:30 job can fire zero times or two times on the wrong night. The hygiene rule that absorbs most of this: separate scheduling from work. The scheduler tick should be cheap and do one thing, enqueue a job, rather than performing heavy work inline. That way the schedule is just a producer feeding the same durable queue, retry, idempotency, and DLQ machinery you already built, and a slow or failing job never wedges the scheduler.

Handle: Design one recurring job's scheduling. Specify: the lock/lease that prevents overlap and its expiry (so a crash can't block forever), the explicit missed tick policy (skip / run once / backfill) and why it's safe given the job's window idempotency, the time window key that makes a double fire harmless, and the split between the scheduler tick (enqueue only) and the worker (do the work). Note one clock hazard (drift or DST) and how your design tolerates it.

Rung 9, Expert The Exactly Once Boundary.

Cluster: What "exactly once" can and cannot mean, and where the guarantee stops

This rung is about precision: being the person who stops a team from chasing a guarantee that does not exist while still delivering the one that does. Exactly once delivery over an unreliable network is provably impossible, it is the Two Generals problem: the sender can never be certain its message (or its acknowledgement) arrived, so it must either risk losing it or risk repeating it. What is achievable is exactly once effect, often called effectively once: combine at least once delivery (never lose work) with idempotent processing (a repeat is harmless) and a deduplication store (recognize and drop the repeat). The delivery still happens one or more times; the effect lands once. Naming this distinction correctly is half the skill, because "exactly once" claims from a message broker are almost always scoped to a closed loop, a single broker's read process write transaction, for example, and that guarantee evaporates the instant a side effect (an email, a charge, a call to another service) leaves the closed system.

Designing the dedup layer is the other half. You choose the key (derived from stable inputs), the store (a unique index, a Redis SETNX, a dedicated dedup table), and, the part people forget, the retention window: how long you remember each key. Remember forever and the store grows without bound; expire too soon and a genuinely late duplicate (a job that was stuck for hours and finally re delivered) arrives after its key has expired and slips through as a fresh run. You size that window against your maximum realistic re delivery delay and your storage budget. And you stay honest about boundaries: idempotency you own ends at your edge, so an external API call needs the provider's idempotency mechanism (many payment and messaging APIs accept an idempotency key header, use it), and any consumer downstream of you must run its own dedup, because your at least once output is their at least once input.

Handle: Write a one page "effectively once" design for one critical effect. State plainly why exactly once delivery is impossible here, then specify the three ingredients: at least once source, idempotent processing (cross reference Rung 4/7), and the dedup store with its key, backing store, and retention window, including what happens to a duplicate that arrives after the window expires. Finally, mark every point where the effect crosses a system boundary (external API, downstream consumer) and name whose idempotency/dedup mechanism covers each crossing.

Rung 10, Master Designing and Defending the Whole Pipeline.

Cluster: Synthesis, composing the system and defending its failure behavior

The final rung is not a new mechanism; it is composition. You assemble queue, workers, retries with backoff and jitter, idempotency keys, dead letter handling, scheduling hygiene, the outbox, and the dedup layer into one asynchronous system whose behavior under every failure you can defend at a whiteboard. That starts with substrate choice on the merits: a Redis backed queue (fast, simple, at least once, modest durability), a database backed queue (transactional with your data, easy outbox, lower throughput), a managed broker, or a log based system each trade durability, ordering, throughput, and operational burden differently, and the right one is the one whose guarantees match your needs and that your team can actually operate. Then you design for observability, because a backlog is invisible until measured: queue depth, oldest job age, processing latency, retry rate, and DLQ growth are first class signals, and "eventually" needs an SLO, a stated bound on how long a job may sit before it is a problem, backed by an alert. You also design backpressure: bounded concurrency and queues so a traffic spike or a slow downstream degrades gracefully instead of growing memory without limit or melting the dependency.

What separates the master is the ability to narrate the failure modes and show, for each, exactly which mechanism contains it: crash before ack becomes at least once re delivery; duplicate run becomes idempotency key; transient downstream failure becomes backoff with jitter inside a retry budget; permanent failure becomes fail fast then DLQ; poison pill becomes DLQ with monitoring and replay; multi step partial failure becomes re entrant steps and checkpoints; dual write becomes transactional outbox; overlapping cron becomes expiring distributed lock; missed tick becomes an explicit, window idempotent policy; late duplicate becomes dedup store sized to its retention window. And the senior judgment is knowing what you chose not to defend, the residual risks you accepted on purpose, and being able to say so plainly, with the trigger that would make you revisit each one.

Handle: Produce an end to end design dossier for one non trivial asynchronous pipeline of your choosing. It contains: the substrate choice with its justification; the per job specs for retries, idempotency, and DLQ; the scheduling design for any recurring work; the outbox for any state change plus emit step; the dedup/effectively once design for critical effects; an observability section (the signals you'd dashboard and the SLO + alerts for "eventually"); a failure mode table mapping each failure to the mechanism that contains it; and a short written defense, the accepted residual risks and the trigger that would force a revisit of each, that you could present to a skeptical principal engineer.


Part 4. High Level Lesson.

Background Jobs & Idempotency, Work That Survives Being Retried.

Background job systems let an application defer slow or fragile work out of the request/response cycle so it can be retried, scaled, and made durable. The catch, the one fact this whole lesson orbits, is that real queues deliver work at least once, never exactly once. So the discipline isn't "prevent duplicates," it's "design work that survives being run twice." By the end of Level 10 you'll be able to design, defend, and narrate the failure behavior of a complete asynchronous pipeline: substrate choice, retries, idempotency, dead lettering, scheduling, the outbox pattern, and the precise boundary of what "exactly once" can mean.

The levels build strictly on each other. Levels 1, 2 establish the vocabulary (why defer work, what a queue/job/worker actually are). Level 3 delivers the load bearing fact: at least once is the default. Level 4 gives you the core defense (idempotency). Levels 5, 6 build failure handling around it (retries, dead letter queues). Level 7 scales the discipline to multi step jobs and the dual write problem. Level 8 adds time as a failure axis. Level 9 gives you the precise vocabulary for what "exactly once" can and cannot mean. Level 10 is composition, assembling everything into one defensible system.

How to use this lesson: Read it top to bottom once for the throughline, then use it as a reference during voice Q&A, ask to go deeper on any level's concept, or to walk through the worked "Handle" exercises aloud. Every technical term is in the Glossary at the end if you need a quick refresher mid conversation.

The 10 Level Map.

Level 1, Work That Leaves the Request.

Capability: Recognize which work belongs in the request/response cycle vs. deferred to a background job.

Concepts in this level's cluster: the cost of inline work (latency, tied up web workers, fragile in process work); synchronous vs. asynchronous as a spectrum; the "does the user need this to proceed, and would a false answer cause harm" test; as a first class semantic; fire and forget as a false solution.

Teaching.

A web request is a promise to answer quickly. Doing slow or fragile work inside it, sending an email, transcoding a video, calling a sluggish third party, costs you in three concrete ways. First, latency: the user watches a spinner for however long that work takes. Second, worker capacity: your web server has a finite pool of workers, and a request that takes 800ms instead of 50ms means your server handles roughly sixteen times fewer requests per second, the slow work of one caller degrades the experience of everyone else waiting for a worker. Third, durability: a request has a lifecycle that starts and ends; if the process restarts or the connection drops mid handler, any work in flight is simply gone, with no mechanism to resume.

This is the synchronous vs. asynchronous distinction, and it's better understood as a spectrum than a binary. Synchronous means the caller waits for the real answer, standing at a counter until the sandwich is made. Asynchronous means the caller is handed a ticket ("accepted, we'll handle it") and walks away, like checking a coat. Nearly every real endpoint is a mixture: some steps must complete before you can honestly respond, others can happen after. The test for which is which: does the user need this result to proceed, and would giving them a false answer cause real harm? Validation, authentication, and payment authorization must stay synchronous, the user is watching, and a false "success" produces real damage (an account that doesn't exist, an order confirmed after a payment that failed). Sending a confirmation email, updating a denormalized count, or running a background spam filter can be deferred, the user doesn't need those results to proceed, and a short delay does no harm.

HTTP has a status code for exactly this situation. It's not a hack, it's first class protocol semantics: "I have received your request, I have not told you it's done, I have committed to doing it." A says "here's the result"; a says "here's a ticket." Systems that respond when they mean are lying, if the deferred work later fails, the user was misinformed.

The crucial pitfall here is confusing "deferred" with "fire and forget." A raw thread, a setTimeout, a process.nextTick spun up inside the request handler is not a background job system, it's a gamble. If the process restarts, that work vanishes silently, with no retry, no record, no alert. Real deferred work requires durability: the job must be written to persistent storage (a queue) before the request returns, so a crash doesn't lose it. A second common mistake is leaking request context into deferred work, the job should carry only serializable, stable identifiers, because the request's database transaction, session, and in memory state will all be gone by the time a separate worker process picks the job up.

Prove it: Take one endpoint you know that does something slow inline. Write a half page note splitting it into the part that must happen before the response (so the user sees success or failure) and the part that can happen after (so it can be retried out of band). For each deferred piece, name what the user loses by not getting it synchronously and what the system gains.

Level 2, Anatomy of a Queue and a Job.

Capability: Name the four parts of a job system (producer, queue, worker, job) and trace a job's lifecycle.

Concepts in this level's cluster: producer, queue, worker, job as the four moving parts; the payload rule (pass an ID, not the loaded record); small serializable payloads; the job lifecycle states (enqueued becomes running becomes completed/failed); the visibility timeout and its foreshadowing of at least once behavior.

Teaching.

Every background job system, regardless of vendor, is built from four parts. The producer is the code that enqueues a job, almost always a request handler. It does very little: constructs a job name and arguments, hands them to the queue, and moves on without waiting. The queue is durable storage holding pending jobs between enqueue and pickup, commonly Redis (BullMQ, Sidekiq) or a database table, sometimes a managed broker. "Durable" is the key word: a queue that holds jobs only in memory is not a queue, it's fire and forget. The queue doesn't run your code; it only answers two questions, is a job available, and did a worker signal it finished? The worker is a long running process, separate from the producer, whose whole job is to pull work off the queue and execute it, with no access to the producer's memory, open transactions, or request context, because it may be a different process on a different machine. The job itself is not a live object, it's a serialized description: a name plus arguments, reconstructable from cold storage by any worker at any time.

The cardinal rule of the payload: carry an identifier, not the loaded record. By the time a worker runs, maybe milliseconds later, maybe minutes if the queue has depth, the database row may have changed or been deleted. Pass, and the worker fetches the current, authoritative state at execution time. There's a sharper reason too: the worker cannot share the producer's open database transaction. If a request handler enqueues a job inside a transaction that hasn't committed yet, an eager worker may fetch by ID and find nothing, the row doesn't exist yet from the worker's perspective. The fix is to enqueue after the transaction commits (or use the outbox pattern from Level 7). Payloads should also stay small: a handful of IDs and primitive values, not fat blobs of data that bloat the queue and go stale the moment they're written.

A job moves through a small number of lifecycle states: enqueued (persisted, waiting for a worker), running (a worker has claimed it, and in most systems, claimed jobs are hidden from other workers for a bounded window called the visibility timeout, so nobody else picks up the same job while it's in flight), then completed (the worker sent an acknowledgement, or "ack," and the queue can delete the job) or failed (the handler threw, or the visibility timeout expired with no ack).

Here's the foreshadowing that the rest of the guide is built on: from the queue's perspective, "the worker crashed before acking" and "the worker finished but the ack never arrived" look identical. Both cause the job to become visible again and get redelivered. This means any real job can run more than once, not as an edge case, but as designed, expected behavior. That single mechanical fact is the subject of Level 3.

Prove it: Draw the lifecycle of one job as a labeled diagram: producer becomes queue becomes worker claims becomes running becomes (completed failed) becomes acknowledged/removed. Annotate each arrow with who performs it and where it lives. Write one sentence on why the payload carries an ID rather than the object.

Level 3, At Least Once Is the Default.

Capability: Explain why at least once delivery is the default and enumerate the ordinary causes of duplicate runs.

Concepts in this level's cluster: the ack gap; the Two Generals problem; ordinary causes of re delivery (crash, visibility timeout expiry while still running, redeploy, producer retry, ack path blip, manual replay); the three delivery semantics (at most once, at least once, the myth of exactly once); why teams choose at least once on purpose (noisy duplicate vs. silent drop).

Teaching.

Picture the timeline of a single job execution as three acts: the worker claims the job (the queue marks it in flight), the worker does the work, and the worker sends an ack. The ack gap is the interval between finishing the work and the queue actually recording that ack, and it isn't instantaneous. It involves serialization, a network round trip, persistence on the queue's side. A crash or network blip anywhere in that gap is invisible to the queue: it cannot distinguish "worker never started" from "worker finished but the ack got lost." Both look like silence. The only safe response to that ambiguity is to re deliver, better a duplicate than a silent loss. This is not a design flaw; it is the honest, mechanical consequence of the Two Generals problem, the classic distributed systems result that two parties cannot achieve guaranteed agreement over an unreliable channel. No finite handshake protocol can give both sides certainty at the same time.

The ordinary causes of a second run are not exotic, they're the background noise of a normally operating system: a worker crash or OOM kill after work completes but before the ack lands; the visibility timeout expiring while the original worker is still alive (a job just took longer than the configured window, so the queue redelivers to a second worker while the first is still mid flight, the "silent double runner," dangerous because neither worker errors); a rolling redeploy that interrupts an in flight job; a producer retrying its own enqueue call after what looked like a failure (this is a producer side duplicate, distinct from consumer re delivery, but the effect is the same, the job runs twice); an ack path blip; or a manual re enqueue/replay by an operator. None of these require rare, simultaneous hardware failures, they are Tuesday.

The three delivery semantics sit on a spectrum. At most once acks before doing the work, a crash silently drops the job, never repeats it, appropriate only for genuinely disposable work. At least once acks after the work, a crash causes re delivery, never silent loss. Exactly once delivery is a myth over an unreliable network; it would require an atomic, uninterruptible "delete the job and confirm the work" operation that the same impossibility result rules out. Vendors who claim it are almost always scoping the guarantee to a closed loop.

Almost every production queue defaults to at least once, and teams choose it on purpose, because the failure modes aren't symmetric: a duplicate is usually a noisy signal, a unique constraint violation, a visible anomaly you can investigate, while a silent drop leaves no trace at all, discovered weeks later when a customer complains that something never happened. Most teams would rather deal with a detectable duplicate than an invisible loss, provided (and this is the whole point of the rest of the guide) the job is designed to tolerate being run twice.

Prove it: For three real jobs with different effects, write down what breaks if each runs twice, rank them by blast radius, then list every concrete trigger that could cause a second run of the worst one.

Level 4, Idempotency: A Write Safe to Repeat.

Capability: Make a write idempotent, safe to repeat, using an atomically recorded idempotency key.

Concepts in this level's cluster: idempotency defined on effect, not return value; naturally idempotent operations (set to fixed value, upsert, delete by ID) vs. ones that aren't (increment, append, send, charge); deriving a good idempotency key; recording the key as part of the effect, not before or after; the read check then write race and why a uniqueness constraint resolves it; returning the prior result as a no op.

Teaching.

Once you accept that duplicates are inevitable, the defense is obvious: stop trying to prevent the second run and make it harmless instead. An operation is idempotent if, running it multiple times leaves the state of the world exactly where running it once would. Note the emphasis on effect, not return value: a job is idempotent if the user ends up with exactly one welcome email, no matter how many times the job runs.

Some operations are naturally idempotent: setting a field to a fixed value, an upsert keyed by ID, a delete by ID, because their definition already encodes "what the state should be," not "how far to move it by a delta." Others are not naturally idempotent: incrementing a counter, appending to a list, sending a message, charging a card, because they move the world by a relative amount or trigger an irreversible external effect. These need machinery layered on top: an idempotency key, a stable identifier naming one logical unit of work, derived from the business identity of the request (an order ID, a caller supplied request id, a hash of meaningful inputs), never from anything generated fresh at execution time like a timestamp or a per attempt random UUID (a UUID generated once at enqueue time and carried in the payload is fine; one generated inside the job body on each execution is not, because it won't match between attempts).

The most important and most often violated principle: the key must be recorded as part of applying the effect, not as a separate step before or after it. The naive pattern, check if the key exists, if not do the work, then write the key, has a fatal race: two concurrent workers can both read "not found" before either writes, and both proceed. This is a classic read check then write race condition, and it cannot be fixed by reading "more carefully." The fix is a uniqueness constraint: the key insertion happens inside the same transaction as the effect (or via an atomic primitive like Redis SETNX), so the database's constraint enforcement, not application logic, resolves the race. Exactly one insert succeeds; the other fails with a constraint violation and is treated as "already done," not as an error, it should return the stored prior result and ack cleanly, not raise an exception (which would trigger a retry loop against a record that will never clear).

For database effects, this atomicity is straightforward. For external side effects (an API call, an email) true atomicity isn't available, you can't wrap an HTTP call in a database transaction. The best you can do is record the key as "pending" before firing the effect, accept the residual risk of a crash between record and fire, and lean on the provider's own idempotency key mechanism where one exists. This crack, external effects can't share your transaction, is the exact problem Level 9 addresses head on.

Prove it: Take one non idempotent job and make it idempotent on paper: the idempotency key and its derivation, the storage that records it, the exact ordering/atomicity, and a walkthrough of the concurrent double run showing how one attempt loses cleanly.

Level 5, Retries, Backoff, and the Retry Budget.

Capability: Design a deliberate retry policy: transient vs. permanent classification, backoff, jitter, budget, timeout.

Concepts in this level's cluster: transient vs. permanent failure classification and fail fast; exponential backoff; jitter and the thundering herd; the retry budget (max attempts and/or max elapsed time); job timeout and its interaction with retries and re delivery; why the whole policy presupposes idempotency.

Teaching.

A retry policy is a design decision, not a library default. The first cut is classification. A transient failure, a timeout, a 503, a database deadlock, a rate limit 429, carries the implicit message "not right now, try again shortly," and retrying is correct. A permanent failure, a 400, a validation error, a record that was deleted, a definitive payment decline, will never succeed no matter how many times you try; retrying it is pure waste that burns your budget and delays the job reaching a human. The discipline is to fail fast on permanent errors and reserve retries for transient ones. A rough HTTP heuristic: 5xx is usually transient, 4xx is usually permanent, with exceptions (429 is a transient 4xx), but build your classification from the real behavior of each dependency, not the status code range alone.

Once you know a failure is transient, exponential backoff spaces out the retries: 1s, 2s, 4s, 8s., because retrying immediately just adds load to an already struggling dependency, while a growing gap gives it room to recover. But backoff alone creates a new problem if many jobs fail together: without randomization, they all retry at the same instant, a thundering herd that re flattens the dependency the moment it stands back up. Jitter, randomizing each delay, e.g., "full jitter" (uniform random between 0 and the computed delay), scatters the retries across the recovery window instead.

None of this works without a retry budget, a hard ceiling on max attempts and/or max elapsed time. Without one, a job that can never succeed retries forever, becoming a permanent tax on workers and money, with no observable signal that anything is wrong. The budget is what converts an invisible problem into an explicit one: once exhausted, the job moves to the dead letter queue (Level 6).

The job timeout (sometimes called the visibility timeout), how long a single run may take before the queue presumes the worker dead and redelivers, interacts dangerously with retries. Too short, and you redeliver work that's still legitimately running, producing a silent double run. Too long, and a genuinely wedged worker holds the job for an unreasonable time before anyone notices. The practical rule: set the timeout to roughly the P99 observed execution time plus a 50, 100% safety margin, and make sure it's shorter than the retry budget's total elapsed time ceiling.

The whole apparatus rests on one assumption that must be stated explicitly: retrying a job is only safe because the job is idempotent. Every retry budget number you pick implicitly assumes a second (or fifth) run is harmless. If it isn't, the correct fix is to make the job idempotent first (Level 4), not to tune retry knobs and hope. There's a subtler wrinkle too: a ten step job that fails on step seven has already run steps one through six, if a retry re runs the whole job from scratch and those early steps aren't idempotent, the retry itself corrupts data. This is exactly the problem Level 7 solves with re entrant, checkpointed job design.

Prove it: Write a retry policy spec for one job: the error classification table, the backoff schedule with jitter, the max attempts and/or time budget, the per run timeout, and one sentence stating why the policy is only safe because the job is idempotent.

Level 6, Poison Pills and the Dead Letter Queue.

Capability: Contain poison pill jobs with a monitored, replayable dead letter queue and a triage workflow.

Concepts in this level's cluster: the poison pill and its four common shapes; head of line blocking vs. unbounded retry as the two uncontained failure modes; the DLQ as an operational surface (inspectable, monitorable, alertable, replayable, not a graveyard); the triage loop (bad data / resolved outage / worker bug); why replay is only safe because the job is idempotent.

Teaching.

Some jobs are not transiently failing, they're poison: a job that will never succeed no matter how many times it's retried. The four common shapes: a malformed payload that throws on parse every time; a deleted or invalid record the job depends on that will never come back; a permanently rejecting downstream (an HTTP 400/422, "I understand your request and it's wrong," as opposed to a 503 that means "try later"); and a bug on a specific input, code that's fine 99.9% of the time but crashes reliably on this one payload.

Left uncontained, a poison pill produces one of two failure modes depending on the queue's ordering model. In an unordered queue: unbounded retry, the job cycles claim/fail/backoff/redeliver forever, wasting workers and money with no observable signal that anything's wrong. In an ordered or entity scoped queue (where job N+1 can't be processed until job N is acked): head of line blocking, the poison pill sits at the front and stalls every job behind it, so an entire stream goes silent even though only one message is bad.

The retry budget from Level 5 stops the first failure mode; the dead letter queue (DLQ) stops the second. Once a job exhausts its budget, instead of vanishing or looping, it moves to a separate holding pen off the hot path, quarantined, so the main queue keeps flowing. But the critical, most often missed ingredient: the DLQ must be watched. Think of it as an inbox, not a morgue. It needs four properties: inspectability (you can read the original payload and the failure reason, not just "an error occurred"); monitorability (a metric on depth and, more importantly, rate of growth, ten stable dead letter jobs is fine, ten in five minutes is an active incident); alertability (a threshold that pages someone while the problem is still small and diagnosable, not after it's a hundred thousand items deep); and replayability (a tested path to re enqueue a fixed job onto the main queue).

The triage loop, applied to every job that lands in the DLQ: read the failure and its metadata (payload, error, attempt count, timestamps), then classify the root cause into one of three buckets, bad data (drop the job if irrelevant, or repair the data and replay), resolved downstream outage (replay directly, no code change needed, the cleanest case), or bug in the worker (fix the bug, deploy, confirm it's live, then replay, never replay before fixing, or you'll watch the same jobs march straight back into the DLQ).

The thread that ties this back to Level 4: replay is only safe because the job is idempotent. Re enqueuing a dead lettered job means re running work that may have partially executed before it died. If the job isn't idempotent, replay corrupts data exactly the way an uncontrolled retry would, a duplicate charge, a duplicate email, a double inventory decrement.

Prove it: Design the dead letter handling for one queue: the move to DLQ condition, the metadata a dead job carries, the alert (metric + threshold), the replay procedure, and the three way triage checklist (drop / fix and replay / repair data and replay).

Level 7, Designing Jobs So a Retry Can't Corrupt Data.

Capability: Design multi step jobs to be re entrant, and solve the dual write problem with a transactional outbox.

Concepts in this level's cluster: partial failure as the normal case; re entrancy via natural idempotency and guarded checkpoints; ordering steps so the riskiest/most irreversible effect is last; the dual write problem; why a commit and a network publish cannot be made atomic; the transactional outbox and its relay.

Teaching.

The mental model most developers carry, a job starts, runs every step, finishes, is only one of many outcomes, and in a production system running at volume it isn't even the most common one over time. Workers get killed mid deploy, machines get preempted, downstreams time out, visibility timeouts expire while a worker is still mid flight. Every one of these causes the queue to redeliver the job, and it restarts from the top, if you were on step four of five when you died, steps one through three run again. Partial failure is the normal case, not the exception, and job design has to assume it from the first line.

A job is re entrant when starting it over from the beginning, at any point, is safe. Two mechanisms give you this. Natural idempotency (Level 4) needs no extra machinery: a status update to a fixed value, an upsert, a delete by ID can run any number of times harmlessly. Guarded checkpoints cover everything else: before executing a non idempotent step, check whether a completion record for it already exists; if so, skip; if not, execute the step and write the completion record in the same atomic operation. The check and record must be atomic, commit "this step happened" at the same moment you commit the step's effect, or a crash between the two leaves the step done with no evidence, and the next run re executes it. A practical checkpoint key: (using the job's stable logical identity, not a fresh per execution ID).

Within a re entrant job, ordering matters: put cheap, reversible, naturally idempotent steps (reads, validation) first, and expensive or irreversible effects (external API calls, charges, publishes) last, each guarded by its own idempotency key. The reasoning: a crash re runs everything from the top, so the steps most likely to be re executed are the early ones, make those cheap. Putting the dangerous step last also minimizes the blast radius of the worst case: if you do end up calling an external service twice, at least all of your own internal state has already committed consistently.

The sharpest version of partial failure is the dual write problem: writing to your database and then separately publishing a message (or calling an external API) as two non atomic operations. A crash between them leaves the two permanently out of sync, your database says "shipped" but nobody downstream ever heard about it, or vice versa. There is no ordering trick that fixes this, because a database commit and a network publish are fundamentally different kinds of operations that cannot be made to succeed or fail together, not without heavyweight, rarely used distributed transaction machinery.

The escape is the transactional outbox: instead of publishing directly, your business logic inserts a row describing the intended side effect into an outbox table, in the same database transaction as the state change it corresponds to. Both commit together or neither does, because now both are local database operations, genuinely atomic. A separate process, the relay, polls the outbox for unsent rows, publishes each one, and marks it sent with a conditional update  so a crash mid relay just causes a harmless re publish rather than a double mark. This makes the publish at least once, which means, just like everywhere else in this guide, the consumer of those events must be idempotent on its own. The outbox solves the dual write inconsistency; it does not make the downstream delivery exactly once.

Prove it: Rewrite one multi step job to be re entrant: list steps, mark each idempotent or guarded with its key, show the worst crash point surviving a re run. Then redesign one dual write with a transactional outbox: the outbox row's contents, what commits together, and how the relay publishes idempotently.

Level 8, Scheduling and Cron Hygiene.

Capability: Run scheduled/cron jobs safely under overlap, missed ticks, and clock hazards.

Concepts in this level's cluster: overlap and the expiring distributed lock; missed tick policy (skip / run once / backfill); window idempotency; clock drift, "every 24h" vs. "at 02:00 local," and DST hazards; separating scheduling (enqueue only) from work.

Teaching.

Periodic jobs add a new failure axis on top of everything so far: time. A naive cron firing every five minutes will, if a run takes longer than five minutes, start the next tick before the first finishes, an overlap, with two copies racing on the same data. This isn't fixed by idempotency of sequential re runs; two concurrent copies are interleaving reads and writes against the same state simultaneously. Overlap also happens across hosts: if your app runs on three instances and each has its own scheduler, you may get three fires per tick, every tick.

The standard fix is an expiring distributed lock (lease): before doing work, acquire a well known lock; if another runner already holds it, walk away. The critical, most often omitted detail is that the lock must expire, if the holder crashes without releasing it, an unbounded lock blocks the job forever, silently, until someone notices data hasn't refreshed in days. Size the expiry to comfortably exceed the worst case honest runtime (a common heuristic: two to three times the P99 observed runtime), too short an expiry and a second runner can acquire an already expired lock while the first is still legitimately working, recreating the overlap you were trying to prevent.

When a scheduler comes back up after downtime, it may find it missed one or more ticks. The missed tick policy must be a deliberate, documented choice among three options: skip (treat missed ticks as if they never happened, right for "keep doing this going forward" work like cache warming, where running four times in a row wastes effort for no benefit); run once on recovery (fire exactly once regardless of how many ticks were missed, right for edge triggered work like a daily report, where you care that it ran, not how many times it was due); or backfill (one run per missed interval, required when work is strictly additive over time, like an hourly billing aggregation, where skipping an hour means real revenue disappears from the ledger). No framework default is correct for every job; you have to choose based on what the schedule actually means for that job's business logic.

The technique that makes all of this safe is window idempotency: key the job's idempotency check not on a fresh timestamp at execution time, but on the canonical time window it covers, the calendar date for a daily rollup, the truncated five minute bucket for a finer grained one. A daily rollup for 2024 03 15 that somehow fires twice detects the existing rollup for that date and exits as a no op. Get this wrong by deriving the key from now inside the worker, and every re run generates a fresh key that never collides with anything, defeating the whole purpose.

Clock hazards compound the problem. Machine clocks drift slowly out of sync across a fleet, mostly harmless if a lock is in place, but worth knowing about. "Every 24 hours" and "at 02:00 local time" are meaningfully different specifications: the former drifts against wall clock accumulation, the latter is anchored but exposed to DST transitions, spring forward skips an hour (a job scheduled for the skipped time never fires that night), fall back repeats an hour (the job can fire twice). The standard mitigation is to schedule sensitive jobs in UTC, which has no DST transitions, and convert only at display boundaries.

Finally, the structural hygiene rule that absorbs most of this complexity: separate scheduling from work. The scheduler's only job is to acquire the lock, compute the time window argument, enqueue a job, and release the lock, it should never do the actual heavy work inline. That way a slow or failing job never wedges the scheduler, and the "work" part gets all the retry/idempotency/DLQ machinery you already built in earlier levels, for free.

Prove it: Design one recurring job's scheduling: the lock/lease and its expiry, the explicit missed tick policy and why it's safe given window idempotency, the time window key, the split between scheduler tick (enqueue only) and worker (do the work), and one clock hazard your design tolerates.

Level 9, The Exactly Once Boundary.

Capability: State precisely what "exactly once" can and cannot mean; design the effectively once dedup layer.

Concepts in this level's cluster: the Two Generals problem formalized; exactly once delivery as impossible vs. exactly once effect ("effectively once") as achievable; the dedup store (key, backing store, atomicity); the retention window trade off and late duplicate behavior; system boundaries, where your idempotency ends and the provider's/consumer's begins.

Teaching.

Level 3 introduced the Two Generals problem informally; here it becomes load bearing. Exactly once delivery over an unreliable network is provably impossible, any handshake protocol has a final message whose receipt the sender can never confirm. When a broker claims "exactly once," what's almost always meant is something narrower: an internally atomic read process write loop within the broker's own storage (e.g., consume and produce inside one system's transaction). The moment a side effect leaves that closed loop, a database write, a payment API call, an email, the guarantee evaporates at the boundary.

What is achievable is exactly once effect, called effectively once, built from three ingredients you already have: at least once delivery (the queue never silently drops work, the default for essentially every production queue), idempotent processing (Levels 4 and 7, the internal state converges to the same value no matter how many times the job runs), and deduplication, the active ingredient that's new here. Idempotent processing alone is necessary but not sufficient: it guarantees your database ends up correct on a repeat, but it doesn't by itself stop a repeat from firing an external side effect a second time. Dedup is the filter that catches the repeat before any effect, including external ones, fires again.

The dedup store has three parts you must specify together. The key: a stable identifier set once by the producer at enqueue time and carried in the payload, never computed independently by different worker instances, because they might disagree, and never recomputed per attempt, because it must match the value stored on the first delivery. The store: a unique index on a processed jobs table (transactionally coupled to other DB writes, good when the effect is also a DB write), a Redis SETNX (fast, but not transactionally coupled to your relational DB), or a dedicated dedup table (gives you visibility and easy TTL management). Whichever you choose, check and record must be atomic, the same uniqueness constraint discipline from Level 4, because concurrent workers processing the same redelivered job is a real scenario, not a hypothetical.

The retention window, how long you remember a key, is a genuine trade off, not a formula. Remember forever, and the dedup store grows unbounded, eventually becoming a storage and query performance problem. Expire too soon, and a genuinely late redelivery (a job that sat in a DLQ for a week before manual replay, say) arrives after its key has expired and slips through as if fresh. Size the window against your maximum realistic re delivery delay across every source, retry budget's max elapsed time, DLQ replay SLA, manual replay turnaround, with a safety multiplier, weighed against storage cost. When in doubt, be generous: storage is cheap, a duplicate charge is not. And decide explicitly what happens to a late duplicate that does slip past the window, for purely internal effects, natural idempotency or an upsert usually saves you; for external effects, there is no automatic safety net, and you need either the provider's own idempotency mechanism or an explicit "have I already done this?" check against your own records.

The final, most commonly misunderstood piece is system boundaries: your idempotency guarantee ends at your edge. When your job calls an external payment or messaging API, many of them offer their own idempotency key header ( or similar), pass your stable key through it; if they don't offer one, you must fall back to a local "already did this?" check against your own records. And critically: your at least once output is someone else's at least once input. Any downstream consumer of your events must run its own dedup, your idempotency does not propagate automatically across a queue boundary or an outbox relay. Well designed event pipelines stamp every event with a stable ID precisely so each hop can deduplicate independently.

Prove it: Write a one page effectively once design for one critical effect: why exactly once delivery is impossible here, the three ingredients (at least once source, idempotent processing, dedup store with key/store/retention window and late duplicate behavior), and every system boundary crossing with whose mechanism covers it.

Level 10, Designing and Defending the Whole Pipeline.

Capability: Compose every mechanism into one pipeline and defend its failure behavior, including accepted residual risk.

Concepts in this level's cluster: substrate choice on the merits (Redis backed, database backed, managed broker, log based); observability signals (queue depth, oldest job age, processing latency, retry rate, DLQ growth); SLOs for "eventually"; backpressure (concurrency limits, bounded queues); the failure mode to mechanism table; naming accepted residual risk with a revisit trigger.

Teaching.

Level 10 introduces no new mechanism, it's composition. You're the conductor, not another instrument builder: every tool (queue, retries, idempotency, DLQ, scheduling, outbox, dedup) was built in earlier levels, and the job now is making them enter at the right moment, without one drowning another, with a rehearsed answer for every possible failure.

Substrate choice is made on the merits, not familiarity. A Redis backed queue gives fast, simple, at least once delivery with modest durability, right when throughput is high and rare loss is tolerable, wrong for financial or regulatory work needing audit trail reconciliation. A database backed queue gives transactional membership with your application state (the natural home for the outbox pattern), at the cost of polling latency and potential hot spot pressure at high volume. A managed broker offloads operational burden onto a provider's SLA, in exchange for network latency, cost, and vendor dependency. A log based queue (append only, replayable, consumers track their own offset rather than delete on ack) enables replay and fan out that other substrates can't, at the cost of real operational complexity (offset management, compaction). The rule of thumb: match the substrate to the durability your jobs actually need, the throughput they actually generate, and the operational skill the team actually has, in that order, not by what's familiar.

A backlog is invisible until measured, so observability treats five signals as first class infrastructure: queue depth (pending job count, rising monotonically means workers aren't keeping up), oldest job age (often more actionable than depth, a queue can have ten thousand jobs draining fine, or a hundred jobs with one stuck for forty minutes; age catches the second case), processing latency (p50/p95/p99, creeping tails often precede worker exhaustion), retry rate (a rising rate is an early warning of a struggling dependency or a new bug), and DLQ growth (rate of arrival, not just absolute count, ten items stable for a week is fine, ten in five minutes is an active incident).

An SLO for "eventually" turns a vague promise into an enforceable contract: "99% of jobs of type X complete within 5 minutes under normal operating conditions." The percentile acknowledges outliers exist; the time bound gives you a concrete alert threshold (commonly tiered, warn at 80% of the window, page at 100%); the "normal conditions" qualifier lets you be honest about degraded mode behavior without over promising.

Backpressure is the set of controls that stop unbounded work from exhausting a finite resource: a concurrency limit (a hard ceiling on simultaneous jobs, preventing memory or thread explosion when a downstream slows down), a bounded queue (capping accepted work, forcing the producer to slow down rather than accepting infinite backlog), and per job type concurrency limits (isolating one slow job class so it can't starve the others). The honest answer to "what happens under 3x traffic" has to be "degrades visibly and controllably," never "we'll process it all eventually."

The failure mode to mechanism table is the concrete record of every "what happens when X goes wrong" conversation: crash before ack becomes re delivery via visibility timeout; duplicate delivery becomes idempotency key detects and no ops; transient failure becomes backoff with jitter inside the retry budget; permanent failure becomes fail fast to DLQ; poison pill becomes bounded retries, DLQ, monitored, triaged; multi step partial completion becomes re entrant checkpoints; dual write inconsistency becomes transactional outbox; scheduled overlap becomes expiring distributed lock; missed tick becomes an explicit, window idempotent policy; late duplicate past the dedup window becomes an accepted, named residual risk; unbounded backlog becomes concurrency limit + bounded queue + oldest age alert.

And the mark of senior judgment: naming what you chose not to defend. Every real system has gaps between its mechanisms and theoretical completeness, a finite dedup window, a Redis substrate that can lose recent writes on a hard crash, a distributed lock that doesn't survive severe clock drift. The discipline isn't pretending these gaps don't exist; it's naming each one plainly, explaining why it's acceptable given current cost/probability/business value trade offs, and stating the specific, observable trigger that would force you to revisit it. A residual risk section that takes two minutes to write means something was skipped.

Prove it: Produce an end to end design dossier for one non trivial pipeline: substrate choice with justification; per job retry/idempotency/DLQ specs; scheduling design for recurring work; outbox for any state change plus emit step; the effectively once dedup design for critical effects; an observability section (signals, SLO, alerts); a failure mode table; and a written defense of accepted residual risks with revisit triggers, the kind you could present to a skeptical principal engineer.

Glossary.
Acknowledgement (ack), the signal a worker sends after finishing a job so the queue can delete it; the gap between finishing work and the ack landing is why crashes cause re delivery.
Asynchronous, the caller is told "accepted, I'll handle it later" and walks away with a ticket rather than waiting for the finished result.
At least once, a delivery guarantee that never silently drops a job but may execute it more than once; the default for almost every production queue.
At most once, a delivery guarantee that acks before doing the work, so a crash drops the job but never repeats it.
Backfill, running a scheduled job once per missed interval rather than skipping or collapsing them.
Backpressure, bounding concurrency and queue size so a traffic spike or slow downstream degrades gracefully instead of growing unbounded.
Blast radius, how much damage a wrong outcome (duplicate run, unhandled failure) causes in practice.
Checkpoint, a durably recorded marker of progress in a multi step job, so a re run resumes rather than restarts.
Clock drift, the gradual divergence of machine clocks across hosts, a hazard for time based scheduling.
Concurrency limit, a configured cap on simultaneous job execution; a primary backpressure control.
Cron, a time based scheduler firing at fixed intervals or times; says "fire at this time," not "fire once per missed interval."
Daylight saving (DST) hazard, a clock transition that skips or repeats an hour, causing a job to fire zero or twice on the affected night.
Dead letter queue (DLQ), a monitored holding area for jobs that exhausted their retry budget; must be inspectable, alertable, replayable.
Deduplication (dedup), recognizing a repeated unit of work and dropping it so its effect lands once.
Dedup store, durable storage (unique index, Redis SETNX, dedicated table) recording seen idempotency keys.
Delivery semantics, the formal guarantee a queue gives about repeat delivery: at most once, at least once, or mythical exactly once.
Distributed lock, a lock held across processes/machines ensuring only one instance runs a job at a time; must have an expiry.
Dual write problem, writing to a database and then publishing/calling externally as two non atomic operations; a crash between leaves them inconsistent.
Durability, enqueued work surviving crashes and restarts because it's persisted, not held only in memory.
Effectively once, the achievable substitute for exactly once delivery: at least once delivery + idempotent processing + deduplication.
Enqueue, placing a serialized job onto the queue, performed by the producer.
Exactly once delivery, the impossible guarantee that a message is delivered precisely once over an unreliable network (Two Generals problem).
Exponential backoff, a retry strategy multiplying the wait between attempts by a fixed factor to give a dependency room to recover.
Fail fast, abandoning a job immediately on a permanent error instead of wasting the retry budget.
Fire and forget, launching work with no durability, tracking, or retry; not a real queue.
Head of line blocking, a single failing job at the front of a strictly ordered queue stalling everything behind it.
Idempotency, the property that running an operation more than once has the same effect as running it once.
Idempotency key, a stable, unique identifier naming one unit of work so repeats can be recognized and no op'd.
Jitter, randomized variation added to retry delays so many simultaneously failed jobs don't retry in lockstep.
Job, a serialized description of work: a name plus arguments, not a live object.
Job lifecycle, enqueued becomes running becomes completed/failed becomes acknowledged/removed.
Job timeout, the max wall clock time a run is allowed before the queue presumes the worker dead and redelivers.
Latency, the delay a user experiences waiting for a response; inflated by doing slow work inline.
Log based queue, a queue storing work as an append only, replayable log; consumers track their own position.
Managed broker, a hosted message queue service, trading operational burden for cost and vendor constraints.
Missed tick, a scheduled fire that didn't happen because the scheduler was down.
Naturally idempotent, an operation (set to value, upsert, delete by ID) safe to repeat with no extra machinery.
No op, a duplicate attempt that detects the work was already done and returns the prior result without re applying the effect.
Oldest job age, how long the longest waiting job has sat in the queue; a leading indicator of backlog trouble.
Outbox (transactional outbox), a table written in the same transaction as a state change to record intent to emit a side effect, later published by a relay.
Partial failure, the normal condition of a multi step job crashing partway through.
Payload, the serialized arguments a job carries; should be small and carry identifiers, not loaded objects.
Permanent failure, an error retrying cannot fix; should be failed fast and dead lettered.
Poison pill, a job that can never succeed regardless of retries.
Producer, the code (typically a request handler) that enqueues a job.
Queue, durable storage holding pending jobs.
Queue depth, the count of jobs currently waiting; a first order backlog signal.
Re delivery, the queue handing the same job to a worker again after a missing ack.
Re entrant, a job designed so restarting it from the beginning at any point is safe.
Redis backed queue, a queue substrate using Redis for fast, at least once delivery with modest durability.
Relay (dispatcher), the process reading the outbox and publishing events at least once, marking them sent idempotently.
Replay, re enqueuing dead lettered jobs after the underlying cause is fixed; safe only if the job is idempotent.
Request/response cycle, the synchronous handling of a web request that should stay fast.
Retention window, how long the dedup store remembers a seen idempotency key.
Retry budget, a hard ceiling on attempts and/or elapsed time before a job is declared permanently failed.
Serialization, converting a job's name and arguments into a storable, transmittable form.
SLO for "eventually", a stated, measurable bound on how long a job may sit before it's a problem, backed by an alert.
Substrate, the underlying technology backing the queue (Redis, DB table, managed broker, log).
Synchronous, the caller waits for the real, finished result before proceeding.
Thundering herd, many workers/clients retrying simultaneously, re overwhelming a recovering dependency.
Transient failure, a temporary error a later retry has a real chance of succeeding past.
Triage, the loop of reading a failed/dead job, classifying its cause, and deciding drop / fix and replay / repair data and replay.
Two Generals problem, the classic result proving reliable agreement is impossible over an unreliable channel.
Uniqueness constraint, a database constraint making a second insert of the same key fail atomically, resolving concurrent duplicate runs to one winner.
Upsert, an insert or update keyed by a unique identifier; the canonical naturally idempotent write.
Visibility timeout, the interval a claimed job is hidden from other workers; expiry without an ack triggers re delivery.
Web worker, a process serving HTTP requests; tying it up with slow inline work reduces concurrent request capacity.
Window idempotency, keying a scheduled job's idempotency check on its canonical time window rather than execution time timestamp.
Worker, a long running process that pulls jobs off the queue and executes them.


Part 5. Work Leaves The Request.

L01, Work That Leaves the Request.
The deal you make when you defer work: you give the user a ticket instead of a finished product, and in exchange you get responsiveness, resilience, and a place to retry.

Tier: Beginner Lesson handle: A half page split of one real endpoint into the part that must happen before the response and the part that can happen after, naming what the user loses and the system gains for each deferred piece.

Intuition.

Picture a coat check at a busy restaurant. You walk in on a cold night, hand your coat to the attendant, and receive a small numbered ticket. The attendant doesn't hold you there while they find a hanger, walk to the back, organize the rack, and log the item. They take your coat, hand you the ticket, and you're already walking to your table. Later, after dinner, after dessert, after you've completely forgotten about the coat, you hand the ticket back, they disappear for thirty seconds, and your coat reappears.

That ticket is everything. It is a durable promise: "I have your thing. You can leave. Come back with this and we'll settle up." The restaurant gains a fast, predictable check in experience no matter how busy the coat room gets. You gain your evening back. The trade is that you don't have your coat right now, but you almost certainly don't need it right now either.

Software systems make the same trade all the time, and the reasoning is identical. A user clicks "Submit order." They do not need the confirmation email to arrive before the page loads. They do not need the fraud score recalculation, the warehouse inventory decrement, the analytics event, or the search index update to complete before you say "thank you." They need to know their order was received. That's the ticket. Everything else can happen in the coat room.

The opposite approach, standing at the counter until every step finishes, is called synchronous work. The attendant holds you there while they walk to the back, count inventory, file paperwork, and cross reference the coat care instructions. When the restaurant is quiet this works fine. When it's busy, a line forms. When someone's coat has an unusual lining that requires special handling, everyone behind them waits. The worst case is that the attendant disappears for five minutes and comes back to say "Sorry, we had a small fire in the coat room, your coat is gone, and also the twelve people behind you have been standing here this whole time."

This is the core insight of Rung 1: slow work and fragile work do not belong in the request/response cycle. This lesson explains why, draws the line between what must stay synchronous and what can be deferred, and gives you a concrete tool for making that call on your own endpoints.

What's Actually Happening.

The cost of inline work.

When a web server receives a request, it hands that request to a web worker, a process (or thread, or coroutine, depending on the runtime) that does the work and sends the response back. That worker is occupied from the moment it picks up the request until the moment the response is sent. It cannot serve other requests while it is busy with this one.

This creates three distinct costs when work is done inline:

The user waits. Latency is the delay a user experiences between taking an action and getting a result. If your endpoint takes 800 milliseconds because it sends an email, generates a PDF, and calls two third party APIs, the user stares at a spinner for 800 milliseconds. On a mobile connection, or a slow third party, that becomes two seconds, then five. Users have very low tolerance for latency. Every extra millisecond of inline work is a millisecond the user is watching a loading indicator.

The web worker is tied up. Your server has a finite pool of workers. If each request takes 800 milliseconds instead of 50 milliseconds, your server handles roughly sixteen times fewer requests per second. This is not a theoretical problem, it is the most common path to "the site got slow under load." The slow operation did not just affect the user who triggered it; it affected every user who arrived while that worker was occupied. The slow work multiplies into reduced capacity across the board.

The work dies with the request. A web request has a lifecycle: it starts, it runs, and then it ends, one way or another. If the user closes their browser tab, the request is often cancelled. If the server restarts during the request, the work stops. If a downstream service hangs and you have no timeout, the worker hangs too. Any work you have done so far inside that request may be lost, partially done, or left in an inconsistent state. There is no inherent mechanism for the server to resume where it left off. Inline work has no durability, it lives only as long as the request lives.

These three costs, user latency, worker capacity, and the fragility of in process work, are the reason background job systems exist.

Synchronous vs asynchronous as a spectrum, not a binary.

It is tempting to divide the world into "sync" and "async" as if they were separate modes you flip between. In practice, nearly every endpoint is a mixture, and the question is not "should this endpoint be async?" but "which steps of this endpoint can be deferred, and which cannot?"

Synchronous means the caller waits for the real result. You ask a question, you receive the answer, the conversation moves on. Standing at the counter until your coat reappears is synchronous. It is appropriate when the caller needs the result to proceed, they cannot do the next thing without it.

Asynchronous means the caller is told "accepted, I'll handle it later" and walks away with a ticket, rather than waiting for the finished result. The caller proceeds with what they know: the ticket. This is appropriate when the caller can make progress without the finished result.

The key insight is that many actions the user takes have some synchronous requirements and some deferrable work bundled together. Consider a user submitting a comment on a blog post:
Must be synchronous: validating that the comment is not empty, checking that the user is authenticated, saving the comment text to the database so it appears on the page immediately, returning the saved comment in the response so the UI can render it without a page reload.
Can be deferred: sending an email notification to the post author, updating the "comment count" denormalization on the post record, running the comment through a spam filter, recording the analytics event, triggering a webhook to notify subscribers.

The user clicking "post comment" needs to see their comment appear. They do not need to know whether the email notification succeeded. The post author receiving the email five seconds later rather than immediately does not affect the commenter's experience at all. The spam filter can quietly delete or flag the comment after the fact. None of the deferred steps change what the user sees in the next two seconds.

There is an important category that looks like it could be deferred but cannot: work the user is watching. Payment authorization is the clearest example. The user has entered their card number and clicked "pay." They are staring at the screen. They need to know, right now, before they close the tab, whether the payment went through. Deferring payment authorization to a background job and immediately returning "success" is not just dishonest; it can result in unfulfilled orders, customer confusion, and non trivial chargebacks. Same with authentication: checking whether a login token is valid must happen synchronously because the result of that check determines what you show the user.

The test for whether something must be synchronous is: does the user need this result in order to proceed, and would giving them a false answer cause real harm? If yes, it must be synchronous. If the user can proceed with a ticket, it can be deferred.

Deciding whether a step can leave the request/response cycle.

"Accepted" is a real answer.

HTTP has a status code for exactly this situation. The specification says it means "the request has been accepted for processing, but the processing has not been completed." This is not a workaround or a hack, it is a first class semantic in the protocol.

When you respond with a, you are making a contract with the caller: "I have received your request. I am not telling you the work is done; I am telling you I have committed to doing it." The body of a typically contains enough information for the caller to check back: an ID, a status URL, maybe a human readable note.

This matters because there is a real difference between a and a. A says "here is the result." A says "here is a ticket." Clients that understand this difference know they cannot treat a as final, they know the system will do more work. Systems that respond when they mean are making a false promise: they're handing the user a coat when they actually just took a ticket. If the background work later fails, the user was misinformed.

You don't have to use HTTP everywhere, some contexts use long polling, webhooks, or other notification mechanisms. But the semantic is important regardless of the transport: a promise of work is a different thing from the finished work, and you should communicate clearly which one you're returning.

The Workflow (copy this).

Use this four step process every time you look at an endpoint and want to decide what stays inline and what gets deferred.

Step 1: List every distinct action the endpoint takes.

Write them out as a flat list, granularly. Don't bundle "process the order", break it into: validate fields, check stock, charge card, write order to database, send confirmation email, decrement inventory, notify warehouse, record analytics event. The more granular, the clearer the split.

Step 2: Mark each step as "must before response" or "can be after."

Apply the test from the section above: does the user need this result to proceed, and would giving them a false answer cause real harm? If yes: must before. If not: can be after.

Also ask: is this step a prerequisite for another must before step? If validation must happen before the database write, and the database write is must before, then validation is also must before, regardless of its own characteristics.

Step 3: For each can be after step, name the user visible consequence of doing it later.

This is the step most people skip, and it is the most important one. Every deferred step changes something from "it happened during the request" to "it happened eventually." You need to be honest about what that means.
"The confirmation email arrives a few seconds late.", Usually fine.
"The inventory count will show the old number until the background job runs.", Potentially confusing; might need a UI note.
"The user sees 'Payment processing.' and then gets a separate notification.", Requires clear UX communication.
"The search index won't reflect the new item for up to thirty seconds.", Fine, but document it.

Some of these are trivial. Some are product decisions. Naming them makes the decision explicit.

Step 4: Decide what the response says now.

Given what you are deferring, what can you truthfully say in the response? Write it out. If you are deferring the email, you can say "Order received." If you are deferring payment confirmation, you cannot say "Order placed", you can only say "Payment pending." If you are deferring the fraud check, you can say "Order accepted for processing" (a style response) and later notify the user if the order is rejected.

The response should be honest about the state of affairs at the moment you send it. Not the state you hope will be true in ten seconds.

Produce the Artifact.

Here is the before/after split note template. Fill one out for any endpoint you are examining.

Work through this template slowly the first few times. The discipline of writing down the user visible consequence of each deferral is what catches the mistakes, the cases where you were about to defer something the user actually needs right now.

Pitfalls.

Pitfall 1: Deferring something the user actually needs synchronously.

The tell: the user clicks a button, sees "Success!", and then something that should have happened. doesn't, or they have to refresh, or wait, or call support. Classic example: deferring the step that validates uniqueness (like a username), showing the user success, and then failing the validation in the background. The user chose a username, moved on, and later discovers they don't have an account.

Fix: apply the test rigorously, does the user need this result in order to proceed, and would a false answer cause real harm? Validation almost always must be synchronous. Uniqueness checks, authorization checks, payment authorization, and anything the user is explicitly watching must stay inline.

Pitfall 2: Fire and forget with no durability.

The tell: the code looks like background processing, maybe a raw thread, a setTimeout, a process.nextTick, a Task.Run, but there is no persistent record of the work anywhere. If the server restarts, the work is gone. No error is raised, no retry occurs, no one notices.

Fix: understand that fire and forget is not a background job system; it is a gamble. Work that matters must be persisted before you defer it. This means writing to a durable queue, a system that stores the job to disk (or a database) so that a restart doesn't lose it. A raw thread in your web server process is not durable. It lives only as long as the process lives. Durability is not optional for work that matters.

Pitfall 3: Doing the deferral with in process threads instead of a real queue.

The tell: the "background job" is a thread spun up inside the web request handler. The job shares memory with the request, it competes for the same CPU, and it dies if the process dies. It also provides no backpressure, if ten thousand requests all spin up background threads at once, the server is doing ten thousand things simultaneously.

Fix: move work to a separate process (or service) that reads from a durable queue. The web process's job is to enqueue the work and return a response. A separate worker process reads the queue and does the work. This separation is what gives you durability, retry, backpressure control, and independent scalability. The queue is the handoff point.

Pitfall 4: Assuming async means faster total work.

The tell: someone decides to make a slow endpoint "faster" by making it asynchronous, and then is confused when the total elapsed time (from request to fully complete work) hasn't decreased.

Fix: be precise about what async improves. Async does not reduce the amount of work. It does not make the underlying operations faster. It reduces latency as the user experiences it, the time the user waits before getting a response. The coat check doesn't speed up coat storage; it speeds up your dinner. The total time the coat spends moving from your hand to the rack is the same. What changed is that you're not standing there watching it. Async is a UX and capacity optimization, not a compute optimization.

Pitfall 5: Leaking request context into deferred work.

The tell: the background job captures a reference to a request object, a database transaction, a logger that's tied to the request trace, or a security context that expires when the request ends. The job runs later and something is null, expired, or wrong.

Fix: deferred work must be self contained. The job should carry only serializable, stable data, IDs, primitive values, maybe a small payload. It should open its own database connections, use its own logging context, and re fetch anything it needs from storage. The request context is gone by the time the job runs. Treat the job as a completely separate program that happens to know an ID.

Pitfall 6: No acknowledgment to the user that something will happen later.

The tell: the response says "Done!" but it means "submitted for later processing." The user expects the thing to be done; it isn't. When they refresh and it's still not done (maybe the job is queued, maybe it failed), they're confused and frustrated.

Fix: be honest in the response. Use language that reflects the actual state: "Your request has been received and will be processed shortly." Give them a way to check: a job ID, a link to a status page, a note that they'll receive an email when it's complete. The semantic exists for exactly this reason. Use it, or at minimum, use language that communicates the same thing.

Terms Used.
Synchronous, the caller waits for the real result. The request doesn't complete until the work is done and the answer is ready. Every web endpoint starts synchronous; the question is whether all its work must stay that way.
Asynchronous, the caller is told "accepted, I'll handle it later" and walks away with a ticket, rather than waiting for the finished result. The caller proceeds without needing the completed output.
Request/response cycle, the synchronous handling of a web request that should stay fast. It spans from when the server receives the request to when it sends the response. Slow work done here delays the response and ties up the web worker.
Web worker, a process serving web requests. Tying it up with slow inline work reduces the requests it can handle concurrently. A common source of throughput problems under load.
Latency, the delay a user experiences between taking an action and receiving a response. Doing slow work inline directly inflates latency. It is one of the primary reasons to defer work.
Durability, the property that enqueued work survives crashes and restarts because it is persisted, not held only in memory. An in process thread has no durability. A database backed or disk backed queue does.
Fire and forget, launching work with no durability or tracking. Not a real background job system, since the work is lost on crash. Appropriate only for work where loss is acceptable (usually: nothing in a real production system).

Going Deeper.

Read:
The HTTP specification's description of is worth reading in full, it is concise and makes the semantics clear. It specifically notes that there is no obligation for the server to complete the work at all, and that the status message should describe the current state and a pointer to a status monitor.
Look for writing on the "async API" pattern: the idea of polling a status endpoint after receiving a. This is the standard complement to the response side of what this lesson covers.

Practice:
Take three endpoints from a project you know, ideally ones that feel a little slow or a little fragile. Run each one through the four step workflow. Produce the split note template for each. Notice which steps cause the most uncertainty; those are usually the ones worth spending extra time on.
For each endpoint, write out what the response would say if you deferred everything you identified as deferrable. Is that response honest? Does it communicate enough?
Find one endpoint where you currently have fire and forget work (a thread, a scheduled task, a setTimeout) and name what would be lost if the server restarted right now. That is the gap durability fills.

Bridge to Rung 2:
Once you have decided that work can leave the request, a new question immediately appears: where does it go, and who runs it? You have a ticket, but what holds the coat? Rung 2 introduces the anatomy of a queue and a job: what a queue actually is (a durable, ordered list of pending work), what a job is (a serialized description of work, a name and some arguments), who puts work on the queue (the producer, usually the request handler), and who takes it off (the worker, a separate long running process). The lifecycle of one job from enqueue to completion is the foundation everything else in this guide builds on.


Part 6. Queue And Job Anatomy.

Anatomy of a Queue and a Job.
The job is a written description, not the ingredients: understanding the four moving parts of any background job system, producer, queue, worker, and job, and why a job carries an ID rather than a loaded object.

Tier: Beginner Lesson handle: A labeled lifecycle diagram (producer becomes queue becomes worker claims becomes running becomes completed failed becomes acknowledged) annotating who performs each transition and where it lives, plus one sentence on why the payload carries an ID.

Intuition.

Picture a busy Saturday night at a restaurant with an open kitchen. There is a waiter taking orders at the tables, a long metal rail above the pass through, and a line cook working the grill.

When a table orders a steak, the waiter does not carry raw ingredients to the kitchen or personally sear anything. Instead, the waiter writes a ticket, table four, ribeye, medium rare, sub the fries for a salad, tears it off the pad, and clips it to the rail. Then the waiter turns around and takes care of table seven. The waiter's job is done. The order exists as a piece of paper.

The line cook, at their own pace and in their own rhythm, pulls the oldest ticket off the rail, reads it, and gets to work. When the plate is up, the cook calls it out and the ticket comes down. If the cook disappears mid service, called away, fire drill, whatever, the ticket stays on the rail. Another cook picks it up later.

This is exactly how a background job system works.

The waiter is your producer: the code that decides something needs to happen and writes it down. The ticket is your job: a written description of the work, not the live state of the table or the raw ingredients. The rail is your queue: a durable, ordered place to hold tickets until someone is ready to work on them. The line cook is your worker: a separate process that reads tickets and executes them.

Notice a few things that are baked into this analogy. The waiter and the line cook work at different times, in different physical positions, and have no direct conversation. The ticket must contain everything the cook needs to know: it cannot say "do whatever I was thinking when I wrote this." The rail persists even if the kitchen empties out at 2 AM, tickets do not evaporate. And if you hire three line cooks, they all read from the same rail independently. Nothing in the system requires exactly one cook.

Every production background job system, whether you are using BullMQ with Redis, Sidekiq with Redis, a database backed queue, or a managed broker, is built on these same four parts. The vocabulary differs; the structure does not.

What's actually happening.

The four parts.

Producer is the code that creates and enqueues jobs. In a web application this is almost always a request handler, the route that handles an HTTP POST, the event handler that fires when a record is saved. The producer does very little: it constructs the job's name and arguments, hands it to the queue client, and moves on. It does not wait for the work to complete. It does not care which worker will process the job, or when. Its job is simply to place an order.

The producer runs inside your web process, in your request lifecycle, on the machine serving the current HTTP request. It has access to your in memory state, your database transaction, the current user's session, the authenticated request context, all the things that exist right now, in this process, for this request. Make a mental note of this: that context will not exist when the worker runs.

Queue is the durable storage layer that holds pending jobs between the moment they are enqueued and the moment a worker claims them. "Durable" is the key word, the queue must survive a crash. A background job system that holds pending work only in memory is not a queue; it is fire and forget, and fire and forget means the work disappears if the process dies.

Most queues you encounter in practice are backed by one of two substrates. The first is Redis, a fast, in memory data store that can persist to disk. Libraries like BullMQ (Node.js) and Sidekiq (Ruby) use Redis this way: jobs are stored as serialized entries in a Redis data structure, and Redis's persistence options (append only file or periodic snapshots) provide durability. Redis backed queues trade some durability guarantees for speed and operational simplicity. The second substrate is a database table, your existing Postgres or MySQL instance. You write a row per job, with a status column and a claimed at timestamp. This is slower than Redis but gives you extremely strong durability and ACID guarantees you already trust. Managed brokers (cloud services built specifically for messaging) are a third option. All three can be the queue; the important concept is that the queue is persistent, ordered, and accessible from any process on any machine in your fleet.

The queue does not run code. It does not understand your business logic. It stores serialized job descriptions and answers two questions: "is there a job available for a worker to claim?" and "did the worker signal that it finished?"

Worker is a long running process whose entire job is to pull work off the queue and execute it. Workers are typically run as separate processes, not your web server process, but a parallel fleet of processes often called worker dynos, sidekiq processes, consumer processes, or simply workers. You might run two of them in a small app and twenty in a high volume system. Because they are separate processes, they have separate memory. They have no access to your web server's in memory state, the current request's variables, or any database transaction your request handler had open.

A worker follows a tight loop: ask the queue for a job; if one is available, claim it; execute the job's handler function; signal completion; repeat. In most systems this loop also handles failures, if the job raises an exception, the worker signals failure and the queue marks the job accordingly.

Job is the serialized description of work. It has a name (often the name of the handler class or function, like SendWelcomeEmail or processOrderRefund) and a set of arguments that tell the handler what to act on. The job is not a live object. It is text, JSON, typically, that can be stored in Redis or a database row and reconstructed in any process at any time. This is where a lot of beginners make their first mistake, and it is worth spending time on.

The payload rule: carry an ID, not the record.

When you enqueue a job from a request handler, you have a fully loaded object right there in memory. You might have a user object with all fields, a order object with its line items already fetched, a notification object in the state it was in when the request fired. It is tempting to just serialize the whole thing and put it in the job payload. Resist this instinct completely.

Here is why. The worker will process this job later, maybe a few milliseconds later, maybe a few minutes later if the queue has depth. By the time the worker picks up the job, the state of that object in the database may have changed. The user may have updated their profile. The order may have been cancelled. The record may not exist at all, a user deletion could have cascaded. If you passed the full object in the payload, the worker is now working on a stale, potentially deleted piece of data that does not reflect reality.

Passing the ID instead solves this. The worker receives, fetches the current user from the database at execution time, and works on the authoritative current state. If the record was deleted, the worker can detect that and handle it gracefully. If it changed, the worker processes the change that is actually there. The job's payload is a pointer, not a copy.

There is a second reason to prefer IDs. The worker cannot share the producer's database transaction. This is crucial. When a request handler enqueues a job and that enqueue happens inside a database transaction, the worker may pick up the job before the transaction commits. The worker fetches the record by ID and finds nothing, because the row does not yet exist from the worker's perspective. This is a real race condition in production systems. Passing a hydrated object would hide this problem but not solve it, the worker would have a copy, but the canonical database row might still be mid commit or even rolled back. The right design is to enqueue outside the transaction (or handle the ordering carefully), and always fetch fresh.

Keep payloads small.

Related to the payload rule: the job payload should be a small, serializable set of identifiers and primitive values. Think of it as a pointer to work, not a cache of data.

Fat payloads cause two problems. First, they bloat the queue. If every job in your queue is ten kilobytes of serialized data, and you have a million pending jobs, that is ten gigabytes of storage your queue now holds, storage that your queue substrate (Redis, especially, which is an in memory store) has to accommodate. Second, fat payloads become inconsistent over time for exactly the reason described above. They are snapshots of state at enqueue time. The further into the future the worker runs, the more that snapshot drifts from reality.

A good payload is a handful of fields: a primary key or a few primary keys, an enum or string identifying what variant of work to perform, and any input values that are not stored anywhere (a plain text string the user typed that you want to process, for instance, because it is not in a database yet). Everything else should be looked up by the worker at runtime.

The lifecycle states and the foreshadowing of rung 3.

A job moves through a small number of states from birth to completion. Understanding these states is the foundation for everything you will learn about reliability in later lessons.

Enqueued is the initial state. The producer has written the job to the queue, it is persisted, and it is waiting for a worker to claim it. The job sits here until a worker is available and picks it up. Queue depth, how many jobs are in this state, is a first class operational metric. A queue that grows without bound is a system under stress.

Running (sometimes called "claimed" or "active") means a worker has pulled the job off the queue and is executing it. In most queue systems, a claimed job is hidden from other workers for a bounded period, this is called a visibility timeout. The intent is: the claiming worker should finish and acknowledge the job before the timeout expires. If it does, the job moves to the completed state. If the worker crashes, disappears, or runs too slowly, the visibility timeout expires and the job becomes visible again for another worker to claim. This is a feature, not a bug, it is how the system recovers from worker crashes. Its implications for duplicate runs are the central topic of rung 3.

Completed means the worker finished executing the job and sent an acknowledgement to the queue. The queue can now delete the job or archive it, depending on configuration. From the system's perspective, this job is done.

Failed means the worker's execution threw an error (or the job's visibility timeout expired without an ack, which from the queue's perspective looks identical). Most queue systems distinguish between a single failure, the job will be retried, and a job that has exhausted its retry budget, in which case it may be moved to a dead letter queue or simply abandoned.

A job's lifecycle, the queue cannot tell "crashed" from "finished but the ack got lost," so it re delivers.

Here is the foreshadowing that rung 3 will unpack. From the queue's perspective, "the worker crashed before acking" and "the worker ran to completion but never sent the ack" look identical. Both result in the job becoming visible again and getting re delivered to another worker. This means that in any real system, a job can be executed more than once. The queue's default behavior is at least once: it will never drop a job, but it may run it more than once. This is not a failure of the system, it is the expected, correct behavior given that networks and processes are unreliable. What it means for you, the developer, is that the work your job does must be safe to repeat. That is idempotency, which rung 4 covers in depth.

The workflow (copy this).

Follow these steps every time you introduce a new background job to a codebase. Walk through each one deliberately the first few times; it becomes instinct quickly.

Step 1: Identify the four parts in your stack.

Name them concretely. What is the producer in your system? (Usually: the route handler or service method that triggers the work.) What is the queue substrate? (Redis via BullMQ, Sidekiq, a Postgres backed table, look at your dependencies.) What is the worker process? (What command starts it? How many instances are configured?) What is the job class or function name you are about to create? Having a concrete answer to all four before you write a line of code prevents confusion about where your logic should live.

Step 2: Define the job as a name plus minimal serializable arguments.

Write out the job definition on paper or in a comment before coding it. The name should be specific enough to identify the work unambiguously: not ProcessJob but SendOrderConfirmationEmail. The arguments should be the smallest set of primitive values needed for the worker to reconstruct all context from the database. For most jobs this is one or two IDs plus maybe a string or enum indicating which variant of the work to perform.

Ask yourself: can the worker reconstruct everything it needs from these arguments alone, with no help from the producer? If the answer is no, find the ID that gives access to the missing data.

Step 3: Walk one job through every lifecycle state.

Trace the path of a single job from the moment the producer enqueues it to the moment the worker acknowledges it. For each state transition, ask: who triggers this transition? Where does it happen, in the producer process, in the queue storage layer, in the worker process? What can go wrong at this transition?

This exercise forces you to think about failure modes before they hit production. If you cannot describe what happens when the worker crashes between "running" and "acknowledged," you do not yet understand your queue library well enough to use it safely.

Step 4: Confirm the worker can reconstruct everything from the payload alone.

Write the worker handler in a way that begins by fetching or reconstructing all needed data from the database, using only the payload's identifiers. There should be no code path in the worker that relies on data passed directly in the payload beyond IDs and immutable primitive inputs. If you find yourself wanting to pass a relationship object, a list of items, or a computed value, ask whether those can be fetched by ID at execution time instead.

Produce the artifact.

Your deliverable for this lesson is an annotated lifecycle diagram showing every state a job passes through, who performs each transition, and where in the system each party lives. Below is a template. Fill in the concrete names from your own stack.

When you have filled in your stack's specifics, this diagram becomes a reference card for anyone new to the codebase who needs to understand the system's structure at a glance.

Pitfalls.

Pitfall 1: Serializing a live object or closure that can't survive process boundaries.

The tell: the job payload contains something like a database connection object, an in memory model instance with methods, a closure, or a reference to a class that is not plain data. The worker deserializes it and gets either garbage or an error about an unrecognized type.

Fix: the payload must be pure data, JSON serializable primitive values, strings, numbers, arrays, and plain objects. No class instances with methods, no database connection handles, no closures, no circular references. Before you enqueue, mentally ask: "if I JSON.stringify this and JSON.parse it back, does it contain everything the worker needs?" If no, strip it back to IDs.

Pitfall 2: Passing the whole loaded record so the worker acts on stale data.

The tell: the worker receives a full serialized record in the payload and uses it directly without fetching from the database. Bugs appear as the worker acting on data that was valid at enqueue time but has since changed, emails sent to an address the user already updated, refunds issued for an amount that was later modified, notifications for a record that was deleted.

Fix: pass the record's primary key only. The worker's first action is to fetch the current, authoritative version of the record by that key. If the record no longer exists, the worker handles that case explicitly (log and return, raise a permanent error, etc.).

Pitfall 3: Fat payloads that bloat the queue.

The tell: jobs contain large blobs of data, full document bodies, lists of all related records, pre rendered content, base64 encoded files. Queue storage (especially Redis) grows unexpectedly. Enqueue latency increases. Memory on the queue backend climbs.

Fix: treat the payload as a routing slip, not a data store. If the data is large, store it somewhere appropriate (blob storage, a database row) and put a reference to it in the payload. The worker fetches it by reference. As a rough heuristic, if your job payload is more than a few hundred bytes, ask whether most of that data is already in a table somewhere you can look up by ID.

Pitfall 4: Assuming the worker shares the producer's database transaction.

The tell: the producer enqueues a job inside a database transaction that has not yet committed. The worker fires immediately, fetches the record by ID, and finds nothing, because the row does not exist yet from the worker's perspective. This produces mysterious "record not found" errors that are hard to reproduce locally and only appear in production under load.

Fix: in the simplest case, enqueue the job after the transaction commits, not inside it. Some queue libraries provide a transactional outbox pattern that handles this properly, you write the job into a queue table inside the same transaction as your business data, and a relay publishes it after the commit. This is the canonical solution and is covered in depth at rung 7. For now, the mental model is: enqueue after commit.

Pitfall 5: Forgetting that workers are horizontally scaled, jobs run anywhere.

The tell: the job handler reads from or writes to local disk, accesses an in process cache, modifies a local file, or assumes it is the only worker running. Works fine with one worker. Produces corrupt output or race conditions with two or more.

Fix: treat the worker process as stateless and ephemeral, exactly like a web process. All state must live in shared, external storage, the database, a shared cache, blob storage. If the job handler were to run simultaneously on twenty machines, every line of it must still produce a correct result. If you cannot say that about some part of the handler, that part needs to be redesigned. This is also the root of why idempotency (rung 4) matters: with N workers, re deliveries, and concurrent runs, your handler will inevitably run more than once for the same job.

Pitfall 6: Conflating "failed" with "vanished" without understanding what the queue sees.

The tell: a job that disappeared from the queue is treated as "completed," when in fact the worker crashed before acking. The downstream effect, sending a welcome email, issuing a refund, updating a ledger, never happened, and nothing alerted anyone.

Fix: understand the difference between a job that was acknowledged (definitive completion from the queue's perspective) and a job that simply stopped being visible. Most queue systems re deliver jobs whose visibility timeout expires without an ack. If your queue does not, jobs can be silently lost on worker crash. Know which behavior your queue substrate provides. We will dig into exactly why this happens, and why it leads to duplicate runs rather than lost jobs in well configured systems, in rung 3.

Terms used.
Producer, the code (usually a request handler) that constructs a job and places it onto the queue. Runs in your web process, with access to the request context and any open transactions.
Queue, durable storage holding pending jobs, commonly backed by Redis or a database table. Persists jobs across crashes, orders them, and tracks their claim status.
Worker, a long running process that pulls jobs off the queue and executes them. Runs separately from the producer process, with no access to the producer's memory or open transactions.
Job, a serialized description of work: a name plus arguments. Not a live object. The unit a worker executes.
Payload, the serialized arguments carried by a job. Should be small and carry identifiers, not loaded records.
Serialization, converting a job's name and arguments into a storable, transmittable form (typically JSON) so the worker process can reconstruct what to do from raw bytes.
Enqueue, the act of placing a job onto the queue, performed by the producer.
Acknowledgement (ack), the signal a worker sends after finishing a job so the queue can delete it. The gap between finishing the work and the ack landing is why crashes cause re delivery.
Job lifecycle, the states a job moves through: enqueued becomes running becomes completed or failed (and acknowledged / removed).
Durability, the property that enqueued work survives crashes and restarts because it is persisted, not held only in memory.
Visibility timeout, the interval a claimed job is hidden from other workers; if the worker does not ack in time the job is re delivered.
Re delivery, the queue handing the same job to a worker again because it could not confirm completion.
Fire and forget, launching work with no durability or tracking; not a real queue, since the work is lost on crash.

Going deeper.

Read:
Your queue library's documentation on job states. BullMQ documents states including waiting, active, completed, failed, and delayed. Sidekiq's wiki covers the same lifecycle under its job processing overview. Look for the section that describes what happens when a worker dies mid job, specifically, how the library uses visibility timeouts or heartbeats to detect and recover from a crashed worker.
The section of your queue library's docs on "best practices for job arguments" or "job payload design." Most mature libraries have explicit guidance here, and the advice is consistently: pass IDs, not records.

Practice:

Write three job definitions for your current project or a toy project. For each one:
Name the job specifically (verb + noun, e.g., SendPasswordResetEmail, SyncUserToAnalytics, GenerateInvoicePDF).
Write out the payload, the smallest possible set of arguments that lets the worker fetch all the data it needs.
Trace the job through all four lifecycle states by hand: who performs each transition, what storage is involved, what can go wrong.
Check that your payload contains no loaded objects, only IDs and immutable primitive inputs.

Bridge to rung 3, what the queue does when a worker disappears mid job:

You now know the lifecycle ends with an acknowledgement. But what if the worker crashes after the job enters the running state and before it sends the ack? The queue never receives a completion signal. Most production queues handle this via visibility timeout: after a configured interval with no ack, the job is returned to the available pool and re delivered to another worker.

This single mechanism, re delivery on no ack, is why the default delivery guarantee for almost every real queue is at least once, not exactly once. The queue will never lose your job (provided it is durable), but it may run it more than once. Rung 3 covers the three delivery semantics in depth, why at least once is the default, and what ordinary events cause a job to run twice even when nothing obviously goes wrong. Once you understand re delivery, you will understand why everything after rung 3 in this ladder is fundamentally about making your handlers safe to repeat.


Part 7. At Least Once Default.

Lesson 3, At Least Once Is the Default.
The ack gap is not a bug, it is physics: every production queue that refuses to drop work will re deliver jobs whose completion it could not confirm, that is not a design flaw, it is the only honest response to an unreliable world.

Tier: Novice Lesson handle: For three real jobs with different effects, a written analysis of what breaks if each runs twice, a blast radius ranking, and an exhaustive list of every concrete trigger for a second run of the worst one.

Intuition.

Picture paying a bill by mailing a check. You write the check, stuff it in an envelope, drop it in the mailbox. Now you wait. You are waiting for one specific thing: the postcard from the payee that says "got it, we applied it." Until that postcard arrives, you are in limbo. You do not know whether the check got lost in transit, whether it arrived but the postcard got lost, whether it is sitting in a pile waiting to be processed, or whether it was applied an hour ago. From where you are standing, all of those outcomes look exactly the same: silence.

What do you do? You have exactly two choices, and neither is comfortable.

Choice A: assume it arrived. Do nothing. If the check did get lost, the bill goes unpaid, the service gets cut off, and you find out weeks later when collections calls. You have silently dropped the payment. This is the at most once posture: never send twice, accept that some checks disappear.

Choice B: if you don't hear back in two weeks, send another check. The second check might arrive as a duplicate, the payee now holds two checks for the same bill and might cash both. You could end up double charged. This is the at least once posture: never lose the payment, accept that sometimes two arrive.

There is no third choice on this planet. A "never lost and never duplicated" guarantee would require perfect, instantaneous, globally acknowledged communication, which does not exist in a postal system, and does not exist on a computer network either. The Two Generals problem, one of the foundational results in distributed systems, shows this formally: two parties cannot achieve guaranteed agreement over an unreliable channel. The check scenario is just that result wearing civilian clothes.

Every production queue you will ever operate is the postal system. The worker is you. The acknowledgement is the postcard. The queue is the post office holding the bill until it hears back. When the postcard does not arrive, because the worker crashed, was killed, timed out, or the network hiccupped right after the work was done, the queue cannot tell "crash before doing anything" apart from "crash after finishing but before acking." It assumes the worst, the only assumption that keeps it from silently dropping work, and re delivers the job.

That is at least once delivery. Not a bug. Not laziness in queue design. The minimum honest behavior of a system that refuses to silently drop your work.

What's actually happening.

The ack gap.

To understand why re delivery is inevitable, you need to hold a precise mental model of the timeline inside a single job execution. It is a three act play, and the danger lives in the curtain between acts two and three.

Act 1: Claim. The worker pulls a job off the queue. The queue marks that job as "in flight", hidden from other workers so it is not simultaneously grabbed. This is the moment the worker is on the clock.

Act 2: Work. The worker executes the job. It might hit a database, call an external API, send an email, write a file, charge a credit card. Eventually, if everything goes well, the work is done.

Act 3: Ack. The worker sends the acknowledgement signal back to the queue. The queue receives it, removes the job from storage, and the job is gone. Done. Safe.

The ack gap is the interval between the last line of Act 2 and the moment the queue records the ack in Act 3. It is not a single atomic moment. The worker must serialize the ack, open a network connection, send a packet, wait for the queue to persist the deletion, and receive the confirmation. Every one of those steps is a place a crash or a network failure can interrupt the sequence.

Here is the asymmetry that forces at least once: if the queue sees the ack, the job is gone. If the queue does not see the ack, for any reason, at any point in the gap, the queue has no choice but to treat the job as unfinished. It cannot distinguish "worker crashed before starting" from "worker finished, ack packet dropped." Both look identical from the queue's perspective: silence where an ack should be. And because a missing ack in the "worker crashed before starting" case means real work was never done, the only safe default is to re deliver.

The queue is making a bet: "I would rather risk a duplicate than risk a silent loss." For most categories of work, this is the right bet. But it is still a bet, and this lesson is about knowing what you are betting with.

The queue cannot distinguish a lost ack from a worker that never started, so it re delivers either way.

The ordinary causes of a second run.

Practitioners often talk about duplicates as if they were exotic edge cases requiring precise combinations of hardware failures. They are not. In a moderately busy system, the ordinary conditions of everyday operation produce duplicates at a steady background rate. Here are the most common triggers, each of which you should expect to see in production:

Worker crash or OOM kill. The worker process dies, because the operating system ran out of memory and killed it, because the host was terminated, because a bug caused a panic, after the work is done but before the ack completes. The queue's visibility window expires, and the job is re delivered to another worker. This is the canonical scenario the ack gap was built around.

Visibility timeout expiry while the original worker still runs. Nearly every production queue uses a visibility timeout: when a worker claims a job, the job becomes invisible for a configured window (say, thirty seconds, or five minutes). If the ack does not arrive before the window expires, the queue re delivers. This is the mechanism. The scenario that catches teams off guard is when the original worker is still alive and still executing, the job just took longer than the timeout, or the worker got preempted, or it was waiting on a slow downstream dependency. The queue cannot know the worker is still alive. It sees only the expired window and re delivers. Now two workers are executing the same job simultaneously. This is the silent double runner, and it is particularly dangerous because neither worker knows about the other.

Rolling redeploy or graceful shutdown mid job. You push a new version of the worker service. The orchestrator starts draining the old instances. A job was already in progress on an old instance. If the shutdown signal arrives before the job finishes and before the ack lands, the job is returned to the queue or re delivered after the visibility window. On the next startup, a fresh worker picks it up and runs it again. This happens on every deploy in any system that does not implement fully draining shutdown with unbounded grace periods.

Producer retried the enqueue. The producer, the code that puts work onto the queue, is itself often inside a request handler or another job that might fail. If the enqueue call appears to fail (network timeout, transient error), the producer may retry it. If the first enqueue actually succeeded and the error was only in the response acknowledgement, you now have two identical jobs in the queue. Both will run. This is a producer side duplicate, distinct from consumer re delivery, but the effect at the worker is identical: the job runs twice.

Ack path blip. The work is done. The worker sends the ack. The ack packet is dropped, the queue's response is dropped, or there is a brief network partition right at that moment. The worker believes it succeeded (or gets an error and panics). The queue never recorded the ack. Job re delivered. This is rarer than the others but it is not zero in a real datacenter.

Manual re enqueue or replay. An operator or an automated script explicitly re enqueues a job, perhaps after diagnosing a bug, or as part of a backfill operation, or accidentally. The original run completed successfully. Now the job runs again. This is not a queue infrastructure failure; it is an operational action. But the worker sees it as a perfectly ordinary job and will execute it.

The important insight across all of these: none of them require anything exotic. Worker crashes happen. Deploys happen constantly. Visibility timeouts are configured based on a guess about average job duration that will be wrong for some jobs. Producer retries are standard defensive coding. Ack path blips happen across any real network. The baseline expectation should be that every job will run at least twice at some point in its lifetime. Not frequently, but not never.

The three delivery semantics as a spectrum.

It helps to think of delivery semantics not as three discrete modes but as a single dial between two failure modes, with a third fictional position that salespeople sometimes add to marketing copy.

At most once: ack before work, accept that drops happen.

The worker acks the job, tells the queue "I've got this, you can delete it", before it executes the work. If the worker then crashes, or the work fails, the job is gone. Silently. The queue has already deleted it. No re delivery. No duplicate. But also: no second chance.

This is the right choice for a narrow category of work where the cost of a duplicate is catastrophic and the cost of a drop is acceptable. A few examples: logging a metric that is only approximate anyway; sending a real time notification that is stale by the time it would be retried; triggering a cache warm that the next request will re trigger naturally. In all of these, dropping an occasional job causes a cosmetic or temporary degradation, while a duplicate could cause a real problem.

In practice, at most once is rare in backend systems because most work actually matters. When a job is dropped silently, there is no error, no alert, no log entry from the queue (the queue deleted it). You find out days later when a customer complains that the thing never happened.

At least once: ack after work, accept that repeats happen.

The worker acks only after successfully completing the work. If anything goes wrong before the ack lands, crash, timeout, network blip, the queue re delivers. The job may run more than once. But it will never be silently dropped.

This is the default for almost every production queue in use today, Redis backed queues (BullMQ, Sidekiq), database backed queues (Delayed Job, Good Job, pg boss), managed brokers (SQS, RabbitMQ, Pub/Sub). The default configuration of these systems is at least once. They are designed this way because silent loss is generally considered worse than a duplicate, under the assumption that you will design your jobs to handle being repeated.

That assumption is the entire motivation for rung 4 of this guide.

Exactly once delivery: the myth.

Some queue providers claim to offer exactly once delivery. This claim is, at best, misleading, and at worst, a guarantee that does not survive contact with the real world.

The Two Generals problem establishes that no system across an unreliable network can guarantee that both parties agree on whether something happened. To deliver a message exactly once, the queue and the worker would need to atomically, in one uninterruptible operation, both delete the job and confirm the work was done. That operation would require a distributed transaction that is itself subject to partial failure. You push the problem one level down. The semantics may be implemented with very small windows of duplicates, or with deduplication on the consumer side, but the underlying delivery channel still delivers at least once. The "exactly once" label describes the appearance, not the mechanism.

Do not design your system assuming the queue will give you exactly once delivery. If a vendor promises it, read the fine print carefully. The window of duplicates may be small, but the guarantee is always conditional on something your code cannot verify.

The correct goal, which rung 4, 7, and 9 build toward, is "effectively once": at least once delivery combined with idempotent processing and deduplication so that even when a job runs twice, its effect lands only once. That is achievable. Exactly once delivery, in the pure sense, is not.

Why teams choose at least once on purpose.

Given that at least once requires your jobs to be designed for repetition, you might ask: why not just use at most once everywhere and avoid the whole problem? The answer is that the failure modes are not symmetric.

When a job runs twice, you usually know something went wrong, because either the job itself errors out on the second run (unique constraint violation, "already exists" response) or the duplicate produces a visible side effect that shows up in monitoring, customer support tickets, or data anomalies. The duplicate is a signal. You can investigate it. You can sometimes even auto detect and suppress it.

When a job is silently dropped, you know nothing. There is no error. There is no log from the queue. The job is gone and the work did not happen. A user's order confirmation was never sent. A payment was never processed. An account was never provisioned. These failures are discovered late, usually by the affected customer, usually after the window for easy remediation has closed.

This asymmetry, "noisy duplicate vs. silent drop", is why at least once is the default. Most teams, most of the time, prefer a system that fails loudly over one that fails silently. A duplicate they can detect and handle. A silent loss is a hole in the floor they may not find for weeks.

There is one more reason at least once wins by default: the alternative requires you to trust every layer of your infrastructure to behave correctly under pressure. At most once is only safe if the "drop" is truly acceptable. In most business critical workflows, it is not. The moment you have a job that must not be lost, you have chosen at least once, whether you said so explicitly or not.

The workflow (copy this).

This workflow is how you analyze a set of jobs before deciding how much protection they each need. It takes about thirty minutes when you first do it and pays for itself the first time a job re runs in production and nothing breaks.

Step 1: List every job type in your system.

Pull up your job class files, your worker definitions, your sidekiq.yml or bullmq queue config, wherever your jobs are registered. Write down the name of each one. If you have twenty job types, you will apply this workflow to all twenty. For now, we will work with three representative jobs as practice.

Step 2: For each job, ask one question: "What happens if this runs twice?"

Not "what are the odds it runs twice", that question leads you to minimize the risk and underinvest in protection. Ask the consequence question. Think through the concrete outcome: what state does your database end up in, what emails were sent, what charges were made, what external APIs were called. Write two to four sentences describing the outcome.

Be specific. "Nothing bad" is not an acceptable answer. If you write "nothing bad," you have not thought about it hard enough. Every job that writes to a database, calls an API, or sends a message has a consequence for running twice. State it explicitly.

Step 3: Classify the damage.

Once you have the consequence described, classify it into one of four buckets:
Benign: the second run produces no user visible effect. The state ends up identical. Example: a job that recomputes a denormalized count from source of truth data, the count is the same whether the job ran once or twice.
Cosmetic: the second run produces a visible but non harmful effect. Example: a duplicate welcome email arrives in the user's inbox an hour after the first. Annoying; not a financial or security problem.
Harmful: the second run causes a concrete user visible problem with business consequences. Example: a duplicate email campaign fires and a segment of users receives the same promotional email twice in one hour. Churn risk, unsubscribes, damage to sender reputation.
Severe: the second run causes direct financial, security, or data integrity harm. Example: a duplicate payment charge runs and the customer is billed twice. A duplicate account creation job creates a shadow account. A duplicate inventory decrement leaves stock counts negative.

Step 4: Rank by blast radius.

Sort your jobs from lowest blast radius to highest. The ranking tells you where to invest engineering effort in idempotency (rung 4), checkpointing (rung 7), and deduplication (rung 9). A job ranked "benign" can ship and be revisited later. A job ranked "severe" needs idempotency work before it goes to production.

Step 5: For your highest blast radius job, enumerate every concrete trigger for a second run.

This is the most important step. Pick the job you ranked "severe" (or "harmful" if you have no severe ones). Now list every specific, concrete scenario in which this job could run a second time. Do not stop at "worker crash." Go through each cause described in the "ordinary causes" section above and ask whether it applies to this job in your specific infrastructure. Add any system specific causes you know about (your deploy process, your use of spot/preemptible instances, your queue's visibility timeout setting, your producer's retry logic).

This list is your threat model for that job. It is also the checklist you will use in rung 4 to verify that your idempotency implementation actually defends against each trigger.

Produce the artifact.

The artifact for this lesson is a duplicate impact and trigger table. Here is the template. Fill one row per job, then write the trigger list for the worst job below the table.

Worked example (use this as calibration, then do your own jobs):

Pitfalls.

Pitfall 1: Assuming your queue is exactly once because the docs say "reliable."

The tell: you see "reliable delivery" or "durable queue" in the vendor documentation and conclude that duplicates are not something you need to design for.

Fix: Read for the specific phrase "exactly once delivery" and then read the fine print immediately following it. "Reliable" means the queue persists jobs to disk and does not lose them on crash, it says nothing about whether the job runs once or twice. Almost every "reliable" queue achieves reliability via at least once: jobs are persisted and re delivered until acked. Durability and exactly once are different properties. Assume at least once unless the documentation explicitly explains the deduplication mechanism in detail, including its failure modes.

Pitfall 2: Treating duplicates as rare edge cases instead of routine background noise.

The tell: your incident retrospective includes the phrase "the job ran twice, which we didn't think was possible."

Fix: Change your mental model before you write the first line of a new job. Duplicates are not a 1 in a million event caused by simultaneous hardware and network failures. They are a background rate produced by ordinary operations: every deploy, every slow job, every producer retry, every spot instance preemption. Design every job to handle a second run as a matter of course, not as a defensive measure against unlikely scenarios.

Pitfall 3: Conflating producer retries with consumer re delivery and treating them as the same thing.

The tell: you added retry logic to your job processor but never added it to your enqueue call, or vice versa, under the assumption that "retries" covers the whole problem.

Fix: Recognize that there are two distinct origins of duplicate jobs. Consumer re delivery happens when the queue re delivers a job because it did not receive the ack. Producer retry happens when the producer enqueues the same job more than once because the enqueue call appeared to fail. Both result in a job running twice, but they require different defenses. Consumer re delivery is handled by idempotent job processing (rung 4). Producer retry requires either idempotent enqueue semantics (deduplication at the queue level by job ID) or producer side deduplication (the producer checks whether the job was already enqueued before enqueuing again). You need both, not one or the other.

Pitfall 4: Ignoring the visibility timeout as a source of silent double runs.

The tell: you set the visibility timeout to thirty seconds because that sounded reasonable, and you have never thought about it again.

Fix: The visibility timeout is the single most common source of silent simultaneous duplicate runs in production systems. When the timeout is shorter than the job's actual execution time, which can happen for any job under load, slow dependencies, or GC pauses, the queue re delivers to a second worker while the first is still running. This is particularly dangerous because neither worker errors; both log a successful completion. You will not see this in your error tracking. You will see it in your data: two rows where one should be, two charges, two emails. Set visibility timeouts to something meaningfully longer than the p99 execution time of that job class. Monitor execution duration. Adjust timeouts when the distribution changes.

Pitfall 5: Believing a successful run means the job won't run again.

The tell: after you see a successful completion log, you mark the investigation closed. Later a duplicate effect is found.

Fix: A successful run is not a guarantee of finality. The ack still has to land. After a successful run, the job is in the ack gap until the queue records the deletion. If anything goes wrong in that window, the job re runs. Additionally, a successful run does not prevent a producer retry from enqueuing a fresh copy of the same work. Treat "job completed successfully" and "job will not run again" as separate facts that require separate verification. The only thing that ensures a job will not run again is: (a) the queue has recorded the ack and removed the job, and (b) no producer will re enqueue it. You typically cannot verify (a) from inside the job itself.

Terms used.
Acknowledgement (ack), the signal a worker sends after finishing a job so the queue can delete it; the gap between doing the work and the ack landing is why crashes cause re delivery.
At least once, delivery that never drops a job but may run it more than once; the default for almost every production queue.
At most once, delivery that acknowledges before doing the work, so a crash drops the job but never repeats it.
Blast radius, how much damage a wrong outcome (here, a duplicate run or a failure) causes; used to prioritize which jobs need the most protection.
Delivery semantics, the guarantee a queue gives about repetition: at most once, at least once, or the mythical exactly once delivery.
Exactly once delivery, the (impossible over an unreliable network) guarantee that a message is delivered once and only once; see Two Generals problem.
Re delivery, the queue handing the same job to a worker again because it couldn't confirm completion.
Visibility timeout, the interval a claimed job is hidden from other workers; if the worker doesn't ack in time the job is re delivered, a common silent duplicate source.

Going deeper.

Read: Look up the delivery guarantee section in the documentation for your specific queue broker, whether that is SQS, RabbitMQ, BullMQ, Sidekiq, or pg boss. Find where it describes what happens when the worker fails to ack within the visibility or ack timeout. Notice whether it uses the phrase "at least once" explicitly or describes the same behavior without naming it. Read the section on visibility timeout configuration and what value it defaults to.

Practice: Take the duplicate impact table you produced as your artifact and schedule a thirty minute review with whoever owns each job class. Walk through the "what if this runs twice" question for every job type on your list, not just the three you used for the exercise. You will almost certainly find at least one job ranked "severe" that currently has no idempotency protection.

Bridge to rung 4: You now know that at least once is the default, that duplicates have ordinary causes, and that some of your jobs produce real harm if they run twice. The natural next question is: if you cannot stop the queue from re delivering, what do you do? The answer is that you make the work itself safe to repeat. Rung 4 introduces idempotency, the property that running an operation more than once has the same effect as running it once, and the specific mechanics of idempotency keys, naturally idempotent writes, and atomic key recording that turn a dangerous job into a safe one.


Part 8. Idempotency Keys.

Rung 4, Idempotency: A Write Safe to Repeat.
The real defense against at least once delivery: making the work safe to repeat means a duplicate run is a boring no op, not a disaster.

Tier: Novice Lesson handle: An on paper conversion of one non idempotent job to idempotent, the key and its derivation, the recording store, the exact atomicity/ordering, and a walkthrough of the concurrent double run showing how one attempt loses cleanly.

Intuition.

Picture a nightclub with a hand stamp at the door. The first time you walk in, the bouncer stamps the back of your hand with a violet ink circle. You pay your cover. You go inside. Later in the night you step outside for air, and when you try to walk back in, the bouncer glances at your hand, sees the stamp, and waves you through immediately, no cover charge, no argument. It doesn't matter whether you ask once or a dozen times. The stamp is the record. The result is always "you're in."

Now imagine the bouncer had no stamp, no list, no memory, just your verbal assurance. "I already paid." Maybe he believes you, maybe he doesn't. If two bouncers are working the door and you talk to both at once, you might pay twice. Or one bouncer might charge you while the other is already waving you through, and you end up half inside with two contradictory outcomes.

The stamp is your idempotency key. The bouncer's ink is a uniqueness constraint. The nightclub's state, you being inside, is the effect. Once the stamp exists, every subsequent attempt to create that same effect is detected, stopped, and answered with the same "you're already in." The effect happened once. It will never happen twice.

This is the deal you make when you design an idempotent job. You stop asking "did I already do this?" as a free form memory question and start asking "does the ink exist?" The answer to that question is a database record, and you check it not by reading then writing but by writing into a uniqueness constraint and letting the constraint do the checking for you. That shift, from a read check then write pattern to a write that fails gracefully, is the whole lesson.

What's actually happening.

What idempotent means.

The mathematical definition is clean: an operation is idempotent if applying it multiple times produces the same result as applying it once. More precisely, for an effect f and an input x. The second application changes nothing.

The important word is effect. You are not promising that the function returns the same value every time, you are promising that the state of the world ends up in the same place whether you ran the operation once or ten times. A job that sends a welcome email is idempotent if the user ends up with exactly one welcome email in their inbox no matter how many times the job runs. A job that increments a counter is not idempotent by this standard, because running it ten times leaves the counter ten higher than running it once.

This distinction matters enormously in a background job system because, as Rung 3 established, at least once delivery is the default. The queue will re deliver. The worker will re run. The only question is whether the re run is safe. If it is, a duplicate is a non event. If it isn't, a duplicate is a bug.

Naturally idempotent operations.

Some operations are idempotent by their structure, without any extra machinery.

Set to fixed value. If a job sets a record's status field to, running it ten times leaves status as. The tenth write is redundant but harmless. Compare this to a job that sets status based on a calculation that could produce a different answer on the second run, that is no longer naturally idempotent.

Upsert by ID. An upsert (insert or update keyed on a stable identifier) either creates the row or overwrites it with the same data. Running it twice creates one row, exactly as running it once does. This is why upserts are a go to tool for idempotent jobs. If a job's whole purpose is to ensure a record exists with certain values, an upsert usually does that cleanly.

Delete by ID. Deleting a record that doesn't exist is typically a no op (or at most a benign "not found"). Once the record is gone, it stays gone. Running the delete twice leaves the world in the same state.

What these share: the operation's definition already encodes "what the state should be," not "how to move the state by some delta." Set to value, not increment by one. Ensure this row exists, not add a row.

Operations that are not naturally idempotent.

Increment and decrement. A job that runs changes the world differently on the second run than on the first. Re delivery means a double charge.

Append. A job that inserts a new row into a ledger table, adds an item to a list, or appends a line to a log creates two records if run twice. Even if both records are individually valid, their combined presence is wrong.

Send. A job that fires an email, sends an SMS, pushes a notification, or calls an external webhook applies an effect outside your database, one you cannot roll back. Running it twice sends twice. This is the class of operation where duplicate protection matters most, and also where it is hardest, because you cannot atomically write a dedup record and fire the external API in the same transaction.

Charge. Payment operations are the nightmare case. A double charge is not just a data inconsistency; it is a customer trust incident. These require explicit, deliberate idempotency design, and most payment APIs offer their own idempotency key mechanism for exactly this reason.

The pattern: non naturally idempotent operations move the world by a relative delta or trigger an irreversible external effect. To make them idempotent, you have to layer on machinery that detects "I already did this specific instance of work."

The idempotency key.

An idempotency key is a stable identifier that names one logical unit of work. Given the same key, the work should always be the same work. Given a different key, even if the inputs are nearly identical, it is different work.

Good keys come from the business identity of the request, not from anything generated at execution time:
An order ID is a good key for a job that charges a customer and sends a confirmation. The order is the unit of work. Regardless of how many times the job is queued or re delivered, the order ID is stable.
A request id provided by the caller at the time the work was initiated is a good key for an API triggered job. The request id was generated once, when the user's action happened, and it travels with every re delivery.
A hash of the meaningful inputs works when no natural ID exists. If you're sending a notification that a specific user reached a specific milestone on a specific date, is a stable key that will be the same on every re delivery.

Bad keys are generated at the moment of execution:
A timestamp is bad. The first attempt and the second attempt happen at different times and therefore generate different keys. Both will be treated as new work.
A random UUID generated per attempt is bad for the same reason. Every run generates a fresh key, so every run looks like a new unit of work, and the dedup store never matches.
A random UUID generated once and stored on the job payload is fine, the key was generated once at enqueue time and rides with every re delivery unchanged.

The rule of thumb: if generating the key twice gives you the same string, it is a good key. If generating the key a second time could give you a different string, it is a bad key.

Record the key as part of the effect.

Here is the most important principle of the lesson, and the one most often violated in practice: the idempotency key record is not a separate step you do before or after the real work. It is part of the real work.

Many implementations try something like:
Look up the key in a dedup table.
If found, return early.
Do the real work.
Insert the key into the dedup table.

This looks reasonable. It is not. Step 1 and step 3 are not atomic. Between "not found" and "do the work," another worker can complete the same check, arrive at the same "not found" conclusion, and proceed to the same work. You get a double run. Between step 3 and step 4, the process can crash, leaving no dedup record even though the work was done, so the next re delivery will do it again.

The correct design places the key insertion inside the same transaction as the effect (or uses an atomic operation that performs both). The key and the effect land together or not at all. There is no in between state.

For database backed effects, this is straightforward: open a transaction, write the effect, insert the key into the dedup table with a uniqueness constraint on the key column, and commit. If the key was already there, the commit fails with a unique constraint violation. The work did not happen (the transaction was atomic). You handle the violation as "already done" and return the prior result.

For external side effects, API calls, emails, payment charges, this atomicity is not available. You cannot wrap an HTTP call in a database transaction. This is the crack in the foundation that Rung 9 examines in depth. For now: the best you can do is record the key before firing the external effect, accept the risk of a crash between record and fire (which causes a no op re delivery), and accept the inverse risk of fire succeeding but the record failing (which causes a double fire). Idempotency APIs on the external service are your protection against the second case.

The read then write race and why a uniqueness constraint wins.

Suppose you try the naive approach: before doing work, read the dedup table to check if the key exists.

Both workers read "not found" before either has written. Both proceed. The card is charged twice.

This is a classic read check then write race condition, and it is a fundamental problem with any approach that separates the check from the write. You cannot fix it by reading "more carefully" or by adding a flag. The race is structural.

The fix is to move the check into the write by using a uniqueness constraint. The key column in your dedup table has a UNIQUE constraint (or is the primary key). Now:

The database's constraint enforcement is atomic. Exactly one INSERT succeeds. The other fails. The one that fails knows it lost the race and can return the prior result without doing any work. No double charge. No double send.

This is why the uniqueness constraint is not a performance optimization or a nice to have. It is the mechanism by which the concurrent double run resolves to one winner. Without it, you have a race. With it, you have a clean, deterministic outcome: one winner, one loser, one effect.

The uniqueness constraint turns a read check then write race into one clean winner and one clean loser.

A similar atomic primitive exists in caches: SETNX in Redis (set if not exists) is the same semantics, write the key only if it does not already exist, and report whether the write succeeded. If it did, you are the winner. If it didn't, you are the loser. One round trip, no race.

Returning the first result on the no op path.

When a duplicate attempt is detected, the losing worker should behave exactly as if it had done the work itself: return the same result the first worker returned, or at minimum signal "this work is complete" rather than "an error occurred."

In an HTTP context (an idempotent API endpoint, say), this means returning a 200 or 202 with the original response body, not a 409 or 500. The caller should not be able to tell the difference between "you did the work" and "the work was already done." Both mean "the outcome is the desired outcome."

In a background job context, this means the losing worker should ack the job normally and move on, not raise an exception that causes the job to be re delivered again. A uniqueness constraint violation is not an error. It is a signal that the job is already done. Treat it that way.

One useful pattern: store the result of the first run alongside the key in the dedup record. When the second run detects a collision, it can retrieve and return that stored result directly. This ensures consistency even when the caller is comparing responses across re deliveries.

The workflow (copy this).

Follow these steps every time you convert a non idempotent job to idempotent.

1. Derive the key.

Identify the business unit of work. What is the stable identity that says "this is the same logical operation, regardless of how many times it is attempted"? Write down the derivation explicitly:
Prefer a natural ID already present in the payload (order ID, event ID, request id).
If none exists, compute a deterministic hash over the inputs that define uniqueness. Write down which fields go into the hash and in what order.
Verify the derivation: run it on paper twice with the same inputs. Do you get the same key? Good. Can you get the same key with different logical operations (different orders, different users)? If yes, your key is not selective enough.

2. Choose the store.

Decide where dedup records live:
A uniqueness constrained column in your application's main database is the simplest and most reliable choice for jobs whose effect also lives in that database. Everything goes in one transaction.
A dedicated dedup table (key, result, created at, expires at) is slightly more explicit and easier to prune.
Redis SETNX with a TTL works for jobs that don't have a database effect to bundle, cache writes, external API calls, notifications. The TTL sets your retention window.

Think about retention: how old can a re delivery be? A job re delivered after a week is unusual but not impossible if a worker was down. Your dedup record needs to live at least as long as the maximum plausible re delivery window. Prune older records on a schedule.

3. Write the key inside (or atomically with) the effect.

For database effects:

The real work and the key insert are in the same transaction. Either both land or neither does.

For effects outside the database (external API calls):

Acknowledge that a crash between steps 1 and 2 leaves a 'pending' record. On re delivery, you need a policy for 'pending' records: how old is too old? If it's older than your job timeout, the first attempt probably crashed before completing, treat as retriable.

4. On duplicate key, treat as done and return the prior result.

Catch the uniqueness constraint violation specifically (not all database errors). Look up the stored result. Return it. Ack the job. Do not log this as an error. It is normal and expected behavior. Optionally emit a counter metric "dedup hit" so you can observe how often it happens.

5. Prove the concurrent case.

Before shipping, trace through the double run scenario on paper:
Two workers receive the same re delivered job at the same instant.
Both derive the same key.
Both attempt to insert the key.
One INSERT succeeds. The other gets a uniqueness constraint violation.
The winning worker proceeds, completes the effect, commits.
The losing worker catches the violation, looks up the result, returns it, acks.
One effect. Both workers acked. Job removed from queue.

Walk this trace with a teammate or write it as a comment in your code. If you can't trace it cleanly, your atomicity is wrong somewhere.

Produce the artifact.

This is the idempotency design block. Fill it out on paper (or in a doc) before writing code for any job you're making idempotent. Keep it next to the implementation.

Completing this block before coding forces you to think through every decision explicitly rather than discovering gaps at 2am when a job is double charging customers in production.

Pitfalls.

Pitfall 1: Read check then write instead of atomic insert

This is the most common mistake. The implementation reads the dedup table first, sees no record, and proceeds to do the work, then inserts the key afterward. As described above, two workers doing this concurrently both read "not found" and both proceed.

The tell: your dedup check is a SELECT followed (much later) by an INSERT, with real work in between.

Fix: Replace with a single (or equivalent atomic primitive) that returns whether the insert succeeded. The check and the claim happen in one atomic operation.

Pitfall 2: Deriving the key from something unstable

The key is supposed to identify one logical unit of work. If it is derived from a timestamp, a random value generated per attempt, or anything that changes between re deliveries, every attempt gets a fresh key and is treated as new work. Your dedup store fills up with records that never match anything, and duplicates sail through.

The tell: your key derivation includes, uuid (called inside the job body, not stored in the payload), or any value that comes from the execution environment rather than the job payload.

Fix: Generate any random or time based component of the key exactly once, at enqueue time, in the producer, and store it in the job payload. The key must be a pure function of the payload.

Pitfall 3: Recording the key in a different transaction than the effect

The job does its work (commits a database write, charges a card, whatever), and then, in a separate step outside the transaction, inserts the key into the dedup table. If the process crashes between the committed work and the key insert, the effect has happened but no dedup record exists. The next re delivery will do the work again.

The tell: you see or equivalent followed by as a separate operation.

Fix: For database effects, the key insert goes inside the same block as the effect. Either both commit or neither does. For external effects where this isn't possible, accept the asymmetry and design your "pending" policy accordingly (see Step 3 in the workflow above).

Pitfall 4: Using a non unique column so both inserts succeed

The dedup table exists, the key is written, but the key column has no uniqueness constraint. Two concurrent inserts of the same key both succeed because nothing stops them. The dedup table now has two rows for the same key, the SELECT that follows finds one of them, and the logic proceeds as if everything is fine, while two workers are both doing the work.

The tell: the dedup table schema lacks UNIQUE on the key column, or the clause is missing.

Fix: Add the uniqueness constraint. This is non negotiable. The constraint is what makes the insertion atomic and race free. Without it, the dedup table is decoration.

Pitfall 5: Assuming idempotency at the app layer covers external side effects

Your job correctly inserts the key atomically with its database effect. But the job also calls an external payment API or sends an email. You've made the database write idempotent, but the external call fires again on every re delivery because it happens after the dedup check or the dedup check only gates the database work.

The tell: the job has a dedup check at the top but still makes external calls unconditionally below it, or the dedup check is in a method that wraps only the database writes.

Fix: The dedup check must gate all effects, including external ones. For external calls, use the idempotency key mechanism the external API provides (pass your key as their idempotency header), and handle their "already processed" response gracefully. Note that true atomicity is impossible here, this is the problem Rung 9 addresses head on.

Pitfall 6: Treating a dedup collision as an error

The job catches the uniqueness constraint violation and re raises it as an unhandled exception, causing the job to fail and be re delivered. Now every re delivery fails with a "duplicate key" error. The dedup record is there, so the key never gets inserted again, but the exception keeps triggering re delivery. You end up in an infinite failure loop despite having set up idempotency correctly.

The tell: you see a job in the dead letter queue with error messages about unique constraint violations.

Fix: Catch the specific duplicate key exception type before your general error handler and treat it as a success path. The losing worker should return the stored prior result and ack the job cleanly.

Terms used.
Idempotency, the property that running an operation more than once has the same effect as running it once. The world ends up in the same state whether you ran the job one time or ten.
Idempotency key, a stable identifier derived from the inputs that names one logical unit of work. The key is the same on every re delivery of the same job, so duplicates can be recognized.
Naturally idempotent, an operation (set to fixed value, upsert by ID, delete by ID) that is safe to repeat with no extra machinery; the operation's structure already encodes "what the state should be" rather than "how much to move it."
Upsert, an insert or update keyed by a stable identifier; a naturally idempotent write that either creates a row or overwrites it with the same data.
Uniqueness constraint, a database constraint (UNIQUE index or primary key) that makes a second insert of the same key fail atomically. This is the mechanism that lets concurrent double runs resolve to one winner without a race condition.
Dedup record, the row inserted into the dedup store when work is first performed, recording that the key has been processed; subsequent attempts detect this record and skip the work.
Race condition, a situation where the outcome depends on the relative timing of two concurrent operations; in this context, two workers both reading "not done" before either has written, then both proceeding to do the work.
No op, a second attempt that detects the work was already done (finds the dedup record) and returns the prior result without re applying the effect.

Going deeper.

Read:
The concept of idempotency in HTTP is explored in RFC 7231, which distinguishes safe methods from idempotent ones. Reading the RFC definitions (they're short) builds vocabulary that carries over directly to job design.
Database documentation on (PostgreSQL calls it an "upsert" with or ). Understanding the semantics at the database level cements why this is atomic in a way that a separate SELECT is not.
Documentation on Redis SETNX and its successor. The NX (not exists) flag is the exact same semantics as a uniqueness constraint, applied to a cache store.

Practice:

Take three jobs from your current codebase (or invent three realistic ones) and run each through the idempotency design block:
A job that sends a "your order has shipped" email given an order ID.
A job that increments a user's lifetime purchase count by the order amount.
A job that creates a record in an external CRM when a new customer signs up.

For each: identify whether it is naturally idempotent, derive the key, choose the store, design the atomicity, and trace the concurrent double run. Job 3 will be the hard one, there is no clean atomicity, and you will feel the gap that Rung 9 fills.

Bridge to Rung 5:

Idempotency answers the question "what happens if the job runs more than once?" Rung 5 asks the question that comes before: "when should the job run again?" Now that a repeated run is safe, you can design your retry policy with confidence. Rung 5 covers transient versus permanent failures, exponential backoff with jitter (so a flood of failed jobs doesn't stampede a recovering dependency when they all retry at once), and the retry budget, the hard ceiling that eventually stops a job from retrying forever and sends it to the dead letter queue. Idempotency is the prerequisite for retrying aggressively; without it, every retry is a risk. With it, retrying is just persistence.


Part 9. Retries Backoff Budget.

L05, Retries, Backoff, and the Retry Budget.
The job isn't done when it fails the first time: designing retry behavior deliberately, classifying failures, spacing retries with exponential backoff and jitter, capping total attempts, and threading a per run timeout through it all, is what separates a resilient pipeline from one that either gives up too fast or hammers a struggling system into the ground.

Tier: Intermediate Lesson handle: A retry policy spec for one real job: error classification table, backoff schedule with jitter, max attempts and/or total time budget, per run timeout, and a sentence tying its safety to idempotency.

Intuition.

Picture a residential street on a Sunday afternoon. You need to pick up a package from a neighbor who isn't always home. You walk to the door and knock. No answer. What do you do?

A naive approach: knock again immediately. Still no answer. Knock again. Again. Again, twenty times in the next ten seconds, hand bruised, increasingly annoyed. That's a fixed interval retry loop with no spacing, and it's the system equivalent of hammering a database that just went momentarily unavailable.

A thoughtful approach: if there's no answer after a few seconds, you wait a bit before trying again. First you wait a minute. Then two. Then four. Each unanswered knock suggests the person is genuinely not home right now, and waiting longer respects that. This is exponential backoff, the gap between attempts grows, giving the situation room to change.

But here's the thing: you also know when to stop. If you've knocked five times over forty minutes and nobody has answered, you don't knock a sixth time. You leave a note and come back tomorrow. That's the retry budget, a hard ceiling that prevents you from circling the block indefinitely.

Now imagine it's not just you. There was a neighborhood power outage while everyone was at a street festival, and fifty people all got home at 3:07 PM to find packages on their porches. Every one of them tries to call the delivery company at 3:08 PM. The phone lines collapse. The company's systems, just recovering, get flattened by the synchronized wave of calls. This is the thundering herd, many clients retrying at the same instant and re overwhelming the thing that just got back on its feet.

The fix is jitter: before each retry, you wait a random amount of time somewhere within the backoff window, not exactly at the boundary. If fifty people each wait a random interval between one and four minutes, their calls spread out across the recovery window instead of spiking at the same instant.

There is also one more thing to understand about the door. If the door is bricked up, if there is literal concrete where the mail slot used to be, no amount of knocking will ever work. Knocking on a bricked up door is a permanent failure: you already know the answer, and burning your retry budget on it just delays the inevitable and wastes everyone's time. Recognizing the bricked up door and not knocking at all is called fail fast.

Finally, even a single knock has a limit. You don't stand at the door indefinitely waiting for an answer; if nobody responds within a few seconds of a knock, you decide nobody heard it. That per knock patience is the job timeout, and if you don't set it correctly, you might start walking away while someone is still shuffling to the door, causing them to answer a knock that's already been re delivered to someone else.

Everything in this lesson flows from that street. Classifying the failure, spacing the attempts, randomizing the timing, bounding the total effort, and setting a per attempt patience, these are the five dials you tune to build a retry policy that's respectful of its dependencies and honest about its limits.

What's actually happening.

Transient vs permanent failures.

Not all failures are the same, and treating them the same is one of the most expensive mistakes in a job system.

A transient failure is one that a later retry has a real chance of succeeding past. The downstream database was momentarily overwhelmed and returned a connection timeout. A third party API sent a 503 Service Unavailable with a header. A distributed lock acquisition timed out because another worker held it for a few extra seconds. A rate limit 429 response means the dependency is up but you're going too fast. In every one of these cases, the error carries implicit information: "not right now, but try again shortly." Retrying is the correct behavior.

A permanent failure is one where no amount of retrying will change the outcome. The job payload references an order ID that was deleted. The job tries to charge a credit card that has been reported stolen, the payment processor returns a definitive decline, not a temporary one. The job tries to send an email to an address that doesn't exist and the mail server returns a hard bounce. A schema validation error means the payload itself is malformed. A 400 Bad Request (as opposed to a 500) from a well behaved API means the request will always be invalid.

The critical discipline here is: classify every error type your job can encounter before you configure the retry policy, and fail fast on permanent errors. Retrying a permanent error is pure waste. It burns your retry budget, delays the job landing in the dead letter queue (DLQ) where a human can look at it, and can, in the case of payment processing or email delivery, produce confusing state. Rung 6 covers the DLQ in depth; for now, understand that the retry policy needs a clear partition: "if this error type, retry; if that error type, fail immediately and let the DLQ handle it."

A useful heuristic for HTTP based dependencies: 5xx errors are almost always transient (server side problem), 4xx errors are almost always permanent (client side problem, your job sent something wrong). There are exceptions: 429 (rate limit) is a transient 4xx, and a 502/504 from a gateway might hide a transient or permanent problem behind an opaque status. Build your classification based on the real behavior of each dependency, not just the status code range.

For non HTTP failures, database errors, message broker errors, third party SDK exceptions, the same logic applies. Most SDKs have distinct error types for "temporary connectivity issue" versus "the resource you asked for doesn't exist." Read the error documentation for every dependency your job touches, and map each error type to either retry or in a table you can point at.

Exponential backoff.

Once you've established that an error is transient, the next question is: when do you retry?

The naive answer is "immediately." This feels right, fast retries mean fast recovery. But it's wrong for most failures. If the downstream service is overwhelmed or in the middle of a restart, retrying immediately just adds to the load it's struggling with. You're not helping it recover; you're prolonging the outage.

Exponential backoff is the standard solution. Instead of retrying after a fixed interval (say, every 5 seconds regardless of how many times you've already tried), you double the wait after each failure:
Attempt 1 fails becomes wait 1 second
Attempt 2 fails becomes wait 2 seconds
Attempt 3 fails becomes wait 4 seconds
Attempt 4 fails becomes wait 8 seconds
Attempt 5 fails becomes wait 16 seconds

The idea is that each failure is evidence the dependency needs more time. The growing gap gives it progressively more room to recover. It also means your total retry budget, the sum of all wait times plus execution time, stays bounded. If you're only doing five attempts with a base of one second and a doubling factor, the total elapsed time for all waits is about 31 seconds. That's predictable, which lets you reason about job latency in the worst case.

You can also cap the maximum wait interval. There's no reason to wait 512 seconds (8+ minutes) for attempt ten when waiting 60 seconds probably covers any realistic recovery scenario. A cap of 30, 60 seconds on the per attempt wait is common. The growth still accelerates the early intervals where it matters most, but you don't end up with jobs that sit idle for hours between late stage attempts.

The choice of base interval and multiplier depends on what you know about the dependency. A database restart typically takes 5, 30 seconds. A rate limited API might need a full minute before you're under the rate limit again. A third party service that publishes its own header is telling you exactly how long to wait, honor it rather than computing your own interval. When in doubt, start conservatively (longer waits) and tighten based on observed recovery times in production.

Jitter.

Exponential backoff solves one problem, giving the downstream room to recover, but it creates another if you have many workers running the same job type.

Consider an outage that affects 500 jobs simultaneously. They all fail at roughly the same instant. Without jitter, they all schedule their first retry for approximately one second later. All 500 arrive at once. The dependency, just coming back up, gets hammered by 500 simultaneous requests and may fail again. This is the thundering herd.

Jitter is the countermeasure. Instead of retrying at exactly delay seconds, you retry at a random time within seconds (or within some other range, like ). The 500 jobs that failed together now scatter across the retry window. The dependency sees a smooth ramp of requests as jobs trickle through the window, rather than a synchronized spike.

A commonly discussed pattern is "full jitter": choose the delay uniformly at random between zero and the computed exponential delay. Another is "decorrelated jitter": each attempt's delay is computed from a random interval relative to the previous attempt's actual delay, which tends to produce a gentler distribution without long tails. Both are demonstrably better than either fixed intervals or un jittered exponential backoff when multiple clients are involved.

For a single job that only ever has one concurrent instance, jitter matters less, there's no other instance to synchronize with. But in practice, job systems run many workers, and during an outage many job types can fail simultaneously. Building jitter in as a default is cheap insurance.

The retry budget.

Backoff and jitter control the shape of the retry curve. The retry budget controls where it stops.

A retry budget has two common forms:

Max attempts: the job is tried at most N times. After the Nth attempt fails, the job is declared failed and (if configured) moved to the DLQ. This is simple to reason about and simple to configure.

Max elapsed time: the job is retried until a total wall clock time limit is reached. If the job was enqueued at 14:00:00 and the total time budget is 30 minutes, no further retries are started after 14:30:00. This form is useful when you care more about the business deadline ("this order confirmation must be sent within 30 minutes of the order being placed") than about the number of attempts.

In practice, many systems use both: max attempts as a primary control and max elapsed time as a safety net, or vice versa. A job might be configured to retry up to 10 times, but never for more than 2 hours total, whichever limit is hit first.

What matters is that some limit exists. Infinite retries are not a safety net; they are a permanent tax. A job that retries forever on a dependency that never comes back creates a queue that grows without bound, worker processes that spend all their time on a dead job, and no observable signal that anything is wrong. The retry budget is what converts a transient problem into an explicit, observable state (the DLQ) that a human or an automated system can act on. Without it, the failure mode is invisible and the job just circulates in the system forever.

How do you pick the numbers? Start from the business requirement. If the job sends an order confirmation email, ask: after how many hours is a failed email confirmation a business problem that needs a human to look at? That's your max elapsed time. How many retries does it take to cover the realistic transient failure scenario (a database restart, a third party blip)? That's your max attempts. Tune from there based on observed production failures.

Timeout interplay.

Every job run should have a per run timeout: a maximum duration for a single execution, after which the queue presumes the worker is stuck and re delivers the job. This is sometimes called the visibility timeout (on pull based queues that hide a claimed job) or simply the job timeout.

The timeout and the retry policy interact in important ways, and getting the interaction wrong is a common source of silent duplicate runs.

If the timeout is too short, shorter than the job genuinely needs to complete, the queue will mark the job as timed out and re deliver it while the original worker is still mid execution. Now you have two workers running the same job concurrently. Neither knows about the other. If the job is idempotent, this is annoying but not catastrophic; both will complete the same effect and the second one will detect the first's result and become a no op. If the job is not idempotent, you have a serious problem. We return to this in the idempotency section below.

If the timeout is too long, say, 30 minutes for a job that usually takes 5 seconds, a genuinely wedged worker (one that has crashed silently, lost its database connection and is spinning, or is blocked on a lock that will never be released) will hold the job for half an hour before re delivery. This directly inflates the end to end latency of the job in the failure case, and delays the downstream user or system that's waiting on the job's side effect.

The practical approach: set the timeout to the 99th percentile of the job's observed execution time, plus a meaningful safety margin (say, 50, 100%). If P99 is 8 seconds, set the timeout to 15 seconds. Monitor the job's execution time distribution and adjust if it drifts. If the job has inherently variable execution time (it processes payloads of different sizes), set the timeout based on the worst case realistic payload, not the average.

There's a second interaction: if a transient failure happens inside the job, say, a database query times out, the job may handle that error and exit cleanly, letting the queue's retry policy kick in with proper backoff. But if the job instead hangs (the database query blocks indefinitely), neither the job nor the queue's retry policy triggers; you're waiting for the per run timeout to fire. In high stakes jobs, it's worth setting timeouts at the dependency call level as well, not just on the job itself, so that hangs at the network layer don't silently absorb the entire per run timeout budget.

Why this requires idempotency.

All of the above, backoff, jitter, budgets, timeouts, is scaffolding for a fundamental truth: retrying a job means running it more than once.

If running the same job twice produces the same net effect as running it once, retries are safe. If running it twice charges a customer twice, sends two emails, creates two records, or emits two events downstream, retries are a source of bugs, not a safety feature.

Rung 4 covers idempotency in depth: idempotency keys, naturally idempotent operations, and the mechanics of recording the key atomically. The point to anchor here is that the retry policy you design in this lesson is only valid if the job it governs is idempotent. Every decision about how aggressively to retry, how many attempts, how short the timeout, implicitly assumes that a second (or third, or fifth) run of the job is safe.

When you write the retry policy spec (the artifact for this lesson), the final line is a plain English statement tying the policy's safety to the job's idempotency mechanism. That forces the policy author to confirm the guarantee exists before they apply the retry parameters. If the guarantee doesn't exist, the correct action is to make the job idempotent first, then configure the retry policy, not to configure retries and hope.

There is also a subtler point about the interaction between retries and partial execution. A job that is ten steps long and fails on step seven has already completed steps one through six. When it retries, it runs all ten steps again. If steps one through six are not idempotent, the retry corrupts data. The retry policy assumes idempotency at the step level, not just the job level. This becomes the central subject of rung 7 (re entrant multi step jobs and checkpoints); for now, flag it as a requirement when specifying the policy.

The workflow (copy this).

Follow these six steps every time you add or change a retry policy for a job.

Step 1: Enumerate every error type the job can encounter.

List every failure mode: network timeouts to dependencies, database errors, third party API responses, lock acquisition failures, payload validation failures, resource not found errors. For each one, write down the signal (error type, HTTP status, exception class) and answer the question: "Will retrying this ever produce a different result?"

Step 2: Classify each error type as transient or permanent.

For each item in the list, mark it retry or. Transient: timeout, 503, 429, rate limit, temporary lock conflict, transient network error. Permanent: 400 bad request, 404 resource not found, hard validation failure, definitive payment decline, hard email bounce. Document the classification, this list becomes the source of truth for your error handling code.

Step 3: Pick a backoff curve.

Choose a base interval and a multiplier. A base of 1, 5 seconds with a doubling multiplier is a common starting point. Decide on a max per attempt wait cap (30, 60 seconds is typical). If a dependency publishes a header, plan to use it; exponential backoff is the fallback for dependencies that don't.

Step 4: Add jitter.

Decide on a jitter strategy. Full jitter (uniform random between 0 and the computed delay) is simple and effective. Confirm the retry library or queue framework you're using supports jitter natively, or plan to compute it yourself before scheduling the next attempt.

Step 5: Set the retry budget.

Choose max attempts, a max elapsed time, or both. Anchor the choice in the business requirement: when does a still failing job need a human to look at it? Document what happens when the budget is exhausted, by default, the job should land in a monitored DLQ.

Step 6: Set the per run timeout.

Measure the P95, P99 execution time of the job (or estimate it for a new job based on the slowest dependency call). Add a safety margin of 50, 100%. This is your job timeout. Confirm it's longer than the longest realistic single run, but short enough that a wedged worker doesn't hold the job for an unreasonable time. Also confirm the timeout is shorter than the retry budget's max elapsed time, otherwise the budget expires before a timed out run even gets a chance to be re delivered.

Step 7: Confirm idempotency covers the repeats.

Write one sentence naming the idempotency mechanism that makes multiple runs safe (idempotency key stored in a dedup table, naturally idempotent upsert, etc.). If you can't write this sentence, stop, the job needs to be made idempotent before this policy goes to production.

Produce the artifact.

The retry policy spec for a job. Copy and fill in one per job type:

Pitfalls.

Pitfall 1: Retrying permanent errors

The tell: a job for a deleted record or a malformed payload retries the maximum number of times before landing in the DLQ. The job's failure logs show the same definitive 404 or 400 on every attempt. The retry budget is drained on work that was never going to succeed.

Fix: build the error classification table before writing retry logic. Any error that signals "this request is intrinsically wrong" must be caught explicitly and converted into an immediate fail fast exit, bypassing the retry policy entirely. In most job frameworks, this means raising a specific "non retryable error" type or marking the job as permanently failed in the exception handler.

Pitfall 2: Fixed interval retries that synchronize into a herd

The tell: after a downstream outage, the service recovers for a few seconds and then crashes again in a regular wave pattern. Metrics show spikes of inbound requests from background jobs at exact multiples of the retry interval.

Fix: replace fixed interval retries with exponential backoff. The growing interval means job cohorts that failed together naturally spread out over the increasing windows. Add jitter as a second layer of protection.

Pitfall 3: No jitter on exponential backoff

The tell: even with exponential backoff, you see request spikes at 2s, 4s, 8s after a shared failure event. The intervals are growing, but the spike shape is still there. A recovering dependency sees a large spike, partially fails again, and the jobs all reschedule from that new failure time, still in lockstep.

Fix: add jitter. Full jitter (uniform random in 0, delay ) is easy and effective. If the queue framework doesn't support it natively, compute the actual wait time before scheduling the retry rather than passing the raw backoff interval.

Pitfall 4: Unbounded retries (no retry budget)

The tell: a job that depends on a permanently degraded third party service has been retrying for days. The queue depth shows thousands of accumulated instances of this job type. Workers are spending the majority of their time on this job, starving other job types. Alerts have not fired because the job has never formally "failed."

Fix: set a max attempts and/or max elapsed time. Choose the budget based on the longest realistic transient outage you need to survive. Everything beyond that threshold is no longer a "transient failure", it's a permanent situation that needs human attention, and the DLQ is the right place for it.

Pitfall 5: A job timeout shorter than the job's actual execution time

The tell: jobs that complete successfully are being re delivered and double processed. Worker logs show two workers completing the same job within seconds of each other. The job's idempotency key prevents a visible double effect, but the doubled execution shows up as unexpectedly high worker load.

Fix: measure the real execution time distribution of the job (P95, P99). Set the timeout to comfortably exceed the P99. For new jobs, instrument the first few hundred runs in production and adjust the timeout before a high traffic event. If the job has inherently bimodal execution times (fast for small payloads, slow for large), consider splitting it into separate job types with separate timeout configurations.

Pitfall 6: Retrying a job that is not idempotent

The tell: customers report duplicate charges, duplicate emails, or duplicate records appearing after periods of instability. The incidents correlate with retry events. The engineering post mortem finds that the job sends an external API call or writes an unbounded insert with no idempotency key.

Fix: make the job idempotent before configuring any retry policy. The tools are in rung 4: assign a stable idempotency key, record it in a dedup store in the same transaction as the side effect, and make every retry check the key first. If making the job idempotent is temporarily infeasible, disable retries (set max attempts to 1) and accept that transient failures will land directly in the DLQ, a worse outcome than retrying, but far better than multiplying effects.

Terms used.
Transient failure, a temporary error (timeout, 503, rate limit, brief lock conflict) that a later retry has a real chance of succeeding past; the downstream situation may change.
Permanent failure, an error that retrying will never fix: a 400 bad request, a 404 for a deleted resource, a hard validation failure, a definitive payment decline; the correct action is fail fast, not retry.
Exponential backoff, a retry spacing strategy that doubles (or otherwise multiplies) the wait between successive attempts, giving a struggling dependency progressively more time to recover.
Jitter, randomized variation added to retry delays so that many simultaneously failed jobs don't retry in lockstep and stampede a recovering dependency; the simplest form is choosing uniformly at random between zero and the computed delay.
Thundering herd, the pattern where many jobs or clients retry at the same instant and collectively re overwhelm a dependency that had just recovered; caused by synchronized retry intervals and prevented by jitter.
Retry budget, a hard ceiling expressed as max attempts and/or max elapsed time, after which a still failing job is declared exhausted and moved to the dead letter queue; prevents a failing job from retrying indefinitely.
Max attempts, the upper bound on the number of times a job will be tried before the retry budget is declared exhausted.
Job timeout, the maximum duration allowed for a single execution of the job; if exceeded, the queue re delivers the job on the assumption the worker is stuck; must be longer than the job's realistic execution time and shorter than the retry budget's elapsed limit.
Fail fast, the behavior of exiting immediately on a permanent error, bypassing the retry policy entirely, so the job lands in the DLQ without wasting retry budget on work that can never succeed.
Idempotency, the property of an operation such that running it more than once produces the same net effect as running it once; a prerequisite for any retry policy to be safe.
Idempotency key, a stable identifier (order ID, request UUID, hash of inputs) that names a unit of work so duplicate or replayed runs can be detected and made into no ops.
Dead letter queue (DLQ), the holding pen a job lands in after exhausting its retry budget; must be monitored and replayable so engineers can inspect failures and re enqueue jobs after fixing the underlying cause.

Going deeper.

Read:
The AWS Architecture Blog post "Exponential Backoff and Jitter" (2015) coined several of the jitter strategies referenced in production systems today (full jitter, decorrelated jitter). It includes mathematical analysis of each strategy's queue depth behavior, worth reading to understand why the choice of jitter algorithm is not arbitrary.
Read your queue framework's documentation on how it exposes retry configuration: which backoff strategies it supports natively, whether jitter is built in or has to be computed in userland, and how it handles the header from HTTP dependencies.

Practice:
Take one job from a codebase you work in (or design a plausible one). Walk the error classification step: list every dependency the job calls, look up the error types each can return, and classify each as transient or permanent. You will almost certainly find at least one error that the job currently retries but shouldn't.
Sketch the backoff schedule for a job with a base of 3 seconds, a doubling multiplier, and a cap of 45 seconds. How many attempts before the cap kicks in? What is the total elapsed wait time across 7 attempts (ignoring execution time)? Compare it to a fixed 5 second interval over the same 7 attempts. Which gives the downstream more recovery room in the first minute?

Bridge to rung 6, Poison Pills and the Dead Letter Queue:

This lesson has treated "the retry budget is exhausted" as the endpoint, the job goes somewhere, alerts fire, end of story. But what happens at that endpoint? Rung 6 examines the dead letter queue in depth: how to structure it so that failed jobs don't corrupt the hot path (head of line blocking), how to monitor it so the DLQ doesn't silently fill up, and how to replay jobs safely after the underlying bug or outage is fixed. It also introduces the concept of a poison pill, a job that will never succeed no matter how many times it's retried, and how to contain it so it doesn't degrade the entire worker pool. The bounded retry budget you set in this lesson is what guarantees a poison pill eventually leaves the hot path and enters the DLQ where it can be quarantined and examined.


Part 10. Poison Pills Dead Letter.

Lesson 6, Poison Pills and the Dead Letter Queue.
One bad job shouldn't hold the whole line hostage: bounded retries and a monitored, replayable dead letter queue contain the job that will never succeed on its own.

Tier: Intermediate Lesson handle: A dead letter design for one queue, the move to DLQ condition, the metadata a dead job carries, the alert (metric + threshold), the replay procedure, and a three way triage checklist (drop / fix and replay / repair data and replay).

Intuition.

Picture a busy conveyor belt at an airport baggage claim. Bags roll off the plane, travel down the belt, and get picked up by their owners one after another. The system hums along because every item moves. But now imagine one bag is mangled, the handle is jammed in the belt's teeth, the routing tag is illegible, and nobody can lift it off. Two things can happen, and both are bad.

The first: the belt keeps cycling. Every few minutes the mangled bag loops around again. Workers try to read the tag, fail, shrug, and let it go around again. Meanwhile the belt is spending real effort, motors turning, workers bending down, on a bag that cannot be claimed. That is wasted capacity, and it gets worse as more unjammable bags pile up behind it.

The second: the belt is ordered, single file. This particular baggage carousel only moves forward if the next item in line gets cleared. The mangled bag sits at the front. Every other bag, including yours, which arrived just fine, is stuck behind it. You watch your bag pressing uselessly against the jam while the clock ticks. This is what engineers call head of line blocking, and it is the harder of the two failure modes because it doesn't just waste resources on the bad item; it actively prevents good items from being processed.

The fix in the physical world is a side table. Someone with authority picks up the mangled bag, sets it on a table off to the side, writes a tag that says "undeliverable, jammed at 14:32, reason: handle damage," and lets the belt keep moving. The bag on the side table doesn't vanish. It waits. When the owner calls lost baggage, the agent checks the table, reads the note, and works the problem. If the bag was just mislabeled, they fix the label and put it back on the belt. If it was lost forever, they close the claim.

That side table is your dead letter queue. The mangled bag is a poison pill. The act of moving it there deliberately, with notes, and watching that table for new arrivals, that is what this lesson is about.

The insight that makes this non obvious: an unmonitored side table is almost as bad as no side table. If bags pile up there silently while nobody watches, you still lose work, it just takes longer and you notice later, when a customer calls angry. The DLQ is not a graveyard. It is an operational surface: a place where work waits for a human decision, watched closely enough that a problem shows up on a dashboard before it shows up in a support ticket.

What's actually happening.

The poison pill.

A poison pill is a job that can never succeed on its own, not on this retry, not on the next, not on any retry, because the root cause is not a transient blip but a structural problem.

There are four common shapes:

Malformed payload. The job was enqueued with bad data. Maybe the serializer was changed and an old message in the queue no longer deserves the new worker's schema. Maybe a producer had a bug and emitted a null where an integer was expected. The worker crashes on line one of deserialization. Every retry crashes on line one of deserialization. No amount of waiting fixes this.

Deleted or invalid record. The job carries an order ID, and the worker's first step is to load the order. But the order was deleted, or it was a test record, or it belongs to a tenant that was removed. The worker cannot proceed without that record, and the record will not come back. This is surprisingly common in systems where producers can enqueue work for entities that might later disappear.

Permanently rejecting downstream. The job's purpose is to call an external API, charge a payment method, send an email to an address, push to a webhook. The external service responds with a 400 (bad request) or 422 (unprocessable) on every call, not a 503. These status codes are the downstream saying "I understand your request and I am telling you it's wrong." Retrying is not going to change that answer. The job is permanently broken at the boundary.

A bug on a specific input. The most insidious variant. The code is fine for 99.9% of inputs. But this particular combination of fields hits an unhandled edge case, an off by one, an unguarded null reference, a missing branch in a switch statement. Every worker that picks up this job will crash on the same line. The bug must be fixed before the job can succeed, and fixing the bug requires knowing the job exists and what its payload looks like.

All four share the critical property: retrying on its own does nothing. The job needs human attention, a code fix, a data repair, or a deliberate decision to abandon it. Retrying it is burning compute for no benefit.

Two failure modes when poison pills aren't contained.

If you let a poison pill retry indefinitely, you run into one of two failure modes depending on your queue's ordering model.

Unbounded retry, wasted workers and money. In most unordered queue systems, the failing job gets re delivered, retried, fails again, and goes back into the pool with a backoff delay. Eventually the backoff grows large and the job is mostly dormant. But if you have hundreds of such jobs, and in a busy system you will, because the underlying bug might affect one category of input that you're sending regularly, you have a growing population of jobs perpetually cycling through: claim, fail, backoff, re deliver. They consume worker time on every attempt. They fill your queue metrics with noise that masks real backlog. They eat into your retry budget machinery. And because most queuing systems count retries and eventually give up, an unbounded retry limit means they never stop.

Head of line blocking, one bad job stalls a stream. In ordered queues, where jobs must be processed in sequence, as is common in log based systems or any queue that processes work for a specific entity (a customer, an account, a device) in order, the poison pill is far more dangerous. Because the queue guarantees ordering, it cannot hand out job N+1 until job N is acknowledged. If job N is a poison pill, job N never gets acknowledged. Every job behind it waits. The entire stream for that entity (or that partition) goes silent. From the outside it looks like work stopped. Users see stale data. Engineers get paged. The culprit is a single malformed job buried at the front.

These two failure modes have different urgencies but the same cure.

Budget stops the first; DLQ stops the second.

Rung 5 introduced the retry budget: a hard ceiling on how many times (or for how long) a single job may be retried before it's considered terminally failed. The budget is the mechanism that prevents unbounded retry. Once a job exhausts its budget, say, five attempts over thirty minutes, the queue stops re delivering it.

But stopping re delivery still leaves a question: where does the job go? If the answer is "nowhere, it just gets deleted," you've solved the resource waste but lost the work forever, with no record of what failed or why. That's not acceptable. The job might represent money that was never charged, an email that was never sent, an inventory record that was never updated.

The dead letter queue is where jobs go after exhausting their budget. It is a separate, durable storage area, often a separate queue, sometimes a database table, where the failed job lands with its payload intact and its failure history attached. The hot path (the main queue, with workers processing live traffic) is now clean. The poison pill is quarantined. Workers on the main queue are no longer burning time on the bad job. Head of line blocking is broken because the main queue moves on.

The critical additional ingredient, and the part most teams get wrong, is that the DLQ must be watched.

The DLQ as operational surface.

Think of the DLQ not as a morgue but as an inbox. Every job in there is a work item waiting for a decision. The decision process looks like this:
Someone (or an alert) notices a new arrival.
They read the job: what was it trying to do, what payload did it carry, what error did it produce, how many times did it try?
They classify the failure: was this bad input data? A bug in the worker? A downstream outage that has since resolved?
Based on the classification, they take one of three actions: drop the job (if the work is no longer relevant), fix the bug and replay, or repair the data and replay.
Replay means re enqueuing the job on the main queue, where it will be picked up and processed normally.

For this to work, the DLQ needs to provide four things:

Inspectability. You must be able to read the job's payload and failure reason. This sounds obvious, but systems that capture only an error message without the original payload leave you flying blind. You can't diagnose the failure without knowing what inputs caused it.

Monitorability. You need a metric on DLQ depth and, more importantly, on rate of growth. An absolute count of ten dead letter jobs might be fine if it's been stable for a week; it's alarming if it's ten in the last five minutes. Alerting on growth rate catches problems early, before the DLQ is a hundred items deep.

Alertability before customers feel it. The alert threshold should be set so that a human is paged while the queue is still small enough that the problem is diagnosable and replayable without major effort. Alerting when the DLQ has one hundred thousand items is too late; by then you have a major incident, possible SLO breaches, and a replay job that takes hours.

Replayability. Once the underlying problem is fixed, you must be able to take jobs from the DLQ and re enqueue them on the main queue. Some systems give you a button or a CLI command for this. If yours doesn't, you'll need to write a small script that reads dead letter jobs and enqueues them. Either way, the path must exist and must be tested before you need it. Discovering that replay is broken at 2am during an incident is a special kind of misery.

The triage loop.

When a job arrives in the DLQ, the decision of what to do with it follows a predictable loop. You read the failure, you classify the cause, and you act.

Classification: bad data or a one time anomaly. The payload itself is wrong, missing fields, invalid values, a record that never existed. No code fix will help; the data is the problem. Action: either drop the job (if the work is truly irrelevant) or repair the data (create the missing record, correct the value) and then replay.

Classification: downstream outage, now resolved. The job was fine; the dependency it called was briefly unavailable in a way your retry budget couldn't wait out. The downstream is healthy now. No code change needed. Action: replay directly. This is the cleanest case. The job is likely idempotent (it better be, per rung 4), so replaying it is safe.

Classification: bug in the worker. The code hit an unhandled edge case. Action: fix the bug in the worker, deploy the fix, then replay. Do not replay before fixing the bug, you will watch the same jobs march straight back into the DLQ, which is demoralizing and wastes time. Fix first, replay second.

The triage loop is worth writing down explicitly as a checklist and keeping somewhere the on call engineer can find it at 2am. Fatigue and pressure make it easy to skip classification and jump straight to replay, which is exactly how you end up replaying into a bug you haven't fixed yet.

The DLQ triage loop, classify before you touch replay.

Replay is only safe because the job is idempotent.

This is the thread that connects rung 4 to rung 6. When you replay a dead letter job, you are re enqueuing work that already partially ran. The worker might have completed some side effects before it hit the error. If the job is not idempotent, if re running it re applies those side effects, you corrupt data. You charge a customer twice. You send a duplicate email. You double count an inventory decrement.

Idempotency, built in rung 4, is what makes replay safe. If the job is keyed by an idempotency key that was already recorded (because the first run succeeded up to the point before the crash), the second run detects the key and returns the prior result without re applying the effect. The work lands exactly once despite the job running more than once.

If you're designing a new system, build idempotency into every job before you build the DLQ. If you're operating a system where some jobs are not idempotent, replay those with extreme caution, manually, one at a time, with careful pre checks, until you can retrofit the idempotency key.

The workflow (copy this).

Follow these five steps when designing the DLQ behavior for a queue.

Step 1, Define the DLQ trigger.
Decide what condition moves a job to the DLQ. Almost always this is: "job has failed N times" (where N is your retry budget). Some systems also move jobs immediately on certain error types, a 400 or validation error that you know is permanent, for example. Write this condition down explicitly:
Maximum attempts: what is the ceiling?
Eligible error types: are there error codes that skip the retry budget and go straight to DLQ?
Time ceiling: is there a wall clock limit beyond which the job is also considered dead regardless of attempt count?

Step 2, Capture failure metadata.
When a job moves to the DLQ, it must carry:
The original payload, verbatim and unmodified.
The error message and stack trace from the final failure.
The full attempt history: how many times it tried, what each attempt's outcome was, and when.
The timestamps of first enqueue, first failure, and final failure.
The queue and worker that processed it (useful when you have multiple queue types).
Any relevant correlation IDs (request ID, trace ID, user ID) that help you find the job in your broader logs.

This is the difference between a DLQ entry you can diagnose and one that tells you "it failed" with no further information.

Step 3, Set the alert.
Configure an alert on the DLQ's depth or growth rate. A reasonable starting point:
Alert when DLQ depth crosses some absolute threshold (e.g., more than zero, or more than ten if some low level noise is expected).
Additionally alert on rate of growth: if the DLQ is growing faster than a handful of jobs per hour, something new is broken.
Route this alert to wherever your team will act on it, not a slack channel that goes unread on weekends.

Write down who owns the alert response, what the expected response time is, and what the first step of triage is. An alert that pages nobody is the same as no alert.

Step 4, Write the replay path.
Before you go live, confirm that you can take a job from the DLQ and re enqueue it to the main queue. Test this in a staging environment with a synthetic dead letter job. Know the answer to:
Which tool or command replays a single job?
Which tool or command replays a batch?
Is there a dry run mode that shows you what would be replayed without actually re enqueueing?
What happens to the DLQ entry after replay, is it deleted, archived, or marked "replayed"?

Replay jobs should land at the back of the main queue (or at a normal priority), not at the front. Injecting a potentially large batch of replays at the head of the queue can cause a spike that starves new work.

Step 5, Write and publish the triage checklist.
Put the three way decision in writing where on call engineers can find it without having to remember it. This checklist belongs in your runbook, your incident management tool, or, ideally, a comment in the DLQ configuration itself. See the artifact section below for the template.

Produce the artifact.

Pitfalls.

Pitfall 1: No DLQ at all, the poison loops forever or blocks the queue.
The tell: a job that has failed dozens or hundreds of times is still visible in your failed job metrics, still consuming worker capacity, still cycling. Or: a partition or entity level queue has been silent for hours with no obvious outage. You look at the queue and find one job at the head that's been failing since yesterday.
Fix: Every queue must have a DLQ or an equivalent hard eviction path after a fixed number of attempts. "We'll deal with it if it comes up" is not a design; it's a plan to be woken up at 3am.

Pitfall 2: A DLQ nobody monitors, a slower way to lose work.
The tell: the DLQ has accumulated items over days or weeks and nobody noticed. The team discovers it when a customer reports missing work and someone thinks to check. The jobs are now stale; some may reference data that has changed enough to make replay risky.
Fix: The alert is not optional. Wire it up before you ship the queue. Set the threshold aggressively low, you'd rather be paged about one unexpected dead letter job than miss a hundred. Route it to wherever the team actually looks.

Pitfall 3: Replaying without fixing the cause, straight back to the DLQ.
The tell: you replay a batch of dead letter jobs and watch them all fail again within seconds. Or you replay and the DLQ depth immediately climbs back to what it was before. You've done the work of replay with no benefit, and now the jobs have one fewer retry attempt in their budget (if you count replay attempts against the limit).
Fix: Classify before you replay. The three way checklist exists precisely to force this. If the root cause is a bug, the fix must be deployed and confirmed live before a single job is replayed.

Pitfall 4: Replaying a non idempotent job, re applying partial effects.
The tell: after replay, customers receive duplicate charges, emails, or notifications. Or inventory counts are off by exactly the amount a job was supposed to touch. The job succeeded before the crash (or partially succeeded), and replay ran it again without recognizing it had already done the work.
Fix: Idempotency must be built into every job before it's eligible for replay (rung 4). If you have inherited non idempotent jobs, replay them manually one at a time with careful pre checks, and add idempotency retrofitting to your technical debt backlog as a high priority.

Pitfall 5: Not capturing the original payload and error, can't diagnose.
The tell: a job is in the DLQ with a message like "job failed" or "internal error" and the payload field is empty or shows a serialized object that can't be read. You have no idea what the job was trying to do, what input caused the failure, or what line of code it died on.
Fix: Capture everything at the moment the job is moved to the DLQ: full original payload (not a summary, not a truncated version), the full error including stack trace, and the per attempt history. Compress it if storage is a concern, but don't lose it. You cannot diagnose what you cannot see.

Pitfall 6: Alerting on absolute DLQ count instead of rate of growth.
The tell: you set an alert at "DLQ depth 50" and feel comfortable. Then a new bug affects a high volume job type, and the DLQ grows from zero to fifty in six minutes. The alert fires, but fifty jobs failed before anyone looked, and the bug is still active, generating more failures every few seconds.
Fix: Pair an absolute count alert (to catch any DLQ arrival in a system that should have none) with a rate of growth alert (to catch an active, ongoing problem early). The rate alert fires at, say, five new DLQ entries in ten minutes, enough signal to catch a pattern without creating noise from isolated one off failures.

Terms used.
Poison pill, a job that can never succeed on its own, regardless of retries, because the root cause is structural (bad payload, deleted record, permanent downstream rejection, or a code bug specific to this input). Must be bounded and quarantined rather than retried indefinitely.
Dead letter queue (DLQ), a holding pen where a job lands after exhausting its retry budget, keeping poison off the hot path; must be monitored and replayable. Not a graveyard, a watched inbox for work that needs a human decision.
Head of line blocking, a single failing job at the front of an ordered queue stalling every job behind it. One of the two main failure modes of an uncontained poison pill in ordered or entity scoped queues.
Retry budget, a hard ceiling on retry attempts and/or total elapsed time, preventing one bad job from retrying forever. The mechanism that stops unbounded retry; the DLQ is where jobs go after the budget is exhausted.
Replay, re enqueuing dead lettered jobs after the underlying bug or outage is fixed; safe only when the job is idempotent. The mechanism that makes the DLQ useful rather than just a better named graveyard.
Quarantine, the act of moving a failing job off the hot queue path so it cannot interfere with healthy jobs, while preserving the job for later inspection. The DLQ is the quarantine zone.
Triage, the operational loop of reading a failed/dead job, classifying it (bad data, outage, bug), and deciding to drop, fix and replay, or repair data and replay.
Alert threshold, the metric value or condition that triggers a notification to on call engineers. For DLQs, should cover both absolute depth (any unexpected arrival) and rate of growth (active ongoing problem).

Going deeper.

Read. Look up the dead letter queue or failed job documentation for the specific queue technology you're using (Sidekiq's "morgue" and retry exhaustion, BullMQ's failed jobs and moveToFailed, SQS's dead letter queue configuration, Kafka's typical dead letter topic pattern). Every system has a different default behavior, some have no DLQ at all by default, some have one but don't alert on it, some cap the payload size and truncate it. Know what yours does before you rely on it.

Practice. Run a replay drill in a staging environment before you need it in production. Deliberately enqueue a job that will fail permanently (a job with an invalid payload, or one that calls a mock downstream that always returns 422). Let it exhaust its retry budget. Confirm it lands in the DLQ with the expected metadata. Then fix the mock, replay the job, and confirm it succeeds. Time yourself doing this. You want the muscle memory so it's not a puzzle during an incident.

Explore observability. Set up a dashboard panel that shows DLQ depth over time for each queue in your system. Keep it on the same screen as queue depth and worker throughput. Train yourself to look at DLQ depth as a first class health signal, not an afterthought. A DLQ that stays at zero is healthy; one with a slow upward trend is a warning.

Bridge to rung 7. This lesson treated each job as a single atomic unit: it either succeeds or it fails, and if it fails, it goes to the DLQ. But many real jobs are multi step sequences: load a record, call an external API, update a database, emit an event. Any one of those steps can fail, and the ones before it may have already produced side effects. A crash between step 2 and step 3 leaves the job in a partially applied state. Replaying such a job, even with good idempotency on each individual step, requires that the job know where it left off. Rung 7 is about designing jobs so a retry at any point is safe: re entrant job design, checkpointing, and the more subtle problem of writing to a database and emitting an event in a way that can't go out of sync when the process crashes between those two operations.


Part 11. Retry Safe Job Design.

L07, Designing Jobs So a Retry Can't Corrupt Data.
The crash is not a bug, it's the weather: partial failure is the normal operating condition of any background job system, and your job design is the raincoat.

Tier: Advanced Lesson handle: A rewrite of one multi step job to be re entrant (steps ordered, each marked idempotent or guarded with its key, worst crash point shown surviving a re run) plus an outbox redesign of one dual write (outbox row contents, what commits together, idempotent relay).

Intuition.

Imagine you are following a recipe for a dinner party. It is a big recipe, twelve steps, some of them irreversible. You crack the eggs, you fold in the chocolate, you pour the batter, you slide the pan into the oven. Halfway through, your phone rings and you get yanked out of the kitchen entirely. Maybe the power cuts out. Maybe you just black out from excitement about the dinner party. Either way, you come back later with no memory of exactly where you were.

Now you face a choice. You can start the whole recipe over from the top, which means cracking eggs you already cracked, adding flour you already measured, doing everything twice and ending up with a completely wrong ratio. Or you can have a system: after every completed step, you put a checkmark next to it in the margin of the cookbook. When you come back, you scan down to the first unchecked step and pick up exactly there. You do not crack the eggs again. You do not add the sugar twice. You resume.

That is re entrancy. And the checkmarks are checkpoints.

There is a second problem in the recipe metaphor that is even trickier. At step nine, you have to call the catering company to order more napkins, AND you have to write the order in your house ledger so you remember you owe them money. You write it in the ledger. The phone rings again, pulled away before you dial. Now your ledger says you ordered napkins, but you never actually called. Your local record and the outside world are out of sync, and the gap between them is going to cause a problem at the dinner party.

This is the dual write problem. You cannot make "update the ledger" and "call the caterer" happen atomically. They are two separate things. The only solution is to write your intent in the ledger first, as part of the ledger update, and have someone else, a reliable assistant who checks the ledger regularly, make the call on your behalf. If the assistant gets interrupted, they just call again. As long as the caterer's system is idempotent (ordering the same napkins twice does nothing extra), everyone ends up in the right state.

That assistant checking the ledger is the relay. The intent row they read from is the outbox. This lesson is about both of these tools.

What's actually happening.

Partial failure as the normal case.

When you write a background job, the mental model most developers carry is a straight line: the job starts, runs every step, and finishes. The reality is that this straight line is only one of many possible outcomes, and in production systems over time it is not even the most common one.

Workers get killed by their orchestrator doing a rolling deploy. The machine running the worker is preempted by the cloud provider. A downstream database takes too long to respond and the job's own timeout fires. The process hits an out of memory condition on step three and the OS terminates it. The network between the worker and the queue drops for ten seconds, long enough for the visibility timeout to expire, and a second worker picks up the same job while the first is still mid flight.

In every one of these scenarios, the queue sees an unacknowledged job and re delivers it. The job starts again from the top. If your job is five steps long and you were on step four when you died, you now run steps one through three again before you get back to where you were. If any of those early steps have side effects, a charge to a payment provider, an email to a user, a record insert, you run those side effects twice.

This is not edge case territory. In a system processing thousands of jobs per day, re delivery happens regularly. Designing jobs that break on re delivery is designing jobs that break in production. You have to flip the mental model: partial failure is normal. Re runs are expected. Your job must be designed with re runs in mind from the first line.

Re entrancy: every step earns its checkmark.

A job is re entrant when running it from the beginning, at any point in its lifecycle, is safe. The two mechanisms that give you re entrancy are natural idempotency and guarded checkpoints.

Natural idempotency means the step itself cannot produce a harmful duplicate, no matter how many times you run it. Setting a status field to a fixed value is naturally idempotent, calling ten times in a row leaves the row in exactly the same state as calling it once. Deleting a record by ID is naturally idempotent, if it is already gone, the delete is a no op. Upserting by a unique key is naturally idempotent. These steps need no special protection; you can run them freely.

Guarded checkpoints are what you need for steps that are not naturally idempotent. The guard is a recorded marker: before executing the step, check whether a completion record exists for it. If it does, skip the step and move on. If it does not, execute the step and then write the completion record, ideally in the same atomic operation (a database transaction that does the work and records the checkpoint together). On a re run, the step checks the record, finds it, and short circuits without duplicating the side effect.

The checkpoint record can live anywhere that survives the crash: the primary database, a Redis key with an appropriate expiry, a row in a dedicated job steps table. The key insight is that the check and record must be atomic. If you execute the step and then write the checkpoint in a second operation, a crash between the two leaves you without the checkpoint, and the next re run duplicates the side effect. Always commit the "this step happened" evidence at the same moment you commit the step's effect.

A practical form of the checkpoint key is. The job ID is already stable and unique per logical unit of work (not per worker execution, if the same logical job is re queued and given a new execution ID, use the logical ID, not the execution ID). The step name makes it specific. Together they give you a slot that a re run can probe before touching the outside world.

Ordering: put expensive and irreversible effects last.

Within a re entrant job, ordering matters. You have steps that are cheap and easily reversed, and steps that are expensive, irreversible, or have side effects visible to the outside world. Your goal is to make the most dangerous steps as late as possible in the sequence, and the most reversible steps first.

Here is why: if a crash happens, the job re runs from the top. Every step that ran before the crash runs again. The steps that ran before the expensive/irreversible effect are therefore the ones most likely to be re run. If those early steps are all cheap and naturally idempotent (load the record, validate the state, compute derived values), re running them costs almost nothing. If you put the charge the credit card step first and the write to database step second, a crash after the charge but before the write means you charged the card, have no record of it, and will charge it again on re run.

The heuristic: arrange steps roughly in this order.
Read and validate (cheap, naturally idempotent, you are only reading).
Prepare and compute (no side effects, deterministic, cheap to redo).
Write to your own database (guarded by a uniqueness constraint or checkpoint).
Call external services or publish events (the most dangerous, most guarded, last).

Calling an external service is dangerous because you do not control what happens on their end. They may charge money, send messages, trigger their own workflows. If that call succeeds but you crash before acknowledging the job, you will call them again. This is why external calls must always be guarded by an idempotency key that you include in the request, and why that key must be stable across re runs, derived from the job's logical identity, not generated fresh on each execution.

Putting the external call last also minimizes the blast radius of the worst scenario: even if you do end up calling the external service twice, every database write that your own system depends on has already happened and been committed. Your internal state is consistent. The duplicate external call is the only thing to clean up.

The dual write problem.

There is a specific pattern that trips up even careful engineers: writing to your database and then publishing a message or calling an external API as two separate operations, with no shared transaction spanning both.

The code looks innocent. You update the order record to "shipped." Then you publish a order.shipped event to your message queue so downstream services can react. Two lines of code, clear and straightforward. But those two lines are not atomic. Between them is a gap. Into that gap, a crash can fall.

If the crash happens after the database write but before the publish: your database says "shipped," your downstream services never hear about it. They are out of sync indefinitely, until something manually reconciles them or someone notices the discrepancy.

If you try to solve this by publishing first and writing second: now the inverse is possible. Downstream services react to an event for a shipment that your database does not yet reflect. Worse, if the database write fails, you have already told the world about something that did not actually happen.

There is no ordering that makes two separate operations atomic. This is not a question of trying harder. It is a consequence of the fact that a database commit and a network publish are two fundamentally different operations that cannot be made to succeed or fail together.

The only escape is to not have two separate operations in the first place.

You cannot make a commit and a network publish atomic.

It is worth sitting with this constraint for a moment, because the temptation to paper over it is strong. You might think: what if I wrap both in a distributed transaction? Distributed transactions exist (two phase commit and similar protocols), but they carry enormous complexity, can stall when participants fail, and are generally not supported between a relational database and a message broker. Most production systems do not and cannot use them.

You might think: what if I use the message broker's transactional API, which some brokers offer? Some brokers do allow you to participate in a distributed commit, but this only works if your database driver also participates, and the operational complexity tends to be severe.

The clean solution is something different entirely. Instead of trying to make two systems agree atomically, you reduce the problem to one atomic operation: the database write. Then you let a separate process handle the publishing, without requiring the original transaction to be open.

The transactional outbox.

The transactional outbox is the pattern that solves the dual write problem without distributed transactions.

The idea is simple. You add an outbox table to your database. When your business logic wants to publish an event or trigger an external call, instead of publishing directly, it inserts a row into the outbox table describing the intent. This insert happens inside the same database transaction as the state change it corresponds to. The transaction commits both the state change and the outbox row together, or rolls back both. The two are now atomic, because they are both local database operations.

The outbox row contains everything needed to publish the event later: the topic or queue to publish to, the message payload, the idempotency key for the publish, and a sent at column that starts null.

A separate process, the relay, runs independently and continuously. It queries the outbox for rows where. For each such row, it publishes the message to the external system, then marks the row. If the relay crashes between publishing and marking, it will re read the unsent row on the next run and publish again. This is at least once publish. The consumer of those messages must be idempotent, just as any consumer of an at least once queue must be.

The relay should mark the row sent using a conditional update. This is naturally idempotent, if two relay instances race, the second update affects zero rows and produces no double mark.

The result is a system with a clear safety property: the state change and the event intent are always consistent, because they committed together. The publish is eventually consistent, there is a lag between the state change and the downstream notification, but the lag is bounded and the system is never permanently inconsistent.

This is why the outbox is worth the added complexity. Without it, you are one crash away from a permanent, silent divergence between your database and your downstream systems. With it, the worst case is a delayed publish, not a missed one.

One common implementation variation uses change data capture (CDC): rather than polling the outbox table with queries, a CDC tool reads the database's replication log and emits events for every insert into the outbox table. This removes the polling overhead and reduces latency. However, polling works correctly and is simpler to set up and reason about; CDC is an optimization worth considering once the polling approach is working well.

The workflow (copy this).

Use this process whenever you are writing or auditing a multi step background job.

Step 1: List every step.
Write out each step the job takes, in the order it currently runs, as a numbered list. Be specific, "validate the order" and "write the order to the DB" and "charge the payment method" are three steps, not one.

Step 2: Mark each step idempotent or guarded.
For each step, decide: is it naturally idempotent (upsert, set to fixed value, read only)? Or does it require a checkpoint guard? For guarded steps, name the checkpoint key you will use, which should be or equivalent.

Step 3: Find the worst crash point and verify resume behavior.
Imagine the worker is killed after each step, one at a time. For each crash point, trace what happens on re run: which steps are skipped (checkpoint found), which are re executed (idempotent), which would be dangerous (no checkpoint, not idempotent). Any step that lands in the dangerous column must be fixed before you move on.

Step 4: Reorder steps by reversibility.
Reads and validations first. Internal database writes next. External calls and publishes last. If you find an external call early in the sequence with no idempotency guard, move it later and add the guard.

Step 5: Locate any dual writes.
Search the job code for patterns where a database write is followed by a publish, an HTTP call to an external service, or any operation that has an effect outside your database. Each of these is a potential dual write.

Step 6: Move the emit into an outbox row sharing the state change commit.
For each dual write you found, refactor the publish into an outbox insert. Define the outbox row: what table it goes into, what columns it carries (topic, payload, idempotency key, sent at), and that it is inserted inside the same transaction as the state change. Remove the direct publish from the job.

Step 7: Define the relay.
Specify how the relay runs (separate process, triggered on a schedule or continuously), how it queries for unsent rows, how it publishes, and how it marks rows sent idempotently. Specify what the consumer must do to handle at least once delivery from the relay.

Produce the artifact.

Below are two templates. Fill them in for the job you are making re entrant.

Template A: Re entrant step table.

Template B: Outbox redesign block.

Pitfalls.

Pitfall 1: Assuming a job runs start to finish atomically.
The tell: a job that has never been tested under a mid run kill signal, or code that has no checkpoints because "it should only take a second." Developers assume atomicity because the happy path always completes. But the queue's at least once delivery guarantee exists precisely because completion is not guaranteed, and every job that lacks re entrancy is a corruption waiting to happen when the next deploy, OOM, or timeout strikes.
Fix: treat every step as a potential last step. Design the job so that stopping after any step and starting over from step one produces the same final state.

Pitfall 2: A non idempotent step with no checkpoint in the middle of the job.
The tell: a step that calls a third party service, inserts a record without a uniqueness constraint, or sends a notification, sitting between steps that have checkpoints before and after it. The checkpoints on either side create a false sense of safety, the dangerous step in the middle is still unprotected.
Fix: every non idempotent step must have its own guard, regardless of what surrounds it. The checkpoint for step three does not protect step three and a half.

Pitfall 3: Doing the expensive or irreversible effect first.
The tell: a job that charges a payment, sends an SMS, or updates an external inventory system in its first or second step, then writes its own database record afterward. The reasoning is usually "get the hard part done first," but this puts the most dangerous operation at the point of highest re run probability.
Fix: reorder so every external call with real world consequences is the last thing the job does, after all internal state is safely committed and checkpointed.

Pitfall 4: Dual write with no outbox, database and downstream drift silently.
The tell: code that does followed by or as two sequential lines with no shared transaction and no retry logic on the publish side. This is the most common source of subtle, hard to diagnose inconsistencies in job heavy systems.
Fix: move the publish intent into an outbox row inserted in the same transaction as the state change. Never publish directly from inside a job that also writes to the database in the same logical operation.

Pitfall 5: A relay that publishes without marking sent, publishes forever.
The tell: relay code that queries for unsent rows, publishes them, and then does not update sent at, or updates it in a separate, non atomic step that is easy to skip. The next relay run picks up the same rows again. The consumer receives a stream of duplicates.
Fix: always mark the row sent immediately after a successful publish, using a conditional update  so a concurrent relay run that also published the same row does not double mark. The relay loop must be: publish, then mark sent, always.

Pitfall 6: Treating the outbox relay as exactly once instead of at least once plus idempotent consumer.
The tell: a relay implementation described as "so the consumer only ever gets each event once," or a downstream consumer that has no deduplication logic because "the outbox handles it." The outbox guarantees at least once publish, not exactly once. A crash between publish and mark sent will cause a re publish on the next relay run.
Fix: design consumers of outbox relayed events to be idempotent, keyed on the same idempotency key the outbox row carries. The outbox eliminates the lost event problem; it does not eliminate the duplicate problem. That is the consumer's job, and it is a tractable one.

Terms used.
Partial failure, a multi step job dying partway through, leaving some steps done and some not; treated as the normal case, not an exception.
Re entrant, a job designed so that starting it over from the beginning at any point is safe, via idempotent steps and checkpoints.
Checkpoint, a recorded marker of progress within a multi step job so a re run resumes from the last completed step instead of restarting. The marker is committed atomically with the step's effect, and checked before re executing the step on a re run.
Dual write problem, writing to your database and then publishing a message or calling an external API as two non atomic operations, so a crash between them leaves them inconsistent.
Transactional outbox, a table written in the same transaction as a state change to record a side effect intent, later published at least once by a relay, solving the dual write problem.
Relay (dispatcher), the separate process that reads the outbox and publishes its events at least once, marking them sent idempotently.
Atomicity, the property that a set of operations either all succeed or all fail together; there is no in between state visible to observers.
At least once publish, the guarantee the relay provides: every outbox row will be published, possibly more than once if the relay crashes between publish and mark sent.
Idempotency key, a stable identifier (order ID, request id, hash of inputs) that names a unit of work so repeats can be recognized and made no ops.
Naturally idempotent, an operation (set to fixed value, upsert by ID, delete by ID) that is safe to repeat with no extra machinery.
No op, a second attempt that detects the work was already done and returns the prior result without re applying the effect.
Re delivery, the queue handing the same job to a worker again because it could not confirm completion.
Blast radius, how much damage a wrong outcome (here, a duplicate run or a failure) causes; used to prioritize which jobs need the most protection.

Going deeper.

Read:
Search for "transactional outbox pattern" alongside the name of your database. Postgres implementations often use a dedicated table with on the relay query to prevent concurrent relay instances from double publishing. Understanding this locking pattern is important for writing a relay that is both correct and performant.
Read about change data capture (CDC) as an alternative to polling based relays. CDC tools read the database replication stream and can emit outbox events with much lower latency than a polling interval allows. The tradeoff is operational complexity: you now depend on the replication stream's availability and lag.
Look into how saga patterns handle long running multi step workflows where each step has compensating transactions. Sagas are re entrant job design taken to its logical conclusion for complex distributed workflows, each step is a separate job, each with its own idempotency key and its own compensating step if the saga must unwind.

Practice:
Take a four step job from your current codebase (or design a hypothetical one: validate user, create subscription record, charge payment, send welcome email). Fill in Template A above. Find the worst crash point. Now reorder to push the dangerous step as late as possible.
Identify one place in your codebase or in a design you are familiar with where a database write is followed by a publish or external call. Draft the outbox redesign using Template B. What would the relay query look like? What would the consumer need to check for deduplication?

Bridge to Rung 8:
Everything you have built here, re entrant steps, checkpoints, ordered effects, the outbox, applies to jobs that fire because something happened: an event, a request, a workflow step completing. Rung 8 adds a new failure axis: time. When a job fires on a schedule, you gain new ways to break things. Two instances of the same cron job can overlap and step on each other. The scheduler can go down and come back up with no memory of what it missed. A clock transition can cause a job to fire twice in the same logical window or not at all. All of the re entrancy thinking from this rung still applies, and you need an additional layer on top: expiring locks to prevent overlapping runs, explicit policies for missed ticks, and time window idempotency keys so a double fire in the same hour does not double count. That is what Rung 8 is about.


Part 12. Scheduling Cron Hygiene.

L08, Scheduling and Cron Hygiene.
The clock is not your friend by default: periodic work carries its own failure modes, overlap, missed ticks, double counts, and DST surprises, that have nothing to do with the job's business logic, and each one requires a deliberate design decision.

Tier: Advanced Lesson handle: A scheduling design for one recurring job: the overlap preventing lock and its expiry, the explicit missed tick policy with justification, the time window key, the schedule tick enqueues only split, and one clock hazard with its mitigation.

Intuition.

Picture a town clock tower in the center of a village square. It chimes on the hour, every hour, reliably enough that people set their pocket watches by it. Now imagine the gears jam for twenty minutes at noon, no chimes during the jam. When the mechanism finally clears, what should it do? Strike noon once and move on? Strike noon twelve times to make up for every missed minute? Chime once for each of the hours between noon and now, so the village gets twelve, one, and two in quick succession? Or just wait quietly until one o'clock and resume the normal pattern?

There is no universally correct answer. A town that uses the chime only to know the rough time of day is fine with any policy. A town that uses the chimes to synchronize shift changes at a mill had better backfill. A town that uses them to signal the opening of the daily market should never backfill, striking noon at 12:48 would be actively misleading. The right policy depends entirely on what the chimes mean to the people listening.

Now add a second complication: the clock tower has a twin in the next village, and on certain ceremonial days both towers are supposed to chime together. If neither tower knows the other exists, you get a cacophony. This is the overlap problem, two copies of the same job running simultaneously because the first one ran long, or a second scheduler came up while the first was still alive.

And then there is the spring forward night. The local clockmaker adjusts the tower at two in the morning by jumping straight to three. Any job scheduled for 2:30 simply never fires. In the autumn, when three o'clock becomes two o'clock again, a job scheduled for 2:30 fires twice. Your software doesn't live in a physics respecting universe where time is monotone; it lives in a timezone aware one, and timezone aware time is political.

Finally, mechanical gears drift. A tower that ran perfectly for a year is off by two minutes by spring. On a single machine this rarely matters. On a fleet of machines, each with its own slightly skewed clock, the job that "runs at 00:00" on host A may fire four seconds after it fires on host B, and if both think they're the authoritative runner, you have two concurrent invocations.

All four problems, overlap, missed ticks, double counts, clock hazards, are solved not by being clever about timing, but by treating scheduling hygiene as a set of explicit, documented design decisions backed by durable machinery. That is what this lesson is about.

What's actually happening.

Overlap: the run that outlasts its interval.

A scheduled job fires at interval T. If the job takes longer than T to complete, the next tick arrives while the first run is still alive. In a naive setup, where the scheduler just fires a new run on every tick regardless, you now have two copies of the job executing concurrently. In a well designed system the fact that jobs are idempotent and retryable is no substitute for preventing this: two concurrent rollups can race each other on the same database rows, double charge a ledger, or produce twice the records in an output table. Idempotency of repeated sequential runs does not protect you from concurrent runs, because both copies are interleaving their reads and writes against the same state at the same time.

The other version of overlap is multi host scheduling. If you deploy your application to three instances and each instance has a scheduler running, you can have three fires per tick, every tick, because each host thinks it is the only scheduler. Many teams discover this the hard way after a deployment that went from one instance to three.

The distributed lock and why it must expire.

The standard tool for preventing overlap is a distributed lock (sometimes called a lease). Before doing any work, the scheduler attempts to acquire a lock with a well known name, something like. Only one holder can hold that lock at a time. If another runner tries to acquire it while it is held, the acquisition fails and that runner walks away without doing the work. Simple enough.

The critical detail, and the one most often omitted, is that the lock must have a finite expiry, sometimes called a TTL (time to live). Here is why: if the process that holds the lock crashes, is killed by the OS, or gets network partitioned away from the lock store, it will never explicitly release the lock. Without an expiry, the lock is now held forever by a dead process and no future run can ever acquire it. The job stops firing permanently, silently. Nobody notices until something downstream complains that data hasn't been refreshed in three days.

Setting the expiry is its own design decision. It should be long enough that a normal run, even a slow one, will complete and release the lock before the expiry fires. But it should be short enough that a crashed holder doesn't block the job for an intolerably long time. A good starting heuristic: set the expiry to two to three times the 99th percentile observed runtime of the job, with a floor that is comfortably above the maximum expected runtime under heavy load. Then monitor the actual runtime. If jobs start approaching the expiry threshold, you have a problem regardless of the locking strategy, a job that might run past its lock expiry can race itself.

There is a subtle failure mode here worth naming: a lock with too short an expiry on a slow job means the expiry fires before the job finishes, a second runner acquires the now expired lock and starts, and you have two concurrent runs again, exactly what you were trying to prevent. The lock gives you safety only if its expiry exceeds the worst case honest runtime.

Some implementations use a "fencing token" pattern on top of the lock to detect this scenario: the lock store assigns an incrementing token to each holder, and the job passes that token with every write it makes; the data store rejects writes from an older token. This is robust but requires infrastructure that many teams do not have. For most production schedules, a well chosen expiry combined with runtime monitoring is sufficient.

Only one scheduler instance wins the lock each tick; the loser skips cleanly instead of double firing.

Missed tick policy: the decision you must make explicitly.

When a scheduler restarts after being down, it may discover that one or more ticks fired while it was offline. What it does next should be a documented policy, not whatever the framework happens to do by default.

There are three canonical options.

Skip. Treat missed ticks as if they never happened. Resume from the next normal tick. This is the right policy for jobs that represent "do this regularly going forward" rather than "process everything that happened." An hourly cache warming job should skip. Running it four times in a row because the scheduler was down for three hours would flood the cache with redundant work and accomplish nothing extra.

Run once on recovery. Fire the job exactly once when the scheduler recovers, regardless of how many ticks were missed. This is appropriate when the work is edge triggered rather than interval triggered, you care that it runs after the outage, not how many times it missed. A daily data quality report should probably run once on recovery so the team has a fresh report, even if they missed yesterday's.

Backfill each missed interval. Enqueue one run per missed tick, in order. This is correct for jobs that are strictly additive over time, if each run processes the events from exactly one time window and those windows must not have gaps, you need backfill. A billing aggregation that sums one hour of transactions per run has to backfill; skipping an hour means a customer's bill is wrong.

The reason you must choose and document this explicitly, rather than accepting the framework default, is that the right answer is different for almost every job, and the wrong answer can cause serious data problems. A backfill policy on a job that is not designed to be safe when run multiple times concurrently can corrupt data. A skip policy on a billing aggregation means revenue disappears from reports. Neither framework knows your business logic; you do.

Window idempotency: keying the job on its time window.

A properly designed scheduled job is idempotent on its time window. That means if the daily rollup job for 2024 03 15 runs twice, because the scheduler recovered and fired twice, or because an operator manually triggered a rerun, or because a transient failure caused a retry, the second run detects that the rollup for 2024 03 15 already exists and exits without doing any work. The output is the same as if it had run once.

The mechanism is the same one used throughout this guide: an idempotency key. For scheduled jobs, that key is typically constructed from the job's name and its time window. A daily rollup job uses the calendar date. A five minute aggregation job uses the start of interval timestamp truncated to the nearest five minutes. This is "window idempotency", the job is idempotent with respect to the window it covers.

The window key should be derived from the canonical window boundary, not from the wall clock time when the job happens to fire. A daily rollup that runs at 00:01 and derives its key from now will use a different key on a rerun at 00:03. That defeats the entire purpose. The scheduler (or the job itself, if it receives the window as an argument) must compute the canonical boundary: midnight of the target date, the start of the target five minute bucket, and so on.

Window idempotency is what separates "re runnable without fear" from "touch only with great care." Once you have it, manually triggering a rerun of a scheduled job to recover from a bug becomes a safe, routine operation rather than a risky one that requires careful coordination.

Clock hazards: drift, local time, and DST.

Machine drift is the slow, continuous divergence between a machine's local clock and true time. Individually it is rarely significant, a modern server drifted by a few seconds is not going to cause a missed job. Across a fleet of machines, however, drift means that no two machines agree on exactly what time it is. If three machines all think they are the authoritative scheduler and there is no distributed lock, you can see three near simultaneous fires separated by a few seconds, each firing because "it's now past the scheduled time" according to that machine's clock. The lock solves multi host firing, but drift is still worth keeping in mind as context for why clock based scheduling is inherently approximate.

"Every 24 hours" versus "at 02:00 local" is a common source of confusion. A job configured as "run every 86,400 seconds starting from first boot" will drift against wall clock time because the intervals accumulate with the process's uptime rather than being anchored to calendar time. A job configured as "run at 02:00 in America/New York" is anchored, but is exposed to DST transitions.

Daylight saving time creates two specific failure modes for calendar anchored jobs.

In the spring forward transition, the clock jumps from 2:00 to 3:00 directly. Any job scheduled for 2:30 on that night does not fire, there is no 2:30. This is easy to miss because it happens once a year and the job simply silently does not run. If the job has a backfill policy and recovers, you might not notice until the next morning when data is stale.

In the fall back transition, the clock goes from 2:00 to 1:00, meaning 2:30 happens twice. A job scheduled for 2:30 may fire twice on that night. If the job is not window idempotent, this means two runs against the same data window, potentially double counting.

The mitigation is to schedule sensitive jobs in UTC, not local time, and to convert only at display/reporting boundaries. UTC has no daylight saving transitions. A daily rollup scheduled to run at 06:00 UTC will fire at 01:00 Eastern in winter and 02:00 Eastern in summer, which is fine as long as the job operates on UTC anchored time windows. For jobs that must operate on local calendar days (a nightly report for a single timezone business), use the canonical wall clock offset for that timezone and explicitly test the DST transition nights.

The hygiene rule: separate scheduling from work.

The single most important structural decision in cron hygiene is this: the scheduler's only job is to enqueue. It should not do the actual work.

A tick fires. The scheduler acquires the lock. The scheduler enqueues a job with the time window argument attached. The scheduler releases the lock. Done. The actual work, querying, transforming, writing, notifying, happens in a separate worker process, through your normal job queue with all its retry, idempotency, and dead letter machinery.

The reasons this separation matters are compounding.

First, a heavy job running inside the scheduler blocks the scheduler from firing other jobs on time. If you have ten scheduled jobs and one of them takes eleven minutes when the interval is ten, the scheduler thread is occupied and all other jobs are delayed.

Second, if the heavy work crashes or throws, you want the retry machinery to handle it, exponential backoff, a retry budget, eventually a dead letter queue. None of that exists in a raw cron expression. A job running directly in the scheduler either crashes the scheduler process or gets retried in some ad hoc way that doesn't integrate with your observability.

Third, and most importantly: the "work" part of a scheduled job has identical durability requirements to any other background job. It needs to be persisted, retried, and observed. Moving it into the job queue gives you all of that for free. The scheduler becomes a thin, fast, reliable tick generator.

The architecture looks like this: your scheduler process holds a distributed lock, fires a tick, enqueues a job with a payload like, and releases the lock. The worker picks up that job, checks its idempotency key, does the work, and acks. If the worker crashes mid run, the queue re delivers. If the job fails permanently, it lands in the DLQ. The scheduler itself is simple and reliable because it does almost nothing.

The workflow (copy this).

Follow these five steps when designing any new scheduled job.

Step 1: Add an expiring distributed lock.

Before the scheduler does any work on a tick, it acquires a lock named after the job (for example, ). The lock's expiry should be set to at least two times the longest observed runtime of the job, or, if no history exists, a conservative upper bound based on the data volume involved. Record the chosen expiry value and the reasoning in the job's design document. If you cannot acquire the lock (another instance holds it), log that fact and return without doing anything. Do not silently swallow the skip, observability matters.

Step 2: Choose and justify the missed tick policy.

Look at what the job does and ask: if I missed three ticks, should I run three times, once, or zero times? Write down the policy and the reason. "Skip, this job warms a cache; multiple runs provide no additional value and would cause redundant load." or "Run once, this generates a daily report; one recovery run gives operators a fresh report, repeated runs are wasteful." or "Backfill, this aggregates hourly billing events; a gap in runs means a gap in the ledger." Configure your scheduler accordingly, or implement the policy manually if your scheduler does not support it natively.

Step 3: Define the time window key.

Identify the canonical time boundary that defines one unit of the job's work. For a daily job, this is the calendar date in UTC (or in the local timezone if the business logic demands it, document which). For a five minute aggregation, this is the start of interval timestamp truncated to the nearest five minutes in UTC. The scheduler should pass this value explicitly to the job as a payload argument. The job constructs its idempotency key from its name plus this value, records it in the dedup store before doing any work, and exits as a no op if the key is already present.

Step 4: Split tick from work.

The scheduler should only enqueue. The tick handler acquires the lock, computes the time window argument, enqueues one job onto the durable queue, and releases the lock. The job queue, workers, retry policy, DLQ, and observability all handle the rest. If your current implementation does the work inline in the scheduler tick, refactor it: extract the work into a job class, and replace the inline execution with a single enqueue call.

Step 5: Name one clock hazard and its mitigation.

For each scheduled job, identify the most relevant clock hazard and document how you handle it. Common choices: "DST double fire, mitigated by scheduling in UTC." or "Multi host duplicate fire, mitigated by distributed lock in step 1." or "Drift across fleet, acceptable; lock ensures single execution per tick." This step is brief, but writing it down forces you to think about which hazard is most dangerous for this specific job.

Produce the artifact.

Below is the scheduling design block. Fill one out for every recurring job in your system and keep it alongside the job's code.

Pitfalls.

Pitfall 1: No overlap lock
The tell: two or more workers are processing the same scheduled job concurrently, resulting in duplicate output rows, double charges, or inflated metrics. Often first noticed not as an error but as data that looks "too big" by exactly a factor of two or three.
Fix: add a named distributed lock acquired before any work begins. Verify it is in place before deploying to a multi instance environment, because a single instance test will never catch this failure.

Pitfall 2: A lock with no expiry
The tell: after a deployment, restart, or crash of the scheduler, the scheduled job silently stops firing entirely. The queue stays empty. Downstream consumers see stale data. The only way to recover is to manually clear the lock from the lock store.
Fix: every distributed lock for a scheduled job must have a finite expiry. Set it, document it, and add a metric that fires when the lock was acquired via expiry rather than via explicit release, this tells you that a previous run crashed without cleaning up.

Pitfall 3: Doing heavy work in the scheduler tick
The tell: scheduled jobs are delayed relative to their configured interval. Adding more scheduled jobs makes all of them run later. The scheduler log shows ticks firing at irregular intervals. Timeouts inside the scheduler start appearing.
Fix: the scheduler tick does only three things, acquire the lock, enqueue a job, release the lock. All actual work moves to a worker job on the durable queue. This is the schedule from work split. It takes roughly an hour to refactor and pays dividends immediately.

Pitfall 4: No missed tick decision
The tell: after an outage or deployment, the system behaves unpredictably. Sometimes jobs run multiple times for past intervals; sometimes they skip silently; sometimes they backfill. The behavior depends on which scheduler framework version is deployed and which configuration flags are set. Operators can't predict what will happen after a restart.
Fix: make the missed tick policy explicit in configuration and in documentation. Test it by deliberately stopping the scheduler for a few intervals in a staging environment and observing what happens on restart. Do this once per job, not once per system.

Pitfall 5: Keying the dedup check on wall clock time instead of the canonical window
The tell: reruns and retries of a scheduled job do not hit the idempotency check and therefore re execute the work, producing duplicate output. The dedup store accumulates keys like and, every run gets a unique key and none of them collide.
Fix: the time window key must be the canonical boundary of the window, computed once by the scheduler and passed as a payload argument, not derived from now inside the worker. The worker uses the argument it received, not the current time.

Pitfall 6: Ignoring DST and timezone for sensitive schedules
The tell: once or twice a year, a scheduled job fires twice in the same night, or not at all. Because this happens infrequently, it is rarely caught in testing and often only discovered when downstream data shows an anomaly the morning after the clock change.
Fix: schedule all jobs in UTC unless there is a specific business requirement for local time firing. For jobs that genuinely must fire at a specific local time, audit the behavior on both DST transition nights in staging. Ensure the job is window idempotent so a double fire on fall back is harmless, and ensure there is a recovery path for the spring forward skip (typically handled by the missed tick policy).

Terms used.
Cron, a time based scheduler that fires jobs at fixed intervals or calendar times, typically configured with an expression that encodes the schedule.
Scheduler, the process or component responsible for watching the clock and deciding when to trigger a job; in well designed systems it does only this and does not execute the work itself.
Overlap, the condition where a new instance of a scheduled job starts before the previous instance has finished, because the job's runtime exceeded the interval.
Distributed lock, a lock held across processes or machines so only one instance of a job can run at a time; must have a finite expiry so that a crashed holder does not block the job permanently.
Lease, another name for a distributed lock that emphasizes its time bounded nature; the holder "leases" the right to execute for a bounded duration.
Lock expiry, the TTL (time to live) set on a distributed lock, after which the lock is automatically released by the lock store even if the holder never explicitly releases it; the primary defense against a crashed holder blocking all future runs.
Missed tick, a scheduled fire that did not happen because the scheduler was down or unavailable during the window when it should have fired.
Backfill, a missed tick policy in which the scheduler (or the job) runs once for each interval that was missed, in order, to process all skipped work.
Window idempotency, the property that a scheduled job is safe to run more than once for the same time window, because it keys its dedup check on the canonical window boundary rather than on the current time.
Clock drift, the gradual divergence of a machine's local clock from true time, which across a fleet means no two hosts agree on exactly what time it is; relevant to multi host scheduling.
Daylight saving (DST) hazard, the clock transition (spring forward or fall back) that either skips an hour, causing a job to fire zero times, or repeats an hour, causing a job to fire twice on the affected night.

Going deeper.

Read:
Distributed locks are a deep topic. The Redis documentation on explains the simplest implementation. Martin Kleppmann's critique of Redlock (his "How to do distributed locking" essay) is essential reading for understanding the fencing token pattern and when a simple lock is and is not sufficient. The core insight: a lock without fencing only prevents concurrent runs under normal conditions; it does not prevent a slow, lock expired run from overlapping with a new holder.
For DST hazards, the IANA timezone database documentation explains why "local time" is politically defined and why UTC is the only stable anchor for scheduled work.

Practice:
Take a daily job in your current system (or design one on paper) and fill out the scheduling design block completely. Pay particular attention to the missed tick policy, most teams discover they have never consciously chosen one.
Design a second job that runs every five minutes. Notice how the time window key format changes. Notice how the missed tick policy question feels different at five minute granularity versus daily granularity.
Deliberately stop your scheduler in a staging environment for three intervals. Restart it and observe what happens. Does the observed behavior match your documented missed tick policy?

Bridge to Rung 9:
With the overlap lock, the missed tick policy, window idempotency, and the scheduler/worker split all in place, you have done everything a responsible system can do to make periodic work reliable. At this point a natural question emerges: for any given job run, can you actually guarantee that its effect lands exactly once in the world? Rung 9 examines the exactly once boundary, why exactly once delivery over an unreliable network is provably impossible, how "effectively once" is constructed in practice by layering at least once delivery, idempotent processing, and a deduplication retention window, and precisely where that guarantee stops. The scheduled job, with its window idempotency key, is a perfect case study: you can achieve effectively once for the job's database write, but the guarantee does not automatically extend to every external side effect the job produces. That boundary is what Rung 9 maps.


Part 13. Exactly Once Boundary.

L09, The Exactly Once Boundary.
The promise nobody can keep: exactly once delivery is mathematically impossible over an unreliable network, but effectively once effect is absolutely achievable, by combining at least once delivery, idempotent processing, and a dedup store with a thoughtfully sized retention window.

Tier: Expert Lesson handle: A one page effectively once design for one critical effect: why exactly once delivery is impossible here, the three ingredients (at least once source, idempotent processing, dedup store with key/store/retention window including late duplicate behavior), and every boundary crossing with whose dedup covers it.

Intuition.

Picture two generals on opposite hills, separated by a valley full of enemy soldiers. They need to coordinate a simultaneous attack, if only one attacks, they lose. General A sends a messenger through enemy territory: "Attack at dawn." The messenger might be captured. General A doesn't know if the message arrived. So General A sends another messenger. And another. General B receives the first one and sends a confirmation back: "Understood, dawn it is." But that confirmation messenger might also be captured. General B doesn't know if the confirmation arrived. So General B sends another confirmation. And another.

Here is the problem: no finite sequence of messages can give both generals certainty at the same time. Whatever the last message is, the sender of that last message can never know it arrived. The very act of confirming introduces a new uncertainty. The protocol can converge toward confidence, each message reduces the probability of catastrophic miscoordination, but it can never reach mathematical certainty while the channel remains unreliable.

This is the Two Generals problem, and it is not a puzzle with a clever solution. It is a proof that the solution does not exist.

Now map this onto a queue and a worker. Your queue sends a job to a worker. Did the worker receive it? The worker processes it and sends an acknowledgement back. Did the queue receive the ack? The queue could have crashed between delivery and ack. The worker could have crashed between processing and ack. The network could have dropped the ack while the work was already done. Every handshake introduces a gap where uncertainty lives.

The practical conclusion every serious distributed systems engineer eventually reaches is this: you do not aim for exactly once delivery. You aim for at least once delivery (because dropping work is usually worse than repeating it) and then you make the processing side safe to repeat. The generals stop chasing the impossible guarantee and instead agree: "We attack at dawn. If we get confused, we attack again. We've planned so that a double attack doesn't hurt us."

That is the shift from exactly once delivery to effectively once effect. It is not a compromise. It is an engineering discipline that is actually achievable.

What's Actually Happening.

Exactly once delivery is provably impossible over an unreliable network.

The Two Generals problem is the informal framing. The formal result behind it is the FLP impossibility theorem and the broader CAP theorem family, but you do not need to memorize acronyms. What you need to internalize is the structural reason: any handshake protocol over a lossy channel has a final message, and the sender of the final message cannot distinguish "they got it" from "they didn't."

Practically, this means: a queue cannot guarantee that a job runs exactly once. It can guarantee at most once (acknowledge before processing, if the worker crashes, the work is lost and never retried) or at least once (acknowledge after processing, if the ack is lost, the work runs again). Both of these are real, useful guarantees. Exactly once is not a real delivery guarantee. It is a marketing claim.

When you hear "our broker supports exactly once delivery," what is almost always meant is something narrower and scoped: a read process write loop that is internally atomic within the broker's own storage. Kafka's exactly once semantics, for example, mean that if you consume a message, process it, and produce an output message to another Kafka topic, that produce and commit can be made atomic with the consume and commit inside Kafka's own transaction protocol. The effect of the processing lands in Kafka exactly once. The moment you step outside that closed loop, writing to a database, calling a payment API, sending an email, the exactly once guarantee stops at the broker's edge.

This is not a criticism of those systems. It is a precise description of what scope the guarantee covers. An engineer who understands this boundary can use Kafka transactions for exactly what they're good for. An engineer who doesn't understand it will assume their email got sent exactly once and will be wrong.

Effectively once = at least once delivery + idempotent processing + deduplication.

This is the constructive alternative to exactly once delivery. It has three ingredients, and you need all three.

At least once delivery means the job will run at least once, and may run again if something goes wrong before acknowledgement. You accept that repetition is possible. This is the default behavior of essentially every production queue: BullMQ, Sidekiq, Celery, SQS, RabbitMQ, and most managed brokers default to at least once. The queue holds the job until the worker explicitly acks it, so a crash before the ack causes re delivery.

Idempotent processing means the work the job does has been designed so that running it twice has the same final state as running it once. This was covered in depth in Rung 4 (idempotency keys, naturally idempotent writes, atomic recording) and Rung 7 (re entrant multi step jobs, checkpoints, the transactional outbox). At Rung 9 you are building on those foundations. The key insight here is that idempotent processing is necessary but not sufficient for effectively once. Idempotency alone says "if the same work happens twice, the database ends up in the same state." That's great. But it does not prevent the duplicate from triggering side effects (like an external API call) that are outside your database and not natively idempotent. Which is why you also need the third ingredient.

Deduplication is the active filter that detects a repeat attempt and short circuits it before any effect, including external side effects, is applied. The dedup mechanism checks whether this job has already been processed, and if so, returns the stored result without doing the work again. This is what makes the "once" in effectively once precise: not just "the database state converges to the same value," but "the downstream effects fire exactly once."

Together: the at least once source says "I will deliver this work at least once, possibly more." The idempotent processing says "my internal state is safe to write multiple times." The dedup store says "I have already processed this, here is the prior result, nothing new fires." The combination means the observable effect lands once.

The dedup store.

The dedup store is the concrete implementation of the deduplication filter. It has three components that must be specified together:

The key. The dedup key is a stable identifier for one unit of work. "Stable" means it does not change between the original delivery and any re delivery. It must be derived from the inputs that define the work, not from anything mutable or runtime generated. Good sources: a UUID generated by the producer and stored in the job payload, a hash of the canonical inputs (e.g., ), or a composite natural key (e.g., ). Bad sources: a timestamp generated by the worker, a database auto increment, anything that changes per attempt.

The key must be set at enqueue time by the producer and carried in the job payload. It cannot be computed by the worker, because different worker instances would compute it independently and might not agree, or, if the job is being re delivered, the worker on the second run needs to look up the same key the first run stored.

The store. This is where seen keys are recorded. Three common implementations:

A unique index on a processed jobs table in your relational database. You insert a row with the idempotency key when the job begins (or completes); a second insert with the same key fails with a unique constraint violation, which the worker catches and interprets as "already done." This has the advantage of being atomic with other database writes (you can use a transaction), which is important when the effect itself is a database write.

A Redis SETNX (set if not exists). The worker attempts to set the key; if it succeeds, it proceeds with the work and records the result; if it fails (key already exists), it treats the job as a duplicate and returns the cached result. Redis SETNX is fast and low latency, which matters if your dedup check is on the hot path. The disadvantage is that Redis is not transactionally coupled to your relational database, so you have a potential gap where you've set the Redis key but the work hasn't completed yet (a crash here leaves you stuck).

A dedicated dedup table (dedup log, seen keys, idempotency keys). A purpose built table with columns for key, result (serialized), created at, expires at. This gives you query visibility, easy TTL management (delete WHERE expires at NOW), and the ability to store the result alongside the key so cache lookups are unified with dedup lookups.

All three approaches share the same requirement: the check and record must be atomic. If two workers process the same job concurrently (which happens, queue brokers are not guaranteed to deliver to exactly one worker at any instant), both must not proceed. The unique index handles this via the database's constraint enforcement. SETNX handles this via Redis's single threaded command execution. You do not implement this with a SELECT then INSERT, that is a race condition. Rung 4 covered this in depth.

The retention window. This is the amount of time you keep a key in the dedup store before expiring it. It is the site of a genuine engineering tradeoff.

If you keep keys forever, your dedup store grows without bound. For a high volume system processing millions of jobs per day, an unbounded dedup table will eventually become a storage and query performance problem.

If you expire keys too soon, a genuinely late re delivery of an old job will slip through the dedup filter. The worker will not find the old key, will treat the job as fresh, and will re apply the effect. Whether this causes a problem depends entirely on whether that effect was idempotent by other means (your database upsert might save you) or had external side effects (the charge fires twice, the email sends again, the webhook fires again).

Sizing the window is not a formula, it is a judgment call based on two inputs:
Max realistic re delivery delay: How long can a job sit in a retry queue, a DLQ, or a delayed requeue before being re processed? If your retry budget allows 10 attempts with exponential backoff topping out at 24 hours, your max re delivery delay for a non dead lettered job is roughly 24 hours. If you replay DLQ jobs manually and the team might not notice for a week, add another week. Double or triple it for safety.
Storage cost per key: How much space does one key + result take? How many unique jobs per day? Keys per day no window in days no bytes per key = rough storage budget. For most systems, 30 day windows on reasonable key sizes are entirely tractable. For very high throughput systems, you tune based on actual numbers.

A reasonable default starting point for most systems is a 7 to 30 day window, with a bias toward the longer side for jobs with significant external side effects (payments, notifications, third party API calls). For internal bookkeeping jobs with naturally idempotent writes, a shorter window is fine.

The dedup store is not the only line of defense, idempotent processing catches the duplicates that slip through an expired window, but the dedup store is what prevents external side effects from firing again, and that is what makes the window sizing consequential.

Late duplicate behavior.

When a duplicate job arrives after the key has expired from the dedup store, your system falls back entirely to the idempotency of the processing itself. Ask: if this job runs again after the window has closed, what happens?

For purely internal effects (database writes), Rung 7's re entrant checkpoint pattern handles it: the write is an upsert or conditional update, the final state is the same.

For external effects, sending an email, charging a card, calling a webhook, there is no automatic safety net. These need the provider's idempotency key (covered below) or explicit "have I already sent this?" checks in your own records ("has this order already been emailed?").

Late duplicate behavior should be a deliberate design decision documented in your effectively once design, not an assumption that "it'll be fine."

System boundaries: where your guarantee stops.

This is the most important and most commonly misunderstood part of the effectively once model.

Your dedup store covers your system. It knows about job attempts that arrive at your worker. It does not know, and cannot know, about the behavior of the systems you call.

External API calls. When your job calls a payment processor, a messaging API, a third party notification service, or any HTTP endpoint outside your codebase, your idempotency mechanism does not extend to that call. If the HTTP request succeeds but the response is lost in transit (network hiccup), your worker may retry the call. Whether that retry is safe depends entirely on whether the external provider supports idempotency keys.

Many production grade payment and messaging APIs do support idempotency keys: you pass a header or body parameter (often or ) with a stable identifier, and the provider guarantees that if they have already processed that key, they will return the cached result without executing the operation again. This is the provider's dedup store. When the provider supports this, you must use it. Pass the same idempotency key you derived for the job, or a derivative of it scoped to the specific external call, as the provider's idempotency key. Do not generate a new random key on each attempt. That would defeat the purpose entirely.

The provider's own idempotency key covers the boundary your dedup store cannot reach.

When the provider does not support idempotency keys, you must implement a read before write check using your own records: "do I have a row in my orders charges table showing this order was already charged?" This trades the provider's dedup for a local dedup of your own record of the external call. It is imperfect (the charge might have succeeded at the provider but your record write might have failed), which is why provider supplied idempotency keys are strongly preferable and worth checking for before assuming they don't exist.

Downstream consumers. Your job publishes a message to another queue, emits an event, or writes to a topic. The downstream system consumes your output. Here is the boundary: your at least once output is their at least once input. Your dedup store covered the work your worker did. It did not deduplicate the messages you published. If your job ran twice (before your dedup store caught it), the downstream consumer received two messages. If your job ran once but published two messages due to a crash between publishes, the downstream consumer still received two messages.

The downstream consumer needs its own dedup mechanism. This is not an edge case, it is the ordinary consequence of composing at least once systems. The advice "make your jobs idempotent" does not propagate downstream automatically. Each consumer in a pipeline is responsible for its own dedup. This is why well designed event driven systems include idempotency keys in their event payloads: the producer stamps each event with a stable ID, and each consumer uses that ID to deduplicate independently.

The transactional outbox boundary. Rung 7 covered the outbox pattern: instead of writing to the database and then publishing (a dual write that can crash between the two), you write to an outbox table inside the same transaction as the state change, and a relay publishes from the outbox at least once. The dedup guarantee here is: the state change lands exactly once (it's in the transaction). The message published by the relay may land at least once at the consumer. The consumer still needs to deduplicate. The outbox solves the dual write problem, it does not propagate effectively once semantics to consumers.

Broker "exactly once" claims and their scope.

To be concrete about what broker level exactly once means in practice: some brokers implement atomic transactions over their own internal state. When you read a message, process it, and write the result back into the same broker (Kafka topic to Kafka topic, for example), the broker can make the consume and produce atomic within its own transaction protocol. This eliminates duplicate processing within that closed read process write loop.

But this is a closed loop. It works because both the input (consumed message) and the output (produced message) are managed by the same system with transactional guarantees. The moment a side effect leaves this loop, a database write to Postgres, a REST call to Stripe, a write to S3, the broker's transaction does not cover it. The exactly once guarantee evaporates at the boundary of the broker's own storage.

Understanding this scope prevents a common mistake: assuming that "we use Kafka with exactly once semantics turned on" means the entire job is protected from duplicates. It means the Kafka internal part is protected. Everything else still needs the standard at least once + idempotency + dedup pattern.

The Workflow (copy this).

Use this six step sequence when designing effectively once guarantees for any critical job.

Step 1: State why exactly once delivery is impossible here.

Write one or two sentences for your design doc naming the specific failure modes that cause re delivery in your system. Examples: "If the worker crashes after processing but before acking SQS, the visibility timeout expires and the message re delivers." or "If our relay retries a failed HTTP publish, the downstream consumer sees the message more than once." This step forces you to identify your at least once source rather than assuming you have a magic exactly once substrate.

Step 2: Name the at least once source.

Identify every place in the pipeline where a message or job can be delivered more than once. Common sources: queue re delivery after visibility timeout, relay re publishing from the outbox, DLQ replay, manual re enqueue after an outage. List them explicitly. This is the set of cases your dedup must cover.

Step 3: Specify idempotent processing.

Cross reference Rungs 4 and 7. For each step in your job:
Is this step naturally idempotent (upsert, set to fixed value, delete by ID)?
If not, does it use an idempotency key and check before apply?
If it involves a multi step sequence, is there a checkpoint so a re run can resume rather than restart?

Write down the answer for each step. "Step 2 (update order status): upsert by order id, naturally idempotent." "Step 3 (call payment provider): POST /charges with Idempotency Key header set to charge: order id: attempt uuid from payload."

Step 4: Design the dedup store.

Specify three things:
Key derivation: How is the idempotency key derived? What inputs? Who generates it (producer at enqueue time)? Where is it carried (job payload)?
Store implementation: unique index on processed jobs table, Redis SETNX, or dedicated dedup table? Why?
Atomicity: How is the check and record made atomic? (Unique constraint, SETNX, or SELECT FOR UPDATE + INSERT in a transaction?)

Step 5: Decide late duplicate behavior.

What happens when a duplicate arrives after the retention window has expired? For each external side effect in the job, answer: "If this fires again after the dedup window, what happens?" If the answer is "bad thing," either extend the window or add a secondary idempotency check (a read from your own records before the external call).

Document the decided window length and the reasoning: max re delivery delay estimate, safety multiplier, storage cost.

Step 6: Mark every boundary crossing and whose mechanism covers it.

Draw a simple flow: Job becomes your worker becomes downstream effects. For each arrow that crosses a system boundary, name whose dedup mechanism covers it:
Job becomes your worker: your dedup store (Step 4).
Your worker becomes external payment API: provider's idempotency key (what header? what value?).
Your worker becomes outgoing event/message: downstream consumer's own dedup (note: you supply a stable event ID in the payload so they can deduplicate).
Your worker becomes another internal queue: that queue's consumer follows the same pattern.

Any boundary with no named mechanism is a gap. Either fill it or document the accepted risk.

Produce the Artifact.

The artifact for this lesson is an effectively once one pager. It fits on one page and is written for the engineer who needs to implement or review this job.

Fill every field for the specific job you are designing. Leave nothing blank. A blank field is an unexamined assumption.

Pitfalls.

Pitfall 1: Believing a broker's "exactly once" covers external side effects.

The tell: An engineer says "we turned on exactly once in Kafka, so we don't need to worry about duplicate charges." No review of idempotency keys in the payment API call. No dedup store.

Fix: Scope the broker's guarantee precisely. Ask: "What is the read process write loop that this exactly once claim covers?" If any side effect (database write, external API call, email send) leaves that loop, it is not covered. Build the standard at least once + idempotent processing + dedup pattern for every uncovered boundary.

Pitfall 2: An unbounded dedup store.

The tell: The dedup table has no expires at column and no scheduled cleanup. Six months after launch, the table has hundreds of millions of rows. Query performance has degraded. Storage costs have ballooned. The table was never included in capacity planning because "it's just a dedup log."

Fix: Size the retention window at design time. Add an expires at column populated at insert time. Schedule a periodic cleanup job (a simple DELETE WHERE expires at NOW run nightly, in small batches to avoid lock contention). Include the table in capacity planning.

Pitfall 3: A retention window shorter than the maximum re delivery delay.

The tell: The dedup window is set to 24 hours. The DLQ replay SLA is "we'll get to it within a week." A job processed last Wednesday is replayed on Monday. It's past the window. The charge fires again. The customer gets billed twice.

Fix: Size the window against the maximum realistic re delivery delay across all sources, including worst case manual replay scenarios. When in doubt, be generous with the window. Storage is cheap; duplicate charges are not.

Pitfall 4: Assuming downstream consumers inherit your dedup.

The tell: The design doc says "effectively once guaranteed" and lists the dedup store. The downstream consumer has no dedup store of its own and receives events from the at least once output of your worker. Nobody has noticed because duplicates are rare and the downstream writes happen to be upserts.

Fix: Explicitly document the at least once output boundary at every edge of your system. Include stable event IDs in all published payloads so downstream consumers can deduplicate on them. Never assume dedup propagates downstream automatically.

Pitfall 5: Not using an external provider's idempotency key header when offered.

The tell: The job calls POST /charges on the payment API without an idempotency key. The engineer checked the docs and saw that the endpoint "accepts" idempotency keys but figured it wasn't strictly necessary since the job is "usually fast." Then the network drops the response on a slow request. The worker retries. The charge fires twice.

Fix: When a provider offers an idempotency key mechanism, always use it for non idempotent operations. Treat it as mandatory, not optional. The idempotency key value should be derived from the job payload (so it is the same on every retry), not generated freshly per attempt.

Pitfall 6: Conflating exactly once delivery with effectively once effect in conversation.

The tell: In a design review, someone says "we need exactly once semantics." The team spends an hour debating whether Kafka or RabbitMQ "does exactly once." Nobody asks what effect must land once or how the processing will be made idempotent.

Fix: When you hear "exactly once," immediately translate it into the three ingredient question: "At least once from where? Idempotent how? Dedup covering which boundary?" Exactly once delivery is a transport property that is impossible to guarantee. Effectively once effect is an application design property that is achievable. Keeping the two distinct in conversation prevents both over engineering (building elaborate delivery guarantees that can't work) and under engineering (assuming the broker handles it all).

Terms Used.
Exactly once delivery, The (impossible over an unreliable network) guarantee that a message is delivered once and only once. Cannot be achieved over a lossy channel due to the Two Generals problem; any handshake protocol has a final message whose receipt cannot be confirmed.
Effectively once, Exactly once effect achieved by combining at least once delivery, idempotent processing, and deduplication, even though delivery itself may repeat. The achievable alternative to the impossible exactly once delivery guarantee.
Two Generals problem, The classic result showing reliable agreement (and thus exactly once delivery) is impossible over an unreliable channel. Two parties exchanging messages over a lossy network cannot simultaneously be certain the other has received the last message; any final message's receipt is unconfirmable.
Deduplication (dedup), Recognizing and dropping a repeated unit of work so its effect lands only once. The active filter that prevents duplicate external side effects even when the underlying delivery is at least once.
Dedup store, The storage (unique index, Redis SETNX, or a dedicated table) that records seen idempotency keys to detect duplicates. Must support atomic check and record to handle concurrent double runs.
Retention window, How long a dedup store remembers an idempotency key, traded between storage cost and the risk a late duplicate slips through after expiry. Sized against the maximum realistic re delivery delay across all sources.
Idempotency key (external/provider), A stable identifier passed to an external API (often as an or header) so the provider can detect duplicate requests and return the cached result without re executing the operation. Must be the same value on every retry of the same logical operation.
Read process write, The closed loop of consuming an input, performing computation, and producing an output, all within a single system. Broker level exactly once claims are scoped to this loop and do not extend to side effects that leave it.
System boundary, The edge between your system and another: an external API, a downstream queue, a different database, a messaging provider. Effectively once guarantees do not automatically cross system boundaries; each boundary must be explicitly covered by a named mechanism.
At least once, Delivery that never drops a job but may run it more than once; the default for almost every production queue. The foundation of the effectively once pattern: accept that re delivery happens, and handle it safely rather than trying to prevent it.

Going Deeper.

Read:
For the Two Generals problem, look for qualitative overviews in distributed systems literature. The original 1975 paper by Gray is short and worth reading; many blog posts summarize it accurately. Avoid sources that claim to "solve" it, look for sources that explain precisely what it proves impossible and what it leaves open.
FLP impossibility (Fischer, Lynch, Paterson) is the harder formal result covering consensus in asynchronous systems; you do not need the proof, but understanding the conclusion, that no deterministic consensus protocol can tolerate even one crash in a fully asynchronous network, gives useful intuition for why "exactly once" is a red flag.
For provider level idempotency keys, read the actual documentation for the external APIs your system uses. Payment processors, messaging APIs, and webhook delivery services vary considerably in their idempotency support, key scope, and expiry behavior. This is not a place to generalize from training data.

Practice:
Take one job in your current system that has an external side effect (email, charge, webhook). Walk through the six step workflow above. Write the effectively once one pager for it. How long is your current dedup window? Do you have one? What is your max realistic re delivery delay? Are you passing provider idempotency keys?
Model a re delivery distribution from your queue metrics. What is the 99th percentile re delivery delay in your system? What is the 99.9th? Size a window from the actual numbers rather than a guess. Verify the storage implications.
Deliberately expire a dedup key for a test job and trigger a re delivery after expiry. What happens? Does your idempotent processing catch it? Do external side effects fire again? Make the late duplicate path visible in your test suite, not just in production incidents.

Bridge to Rung 10:

Rung 9 has given you the boundary precise model for effectively once semantics. You know the three ingredients. You know the two failures (unbounded store, window shorter than max delay). You know where your guarantee stops at every boundary crossing.

Rung 10 asks you to compose every mechanism covered in this guide, substrate selection, retry budgets with backoff and jitter, idempotency keys, DLQ with bounded retries and monitored replay, cron hygiene with expiring locks and missed tick policy, transactional outbox, effectively once dedup, observability signals, and backpressure, into a single defensible pipeline design and argue for it under adversarial review.

The question at Rung 10 is not "do you understand each piece?" You demonstrated that by reaching Rung 9. The question is: given a real system with real constraints, throughput, latency SLOs, budget, team size, external dependencies, how do you choose which mechanisms to use, how do you compose them without gaps or contradictions, how do you explain the tradeoffs you accepted, and how do you know when the design is finished? That is the master level synthesis.


Part 14. Defending The Whole Pipeline.

Rung 10, Designing and Defending the Whole Pipeline.
The capstone: Every mechanism you learned across nine rungs only earns its keep when it fits into a coherent system whose failure modes are all accounted for and whose gaps are consciously accepted.

Tier: Master Lesson handle: An end to end design dossier for one non trivial pipeline: substrate choice + justification, per job retry/idempotency/DLQ specs, scheduling design, outbox for emit steps, dedup/effectively once design, an observability section (signals + SLO + alerts), a failure mode becomes mechanism table, and a written defense of accepted residual risks with revisit triggers.

Intuition.

Picture a conductor standing in front of a full orchestra. The conductor has not invented any of the instruments. Every section, strings, brass, percussion, woodwinds, was built by craftspeople long before this performance. The conductor's job is not to play a new instrument. It is to make every section enter at the right moment, at the right volume, without one section drowning another, and to have a clear, rehearsed answer for what happens if the first violin drops her bow mid movement.

That is exactly what a senior engineer does when designing a background job pipeline from scratch. You are not inventing queues, or retry logic, or idempotency keys, or the dead letter queue. Every one of those instruments was covered in rungs one through nine. What you are doing now is conducting. You are making the substrate choice that matches the durability the team can operate. You are specifying retry budgets that exhaust at a rate the DLQ can absorb without burying the on call. You are writing idempotency guarantees that hold up when two workers race on the same job. You are defining an SLO so that "eventually" is not a euphemism for "we will never be held accountable for this."

And critically: you are pointing, section by section, to who covers each moment. When the database crashes mid job, who handles it? (Rung 3 and 5: re delivery plus backoff.) When a job's payload references a deleted record, who handles it? (Rung 6: fail fast into DLQ.) When the email send step succeeds but the database commit fails, who handles it? (Rung 7: transactional outbox.) When the scheduler fires twice in the same window after a DST transition, who handles it? (Rung 8: window idempotency.) When a message arrives fifteen minutes late with the same idempotency key? (Rung 9: dedup retention window.)

A conductor who can answer every one of those questions at the whiteboard, in plain English, without bluffing, has mastered this subject. A conductor who also knows which risks they chose not to defend, and can say out loud what the trigger is to revisit that choice, is ready to staff an incident, run a design review, or write the architecture decision record.

That is this rung. Let's build the whole thing.

What's actually happening.

Substrate on the merits.

The first decision in any pipeline design is choosing what the queue is actually built on. This is not a preference question. It is a question about the guarantees your system needs and the operational surface the team can carry.

Redis backed queues (the pattern used by libraries like BullMQ or Sidekiq) give you fast enqueue and dequeue, low latency, and a simple mental model. The durability tradeoff is real: Redis persistence is append only file or snapshot based, and a hard crash between a write and the next fsync can lose recent jobs unless you run Redis with synchronous persistence or replication. Redis backed queues are a strong choice when throughput is high, jobs are short lived, and the application can tolerate very rare job loss in exchange for low latency processing. They are a poor choice when jobs represent financial transactions, regulatory events, or any outcome that must be reconcilable to a database audit trail.

Database backed queues (a jobs or queue table in your relational database, polled by workers) give you something different: transactional membership. Because the job row lives in the same database as your application state, you can enqueue a job inside the same transaction that commits the state change triggering it. That is the natural home for the transactional outbox pattern from rung 7. The tradeoffs are real in the other direction: polling intervals introduce latency, and at high throughput a jobs table becomes a hot spot that can degrade the rest of your database. Database backed queues are a strong choice when job volume is modest, transactional consistency with application state matters, and the team already operates the database well. They are a poor choice when you need to process tens of thousands of jobs per second, or when polling latency is unacceptable.

Managed brokers (hosted services that provide queue or pub/sub semantics) let you offload the operational burden of running a durable queue substrate. The tradeoffs shift: you gain durability and availability guarantees backed by a provider's SLA, but you take on network latency to an external service, cost at scale, and a dependency on the provider's API and outage profile. They are a strong choice when the team lacks the experience or bandwidth to operate Redis or a job database at the required reliability, or when the system is already deeply integrated with a cloud ecosystem. They are a poor choice when strict latency requirements, data residency rules, or cost at very high volume make the provider model untenable.

Log based queues (systems built on an append only, ordered, replayable log) change the fundamental consumer model: jobs are not deleted on ack, they are read by consumers that track their own position. This enables replay and fan out that delete on ack queues cannot offer. The tradeoff is higher operational complexity, a different mental model for workers, and the need to manage consumer group offsets, compaction, and retention. Log based systems are a strong choice when multiple consumers need independent views of the same event stream, when replay is a first class operational need, or when audit trails are mandatory. They are a poor choice when the team is not familiar with offset management, or when the job model is simply "do this once and forget it."

The rule of thumb: pick the substrate that matches the durability your jobs actually require, the throughput they actually generate, and the operational skills the team actually has, in that order. A team that reaches for a log based system because it sounds impressive, but has no one who can explain compaction policy during an incident, has made a substrate choice that will hurt them at 2am.

Observability: the backlog you cannot see.

A queue with no instrumentation is a black box. Jobs pile up. Workers fall behind. The backlog grows. The user visible symptom, emails not arriving, reports not generating, notifications not firing, appears hours after the root cause. By the time the on call notices, the queue is tens of thousands of jobs deep and the DLQ is full.

The signals that prevent this are not complex, but they must be treated as first class infrastructure metrics, not afterthoughts.

Queue depth is the count of pending jobs waiting to be processed. A queue depth that is stable or declining is healthy. A queue depth that grows monotonically means workers are not keeping up, which could mean the job volume increased, the jobs became slower, a dependency is responding slowly, or workers crashed and are not restarting. Queue depth alone does not tell you which, but it tells you something is wrong before the users do.

Oldest job age is the timestamp of the oldest job currently sitting unprocessed, expressed as a duration from now. This is often more actionable than depth. A queue could have ten thousand jobs but be processing them at a rate that will drain in thirty seconds. Or it could have one hundred jobs but the oldest has been sitting for forty minutes because a worker deadlocked on it. Oldest job age surfaces that second scenario when depth does not.

Processing latency is the distribution of time from enqueue to completion for successfully processed jobs. Tracking the median and tail latencies (p95, p99) tells you whether the happy path is getting slower, a signal that often precedes worker exhaustion or substrate pressure.

Retry rate is the fraction of job executions that are retries rather than first attempts. A healthy system has a low, stable retry rate. A rising retry rate is an early warning that a dependency is struggling, that a code change introduced a new failure mode, or that a class of new jobs is hitting a permanent error that should be fail fast but is being retried uselessly.

DLQ growth is the rate at which jobs arrive in the dead letter queue. A DLQ that grows slowly is normal, some fraction of jobs will always be poison pills. A DLQ growing rapidly means either a widespread transient failure is exhausting retry budgets too aggressively, or a code deploy introduced a bug that breaks a whole class of jobs. Either way, it is a high priority signal.

None of these signals is useful if it sits in a dashboard that nobody looks at. Each one should have a corresponding alert with a defined threshold and a clear owner.

SLOs for "eventually".

One of the most common failures of background job systems is that "eventually" is never defined. The job will be processed eventually. The email will be sent eventually. The report will be generated eventually. Without a stated bound, there is no contract, no alert threshold, and no way to know when "eventually" has become "never."

An SLO for eventually processed work is a stated bound: "ninety nine percent of jobs will be processed within five minutes of enqueue under normal operating conditions." That sentence has three load bearing parts. The percentile (99%) acknowledges that outliers happen but sets a standard for the bulk. The time bound (five minutes) creates a concrete threshold to alert on. The operating condition qualifier ("normal") allows you to describe what happens under degraded conditions without claiming a guarantee you cannot keep.

Setting this SLO requires thinking through the business context of the job. A job that sends a password reset email has a different SLO than a job that generates a monthly analytics report. The password reset job should probably be measured in seconds; users click "forgot password" and expect an email in under a minute. The analytics report might reasonably take thirty minutes. If you treat them with the same SLO, one is overspecified and the other is dangerously underspecified.

The SLO is enforced by alerting on oldest job age. If your SLO says ninety nine percent of jobs complete within five minutes, you alert when the oldest job age crosses four minutes, giving the on call a minute to react before the SLO breach lands. The alert should fire in a way that gets looked at during business hours without waking someone up at 3am unless the breach is severe; tiered alerting (warning at four minutes, page at ten minutes) is common.

Backpressure.

A background job system that can accept unbounded work but has finite processing capacity will eventually exhaust some resource. The job queue grows. Workers consume memory holding in progress job state. A downstream dependency receives more requests per second than it can handle and starts returning errors, which causes retries, which adds more load, which makes the errors worse, a positive feedback loop that ends in a melted dependency or out of memory workers.

Backpressure is the set of controls that prevent unbounded growth. The most direct control is a concurrency limit: a hard ceiling on how many jobs execute simultaneously across all workers. If a slow downstream starts taking ten seconds per job instead of one second, a concurrency limit of twenty means you are making two jobs' worth of progress per second instead of twenty. Without a concurrency limit, workers spin up threads or coroutines without bound, each blocking on the slow downstream, each consuming memory, until the process crashes.

A second control is a bounded queue: capping the number of enqueued jobs the system will hold. When the queue is full, the producer must either wait, drop, or route to an overflow store. Bounded queues force backpressure upstream to the point of production, which is often the right behavior, better to slow down acceptance than to accept work the system cannot process in a reasonable time.

A third control is per job type concurrency limits, which let you isolate a slow job class so it cannot starve faster ones. If a class of jobs hits a rate limited external API and must process slowly, capping that class at five concurrent runs means the other forty five concurrency slots remain available for work that can proceed normally.

Backpressure design requires accepting that the answer to "what happens when we receive more work than we can process" is not "process it all quickly enough." The answer is "degrade gracefully in a way that is visible, controllable, and recoverable."

The failure mode catalogue mapped to mechanisms.

A system is only as defensible as its explicit answers to the question: what happens when X goes wrong? The failure mode table is the concrete record of that conversation. Each row names a failure mode, the mechanism that contains it, and the observable signal that tells you the mechanism fired.

The full catalogue of failure modes this system must address, drawn from rungs one through nine:

Crash before ack. A worker accepts a job and crashes before acknowledging completion. Mechanism: re delivery via visibility timeout expiry. The queue re delivers the job to another worker after the timeout elapses. Observable: retry rate rises; job completion latency rises for affected jobs.

Duplicate delivery. The queue delivers the same job twice, either from a crash before ack or from a visibility timeout that expired while the first worker was still running slowly. Mechanism: idempotency key checked on each run; second run detects prior completion and returns a no op. Observable: idempotency hits logged; effect not applied twice.

Transient failure. The job's work fails due to a temporary condition, a downstream timeout, a 503, a transient database deadlock. Mechanism: exponential backoff with jitter up to the retry budget. The job is retried with increasing delay; jitter prevents thundering herd. Observable: retry rate rises temporarily; recovers when downstream recovers.

Permanent failure. The job fails due to a condition retrying cannot fix, a missing record, a validation error, a 400 from a downstream API, a code bug. Mechanism: fail fast (often by inspecting the error type) and route to DLQ rather than consuming the retry budget on attempts that cannot succeed. Observable: DLQ growth; alert fires.

Poison pill. A job never succeeds regardless of retries, bad payload, deleted record, code bug, permanently broken downstream. Mechanism: bounded retry count (from retry budget) exhausts, job lands in DLQ, monitor alerts, on call triages and either fixes and replays or drops. Observable: DLQ growth; DLQ age grows if not triaged.

Multi step partial completion. A job completes steps one and two, then crashes. On re delivery, it re runs from the beginning. Mechanism: re entrant job design with checkpoints; completed steps are either naturally idempotent or guarded by the same idempotency key pattern. Observable: checkpoint state recorded in durable store; no double effect on re run.

Dual write inconsistency. A job writes to the database and then tries to call an external API or publish an event. A crash between the two leaves them inconsistent, the database shows the change, the downstream never heard about it (or vice versa). Mechanism: transactional outbox, the intent to call the downstream is written to an outbox table in the same database transaction as the state change; a separate relay publishes it at least once. Observable: outbox relay lag; relay error rate.

Scheduled job overlap. A cron job is scheduled every five minutes but each run takes six minutes. Two runs execute simultaneously, processing the same data twice. Mechanism: expiring distributed lock acquired at job start; the second invocation fails to acquire the lock and exits cleanly. Observable: lock acquisition failures counted; lock holder identity logged.

Missed tick. The scheduler was down for a period and the job did not fire. Mechanism: explicit policy, skip (for jobs whose window has passed and running late would be wrong), run once (for jobs where catching up once is correct), or backfill (for jobs where every missed interval must be processed). Observable: scheduler uptime; gap between expected and actual fire times.

Late duplicate from dedup window expiry. A job was processed, its idempotency key was recorded, the key expired from the dedup store, and the same job arrives again (from a very late re delivery or a producer that retried after a long delay). Mechanism: the dedup retention window is sized to be larger than the expected worst case re delivery delay; late duplicates within the window are caught; very late duplicates outside the window are accepted as a residual risk, flagged in the residual risk section. Observable: dedup hit rate; occasional unexpected re processing if key is not found.

Unbounded backlog from traffic spike or slow downstream. Job volume spikes or a slow downstream reduces throughput, causing the queue to grow without bound and eventually exhaust memory or operator patience. Mechanism: concurrency limit prevents unbounded resource consumption; bounded queue prevents unbounded acceptance; oldest job age alert fires so the on call can scale workers or shed load. Observable: queue depth; oldest job age; concurrency saturation metric.

This table is not written to impress. It is written to answer the question "did you think about that?" for every failure mode a skeptical reviewer can raise. It is the engineering record of the conversation that happened before the system went to production.

Senior judgment: naming what you chose not to defend.

Every system has residual risks, gaps between the failure modes the mechanisms cover and the theoretical completeness a perfectionist would demand. A senior engineer does not pretend these gaps do not exist. They name them, explain why they are acceptable given the current constraints, and state the trigger that would cause them to be revisited.

Common residual risks and their justifications:

The dedup retention window is finite. Jobs arriving after the window expires will be re processed. This is acceptable when the job is already naturally idempotent, or when the probability of a re delivery arriving after the window is very low given the substrate's delivery behavior. The trigger to revisit: if operational data shows a material fraction of jobs arriving outside the window, or if the job's effect becomes one where double processing is unacceptable.

The Redis backed queue loses jobs on a crash with certain persistence settings. This is acceptable when the job represents work that can be re triggered (for example, by a user action or a downstream event that will be re processed), or when the rate of such crashes is extremely low and the cost of the work lost is lower than the cost of stronger durability. The trigger to revisit: if crash with data loss events occur frequently enough to cause user visible impact, or if the jobs' business value crosses a threshold where loss is unacceptable.

The distributed lock for scheduled jobs does not prevent all races on a heavily clock drifted cluster. This is acceptable when the jobs are window idempotent and a double fire produces the same outcome as a single fire. The trigger to revisit: if the job's effect is not idempotent on the window, or if clock drift on the cluster becomes severe.

Writing down these residual risks is not weakness. It is the evidence that the design was completed by someone who understood its limits, not by someone who stopped thinking when the happy path was covered.

The workflow (copy this).

Follow these six steps in order. Do not skip ahead to observability before the failure mode table, and do not finalize the failure mode table before the per job specs are written. Each step depends on what came before.

Step 1, Choose substrate and justify.

State which substrate you are using: Redis backed queue, database backed queue, managed broker, or log based. Write one paragraph justifying the choice in terms of the three axes: durability requirements of the jobs, throughput the system will generate, and operational capabilities of the team. Name the tradeoff you are explicitly accepting. If the choice is Redis backed, state the persistence settings and acknowledge what loss scenarios are possible. If the choice is database backed, state the polling interval and acknowledge the latency floor. Write this down before writing any other section.

Step 2, Write per job specs.

For each distinct job type in the pipeline, write a short specification block covering:
Job name and description of what it does
Payload shape (what identifiers it carries)
Idempotency key construction (how it is built, where it is recorded)
Retry policy: max attempts, backoff strategy (exponential with jitter), timeout per attempt
Failure classification: which errors are transient (retry), which are permanent (fail fast to DLQ)
DLQ routing: does this job land in a shared DLQ or a job type specific DLQ
Re entrant design note: if the job has multiple steps, which steps are checkpointed and how

Step 3, Add scheduling, outbox, and dedup as needed.

For any scheduled jobs: state the schedule, the overlap prevention mechanism (expiring distributed lock or equivalent), the missed tick policy, and the window idempotency key.

For any jobs that emit downstream events or call external APIs: state whether the dual write problem applies and, if so, how the transactional outbox handles it. Name the relay, its polling interval, and its at least once delivery guarantee.

For any jobs where late re delivery or producer side retries could cause duplicates that the idempotency key alone does not catch: state the dedup store, the retention window, and the reasoning behind the window size.

Step 4, Define observability signals, SLO, and alerts.

For each job type (or the pipeline as a whole, if it is small), define:
Queue depth signal: where it is measured, what tool surfaces it
Oldest job age signal: same
Retry rate signal: per job type, so a single broken job class stands out
DLQ growth signal: rate of arrival and current depth
Processing latency percentiles: p50, p95, p99

Then write the SLO: "X% of jobs of type Y will complete within Z minutes of enqueue under normal operating conditions." State the alert thresholds that enforce it (warning at 80% of the SLO window, page at 100%).

State the backpressure configuration: concurrency limit, whether the queue is bounded, per job type isolation if applicable.

Step 5, Build the failure mode to mechanism table.

Create a table with columns: Failure Mode Mechanism Observable Signal. Fill in one row per failure mode from the catalogue above, adapted to your specific pipeline. Add any pipeline specific failure modes the catalogue does not cover. Remove rows for mechanisms you are not using (for example, if your substrate does not use a distributed lock, remove the overlap row), but flag the removal in the residual risk section.

Step 6, Write the residual risk defense with triggers.

List every gap between the failure mode table and theoretical completeness. For each gap:
Name the residual risk plainly
State why it is acceptable given current constraints (cost, probability, business value)
State the specific trigger that would cause you to revisit and close the gap

This section should take real work to write. If it takes two minutes, you skipped something.

Produce the artifact.

The design dossier follows this template. Fill in each section for the pipeline you are designing.

Pitfalls.

Pitfall 1: Choosing substrate by familiarity, not guarantees.
The tell: the justification section reads "we use Redis everywhere" or "we already have Postgres" with no mention of durability requirements or throughput estimates.
Fix: Make the justification answer three questions explicitly, what durability does this job require, what throughput will it generate, and what can this team operate reliably? If the familiar choice does not satisfy the first two, name that tension and decide consciously rather than by default.

Pitfall 2: No observability, the backlog you cannot see.
The tell: the design has a queue, retry logic, and a DLQ, but no defined metrics, no dashboards, and no alerts. The team finds out the pipeline is broken when users complain.
Fix: Treat queue depth, oldest job age, retry rate, and DLQ growth as first class signals from day one. Define alert thresholds before the pipeline goes to production, not after the first incident.

Pitfall 3: No SLO for "eventually."
The tell: the design says jobs are processed "eventually" or "in the background" with no stated time bound. Nobody can answer the question "how late is too late?"
Fix: Write a concrete SLO for each job type that matters to the user. Even a generous SLO ("99% complete within thirty minutes") is better than none, because it creates an alert threshold and a shared understanding of what failure looks like.

Pitfall 4: No backpressure, spike causes OOM or melted downstream.
The tell: the design has unlimited concurrency, an unbounded queue, and no mention of what happens when job volume triples or when a downstream starts taking ten times as long.
Fix: Define a concurrency limit before launch. Define a bounded queue (or an explicit "unbounded by design, because." justification). Add a saturation alert. The question "what happens when we get three times normal volume?" should have a concrete answer in the design, not a shrug.

Pitfall 5: Mechanisms that fight each other.
The tell: the design has aggressive retries (retry every second, up to fifty times), a small retry budget (five attempts), and no DLQ, so permanent failures exhaust the budget in five seconds and vanish silently. Or: the design has window idempotency on a scheduled job but no distributed lock, so a double fire for the same window processes twice and the idempotency key is recorded only at the end (after the work is done), so a concurrent run does not see it in time.
Fix: Walk the failure mode table mechanism by mechanism and ask: does anything I've specified undermine what another mechanism depends on? Retries and DLQs must be paired. Idempotency keys must be recorded atomically, not after the work. Locks must expire. These mechanisms compose; verify that each one's assumptions are satisfied by the others.

Pitfall 6: Pretending zero residual risk, or defending everything instead of consciously accepting some.
The tell: the residual risk section is either empty ("we handle all failure modes") or exhaustive and performative, a long list of theoretical risks, each marked "mitigated," with no honest acknowledgment that mitigations have limits.
Fix: Write one to three real residual risks, things that could actually happen and that your current design does not fully prevent. For each one, explain why it is acceptable now and what specific, observable condition would cause you to close the gap. This is the section that distinguishes a design that was actually finished from one that was stamped approved.

Terms used.
Substrate, the underlying technology backing the queue (Redis, a database table, a managed broker, or a log), chosen on durability, ordering, throughput, and ops complexity merits rather than familiarity alone.
Redis backed queue, a queue substrate using Redis for fast, simple at least once delivery with modest durability; the persistence model (AOF sync settings, replication) determines what loss scenarios are possible.
Database backed queue, a queue substrate using a jobs table in the relational database; provides transactional membership with application state (enabling the outbox) at the cost of polling latency and potential hot spot pressure at high volume.
Managed broker, a hosted queue or pub/sub service; offloads operational burden in exchange for cost, network latency, and provider dependency.
Log based queue, a queue substrate built on an append only, ordered, replayable log; consumers track their own position rather than deleting jobs on ack; enables replay and fan out at the cost of higher operational complexity.
Observability, the property of a system that makes its internal state legible from its external outputs; in a queue pipeline this means queue depth, oldest job age, retry rate, DLQ growth, and processing latency are all measured, surfaced, and alertable.
Queue depth, the count of pending jobs waiting to be processed; a primary signal for backlog and worker health.
Oldest job age, how long the longest waiting job has sat unprocessed; a leading indicator of backlog trouble that depth alone may not surface.
SLO (service level objective) for "eventually", a stated bound on how long a job may sit before it counts as a problem, backed by an alert; turns "eventually" from a vague promise into an enforceable contract.
Backpressure, bounding concurrency and queue size so a traffic spike or slow downstream degrades gracefully instead of growing memory without limit or melting a dependency.
Concurrency limit, a cap on how many jobs (or how many of one type) run at once; the primary control for preventing unbounded resource consumption under load.
Failure mode table, a design artifact listing each known failure mode, the mechanism that contains it, and the observable signal that confirms the mechanism fired; the record that the design was completed, not just the happy path.
Residual risk, a gap between the failure modes the mechanisms cover and theoretical completeness; every system has some; the engineering discipline is naming them, justifying why they are acceptable, and stating the trigger to revisit.

Going deeper.

Read: Study the literature on queue observability dashboards, how to structure cardinality (per queue vs per job type breakdowns) and which percentiles matter most for oldest job alerting. The practice of expressing SLOs in error budget terms (borrowed from site reliability engineering) applies cleanly here: the SLO budget is the fraction of job minutes that may exceed the latency bound before an alert fires.

Read: Backpressure patterns from distributed systems, the distinction between load shedding (accepting work and dropping it) and demand control (slowing the producer) and flow control (signaling back pressure upstream) maps directly onto the choices a queue designer makes about bounded queues and producer behavior under saturation.

Practice: Present your failure mode table to a peer who has not seen the design, ask them to try to break it, to name a scenario where two mechanisms conflict, or where a mechanism fails silently, or where a signal does not fire when it should. The exercise of defending each row out loud, in real time, without being able to edit the table mid conversation, is the closest engineering practice comes to a proof.

Practice: Deliberately design a pipeline with a mistake, for example, aggressive retries with no DLQ, or a scheduled job with no lock and a non idempotent effect, run it against a test harness that simulates crashes and duplicate deliveries, and observe exactly how the corruption propagates. Seeing a mechanism fail concretely is more durable than reading about it abstractly.

Bridge, this is the capstone. Rung 10 is the synthesis of rungs one through nine. If you reached this lesson and found any mechanism in the failure mode table you could not explain from first principles, why re delivery happens, how the idempotency key prevents double effect, what the outbox solves that a simple database write then publish does not, why exactly once delivery is impossible, go back to the rung that covers that mechanism and work through it before presenting a design for production. The failure mode table is only as strong as the engineer's understanding of what each row actually does.


Part 15. Debug.

Background Jobs & Idempotency: Debugging at Staff Level.
How to debug work you can't watch happen, where the failure lands minutes after the trigger left, "crashed" and "finished but lost the ack" look identical, and the worst bug is the one the dashboard calls success.

Debugging synchronous code is a conversation: you poke, it answers. Debugging background jobs is archaeology. By the time the symptom surfaces, a double charge, a stuck order, a backlog, the job that caused it ran on some other process, possibly hours ago, and the request context that would explain why is long gone. The whole domain is defined by one uncomfortable fact from L03: queues deliver at least once, so duplicate and delayed execution is normal, not exceptional. That reframes debugging. You're rarely asking "why did this fail", the failure was expected and the machinery was supposed to absorb it. You're asking "which absorbing mechanism didn't, and where did the effect escape it." This playbook is how a staff engineer runs that investigation without thrashing.

How this layer fails.

The failure modes here are specific to asynchrony, and naming them precisely is most of the battle:
Duplicate effects. The signature failure. A job ran more than once (crash before ack, timeout requeue while still running, deploy interrupting in flight work, a producer that retried its enqueue) and the work wasn't idempotent, so the card was charged twice, the counter over counted, two emails went out. The retry was supposed to be free; it wasn't, because L04's guard was missing, misplaced, or racing.
The silent backlog. Nothing errors. Work simply arrives faster than it leaves, a slowed downstream, too few workers, a concurrency cap, and the oldest job ages past the point where "eventually" became "too late." Invisible until measured, because a growing queue throws no exception.
The poison pill. One job that can never succeed (malformed payload, a record deleted out from under it, a code bug on one input) retries forever burning workers, or in an ordered queue sits at the head and blocks everything behind it, head of line blocking, so one bad message starves a stream of good ones (L06).
Partial failure corruption. A multi step job dies between steps and a blind re run restarts from the top, repeating the steps that already succeeded (L07). The classic: charge, mark paid, receipt, decrement inventory, crash after charge, re run charges again.
The dual write split. A DB commit and a separate publish/external call aren't atomic; a crash between them leaves the order paid but the "send receipt" event never emitted, or the reverse. Two systems that should agree, permanently disagreeing.
Schedule failures. A cron that didn't fire (silent, no error), two ticks that overlapped because a run outlasted its interval, or a run skipped/doubled by clock drift or a DST transition (L08).
Retry storm amplification. A transient downstream blip triggers every failed job to retry at once, a thundering herd with no jitter, re flattening the dependency the instant it recovers, turning a five second blip into a twenty minute outage.
The late duplicate. A job stuck for hours finally re delivers after its dedup key expired, and slips through as a fresh run (L09). The quietest corruption in the domain: the guard existed and still let it through.
The stale payload bug. The job carried a loaded object instead of an id, and by the time the worker ran, reality had moved on (L02), the worker acts on a snapshot that's no longer true.

The triage sequence, the first fifteen minutes.

Order matters because the cheapest, most decisive question comes first, and because acting before you've classified the failure is how you turn one incident into two.
Flow or correctness? Read the queue metrics first. Oldest job age and arrival vs completion rate answer this in one glance. If age is climbing and completions have fallen behind arrivals, this is a flow problem (backlog, stalled workers, slow downstream) and you're on the capacity track. If the metrics look healthy but someone's data is wrong, it's a correctness problem (duplicate or escaped effect) and metrics are now a distraction. This fork determines every subsequent step, so you make it first and you make it on data, not intuition.
On the flow track: are jobs failing, or just slow? Check the DLQ growth and the error rate. A rising DLQ means jobs are actively dying, go read the errors. A flat DLQ with a growing backlog means jobs aren't failing, they're queuing faster than workers clear them, a capacity or downstream latency problem, not a bug. These need opposite responses, so you separate them before touching anything.
On the correctness track: one effect or many? Go to the dedup store and keyed logs. Query the idempotency key for the affected unit of work. One key present but two real effects means the effect escaped the guarded path (a code path that acts without recording the key). Two keys, or a key that expired, means the dedup design failed (wrong key derivation, too short retention). This distinction points at completely different fixes.
Read the actual error, grouped, not individually. Whether from the DLQ or the logs, group failures by their last error and by job type before reading any single one. The histogram classifies the incident instantly: same error across many payloads is a downstream outage; same payload many times is a poison pill; scattered distinct errors is a bad producer. You've now named the failure class before spending a minute on any individual job.
Only now, read one representative job end to end. With the class known, pull the full keyed log for one job, across all its attempts, and reconstruct what each attempt did and which guards it hit or skipped. This is where the root cause actually lives, but you arrive here having already ruled out three quarters of the search space, so the read is fast and targeted.

The discipline is that steps 1 4 are classification, and only step 5 is diagnosis. Engineers who invert this, diving into one job's logs immediately, waste the first fifteen minutes reading a job that turns out to be a symptom of a downstream outage they'd have seen in the metrics in ten seconds.

Localizing the fault, cutting the search space.

The producer and worker are different processes (L02), which gives you natural seams to bisect along:
Bisect the enqueue boundary. The first cut: did the job get enqueued correctly, or did it execute wrong? Check whether the payload on the queue is well formed and carries an id rather than a stale object. A malformed or stale payload localizes the bug to the producer and you never need to read worker code. A clean payload that produced a wrong result localizes it to the worker. This one cut halves the codebase you're searching.
Bisect the pipeline stages. For a multi step job, the keyed logs tell you the last step that logged success. The fault is between that step and the next expected one. If the job is properly checkpointed you can see exactly where the re entrancy broke; if it's not, the absence of checkpoints is the finding, you can't bisect a job that doesn't record its progress, which is itself the bug to fix.
Bisect by time against a deploy. Duplicate effect incidents cluster around deploys, because a redeploy interrupts in flight work and triggers re delivery. Overlay the incident's timestamps on your deploy timeline. A tight correlation says "in flight jobs got interrupted and re ran", you're looking for missing idempotency on whatever was running during the restart, not a logic bug that exists at all times.
Bisect flow with a targeted pause. When you suspect a specific queue or downstream is the bottleneck, pause that queue and watch whether the rest of the system recovers. If it does, you've isolated the culprit to that stream without guessing. If it doesn't, the bottleneck is shared (workers, database, a common downstream) and you've eliminated the per queue hypotheses.
Bisect single vs. concurrent. If a bug only appears under load, the fault is almost certainly a race, not logic, a dedup check that reads then writes instead of inserting under a uniqueness constraint. Reproduce with two workers on the same job before you suspect the logic; concurrency is the axis to cut along.

The hard bugs.

The concurrent double run (the race). Two workers claim variants of the same unit of work and both check "is this key done?, no" before either writes, so both do the work (L04). It's a heisenbug: it vanishes under a debugger, single stepping, or low load, because it needs two workers interleaving in a narrow window. A staff engineer stops trying to catch it live and instead reads the guard for the pattern: if the dedup is a read then write rather than an atomic insert under a unique constraint (or a lock), the race is proven by inspection, no reproduction needed. You corner it in the code, not in the act. The fix is to make one writer win structurally (unique index, the loser detects the collision), and then you verify under deliberate two worker load.

The late duplicate past the retention window. A job wedges for hours, its dedup key expires on schedule, then it finally re delivers and runs clean as a "new" job, double applying an effect (L09). This is a nightmare because every mechanism worked as designed, the guard was there, it just forgot in time. It's also rare and non reproducible on demand. You corner it by reasoning about windows, not by catching it: compare the dedup retention against the maximum realistic re delivery delay (worst timeout no max attempts, plus any manual replay lag). If retention is shorter, the bug is latent and you've found it by arithmetic. The tell in production is a duplicate whose two effects are separated by more than the retention window, a gap no live fire race could produce.

The prod only poison pill. A job fails on exactly one real payload that never appears in test data, a specific record deleted mid flight, a unicode edge case, a null a fixture never has (L06). It's prod only by nature: the trigger is real world data you can't synthesize. You corner it by capturing the payload from the DLQ, the dead job carries its original payload precisely so you can replay it into a local worker and reproduce deterministically. The DLQ turns an un reproducible prod bug into a fixture. Without a DLQ that preserves the payload, this bug is nearly uncatchable; with one, it's a two minute local repro.

The dual write inconsistency. DB says paid, downstream never got the event (or vice versa), and there's no error anywhere because each half "succeeded" (L07). The nightmare is that it's invisible until someone notices two systems disagree, often long after. You corner it by looking for the structural pattern, a DB commit followed by a separate publish/external call with no shared transaction, rather than hunting instances, because instances are rare and silent. A reconciliation query (rows in state X that lack the corresponding event) surfaces the existing damage; the transactional outbox is the fix that makes new occurrences impossible.

The clock/DST scheduling ghost. A nightly job runs zero times or twice on one specific night a year because a DST transition skipped or repeated the 02:00 hour, or machine clock drift moved "every 24 hours" off "at 02:00 local" (L08). It's a nightmare because it's un reproducible except at a calendar boundary and produces no error, just a missing or doubled run buried in normal looking data. You corner it by making the job window idempotent (keyed to the date it's for, so a double fire is a harmless no op and a missed fire is detectable as a gap), and by reading the schedule's timezone semantics directly rather than trying to reproduce the transition.

False trails.

Symptoms here reliably point people at the wrong cause. Know the traps:
"The dashboard is green, so the pipeline is fine." Flow metrics measure movement, never correctness. A queue draining beautifully can be running every job twice and corrupting data on each pass. Green depth is not evidence of a healthy system when the complaint is about wrong data, it's the tool lying to you.
"Queue depth is high, we're broken." High depth that's draining is fine; the signal is oldest job age and whether completions are keeping pace with arrivals. Chasing depth alone sends you scaling workers when there was never a problem, or ignoring a stalled queue whose depth happens to look modest.
"The DLQ is empty, so nothing's failing." The DLQ only holds jobs that failed loudly enough to give up. The worst bugs, duplicate effects, dual write splits, late duplicates, all report success and never touch the DLQ. An empty DLQ is silence about the dangerous class, not proof of health.
"It only breaks under load, so it's a capacity problem." Load only failures are usually races, not capacity. More workers makes a read then write dedup race worse, not better. The load is exposing a concurrency bug; scaling up amplifies it.
"The job logic is wrong." When the payload was a stale loaded object instead of an id, the logic is correct and the input was a lie, the worker faithfully processed a snapshot that reality had moved past. You'll stare at correct logic for an hour if you don't check the payload first.
"The downstream is flaky." A downstream that collapses right after recovering isn't necessarily flaky, your own retry storm with no jitter is re flattening it the moment it stands up. The dependency looks unreliable; the amplifier is you.

When to stop debugging.

The senior judgment in this domain is knowing that root cause is a luxury and stability is the obligation. You stop root causing and stabilize when the failure is actively spreading, when each minute of investigation costs more than the mitigation, or when the safe mitigation is obvious even though the cause isn't yet.

Concretely: if a poison pill or retry storm is actively burning, hammering a downstream, growing a backlog, corrupting data on each pass, you pause the queue first and diagnose after. Pausing preserves the work in place, stops the bleeding, and buys unlimited investigation time at the cost of some added latency, which is almost always the right trade. If a bad deploy is generating duplicate effects, you roll back first; the deploy is the amplifier and stopping it stops new damage even before you understand the exact mechanism. If a downstream is failing, you pause the dependent queue rather than let jobs burn their budgets into the DLQ, so recovery is a resume rather than a mass replay.

The staff move is to preserve evidence while you stabilize, because mitigation often destroys the crime scene. Before you drain a queue, snapshot the poison payloads, copy them out of the DLQ, or export the affected job ids and their keyed logs, so that "make it stop" doesn't also erase your only reproduction. Before you roll back, capture the queue depth, oldest job age, and the timestamps so you can correlate against the deploy later. Pausing is evidence friendly (nothing is lost, everything is frozen); deleting is evidence destroying, so you pause and snapshot rather than delete whenever you possibly can. And you write down, in the incident channel, the residual risk you're accepting by mitigating without a root cause, "paused queue X, backlog growing, will drain after we confirm the fix", so the decision is legible and the follow up doesn't get lost. Stabilize the system, preserve the evidence, then debug at leisure.

See also.
Tools, the instrument panel this playbook drives
Concepts ladder, the mechanisms each failure mode maps back to./incident response/ index.md, the mitigate first, preserve evidence discipline in full./resilience failure handling/ index.md, retries, backpressure, and graceful degradation as design, not reaction./debugging/ index.md, general systematic debugging technique this specializes


Part 16. Tools.

Background Jobs & Idempotency: Tools.
The instrument panel for asynchronous work, what to reach for when a queue is backing up, a job ran twice, or a scheduled tick silently didn't fire, and what to wire in before any of that happens.

A background job system is opaque by default. The work has already left the request (see L01), so the user who triggered it is long gone, and the failure, if there is one, lands minutes or hours later on a worker you weren't watching. The tools below exist to make that invisible layer legible: to answer is work piling up?, did this specific job run, and how many times?, why did it die?, and is the schedule actually firing?. None of them is exotic. What separates a staff engineer is knowing which question each tool truly answers, which it only pretends to, and having them all instrumented before the incident rather than after.

The toolbox at a glance.

Core tools, deeply.

Queue metrics, depth, age, and throughput.

What it is. Three numbers your queue substrate can expose: how many jobs are waiting (depth), how old the oldest waiting job is (oldest job age), and how fast jobs are being completed (throughput). Backends differ in how you read them, a Redis backed system like BullMQ or Sidekiq tracks counts per queue state, a database backed queue is a and a away, but the three signals are universal.

How a staff engineer actually uses it. The tutorial move is to graph queue depth and alert when it's "high." That's a trap: depth alone lies in both directions. A depth of 50,000 that's draining fast is fine; a depth of 200 that hasn't moved in ten minutes is a fire. The signal a staff engineer trusts is oldest job age, because it directly measures the promise you actually made, "this work happens eventually", and turns "eventually" into a number you can put an SLO on. Depth answers "how much," age answers "how late," and rate of change of depth answers "are we winning or losing." You watch all three as a set: rising depth + rising age + flat throughput means workers are stuck or starved; rising depth + flat age + high throughput means a legitimate traffic spike the workers are keeping pace with.

One power move. Chart arrival rate against completion rate on the same axis. The instant arrivals cross above completions, you have a backlog that will grow without bound until something changes, and you can see it forming long before depth looks alarming, because the gap between the two lines is the backlog's growth rate. This is the earliest possible warning and it's almost never on the default dashboard.

Its blind spot. Queue metrics are aggregate and they cannot tell you correctness. A queue draining beautifully at high throughput can be running every job twice, corrupting data on each pass, and the depth graph will look pristine. Depth and age measure flow, never truth. For truth you need the dedup store and the logs.

The dead letter queue as an operational surface.

What it is. The holding pen where a job lands after it exhausts its retry budget instead of vanishing or looping forever (see L06). Treated correctly it's not storage, it's a tool, a queryable record of everything the system tried and failed to do.

How a staff engineer actually uses it. The naive relationship with a DLQ is to notice it exists when someone complains. The staff move is to treat DLQ growth as a first class alerting signal and to read the shape of the pile, not just its size. You group dead jobs by their last error and by their job type, because the histogram tells you the failure class immediately: a hundred different payloads all failing with the same downstream timeout is an outage (fix the dependency, replay the batch); a hundred copies of one payload is a poison pill (fix the data or the code, replay the one); a scatter of distinct parse errors is a producer that started emitting malformed jobs (fix upstream, then decide which are salvageable). The DLQ is where you classify before you act.

One power move. Before you replay a fixed batch, confirm the jobs are idempotent and replay a single dead job first, then watch its downstream effect land exactly once. Replaying a thousand non idempotent jobs to "recover" is how a recovery becomes a second, larger incident. The DLQ's replay button is only safe on work you designed to survive a repeat.

Its blind spot. The DLQ only contains jobs that failed loudly enough to give up. It is silent about the far more dangerous failure: a job that "succeeded" while doing the wrong thing, or that ran twice and returned success both times. Nothing that reports completion ever reaches the DLQ, so it can be empty while your worst bug runs freely.

Structured job logs with a correlation id.

What it is. Log lines emitted from inside the job, each stamped with a stable identifier, the job id, and ideally the idempotency key and the original request id, so that every line from every attempt of one unit of work can be pulled together.

How a staff engineer actually uses it. The difference between a tutorial log and a useful one is the key, and the willingness to log the retry boundary. When a job runs at least once (see L03), the story you need to reconstruct is "attempt 1 charged the card then the worker died before ack; attempt 2 saw the idempotency key and skipped the charge; attempt 2 finished the rest." You can only tell that story if attempts share a correlation id and each attempt logs which idempotency guards it hit versus skipped. A staff engineer logs the decision points, not just the outcomes: "key already present, treating as done" is worth more at 2am than "job completed."

One power move. Log the idempotency key check result explicitly, inserted (I am the first) versus collided (someone beat me). That one line turns the hardest question in this domain, "did this run once or twice?", from a forensic investigation into a search.

Its blind spot. Logs are per process and per attempt. They cannot, on their own, show you a race between two workers on the same job, because each worker only narrates its own side and their clocks may disagree by enough to scramble the order. To see a concurrent double run as a single event you need the dedup store's atomic outcome, or a trace that spans both.

The dedup / idempotency store.

What it is. The durable record, a unique index on a processed jobs table, a Redis key set under a uniqueness primitive, a dedicated dedup table, that remembers which units of work have already been applied (see L04 and L09). It's usually thought of as a mechanism, but it is also your best diagnostic.

How a staff engineer actually uses it. As an instrument, this store answers the correctness question the flow metrics can't: querying it tells you definitively whether a given key was ever recorded, and when. During a "did this charge twice?" investigation, the presence of exactly one row for the key is proof of a single effect; two effects with one key present is proof the effect happened outside the guarded path. A staff engineer also watches the collision rate, how often a second attempt loses the uniqueness race, as a live measure of how much duplication your system is actually absorbing. A collision rate near zero means retries are rare; a rising one means something upstream is re delivering hard, and it's a signal, not just plumbing.

One power move. Track the store's size against its retention window. The window has to outlast your worst realistic re delivery delay, or a genuinely late duplicate arrives after its key expired and slips through as a fresh run, the quietest data corruption bug in the whole domain. Graphing "keys expiring per hour" next to "max observed re delivery delay" catches this before it bites.

Its blind spot. The store only knows about keys you actually wrote. It is blind to any effect that bypassed the guarded path, a code path that charged the card without recording the key, or an external side effect the store never covered. It proves what it recorded, and is silent on everything it didn't.

Distributed tracing.

What it is. A trace stitches one logical operation into a tree of timed spans across process and service boundaries, so you can see the request that enqueued the job, the queue wait, the worker run, and every downstream call it made as one connected picture.

How a staff engineer actually uses it. Background work shatters the natural request context, the producer and the worker are different processes, often different machines (see L02), so the single most valuable thing tracing buys you here is propagating context across the enqueue boundary: carrying a trace id in the job payload so the worker's spans attach to the producer that created them. With that in place, "the receipt email is slow" becomes a trace that shows the job sat in the queue for eight minutes (a worker capacity problem) versus ran instantly but the email provider took eight seconds (a downstream problem), two completely different fixes that look identical from the outside.

One power move. Include the queue wait time as its own span between enqueue and pickup. That single span separates "we're slow to start jobs" (add workers, raise concurrency) from "jobs are slow to run" (fix the work), which are the two root causes people most often confuse.

Its blind spot. Tracing typically samples, so the one pathological job you care about may not have been traced at all. And a trace shows you one journey; it's poor at revealing that a job ran five times unless every re delivery happened to be sampled and you think to look across traces. For "how many times," go to the dedup store or the keyed logs.

The queue / broker admin console.

What it is. The live control surface your substrate ships, a BullMQ dashboard, Sidekiq's web UI, a managed broker's console, showing current jobs by state, active workers, retry counts, and the DLQ, with buttons to retry, delete, or drain.

How a staff engineer actually uses it. In an incident this is your live view and your hands: pausing a queue that's hammering a dying downstream, draining a batch of poison, promoting or deleting specific stuck jobs. The judgment is restraint. Every button here is a manual mutation of production state with no code review, so a staff engineer uses it to observe and to stabilize, and treats bulk destructive actions (mass retry, mass delete) as things to reason about first, a mass retry of non idempotent jobs is an outage, not a fix.

One power move. When a downstream is failing, pause the queue rather than letting jobs burn through their retry budgets into the DLQ. Pausing preserves the work in place, stops the retry storm from making the downstream's recovery harder, and lets you resume cleanly once the dependency is healthy, no replay required.

Its blind spot. The console shows now. It has little memory and no trend: it can't tell you the backlog has been growing for an hour or that this is the third time today this queue stalled. Pair it with metrics for history; the console is a live scope, not a flight recorder.

Scheduler / cron observability.

What it is. The signals around recurring work: did the scheduled tick fire, did it fire on time, and did exactly one instance run (see L08).

How a staff engineer actually uses it. Scheduled jobs fail silently, a cron that doesn't fire produces no error, just an absence, so the instrumentation has to assert presence, not catch exceptions. The staff pattern is a heartbeat: the job records each successful run, and a separate check alerts when the expected run is missing within its window. You also instrument the overlap guard: log whether this tick acquired the lease or found it held (a held lease means the previous run is still going, an overrun worth knowing about). Because the hygienic design splits the cheap scheduler tick (enqueue only) from the worker (do the work), you watch two different things: did the tick enqueue, and did the enqueued job complete.

One power move. Alert on the absence of a completion, keyed to the schedule, "no successful nightly rollup for date X by 03:00." Alerting on failures can't catch the run that never happened, which is exactly the cron failure mode that goes undetected for days.

Its blind spot. The scheduler knows it fired; it does not know the work was correct or even that it finished. A tick that enqueues a job which then dies in the queue looks like a successful schedule. And clock hazards, drift, DST transitions that skip or repeat an hour, can make "on time" itself ambiguous; the scheduler's own timestamp is the thing under suspicion.

Load / soak testing.

What it is. Deliberately driving the pipeline at multiples of expected volume, and holding it there (soak) to see what accumulates over time.

How a staff engineer actually uses it. Not to prove throughput, but to find the failure mode before production does. You load test to watch backpressure engage: does a spike degrade gracefully with bounded queues and concurrency, or does memory climb until something dies? You soak test to surface the slow leaks, a dedup store that grows without bound, a retention window that never evicts, a retry budget that lets a small fraction of poison accumulate into a wedged worker. A staff engineer specifically tests the recovery path: kill workers mid batch and confirm at least once re delivery plus idempotency actually produce single effects at volume, because that guarantee is easy to get right for one job and easy to get wrong for ten thousand concurrent ones.

One power move. Inject failure during load, kill a worker mid job, make a downstream time out, and verify the numbers: N jobs in, exactly N effects out, despite M re deliveries. That's the only test that actually exercises the idempotency you're betting correctness on.

Its blind spot. Synthetic load rarely reproduces the shape of real data, the one malformed payload, the specific record deleted mid flight, the pathological ordering, so it validates capacity and mechanics far better than it validates correctness on real world edge cases. A clean load test is necessary, never sufficient.

Choosing under pressure.
"The queue is backing up right now." Oldest job age and the arrival vs completion chart first, they tell you whether workers are stalled (age climbing, throughput flat: go find the stuck workers or the failing downstream) or you're simply under a spike (throughput high, keeping pace: add capacity or wait). Then the admin console to see live worker state. Do not start reading individual job logs until the metrics have told you which failure this is.
"A customer got charged / emailed twice." Structured logs keyed by the idempotency key first, to reconstruct the two attempts and see which guard was skipped. Then the dedup store to confirm whether one key or two exist, that pins the effect as outside the guarded path versus a guard that didn't fire. Metrics are useless here; this is a correctness bug, and correctness lives in the key store and the logs.
"A scheduled job didn't run." Scheduler observability first, did the tick fire at all? If no tick, it's a scheduler/clock problem (drift, DST, a downed scheduler, a stuck lease). If the tick fired but no completion, it's a normal job failure and you drop into the queue metrics and logs. Distinguishing "never enqueued" from "enqueued but died" is the entire diagnosis and it's the first fork.
"Everything looks healthy but data is wrong." Ignore the flow metrics, they're the tool that's lying to you here, and go straight to the dedup store and keyed logs to check whether effects are landing more than once, then to tracing to see whether a side effect is escaping the guarded path at a system boundary.

Setup that pays rent.

The incident is not the time to add logging. Every tool above is far more valuable configured before you need it, and several are nearly impossible to add mid incident because the evidence they'd show is already gone. Wire these in while it's calm:
Stamp a correlation id, job id plus idempotency key, into every job's logs from day one. Retrofitting this during a double charge investigation is too late; the runs you needed to correlate have already happened un keyed.
Propagate trace context across the enqueue boundary now. If the producer doesn't put a trace id in the payload today, no trace will ever connect a worker to the request that spawned it, and you can't add that link retroactively to jobs already in flight.
Emit oldest job age and arrival vs completion rate as standing metrics with an SLO on age. "Eventually" is not a spec until there's a number and an alert on it. Depth alone is the default and the default misleads.
Make the DLQ alertable on growth, and build the replay path before you need it. A DLQ you can't safely replay from is a slower way to lose work; discovering during an incident that replay isn't wired up costs you the recovery.
Add a heartbeat + missing run alert to every scheduled job. Alerting on failures can't catch the tick that never fired, instrument presence, keyed to the schedule, or silent misses go undetected for days.
Log the idempotency check outcome (inserted vs. collided) and expose the collision rate. This is the cheapest possible insurance: it turns your hardest recurring question into a metric and a log search instead of a forensic dig.
Watch dedup store size against its retention window continuously. The late duplicate past expiry bug is silent by construction; the only warning you'll get is a graph that shows keys expiring faster than your worst re delivery delay.

See also.
Concepts ladder, the ten rung route these tools serve
Debugging at staff level, the playbook that uses this instrument panel./sre reliability engineering/ index.md, SLOs, alerting, and the operational discipline the DLQ and queue metrics plug into./message queues/ index.md, the substrates these tools observe, in depth./slos and alerting/ index.md, turning "eventually" into a defended number


Part 17. Dictionary.

Background Jobs & Idempotency, Work That Survives Being Retried, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English in roughly alphabetical order.
Acknowledgement (ack), the signal a worker sends to the queue after it has finished processing a job, telling the queue it is safe to delete that job. The gap between completing the work and the ack actually landing is the window in which a crash forces re delivery, which is the root cause of at least once behavior.
Asynchronous, a pattern where the caller is told "accepted, I'll handle it later" and immediately walks away with a ticket or job ID, rather than waiting for the finished result. The work happens out of band, decoupled from the original request.
At least once, a delivery guarantee that ensures a job is never silently dropped but may be executed more than once. This is the default for almost every production queue because it requires the ack to arrive before deletion, meaning any crash before the ack forces re delivery.
At most once, a delivery guarantee that acknowledges the job before doing the work, so a crash drops the job permanently but never causes a duplicate run. Appropriate for truly disposable work where skipping is safer than repeating.
Backfill, running a scheduled job once for each interval that was missed while the scheduler was down, rather than skipping all missed ticks or collapsing them into a single run. Requires an explicit missed tick policy and idempotent jobs to be safe.
Backpressure, the practice of bounding concurrency and queue size so a traffic spike or slow downstream dependency degrades gracefully rather than growing memory and in flight jobs without limit until the system collapses.
Blast radius, how much damage a wrong outcome, here, a duplicate run or an unhandled failure, causes in practice. A higher blast radius (e.g., double charging a card) means the job needs stronger idempotency and retry controls than a low blast radius job (e.g., re sending a welcome email).
Checkpoint, a recorded marker of progress within a multi step job, written durably after each step completes, so that a re run after a crash can resume from the last completed step instead of restarting from the beginning.
Clock drift, the gradual divergence of machine clocks across multiple hosts over time, a hazard for time based scheduling because two nodes may disagree on whether a scheduled window has opened yet.
Concurrency limit, a configured cap on how many jobs, or how many jobs of a particular type, may run simultaneously. This is one of the primary backpressure controls available to a queue operator.
Cron, a time based scheduler that fires jobs at fixed intervals or times, specified by a cron expression. Cron semantics say "fire at this time," not "fire once per interval if you missed one," so missed tick policy must be handled explicitly.
Daylight saving (DST) hazard, a clock transition that skips or repeats an hour, causing a job scheduled at an affected local time to fire zero times or twice on the affected night. The safe remedy is scheduling against UTC rather than a local timezone.
Dead letter queue (DLQ), a separate, monitored holding area where a job lands after exhausting its retry budget, removing it from the hot queue path so it cannot block other work. Jobs in the DLQ must be inspectable, replayable after a fix, and alertable.
Deduplication (dedup), the act of recognizing that a unit of work has already been submitted or completed and dropping the repeat so its effect lands only once. Dedup is the mechanism; idempotency is the property it enforces.
Dedup store, the durable storage layer, a unique index, a Redis SETNX, or a dedicated table, that records seen idempotency keys and rejects or no ops on duplicates. Must survive restarts and must be written atomically with the work it guards.
Delivery semantics, the formal guarantee a queue gives about how many times a consumer will see each message: at most once, at least once, or the mythical exactly once delivery. Understanding which semantic your substrate provides is the first thing to nail down.
Distributed lock, a lock held across processes or machines, used to ensure only one worker instance runs a given job at a time. It must carry an expiry time so a crashed lock holder does not block the job forever.
Dual write problem, the hazard of writing to a database and then publishing a message or calling an external API as two separate, non atomic operations. A crash between the two leaves them inconsistent; the transactional outbox pattern solves this.
Durability, the property that enqueued work survives crashes and restarts because it is written to persistent storage, not held only in process memory. A queue without durability is not a queue, it is fire and forget.
Effectively once, the practical substitute for the impossible exactly once delivery: achieve exactly once effect by combining at least once delivery with idempotent processing and deduplication. The message may arrive more than once; the visible outcome does not repeat.
Enqueue, the act of serializing a job and placing it onto the queue, performed by the producer. A durable enqueue means the job is persisted before the producer returns control to the caller.
Exactly once delivery, the theoretically appealing but practically impossible guarantee that a message is delivered to a consumer precisely once over an unreliable network, per the Two Generals problem. Production systems pursue effectively once instead.
Exponential backoff, a retry strategy that multiplies the wait between successive attempts by a fixed factor (e.g., 1 s, 2 s, 4 s, 8 s) to give a struggling dependency room to recover between attempts rather than hammering it at full rate.
Fail fast, the discipline of abandoning a job immediately on a permanent error, one that retrying will never fix, instead of wasting the entire retry budget on attempts that cannot possibly succeed. Requires classifying error types before retrying.
Fire and forget, launching work with no durability guarantee, no tracking, and no retry; the work is lost if the process crashes. Not a real queue and not acceptable for work that must complete.
Head of line blocking, the situation where a single failing job at the front of a strictly ordered queue stalls every job behind it. Poison pills cause head of line blocking; bounded retries and dead lettering exist to break it.
Idempotency, the property of an operation where running it more than once has exactly the same effect as running it once. An idempotent job can be retried freely without fear of double effects, which is what makes at least once delivery safe.
Idempotency key, a stable, unique identifier, an order ID, a request id, a hash of the inputs, that names one unit of work so that repeated submissions of the same key can be recognized as duplicates and turned into no ops.
Jitter, randomized variation added to retry delays so that many simultaneously failed jobs do not retry in lockstep, which would stampede a dependency that just recovered. Jitter spreads load over time and prevents thundering herds.
Job, a serialized description of work: a name identifying what to do plus the arguments needed to do it. A job is not a live object; it is a durable record the worker can execute from cold storage.
Job lifecycle, the sequence of states a job moves through: enqueued (waiting in the queue), running (claimed by a worker), then either completed and acknowledged (removed) or failed (retried, dead lettered, or dropped).
Job timeout, the maximum wall clock time a single job run is allowed before the queue presumes the worker has died or hung and re delivers the job to another worker. Setting this shorter than the visibility timeout prevents silent duplicates.
Latency, the delay a user experiences waiting for a response. Doing slow or unreliable work inline inflates latency directly, which is the primary user facing reason to move that work to a background job.
Log based queue, a queue substrate that stores work as an append only, ordered, replayable log, allowing consumers to replay from any offset. The log is not deleted on ack; consumer position is tracked separately.
Managed broker, a hosted message queue service used as the queue substrate, trading self hosted operational burden for cost, vendor constraints, and provider managed durability and scaling.
Missed tick, a scheduled fire that did not happen because the scheduler was down during that interval. The three common policies for handling a missed tick are: skip it, run it once, or backfill one run per missed interval.
Naturally idempotent, describes an operation, such as setting a field to a fixed value, upserting by ID, or deleting by ID, that is safe to repeat without any extra dedup machinery because the second execution produces the same state as the first.
No op, a second attempt that detects via the idempotency key that the work was already done and returns the prior result without re applying the side effect. The correct behavior for a duplicate job in a well designed system.
Oldest job age, an observability metric tracking how long the longest waiting job has sat in the queue. A rising oldest job age is a leading indicator of a growing backlog before queue depth itself becomes alarming.
Outbox (transactional outbox), a database table written in the same transaction as a business state change to record the intent to emit a side effect (a message, an event). A separate relay process later reads the outbox and publishes at least once, solving the dual write problem.
Partial failure, the normal condition of a multi step job that crashes partway through, leaving some steps complete and others not. Robust job design treats partial failure as the expected case and uses checkpoints or idempotent steps to handle it safely.
Payload, the serialized arguments a job carries. Payloads should be small and carry stable identifiers rather than loaded objects, so the worker fetches fresh data and stale snapshots do not cause silent bugs.
Permanent failure, an error that retrying cannot fix: a validation error, a 400 class response, a missing record, or a logic bug. Permanent failures should be failed fast and dead lettered rather than consumed by retry attempts.
Poison pill, a job that can never succeed regardless of how many times it is retried, due to bad payload, a deleted dependency, a code bug, or a permanently failing downstream. Must be bounded by a retry budget and quarantined in the DLQ.
Producer, the code, typically a web request handler, that enqueues a job. The producer's job ends at enqueue; it does not do the work itself.
Queue, durable storage holding pending jobs, indexed by arrival order or priority, commonly backed by Redis, a database table, or a managed broker. Jobs wait here until a worker claims them.
Queue depth, the count of jobs currently waiting in the queue. A rising queue depth is the first order signal of a developing backlog and should trigger alerts before it grows unmanageable.
Re delivery, the queue handing the same job to a worker again because it did not receive a timely ack. Re delivery is the mechanism that makes at least once delivery possible and the reason all jobs must be idempotent.
Re entrant, describes a job designed so that restarting it from the beginning at any point is safe, because each step is idempotent or protected by a checkpoint. Re entrancy is the enabling property for safe retries of multi step jobs.
Redis backed queue, a queue substrate using Redis for fast, low latency at least once delivery with modest durability guarantees; the common substrate behind libraries like BullMQ and Sidekiq. Suitable for most workloads that can tolerate rare message loss on hard crashes.
Relay (dispatcher), the separate background process that reads rows from the transactional outbox and publishes their events at least once to the queue or broker, marking each row sent idempotently so it is not re published on the next poll.
Replay, re enqueuing dead lettered jobs after the underlying bug or outage that caused them to fail has been resolved. Safe to do only when the jobs are idempotent, because they may have partially executed before they died.
Request/response cycle, the synchronous handling of a web request, which should return quickly. Slow, unreliable, or non critical work should be moved out of this cycle and deferred to a background job to protect response latency.
Retention window, how long the dedup store remembers a seen idempotency key. A longer window costs more storage but provides protection against late arriving duplicates; a shorter window risks letting a duplicate slip through after expiry.
Retry budget, a hard ceiling, expressed as a maximum attempt count or maximum elapsed time, on how many times a job will be retried before it is declared permanently failed and sent to the DLQ. Prevents a bad job from retrying indefinitely.
Serialization, converting a job's name and arguments into a storable and transmittable form (JSON, MessagePack, etc.) so the worker can reconstruct and execute it without sharing the producer's in process memory.
SLO (service level objective) for "eventually", a stated, measurable bound on how long a job may sit in the queue before it is treated as a problem, backed by an alert. Converts the vague promise of "eventually" into an observable commitment.
Substrate, the underlying technology that backs the queue: Redis, a relational database table, a managed broker, or a log based system. The choice of substrate determines durability, ordering, throughput, and operational burden.
Synchronous, the caller waits for the real, finished result before proceeding, like standing at a counter until an order is complete. Appropriate for fast, reliable work; not appropriate for slow or failure prone operations.
Thundering herd, the pattern where many workers or clients retry simultaneously at the same instant and collectively re overwhelm a dependency that just recovered, preventing it from stabilizing. Jitter is the standard countermeasure.
Transient failure, a temporary error, a network timeout, a 503, a database deadlock, a rate limit response, that a later retry attempt may succeed past once the transient condition resolves.
Triage, the operational loop of reading a failed or dead lettered job, classifying the failure as bad data, a code bug, or an infrastructure outage, and then deciding whether to drop it, fix the code and replay, or repair the data and replay.
Two Generals problem, the classic distributed systems result showing that two parties cannot achieve guaranteed consensus over an unreliable channel, which is why exactly once delivery is provably impossible without additional constraints.
Uniqueness constraint, a database level constraint that causes a second insert of the same idempotency key to fail with an error, enabling concurrent duplicate job runs to resolve atomically to a single winner without application level locking.
Upsert, an insert or update operation keyed by a unique identifier that produces the same final state regardless of how many times it is executed. The canonical example of a naturally idempotent write.
Visibility timeout, the interval during which a claimed job is hidden from all other workers so they do not also pick it up. If the worker does not ack within this window, the job becomes visible again and is re delivered, a common source of silent duplicates when jobs run close to or over the timeout.
Web worker, a process whose primary purpose is serving HTTP requests. Tying it up with slow inline work reduces how many concurrent requests it can handle and inflates latency for all other callers.
Window idempotency, a technique for scheduled jobs where the idempotency key is the job's time window (e.g., the UTC date) rather than a single request ID, ensuring that a double fire for the same scheduled window produces only one outcome.
Worker, a long running process whose job is to pull pending work off the queue and execute it. Workers are separate from producers and typically run in a process pool sized to match throughput and resource constraints.
