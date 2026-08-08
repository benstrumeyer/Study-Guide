# Lesson 6 — Health Probes and Self-Healing

> **Self-healing is only as smart as the cluster's definition of "healthy"**: probes are how you teach Kubernetes what healthy actually means for your app.

**Tier:** Intermediate  ·  **Lesson handle:** All three probe types added to a real app; deliberately break liveness to observe a restart loop, fail readiness to watch the Pod drop from Service endpoints without restarting, then fix both with a written explanation of each probe's job.

---

## Intuition

Imagine you run a food court with fifty counters, each staffed by one cashier. You want the food court to run itself — when something goes wrong, you don't want to babysit it. So you hire three kinds of staff to watch over the counters.

The first is a doctor doing pulse checks. Every thirty seconds she walks up to each counter, does a quick test, and if she finds no pulse — the cashier is completely unresponsive, frozen, eyes glazed — she calls the stretcher and gets a replacement. The stretcher comes, the cashier is taken out, a fresh one is brought in. The doctor does not come for slow cashiers or distracted cashiers. She comes only for ones that have genuinely stopped functioning: locked up, wedged in a loop, brain completely stalled. That is your **liveness probe**.

The second staff member manages the "Now Serving" signs at each counter. Every few seconds she checks whether a counter is ready to take customers. If a cashier is still counting their drawer, or waiting for the register to reboot, or swamped with a line ten deep, she flips the sign to "Closed." Customers get routed to other open counters. Critically, she does not fire the cashier or drag them out. She just closes the line until the cashier signals they are ready again, then the sign flips back to "Open." The cashier keeps their job; they just go off the rotation temporarily. That is your **readiness probe**.

The third is a manager standing at the door when a brand-new cashier first arrives for their shift. That cashier might need twenty minutes to get their uniform on, learn the register, set up their float. The manager holds up a hand to the doctor: "Don't do pulse checks yet, this person is still getting ready." Once the cashier gives a thumbs-up, the manager steps aside and both the doctor and the sign-manager start their normal routines. That is your **startup probe**.

Without these three roles, the food court is flying blind. It can replace cashiers, but only when a node crashes — equivalent to the whole counter falling through the floor. It cannot distinguish a frozen cashier from a slow one. It cannot temporarily close a busy counter without firing the person. It cannot protect a new hire from being declared dead before they have even put on their apron. Probes are how you make those distinctions explicit, and the entire intelligence of Kubernetes self-healing flows from getting them right.

---

## What's actually happening

### The kubelet is the probe runner

Probes are not run by some external monitoring system. The **kubelet** — the node agent that manages containers on each worker node — runs all three probe types directly against the containers it is responsible for. The probe results feed into two distinct decisions: whether to kill and restart the container (liveness), and whether to include this Pod in the endpoints list that backs its Services (readiness). These are two completely separate codepaths, which is why the failure behavior of liveness and readiness is so different.

### Probe mechanisms

Every probe type — liveness, readiness, and startup — supports three check mechanisms. You pick one per probe.

**`httpGet`** sends an HTTP GET request to a specified path and port on the container. Any response with a status code in the 200–399 range counts as success. A 4xx, 5xx, connection refused, or timeout counts as failure. This is by far the most common mechanism for web applications. You specify `path`, `port`, and optionally `httpHeaders`.

**`tcpSocket`** opens a TCP connection to a specified port. If the connection is established successfully, the probe passes. If the port is not listening or the connection is refused, it fails. This is appropriate for protocols like databases, message brokers, or any service where you can assert "the port is open and accepting connections" as a meaningful health signal — but where parsing an HTTP response is not appropriate or possible.

**`exec`** runs an arbitrary command inside the container. An exit code of zero means success; any non-zero exit code means failure. This is the escape hatch for applications that have no network interface at all, or for checks that require inspecting internal state that an HTTP endpoint does not expose. Be careful with `exec` probes — they spin up a new process inside the container on every check, which has non-trivial overhead at high frequency.

```yaml
livenessProbe:
  tcpSocket:
    port: 5432
  periodSeconds: 10

readinessProbe:
  exec:
    command: ["cat", "/tmp/healthy"]
  periodSeconds: 5
```

### Key parameters (the same set applies to all three probe types)

