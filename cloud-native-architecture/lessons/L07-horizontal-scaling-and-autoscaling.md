# Horizontal Scaling and Autoscaling
> Scale out with interchangeable replicas and let an autoscaler track a demand signal — while naming the three ways this breaks: cold-start lag, thrash, and the stateful bottleneck.

**Tier:** 7/10 - Advanced | **Lesson handle:** `horizontal-scaling-and-autoscaling`

## Intuition

Imagine a coffee shop that gets slammed at 8am. Two options: build one enormous, faster espresso machine that can serve the whole line by itself (vertical scaling — make the one unit bigger/stronger), or open more identical counters staffed by baristas who all know the same recipe (horizontal scaling — add more interchangeable units). The second option only works if any barista can serve any customer, which means no barista is secretly the only one who knows a regular's order by memory. That's statelessness showing up again, and it's the precondition for everything in this lesson.

Autoscaling is the shift manager watching the line length and calling in — or sending home — baristas automatically, without a human deciding "we're busy, get more staff" every time. Autoscaling is not magic elasticity; it is a control loop with lag, and lag is where all the interesting failure modes live.

## What's actually happening

**Horizontal scaling (scaling out)** means running more copies (replicas) of the same stateless process, each handling a slice of the traffic, coordinated by a load balancer or the orchestrator's service abstraction. This is opposed to **vertical scaling (scaling up)**: giving one instance more CPU/RAM. Vertical scaling has a hard ceiling (the biggest machine you can rent) and a blast radius of one (if that machine dies, everything on it dies). Horizontal scaling has a much higher ceiling and spreads risk across many smaller failure domains — this is the direct payoff of the cattle-not-pets posture from Lesson 3: because instances are interchangeable and disposable, you can have as many or as few as you want at any moment.

**Replicas are interchangeable, not coordinated.** Each replica of a cloud-native service doesn't know or care how many siblings it has. It just serves whatever request lands in front of it, using only its own code and externalized state (Lesson 3, Lesson 4). This is what makes "just add more" a mechanical operation instead of a redesign.

**Autoscaling is a control loop, not a lookup table.** An autoscaler (e.g. Kubernetes' Horizontal Pod Autoscaler, or a cloud provider's managed autoscaling group) repeatedly does three things:

1. **Observe** a demand signal — CPU utilization, memory, requests-per-second, queue depth, or a custom metric.
2. **Compare** that signal to a target (e.g. "keep average CPU at 60%").
3. **Act** by changing the replica count, then wait and re-observe.

That loop has a period — it doesn't react instantly, it samples every N seconds and only acts on a sustained deviation. That period is the source of every failure mode below.

```mermaid
flowchart TD
    A[Metrics source: CPU / RPS / queue depth] --> B{Autoscaler control loop}
    B -->|signal above target| C[Scale out: request more replicas]
    B -->|signal below target| D[Scale in: remove replicas]
    B -->|within target band| E[Hold steady]
    C --> F[New replica scheduled + started]
    F --> G{Passes readiness probe?}
    G -->|no, still warming up| H[Cold-start lag: not receiving traffic yet]
    G -->|yes| I[Added to load balancer pool]
    D --> J[Replica drains connections, then terminates]
    I --> B
    J --> B
    H --> G
```
**One caption: the autoscaler is a loop that watches a signal, changes replica count, and waits to see the effect — every stage in that loop has a delay.**

**The three failure modes to name explicitly:**

- **Cold-start lag.** A newly scheduled replica isn't useful the instant it's created. The container has to be pulled (if not cached), the process has to start, and — critically — it has to pass its readiness probe (Lesson 6) before the load balancer sends it traffic. For a JVM service with a large dependency graph, or one that needs to warm caches or connection pools, this can be tens of seconds. During that gap, the traffic spike that triggered the scale-out is still being absorbed by the old, smaller fleet. If the spike is faster than the cold start, users see degraded latency or errors precisely while "more capacity" is supposedly being added.

- **Thrash (flapping).** If the autoscaler's target window is too tight, or the sampling period too short relative to how fast the signal swings, the loop can oscillate: scale out because CPU spiked, the new replicas bring average CPU back down, scale in because CPU is now low, load per-replica climbs again, scale out again. Each cycle carries the cold-start cost above, so thrash isn't just wasteful — it's actively harmful to latency. The fix is damping: cooldown periods between scaling actions, wider target bands, and stabilization windows that require a sustained signal (not a single sample) before acting.

- **The stateful bottleneck.** Horizontal scaling multiplies *stateless* compute cheaply. It does not multiply your database, your single-writer cache, or any component that can't have interchangeable replicas without a much harder distributed-systems problem (replication, sharding, consensus). A service can scale from 3 pods to 300, and if all 300 hammer one Postgres primary, the database becomes the ceiling — you've just built a more efficient way to overwhelm your bottleneck. This is why "managed-services-first" (Lesson 8) matters here too: managed databases usually come with their own scaling story (read replicas, connection pooling, serverless scaling tiers), but that scaling story is a *separate* problem from your application tier's, and it has to be solved deliberately, not assumed away.

