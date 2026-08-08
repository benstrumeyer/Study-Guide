# L08 — Scaling, Scheduling, and Resource Governance

> **Capacity should track demand automatically, and Pods should land where they belong — both are governed, not magic.**

**Tier:** Advanced  ·  **Lesson handle:** A CPU-driven HorizontalPodAutoscaler scaling a load-tested app out and back; a taint/toleration or anti-affinity rule controlling placement; and an intentionally unschedulable Pod diagnosed as Pending from events.

---

## Intuition

Picture two problems that every operations team faces once a system is live: too many requests hitting too few Pods, and Pods landing on the wrong machines.

**For the first problem, think of cruise control.** You set a target speed — say, 65 mph — and the car adjusts throttle constantly to hold it. Uphill it adds power; downhill it backs off. You never manually shift gears. The HorizontalPodAutoscaler works the same way. You declare a target — "keep average CPU utilization across all replicas at 60%" — and a control loop watches the metric, then adjusts the replica count up or down to chase that target. More load rolls in, more Pods appear. Load drains away, Pods are gracefully terminated. You set the intention, the system does the throttle work.

The analogy has one important wrinkle: cruise control only works if the car knows what speed it is actually going. A faulty speedometer breaks the loop immediately. In Kubernetes, the "speedometer" is the resource request you set on each container. CPU utilization percentages are computed *relative to the request*. If you forget to set a request, or set it wildly wrong, the autoscaler gets garbage data and makes garbage decisions. The speedometer has to be calibrated first.

**For the second problem, think of a restaurant host seating parties.** Every table has a fixed capacity. If your party is six, the host will not seat you at a four-top — that is the *requests* filter. Some sections of the restaurant are reserved for large parties, or for guests who have a reservation for that section — that is what *taints and tolerations* do; a taint on a node says "this section is reserved, you need a matching reservation (toleration) to sit here." And sometimes a group of friends wants to be seated at adjacent tables, or a couple explicitly asks to be far from the loud bar — that is *affinity and anti-affinity*. The host's algorithm is: first eliminate every table that physically cannot fit you or that you are not allowed into, then score the remaining tables by preference. The Kubernetes scheduler runs exactly this two-phase loop.

Hold both pictures together — cruise control for count, a host's seating logic for placement — and this rung becomes a set of levers you can reason about rather than magic knobs you fiddle with until things work.

---

## What's actually happening

### The HorizontalPodAutoscaler control loop

The HPA is a Kubernetes controller, just like the Deployment controller you met in Rung 3. It runs on the control plane, and every sync cycle (roughly every fifteen seconds by default) it:

1. Fetches the current metric value from a metrics source.
2. Computes the desired replica count: `desiredReplicas = ceil(currentReplicas × (currentMetric / targetMetric))`.
3. Clamps that number to the `minReplicas` / `maxReplicas` range you configured.
4. Writes the new replica count back to the target workload (typically a Deployment).

That last step triggers the Deployment controller, which adjusts the ReplicaSet, which creates or deletes Pods. The HPA does not touch Pods directly — it sets the replica field and lets the existing machinery handle the rest.

The formula looks simple but it hides important behaviour. If current CPU utilization is 80% and your target is 40%, the desired replicas double. If utilization is 20% and target is 40%, the desired replicas halve. The word "ceil" matters: the HPA always rounds up when scaling out, to avoid leaving the system under-provisioned by rounding errors.

**Stabilization windows** exist to prevent thrashing. The HPA does not immediately scale down the moment utilization drops — by default it waits several minutes of sustained low utilization before removing replicas. The scale-up direction is more aggressive because an overloaded system is more dangerous than a slightly over-provisioned one. You can tune these windows with `behavior` fields in the HPA spec, but the defaults are conservative on purpose.

### The CPU% calculation depends entirely on requests

