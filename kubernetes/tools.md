---
title: "Kubernetes — Container Orchestration: Tools"
tags: [kubernetes, k8s, containers, orchestration, devops, study-guide, tools]
---

# Kubernetes: Tools

> The staff engineer's instrument panel for reading a cluster as a running system — what each instrument answers, the one power move that separates the operator from the tutorial-follower, and the blind spot that will lie to you if you trust it alone.

A cluster is a distributed control loop you cannot see directly. Every tool below is a different lens onto the same underlying truth — the API server's view of desired versus actual state — and the skill is knowing which lens shows the fault and which lens is quietly hiding it. None of these is exotic; the difference between a junior and a staff operator is not the tools they own but the order they reach for them and the moment they stop trusting one.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `kubectl get` (`-o wide`, `-o yaml`) | What objects exist and what phase are they in right now? | First glance at any incident; scanning a namespace for anything not `Running`/`Ready` |
| `kubectl describe` | Why is this one object in the state it's in? | A Pod is `Pending`, `CrashLoopBackOff`, or stuck — you need its events and conditions |
| `kubectl get events` | What did the cluster *do* recently, in time order? | Something changed and you need the sequence; correlating a failure to a scheduling or probe event |
| `kubectl logs` (`--previous`, `-f`) | What did the application itself say? | The container is crashing or misbehaving and you need its own words, including the dead prior instance |
| `kubectl exec` | What is true *inside* a running container right now? | DNS, filesystem, env vars, or reachability need to be tested from the app's actual vantage point |
| `kubectl rollout` | Is this deploy progressing, stuck, or worth undoing? | Mid-deploy, or a deploy that "finished" but the service got worse |
| `kubectl top` (metrics-server) | What is actually consuming CPU/memory? | Throttling, OOMKills, autoscaler misbehavior — you need live resource numbers |
| `kubectl auth can-i` | Can this subject actually do this action? | Debugging RBAC denials, or proving least-privilege before you ship it |
| `kubectl get endpoints` / EndpointSlices | Which Pods is this Service *actually* sending traffic to? | A Service exists but requests fail or go nowhere; readiness suspected |
| `kubectl debug` (ephemeral containers) | What's wrong in a container with no shell/tools? | A distroless or crash-looping Pod you cannot `exec` into normally |
| `kubectl diff` / `--dry-run=server` | What would this apply actually change? | Before touching prod; catching a mutation you didn't intend |

---

## Core tools, deeply

### `kubectl get` — the situational-awareness sweep

**What it is.** The read of the API server's object list: names, phases, ages, restart counts, ready-ratios.

**How a staff engineer actually uses it.** Not `kubectl get pods` one namespace at a time — you sweep. You scan restart counts and `AGE` columns together, because a Pod with 40 restarts and an age of six minutes is a fast crash loop, while 40 restarts over nine days is a slow memory leak, and those are two completely different investigations. You reach past the default columns with `-o wide` to see which *node* each Pod is on, because "all the broken Pods are on one node" is a diagnosis that never shows up in the default view. When you want the whole truth of an object you pull `-o yaml` and read the `status` block, not just the `spec`.

**Power move.** Run `get` with `--watch` on the relevant objects in one pane while you make a change in another. You stop guessing whether reconciliation happened and start *watching* the control loop move — Pods going `Pending` → `ContainerCreating` → `Running`, or stalling and telling you exactly where.

**Blind spot.** `get` shows you the current snapshot and almost nothing about *why*. A Pod sitting in `Pending` looks identical whether it's unschedulable forever or about to schedule in two seconds. `get` never explains causes — the moment you ask "why," you've outgrown it and need `describe` or `events`.

### `kubectl describe` — the single-object autopsy

**What it is.** A human-formatted dossier on one object: its spec highlights, its live conditions, and — the part that matters — the recent events the cluster recorded *about that object*.

**How a staff engineer actually uses it.** You scroll straight to the `Events:` section at the bottom first. That's where `FailedScheduling`, `Unhealthy` (a failing probe), `BackOff`, `FailedMount`, and image-pull errors live, in plain language with reasons. For a `Pending` Pod, describe tells you whether it's insufficient CPU/memory, an untolerated taint, or an unbindable volume — the three usual suspects — without you guessing. For a `CrashLoopBackOff`, describe shows the last state, exit code, and reason (was it `OOMKilled` at 137, or an app-level non-zero exit?).

**Power move.** `kubectl describe node <node>` when you suspect the *node*, not the Pod. It shows allocatable vs. allocated resources, active taints, memory/disk/PID pressure conditions, and which Pods it's carrying — this is how you catch a node that's quietly refusing new Pods because it's out of allocatable memory even though it looks healthy in `get nodes`.

**Blind spot.** Events are retained for roughly an hour by default and then garbage-collected. Describe an object more than an hour after the interesting thing happened and the `Events:` section is empty and useless — the failure is invisible even though the object is still broken. For anything past that window you need real logs or a persisted event store.

### `kubectl get events` — the cluster's flight recorder

