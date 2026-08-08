# Lesson 3 — At-Least-Once Is the Default

> **The ack gap is not a bug, it is physics**: every production queue that refuses to drop work will re-deliver jobs whose completion it could not confirm — that is not a design flaw, it is the only honest response to an unreliable world.

**Tier:** Novice  ·  **Lesson handle:** For three real jobs with different effects, a written analysis of what breaks if each runs twice, a blast-radius ranking, and an exhaustive list of every concrete trigger for a second run of the worst one.

---

## Intuition

Picture paying a bill by mailing a check. You write the check, stuff it in an envelope, drop it in the mailbox. Now you wait. You are waiting for one specific thing: the postcard from the payee that says "got it, we applied it." Until that postcard arrives, you are in limbo. You do not know whether the check got lost in transit, whether it arrived but the postcard got lost, whether it is sitting in a pile waiting to be processed, or whether it was applied an hour ago. From where you are standing, all of those outcomes look exactly the same: silence.

What do you do? You have exactly two choices, and neither is comfortable.

**Choice A: assume it arrived.** Do nothing. If the check did get lost, the bill goes unpaid, the service gets cut off, and you find out weeks later when collections calls. You have silently dropped the payment. This is the at-most-once posture: never send twice, accept that some checks disappear.

**Choice B: if you don't hear back in two weeks, send another check.** The second check might arrive as a duplicate — the payee now holds two checks for the same bill and might cash both. You could end up double-charged. This is the at-least-once posture: never lose the payment, accept that sometimes two arrive.

There is no third choice on this planet. A "never lost and never duplicated" guarantee would require perfect, instantaneous, globally-acknowledged communication — which does not exist in a postal system, and does not exist on a computer network either. The Two Generals problem, one of the foundational results in distributed systems, shows this formally: two parties cannot achieve guaranteed agreement over an unreliable channel. The check scenario is just that result wearing civilian clothes.

Every production queue you will ever operate is the postal system. The worker is you. The acknowledgement is the postcard. The queue is the post office holding the bill until it hears back. When the postcard does not arrive — because the worker crashed, was killed, timed out, or the network hiccupped right after the work was done — the queue cannot tell "crash before doing anything" apart from "crash after finishing but before acking." It assumes the worst, the only assumption that keeps it from silently dropping work, and re-delivers the job.

That is at-least-once delivery. Not a bug. Not laziness in queue design. The minimum honest behavior of a system that refuses to silently drop your work.

---

## What's actually happening

### The ack gap

To understand why re-delivery is inevitable, you need to hold a precise mental model of the timeline inside a single job execution. It is a three-act play, and the danger lives in the curtain between acts two and three.

**Act 1: Claim.** The worker pulls a job off the queue. The queue marks that job as "in flight" — hidden from other workers so it is not simultaneously grabbed. This is the moment the worker is on the clock.

**Act 2: Work.** The worker executes the job. It might hit a database, call an external API, send an email, write a file, charge a credit card. Eventually, if everything goes well, the work is done.

**Act 3: Ack.** The worker sends the acknowledgement signal back to the queue. The queue receives it, removes the job from storage, and the job is gone. Done. Safe.

The ack gap is the interval between the last line of Act 2 and the moment the queue records the ack in Act 3. It is not a single atomic moment. The worker must serialize the ack, open a network connection, send a packet, wait for the queue to persist the deletion, and receive the confirmation. Every one of those steps is a place a crash or a network failure can interrupt the sequence.

Here is the asymmetry that forces at-least-once: if the queue sees the ack, the job is gone. If the queue does not see the ack — for any reason, at any point in the gap — the queue has no choice but to treat the job as unfinished. It cannot distinguish "worker crashed before starting" from "worker finished, ack packet dropped." Both look identical from the queue's perspective: silence where an ack should be. And because a missing ack in the "worker crashed before starting" case means real work was never done, the only safe default is to re-deliver.

The queue is making a bet: "I would rather risk a duplicate than risk a silent loss." For most categories of work, this is the right bet. But it is still a bet, and this lesson is about knowing what you are betting with.

