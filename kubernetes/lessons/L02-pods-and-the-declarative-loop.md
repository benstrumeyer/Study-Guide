# Lesson 2 — Pods and the Declarative Loop

> **The unit you deploy is not a container — it's a Pod**, and understanding that distinction is the foundation everything else in Kubernetes rests on.

**Tier:** Beginner  ·  **Lesson handle:** A single-container Pod manifest applied and exercised through `get` / `describe` / `logs` / `exec`, then deleted with a written explanation of why nothing recreates it.

---

## Intuition

Imagine a hotel. In a normal hotel, each guest gets their own room: their own door number, their own phone, their own key. Guests cannot share a bathroom without knocking, cannot hear each other's phone ring, and cannot reach into each other's closets.

Now imagine a different kind of hotel suite — a shared suite with two or three bedrooms opening onto a common living area. The guests in that suite share one external phone number, one street-side door, and one set of common closets. If you call the suite's number, any guest might pick up. If someone puts a box in the shared closet, every guest in the suite can reach it. Guests in other suites have their own separate addresses entirely and cannot reach in.

That suite is a **Pod**.

Each bedroom in the suite is a **container**. The shared phone number is the Pod's single IP address — all containers inside the Pod reach each other on `localhost`, and to the outside world they present one address. The shared closet is a **volume** — storage mounted at a path inside the suite that any container can read from or write to.

Most of the time a suite has only one occupant. One bedroom, one phone, one closet — and that is fine. You still book the suite, not the bedroom. The suite is the atomic unit of reservation, not the room.

The insight this analogy carries: Kubernetes never thinks about individual containers. It thinks about suites. When it schedules work, it schedules a Pod. When it tracks IP addresses, it tracks a Pod IP. When it asks "is this thing healthy?", it checks the containers inside a Pod. Trying to reason purely in terms of containers when working with Kubernetes is like trying to book a hotel by requesting specific beds instead of rooms — the hotel's booking system simply does not work that way.

---

## What's actually happening

### The Pod is the atomic unit of scheduling

The Kubernetes scheduler does not place containers on nodes. It places **Pods** on nodes. Once the scheduler has committed a Pod to a node, every container in that Pod runs on that same node — there is no mechanism to split a Pod's containers across machines. This is intentional. Containers in a Pod are designed to be tightly coupled: they need to communicate at near-zero latency, share a local filesystem segment, or otherwise behave as a single cohesive process group that happens to be split across multiple process boundaries.

This co-location guarantee is the entire reason Pods exist as a concept distinct from containers. If you only ever ran one container per Pod, you could arguably skip the abstraction. But the abstraction pays off the moment you add a sidecar, an init step, or a logging agent — and the design is consistent regardless.

### What a Pod actually shares

Two things are shared across all containers in a Pod.

**Network namespace.** All containers in a Pod share the same network stack. They have the same IP address, the same port space, and they reach each other on `localhost`. This means if container A is listening on port 8080 and container B in the same Pod tries to also listen on port 8080, they collide — exactly as two processes on the same machine would. Port conflicts inside a Pod are real and painful to debug.

**Volumes.** A Pod spec can declare one or more volumes. Each container in the Pod individually chooses which volumes to mount and at which paths. A volume mounted by two containers in the same Pod gives them a shared filesystem segment. This is how a log-shipping sidecar reads log files written by the main app container.

Everything else — the process table, the CPU and memory limits, the filesystem root (the image layers) — is per-container. Each container has its own image, its own environment variables, its own resource limits, its own writable layer.

### The common case: one container per Pod

The overwhelming majority of Pods you will write, read, and operate contain a single container. One app container, one image, one set of environment variables, one port. Everything else in the spec is scaffolding around that one container.

Do not let the theoretical generality of "one or more containers" distract you. Start with one. Add a second only when you have a concrete reason that falls into one of the recognized patterns.

### When you actually put two containers together

There are a small number of legitimate patterns for multi-container Pods.

