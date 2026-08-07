# Lesson 3 — Timeouts, Retries, Backoff, and Jitter

> **The most dangerous reflex in distributed systems**: reaching for "just try again" without a plan is how a five-minute blip becomes a five-hour outage.

**Tier:** Novice  ·  **Lesson handle:** Annotated `callWithRetry` pseudocode with per-attempt timeout, exponential backoff, jitter, max attempts, and a non-retryable-error guard — each line labeled with the failure it prevents.

---

## Intuition

Picture a busy signal. A power flicker knocks a cell tower's routing table offline for three seconds. A hundred people hear the beep at the same millisecond and all redial the instant the tone stops. The tower comes back online and immediately faces a hundred simultaneous calls. Its routing table takes four seconds to rebuild under that load — now it's eight seconds offline instead of three. Eight seconds means two hundred people got the busy signal. Two hundred redial. The tower restarts and collapses again.

Nobody was malicious. Everyone did the sensible thing. The outcome is catastrophic.

That is a **thundering herd** — the mechanism behind some of the most memorable outages in production history. The fix is not "try again" — it is "try again, but not right now, and not all at once."

Now imagine every phone waits a random interval before redialing — two to eight seconds the first time, four to thirty if it's still busy, eight to sixty after that. Because everyone waits differently, the retries spread out. The tower comes back, handles a trickle, recovers fully, and is ready for the next wave. Most people reach their friend within a minute. Nobody deepened the outage.

Same underlying problem, two radically different outcomes. The only difference is the retry discipline.

---

## What's actually happening

### Why every call needs a timeout

A local function call has two outcomes: it returns, or it throws. A remote call has a third: you wait forever.

"Forever" is not an exaggeration. A server can accept your TCP connection — telling your OS the handshake succeeded — and then stall: a full garbage-collection pause, CPU stolen by another VM on the host, file descriptors exhausted so it blocks on `accept()`, a saturated disk stalling every thread on a log flush. From your side the socket is open. You're just waiting. The OS won't time you out because the connection is technically alive.

> **Common misconception:** "TCP will time out for me." A TCP connection can sit open indefinitely with a live socket and no response coming. OS-level timeouts (if any) are measured in minutes and protect the connection, not your request. Application-level timeouts are your job.

Meanwhile your thread is parked on that read. If ten concurrent incoming requests each triggered an outbound call to that dependency, ten threads are parked. Then twenty, then a hundred. Eventually your thread pool is full, new requests queue, the queue fills, and requests are rejected — not because anything in your service is broken, but because one downstream dependency went into a GC pause.

That is **cascading failure**: a healthy service brought to its knees by one slow neighbor. The timeout is the circuit that stops the electricity flowing back. It is not optional and not a performance optimization — it is the minimum responsible act you owe every caller above you in the stack.

### Choosing the right timeout

A timeout too short abandons calls that would have succeeded — you pay the latency, get nothing, and any retry adds load to an already-struggling system. A timeout too long ties up resources and slows the propagation of "this is broken" to circuit breakers and load balancers.

The mental model: **set your timeout near the high end of the healthy latency distribution for that call** — around the 95th to 99th percentile. High enough that you rarely cut off a call that would have worked, low enough that you're not waiting seconds for something that normally takes milliseconds.

