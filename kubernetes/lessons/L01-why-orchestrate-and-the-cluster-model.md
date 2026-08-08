# L01 — Why an Orchestrator, and the Cluster Mental Model

> **The gap nobody warns you about**: `docker run` on one machine is simple and honest; the moment you spread containers across many machines, a whole new class of problems appears that no amount of shell scripting cleanly solves.

**Tier:** Beginner  ·  **Lesson handle:** A one-page note naming three problems orchestration solves over single-host Docker, a sketch of control-plane-vs-worker-node anatomy, and one scenario where you would NOT use Kubernetes plus the alternative you'd pick instead.

---

## Intuition

Picture a small regional airport on a quiet Tuesday. One plane lands, you wave it to the open gate, the jetway connects, done. That is `docker run` on one machine. You are the only moving part. You know where everything is. If something goes wrong you walk over and fix it. No coordination overhead.

Now picture the same airport on a holiday weekend with three hundred flights, two runways, forty gates, shifting weather, a gate change every ten minutes, and a crew that can't talk to each other directly. Planes don't find their own gates. A passenger doesn't rediscover the new gate by wandering the terminal. Someone has to watch the full picture, decide which runway is clear, reroute around a ground stop, and broadcast a stable gate number even when the actual aircraft swaps twice before boarding.

The air-traffic-control tower is the Kubernetes control plane. The gates and runways are your worker nodes. Your containers are the aircraft. `kubectl` is the radio: you tell the tower what the schedule looks like, not which runway to use right now.

The tower never parks a plane itself. It holds the plan, makes decisions, and issues instructions. Ground crews on the tarmac — the node agents — do the physical work. If a gate closes, the tower reroutes. If a crew member disappears, a replacement shows up. The tower maintains the picture so no individual ground crew member has to.

This is the mental model. Everything else in Kubernetes is a detail inside this frame.

---

## What's actually happening

### The real problem: fleet-scale friction

When you run containers on a single host you face exactly one placement decision: this machine. Failure recovery means restarting a container on the same machine. Deployments mean stopping the old container and starting the new one — tolerate a second of downtime, done. Discovery means `localhost:8080`. None of this requires a control system.

Spread across ten machines, five things get hard simultaneously.

**Placement.** You have containers to run and machines to run them on. Some machines are full. Some containers need more memory than others. Some containers should not share a host for availability reasons. Making good placement decisions manually across even ten machines, all the time, accounting for current utilisation, is a full-time job you don't want.

**Failure.** Machines crash. Containers OOM. A bad deploy makes a container restart-loop. On a single host you notice immediately; on a fleet you need something watching all of it and acting automatically. Humans are too slow and too asleep.

**Updates.** You want to ship new code. You can't simply stop everything and restart — that's downtime. You need to shift traffic gradually, verify the new version is healthy before continuing, and be able to reverse course in under a minute if something looks wrong. Scripting this correctly across a fleet is surprisingly tricky and brittle.

**Discovery.** Service A calls Service B. Service B is a container. That container gets replaced during an update; its IP address changes. Service A can't hardcode an IP. You need a stable name that routes to whatever is healthy right now. DNS plus a load-balancing layer solves this, but it needs to stay in sync with which containers are alive.

**Coordination.** All four problems above interact. Scheduling affects where discovery points. Failure recovery re-runs placement. Updates touch discovery and failure detection at the same time. You need a system that holds the full picture and coordinates across all of them — not four separate ad-hoc scripts that step on each other.

Kubernetes is a control system that solves exactly these four problems. Nothing more in this lesson, nothing less.

### The four problems orchestration solves

**Scheduling — who runs what, where.**
You describe what you need (this container, this much memory, this many replicas). The scheduler looks at the fleet, scores every candidate machine against your requirements and the current state of the cluster, and assigns each container to a node. You never say "put it on node-3." You say "I need three replicas of this container and each needs 512 MB of memory" and the scheduler works out the geography.