> **Common misconception:** "Autoscaling means the system can handle any traffic spike automatically." Autoscaling handles *sustained* changes in demand within the limits of cold-start speed, scaling headroom (max replica count, quota), and whatever your state layer can absorb. A true instantaneous spike (a "thundering herd") can outrun the control loop entirely — that's a job for rate limiting, queueing, and circuit breakers, not autoscaling.

## The workflow (copy this)

This is the general shape for adding horizontal autoscaling to a service, independent of provider (Kubernetes HPA, AWS/GCP/Azure autoscaling groups, or a PaaS autoscaler):

1. **Confirm the service is actually stateless.** No local state, no in-memory session affinity requirement, config externalized (Lessons 3-4). If it isn't, fix that first — autoscaling a stateful service just multiplies the bug.
2. **Pick a demand signal that reflects real load**, not just a convenient one. CPU is the default and is fine for CPU-bound work; for I/O-bound or bursty services, requests-per-second or queue depth is usually a truer signal. A bad signal (CPU on an I/O-bound service that never gets CPU-hot even when overloaded) means the autoscaler never fires when it should.
3. **Set min and max replica bounds.** Min protects against scaling to zero when zero is wrong (and against cold-start-from-nothing on the next request); max protects your wallet and your database from unbounded scale-out.
4. **Set the target and the tolerance band**, not just a single number — e.g. "target 60% CPU, don't act until sustained 5+ minutes outside a 50-70% band" rather than "target 60%, act immediately."
5. **Add a cooldown/stabilization window** so a scale-out and a scale-in can't happen back to back within seconds of each other — this is the direct defense against thrash.
6. **Verify readiness probes are accurate** (Lesson 6) — the autoscaler's promise ("more capacity is coming") is only true once a replica is actually marked ready and receiving traffic.
7. **Load-test the scale-out path specifically**, not just steady-state load. Ramp traffic fast enough to trigger scaling and measure the latency/error blip during cold start — that number tells you whether you need pre-warming, a higher min replica count, or a faster-starting container.
8. **Identify and separately address the stateful bottleneck** the stateless tier depends on — does the database/cache/queue scale under the load pattern this autoscaler will produce?

## Produce the artifact

Take a service you're responsible for (or a hypothetical one: a checkout API) and write a one-page **autoscaling policy note** with these fields filled in concretely, not left as placeholders:

