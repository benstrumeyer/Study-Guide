# Lesson 3 — Deployments and ReplicaSets

> **Controllers keep the lights on**: A bare Pod is mortal; a Deployment wraps it in a self-healing ownership chain that reconciles reality back to your desired count, every time, automatically.

**Tier:** Novice  ·  **Lesson handle:** A bare Pod converted to a 3-replica Deployment; delete a Pod and watch recreation, scale 3→5→2 by editing only `replicas`, and trace the Deployment→ReplicaSet→Pod chain in `kubectl get` output.

---

## Intuition

Picture your home thermostat. You set the dial to 70 °F. The thermostat does not care *which* air molecules are warm — it cares only that the temperature reading matches the number on the dial. When heat bleeds out a window on a cold night, the thermostat detects the gap (actual < desired) and fires the furnace until the reading climbs back. When the sun comes through and the room overshoots, it cuts the furnace and maybe kicks on the AC. The temperature is always being *pulled back* to the set point, regardless of what caused the drift.

A **ReplicaSet** is that thermostat. The "temperature" is the count of healthy, running Pods that match a particular label query. The "set point" is the `replicas` field you declare. When a Pod is killed — by a node crash, an accidental `kubectl delete`, or anything else — the ReplicaSet controller notices the count dropped below target and schedules a replacement. When you scale down, it notices the count is too high and terminates the excess. It is entirely indifferent to *which* Pods are alive; it just cares that the right *number* are.

Now picture a thermostat that is smart enough to remember what version of firmware is running the furnace, swap in a new version gradually without freezing the house, and keep a log of every firmware change so you can roll back if the new version turns out to be buggy. That is a **Deployment**. The Deployment is the layer you actually interact with every day. It owns the ReplicaSet, which in turn owns the Pods. You declare a desired state to the Deployment, it creates or updates a ReplicaSet to match, and the ReplicaSet makes the Pods happen.

The chain is: **Deployment → ReplicaSet → Pod**. Each arrow means "owns and supervises." Understanding this chain is the key mental model for the next several rungs of this guide.

---

## What's actually happening

### The problem a bare Pod creates

In rung 2 you ran a bare Pod — a single `kind: Pod` manifest applied directly to the cluster. This works beautifully in a demo. In production it is a landmine. Here is why:

When you delete a bare Pod, it is gone. When the node it lives on reboots, loses network, or gets drained for maintenance, the Pod is gone. Nothing reschedules it. Nothing recreates it. The cluster's job is to keep declared objects alive; if the object *is* the Pod itself, and the Pod is gone, there is nothing left to keep alive.

You could try to solve this by writing a script that polls `kubectl get pod` and recreates the Pod when it disappears. Congratulations — you have just reimplemented, poorly, the thing Kubernetes already built: the reconciliation controller.

The fix is to stop thinking about individual Pods and start thinking about *desired count of identical Pods*. That is the job of a ReplicaSet.

### The ReplicaSet's single responsibility

A ReplicaSet has one job: ensure that at any point in time, exactly N running Pods exist that match a given label selector.

The controller-manager (a control-plane component) runs a tight reconciliation loop. On every iteration it:

1. Queries for all Pods in the namespace whose labels match the ReplicaSet's selector.
2. Counts the healthy ones.
3. If count < desired: creates new Pods by stamping out copies of the Pod template stored in the ReplicaSet spec.
4. If count > desired: terminates the excess Pods (chosen pseudo-randomly, by default).
5. If count == desired: does nothing.

This loop runs continuously. Any deviation from desired state — a Pod crash, a node failure, a manual deletion — is detected on the next iteration and corrected. The correction is fast, typically within seconds.

Notice what the ReplicaSet does *not* do: it does not care what code is running in the Pods, whether that code is healthy in a business sense, or how to upgrade the Pods to a new version. It only counts and reconciles. This narrow focus is intentional. Kubernetes controllers are designed to do one thing well.

