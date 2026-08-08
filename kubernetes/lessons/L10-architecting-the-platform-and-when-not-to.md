# L10 — Architecting the Platform, and Knowing When Not To

> **At this rung you stop memorizing kubectl flags and start reasoning about the whole machine — and about whether to run it at all.**

**Tier:** Master  ·  **Lesson handle:** A one-page architecture note tracing a request from `kubectl apply` through the API server, etcd, scheduler, controller-manager, kubelet, and kube-proxy to a running Pod; an explicit managed-vs-self-managed recommendation with operational-cost reasoning; and one scenario where the right answer is NOT Kubernetes plus the alternative.

---

## Intuition

Imagine a city government. The city exists to get work done — roads paved, parcels delivered, buildings constructed. But behind every piece of completed work is an elaborate apparatus that most residents never see.

There is a **records office** (etcd) where every official decision, zoning permit, and contract is filed. It is the ground truth. If the records office burns down, the city loses its memory of what it authorized. Everything else is downstream of that office. Protecting it is not optional.

There is a **single front desk** (the API server) where every citizen, contractor, and department must submit requests. The front desk checks your ID, verifies you have permission to make this request, runs the paperwork through compliance review, and only then stamps it and files it in the records office. Nobody goes around the front desk. If you want to know what the city has decided, you read from that front desk too.

There is a **planning department** (the scheduler) that looks at incoming work orders — "we need to build a new structure" — and decides which district has the right zoning, available land, and infrastructure to host it. The planning department does not build anything. It makes placement decisions and records them.

There is a **department of public works** (the controller-manager) that watches the filed records and keeps reality matching the paperwork. If the records say there should be five fire stations in the eastern district but there are only four standing, the department of works dispatches a crew to build another. It runs this inspection continuously, in loops, without being asked.

Then there are the **work crews** on the ground — one foreman and crew per district (the kubelet per node). The foreman watches for new work orders assigned to their district, obtains the materials (container images), and builds the structure (starts the container). The foreman also runs regular safety inspections (health probes) and reports status back to the records office.

Finally there are **traffic signals and routing signs** throughout the city (kube-proxy and its eBPF successors) that direct citizens to the right building when they ask for "the post office" rather than a specific address. The post office may have moved or expanded to multiple locations; the signs always point to a currently open one.

That is the whole machine. Your job as an architect is to understand each component, reason about the joints between them, decide whether to build the city hall yourself or lease space in a managed municipality, and — crucially — recognize when your organization needs a town of fifty, not a metropolis, and should use something far simpler.

---

## What's actually happening

### The control plane

#### API server

The API server is the single front door to the cluster. Every read, every write, every watch — from `kubectl`, from internal controllers, from your own code — goes through the API server. Nothing writes directly to etcd except the API server.

A request arriving at the API server travels through a precise pipeline:

1. **Authentication** — Who are you? The API server supports multiple authentication methods: client certificates, bearer tokens, service account tokens, and more. It does not pick one; it tries a chain until something matches.
2. **Authorization** — Are you allowed to do this? By default this is RBAC. The API server checks whether the authenticated subject has a Role or ClusterRole binding that permits the requested verb on the requested resource in the requested namespace.
3. **Admission control** — Even if you're allowed, should this specific object be accepted? Admission controllers run in two phases: mutating (can modify the object — injecting a sidecar, defaulting a label) and validating (can only approve or reject). Pod Security admission lives here, enforcing namespace-scoped security standards before any Pod is created.
4. **Validation** — Does the object conform to its schema?
5. **Persistence** — The object is written to etcd and the API server returns a response.

After persistence, the API server also broadcasts a **watch event** to any component that has registered a watch on that resource type. This is how the scheduler and controllers learn about new work without polling.

The API server is the most security-sensitive component in the cluster. Exposing it without TLS or with weak authentication is a critical breach of the perimeter. In managed clusters, it typically lives behind a cloud load balancer with cloud IAM bolted on.

#### etcd