```mermaid
sequenceDiagram
    participant W as Worker
    participant Q as Queue
    Q->>W: deliver job (visibility timeout starts)
    W->>W: do the work
    W--xQ: ack lost (crash or network blip)
    Note over Q: timeout expires, no ack seen
    Q->>W: re-deliver same job
```
*The queue cannot distinguish a lost ack from a worker that never started, so it re-delivers either way.*

### The ordinary causes of a second run

Practitioners often talk about duplicates as if they were exotic edge cases requiring precise combinations of hardware failures. They are not. In a moderately busy system, the ordinary conditions of everyday operation produce duplicates at a steady background rate. Here are the most common triggers, each of which you should expect to see in production:

**Worker crash or OOM kill.** The worker process dies — because the operating system ran out of memory and killed it, because the host was terminated, because a bug caused a panic — after the work is done but before the ack completes. The queue's visibility window expires, and the job is re-delivered to another worker. This is the canonical scenario the ack gap was built around.

**Visibility timeout expiry while the original worker still runs.** Nearly every production queue uses a visibility timeout: when a worker claims a job, the job becomes invisible for a configured window (say, thirty seconds, or five minutes). If the ack does not arrive before the window expires, the queue re-delivers. This is the mechanism. The scenario that catches teams off guard is when the original worker is still alive and still executing — the job just took longer than the timeout, or the worker got preempted, or it was waiting on a slow downstream dependency. The queue cannot know the worker is still alive. It sees only the expired window and re-delivers. Now two workers are executing the same job simultaneously. This is the silent double-runner, and it is particularly dangerous because neither worker knows about the other.

**Rolling redeploy or graceful shutdown mid-job.** You push a new version of the worker service. The orchestrator starts draining the old instances. A job was already in progress on an old instance. If the shutdown signal arrives before the job finishes and before the ack lands, the job is returned to the queue or re-delivered after the visibility window. On the next startup, a fresh worker picks it up and runs it again. This happens on every deploy in any system that does not implement fully draining shutdown with unbounded grace periods.

**Producer retried the enqueue.** The producer — the code that puts work onto the queue — is itself often inside a request handler or another job that might fail. If the enqueue call appears to fail (network timeout, transient error), the producer may retry it. If the first enqueue actually succeeded and the error was only in the response acknowledgement, you now have two identical jobs in the queue. Both will run. This is a producer-side duplicate, distinct from consumer re-delivery, but the effect at the worker is identical: the job runs twice.

**Ack-path blip.** The work is done. The worker sends the ack. The ack packet is dropped, the queue's response is dropped, or there is a brief network partition right at that moment. The worker believes it succeeded (or gets an error and panics). The queue never recorded the ack. Job re-delivered. This is rarer than the others but it is not zero in a real datacenter.

**Manual re-enqueue or replay.** An operator or an automated script explicitly re-enqueues a job — perhaps after diagnosing a bug, or as part of a backfill operation, or accidentally. The original run completed successfully. Now the job runs again. This is not a queue infrastructure failure; it is an operational action. But the worker sees it as a perfectly ordinary job and will execute it.

The important insight across all of these: none of them require anything exotic. Worker crashes happen. Deploys happen constantly. Visibility timeouts are configured based on a guess about average job duration that will be wrong for some jobs. Producer retries are standard defensive coding. Ack-path blips happen across any real network. The baseline expectation should be that every job will run at least twice at some point in its lifetime. Not frequently — but not never.

### The three delivery semantics as a spectrum

It helps to think of delivery semantics not as three discrete modes but as a single dial between two failure modes, with a third fictional position that salespeople sometimes add to marketing copy.

**At-most-once: ack before work, accept that drops happen.**

The worker acks the job — tells the queue "I've got this, you can delete it" — before it executes the work. If the worker then crashes, or the work fails, the job is gone. Silently. The queue has already deleted it. No re-delivery. No duplicate. But also: no second chance.