- **`initialDelaySeconds`**: how long the kubelet waits after the container starts before running the first probe. For liveness and readiness, this used to be the only tool for handling slow boots. Now startup probes are the cleaner solution, but initialDelaySeconds still exists and still matters.
- **`periodSeconds`**: how often the kubelet runs the probe. Default is 10 seconds.
- **`timeoutSeconds`**: how long the kubelet waits for a response before counting the attempt as a failure. Default is 1 second. This default is dangerously short for any probe that does real work.
- **`failureThreshold`**: how many consecutive failures before the probe is considered definitively failed and action is taken. Default is 3.
- **`successThreshold`**: how many consecutive successes are required to flip a failed probe back to passing. For liveness and startup this must be 1 (it would not make sense otherwise). For readiness you can set it higher if you want to require that an app sustain health for multiple periods before re-entering rotation.

These five parameters let you tune the speed-versus-stability tradeoff for each probe independently.

### Liveness probe: the restart trigger

When a liveness probe fails `failureThreshold` consecutive times, the kubelet kills the container and restarts it. This is identical to what happens when a container exits on its own — the kubelet applies the Pod's `restartPolicy` (which for a Deployment is always `Always`). The container gets a fresh start.

Liveness probes are for **genuine wedge states**: a deadlock in a goroutine, a thread pool that has filled and stopped draining, an infinite loop that is spinning but not making progress, an OOM situation that the runtime is handling internally by refusing to allocate but not crashing. In all these cases, the container is technically running but is no longer doing useful work and will not recover without a restart.

Liveness probes are explicitly **not** for slowness, high load, or dependency failures. If your app is slow because traffic spiked, killing and restarting it makes the situation worse — now you have a cold-start app under load. If your database is down and your app correctly reports unhealthy because of it, having liveness kill and restart every replica in response will take down your entire fleet. Liveness must probe the app itself, not its dependencies.

What a good liveness endpoint does: checks that the application's internal event loop, request-handling threads, or goroutines are alive and can respond. The check should be near-zero cost and should not touch any external system. A handler that simply returns 200 from within your normal request path is often sufficient, because getting that response proves the runtime is running and the web framework is dispatching.

### Readiness probe: the traffic gate

When a readiness probe fails `failureThreshold` consecutive times, the kubelet signals the control plane that this Pod is not ready. The Endpoints controller (part of the controller-manager) removes this Pod's IP from the `Endpoints` and `EndpointSlice` objects for every Service that selects this Pod. Traffic stops flowing to it. Critically, the container is not killed. It keeps running. If it later passes the readiness probe, the Pod's IP is added back to the endpoints and traffic resumes.

This is a fundamentally different contract from liveness. Readiness says: "This Pod exists, it's alive, but right now it cannot or should not take traffic." The right reasons for this are:

- **Warming up**: the app is loading a cache on startup, and until that cache is warm, responses will be unacceptably slow.
- **Dependency unavailability**: the app correctly refuses to serve when its database connection is unhealthy. Readiness failure routes traffic to other replicas that do have healthy connections, rather than letting every request hit a Pod that will immediately error.
- **Voluntary shedding**: a graceful shutdown sequence can fail readiness first, draining in-flight requests before the container exits, giving SIGTERM a clean slate. (This pairs with `preStop` hooks and `terminationGracePeriodSeconds`.)
- **Transient overload**: an app that can detect it is backlogged or at queue capacity can fail readiness briefly while it drains, preventing new work from piling on.

The connection between readiness and Service endpoints is the conceptual heart of this entire lesson. The Service does not load-balance across all Pods that match its selector. It load-balances across all **ready** Pods that match its selector. If a Pod is running but failing readiness, it is invisible to the Service. This is the mechanism that makes rolling updates safe — new Pods must pass readiness before traffic shifts to them — and we will revisit that in rung 7.

### Startup probe: the boot grace period

Startup probes solve a problem that initialDelaySeconds only partially addresses. Consider an application with a variable boot time — it might take ten seconds, or it might take ninety seconds depending on database schema migration, cache warm-up, or JVM class loading. With only `initialDelaySeconds`, you have to set the delay long enough for the worst-case boot, which means fast-booting instances also wait that long before receiving any traffic. Worse, if boot time exceeds `initialDelaySeconds`, liveness probes start firing while the app is still legitimately starting up, and can kill it before it ever becomes healthy.

