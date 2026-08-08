# Registries and the Path to Orchestration
> **The capstone loop**: Push a properly tagged, digest-pinned image to a registry, then map every single-host concept you have learned onto its orchestrator-level counterpart.

**Tier:** Master  ·  **Lesson handle:** Push a properly tagged image to a registry, reference it by immutable digest, and write a one-page architecture note mapping each single-host concept you've mastered (image, lifecycle, network, volume, healthcheck) to its orchestrator-level counterpart — and where the abstraction changes.

---

## Intuition

Think about how a music streaming platform distributes tracks. A musician records a master recording in the studio (that's your `docker build` step — the image). The master is uploaded to a central vault (the registry). Every streaming service, every device, every geography pulls from that vault. Importantly, the vault does not store a track called "latest pop hit" and swap the file out underneath you — it stores content-addressed blobs identified by their exact SHA-256 hash. When you pin to a digest, you are pointing at the exact bytes, not a floating pointer that can be silently reassigned.

The tag (`v1.4.2`, `stable`, `latest`) is a convenience label — a post-it note stuck to a particular digest. Post-it notes can be moved. The digest cannot be changed. Production systems that need reproducibility pin to the digest, use the tag for human readability, and verify that the two agree.

That covers the registry half of this lesson. The orchestration half has a different analogy: a hospital rather than a recording studio. A single nurse on a single shift can handle a patient — that is your `docker run` on a single host. A hospital, however, guarantees that there will always be a nurse on duty regardless of individual call-outs, that medication schedules are respected even if the nurse changes, and that if a ward fills up a patient is routed elsewhere. The hospital does not care which specific nurse fulfills the role; it cares about the desired state ("two nurses on duty at all times, one on pediatrics, one on general"). That desired-state, self-healing, declarative model is the core mental shift from Docker-on-one-host to a container orchestrator.

Everything you learned in L01–L09 still applies inside an orchestrator. The images are the same. The lifecycle signals from L09 are more important, not less. The healthchecks from L08 become the orchestrator's liveness probes. The networks and volumes from L07 map onto cluster-scoped primitives. You are not leaving Docker behind; you are promoting it from a single-machine tool to the substrate of a fleet.

---

## What's Actually Happening

### Registries: content-addressed blob storage with a metadata layer

A Docker registry is, at its core, a content-addressable blob store wrapped in a REST API that the Docker client and container runtimes know how to speak. When you `docker push`, the client uploads two kinds of objects:

**Layer blobs** — each compressed filesystem layer from your image (the ones you spent L03 learning to cache efficiently). Each blob is identified by the SHA-256 hash of its compressed content. If two images share a layer (because they both `FROM debian:bookworm-slim` and ran the same `apt-get install`), only one copy of that blob lives in the registry; both images reference it by digest. This is why a fresh pull of a second image that shares layers with something you already have is so fast — the blobs are either already on disk or already in the registry's deduplicated store.

**The image manifest** — a JSON document that lists the layer digests in order, records the image configuration (the JSON blob containing `CMD`, `ENV`, `EXPOSE`, labels, and the full build history), and is itself hashed to produce the **image digest**. This is the string you see as `sha256:a3c...`. The manifest is the authoritative description of an image. Change a single byte — even one label — and the digest changes.

A trimmed real manifest looks like this — note that it references layers by digest, not by path:

```json
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.manifest.v1+json",
  "config": {
    "mediaType": "application/vnd.oci.image.config.v1+json",
    "digest": "sha256:9f2c8b1e4a7d...",
    "size": 1512
  },
  "layers": [
    { "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip", "digest": "sha256:3b4e...", "size": 29145823 },
    { "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip", "digest": "sha256:7c1a...", "size": 892 }
  ]
}
```

Hashing this exact document is what produces the image digest — reorder the `layers` array or edit one field and you get a different `sha256:...` entirely.

A **tag** (`myapp:v2.1.0`) is an entry in the registry's tag index that maps a human-readable name to a manifest digest. Tags are mutable pointers. Anyone with push access can move `myapp:latest` to point at a completely different manifest. The digest is immutable by definition; you cannot "re-push" to the same digest because the digest is derived from the content.

**Image index / manifest list** — when you build for multiple architectures (amd64, arm64, arm/v7), you produce one manifest per platform and then produce an *index manifest* (sometimes called a manifest list) that lists all of them. The single tag `myapp:v2.1.0` points at this index. When the Docker daemon or container runtime pulls that tag, it inspects the index and downloads only the manifest matching its local platform. This is the mechanism behind "build once, run anywhere" multi-arch images.

### Tagging strategy

A tag is a communication contract with anyone who will ever run your image. The most common patterns:

- **Semantic version (`v2.1.0`)** — immutable by convention (you never retag an existing semver). Safe to hard-code in `docker-compose.yml` for a fixed deployment. Easy to audit.
- **Rolling channel (`stable`, `edge`)** — explicitly a moving pointer. Useful for consumers who always want the latest stable, accept that the content changes.
- **`latest`** — the default when you push without naming a tag. Universally misused. It means nothing about recency; it simply means "the last push that did not specify a tag". In CI pipelines and production deployments, `latest` is how you accidentally run last Tuesday's image on a node that didn't repull.
- **Build metadata (`main-a3f5c12`, `20260613-0924-ab12cd`)** — tagging with the Git commit SHA or a timestamp embedded in the tag string gives you traceability without pinning to a digest yourself. Many CI systems do this automatically.

The practical production rule: **tag with a version or commit SHA for traceability; additionally record the digest at push time and use it as the authoritative reference in your deployment manifests**. The tag tells humans what was deployed; the digest tells the runtime exactly which bytes to run.

### Pulling by digest

```
docker pull myrepo/myapp@sha256:a3c4b5d6e7f8...
```

This bypasses the tag index entirely and fetches the exact manifest identified by that hash. It will fail if the registry does not contain that digest. It will never silently give you a different image than the one you tested.

In a Kubernetes manifest you would write:

```yaml
image: myrepo/myapp:v2.1.0@sha256:a3c4b5d6e7f8...
```

The tag is for humans, the digest is what the runtime actually uses.

### Private registries and authentication

Docker Hub is the default public registry, but you will almost always run a private registry for production workloads. The main options are:

- **Managed cloud registries** — AWS ECR, Google Artifact Registry, Azure ACR. Authentication is delegated to the cloud provider's IAM system; you typically exchange a short-lived token for a `docker login` credential. Check each provider's current docs for the exact auth flow.
- **Self-hosted registries** — The reference implementation is the open-source `registry` image (also called Distribution). Suitable for air-gapped environments or when you need tight control. Needs TLS and auth configured carefully.
- **GitHub Container Registry (ghcr.io)** — integrated into GitHub Actions; images are attached to a repository and inherit its access controls.

Authentication is stored per-registry in `~/.docker/config.json` (or a credential helper that keeps secrets out of that file in plaintext). In CI and in Kubernetes, you provide credentials as a `Secret` that the runtime mounts at pull time — the secret is never baked into the image itself (that was a lesson from L06).

### Image signing and provenance

Once an image is in a registry you face a new problem: how do you know the image was produced by your CI pipeline and not tampered with in transit or by a supply-chain attack? Two mechanisms address this:

- **Cosign (Sigstore)** — signs image digests using a cryptographic key or a keyless OIDC-backed identity. The signature is stored in the same registry as the image (as an additional artifact attached to the digest). Admission controllers in Kubernetes can verify signatures before allowing a pod to start.
- **SLSA provenance attestations** — supply chain metadata (who built the image, from what source commit, on which build system) attached to the digest. SLSA levels define how much of this provenance is verified and unforgeable.

Both are maturing rapidly; verify the current state of each project's docs before adopting. The conceptual point is: **an immutable digest proves what the bytes are; a signature proves who produced them**.

### The conceptual leap to orchestration

A single-host Docker setup answers: "run this container on this machine." An orchestrator answers: "ensure that at any moment, across my entire fleet, the desired state of my workloads is satisfied."

The desired state model has several consequences:

**Declarative over imperative.** You do not say "start three copies of myapp on hosts A, B, and C." You say "there should always be three replicas of myapp." The orchestrator figures out the placement, starts replacements when a host fails, and drains a host gracefully before maintenance.

**Scheduler.** The component that decides which node runs which workload, based on resource requests, constraints, affinity rules, and current utilization. There is no equivalent in single-host Docker; placement is implicit (the one machine you're on).

**Service abstraction.** In Compose (L08), a service name becomes a DNS name on a bridge network. In an orchestrator, a *Service* (Kubernetes: `Service`, Swarm: `service`) is a stable virtual IP and DNS name that load-balances across however many replicas are currently healthy. Replicas can be rescheduled to different nodes; the Service address stays constant. The concept is the same as what you learned in L07 and L08, but the implementation spans physical machines.

**Rolling updates.** To update an image in single-host Docker you stop the container and start a new one — there is a window of downtime. An orchestrator can perform a rolling update: start new replicas with the new image, wait until they are healthy (using the healthcheck you authored in L08), then terminate the old replicas. Zero-downtime deploys fall out of the model naturally.

**Self-healing.** If a container exits unexpectedly on a single host, `restart: unless-stopped` in Compose brings it back on the same host. In an orchestrator, if a node disappears, the workloads it hosted are rescheduled across the remaining nodes. The healthcheck (L08) also feeds a *liveness probe*: if a container is running but not responding, the orchestrator kills and replaces it.

**Config and secrets management.** Kubernetes Secrets and ConfigMaps, and Docker Swarm secrets, replace the env-file and bind-mount patterns you learned in earlier lessons. The secret is injected at runtime from a cluster-level store, never baked into the image.

### Where Compose ends and Kubernetes begins

Compose is excellent for:
- Local development environments
- Single-host deploys where you own and manage the one machine
- Integration test suites in CI (spin up a database, run tests, tear down)
- Situations where simplicity and low ops overhead matter more than resilience

Compose is not designed for:
- Multi-host scheduling
- Automatic rescheduling after node failure
- Fine-grained RBAC over workloads
- Horizontal pod autoscaling driven by metrics
- Progressive delivery (canary, blue/green) at the platform level

Kubernetes (and to a lesser extent Docker Swarm, Nomad, and others) picks up where Compose leaves off. The Kubernetes learning curve is steep because it solves genuinely harder problems. Every concept you have mastered in this guide is a prerequisite — Kubernetes assumes you already know what an image, a layer, a network, a volume, a healthcheck, and a graceful-shutdown signal actually are.

---

## The Workflow (copy this)

This walkthrough uses Docker Hub as the registry. Substitute your registry hostname wherever you see `docker.io` or `yourusername`.

### Step 1 — Log in to your registry

```bash
docker login
# For a private registry:
docker login registry.example.com
```

Docker stores the credential in `~/.docker/config.json`. If your system has a credential helper configured, the actual secret lives in the system keychain instead of that file in plaintext — prefer that.

### Step 2 — Build and tag with a version

```bash
# Assume you are in the repo root with a Dockerfile
docker build \
  --tag yourusername/myapp:v1.0.0 \
  --tag yourusername/myapp:latest \
  .
```

You produce two tags pointing at the same image digest. The `v1.0.0` tag is your stable reference; `latest` is a convenience alias you can update on each release.

### Step 3 — Inspect the local image digest

```bash
docker inspect --format='{{index .RepoDigests 0}}' yourusername/myapp:v1.0.0
```

Before push this will be empty — the registry digest only exists after the image lands on the registry. Note the local image ID for comparison.

### Step 4 — Push both tags

```bash
docker push yourusername/myapp:v1.0.0
docker push yourusername/myapp:latest
```

Docker's output will show each layer blob being pushed (or skipped as `Layer already exists` if a prior push shared those layers). At the end it prints the manifest digest:

```
v1.0.0: digest: sha256:a3c4b5d6e7f8a9b0c1d2e3f4... size: 1234
```

**Record this digest.** This is the authoritative reference for this exact image.

### Step 5 — Confirm the digest

```bash
docker inspect --format='{{index .RepoDigests 0}}' yourusername/myapp:v1.0.0
# Should now show: yourusername/myapp@sha256:a3c4b5d6e7f8...
```

You can also confirm via the registry API or your registry's web UI.

### Step 6 — Pull by digest on another machine (or after clearing local cache)

```bash
# Remove local copy to prove the pull is real
docker rmi yourusername/myapp:v1.0.0

# Pull by digest
docker pull yourusername/myapp@sha256:a3c4b5d6e7f8a9b0c1d2e3f4...
```

### Step 7 — Build a multi-arch image (optional but recommended)

You need `docker buildx` with a builder that supports multi-platform builds. The default builder does not; create one:

```bash
docker buildx create --name multiarch --use
docker buildx inspect --bootstrap
```

Then build and push in one step:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag yourusername/myapp:v1.0.0 \
  --push \
  .
```

The `--push` flag is required because multi-arch builds produce a manifest list that can only be stored on a registry, not in the local image store. After this push, any `docker pull yourusername/myapp:v1.0.0` on any supported platform will automatically receive the correct architecture variant.

### Step 8 — Write your architecture mapping note (see next section)

---

## Produce the Artifact

### Part A — The properly tagged push (commands above produce this)

After completing the workflow you should have:

1. An image tagged `yourusername/myapp:v1.0.0` on the registry.
2. A recorded digest: `sha256:<64 hex chars>`.
3. A Compose or deployment file referencing the image by both tag and digest:

```yaml
# docker-compose.yml — production reference style
services:
  app:
    image: yourusername/myapp:v1.0.0@sha256:a3c4b5d6e7f8a9b0c1d2e3f4...
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 15s
```

### Part B — The architecture mapping note

Write this as a one-page reference. Below is a template with the answers filled in:

---

**Docker Single-Host to Orchestrator: Concept Map**

| Single-host concept | What it is in Docker | Orchestrator counterpart | Where the abstraction changes |
|---|---|---|---|
| **Image** | Immutable layered filesystem + config, stored locally or in a registry | Same — images are universal. The orchestrator pulls from the same registry. | Orchestrators enforce image digest pinning and signature verification more strictly; image pull policies (`Always`, `IfNotPresent`, `Never`) become explicit. |
| **Container** | A single process tree running an image, with an ephemeral writable layer | **Pod** (Kubernetes) — one or more tightly coupled containers sharing a network namespace and optionally volumes | A Pod is the scheduling unit; a container is never scheduled alone. Sidecar patterns (logging agents, service mesh proxies) live here. |
| **Lifecycle & PID 1** | `docker run`, `docker stop` (SIGTERM + grace period), `docker kill` | Controlled by the kubelet or Swarm agent; same SIGTERM → grace period → SIGKILL sequence, but triggered by rolling updates and node drains | `terminationGracePeriodSeconds` is the Kubernetes knob; the exec-form and tini lessons from L09 apply unchanged. |
| **Network (user-defined bridge)** | Containers on the same bridge network discover each other by service name | **ClusterIP Service** — a stable virtual IP backed by iptables/eBPF rules that load-balances across healthy pod replicas | Name-based discovery still works, but DNS resolves to a virtual IP managed by kube-proxy, not a container IP. The container IPs are ephemeral and irrelevant to callers. |
| **Port publishing** | `--publish 8080:80` binds a host port on the one machine | **NodePort / LoadBalancer Service** — routes external traffic into the cluster and distributes it across replicas | A cloud LoadBalancer Service provisions an external IP from the cloud provider automatically; there is no per-machine concept. |
| **Named volume** | Managed storage on the local host filesystem | **PersistentVolumeClaim** (Kubernetes) — a request for storage that is fulfilled by a PersistentVolume (NFS, cloud disk, CSI driver) | The volume can outlive the pod and be re-attached to a replacement pod on a different node, which a local Docker volume cannot do. |
| **Bind mount** | Maps a host directory into the container | **ConfigMap / Secret** volume mount, or a CSI volume | Bind mounts to the host filesystem are strongly discouraged in orchestrators because the pod could land on any node. Use a ConfigMap for config files, a Secret for credentials. |
| **Healthcheck** | `HEALTHCHECK` instruction in Dockerfile; Docker daemon restarts unhealthy containers | **Liveness probe** (restart unhealthy) + **Readiness probe** (remove from load balancer until ready) + **Startup probe** (delay liveness for slow-starting apps) | Kubernetes splits healthcheck into three distinct probes with independent thresholds — more expressive than Docker's single HEALTHCHECK. |
| **Compose service** | A named service in `docker-compose.yml`; scaled with `--scale` on one host | **Deployment** (stateless) or **StatefulSet** (ordered, stable identity) — describes desired replica count, update strategy, and pod template | A Deployment can span many nodes, performs rolling updates, and is reconciled continuously by a controller loop rather than executed once by a CLI. |
| **`depends_on` + healthcheck** | Compose startup ordering on a single host | **Init containers** + readiness probes — init containers run to completion before main containers start; readiness probes control when traffic is sent | The lesson from L08 ("depends_on never means ready") is even more important here; orchestrators give you proper primitives rather than workarounds. |
| **`docker-compose.yml`** | Declarative single-host stack definition | **Kubernetes manifests** (YAML) or **Helm charts** (templated manifests) — declarative desired-state applied to the cluster via `kubectl apply` | The philosophy is identical (declare what you want, not how to get there); the vocabulary and scope are larger. |
| **Rolling update (manual)** | Stop old container, start new one; downtime is real | **RollingUpdate strategy** in a Deployment — new pods start before old ones stop; `maxSurge` and `maxUnavailable` control the overlap | Zero-downtime is the default, not a heroic achievement. Rollback is `kubectl rollout undo`. |
| **Registry + digest** | `docker push`; image referenced by tag or digest | Identical — the registry is the same system. Orchestrators add admission webhooks that can reject images without a valid signature or an approved digest. | The registry is the universal handoff point between build systems and runtime environments, at any scale. |

---

## Pitfalls

### Pitfall 1 — Relying on `latest` in production

`latest` is a mutable tag. A new push from anyone with registry write access silently changes what gets pulled the next time. Two nodes in your fleet can end up running different images if one node cached `latest` from last week.

**Fix:** Always tag with a version or Git commit SHA. Record the digest at push time. Reference images by `name:tag@digest` in deployment configs. Treat `latest` as a development-only alias.

### Pitfall 2 — Pushing without noting the digest

The registry reports the digest in the push output. If you close the terminal without recording it, you can recover it with `docker inspect` or via the registry API, but it becomes an extra step you forget under pressure.

**Fix:** In CI, capture the digest from the push output and write it to a build artifact or annotation. Many CI systems (GitHub Actions, GitLab CI) have built-in actions that do this automatically — prefer those over manual parsing.

### Pitfall 3 — Building multi-arch images with the default builder

`docker buildx build --platform linux/amd64,linux/arm64` silently succeeds but produces nothing in your local image store when using the default `docker-desktop` builder context — or it errors with "no such platform."

**Fix:** Create a dedicated buildx builder (`docker buildx create --use`) that uses the `docker-container` driver. This builder runs QEMU emulation for foreign architectures inside a container and can produce manifest lists. Verify with `docker buildx inspect` that the platforms you need are listed.

### Pitfall 4 — Storing credentials in the image

A classic mistake: `COPY .aws/credentials /root/.aws/credentials` in a Dockerfile, or `ENV DATABASE_URL=postgres://user:secret@host/db`. Even if you delete the file in a later layer, the credential exists in the earlier layer's blob and is readable by anyone who can pull the image.

**Fix:** This was L06's lesson. At the registry level, the additional protection is: make your registry private, enable registry scanning (Snyk, Trivy, Grype, or your cloud provider's built-in scanner), and ensure your CI fails the build if secrets are detected. The scanner is a safety net, not a substitute for not putting secrets in images.

### Pitfall 5 — Ignoring image scan results

Pushing to a registry and never looking at scan results is like shipping without running tests. Vulnerabilities in base images are discovered continuously; an image that was clean on push day may be flagged six weeks later.

**Fix:** Integrate scanning into your CI pipeline as a blocking step on push. Re-scan periodically even without a code change — set up registry-side scanning with alerting, or run a cron job that rescans and opens tickets. Pinning your base image by digest (L06) makes it easy to know exactly what you're scanning.

### Pitfall 6 — Treating `docker-compose.yml` as a Kubernetes migration path

Compose and Kubernetes share the declarative philosophy but are not directly translatable. Tools like Kompose can convert a Compose file to Kubernetes manifests, but the output is a starting point, not a finished production configuration. Volume semantics, network semantics, and probe configuration all need to be rethought for the cluster context.

**Fix:** Use Compose as the local development environment and write separate, purpose-built Kubernetes manifests (or Helm charts) for production. They describe the same application but make different assumptions about infrastructure. Keeping them separate prevents the temptation to run Compose in production and avoids force-fitting Kubernetes idioms onto a Compose file.

### Pitfall 7 — Forgetting that orchestrators amplify PID 1 and signal problems

On a single host, a missed SIGTERM is mildly annoying — the daemon times out and SIGKILLs the container, losing a bit of in-flight work. In an orchestrator doing a rolling update across dozens of replicas per day, sloppy signal handling means regular request drops on every deploy.

**Fix:** The lessons from L09 (exec form, tini or dumb-init, explicit SIGTERM handler in application code) are non-negotiable in an orchestrated environment. Verify graceful shutdown works correctly before promoting an image to production. Add a rolling-update test to your staging pipeline that deploys while synthetic load is running and measures error rate.

### Pitfall 8 — Conflating Kubernetes complexity with orchestration complexity

Kubernetes has significant operational overhead and a large API surface. This can feel like "orchestration is complicated." In reality, Kubernetes solves genuinely hard distributed systems problems (split-brain, scheduling, declarative reconciliation). Managed Kubernetes services (EKS, GKE, AKE) absorb the control-plane operations. For smaller workloads, Docker Swarm or Nomad offer much simpler orchestration with a subset of features.

**Fix:** Choose the tool that matches the scale and operational capacity of your organization. The conceptual model (desired state, scheduler, service discovery, rolling updates) is universal. The specific API you interact with varies.

---

## Terms Used

**Registry** — A service that stores and distributes Docker images. Accepts pushes and serves pulls via the OCI Distribution Specification. Docker Hub, AWS ECR, Google Artifact Registry, and self-hosted Distribution instances are all registries.

**Repository** — A named collection of images within a registry, distinguished by tag. `yourusername/myapp` is the repository; `yourusername/myapp:v1.0.0` includes the tag.

**Tag** — A mutable human-readable pointer to a manifest digest within a repository. Reassignable at any time by anyone with push access.

**Digest** — The SHA-256 hash of an image manifest. Immutable and content-addressed: if any byte of the manifest changes, the digest changes. The canonical identity of an exact image version.

**Manifest** — A JSON document that describes an image: the ordered list of layer digests, the image config digest, and metadata. Hashing this document produces the image digest.

**Image index (manifest list)** — A manifest that references other manifests, one per supported platform (architecture/OS combination). Enables a single tag to serve multiple architectures.

**Multi-arch build** — A build process that produces an image index covering multiple platforms (e.g., `linux/amd64` and `linux/arm64`). Typically requires `docker buildx` and a builder with QEMU support or native cross-compile capability.

**docker buildx** — A Docker CLI plugin that extends `docker build` with BuildKit features, including multi-platform builds, cache export/import, and build attestations.

**Content-addressable storage** — A storage scheme where objects are identified and retrieved by the hash of their content rather than by a name or path. Docker layers and manifests use this scheme.

**Pull policy** — In orchestrators, the rule governing when the runtime fetches a new copy of an image from the registry (`Always`, `IfNotPresent`, `Never` in Kubernetes). Relevant to how quickly a tag update propagates to running pods.

**Cosign / Sigstore** — An open-source toolchain for signing and verifying container images and other supply chain artifacts. Signatures are stored in the registry alongside the image.

**SLSA (Supply chain Levels for Software Artifacts)** — A framework defining levels of supply chain integrity for software builds. Provides provenance metadata about how and where an artifact was built.

**Orchestrator** — A system that manages the placement, lifecycle, scaling, and networking of containers across a cluster of machines according to a declared desired state. Kubernetes, Docker Swarm, and Nomad are examples.

**Desired state** — The declarative description of what should be running: "three replicas of myapp:v1.0.0, always." The orchestrator's control loop continuously reconciles actual state with desired state.

**Pod** — The atomic scheduling unit in Kubernetes: one or more containers that share a network namespace, localhost, and optionally storage volumes. Always scheduled together on the same node.

**Deployment** — A Kubernetes resource that manages a set of identical pods (a ReplicaSet) and provides declarative updates, rollbacks, and scaling.

**Service (Kubernetes)** — A stable virtual IP and DNS name that load-balances traffic across the pods selected by a label selector. Decouples consumers from the ephemeral IPs of individual pods.

**PersistentVolumeClaim (PVC)** — A Kubernetes resource that requests durable storage. Fulfilled by a PersistentVolume backed by a real storage system (cloud disk, NFS, CSI driver).

**Liveness probe** — A Kubernetes healthcheck that determines whether a container should be restarted. Maps to Docker's HEALTHCHECK with restart behavior.

**Readiness probe** — A Kubernetes healthcheck that determines whether a container should receive traffic from a Service. A container can be live but not ready (still warming up, draining a connection).

**Rolling update** — An update strategy that incrementally replaces old replicas with new ones, maintaining availability throughout. Controlled by `maxSurge` and `maxUnavailable` in a Kubernetes Deployment.

**Admission controller / admission webhook** — A Kubernetes extension point that intercepts API requests before they are persisted. Used to enforce policies such as "all images must be signed" or "all images must come from an approved registry."

**Helm** — The de facto package manager for Kubernetes. Charts are templated collections of Kubernetes manifests parameterized by a `values.yaml` file.

---

## Going Deeper

You have now closed the full loop: from the mental model of images and containers (L01), through Dockerfile authoring and layer optimization (L02, L03), build context discipline (L04), multi-stage production images (L05), security hardening (L06), persistence and networking (L07), Compose orchestration (L08), graceful lifecycle management (L09), and now registry mechanics and the bridge to fleet-scale orchestration.

**What to study next:**

- **Kubernetes fundamentals** — Start with the official interactive tutorial at kubernetes.io/docs/tutorials/. The concepts you should feel familiar with immediately: Pod, Deployment, Service, Namespace, ConfigMap, Secret. The concepts that will be genuinely new: Ingress, RBAC, resource requests/limits, node affinity, DaemonSet, StatefulSet.

- **A managed Kubernetes cluster** — Standing up `kind` (Kubernetes in Docker) or `k3s` locally, or using a managed service trial, lets you apply everything from this guide in a real cluster environment. The moment you do `kubectl rollout undo deployment/myapp` after a bad deploy and watch traffic seamlessly shift back, the desired-state model clicks.

- **GitOps** — ArgoCD and Flux implement the principle that your Git repository is the single source of truth for cluster state. A push to the repository triggers a reconciliation loop that brings the cluster into the declared state. This extends the declarative model you learned in Compose to the full cluster lifecycle.

- **Observability** — At scale, `docker logs` becomes `kubectl logs`, which becomes a log aggregation system (Loki, Elasticsearch). Metrics move to Prometheus + Grafana. Distributed tracing (OpenTelemetry) gives you request flows across services. These are the operational primitives that make running dozens of containers in production survivable.

- **Supply chain security** — Deepen your understanding of Cosign, SLSA provenance, and the in-toto framework. Admission controllers like Kyverno or OPA/Gatekeeper let you enforce signing policies cluster-wide.

**Bridge to the next system:** Everything you know about building a correct, minimal, gracefully-shutting-down container is the table stakes for Kubernetes. The orchestrator does not hide poor container behavior — it amplifies it across a fleet. Master the container first; the cluster will reward you.
