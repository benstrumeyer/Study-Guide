# L09 · Performance, Scaling, Reliability, and Observability

By this point you can build a backend that does the right thing: it answers requests correctly (L1–L3), stores data with integrity (L4–L5), keeps out people who shouldn't be there (L6), moves slow work off the request path (L7), and is structured to manage the cost of change (L8). None of that guarantees it survives real traffic. A backend that is correct at ten requests a second and falls over at ten thousand is a demo. This level is where you learn to make a system fast, keep it standing under load and partial failure, and — because you cannot fix what you cannot see — build the instrumentation to look inside it while it runs.

The arc: L2 taught you concurrency exists; here you measure and exploit it. L4 taught you the N+1 query is a bug; here you find it in a live system before a user files a ticket. L7 taught you idempotency for safe message redelivery; here that same property makes network retries safe. Nothing here is new subject matter so much as the previous levels put under load and given a stopwatch and a flashlight. What comes after (L10) is judgment — deciding how much of this machinery a given system actually needs — and you can't make that judgment until you've built the machinery once and felt why each piece exists.

Four connected topics: measuring performance, scaling past one machine, surviving the failures that become mathematically guaranteed once you have enough moving parts, and seeing inside the system well enough to operate it in production.

## Part 1: Measuring performance honestly

### Latency vs. throughput — two different axes

**Latency** is how long one request takes, start to finish. **Throughput** is how much work the system gets done per unit time — requests per second, jobs per minute. These are different axes and don't always move together: a batch system can have terrible latency (a job takes ten minutes) and excellent throughput (ten thousand jobs an hour in parallel); a web server can have great latency and terrible throughput if it handles one request at a time. When someone says "we need better performance," ask which axis they mean — the fixes differ. Latency improves by making individual work faster (better queries, less serialization, fewer network hops); throughput improves by doing more work in parallel (more workers, more connections, batching).

They interact, and **Little's Law** makes the interaction concrete: the average number of requests in flight equals arrival rate times average time in the system (L = λW). The intuition: if requests start taking longer while new ones keep arriving at the same rate, the number sitting in the system simultaneously grows — and those in-flight requests consume threads, connections, memory, file descriptors. This is exactly how a slow dependency cascades into a full outage: a downstream call that took 50ms starts taking 2 seconds, concurrent in-flight requests balloon 40x, and your connection or thread pool exhausts even though traffic never changed. When someone asks "why did a small latency regression become a total outage," Little's Law is the answer: latency and concurrency are coupled, and finite resources don't care which one you blame.

### Percentiles, not averages

The most common performance-measurement mistake is reporting an average. Latency distributions are almost never symmetric — they have a long right tail. If 99 requests take 20ms and one takes 5 seconds, the average is about 70ms, which describes nobody's experience: it smears a fast majority and a terrible minority into a number that represents neither.

So you report **percentiles**: p50 (median), p95, p99, sometimes p99.9. p50 is what a typical request feels like. p99 is what your unhappiest-but-not-rarest users feel, and it matters most for two reasons. First, a page that makes 20 backend calls only needs *one* of them to hit the p99 tail for the whole page to feel slow — tail latency compounds across a request's dependency graph, so systems with many internal calls are far more exposed to their own tails than a single-endpoint benchmark suggests. Second, the tail is the first thing to fall over under added load: a p99 already 10x the p50 means whatever causes that spread (GC pauses, lock contention, a slow dependency, cache misses) will get worse as load grows. A staff engineer reads the *shape* of the distribution — how far p99 sits from p50 — as a leading indicator of how close the system is to a cliff, not just whether the median looks fine today.

> **Common misconception:** that you can average percentiles across machines or time windows. Percentiles are non-linear; averaging two p99s yields a mathematically meaningless number. Aggregate the raw histogram/distribution data first and compute the percentile once (most metrics systems do this correctly under the hood) — hand-averaging reported percentiles is the anti-pattern.

### Finding bottlenecks by profiling, not guessing

Every engineer has a favorite theory about what's slow, and it's usually wrong — the code that *looks* expensive (a big loop, a complex calculation) is often fast in-memory CPU work, while the innocuous line (`user.orders` on an ORM object) triggers a database round trip. The discipline: measure before you optimize. Profile the actual request, see where wall-clock time actually goes, fix that.

The usual suspects repeat across every codebase:

- **The N+1 query** (L4): one query for a list, then one per item for related data. Twenty items means 21 queries where one join or a batched `WHERE id IN (...)` would do. The single most common backend performance bug, diagnosable by counting queries per request — roughly N+1 queries for a list of N things is your bug.
- **The lock** — a mutex, a database row lock, a runtime global-interpreter-style serialization point — forcing parallelizable work to run one-at-a-time. Profiling shows threads "waiting," not "running."
- **The synchronous external call** — a handler blocking on a third-party API, slow downstream service, or DNS lookup with no timeout, holding a thread or connection the whole wait. This is where L2's concurrency model bites: thread-per-request servers tie up one thread per stuck call; on an event loop, a *blocking* call can freeze the whole process.
- **Serialization/deserialization overhead** — turning objects into JSON and back is not free, and at high throughput it shows up.
- **Missing or wrong indexes** (L4 again) — a full table scan on a large table gets worse as the table grows, which is why it "used to be fine."

The tools are profilers, query logs with timing, and — most valuably in production — the tracing you'll build later in this level, because a trace shows span by span where a slow request's time went. What separates senior from junior here isn't cleverness; it's refusing to change code on a hunch: reproduce the slowness, measure where it lives, fix that specific thing, measure again to confirm the number moved.

## Part 2: Scaling — doing more without falling over

### Vertical vs. horizontal

