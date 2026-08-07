# L04 — Retries With Exponential Backoff and Jitter

## Intuition

"Just retry it" is the most dangerous piece of advice in distributed systems, because it's *usually right* and occasionally catastrophic. A retry is a bet: you're betting that the failure was transient, that trying again won't make things worse, and that you and every other client making the same bet won't all land on the dependency at the same instant.

Think about what happens when a single downstream service — say a payment gateway — gets slow. Every caller's request starts timing out. Every one of those callers, following the same "retry on timeout" logic, waits the same fixed interval and fires again. Now the gateway, which was merely slow, is hit with a second wave of traffic stacked on top of retries from requests that hadn't even finished yet. It falls over completely. This is a **retry storm**: a recovery mechanism that, applied identically and simultaneously by many clients, becomes the thing that kills the patient.

A retry policy is the antidote. It's not "try again" as a reflex — it's a written contract that answers four questions in advance, before the outage, when you can still think clearly:

1. **Which failures are worth retrying?** (classification)
2. **How long do we wait between attempts, and how does that wait grow?** (backoff)
3. **How do we make sure our clients don't all wait the exact same amount of time?** (jitter)
4. **How much total retry traffic are we willing to send before we stop and let the system breathe?** (retry budget)

Get all four right and retries turn a blip into a non-event. Get any one wrong and retries turn a blip into an outage — one you caused.

## What's actually happening

### Retry classification: not all failures deserve a second attempt

The single most common retry bug is retrying everything that throws. A `try/catch` around an HTTP call that retries on *any* exception will retry a 400 Bad Request as eagerly as it retries a connection timeout. The 400 will fail identically every time — you're not recovering, you're just paying 3x the latency to get the same wrong answer, and burning capacity on both ends doing it.

Classify every failure along two axes before deciding whether to retry:

| | Likely transient | Likely permanent |
|---|---|---|
| **Client-caused** | 429 Too Many Requests | 400 Bad Request, 401/403, 404, 422 |
| **Server/network-caused** | 503 Service Unavailable, connection reset, timeout, DNS blip | 500 with a stable application bug, 501 Not Implemented |

The rule of thumb: **retry things that describe the environment, don't retry things that describe the request.** A timeout says "the network or the server was struggling right now" — that's environmental, try again. A 422 Unprocessable Entity says "the payload you sent is wrong" — that's about the request, and it will be wrong again in 100ms, 400ms, and 3.2 seconds. Retrying it is pure waste, and worse, it can mask a real bug: a broken request silently retries three times, "succeeds" at failing, and the caller never sees the shape of the problem clearly because the error is buried under retry noise.

There's a third, easy-to-miss category: **ambiguous outcomes**. If a request times out *after* it reached the server — the server processed it but the response never made it back — you don't actually know if the write happened. This is exactly the gap [[idempotency]] (L03) exists to close. Without an idempotency key, retrying an ambiguous failure on a non-idempotent write (like "charge this card") risks a double-charge. With one, the retry is safe because the server recognizes the duplicate and returns the original result instead of doing the work twice. **Retry policy and idempotency are a package deal for writes** — write the retry list assuming idempotency is already handled, and call that assumption out explicitly, because if it isn't handled yet, this policy is unsafe to ship.

### Exponential backoff: spacing attempts so they don't compound the problem

Fixed-interval retry — "wait 1 second, try again, wait 1 second, try again" — has a fatal flaw: if the dependency is struggling because it's overloaded, hitting it again exactly 1 second later, at the same rate as everyone else's fixed-interval retries, doesn't give it any more room to recover than it had a second ago. Worse, the retry traffic adds to the load that caused the problem in the first place.

Exponential backoff grows the wait between attempts geometrically, so each retry gives the dependency progressively more breathing room:

```
delay(attempt) = min(base * (multiplier ^ attempt), max_delay)
```

With `base = 100ms`, `multiplier = 2`, `max_delay = 10s`:

| Attempt | Naive exponential delay |
|---|---|
| 1 | 100ms |
| 2 | 200ms |
| 3 | 400ms |
| 4 | 800ms |
| 5 | 1.6s |
| 6 | 3.2s |
| 7 | 6.4s |
| 8 | 10s (capped) |

The cap (`max_delay`) matters as much as the growth — uncapped exponential backoff on attempt 20 is waiting 100 seconds, which is a policy nobody actually wants; past a few seconds you're better off failing and letting a higher-level mechanism (circuit breaker, user-facing error, background job) take over. This is where backoff and [[timeouts-and-deadline-propagation]] (L02) meet: your total retry budget (all attempts plus all waits) must fit inside the deadline the caller gave you, or you're retrying past the point where anyone is still listening for the answer.

### Jitter: the part everyone forgets

Here's the trap with backoff alone: if every client computes `delay(attempt)` from the exact same formula and the exact same clock, every client that started retrying at the same moment (because they all got the same server-wide 503 blip) will retry *in lockstep* — attempt 2 for all of them lands at exactly 200ms, attempt 3 at exactly 400ms, forever synchronized. You've replaced one thundering herd with a rhythmic thundering herd that repeats every backoff cycle. This is the textbook cause of a retry storm: not the retries themselves, but their *synchronization*.

Jitter breaks the lockstep by randomizing the delay so clients spread out in time instead of arriving in a wave. AWS's well-known writeup on this (search "exponential backoff and jitter aws architecture blog" — worth reading in full) compares several strategies; the two worth knowing:

- **Full jitter**: `delay = random(0, min(max_delay, base * 2^attempt))` — the delay for each attempt is a random value between zero and the exponential ceiling. Maximum spread, still respects the overall growth trend.
- **Equal jitter**: `delay = (cap/2) + random(0, cap/2)` where `cap = min(max_delay, base * 2^attempt)` — keeps a guaranteed minimum wait (so you don't get a flood of near-zero-delay retries) while still spreading the rest.

Full jitter spreads load better; equal jitter guarantees a floor. For most services, full jitter is the safer default — AWS's own load testing showed it outperforms equal jitter and no-jitter under contention. Never ship "backoff without jitter" for anything that might have more than one caller instance, which in practice means: never ship it.

There's a third variant worth knowing — **decorrelated jitter**: `delay = min(max_delay, random(base, previous_delay * 3))`. Instead of deriving the delay from the attempt number, it derives it from the *previous* delay, which further decorrelates any two clients that happened to start retrying at the same moment. AWS's own benchmarks found it performs comparably to full jitter with a somewhat simpler mental model ("grow from where I just was, not from a fixed formula"); either is a reasonable default, and the important thing is picking one deliberately rather than shipping no jitter at all.

**Honor `Retry-After` when the server gives you one.** A well-behaved dependency returning `429` or `503` will often include a `Retry-After` header telling you exactly how long to wait — that's the server doing your capacity planning for you, and it should override your own backoff calculation, not just supplement it. Ignoring an explicit `Retry-After` and retrying on your own faster schedule is a common way well-intentioned backoff code still manages to hammer a rate limiter.

### Retry budgets: capping total retry traffic, not just per-request attempts

Per-request retry limits ("max 3 attempts") bound how much *one* request can retry. They do nothing to bound how much retry traffic the *fleet* generates when a dependency degrades and every one of a thousand concurrent requests independently decides to retry 3 times. That's still 3x the traffic aimed at an already-struggling dependency — the per-request cap didn't prevent the storm, it just capped its height at 3x instead of unbounded.

A **retry budget** caps retries at the fleet level: something like "retries may not exceed 10% of the primary request rate to this dependency, measured over a rolling window." Implementations vary, but the mechanism is usually one of:

- **Token-bucket retry budget**: every successful non-retry request adds a token; every retry consumes one. If the bucket's empty, fail fast instead of retrying — no more borrowing against a dependency that's already drowning.
- **Ratio-based**: track `retries / total_requests` over the last N seconds; if it crosses a threshold (e.g., 10%), stop issuing new retries fleet-wide until the ratio drops.

This is the mechanism that actually prevents retry storms; backoff and jitter reduce the *odds* of synchronization, but a retry budget is the hard ceiling that holds even if synchronization happens anyway. It's also the natural bridge to [[circuit-breakers]] (L05): a retry budget that's fully spent is effectively signaling "this dependency needs a breather," which is exactly the state a circuit breaker formalizes with an explicit open/closed state machine instead of an implicit counter.

### Where the retry logic actually lives

Retry policy doesn't have to live in hand-written application code, and for anything beyond a single client it's often better if it doesn't:

- **In-process client library** — the approach shown in this lesson's artifact: explicit, testable, co-located with the call it protects. Best when the policy is genuinely specific to one call site.
- **Sidecar / service mesh** (Envoy, Linkerd, Istio) — retry, backoff, and budget config lives in infrastructure YAML instead of code, applied uniformly across every service in the mesh. Best when you have many services calling many dependencies and want one team (platform/infra) to own the policy instead of N application teams reinventing it N times.
- **Message queue redelivery** — for asynchronous work, "retry" often means the consumer nacks the message and the queue redelivers it later with its own backoff (SQS visibility timeout, Kafka retry topics). The classification and budget principles are identical; the mechanism is queue infrastructure instead of an inline loop. See [[message-queues]] for the queue-side mechanics.

The client-dependency pair in this lesson's artifact assumes the in-process approach because it's a single synchronous checkout call, but the same table (retryable errors, backoff schedule, budget) is the right unit of documentation regardless of which layer executes it — write the policy first, then decide where it's enforced.

## The workflow

1. **Name the client-dependency pair.** Retry policy is not "how does my service handle failure" in the abstract — it's specific to one caller talking to one dependency over one kind of call. A read to a cache and a write to a payment API need entirely different policies.
2. **Enumerate the failure modes that pair can produce.** Pull the dependency's actual error taxonomy (status codes, exception types, timeout behavior) rather than guessing. If it's a third-party API, read their docs' error section — most well-run APIs (Stripe, GitHub) publish exactly which errors are safe to retry.
3. **Classify each one: retryable or not**, using the client-caused vs. environmental split above. Write this down as an explicit list — not a comment saying "retry on 5xx," an actual enumerated table. Explicit lists survive someone adding a new endpoint six months from now; comments don't get updated.
4. **Confirm idempotency for anything that writes.** If the call mutates state and isn't already idempotent, this task blocks on L03 first — don't write a retry policy for an unsafe write and hope nobody notices.
5. **Pick base delay, multiplier, cap, and max attempts**, sized to the caller's own deadline (L02). A user-facing request with a 3s deadline cannot afford the same backoff schedule as a background job with a 5-minute deadline.
6. **Add jitter** — full jitter by default — to every computed delay.
7. **Set a retry budget** at the fleet level, sized as a percentage of baseline traffic to that dependency, and decide what happens when it's exhausted (fail fast, degrade, or hand off to a circuit breaker).
8. **Write it down** as the artifact below, and put it next to the code that implements it (or better, generate the code from it) so the two can't drift apart.
9. **Verify it under real degradation, not just in unit tests.** A retry policy that's never seen the dependency actually be slow is a guess. Point the client at a fault-injection proxy (Toxiproxy, a mesh fault filter) or run a scoped game day (L09) that throttles or errors the real dependency, and confirm: retries fire on the errors you expect, skip the ones you don't, respect the deadline, and the retry-rate dashboard shows the spread you designed for instead of a synchronized spike.

## Produce the artifact

**Client:** `order-service`
**Dependency:** `payments-gateway` (external, HTTPS REST, `POST /v1/charges`)
**Call semantics:** write (charges a card) — **requires an idempotency key**; confirmed in place per L03 (`Idempotency-Key` header, server dedupes on it for 24h).
**Caller deadline budget:** 8s total (this is a synchronous checkout-flow call; see L02 deadline propagation — 8s is this service's slice of the end-to-end 10s checkout deadline).

*Why a write, and why this pair specifically:* a payment charge is the highest-stakes retry decision most systems make — get it wrong and you either double-charge a customer (unsafe retry on a non-idempotent write) or fail an order that should have succeeded (too-conservative retry on a transient blip). If your own dependency is a pure read (a product-catalog lookup, a currency-rate fetch), the same four-question shape applies but relaxes in two places: idempotency is a non-issue (reads don't mutate anything), so step 4 of the workflow is a no-op, and max attempts can usually go higher (5–6) with a shorter cap, since the cost of an extra retry on a read is just latency, not a duplicated side effect. Write the policy for your actual pair — don't reuse a write policy's caution on a read, or a read policy's aggressiveness on a write.

### Retryable error list

| Error | Retryable? | Reasoning |
|---|---|---|
| Connection timeout / connection refused | Yes | Environmental — network or host down momentarily |
| `503 Service Unavailable` | Yes | Gateway explicitly signaling overload/maintenance |
| `504 Gateway Timeout` | Yes | Upstream of the gateway timed out — ambiguous outcome, safe because idempotency key covers it |
| `429 Too Many Requests` | Yes, but only honoring `Retry-After` header if present, else normal backoff | Rate limiting is transient by definition |
| `500 Internal Server Error` | Yes, capped at 2 attempts | Could be a real bug; don't hammer it, but one retry catches transient blips |
| `400 Bad Request` | **No** | Malformed request — will fail identically every time |
| `401 Unauthorized` / `403 Forbidden` | **No** | Auth/config problem — retrying doesn't fix an expired credential |
| `402 Payment Required` (card declined) | **No** | Business outcome, not a system failure — surfacing this immediately is the correct behavior |
| `404 Not Found` | **No** | Resource/endpoint doesn't exist — not transient |
| `422 Unprocessable Entity` | **No** | Validation failure — request is wrong, not the environment |

### Backoff schedule with jitter

- **Algorithm:** full jitter, `delay = random(0, min(max_delay, base * 2^attempt))`
- **Base:** 200ms
- **Multiplier:** 2
- **Max delay per attempt:** 3s (cap)
- **Max attempts:** 4 (1 original + 3 retries)

| Attempt | Ceiling before jitter | Actual delay (randomized each time) |
|---|---|---|
| 1 (original) | — | 0 (no wait) |
| 2 | 400ms | `random(0, 400ms)` |
| 3 | 800ms | `random(0, 800ms)` |
| 4 | 1.6s | `random(0, 1.6s)` |

Worst case total wait across all retries: `400ms + 800ms + 1.6s = 2.8s`, leaving headroom inside the 8s deadline for the actual request latencies (not just the waits). If the 8s deadline is within 500ms of expiring, skip the remaining retries and fail fast — a retry that can't complete before the deadline anyway is pure waste. This is the L02 deadline check applied at each retry decision, not just once at the top of the call.

Reference implementation (TypeScript, illustrative):

```ts
const RETRYABLE_STATUS = new Set([429, 500, 503, 504]);
const MAX_ATTEMPTS = 4;
const BASE_MS = 200;
const CAP_MS = 3000;

async function chargeCard(req: ChargeRequest, deadline: number): Promise<ChargeResult> {
  const idempotencyKey = req.idempotencyKey; // stable per logical charge, from L03
  let lastErr: Error | undefined;

  for (let attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
    if (Date.now() >= deadline - 500) {
      throw new DeadlineExceededError('no time left for another attempt', lastErr);
    }
    if (attempt > 1) {
      if (!retryBudget.tryConsume('payments-gateway')) {
        throw new RetryBudgetExhaustedError('payments-gateway retry budget spent', lastErr);
      }
      const ceiling = Math.min(CAP_MS, BASE_MS * 2 ** (attempt - 1));
      await sleep(Math.random() * ceiling); // full jitter
    }

    try {
      const res = await http.post('/v1/charges', req, {
        headers: { 'Idempotency-Key': idempotencyKey },
        timeout: 2000, // per-attempt timeout, distinct from overall deadline
      });
      if (res.status === 200) return res.body;
      if (!RETRYABLE_STATUS.has(res.status)) {
        throw new NonRetryableError(res.status, res.body); // 400/401/402/404/422 etc — surface immediately
      }
      lastErr = new HttpError(res.status, res.body);
    } catch (e) {
      if (isConnectionError(e) || e instanceof TimeoutError) {
        lastErr = e; // fall through to retry loop
      } else {
        throw e; // unexpected — don't silently retry unknown failure shapes
      }
    }
  }
  throw new RetriesExhaustedError(MAX_ATTEMPTS, lastErr);
}
```

### Retry budget

- **Scope:** per dependency (`payments-gateway`), fleet-wide across all `order-service` instances.
- **Mechanism:** token bucket, refilled at 1 token per successful *original* (non-retry) request; capacity = 10% of the trailing 60-second request volume to `payments-gateway`.
- **Consume:** each retry attempt (attempts 2–4) consumes one token before sleeping.
- **On exhaustion:** stop retrying fleet-wide, fail the current attempt immediately with `RetryBudgetExhaustedError`, and emit a metric/alert (`payments_gateway.retry_budget_exhausted`) — this is the signal that hands off to a circuit breaker (L05) or triggers an on-call page, because a sustained retry-budget exhaustion means the dependency is genuinely down, not just having a bad second.
- **Monitoring:** dashboard panel tracking `retry_rate = retries / total_requests` for this pair; alert if it holds above 5% for 5 minutes (below the 10% hard cap, so on-call gets warned before the budget actually runs out).

## Pitfalls

- **Retrying non-idempotent writes.** The single most expensive mistake in this lesson — a retried charge without an idempotency key is a duplicate charge, not a resilience win. Confirm L03 is done before this policy ships.
- **Retrying client errors (4xx).** Retrying a 400 or 422 wastes three attempts producing the same failure, adds latency the user feels, and can hide a real bug in the request-building code from whoever's debugging it.
- **No jitter, or jitter added as an afterthought.** "We have exponential backoff" without jitter is a false sense of safety — under correlated load (a shared upstream blip, a deploy, a cache eviction wave) every client backs off in lockstep and slams the dependency on the same beat every cycle. This is the classic cause of retry storms, not the absence of backoff.
- **No retry budget, only per-request caps.** Capping each request at 3 retries doesn't stop 10,000 concurrent requests from each firing 3 retries — that's still 30,000 extra requests hitting a dependency that just showed you it can't handle the load it already has. Retry amplification compounds across service hops too: if service A retries 3x into B, and B retries 3x into C, a single failure at C can generate up to 9x the traffic C actually needs to handle. A retry budget bounds this per hop; without one, amplification is unbounded.
- **Unbounded max attempts / no cap on delay.** "Keep retrying until it works" turns a 2-second blip into a 100-second hang, and the caller's own deadline expired long before the last attempt fired — pure wasted work.
- **Retrying past the deadline.** If the overall call deadline is 8s and attempt 4's backoff alone would land past it, that attempt is guaranteed to be useless to whoever's waiting for the answer. Check the deadline before sleeping, not just before returning.
- **Treating "retry succeeded" as free.** Every retry is real load, real latency, and (for paid APIs) real cost. A policy that "works" but silently triples the bill or the p99 latency on a bad day isn't actually a good policy — it needs its own alerting (retry rate, not just error rate).
- **Retrying at every layer independently, with no coordination.** If the client retries and the SDK it's using also retries internally, you get retries-of-retries — check whether your HTTP client, ORM, or SDK has its own built-in retry logic before layering your own on top; two independent exponential backoffs multiply into something much worse than either alone.
- **Logging retries as if they were errors (or not logging them at all).** A retry that eventually succeeds isn't a failure from the caller's perspective, but it's a signal that something's degraded — log it with enough context (attempt number, error, delay) to trend in a dashboard, distinct from final hard failures.
- **No connection between the retry budget and a circuit breaker.** A budget that's been exhausted for the last ten minutes straight is not the same situation as a budget that dipped once and recovered — the former means "stop trying entirely for a while," which is what L05's circuit breaker formalizes. A retry policy with no upstream escalation just keeps failing slowly, attempt after attempt, instead of failing fast once the pattern is clear.

## Terms used

- **Retryable vs. non-retryable error** — a failure classified as transient/environmental (safe to retry) vs. one describing a permanently wrong request (retrying is waste, or dangerous).
- **Exponential backoff** — growing the delay between retry attempts geometrically (`base * multiplier^attempt`), capped at a maximum, so each attempt gives the dependency more time to recover than the last.
- **Jitter** — randomizing the computed backoff delay so multiple clients retrying around the same event don't land on the dependency at the same instant.
- **Full jitter** — `delay = random(0, ceiling)`; maximum spread, AWS's recommended default for most cases.
- **Equal jitter** — `delay = ceiling/2 + random(0, ceiling/2)`; guarantees a floor wait while still spreading load.
- **Retry storm / thundering herd** — many clients retrying in a synchronized wave, amplifying load on an already-struggling dependency until it fails harder or completely.
- **Retry amplification** — the multiplicative growth in effective request volume when retries at one service hop trigger retries at the next hop down a call chain.
- **Retry budget** — a fleet-wide cap on total retry traffic (e.g., retries ≤ 10% of primary traffic), independent of any single request's per-attempt limit, that stops retrying dependency-wide once exhausted.
- **Ambiguous outcome** — a failure (typically a timeout) where the caller can't tell if the operation completed on the server before the failure was observed; safe to retry only if the operation is idempotent.
- **Per-attempt timeout** — a timeout scoped to one single retry attempt, distinct from the overall deadline governing the whole retry sequence.

## Going deeper

- AWS Architecture Blog, "Exponential Backoff and Jitter" — the canonical writeup comparing full jitter, equal jitter, decorrelated jitter, and no-jitter under simulated contention; read this before implementing anything custom.
- Stripe's API docs on idempotent requests and their own retry recommendations — a real-world example of a payment API publishing exactly which errors are safe to retry and how they dedupe on an idempotency key.
- Google SRE Book, chapter on "Handling Overload" — covers retry budgets and the interaction between client-side retries and server-side load shedding from the server's point of view; pairs directly with [[backpressure-and-load-shedding]] (L07), which covers the same interaction from the callee's side.
- Marc Brooker's blog posts on retries and jitter (Amazon/AWS) — deeper mathematical treatment of why synchronized retries form standing waves of load, and how randomization breaks them.
- Prebuilt resilience libraries rather than hand-rolled loops: Polly (.NET), resilience4j (Java/Kotlin), and Envoy's built-in retry policy (for the sidecar/mesh approach) all implement classification, backoff-with-jitter, and per-route budgets as configuration — worth adopting instead of reimplementing this lesson's reference snippet from scratch in a production codebase.
- [[circuit-breakers]] (L05) — the mechanism that takes over once a retry budget is being exhausted repeatedly: instead of retrying and hoping, stop calling the dependency entirely until it signals recovery.
- [[idempotency]] (L03) — the hard precondition for retrying any write; read it first if this pair involves a mutation and you haven't confirmed idempotency yet.
- [[message-queues]] (../message-queues/_index.md) — many retry policies for asynchronous work are implemented as queue redelivery with backoff (visibility timeouts, dead-letter queues after max attempts) rather than inline client loops; the classification and budget principles here transfer directly.