This is the right choice for a narrow category of work where the cost of a duplicate is catastrophic and the cost of a drop is acceptable. A few examples: logging a metric that is only approximate anyway; sending a real-time notification that is stale by the time it would be retried; triggering a cache warm that the next request will re-trigger naturally. In all of these, dropping an occasional job causes a cosmetic or temporary degradation, while a duplicate could cause a real problem.

In practice, at-most-once is rare in backend systems because most work actually matters. When a job is dropped silently, there is no error, no alert, no log entry from the queue (the queue deleted it). You find out days later when a customer complains that the thing never happened.

**At-least-once: ack after work, accept that repeats happen.**

The worker acks only after successfully completing the work. If anything goes wrong before the ack lands — crash, timeout, network blip — the queue re-delivers. The job may run more than once. But it will never be silently dropped.

This is the default for almost every production queue in use today — Redis-backed queues (BullMQ, Sidekiq), database-backed queues (Delayed Job, Good Job, pg-boss), managed brokers (SQS, RabbitMQ, Pub/Sub). The default configuration of these systems is at-least-once. They are designed this way because silent loss is generally considered worse than a duplicate, under the assumption that you will design your jobs to handle being repeated.

That assumption is the entire motivation for rung 4 of this guide.

**Exactly-once delivery: the myth.**

Some queue providers claim to offer exactly-once delivery. This claim is, at best, misleading, and at worst, a guarantee that does not survive contact with the real world.

The Two Generals problem establishes that no system across an unreliable network can guarantee that both parties agree on whether something happened. To deliver a message exactly once, the queue and the worker would need to atomically, in one uninterruptible operation, both delete the job and confirm the work was done. That operation would require a distributed transaction that is itself subject to partial failure. You push the problem one level down. The semantics may be implemented with very small windows of duplicates, or with deduplication on the consumer side, but the underlying delivery channel still delivers at-least-once. The "exactly-once" label describes the appearance, not the mechanism.

Do not design your system assuming the queue will give you exactly-once delivery. If a vendor promises it, read the fine print carefully. The window of duplicates may be small, but the guarantee is always conditional on something your code cannot verify.

The correct goal — which rung 4, 7, and 9 build toward — is "effectively-once": at-least-once delivery combined with idempotent processing and deduplication so that even when a job runs twice, its effect lands only once. That is achievable. Exactly-once delivery, in the pure sense, is not.

### Why teams choose at-least-once on purpose

Given that at-least-once requires your jobs to be designed for repetition, you might ask: why not just use at-most-once everywhere and avoid the whole problem? The answer is that the failure modes are not symmetric.

When a job runs twice, you usually know something went wrong, because either the job itself errors out on the second run (unique constraint violation, "already exists" response) or the duplicate produces a visible side effect that shows up in monitoring, customer support tickets, or data anomalies. The duplicate is a signal. You can investigate it. You can sometimes even auto-detect and suppress it.

When a job is silently dropped, you know nothing. There is no error. There is no log from the queue. The job is gone and the work did not happen. A user's order confirmation was never sent. A payment was never processed. An account was never provisioned. These failures are discovered late, usually by the affected customer, usually after the window for easy remediation has closed.

This asymmetry — "noisy duplicate vs. silent drop" — is why at-least-once is the default. Most teams, most of the time, prefer a system that fails loudly over one that fails silently. A duplicate they can detect and handle. A silent loss is a hole in the floor they may not find for weeks.

There is one more reason at-least-once wins by default: the alternative requires you to trust every layer of your infrastructure to behave correctly under pressure. At-most-once is only safe if the "drop" is truly acceptable. In most business-critical workflows, it is not. The moment you have a job that must not be lost, you have chosen at-least-once, whether you said so explicitly or not.

---

## The workflow (copy this)

This workflow is how you analyze a set of jobs before deciding how much protection they each need. It takes about thirty minutes when you first do it and pays for itself the first time a job re-runs in production and nothing breaks.

**Step 1: List every job type in your system.**

