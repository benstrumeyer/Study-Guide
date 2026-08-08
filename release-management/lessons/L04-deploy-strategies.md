# L04 — Deploy Strategies: How New Bytes Reach the Fleet

> **The infrastructure half of shipping**: swapping running code safely is its own discipline — flags come later; you first need to know how to replace the version that's alive.

**Tier:** Novice  ·  **Lesson handle:** A one-page deploy-strategy decision note that picks a strategy for one real service given explicit constraints (downtime tolerance, cost ceiling, rollback-speed need, statefulness) and includes an annotated ASCII traffic diagram of the deploy window including draining and health checks.

---

## Intuition

Picture an airline that needs to replace the engines on every plane in its fleet. It can't just stop flying — passengers have tickets, cargo has deadlines, the whole economy of the airline depends on planes staying in the air. But the old engines are being retired. The new engines have better fuel economy and a safer ignition system. How does the airline manage the swap?

It has four broad options, and they map almost perfectly onto the four deploy strategies you'll use for the rest of your career.

**Recreate**: Ground the entire fleet. Bring every plane to the hangar, swap all engines overnight, then restart operations in the morning. Simple, fast to reason about, but the airport goes dark while it's happening. Every passenger waits. This is tolerable if your "passengers" are batch jobs running at 3 a.m., and completely unacceptable if they're paying customers hitting your API in real time.

**Rolling**: Rotate planes through the hangar a few at a time. Five planes come in for engine work while the other ninety-five keep flying with the old engines. Then the next five come in, and so on. The airport never fully closes. But for several hours, old-engine planes and new-engine planes are both in the air carrying passengers. The two fleets have to be compatible — you can't have the old planes' radio frequencies conflict with the new planes' avionics in ways that cause accidents mid-flight. This is the coexistence constraint that will show up again and again.

**Blue-green**: Keep a complete second airport on standby — same runway configuration, same gate assignments, fully fueled and staffed. When the new engines are ready, you flip the control-tower switch: all incoming flights are now directed to the second airport. The first airport sits idle but warm, all its planes still parked and ready. If something goes wrong at the new airport in the first hour, you flip the switch back. Instant recovery. The cost: you're paying for two full airports simultaneously.

**Canary**: Send one plane up with the new engine and watch it very carefully. If it performs well across fifty flights, send up ten more. Then fifty. Then the whole fleet. You never bet the entire operation on an untested change; you let reality validate the new engine before you commit. The tradeoff is time — a careful canary rollout takes longer than a full fleet switch.

Every deploy strategy you will ever encounter is a variation on one of these four. The rest of this lesson makes the mechanics concrete.

---

## What's Actually Happening

### Setting the Scene: Deploy vs. Release (Again)

Rung 1 established that deploy — moving bytes onto servers — is separate from release — exposing behavior to users. This lesson lives entirely in the deploy half. A feature flag can control whether users see a new behavior, but something still has to put the new binary onto the fleet. That "something" is a deploy strategy. Even a system with zero feature flags must still choose how to swap the running version, and the choice has concrete consequences for downtime, cost, and the speed at which you can undo a bad change.

Set flags aside entirely for this lesson. We are asking one question: given a fleet of instances running version N of your service, how do you get them all running version N+1 while keeping as many promises as possible to the people depending on the service right now?

### The Four Strategies in Detail

#### Recreate

The simplest strategy is also the most brutal: stop every instance of the old version, then start every instance of the new version.

The sequence looks like this: your orchestrator (a deployment system, a script, a Kubernetes deployment with `RollingUpdate` disabled) terminates all running instances, waits for them to drain and stop, then starts fresh instances running the new build. Once the new instances pass their health checks, the load balancer starts routing traffic.

The gap between "old stopped" and "new ready" is downtime. For a customer-facing API, this is usually unacceptable. For a background batch processor, a nightly ETL job, or an internal admin tool used only during business hours, this is often completely fine — and the simplicity is worth it. There's no coexistence window, no compatibility requirements between versions, no dual-state to reason about. The old version is gone; the new version is live.

