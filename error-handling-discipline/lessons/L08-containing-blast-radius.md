# L08 — Containing the Blast Radius

## Intuition

A payment service calls a fraud-scoring API before approving a checkout. The fraud API has a bad afternoon — its p99 latency goes from 80ms to 45 seconds. Nobody touched the payment service's code. Nobody touched its database. Its own logic is correct. And yet: every checkout thread is now parked waiting on a socket read, the thread pool fills up, health checks start timing out because there's no thread free to answer them, the load balancer marks the instance unhealthy, and traffic piles onto the remaining instances, which fill up too. Twenty minutes later the entire payment service is down — not because payments are broken, but because fraud scoring is slow.

This is the pattern behind almost every "one small dependency took down the whole platform" postmortem. The failure didn't spread because the dependency was important. It spread because nothing stopped it from spreading. A slow or broken call anywhere in a system is contagious by default — threads block, queues back up, retries pile on top of retries, and the outage climbs the call graph one blocked resource at a time.

Containing the blast radius means treating "this one dependency is having a bad day" as a certainty, not a possibility, and building structure so that when it happens, the damage stays local. A fraud-scoring outage should mean "we skip the fraud check and flag the order for manual review" — not "checkout is down." The four tools that do this are timeouts (stop waiting), circuit breakers (stop trying), bulkheads (stop sharing), and backoff (stop hammering). None of them are exotic. All of them are usually missing.

## What's actually happening

Every previous lesson in this guide has been about a single error at a single failure site: what it is, who owns it, how it's shaped, whether to fail closed or open, whether it's logged. This lesson is about what happens when failures at that site become *frequent* or *sustained* — when the question stops being "how do I handle this one error" and becomes "how do I stop this class of errors from cascading through everything downstream of it."

Three underlying mechanics explain almost every cascading failure:

**1. Unbounded waiting turns a slow dependency into a stopped system.** If a call has no timeout, a hung dependency doesn't just fail — it holds a thread, a connection, a goroutine, or an event-loop tick forever. Do that enough times and you run out of the resource, and now *unrelated* requests that don't even touch the slow dependency fail too, because there's no capacity left to serve them. This is why timeouts are not a nicety for slow endpoints — they're a resource-management primitive. Every blocking call needs an upper bound on how long it can hold a shared resource.

**2. Retrying a dependency that's already struggling makes it struggle more.** The instinctive fix for "the call failed" is "try again." Under transient blips this is correct. Under sustained failure it's the opposite of correct: a thousand callers each retrying 3 times turns one dead dependency into four times the load on a dependency that was already dead, which now also can't recover once it comes back up, because it's immediately buried again. This is the thundering herd. Circuit breakers exist specifically to stop this: after enough failures, stop calling entirely for a while, so the dependency gets room to recover and your own system stops wasting resources on calls that are going to fail anyway.

