# Containers and Orchestration
> The container is the immutable unit you package; the orchestrator is the system that runs many of them, across many machines, from a declaration of what you want to be true.

**Tier:** 5/10 - Intermediate | **Lesson handle:** `containers-and-orchestration`

---

## Intuition

Think about how a shipping company actually moves goods around the planet. Before the shipping container existed, cargo was loaded by hand, piece by piece, in whatever shape it came in — barrels, crates, sacks, machinery bolted to pallets. Every port needed its own specialized labor and equipment to handle whatever showed up. Loading a ship took days. A crate that worked fine on a truck might not fit on a train, and unloading it required knowing exactly what was inside.

Then someone standardized the box. Any cargo, once inside a shipping container, becomes identical from the outside: same dimensions, same corner fittings, same way of being lifted, stacked, and locked down. The crane doesn't care if the container holds furniture or refrigerators. The ship doesn't care. The truck doesn't care. Standardizing the *unit* is what made global, automated, high-volume shipping possible — not a smarter crane, a boring box.

A **container image** is that standardized box for software: your application, its runtime, and its exact dependencies, sealed into one portable, immutable artifact that runs identically wherever a container runtime exists. That solves packaging. It does not solve *shipping at scale*.

Here's the part the shipping metaphor also nails: standardizing the box didn't eliminate the need for ports, cranes, scheduling, and logistics — it made a *new* layer of automation possible on top of it. Once every box is the same shape, you can build a system that decides which ship gets which containers, reroutes around a blocked port, and replaces a container that fell overboard, all without a human walking the docks. That system is the **orchestrator**. It doesn't care what's inside any given container any more than the crane does — it operates purely on the declared shape and the declared destination: "I want five of these running, spread across these machines, always healthy." The container is the unit. The orchestrator is the operator. Confusing the two — expecting your Dockerfile to give you rolling deploys, or expecting Kubernetes to fix a bloated, non-portable image — is the single most common category error at this rung.

---

## What's actually happening

### The container: packaging solved, once

A container image bundles four things into one immutable artifact:

- **The application code** — your compiled binary or source plus interpreter
- **The runtime** — the language runtime or interpreter version your code actually needs
- **The dependencies** — every library, pinned to the version you tested against
- **The OS-level filesystem slice** — just enough of a base OS to make system calls resolve

Once built, that image does not change. You do not patch a running container's filesystem and expect the change to persist — you build a *new* image and replace the old one wholesale. This is the same discipline as immutable infrastructure at Rung 8, made concrete at the smallest unit: rebuild, don't mutate.

The payoff is exactly what earlier rungs promised on faith. Dev/prod parity (Factor X) stops being an aspiration and becomes a guarantee — the image that ran on your laptop is bit-for-bit the image that runs in production, because it is literally the same artifact, not a re-installation from the same instructions. Dependency isolation (Factor II) stops being "we wrote it down in a README" and becomes "it is physically inside the box; there is nothing to install because it's already there." A container is a single OS process with its own isolated view of the filesystem, network, and process table — cheap to start, cheap to kill, and disposable in the Factor IX sense: it is not a machine you nurse, it is a box you replace.

None of that requires an orchestrator. `docker run myapp:v2` on a laptop is a complete, working container. The problem starts one level up.

### Why a single host is not enough

Say your service needs five replicas for capacity, spread so a single machine failure doesn't take out more than one or two, and you want a bad deploy caught and rolled back automatically. On one host, none of this is even meaningful — there's no "spread," and if that one host dies, everything on it dies with it. You need many machines. And the moment you have many machines running many containers, five problems appear that no shell script cleanly solves for long:

**Placement.** Which of your machines has room for this container right now, given its memory and CPU needs and what's already running there? Doing this by hand, correctly, continuously, as machines fill and empty, is not a task a human should be doing.

**Failure detection and recovery.** A container crashes. A whole machine goes dark. Something needs to notice within seconds, not when someone happens to check a dashboard, and take corrective action without being asked.