When to reach for it: batch workloads, development/staging environments, services with explicit maintenance windows, or anywhere an operator can give users advance notice of a brief outage.

#### Rolling

A rolling deploy replaces instances in batches, keeping the rest of the fleet serving traffic the entire time.

Say you have twenty instances. Your orchestrator takes four offline, drains their in-flight connections, terminates the old version, starts the new version, waits for health checks to pass, then puts those four back in the load-balancer pool. It then repeats with the next four, and so on until all twenty are on the new version.

The result is a continuous operation with no downtime window — but you pay a price. **During the entire rollout window, old-version instances and new-version instances are both live in your fleet, both receiving real traffic.** A user request might hit an old instance. Their next request might hit a new instance. This is the coexistence window, and it demands something important from your code: old and new must be able to coexist without breaking each other.

This has two directions:

- **Backward compatibility**: the new version of your code must be able to handle data, events, and requests that were written by the old version. If you changed a JSON field name, new instances will see traffic that still uses the old field name. They have to handle it gracefully.
- **Forward compatibility**: the old version of your code must be able to handle data, events, and requests written by the new version. This is harder to reason about but equally important during the rollout window — old instances will see responses, events, or database rows written by new instances.

If you violate either of these, you get errors during the window. Users who hit an old instance after a new instance modified their session state might see failures. Events published by new instances that old instances cannot parse will be dropped or cause crashes.

Rolling deploys are the default in most container orchestrators and are appropriate for the majority of stateless services where the compatibility requirements can be met. Rollback is slower than blue-green — you have to run the rolling process in reverse, or re-deploy the old version, which takes as long as the original rollout.

#### Blue-Green

Blue-green maintains two parallel environments — call them blue and green — at all times. One is live (serving production traffic) and one is idle (but fully provisioned and warm).

When you want to deploy a new version: you deploy it to the idle environment while the live environment keeps serving traffic unaffected. You run smoke tests, validation, sanity checks — all against the idle environment, which is receiving no real user traffic. When you are satisfied, you flip the load balancer to point at the newly updated environment. It becomes live. The previously live environment becomes idle.

The flip itself is instantaneous from the load balancer's perspective — it's a configuration change, and modern load balancers apply it in milliseconds. Users on in-flight requests at the moment of the flip will finish against the old environment (because the load balancer drains them gracefully before cutting over), and new requests land on the new environment.

Rollback is equally fast: flip the load balancer back. The old environment is still warm, still fully provisioned. This is the defining advantage of blue-green — your rollback is not a redeploy, it's a pointer change.

The cost is real: you are running double the fleet capacity at all times. For a small service on cheap instances, this is negligible. For a memory-intensive service with hundreds of large instances, the cost doubles. Some teams run a reduced-capacity idle environment and scale it up before flipping — this saves money but introduces a delay before the cutover is possible.

There is a critical caveat with blue-green and stateful systems. The load-balancer flip moves traffic instantaneously, but your database does not have a blue and a green copy. Both environments share the same database. If the new version has already written data in a format the old version doesn't understand, flipping back will not undo those writes. The old version will start processing data it was never designed to handle. This is the reason "rollback is instant" is only fully true for stateless services. For anything involving schema changes or data mutations, rollback complexity reappears at the data layer even when it disappears at the deploy layer. Rung 7 addresses this directly.

#### Canary

A canary deploy sends a small fraction of real production traffic to the new version while the rest of the fleet continues running the old version.

The name comes from the historical practice of bringing canary birds into coal mines — their higher sensitivity to carbon monoxide meant they would show distress before the gas reached dangerous levels for humans. A canary instance in your fleet serves as an early warning system. If the new version has a bug that only surfaces under real production load, the canary instance will show it before it affects the majority of your users.