**3. Shared resource pools turn one dependency's failure into every dependency's failure.** If your fraud-check calls and your inventory-check calls and your shipping-quote calls all draw from the same HTTP connection pool or the same thread pool, then fraud scoring going slow exhausts the pool and *inventory checks start failing too* — even though inventory has nothing wrong with it. Bulkheads (the term is from ship design — physical partitions so one flooded compartment doesn't sink the whole hull) mean giving each external dependency its own resource pool, so exhaustion is scoped to the thing that's actually broken.

These three mechanics compound. A slow dependency without a timeout holds threads; those threads are shared with other dependencies, so the pool exhausts (bulkhead missing); callers see failures and retry aggressively (backoff missing); the retries add more load to an already-struggling dependency and also chew through the now-scarcer thread pool faster; nothing ever notices "this dependency is unhealthy, stop calling it" and backs off systemically (circuit breaker missing). Four missing controls, one outage, and it looks — in the postmortem — like the fraud API "took down payments," when actually payments took down payments by having no containment around its call to fraud.

## The workflow

For any external call — a downstream service, a third-party API, a database, a queue — walk this sequence and make an explicit decision at each step. Don't skip a step because "it probably won't happen"; that's the assumption that produces the outage.

**1. Classify the call's criticality.**
Is this dependency on the critical path (checkout can't complete without it) or is it enhancing/optional (recommendations, fraud scoring that has a manual-review fallback, analytics)? This single classification drives almost every other decision below. Critical-path calls need fast failure and a fallback; optional calls need to be allowed to fail cheaply and get skipped.

**2. Set a timeout budget.**
Every network call gets an explicit timeout. Don't use library defaults (many HTTP clients default to *no timeout*, which is the single most common root cause of this failure mode). Derive the number from your own SLA, not from a guess: if the calling endpoint has a 2-second p99 budget and this is one of three sequential dependency calls, this call gets a few hundred milliseconds, not "whatever feels safe." Distinguish connect timeout (can I even reach it) from read/request timeout (did it answer in time) — a hung TCP connection and a slow-but-alive server fail differently and both need bounds.

**3. Decide the retry policy — and check idempotency first.**
Is the operation safe to retry? A `GET /fraud-score` is; a `POST /charge-card` without an idempotency key is not — retrying it risks a double charge. If it's safe: retry a small, bounded number of times (2-3, not "until it works") with exponential backoff and jitter, and only for the error classes where retrying is *rational* (timeouts, 502/503/504, connection resets) — never for 4xx client errors, which will fail identically every time. If it's not idempotent, don't retry blindly; require an idempotency key so retries become safe, or don't retry at all and surface the failure.

**4. Add a circuit breaker in front of the call.**
Track the failure rate over a rolling window. When it crosses a threshold, trip the breaker: stop calling the dependency for a cool-down period and fail fast (or fall back) instead. Give it a half-open state that lets a trickle of real traffic through to test recovery before fully closing again. This is the control that stops the thundering herd and gives a struggling dependency room to breathe.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate crosses threshold
    Open --> HalfOpen: cool-down period elapses
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial call fails
    Closed --> Closed: call succeeds
```
*Circuit breaker lifecycle — exactly one state at a time, with a half-open probe before fully trusting recovery.*

**5. Isolate the resource pool (bulkhead).**
Give this dependency its own connection pool, thread pool, or concurrency limit, sized to what you can afford to lose entirely. Never let a fraud-scoring call and a database write share a pool. If you're on an async runtime, this can be a semaphore/concurrency limiter instead of a literal thread pool — the principle is "bound and separate," not "use threads."

**6. Define the fallback / degraded behavior.**
When the timeout fires or the breaker is open, what happens instead of the normal path? Cached last-known value? A neutral default? A "manual review" queue? Skip the feature and continue? This has to be a concrete, named decision, not "the code will figure it out" — because the code, absent a decision, will usually propagate the error to the user or hang. This is where L06's fail-closed vs fail-open decision reappears: containment defines the mechanism (timeout, breaker, bulkhead), but the *safe default* is still a domain judgment call made per dependency.

**7. Observe the containment, not just the failure.**
Emit metrics for timeout rate, retry count, breaker state transitions (closed→open→half-open→closed), and bulkhead rejection count. A breaker that's been open for six hours is itself an incident, even if nothing downstream is currently on fire — silently degraded is still degraded (this is L07's "no error dies silently," applied to the containment layer itself, not just the individual error).

## Produce the artifact

**The real call: checkout service → fraud-scoring API**, on the critical path but with an acceptable degraded mode (route to manual review instead of blocking the order).

### Resilience spec

| Control | Decision | Rationale |
|---|---|---|
| Criticality | Critical-path, but has a safe degraded mode | Checkout must not hang; a missed fraud check is recoverable via manual review, a hung checkout is not |
| Connect timeout | 300 ms | Fraud API is same-region; anything slower than that means the network path itself is unhealthy |
| Request timeout | 800 ms | Checkout's own p99 budget is 2.5 s; this call is one of three sequential steps and gets a third of the budget plus margin |
| Retry policy | Up to 2 retries, exponential backoff (100ms, 300ms), only on timeout / 503 / connection reset | `GET /score` is a read, safe to retry; 4xx (bad request body) is never retried — it'll fail identically |
| Jitter | ±20% randomized on each backoff interval | Prevents synchronized retry storms across concurrent checkouts hitting the same blip |
| Circuit breaker | Trip at 50% failure rate over a rolling 20-call window, minimum 10 calls before eligible to trip; open duration 30 s; half-open allows 3 trial calls | Stops hammering a dependency that's clearly down; 30 s is long enough to matter, short enough that recovery is detected quickly |
| Bulkhead | Dedicated connection pool, max 15 concurrent in-flight calls to the fraud API, separate from the pool used for inventory/shipping calls | Fraud API saturation must not starve calls to inventory or shipping |
| Fallback on timeout/open-breaker | Flag order as `fraud_review: pending`, allow checkout to complete, enqueue for manual review | Fail-open on the fraud gate specifically because the downstream cost (a human reviews one order) is far cheaper than the cost of blocking all checkouts |
| Observability | Emit `fraud_check.timeout_count`, `fraud_check.retry_count`, `fraud_check.breaker_state`, `fraud_check.bulkhead_rejected_count`; alert if breaker is open >5 min | An open breaker sitting quiet for hours means orders are silently skipping fraud review — that's an incident on its own |

### Implementation (TypeScript, illustrative — using `p-retry`-style backoff and a minimal breaker)

```typescript
// fraudCheckClient.ts

import { Semaphore } from './concurrency/semaphore';
import { CircuitBreaker } from './resilience/circuitBreaker';

// Bulkhead: this pool is ONLY for fraud-check calls.
// Inventory and shipping calls use their own separate semaphores.
const fraudCallBulkhead = new Semaphore({ maxConcurrent: 15 });

const fraudBreaker = new CircuitBreaker({
  failureRateThreshold: 0.5,
  rollingWindowSize: 20,
  minimumCallsBeforeTrip: 10,
  openDurationMs: 30_000,
  halfOpenTrialCalls: 3,
});

const RETRYABLE_STATUSES = new Set([503, 504]);
const MAX_RETRIES = 2;
const BASE_BACKOFF_MS = 100;

interface FraudScoreResult {
  status: 'scored' | 'degraded';
  score?: number;
}

export async function checkFraudScore(orderId: string): Promise<FraudScoreResult> {
  if (fraudBreaker.isOpen()) {
    // Fail fast — don't even attempt the call, don't consume a bulkhead slot.
    return degradeToManualReview(orderId, 'breaker_open');
  }

  const release = await fraudCallBulkhead.acquire({ timeoutMs: 50 });
  if (!release) {
    // Bulkhead full: the fraud dependency is saturated, but that must not
    // block checkout — degrade instead of queueing behind it.
    return degradeToManualReview(orderId, 'bulkhead_saturated');
  }

  try {
    return await callWithRetry(orderId);
  } finally {
    release();
  }
}

async function callWithRetry(orderId: string): Promise<FraudScoreResult> {
  let attempt = 0;
  let lastError: unknown;

  while (attempt <= MAX_RETRIES) {
    try {
      const response = await fetchWithTimeout(
        `https://fraud-api.internal/v1/score?orderId=${orderId}`,
        { connectTimeoutMs: 300, requestTimeoutMs: 800 },
      );

      if (response.ok) {
        fraudBreaker.recordSuccess();
        const body = await response.json();
        return { status: 'scored', score: body.score };
      }

      if (!RETRYABLE_STATUSES.has(response.status)) {
        // 4xx or an unexpected 5xx we don't retry — record and bail.
        fraudBreaker.recordFailure();
        return degradeToManualReview(orderId, `non_retryable_status_${response.status}`);
      }

      lastError = new Error(`fraud API returned ${response.status}`);
    } catch (err) {
      // Timeout or connection error — these ARE retryable.
      lastError = err;
    }

    attempt++;
    if (attempt <= MAX_RETRIES) {
      await sleep(backoffWithJitter(attempt));
    }
  }

  fraudBreaker.recordFailure();
  return degradeToManualReview(orderId, describeError(lastError));
}

function backoffWithJitter(attempt: number): number {
  const base = BASE_BACKOFF_MS * 2 ** (attempt - 1); // 100ms, 200ms, ...
  const jitter = base * (0.8 + Math.random() * 0.4);  // +/- 20%
  return jitter;
}

async function degradeToManualReview(orderId: string, reason: string): Promise<FraudScoreResult> {
  metrics.increment('fraud_check.degraded', { reason });
  await manualReviewQueue.enqueue({ orderId, reason });
  return { status: 'degraded' };
}

function describeError(err: unknown): string {
  return err instanceof Error ? err.message : 'unknown_error';
}
```

```typescript
// In checkout.ts — the caller never blocks on fraud scoring:

const fraudResult = await checkFraudScore(order.id);
if (fraudResult.status === 'degraded') {
  order.fraudReview = 'pending'; // domain-level fail-open, see L06
}
// checkout proceeds either way — the fraud API's bad day
// costs one queued manual review, not a stalled checkout flow.
await completeCheckout(order);
```

Note what each piece is doing: `fetchWithTimeout` enforces the timeout budget from the spec table; `callWithRetry` implements the bounded, jittered retry that only fires on retryable status codes; `fraudBreaker` short-circuits calls once the dependency is clearly unhealthy, and its check happens *before* the bulkhead is even touched, so a tripped breaker doesn't also waste a concurrency slot; `fraudCallBulkhead` caps concurrent in-flight calls so fraud-API saturation can't starve other dependencies sharing the process; and `degradeToManualReview` is the one, explicit, named fallback that every failure path funnels into — there's no branch where the function just throws and lets checkout crash.

## Pitfalls

**Setting timeouts, but leaving them at library defaults everywhere else.** One well-configured call surrounded by twenty other calls still using "no timeout" (the actual default in several popular HTTP clients) gives you a false sense of safety. Audit every outbound call, not just the one you're currently working on.

**Retrying non-idempotent operations.** Retrying a `POST /charge-card` because "the network blipped" can double-charge a customer if the first attempt actually succeeded and only the response was lost. Idempotency keys (a client-generated ID the server uses to dedupe) are what make retries safe for writes — without one, don't retry, surface the failure and let the caller decide.

**Retry storms from synchronized backoff.** If every client backs off for exactly 200ms with no jitter, they all retry at exactly the same moment, and the dependency gets hit with a synchronized wave instead of smoothed-out load. Always add jitter.

**A circuit breaker with no half-open state, or one that never closes.** A breaker that just stays open forever after tripping isn't containment, it's a permanent outage for that feature. And a breaker that flips straight from open to fully-closed on the first successful probe can get re-tripped instantly by a dependency that's still flaky. The half-open trial-and-gradual-recovery state is what makes a breaker self-healing instead of a manual on/off switch someone has to remember to flip back.

**Shared thread/connection pools across unrelated dependencies.** This is the single most common way bulkheads get skipped — everyone reaches for "the" HTTP client instance with "the" default connection pool, and now three unrelated integrations can take each other down. If your framework makes per-dependency pools annoying to configure, that's a signal worth fixing, not a reason to skip it.

**Retrying inside a circuit breaker's open window.** If retry logic and breaker logic aren't coordinated, you can end up retrying 3 times per call *while the breaker is open*, which defeats the point of the breaker (stop calling entirely) and adds latency to every failure. Check breaker state before entering the retry loop, not just around the outermost call.

**Fallback behavior that's actually another unhandled failure.** "On timeout, return cached data" is only a real fallback if the cache-miss path is also handled. Chasing a fallback chain to its end and finding an unhandled null-pointer three calls deep is a common way "resilient" code still crashes.

**Treating containment as one-size-fits-all.** A payment gateway and an analytics-ingestion endpoint should not have the same timeout, retry, or fallback policy. The spec table above is per-dependency for a reason — copy the *process* of deciding, not the specific numbers, onto your next dependency.

**No alerting on the containment state itself.** A breaker stuck open for hours, or a bulkhead rejecting every call, is silently degrading the feature it protects. If nobody's watching `breaker_state` and `bulkhead_rejected_count`, you'll discover the fraud API has been down since Tuesday when someone manually notices the manual-review queue has ten thousand items in it.

## Terms used

- **Blast radius** — the scope of a system that's affected when one component fails; containment work is explicitly about shrinking this scope.
- **Timeout budget** — the maximum time a call is allowed to hold a resource, derived from the caller's own latency SLA rather than chosen arbitrarily.
- **Circuit breaker** — a stateful guard (closed / open / half-open) in front of a dependency that stops calling it once failures cross a threshold, and periodically tests recovery.
- **Bulkhead** — resource isolation (a dedicated thread pool, connection pool, or concurrency limiter) that prevents one dependency's saturation from starving others.
- **Backoff (exponential)** — increasing the delay between retry attempts geometrically, so repeated failures don't hammer a struggling dependency at a constant rate.
- **Jitter** — randomizing backoff delays to prevent synchronized retry storms across many concurrent callers.
- **Idempotency** — a property of an operation where performing it multiple times has the same effect as performing it once; a precondition for safe retries on writes.
- **Thundering herd** — the failure mode where many clients simultaneously retry against a struggling or recovering dependency, overwhelming it again.
- **Half-open state** — a circuit breaker state that allows a small number of trial calls through after the open cool-down, to test whether the dependency has recovered before fully closing.
- **Fail-fast** — returning an error or fallback immediately (e.g., breaker open) instead of attempting a call that's very likely to fail or hang.
- **Degraded mode / graceful degradation** — a defined, working fallback behavior a feature takes when a non-critical dependency is unavailable, as opposed to failing the whole request.

## Going deeper

- [[../distributed-systems/_index.md]] — the broader theory of partial failure and network unreliability that makes containment necessary in the first place.
- [[../microservices/_index.md]] — service-to-service call patterns where blast-radius containment is most visible and most often skipped.
- [[../sre-reliability-engineering/_index.md]] — SLOs, error budgets, and the operational discipline that decides *how much* containment a given dependency deserves.
- [[../slos-and-alerting/_index.md]] — alerting on breaker state and bulkhead rejection rates as first-class signals, not afterthoughts.
- [[../incident-response/_index.md]] — what happens when containment fails or wasn't in place; the postmortem process that turns a cascading outage into the next dependency's resilience spec.
- [[../message-queues/_index.md]] — how containment ideas extend to async/queued work, previewing L09's dead-letter queues and poison messages.
- [[../concurrency/_index.md]] — the thread-pool and resource-exhaustion mechanics underneath why unbounded blocking calls cascade.
- [[../opentelemetry/_index.md]] — instrumenting timeout, retry, and breaker-state metrics so containment is observable, not assumed.
- Sibling lessons: [[./L06-fail-closed-vs-fail-open.md]] for the safe-default judgment call inside the fallback; [[./L07-no-error-dies-silently.md]] for why a silently-open breaker is itself an unlogged failure; [[./L09-partial-failure-distributed.md]] for what containment looks like once the call is async instead of synchronous.
