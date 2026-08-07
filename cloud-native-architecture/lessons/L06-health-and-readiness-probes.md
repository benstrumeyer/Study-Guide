# Health, Readiness, and Graceful Shutdown
> The orchestrator can only self-heal a system that tells it, honestly and continuously, whether each instance is alive, ready, and finished.

**Tier:** 6/10 - Intermediate | **Lesson handle:** `health-and-readiness-probes`

## Intuition

Imagine a restaurant with a manager (the orchestrator) who never walks the floor. The manager relies entirely on servers (your service instances) to self-report three things: "I'm conscious," "I'm ready to take a table," and "give me a moment, I'm finishing my last order before you sit someone new with me." If a server has a mental breakdown and just stands there, the manager needs a way to know to send them home and bring in a replacement. If a server is still setting up their station, the manager shouldn't seat anyone with them yet. And if a server is about to go home, the manager shouldn't assign them a new table thirty seconds before they clock out.

That's the entire chapter. Liveness probes answer "is this instance conscious?" Readiness probes answer "should traffic go here right now?" Startup probes answer "has this slow-starting instance finished booting?" And graceful shutdown — triggered by a SIGTERM signal — answers "let me finish what I'm holding before you kill me."

None of this is exotic. It's the plumbing that makes two ideas from earlier lessons actually work in practice: self-healing (an unhealthy cattle instance gets replaced automatically) and disposability (instances come and go without dropping requests on the floor). Without probes and graceful shutdown, "cattle, not pets" is a slogan. With them, it's an operational guarantee.

## What's actually happening

A cloud-native orchestrator (most concretely, Kubernetes — see the kubernetes guide) manages instances it cannot inspect from the inside. It doesn't know your application's internals; it only knows what you tell it through a narrow, well-defined interface. That interface is probes.

**Three probe types, three different questions:**

- **Liveness probe** — "Is the process still functioning, or is it stuck/deadlocked/corrupted?" A failing liveness probe tells the orchestrator: kill this instance and start a fresh one. This is the mechanism behind self-healing. A liveness check should be cheap and internal — "can my own event loop respond at all" — not "can I reach the database," because a database outage would then cause the orchestrator to kill and restart every instance in a loop, which helps nobody and can make an outage worse.

- **Readiness probe** — "Is this instance currently able to serve traffic well?" A failing readiness probe does *not* kill the instance — it just pulls it out of the load-balancing rotation until it passes again. This is the right place to check dependencies: is my connection pool to the database established? Have I finished loading a cache? Am I temporarily overloaded and shedding load? Readiness is about traffic routing, not survival.

- **Startup probe** — for services with a slow, unpredictable boot (loading a large model, warming a cache, running migrations), a startup probe tells the orchestrator "don't even begin liveness/readiness checks — and don't kill me for being slow — until I signal I've finished starting." Without it, a slow-booting instance can get killed by a liveness probe before it ever had a chance to come up, causing a crash loop.

The distinction between liveness and readiness is the single most commonly confused part of this topic, and it's worth sitting with. Liveness governs "restart or don't." Readiness governs "route traffic or don't." Conflating them — for example, wiring your liveness probe to your database connectivity — turns a downstream outage into a self-inflicted cascading restart storm across your entire fleet.

**Graceful shutdown is the mirror image of startup.** When the orchestrator decides to remove an instance (scaling down, rolling a new deploy, evicting for a node upgrade), it doesn't just kill the process. It sends a SIGTERM signal and starts a grace period clock. A well-behaved service, on receiving SIGTERM, should:

1. Stop accepting new requests / new work.
2. Finish in-flight requests it's already holding.
3. Close connections and flush any buffers cleanly.
4. Exit on its own before the grace period expires.

If the process hasn't exited by the end of the grace period, the orchestrator sends SIGKILL — an unconditional, un-catchable termination. There's a subtlety here that trips people up: the orchestrator typically stops routing new traffic to the instance and sends SIGTERM at roughly the same moment, but propagation isn't instant. A load balancer or service mesh may still have a few in-flight requests routed to the terminating instance for a brief window after SIGTERM fires. That's *why* step 2 matters — the process must keep serving what's already arrived even after it's told to stop, rather than slamming the door.