The startup probe holds off both the liveness and readiness probes until it passes. While a startup probe is configured, neither liveness nor readiness is evaluated. Only after the startup probe succeeds does the kubelet start running liveness and readiness probes.

The startup probe has its own `failureThreshold` and `periodSeconds`. The effective maximum boot time you are granting is `failureThreshold × periodSeconds`. A common pattern is to set `periodSeconds: 10` and `failureThreshold: 30`, which gives the app up to 300 seconds (five minutes) to finish booting. If boot is not complete within that window, the startup probe gives up, the container is killed, and the restart cycle begins. After successful startup, the startup probe stops running entirely — it is a one-shot gate, not an ongoing check.

The startup probe typically hits the same endpoint as liveness, since "the app can respond to a health check" is a reasonable definition of "done booting." But it can also be a cheaper or different check if your app has a more explicit ready-to-start signal.

```mermaid
stateDiagram-v2
    [*] --> Booting
    Booting --> Booting: startup probe still failing
    Booting --> Live: startup probe passes
    Live --> Live: liveness and readiness both passing
    Live --> NotReady: readiness probe fails
    NotReady --> Live: readiness probe passes again
    Live --> Booting: liveness probe fails, container restarts
```

*The startup probe gates liveness and readiness until boot completes; a liveness failure restarts the container and re-triggers the startup gate.*

### The readiness-to-endpoints link in depth

It is worth spelling out exactly what happens at the infrastructure level when a Pod's readiness state changes, because understanding this chain makes the behavior predictable rather than magical.

When the kubelet marks a Pod as not ready, the API server updates the Pod object's status. The Endpoints controller watches Pod objects and the Service objects whose selectors match them. When it sees a Pod's readiness change, it recomputes the `Endpoints` object for each matching Service, removing the Pod's IP from the ready addresses and adding it to `notReadyAddresses`. kube-proxy on every node watches Endpoints objects and reprograms its routing rules (iptables or IPVS) to exclude the not-ready Pod. From that point forward, no new requests are routed to that Pod by any Service-mediated path.

This propagation is not instantaneous — it involves the kubelet, the API server, the Endpoints controller, and kube-proxy, each running at their own sync frequencies. In a healthy cluster the propagation latency is typically under a second or two, but under heavy load it can be longer. This is why graceful shutdown sequences add a brief sleep or `preStop` hook before closing the server: there is a window between when a Pod starts shutting down and when all kube-proxy instances have stopped routing traffic to it.

When the Pod's readiness probe starts passing again, the reverse happens: the Endpoints controller adds the Pod back to ready addresses, kube-proxy updates routing rules, and traffic flows again.

### Probing the right thing: shallow vs. deep checks

A probe endpoint can be shallow or deep. A shallow check returns 200 if the HTTP server is up and the event loop is alive. A deep check queries a database, checks a cache connection, performs a sample computation, and returns 200 only if everything in the dependency chain is healthy.

The right depth depends on which probe you are designing:

**Liveness should be shallow.** It should verify that the application process is alive and responsive, nothing more. If you make liveness deep and your database goes down, every replica fails its liveness probe simultaneously, they all get restarted simultaneously, and you now have zero capacity. The database coming back up does not help if all your app instances are in the middle of a restart cycle with exponential backoff. Cascading liveness failure from a dependency outage is one of the most destructive failure modes in Kubernetes operations.

**Readiness can be moderate.** Checking that a database connection is healthy in the readiness probe is reasonable — if the app cannot reach the database, it cannot serve requests, so it should come out of rotation. But be thoughtful: if the database is completely down, all replicas will fail readiness at once, and all traffic to the Service will fail with "no endpoints" errors. That might be correct behavior — there is nothing to route to — but it is different from having some traffic succeed on replicas that might have a stale read replica available, for instance. The right answer depends on your app's actual behavior under dependency failure.

**Startup can be the same as liveness.** It just needs to know "is the app done booting." Use the same endpoint as liveness unless you have a specific boot-complete signal.

### Spectrums, not binaries

Probe configuration exists on several spectrums and the right settings depend on your application's actual behavior.

**Response time vs. detection speed**: a very short `timeoutSeconds` catches a frozen app faster, but a legitimate slow response (a GC pause, a large request) can trigger a false failure. Set `timeoutSeconds` to be comfortably above your application's P99 response time for the health endpoint, with some headroom.

