# L05 — Configuration, Secrets, Namespaces, and Resources

> **The baked-in config problem**: the moment you hard-code a database URL, an API key, or even a log level into your container image, that image becomes environment-specific — you can't promote it from staging to production without rebuilding, and you've probably shipped a credential into your registry.

**Tier:** Intermediate  ·  **Lesson handle:** An app running in a dedicated namespace that reads a setting from a ConfigMap (env var) and a credential from a Secret (mounted file), with CPU/memory requests and limits set, plus a written note on why the Secret is not really encrypted and what you plan to do about it.

---

## Intuition

Picture a modern commercial kitchen. The chef (your application container image) is the same person every shift — same skills, same training, same knife technique. What changes between a Tuesday lunch service and a Saturday dinner rush is the **settings sheet** pinned to the pass: which supplier delivered the fish today, what the specials are, where the walk-in keys are kept. The chef doesn't need to be retrained for each service. You just swap the settings sheet.

That settings sheet comes in two flavors in Kubernetes. The first is a **ConfigMap** — the whiteboard near the door that everyone in the kitchen can read: "tonight's fish is halibut, service starts at 6, table count is 40." Non-sensitive, freely visible. The second is a **Secret** — the safe in the manager's office that holds the cash drawer combination and the liquor license code. Still a piece of paper with text on it, but locked away, or at least supposed to be.

Now zoom out and picture the whole restaurant building. The kitchen occupies one floor. The private dining room is on another floor. The staff locker rooms are on a third. Each floor is a **namespace**: same building (cluster), shared infrastructure (nodes, network), but logically partitioned. A napkin dropped on the kitchen floor doesn't appear on the private dining room floor. A quota for how many tables the kitchen can set doesn't affect the private dining room's quota. The floors don't bleed into each other unless you explicitly build a staircase.

Finally, think about **desk reservations** in an open-plan office. Each employee reserves a desk of a certain size — enough for two monitors, a keyboard, a coffee mug. That reservation is their **request**: the building manager guarantees that space exists before they show up. But the employee also has a **limit**: they can temporarily spread papers into the next seat if it's empty, but they cannot commandeer the whole row permanently. If they exceed the hard space limit, facilities removes their stuff. In Kubernetes, "removes their stuff" means either throttling CPU or — for memory — killing the container outright. The request is a promise to the scheduler; the limit is a hard ceiling enforced at runtime.

Those three analogies — settings sheet, office floor, desk reservation — are the whole lesson. Everything else is mechanism.

---

## What's actually happening

### ConfigMaps: externalizing non-sensitive configuration

A ConfigMap is a Kubernetes object in the `v1` API group. It holds a flat map of string keys to string values (or to multi-line file-like blobs). Nothing about it is special at the storage layer — it lives in etcd alongside your Pods and Services, readable by anyone with the right RBAC permissions.

You create one from literals on the command line, from a file, or from a full YAML manifest. The manifest form is the one you should keep in version control:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: my-app
data:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  database.properties: |
    host=postgres.my-app.svc.cluster.local
    port=5432
    pool_size=10
```

The `data` field can hold simple key-value pairs or multi-line file content — note `database.properties` above is treated as a single value whose contents look like a file.

**Injecting as environment variables.** In your Pod spec's `containers[].env` or `containers[].envFrom` section you reference the ConfigMap:

```yaml
envFrom:
  - configMapRef:
      name: app-config
```

This injects every key in the ConfigMap as an environment variable. If you want only specific keys:

```yaml
env:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: LOG_LEVEL
```

**Injecting as mounted files.** Alternatively, mount the ConfigMap as a volume. Each key becomes a file inside the mounted directory:

```yaml
volumes:
  - name: config-vol
    configMap:
      name: app-config
containers:
  - name: app
    volumeMounts:
      - name: config-vol
        mountPath: /etc/config
