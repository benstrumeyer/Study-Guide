# Lesson 9 — RBAC, Security Context, and the Operational Model

> **A real cluster is a shared, contested environment**: controlling who can act, hardening what workloads can do, and reading the system's signals fluently are the three pillars that separate operators from administrators.

**Tier:** Expert  ·  **Lesson handle:** A least-privilege ServiceAccount + Role bound to one namespace, verified with `kubectl auth can-i`; a Deployment hardened with non-root read-only securityContext; and a runbook mapping CrashLoopBackOff / ImagePullBackOff / OOMKilled / Evicted to their first diagnostic steps.

---

## Intuition

Picture a large office building. When the company was tiny, everyone had a master keycard that opened every door — the server room, the finance vault, the executive floor. That was fine when there were eight people and everyone trusted everyone. Now there are eight hundred people and three separate tenants on different floors. The old master-keycard model is a liability.

So facilities installs a proper access-control system. They issue keycards that open only the doors each person legitimately needs. The junior developer's card opens the open-plan floor and the coffee machine. The DBA's card opens the database room but not the finance vault. The finance analyst's card is the reverse. Nobody — not even the sysadmin — gets a permanent pass to every room. Instead, the sysadmin has a temporary elevated card that logs every use and expires nightly.

That is RBAC in a Kubernetes cluster. **Roles** are the door-permission lists: "this keycard opens rooms 201, 203, and the copy room." **RoleBindings** are the act of issuing that keycard to a specific person. **ServiceAccounts** are the identity embedded in the keycard — not a human name but a machine identity, because most things opening doors in your cluster are Pods, not people.

Now extend the analogy to what the workers themselves can do once inside. Even if your keycard gets you into the server room, there are still rules: you cannot bring in an external drive, you cannot run processes as root on the shared server, you cannot modify the OS. Those rules are the **securityContext**: they constrain what a container can do at the Linux kernel level, independent of whether it was allowed to start at all.

The final layer of the analogy is the building operations desk. When something goes wrong — a door won't unlock, a tenant reports a smell, a sprinkler trips — there is a board of events and status lights. A seasoned operator glances at that board and knows immediately what kind of event they are looking at and what to check first. Kubernetes gives you the same board: Pod phases, container statuses, and the events stream. Rung 9 is learning to read that board without hesitation.

---

## What's actually happening

### RBAC — the authorization layer

Every request that arrives at the Kubernetes API server passes through a pipeline: authentication (who are you?), authorization (are you allowed to do this?), and admission (does this request conform to policy?). RBAC is the standard authorization mechanism.

**Roles and ClusterRoles**

A Role is an object that lives in a namespace and declares a set of allowed verbs on a set of resources. Verbs are things like `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`. Resources are things like `pods`, `deployments`, `secrets`, `configmaps`, `services`. A Role never grants permissions across namespace boundaries — it is scoped to the namespace it lives in.

A ClusterRole is structurally identical but cluster-scoped. It can grant permissions on namespace-scoped resources across all namespaces, and it can also grant permissions on cluster-scoped resources that do not belong to any namespace at all — nodes, PersistentVolumes, ClusterRoles themselves, and so on. Because of this reach, ClusterRoles should be granted sparingly.

A minimal example: a Role that allows a workload to read ConfigMaps in its own namespace.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: configmap-reader
  namespace: my-app
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
```

The `apiGroups: [""]` means the core API group (Pods, Services, ConfigMaps, Secrets all live there). Deployments live in `apps`, so they would be `apiGroups: ["apps"]`.

**RoleBindings and ClusterRoleBindings**

A RoleBinding connects a Role (or a ClusterRole, used in namespace scope) to one or more subjects. Subjects can be users, groups, or ServiceAccounts. In practice, workload identities are ServiceAccounts; human and CI identities depend on how your cluster authenticates them (certificates, OIDC tokens, etc.).

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: configmap-reader-binding
  namespace: my-app
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: my-app
roleRef:
  kind: Role
  name: configmap-reader
  apiGroup: rbac.authorization.k8s.io
```