The mechanics: your load balancer or service mesh is configured to route, say, one percent of traffic to instances running the new version and ninety-nine percent to instances running the old version. You watch the canary's error rate, latency, and any relevant business metrics. If everything looks healthy after a bake period, you expand to five percent, then twenty, then fifty, then one hundred. If anything looks wrong, you pull the canary — route its traffic back to the old version.

Canary sits at the boundary between deploy strategy and progressive delivery. The deploy strategy part is: you have old-version and new-version instances in the fleet simultaneously, and a traffic-routing mechanism that controls the split. The progressive delivery part — which you'll fully explore in Rung 5 — adds intentional targeting, guardrail metrics, and explicit expansion gates. For now, understand canary as the deploy-strategy primitive: a small real-traffic test before a full rollout.

Canary shares the coexistence-window concern with rolling deploys. Old and new run simultaneously; the same compatibility requirements apply. And canary adds a new concern: your one-percent sample needs to be large enough in absolute terms to surface problems. If your service handles ten requests per second, one percent means one request per ten seconds. That's not enough traffic to distinguish a real error signal from random noise. Canary works well at scale and requires more care at low traffic volumes — a topic Rung 9 addresses when it covers statistical significance and automated canary analysis.

### The Connective Tissue: Health Checks, Readiness Probes, and Connection Draining

Every strategy except recreate claims to provide "zero downtime." In practice, that claim falls apart unless three mechanisms are working correctly. These mechanisms are the glue between the deploy strategy and the load balancer, and they are frequently misunderstood or misconfigured.

#### Health Checks

A health check is a periodic signal from your service to the infrastructure layer indicating that the instance is alive and functioning. It is typically implemented as an HTTP endpoint — often `/health` or `/healthz` — that returns a 200 status code when the instance is healthy and a non-200 code when it is not. The load balancer polls this endpoint on a configurable interval and removes instances from its rotation when they fail.

Health checks answer the question: "Is this instance still alive?" They are useful for detecting crashes, hangs, and resource exhaustion after an instance has been running.

#### Readiness Probes

A readiness probe answers a different and more important question during deployment: "Is this instance ready to receive production traffic yet?"

An instance that has just started is not necessarily ready. It may be warming up a cache, loading a large model into memory, establishing connection pools to a database, or completing some initialization routine. During this warmup period, it is alive — the process is running — but it would fail real requests. If the load balancer routes traffic to it before it's ready, users get errors.

A readiness probe is a separate check (often the same `/ready` endpoint pattern) that the orchestrator polls after starting a new instance. Only when the readiness probe succeeds does the orchestrator tell the load balancer to add the new instance to the rotation. This is the mechanism that makes "zero downtime" actually zero. Without it, your rolling deploy is actually a "minimal downtime" deploy — new instances take traffic before they're ready, and some requests fail.

A minimal readiness probe configuration (Kubernetes syntax, but every orchestrator has an equivalent):

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 2
  periodSeconds: 5
  successThreshold: 3   # 3 consecutive 200s before the pod joins the rotation
```

Readiness probes also govern removal. When an instance is being taken offline for a deploy, the orchestrator marks it "not ready" in the load balancer before terminating it. The load balancer stops routing new requests to it. But existing in-flight requests are already in-progress on that instance.

#### Connection Draining

Connection draining (sometimes called deregistration delay) is the period between "load balancer stops routing new requests to this instance" and "orchestrator terminates this instance." During this period, the instance is still alive and still processing the requests it received before it was marked not-ready. The load balancer gives those requests time to complete naturally before the instance is killed.

If you skip draining — if you terminate an instance the instant it's removed from the load balancer's rotation — any in-flight requests on that instance die mid-execution. The user gets a connection reset or a timeout. This is the most common source of "errors during deploy" in systems that claim to do zero-downtime rolling deploys but haven't configured draining properly.

The drain timeout needs to match your request duration profile. If your service handles requests that complete in under a second, a fifteen-second drain timeout is more than sufficient. If you have long-running operations — a video processing job, a large PDF export, a complex data aggregation — you need a drain timeout long enough for the longest realistic request to complete. There is a tradeoff: a very long drain timeout slows down your deploys.

The full sequence for removing an instance correctly is:

1. Orchestrator signals the load balancer: "stop routing new requests to this instance."
2. Load balancer marks the instance not-ready and stops sending new traffic.
3. Drain window: in-flight requests complete.
4. Orchestrator terminates the instance.
5. New instance starts.
6. Readiness probe passes.
7. Load balancer marks the new instance ready and begins routing traffic.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant LB as Load Balancer
    participant Old as Old Instance
    participant New as New Instance

    O->>LB: mark old instance not-ready
    LB->>LB: stop routing new requests to old instance
    Note over Old: drain window - in-flight requests finish
    O->>Old: terminate
    O->>New: start new instance
    O->>New: poll readiness probe
    New-->>O: 200 OK (ready)
    O->>LB: add new instance to rotation
    LB->>New: begin routing traffic
```

