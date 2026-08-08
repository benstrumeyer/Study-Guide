# Lesson 6 — Poison Pills and the Dead-Letter Queue

> **One bad job shouldn't hold the whole line hostage**: bounded retries and a monitored, replayable dead-letter queue contain the job that will never succeed on its own.

**Tier:** Intermediate  ·  **Lesson handle:** A dead-letter design for one queue — the move-to-DLQ condition, the metadata a dead job carries, the alert (metric + threshold), the replay procedure, and a three-way triage checklist (drop / fix-and-replay / repair-data-and-replay).

---

## Intuition

Picture a busy conveyor belt at an airport baggage claim. Bags roll off the plane, travel down the belt, and get picked up by their owners one after another. The system hums along because every item moves. But now imagine one bag is mangled — the handle is jammed in the belt's teeth, the routing tag is illegible, and nobody can lift it off. Two things can happen, and both are bad.

The first: the belt keeps cycling. Every few minutes the mangled bag loops around again. Workers try to read the tag, fail, shrug, and let it go around again. Meanwhile the belt is spending real effort — motors turning, workers bending down — on a bag that cannot be claimed. That is wasted capacity, and it gets worse as more unjammable bags pile up behind it.

The second: the belt is ordered, single-file. This particular baggage carousel only moves forward if the next item in line gets cleared. The mangled bag sits at the front. Every other bag — including yours, which arrived just fine — is stuck behind it. You watch your bag pressing uselessly against the jam while the clock ticks. This is what engineers call head-of-line blocking, and it is the harder of the two failure modes because it doesn't just waste resources on the bad item; it actively prevents good items from being processed.

The fix in the physical world is a side table. Someone with authority picks up the mangled bag, sets it on a table off to the side, writes a tag that says "undeliverable — jammed at 14:32 — reason: handle damage," and lets the belt keep moving. The bag on the side table doesn't vanish. It waits. When the owner calls lost baggage, the agent checks the table, reads the note, and works the problem. If the bag was just mislabeled, they fix the label and put it back on the belt. If it was lost forever, they close the claim.

That side table is your dead-letter queue. The mangled bag is a poison pill. The act of moving it there deliberately, with notes, and watching that table for new arrivals — that is what this lesson is about.

The insight that makes this non-obvious: an unmonitored side table is almost as bad as no side table. If bags pile up there silently while nobody watches, you still lose work — it just takes longer and you notice later, when a customer calls angry. The DLQ is not a graveyard. It is an operational surface: a place where work waits for a human decision, watched closely enough that a problem shows up on a dashboard before it shows up in a support ticket.

---

## What's actually happening

### The poison pill

A poison pill is a job that can never succeed on its own — not on this retry, not on the next, not on any retry, because the root cause is not a transient blip but a structural problem.

There are four common shapes:

**Malformed payload.** The job was enqueued with bad data. Maybe the serializer was changed and an old message in the queue no longer deserves the new worker's schema. Maybe a producer had a bug and emitted a null where an integer was expected. The worker crashes on line one of deserialization. Every retry crashes on line one of deserialization. No amount of waiting fixes this.

**Deleted or invalid record.** The job carries an order ID, and the worker's first step is to load the order. But the order was deleted, or it was a test record, or it belongs to a tenant that was removed. The worker cannot proceed without that record, and the record will not come back. This is surprisingly common in systems where producers can enqueue work for entities that might later disappear.

**Permanently-rejecting downstream.** The job's purpose is to call an external API — charge a payment method, send an email to an address, push to a webhook. The external service responds with a 400 (bad request) or 422 (unprocessable) on every call, not a 503. These status codes are the downstream saying "I understand your request and I am telling you it's wrong." Retrying is not going to change that answer. The job is permanently broken at the boundary.