One important nuance: you can bind a ClusterRole via a RoleBinding. When you do this, the ClusterRole's permissions are scoped down to the namespace the RoleBinding lives in. This is the standard pattern for reusable role templates — define the role once as a ClusterRole, bind it narrowly per namespace.

**The `default` ServiceAccount trap**

Every namespace gets a `default` ServiceAccount automatically. If you do not specify a ServiceAccount in a Pod spec, Kubernetes assigns `default`. This is fine as long as `default` has no RBAC permissions — and by default it does not. But in many clusters, someone at some point ran out of time, wanted a Pod to talk to the API server, and typed `kubectl create clusterrolebinding default-admin --clusterrole=cluster-admin --serviceaccount=some-namespace:default`. That command is a loaded gun pointed at every Pod in that namespace. Any container that is later compromised inherits cluster-admin access.

The discipline: create a named ServiceAccount for each workload, grant it only the permissions it actually needs, and leave `default` empty.

**Token mounting**

By default, Kubernetes mounts a ServiceAccount token as a file at `/var/run/secrets/kubernetes.io/serviceaccount/token` inside every Pod. This token is a signed JWT that the API server will accept. If your workload does not talk to the API server at all, you can and should disable this with `automountServiceAccountToken: false` — both on the ServiceAccount object and in the Pod spec. Disabling token mounting reduces blast radius: a compromised container cannot even attempt to use the API.

**Verifying permissions: `kubectl auth can-i`**

After creating a ServiceAccount and binding a Role, always verify before trusting. The tool is:

```
kubectl auth can-i get configmaps \
  --namespace my-app \
  --as system:serviceaccount:my-app:my-app-sa
```

This returns `yes` or `no`. You can also enumerate what a subject can do in a namespace:

```
kubectl auth can-i --list \
  --namespace my-app \
  --as system:serviceaccount:my-app:my-app-sa
```

Use this as a checklist, not a one-time action. After any RBAC change, re-run the relevant `can-i` checks for both what you want to allow and what you want to deny.

**Least-privilege discipline**

The default posture is: grant nothing, add only what the workload demonstrably needs, prefer namespace-scoped Roles over ClusterRoles, prefer narrow verbs (`get`, `list`) over broad ones (`*`), and never use `cluster-admin` for convenience. The wildcard verb `*` and the wildcard resource `*` are the RBAC equivalent of the master keycard — they exist, they are sometimes necessary for cluster operators, but they should never appear in application-level bindings.

When someone asks you to give a workload access to secrets "just to be safe," push back. Decide: which secrets, in which namespace, and which verbs exactly? If the workload only needs to read one specific secret, consider injecting it as an environment variable from a Deployment reference instead of granting the Pod API access to Secrets at all.

---

### SecurityContext — hardening at the Linux level

RBAC controls what objects in the Kubernetes API a Pod can manipulate. SecurityContext controls what the container process can do on the Linux host. These are orthogonal layers and both matter.

**Pod-level vs container-level**

`securityContext` can appear at the Pod spec level and at the individual container level. Pod-level settings apply to all containers in the Pod (and to init containers, unless overridden). Container-level settings override Pod-level for that container only. Use Pod-level for universal constraints; use container-level when one sidecar legitimately needs something different.

**`runAsNonRoot` and `runAsUser`**

Running as UID 0 (root) inside a container is dangerous even with container isolation. Many kernel vulnerabilities over the years have been exploitable only if the container process is root. The fix is simple:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
```

`runAsNonRoot: true` tells the kubelet to refuse to start the container if the image's default user is root (UID 0). `runAsUser: 1000` explicitly sets the UID. Both together are belt-and-suspenders: you are declaring intent and enforcing it. Your application image must be built to run as a non-root user — the base image's `USER` instruction must match. If your image only works as root, that is a build problem to fix, not a reason to skip this setting.

**`readOnlyRootFilesystem`**

Setting `readOnlyRootFilesystem: true` mounts the container's root filesystem as read-only. An attacker who compromises your container process cannot write malware to the filesystem, cannot modify binaries, cannot leave a backdoor. It is one of the highest-value, lowest-cost hardening measures available.

The practical objection is that some apps write to paths like `/tmp` or `/var/run`. The fix is to mount those specific paths as `emptyDir` volumes:

```yaml
volumeMounts:
  - name: tmp
    mountPath: /tmp