```

After mounting, `/etc/config/LOG_LEVEL` contains `info`, and `/etc/config/database.properties` contains the multi-line block.

**Update semantics — a real nuance.** When you update a ConfigMap, the behavior your running Pod sees depends on how you injected it. Environment variables are snapshotted at Pod startup: the process has a copy of the value baked into its environment, and it will not see the new value until the Pod is restarted. Mounted files, on the other hand, are eventually updated in place by the kubelet — the files on disk will change without a Pod restart. "Eventually" means there is a sync period (the kubelet's sync interval and a ConfigMap cache TTL), so it is not instant. Your application still needs to watch for file changes and re-read them; it is not automatic at the application level. The exact timing behavior is an implementation detail of the kubelet version running in your cluster — consult current documentation rather than assuming specific latencies.

The practical takeaway: if your app reads config once at startup (most apps do), env vars and mounted files are functionally equivalent and you need a rollout to pick up changes either way. If your app watches a config file and hot-reloads (feature flags, log levels), mounted files give you the plumbing; env vars give you nothing.

### Secrets: the centerpiece of honesty

A Secret looks almost identical to a ConfigMap in structure, but uses `data` with base64-encoded values (or `stringData` which Kubernetes will encode for you):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-credentials
  namespace: my-app
type: Opaque
data:
  DB_PASSWORD: c3VwZXJzZWNyZXQ=   # base64 of "supersecret"
  API_KEY: dG9rZW4tMTIz           # base64 of "token-123"
```

Now the blunt truth that every Kubernetes operator needs to internalize:

**Base64 is not encryption.** It is a reversible encoding. Anyone who can run `kubectl get secret app-credentials -o yaml` will see the base64 strings, and anyone who can pipe that through `base64 --decode` will have the plaintext. Anyone with direct access to etcd — the key-value store that backs your cluster — can read all Secrets in plaintext unless you have configured encryption at rest. By default, most Kubernetes distributions do not enable encryption at rest. The word "Secret" is a category name, not a security guarantee.

What does actually protect Secrets:

1. **Encryption at rest** — configuring the API server to encrypt etcd data using a KMS (key management service) provider or a local key. This means the data sitting on disk in etcd is ciphertext. It is a cluster-level configuration, not a per-Secret option.
2. **Tight RBAC** — ensuring that only the ServiceAccounts and humans who legitimately need a Secret can read it. The `get`/`list`/`watch` verbs on Secrets should be restricted, not handed out with broad namespace-level bindings.
3. **External secret managers** — tools like HashiCorp Vault, AWS Secrets Manager, or GCP Secret Manager store the actual secret value outside the cluster and inject it into Pods at runtime via operator or sidecar patterns. The Kubernetes Secret object may hold only a reference or a short-lived token, not the credential itself. This is the most secure pattern for production.
4. **Never logging Secret values** — applications that print their full environment on startup (very common in debugging setups) will leak Secret values into log streams. Scrub logs or use mounted files (discussed next).
5. **Never committing Secret manifests to git** — a Secret YAML in your repository is a plaintext credential in your version history, forever. Use sealed-secrets, SOPS, or a CI/CD secrets injection pattern instead.

**Injection: same two paths as ConfigMap.** You can inject Secrets as environment variables:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: app-credentials
        key: DB_PASSWORD
```

Or as mounted files:

```yaml
volumes:
  - name: credentials-vol
    secret:
      secretName: app-credentials
containers:
  - name: app
    volumeMounts:
      - name: credentials-vol
        mountPath: /etc/credentials
        readOnly: true
```

**Env vars vs. mounted files for Secrets — a real tradeoff.** Environment variables are convenient but have a well-known problem: they leak. A process's environment is visible to all child processes it spawns, shows up in `/proc/<pid>/environ` on Linux, gets printed by debugging tools, and appears in crash dumps. For non-sensitive config, this is fine. For database passwords and API keys, it is a meaningful attack surface.

Mounted files are better for credentials. The file lives in a `tmpfs` mount (in-memory, never written to node disk), is only accessible to the process that can read the path, rotates when the Secret is updated (with the same kubelet sync caveat as ConfigMaps), and does not bleed into child process environments. The tradeoff is that your application must read from a file path rather than an environment variable — a small code change, but worth it for sensitive values.

The practical pattern: use env vars for non-sensitive config (log levels, feature flags, service URLs), use mounted files for credentials (passwords, tokens, TLS certificates).

### Namespaces: floors in the building

A namespace is a logical partition of the cluster's API surface. Within a namespace, names must be unique. Across namespaces, they do not need to be. `Service/postgres` can exist in both `team-a` and `team-b` without conflict.

Common partitioning strategies:

- **By environment**: `staging`, `production`, `development` — all in the same cluster.
- **By team**: `payments`, `identity`, `catalog` — each team owns their floor.
- **By application**: `my-app`, `my-app-workers`, `monitoring` — finer-grained isolation within a team.

None of these is universally correct. Many organizations mix them: one cluster per environment (true isolation at the infrastructure level), namespaces per team within each cluster.

**Creating a namespace** is one line of YAML:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-app
```