### The Deployment as the layer you actually use

You will almost never write a `kind: ReplicaSet` manifest directly. You write a `kind: Deployment`.

A Deployment owns one or more ReplicaSets. When you first apply a Deployment, it creates a ReplicaSet. The ReplicaSet gets a generated name that includes the Deployment name plus a hash of the Pod template. The ReplicaSet then creates Pods whose names include the ReplicaSet name plus another random suffix.

The result is a naming hierarchy you can read in `kubectl get` output:

```
my-app-deployment          (Deployment)
  my-app-deployment-7d9fb88c4b    (ReplicaSet — template hash suffix)
    my-app-deployment-7d9fb88c4b-xkp2q   (Pod — random suffix)
    my-app-deployment-7d9fb88c4b-r9ms7   (Pod)
    my-app-deployment-7d9fb88c4b-tw4jn   (Pod)
```

The hash in the ReplicaSet name is derived from the Pod template spec. This matters: when you change the Pod template (a new image tag, a changed environment variable, a modified resource limit), the hash changes, the Deployment creates a *new* ReplicaSet with a new name, and the old ReplicaSet is scaled to zero. This is the foundation of rolling updates — the topic of rung 7. For now, understand that each distinct Pod template version gets its own ReplicaSet, and the Deployment orchestrates the transition between them.

### The ownership chain and ownerReferences

Kubernetes formalizes parent-child relationships via a field called `ownerReferences` embedded in every child object's metadata. If you run `kubectl get pod <pod-name> -o yaml` and look at the top of the output, you will see something like:

```yaml
metadata:
  ownerReferences:
  - apiVersion: apps/v1
    kind: ReplicaSet
    name: my-app-deployment-7d9fb88c4b
    uid: <some-uuid>
    controller: true
    blockOwnerDeletion: true
```

This tells the cluster: "This Pod is owned by this ReplicaSet. If the ReplicaSet is deleted, garbage-collect this Pod too." The same pattern appears one level up — the ReplicaSet has an `ownerReference` pointing at the Deployment.

The `ownerReferences` field is not just informational. The garbage collector watches it. When you delete a Deployment, the cascade proceeds: Deployment deleted → ReplicaSet deleted (via ownerReference) → Pods deleted (via ownerReference). You can override this with `--cascade=orphan` if you want to leave the Pods running after deleting the Deployment, but in practice you almost never want that.

### Labels and selectors — the loose-coupling mechanism

Here is the part that trips up almost every beginner and causes the most confusing failure modes.

A ReplicaSet finds its Pods via a **label selector** — a query of the form "give me all Pods with these key-value labels." It does *not* find its Pods via a hard pointer or a list of UIDs. The relationship is loose, query-based.

In a Deployment manifest, labels appear in two different places:

```yaml
spec:
  selector:
    matchLabels:
      app: my-app          # (A) The selector the ReplicaSet uses to find its Pods
  template:
    metadata:
      labels:
        app: my-app        # (B) Labels stamped onto every Pod the ReplicaSet creates
```

`(A)` and `(B)` **must match**. The selector says "I own Pods with these labels." The template says "stamp these labels onto every Pod I create." If they do not match, the ReplicaSet creates Pods that it then cannot find via its own selector — you end up with zero managed Pods and a runaway Pod-creation loop, or the API server rejects the manifest outright (modern Kubernetes validates this on admission).

You can add extra labels to the Pod template (for human organization, for a Service selector, for monitoring scrape targets) as long as the selector labels are a subset of the template labels. The selector only needs to match; it does not need to be exhaustive.

This same label-selector mechanism is used by Services to find their backends, by NetworkPolicies to target Pods, and by the HorizontalPodAutoscaler to know what to scale. You will see it on every rung from here forward. The pattern is always: declare labels on the thing, write a selector on the controller or service, ensure the selector is satisfied by the labels.

