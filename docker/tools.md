---
title: "Docker — Containers: Tools"
tags: [docker, containers, devops, study-guide, tools]
---

# Docker — Containers: Tools

> The staff engineer's instrument panel for images, containers, and the runtime — what each tool actually tells you, and what it quietly cannot.

Most Docker tutorials teach `run`, `build`, `ps`, `logs` and stop. That is the cockpit's ignition switch, not its instrument panel. The difference between someone who "uses Docker" and someone who diagnoses a container that dies three seconds after start is which readouts they trust, in what order they consult them, and what they set up *before* the incident. This doc is the panel. It assumes you already have the [concepts ladder](./concepts.md) — images vs. containers, layers and the cache, the build context, PID 1, digests — under your belt, and shows how a staff engineer reaches for instruments.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `docker ps` / `ps -a` | What is running, what exited, and *how* it exited (status + exit code)? | First glance, always. The `-a` flag reveals the corpses `ps` hides. |
| `docker logs` | What did the process itself say on its way up or down? | Container exited or misbehaving; you want the app's own voice. |
| `docker inspect` | What is the container's *actual* resolved config — mounts, env, network, entrypoint, restart policy, exit code? | When behavior contradicts what you think you configured. |
| `docker stats` | What is it consuming right now — CPU, memory, memory limit, I/O? | Suspected resource exhaustion, OOM kills, throttling. |
| `docker exec` | What does the world look like from *inside* the running container? | The container is up but "wrong"; you need to poke its filesystem/network live. |
| `docker build` (with `--progress=plain`) | Which layers rebuilt, which hit cache, and where the build actually failed? | Slow builds, cache misses, build-time errors. |
| `docker history` | How did this image get so big, and what is in each layer? | Image bloat, "where did that file come from," secret-in-layer hunts. |
| `docker image ls` / `system df` | What is eating disk, and how much is reclaimable? | Disk-full failures, "no space left on device." |
| `docker events` | What did the daemon *do* to my container, and when? | Mysterious restarts, kills, OOM events, health transitions. |
| `docker diff` | What files changed in the writable layer since the image? | "It works until it doesn't" — runtime writes you didn't expect. |
| `docker network inspect` | Who is on this network, what are their IPs, and does DNS resolve? | Container-to-container connectivity failures. |
| `docker compose logs` / `ps` | Interleaved cross-service view of a whole stack's health and chatter | Multi-service debugging where the fault crosses container boundaries. |

---

## Core tools, deeply

### `docker ps -a` — the mortuary, not just the ward

**What it is:** a listing of containers and their state. The tutorial uses it to confirm something is running. The staff move is the `-a`: the containers that matter during an incident are usually the ones that already died, and plain `ps` deliberately hides them.

**How a staff engineer uses it:** you read the STATUS column as a *diagnosis*, not a label. `Exited (0)` means the process finished cleanly — often a sign your `CMD` ran to completion when you expected a long-lived server (a foreground/background mistake). `Exited (137)` is the fingerprint of a SIGKILL — 128 + 9 — which usually means an OOM kill or a `docker stop` that blew through the grace period because the app ignored SIGTERM (see [L09](./lessons/L09-lifecycle-signals-pid1.md)). `Exited (1)` is a generic app-level failure; go read the logs. `Restarting` in a loop means a restart policy is dutifully resurrecting something that crashes on boot — a crash-loop.

**Power move:** treat the exit code as a decoder ring. `137` → killed (OOM or forced stop); `143` → clean SIGTERM (128 + 15); `139` → segfault (128 + 11); `126`/`127` → the entrypoint wasn't executable or wasn't found. You can often skip straight to the right instrument based on that number alone.

**Blind spot:** it tells you *that* a container exited and its code, but not *why* the process chose that code. A `137` doesn't distinguish an OOM kill from an operator-forced kill — that distinction lives in `docker events` and `inspect`, not here.

### `docker logs` — the app's own account

**What it is:** whatever the container's PID 1 wrote to stdout/stderr, which is where Docker's logging captures output. Tutorials tail it. Staff engineers know its sharp edges.