Or `kubectl create namespace my-app`. Everything you then create — Pods, ConfigMaps, Secrets, Services, Deployments — should specify `namespace: my-app` in its metadata.

**The `default` namespace trap.** When you omit a namespace in a manifest or a `kubectl` command, the object lands in `default`. This is fine for experiments. In any shared or production cluster it is a significant problem: no quota enforcement, RBAC policies tend to be broad there, names collide between teams, and you have no logical isolation. Treat `default` as a sandbox and move everything real into named namespaces.

**Namespaced vs. cluster-scoped resources.** Not everything lives in a namespace. This is a common point of confusion.

Namespaced resources (they belong to a specific namespace):
- Pod, Deployment, ReplicaSet, Service, ConfigMap, Secret
- ServiceAccount, Role, RoleBinding
- ResourceQuota, LimitRange
- PersistentVolumeClaim, Ingress

Cluster-scoped resources (they exist at the cluster level, not inside any namespace):
- Node
- PersistentVolume (the cluster-wide storage resource; PVCs that claim it are namespaced)
- ClusterRole, ClusterRoleBinding
- Namespace itself
- StorageClass, IngressClass

This matters for RBAC: a Role can only grant access to namespaced resources within its own namespace. To grant access to cluster-scoped resources — or to grant access across all namespaces — you need a ClusterRole.

**ResourceQuota and LimitRange: namespace-level governance.** Two objects control how much a namespace can consume.

A `ResourceQuota` caps the total resources a namespace may request or consume:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-app-quota
  namespace: my-app
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
```

This means all Pods in `my-app` combined may not request more than 4 CPU cores or 8 GiB of memory. If a new Pod would exceed the quota, its creation is rejected.

A `LimitRange` sets default and maximum resource values per container in the namespace. This is useful when you want to ensure that every container has some requests/limits even if the developer didn't specify them:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: my-app-limits
  namespace: my-app
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: 256Mi
      defaultRequest:
        cpu: "100m"
        memory: 128Mi
      max:
        cpu: "2"
        memory: 2Gi
```

LimitRange and ResourceQuota together let a platform team hand a namespace to an application team with guardrails: the app team can deploy freely within their allocation, but cannot accidentally consume the whole cluster.

### Resource requests and limits: the scheduling contract

Every container in a Pod can specify two numbers for CPU and memory: a **request** and a **limit**.

```yaml
containers:
  - name: app
    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"
      limits:
        cpu: "500m"
        memory: "512Mi"
```

**CPU is expressed in millicores**: `250m` is a quarter of one CPU core. `1` or `1000m` is one full core. CPU is a compressible resource — you can throttle it without killing the process.

**Memory is expressed in bytes** with suffixes: `Mi` (mebibytes), `Gi` (gibibytes). Memory is incompressible — you cannot partially give it back. If a container needs more memory than its limit allows, the kernel's out-of-memory handler kills it and you see `OOMKilled` in `kubectl describe pod`.

**Requests: the scheduler's currency.** When the scheduler places a new Pod, it looks at the sum of all existing containers' resource requests on each node and compares against the node's allocatable capacity. A node with 4 allocatable CPU cores and 3 CPU cores already requested has 1 core of headroom. A Pod requesting 1.5 cores will not be placed there — it goes to another node, or it sits `Pending` if no node has headroom.

This is important: the scheduler does not look at actual usage. It looks at requested capacity. A node can be sitting at 10% actual CPU usage but be "full" in the scheduler's view if requests add up to its capacity. This is why setting accurate requests matters — if you request far more than you use, you waste scheduling headroom and your Pods will struggle to place on small clusters.

**Limits: the runtime ceiling.** After a Pod is placed and running, the container runtime enforces limits via Linux cgroups. CPU limits create a throttle — if a container tries to use more than its CPU limit, the kernel simply doesn't schedule those CPU cycles. The container is still running; it is just slower. Memory limits create a hard wall — if a container's memory usage crosses the limit, the kernel OOM-kills the container immediately. The kubelet then restarts it, and you see `OOMKilled` in events.