**Recovery time vs. false-positive rate**: a low `failureThreshold` means the probe acts on fewer consecutive failures, catching problems faster but also reacting to transient blips. A high `failureThreshold` reduces noise but leaves a wedged app in rotation longer.

**Traffic cutover speed**: a low `successThreshold` on readiness means a Pod re-enters rotation after just one passing check. A higher value requires sustained health before traffic returns. For readiness after a restart, requiring two or three consecutive successes can prevent a flapping Pod from bouncing in and out of the endpoint list.

---

## The workflow (copy this)

### Step 1: Add a health endpoint to your application

Before writing probe YAML, your application needs to expose a health endpoint. For a simple HTTP service, add a route at `/healthz` (or `/health`, `/ping` — the name is arbitrary) that returns HTTP 200 with a minimal body. Keep it cheap: no database queries, no external calls. This is your liveness and startup target.

Optionally add a `/readyz` (or `/ready`) endpoint that can return 200 or 503 depending on whether the application is ready to serve. This can check a warmed cache flag, a database connection status, or whatever readiness means for your app.

### Step 2: Write the probe configuration

Add all three probe sections to the container spec in your Deployment:

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 15
  timeoutSeconds: 3
  failureThreshold: 3
  successThreshold: 1

readinessProbe:
  httpGet:
    path: /readyz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
  successThreshold: 1

startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 10
  failureThreshold: 30
  timeoutSeconds: 3
```

The startup probe allows up to 300 seconds (30 × 10) for boot. Once it passes, liveness and readiness take over.

### Step 3: Apply and observe normal behavior

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/my-app
kubectl get pods
```

Once the Pods are Running and Ready, inspect their state:

```bash
kubectl describe pod <pod-name>
```

Look at the `Conditions` section. You want to see:

```
Conditions:
  Type              Status
  Initialized       True
  Ready             True
  ContainersReady   True
  PodScheduled      True
```

`Ready: True` means the readiness probe passed and this Pod is in the Service endpoints.

Also check that the Service endpoints include your Pod's IP:

```bash
kubectl get endpoints my-app-service
```

You should see your Pod IPs listed.

### Step 4: Sabotage liveness — observe the restart loop

Make your `/healthz` endpoint return 500 (or simulate this by deploying a version with a deliberately broken health handler). Wait for the probe to fire.

Watch what happens:

```bash
kubectl get pods -w
```

After `failureThreshold` consecutive failures (3 × 15 seconds = 45 seconds with the config above), you will see the restart count climb:

```
NAME                      READY   STATUS    RESTARTS   AGE
my-app-6d9f8b7c-xq2p4    1/1     Running   0          2m
my-app-6d9f8b7c-xq2p4    1/1     Running   1          3m
my-app-6d9f8b7c-xq2p4    0/1     CrashLoopBackOff   1   3m
```

If the container keeps failing its liveness probe immediately after restart, Kubernetes applies exponential backoff: 10 seconds, 20 seconds, 40 seconds, and so on up to a cap of 5 minutes. The status will show `CrashLoopBackOff`. The Pod is not being deleted and rescheduled — it is being restarted in place, on the same node.

Check the logs:

```bash
kubectl logs <pod-name> --previous
```

`--previous` shows logs from the container that was just killed, not the current instance.

Restore the health endpoint. After `successThreshold` passing checks (1 by default), the liveness probe resets and restarts stop.

### Step 5: Sabotage readiness — observe the endpoint drop

Now make your `/readyz` endpoint return 503 while keeping `/healthz` returning 200. This simulates an app that is alive but not ready — perhaps waiting for a dependency.

Watch the Pod status:

```bash
kubectl get pods -w
```

You will see `READY` drop from `1/1` to `0/1`:

```
NAME                      READY   STATUS    RESTARTS   AGE
my-app-6d9f8b7c-xq2p4    1/1     Running   0          5m
my-app-6d9f8b7c-xq2p4    0/1     Running   0          5m
```

The Pod is still running — `STATUS` is `Running`, not `CrashLoopBackOff` — but `READY` is now `0/1`. Now check the endpoints:

```bash
kubectl get endpoints my-app-service
```

The Pod's IP is gone. The Service has no endpoints (or fewer endpoints if you have multiple replicas). Any request to the Service that would have landed on this Pod is now routed to other ready replicas, or returns a "connection refused" if this was the only replica.

