# L07 — Resilience Against Partial Failure

> **The slow dependency is more dangerous than the dead one**: a downstream service that stops responding within milliseconds lets callers fail fast and move on, but one that hangs for thirty seconds quietly drains every thread in your pool until the whole service goes dark.

**Tier:** Advanced  ·  **Lesson handle:** A resilience spec for one synchronous call path: timeout with rationale, retry policy (count / backoff / jitter / idempotency note), circuit-breaker thresholds, bulkhead choice, fallback behavior, and how it handles "slow, not down."

---

## Intuition

Imagine a large ocean liner — the kind built in the early twentieth century before naval architects learned their lessons. The hull is one continuous hollow space. A single breach anywhere along the waterline floods the entire hull; the ship goes down in minutes. Now imagine the redesigned ship: the hull is divided into watertight compartments. Water gets in, yes, but it fills only the compartment it entered. The doors seal. The rest of the ship stays buoyant. The vessel limps into port rather than sinking in open ocean.

That is a **bulkhead**. Naval engineers named the internal walls after the concept, and distributed-systems engineers borrowed the word whole.

Now picture the electrical panel in the basement of an older house. You plug in too many appliances on the same circuit. The wire starts to overheat. Without a breaker, the wire would eventually start a fire — a slow, catastrophic failure that consumes the whole house because the current kept flowing. The circuit breaker trips. The circuit goes dark, yes, but the house stands. You replace the fuse, find the overloaded circuit, redistribute the load. The breaker did not fix the problem; it contained it and gave you time to fix it safely.

That is a **circuit breaker** in software: not a solution to a downstream outage, but a fast, deliberate decision to stop sending requests into a failing dependency so that the failure does not cascade upward and take out everything that depends on you.

Both analogies share the same core idea: **a system designed for partial failure accepts that some parts will be compromised at any moment, and builds walls so that the compromised part cannot flood the healthy parts.** The alternative — a seamless, open interior — is elegant in good weather and lethal in a storm.

---

## What's actually happening

### Partial failure as the defining reality of microservices

When you split a system across process boundaries, you lose something that monolithic code takes for granted: the guarantee that a function call either returns or throws. In a monolith, if `userService.getProfile(id)` hangs, it hangs inside your own process. You notice immediately; the whole process is stuck. In a distributed system, `GET /users/{id}` hangs inside some other service on some other machine on the other side of a load balancer. Your service keeps receiving new requests. It dutifully makes new calls to the user service. Each call consumes a thread (or a connection, or a goroutine, or whatever your runtime uses to model concurrent work). The user service is still running — its health check is green — but it is just very, very slow. One by one your thread pool fills up. New requests queue. Eventually no thread is free to do anything, including serve requests that have nothing to do with the user service. Your service fails completely because of someone else's slowness.

This is the partial failure problem in its most treacherous form. The dependency is not down. It is slow. Naive health checks — "can I open a TCP connection?" — report it as healthy. Your monitoring shows no errors, only latency creeping up. By the time you notice, every downstream caller of your service is experiencing the same drain.

The engineering response is a toolkit of four interlocking patterns: **timeouts, retries, circuit breakers, and bulkheads**. They are not alternatives; they are layers of a single defense. You need all of them, tuned to work together.

### Timeouts: the mandatory first line

A timeout is a decision you make in advance: "I am willing to wait at most N milliseconds for this dependency. After that, I give up and handle the failure myself." Without a timeout, you are implicitly saying "I am willing to wait forever," which in a thread-per-request model means you are willing to hand that thread to the dependency permanently.

Every network call must have a timeout. This is not a suggestion; it is an architectural constraint the same way "every service owns its own data" is an architectural constraint. There is no correct timeout that applies universally. You derive it from the dependency's normal latency distribution: look at the 99th or 99.9th percentile of response time in healthy conditions, add a reasonable buffer, and use that. If a dependency normally responds in 50 milliseconds but occasionally takes 200 milliseconds, a 500-millisecond timeout is defensible. A 30-second timeout is not, unless you have a very specific contractual reason to wait that long.

Two common mistakes: setting timeouts too large (they become useless because threads drain before the timeout fires), and setting a single "connect timeout" without also setting a "read timeout." A connection can be established quickly and then the server can hang before writing the first byte of its response. Both need a bound.

Be aware that most HTTP client libraries default to no timeout, or to a very long one. The default is the wrong default. Override it explicitly in every configuration.

### Retries: recovering transient blips without causing storms