etcd is a consistent, distributed key-value store. "Consistent" means that every read returns the most recently committed write — there is no eventual consistency model here. Kubernetes relies on this guarantee to make safe decisions: if the scheduler is deciding where to place a Pod, it needs a truthful view of which nodes exist and what is already running on them.

All cluster state lives in etcd: every Deployment, Pod, Service, ConfigMap, Secret, RBAC policy, node registration, and more. The entire desired and observed state of the cluster is a document in this store.

etcd's integrity is existential. If you lose etcd without a backup, you lose the cluster's memory. You would have to rebuild everything from scratch — your manifests would recreate the desired objects, but all the history, secrets, RBAC bindings, and runtime state are gone. This is why etcd backup is a non-negotiable operational requirement, and it is why managed Kubernetes services spend considerable effort on it behind the scenes.

The practical implication for architects: etcd is a specialized distributed system that requires its own operational expertise, dedicated nodes, careful sizing, and regular backup testing. Self-managing etcd is not trivial.

#### Scheduler

The scheduler watches etcd (via the API server) for Pods that have no `nodeName` assigned — they are in `Pending` phase waiting for a placement decision. For each such Pod, the scheduler runs two phases:

1. **Filtering** — eliminate nodes that cannot host this Pod: insufficient CPU/memory requests, taint mismatches, affinity/anti-affinity hard constraints, port conflicts, topology constraints.
2. **Scoring** — among remaining candidates, rank by a weighted combination of factors: how full is the node, does this Pod have affinity preferences for nearby Pods, is the image already cached?

The highest-scoring node wins. The scheduler writes the `nodeName` field to the Pod object via the API server, which persists it to etcd. The scheduler does not start containers. It makes placement decisions only.

The scheduler is extensible. You can add custom scheduling plugins, or deploy a second scheduler for specialized workloads. But the default scheduler handles the vast majority of cases well.

#### Controller-manager

The controller-manager is a single binary that runs many independent control loops (controllers) concurrently. Each controller watches a specific resource type and takes action to reconcile desired state with observed state.

The Deployment controller watches Deployment objects. When you change the image in a Deployment, the Deployment controller notices the discrepancy and creates a new ReplicaSet with the updated Pod template.

The ReplicaSet controller watches ReplicaSet objects. It counts the number of running Pods matching the selector. If the count is below the desired replica count, it creates Pod objects (not containers — just the Pod intent document in etcd). The scheduler will place them; the kubelet will run them.

The Service controller watches Service objects and manages their Endpoints/EndpointSlices — watching which Pods are Running and Ready, and maintaining the live list of backend addresses.

There are controllers for nodes, persistent volumes, namespaces, jobs, and more. The pattern is always the same: watch, compare, act. This is the reconciliation loop in operation at scale.

### The node components

#### kubelet

The kubelet is the agent that runs on every worker node. It talks to the container runtime via the CRI (Container Runtime Interface) and is responsible for making the actual containers exist on that node.

The kubelet does two main things:

First, it continuously watches the API server for Pods that have been scheduled to its node. When it sees a new Pod assignment, it instructs the container runtime to pull the specified images and start the containers. It translates the Pod spec — volumes to mount, environment variables to inject, capabilities to drop, user IDs to run as — into runtime instructions.

Second, it runs the health probes you configured. Liveness, readiness, and startup probes are all executed by the kubelet on the node. When a liveness probe fails repeatedly, the kubelet decides to restart the container. When a readiness probe fails, the kubelet updates the Pod's condition in the API server, which causes the Endpoints controller to remove that Pod from Service backends. The kubelet is the enforcement arm of your health configuration.

The kubelet also reports node status and resource usage back to the API server continuously, keeping the cluster's picture of node availability current.

#### kube-proxy and eBPF successors

Service objects give you a stable virtual IP and DNS name, but those addresses are not actually assigned to any real interface. Something has to translate a request to `ClusterIP:port` into a real connection to a backing Pod's IP and port. That something is kube-proxy.

kube-proxy watches the API server for Service and Endpoints changes and programs the local Linux kernel — traditionally via iptables rules, more recently via IPVS — to intercept packets destined for Service virtual IPs and redirect them to a currently-healthy Pod. This programming happens on every node, so any Pod on any node can reach any Service.

