# L07 — Backpressure and Load Shedding: Protecting Yourself

## Intuition

Every lesson so far in this guide has been about the same posture: you're a caller, and something you depend on might fail. Timeouts bound how long you'll wait for it. Retries with backoff give it room to recover. Circuit breakers stop hammering it once it's clearly sick. Bulkheads keep its failure from draining resources that other dependencies need.

Now flip the camera around. You are somebody's dependency too. Every service you call is, from its own point of view, sitting there wondering whether *you're* about to fall over. And here's the uncomfortable truth: most outages aren't caused by a dependency dying cleanly. They're caused by a service getting more load than it can handle and trying to be a good citizen about it — accepting every request, queuing what it can't process immediately, holding connections open "just a little longer," retrying its own downstream calls — until the queues are so deep that everything times out anyway, and now you've turned a load spike into a full outage with a slow, ugly collapse instead of a fast, contained one.

Backpressure and load shedding are the mechanisms that stop that collapse. Backpressure is the general principle: a system under load should push back on the thing sending it work, rather than silently absorbing an unbounded amount of work it can't finish in time. Load shedding is the sharpest tool for doing that: when you're overloaded, deliberately refuse some work — on purpose, quickly, with a clear signal — so you can keep serving the rest. It is the mechanism you build when you stop assuming you're infallible and start asking: what happens to *my* callers when *I* can't keep up?

This is the one lesson in the ladder that isn't about protecting yourself from a flaky dependency. It's about protecting your dependents from you.

## What's actually happening

### The shape of an overload collapse

Picture a service with a thread pool of 200 workers and an average request latency of 50ms under normal load — call it 4,000 requests/second of steady-state capacity. Now traffic spikes to 6,000 req/s, or a downstream dependency slows down and request latency climbs to 400ms. Nothing crashed. No exception was thrown. But now:

1. Requests arrive faster than they can be completed. They queue — in the OS socket backlog, in a connection pool, in an in-process work queue, in a message broker.
2. Queued requests wait. The waiting time adds to their total latency. Now *every* request, including the ones that would have been fast, is slow, because it's stuck behind a growing line.
3. Upstream callers, who have their own timeouts, start timing out and — if they follow L04 — retrying. Retries add more load to an already-overloaded system. This is the retry amplification failure mode from L04, and it's the single most common accelerant of a cascading collapse.
4. The queue keeps growing because arrivals now include both new traffic and retried traffic, while service capacity hasn't changed.
5. Eventually you hit a resource wall — out of memory holding queued requests, out of file descriptors, out of threads — and the process either OOM-kills itself or grinds to a halt so slow that everything looks dead anyway.

The cruel part: for most of this timeline, the service *looks* like it's trying its best. It's not refusing anything. It's queuing everything, being maximally "helpful," and that helpfulness is exactly what kills it. A service that immediately rejects the 2,000 req/s it can't handle, and cleanly serves the 4,000 req/s it can, stays up. A service that tries to queue all 6,000 req/s "just for a bit" falls over entirely, serving approximately 0.

This is the core insight: **unbounded queuing converts a partial-capacity problem into a total-outage problem.** Backpressure and load shedding exist to keep a capacity shortfall partial.