**A bug on a specific input.** The most insidious variant. The code is fine for 99.9% of inputs. But this particular combination of fields hits an unhandled edge case — an off-by-one, an unguarded null reference, a missing branch in a switch statement. Every worker that picks up this job will crash on the same line. The bug must be fixed before the job can succeed, and fixing the bug requires knowing the job exists and what its payload looks like.

All four share the critical property: retrying on its own does nothing. The job needs human attention, a code fix, a data repair, or a deliberate decision to abandon it. Retrying it is burning compute for no benefit.

### Two failure modes when poison pills aren't contained

If you let a poison pill retry indefinitely, you run into one of two failure modes depending on your queue's ordering model.

**Unbounded retry — wasted workers and money.** In most unordered queue systems, the failing job gets re-delivered, retried, fails again, and goes back into the pool with a backoff delay. Eventually the backoff grows large and the job is mostly dormant. But if you have hundreds of such jobs — and in a busy system you will, because the underlying bug might affect one category of input that you're sending regularly — you have a growing population of jobs perpetually cycling through: claim, fail, backoff, re-deliver. They consume worker time on every attempt. They fill your queue metrics with noise that masks real backlog. They eat into your retry budget machinery. And because most queuing systems count retries and eventually give up, an unbounded retry limit means they never stop.

**Head-of-line blocking — one bad job stalls a stream.** In ordered queues — where jobs must be processed in sequence, as is common in log-based systems or any queue that processes work for a specific entity (a customer, an account, a device) in order — the poison pill is far more dangerous. Because the queue guarantees ordering, it cannot hand out job N+1 until job N is acknowledged. If job N is a poison pill, job N never gets acknowledged. Every job behind it waits. The entire stream for that entity (or that partition) goes silent. From the outside it looks like work stopped. Users see stale data. Engineers get paged. The culprit is a single malformed job buried at the front.

These two failure modes have different urgencies but the same cure.

### Budget stops the first; DLQ stops the second

Rung 5 introduced the retry budget: a hard ceiling on how many times (or for how long) a single job may be retried before it's considered terminally failed. The budget is the mechanism that prevents unbounded retry. Once a job exhausts its budget — say, five attempts over thirty minutes — the queue stops re-delivering it.

But stopping re-delivery still leaves a question: where does the job go? If the answer is "nowhere — it just gets deleted," you've solved the resource waste but lost the work forever, with no record of what failed or why. That's not acceptable. The job might represent money that was never charged, an email that was never sent, an inventory record that was never updated.

The dead-letter queue is where jobs go after exhausting their budget. It is a separate, durable storage area — often a separate queue, sometimes a database table — where the failed job lands with its payload intact and its failure history attached. The hot path (the main queue, with workers processing live traffic) is now clean. The poison pill is quarantined. Workers on the main queue are no longer burning time on the bad job. Head-of-line blocking is broken because the main queue moves on.

The critical additional ingredient, and the part most teams get wrong, is that the DLQ must be watched.

### The DLQ as operational surface

Think of the DLQ not as a morgue but as an inbox. Every job in there is a work item waiting for a decision. The decision process looks like this:

- Someone (or an alert) notices a new arrival.
- They read the job: what was it trying to do, what payload did it carry, what error did it produce, how many times did it try?
- They classify the failure: was this bad input data? A bug in the worker? A downstream outage that has since resolved?
- Based on the classification, they take one of three actions: drop the job (if the work is no longer relevant), fix the bug and replay, or repair the data and replay.
- Replay means re-enqueuing the job on the main queue, where it will be picked up and processed normally.

For this to work, the DLQ needs to provide four things:

**Inspectability.** You must be able to read the job's payload and failure reason. This sounds obvious, but systems that capture only an error message without the original payload leave you flying blind. You can't diagnose the failure without knowing what inputs caused it.

**Monitorability.** You need a metric on DLQ depth and, more importantly, on rate of growth. An absolute count of ten dead-letter jobs might be fine if it's been stable for a week; it's alarming if it's ten in the last five minutes. Alerting on growth rate catches problems early, before the DLQ is a hundred items deep.