In newer deployments, eBPF-based implementations (such as those provided by the Cilium CNI) replace kube-proxy entirely, handling this routing in the kernel with lower overhead and richer observability. From the Pod's perspective the behavior is identical; the mechanism is different.

#### Container runtime (CRI)

The container runtime is what actually runs containers. Kubernetes talks to it through the Container Runtime Interface — a standard gRPC API. The kubelet does not care whether you use containerd or CRI-O underneath; it speaks CRI and the runtime handles the rest. Docker as a runtime was removed from Kubernetes because Docker's own API was not CRI-native; containerd, which Docker wraps, is CRI-native and is now the most common choice.

### Extension points: CNI, CSI, and cloud-controller-manager

Kubernetes is deliberately not a complete solution by itself. Three major extension points plug in the infrastructure layer:

**CNI (Container Network Interface)** provides the Pod network. The CNI plugin is responsible for assigning an IP address to each Pod and ensuring Pod-to-Pod connectivity across nodes. The cluster spec says nothing about how this is implemented — it just requires that every Pod gets an IP and can reach every other Pod's IP. Flannel, Calico, Cilium, and cloud-native variants (AWS VPC CNI, GKE Dataplane V2) all implement CNI differently. Your choice of CNI affects network performance, policy enforcement capability, and observability. In managed clusters, the CNI is chosen and operated for you.

**CSI (Container Storage Interface)** provides persistent storage. When a Pod needs a volume backed by a cloud disk, NFS, or a distributed file system, a CSI driver handles provisioning, attachment, and mounting. The PersistentVolume and PersistentVolumeClaim abstractions are the Kubernetes surface; the CSI driver is the implementation.

**Cloud-controller-manager** (sometimes called cloud provider integration) is what makes `type: LoadBalancer` Services actually provision cloud load balancers, and what keeps the list of nodes synchronized with the cloud's inventory of live instances. In self-managed clusters this needs explicit configuration. In managed clusters it is pre-integrated.

---

### The full request flow narrative

Here it is as one continuous story: you type `kubectl apply -f deployment.yaml`.

**1. kubectl** reads your manifest and sends an HTTP PATCH or POST request to the API server's REST endpoint. It attaches your credential (from `~/.kube/config`).

**2. API server** authenticates your identity, checks RBAC authorization (can this user create Deployments in this namespace?), runs admission controllers (is this manifest mutated or rejected by any webhook?), validates the schema, and writes the Deployment object to etcd. It broadcasts a watch event.

**3. Deployment controller** (inside controller-manager) receives the watch event, sees a new Deployment with `replicas: 3` and no ReplicaSet yet, and creates a ReplicaSet object via the API server. The API server persists this to etcd.

**4. ReplicaSet controller** sees the new ReplicaSet with `replicas: 3` and zero matching Pods. It creates three Pod objects — pure desired-state documents — via the API server. These are written to etcd. The Pods have `nodeName: ""` — they are unscheduled.

**5. Scheduler** sees three Pods with no `nodeName`. For each, it runs filtering and scoring, picks the best node, and writes `nodeName: <chosen-node>` back to the Pod object via the API server.

**6. kubelet** on the chosen node is watching the API server for Pods assigned to it. It sees the new Pod, reads the spec, instructs the container runtime to pull the image (if not cached), creates the container with the specified environment, mounts volumes, applies securityContext. The container starts.

**7. kubelet** reports the Pod as Running in the API server. It begins running health probes.

**8. Readiness probe** succeeds. The kubelet marks the Pod's readiness condition true. The Endpoints controller notices and adds the Pod's IP to the Service's EndpointSlice.

**9. kube-proxy** (or the eBPF equivalent) on all nodes detects the updated EndpointSlice and reprograms kernel routing so the Service's ClusterIP now has this Pod as a backend.

**10. Traffic arrives.** A request to the Service's DNS name resolves to the ClusterIP. The kernel intercepts it and forwards it to the Pod's IP. The container handles it.