Crucially, the restart count is still 0. Readiness failure does not restart the container.

Restore the readiness endpoint. After the probe passes, the Pod's IP returns to the endpoints list and traffic resumes.

### Step 6: Write your explanation card

After observing both failure modes, write down in plain language what each probe does in your specific app. This becomes your team's reference. A template is in the next section.

---

## Produce the artifact

### Part A: The fully annotated probe spec

```yaml
# deployment.yaml (container spec section)
containers:
  - name: my-app
    image: my-app:1.0.0
    ports:
      - containerPort: 8080

    # STARTUP PROBE
    # Purpose: give the app time to finish booting before liveness/readiness run.
    # Mechanism: same /healthz endpoint as liveness.
    # Max boot time: 30 attempts × 10 seconds = 300 seconds.
    # Action on failure: container is killed and restarted.
    startupProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
      failureThreshold: 30
      timeoutSeconds: 3

    # LIVENESS PROBE
    # Purpose: detect a wedged/deadlocked container and restart it.
    # Mechanism: /healthz — checks only that the app's own event loop is alive.
    #            Does NOT check database or downstream services.
    # Action on failure: container is killed and restarted (restarts counter increments).
    # Tuning: timeoutSeconds must exceed your P99 health-check response time.
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 15
      timeoutSeconds: 3
      failureThreshold: 3
      successThreshold: 1

    # READINESS PROBE
    # Purpose: gate traffic. Remove Pod from Service endpoints when it cannot serve.
    # Mechanism: /readyz — checks database connection and cache warmth.
    #            It is OK for readiness to check dependencies liveness cannot.
    # Action on failure: Pod removed from Service endpoints. Container NOT restarted.
    # Action on success: Pod re-enters Service endpoints.
    # Tuning: successThreshold >= 2 prevents a flapping Pod bouncing in and out.
    readinessProbe:
      httpGet:
        path: /readyz
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 10
      timeoutSeconds: 3
      failureThreshold: 3
      successThreshold: 2
```

### Part B: The probe reference card

Fill in this table for your app. One row per probe, completed with your app's specifics.

```
+-------------+------------------+--------------------+------------------------+
| Probe       | Endpoint/command | What it checks     | Failure action         |
+-------------+------------------+--------------------+------------------------+
| Startup     | GET /healthz     | App can respond    | Kill + restart         |
|             |                  | (boot complete)    | (up to 300s window)    |
+-------------+------------------+--------------------+------------------------+
| Liveness    | GET /healthz     | Event loop alive,  | Kill + restart         |
|             |                  | NOT dependencies   | (CrashLoopBackOff      |
|             |                  |                    | if persistent)         |
+-------------+------------------+--------------------+------------------------+
| Readiness   | GET /readyz      | DB conn healthy,   | Remove from Service    |
|             |                  | cache warmed,      | endpoints. No restart. |
|             |                  | ready to serve     |                        |
+-------------+------------------+--------------------+------------------------+

Liveness failure tells me: the app is wedged and needs a fresh start.
Readiness failure tells me: the app is alive but cannot take traffic right now.
Startup failure tells me: the app took longer than expected to boot.

Max boot time granted: _____ seconds (failureThreshold × periodSeconds)
Liveness check P99 target: _____ ms — timeoutSeconds set to: _____
Readiness check P99 target: _____ ms — timeoutSeconds set to: _____
```

### Part C: The sabotage log

Document what you observed during steps 4 and 5:

```
LIVENESS SABOTAGE OBSERVATION
-------------------------------
Probe config: failureThreshold=3, periodSeconds=15
Time from sabotage to first restart: ~45 seconds
kubectl get pods output: (paste here)
RESTARTS column after 3 minutes: (paste here)
Status when restart loop persisted: CrashLoopBackOff
kubectl logs --previous showed: (paste here)
Conclusion: liveness failure caused restart; did NOT remove from endpoints first.

READINESS SABOTAGE OBSERVATION
--------------------------------
Probe config: failureThreshold=3, periodSeconds=10
Time from sabotage to endpoint removal: ~30 seconds
kubectl get pods READY column: dropped from 1/1 to 0/1
RESTARTS column: unchanged (no restart occurred)
kubectl get endpoints output after failure: (paste here)
Conclusion: readiness failure removed Pod from endpoints; container stayed running.
```