Networks are not reliable. A packet gets lost; a server restarts behind a load balancer; a connection pool briefly exhausts and then frees up. These are transient faults — they will resolve themselves in milliseconds or seconds. A caller that gives up immediately on the first transient error loses availability for no reason. Retries recover this availability.

But retries have a dark side. Done naively, they amplify load on a struggling dependency at exactly the worst time. Imagine five upstream services each retrying three times with no delay when the payment service slows down. The payment service is now receiving fifteen times its normal traffic from that cohort alone — plus it is receiving retries from every other upstream caller. You have turned a slowdown into a cascade failure triggered by the callers trying to help.

The solution is **exponential backoff with jitter**. After the first failure, wait a base interval before retrying — say, 100 milliseconds. After a second failure, double it — 200 milliseconds. After a third, double again — 400 milliseconds. The doubling caps at some maximum (often a few seconds). This spreading-out in time means retries do not all arrive simultaneously.

Jitter is equally important: instead of every caller waiting exactly 100 milliseconds, each waits for a random amount in the range 0 to 100 milliseconds (or some fraction thereof). Without jitter, all callers that got an error at the same moment will retry at the same moment, creating a synchronized thundering herd that overwhelms the recovering dependency in a fresh wave. Jitter desynchronizes them. The load arrives spread over time, giving the dependency room to recover.

**Idempotency is not optional when you retry.** If you retry a non-idempotent operation, you may execute it twice: once in the original call (which actually succeeded but whose response was lost in the network), and once in the retry. A payment that was charged twice. An email sent twice. A row inserted twice with a different primary key. Retries are only safe on operations where repeating them produces the same outcome. For read operations, this is free. For writes, you must design idempotency in: use an **idempotency key** (a unique client-generated ID passed with the request), and let the server detect and discard duplicate calls. If you cannot make an operation idempotent, you must not retry it automatically — or you must be explicit about the risk and accept it.

The retry budget also needs to be finite and small. Three retries is usually enough to handle transient network blips. More than five suggests you are trying to paper over a structural problem rather than retry a transient one.

### Circuit breakers: protecting the circuit from sustained failure

A circuit breaker wraps calls to a dependency and watches the recent history of those calls. It operates in three states.

**Closed** is the normal, passing-through state. Requests go out, responses come back, the breaker counts successes and failures in a rolling window. When the failure rate (or the absolute count of consecutive failures, depending on the implementation) crosses a configured threshold, the breaker trips to open.

**Open** means the breaker is no longer forwarding requests. It is failing fast — immediately returning an error (or a fallback) to every caller, without attempting a network call at all. This is counterintuitive: the breaker is making things fail faster, on purpose. The reason is that the dependency is evidently not handling requests; continuing to send load only makes its recovery slower. Failing fast also means threads are not held. The caller gets an error in microseconds instead of waiting for a timeout, so the thread is free to serve other requests. Open state also gives the downstream dependency a quieter period in which it might recover.

**Half-open** is a recovery probe state. After the breaker has been open for a configured reset interval (say, 30 seconds), it allows a small number of requests through as a test. If those requests succeed, the breaker closes — normal operation resumes. If they fail, the breaker re-opens and resets the interval. This is the mechanism that lets the system heal automatically when the dependency recovers, without requiring a human to manually reset anything.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate crosses threshold
    Open --> HalfOpen: reset interval elapses
    HalfOpen --> Closed: probe requests succeed
    HalfOpen --> Open: probe requests fail
```
*The probe in half-open is what lets the system heal without a human touching a reset button.*

A retry policy and a circuit breaker are usually configured as two composed layers around the same call, not hand-rolled:

```csharp
var retry = Policy
    .Handle<HttpRequestException>()
    .WaitAndRetryAsync(3, attempt =>
        TimeSpan.FromMilliseconds(100 * Math.Pow(2, attempt)) + Jitter());

var breaker = Policy
    .Handle<HttpRequestException>()
    .CircuitBreakerAsync(
        exceptionsAllowedBeforeBreaking: 10, // over a minimum volume window
        durationOfBreak: TimeSpan.FromSeconds(30));