Put together, these four mechanisms — liveness, readiness, startup, graceful shutdown — form a contract between your process and the orchestrator. Your process promises to report its state honestly at each of these checkpoints; the orchestrator promises to act correctly on that report (restart, route, wait, or drain). When either side breaks the contract — a service that reports "ready" while its DB pool is empty, or an orchestrator config with no grace period — the disposability and self-healing that cloud-native architecture promises quietly evaporates, and you're back to manually babysitting instances, which is exactly the pets model this whole approach exists to escape.

```mermaid
stateDiagram-v2
    [*] --> Starting: process launches
    Starting --> Starting: startup probe failing
    Starting --> NotReady: startup probe passes
    NotReady --> Ready: readiness probe passes
    Ready --> NotReady: readiness probe fails\n(pulled from LB rotation)
    NotReady --> Ready: readiness probe passes again
    Ready --> Terminating: SIGTERM received\n(scale-down / deploy / eviction)
    NotReady --> Terminating: SIGTERM received
    Terminating --> Terminating: draining in-flight requests
    Terminating --> [*]: clean exit before grace period
    Terminating --> [*]: SIGKILL at grace period end

    Starting --> [*]: liveness fails repeatedly\n(orchestrator kills + reschedules)
    Ready --> [*]: liveness fails\n(orchestrator kills + reschedules)
    NotReady --> [*]: liveness fails\n(orchestrator kills + reschedules)
```
**One instance's whole life, told entirely through probe results and signals — nothing more.**

> **Common misconception:** "A failing health check kills the instance." Only a failing *liveness* probe does that. A failing *readiness* probe just removes the instance from traffic — it stays alive, unkilled, quietly waiting to become ready again. Wiring the wrong check to the wrong consequence is the most common way teams accidentally build a self-DDoS machine out of their own orchestrator.

## The workflow (copy this)

