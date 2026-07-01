---
title: "Docker — Containers: The CONCEPTS Ladder"
tags: [docker, containers, devops, study-guide, concepts]
---

# Docker — Containers: The CONCEPTS Ladder

Docker is the standard toolchain for packaging software into self-contained units that run the same way everywhere — on your laptop, a colleague's machine, or a cloud server. A container bundles the app, its runtime, and its dependencies into a single artifact you can ship and run in isolation. This ladder walks you from zero to production-grade fluency in ten rungs, each building on the last. Work through them in order; skipping ahead tends to leave conceptual gaps that surface at the worst times.

---

## Rung 1 — [Beginner] Images vs. Containers: The Mental Model

**Cluster:** What a container actually is (an isolated process, not a VM); the image as an immutable read-only template vs. the container as a running instance with a thin writable layer on top; the registry-pull-run loop; how `docker run`, `ps`, `images`, `stop`, and `rm` map to those concepts; the difference between an image, a container, and a tag.

An image is a frozen, read-only snapshot of a filesystem and metadata — nothing runs from it directly. A container is what happens when Docker takes that snapshot, adds a thin writable layer on top, and starts a process inside the resulting isolated environment; it is an ordinary OS process with namespaced resources, not a virtual machine. When you `docker stop` and `docker rm` a container, that writable layer disappears, but the underlying image stays in your local image store exactly as it was. A tag is just a human-readable pointer to a specific image version; the same image can carry many tags, and `latest` is a tag like any other.

**Handle:** Pull a public image, run it interactively and detached, list running vs. stopped containers, then stop and remove the container while keeping the image — and explain in one paragraph why the image survived but the container's filesystem changes did not.

---

## Rung 2 — [Beginner] Your First Dockerfile

**Cluster:** Authoring a Dockerfile from a base image; the core instructions `FROM`, `RUN`, `COPY`, `WORKDIR`, `ENV`, `EXPOSE`, `CMD`; building with `docker build -t`; tagging and the implicit `latest` tag; running your own image; the difference between build-time and run-time. Reading the build output as a sequence of steps.

A Dockerfile is a script that describes how to assemble an image layer by layer, starting from a base image declared with `FROM`. Instructions like `RUN` execute commands during the build (install packages, compile code), while `COPY` brings files in from the host; `CMD` describes what runs when a container starts — that is a run-time concern, not a build-time one. Building with `docker build -t myapp:v1 .` names the resulting image and emits numbered step output that corresponds one-to-one with your instructions. `EXPOSE` is documentation — it does not publish a port; that happens at `docker run -p`.

**Handle:** Write a Dockerfile that packages a small app (e.g., a one-file web server), build it with a meaningful tag, run it, and reach the app from the host — then change one source line, rebuild, and observe which steps re-run.

---

## Rung 3 — [Novice] Layers and the Build Cache

**Cluster:** Each instruction creates a layer; layers are content-addressed and stacked via a union filesystem; the build cache and how it invalidates (a changed instruction busts every layer after it); instruction ordering for cache efficiency (copy dependency manifests and install before copying source); `CMD` vs `ENTRYPOINT` and exec vs shell form; `.dockerignore`'s role in what the cache and context see.

Every `RUN`, `COPY`, and `ADD` instruction in a Dockerfile produces an immutable layer; Docker stacks these with a union filesystem so the running container sees a single merged view. The build cache key for each layer is a hash of the instruction and its inputs — change anything (including a source file that `COPY .` picks up) and every layer from that point on is invalidated and rebuilt from scratch. The classic efficiency trick is to copy your dependency manifest first, run the install, then copy your source: a source-only edit now reuses the expensive install layer from cache. `ENTRYPOINT` sets the fixed executable and `CMD` provides its default arguments; prefer exec form (`["node", "server.js"]`) over shell form so signals reach your process directly.

**Handle:** Reorder a Dockerfile so that dependency installation is cached independently of source changes, then prove it: time a rebuild after a source-only edit and show that the dependency-install layer was reused from cache.

---

## Rung 4 — [Novice] The Build Context and .dockerignore

**Cluster:** What the build context is and how the entire context is sent to the daemon/builder; how a bloated context (`node_modules`, `.git`, large artifacts) slows builds and can leak secrets into images; writing an effective `.dockerignore`; the difference between `COPY` and `ADD` and why `COPY` is the default choice; how `COPY` paths are resolved relative to the context root, not your shell.