**What it is.** The stream of things the control plane and kubelets *did*, across objects, that `describe` only shows you one object's slice of.

**How a staff engineer actually uses it.** You sort it by time (`--sort-by=.lastTimestamp` or by creation timestamp) because the default ordering is not chronological and will mislead you. Cross-object is the whole point: when three Services degrade at once, per-object `describe` makes it look like three unrelated bugs, but the sorted event stream reveals the single node-pressure or scheduling storm underneath. You filter to a namespace or a field selector to cut the noise.

**Power move.** Watch events live (`--watch`) during a deploy or a node drain. You see readiness gates flip, evictions fire, and rescheduling happen in real time — the difference between "the rollout is stuck" and "the rollout is fine, one Pod is slow to pass readiness" becomes obvious instead of a guess.

**Blind spot.** Same one-hour retention as describe's events, plus events can be dropped under load — a burst of activity can lose exactly the event you needed. Events are a hint, not an audit log. Never conclude "it didn't happen" from an absent event.

### `kubectl logs` — the application's own testimony

**What it is.** Stdout/stderr from a container. The app's own account of what it was doing.

**How a staff engineer actually uses it.** The reflex that marks experience is `--previous`. In a crash loop the *current* container is fresh and boring; the crash happened in the instance that already died, and `--previous` is the only way to read its dying words. You use `-f` to follow live during a reproduction, `--since` to scope to the incident window, and on a multi-container Pod you always name the container (`-c`) rather than trusting the default — the sidecar's logs and the app's logs are different stories.

**Power move.** When many Pods back one Deployment, tail them together by label selector (`kubectl logs -l app=<name> --prefix`) so you read the fleet's behavior as one stream and catch the *one* replica that's misbehaving instead of eyeballing them one at a time.

**Blind spot.** Logs only exist while the Pod's log files do. Once a Pod is deleted — including by the very controller that replaced it during a rollout — its logs are gone unless you shipped them off-box. `--previous` gets you one generation back and no further. If the app logs nothing on the failure path, `logs` is silent even though the app is the culprit. This is exactly why the "setup that pays rent" section exists.

### `kubectl exec` — standing inside the container

**What it is.** A command (usually a shell) run inside a live container, in its exact network namespace, filesystem, and environment.

**How a staff engineer actually uses it.** You use it to answer questions that only make sense from *inside*: can this Pod resolve its database's Service DNS name? Can it actually open a TCP connection to that endpoint, or is a NetworkPolicy silently dropping it? Are the env vars and mounted Secret files what you think they are, or did the ConfigMap key name not match? Exec turns "the config looks right in the YAML" into "the config is right where the process reads it."

**Power move.** Exec into the app's *own* container to test reachability rather than spinning up a fresh debug Pod, because the app's Pod has the real ServiceAccount, the real NetworkPolicy scope, and the real DNS search path. A connection that works from a random debug Pod but fails from the app Pod is a policy/identity bug you'd never see from the wrong vantage point.

**Blind spot.** Exec needs a shell and tools in the image. Modern hardened images (distroless, scratch) have neither, and a crash-looping container has no running process to exec into at all. In both cases exec is simply unavailable — that's the gap `kubectl debug` fills.

### `kubectl rollout` — the deploy's control surface

**What it is.** Status, history, pause/resume, and undo for a Deployment's progressive rollout.

**How a staff engineer actually uses it.** `rollout status` is your gate — it blocks until the new revision is fully ready or reports that it's stuck, so you know whether a deploy actually landed instead of assuming. When a deploy goes bad, `rollout undo` returns to the previous revision in one move, and staff-level instinct is to *undo first and diagnose after* when users are hurting (see the debugging guide's stop-debugging section). `rollout history` and pause/resume let you stage a canary-like hold.

**Power move.** `rollout pause` before you start, apply your change, watch one new Pod come up healthy, *then* `rollout resume`. You've turned an all-at-once deploy into a manual canary using nothing but the built-in tool — a broken image reveals itself on Pod one instead of on the whole fleet.

**Blind spot.** Rollback restores the *Pod template* (image, env, resources). It does not roll back anything the old version did to the outside world — database migrations, mutated external state, drained queues. "Undo" on a Deployment is not "undo" on your system. And its revision history is capped (`revisionHistoryLimit`), so an old revision you wanted may already be pruned.

### `kubectl top` — live resource truth

**What it is.** Real-time CPU and memory usage per Pod or node, served by metrics-server.

**How a staff engineer actually uses it.** You reach for it whenever the story involves throttling, OOMKills, or an autoscaler that's behaving strangely. `top pod` against the container's configured requests/limits tells you whether an app is pinned at its CPU limit (and therefore throttled, and therefore slow-but-not-crashing) or creeping toward its memory limit (and therefore about to be OOMKilled). It's how you tell "the app is slow because it's CPU-starved" from "the app is slow because of a bug."