volumes:
  - name: tmp
    emptyDir: {}
```

Now the root filesystem is read-only except for the explicitly writable overlay. This is the right model: deny by default, punch holes where necessary.

**`allowPrivilegeEscalation: false`**

This prevents a process inside the container from gaining more privileges than its parent — specifically, it disables the Linux `setuid` and `setgid` mechanisms. Without this setting, even a non-root user could invoke a setuid binary and briefly become root. Set this to `false` on every container that does not explicitly need setuid.

**Dropping Linux capabilities**

Linux capabilities are a fine-grained decomposition of root privilege. Instead of "you are root and can do everything," capabilities break root powers into units: `NET_ADMIN` (configure network interfaces), `SYS_PTRACE` (attach debugger), `CHOWN` (change file ownership), and so on. A container that needs none of these should drop all capabilities:

```yaml
securityContext:
  capabilities:
    drop:
      - ALL
```

If the app genuinely needs one specific capability — say, `NET_BIND_SERVICE` to bind a port below 1024 — you add just that one back:

```yaml
securityContext:
  capabilities:
    drop:
      - ALL
    add:
      - NET_BIND_SERVICE
```

The discipline is drop-all-then-add-minimum, not allow-all-then-drop-known-bad.

**Seccomp**

Seccomp (secure computing mode) is a Linux kernel feature that restricts which system calls a process can make. Kubernetes lets you apply a seccomp profile via the securityContext. The `RuntimeDefault` profile, supported by most container runtimes, blocks a set of dangerous syscalls while allowing the overwhelming majority of what normal applications need. Enabling it is low-friction:

```yaml
securityContext:
  seccompProfile:
    type: RuntimeDefault
```

For workloads with well-understood syscall requirements, a custom `Localhost` profile gives even tighter control — but that requires authoring the profile file on the node, which is an advanced operational concern. `RuntimeDefault` is the right starting point for most workloads.

**Pod Security admission — enforcing baselines across namespaces**

Individual `securityContext` fields only matter if they are actually set. Pod Security admission (PSA) is the built-in enforcement mechanism that rejects or warns on Pods that violate a configured security standard at the namespace level.

There are three profiles:
- **privileged**: no restrictions. Used for infrastructure namespaces (kube-system, CNI, etc.).
- **baseline**: prevents known privilege escalation paths — host namespaces, hostPath volumes, privileged containers, but allows running as root. A reasonable default for most application namespaces.
- **restricted**: enforces `runAsNonRoot`, `readOnlyRootFilesystem`, dropped capabilities, no privilege escalation, and seccomp. The hardest setting and the one to target for security-sensitive workloads.

You configure PSA via namespace labels:

```yaml
# on the Namespace object
labels:
  pod-security.kubernetes.io/enforce: restricted
  pod-security.kubernetes.io/warn: restricted
  pod-security.kubernetes.io/audit: restricted