That chain — from `kubectl apply` to a request being served — spans roughly a dozen discrete components and a handful of asynchronous watch-and-act loops. None of it is magic. Each link is observable, debuggable, and understandable.

```mermaid
sequenceDiagram
    participant Dev as kubectl
    participant API as API Server
    participant Store as etcd
    participant DC as Deployment controller
    participant RSC as ReplicaSet controller
    participant Sched as Scheduler
    participant Kube as kubelet
    participant Proxy as kube-proxy

    Dev->>API: apply Deployment manifest
    API->>Store: persist Deployment
    DC->>API: watch event, create ReplicaSet
    RSC->>API: watch event, create Pod objects
    Sched->>API: watch unscheduled Pods
    Sched->>API: write nodeName to Pod
    Kube->>API: watch Pods assigned to this node
    Kube->>Kube: pull image, start container
    Kube->>API: report Pod Running, then Ready
    Proxy->>API: watch updated EndpointSlice
    Proxy->>Proxy: reprogram kernel routing rules
```

*A dozen components, each watching and reacting, turn one `kubectl apply` into a running, routable Pod.*

---

### Build vs. buy: managed Kubernetes

Given the operational complexity above — etcd backups, control plane upgrades, CNI selection, cloud-controller-manager integration — the question for most teams is not "how do I run all of this?" but "how do I choose between managed and self-managed?"

**Managed Kubernetes** (EKS, GKE, AKS, and their peers) means the cloud provider runs the control plane for you. They operate etcd, upgrade the API server, patch security vulnerabilities, ensure high availability of the control plane, integrate the cloud-controller-manager, and often give you a managed CNI option. You still run and manage the worker nodes (unless you use a fully managed node option), but the hardest part — the control plane — is abstracted away.

For the majority of teams, managed Kubernetes is the right default. The operational burden of running etcd in production — sizing it correctly, backing it up regularly, testing restores, handling version upgrades carefully — is significant and highly specialized. Unless you have a specific constraint that prevents using a managed offering (regulatory, air-gapped environment, cost at extreme scale, or building a platform product on top of Kubernetes itself), self-managing the control plane is an unnecessary risk.

Self-managing is justified by specific constraints, not by preference or technical pride:
- True air-gapped environments (government, defense) where cloud services are not permitted
- Extremely unusual cost profiles where at enormous scale managed pricing becomes prohibitive (and even then, do the math rigorously)
- Organizations building a Kubernetes platform as a product (hyperscalers, infrastructure companies)
- Specific compliance requirements that cannot be met by any managed offering

If none of those apply to your team, the operational cost of self-managing — the engineering time spent on upgrades, etcd incidents, and control plane debugging — is time not spent on product. That time has a real dollar value.

---

### The bigger question: Kubernetes vs. not Kubernetes

Managed Kubernetes reduces the cost of running Kubernetes. It does not eliminate the cost of using Kubernetes at all.

Kubernetes is a powerful and complex platform. It has a genuine learning cliff. Developers must understand Pods, Deployments, Services, Ingress, ConfigMaps, probes, resource requests, RBAC, and more before they can operate reliably. Your organization needs to invest in this expertise and maintain it. Kubernetes configuration is verbose and mistakes (forgetting a readiness probe, under-setting resource requests) cause real incidents that require real understanding to diagnose.

For many systems, simpler platforms are genuinely better:

**A team of three engineers shipping a monolith with modest traffic** should probably use a PaaS (Railway, Render, Fly.io, Heroku, App Service, Cloud Run, App Engine). The application gets deployed with a `Dockerfile` or a push, autoscaling is handled, TLS is automatic. There is no cluster to understand or operate. The engineering team can focus entirely on the product.

**A set of event-driven functions or lightweight APIs with highly variable traffic** may be better served by serverless compute (AWS Lambda, Google Cloud Functions, Azure Functions). Cold start latency aside, the model is simpler, pricing can be lower at low to moderate scale, and the operational surface is minimal.

