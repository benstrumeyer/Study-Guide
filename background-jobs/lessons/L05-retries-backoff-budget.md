# L05 — Retries, Backoff, and the Retry Budget

> **The job isn't done when it fails the first time**: designing retry behavior deliberately — classifying failures, spacing retries with exponential backoff and jitter, capping total attempts, and threading a per-run timeout through it all — is what separates a resilient pipeline from one that either gives up too fast or hammers a struggling system into the ground.

**Tier:** Intermediate  ·  **Lesson handle:** A retry-policy spec for one real job: error classification table, backoff schedule with jitter, max attempts and/or total-time budget, per-run timeout, and a sentence tying its safety to idempotency.

---

## Intuition

Picture a residential street on a Sunday afternoon. You need to pick up a package from a neighbor who isn't always home. You walk to the door and knock. No answer. What do you do?

A naive approach: knock again immediately. Still no answer. Knock again. Again. Again — twenty times in the next ten seconds, hand bruised, increasingly annoyed. That's a fixed-interval retry loop with no spacing, and it's the system equivalent of hammering a database that just went momentarily unavailable.

A thoughtful approach: if there's no answer after a few seconds, you wait a bit before trying again. First you wait a minute. Then two. Then four. Each unanswered knock suggests the person is genuinely not home right now, and waiting longer respects that. This is exponential backoff — the gap between attempts grows, giving the situation room to change.

But here's the thing: you also know when to stop. If you've knocked five times over forty minutes and nobody has answered, you don't knock a sixth time. You leave a note and come back tomorrow. That's the retry budget — a hard ceiling that prevents you from circling the block indefinitely.

Now imagine it's not just you. There was a neighborhood power outage while everyone was at a street festival, and fifty people all got home at 3:07 PM to find packages on their porches. Every one of them tries to call the delivery company at 3:08 PM. The phone lines collapse. The company's systems, just recovering, get flattened by the synchronized wave of calls. This is the thundering herd — many clients retrying at the same instant and re-overwhelming the thing that just got back on its feet.

The fix is jitter: before each retry, you wait a random amount of time somewhere within the backoff window, not exactly at the boundary. If fifty people each wait a random interval between one and four minutes, their calls spread out across the recovery window instead of spiking at the same instant.

There is also one more thing to understand about the door. If the door is bricked up — if there is literal concrete where the mail slot used to be — no amount of knocking will ever work. Knocking on a bricked-up door is a permanent failure: you already know the answer, and burning your retry budget on it just delays the inevitable and wastes everyone's time. Recognizing the bricked-up door and not knocking at all is called fail-fast.

Finally, even a single knock has a limit. You don't stand at the door indefinitely waiting for an answer; if nobody responds within a few seconds of a knock, you decide nobody heard it. That per-knock patience is the job timeout — and if you don't set it correctly, you might start walking away while someone is still shuffling to the door, causing them to answer a knock that's already been re-delivered to someone else.

Everything in this lesson flows from that street. Classifying the failure, spacing the attempts, randomizing the timing, bounding the total effort, and setting a per-attempt patience — these are the five dials you tune to build a retry policy that's respectful of its dependencies and honest about its limits.

---

## What's actually happening

### Transient vs permanent failures

Not all failures are the same, and treating them the same is one of the most expensive mistakes in a job system.

A **transient failure** is one that a later retry has a real chance of succeeding past. The downstream database was momentarily overwhelmed and returned a connection timeout. A third-party API sent a 503 Service Unavailable with a `Retry-After` header. A distributed lock acquisition timed out because another worker held it for a few extra seconds. A rate-limit 429 response means the dependency is up but you're going too fast. In every one of these cases, the error carries implicit information: "not right now, but try again shortly." Retrying is the correct behavior.

A **permanent failure** is one where no amount of retrying will change the outcome. The job payload references an order ID that was deleted. The job tries to charge a credit card that has been reported stolen — the payment processor returns a definitive decline, not a temporary one. The job tries to send an email to an address that doesn't exist and the mail server returns a hard bounce. A schema validation error means the payload itself is malformed. A 400 Bad Request (as opposed to a 500) from a well-behaved API means the request will always be invalid.