**Alertability before customers feel it.** The alert threshold should be set so that a human is paged while the queue is still small enough that the problem is diagnosable and replayable without major effort. Alerting when the DLQ has one hundred thousand items is too late; by then you have a major incident, possible SLO breaches, and a replay job that takes hours.

**Replayability.** Once the underlying problem is fixed, you must be able to take jobs from the DLQ and re-enqueue them on the main queue. Some systems give you a button or a CLI command for this. If yours doesn't, you'll need to write a small script that reads dead-letter jobs and enqueues them. Either way, the path must exist and must be tested before you need it. Discovering that replay is broken at 2am during an incident is a special kind of misery.

### The triage loop

When a job arrives in the DLQ, the decision of what to do with it follows a predictable loop. You read the failure, you classify the cause, and you act.

**Classification: bad data or a one-time anomaly.** The payload itself is wrong — missing fields, invalid values, a record that never existed. No code fix will help; the data is the problem. Action: either drop the job (if the work is truly irrelevant) or repair the data (create the missing record, correct the value) and then replay.

**Classification: downstream outage, now resolved.** The job was fine; the dependency it called was briefly unavailable in a way your retry budget couldn't wait out. The downstream is healthy now. No code change needed. Action: replay directly. This is the cleanest case. The job is likely idempotent (it better be, per rung 4), so replaying it is safe.

**Classification: bug in the worker.** The code hit an unhandled edge case. Action: fix the bug in the worker, deploy the fix, then replay. Do not replay before fixing the bug — you will watch the same jobs march straight back into the DLQ, which is demoralizing and wastes time. Fix first, replay second.

The triage loop is worth writing down explicitly as a checklist and keeping somewhere the on-call engineer can find it at 2am. Fatigue and pressure make it easy to skip classification and jump straight to replay, which is exactly how you end up replaying into a bug you haven't fixed yet.

```mermaid
flowchart TD
    A["Job lands in DLQ"] --> B{"Root cause?"}
    B -->|"Bad data / deleted record"| C{"Still relevant?"}
    C -->|No| D["Drop"]
    C -->|Yes| E["Repair data, then replay"]
    B -->|"Downstream outage, now resolved"| F["Replay directly"]
    B -->|"Bug in worker"| G["Fix bug, deploy, then replay"]
```
*The DLQ triage loop — classify before you touch replay.*

### Replay is only safe because the job is idempotent

This is the thread that connects rung 4 to rung 6. When you replay a dead-letter job, you are re-enqueuing work that already partially ran. The worker might have completed some side effects before it hit the error. If the job is not idempotent — if re-running it re-applies those side effects — you corrupt data. You charge a customer twice. You send a duplicate email. You double-count an inventory decrement.

Idempotency, built in rung 4, is what makes replay safe. If the job is keyed by an idempotency key that was already recorded (because the first run succeeded up to the point before the crash), the second run detects the key and returns the prior result without re-applying the effect. The work lands exactly once despite the job running more than once.

If you're designing a new system, build idempotency into every job before you build the DLQ. If you're operating a system where some jobs are not idempotent, replay those with extreme caution — manually, one at a time, with careful pre-checks — until you can retrofit the idempotency key.

---

## The workflow (copy this)

Follow these five steps when designing the DLQ behavior for a queue.

**Step 1 — Define the DLQ trigger.**
Decide what condition moves a job to the DLQ. Almost always this is: "job has failed N times" (where N is your retry budget). Some systems also move jobs immediately on certain error types — a 400 or validation error that you know is permanent, for example. Write this condition down explicitly:

- Maximum attempts: what is the ceiling?
- Eligible error types: are there error codes that skip the retry budget and go straight to DLQ?
- Time ceiling: is there a wall-clock limit beyond which the job is also considered dead regardless of attempt count?

**Step 2 — Capture failure metadata.**
When a job moves to the DLQ, it must carry:

- The original payload, verbatim and unmodified.
- The error message and stack trace from the final failure.
- The full attempt history: how many times it tried, what each attempt's outcome was, and when.
- The timestamps of first enqueue, first failure, and final failure.
- The queue and worker that processed it (useful when you have multiple queue types).
- Any relevant correlation IDs (request ID, trace ID, user ID) that help you find the job in your broader logs.

This is the difference between a DLQ entry you can diagnose and one that tells you "it failed" with no further information.

**Step 3 — Set the alert.**
Configure an alert on the DLQ's depth or growth rate. A reasonable starting point:

- Alert when DLQ depth crosses some absolute threshold (e.g., more than zero, or more than ten if some low-level noise is expected).
- Additionally alert on rate of growth: if the DLQ is growing faster than a handful of jobs per hour, something new is broken.
- Route this alert to wherever your team will act on it — not a slack channel that goes unread on weekends.

Write down who owns the alert response, what the expected response time is, and what the first step of triage is. An alert that pages nobody is the same as no alert.

**Step 4 — Write the replay path.**
Before you go live, confirm that you can take a job from the DLQ and re-enqueue it to the main queue. Test this in a staging environment with a synthetic dead-letter job. Know the answer to:

- Which tool or command replays a single job?
- Which tool or command replays a batch?
- Is there a dry-run mode that shows you what would be replayed without actually re-enqueueing?
- What happens to the DLQ entry after replay — is it deleted, archived, or marked "replayed"?

Replay jobs should land at the back of the main queue (or at a normal priority), not at the front. Injecting a potentially-large batch of replays at the head of the queue can cause a spike that starves new work.

**Step 5 — Write and publish the triage checklist.**
Put the three-way decision in writing where on-call engineers can find it without having to remember it. This checklist belongs in your runbook, your incident management tool, or — ideally — a comment in the DLQ configuration itself. See the artifact section below for the template.

---

## Produce the artifact

```
# DLQ Design: [Queue Name]
# Last updated: [date] | Owner: [team/person]

## Trigger condition
- Maximum attempts before DLQ: [e.g., 5]
- Retry strategy before DLQ: [e.g., exponential backoff, 1s/2s/4s/8s/16s, with jitter]
- Fast-path to DLQ (skip retries): [e.g., HTTP 400, HTTP 422, ValidationError, RecordNotFoundError]
- Wall-clock budget (if applicable): [e.g., no attempt may occur more than 2 hours after first enqueue]

## Metadata captured on DLQ entry
- [ ] Original payload (full, verbatim)
- [ ] Final error message + stack trace
- [ ] Attempt count + per-attempt timestamps and errors
- [ ] First enqueue timestamp
- [ ] Final failure timestamp
- [ ] Source queue name
- [ ] Worker version (or deploy SHA)
- [ ] Correlation IDs: [request_id, trace_id, user_id, etc.]

## Alert
- Metric: DLQ depth for [queue name]
- Alert threshold: depth > [N] OR growth rate > [M per hour]
- Alert destination: [pager / channel]
- Owner: [team/rotation]
- Expected response time: [e.g., within 30 minutes during business hours, 1 hour off-hours]

## Replay path
- Tool/command (single job): [e.g., `bin/dlq-replay --queue orders --job-id <id>`]
- Tool/command (batch): [e.g., `bin/dlq-replay --queue orders --all --dry-run`]
- Dry-run supported: [ ] yes / [ ] no
- After replay, DLQ entry is: [ ] deleted / [ ] archived / [ ] marked replayed
- Replay inserts at: [ ] back of queue / [ ] normal priority / [ ] other: ______

## Triage checklist

When a job lands in the DLQ:

### Step A — Read and understand the failure
- [ ] What is the job type and what was it trying to do?
- [ ] What is the full error message and where in the code did it fail?
- [ ] Is the payload well-formed? Does it reference records that exist?
- [ ] Is this a pattern (many jobs of this type failing) or an isolated incident?

### Step B — Classify the root cause
Choose one:
  [ ] BAD DATA: The payload or referenced data is invalid/missing.
        → Action: DROP if work is no longer relevant, or REPAIR DATA then replay.
  [ ] RESOLVED OUTAGE: The downstream was temporarily unavailable and is healthy now.
        → Action: REPLAY directly (no code change needed).
  [ ] BUG IN WORKER: The code hit an unhandled case for this specific input.
        → Action: FIX THE BUG, deploy, THEN replay. Never replay before fixing.

### Step C — Act
  [ ] DROP: Acknowledge/delete the DLQ entry and document why the work was abandoned.
  [ ] FIX-AND-REPLAY: Deploy the fix. Confirm fix is live. Replay the affected jobs.
  [ ] REPAIR-DATA-AND-REPLAY: Create/correct the missing or invalid data. Replay.

### Safety check before any replay
  [ ] Is the job idempotent? (Can it be re-run safely if it partially succeeded before?)
  [ ] Has the underlying issue been resolved? (Don't replay into an active outage.)
  [ ] Do you know the blast radius if replay produces unexpected behavior?
  [ ] Are you replaying in batches with monitoring, not all at once blindly?
```

