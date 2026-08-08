# Minimal, Non-Root, Scanned Images
> **Smaller and safer go together**: Pick a minimal pinned base, run as a dedicated non-root user, keep secrets out of every layer, and scan before you ship.

**Tier:** Intermediate  ·  **Lesson handle:** Harden an image: switch to a minimal pinned base, add a dedicated non-root user that the process runs as, ensure no secret is embedded in any layer, run a vulnerability scan, and triage the findings into fix-now vs. accept-with-reason.

---

## Intuition

Picture two apartments in the same building. The first is a fully furnished show-flat: every room is stocked, every appliance is plugged in, the junk drawer has batteries, scissors, old receipts, and a master key for the building. The second apartment is a studio that was move-in cleaned: one bed, one chair, a kettle. If a burglar breaks into the show-flat they have tools, persistence, and a master key within arm's reach. If they break into the studio they find almost nothing to work with.

Your Docker image is an apartment. Every package, shell binary, compiler, and credential you ship into it is a tool a compromised process — or its attacker — can pick up. An image that starts from `ubuntu:latest`, installs a dozen build tools, runs as root, and bakes in a cloud credential from a build argument is the show-flat. An image that starts from a distroless base, drops the non-root app user, has no shell at all, and passes secrets at runtime via environment variables is the studio.

The goal of this lesson is to teach you how to build the studio: a minimal, pinned, non-root, secret-free image that you verify with a scanner before it ever reaches a registry.

This is not about paranoia. It is about reducing the blast radius of a future compromise. A container running as root with a shell available can trivially pivot to the host through a kernel exploit or a misconfigured mount. A container running as uid 10001 with no shell and a read-only filesystem turns that same exploit into a dead end.

---

## What's Actually Happening

### The surface area problem

Every package installed in an image is a potential CVE. A typical `ubuntu:latest`-based image might carry thousands of packages — init systems, cron daemons, text editors, libraries for features your app will never use. Each one has its own history of vulnerabilities. The fewer packages you ship, the smaller the set of CVEs that can ever apply to your image.

This is not hypothetical. Vulnerability scanners regularly find critical CVEs in base images from perfectly respectable sources. Those CVEs live in packages that have nothing to do with your application. Removing the packages removes the CVEs.

### Layers are permanent

You learned in L03 that a Docker image is a stack of read-only layers. Here is the implication that bites people: **a file added in one layer and removed in a later layer still exists in the earlier layer, and the earlier layer is present in the final image.** A scanner, a determined attacker, and anyone with `docker save` can read it.

This means you cannot fix a secret leak by deleting it in a subsequent `RUN`. If you `COPY secret.txt /tmp/` in layer 5 and `RUN rm /tmp/secret.txt` in layer 6, the secret is still in layer 5 forever. The only safe options are: never add it in the first place, or squash the entire image (which has its own costs and is usually not the right tool).

### UID 0 is special inside a container and sometimes outside it

A container process runs as whatever user the image declares in its `USER` instruction. If there is no `USER` instruction, the default is root — UID 0. Inside the container namespace, that is the full root user. If the container filesystem is bind-mounted to a host path (which is common for development and for some production patterns), files written by that process are owned by UID 0 on the host. More critically, certain kernel vulnerabilities, misconfigurations in container runtimes, or escape-via-volume techniques are only exploitable by a process that is already root. A non-root process cannot take advantage of them.

Running as a dedicated non-root user with a specific UID and GID is therefore a meaningful defense-in-depth layer, not a cosmetic checkbox.

### Base image flavors and their real tradeoffs

The Docker ecosystem has converged on a handful of minimal base image families. Understanding their tradeoffs is essential to choosing correctly.

**Debian slim** (`debian:bookworm-slim`, `python:3.12-slim`, etc.): A standard Debian environment with the documentation and locale packages stripped. Has `apt`, `bash`, `sh`, and the standard POSIX toolchain. Easiest to debug and extend. Still carries more packages than the alternatives.