**Rolling updates.** You want to ship a new image without downtime — bring up new copies, confirm they're healthy, retire old copies, one careful step at a time, with the ability to reverse course if the new version is bad. Scripting this correctly, including the "detect bad rollout and back off" part, is genuinely hard to get right by hand.

**Service discovery.** Container A needs to talk to container B. Container B gets replaced during every deploy and its address changes every time. Container A cannot hardcode an IP that changes underneath it.

**Coordination across all four.** These problems are not independent — a rollout affects discovery and failure detection simultaneously. You need one system holding the whole picture, not four scripts stepping on each other's assumptions.

An **orchestrator** — Kubernetes is the dominant one, though Nomad and cloud-native alternatives like ECS exist — is purpose-built to solve exactly this cluster of problems, and only this cluster of problems. It does not care what your container does. It cares about scheduling it, watching it, replacing it, and routing to it.

### The mechanism: declared desired state, continuously reconciled

The single idea underneath everything an orchestrator does is this: you do not issue commands, you declare a target, and a control loop continuously works to make reality match it.

You do not tell the orchestrator "start a container on machine 3." You tell it "I want three healthy replicas of this image, each with this much memory, always." That declaration is submitted to the orchestrator's control plane and persisted. A continuous reconciliation loop then compares the actual state of the cluster to that declaration and takes whatever action closes the gap — schedule a missing replica, kill an extra one, restart a crashed one, reroute traffic away from an unhealthy one. This loop never stops running. It is not a deploy script that runs once and exits; it is a standing process that keeps the promise true indefinitely, which is exactly what makes the fleet self-healing without a human in the loop.

```mermaid
flowchart TD
    Dev["you: build image"] --> Registry["image registry<br/>(immutable, versioned artifact)"]
    Registry --> Declare["you: declare desired state<br/>'5 replicas of v2, healthy'"]
    Declare --> ControlPlane["orchestrator control plane<br/>(schedules, tracks actual state)"]
    ControlPlane --> Nodes["worker nodes<br/>run the containers"]
    Nodes -- "reports actual state" --> ControlPlane
    ControlPlane -- "reconciles gap: schedule / restart / replace" --> Nodes
    Nodes --> LB["stable service address<br/>routes to healthy replicas"]
```
**One artifact flows in; a standing control loop keeps the fleet matching what you declared, forever.**

Notice what each layer owns. The registry stores the immutable box. The control plane holds the plan and makes decisions — it does not run your application code. Worker nodes are the muscle: they run containers and report back, but they do not decide placement themselves. This split matters practically: in normal operation you never SSH into a node to fix something. You change the declaration, and the control loop does the rest.

### Division of labor: container vs. orchestrator

It helps to hold this table in your head, because conflating the two layers is the most common confusion at this rung.

| Concern | Owned by the container | Owned by the orchestrator |
|---|---|---|
| Packaging app + runtime + deps into one artifact | Yes | No |
| Portability across machines (same image runs anywhere) | Yes | No |
| Running many copies across many machines | No | Yes |
| Deciding which machine runs which copy | No | Yes |
| Restarting a crashed instance | Partially (a restart policy on one host) | Yes, cluster-wide, automatically |
| Rolling out a new version with zero downtime | No | Yes |
| Giving a moving fleet a stable network address | No | Yes |
| Reacting to a whole machine dying | No | Yes |
| Reducing image size, layer caching, build speed | Yes | No |

If you find yourself trying to solve a fleet-scale problem — "how do I keep exactly five replicas running across three machines and swap in new code without downtime" — with container-level tooling alone, you're missing the orchestrator layer. If you find yourself trying to solve a packaging problem — "why is my image 900MB and slow to pull" — by adding orchestrator configuration, you're solving it at the wrong layer. Each tool answers a different question.

### What the orchestrator actually does, concretely

