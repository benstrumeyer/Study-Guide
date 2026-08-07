# Health Endpoint Monitoring: The Cloud's Dial Tone
> One HTTP endpoint, answered honestly, is what tells the rest of the system whether an instance is allowed to exist.

**Tier:** 3/10 - The Dial Tone | **Lesson handle:** `health-endpoint-monitoring`

## Intuition

Pick up a landline. Before you dial, you listen for the dial tone. No tone, no point dialing — the line is dead. You didn't call anyone to find that out; the phone told you instantly, on its own, just by you picking it up.

A health endpoint is that dial tone for a running instance of your service. Every load balancer, orchestrator, and deploy pipeline in a cloud system needs to answer one question constantly, about every instance it's responsible for: **is this thing safe to talk to right now?** Rather than every caller guessing from timeouts and errors, the instance is asked to just say so — via a cheap, dedicated, well-known URL it answers itself. `GET /health`. 200 means dial tone. Anything else, or no answer at all, means the line's dead — route around it.

That one signal is deceptively small in scope and enormous in blast radius. It's the input to load-balancer routing, to container-orchestrator restart decisions, to auto-scaling group replacement, to deployment gates that decide whether a rollout continues or reverts. Get the check shallow when it needed to be deep, and a broken instance keeps taking traffic. Get it deep when it needed to be shallow, and a perfectly fine instance gets killed for someone else's outage. This lesson is about drawing that line correctly.

## What's actually happening

A health endpoint is not a monitoring dashboard and it is not a metrics scrape. It answers exactly one question — "can I serve traffic right now" — as fast and as cheaply as possible, in a machine-readable way (usually an HTTP status code, sometimes a small JSON body), so automated systems can act on it without a human in the loop.

There are two distinct questions hiding inside "is this thing healthy," and the industry (Kubernetes especially) has settled on separate probes for each:

**Liveness** — is the process itself still functioning, or is it wedged/deadlocked/crashed-but-still-listening? A liveness check answers "should this process be killed and restarted." It should almost never depend on anything external. If your liveness check pings a downstream database and that database has a bad day, you've just turned one database outage into a self-inflicted crash-loop of every instance of your service. Liveness checks the process's own pulse — is the event loop responsive, is there a live thread, can it return *anything*.

**Readiness** — is this instance currently able to handle a *new* request well? An instance can be alive (process fine, not deadlocked) but not ready: it's still loading a cache on startup, a required downstream dependency is unreachable, it's mid-graceful-shutdown draining in-flight requests, or it's intentionally throttling because it's overloaded. Readiness answers "should this instance currently receive traffic," which is a load-balancer/router decision, not a restart decision.

Conflating the two is the single most common mistake here. If your readiness logic and liveness logic are the same endpoint, you get one of two bad outcomes: either a downstream blip makes your orchestrator kill and restart every replica simultaneously (turning a transient dependency wobble into a full self-inflicted outage — the exact failure mode the pattern exists to prevent), or your liveness check is so shallow it never catches processes that are truly stuck, so wedged instances sit in rotation forever, silently failing every request they touch.

The second axis is **shallow vs. deep**:

- A **shallow check** verifies only that the process can respond — "the HTTP server is up and can return 200." Fast, cheap, no side effects, safe to call every few seconds. This is what liveness checks should almost always be.
- A **deep check** verifies that the service's actual dependencies are reachable and working — database connection pool has a live connection, message queue is reachable, disk isn't full, critical downstream API responds within budget. This is closer to what a *readiness* check should do, but even here, restraint matters: checking every single downstream dependency, especially ones with retry/circuit-breaker protection already in front of them, turns your health endpoint into a fan-out that can itself become a bottleneck or a cascading-failure trigger. A common middle ground is "check the dependencies you cannot function without at all, skip the ones you have graceful degradation for."

The failure mode of over-deep readiness checks deserves its own name because it's so common: the **health check that becomes a distributed systems test in itself**. If your readiness check calls three downstream services, each with their own latency, and your load balancer is polling that check every 2 seconds across 50 instances, you've built a 25-req/sec load generator against your own dependencies whose entire purpose is to punish you the moment any one of them is slow. This is exactly the kind of interaction the resilience quartet (lesson 4 — timeout, retry, circuit breaker, bulkhead) is designed to prevent inside real request paths; a health check that skips those protections reintroduces the problem at the meta level.

There's a third dimension worth naming explicitly: **what does the check actually return, and to whom.** A health endpoint that only returns 200/503 is enough for automated routing decisions. But it's common (and useful) to also expose a richer JSON body — component-level status, version, build SHA, uptime — for humans and dashboards, while keeping the routing decision itself boiled down to the status code so the automated consumer doesn't need to parse business logic.

