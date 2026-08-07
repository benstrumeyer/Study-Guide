---
title: "Docker — Containers: Debugging at Staff Level"
tags: [docker, containers, devops, study-guide, debugging]
---

# Docker — Containers: Debugging at Staff Level

> The playbook for when a container won't start, won't stay up, or works on your laptop and nowhere else — how to fail-mode-triage, bisect, corner the classics, and know when to stop root-causing and stabilize.

Containers fail in a small number of characteristic ways, and once you can name the family a failure belongs to, you've already halved the search space. This doc is the field manual: the taxonomy, the first-fifteen-minutes sequence, the bisection moves that are specific to how *containers* are built and run, and the judgment call of when to mitigate instead of investigate. It leans on the [tools](./tools.md) for the *how* and the [concepts ladder](./concepts.md) for the *why*.

---

## How this layer fails

Docker failures cluster into families. Recognizing the family is most of the diagnosis:

- **Build-time failures.** The image never assembles. Sub-families: a cache-invalidation surprise (a layer rebuilds and re-runs a step that now fails against a moved upstream); a build-context problem (a `COPY` can't find a file because paths resolve relative to the context root, not your shell, or the file was excluded by `.dockerignore`); a network-dependent `RUN` (an `apt`/`npm` step that fails because a package index moved); or a multi-stage `COPY --from` referencing an artifact the earlier stage didn't actually produce.

- **Start-time crashes.** The image is fine but the container dies immediately. Exit `127` (entrypoint not found — often a shell-form/exec-form path issue or a missing binary in a minimal base), `126` (found but not executable), or `1` (the app itself errored on boot — a missing env var, an unreachable dependency at startup). The tell is a container that appears in `docker ps -a` but never in `docker ps`.

- **Runtime kills.** The container ran, then the daemon or kernel ended it. Exit `137` is the signature — a SIGKILL, almost always an OOM kill (exceeded its memory limit) or a `docker stop` that overran the grace period because the app ignored SIGTERM. Exit `143` is a *clean* SIGTERM shutdown. This family is the [L09](./lessons/L09-lifecycle-signals-pid1.md) territory: PID 1, signals, and graceful shutdown.

- **The container lies about being healthy.** The process is up (so `docker ps` says "running") but the app is wedged, deadlocked, or not accepting connections. Without a healthcheck, Docker cannot tell the difference and neither can you at a glance.

- **Persistence and permission faults.** Data that should survive a recreate vanishes (it was in the ephemeral writable layer, not a volume), or the process can't write to a mounted volume because the directory is root-owned and the app runs as non-root — the [L07](./lessons/L07-volumes-and-networking.md) ownership trap.

- **Networking faults.** Container A can't reach container B by name (they're on the default bridge with no DNS, not a user-defined network), or a port "isn't exposed" (someone used `EXPOSE`, which is documentation, and forgot `-p` to actually publish). Or the app binds to `127.0.0.1` inside the container, making it unreachable from outside no matter how you publish the port.

- **Environment-divergence failures — "works on my machine."** The image runs on your laptop and fails in CI or prod: a different host CPU architecture (an arm64 image on an amd64 host or vice versa), a `latest` tag that moved, a missing env var that happened to exist in your shell, or a file that existed locally but was `.dockerignore`d out of the image.

---

## The triage sequence

The first fifteen minutes have an order, and the order exists because each step either resolves the incident cheaply or *tells you which instrument to reach for next*. Do them in sequence; jumping ahead wastes the cheap signal.

**1. `docker ps -a` and read the exit code — first, always.** This is the cheapest, highest-information move. The status column frequently names the whole problem: `137` sends you toward memory/kills, `127` toward a broken entrypoint, `1` toward app logs, `Exited (0)` toward "your CMD ran to completion when you expected a server," `Restarting` toward a crash loop. You look here first because the exit code routes everything after it.

**2. `docker logs` for the process's own account.** With the exit code as context, read what the app said. A `1` with a stack trace ending in "connection refused to db" is solved. The caveat that saves you: if the logs are empty, that's *data* — either the output was buffered and lost on a hard exit (fix the buffering and re-run), or the daemon killed the process before it logged anything (a kill, not an app error — go to step 4).

**3. `docker inspect` when config reality is in question.** If the logs suggest a misconfiguration — wrong env, wrong mount, an entrypoint you didn't set — stop guessing and read ground truth. The state subtree carries the exit code, the OOM-killed boolean, and the finish timestamp in one place. An OOM flag of true ends the investigation here: it's a limit problem, not a logic bug.

**4. `docker events` / `docker stats` when the kill is unexplained.** If steps 1–3 say "killed" but not "why," `events` names the actor (kernel OOM vs. operator stop vs. failed-health restart) with a timestamp, and `stats` (or your pre-existing metrics) shows the resource curve. This is where "it just dies" becomes "it OOMs 40 seconds into a traffic spike."