**The correct question is not "should we use Kubernetes?" but "what is the minimum platform complexity that lets our team ship reliably at our current scale and growth rate?"**

The signal that Kubernetes is warranted:
- Multiple services with independent deployment lifecycles
- Traffic patterns requiring fine-grained autoscaling across services
- Complex networking between services that needs policy enforcement
- A dedicated platform or operations function (someone owns the cluster as a product, not a side task)
- Regulatory or data residency requirements that rule out most PaaS options
- Genuine multi-tenancy needs with strong isolation between workloads

The signal that you jumped too early:
- Your team is smaller than about eight engineers and you have fewer than five services in production
- Engineers spend more time debugging Kubernetes config than building product features
- Your cluster runs at consistently low utilization because the overhead of minimum viable deployments (one Pod per service, no autoscaling) swamps the actual load
- You reached for Kubernetes because it is impressive or because other companies use it, not because your concrete operational problems required it

This failure mode — adopting Kubernetes for its reputation rather than its fit — is common and expensive. The initial investment in learning the platform, building your CI/CD pipeline to it, writing all the manifests and Helm charts, and establishing operational runbooks can easily consume months of engineering time. If the problem did not warrant Kubernetes, that investment produces no product value.

---

### Platform thinking at the master level

Once you are running Kubernetes, several concerns shift from "use this feature" to "govern this system."

#### GitOps delivery

At scale, `kubectl apply` by hand is not a delivery strategy — it is a liability. GitOps treats the Git repository as the single source of truth for desired cluster state. A GitOps agent (Flux, ArgoCD) runs inside the cluster, watches a Git repository, and continuously reconciles the cluster to match what is committed there. Deployments happen by merging a pull request. The cluster is never ahead of or behind the repository for long.

The practical advantages:
- Every change is reviewed, versioned, and auditable (git log tells you who changed what and when)
- Rollback is `git revert`
- Cluster state is reconstructible from the repo after a disaster
- Manual `kubectl` edits become drift that the agent detects and corrects — which makes them visible rather than silent

Manual `kubectl` edits to production in a GitOps environment are a pitfall precisely because they are invisible to the repository. The agent will eventually reconcile them away. If an engineer applies a hotfix via `kubectl` without committing it, the fix disappears on the next sync. Discipline around "the repo is truth" is a cultural requirement, not just a technical one.

#### Multi-tenancy and isolation

A single cluster serving multiple teams or environments faces the question of isolation. Namespaces provide the basic partition: scoped names, RBAC bindings, resource quotas. For many teams, namespaces per environment (dev/staging/prod) or namespaces per team are sufficient.

But namespaces do not provide strong isolation. A compromised Pod in one namespace can, with default settings, reach Pods in other namespaces over the network, read Secrets it should not have access to if RBAC is loose, and cause disruption through resource contention. True strong isolation requires network policies (or a CNI with policy enforcement), tight RBAC, Pod Security admission in restricted mode, and careful secret handling.

When isolation requirements are very high — different customers, regulated data environments, very different trust levels — separate clusters may be the right answer. The operational overhead of multiple clusters is real, but it is sometimes the correct tradeoff. Some organizations run a fleet of clusters (one per customer, one per environment) managed through tooling that treats the cluster itself as a unit of deployment.

#### Upgrade strategy and version skew

Kubernetes releases a new minor version roughly three times a year and supports three minor versions at a time. Falling behind means running an unsupported version with unpatched security vulnerabilities. Staying current requires discipline.

Version skew — the rule that control plane components should be within one minor version of each other, and kubelet should be within two — means upgrades must follow a careful sequence. In managed clusters, the provider handles control plane upgrades; you schedule node upgrades. In self-managed clusters, you coordinate all of it.

The practical discipline: treat cluster upgrades as regular, planned operations, not emergencies. Test against newer versions in non-production clusters. Maintain runbooks. Track deprecations that arrive with each release (APIs are deprecated and eventually removed; manifests written today may not apply to a cluster two years from now without revision).

#### Disaster recovery

Disaster recovery for a Kubernetes cluster means two things: the ability to restore the cluster's control plane state, and the ability to restore workloads.