**Alpine Linux** (`alpine:3.x`, `python:3.12-alpine`): Musl libc instead of glibc, busybox instead of GNU coreutils. Extremely small. Some compiled binaries — particularly Python native extensions and anything that assumes glibc behavior — either will not run at all or will run differently. Debugging inside Alpine with unfamiliar busybox tools is an acquired skill. Alpine has historically had fewer CVEs in the base OS layer, though this gap has narrowed as Debian slim has become more aggressive about backporting fixes.

**Distroless** (Google's `gcr.io/distroless/` family, Chainguard's `cgr.dev/chainguard/` family): No shell, no package manager, almost nothing that is not required for the runtime. These images are not built by layering packages onto a base — they are assembled from curated package lists using tools like `apko`. A distroless image containing only a Java runtime or a Go binary is genuinely small and has a dramatically smaller CVE surface. The tradeoff: you cannot `docker exec` into a running container and poke around, because there is no shell to exec. For production this is a feature. For debugging it requires running a side-car debug container.

**Scratch**: The empty base. `FROM scratch` and then `COPY` your statically compiled binary. Works beautifully for Go programs compiled with `CGO_DISABLED=1`. The resulting image contains exactly one file. Completely impractical for anything that has a runtime dependency.

### Pinning: tags vs. digests

`FROM python:3.12-slim` is a tag. Tags are mutable. The maintainer can push a new image to that tag tomorrow, and your next build will silently pick it up. For local development this is usually fine. For production it introduces non-determinism that can hide regressions, introduce new vulnerabilities, or break builds without a clear cause.

A digest pin looks like this:

```
FROM python:3.12-slim@sha256:<64-character-hex>
```

That SHA-256 refers to a specific immutable manifest. It will never point to anything else. Builds that use a digest pin are bit-for-bit reproducible from the base image forward. The cost is that you must deliberately update the pin when you want to pick up new base image patches — which is actually a feature: updates become explicit and auditable.

A practical middle ground many teams use is to pin by digest in the CI/CD pipeline (which builds release artifacts) and allow mutable tags in local development Dockerfiles (where iteration speed matters more than reproducibility).

### Vulnerability scanning

A scanner ingests the image's layer contents, extracts the package database and installed versions, and cross-references them against public CVE databases (the NVD, OS-specific security advisories like Debian Security, Alpine secdb, etc.). The output is a list of vulnerabilities with severity ratings and, crucially, whether a fixed version is available.

The two most commonly used scanners in CI/CD pipelines as of this writing are **Trivy** (open-source, fast, easy to run as a container or install as a binary, supports many image formats and also scans IaC and filesystem paths) and **Grype** (open-source, produced by Anchore, similar capability). Many registries — GitHub Container Registry, Amazon ECR, Docker Hub — also have built-in scanning that runs automatically on push.

A critical vulnerability with a known fix is a ship-blocker. A critical vulnerability with no fix yet (common for OS-level libraries between the disclosure date and the patch date) requires a triage decision: can you mitigate it at a different layer, or do you document it as accepted with a reason and a review date?

---

## The Workflow (copy this)

This workflow takes you from an existing intermediate image through the full hardening sequence. Start from the multi-stage Dockerfile you produced in L05 or adapt any working Dockerfile.

**1. Identify your current base and measure the starting point**

```bash
# Build your current image
docker build -t myapp:unhardened .

# Check the size
docker image ls myapp:unhardened

# Run a quick scan to establish a baseline
trivy image myapp:unhardened
```

Write down the image size and CVE count by severity. This is your before-state.

**2. Switch to a minimal base**

Open your Dockerfile's final stage. If it currently reads something like `FROM ubuntu:latest` or `FROM python:3.12`, change it to the appropriate minimal variant:

- Python app: `FROM python:3.12-slim` or `FROM python:3.12-alpine`
- Go app: `FROM gcr.io/distroless/static-debian12` (after building with `CGO_ENABLED=0`)
- Java app: `FROM gcr.io/distroless/java21-debian12`
- Node app: `FROM node:20-slim` or distroless Node

Rebuild and re-measure. You will typically see a dramatic size reduction and a significant CVE count drop at this step alone.

**3. Pin the base image to a digest**

Retrieve the current digest for the tag you chose:

```bash
docker pull python:3.12-slim
docker inspect --format='{{index .RepoDigests 0}}' python:3.12-slim
# outputs something like:
# python:3.12-slim@sha256:abc123...
```

Or use `docker buildx imagetools inspect python:3.12-slim` for a richer view. Update your `FROM` line to include the `@sha256:...` suffix.

Keep the tag as well for human readability — Docker uses only the digest when both are present:

```
FROM python:3.12-slim@sha256:<your-digest-here>
```

**4. Clean up packages in the same RUN layer**

If you install packages in the final stage (sometimes unavoidable), install and clean in one `RUN` command so the cache is never written to a layer:

For Debian/Ubuntu-based:
```dockerfile
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libpq5 \
    && rm -rf /var/lib/apt/lists/*
```

For Alpine:
```dockerfile
RUN apk add --no-cache libpq
```

The `--no-cache` flag on Alpine and the `rm -rf /var/lib/apt/lists/*` on Debian both prevent the package index from being stored in the layer. The `--no-install-recommends` flag on Debian prevents recommended-but-not-required packages from piling in.

**5. Create and switch to a non-root user**

Add these instructions to your final stage, before the `CMD` or `ENTRYPOINT`:

```dockerfile
# Create a non-root user with a specific UID
RUN groupadd --gid 10001 appgroup && \
    useradd --uid 10001 --gid appgroup --no-create-home appuser

# Ensure the app directory is owned by that user
RUN chown -R appuser:appgroup /app

# Switch to the non-root user for all subsequent instructions
USER appuser
```

On Alpine, `groupadd`/`useradd` are replaced by `addgroup`/`adduser`:

```dockerfile
RUN addgroup -g 10001 appgroup && \
    adduser -u 10001 -G appgroup -H -D appuser
USER appuser
```

On distroless images, users are pre-declared. Chainguard images run as non-root by default and document the user in their READMEs. Check the image documentation.

**6. Audit your layers for secrets**

Before building, grep your Dockerfile for anything that could carry a secret:

```bash
# Look for ARG or ENV instructions that might carry secrets
grep -i -E '(password|secret|token|key|api|credential)' Dockerfile
```

Also check any `.env` files or scripts that get COPY'd in. If you find secrets:

- Move them to runtime environment variables (passed via `-e` at `docker run` time or via your orchestrator's secret management).
- If you need secrets at build time (rare but real — e.g., fetching from a private package registry), use Docker BuildKit's `--secret` mount, which makes the secret available to a `RUN` instruction without writing it to any layer.

Verify your `.dockerignore` (from L04) excludes `.env`, credential files, and local configuration. Rebuild and inspect:

```bash
docker history myapp:hardened
```

Read every layer. Ask: "Does the command in this layer touch anything sensitive?" If you see a token or password in the history output, you have a layer that must be rebuilt from scratch, not patched.

**7. Build the hardened image and scan it**

```bash
docker build -t myapp:hardened .

# Scan with Trivy (install from https://trivy.dev or run as a container)
trivy image --severity HIGH,CRITICAL myapp:hardened

# Or with Grype
grype myapp:hardened
```

A real Trivy report is a table you triage row by row, not a pass/fail signal:

```text
myapp:hardened (debian 12.5)
=============================
Total: 3 (HIGH: 2, CRITICAL: 1)

┌───────────┬────────────────┬──────────┬────────┬───────────────┬───────────────┐
│  Library  │ Vulnerability  │ Severity │ Status │ Installed Ver │  Fixed Ver    │
├───────────┼────────────────┼──────────┼────────┼───────────────┼───────────────┤
│ libssl3   │ CVE-2024-6119  │ CRITICAL │ fixed  │ 3.0.11-1      │ 3.0.13-1      │
│ zlib1g    │ CVE-2023-45853 │ HIGH     │ fixed  │ 1:1.2.13.dfsg │ 1:1.3.dfsg-3  │
│ curl      │ CVE-2024-2398  │ HIGH     │ affected (no fix) │ 7.88.1-10 │ -   │
└───────────┴────────────────┴──────────┴────────┴───────────────┴───────────────┘
```

The two `fixed` rows are ship-blockers — bump the package or base image and rescan. The `affected (no fix)` row is your accept-with-reason candidate: log the CVE ID, why `curl` is unreachable by your app's code paths, and a date to re-check.

**8. Triage the findings**

For each HIGH or CRITICAL finding:

- Is there a fixed version available? If yes: update the relevant package or base image, rebuild, rescan. This is a ship-blocker until resolved.
- Is there no fix yet? Document the CVE ID, the affected package, the reason it must stay, and a review date. This is an accepted risk, not ignored risk.
- Is the vulnerable package something your application actually uses? Many OS-level CVEs exist in packages that are present in the image but completely unreachable by your app. The scanner cannot always know this, but you can reason about it.

Establish a policy — even informally — about what severity gate blocks a release. A common starting point: CRITICAL with a fix available always blocks; HIGH with a fix available blocks unless documented with a reason; everything else is tracked and reviewed on a schedule.

---

## Produce the Artifact

Below is a complete hardened Dockerfile for a Python web service. It uses multi-stage build (from L05), a pinned slim base, non-root user, clean package install, and no secrets in any layer. Fill in the digest for the actual tag you want to use.

```dockerfile
# ---- Build stage ----
FROM python:3.12-slim@sha256:<fill-in-digest> AS builder

WORKDIR /build

# Install build-only dependencies and clean in the same layer
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        gcc \
        libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---- Final stage ----
FROM python:3.12-slim@sha256:<fill-in-digest>

# Install only the runtime library, not the dev headers
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libpq5 \
    && rm -rf /var/lib/apt/lists/*

# Create a non-root user
RUN groupadd --gid 10001 appgroup && \
    useradd --uid 10001 --gid appgroup --no-create-home appuser

# Copy installed packages from the build stage
COPY --from=builder /install /usr/local

WORKDIR /app

# Copy application source
COPY --chown=appuser:appgroup src/ .

# Switch to non-root before the process starts
USER appuser

# No secrets in ENV — pass DATABASE_URL and API_KEY at runtime
ENV PYTHONUNBUFFERED=1

EXPOSE 8000

ENTRYPOINT ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Key points to notice:**

- The same pinned digest appears in both `FROM` instructions. If they differed you would have two separate bases to track.
- `gcc` and `libpq-dev` exist only in the build stage. They never reach the final image.
- `COPY --chown=appuser:appgroup` sets ownership in the same layer as the copy, avoiding a separate `RUN chown` that would double the layer size.
- `USER appuser` appears after all filesystem setup is done. Instructions after `USER` run as that user, so you cannot install system packages after this line without `sudo`, which you should not have.
- `DATABASE_URL` and `API_KEY` are not in the Dockerfile. They arrive at container startup via `-e DATABASE_URL=...` or an orchestrator secret.

---

## Pitfalls

### Pitfall 1: Cleaning the package cache in a separate RUN

**Wrong:**
```dockerfile
RUN apt-get update && apt-get install -y gcc
RUN rm -rf /var/lib/apt/lists/*
```

**Why it's wrong:** The first `RUN` creates a layer that permanently contains the package cache. The second `RUN` creates a new layer where it's gone, but the original layer with the cache still exists in the image. The image is not actually smaller.

**Fix:** Do the install and the cleanup in a single `RUN` command joined with `&&`.

---

### Pitfall 2: Secrets as build ARGs

**Wrong:**
```dockerfile
ARG API_KEY
RUN curl -H "Authorization: $API_KEY" https://internal-api.example.com/data > /app/seed.json
```

**Why it's wrong:** `ARG` values appear in `docker history`. Even if you never `ENV` the value, it is embedded in the layer metadata. Anyone who can pull the image can read it.

**Fix:** Use BuildKit's `--secret` mount for secrets needed at build time:

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=api_key \
    API_KEY=$(cat /run/secrets/api_key) \
    curl -H "Authorization: $API_KEY" https://internal-api.example.com/data > /app/seed.json
```

Build with:
```bash
docker build --secret id=api_key,src=~/.secrets/api_key .
```

The secret is available to that `RUN` command and only that command. It is never written to any layer.

---

### Pitfall 3: Assuming Alpine is always smaller and safer

Alpine is often smaller, but not always. A Python application that relies on compiled native extensions (numpy, cryptography, psycopg2, etc.) will typically need to compile those extensions from source on Alpine because pre-built wheels assume glibc. The compilation requires a C compiler and development headers — which wipes out the size advantage and introduces new packages. The resulting image can easily be *larger* than a slim Debian image that installs the pre-built wheel directly.

**Fix:** Benchmark. Build with both Alpine and slim, measure the final size and the CVE count. The right choice depends on your specific dependency set. For pure-Python apps, Alpine is usually a clear win. For apps with many native extensions, slim is often better.

---

### Pitfall 4: USER at the wrong point in the Dockerfile

**Wrong:**
```dockerfile
USER appuser
RUN apt-get install -y something
```

**Why it's wrong:** After `USER appuser`, all subsequent `RUN` commands execute as that user, which has no sudo access. The `apt-get` will fail with a permission error.

**Fix:** Complete all system-level setup before the `USER` instruction. The `USER` line is a line in the sand: everything above it is setup, everything below it is the application's operating context.

---

### Pitfall 5: Owning files as root then switching to non-root

**Wrong:**
```dockerfile
COPY src/ /app/
USER appuser
```

**Why it's wrong:** `COPY` without `--chown` defaults to UID 0 (root). When the container runs as `appuser`, it cannot write to `/app/` — and if your application writes log files, uploads, or SQLite databases to its own directory, it will crash at runtime.

**Fix:** Use `COPY --chown=appuser:appgroup src/ /app/` to set ownership at copy time, or add `RUN chown -R appuser:appgroup /app` before the `USER` switch. The `--chown` approach is preferred because it does not create an intermediate layer with root-owned files.

---

### Pitfall 6: Ignoring CVEs because the scanner output is overwhelming

On your first scan of an unhardened image the output can be hundreds of lines. The instinct to dismiss it as noise is understandable and dangerous.

**Fix:** Filter immediately to CRITICAL and HIGH with a fix available. That is your actual work queue. Everything else is background noise you can triage on a regular cadence. `trivy image --severity CRITICAL,HIGH --ignore-unfixed myapp:hardened` gives you exactly this view.

---

### Pitfall 7: Forgetting to pin the base image in CI

Your Dockerfile has a digest pin, but your CI pipeline builds with `--no-cache` using the same Dockerfile. Looks fine. However, if someone updates the Dockerfile locally, tests with a tag, and commits the tag instead of the digest, the next CI build picks up a new unreviewed base image.

**Fix:** Make digest pinning part of your code review checklist and add a CI lint step (or a simple `grep` in the pipeline) that fails if a `FROM` line contains a tag without a digest.

---

## Terms Used

**Surface area** — The set of code, packages, and capabilities present in an image that could be exploited if the container were compromised. Smaller images have smaller surface areas.

**Distroless** — A class of base images that contain only the language runtime and its direct dependencies, with no shell, package manager, or OS utilities. Associated with Google's `gcr.io/distroless/` project and Chainguard's `cgr.dev/chainguard/` ecosystem.

**Musl libc** — The C standard library implementation used by Alpine Linux, as opposed to glibc (GNU C Library) used by Debian, Ubuntu, Red Hat, and most other Linux distributions. The two are not fully compatible, which is why some native binaries compiled for glibc will not run on Alpine.

**Digest pin** — A `FROM` directive that references a specific image by its immutable SHA-256 content hash rather than a mutable tag. Guarantees that every build starts from exactly the same base image.

**CVE (Common Vulnerabilities and Exposures)** — A publicly disclosed security vulnerability with a standardized identifier (e.g., CVE-2024-12345), severity score, and often a description of affected versions and available fixes.

**Trivy / Grype** — Open-source container image vulnerability scanners. Both cross-reference image contents against public CVE databases and produce severity-rated reports.

**BuildKit `--secret` mount** — A Docker BuildKit feature that exposes a secret to a single `RUN` instruction via a temporary in-memory filesystem mount (`/run/secrets/<id>`), without writing the secret value to any image layer.

**`--no-install-recommends`** — An `apt-get install` flag that prevents Debian's package manager from installing packages that are merely recommended by the requested package, rather than strictly required. Significantly reduces the number of packages installed.

**`--no-cache` (Alpine)** — An `apk add` flag that prevents Alpine's package manager from writing the package index to disk, keeping the layer size minimal.

**UID / GID** — User ID and Group ID: numeric identifiers for users and groups in Linux. Containers running with UID 0 are running as root. A non-root user should be assigned a specific UID above 10000 to avoid collisions with system accounts.

**`docker history`** — A command that prints the layers of an image with the command that created each layer, including `ARG` values, useful for auditing what ended up in which layer.

**Blast radius** — The scope of damage that a successful compromise can cause. A root container with a full shell and network access has a large blast radius. A non-root container with no shell and minimal network access has a small one.

---

## Going Deeper

The hardened single-container image you have built here is a foundation, not a destination. The next challenge is connecting containers to each other and to persistent storage — because real applications are never a single process, and state that lives only in a container's ephemeral writable layer disappears the moment the container stops.

**Study next:**

- **Linux capabilities**: Even a non-root container may have capabilities like `NET_BIND_SERVICE` (binding to ports below 1024) or `SYS_ADMIN` granted by the container runtime. `docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE` gives you surgical control. Kubernetes Pod security contexts expose the same levers.
- **Read-only root filesystems**: `docker run --read-only` mounts the container's root filesystem as read-only. Combined with explicitly writable `tmpfs` mounts for `/tmp` and log directories, this eliminates an entire class of attacks that depend on writing executables to the filesystem.
- **Seccomp and AppArmor profiles**: Seccomp filters restrict which system calls the container process is allowed to make. Docker ships a default seccomp profile that blocks the most dangerous calls. Custom profiles can be tighter. This is the layer below capabilities and above the kernel.
- **SBOM (Software Bill of Materials)**: Tools like `syft` can generate a machine-readable inventory of every package in your image. An SBOM lets you answer "are we affected by this new CVE?" across your entire fleet in seconds rather than rebuilding and rescanning.
- **Chainguard and sigstore/cosign**: Chainguard's images are built with a minimal-by-construction toolchain and signed with sigstore/cosign, giving you cryptographic proof of image provenance in addition to size and CVE benefits.

**Bridge to rung 7:** A hardened image that runs in complete isolation is safe but not useful. Real services need to read and write data that outlasts the container, and they need to find each other by name without hardcoding IP addresses. Rung 7 — Persistence and Networking — teaches you how Docker volumes and bind mounts handle state, how user-defined networks enable service discovery, and why the distinction between `EXPOSE` and `-p` matters when you open a port to the world.