**5. `docker exec` in — only once you know it stays up long enough to board.** For "up but wrong" failures, board the running container and investigate from *inside its namespace*: config file locations, real volume permissions, and DNS/connectivity to dependencies tested from within the container. For crash-on-boot you can't exec (nothing to board) — instead override the entrypoint to launch a shell *instead of* the failing command, then inspect the environment the app would have seen.

The logic of the order: cheap-and-broad before expensive-and-narrow. The exit code is one glance and routes everything; logs are the app's confession; inspect is ground truth; events/stats explain kills; exec is the deepest and most expensive, so it's last.

---

## Localizing the fault

The core question in any bisection is "how do I cut the search space in half?" Containers give you unusually clean cut-planes because the build is layered and the runtime is composable.

- **Bisect the Dockerfile with `--target` and stage boundaries.** A multi-stage build hands you natural cut points. When something's wrong with the produced image, build and run an *earlier* stage with `--target` and check whether the fault is already present. Present in the builder stage but not before it? The problem is in the build steps. Absent until the final stage? It's the `COPY --from` or the runtime base. You've halved the Dockerfile with one flag.

- **Bisect the layers with `docker history`.** For "why is this image huge" or "where did this file come from," `history` maps size and provenance to specific layers. The fat layer or the layer that introduced a stray file *is* your search target — you don't grep the whole image, you open the one layer `history` fingered.

- **Bisect build vs. runtime.** A huge amount of confusion dissolves once you decide whether the fault is at build-time or run-time. If the *image builds clean* but the container misbehaves, stop reading the Dockerfile — the problem is runtime config, env, mounts, or networking. If the build *fails*, runtime config is irrelevant. The [L02](./lessons/L02-first-dockerfile.md) build-time-vs-run-time distinction is a bisection tool, not just a concept.

- **Bisect the cache.** When a build behaves differently than expected, `--no-cache` is a bisection instrument: if a clean build succeeds where a cached one failed, the fault is a *stale cache artifact*, not your current Dockerfile. If both fail identically, the cache is innocent and the problem is real.

- **Bisect the network by namespace.** For connectivity failures, the cut-plane is "does it work from inside the container's namespace vs. from the host?" Test resolution and reachability with `exec` *inside* the container. Works from host but not container → a container-network problem (wrong network, no DNS). Fails from both → the dependency itself is down. Never diagnose container networking from the host shell; you're testing the wrong namespace.

- **Bisect the environment by shrinking the delta.** For "works here, not there," enumerate what differs — CPU architecture, base image digest, env vars, published ports, mounted paths — and eliminate one difference at a time until the behavior flips. The flip identifies the culprit.

---

## The hard bugs

The classics — the ones that eat afternoons — and how a staff engineer corners each.

**The instant-death container with empty logs.** It's in `ps -a` as exited, `logs` shows nothing, and you're blind. The trap is concluding "the app is silent." Usually the output was buffered and evaporated on the hard exit, *or* the entrypoint failed before the app ever ran. Corner it two ways: force unbuffered output and re-run so the dying breath flushes; and if that's still empty, override the entrypoint with a shell and run the app's start command *manually* from inside — now you see the error the container swallowed, live, before it kills the process.

**The SIGTERM-ignoring zombie (the ungraceful shutdown).** `docker stop` seems to "hang" for the full grace period, then the container dies with `137` and in-flight work is lost. The root cause is [L09](./lessons/L09-lifecycle-signals-pid1.md): the app is running as a child of a shell (shell-form `CMD`) that doesn't forward SIGTERM, or the app is PID 1 but doesn't handle SIGTERM. Corner it by confirming the process tree inside the container — is your app *actually* PID 1, or is a shell? Switch to exec-form `CMD` so signals reach the process directly, add explicit SIGTERM handling to drain and exit, and use an init (`--init`/tini) if you also need zombie reaping. The tell is that stop always takes exactly the grace period — a process that *handled* SIGTERM would exit sooner.

**The intermittent OOM under load.** Runs fine for hours, then dies `137` during a traffic spike, and by the time you look there's nothing to see because `stats` died with the container. This is a heisenbug of the worst kind — the evidence self-destructs. Corner it with *pre-positioned* observability: stream `docker events` filtered to the container before reproducing, so you catch the OOM event the instant it fires; and rely on pre-existing time-series metrics (not `stats`, which is gone) to see the memory climb. Confirm via the OOM-killed flag in `inspect`. The fix is a limit adjustment or a genuine leak hunt inside the app — but first you must *catch* it, which means the instrumentation had to exist before the incident.

**The vanishing data / permission-denied volume.** Data disappears on recreate, or the app can't write to its mount. Two distinct root causes that look similar. Vanishing data means it was written to the ephemeral writable layer, not a volume — corner it by confirming the write path is actually inside a named volume or bind mount, not just any directory. Permission-denied means the [L07](./lessons/L07-volumes-and-networking.md) non-root trap: the volume directory is root-owned and your non-root `USER` can't write. Corner it by `exec`-ing in and checking the actual ownership and permissions of the mount point against the UID the process runs as; the fix is a `chown` in the entrypoint or aligning the UID.

