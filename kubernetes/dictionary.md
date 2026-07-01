# Kubernetes — Container Orchestration — Dictionary

Every term used across the ten-rung ladder, defined in plain English and listed roughly alphabetically.

---

- **Admission control**: A stage in the API server pipeline that runs after authentication and authorization but before an object is persisted to etcd. Admission controllers can reject or mutate objects; Pod Security admission is the built-in controller that enforces privileged, baseline, or restricted security standards at the namespace level.

- **Affinity / Anti-affinity**: Scheduling rules that attract Pods toward or repel them from certain nodes or other Pods. Rules can be required (hard constraints that must be satisfied) or preferred (soft hints the scheduler tries to honour); used to co-locate related workloads or spread replicas across nodes and failure zones.

- **API server**: The single front door to the cluster. Every component, tool, and user communicates through it — it authenticates, authorizes, runs admission control, validates objects, and persists them to etcd. Nothing mutates cluster state without going through the API server.

- **apply (kubectl apply)**: The declarative command that submits a manifest to the cluster. If the object does not exist it is created; if it already exists the API server records the diff and the relevant controller reconciles actual state toward the new desired state.

- **Base64 (Secrets)**: The encoding Kubernetes uses for Secret data. Base64 is reversible obfuscation, not encryption — anyone with access to the object or to etcd can decode it trivially. Real protection requires encryption at rest plus tight RBAC on Secret objects.

- **BestEffort**: The QoS class assigned to Pods that set no resource requests or limits on any container. These Pods are the first to be evicted when a node is under memory or CPU pressure because the cluster has no reservation to honour on their behalf.

- **Burstable**: The QoS class for Pods that set requests below limits on at least one container. They can consume more than their reserved amount when capacity is available but are more vulnerable to eviction than Guaranteed Pods under node pressure.

- **Cluster**: A set of machines — physical or virtual — that Kubernetes treats as a single logical system. A cluster comprises a control plane (the brain) and one or more worker nodes (the workhorses that run application Pods).

- **Cluster autoscaler**: A component that adds or removes whole nodes from the cluster based on scheduling demand and node utilisation. It is distinct from the HorizontalPodAutoscaler, which changes replica counts without touching the underlying node pool.

- **ClusterIP**: The default Service type. It exposes a stable virtual IP and DNS name reachable only from within the cluster, making it the standard choice for service-to-service communication that should never be directly accessible from outside.

- **ClusterRole / ClusterRoleBinding**: RBAC objects that operate across the entire cluster rather than within a single namespace. A ClusterRole defines a set of allowed verbs on resources; a ClusterRoleBinding attaches that role to one or more subjects (users, groups, or ServiceAccounts).

- **CNI (Container Network Interface)**: The plugin standard that provides the Pod network. A CNI plugin assigns IP addresses to Pods and establishes the routing needed for any Pod to reach any other Pod across nodes, regardless of which physical host they sit on.

- **ConfigMap**: An API object for storing non-sensitive configuration as key-value pairs or file-like data. ConfigMap contents can be injected into containers as environment variables or mounted as files, decoupling configuration from container images.

- **Container runtime (CRI)**: The software on each node that actually starts and stops containers, accessed by the kubelet through the Container Runtime Interface. Common implementations include containerd and CRI-O; Docker Engine can also serve this role through a shim.

- **Control plane**: The set of components — API server, etcd, scheduler, and controller-manager — that collectively store desired state and drive the cluster toward it. The control plane makes all scheduling and reconciliation decisions; worker nodes execute them.

- **Controller-manager**: The control-plane process that runs the reconciliation loops for built-in resource types such as Deployments, ReplicaSets, Services, and Jobs. Each controller watches for drift between desired and actual state and takes corrective action.

- **CrashLoopBackOff**: A Pod status indicating that a container is repeatedly crashing shortly after starting, so the kubelet is restarting it with exponentially increasing delays. It signals an application-level failure; the first debugging step is `kubectl logs` on the crashing container.

- **CSI (Container Storage Interface)**: The plugin standard that lets external storage systems (cloud block storage, NFS, distributed file systems) provision and attach volumes to Pods in a portable way, without requiring storage-specific code in the Kubernetes core.

- **Declarative model**: The operating principle underpinning Kubernetes: you write a manifest describing the desired end state, submit it, and the system continuously reconciles actual state toward it. You do not issue imperative start/stop commands; you update desired state and let controllers react.

- **Deployment**: The primary controller for stateless application workloads. A Deployment owns a Pod template and manages a ReplicaSet that keeps the desired number of replicas running. It also orchestrates rolling updates and maintains a revision history for rollbacks.

- **describe (kubectl describe)**: A command that prints a detailed view of an object — its spec, status, and, crucially, its recent events. Events are usually the fastest path to understanding why a Pod is stuck in Pending, why a probe is failing, or why a rollout has stalled.