### The futility of editing a controller-owned Pod

Here is a scenario that confuses people coming from a VM or bare-metal background.

You have a 3-replica Deployment running version `1.2` of your app. One of the Pods is misbehaving. You run `kubectl edit pod my-app-deployment-7d9fb88c4b-xkp2q` and change the image tag to `1.3` directly on the Pod spec. What happens?

The Pod is restarted with the new image for a moment — then the ReplicaSet's reconciliation loop fires. It observes the Pod's actual spec has drifted from the template it owns. Depending on Kubernetes internals, it either reverts the Pod or deletes it and creates a fresh one from the template (which is still `1.2`). Either way, your edit is lost.

This is not a bug. This is the system working correctly. The ReplicaSet's source of truth is its stored Pod template. Individual Pod specs are considered ephemeral expressions of that template, not first-class persistent objects. If you want to change what the Pods run, change the Deployment's Pod template. The Deployment will create a new ReplicaSet, which will create Pods from the updated template.

The mental model: Pods owned by a controller are *cattle*, not *pets*. You do not nurse a sick cow back to health; you replace it. You change the herd's breeding spec, not the individual animal.

### Scaling: adjusting the thermostat dial

Scaling a Deployment is conceptually simple: change the `replicas` field and re-apply. The ReplicaSet reconciliation loop does the rest.

```yaml
spec:
  replicas: 5   # was 3 — just change this number and kubectl apply
```

You can also use the imperative shortcut:

```
kubectl scale deployment my-app-deployment --replicas=5
```

Both approaches write the new desired count to the Deployment object in etcd. The ReplicaSet controller wakes up, counts three existing Pods, sees desired is five, and creates two more. Within seconds you have five running Pods.

Scaling down works identically in reverse. Set `replicas: 2`, apply, and the controller terminates three Pods. Which three? Kubernetes uses a priority ordering — it prefers to delete Pods that are not yet running over Pods that are healthy, and among healthy Pods it tends to spread deletions across nodes — but for your mental model, treat the selection as arbitrary. You declared five identical interchangeable replicas. Now you declared two. Three are terminated. Which three does not matter.

This interchangeability is the core reason Deployments work well for stateless applications and poorly for stateful ones. A stateless web server does not care which replica handles a given request; all replicas are equal. A database replica cares very much about its identity, its persistent volume, and its position in a replication chain. For stateful workloads, Kubernetes offers **StatefulSet**, which assigns each Pod a stable ordinal name and a persistent volume that follows it through restarts. For workloads that need exactly one replica on every node (log shippers, monitoring agents), Kubernetes offers **DaemonSet**. Both are named here for orientation; rung 3 is not their home.

### Self-healing: what it looks like on the terminal

Here is the experience that makes the concept click. Apply a 3-replica Deployment, then in a second terminal watch the Pods:

```
kubectl get pods -w
```

The `-w` flag streams live updates. Now in a third terminal:

```
kubectl delete pod my-app-deployment-7d9fb88c4b-xkp2q
```

In the watching terminal you will see the Pod enter `Terminating` status, disappear, and within a few seconds a new Pod with a different suffix appear and transition through `Pending` → `ContainerCreating` → `Running`. The name is different. The IP address is different. The count is back to three.

This is self-healing in action. It is also a preview of the problem that Services solve: if Pod IPs change every time a Pod is replaced, how does any other workload reliably reach your app? That is the question rung 4 answers with the Service abstraction.

---

## The workflow (copy this)

**Goal:** Start from a bare Pod, convert it to a Deployment, observe the ownership chain, scale, and trigger self-healing.

1. **Write a minimal Deployment manifest.** Base it on the template in the next section. Set `replicas: 3`, choose an image, set `app` labels consistently in both `selector.matchLabels` and `spec.template.metadata.labels`.

2. **Apply it.**
   ```
   kubectl apply -f deployment.yaml
   ```