**The sidecar.** A helper that enhances or extends the main container without modifying it. Classic examples: a log shipper (reads log files the app writes, forwards them to an aggregation system), a metrics exporter (reads app metrics from a local socket and exposes them in the format a scraper expects), or a proxy (intercepts and enriches network traffic — the service mesh pattern). Sidecars share the lifecycle of the Pod. They start roughly together and terminate roughly together.

**The ambassador.** A container that proxies outbound calls from the main container, abstracting away the details of service discovery or protocol translation. Rare in practice today because most applications handle this at the library level.

**The adapter.** A container that transforms the main container's output into a standard interface. For example, normalizing a proprietary log format before forwarding.

The test for whether two containers belong in the same Pod is: *would it make sense to scale them separately?* If the answer is yes — if you might want three instances of A but only one instance of B — they belong in separate Pods, possibly separate Deployments. Coupling them in one Pod means they scale as a unit, always.

### Init containers: a brief mention

Before the main containers start, Kubernetes can run a sequence of **init containers** to completion. Each init container runs, finishes (exit 0), and only then does the next one start. Only after all init containers complete do the main containers start. Init containers are used for setup tasks: waiting for a database to be reachable, downloading a config file, running a database migration. They have their own images, their own resources, and their own volume mounts. They are a common pattern and you will encounter them, but this lesson does not go deep on them — just know they exist and where they fit in the startup sequence.

### Anatomy of a minimal Pod manifest

A Kubernetes manifest is a YAML document with four top-level fields that appear on every object.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  labels:
    app: my-app
    env: learning
spec:
  containers:
    - name: main
      image: nginx:1.25
      ports:
        - containerPort: 80