**Power move.** Read `top` numbers *next to* the requests/limits from the manifest, not in isolation. Usage of 300m means nothing until you know the limit is 350m (throttling imminent) versus 2000m (plenty of headroom, look elsewhere).

**Blind spot.** It requires metrics-server installed and healthy, it's a coarse ~15-second-resolution snapshot, and it will completely miss a sub-second spike that's enough to trip a limit or an OOMKill. A clean `top` does not prove there was no spike. For that you need real time-series metrics.

### `kubectl auth can-i` — the RBAC oracle

**What it is.** A direct yes/no on whether a subject may perform a verb on a resource.

**How a staff engineer actually uses it.** Two ways. Reactively, to diagnose a "forbidden" error by asking the API server exactly what a ServiceAccount can and can't do. Proactively — the staff move — to *verify* least privilege before shipping: impersonate the ServiceAccount (`--as=system:serviceaccount:<ns>:<sa>`) and confirm it can do the one thing it needs and is denied everything else. You prove the boundary instead of hoping.

**Power move.** `kubectl auth can-i --list --as=...` dumps the full effective permission set of a subject in one call, collapsing a tangle of Roles, ClusterRoles, and Bindings into the actual answer — the fastest way to catch an over-broad grant hiding in an inherited ClusterRole.

**Blind spot.** It only answers RBAC. A request can pass RBAC and still be rejected by an admission controller (Pod Security, a policy engine, a validating webhook) or blocked at the network layer. `can-i` says "you're allowed" while the action still fails downstream for a reason it can't see.

---

## Choosing under pressure

The domain has a handful of recurring shapes. Match the shape, reach for the right first instrument, and you skip the flailing.

- **A Pod won't run (`Pending`, `CrashLoopBackOff`, `ImagePullBackOff`).** `describe` the Pod first — its events name the cause directly (unschedulable, bad image, failing probe). Only for `CrashLoopBackOff` do you then go to `logs --previous`, because there the app died and describe just tells you it keeps dying, not why.
- **The Service is up but requests fail or hang.** Skip the Pods and check `get endpoints` (or EndpointSlices) for that Service first. An empty endpoint list means no Pod is *ready* — the selector doesn't match, or readiness is failing — and that's a completely different fix than a networking problem. Only if endpoints are correctly populated do you move to `exec`-testing DNS and connectivity.
- **A deploy made things worse.** `rollout status` to confirm what state the rollout is actually in, then — if users are impacted — `rollout undo` before you root-cause. Stabilize, then investigate on the restored version.
- **Something degraded and nothing was obviously deployed.** Sorted `get events` across the namespace first, to find the cluster-side action (an eviction, a node going NotReady, a scale event) that a per-object view fragments into noise. Then `describe node` if the events point at node pressure.

---

## Setup that pays rent

The staff move is refusing to let the incident be the first time you wish you had an instrument. Everything here is configured *before* you need it, because the failures above are exactly the ones that erase their own evidence.

- **Ship logs off the node before you need `--previous`.** Container logs die with the Pod, and a rollout deletes the very Pod that failed. A cluster-level log pipeline (a node-level collector shipping to a searchable store) is the single highest-leverage investment — it turns "the evidence is gone" into "search the incident window." Without it, half the tools above are racing a garbage collector.
- **Install metrics-server and real time-series metrics up front.** `kubectl top` and every HorizontalPodAutoscaler depend on metrics-server even existing; CPU-based autoscaling silently does nothing without it. And because `top` misses sub-second spikes, a proper metrics stack scraping resource usage over time is what actually explains an OOMKill or a throttling event after the fact.
- **Make Pods self-report health honestly, in advance.** Liveness, readiness, and startup probes are not just self-healing — they're your primary diagnostic signal. A Pod with a correct readiness probe *tells you* via endpoints and events when it can't serve; a Pod without one fails silently and hands you an unsolvable intermittent-error mystery. Getting probes right (see [L06](./lessons/L06-health-probes-and-self-healing.md)) is instrumenting the cluster to explain itself.
- **Set resource requests and limits deliberately, everywhere.** They're not only about scheduling — they're the reference line that makes `kubectl top` interpretable and the input that decides QoS class and eviction order. A Pod with no requests/limits is a Pod whose resource behavior you cannot reason about during an incident.
- **Persist events, or accept a one-hour memory.** Events garbage-collect in about an hour. If your incidents routinely get investigated later than that, forward events into your metrics/logging backend so the flight recorder outlives the flight.
- **Pre-stage least-privilege access and verify it with `auth can-i`.** RBAC configured under incident pressure is RBAC configured wrong — either too broad (a security hole) or too narrow (you can't act). Define ServiceAccount and human roles ahead of time and prove them with `auth can-i --list` while it's calm.

---

## See also

- [Debugging at Staff Level](./debug.md) — how to actually use these instruments when it's on fire
- [Concepts ladder](./concepts.md) — the ten-rung model these tools operate on
- [Dictionary](./dictionary.md) — every term used above, defined
- [Docker](../docker/_index.md) — the container layer underneath every Pod
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — the operational discipline this plugs into