*Skipping the drain step or the readiness poll turns "zero downtime" into dropped requests.*

Skip step 2.5 (draining) and users see errors. Skip step 6 (readiness) and users see errors. Both are required for the "zero downtime" promise to hold.

### Stateful vs. Stateless Services

All four strategies are cleanest when your service instances are stateless — each instance holds no user-specific data in memory or on local disk. The load balancer can route any request to any instance without consequence. Replacing an instance loses nothing.

Real services are often not purely stateless. Common sources of state that complicate deploys:

**In-memory session state**: if your service stores user session data in the instance's memory (not in a shared session store), then a user whose session is on an instance that gets terminated loses that session. Their next request lands on a new instance that knows nothing about them — they may be logged out, lose a shopping cart, or lose form progress.

The solution is almost always to move session state out of the instance and into a shared store — a database, a cache cluster, or a cookie. This makes the service stateless from the deploy system's perspective.

**Sticky sessions (session affinity)**: some systems configure the load balancer to always route a given user's requests to the same instance. This is a workaround for in-memory session state. It works until the instance is taken offline for a deploy, at which point the session is lost anyway. Sticky sessions also complicate rolling deploys because instances accumulate "stuck" users who can't be safely migrated.

**Long-lived connections**: WebSocket connections, server-sent event streams, and long-polling connections are stateful at the network level. A connection draining timeout that is appropriate for short HTTP requests may be far too short for a WebSocket connection that a user has held open for twenty minutes. Deploys of services with long-lived connections require either a longer drain window, explicit client-side reconnect logic (clients detect the disconnect and reconnect to a new instance), or session continuity mechanisms at the protocol layer.

**Sticky data on local disk**: if your instance writes anything to its local filesystem that is needed for future requests — uploads, temporary processing artifacts, a local SQLite database — then replacing the instance loses that data. The solution is the same: move it to shared storage.

Stateful services require you to think about each strategy more carefully. Rolling deploys with sticky sessions can mean users whose sessions live on old instances continue hitting old instances until their sessions expire, long after the rollout "completes." Blue-green deploys with shared databases still share the database, so database-level state does not roll back with the load-balancer flip. Canary deploys with sticky-session load balancers may route the same users to the canary every time, making your canary sample non-representative.

The general principle: the more state your service holds, the more complicated every deploy strategy becomes. Rung 7 addresses the hardest version of this problem — database schema changes — in detail.

### The Decision Spectrum

There is no single best strategy. The right choice depends on four variables:

**Downtime tolerance**: Can you afford any downtime at all? If no, eliminate recreate. If you have a maintenance window, recreate becomes viable.

**Cost ceiling**: Can you afford double capacity? If no, blue-green is off the table at full scale. If you have spare capacity or the instances are cheap, it may be worth the cost for the rollback speed.

**Rollback speed**: How fast do you need to undo a bad deploy? Blue-green offers the fastest rollback (a load-balancer flip). Rolling requires a re-deploy (another rolling pass with the old version). Canary is fast as long as the blast radius is small. Recreate rollback is a full recreate in the other direction.