**The gap between request and limit is burst room.** A container with `request: 250m` and `limit: 500m` runs at a quarter-core baseline but can burst to half a core when the node has spare capacity. This is the `Burstable` QoS class. We will go deeper into QoS classes and their eviction implications in Rung 8; for now, know that the gap exists and that you are trading predictability for efficiency.

**Why setting these matters — three failure modes if you don't:**

1. **Noisy-neighbor starvation.** Without limits, a single misbehaving container can consume all CPU on a node and starve every other workload sharing that node. You get intermittent slowness across unrelated services with no obvious cause.

2. **Unschedulable Pods.** Without requests, the scheduler treats the Pod as needing zero resources and places it anywhere. At runtime, the container uses real resources that the scheduler didn't account for. The node can become overloaded without any Pod appearing "over quota." Conversely, if a ResourceQuota requires all Pods to have requests set, a Pod with no requests is rejected at admission.

3. **Surprise OOMKills.** Without memory limits, a container with a memory leak runs unchecked until the node itself runs out of memory. At that point the kubelet begins evicting Pods under pressure — typically the ones with the lowest QoS class first. Pods that set no requests or limits are `BestEffort` class and are the first to be evicted. Setting a reasonable memory limit means you get a targeted kill of the leaking container rather than an eviction cascade across everything on the node.

**Limit equal to request: the hidden cost.** A common mistake is setting request equal to limit, thinking this is "safe" or "predictable." It is predictable — it guarantees your container runs in the `Guaranteed` QoS class and is last to be evicted. But if your limit is set conservatively and your app occasionally spikes, you will hit CPU throttling or memory OOMKills even though the node has abundant spare capacity. The node could have given you the resources; the limit wouldn't let you take them. Setting limit somewhat above request (within reason) gives your app room to breathe.

---

## The workflow (copy this)

This workflow deploys a simple application in its own namespace, reading config from a ConfigMap and a credential from a Secret, with resources set.

**Step 1: Create the namespace.**

```bash
kubectl apply -f namespace.yaml
```

Verify: `kubectl get namespace my-app`

**Step 2: Create the ConfigMap.**

```bash
kubectl apply -f configmap.yaml
```

Verify: `kubectl describe configmap app-config -n my-app`

**Step 3: Create the Secret.**

```bash
kubectl apply -f secret.yaml
```

Verify: `kubectl get secret app-credentials -n my-app` — confirm it exists. Do not `describe` or `get -o yaml` the Secret in shared terminals.

**Step 4: Deploy the application with env var injection (ConfigMap) and mounted file injection (Secret), and resources set.**

```bash
kubectl apply -f deployment.yaml
```

**Step 5: Verify the Pod is running and scheduled.**

```bash
kubectl get pods -n my-app
kubectl describe pod <pod-name> -n my-app
```

Look at the `Events` section. If the Pod is `Pending`, the scheduler may have rejected it due to insufficient resources — check the event message.

**Step 6: Verify the env var is present inside the container.**

```bash
kubectl exec -n my-app <pod-name> -- printenv LOG_LEVEL
```

Expected output: `info`

**Step 7: Verify the mounted credential file is present.**

```bash
kubectl exec -n my-app <pod-name> -- cat /etc/credentials/DB_PASSWORD
```

You should see the plaintext credential. This is the moment to feel appropriately uncomfortable — the Secret is "secret" only in name unless you have hardened the cluster.

**Step 8: Write the Secret protection note** (see "Produce the artifact" below).

**Step 9: Inspect resource allocation.**

```bash
kubectl top pod -n my-app
```

(Requires metrics-server to be running.) Compare actual usage against your requests to calibrate whether your numbers are reasonable.

---

## Produce the artifact

A four-file manifest set plus the Secret protection note.

### namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-app
```

### configmap.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: my-app
data:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
```

### secret.yaml

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-credentials
  namespace: my-app
type: Opaque
stringData:
  DB_PASSWORD: "replace-me-never-commit-this"
  API_KEY: "replace-me-never-commit-this"
