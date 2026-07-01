# Docker — Containers: Dictionary

> Exhaustive alphabetical glossary of Docker and container-ecosystem terms.
> Entries are plain-language definitions (1–3 sentences) with brief examples where helpful.
> Verify version-specific limits and pricing against current official docs.

---

## A

**ADD**
A Dockerfile instruction similar to `COPY` but with extra powers: it can fetch remote URLs and automatically decompress `.tar` archives into the destination path. Because its implicit behavior makes builds less predictable, the convention is to prefer `COPY` for local files and `RUN curl` (or similar) for remote fetches, reserving `ADD` only when auto-extraction is genuinely needed.

**Alpine**
A minimal Linux distribution (~5 MB base image) built on musl libc and BusyBox, commonly used as a base image to produce small, fast-to-pull container images. Its small attack surface also reduces the number of vulnerabilities a scanner can find, though incompatibilities with glibc-linked binaries occasionally cause surprises.

**Attach**
The `docker attach` command connects your terminal's stdin/stdout/stderr to a running container's PID 1 process. Unlike `docker exec`, attaching to PID 1 means pressing Ctrl+C sends a signal to the main process and may stop the container.

---

## B

**Base image**
The starting point declared in the first `FROM` instruction of a Dockerfile; every subsequent layer is built on top of it. Choosing a minimal, well-maintained base image (e.g., `alpine`, `distroless`, or an official slim variant) reduces image size and vulnerability exposure. The special `FROM scratch` base is an empty filesystem used to build truly minimal images.

**Bind mount**
A host filesystem path mounted directly into a container at runtime, so changes on either side are immediately visible to the other. Bind mounts are ideal for development workflows (live code reloading) but couple the container tightly to the host directory layout, making them less portable than named volumes.

**Bridge network**
The default virtual network driver Docker uses when you run a container without specifying a network. All containers on the same bridge can communicate with each other by IP, and the bridge connects to the host network via NAT. User-defined bridge networks (created with `docker network create`) are preferred over the default bridge because they provide automatic DNS-based service discovery.

**Build argument (ARG)**
A build-time variable declared with the `ARG` instruction in a Dockerfile and passed in via `--build-arg KEY=value` on the `docker build` command. Unlike `ENV`, ARG values do not persist into the running container; however, they still appear in the image's build history, so they should not carry secrets.

**Build cache**
Docker's mechanism for reusing previously built layers when a Dockerfile is rebuilt. Each instruction is compared against the cache using the instruction text and, for `COPY`/`ADD`, the file checksums; if nothing changed, Docker reuses the cached layer instead of re-executing. Ordering instructions from least- to most-frequently-changing (e.g., installing dependencies before copying source code) maximizes cache hits.

**Build context**
The set of files and directories sent to the Docker daemon when you run `docker build`. By default it is the directory you specify (`.`), but only the files not excluded by `.dockerignore` are transmitted. A large, unfiltered build context bloats every build; keeping it tight speeds up transfers and avoids accidental secret inclusion.

**Build target**
A named intermediate stage in a multi-stage Dockerfile, referenced with `--target <stage-name>` to stop the build at that stage. Useful for producing a dedicated test image or a debug image without shipping that stage's tools into the final production image.

---

## C

**CMD**
The Dockerfile instruction that specifies the default command (and arguments) to run when a container starts, if no command is given on the `docker run` CLI. There can only be one effective `CMD` per Dockerfile (the last one wins). When used alongside `ENTRYPOINT`, `CMD` provides the default arguments that can be overridden at runtime.

**Container**
A running (or stopped) instance of an image — a lightweight, isolated process that uses Linux namespaces and cgroups to appear as its own environment. Containers share the host kernel but have their own filesystem, network stack, and process tree. Unlike a virtual machine, a container does not boot a separate OS kernel.

**Container lifecycle**
The sequence of states a container passes through: created → running → paused → stopped (exited) → removed. Understanding the lifecycle matters for restart policies, health checks, and cleanup scripts.