```

Walk through each field:

**`apiVersion`** tells the API server which version of the schema to use to interpret this document. For core objects like Pods, it is `v1`. For Deployments (which live in a different API group), it is `apps/v1`. Getting this wrong produces a clear error.

**`kind`** names the type of object. `Pod`, `Deployment`, `Service`, `ConfigMap` — each is a kind. The API server uses `apiVersion` + `kind` together to route the object to the right handler.

**`metadata`** is the object's identity within the cluster. `name` must be unique within a namespace. `labels` are arbitrary key-value tags you attach — they are how other objects (Services, controllers) find and select this Pod. Labels are not decorative; they are load-bearing infrastructure.

**`spec`** is the desired state: what should this object do? For a Pod, the spec is dominated by the `containers` list. Each container entry needs at minimum a `name` (unique within the Pod) and an `image`. The `ports` field under a container is informational — it does not actually open a port (the container process does that), but it documents intent and some tooling reads it.

That is the minimum. A real Pod spec often adds `env` (environment variables), `resources` (requests and limits — covered in rung 5), `volumeMounts`, and probe definitions (rung 6). But the four top-level fields and the basic container entry are the skeleton everything else hangs on.

### The five everyday kubectl verbs

You will use these commands for as long as you work with Kubernetes. Learn them in muscle memory.

#### `kubectl apply -f`

```
kubectl apply -f pod.yaml
```

This is the primary way you submit work to Kubernetes. You give it a file (or a directory of files, or a URL) and it sends that desired state to the API server. If the object does not exist, it is created. If it exists, it is updated to match. `apply` is **declarative**: you describe what you want, not what action to take. The API server stores the desired state. A reconciliation loop handles the gap between desired and actual.

The alternative, `kubectl create`, is imperative and less composable — use `apply` as your default.

#### `kubectl get`

```
kubectl get pod my-app
kubectl get pod my-app -o wide
kubectl get pod my-app -o yaml
kubectl get pods -w
```

`get` is the read operation. Bare `get pod my-app` gives you a one-liner with name, ready status, phase, restarts, and age. Flags matter:

- `-o wide` adds the node name and Pod IP — useful for understanding placement and connectivity.
- `-o yaml` dumps the full object as Kubernetes sees it, including all the fields the API server filled in (status, defaulted fields, managed fields metadata). This is the authoritative view of the object; when something is behaving unexpectedly, reading the full YAML often explains why.
- `-w` (watch) streams live updates to the table. Leave it running when you apply a manifest so you can watch the Pod transition through phases without polling manually.

`kubectl get pods` (plural) lists all Pods in the current namespace. Add `-A` or `--all-namespaces` to see Pods across every namespace.

#### `kubectl describe`

```
kubectl describe pod my-app
```

`describe` is your first debugging tool. It prints a human-readable summary of the object that includes fields `get -o yaml` exposes but formats them for readability — and critically it appends the **Events** section at the bottom. Events are time-stamped records of things the system has done or noticed about this object: the scheduler assigned it to a node, the kubelet pulled the image, a container started, a probe failed, an OOM kill happened. When a Pod is stuck or misbehaving, `describe` is the first command you run, and you read the Events section first.

The Events section answers questions like: why is this Pod still Pending? (scheduler cannot find a node matching its constraints) Why did it restart? (liveness probe failed) Why is the image not starting? (ImagePullBackOff — credentials issue or wrong tag) Without `describe`, you are guessing. With it, the cluster tells you.

#### `kubectl logs`

```
kubectl logs my-app
kubectl logs my-app -f
kubectl logs my-app --previous
kubectl logs my-app -c sidecar-container
```

`logs` streams stdout and stderr from a container. If your app writes structured logs to stdout (as it should in a containerized world), `kubectl logs` is how you read them.

Flags that matter immediately:

- `-f` follows the stream in real time, like `tail -f`. Hit Ctrl-C to stop.
- `--previous` fetches logs from the *previous* incarnation of the container — the one that crashed. Without this flag, after a restart you only see logs from the current (new) instance. If you are debugging a crash, `--previous` is often the only way to see what happened before the process died.
- `-c <container-name>` selects a specific container in a multi-container Pod. Without it, `logs` defaults to the only container (if there is one) or errors if there are multiple.

One thing `logs` does not do: it does not give you logs from containers that have been deleted and recreated as new Pods. Once the Pod is gone, its logs are gone unless you have a log aggregation system (a sidecar or a DaemonSet-based collector forwarding to a centralized store). This is one of many reasons bare Pods are not for production.

#### `kubectl exec`

```
kubectl exec -it my-app -- /bin/sh
kubectl exec my-app -- cat /etc/config/settings.yaml
kubectl exec -it my-app -c sidecar -- /bin/bash
```

`exec` runs a command inside a running container. The most common use is opening an interactive shell to inspect the container's filesystem, check environment variables, test network connectivity, or run a one-off diagnostic command.

The flags: `-i` keeps stdin open (needed for interactive commands), `-t` allocates a pseudo-TTY (needed for a shell to behave correctly). They almost always appear together as `-it`. The `--` separates kubectl flags from the command you want to run inside the container.

`exec` requires the container to be running. You cannot exec into a crashed container or a completed init container. For a container in CrashLoopBackOff, you need `logs --previous` instead.

A useful diagnostic pattern: `kubectl exec -it my-app -- /bin/sh -c "wget -qO- localhost:8080/health"` — test the health endpoint from inside the container's own network namespace, verifying the app is listening correctly without the complexity of external routing.

### The declarative loop: desired state vs. observed state

Here is the mental model that makes Kubernetes coherent.

When you run `kubectl apply -f pod.yaml`, you are not instructing the cluster to start a container. You are writing a document — a declaration — to the cluster's database (etcd, via the API server). That document says: "There should exist a Pod named `my-app` with these characteristics." That is desired state.

Separately, a control loop (running in the controller-manager on the control plane) continuously compares desired state to observed state. Observed state is what actually exists: which Pods are running on which nodes, what their statuses are, what containers are alive. When the loop finds a gap — desired says a Pod should exist, observed says it does not — the loop takes action to close the gap. It asks the scheduler to assign the Pod to a node. The scheduler finds a node. The kubelet on that node notices the assignment, pulls the image, starts the container.

You did not say "start a container on node-3." You said "I want this Pod to exist." The system figured out where, how, and when.

This is the declarative model, and it shapes how you think about everything in Kubernetes. You do not issue commands that fire and forget. You write descriptions of desired state, and a persistent system drives toward them. If you manually kill the `nginx` process inside your Pod's container, the kubelet notices the container exited unexpectedly and restarts it — not because you asked, but because the desired state still says that container should be running.

The reconciliation loop is not a one-time action. It runs continuously. The cluster is always comparing what you declared to what actually exists and correcting drift. This is what people mean when they say Kubernetes is "self-healing."

### The mortality lesson: why a bare Pod does not come back

Here is the most important thing this lesson teaches, and it surprises almost everyone the first time.

Delete your Pod. Or imagine the node it was running on suddenly failed. The Pod is gone. You watch with `kubectl get pods` and it does not come back. You wait. Nothing. The Pod is just gone.

Why?

Because nothing was told that a Pod with that name should continuously exist. You applied a desired state that said "a Pod named `my-app` should exist." Once you deleted it, that desired state was removed. There is no longer a declaration saying it should exist, so the reconciliation loop has nothing to converge toward. The correct observed state, given the current desired state, is: no Pod named `my-app`. The system is working exactly as designed.

This is the difference between a bare Pod and a managed workload. A **Deployment** (rung 3) says "there should always be N running replicas matching this template." That is a persistent desired state. When a Pod managed by a Deployment dies, the Deployment controller notices the actual replica count is below the desired count and creates a replacement. The replacement might have a different name, a different IP, a different node — but the declared intent is honored.

A bare Pod has no such backing declaration. It is ephemeral by design. You declared it once, it ran, it died, it stayed dead.

This is not a flaw. It is the correct behavior of the system. The flaw is running bare Pods in production and being surprised when they do not recover. The lesson: **bare Pods are for learning, debugging, and one-shot tasks. Everything you run in production goes behind a controller.**

### Pod phases at a glance

When you run `kubectl get pod`, the STATUS column shows the Pod's phase. You will see these regularly:

**Pending** — The API server has accepted the Pod and stored it, but it has not yet been scheduled to a node, or it has been scheduled but the image is still being pulled. A Pod can sit in Pending if no node can satisfy its resource requests or scheduling constraints.

**Running** — The Pod has been scheduled to a node, all containers have been created, and at least one container is running. Note: Running does not mean healthy. A container can be running and serving errors. Health is what probes determine (rung 6).

**Succeeded** — All containers in the Pod terminated with exit code 0. Common for batch jobs and init containers. A Pod in Succeeded is done and will not be restarted.

**Failed** — At least one container terminated with a non-zero exit code or was killed. The Pod will not be restarted by itself (though a Job controller might retry it).

There is also **Unknown** — the node's status cannot be determined, usually because the node lost contact with the control plane. You will see this during node failures.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running: scheduled, image pulled, container starts
    Running --> Succeeded: all containers exit 0
    Running --> Failed: a container exits non-zero
    Running --> Unknown: node loses contact with control plane
    Succeeded --> [*]
    Failed --> [*]
```