---

## Pitfalls

**Pitfall 1: No DLQ at all — the poison loops forever or blocks the queue.**
The tell: a job that has failed dozens or hundreds of times is still visible in your failed-job metrics, still consuming worker capacity, still cycling. Or: a partition or entity-level queue has been silent for hours with no obvious outage. You look at the queue and find one job at the head that's been failing since yesterday.
Fix: Every queue must have a DLQ or an equivalent hard eviction path after a fixed number of attempts. "We'll deal with it if it comes up" is not a design; it's a plan to be woken up at 3am.

**Pitfall 2: A DLQ nobody monitors — a slower way to lose work.**
The tell: the DLQ has accumulated items over days or weeks and nobody noticed. The team discovers it when a customer reports missing work and someone thinks to check. The jobs are now stale; some may reference data that has changed enough to make replay risky.
Fix: The alert is not optional. Wire it up before you ship the queue. Set the threshold aggressively low — you'd rather be paged about one unexpected dead-letter job than miss a hundred. Route it to wherever the team actually looks.

**Pitfall 3: Replaying without fixing the cause — straight back to the DLQ.**
The tell: you replay a batch of dead-letter jobs and watch them all fail again within seconds. Or you replay and the DLQ depth immediately climbs back to what it was before. You've done the work of replay with no benefit, and now the jobs have one fewer retry attempt in their budget (if you count replay attempts against the limit).
Fix: Classify before you replay. The three-way checklist exists precisely to force this. If the root cause is a bug, the fix must be deployed and confirmed live before a single job is replayed.

**Pitfall 4: Replaying a non-idempotent job — re-applying partial effects.**
The tell: after replay, customers receive duplicate charges, emails, or notifications. Or inventory counts are off by exactly the amount a job was supposed to touch. The job succeeded before the crash (or partially succeeded), and replay ran it again without recognizing it had already done the work.
Fix: Idempotency must be built into every job before it's eligible for replay (rung 4). If you have inherited non-idempotent jobs, replay them manually one at a time with careful pre-checks, and add idempotency retrofitting to your technical debt backlog as a high priority.

**Pitfall 5: Not capturing the original payload and error — can't diagnose.**
The tell: a job is in the DLQ with a message like "job failed" or "internal error" and the payload field is empty or shows a serialized object that can't be read. You have no idea what the job was trying to do, what input caused the failure, or what line of code it died on.
Fix: Capture everything at the moment the job is moved to the DLQ: full original payload (not a summary, not a truncated version), the full error including stack trace, and the per-attempt history. Compress it if storage is a concern, but don't lose it. You cannot diagnose what you cannot see.

