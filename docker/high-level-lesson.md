# Docker — Containers: The Complete Mini-Course

Docker is the standard toolchain for packaging software into self-contained units that run the same way everywhere — your laptop, a colleague's machine, a cloud server. A **container** bundles an app, its runtime, and its dependencies into one artifact you can ship and run in isolation. By the end of this lesson you'll be able to: build and run your own images; write cache-efficient, secure, minimal Dockerfiles; persist data and network containers together; declare a whole multi-service stack with Compose; make containers shut down gracefully under real operational pressure; and talk fluently about registries, digests, and the conceptual leap from single-host Docker to fleet-scale orchestration (Kubernetes).

The ten levels build strictly on each other: mental model → authoring → caching → build hygiene → image shape → hardening → state/networking → multi-service composition → lifecycle correctness → the road to orchestration. Don't skip — later levels assume the vocabulary of earlier ones.

**How to use this lesson:** Read it top to bottom once, then use it as a spoken-review script — pause after each level and explain the concepts back out loud before moving on. The "Prove it" line at the end of each level is a hands-on artifact you can actually go do between conversation turns.

## The 10-Level Map

| Level | Tier | Capability |
|------:|------|------------|
| 1 | Beginner | Images vs. Containers: the mental model |
| 2 | Beginner | Your First Dockerfile |
| 3 | Novice | Layers and the Build Cache |
| 4 | Novice | The Build Context and `.dockerignore` |
| 5 | Intermediate | Multi-Stage Builds |
| 6 | Intermediate | Minimal, Non-Root, Scanned Images |
| 7 | Advanced | Persistence and Networking |
| 8 | Advanced | Multi-Container Apps with Compose |
| 9 | Expert | Lifecycle, Signals, and PID 1 |
| 10 | Master | Registries and the Path to Orchestration |

---

## Level 1 — [Beginner] Images vs. Containers: The Mental Model

**Capability:** Given an unfamiliar image, you can `pull`, `run`, inspect with `ps`, `stop`, and `rm` it — narrating what's happening to images vs. containers vs. tags the whole time.

**Cluster:** what a container actually is (an isolated process, not a VM); the image as an immutable read-only template vs. the container as a running instance with a thin writable layer on top; the registry-pull-run loop; how `run`, `ps`, `images`, `stop`, `rm` map to those concepts; image vs. container vs. tag.

### Teaching