3. **Confirm the chain exists.**
   ```
   kubectl get all
   ```
   Look for lines prefixed `deployment.apps/`, `replicaset.apps/`, and `pod/`. Note the naming hierarchy — the ReplicaSet name contains the Deployment name, the Pod names contain the ReplicaSet name.

4. **Inspect the ReplicaSet directly.**
   ```
   kubectl get replicaset
   kubectl describe replicaset <rs-name>
   ```
   In the `describe` output find the `Controlled By:` line pointing at the Deployment, and the `Selector:` line showing the label query.

5. **Inspect a Pod's ownerReference.**
   ```
   kubectl get pod <pod-name> -o yaml | grep -A 6 ownerReferences
   ```
   Confirm the Pod is owned by the ReplicaSet.

6. **Scale up.**
   ```
   kubectl scale deployment my-app-deployment --replicas=5
   kubectl get pods
   ```
   Count five Pods. Two new ones will have appeared.

7. **Scale down.**
   ```
   kubectl scale deployment my-app-deployment --replicas=2
   kubectl get pods
   ```
   Count two Pods. Three were terminated.

8. **Trigger self-healing.** In one terminal, watch Pods live:
   ```
   kubectl get pods -w
   ```
   In another terminal, delete a Pod by name:
   ```
   kubectl delete pod <one-of-the-two-pod-names>
   ```
   Watch the deleted Pod disappear and a replacement appear.

9. **Confirm the replacement has a new name and (implicitly) a new IP.**
   The new Pod name ends in a different random suffix. Note this for rung 4: stable endpoints require a Service.

10. **Attempt to edit an owned Pod** (the futility exercise).
    ```
    kubectl edit pod <pod-name>
    ```
    Change some innocuous field in the spec (e.g., add an environment variable). Save. Run `kubectl get pod <pod-name> -o yaml` after a few seconds and observe the change has been reverted or the Pod replaced.

---

## Produce the artifact

### Annotated Deployment manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment        # Name of the Deployment object
  namespace: default             # Omit to use your current context namespace
  labels:
    app: my-app                  # Labels on the Deployment itself (for humans + tooling)
spec:
  replicas: 3                    # Desired Pod count — this is "the thermostat dial"
  selector:
    matchLabels:
      app: my-app                # ReplicaSet finds its Pods by this query
                                 # MUST match spec.template.metadata.labels below
  template:                      # Everything under here is the Pod blueprint
    metadata:
      labels:
        app: my-app              # Labels stamped on every Pod — must satisfy selector
    spec:
      containers:
      - name: app
        image: nginx:1.25        # Use a real, pullable image; never fabricate tags
        ports:
        - containerPort: 80      # Informational only — does not expose the Pod
```

### "Who owns what" tracing checklist

Run these commands after applying the manifest. Check each box as you confirm:

```
[ ] kubectl get deployment my-app-deployment
      — STATUS shows READY=3/3, UP-TO-DATE=3, AVAILABLE=3

[ ] kubectl get replicaset
      — One RS whose name starts with "my-app-deployment-"
      — DESIRED=3, CURRENT=3, READY=3

[ ] kubectl get pods
      — Three Pods whose names start with the RS name
      — All show STATUS=Running

[ ] kubectl describe replicaset <rs-name>
      — "Controlled By: Deployment/my-app-deployment" present
      — "Selector: app=my-app" present

[ ] kubectl get pod <pod-name> -o yaml | grep -A 6 ownerReferences
      — ownerReferences[0].kind = ReplicaSet
      — ownerReferences[0].name = <rs-name>
      — controller: true

[ ] kubectl scale deployment my-app-deployment --replicas=5
      kubectl get pods (count = 5 within ~10s)

[ ] kubectl scale deployment my-app-deployment --replicas=2
      kubectl get pods (count = 2 within ~10s)

[ ] kubectl delete pod <one-of-the-pods>
      kubectl get pods -w  (replacement pod appears within ~10s with new name)
