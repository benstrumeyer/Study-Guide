Kubernetes. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/high-level-lesson.md)
5. [Why Orchestrate And The Cluster Model](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L01-why-orchestrate-and-the-cluster-model.md)
6. [Pods And The Declarative Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L02-pods-and-the-declarative-loop.md)
7. [Deployments And Replicasets](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L03-deployments-and-replicasets.md)
8. [Services And Stable Networking](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L04-services-and-stable-networking.md)
9. [Config Secrets Namespaces Resources](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L05-config-secrets-namespaces-resources.md)
10. [Health Probes And Self Healing](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L06-health-probes-and-self-healing.md)
11. [Rolling Updates Rollbacks And Ingress](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L07-rolling-updates-rollbacks-and-ingress.md)
12. [Scaling Scheduling And Resource Governance](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L08-scaling-scheduling-and-resource-governance.md)
13. [Rbac Security Context Operational Model](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L09-rbac-security-context-operational-model.md)
14. [Architecting The Platform And When Not To](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/lessons/L10-architecting-the-platform-and-when-not-to.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/kubernetes/dictionary.md)


Part 1. Index.

Kubernetes, Container Orchestration.
From on one box to fleets that heal themselves, a ten rung climb through operating a cluster, with hard honesty about when not to.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: why an orchestrator, and the cluster mental model
L02: pods and the declarative loop
L03: deployments and replicasets
L04: services and stable networking
L05: configuration, secrets, namespaces, and resources
L06: health probes and self healing
L07: rolling updates, rollbacks, and ingress
L08: scaling, scheduling, and resource governance
L09: rbac, security context, and the operational model
L10: architecting the platform, and knowing when not to


Part 2. Rubric.

Kubernetes, Container Orchestration: 1, 10 Self Assessment Rubric.

Kubernetes has a reputation for being overwhelming, and the reputation is partly earned: the surface area is enormous, and most of it you will never touch. This rubric is a diagnostic, not a gatekeeping tool. It is scoped to using and operating a cluster, running your workloads on it well, not to writing controllers or operators. Be honest with yourself: if you cannot do the thing described at a level without looking it up, that is your current ceiling, and that is fine. The point is to know exactly where to study next, and to know when Kubernetes is the wrong tool entirely.

Each level names one concrete capability anchor, something you can actually do or explain on demand, not a vague familiarity claim.

How to use this: Find the highest level where you would pass a live whiteboard or hands on test without looking anything up. That is your honest score. The level above it is where to study next. Kubernetes evolves quickly, APIs graduate, defaults change, and features like Gateway API and Pod Security move through their own lifecycles, so verify any specific resource field, API version, or behavioral detail against current Kubernetes documentation rather than trusting memory.


Part 3. Concepts.

Kubernetes, Container Orchestration: The CONCEPTS Ladder.

Kubernetes is the standard system for running containerized applications across a fleet of machines as if they were one big computer. You describe the state you want, this many copies of this app, reachable at this address, with these resources, and a control plane works continuously to make reality match that description, rescheduling around failures without you babysitting it. This ladder walks you from "why would I even want this" to architect level fluency in ten rungs, each building on the last. The scope throughout is using and operating a cluster, not building controllers, and a recurring theme is honesty about when Kubernetes is the wrong tool. Work the rungs in order; skipping ahead leaves conceptual gaps that surface at 2 a.m. during an incident.

Rung 1, Beginner Why an Orchestrator, and the Cluster Mental Model.

Cluster: the problem Kubernetes solves and what a cluster is

Once you have more containers than fit comfortably on one machine, or you need them to survive a machine dying, stops being enough. Someone has to decide which machine runs what (scheduling), restart things that crash (self healing), replace containers without downtime (rolling updates), and give clients a stable address even as individual containers come and go (service discovery). Kubernetes is the system that does all of that. A cluster is two halves: a control plane, which is the brain that stores your desired state and makes scheduling and reconciliation decisions, and a set of worker nodes, the actual machines that run your containers. You rarely touch nodes directly; you submit declarative YAML to the control plane's API server using the kubectl command line tool, and the cluster figures out how to make it so.

The most important early lesson is restraint. Kubernetes solves real problems but imposes a large operational tax, networking, upgrades, security, and a steep learning curve. For a single small service with modest traffic, a managed PaaS, a serverless runtime, or even one well tended VM is often the better call, and a strong engineer can say so out loud. Reach for Kubernetes when you genuinely have many services, need self healing and rolling deploys across multiple machines, or your organization already runs a cluster you can join. Adopting it before you need it is one of the most common and expensive mistakes in the field.

Handle: Write a one page note that names three concrete problems an orchestrator solves that single host Docker does not, draws the control plane versus worker node split, and states one scenario where you would not use Kubernetes and what you would use instead.

Rung 2, Beginner Pods and the Declarative Loop.

Cluster: the Pod as the atomic unit; declarative apply and reconciliation

In Kubernetes the smallest thing you can deploy is not a container but a Pod, a wrapper around one or more tightly coupled containers that share a network address and can share storage. The overwhelmingly common case is one container per Pod; the multi container case is reserved for helpers that must live and die together with the main app, like a sidecar that ships logs or proxies traffic. You define a Pod in a YAML manifest and submit it with, then observe it with, dig into problems with, read its output with, and step inside with. These five verbs are the bread and butter of operating anything on a cluster.

The mental shift here is from imperative to declarative. You do not tell Kubernetes "start this container"; you tell it "this Pod should exist," and a control loop continuously compares desired state to actual state and acts to close the gap. The flip side is that a bare Pod is mortal and unmanaged: if its node dies or you delete it, nothing recreates it, because nothing was told it should keep existing beyond that one object. That limitation is exactly what the next rung fixes, and it is why you almost never run bare Pods in production.

Handle: Write and apply a single container Pod manifest, then exercise the full inspection loop, get, describe, logs, exec, and finally delete the Pod and confirm that nothing brings it back, explaining in a sentence why.

Rung 3, Novice Deployments and ReplicaSets.

Cluster: controllers that keep N replicas alive; the ownership chain and label selectors

Because bare Pods do not self heal, you wrap them in a controller. A Deployment is the workhorse: you declare how many identical replicas you want and which Pod template to stamp out, and the Deployment creates a ReplicaSet whose entire job is to keep exactly that many Pods running. If a Pod crashes or its node vanishes, the ReplicaSet notices the count is short and creates a replacement. Scaling up or down is just editing the replicas number and re applying; the controller reconciles the difference. This three layer ownership chain, Deployment owns ReplicaSet owns Pods, is something you should be able to read directly in output.

The glue holding this together is labels and selectors. A Deployment's Pod template carries labels, and its selector says "I own all Pods matching these labels." This is loose coupling by design: controllers and Services find their targets by label query, not by hard reference. It also explains a beginner trap, editing a Pod that a controller owns is futile, because the controller's reconciliation loop will revert or replace your change to match the template. You change the Deployment, not the Pod. Understanding label selectors deeply pays off everywhere, because Services, network policies, and more all select by the same mechanism.

Handle: Convert a bare Pod into a Deployment with three replicas, delete one of its Pods and watch the ReplicaSet recreate it, then scale to five and back to two by editing only the replicas field, and trace the Deployment becomes ReplicaSet becomes Pod ownership in output.

Rung 4, Novice Services and Stable Networking.

Cluster: stable addressing over ephemeral Pods; ClusterIP, NodePort, LoadBalancer, and cluster DNS

Pods get IP addresses, but those IPs are ephemeral, every reschedule, scale event, or crash can change them. So you never hardcode a Pod IP; instead you place a Service in front of a set of Pods. A Service has a stable virtual IP and, crucially, a stable DNS name within the cluster, and it uses a label selector to continuously track which healthy Pods currently back it. When a Pod dies and a new one replaces it, the Service's endpoint list updates automatically and clients never notice. A Service also load balances: a request to the Service is distributed across the matching Pods rather than pinned to one.

Services come in types that determine reachability. ClusterIP, the default, is reachable only inside the cluster, perfect for internal service to service traffic, and it is how your app talks to its database by name. NodePort opens a fixed port on every node, a blunt instrument mostly used for development or as a building block. LoadBalancer asks the underlying cloud to provision an external load balancer pointing at the Service, which is how you expose something to the public internet on a managed cluster. Knowing which type fits which situation, and that you compose them with the in cluster DNS that lets one Service reach another simply by name, is the foundation of all cluster networking.

Handle: Put a ClusterIP Service in front of a multi replica Deployment, resolve and reach it by its in cluster DNS name from another Pod, then delete a backing Pod and show that the Service still serves traffic uninterrupted via the remaining replicas.

Rung 5, Intermediate Configuration, Secrets, Namespaces, and Resources.

Cluster: externalizing config and secrets; partitioning with namespaces; requests and limits

Hardcoding configuration into an image makes it un promotable across environments, so Kubernetes gives you ConfigMaps for non sensitive configuration and Secrets for sensitive values, both injectable into containers either as environment variables or as mounted files. A vital honesty point: a Secret is only base64 encoded by default, not encrypted, anyone with read access to the object or to etcd can decode it, so real protection means enabling encryption at rest, tightening access, and often integrating an external secrets manager. Treating Secrets as genuinely secret without those steps is a classic false sense of security.

Two more governance tools round out this rung. Namespaces partition a single cluster into logical slices, per team, per environment, per application, giving you scoping for names, access control, and quotas; some resources are namespaced while others (like nodes) are cluster scoped, and knowing which is which prevents confusion. Resource requests and limits are how you tell the scheduler and the node what a container needs: the request is the amount reserved and used to decide placement, and the limit is the ceiling that triggers CPU throttling or an out of memory kill when exceeded. Setting these thoughtfully is the difference between a stable cluster and one where noisy neighbors starve each other.

Handle: Deploy an app in a dedicated namespace that reads non sensitive settings from a ConfigMap and a credential from a Secret (one as an env var, one as a mounted file), set CPU and memory requests and limits on the container, and explain in writing why the Secret is not actually encrypted by default and what you would do about it.

Rung 6, Intermediate Health Probes and Self Healing.

Cluster: liveness, readiness, and startup probes; how readiness gates Service traffic

Self healing is only as good as the cluster's knowledge of what "healthy" means, and that knowledge comes from probes. A liveness probe answers "is this container wedged and in need of a restart?", if it fails repeatedly, the kubelet kills and restarts the container. A readiness probe answers a different question: "can this container accept traffic right now?", if it fails, the Pod is pulled from its Services' endpoint lists but is not restarted, which is exactly right for an app that is temporarily busy, warming a cache, or waiting on a dependency. A startup probe protects slow booting applications by holding off the liveness probe until the app has finished initializing, so a long boot does not get mistaken for a hang.

The readiness to Service link is the conceptual heart of this rung: a not ready Pod is silently removed from rotation, so clients never hit a Pod that cannot serve them, and this is what makes the rolling updates on the next rung safe. The flip side is a pair of classic failure modes you must be able to diagnose. A liveness probe that is too aggressive, too short a timeout, too few retries, causes a healthy but slow app to be killed over and over in a restart loop. A missing or wrong readiness probe sends traffic to Pods that are not ready, causing intermittent errors that are maddening to chase. Tuning probes is judgment, not boilerplate.

Handle: Add all three probe types to a real app, then deliberately misconfigure the liveness probe to trigger a restart loop and observe it, and separately fail the readiness probe to watch the Pod drop out of its Service's endpoints without restarting, then fix both and explain the distinct job of each probe.

Rung 7, Advanced Rolling Updates, Rollbacks, and Ingress.

Cluster: zero downtime deploys gated by readiness; revision history and rollback; HTTP routing via Ingress

Deployments do not just keep Pods alive; they manage change. A rolling update replaces old Pods with new ones gradually, controlled by maxSurge (how many extra Pods may exist during the roll) and maxUnavailable (how many may be down at once). The safety comes from readiness probes: a new Pod only counts toward the rollout once it reports ready, so a broken new version stalls the rollout instead of taking down the service. You watch progress with, can pause and resume, and because the Deployment keeps a revision history, you can roll back to a previous version with a single command when a deploy goes wrong. Being able to reason about why a bad image gets caught, and why an app with no readiness probe can roll out broken Pods to everyone, is the mark of this rung.

Exposing HTTP services to the world is the other half. A LoadBalancer Service per service is wasteful and gives you no HTTP level routing, so you put an Ingress resource (or, increasingly, a Gateway API resource) in front of multiple Services to do host and path based routing and TLS termination from a single entry point. The crucial gotcha: an Ingress object is just declarative intent and does nothing on its own, it requires an Ingress controller (such as one based on NGINX, or a cloud provider's) actually running in the cluster to read those rules and route traffic. Many a first ingress sits inert because no controller was installed.

Handle: Perform a zero downtime rolling update on a running service with tuned surge/unavailable settings, deploy a deliberately broken image and watch readiness stall the rollout, roll back to the good revision, and route two Services behind a single Ingress with host or path based rules and TLS, confirming a controller is present.

Rung 8, Advanced Scaling, Scheduling, and Resource Governance.

Cluster: horizontal autoscaling; how the scheduler places Pods; QoS classes and eviction

Capacity should follow demand, and the HorizontalPodAutoscaler is the primary tool: it watches a metric, CPU utilization, memory, or a custom/external metric, and adjusts a Deployment's replica count up or down within bounds you set. It depends on two things being right: a metrics source must be present, and your containers must have accurate resource requests, because CPU based autoscaling is computed relative to the request. Get requests wrong and the autoscaler chases a phantom target. Distinguish this pod level autoscaling from cluster autoscaling, which adds or removes whole nodes when Pods cannot be scheduled or nodes sit idle, the two operate at different layers and often work together.

Underneath autoscaling is the scheduler, which decides which node each new Pod lands on. It filters nodes by whether they have enough unreserved capacity for the Pod's requests and respects constraints like taints and tolerations (a node repels Pods that do not tolerate its taint) and affinity/anti affinity (spread replicas across nodes, or keep certain Pods together or apart). When resources run short, the Quality of Service class a Pod earned from its requests and limits decides who gets evicted first: BestEffort Pods (no requests/limits) go first, then Burstable, while Guaranteed Pods (requests equal to limits) are protected longest. Being able to diagnose a Pending Pod, no node satisfies its requests, or a taint blocks it, is a core operational skill.

Handle: Configure a HorizontalPodAutoscaler driven by CPU on a load tested app and watch it scale out and back in, then use a taint/toleration or anti affinity rule to control placement, and finally create an intentionally unschedulable Pod and diagnose the Pending cause from events.

Rung 9, Expert RBAC, Security Context, and the Operational Model.

Cluster: least privilege access; container hardening; reading the cluster as a running system

Operating a real cluster means controlling who and what can do anything. Role Based Access Control is built from Roles and ClusterRoles (sets of permitted verbs on resources, namespaced or cluster wide respectively) bound via RoleBindings and ClusterRoleBindings to subjects, human users, groups, or the ServiceAccounts that Pods authenticate as. The discipline is least privilege: grant the narrowest set of permissions that works, scope to a namespace whenever possible, and never hand a workload cluster admin out of convenience. In parallel, you harden workloads with securityContext settings, run as a non root user, drop Linux capabilities you do not need, use a read only root filesystem, and understand that the cluster may enforce baselines through admission controls.

The expert capstone of this rung is treating the cluster as a system you read fluently. That means interpreting events and Pod phases on sight: CrashLoopBackOff (the app keeps dying and Kubernetes is backing off restarts), ImagePullBackOff (the image cannot be fetched), OOMKilled (the container exceeded its memory limit), Evicted (the node reclaimed resources). It means understanding graceful termination, how terminationGracePeriodSeconds and the preStop window let a Pod drain in flight work before SIGKILL, and using PodDisruptionBudgets to cap how many replicas can be voluntarily taken down at once, so a node drain or cluster upgrade cannot accidentally take your whole service offline.

Handle: Create a ServiceAccount with a least privilege Role bound to a single namespace and verify with that it can do exactly what it should and nothing more, harden a Deployment with a non root read only securityContext, and write a short runbook mapping CrashLoopBackOff, ImagePullBackOff, OOMKilled, and Evicted to their first diagnostic step.

Rung 10, Master Architecting the Platform, and Knowing When Not To.

Cluster: the whole control plane and node anatomy; build vs buy; platform thinking and adoption risk

At the top you can reason about the entire machine. The control plane is the API server (the single front door and source of truth), etcd (the consistent key value store holding all cluster state), the scheduler (placement), and the controller manager (the reconciliation loops behind Deployments, Services, and more). On every worker node the kubelet enacts desired state by talking to the container runtime, and kube proxy (or its eBPF based successors) programs Service routing. Plugging into all of this are the extension points: CNI for the pod network, CSI for storage, and the cloud controller integration that wires LoadBalancer Services and node lifecycle to a cloud provider. You do not need to have built these, but you should know how a request flows from to a running container.

Mastery is mostly judgment. You make deliberate build versus buy calls: managed Kubernetes (EKS, GKE, AKS) takes the control plane, upgrades, and much of the operational burden off your plate and is the right default for most teams; self managing is justified only by specific constraints. More fundamentally, you keep asking whether Kubernetes is the right tool at all, a small product may be far better served by a PaaS or serverless platform, and the honest senior engineer says "do not run your own cluster" when that is true. You think in platform terms: GitOps style declarative delivery where the repo is the source of truth, multi tenancy and isolation boundaries, upgrade and disaster recovery strategy, and the very real organizational failure mode of adopting Kubernetes before the complexity is warranted. Verify current API versions and feature maturity against the official documentation, because the platform moves quickly.

Handle: Write a one page architecture note that traces a request from through API server, etcd, scheduler, controller manager, kubelet, and kube proxy to a running Pod; makes an explicit managed vs self managed recommendation for a stated scenario with operational cost reasoning; and names one scenario where the correct answer is to not use Kubernetes at all and what to use instead.


Part 4. High Level Lesson.

Kubernetes, Container Orchestration: The Complete Mini Course.

Kubernetes is the standard system for running containerized applications across a fleet of machines as if they were one big computer. You describe the state you want, this many copies of this app, reachable at this address, with these resources, and a control plane works continuously to make reality match that description, rescheduling around failures without you babysitting it. By the end of this lesson you will be able to reason about a cluster from all the way down to a running container handling a request, operate real workloads safely (deploy, scale, secure, diagnose), and, just as importantly, say out loud when Kubernetes is the wrong tool for the job. The ten levels build strictly: each rests on the vocabulary and mental models of the one before it, so read in order.

How to use this lesson: Work top to bottom. Each level names the capability you're building, teaches every concept in that level's cluster, and gives a "Prove it" hands on artifact, do them for real if you have a cluster (kind or minikube are enough). Ask me questions out loud anytime a mechanism feels fuzzy; that's what this format is for.

The 10 Level Map.

Level 1, Why an Orchestrator, and the Cluster Mental Model.

Capability: Explain in plain English the gap between on one host and running fleets of containers across many machines, know the control plane/worker node split, and state honestly when Kubernetes is overkill.

Concepts in this level's cluster: the problem orchestration solves; cluster anatomy (control plane vs. worker nodes); the declarative interface via kubectl; managed vs. self managed; the operational tax; when Kubernetes earns its keep vs. when something else wins.

Teaching.

on a single machine is simple and honest: you are the only moving part, you know where everything is, and if something breaks you walk over and fix it. The moment you spread containers across many machines, five problems appear simultaneously and none of them has a clean scripting solution: placement (which machine runs what, accounting for capacity), failure (machines crash, containers OOM, bad deploys restart loop, something has to watch and react faster than a human), updates (shifting traffic to new code without downtime, with the ability to reverse in under a minute), discovery (a service's backing container gets replaced and its IP changes, callers need a stable name, not an IP), and coordination (all four of the above interact constantly, scheduling affects discovery, failure recovery re triggers placement, so you need one system holding the whole picture, not four scripts stepping on each other).

Kubernetes is a control system that solves exactly these problems: scheduling (you declare needs, this many replicas, this much memory, and a scheduler works out the geography, continuously, not as a one time deploy), self healing (a continuous loop compares "desired state" to "actual state" and closes any gap, no human needed at 3 a.m.), rolling updates (Kubernetes gradually replaces old containers with new ones, stalling if the new version fails a health check, with one command rollback), and service discovery (every logical service gets a stable name; traffic to that name load balances across whatever is currently healthy, and callers never notice churn behind it).

A cluster has two structurally different layers. The control plane is the brain: it stores desired state and makes decisions. It comprises the API server (the single front door, every read and write from every component and every human goes through it), etcd (the consistent key value store holding all cluster state, the sole source of truth, whose integrity and backup are the foundation of disaster recovery), the scheduler (assigns Pods to nodes), and the controller manager (runs the reconciliation loops behind Deployments, Services, and everything else). The control plane does not run your application containers, it thinks, decides, and stores. Worker nodes are the muscle: machines that actually run your containers, each carrying a kubelet (the node agent that talks to the control plane, pulls images, starts containers, runs health checks) and a container runtime. Nodes take instructions; they don't make placement decisions. In day to day work you essentially never SSH into a node, you interact with the control plane via kubectl, and it interacts with nodes on your behalf.

The interface to all of this is declarative: you write a manifest (YAML) describing the end state you want and submit it with. You do not say "start container X on node Y", you say "there should be a Deployment named web with 3 replicas of image v2," and a control loop drives reality toward that description, retrying as needed and surfacing failures for you to inspect. This is the single most important operating principle in the whole system, you'll feel its consequences at every level below.

Managed Kubernetes (EKS, GKE, AKS, DOKS, etc.) means the cloud provider runs the control plane, its upgrades, and etcd backups for you, the right default for almost everyone. Self managed means you run everything yourself, justified only by regulatory constraints, extreme scale cost math, or specialized hardware. "Managed" is not "zero ops", you still own node upgrades, RBAC, secrets, networking decisions, and all application level concerns.

Kubernetes is not free. It brings a real operational tax: a large learning curve (Pods, Deployments, Services, namespaces, RBAC, networking each have their own mental model, teams spend real weeks reaching comfortable productivity), layered networking complexity (Pod network, Service routing, Ingress, sometimes a mesh, each a place to misdiagnose), a version upgrade cadence you must track, a large security surface, and an observability burden (logs, metrics, events, node health all need tooling).

Kubernetes earns its keep when you have many services that need reliable multi machine operation with automatic self healing and rolling updates that would otherwise require significant bespoke tooling; when you're joining a cluster your org already runs (the tax is already paid); or when you have real placement requirements, GPU nodes, availability zone spread, tenant isolation. It loses to something simpler when: you have one service on modest traffic (a PaaS, Heroku, Render, Railway, Fly.io, or a well tended VM with Docker Compose gets you deployments and scaling in an afternoon); your workload is event driven with unpredictable traffic (serverless, Lambda, Cloud Run, pays per invocation and scales to zero for free); you need a production database (use a managed database service, not a Pod); or your product is early stage and you're not sure it will survive contact with users (the iteration speed cost of a cluster is real, and you can migrate later). Adopting Kubernetes before you need it is one of the most expensive mistakes a small team makes, a strong engineer says so out loud.

Prove it: Write a one page note that names three concrete problems an orchestrator solves that single host Docker does not, draws the control plane versus worker node split, and states one scenario where you would not use Kubernetes and what you would use instead.

Level 2, Pods and the Declarative Loop.

Capability: Understand the Pod as the smallest deployable unit, write and operate a Pod manifest through the full inspection loop, and grasp why a bare Pod is mortal.

Concepts in this level's cluster: the Pod as atomic scheduling unit; what a Pod actually shares (network namespace, volumes); one container per Pod as the default, sidecars/init containers as exceptions; manifest anatomy (apiVersion, kind, metadata, spec); the five everyday kubectl verbs (apply, get, describe, logs, exec); the declarative loop (desired vs. observed state); Pod mortality; Pod phases.

Teaching.

Kubernetes never schedules individual containers, it schedules Pods. A Pod is a wrapper around one or more tightly coupled containers that share a network namespace (same IP, they reach each other on localhost, and a port used by one collides with the other exactly like two processes on one machine) and can share mounted volumes. Once the scheduler commits a Pod to a node, every container in it runs on that same node, there's no splitting a Pod across machines. This co location guarantee is the entire reason the abstraction exists: it's for processes that need near zero latency communication or a shared filesystem segment, not general convenience.

The overwhelming common case is one container per Pod, treat multi container Pods as the exception. The legitimate pattern is the sidecar: a helper sharing the Pod's lifecycle and network that extends the main container without modifying it (a log shipper, a metrics exporter, a service mesh proxy). The test for whether two containers belong in one Pod: would you ever want to scale them independently? If yes, they're separate Pods (connected via a Service, next level). Init containers are a related but distinct pattern, they run to completion, one after another, before any main container starts, used for setup tasks like waiting on a dependency or running a migration.

A minimal manifest has four top level fields: apiVersion (schema version, v1 for core objects like Pod, for Deployments), kind (the object type), metadata (identity, name, and labels, which are load bearing key value tags other objects use to find this one, not decoration), and spec (desired state, for a Pod, dominated by the containers list, each needing at least name and image).

You'll use five kubectl verbs constantly. is declarative: it submits desired state, creating or updating the object, never issue this like a sequential imperative script, it's idempotent and order rarely matters between independent objects. reads state ( adds node/IP; dumps the authoritative full object; watches live). is your first debugging stop, it prints spec, status, and critically an Events section at the bottom, a timestamped log of everything the cluster has done or noticed about the object (scheduling decisions, image pulls, probe failures). streams stdout/stderr ( follows live; is essential after a crash, it shows the dead container's output, since default logs show only the current instance); logs vanish forever once a Pod is deleted unless you have log aggregation. opens a shell inside a running container for live inspection, it requires the container to actually be running, so it's useless against a crashed one (use instead there).

The declarative loop is the core mental model of the whole system: doesn't tell the cluster to "start a container", it writes a document to etcd (via the API server) saying "a Pod with these characteristics should exist." That's desired state. Separately, a continuous reconciliation loop compares desired state to observed state (what's actually running) and takes action to close any gap, this is what "self healing" means mechanically. If you manually kill the process inside a container, the kubelet notices the container exited and restarts it, not because you asked in that moment, but because the standing desired state still says it should be running.

This leads to the most important lesson 2 surprise: a bare Pod does not come back when deleted. Delete it, or let its node die, and nothing recreates it, because nothing declared that a Pod with that name should continuously exist. You declared it once; it ran; it's gone; the desired state that said "exist" was itself removed along with the object. This is correct behavior, not a bug, the flaw would be running bare Pods in production and being surprised. Bare Pods are for learning, debugging, one shot tasks; everything real goes behind a controller (Level 3's entire subject).

Pod phases, seen in the STATUS column: Pending (accepted but not yet scheduled/started, commonly no node fits its needs, or the image is still pulling), Running (at least one container up, note this does NOT mean healthy, just running), Succeeded (all containers exited 0, normal for batch/init work), Failed (a container exited non zero and won't self restart), Unknown (node lost contact with the control plane).

Prove it: Write and apply a single container Pod manifest, then exercise the full inspection loop, get, describe, logs, exec, and finally delete the Pod and confirm nothing brings it back, explaining in a sentence why.

Level 3, Deployments and ReplicaSets.

Capability: Use a Deployment to keep N replicas alive automatically, scale by editing replicas, and read the Deployment becomes ReplicaSet becomes Pod ownership chain.

Concepts in this level's cluster: the ReplicaSet's single job; the Deployment as the layer you actually use; ownerReferences and cascading garbage collection; labels/selectors as the loose coupling mechanism; the futility of editing a controller owned Pod; scaling as editing the desired count; self healing observed live.

Teaching.

A bare Pod's mortality (Level 2) is fixed by wrapping it in a controller whose entire job is counting. A ReplicaSet does exactly one thing: ensure that at any moment, exactly N running Pods exist matching a given label selector. Every reconciliation cycle it queries for matching Pods, counts the healthy ones, creates more if short, deletes excess if over. It has zero opinion about what code is running or whether it's healthy in a business sense, narrow focus by design. Think of it as a thermostat: it doesn't care which air molecules are warm, only that the reading matches the dial.

You will almost never write directly, you write. A Deployment owns one or more ReplicaSets: it holds the Pod template, and when you first apply it, it creates a ReplicaSet, which creates Pods. Names cascade: becomes (ReplicaSet) becomes (Pod). The hash in the ReplicaSet name is derived from the Pod template, change the template (new image, new env var) and the Deployment creates a new ReplicaSet with a new hash while scaling the old one to zero. This is the foundation of rolling updates (Level 7).

Kubernetes formalizes parent child relationships via ownerReferences in every child object's metadata, a Pod's ownerReferences points to its ReplicaSet, which points to its Deployment. The garbage collector watches this field: delete a Deployment and the cascade proceeds Deployment becomes ReplicaSet becomes Pods automatically (override with if you deliberately want to leave Pods running, which you almost never do).

The mechanism tying it all together is the label selector, the same loose coupling pattern you'll see reused by Services, RBAC adjacent constructs, and the HPA. A Deployment manifest has labels in two places that must match: spec.selector.matchLabels (the query the ReplicaSet uses to find "its" Pods) and spec.template.metadata.labels (the labels stamped onto every Pod it creates). If these don't match, you get zero managed Pods or a rejected manifest (modern Kubernetes validates this on admission). Selector labels only need to be a subset of template labels, extra labels on the template are fine for humans, monitoring, or a Service to key off.

This explains a classic beginner trap: editing a Pod that a controller owns is futile. on a Deployment managed Pod might show a change momentarily, but the ReplicaSet's reconciliation loop notices the drift from its stored template and reverts or replaces the Pod, your edit is lost. The mental model: controller owned Pods are cattle, not pets. You change the herd's breeding spec (the Deployment), not one animal.

Scaling is just editing spec.replicas and re applying (or the imperative shortcut ), the ReplicaSet controller does the rest within seconds. Scaling down terminates excess Pods essentially arbitrarily among the interchangeable replicas, this interchangeability is exactly why Deployments suit stateless apps and not stateful ones (which want StatefulSet, offering stable per replica identity and storage; DaemonSet is the sibling for exactly one per node workloads like log collectors, both named here, not deep dived).

Watching self healing live is the "aha": apply a 3 replica Deployment, watch with, delete one Pod by name in another terminal, and observe it enter Terminating, vanish, and a replacement with a different name and IP appear within seconds. This immediately previews Level 4's problem: if replacement Pods get new IPs every time, how does anything else reliably reach this app?

Prove it: Convert a bare Pod into a Deployment with three replicas, delete one of its Pods and watch the ReplicaSet recreate it, then scale to five and back to two by editing only the replicas field, tracing the Deployment becomes ReplicaSet becomes Pod ownership in output.

Level 4, Services and Stable Networking.

Capability: Put a stable, DNS addressable Service in front of a set of Pods, understand how it tracks healthy backends, and choose the right exposure type.

Concepts in this level's cluster: why Pod IPs are ephemeral; what a Service provides (virtual IP, DNS name, load balancing); Endpoints/EndpointSlices and the readiness link; kube proxy as the enforcement layer; in cluster DNS naming; Service types (ClusterIP, NodePort, LoadBalancer, ExternalName); the ports trifecta.

Teaching.

Every Pod replacement, crash, scale event, rolling update, node failure, hands out a brand new IP from the cluster's address pool. If anything hardcodes a Pod IP, it will break; the only question is when. A Service exists to solve exactly this: it's an object providing (1) a stable virtual IP (ClusterIP) that never changes as long as the Service exists, (2) a stable DNS name in the format (short name resolves within the same namespace; cross namespace calls need at minimum, a common gotcha), and (3) load balancing across whichever Pods currently match its label selector and are healthy.

The mechanical link between a Service's declaration and the living set of Pods behind it is the Endpoints controller: it watches all Pods, and whenever one appears/disappears it re evaluates whether the Pod's labels match the Service's selector and whether the Pod is ready. The resulting Endpoints/EndpointSlices object is the real time, ground truth list of pairs currently eligible for traffic, inspect it with. Crucially, readiness gates this list: a Pod that exists but hasn't passed its readiness check (Level 6) is invisible to the Service. This is the seed of everything rolling updates rely on later.

kube proxy runs on every node and is the enforcement layer: it watches Endpoints and programs kernel level rules (iptables or IPVS traditionally, eBPF in newer setups) so that a packet destined for the Service's virtual IP gets rewritten to a real Pod IP. It's not a proxy sitting in the data path after setup, it programs the kernel and gets out of the way. Because this happens at layer 4 (TCP/UDP), load balancing is not session aware by default, two requests from the same client can land on different Pods. If you need affinity, exists but is blunt; real sticky session logic belongs in an Ingress or service mesh, or better, make your app stateless.

Every cluster runs an in cluster DNS server (typically CoreDNS) that every Pod's resolv.conf points to automatically, giving every Service a resolvable name, this is why app configs commonly say rather than an IP.

Service types determine reachability. ClusterIP (the default, omit type to get it) is reachable only inside the cluster, the right choice for the overwhelming majority of internal traffic and a sane security default since nothing is exposed unless you explicitly ask. NodePort builds on ClusterIP by additionally opening a fixed port (30000, 32767 by default) on every node, useful for bare metal/dev, a poor production choice (node IPs can change, no smart health checking, limited port range). LoadBalancer builds on NodePort by asking the cloud provider to provision a real external load balancer pointed at it, the straightforward way to expose one service to the internet, but each one is a separate billed cloud resource, so twenty externally exposed Services means twenty load balancers, expensive and messy (Ingress, Level 7, is the fix). ExternalName is a DNS only alias to an external hostname, rarely used, worth just knowing exists.

The ports trifecta trips up beginners: port (what other Pods connect to on the Service), targetPort (the port the actual container listens on, commonly different from port, e.g., expose 80 while the app listens on 8080), and nodePort (only for NodePort/LoadBalancer, the port opened on every node).

Prove it: Put a ClusterIP Service in front of a multi replica Deployment, resolve and reach it by its in cluster DNS name from another Pod, then delete a backing Pod and show that the Service still serves traffic uninterrupted via the remaining replicas.

Level 5, Configuration, Secrets, Namespaces, and Resources.

Capability: Externalize config and secrets, partition workloads into namespaces, and set resource requests/limits that drive scheduling and throttling correctly.

Concepts in this level's cluster: ConfigMaps (injection paths, update semantics); Secrets (base64 vs. encryption, real protection measures); namespaces (partitioning, namespaced vs. cluster scoped resources, the default trap); ResourceQuota and LimitRange; requests vs. limits; QoS classes preview (Guaranteed/Burstable/BestEffort).

Teaching.

Baking configuration into an image ties that image to one environment and forces a rebuild for every promotion. ConfigMaps hold non sensitive key value or file like data, injectable either as environment variables (envFrom/configMapKeyRef, snapshotted at Pod startup; the process never sees a later update without a restart) or as mounted files (each key becomes a file under a mount path; the kubelet eventually syncs updates in place without a restart, though your app must itself watch for the file changing, this isn't automatic at the app level, and the exact sync latency is an implementation detail worth checking against your cluster version). The practical rule: if your app reads config once at boot, env vars and files are equivalent (both need a rollout to pick up changes); if it hot reloads, only mounted files give you the plumbing.

Secrets look structurally identical but hold base64 encoded values. The central honesty point of this level: base64 is reversible encoding, not encryption. Anyone with access, or direct etcd access, can trivially decode it, most clusters do not enable encryption at rest by default. Real protection requires layering: (1) encryption at rest on the API server (a KMS or local key, a cluster level config, not a per Secret toggle), (2) tight RBAC so only ServiceAccounts/humans who need a Secret can get/list/watch it, (3) an external secrets manager (Vault, AWS/GCP Secrets Manager) storing the real value outside the cluster and injecting a reference or short lived token instead, (4) never logging Secret values, and (5) never committing Secret manifests to git (use sealed secrets, SOPS, or CI injection). Between env vars and mounted files for Secrets specifically, mounted files are safer, env vars leak into child process environments, and crash dumps; files live in a tmpfs mount, inaccessible outside the reading process.

A namespace is a logical partition scoping names (unique within a namespace, not across), access control, and quotas, split by environment, team, or application, or some mix. Everything you create should specify a namespace explicitly; the default namespace trap is real, quick experiments land there and, unaddressed, accumulate with no quota enforcement and loose RBAC. Not everything is namespaced: Pods, Deployments, Services, ConfigMaps, Secrets, ServiceAccounts, Roles, ResourceQuotas, and PersistentVolumeClaims are namespaced; Nodes, PersistentVolumes, ClusterRoles/ClusterRoleBindings, Namespaces themselves, and StorageClasses are cluster scoped. This matters directly for RBAC (Level 9): a Role only grants access within its own namespace; cluster scoped resources need a ClusterRole.

ResourceQuota caps a namespace's aggregate consumption (total CPU/memory requests/limits, object counts) so no one team can starve others sharing a cluster; LimitRange sets default and max per container values so containers that forget to set requests/limits still get sane ones injected.

Resource requests and limits are the scheduling and runtime contract every container should declare. CPU is expressed in millicores ( = a quarter core) and is compressible, exceed the limit and you're throttled, not killed. Memory is in bytes (Mi/Gi) and incompressible, exceed the limit and the kernel's OOM handler kills the container outright (OOMKilled). Requests are the scheduler's currency: placement decisions are based on the sum of requested (not actually used) resources versus a node's allocatable capacity, a node can sit at 10% real usage and still be "full" from the scheduler's point of view if requests already sum to capacity. Limits are the runtime ceiling, enforced via cgroups after placement. The gap between request and limit is burst room, this is the seed of the QoS classes (fully covered in Level 8): BestEffort (no requests/limits set at all, evicted first under pressure), Burstable (request below limit on at least one container), Guaranteed (every container's request equals its limit, most protected, but note the hidden cost: no burst headroom means a legitimate traffic spike triggers throttling or OOM even when the node has spare capacity to give).

Three concrete failure modes justify setting these deliberately: noisy neighbor starvation (no limits becomes one container consumes all CPU on a node), unschedulable surprises (no requests becomes the scheduler under accounts and overloads nodes silently), and surprise OOMKills (no memory limit becomes a leak runs unchecked until the node itself runs out, causing a wider eviction cascade instead of one targeted kill).

Prove it: Deploy an app in a dedicated namespace that reads non sensitive settings from a ConfigMap and a credential from a Secret (one as an env var, one as a mounted file), set CPU and memory requests and limits on the container, and explain in writing why the Secret is not actually encrypted by default and what you would do about it.

Level 6, Health Probes and Self Healing.

Capability: Configure liveness, readiness, and startup probes correctly, and diagnose the classic probe failure modes.

Concepts in this level's cluster: the kubelet as probe runner; probe mechanisms (httpGet/tcpSocket/exec); the shared parameters (initialDelaySeconds, periodSeconds, timeoutSeconds, failureThreshold, successThreshold); liveness (restart trigger); readiness (traffic gate, tied to Endpoints); startup (boot grace period); shallow vs. deep checks; the readiness to endpoints propagation chain.

Teaching.

Self healing (Level 3) is only as smart as the cluster's definition of "healthy," and that definition comes entirely from probes, run directly by the kubelet on each node. There are three kinds, and they answer three genuinely different questions with two genuinely different consequences. Every probe uses one of three mechanisms: httpGet (a 2xx, 3xx response passes; anything else, including timeout, fails, the common case for web apps), tcpSocket (a successful connection passes, for non HTTP services like databases), or exec (exit code 0 passes, the escape hatch, but costly at high frequency since it spawns a process each check). Every probe shares five tunable parameters: initialDelaySeconds (wait before the first check), periodSeconds (check interval, default 10), timeoutSeconds (how long to wait for a response before counting a failure, default 1 second, dangerously short for anything doing real work), failureThreshold (consecutive failures before acting, default 3), and successThreshold (consecutive passes to reset, must be 1 for liveness/startup, tunable for readiness to prevent flapping).

The liveness probe answers "is this container wedged?" On repeated failure, the kubelet kills and restarts it, same as if the container had crashed on its own. Liveness must be shallow and check only the app's own process, never a downstream dependency. If it checks a database and the database goes down, every replica fails liveness simultaneously, all restart simultaneously, and you've turned a ten second downstream blip into an extended total outage. This is one of the single most destructive misconfigurations in Kubernetes operations.

The readiness probe answers a completely different question: "can this Pod take traffic right now?" On failure, the kubelet updates the Pod's condition and the Endpoints controller removes it from every Service's endpoint list, the container is not killed and keeps running; it just silently drops out of rotation until it passes again. This is correct for warm up (loading a cache), transient dependency failure, voluntary shedding during graceful shutdown, or backlog draining. Readiness can reasonably be deeper than liveness, checking a database connection is fine here, because "can't reach the DB" legitimately means "shouldn't get traffic."

The startup probe solves the slow boot problem that a fixed initialDelaySeconds can't handle well: while a startup probe is configured, both liveness and readiness are suppressed until it passes once. Its effective max boot window is (e.g., 30 no 10s = 300 seconds). Without it, you either kill a legitimately still booting app with a liveness probe that fires too early, or waste time padding initialDelaySeconds defensively for every fast booting instance too.

The readiness to Endpoints link is the conceptual heart of this level: propagation runs kubelet becomes API server (Pod condition updated) becomes Endpoints controller (recomputes the Service's Endpoints, moving the Pod's IP to notReadyAddresses) becomes kube proxy on every node (reprograms routing rules). This isn't instantaneous, typically under a second or two in a healthy cluster, longer under load, which is exactly why graceful shutdown sequences add a brief preStop delay: there's a real window between "Pod starts shutting down" and "every kube proxy has actually stopped routing to it."

The two classic failure modes to be able to diagnose on sight: a too aggressive liveness probe (too short timeout or too low failureThreshold) kills a healthy but momentarily slow app repeatedly, producing CrashLoopBackOff with escalating backoff delays even though nothing is actually wrong, the fix is raising timeoutSeconds above your measured P99 response time with headroom, and never letting liveness touch a dependency. A missing or misconfigured readiness probe means Pods are treated as ready the instant their container starts, seconds after launch, long before the app can actually serve, so traffic hits Pods mid boot or mid cache warm and produces intermittent, maddening errors. Both distinctions matter concretely at Level 7: it's the readiness probe specifically that makes rolling updates safe.

Prove it: Add all three probe types to a real app, then deliberately misconfigure the liveness probe to trigger a restart loop and observe it, and separately fail the readiness probe to watch the Pod drop out of its Service's endpoints without restarting, then fix both and explain the distinct job of each probe.

Level 7, Rolling Updates, Rollbacks, and Ingress.

Capability: Drive a zero downtime rolling update, tune its safety knobs, roll back cleanly, and route multiple Services through one Ingress with TLS.

Concepts in this level's cluster: the Deployment update lifecycle; maxSurge/maxUnavailable; readiness as the rollout safety gate; rollout observability and control (status/pause/resume/history/undo); Recreate vs. RollingUpdate strategies; Ingress and why it exists; the inert Ingress gotcha (controller required); Gateway API as the emerging successor.

Teaching.

When you change a Deployment's Pod template, new image tag, new env var, new resource limit, the controller doesn't patch the existing ReplicaSet; it creates a brand new one with the updated template hash and conducts a gradual handoff: scale the new ReplicaSet up by an increment, and only once those new Pods report Ready does it scale the old ReplicaSet down by a matching increment, alternating until the transition completes. The old ReplicaSet isn't deleted, it's kept at zero replicas holding its template, which is exactly your rollback target (revisionHistoryLimit controls how many past revisions are retained, default 10).

Two fields control the pace and safety of this handoff. maxSurge caps how many Pods above the desired count may exist at once (higher = faster rollout, more temporary resource use). maxUnavailable caps how many Pods below the desired count may be not Ready at once (higher = faster, but more capacity dip). A common conservative production default is, always scale up first, never sacrifice live capacity; the faster default (25%/25%) trades safety for speed. Setting both to zero is invalid, no progress would be possible.

Readiness is the entire safety mechanism here, this is the direct payoff from Level 6. The controller only counts a Pod as advancing the rollout once it's Ready, not merely running. Deploy a broken image and the new Pods start, fail their readiness probe, and sit not Ready, the controller refuses to scale the old ReplicaSet down further (that would violate maxUnavailable), so the rollout stalls rather than replacing all healthy capacity with broken capacity. Without a readiness probe at all, Pods are considered Ready the instant their container starts, and a broken rollout will happily replace everything with garbage.

You control and observe a rollout with a small set of commands: streams progress and blocks until success/failure (usable as a CI gate), /resume freeze and release mid flight (useful for a manual canary check), lists retained revisions, and (optionally ) rolls back, itself just another readiness gated rollout, scaling the old template back up. progressDeadlineSeconds (default 10 minutes) auto flags a stalled rollout as failed if it makes no progress within the window.

kills all Pods before starting any new ones, an intentional downtime window, appropriate only when two versions genuinely cannot coexist (a breaking schema migration, a singleton process). Blue green and canary are patterns layered on top of these primitives (toggling a Service selector between two Deployments, or running a small second Deployment sharing a Service), not built in strategy types, and out of this lesson's deep scope. Also worth internalizing as a pitfall: restores the Deployment's compute layer spec only, it does not touch a database migration or any external state a bad deploy already applied.

Ingress exists because a LoadBalancer per Service is expensive and ignores the rich semantic structure of HTTP. An Ingress object declares host and path based routing rules and TLS termination across multiple Services from one entry point, one load balancer, one IP, one certificate. TLS is decrypted at the Ingress (the cert lives in a Secret referenced by the Ingress spec) so backends receive plain HTTP.

The inert Ingress gotcha is the single most common first timer trap: an Ingress object is pure declared intent, the API server stores it and does nothing further unless an Ingress controller (NGINX based, cloud native, etc.) is actually running in the cluster watching for Ingress objects. Without one, the Ingress is valid YAML with zero effect on traffic, and no error surfaces on the object itself. The ingressClassName field (referencing a registered IngressClass) is how you bind an Ingress to a specific controller, install and confirm the controller and its class first, then create Ingress objects.

Gateway API is the evolving, role oriented successor, splitting routing configuration across GatewayClass/Gateway/HTTPRoute objects scoped to different operational roles (infrastructure provider, cluster operator, app developer), better suited to multi team clusters. Ingress remains dominant in most production clusters today; check current maturity of your controller's Gateway API support before betting on it for a new deployment.

Prove it: Perform a zero downtime rolling update on a running service with tuned surge/unavailable settings, deploy a deliberately broken image and watch readiness stall the rollout, roll back to the good revision, and route two Services behind a single Ingress with host or path based rules and TLS, confirming a controller is present.

Level 8, Scaling, Scheduling, and Resource Governance.

Capability: Configure CPU driven autoscaling correctly, reason about how the scheduler places Pods, and diagnose Pending Pods from events.

Concepts in this level's cluster: the HorizontalPodAutoscaler control loop; why CPU% depends on accurate requests; the metrics pipeline (metrics server, custom metrics); pod autoscaling vs. cluster autoscaling vs. VerticalPodAutoscaler; the scheduler's filter then score model; taints/tolerations; affinity/anti affinity; QoS classes and eviction order (full treatment); diagnosing Pending.

Teaching.

Capacity should track demand the way cruise control tracks a target speed. The HorizontalPodAutoscaler (HPA) is a controller, just like the Deployment controller: every sync cycle (roughly every 15 seconds) it fetches a metric, computes, clamps to your minReplicas/maxReplicas, and writes the new count back to the target Deployment, it never touches Pods directly, it just sets the replica field and lets the existing ReplicaSet machinery do the rest. It rounds up (ceil) deliberately, to avoid under provisioning from rounding. Stabilization windows prevent thrashing: scale down waits for sustained low utilization (minutes, by default) before removing replicas, while scale up is more aggressive by design, since overload is more dangerous than mild over provisioning.

The single most important mechanical fact in this level: CPU utilization percentage is computed as, it is entirely relative to the resource request you set (Level 5), not to actual node capacity. Set the request too low and the HPA sees phantom high utilization and pegs replicas at max; set it far too high and it sees low utilization and never scales out even under real load; set no request at all and the denominator is undefined and CPU based scaling simply cannot function. Calibrating requests accurately isn't optional, it's the speedometer the whole loop depends on.

The metrics pipeline needs to exist and be healthy: metrics server scrapes kubelets and serves the CPU/memory numbers both and the HPA need, if errors, HPA is frozen. Scaling on application level signals (queue depth, request rate) needs a custom metrics adapter bridging your monitoring system into the Custom Metrics API; the HPA formula applies identically once such a metric is registered.

Distinguish three related but different levers. HPA (pod level) adds/removes replicas of a workload. Cluster Autoscaler (node level) adds/removes whole nodes, it watches for Pods stuck Pending due to lack of capacity and asks the cloud to provision more, or drains and removes underused nodes. These cooperate: HPA adds replicas becomes they go Pending because the cluster is full becomes CA provisions a node becomes they schedule; load drops becomes HPA removes replicas becomes node empties becomes CA removes it. VerticalPodAutoscaler (VPA) is a third, separate lever operating on a different axis entirely, right sizing an individual Pod's own requests/limits over time rather than changing replica count; it's typically kept separate from HPA to avoid the two fighting over the same metric.

The scheduler assigns every new Pod to a node in two phases. Filtering eliminates nodes that cannot satisfy hard requirements, most fundamentally, whether allocatable capacity minus already reserved requests can fit this Pod's requests, plus taint/toleration and required affinity constraints. Scoring ranks the surviving candidates by spreading across nodes/zones, balancing utilization, and preferring nodes with the image already cached, among other signals; the highest score wins. Critically, the scheduler reasons entirely in terms of requests, never actual runtime usage, a node with 3.9 of 4 CPU already requested fails the filter for a new 0.2 CPU request Pod even if every existing Pod is idle. This is a deliberate reservation based guarantee, not a best effort guess.

A taint on a node repels Pods lacking a matching toleration, NoSchedule blocks new Pods only; NoExecute also evicts existing untolerating Pods. Think "members only" sign (taint) and membership card (toleration), holding the card removes the barrier but doesn't force placement there; pair a toleration with nodeAffinity/nodeSelector to actually target the node. Affinity/anti affinity are richer than taints, expressible as preferences (, soft) or requirements (, hard). nodeAffinity targets node labels; podAntiAffinity (the more common of the pod targeting pair) targets co location with other Pods, the canonical use is spreading replicas across nodes so one node failure doesn't take the whole service down. Be careful with required anti affinity at scale: it caps your maximum schedulable replicas at the number of distinct topology buckets (3 nodes means never more than 3 replicas with required hostname anti affinity), prefer preferred unless you have a genuine hard requirement. Topology spread constraints are the more modern, ergonomic way to express spread with an explicit allowed skew, without hand writing per Pod anti affinity rules.

QoS classes, fully assembled from Level 5's foundation, are derived, never set directly, from a Pod's requests/limits, and they determine eviction order when a node comes under memory pressure: Guaranteed (every container's request equals its limit, last evicted, most predictable), Burstable (a request set below the limit on at least one container, can burst when the node has room, evicted after BestEffort), BestEffort (no requests/limits at all, evicted first, often with no OOM killer grace period). If you deploy something with no resources block "because it works in dev," you have implicitly told Kubernetes to sacrifice it first under any stress.

Diagnosing a Pending Pod is a core operational skill, and it is almost always a thirty second job if you read the right thing: and scroll to Events for a FailedScheduling message. Common causes and their literal event text: "Insufficient cpu/memory" (no node's spare requested capacity fits this Pod), "node(s) had untolerated taint" (missing toleration), "didn't match pod affinity/anti affinity rules" (an unsatisfiable required rule), "exceeded quota" (a ResourceQuota blocks it). Guessing, redeploying, deleting, scaling, without reading the event first is the mistake to avoid.

Prove it: Configure a HorizontalPodAutoscaler driven by CPU on a load tested app and watch it scale out and back in, then use a taint/toleration or anti affinity rule to control placement, and finally create an intentionally unschedulable Pod and diagnose the Pending cause from events.

Level 9, RBAC, Security Context, and the Operational Model.

Capability: Design least privilege access, harden workloads at the Linux level, and read the cluster's live signals (phases, events, termination reasons) fluently under pressure.

Concepts in this level's cluster: RBAC (Roles/ClusterRoles, RoleBindings/ClusterRoleBindings, ServiceAccounts, least privilege, ); the default ServiceAccount trap; token automounting; securityContext (runAsNonRoot, readOnlyRootFilesystem, allowPrivilegeEscalation, dropped capabilities, seccomp); Pod Security admission; reading Pod phases and the four core failure statuses; graceful termination (preStop, terminationGracePeriodSeconds); PodDisruptionBudget.

Teaching.

Every request to the API server passes through authentication (who are you?), authorization (are you allowed?), admission control (should this specific object be accepted?), validation, and persistence. RBAC is the standard authorization layer. A Role lives in a namespace and declares allowed verbs (get, list, watch, create, update, patch, delete) on resources within that namespace only, it never crosses namespace boundaries. A ClusterRole is structurally identical but cluster scoped: it can grant permissions across all namespaces and on cluster scoped resources (nodes, PersistentVolumes) that don't belong to any namespace, because of this reach, grant ClusterRoles sparingly. A RoleBinding attaches a Role (or, scoped down, a ClusterRole) to subjects, users, groups, or ServiceAccounts (the identity a Pod authenticates to the API server as; RBAC is granted to ServiceAccounts, not directly to workloads). A ClusterRoleBinding does the cluster wide equivalent.

The default ServiceAccount trap: every namespace auto creates a default ServiceAccount, and any Pod that doesn't specify one gets it. This is safe as long as default has no bindings, but a shortcut someone took under time pressure  turns every future Pod in that namespace into a loaded gun: any compromised container inherits cluster admin. Discipline: a named ServiceAccount per workload, granted only what it demonstrably needs, default left empty. Every Pod also mounts a ServiceAccount token by default at a fixed path, if a workload never calls the API, set on both the ServiceAccount and Pod spec to shrink blast radius. Always verify, don't assume: returns yes/no; enumerates everything a subject can do. Re run these after any RBAC change, checking both what should be allowed and what should be denied. Wildcards  are the RBAC equivalent of a master keycard, avoid them in application level bindings.

securityContext operates at a different, orthogonal layer, not what the Kubernetes API allows, but what the container process can do on the Linux host. (refuse to start if the image's default user is root) paired with is basic hygiene, many kernel vulnerabilities are only exploitable as root. mounts the container's root filesystem read only, one of the highest value, lowest cost hardening moves available, since a compromised process can't write malware or a backdoor to disk (mount emptyDir volumes for the specific paths, etc., an app legitimately needs to write). blocks a process from gaining more privilege than its parent via setuid/setgid. Dropping Linux capabilities (, then adding back only what's genuinely needed, e.g. NET BIND SERVICE) applies the same drop all then add minimum discipline to root's individually decomposed powers. Seccomp's RuntimeDefault profile blocks a set of known dangerous syscalls at low friction and is a reasonable default for most workloads.

Individual securityContext fields only matter if actually set, Pod Security admission (PSA) is the built in mechanism that enforces one of three profiles at the namespace level via labels: privileged (unrestricted, for infra namespaces), baseline (blocks known privilege escalation paths but still permits root), restricted (enforces non root, read only root filesystem, dropped capabilities, no escalation, seccomp, the target for security sensitive workloads). enforce/warn/audit labels let you roll this out safely, warn and audit first to see what would break, then enforce.

Reading the cluster fluently under incident pressure means recognizing Pod phases (Pending, Running, Succeeded, Failed, Unknown) and, more usefully, the specific statuses and their first diagnostic step, this is the operational reflex that separates an operator from someone who can only redeploy and hope:
CrashLoopBackOff, container keeps crashing; kubelet restarts with exponential backoff. First step: (the dead instance's logs, not the current one). Exit code 137 = SIGKILL (often OOM or a liveness kill); 143 = SIGTERM.
ImagePullBackOff, image can't be fetched; container never started, so no logs exist at all. First step: and read the Events section, the message is explicit (wrong name/tag, missing/expired pull secret, unreachable registry).
OOMKilled, exceeded its memory limit; the kernel's OOM handler killed it. This is a per container limit problem, never a node memory problem, a node can have 500 GiB free and still OOMKill a container over its 256Mi limit. First step, confirm the reason and the configured limit, then decide whether the limit is too tight or the app leaks.
Evicted, the node reclaimed resources under pressure (memory/disk), taking Pods in QoS order (BestEffort first). First step, check Conditions for MemoryPressure/DiskPressure, and check whether affected Pods were BestEffort.

is the single most useful diagnostic surface overall, its Events section is where the cluster narrates exactly what happened, in order, with timestamps.

Graceful termination follows a fixed sequence: the Pod is pulled from Service Endpoints immediately (new traffic stops routing to it) becomes a preStop hook runs if defined (letting the app drain) becomes SIGTERM is sent to the main process becomes the kubelet waits up to terminationGracePeriodSeconds (default 30s, a maximum, not a fixed wait; the app can exit early) becomes if anything's still running, SIGKILL forcibly ends it. Common failures: an app that ignores SIGTERM and always gets SIGKILL'd (fix: handle the signal, drain in flight work, exit cleanly); a grace period shorter than actual drain time for long poll clients or in flight batch work (fix: raise the period to match); or a preStop sleep mistaken for a substitute for SIGTERM handling, the hook runs concurrently with SIGTERM delivery, it doesn't delay it.

A PodDisruptionBudget (PDB) caps how many replicas may be voluntarily disrupted at once, node drains, cluster upgrades, as opposed to involuntary disruption (hardware failure), which a PDB cannot and does not constrain. means a drain will block after evicting Pods down to that floor until a replacement is scheduled and ready. Without a PDB, can evict every replica of a service simultaneously if they all happen to sit on one node, a real, common incident. Pairing a PDB with the anti affinity rules from Level 8 (so fewer replicas ever land on one node in the first place) is the standard defense in depth.

Prove it: Create a ServiceAccount with a least privilege Role bound to a single namespace and verify with that it can do exactly what it should and nothing more, harden a Deployment with a non root read only securityContext, and write a short runbook mapping CrashLoopBackOff, ImagePullBackOff, OOMKilled, and Evicted to their first diagnostic step.

Level 10, Architecting the Platform, and Knowing When Not To.

Capability: Trace a request through the entire control plane and node stack, make a defensible managed vs self managed call, and name when the right answer is not to use Kubernetes at all.

Concepts in this level's cluster: the full control plane anatomy (API server pipeline, etcd, scheduler, controller manager); node components (kubelet, kube proxy/eBPF, container runtime/CRI); extension points (CNI, CSI, cloud controller manager); the complete request flow narrative; managed vs. self managed build vs buy; the Kubernetes vs not Kubernetes decision; platform level concerns (GitOps, multi tenancy, upgrade/version skew discipline, disaster recovery).

Teaching.

At this level you stop memorizing kubectl flags and reason about the whole machine. The API server is the single front door, every read, write, and watch passes through its pipeline: authentication (multiple methods tried in a chain, certs, bearer tokens, ServiceAccount tokens), authorization (RBAC by default), admission control (mutating admission can modify an object, inject a sidecar, default a label, validating admission can only approve or reject; Pod Security admission lives here), validation against schema, and persistence to etcd, after which a watch event broadcasts to any component that registered interest, this is how the scheduler and controllers learn of new work without polling.

etcd is the consistent, distributed key value store holding all cluster state, every Deployment, Pod, Service, Secret, RBAC binding, node registration. "Consistent" means every read returns the most recently committed write, a guarantee the scheduler depends on to make safe placement decisions. Losing etcd without a backup means losing the cluster's memory entirely, manifests in git can recreate desired objects, but history, secrets, and runtime state are gone. Backup and tested restore are non negotiable; this is exactly the specialized operational burden managed Kubernetes takes off your plate.

The scheduler watches for Pods with no nodeName and, for each, runs filtering (eliminate infeasible nodes) then scoring (rank survivors) as covered in Level 8, it only ever writes a placement decision, never starts a container itself. The controller manager is one binary running many independent reconciliation loops concurrently, the Deployment controller, ReplicaSet controller, Service/Endpoints controller, and more, each watching one resource type and taking action to close desired vs observed gaps. This is the reconciliation pattern from Level 2, running at cluster scale across every built in resource type.

On each worker node, the kubelet does two things: it watches for Pods assigned to its node and instructs the container runtime (via the CRI, Container Runtime Interface, implemented by containerd or CRI O; Docker was removed as a runtime option because its own API wasn't CRI native) to pull images and start containers, translating the Pod spec's volumes, env vars, and securityContext into runtime instructions; and it runs your configured health probes, acting as the literal enforcement arm of Level 6's liveness/readiness/startup behavior. kube proxy (or its eBPF based successors, such as those in Cilium) watches Service/Endpoints changes and programs kernel routing so a Service's virtual IP actually reaches a real, healthy Pod, the mechanism underneath everything in Level 4.

Three extension points are where Kubernetes deliberately stops being a complete solution and hands off to pluggable infrastructure: CNI (Container Network Interface, assigns Pod IPs and connects Pods across nodes; Flannel, Calico, Cilium, and cloud native variants all implement it differently, affecting performance, policy enforcement, and observability), CSI (Container Storage Interface, lets external storage systems provision and attach volumes via PersistentVolume/PersistentVolumeClaim abstractions), and cloud controller manager (the piece that makes actually provision a real cloud load balancer and keeps node inventory synced with the cloud).

The full request flow narrative, worth being able to recite from memory: sends a request to the API server, which authenticates/authorizes/admits/validates/persists it to etcd and broadcasts a watch event becomes the Deployment controller creates a ReplicaSet becomes the ReplicaSet controller creates unscheduled Pod objects (pure desired state documents, ) becomes the scheduler filters and scores nodes and writes a nodeName becomes the kubelet on that node pulls the image, starts the container, applies securityContext becomes the kubelet reports Running and begins probing becomes readiness passes, the Endpoints controller adds the Pod's IP to the Service's EndpointSlice becomes kube proxy on every node reprograms routing becomes a client request to the Service's DNS name resolves to the ClusterIP, is intercepted by the kernel, and forwarded to the Pod. None of this is magic; every link is independently observable and debuggable.

The build vs buy decision on the control plane itself: managed Kubernetes (EKS, GKE, AKS) means the provider operates etcd, upgrades the API server, patches vulnerabilities, and ensures control plane HA, the right default for the overwhelming majority of teams, since self managing etcd well (sizing, backup, tested restores, careful version skew aware upgrades) is a genuinely specialized discipline. Self managing is justified only by true air gapped/regulatory requirements, extreme scale cost math done rigorously, or building a Kubernetes platform as your actual product, not by preference or technical pride.

The bigger question sits above that one entirely: should you be using Kubernetes at all? Managed offerings reduce the cost of running Kubernetes; they don't eliminate the cost of using it, the learning cliff, the verbose configuration, the class of mistakes (a forgotten readiness probe, a miscalibrated request) that cause real incidents. Signals it's warranted: multiple services with independent deploy lifecycles, real need for fine grained per service autoscaling, complex inter service networking needing policy enforcement, a dedicated team that owns the cluster as a product, or genuine multi tenancy/regulatory needs a PaaS can't satisfy. Signals you jumped early: a team under roughly eight engineers with fewer than five production services, engineers spending more time on cluster config than product features, a cluster running at low utilization because the overhead of minimum viable deployments swamps actual load, or, the tell that matters most, you reached for it because it's what "serious" companies use rather than because a concrete operational problem demanded it. This is a common and expensive failure mode; naming it clearly out loud is a mark of seniority, not a lack of ambition.

Once you are running it, several concerns become platform level, not feature level. GitOps treats a Git repository as the single source of truth for desired cluster state, with an agent (Flux, ArgoCD) continuously reconciling the cluster to match it, every change reviewed and auditable, rollback is, and manual kubectl edits become visible drift the agent corrects away (a real pitfall: an uncommitted incident hotfix silently vanishes on the next sync, establish a fast PR path instead of bypassing git). Multi tenancy: namespaces alone provide only a basic partition, a compromised Pod can, by default, reach other namespaces over the network and read loosely guarded Secrets; real isolation needs network policies, tight RBAC, and restricted Pod Security admission, and when trust levels differ enough, separate clusters may be the right (if operationally heavier) answer. Upgrade discipline: Kubernetes ships new minor versions a few times a year and supports only a few concurrently; version skew rules require control plane components to stay within one minor version of each other and kubelets within two, upgrades follow a defined sequence and treating them as routine, tested, planned operations (not emergencies) is the discipline that prevents surprises. Disaster recovery means both restoring control plane state (etcd backup, tested restore, an untested backup has no proven value) and restoring workload state (manifests are reconstructible from git if you practice GitOps, but any data in PersistentVolumes needs its own storage layer backup, managed control planes do not automatically cover this for you).

Beyond this guide's scope, three frontiers extend "operating" into "extending": a service mesh (Istio, Linkerd, Cilium) adds mTLS and fine grained traffic control once you have enough services that cross service security and traffic shaping become a real operational problem, not a default; Operators are controllers you write yourself to encode the operational knowledge of a stateful system (a database, a queue) as Kubernetes native automation; multi cluster management (Cluster API, fleet tooling) treats clusters themselves as declarative resources for teams running dozens of them. Each is its own deep discipline, built on everything above.

Prove it: Write a one page architecture note that traces a request from through API server, etcd, scheduler, controller manager, kubelet, and kube proxy to a running Pod; makes an explicit managed vs self managed recommendation for a stated scenario with operational cost reasoning; and names one scenario where the correct answer is to not use Kubernetes at all and what to use instead.

Glossary.
Admission control, API server pipeline stage after authn/authz, before persistence; can reject or mutate objects. Pod Security admission enforces privileged/baseline/restricted standards here.
Affinity / Anti affinity, Scheduling rules attracting/repelling Pods to/from nodes or other Pods; required (hard) or preferred (soft).
API server, The single front door to the cluster; authenticates, authorizes, admits, validates, and persists every object to etcd.
apply (kubectl apply), The declarative command submitting a manifest; creates or updates, letting reconciliation close the gap.
Base64 (Secrets), Reversible encoding used for Secret data by default, not encryption.
BestEffort, QoS class with no requests/limits set; evicted first under pressure.
Burstable, QoS class with requests below limits on at least one container.
CNI, Plugin standard providing Pod networking (IP assignment, cross node Pod connectivity).
Cluster, A set of machines run as one logical system: control plane + worker nodes.
Cluster autoscaler, Adds/removes whole nodes based on scheduling demand; distinct from HPA.
ClusterIP, Default Service type; internal only virtual IP and DNS name.
ClusterRole / ClusterRoleBinding, RBAC objects operating cluster wide rather than per namespace.
ConfigMap, Non sensitive key value/file config, injectable as env vars or mounted files.
Container runtime (CRI), Software (containerd, CRI O) that starts/stops containers, driven by the kubelet via CRI.
Control plane, API server, etcd, scheduler, controller manager, the cluster's brain; stores desired state and drives reconciliation.
Controller manager, Runs the reconciliation loops behind Deployments, ReplicaSets, Services, etc.
CrashLoopBackOff, Container repeatedly crashing; kubelet restarts with exponential backoff. First step.
CSI, Plugin standard letting external storage systems provision/attach volumes.
Declarative model, Describe desired end state; the system continuously reconciles reality toward it.
Deployment, Primary controller for stateless workloads; owns a Pod template, manages a ReplicaSet, orchestrates rollouts/rollbacks.
describe (kubectl describe), Prints an object's detailed state plus its Events, the first debugging stop.
DNS (in cluster), CoreDNS provided resolution giving every Service a name like.
Endpoints / EndpointSlices, Live list of healthy Pod addresses backing a Service, gated by readiness.
etcd, Consistent distributed key value store; sole source of truth for all cluster state.
Eviction, Terminating Pods to reclaim node resources under pressure, ordered by QoS class.
Evicted, Pod status: node reclaimed resources and terminated it.
exec (kubectl exec), Runs a command inside a running container.
Gateway API, Role oriented successor to Ingress; check current maturity per implementation.
GitOps, Git repo as source of truth for cluster state; an agent reconciles the cluster to match it.
Guaranteed, QoS class where every container's request equals its limit; most protected from eviction.
HorizontalPodAutoscaler (HPA), Adjusts replica count based on a metric relative to resource requests.
ImagePullBackOff, Image couldn't be fetched; retried with backoff. First step: read Events.
Ingress, Declares host/path HTTP routing and TLS termination across Services; inert without a controller.
Ingress controller, The running component (NGINX based, cloud native, etc.) that enacts Ingress rules.
Init container, Runs to completion before a Pod's main containers start; used for setup tasks.
kubectl, CLI for the API server; applies manifests, inspects/manipulates objects.
kubelet, Node agent; starts containers via the runtime, runs probes, reports status.
kube proxy, Programs node routing rules so Service virtual IPs reach real Pod IPs.
Label / Selector, Key value tags and the queries that match them; the loose coupling mechanism throughout Kubernetes.
Limit, Ceiling on CPU/memory a container may use; CPU throttles, memory OOM kills.
Liveness probe, Restarts a wedged container on repeated failure; must be shallow, never check dependencies.
LoadBalancer (Service type), Provisions an external cloud load balancer pointed at the Service.
Managed Kubernetes, Cloud run control plane (EKS/GKE/AKS); the default for most teams.
Manifest, YAML declaring an object's desired state, submitted via apply.
maxSurge / maxUnavailable, Rolling update knobs controlling extra Pods allowed / Pods allowed down.
Metrics server, Aggregates kubelet CPU/memory usage; required for and CPU/memory HPA.
Namespace, Logical partition scoping names, RBAC, and quotas.
Node, A worker machine running application Pods.
NodePort, Service type opening a fixed port on every node.
OOMKilled, Container exceeded its memory limit; killed by the kernel OOM handler, a limit problem, not a node problem.
Operational model, The discipline of reading events/phases, handling graceful termination, and protecting availability during disruption.
Pending, Pod accepted but not yet scheduled/started, check Events for the cause.
Pod, Smallest deployable unit; one or more containers sharing network namespace and volumes.
Pod phase, Pending / Running / Succeeded / Failed / Unknown.
Pod Security admission, Enforces privileged/baseline/restricted profiles at the namespace level.
PodDisruptionBudget (PDB), Caps how many replicas may be voluntarily disrupted at once.
preStop hook, Runs just before SIGTERM during termination, to drain gracefully.
Probe, A kubelet run health check: liveness, readiness, or startup, via httpGet/tcpSocket/exec.
QoS class, Guaranteed/Burstable/BestEffort, derived from requests/limits, determining eviction order.
RBAC, Authorization built from Roles/ClusterRoles bound to subjects via (Cluster)RoleBindings.
Readiness probe, Removes a Pod from Service endpoints on failure, without restarting it.
Reconciliation loop, Continuous comparison of desired vs. observed state, closing any gap.
Replica, One of the identical Pod instances a controller maintains; interchangeable, gets a new IP on recreation.
ReplicaSet, Controller ensuring N Pods matching a selector are running.
Request, Reserved CPU/memory a container needs; drives scheduler placement and HPA's CPU% denominator.
Resource quota, Namespace level cap on aggregate resource/object consumption.
Role / RoleBinding, Namespace scoped RBAC permission set and its binding to subjects.
Rollback (rollout undo), Reverts a Deployment to a stored prior revision; restores compute layer only, not external state.
Rolling update, Default Deployment strategy; gradually replaces Pods, gated by readiness.
Scheduler, Assigns new Pods to nodes via filter then score.
Secret, Sensitive value object; base64 encoded, not encrypted, by default.
securityContext, Hardening settings: non root, dropped capabilities, read only root filesystem, no privilege escalation.
Self healing, Emergent behavior of continuous reconciliation loops replacing/restarting failed Pods.
Service, Stable virtual IP + DNS name in front of a dynamic, selector matched, readiness gated set of Pods.
ServiceAccount, The identity a Pod authenticates to the API server as; RBAC is granted to these.
Sidecar, A helper container co located in a Pod, sharing its network and lifecycle.
Startup probe, Delays liveness/readiness until a slow booting app finishes initializing.
StatefulSet / DaemonSet, Sibling controllers: stable per replica identity/storage, and one Pod per node respectively.
Taint / Toleration, A node taint repels Pods lacking a matching toleration.
terminationGracePeriodSeconds, Max window between SIGTERM and SIGKILL during termination (default 30s).
TLS termination, Decrypting HTTPS at the Ingress so backends receive plain HTTP.
VerticalPodAutoscaler (VPA), Recommends/adjusts a Pod's own requests/limits over time; complements HPA on a different axis.
Worker node, A machine running application Pods, carrying kubelet, kube proxy, and a container runtime.
YAML, The manifest serialization format used to declare Kubernetes objects.


Part 5. Why Orchestrate And The Cluster Model.

L01, Why an Orchestrator, and the Cluster Mental Model.
The gap nobody warns you about: on one machine is simple and honest; the moment you spread containers across many machines, a whole new class of problems appears that no amount of shell scripting cleanly solves.

Tier: Beginner Lesson handle: A one page note naming three problems orchestration solves over single host Docker, a sketch of control plane vs worker node anatomy, and one scenario where you would NOT use Kubernetes plus the alternative you'd pick instead.

Intuition.

Picture a small regional airport on a quiet Tuesday. One plane lands, you wave it to the open gate, the jetway connects, done. That is on one machine. You are the only moving part. You know where everything is. If something goes wrong you walk over and fix it. No coordination overhead.

Now picture the same airport on a holiday weekend with three hundred flights, two runways, forty gates, shifting weather, a gate change every ten minutes, and a crew that can't talk to each other directly. Planes don't find their own gates. A passenger doesn't rediscover the new gate by wandering the terminal. Someone has to watch the full picture, decide which runway is clear, reroute around a ground stop, and broadcast a stable gate number even when the actual aircraft swaps twice before boarding.

The air traffic control tower is the Kubernetes control plane. The gates and runways are your worker nodes. Your containers are the aircraft. kubectl is the radio: you tell the tower what the schedule looks like, not which runway to use right now.

The tower never parks a plane itself. It holds the plan, makes decisions, and issues instructions. Ground crews on the tarmac, the node agents, do the physical work. If a gate closes, the tower reroutes. If a crew member disappears, a replacement shows up. The tower maintains the picture so no individual ground crew member has to.

This is the mental model. Everything else in Kubernetes is a detail inside this frame.

What's actually happening.

The real problem: fleet scale friction.

When you run containers on a single host you face exactly one placement decision: this machine. Failure recovery means restarting a container on the same machine. Deployments mean stopping the old container and starting the new one, tolerate a second of downtime, done. Discovery means. None of this requires a control system.

Spread across ten machines, five things get hard simultaneously.

Placement. You have containers to run and machines to run them on. Some machines are full. Some containers need more memory than others. Some containers should not share a host for availability reasons. Making good placement decisions manually across even ten machines, all the time, accounting for current utilisation, is a full time job you don't want.

Failure. Machines crash. Containers OOM. A bad deploy makes a container restart loop. On a single host you notice immediately; on a fleet you need something watching all of it and acting automatically. Humans are too slow and too asleep.

Updates. You want to ship new code. You can't simply stop everything and restart, that's downtime. You need to shift traffic gradually, verify the new version is healthy before continuing, and be able to reverse course in under a minute if something looks wrong. Scripting this correctly across a fleet is surprisingly tricky and brittle.

Discovery. Service A calls Service B. Service B is a container. That container gets replaced during an update; its IP address changes. Service A can't hardcode an IP. You need a stable name that routes to whatever is healthy right now. DNS plus a load balancing layer solves this, but it needs to stay in sync with which containers are alive.

Coordination. All four problems above interact. Scheduling affects where discovery points. Failure recovery re runs placement. Updates touch discovery and failure detection at the same time. You need a system that holds the full picture and coordinates across all of them, not four separate ad hoc scripts that step on each other.

Kubernetes is a control system that solves exactly these four problems. Nothing more in this lesson, nothing less.

The four problems orchestration solves.

Scheduling, who runs what, where.
You describe what you need (this container, this much memory, this many replicas). The scheduler looks at the fleet, scores every candidate machine against your requirements and the current state of the cluster, and assigns each container to a node. You never say "put it on node 3." You say "I need three replicas of this container and each needs 512 MB of memory" and the scheduler works out the geography.

This means adding a machine to the cluster immediately makes its capacity available. Removing a machine (or having it fail) triggers rescheduling of whatever was there. The placement system is continuous, not a one time deploy command.

Self healing, automatic recovery from failure.
A container crashes. The node agent notices within seconds and restarts it. A whole node disappears. The control plane notices within a short window (depending on configuration), marks those containers as gone, and schedules replacement containers on surviving nodes. A container starts but never becomes healthy. The system restarts it, backs off exponentially, and optionally stops sending it traffic.

None of this requires a human at a keyboard at 3 AM. The cluster's desired state says "I want three healthy replicas of this service." The control system continuously compares desired to actual and closes any gap it finds.

Rolling updates, change without downtime.
You change one line in your container spec (a new image tag, an environment variable, a resource limit). Kubernetes replaces your running containers gradually: bring up one new one, wait for it to report healthy, then retire one old one, repeat. If the new version fails its health check, the rollout stalls rather than continuing. You can roll back to the previous version with a single command. The detail of how many to replace at once is configurable; the default is conservative.

This is the thing that makes "deploy ten times a day" practical. Without it, every deploy is a manual ceremony with planned downtime.

Service discovery, stable address over moving parts.
Every logical service gets a stable DNS name and a virtual IP inside the cluster. Traffic to that name gets load balanced across whatever containers are currently healthy and registered. When a container is replaced, the new one registers itself; the old one is removed. Callers never know anything moved. The DNS name is the contract; the IP behind it is an implementation detail the system manages.

Cluster anatomy: two distinct layers.

A Kubernetes cluster has two parts that do fundamentally different things.

The control plane is the brain.
It stores the desired state of everything in the cluster. It runs the API server (the one endpoint all clients talk to), the scheduler (which assigns Pods to nodes), the controller manager (which runs the reconciliation loops that close gaps between desired and actual state), and etcd (the consistent key value store that holds all that state durably). The control plane does not run your application containers. It thinks, decides, and stores. In a managed cluster (EKS, GKE, AKS) you don't even see these machines, the cloud provider runs them for you.

Worker nodes are the muscle.
Each node is a machine (virtual or physical) that runs your application containers. Every node runs a kubelet (the agent that talks to the control plane, pulls images, starts containers, and runs health checks) and a container runtime (the software that actually executes containers). Nodes report their state back to the control plane. They take instructions from the control plane. They don't make placement decisions themselves.

The split matters for one practical reason: in most day to day work, you never interact with individual nodes. You interact with the control plane, via kubectl, and the control plane interacts with nodes. A node is not a server you SSH into to deploy things. It is a pool of capacity that the system manages.

When a node fails, nothing on the control plane fails (assuming you have multiple control plane replicas, which managed clusters give you). The cluster's brain keeps running. It just notes that node is gone and reschedules the work.

The interface: declarative YAML to the API server.

You talk to a Kubernetes cluster through the API server, almost exclusively via kubectl. The communication model is declarative: you write a manifest describing the end state you want, and you submit it. You do not issue commands like "start container X on node Y." You say "I want a Deployment called web with three replicas running image myapp:v2 with these resource limits", and you submit that to the API server.

The API server validates your manifest, persists it to etcd, and the relevant controller picks it up and starts working toward that state. If it takes thirty seconds to get there, that's fine. If something prevents it from getting there, the system keeps trying and surfaces the failure for you to inspect.

This is called the declarative model. It is the single most important operating principle in Kubernetes and it changes how you think about all operations. You are not issuing commands. You are maintaining a description of what should exist. The system figures out how to get there and how to stay there.

You submit desired state once; a controller keeps watching and acting until reality matches it.

We will go much deeper on the declarative loop in Rung 2. For now, just hold the distinction: declarative (describe the goal) versus imperative (describe the steps).

Managed versus self managed: a real distinction.

Kubernetes has two main deployment forms you'll encounter.

Managed Kubernetes (GKE on Google Cloud, EKS on AWS, AKS on Azure, DOKS on DigitalOcean, and others) means the cloud provider runs the control plane for you. They handle control plane upgrades, etcd backups, control plane scaling, and the availability of the API server. You add worker nodes, deploy your workloads, and pay an operations fee. This is the right default for almost everyone.

Self managed Kubernetes means you run everything: control plane machines, etcd, upgrades, certificates, backups, all of it. This is substantially more work and requires real operational expertise. The only reasons to choose it are regulatory requirements that prevent cloud use, cost at extreme scale, or specialized hardware configurations.

"Managed" does not mean zero ops. You still handle node upgrades, cluster configuration, networking decisions, RBAC, secrets management, and all your application level concerns. But the hardest infrastructure layer is off your plate.

The honest operational tax.

Kubernetes is not free. Before you decide to use it, you should be clear eyed about what it costs.

Learning curve. The conceptual surface area is large. Pods, Deployments, Services, ConfigMaps, namespaces, RBAC, networking, storage, these all have their own mental models. A team new to Kubernetes will spend real weeks getting to comfortable productivity, and months before they're genuinely confident.

Networking complexity. Kubernetes networking has several layers: Pod networking (a CNI plugin), Service routing (kube proxy or a replacement), Ingress (an Ingress controller and its configuration), and possibly a service mesh on top. Debugging a networking problem across these layers is genuinely hard.

Upgrades. Kubernetes releases new minor versions on a regular cadence. Clusters need to stay within the supported version range. Upgrades are manageable on managed clusters but they still require testing and occasionally surface breaking changes.

Security surface. RBAC, network policies, Pod security settings, secret management, supply chain security, the cluster is a complex system with many places to misconfigure.

Observability. Logs, metrics, events, node health, Pod phases, you need tooling to surface what's happening, and that tooling takes time to set up and maintain.

None of this is insurmountable. But it is real. The question is whether the problems Kubernetes solves for your situation outweigh the cost of carrying it.

When Kubernetes genuinely earns its keep.

There are situations where the trade off clearly favours Kubernetes.

You have many services that need to run reliably across multiple machines, and you want automatic self healing and rolling updates without writing your own scheduling and health monitoring infrastructure. This is the canonical case, a microservices system where coordinating deployments and failures across a fleet would otherwise require significant bespoke tooling.

You are joining an existing cluster that your organization already runs and maintains. The operational tax is already paid. You just need to learn how to work within it. This is very common and a perfectly good reason to become proficient with Kubernetes even if you wouldn't have set it up yourself.

You need multi machine workloads with specific placement requirements, certain containers need certain node types (GPU nodes, memory optimized nodes), certain services need to be spread across availability zones for resilience, certain tenants need to be isolated from each other. The scheduler and namespace model handle these cases well.

When something else wins.

This is the part most Kubernetes introductions skip, and it's the part that will save you the most pain.

Single service, simple deployment. You have one web app, a database, maybe a background worker. All of it runs fine on one or two machines. Use a PaaS, Heroku, Render, Railway, Fly.io, or a single well configured VM with Docker Compose. You get deployments, environment management, databases, and scaling without operating a cluster. The operational complexity of Kubernetes would exceed the complexity of your actual application.

Serverless or event driven workloads. Functions that run infrequently, in response to events, with unpredictable traffic. Lambda, Cloud Run, Cloud Functions, and their equivalents are a better fit. Pay per invocation, zero container management, instant scale to zero. Kubernetes runs containers continuously (or scales to zero with add ons that add their own complexity).

Pure managed databases and queues. Kubernetes is not a good place to run stateful workloads like production databases unless you know exactly what you're doing and have a compelling reason. Use managed RDS, managed Redis, managed Kafka. Let the cloud provider handle durability, backups, and failover.

Early stage product. If you're not sure yet whether your service will survive contact with users, the iteration speed cost of Kubernetes is real. A PaaS gets you to production in an afternoon. You can migrate to Kubernetes later when the problem warrants it.

Adopting Kubernetes prematurely is one of the most expensive mistakes a small engineering team can make. The cluster needs to be fed: maintained, upgraded, monitored, secured. If you have two engineers and one service, that cost to benefit ratio is almost always bad.

The workflow (copy this).

This workflow gets you a working local cluster and confirms it's healthy. Use it as the foundation for every subsequent lesson.
Choose a local cluster tool. Three common options:
kind (Kubernetes in Docker), spins up a cluster using Docker containers as nodes; lightweight and scriptable; good for CI.
minikube, a more feature complete local cluster with built in addons; slightly heavier.
Docker Desktop, if you already use Docker Desktop on Mac or Windows, it has a built in Kubernetes option you can enable in Settings.
Check the current installation docs for each (they evolve; don't trust a cached blog post). For most learners, kind or minikube is the right pick.
Install kubectl. kubectl is the CLI you'll use for everything. Installation instructions are at the official Kubernetes docs. Verify it's installed:
Start your local cluster. With kind. With minikube. Docker Desktop: toggle Kubernetes on in Settings and wait for the green indicator.
Confirm the API server is reachable. Run:

You should see output naming the control plane address and DNS. If you see an error, the cluster isn't running or kubectl isn't pointed at it.
List the nodes. Run:

In a local kind or minikube cluster you'll typically see one node (the local machine acting as both control plane and worker). A multi node kind cluster will show multiple. The STATUS column should read Ready. NotReady means the node agent hasn't fully started yet, wait a moment and retry.
Read the output. The output shows NAME (the node identifier), STATUS (Ready or NotReady), ROLES (control plane, worker, or both in a local cluster), AGE (how long ago this node joined), and VERSION (the Kubernetes version running on it). You don't need to understand every field today, but practice reading Kubernetes output deliberately, it is your primary diagnostic interface.
Explore a node's details. Run:

(Replace with the name from step 5.) This command prints everything Kubernetes knows about the node: its capacity, current resource consumption, running conditions, and recent events. The bottom section, Events, is where the cluster records what it's done and what went wrong. You'll return to constantly.
Shut down when done. With kind. With minikube: (or to fully remove it). Docker Desktop: toggle Kubernetes off if you want to save resources.

Produce the artifact.

Copy this template. Fill it in after working through the lesson. It is the handle for Rung 1, a one page decision and mental model note you can hand to a teammate or return to when you're deciding whether to use Kubernetes.

Pitfalls.

Pitfall 1: Cargo culting Kubernetes for a toy app
The tell: You have one service, three developers, and you're setting up a cluster before you have a single user. The Kubernetes discussion starts with "everyone uses it now."
Fix: Ask the question directly, what are the actual scaling or multi machine problems you're solving today? If you can't name them concretely, you don't need Kubernetes yet. A PaaS will give you deployments, scaling, and managed databases in an afternoon.

Pitfall 2: Treating the cluster as one big shared VM
The tell: You think of nodes as "the servers" and SSH into them to check on things. You're surprised when a container you "saw" on one node disappears and reappears somewhere else.
Fix: The cluster is an abstraction. Containers move. IPs change. You interact with the cluster through the API (kubectl), not with nodes directly. Stop thinking about which machine something is on and start thinking about whether the desired count of healthy replicas exists.

Pitfall 3: Thinking kubectl runs containers locally
The tell: You run and expect to see a container in on your laptop. When it's not there, you assume the command failed.
Fix: kubectl talks to the API server, which may be running locally in kind/minikube or on a remote cloud cluster. The containers run inside the cluster's nodes, which in a local cluster are themselves containers or VMs. shows you what's running, not.

Pitfall 4: Assuming managed means zero ops
The tell: You pick GKE or EKS and assume you can ignore the cluster now. Nodes don't get upgraded. RBAC is left wide open. Secrets are stored in plaintext ConfigMaps. The cluster drifts further from best practice with each month.
Fix: Managed means the cloud provider runs the control plane. You still own node upgrades, security configuration, secrets management, network policies, and resource governance. Build operational habits from day one.

Pitfall 5: Treating kubectl manifests as imperative scripts
The tell: You run like it's a shell script you're executing step by step. You apply manifests in a specific order because you think that order matters. You get confused when applying the same manifest twice produces a different error than the first time.
Fix: kubectl apply is idempotent by design. It submits a description of desired state. Applying the same manifest twice is fine, the second apply is a no op if nothing changed. Order doesn't matter across independent objects (mostly). The system reconciles, you don't sequence.

Pitfall 6: Confusing cluster version with feature availability
The tell: You read a blog post describing a feature, try it, and it doesn't work. Or it works but behaves differently than described. You're not sure which Kubernetes version you're on or whether the feature was in alpha/beta/GA at that version.
Fix: Always check which version your cluster is running  and cross reference the Kubernetes release notes for the version's feature gates. Features move through alpha becomes beta becomes GA across versions and alpha features are often not enabled by default.

Terms used.
Cluster, A set of machines running Kubernetes as one logical system, comprising a control plane and one or more worker nodes.
Control plane, The brain of the cluster (API server, etcd, scheduler, controller manager) that stores desired state and makes scheduling and reconciliation decisions. It does not run application containers.
Worker node, A machine in the cluster that runs application Pods. Carries the kubelet, a container runtime, and kube proxy. Also called just "node."
Node, A worker machine in the cluster that runs Pods, carrying the kubelet, kube proxy, and a container runtime.
API server, The control plane component that is the single front door to the cluster: it authenticates, authorizes, admits, validates, and persists every object to etcd, and everything else reads/writes state through it.
etcd, The consistent, distributed key value store that holds all cluster state; its integrity and backup are central to disaster recovery.
Scheduler, The control plane component that assigns each new Pod to a node by filtering on resource requests and constraints then scoring candidates.
Controller manager, The control plane component running the reconciliation loops behind built in resources such as Deployments, ReplicaSets, and Services.
kubelet, The node agent that enacts desired state by talking to the container runtime, starting containers, and running probes.
kubectl, The command line tool for talking to the cluster's API server to apply manifests and inspect or manipulate objects.
Declarative model, The Kubernetes operating principle where you describe the desired end state in YAML and the system continuously reconciles actual state toward it, rather than issuing imperative start/stop commands.
Manifest, A YAML (or JSON) file declaring a Kubernetes object's desired state, submitted via kubectl apply.
apply (kubectl apply), The declarative command that submits a manifest describing desired state to the cluster, creating or updating the object so reconciliation can drive reality toward it.
Reconciliation loop, The continuous process by which a controller compares desired state to observed state and takes action to close the gap.
Self healing, The cluster's automatic replacement or restart of failed Pods and rescheduling around dead nodes to maintain declared desired state.
Managed Kubernetes, A cloud operated offering (EKS, GKE, AKS) that runs the control plane and much of the operational burden for you; the common default over self managing.
Pod, The smallest deployable unit, wrapping one or more tightly coupled containers that share a network namespace and can share storage. (Deep treatment starts in Rung 2.)
Service, An object providing a stable virtual IP and DNS name in front of a set of Pods, tracking healthy backends by selector and load balancing across them. (Deep treatment in Rung 4.)
describe (kubectl describe), A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.

Going deeper.

Read:
The official Kubernetes documentation's "Concepts becomes Cluster Architecture" page gives a clean authoritative description of each control plane and node component. Read it once you've run and have a picture of a real (if local) cluster in your head.
The Kubernetes documentation's "Getting started" section covers kind, minikube, and kubeadm with current installation steps, consult it directly rather than any third party tutorial, since tooling versions drift quickly.

Practice:
After completing the workflow above, run and read every section: Addresses, Capacity, Allocatable, System Info, Non terminated Pods, Events. You don't need to understand every field, you're building pattern recognition for what a healthy node looks like so you'll notice anomalies later.
Try and observe the volume of state the cluster is tracking even in an empty local cluster. You don't need to read it all. The point is that the control plane is holding a lot, this is what it means to be the "brain."

Bridge to Rung 2, Pods and the Declarative Loop:
Everything in this lesson was deliberately high altitude. The next rung gets concrete: the Pod is the actual atomic unit Kubernetes schedules (not a raw container), and the reconciliation loop runs at a much tighter level than "who runs what across the fleet." In Rung 2 you'll write your first manifest, submit it with, watch the control loop bring a Pod into existence, and discover why a bare Pod, one you create directly without a controller, is a mortal thing you almost never want in production. The declarative model gets its full treatment there, and the lifecycle of a Pod from pending to running to termination becomes the lens through which all later concepts will be understood.


Part 6. Pods And The Declarative Loop.

Lesson 2, Pods and the Declarative Loop.
The unit you deploy is not a container, it's a Pod, and understanding that distinction is the foundation everything else in Kubernetes rests on.

Tier: Beginner Lesson handle: A single container Pod manifest applied and exercised through get / describe / logs / exec, then deleted with a written explanation of why nothing recreates it.

Intuition.

Imagine a hotel. In a normal hotel, each guest gets their own room: their own door number, their own phone, their own key. Guests cannot share a bathroom without knocking, cannot hear each other's phone ring, and cannot reach into each other's closets.

Now imagine a different kind of hotel suite, a shared suite with two or three bedrooms opening onto a common living area. The guests in that suite share one external phone number, one street side door, and one set of common closets. If you call the suite's number, any guest might pick up. If someone puts a box in the shared closet, every guest in the suite can reach it. Guests in other suites have their own separate addresses entirely and cannot reach in.

That suite is a Pod.

Each bedroom in the suite is a container. The shared phone number is the Pod's single IP address, all containers inside the Pod reach each other on localhost, and to the outside world they present one address. The shared closet is a volume, storage mounted at a path inside the suite that any container can read from or write to.

Most of the time a suite has only one occupant. One bedroom, one phone, one closet, and that is fine. You still book the suite, not the bedroom. The suite is the atomic unit of reservation, not the room.

The insight this analogy carries: Kubernetes never thinks about individual containers. It thinks about suites. When it schedules work, it schedules a Pod. When it tracks IP addresses, it tracks a Pod IP. When it asks "is this thing healthy?", it checks the containers inside a Pod. Trying to reason purely in terms of containers when working with Kubernetes is like trying to book a hotel by requesting specific beds instead of rooms, the hotel's booking system simply does not work that way.

What's actually happening.

The Pod is the atomic unit of scheduling.

The Kubernetes scheduler does not place containers on nodes. It places Pods on nodes. Once the scheduler has committed a Pod to a node, every container in that Pod runs on that same node, there is no mechanism to split a Pod's containers across machines. This is intentional. Containers in a Pod are designed to be tightly coupled: they need to communicate at near zero latency, share a local filesystem segment, or otherwise behave as a single cohesive process group that happens to be split across multiple process boundaries.

This co location guarantee is the entire reason Pods exist as a concept distinct from containers. If you only ever ran one container per Pod, you could arguably skip the abstraction. But the abstraction pays off the moment you add a sidecar, an init step, or a logging agent, and the design is consistent regardless.

What a Pod actually shares.

Two things are shared across all containers in a Pod.

Network namespace. All containers in a Pod share the same network stack. They have the same IP address, the same port space, and they reach each other on localhost. This means if container A is listening on port 8080 and container B in the same Pod tries to also listen on port 8080, they collide, exactly as two processes on the same machine would. Port conflicts inside a Pod are real and painful to debug.

Volumes. A Pod spec can declare one or more volumes. Each container in the Pod individually chooses which volumes to mount and at which paths. A volume mounted by two containers in the same Pod gives them a shared filesystem segment. This is how a log shipping sidecar reads log files written by the main app container.

Everything else, the process table, the CPU and memory limits, the filesystem root (the image layers), is per container. Each container has its own image, its own environment variables, its own resource limits, its own writable layer.

The common case: one container per Pod.

The overwhelming majority of Pods you will write, read, and operate contain a single container. One app container, one image, one set of environment variables, one port. Everything else in the spec is scaffolding around that one container.

Do not let the theoretical generality of "one or more containers" distract you. Start with one. Add a second only when you have a concrete reason that falls into one of the recognized patterns.

When you actually put two containers together.

There are a small number of legitimate patterns for multi container Pods.

The sidecar. A helper that enhances or extends the main container without modifying it. Classic examples: a log shipper (reads log files the app writes, forwards them to an aggregation system), a metrics exporter (reads app metrics from a local socket and exposes them in the format a scraper expects), or a proxy (intercepts and enriches network traffic, the service mesh pattern). Sidecars share the lifecycle of the Pod. They start roughly together and terminate roughly together.

The ambassador. A container that proxies outbound calls from the main container, abstracting away the details of service discovery or protocol translation. Rare in practice today because most applications handle this at the library level.

The adapter. A container that transforms the main container's output into a standard interface. For example, normalizing a proprietary log format before forwarding.

The test for whether two containers belong in the same Pod is: would it make sense to scale them separately? If the answer is yes, if you might want three instances of A but only one instance of B, they belong in separate Pods, possibly separate Deployments. Coupling them in one Pod means they scale as a unit, always.

Init containers: a brief mention.

Before the main containers start, Kubernetes can run a sequence of init containers to completion. Each init container runs, finishes (exit 0), and only then does the next one start. Only after all init containers complete do the main containers start. Init containers are used for setup tasks: waiting for a database to be reachable, downloading a config file, running a database migration. They have their own images, their own resources, and their own volume mounts. They are a common pattern and you will encounter them, but this lesson does not go deep on them, just know they exist and where they fit in the startup sequence.

Anatomy of a minimal Pod manifest.

A Kubernetes manifest is a YAML document with four top level fields that appear on every object.

Walk through each field:

apiVersion tells the API server which version of the schema to use to interpret this document. For core objects like Pods, it is v1. For Deployments (which live in a different API group), it is. Getting this wrong produces a clear error.

kind names the type of object. Pod, Deployment, Service, ConfigMap, each is a kind. The API server uses apiVersion + kind together to route the object to the right handler.

metadata is the object's identity within the cluster. name must be unique within a namespace. labels are arbitrary key value tags you attach, they are how other objects (Services, controllers) find and select this Pod. Labels are not decorative; they are load bearing infrastructure.

spec is the desired state: what should this object do? For a Pod, the spec is dominated by the containers list. Each container entry needs at minimum a name (unique within the Pod) and an image. The ports field under a container is informational, it does not actually open a port (the container process does that), but it documents intent and some tooling reads it.

That is the minimum. A real Pod spec often adds env (environment variables), resources (requests and limits, covered in rung 5), volumeMounts, and probe definitions (rung 6). But the four top level fields and the basic container entry are the skeleton everything else hangs on.

The five everyday kubectl verbs.

You will use these commands for as long as you work with Kubernetes. Learn them in muscle memory.

This is the primary way you submit work to Kubernetes. You give it a file (or a directory of files, or a URL) and it sends that desired state to the API server. If the object does not exist, it is created. If it exists, it is updated to match. apply is declarative: you describe what you want, not what action to take. The API server stores the desired state. A reconciliation loop handles the gap between desired and actual.

The alternative, is imperative and less composable, use apply as your default.

get is the read operation. Bare gives you a one liner with name, ready status, phase, restarts, and age. Flags matter.
adds the node name and Pod IP, useful for understanding placement and connectivity.
dumps the full object as Kubernetes sees it, including all the fields the API server filled in (status, defaulted fields, managed fields metadata). This is the authoritative view of the object; when something is behaving unexpectedly, reading the full YAML often explains why.
(watch) streams live updates to the table. Leave it running when you apply a manifest so you can watch the Pod transition through phases without polling manually.

(plural) lists all Pods in the current namespace. Add or to see Pods across every namespace.

describe is your first debugging tool. It prints a human readable summary of the object that includes fields exposes but formats them for readability, and critically it appends the Events section at the bottom. Events are time stamped records of things the system has done or noticed about this object: the scheduler assigned it to a node, the kubelet pulled the image, a container started, a probe failed, an OOM kill happened. When a Pod is stuck or misbehaving, describe is the first command you run, and you read the Events section first.

The Events section answers questions like: why is this Pod still Pending? (scheduler cannot find a node matching its constraints) Why did it restart? (liveness probe failed) Why is the image not starting? (ImagePullBackOff, credentials issue or wrong tag) Without describe, you are guessing. With it, the cluster tells you.

logs streams stdout and stderr from a container. If your app writes structured logs to stdout (as it should in a containerized world), is how you read them.

Flags that matter immediately:
follows the stream in real time, like. Hit Ctrl C to stop.
fetches logs from the previous incarnation of the container, the one that crashed. Without this flag, after a restart you only see logs from the current (new) instance. If you are debugging a crash, is often the only way to see what happened before the process died.
selects a specific container in a multi container Pod. Without it, logs defaults to the only container (if there is one) or errors if there are multiple.

One thing logs does not do: it does not give you logs from containers that have been deleted and recreated as new Pods. Once the Pod is gone, its logs are gone unless you have a log aggregation system (a sidecar or a DaemonSet based collector forwarding to a centralized store). This is one of many reasons bare Pods are not for production.

exec runs a command inside a running container. The most common use is opening an interactive shell to inspect the container's filesystem, check environment variables, test network connectivity, or run a one off diagnostic command.

The flags: keeps stdin open (needed for interactive commands), allocates a pseudo TTY (needed for a shell to behave correctly). They almost always appear together as. The separates kubectl flags from the command you want to run inside the container.

exec requires the container to be running. You cannot exec into a crashed container or a completed init container. For a container in CrashLoopBackOff, you need instead.

A useful diagnostic pattern, test the health endpoint from inside the container's own network namespace, verifying the app is listening correctly without the complexity of external routing.

The declarative loop: desired state vs. observed state.

Here is the mental model that makes Kubernetes coherent.

When you run, you are not instructing the cluster to start a container. You are writing a document, a declaration, to the cluster's database (etcd, via the API server). That document says: "There should exist a Pod named with these characteristics." That is desired state.

Separately, a control loop (running in the controller manager on the control plane) continuously compares desired state to observed state. Observed state is what actually exists: which Pods are running on which nodes, what their statuses are, what containers are alive. When the loop finds a gap, desired says a Pod should exist, observed says it does not, the loop takes action to close the gap. It asks the scheduler to assign the Pod to a node. The scheduler finds a node. The kubelet on that node notices the assignment, pulls the image, starts the container.

You did not say "start a container on node 3." You said "I want this Pod to exist." The system figured out where, how, and when.

This is the declarative model, and it shapes how you think about everything in Kubernetes. You do not issue commands that fire and forget. You write descriptions of desired state, and a persistent system drives toward them. If you manually kill the nginx process inside your Pod's container, the kubelet notices the container exited unexpectedly and restarts it, not because you asked, but because the desired state still says that container should be running.

The reconciliation loop is not a one time action. It runs continuously. The cluster is always comparing what you declared to what actually exists and correcting drift. This is what people mean when they say Kubernetes is "self healing."

The mortality lesson: why a bare Pod does not come back.

Here is the most important thing this lesson teaches, and it surprises almost everyone the first time.

Delete your Pod. Or imagine the node it was running on suddenly failed. The Pod is gone. You watch with and it does not come back. You wait. Nothing. The Pod is just gone.

Why?

Because nothing was told that a Pod with that name should continuously exist. You applied a desired state that said "a Pod named should exist." Once you deleted it, that desired state was removed. There is no longer a declaration saying it should exist, so the reconciliation loop has nothing to converge toward. The correct observed state, given the current desired state, is: no Pod named. The system is working exactly as designed.

This is the difference between a bare Pod and a managed workload. A Deployment (rung 3) says "there should always be N running replicas matching this template." That is a persistent desired state. When a Pod managed by a Deployment dies, the Deployment controller notices the actual replica count is below the desired count and creates a replacement. The replacement might have a different name, a different IP, a different node, but the declared intent is honored.

A bare Pod has no such backing declaration. It is ephemeral by design. You declared it once, it ran, it died, it stayed dead.

This is not a flaw. It is the correct behavior of the system. The flaw is running bare Pods in production and being surprised when they do not recover. The lesson: bare Pods are for learning, debugging, and one shot tasks. Everything you run in production goes behind a controller.

Pod phases at a glance.

When you run, the STATUS column shows the Pod's phase. You will see these regularly:

Pending, The API server has accepted the Pod and stored it, but it has not yet been scheduled to a node, or it has been scheduled but the image is still being pulled. A Pod can sit in Pending if no node can satisfy its resource requests or scheduling constraints.

Running, The Pod has been scheduled to a node, all containers have been created, and at least one container is running. Note: Running does not mean healthy. A container can be running and serving errors. Health is what probes determine (rung 6).

Succeeded, All containers in the Pod terminated with exit code 0. Common for batch jobs and init containers. A Pod in Succeeded is done and will not be restarted.

Failed, At least one container terminated with a non zero exit code or was killed. The Pod will not be restarted by itself (though a Job controller might retry it).

There is also Unknown, the node's status cannot be determined, usually because the node lost contact with the control plane. You will see this during node failures.

A Pod occupies exactly one phase at a time; Succeeded and Failed are terminal for that Pod object.

The phase is a high level summary. The detailed picture, per container statuses, restart counts, conditions, lives in the full object output  and is covered thoroughly in rung 9. For now, aim to understand what Pending/Running/Succeeded/Failed mean and how to transition a Pod through them with your workflow below.

The workflow (copy this).

Follow this sequence every time you work with a new Pod. It builds the muscle memory of the full apply inspect debug delete cycle.
Write the manifest. Create a file pod.yaml with a minimal Pod spec (see the artifact below). Double check apiVersion, kind, metadata.name, and at least one container with a name and image.
Dry run before applying. Run. This validates the manifest locally without sending anything to the cluster. Catch YAML errors and schema mistakes here before they touch the cluster.
Apply. Run. You should see. If the object already exists, you see.
Watch the phase transition. Run in a second terminal. Watch it move from Pending to Running. If it stalls in Pending for more than a few seconds, proceed to step 5 immediately.
Describe if anything looks wrong. Run. Read the Events section at the bottom. This is where the cluster tells you what it is doing and why. Common things to look for: scheduling failures, image pull errors, volume mount failures.
Confirm it is Running. Run to see the node assignment and IP.
Inspect the full object. Run. Skim the status section. Note podIP, hostIP, phase, and the containerStatuses block. This builds familiarity with the object's shape.
Read logs. Run. If the container has started successfully, you should see its startup output. If there was a crash, run to see the crashed container's output.
Exec in. Run (or if available). Once inside: check environment variables with, inspect the filesystem, run or similar to verify the app is responding internally. Exit with exit.
Delete the Pod. Run. Watch the Pod terminate.
Observe non recovery. Run. The Pod is gone and does not return. Write one sentence explaining why (see the artifact). This step is the lesson's core learning checkpoint.

Produce the artifact.

Part 1: The annotated Pod manifest.

Save this as pod.yaml. The comments are the annotation, read each one before removing them in your own work.

Part 2: The inspection loop checklist.

After applying the manifest, run through each check and note the output:

Part 3: Written explanation of non recovery (fill in your own words).
"The Pod did not return after deletion because. The desired state I declared via no longer exists, I only declared that a Pod should exist, not that it should always exist. Nothing in the cluster holds a persistent intent to run my app. If I wanted a Pod to recover automatically, I would need to use a, which maintains a continuous declaration that N replicas should always be running."

Fill the blanks. If you can complete this from memory, you have the lesson.

Pitfalls.

Pitfall 1: Running bare Pods in production.
The tell: your manifest is and you expect it to recover from node failures or container crashes.
Fix: Use a Deployment for stateless apps. Bare Pods have no controller watching over them. A node failure, a Pod eviction, a deliberate deletion, any of these leaves a permanent gap. Controllers exist precisely to prevent this. The only legitimate use for bare Pods in production is a one shot task with a very short lifetime (and even then, a Job is cleaner).

Pitfall 2: Cramming unrelated containers into one Pod.
The tell: you put a web server and a database in the same Pod because "they talk to each other."
Fix: Separate Pods, connected through a Service. Co location is for tightly coupled processes that must share localhost or a volume, not for arbitrary convenience. Separate Pods scale independently, fail independently, and get replaced independently. Co locating unrelated containers creates a brittle unit that fails as a whole when one component has problems.

Pitfall 3: Editing a running Pod and expecting the change to persist.
The tell: you run, change the image version, see "pod/my app edited", and then the Pod crashes, gets deleted, or gets recreated, and your change is gone.
Fix: Most Pod spec fields are immutable after creation. The fields that are mutable (like in limited cases) only affect the live object, not any backing declaration. Your source of truth is the manifest file on disk. Edit the file and re apply. When the Pod is managed by a Deployment, edit the Deployment's template and let the rolling update handle the replacement.

Pitfall 4: Forgetting to check the Events section in describe.
The tell: a Pod is stuck in Pending and you stare at for two minutes seeing nothing useful.
Fix: and scroll to the bottom. The Events section almost always explains why a Pod is stuck. Common culprits: "0/3 nodes are available: 3 Insufficient memory" (your request is too high), "Back off pulling image" (wrong image name or missing credentials), "MountVolume.SetUp failed" (volume does not exist or has wrong access mode). The get output tells you that something is wrong; describe tells you why.

Pitfall 5: Assuming logs survive a container restart.
The tell: a container restarts, you run, see clean logs from the new instance, and conclude there was no error.
Fix: The default shows the current container instance only. Use to fetch the previous container's logs. If you do not have a centralized log aggregation system and the Pod has restarted multiple times, logs from instances older than the previous one are permanently gone. This is another strong argument for a log forwarding sidecar or DaemonSet based aggregation in any real environment.

Pitfall 6: Using latest as the image tag.
The tell: your manifest says (or just ) and a week later a or a node rebuild pulls a different version than before.
Fix: Pin the tag explicitly. An untagged or latest tagged image is a moving target. Two nodes in your cluster may end up running different actual versions. Rollbacks become ambiguous. CI breaks unexpectedly. Tag every image with a specific, immutable identifier, ideally a content addressed digest or a version tag that never moves.

Terms used.
Pod, The smallest deployable unit in Kubernetes. Wraps one or more tightly coupled containers that share a network namespace (same IP, localhost between them) and can share mounted volumes.
Container, A single runnable process with its own image, filesystem layers, environment, and resource limits. Lives inside a Pod but is not the unit Kubernetes schedules.
Sidecar, A helper container co located in a Pod with the main application container. Shares the Pod's network and lifecycle. Common for log shippers, proxies, and metrics exporters.
Init container, A container that runs to completion before a Pod's main containers start, used for setup and prerequisite tasks.
Manifest, A YAML (or JSON) document declaring the desired state of a Kubernetes object. Submitted to the cluster via.
apiVersion, The top level field in a manifest that specifies which API group and version schema governs the object. v1 for core objects like Pods.
kind, The top level field naming the type of object (Pod, Deployment, Service, etc.).
metadata, The top level field carrying the object's identity: name, namespace, labels, and annotations.
Label / Selector, Key value tags on objects (labels) and the queries that match them (selectors). The mechanism by which controllers and Services find the Pods they manage.
spec, The top level field declaring what the object should do, the desired state as opposed to observed status.
Declarative model, The Kubernetes operating principle where you describe the desired end state in YAML and the system continuously reconciles actual state toward it, rather than issuing imperative start/stop commands.
Reconciliation loop, The continuous process by which a controller compares desired state to observed state and takes action to close the gap.
Desired state, What you declared the cluster should have: a Pod with these containers, a Deployment with N replicas, a Service pointing at these labels.
Observed state, What actually exists in the cluster right now, as reported by nodes and stored in the API server's status fields.
kubectl, The command line tool for talking to the cluster's API server. The primary interface for applying manifests and inspecting or manipulating objects.
apply (kubectl apply), The declarative command that submits a manifest to the cluster, creating or updating the object so reconciliation can drive reality toward it.
describe (kubectl describe), A command that prints an object's detailed state plus its recent Events section, the primary first stop when debugging why something is not working.
exec (kubectl exec), A command that runs a process inside a running container, typically opening an interactive shell for inspection.
Pod phase, The high level lifecycle state of a Pod: Pending, Running, Succeeded, Failed, or Unknown.
Pending, A Pod phase meaning it has been accepted but not yet scheduled or started.
CrashLoopBackOff, A Pod status indicating a container keeps crashing on start, so the kubelet restarts it with increasing backoff delays; signals an application level failure to investigate via logs.
ImagePullBackOff, A Pod status indicating the container image could not be fetched (wrong name/tag, missing credentials, or registry unreachable), with retries backing off.
kubelet, The node agent that enacts desired state by talking to the container runtime, starting containers, and running health probes.
etcd, The distributed key value store that holds all cluster state, the persistence layer behind every.
API server, The control plane component that is the single front door to the cluster; authenticates, validates, and persists every object to etcd.

Going deeper.

Read:
The official Kubernetes documentation's Pod overview covers the full pod spec including lifecycle hooks, security context, and DNS policy, worth skimming now that you have the skeleton.
"Twelve Factor App" (12factor.net) explains why processes should write logs to stdout and be stateless, the assumptions your Pod containers should satisfy.

Practice:
Write a two container Pod: one container runs nginx, the other runs a small shell loop that writes a file every second. Use a shared volume (type emptyDir) so the nginx container can serve the file the second container writes. This forces you to use volumes and volumeMounts in a real way.
Run a Pod from a busybox image and use to curl a Service in another namespace. You will hit DNS, notice the format.
Deliberately break your Pod (use a non existent image tag) and practice reading the Events from describe to diagnose the ImagePullBackOff. Then fix the tag and re apply.

Bridge to Rung 3, Deployments and ReplicaSets:
You have now felt the mortality of a bare Pod. The question Rung 3 answers is: how do you declare that a Pod should always exist, in N copies, even after failures? The answer is the Deployment. A Deployment holds a Pod template and a replica count. The ReplicaSet controller it manages continuously watches the actual count of matching Pods and creates or deletes them to match the desired count. When you delete a Pod managed by a Deployment, the Deployment notices the shortfall within seconds and creates a replacement. That is the self healing property Kubernetes is famous for, and it is not magic, it is just the same reconciliation loop you already understand, now applied to a controller that has a persistent desired state.


Part 7. Deployments And Replicasets.

Lesson 3, Deployments and ReplicaSets.
Controllers keep the lights on: A bare Pod is mortal; a Deployment wraps it in a self healing ownership chain that reconciles reality back to your desired count, every time, automatically.

Tier: Novice Lesson handle: A bare Pod converted to a 3 replica Deployment; delete a Pod and watch recreation, scale 3 becomes 5 becomes 2 by editing only replicas, and trace the Deployment becomes ReplicaSet becomes Pod chain in output.

Intuition.

Picture your home thermostat. You set the dial to 70 °F. The thermostat does not care which air molecules are warm, it cares only that the temperature reading matches the number on the dial. When heat bleeds out a window on a cold night, the thermostat detects the gap (actual desired) and fires the furnace until the reading climbs back. When the sun comes through and the room overshoots, it cuts the furnace and maybe kicks on the AC. The temperature is always being pulled back to the set point, regardless of what caused the drift.

A ReplicaSet is that thermostat. The "temperature" is the count of healthy, running Pods that match a particular label query. The "set point" is the replicas field you declare. When a Pod is killed, by a node crash, an accidental, or anything else, the ReplicaSet controller notices the count dropped below target and schedules a replacement. When you scale down, it notices the count is too high and terminates the excess. It is entirely indifferent to which Pods are alive; it just cares that the right number are.

Now picture a thermostat that is smart enough to remember what version of firmware is running the furnace, swap in a new version gradually without freezing the house, and keep a log of every firmware change so you can roll back if the new version turns out to be buggy. That is a Deployment. The Deployment is the layer you actually interact with every day. It owns the ReplicaSet, which in turn owns the Pods. You declare a desired state to the Deployment, it creates or updates a ReplicaSet to match, and the ReplicaSet makes the Pods happen.

The chain is: Deployment becomes ReplicaSet becomes Pod. Each arrow means "owns and supervises." Understanding this chain is the key mental model for the next several rungs of this guide.

What's actually happening.

The problem a bare Pod creates.

In rung 2 you ran a bare Pod, a single manifest applied directly to the cluster. This works beautifully in a demo. In production it is a landmine. Here is why:

When you delete a bare Pod, it is gone. When the node it lives on reboots, loses network, or gets drained for maintenance, the Pod is gone. Nothing reschedules it. Nothing recreates it. The cluster's job is to keep declared objects alive; if the object is the Pod itself, and the Pod is gone, there is nothing left to keep alive.

You could try to solve this by writing a script that polls and recreates the Pod when it disappears. Congratulations, you have just reimplemented, poorly, the thing Kubernetes already built: the reconciliation controller.

The fix is to stop thinking about individual Pods and start thinking about desired count of identical Pods. That is the job of a ReplicaSet.

The ReplicaSet's single responsibility.

A ReplicaSet has one job: ensure that at any point in time, exactly N running Pods exist that match a given label selector.

The controller manager (a control plane component) runs a tight reconciliation loop. On every iteration it:
Queries for all Pods in the namespace whose labels match the ReplicaSet's selector.
Counts the healthy ones.
If count desired: creates new Pods by stamping out copies of the Pod template stored in the ReplicaSet spec.
If count desired: terminates the excess Pods (chosen pseudo randomly, by default).
If count == desired: does nothing.

This loop runs continuously. Any deviation from desired state, a Pod crash, a node failure, a manual deletion, is detected on the next iteration and corrected. The correction is fast, typically within seconds.

Notice what the ReplicaSet does not do: it does not care what code is running in the Pods, whether that code is healthy in a business sense, or how to upgrade the Pods to a new version. It only counts and reconciles. This narrow focus is intentional. Kubernetes controllers are designed to do one thing well.

The Deployment as the layer you actually use.

You will almost never write a manifest directly. You write a.

A Deployment owns one or more ReplicaSets. When you first apply a Deployment, it creates a ReplicaSet. The ReplicaSet gets a generated name that includes the Deployment name plus a hash of the Pod template. The ReplicaSet then creates Pods whose names include the ReplicaSet name plus another random suffix.

The result is a naming hierarchy you can read in output:

The hash in the ReplicaSet name is derived from the Pod template spec. This matters: when you change the Pod template (a new image tag, a changed environment variable, a modified resource limit), the hash changes, the Deployment creates a new ReplicaSet with a new name, and the old ReplicaSet is scaled to zero. This is the foundation of rolling updates, the topic of rung 7. For now, understand that each distinct Pod template version gets its own ReplicaSet, and the Deployment orchestrates the transition between them.

The ownership chain and ownerReferences.

Kubernetes formalizes parent child relationships via a field called ownerReferences embedded in every child object's metadata. If you run and look at the top of the output, you will see something like:

This tells the cluster: "This Pod is owned by this ReplicaSet. If the ReplicaSet is deleted, garbage collect this Pod too." The same pattern appears one level up, the ReplicaSet has an ownerReference pointing at the Deployment.

The ownerReferences field is not just informational. The garbage collector watches it. When you delete a Deployment, the cascade proceeds: Deployment deleted becomes ReplicaSet deleted (via ownerReference) becomes Pods deleted (via ownerReference). You can override this with if you want to leave the Pods running after deleting the Deployment, but in practice you almost never want that.

Labels and selectors, the loose coupling mechanism.

Here is the part that trips up almost every beginner and causes the most confusing failure modes.

A ReplicaSet finds its Pods via a label selector, a query of the form "give me all Pods with these key value labels." It does not find its Pods via a hard pointer or a list of UIDs. The relationship is loose, query based.

In a Deployment manifest, labels appear in two different places:

and must match. The selector says "I own Pods with these labels." The template says "stamp these labels onto every Pod I create." If they do not match, the ReplicaSet creates Pods that it then cannot find via its own selector, you end up with zero managed Pods and a runaway Pod creation loop, or the API server rejects the manifest outright (modern Kubernetes validates this on admission).

You can add extra labels to the Pod template (for human organization, for a Service selector, for monitoring scrape targets) as long as the selector labels are a subset of the template labels. The selector only needs to match; it does not need to be exhaustive.

This same label selector mechanism is used by Services to find their backends, by NetworkPolicies to target Pods, and by the HorizontalPodAutoscaler to know what to scale. You will see it on every rung from here forward. The pattern is always: declare labels on the thing, write a selector on the controller or service, ensure the selector is satisfied by the labels.

The futility of editing a controller owned Pod.

Here is a scenario that confuses people coming from a VM or bare metal background.

You have a 3 replica Deployment running version of your app. One of the Pods is misbehaving. You run and change the image tag to directly on the Pod spec. What happens?

The Pod is restarted with the new image for a moment, then the ReplicaSet's reconciliation loop fires. It observes the Pod's actual spec has drifted from the template it owns. Depending on Kubernetes internals, it either reverts the Pod or deletes it and creates a fresh one from the template (which is still ). Either way, your edit is lost.

This is not a bug. This is the system working correctly. The ReplicaSet's source of truth is its stored Pod template. Individual Pod specs are considered ephemeral expressions of that template, not first class persistent objects. If you want to change what the Pods run, change the Deployment's Pod template. The Deployment will create a new ReplicaSet, which will create Pods from the updated template.

The mental model: Pods owned by a controller are cattle, not pets. You do not nurse a sick cow back to health; you replace it. You change the herd's breeding spec, not the individual animal.

Scaling: adjusting the thermostat dial.

Scaling a Deployment is conceptually simple: change the replicas field and re apply. The ReplicaSet reconciliation loop does the rest.

You can also use the imperative shortcut:

Both approaches write the new desired count to the Deployment object in etcd. The ReplicaSet controller wakes up, counts three existing Pods, sees desired is five, and creates two more. Within seconds you have five running Pods.

Scaling down works identically in reverse. Set, apply, and the controller terminates three Pods. Which three? Kubernetes uses a priority ordering, it prefers to delete Pods that are not yet running over Pods that are healthy, and among healthy Pods it tends to spread deletions across nodes, but for your mental model, treat the selection as arbitrary. You declared five identical interchangeable replicas. Now you declared two. Three are terminated. Which three does not matter.

This interchangeability is the core reason Deployments work well for stateless applications and poorly for stateful ones. A stateless web server does not care which replica handles a given request; all replicas are equal. A database replica cares very much about its identity, its persistent volume, and its position in a replication chain. For stateful workloads, Kubernetes offers StatefulSet, which assigns each Pod a stable ordinal name and a persistent volume that follows it through restarts. For workloads that need exactly one replica on every node (log shippers, monitoring agents), Kubernetes offers DaemonSet. Both are named here for orientation; rung 3 is not their home.

Self healing: what it looks like on the terminal.

Here is the experience that makes the concept click. Apply a 3 replica Deployment, then in a second terminal watch the Pods:

The flag streams live updates. Now in a third terminal:

In the watching terminal you will see the Pod enter Terminating status, disappear, and within a few seconds a new Pod with a different suffix appear and transition through Pending becomes ContainerCreating becomes Running. The name is different. The IP address is different. The count is back to three.

This is self healing in action. It is also a preview of the problem that Services solve: if Pod IPs change every time a Pod is replaced, how does any other workload reliably reach your app? That is the question rung 4 answers with the Service abstraction.

The workflow (copy this).

Goal: Start from a bare Pod, convert it to a Deployment, observe the ownership chain, scale, and trigger self healing.
Write a minimal Deployment manifest. Base it on the template in the next section. Set, choose an image, set app labels consistently in both selector.matchLabels and spec.template.metadata.labels.
Apply it.
Confirm the chain exists.

Look for lines prefixed, and. Note the naming hierarchy, the ReplicaSet name contains the Deployment name, the Pod names contain the ReplicaSet name.
Inspect the ReplicaSet directly.

In the describe output find the line pointing at the Deployment, and the line showing the label query.
Inspect a Pod's ownerReference.

Confirm the Pod is owned by the ReplicaSet.
Scale up.

Count five Pods. Two new ones will have appeared.
Scale down.

Count two Pods. Three were terminated.
Trigger self healing. In one terminal, watch Pods live:

In another terminal, delete a Pod by name:

Watch the deleted Pod disappear and a replacement appear.
Confirm the replacement has a new name and (implicitly) a new IP.
The new Pod name ends in a different random suffix. Note this for rung 4: stable endpoints require a Service.
Attempt to edit an owned Pod (the futility exercise).

Change some innocuous field in the spec (e.g., add an environment variable). Save. Run after a few seconds and observe the change has been reverted or the Pod replaced.

Produce the artifact.

Annotated Deployment manifest.

"Who owns what" tracing checklist.

Run these commands after applying the manifest. Check each box as you confirm:

Pitfalls.

Pitfall 1: matchLabels and template labels don't match, zero Pods or infinite creation

The tell: You apply a Deployment. shows. shows the ReplicaSet was created but no Pods match its selector. Or the API server rejects the manifest immediately with a validation error about selector immutability.

Fix: Check that every key value pair in spec.selector.matchLabels appears verbatim in spec.template.metadata.labels. Copy paste the block and verify character for character. A trailing space, a different value, or a missing key is enough to break the match. Modern Kubernetes validates this on admission and will reject manifests where the selector does not match the template, so you may catch this before the object even lands in the cluster.

Pitfall 2: Editing an owned Pod directly and expecting the change to persist

The tell: You, save, and the change is silently reverted seconds later. Or the Pod is deleted and replaced with one that does not have your change.

Fix: Never edit a Pod that is owned by a controller for the purpose of making a lasting change. Edit the Deployment's Pod template ( and change spec.template). Kubernetes will create a new ReplicaSet with a new template hash and roll out updated Pods. The old Pods are replaced. Your change is now in the source of truth, not a transient Pod spec.

Pitfall 3: Treating replicas as having identity, surprised by new IPs and names after scaling or self healing

The tell: After a Pod is replaced following a delete or node failure, other services that stored the old Pod's IP address can no longer reach the app. Or monitoring dashboards show gaps because the Pod name changed.

Fix: Pod IPs and names are ephemeral. Never hard code a Pod IP or name in any configuration. This is exactly the problem rung 4 solves: a Service gives you a stable virtual IP and DNS name that tracks whichever Pods are healthy at any moment. If you are feeling this pain now, the Service lesson is the direct answer.

Pitfall 4: Using a Deployment for stateful workloads

The tell: Your application needs stable hostnames (e.g., ) across restarts, or each replica needs its own persistent volume (database data directory, write ahead log). A Deployment gives you none of this, Pods get random names and any volume they share is shared across all replicas (unless you mount separate PVCs manually, which is fragile).

Fix: Use a StatefulSet for workloads that require stable identity and per replica persistent storage. The Deployment is the right default for stateless apps. Stateful infrastructure (databases, message queues, distributed caches) usually belongs in a StatefulSet or, better, as a managed cloud service outside the cluster. Do not fight the Deployment abstraction into a shape it was not built for.

Pitfall 5: Mutating the live ReplicaSet directly

The tell: You run and change the Pod template, expecting the Pods to update. Nothing changes, the existing Pods are untouched, and the next time the Deployment controller runs, it overwrites your edits to the ReplicaSet.

Fix: The ReplicaSet is owned by the Deployment. The Deployment's controller will overwrite manual changes to the ReplicaSet on the next sync cycle, just as the ReplicaSet's controller overwrites manual changes to owned Pods. The entire point of the ownership chain is that the top level object is the source of truth. Always change the Deployment. Let the chain propagate downward.

Pitfall 6: Forgetting that is imperative and will be overwritten by a subsequent

The tell: You run to temporarily increase capacity. An hour later a teammate runs where the file still says. Your five replicas are quietly scaled back down.

Fix: Treat the manifest file as the source of truth. If you scale imperatively for a quick fix, immediately update the manifest to match, or use something like a GitOps pipeline that keeps the file authoritative. For production workloads that auto scale, omit the replicas field from the manifest and let a HorizontalPodAutoscaler (rung 8) own the replica count, a on a manifest with no replicas field will not overwrite HPA managed counts.

Terms used.
Deployment, The workhorse controller for stateless apps; it manages a ReplicaSet, owns the Pod template, and orchestrates rolling updates and rollbacks.
ReplicaSet, The controller that maintains a specified number of identical Pod replicas matching a selector, recreating Pods when the count falls short.
Replica, One of the identical Pod instances a controller maintains; replicas are interchangeable (treated as cattle, not pets) and get new IPs when recreated.
Label / Selector, Key value tags on objects (labels) and the queries that match them (selectors); the loose coupling mechanism by which controllers and Services find the Pods they manage.
Pod, The smallest deployable unit, wrapping one or more tightly coupled containers that share a network namespace and can share storage.
Reconciliation loop, The continuous process by which a controller compares desired state to observed state and takes action to close the gap.
Self healing, The cluster's automatic replacement or restart of failed Pods and rescheduling around dead nodes to maintain declared desired state.
Declarative model, The Kubernetes operating principle where you describe the desired end state in YAML and the system continuously reconciles actual state toward it, rather than issuing imperative start/stop commands.
Controller manager, The control plane component running the reconciliation loops behind built in resources such as Deployments, ReplicaSets, and Services.
apply (kubectl apply), The declarative command that submits a manifest describing desired state to the cluster, creating or updating the object so reconciliation can drive reality toward it.
describe (kubectl describe), A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.
kubectl, The command line tool for talking to the cluster's API server to apply manifests and inspect or manipulate objects.
Manifest, A YAML (or JSON) file declaring a Kubernetes object's desired state, submitted via kubectl apply.
StatefulSet / DaemonSet, Sibling controllers to Deployment for stateful workloads (stable identity and storage) and per node workloads respectively; named but out of this guide's deep scope.
Cluster, A set of machines running Kubernetes as one logical system, comprising a control plane and one or more worker nodes.

Going deeper.

Read.
The official Kubernetes documentation section on Deployments covers the full spec reference and the relationship between Deployments and ReplicaSets in authoritative detail. Start with the "Writing a Deployment Spec" page.
The ownerReferences design is documented in the Kubernetes API concepts pages under "Garbage Collection." Reading it demystifies how the cascade delete chain actually works at the API level.

Practice.
Apply a Deployment, then delete it with and observe that the ReplicaSet and Pods survive. Then manually delete the ReplicaSet and observe the Pods disappear. This traces the cascade logic concretely.
Write two Deployments that accidentally use the same label on their Pods but different selectors. Apply them and watch what happens to the Pod counts, you are essentially introducing label collisions that confuse the ownership tracking.
Run and read the full output. Find the status block: observedGeneration, replicas, updatedReplicas, readyReplicas, availableReplicas. These fields are how the Deployment reports the gap between desired and actual state. They are also what the HorizontalPodAutoscaler reads when deciding whether to scale.

Bridge to Rung 4.

You have now seen that when a Pod is deleted and replaced, it gets a new name and a new IP address. Run the self healing exercise one more time and ask: if the other microservices in your cluster have a config entry that says "reach the app at 10.0.1.47" and the replaced Pod's new IP is "10.0.1.83", how do clients find the app reliably?

The answer is that they should not be reaching Pods by IP at all. They should be reaching a Service, a stable virtual IP and DNS name that the cluster keeps pointed at whichever Pods are healthy at any moment. The Service uses the same label selector mechanism you learned in this lesson to find its backends. Rung 4 is the direct continuation of everything you built here.


Part 8. Services And Stable Networking.

L04, Services and Stable Networking.
Pod IPs are disposable: the moment you start addressing Pods directly, you are building on sand, use a Service and address it by name forever.

Tier: Novice Lesson handle: A ClusterIP Service in front of a multi replica Deployment, reached by in cluster DNS name from another Pod; delete a backing Pod and show traffic continues via remaining replicas.

Intuition.

Picture a restaurant with a published phone number. That phone number is printed on menus, plastered on Yelp, and baked into the muscle memory of every regular customer. It never changes. But the staff behind the scenes? They rotate constantly. A cook calls in sick and a replacement shows up. A server finishes their shift and heads home. New hires start. The restaurant might even expand, two locations now, both reachable by the same number through a central dispatch that routes to whoever picks up.

You, the customer, do not care. You dial the number. You reach a human who takes your order. The internal churn is completely invisible.

A Kubernetes Service is that published phone number. The Pods behind it are the staff, constantly coming and going as they crash, scale, reschedule, and restart. Each Pod arrival brings a new IP address (its equivalent of a new phone extension), but the Service's virtual IP and DNS name stay rock solid. Any workload in your cluster that wants to reach your application uses the Service name, not a Pod IP. It dials the number and reaches whoever's on shift.

This is the central insight of rung 4: never talk to a Pod directly. Address the Service. Let Kubernetes figure out which Pod answers.

What's actually happening.

Why Pod IPs are ephemeral, and why that matters.

When Kubernetes schedules a Pod onto a node, the node's CNI plugin assigns that Pod an IP address from a pool managed by the cluster network. That IP address is valid only as long as the Pod is alive on that node. The moment the Pod is deleted, for any reason at all, the IP goes back into the pool. If a replacement Pod is created (which a Deployment's ReplicaSet will do automatically), the replacement gets a new IP drawn from the pool. That new IP is unpredictable.

The reasons a Pod can vanish and reappear with a new IP are numerous and mundane:
Crash and restart. A container process dies, the kubelet restarts the container, but if the kubelet cannot revive it, the Pod may be evicted and a new one scheduled. New IP.
Scale down then scale up. You run and then back to 3. Three brand new Pods, three brand new IPs.
Node failure or maintenance. A node goes offline. The control plane reschedules all its Pods onto surviving nodes. New IPs on the new nodes.
Rolling update. As you'll see in rung 7, a rolling update creates new Pods (new IPs) and terminates old ones. The entire IP landscape of your Deployment shifts with every deploy.

If you have a second service, say, a frontend application, and it has the Pod IPs of your backend baked into its configuration, it will break every single time any of those events occur. This is not a theoretical failure mode; it is a guaranteed one. The question is not if the IPs change, but when.

This is the gap the Service exists to fill.

What a Service provides.

A Service is a Kubernetes object, defined in YAML and stored in etcd just like a Pod or Deployment. It does three things simultaneously:

1. A stable virtual IP (the ClusterIP). When you create a Service, Kubernetes allocates a virtual IP from a reserved range (separate from Pod IPs). This IP does not belong to any node or any container. It is a fiction maintained by the cluster's networking layer. It never changes as long as the Service object exists.

2. A stable DNS name. The cluster's in cluster DNS server automatically creates a DNS record for every Service. The full name is. Within the same namespace, the short name resolves to the same address. Any Pod in the cluster can resolve this name and get the Service's virtual IP back, reliably, consistently, regardless of what the Pods behind the Service are doing.

3. Load balancing across healthy backends. The virtual IP does not sit idle, it actively distributes incoming connections across the set of Pods that match the Service's label selector. Round robin ish distribution, at the network level. No single Pod shoulders all the traffic.

Endpoints and EndpointSlices: the selector keeps watch.

Here is the mechanical link between the Service declaration and the living, breathing set of Pods it routes to.

When you create a Service with a selector, Kubernetes' Endpoints controller (part of the controller manager) immediately begins watching all Pods in the cluster. Whenever a Pod appears or disappears, the controller re evaluates: does this Pod's labels match this Service's selector? If yes and the Pod is ready, add it to the Endpoints list. If no, or if the Pod is not ready, remove it.

The Endpoints object (or EndpointSlices in more recent clusters, a scalability improvement that shards the list) is the real time manifest of which Pod IPs should receive traffic. You can inspect it directly:

You will see a list of pairs, one per backing Pod. This list is the ground truth that acts on to program actual routing rules. Watch it change in real time as Pods come and go.

One detail worth internalizing: readiness gates the Endpoints list. A Pod that exists but has not yet passed its readiness check is not added to Endpoints. This means the Service naturally drains traffic away from unhealthy instances. You will study readiness probes deeply in rung 6; for now, know the forward reference: readiness and Services are partners, not independent features.

kube proxy: the enforcement layer.

On every node in the cluster runs a component called kube proxy. Its job is to watch Endpoints and translate the Service's virtual IP into rules that the node's kernel uses to forward packets. In most clusters this happens via iptables or IPVS rules installed on each node. When a Pod sends a packet to the Service's virtual IP, the kernel intercepts it and rewrites the destination to one of the actual Pod IPs in the Endpoints list, picking roughly at random.

kube proxy is a node agent, not a proxy in the traditional sense (it does not sit in the data path after setup, it programs the kernel, then gets out of the way). The deep anatomy of how iptables or IPVS chains are assembled is rung 10 territory. What matters now is the conceptual model: virtual IP becomes node kernel rules (maintained by kube proxy) becomes real Pod IP.

Because this all happens at layer 4 (TCP/UDP), the load balancing is not session aware by default. Two requests from the same client are as likely to hit different Pods as the same one. There is no built in concept of sticky sessions at the Service level. If your application needs request level routing, sticky sessions, or path based dispatch, that belongs in an Ingress controller (rung 7), not a Service.

In cluster DNS: talking by name.

The DNS system deserves its own dedicated attention because it is what makes Services actually usable in practice.

Every Kubernetes cluster runs a DNS server (historically kube dns, more commonly CoreDNS today) as a Deployment in the namespace. Every Pod in the cluster has its automatically configured to use this server. The result: any Pod can resolve any Service by name.

The full DNS name for a Service follows a predictable schema:

Breaking it down, the metadata.name of the Service object, the namespace the Service lives in
svc, a fixed segment indicating this is a Service
cluster.local, the cluster's DNS domain (configurable, but almost universally cluster.local)

So if you have a Service named in the backend namespace, its full DNS name is.

Short names work within a namespace. If your frontend Pod is also in the backend namespace, it can resolve directly, the search domain in fills in the rest. This is why you see application configs like rather than full FQDNs, they work as long as the caller and the Service are in the same namespace.

Cross namespace calls require at least. If your frontend is in the frontend namespace and needs in backend, it must use (or the full FQDN). Using just will fail, it will search the frontend namespace and find nothing.

This cross namespace confusion is a common gotcha that trips up practitioners at every level. You will hit it, so note it now.

Service types: choosing the right exposure.

A Service's type field controls how and where it is reachable. There are four types; three matter immediately.

ClusterIP (the default).

ClusterIP is what you get when you omit the type field entirely. The Service receives a virtual IP that is reachable only from inside the cluster, from other Pods and from nodes. Nothing outside the cluster can reach a ClusterIP Service directly.

This is the right type for the vast majority of internal traffic: a frontend Pod talking to a backend Pod, a microservice calling another microservice, an application connecting to its database. In cluster DNS makes this seamless, resolves to the ClusterIP, and everything works.

ClusterIP is also a security default in the right direction: by not exposing a Service externally unless you explicitly ask, it reduces the cluster's attack surface.

NodePort.

NodePort builds on ClusterIP: it still creates the internal virtual IP and DNS name, but additionally opens a fixed port on every node in the cluster. Traffic arriving at gets forwarded into the Service and then to a backing Pod.

This lets external traffic reach your application without needing a cloud load balancer, useful in environments where you are running bare metal or in a development setup without cloud infrastructure. It also works as a low level building block that higher level mechanisms (like some Ingress controllers) sit on top of.

In practice, NodePort has real drawbacks for production use: every service consumes a port from a limited range across all nodes; clients need to know a node IP (which can change if nodes are replaced); and there is no intelligent health checking at the node layer. Using NodePort directly to expose production traffic is generally a smell, you probably want LoadBalancer or Ingress instead.

LoadBalancer.

LoadBalancer also builds on NodePort, and additionally instructs the cluster to provision an external load balancer from the underlying infrastructure provider. On AWS this means an ELB/ALB/NLB. On GCP a Network Load Balancer. On Azure a standard LB. The cloud provisions the resource, connects it to the NodePort on your nodes, and the Service's status.loadBalancer.ingress field is populated with the external IP or hostname you can point DNS at.

This is the straightforward way to expose a single service to the internet. The downside is cost and sprawl: each LoadBalancer Service provisions a dedicated cloud load balancer, which typically has a fixed cost per hour. If you have twenty microservices that all need external access, using LoadBalancer per service is expensive and operationally messy. The right answer in that scenario is a single Ingress controller (itself often a LoadBalancer Service) with path and host routing, but that is rung 7 territory.

ExternalName (brief mention).

The fourth type, ExternalName, creates a Service that resolves to an external DNS name rather than backing Pods. It is a DNS alias inside the cluster, useful for pointing in cluster workloads at external databases or third party APIs by a cluster local name. It does not involve kube proxy or iptables at all; CoreDNS handles it with a CNAME record. It comes up rarely enough that rung 4 just names it and moves on.

The ports trifecta.

Service manifests have three port related fields that confuse beginners:
port, the port the Service listens on (what other Pods connect to)
targetPort, the port on the Pod that traffic is forwarded to (what your container actually listens on)
nodePort, only for NodePort/LoadBalancer; the port opened on every node

It is perfectly normal, and common, for port and targetPort to differ. You might expose a Service on port 80 while your container listens on port 8080. targetPort can also be a named port (the name defined in the Pod spec's containerPort), which is a nice practice because it decouples the manifest from hard coded port numbers.

The full picture: from a Pod calling a Service.

Let's trace a request from scratch so every component clicks into place:
Pod A (frontend) wants to talk to the Service in the same namespace.
Pod A's process calls. The OS looks up via DNS.
CoreDNS resolves to, say, the Service's ClusterIP.
The frontend Pod sends a TCP packet to.
The Linux kernel on that node intercepts the packet (via iptables/IPVS rules installed by kube proxy) and rewrites the destination to one of the Endpoints, say (a real Pod IP/port).
The packet is routed to the node running that Pod and delivered.
The backend Pod processes the request and replies. The reply path is similarly handled.

At no point did Pod A need to know any Pod IPs. It only needed the Service name.

Pod A never learns a Pod IP, DNS resolves the Service name, and kube proxy's kernel rules do the rest.

The workflow (copy this).

This workflow walks you through creating a Service, verifying it, testing it via DNS from another Pod, and proving that deleting a backing Pod does not interrupt traffic.

Step 1, Deploy a multi replica application.

Apply a Deployment with at least 2 replicas so you have multiple backends to prove load balancing and continuity:

Step 2, Create a ClusterIP Service.

The selector must match the Pod labels exactly:

Step 3, Inspect the Service and Endpoints.

The output shows the ClusterIP and port. The output should list three IP:port entries, one per Pod. If the Endpoints list is empty, your selector does not match your Pod labels (the most common mistake at this stage).

Step 4, Launch a throwaway Pod and test by DNS name.

This spins up a single Pod, runs, prints the response, and removes the Pod on exit. If you get a response, DNS resolution and Service routing both work.

Run it a few times and watch the response body, an echo server will show you which backend Pod handled the request. You should see different Pod IPs in the response across calls, illustrating the round robin distribution.

Step 5, Delete a backing Pod and prove continuity.

In one terminal, run repeated requests:

In a second terminal, delete one of the Pods:

Watch the first terminal. You will see the deleted Pod's name disappear from responses, traffic was redistributed to the two surviving Pods within seconds. The ReplicaSet will then create a replacement Pod; eventually a third name appears in the rotation with a new IP. The Service tracked all of it without you touching anything.

Step 6, Inspect the Endpoints again.

During the brief window between deletion and replacement, you should see only two entries. After the replacement Pod is ready, three entries return. This is the Endpoints controller at work.

Produce the artifact.

Annotated ClusterIP Service manifest.

Service type decision table.

"Is my Service wired up?" checklist.
shows N entries matching your replica count
Labels on the Pod template match spec.selector on the Service, character for character
port and targetPort are correct (targetPort matches the container's actual listen port)
Pods are in Running state and passing readiness (if probes are configured)
DNS name resolves from inside the cluster: + confirms it
If cross namespace: using or full FQDN, not just

Pitfalls.

Pitfall 1: Hardcoding Pod IPs in configuration
The tell: an application config contains a literal IP like pointing at a Pod, and the app breaks mysteriously every time a Pod is replaced or the cluster is modified.
Fix: Never store a Pod IP anywhere. Always use the Service DNS name. If you find yourself needing a Pod's IP in application code or config, that is a strong signal you are missing a Service.

Pitfall 2: Selector mismatch, empty Endpoints, connection refused
The tell: shows a ClusterIP, but shows under the addresses column. Callers get or hang.
Fix: Run and look at the Selector field. Then run and compare. A single character difference, vs, is enough to break the match. Spelling and hyphenation are exact.

Pitfall 3: One LoadBalancer per Service instead of an Ingress
The tell: you have eight microservices, each with, and your cloud bill is growing from eight load balancers that are each mostly idle.
Fix: Put a single Ingress controller (which uses one LoadBalancer) in front of all of them and use hostname or path routing to fan out to the right ClusterIP Service. This is the standard architecture once you have more than one or two publicly accessible services. Wait for rung 7 to implement it.

Pitfall 4: Expecting sticky sessions
The tell: a stateful operation breaks because two consecutive requests from the same user land on different Pods, which do not share session state.
Fix: Services are L4 round robin by default, they do not maintain client affinity across connections. If you need session stickiness, the first and best fix is to make your application stateless (store session data in Redis, a database, or a cookie). If you must have affinity, is available on Services and routes traffic from the same source IP to the same Pod, but it is a blunt tool with significant limitations. True sticky session logic belongs in an Ingress controller or a service mesh, not a plain Service.

Pitfall 5: Cross namespace DNS confusion
The tell: a Pod in namespace frontend tries to call and gets a DNS resolution failure or, worse, silently resolves to a different service named in the frontend namespace that happens to exist.
Fix: When calling a Service in a different namespace, always use at minimum (service.namespace form). The fully qualified name is unambiguous and safe anywhere. Make this a team convention for all cross namespace calls.

Pitfall 6: Using NodePort in production
The tell: your production system exposes services directly via URLs, and you are nervous every time a node is replaced or the IP changes.
Fix: NodePort is a development convenience and a building block, not a production exposure strategy. For production, use LoadBalancer if you need a dedicated external IP, or (better) put an Ingress controller in front of ClusterIP services and expose only the Ingress controller via LoadBalancer. Node IPs change; Service names and cloud LB hostnames do not.

Terms used.
Service, A Kubernetes object that gives a stable virtual IP and DNS name to a set of Pods, tracking healthy backends by label selector and load balancing across them. The solution to ephemeral Pod IPs.
ClusterIP, The default Service type. Allocates a virtual IP reachable only from inside the cluster. The canonical way to expose one workload to another within the cluster.
NodePort, A Service type that additionally opens a fixed port on every cluster node, allowing external traffic to reach the Service via any node's IP. Useful for development; not recommended for production.
LoadBalancer (Service type), A Service type that asks the cloud provider to provision an external load balancer and point it at the Service. The simple path to internet exposure for a single service.
ExternalName, A Service type that creates a DNS CNAME alias to an external hostname rather than routing to Pods. Lets in cluster workloads reach external services by a cluster local name.
Endpoints / EndpointSlices, The continuously updated list of Pod IP:port pairs backing a Service. Managed by the Endpoints controller; gated by Pod readiness. What kube proxy actually reads to program routing rules.
DNS (in cluster), The cluster DNS server (typically CoreDNS) that gives every Service a resolvable name in the format. All Pods have their resolv.conf pointed at it automatically.
kube proxy, A node agent that reads Endpoints and programs kernel level rules (iptables or IPVS) on every node so that packets destined for a Service's virtual IP are forwarded to real Pod IPs.
Label / Selector, Labels are key value tags on objects. A Service's spec.selector specifies which label key value pairs a Pod must have to be included in the Service's Endpoints. The matching must be exact.
CNI (Container Network Interface), The plugin that assigns Pod IPs and connects Pods across nodes. The reason Pod IPs exist at all, and the reason they change when Pods are recreated on different nodes.
Replica, One of the identical Pod instances managed by a ReplicaSet. When a replica is deleted and replaced, the replacement gets a new IP, one of the core motivations for using a Service instead of addressing Pods directly.
Reconciliation loop, The control loop that keeps the Endpoints list in sync with reality. As Pods appear and disappear, the loop updates Endpoints so the Service always routes to live, healthy Pods.

Going deeper.

Read:
The official Kubernetes docs page on Services covers the full spec reference including sessionAffinity, externalTrafficPolicy, and dual stack IPv4/IPv6 configurations, worth skimming to know what options exist even if you do not need them yet.
The Endpoints and EndpointSlices documentation explains why EndpointSlices were introduced (scalability beyond a few hundred Pods) and how they interoperate with Endpoints.

Practice:
Deploy two separate applications (a frontend and a fake backend) in the same namespace, wire a ClusterIP Service in front of the backend, and have the frontend call it by DNS name. Confirm it works. Then move the backend to a different namespace and fix the DNS name in the frontend's config.
Try and observe how it changes routing behavior compared to the default. Notice what happens when the Pod it is pinned to is deleted.
Run and and compare what you see. Understand the relationship.

Bridge to rung 5:
Right now, your application's configuration is baked into its container image, database hostnames, feature flags, API keys. That is fragile: changing config requires rebuilding and redeploying the image. Rung 5 introduces ConfigMaps and Secrets, objects that externalize config and sensitive values so you can change them without rebuilding. You will also meet Namespaces as a way to partition your cluster, and resource requests and limits as the mechanism that tells the scheduler how much CPU and memory your Pods need, and that prevents one runaway Pod from starving its neighbors. The DNS short names you learned here ( within a namespace) make much more sense once you understand namespaces as the boundary they operate within.


Part 9. Config Secrets Namespaces Resources.

L05, Configuration, Secrets, Namespaces, and Resources.
The baked in config problem: the moment you hard code a database URL, an API key, or even a log level into your container image, that image becomes environment specific, you can't promote it from staging to production without rebuilding, and you've probably shipped a credential into your registry.

Tier: Intermediate Lesson handle: An app running in a dedicated namespace that reads a setting from a ConfigMap (env var) and a credential from a Secret (mounted file), with CPU/memory requests and limits set, plus a written note on why the Secret is not really encrypted and what you plan to do about it.

Intuition.

Picture a modern commercial kitchen. The chef (your application container image) is the same person every shift, same skills, same training, same knife technique. What changes between a Tuesday lunch service and a Saturday dinner rush is the settings sheet pinned to the pass: which supplier delivered the fish today, what the specials are, where the walk in keys are kept. The chef doesn't need to be retrained for each service. You just swap the settings sheet.

That settings sheet comes in two flavors in Kubernetes. The first is a ConfigMap, the whiteboard near the door that everyone in the kitchen can read: "tonight's fish is halibut, service starts at 6, table count is 40." Non sensitive, freely visible. The second is a Secret, the safe in the manager's office that holds the cash drawer combination and the liquor license code. Still a piece of paper with text on it, but locked away, or at least supposed to be.

Now zoom out and picture the whole restaurant building. The kitchen occupies one floor. The private dining room is on another floor. The staff locker rooms are on a third. Each floor is a namespace: same building (cluster), shared infrastructure (nodes, network), but logically partitioned. A napkin dropped on the kitchen floor doesn't appear on the private dining room floor. A quota for how many tables the kitchen can set doesn't affect the private dining room's quota. The floors don't bleed into each other unless you explicitly build a staircase.

Finally, think about desk reservations in an open plan office. Each employee reserves a desk of a certain size, enough for two monitors, a keyboard, a coffee mug. That reservation is their request: the building manager guarantees that space exists before they show up. But the employee also has a limit: they can temporarily spread papers into the next seat if it's empty, but they cannot commandeer the whole row permanently. If they exceed the hard space limit, facilities removes their stuff. In Kubernetes, "removes their stuff" means either throttling CPU or, for memory, killing the container outright. The request is a promise to the scheduler; the limit is a hard ceiling enforced at runtime.

Those three analogies, settings sheet, office floor, desk reservation, are the whole lesson. Everything else is mechanism.

What's actually happening.

ConfigMaps: externalizing non sensitive configuration.

A ConfigMap is a Kubernetes object in the v1 API group. It holds a flat map of string keys to string values (or to multi line file like blobs). Nothing about it is special at the storage layer, it lives in etcd alongside your Pods and Services, readable by anyone with the right RBAC permissions.

You create one from literals on the command line, from a file, or from a full YAML manifest. The manifest form is the one you should keep in version control:

The data field can hold simple key value pairs or multi line file content, note database.properties above is treated as a single value whose contents look like a file.

Injecting as environment variables. In your Pod spec's or section you reference the ConfigMap:

This injects every key in the ConfigMap as an environment variable. If you want only specific keys:

Injecting as mounted files. Alternatively, mount the ConfigMap as a volume. Each key becomes a file inside the mounted directory:

After mounting, contains info, and contains the multi line block.

Update semantics, a real nuance. When you update a ConfigMap, the behavior your running Pod sees depends on how you injected it. Environment variables are snapshotted at Pod startup: the process has a copy of the value baked into its environment, and it will not see the new value until the Pod is restarted. Mounted files, on the other hand, are eventually updated in place by the kubelet, the files on disk will change without a Pod restart. "Eventually" means there is a sync period (the kubelet's sync interval and a ConfigMap cache TTL), so it is not instant. Your application still needs to watch for file changes and re read them; it is not automatic at the application level. The exact timing behavior is an implementation detail of the kubelet version running in your cluster, consult current documentation rather than assuming specific latencies.

The practical takeaway: if your app reads config once at startup (most apps do), env vars and mounted files are functionally equivalent and you need a rollout to pick up changes either way. If your app watches a config file and hot reloads (feature flags, log levels), mounted files give you the plumbing; env vars give you nothing.

Secrets: the centerpiece of honesty.

A Secret looks almost identical to a ConfigMap in structure, but uses data with base64 encoded values (or stringData which Kubernetes will encode for you):

Now the blunt truth that every Kubernetes operator needs to internalize:

Base64 is not encryption. It is a reversible encoding. Anyone who can run will see the base64 strings, and anyone who can pipe that through will have the plaintext. Anyone with direct access to etcd, the key value store that backs your cluster, can read all Secrets in plaintext unless you have configured encryption at rest. By default, most Kubernetes distributions do not enable encryption at rest. The word "Secret" is a category name, not a security guarantee.

What does actually protect Secrets:
Encryption at rest, configuring the API server to encrypt etcd data using a KMS (key management service) provider or a local key. This means the data sitting on disk in etcd is ciphertext. It is a cluster level configuration, not a per Secret option.
Tight RBAC, ensuring that only the ServiceAccounts and humans who legitimately need a Secret can read it. The get/list/watch verbs on Secrets should be restricted, not handed out with broad namespace level bindings.
External secret managers, tools like HashiCorp Vault, AWS Secrets Manager, or GCP Secret Manager store the actual secret value outside the cluster and inject it into Pods at runtime via operator or sidecar patterns. The Kubernetes Secret object may hold only a reference or a short lived token, not the credential itself. This is the most secure pattern for production.
Never logging Secret values, applications that print their full environment on startup (very common in debugging setups) will leak Secret values into log streams. Scrub logs or use mounted files (discussed next).
Never committing Secret manifests to git, a Secret YAML in your repository is a plaintext credential in your version history, forever. Use sealed secrets, SOPS, or a CI/CD secrets injection pattern instead.

Injection: same two paths as ConfigMap. You can inject Secrets as environment variables:

Or as mounted files:

Env vars vs. mounted files for Secrets, a real tradeoff. Environment variables are convenient but have a well known problem: they leak. A process's environment is visible to all child processes it spawns, shows up in on Linux, gets printed by debugging tools, and appears in crash dumps. For non sensitive config, this is fine. For database passwords and API keys, it is a meaningful attack surface.

Mounted files are better for credentials. The file lives in a tmpfs mount (in memory, never written to node disk), is only accessible to the process that can read the path, rotates when the Secret is updated (with the same kubelet sync caveat as ConfigMaps), and does not bleed into child process environments. The tradeoff is that your application must read from a file path rather than an environment variable, a small code change, but worth it for sensitive values.

The practical pattern: use env vars for non sensitive config (log levels, feature flags, service URLs), use mounted files for credentials (passwords, tokens, TLS certificates).

Namespaces: floors in the building.

A namespace is a logical partition of the cluster's API surface. Within a namespace, names must be unique. Across namespaces, they do not need to be. can exist in both and without conflict.

Common partitioning strategies:
By environment: staging, production, development, all in the same cluster.
By team: payments, identity, catalog, each team owns their floor.
By application, monitoring, finer grained isolation within a team.

None of these is universally correct. Many organizations mix them: one cluster per environment (true isolation at the infrastructure level), namespaces per team within each cluster.

Creating a namespace is one line of YAML:

Or. Everything you then create, Pods, ConfigMaps, Secrets, Services, Deployments, should specify in its metadata.

The default namespace trap. When you omit a namespace in a manifest or a kubectl command, the object lands in default. This is fine for experiments. In any shared or production cluster it is a significant problem: no quota enforcement, RBAC policies tend to be broad there, names collide between teams, and you have no logical isolation. Treat default as a sandbox and move everything real into named namespaces.

Namespaced vs. cluster scoped resources. Not everything lives in a namespace. This is a common point of confusion.

Namespaced resources (they belong to a specific namespace):
Pod, Deployment, ReplicaSet, Service, ConfigMap, Secret
ServiceAccount, Role, RoleBinding
ResourceQuota, LimitRange
PersistentVolumeClaim, Ingress

Cluster scoped resources (they exist at the cluster level, not inside any namespace):
Node
PersistentVolume (the cluster wide storage resource; PVCs that claim it are namespaced)
ClusterRole, ClusterRoleBinding
Namespace itself
StorageClass, IngressClass

This matters for RBAC: a Role can only grant access to namespaced resources within its own namespace. To grant access to cluster scoped resources, or to grant access across all namespaces, you need a ClusterRole.

ResourceQuota and LimitRange: namespace level governance. Two objects control how much a namespace can consume.

A ResourceQuota caps the total resources a namespace may request or consume:

This means all Pods in combined may not request more than 4 CPU cores or 8 GiB of memory. If a new Pod would exceed the quota, its creation is rejected.

A LimitRange sets default and maximum resource values per container in the namespace. This is useful when you want to ensure that every container has some requests/limits even if the developer didn't specify them:

LimitRange and ResourceQuota together let a platform team hand a namespace to an application team with guardrails: the app team can deploy freely within their allocation, but cannot accidentally consume the whole cluster.

Resource requests and limits: the scheduling contract.

Every container in a Pod can specify two numbers for CPU and memory: a request and a limit.

CPU is expressed in millicores: is a quarter of one CPU core. or is one full core. CPU is a compressible resource, you can throttle it without killing the process.

Memory is expressed in bytes with suffixes: Mi (mebibytes), Gi (gibibytes). Memory is incompressible, you cannot partially give it back. If a container needs more memory than its limit allows, the kernel's out of memory handler kills it and you see OOMKilled in.

Requests: the scheduler's currency. When the scheduler places a new Pod, it looks at the sum of all existing containers' resource requests on each node and compares against the node's allocatable capacity. A node with 4 allocatable CPU cores and 3 CPU cores already requested has 1 core of headroom. A Pod requesting 1.5 cores will not be placed there, it goes to another node, or it sits Pending if no node has headroom.

This is important: the scheduler does not look at actual usage. It looks at requested capacity. A node can be sitting at 10% actual CPU usage but be "full" in the scheduler's view if requests add up to its capacity. This is why setting accurate requests matters, if you request far more than you use, you waste scheduling headroom and your Pods will struggle to place on small clusters.

Limits: the runtime ceiling. After a Pod is placed and running, the container runtime enforces limits via Linux cgroups. CPU limits create a throttle, if a container tries to use more than its CPU limit, the kernel simply doesn't schedule those CPU cycles. The container is still running; it is just slower. Memory limits create a hard wall, if a container's memory usage crosses the limit, the kernel OOM kills the container immediately. The kubelet then restarts it, and you see OOMKilled in events.

The gap between request and limit is burst room. A container with and runs at a quarter core baseline but can burst to half a core when the node has spare capacity. This is the Burstable QoS class. We will go deeper into QoS classes and their eviction implications in Rung 8; for now, know that the gap exists and that you are trading predictability for efficiency.

Why setting these matters, three failure modes if you don't:
Noisy neighbor starvation. Without limits, a single misbehaving container can consume all CPU on a node and starve every other workload sharing that node. You get intermittent slowness across unrelated services with no obvious cause.
Unschedulable Pods. Without requests, the scheduler treats the Pod as needing zero resources and places it anywhere. At runtime, the container uses real resources that the scheduler didn't account for. The node can become overloaded without any Pod appearing "over quota." Conversely, if a ResourceQuota requires all Pods to have requests set, a Pod with no requests is rejected at admission.
Surprise OOMKills. Without memory limits, a container with a memory leak runs unchecked until the node itself runs out of memory. At that point the kubelet begins evicting Pods under pressure, typically the ones with the lowest QoS class first. Pods that set no requests or limits are BestEffort class and are the first to be evicted. Setting a reasonable memory limit means you get a targeted kill of the leaking container rather than an eviction cascade across everything on the node.

Limit equal to request: the hidden cost. A common mistake is setting request equal to limit, thinking this is "safe" or "predictable." It is predictable, it guarantees your container runs in the Guaranteed QoS class and is last to be evicted. But if your limit is set conservatively and your app occasionally spikes, you will hit CPU throttling or memory OOMKills even though the node has abundant spare capacity. The node could have given you the resources; the limit wouldn't let you take them. Setting limit somewhat above request (within reason) gives your app room to breathe.

The workflow (copy this).

This workflow deploys a simple application in its own namespace, reading config from a ConfigMap and a credential from a Secret, with resources set.

Step 1: Create the namespace.

Verify:

Step 2: Create the ConfigMap.

Verify:

Step 3: Create the Secret.

Verify, confirm it exists. Do not describe or the Secret in shared terminals.

Step 4: Deploy the application with env var injection (ConfigMap) and mounted file injection (Secret), and resources set.

Step 5: Verify the Pod is running and scheduled.

Look at the Events section. If the Pod is Pending, the scheduler may have rejected it due to insufficient resources, check the event message.

Step 6: Verify the env var is present inside the container.

Expected output: info

Step 7: Verify the mounted credential file is present.

You should see the plaintext credential. This is the moment to feel appropriately uncomfortable, the Secret is "secret" only in name unless you have hardened the cluster.

Step 8: Write the Secret protection note (see "Produce the artifact" below).

Step 9: Inspect resource allocation.

(Requires metrics server to be running.) Compare actual usage against your requests to calibrate whether your numbers are reasonable.

Produce the artifact.

A four file manifest set plus the Secret protection note.

namespace.yaml.

configmap.yaml.

secret.yaml.
Note: stringData lets you write plaintext and Kubernetes encodes it. Do not commit this file to git with real values. Use sealed secrets, SOPS, or a secrets injection pipeline.

deployment.yaml.

Secret protection note (write this in your team's runbook or README).

Pitfalls.

Pitfall 1: Treating Secrets as encrypted
The word "Secret" implies security. The default reality is base64 encoding. The tell: you run and see your plaintext password in under three seconds. Fix: internalize the distinction immediately. Audit your cluster's encryption at rest configuration ( or check your cloud provider's console). Until encryption is confirmed and RBAC is locked down, treat Kubernetes Secrets as mildly inconvenient plaintext.

Pitfall 2: Committing Secret YAML to git
You generate a Secret manifest, test it locally, and commit it with the rest of your infrastructure as code. Now your password is in the git history of every developer's laptop, your CI server's clone, and potentially a public repository. The tell: returns hits in Secret YAML. Fix: add patterns to, use stringData only for local dev with placeholder values, and use sealed secrets or SOPS to encrypt Secret manifests before they touch version control.

Pitfall 3: No resource requests, BestEffort and first to be evicted
A deployment with no resources block runs as BestEffort QoS. The tell: your Pod disappears under node pressure with reason Evicted and you can't figure out why it was "randomly" killed. Fix: always set requests (and limits) for every container. Use a LimitRange on the namespace to inject defaults for teams that forget. A request of even CPU and memory moves you out of BestEffort into Burstable and gives the scheduler accurate placement data.

Pitfall 4: Limit equals request with no headroom, causing spurious throttling
You read that Guaranteed QoS (request == limit) is the safest class and set them equal for all containers. Your app handles bursty traffic and starts showing high latency in metrics even though node CPU usage looks modest. The tell: shows your app near its request constantly, and shows throttled CPU in container stats. Fix: give your limit room above the request, a factor of two is a reasonable starting point for general purpose services. Tune based on observed peak usage from or your metrics system over time.

Pitfall 5: Living in the default namespace
Quick experiments land in default and never get moved. Over time, default becomes a grab bag of production ish workloads with no quota, loose RBAC, and name collisions. The tell: (no namespace flag) returns a mix of old experiments, staging services, and something that looks critical but has no owner. Fix: adopt a rule, named namespaces for everything that matters, default only for throwaway experiments that get deleted the same day. Add a LimitRange and ResourceQuota to default to make the cost of ignoring namespaces visible.

Pitfall 6: Expecting env var config to hot reload
You update a ConfigMap and wait for your app to pick up the new log level, it doesn't. You check the Pod, the container is still running with the old value. The tell: returns the old value even after the ConfigMap was updated. Fix: understand the model. Env vars are snapshotted at Pod start. To pick up a ConfigMap change via env var, the Pod must be restarted, trigger a rollout with. If you need live config updates without restarts, switch to mounted files and write application code that watches the file for changes.

Terms used.
Base64 (Secrets), The encoding Kubernetes Secrets use by default; it is reversible obfuscation, not encryption, so Secret data is readable by anyone with object or etcd access unless encryption at rest and tight access control are added.
BestEffort, The QoS class for Pods with no resource requests or limits; first to be evicted under node resource pressure.
Burstable, The QoS class for Pods that set requests below limits, allowing them to burst above their reservation while remaining more protected than BestEffort under pressure.
ConfigMap, An object holding non sensitive configuration as key value or file like data, injectable into containers as environment variables or mounted files.
Eviction, The act of terminating Pods to reclaim node resources under pressure; order is governed by QoS class, with BestEffort evicted first.
Guaranteed, The QoS class for Pods whose requests equal their limits for every container; the most protected from eviction.
Limit, The maximum resource a container may use; exceeding a CPU limit causes throttling and exceeding a memory limit causes an OOM kill.
Namespace, A logical partition of a cluster used to scope names, access control, and quotas across teams, environments, or applications.
OOMKilled, A container status indicating it exceeded its memory limit and was killed by the kernel's out of memory handler.
Pending, A Pod phase meaning it has been accepted but cannot yet be scheduled or started, commonly because no node satisfies its resource requests or affinity/taint constraints.
QoS class, The Quality of Service classification (Guaranteed, Burstable, BestEffort) derived from a Pod's requests and limits, determining eviction priority under resource pressure.
Request, The amount of a resource (CPU or memory) reserved for a container and used by the scheduler to decide placement; the basis for CPU relative autoscaling.
Resource quota, A namespace level limit on aggregate resource consumption or object counts.
Secret, An object for sensitive values, injectable as env vars or mounted files; base64 encoded not encrypted by default, requiring encryption at rest and tight access for real protection.

Going deeper.

Read:
The Kubernetes documentation on ConfigMaps covers the kubelet sync period and the TTL on the ConfigMap cache that governs how quickly mounted file updates are visible, the exact timing is implementation specific and worth verifying against your cluster version.
The Secrets documentation has a dedicated section on "encrypting Secret data at rest" describing the EncryptionConfiguration API server flag and KMS provider options. Read it before telling yourself you'll get to it later.
The LimitRange and ResourceQuota pages give the full list of resource types they govern, including object counts (number of Pods, Services, etc.) not just CPU/memory.

Practice:
Deploy two namespaces side by side, create a Service named backend in each, and verify that a Pod in can reach but not without explicit cross namespace routing. This makes namespace DNS scoping concrete.
Deliberately set a memory limit lower than your app's actual usage (e.g., for a JVM process). Watch the OOMKill happen, read the event output from, and learn to recognize OOMKilled in the container state section. Once you've seen it in controlled conditions, you'll diagnose it instantly in production.
Update a ConfigMap and observe: (a) the env var version, confirm the Pod does not pick up the change until restarted; (b) the mounted file version, wait for the kubelet sync and confirm the file content changes while the Pod stays running.

Bridge to Rung 6:
You now have a running app with config, credentials, namespacing, and resource bounds. The next question is: how does Kubernetes know whether that app is actually healthy and ready to serve traffic? Right now, if your app starts but hangs before it finishes initializing, traffic will be routed to it and requests will fail. If it enters a deadlock three hours into its run, it will keep receiving traffic forever. Rung 6 introduces the three health probes, liveness, readiness, and startup, and shows how readiness is wired directly into the Service endpoint list from Rung 4. The resource limits you set in this lesson become important context for startup probes, which protect slow booting containers from being prematurely killed by liveness checks before the app has had a chance to come up.


Part 10. Health Probes And Self Healing.

Lesson 6, Health Probes and Self Healing.
Self healing is only as smart as the cluster's definition of "healthy": probes are how you teach Kubernetes what healthy actually means for your app.

Tier: Intermediate Lesson handle: All three probe types added to a real app; deliberately break liveness to observe a restart loop, fail readiness to watch the Pod drop from Service endpoints without restarting, then fix both with a written explanation of each probe's job.

Intuition.

Imagine you run a food court with fifty counters, each staffed by one cashier. You want the food court to run itself, when something goes wrong, you don't want to babysit it. So you hire three kinds of staff to watch over the counters.

The first is a doctor doing pulse checks. Every thirty seconds she walks up to each counter, does a quick test, and if she finds no pulse, the cashier is completely unresponsive, frozen, eyes glazed, she calls the stretcher and gets a replacement. The stretcher comes, the cashier is taken out, a fresh one is brought in. The doctor does not come for slow cashiers or distracted cashiers. She comes only for ones that have genuinely stopped functioning: locked up, wedged in a loop, brain completely stalled. That is your liveness probe.

The second staff member manages the "Now Serving" signs at each counter. Every few seconds she checks whether a counter is ready to take customers. If a cashier is still counting their drawer, or waiting for the register to reboot, or swamped with a line ten deep, she flips the sign to "Closed." Customers get routed to other open counters. Critically, she does not fire the cashier or drag them out. She just closes the line until the cashier signals they are ready again, then the sign flips back to "Open." The cashier keeps their job; they just go off the rotation temporarily. That is your readiness probe.

The third is a manager standing at the door when a brand new cashier first arrives for their shift. That cashier might need twenty minutes to get their uniform on, learn the register, set up their float. The manager holds up a hand to the doctor: "Don't do pulse checks yet, this person is still getting ready." Once the cashier gives a thumbs up, the manager steps aside and both the doctor and the sign manager start their normal routines. That is your startup probe.

Without these three roles, the food court is flying blind. It can replace cashiers, but only when a node crashes, equivalent to the whole counter falling through the floor. It cannot distinguish a frozen cashier from a slow one. It cannot temporarily close a busy counter without firing the person. It cannot protect a new hire from being declared dead before they have even put on their apron. Probes are how you make those distinctions explicit, and the entire intelligence of Kubernetes self healing flows from getting them right.

What's actually happening.

The kubelet is the probe runner.

Probes are not run by some external monitoring system. The kubelet, the node agent that manages containers on each worker node, runs all three probe types directly against the containers it is responsible for. The probe results feed into two distinct decisions: whether to kill and restart the container (liveness), and whether to include this Pod in the endpoints list that backs its Services (readiness). These are two completely separate codepaths, which is why the failure behavior of liveness and readiness is so different.

Probe mechanisms.

Every probe type, liveness, readiness, and startup, supports three check mechanisms. You pick one per probe.

httpGet sends an HTTP GET request to a specified path and port on the container. Any response with a status code in the 200, 399 range counts as success. A 4xx, 5xx, connection refused, or timeout counts as failure. This is by far the most common mechanism for web applications. You specify path, port, and optionally httpHeaders.

tcpSocket opens a TCP connection to a specified port. If the connection is established successfully, the probe passes. If the port is not listening or the connection is refused, it fails. This is appropriate for protocols like databases, message brokers, or any service where you can assert "the port is open and accepting connections" as a meaningful health signal, but where parsing an HTTP response is not appropriate or possible.

exec runs an arbitrary command inside the container. An exit code of zero means success; any non zero exit code means failure. This is the escape hatch for applications that have no network interface at all, or for checks that require inspecting internal state that an HTTP endpoint does not expose. Be careful with exec probes, they spin up a new process inside the container on every check, which has non trivial overhead at high frequency.

Key parameters (the same set applies to all three probe types).
initialDelaySeconds: how long the kubelet waits after the container starts before running the first probe. For liveness and readiness, this used to be the only tool for handling slow boots. Now startup probes are the cleaner solution, but initialDelaySeconds still exists and still matters.
periodSeconds: how often the kubelet runs the probe. Default is 10 seconds.
timeoutSeconds: how long the kubelet waits for a response before counting the attempt as a failure. Default is 1 second. This default is dangerously short for any probe that does real work.
failureThreshold: how many consecutive failures before the probe is considered definitively failed and action is taken. Default is 3.
successThreshold: how many consecutive successes are required to flip a failed probe back to passing. For liveness and startup this must be 1 (it would not make sense otherwise). For readiness you can set it higher if you want to require that an app sustain health for multiple periods before re entering rotation.

These five parameters let you tune the speed versus stability tradeoff for each probe independently.

Liveness probe: the restart trigger.

When a liveness probe fails failureThreshold consecutive times, the kubelet kills the container and restarts it. This is identical to what happens when a container exits on its own, the kubelet applies the Pod's restartPolicy (which for a Deployment is always Always). The container gets a fresh start.

Liveness probes are for genuine wedge states: a deadlock in a goroutine, a thread pool that has filled and stopped draining, an infinite loop that is spinning but not making progress, an OOM situation that the runtime is handling internally by refusing to allocate but not crashing. In all these cases, the container is technically running but is no longer doing useful work and will not recover without a restart.

Liveness probes are explicitly not for slowness, high load, or dependency failures. If your app is slow because traffic spiked, killing and restarting it makes the situation worse, now you have a cold start app under load. If your database is down and your app correctly reports unhealthy because of it, having liveness kill and restart every replica in response will take down your entire fleet. Liveness must probe the app itself, not its dependencies.

What a good liveness endpoint does: checks that the application's internal event loop, request handling threads, or goroutines are alive and can respond. The check should be near zero cost and should not touch any external system. A handler that simply returns 200 from within your normal request path is often sufficient, because getting that response proves the runtime is running and the web framework is dispatching.

Readiness probe: the traffic gate.

When a readiness probe fails failureThreshold consecutive times, the kubelet signals the control plane that this Pod is not ready. The Endpoints controller (part of the controller manager) removes this Pod's IP from the Endpoints and EndpointSlice objects for every Service that selects this Pod. Traffic stops flowing to it. Critically, the container is not killed. It keeps running. If it later passes the readiness probe, the Pod's IP is added back to the endpoints and traffic resumes.

This is a fundamentally different contract from liveness. Readiness says: "This Pod exists, it's alive, but right now it cannot or should not take traffic." The right reasons for this are:
Warming up: the app is loading a cache on startup, and until that cache is warm, responses will be unacceptably slow.
Dependency unavailability: the app correctly refuses to serve when its database connection is unhealthy. Readiness failure routes traffic to other replicas that do have healthy connections, rather than letting every request hit a Pod that will immediately error.
Voluntary shedding: a graceful shutdown sequence can fail readiness first, draining in flight requests before the container exits, giving SIGTERM a clean slate. (This pairs with preStop hooks and terminationGracePeriodSeconds.)
Transient overload: an app that can detect it is backlogged or at queue capacity can fail readiness briefly while it drains, preventing new work from piling on.

The connection between readiness and Service endpoints is the conceptual heart of this entire lesson. The Service does not load balance across all Pods that match its selector. It load balances across all ready Pods that match its selector. If a Pod is running but failing readiness, it is invisible to the Service. This is the mechanism that makes rolling updates safe, new Pods must pass readiness before traffic shifts to them, and we will revisit that in rung 7.

Startup probe: the boot grace period.

Startup probes solve a problem that initialDelaySeconds only partially addresses. Consider an application with a variable boot time, it might take ten seconds, or it might take ninety seconds depending on database schema migration, cache warm up, or JVM class loading. With only initialDelaySeconds, you have to set the delay long enough for the worst case boot, which means fast booting instances also wait that long before receiving any traffic. Worse, if boot time exceeds initialDelaySeconds, liveness probes start firing while the app is still legitimately starting up, and can kill it before it ever becomes healthy.

The startup probe holds off both the liveness and readiness probes until it passes. While a startup probe is configured, neither liveness nor readiness is evaluated. Only after the startup probe succeeds does the kubelet start running liveness and readiness probes.

The startup probe has its own failureThreshold and periodSeconds. The effective maximum boot time you are granting is. A common pattern is to set and, which gives the app up to 300 seconds (five minutes) to finish booting. If boot is not complete within that window, the startup probe gives up, the container is killed, and the restart cycle begins. After successful startup, the startup probe stops running entirely, it is a one shot gate, not an ongoing check.

The startup probe typically hits the same endpoint as liveness, since "the app can respond to a health check" is a reasonable definition of "done booting." But it can also be a cheaper or different check if your app has a more explicit ready to start signal.

The startup probe gates liveness and readiness until boot completes; a liveness failure restarts the container and re triggers the startup gate.

The readiness to endpoints link in depth.

It is worth spelling out exactly what happens at the infrastructure level when a Pod's readiness state changes, because understanding this chain makes the behavior predictable rather than magical.

When the kubelet marks a Pod as not ready, the API server updates the Pod object's status. The Endpoints controller watches Pod objects and the Service objects whose selectors match them. When it sees a Pod's readiness change, it recomputes the Endpoints object for each matching Service, removing the Pod's IP from the ready addresses and adding it to notReadyAddresses. kube proxy on every node watches Endpoints objects and reprograms its routing rules (iptables or IPVS) to exclude the not ready Pod. From that point forward, no new requests are routed to that Pod by any Service mediated path.

This propagation is not instantaneous, it involves the kubelet, the API server, the Endpoints controller, and kube proxy, each running at their own sync frequencies. In a healthy cluster the propagation latency is typically under a second or two, but under heavy load it can be longer. This is why graceful shutdown sequences add a brief sleep or preStop hook before closing the server: there is a window between when a Pod starts shutting down and when all kube proxy instances have stopped routing traffic to it.

When the Pod's readiness probe starts passing again, the reverse happens: the Endpoints controller adds the Pod back to ready addresses, kube proxy updates routing rules, and traffic flows again.

Probing the right thing: shallow vs. deep checks.

A probe endpoint can be shallow or deep. A shallow check returns 200 if the HTTP server is up and the event loop is alive. A deep check queries a database, checks a cache connection, performs a sample computation, and returns 200 only if everything in the dependency chain is healthy.

The right depth depends on which probe you are designing:

Liveness should be shallow. It should verify that the application process is alive and responsive, nothing more. If you make liveness deep and your database goes down, every replica fails its liveness probe simultaneously, they all get restarted simultaneously, and you now have zero capacity. The database coming back up does not help if all your app instances are in the middle of a restart cycle with exponential backoff. Cascading liveness failure from a dependency outage is one of the most destructive failure modes in Kubernetes operations.

Readiness can be moderate. Checking that a database connection is healthy in the readiness probe is reasonable, if the app cannot reach the database, it cannot serve requests, so it should come out of rotation. But be thoughtful: if the database is completely down, all replicas will fail readiness at once, and all traffic to the Service will fail with "no endpoints" errors. That might be correct behavior, there is nothing to route to, but it is different from having some traffic succeed on replicas that might have a stale read replica available, for instance. The right answer depends on your app's actual behavior under dependency failure.

Startup can be the same as liveness. It just needs to know "is the app done booting." Use the same endpoint as liveness unless you have a specific boot complete signal.

Spectrums, not binaries.

Probe configuration exists on several spectrums and the right settings depend on your application's actual behavior.

Response time vs. detection speed: a very short timeoutSeconds catches a frozen app faster, but a legitimate slow response (a GC pause, a large request) can trigger a false failure. Set timeoutSeconds to be comfortably above your application's P99 response time for the health endpoint, with some headroom.

Recovery time vs. false positive rate: a low failureThreshold means the probe acts on fewer consecutive failures, catching problems faster but also reacting to transient blips. A high failureThreshold reduces noise but leaves a wedged app in rotation longer.

Traffic cutover speed: a low successThreshold on readiness means a Pod re enters rotation after just one passing check. A higher value requires sustained health before traffic returns. For readiness after a restart, requiring two or three consecutive successes can prevent a flapping Pod from bouncing in and out of the endpoint list.

The workflow (copy this).

Step 1: Add a health endpoint to your application.

Before writing probe YAML, your application needs to expose a health endpoint. For a simple HTTP service, add a route at (or, the name is arbitrary) that returns HTTP 200 with a minimal body. Keep it cheap: no database queries, no external calls. This is your liveness and startup target.

Optionally add a (or ) endpoint that can return 200 or 503 depending on whether the application is ready to serve. This can check a warmed cache flag, a database connection status, or whatever readiness means for your app.

Step 2: Write the probe configuration.

Add all three probe sections to the container spec in your Deployment:

The startup probe allows up to 300 seconds (30 no 10) for boot. Once it passes, liveness and readiness take over.

Step 3: Apply and observe normal behavior.

Once the Pods are Running and Ready, inspect their state:

Look at the Conditions section. You want to see:

means the readiness probe passed and this Pod is in the Service endpoints.

Also check that the Service endpoints include your Pod's IP:

You should see your Pod IPs listed.

Step 4: Sabotage liveness, observe the restart loop.

Make your endpoint return 500 (or simulate this by deploying a version with a deliberately broken health handler). Wait for the probe to fire.

Watch what happens:

After failureThreshold consecutive failures (3 no 15 seconds = 45 seconds with the config above), you will see the restart count climb:

If the container keeps failing its liveness probe immediately after restart, Kubernetes applies exponential backoff: 10 seconds, 20 seconds, 40 seconds, and so on up to a cap of 5 minutes. The status will show CrashLoopBackOff. The Pod is not being deleted and rescheduled, it is being restarted in place, on the same node.

Check the logs:

shows logs from the container that was just killed, not the current instance.

Restore the health endpoint. After successThreshold passing checks (1 by default), the liveness probe resets and restarts stop.

Step 5: Sabotage readiness, observe the endpoint drop.

Now make your endpoint return 503 while keeping returning 200. This simulates an app that is alive but not ready, perhaps waiting for a dependency.

Watch the Pod status:

You will see READY drop from to:

The Pod is still running, STATUS is Running, not CrashLoopBackOff, but READY is now. Now check the endpoints:

The Pod's IP is gone. The Service has no endpoints (or fewer endpoints if you have multiple replicas). Any request to the Service that would have landed on this Pod is now routed to other ready replicas, or returns a "connection refused" if this was the only replica.

Crucially, the restart count is still 0. Readiness failure does not restart the container.

Restore the readiness endpoint. After the probe passes, the Pod's IP returns to the endpoints list and traffic resumes.

Step 6: Write your explanation card.

After observing both failure modes, write down in plain language what each probe does in your specific app. This becomes your team's reference. A template is in the next section.

Produce the artifact.

Part A: The fully annotated probe spec.

Part B: The probe reference card.

Fill in this table for your app. One row per probe, completed with your app's specifics.

Part C: The sabotage log.

Document what you observed during steps 4 and 5:

Pitfalls.

Pitfall 1: Liveness probing a downstream dependency

The tell: your app's liveness endpoint queries a database or calls a downstream microservice. When that service goes down, all your replicas fail liveness simultaneously and enter restart loops. The downstream service may have had a transient blip, but by the time it recovers, all your app instances are mid restart with exponential backoff, producing several minutes of total outage from a ten second downstream hiccup.

Fix: liveness must only check the app's own process health, internal event loop, goroutine health, thread pool status. If it calls anything external, remove that call. Move dependency checks to readiness.

Pitfall 2: No readiness probe

The tell: you have no readiness probe configured (or you are relying only on liveness). During a rolling update, new Pods enter the Service endpoints as soon as they are Running, regardless of whether they have finished booting or warming up. Users hit Pods that are still loading their caches or establishing connection pools and get intermittent errors. Rollouts appear to succeed but requests fail.

Fix: always add a readiness probe to every Deployment that fronts traffic. If your app boots in under two seconds and has no dependencies to check, the liveness endpoint is sufficient as the readiness target too, but configure it explicitly.

Pitfall 3: Identical liveness and readiness endpoints, different intended semantics

The tell: both probes hit and that endpoint checks database connectivity. You intended readiness to gate on the database but liveness to only check the process. Because they share the same endpoint, a database outage now triggers both probes. The readiness failure correctly removes the Pod from endpoints, but the liveness failure then restarts it too, your now healthy but db disconnected Pod is constantly restarting.

Fix: use separate endpoints with different semantics, or use the same endpoint with a clear understanding that you are intentionally coupling liveness to the dependency (which is usually wrong).

Pitfall 4: timeoutSeconds shorter than your P99 health check response time

The tell: probes intermittently fail in production even though the app is healthy. shows probe failures with "context deadline exceeded" or "timeout." The restart count climbs slowly over days, or Pods flicker in and out of the endpoints list. Load testing never catches it because the health endpoint is fast under low load.

Fix: measure your health endpoint's response time under the load profile it will see in production. Under GC pressure or high CPU contention, even a trivial handler can take hundreds of milliseconds. Set timeoutSeconds to at least double your measured P99. The default of 1 second is almost always too short for any non trivial application under production load.

Pitfall 5: Using liveness to paper over a crash instead of fixing it

The tell: your app crashes when a certain condition is met, a nil pointer, an uncaught exception, a resource exhaustion. Rather than fixing the crash, someone adds a liveness probe configured to detect it and restart quickly. The app enters a restart loop and is "self healing," but it is also burning CPU on constant restarts, losing in flight requests on each crash, and producing a stream of alerts. The root cause is never addressed.

Fix: CrashLoopBackOff is a symptom, not a feature. Liveness probes are for wedge states where the container is running but frozen. For containers that crash on their own, the correct fix is to find and fix the bug. Restarting a crashing app is correct behavior for fault tolerance, but it does not substitute for diagnosis.

Pitfall 6: Forgetting the startup probe for slow booting applications

The tell: your application takes sixty seconds to boot (schema migrations, cache warm, JVM class loading). You set on liveness. One day a deploy takes ninety seconds and the kubelet kills the container at second sixty one, mid boot. You get a CrashLoopBackOff that is very hard to debug because the logs end abruptly. Alternatively, initialDelaySeconds is set to ninety seconds defensively, and fast boots waste a minute and a half before becoming ready.

Fix: use a startup probe with set to your worst case boot time. Remove the large initialDelaySeconds from liveness and readiness, or set it small (5, 10 seconds). The startup probe adapts to actual boot time dynamically; initialDelaySeconds is a fixed guess.

Terms used.
Probe, A configurable health check (liveness, readiness, or startup) performed by the kubelet via HTTP, TCP, or command execution on a schedule defined by periodSeconds, timeoutSeconds, failureThreshold, and successThreshold.
Liveness probe, A health check that, on repeated failure, causes the kubelet to restart a wedged container. Designed to detect deadlocks and frozen processes, not dependency outages.
Readiness probe, A health check that, on failure, removes a Pod from its Services' endpoint lists without restarting it, gating traffic until the Pod is ready to serve.
Startup probe, A health check that delays liveness and readiness probes until a slow booting application has finished initializing, preventing premature restarts during the boot window.
kubelet, The node agent that enacts desired state by talking to the container runtime, starting containers, and running probes. The kubelet is the direct executor of all three probe types.
httpGet, A probe mechanism that sends an HTTP GET request; a 2xx/3xx response is a pass, a 4xx/5xx or connection failure is a fail.
tcpSocket, A probe mechanism that opens a TCP connection to a port; a successful connection is a pass.
exec, A probe mechanism that runs a command inside the container; exit code 0 is a pass, any other exit code is a fail.
initialDelaySeconds, How long the kubelet waits after container start before running the first probe of a given type.
periodSeconds, How often the kubelet runs a probe; default 10 seconds.
timeoutSeconds, How long the kubelet waits for a probe response before counting the attempt as a failure; default 1 second.
failureThreshold, How many consecutive probe failures are required before the kubelet takes action (restart for liveness/startup, endpoint removal for readiness); default 3.
successThreshold, How many consecutive probe successes are required to reset a failed probe back to passing; default 1; must be 1 for liveness and startup.
CrashLoopBackOff, A Pod status indicating a container keeps crashing on start (or failing its liveness probe repeatedly), so the kubelet restarts it with increasing backoff delays.
Endpoints / EndpointSlices, The continuously updated list of healthy Pod addresses backing a Service, derived from the Service's label selector and gated by readiness. When readiness fails, the Pod IP is removed from this list.
Self healing, The cluster's automatic replacement or restart of failed Pods and rescheduling around dead nodes to maintain declared desired state; probes are what make self healing intelligent rather than just crash responsive.
Service, An object providing a stable virtual IP and DNS name in front of a set of Pods, tracking healthy (ready) backends by selector and load balancing across them.
kube proxy, The node component that programs Service routing so Service virtual IPs reach backing Pods; it watches Endpoints objects and updates routing rules when readiness changes.
preStop hook, A container lifecycle hook that runs before SIGTERM during termination, used to drain connections gracefully; pairs with readiness failure for zero downtime shutdown.
terminationGracePeriodSeconds, The window between SIGTERM and SIGKILL during Pod termination, allowing the app to drain in flight work.

Going deeper.

Read.

The Kubernetes documentation on "Configure Liveness, Readiness and Startup Probes" walks through the official field reference for all three probe types and is worth reading alongside this lesson to cross check parameter names and defaults. Search the official docs at kubernetes.io for "configure probes."

The documentation on "Pod Lifecycle" explains Pod phases, container states, and how readiness conditions compose into the Pod Ready condition, which is the thing rolling updates actually gate on.

Practice.
Try a tcpSocket probe on a database sidecar or a service that does not speak HTTP. Observe that reports the probe results the same way regardless of mechanism.
Try setting on your readiness probe, then trigger a brief readiness failure and restore health. Observe that the Pod takes three consecutive passing checks before re entering the endpoint list. Measure the time this adds to recovery. Decide whether the protection against flapping is worth it for your app.
Simulate a slow boot by adding a at the start of your entrypoint (in a test environment). Try the deployment with no startup probe and watch the liveness probe kill it mid boot. Then add the startup probe and watch it boot cleanly.
Read output carefully while probes are failing. Notice the Events section at the bottom shows the exact probe failure message and timestamp. This is your primary debugging surface for probe issues in production.

Bridge to rung 7.

Rung 7 covers rolling updates and rollbacks. The readiness probe is the linchpin of a safe rolling update: Kubernetes will not remove an old Pod or mark a new one as fully deployed until the new Pod's readiness probe passes. If your new version is broken and fails readiness, the rollout stalls, it does not proceed to replace more old Pods. This is why configuring readiness correctly is not just about individual Pod health; it is the mechanism that prevents a bad deploy from taking down your entire fleet in one shot. Everything you learned about readiness to endpoint linkage in this lesson is exactly what rung 7 relies on.


Part 11. Rolling Updates Rollbacks And Ingress.

Lesson 7, Rolling Updates, Rollbacks, and Ingress.
Deploying is the dangerous part: Deployments turn the most fragile moment in software operations into a gradual, reversible, readiness gated operation, and Ingress collapses a thicket of load balancers into one routing layer.

Tier: Advanced Lesson handle: A zero downtime rolling update with tuned maxSurge/maxUnavailable; a broken image deploy that stalls on readiness and rolls back cleanly; two Services routed behind one Ingress with host/path rules and TLS, with the Ingress controller confirmed present.

Intuition.

Picture a pit crew swapping tires on a race car, while the car is still moving.

That sounds impossible, but it is exactly the mental model for a rolling update. The car is your live service. The tires are your Pods. You never take all four tires off at once (Recreate strategy would do that, full stop, swap, restart). Instead you lift one corner, swap that tire, lower it, confirm it holds the car's weight and grips the track, then move to the next corner. The car slows slightly through the swap but never stops. Drivers never notice a full halt.

The critical piece is the "confirm it holds weight" step. In Kubernetes that is the readiness probe. Before an old Pod is pulled off the track, the new Pod must signal that it is ready to carry load. If the new tire is flat, if the new Pod fails its readiness check, the pit crew stops. They do not pull the remaining old tires. The car keeps running on three old tires and one new one, impaired but not wrecked, while the crew diagnoses the problem. That stall is a feature, not a bug.

maxSurge controls how many new tires the crew is allowed to bring to the pit lane simultaneously (extra Pods above the desired count). maxUnavailable controls how many corners they are allowed to have in the air at the same time (Pods that may be down). Push both high and the swap is fast but the car wobbles. Pull both low and the car is stable but the swap crawls.

Now extend the analogy: your race car is doing laps on a circuit with many turns (paths, ) and different pit teams for each section of the car (different Services). You want one pit wall radio frequency that dispatches all teams, that is Ingress. Instead of each team shouting on its own frequency, there is a single dispatcher who routes messages to the right crew based on what is being asked for. Ingress is that dispatcher: one entry point, one TLS handshake, many backends.

The catch: a radio dispatcher that has no one listening is silence. An Ingress object in the cluster with no Ingress controller running does absolutely nothing. It is a sign held up in an empty stadium.

What's actually happening.

The Deployment update lifecycle.

When you change the Pod template in a Deployment, a new image tag, a new environment variable, a new resource limit, the Deployment controller notices the template hash has changed. It does not patch the existing ReplicaSet. It creates a brand new ReplicaSet with the updated template, then conducts a handoff:
New ReplicaSet starts at zero replicas.
Controller scales the new RS up by some increment (governed by maxSurge).
As new Pods become Ready, controller scales the old RS down by a matching increment (governed by maxUnavailable).
Steps 2, 3 alternate until the new RS has all desired replicas and the old RS sits at zero.

The old ReplicaSet is not deleted. It is kept at zero replicas, holding its Pod template in its spec. That is your rollback target. By default Kubernetes retains ten revision snapshots this way (the revisionHistoryLimit field on the Deployment).

maxSurge and maxUnavailable.

Both fields accept either an absolute integer or a percentage of the desired replica count, and they work as a pair.

maxSurge is how many Pods above the desired count the controller is allowed to create at once. If your Deployment wants five replicas and maxSurge is 1, at most six Pods may exist during a rollout. If maxSurge is 2, at most seven. Higher surge means faster rollout but more temporary resource consumption.

maxUnavailable is how many Pods below the desired count are permitted to be not Ready at any moment. If your Deployment wants five replicas and maxUnavailable is 1, at least four Pods must be Ready throughout the rollout. If maxUnavailable is 0, all five must be Ready at all times, the safest setting, but only possible if maxSurge is at least 1 (otherwise the controller can never make progress).

A common production default is. This means: always scale up first, only scale down after confirming readiness, never sacrifice live capacity. It is conservative and correct for most stateless services.

A common speed oriented setting is (the Kubernetes default when you do not specify). It is faster but permits a capacity dip.

Setting both to zero is invalid, the controller rejects it because progress would be impossible.

Why readiness is the safety gate.

This is the direct payoff from Rung 6. A Pod does not count as Ready until its readiness probe passes. The Deployment controller uses Ready status, not mere existence, when it calculates whether it is safe to proceed with the next step of the rollout.

If you deploy a broken image, wrong binary, misconfigured environment, bad startup logic, the new Pods will start, fail their readiness probes, and sit in a non Ready state. The controller will refuse to scale down the old ReplicaSet further because maxUnavailable would be violated. The rollout stalls. Your old Pods keep serving. The service stays alive.

Without a readiness probe, Pods are treated as Ready the moment their main container starts running, which is seconds after the process launches, long before most applications are actually ready to handle requests. A rollout without probes is a rollout that does not check the tires; it will happily pull the old ones off while the new ones are flat.

Observability and control during a rollout.

streams live progress. It blocks until the rollout completes or fails, making it usable in CI pipelines as a gating step. You will see lines like "Waiting for deployment. rollout to finish: 2 out of 5 new replicas have been updated."

freezes the rollout mid flight, the old RS stops scaling down and the new RS stops scaling up. Useful when you want to do a partial canary check: pause after a few new Pods are running, examine metrics, then decide whether to proceed or abort.

releases the pause.

lists all retained revisions with their change cause annotation (set by or via the annotation). Each row is a revision number you can roll back to.

rolls back to the immediately previous revision. rolls back to a specific revision number. The undo is itself a new rollout, it scales up the old RS and scales down the current one through the same readiness gated process.

Recreate vs RollingUpdate.

kills all existing Pods before starting any new ones. This causes an intentional downtime window. It is appropriate for workloads where two versions cannot safely coexist, a database schema migration that is not backward compatible, a singleton process that must not have two instances running. For anything that tolerates brief extra load, RollingUpdate is almost always preferable.

Blue green and canary are deployment patterns, not Kubernetes strategy types. They are layered on top of the primitives: blue green by managing two Deployments and toggling a Service selector, canary by running a small second Deployment with a shared Service and watching metrics before scaling. These patterns exist outside the strategy field and are typically orchestrated by higher level tooling. They are worth knowing exist; they are out of the deep scope of this lesson.

The broken deploy scenario in detail.

Here is what the sequence looks like when you push a bad image:
You run.
A new ReplicaSet is created. The controller scales it up toward maxSurge.
New Pods start, their containers launch, the readiness probe fires, HTTP 500, or the TCP port never opens. Pods stay not Ready.
reports "Waiting for deployment. rollout to finish: 1 out of 5 new replicas have been updated", and stays there.
shows the new Pods in a Running state but with Ready.
Old Pods remain Ready and keep serving traffic.
You run.
The controller scales the old RS back up and scales down the stuck new RS.
completes as the old Pods take over and the broken RS hits zero.

Depending on your progressDeadlineSeconds (default ten minutes), Kubernetes will also automatically mark the Deployment as "failed" if the rollout makes no progress within that window, surfacing this in the Deployment's conditions. You can tune this deadline or monitor it in alerting.

A failing readiness probe stalls the rollout before old Pods are touched, so undo simply reverses the scale direction.

Ingress: why it exists.

Every Service of type LoadBalancer provisions a separate cloud load balancer. In most cloud environments, that means a separate external IP address, a separate DNS entry you manage, a separate TLS certificate you provision, and separate per hour billing for the load balancer resource. A cluster with twenty externally exposed Services has twenty load balancers. This is expensive, operationally messy, and ignores the fact that HTTP traffic has a rich semantic structure, host headers and paths, that can do the routing work without requiring twenty doors into your application.

Ingress folds all of that into a single external entry point. One load balancer, one IP, one TLS certificate, one DNS name (or a small set of names), and rules that dispatch incoming requests to different Services based on the Host header, the URL path, or both.

A simple path based rule: requests to go to the, requests to go to the. A simple host based rule: requests for app.example.com go to the, requests for admin.example.com go to the. These two can be combined.

TLS termination happens at the Ingress: the external HTTPS connection is decrypted there, and the request is forwarded to the backend Service over plain HTTP inside the cluster. The TLS certificate is stored as a Kubernetes Secret and referenced in the Ingress spec.

The inert Ingress gotcha.

An Ingress object is a declaration of intent, not a running process. The API server accepts it, stores it in etcd, and does nothing further with it unless an Ingress controller is running in the cluster and watching for Ingress objects.

An Ingress controller is a deployment (usually, though the exact shape varies) of a component, often NGINX based, Traefik based, HAProxy based, or a cloud native implementation like the AWS ALB controller or GKE's native controller, that watches Ingress objects and programs a real proxy to honor their rules. Without it, your Ingress object is a perfectly valid YAML document that has no effect on network traffic whatsoever. Traffic continues to hit nothing, or falls through to whatever your DNS pointed at before. No error is surfaced in the Ingress object itself.

The way you declare which controller should own an Ingress is via the ingressClassName field, which references an IngressClass object. Most controllers create an IngressClass on installation and you refer to it by name. If you omit the class, behavior depends on whether a default IngressClass is annotated in the cluster, a configuration detail you must verify for your specific environment.

This means the setup order matters: install the controller first, confirm it is running and its IngressClass is registered, then create Ingress objects that reference it.

Gateway API.

Gateway API is the evolving, role oriented successor to Ingress. Where Ingress flattens all routing configuration into a single object owned by any operator, Gateway API splits responsibility across several resource types, GatewayClass, Gateway, HTTPRoute, and others, each scoped to a different role: infrastructure provider, cluster operator, application developer. This makes it a better fit for multi team clusters where different groups own different concerns.

Gateway API has reached a stable release for its core resources, though the breadth of implementation varies by provider. If you are starting a new cluster deployment today, it is worth checking the current maturity of your preferred controller's Gateway API support alongside its Ingress support. For most production clusters currently in operation, Ingress remains the dominant pattern and is what this lesson teaches in depth. Treat Gateway API as the direction the ecosystem is heading.

The workflow (copy this).

Phase 1: Tune the rollout strategy.

Step 1. Add or verify the strategy block in your Deployment manifest. For a typical stateless service:

Step 2. Confirm your Deployment has both a readiness probe and a liveness probe on its main container. Without a readiness probe, the rollout has no safety gate. Refer to Rung 6 for probe configuration detail.

Step 3. Apply the manifest:

Step 4. Verify the strategy is in effect:

Phase 2: Perform a clean rolling update.

Step 5. Update the image to a new (good) version:

Or edit and re apply the manifest with the new tag.

Step 6. Watch the rollout:

This command exits 0 on success, non zero on failure, making it directly usable in a CI gate.

Step 7. Confirm Pod states during and after:

Step 8. Inspect revision history:

Phase 3: Simulate a broken deploy and recover.

Step 9. Update the image to a tag that does not exist or produces a failing readiness probe:

Step 10. Observe the stall:

Step 11. Roll back:

Step 12. Confirm recovery:

Step 13. To roll back to a specific revision:

Phase 4: Install and confirm an Ingress controller.

Step 14. This step is environment specific. For a local cluster (kind/minikube), a common option is the NGINX ingress controller. Follow the current installation guide for your chosen controller, do not skip this step and assume a controller is present.

Step 15. Confirm the controller is running:

Step 16. Confirm the IngressClass is registered:

Note the name in the NAME column, you will use it in your Ingress manifest.

Phase 5: Create an Ingress routing two Services.

Step 17. Ensure both backend Services  are deployed and their Pods are Ready.

Step 18. Create a TLS Secret for your hostname (for local testing, a self signed cert is sufficient):

Step 19. Apply your Ingress manifest (see artifact section below).

Step 20. Confirm the Ingress received an address:

An empty ADDRESS means the controller has not picked up the Ingress, recheck controller status and ingressClassName.

Step 21. Test routing with and, responses should come from the respective backend services.

Produce the artifact.

Deployment strategy block with probes (embed in your Deployment spec).

Ingress manifest routing two Services with TLS.

Rollout/rollback runbook checklist.

Pitfalls.

Pitfall 1: Rolling update with no readiness probe
The tell: you push a broken image and completes successfully. Pods are "Ready" because Kubernetes has no probe to fail, it assumed Ready on container start. Traffic immediately routes to broken Pods. Users see errors.
Fix: always configure a readiness probe that hits an endpoint your application can only serve when it is genuinely ready to handle requests. The probe should fail during startup, fail if a critical dependency is down, and pass only in steady state healthy operation.

Pitfall 2: maxUnavailable too high relative to replica count
The tell: during a rollout, shows more Pods not Ready than you intended, and your service's error rate spikes or requests start timing out. You set on a 4 replica Deployment, which permits 2 Pods to be down simultaneously, a 50% capacity reduction that your traffic volume could not absorb.
Fix: for production services under real load, start with and. Only raise maxUnavailable after you have measured headroom in your capacity, your remaining Pods must be able to serve the load that the transitioning Pods were carrying.

Pitfall 3: Ingress with no controller (the silent no op)
The tell: you apply an Ingress manifest, shows it as accepted, but the ADDRESS column is empty, and curl to your expected hostname returns nothing or hits something unexpected. No error surfaces in the Ingress object itself.
Fix: before creating any Ingress, run and. Confirm the controller is running and the class is registered. The Ingress object is inert until a controller reads it and programs a real proxy.

Pitfall 4: TLS Secret missing or in the wrong namespace
The tell: the Ingress controller logs show errors like "secret not found" or "failed to fetch certificate," and HTTPS connections fail or fall back to a default certificate that does not match your hostname. The Ingress object itself may show no error in.
Fix: the TLS Secret must exist in the same namespace as the Ingress object. Create it before or alongside the Ingress. Confirm the secretName in the Ingress tls block exactly matches the Secret's metadata.name. If you use cert manager or a similar operator, confirm its certificate resource has completed issuance before applying the Ingress.

Pitfall 5: Assuming rollback restores data or external state
The tell: you roll back after a deploy that included a database migration. The application is back to the old version, but the old code is now trying to read from a schema that the migration already altered. You get runtime errors or data corruption.
Fix: restores the Deployment spec, the Pod template, the image, the environment variables. It does not touch anything outside the cluster's compute layer: not your database, not your message queue, not any external state. Data migration rollback is a separate application level concern that must be planned before deploying. Forward only migrations with backward compatible schema changes are the standard solution.

Pitfall 6: ingressClassName mismatch
The tell: the controller is running, the IngressClass is registered, you created the Ingress, but the ADDRESS column stays empty and the controller logs show no activity for your Ingress. Your Ingress silently belongs to no controller.
Fix: run and note the exact string in the NAME column. Your Ingress spec's ingressClassName field must match that string character for character. Also check whether the IngressClass is annotated as the cluster default, if it is, omitting the field is fine, but if it is not the default, you must specify the name explicitly.

Terms used.
Deployment, The controller that owns the Pod template and manages rolling updates and rollbacks by creating and scaling ReplicaSets.
ReplicaSet, The controller that maintains a desired number of Pod replicas; the Deployment creates one per revision and keeps old ones at zero for rollback.
Rolling update, A Deployment update strategy that gradually replaces old Pods with new ones, gated by readiness so a broken version stalls rather than causing an outage.
maxSurge / maxUnavailable, Rolling update tuning fields controlling how many extra Pods may exist and how many may be unavailable during a Deployment update, trading rollout speed against capacity.
Readiness probe, A health check that, on failure, removes a Pod from its Services' endpoints without restarting it; the readiness gate is what makes a rolling update safe.
Rollback (rollout undo), Reverting a Deployment to a previous revision from its stored history with a single command when a deploy goes wrong.
Ingress, An object declaring host and path based HTTP routing and TLS termination across multiple Services; it is inert without an Ingress controller running to enact it.
Ingress controller, The running component that reads Ingress objects and actually routes external HTTP traffic; examples include NGINX based and cloud native implementations.
TLS termination, Decrypting HTTPS traffic at the Ingress so backend Services receive plain HTTP, configured via the Ingress and a TLS Secret.
Gateway API, The evolving, role oriented successor to Ingress for configuring HTTP and other traffic routing; maturity and features should be checked against current docs.
Service, An object providing a stable virtual IP and DNS name in front of a set of Pods, tracking healthy backends by selector and load balancing across them.
Label / Selector, Key value tags on objects (labels) and the queries that match them (selectors); the mechanism by which controllers and Services find the Pods they manage.
Manifest, A YAML file declaring a Kubernetes object's desired state, submitted via.
kubectl, The command line tool for talking to the cluster's API server to apply manifests and inspect or manipulate objects.
Secret, An object for sensitive values, injectable as env vars or mounted files; used here for TLS certificate data referenced by the Ingress.
Namespace, A logical partition of a cluster; TLS Secrets must reside in the same namespace as the Ingress that references them.

Going deeper.

Read:
The Kubernetes documentation on Deployments covers the full strategy spec, progressDeadlineSeconds, minReadySeconds, and the Deployment conditions that surface rollout failures, these are worth reading in full once you are comfortable with the basics in this lesson.
The Ingress documentation covers all path types (Exact, Prefix, ImplementationSpecific) and the IngressClass defaulting mechanism in detail.
The Gateway API documentation at gateway api.sigs.k8s.io describes current resource maturity and which controllers have conformant implementations, read this before starting a new cluster deployment rather than defaulting to Ingress.

Practice:
Deploy a five replica service, pause the rollout after one new Pod appears, inspect metrics manually, then resume. Get comfortable with pause/resume as an explicit canary checkpoint.
Set and deliberately stall a rollout to see the Deployment condition flip to ProgressDeadlineExceeded. Wire an alert to this condition in your mind.
Install an Ingress controller in a local cluster (kind or minikube both have documented setups), route two services, confirm TLS termination with a self signed certificate, then break the ingressClassName intentionally and observe the silence.

Bridge to Rung 8, Scaling, Scheduling, and Resource Governance:
This lesson treated replica count as a fixed number you set manually. Rung 8 introduces the HorizontalPodAutoscaler, which adjusts that count automatically in response to metrics, CPU utilization, request rate, custom signals from your monitoring stack. The rolling update mechanics you learned here continue to apply when HPA changes replica counts, so the readiness gating and surge/unavailable controls remain relevant. Rung 8 also goes deeper into how the scheduler decides which node a Pod lands on, requests, taints, affinity, and anti affinity, and how QoS class determines which Pods get evicted first when a node runs low on memory. Those mechanisms interact with Ingress routing indirectly: if your Pods are scheduled poorly (all on one node, no zone spread) then your Ingress is routing to a fragile backend regardless of how clean your update strategy is.


Part 12. Scaling Scheduling And Resource Governance.

L08, Scaling, Scheduling, and Resource Governance.
Capacity should track demand automatically, and Pods should land where they belong, both are governed, not magic.

Tier: Advanced Lesson handle: A CPU driven HorizontalPodAutoscaler scaling a load tested app out and back; a taint/toleration or anti affinity rule controlling placement; and an intentionally unschedulable Pod diagnosed as Pending from events.

Intuition.

Picture two problems that every operations team faces once a system is live: too many requests hitting too few Pods, and Pods landing on the wrong machines.

For the first problem, think of cruise control. You set a target speed, say, 65 mph, and the car adjusts throttle constantly to hold it. Uphill it adds power; downhill it backs off. You never manually shift gears. The HorizontalPodAutoscaler works the same way. You declare a target, "keep average CPU utilization across all replicas at 60%", and a control loop watches the metric, then adjusts the replica count up or down to chase that target. More load rolls in, more Pods appear. Load drains away, Pods are gracefully terminated. You set the intention, the system does the throttle work.

The analogy has one important wrinkle: cruise control only works if the car knows what speed it is actually going. A faulty speedometer breaks the loop immediately. In Kubernetes, the "speedometer" is the resource request you set on each container. CPU utilization percentages are computed relative to the request. If you forget to set a request, or set it wildly wrong, the autoscaler gets garbage data and makes garbage decisions. The speedometer has to be calibrated first.

For the second problem, think of a restaurant host seating parties. Every table has a fixed capacity. If your party is six, the host will not seat you at a four top, that is the requests filter. Some sections of the restaurant are reserved for large parties, or for guests who have a reservation for that section, that is what taints and tolerations do; a taint on a node says "this section is reserved, you need a matching reservation (toleration) to sit here." And sometimes a group of friends wants to be seated at adjacent tables, or a couple explicitly asks to be far from the loud bar, that is affinity and anti affinity. The host's algorithm is: first eliminate every table that physically cannot fit you or that you are not allowed into, then score the remaining tables by preference. The Kubernetes scheduler runs exactly this two phase loop.

Hold both pictures together, cruise control for count, a host's seating logic for placement, and this rung becomes a set of levers you can reason about rather than magic knobs you fiddle with until things work.

What's actually happening.

The HorizontalPodAutoscaler control loop.

The HPA is a Kubernetes controller, just like the Deployment controller you met in Rung 3. It runs on the control plane, and every sync cycle (roughly every fifteen seconds by default) it:
Fetches the current metric value from a metrics source.
Computes the desired replica count.
Clamps that number to the minReplicas / maxReplicas range you configured.
Writes the new replica count back to the target workload (typically a Deployment).

That last step triggers the Deployment controller, which adjusts the ReplicaSet, which creates or deletes Pods. The HPA does not touch Pods directly, it sets the replica field and lets the existing machinery handle the rest.

The formula looks simple but it hides important behaviour. If current CPU utilization is 80% and your target is 40%, the desired replicas double. If utilization is 20% and target is 40%, the desired replicas halve. The word "ceil" matters: the HPA always rounds up when scaling out, to avoid leaving the system under provisioned by rounding errors.

Stabilization windows exist to prevent thrashing. The HPA does not immediately scale down the moment utilization drops, by default it waits several minutes of sustained low utilization before removing replicas. The scale up direction is more aggressive because an overloaded system is more dangerous than a slightly over provisioned one. You can tune these windows with behavior fields in the HPA spec, but the defaults are conservative on purpose.

The CPU% calculation depends entirely on requests.

This is the single most important mechanical detail in the entire lesson. When the metrics server reports CPU usage for a Pod, it reports an absolute number in millicores, the kernel actually measures CPU time consumed. The HPA then converts that to a percentage. If you set a request of 200m (200 millicores) and the container is using 100m, the HPA sees 50%. If you set no request, the denominator is undefined and the HPA cannot compute the percentage at all, it will simply refuse to scale based on CPU.

Set the request too low, say 10m on a container that idles at 80m, and the HPA sees 800% utilization constantly and will immediately peg replicas at maxReplicas. Set it too high, 2000m on a container that peaks at 200m, and the HPA will see 10% even under heavy load and never scale out. Getting requests right is not optional; it is the calibration step that makes everything else work.

What the metrics source has to be.

The HPA requires a metrics pipeline. For CPU and memory, the standard component is metrics server, a lightweight aggregator that scrapes the kubelet on every node and exposes those numbers via the Metrics API. Without metrics server installed and healthy, returns nothing and HPA stays frozen at whatever replica count it last set.

For scaling on application level metrics (request queue depth, active connections, message backlog), you need a custom metrics adapter that bridges your monitoring system to the Kubernetes Custom Metrics API. The HPA can target custom or external metrics just as naturally as CPU, you name the metric, set the target value, and the same formula applies, but the adapter must be present and serving that metric name.

The practical check before setting up an HPA. If it errors, your metrics pipeline is not ready yet.

Pod autoscaling vs. cluster autoscaling, two different levers.

The HPA adjusts replica counts: it adds or removes Pods from your workload. This is useful only if there are nodes available to schedule those Pods. If all nodes are already packed, new Pods will sit in Pending indefinitely.

The Cluster Autoscaler (CA) operates at a different level: it adds or removes entire nodes from the cluster. It watches for Pods that have been Pending for longer than a threshold because no existing node can fit them, then asks the underlying cloud provider to provision a new node. Conversely, when a node runs mostly empty for a sustained period and its Pods could be moved to other nodes, the CA drains and deletes it.

The two components cooperate naturally. HPA notices increased load and adds replicas. Those new Pods go Pending because the cluster is full. CA sees the Pending Pods and provisions a new node. The Pods schedule. Load later drops, HPA removes replicas, the node empties, CA removes it. This is the complete elastic scaling loop.

A third component worth naming is the VerticalPodAutoscaler (VPA). Where HPA scales out (more replicas), VPA scales up (bigger requests/limits on existing Pods). VPA is out of scope for this lesson, but it is worth knowing it exists: VPA and HPA targeting the same metric on the same Deployment can conflict, so they are typically kept separate.

The scheduler: filtering then scoring.

Every time a new Pod is created, by a Deployment, by the HPA, manually, the scheduler assigns it to a node. The process has two phases:

Filter phase (also called predicates): The scheduler eliminates every node that cannot satisfy the Pod's hard requirements. The most fundamental filter is resource fit: a node is eliminated if its allocatable capacity minus already reserved requests cannot accommodate the new Pod's requests. Other filters check taints, affinity required rules, Pod topology constraints, and more. After filtering, the scheduler has a set of feasible nodes. If that set is empty, the Pod goes Pending.

Score phase (also called priorities): The scheduler ranks the feasible nodes. Several scoring functions run in parallel: spreading Pods across nodes and zones, balancing resource utilization, preferring nodes that already have the required image cached, and satisfying soft affinity preferences. The highest scoring node wins. The scheduler writes the node name into the Pod's nodeName field, and the kubelet on that node picks it up and starts running it.

The key insight is that the scheduler only knows about requests, not about actual runtime CPU usage. A node with 4 CPU of allocatable capacity but 3.9 CPU already reserved by other Pods' requests will fail the filter for any Pod requesting more than 0.1 CPU, even if those Pods are all idle at the moment. This is intentional: the scheduler is making a reservation based guarantee, not a best effort guess.

The scheduler eliminates infeasible nodes in the filter phase, then ranks survivors in the score phase, a Pending Pod means every node was eliminated.

Taints and tolerations.

A taint is a label like annotation applied to a node that says: "repel Pods that don't specifically ask for this." Common uses are GPU nodes (you don't want every random Pod landing on an expensive GPU machine), nodes dedicated to a specific team, or nodes that are being prepared for maintenance.

A taint has three parts: a key, an optional value, and an effect. The two effects you will encounter most are:
NoSchedule: new Pods without a matching toleration will not be scheduled here, but Pods already running are unaffected.
NoExecute: new Pods cannot schedule here, and existing Pods without a toleration will be evicted.

A toleration is a field in the Pod spec that says "I accept the consequences of this taint; place me here anyway." The toleration must match the taint's key, value (if specified), and effect. Tolerating a taint does not force a Pod onto that node, it just removes the barrier. You typically pair a toleration with a nodeSelector or nodeAffinity to both remove the barrier and actively target the node.

The mental model: a taint is a "members only" sign. A toleration is the membership card. Holding the card allows entry but doesn't teleport you there.

Affinity and anti affinity.

Taints and tolerations are binary: in or out. Affinity rules are richer: they let you express preferences and requirements based on arbitrary node labels or the labels of other Pods already running in the cluster.

nodeAffinity replaces and extends the older nodeSelector. It lets you write rules like "this Pod must run on a node with label " (required, hard constraint) or "this Pod prefers nodes with label " (preferred, soft constraint that adds to the score but does not eliminate nodes). Required rules use, which is verbose but accurate: the rule is enforced at scheduling time, but if a node's labels later change, the running Pod is not evicted.

podAffinity and podAntiAffinity target the co location of Pods rather than node labels. Anti affinity is the more common of the two. The canonical use case: you have three replicas of a web server and you want them on three different nodes so a single node failure does not take down the whole service. You write a podAntiAffinity rule that says "do not schedule me on any node that already runs a Pod with label." Preferred anti affinity is a soft version: "try to spread me out, but don't block scheduling if you can't." Required anti affinity is strong: if only one node is available and your other replicas are already on it, a new replica goes Pending.

Topology spread constraints are a more modern and ergonomic way to express spread requirements across zones, nodes, or other topology domains. They let you specify a maximum skew, the allowed imbalance in Pod count across topology buckets, and they handle the arithmetic for you rather than requiring you to write per Pod anti affinity rules. They are worth knowing about as the preferred approach for spreading in current clusters.

QoS classes and eviction order.

Every Pod in the cluster falls into one of three Quality of Service classes, determined entirely by the requests and limits its containers declare. You do not set QoS directly, it is derived.

Guaranteed: Every container in the Pod sets both a CPU request and a memory request, and the limits are identical to the requests. This is the most protected class. Under node memory pressure, Guaranteed Pods are the last to be evicted. The kernel's OOM killer also prefers other processes first.

Burstable: At least one container sets a request, but either the limits differ from the requests or not all containers have both set. These Pods can use more resource than they reserved when the node is quiet, but they are candidates for eviction after BestEffort Pods when pressure builds.

BestEffort: No container in the Pod sets any requests or limits. The Pod takes whatever is left over. Under pressure, these are evicted first, often immediately, with no grace period for the kernel's OOM killer.

The practical consequence: if you deploy an application with no resource requests or limits because "it just works in dev," you have implicitly told Kubernetes "evict this first under any stress." In a production cluster, BestEffort Pods on a node under memory pressure are gone quickly, often before the application has any chance to handle in flight requests. Every production workload should set requests at minimum.

Eviction by the kubelet is different from OOM killing by the kernel. The kubelet monitors node conditions, memory pressure, disk pressure, PID pressure, and when a threshold is crossed it begins an orderly eviction process: first BestEffort, then Burstable (starting with those furthest over their requests), then Guaranteed. Evicted Pods show the Evicted phase and, if managed by a Deployment, are recreated elsewhere by the ReplicaSet controller. BestEffort Pods managed by nothing are simply gone.

Diagnosing Pending Pods.

A Pod stuck in Pending means the scheduler could not find a suitable node. The events attached to the Pod tell you exactly why. The workflow is always:

Scroll to the Events section at the bottom. The scheduler emits a FailedScheduling event with a message explaining the failure. Common messages and their causes:
"0/3 nodes are available: 3 Insufficient cpu", Every node's allocatable CPU minus existing requests cannot fit this Pod's request. Either the request is too large, the cluster is fully packed, or the cluster autoscaler has not provisioned a new node yet.
"0/3 nodes are available: 3 node(s) had untolerated taint", The Pod lacks a toleration for a taint on every node. Either add a toleration or target a different node pool.
"0/3 nodes are available: 3 node(s) didn't match pod affinity/anti affinity rules", A required affinity or anti affinity rule cannot be satisfied with the current set of nodes. Either relax the rule to preferred, or ensure nodes with the required labels exist.
"0/3 nodes are available: 3 Insufficient memory", Same as CPU but for memory requests.
"exceeded quota", A ResourceQuota on the namespace limits aggregate resource consumption and this Pod would exceed it.

Reading the scheduler message is almost always sufficient to diagnose a Pending Pod within thirty seconds. The mistake is guessing, changing replicas, redeploying images, deleting the Pod, without reading the event first.

The workflow (copy this).

This workflow walks from setting up autoscaling through placement rules to diagnosing a deliberately broken Pod.

Step 1: Set accurate resource requests on your Deployment.
Before touching HPA, open your Deployment manifest and add resources.requests.cpu and resources.requests.memory to every container. Start with conservative estimates based on observed idle usage plus a headroom factor. Requests that are too tight will cause the HPA to over scale; requests that are too large will waste capacity and may prevent scheduling.

Step 2: Verify the metrics pipeline is running.

If this returns real numbers, metrics server is healthy. If it errors, install or fix metrics server before proceeding, HPA will not function without it.

Step 3: Apply an HPA targeting CPU.
Create an HPA object that references your Deployment, sets a target CPU utilization percentage, and constrains replicas within a min/max range. Apply it with.

Step 4: Generate load and watch the HPA respond.
Run a load generating tool against your service, a simple loop of HTTP requests works. In a separate terminal:

Watch the TARGETS column climb toward your target percentage. When it crosses the target, the REPLICAS column increments. Stop the load and watch replicas fall back after the stabilization window drains (this takes a few minutes by default, the HPA is intentionally conservative on scale down).

Step 5: Apply a taint to a node and add a toleration to your Deployment.
Pick a node:

Without a matching toleration, new Pods from your Deployment will not schedule on that node. Confirm by scaling up and checking where Pods land. Then add the toleration to your Pod spec:

New Pods can now land on the tainted node. Remove the taint after the exercise:

Step 6: Add a pod anti affinity rule to spread replicas across nodes.
Add the following to your Deployment's Pod template spec:

Scale up and verify that Pods spread across distinct nodes with.

Step 7: Craft an unschedulable Pod and diagnose it.
Write a Pod manifest with a resource request that exceeds any single node's available capacity, for example, (100 full CPU cores). Apply it:

Within seconds it will be Pending. Run:

Read the Events section. Observe the FailedScheduling message. This is the diagnostic skill that saves you under incident pressure.

Produce the artifact.

Three manifests and a diagnostic checklist.

Manifest 1: Deployment with requests set.

Manifest 2: HorizontalPodAutoscaler.

Manifest 3: Intentionally unschedulable Pod (for diagnostic practice).

Pending Pod diagnostic checklist.

Pitfalls.

Pitfall 1: HPA with no requests set
The tell: shows TARGETS as. The HPA is trying to compute CPU utilization but cannot because the denominator (the request) is undefined. Pods may scale to maxReplicas immediately once a request is added, or stay at minReplicas forever.
Fix: Add a resources.requests.cpu value to every container in the Deployment's Pod template. Re check to confirm metrics are flowing. The HPA will begin computing real utilization within one or two sync cycles.

Pitfall 2: No metrics source installed
The tell: returns an error like "metrics not available yet" or a connection refused message. shows the HPA unable to fetch metrics, and the replica count never moves.
Fix: Install metrics server (or your cluster's equivalent) and confirm it is healthy with. For custom metrics, confirm the adapter Deployment is running and the metric name is registered in the Custom Metrics API.

Pitfall 3: HPA fighting a manually set replica count
The tell: You run and moments later HPA resets it back to 2 (or whatever the HPA computed). Operators are confused because their manual scale keeps being undone.
Fix: Do not manually set spec.replicas on a Deployment managed by an HPA. The HPA owns that field. If you need to temporarily freeze the count, pause the HPA or set minReplicas equal to maxReplicas. For permanent changes to the floor/ceiling, edit the HPA spec, not the Deployment.

Pitfall 4: Everything deployed as BestEffort, then mass evicted
The tell: Under a traffic spike, dozens of Pods disappear from nodes simultaneously. shows many in Evicted state. The cluster is not failing, it is doing exactly what you asked: BestEffort Pods are first in line when nodes face memory pressure.
Fix: Set requests and limits on every production workload. Even a rough estimate, 100m CPU, 128Mi memory, promotes the Pod to Burstable and places it behind Guaranteed Pods in the eviction queue. Reserve BestEffort for genuinely throwaway batch work you do not care about losing.

Pitfall 5: Over constraining affinity into permanent unschedulability
The tell: A Deployment's Pods are perpetually Pending with "didn't match pod affinity/anti affinity rules" even though there are nodes with available capacity. The events confirm required affinity is unsatisfiable, for example, requiring a zone label that no node carries.
Fix: Audit your required affinity rules. If the constraint is a soft preference rather than a hard operational requirement, switch from to. Confirm that nodes actually carry the labels your rules reference with.

Pitfall 6: HPA scales out but Pods stay Pending because no new nodes arrive
The tell: shows a high replica count, but many of those replicas are Pending. shows Insufficient cpu. The cluster autoscaler is either not installed, misconfigured, or the node pool has reached its maximum size limit.
Fix: Confirm the cluster autoscaler is running and check its logs for messages about hitting node pool maximums or cloud provider quota limits. Increase the node pool maximum if appropriate. If the cluster autoscaler is absent entirely, the HPA is adding Pods that can never run, add nodes manually or install the autoscaler.

Pitfall 7: Required anti affinity that cannot be satisfied at scale
The tell: You use pod anti affinity to spread Pods across nodes. Everything works fine with two replicas. When the HPA scales to four replicas and your cluster has three nodes, the fourth replica goes Pending because all nodes already have one replica and the required rule forbids co location.
Fix: Unless you have a hard operational requirement (genuine active active across failure domains), use preferred anti affinity. Required anti affinity caps your maximum schedulable replicas at the number of distinct topology buckets, if your cluster has three nodes, your Deployment can never exceed three replicas with a required hostname anti affinity. Use topology spread constraints with only when you genuinely cannot tolerate co location.

Terms used.
HorizontalPodAutoscaler (HPA): A controller that adjusts a workload's replica count up or down based on a metric such as CPU utilization, requiring a metrics source and accurate resource requests.
Metrics server: A component that collects resource usage metrics from kubelets; required for CPU/memory based HPA and.
Request: The amount of CPU or memory reserved for a container, used by the scheduler for placement and by the HPA as the denominator when computing CPU utilization percentage.
Limit: The maximum resource a container may use; exceeding a CPU limit causes throttling, exceeding a memory limit triggers an OOM kill.
Cluster autoscaler: A component that adds or removes whole nodes when Pods cannot be scheduled for lack of capacity or when nodes sit underused; distinct from HPA which changes replica counts.
VerticalPodAutoscaler (VPA): A component that recommends or adjusts a Pod's resource requests and limits over time; named as a sibling to HPA, not covered in depth here.
Scheduler: The control plane component that assigns each new Pod to a node by filtering on resource requests and constraints (taints, affinity) then scoring candidates.
Taint / Toleration: A node taint repels Pods that lack a matching toleration, used to reserve nodes (e.g. GPU or dedicated pools); effects include NoSchedule and NoExecute.
Affinity / Anti affinity: Scheduling rules that attract Pods toward or repel them from certain nodes or other Pods, expressed as required (hard) or preferred (soft) constraints; used to co locate or spread replicas across nodes and zones.
QoS class: The Quality of Service classification (Guaranteed, Burstable, BestEffort) derived from a Pod's requests and limits, determining eviction priority under resource pressure.
Guaranteed: The QoS class for Pods whose requests equal their limits for every container; the most protected from eviction.
Burstable: The QoS class for Pods that set requests below limits, allowing them to burst above their reservation while remaining more protected than BestEffort under pressure.
BestEffort: The QoS class for Pods with no resource requests or limits; first to be evicted under node resource pressure.
Eviction: The act of terminating Pods to reclaim node resources under pressure; order is governed by QoS class.
Pending: A Pod phase meaning it has been accepted but cannot yet be scheduled or started, commonly because no node satisfies its resource requests or affinity/taint constraints.
Resource quota: A namespace level limit on aggregate resource consumption or object counts.
describe (kubectl describe): A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.

Going deeper.

Read:
The official Kubernetes documentation on the HPA algorithm explains the stabilization window fields and the exact formula in detail, it is worth reading once to understand what the behavior stanzas actually control.
The scheduler documentation's section on filtering and scoring gives the full list of default plugins, which helps when you need to understand why a specific node was or was not chosen.
The resource management documentation covers requests, limits, and QoS classes with examples of each class and the exact derivation rules.

Practice:
Set up a real HPA on a test cluster, deliberately miscalibrate the request (set it very low), and observe how the HPA behaves differently than when the request is accurate. This builds visceral intuition that reading alone cannot.
Apply a NoExecute taint to a node with running Pods and watch what happens to Pods that lack a toleration. Then add the toleration and redeploy.
Write a Deployment with anti affinity and scale it beyond your node count. Watch the Pending state appear and read the event. Then convert it to preferred and watch the Pod schedule. Feel the difference between hard and soft constraints.

Bridge to Rung 9, RBAC, Security Context, and the Operational Model:
Rung 8 gave you the tools to govern where Pods run and how many of them exist. Rung 9 asks a different question: who can interact with the cluster and what can they do, and how do you harden the Pods themselves against exploitation? You will wire together Roles, ClusterRoles, ServiceAccounts, and RoleBindings to express least privilege access, then lock down Pod execution with securityContext, non root UIDs, dropped capabilities, read only root filesystems. You will also develop the operational reflex of reading Pod phases and events fluently under incident pressure, the skill that separates engineers who can debug a broken cluster from those who can only redeploy and hope.


Part 13. Rbac Security Context Operational Model.

Lesson 9, RBAC, Security Context, and the Operational Model.
A real cluster is a shared, contested environment: controlling who can act, hardening what workloads can do, and reading the system's signals fluently are the three pillars that separate operators from administrators.

Tier: Expert Lesson handle: A least privilege ServiceAccount + Role bound to one namespace, verified with; a Deployment hardened with non root read only securityContext; and a runbook mapping CrashLoopBackOff / ImagePullBackOff / OOMKilled / Evicted to their first diagnostic steps.

Intuition.

Picture a large office building. When the company was tiny, everyone had a master keycard that opened every door, the server room, the finance vault, the executive floor. That was fine when there were eight people and everyone trusted everyone. Now there are eight hundred people and three separate tenants on different floors. The old master keycard model is a liability.

So facilities installs a proper access control system. They issue keycards that open only the doors each person legitimately needs. The junior developer's card opens the open plan floor and the coffee machine. The DBA's card opens the database room but not the finance vault. The finance analyst's card is the reverse. Nobody, not even the sysadmin, gets a permanent pass to every room. Instead, the sysadmin has a temporary elevated card that logs every use and expires nightly.

That is RBAC in a Kubernetes cluster. Roles are the door permission lists: "this keycard opens rooms 201, 203, and the copy room." RoleBindings are the act of issuing that keycard to a specific person. ServiceAccounts are the identity embedded in the keycard, not a human name but a machine identity, because most things opening doors in your cluster are Pods, not people.

Now extend the analogy to what the workers themselves can do once inside. Even if your keycard gets you into the server room, there are still rules: you cannot bring in an external drive, you cannot run processes as root on the shared server, you cannot modify the OS. Those rules are the securityContext: they constrain what a container can do at the Linux kernel level, independent of whether it was allowed to start at all.

The final layer of the analogy is the building operations desk. When something goes wrong, a door won't unlock, a tenant reports a smell, a sprinkler trips, there is a board of events and status lights. A seasoned operator glances at that board and knows immediately what kind of event they are looking at and what to check first. Kubernetes gives you the same board: Pod phases, container statuses, and the events stream. Rung 9 is learning to read that board without hesitation.

What's actually happening.

RBAC, the authorization layer.

Every request that arrives at the Kubernetes API server passes through a pipeline: authentication (who are you?), authorization (are you allowed to do this?), and admission (does this request conform to policy?). RBAC is the standard authorization mechanism.

Roles and ClusterRoles

A Role is an object that lives in a namespace and declares a set of allowed verbs on a set of resources. Verbs are things like get, list, watch, create, update, patch, delete. Resources are things like pods, deployments, secrets, configmaps, services. A Role never grants permissions across namespace boundaries, it is scoped to the namespace it lives in.

A ClusterRole is structurally identical but cluster scoped. It can grant permissions on namespace scoped resources across all namespaces, and it can also grant permissions on cluster scoped resources that do not belong to any namespace at all, nodes, PersistentVolumes, ClusterRoles themselves, and so on. Because of this reach, ClusterRoles should be granted sparingly.

A minimal example: a Role that allows a workload to read ConfigMaps in its own namespace.

The means the core API group (Pods, Services, ConfigMaps, Secrets all live there). Deployments live in apps, so they would be.

RoleBindings and ClusterRoleBindings

A RoleBinding connects a Role (or a ClusterRole, used in namespace scope) to one or more subjects. Subjects can be users, groups, or ServiceAccounts. In practice, workload identities are ServiceAccounts; human and CI identities depend on how your cluster authenticates them (certificates, OIDC tokens, etc.).

One important nuance: you can bind a ClusterRole via a RoleBinding. When you do this, the ClusterRole's permissions are scoped down to the namespace the RoleBinding lives in. This is the standard pattern for reusable role templates, define the role once as a ClusterRole, bind it narrowly per namespace.

The default ServiceAccount trap

Every namespace gets a default ServiceAccount automatically. If you do not specify a ServiceAccount in a Pod spec, Kubernetes assigns default. This is fine as long as default has no RBAC permissions, and by default it does not. But in many clusters, someone at some point ran out of time, wanted a Pod to talk to the API server, and typed. That command is a loaded gun pointed at every Pod in that namespace. Any container that is later compromised inherits cluster admin access.

The discipline: create a named ServiceAccount for each workload, grant it only the permissions it actually needs, and leave default empty.

Token mounting

By default, Kubernetes mounts a ServiceAccount token as a file at inside every Pod. This token is a signed JWT that the API server will accept. If your workload does not talk to the API server at all, you can and should disable this with, both on the ServiceAccount object and in the Pod spec. Disabling token mounting reduces blast radius: a compromised container cannot even attempt to use the API.

Verifying permissions:

After creating a ServiceAccount and binding a Role, always verify before trusting. The tool is:

This returns yes or no. You can also enumerate what a subject can do in a namespace:

Use this as a checklist, not a one time action. After any RBAC change, re run the relevant checks for both what you want to allow and what you want to deny.

Least privilege discipline

The default posture is: grant nothing, add only what the workload demonstrably needs, prefer namespace scoped Roles over ClusterRoles, prefer narrow verbs (get, list) over broad ones, and never use for convenience. The wildcard verb and the wildcard resource are the RBAC equivalent of the master keycard, they exist, they are sometimes necessary for cluster operators, but they should never appear in application level bindings.

When someone asks you to give a workload access to secrets "just to be safe," push back. Decide: which secrets, in which namespace, and which verbs exactly? If the workload only needs to read one specific secret, consider injecting it as an environment variable from a Deployment reference instead of granting the Pod API access to Secrets at all.

SecurityContext, hardening at the Linux level.

RBAC controls what objects in the Kubernetes API a Pod can manipulate. SecurityContext controls what the container process can do on the Linux host. These are orthogonal layers and both matter.

Pod level vs container level

securityContext can appear at the Pod spec level and at the individual container level. Pod level settings apply to all containers in the Pod (and to init containers, unless overridden). Container level settings override Pod level for that container only. Use Pod level for universal constraints; use container level when one sidecar legitimately needs something different.

runAsNonRoot and runAsUser

Running as UID 0 (root) inside a container is dangerous even with container isolation. Many kernel vulnerabilities over the years have been exploitable only if the container process is root. The fix is simple:

tells the kubelet to refuse to start the container if the image's default user is root (UID 0). explicitly sets the UID. Both together are belt and suspenders: you are declaring intent and enforcing it. Your application image must be built to run as a non root user, the base image's USER instruction must match. If your image only works as root, that is a build problem to fix, not a reason to skip this setting.

readOnlyRootFilesystem

Setting mounts the container's root filesystem as read only. An attacker who compromises your container process cannot write malware to the filesystem, cannot modify binaries, cannot leave a backdoor. It is one of the highest value, lowest cost hardening measures available.

The practical objection is that some apps write to paths like or. The fix is to mount those specific paths as emptyDir volumes:

Now the root filesystem is read only except for the explicitly writable overlay. This is the right model: deny by default, punch holes where necessary.

This prevents a process inside the container from gaining more privileges than its parent, specifically, it disables the Linux setuid and setgid mechanisms. Without this setting, even a non root user could invoke a setuid binary and briefly become root. Set this to false on every container that does not explicitly need setuid.

Dropping Linux capabilities

Linux capabilities are a fine grained decomposition of root privilege. Instead of "you are root and can do everything," capabilities break root powers into units: NET ADMIN (configure network interfaces), SYS PTRACE (attach debugger), CHOWN (change file ownership), and so on. A container that needs none of these should drop all capabilities:

If the app genuinely needs one specific capability, say, NET BIND SERVICE to bind a port below 1024, you add just that one back:

The discipline is drop all then add minimum, not allow all then drop known bad.

Seccomp

Seccomp (secure computing mode) is a Linux kernel feature that restricts which system calls a process can make. Kubernetes lets you apply a seccomp profile via the securityContext. The RuntimeDefault profile, supported by most container runtimes, blocks a set of dangerous syscalls while allowing the overwhelming majority of what normal applications need. Enabling it is low friction:

For workloads with well understood syscall requirements, a custom Localhost profile gives even tighter control, but that requires authoring the profile file on the node, which is an advanced operational concern. RuntimeDefault is the right starting point for most workloads.

Pod Security admission, enforcing baselines across namespaces

Individual securityContext fields only matter if they are actually set. Pod Security admission (PSA) is the built in enforcement mechanism that rejects or warns on Pods that violate a configured security standard at the namespace level.

There are three profiles:
privileged: no restrictions. Used for infrastructure namespaces (kube system, CNI, etc.).
baseline: prevents known privilege escalation paths, host namespaces, hostPath volumes, privileged containers, but allows running as root. A reasonable default for most application namespaces.
restricted: enforces runAsNonRoot, readOnlyRootFilesystem, dropped capabilities, no privilege escalation, and seccomp. The hardest setting and the one to target for security sensitive workloads.

You configure PSA via namespace labels:

enforce rejects non compliant Pods. warn allows them but emits a warning. audit logs them. Using warn and audit before switching to enforce is a safe migration path: you see what would break before it actually breaks.

The operational model, reading the cluster under fire.

An expert does not just configure correctly, they diagnose quickly. Kubernetes surfaces state through Pod phases, container statuses, and events. Reading these fluently is a learnable pattern.

Pod phases

A Pod's field is the high level summary:
Pending: the Pod has been accepted but is not running yet, either waiting to be scheduled or waiting for an image pull or init containers.
Running: at least one container is running (or starting/restarting).
Succeeded: all containers exited with code 0 and will not restart. Normal for Jobs.
Failed: all containers have exited and at least one exited non zero, and the Pod's restart policy will not restart them.
Unknown: the node is not reporting back, usually a node communication failure.

Phase alone is not enough. You also need to look at the per container state (Running, Waiting, Terminated) and the reason inside the Waiting or Terminated state.

CrashLoopBackOff

The container started, ran, and crashed. The kubelet restarted it, it crashed again. After enough cycles, kubelet starts applying an exponential backoff between restarts, that's what "BackOff" means. The container is not stuck; it keeps trying, just with longer and longer pauses.

What it is not telling you: why the app is crashing. The phase tells you the pattern, not the cause.

First diagnostic step. The flag fetches the logs from the previous container invocation (the one that died), not the current (probably still starting) one. Read the last lines. The app either panicked, hit a missing dependency, failed a startup check, or ran out of memory for a different reason. The answer is almost always in the logs.

If the container crashes before producing logs, shows the container's exit code and termination message. Exit code 1 is generic failure. Exit code 137 is SIGKILL (often OOM, but could also be a liveness probe kill). Exit code 143 is SIGTERM.

ImagePullBackOff

The container image could not be fetched. The kubelet tried, failed, and is backing off between retries. No logs exist, the container never started.

Possible causes: the image name or tag is wrong (a typo, a tag that doesn't exist, a tag that was deleted); the registry requires authentication and the imagePullSecret is missing, wrong, or expired; the registry is unreachable from the node (network, firewall, private endpoint not configured); the image has a latest tag and the imagePullPolicy is IfNotPresent but the local node never pulled the latest version.

First diagnostic step: and read the Events section. The event message is usually specific, "authentication required," "not found," "connection refused." The event tells you which failure branch you are in. From there, fix the tag, create or repair the imagePullSecret, or fix the network path. Do not guess; read the event.

OOMKilled

The container exceeded its memory limit and the kernel's OOM killer terminated it. The container's status shows. The exit code is typically 137.

This is not a node problem. It is a resource limit problem. Either the limit is too low for what the app genuinely needs, or the app has a memory leak, or the app is processing a larger payload than expected and spiking beyond its typical footprint.

First diagnostic step: to confirm the OOMKilled reason and look at the container's configured memory limit. Then check the app's metrics if available, what was its RSS at the time? Is this a spike or a gradual climb (leak)? A limit that is too low requires a Deployment edit. A leak requires fixing the application. Both are different from "give the node more memory," which will not help because the limit is enforced per container, not per node.

Evicted

The node ran low on a resource, typically memory or ephemeral storage, and evicted Pods in BestEffort QoS class first, then Burstable, then (only under extreme pressure) Guaranteed. An evicted Pod shows in its status and is not automatically rescheduled unless a controller owns it (if it is a Deployment, the ReplicaSet will create a replacement).

First diagnostic step: and look at the Conditions section. You will see conditions like or. Check what the node's actual allocatable memory is versus what was requested by all the Pods on it. If many Pods are BestEffort (no requests set), a workload spike will cause cascading evictions. The fix is to set resource requests on every workload so QoS class becomes at least Burstable.

as the primary surface

is the single most useful diagnostic command for Pod problems. Its output includes:
The Pod's namespace, labels, node assignment, and IP
Each container's image, current state, last state (with exit code), and restart count
Mounts and volumes
Resource requests and limits
The Events section, a time ordered list of what the control plane observed about this Pod

The Events section is where the cluster talks to you. A sequence like.tells a clear story. shows events cluster wide for the namespace, which is useful when a Pod is evicted before you can describe it.

Graceful termination.

When a Pod is deleted, whether by a human, a rolling update, a node drain, or a scale down, Kubernetes sends a sequence of signals:
The Pod is removed from all Service Endpoints so new traffic stops routing to it.
A preStop lifecycle hook runs (if defined), allowing the container to drain.
SIGTERM is sent to the main process (PID 1) in each container.
Kubernetes waits for terminationGracePeriodSeconds (default 30 seconds).
If any containers are still running, SIGKILL is sent and they are forcefully terminated.

The grace period is the window your app has to finish in flight requests, close database connections, flush buffers, and exit cleanly. If the app exits before the grace period expires, Kubernetes proceeds immediately, the grace period is a maximum, not a fixed wait.

Common termination failures

The most common failure: the app ignores SIGTERM and keeps running until SIGKILL. This causes request drops and dirty state. The fix is to handle SIGTERM in the application, register a signal handler that drains active work and exits. For interpreted runtimes and frameworks, this is usually a matter of configuration.

The second common failure: the grace period is too short for the workload's actual drain time. A web server with 60 second long poll clients, a queue worker mid way through a batch, a database flushing a large write buffer, all of these need more than 30 seconds. Set terminationGracePeriodSeconds to a value that reflects what your workload actually needs.

The third common failure: setting a preStop sleep hook to create a delay without also handling SIGTERM, so the app exits immediately after SIGTERM despite the sleep. The hook runs concurrently with the main process and SIGTERM. The hook delay alone does not prevent SIGTERM from reaching the app.

The preStop hook is a YAML stanza under the container's lifecycle:

A common use: sleep for a few seconds to let load balancers upstream finish draining connections before the app itself shuts down. This is a pragmatic band aid for environments where traffic routing lag exceeds Kubernetes' endpoint removal propagation time.

PodDisruptionBudget.

A PodDisruptionBudget (PDB) caps how many replicas of a workload may be voluntarily disrupted at the same time. "Voluntary" means disruptions initiated by cluster operators, node drains for maintenance, node upgrades, the command, or cluster autoscaler scale down. "Involuntary" means hardware failure, kernel panic, OOM on the node, these are not subject to PDB constraints.

A PDB with means: during voluntary disruptions, at least 1 replica must remain available at all times. If a workload has 3 replicas and you drain a node containing 2 of them, the drain will block after evicting the first until a replacement is scheduled and ready, before proceeding with the second.

The alternative field is, which caps how many replicas may be unavailable simultaneously, usually equivalent but expressed as a ceiling rather than a floor.

Why PDBs matter

Without a PDB, will evict every Pod on that node simultaneously. If all 3 replicas of your critical service happen to be on that node, your service goes to zero. This is a real and common incident. The fix is a PDB that prevents the cluster from creating that situation, plus anti affinity rules (from rung 8) that spread replicas across nodes in the first place so fewer replicas live on any one node.

PDBs interact with rolling updates. During a Deployment rollout, the rolling update respects maxUnavailable, but a PDB can further constrain what is possible. If your PDB requires and your Deployment only has 3 replicas, a rolling update cannot proceed because it cannot evict the first old Pod without dropping below the PDB floor. The solution is to ensure your Deployment has enough replicas that the rolling update can proceed within the PDB constraint, or tune the PDB to allow the temporary dip.

The workflow (copy this).

Goal: create a scoped ServiceAccount, bind it, harden a Deployment, and produce a runbook.

Step 1, Create the ServiceAccount.

Or in a manifest for GitOps:

Note, disable it unless the app actually calls the Kubernetes API.

Step 2, Create the Role.

Decide the minimum needed. If the app reads ConfigMaps:

Apply:

Step 3, Bind the Role.

Apply:

Step 4, Verify with.

All three checks must return the expected result before proceeding.

Step 5, Wire the ServiceAccount into the Deployment.

Step 6, Add securityContext to the Deployment.

At the Pod level and container level:

Step 7, Set terminationGracePeriodSeconds and a preStop hook.

Adjust 30 seconds to match your actual drain requirements:

Step 8, Apply a PodDisruptionBudget.

Step 9, Test the runbook.

Deliberately simulate failures in a non production environment:
Set a wrong image tag becomes observe ImagePullBackOff becomes run
Set a memory limit lower than the app needs becomes observe OOMKilled
Kill the app process inside the container becomes observe CrashLoopBackOff becomes fetch logs

Each simulation should feel routine, not stressful, before you operate a production cluster.

Produce the artifact.

RBAC manifests.

Hardened Deployment fragment.

Symptom to first step runbook.

Pitfalls.

Pitfall 1: Granting cluster admin or wildcard verbs for convenience
The tell: a RoleBinding or ClusterRoleBinding that references, or a Role with or. Often introduced under time pressure during initial setup.
Fix: audit with and. For each binding, determine what verbs and resources the workload actually needs and replace the wildcard with a scoped Role. Remove the broad binding after the narrow one is verified.

Pitfall 2: Running containers as root with a writable root filesystem
The tell: no securityContext block at all, or runAsNonRoot absent, and readOnlyRootFilesystem absent. This is the default for most container images not explicitly hardened.
Fix: add, and as a minimum. Add emptyDir mounts for any paths the app legitimately writes to. Fix the container image to use a non root USER instruction if the image defaults to root.

Pitfall 3: Ignoring events during debugging
The tell: you are checking application logs, Googling the status string, or restarting the Pod without first reading the Events section of.
Fix: make the unconditional first step for any Pod anomaly. The Events section frequently contains the entire explanation, authentication failed, image not found, node resource pressure, probe failure sequence, in plain English, with timestamps.

Pitfall 4: No PodDisruptionBudget, so a node drain takes the whole service to zero
The tell: Deployments with multiple replicas but no PDB in the namespace. Identified during a maintenance window when evicts all replicas simultaneously.
Fix: every Deployment in a production namespace with more than one replica should have a corresponding PDB with (or a percentage). Add anti affinity rules to spread replicas across nodes so a single drain never hosts all replicas. Combine PDB with topologySpreadConstraints or podAntiAffinity for defense in depth.

Pitfall 5: Grace period too short, causing dirty termination
The tell: periodic request errors or data corruption correlated with rolling updates or scale down events. shows containers being SIGKILL'd (exit code 137 without OOMKilled reason). terminationGracePeriodSeconds is at or below the default 30.
Fix: measure how long the app's actual drain takes, finish in flight requests, close DB connections, flush queues. Set terminationGracePeriodSeconds to that value plus a safety margin. Ensure the app handles SIGTERM and initiates a clean shutdown, not an immediate exit. A preStop sleep hook alone does not substitute for SIGTERM handling.

Pitfall 6: Assuming OOMKilled is a node capacity problem
The tell: an operator raising memory on the node, or adding a node, after seeing OOMKilled, without looking at the container's configured memory limit.
Fix: OOMKilled is enforced by the container runtime against the container's limit, not by the node's available memory. The node could have 500 GiB of free RAM and still OOMKill a container that exceeds its 256 MiB limit. Always check the limit first. If the limit is appropriate and the app still exceeds it, the problem is in the application.

Terms used.
RBAC (Role Based Access Control): The authorization system built from Roles/ClusterRoles (sets of allowed verbs on resources) bound to subjects, enforcing least privilege.
Role / RoleBinding: RBAC objects that grant a set of permissions within a single namespace and bind them to subjects such as users or ServiceAccounts.
ClusterRole / ClusterRoleBinding: RBAC objects that grant permissions cluster wide (across all namespaces or on cluster scoped resources) and bind those permissions to subjects.
ServiceAccount: The identity a Pod authenticates as to the API server, to which RBAC permissions are granted.
securityContext: Settings that harden a Pod or container, such as running as non root, dropping Linux capabilities, a read only root filesystem, and disallowing privilege escalation.
Admission control: A stage in the API server pipeline that validates or mutates objects after authentication/authorization but before persistence; Pod Security admission enforces privileged/baseline/restricted baselines.
Pod Security admission: A built in admission mechanism enforcing privileged, baseline, or restricted security standards on Pods at the namespace level.
CrashLoopBackOff: A Pod status indicating a container keeps crashing on start, so the kubelet restarts it with increasing backoff delays; signals an app level failure to investigate via logs.
ImagePullBackOff: A Pod status indicating the container image could not be fetched (wrong name/tag, missing registry credentials, or registry unreachable), with retries backing off.
OOMKilled: A container status indicating it exceeded its memory limit and was killed by the kernel's out of memory handler.
Evicted: A Pod status indicating the node reclaimed its resources (e.g. memory or disk pressure) and terminated the Pod.
Pod phase: The high level lifecycle state of a Pod (Pending, Running, Succeeded, Failed, Unknown).
Operational model: The discipline of running a cluster as a live system: reading events and Pod phases, handling graceful termination, and protecting availability.
terminationGracePeriodSeconds: The window between SIGTERM and SIGKILL during Pod termination, allowing the app to drain in flight work and shut down cleanly.
preStop hook: A container lifecycle hook that runs before SIGTERM during termination, used to drain connections gracefully.
PodDisruptionBudget (PDB): An object that caps how many replicas may be voluntarily disrupted at once (e.g. during a node drain or upgrade), protecting availability.
describe (kubectl describe): A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.
Base64 (Secrets): The encoding Kubernetes Secrets use by default; it is reversible obfuscation, not encryption, so Secret data is readable by anyone with object or etcd access unless encryption at rest and tight access control are added.
QoS class: The Quality of Service classification (Guaranteed, Burstable, BestEffort) derived from a Pod's requests and limits, determining eviction priority under resource pressure.
Eviction: The act of terminating Pods to reclaim node resources under pressure; order is governed by QoS class, with BestEffort evicted first.
Namespace: A logical partition of a cluster used to scope names, access control, and quotas across teams, environments, or applications.
API server: The control plane component that is the single front door to the cluster: it authenticates, authorizes, admits, validates, and persists every object to etcd, and everything else reads/writes state through it.

Going deeper.

Read:
The official Kubernetes RBAC documentation covers the full subject and group model, aggregated ClusterRoles, and common built in roles. Worth reading for the nuances that this lesson summarizes.
The Pod Security Standards documentation defines exactly which fields each profile (privileged/baseline/restricted) constrains, useful when migrating existing workloads to.
The Linux capabilities man page  is the ground truth for what each capability actually allows; worth skimming to understand why dropping ALL is the right default.

Practice:
Set up a test namespace, create a ServiceAccount with a scoped Role, and iterate through checks until you can enumerate what is and is not permitted without checking the manifest.
Take a real application Deployment and apply the full securityContext hardening. Find and fix every path it writes to by mounting emptyDir volumes. Verify it still functions correctly.
In a test environment, deliberately trigger each of the four runbook symptoms: write a container image that segfaults (CrashLoopBackOff), misspell an image tag (ImagePullBackOff), run a container that allocates memory until it exceeds its limit (OOMKilled), and create a node with heavy BestEffort Pods and watch eviction order.
Drain a node with multiple replicas of a Deployment that has no PDB, observe the outage, add the PDB, and drain again to confirm the difference.

Bridge to Rung 10:
Rung 9 treats the cluster as an operational system, you control access, harden workloads, and respond to failures. Rung 10 steps back further: you trace a request all the way from a client through the control plane, the scheduler, the kubelet, and the container runtime. You make architectural decisions, managed vs self managed, when Kubernetes is the right tool at all, how to think about the total platform as a product rather than an installation. The RBAC and securityContext work from this lesson becomes one layer in that larger architecture view: not just "how do I configure this" but "how does this fit into the responsibility model of the platform team vs the application teams."


Part 14. Architecting The Platform And When Not To.

L10, Architecting the Platform, and Knowing When Not To.
At this rung you stop memorizing kubectl flags and start reasoning about the whole machine, and about whether to run it at all.

Tier: Master Lesson handle: A one page architecture note tracing a request from through the API server, etcd, scheduler, controller manager, kubelet, and kube proxy to a running Pod; an explicit managed vs self managed recommendation with operational cost reasoning; and one scenario where the right answer is NOT Kubernetes plus the alternative.

Intuition.

Imagine a city government. The city exists to get work done, roads paved, parcels delivered, buildings constructed. But behind every piece of completed work is an elaborate apparatus that most residents never see.

There is a records office (etcd) where every official decision, zoning permit, and contract is filed. It is the ground truth. If the records office burns down, the city loses its memory of what it authorized. Everything else is downstream of that office. Protecting it is not optional.

There is a single front desk (the API server) where every citizen, contractor, and department must submit requests. The front desk checks your ID, verifies you have permission to make this request, runs the paperwork through compliance review, and only then stamps it and files it in the records office. Nobody goes around the front desk. If you want to know what the city has decided, you read from that front desk too.

There is a planning department (the scheduler) that looks at incoming work orders, "we need to build a new structure", and decides which district has the right zoning, available land, and infrastructure to host it. The planning department does not build anything. It makes placement decisions and records them.

There is a department of public works (the controller manager) that watches the filed records and keeps reality matching the paperwork. If the records say there should be five fire stations in the eastern district but there are only four standing, the department of works dispatches a crew to build another. It runs this inspection continuously, in loops, without being asked.

Then there are the work crews on the ground, one foreman and crew per district (the kubelet per node). The foreman watches for new work orders assigned to their district, obtains the materials (container images), and builds the structure (starts the container). The foreman also runs regular safety inspections (health probes) and reports status back to the records office.

Finally there are traffic signals and routing signs throughout the city (kube proxy and its eBPF successors) that direct citizens to the right building when they ask for "the post office" rather than a specific address. The post office may have moved or expanded to multiple locations; the signs always point to a currently open one.

That is the whole machine. Your job as an architect is to understand each component, reason about the joints between them, decide whether to build the city hall yourself or lease space in a managed municipality, and, crucially, recognize when your organization needs a town of fifty, not a metropolis, and should use something far simpler.

What's actually happening.

The control plane.

API server.

The API server is the single front door to the cluster. Every read, every write, every watch, from kubectl, from internal controllers, from your own code, goes through the API server. Nothing writes directly to etcd except the API server.

A request arriving at the API server travels through a precise pipeline:
Authentication, Who are you? The API server supports multiple authentication methods: client certificates, bearer tokens, service account tokens, and more. It does not pick one; it tries a chain until something matches.
Authorization, Are you allowed to do this? By default this is RBAC. The API server checks whether the authenticated subject has a Role or ClusterRole binding that permits the requested verb on the requested resource in the requested namespace.
Admission control, Even if you're allowed, should this specific object be accepted? Admission controllers run in two phases: mutating (can modify the object, injecting a sidecar, defaulting a label) and validating (can only approve or reject). Pod Security admission lives here, enforcing namespace scoped security standards before any Pod is created.
Validation, Does the object conform to its schema?
Persistence, The object is written to etcd and the API server returns a response.

After persistence, the API server also broadcasts a watch event to any component that has registered a watch on that resource type. This is how the scheduler and controllers learn about new work without polling.

The API server is the most security sensitive component in the cluster. Exposing it without TLS or with weak authentication is a critical breach of the perimeter. In managed clusters, it typically lives behind a cloud load balancer with cloud IAM bolted on.

etcd.

etcd is a consistent, distributed key value store. "Consistent" means that every read returns the most recently committed write, there is no eventual consistency model here. Kubernetes relies on this guarantee to make safe decisions: if the scheduler is deciding where to place a Pod, it needs a truthful view of which nodes exist and what is already running on them.

All cluster state lives in etcd: every Deployment, Pod, Service, ConfigMap, Secret, RBAC policy, node registration, and more. The entire desired and observed state of the cluster is a document in this store.

etcd's integrity is existential. If you lose etcd without a backup, you lose the cluster's memory. You would have to rebuild everything from scratch, your manifests would recreate the desired objects, but all the history, secrets, RBAC bindings, and runtime state are gone. This is why etcd backup is a non negotiable operational requirement, and it is why managed Kubernetes services spend considerable effort on it behind the scenes.

The practical implication for architects: etcd is a specialized distributed system that requires its own operational expertise, dedicated nodes, careful sizing, and regular backup testing. Self managing etcd is not trivial.

Scheduler.

The scheduler watches etcd (via the API server) for Pods that have no nodeName assigned, they are in Pending phase waiting for a placement decision. For each such Pod, the scheduler runs two phases:
Filtering, eliminate nodes that cannot host this Pod: insufficient CPU/memory requests, taint mismatches, affinity/anti affinity hard constraints, port conflicts, topology constraints.
Scoring, among remaining candidates, rank by a weighted combination of factors: how full is the node, does this Pod have affinity preferences for nearby Pods, is the image already cached?

The highest scoring node wins. The scheduler writes the nodeName field to the Pod object via the API server, which persists it to etcd. The scheduler does not start containers. It makes placement decisions only.

The scheduler is extensible. You can add custom scheduling plugins, or deploy a second scheduler for specialized workloads. But the default scheduler handles the vast majority of cases well.

Controller manager.

The controller manager is a single binary that runs many independent control loops (controllers) concurrently. Each controller watches a specific resource type and takes action to reconcile desired state with observed state.

The Deployment controller watches Deployment objects. When you change the image in a Deployment, the Deployment controller notices the discrepancy and creates a new ReplicaSet with the updated Pod template.

The ReplicaSet controller watches ReplicaSet objects. It counts the number of running Pods matching the selector. If the count is below the desired replica count, it creates Pod objects (not containers, just the Pod intent document in etcd). The scheduler will place them; the kubelet will run them.

The Service controller watches Service objects and manages their Endpoints/EndpointSlices, watching which Pods are Running and Ready, and maintaining the live list of backend addresses.

There are controllers for nodes, persistent volumes, namespaces, jobs, and more. The pattern is always the same: watch, compare, act. This is the reconciliation loop in operation at scale.

The node components.

kubelet.

The kubelet is the agent that runs on every worker node. It talks to the container runtime via the CRI (Container Runtime Interface) and is responsible for making the actual containers exist on that node.

The kubelet does two main things:

First, it continuously watches the API server for Pods that have been scheduled to its node. When it sees a new Pod assignment, it instructs the container runtime to pull the specified images and start the containers. It translates the Pod spec, volumes to mount, environment variables to inject, capabilities to drop, user IDs to run as, into runtime instructions.

Second, it runs the health probes you configured. Liveness, readiness, and startup probes are all executed by the kubelet on the node. When a liveness probe fails repeatedly, the kubelet decides to restart the container. When a readiness probe fails, the kubelet updates the Pod's condition in the API server, which causes the Endpoints controller to remove that Pod from Service backends. The kubelet is the enforcement arm of your health configuration.

The kubelet also reports node status and resource usage back to the API server continuously, keeping the cluster's picture of node availability current.

kube proxy and eBPF successors.

Service objects give you a stable virtual IP and DNS name, but those addresses are not actually assigned to any real interface. Something has to translate a request to into a real connection to a backing Pod's IP and port. That something is kube proxy.

kube proxy watches the API server for Service and Endpoints changes and programs the local Linux kernel, traditionally via iptables rules, more recently via IPVS, to intercept packets destined for Service virtual IPs and redirect them to a currently healthy Pod. This programming happens on every node, so any Pod on any node can reach any Service.

In newer deployments, eBPF based implementations (such as those provided by the Cilium CNI) replace kube proxy entirely, handling this routing in the kernel with lower overhead and richer observability. From the Pod's perspective the behavior is identical; the mechanism is different.

Container runtime (CRI).

The container runtime is what actually runs containers. Kubernetes talks to it through the Container Runtime Interface, a standard gRPC API. The kubelet does not care whether you use containerd or CRI O underneath; it speaks CRI and the runtime handles the rest. Docker as a runtime was removed from Kubernetes because Docker's own API was not CRI native; containerd, which Docker wraps, is CRI native and is now the most common choice.

Extension points: CNI, CSI, and cloud controller manager.

Kubernetes is deliberately not a complete solution by itself. Three major extension points plug in the infrastructure layer:

CNI (Container Network Interface) provides the Pod network. The CNI plugin is responsible for assigning an IP address to each Pod and ensuring Pod to Pod connectivity across nodes. The cluster spec says nothing about how this is implemented, it just requires that every Pod gets an IP and can reach every other Pod's IP. Flannel, Calico, Cilium, and cloud native variants (AWS VPC CNI, GKE Dataplane V2) all implement CNI differently. Your choice of CNI affects network performance, policy enforcement capability, and observability. In managed clusters, the CNI is chosen and operated for you.

CSI (Container Storage Interface) provides persistent storage. When a Pod needs a volume backed by a cloud disk, NFS, or a distributed file system, a CSI driver handles provisioning, attachment, and mounting. The PersistentVolume and PersistentVolumeClaim abstractions are the Kubernetes surface; the CSI driver is the implementation.

Cloud controller manager (sometimes called cloud provider integration) is what makes Services actually provision cloud load balancers, and what keeps the list of nodes synchronized with the cloud's inventory of live instances. In self managed clusters this needs explicit configuration. In managed clusters it is pre integrated.

The full request flow narrative.

Here it is as one continuous story: you type.

1. kubectl reads your manifest and sends an HTTP PATCH or POST request to the API server's REST endpoint. It attaches your credential.

2. API server authenticates your identity, checks RBAC authorization (can this user create Deployments in this namespace?), runs admission controllers (is this manifest mutated or rejected by any webhook?), validates the schema, and writes the Deployment object to etcd. It broadcasts a watch event.

3. Deployment controller (inside controller manager) receives the watch event, sees a new Deployment with and no ReplicaSet yet, and creates a ReplicaSet object via the API server. The API server persists this to etcd.

4. ReplicaSet controller sees the new ReplicaSet with and zero matching Pods. It creates three Pod objects, pure desired state documents, via the API server. These are written to etcd. The Pods have, they are unscheduled.

5. Scheduler sees three Pods with no nodeName. For each, it runs filtering and scoring, picks the best node, and writes back to the Pod object via the API server.

6. kubelet on the chosen node is watching the API server for Pods assigned to it. It sees the new Pod, reads the spec, instructs the container runtime to pull the image (if not cached), creates the container with the specified environment, mounts volumes, applies securityContext. The container starts.

7. kubelet reports the Pod as Running in the API server. It begins running health probes.

8. Readiness probe succeeds. The kubelet marks the Pod's readiness condition true. The Endpoints controller notices and adds the Pod's IP to the Service's EndpointSlice.

9. kube proxy (or the eBPF equivalent) on all nodes detects the updated EndpointSlice and reprograms kernel routing so the Service's ClusterIP now has this Pod as a backend.

10. Traffic arrives. A request to the Service's DNS name resolves to the ClusterIP. The kernel intercepts it and forwards it to the Pod's IP. The container handles it.

That chain, from to a request being served, spans roughly a dozen discrete components and a handful of asynchronous watch and act loops. None of it is magic. Each link is observable, debuggable, and understandable.

A dozen components, each watching and reacting, turn one into a running, routable Pod.

Build vs. buy: managed Kubernetes.

Given the operational complexity above, etcd backups, control plane upgrades, CNI selection, cloud controller manager integration, the question for most teams is not "how do I run all of this?" but "how do I choose between managed and self managed?"

Managed Kubernetes (EKS, GKE, AKS, and their peers) means the cloud provider runs the control plane for you. They operate etcd, upgrade the API server, patch security vulnerabilities, ensure high availability of the control plane, integrate the cloud controller manager, and often give you a managed CNI option. You still run and manage the worker nodes (unless you use a fully managed node option), but the hardest part, the control plane, is abstracted away.

For the majority of teams, managed Kubernetes is the right default. The operational burden of running etcd in production, sizing it correctly, backing it up regularly, testing restores, handling version upgrades carefully, is significant and highly specialized. Unless you have a specific constraint that prevents using a managed offering (regulatory, air gapped environment, cost at extreme scale, or building a platform product on top of Kubernetes itself), self managing the control plane is an unnecessary risk.

Self managing is justified by specific constraints, not by preference or technical pride:
True air gapped environments (government, defense) where cloud services are not permitted
Extremely unusual cost profiles where at enormous scale managed pricing becomes prohibitive (and even then, do the math rigorously)
Organizations building a Kubernetes platform as a product (hyperscalers, infrastructure companies)
Specific compliance requirements that cannot be met by any managed offering

If none of those apply to your team, the operational cost of self managing, the engineering time spent on upgrades, etcd incidents, and control plane debugging, is time not spent on product. That time has a real dollar value.

The bigger question: Kubernetes vs. not Kubernetes.

Managed Kubernetes reduces the cost of running Kubernetes. It does not eliminate the cost of using Kubernetes at all.

Kubernetes is a powerful and complex platform. It has a genuine learning cliff. Developers must understand Pods, Deployments, Services, Ingress, ConfigMaps, probes, resource requests, RBAC, and more before they can operate reliably. Your organization needs to invest in this expertise and maintain it. Kubernetes configuration is verbose and mistakes (forgetting a readiness probe, under setting resource requests) cause real incidents that require real understanding to diagnose.

For many systems, simpler platforms are genuinely better:

A team of three engineers shipping a monolith with modest traffic should probably use a PaaS (Railway, Render, Fly.io, Heroku, App Service, Cloud Run, App Engine). The application gets deployed with a Dockerfile or a push, autoscaling is handled, TLS is automatic. There is no cluster to understand or operate. The engineering team can focus entirely on the product.

A set of event driven functions or lightweight APIs with highly variable traffic may be better served by serverless compute (AWS Lambda, Google Cloud Functions, Azure Functions). Cold start latency aside, the model is simpler, pricing can be lower at low to moderate scale, and the operational surface is minimal.

The correct question is not "should we use Kubernetes?" but "what is the minimum platform complexity that lets our team ship reliably at our current scale and growth rate?"

The signal that Kubernetes is warranted:
Multiple services with independent deployment lifecycles
Traffic patterns requiring fine grained autoscaling across services
Complex networking between services that needs policy enforcement
A dedicated platform or operations function (someone owns the cluster as a product, not a side task)
Regulatory or data residency requirements that rule out most PaaS options
Genuine multi tenancy needs with strong isolation between workloads

The signal that you jumped too early:
Your team is smaller than about eight engineers and you have fewer than five services in production
Engineers spend more time debugging Kubernetes config than building product features
Your cluster runs at consistently low utilization because the overhead of minimum viable deployments (one Pod per service, no autoscaling) swamps the actual load
You reached for Kubernetes because it is impressive or because other companies use it, not because your concrete operational problems required it

This failure mode, adopting Kubernetes for its reputation rather than its fit, is common and expensive. The initial investment in learning the platform, building your CI/CD pipeline to it, writing all the manifests and Helm charts, and establishing operational runbooks can easily consume months of engineering time. If the problem did not warrant Kubernetes, that investment produces no product value.

Platform thinking at the master level.

Once you are running Kubernetes, several concerns shift from "use this feature" to "govern this system."

GitOps delivery.

At scale, by hand is not a delivery strategy, it is a liability. GitOps treats the Git repository as the single source of truth for desired cluster state. A GitOps agent (Flux, ArgoCD) runs inside the cluster, watches a Git repository, and continuously reconciles the cluster to match what is committed there. Deployments happen by merging a pull request. The cluster is never ahead of or behind the repository for long.

The practical advantages:
Every change is reviewed, versioned, and auditable (git log tells you who changed what and when)
Rollback is
Cluster state is reconstructible from the repo after a disaster
Manual kubectl edits become drift that the agent detects and corrects, which makes them visible rather than silent

Manual kubectl edits to production in a GitOps environment are a pitfall precisely because they are invisible to the repository. The agent will eventually reconcile them away. If an engineer applies a hotfix via kubectl without committing it, the fix disappears on the next sync. Discipline around "the repo is truth" is a cultural requirement, not just a technical one.

Multi tenancy and isolation.

A single cluster serving multiple teams or environments faces the question of isolation. Namespaces provide the basic partition: scoped names, RBAC bindings, resource quotas. For many teams, namespaces per environment (dev/staging/prod) or namespaces per team are sufficient.

But namespaces do not provide strong isolation. A compromised Pod in one namespace can, with default settings, reach Pods in other namespaces over the network, read Secrets it should not have access to if RBAC is loose, and cause disruption through resource contention. True strong isolation requires network policies (or a CNI with policy enforcement), tight RBAC, Pod Security admission in restricted mode, and careful secret handling.

When isolation requirements are very high, different customers, regulated data environments, very different trust levels, separate clusters may be the right answer. The operational overhead of multiple clusters is real, but it is sometimes the correct tradeoff. Some organizations run a fleet of clusters (one per customer, one per environment) managed through tooling that treats the cluster itself as a unit of deployment.

Upgrade strategy and version skew.

Kubernetes releases a new minor version roughly three times a year and supports three minor versions at a time. Falling behind means running an unsupported version with unpatched security vulnerabilities. Staying current requires discipline.

Version skew, the rule that control plane components should be within one minor version of each other, and kubelet should be within two, means upgrades must follow a careful sequence. In managed clusters, the provider handles control plane upgrades; you schedule node upgrades. In self managed clusters, you coordinate all of it.

The practical discipline: treat cluster upgrades as regular, planned operations, not emergencies. Test against newer versions in non production clusters. Maintain runbooks. Track deprecations that arrive with each release (APIs are deprecated and eventually removed; manifests written today may not apply to a cluster two years from now without revision).

Disaster recovery.

Disaster recovery for a Kubernetes cluster means two things: the ability to restore the cluster's control plane state, and the ability to restore workloads.

etcd backup is how you restore control plane state. A consistent snapshot of etcd contains all objects in the cluster. If the control plane is destroyed, you can rebuild it from infrastructure as code and restore etcd from the latest backup, bringing back all defined objects. Testing this restore process, not just taking backups, is what gives it value.

Workloads are reconstructible from your manifests (in Git, if you practice GitOps) even without an etcd backup, but you lose any stateful data that lived in PersistentVolumes unless you also back those up at the storage layer.

The failure mode is assuming that managed Kubernetes eliminates the need for a DR plan. Managed clusters protect the control plane; they do not automatically back up your workload data or test your restore procedures.

The workflow (copy this).

Use this three step workflow to produce the lesson's artifact.

Step 1: Trace the request flow by hand.

Take a blank document. Write down the seven stations of a request in order, and for each station write:
The component name
What it receives as input
What decision or action it takes
What it writes or signals as output

Do not look at notes. If you cannot fill in a station, that is your gap. Go back to the "What's actually happening" section for that component.

Step 2: Draft a managed vs self recommendation.

Pick one of these two scenarios (or use a real one from your own context):

Scenario A: A twelve person startup with four microservices, three engineers with Kubernetes experience, deploying on AWS. Budget is a real constraint.

Scenario B: A defense contractor building an air gapped intelligence processing platform. No cloud services permitted. They have a dedicated five person platform team.

For your chosen scenario, write three sentences: (1) What your recommendation is. (2) The primary operational cost reasoning behind it. (3) The one risk your recommendation carries and how you would mitigate it.

Step 3: Articulate a no Kubernetes scenario.

Describe a concrete system, its team size, traffic pattern, deployment frequency, number of services, for which Kubernetes is the wrong choice. Name the simpler alternative you would use instead and state one specific thing that alternative handles better for this case.

Combine all three into the one page note in the artifact section below.

Produce the artifact.

Copy this template and fill in each section based on your Step 1 3 work.

Pitfalls.

Pitfall 1: Self managing without the team to operate etcd and upgrades.
The tell: a small platform team adds self managed Kubernetes to their responsibilities because it "gives more control," then spends increasing engineering time on etcd incidents, falling behind on version upgrades, and debugging control plane edge cases.
Fix: unless you have a specific constraint that requires it, use a managed control plane. Be explicit about what you are buying with managed: not just convenience but the elimination of a class of operational incidents that require deep Kubernetes internals expertise to resolve.

Pitfall 2: One giant multi tenant cluster with weak isolation.
The tell: dozens of teams share a single cluster with minimal RBAC, no network policies, and no resource quotas. An incident in one team's namespace, a misconfigured workload consuming all node memory, a compromised container scanning the internal network, affects everyone.
Fix: right size your isolation model to your trust model. For teams at different trust levels or with different compliance requirements, separate clusters may be worth the overhead. For teams with similar trust levels, enforce network policies, use Pod Security admission at the restricted or baseline profile, and audit RBAC bindings regularly.

Pitfall 3: No etcd backup or untested restore procedure.
The tell: the team knows they should take etcd snapshots but has not automated them or tested a restore. "We'll set it up later" becomes "we lost the cluster and have no recovery path."
Fix: automate etcd snapshots on a regular cadence (managed clusters handle this; self managed teams must configure it explicitly). Schedule a restore drill at least once per quarter. The backup has no value unless you have demonstrated that it restores a working cluster.

Pitfall 4: Ignoring version skew during upgrades.
The tell: a team upgrades the control plane several minor versions ahead of the kubelets, violating the supported skew window, causing unexpected behavior and unsupported configurations.
Fix: upgrade one minor version at a time. Follow the documented sequence: upgrade the control plane first, then upgrade node groups. Read the release notes for each version, API deprecations and behavioral changes accumulate and must be addressed before the jump.

Pitfall 5: GitOps drift from manual kubectl edits.
The tell: an engineer applies a quick hotfix via during an incident without committing the change. The GitOps agent reconciles it away on the next sync. The fix disappears. The incident recurs.
Fix: treat kubectl edits to production as temporary investigative tools, not authoritative changes. Any change intended to persist must go through Git. If your incident response requires fast changes, establish a fast PR workflow rather than bypassing Git entirely. Some GitOps tools allow temporary suspension of reconciliation for specific resources during incidents, with automatic re enablement.

Pitfall 6: Choosing Kubernetes for prestige rather than fit.
The tell: the team is eight engineers with two backend services and a simple traffic pattern. They adopt Kubernetes because it is what serious companies use. Engineers spend their first three months learning Kubernetes instead of building features. The cluster runs at consistently low utilization.
Fix: evaluate platforms on operational fit to your current complexity, not on reputation or future aspirations. A platform you grow into should be chosen deliberately with a migration path, not adopted prematurely at the cost of product velocity. "We'll need Kubernetes eventually" is not a sufficient reason to use it now.

Pitfall 7: Assuming managed removes all responsibility.
The tell: a team on EKS or GKE believes that because the control plane is managed, they have no operational obligations. They neglect node upgrades, ignore deprecation warnings, skip etcd level thinking entirely, and are surprised when workload PersistentVolume data is not backed up.
Fix: understand what managed buys and what it does not. Managed handles the control plane. You still own: worker node upgrades and patching, workload data backup, application level disaster recovery, RBAC discipline, resource quota governance, and tracking Kubernetes API deprecations that affect your manifests.

Terms used.
API server, The single front door to the cluster that authenticates, authorizes, admits, validates, and persists every object to etcd; everything else reads and writes state through it.
etcd, The consistent, distributed key value store holding all cluster state; its integrity and regular backup are central to disaster recovery.
Scheduler, The control plane component that assigns unscheduled Pods to nodes by filtering on constraints and scoring candidates, without itself starting any containers.
Controller manager, The control plane binary running the reconciliation loops behind Deployments, ReplicaSets, Services, and other built in resources.
kubelet, The node agent that enacts desired state by instructing the container runtime, running health probes, and reporting status back to the API server.
kube proxy, The node component that programs Service routing (via iptables, IPVS, or eBPF) so Service virtual IPs reach currently healthy Pods.
Container runtime (CRI), The software (containerd, CRI O) that actually creates and runs containers; the kubelet drives it via the Container Runtime Interface.
CNI (Container Network Interface), The plugin standard providing Pod networking: IP assignment and Pod to Pod connectivity across nodes.
CSI (Container Storage Interface), The plugin standard letting external storage systems provision and attach volumes to Pods.
Control plane, The brain of the cluster: API server, etcd, scheduler, and controller manager.
Managed Kubernetes, A cloud operated offering (EKS, GKE, AKS) that runs and operates the control plane for you; the right default for most teams.
GitOps, A delivery model where a Git repository is the source of truth for declarative cluster state and an agent reconciles the cluster to match the repo.
Admission control, A stage in the API server pipeline that validates or mutates objects after authentication/authorization but before persistence.
Reconciliation loop, The continuous process by which a controller compares desired state to observed state and takes action to close the gap.
Declarative model, The Kubernetes principle of describing desired end state in YAML and letting the system continuously reconcile reality toward it.
Namespace, A logical partition of a cluster for scoping names, RBAC, and quotas.
RBAC (Role Based Access Control), The authorization system built from Roles/ClusterRoles bound to subjects, enforcing least privilege.
PodDisruptionBudget (PDB), An object capping how many replicas may be voluntarily disrupted at once, protecting availability during drains and upgrades.
Version skew, The rule limiting how far apart control plane components and kubelets can be in minor version; violations cause unsupported configurations.
Endpoints / EndpointSlices, The continuously updated list of healthy Pod addresses backing a Service, derived from selector matching and readiness state.

Going deeper.

You have now traced the full machine from the declarative intent in a YAML file to a packet being handled inside a running container. The ladder is complete. What lies beyond is not more Kubernetes basics, it is the ecosystem that extends and operates Kubernetes at scale.

Read:
The Kubernetes documentation's "Concepts" section on the control plane and node components, it is the authoritative source and more precise on version specific behavior than any secondary material.
The etcd documentation on disaster recovery and snapshot/restore procedures. If you self manage or want to understand what managed services protect you from, this is essential reading.
The CNCF landscape for the CNI, CSI, and GitOps layers: Cilium (eBPF native CNI with rich network policy), Calico (mature CNI with policy), Flux and ArgoCD (GitOps agents). These are the first extension points you will encounter in production.

Practice:
Build the request flow trace from memory without notes. Time yourself. The goal is fluency, being able to explain any step at a whiteboard under interview conditions or during an incident.
Take a real scenario from your team or a case study, apply the managed vs self decision framework, and write the recommendation. Share it with a peer and argue against your own conclusion.
Find a system in your world (personal project, hobby project, or a hypothetical) that does not warrant Kubernetes. Write down the alternative you would use and the specific feature that alternative handles better. Clarity about when not to use a tool is a mark of mastery.

Bridge, next frontiers (beyond this guide's scope):
This guide covered operating Kubernetes, deploying workloads, understanding the control plane, securing access, scaling, and making adoption decisions. Three major frontiers extend beyond "operate":
Service mesh (Istio, Linkerd, Cilium Service Mesh) adds mTLS between services, fine grained traffic management (circuit breaking, retries, traffic splitting), and deep observability at the network layer. Worth reaching for when you have many services and cross service security or traffic control becomes a real operational problem, not as a default.
Operators are controllers you write yourself (using the controller runtime framework or similar) to encode the operational knowledge of a stateful application (a database, a message queue) into Kubernetes native automation. Operators are how you teach Kubernetes to manage things that are not stateless services.
Multi cluster management (Cluster API, fleet management tooling) treats clusters themselves as declarative resources to be provisioned and upgraded. This is the concern of teams running dozens or hundreds of clusters and needing consistent policy and upgrade management across the fleet.

Each of these is its own deep discipline. The foundation you built across these ten rungs, understanding the reconciliation loop, reading cluster state fluently, reasoning about security boundaries, and knowing when the platform fits, is the prerequisite for all of them.


Part 15. Debug.

Kubernetes: Debugging at Staff Level.
Debugging a cluster is debugging a control loop you can't pause, the fault is almost never where the symptom appears, evidence garbage collects in an hour, and the fastest path to resolution usually starts by stopping the debugging and stabilizing first.

The hard truth about Kubernetes debugging is that the platform is a distributed reconciliation engine, and a distributed reconciliation engine fails indirectly. The user sees a 503; the cause is a readiness probe timeout on Pods that only landed on one node because a taint pushed them there because a node ran out of memory because a HorizontalPodAutoscaler chased a bad request value. Every layer looks healthy in isolation. Staff level debugging here is not knowing more commands, it's having an ordered method that resists the two failure modes junior operators fall into: fixing the symptom's layer instead of the fault's layer, and root causing at length while users bleed.

How this layer fails.

Kubernetes has a characteristic shape of failure, and naming it is half the battle. These are the modes you'll actually meet, distinct from generic application bugs:
Scheduling failures, the Pod that never runs. Pending forever because no node satisfies the Pod's requests, an untolerated taint repels it, node/pod affinity can't be satisfied, or a volume can't bind. The app is blameless; the placement math didn't work out. This is the single most common "why isn't it working" and it's entirely a control plane story.
Probe induced failures, the cluster killing or hiding a healthy app. A liveness probe too aggressive for a slow app produces a self inflicted CrashLoopBackOff restart loop. A missing or wrong readiness probe either sends traffic to Pods that can't serve (intermittent errors) or holds every Pod out of rotation (total outage with all Pods "Running"). The app is fine; the health contract is wrong.
Resource governance failures, throttling, OOMKills, and eviction. A container pinned at its CPU limit is silently throttled and slow, no crash, no error, just latency. A container that crosses its memory limit is OOMKilled (exit 137) and restarts. Under node pressure, low QoS Pods are Evicted. All three trace back to requests/limits that don't match reality.
Networking and discovery failures, the Service that goes nowhere. A Service with an empty endpoint list because its selector doesn't match any ready Pod. Cluster DNS resolution failing. A NetworkPolicy silently dropping traffic that "should" work. An Ingress object with no controller behind it, sitting inert. The connectivity looks configured and still fails.
Config and identity failures, the mount that isn't what you think. A ConfigMap or Secret key name that doesn't match what the app reads, so the app boots with defaults or empty values. A ServiceAccount without the RBAC it needs, so the workload's API calls are forbidden. A Secret assumed encrypted that was only base64 encoded. The YAML applied cleanly; the contents are wrong.
Rollout failures, the deploy that stalls or ships broken. A new revision whose Pods never pass readiness, stalling the rollout (the good case, it caught the problem). Or a Deployment with no readiness probe rolling broken Pods to everyone at once (the bad case, nothing gated it). Plus the update that succeeds at the Pod level but breaks the system via a migration or external side effect.
Node level failures, the machine, not the workload. A node gone NotReady, under memory/disk/PID pressure, with a full disk or a wedged kubelet or container runtime. One sick node makes every Pod on it look individually broken, fragmenting one root cause into a dozen false leads.

The triage sequence.

The first fifteen minutes decide whether you resolve this in twenty or ninety. Work outside in, from the blunt sweep to the sharp autopsy, because each step tells you which layer the next step belongs in.
Sweep object state first (get, wide, across the namespace). Before you dig into anything, get the shape of the blast radius. Is it one Pod or all of them? One node or the whole fleet? One Service or many? Restart counts and ages separate a fast crash loop from a slow leak. You look here first because scope determines strategy, one broken Pod is a Pod problem; every Pod on node 3 broken is a node problem, and you'd waste the whole incident debugging the Pod.
Autopsy the worst single object (describe, read the Events). Pick the most broken object the sweep found and read its events bottom up. This is second because it converts a phase (Pending, CrashLoopBackOff) into a reason (, OOMKilled). The reason names the layer. You do not theorize before you've read the events, they usually just tell you.
Get the app's own account (logs, and if it's crashing). Third, because now you know whether the fault is Kubernetes side (scheduling, probes, resources, you're done reading logs) or app side (the events say the container exited non zero and you need to know why). For a crash loop, is the only source that survived the death. If the events already pinned it to a scheduling or resource cause, you may skip this entirely.
Correlate in time if scope is wide (, sorted). If step 1 showed multiple objects failing, a chronological, cross object event stream reveals the single upstream action, a node going NotReady, an eviction storm, a scale event, that per object autopsies made look like many separate bugs. This is why order matters: doing this before the sweep would drown you; doing it after you know the scope makes it surgical.

The through line: scope becomes reason becomes source becomes correlation. You never skip to logs or theories before you know how big the fire is and what the cluster already told you about it.

Localizing the fault.

The search space in a cluster is layered, pod, controller, service, scheduler, node, control plane, and localization is about cutting that stack in half with one decisive test rather than crawling it a rung at a time.
Split app layer from platform layer with one exec. The sharpest cut in cluster debugging: exec into the Pod and test the thing from inside. If the app can resolve its dependency's DNS and open the connection from within its own Pod, the platform networking is fine and the bug is in the app or its config, you've eliminated half the stack. If it can't, the app is blameless and you're now hunting Service selectors, endpoints, DNS, or NetworkPolicy. One command, half the space gone.
Split Service from Pods by reading endpoints. When a Service fails, is a binary fork. Empty list becomes the problem is upstream of networking entirely: no Pod is ready, so it's a selector mismatch or a readiness failure, and you go debug Pods. Populated list becomes the Pods are fine and ready, so the problem is downstream: DNS, policy, or the client. You never have to guess which side of the Service the fault is on.
Split Pod from node by pivoting on placement. Take the failing Pods from your and ask: are they all on one node? If yes, that machine, pressure conditions, taints, allocatable exhaustion, and you've collapsed a dozen Pod investigations into one node investigation. If they're spread evenly across nodes, the node is exonerated and the fault is in the workload definition itself.
Split "my change" from "the world changed" by revision and time. Line up the incident's start time against and the sorted event stream. If the degradation begins at a rollout's timestamp, bisect there, compare the new revision's template against the previous good one, field by field. If nothing deployed near the start time, stop looking at your Deployment and look at the environment: a node, a dependency, a cert, a quota.
Split config from code with a from inside check. When an app misbehaves on boot, exec in and read the actual env vars and the actual contents of mounted Secret/ConfigMap files. If what the process can see differs from what the YAML says, it's a config/mount/key name bug and you never need to touch the code. If the config is correct at the point of consumption, it's the code.

The hard bugs.

Every domain has its nightmares, the bugs that resist the ordered method and need a specific corner. These are Kubernetes'.
The self inflicted CrashLoopBackOff (probe, not app). The classic heisenbug: the app is completely healthy but a liveness probe with too short a timeout or too few retries kills it during a slow moment, GC pause, cold cache, a heavy first request, and the restart makes the next startup slower, which trips the probe again. It looks exactly like an app crash. Corner it by reading logs (if the app exited cleanly with no error, suspect the probe immediately), checking the exit reason in describe (probe kills look different from app panics), and testing the probe endpoint by hand via exec while the app is under load. The fix is loosening the liveness timing or adding a startup probe, not touching the app.
The empty endpoints outage where everything says "Running." Every Pod is Running, the Deployment is happy, and the Service serves nothing, because "Running" is not "Ready," and a Service only routes to ready endpoints. A readiness probe pointing at the wrong path/port, or a selector that doesn't match the Pod labels, produces a total outage in which every object looks green. Corner it by making a reflex the instant a Service fails: an empty list here, next to a wall of Running Pods, is the unmistakable signature, and it points you straight at readiness or the selector instead of down a networking rabbit hole.
The node pressure cascade masquerading as many bugs. One node runs low on memory; the kubelet starts evicting its lowest QoS Pods; those Pods reschedule onto other nodes, spiking their pressure; readiness flaps as things move; and now half a dozen Services look independently sick. Corner it by resisting the per object view, sort events by time and watch for the first Evicted/NodePressure/NotReady event, then describe that node. The cascade always has a single origin node and a single first event; find them and the dozen symptoms collapse into one fix.
The intermittent failure from a partial rollout or one bad replica. Requests fail roughly one time in N because one replica out of N is broken, a Pod that came up on a bad node, missed a config, or is the sole survivor of a half finished rollout. Averages and single Pod logs hide it because most Pods are fine. Corner it by tailing all replicas together by label selector with per Pod prefixes, so the one misbehaving replica stands out against its healthy siblings, and by checking whether a rollout is stuck mid way (old and new revision Pods coexisting) via and get on the ReplicaSets.
The rollback that didn't actually roll back. The deploy broke the system, you, the Pods revert to the old image, and the incident continues, because the bad version already ran a database migration, drained a queue, or mutated external state that reverting the Pod template does nothing to restore. Corner it by separating "the workload is back on the old version" (which undo guarantees) from "the system is back to the old behavior" (which it does not). The instant a rollback doesn't fix things, stop trusting the Deployment as the boundary and hunt the external side effect the old version left behind.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confidently debugging the wrong layer.
ImagePullBackOff looks like a broken image; it's usually access or a typo. The image is fine far more often than not, the real cause is a misspelled tag, a private registry with a missing or wrong imagePullSecret, or a rate limited registry. Don't go rebuild the image; read the describe event, which names the actual pull error.
"All Pods are Running" is taken as "the app is healthy." Running is a lifecycle phase, not a health verdict. Pods can be Running and failing readiness, throttled to uselessness, or serving errors. Never let a green end an investigation, check readiness and endpoints.
OOMKilled gets blamed on a memory leak; often it's a limit set too low. Exit 137 sends everyone hunting a leak, but frequently the app's normal working set simply exceeds a limit someone guessed. Read top and the actual usage curve before you assume the code is wrong, the fix may be a correct limit, not a code change.
A Service "not working" is assumed to be a networking problem. Most Service failures are not network faults, they're empty endpoints from a bad selector or failing readiness, i.e. an upstream Pod/label problem wearing a networking costume. Check endpoints before you touch DNS, kube proxy, or NetworkPolicy.
The Ingress "doesn't route," so people debug the rules. An Ingress object is inert declarative intent; if no Ingress controller is installed and running, the rules do nothing no matter how correct they are. First confirm a controller exists, many first Ingress failures are a missing controller, not a bad rule.
The most recently deployed service gets blamed for a shared layer outage. When a cluster wide dependency (DNS, a node, an admission webhook, a cert) breaks, the team that deployed last assumes it's their change. Check the timeline and scope first: a failure hitting many unrelated Services at once is almost never any single team's deploy.

When to stop debugging.

The senior instinct that most separates staff from mid level here is knowing that root cause is not the goal during an incident, restored service is. Kubernetes makes stabilizing cheap, which changes the math on when to stop investigating.

Stop and stabilize when the clock, not the mystery, is the priority. If users are impaired and a safe reversal exists, take it before you understand the bug. Concretely: if the incident began at a deploy, first and diagnose the reverted to good version at leisure. If a single node is the origin of a cascade, cordon it (stop new Pods scheduling there) and drain it so its Pods reschedule onto healthy machines, you've removed the fault without knowing precisely why the node went bad. If an autoscaler or a bad config is thrashing, pin the replica count or revert the config to a known good value. The judgment call is simple: do you have a safe, fast lever that ends user pain? If yes, pull it now; curiosity waits.

But preserve evidence while you stabilize, because Kubernetes destroys it by default. This is the part that separates a clean mitigation from one that erases its own cause. Before you undo a rollout or drain a node, both of which delete Pods, capture the evidence those Pods hold: pull the and current logs of the failing Pods, describe them and the node to snapshot their events and conditions while events still exist (remember the one hour GC window), and the broken objects to freeze their full status. When draining a node, cordon it first and grab its describe output before the drain scatters the evidence. A staff engineer rolls back and then still has everything needed for the post incident root cause, because they spent ninety seconds saving the wreckage before clearing the road.

And know when to keep going. If there's no safe lever, the fault predates any deploy, or a rollback would make things worse via external side effects, then stabilizing is root causing, and you stay in the ordered method until you find the layer to intervene on. The skill is telling the two situations apart quickly, not defaulting to either.

See also.
Tools, the instruments this playbook wields, each with its blind spot
Concepts ladder, the ten rung model the failures above map onto
L06: health probes and self healing, the probe failures that cause the hardest bugs here
L09: rbac, security context, and the operational model, reading Pod phases and events as a system
Incident Response, the mitigate first discipline this section leans on
SRE & Reliability Engineering, evidence, blast radius, and stabilization as practice
Docker, the container layer beneath every Pod failure


Part 16. Tools.

Kubernetes: Tools.
The staff engineer's instrument panel for reading a cluster as a running system, what each instrument answers, the one power move that separates the operator from the tutorial follower, and the blind spot that will lie to you if you trust it alone.

A cluster is a distributed control loop you cannot see directly. Every tool below is a different lens onto the same underlying truth, the API server's view of desired versus actual state, and the skill is knowing which lens shows the fault and which lens is quietly hiding it. None of these is exotic; the difference between a junior and a staff operator is not the tools they own but the order they reach for them and the moment they stop trusting one.

The toolbox at a glance.

Core tools, deeply., the situational awareness sweep.

What it is. The read of the API server's object list: names, phases, ages, restart counts, ready ratios.

How a staff engineer actually uses it. Not one namespace at a time, you sweep. You scan restart counts and AGE columns together, because a Pod with 40 restarts and an age of six minutes is a fast crash loop, while 40 restarts over nine days is a slow memory leak, and those are two completely different investigations. You reach past the default columns with to see which node each Pod is on, because "all the broken Pods are on one node" is a diagnosis that never shows up in the default view. When you want the whole truth of an object you pull and read the status block, not just the spec.

Power move. Run get with on the relevant objects in one pane while you make a change in another. You stop guessing whether reconciliation happened and start watching the control loop move, Pods going Pending becomes ContainerCreating becomes Running, or stalling and telling you exactly where.

Blind spot. get shows you the current snapshot and almost nothing about why. A Pod sitting in Pending looks identical whether it's unschedulable forever or about to schedule in two seconds. get never explains causes, the moment you ask "why," you've outgrown it and need describe or events., the single object autopsy.

What it is. A human formatted dossier on one object: its spec highlights, its live conditions, and, the part that matters, the recent events the cluster recorded about that object.

How a staff engineer actually uses it. You scroll straight to the section at the bottom first. That's where FailedScheduling, Unhealthy (a failing probe), BackOff, FailedMount, and image pull errors live, in plain language with reasons. For a Pending Pod, describe tells you whether it's insufficient CPU/memory, an untolerated taint, or an unbindable volume, the three usual suspects, without you guessing. For a CrashLoopBackOff, describe shows the last state, exit code, and reason (was it OOMKilled at 137, or an app level non zero exit?).

Power move. when you suspect the node, not the Pod. It shows allocatable vs. allocated resources, active taints, memory/disk/PID pressure conditions, and which Pods it's carrying, this is how you catch a node that's quietly refusing new Pods because it's out of allocatable memory even though it looks healthy in.

Blind spot. Events are retained for roughly an hour by default and then garbage collected. Describe an object more than an hour after the interesting thing happened and the section is empty and useless, the failure is invisible even though the object is still broken. For anything past that window you need real logs or a persisted event store., the cluster's flight recorder.

What it is. The stream of things the control plane and kubelets did, across objects, that describe only shows you one object's slice of.

How a staff engineer actually uses it. You sort it by time ( or by creation timestamp) because the default ordering is not chronological and will mislead you. Cross object is the whole point: when three Services degrade at once, per object describe makes it look like three unrelated bugs, but the sorted event stream reveals the single node pressure or scheduling storm underneath. You filter to a namespace or a field selector to cut the noise.

Power move. Watch events live  during a deploy or a node drain. You see readiness gates flip, evictions fire, and rescheduling happen in real time, the difference between "the rollout is stuck" and "the rollout is fine, one Pod is slow to pass readiness" becomes obvious instead of a guess.

Blind spot. Same one hour retention as describe's events, plus events can be dropped under load, a burst of activity can lose exactly the event you needed. Events are a hint, not an audit log. Never conclude "it didn't happen" from an absent event., the application's own testimony.

What it is. Stdout/stderr from a container. The app's own account of what it was doing.

How a staff engineer actually uses it. The reflex that marks experience is. In a crash loop the current container is fresh and boring; the crash happened in the instance that already died, and is the only way to read its dying words. You use to follow live during a reproduction, to scope to the incident window, and on a multi container Pod you always name the container  rather than trusting the default, the sidecar's logs and the app's logs are different stories.

Power move. When many Pods back one Deployment, tail them together by label selector  so you read the fleet's behavior as one stream and catch the one replica that's misbehaving instead of eyeballing them one at a time.

Blind spot. Logs only exist while the Pod's log files do. Once a Pod is deleted, including by the very controller that replaced it during a rollout, its logs are gone unless you shipped them off box. gets you one generation back and no further. If the app logs nothing on the failure path, logs is silent even though the app is the culprit. This is exactly why the "setup that pays rent" section exists., standing inside the container.

What it is. A command (usually a shell) run inside a live container, in its exact network namespace, filesystem, and environment.

How a staff engineer actually uses it. You use it to answer questions that only make sense from inside: can this Pod resolve its database's Service DNS name? Can it actually open a TCP connection to that endpoint, or is a NetworkPolicy silently dropping it? Are the env vars and mounted Secret files what you think they are, or did the ConfigMap key name not match? Exec turns "the config looks right in the YAML" into "the config is right where the process reads it."

Power move. Exec into the app's own container to test reachability rather than spinning up a fresh debug Pod, because the app's Pod has the real ServiceAccount, the real NetworkPolicy scope, and the real DNS search path. A connection that works from a random debug Pod but fails from the app Pod is a policy/identity bug you'd never see from the wrong vantage point.

Blind spot. Exec needs a shell and tools in the image. Modern hardened images (distroless, scratch) have neither, and a crash looping container has no running process to exec into at all. In both cases exec is simply unavailable, that's the gap fills., the deploy's control surface.

What it is. Status, history, pause/resume, and undo for a Deployment's progressive rollout.

How a staff engineer actually uses it. is your gate, it blocks until the new revision is fully ready or reports that it's stuck, so you know whether a deploy actually landed instead of assuming. When a deploy goes bad, returns to the previous revision in one move, and staff level instinct is to undo first and diagnose after when users are hurting (see the debugging guide's stop debugging section). and pause/resume let you stage a canary like hold.

Power move. before you start, apply your change, watch one new Pod come up healthy, then. You've turned an all at once deploy into a manual canary using nothing but the built in tool, a broken image reveals itself on Pod one instead of on the whole fleet.

Blind spot. Rollback restores the Pod template (image, env, resources). It does not roll back anything the old version did to the outside world, database migrations, mutated external state, drained queues. "Undo" on a Deployment is not "undo" on your system. And its revision history is capped (revisionHistoryLimit), so an old revision you wanted may already be pruned., live resource truth.

What it is. Real time CPU and memory usage per Pod or node, served by metrics server.

How a staff engineer actually uses it. You reach for it whenever the story involves throttling, OOMKills, or an autoscaler that's behaving strangely. against the container's configured requests/limits tells you whether an app is pinned at its CPU limit (and therefore throttled, and therefore slow but not crashing) or creeping toward its memory limit (and therefore about to be OOMKilled). It's how you tell "the app is slow because it's CPU starved" from "the app is slow because of a bug."

Power move. Read top numbers next to the requests/limits from the manifest, not in isolation. Usage of 300m means nothing until you know the limit is 350m (throttling imminent) versus 2000m (plenty of headroom, look elsewhere).

Blind spot. It requires metrics server installed and healthy, it's a coarse 15 second resolution snapshot, and it will completely miss a sub second spike that's enough to trip a limit or an OOMKill. A clean top does not prove there was no spike. For that you need real time series metrics., the RBAC oracle.

What it is. A direct yes/no on whether a subject may perform a verb on a resource.

How a staff engineer actually uses it. Two ways. Reactively, to diagnose a "forbidden" error by asking the API server exactly what a ServiceAccount can and can't do. Proactively, the staff move, to verify least privilege before shipping: impersonate the ServiceAccount  and confirm it can do the one thing it needs and is denied everything else. You prove the boundary instead of hoping.

Power move. dumps the full effective permission set of a subject in one call, collapsing a tangle of Roles, ClusterRoles, and Bindings into the actual answer, the fastest way to catch an over broad grant hiding in an inherited ClusterRole.

Blind spot. It only answers RBAC. A request can pass RBAC and still be rejected by an admission controller (Pod Security, a policy engine, a validating webhook) or blocked at the network layer. says "you're allowed" while the action still fails downstream for a reason it can't see.

Choosing under pressure.

The domain has a handful of recurring shapes. Match the shape, reach for the right first instrument, and you skip the flailing.
A Pod won't run (Pending, CrashLoopBackOff, ImagePullBackOff). describe the Pod first, its events name the cause directly (unschedulable, bad image, failing probe). Only for CrashLoopBackOff do you then go to, because there the app died and describe just tells you it keeps dying, not why.
The Service is up but requests fail or hang. Skip the Pods and check (or EndpointSlices) for that Service first. An empty endpoint list means no Pod is ready, the selector doesn't match, or readiness is failing, and that's a completely different fix than a networking problem. Only if endpoints are correctly populated do you move to exec testing DNS and connectivity.
A deploy made things worse. to confirm what state the rollout is actually in, then, if users are impacted, before you root cause. Stabilize, then investigate on the restored version.
Something degraded and nothing was obviously deployed. Sorted across the namespace first, to find the cluster side action (an eviction, a node going NotReady, a scale event) that a per object view fragments into noise. Then if the events point at node pressure.

Setup that pays rent.

The staff move is refusing to let the incident be the first time you wish you had an instrument. Everything here is configured before you need it, because the failures above are exactly the ones that erase their own evidence.
Ship logs off the node before you need. Container logs die with the Pod, and a rollout deletes the very Pod that failed. A cluster level log pipeline (a node level collector shipping to a searchable store) is the single highest leverage investment, it turns "the evidence is gone" into "search the incident window." Without it, half the tools above are racing a garbage collector.
Install metrics server and real time series metrics up front. and every HorizontalPodAutoscaler depend on metrics server even existing; CPU based autoscaling silently does nothing without it. And because top misses sub second spikes, a proper metrics stack scraping resource usage over time is what actually explains an OOMKill or a throttling event after the fact.
Make Pods self report health honestly, in advance. Liveness, readiness, and startup probes are not just self healing, they're your primary diagnostic signal. A Pod with a correct readiness probe tells you via endpoints and events when it can't serve; a Pod without one fails silently and hands you an unsolvable intermittent error mystery. Getting probes right (see L06) is instrumenting the cluster to explain itself.
Set resource requests and limits deliberately, everywhere. They're not only about scheduling, they're the reference line that makes interpretable and the input that decides QoS class and eviction order. A Pod with no requests/limits is a Pod whose resource behavior you cannot reason about during an incident.
Persist events, or accept a one hour memory. Events garbage collect in about an hour. If your incidents routinely get investigated later than that, forward events into your metrics/logging backend so the flight recorder outlives the flight.
Pre stage least privilege access and verify it with. RBAC configured under incident pressure is RBAC configured wrong, either too broad (a security hole) or too narrow (you can't act). Define ServiceAccount and human roles ahead of time and prove them with while it's calm.

See also.
Debugging at Staff Level, how to actually use these instruments when it's on fire
Concepts ladder, the ten rung model these tools operate on
Dictionary, every term used above, defined
Docker, the container layer underneath every Pod
SRE & Reliability Engineering, the operational discipline this plugs into


Part 17. Dictionary.

Kubernetes, Container Orchestration, Dictionary.

Every term used across the ten rung ladder, defined in plain English and listed roughly alphabetically.
Admission control: A stage in the API server pipeline that runs after authentication and authorization but before an object is persisted to etcd. Admission controllers can reject or mutate objects; Pod Security admission is the built in controller that enforces privileged, baseline, or restricted security standards at the namespace level.
Affinity / Anti affinity: Scheduling rules that attract Pods toward or repel them from certain nodes or other Pods. Rules can be required (hard constraints that must be satisfied) or preferred (soft hints the scheduler tries to honour); used to co locate related workloads or spread replicas across nodes and failure zones.
API server: The single front door to the cluster. Every component, tool, and user communicates through it, it authenticates, authorizes, runs admission control, validates objects, and persists them to etcd. Nothing mutates cluster state without going through the API server.
apply (kubectl apply): The declarative command that submits a manifest to the cluster. If the object does not exist it is created; if it already exists the API server records the diff and the relevant controller reconciles actual state toward the new desired state.
Base64 (Secrets): The encoding Kubernetes uses for Secret data. Base64 is reversible obfuscation, not encryption, anyone with access to the object or to etcd can decode it trivially. Real protection requires encryption at rest plus tight RBAC on Secret objects.
BestEffort: The QoS class assigned to Pods that set no resource requests or limits on any container. These Pods are the first to be evicted when a node is under memory or CPU pressure because the cluster has no reservation to honour on their behalf.
Burstable: The QoS class for Pods that set requests below limits on at least one container. They can consume more than their reserved amount when capacity is available but are more vulnerable to eviction than Guaranteed Pods under node pressure.
Cluster: A set of machines, physical or virtual, that Kubernetes treats as a single logical system. A cluster comprises a control plane (the brain) and one or more worker nodes (the workhorses that run application Pods).
Cluster autoscaler: A component that adds or removes whole nodes from the cluster based on scheduling demand and node utilisation. It is distinct from the HorizontalPodAutoscaler, which changes replica counts without touching the underlying node pool.
ClusterIP: The default Service type. It exposes a stable virtual IP and DNS name reachable only from within the cluster, making it the standard choice for service to service communication that should never be directly accessible from outside.
ClusterRole / ClusterRoleBinding: RBAC objects that operate across the entire cluster rather than within a single namespace. A ClusterRole defines a set of allowed verbs on resources; a ClusterRoleBinding attaches that role to one or more subjects (users, groups, or ServiceAccounts).
CNI (Container Network Interface): The plugin standard that provides the Pod network. A CNI plugin assigns IP addresses to Pods and establishes the routing needed for any Pod to reach any other Pod across nodes, regardless of which physical host they sit on.
ConfigMap: An API object for storing non sensitive configuration as key value pairs or file like data. ConfigMap contents can be injected into containers as environment variables or mounted as files, decoupling configuration from container images.
Container runtime (CRI): The software on each node that actually starts and stops containers, accessed by the kubelet through the Container Runtime Interface. Common implementations include containerd and CRI O; Docker Engine can also serve this role through a shim.
Control plane: The set of components, API server, etcd, scheduler, and controller manager, that collectively store desired state and drive the cluster toward it. The control plane makes all scheduling and reconciliation decisions; worker nodes execute them.
Controller manager: The control plane process that runs the reconciliation loops for built in resource types such as Deployments, ReplicaSets, Services, and Jobs. Each controller watches for drift between desired and actual state and takes corrective action.
CrashLoopBackOff: A Pod status indicating that a container is repeatedly crashing shortly after starting, so the kubelet is restarting it with exponentially increasing delays. It signals an application level failure; the first debugging step is on the crashing container.
CSI (Container Storage Interface): The plugin standard that lets external storage systems (cloud block storage, NFS, distributed file systems) provision and attach volumes to Pods in a portable way, without requiring storage specific code in the Kubernetes core.
Declarative model: The operating principle underpinning Kubernetes: you write a manifest describing the desired end state, submit it, and the system continuously reconciles actual state toward it. You do not issue imperative start/stop commands; you update desired state and let controllers react.
Deployment: The primary controller for stateless application workloads. A Deployment owns a Pod template and manages a ReplicaSet that keeps the desired number of replicas running. It also orchestrates rolling updates and maintains a revision history for rollbacks.
describe (kubectl describe): A command that prints a detailed view of an object, its spec, status, and, crucially, its recent events. Events are usually the fastest path to understanding why a Pod is stuck in Pending, why a probe is failing, or why a rollout has stalled.
DNS (in cluster): The cluster internal name resolution service. Every Service gets a stable DNS name following the pattern, letting workloads discover and reach each other by name rather than by the ephemeral IPs of individual Pods.
Endpoints / EndpointSlices: The dynamically maintained list of IP addresses and ports backing a Service. The controller updates this list continuously based on the Service's label selector and readiness probe results, so the Service only routes to healthy Pods.
etcd: The consistent, distributed key value store that is the sole source of truth for all cluster state. Every object you create lives in etcd. Its integrity, availability, and backup are the foundation of cluster disaster recovery.
Eviction: The act of terminating one or more Pods to reclaim resources on a node that is under memory or disk pressure. Eviction order is governed by QoS class: BestEffort Pods are evicted first, then Burstable, and Guaranteed last.
Evicted: A Pod status indicating the node terminated the Pod to reclaim resources. The event log on the Pod will show the resource that triggered it (e.g. memory pressure, ephemeral storage exceeded).
exec (kubectl exec): A command that runs a process inside a running container, most often an interactive shell. Useful for inspecting the filesystem, testing network connectivity from inside the Pod's network namespace, or interrogating a running application.
Gateway API: The evolving, role oriented successor to the Ingress API for configuring HTTP and other traffic routing into and within the cluster. It separates concerns across infrastructure provider, cluster operator, and application developer roles; feature maturity and availability vary by implementation, so check current documentation.
GitOps: A delivery model in which a Git repository is the authoritative source of truth for declarative cluster state. An agent (such as Argo CD or Flux) continuously reconciles the cluster to match the repository, making Git history the audit trail for every change.
Guaranteed: The highest QoS class, assigned to Pods where every container has requests equal to limits for both CPU and memory. Guaranteed Pods are the last to be evicted under node resource pressure and receive the most predictable performance.
HorizontalPodAutoscaler (HPA): A controller that watches a workload's metrics and adjusts its replica count up or down to meet a target. CPU utilisation relative to requests is the most common metric; accurate resource requests are a prerequisite for correct autoscaling behaviour.
ImagePullBackOff: A Pod status indicating the container image could not be pulled, typically because the image name or tag is wrong, registry credentials are missing or expired, or the registry is unreachable. The kubelet retries with exponential backoff.
Ingress: An API object declaring host and path based HTTP routing rules and TLS termination across one or more Services. An Ingress object is inert on its own; it requires an Ingress controller running in the cluster to read and enact its rules.
Ingress controller: The running component that watches Ingress objects and translates them into actual load balancer or proxy configuration. Common implementations include NGINX based controllers and cloud provider native ones; the choice is separate from creating Ingress objects.
Init container: A container defined in a Pod spec that runs to completion before any of the Pod's main (app) containers start. Init containers are used for setup tasks such as populating a shared volume, running a schema migration, or waiting for a dependency to become available.
kubectl: The command line client for the Kubernetes API server. It authenticates using kubeconfig credentials and lets you apply manifests, inspect objects, exec into containers, view logs, and perform operational tasks against the cluster.
kubelet: The agent that runs on every worker node. It watches the API server for Pods assigned to its node, instructs the container runtime to start or stop containers, runs health probes, and reports Pod and node status back to the control plane.
kube proxy: The node level component that programs network rules (via iptables, IPVS, or eBPF based successors) so that traffic destined for a Service's virtual IP is correctly forwarded to one of its backing Pod IPs.
Label / Selector: Labels are arbitrary key value tags attached to any Kubernetes object. Selectors are queries that match objects by their labels. This is the primary loose coupling mechanism: Services find their Pods, and controllers find the objects they manage, entirely through label selectors.
Limit: The ceiling on how much CPU or memory a container may consume. A container that tries to exceed its CPU limit is throttled; one that exceeds its memory limit is killed by the kernel's out of memory handler and appears with the OOMKilled status.
Liveness probe: A periodic health check run by the kubelet. When it fails enough consecutive times, the kubelet restarts the container. It is intended for detecting wedged processes that are running but unable to make progress, not for detecting unreadiness.
LoadBalancer (Service type): A Service type that requests the underlying cloud provider to create an external load balancer pointing at the Service's NodePort. It is the standard way to expose a workload to internet traffic on cloud managed clusters.
Managed Kubernetes: A cloud provider offering (such as EKS, GKE, or AKS) in which the provider operates the control plane, handles upgrades, and absorbs much of the operational complexity. The common default for most teams over self managing the full stack.
Manifest: A YAML (or JSON) file that declares the desired state of a Kubernetes object. Manifests are submitted to the cluster via and should be committed to version control as the authoritative description of what should be running.
maxSurge / maxUnavailable: Fields in a Deployment's rolling update strategy that control how aggressively Pods are replaced. maxSurge allows extra Pods above the desired count; maxUnavailable permits some replicas to be down. Tuning these balances rollout speed against available capacity.
Metrics server: A cluster add on that collects CPU and memory usage from kubelets and exposes an aggregated API. It is required for to work and for the HorizontalPodAutoscaler to act on CPU or memory metrics.
Namespace: A logical partition within a cluster that scopes object names, access control policies, and resource quotas. Teams, environments (dev/staging/prod), or applications are common partitioning strategies; some cluster scoped resources such as nodes exist outside namespaces.
Node: A worker machine, physical or virtual, that runs application Pods. Each node carries the kubelet, kube proxy, a container runtime, and the underlying OS. The scheduler decides which node each Pod lands on.
NodePort: A Service type that opens a fixed port (in the 30000, 32767 range by default) on every node in the cluster, forwarding traffic to the Service. Mostly used in development or bare metal environments, or as the underlying mechanism beneath a LoadBalancer Service.
OOMKilled: A container termination reason indicating the kernel's out of memory handler killed the process because it exceeded its memory limit. Repeated OOMKills indicate the memory limit is set too low or the application has a memory leak.
Operational model: The discipline of running a Kubernetes cluster as a live production system, reading Pod phases and events to diagnose problems, handling graceful termination correctly, managing disruption budgets, and maintaining availability through upgrades and failures.
Pending: A Pod phase meaning the cluster has accepted the Pod but it has not yet been fully scheduled or started. Common causes include no node satisfying resource requests or affinity constraints, an image pull not yet started, or an init container still running.
Pod: The smallest deployable unit in Kubernetes. A Pod wraps one or more tightly coupled containers that share a network namespace (and thus a localhost and port space) and can share storage volumes. A bare Pod is mortal, if it dies it is not replaced without a controller.
Pod phase: The high level lifecycle state of a Pod as reported by the kubelet: Pending (accepted but not running), Running (at least one container is up), Succeeded (all containers exited with code 0), Failed (at least one container exited non zero), or Unknown (node communication lost).
Pod Security admission: The built in admission controller that enforces one of three security profiles, privileged (unrestricted), baseline (prevents known privilege escalations), or restricted (heavily hardened), on all Pods created in a namespace, based on labels set on that namespace.
PodDisruptionBudget (PDB): An object that limits how many replicas of a workload can be voluntarily taken down at the same time during planned operations such as node drains or cluster upgrades. It prevents a rolling maintenance window from accidentally eliminating all replicas of a critical service.
preStop hook: A lifecycle hook that runs inside a container just before the kubelet sends SIGTERM. It gives the application time to drain in flight connections or deregister from upstream systems before the termination signal arrives, enabling cleaner graceful shutdown.
Probe: A configurable health check the kubelet performs against a running container. The three kinds, liveness, readiness, and startup, can use an HTTP GET, a TCP connection, or an arbitrary command as the check mechanism.
QoS class: The Quality of Service classification Kubernetes derives from a Pod's resource requests and limits. The three classes, Guaranteed, Burstable, and BestEffort, determine the eviction priority order when a node runs low on resources.
RBAC (Role Based Access Control): The authorization system Kubernetes uses to control who can do what. It is built from Roles or ClusterRoles (sets of allowed verbs on resource types) bound to subjects (users, groups, or ServiceAccounts) via RoleBindings or ClusterRoleBindings.
Readiness probe: A periodic health check that, when it fails, removes the Pod from its Services' endpoint lists without restarting the container. This gates traffic away from Pods that are starting up, temporarily overloaded, or waiting for a dependency, without triggering unnecessary restarts.
Reconciliation loop: The continuous control loop in which a controller compares the desired state stored in etcd against the observed state of real objects and takes whatever actions are necessary to close the gap. This loop is what makes Kubernetes self healing.
Replica: One of the identical Pod instances that a controller maintains. Replicas are intended to be interchangeable, treated as cattle rather than pets, and receive new IPs each time they are recreated, which is why stable naming requires a Service or StatefulSet.
ReplicaSet: The controller that ensures a specified number of Pods matching a label selector are running at all times. If a Pod dies, the ReplicaSet creates a replacement. Deployments manage ReplicaSets, so you rarely interact with ReplicaSets directly.
Request: The amount of CPU or memory reserved for a container. The scheduler uses requests to decide which node has room for a Pod, and the HPA uses CPU requests as the denominator when calculating utilisation. Setting accurate requests is fundamental to healthy scheduling and autoscaling.
Resource quota: A namespace level policy object that caps the total CPU, memory, or object counts that all workloads in that namespace may consume together. It prevents one team or application from starving others on a shared cluster.
Role / RoleBinding: RBAC objects scoped to a single namespace. A Role defines a set of allowed verbs on named resource types within that namespace; a RoleBinding attaches the Role to one or more subjects. For cross namespace or cluster scoped resources, use ClusterRole/ClusterRoleBinding instead.
Rollback (rollout undo): The operation of reverting a Deployment to a previous revision stored in its rollout history, executed via. Because the history stores complete Pod template snapshots, a rollback is immediate and does not require re running a pipeline.
Rolling update: The default Deployment update strategy. It replaces old Pods with new ones gradually, creating new replicas and only terminating old ones once the new ones pass their readiness probes. A broken new version stalls the rollout rather than replacing all healthy replicas at once.
Scheduler: The control plane component responsible for assigning newly created Pods to nodes. It first filters nodes to those that satisfy the Pod's resource requests, taints/tolerations, and affinity rules, then scores the remaining candidates and selects the best fit.
Secret: An API object for storing sensitive values such as passwords, tokens, and TLS certificates. Like ConfigMaps, Secrets can be injected as environment variables or mounted as files. They are base64 encoded by default, not encrypted; encryption at rest and tight RBAC are needed to provide real protection.
securityContext: A block in a Pod or container spec that configures security related settings: running as a non root user, dropping Linux capabilities, making the root filesystem read only, and disallowing privilege escalation. Hardening securityContext is the primary lever for reducing a container's blast radius.
Self healing: The emergent behaviour that results from reconciliation loops running continuously. When a Pod crashes, a ReplicaSet replaces it; when a node fails, its Pods are rescheduled elsewhere; when a container wedges, liveness probes trigger a restart, all without manual intervention.
Service: An object that provides a stable virtual IP, port, and DNS name in front of a dynamic set of Pods selected by a label selector. Services abstract away the churn of individual Pod IPs, load balance traffic across healthy backends, and are the standard way workloads discover and reach each other.
ServiceAccount: The identity that a Pod presents when authenticating to the Kubernetes API server. RBAC permissions are granted to ServiceAccounts rather than to users, allowing fine grained control over what each workload is allowed to read or modify in the cluster.
Sidecar: A secondary container co located in a Pod alongside the main application container. Because they share the same network namespace, sidecars are used for concerns that are orthogonal to app logic, log shipping, metrics scraping, service mesh proxies, without modifying the app image.
Startup probe: A health check that runs only during container initialisation. While the startup probe is active, liveness probes are suppressed, preventing the kubelet from restarting a slow booting application before it has had time to become ready.
StatefulSet / DaemonSet: Sibling controllers to Deployment. StatefulSet is designed for stateful workloads that need stable network identities and persistent storage per replica. DaemonSet ensures exactly one Pod runs on every (or a selected subset of) nodes, used for per node infrastructure like log collectors and monitoring agents.
Taint / Toleration: A taint placed on a node repels all Pods that do not carry a matching toleration, letting operators reserve nodes for specific workloads (GPU pools, dedicated tenants). The NoSchedule effect prevents new Pods; NoExecute also evicts existing ones that lack the toleration.
terminationGracePeriodSeconds: The duration the kubelet waits between sending SIGTERM to a container and sending the final SIGKILL. During this window the application should stop accepting new work, finish in flight requests, and exit cleanly. The default is 30 seconds; long running jobs may need a larger value.
TLS termination: The practice of decrypting HTTPS traffic at the Ingress controller so that backend Services receive plain HTTP. The Ingress object references a Kubernetes Secret holding the TLS certificate and private key, and the controller handles the TLS handshake on behalf of all backends.
VerticalPodAutoscaler (VPA): A component that analyses historical resource usage and recommends or automatically adjusts a Pod's CPU and memory requests and limits over time. It complements the HPA but operates on a different axis, right sizing individual Pods rather than changing replica counts.
Worker node: A machine in the cluster whose job is to run application Pods, as opposed to hosting control plane components. Each worker node runs the kubelet, kube proxy, and a container runtime. See also: Node.
YAML: The human readable serialization format used to write Kubernetes manifests. YAML's indentation based structure maps naturally to the nested spec/status objects Kubernetes uses, and its support for multi document files makes it convenient for grouping related resources in one file.