Think of an image as a recipe and a container as the act of cooking it. The recipe is fixed, sits on a shelf, and doesn't get "used up" — you can bake a hundred batches from the same recipe, each independent. An **image** is a frozen, read-only layered filesystem snapshot plus metadata (env vars, default command, exposed ports). It does nothing by itself. A **container** is what happens when Docker takes that snapshot, adds a thin writable layer on top, and starts a process inside an isolated environment. Crucially, a container is *not* a VM — there's no hypervisor, no emulated hardware. It's an ordinary Linux process the kernel isolates using two primitives: **namespaces** (a private view of process IDs, network interfaces, hostname, mounts — the container thinks it's alone on a machine) and **cgroups** (resource limits — CPU, memory, I/O — so a runaway container can't starve the host). Because there's no hypervisor, containers start in milliseconds and the process is literally visible in the host's own process table.

Under the hood, Docker images are stacks of read-only layers merged into one coherent view by a **union filesystem** (OverlayFS on Linux). When a container starts, Docker mounts those layers read-only and adds one more, empty, writable layer on top. Reads fall through to whatever layer owns the file. The first write to a file already in a lower layer triggers **copy-on-write**: the storage driver copies that file up into the writable layer, then modifies the copy — the original in the image is never touched. When you `docker rm` a container, only that writable layer is deleted. The image's read-only layers, shared by every other container that was ever spun up from it, are completely unaffected. This is why "container state is ephemeral by design" — it's the property that makes containers safe to deploy in bulk and throw away without ceremony.

The **registry-pull-run loop** is: `registry --pull--> local image cache --run--> container`. Images live in up to three places — a registry (Docker Hub by default; private options include ECR, GHCR, self-hosted), your local image cache (`docker images`), or as the basis of a running/stopped container. `docker run` compresses pull+run: if the image isn't cached, Docker pulls it first automatically.

A **tag** is a mutable, human-readable pointer to a specific image manifest — `nginx:latest`, `nginx:1.27-alpine`. Tags can be reassigned by the image owner at any time; pulling `nginx:latest` today and next month can yield different bytes. A **digest** (`nginx@sha256:...`) is the immutable content hash of the manifest — pin to it and you get exactly the same bytes forever. `latest` is not magic; it's just the tag Docker applies by default when none is specified, and it means "whatever was most recently pushed under that name," not "the newest stable version."

Command vocabulary: `docker pull` fetches an image; `docker images` lists your local cache; `docker run` creates+starts a container (pulling first if needed); `docker ps` shows running containers, `docker ps -a` shows *all* including stopped ones (a very common beginner trip-up — stopped containers don't disappear, they sit there occupying disk until `rm`'d); `docker stop` sends SIGTERM then SIGKILL after a grace period, transitioning the container to `Exited` — it does **not** delete it; `docker rm` permanently deletes a stopped container and its writable layer; `docker rmi` deletes an image from the local cache but refuses if any container (even stopped) still references it. `--rm` on `docker run` auto-deletes the container on exit — handy for one-shot use. `-d` runs detached (background); `-it` gives you an interactive TTY session. `-p host:container` publishes a port; without it, nothing outside Docker's internal network can reach the container.

Common pitfalls: confusing `docker ps` (running only) with `docker ps -a`; assuming `docker stop` deletes the container (it doesn't — use `docker rm` or `--rm`); assuming `latest` is always fresh; trying to `rmi` an image while a container still references it; writing important data into a container's writable layer and losing it forever on `rm` (the fix — volumes — comes in Level 7); running everything as root by default (fixed in Level 6); confusing image IDs (from `docker images`) with container IDs (from `docker ps -a`) — use `--name` to avoid this; port conflicts when two containers both try to bind the same host port.

**Prove it:** Pull a public image, run it interactively and detached, list running vs. stopped containers, then stop and remove the container while keeping the image — and explain in one paragraph why the image survived but the container's filesystem changes did not.

---

## Level 2 — [Beginner] Your First Dockerfile

**Capability:** Author a working Dockerfile from scratch, build it with `docker build -t myapp:v1`, run your own image, and distinguish build-time instructions from run-time behavior — reading the build output as a sequence of steps.

**Cluster:** authoring a Dockerfile from a base image; core instructions `FROM`, `RUN`, `COPY`, `WORKDIR`, `ENV`, `EXPOSE`, `CMD`; building with `docker build -t`; tagging and the implicit `latest`; build-time vs. run-time; reading build output.

### Teaching

A Dockerfile is a recipe card: a plain-text script Docker follows top-to-bottom, exactly once per build, to produce a finished image. The single most important distinction to internalize here: **the Dockerfile is read at build time; the container lives at run time.** `RUN npm install` executes *during the build* — by the time anyone runs the resulting container, that install already happened and its output is baked into a layer. `CMD`, by contrast, is a run-time concern — it doesn't execute at all during `docker build`.

The build process: Docker collects the **build context** (the directory you point it at), reads the Dockerfile top to bottom, executes each instruction as a discrete step, and after each step commits the resulting filesystem state as a new read-only layer. At the end all layers stack into the final tagged image. Each layer is identified by a content hash; if Docker has already built an identical layer, it reuses it instead of re-executing (the build cache — the full mechanics come in Level 3).

Core instructions:
- **`FROM <image>[:<tag>]`** — always the first real instruction; declares the base image, the starting filesystem everything else builds on top of.
- **`WORKDIR /path`** — sets the working directory for every subsequent `RUN`/`COPY`/`CMD`/`ENTRYPOINT`; creates the directory if missing. Prefer this over `RUN cd` — shell state doesn't persist across layers anyway.
- **`COPY <src> <dest>`** — copies files from the build context into the image. Build-time only; editing the source file afterward has zero effect on already-built images.
- **`RUN <command>`** — executes a shell command at build time and commits the result as a layer. Typical uses: installing packages, compiling code.
- **`ENV KEY=value`** — sets an environment variable visible both during later build steps and at container runtime. Never put secrets here — `ENV` values show up in `docker inspect`.
- **`EXPOSE <port>`** — metadata only. It documents which port the process listens on; it does **not** publish or open anything. Actual port publishing happens with `-p` at `docker run` time.
- **`CMD [...]`** — the default command run when a container starts. Only the last `CMD` in a file has effect. Prefer the JSON-array **exec form** (`["python", "app.py"]`) over shell form — this affects signal handling, covered fully in Level 9.

Tagging: `docker build -t myapp:1.0 .` names the resulting image `myapp` with tag `1.0`. Omit the tag and Docker applies `latest` automatically — a convention, not a promise of recency. You can apply additional tags later with `docker tag`.

Build output reading: each `[N/N]` bracketed line is one instruction; a `CACHED` marker means Docker reused a prior layer rather than re-executing. On a source-only edit and rebuild, you'll typically see `FROM` and `WORKDIR` cached while `COPY app.py .` re-runs — because the content hash for that `COPY` changed. This output is your primary debugging tool: errors appear inline at the exact step that failed.

Pitfalls: using `FROM python:latest` (non-reproducible — pin a specific tag); forgetting `-p` and wondering why `localhost` doesn't respond (`EXPOSE` does nothing at runtime); running as root by default (deferred to Level 6); shell-form `CMD` wrapping your process in `/bin/sh -c`, making the shell PID 1 instead of your app (breaks signal delivery — Level 9 territory); `COPY . .` accidentally sweeping in secrets and `.git` (fixed properly with `.dockerignore` in Level 4); expecting a running container to pick up source edits without a rebuild — it won't, the source was baked in; not reading the build output; and naming the file anything other than literally `Dockerfile` (capital D, no extension) unless you pass `-f`.

**Prove it:** Write a Dockerfile that packages a small app (e.g. a one-file web server), build it with a meaningful tag, run it, and reach the app from the host — then change one source line, rebuild, and observe which steps re-run.

---

## Level 3 — [Novice] Layers and the Build Cache

**Capability:** Predict when the build cache will hit or bust; deliberately order instructions (manifests/installs before source) to maximize reuse; explain `CMD` vs. `ENTRYPOINT` and exec vs. shell form; understand how `.dockerignore` feeds into what the cache sees.

**Cluster:** each instruction creates a layer; layers are content-addressed and stacked via a union filesystem; the build cache and how it invalidates (a changed instruction busts every layer after it); instruction ordering for cache efficiency; `CMD` vs. `ENTRYPOINT` and exec vs. shell form; `.dockerignore`'s role in what the cache and context see.

### Teaching

Picture a stack of transparent acetate sheets: each Dockerfile instruction (`FROM`, `RUN`, `COPY`, `ENV`, etc.) adds one sheet on top of all previous ones. Once built, each sheet is stored by a **content hash**. If the next build's instruction and its inputs are identical, Docker reuses the cached sheet outright — no re-execution. Change one sheet and every sheet above it must be rebuilt, because their hashes were computed *including* the hash of the layer below — this is not a bug, it's the only correct behavior for a content-addressed chain: layer N+1 was built on top of layer N, so if N changes, N+1's old hash is meaningless.

The cache key for a given instruction is derived from: the instruction text itself; for `COPY`/`ADD`, a checksum of the actual bytes being copied (not timestamps — `touch`ing a file without changing its content is still a cache hit); and the hash of the parent layer. When Docker hits a cache miss at some instruction, it executes it, stores the new layer, and — critically — marks every subsequent instruction as an automatic miss too, without even checking. This "once busted, always busted for the rest of the build" rule is exactly why instruction ordering is a first-class design decision, not bikeshedding.

The single highest-leverage move: **copy your dependency manifest first, install, then copy source.** A naive Dockerfile does `COPY . . ` then `RUN npm install` — any source edit anywhere invalidates the `COPY .` layer, which busts the install layer, meaning every single-line change re-downloads the entire dependency tree. Flip the order: `COPY package.json package-lock.json ./` → `RUN npm ci` → `COPY src/ ./src/`. Now source-only edits only bust the final `COPY`, and the (often 90-second) install layer stays cached indefinitely. This pattern generalizes across ecosystems: `go.mod`/`go.sum` + `go mod download`; `requirements.txt` + `pip install`; `Gemfile.lock` + `bundle install`; `Cargo.toml`/`Cargo.lock` + `cargo fetch`.

`ENTRYPOINT` vs `CMD`: **ENTRYPOINT defines the executable** — the fixed thing the container fundamentally *is*. **CMD defines default arguments** — replaceable at `docker run` time. Pattern: `ENTRYPOINT ["node"]` + `CMD ["server.js"]` means `docker run myimage debug.js` runs `node debug.js` — the executable stays fixed, only the argument changes. Using only `CMD` means the *whole* command is replaceable by anything passed to `docker run`.

**Exec form vs. shell form** matters enormously and resurfaces heavily in Level 9. Shell form (`CMD node server.js`) gets wrapped as `/bin/sh -c "node server.js"` — your process becomes a *child* of the shell, which is PID 1. When Docker sends SIGTERM (on `docker stop`), it goes to PID 1 — the shell — which frequently does not forward it. Exec form (`CMD ["node", "server.js"]`) bypasses the shell entirely; your process *is* PID 1 and receives signals directly. **Rule: always use exec form for `CMD` and `ENTRYPOINT`.** Shell form is fine for `RUN` (where signal handling is irrelevant) but a trap for the run-time instructions. One caveat: exec form does not perform shell variable expansion — `$PORT` stays literal unless you explicitly reintroduce a shell (`CMD ["/bin/sh", "-c", "node server.js --port $PORT"]`), at which point think hard about whether you actually need to.

`.dockerignore` (detailed in Level 4) affects caching too: files that change on every build but aren't excluded (a stray log file, `.git`, compiled artifacts) bust a `COPY . .` cache entry even when your actual application code hasn't changed. A tight `.dockerignore` produces a stable context hash.

Pitfalls: copying everything before installing (busts cache on every edit); shell-form `ENTRYPOINT` (signal-forwarding trap); putting `ENV` after `COPY` (unnecessarily busts the copy layer, and some installers need to see `ENV` before they run); treating `CMD` as immutable when it's just a default; splitting related `RUN` commands across multiple layers so a later `rm` doesn't actually shrink the image (`apt-get update`, `install`, and `rm -rf /var/lib/apt/lists/*` must be one chained `RUN` — see Level 6 for why); a stale lockfile causing `npm ci` to fail after the cache correctly busts on a `package.json` change; overusing `--no-cache` as a substitute for correct ordering; and mixing exec/shell forms between `ENTRYPOINT` and `CMD` (if `ENTRYPOINT` is shell form, `CMD` is silently ignored entirely).

**Prove it:** Reorder a Dockerfile so dependency installation is cached independently of source changes, then time a rebuild after a source-only edit and show the dependency-install layer was reused from cache.

---

## Level 4 — [Novice] The Build Context and `.dockerignore`

**Capability:** Understand that `docker build` sends the *entire* context to the daemon upfront; write effective `.dockerignore` files; prefer `COPY` over `ADD`; know that `COPY` paths resolve relative to the context root, not your shell.

**Cluster:** what the build context is and how it's fully transferred before any instruction runs; how a bloated context slows builds and can leak secrets; writing an effective `.dockerignore`; `COPY` vs `ADD` and why `COPY` is the default; how `COPY` paths resolve to the context root, not your shell.

### Teaching

When you run `docker build .`, that trailing dot isn't just "where's the Dockerfile" — it tells the Docker CLI to tar up *everything* rooted at that path and ship the whole bundle to the daemon **before a single instruction executes**. This is the **build context**. The daemon can't see your filesystem generally; it only sees what was sent. Every megabyte of `node_modules`, every gigabyte of `.git` history, every accidentally-included `.env` — all of it transfers immediately, unconditionally.

Two concrete consequences: **slow builds** (a multi-hundred-MB context re-transfers on every single build regardless of what actually changed) and **secret leakage** (if `.env`, `credentials.json`, or a private key lands in the context and any `COPY . .` is broad enough to catch it, that secret is now baked permanently into an image layer, extractable by anyone who pulls the image). The critical detail: **the daemon cannot retroactively remove files from the context once received.** Even if your Dockerfile never references a file, if it was in the context it was transferred and stored.

`.dockerignore` sits at the **context root** — the same directory you pass as the build path — and is read *before* the directory walk, so excluded files never touch the daemon at all; it's a client-side filter. If you specify a different Dockerfile with `-f`, `.dockerignore` is still read from the context root, not wherever the Dockerfile itself lives.

Syntax mirrors `.gitignore` closely but isn't identical: blank lines and `#` comments are ignored; a leading `!` re-includes a previously excluded pattern; a pattern without a slash matches at any depth (`*.log` excludes every log file anywhere); a pattern with a slash is anchored (`docs/*.md` doesn't touch `docs/api/reference.md`); `**/` matches any depth explicitly; a trailing `/` restricts the match to directories only. One quirk: the Dockerfile and `.dockerignore` itself are always sent regardless of patterns, because the daemon needs the Dockerfile to run the build at all.

`COPY` vs `ADD`: both pull files from the context into the image, but `ADD` has two "extra" behaviors that are mostly traps — it will fetch and auto-extract a remote URL (introducing a non-reproducible network dependency at build time, and bypassing any cache/ignore protection), and it will silently auto-extract local `.tar`/`.tar.gz`/etc. archives. Use `COPY` as the default; reserve `ADD` only when you specifically want that auto-extract behavior, and comment why.

`COPY` source paths are always resolved relative to the **context root**, never your shell's current directory and never the Dockerfile's own directory. This trips people up in nested project layouts: you cannot use `..` to escape the context root — it's a sealed boundary. If a Dockerfile needs sibling files from outside its own directory, either move the context root higher (`docker build -f backend/Dockerfile .` run from the parent) or restructure so everything needed is inside the context.

Modern Docker uses **BuildKit** by default, which performs *lazy* context loading — fetching only the files an instruction actually needs rather than transferring everything upfront — making `.dockerignore` even more impactful, since it lets BuildKit skip large excluded directories entirely.

Pitfalls: `COPY . .` with no `.dockerignore` at all (the most common and most dangerous mistake); putting `.dockerignore` in the wrong directory relative to the actual context root; forgetting `node_modules` (or `venv`, `target`, etc.) — reinstalling from the manifest inside the image is the whole point, don't also ship the local copy; secrets in intermediate layers — `COPY .npmrc ./` then later `RUN rm .npmrc` does **not** remove the secret, because the earlier layer still exists and is still inspectable (the real fix is BuildKit's `--secret` mount, which exposes a secret to one `RUN` instruction without ever writing it to a layer); over-excluding with aggressive wildcards causing confusing "file not found" `COPY` failures; using `ADD` when `COPY` would do; and forgetting `.git` specifically — it's invisible until you check, and there's no build scenario that legitimately needs VCS metadata inside an image (inject a commit SHA via `ARG` instead if you need it).