- **DNS (in-cluster)**: The cluster-internal name resolution service. Every Service gets a stable DNS name following the pattern `<service>.<namespace>.svc.cluster.local`, letting workloads discover and reach each other by name rather than by the ephemeral IPs of individual Pods.

- **Endpoints / EndpointSlices**: The dynamically maintained list of IP addresses and ports backing a Service. The controller updates this list continuously based on the Service's label selector and readiness probe results, so the Service only routes to healthy Pods.

- **etcd**: The consistent, distributed key-value store that is the sole source of truth for all cluster state. Every object you create lives in etcd. Its integrity, availability, and backup are the foundation of cluster disaster recovery.

- **Eviction**: The act of terminating one or more Pods to reclaim resources on a node that is under memory or disk pressure. Eviction order is governed by QoS class: BestEffort Pods are evicted first, then Burstable, and Guaranteed last.

- **Evicted**: A Pod status indicating the node terminated the Pod to reclaim resources. The event log on the Pod will show the resource that triggered it (e.g. memory pressure, ephemeral storage exceeded).

- **exec (kubectl exec)**: A command that runs a process inside a running container — most often an interactive shell. Useful for inspecting the filesystem, testing network connectivity from inside the Pod's network namespace, or interrogating a running application.

- **Gateway API**: The evolving, role-oriented successor to the Ingress API for configuring HTTP and other traffic routing into and within the cluster. It separates concerns across infrastructure provider, cluster operator, and application developer roles; feature maturity and availability vary by implementation, so check current documentation.

- **GitOps**: A delivery model in which a Git repository is the authoritative source of truth for declarative cluster state. An agent (such as Argo CD or Flux) continuously reconciles the cluster to match the repository, making Git history the audit trail for every change.

- **Guaranteed**: The highest QoS class, assigned to Pods where every container has requests equal to limits for both CPU and memory. Guaranteed Pods are the last to be evicted under node resource pressure and receive the most predictable performance.

- **HorizontalPodAutoscaler (HPA)**: A controller that watches a workload's metrics and adjusts its replica count up or down to meet a target. CPU utilisation relative to requests is the most common metric; accurate resource requests are a prerequisite for correct autoscaling behaviour.

- **ImagePullBackOff**: A Pod status indicating the container image could not be pulled — typically because the image name or tag is wrong, registry credentials are missing or expired, or the registry is unreachable. The kubelet retries with exponential backoff.

- **Ingress**: An API object declaring host- and path-based HTTP routing rules and TLS termination across one or more Services. An Ingress object is inert on its own; it requires an Ingress controller running in the cluster to read and enact its rules.

- **Ingress controller**: The running component that watches Ingress objects and translates them into actual load-balancer or proxy configuration. Common implementations include NGINX-based controllers and cloud-provider-native ones; the choice is separate from creating Ingress objects.

- **Init container**: A container defined in a Pod spec that runs to completion before any of the Pod's main (app) containers start. Init containers are used for setup tasks such as populating a shared volume, running a schema migration, or waiting for a dependency to become available.

- **kubectl**: The command-line client for the Kubernetes API server. It authenticates using kubeconfig credentials and lets you apply manifests, inspect objects, exec into containers, view logs, and perform operational tasks against the cluster.

- **kubelet**: The agent that runs on every worker node. It watches the API server for Pods assigned to its node, instructs the container runtime to start or stop containers, runs health probes, and reports Pod and node status back to the control plane.

- **kube-proxy**: The node-level component that programs network rules (via iptables, IPVS, or eBPF-based successors) so that traffic destined for a Service's virtual IP is correctly forwarded to one of its backing Pod IPs.

- **Label / Selector**: Labels are arbitrary key-value tags attached to any Kubernetes object. Selectors are queries that match objects by their labels. This is the primary loose-coupling mechanism: Services find their Pods, and controllers find the objects they manage, entirely through label selectors.

- **Limit**: The ceiling on how much CPU or memory a container may consume. A container that tries to exceed its CPU limit is throttled; one that exceeds its memory limit is killed by the kernel's out-of-memory handler and appears with the OOMKilled status.

- **Liveness probe**: A periodic health check run by the kubelet. When it fails enough consecutive times, the kubelet restarts the container. It is intended for detecting wedged processes that are running but unable to make progress — not for detecting unreadiness.

- **LoadBalancer (Service type)**: A Service type that requests the underlying cloud provider to create an external load balancer pointing at the Service's NodePort. It is the standard way to expose a workload to internet traffic on cloud-managed clusters.

- **Managed Kubernetes**: A cloud-provider offering (such as EKS, GKE, or AKS) in which the provider operates the control plane, handles upgrades, and absorbs much of the operational complexity. The common default for most teams over self-managing the full stack.

