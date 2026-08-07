# Kubernetes — Container Orchestration: The Complete Mini-Course

Kubernetes is the standard system for running containerized applications across a fleet of machines as if they were one big computer. You describe the state you want — this many copies of this app, reachable at this address, with these resources — and a control plane works continuously to make reality match that description, rescheduling around failures without you babysitting it. By the end of this lesson you will be able to reason about a cluster from `kubectl apply` all the way down to a running container handling a request, operate real workloads safely (deploy, scale, secure, diagnose), and — just as importantly — say out loud when Kubernetes is the wrong tool for the job. The ten levels build strictly: each rests on the vocabulary and mental models of the one before it, so read in order.

**How to use this lesson:** Work top to bottom. Each level names the capability you're building, teaches every concept in that level's cluster, and gives a "Prove it" hands-on artifact — do them for real if you have a cluster (`kind` or `minikube` are enough). Ask me questions out loud anytime a mechanism feels fuzzy; that's what this format is for.

## The 10-Level Map

| Level | Tier | Capability |
|------:|------|-------------|
| 1 | Beginner | Why an orchestrator, and the cluster mental model |
| 2 | Beginner | Pods and the declarative loop |
| 3 | Novice | Deployments and ReplicaSets |
| 4 | Novice | Services and stable networking |
| 5 | Intermediate | Config, secrets, namespaces, and resources |
| 6 | Intermediate | Health probes and self-healing |
| 7 | Advanced | Rolling updates, rollbacks, and Ingress |
| 8 | Advanced | Scaling, scheduling, and resource governance |
| 9 | Expert | RBAC, security context, and the operational model |
| 10 | Master | Architecting the platform, and knowing when not to |

---

## Level 1 — Why an Orchestrator, and the Cluster Mental Model

**Capability:** Explain in plain English the gap between `docker run` on one host and running fleets of containers across many machines, know the control-plane/worker-node split, and state honestly when Kubernetes is overkill.

**Concepts in this level's cluster:** the problem orchestration solves; cluster anatomy (control plane vs. worker nodes); the declarative interface via `kubectl`; managed vs. self-managed; the operational tax; when Kubernetes earns its keep vs. when something else wins.

### Teaching