Four capabilities recur across every orchestrator, though the exact vocabulary differs by system (Kubernetes terms are used below since it's the dominant one):

**Scheduling.** You declare resource requirements (CPU, memory) and a replica count; the scheduler evaluates every candidate machine against current utilization and constraints, and assigns each container instance to a node. Add a machine to the cluster and its capacity becomes available automatically. Remove one and whatever was running there gets rescheduled elsewhere.

**Self-healing.** A crashed container gets restarted, typically with exponential backoff so a fast-crashing container doesn't hammer the system. A dead node's containers get rescheduled onto surviving nodes once the control plane confirms the node is actually gone (not just slow to respond — this detection window is itself a tuned tradeoff).

**Rolling updates.** Change the declared image tag and the orchestrator replaces running instances gradually — bring up a new one, wait for it to report healthy (this is where the health-probe contract from Rung 6 becomes load-bearing), retire an old one, repeat. A rollout that keeps failing health checks stalls rather than continuing to replace healthy instances with broken ones, and a single command reverts to the previous declared state.

**Service discovery.** Every logical service gets a stable name and virtual address inside the cluster. Traffic to that name load-balances across whatever instances currently report healthy. Instances get replaced constantly during normal operation; callers never notice, because they never addressed an individual instance in the first place — they addressed the name.

### Why this rung deliberately stays at the surface

The container and orchestration are each deep enough to be entire study guides — image layers, build caching, multi-stage builds, and registry mechanics on one side; Pods, Deployments, Services, and the full reconciliation model on the other. This rung's job is not to teach those mechanics but to install the *division of labor* correctly before you go deep on either side, because the confusion between "what the box does" and "what the operator does" is what makes those deeper guides hard to follow otherwise.

For the container mechanics — image layers, build caching, multi-stage builds, image size and security — go to the dedicated guide: [../../docker/concepts.md](../../docker/concepts.md).

For the orchestration mechanics — Pods, Deployments, Services, the declarative loop, health probes, scaling, and cluster architecture — go to: [../../kubernetes/concepts.md](../../kubernetes/concepts.md).

Come back to this rung's mental model whenever those deeper guides start to feel like a pile of unrelated commands — it's the map that shows why each command exists.

> **Common misconception:** "Kubernetes runs my code" is not quite right, and the imprecision causes real confusion later. Kubernetes runs *containers* — it never touches your source code, never compiles anything, and has no opinion about what's inside the image. All it operates on is the declared shape (image reference, replica count, resource limits, health-check endpoints) and the observed state of the cluster. If your image is broken, no amount of orchestration fixes it — the orchestrator will faithfully and tirelessly keep trying to run a broken thing.

---

## The workflow (copy this)

This is a minimal, concrete path from "I have an app" to "I have it running under an orchestrator with a declared desired state" — enough to observe the reconciliation loop with your own eyes. It assumes a local cluster tool (kind, minikube, or Docker Desktop's built-in Kubernetes) and a container runtime, both already installed.

1. **Package the app as a container image.**
   Write a minimal Dockerfile for a stateless HTTP service (see the docker guide for real mechanics), build it, and confirm it runs standalone:
   ```bash
   docker build -t myapp:v1 .
   docker run --rm -p 8080:8080 myapp:v1
   curl http://localhost:8080
   ```
   This step proves the container layer works in isolation, before any orchestrator is involved.

2. **Make the image available to your cluster.**
   For a local cluster tool like kind, load the image directly (`kind load docker-image myapp:v1`); for a real cluster, push to a registry the cluster can pull from. This is the handoff point between "container" and "orchestrator" — the orchestrator only ever references an image by name/tag, it does not build it.

3. **Declare desired state, not steps.**
   Write a manifest declaring "run 3 replicas of myapp:v1" (a Kubernetes Deployment, or the equivalent object in your orchestrator of choice). Submit it:
   ```bash
   kubectl apply -f deployment.yaml
   ```
   You are not telling the system to start three containers. You are declaring that three healthy replicas should exist, continuously.

4. **Observe the control loop bring reality to the declaration.**
   ```bash
   kubectl get pods -w
   ```
   Watch replicas come up one by one. This is the reconciliation loop closing the gap between "0 running" and "3 declared."

5. **Expose a stable address.**
   Create a Service in front of the replicas so callers address a name, not an instance:
   ```bash
   kubectl apply -f service.yaml
   kubectl get svc
   ```

6. **Kill one replica and watch it come back.**
   ```bash
   kubectl delete pod <one-replica-name>
   kubectl get pods -w
   ```
   A replacement appears without you asking for it. This is self-healing — the loop noticed the gap between 3 declared and 2 actual, and closed it.

7. **Kill an entire node (if your local cluster has more than one) and watch reschedule.**
   With a multi-node kind cluster, cordon and drain a node, or simulate a node failure, and observe replicas that were on it reappear on surviving nodes.

8. **Ship a new version and watch a rolling update.**
   Build `myapp:v2`, update the manifest's image reference, and re-apply:
   ```bash
   kubectl set image deployment/myapp myapp=myapp:v2
   kubectl rollout status deployment/myapp
   ```
   Watch replicas get replaced gradually, not all at once.

9. **Write down, in two sentences, what the container gave you versus what the orchestrator gave you.** This is the artifact for this rung — see below.

---

## Produce the artifact

Deliverable: two sentences, precise enough that a teammate reading them alone understands the division of labor, based on what you actually observed in the workflow above (not a paraphrase of this lesson).

Template:

```markdown
## What the container gave me
[One sentence: what became true because the app was packaged as an
immutable image — be specific about portability, dependency isolation,
or dev/prod parity, tied to something you actually saw in step 1.]

## What the orchestrator gave me
[One sentence: what became true only once the image was running under
declared desired state — be specific about self-healing, rolling
update, or stable addressing, tied to something you actually saw in
steps 4, 6, 7, or 8.]
```

A concrete example of the shape (write your own from your own run, don't copy this):

> **Container:** The exact image I ran on my laptop in step 1 was the same image, byte-for-byte, that the cluster ran in step 3 — no reinstall, no "works on my machine" gap.
> **Orchestrator:** When I deleted a replica in step 6, a replacement appeared within seconds without me running any command — the system was continuously enforcing a promise I made once.

If either sentence turns out vague or generic, go back and re-run the specific step it's about until you can point to the exact terminal output that justifies the claim.

---

## Pitfalls

**Treating the orchestrator as a smarter Docker Compose.**
The tell: you reach for Kubernetes on a single-service, single-machine app because "it's the standard" and then spend more time fighting YAML than you would have spent running `docker compose up`. Fix: an orchestrator earns its cost when you have a fleet-scale problem — many services, many machines, real availability requirements. One service on one box does not need a control plane; it needs `docker run` or a PaaS. This is the small-app trap previewed here and treated fully at Rung 10.

**Expecting the orchestrator to fix a bad image.**
The tell: a container crash-loops in the cluster, and the response is to tweak replica counts, restart policies, or resource limits instead of running the image locally with `docker run` first. Fix: reproduce the failure at the container layer before touching orchestrator configuration. If it crashes standalone, no scheduler, no health probe, and no rolling-update strategy will save it — the orchestrator will just crash-loop it faithfully and tirelessly.

**Building a stateful pet and expecting orchestrator-grade portability.**
The tell: the container writes files to its own local filesystem or holds session state in memory, then someone is surprised when a rescheduled replica has "lost" data. Fix: this is Rung 3's statelessness discipline resurfacing — the orchestrator can replace a container instantly and cheaply only because (by design) any replica is interchangeable. A container that secretly isn't stateless breaks that promise silently.

**Confusing "declare desired state" with "run this command."**
The tell: applying the same manifest twice feels risky, or manifests get applied in a specific manual order because it "seems safer," or someone edits a running container directly instead of updating the manifest and re-applying. Fix: `kubectl apply` (or your orchestrator's equivalent) is idempotent by design — re-declaring the same state is a no-op. Change the declaration, not the running thing; let the control loop do the mutation.

**Assuming one replica is enough because "it works."**
The tell: a single-replica deployment looks fine in testing, then the one node it happens to land on reboots for a routine upgrade and the whole service goes down for the reschedule window. Fix: replica count of 1 gets you portability and immutability but not availability — you need at least 2-3 replicas spread across nodes before "self-healing" actually means "no visible downtime," which connects directly to horizontal scaling at Rung 7.

**Skipping the registry step mentally.**
The tell: someone builds an image locally, it runs fine with `docker run`, then the orchestrator reports `ImagePullBackOff` or equivalent and the debugging starts at the wrong layer (YAML syntax) instead of the right one (is this image actually reachable from where the cluster's nodes pull from?). Fix: remember the registry is the handoff point — the orchestrator never sees your Dockerfile or your build; it only ever references a tag that has to already be pushed or loaded somewhere it can reach.

---

## Terms used

**Container image**
An immutable, portable artifact bundling application code, runtime, and pinned dependencies into one packaged unit. Built once, run unchanged anywhere a compatible container runtime exists.

**Container** (as a running thing)
A single running instance of an image — an isolated OS process with its own view of filesystem, network, and process namespace. Cheap to start, cheap to kill, disposable by design.

**Container runtime**
The software on a machine that actually executes containers (pulls images, creates the isolated process, manages its lifecycle). Distinct from the orchestrator, which decides *where* and *how many*.

**Registry**
The store that holds built, tagged images and serves them to whatever pulls them — a developer's machine, a CI pipeline, or a cluster's worker nodes. The handoff point between the container layer and the orchestrator layer.

**Orchestrator**
The system that runs many containers across many machines from a declared desired state — scheduling, self-healing, rolling updates, and service discovery. Kubernetes is the dominant one; Nomad and cloud-managed alternatives (ECS, Cloud Run for simpler cases) are others.

**Control plane**
The part of the orchestrator that holds desired state and makes decisions — scheduling, reconciliation, API access. It does not run your application containers itself.

**Worker node**
A machine (virtual or physical) in the cluster that runs application containers, taking instructions from the control plane and reporting its state back.

**Reconciliation loop**
The continuous process by which the orchestrator compares declared desired state to observed actual state and takes action — schedule, restart, replace, reroute — to close any gap. Never stops running; this is the mechanism behind self-healing.

**Declarative model**
The operating principle where you describe the end state you want and submit it, rather than issuing step-by-step imperative commands. The system figures out and continuously maintains how to get there.

**Rolling update**
A deployment strategy where new container instances are brought up and confirmed healthy before old ones are retired, avoiding downtime and allowing a stalled or failing rollout to be caught and reversed.

**Service discovery**
The mechanism giving a fleet of interchangeable, frequently-replaced container instances a single stable name and address that callers can rely on, with the orchestrator routing to whichever instances currently report healthy.

**Scheduling**
The orchestrator's decision of which node runs which container instance, based on declared resource requirements and current cluster state — made continuously, not just at initial deploy time.

---

## Going deeper

**Read next, in this order:**
1. [../../docker/concepts.md](../../docker/concepts.md) for the container mechanics this rung deliberately skipped — image layers and caching, multi-stage builds, image size and security hardening, lifecycle signals.
2. [../../kubernetes/concepts.md](../../kubernetes/concepts.md) for the orchestration mechanics this rung deliberately skipped — Pods as the real scheduled unit (not raw containers), Deployments and ReplicaSets, Services and networking, the full declarative reconciliation model, and cluster architecture.

**Practice beyond the workflow above:**
- Deliberately break something at each layer and notice which tooling you reach for to diagnose it: corrupt a Dockerfile (container-layer problem, fix with `docker build`/`docker run`) versus misconfigure a replica count (orchestrator-layer problem, fix by editing and re-applying the manifest). The instinct to reach for the right layer immediately is the actual skill this rung is building.
- Read your orchestrator's event log after a rollout (`kubectl describe deployment <name>` or equivalent) and identify the exact moment the control loop decided to bring up a new replica versus retire an old one — this makes the reconciliation loop feel like a real mechanism instead of magic.

**Bridge to Rung 6 — Health, Readiness, and Graceful Shutdown:**
Every capability in this rung — self-healing, rolling updates, service discovery routing only to healthy instances — silently assumed the orchestrator could tell whether a container was actually okay. It can't, not without help. The next rung makes that contract explicit: liveness, readiness, and startup probes on the application side, and SIGTERM-based graceful draining on the shutdown side. Without it, "self-healing" and "zero-downtime rollout" are promises the orchestrator cannot actually keep.

---

## Check yourself

1. Your Dockerfile is airtight and your image runs perfectly with `docker run` on your laptop. What, specifically, does adding an orchestrator get you that this alone does not?

<details><summary>Answer</summary>

Nothing about running that one image on that one machine. The orchestrator's value only appears once you need many instances across many machines with automatic scheduling, self-healing on failure, coordinated rolling updates, and a stable address that survives instances being replaced. A perfect image on one host is a solved packaging problem, not a solved fleet-operations problem — those are different layers.

</details>

2. A container is crash-looping inside your cluster. Where should you look first, and why?

<details><summary>Answer</summary>

Reproduce it standalone with `docker run` (or the equivalent) outside the orchestrator first. The orchestrator only operates on the declared shape and observed health of what you gave it — it cannot fix a genuinely broken image, and no scheduling, restart policy, or health-probe configuration will make a broken container work. Debug at the container layer before touching orchestrator configuration.

</details>

3. What does "declarative" mean in the context of `kubectl apply`, and why does applying the same manifest twice not cause a problem?

<details><summary>Answer</summary>

You submit a description of the end state you want ("3 healthy replicas of this image"), not a sequence of imperative steps ("start container, then start another..."). The control plane continuously reconciles actual state toward that declaration. Applying the identical manifest twice is a no-op the second time, because nothing about the desired state changed — there's no "step" to redo, only a target to compare against.

</details>

4. Name one concrete way a stateful container (one that keeps data locally) breaks the promises an orchestrator makes.

<details><summary>Answer</summary>

Self-healing and rolling updates both assume any replica can be killed and replaced without loss, because the orchestrator's whole model treats replicas as interchangeable. A container holding local session state or writing files to its own filesystem loses that data the moment it's rescheduled or replaced — the orchestrator will still "successfully" replace it by its own bookkeeping, while the application silently loses state a caller depended on.

</details>

5. In one sentence each, what does the container own and what does the orchestrator own?

<details><summary>Answer</summary>

The container owns packaging — bundling app, runtime, and dependencies into one immutable, portable artifact that runs identically anywhere. The orchestrator owns operation at fleet scale — scheduling, self-healing, rolling updates, and stable addressing for many instances of that artifact running across many machines, driven by a continuously reconciled declared desired state.

</details>

---

## TL;DR

A container image is the immutable, portable unit of packaging — app, runtime, and dependencies sealed into one artifact that runs identically anywhere, making dev/prod parity and dependency isolation concrete rather than aspirational. It solves packaging, not fleet operations. The moment you need many instances spread across many machines, five problems appear that no shell script cleanly solves — placement, failure recovery, rolling updates, service discovery, and coordinating all four — and that's the job of an **orchestrator**. Its core mechanism is a declared desired state ("I want 3 healthy replicas") continuously reconciled by a control loop that closes any gap between what you declared and what's actually running, which is what makes self-healing, zero-downtime rollouts, and stable addressing possible without manual intervention. Keep the division of labor sharp: the container is the unit, the orchestrator is the operator, and mistaking one layer's job for the other's — expecting Kubernetes to fix a broken image, or expecting a Dockerfile to give you rolling deploys — is the most common confusion at this rung. Go deep on container mechanics in the docker guide and orchestration mechanics in the kubernetes guide; this rung exists to make sure that depth lands on the right map.