**Prove it:** Add a `.dockerignore` that excludes VCS metadata, local dependency folders, and secrets, then demonstrate the before/after difference in context size and confirm no excluded file landed in the final image.

---

## Level 5 — [Intermediate] Multi-Stage Builds

**Capability:** Routinely write Dockerfiles with multiple `FROM` stages, name them with `AS`, and use `COPY --from=<stage>` to pull only compiled artifacts into a lean final image — leaving the compiler and dev tooling behind. Target a specific stage with `--target` for debugging.

**Cluster:** separating the build environment from the runtime environment; multiple `FROM` stages, naming with `AS`, `COPY --from`; leaving compilers/dev deps/tooling behind; targeting a stage with `--target`; a fat builder stage and a lean final stage; how this collapses many intermediate layers into a small runtime image.

### Teaching

Imagine baking a wedding cake: you need industrial mixers, specialty pans, bags of flour — a whole kitchen — but the guest only wants the cake, not the kitchen crated up alongside it. A single-stage Docker build ships the entire kitchen with the dessert. Multi-stage builds let you use the kitchen fully, then slide just the cake into a small box for delivery.

The mechanism: **a Dockerfile can have more than one `FROM` instruction**, and every `FROM` starts a completely fresh stage with its own layer stack — nothing carries forward automatically. You name each stage with `AS <name>` (`FROM node:20 AS builder`), then in a later stage pull specific artifacts across with `COPY --from=builder /app/dist ./dist`. Only those exact bytes land in the current stage; the 800MB compiler toolchain that produced them stays behind entirely. `--from` can even reference an external image, not just a stage in the same file (e.g. pulling CA certificates from a public Alpine image).

Why this collapses image size: the final image's layer graph contains *only* the layers built from the last `FROM` (or the `--target`ed one) plus that stage's own base image layers. The build cache on the host still retains the builder stage's layers — so incremental rebuilds stay fast, Docker doesn't re-run `npm install` if manifests are unchanged — but when you push the tagged final image, only the runtime stage's layers travel over the wire. BuildKit adds two further optimizations: it only builds stages the target actually depends on (an unused auxiliary test stage is never executed), and it can parallelize independent stages that share no dependency.

`FROM scratch` is the extreme case — Docker's genuinely empty base, zero packages, zero shell. It works beautifully for statically linked binaries (classically Go, compiled with `CGO_ENABLED=0` so there's no libc dependency at all) — the entire final image can be a single ~10MB file versus several-hundred-MB for the single-stage version, an order-of-magnitude reduction that's completely typical. The catch: `scratch` has no shell (`sh`, `bash`, `ls` don't exist), so you can't `docker exec` into it for debugging and any binary calling `getpwuid()` or reading `/etc/passwd` will crash. For non-Go languages, or when you need any runtime dependency at all, use `alpine` or `distroless` instead (Level 6 covers these tradeoffs).

`--target <stage>` stops the build after a named stage and tags that intermediate image — useful for running tests inside the full builder environment (`docker build --target builder -t myapp:test .`, then `docker run myapp:test npm test`) before promoting the actual final image only if tests pass. Both builds reuse the same cache, so you don't pay to reinstall dependencies twice.

The pattern generalizes cleanly: for Node, a `deps` stage installs production-only dependencies, a `builder` stage installs everything and runs the bundler, and a `runtime` stage copies only the production `node_modules` and compiled output forward — `devDependencies` (TypeScript, ESLint, test runners) never touch the shipped image. For Python, `pip install --prefix=/install` concentrates packages so a single `COPY --from=builder /install /usr/local` grabs them all.

Pitfalls: forgetting `scratch` has no shell (breaks shell-form `CMD` and interactive debugging — fix by ensuring `CGO_ENABLED=0` for Go, or using `alpine`/`distroless` for everything else); copying the wrong path with `COPY --from` (be explicit — copying an entire directory tree when you meant one binary); shipping build secrets baked into an intermediate stage even though the final image doesn't include those layers — if you push `--target builder` anywhere, or the secret sits in the host build cache, it's still exposed (use BuildKit secret mounts); repeating the Level 3 cache-ordering mistake inside a multi-stage file (source before manifest); referencing stages by numeric index instead of name (fragile — inserting a new stage silently shifts every index); underusing `--target` as a first-class CI pattern rather than only a debug convenience; and, for Node specifically, forgetting that `node_modules` built in a glibc (Debian) builder can crash if copied into a musl (Alpine) runtime — native modules need matching OS families, or an explicit `npm rebuild` in the runtime stage.