**Container registry**
See *Registry*.

**COPY**
The Dockerfile instruction that copies files or directories from the build context (or from a previous build stage via `--from`) into the image filesystem. It is preferred over `ADD` for straightforward local file copies because its behavior is explicit and predictable.

**COPY --from**
A flag on the `COPY` instruction that sources files from a named or numbered stage within the same multi-stage Dockerfile (or from an external image). This is the primary mechanism for extracting only the compiled artifacts from a build stage and leaving compilers and dependencies behind. Example: `COPY --from=builder /app/bin/server /usr/local/bin/server`.

---

## D

**Daemon**
The long-running background service (`dockerd`) that manages images, containers, networks, and volumes on a host. The Docker CLI communicates with the daemon over a Unix socket (or TCP). Rootless mode allows the daemon to run without root privileges, reducing the risk of container escapes.

**Desired state**
An orchestration concept describing the configuration you declare (e.g., "3 replicas of service X running image Y"). The orchestrator continuously reconciles actual state with desired state, restarting crashed containers or rescheduling them to healthy nodes.

**Digest**
A content-addressable SHA-256 hash of an image manifest, providing an immutable reference regardless of tag reassignment. Pinning to a digest (`image@sha256:abc123…`) guarantees you always pull the exact same bytes; a tag alone offers no such guarantee because it can be moved.

**Distroless**
A class of base images (popularized by Google) that contain only the language runtime and application dependencies — no shell, package manager, or other OS utilities. This drastically reduces the attack surface but makes interactive debugging inside the container impossible, so distroless images are best paired with a separate debug variant.

**Docker Compose**
See *docker-compose*.

**docker-compose**
A tool (and YAML file format) for defining and running multi-container applications on a single host. Each service, network, and volume is declared in `docker-compose.yml`, and a single `docker compose up` command starts the whole stack. Compose is primarily a development and testing tool; production workloads typically graduate to an orchestrator such as Kubernetes or Docker Swarm.

**Dockerfile**
A plain-text script of instructions that tells Docker how to build an image step by step. Each instruction (`FROM`, `RUN`, `COPY`, etc.) produces a new image layer. The Dockerfile is the reproducible specification for an image, analogous to a recipe.

---

## E

**ENTRYPOINT**
The Dockerfile instruction that sets the executable that always runs when the container starts. Unlike `CMD`, it cannot be overridden by passing a command on `docker run` (only `--entrypoint` overrides it). The common pattern is `ENTRYPOINT` as the fixed executable and `CMD` as its default arguments, so users can pass custom arguments without replacing the binary.

**ENV**
A Dockerfile instruction that sets environment variables baked into the image, visible to all subsequent build steps and to the running container. ENV values appear in `docker inspect` output, so they must not carry sensitive secrets.

**Exec form**
The JSON-array syntax for `CMD`, `ENTRYPOINT`, and `RUN` instructions: `["executable", "arg1", "arg2"]`. Exec form runs the executable directly without a shell, so shell features (variable expansion, pipes) are unavailable but signals are delivered directly to the process rather than through a shell wrapper.

**EXPOSE**
A Dockerfile instruction that documents which port(s) the container listens on at runtime. It does not actually publish the port to the host — that requires `-p` on `docker run` or `ports:` in Compose. It serves as metadata for tooling and human readers.

---

## F

**FROM**
The first instruction in every Dockerfile (excluding optional `ARG` declarations before it), which specifies the base image to build upon. A multi-stage Dockerfile contains multiple `FROM` instructions, each starting a new stage. `FROM scratch` starts from an empty filesystem.

---

## G

**Graceful shutdown**
The process by which a container's main process catches `SIGTERM`, finishes in-flight work, and exits cleanly before the stop timeout expires (after which Docker sends `SIGKILL`). Applications that ignore `SIGTERM` or that have PID 1 problems will be killed hard, risking data loss or interrupted connections.

---

## H