Pull up your job class files, your worker definitions, your sidekiq.yml or bullmq queue config — wherever your jobs are registered. Write down the name of each one. If you have twenty job types, you will apply this workflow to all twenty. For now, we will work with three representative jobs as practice.

**Step 2: For each job, ask one question: "What happens if this runs twice?"**

Not "what are the odds it runs twice" — that question leads you to minimize the risk and underinvest in protection. Ask the consequence question. Think through the concrete outcome: what state does your database end up in, what emails were sent, what charges were made, what external APIs were called. Write two to four sentences describing the outcome.

Be specific. "Nothing bad" is not an acceptable answer. If you write "nothing bad," you have not thought about it hard enough. Every job that writes to a database, calls an API, or sends a message has a consequence for running twice. State it explicitly.

**Step 3: Classify the damage.**

Once you have the consequence described, classify it into one of four buckets:

- **Benign**: the second run produces no user-visible effect. The state ends up identical. Example: a job that recomputes a denormalized count from source-of-truth data — the count is the same whether the job ran once or twice.
- **Cosmetic**: the second run produces a visible but non-harmful effect. Example: a duplicate welcome email arrives in the user's inbox an hour after the first. Annoying; not a financial or security problem.
- **Harmful**: the second run causes a concrete user-visible problem with business consequences. Example: a duplicate email campaign fires and a segment of users receives the same promotional email twice in one hour. Churn risk, unsubscribes, damage to sender reputation.
- **Severe**: the second run causes direct financial, security, or data-integrity harm. Example: a duplicate payment charge runs and the customer is billed twice. A duplicate account-creation job creates a shadow account. A duplicate inventory decrement leaves stock counts negative.

**Step 4: Rank by blast radius.**

Sort your jobs from lowest blast-radius to highest. The ranking tells you where to invest engineering effort in idempotency (rung 4), checkpointing (rung 7), and deduplication (rung 9). A job ranked "benign" can ship and be revisited later. A job ranked "severe" needs idempotency work before it goes to production.

**Step 5: For your highest-blast-radius job, enumerate every concrete trigger for a second run.**

This is the most important step. Pick the job you ranked "severe" (or "harmful" if you have no severe ones). Now list every specific, concrete scenario in which this job could run a second time. Do not stop at "worker crash." Go through each cause described in the "ordinary causes" section above and ask whether it applies to this job in your specific infrastructure. Add any system-specific causes you know about (your deploy process, your use of spot/preemptible instances, your queue's visibility timeout setting, your producer's retry logic).

This list is your threat model for that job. It is also the checklist you will use in rung 4 to verify that your idempotency implementation actually defends against each trigger.

---

## Produce the artifact

The artifact for this lesson is a duplicate-impact and trigger table. Here is the template. Fill one row per job, then write the trigger list for the worst job below the table.

```
## Duplicate-Impact Analysis

| Job Name            | What breaks if it runs twice?                          | Damage class | Blast radius |
|---------------------|--------------------------------------------------------|--------------|--------------|
| <job-name-1>        | <2-4 sentence description of the duplicate outcome>    | Benign / Cosmetic / Harmful / Severe | Low / Medium / High / Critical |
| <job-name-2>        | <2-4 sentence description of the duplicate outcome>    | Benign / Cosmetic / Harmful / Severe | Low / Medium / High / Critical |
| <job-name-3>        | <2-4 sentence description of the duplicate outcome>    | Benign / Cosmetic / Harmful / Severe | Low / Medium / High / Critical |

Blast-radius ranking (worst to best): <job-name-X> > <job-name-Y> > <job-name-Z>

## Trigger Enumeration for: <worst-job-name>

Every concrete scenario that could cause this job to run a second time:

1. Worker process crash (OOM kill, unhandled panic, host termination) after work completes but before ack lands.
2. Visibility timeout expires while original worker is still alive and running — job re-delivered to a second worker, two simultaneous runs.
3. Rolling deploy: old worker instance receives SIGTERM mid-job, job is returned to queue or re-delivered after timeout expiry on new worker.
4. Producer-side retry: enqueue call returned a timeout or error; producer retried; first enqueue had actually succeeded — two identical jobs now in queue.
5. Ack packet dropped or queue response lost after worker completes work — queue never records the ack, re-delivers.
6. Manual replay by an operator during an incident investigation, unaware the original run completed.
7. [Add any system-specific causes: spot instance preemption, network partition window, queue client auto-reconnect retry, etc.]
```