```

Calibrating the thresholds requires thought. If you trip on three consecutive failures, you will trip constantly on any system with even small error spikes, causing false positives that cascade into unnecessary failures across your service. If you require a 50% failure rate sustained over 100 requests, a low-traffic path may never accumulate enough requests to trip even when the dependency is clearly struggling. Real implementations commonly use a hybrid: minimum request volume (do not trip if you have only seen five requests) combined with a failure percentage over a rolling time window.

Note that a circuit breaker does not eliminate the need for timeouts. In open state the breaker fails immediately without a network call, which is fast. But to know that a request failed (and thus update the failure counter), you need it to fail, and a hanging request only fails when its timeout fires. The timeout is what converts "infinitely slow" into "failure," which is what the breaker measures.

### Bulkheads: containing the blast radius

Even with timeouts, a slow dependency consumes threads for the duration of the timeout. If your service has a single shared thread pool of 100 threads, and your user-service calls have a 500-millisecond timeout, an outage in the user service means every request that touches user-service work will hold a thread for 500 milliseconds. At high enough traffic, that can still drain the pool.

The bulkhead pattern says: do not let one dependency drain the shared pool. Give each dependency its own bounded pool. The user-service caller gets, say, twenty threads. The payment-service caller gets twenty threads. The inventory-service caller gets twenty threads. You still have forty threads for other work.

Now when the user service goes slow, it can drain at most twenty threads. Payment and inventory remain fully functional. Requests that only need payment or inventory keep getting served at normal latency. The ship is flooding in one compartment; the others are sealed.

Bulkheads can be expressed in terms of thread pools (most common in blocking, thread-per-request runtimes) or in terms of connection pool limits (for database connections or HTTP connection pools). In reactive/non-blocking runtimes, where a small number of threads handles all I/O concurrently, the bulkhead may instead be a concurrency limit: no more than N in-flight requests to this dependency at once.

The cost of bulkheads is resource overhead and configuration complexity. You are over-provisioning total threads to get isolation. This is a deliberate tradeoff: you spend some capacity headroom to buy blast-radius containment.

### Graceful degradation and fallbacks

Not every dependency is equally critical. Some are in the direct path of core functionality: if the payment service is down, you cannot complete a purchase, full stop. Others are in supporting paths: if the recommendation service is down, you can still show the user their cart. If the review-count service is down, you can show the product listing without a review count. If the personalization service is down, you can show a default sort order.

For non-critical dependencies, failing hard — propagating an error to the user — is worse than degrading gracefully. The fallback can be a cached value from the last successful call, a static default, a simplified version of the response, or simply an omission ("recommendations not available right now"). The user experience degrades, but it does not break.

Designing fallbacks requires explicit classification of dependencies: for each one, ask "what is the correct behavior when this is unavailable?" If the answer is "we can still serve a meaningful response," you have a non-critical dependency. Define the fallback. If the answer is "we literally cannot do our job," you have a critical dependency. Your resilience goal there is fast failure with a clear error, not silent degradation.

There is a trap here: fallbacks can mask correctness problems. If you always fall back to a stale cache and the cache is days old, users may see information that is confidently wrong. A fallback is not free correctness; it is a deliberate choice to accept some staleness or incompleteness in exchange for continued operation. Name that tradeoff explicitly in your design. Set a cache TTL that makes the staleness window visible and acceptable.

### How the patterns interact — and how they conflict

These four patterns are not independent dials you tune separately. They compose, and they can compose badly.

The most dangerous interaction is between **circuit breakers and retries**. If a breaker is too slow to open (high threshold), retries have already amplified the load on the struggling dependency before the breaker kicks in. If a breaker opens and then your retry logic retries across different instances (each with their own breaker), the retry that is supposed to find a healthy instance may instead be triggering a cascade of circuit-breaker trips across a fleet.

A useful discipline: **retries should only be attempted while the circuit is closed.** If the breaker is open, do not retry; fail immediately. This prevents retry storms from racing against the breaker's recovery logic.

The interaction between **timeouts and bulkheads** matters too. If your timeout is five seconds and your bulkhead is ten threads, you can accumulate ten threads each waiting five seconds — fifty thread-seconds of latency exposure. If you have 100 requests per second, you can accumulate debt faster than threads drain. A tighter timeout makes the bulkhead more effective.

The rule of thumb: **tune these patterns together, not independently.** A reasonable starting point is: timeout at roughly 2–3x the 99th percentile latency; retry two or three times with exponential backoff and jitter, only on idempotent operations; circuit breaker trips at something like 50% failure rate over a minimum of 20 requests in a 10-second window; bulkhead sized to the expected concurrency at the timeout boundary plus a small buffer.

### The spectrum from no resilience to adaptive load shedding

This is not a binary. Teams do not go from nothing to full toolkit overnight.

**No resilience**: every call uses the framework default (often no timeout, no retry). The first sustained downstream degradation brings down the caller.

**Timeouts only**: better. You cannot hold threads indefinitely. But every timeout is a failure handed back to the user. The user experience degrades fully rather than partially.

**Timeouts plus retries**: you recover transient blips automatically. Risk: non-idempotent retries and retry storms if not careful.

**Full toolkit (timeouts + retries + circuit breaker + bulkhead + graceful degradation)**: this is the target for any service operating at meaningful scale. Failures are contained, fast, and often invisible to users for non-critical paths.

**Adaptive / load shedding**: beyond the basic toolkit. A service monitors its own queue depth and latency; when it detects it is overloaded, it actively sheds lower-priority requests rather than queue them indefinitely. The server proactively pushes **backpressure** upstream. This is the domain of expert-level resilience engineering and is not necessary for most services until traffic is very high.

---

## The workflow (copy this)

Use this procedure each time you are adding a synchronous call to an external dependency in your service.

1. **Name the call and its dependency.** Write it down: "This is `GET /inventory/{sku}` on the Inventory Service, called during checkout flow."

2. **Classify the dependency: critical or non-critical?** Ask: "If this call fails entirely, can we still serve a meaningful, correct response to the user?" If yes, it is non-critical; you will define a fallback in step 7. If no, it is critical; failure is failure, but you still owe fast failure.

3. **Measure or estimate normal latency.** Look at metrics (or, for a new integration, the dependency's SLA documentation). What does the 50th percentile look like? The 99th? The 99.9th? You need this to set your timeout.

4. **Set the timeout.** Choose a value that is high enough to cover the 99th percentile under normal load with a reasonable buffer, but low enough to contain thread exposure. Write down the rationale: "P99 is 120 ms; we set 400 ms to cover load spikes with a 3x buffer."

5. **Decide on retries.** Is this call idempotent, or can you make it idempotent with an idempotency key? If yes, configure retries: pick a count (two or three), a base backoff interval, a maximum backoff, and enable jitter. If no, mark it no-retry and document why.

6. **Configure the circuit breaker.** Set a minimum request volume below which the breaker will not trip (to avoid false positives on low-traffic paths), a failure-rate threshold, and a reset interval. Write down these numbers and their rationale.

7. **Allocate or configure a bulkhead.** Decide whether this dependency shares a thread/connection pool with others or gets its own. For any dependency that could meaningfully disrupt your service if slow, isolate it. Size the pool by expected max concurrency at your timeout boundary.

8. **Define the fallback.** For non-critical dependencies: what do you return when the circuit is open or the call fails? Cached last-known value? A static default? A null/empty that the UI handles gracefully? For critical dependencies: what error do you surface, and how quickly?

9. **Write down the "slow, not down" scenario explicitly.** Describe in one paragraph what happens if the dependency starts responding in twice its normal time. Walk through each layer: the timeout fires at step 4's threshold; retries (if any) apply backoff; the circuit breaker monitors the failure rate; the bulkhead limits thread exposure. Confirm the behavior is acceptable.

10. **Capture everything in the resilience spec artifact below.** This becomes part of the service's architecture documentation.

---

## Produce the artifact

Copy this template and fill in one block per synchronous external call your service makes.

```markdown
## Resilience Spec — [Your Service Name]