- **Manifest**: A YAML (or JSON) file that declares the desired state of a Kubernetes object. Manifests are submitted to the cluster via `kubectl apply` and should be committed to version control as the authoritative description of what should be running.

- **maxSurge / maxUnavailable**: Fields in a Deployment's rolling-update strategy that control how aggressively Pods are replaced. `maxSurge` allows extra Pods above the desired count; `maxUnavailable` permits some replicas to be down. Tuning these balances rollout speed against available capacity.

- **Metrics-server**: A cluster add-on that collects CPU and memory usage from kubelets and exposes an aggregated API. It is required for `kubectl top` to work and for the HorizontalPodAutoscaler to act on CPU or memory metrics.

- **Namespace**: A logical partition within a cluster that scopes object names, access control policies, and resource quotas. Teams, environments (dev/staging/prod), or applications are common partitioning strategies; some cluster-scoped resources such as nodes exist outside namespaces.

- **Node**: A worker machine — physical or virtual — that runs application Pods. Each node carries the kubelet, kube-proxy, a container runtime, and the underlying OS. The scheduler decides which node each Pod lands on.

- **NodePort**: A Service type that opens a fixed port (in the 30000–32767 range by default) on every node in the cluster, forwarding traffic to the Service. Mostly used in development or bare-metal environments, or as the underlying mechanism beneath a LoadBalancer Service.

- **OOMKilled**: A container termination reason indicating the kernel's out-of-memory handler killed the process because it exceeded its memory limit. Repeated OOMKills indicate the memory limit is set too low or the application has a memory leak.

- **Operational model**: The discipline of running a Kubernetes cluster as a live production system — reading Pod phases and events to diagnose problems, handling graceful termination correctly, managing disruption budgets, and maintaining availability through upgrades and failures.

- **Pending**: A Pod phase meaning the cluster has accepted the Pod but it has not yet been fully scheduled or started. Common causes include no node satisfying resource requests or affinity constraints, an image pull not yet started, or an init container still running.

- **Pod**: The smallest deployable unit in Kubernetes. A Pod wraps one or more tightly coupled containers that share a network namespace (and thus a localhost and port space) and can share storage volumes. A bare Pod is mortal — if it dies it is not replaced without a controller.

- **Pod phase**: The high-level lifecycle state of a Pod as reported by the kubelet: Pending (accepted but not running), Running (at least one container is up), Succeeded (all containers exited with code 0), Failed (at least one container exited non-zero), or Unknown (node communication lost).

- **Pod Security admission**: The built-in admission controller that enforces one of three security profiles — privileged (unrestricted), baseline (prevents known privilege escalations), or restricted (heavily hardened) — on all Pods created in a namespace, based on labels set on that namespace.

- **PodDisruptionBudget (PDB)**: An object that limits how many replicas of a workload can be voluntarily taken down at the same time during planned operations such as node drains or cluster upgrades. It prevents a rolling maintenance window from accidentally eliminating all replicas of a critical service.

- **preStop hook**: A lifecycle hook that runs inside a container just before the kubelet sends SIGTERM. It gives the application time to drain in-flight connections or deregister from upstream systems before the termination signal arrives, enabling cleaner graceful shutdown.

- **Probe**: A configurable health check the kubelet performs against a running container. The three kinds — liveness, readiness, and startup — can use an HTTP GET, a TCP connection, or an arbitrary command as the check mechanism.

- **QoS class**: The Quality-of-Service classification Kubernetes derives from a Pod's resource requests and limits. The three classes — Guaranteed, Burstable, and BestEffort — determine the eviction priority order when a node runs low on resources.

- **RBAC (Role-Based Access Control)**: The authorization system Kubernetes uses to control who can do what. It is built from Roles or ClusterRoles (sets of allowed verbs on resource types) bound to subjects (users, groups, or ServiceAccounts) via RoleBindings or ClusterRoleBindings.

- **Readiness probe**: A periodic health check that, when it fails, removes the Pod from its Services' endpoint lists without restarting the container. This gates traffic away from Pods that are starting up, temporarily overloaded, or waiting for a dependency, without triggering unnecessary restarts.

- **Reconciliation loop**: The continuous control loop in which a controller compares the desired state stored in etcd against the observed state of real objects and takes whatever actions are necessary to close the gap. This loop is what makes Kubernetes self-healing.

- **Replica**: One of the identical Pod instances that a controller maintains. Replicas are intended to be interchangeable — treated as cattle rather than pets — and receive new IPs each time they are recreated, which is why stable naming requires a Service or StatefulSet.

- **ReplicaSet**: The controller that ensures a specified number of Pods matching a label selector are running at all times. If a Pod dies, the ReplicaSet creates a replacement. Deployments manage ReplicaSets, so you rarely interact with ReplicaSets directly.