**Worked example** (use this as calibration, then do your own jobs):

```
## Duplicate-Impact Analysis

| Job Name                   | What breaks if it runs twice?                                                                                                                                                              | Damage class | Blast radius |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|--------------|
| recompute_follower_count   | The job reads the followers table and writes a cached count. Running twice produces the same result both times: the count is overwritten with the same correct value. No visible effect.     | Benign       | Low          |
| send_weekly_digest_email   | The user receives two identical digest emails within minutes. Confusing and annoying; not a financial or security problem, but increases unsubscribes and damages sender reputation at scale. | Harmful      | Medium       |
| process_payment            | The payment processor is called twice with the same amount. If the processor does not deduplicate, the customer is charged twice. Financial harm, chargeback risk, support escalation.       | Severe       | Critical     |

Blast-radius ranking (worst to best): process_payment > send_weekly_digest_email > recompute_follower_count

## Trigger Enumeration for: process_payment

Every concrete scenario that could cause this job to run a second time:

1. Worker process crash (OOM, panic, host termination) after the payment API call returns success but before the ack reaches the queue — queue re-delivers.
2. Visibility timeout (e.g., 30 s) expires while the payment API call is taking longer than expected (network slowness, payment processor latency spike) — queue delivers to a second worker; both workers complete the API call.
3. Rolling deploy sends SIGTERM to the worker mid-job; if the payment call already completed, the job is not acked and is re-delivered on startup.
4. The order service retried the enqueue after receiving a 504 from the queue service — the first enqueue succeeded but the response was lost; two identical process_payment jobs now in the queue.
5. Ack response from the queue was dropped due to a brief network partition right after work completed; worker panicked; queue re-delivered.
6. An operator ran a one-off script to replay "stuck" payment jobs during an incident, not realizing the job had completed successfully before getting stuck in a failed-ack state.
7. Worker is running on a spot instance that was preempted after the payment API returned but before the ack landed; new instance picks up the job.
```

---

## Pitfalls

**Pitfall 1: Assuming your queue is exactly-once because the docs say "reliable."**

The tell: you see "reliable delivery" or "durable queue" in the vendor documentation and conclude that duplicates are not something you need to design for.

Fix: Read for the specific phrase "exactly-once delivery" and then read the fine print immediately following it. "Reliable" means the queue persists jobs to disk and does not lose them on crash — it says nothing about whether the job runs once or twice. Almost every "reliable" queue achieves reliability via at-least-once: jobs are persisted and re-delivered until acked. Durability and exactly-once are different properties. Assume at-least-once unless the documentation explicitly explains the deduplication mechanism in detail, including its failure modes.

**Pitfall 2: Treating duplicates as rare edge cases instead of routine background noise.**

The tell: your incident retrospective includes the phrase "the job ran twice, which we didn't think was possible."

Fix: Change your mental model before you write the first line of a new job. Duplicates are not a 1-in-a-million event caused by simultaneous hardware and network failures. They are a background rate produced by ordinary operations: every deploy, every slow job, every producer retry, every spot-instance preemption. Design every job to handle a second run as a matter of course, not as a defensive measure against unlikely scenarios.

**Pitfall 3: Conflating producer retries with consumer re-delivery and treating them as the same thing.**

The tell: you added retry logic to your job processor but never added it to your enqueue call — or vice versa — under the assumption that "retries" covers the whole problem.