**Blast radius control**: How much of your traffic do you want to expose to an untested version? Recreate exposes all of it the moment the new version starts. Rolling exposes a batch at a time. Canary keeps exposure minimal until you've validated. Blue-green exposes all of it at the flip, but the flip can be undone.

| Strategy | Downtime | Cost overhead | Rollback speed | Blast radius during deploy |
|---|---|---|---|---|
| Recreate | Yes | None | Fast (recreate in reverse) | 100% after restart |
| Rolling | None | None | Slow (re-deploy) | Grows with batch progress |
| Blue-green | None | ~Double | Very fast (flip) | 100% at cutover |
| Canary | None | Small | Fast (while % is small) | Controlled by percentage |

Mapping real constraints: a nightly batch job that runs at 2 a.m. with a built-in maintenance window → recreate. A stateless API with no maintenance window budget → rolling, assuming compatibility is manageable. A payment processing service where rollback must be seconds and compatibility is hard → blue-green. A high-traffic product with a track record of subtle regressions → canary.

---

## The Workflow (Copy This)

Use this sequence every time you are picking a deploy strategy for a service.

**Step 1: Characterize the service.**
- Is it stateless or stateful? What state does it hold, and where?
- What is the typical request duration (milliseconds, seconds, minutes)?
- Does it have long-lived connections (WebSockets, SSE)?
- Does it have any database schema changes accompanying this deploy?

**Step 2: Name the hard constraints.**
- Downtime tolerance: zero, or does a maintenance window exist?
- Cost ceiling: is double capacity acceptable, partially acceptable, or out of the question?
- Rollback speed required: seconds, minutes, or "however long a re-deploy takes is fine"?
- Blast-radius concern: is this a high-risk change where limiting initial exposure matters?

**Step 3: Eliminate strategies that violate hard constraints.**
- Any downtime constraint → eliminate recreate.
- Cost ceiling prohibits double capacity → eliminate full blue-green (consider a reduced-standby variant).
- Rollback must be seconds → eliminate rolling (consider blue-green or canary with a small initial percentage).
- Service has in-flight incompatible changes (schema, protocol, session format) → eliminate rolling and canary unless you have a compatibility plan.

**Step 4: From remaining candidates, pick the simplest one that satisfies constraints.**
Simple is underrated. A plain rolling deploy is operationally simpler than blue-green. If rolling works, use rolling.

**Step 5: Define the operational parameters.**
- Rolling: what batch size? What drain timeout? What readiness probe endpoint and threshold?
- Blue-green: how long will you keep the old environment warm after the flip? What's the rollback trigger?
- Canary: what's the initial percentage? What metrics will you watch? What is the bake time before expanding? What expansion steps?
- Recreate: what is the maintenance window? Who communicates it? Is there a status page update?

**Step 6: Draw the traffic diagram.**
Literally diagram where requests go during the deploy window. Label old instances, new instances, the load balancer, the database. Mark which instances are draining, which are not-ready, which are live. This makes the coexistence window visible and forces you to confront the compatibility question concretely.

**Step 7: State the rollback procedure.**
Before you deploy, write down exactly how you undo it. "Flip the load balancer back" or "re-deploy v1.2.3 as a rolling deploy" — whatever it is, make it explicit. If you don't know the rollback procedure before you deploy, you will be learning it under pressure when things go wrong.

---

## Produce the Artifact

The artifact for this lesson is a deploy-strategy decision note. It is one page. It is a living document you write before a deploy and share with your team. Here is the template, filled with placeholder text you replace:

```
Deploy Strategy Decision Note
==============================
Service: <name>
Version: <old version> → <new version>
Date:    <planned deploy date>
Author:  <your name>

CONSTRAINTS
-----------
Downtime tolerance:    <zero / maintenance window: Tue 2–4 a.m. / etc.>
Cost ceiling:          <double capacity acceptable / not acceptable / partial>
Rollback speed needed: <seconds / minutes / "re-deploy is fine">
Blast-radius concern:  <high (risky change) / medium / low (routine)>
Statefulness:          <stateless / sessions in Redis / sticky sessions /
                        long-lived WebSockets / etc.>
Schema changes:        <none / additive only / expand step (rung 7 applies)>

ELIMINATED STRATEGIES
---------------------
Recreate:    <reason eliminated, or "viable">
Rolling:     <reason eliminated, or "viable">
Blue-green:  <reason eliminated, or "viable">
Canary:      <reason eliminated, or "viable">

CHOSEN STRATEGY: <ROLLING / BLUE-GREEN / CANARY / RECREATE>
Rationale: <2–3 sentences: why this one given the constraints above>

OPERATIONAL PARAMETERS
----------------------
<For rolling:>
  Batch size:        <e.g., 25% of fleet per wave>
  Drain timeout:     <e.g., 30 seconds>
  Readiness probe:   <endpoint + success threshold, e.g., GET /ready → 200,
                      3 consecutive passes, 5-second interval>
  Compatibility:     <confirm old+new coexist: what was checked>

<For blue-green:>
  Idle env:          <blue or green>
  Pre-flip checks:   <smoke test list>
  Cutover trigger:   <who executes, what signal>
  Warm standby for:  <how long old env stays warm, e.g., 2 hours>
  Rollback trigger:  <what condition → flip back>

<For canary:>
  Initial %:         <e.g., 1%>
  Bake time:         <e.g., 30 minutes per stage>
  Expansion steps:   <e.g., 1% → 10% → 50% → 100%>
  Watch metrics:     <error rate, p99 latency, <business KPI>>
  Abort threshold:   <e.g., error rate > 0.5% or p99 > 800ms>
  Rollback:          <route canary traffic back to old, procedure>

<For recreate:>
  Maintenance window: <start/end time, timezone>
  Status page:        <who updates, what message>
  Estimated downtime: <estimate>
  Rollback:          <recreate with old version, estimated time>

ROLLBACK PROCEDURE
------------------
<Write this out in plain steps BEFORE you deploy.>
1. <step>
2. <step>
3. <step>
Estimated rollback time: <X minutes>

TRAFFIC DIAGRAM — DEPLOY WINDOW
--------------------------------
<Draw ASCII or describe clearly. Example for rolling deploy:>

Before deploy:
  [LB] ──┬── [v1 inst-1] (ready)
         ├── [v1 inst-2] (ready)
         ├── [v1 inst-3] (ready)
         └── [v1 inst-4] (ready)

Wave 1: drain inst-1 and inst-2
  [LB] ──┬── [v1 inst-1] (draining — no new requests)
         ├── [v1 inst-2] (draining — no new requests)
         ├── [v1 inst-3] (ready, absorbs redirected load)
         └── [v1 inst-4] (ready, absorbs redirected load)

Wave 1: start new instances, await readiness
  [LB] ──┬── [v2 inst-1] (not-ready — probe pending)
         ├── [v2 inst-2] (not-ready — probe pending)
         ├── [v1 inst-3] (ready)
         └── [v1 inst-4] (ready)

Wave 1: readiness probes pass → add to LB
  [LB] ──┬── [v2 inst-1] (ready) ← NEW
         ├── [v2 inst-2] (ready) ← NEW
         ├── [v1 inst-3] (ready) ← COEXISTENCE WINDOW BEGINS
         └── [v1 inst-4] (ready)

Wave 2: (repeat)

After deploy:
  [LB] ──┬── [v2 inst-1] (ready)
         ├── [v2 inst-2] (ready)
         ├── [v2 inst-3] (ready)
         └── [v2 inst-4] (ready)

[DB] is shared by all instances throughout. No DB changes in this deploy.
```

---

## Pitfalls