```

---

## Pitfalls

**Pitfall 1: matchLabels and template labels don't match — zero Pods or infinite creation**

The tell: You apply a Deployment. `kubectl get deployment` shows `READY 0/3`. `kubectl describe deployment` shows the ReplicaSet was created but no Pods match its selector. Or the API server rejects the manifest immediately with a validation error about selector immutability.

Fix: Check that every key-value pair in `spec.selector.matchLabels` appears verbatim in `spec.template.metadata.labels`. Copy-paste the block and verify character-for-character. A trailing space, a different value, or a missing key is enough to break the match. Modern Kubernetes validates this on admission and will reject manifests where the selector does not match the template, so you may catch this before the object even lands in the cluster.

---

**Pitfall 2: Editing an owned Pod directly and expecting the change to persist**

The tell: You `kubectl edit pod <name>`, save, and the change is silently reverted seconds later. Or the Pod is deleted and replaced with one that does not have your change.

Fix: Never edit a Pod that is owned by a controller for the purpose of making a lasting change. Edit the Deployment's Pod template (`kubectl edit deployment <name>` and change `spec.template`). Kubernetes will create a new ReplicaSet with a new template hash and roll out updated Pods. The old Pods are replaced. Your change is now in the source of truth, not a transient Pod spec.

---

**Pitfall 3: Treating replicas as having identity — surprised by new IPs and names after scaling or self-healing**

The tell: After a Pod is replaced following a delete or node failure, other services that stored the old Pod's IP address can no longer reach the app. Or monitoring dashboards show gaps because the Pod name changed.

Fix: Pod IPs and names are ephemeral. Never hard-code a Pod IP or name in any configuration. This is exactly the problem rung 4 solves: a Service gives you a stable virtual IP and DNS name that tracks whichever Pods are healthy at any moment. If you are feeling this pain now, the Service lesson is the direct answer.

---

**Pitfall 4: Using a Deployment for stateful workloads**

The tell: Your application needs stable hostnames (e.g., `db-0`, `db-1`) across restarts, or each replica needs its own persistent volume (database data directory, write-ahead log). A Deployment gives you none of this — Pods get random names and any volume they share is shared across all replicas (unless you mount separate PVCs manually, which is fragile).

Fix: Use a `StatefulSet` for workloads that require stable identity and per-replica persistent storage. The Deployment is the right default for stateless apps. Stateful infrastructure (databases, message queues, distributed caches) usually belongs in a StatefulSet or, better, as a managed cloud service outside the cluster. Do not fight the Deployment abstraction into a shape it was not built for.

---

**Pitfall 5: Mutating the live ReplicaSet directly**

The tell: You run `kubectl edit replicaset <rs-name>` and change the Pod template, expecting the Pods to update. Nothing changes — the existing Pods are untouched, and the next time the Deployment controller runs, it overwrites your edits to the ReplicaSet.

Fix: The ReplicaSet is owned by the Deployment. The Deployment's controller will overwrite manual changes to the ReplicaSet on the next sync cycle, just as the ReplicaSet's controller overwrites manual changes to owned Pods. The entire point of the ownership chain is that the top-level object is the source of truth. Always change the Deployment. Let the chain propagate downward.

---

**Pitfall 6: Forgetting that `kubectl scale` is imperative and will be overwritten by a subsequent `kubectl apply`**

The tell: You run `kubectl scale deployment my-app --replicas=5` to temporarily increase capacity. An hour later a teammate runs `kubectl apply -f deployment.yaml` where the file still says `replicas: 3`. Your five replicas are quietly scaled back down.

Fix: Treat the manifest file as the source of truth. If you scale imperatively for a quick fix, immediately update the manifest to match, or use something like a GitOps pipeline that keeps the file authoritative. For production workloads that auto-scale, omit the `replicas` field from the manifest and let a HorizontalPodAutoscaler (rung 8) own the replica count — a `kubectl apply` on a manifest with no `replicas` field will not overwrite HPA-managed counts.

---

## Terms used

- **Deployment** — The workhorse controller for stateless apps; it manages a ReplicaSet, owns the Pod template, and orchestrates rolling updates and rollbacks.

- **ReplicaSet** — The controller that maintains a specified number of identical Pod replicas matching a selector, recreating Pods when the count falls short.

- **Replica** — One of the identical Pod instances a controller maintains; replicas are interchangeable (treated as cattle, not pets) and get new IPs when recreated.

- **Label / Selector** — Key-value tags on objects (labels) and the queries that match them (selectors); the loose-coupling mechanism by which controllers and Services find the Pods they manage.

- **Pod** — The smallest deployable unit, wrapping one or more tightly-coupled containers that share a network namespace and can share storage.

- **Reconciliation loop** — The continuous process by which a controller compares desired state to observed state and takes action to close the gap.

- **Self-healing** — The cluster's automatic replacement or restart of failed Pods and rescheduling around dead nodes to maintain declared desired state.

- **Declarative model** — The Kubernetes operating principle where you describe the desired end state in YAML and the system continuously reconciles actual state toward it, rather than issuing imperative start/stop commands.

- **Controller-manager** — The control-plane component running the reconciliation loops behind built-in resources such as Deployments, ReplicaSets, and Services.

- **apply (kubectl apply)** — The declarative command that submits a manifest describing desired state to the cluster, creating or updating the object so reconciliation can drive reality toward it.

- **describe (kubectl describe)** — A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.

- **kubectl** — The command-line tool for talking to the cluster's API server to apply manifests and inspect or manipulate objects.

- **Manifest** — A YAML (or JSON) file declaring a Kubernetes object's desired state, submitted via kubectl apply.

- **StatefulSet / DaemonSet** — Sibling controllers to Deployment for stateful workloads (stable identity and storage) and per-node workloads respectively; named but out of this guide's deep scope.

- **Cluster** — A set of machines running Kubernetes as one logical system, comprising a control plane and one or more worker nodes.

---

## Going deeper

### Read

- The official Kubernetes documentation section on Deployments covers the full spec reference and the relationship between Deployments and ReplicaSets in authoritative detail. Start with the "Writing a Deployment Spec" page.
- The `ownerReferences` design is documented in the Kubernetes API concepts pages under "Garbage Collection." Reading it demystifies how the cascade delete chain actually works at the API level.

### Practice

- Apply a Deployment, then delete it with `--cascade=orphan` and observe that the ReplicaSet and Pods survive. Then manually delete the ReplicaSet and observe the Pods disappear. This traces the cascade logic concretely.
- Write two Deployments that accidentally use the same label on their Pods but different selectors. Apply them and watch what happens to the Pod counts — you are essentially introducing label collisions that confuse the ownership tracking.
- Run `kubectl get deployment my-app-deployment -o yaml` and read the full output. Find the `status` block: `observedGeneration`, `replicas`, `updatedReplicas`, `readyReplicas`, `availableReplicas`. These fields are how the Deployment reports the gap between desired and actual state. They are also what the HorizontalPodAutoscaler reads when deciding whether to scale.

### Bridge to Rung 4

You have now seen that when a Pod is deleted and replaced, it gets a new name and a new IP address. Run the self-healing exercise one more time and ask: if the other microservices in your cluster have a config entry that says "reach the app at 10.0.1.47" and the replaced Pod's new IP is "10.0.1.83", how do clients find the app reliably?

The answer is that they should not be reaching Pods by IP at all. They should be reaching a **Service** — a stable virtual IP and DNS name that the cluster keeps pointed at whichever Pods are healthy at any moment. The Service uses the same label-selector mechanism you learned in this lesson to find its backends. Rung 4 is the direct continuation of everything you built here.