When you run `docker build`, the Docker CLI tars up the entire directory you point at and ships it to the build daemon before a single instruction runs — that is the build context. A large context (gigabytes of `node_modules`, a deep `.git` history, or accidentally included `.env` files) means slow build starts and potential secret exposure in the final image. `.dockerignore` uses the same glob syntax as `.gitignore` and controls what gets included in that tar; it is not optional on real projects. `ADD` can unpack archives and fetch remote URLs but those behaviors make its semantics surprising — use `COPY` for everything unless you specifically need `ADD`'s extras.

**Handle:** Add a `.dockerignore` that excludes VCS metadata, local dependency folders, and secrets, then demonstrate the before/after difference in context size and confirm no excluded file landed in the final image.

---

## Rung 5 — [Intermediate] Multi-Stage Builds

**Cluster:** Separating the build environment from the runtime environment; multiple `FROM` stages, naming stages with `AS`, and `COPY --from` to pull only the artifacts forward; leaving compilers, dev dependencies, and build tooling behind; targeting a specific stage with `--target`; using a fat builder stage and a lean final stage; how this collapses many intermediate layers into a small runtime image.

A multi-stage build is a single Dockerfile with more than one `FROM` instruction; each `FROM` starts a clean stage and you name it with `AS build`, `AS test`, etc. The key move is `COPY --from=build /app/dist ./dist` in the final stage — you carry only the compiled output forward and leave behind the compiler, test runners, dev dependencies, and all the intermediate layer churn. The final image only contains layers from the last stage (plus whatever you explicitly copied in), which can reduce image sizes dramatically — from hundreds of megabytes to tens in typical cases. You can also `--target` a named stage to get a test or debug image without shipping it to production.

**Handle:** Convert a single-stage image that ships its entire toolchain into a multi-stage build whose final image contains only the runtime and the compiled/bundled artifact — and show the resulting image-size drop.

---

## Rung 6 — [Intermediate] Minimal, Non-Root, Scanned Images

**Cluster:** Choosing a minimal base (`slim`/`alpine`/`distroless` tradeoffs and their libc/debugging caveats); running as a non-root `USER` and why root-by-default is a real risk; dropping unneeded packages and cleaning package-manager caches within the same `RUN` layer; not baking secrets into layers (they persist even if later deleted); pinning base image tags/digests for reproducibility; scanning images for known vulnerabilities and reading the report.

Alpine Linux images are small but use musl libc, which can cause subtle compatibility issues with binaries compiled against glibc; `distroless` images contain only the language runtime and no shell at all, which minimises attack surface but complicates debugging; `slim` variants of official images strip documentation and caches while keeping glibc. Regardless of base, always add a `USER` instruction so the process runs as a non-root account — if the container is ever compromised, root-in-container can still cause serious damage on the host depending on the runtime configuration. Pinning a base image to a specific digest (not just a tag, since tags are mutable) ensures your builds are reproducible across time. Run a vulnerability scanner (tools such as `docker scout`, `trivy`, or `grype` — check current docs for exact commands) on every image before shipping, and triage findings into fix-now vs. accept-with-documented-reason.

**Handle:** Harden an image: switch to a minimal pinned base, add a dedicated non-root user that the process runs as, ensure no secret is embedded in any layer, run a vulnerability scan, and triage the findings into fix-now vs. accept-with-reason.

---

## Rung 7 — [Advanced] Persistence and Networking

**Cluster:** Why container filesystems are ephemeral and how to persist data; named volumes vs. bind mounts vs. tmpfs and when each fits; volume lifecycle and ownership/permission pitfalls (especially under a non-root user); the default bridge network vs. user-defined bridge networks and built-in DNS-based service discovery by container name; publishing ports (`host:container`) vs. exposing them; container-to-container communication on a shared network.

A container's writable layer vanishes when the container is removed — anything you need to survive must live in a volume or bind mount. Named volumes are managed by the Docker daemon and survive container deletion; bind mounts project a host directory into the container, which is handy for development but couples you to host paths. When running as a non-root user, volume ownership can trip you up: the directory created by Docker is initially owned by root, and your process may not have write permission — you often need a `chown` in the entrypoint or a build-time fix. On networking, the default bridge network gives containers IP connectivity but no DNS by name; a user-defined bridge network adds automatic service-discovery so `container_a` can resolve `container_b` by name, which is the right model for multi-container setups. Publishing a port with `-p 8080:80` binds the host port — `EXPOSE` alone does nothing at runtime.

**Handle:** Run two containers on a user-defined network so one resolves the other by name, attach a named volume to persist one service's data across a container recreate, and prove the data survived by destroying and re-running the container.

---

## Rung 8 — [Advanced] Multi-Container Apps with Compose