etcd backup is how you restore control plane state. A consistent snapshot of etcd contains all objects in the cluster. If the control plane is destroyed, you can rebuild it from infrastructure-as-code and restore etcd from the latest backup, bringing back all defined objects. Testing this restore process — not just taking backups — is what gives it value.

Workloads are reconstructible from your manifests (in Git, if you practice GitOps) even without an etcd backup, but you lose any stateful data that lived in PersistentVolumes unless you also back those up at the storage layer.

The failure mode is assuming that managed Kubernetes eliminates the need for a DR plan. Managed clusters protect the control plane; they do not automatically back up your workload data or test your restore procedures.

---

## The workflow (copy this)

Use this three-step workflow to produce the lesson's artifact.

**Step 1: Trace the request flow by hand.**

Take a blank document. Write down the seven stations of a `kubectl apply` request in order, and for each station write:
- The component name
- What it receives as input
- What decision or action it takes
- What it writes or signals as output

Do not look at notes. If you cannot fill in a station, that is your gap. Go back to the "What's actually happening" section for that component.

**Step 2: Draft a managed-vs-self recommendation.**

Pick one of these two scenarios (or use a real one from your own context):

Scenario A: A twelve-person startup with four microservices, three engineers with Kubernetes experience, deploying on AWS. Budget is a real constraint.

Scenario B: A defense contractor building an air-gapped intelligence processing platform. No cloud services permitted. They have a dedicated five-person platform team.

For your chosen scenario, write three sentences: (1) What your recommendation is. (2) The primary operational cost reasoning behind it. (3) The one risk your recommendation carries and how you would mitigate it.

**Step 3: Articulate a no-Kubernetes scenario.**

Describe a concrete system — its team size, traffic pattern, deployment frequency, number of services — for which Kubernetes is the wrong choice. Name the simpler alternative you would use instead and state one specific thing that alternative handles better for this case.

Combine all three into the one-page note in the artifact section below.

---

## Produce the artifact

Copy this template and fill in each section based on your Step 1-3 work.

```
KUBERNETES ARCHITECTURE & DECISION NOTE
========================================

## Request Flow (kubectl apply → running Pod)

1. kubectl
   Input:  manifest YAML, credential from kubeconfig
   Action: _______________________________________________
   Output: _______________________________________________

2. API server
   Input:  HTTP request with credential
   Action: authn → authz → admission → validation → persist
   Output: _______________________________________________

3. Controller-manager (Deployment + ReplicaSet controllers)
   Input:  watch event for new Deployment object
   Action: _______________________________________________
   Output: three Pod objects written to etcd (nodeName: "")

4. Scheduler
   Input:  unscheduled Pod objects
   Action: filter nodes → score → pick winner
   Output: _______________________________________________

5. kubelet (on assigned node)
   Input:  Pod spec with nodeName = this node
   Action: _______________________________________________
   Output: containers running; readiness reported to API server

6. Endpoints controller + kube-proxy
   Input:  Pod readiness condition = true
   Action: _______________________________________________
   Output: Service ClusterIP routes traffic to new Pod

## Managed vs. Self-Managed Recommendation

Scenario: _______________________________________________

Recommendation: _________________________________________

Operational cost reasoning: _____________________________

Mitigation for the main risk: ___________________________

## When Not to Use Kubernetes

System description:
  Team size: ___
  Services: ___
  Traffic: ___
  Deploy frequency: ___

Alternative: ____________________________________________

Why the alternative is better here: ____________________
```

---

## Pitfalls

**Pitfall 1: Self-managing without the team to operate etcd and upgrades.**
The tell: a small platform team adds self-managed Kubernetes to their responsibilities because it "gives more control," then spends increasing engineering time on etcd incidents, falling behind on version upgrades, and debugging control plane edge cases.
Fix: unless you have a specific constraint that requires it, use a managed control plane. Be explicit about what you are buying with managed: not just convenience but the elimination of a class of operational incidents that require deep Kubernetes internals expertise to resolve.