**Prove it:** Convert a single-stage image that ships its entire toolchain into a multi-stage build whose final image contains only the runtime and the compiled/bundled artifact — and show the resulting image-size drop.

---

## Level 6 — [Intermediate] Minimal, Non-Root, Scanned Images

**Capability:** Make deliberate base-image choices, run as a non-root `USER`, clean package caches within the same `RUN` layer, never bake secrets into any layer, pin base images by tag or digest, and run + interpret a vulnerability scan.

**Cluster:** minimal base tradeoffs (`slim`/`alpine`/`distroless` and their libc/debugging caveats); non-root `USER`; dropping packages and cleaning caches in the same layer; never baking secrets (they persist even if deleted later); pinning tags/digests for reproducibility; scanning for known vulnerabilities and reading the report.

### Teaching

Picture two apartments: a fully furnished show-flat with a junk drawer full of tools and a master key, versus a move-in-clean studio with a bed, a chair, a kettle. Every package, shell binary, and credential in your image is a tool a compromised process (or its attacker) can pick up. This lesson is about deliberately building the studio.

**Surface area** is the guiding concept: every installed package is a potential CVE. A typical `ubuntu:latest`-based image can carry thousands of packages you'll never use, each with its own vulnerability history. Fewer packages shipped means fewer CVEs that can ever apply.

**Layers are permanent** — you learned this in Level 3, and here it becomes a hard security constraint: a file added in one layer and removed in a later layer *still exists in the earlier layer*, present in the final image and readable via `docker save` or `docker history`. You cannot fix a secret leak by `RUN rm`ing it afterward — it's already permanently embedded. The only fixes are never adding it in the first place, or (rarely worth it) squashing the image.

**Non-root matters concretely, not cosmetically.** If there's no `USER` instruction, the process runs as UID 0 — full root inside the container namespace. Certain kernel vulnerabilities, container-runtime misconfigurations, and volume-escape techniques are only exploitable by a process that is already root; a non-root process is a dead end for those specific attacks. Running as a dedicated non-root UID (typically above 10000) is real defense-in-depth.

**Base image tradeoffs**, concretely:
- **Debian slim** (`debian:bookworm-slim`, `python:3.12-slim`) — has `apt`, `bash`, standard POSIX tools; easiest to debug and extend; still more packages than the alternatives below.
- **Alpine** — musl libc + busybox, extremely small (~5MB base). Compiled binaries assuming glibc behavior (many Python native extensions) can fail or misbehave. Historically fewer CVEs in the base OS, though the gap with Debian slim has narrowed.
- **Distroless** (Google's `gcr.io/distroless/`, Chainguard's `cgr.dev/chainguard/`) — no shell, no package manager, only the language runtime and its direct dependencies. Dramatically smaller attack surface. The tradeoff: no `docker exec` into a running container for interactive debugging, since there's no shell — production benefit, debugging cost (pair with a separate debug-variant image if needed).
- **Scratch** — the fully empty base from Level 5; works only for statically compiled binaries.

**Pinning**: `FROM python:3.12-slim` is a mutable tag — the maintainer can push new content under that name tomorrow, silently changing your next build. A **digest pin** (`FROM python:3.12-slim@sha256:<64-hex>`) references an exact immutable manifest forever; builds using it are bit-for-bit reproducible from the base forward, and updates become an explicit, auditable, deliberate action rather than something that happens to you. A common middle ground: digest-pin in CI/release pipelines, allow mutable tags in local dev Dockerfiles where iteration speed matters more.

**Vulnerability scanning**: a scanner (Trivy, Grype, Docker Scout, Snyk are the common ones at time of writing — verify current tooling) ingests an image's package database and cross-references it against CVE databases (NVD, Debian Security, Alpine secdb), producing severity-rated findings with, crucially, whether a fix is already available. Triage: a CRITICAL with a fix available is a ship-blocker; a CRITICAL with no fix yet requires a documented accept-with-reason-and-review-date decision, not silent dismissal; and reason about whether a flagged package is even reachable by your application — the scanner can't always know that, you can.

Practical hardening steps: switch the final stage's `FROM` to a minimal variant; retrieve and pin the digest (`docker inspect --format='{{index .RepoDigests 0}}' <image>`); install and clean package caches in one chained `RUN` (`apt-get update && apt-get install -y --no-install-recommends X && rm -rf /var/lib/apt/lists/*` — Debian; `apk add --no-cache X` — Alpine) so the cache never persists to a separate layer; create a non-root user and `USER` into it before the final `CMD`/`ENTRYPOINT` (`groupadd`/`useradd` on Debian, `addgroup`/`adduser` on Alpine; distroless images pre-declare their user — check the image docs); audit for secrets with a targeted grep across the Dockerfile and any copied `.env`/config files, and move anything sensitive to runtime environment variables or a BuildKit `--secret` mount; and finally build, scan, and triage.

Pitfalls: cleaning the package cache in a *separate* `RUN` (doesn't work — the earlier layer still has it); secrets passed as build `ARG`s (they appear in `docker history` even without an `ENV` — use `--mount=type=secret` instead); assuming Alpine is always smaller and safer — apps with heavy native extensions (numpy, cryptography, psycopg2) often need a C compiler on Alpine to build from source, which can make the resulting image *larger* than a slim Debian image using a prebuilt glibc wheel — benchmark both; putting `USER` before you still need root for setup (subsequent `RUN`s will fail with permission errors — `USER` should be a line in the sand, everything above it is setup, everything below is the app's context); `COPY` without `--chown` leaving files root-owned so a non-root process can't write logs/uploads/SQLite files at runtime (`COPY --chown=appuser:appgroup` fixes this in the same layer, no extra `chown` layer needed); dismissing scanner output as noise — filter immediately to `CRITICAL,HIGH` with a fix available, that's your real queue; and forgetting to enforce digest pinning in CI even though your Dockerfile has one — add a lint step that fails on a bare tag in `FROM`.

**Prove it:** Harden an image — switch to a minimal pinned base, add a dedicated non-root user, ensure no secret is embedded in any layer, run a vulnerability scan, and triage the findings into fix-now vs. accept-with-reason.

---

## Level 7 — [Advanced] Persistence and Networking

**Capability:** Explain why container filesystems are ephemeral and choose the right persistence mechanism; know why user-defined bridge networks give DNS-by-name while the default bridge doesn't; distinguish publishing a port from merely exposing it.

**Cluster:** why container filesystems are ephemeral and how to persist data; named volumes vs. bind mounts vs. tmpfs and when each fits; volume ownership/permission pitfalls under a non-root user; default bridge vs. user-defined bridge and DNS-based service discovery; publishing ports vs. exposing them; container-to-container communication on a shared network.

### Teaching