*A Pod occupies exactly one phase at a time; Succeeded and Failed are terminal for that Pod object.*

The phase is a high-level summary. The detailed picture — per-container statuses, restart counts, conditions — lives in the full object output (`kubectl get pod my-app -o yaml`) and is covered thoroughly in rung 9. For now, aim to understand what Pending/Running/Succeeded/Failed mean and how to transition a Pod through them with your workflow below.

---

## The workflow (copy this)

Follow this sequence every time you work with a new Pod. It builds the muscle memory of the full apply-inspect-debug-delete cycle.

1. **Write the manifest.** Create a file `pod.yaml` with a minimal Pod spec (see the artifact below). Double-check `apiVersion`, `kind`, `metadata.name`, and at least one container with a name and image.

2. **Dry-run before applying.** Run `kubectl apply -f pod.yaml --dry-run=client`. This validates the manifest locally without sending anything to the cluster. Catch YAML errors and schema mistakes here before they touch the cluster.

3. **Apply.** Run `kubectl apply -f pod.yaml`. You should see `pod/my-app created`. If the object already exists, you see `pod/my-app configured`.

4. **Watch the phase transition.** Run `kubectl get pod my-app -w` in a second terminal. Watch it move from Pending to Running. If it stalls in Pending for more than a few seconds, proceed to step 5 immediately.