**Healthcheck**
A Dockerfile `HEALTHCHECK` instruction (or Compose `healthcheck:` key) that specifies a command Docker runs periodically to determine whether a container is healthy, unhealthy, or starting. Orchestrators use health status to gate traffic routing, trigger restarts, or delay dependent service startup. Example: `HEALTHCHECK CMD curl -f http://localhost/health || exit 1`.

**Host network**
A Docker network mode (`--network host`) where the container shares the host's network namespace directly, bypassing NAT. The container sees (and exposes) ports on the host IP without any port-publishing step, at the cost of network isolation.

---

## I

**Image**
A read-only, layered filesystem snapshot plus metadata (environment variables, default command, exposed ports, etc.) that serves as the template for creating containers. Images are immutable; running one produces a container that adds a thin writable layer on top.

**Image scanning**
The practice of analyzing an image's filesystem (OS packages, language dependencies) against a database of known CVEs (Common Vulnerabilities and Exposures). Tools such as Trivy, Grype, Snyk, and Docker Scout perform this analysis; integrating scanning into CI prevents vulnerable images from reaching production. See also *Vulnerability scan*.

**Image signing**
Cryptographically signing an image manifest so consumers can verify its provenance and integrity. Docker Content Trust (DCT) uses Notary; the newer Sigstore/Cosign ecosystem provides keyless signing tied to OIDC identity. Signing closes the gap between pulling a tagged image and knowing it was built by a trusted source.

**Init process**
A minimal PID 1 process whose job is to forward signals to child processes and reap zombie processes. In containers, the application often runs as PID 1 inadvertently (via exec form), which is fine if it handles `SIGTERM` and never forks; otherwise a purpose-built init like `tini` should be used. See also *Tini*, *Zombie reaping*.

---

## K

**Kubernetes**
An open-source container orchestration platform that automates deployment, scaling, and management of containerized workloads across clusters of hosts. Kubernetes operates on the desired-state model: you declare what you want (Deployments, Services, etc.) and the control plane reconciles reality to match. It has largely become the industry-standard orchestration layer above Docker.

---

## L

**Layer**
A single read-only filesystem diff produced by one instruction in a Dockerfile (`RUN`, `COPY`, `ADD`). Layers are stacked using a union filesystem to present a unified view. Layers are content-addressed and shared across images, so if two images share a base, the shared layers are stored and transferred only once.

---

## M

**Manifest list**
A top-level OCI/Docker object that maps a single image tag to multiple platform-specific image manifests (e.g., `linux/amd64`, `linux/arm64`). When you `docker pull ubuntu`, Docker automatically selects the manifest for your platform. Also called a *multi-architecture image* or *fat manifest*.

**Multi-architecture image**
An image published with a manifest list so that a single tag works on multiple CPU architectures and operating systems. Builders use `docker buildx` with `--platform` to produce and push platform-specific layers, then merge them into one manifest list. See also *Manifest list*.

**Multi-stage build**
A Dockerfile pattern using multiple `FROM` instructions to separate build-time concerns from runtime concerns. An early stage installs compilers and builds the application; a later stage copies only the compiled artifacts into a clean base image. The result is a small, production-ready image without build tools or intermediate files.

---

## N

**Named volume**
A Docker-managed storage volume referenced by a human-readable name rather than a host path. Docker creates and manages the volume's location on the host; containers mount it by name. Named volumes survive container removal, are easy to back up with `docker volume` commands, and are portable across environments — preferred over bind mounts for persistent application data.

**Non-root user**
A container best practice: running the application as a user with a UID other than 0 (root). If an attacker escapes the container process, a non-root UID limits damage on the host. Created with `USER` in the Dockerfile (e.g., `USER 1001`).

---

## O

**Orchestration**
The automated management of container lifecycle across multiple hosts, including scheduling, scaling, health monitoring, rolling updates, and self-healing. Kubernetes is the dominant orchestration platform; Docker Swarm is the simpler built-in alternative. Orchestration abstracts away individual hosts so you think in terms of services and replicas.

