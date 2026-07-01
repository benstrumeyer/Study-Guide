# Lesson 3 — Timeouts, Retries, Backoff, and Jitter

> **The most dangerous reflex in distributed systems**: reaching for "just try again" without a plan is how a five-minute blip becomes a five-hour outage.

**Tier:** Novice  ·  **Lesson handle:** Annotated `callWithRetry` pseudocode with per-attempt timeout, exponential backoff, jitter, max attempts, and a non-retryable-error guard — each line labeled with the failure it prevents.

---

## Intuition

Picture a busy signal. You dial a friend, hear the beep, hang up, and dial again. If a hundred people all get that same busy signal at the exact same millisecond — a power flicker, say, knocked the cell tower's routing table offline for three seconds — and every single one of them redials the instant they hear the tone, the tower comes back online and immediately faces a hundred simultaneous calls. The routing table takes four seconds to rebuild under that load. Now it's eight seconds offline instead of three. Eight seconds means two hundred people got the busy signal. Two hundred people redial. The tower restarts and immediately faces two hundred calls. It collapses again.

Nobody was malicious. Everyone did the sensible thing. The outcome is catastrophic.

That is a thundering herd. It is not a theoretical concern. It is the mechanism behind some of the most memorable outages in production history. The fix is not "try again" — it is "try again, but not right now, and not all at once."

Now imagine the phone company gave everyone a slightly different experience. Instead of a busy signal you hear: "We're sorry, all circuits are busy. Please try your call again." But your phone automatically waits a random amount of time — somewhere between two and eight seconds the first time, four and thirty seconds if it's still busy, eight and sixty seconds after that. Because everyone waits a different random interval, the retries are spread out. The tower comes back online, handles a trickle of traffic, recovers fully, and is ready for the next wave. Most people reach their friend within a minute. Nobody caused the outage to deepen.

Same underlying problem. Two radically different outcomes. The only difference is the retry discipline.

---

## What's actually happening

### Why every call needs a timeout

A local function call has two outcomes: it returns, or it throws. A remote call has a third: you wait forever.

"Forever" is not an exaggeration. A server can accept your TCP connection — which tells your OS the handshake succeeded — and then pause: its JVM went into a full garbage collection pause, its CPU was stolen by another VM on the same host, it ran out of file descriptors and blocked on `accept()`, its disk saturated and stalled every thread waiting on a log flush. From your side the socket is open. Bytes can flow. You're just waiting. The OS is not going to time you out because the connection is technically alive.

Meanwhile, your thread is parked waiting on that read. If you're handling ten concurrent incoming requests and each one triggered an outbound call to that dependency, you now have ten threads parked. Twenty. A hundred. Eventually your thread pool is full. Every new incoming request queues up waiting for a thread. The queue fills. New requests are rejected — not because anything in your service is broken, but because one downstream dependency went into a GC pause.

That is cascading failure. A healthy service brought to its knees because of one slow neighbor.

The timeout is the circuit that prevents the electricity from flowing back. It is not optional. It is not a performance optimization. It is the minimum responsible act you owe every caller above you in the stack.

### Choosing the right timeout

A timeout that is too short abandons calls that would have succeeded. You pay the latency of the attempt and get nothing; if you retry, you're now making more calls on an already-struggling system. A timeout that is too long ties up resources and slows the propagation of "this is broken" information to circuit breakers and load balancers.

The right mental model is: **set your timeout somewhere near the high end of the healthy latency distribution for that call.** Not the median. Not the 99th percentile under normal load. Somewhere in the range of the 95th or 99th percentile — high enough that you rarely cut off a call that would have worked, low enough that you're not waiting seconds for something that normally takes milliseconds.