This means adding a machine to the cluster immediately makes its capacity available. Removing a machine (or having it fail) triggers rescheduling of whatever was there. The placement system is continuous, not a one-time deploy command.

**Self-healing — automatic recovery from failure.**
A container crashes. The node agent notices within seconds and restarts it. A whole node disappears. The control plane notices within a short window (depending on configuration), marks those containers as gone, and schedules replacement containers on surviving nodes. A container starts but never becomes healthy. The system restarts it, backs off exponentially, and optionally stops sending it traffic.

None of this requires a human at a keyboard at 3 AM. The cluster's desired state says "I want three healthy replicas of this service." The control system continuously compares desired to actual and closes any gap it finds.

**Rolling updates — change without downtime.**
You change one line in your container spec (a new image tag, an environment variable, a resource limit). Kubernetes replaces your running containers gradually: bring up one new one, wait for it to report healthy, then retire one old one, repeat. If the new version fails its health check, the rollout stalls rather than continuing. You can roll back to the previous version with a single command. The detail of how many to replace at once is configurable; the default is conservative.

This is the thing that makes "deploy ten times a day" practical. Without it, every deploy is a manual ceremony with planned downtime.

**Service discovery — stable address over moving parts.**
Every logical service gets a stable DNS name and a virtual IP inside the cluster. Traffic to that name gets load-balanced across whatever containers are currently healthy and registered. When a container is replaced, the new one registers itself; the old one is removed. Callers never know anything moved. The DNS name is the contract; the IP behind it is an implementation detail the system manages.

### Cluster anatomy: two distinct layers

A Kubernetes cluster has two parts that do fundamentally different things.

**The control plane is the brain.**
It stores the desired state of everything in the cluster. It runs the API server (the one endpoint all clients talk to), the scheduler (which assigns Pods to nodes), the controller-manager (which runs the reconciliation loops that close gaps between desired and actual state), and etcd (the consistent key-value store that holds all that state durably). The control plane does not run your application containers. It thinks, decides, and stores. In a managed cluster (EKS, GKE, AKS) you don't even see these machines — the cloud provider runs them for you.

**Worker nodes are the muscle.**
Each node is a machine (virtual or physical) that runs your application containers. Every node runs a kubelet (the agent that talks to the control plane, pulls images, starts containers, and runs health checks) and a container runtime (the software that actually executes containers). Nodes report their state back to the control plane. They take instructions from the control plane. They don't make placement decisions themselves.

The split matters for one practical reason: in most day-to-day work, you never interact with individual nodes. You interact with the control plane — via `kubectl` — and the control plane interacts with nodes. A node is not a server you SSH into to deploy things. It is a pool of capacity that the system manages.

When a node fails, nothing on the control plane fails (assuming you have multiple control-plane replicas, which managed clusters give you). The cluster's brain keeps running. It just notes that node is gone and reschedules the work.

### The interface: declarative YAML to the API server

You talk to a Kubernetes cluster through the API server, almost exclusively via `kubectl`. The communication model is declarative: you write a manifest describing the end state you want, and you submit it. You do not issue commands like "start container X on node Y." You say "I want a Deployment called web with three replicas running image myapp:v2 with these resource limits" — and you submit that to the API server.

The API server validates your manifest, persists it to etcd, and the relevant controller picks it up and starts working toward that state. If it takes thirty seconds to get there, that's fine. If something prevents it from getting there, the system keeps trying and surfaces the failure for you to inspect.

This is called the declarative model. It is the single most important operating principle in Kubernetes and it changes how you think about all operations. You are not issuing commands. You are maintaining a description of what should exist. The system figures out how to get there and how to stay there.