**How a staff engineer uses it:** follow live with `-f`, but pair it with `--timestamps` so you can correlate a log line against a `docker events` entry or an external alert to the second — otherwise you are guessing at ordering. Use `--tail` to grab only the last N lines from a chatty long-running service instead of drowning in history. The crucial mental model: `logs` only shows what the process wrote to stdout/stderr. If your app logs to a *file inside the container*, `docker logs` shows nothing and you will falsely conclude the app is silent — that is a configuration smell, not a Docker bug.

**Power move:** when a container dies instantly and there's "nothing in the logs," the output was often buffered and lost on a hard exit. Set your runtime to unbuffered/line-buffered output (for example, Python's unbuffered mode) so the last words before death actually reach the log. The dying breath is usually the whole diagnosis.

**Blind spot:** it cannot show you output the process never flushed, output written to a file, or anything the *daemon* did (kills, OOM, health-state changes). For those, you need `events`.

### `docker inspect` — ground truth for configuration

**What it is:** the full resolved JSON for a container or image — the actual mounts, environment, network attachments, entrypoint/cmd, restart policy, health status, and the exit reason including whether it was OOM-killed.

**How a staff engineer uses it:** this is the tool for "but I configured it that way." Your mental model of the container and its real config diverge constantly — a stale env var, a bind mount pointing at the wrong host path, an entrypoint from the base image overriding your `CMD`. `inspect` is the arbiter. Rather than scrolling a wall of JSON, use the `--format` flag with a Go-template expression to pull exactly the field you want (the OOM-killed boolean, the mount list, the resolved env). Learn to extract the state subtree first — it carries the exit code, the OOM flag, and the finished-at timestamp in one place.

**Power move:** on a container that keeps getting killed, `inspect` the state and read the OOM-killed flag directly. If it's true, you have your answer in one command and can stop hunting through logs — the kernel killed it for exceeding its memory limit, and your fix is a limit change or a leak hunt, not an app-logic bug.

**Blind spot:** `inspect` is a *snapshot of declared and current state*, not a time series. It tells you the memory limit and whether the last death was an OOM, but not the memory *trajectory* that got you there. For the climb toward the ceiling you need `stats`.

### `docker stats` — the live resource gauge

**What it is:** a streaming, top-like view of per-container CPU, memory (used vs. limit), network, and block I/O.

**How a staff engineer uses it:** you watch the memory column *relative to the limit column*, not in absolute terms. A container sitting at 480MB is meaningless until you see the limit is 512MB — now you know an OOM kill is minutes away. For CPU, sustained pegging near the container's allotment means throttling, which manifests to users as latency, not errors, so it's easy to misattribute. Run it during a load test, not just during an incident, so you know the normal shape.

**Power move:** leave `stats` streaming in a side terminal while you reproduce a suspected memory leak. Watching the number climb monotonically and never recede — versus sawtoothing as GC runs — is the difference between "a leak" and "normal churn," and you see it in real time instead of inferring it from a corpse.

**Blind spot:** it's *current* only and disappears when the container dies. It cannot reconstruct the resource curve of a container that already OOM'd — for retrospective analysis you need real metrics instrumentation you set up ahead of time (see "Setup that pays rent").

### `docker exec` — boarding the moving ship

**What it is:** run a new process inside an already-running container, most usefully an interactive shell.

**How a staff engineer uses it:** this is your teleporter into the container's actual runtime reality — its filesystem as merged by the union mount, its network namespace, its environment. You use it to answer questions the outside can't: is the config file actually where the app expects it? Can this container resolve and reach its database by service name? What are the real file permissions on that mounted volume (the classic non-root ownership trap from [L07](./lessons/L07-volumes-and-networking.md))? You test DNS and connectivity *from inside the namespace*, because a name that resolves on your host means nothing about what resolves in the container's network.

**Power move:** when a minimal or distroless image has no shell to exec into (a deliberate security choice from [L06](./lessons/L06-image-size-and-security.md)), you're not stuck — you can attach debugging tooling into the running container's namespaces via the ephemeral-debug-container capability rather than rebuilding the image with a shell baked in. Reach for that instead of polluting a hardened production image.