This means you must measure. If an RPC normally completes in 10–50ms with a tail up to 200ms, a 500ms timeout is both reasonable (you won't abandon anything healthy) and actionable (500ms is already a problem). A 30-second timeout copied from an example teaches you nothing from 29 seconds of a dependency's degradation per attempt.

Timeouts must also account for the full call budget, not just one hop. If A calls B calls C, each with a 10-second timeout, the budgets compound: a call that should take 50ms can stall the chain for 30 seconds. The fix is a **deadline** — a wall-clock timestamp passed from the original caller, with every downstream hop checking whether the budget has expired before attempting the call. If the remaining budget is less than the minimum useful work time, fail immediately.

### Retries amplify load exactly when the system is struggling

The counterintuitive fact most engineers don't internalize quickly enough: **retries increase traffic to the very system that is already under stress.**

Suppose your payment service normally handles 1,000 requests per second and its success rate drops to 50% — a lagging replica, a memory leak. Callers see timeouts and retry once. Traffic jumps from 1,000 to 1,500 rps (the original 1,000 plus 500 retries from the half that failed). The service gets slower. More retries. 2,000. Then 3,000. The 50% degradation is now a total outage, caused not by the original problem but by the logical, well-intentioned behavior of every client.

This is the **retry storm**. It changes how you design retries: they are not free — they cost exactly what the downstream system can least afford when things are going wrong.

### Exponential backoff

The simplest fix is to wait longer between attempts as failures accumulate. First failure: wait 100ms. Second: 200ms. Third: 400ms. Each time you multiply by a factor (often 2). The waiting gives the downstream system time to breathe, shed load, restart a crashed replica, or let a network partition heal.

The math: with base delay `b` and multiplier `k`, the wait after `n` failures is approximately `b * k^n`. Starting at 100ms with a multiplier of 2: 100ms, 200ms, 400ms, 800ms, 1.6s, 3.2s, 6.4s... You cap this (often at 30–60 seconds) so you don't wait ten hours between attempts in a prolonged outage.

The cap also matters for user experience: cap at something meaningful for your SLA. If users give up after 2 minutes, your total retry budget across all attempts should be well under that — otherwise your clients are still dutifully backing off long after the user has walked away.

### Jitter: breaking synchronization

Exponential backoff solves "you're hammering the same endpoint" within a single client. But what about many clients that all failed at the same time?

Imagine ten thousand mobile clients. A backend deploy goes wrong at 14:00:00. Every client fails and starts its backoff timer. With no jitter, they all wait exactly 100ms and retry simultaneously at 14:00:00.100. All fail. All wait exactly 200ms. At 14:00:00.300, ten thousand simultaneous retries hit a backend that was mid-recovery.

> **Common misconception:** exponential backoff alone prevents thundering herds. It doesn't — it only spaces out one client's attempts. Clients that failed together stay synchronized through every backoff round. Only jitter breaks the correlation.

Jitter is randomization applied to the backoff interval. Instead of waiting exactly `b * k^n`, you wait a random value in `[0, b * k^n]` (**full jitter**) or `[b * k^n / 2, b * k^n]` (**equal jitter** — keeps the minimum wait growing). Full jitter maximizes spreading across the window, at the cost that individual clients may wait less than they "should" on early attempts. Equal jitter keeps each client backing off meaningfully while still spreading the population. Either is dramatically better than no jitter.

One implementation detail: the randomization should come from a per-client random source seeded at startup, not a synchronized clock or shared counter. The whole point is that different clients make different choices.

### Retry budgets: capping amplification

Backoff and jitter reduce the *rate* of retries but do not bound their total *volume*. A retry budget does.

Treat retries as a fraction of total outbound traffic. If you make 1,000 calls per second to a dependency, your budget might allow 100 additional calls per second (10%). Retries beyond the budget are dropped — the caller receives a failure immediately instead of enqueuing another retry.

This is a population-level control. In the worst case — 100% failure rate — your traffic to the downstream goes from 1,000/s to at most 1,100/s, not 5,000/s. The system retains the ability to recover because you stop pouring water into an already-overflowing bucket.

Implementation can be as simple as a token bucket or sliding-window counter shared across calls to a given dependency; more sophisticated systems track the retry ratio per window and shed retries when it breaches a threshold.

One implication: a retry budget means some failures are not retried, so your success rate under genuine partial outage will be lower than "everyone retries until success." This is intentional. You trade individual request success rate for system recovery speed. Under a real five-minute outage, the system that observes a budget recovers at minute five; the system with unbounded retries may still be thrashing at minute forty.

### Circuit breaker: fail fast when it's clearly broken

The name is deliberate. Electrical breakers exist because sometimes the problem is not transient — the wiring is shorted, the motor is seized — and letting current flow forever would start a fire. You want the breaker to trip, stop the current, and cautiously test whether the circuit is safe before restoring power.

In software, a circuit breaker tracks the recent failure rate of calls to a dependency across three states:

**Closed** (normal): calls flow through. The breaker counts successes and failures over a recent window (a rolling time window or a fixed number of calls). While the failure rate stays below threshold, nothing changes.

**Open** (tripped): calls are rejected immediately without reaching the dependency. The caller gets a failure almost instantly rather than waiting out a timeout — "fail fast." After a configured interval, the breaker transitions to half-open.

**Half-open** (probing): a limited number of calls pass through as probes. If they succeed, the breaker closes and normal traffic resumes. If they fail, the breaker opens again, resets its timer, and waits before probing again.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failure rate exceeds threshold over min call window
    Open --> HalfOpen : wait timer expires
    HalfOpen --> Closed : probe calls succeed
    HalfOpen --> Open : probe calls fail (reset timer)
    Closed --> Closed : successes and tolerable failures
```

**The breaker converts "dependency is down" from a per-call timeout cost into a microsecond fail-fast, and only cautious probes decide when to resume.**

Without a breaker, every call to a broken dependency costs at least one timeout interval — potentially seconds. With it, calls to a known-broken dependency cost microseconds: thread pools drain quickly, callers get fast errors they can handle, and the dependency gets time to recover without being bombarded.

Circuit breakers are also observability hooks. A breaker opening is an event worth alerting on: if your payment service breaker opens, you know within seconds, with certainty, that it's broken — instead of inferring it from timeout errors slowly accumulating across dozens of services.

Thresholds matter. A breaker that trips on a single failure opens constantly on normal error rates; one that requires 90% failure protects nothing. Common starting points: open when the error rate exceeds 50–70% over a window of at least 20–50 calls (so two failures in a quiet minute don't trip it). Tune from there.

### Which errors to retry and which to reject

Not all errors are created equal, and this distinction is one of the most important things a client can know.

**Retry-worthy errors** indicate a transient problem: the server was overloaded, a timeout fired, the network burped, the connection was reset. HTTP 429 (Too Many Requests), 503 (Service Unavailable), 502 (Bad Gateway), and 504 (Gateway Timeout) are the server's way of saying "I can't help you right now, try again." Connection timeouts and resets usually belong here too.

**Do not retry these** without explicit design consideration:

- **HTTP 400 Bad Request**: your request was malformed. Retrying it a thousand times won't make it well-formed.
- **HTTP 401 Unauthorized**: retrying won't authenticate you.
- **HTTP 403 Forbidden**: retrying won't grant you access.
- **HTTP 422 Unprocessable Entity**: the server understood your request and rejected it on semantic grounds. The content is wrong, not the timing.
- **HTTP 404 Not Found**: the resource does not exist. Retrying will not create it.

Retrying client errors is wasteful and sometimes harmful. If your client has a bug generating malformed requests, you want to fail loudly and fast, not silently retry ten times before surfacing the problem.

The murkier middle ground: **HTTP 500 Internal Server Error**. It could mean a transient fault, or a bug that will always fire on this input. Retrying 500s is a judgment call — sometimes appropriate for idempotent operations on known-flaky backends, sometimes a trap. The safe default is not to retry 500s unless you have specific reason to believe the failure is transient.

```mermaid
flowchart TD
    E[Call failed] --> C{What kind of error?}
    C -->|"Timeout, connection reset,<br/>429 / 502 / 503 / 504"| R[Retryable]
    C -->|"400 / 401 / 403 / 404 / 422"| N[Not retryable — fail immediately]
    C -->|500| J{Idempotent op and<br/>reason to believe transient?}
    J -->|Yes| R
    J -->|No| N
    R --> I{Operation idempotent?}
    I -->|Yes| B[Retry with backoff + jitter,<br/>within budget and max attempts]
    I -->|No| N2[Deliver error to caller —<br/>fix idempotency first, rung 4]
```

**Classify before retrying: only transient errors on idempotent operations earn a retry.**

**The most important subtlety:** retrying a non-idempotent operation — one with a side effect, like charging a credit card or creating a database record — can cause duplicate effects. If the first attempt succeeded on the server but the response was lost on the network, retrying makes it happen twice. This is the direct bridge to rung 4: the entire solution to "retries cause duplicates" is idempotency design, covered next.

> **Common misconception:** "a timeout means the request failed." A timeout means you stopped waiting — you have no idea whether the server executed the operation. That ambiguity is exactly why non-idempotent retries are dangerous.

---

## The workflow (copy this)

When you add a call to any external dependency, follow this checklist every time:

1. **Set a timeout.** Every call. No exceptions. Base it on the observed latency distribution of that endpoint, not a guess. Without data, start conservatively (say, 2–5x the expected median) and tune down once you have production metrics.

2. **Classify the error.** Is it retryable? Connection errors, timeouts, 429, 503, 502, 504 — yes. 4xx except 429 — no. 500 — maybe, context-dependent. Return non-retryable errors immediately.

3. **Check idempotency.** Can this operation safely run twice? If yes, proceed to retries. If no, stop and deliver the error to the caller. (Then go make the operation idempotent so future you can retry it.)

4. **Apply exponential backoff with jitter.** Small base delay, multiply by a factor between 1.5 and 2 each attempt, randomize within [0, current_delay] or [current_delay/2, current_delay], cap the maximum delay.

5. **Respect a max attempt count.** Typically 3 to 5 attempts total (not 3 retries on top of the original, though that phrasing is common too). If it hasn't recovered in three attempts, the problem is likely not transient.

6. **Track against a retry budget.** Check the shared rate counter for this dependency before each retry. Budget exhausted — fail fast instead of retrying.

7. **Use a circuit breaker.** Wrap the entire call (including retries) in a breaker. If it's open, return immediately — don't even attempt the first call.

8. **Log and observe.** Each retry attempt, breaker state change, and budget exhaustion is worth recording. This is your primary diagnostic tool when things go wrong.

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

    if attempts < config.maxAttempts:

      // RETRY BUDGET: check before computing backoff so we don't sleep
      // and then fail — fail fast instead. Only checked when a retry will
      // actually happen. Caps total amplification across all callers
      // to this dependency.
      if not retryBudget.acquire():
        throw BudgetExhaustedError("retry budget exhausted, shedding load")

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
The tell: threads pile up during a downstream slowdown; requests to your service queue forever; eventually the entire service stops responding even though nothing in your code is broken.
Fix: add a timeout to every outbound call before it reaches production. Make it a linting rule or a code review checkpoint. "No timeout" is never acceptable.

**Pitfall 2: Retrying non-idempotent operations without idempotency keys**
The tell: duplicate charges, duplicate records, double-sent emails — each appearing only when the network is unreliable, exactly when incidents are already stressful.
Fix: either mark the operation non-retryable and handle that at the caller, or make the operation idempotent (see rung 4). Never retry a write that lacks a server-side dedup mechanism.

**Pitfall 3: Backoff without jitter**
The tell: after a brief outage, requests arrive at the backend in synchronized waves — a spike at t+100ms, another at t+200ms, another at t+400ms. The backend recovers between waves and collapses again on each new one.
Fix: always add jitter. Not optional with more than a handful of clients. Even for a single client with multiple threads or goroutines, jitter prevents intra-process synchronization.

**Pitfall 4: Unbounded retries**
The tell: during a prolonged outage, retry traffic grows to a multiple of normal traffic. The system cannot recover because the retry flood keeps it overloaded past the point of natural healing.
Fix: set `maxAttempts` (hard per-call bound) and a retry budget (population-level rate cap). Both are needed: `maxAttempts` alone doesn't protect against many simultaneous callers; a budget alone doesn't stop a single caller looping forever.

**Pitfall 5: Retrying client errors (4xx)**
The tell: a misconfigured client generates 400 errors; the errors are retried exhaustively; the server burns CPU on invalid requests; and the real error — a client-side bug — is buried under retry noise.
Fix: classify errors before retrying. If the status code says the problem is in the request content, return it immediately. Use a retryable-error allowlist rather than a "retry everything except known-bad" blocklist — the allowlist is safer.

**Pitfall 6: Nested retries multiplying across layers**
The tell: service A retries up to 3 times against B; B retries up to 3 times against C. Under C's outage, a single user request generates 9 calls to C. In a three-layer stack with 3 attempts each, one incoming request can produce 27 calls to the deepest dependency.
Fix: use deadline propagation — pass the original call's deadline downstream, and have each layer check remaining budget before attempting the call at all. Alternatively, let only the layer closest to the failing dependency retry, with layers above failing fast. At minimum, know the multiplicative math and keep `maxAttempts` tight at inner layers.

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

## Check yourself

1. A remote call has a third possible outcome that a local call doesn't. What is it, and what mechanism removes it?
2. Your dependency's success rate drops to 50% and every caller retries once. What happens to the traffic it receives, and what is this failure mode called?
3. Ten thousand clients all fail at the same instant and all use exponential backoff without jitter. Why does the backend still get hit in waves, and what breaks the synchronization?
4. What does a retry budget bound that backoff and jitter don't, and what do you deliberately sacrifice by using one?
5. Walk through the three circuit breaker states and what causes each transition.

<details><summary>Answers</summary>

1. Waiting forever — the server holds the connection open but never responds (GC pause, stolen CPU, saturated disk). A per-attempt timeout removes it; TCP alone won't, because the connection is technically alive.
2. Traffic rises from 1,000 to 1,500 rps (1,000 originals + 500 retries), the service slows further, retries compound, and the partial degradation becomes a total outage. This is a retry storm.
3. Exponential backoff only spaces one client's attempts; clients that failed together stay synchronized and retry in lockstep waves (t+100ms, t+200ms, ...). Jitter — randomizing each wait within [0, delay] (full) or [delay/2, delay] (equal) — decorrelates them.
4. It bounds the total volume of retries (e.g., retries ≤ 10% of outbound traffic), where backoff/jitter only reduce the rate. You sacrifice some individual request success during partial outages in exchange for faster system-wide recovery.
5. Closed: calls flow, failures counted over a window; failure rate over threshold → Open. Open: all calls rejected instantly (fail fast); after a wait timer → Half-open. Half-open: limited probe calls; success → Closed, failure → Open with timer reset.

</details>

---

## Going deeper

**Read:** The AWS Builder's Library article "Timeouts, retries, and backoff with jitter" is the canonical industry write-up of this topic; the "full jitter" and "equal jitter" terminology comes from AWS's earlier "Exponential Backoff and Jitter" analysis by the same author (Marc Brooker). Google's Site Reliability Engineering book (freely available online) covers load shedding and retry budgets in the context of handling overload. The Netflix Tech Blog has published extensively on circuit breakers and their Hystrix library, which popularized the pattern.

**Practice:** Take any service in your codebase that makes an outbound HTTP call. Find every call without an explicit timeout. Add one. Then find any call that retries — check whether it uses jitter, has a max attempt count, and guards against retrying 4xx errors. Produce the annotated `callWithRetry` pseudocode for that specific call, filling in real values from your observed metrics.

**Bridge to rung 4:** Retries are necessary, but when you retry a call you have no way of knowing whether the first attempt succeeded on the server and only the response was lost. If you charge a credit card, create a database row, or send an email — and then retry — you may do it twice. The entire next rung is the answer: **idempotency**, the design discipline that makes an operation safe to run any number of times without duplicating its effect. Idempotency keys, deduplication windows, and atomic check-and-act patterns transform "I can retry this" from a hope into a guarantee.

---

## TL;DR

- Every remote call needs a timeout — the OS won't save you; a live TCP connection can wait forever.
- Set timeouts near the p95–p99 of the healthy latency distribution, measured, not guessed; propagate deadlines across hops so budgets don't compound.
- Retries add load exactly when the system can least afford it — a 50% failure rate plus naive retries becomes a retry storm.
- Exponential backoff spaces one client's attempts; jitter (full or equal) decorrelates the whole population. You need both.
- Retry budgets cap total amplification (e.g., retries ≤ 10% of traffic) — trading some request success for system recovery speed.
- Circuit breakers (closed → open → half-open) turn "dependency is down" from a timeout-per-call cost into a microsecond fail-fast.
- Classify errors before retrying: 429/502/503/504 and connection failures yes; 400/401/403/404/422 never; 500 is a judgment call.
- Never retry a non-idempotent operation without server-side dedup — a lost response plus a retry equals a duplicate charge (rung 4: idempotency).
- Bound everything: per-call max attempts (3–5 total) AND a population-level budget — each protects against a failure mode the other misses.
- Log every retry, breaker transition, and budget exhaustion; a breaker opening is an alert-worthy event.