```mermaid
flowchart TD
    A["Probe fires: liveness or readiness?"] --> B{Liveness}
    A --> C{Readiness}
    B --> B1["Shallow: is the process\nresponding at all?"]
    B1 -->|No| B2["Orchestrator kills\nand restarts the instance"]
    B1 -->|Yes| B3["Leave process running"]
    C --> C1["Deep-ish: are required\ndependencies reachable,\nis startup complete,\nis it draining?"]
    C1 -->|No| C2["Load balancer routes\ntraffic away — instance\nstays alive, untouched"]
    C1 -->|Yes| C3["Load balancer sends\nnew traffic"]
```
**A failed liveness check gets you killed; a failed readiness check just gets you skipped.**

> **Common misconception:** "A health check failing means the service is down." Usually it means the opposite of what people assume: the service correctly identified that it *shouldn't* take traffic right now, and the *system worked* by routing around it. A well-designed health check failing gracefully during a dependency blip, a slow startup, or a deploy drain is the pattern succeeding, not the service failing. The dangerous case is a health check that reports healthy when it isn't — a false "dial tone" that sends real traffic into a dead line.

## The workflow (copy this)

1. **Add a liveness endpoint that checks almost nothing.** `GET /healthz/live` (or your platform's convention). Returns 200 if the process can execute code and respond over HTTP. No database calls, no downstream calls. The only things that should fail this: deadlock, out-of-memory death spiral, event loop permanently blocked, unhandled fatal state.

2. **Add a readiness endpoint that checks what you truly can't function without.** `GET /healthz/ready`. Verify: has startup/initialization finished; is the connection to your primary datastore alive (a lightweight ping, not a real query); are you currently in graceful-shutdown drain mode (if so, return unready deliberately so the load balancer stops sending new work before the process exits). Skip dependencies you already degrade gracefully without.

3. **Set the shallow/deep line deliberately, per dependency, not by default.** For each downstream your service touches, ask: "if this is unreachable, can I still serve *some* traffic correctly?" If yes, don't gate readiness on it — handle its absence in the request path instead (that's what circuit breakers and fallbacks are for). If no — you are structurally unable to do your job without it — gate readiness on it.

4. **Wire the checks to the right consumer.** Liveness → orchestrator restart policy (Kubernetes `livenessProbe`, or your platform's process supervisor). Readiness → load balancer / service mesh routing and also → deployment gates (a rolling deploy should hold the next batch until the new instances report ready, and should treat readiness failures during rollout as a signal to pause or roll back). These are typically configured as separate probe definitions even when they hit similar URLs, because their *consequences* differ.

5. **Tune timing to avoid flapping and avoid slow detection, not to hit an arbitrary number.** Checks that fire too often waste resources and can overload the exact dependency check you're testing; checks that fire too rarely mean a dead instance keeps eating real requests for longer than necessary. Give new instances a startup grace period (a slow-booting JVM or a cold cache-warm shouldn't be killed for taking longer than a request timeout to become ready) — Kubernetes calls this a `startupProbe`, other platforms call it an initial-delay setting; the concept — don't apply steady-state health rules during boot — generalizes regardless of platform.

6. **Make the failure honest, not optimistic.** A health check's entire value depends on it telling the truth. If in doubt about a partial failure, fail the check — a false negative just means one instance briefly gets less traffic; a false positive means real user requests get routed into a broken instance. Bias toward "unsure → unready," never "unsure → healthy."

## Produce the artifact

Sketch this as a table for your own service before you write a line of code — it forces the shallow/deep decision per dependency instead of defaulting the whole check to "ping everything" or "return 200 always."

| Dependency / concern | Gate liveness? | Gate readiness? | Why |
|---|---|---|---|
| Process can accept an HTTP request | Yes | Yes (implicitly) | If this fails, nothing else matters |
| Primary database connection | No | Yes | Can't serve core function without it |
| Optional recommendation service (has fallback) | No | No | Degrade gracefully instead; don't take the whole instance offline for a non-critical dependency |
| Cache warm-up on cold start | No | Yes, until warm | Slow but temporary — belongs in readiness/startup grace, not liveness |
| In-flight graceful shutdown drain | No | Yes (fail on purpose) | Tells the LB to stop sending new work before the process exits |
| Deadlocked event loop / thread pool exhausted | Yes | Yes | Process is actually stuck — restart is the only fix |

Write your own version of this table with your real dependencies before wiring probes. It's the artifact that actually prevents the "checked everything, gated everything" default.

## Pitfalls

- **One endpoint doing both jobs.** The single most common real-world mistake. A shared `/health` used for both liveness and readiness means a transient downstream blip triggers a mass restart instead of a graceful traffic shift — turning a recoverable dependency wobble into a self-inflicted outage.
- **Deep liveness checks.** Pinging the database from your liveness probe means the database's bad day becomes your fleet's crash-loop. Liveness should be nearly unconditional.
- **Shallow readiness checks that hide real unreadiness.** If readiness always returns 200 as long as the process is up, the load balancer will happily send traffic to an instance whose database pool is exhausted — because nothing ever told it not to.
- **No startup grace period.** Killing an instance mid-boot because it hasn't answered readiness within the steady-state timeout window turns every deploy into a crash-loop for slow-starting services.
- **Health checks that fan out to every downstream, every few seconds.** This is a self-inflicted load-testing tool aimed at your own dependencies, and it will amplify exactly the kind of partial outage it's trying to detect.
- **No drain signal on shutdown.** If a readiness check doesn't flip to "not ready" the instant graceful shutdown begins, the load balancer keeps routing new requests to a process that's about to exit, producing a wave of connection-reset errors on every deploy.
- **Treating a 200 status code as proof of correctness, not just availability.** A health check answers "can this instance be reached and does it think it's fine" — it does not prove business logic is correct or data is fresh. Don't overload it as a substitute for real functional monitoring.
- **Skipping this pattern on "it's just a small service."** Even a single-instance deployment benefits from readiness gating shutdown drain and from liveness catching a wedged process — the pattern isn't only for fleets, though its payoff scales with fleet size.