---

## Pitfalls

**Pitfall 1: Liveness probing a downstream dependency**

The tell: your app's liveness endpoint queries a database or calls a downstream microservice. When that service goes down, all your replicas fail liveness simultaneously and enter restart loops. The downstream service may have had a transient blip, but by the time it recovers, all your app instances are mid-restart with exponential backoff, producing several minutes of total outage from a ten-second downstream hiccup.

Fix: liveness must only check the app's own process health — internal event loop, goroutine health, thread pool status. If it calls anything external, remove that call. Move dependency checks to readiness.

**Pitfall 2: No readiness probe**

The tell: you have no readiness probe configured (or you are relying only on liveness). During a rolling update, new Pods enter the Service endpoints as soon as they are Running, regardless of whether they have finished booting or warming up. Users hit Pods that are still loading their caches or establishing connection pools and get intermittent errors. Rollouts appear to succeed but requests fail.

Fix: always add a readiness probe to every Deployment that fronts traffic. If your app boots in under two seconds and has no dependencies to check, the liveness endpoint is sufficient as the readiness target too — but configure it explicitly.

**Pitfall 3: Identical liveness and readiness endpoints, different intended semantics**

The tell: both probes hit `/healthz` and that endpoint checks database connectivity. You intended readiness to gate on the database but liveness to only check the process. Because they share the same endpoint, a database outage now triggers both probes. The readiness failure correctly removes the Pod from endpoints, but the liveness failure then restarts it too — your now-healthy-but-db-disconnected Pod is constantly restarting.

Fix: use separate endpoints with different semantics, or use the same endpoint with a clear understanding that you are intentionally coupling liveness to the dependency (which is usually wrong).

**Pitfall 4: timeoutSeconds shorter than your P99 health-check response time**

The tell: probes intermittently fail in production even though the app is healthy. `kubectl describe pod` shows probe failures with "context deadline exceeded" or "timeout." The restart count climbs slowly over days, or Pods flicker in and out of the endpoints list. Load testing never catches it because the health endpoint is fast under low load.

Fix: measure your health endpoint's response time under the load profile it will see in production. Under GC pressure or high CPU contention, even a trivial handler can take hundreds of milliseconds. Set `timeoutSeconds` to at least double your measured P99. The default of 1 second is almost always too short for any non-trivial application under production load.

**Pitfall 5: Using liveness to paper over a crash instead of fixing it**

The tell: your app crashes when a certain condition is met — a nil pointer, an uncaught exception, a resource exhaustion. Rather than fixing the crash, someone adds a liveness probe configured to detect it and restart quickly. The app enters a restart loop and is "self-healing," but it is also burning CPU on constant restarts, losing in-flight requests on each crash, and producing a stream of alerts. The root cause is never addressed.

Fix: CrashLoopBackOff is a symptom, not a feature. Liveness probes are for wedge states where the container is running but frozen. For containers that crash on their own, the correct fix is to find and fix the bug. Restarting a crashing app is correct behavior for fault tolerance, but it does not substitute for diagnosis.

**Pitfall 6: Forgetting the startup probe for slow-booting applications**

The tell: your application takes sixty seconds to boot (schema migrations, cache warm, JVM class loading). You set `initialDelaySeconds: 60` on liveness. One day a deploy takes ninety seconds and the kubelet kills the container at second sixty-one, mid-boot. You get a CrashLoopBackOff that is very hard to debug because the logs end abruptly. Alternatively, initialDelaySeconds is set to ninety seconds defensively, and fast boots waste a minute and a half before becoming ready.

Fix: use a startup probe with `failureThreshold × periodSeconds` set to your worst-case boot time. Remove the large `initialDelaySeconds` from liveness and readiness, or set it small (5–10 seconds). The startup probe adapts to actual boot time dynamically; `initialDelaySeconds` is a fixed guess.

---

## Terms used

- **Probe** — A configurable health check (liveness, readiness, or startup) performed by the kubelet via HTTP, TCP, or command execution on a schedule defined by periodSeconds, timeoutSeconds, failureThreshold, and successThreshold.

- **Liveness probe** — A health check that, on repeated failure, causes the kubelet to restart a wedged container. Designed to detect deadlocks and frozen processes, not dependency outages.

- **Readiness probe** — A health check that, on failure, removes a Pod from its Services' endpoint lists without restarting it, gating traffic until the Pod is ready to serve.