5. **Describe if anything looks wrong.** Run `kubectl describe pod my-app`. Read the Events section at the bottom. This is where the cluster tells you what it is doing and why. Common things to look for: scheduling failures, image pull errors, volume mount failures.

6. **Confirm it is Running.** Run `kubectl get pod my-app -o wide` to see the node assignment and IP.

7. **Inspect the full object.** Run `kubectl get pod my-app -o yaml`. Skim the `status` section. Note `podIP`, `hostIP`, `phase`, and the `containerStatuses` block. This builds familiarity with the object's shape.

8. **Read logs.** Run `kubectl logs my-app`. If the container has started successfully, you should see its startup output. If there was a crash, run `kubectl logs my-app --previous` to see the crashed container's output.

9. **Exec in.** Run `kubectl exec -it my-app -- /bin/sh` (or `/bin/bash` if available). Once inside: check environment variables with `env | grep APP`, inspect the filesystem, run `wget -qO- localhost:80` or similar to verify the app is responding internally. Exit with `exit`.

10. **Delete the Pod.** Run `kubectl delete pod my-app`. Watch the Pod terminate.

11. **Observe non-recovery.** Run `kubectl get pods`. The Pod is gone and does not return. Write one sentence explaining why (see the artifact). This step is the lesson's core learning checkpoint.

---

## Produce the artifact

### Part 1: The annotated Pod manifest

Save this as `pod.yaml`. The comments are the annotation — read each one before removing them in your own work.

```yaml
# apiVersion: which API version handles this kind of object.
# Core objects (Pod, Service, ConfigMap) use "v1".
apiVersion: v1

# kind: the type of object this document describes.
kind: Pod

metadata:
  # name: must be unique within the namespace. DNS-compatible string.
  name: my-app

  # labels: arbitrary key-value tags. Other objects select Pods by these.
  # Make them meaningful. You will query by them constantly.
  labels:
    app: my-app
    tier: learning

spec:
  containers:
    # name: unique within this Pod. Used in logs, exec, and events.
    - name: main

      # image: the container image to run. Tag explicitly — "latest" is a trap.
      image: nginx:1.25

      # ports: informational. Does NOT open a port. Documents intent.
      ports:
        - containerPort: 80
          protocol: TCP
```

### Part 2: The inspection-loop checklist

After applying the manifest, run through each check and note the output:

```
[ ] kubectl apply -f pod.yaml --dry-run=client    # no schema errors
[ ] kubectl apply -f pod.yaml                      # pod/my-app created
[ ] kubectl get pod my-app -w                      # watched phase: Pending → Running
[ ] kubectl describe pod my-app                    # Events show no errors
[ ] kubectl get pod my-app -o wide                 # has a real IP and node name
[ ] kubectl get pod my-app -o yaml                 # status.phase == Running
[ ] kubectl logs my-app                            # nginx startup output visible
[ ] kubectl exec -it my-app -- /bin/sh             # shell opened, exit cleanly
[ ] kubectl delete pod my-app                      # pod deleted
[ ] kubectl get pods                               # my-app gone, not returning
```

### Part 3: Written explanation of non-recovery (fill in your own words)

> "The Pod did not return after deletion because ______. The desired state I declared via `kubectl apply` no longer exists — I only declared that a Pod _should exist_, not that it _should always exist_. Nothing in the cluster holds a persistent intent to run my-app. If I wanted a Pod to recover automatically, I would need to use a ______, which maintains a continuous declaration that N replicas should always be running."

Fill the blanks. If you can complete this from memory, you have the lesson.