**The cache-poisoned build ("it built last week").** A build that used to work now produces a broken image, or two developers get different images from the same Dockerfile. The culprit is usually a mutable input the cache trusted — a `latest` base tag that moved, or a `RUN apt-get`/`npm install` whose upstream changed while the layer stayed "cached." Corner it with `--no-cache` to prove the cache is the variable, then eliminate the mutability: pin the base image by digest and pin dependency versions so the build is reproducible across time and machines ([L06](./lessons/L06-image-size-and-security.md)). The signature is non-determinism — same source, different image — which always points at an unpinned input.

---

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"`docker logs` is empty, so the app never started."** Frequently false. The app may have started, logged to a file inside the container (invisible to `docker logs`), or died with buffered output unflushed. Empty logs are a clue about *plumbing*, not proof of *no execution*.

- **"`EXPOSE` is there, so the port is published."** No. `EXPOSE` is documentation only; publishing requires `-p host:container` at run time ([L07](./lessons/L07-volumes-and-networking.md)). People stare at the Dockerfile when the fix is a run flag.

- **"It resolves on my host, so container networking is fine."** The host and the container are in different network namespaces. Host-side DNS and reachability say nothing about what the container sees. Always test from inside the container.

- **"Exit `137`, so the app crashed."** `137` is a *kill from outside*, not an app crash — the process was terminated by SIGKILL, overwhelmingly an OOM kill or a forced stop. Chasing app logic for a `137` wastes hours; the answer is in `inspect`'s OOM flag and `events`.

- **"The container says `running`, so the app is healthy."** `running` means the process exists, not that the app works. A wedged, deadlocked, or not-yet-ready app reports `running` right up until users complain. Only a real healthcheck closes this gap.

- **"The image is huge because the app is big."** Usually it's an uncleaned package cache, a leaked build context, or dev dependencies that a multi-stage build should have left behind — `history` almost always fingers infrastructure bloat, not application code ([L05](./lessons/L05-multi-stage-builds.md), [L06](./lessons/L06-image-size-and-security.md)).

- **"It's slow to build because the build is complex."** Often it's a busted cache: a `COPY` catching a churning file invalidates every layer after it, forcing a full rebuild each time. The fix is instruction ordering and `.dockerignore`, not a faster machine ([L03](./lessons/L03-layers-and-caching.md)).

---

## When to stop debugging

Root-causing and stabilizing are different jobs, and a staff engineer knows which one the moment demands. The rule of thumb: **if users are being harmed right now and you have a known-good previous state, you stabilize first and investigate second.** Curiosity is not an incident strategy.

Concretely, stop root-causing and mitigate when:

- **A known-good image exists and the current one is broken.** Roll back to the previous *digest* (not `latest`, which may have moved — this is exactly why [L10](./lessons/L10-registries-and-orchestration.md) argues for pinning production by immutable digest). A digest rollback is deterministic and fast; a live root-cause is neither.

- **The failure is a resource kill you can bound.** If it's an OOM crash loop, raising the memory limit or scaling out *stops the bleeding* while you hunt the leak on your own schedule. You don't need the root cause to stop the pager.

- **A restart policy or healthcheck can hold the line.** A well-configured restart policy plus a real healthcheck can keep a flapping service serving while you diagnose — provided the restarts aren't themselves harmful (a crash loop that corrupts data must be *stopped*, not restarted).

**Preserving evidence while you stabilize** is the part amateurs skip and then regret. Before you `rm` the broken container or roll it away:

- Capture `docker logs` to a file — the writable layer and its logs may be gone after removal.
- Capture `docker inspect` output — it holds the exit code, OOM flag, and resolved config that explain the death, and it's gone once the container is.
- Note the exact broken image *digest* so you can reproduce and investigate it in a non-production environment later.
- If the writable layer's state matters, `docker diff` (or copy files out) before removal — otherwise the runtime changes evaporate.

Then roll back, confirm the mitigation held, and do the root-cause on a copy, on your own time, with the pressure off. The discipline is: *mitigate the harm, preserve the evidence, investigate the corpse in the morgue — not on the operating table.*

---

## See also

- [Tools](./tools.md) — the instrument panel these moves drive.
- [Concepts ladder](./concepts.md) — the runtime mental models the failures violate.
- [Debugging](../debugging/_index.md) — the general systematic-debugging discipline underneath.
- [Incident response](../incident-response/_index.md) — the mitigate-first, preserve-evidence practice at team scale.
- [Kubernetes](../kubernetes/_index.md) — where these single-host failure modes reappear as pod crash-loops, OOMKilled, and probe failures.