```

`enforce` rejects non-compliant Pods. `warn` allows them but emits a warning. `audit` logs them. Using `warn` and `audit` before switching to `enforce` is a safe migration path: you see what would break before it actually breaks.

---

### The operational model — reading the cluster under fire

An expert does not just configure correctly — they diagnose quickly. Kubernetes surfaces state through Pod phases, container statuses, and events. Reading these fluently is a learnable pattern.

**Pod phases**

A Pod's `.status.phase` field is the high-level summary:

- **Pending**: the Pod has been accepted but is not running yet — either waiting to be scheduled or waiting for an image pull or init containers.
- **Running**: at least one container is running (or starting/restarting).
- **Succeeded**: all containers exited with code 0 and will not restart. Normal for Jobs.
- **Failed**: all containers have exited and at least one exited non-zero, and the Pod's restart policy will not restart them.
- **Unknown**: the node is not reporting back — usually a node communication failure.

Phase alone is not enough. You also need to look at the per-container `state` (Running, Waiting, Terminated) and the `reason` inside the Waiting or Terminated state.

**CrashLoopBackOff**

The container started, ran, and crashed. The kubelet restarted it, it crashed again. After enough cycles, kubelet starts applying an exponential backoff between restarts — that's what "BackOff" means. The container is not stuck; it keeps trying, just with longer and longer pauses.

What it is not telling you: why the app is crashing. The phase tells you the pattern, not the cause.

First diagnostic step: `kubectl logs <pod-name> --previous`. The `--previous` flag fetches the logs from the previous container invocation (the one that died), not the current (probably still-starting) one. Read the last lines. The app either panicked, hit a missing dependency, failed a startup check, or ran out of memory for a different reason. The answer is almost always in the logs.

If the container crashes before producing logs, `kubectl describe pod <pod-name>` shows the container's exit code and termination message. Exit code 1 is generic failure. Exit code 137 is SIGKILL (often OOM, but could also be a liveness probe kill). Exit code 143 is SIGTERM.

**ImagePullBackOff**

The container image could not be fetched. The kubelet tried, failed, and is backing off between retries. No logs exist — the container never started.

Possible causes: the image name or tag is wrong (a typo, a tag that doesn't exist, a tag that was deleted); the registry requires authentication and the imagePullSecret is missing, wrong, or expired; the registry is unreachable from the node (network, firewall, private endpoint not configured); the image has a `latest` tag and the `imagePullPolicy` is `IfNotPresent` but the local node never pulled the latest version.

First diagnostic step: `kubectl describe pod <pod-name>` and read the Events section. The event message is usually specific — "authentication required," "not found," "connection refused." The event tells you which failure branch you are in. From there, fix the tag, create or repair the imagePullSecret, or fix the network path. Do not guess; read the event.

**OOMKilled**

The container exceeded its memory limit and the kernel's OOM killer terminated it. The container's status shows `Reason: OOMKilled`. The exit code is typically 137.

This is not a node problem. It is a resource-limit problem. Either the limit is too low for what the app genuinely needs, or the app has a memory leak, or the app is processing a larger payload than expected and spiking beyond its typical footprint.

First diagnostic step: `kubectl describe pod <pod-name>` to confirm the OOMKilled reason and look at the container's configured memory limit. Then check the app's metrics if available — what was its RSS at the time? Is this a spike or a gradual climb (leak)? A limit that is too low requires a Deployment edit. A leak requires fixing the application. Both are different from "give the node more memory," which will not help because the limit is enforced per-container, not per-node.

**Evicted**

The node ran low on a resource — typically memory or ephemeral storage — and evicted Pods in BestEffort QoS class first, then Burstable, then (only under extreme pressure) Guaranteed. An evicted Pod shows `Reason: Evicted` in its status and is not automatically rescheduled unless a controller owns it (if it is a Deployment, the ReplicaSet will create a replacement).

First diagnostic step: `kubectl describe node <node-name>` and look at the Conditions section. You will see conditions like `MemoryPressure: True` or `DiskPressure: True`. Check what the node's actual allocatable memory is versus what was requested by all the Pods on it. If many Pods are BestEffort (no requests set), a workload spike will cause cascading evictions. The fix is to set resource requests on every workload so QoS class becomes at least Burstable.

**`kubectl describe` as the primary surface**

`kubectl describe pod <name>` is the single most useful diagnostic command for Pod problems. Its output includes:

- The Pod's namespace, labels, node assignment, and IP
- Each container's image, current state, last state (with exit code), and restart count
- Mounts and volumes
- Resource requests and limits
- The Events section — a time-ordered list of what the control plane observed about this Pod

The Events section is where the cluster talks to you. A sequence like:

```
Normal   Scheduled   Successfully assigned my-app/my-pod to node-3
Normal   Pulling     Pulling image "my-registry/my-app:v1.2.3"
Warning  Failed      Failed to pull image: unauthorized
Warning  BackOff     Back-off pulling image
```

...tells a clear story. `kubectl get events --namespace my-app --sort-by='.lastTimestamp'` shows events cluster-wide for the namespace, which is useful when a Pod is evicted before you can describe it.

---

### Graceful termination

When a Pod is deleted — whether by a human, a rolling update, a node drain, or a scale-down — Kubernetes sends a sequence of signals:

1. The Pod is removed from all Service Endpoints so new traffic stops routing to it.
2. A `preStop` lifecycle hook runs (if defined), allowing the container to drain.
3. SIGTERM is sent to the main process (PID 1) in each container.
4. Kubernetes waits for `terminationGracePeriodSeconds` (default 30 seconds).
5. If any containers are still running, SIGKILL is sent and they are forcefully terminated.

The grace period is the window your app has to finish in-flight requests, close database connections, flush buffers, and exit cleanly. If the app exits before the grace period expires, Kubernetes proceeds immediately — the grace period is a maximum, not a fixed wait.

**Common termination failures**

The most common failure: the app ignores SIGTERM and keeps running until SIGKILL. This causes request drops and dirty state. The fix is to handle SIGTERM in the application — register a signal handler that drains active work and exits. For interpreted runtimes and frameworks, this is usually a matter of configuration.

The second common failure: the grace period is too short for the workload's actual drain time. A web server with 60-second long-poll clients, a queue worker mid-way through a batch, a database flushing a large write buffer — all of these need more than 30 seconds. Set `terminationGracePeriodSeconds` to a value that reflects what your workload actually needs.

The third common failure: setting a preStop sleep hook to create a delay without also handling SIGTERM, so the app exits immediately after SIGTERM despite the sleep. The hook runs concurrently with the main process and SIGTERM. The hook delay alone does not prevent SIGTERM from reaching the app.

The `preStop` hook is a YAML stanza under the container's `lifecycle`:

```yaml
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 5"]
```

A common use: sleep for a few seconds to let load balancers upstream finish draining connections before the app itself shuts down. This is a pragmatic band-aid for environments where traffic routing lag exceeds Kubernetes' endpoint removal propagation time.

---

### PodDisruptionBudget

A PodDisruptionBudget (PDB) caps how many replicas of a workload may be voluntarily disrupted at the same time. "Voluntary" means disruptions initiated by cluster operators — node drains for maintenance, node upgrades, the `kubectl drain` command, or cluster autoscaler scale-down. "Involuntary" means hardware failure, kernel panic, OOM on the node — these are not subject to PDB constraints.

A PDB with `minAvailable: 1` means: during voluntary disruptions, at least 1 replica must remain available at all times. If a workload has 3 replicas and you drain a node containing 2 of them, the drain will block after evicting the first until a replacement is scheduled and ready, before proceeding with the second.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: my-app
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: my-app
```