```

> Note: `stringData` lets you write plaintext and Kubernetes encodes it. Do not commit this file to git with real values. Use sealed-secrets, SOPS, or a secrets injection pipeline.

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: my-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: app
          image: my-app:latest

          # ConfigMap injected as env var (non-sensitive config)
          envFrom:
            - configMapRef:
                name: app-config

          # Resources: request drives scheduling, limit drives throttling/OOM
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"

          # Secret injected as mounted files (preferred for credentials)
          volumeMounts:
            - name: credentials-vol
              mountPath: /etc/credentials
              readOnly: true

      volumes:
        - name: credentials-vol
          secret:
            secretName: app-credentials
```

### Secret protection note (write this in your team's runbook or README)

```
SECRET PROTECTION STATUS — my-app namespace
============================================

Current posture:
  - Secrets are base64-encoded in etcd (DEFAULT — NOT encrypted at rest).
  - Kubernetes Secrets are readable by anyone with kubectl get secret
    access or direct etcd access.
  - Secret manifests are NOT committed to git (use sealed-secrets / SOPS
    / CI secrets injection — never raw YAML with real values).

Planned mitigations (prioritize in order):
  1. [ ] Enable encryption at rest on the API server (KMS provider or
         local key) — blocks etcd-level reads.
  2. [ ] Restrict RBAC: no broad "get secrets" grants; ServiceAccounts
         get only the Secrets they need.
  3. [ ] Migrate to external secret manager (Vault / AWS Secrets Manager /
         GCP Secret Manager) for production credentials.
  4. [ ] Audit application logs — ensure DB_PASSWORD and API_KEY values
         are never logged.

Until step 3 is complete, treat cluster access as equivalent to
credential access.
```

---

## Pitfalls

**Pitfall 1: Treating Secrets as encrypted**
The word "Secret" implies security. The default reality is base64 encoding. The tell: you run `kubectl get secret my-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 --decode` and see your plaintext password in under three seconds. Fix: internalize the distinction immediately. Audit your cluster's encryption-at-rest configuration (`kubectl get apiserver -o yaml` or check your cloud provider's console). Until encryption is confirmed and RBAC is locked down, treat Kubernetes Secrets as mildly inconvenient plaintext.

**Pitfall 2: Committing Secret YAML to git**
You generate a Secret manifest, test it locally, and commit it with the rest of your infrastructure-as-code. Now your password is in the git history of every developer's laptop, your CI server's clone, and potentially a public repository. The tell: `git log --all -p | grep -i password` returns hits in Secret YAML. Fix: add `*secret*.yaml` patterns to `.gitignore`, use `stringData` only for local dev with placeholder values, and use sealed-secrets or SOPS to encrypt Secret manifests before they touch version control.

**Pitfall 3: No resource requests — BestEffort and first to be evicted**
A deployment with no `resources` block runs as `BestEffort` QoS. The tell: your Pod disappears under node pressure with reason `Evicted` and you can't figure out why it was "randomly" killed. Fix: always set requests (and limits) for every container. Use a `LimitRange` on the namespace to inject defaults for teams that forget. A request of even `50m` CPU and `64Mi` memory moves you out of BestEffort into Burstable and gives the scheduler accurate placement data.

**Pitfall 4: Limit equals request with no headroom, causing spurious throttling**
You read that `Guaranteed` QoS (request == limit) is the safest class and set them equal for all containers. Your app handles bursty traffic and starts showing high latency in metrics even though node CPU usage looks modest. The tell: `kubectl top pod` shows your app near its request constantly, and `kubectl describe node` shows throttled CPU in container stats. Fix: give your limit room above the request — a factor of two is a reasonable starting point for general-purpose services. Tune based on observed peak usage from `kubectl top pod` or your metrics system over time.

**Pitfall 5: Living in the `default` namespace**
Quick experiments land in `default` and never get moved. Over time, `default` becomes a grab-bag of production-ish workloads with no quota, loose RBAC, and name collisions. The tell: `kubectl get pods` (no namespace flag) returns a mix of old experiments, staging services, and something that looks critical but has no owner. Fix: adopt a rule — named namespaces for everything that matters, `default` only for throwaway experiments that get deleted the same day. Add a `LimitRange` and `ResourceQuota` to `default` to make the cost of ignoring namespaces visible.