```mermaid
sequenceDiagram
    participant Dev as You
    participant API as API Server
    participant Store as etcd
    participant Ctrl as Controller

    Dev->>API: kubectl apply -f pod.yaml
    API->>Store: persist desired state
    Store-->>API: acknowledged
    API-->>Dev: 201 Created
    Ctrl->>API: watch for changes
    API-->>Ctrl: object created event
    Ctrl->>Ctrl: compare desired vs observed
    Ctrl->>API: take action to close the gap
```

*You submit desired state once; a controller keeps watching and acting until reality matches it.*

We will go much deeper on the declarative loop in Rung 2. For now, just hold the distinction: declarative (describe the goal) versus imperative (describe the steps).

### Managed versus self-managed: a real distinction

Kubernetes has two main deployment forms you'll encounter.

**Managed Kubernetes** (GKE on Google Cloud, EKS on AWS, AKS on Azure, DOKS on DigitalOcean, and others) means the cloud provider runs the control plane for you. They handle control-plane upgrades, etcd backups, control-plane scaling, and the availability of the API server. You add worker nodes, deploy your workloads, and pay an operations fee. This is the right default for almost everyone.

**Self-managed Kubernetes** means you run everything: control-plane machines, etcd, upgrades, certificates, backups, all of it. This is substantially more work and requires real operational expertise. The only reasons to choose it are regulatory requirements that prevent cloud use, cost at extreme scale, or specialized hardware configurations.

"Managed" does not mean zero ops. You still handle node upgrades, cluster configuration, networking decisions, RBAC, secrets management, and all your application-level concerns. But the hardest infrastructure layer is off your plate.

### The honest operational tax

Kubernetes is not free. Before you decide to use it, you should be clear-eyed about what it costs.

**Learning curve.** The conceptual surface area is large. Pods, Deployments, Services, ConfigMaps, namespaces, RBAC, networking, storage — these all have their own mental models. A team new to Kubernetes will spend real weeks getting to comfortable productivity, and months before they're genuinely confident.

**Networking complexity.** Kubernetes networking has several layers: Pod networking (a CNI plugin), Service routing (kube-proxy or a replacement), Ingress (an Ingress controller and its configuration), and possibly a service mesh on top. Debugging a networking problem across these layers is genuinely hard.

**Upgrades.** Kubernetes releases new minor versions on a regular cadence. Clusters need to stay within the supported version range. Upgrades are manageable on managed clusters but they still require testing and occasionally surface breaking changes.

**Security surface.** RBAC, network policies, Pod security settings, secret management, supply-chain security — the cluster is a complex system with many places to misconfigure.

**Observability.** Logs, metrics, events, node health, Pod phases — you need tooling to surface what's happening, and that tooling takes time to set up and maintain.

None of this is insurmountable. But it is real. The question is whether the problems Kubernetes solves for your situation outweigh the cost of carrying it.

### When Kubernetes genuinely earns its keep

There are situations where the trade-off clearly favours Kubernetes.

You have many services that need to run reliably across multiple machines, and you want automatic self-healing and rolling updates without writing your own scheduling and health-monitoring infrastructure. This is the canonical case — a microservices system where coordinating deployments and failures across a fleet would otherwise require significant bespoke tooling.

You are joining an existing cluster that your organization already runs and maintains. The operational tax is already paid. You just need to learn how to work within it. This is very common and a perfectly good reason to become proficient with Kubernetes even if you wouldn't have set it up yourself.

You need multi-machine workloads with specific placement requirements — certain containers need certain node types (GPU nodes, memory-optimized nodes), certain services need to be spread across availability zones for resilience, certain tenants need to be isolated from each other. The scheduler and namespace model handle these cases well.

### When something else wins

This is the part most Kubernetes introductions skip, and it's the part that will save you the most pain.

**Single service, simple deployment.** You have one web app, a database, maybe a background worker. All of it runs fine on one or two machines. Use a PaaS — Heroku, Render, Railway, Fly.io — or a single well-configured VM with Docker Compose. You get deployments, environment management, databases, and scaling without operating a cluster. The operational complexity of Kubernetes would exceed the complexity of your actual application.