---

## Pitfalls

**Pitfall 1: Running bare Pods in production.**
The tell: your manifest is `kind: Pod` and you expect it to recover from node failures or container crashes.
Fix: Use a `Deployment` for stateless apps. Bare Pods have no controller watching over them. A node failure, a Pod eviction, a deliberate deletion — any of these leaves a permanent gap. Controllers exist precisely to prevent this. The only legitimate use for bare Pods in production is a one-shot task with a very short lifetime (and even then, a `Job` is cleaner).

**Pitfall 2: Cramming unrelated containers into one Pod.**
The tell: you put a web server and a database in the same Pod because "they talk to each other."
Fix: Separate Pods, connected through a Service. Co-location is for tightly-coupled processes that *must* share localhost or a volume — not for arbitrary convenience. Separate Pods scale independently, fail independently, and get replaced independently. Co-locating unrelated containers creates a brittle unit that fails as a whole when one component has problems.

**Pitfall 3: Editing a running Pod and expecting the change to persist.**
The tell: you run `kubectl edit pod my-app`, change the image version, see "pod/my-app edited" — and then the Pod crashes, gets deleted, or gets recreated, and your change is gone.
Fix: Most Pod spec fields are immutable after creation. The fields that are mutable (like `containers[*].image` in limited cases) only affect the live object — not any backing declaration. Your source of truth is the manifest file on disk. Edit the file and re-apply. When the Pod is managed by a Deployment, edit the Deployment's template and let the rolling update handle the replacement.

**Pitfall 4: Forgetting to check the Events section in `describe`.**
The tell: a Pod is stuck in Pending and you stare at `kubectl get pod` for two minutes seeing nothing useful.
Fix: `kubectl describe pod <name>` and scroll to the bottom. The Events section almost always explains why a Pod is stuck. Common culprits: "0/3 nodes are available: 3 Insufficient memory" (your request is too high), "Back-off pulling image" (wrong image name or missing credentials), "MountVolume.SetUp failed" (volume does not exist or has wrong access mode). The get output tells you *that* something is wrong; describe tells you *why*.

**Pitfall 5: Assuming logs survive a container restart.**
The tell: a container restarts, you run `kubectl logs my-app`, see clean logs from the new instance, and conclude there was no error.
Fix: The default `kubectl logs` shows the current container instance only. Use `kubectl logs my-app --previous` to fetch the previous container's logs. If you do not have a centralized log aggregation system and the Pod has restarted multiple times, logs from instances older than the previous one are permanently gone. This is another strong argument for a log-forwarding sidecar or DaemonSet-based aggregation in any real environment.

**Pitfall 6: Using `latest` as the image tag.**
The tell: your manifest says `image: nginx:latest` (or just `image: nginx`) and a week later a `kubectl rollout restart` or a node rebuild pulls a different version than before.
Fix: Pin the tag explicitly: `image: nginx:1.25`. An untagged or `latest`-tagged image is a moving target. Two nodes in your cluster may end up running different actual versions. Rollbacks become ambiguous. CI breaks unexpectedly. Tag every image with a specific, immutable identifier — ideally a content-addressed digest or a version tag that never moves.

---

## Terms used

- **Pod** — The smallest deployable unit in Kubernetes. Wraps one or more tightly-coupled containers that share a network namespace (same IP, `localhost` between them) and can share mounted volumes.

- **Container** — A single runnable process with its own image, filesystem layers, environment, and resource limits. Lives inside a Pod but is not the unit Kubernetes schedules.

- **Sidecar** — A helper container co-located in a Pod with the main application container. Shares the Pod's network and lifecycle. Common for log shippers, proxies, and metrics exporters.

- **Init container** — A container that runs to completion before a Pod's main containers start, used for setup and prerequisite tasks.

- **Manifest** — A YAML (or JSON) document declaring the desired state of a Kubernetes object. Submitted to the cluster via `kubectl apply`.