**Pitfall 6: Expecting env-var config to hot-reload**
You update a ConfigMap and wait for your app to pick up the new log level — it doesn't. You check the Pod, the container is still running with the old value. The tell: `kubectl exec -- printenv LOG_LEVEL` returns the old value even after the ConfigMap was updated. Fix: understand the model. Env vars are snapshotted at Pod start. To pick up a ConfigMap change via env var, the Pod must be restarted — trigger a rollout with `kubectl rollout restart deployment/my-app -n my-app`. If you need live config updates without restarts, switch to mounted files and write application code that watches the file for changes.

---

## Terms used

- **Base64 (Secrets)** — The encoding Kubernetes Secrets use by default; it is reversible obfuscation, not encryption, so Secret data is readable by anyone with object or etcd access unless encryption at rest and tight access control are added.

- **BestEffort** — The QoS class for Pods with no resource requests or limits; first to be evicted under node resource pressure.

- **Burstable** — The QoS class for Pods that set requests below limits, allowing them to burst above their reservation while remaining more protected than BestEffort under pressure.

- **ConfigMap** — An object holding non-sensitive configuration as key-value or file-like data, injectable into containers as environment variables or mounted files.

- **Eviction** — The act of terminating Pods to reclaim node resources under pressure; order is governed by QoS class, with BestEffort evicted first.

- **Guaranteed** — The QoS class for Pods whose requests equal their limits for every container; the most protected from eviction.

- **Limit** — The maximum resource a container may use; exceeding a CPU limit causes throttling and exceeding a memory limit causes an OOM-kill.

- **Namespace** — A logical partition of a cluster used to scope names, access control, and quotas across teams, environments, or applications.

- **OOMKilled** — A container status indicating it exceeded its memory limit and was killed by the kernel's out-of-memory handler.

- **Pending** — A Pod phase meaning it has been accepted but cannot yet be scheduled or started, commonly because no node satisfies its resource requests or affinity/taint constraints.

- **QoS class** — The Quality-of-Service classification (Guaranteed, Burstable, BestEffort) derived from a Pod's requests and limits, determining eviction priority under resource pressure.

- **Request** — The amount of a resource (CPU or memory) reserved for a container and used by the scheduler to decide placement; the basis for CPU-relative autoscaling.

- **Resource quota** — A namespace-level limit on aggregate resource consumption or object counts.

- **Secret** — An object for sensitive values, injectable as env vars or mounted files; base64-encoded not encrypted by default, requiring encryption at rest and tight access for real protection.

---

## Going deeper

**Read:**
- The Kubernetes documentation on ConfigMaps covers the kubelet sync period and the TTL on the ConfigMap cache that governs how quickly mounted file updates are visible — the exact timing is implementation-specific and worth verifying against your cluster version.
- The Secrets documentation has a dedicated section on "encrypting Secret data at rest" describing the `EncryptionConfiguration` API server flag and KMS provider options. Read it before telling yourself you'll get to it later.
- The LimitRange and ResourceQuota pages give the full list of resource types they govern, including object counts (number of Pods, Services, etc.) not just CPU/memory.

**Practice:**
- Deploy two namespaces side by side (`ns-a`, `ns-b`), create a Service named `backend` in each, and verify that a Pod in `ns-a` can reach `backend.ns-a.svc.cluster.local` but not `backend.ns-b.svc.cluster.local` without explicit cross-namespace routing. This makes namespace DNS scoping concrete.
- Deliberately set a memory limit lower than your app's actual usage (e.g., `32Mi` for a JVM process). Watch the OOMKill happen, read the event output from `kubectl describe pod`, and learn to recognize `OOMKilled` in the container state section. Once you've seen it in controlled conditions, you'll diagnose it instantly in production.
- Update a ConfigMap and observe: (a) the env-var version — confirm the Pod does not pick up the change until restarted; (b) the mounted-file version — wait for the kubelet sync and confirm the file content changes while the Pod stays running.

**Bridge to Rung 6:**
You now have a running app with config, credentials, namespacing, and resource bounds. The next question is: how does Kubernetes know whether that app is actually healthy and ready to serve traffic? Right now, if your app starts but hangs before it finishes initializing, traffic will be routed to it and requests will fail. If it enters a deadlock three hours into its run, it will keep receiving traffic forever. Rung 6 introduces the three health probes — liveness, readiness, and startup — and shows how readiness is wired directly into the Service endpoint list from Rung 4. The resource limits you set in this lesson become important context for startup probes, which protect slow-booting containers from being prematurely killed by liveness checks before the app has had a chance to come up.