**Blind spot:** `exec` shows you the container *now*, after it started successfully. It's useless for a container that crashes before it's up — there's nothing to board. For crash-on-boot, you override the entrypoint to drop into a shell *instead of* the failing command, then investigate from the inside before the crash ever happens.

### `docker build` / buildx — the assembly line, made visible

**What it is:** the image builder. Modern builds run through BuildKit, whose default output is condensed. The staff move is making it verbose.

**How a staff engineer uses it:** when a build is mysteriously slow or a cache layer you expected to hit keeps rebuilding, switch to plain progress output (`--progress=plain`) to see the full log of every step and *whether each was pulled from cache*. This is how you confirm the [L03](./lessons/L03-layers-and-caching.md) ordering discipline actually worked — that a source-only edit reused the dependency-install layer instead of busting it. When you need to prove a build failure isn't a stale cache artifact, force a clean build with `--no-cache`. When you want a test or debug image out of a multi-stage file, build a named stage with `--target` (from [L05](./lessons/L05-multi-stage-builds.md)).

**Power move:** read the "CACHED" markers in plain output as a diagnostic of your Dockerfile's *structure*. If a layer you never touched is rebuilding, some earlier instruction is silently invalidating it — usually a `COPY` that's pulling in a file that changes every build (a timestamp, a lockfile churn, a `.git` ref). The cache boundary tells you exactly where to look.

**Blind spot:** the build log tells you what *built*, not what's *in* the final image or how big each contribution is. For that you switch tools to `history`.

### `docker history` — the image's autobiography

**What it is:** a layer-by-layer breakdown of an image showing the instruction that created each layer and its size contribution.

**How a staff engineer uses it:** this is the image-bloat and secret-leak instrument. When an image is 900MB and should be 90, `history` (with the no-truncate flag so long commands are fully visible) shows you which layer added the weight — a forgotten build cache, a package manager's index left uncleaned, a `COPY` of the whole context. It's also how you confirm the [L06](./lessons/L06-image-size-and-security.md) lesson that a secret deleted in a later layer *still lives* in the earlier layer where it was added — `history` reveals the layer that introduced it, because deleting a file in a subsequent layer doesn't remove it from the layer that added it.

**Power move:** pair `history` with a layer-exploration tool to actually open the fat layer and see its contents. The size number tells you *which* layer; opening it tells you *what*, which is the difference between "the image is big" and "we're shipping 400MB of apt cache."

**Blind spot:** it describes the image at rest. It says nothing about runtime behavior, and for intermediate multi-stage layers that were left behind, it only shows what made it into the final image — the stages you discarded are invisible here by design.

### `docker events` — the daemon's flight recorder

**What it is:** a real-time stream of everything the daemon does — container create/start/die/kill/oom, health status transitions, network connects, image pulls.

**How a staff engineer uses it:** this is the tool that answers "*who* killed my container." When a container vanishes and the logs are ambiguous, `events` distinguishes an OOM event from an operator stop from a failed healthcheck triggering a restart — each is a distinct event type with a timestamp. During a flapping-restart incident, streaming `events` shows you the exact die→start→die cadence and whether a health transition is the trigger.

**Power move:** start streaming `events` *before* you reproduce an intermittent kill, filtering to the container or event types you care about. Because it's timestamped and live, you catch the causal event the instant it happens instead of reconstructing it from corpses — this is how you catch an OOM that only fires under a specific traffic pattern.

**Blind spot:** it reports daemon-level actions, not application internals. It'll tell you the container was OOM-killed but not which allocation pushed it over — that's an app-profiling question, not a Docker one.

---

## Choosing under pressure

The instrument you reach for *first* depends on the shape of the failure. The common situations:

**"The container won't stay up (crash loop)."** Start at `docker ps -a` and read the exit code — it often names the cause outright (`137` OOM/kill, `127` bad entrypoint, `1` app error). Then `docker logs` for the app's dying words (make sure output is unbuffered or you'll see nothing). If the logs are empty and the exit is `137`, jump to `docker inspect` for the OOM flag and `docker stats`/`events` to confirm memory. Do *not* start by editing the Dockerfile — diagnose before you change.

