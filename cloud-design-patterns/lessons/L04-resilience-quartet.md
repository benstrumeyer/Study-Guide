# The Resilience Quartet: Timeout, Retry, Circuit Breaker, Bulkhead
> Four catalog patterns composed into one reflex — bound the wait, retry the blip, trip on the sick, wall off the blast.

**Tier:** 4/10 - The Quartet | **Lesson handle:** `resilience-quartet`

## Intuition

Picture a call center. A rep is on the phone with a customer, and the customer needs an answer from another department. What does a well-run call center do?

1. It doesn't let the rep sit on hold forever — there's a hang-up point. That's a **timeout**.
2. If the line drops because of a momentary glitch, the rep tries again once or twice before giving up. That's a **retry**.
3. If that other department stops answering at all — phones ringing off the hook, nobody picking up — the call center stops sending calls there for a while and tells reps to say "that department is down, try later." That's a **circuit breaker**.
4. And critically, the call center makes sure that department's outage doesn't tie up *every* rep in the building — only the reps handling that specific queue get stuck, everyone else keeps serving other customers. That's a **bulkhead**.

None of these four ideas is complicated in isolation. The reason they get taught as a quartet — and the reason this lesson exists — is that they only actually work as a *system*. A retry without a timeout can retry forever. A circuit breaker without a bulkhead can still let one failing dependency starve every thread in your process. Ship any three of the four and you've usually just relocated the outage, not prevented it.

## What's actually happening

Rung 3 covered health endpoints — the signal that tells the *outside world* (load balancers, orchestrators) whether an instance is fit to receive traffic. This lesson is the inside-the-process cousin: what does a *single call* from your service to a dependency do when that dependency is slow, flaky, or dead? Health checks protect the fleet. The resilience quartet protects the call.

All four patterns exist because of one fact established in Rung 1: in a distributed system, calls to other services fail routinely, and they fail in more ways than "returns an error." A dependency can:

- Return an error immediately (easy case — you know it failed)
- Hang indefinitely (worse — you don't know if it failed or is just slow)
- Fail intermittently, one call in twenty (worse — retrying often just works)
- Fail *consistently* for a sustained window, like during a downstream outage (worst if you keep retrying — you're now hammering a system that's trying to recover)
- Fail in a way that consumes your own resources while it fails (worst of all — the failure spreads to you)

Each pattern in the quartet addresses one of these failure shapes, and they compose in a specific order.

### Timeout — bound the wait

A call without a timeout (or with a timeout that defaults to your OS/library's idea of "forever," which is often 30s, 60s, or unbounded) means: if the dependency hangs, your thread, connection, or async task hangs with it. The caller has no opinion about how long is too long — it just waits.

A timeout is a caller-side promise: "I will not wait longer than N milliseconds for this dependency, no matter what it's doing." When the timeout fires, the caller gets control back and can decide what to do next — retry, fail fast, return a cached value, degrade gracefully. Without a timeout, none of the other three patterns have a foothold, because none of them can fire until the call *returns* — and an unbounded call may never return.

Picking N is a real design decision, not a default to leave alone. Too short, and you time out calls that would have succeeded — you've turned a slow-but-working dependency into a hard failure. Too long, and you've re-created the "wait forever" problem at a slightly smaller scale, and every timeout you don't set tight enough is resource (thread, connection, memory) held hostage.

### Retry — retry the blip

Most transient failures — a dropped packet, a momentary network blip, a load balancer routing to an instance that's mid-restart — resolve themselves within milliseconds to seconds. A retry pattern says: "if this call fails in a way that looks transient, try it again a bounded number of times before giving up."

Two design details separate a good retry from a bad one:

- **Backoff.** Retrying immediately just adds you to the pile of traffic hitting an already-struggling dependency. Retrying with *exponential backoff* (wait 100ms, then 200ms, then 400ms...) plus *jitter* (randomize the wait slightly) spreads retries out in time so a fleet of callers doesn't retry in synchronized waves that look like a second attack on the same dependency.
- **Idempotency.** Retry is only safe for operations where doing it twice has the same effect as doing it once. A `GET` is safe to retry. A `POST /charge-card` is not, unless the operation is designed to be idempotent (e.g., via an idempotency key). Retrying a non-idempotent write can double-charge a customer or double-send an email — this is one of the most common production incidents caused by resilience code applied without understanding what it's wrapping.

### Circuit breaker — trip on the sick

Retry handles the blip. It does *not* handle the sustained outage. If a dependency is down for five minutes, retrying every call against it for five minutes means every one of those calls pays the full timeout-plus-retries cost, your threads/connections stay tied up the whole time, and you're adding load to a system that's trying to recover.

The circuit breaker pattern wraps calls to a dependency and tracks their failure rate. Three states:

- **Closed** — normal operation, calls pass through, failures are counted.
- **Open** — failure rate crossed a threshold; the breaker stops calling the dependency entirely and fails fast (returns an error or fallback immediately, no network call made) for a cooldown period.
- **Half-Open** — after the cooldown, the breaker lets a small number of test calls through. If they succeed, it closes (resume normal traffic). If they fail, it re-opens and waits again.

The payoff is threefold: callers get fast failures instead of slow timeouts once the breaker trips, the ailing dependency gets breathing room to recover instead of a continued hammering, and the system self-heals via the half-open probe without needing a human to flip a switch.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate > threshold
    Open --> HalfOpen: cooldown timer elapses
    HalfOpen --> Closed: probe calls succeed
    HalfOpen --> Open: probe calls fail
    Closed --> Closed: call succeeds / failure counted
```
**The breaker trips on sustained failure, cools down, then self-tests before trusting the dependency again.**

### Bulkhead — wall off the blast

Named for the watertight compartments in a ship's hull: if one compartment floods, the bulkheads keep the other compartments dry and the ship afloat. Applied to software: if calls to one dependency start hanging or failing, a bulkhead ensures that failure is contained to the resources allocated for that dependency — a separate thread pool, connection pool, or semaphore — instead of exhausting a resource pool shared by the whole process.

This is the pattern that's easiest to skip and most catastrophic to skip. Timeout, retry, and circuit breaker can all be implemented per-call and still share one thread pool across every dependency your service talks to. If dependency A is hanging (even briefly, before its timeout fires) and every request handler thread is blocked waiting on A, then requests that don't even touch A — they only need dependency B — can't get a thread to run on. One sick dependency has now taken down calls to every *healthy* dependency too. This is sometimes called "thread pool exhaustion" and it's one of the more infamous distributed-systems postmortem patterns (the pattern catalog's canonical illustration is a single slow downstream service cascading into a total outage of an otherwise healthy service, because they shared an executor).

A bulkhead fixes this by giving each dependency (or each class of dependency, grouped by criticality) its own bounded pool of concurrency — its own thread pool, its own connection pool, its own semaphore limiting in-flight calls. If dependency A's pool is exhausted, calls to A start failing fast (or queueing, bounded) — but dependency B's pool is untouched, and B keeps working normally.

## The workflow (copy this)

This is the order these patterns compose in, from innermost to outermost, when wrapping a call to a remote dependency:

```mermaid
sequenceDiagram
    participant Caller
    participant Bulkhead as Bulkhead (pool)
    participant Breaker as Circuit Breaker
    participant Retry as Retry+Backoff
    participant Dep as Dependency

    Caller->>Bulkhead: request slot
    alt pool full
        Bulkhead-->>Caller: fail fast (reject)
    else slot acquired
        Bulkhead->>Breaker: proceed
        alt breaker OPEN
            Breaker-->>Caller: fail fast (no call made)
        else breaker CLOSED/HALF-OPEN
            loop up to max attempts
                Retry->>Dep: call (bounded by timeout)
                alt success
                    Dep-->>Retry: response
                    Retry-->>Caller: success
                else transient failure
                    Retry->>Retry: backoff + jitter, retry
                else timeout / exhausted retries
                    Retry-->>Breaker: record failure
                    Breaker-->>Caller: return error
                end
            end
        end
        Bulkhead->>Bulkhead: release slot
    end
```
**A call passes through the bulkhead's pool, the breaker's state check, and a bounded retry loop, each one bounded by a timeout, before it ever fully fails.**

1. **Set a timeout on every outbound call.** No exceptions. Pick it based on the dependency's normal p99 latency plus margin, not a library default. → verify: no HTTP client, DB driver, or RPC stub in the codebase runs with an infinite/default timeout.
2. **Wrap retryable calls in retry-with-backoff, restricted to idempotent operations or operations with an idempotency key.** Cap the attempt count (2-4 is typical). → verify: a forced transient failure (kill a connection mid-call) results in a bounded number of attempts, not zero and not infinite.
3. **Wrap the retry in a circuit breaker keyed per-dependency.** Set the failure-rate threshold and cooldown based on the dependency's own tolerance for load, not just your own convenience. → verify: forcing sustained failures trips the breaker to Open, and calls during Open return immediately without hitting the network.
4. **Isolate each dependency (or dependency class) behind its own bulkhead** — separate thread pool / connection pool / concurrency limit. → verify: saturating calls to dependency A does not raise latency or error rate for calls to dependency B.
5. **Decide the fallback behavior for the "all else failed" path** — cached data, a default value, a degraded response, or a clean error surfaced to the user — for every call site wrapped this way. A quartet with no fallback just converts a slow failure into a fast one; that's still a failure the caller has to handle.

## Produce the artifact

For one outbound dependency call in your system, write a one-page **resilience spec**:

- **Dependency name and call:** e.g., "Inventory Service — `GET /stock/{sku}`"
- **Timeout:** value and justification (e.g., "800ms — p99 is 400ms, this gives 2x margin")
- **Retry:** idempotent? attempt count, backoff strategy (e.g., "exponential, base 100ms, jitter ±20%, max 3 attempts")
- **Circuit breaker:** failure-rate threshold, sample window, cooldown/open duration, half-open probe count
- **Bulkhead:** what pool this call runs in, its size, and what else shares that pool (ideally: nothing else)
- **Fallback:** what happens when the breaker is Open or retries are exhausted — cached last-known value? Degraded UI state? Hard error to caller?

Doing this for even one real call site in your system will surface which of the four you're currently missing — most teams have timeout and maybe retry, and are missing circuit breaker and bulkhead entirely.

## Pitfalls

- **Retrying non-idempotent operations.** Retrying a payment charge, an email send, or an insert without a dedup key can duplicate the side effect. Check idempotency before wrapping in retry — not after an incident.
- **Retry storms.** Every instance in your fleet retrying the same failing dependency, without jitter, in a synchronized rhythm, can itself look like (and cause) an outage. This gets worse when retries are layered — your retry, called by a caller that also retries you, called by a caller that also retries — the multiplication is exponential across the call chain.
- **No timeout on the retry loop as a whole.** Even a well-configured retry (3 attempts, exponential backoff) can add up to several seconds of total wait. If the *caller* of this code also has a timeout, make sure the retry loop's worst case fits inside it — otherwise the caller times out anyway, having gained nothing from your retries, and possibly having done partial work it now has to unwind.
- **Circuit breaker without a bulkhead.** The breaker only trips after it has counted enough failures — and counting failures means calls were *attempted*, which means threads/connections were tied up during that measurement window. Without a bulkhead, that measurement window is enough to exhaust a shared pool.
- **One breaker for all dependencies.** A shared circuit breaker across unrelated dependencies means one sick dependency trips the breaker for a healthy one too. Breakers should be keyed per-dependency (sometimes per-dependency-and-operation).
- **Applying the full quartet to everything.** Not every call needs all four. A call to an in-process cache or a same-availability-zone database with single-digit-millisecond latency and no history of hanging may only need a sane timeout. The quartet is a response to *demonstrated or plausible* failure modes for a specific dependency, not a mandatory checklist for every function call — see Rung 10 for how to judge when a pattern is overkill.
- **No fallback behavior defined.** A tripped breaker or exhausted retry still has to return *something* to the caller. If nobody decided what that something is, you get an unhandled exception in production instead of a graceful degradation — same outage, worse UX, at 3am.
- **Tuning thresholds once and never revisiting them.** A breaker's failure-rate threshold and cooldown, and a bulkhead's pool size, are tied to the dependency's actual capacity and your actual traffic. Both change over time; the config should be revisited, not fossilized at launch values.

> **Common misconception:** "A circuit breaker replaces the need for retries." It doesn't — they answer different questions. Retry asks "was this one call a blip?" (answered in milliseconds). Circuit breaker asks "has this dependency been unhealthy for a sustained period?" (answered over a window of many calls). A breaker sits *around* retry logic, deciding whether it's even worth attempting the retry loop at all.

## Terms used

- **Transient failure** — a failure expected to resolve on its own shortly (dropped packet, momentary overload), as opposed to a sustained outage.
- **Idempotent operation** — an operation where performing it multiple times has the same effect as performing it once (e.g., `PUT`, or a `POST` with an idempotency key).
- **Exponential backoff** — increasing the wait time between retry attempts (e.g., doubling each time) rather than retrying immediately.
- **Jitter** — randomizing backoff wait times slightly so many callers retrying the same dependency don't do so in synchronized waves.
- **Fail fast** — returning an error or fallback immediately, without attempting the underlying call, once it's known the call is unlikely to succeed (e.g., breaker is Open, or bulkhead pool is full).
- **Thread/connection pool exhaustion** — a state where all available threads or connections in a shared pool are blocked waiting on a slow dependency, starving unrelated work that shares the same pool.
- **p99 latency** — the response time below which 99% of requests complete; commonly used as a basis for setting timeouts because it captures realistic slow-but-successful calls without including outliers.

## Going deeper

- Retry, Circuit Breaker, Bulkhead, and Timeout each have dedicated entries in the Azure Architecture Center cloud design pattern catalog (Microsoft) — these are the canonical write-ups this lesson draws its pattern definitions from.
- AWS's Well-Architected Framework, Reliability Pillar, covers timeout/retry/backoff-with-jitter guidance in its "workload architecture" and "change management" best practices.
- Michael Nygard's book *Release It!* is widely credited as the origin of the "circuit breaker" naming for software (borrowed from electrical engineering) and is a common citation across both the AWS and Azure catalogs.
- Netflix's engineering blog and open-source work (notably Hystrix, now in maintenance, and its successor resilience libraries in the wider ecosystem) is the most-cited real-world case study for bulkhead + circuit breaker used together at scale.
- Cross-links: **resilience-failure-handling** for the broader failure taxonomy the quartet responds to; **caching** for how a cache-aside fallback can serve as the "what happens when the breaker is open" answer; **event-driven-architecture** for how queue-based patterns (Rung 6) offer an alternative to synchronous retry when the caller can tolerate asynchronous processing instead.

## Check yourself

1. Why does a circuit breaker need a bulkhead to actually protect the system, rather than being sufficient on its own?
2. What's the difference between the failure shape that retry is designed to handle and the failure shape that a circuit breaker is designed to handle?
3. Why is idempotency a prerequisite for safely applying retry to a given operation?
4. In the compose order (bulkhead → breaker → retry → timeout, from outermost to innermost), why does the timeout have to be the innermost layer?
5. Name one dependency call where the full quartet would plausibly be overkill, and explain why.

<details>
<summary>Answers</summary>

1. A breaker only trips after counting enough failed call attempts — those attempts still consume threads/connections during the measurement window. Without a bulkhead isolating that pool, the measurement window alone can exhaust shared resources and starve unrelated calls before the breaker ever opens.
2. Retry handles transient, short-lived blips — a call that's likely to succeed if tried again within milliseconds to seconds. A circuit breaker handles sustained failure over a longer window — a dependency that's actually down — where continuing to retry would waste resources and add load to a system trying to recover.
3. Retry means the operation might execute more than once. If the operation isn't idempotent (repeating it changes the outcome — e.g., charges a card twice), retrying on a failure where the request actually succeeded server-side but the response was lost can cause the side effect to happen multiple times.
4. Every other pattern's logic (does the breaker allow this call? does the retry loop try again?) has to fire based on whether a call attempt succeeded or failed — and that can only be determined once the call returns. The timeout is what guarantees the call *will* return, bounding the wait so the outer layers have something to react to instead of hanging indefinitely themselves.
5. A call to an in-process cache or a database in the same availability zone with consistent single-digit-millisecond latency and no history of transient failures — a tight timeout alone is proportionate; adding retry, breaker, and bulkhead machinery adds complexity and failure modes of its own without a demonstrated failure this dependency actually exhibits.

</details>

## TL;DR

Timeout bounds how long you'll wait for a call so the rest of the quartet has something to react to. Retry-with-backoff-and-jitter handles the transient blip, but only safely on idempotent operations. Circuit breaker handles the sustained outage by tripping to Open and failing fast, then self-testing via Half-Open to recover without human intervention. Bulkhead contains the blast radius by giving each dependency its own isolated pool of concurrency, so one sick dependency can't starve calls to healthy ones. All four compose around a single call — bulkhead outermost, timeout innermost — and skipping any one of them just relocates the outage rather than preventing it. Not every call needs all four; apply the quartet where failure is plausible and costly, not as a blanket checklist.