- **apiVersion** — The top-level field in a manifest that specifies which API group and version schema governs the object. `v1` for core objects like Pods.

- **kind** — The top-level field naming the type of object (`Pod`, `Deployment`, `Service`, etc.).

- **metadata** — The top-level field carrying the object's identity: `name`, `namespace`, `labels`, and `annotations`.

- **Label / Selector** — Key-value tags on objects (labels) and the queries that match them (selectors). The mechanism by which controllers and Services find the Pods they manage.

- **spec** — The top-level field declaring what the object should do — the desired state as opposed to observed status.

- **Declarative model** — The Kubernetes operating principle where you describe the desired end state in YAML and the system continuously reconciles actual state toward it, rather than issuing imperative start/stop commands.

- **Reconciliation loop** — The continuous process by which a controller compares desired state to observed state and takes action to close the gap.

- **Desired state** — What you declared the cluster should have: a Pod with these containers, a Deployment with N replicas, a Service pointing at these labels.

- **Observed state** — What actually exists in the cluster right now, as reported by nodes and stored in the API server's status fields.

- **kubectl** — The command-line tool for talking to the cluster's API server. The primary interface for applying manifests and inspecting or manipulating objects.

- **apply (kubectl apply)** — The declarative command that submits a manifest to the cluster, creating or updating the object so reconciliation can drive reality toward it.

- **describe (kubectl describe)** — A command that prints an object's detailed state plus its recent Events section — the primary first stop when debugging why something is not working.

- **exec (kubectl exec)** — A command that runs a process inside a running container, typically opening an interactive shell for inspection.

- **Pod phase** — The high-level lifecycle state of a Pod: Pending, Running, Succeeded, Failed, or Unknown.

- **Pending** — A Pod phase meaning it has been accepted but not yet scheduled or started.

- **CrashLoopBackOff** — A Pod status indicating a container keeps crashing on start, so the kubelet restarts it with increasing backoff delays; signals an application-level failure to investigate via logs.

- **ImagePullBackOff** — A Pod status indicating the container image could not be fetched (wrong name/tag, missing credentials, or registry unreachable), with retries backing off.

- **kubelet** — The node agent that enacts desired state by talking to the container runtime, starting containers, and running health probes.

- **etcd** — The distributed key-value store that holds all cluster state — the persistence layer behind every `kubectl apply`.

- **API server** — The control-plane component that is the single front door to the cluster; authenticates, validates, and persists every object to etcd.

---

## Going deeper

**Read:**
- The official Kubernetes documentation's Pod overview covers the full pod spec including lifecycle hooks, security context, and DNS policy — worth skimming now that you have the skeleton.
- "Twelve-Factor App" (12factor.net) explains why processes should write logs to stdout and be stateless — the assumptions your Pod containers should satisfy.

**Practice:**
- Write a two-container Pod: one container runs `nginx`, the other runs a small shell loop that writes a file every second. Use a shared volume (type `emptyDir`) so the nginx container can serve the file the second container writes. This forces you to use `volumes` and `volumeMounts` in a real way.
- Run a Pod from a busybox image and use `kubectl exec` to curl a Service in another namespace. You will hit DNS — notice the format `service-name.namespace.svc.cluster.local`.
- Deliberately break your Pod (use a non-existent image tag) and practice reading the Events from `describe` to diagnose the ImagePullBackOff. Then fix the tag and re-apply.

**Bridge to Rung 3 — Deployments and ReplicaSets:**
You have now felt the mortality of a bare Pod. The question Rung 3 answers is: how do you declare that a Pod should *always* exist, in N copies, even after failures? The answer is the Deployment. A Deployment holds a Pod template and a replica count. The ReplicaSet controller it manages continuously watches the actual count of matching Pods and creates or deletes them to match the desired count. When you delete a Pod managed by a Deployment, the Deployment notices the shortfall within seconds and creates a replacement. That is the self-healing property Kubernetes is famous for — and it is not magic, it is just the same reconciliation loop you already understand, now applied to a controller that has a persistent desired state.