The alternative field is `maxUnavailable: 1`, which caps how many replicas may be unavailable simultaneously — usually equivalent but expressed as a ceiling rather than a floor.

**Why PDBs matter**

Without a PDB, `kubectl drain node-3` will evict every Pod on that node simultaneously. If all 3 replicas of your critical service happen to be on that node, your service goes to zero. This is a real and common incident. The fix is a PDB that prevents the cluster from creating that situation, plus anti-affinity rules (from rung 8) that spread replicas across nodes in the first place so fewer replicas live on any one node.

PDBs interact with rolling updates. During a Deployment rollout, the rolling update respects `maxUnavailable` — but a PDB can further constrain what is possible. If your PDB requires `minAvailable: 3` and your Deployment only has 3 replicas, a rolling update cannot proceed because it cannot evict the first old Pod without dropping below the PDB floor. The solution is to ensure your Deployment has enough replicas that the rolling update can proceed within the PDB constraint, or tune the PDB to allow the temporary dip.

---

## The workflow (copy this)

**Goal: create a scoped ServiceAccount, bind it, harden a Deployment, and produce a runbook.**

### Step 1 — Create the ServiceAccount

```bash
kubectl create serviceaccount my-app-sa --namespace my-app
```

Or in a manifest for GitOps:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: my-app
automountServiceAccountToken: false
```

Note `automountServiceAccountToken: false` — disable it unless the app actually calls the Kubernetes API.

### Step 2 — Create the Role

Decide the minimum needed. If the app reads ConfigMaps:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-app-role
  namespace: my-app
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
```

Apply: `kubectl apply -f role.yaml`