**The math behind why this happens so fast.** Little's Law says the average number of requests in a system, L, equals the arrival rate, λ, times the average time each request spends in the system, W (L = λW). Under normal load — say λ = 4,000 req/s and each request resolves in 50ms (W = 0.05s) — you're carrying L = 200 requests in flight at any moment, which matches a 200-worker pool exactly: stable. Now push λ to 6,000 req/s while capacity stays at 4,000 req/s effectively served. The excess 2,000 req/s doesn't vanish — it queues. After just 10 seconds, 20,000 requests are sitting in the queue. If each one is still consuming a few KB of buffered request state, that's tens of megabytes and climbing every second, non-linearly, because W itself is now growing (each new request waits behind an ever-longer queue, which lengthens W, which by Little's Law increases L for the same λ, which lengthens W further). This is a positive feedback loop, and it's why overload collapses look sudden even though the underlying cause — a 50% traffic increase — was mild. A bounded queue turns this feedback loop into a wall: once the bound is hit, new arrivals are rejected in O(1) time instead of joining a queue that's actively making everyone else's wait longer.

### Backpressure: push back instead of absorbing

Backpressure means a downstream stage of a pipeline signals to an upstream stage "slow down, I can't keep up" — and the upstream stage actually slows down, rather than continuing to queue work indefinitely. It shows up at every layer:

- **TCP itself** has backpressure built in: the receive window shrinks when a socket buffer fills, and the sender's kernel blocks or the application's `write()` call blocks. This is backpressure you get for free if you don't fight it (e.g., by wrapping every write in an unbounded async buffer).
- **Bounded queues** are the application-level analog. A worker pool backed by a queue of capacity 500, not `Integer.MAX_VALUE`, is a backpressure mechanism: once the queue is full, the *producer* — not some downstream victim — has to decide what to do (block, reject, drop oldest).
- **Streaming protocols** (gRPC flow control, HTTP/2 flow control, reactive streams, Kafka consumer `pause()`) let a consumer explicitly tell a producer "stop sending until I ask for more," rather than the producer blasting data at a rate the consumer can't absorb.
- **Concurrency limiters** (like Netflix's `concurrency-limits`, or a plain semaphore around a call site) cap how many requests are in flight at once, so if a dependency slows down, new requests block or get rejected at the front door instead of piling up inside.

The unifying idea: **somewhere, a queue has to be bounded, and something has to happen when it's full.** Backpressure is the discipline of making that bound explicit and that "something" a deliberate policy, instead of letting it be an accident of how much RAM the box happens to have.

### Load shedding: refuse work on purpose

Load shedding is backpressure's most direct enforcement mechanism at the edge of a service: when you detect you're overloaded, you actively reject some incoming requests — fast, cheaply, with a clear signal — so the requests you *do* accept can be served within your latency budget.

The key word is *cheaply*. A request that gets accepted, queued, partially processed, and then times out has cost you real CPU, memory, and often a downstream call before it fails. A request that gets shed at the front door — rejected before it enters any expensive code path — costs almost nothing. Load shedding only works as a survival mechanism if the shedding decision itself is O(1) and happens before real work begins. Load shedding *after* you've already done the expensive part isn't load shedding, it's just failing slowly with extra steps.

There are three questions every load-shedding policy has to answer, and they map directly to the "must teach" list:

1. **What signal tells you you're overloaded?** (admission control's trigger)
2. **When you have to shed, what do you shed first?** (priority-based shedding)
3. **What does the caller see when they're shed?** (the contract with the outside world)

### Admission control: choosing the trigger

Admission control is the umbrella term for "deciding whether to accept a unit of work before you start it." The trigger is what makes that decision, and there are a handful of common signals, each with tradeoffs:

| Signal | What it measures | Pros | Cons |
|---|---|---|---|
| **Queue depth / in-flight request count** | How many requests are currently being handled or waiting | Simple, direct measure of "am I keeping up" | Doesn't account for requests that are cheap vs. expensive |
| **Concurrency limit (semaphore)** | Requests actively executing right now | Bounds resource usage precisely; pairs naturally with bulkheads | Static limits are wrong half the time — too low wastes capacity, too high doesn't protect you |
| **Latency-based (e.g., p99 over last N seconds)** | Whether requests are actually completing on time | Reacts to the thing you actually care about | Lags reality — by the time p99 rises, damage may already be done |
| **Adaptive / gradient-based (e.g., Netflix's `concurrency-limits`, TCP Vegas-style)** | Continuously estimates the "knee" of the latency-vs-throughput curve and adjusts the limit | Self-tunes to current dependency speed and hardware; no manual tuning | More moving parts, harder to reason about and debug |
| **CPU / memory utilization** | System resource headroom | Catches problems unrelated to any single dependency | Noisy, and by the time CPU is pegged you're already in trouble |
| **Queue wait time ("little's law" style)** | How long a request has already waited before being picked up | Directly protects latency SLOs — shed a request whose wait time already exceeds the deadline, since finishing it late helps no one | Requires timestamping on enqueue |

In practice, mature systems combine two: a cheap, fast concurrency/queue-depth limit as the first line of defense (catches sudden spikes immediately), and an adaptive or latency-based limit that tunes the actual ceiling over time (catches "my dependency got slower, so my real capacity today is lower than yesterday"). Google's SRE book describes this exact combination in its "adaptive throttling" and "criticality" material — the client-side and server-side halves of the same idea.

A minimal concurrency-based admission gate looks like this — the shape matters more than the language:

```python
class AdmissionController:
    def __init__(self, limit):
        self.limit = limit          # current ceiling, can be adjusted adaptively
        self.in_flight = 0

    def try_admit(self, request):
        if self.in_flight >= self.limit:
            record_metric("requests_shed_total", reason="concurrency_limit")
            return Rejected(retry_after=self.estimate_drain_time())
        if request.queue_wait_ms() > request.deadline_remaining_ms():
            record_metric("requests_shed_total", reason="stale_in_queue")
            return Rejected(retry_after=0)  # caller's deadline is already blown
        self.in_flight += 1
        return Admitted(on_complete=lambda: self._release())

    def _release(self):
        self.in_flight -= 1
```

Note what's *not* in this snippet: no database call, no downstream RPC, no lock contention beyond an in-process counter. The admission check has to be cheaper than the thing it's gating, or it becomes its own bottleneck.

One subtlety worth naming explicitly: **the trigger should fire on symptoms of overload (queue depth, latency, in-flight count), not on absolute request rate.** A raw requests/second threshold has to be re-tuned every time you scale hardware or a dependency gets faster or slower. Queue depth and latency-based triggers stay correct automatically because they measure the thing you actually care about — are you keeping up — rather than a proxy for it.

### Priority-based shedding: what goes first

Once you know you have to shed *something*, shedding indiscriminately (randomly rejecting X% of everyone) is rarely the best policy, because not all requests are equal. Priority-based shedding ranks requests and drops from the bottom.

Common priority axes, often combined:

- **Business criticality.** A checkout request matters more than a "you might also like" recommendation widget. A payment webhook matters more than a nightly analytics export. This usually requires the request to carry an explicit priority (a header, a field, a queue name) set by whoever issues it — it's rarely inferrable from the request alone.
- **Freshness / deadline.** If a request has already been queued longer than the client's timeout, serving it now only wastes work — the client has already given up and possibly retried elsewhere. Shed it immediately rather than finishing it. This is deadline propagation (L02) feeding directly into shedding policy: if you propagate the caller's remaining deadline, you can shed anything whose deadline has already expired without wasting a cycle on it.
- **Cost to serve.** A request that's about to trigger three downstream calls and a large computation is a worse candidate to admit under pressure than a cache-hit lookup, because admitting it costs you more of the scarce resource you're trying to protect.
- **New work vs. in-flight work.** Most systems bias toward finishing what's already started (sunk cost is partly paid, and the caller has already been waiting) and shedding *new* admissions first. This is why concurrency limiters gate entry, not completion.
- **Retry vs. original request.** If you can distinguish a retried request from a first attempt (e.g., a retry-count header), some systems deprioritize retries under load — because a caller retrying into an overloaded system is exactly the amplification pattern from L04 that made things worse in the first place.

A concrete example of layered priority, the way a payments platform might structure it:

```
Priority tier 1 (never shed unless truly out of capacity):
  - Payment capture / refund requests
  - Auth callbacks from card networks (they have their own SLAs and retry storms)

Priority tier 2 (shed first under moderate overload):
  - Read-only account balance / history queries
  - Receipt generation

Priority tier 3 (shed first, always, under any overload):
  - Analytics / usage event ingestion
  - Non-critical webhooks (e.g., "export to your accounting tool" sync)
```

This is the same idea Google SRE calls "criticality" — requests are tagged CRITICAL_PLUS, CRITICAL, SHEDDABLE_PLUS, SHEDDABLE — and every layer of the stack, from the load balancer to the individual service, sheds from the bottom of that list first, consistently, so a SHEDDABLE request doesn't survive at one layer only to consume capacity that a CRITICAL request needed at the next layer.

### What the caller sees: the contract, not a hang

This is the part teams most often get wrong, because it's tempting to think load shedding is purely a server-side concern. It isn't — it's a contract, and both sides have to honor it.

The worst possible outcome is a **hang**: the shed request is accepted into a queue, sits there, and eventually times out from the *caller's* side with no useful signal, having consumed a connection and a thread on both ends the whole time. This is strictly worse than an immediate rejection — it's slower to detect, it ties up caller-side resources (recall bulkheads, L06: a hung call is exactly what starves a caller's own pool), and it gives the caller no actionable information.

What a shed request should look like instead:

- **Fast, explicit rejection.** HTTP 503 Service Unavailable (not 500 — 503 says "I'm fine, just busy," which is the truth and tells the caller this is retryable-with-backoff, not a bug to report). gRPC `RESOURCE_EXHAUSTED` or `UNAVAILABLE`. A message broker NACK that returns the message to the queue rather than acking a message you never processed.
- **A `Retry-After` header (or equivalent)** telling the caller how long to back off, ideally derived from your own estimate of when capacity will free up — this turns your shedding decision into useful information for the caller's own backoff policy (L04), rather than making them guess.
- **Rejection at the cheapest possible point.** Ideally at a load balancer or API gateway before the request even reaches application code — see "produce the artifact" below for where in the stack this actually lives.
- **A metric, not just a log line.** Every shed request should increment a counter (`requests_shed_total{reason="queue_full", tier="sheddable"}`) — you cannot tune a shedding policy you can't see. Shedding that fires silently is worse than not testing it (see L09) because you won't know it's protecting you until an incident postmortem.

On the caller side, the contract only pays off if the caller actually implements the other half: treat a 503/`RESOURCE_EXHAUSTED` as a **signal to back off**, not just "try again immediately." A caller that receives 503, ignores `Retry-After`, and immediately retries is doing to your front door exactly what an unbounded retry storm does to a downstream dependency in L04 — the two lessons are mirror images of each other, one at the calling edge, one at the serving edge.

## The workflow

1. **Identify the scarce resource that actually limits your capacity.** Threads? DB connections? A single-threaded downstream dependency? Memory holding queued requests? You can't build an admission-control trigger until you know what you're actually protecting. This is almost always found by load-testing to failure, not by guessing (see L09).
2. **Pick an admission-control signal** from the table above — start with a simple concurrency/queue-depth limit; graduate to adaptive/latency-based once you have production traffic patterns to tune against.
3. **Bound every queue in the request path explicitly.** Thread pool queues, connection pool wait queues, message broker consumer prefetch — anything currently set to "unbounded" (which is the default in a lot of frameworks) is a landmine. Give it a finite size and decide what happens when it's full. Queues hide in more places than people expect — check all of these:
   - The application server's request thread pool queue (e.g., Tomcat's `acceptCount`, a Node.js event loop's pending callback backlog, a Go server's unbounded goroutine-per-request spawn)
   - Client-side connection pool "wait for a free connection" queues (an HTTP client or DB driver pool with no `maxWaitTime` will queue callers indefinitely)
   - Message broker consumer prefetch / unacked message counts (an unbounded Kafka consumer buffer or SQS long-poll batch size can silently pull far more than you can process)
   - In-process work queues behind async job dispatch (`ExecutorService` with `LinkedBlockingQueue` defaults to unbounded in Java; `asyncio.Queue()` defaults to unbounded in Python)
   - The OS socket backlog itself (`somaxconn` / `backlog` argument on `listen()`) — usually fine to leave as a last-resort bound, but worth knowing it's there
4. **Define priority tiers for your request types**, and make priority a first-class, explicit property of a request (header, field, queue), not something inferred implicitly. Get business sign-off on the ranking — this is a product decision as much as an engineering one ("is it OK that during an overload, analytics events get dropped before checkout requests?").
5. **Decide the caller-facing contract**: status code, response body, `Retry-After` semantics. Write it down. This is now part of your API contract (see the `api-design` and `rest` guides) — document it like any other response code.
6. **Push shedding as close to the edge as possible.** Shedding at the load balancer or gateway is cheaper than shedding inside application code, which is cheaper than shedding after you've already made a downstream call. Layer it: cheap coarse shedding at the edge, finer-grained priority shedding inside the service.
7. **Instrument every shed decision** — counter by reason and tier, plus the queue-depth/latency signal that triggered it — so you can see the mechanism fire in dashboards, not just infer it happened from a spike in caller-side errors.
8. **Load test to the failure point on purpose**, watch what actually happens at 100%, 150%, 300% of capacity, and confirm the system degrades to "serving X% of traffic well" rather than "serving 0% of traffic slowly." This is where L07 hands off to L09 (proving resilience) — a shedding policy you haven't load-tested is a hypothesis, not a mechanism.
9. **Revisit priority tiers and thresholds periodically** — criticality changes as the product changes (a feature that was optional last year might be load-bearing now).

## Produce the artifact

**The system:** `orders-api`, a service that accepts order-placement requests, does inventory checks (calls `inventory-svc`), and writes to a primary datastore. Normal capacity: ~800 req/s at p99 < 200ms. It also serves a secondary, non-critical endpoint used by an internal analytics dashboard to poll recent order counts.

### Load-shedding policy: `orders-api`

**Trigger (the signal):**
Primary signal is in-flight request count via a concurrency limiter (semaphore-gated), set adaptively using a gradient algorithm (à la Netflix `concurrency-limits`) that estimates capacity from the observed latency-vs-throughput curve, re-evaluated every 1,000 requests. Backstop signal: if queue wait time for any request exceeds 150ms (75% of the 200ms p99 budget), that request is shed immediately regardless of concurrency count — no point finishing work the caller has likely already given up on.

```
if in_flight >= adaptive_limit:
    shed(reason="concurrency_limit")
if queue_wait_ms(request) > 150:
    shed(reason="stale_in_queue")
```

**Priority order (what gets dropped first):**

| Tier | Request type | Shed at |
|---|---|---|
| 0 — never shed except true saturation | `POST /orders` (order placement) | Only when adaptive limit is fully exhausted |
| 1 — shed first under moderate load | `GET /orders/{id}` (order status lookup) | When in_flight > 80% of adaptive limit |
| 2 — shed always under any overload signal | `GET /orders/recent-count` (internal analytics poller) | When in_flight > 50% of adaptive limit, or unconditionally if `X-Priority: low` header present |

Enforcement point: the analytics poller is required to send `X-Priority: low`; the gateway sheds anything tagged `low` first, before tier-0/1 traffic is touched at all — coarse shedding at the edge, before it costs `orders-api` any CPU.

**What the shed caller sees:**

- HTTP `503 Service Unavailable`
- Header `Retry-After: 2` (seconds — derived from the adaptive limiter's current estimate of time-to-recovery; a static fallback of 2s is used if no estimate is available)
- Body:
```json
{
  "error": "service_overloaded",
  "message": "orders-api is at capacity. Retry after backoff.",
  "retryable": true
}
```
- Metric emitted: `orders_api_requests_shed_total{reason, tier}` incremented before the response is written, so shedding is visible in dashboards in real time, independent of client-reported error rates.
- Explicitly **not**: a hang, a generic 500, or a response that looks like a bug rather than a capacity signal. The order-placement client's own retry policy (L04) is written to treat this 503 as backoff-and-retry, capped by its existing retry budget — it does not treat it as "fatal, alert on-call," because a shed request under this policy is expected, monitored behavior, not an incident by itself. (A *sustained high rate* of shedding is a paging alert — see `slos-and-alerting`.)

**Walking the policy through an actual spike.** Say a marketing push doubles traffic for twenty minutes: `orders-api` goes from 800 req/s to 1,600 req/s against a measured knee of ~1,100 req/s (found by the load test in step 9 of the workflow). Here's what the policy above does, second by second:

1. In-flight count climbs past the adaptive limit within the first few seconds. The gateway is already shedding all `X-Priority: low` (tier 2, the analytics poller) traffic before it reaches `orders-api` at all — that alone recovers a few percent of headroom, though not enough on its own.
2. In-flight crosses 80% of the adaptive limit. `GET /orders/{id}` (tier 1) starts getting 503s. The order-status page in the customer app shows a "checking status, one moment" retry state instead of a spinner that eventually times out blank.
3. `POST /orders` (tier 0) keeps being admitted, and because tiers 1 and 2 stopped consuming capacity, its own p99 latency stays close to the 200ms target instead of degrading along with everything else — checkout, the revenue-bearing path, is protected at the direct expense of status lookups and analytics.
4. The adaptive limiter's gradient estimate ticks the ceiling down slightly, since observed latency at the current concurrency is higher than its target — this is the "adaptive" part doing its job without a human touching a config value.
5. Twenty minutes later, traffic returns to 800 req/s. In-flight count drops below every threshold, tier 1 and tier 2 traffic is admitted again automatically, and `requests_shed_total` returns to its baseline near-zero rate — visible on the dashboard as a clean rectangular blip, not a rolling incident.

The alternative — no tiering, no adaptive limit, just an unbounded thread pool — would have produced a slow-motion collapse across all three endpoints simultaneously somewhere around minute 3, with `POST /orders` (the endpoint that actually makes money) failing right alongside the analytics poller that nobody would have missed.

## Pitfalls

- **Unbounded queues everywhere by default.** Most thread pools, connection pools, and async job queues ship with no size cap unless you set one. "Unbounded" isn't neutral — it's a decision to convert every overload into an OOM or a death-spiral instead of a controlled shed. Audit every queue in the request path.
- **Shedding after the expensive work is already done.** Rejecting a request after you've already called the database is not load shedding — it's just a slow, wasteful failure with a rejection stapled on the end. Shed at the front door, before any real cost is incurred.
- **Random/uniform shedding when priority information exists.** Rejecting an arbitrary 20% of traffic treats a checkout request the same as a recommendations-widget request. If you can distinguish critical from sheddable traffic, uniform shedding is leaving an easy win on the table.
- **No caller-side contract — shedding into a hang.** A 503 that the caller doesn't check, or a TCP RST with no application-level signal, is nearly as bad as no shedding at all: the caller still burns a thread/connection waiting to find out something went wrong.
- **Static thresholds that rot.** A concurrency limit tuned for last year's hardware or last year's dependency latency silently becomes wrong — too conservative (wasting capacity) or too permissive (no longer protecting you) as the system changes. Prefer signals that measure current reality (latency, queue wait) over hardcoded numbers, or commit to revisiting hardcoded numbers on a schedule.
- **Retry storms defeating the shed.** If a caller ignores `Retry-After` and retries immediately, and you have many such callers, shedding just relabels the same flood of requests without reducing it — you're still doing the (cheap) work of rejecting everyone, but at volume that can itself become a denial-of-service. Backoff has to be honored on the caller side for shedding to actually relieve load; this is why L04 and L07 are a matched pair.
- **Shedding decided too far downstream.** If `orders-api` sheds gracefully but the load balancer in front of it queues indefinitely before requests ever reach `orders-api`, the graceful shedding never gets a chance to fire — the queue in front of it becomes the unbounded one instead. Backpressure has to be enforced at every hop, not just the last one.
- **Treating "shed" and "error" as the same signal downstream.** If your alerting fires the same page for a normal, working shedding mechanism as it does for an actual outage, on-call learns to ignore both. Shedding at a low, steady rate under load is the system *working as designed* — alert on the rate crossing an abnormal threshold, not on its mere existence (see `slos-and-alerting`).
- **No load test to find the actual knee.** Teams frequently set concurrency limits from a guess ("we have 200 threads, so... 150?") rather than from an empirical load test that finds where latency actually degrades. Guessed limits are wrong in both directions and you won't know which until an incident tells you.
- **Confusing rate limiting with load shedding.** Rate limiting (typically per-client, e.g., "100 req/min per API key") protects fairness and prevents abuse; it's usually a fixed quota unrelated to your current real-time capacity. Load shedding protects the service's actual capacity right now, regardless of which client sent the request. A service can be well within every client's rate limit and still be overloaded in aggregate — rate limiting alone does not substitute for admission control based on real-time load.

## Terms used

- **Backpressure** — a downstream stage signaling an upstream stage to slow down or stop sending work, rather than silently absorbing unbounded work it can't process in time; can be transport-level (TCP flow control), protocol-level (gRPC/HTTP2/reactive streams), or application-level (bounded queues, concurrency limiters).
- **Load shedding** — deliberately rejecting some incoming work when overloaded, cheaply and immediately, so the work that is accepted can still be served within its latency budget.
- **Admission control** — the general mechanism of deciding, before doing any work, whether to accept a unit of work at all; the trigger that decides *when* to shed.
- **Priority-based shedding** — ranking request types (or individual requests) by business criticality, freshness, or cost-to-serve, and dropping from the bottom of that ranking first when shedding is required.
- **Concurrency limiter** — a mechanism (often a semaphore or an adaptive algorithm) that caps how many requests may be in flight simultaneously, rejecting or queuing new ones beyond the cap.
- **Adaptive throttling / adaptive concurrency limit** — a limit that self-tunes based on observed latency-vs-throughput behavior (e.g., a gradient/AIMD-style algorithm) rather than a fixed, manually chosen number.
- **Criticality (tiering)** — Google SRE's term for tagging requests (CRITICAL_PLUS / CRITICAL / SHEDDABLE_PLUS / SHEDDABLE) so every layer of a stack sheds consistently from the least-critical tier first.
- **Queue wait time / deadline-aware shedding** — shedding a request once it has already waited longer than the caller's remaining deadline, since completing it late serves nobody and only wastes capacity.
- **503 Service Unavailable / RESOURCE_EXHAUSTED** — the HTTP/gRPC status codes that signal "I'm healthy but at capacity, this is retryable" as distinct from a 500-class "something is broken" error.
- **`Retry-After`** — a response header (or equivalent field) telling a shed caller how long to wait before retrying, ideally derived from the server's own estimate of when capacity will free up.
- **Retry amplification** — the failure pattern (introduced in L04) where callers retrying into an already-overloaded system add load faster than the system can shed it, defeating the shedding mechanism; the reason shedding and backoff must be designed together.

## Going deeper

- Google, *Site Reliability Engineering*, Chapter 21 ("Handling Overload") and Chapter 22 ("Addressing Cascading Failures") — the canonical treatment of criticality-based shedding, adaptive throttling, and how unmanaged overload turns into cascading failure across a fleet.
- Netflix Tech Blog, "Performance Under Load" and the `concurrency-limits` library (Netflix/concurrency-limits on GitHub) — a concrete, production-proven implementation of adaptive, gradient-based admission control.
- AWS Builders' Library, "Using load shedding to avoid overload" and "Timeouts, retries, and backoff with jitter" — paired articles that make the same point this lesson does: shedding and backoff are two halves of one contract.
- Jeffrey Dean and Luiz André Barroso, "The Tail at Scale" (CACM, 2013) — on how queuing and tail latency compound in large fan-out systems; the theoretical grounding for why bounding queues matters so much at scale.
- See also `../sre-reliability-engineering/_index.md` for the broader operational context this mechanism lives in, `../backend-performance/_index.md` for capacity planning and load testing methodology, and `../slos-and-alerting/_index.md` for how to alert on shedding rate without paging on healthy, expected behavior.
- Sibling lessons: backpressure only matters because you've already bounded how long a call is allowed to take (L02 — timeouts and deadline propagation feed directly into deadline-aware shedding); it exists in the same family as circuit breakers (L05, which protect *you* from a sick dependency) and bulkheads (L06, which stop one dependency from starving another) — together the three form the "protect the caller / protect yourself / protect your neighbors" triad. Next: L08 asks what a request that *does* get through, but hits a degraded dependency, should actually do — fail safe or fail open.