Fix: Recognize that there are two distinct origins of duplicate jobs. Consumer re-delivery happens when the queue re-delivers a job because it did not receive the ack. Producer retry happens when the producer enqueues the same job more than once because the enqueue call appeared to fail. Both result in a job running twice, but they require different defenses. Consumer re-delivery is handled by idempotent job processing (rung 4). Producer retry requires either idempotent enqueue semantics (deduplication at the queue level by job ID) or producer-side deduplication (the producer checks whether the job was already enqueued before enqueuing again). You need both, not one or the other.

**Pitfall 4: Ignoring the visibility timeout as a source of silent double-runs.**

The tell: you set the visibility timeout to thirty seconds because that sounded reasonable, and you have never thought about it again.

Fix: The visibility timeout is the single most common source of silent simultaneous duplicate runs in production systems. When the timeout is shorter than the job's actual execution time — which can happen for any job under load, slow dependencies, or GC pauses — the queue re-delivers to a second worker while the first is still running. This is particularly dangerous because neither worker errors; both log a successful completion. You will not see this in your error tracking. You will see it in your data: two rows where one should be, two charges, two emails. Set visibility timeouts to something meaningfully longer than the p99 execution time of that job class. Monitor execution duration. Adjust timeouts when the distribution changes.

**Pitfall 5: Believing a successful run means the job won't run again.**

The tell: after you see a successful completion log, you mark the investigation closed. Later a duplicate effect is found.

Fix: A successful run is not a guarantee of finality. The ack still has to land. After a successful run, the job is in the ack gap until the queue records the deletion. If anything goes wrong in that window, the job re-runs. Additionally, a successful run does not prevent a producer retry from enqueuing a fresh copy of the same work. Treat "job completed successfully" and "job will not run again" as separate facts that require separate verification. The only thing that ensures a job will not run again is: (a) the queue has recorded the ack and removed the job, and (b) no producer will re-enqueue it. You typically cannot verify (a) from inside the job itself.

---

## Terms used

- **Acknowledgement (ack)** — the signal a worker sends after finishing a job so the queue can delete it; the gap between doing the work and the ack landing is why crashes cause re-delivery.

- **At-least-once** — delivery that never drops a job but may run it more than once; the default for almost every production queue.

- **At-most-once** — delivery that acknowledges before doing the work, so a crash drops the job but never repeats it.

- **Blast radius** — how much damage a wrong outcome (here, a duplicate run or a failure) causes; used to prioritize which jobs need the most protection.

- **Delivery semantics** — the guarantee a queue gives about repetition: at-most-once, at-least-once, or the mythical exactly-once delivery.

- **Exactly-once delivery** — the (impossible over an unreliable network) guarantee that a message is delivered once and only once; see Two Generals problem.

- **Re-delivery** — the queue handing the same job to a worker again because it couldn't confirm completion.

- **Visibility timeout** — the interval a claimed job is hidden from other workers; if the worker doesn't ack in time the job is re-delivered, a common silent duplicate source.

---

## Going deeper

**Read:** Look up the delivery guarantee section in the documentation for your specific queue broker — whether that is SQS, RabbitMQ, BullMQ, Sidekiq, or pg-boss. Find where it describes what happens when the worker fails to ack within the visibility or ack timeout. Notice whether it uses the phrase "at-least-once" explicitly or describes the same behavior without naming it. Read the section on visibility timeout configuration and what value it defaults to.

**Practice:** Take the duplicate-impact table you produced as your artifact and schedule a thirty-minute review with whoever owns each job class. Walk through the "what if this runs twice" question for every job type on your list, not just the three you used for the exercise. You will almost certainly find at least one job ranked "severe" that currently has no idempotency protection.

**Bridge to rung 4:** You now know that at-least-once is the default, that duplicates have ordinary causes, and that some of your jobs produce real harm if they run twice. The natural next question is: if you cannot stop the queue from re-delivering, what do you do? The answer is that you make the work itself safe to repeat. Rung 4 introduces idempotency — the property that running an operation more than once has the same effect as running it once — and the specific mechanics of idempotency keys, naturally-idempotent writes, and atomic key recording that turn a dangerous job into a safe one.