**Pitfall 1: Rolling deploy with incompatible code**
The tell: errors spike partway through a rolling deploy, then stop, then spike again — a pattern that correlates perfectly with waves of old-instance teardown. Old instances are receiving data written by new instances they don't understand, or new instances are receiving requests shaped for the old API contract.
Fix: before any rolling deploy, ask explicitly: "What data, messages, and requests will old instances see that were produced by new instances, and vice versa?" If the answer is "formats that weren't valid before this change," you need to either add a compatibility shim, use a different strategy (blue-green with an instant cutover and no coexistence window), or sequence the deploy differently — often the API consumer deploys first with a tolerant reader, then the producer changes.

**Pitfall 2: Missing or misconfigured readiness probe**
The tell: a brief spike of 502 or 503 errors at the beginning of each rolling wave, exactly when new instances join the pool. The errors stop once the instances warm up.
Fix: implement a dedicated readiness endpoint that only returns 200 when the instance has completed initialization — caches warmed, connection pools established, any required startup routines finished. Configure your orchestrator to wait for this probe to pass before adding the instance to the load-balancer rotation. Do not use the same endpoint for health checks and readiness checks; they answer different questions.

**Pitfall 3: No connection draining**
The tell: users report sporadic "connection reset" or "request failed" errors that correlate precisely with deploy timing. The errors are brief and stop after the deploy wave completes.
Fix: configure a drain timeout in your load balancer or orchestrator that matches your request-duration profile. The instance must stay alive and processing in-flight requests for the full drain window after it's removed from the rotation. For most HTTP services, thirty seconds is conservative and safe. For services with long-running operations, measure your 99th-percentile request duration and add a buffer.

**Pitfall 4: Assuming blue-green rollback is instant when the database has diverged**
The tell: you flip the load balancer back to the old environment, and the old environment immediately starts throwing database errors — null-pointer exceptions on columns the new version added, deserialization failures on rows the new version wrote in a new format.
Fix: blue-green gives you instant load-balancer rollback. It does not give you database rollback. Before flipping, ask: "Has the new version written any data in a format the old version cannot handle?" If yes, your rollback procedure is more complex than a load-balancer flip. This is exactly why Rung 7 exists — it teaches you to make schema changes in a way that keeps both versions functional simultaneously.

**Pitfall 5: Canary slice too small to be meaningful**
The tell: you run a canary at one percent for thirty minutes, see no errors, expand to one hundred percent, and then discover a bug that affects a specific user action that occurs, on average, once every five minutes across the whole user base. At one percent, you'd expect one such action every five hundred minutes. Your bake window was thirty minutes; statistically, you had almost no chance of seeing it.
Fix: your canary percentage and bake time need to be sized against the expected frequency of the behavior you're trying to protect. High-frequency paths (every API call) can be validated with a small canary and a short bake. Low-frequency paths (a checkout flow, a billing update, a password reset) require either a larger percentage, a longer bake, or explicit targeted traffic to stress that path. Rung 9 covers the statistical machinery for making this rigorous.

**Pitfall 6: Ignoring stateful session loss in a rolling deploy**
The tell: users intermittently report being "logged out" or "losing their cart" during the deploy window. It correlates with users whose requests were being handled by instances that got taken offline.
Fix: move session state out of instance memory before running rolling deploys. Use a shared session store — a database, a Redis cluster, or signed cookies that the client carries. Once session state is external, any instance can handle any request and instance termination loses nothing. If you cannot move session state immediately, use blue-green (which terminates no instances until after the flip) or schedule the deploy for a low-traffic window with a short drain timeout.

---

## Terms Used

- **Deploy**: the act of placing a new version of software onto running infrastructure. Moving bytes onto servers.

- **Release**: the act of exposing new behavior to users. Controlled independently of deploy when feature flags are in use.

- **Deploy strategy**: the mechanism by which a running fleet transitions from one version to another — recreate, rolling, blue-green, or canary.