The critical discipline here is: **classify every error type your job can encounter before you configure the retry policy, and fail fast on permanent errors.** Retrying a permanent error is pure waste. It burns your retry budget, delays the job landing in the dead-letter queue (DLQ) where a human can look at it, and can — in the case of payment processing or email delivery — produce confusing state. Rung 6 covers the DLQ in depth; for now, understand that the retry policy needs a clear partition: "if this error type, retry; if that error type, fail immediately and let the DLQ handle it."

A useful heuristic for HTTP-based dependencies: 5xx errors are almost always transient (server-side problem), 4xx errors are almost always permanent (client-side problem — your job sent something wrong). There are exceptions: 429 (rate limit) is a transient 4xx, and a 502/504 from a gateway might hide a transient or permanent problem behind an opaque status. Build your classification based on the real behavior of each dependency, not just the status code range.

For non-HTTP failures — database errors, message-broker errors, third-party SDK exceptions — the same logic applies. Most SDKs have distinct error types for "temporary connectivity issue" versus "the resource you asked for doesn't exist." Read the error documentation for every dependency your job touches, and map each error type to either `retry` or `fail-fast` in a table you can point at.

### Exponential backoff

Once you've established that an error is transient, the next question is: when do you retry?

The naive answer is "immediately." This feels right — fast retries mean fast recovery. But it's wrong for most failures. If the downstream service is overwhelmed or in the middle of a restart, retrying immediately just adds to the load it's struggling with. You're not helping it recover; you're prolonging the outage.