### Call: [HTTP verb + path + dependency name]
**Example:** GET /inventory/{sku} → Inventory Service

---

#### Dependency classification
- [ ] Critical (failure = hard error to caller)
- [ ] Non-critical (failure = graceful degradation)

#### Normal latency baseline
- P50: _____ ms
- P99: _____ ms
- Source: (metrics dashboard / SLA doc / measured locally)

#### Timeout
- Connect timeout: _____ ms
- Read/response timeout: _____ ms
- Rationale: (e.g., "P99 is 120 ms; 400 ms timeout = 3x buffer for load spikes")

#### Retry policy
- Idempotent? [ ] Yes  [ ] No
  - If no: retries disabled. Reason: _____
- Max retry count: _____ (e.g., 2)
- Base backoff: _____ ms
- Backoff multiplier: _____ (e.g., 2.0 for exponential)
- Max backoff cap: _____ ms
- Jitter: [ ] Enabled (range: 0 to base backoff)
- Idempotency key header/field (if applicable): _____

#### Circuit breaker
- Minimum request volume before tripping: _____ requests in window
- Failure rate threshold: _____%  (e.g., 50%)
- Rolling window duration: _____ seconds
- Open → half-open reset interval: _____ seconds
- Half-open probe count: _____ requests

#### Bulkhead
- Pool type: [ ] Thread pool  [ ] Connection pool  [ ] Concurrency semaphore
- Pool size (dedicated to this dependency): _____
- Queue size (requests that can wait for a thread): _____ (0 = reject immediately)
- Rationale: (e.g., "max ~15 concurrent at 400 ms timeout; 20-thread pool + no queue to fail fast")