## Terms used

- **Liveness check** — answers "is the process alive and should it be restarted if not." Shallow by design.
- **Readiness check** — answers "should this instance currently receive new traffic." Can be deeper, gated on true hard dependencies only.
- **Shallow check** — verifies the process can respond, nothing more.
- **Deep check** — verifies specific dependencies are actually reachable/working.
- **Startup/initial-delay grace period** — a window during instance boot where steady-state health rules are suspended so slow initialization isn't mistaken for failure.
- **Drain (graceful shutdown)** — the period where a process stops accepting new work but finishes in-flight requests before exiting; readiness should fail deliberately during this window.
- **Flapping** — an instance oscillating rapidly between healthy/unhealthy states, usually from checks that are too sensitive or too frequent relative to real system noise.

## Going deeper

This pattern is catalogued as "Health Endpoint Monitoring" in the Azure Architecture Center's cloud design pattern catalog, and the liveness/readiness split is formalized as a first-class Kubernetes primitive (`livenessProbe` / `readinessProbe` / `startupProbe`) — worth reading the Kubernetes probe docs directly since they encode a lot of hard-won operational nuance (failure thresholds, success thresholds, probe types: HTTP, TCP, exec). The AWS and Azure Well-Architected Frameworks both treat health signals as foundational to the Reliability and Operational Excellence pillars (lesson 2) — this endpoint is the concrete mechanism behind the abstract pillar question "how do you know your workload is healthy." It's also the prerequisite this study guide's own resilience-failure-handling lessons lean on: a circuit breaker deciding whether a dependency is "open" is doing, internally, the same liveness-style judgment call this pattern formalizes at the instance level.

## Check yourself

1. Why is it dangerous to have a single `/health` endpoint used for both liveness and readiness?
2. Give an example of a dependency that should gate readiness, and one that shouldn't — and explain the difference in reasoning.
3. Why should a liveness check almost never make a network call to a downstream service?
4. What's the purpose of a startup grace period, and what goes wrong without one?
5. Why should an ambiguous or uncertain health-check result default to "unready" rather than "healthy"?

<details>
<summary>Answers</summary>

1. Because a downstream blip that should only cause a traffic-routing decision (readiness) instead triggers a restart decision (liveness) across every affected instance simultaneously — turning a transient, recoverable dependency issue into a self-inflicted mass outage.
2. A hard dependency you cannot function without at all (e.g., your primary database) should gate readiness — without it you genuinely can't serve requests. A dependency you already have a fallback or graceful degradation path for (e.g., an optional recommendation service) shouldn't gate readiness — it should be handled in the request path instead, so its outage doesn't take a whole instance offline.
3. Because liveness failures cause restarts. If liveness depends on a downstream that's temporarily unreachable, every instance touching that downstream restarts simultaneously, amplifying the downstream's bad day into your entire fleet crash-looping — the opposite of the resilience the pattern is meant to provide.
4. It suspends steady-state health-check timing during instance boot so a slow (but normal) startup — cache warming, connection pool initialization — isn't mistaken for a failure and killed. Without it, slow-starting services can crash-loop on every deploy, never actually finishing startup before being killed again.
5. Because the two failure modes are asymmetric: a false "unready" costs a little traffic to one instance temporarily, which is cheap and self-correcting. A false "healthy" sends real user requests into an instance that can't actually serve them correctly, producing real errors for real users. When uncertain, the cheaper mistake is the one to make.

</details>

## TL;DR

A health endpoint is the one signal that load balancers, orchestrators, and deploy pipelines all rely on to decide whether an instance is safe to use — so it has to be honest, cheap, and split into two distinct questions. Liveness ("is the process itself stuck?") should be shallow and check almost nothing external, because failing it triggers a restart, and restarting every instance because one shared dependency hiccuped just turns a small outage into a self-inflicted big one. Readiness ("should this instance get new traffic right now?") can be deeper, but only against dependencies you truly can't function without — not everything you happen to call — because failing it only removes the instance from rotation, a much cheaper and more appropriate consequence for a downstream blip, a slow startup, or a graceful-shutdown drain. Give new instances a startup grace period, make shutdown flip readiness off before the process exits, and when a check result is ambiguous, default to unready rather than healthy — the cost of a false negative is a little wasted capacity; the cost of a false positive is real broken requests.