**Cluster:** Declaring a multi-service stack in a Compose file (`services`, `image`/`build`, `ports`, `volumes`, `networks`, `environment`, `depends_on`); the difference `depends_on` does and doesn't guarantee (start order, not readiness) and why healthchecks matter; `compose up`/`down`, the default network Compose creates, and service-name DNS; environment files and variable substitution; using Compose for reproducible local development environments.

Docker Compose lets you describe an entire multi-service application as a single YAML file and bring it up or down with one command. Each entry under `services` maps to a container; Compose automatically creates a shared network and gives every service a DNS name equal to its service key, so your app can reach its database at `postgres://db:5432` without any manual networking setup. The `depends_on` key controls start order but does not wait for a service to be ready — only a `healthcheck` on the dependency plus `condition: service_healthy` actually gates startup on readiness, which matters for databases that take a moment to accept connections. Environment files (`.env`) and `${VAR}` substitution let you keep secrets and environment-specific values out of the Compose file itself.

**Handle:** Write a Compose file for an app plus its datastore: define both services, wire them on the implicit network with healthcheck-gated startup, persist the datastore on a named volume, and bring the whole stack up and down with single commands.

---

## Rung 9 — [Expert] Lifecycle, Signals, and PID 1

**Cluster:** The container lifecycle (created, running, paused, stopped, removed) and what each transition does; PID 1 responsibilities and why a normal process as PID 1 doesn't reap zombies or forward signals by default; how `docker stop` sends SIGTERM then SIGKILL after a grace period; writing apps that handle SIGTERM for graceful shutdown; exec vs shell form's effect on signal delivery (the shell-wrapper trap); init processes/tini for proper signal forwarding and reaping; restart policies and healthchecks as lifecycle inputs.

Every container has a lifecycle driven by its PID 1 — the first process started inside the container. In Unix, PID 1 has special responsibilities: reaping zombie child processes and forwarding signals to children; a typical application binary does neither. When `docker stop` is called, the daemon sends SIGTERM to PID 1 and waits a configurable grace period before sending SIGKILL — if your process ignores SIGTERM (or if it's running as a child of a shell that doesn't forward signals, which is what shell-form `CMD` produces), it gets hard-killed and in-flight work is lost. The fix is exec-form `CMD` to avoid the shell wrapper, explicit SIGTERM handling in your app, and optionally a tiny init like `tini` (which Docker can inject via `--init`) to handle reaping properly. Healthchecks and restart policies feed directly into this lifecycle: a failing healthcheck can trigger a restart, which sends the same stop signal.

**Handle:** Make a container shut down gracefully: ensure the app is PID 1 (or run under an init), handle SIGTERM to drain and exit cleanly within the stop grace period, and demonstrate that an in-flight unit of work completes instead of being killed mid-flight.

---

## Rung 10 — [Master] Registries and the Path to Orchestration

**Cluster:** How registries work (push/pull, repositories, tags, immutable digests, content-addressing); tagging strategy for traceable deploys (avoid relying on `latest`; pin by digest in production); multi-architecture images and build-once-run-anywhere via manifest lists; private registries and pull authentication; image provenance/signing concepts; the conceptual leap from single-host Docker to an orchestrator (declarative desired-state, scheduling, replicas, rolling updates, service discovery, self-healing) and where Compose ends and Kubernetes-style orchestration begins.

A registry (Docker Hub, GHCR, ECR, your own private instance) stores images as content-addressed layers referenced by manifests; a tag is a mutable pointer to a manifest, while a digest (`sha256:...`) is immutable and identifies an exact image forever. Production deployments should reference images by digest so that a retag or accidental overwrite of `latest` cannot silently change what's running. Multi-architecture manifest lists let a single tag resolve to the right image for the host CPU (amd64, arm64, etc.) without the caller needing to know — buildx handles creating these. Once you have more containers than can sanely run on one host, you need an orchestrator: Kubernetes, Nomad, or similar systems replace single-host Docker with a declarative model where you describe desired state (three replicas, rolling-update strategy, resource limits) and the control plane continuously reconciles reality toward it. The concepts you've mastered — images, lifecycle, named volumes, user-defined networks, healthchecks — all have direct orchestrator counterparts (OCI images, pod lifecycle, PersistentVolumeClaims, Services, liveness/readiness probes), though the abstraction layer shifts: you rarely call `docker run` directly, and networking is handled by the cluster's CNI plugin rather than bridge networks you configure yourself. Verify current docs for the exact CLI commands and API versions relevant to the registry and orchestrator you're targeting.

**Handle:** Push a properly tagged image to a registry, reference it by immutable digest, and write a one-page architecture note mapping each single-host concept you've mastered (image, lifecycle, network, volume, healthcheck) to its orchestrator-level counterpart — and where the abstraction changes.