A hotel room resets on checkout — that's a container's writable layer by default: one writable scratch layer on top of the read-only image, gone the instant `docker rm` runs. Two additions fix real applications: **a safe-deposit box in the lobby** (a named volume — persists independent of any container's lifecycle) and **an internal phone system where you dial by room name, not number** (a user-defined bridge network with built-in DNS — resolve containers by name, not by IP that changes on every restart). Every production system needs both.

Mechanically, mounts **punch through** the union filesystem stack from Levels 1 and 3: for a specific path inside the container, Docker bypasses the layered copy-on-write entirely and reads/writes directly to a host-side (or Docker-managed) location. The container's lifecycle then has zero effect on that specific path's data.

**Three kinds of mounts**, with distinct use cases:
- **Named volume** — lives under Docker's own storage root (`/var/lib/docker/volumes/`), managed entirely by the daemon. Survives container removal, is backup-friendly (`docker volume inspect`), and is the right default for databases and any persistent app state.
- **Bind mount** — maps an arbitrary host path directly into the container. Great for local development (edit on the host, see it instantly inside the container) but couples you to a specific host directory layout and creates ownership friction with non-root users.
- **tmpfs** — RAM-only, never touches disk, gone the moment the container stops. Right for scratch space or sensitive temporary data that must never be written to disk.

**Networking**: every container defaults onto the `bridge` network (`docker0`), which gives IP connectivity but **no DNS** — containers can only reach each other by IP, and IPs are assigned dynamically, so they can change on restart, making hardcoded addresses fragile. A **user-defined bridge network** (`docker network create app-net`) enables Docker's embedded DNS for that network: every container is registered by its `--name` (or `--network-alias`), and any sibling container can open a connection to `http://db:5432` and have it resolve correctly, even across restarts. This DNS is scoped per-network — a container on network A cannot resolve names on network B, which is itself a security boundary: you explicitly opt a container into a network to grant it visibility.

**Publishing vs. exposing** is a distinction that trips people up constantly: `EXPOSE` in a Dockerfile (or `--expose` at runtime) is pure documentation — it does nothing at the network level. `-p host:container` (**publish**) actually opens a host network interface port and forwards traffic in. Within a user-defined network, **all ports are reachable between containers without publishing anything** — if your web container needs to talk to your database on 5432, you never publish 5432 to the host at all; you just put both on the same user-defined network. Publishing the database port to the host anyway is a security mistake — it makes the database reachable from outside the machine entirely. You publish only when something *outside Docker* — a browser, a developer's local client, a load balancer — needs to reach the service.

**Volume ownership under non-root** is the classic advanced pitfall: Docker creates fresh named volumes root-owned by default. If your process (from Level 6's non-root hardening) tries writing to that mount point, it gets `Permission denied`. Two clean fixes: (1) **volume initialization from the image** — if the image already has the mount-point directory `chown`'d to your app user before the volume is first mounted there, Docker copies that ownership into the freshly created volume; (2) an **entrypoint script that chowns at startup**, running briefly as root then `exec`ing (never plain-calling) into the real process as the app user — this handles pre-existing volumes or restored backups that the image-init approach can't reach.

Pitfalls: writing important data with no volume attached and losing it on `rm` (always mount a volume at whatever path the datastore documents — Redis uses `/data`, Postgres `/var/lib/postgresql/data`, MySQL `/var/lib/mysql`); staying on the default bridge and being confused why DNS-by-name fails (`getaddrinfo ENOTFOUND`) — create and use a user-defined network; publishing every port "just to be safe," accidentally exposing a database to the whole host network; permission-denied writes from a non-root container onto a root-owned volume (fix via image-init chown or an entrypoint chown+exec); UID mismatches between host and container on bind-mounted dev directories (match UIDs explicitly, or run with `--user $(id -u):$(id -g)` in dev); connecting to a sibling container before its *process* — not just its container — is actually ready (DNS resolves the instant the container exists; readiness is a separate concern that healthchecks address in Level 8); and treating `docker volume rm` as anything less than permanent — back up first with a throwaway container that tars the volume's contents to a host file.

**Prove it:** Run two containers on a user-defined network so one resolves the other by name, attach a named volume to persist one service's data across a container recreate, and prove the data survived by destroying and re-running the container.

---

## Level 8 — [Advanced] Multi-Container Apps with Compose

**Capability:** Declare a complete multi-service stack in a Compose file; know precisely what `depends_on` does and doesn't guarantee (start order, not readiness) and why healthchecks matter; use `.env`/variable substitution to keep secrets out of the file itself; run the stack up and down with single commands.

**Cluster:** declaring a stack (`services`, `image`/`build`, `ports`, `volumes`, `networks`, `environment`, `depends_on`); what `depends_on` does/doesn't guarantee and why healthchecks matter; `compose up`/`down`, Compose's default network, service-name DNS; environment files and variable substitution; Compose as reproducible local dev.

### Teaching

Assembling a kitchen by reading a manual aloud one step at a time is what chaining `docker run` commands feels like for a real multi-service app — tedious and error-prone. Compose is the kitchen blueprint: one YAML document describing services, how they connect, where storage lives, and startup order — handed to anyone, run with one command, assembled identically every time.

**A Compose file is a schema, not a script.** It describes desired state — these services, this network, this volume — and `docker compose up` computes the delta from whatever already exists and applies only that. Running `up` twice is safe; it won't double-create anything. The top-level kinds are **services** (each maps to one or more containers — image or build context, env vars, ports, volumes, dependencies), **volumes** (named storage independent of any container), and **networks**.

**The default network and service-name DNS** are Compose's biggest ergonomic win over raw `docker run`: every project automatically gets one user-defined bridge network (`<project>_default`), and every service in the file joins it unless configured otherwise. A service named `db` is reachable at the hostname `db` from any sibling service — no IPs, no manual `docker network create`, no discovery service. This is the exact user-defined-bridge-DNS mechanism from Level 7, just automated.

**`depends_on` controls start order, not readiness** — this is the single most commonly misunderstood part of Compose. `depends_on: [db]` guarantees the `db` *process* has been launched before `app` starts. It guarantees nothing about whether the database has finished initializing its data directory, is accepting connections, or has loaded a schema. Many datastores take several seconds after process start before they're actually usable — an app connecting the instant it boots will fail. The correct fix is a **healthcheck**: a command Docker runs repeatedly inside a container to determine real readiness, combined with `depends_on: { db: { condition: service_healthy } }`, which makes Compose wait for genuine health, not just process existence. Three conditions exist: `service_started` (the default — just wait for start), `service_healthy` (wait for healthcheck pass), and `service_completed_successfully` (wait for a zero exit — useful for one-shot migration jobs).

**Named volumes** work identically to Level 7 but declared in the file: a top-level `volumes: { postgres_data: }` entry, mounted with `volumes: [postgres_data:/var/lib/postgresql/data]` under a service. Data in a named volume survives `docker compose down`; it's only destroyed by explicitly passing `--volumes` to `down`, or a direct `docker volume rm`.

**Secrets management**: never hardcode credentials in the Compose file. `${VAR}` substitution reads from an automatically-loaded `.env` file in the same directory (that file goes in `.gitignore`; commit a `.env.example` with placeholder values instead). Alternatively, `env_file:` points a service at one or more whole files of `KEY=VALUE` pairs — a blunter "load everything" approach versus substitution's per-variable control.

**Everyday commands**: `docker compose up` (creates+starts, follows logs), `up -d` (detached), `down` (stops+removes containers and the default network — **volumes survive**), `down --volumes` (also destroys named volumes — destructive, deliberate only), `logs -f [service]`, `ps`, `exec <service> sh`, `build` (rebuilds `build:` services), `pull` (refreshes `image:` services).

Pitfalls: trusting `depends_on` alone without a healthcheck (classic "connection refused" crash-loop on first boot — add the healthcheck and `condition: service_healthy`, and *also* write retry-with-backoff logic in the app itself, since healthchecks are a startup-ordering tool, not an ironclad guarantee against every transient blip); publishing the database port to the host unintentionally — remember `expose` (Compose-network-only reachability) vs `ports` (host-published, reachable by anyone who can reach the machine) are different keys with very different security implications, and if you must publish for a local GUI client, bind to `127.0.0.1` specifically; misunderstanding the three levels of teardown (`down` keeps volumes, `down --volumes` destroys them, `docker volume rm <name>` targets one specifically — be deliberate); leaving hot-reload bind mounts (`./src:/app/src`) in a Compose file used anywhere beyond local dev — use a `compose.override.yml` that Compose auto-merges, keeping the base file mount-free for CI/prod-like environments; not pinning image versions (`postgres:latest` breaking silently weeks later — pin `postgres:16-alpine`); secrets committed directly into the Compose file (always `${VAR}` + gitignored `.env`); and project-name collisions when two different directories share a name, causing resource clashes — set `COMPOSE_PROJECT_NAME` or `-p` explicitly.

**Prove it:** Write a Compose file for an app plus its datastore: define both services, wire them on the implicit network with healthcheck-gated startup, persist the datastore on a named volume, and bring the whole stack up and down with single commands.

---

## Level 9 — [Expert] Lifecycle, Signals, and PID 1

**Capability:** Understand the full container lifecycle and what each transition does at the OS level; know why a naive PID 1 process won't forward signals or reap zombies; ensure exec-form CMD/ENTRYPOINT, a working SIGTERM handler, and (where needed) a proper init process; use restart policies and healthchecks as first-class lifecycle inputs.

**Cluster:** the container lifecycle (created, running, paused, stopped, removed); PID 1 responsibilities and why a normal process as PID 1 doesn't reap zombies or forward signals by default; how `docker stop` sends SIGTERM then SIGKILL after a grace period; writing apps that handle SIGTERM for graceful shutdown; exec vs. shell form's effect on signal delivery; init processes/tini for signal forwarding and reaping; restart policies and healthchecks as lifecycle inputs.

### Teaching

A diner closing for the day flips the sign to "Closed" and locks the door — a reasonable staff finishes the plate already on the grill, hands it off, then leaves. Staff wearing noise-cancelling headphones who never saw the sign get the power cut after thirty seconds — every plate hits the floor. That's the entire difference between graceful and non-graceful container shutdown, and whether it happens depends entirely on two things: whether your app is (or is properly forwarded signals as) PID 1, and what form your `CMD`/`ENTRYPOINT` uses.

**Container lifecycle states**: **created** (layers assembled, writable layer added, network/mounts attached — no process running yet); **running** (the entrypoint process is alive — the only state doing actual work); **paused** (the kernel cgroup freezer suspends processes in memory without killing them — rare in practice, via `docker pause`); **stopped/exited** (entrypoint terminated; writable layer and metadata still exist — you can inspect logs, copy files out, even restart); **removed** (`docker rm` deletes the writable layer and metadata — irreversible). The transition you care about most is **running → stopped**, which is what `docker stop` triggers.

**What `docker stop` actually does**: sends **SIGTERM** to the process at PID 1 inside the container; waits up to a configurable grace period (default 10 seconds); if the process hasn't exited, sends **SIGKILL**, which the kernel delivers unconditionally — it cannot be caught, blocked, or ignored. SIGKILL is the floor-drop: everything in memory (in-flight requests, open transactions, partial writes) simply vanishes. Your job is to finish and `exit(0)` before SIGKILL lands.

**Why PID 1 is special**: inside a Linux process namespace, PID 1 gets unique kernel treatment. First, **signal defaults are suppressed** — the kernel does *not* deliver a signal's default action to PID 1 unless the process explicitly installed a handler for it. If your app doesn't trap SIGTERM and happens to be PID 1, the signal is silently dropped — the app keeps running, Docker's grace period expires, SIGKILL lands. Second, **zombie reaping**: when any process in the namespace exits, it becomes a zombie until its parent calls `wait()`. Normally `init` (PID 1) reaps orphaned zombies; if your app is PID 1 and never calls `wait()`, zombies accumulate and can eventually exhaust the process table. Most application runtimes (Node, Python web servers, JVMs) were never written to handle either PID 1 responsibility — which is fine, as long as you compensate.

**Exec form vs. shell form is the concrete mechanism** behind most silent graceful-shutdown failures. Shell form (`CMD node server.js`) becomes `/bin/sh -c "node server.js"` — the shell is PID 1, your app is a mere child. SIGTERM arrives at the shell; most shells don't forward it to children; your app never sees it; the grace period expires; SIGKILL kills the shell and everything under it, abruptly. Exec form (`CMD ["node", "server.js"]`) calls `execve` directly, no shell wrapper — your process *is* PID 1, receives SIGTERM directly, and (if you've registered a handler) can drain and exit cleanly. Rule to internalize: **exec form is the only correct choice for a production `CMD`/`ENTRYPOINT`.** If you need a startup wrapper script (setting env vars, running migrations before the server starts), the very last line must `exec` into your real app — `exec` replaces the shell process in place rather than spawning a child, so your app inherits PID 1. Skipping `exec` at the end silently reintroduces the same shell-trap.

**Writing the SIGTERM handler** is the application-side half. It must: stop accepting new work, finish in-flight work, release resources (DB connections, file locks), and exit with an appropriate code — plus a **safety-net timeout** that force-exits slightly before Docker's SIGKILL would land, as a circuit-breaker against any bug in the drain logic itself. In Node this is `server.close(callback)` (stops accepting new connections, fires the callback only once existing ones finish) inside a `process.on('SIGTERM', ...)` handler. In Go, `http.Server.Shutdown(ctx)` is purpose-built for exactly this. In Python, the `signal` module registers a handler that closes the server and calls `sys.exit(0)`.

**The init-process alternative: tini.** If patching application code isn't practical (third-party binaries, complex runtime signal semantics), run the app under a minimal init that registers signal handlers, forwards all signals to the child process group, reaps zombies, and exits with the child's exit code so container exit codes stay meaningful. Docker ships tini built-in — activate with `docker run --init` or `init: true` in Compose, with no installation needed. You can also install it directly in the image (`ENTRYPOINT ["/sbin/tini", "--"]` followed by `CMD [...]`) — useful in environments (like Kubernetes) where you can't easily set `--init`.

**Restart policies** govern what happens when the entrypoint process exits: `no` (default, never restart), `on-failure[:N]` (restart only on non-zero exit, optionally capped retries), `always` (restart unconditionally, even on clean exit — survives daemon restarts), `unless-stopped` (like `always` but respects an explicit manual stop). A restart policy is not a substitute for graceful shutdown — a crash-loop that drops data every SIGKILL cycle isn't resilience, it's repeated data loss with extra steps.

**Healthchecks as lifecycle inputs**: `HEALTHCHECK --interval= --timeout= --start-period= --retries= CMD [...]` defines a probe Docker runs periodically, producing a status (`starting`/`healthy`/`unhealthy`) that orchestrators use to route traffic and trigger restarts. `--start-period` is a grace window after container start during which failures don't count toward the retry limit — useful for slow-starting JVM apps. If a healthcheck goes unhealthy *during* a graceful shutdown drain (because you've already stopped accepting new connections), that's expected — the container should exit cleanly moments later.