1. **Write a liveness endpoint that checks almost nothing.** It should answer "is my process able to respond at all" — not "are my dependencies healthy." A good liveness check is a cheap in-memory response: no database calls, no calls to other services.
2. **Write a readiness endpoint that checks what traffic-readiness actually depends on.** Connection pool established? Required caches warmed? Not currently shedding load due to overload? This is where dependency checks belong.
3. **If startup is slow or variable, add a startup probe** (or equivalent startup-phase config) so the orchestrator doesn't kill a legitimately-still-booting instance before it's had a fair chance.
4. **Configure sane thresholds and periods**, not defaults copy-pasted blindly: how many consecutive failures before acting, how often to check, how long to wait for a response. Too aggressive and normal jitter causes false restarts; too lax and a genuinely stuck instance stays in rotation for minutes.
5. **Handle SIGTERM in your application code.** Register a shutdown handler that stops accepting new work, waits for in-flight work to finish (with a hard internal timeout of your own, shorter than the orchestrator's grace period), then exits.
6. **Set a grace period long enough for your slowest legitimate in-flight request to finish**, plus margin — not the orchestrator's arbitrary default.
7. **Test the unhappy paths deliberately**: kill -SIGTERM a running instance mid-request and confirm it drains instead of dropping the connection; make a dependency unavailable and confirm readiness fails without liveness also failing; slow down startup artificially and confirm the startup probe (not liveness) is what's being checked.

## Produce the artifact

Sketch — in prose or pseudo-config, not necessarily a working manifest — the probe and shutdown contract for one real service you run or plan to run. Answer explicitly:

- Liveness: what exact condition, checked how often, how many failures before restart?
- Readiness: what exact condition(s), and what's the consequence of each dependency being down?
- Startup: does this service need one? What's the slow part?
- Graceful shutdown: what does your SIGTERM handler do, in what order, and what's your grace period?

If you can't answer all four crisply for a service you already run in production, that's the gap this lesson exists to close — go write the missing piece for real, not hypothetically.

## Pitfalls

- **Liveness probe checks a downstream dependency.** The database blips, every instance's liveness fails simultaneously, the orchestrator restarts your entire fleet at once, and now you have a self-inflicted total outage layered on top of a minor database hiccup. Liveness should check the process itself, not the world around it.
- **No readiness probe at all — only liveness.** The instance gets marked "alive" the instant the process starts, and the orchestrator routes real traffic to it before it's actually ready to serve (cold caches, no DB connection yet), producing a wave of errors on every deploy or scale-out event.
- **Ignoring SIGTERM entirely.** The process gets SIGKILLed at the end of the grace period with in-flight requests still open, producing dropped connections and client-visible errors on every routine scale-down or deploy — the exact opposite of the "seamless" experience cloud-native is supposed to deliver.
- **Grace period shorter than realistic request duration.** Long-running requests (large uploads, slow reports) get hard-killed mid-flight because the orchestrator gave up waiting before the handler finished draining.
- **Readiness probe that never fails under real overload.** If readiness always returns "ready" regardless of actual load, it can't protect the instance from being sent more traffic than it can handle — defeating the entire purpose of having it.
- **Treating probe endpoints as unauthenticated public API surface without thought.** They usually need to be reachable by the orchestrator's network path without requiring the same auth as your real API, but that reachability should be scoped deliberately, not left wide open by accident.
- **Copy-pasting threshold values from a tutorial** without considering your own service's actual startup time, request duration distribution, or tolerance for false-positive restarts.

## Terms used

- **Liveness probe** — periodic check answering "is this process alive and functioning"; failure triggers a restart.
- **Readiness probe** — periodic check answering "should traffic be routed here right now"; failure pulls the instance from rotation without killing it.
- **Startup probe** — a probe active only during a slow boot phase, deferring liveness/readiness checks until startup is confirmed complete.
- **SIGTERM** — a termination signal a process can intercept and handle gracefully, conventionally used to request an orderly shutdown.
- **SIGKILL** — an unconditional, un-catchable termination signal; the orchestrator's last resort after the grace period expires.
- **Grace period** — the window between SIGTERM and SIGKILL during which a process is expected to finish in-flight work and exit on its own.
- **Draining** — the practice of finishing already-accepted work while refusing new work, during shutdown.
- **Crash loop** — a cycle where an instance repeatedly starts, fails a health check, and gets restarted, often caused by a misconfigured probe.
- **Self-healing** — an orchestrator property (dependent on liveness probing) where unhealthy instances are automatically replaced without human intervention.

## Going deeper

- The Kubernetes probe model (liveness/readiness/startup, HTTP/TCP/exec probe mechanics) is the dominant real-world implementation of everything in this lesson — see the kubernetes guide in this workspace for the orchestrator side of this contract.
- The container packaging side — what a process looks like before it's ever probed — is covered in the docker guide.
- CNCF's landscape includes service meshes and ingress controllers that add their own layer of traffic draining atop orchestrator-level readiness; that nuance is qualitative context for the CNCF-landscape lesson later in this ladder, not something to chase down here.
- Worth independently verifying, since exact defaults vary by orchestrator version: the specific default probe timing and grace-period values for whatever platform you actually deploy to — don't assume the numbers from any one tutorial (including this one) are current for your setup.

## Check yourself

1. Why should a liveness probe avoid checking downstream dependencies like a database?
2. An instance is failing its readiness probe but passing its liveness probe. What does the orchestrator do, and what does it *not* do?
3. What problem does a startup probe solve that liveness/readiness alone don't?
4. Walk through, in order, what a well-behaved service should do between receiving SIGTERM and exiting.
5. What real failure mode results from setting the grace period shorter than your longest realistic request?

<details>
<summary>Answers</summary>

1. Because a downstream outage would then fail liveness on every instance simultaneously, causing the orchestrator to restart the entire fleet at once — turning a minor dependency blip into a self-inflicted total outage. Liveness should reflect only whether the process itself is functioning.
2. It pulls the instance out of the load-balancing rotation (stops sending it new traffic) but does *not* kill or restart it — the instance stays alive and can be re-added to rotation the moment readiness passes again.
3. It gives a legitimately slow-booting instance time to finish starting before liveness/readiness checks (which would otherwise fail during a long boot) can trigger a premature kill — avoiding a crash loop for services with variable or heavy startup work.
4. Stop accepting new requests, finish in-flight requests already accepted, close connections/flush buffers cleanly, then exit on its own — all before the orchestrator's grace period expires and it resorts to SIGKILL.
5. In-flight requests that are still legitimately running get hard-killed mid-flight when SIGKILL arrives, producing dropped connections and client-visible errors during what should be a routine, seamless scale-down or deploy.

</details>

## TL;DR

Liveness answers "restart me or not," readiness answers "route to me or not," and startup buys slow-booting instances time before either check applies. SIGTERM plus a grace period is the shutdown half of the same contract: stop taking new work, finish what's in flight, exit cleanly before the orchestrator resorts to SIGKILL. Get the liveness/readiness distinction wrong — especially by wiring liveness to a downstream dependency — and you can turn a minor outage into a fleet-wide self-inflicted restart storm. This probe-and-signal contract is what actually makes self-healing and disposability (Lessons 1 and 3) operationally real rather than aspirational.