**Pitfall 2: One giant multi-tenant cluster with weak isolation.**
The tell: dozens of teams share a single cluster with minimal RBAC, no network policies, and no resource quotas. An incident in one team's namespace — a misconfigured workload consuming all node memory, a compromised container scanning the internal network — affects everyone.
Fix: right-size your isolation model to your trust model. For teams at different trust levels or with different compliance requirements, separate clusters may be worth the overhead. For teams with similar trust levels, enforce network policies, use Pod Security admission at the restricted or baseline profile, and audit RBAC bindings regularly.

**Pitfall 3: No etcd backup or untested restore procedure.**
The tell: the team knows they should take etcd snapshots but has not automated them or tested a restore. "We'll set it up later" becomes "we lost the cluster and have no recovery path."
Fix: automate etcd snapshots on a regular cadence (managed clusters handle this; self-managed teams must configure it explicitly). Schedule a restore drill at least once per quarter. The backup has no value unless you have demonstrated that it restores a working cluster.

**Pitfall 4: Ignoring version skew during upgrades.**
The tell: a team upgrades the control plane several minor versions ahead of the kubelets, violating the supported skew window, causing unexpected behavior and unsupported configurations.
Fix: upgrade one minor version at a time. Follow the documented sequence: upgrade the control plane first, then upgrade node groups. Read the release notes for each version — API deprecations and behavioral changes accumulate and must be addressed before the jump.

**Pitfall 5: GitOps drift from manual kubectl edits.**
The tell: an engineer applies a quick hotfix via `kubectl edit` during an incident without committing the change. The GitOps agent reconciles it away on the next sync. The fix disappears. The incident recurs.
Fix: treat `kubectl` edits to production as temporary investigative tools, not authoritative changes. Any change intended to persist must go through Git. If your incident response requires fast changes, establish a fast-PR workflow rather than bypassing Git entirely. Some GitOps tools allow temporary suspension of reconciliation for specific resources during incidents, with automatic re-enablement.

**Pitfall 6: Choosing Kubernetes for prestige rather than fit.**
The tell: the team is eight engineers with two backend services and a simple traffic pattern. They adopt Kubernetes because it is what serious companies use. Engineers spend their first three months learning Kubernetes instead of building features. The cluster runs at consistently low utilization.
Fix: evaluate platforms on operational fit to your current complexity, not on reputation or future aspirations. A platform you grow into should be chosen deliberately with a migration path, not adopted prematurely at the cost of product velocity. "We'll need Kubernetes eventually" is not a sufficient reason to use it now.

**Pitfall 7: Assuming managed removes all responsibility.**
The tell: a team on EKS or GKE believes that because the control plane is managed, they have no operational obligations. They neglect node upgrades, ignore deprecation warnings, skip etcd-level thinking entirely, and are surprised when workload PersistentVolume data is not backed up.
Fix: understand what managed buys and what it does not. Managed handles the control plane. You still own: worker node upgrades and patching, workload data backup, application-level disaster recovery, RBAC discipline, resource quota governance, and tracking Kubernetes API deprecations that affect your manifests.

---

## Terms used