- **Startup probe** — A health check that delays liveness and readiness probes until a slow-booting application has finished initializing, preventing premature restarts during the boot window.

- **kubelet** — The node agent that enacts desired state by talking to the container runtime, starting containers, and running probes. The kubelet is the direct executor of all three probe types.

- **httpGet** — A probe mechanism that sends an HTTP GET request; a 2xx/3xx response is a pass, a 4xx/5xx or connection failure is a fail.

- **tcpSocket** — A probe mechanism that opens a TCP connection to a port; a successful connection is a pass.

- **exec** — A probe mechanism that runs a command inside the container; exit code 0 is a pass, any other exit code is a fail.

- **initialDelaySeconds** — How long the kubelet waits after container start before running the first probe of a given type.

- **periodSeconds** — How often the kubelet runs a probe; default 10 seconds.

- **timeoutSeconds** — How long the kubelet waits for a probe response before counting the attempt as a failure; default 1 second.

- **failureThreshold** — How many consecutive probe failures are required before the kubelet takes action (restart for liveness/startup, endpoint removal for readiness); default 3.

- **successThreshold** — How many consecutive probe successes are required to reset a failed probe back to passing; default 1; must be 1 for liveness and startup.

- **CrashLoopBackOff** — A Pod status indicating a container keeps crashing on start (or failing its liveness probe repeatedly), so the kubelet restarts it with increasing backoff delays.

- **Endpoints / EndpointSlices** — The continuously updated list of healthy Pod addresses backing a Service, derived from the Service's label selector and gated by readiness. When readiness fails, the Pod IP is removed from this list.

- **Self-healing** — The cluster's automatic replacement or restart of failed Pods and rescheduling around dead nodes to maintain declared desired state; probes are what make self-healing intelligent rather than just crash-responsive.

- **Service** — An object providing a stable virtual IP and DNS name in front of a set of Pods, tracking healthy (ready) backends by selector and load-balancing across them.

- **kube-proxy** — The node component that programs Service routing so Service virtual IPs reach backing Pods; it watches Endpoints objects and updates routing rules when readiness changes.

- **preStop hook** — A container lifecycle hook that runs before SIGTERM during termination, used to drain connections gracefully; pairs with readiness failure for zero-downtime shutdown.

- **terminationGracePeriodSeconds** — The window between SIGTERM and SIGKILL during Pod termination, allowing the app to drain in-flight work.

---

## Going deeper

### Read

The Kubernetes documentation on "Configure Liveness, Readiness and Startup Probes" walks through the official field reference for all three probe types and is worth reading alongside this lesson to cross-check parameter names and defaults. Search the official docs at kubernetes.io for "configure probes."

The documentation on "Pod Lifecycle" explains Pod phases, container states, and how readiness conditions compose into the Pod `Ready` condition, which is the thing rolling updates actually gate on.

### Practice

1. Try a `tcpSocket` probe on a database sidecar or a service that does not speak HTTP. Observe that `kubectl describe pod` reports the probe results the same way regardless of mechanism.

2. Try setting `successThreshold: 3` on your readiness probe, then trigger a brief readiness failure and restore health. Observe that the Pod takes three consecutive passing checks before re-entering the endpoint list. Measure the time this adds to recovery. Decide whether the protection against flapping is worth it for your app.

3. Simulate a slow boot by adding a `sleep 60` at the start of your entrypoint (in a test environment). Try the deployment with no startup probe and watch the liveness probe kill it mid-boot. Then add the startup probe and watch it boot cleanly.

4. Read `kubectl describe pod` output carefully while probes are failing. Notice the `Events` section at the bottom shows the exact probe failure message and timestamp. This is your primary debugging surface for probe issues in production.

### Bridge to rung 7

Rung 7 covers rolling updates and rollbacks. The readiness probe is the linchpin of a safe rolling update: Kubernetes will not remove an old Pod or mark a new one as fully deployed until the new Pod's readiness probe passes. If your new version is broken and fails readiness, the rollout stalls — it does not proceed to replace more old Pods. This is why configuring readiness correctly is not just about individual Pod health; it is the mechanism that prevents a bad deploy from taking down your entire fleet in one shot. Everything you learned about readiness-to-endpoint linkage in this lesson is exactly what rung 7 relies on.