**OCI (Open Container Initiative)**
An industry standards body that defines the Image Specification and Runtime Specification, ensuring containers built by any OCI-compliant tool can be run by any OCI-compliant runtime. Docker images have conformed to OCI specs since Docker 1.10+, making them interoperable with containerd, Podman, and other runtimes.

---

## P

**PID 1**
The first process started in a Linux environment (or container), which is special: it receives signals that no other process handles, and it is responsible for reaping orphaned child processes. When Docker starts a container, the `ENTRYPOINT`/`CMD` process is PID 1; if that process is a shell wrapper, signals may not be forwarded correctly. Using exec form or a proper init process avoids this pitfall.

**Port publishing**
Mapping a port on the host to a port inside the container, allowing external traffic to reach the container. Specified with `-p <host-port>:<container-port>` on `docker run` or the `ports:` key in Compose. Publishing is separate from the `EXPOSE` instruction, which is documentation only.

**Pull**
The act of downloading an image (and its layers) from a registry to the local Docker daemon. Docker checks the local cache first and only downloads layers not already present. Pull is authenticated with `docker login` for private registries.

**Push**
The act of uploading a locally built image (and its new layers) to a registry so others can pull it. Typically the final step in a CI/CD pipeline after building and testing.

---

## R

**Registry**
A server that stores and distributes Docker images. Docker Hub is the default public registry; others include GitHub Container Registry, AWS ECR, Google Artifact Registry, and self-hosted options like Harbor. Images are identified by `<registry>/<repository>:<tag>`.

**Repository**
A named collection of images within a registry, typically corresponding to one application or library. A repository holds multiple tagged versions of the same image (e.g., `nginx:1.25`, `nginx:latest`, `nginx:alpine`).

**Restart policy**
A per-container rule telling Docker what to do when a container exits. Common policies: `no` (default, never restart), `always` (restart regardless of exit code), `on-failure[:max-retries]` (restart only on non-zero exit), `unless-stopped` (always restart unless manually stopped). Restart policies are set with `--restart` on `docker run` or `restart:` in Compose.

**Rolling update**
An orchestration strategy that replaces running container replicas one (or a few) at a time, ensuring some instances remain available throughout. Kubernetes Deployments and Docker Swarm services both support rolling updates with configurable max-surge and max-unavailable parameters, enabling zero-downtime releases.

**RUN**
A Dockerfile instruction that executes a command in a new layer on top of the current image and commits the result. It is most commonly used to install packages, compile code, or set up configuration. Chaining related commands with `&&` in a single `RUN` instruction keeps the layer count (and image size) smaller.

---

## S

**Secret leakage**
The accidental inclusion of sensitive data (API keys, passwords, certificates) in an image layer or build history. Because layers are permanent and content-addressable, a secret written in one `RUN` layer and deleted in a later `RUN` still exists in the earlier layer and can be extracted. Mitigations: use `--secret` mount (BuildKit), pass secrets at runtime via environment variables or volume mounts, and never use `ARG`/`ENV` for secrets.

**Service**
In Docker Compose (and Swarm), a named unit of work defined in `docker-compose.yml` that describes one application component — its image, ports, volumes, environment variables, and replica count. At runtime, Docker creates one or more containers to fulfill the service definition.

**Service discovery**
The mechanism by which containers in the same user-defined network find each other by service or container name rather than by IP address. Docker embeds a DNS resolver so that containers can resolve sibling containers by their Compose service name (e.g., `db`) without hardcoded IPs.

**Shell form**
The plain-string syntax for `CMD`, `ENTRYPOINT`, and `RUN` instructions: `CMD "executable arg1 arg2"`. Docker passes the string to `/bin/sh -c`, enabling shell features like variable expansion and pipes. The downside: signals are delivered to the shell, not the application, which can break graceful shutdown.

**SIGKILL**
An uncatchable, unblockable Unix signal (signal 9) that immediately terminates a process. Docker sends `SIGKILL` after the stop timeout elapses if the container has not already exited. Because the process cannot catch or ignore it, there is no opportunity for cleanup.

