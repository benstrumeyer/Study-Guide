# Resilience & Failure Handling — Dictionary

**Timeout** — A hard ceiling on how long a caller will wait for a response before giving up and treating the call as failed, freeing the thread, connection, or resource that would otherwise wait indefinitely.

**Deadline propagation** — Passing a single shrinking "time remaining" budget through every hop of a multi-service call chain, so each downstream service knows how much time it actually has left rather than each hop inventing its own independent timeout.

**Transient failure** — A failure that is temporary and likely to succeed if retried shortly after (a dropped packet, a momentary connection-pool exhaustion), as opposed to one that will keep failing no matter how many times you try.

**Permanent failure** — A failure that will not resolve itself on retry (a 404, a malformed request, an authorization denial); retrying it wastes resources and can mask the real problem.

**Partial failure** — A failure where some but not all of a multi-part operation succeeds (e.g., 3 of 5 downstream calls in a fan-out), leaving the system to decide how to reconcile the mixed outcome rather than treating it as a clean success or a clean failure.

**Fail-fast** — Detecting and surfacing a failure immediately rather than letting a caller hang, retry blindly, or discover the failure only after wasting time and resources.

**Silent failure** — A failure that occurs without being logged, alerted on, or otherwise surfaced to anyone, so the system keeps running in a degraded or broken state until someone notices the downstream damage.

**Idempotency** — The property that performing the same operation multiple times produces the same result as performing it once, making it safe for retries, redelivery, or recovery processes to repeat a write without corrupting state or double-executing an effect.

**Idempotency key** — A unique identifier attached to a request, often client-generated, that a server uses to detect and deduplicate repeated deliveries of the same logical operation, so a retried request is recognized and not re-executed.

**At-least-once delivery** — A delivery guarantee where a message or request is guaranteed to arrive one or more times but never zero, meaning duplicates are possible and the receiver must be idempotent to handle them safely.

**Retry** — Reattempting a failed operation, ideally only for transient, retryable failures, following an explicit policy about which errors qualify, how many attempts to make, and how long to wait between them.

**Exponential backoff** — A retry strategy where the wait time between successive attempts grows exponentially (1s, 2s, 4s, 8s...), reducing the load a struggling dependency faces from repeated immediate retries.

**Jitter** — Randomizing the exact delay before each retry, rather than using a fixed schedule, so that many clients retrying the same failure don't all reattempt at the same moment and create a synchronized spike of traffic.

**Retry storm / thundering herd** — The failure mode where a large number of clients, having failed at roughly the same time, all retry in near-lockstep, producing a traffic spike that can overwhelm a dependency that was already struggling or just recovering.

**Retry budget** — A cap on the total volume of retry traffic a client or system is allowed to generate (e.g., retries may not exceed 10% of total request volume), preventing retries themselves from becoming the source of an overload.

**Circuit breaker (closed / open / half-open)** — A mechanism that tracks a dependency's failure rate and stops sending requests to it once a threshold is crossed (open), periodically allows a small number of probe requests through to test recovery (half-open), and resumes normal traffic once the dependency proves healthy (closed).

**Cascading failure** — A failure that spreads from one component to others, often because callers keep hammering a struggling dependency or share a resource pool with it, turning one component's slowdown into an outage across the whole system.

**Bulkhead** — Isolating the resource pools (connections, threads, queues) used by different dependencies so that one dependency's failure or slowness can only exhaust its own pool, not starve the pools used by unrelated callers.

**Shared fate** — The situation where multiple unrelated callers or workloads draw from the same resource pool, so a failure or overload caused by one can degrade or take down the others even though they have nothing to do with each other.

**Blast radius** — The scope of impact when something fails — how much of the system is affected by a single dependency's failure, a single resource pool's exhaustion, or a single failed mechanism.

**Backpressure** — A signal or mechanism that lets a system push back on its callers, or upstream producers, when it's approaching capacity, so the system protects itself from being overwhelmed rather than silently queuing work until it collapses.

**Load shedding** — Deliberately dropping or rejecting a portion of incoming requests when a system is under overload, so it can continue serving the requests it can handle instead of degrading uniformly and failing everyone.

**Admission control** — The gatekeeping logic that decides, before doing any work, whether to accept or reject an incoming request based on current system load or capacity — often the mechanism that implements backpressure or load shedding.

**Graceful degradation** — Deliberately reducing functionality or quality under stress or failure, rather than failing completely, so the system keeps serving some acceptable, working experience instead of going fully down.

**Fail-safe** — Choosing the safer, more conservative outcome when a protection mechanism kicks in — typically denying an action or falling back to a restrictive default rather than risking an unsafe or incorrect one.

**Fail-open** — Choosing the more permissive outcome when a protection mechanism kicks in — typically allowing an action through by default rather than blocking it — usually chosen when availability matters more than strict correctness for that specific path.

**Fallback** — The alternate behavior a system executes when its primary path fails or is unavailable (a cached response, a default value, a simplified feature), which must be designed deliberately rather than left as an undefined edge case.

**Chaos engineering** — The practice of deliberately injecting real failures — killing instances, adding latency, cutting network links — into a system, often in production, to verify that its resilience mechanisms actually behave as designed rather than just assumed to.

**Game day** — A scheduled, planned exercise where a team deliberately triggers a failure scenario on a critical system and observes whether the expected resilience mechanisms fire, the right people get paged, and the system recovers as designed.

**Paved road** — An organization's default, pre-built, supported path for a given concern (e.g., a shared retry/timeout/circuit-breaker library with sane defaults) that makes the resilient choice the easy choice, rather than leaving every team to reinvent it themselves.