**Serverless or event-driven workloads.** Functions that run infrequently, in response to events, with unpredictable traffic. Lambda, Cloud Run, Cloud Functions, and their equivalents are a better fit. Pay per invocation, zero container management, instant scale to zero. Kubernetes runs containers continuously (or scales to zero with add-ons that add their own complexity).

**Pure managed databases and queues.** Kubernetes is not a good place to run stateful workloads like production databases unless you know exactly what you're doing and have a compelling reason. Use managed RDS, managed Redis, managed Kafka. Let the cloud provider handle durability, backups, and failover.

**Early-stage product.** If you're not sure yet whether your service will survive contact with users, the iteration speed cost of Kubernetes is real. A PaaS gets you to production in an afternoon. You can migrate to Kubernetes later when the problem warrants it.

Adopting Kubernetes prematurely is one of the most expensive mistakes a small engineering team can make. The cluster needs to be fed: maintained, upgraded, monitored, secured. If you have two engineers and one service, that cost-to-benefit ratio is almost always bad.

---

## The workflow (copy this)

This workflow gets you a working local cluster and confirms it's healthy. Use it as the foundation for every subsequent lesson.

1. **Choose a local cluster tool.** Three common options:
   - **kind** (Kubernetes in Docker) — spins up a cluster using Docker containers as nodes; lightweight and scriptable; good for CI.
   - **minikube** — a more feature-complete local cluster with built-in addons; slightly heavier.
   - **Docker Desktop** — if you already use Docker Desktop on Mac or Windows, it has a built-in Kubernetes option you can enable in Settings.
   Check the current installation docs for each (they evolve; don't trust a cached blog post). For most learners, kind or minikube is the right pick.

2. **Install kubectl.** kubectl is the CLI you'll use for everything. Installation instructions are at the official Kubernetes docs. Verify it's installed: `kubectl version --client`

3. **Start your local cluster.** With kind: `kind create cluster`. With minikube: `minikube start`. Docker Desktop: toggle Kubernetes on in Settings and wait for the green indicator.

4. **Confirm the API server is reachable.** Run:
   ```
   kubectl cluster-info
   ```
   You should see output naming the control plane address and DNS. If you see an error, the cluster isn't running or kubectl isn't pointed at it.

5. **List the nodes.** Run:
   ```
   kubectl get nodes
   ```
   In a local kind or minikube cluster you'll typically see one node (the local machine acting as both control plane and worker). A multi-node kind cluster will show multiple. The STATUS column should read `Ready`. `NotReady` means the node agent hasn't fully started yet — wait a moment and retry.

6. **Read the output.** The `kubectl get nodes` output shows NAME (the node identifier), STATUS (Ready or NotReady), ROLES (control-plane, worker, or both in a local cluster), AGE (how long ago this node joined), and VERSION (the Kubernetes version running on it). You don't need to understand every field today, but practice reading Kubernetes output deliberately — it is your primary diagnostic interface.

7. **Explore a node's details.** Run:
   ```
   kubectl describe node <node-name>
   ```
   (Replace `<node-name>` with the name from step 5.) This command prints everything Kubernetes knows about the node: its capacity, current resource consumption, running conditions, and recent events. The bottom section — Events — is where the cluster records what it's done and what went wrong. You'll return to `kubectl describe` constantly.

8. **Shut down when done.** With kind: `kind delete cluster`. With minikube: `minikube stop` (or `minikube delete` to fully remove it). Docker Desktop: toggle Kubernetes off if you want to save resources.

---

## Produce the artifact

Copy this template. Fill it in after working through the lesson. It is the handle for Rung 1 — a one-page decision and mental-model note you can hand to a teammate or return to when you're deciding whether to use Kubernetes.

```markdown
# Kubernetes: Why Orchestrate? — My One-Page Note

## Three problems orchestration solves over single-host Docker

1. **Scheduling**: [Describe in your own words — what breaks when you place containers manually across a fleet?]

2. **Self-healing**: [What happens when a container crashes on a fleet vs. one machine, and how does orchestration close that gap?]

3. **Rolling updates / service discovery**: [Pick one or describe both — what problem do they solve and why does it get hard on multiple machines?]

## Cluster anatomy sketch

Control plane: _______________________________________________
(What lives here? What is its job? Does it run my app containers?)

Worker nodes: _______________________________________________
(What lives here? What is the node agent called? Do I SSH into these?)

How I talk to the cluster: ___________________________________
(What tool? What model — declarative or imperative?)

## When I would NOT use Kubernetes

Scenario: ___________________________________________________
(Describe a concrete situation — a specific kind of project or team.)

Alternative I'd pick instead: ________________________________
(Name it and say in one sentence why it's the better fit here.)

## My honest assessment of the operational tax

[Two or three sentences: what does it cost to run a cluster that a single-machine Docker setup doesn't cost?]
```

---

## Pitfalls

**Pitfall 1: Cargo-culting Kubernetes for a toy app**
The tell: You have one service, three developers, and you're setting up a cluster before you have a single user. The Kubernetes discussion starts with "everyone uses it now."
Fix: Ask the question directly — what are the actual scaling or multi-machine problems you're solving today? If you can't name them concretely, you don't need Kubernetes yet. A PaaS will give you deployments, scaling, and managed databases in an afternoon.

**Pitfall 2: Treating the cluster as one big shared VM**
The tell: You think of nodes as "the servers" and SSH into them to check on things. You're surprised when a container you "saw" on one node disappears and reappears somewhere else.
Fix: The cluster is an abstraction. Containers move. IPs change. You interact with the cluster through the API (kubectl), not with nodes directly. Stop thinking about which machine something is on and start thinking about whether the desired count of healthy replicas exists.

**Pitfall 3: Thinking kubectl runs containers locally**
The tell: You run `kubectl apply -f pod.yaml` and expect to see a container in `docker ps` on your laptop. When it's not there, you assume the command failed.
Fix: kubectl talks to the API server, which may be running locally in kind/minikube or on a remote cloud cluster. The containers run inside the cluster's nodes, which in a local cluster are themselves containers or VMs. `kubectl get pods` shows you what's running, not `docker ps`.

**Pitfall 4: Assuming managed means zero ops**
The tell: You pick GKE or EKS and assume you can ignore the cluster now. Nodes don't get upgraded. RBAC is left wide open. Secrets are stored in plaintext ConfigMaps. The cluster drifts further from best practice with each month.
Fix: Managed means the cloud provider runs the control plane. You still own node upgrades, security configuration, secrets management, network policies, and resource governance. Build operational habits from day one.

**Pitfall 5: Treating kubectl manifests as imperative scripts**
The tell: You run `kubectl apply` like it's a shell script you're executing step by step. You apply manifests in a specific order because you think that order matters. You get confused when applying the same manifest twice produces a different error than the first time.
Fix: kubectl apply is idempotent by design. It submits a description of desired state. Applying the same manifest twice is fine — the second apply is a no-op if nothing changed. Order doesn't matter across independent objects (mostly). The system reconciles, you don't sequence.

**Pitfall 6: Confusing cluster version with feature availability**
The tell: You read a blog post describing a feature, try it, and it doesn't work. Or it works but behaves differently than described. You're not sure which Kubernetes version you're on or whether the feature was in alpha/beta/GA at that version.
Fix: Always check which version your cluster is running (`kubectl version`) and cross-reference the Kubernetes release notes for the version's feature gates. Features move through alpha→beta→GA across versions and alpha features are often not enabled by default.

---

## Terms used

- **Cluster** — A set of machines running Kubernetes as one logical system, comprising a control plane and one or more worker nodes.

- **Control plane** — The brain of the cluster (API server, etcd, scheduler, controller-manager) that stores desired state and makes scheduling and reconciliation decisions. It does not run application containers.

- **Worker node** — A machine in the cluster that runs application Pods. Carries the kubelet, a container runtime, and kube-proxy. Also called just "node."

- **Node** — A worker machine in the cluster that runs Pods, carrying the kubelet, kube-proxy, and a container runtime.

- **API server** — The control-plane component that is the single front door to the cluster: it authenticates, authorizes, admits, validates, and persists every object to etcd, and everything else reads/writes state through it.

- **etcd** — The consistent, distributed key-value store that holds all cluster state; its integrity and backup are central to disaster recovery.

- **Scheduler** — The control-plane component that assigns each new Pod to a node by filtering on resource requests and constraints then scoring candidates.

- **Controller-manager** — The control-plane component running the reconciliation loops behind built-in resources such as Deployments, ReplicaSets, and Services.

- **kubelet** — The node agent that enacts desired state by talking to the container runtime, starting containers, and running probes.

- **kubectl** — The command-line tool for talking to the cluster's API server to apply manifests and inspect or manipulate objects.

- **Declarative model** — The Kubernetes operating principle where you describe the desired end state in YAML and the system continuously reconciles actual state toward it, rather than issuing imperative start/stop commands.

- **Manifest** — A YAML (or JSON) file declaring a Kubernetes object's desired state, submitted via kubectl apply.

- **apply (kubectl apply)** — The declarative command that submits a manifest describing desired state to the cluster, creating or updating the object so reconciliation can drive reality toward it.

- **Reconciliation loop** — The continuous process by which a controller compares desired state to observed state and takes action to close the gap.

- **Self-healing** — The cluster's automatic replacement or restart of failed Pods and rescheduling around dead nodes to maintain declared desired state.

- **Managed Kubernetes** — A cloud-operated offering (EKS, GKE, AKS) that runs the control plane and much of the operational burden for you; the common default over self-managing.

- **Pod** — The smallest deployable unit, wrapping one or more tightly-coupled containers that share a network namespace and can share storage. (Deep treatment starts in Rung 2.)

- **Service** — An object providing a stable virtual IP and DNS name in front of a set of Pods, tracking healthy backends by selector and load-balancing across them. (Deep treatment in Rung 4.)

- **describe (kubectl describe)** — A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.

---

## Going deeper

**Read:**
- The official Kubernetes documentation's "Concepts → Cluster Architecture" page gives a clean authoritative description of each control-plane and node component. Read it once you've run `kubectl get nodes` and have a picture of a real (if local) cluster in your head.
- The Kubernetes documentation's "Getting started" section covers kind, minikube, and kubeadm with current installation steps — consult it directly rather than any third-party tutorial, since tooling versions drift quickly.

**Practice:**
- After completing the workflow above, run `kubectl describe node <name>` and read every section: Addresses, Capacity, Allocatable, System Info, Non-terminated Pods, Events. You don't need to understand every field — you're building pattern recognition for what a healthy node looks like so you'll notice anomalies later.
- Try `kubectl cluster-info dump` and observe the volume of state the cluster is tracking even in an empty local cluster. You don't need to read it all. The point is that the control plane is holding a lot — this is what it means to be the "brain."

**Bridge to Rung 2 — Pods and the Declarative Loop:**
Everything in this lesson was deliberately high-altitude. The next rung gets concrete: the Pod is the actual atomic unit Kubernetes schedules (not a raw container), and the reconciliation loop runs at a much tighter level than "who runs what across the fleet." In Rung 2 you'll write your first manifest, submit it with `kubectl apply`, watch the control loop bring a Pod into existence, and discover why a bare Pod — one you create directly without a controller — is a mortal thing you almost never want in production. The declarative model gets its full treatment there, and the lifecycle of a Pod from pending to running to termination becomes the lens through which all later concepts will be understood.