Exponential backoff is the standard solution. Instead of retrying after a fixed interval (say, every 5 seconds regardless of how many times you've already tried), you double the wait after each failure:

- Attempt 1 fails → wait 1 second
- Attempt 2 fails → wait 2 seconds
- Attempt 3 fails → wait 4 seconds
- Attempt 4 fails → wait 8 seconds
- Attempt 5 fails → wait 16 seconds

The idea is that each failure is evidence the dependency needs more time. The growing gap gives it progressively more room to recover. It also means your total retry budget — the sum of all wait times plus execution time — stays bounded. If you're only doing five attempts with a base of one second and a doubling factor, the total elapsed time for all waits is about 31 seconds. That's predictable, which lets you reason about job latency in the worst case.

You can also cap the maximum wait interval. There's no reason to wait 512 seconds (8+ minutes) for attempt ten when waiting 60 seconds probably covers any realistic recovery scenario. A cap of 30–60 seconds on the per-attempt wait is common. The growth still accelerates the early intervals where it matters most, but you don't end up with jobs that sit idle for hours between late-stage attempts.

The choice of base interval and multiplier depends on what you know about the dependency. A database restart typically takes 5–30 seconds. A rate-limited API might need a full minute before you're under the rate limit again. A third-party service that publishes its own `Retry-After` header is telling you exactly how long to wait — honor it rather than computing your own interval. When in doubt, start conservatively (longer waits) and tighten based on observed recovery times in production.

### Jitter

Exponential backoff solves one problem — giving the downstream room to recover — but it creates another if you have many workers running the same job type.

Consider an outage that affects 500 jobs simultaneously. They all fail at roughly the same instant. Without jitter, they all schedule their first retry for approximately one second later. All 500 arrive at once. The dependency, just coming back up, gets hammered by 500 simultaneous requests and may fail again. This is the thundering herd.

Jitter is the countermeasure. Instead of retrying at exactly `delay` seconds, you retry at a random time within `[0, delay]` seconds (or within some other range, like `[delay/2, delay]`). The 500 jobs that failed together now scatter across the retry window. The dependency sees a smooth ramp of requests as jobs trickle through the window, rather than a synchronized spike.

A commonly discussed pattern is "full jitter": choose the delay uniformly at random between zero and the computed exponential delay. Another is "decorrelated jitter": each attempt's delay is computed from a random interval relative to the previous attempt's actual delay, which tends to produce a gentler distribution without long tails. Both are demonstrably better than either fixed intervals or un-jittered exponential backoff when multiple clients are involved.

For a single job that only ever has one concurrent instance, jitter matters less — there's no other instance to synchronize with. But in practice, job systems run many workers, and during an outage many job types can fail simultaneously. Building jitter in as a default is cheap insurance.

```python
def next_delay(attempt, base=1, cap=60):
    exp = min(cap, base * (2 ** attempt))
    return random.uniform(0, exp)  # full jitter
```

### The retry budget

Backoff and jitter control the shape of the retry curve. The retry budget controls where it stops.

A retry budget has two common forms:

**Max attempts**: the job is tried at most N times. After the Nth attempt fails, the job is declared failed and (if configured) moved to the DLQ. This is simple to reason about and simple to configure.

**Max elapsed time**: the job is retried until a total wall-clock time limit is reached. If the job was enqueued at 14:00:00 and the total-time budget is 30 minutes, no further retries are started after 14:30:00. This form is useful when you care more about the business deadline ("this order confirmation must be sent within 30 minutes of the order being placed") than about the number of attempts.

In practice, many systems use both: max attempts as a primary control and max elapsed time as a safety net, or vice versa. A job might be configured to retry up to 10 times, but never for more than 2 hours total, whichever limit is hit first.

What matters is that some limit exists. **Infinite retries are not a safety net; they are a permanent tax.** A job that retries forever on a dependency that never comes back creates a queue that grows without bound, worker processes that spend all their time on a dead job, and no observable signal that anything is wrong. The retry budget is what converts a transient problem into an explicit, observable state (the DLQ) that a human or an automated system can act on. Without it, the failure mode is invisible and the job just circulates in the system forever.

How do you pick the numbers? Start from the business requirement. If the job sends an order confirmation email, ask: after how many hours is a failed email confirmation a business problem that needs a human to look at? That's your max elapsed time. How many retries does it take to cover the realistic transient failure scenario (a database restart, a third-party blip)? That's your max attempts. Tune from there based on observed production failures.

### Timeout interplay

Every job run should have a per-run timeout: a maximum duration for a single execution, after which the queue presumes the worker is stuck and re-delivers the job. This is sometimes called the visibility timeout (on pull-based queues that hide a claimed job) or simply the job timeout.

The timeout and the retry policy interact in important ways, and getting the interaction wrong is a common source of silent duplicate runs.

If the timeout is **too short** — shorter than the job genuinely needs to complete — the queue will mark the job as timed out and re-deliver it while the original worker is still mid-execution. Now you have two workers running the same job concurrently. Neither knows about the other. If the job is idempotent, this is annoying but not catastrophic; both will complete the same effect and the second one will detect the first's result and become a no-op. If the job is not idempotent, you have a serious problem. We return to this in the idempotency section below.

If the timeout is **too long** — say, 30 minutes for a job that usually takes 5 seconds — a genuinely wedged worker (one that has crashed silently, lost its database connection and is spinning, or is blocked on a lock that will never be released) will hold the job for half an hour before re-delivery. This directly inflates the end-to-end latency of the job in the failure case, and delays the downstream user or system that's waiting on the job's side effect.

The practical approach: set the timeout to the 99th percentile of the job's observed execution time, plus a meaningful safety margin (say, 50–100%). If P99 is 8 seconds, set the timeout to 15 seconds. Monitor the job's execution time distribution and adjust if it drifts. If the job has inherently variable execution time (it processes payloads of different sizes), set the timeout based on the worst-case realistic payload, not the average.

There's a second interaction: if a transient failure happens inside the job — say, a database query times out — the job may handle that error and exit cleanly, letting the queue's retry policy kick in with proper backoff. But if the job instead hangs (the database query blocks indefinitely), neither the job nor the queue's retry policy triggers; you're waiting for the per-run timeout to fire. In high-stakes jobs, it's worth setting timeouts at the dependency-call level as well — not just on the job itself — so that hangs at the network layer don't silently absorb the entire per-run timeout budget.

### Why this requires idempotency

All of the above — backoff, jitter, budgets, timeouts — is scaffolding for a fundamental truth: retrying a job means running it more than once.

If running the same job twice produces the same net effect as running it once, retries are safe. If running it twice charges a customer twice, sends two emails, creates two records, or emits two events downstream — retries are a source of bugs, not a safety feature.

Rung 4 covers idempotency in depth: idempotency keys, naturally idempotent operations, and the mechanics of recording the key atomically. The point to anchor here is that **the retry policy you design in this lesson is only valid if the job it governs is idempotent.** Every decision about how aggressively to retry — how many attempts, how short the timeout — implicitly assumes that a second (or third, or fifth) run of the job is safe.

When you write the retry-policy spec (the artifact for this lesson), the final line is a plain-English statement tying the policy's safety to the job's idempotency mechanism. That forces the policy author to confirm the guarantee exists before they apply the retry parameters. If the guarantee doesn't exist, the correct action is to make the job idempotent first, then configure the retry policy — not to configure retries and hope.

There is also a subtler point about the interaction between retries and partial execution. A job that is ten steps long and fails on step seven has already completed steps one through six. When it retries, it runs all ten steps again. If steps one through six are not idempotent, the retry corrupts data. The retry policy assumes idempotency at the step level, not just the job level. This becomes the central subject of rung 7 (re-entrant multi-step jobs and checkpoints); for now, flag it as a requirement when specifying the policy.

---

## The workflow (copy this)

Follow these six steps every time you add or change a retry policy for a job.

**Step 1: Enumerate every error type the job can encounter.**

List every failure mode: network timeouts to dependencies, database errors, third-party API responses, lock acquisition failures, payload validation failures, resource-not-found errors. For each one, write down the signal (error type, HTTP status, exception class) and answer the question: "Will retrying this ever produce a different result?"

**Step 2: Classify each error type as transient or permanent.**

For each item in the list, mark it `retry` or `fail-fast`. Transient: timeout, 503, 429, rate limit, temporary lock conflict, transient network error. Permanent: 400 bad request, 404 resource not found, hard validation failure, definitive payment decline, hard email bounce. Document the classification — this list becomes the source of truth for your error-handling code.

**Step 3: Pick a backoff curve.**

Choose a base interval and a multiplier. A base of 1–5 seconds with a doubling multiplier is a common starting point. Decide on a max per-attempt wait cap (30–60 seconds is typical). If a dependency publishes a `Retry-After` header, plan to use it; exponential backoff is the fallback for dependencies that don't.

**Step 4: Add jitter.**

Decide on a jitter strategy. Full jitter (uniform random between 0 and the computed delay) is simple and effective. Confirm the retry library or queue framework you're using supports jitter natively, or plan to compute it yourself before scheduling the next attempt.

**Step 5: Set the retry budget.**

Choose max attempts, a max elapsed time, or both. Anchor the choice in the business requirement: when does a still-failing job need a human to look at it? Document what happens when the budget is exhausted — by default, the job should land in a monitored DLQ.

**Step 6: Set the per-run timeout.**

Measure the P95–P99 execution time of the job (or estimate it for a new job based on the slowest dependency call). Add a safety margin of 50–100%. This is your job timeout. Confirm it's longer than the longest realistic single run, but short enough that a wedged worker doesn't hold the job for an unreasonable time. Also confirm the timeout is shorter than the retry budget's max elapsed time — otherwise the budget expires before a timed-out run even gets a chance to be re-delivered.

**Step 7: Confirm idempotency covers the repeats.**

Write one sentence naming the idempotency mechanism that makes multiple runs safe (idempotency key stored in a dedup table, naturally idempotent upsert, etc.). If you can't write this sentence, stop — the job needs to be made idempotent before this policy goes to production.

---

## Produce the artifact

The retry-policy spec for a job. Copy and fill in one per job type:

```
## Retry Policy Spec — <JobName>

### Error classification

| Error / signal                        | Type      | Action       |
|---------------------------------------|-----------|--------------|
| <e.g. DB connection timeout>          | Transient | Retry        |
| <e.g. 503 from PaymentGateway>        | Transient | Retry        |
| <e.g. 429 with Retry-After header>    | Transient | Retry (honor header) |
| <e.g. 400 invalid card number>        | Permanent | Fail-fast    |
| <e.g. 404 order not found>            | Permanent | Fail-fast    |
| <e.g. payload schema validation fail> | Permanent | Fail-fast    |

### Backoff schedule

- Base interval:      <e.g. 2 seconds>
- Multiplier:         <e.g. 2× (exponential doubling)>
- Max per-attempt wait: <e.g. 60 seconds>
- Example schedule:   2s, 4s, 8s, 16s, 32s, 60s, 60s, ...
- Jitter:             Full jitter — each wait is uniform random in [0, computed_delay]
                      (or: honor Retry-After header when present, fall back to schedule)

### Retry budget

- Max attempts:       <e.g. 8>
- Max elapsed time:   <e.g. 30 minutes from first enqueue>
- Budget exhausted:   Move to dead-letter queue (DLQ); alert on-call

### Per-run timeout

- Observed P99 execution time: <e.g. ~6 seconds>
- Timeout:                     <e.g. 15 seconds>
- Rationale:                   <e.g. covers the P99 plus network variance; wedged workers
                                released before the next retry window opens>

### Idempotency guarantee

<One sentence, e.g.: "Each run of SendOrderConfirmation is idempotent because the job
checks and writes an idempotency key of (order_id + 'confirmation') in a dedup table
inside the same database transaction as the email-sent status flag, so any concurrent or
replayed run detects the completed state and exits without re-sending.">
```

---

## Pitfalls

**Pitfall 1: Retrying permanent errors**

The tell: a job for a deleted record or a malformed payload retries the maximum number of times before landing in the DLQ. The job's failure logs show the same definitive 404 or 400 on every attempt. The retry budget is drained on work that was never going to succeed.

Fix: build the error classification table before writing retry logic. Any error that signals "this request is intrinsically wrong" must be caught explicitly and converted into an immediate fail-fast exit, bypassing the retry policy entirely. In most job frameworks, this means raising a specific "non-retryable error" type or marking the job as permanently failed in the exception handler.

**Pitfall 2: Fixed-interval retries that synchronize into a herd**

The tell: after a downstream outage, the service recovers for a few seconds and then crashes again in a regular wave pattern. Metrics show spikes of inbound requests from background jobs at exact multiples of the retry interval.

Fix: replace fixed-interval retries with exponential backoff. The growing interval means job cohorts that failed together naturally spread out over the increasing windows. Add jitter as a second layer of protection.

**Pitfall 3: No jitter on exponential backoff**

The tell: even with exponential backoff, you see request spikes at 2s, 4s, 8s after a shared failure event. The intervals are growing, but the spike shape is still there. A recovering dependency sees a large spike, partially fails again, and the jobs all reschedule from that new failure time — still in lockstep.

Fix: add jitter. Full jitter (uniform random in [0, delay]) is easy and effective. If the queue framework doesn't support it natively, compute the actual wait time before scheduling the retry rather than passing the raw backoff interval.

**Pitfall 4: Unbounded retries (no retry budget)**

The tell: a job that depends on a permanently-degraded third-party service has been retrying for days. The queue depth shows thousands of accumulated instances of this job type. Workers are spending the majority of their time on this job, starving other job types. Alerts have not fired because the job has never formally "failed."

Fix: set a max attempts and/or max elapsed time. Choose the budget based on the longest realistic transient outage you need to survive. Everything beyond that threshold is no longer a "transient failure" — it's a permanent situation that needs human attention, and the DLQ is the right place for it.

**Pitfall 5: A job timeout shorter than the job's actual execution time**

The tell: jobs that complete successfully are being re-delivered and double-processed. Worker logs show two workers completing the same job within seconds of each other. The job's idempotency key prevents a visible double-effect, but the doubled execution shows up as unexpectedly high worker load.

Fix: measure the real execution time distribution of the job (P95, P99). Set the timeout to comfortably exceed the P99. For new jobs, instrument the first few hundred runs in production and adjust the timeout before a high-traffic event. If the job has inherently bimodal execution times (fast for small payloads, slow for large), consider splitting it into separate job types with separate timeout configurations.

**Pitfall 6: Retrying a job that is not idempotent**

The tell: customers report duplicate charges, duplicate emails, or duplicate records appearing after periods of instability. The incidents correlate with retry events. The engineering post-mortem finds that the job sends an external API call or writes an unbounded insert with no idempotency key.

Fix: make the job idempotent before configuring any retry policy. The tools are in rung 4: assign a stable idempotency key, record it in a dedup store in the same transaction as the side effect, and make every retry check the key first. If making the job idempotent is temporarily infeasible, disable retries (set max attempts to 1) and accept that transient failures will land directly in the DLQ — a worse outcome than retrying, but far better than multiplying effects.

---

## Terms used

- **Transient failure** — a temporary error (timeout, 503, rate-limit, brief lock conflict) that a later retry has a real chance of succeeding past; the downstream situation may change.

- **Permanent failure** — an error that retrying will never fix: a 400 bad request, a 404 for a deleted resource, a hard validation failure, a definitive payment decline; the correct action is fail-fast, not retry.

- **Exponential backoff** — a retry spacing strategy that doubles (or otherwise multiplies) the wait between successive attempts, giving a struggling dependency progressively more time to recover.

- **Jitter** — randomized variation added to retry delays so that many simultaneously-failed jobs don't retry in lockstep and stampede a recovering dependency; the simplest form is choosing uniformly at random between zero and the computed delay.

- **Thundering herd** — the pattern where many jobs or clients retry at the same instant and collectively re-overwhelm a dependency that had just recovered; caused by synchronized retry intervals and prevented by jitter.

- **Retry budget** — a hard ceiling expressed as max attempts and/or max elapsed time, after which a still-failing job is declared exhausted and moved to the dead-letter queue; prevents a failing job from retrying indefinitely.

- **Max attempts** — the upper bound on the number of times a job will be tried before the retry budget is declared exhausted.

- **Job timeout** — the maximum duration allowed for a single execution of the job; if exceeded, the queue re-delivers the job on the assumption the worker is stuck; must be longer than the job's realistic execution time and shorter than the retry budget's elapsed limit.

- **Fail-fast** — the behavior of exiting immediately on a permanent error, bypassing the retry policy entirely, so the job lands in the DLQ without wasting retry budget on work that can never succeed.

- **Idempotency** — the property of an operation such that running it more than once produces the same net effect as running it once; a prerequisite for any retry policy to be safe.

- **Idempotency key** — a stable identifier (order ID, request UUID, hash of inputs) that names a unit of work so duplicate or replayed runs can be detected and made into no-ops.

- **Dead-letter queue (DLQ)** — the holding pen a job lands in after exhausting its retry budget; must be monitored and replayable so engineers can inspect failures and re-enqueue jobs after fixing the underlying cause.

---

## Going deeper

**Read:**

- The AWS Architecture Blog post "Exponential Backoff and Jitter" (2015) coined several of the jitter strategies referenced in production systems today (full jitter, decorrelated jitter). It includes mathematical analysis of each strategy's queue depth behavior — worth reading to understand why the choice of jitter algorithm is not arbitrary.
- Read your queue framework's documentation on how it exposes retry configuration: which backoff strategies it supports natively, whether jitter is built in or has to be computed in userland, and how it handles the `Retry-After` header from HTTP dependencies.

**Practice:**

- Take one job from a codebase you work in (or design a plausible one). Walk the error classification step: list every dependency the job calls, look up the error types each can return, and classify each as transient or permanent. You will almost certainly find at least one error that the job currently retries but shouldn't.
- Sketch the backoff schedule for a job with a base of 3 seconds, a doubling multiplier, and a cap of 45 seconds. How many attempts before the cap kicks in? What is the total elapsed wait time across 7 attempts (ignoring execution time)? Compare it to a fixed 5-second interval over the same 7 attempts. Which gives the downstream more recovery room in the first minute?

**Bridge to rung 6 — Poison Pills and the Dead-Letter Queue:**

This lesson has treated "the retry budget is exhausted" as the endpoint — the job goes somewhere, alerts fire, end of story. But what happens at that endpoint? Rung 6 examines the dead-letter queue in depth: how to structure it so that failed jobs don't corrupt the hot path (head-of-line blocking), how to monitor it so the DLQ doesn't silently fill up, and how to replay jobs safely after the underlying bug or outage is fixed. It also introduces the concept of a poison pill — a job that will never succeed no matter how many times it's retried, and how to contain it so it doesn't degrade the entire worker pool. The bounded retry budget you set in this lesson is what guarantees a poison pill eventually leaves the hot path and enters the DLQ where it can be quarantined and examined.