- **API server** — The single front door to the cluster that authenticates, authorizes, admits, validates, and persists every object to etcd; everything else reads and writes state through it.
- **etcd** — The consistent, distributed key-value store holding all cluster state; its integrity and regular backup are central to disaster recovery.
- **Scheduler** — The control-plane component that assigns unscheduled Pods to nodes by filtering on constraints and scoring candidates, without itself starting any containers.
- **Controller-manager** — The control-plane binary running the reconciliation loops behind Deployments, ReplicaSets, Services, and other built-in resources.
- **kubelet** — The node agent that enacts desired state by instructing the container runtime, running health probes, and reporting status back to the API server.
- **kube-proxy** — The node component that programs Service routing (via iptables, IPVS, or eBPF) so Service virtual IPs reach currently-healthy Pods.
- **Container runtime (CRI)** — The software (containerd, CRI-O) that actually creates and runs containers; the kubelet drives it via the Container Runtime Interface.
- **CNI (Container Network Interface)** — The plugin standard providing Pod networking: IP assignment and Pod-to-Pod connectivity across nodes.
- **CSI (Container Storage Interface)** — The plugin standard letting external storage systems provision and attach volumes to Pods.
- **Control plane** — The brain of the cluster: API server, etcd, scheduler, and controller-manager.
- **Managed Kubernetes** — A cloud-operated offering (EKS, GKE, AKS) that runs and operates the control plane for you; the right default for most teams.
- **GitOps** — A delivery model where a Git repository is the source of truth for declarative cluster state and an agent reconciles the cluster to match the repo.
- **Admission control** — A stage in the API server pipeline that validates or mutates objects after authentication/authorization but before persistence.
- **Reconciliation loop** — The continuous process by which a controller compares desired state to observed state and takes action to close the gap.
- **Declarative model** — The Kubernetes principle of describing desired end state in YAML and letting the system continuously reconcile reality toward it.
- **Namespace** — A logical partition of a cluster for scoping names, RBAC, and quotas.
- **RBAC (Role-Based Access Control)** — The authorization system built from Roles/ClusterRoles bound to subjects, enforcing least privilege.
- **PodDisruptionBudget (PDB)** — An object capping how many replicas may be voluntarily disrupted at once, protecting availability during drains and upgrades.
- **Version skew** — The rule limiting how far apart control plane components and kubelets can be in minor version; violations cause unsupported configurations.
- **Endpoints / EndpointSlices** — The continuously updated list of healthy Pod addresses backing a Service, derived from selector matching and readiness state.

---

## Going deeper

You have now traced the full machine from the declarative intent in a YAML file to a packet being handled inside a running container. The ladder is complete. What lies beyond is not more Kubernetes basics — it is the ecosystem that extends and operates Kubernetes at scale.

**Read:**
- The Kubernetes documentation's "Concepts" section on the control plane and node components — it is the authoritative source and more precise on version-specific behavior than any secondary material.
- The etcd documentation on disaster recovery and snapshot/restore procedures. If you self-manage or want to understand what managed services protect you from, this is essential reading.
- The CNCF landscape for the CNI, CSI, and GitOps layers: Cilium (eBPF-native CNI with rich network policy), Calico (mature CNI with policy), Flux and ArgoCD (GitOps agents). These are the first extension points you will encounter in production.

**Practice:**
- Build the request flow trace from memory without notes. Time yourself. The goal is fluency — being able to explain any step at a whiteboard under interview conditions or during an incident.
- Take a real scenario from your team or a case study, apply the managed-vs-self decision framework, and write the recommendation. Share it with a peer and argue against your own conclusion.
- Find a system in your world (personal project, hobby project, or a hypothetical) that does not warrant Kubernetes. Write down the alternative you would use and the specific feature that alternative handles better. Clarity about when not to use a tool is a mark of mastery.

**Bridge — next frontiers (beyond this guide's scope):**
This guide covered operating Kubernetes — deploying workloads, understanding the control plane, securing access, scaling, and making adoption decisions. Three major frontiers extend beyond "operate":

- **Service mesh** (Istio, Linkerd, Cilium Service Mesh) adds mTLS between services, fine-grained traffic management (circuit breaking, retries, traffic splitting), and deep observability at the network layer. Worth reaching for when you have many services and cross-service security or traffic control becomes a real operational problem — not as a default.
- **Operators** are controllers you write yourself (using the controller-runtime framework or similar) to encode the operational knowledge of a stateful application (a database, a message queue) into Kubernetes-native automation. Operators are how you teach Kubernetes to manage things that are not stateless services.
- **Multi-cluster management** (Cluster API, fleet management tooling) treats clusters themselves as declarative resources to be provisioned and upgraded. This is the concern of teams running dozens or hundreds of clusters and needing consistent policy and upgrade management across the fleet.

Each of these is its own deep discipline. The foundation you built across these ten rungs — understanding the reconciliation loop, reading cluster state fluently, reasoning about security boundaries, and knowing when the platform fits — is the prerequisite for all of them.