**Pitfall 6: Alerting on absolute DLQ count instead of rate of growth.**
The tell: you set an alert at "DLQ depth > 50" and feel comfortable. Then a new bug affects a high-volume job type, and the DLQ grows from zero to fifty in six minutes. The alert fires — but fifty jobs failed before anyone looked, and the bug is still active, generating more failures every few seconds.
Fix: Pair an absolute-count alert (to catch any DLQ arrival in a system that should have none) with a rate-of-growth alert (to catch an active, ongoing problem early). The rate alert fires at, say, five new DLQ entries in ten minutes — enough signal to catch a pattern without creating noise from isolated one-off failures.

---

## Terms used

- **Poison pill** — a job that can never succeed on its own, regardless of retries, because the root cause is structural (bad payload, deleted record, permanent downstream rejection, or a code bug specific to this input). Must be bounded and quarantined rather than retried indefinitely.

- **Dead-letter queue (DLQ)** — a holding pen where a job lands after exhausting its retry budget, keeping poison off the hot path; must be monitored and replayable. Not a graveyard — a watched inbox for work that needs a human decision.

- **Head-of-line blocking** — a single failing job at the front of an ordered queue stalling every job behind it. One of the two main failure modes of an uncontained poison pill in ordered or entity-scoped queues.

- **Retry budget** — a hard ceiling on retry attempts and/or total elapsed time, preventing one bad job from retrying forever. The mechanism that stops unbounded retry; the DLQ is where jobs go after the budget is exhausted.

- **Replay** — re-enqueuing dead-lettered jobs after the underlying bug or outage is fixed; safe only when the job is idempotent. The mechanism that makes the DLQ useful rather than just a better-named graveyard.

- **Quarantine** — the act of moving a failing job off the hot queue path so it cannot interfere with healthy jobs, while preserving the job for later inspection. The DLQ is the quarantine zone.

- **Triage** — the operational loop of reading a failed/dead job, classifying it (bad data, outage, bug), and deciding to drop, fix-and-replay, or repair-data-and-replay.

- **Alert threshold** — the metric value or condition that triggers a notification to on-call engineers. For DLQs, should cover both absolute depth (any unexpected arrival) and rate of growth (active ongoing problem).

---

## Going deeper

**Read.** Look up the dead-letter queue or failed-job documentation for the specific queue technology you're using (Sidekiq's "morgue" and retry exhaustion, BullMQ's failed jobs and `moveToFailed`, SQS's dead-letter queue configuration, Kafka's typical dead-letter topic pattern). Every system has a different default behavior — some have no DLQ at all by default, some have one but don't alert on it, some cap the payload size and truncate it. Know what yours does before you rely on it.

**Practice.** Run a replay drill in a staging environment before you need it in production. Deliberately enqueue a job that will fail permanently (a job with an invalid payload, or one that calls a mock downstream that always returns 422). Let it exhaust its retry budget. Confirm it lands in the DLQ with the expected metadata. Then fix the mock, replay the job, and confirm it succeeds. Time yourself doing this. You want the muscle memory so it's not a puzzle during an incident.

**Explore observability.** Set up a dashboard panel that shows DLQ depth over time for each queue in your system. Keep it on the same screen as queue depth and worker throughput. Train yourself to look at DLQ depth as a first-class health signal, not an afterthought. A DLQ that stays at zero is healthy; one with a slow upward trend is a warning.

**Bridge to rung 7.** This lesson treated each job as a single atomic unit: it either succeeds or it fails, and if it fails, it goes to the DLQ. But many real jobs are multi-step sequences: load a record, call an external API, update a database, emit an event. Any one of those steps can fail, and the ones before it may have already produced side effects. A crash between step 2 and step 3 leaves the job in a partially-applied state. Replaying such a job — even with good idempotency on each individual step — requires that the job know where it left off. Rung 7 is about designing jobs so a retry at any point is safe: re-entrant job design, checkpointing, and the more subtle problem of writing to a database and emitting an event in a way that can't go out of sync when the process crashes between those two operations.