`docker run` on a single machine is simple and honest: you are the only moving part, you know where everything is, and if something breaks you walk over and fix it. The moment you spread containers across many machines, five problems appear simultaneously and none of them has a clean scripting solution: **placement** (which machine runs what, accounting for capacity), **failure** (machines crash, containers OOM, bad deploys restart-loop — something has to watch and react faster than a human), **updates** (shifting traffic to new code without downtime, with the ability to reverse in under a minute), **discovery** (a service's backing container gets replaced and its IP changes — callers need a stable name, not an IP), and **coordination** (all four of the above interact constantly — scheduling affects discovery, failure recovery re-triggers placement — so you need one system holding the whole picture, not four scripts stepping on each other).

Kubernetes is a control system that solves exactly these problems: **scheduling** (you declare needs — this many replicas, this much memory — and a scheduler works out the geography, continuously, not as a one-time deploy), **self-healing** (a continuous loop compares "desired state" to "actual state" and closes any gap — no human needed at 3 a.m.), **rolling updates** (Kubernetes gradually replaces old containers with new ones, stalling if the new version fails a health check, with one-command rollback), and **service discovery** (every logical service gets a stable name; traffic to that name load-balances across whatever is currently healthy, and callers never notice churn behind it).

A cluster has two structurally different layers. The **control plane** is the brain: it stores desired state and makes decisions. It comprises the **API server** (the single front door — every read and write from every component and every human goes through it), **etcd** (the consistent key-value store holding all cluster state — the sole source of truth, whose integrity and backup are the foundation of disaster recovery), the **scheduler** (assigns Pods to nodes), and the **controller-manager** (runs the reconciliation loops behind Deployments, Services, and everything else). The control plane does not run your application containers — it thinks, decides, and stores. **Worker nodes** are the muscle: machines that actually run your containers, each carrying a **kubelet** (the node agent that talks to the control plane, pulls images, starts containers, runs health checks) and a container runtime. Nodes take instructions; they don't make placement decisions. In day-to-day work you essentially never SSH into a node — you interact with the control plane via `kubectl`, and it interacts with nodes on your behalf.

The interface to all of this is **declarative**: you write a manifest (YAML) describing the end state you want and submit it with `kubectl apply`. You do not say "start container X on node Y" — you say "there should be a Deployment named web with 3 replicas of image v2," and a control loop drives reality toward that description, retrying as needed and surfacing failures for you to inspect. This is the single most important operating principle in the whole system — you'll feel its consequences at every level below.

**Managed Kubernetes** (EKS, GKE, AKS, DOKS, etc.) means the cloud provider runs the control plane, its upgrades, and etcd backups for you — the right default for almost everyone. **Self-managed** means you run everything yourself, justified only by regulatory constraints, extreme-scale cost math, or specialized hardware. "Managed" is not "zero ops" — you still own node upgrades, RBAC, secrets, networking decisions, and all application-level concerns.

Kubernetes is not free. It brings a real **operational tax**: a large learning curve (Pods, Deployments, Services, namespaces, RBAC, networking each have their own mental model — teams spend real weeks reaching comfortable productivity), layered networking complexity (Pod network, Service routing, Ingress, sometimes a mesh — each a place to misdiagnose), a version-upgrade cadence you must track, a large security surface, and an observability burden (logs, metrics, events, node health all need tooling).

Kubernetes earns its keep when you have many services that need reliable multi-machine operation with automatic self-healing and rolling updates that would otherwise require significant bespoke tooling; when you're joining a cluster your org already runs (the tax is already paid); or when you have real placement requirements — GPU nodes, availability-zone spread, tenant isolation. It loses to something simpler when: you have one service on modest traffic (a PaaS — Heroku, Render, Railway, Fly.io — or a well-tended VM with Docker Compose gets you deployments and scaling in an afternoon); your workload is event-driven with unpredictable traffic (serverless — Lambda, Cloud Run — pays per invocation and scales to zero for free); you need a production database (use a managed database service, not a Pod); or your product is early-stage and you're not sure it will survive contact with users (the iteration-speed cost of a cluster is real, and you can migrate later). Adopting Kubernetes before you need it is one of the most expensive mistakes a small team makes — a strong engineer says so out loud.

**Prove it:** Write a one-page note that names three concrete problems an orchestrator solves that single-host Docker does not, draws the control-plane-versus-worker-node split, and states one scenario where you would *not* use Kubernetes and what you would use instead.

---

## Level 2 — Pods and the Declarative Loop

**Capability:** Understand the Pod as the smallest deployable unit, write and operate a Pod manifest through the full inspection loop, and grasp why a bare Pod is mortal.

**Concepts in this level's cluster:** the Pod as atomic scheduling unit; what a Pod actually shares (network namespace, volumes); one-container-per-Pod as the default, sidecars/init containers as exceptions; manifest anatomy (`apiVersion`, `kind`, `metadata`, `spec`); the five everyday kubectl verbs (`apply`, `get`, `describe`, `logs`, `exec`); the declarative loop (desired vs. observed state); Pod mortality; Pod phases.

### Teaching

Kubernetes never schedules individual containers — it schedules **Pods**. A Pod is a wrapper around one or more tightly-coupled containers that share a network namespace (same IP, they reach each other on `localhost`, and a port used by one collides with the other exactly like two processes on one machine) and can share mounted volumes. Once the scheduler commits a Pod to a node, every container in it runs on that same node — there's no splitting a Pod across machines. This co-location guarantee is the entire reason the abstraction exists: it's for processes that need near-zero-latency communication or a shared filesystem segment, not general convenience.

The overwhelming common case is **one container per Pod** — treat multi-container Pods as the exception. The legitimate pattern is the **sidecar**: a helper sharing the Pod's lifecycle and network that extends the main container without modifying it (a log shipper, a metrics exporter, a service-mesh proxy). The test for whether two containers belong in one Pod: would you ever want to scale them independently? If yes, they're separate Pods (connected via a Service, next level). **Init containers** are a related but distinct pattern — they run to completion, one after another, before any main container starts, used for setup tasks like waiting on a dependency or running a migration.

A minimal manifest has four top-level fields: `apiVersion` (schema version — `v1` for core objects like Pod, `apps/v1` for Deployments), `kind` (the object type), `metadata` (identity — `name`, and `labels`, which are load-bearing key-value tags other objects use to find this one, not decoration), and `spec` (desired state — for a Pod, dominated by the `containers` list, each needing at least `name` and `image`).

You'll use five kubectl verbs constantly. `kubectl apply -f` is declarative: it submits desired state, creating or updating the object — never issue this like a sequential imperative script, it's idempotent and order rarely matters between independent objects. `kubectl get` reads state (`-o wide` adds node/IP; `-o yaml` dumps the authoritative full object; `-w` watches live). `kubectl describe` is your first debugging stop — it prints spec, status, and critically an **Events** section at the bottom, a timestamped log of everything the cluster has done or noticed about the object (scheduling decisions, image pulls, probe failures). `kubectl logs` streams stdout/stderr (`-f` follows live; `--previous` is essential after a crash — it shows the dead container's output, since default logs show only the current instance); logs vanish forever once a Pod is deleted unless you have log aggregation. `kubectl exec -it ... -- /bin/sh` opens a shell inside a running container for live inspection — it requires the container to actually be running, so it's useless against a crashed one (use `logs --previous` instead there).

The **declarative loop** is the core mental model of the whole system: `kubectl apply` doesn't tell the cluster to "start a container" — it writes a document to etcd (via the API server) saying "a Pod with these characteristics should exist." That's **desired state**. Separately, a continuous **reconciliation loop** compares desired state to **observed state** (what's actually running) and takes action to close any gap — this is what "self-healing" means mechanically. If you manually kill the process inside a container, the kubelet notices the container exited and restarts it, not because you asked in that moment, but because the standing desired state still says it should be running.

This leads to the most important lesson-2 surprise: **a bare Pod does not come back when deleted.** Delete it, or let its node die, and nothing recreates it — because nothing declared that a Pod with that name should *continuously* exist. You declared it once; it ran; it's gone; the desired state that said "exist" was itself removed along with the object. This is correct behavior, not a bug — the flaw would be running bare Pods in production and being surprised. Bare Pods are for learning, debugging, one-shot tasks; everything real goes behind a controller (Level 3's entire subject).

**Pod phases**, seen in the `kubectl get` STATUS column: **Pending** (accepted but not yet scheduled/started — commonly no node fits its needs, or the image is still pulling), **Running** (at least one container up — note this does NOT mean healthy, just running), **Succeeded** (all containers exited 0 — normal for batch/init work), **Failed** (a container exited non-zero and won't self-restart), **Unknown** (node lost contact with the control plane).

**Prove it:** Write and apply a single-container Pod manifest, then exercise the full inspection loop — get, describe, logs, exec — and finally delete the Pod and confirm nothing brings it back, explaining in a sentence why.

---

## Level 3 — Deployments and ReplicaSets

**Capability:** Use a Deployment to keep N replicas alive automatically, scale by editing `replicas`, and read the Deployment → ReplicaSet → Pod ownership chain.

**Concepts in this level's cluster:** the ReplicaSet's single job; the Deployment as the layer you actually use; `ownerReferences` and cascading garbage collection; labels/selectors as the loose-coupling mechanism; the futility of editing a controller-owned Pod; scaling as editing the desired count; self-healing observed live.

### Teaching

A bare Pod's mortality (Level 2) is fixed by wrapping it in a controller whose entire job is counting. A **ReplicaSet** does exactly one thing: ensure that at any moment, exactly N running Pods exist matching a given label selector. Every reconciliation cycle it queries for matching Pods, counts the healthy ones, creates more if short, deletes excess if over. It has zero opinion about what code is running or whether it's healthy in a business sense — narrow focus by design. Think of it as a thermostat: it doesn't care *which* air molecules are warm, only that the reading matches the dial.

You will almost never write `kind: ReplicaSet` directly — you write `kind: Deployment`. A **Deployment** owns one or more ReplicaSets: it holds the Pod template, and when you first apply it, it creates a ReplicaSet, which creates Pods. Names cascade: `my-app-deployment` → `my-app-deployment-<template-hash>` (ReplicaSet) → `my-app-deployment-<hash>-<random>` (Pod). The hash in the ReplicaSet name is derived from the Pod template — change the template (new image, new env var) and the Deployment creates a *new* ReplicaSet with a new hash while scaling the old one to zero. This is the foundation of rolling updates (Level 7).

Kubernetes formalizes parent-child relationships via `ownerReferences` in every child object's metadata — a Pod's `ownerReferences` points to its ReplicaSet, which points to its Deployment. The garbage collector watches this field: delete a Deployment and the cascade proceeds Deployment → ReplicaSet → Pods automatically (override with `--cascade=orphan` if you deliberately want to leave Pods running, which you almost never do).

The mechanism tying it all together is the **label selector** — the same loose-coupling pattern you'll see reused by Services, RBAC-adjacent constructs, and the HPA. A Deployment manifest has labels in two places that **must match**: `spec.selector.matchLabels` (the query the ReplicaSet uses to find "its" Pods) and `spec.template.metadata.labels` (the labels stamped onto every Pod it creates). If these don't match, you get zero managed Pods or a rejected manifest (modern Kubernetes validates this on admission). Selector labels only need to be a subset of template labels — extra labels on the template are fine for humans, monitoring, or a Service to key off.

This explains a classic beginner trap: **editing a Pod that a controller owns is futile.** `kubectl edit pod` on a Deployment-managed Pod might show a change momentarily, but the ReplicaSet's reconciliation loop notices the drift from its stored template and reverts or replaces the Pod — your edit is lost. The mental model: controller-owned Pods are *cattle*, not *pets*. You change the herd's breeding spec (the Deployment), not one animal.

**Scaling** is just editing `spec.replicas` and re-applying (or the imperative shortcut `kubectl scale deployment ... --replicas=N`) — the ReplicaSet controller does the rest within seconds. Scaling down terminates excess Pods essentially arbitrarily among the interchangeable replicas — this interchangeability is exactly why Deployments suit stateless apps and not stateful ones (which want `StatefulSet`, offering stable per-replica identity and storage; `DaemonSet` is the sibling for exactly-one-per-node workloads like log collectors — both named here, not deep-dived).

Watching **self-healing** live is the "aha": apply a 3-replica Deployment, watch with `kubectl get pods -w`, delete one Pod by name in another terminal, and observe it enter Terminating, vanish, and a replacement with a *different* name and IP appear within seconds. This immediately previews Level 4's problem: if replacement Pods get new IPs every time, how does anything else reliably reach this app?

**Prove it:** Convert a bare Pod into a Deployment with three replicas, delete one of its Pods and watch the ReplicaSet recreate it, then scale to five and back to two by editing only the `replicas` field — tracing the Deployment → ReplicaSet → Pod ownership in `kubectl get` output.

---

## Level 4 — Services and Stable Networking

**Capability:** Put a stable, DNS-addressable Service in front of a set of Pods, understand how it tracks healthy backends, and choose the right exposure type.

**Concepts in this level's cluster:** why Pod IPs are ephemeral; what a Service provides (virtual IP, DNS name, load balancing); Endpoints/EndpointSlices and the readiness link; kube-proxy as the enforcement layer; in-cluster DNS naming; Service types (ClusterIP, NodePort, LoadBalancer, ExternalName); the ports trifecta.

### Teaching

Every Pod replacement — crash, scale event, rolling update, node failure — hands out a brand-new IP from the cluster's address pool. If anything hardcodes a Pod IP, it *will* break; the only question is when. A **Service** exists to solve exactly this: it's an object providing (1) a stable virtual IP (**ClusterIP**) that never changes as long as the Service exists, (2) a stable **DNS name** in the format `<service>.<namespace>.svc.cluster.local` (short name `<service>` resolves within the same namespace; cross-namespace calls need at minimum `<service>.<namespace>` — a common gotcha), and (3) load balancing across whichever Pods currently match its label selector and are healthy.

The mechanical link between a Service's declaration and the living set of Pods behind it is the **Endpoints controller**: it watches all Pods, and whenever one appears/disappears it re-evaluates whether the Pod's labels match the Service's selector and whether the Pod is ready. The resulting **Endpoints**/**EndpointSlices** object is the real-time, ground-truth list of `IP:port` pairs currently eligible for traffic — inspect it with `kubectl get endpoints`. Crucially, **readiness gates this list**: a Pod that exists but hasn't passed its readiness check (Level 6) is invisible to the Service. This is the seed of everything rolling updates rely on later.

**kube-proxy** runs on every node and is the enforcement layer: it watches Endpoints and programs kernel-level rules (iptables or IPVS traditionally, eBPF in newer setups) so that a packet destined for the Service's virtual IP gets rewritten to a real Pod IP. It's not a proxy sitting in the data path after setup — it programs the kernel and gets out of the way. Because this happens at layer 4 (TCP/UDP), load balancing is not session-aware by default — two requests from the same client can land on different Pods. If you need affinity, `sessionAffinity: ClientIP` exists but is blunt; real sticky-session logic belongs in an Ingress or service mesh, or better, make your app stateless.

Every cluster runs an in-cluster **DNS** server (typically CoreDNS) that every Pod's `resolv.conf` points to automatically, giving every Service a resolvable name — this is why app configs commonly say `DB_HOST=postgres` rather than an IP.

**Service types** determine reachability. **ClusterIP** (the default, omit `type` to get it) is reachable only inside the cluster — the right choice for the overwhelming majority of internal traffic and a sane security default since nothing is exposed unless you explicitly ask. **NodePort** builds on ClusterIP by additionally opening a fixed port (30000–32767 by default) on every node — useful for bare-metal/dev, a poor production choice (node IPs can change, no smart health-checking, limited port range). **LoadBalancer** builds on NodePort by asking the cloud provider to provision a real external load balancer pointed at it — the straightforward way to expose one service to the internet, but each one is a separate billed cloud resource, so twenty externally-exposed Services means twenty load balancers — expensive and messy (Ingress, Level 7, is the fix). **ExternalName** is a DNS-only alias to an external hostname, rarely used, worth just knowing exists.

The **ports trifecta** trips up beginners: `port` (what other Pods connect to on the Service), `targetPort` (the port the actual container listens on — commonly different from `port`, e.g., expose 80 while the app listens on 8080), and `nodePort` (only for NodePort/LoadBalancer — the port opened on every node).

**Prove it:** Put a ClusterIP Service in front of a multi-replica Deployment, resolve and reach it by its in-cluster DNS name from another Pod, then delete a backing Pod and show that the Service still serves traffic uninterrupted via the remaining replicas.

---

## Level 5 — Configuration, Secrets, Namespaces, and Resources

**Capability:** Externalize config and secrets, partition workloads into namespaces, and set resource requests/limits that drive scheduling and throttling correctly.

**Concepts in this level's cluster:** ConfigMaps (injection paths, update semantics); Secrets (base64 vs. encryption, real protection measures); namespaces (partitioning, namespaced vs. cluster-scoped resources, the `default` trap); ResourceQuota and LimitRange; requests vs. limits; QoS classes preview (Guaranteed/Burstable/BestEffort).

### Teaching

Baking configuration into an image ties that image to one environment and forces a rebuild for every promotion. **ConfigMaps** hold non-sensitive key-value or file-like data, injectable either as **environment variables** (`envFrom`/`configMapKeyRef` — snapshotted at Pod startup; the process never sees a later update without a restart) or as **mounted files** (each key becomes a file under a mount path; the kubelet eventually syncs updates in place without a restart, though your app must itself watch for the file changing — this isn't automatic at the app level, and the exact sync latency is an implementation detail worth checking against your cluster version). The practical rule: if your app reads config once at boot, env vars and files are equivalent (both need a rollout to pick up changes); if it hot-reloads, only mounted files give you the plumbing.

**Secrets** look structurally identical but hold `base64`-encoded values. The central honesty point of this level: **base64 is reversible encoding, not encryption.** Anyone with `kubectl get secret -o yaml` access, or direct etcd access, can trivially decode it — most clusters do not enable encryption at rest by default. Real protection requires layering: (1) **encryption at rest** on the API server (a KMS or local key, a cluster-level config, not a per-Secret toggle), (2) **tight RBAC** so only ServiceAccounts/humans who need a Secret can `get`/`list`/`watch` it, (3) an **external secrets manager** (Vault, AWS/GCP Secrets Manager) storing the real value outside the cluster and injecting a reference or short-lived token instead, (4) never logging Secret values, and (5) never committing Secret manifests to git (use sealed-secrets, SOPS, or CI injection). Between env vars and mounted files for Secrets specifically, **mounted files are safer** — env vars leak into child-process environments, `/proc/<pid>/environ`, and crash dumps; files live in a `tmpfs` mount, inaccessible outside the reading process.

A **namespace** is a logical partition scoping names (unique within a namespace, not across), access control, and quotas — split by environment, team, or application, or some mix. Everything you create should specify a namespace explicitly; the **`default` namespace trap** is real — quick experiments land there and, unaddressed, accumulate with no quota enforcement and loose RBAC. Not everything is namespaced: Pods, Deployments, Services, ConfigMaps, Secrets, ServiceAccounts, Roles, ResourceQuotas, and PersistentVolumeClaims are namespaced; Nodes, PersistentVolumes, ClusterRoles/ClusterRoleBindings, Namespaces themselves, and StorageClasses are cluster-scoped. This matters directly for RBAC (Level 9): a Role only grants access within its own namespace; cluster-scoped resources need a ClusterRole.

**ResourceQuota** caps a namespace's aggregate consumption (total CPU/memory requests/limits, object counts) so no one team can starve others sharing a cluster; **LimitRange** sets default and max per-container values so containers that forget to set requests/limits still get sane ones injected.

**Resource requests and limits** are the scheduling-and-runtime contract every container should declare. CPU is expressed in millicores (`250m` = a quarter core) and is *compressible* — exceed the limit and you're throttled, not killed. Memory is in bytes (`Mi`/`Gi`) and *incompressible* — exceed the limit and the kernel's OOM handler kills the container outright (`OOMKilled`). **Requests are the scheduler's currency**: placement decisions are based on the sum of requested (not actually used) resources versus a node's allocatable capacity — a node can sit at 10% real usage and still be "full" from the scheduler's point of view if requests already sum to capacity. **Limits are the runtime ceiling**, enforced via cgroups after placement. The gap between request and limit is burst room — this is the seed of the **QoS classes** (fully covered in Level 8): **BestEffort** (no requests/limits set at all — evicted first under pressure), **Burstable** (request below limit on at least one container), **Guaranteed** (every container's request equals its limit — most protected, but note the hidden cost: no burst headroom means a legitimate traffic spike triggers throttling or OOM even when the node has spare capacity to give).

Three concrete failure modes justify setting these deliberately: noisy-neighbor starvation (no limits → one container consumes all CPU on a node), unschedulable surprises (no requests → the scheduler under-accounts and overloads nodes silently), and surprise OOMKills (no memory limit → a leak runs unchecked until the *node* itself runs out, causing a wider eviction cascade instead of one targeted kill).

**Prove it:** Deploy an app in a dedicated namespace that reads non-sensitive settings from a ConfigMap and a credential from a Secret (one as an env var, one as a mounted file), set CPU and memory requests and limits on the container, and explain in writing why the Secret is not actually encrypted by default and what you would do about it.

---

## Level 6 — Health Probes and Self-Healing

**Capability:** Configure liveness, readiness, and startup probes correctly, and diagnose the classic probe failure modes.

**Concepts in this level's cluster:** the kubelet as probe runner; probe mechanisms (httpGet/tcpSocket/exec); the shared parameters (initialDelaySeconds, periodSeconds, timeoutSeconds, failureThreshold, successThreshold); liveness (restart trigger); readiness (traffic gate, tied to Endpoints); startup (boot grace period); shallow vs. deep checks; the readiness-to-endpoints propagation chain.

### Teaching

Self-healing (Level 3) is only as smart as the cluster's definition of "healthy," and that definition comes entirely from **probes**, run directly by the **kubelet** on each node. There are three kinds, and they answer three genuinely different questions with two genuinely different consequences. Every probe uses one of three mechanisms: **httpGet** (a 2xx–3xx response passes; anything else, including timeout, fails — the common case for web apps), **tcpSocket** (a successful connection passes — for non-HTTP services like databases), or **exec** (exit code 0 passes — the escape hatch, but costly at high frequency since it spawns a process each check). Every probe shares five tunable parameters: `initialDelaySeconds` (wait before the first check), `periodSeconds` (check interval, default 10), `timeoutSeconds` (how long to wait for a response before counting a failure — default 1 second, dangerously short for anything doing real work), `failureThreshold` (consecutive failures before acting, default 3), and `successThreshold` (consecutive passes to reset — must be 1 for liveness/startup, tunable for readiness to prevent flapping).

The **liveness probe** answers "is this container wedged?" On repeated failure, the kubelet kills and restarts it — same as if the container had crashed on its own. Liveness must be **shallow** and check only the app's own process — never a downstream dependency. If it checks a database and the database goes down, every replica fails liveness simultaneously, all restart simultaneously, and you've turned a ten-second downstream blip into an extended total outage. This is one of the single most destructive misconfigurations in Kubernetes operations.

The **readiness probe** answers a completely different question: "can this Pod take traffic *right now*?" On failure, the kubelet updates the Pod's condition and the Endpoints controller removes it from every Service's endpoint list — **the container is not killed and keeps running**; it just silently drops out of rotation until it passes again. This is correct for warm-up (loading a cache), transient dependency failure, voluntary shedding during graceful shutdown, or backlog draining. Readiness can reasonably be **deeper** than liveness — checking a database connection is fine here, because "can't reach the DB" legitimately means "shouldn't get traffic."

The **startup probe** solves the slow-boot problem that a fixed `initialDelaySeconds` can't handle well: while a startup probe is configured, both liveness and readiness are suppressed until it passes once. Its effective max boot window is `failureThreshold × periodSeconds` (e.g., 30 × 10s = 300 seconds). Without it, you either kill a legitimately-still-booting app with a liveness probe that fires too early, or waste time padding `initialDelaySeconds` defensively for every fast-booting instance too.

The **readiness-to-Endpoints link is the conceptual heart of this level**: propagation runs kubelet → API server (Pod condition updated) → Endpoints controller (recomputes the Service's Endpoints, moving the Pod's IP to `notReadyAddresses`) → kube-proxy on every node (reprograms routing rules). This isn't instantaneous — typically under a second or two in a healthy cluster, longer under load — which is exactly why graceful shutdown sequences add a brief `preStop` delay: there's a real window between "Pod starts shutting down" and "every kube-proxy has actually stopped routing to it."

The two classic failure modes to be able to diagnose on sight: a **too-aggressive liveness probe** (too-short timeout or too-low failureThreshold) kills a healthy-but-momentarily-slow app repeatedly, producing `CrashLoopBackOff` with escalating backoff delays even though nothing is actually wrong — the fix is raising `timeoutSeconds` above your measured P99 response time with headroom, and never letting liveness touch a dependency. A **missing or misconfigured readiness probe** means Pods are treated as ready the instant their container starts — seconds after launch, long before the app can actually serve — so traffic hits Pods mid-boot or mid-cache-warm and produces intermittent, maddening errors. Both distinctions matter concretely at Level 7: it's the readiness probe specifically that makes rolling updates safe.

**Prove it:** Add all three probe types to a real app, then deliberately misconfigure the liveness probe to trigger a restart loop and observe it, and separately fail the readiness probe to watch the Pod drop out of its Service's endpoints without restarting — then fix both and explain the distinct job of each probe.

---

## Level 7 — Rolling Updates, Rollbacks, and Ingress

**Capability:** Drive a zero-downtime rolling update, tune its safety knobs, roll back cleanly, and route multiple Services through one Ingress with TLS.

**Concepts in this level's cluster:** the Deployment update lifecycle; maxSurge/maxUnavailable; readiness as the rollout safety gate; rollout observability and control (status/pause/resume/history/undo); Recreate vs. RollingUpdate strategies; Ingress and why it exists; the inert-Ingress gotcha (controller required); Gateway API as the emerging successor.

### Teaching

When you change a Deployment's Pod template — new image tag, new env var, new resource limit — the controller doesn't patch the existing ReplicaSet; it creates a brand-new one with the updated template hash and conducts a gradual handoff: scale the new ReplicaSet up by an increment, and only once those new Pods report **Ready** does it scale the old ReplicaSet down by a matching increment, alternating until the transition completes. The old ReplicaSet isn't deleted — it's kept at zero replicas holding its template, which is exactly your rollback target (`revisionHistoryLimit` controls how many past revisions are retained, default 10).

Two fields control the pace and safety of this handoff. **`maxSurge`** caps how many Pods above the desired count may exist at once (higher = faster rollout, more temporary resource use). **`maxUnavailable`** caps how many Pods below the desired count may be not-Ready at once (higher = faster, but more capacity dip). A common conservative production default is `maxSurge: 1, maxUnavailable: 0` — always scale up first, never sacrifice live capacity; the faster default (25%/25%) trades safety for speed. Setting both to zero is invalid — no progress would be possible.

**Readiness is the entire safety mechanism here** — this is the direct payoff from Level 6. The controller only counts a Pod as advancing the rollout once it's Ready, not merely running. Deploy a broken image and the new Pods start, fail their readiness probe, and sit not-Ready — the controller refuses to scale the old ReplicaSet down further (that would violate `maxUnavailable`), so **the rollout stalls** rather than replacing all healthy capacity with broken capacity. Without a readiness probe at all, Pods are considered Ready the instant their container starts, and a broken rollout will happily replace everything with garbage.

You control and observe a rollout with a small set of commands: `kubectl rollout status` streams progress and blocks until success/failure (usable as a CI gate), `rollout pause`/`resume` freeze and release mid-flight (useful for a manual canary check), `rollout history` lists retained revisions, and `rollout undo` (optionally `--to-revision=N`) rolls back — itself just another readiness-gated rollout, scaling the old template back up. `progressDeadlineSeconds` (default 10 minutes) auto-flags a stalled rollout as failed if it makes no progress within the window.

**`strategy.type: Recreate`** kills all Pods before starting any new ones — an intentional downtime window, appropriate only when two versions genuinely cannot coexist (a breaking schema migration, a singleton process). Blue-green and canary are patterns layered on top of these primitives (toggling a Service selector between two Deployments, or running a small second Deployment sharing a Service) — not built-in strategy types, and out of this lesson's deep scope. Also worth internalizing as a pitfall: `rollout undo` restores the Deployment's compute-layer spec only — it does **not** touch a database migration or any external state a bad deploy already applied.

**Ingress** exists because a LoadBalancer-per-Service is expensive and ignores the rich semantic structure of HTTP. An **Ingress** object declares host- and path-based routing rules and TLS termination across multiple Services from one entry point — one load balancer, one IP, one certificate. TLS is decrypted at the Ingress (the cert lives in a Secret referenced by the Ingress spec) so backends receive plain HTTP.

The **inert-Ingress gotcha** is the single most common first-timer trap: an Ingress object is pure declared intent — the API server stores it and does nothing further unless an **Ingress controller** (NGINX-based, cloud-native, etc.) is actually running in the cluster watching for Ingress objects. Without one, the Ingress is valid YAML with zero effect on traffic, and no error surfaces on the object itself. The `ingressClassName` field (referencing a registered `IngressClass`) is how you bind an Ingress to a specific controller — install and confirm the controller and its class *first*, then create Ingress objects.

**Gateway API** is the evolving, role-oriented successor — splitting routing configuration across GatewayClass/Gateway/HTTPRoute objects scoped to different operational roles (infrastructure provider, cluster operator, app developer), better suited to multi-team clusters. Ingress remains dominant in most production clusters today; check current maturity of your controller's Gateway API support before betting on it for a new deployment.

**Prove it:** Perform a zero-downtime rolling update on a running service with tuned surge/unavailable settings, deploy a deliberately broken image and watch readiness stall the rollout, roll back to the good revision, and route two Services behind a single Ingress with host- or path-based rules and TLS — confirming a controller is present.

---

## Level 8 — Scaling, Scheduling, and Resource Governance

**Capability:** Configure CPU-driven autoscaling correctly, reason about how the scheduler places Pods, and diagnose Pending Pods from events.

**Concepts in this level's cluster:** the HorizontalPodAutoscaler control loop; why CPU% depends on accurate requests; the metrics pipeline (metrics-server, custom metrics); pod autoscaling vs. cluster autoscaling vs. VerticalPodAutoscaler; the scheduler's filter-then-score model; taints/tolerations; affinity/anti-affinity; QoS classes and eviction order (full treatment); diagnosing Pending.

### Teaching

Capacity should track demand the way cruise control tracks a target speed. The **HorizontalPodAutoscaler (HPA)** is a controller, just like the Deployment controller: every sync cycle (roughly every 15 seconds) it fetches a metric, computes `desiredReplicas = ceil(currentReplicas × (currentMetric / targetMetric))`, clamps to your `minReplicas`/`maxReplicas`, and writes the new count back to the target Deployment — it never touches Pods directly, it just sets the replica field and lets the existing ReplicaSet machinery do the rest. It rounds up (`ceil`) deliberately, to avoid under-provisioning from rounding. **Stabilization windows** prevent thrashing: scale-down waits for sustained low utilization (minutes, by default) before removing replicas, while scale-up is more aggressive by design, since overload is more dangerous than mild over-provisioning.

The single most important mechanical fact in this level: **CPU utilization percentage is computed as `usage / request`** — it is entirely relative to the resource request you set (Level 5), not to actual node capacity. Set the request too low and the HPA sees phantom high utilization and pegs replicas at max; set it far too high and it sees low utilization and never scales out even under real load; set no request at all and the denominator is undefined and CPU-based scaling simply cannot function. Calibrating requests accurately isn't optional — it's the speedometer the whole loop depends on.

The metrics pipeline needs to exist and be healthy: **metrics-server** scrapes kubelets and serves the CPU/memory numbers both `kubectl top` and the HPA need — if `kubectl top pods` errors, HPA is frozen. Scaling on application-level signals (queue depth, request rate) needs a custom metrics adapter bridging your monitoring system into the Custom Metrics API; the HPA formula applies identically once such a metric is registered.

Distinguish three related but different levers. **HPA** (pod-level) adds/removes replicas of a workload. **Cluster Autoscaler** (node-level) adds/removes whole nodes — it watches for Pods stuck Pending due to lack of capacity and asks the cloud to provision more, or drains and removes underused nodes. These cooperate: HPA adds replicas → they go Pending because the cluster is full → CA provisions a node → they schedule; load drops → HPA removes replicas → node empties → CA removes it. **VerticalPodAutoscaler (VPA)** is a third, separate lever operating on a different axis entirely — right-sizing an individual Pod's own requests/limits over time rather than changing replica count; it's typically kept separate from HPA to avoid the two fighting over the same metric.

The **scheduler** assigns every new Pod to a node in two phases. **Filtering** eliminates nodes that cannot satisfy hard requirements — most fundamentally, whether allocatable capacity minus already-reserved requests can fit this Pod's requests, plus taint/toleration and required-affinity constraints. **Scoring** ranks the surviving candidates by spreading across nodes/zones, balancing utilization, and preferring nodes with the image already cached, among other signals; the highest score wins. Critically, the scheduler reasons entirely in terms of **requests**, never actual runtime usage — a node with 3.9 of 4 CPU already *requested* fails the filter for a new 0.2-CPU-request Pod even if every existing Pod is idle. This is a deliberate reservation-based guarantee, not a best-effort guess.

A **taint** on a node repels Pods lacking a matching **toleration** — `NoSchedule` blocks new Pods only; `NoExecute` also evicts existing untolerating Pods. Think "members only" sign (taint) and membership card (toleration) — holding the card removes the barrier but doesn't force placement there; pair a toleration with `nodeAffinity`/`nodeSelector` to actually target the node. **Affinity/anti-affinity** are richer than taints — expressible as preferences (`preferredDuringSchedulingIgnoredDuringExecution`, soft) or requirements (`requiredDuringSchedulingIgnoredDuringExecution`, hard). `nodeAffinity` targets node labels; `podAntiAffinity` (the more common of the pod-targeting pair) targets co-location with other Pods — the canonical use is spreading replicas across nodes so one node failure doesn't take the whole service down. Be careful with *required* anti-affinity at scale: it caps your maximum schedulable replicas at the number of distinct topology buckets (3 nodes means never more than 3 replicas with required hostname anti-affinity) — prefer *preferred* unless you have a genuine hard requirement. **Topology spread constraints** are the more modern, ergonomic way to express spread with an explicit allowed skew, without hand-writing per-Pod anti-affinity rules.

**QoS classes**, fully assembled from Level 5's foundation, are derived — never set directly — from a Pod's requests/limits, and they determine **eviction order** when a node comes under memory pressure: **Guaranteed** (every container's request equals its limit — last evicted, most predictable), **Burstable** (a request set below the limit on at least one container — can burst when the node has room, evicted after BestEffort), **BestEffort** (no requests/limits at all — evicted first, often with no OOM-killer grace period). If you deploy something with no resources block "because it works in dev," you have implicitly told Kubernetes to sacrifice it first under any stress.

**Diagnosing a Pending Pod** is a core operational skill, and it is almost always a thirty-second job if you read the right thing: `kubectl describe pod` and scroll to Events for a `FailedScheduling` message. Common causes and their literal event text: "Insufficient cpu/memory" (no node's spare requested capacity fits this Pod), "node(s) had untolerated taint" (missing toleration), "didn't match pod affinity/anti-affinity rules" (an unsatisfiable required rule), "exceeded quota" (a ResourceQuota blocks it). Guessing — redeploying, deleting, scaling — without reading the event first is the mistake to avoid.

**Prove it:** Configure a HorizontalPodAutoscaler driven by CPU on a load-tested app and watch it scale out and back in, then use a taint/toleration or anti-affinity rule to control placement, and finally create an intentionally unschedulable Pod and diagnose the `Pending` cause from events.

---

## Level 9 — RBAC, Security Context, and the Operational Model

**Capability:** Design least-privilege access, harden workloads at the Linux level, and read the cluster's live signals (phases, events, termination reasons) fluently under pressure.

**Concepts in this level's cluster:** RBAC (Roles/ClusterRoles, RoleBindings/ClusterRoleBindings, ServiceAccounts, least privilege, `auth can-i`); the `default` ServiceAccount trap; token automounting; securityContext (runAsNonRoot, readOnlyRootFilesystem, allowPrivilegeEscalation, dropped capabilities, seccomp); Pod Security admission; reading Pod phases and the four core failure statuses; graceful termination (preStop, terminationGracePeriodSeconds); PodDisruptionBudget.

### Teaching

Every request to the API server passes through authentication (who are you?), authorization (are you allowed?), admission control (should this specific object be accepted?), validation, and persistence. **RBAC** is the standard authorization layer. A **Role** lives in a namespace and declares allowed verbs (`get`, `list`, `watch`, `create`, `update`, `patch`, `delete`) on resources within that namespace only — it never crosses namespace boundaries. A **ClusterRole** is structurally identical but cluster-scoped: it can grant permissions across all namespaces and on cluster-scoped resources (nodes, PersistentVolumes) that don't belong to any namespace — because of this reach, grant ClusterRoles sparingly. A **RoleBinding** attaches a Role (or, scoped down, a ClusterRole) to subjects — users, groups, or **ServiceAccounts** (the identity a Pod authenticates to the API server as; RBAC is granted to ServiceAccounts, not directly to workloads). A **ClusterRoleBinding** does the cluster-wide equivalent.

The **`default` ServiceAccount trap**: every namespace auto-creates a `default` ServiceAccount, and any Pod that doesn't specify one gets it. This is safe as long as `default` has no bindings — but a shortcut someone took under time pressure (`clusterrolebinding ... --clusterrole=cluster-admin --serviceaccount=ns:default`) turns every future Pod in that namespace into a loaded gun: any compromised container inherits cluster-admin. Discipline: a named ServiceAccount per workload, granted only what it demonstrably needs, `default` left empty. Every Pod also mounts a ServiceAccount token by default at a fixed path — if a workload never calls the API, set `automountServiceAccountToken: false` on both the ServiceAccount and Pod spec to shrink blast radius. Always **verify, don't assume**: `kubectl auth can-i <verb> <resource> --as system:serviceaccount:<ns>:<sa>` returns yes/no; `--list` enumerates everything a subject can do. Re-run these after any RBAC change, checking both what should be allowed and what should be denied. Wildcards (`verbs: ["*"]`, `resources: ["*"]`) are the RBAC equivalent of a master keycard — avoid them in application-level bindings.

**securityContext** operates at a different, orthogonal layer — not what the Kubernetes API allows, but what the container process can do on the Linux host. `runAsNonRoot: true` (refuse to start if the image's default user is root) paired with `runAsUser: <uid>` is basic hygiene — many kernel vulnerabilities are only exploitable as root. `readOnlyRootFilesystem: true` mounts the container's root filesystem read-only — one of the highest-value, lowest-cost hardening moves available, since a compromised process can't write malware or a backdoor to disk (mount `emptyDir` volumes for the specific paths — `/tmp`, etc. — an app legitimately needs to write). `allowPrivilegeEscalation: false` blocks a process from gaining more privilege than its parent via setuid/setgid. **Dropping Linux capabilities** (`capabilities.drop: [ALL]`, then adding back only what's genuinely needed, e.g. `NET_BIND_SERVICE`) applies the same drop-all-then-add-minimum discipline to root's individually-decomposed powers. **Seccomp**'s `RuntimeDefault` profile blocks a set of known-dangerous syscalls at low friction and is a reasonable default for most workloads.

Individual securityContext fields only matter if actually set — **Pod Security admission (PSA)** is the built-in mechanism that enforces one of three profiles at the namespace level via labels: **privileged** (unrestricted, for infra namespaces), **baseline** (blocks known privilege-escalation paths but still permits root), **restricted** (enforces non-root, read-only root filesystem, dropped capabilities, no escalation, seccomp — the target for security-sensitive workloads). `enforce`/`warn`/`audit` labels let you roll this out safely — warn and audit first to see what would break, then enforce.

Reading the cluster fluently under incident pressure means recognizing **Pod phases** (Pending, Running, Succeeded, Failed, Unknown) and, more usefully, the specific statuses and their **first diagnostic step** — this is the operational reflex that separates an operator from someone who can only redeploy and hope:

- **CrashLoopBackOff** — container keeps crashing; kubelet restarts with exponential backoff. First step: `kubectl logs <pod> --previous` (the dead instance's logs, not the current one). Exit code 137 = SIGKILL (often OOM or a liveness kill); 143 = SIGTERM.
- **ImagePullBackOff** — image can't be fetched; container never started, so no logs exist at all. First step: `kubectl describe pod` and read the Events section — the message is explicit (wrong name/tag, missing/expired pull secret, unreachable registry).
- **OOMKilled** — exceeded its memory *limit*; the kernel's OOM handler killed it. This is a per-container limit problem, never a node-memory problem — a node can have 500 GiB free and still OOMKill a container over its 256Mi limit. First step: `kubectl describe pod`, confirm the reason and the configured limit, then decide whether the limit is too tight or the app leaks.
- **Evicted** — the node reclaimed resources under pressure (memory/disk), taking Pods in QoS order (BestEffort first). First step: `kubectl describe node`, check Conditions for `MemoryPressure`/`DiskPressure`, and check whether affected Pods were BestEffort.

`kubectl describe pod` is the single most useful diagnostic surface overall — its Events section is where the cluster narrates exactly what happened, in order, with timestamps.

**Graceful termination** follows a fixed sequence: the Pod is pulled from Service Endpoints immediately (new traffic stops routing to it) → a **preStop** hook runs if defined (letting the app drain) → SIGTERM is sent to the main process → the kubelet waits up to `terminationGracePeriodSeconds` (default 30s — a maximum, not a fixed wait; the app can exit early) → if anything's still running, SIGKILL forcibly ends it. Common failures: an app that ignores SIGTERM and always gets SIGKILL'd (fix: handle the signal, drain in-flight work, exit cleanly); a grace period shorter than actual drain time for long-poll clients or in-flight batch work (fix: raise the period to match); or a `preStop` sleep mistaken for a substitute for SIGTERM handling — the hook runs concurrently with SIGTERM delivery, it doesn't delay it.

A **PodDisruptionBudget (PDB)** caps how many replicas may be voluntarily disrupted at once — node drains, cluster upgrades, `kubectl drain` — as opposed to involuntary disruption (hardware failure), which a PDB cannot and does not constrain. `minAvailable: 1` means a drain will block after evicting Pods down to that floor until a replacement is scheduled and ready. Without a PDB, `kubectl drain` can evict every replica of a service simultaneously if they all happen to sit on one node — a real, common incident. Pairing a PDB with the anti-affinity rules from Level 8 (so fewer replicas ever land on one node in the first place) is the standard defense in depth.

**Prove it:** Create a ServiceAccount with a least-privilege Role bound to a single namespace and verify with `kubectl auth can-i` that it can do exactly what it should and nothing more, harden a Deployment with a non-root read-only securityContext, and write a short runbook mapping CrashLoopBackOff, ImagePullBackOff, OOMKilled, and Evicted to their first diagnostic step.

---

## Level 10 — Architecting the Platform, and Knowing When Not To

**Capability:** Trace a request through the entire control plane and node stack, make a defensible managed-vs-self-managed call, and name when the right answer is not to use Kubernetes at all.

**Concepts in this level's cluster:** the full control-plane anatomy (API server pipeline, etcd, scheduler, controller-manager); node components (kubelet, kube-proxy/eBPF, container runtime/CRI); extension points (CNI, CSI, cloud-controller-manager); the complete request-flow narrative; managed vs. self-managed build-vs-buy; the Kubernetes-vs-not-Kubernetes decision; platform-level concerns (GitOps, multi-tenancy, upgrade/version-skew discipline, disaster recovery).

### Teaching

At this level you stop memorizing kubectl flags and reason about the whole machine. The **API server** is the single front door — every read, write, and watch passes through its pipeline: **authentication** (multiple methods tried in a chain — certs, bearer tokens, ServiceAccount tokens), **authorization** (RBAC by default), **admission control** (mutating admission can modify an object — inject a sidecar, default a label — validating admission can only approve or reject; Pod Security admission lives here), **validation** against schema, and **persistence** to etcd, after which a **watch event** broadcasts to any component that registered interest — this is how the scheduler and controllers learn of new work without polling.

**etcd** is the consistent, distributed key-value store holding *all* cluster state — every Deployment, Pod, Service, Secret, RBAC binding, node registration. "Consistent" means every read returns the most recently committed write, a guarantee the scheduler depends on to make safe placement decisions. Losing etcd without a backup means losing the cluster's memory entirely — manifests in git can recreate desired objects, but history, secrets, and runtime state are gone. Backup and *tested restore* are non-negotiable; this is exactly the specialized operational burden managed Kubernetes takes off your plate.

The **scheduler** watches for Pods with no `nodeName` and, for each, runs filtering (eliminate infeasible nodes) then scoring (rank survivors) as covered in Level 8 — it only ever writes a placement decision, never starts a container itself. The **controller-manager** is one binary running many independent reconciliation loops concurrently — the Deployment controller, ReplicaSet controller, Service/Endpoints controller, and more, each watching one resource type and taking action to close desired-vs-observed gaps. This is the reconciliation pattern from Level 2, running at cluster scale across every built-in resource type.

On each worker node, the **kubelet** does two things: it watches for Pods assigned to its node and instructs the container runtime (via the **CRI** — Container Runtime Interface, implemented by containerd or CRI-O; Docker was removed as a runtime option because its own API wasn't CRI-native) to pull images and start containers, translating the Pod spec's volumes, env vars, and securityContext into runtime instructions; and it runs your configured health probes, acting as the literal enforcement arm of Level 6's liveness/readiness/startup behavior. **kube-proxy** (or its eBPF-based successors, such as those in Cilium) watches Service/Endpoints changes and programs kernel routing so a Service's virtual IP actually reaches a real, healthy Pod — the mechanism underneath everything in Level 4.

Three **extension points** are where Kubernetes deliberately stops being a complete solution and hands off to pluggable infrastructure: **CNI** (Container Network Interface — assigns Pod IPs and connects Pods across nodes; Flannel, Calico, Cilium, and cloud-native variants all implement it differently, affecting performance, policy enforcement, and observability), **CSI** (Container Storage Interface — lets external storage systems provision and attach volumes via PersistentVolume/PersistentVolumeClaim abstractions), and **cloud-controller-manager** (the piece that makes `type: LoadBalancer` actually provision a real cloud load balancer and keeps node inventory synced with the cloud).

The **full request-flow narrative**, worth being able to recite from memory: `kubectl apply` sends a request to the API server, which authenticates/authorizes/admits/validates/persists it to etcd and broadcasts a watch event → the Deployment controller creates a ReplicaSet → the ReplicaSet controller creates unscheduled Pod objects (pure desired-state documents, `nodeName: ""`) → the scheduler filters and scores nodes and writes a `nodeName` → the kubelet on that node pulls the image, starts the container, applies securityContext → the kubelet reports Running and begins probing → readiness passes, the Endpoints controller adds the Pod's IP to the Service's EndpointSlice → kube-proxy on every node reprograms routing → a client request to the Service's DNS name resolves to the ClusterIP, is intercepted by the kernel, and forwarded to the Pod. None of this is magic; every link is independently observable and debuggable.

The **build-vs-buy** decision on the control plane itself: **managed Kubernetes** (EKS, GKE, AKS) means the provider operates etcd, upgrades the API server, patches vulnerabilities, and ensures control-plane HA — the right default for the overwhelming majority of teams, since self-managing etcd well (sizing, backup, tested restores, careful version-skew-aware upgrades) is a genuinely specialized discipline. Self-managing is justified only by true air-gapped/regulatory requirements, extreme-scale cost math done rigorously, or building a Kubernetes platform as your actual product — not by preference or technical pride.

The bigger question sits above that one entirely: **should you be using Kubernetes at all?** Managed offerings reduce the cost of running Kubernetes; they don't eliminate the cost of *using* it — the learning cliff, the verbose configuration, the class of mistakes (a forgotten readiness probe, a miscalibrated request) that cause real incidents. Signals it's warranted: multiple services with independent deploy lifecycles, real need for fine-grained per-service autoscaling, complex inter-service networking needing policy enforcement, a dedicated team that owns the cluster as a product, or genuine multi-tenancy/regulatory needs a PaaS can't satisfy. Signals you jumped early: a team under roughly eight engineers with fewer than five production services, engineers spending more time on cluster config than product features, a cluster running at low utilization because the overhead of minimum-viable deployments swamps actual load, or — the tell that matters most — you reached for it because it's what "serious" companies use rather than because a concrete operational problem demanded it. This is a common and expensive failure mode; naming it clearly out loud is a mark of seniority, not a lack of ambition.

Once you are running it, several concerns become platform-level, not feature-level. **GitOps** treats a Git repository as the single source of truth for desired cluster state, with an agent (Flux, ArgoCD) continuously reconciling the cluster to match it — every change reviewed and auditable, rollback is `git revert`, and manual `kubectl` edits become visible drift the agent corrects away (a real pitfall: an uncommitted incident hotfix silently vanishes on the next sync — establish a fast-PR path instead of bypassing git). **Multi-tenancy**: namespaces alone provide only a basic partition — a compromised Pod can, by default, reach other namespaces over the network and read loosely-guarded Secrets; real isolation needs network policies, tight RBAC, and restricted Pod Security admission, and when trust levels differ enough, separate clusters may be the right (if operationally heavier) answer. **Upgrade discipline**: Kubernetes ships new minor versions a few times a year and supports only a few concurrently; **version skew** rules require control-plane components to stay within one minor version of each other and kubelets within two — upgrades follow a defined sequence and treating them as routine, tested, planned operations (not emergencies) is the discipline that prevents surprises. **Disaster recovery** means both restoring control-plane state (etcd backup, *tested* restore — an untested backup has no proven value) and restoring workload state (manifests are reconstructible from git if you practice GitOps, but any data in PersistentVolumes needs its own storage-layer backup — managed control planes do not automatically cover this for you).

Beyond this guide's scope, three frontiers extend "operating" into "extending": a **service mesh** (Istio, Linkerd, Cilium) adds mTLS and fine-grained traffic control once you have enough services that cross-service security and traffic shaping become a real operational problem, not a default; **Operators** are controllers you write yourself to encode the operational knowledge of a stateful system (a database, a queue) as Kubernetes-native automation; **multi-cluster management** (Cluster API, fleet tooling) treats clusters themselves as declarative resources for teams running dozens of them. Each is its own deep discipline, built on everything above.

**Prove it:** Write a one-page architecture note that traces a request from `kubectl apply` through API server, etcd, scheduler, controller-manager, kubelet, and kube-proxy to a running Pod; makes an explicit managed-vs-self-managed recommendation for a stated scenario with operational-cost reasoning; and names one scenario where the correct answer is to not use Kubernetes at all and what to use instead.

---

## Glossary

- **Admission control** — API server pipeline stage after authn/authz, before persistence; can reject or mutate objects. Pod Security admission enforces privileged/baseline/restricted standards here.
- **Affinity / Anti-affinity** — Scheduling rules attracting/repelling Pods to/from nodes or other Pods; required (hard) or preferred (soft).
- **API server** — The single front door to the cluster; authenticates, authorizes, admits, validates, and persists every object to etcd.
- **apply (kubectl apply)** — The declarative command submitting a manifest; creates or updates, letting reconciliation close the gap.
- **Base64 (Secrets)** — Reversible encoding used for Secret data by default — not encryption.
- **BestEffort** — QoS class with no requests/limits set; evicted first under pressure.
- **Burstable** — QoS class with requests below limits on at least one container.
- **CNI** — Plugin standard providing Pod networking (IP assignment, cross-node Pod connectivity).
- **Cluster** — A set of machines run as one logical system: control plane + worker nodes.
- **Cluster autoscaler** — Adds/removes whole nodes based on scheduling demand; distinct from HPA.
- **ClusterIP** — Default Service type; internal-only virtual IP and DNS name.
- **ClusterRole / ClusterRoleBinding** — RBAC objects operating cluster-wide rather than per-namespace.
- **ConfigMap** — Non-sensitive key-value/file config, injectable as env vars or mounted files.
- **Container runtime (CRI)** — Software (containerd, CRI-O) that starts/stops containers, driven by the kubelet via CRI.
- **Control plane** — API server, etcd, scheduler, controller-manager — the cluster's brain; stores desired state and drives reconciliation.
- **Controller-manager** — Runs the reconciliation loops behind Deployments, ReplicaSets, Services, etc.
- **CrashLoopBackOff** — Container repeatedly crashing; kubelet restarts with exponential backoff. First step: `logs --previous`.
- **CSI** — Plugin standard letting external storage systems provision/attach volumes.
- **Declarative model** — Describe desired end state; the system continuously reconciles reality toward it.
- **Deployment** — Primary controller for stateless workloads; owns a Pod template, manages a ReplicaSet, orchestrates rollouts/rollbacks.
- **describe (kubectl describe)** — Prints an object's detailed state plus its Events — the first debugging stop.
- **DNS (in-cluster)** — CoreDNS-provided resolution giving every Service a name like `<svc>.<ns>.svc.cluster.local`.
- **Endpoints / EndpointSlices** — Live list of healthy Pod addresses backing a Service, gated by readiness.
- **etcd** — Consistent distributed key-value store; sole source of truth for all cluster state.
- **Eviction** — Terminating Pods to reclaim node resources under pressure, ordered by QoS class.
- **Evicted** — Pod status: node reclaimed resources and terminated it.
- **exec (kubectl exec)** — Runs a command inside a running container.
- **Gateway API** — Role-oriented successor to Ingress; check current maturity per implementation.
- **GitOps** — Git repo as source of truth for cluster state; an agent reconciles the cluster to match it.
- **Guaranteed** — QoS class where every container's request equals its limit; most protected from eviction.
- **HorizontalPodAutoscaler (HPA)** — Adjusts replica count based on a metric relative to resource requests.
- **ImagePullBackOff** — Image couldn't be fetched; retried with backoff. First step: read Events.
- **Ingress** — Declares host/path HTTP routing and TLS termination across Services; inert without a controller.
- **Ingress controller** — The running component (NGINX-based, cloud-native, etc.) that enacts Ingress rules.
- **Init container** — Runs to completion before a Pod's main containers start; used for setup tasks.
- **kubectl** — CLI for the API server; applies manifests, inspects/manipulates objects.
- **kubelet** — Node agent; starts containers via the runtime, runs probes, reports status.
- **kube-proxy** — Programs node routing rules so Service virtual IPs reach real Pod IPs.
- **Label / Selector** — Key-value tags and the queries that match them; the loose-coupling mechanism throughout Kubernetes.
- **Limit** — Ceiling on CPU/memory a container may use; CPU throttles, memory OOM-kills.
- **Liveness probe** — Restarts a wedged container on repeated failure; must be shallow, never check dependencies.
- **LoadBalancer (Service type)** — Provisions an external cloud load balancer pointed at the Service.
- **Managed Kubernetes** — Cloud-run control plane (EKS/GKE/AKS); the default for most teams.
- **Manifest** — YAML declaring an object's desired state, submitted via `apply`.
- **maxSurge / maxUnavailable** — Rolling-update knobs controlling extra Pods allowed / Pods allowed down.
- **Metrics-server** — Aggregates kubelet CPU/memory usage; required for `kubectl top` and CPU/memory HPA.
- **Namespace** — Logical partition scoping names, RBAC, and quotas.
- **Node** — A worker machine running application Pods.
- **NodePort** — Service type opening a fixed port on every node.
- **OOMKilled** — Container exceeded its memory *limit*; killed by the kernel OOM handler — a limit problem, not a node problem.
- **Operational model** — The discipline of reading events/phases, handling graceful termination, and protecting availability during disruption.
- **Pending** — Pod accepted but not yet scheduled/started — check Events for the cause.
- **Pod** — Smallest deployable unit; one or more containers sharing network namespace and volumes.
- **Pod phase** — Pending / Running / Succeeded / Failed / Unknown.
- **Pod Security admission** — Enforces privileged/baseline/restricted profiles at the namespace level.
- **PodDisruptionBudget (PDB)** — Caps how many replicas may be voluntarily disrupted at once.
- **preStop hook** — Runs just before SIGTERM during termination, to drain gracefully.
- **Probe** — A kubelet-run health check: liveness, readiness, or startup, via httpGet/tcpSocket/exec.
- **QoS class** — Guaranteed/Burstable/BestEffort, derived from requests/limits, determining eviction order.
- **RBAC** — Authorization built from Roles/ClusterRoles bound to subjects via (Cluster)RoleBindings.
- **Readiness probe** — Removes a Pod from Service endpoints on failure, without restarting it.
- **Reconciliation loop** — Continuous comparison of desired vs. observed state, closing any gap.
- **Replica** — One of the identical Pod instances a controller maintains; interchangeable, gets a new IP on recreation.
- **ReplicaSet** — Controller ensuring N Pods matching a selector are running.
- **Request** — Reserved CPU/memory a container needs; drives scheduler placement and HPA's CPU% denominator.
- **Resource quota** — Namespace-level cap on aggregate resource/object consumption.
- **Role / RoleBinding** — Namespace-scoped RBAC permission set and its binding to subjects.
- **Rollback (rollout undo)** — Reverts a Deployment to a stored prior revision; restores compute layer only, not external state.
- **Rolling update** — Default Deployment strategy; gradually replaces Pods, gated by readiness.
- **Scheduler** — Assigns new Pods to nodes via filter-then-score.
- **Secret** — Sensitive-value object; base64-encoded, not encrypted, by default.
- **securityContext** — Hardening settings: non-root, dropped capabilities, read-only root filesystem, no privilege escalation.
- **Self-healing** — Emergent behavior of continuous reconciliation loops replacing/restarting failed Pods.
- **Service** — Stable virtual IP + DNS name in front of a dynamic, selector-matched, readiness-gated set of Pods.
- **ServiceAccount** — The identity a Pod authenticates to the API server as; RBAC is granted to these.
- **Sidecar** — A helper container co-located in a Pod, sharing its network and lifecycle.
- **Startup probe** — Delays liveness/readiness until a slow-booting app finishes initializing.
- **StatefulSet / DaemonSet** — Sibling controllers: stable per-replica identity/storage, and one-Pod-per-node respectively.
- **Taint / Toleration** — A node taint repels Pods lacking a matching toleration.
- **terminationGracePeriodSeconds** — Max window between SIGTERM and SIGKILL during termination (default 30s).
- **TLS termination** — Decrypting HTTPS at the Ingress so backends receive plain HTTP.
- **VerticalPodAutoscaler (VPA)** — Recommends/adjusts a Pod's own requests/limits over time; complements HPA on a different axis.
- **Worker node** — A machine running application Pods, carrying kubelet, kube-proxy, and a container runtime.
- **YAML** — The manifest serialization format used to declare Kubernetes objects.