In practice this means you need to measure. If a particular RPC normally completes in 10–50ms with a long tail up to 200ms, a 500ms timeout is both reasonable (you won't abandon anything healthy) and actionable (a 500ms wait is already a problem, not a normal condition). If your timeout is 30 seconds because you copied it from an example, you've learned nothing from a dependency's degradation for 29 seconds per attempt.

One more consideration: timeouts must account for the full call budget, not just one hop. If service A calls service B, which calls service C, and each layer has a 10-second timeout, the total budget compounds. A call that should take 50ms can now stall your whole chain for 30 seconds. Some systems solve this with a deadline: a wall-clock timestamp passed from the original caller, with every downstream hop checking whether the budget has already expired before even attempting the call. If the remaining budget is less than the minimum useful work time, fail immediately rather than making the call at all.

### Retries amplify load exactly when the system is struggling

Here is the counterintuitive fact that most engineers do not internalize quickly enough: **retries increase traffic to the very system that is already under stress.**

Suppose your payment service normally handles 1,000 requests per second and the success rate drops to 50% — maybe a database replica is lagging, maybe a memory leak is making it slow. Your upstream callers all see timeouts and retry once. Traffic to the payment service just went from 1,000 to 1,500 requests per second (original 1,000 plus 500 retries from the half that failed). The service gets slower. More retries. 2,000 requests. Then 3,000. The 50% degradation is now a total outage, caused not by the original problem but by the logical, well-intentioned behavior of every client.

This is the retry storm. Understanding it changes how you design retries: they are not free, they cost exactly what the downstream system can least afford when things are going wrong.

### Exponential backoff

The simplest fix is to wait longer between attempts as the number of failures grows. If the first attempt fails, wait 100ms. If the second fails, wait 200ms. If the third fails, wait 400ms. Each time you double (or multiply by some factor slightly above 1). The waiting gives the downstream system time to breathe, shed load, restart a crashed replica, or let a temporary network partition heal.

The math works like this. If your base delay is `b` milliseconds and your multiplier is `k`, then after `n` failures your wait before attempt `n+1` is approximately `b * k^n`. Starting at 100ms with a multiplier of 2: 100ms, 200ms, 400ms, 800ms, 1.6s, 3.2s, 6.4s... You cap this somewhere (often at 30–60 seconds) so that you don't wait ten hours between attempts in a prolonged outage.

The cap matters for another reason too: without a cap, in a genuinely long outage, your retry timers grow so large that when the system recovers your clients are all spread across a huge window and recovery traffic stays low. That is actually fine in theory but in practice it means users give up long before the system has a chance to recover. Cap at something meaningful for your SLA — if users are expected to wait at most 2 minutes before giving up themselves, your total retry budget across all attempts should be well under that.

### Jitter: breaking synchronization

Exponential backoff solves the "you're hammering the same endpoint" problem within a single client. But what about many clients that all experienced the same failure at the same time?

Imagine ten thousand mobile app clients. A backend deploy goes wrong at 14:00:00. Every client gets a failure. They all start their exponential backoff timers. With no jitter, they all wait exactly 100ms and retry simultaneously at 14:00:00.100. They all fail again. They all wait exactly 200ms. At 14:00:00.300, ten thousand simultaneous retries. The backend was recovering, and just got hit by a wave it wasn't ready for.

Jitter is randomization applied to the backoff interval. Instead of waiting exactly `b * k^n`, you wait a random value in the range `[0, b * k^n]` (full jitter) or `[b * k^n / 2, b * k^n]` (equal jitter — keeps the minimum wait growing). The exact shape matters less than the principle: if you have any non-trivial number of clients, they will experience correlated failures and without jitter they will generate correlated retries. Correlated retries become thundering herds.

Full jitter is often recommended because it maximizes the spreading of retries across the window. The tradeoff: individual clients may wait less than they "should" on the early attempts. Equal jitter keeps each client backing off meaningfully while still spreading the population. Either is dramatically better than no jitter at all.

There is a specific implementation detail worth knowing: the randomization should come from a per-client random source seeded at startup, not from a synchronized clock or a shared counter. The whole point is that different clients make different choices.

### Retry budgets: capping amplification

Backoff and jitter reduce the rate of retries but do not bound their total volume. A retry budget does.

The concept is simple: treat retries as a fraction of your total outbound traffic. If you are making 1,000 calls per second to a dependency, your retry budget might allow 100 additional calls per second (10%). If retries exceed that budget, new retries are dropped — the caller receives a failure immediately rather than enqueuing another retry.

This is a population-level control. It means that in the worst case — 100% failure rate on all calls — your traffic to the downstream goes from 1,000/s to at most 1,100/s. Not 5,000/s. Not 10,000/s. The system retains the ability to recover because you stop pouring water into an already-overflowing bucket.

Implementing a retry budget can be as simple as a token bucket or a sliding-window counter shared across the calls to a given dependency. More sophisticated systems track retry ratio per minute and shed retries when the ratio breaches a threshold.

One implication: retry budgets mean some failures are not retried, which means your success rate under genuine partial outage will be lower than "everyone retries until success." This is intentional. You are trading individual request success rate for system recovery speed. Under a real five-minute outage, the system that observes a retry budget will recover at minute five; the system with unbounded retries may still be thrashing at minute forty.

### Circuit breaker: fail fast when it's clearly broken

The circuit breaker is named after the electrical component for a reason. Electrical breakers exist because sometimes the problem is not transient — the wiring is shorted, the motor is seized, the appliance is broken — and allowing current to flow forever would start a fire. You want the breaker to trip: stop the current, let a human intervene, then cautiously test whether the circuit is safe again before restoring power.

In software, a circuit breaker tracks the recent failure rate of calls to a dependency. It has three states:

**Closed** (normal): calls flow through. The breaker counts successes and failures over a recent window (often a rolling 60-second window or a fixed number of calls). As long as the failure rate stays below a threshold, nothing changes.

**Open** (tripped): calls are immediately rejected without even attempting to reach the dependency. The caller receives a failure almost instantly rather than waiting for a timeout. This is "fail fast." The open state has a timer — after a configured interval (say, 30 seconds) the breaker transitions to half-open.

**Half-open** (probing): a limited number of calls are allowed through as probes. If those calls succeed, the breaker closes again and normal traffic resumes. If they fail, the breaker opens again, resets its timer, and waits another interval before probing again.

The circuit breaker's job is to make "I can't reach this dependency right now" a cheap operation rather than an expensive one. Without it, every call to a broken dependency costs at least one timeout interval — potentially several seconds. With it, calls to a known-broken dependency cost microseconds. This means your thread pools drain quickly, your callers get fast errors (which they can handle), and the dependency gets time to recover without being bombarded.

Circuit breakers also serve as observability hooks. A breaker opening is an event worth alerting on. If your payment service breaker opens, you know — within seconds, with certainty — that your payment service is broken. Without a breaker, you might only learn this from a slow accumulation of timeout errors across dozens of services, each one interpreting the problem differently.

The thresholds matter. A breaker that trips on a single failure is useless — it will open constantly on normal error rates. A breaker that requires 90% failure rate before tripping protects nothing. Common starting points: open when error rate exceeds 50–70% over a window of at least 20–50 calls (so you don't trip on the first two calls in a minute). Tune from there based on your failure mode patterns.

### Which errors to retry and which to reject

Not all errors are created equal. This distinction is one of the most important things a client can know.

**Retry-worthy errors** are those that indicate a transient problem: the server was overloaded, a timeout fired before the response arrived, the network burped, the connection was reset. HTTP 429 (Too Many Requests), 503 (Service Unavailable), 502 (Bad Gateway), 504 (Gateway Timeout) — these are the server's way of saying "I can't help you right now, try again." A connection timeout or reset often belongs here too.

**Do not retry these** under any circumstances without explicit design consideration:

- **HTTP 400 Bad Request**: your request was malformed. Retrying it a thousand times will not make it well-formed. You will hammer the server with invalid requests and learn nothing new.
- **HTTP 401 Unauthorized**: retrying won't authenticate you.
- **HTTP 403 Forbidden**: retrying won't grant you access.
- **HTTP 422 Unprocessable Entity**: the server understood your request and rejected it on semantic grounds. The content is wrong, not the timing.
- **HTTP 404 Not Found**: the resource does not exist. Retrying will not create it.

Retrying client errors is both wasteful and, in some cases, harmful to the downstream. If your client has a bug that generates malformed requests, you want to fail loudly and fast, not silently retry ten times before surfacing the problem.

There is a murkier middle ground: **HTTP 500 Internal Server Error**. This could mean a transient bug, or it could mean you triggered a bug that will always fire on this input. Retrying 500s is a judgment call — it is sometimes appropriate for idempotent operations on known-flaky backends, and sometimes a trap. The safe default is to not retry 500s unless you have specific reason to believe the failure is transient.

**The most important subtlety:** retrying a non-idempotent operation — one that has a side effect, like charging a credit card or creating a database record — can cause duplicate effects. If your first attempt succeeded on the server but the response was lost on the network, retrying it will cause the action to happen twice. This is the direct bridge to rung 4: the entire solution to "retries cause duplicates" is idempotency design, covered next.

---

## The workflow (copy this)

When you add a call to any external dependency, follow this checklist every time:

1. **Set a timeout.** Every call. No exceptions. Base it on the actual observed latency distribution of that endpoint, not a guess. If you don't have data yet, start conservatively (say, 2–5x the expected median) and tune down once you have production metrics.

2. **Classify the error.** Before retrying, check: is this error retryable? Connection errors, timeouts, 429, 503, 502, 504 — yes. 4xx except 429 — no. 500 — maybe, context-dependent. Return non-retryable errors immediately.

3. **Check idempotency.** Before retrying, ask: can this operation safely be run twice? If yes, proceed to retries. If no, stop here and deliver the error to the caller. (Then go fix the operation to be idempotent so future you can retry it.)

4. **Apply exponential backoff with jitter.** Start with a small base delay. Double (or multiply by a factor between 1.5 and 2) each attempt. Add jitter — randomize within [0, current_delay] or [current_delay/2, current_delay]. Cap the maximum delay.

5. **Respect a max attempt count.** Pick a small number — typically 3 to 5 attempts total (not 3 retries on top of the original, though that phrasing is common too). The original attempt plus two retries is often enough for transient failures; if it hasn't recovered in three attempts the problem is likely not transient.

6. **Track against a retry budget.** If you have a shared rate counter for calls to this dependency, check it before each retry. If the budget is exhausted, fail fast rather than retrying.

7. **Use a circuit breaker.** Wrap the entire call (including retries) in a circuit breaker. If the breaker is open, return immediately — don't even attempt the first call, let alone subsequent retries.

8. **Log and observe.** Each retry attempt, each circuit breaker state change, each budget exhaustion is worth recording. This is your primary diagnostic tool when things go wrong.

---

## Produce the artifact

```
// callWithRetry — annotated pseudocode
// Each comment labels the failure it prevents.

function callWithRetry(operation, config):

  // CIRCUIT BREAKER: if the dependency is known broken, fail immediately
  // without burning a timeout or adding load. Prevents thread-pool exhaustion
  // and amplified load on a struggling dependency.
  if circuitBreaker.isOpen():
    throw CircuitOpenError("dependency unavailable, fail-fast")

  attempts = 0
  lastError = null

  while attempts < config.maxAttempts:

    attempts += 1

    try:

      // TIMEOUT: bound how long we wait for any single attempt.
      // Prevents hung threads that exhaust the thread pool and cause
      // cascading failure into callers above us in the stack.
      result = withTimeout(operation(), config.timeoutMs)

      // SUCCESS: record it so the circuit breaker can close if it was half-open.
      circuitBreaker.recordSuccess()

      return result

    catch TimeoutError as e:
      // RETRYABLE: timeout is transient by definition — we don't know what
      // happened on the server (it may or may not have executed the op).
      // Forward ref: if the op is non-idempotent, retrying risks duplicate
      // effects — see rung 4, Idempotency.
      lastError = e
      circuitBreaker.recordFailure()

    catch RetryableError as e:
      // RETRYABLE: covers 429, 503, 502, 504, connection reset, etc.
      // These signal transient unavailability, not a logic error.
      lastError = e
      circuitBreaker.recordFailure()

    catch NonRetryableError as e:
      // DO NOT RETRY: 400, 401, 403, 422, 404, etc.
      // Retrying client errors wastes load and hides bugs.
      // Fail immediately.
      circuitBreaker.recordFailure()
      throw e

    // RETRY BUDGET: check before computing backoff so we don't sleep
    // and then fail — fail fast instead.
    // Caps total amplification across all callers to this dependency.
    if not retryBudget.acquire():
      throw BudgetExhaustedError("retry budget exhausted, shedding load")

    if attempts < config.maxAttempts:
      // EXPONENTIAL BACKOFF: wait longer each attempt.
      // Gives a struggling dependency time to recover rather than
      // hammering it at full speed.
      baseDelay = config.baseDelayMs * (config.backoffMultiplier ^ (attempts - 1))
      cappedDelay = min(baseDelay, config.maxDelayMs)

      // JITTER: randomize the wait so clients that failed together
      // do not retry together (thundering herd / retry storm prevention).
      jitteredDelay = random(0, cappedDelay)  // full jitter

      sleep(jitteredDelay)

  // All attempts exhausted.
  // Circuit breaker has already been tracking failures.
  // Surface the last error to the caller.
  throw RetryExhaustedError(
    message="all attempts failed",
    cause=lastError,
    attemptsMade=attempts
  )


// Example config — tune per dependency based on observed latency:
config = {
  maxAttempts:       3,          // original + 2 retries
  timeoutMs:         500,        // based on p99 latency of this endpoint
  baseDelayMs:       100,        // first retry waits 0–100ms
  backoffMultiplier: 2.0,        // doubles each attempt
  maxDelayMs:        5000        // never wait more than 5s
}
```

---

## Pitfalls

**Pitfall 1: No timeout at all**
The tell: threads pile up during a downstream slowdown; requests to your service queue forever; eventually the entire service stops responding to new requests even though nothing in your code is broken.
Fix: add a timeout to every outbound call before it reaches production. Make it a linting rule or a code review checkpoint. "No timeout" is never acceptable.

**Pitfall 2: Retrying non-idempotent operations without idempotency keys**
The tell: duplicate charges, duplicate records, double-sent emails — each appearing only when the network is unreliable, exactly when incidents are already stressful.
Fix: either mark the operation non-retryable and handle that at the caller, or make the operation idempotent (see rung 4). Never retry a write operation that doesn't have a server-side dedup mechanism.

**Pitfall 3: Backoff without jitter**
The tell: after a brief outage, requests arrive at the backend in synchronous waves — a spike at t+100ms, another at t+200ms, another at t+400ms. The backend recovers between waves and then collapses again on each new one.
Fix: always add jitter. This is not optional if you have more than a handful of clients. Even for a single client with multiple goroutines or threads, jitter prevents intra-process synchronization.

**Pitfall 4: Unbounded retries**
The tell: during a prolonged outage, retry traffic grows to a multiple of normal traffic. The system cannot recover because the retry flood keeps it overloaded past the point of natural healing.
Fix: set `maxAttempts` (hard upper bound per call) and a retry budget (population-level rate cap). Both are needed. `maxAttempts` alone doesn't protect against many simultaneous callers; a budget alone doesn't prevent a single caller from looping forever.

**Pitfall 5: Retrying client errors (4xx)**
The tell: a misconfigured client generates 400 errors; those errors are retried exhaustively; the server takes significant CPU processing invalid requests; and the real error (a client-side bug) is buried under retry noise, making the actual problem hard to diagnose.
Fix: classify errors before retrying. If the status code indicates the problem is in the request content (not the server state), return it immediately. Use a retryable-error allowlist rather than a "retry everything except known-bad" blocklist — the allowlist approach is safer.

**Pitfall 6: Nested retries multiplying across layers**
The tell: service A retries up to 3 times against service B; service B retries up to 3 times against service C. Under C's outage, a single user request can generate 9 calls to C (3 from A to B, each generating 3 from B to C). In a three-layer stack with 3 retries each, a single incoming request can produce 27 calls to the deepest dependency.
Fix: use deadline propagation. Pass the original call's deadline downstream; each layer checks whether budget remains before attempting the call at all. Alternatively, coordinate retry strategies across layers so that only the layer closest to the failing dependency retries — layers above fail fast. At minimum, be aware of the multiplicative math and set tight `maxAttempts` counts at inner layers.

---

## Terms used

- **Timeout** — a bound on how long a single call waits before giving up; mandatory on every network call to prevent hung threads and thread-pool exhaustion.

- **Retry** — re-issuing a failed call; safe only with backoff, budgets, and idempotency, dangerous otherwise because it adds load during trouble.

- **Exponential backoff** — increasing the wait between retries (often doubling) so clients back off a struggling dependency instead of hammering it.

- **Jitter** — randomization added to backoff intervals so that clients which failed together do not re-synchronize and retry in lockstep.

- **Thundering herd** — many clients simultaneously retrying or waking up and overwhelming a resource at the same instant.

- **Retry storm** — a self-amplifying flood of retries that turns a partial outage into a total one.

- **Retry budget** — a cap on retries as a fraction of total traffic, limiting how much a system can amplify its own load.

- **Circuit breaker** — a pattern that stops calling a clearly-failing dependency for a while (open state), then probes to see if it recovered (half-open), failing fast meanwhile.

- **Cascading failure** — a failure that propagates as one overloaded or hung component drags down its callers.

- **Thread pool exhaustion** — running out of worker threads because calls hang without timeouts, taking down an otherwise healthy service.

---

## Going deeper

**Read:** The AWS Builder's Library article "Timeouts, retries, and backoff with jitter" is the canonical industry write-up of this topic and was the source of the "full jitter" and "equal jitter" terminology. Google's Site Reliability Engineering book (freely available online) covers load shedding and retry budgets in the context of handling overload. The Netflix Tech Blog has published extensively on circuit breakers and their Hystrix library, which popularized the pattern.

**Practice:** Take any service in your codebase that makes an outbound HTTP call. Find every call that does not have an explicit timeout. Add one. Then find any call that retries — check whether it uses jitter, whether it has a max attempt count, and whether it guards against retrying 4xx errors. Produce the annotated `callWithRetry` pseudocode for that specific call, filling in real values from your observed metrics.

**Bridge to rung 4:** You have now seen that retries are necessary, but they come with a catch: when you retry a call, you have no way of knowing whether the first attempt succeeded on the server and only the response was lost. If you charge a credit card, create a database row, or send an email — and then retry — you may do it twice. The entire next rung is the answer to this: **idempotency**, the design discipline that makes an operation safe to run any number of times without duplicating its effect. Idempotency keys, deduplication windows, and atomic check-and-act patterns are what transform "I can retry this" from a hope into a guarantee.