#### Fallback
- [ ] Hard error (critical path, no fallback)
  - Error shape returned to caller: _____
- [ ] Stale cache (TTL: _____)
- [ ] Static default value: _____
- [ ] Omit field / partial response: _____
- [ ] Other: _____
- Correctness tradeoff acknowledged: _____

#### "Slow, not down" scenario
Describe what happens when the dependency responds at 3–5× normal latency:

> [Walk through: timeout fires at ___ ms; retry? yes/no; breaker trips after ___ failures;
> bulkhead absorbs at most ___ threads; fallback serves ___ to the user.]
```

---

## Pitfalls

**Pitfall 1: No timeout (or timeout too large) — "The Polite Wait"**
The tell: you see threads accumulating in dashboards, service latency climbing slowly, and eventually the service stops responding — but the downstream dependency's health check shows green. Grep your HTTP client configuration: if you see no explicit timeout, or a timeout measured in tens of seconds, this is the problem.
Fix: add an explicit read timeout to every HTTP (and database, and queue) client. Size it at roughly 2–3x your dependency's P99 latency in healthy conditions. Default framework timeouts are almost universally wrong; override them.

**Pitfall 2: Retrying non-idempotent writes — "The Double Charge"**
The tell: you see duplicate records in a database, duplicate events in an event stream, or customers reporting that an action happened twice. Often discovered only when something financially significant is doubled.
Fix: before enabling automatic retries on any call, verify the operation is idempotent. For writes that are not inherently idempotent (POST /orders, POST /payments), implement server-side idempotency via an idempotency key. The server stores the key and result; a duplicate request returns the stored result. Only then enable retries.

**Pitfall 3: Retry storms — "Helpful Until It Isn't"**
The tell: a dependency degrades, triggering retries from multiple callers simultaneously. Instead of recovering, the dependency falls further behind; latency climbs across all upstream services. Metrics show request rate to the dependency spiking 3–5x at the moment of degradation.
Fix: always combine retries with exponential backoff and jitter. Cap the retry count at two or three. Consider a retry budget at the service level (a global counter that limits retries when the system is already stressed). Ensure the circuit breaker trips before retry amplification becomes catastrophic — the breaker and retry policy must be tuned as a unit.

**Pitfall 4: Circuit-breaker thresholds copied blindly — "The Miscalibrated Breaker"**
The tell: either the breaker trips constantly on normal traffic (too sensitive — high false-positive rate, causing degradation even when the dependency is healthy) or it never trips during obvious outages (too loose — not protecting anything).
Fix: thresholds are derived from the specific call's traffic volume and normal error rate, not from a copied example. Set a minimum request volume so the breaker doesn't trip on a single error at 3 AM on a low-traffic path. Set the failure percentage above your normal baseline error rate with meaningful headroom. Test the breaker deliberately: take a dependency down in a non-production environment and verify the breaker trips, then verify it recovers on half-open probe.

**Pitfall 5: No bulkhead — one slow dependency takes all threads**
The tell: a single downstream service goes slow, and your monitoring shows your entire service's thread pool saturated. Calls that have nothing to do with the slow dependency start timing out too. Requests that should succeed are failing.
Fix: isolate thread/connection pools per dependency. This is configuration-level work in most frameworks (Hystrix, Resilience4j, Polly, etc.). Even a coarse split — one pool for "external third-party APIs" and one pool for "internal services" — is dramatically better than a single shared pool.

**Pitfall 6: Treating fallbacks as free correctness — "The Stale Cache Trap"**
The tell: a non-critical dependency has been down for six hours. Your service is serving users happily. But the data served is six hours stale, and nobody knows because there are no alerts and no UI signal. Users are making decisions on old data.
Fix: fallbacks are a deliberate tradeoff, not a silent fix. Name the tradeoff: "we serve data that may be up to X minutes old." Set a cache TTL that makes the staleness window visible and acceptable to the business. Alert when the fallback is actively in use (circuit open, serving stale data) for longer than the agreed-upon window. Surface it in the UI if the staleness is meaningful to users.

---

## Terms used

- **Partial failure**: a condition where some services or dependencies in a distributed system are unavailable or degraded while others are healthy. The norm in distributed systems, not the exception.

- **Timeout**: a configured maximum duration a caller will wait for a response before giving up and treating the call as failed. Prevents indefinite thread/resource hold.

- **Retry**: re-attempting a failed call, usually with a delay, to recover from transient faults. Only safe on idempotent operations.

- **Exponential backoff**: a retry delay strategy where the wait time between retries doubles after each failure (e.g., 100 ms, 200 ms, 400 ms), reducing load on a struggling dependency.

- **Jitter**: random variation added to backoff delays so that multiple callers experiencing simultaneous failures do not retry in synchronized waves. Prevents the thundering herd.

- **Idempotency**: the property of an operation where performing it multiple times has the same effect as performing it once. A prerequisite for safe automatic retries.

- **Idempotency key**: a client-generated unique identifier attached to a request. The server uses it to detect and discard duplicate requests, enabling safe retries of non-naturally-idempotent operations.

- **Circuit breaker**: a pattern that wraps calls to a dependency, monitors the failure rate, and trips to "open" (fail-fast) state when failure exceeds a threshold, protecting both the caller and the dependency during outages.

- **Closed state (circuit breaker)**: normal operating state; requests pass through; failures are counted.

- **Open state (circuit breaker)**: failure mode; requests fail immediately without a network call; dependency gets recovery time.

- **Half-open state (circuit breaker)**: recovery probe state; a small number of test requests are allowed through to check if the dependency has recovered.

- **Bulkhead**: a pattern that isolates resources (thread pools, connection pools) per dependency so that exhaustion of one pool cannot drain resources needed for other dependencies.

- **Graceful degradation**: serving a reduced but still meaningful response when a non-critical dependency is unavailable, rather than failing the entire request.

- **Fallback**: the value, behavior, or response returned when a call to a dependency fails or is short-circuited by a breaker. May be a cached value, a static default, or an omission.

- **Retry storm**: a self-inflicted load spike caused by many callers retrying simultaneously against an already-stressed dependency, amplifying the failure rather than resolving it.

- **Cascading failure**: a failure that propagates from a degraded dependency upward through callers, causing healthy services to fail because they cannot isolate themselves from the degraded one.

- **Backpressure**: a signal from a downstream system to an upstream one indicating it is overwhelmed and the upstream should slow its request rate. An explicit mechanism for propagating load limits.

- **Temporal coupling**: the dependency of one service on another being available and responsive at the moment of the call. Synchronous communication creates temporal coupling; asynchronous communication breaks it.

---

## Going deeper

**Read:**
- The material on the Netflix Hystrix library (now in maintenance, but the design rationale documents remain definitive explanations of circuit breakers and bulkheads in practice) and its successor Resilience4j are worth reading for their design decision writeups, not just their APIs.
- Michael Nygard's *Release It!* is the canonical treatment of stability patterns: timeouts, circuit breakers, bulkheads, and several more. The examples are production war stories, which makes the stakes concrete.
- The Google SRE book's chapters on handling overload and cascading failures apply directly here, even if you are not running Google-scale infrastructure.

**Practice:**
- Pick one synchronous external call your current service (or a service you are familiar with) makes. Fill out the resilience spec artifact completely. Notice which fields you cannot fill in because you do not know the P99 latency, or because you are not sure if the operation is idempotent. Those gaps are the real work.
- In a staging or development environment, introduce artificial latency into a downstream dependency (a sleep in a mock, a traffic-shaping tool, a proxy that adds delay). Watch what happens to your service without resilience patterns. Then add a timeout and watch the behavior change. Add a circuit breaker and watch it trip. This direct observation is worth ten times reading about it.

**Bridge to Rung 8:**
This lesson assumed you can retry safely if the operation is idempotent. Rung 8 confronts the underlying problem directly: what if you need to write to your own database *and* call a downstream service in the same logical operation? Now retrying the downstream call may mean your local write has already committed but the downstream one has not — or vice versa. This is the **dual-write problem**. The patterns that solve it — the **transactional outbox**, **sagas** (choreography and orchestration), and **compensating transactions** — are the advanced data-consistency toolkit that sits directly beneath the resilience toolkit you now have. The key insight bridging the two lessons: the circuit breaker and retry policies you just learned are necessary but insufficient; they protect your *calls* from failure, but they say nothing about the *data* on either side of those calls when partial failure occurs mid-workflow.