This is the single most important mechanical detail in the entire lesson. When the metrics-server reports CPU usage for a Pod, it reports an absolute number in millicores — the kernel actually measures CPU time consumed. The HPA then converts that to a percentage: `usage / request`. If you set a request of 200m (200 millicores) and the container is using 100m, the HPA sees 50%. If you set no request, the denominator is undefined and the HPA cannot compute the percentage at all — it will simply refuse to scale based on CPU.

Set the request too low — say 10m on a container that idles at 80m — and the HPA sees 800% utilization constantly and will immediately peg replicas at maxReplicas. Set it too high — 2000m on a container that peaks at 200m — and the HPA will see 10% even under heavy load and never scale out. Getting requests right is not optional; it is the calibration step that makes everything else work.

### What the metrics source has to be

The HPA requires a metrics pipeline. For CPU and memory, the standard component is **metrics-server**, a lightweight aggregator that scrapes the kubelet on every node and exposes those numbers via the Metrics API. Without metrics-server installed and healthy, `kubectl top pods` returns nothing and HPA stays frozen at whatever replica count it last set.

For scaling on application-level metrics (request queue depth, active connections, message backlog), you need a custom metrics adapter that bridges your monitoring system to the Kubernetes Custom Metrics API. The HPA can target custom or external metrics just as naturally as CPU — you name the metric, set the target value, and the same formula applies — but the adapter must be present and serving that metric name.

The practical check before setting up an HPA: `kubectl top pods -n <namespace>`. If it errors, your metrics pipeline is not ready yet.

### Pod autoscaling vs. cluster autoscaling — two different levers

The HPA adjusts replica counts: it adds or removes Pods from your workload. This is useful only if there are nodes available to schedule those Pods. If all nodes are already packed, new Pods will sit in `Pending` indefinitely.

The **Cluster Autoscaler** (CA) operates at a different level: it adds or removes entire nodes from the cluster. It watches for Pods that have been `Pending` for longer than a threshold because no existing node can fit them, then asks the underlying cloud provider to provision a new node. Conversely, when a node runs mostly empty for a sustained period and its Pods could be moved to other nodes, the CA drains and deletes it.

The two components cooperate naturally. HPA notices increased load and adds replicas. Those new Pods go Pending because the cluster is full. CA sees the Pending Pods and provisions a new node. The Pods schedule. Load later drops, HPA removes replicas, the node empties, CA removes it. This is the complete elastic scaling loop.

A third component worth naming is the **VerticalPodAutoscaler (VPA)**. Where HPA scales out (more replicas), VPA scales up (bigger requests/limits on existing Pods). VPA is out of scope for this lesson, but it is worth knowing it exists: VPA and HPA targeting the same metric on the same Deployment can conflict, so they are typically kept separate.

### The scheduler: filtering then scoring

Every time a new Pod is created — by a Deployment, by the HPA, manually — the scheduler assigns it to a node. The process has two phases:

**Filter phase (also called predicates):** The scheduler eliminates every node that cannot satisfy the Pod's hard requirements. The most fundamental filter is resource fit: a node is eliminated if its allocatable capacity minus already-reserved requests cannot accommodate the new Pod's requests. Other filters check taints, affinity required rules, Pod topology constraints, and more. After filtering, the scheduler has a set of feasible nodes. If that set is empty, the Pod goes Pending.

**Score phase (also called priorities):** The scheduler ranks the feasible nodes. Several scoring functions run in parallel: spreading Pods across nodes and zones, balancing resource utilization, preferring nodes that already have the required image cached, and satisfying soft affinity preferences. The highest-scoring node wins. The scheduler writes the node name into the Pod's `nodeName` field, and the kubelet on that node picks it up and starts running it.

The key insight is that the scheduler only knows about *requests*, not about actual runtime CPU usage. A node with 4 CPU of allocatable capacity but 3.9 CPU already reserved by other Pods' requests will fail the filter for any Pod requesting more than 0.1 CPU, even if those Pods are all idle at the moment. This is intentional: the scheduler is making a reservation-based guarantee, not a best-effort guess.