### Step 3 — Bind the Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-rolebinding
  namespace: my-app
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: my-app
roleRef:
  kind: Role
  name: my-app-role
  apiGroup: rbac.authorization.k8s.io
```

Apply: `kubectl apply -f rolebinding.yaml`

### Step 4 — Verify with `auth can-i`

```bash
# Should say "yes"
kubectl auth can-i get configmaps \
  --namespace my-app \
  --as system:serviceaccount:my-app:my-app-sa

# Should say "no"
kubectl auth can-i delete pods \
  --namespace my-app \
  --as system:serviceaccount:my-app:my-app-sa

# Should say "no"
kubectl auth can-i get secrets \
  --namespace my-app \
  --as system:serviceaccount:my-app:my-app-sa
```

All three checks must return the expected result before proceeding.

### Step 5 — Wire the ServiceAccount into the Deployment

```yaml
spec:
  template:
    spec:
      serviceAccountName: my-app-sa
```

### Step 6 — Add securityContext to the Deployment

At the Pod level and container level:

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: my-app
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

### Step 7 — Set terminationGracePeriodSeconds and a preStop hook

Adjust 30 seconds to match your actual drain requirements:

```yaml
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: my-app
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 10"]
```

### Step 8 — Apply a PodDisruptionBudget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: my-app
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: my-app
```

### Step 9 — Test the runbook

Deliberately simulate failures in a non-production environment:

- Set a wrong image tag → observe ImagePullBackOff → run `kubectl describe`
- Set a memory limit lower than the app needs → observe OOMKilled
- Kill the app process inside the container → observe CrashLoopBackOff → fetch `--previous` logs

Each simulation should feel routine, not stressful, before you operate a production cluster.

---

## Produce the artifact

### RBAC manifests

```yaml
# serviceaccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: my-app
automountServiceAccountToken: false
---
# role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-app-role
  namespace: my-app
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
---
# rolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-rolebinding
  namespace: my-app
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: my-app
roleRef:
  kind: Role
  name: my-app-role
  apiGroup: rbac.authorization.k8s.io
```

### Hardened Deployment fragment

```yaml
# deployment-hardened.yaml (relevant sections)
spec:
  replicas: 3
  template:
    spec:
      serviceAccountName: my-app-sa
      terminationGracePeriodSeconds: 60
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: my-app
          image: my-registry/my-app:v1.0.0
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "500m"
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 10"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
---
# pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: my-app
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: my-app
```

### Symptom-to-first-step runbook

```
KUBERNETES INCIDENT RUNBOOK — FOUR COMMON SYMPTOMS
====================================================

SYMPTOM: CrashLoopBackOff
  What it means : Container keeps crashing; kubelet applies exponential backoff between restarts.
  First step    : kubectl logs <pod> --previous
  Secondary     : kubectl describe pod <pod>  → check exit code in Last State section
  Not the cause : Do NOT assume infrastructure. The problem is in the app.

SYMPTOM: ImagePullBackOff
  What it means : Image cannot be fetched; retrying with backoff. Container never started.
  First step    : kubectl describe pod <pod>  → read the Events section; the error is explicit.
  Branch A      : Wrong image name/tag → fix image field in Deployment
  Branch B      : Auth failure         → check imagePullSecret is present and valid
  Branch C      : Registry unreachable → check DNS / network path from node to registry

SYMPTOM: OOMKilled
  What it means : Container exceeded its memory limit; kernel OOM-killed it.
  First step    : kubectl describe pod <pod>  → confirm Reason: OOMKilled, read limits
  Branch A      : Limit too low → raise memory limit in Deployment
  Branch B      : App memory leak → profile and fix application; limit raise is temporary
  Branch C      : Spike workload → consider raising limit and adding HPA
  Not the cause : This is NOT a node memory problem; it is a per-container limit.

SYMPTOM: Evicted
  What it means : Node reclaimed resources under pressure; Pod was terminated.
  First step    : kubectl describe node <node>  → check Conditions for MemoryPressure/DiskPressure
  Secondary     : Check evicted Pod's QoS class (kubectl get pod <pod> -o yaml | grep qosClass)
  Branch A      : BestEffort pods → add resource requests to all workloads
  Branch B      : Many evictions → investigate node over-commitment and provisioning
  Note          : ReplicaSet/Deployment owners will reschedule automatically.
```