- **Recreate deploy**: all old instances are stopped before any new instances are started. Simplest strategy; involves downtime.

- **Rolling deploy**: instances are replaced in batches while others continue serving traffic. No downtime but creates a coexistence window.

- **Blue-green deploy**: a second full environment is prepared with the new version, then traffic is switched to it in one step. Old environment stays warm for fast rollback.

- **Canary deploy**: a small percentage of traffic is sent to the new version first; the percentage expands after validation.

- **Coexistence window**: the period during a rolling or canary deploy when instances running the old version and instances running the new version are both live and serving production traffic simultaneously.

- **Backward compatibility**: the new version of code can correctly handle data, messages, and requests produced by the old version.

- **Forward compatibility**: the old version of code can correctly handle data, messages, and requests produced by the new version. Required during rolling/canary coexistence windows.

- **Load balancer**: the infrastructure component that distributes incoming requests across available instances. Controls which instances receive traffic.

- **Health check**: a periodic probe (typically an HTTP endpoint) that tells the load balancer or orchestrator whether an instance is alive and functioning. Detects crashes and hangs after startup.

- **Readiness probe**: a probe that tells the orchestrator whether an instance has completed initialization and is ready to receive production traffic. Distinct from a health check. Prevents traffic from reaching not-yet-ready instances.

- **Connection draining**: a period during instance shutdown when the load balancer stops routing new requests to the instance but allows in-flight requests to complete before the instance is terminated.

- **Double capacity**: the cost overhead of blue-green deploys, where two full environments are provisioned simultaneously.

- **Traffic cutover**: the moment in a blue-green deploy when the load balancer switches from the old environment to the new one.

- **Stateless service**: a service where instances hold no user-specific state in memory or on local disk. Any instance can handle any request interchangeably.

- **Stateful service**: a service where instances hold persistent user-specific state, complicating instance replacement.

- **Blast radius**: the fraction of users or traffic affected if the new version has a bug. Canary minimizes blast radius; recreate and blue-green expose all traffic at once.

- **In-flight requests**: requests that have been received by an instance and are actively being processed at the moment a deploy or termination begins.

- **Bake time**: a deliberate waiting period at a given canary percentage before expanding further, allowing metrics to stabilize and problems to surface.

- **Progressive delivery**: the practice of combining a deploy strategy with flag-based exposure control and guardrail metrics to expand releases incrementally. Covered in Rung 5.

---

## Going Deeper

**Read:** The concepts of rolling deploys and blue-green deploys are covered in Martin Fowler's bluegreendep article on martinfowler.com. The Kubernetes documentation on deployments covers rolling update mechanics and readiness probe configuration in concrete detail. The Envoy proxy documentation covers connection draining under "graceful shutdown."

**Practice:** Take a service you own or know well. Fill out the deploy-strategy decision note template for the last deploy that went to production. Would you have chosen the same strategy? Did that deploy have a defined rollback procedure? Did it have readiness probes configured? What would have happened if one of the new instances had taken sixty seconds to warm up?

**Practice:** Draw a traffic diagram — on paper or a whiteboard — for a blue-green cutover, showing: the load balancer, both environments, the shared database, and the state of each environment at three moments: T-minus-zero (just before the flip), T-zero (the flip moment, with in-flight requests), and T-plus-one-minute (after the flip, with the old environment still warm). What happens to a request that started on the old environment at T-minus-two-seconds?

**Bridge to Rung 5 — Progressive Delivery in Practice:** Rung 4 treated the deploy layer (which bytes are on which instances) and the release layer (which users see which behavior) as separate concerns. In practice, the most powerful shipping systems fuse them. Rung 5 shows you how to deploy dark — get new code onto the fleet via a rolling or canary deploy without any users seeing it — and then separately expand user exposure ring by ring using feature flags and targeting rules, all while watching pre-agreed guardrail metrics that determine whether each ring expansion is safe to proceed. The deploy strategy you choose in this lesson determines the foundation on which that progressive delivery system operates.