```mermaid
flowchart TD
    A["New Pod needs a node"] --> B{"Enough allocatable<br/>CPU/memory?"}
    B -- No --> C["Eliminate node"]
    B -- Yes --> D{"Pod tolerates<br/>the node's taints?"}
    D -- No --> C
    D -- Yes --> E{"Node satisfies required<br/>affinity rules?"}
    E -- No --> C
    E -- Yes --> F["Node is feasible"]
    F --> G["Score feasible nodes<br/>(spread, utilization, image cache)"]
    G --> H["Highest-scoring node wins"]
    C --> I{"Any feasible<br/>nodes left?"}
    I -- No --> J["Pod stays Pending"]
```

*The scheduler eliminates infeasible nodes in the filter phase, then ranks survivors in the score phase — a Pending Pod means every node was eliminated.*

### Taints and tolerations

A **taint** is a label-like annotation applied to a node that says: "repel Pods that don't specifically ask for this." Common uses are GPU nodes (you don't want every random Pod landing on an expensive GPU machine), nodes dedicated to a specific team, or nodes that are being prepared for maintenance.

A taint has three parts: a key, an optional value, and an effect. The two effects you will encounter most are:

- `NoSchedule`: new Pods without a matching toleration will not be scheduled here, but Pods already running are unaffected.
- `NoExecute`: new Pods cannot schedule here, and existing Pods without a toleration will be evicted.

A **toleration** is a field in the Pod spec that says "I accept the consequences of this taint; place me here anyway." The toleration must match the taint's key, value (if specified), and effect. Tolerating a taint does not force a Pod onto that node — it just removes the barrier. You typically pair a toleration with a `nodeSelector` or `nodeAffinity` to both remove the barrier and actively target the node.

The mental model: a taint is a "members only" sign. A toleration is the membership card. Holding the card allows entry but doesn't teleport you there.

### Affinity and anti-affinity

Taints and tolerations are binary: in or out. Affinity rules are richer: they let you express preferences and requirements based on arbitrary node labels or the labels of other Pods already running in the cluster.

**nodeAffinity** replaces and extends the older `nodeSelector`. It lets you write rules like "this Pod must run on a node with label `topology.kubernetes.io/zone=us-east-1a`" (required, hard constraint) or "this Pod prefers nodes with label `disktype=ssd`" (preferred, soft constraint that adds to the score but does not eliminate nodes). Required rules use `requiredDuringSchedulingIgnoredDuringExecution`, which is verbose but accurate: the rule is enforced at scheduling time, but if a node's labels later change, the running Pod is not evicted.

**podAffinity and podAntiAffinity** target the *co-location of Pods* rather than node labels. Anti-affinity is the more common of the two. The canonical use case: you have three replicas of a web server and you want them on three different nodes so a single node failure does not take down the whole service. You write a `podAntiAffinity` rule that says "do not schedule me on any node that already runs a Pod with label `app=web`." Preferred anti-affinity is a soft version: "try to spread me out, but don't block scheduling if you can't." Required anti-affinity is strong: if only one node is available and your other replicas are already on it, a new replica goes Pending.

**Topology spread constraints** are a more modern and ergonomic way to express spread requirements across zones, nodes, or other topology domains. They let you specify a maximum skew — the allowed imbalance in Pod count across topology buckets — and they handle the arithmetic for you rather than requiring you to write per-Pod anti-affinity rules. They are worth knowing about as the preferred approach for spreading in current clusters.

### QoS classes and eviction order

Every Pod in the cluster falls into one of three Quality-of-Service classes, determined entirely by the requests and limits its containers declare. You do not set QoS directly — it is derived.

**Guaranteed:** Every container in the Pod sets both a CPU request and a memory request, and the limits are identical to the requests. This is the most protected class. Under node memory pressure, Guaranteed Pods are the last to be evicted. The kernel's OOM killer also prefers other processes first.

**Burstable:** At least one container sets a request, but either the limits differ from the requests or not all containers have both set. These Pods can use more resource than they reserved when the node is quiet, but they are candidates for eviction after BestEffort Pods when pressure builds.

**BestEffort:** No container in the Pod sets any requests or limits. The Pod takes whatever is left over. Under pressure, these are evicted first, often immediately, with no grace period for the kernel's OOM killer.

The practical consequence: if you deploy an application with no resource requests or limits because "it just works in dev," you have implicitly told Kubernetes "evict this first under any stress." In a production cluster, BestEffort Pods on a node under memory pressure are gone quickly, often before the application has any chance to handle in-flight requests. Every production workload should set requests at minimum.

Eviction by the kubelet is different from OOM-killing by the kernel. The kubelet monitors node conditions — memory pressure, disk pressure, PID pressure — and when a threshold is crossed it begins an orderly eviction process: first BestEffort, then Burstable (starting with those furthest over their requests), then Guaranteed. Evicted Pods show the `Evicted` phase and, if managed by a Deployment, are recreated elsewhere by the ReplicaSet controller. BestEffort Pods managed by nothing are simply gone.

### Diagnosing Pending Pods

A Pod stuck in `Pending` means the scheduler could not find a suitable node. The events attached to the Pod tell you exactly why. The workflow is always:

```
kubectl describe pod <pod-name> -n <namespace>
```

Scroll to the `Events` section at the bottom. The scheduler emits a `FailedScheduling` event with a message explaining the failure. Common messages and their causes:

- **"0/3 nodes are available: 3 Insufficient cpu"** — Every node's allocatable CPU minus existing requests cannot fit this Pod's request. Either the request is too large, the cluster is fully packed, or the cluster autoscaler has not provisioned a new node yet.
- **"0/3 nodes are available: 3 node(s) had untolerated taint"** — The Pod lacks a toleration for a taint on every node. Either add a toleration or target a different node pool.
- **"0/3 nodes are available: 3 node(s) didn't match pod affinity/anti-affinity rules"** — A required affinity or anti-affinity rule cannot be satisfied with the current set of nodes. Either relax the rule to preferred, or ensure nodes with the required labels exist.
- **"0/3 nodes are available: 3 Insufficient memory"** — Same as CPU but for memory requests.
- **"exceeded quota"** — A ResourceQuota on the namespace limits aggregate resource consumption and this Pod would exceed it.

Reading the scheduler message is almost always sufficient to diagnose a Pending Pod within thirty seconds. The mistake is guessing — changing replicas, redeploying images, deleting the Pod — without reading the event first.

---

## The workflow (copy this)

This workflow walks from setting up autoscaling through placement rules to diagnosing a deliberately broken Pod.

**Step 1: Set accurate resource requests on your Deployment.**
Before touching HPA, open your Deployment manifest and add `resources.requests.cpu` and `resources.requests.memory` to every container. Start with conservative estimates based on observed idle usage plus a headroom factor. Requests that are too tight will cause the HPA to over-scale; requests that are too large will waste capacity and may prevent scheduling.

**Step 2: Verify the metrics pipeline is running.**
```
kubectl top pods -n <your-namespace>
```
If this returns real numbers, metrics-server is healthy. If it errors, install or fix metrics-server before proceeding — HPA will not function without it.

**Step 3: Apply an HPA targeting CPU.**
Create an HPA object that references your Deployment, sets a target CPU utilization percentage, and constrains replicas within a min/max range. Apply it with `kubectl apply`.

**Step 4: Generate load and watch the HPA respond.**
Run a load-generating tool against your service — a simple loop of HTTP requests works. In a separate terminal:
```
kubectl get hpa -n <your-namespace> -w
```
Watch the `TARGETS` column climb toward your target percentage. When it crosses the target, the `REPLICAS` column increments. Stop the load and watch replicas fall back after the stabilization window drains (this takes a few minutes by default — the HPA is intentionally conservative on scale-down).

**Step 5: Apply a taint to a node and add a toleration to your Deployment.**
Pick a node:
```
kubectl taint nodes <node-name> dedicated=team-a:NoSchedule
```
Without a matching toleration, new Pods from your Deployment will not schedule on that node. Confirm by scaling up and checking where Pods land. Then add the toleration to your Pod spec:
```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "team-a"
    effect: "NoSchedule"
```
New Pods can now land on the tainted node. Remove the taint after the exercise:
```
kubectl taint nodes <node-name> dedicated=team-a:NoSchedule-
```

**Step 6: Add a pod anti-affinity rule to spread replicas across nodes.**
Add the following to your Deployment's Pod template spec:
```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: <your-app-label>
          topologyKey: "kubernetes.io/hostname"
```
Scale up and verify that Pods spread across distinct nodes with `kubectl get pods -o wide`.

**Step 7: Craft an unschedulable Pod and diagnose it.**
Write a Pod manifest with a resource request that exceeds any single node's available capacity — for example, `cpu: "100"` (100 full CPU cores). Apply it:
```
kubectl apply -f unschedulable-pod.yaml
```
Within seconds it will be Pending. Run:
```
kubectl describe pod unschedulable-pod -n <your-namespace>
```
Read the `Events` section. Observe the `FailedScheduling` message. This is the diagnostic skill that saves you under incident pressure.

---

## Produce the artifact

Three manifests and a diagnostic checklist.

### Manifest 1: Deployment with requests set

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: web
                topologyKey: "kubernetes.io/hostname"
      containers:
        - name: web
          image: nginx:stable
          resources:
            requests:
              cpu: "250m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          ports:
            - containerPort: 80
```

### Manifest 2: HorizontalPodAutoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
  namespace: default
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 120
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100
          periodSeconds: 30
```

### Manifest 3: Intentionally unschedulable Pod (for diagnostic practice)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: unschedulable-demo
  namespace: default
spec:
  containers:
    - name: demo
      image: nginx:stable
      resources:
        requests:
          cpu: "9999"
          memory: "9999Gi"
```

### Pending Pod diagnostic checklist

```
PENDING POD DIAGNOSTIC CHECKLIST
=================================

1. Run: kubectl describe pod <name> -n <namespace>
2. Scroll to "Events" at the bottom.
3. Find the FailedScheduling event message. Match it:

   [ ] "Insufficient cpu" or "Insufficient memory"
       → Check: kubectl describe nodes | grep -A 5 "Allocated resources"
       → Action: Reduce request, add nodes, or check cluster autoscaler logs.

   [ ] "node(s) had untolerated taint"
       → Check: kubectl describe node <node> | grep Taints
       → Action: Add matching toleration to Pod spec, or target a different node pool.

   [ ] "didn't match pod affinity/anti-affinity rules"
       → Check: Simplify required affinity to preferred; confirm label exists on nodes.
       → Action: Relax required→preferred, or ensure labeled nodes exist.

   [ ] "exceeded quota"
       → Check: kubectl describe resourcequota -n <namespace>
       → Action: Increase quota or reduce requests.

   [ ] "0/N nodes available" with no obvious single cause
       → Multiple filters firing simultaneously. Read all clauses in the message.
       → Action: Address each constraint in turn.

4. After fixing, delete the Pending Pod and re-apply.
5. Confirm the Pod reaches Running: kubectl get pod <name> -w
```

---

## Pitfalls

**Pitfall 1: HPA with no requests set**
The tell: `kubectl get hpa` shows `TARGETS` as `<unknown>/60%`. The HPA is trying to compute CPU utilization but cannot because the denominator (the request) is undefined. Pods may scale to maxReplicas immediately once a request is added, or stay at minReplicas forever.
Fix: Add a `resources.requests.cpu` value to every container in the Deployment's Pod template. Re-check `kubectl top pods` to confirm metrics are flowing. The HPA will begin computing real utilization within one or two sync cycles.

**Pitfall 2: No metrics source installed**
The tell: `kubectl top pods` returns an error like "metrics not available yet" or a connection refused message. `kubectl describe hpa` shows the HPA unable to fetch metrics, and the replica count never moves.
Fix: Install metrics-server (or your cluster's equivalent) and confirm it is healthy with `kubectl get deployment metrics-server -n kube-system`. For custom metrics, confirm the adapter Deployment is running and the metric name is registered in the Custom Metrics API.

**Pitfall 3: HPA fighting a manually set replica count**
The tell: You run `kubectl scale deployment web --replicas=5` and moments later HPA resets it back to 2 (or whatever the HPA computed). Operators are confused because their manual scale keeps being undone.
Fix: Do not manually set `spec.replicas` on a Deployment managed by an HPA. The HPA owns that field. If you need to temporarily freeze the count, pause the HPA or set `minReplicas` equal to `maxReplicas`. For permanent changes to the floor/ceiling, edit the HPA spec, not the Deployment.

**Pitfall 4: Everything deployed as BestEffort, then mass-evicted**
The tell: Under a traffic spike, dozens of Pods disappear from nodes simultaneously. `kubectl get pods` shows many in `Evicted` state. The cluster is not failing — it is doing exactly what you asked: BestEffort Pods are first in line when nodes face memory pressure.
Fix: Set requests and limits on every production workload. Even a rough estimate — 100m CPU, 128Mi memory — promotes the Pod to Burstable and places it behind Guaranteed Pods in the eviction queue. Reserve BestEffort for genuinely throwaway batch work you do not care about losing.

**Pitfall 5: Over-constraining affinity into permanent unschedulability**
The tell: A Deployment's Pods are perpetually Pending with "didn't match pod affinity/anti-affinity rules" even though there are nodes with available capacity. The `kubectl describe` events confirm required affinity is unsatisfiable — for example, requiring a zone label that no node carries.
Fix: Audit your required affinity rules. If the constraint is a soft preference rather than a hard operational requirement, switch from `requiredDuringSchedulingIgnoredDuringExecution` to `preferredDuringSchedulingIgnoredDuringExecution`. Confirm that nodes actually carry the labels your rules reference with `kubectl get nodes --show-labels`.

**Pitfall 6: HPA scales out but Pods stay Pending because no new nodes arrive**
The tell: `kubectl get hpa` shows a high replica count, but many of those replicas are Pending. `kubectl describe pod` shows Insufficient cpu. The cluster autoscaler is either not installed, misconfigured, or the node pool has reached its maximum size limit.
Fix: Confirm the cluster autoscaler is running and check its logs for messages about hitting node pool maximums or cloud provider quota limits. Increase the node pool maximum if appropriate. If the cluster autoscaler is absent entirely, the HPA is adding Pods that can never run — add nodes manually or install the autoscaler.

**Pitfall 7: Required anti-affinity that cannot be satisfied at scale**
The tell: You use `requiredDuringSchedulingIgnoredDuringExecution` pod anti-affinity to spread Pods across nodes. Everything works fine with two replicas. When the HPA scales to four replicas and your cluster has three nodes, the fourth replica goes Pending because all nodes already have one replica and the required rule forbids co-location.
Fix: Unless you have a hard operational requirement (genuine active-active across failure domains), use preferred anti-affinity. Required anti-affinity caps your maximum schedulable replicas at the number of distinct topology buckets — if your cluster has three nodes, your Deployment can never exceed three replicas with a required hostname anti-affinity. Use topology spread constraints with `whenUnsatisfiable: DoNotSchedule` only when you genuinely cannot tolerate co-location.

---

## Terms used

- **HorizontalPodAutoscaler (HPA):** A controller that adjusts a workload's replica count up or down based on a metric such as CPU utilization, requiring a metrics source and accurate resource requests.

- **Metrics-server:** A component that collects resource usage metrics from kubelets; required for CPU/memory-based HPA and `kubectl top`.

- **Request:** The amount of CPU or memory reserved for a container, used by the scheduler for placement and by the HPA as the denominator when computing CPU utilization percentage.

- **Limit:** The maximum resource a container may use; exceeding a CPU limit causes throttling, exceeding a memory limit triggers an OOM-kill.

- **Cluster autoscaler:** A component that adds or removes whole nodes when Pods cannot be scheduled for lack of capacity or when nodes sit underused; distinct from HPA which changes replica counts.

- **VerticalPodAutoscaler (VPA):** A component that recommends or adjusts a Pod's resource requests and limits over time; named as a sibling to HPA, not covered in depth here.

- **Scheduler:** The control-plane component that assigns each new Pod to a node by filtering on resource requests and constraints (taints, affinity) then scoring candidates.

- **Taint / Toleration:** A node taint repels Pods that lack a matching toleration, used to reserve nodes (e.g. GPU or dedicated pools); effects include NoSchedule and NoExecute.

- **Affinity / Anti-affinity:** Scheduling rules that attract Pods toward or repel them from certain nodes or other Pods, expressed as required (hard) or preferred (soft) constraints; used to co-locate or spread replicas across nodes and zones.

- **QoS class:** The Quality-of-Service classification (Guaranteed, Burstable, BestEffort) derived from a Pod's requests and limits, determining eviction priority under resource pressure.

- **Guaranteed:** The QoS class for Pods whose requests equal their limits for every container; the most protected from eviction.

- **Burstable:** The QoS class for Pods that set requests below limits, allowing them to burst above their reservation while remaining more protected than BestEffort under pressure.

- **BestEffort:** The QoS class for Pods with no resource requests or limits; first to be evicted under node resource pressure.

- **Eviction:** The act of terminating Pods to reclaim node resources under pressure; order is governed by QoS class.

- **Pending:** A Pod phase meaning it has been accepted but cannot yet be scheduled or started, commonly because no node satisfies its resource requests or affinity/taint constraints.

- **Resource quota:** A namespace-level limit on aggregate resource consumption or object counts.

- **describe (kubectl describe):** A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.

---

## Going deeper

**Read:**
- The official Kubernetes documentation on the HPA algorithm explains the stabilization window fields and the exact formula in detail — it is worth reading once to understand what the behavior stanzas actually control.
- The scheduler documentation's section on filtering and scoring gives the full list of default plugins, which helps when you need to understand why a specific node was or was not chosen.
- The resource management documentation covers requests, limits, and QoS classes with examples of each class and the exact derivation rules.

**Practice:**
- Set up a real HPA on a test cluster, deliberately miscalibrate the request (set it very low), and observe how the HPA behaves differently than when the request is accurate. This builds visceral intuition that reading alone cannot.
- Apply a `NoExecute` taint to a node with running Pods and watch what happens to Pods that lack a toleration. Then add the toleration and redeploy.
- Write a Deployment with `requiredDuringSchedulingIgnoredDuringExecution` anti-affinity and scale it beyond your node count. Watch the Pending state appear and read the event. Then convert it to `preferred` and watch the Pod schedule. Feel the difference between hard and soft constraints.

**Bridge to Rung 9 — RBAC, Security Context, and the Operational Model:**
Rung 8 gave you the tools to govern *where* Pods run and *how many* of them exist. Rung 9 asks a different question: *who* can interact with the cluster and what can they do, and how do you harden the Pods themselves against exploitation? You will wire together Roles, ClusterRoles, ServiceAccounts, and RoleBindings to express least-privilege access, then lock down Pod execution with `securityContext` — non-root UIDs, dropped capabilities, read-only root filesystems. You will also develop the operational reflex of reading Pod phases and events fluently under incident pressure, the skill that separates engineers who can debug a broken cluster from those who can only redeploy and hope.