---

## Pitfalls

**Pitfall 1: Granting cluster-admin or wildcard verbs for convenience**
The tell: a RoleBinding or ClusterRoleBinding that references `cluster-admin`, or a Role with `verbs: ["*"]` or `resources: ["*"]`. Often introduced under time pressure during initial setup.
Fix: audit with `kubectl get clusterrolebindings -o yaml | grep -A5 cluster-admin` and `kubectl get rolebindings -A -o yaml`. For each binding, determine what verbs and resources the workload actually needs and replace the wildcard with a scoped Role. Remove the broad binding after the narrow one is verified.

**Pitfall 2: Running containers as root with a writable root filesystem**
The tell: no `securityContext` block at all, or `runAsNonRoot` absent, and `readOnlyRootFilesystem` absent. This is the default for most container images not explicitly hardened.
Fix: add `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, and `allowPrivilegeEscalation: false` as a minimum. Add `emptyDir` mounts for any paths the app legitimately writes to. Fix the container image to use a non-root `USER` instruction if the image defaults to root.

**Pitfall 3: Ignoring `kubectl describe` events during debugging**
The tell: you are checking application logs, Googling the status string, or restarting the Pod without first reading the Events section of `kubectl describe pod`.
Fix: make `kubectl describe pod <name>` the unconditional first step for any Pod anomaly. The Events section frequently contains the entire explanation — authentication failed, image not found, node resource pressure, probe failure sequence — in plain English, with timestamps.

**Pitfall 4: No PodDisruptionBudget, so a node drain takes the whole service to zero**
The tell: Deployments with multiple replicas but no PDB in the namespace. Identified during a maintenance window when `kubectl drain` evicts all replicas simultaneously.
Fix: every Deployment in a production namespace with more than one replica should have a corresponding PDB with `minAvailable: 1` (or a percentage). Add anti-affinity rules to spread replicas across nodes so a single drain never hosts all replicas. Combine PDB with `topologySpreadConstraints` or `podAntiAffinity` for defense in depth.

**Pitfall 5: Grace period too short, causing dirty termination**
The tell: periodic request errors or data corruption correlated with rolling updates or scale-down events. `kubectl describe pod` shows containers being SIGKILL'd (exit code 137 without OOMKilled reason). `terminationGracePeriodSeconds` is at or below the default 30.
Fix: measure how long the app's actual drain takes — finish in-flight requests, close DB connections, flush queues. Set `terminationGracePeriodSeconds` to that value plus a safety margin. Ensure the app handles SIGTERM and initiates a clean shutdown, not an immediate exit. A preStop sleep hook alone does not substitute for SIGTERM handling.

**Pitfall 6: Assuming OOMKilled is a node capacity problem**
The tell: an operator raising memory on the node, or adding a node, after seeing OOMKilled — without looking at the container's configured memory limit.
Fix: OOMKilled is enforced by the container runtime against the container's limit, not by the node's available memory. The node could have 500 GiB of free RAM and still OOMKill a container that exceeds its 256 MiB limit. Always check the limit first. If the limit is appropriate and the app still exceeds it, the problem is in the application.

---

## Terms used

- **RBAC (Role-Based Access Control)**: The authorization system built from Roles/ClusterRoles (sets of allowed verbs on resources) bound to subjects, enforcing least privilege.
- **Role / RoleBinding**: RBAC objects that grant a set of permissions within a single namespace and bind them to subjects such as users or ServiceAccounts.
- **ClusterRole / ClusterRoleBinding**: RBAC objects that grant permissions cluster-wide (across all namespaces or on cluster-scoped resources) and bind those permissions to subjects.
- **ServiceAccount**: The identity a Pod authenticates as to the API server, to which RBAC permissions are granted.
- **securityContext**: Settings that harden a Pod or container, such as running as non-root, dropping Linux capabilities, a read-only root filesystem, and disallowing privilege escalation.
- **Admission control**: A stage in the API server pipeline that validates or mutates objects after authentication/authorization but before persistence; Pod Security admission enforces privileged/baseline/restricted baselines.
- **Pod Security admission**: A built-in admission mechanism enforcing privileged, baseline, or restricted security standards on Pods at the namespace level.
- **CrashLoopBackOff**: A Pod status indicating a container keeps crashing on start, so the kubelet restarts it with increasing backoff delays; signals an app-level failure to investigate via logs.
- **ImagePullBackOff**: A Pod status indicating the container image could not be fetched (wrong name/tag, missing registry credentials, or registry unreachable), with retries backing off.
- **OOMKilled**: A container status indicating it exceeded its memory limit and was killed by the kernel's out-of-memory handler.
- **Evicted**: A Pod status indicating the node reclaimed its resources (e.g. memory or disk pressure) and terminated the Pod.
- **Pod phase**: The high-level lifecycle state of a Pod (Pending, Running, Succeeded, Failed, Unknown).
- **Operational model**: The discipline of running a cluster as a live system: reading events and Pod phases, handling graceful termination, and protecting availability.
- **terminationGracePeriodSeconds**: The window between SIGTERM and SIGKILL during Pod termination, allowing the app to drain in-flight work and shut down cleanly.
- **preStop hook**: A container lifecycle hook that runs before SIGTERM during termination, used to drain connections gracefully.
- **PodDisruptionBudget (PDB)**: An object that caps how many replicas may be voluntarily disrupted at once (e.g. during a node drain or upgrade), protecting availability.
- **describe (kubectl describe)**: A command that prints an object's detailed state plus its recent events, the primary first stop when debugging why something is not working.
- **Base64 (Secrets)**: The encoding Kubernetes Secrets use by default; it is reversible obfuscation, not encryption, so Secret data is readable by anyone with object or etcd access unless encryption at rest and tight access control are added.
- **QoS class**: The Quality-of-Service classification (Guaranteed, Burstable, BestEffort) derived from a Pod's requests and limits, determining eviction priority under resource pressure.
- **Eviction**: The act of terminating Pods to reclaim node resources under pressure; order is governed by QoS class, with BestEffort evicted first.
- **Namespace**: A logical partition of a cluster used to scope names, access control, and quotas across teams, environments, or applications.
- **API server**: The control-plane component that is the single front door to the cluster: it authenticates, authorizes, admits, validates, and persists every object to etcd, and everything else reads/writes state through it.

---

## Going deeper

**Read:**
- The official Kubernetes RBAC documentation covers the full subject and group model, aggregated ClusterRoles, and common built-in roles. Worth reading for the nuances that this lesson summarizes.
- The Pod Security Standards documentation defines exactly which fields each profile (privileged/baseline/restricted) constrains — useful when migrating existing workloads to `enforce: restricted`.
- The Linux capabilities man page (`man 7 capabilities`) is the ground truth for what each capability actually allows; worth skimming to understand why dropping ALL is the right default.

**Practice:**
- Set up a test namespace, create a ServiceAccount with a scoped Role, and iterate through `kubectl auth can-i` checks until you can enumerate what is and is not permitted without checking the manifest.
- Take a real application Deployment and apply the full securityContext hardening. Find and fix every path it writes to by mounting `emptyDir` volumes. Verify it still functions correctly.
- In a test environment, deliberately trigger each of the four runbook symptoms: write a container image that segfaults (CrashLoopBackOff), misspell an image tag (ImagePullBackOff), run a container that allocates memory until it exceeds its limit (OOMKilled), and create a node with heavy BestEffort Pods and watch eviction order.
- Drain a node with multiple replicas of a Deployment that has no PDB, observe the outage, add the PDB, and drain again to confirm the difference.

**Bridge to Rung 10:**
Rung 9 treats the cluster as an operational system — you control access, harden workloads, and respond to failures. Rung 10 steps back further: you trace a request all the way from a client through the control plane, the scheduler, the kubelet, and the container runtime. You make architectural decisions — managed vs self-managed, when Kubernetes is the right tool at all, how to think about the total platform as a product rather than an installation. The RBAC and securityContext work from this lesson becomes one layer in that larger architecture view: not just "how do I configure this" but "how does this fit into the responsibility model of the platform team vs the application teams."