**The stop grace period** is configurable at three levels of specificity — a Dockerfile's `STOPSIGNAL` (changes which signal is sent first — e.g. nginx prefers SIGQUIT), `docker run --stop-timeout`, or Compose's `stop_grace_period`. Set it longer than your worst-case in-flight work — the default 10 seconds is almost always too short for anything beyond the simplest stateless service; a batch worker processing 2-minute jobs legitimately needs a multi-minute grace period.

Pitfalls: shell-form CMD (signals die at the shell); a wrapper script that forgets the trailing `exec` (same shell-trap, just relocated); a grace period shorter than actual work duration (every graceful stop degrades into a SIGKILL, dropping work); a SIGTERM handler that calls `exit(0)` immediately without actually draining connections (in-flight requests see connection resets); zombie accumulation from a PID 1 that never `wait()`s on its spawned children (fix with tini); an async drain handler with a bug that never resolves — the safety-net timeout is what saves you here; `restart: always` on a batch worker that completes and exits cleanly with code 0 (it'll restart pointlessly — use `on-failure` for workers); and trusting `depends_on` for *teardown* order, not just startup — Compose sends SIGTERM to all services roughly simultaneously on `down`, so a service's drain logic must tolerate an already-gone downstream dependency.

**Prove it:** Make a container shut down gracefully: ensure the app is PID 1 (or run under an init), handle SIGTERM to drain and exit cleanly within the stop grace period, and demonstrate that an in-flight unit of work completes instead of being killed mid-flight.

---

## Level 10 — [Master] Registries and the Path to Orchestration

**Capability:** Understand registry push/pull mechanics and mutable-tag vs. immutable-digest semantics; build multi-architecture images; navigate private registry auth and image signing/provenance at a conceptual level; articulate precisely where single-host Docker ends and orchestration begins.

**Cluster:** how registries work (push/pull, repositories, tags, immutable digests, content-addressing); tagging strategy for traceable deploys; multi-architecture images and manifest lists; private registries and pull authentication; image provenance/signing concepts; the conceptual leap to orchestration (desired state, scheduling, replicas, rolling updates, service discovery, self-healing); where Compose ends and Kubernetes-style orchestration begins.

### Teaching

A registry works like a music label's master vault: a musician's studio recording (your `docker build`) is uploaded to a central vault (the registry), and every downstream consumer pulls from there. The vault stores content-addressed blobs by exact SHA-256 hash — it never silently swaps out "latest pop hit" underneath you. A **tag** is a post-it note stuck to a particular digest; post-its can be moved. A **digest** is the hash itself and cannot be reassigned.

Mechanically, a registry is content-addressable blob storage behind a REST API. `docker push` uploads two kinds of objects: **layer blobs** (each compressed filesystem layer, identified by the SHA-256 of its compressed content — shared and deduplicated across images that happen to share layers, which is why pulling a second image sharing a base with something you already have is fast) and **the image manifest** (a JSON document listing layer digests in order plus the image config — hashing this manifest produces the **image digest** you see as `sha256:a3c...`; change one byte anywhere, even a label, and the digest changes). A **tag** is an entry in the registry's tag index mapping a human name to a manifest digest — mutable, reassignable by anyone with push access. For multi-architecture support, an **image index (manifest list)** references one manifest per platform; a single tag resolves through the index to the correct architecture-specific manifest automatically.

**Tagging strategy**: semantic versions (`v2.1.0`) are conventionally immutable once pushed — safe to hardcode; rolling channels (`stable`, `edge`) are explicitly moving pointers; `latest` is the universally misused default that means only "whatever was pushed last without a tag," nothing about recency — treat it as development-only; build-metadata tags (`main-a3f5c12`, embedding a Git SHA or timestamp) give CI traceability. **The practical production rule: tag with a version or commit SHA for human traceability, and additionally record the digest at push time as the authoritative deployment reference** — `docker pull myrepo/myapp@sha256:...` bypasses the tag index entirely and either gets you exactly those bytes or fails outright; it can never silently hand you something else.

**Multi-architecture images**: built via `docker buildx` with a dedicated `docker-container`-driver builder (`docker buildx create --use`), then `docker buildx build --platform linux/amd64,linux/arm64 --push` produces per-platform manifests merged into one index. The default builder does not support this and will silently no-op or error — you need the dedicated builder context.

**Private registries and auth**: managed cloud options (ECR, Google Artifact Registry, ACR) delegate auth to the cloud IAM system, typically exchanging a short-lived token for `docker login` credentials; self-hosted `registry`/Distribution suits air-gapped environments; GHCR integrates with GitHub repo access controls. Credentials live in `~/.docker/config.json` or, preferably, a credential helper backed by the system keychain rather than plaintext.

**Signing and provenance** answer "was this image actually produced by my pipeline, untampered?" **Cosign/Sigstore** signs image digests (via a key or keyless OIDC-backed identity), storing the signature alongside the image in the registry, verifiable by admission controllers before a pod is allowed to start. **SLSA provenance attestations** attach supply-chain metadata (who built it, from what commit, on which system). Both ecosystems are actively maturing — verify current docs before adopting. Conceptually: **the digest proves what the bytes are; a signature proves who produced them.**

**The conceptual leap to orchestration** — the hospital analogy: a single nurse on a shift handles a patient (`docker run` on one host); a hospital guarantees coverage regardless of individual call-outs, routes overflow, and doesn't care *which* nurse fulfills the role, only that the desired staffing state holds. That's the shift from imperative single-host Docker to a **declarative, desired-state** orchestrator. Concretely: you don't say "start three copies on hosts A, B, C" — you say "there should always be three replicas," and the **scheduler** figures out placement, reacting to failures, restarting on healthy nodes. A **Service** abstraction gives you a stable virtual IP/DNS name that load-balances across however many replicas are currently healthy — the same service-name-DNS idea from Compose (Level 8), just spanning physical machines instead of one host's bridge network. **Rolling updates** start new replicas, wait for health (the exact healthcheck concept from Level 8/9, now called a liveness/readiness probe), then retire old ones — zero-downtime deploys fall out of the model rather than requiring heroics. **Self-healing**: if a node disappears, its workloads reschedule elsewhere automatically; a container that's running but unresponsive gets killed and replaced based on its liveness probe.

Every concept mastered across this whole ladder maps directly onto an orchestrator-level counterpart: images stay universal (same registry, stricter digest/signature enforcement); a **container** becomes a **Pod** (Kubernetes) — the actual scheduling unit, possibly multiple tightly-coupled containers sharing a network namespace; PID 1/signal handling (Level 9) is unchanged in mechanism, just triggered by rolling updates and node drains instead of manual `docker stop`, with `terminationGracePeriodSeconds` as the knob; user-defined bridge networking becomes a **ClusterIP Service** backed by iptables/eBPF; published ports become **NodePort/LoadBalancer Services** provisioning external IPs from the cloud automatically; **named volumes** become **PersistentVolumeClaims**, fulfillable by cloud disks or NFS and re-attachable to a replacement pod on a *different* node — something a local Docker volume fundamentally cannot do; **bind mounts** are replaced by **ConfigMap/Secret** volume mounts, since a pod could land on any node; a single Docker **HEALTHCHECK** splits into three distinct, independently-thresholded probes — **liveness** (restart if unhealthy), **readiness** (pull out of the load balancer until ready), and **startup** (delay liveness checking for slow starters); a Compose **service** becomes a **Deployment** (stateless) or **StatefulSet** (ordered, stable identity); `depends_on`+healthcheck becomes **init containers** (run-to-completion before the main container starts) plus readiness probes — Level 8's central lesson, "`depends_on` never means ready," matters *more* here, not less; and `docker-compose.yml` itself becomes Kubernetes manifests or Helm charts, applied declaratively via `kubectl apply` — same philosophy, larger vocabulary and scope.

**Where Compose ends and Kubernetes begins**: Compose is excellent for local development, single-host deploys you personally own, and CI integration-test scaffolding — it is not designed for multi-host scheduling, automatic rescheduling after node failure, fine-grained RBAC, metric-driven autoscaling, or platform-level canary/blue-green delivery. Kubernetes (and lighter alternatives like Docker Swarm or Nomad) picks up exactly there. Every concept in this ladder is a genuine prerequisite — Kubernetes assumes you already know what an image, a layer, a network, a volume, a healthcheck, and a graceful-shutdown signal actually are; it does not hide poor container behavior, it amplifies it across a fleet.

Pitfalls: relying on `latest` in production (mutable — two fleet nodes can silently run different images depending on cache timing; always tag with version/SHA and record the digest); pushing without recording the digest (recoverable via `docker inspect`, but an easy step to forget under pressure — let CI capture it automatically); attempting multi-arch builds with the default builder (silently produces nothing or errors — create a dedicated `docker-container`-driver builder first); baking credentials into an image (same permanent-layer problem from Levels 4 and 6 — the registry-level mitigation is a private registry plus registry-side scanning as a safety net, not a substitute for never doing it); ignoring scan results after push — vulnerabilities are discovered continuously, so integrate scanning as a blocking CI step and re-scan periodically even without code changes; treating a Compose file as a direct Kubernetes migration path — tools like Kompose give you a starting point, not a finished production config, since volume/network/probe semantics all need rethinking for the cluster context; forgetting that orchestrators amplify sloppy signal handling — a missed SIGTERM is mildly annoying on one host but means routine dropped requests on every rolling deploy across dozens of replicas; and conflating "Kubernetes has a large API surface" with "orchestration is inherently complicated" — the core desired-state/scheduler/service-discovery/rolling-update model is universal, and managed offerings (EKS, GKE, AKS) absorb most control-plane operational burden; choose the tool matching your organization's actual scale.

**Prove it:** Push a properly tagged image to a registry, reference it by immutable digest, and write a one-page architecture note mapping each single-host concept you've mastered (image, lifecycle, network, volume, healthcheck) to its orchestrator-level counterpart — and where the abstraction changes.

---

## Glossary

**ADD** — `COPY` plus auto-URL-fetch and auto-archive-extraction. Prefer `COPY`; reserve `ADD` for when you specifically need the extraction behavior.

**Alpine** — Minimal (~5MB) Linux distro on musl libc + busybox. Small and fast to pull; occasional glibc-compatibility surprises with native binaries.

**Attach** — `docker attach` connects your terminal to a running container's PID 1; unlike `exec`, Ctrl+C here can signal (and stop) the main process.

**Base image** — The image named in a Dockerfile's first `FROM`. `FROM scratch` is the special empty base.

**Bind mount** — A host filesystem path mounted directly into a container; changes are visible on both sides immediately. Couples the container to the host's directory layout.

**Bridge network** — Docker's default virtual network driver. The default bridge gives IP connectivity with no DNS; user-defined bridges add DNS-based service discovery.

**Build argument (ARG)** — A build-time-only variable via `--build-arg`; does not persist into the running container but does appear in build history, so never carries secrets.

**Build cache** — Docker's mechanism for reusing previously-built layers when instructions and their inputs are unchanged.

**Build context** — The full directory tree sent to the daemon before any Dockerfile instruction runs.

**Build target** — A named intermediate multi-stage build stop point, via `--target`.

**CMD** — Default command (or arguments, alongside `ENTRYPOINT`) for a container; only the last `CMD` in a file counts; fully replaceable at `docker run` time.

**Container** — A running or stopped instance of an image; an isolated process using namespaces + cgroups, not a VM.

**Container lifecycle** — created → running → paused → stopped (exited) → removed.

**Container registry** — see *Registry*.

**COPY** / **COPY --from** — Copies files from the build context (or a prior stage/external image via `--from`) into the image.

**Daemon** — `dockerd`, the background service managing images/containers/networks/volumes.

**Desired state** — The orchestration concept of declaring target configuration and letting a control loop reconcile reality toward it.

**Digest** — Immutable SHA-256 hash of an image manifest; pin to it for guaranteed reproducibility.

**Distroless** — Base images with only the language runtime, no shell/package manager — minimal attack surface, harder interactive debugging.

**docker-compose / Docker Compose** — Tool + YAML format for defining and running multi-container apps on a single host.

**Dockerfile** — The plain-text, layer-by-layer build recipe.

**ENTRYPOINT** — The fixed executable a container always runs; not overridable by `docker run` args (only by `--entrypoint`).

**ENV** — Bakes an environment variable into the image and its running containers; visible via `docker inspect` — never for secrets.

**Exec form** — JSON-array instruction syntax (`["node","server.js"]`); no shell wrapper, signals reach the process directly.

**EXPOSE** — Documentation-only; does not publish a port.

**FROM** — The first instruction, declaring the base image; multiple `FROM`s create multi-stage builds.

**Graceful shutdown** — Catching SIGTERM, finishing in-flight work, exiting cleanly before SIGKILL.

**Healthcheck** — A periodic probe command determining container health; gates Compose's `service_healthy` dependency condition and orchestrator liveness/readiness.

**Host network** — `--network host`; container shares the host's network namespace directly, no NAT, no isolation.

**Image** — Read-only layered filesystem snapshot + metadata; the template containers are created from.

**Image scanning / Vulnerability scan** — Cross-referencing an image's packages against CVE databases (Trivy, Grype, Snyk, Docker Scout).

**Image signing** — Cryptographic signing of a manifest for provenance verification (Docker Content Trust/Notary; Sigstore/Cosign).

**Init process** — A minimal PID 1 that forwards signals and reaps zombies (tini is the canonical example).

**Kubernetes** — The dominant open-source container orchestration platform; desired-state reconciliation across a cluster.

**Layer** — A single read-only filesystem diff from one Dockerfile instruction; content-addressed, shared across images with a common ancestry.

**Manifest list / Multi-architecture image** — A tag mapping to multiple platform-specific manifests, so one reference works across CPU architectures.

**Multi-stage build** — A Dockerfile with multiple `FROM`s separating build-time tooling from the shipped runtime.

**Named volume** — Docker-managed persistent storage referenced by name, independent of any container's lifecycle.

**Non-root user** — A container process running as a UID other than 0, limiting damage from an escape.

**Orchestration / OCI** — Automated fleet-scale container lifecycle management; OCI is the standards body defining the Image and Runtime specs for interoperability.

**PID 1** — The first process in a namespace; receives unhandled-by-default signals and is responsible for zombie reaping.

**Port publishing** — `-p host:container`, mapping a host port to a container port; distinct from (and required alongside) `EXPOSE`.

**Pull / Push** — Downloading from / uploading to a registry.

**Registry / Repository** — A server storing and distributing images (Docker Hub, GHCR, ECR, self-hosted); a repository is a named collection of tagged images within it.

**Restart policy** — `no` / `always` / `on-failure[:N]` / `unless-stopped`, governing automatic restart on exit.

**Rolling update** — Incrementally replacing replicas to maintain availability during an update.

**RUN** — Executes a build-time command, committing the result as a layer.

**Secret leakage** — Sensitive data persisting in an image layer even after a later layer "deletes" it; mitigated with BuildKit `--secret` mounts.

**Service** (Compose/Swarm) — A named application component definition; at runtime, one or more containers fulfilling it.

**Service discovery** — Resolving sibling containers by name via Docker's embedded DNS on a user-defined network.

**Shell form** — String instruction syntax run via `/bin/sh -c`; convenient for `RUN`, dangerous for `CMD`/`ENTRYPOINT` due to signal handling.

**SIGKILL** — Uncatchable signal 9; immediate, unconditional termination.

**SIGTERM** — Signal 15; the default polite "please exit" signal Docker sends first, with a grace period before SIGKILL.

**Slim image** — An official-image variant stripping docs/caches while keeping glibc and a shell; a middle ground between full and distroless.

**Tag** — A mutable, human-readable pointer to a specific image manifest.

**Tini** — The canonical minimal init process for correct signal forwarding and zombie reaping in containers.

**tmpfs** — A RAM-backed mount; never touches disk, gone when the container stops.

**Union filesystem** — The layered storage driver (OverlayFS) merging read-only layers plus one writable layer into a single coherent view via copy-on-write.

**USER** — Sets the user for subsequent instructions and the runtime process; best practice pairs it with a dedicated non-root account.

**User-defined network** — An explicitly created Docker network providing embedded DNS-based service discovery by name.

**Volume** — Docker's general persistent-storage abstraction, encompassing named volumes and (loosely) bind mounts.

**Writable layer** — The thin, ephemeral read-write layer added atop an image's read-only layers when a container is created; discarded on `docker rm`.

**Zombie reaping** — Cleanup of exited-but-uncollected child processes; PID 1's job, handled automatically by a proper init like tini.

*Verify all version-specific limits, defaults, and exact CLI flags against current official Docker documentation — behaviors evolve between releases.*