- **Request**: The amount of CPU or memory reserved for a container. The scheduler uses requests to decide which node has room for a Pod, and the HPA uses CPU requests as the denominator when calculating utilisation. Setting accurate requests is fundamental to healthy scheduling and autoscaling.

- **Resource quota**: A namespace-level policy object that caps the total CPU, memory, or object counts that all workloads in that namespace may consume together. It prevents one team or application from starving others on a shared cluster.

- **Role / RoleBinding**: RBAC objects scoped to a single namespace. A Role defines a set of allowed verbs on named resource types within that namespace; a RoleBinding attaches the Role to one or more subjects. For cross-namespace or cluster-scoped resources, use ClusterRole/ClusterRoleBinding instead.

- **Rollback (rollout undo)**: The operation of reverting a Deployment to a previous revision stored in its rollout history, executed via `kubectl rollout undo`. Because the history stores complete Pod template snapshots, a rollback is immediate and does not require re-running a pipeline.

- **Rolling update**: The default Deployment update strategy. It replaces old Pods with new ones gradually, creating new replicas and only terminating old ones once the new ones pass their readiness probes. A broken new version stalls the rollout rather than replacing all healthy replicas at once.

- **Scheduler**: The control-plane component responsible for assigning newly created Pods to nodes. It first filters nodes to those that satisfy the Pod's resource requests, taints/tolerations, and affinity rules, then scores the remaining candidates and selects the best fit.

- **Secret**: An API object for storing sensitive values such as passwords, tokens, and TLS certificates. Like ConfigMaps, Secrets can be injected as environment variables or mounted as files. They are base64-encoded by default, not encrypted; encryption at rest and tight RBAC are needed to provide real protection.

- **securityContext**: A block in a Pod or container spec that configures security-related settings: running as a non-root user, dropping Linux capabilities, making the root filesystem read-only, and disallowing privilege escalation. Hardening securityContext is the primary lever for reducing a container's blast radius.

- **Self-healing**: The emergent behaviour that results from reconciliation loops running continuously. When a Pod crashes, a ReplicaSet replaces it; when a node fails, its Pods are rescheduled elsewhere; when a container wedges, liveness probes trigger a restart — all without manual intervention.

- **Service**: An object that provides a stable virtual IP, port, and DNS name in front of a dynamic set of Pods selected by a label selector. Services abstract away the churn of individual Pod IPs, load-balance traffic across healthy backends, and are the standard way workloads discover and reach each other.

- **ServiceAccount**: The identity that a Pod presents when authenticating to the Kubernetes API server. RBAC permissions are granted to ServiceAccounts rather than to users, allowing fine-grained control over what each workload is allowed to read or modify in the cluster.

- **Sidecar**: A secondary container co-located in a Pod alongside the main application container. Because they share the same network namespace, sidecars are used for concerns that are orthogonal to app logic — log shipping, metrics scraping, service-mesh proxies — without modifying the app image.

- **Startup probe**: A health check that runs only during container initialisation. While the startup probe is active, liveness probes are suppressed, preventing the kubelet from restarting a slow-booting application before it has had time to become ready.

- **StatefulSet / DaemonSet**: Sibling controllers to Deployment. StatefulSet is designed for stateful workloads that need stable network identities and persistent storage per replica. DaemonSet ensures exactly one Pod runs on every (or a selected subset of) nodes, used for per-node infrastructure like log collectors and monitoring agents.

- **Taint / Toleration**: A taint placed on a node repels all Pods that do not carry a matching toleration, letting operators reserve nodes for specific workloads (GPU pools, dedicated tenants). The `NoSchedule` effect prevents new Pods; `NoExecute` also evicts existing ones that lack the toleration.

- **terminationGracePeriodSeconds**: The duration the kubelet waits between sending SIGTERM to a container and sending the final SIGKILL. During this window the application should stop accepting new work, finish in-flight requests, and exit cleanly. The default is 30 seconds; long-running jobs may need a larger value.

- **TLS termination**: The practice of decrypting HTTPS traffic at the Ingress controller so that backend Services receive plain HTTP. The Ingress object references a Kubernetes Secret holding the TLS certificate and private key, and the controller handles the TLS handshake on behalf of all backends.

- **VerticalPodAutoscaler (VPA)**: A component that analyses historical resource usage and recommends or automatically adjusts a Pod's CPU and memory requests and limits over time. It complements the HPA but operates on a different axis — right-sizing individual Pods rather than changing replica counts.

- **Worker node**: A machine in the cluster whose job is to run application Pods, as opposed to hosting control-plane components. Each worker node runs the kubelet, kube-proxy, and a container runtime. See also: Node.

- **YAML**: The human-readable serialization format used to write Kubernetes manifests. YAML's indentation-based structure maps naturally to the nested spec/status objects Kubernetes uses, and its support for multi-document files makes it convenient for grouping related resources in one file.