- Demand signal chosen and why (not just "CPU" — justify it against this service's actual bottleneck: CPU-bound, I/O-bound, or queue-bound).
- Min / max replica bounds and the reasoning for each (what does min protect against, what does max protect against).
- Target value and tolerance band.
- Cooldown / stabilization window length.
- Expected cold-start time for one replica (container pull + boot + readiness-probe-pass), measured or estimated.
- The single stateful component this service depends on that does *not* scale horizontally the same way, and what its own scaling plan is (read replicas? connection pool limits? a queue absorbing burst?).

If you can't fill in the last two lines with real numbers or a real plan, that's the honest finding — it means the autoscaling policy is incomplete, not that the exercise failed.

## Pitfalls

- **Scaling the stateless tier and calling it done**, while the database connection count silently becomes the real ceiling — every new pod opens its own connection pool, and past some replica count you exhaust the database's max connections before you exhaust CPU.
- **Using CPU as the signal for a service that's actually I/O-bound** (e.g., waiting on downstream API calls) — CPU stays low even under severe overload, so the autoscaler never triggers when users are already seeing timeouts.
- **No cooldown, tight tolerance band** — the classic recipe for thrash; every scale-out immediately over-corrects into a scale-in.
- **No max replica bound** — a runaway feedback loop (e.g., a bug that makes each replica falsely report high load) can scale to the account's quota limit or an eye-watering bill before a human notices.
- **Min replicas set to zero for a service with real cold-start cost** — the first request after idle eats the full cold-start latency, which is often unacceptable for user-facing paths (this is the classic serverless "cold start" complaint, same mechanism, request-scoped instead of replica-scoped).
- **Treating autoscaling as a substitute for capacity planning** — autoscaling handles gradual/sustained shifts within headroom; it does not substitute for load testing, rate limiting, or knowing your dependency's limits.
- **Forgetting that scale-in needs the same grace as scale-out** — a replica being removed must still finish in-flight requests and deregister from the load balancer before terminating (this is exactly the graceful-shutdown contract from Lesson 6; autoscaling scale-in is one of the main triggers for it in practice).

## Terms used

- **Horizontal scaling (scale out/in):** Changing capacity by adding or removing replicas of a stateless process, rather than resizing one instance.
- **Vertical scaling (scale up/down):** Changing capacity by giving one instance more or less CPU/RAM; has a hard ceiling and a single-instance blast radius.
- **Autoscaler:** A control-loop component that observes a demand signal, compares it to a target, and adjusts replica count.
- **Demand signal:** The metric an autoscaler acts on — CPU, memory, requests-per-second, queue depth, or a custom application metric.
- **Cold-start lag:** The delay between a new replica being scheduled and it actually being ready to serve traffic (image pull, process start, readiness probe pass).
- **Thrash / flapping:** Rapid, wasteful oscillation between scaling out and scaling in caused by too-tight tolerance bands or too-short sampling/cooldown windows.
- **Cooldown / stabilization window:** A minimum time an autoscaler must wait after a scaling action (or must observe a sustained signal) before taking another one, to prevent thrash.
- **Stateful bottleneck:** A dependency (database, single-writer cache, queue) that cannot be horizontally scaled the same trivial way as stateless compute, and so caps the effective capacity of an otherwise well-scaled system.
- **Min/max replica bounds:** The floor and ceiling an autoscaler is constrained to, protecting against scale-to-zero cold starts and unbounded runaway scale-out respectively.

## Going deeper

- The **Twelve-Factor App**'s Concurrency factor (Lesson 2) is the direct ancestor of this lesson: it frames a running app as a set of independent, horizontally-scalable process instances from day one, which is exactly the precondition this lesson builds on.
- Cross-link: **Health, Readiness, and Graceful Shutdown** (Lesson 6) — readiness probes gate when a scaled-out replica starts receiving traffic, and graceful shutdown governs how a scaled-in replica leaves; both are load-bearing for autoscaling to work cleanly.
- Cross-link: **Containers and Orchestration** (Lesson 5) — the orchestrator is what actually schedules and starts new replicas; the autoscaler is a policy layer on top of it.
- Ahead: **Immutable Infrastructure and Managed-Services-First** (Lesson 8) covers why you'd typically buy a managed database with its own scaling story rather than operate the stateful bottleneck yourself.

## Check yourself

1. Why does statelessness (Lesson 3) have to come before horizontal scaling can work at all?
2. What are the three stages of the autoscaler control loop, and why does the loop having a period (not being instantaneous) matter?
3. Name the three failure modes covered in this lesson and, for each, name one concrete mitigation.
4. Why can a service scale from 3 replicas to 300 and still fall over?
5. Why is "min replicas = 0" often the wrong choice for a user-facing service, even though it saves the most money at idle?

<details>
<summary>Answers</summary>

1. Horizontal scaling works by adding interchangeable replicas that can each handle any incoming request. If a replica holds local state (session data, in-memory cache the next request depends on), replicas stop being interchangeable — routing a request to the "wrong" replica breaks it, so you can't freely add or remove replicas without losing data or correctness.
2. Observe (read the demand signal) → compare (against the target/tolerance) → act (change replica count), then wait and re-observe. Because each stage takes real time (metric collection interval, scheduling, container start, readiness check), the system's actual capacity always lags the autoscaler's decision — which is the root cause of cold-start lag and, if tuned too aggressively, thrash.
3. Cold-start lag — mitigate with a higher min replica count, pre-warmed images, or faster-starting containers. Thrash — mitigate with cooldown/stabilization windows and wider tolerance bands. Stateful bottleneck — mitigate by giving the stateful dependency (database, cache, queue) its own explicit scaling plan (read replicas, connection pooling, sharding) rather than assuming it scales alongside the stateless tier.
4. Because the stateless application tier is only one part of the system. If all 300 replicas share one database primary, or one write-heavy cache, that shared dependency becomes the ceiling — the app tier can accept more requests than the backing store can serve, so overall throughput plateaus or the store falls over even though "the app" scaled fine.
5. A user-facing request that arrives when there are zero warm replicas has to wait through the full cold-start sequence (image pull, process boot, readiness probe pass) before it gets served, which for many services is unacceptably slow latency on that first request. Min replicas > 0 keeps a warm baseline ready to absorb traffic instantly, trading idle cost for eliminated cold-start latency on the critical path.

</details>

## TL;DR

Horizontal scaling adds or removes interchangeable, stateless replicas instead of resizing one instance; autoscaling automates that by running a control loop — observe a demand signal, compare to a target, act — which only works within its own limits: cold-start lag (new replicas aren't instantly useful), thrash (too-tight tuning causes wasteful oscillation, damped with cooldowns and tolerance bands), and the stateful bottleneck (the database or cache behind your stateless tier doesn't scale the same trivial way and caps the whole system unless it's given its own explicit scaling plan).