**Vertical scaling** (scale up) gives one machine more CPU, memory, or faster disks. Simplest lever — no code changes, no new failure modes — but bounded (there's a biggest machine you can rent) and it buys zero fault tolerance: one bigger machine still dies all at once.

**Horizontal scaling** (scale out) runs more instances and spreads load across them. This is the preferred direction at the application tier: it scales further, roughly linearly, and gives fault tolerance for free — one instance dies, the others keep serving. The catch, and it's why L1's statelessness and L6's externalized sessions suddenly matter concretely: **horizontal scaling requires the service to be stateless**. If a user's session lives in one instance's memory, you can't freely route their next request elsewhere — you either need sticky sessions (same client always routed to the same instance, which reintroduces a per-client single point of failure and unbalances load) or you externalize the state (sessions in Redis, not in-process — exactly what L6 set up). The general principle: anything you scale horizontally must not hold state only it knows about. Stateless compute in front of stateful storage is the shape almost every scalable backend takes.

### Load balancers and load-balancing strategies

A **load balancer** sits in front of your instances and decides which one handles each request. Common strategies: round-robin (rotate in order — simple, assumes roughly equal request cost), least-connections (send to the instance with fewest in-flight requests — better when cost varies), and hashing strategies (route by hash of client IP or session key — how you'd implement sticky sessions if forced to). The load balancer also health-checks: it stops routing to an instance that's failing or hasn't finished starting — the readiness-probe mechanism covered below.

**Pitfall:** sticky sessions look convenient and quietly cap your scalability and resilience. They're a stopgap for state you haven't externalized yet; the fix is almost always to externalize the state, not lean on stickiness permanently.

### Scaling the database

Your application tier scales out easily because it's (ideally) stateless. Your database is where state actually lives, and it's much harder to scale: writes must go somewhere authoritative, and two machines both believing they're authoritative for the same row is how you get lost updates and split-brain corruption.

The scaling path, in order of the complexity each step costs:

1. **Read replicas** (recalling L5): one primary takes all writes; read-only replicas stay in sync via replication and serve read-heavy traffic — which is most traffic in most systems. Scales read throughput close to linearly; the first, cheapest, most common lever. The cost is replication lag: a replica can be slightly behind the primary, so a read immediately after a write can miss it. Manage this by routing read-your-own-write scenarios (a user who just posted a comment and reloads) back to the primary, or by accepting the staleness window where it's harmless.

2. **Caching** (recalling L5): before scaling the database further, remember a well-placed cache in front of it often eliminates the need entirely for a given hot read path — cheaper than replicas or sharding, and you already have the tools from L5.

3. **Sharding / partitioning**, as the last resort: split the dataset across independent database instances by a shard key (user ID, tenant ID, region), so each shard holds a slice and takes writes independently. Genuinely powerful — it's how you scale writes and total storage past one machine — but the cost is steep: cross-shard queries and transactions become hard or impossible to do atomically (echoing L8's operational tax of distribution); resharding a hot or oversized shard is a genuinely difficult migration; and every query pattern not aligned with the shard key becomes an expensive scatter-gather across all shards.

```mermaid
flowchart TD
    A[Database under pressure] --> B{Mostly reads?}
    B -- yes --> C[Add read replicas<br/>route reads to them]
    C --> D{Hot read path remains?}
    D -- yes --> E[Cache in front of the DB]
    B -- no / writes are the constraint --> F{Exhausted replicas + caching,<br/>with evidence write throughput<br/>or storage is the limit?}
    E --> F
    F -- yes --> G[Shard by a key aligned<br/>with your query patterns]
    F -- no --> H[Do NOT shard yet]
```

**Takeaway: replicas first, then caching; shard only with concrete evidence that a single primary's writes or storage are the actual constraint.**

> **Common misconception:** that sharding is what "real scale" looks like, so it's smart to shard early. Reaching for sharding before exhausting replicas and caching is the most expensive wrong turn in this level — it's very hard to undo once your application code and data model assume it.

## Part 3: Reliability — designing for a world where everything fails

At small scale, failures are rare enough to ignore. At scale — enough dependencies, network hops, and instances — something is *always* failing somewhere: a downstream API is slow, a connection drops, a disk fills, an instance dies mid-request. Reliability engineering accepts that fact and supplies patterns that assume it. Every pattern below answers the same question: *given that this call might fail or hang, how do I stop that from taking down more than it has to?*

### Timeouts

A **timeout** is an upper bound on how long you'll wait for an operation before giving up. It sounds trivial but is the single most under-implemented reliability pattern, because "just call the API and wait" is what code looks like by default — until a dependency hangs (not fails, *hangs*: TCP connections can sit open with no response for a very long time), every thread or connection calling it piles up, and Little's Law does the rest: in-flight requests balloon, the pool exhausts, and your service is down because someone else's is slow. Every external call — HTTP, database query, cache lookup — needs an explicit timeout tuned to a reasonable worst case, not the library default (often "no timeout" or unreasonably long).

### Retries with backoff and jitter

If a failure looks transient (network blip, 503, timeout), retrying is often right — but retrying immediately is dangerous at scale: if a struggling service's thousand callers all retry instantly, you've doubled load on the thing already struggling. That's a "retry storm," and it's how a hiccup becomes an outage. **Exponential backoff** — waiting longer between successive retries, often doubling — gives the dependency room to recover. **Jitter** — randomness added to the backoff delay — solves a subtler problem: without it, clients that all failed at the same moment retry in synchronized waves, re-overwhelming the service just as it starts recovering. Jitter spreads the waves out.

> **Common misconception:** that adding retries makes an operation safer. Retries are only safe when the operation is **idempotent** — the direct payoff of L3's idempotency keys and L7's idempotent consumers. Retrying a `GET` is always safe. Retrying a non-idempotent `POST` (charge a card, send an email) after a timeout — where the first attempt may have succeeded and only the *response* was lost — can double-charge or double-send. Every retry policy is implicitly a bet that the operation underneath is idempotent; if it isn't, make it so before adding the retry, not after.

### Circuit breakers

A **circuit breaker** watches the failure rate of calls to a dependency, and once failures cross a threshold, it "opens": for a cool-down period it stops calling the dependency at all, failing immediately (or falling back) instead of sending requests very likely to fail or hang. This does two things bare retry-with-backoff doesn't: it protects the *caller* (you stop burning threads and connections on doomed calls) and the *dependency* (you stop keeping it underwater with continuous retries). After the cool-down, the breaker goes half-open, lets a small probe of requests through, and either closes (recovered) or re-opens (still broken).

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failure rate crosses threshold
    Open --> HalfOpen : cool-down elapses
    HalfOpen --> Closed : probe requests succeed
    HalfOpen --> Open : probe requests fail
    Closed --> Closed : calls flow normally
    Open --> Open : calls fail fast / fall back
```

**Takeaway: retries handle a single transient blip; a circuit breaker handles a sustained-broken dependency, where continuing to try is actively harmful to both sides.**

### Bulkheads

A **bulkhead** isolates the resources one dependency uses from those another uses — separate thread pools, connection pools, rate limits — so when one dependency goes bad and consumes its allotment, it can't also starve your healthy dependencies. Named for a ship's watertight compartments: a hull breach floods one compartment, not the ship. Without bulkheads, one misbehaving downstream call (a slow recommendation service) can exhaust the global thread pool, and unrelated healthy requests (checkout, login) fail purely because they compete for the same starved pool. This is one of the most common causes of "unrelated feature outage" postmortems: a shared pool with no isolation.

### Graceful degradation and fallback

**Graceful degradation** is the principle that a non-critical failure should degrade the experience, not break it. If recommendations are down, the product page should render without recommendations rather than 500ing because one non-essential call failed. This requires deliberately distinguishing critical dependencies (without which the request genuinely cannot be served — the primary database for the resource itself) from non-critical ones (recommendations, "recently viewed," analytics), and wrapping non-critical ones so failure produces a **fallback** (empty list, cached stale value, default) instead of an exception that kills the whole response. It's a design decision made when you add the dependency, not retrofitted during an incident: for every external call, decide up front "if this fails, what should the user see."

### Backpressure and load shedding

**Backpressure** is a system signaling upstream producers to slow down when it can't keep up, rather than silently absorbing unbounded work until it falls over (a queue growing forever, a connection backlog exhausting memory). **Load shedding** is the blunter, request-facing version: when overloaded, deliberately reject some requests (typically a fast 503) so the ones you accept can still be served well. Counterintuitively, rejecting some traffic on purpose during overload is often what keeps the system serving anyone at all — trying to serve everyone past capacity tends to degrade to serving no one, as everything times out together.

### Rate limiting

**Rate limiting** caps how much traffic a client can send in a window, protecting against abuse (a client hammering an endpoint, deliberately or by bug) and unfair monopolization of shared capacity. The standard algorithm is the **token bucket**: tokens refill at a steady rate, each request spends one, and an empty bucket means requests are rejected or delayed until it refills. This allows short bursts while bounding the average rate — usually what you want, versus a strict fixed-window limit that permits a double burst at a window boundary or feels unfairly rigid mid-window.

### Redundancy, failover, and the SPOF you can't actually eliminate

**Redundancy** — running more than one of a component — is what makes **failover** possible: when the primary dies, traffic shifts automatically to a standby. It's the mechanism under horizontal scaling's fault tolerance and under database high-availability (a standby ready for promotion).

> **Common misconception:** that you can "eliminate the single point of failure." You cannot eliminate a **SPOF**; you can only push it further out. Put a load balancer in front of redundant app servers and the load balancer is now the SPOF — make *it* redundant, and its redundancy mechanism (DNS, a virtual IP) can itself fail. Every redundancy layer pushes the remaining SPOF one level further away and makes it rarer, but there is always a bottom layer — power, a region, root DNS — where redundancy stops. A staff engineer's job isn't chasing an impossible zero; it's knowing exactly where the current SPOF sits, whether that risk is acceptable for the system's actual requirements, and being honest about the boundary.

## Part 4: Observability — seeing inside a system you can't attach a debugger to

Everything above makes the system perform and survive; none of it works without the ability to see what's happening. In production you cannot step through with a debugger — the system is live, distributed, and the failure you're chasing may have happened once, three minutes ago, on an instance since replaced. **Observability** is the property of being able to understand a system's internal state from its external outputs, and it rests on three pillars.

### The three pillars

**Structured logs.** Instead of free-form strings, emit machine-parseable records — JSON or equivalent key-value structure — with consistent fields: timestamp, log level, service name, and critically a **correlation ID** (also called a trace ID) attached to a request when it enters the system and threaded through every log line it touches, on every service it passes through. Structured logs are searchable at scale in a way free text never is: "show me every log line for correlation ID X" reconstructs exactly what happened to one request, across every service, in order.

**Metrics.** Numeric time-series — counts, rates, durations — aggregated for dashboards and alerting. Two conventions organize what to measure:

- The **RED method**, for anything request-driven (a service, an endpoint): Rate (requests/sec), Errors (failed-request rate), Duration (the latency distribution — percentiles, not averages). If you instrument nothing else, instrument RED — it answers "is this thing working and how well" for any request-serving component.
- The **USE method**, for resources (a machine, connection pool, queue, disk): Utilization (how busy), Saturation (how much work is queued waiting), Errors. USE tells you *why* RED looks bad — RED says the API is slow; USE on the connection pool shows it's saturated, which is your actual root cause.

**Distributed traces.** A **trace** is the end-to-end record of one request across services; a **span** is one timed unit of work within it (a database query, an HTTP call, a cache lookup), tagged with start time, duration, and metadata. Traces are stitched together by propagating the same correlation/trace ID across every hop, and the payoff is direct: a slow request becomes a waterfall diagram showing exactly which span, in which service, ate the time — Part 1's profiling applied continuously in production.

**How they compose:**

```mermaid
flowchart TD
    A[Metric dashboard / alert:<br/>p99 on checkout jumped at 14:02] -->|something is wrong| B[Pull a trace for a slow<br/>request in that window]
    B -->|which span is slow:<br/>the payment-service call| C[Filter structured logs by that<br/>request's correlation ID]
    C -->|why: specific error,<br/>retry, timeout firing| D[Root cause]
```

**Takeaway: metrics tell you *something* is wrong, a trace tells you *where*, logs tell you *why* — each pillar answers the next "then what," so you need all three.**

### SLIs, SLOs, and error budgets

An **SLI (Service Level Indicator)** is a precise measurement of quality — "the fraction of requests to `/checkout` that complete successfully in under 300ms." An **SLO (Service Level Objective)** is a target for that SLI over a window — "99.9% over a rolling 30 days." The gap between 100% and the SLO is your **error budget**: at 99.9%, you're explicitly allowed 0.1% of requests to fail or be slow before breaking your promise. This reframes reliability from a moral absolute ("never fail") into a manageable engineering tradeoff: budget left, ship riskier changes faster; budget burned, slow down and invest in reliability instead of features. Writing the SLO down turns "is this reliable enough" from a vibe into a number engineering and the business agreed on in advance.

### Alert on symptoms, not causes

Alerts should fire on **user-visible symptoms** — SLI breached, error rate elevated, p99 above threshold — not on every internal cause that *might* lead to one (CPU at 80%, one of fifty background jobs slightly delayed, a non-critical dependency blipping). Alerting on every cause produces alert fatigue — pages for things that never hurt a user — which trains engineers to ignore alerts, which is how the *real* incident gets missed at 3am buried in noise. The discipline: page a human only when something is actually or imminently breaking the SLO; let causes surface as dashboards and context you check *after* a symptom alert says something real is wrong.

### Health checks: liveness vs. readiness

A **health check** is an endpoint an orchestrator or load balancer polls to decide whether an instance should receive traffic. The distinction:

- **Liveness**: is this process running at all, or deadlocked/crashed internally? Failing liveness typically triggers a restart.
- **Readiness**: is this instance ready to serve *right now* — warmed up, connected to its database, config loaded? Failing readiness removes it from rotation without killing it.

> **Common misconception:** that a liveness check should verify dependencies too. If liveness checks the database and the database blips, the orchestrator kills and restarts perfectly healthy instances that merely couldn't reach a flaky dependency at that instant — fixing nothing and adding restart churn to an already-degraded moment. Liveness asks "am I alive," not "is everything I depend on alive."

### Graceful shutdown and zero-downtime deploys

**Graceful shutdown**: when told to stop (deploy, scale-down, orchestrator eviction), an instance should stop accepting *new* requests, finish the ones in flight, close connections cleanly, then exit — rather than dying mid-request. This is what "connection draining" means in practice, and it's what makes deploys not visibly hurt users.

Combined with health checks (so the load balancer only routes to ready instances), that enables **zero-downtime deploys**:

| Strategy | How it works | Tradeoff |
|---|---|---|
| **Rolling deploy** | Replace instances a few at a time, most of the fleet serving throughout | Two versions briefly run side by side |
| **Blue-green deploy** | Stand up a full new environment (green) beside the old (blue); cut all traffic over once verified | Rollback is just switching back, but you pay for two environments |
| **Canary deploy** | Route a small fraction of real traffic to the new version, compare metrics, then roll forward or back | Bounds a bad release's blast radius to a small slice of users |

All three depend on the same primitives you just built: statelessness (any instance can serve any request), health checks (traffic only reaches ready instances), and graceful shutdown (retiring an instance doesn't drop in-flight work).

## How it all fits together

A real incident walks through most of this level in sequence. A downstream dependency slows. Without a timeout, calls pile up; Little's Law balloons in-flight requests; a bulkhead (if you have one) contains the damage to calls touching that dependency instead of a shared pool; a circuit breaker notices the failure rate and stops making it worse; graceful degradation serves a fallback so users see a slightly worse page, not an error. Meanwhile RED metrics show elevated errors and duration, the error budget burns, an alert fires on the symptom, you pull a trace to find the slow span, and follow its correlation ID into structured logs for the specific error. That loop — measure, contain, degrade gracefully, alert on the symptom, diagnose with traces and logs — is what this level trains you to run, under pressure, at 3am, on a system you didn't necessarily write.

## Check yourself

1. A downstream call's latency goes from 50ms to 2s while traffic stays constant. Using Little's Law, explain the mechanism by which this can take down your entire service.
2. Why is averaging the p99 values reported by ten instances wrong, and what should you do instead?
3. A retry policy is added to a payment `POST` call. What property must that operation have first, and what goes wrong without it?
4. Your orchestrator keeps restarting healthy instances every time the database blips. Which health-check mistake causes this?
5. What's the correct order of database-scaling levers, and what evidence justifies moving to the last one?

<details><summary>Answers</summary>

1. L = λW: with arrival rate constant and time-in-system up 40x, in-flight requests grow 40x. Each in-flight request holds a thread/connection/memory; the pool exhausts, and requests that never touch the slow dependency start failing too.
2. Percentiles are non-linear, so averaging them is mathematically meaningless. Aggregate the raw histogram/distribution data across instances first, then compute the percentile once (or use a metrics system that does histogram aggregation correctly).
3. Idempotency. Without it, a retry after a timeout — where the first attempt succeeded but the response was lost — can double-charge. Make the operation idempotent (e.g., idempotency keys from L3/L7) before adding the retry.
4. Liveness is checking a dependency (the database). Liveness should only ask "am I alive"; dependency readiness belongs in the readiness probe, which removes the instance from rotation without restarting it.
5. Read replicas → caching → sharding. Shard only with concrete evidence that a single primary's write throughput or storage is the actual constraint — sharding is the hardest step to undo.

</details>

## Prove it

**Handle:** Load-test the service, capture p50/p95/p99, find one real bottleneck by profiling and fix it (show the before/after tail latency); then add three reliability patterns to one external dependency call (timeout, retry with backoff+jitter, circuit breaker) and demonstrate graceful degradation when it is down; and instrument one endpoint end-to-end with a correlation ID flowing through logs, a latency metric, and a trace, then define one SLI and a matching SLO for it.

Completing this moves you past "it works on my machine" into "I can make a claim about how this system behaves under load, and back it with numbers." Percentiles instead of an average prove you understand why the tail matters more than the typical case. Fixing a bottleneck by profiling — with a before/after tail-latency comparison — proves you measure before you touch code and verify the fix actually moved the number. Wiring timeout, retry-with-backoff-and-jitter, and a circuit breaker onto one real dependency, then taking that dependency down to watch graceful degradation kick in, proves you can build a call that survives the failures this level treats as inevitable. And instrumenting one endpoint end-to-end — a correlation ID tying one request's logs, metric, and trace together, backed by an explicit SLI and SLO — proves you can see inside a running system well enough to operate it, not just build it and hope.

## TL;DR

- **Latency ≠ throughput**; Little's Law (L = λW) couples latency to concurrency — a latency regression alone can exhaust pools and cause an outage.
- Report **percentiles (p50/p95/p99), never averages**; never average percentiles — aggregate histograms first. p99-to-p50 spread is your headroom warning.
- **Profile, don't guess.** Usual suspects: N+1 queries, locks, blocking external calls, serialization cost, missing indexes.
- Scale the app tier **horizontally**, which requires **statelessness** — externalize sessions; sticky sessions are a trap.
- Database scaling order: **read replicas → caching → sharding (last resort, evidence required)**.
- Reliability toolbox: **timeouts on every external call, retries with exponential backoff + jitter (idempotent ops only), circuit breakers, bulkheads, graceful degradation with fallbacks, backpressure/load shedding, token-bucket rate limiting**.
- You can't eliminate the **SPOF** — only push it further out; know where yours currently is.
- Observability = **structured logs (correlation ID) + metrics (RED for services, USE for resources) + distributed traces**; metric says something's wrong, trace says where, logs say why.
- **SLI → SLO → error budget** turns reliability into a managed tradeoff; **alert on symptoms, not causes**.
- **Liveness ≠ readiness**; graceful shutdown + health checks + statelessness enable rolling, blue-green, and canary zero-downtime deploys.