**SIGTERM**
The default Unix signal (signal 15) Docker sends to PID 1 when you run `docker stop` or the orchestrator wants to stop a container. A well-behaved application catches `SIGTERM`, finishes in-flight work, closes connections, and exits. The container then has a configurable grace period (default 10 seconds) before `SIGKILL` is sent.

**Slim image**
A Docker Hub image variant (often tagged `:slim` or `:slim-buster`) that strips non-essential OS packages compared to the full official image, reducing size and attack surface without going as far as distroless (the shell and common tools are usually retained). A sensible middle ground between convenience and minimalism.

---

## T

**Tag**
A human-readable label attached to a specific image manifest within a repository (e.g., `nginx:1.25.3`, `myapp:latest`). Tags are mutable pointers — `latest` today may resolve to a different image tomorrow — so pinning by digest is safer for reproducible deployments.

**Tini**
A tiny but correct init process designed to run as PID 1 in containers. It forwards signals to child processes and reaps zombie processes, solving both common PID 1 problems without requiring application changes. Docker has included tini as a built-in init since a certain version (invoke it with `docker run --init`); it can also be installed explicitly in a Dockerfile.

**tmpfs**
A mount type that stores data in the host's memory rather than on disk, visible inside the container. Data in a `tmpfs` mount does not persist after the container stops and is never written to disk, making it suitable for sensitive temporary data or performance-sensitive scratch space.

---

## U

**Union filesystem**
The layered storage driver (OverlayFS is the modern default on Linux) that merges multiple read-only layers and a single writable layer into one coherent filesystem view. When a container reads a file, the driver returns it from the topmost layer that contains it; writes always go to the writable layer. This design enables layer sharing and copy-on-write semantics.

**USER**
A Dockerfile instruction that sets the user (and optionally group) for all subsequent `RUN`, `CMD`, and `ENTRYPOINT` instructions and for the container process at runtime. Best practice: create a dedicated non-root user with `RUN adduser` and then switch to it with `USER` before the final `CMD`/`ENTRYPOINT`.

**User-defined network**
A Docker network created explicitly with `docker network create` rather than using the default bridge. Containers on the same user-defined network can reach each other by container name or Compose service name via embedded DNS, a feature not available on the default bridge network.

---

## V

**Volume**
A Docker-managed storage abstraction that persists data beyond a container's lifetime. Docker distinguishes named volumes (managed by Docker, referenced by name) from bind mounts (host paths). Volumes can be backed by local disk or remote storage drivers (NFS, cloud block storage, etc.).

**Vulnerability scan**
The automated process of inspecting an image's software bill of materials (SBOM) against CVE databases to identify known security flaws in OS packages, language libraries, and other dependencies. Scanners (Trivy, Grype, Docker Scout, Snyk) assign severity ratings (critical, high, medium, low) to help teams prioritize remediation. See also *Image scanning*.

---

## W

**WORKDIR**
A Dockerfile instruction that sets the working directory for all subsequent `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` instructions. If the directory does not exist, Docker creates it. Using `WORKDIR` instead of `RUN cd` keeps the Dockerfile readable and avoids issues with shell state not persisting across layers.

**Writable layer**
The thin read-write layer added on top of an image's read-only layers when a container is created. All filesystem changes made inside the running container — new files, modifications, deletions — go here. This layer is ephemeral: it disappears when the container is removed. Persisting data requires volumes or bind mounts.

---

## Z

**Zombie reaping**
The cleanup of zombie processes — child processes that have exited but whose exit status has not yet been collected by a parent. In a normal OS, init (PID 1) reaps orphaned zombies. In a container whose PID 1 is a naive application that never calls `waitpid`, zombie accumulation can exhaust the process table. A proper init process (tini, dumb-init) handles this automatically.

---

*Last updated: 2026-06-13. Verify all version-specific behavior and current defaults against the [Docker documentation](https://docs.docker.com).*