**"It's up but broken (wrong behavior, can't reach a dependency)."** Board it with `docker exec` and investigate from inside the actual namespace: check config file locations, env vars, and — critically — test DNS and connectivity to the dependency *from within the container*, because host-side resolution proves nothing about the container's network view. If connectivity fails, `docker network inspect` to confirm both containers share a user-defined network with working name resolution ([L07](./lessons/L07-volumes-and-networking.md)).

**"The build is slow or failing."** Go straight to `--progress=plain` build output and read the CACHED markers. A rebuild of an untouched layer means an upstream instruction is invalidating the cache — usually a `COPY` catching a churning file, fixable with `.dockerignore` and instruction reordering ([L03](./lessons/L03-layers-and-caching.md), [L04](./lessons/L04-build-context-and-dockerignore.md)). For a hard build error, confirm it's real with `--no-cache` before spending time on it.

**"A whole multi-service stack is misbehaving."** Use `docker compose logs` for the *interleaved* cross-service view — the fault usually lives in the seam between services (a dependency that started before it was ready, because `depends_on` gates start order, not readiness — [L08](./lessons/L08-docker-compose.md)). `docker compose ps` shows you which service is unhealthy or restarting so you know which single-container instrument to aim next.

---

## Setup that pays rent

The staff move is that the incident is *not* the time to add observability. You instrument before you need it, because the tools above have a shared blind spot: most of them only show you the *present*, and a dead container has no present. What you configure ahead of time:

- **Healthchecks on every long-lived service.** A healthcheck turns "the container is running" (a lie — the process is up but the app is wedged) into "the container is healthy" (the truth). It also feeds restart policies and Compose's readiness gating. Without it, `docker ps` reports a hung app as perfectly fine. Define one that actually exercises the app's readiness path, not a trivially-always-passing check.

- **Unbuffered, structured stdout/stderr logging — never log to a file inside the container.** The entire `docker logs` pipeline depends on the app writing to stdout/stderr, and the *last line before a crash* is usually the diagnosis. Configure unbuffered output so that dying breath actually flushes, and log structured (JSON) lines so they're greppable and correlatable by timestamp. A container that logs to an internal file is a container you've blinded yourself to.

- **Explicit memory (and CPU) limits, plus real metrics collection.** Set limits so the failure mode is a *clean, attributable* OOM kill the kernel records — an unlimited container that eats the host takes everything down with it and leaves you nothing to inspect. Then wire real metrics (a monitoring agent scraping container stats over time) because `docker stats` evaporates when the container dies; only pre-existing time-series data lets you see the memory curve that led to a 3am OOM.

- **Pinned base images by digest, and a vulnerability scan in CI.** Pinning by immutable digest (not a mutable tag) means "it worked yesterday" is reproducible today — you've removed an entire class of "nothing changed but it broke" mysteries where a `latest` tag silently moved underneath you ([L06](./lessons/L06-image-size-and-security.md), [L10](./lessons/L10-registries-and-orchestration.md)). Running a scanner (`docker scout`, `trivy`, or `grype` — check current docs for exact invocation) in the pipeline means you triage CVEs on your schedule, not during a breach.

- **A `.dockerignore` from day one.** It's cheap insurance against two expensive failures: a bloated build context that slows every build, and a secret (`.env`, a key file) accidentally tarred up and baked into an image where it persists in a layer forever ([L04](./lessons/L04-build-context-and-dockerignore.md)).

Configure these while the system is calm. Every one of them converts a future 3am guessing game into a single readout you can trust.

---

## See also

- [Debugging at staff level](./debug.md) — how to drive these instruments during an actual incident.
- [Concepts ladder](./concepts.md) — the mental models these tools observe.
- [Kubernetes](../kubernetes/_index.md) — where these single-host instruments get orchestrator-level counterparts.
- [Debugging](../debugging/_index.md) — the general discipline underneath the domain-specific moves here.
- [SRE & reliability engineering](../sre-reliability-engineering/_index.md) — healthchecks, limits, and metrics as a reliability practice.
