# Lesson 5 — Versioning, Caching, and a Fast Pipeline

> **Speed without trust is just fast failure**: make your pipeline faster by versioning artifacts deterministically and caching dependencies correctly — never confusing disposable scratch space with the durable thing you ship.

**Tier:** Intermediate  ·  **Lesson handle:** Take a slow pipeline, give its artifact a commit-derived version, add a correctly-keyed dependency cache, find the critical path, then parallelize or split one stage — recording before/after wall-clock and noting one way the cache could go stale and how the key prevents it.

---

## Intuition

Picture a custom furniture workshop that gets the same order every Tuesday: twenty oak chairs, same design, same dimensions. The first time, the craftspeople spend an hour milling raw lumber into blanks — cutting boards to length, planning them flat, squaring the edges. The chairs get built and shipped. The following Tuesday, same order arrives. Do they mill all the lumber from scratch again?

No. A good shop keeps a labeled shelf of pre-cut, pre-planed blanks. Tuesday morning, they walk in, check the shelf, grab the blanks, and skip straight to joinery. The setup time — the part that didn't add value to this particular chair — is already done.

That shelf is your dependency cache. The blanks are your installed packages, your compiled intermediate objects, the things that are expensive to produce but rarely change between one commit and the next.

Now here is where the analogy does real work, because it contains the danger too.

Imagine the shelf is labeled in permanent marker: "OAK CHAIR BLANKS." One week someone uses the shelf to store pine blanks because they ran out of space, and forgets to update the label. The craftspeople grab what they think are oak blanks, build the chairs, and ship them. The customer gets pine chairs. The wood felt right; the grain looked fine under shop lighting. Nobody caught it until the customer called.

That is a stale or mislabeled cache. The pipeline ran green. The artifact is wrong.

The label on the shelf is your cache key. The key must change whenever the inputs change — whenever a new species of wood (a new dependency version) arrives. The key is the shelf's integrity. Get it right and you get free speed. Get it wrong and you get confident lies.

There is one more character in this workshop: the finished chair itself, stamped with a serial number and a date before it leaves the building. That serial number is cut into the wood; it can never be changed after the fact. It traces back to the exact batch of lumber, the exact craftsperson, the exact order. That is your artifact version — derived from the commit, immutable, designed for traceability. The shelf of blanks is disposable: you can always mill fresh lumber if the shelf burns down. The serial-numbered chair you shipped to the customer is the real record.

---

## What's actually happening

### Why pipeline speed matters — and why it has a dark side

A pipeline that takes forty-five minutes per commit is not just inconvenient. It is actively harmful. Developers stop running it on small changes. They batch commits to "make the CI wait worth it." They push large, tangled changesets instead of small, safe ones. The pipeline becomes a ritual rather than a rapid feedback loop, and the whole premise of CI — that integrating frequently keeps the branch graph simple and bugs detectable — collapses.

So speed matters. But speed earned by cutting the wrong corners is worse than slowness. A pipeline that runs in three minutes but skips the security scan, uses a poisoned cache, or stamps every artifact with the version tag `latest` is not a fast pipeline. It is a liability with a green badge.

The rule is: make the pipeline faster by eliminating waste, never by reducing real verification. Caching eliminates the waste of reinstalling unchanged dependencies. Parallelism eliminates the waste of waiting for work that could happen simultaneously. Deterministic versioning eliminates the confusion tax you pay every time someone asks "what exactly is deployed in staging right now?"

### Commit-derived versioning

Every artifact your pipeline produces — a Docker image, a compiled binary, a zip of transpiled JavaScript — needs a version that answers two questions unambiguously: what code is inside this, and is this the thing we tested?

The most reliable versioning strategy roots the version in the Git commit. The commit SHA is already deterministic: the same tree of source files, with the same history, always produces the same SHA. Common patterns:

- **Short SHA only**: `abc1234` — simple, unique within a repo, not human-readable for ordering.
- **Semantic version plus SHA**: `1.4.2-abc1234` — the human-readable semantic version anchors the release channel; the SHA provides traceability. The semantic version typically comes from a tag or a config file managed by the team.
- **Build number plus SHA**: `build-447-abc1234` — the build number provides ordering even when no semantic versioning exists; the SHA provides the source link.

The critical property is **same commit → same version**. If you run the pipeline twice on the same commit, the artifact version must be identical. This is what makes "build once, promote many" trustworthy: the version tag on the artifact you tested in staging is the same version tag on the artifact you promote to production, because it was derived from the code, not from the clock or a counter that increments on retry.

What you should avoid:

- **Timestamp-based versions** (`20260615-143022`): two pipeline runs on the same commit produce different versions. If a run fails and is retried, the retry produces a new version, making it look like a different artifact when it isn't.
- **Mutable tags** (`latest`, `main-branch`): these tags are reassigned on every push. "What version is in production?" becomes unanswerable. You can pull `latest` from the registry and get a completely different image than the one you tested, with no warning.
- **Build-counter-only versions** (just `447`): lose the source link. You can order builds but you cannot answer "which commit is this?"

In practice, most pipelines today derive the version in a pipeline step that runs before the build, writes the computed version string to a file or environment variable, and that variable is then passed to every subsequent step that produces an artifact or stamps a container image label.

### Caching: the mechanism

A cache in a CI pipeline is a blob of filesystem state — typically a directory full of downloaded packages — that is saved at the end of a run and restored at the start of the next run. The pipeline platform manages this storage separately from the artifact registry. The interaction follows a consistent pattern regardless of which platform you use:

**Restore phase** (start of the job, before the expensive step):
1. Compute the cache key from the inputs you specify.
2. Look for a stored cache blob matching that exact key.
3. If found (a cache hit): extract the blob into the target directory and proceed. The install step either runs very fast (verifying integrity) or is skipped entirely.
4. If not found (a cache miss): proceed without the cache. The install step runs in full.
5. On a miss, also try the restore key prefixes in order — partial matches that let you warm-start from a related cache rather than starting cold.

**Save phase** (end of the job, after the expensive step):
1. If the exact key was not found during restore (i.e., this run produced a new cache state), serialize the target directory and store it under the computed key.
2. If the exact key was found, skip saving — nothing changed.

```mermaid
flowchart TD
    A["Job starts"] --> B["Compute cache key from inputs"]
    B --> C{"Exact key found in storage?"}
    C -->|yes, cache hit| D["Extract blob into target directory"]
    D --> E["Install step runs fast<br/>or is skipped"]
    C -->|no, cache miss| F{"Restore key prefix<br/>partial match found?"}
    F -->|yes| G["Warm-start from partial match"]
    F -->|no| H["Cold start"]
    G --> I["Install step runs, tops up cache"]
    H --> I
    E --> J["Expensive step runs"]
    I --> J
    J --> K{"Was exact key found<br/>during restore?"}
    K -->|yes| L["Skip save, nothing changed"]
    K -->|no| M["Serialize target directory,<br/>store under computed key"]
```

*Restore first, then save only if the run produced a new cache state.*

What is worth caching:

- **Dependency installs**: the `node_modules` directory, the Go module cache, the Maven local repository, the pip cache. These are large, slow to download, and change only when the lockfile changes.
- **Incremental compilation outputs**: some build tools (Gradle, Bazel, Nx) support incremental compilation — they cache the output of compiling individual modules and only recompile what changed. The cache directory for these tools is a legitimate cache candidate.
- **Generated code that is expensive to regenerate**: if your build runs a code generator that takes five minutes and the generator inputs rarely change, caching its output directory can be worthwhile.

What is not worth caching, or is actively risky to cache:

- **The final deployable artifact itself**: that belongs in the artifact registry, not the cache. The cache is best-effort and disposable; the registry is durable and authoritative. Putting your artifact in a cache means it can be evicted, overwritten, or silently corrupted.
- **Anything that depends on external state you cannot capture in the key**: if your build makes network calls and incorporates responses into the output, the output is nondeterministic and caching it may freeze a stale external response into your artifact.

### Cache keys and invalidation

The cache key is a string that uniquely identifies a cache blob. It is usually computed from the content or a hash of the files that determine what the cache should contain. For a JavaScript project, the canonical cache key includes a hash of `package-lock.json` (or `yarn.lock`, or `pnpm-lock.yaml`). The logic is: if the lockfile hasn't changed, the installed packages won't change, so the cache is still valid. If the lockfile changes — a dependency was added, updated, or removed — the hash changes, the key changes, the old cache is not found, and a fresh install runs.

A well-designed cache key has two properties:

1. **It busts when the inputs change.** If a new version of a library is added to the lockfile, the cache key changes and the cache is not used. The new, correct set of packages is installed fresh.
2. **It hits when the inputs haven't changed.** If nothing in the lockfile changed, the key is the same as last time, the cache is found, and the install is skipped.

Cache keys often include a prefix that you can manually bump as an escape hatch: something like `v1-node-modules-<hash-of-lockfile>`. If you ever suspect the cache is poisoned or corrupt, you change `v1` to `v2`. Every existing cache blob is now unreachable (different key prefix), all jobs get a cold start and install fresh, and the new clean cache is saved under the new prefix.

Restore keys are ordered fallbacks. If the exact key is not found, the pipeline tries the restore keys in sequence and uses the first partial match it finds. A restore key match gives you a warm cache — an older set of packages that is mostly right — and then the install step tops it up with whatever changed. This is faster than a cold start even when the lockfile has changed.

### The danger of caches: stale and poisoned

A stale cache is one that no longer reflects the correct state for the current inputs but is still being served because the key was not invalidated correctly. The most common cause is an over-broad key — a key that doesn't actually change when the inputs change.

Example: caching `node_modules` keyed only on the day of the week (`monday-node-modules`). On Monday the cache is fresh. By Friday, dependencies have been updated, but the key hasn't changed, so every run on Friday gets Monday's packages. The build might succeed — especially if the API change was backward-compatible — but you are testing and shipping packages you didn't intend.

A poisoned cache is more alarming. It occurs when malicious or corrupt content ends up inside a cache blob, and subsequent runs restore that content into the build environment. In a hostile context — a public repository where contributors can push code — an attacker who can influence what gets saved into a shared cache can potentially influence what the next build installs or executes. This is why many platforms scope cache reads for pull requests from forks to read-only access: fork PRs can read the base branch's cache but cannot write new cache entries that will be read by other jobs.

The key discipline is: **never trust the cache as a build input you would stake correctness on.** Treat it as a performance optimization whose failure mode is a cache miss (slow) not a correctness problem. If you would be alarmed by the cache being absent, you are over-trusting it.

### Cache vs artifact: the sharpest distinction in this lesson

These two things are stored in different places, managed by different systems, and have completely different semantics:

| | Cache | Artifact |
|---|---|---|
| Purpose | Skip expensive regeneration | Deliver a tested thing |
| Durability | Best-effort, evictable, lossy | Durable, authoritative |
| If missing | Slow run, but correct | Can't deploy |
| Contents | Intermediate build state | Deployable output |
| Trust level | Never; it's a shortcut | High; it was tested |
| Versioned? | By cache key (internal) | By commit-derived version (external) |

The artifact goes into an artifact registry or container registry, versioned by the commit-derived tag, and is what you actually promote through environments. The cache is invisible infrastructure that makes the pipeline faster. It must never be confused for the artifact.

### The critical path

Every pipeline is a graph of jobs with dependencies between them. Some jobs can run in parallel; others must wait for predecessors to finish. The **critical path** is the longest chain of dependent jobs from the start of the pipeline to its end — the sequence of jobs that, if any one of them slows down, the entire pipeline end-to-end time increases.

Consider a pipeline with these jobs and their durations:

```
install (2 min)
  └─ lint (1 min)
  └─ unit-tests (4 min)
       └─ integration-tests (6 min)
            └─ build (3 min)
                  └─ push-image (2 min)
```

Even if `lint` runs in parallel with `unit-tests`, the critical path is:
`install → unit-tests → integration-tests → build → push-image`
= 2 + 4 + 6 + 3 + 2 = **17 minutes**

No amount of optimization on `lint` will reduce total pipeline time below 17 minutes. Optimizing lint is wasted effort from a wall-clock perspective. To move the needle, you must either speed up one of the jobs on the critical path or restructure the graph so fewer of those jobs are sequential.

```mermaid
flowchart LR
    I["install<br/>2 min"] --> L["lint<br/>1 min"]
    I --> U["unit-tests<br/>4 min"]
    U --> IT["integration-tests<br/>6 min"]
    IT --> B["build<br/>3 min"]
    B --> P["push-image<br/>2 min"]

    classDef critical fill:#f9d3d3,stroke:#c0392b,stroke-width:2px
    class I,U,IT,B,P critical
```

*Lint hangs off `install` in parallel with `unit-tests`; it never touches the 17-minute critical path (shaded).*

Finding the critical path is step one. Most CI platforms render a visual graph of job execution with timing. If yours doesn't, draw it manually on a whiteboard — it takes five minutes and immediately shows you where time is actually going.

### Parallelism: fan-out cost vs wall-clock savings

Once you know the critical path, you have two levers:

**Parallelize independent jobs.** If lint, unit tests, and security scanning are all independent (none depends on the others' output), run them simultaneously in separate runner instances. Wall-clock drops from the sum to the maximum.

**Split a monolithic slow stage.** If integration tests take twenty minutes as a single job, split them into four shards that run in parallel. Each shard runs a subset of the test suite. Wall-clock drops roughly fourfold (minus coordination overhead). The test runner needs to support sharding — most modern ones do.

The cost: each parallel job consumes a runner. Runners are usually metered — by the minute, by concurrency, or by both. Running four integration-test shards simultaneously uses four runners for five minutes instead of one runner for twenty minutes. Depending on your billing model, this is the same cost (and it is faster), or it is higher cost (and you must decide if the speed is worth it).

The practical rule: optimize the critical path first. Parallelizing a stage that is not on the critical path saves runner minutes but not wall-clock. The developer waiting for the green badge does not benefit.

A common mistake is to parallelize everything indiscriminately — spinning up twenty runners for twenty small jobs, each of which has significant runner spin-up overhead. If each runner takes 45 seconds to start, and your job takes 30 seconds to run, you have negative efficiency. There is a minimum job duration below which parallelism stops helping and starts hurting; estimate it from your platform's spin-up time.

---

## The workflow (copy this)

Follow these steps to take a slow pipeline and make it faster without sacrificing trust.

**Step 1: Establish a baseline.** Run the pipeline as it exists. Record the wall-clock time for the entire pipeline and for each individual job. Write these numbers down. You cannot declare a win without a before.

**Step 2: Add commit-derived artifact versioning.** In the pipeline step that builds your artifact, compute a version string from the Git commit. A minimal pattern: take the short commit SHA (seven characters is conventional) and prefix it with a human-readable channel indicator. If your platform exposes a built-in variable for the commit SHA, use it directly. Write the version into an environment variable or a small file at the start of the pipeline so every subsequent step uses the same value. Verify: run the pipeline twice on the same commit; confirm the artifact version is identical both times.

**Step 3: Identify what to cache.** Look at your pipeline's install or setup step. Find the directory where your package manager writes its downloaded packages. Confirm that your package manager uses a lockfile. The lockfile is your cache key input.

**Step 4: Add a correctly-keyed cache.** Configure a cache with:
- **Key**: a prefix you control (for manual busting) plus a hash of the lockfile.
- **Path**: the package manager's cache directory or the installed packages directory.
- **Restore keys**: the prefix alone, so a cache miss falls back to the most recent cache for this branch.
Run the pipeline cold (first run, no cache): record the time for the install step. Run it again: confirm a cache hit is reported and the install step is significantly faster. This confirms the cache is working.

**Step 5: Draw the stage dependency graph.** List every job in the pipeline and draw arrows showing dependencies (which jobs must complete before which others can start). Include timing from your Step 1 baseline. This does not need to be beautiful — a quick sketch is sufficient.

**Step 6: Identify the critical path.** Trace every path from the pipeline start to its end. Add up the durations along each path. The longest path is the critical path. Circle it.

**Step 7: Parallelize or split one bottleneck.** Pick the most expensive job on the critical path that has parallelization potential. Either move an independent job so it runs alongside it, or split it into shards. Make this one change.

**Step 8: Re-run and measure.** Run the pipeline after your changes. Record the new total wall-clock and the time for each job. Compare to your baseline.

**Step 9: Document the cache key rationale.** Write one paragraph (it can be a comment in the pipeline file) explaining: what the key covers, what change in the codebase would cause a cache miss, and what would happen if the cache were absent (answer: slow run, correct result).

---

## Produce the artifact

Your deliverable is a before/after timing record plus a cache key rationale and a stale-cache scenario it prevents. Use this template:

```markdown
## Pipeline Speed Audit — <project name>

### Baseline (before)
Total wall-clock: XX min YY sec
| Job                  | Duration | On critical path? |
|----------------------|----------|-------------------|
| install              | X min    | yes               |
| lint                 | X min    | no                |
| unit-tests           | X min    | yes               |
| integration-tests    | X min    | yes               |
| build                | X min    | yes               |
| push-image           | X min    | yes               |

Critical path: install → unit-tests → integration-tests → build → push-image
Critical path total: XX min

### Changes made
1. Artifact version: derived from `$GIT_SHA` (short form). Same commit → same version.
   Example: `myapp:a3f9c21`

2. Cache added:
   - Key: `v1-<os>-node-<hash(package-lock.json)>`
   - Path: `~/.npm` (npm cache dir)
   - Restore key: `v1-<os>-node-`
   - Rationale: key covers the exact locked dependency set. A change to any
     dependency version updates the lockfile, changes the hash, busts the cache,
     and forces a fresh install. If the cache is absent entirely, the install
     step runs from scratch and the result is identical — just slower.

3. Parallelization: moved `lint` and `security-scan` to run in parallel with
   `unit-tests` (they were sequential before; neither depends on the other's output).
   This does not shorten the critical path but reduces total runner time.

   Also split `integration-tests` into 2 shards running simultaneously.
   Estimated savings on critical path: ~3 min.

### After
Total wall-clock: XX min YY sec  (improvement: X min)
| Job                       | Duration | Notes               |
|---------------------------|----------|---------------------|
| install (cache hit)       | X sec    | was X min           |
| lint + unit-tests (||)    | X min    | parallel            |
| integration [shard 1]     | X min    | parallel with shard 2 |
| integration [shard 2]     | X min    |                     |
| build                     | X min    |                     |
| push-image                | X min    |                     |

### Stale-cache scenario the key prevents
Scenario: a developer updates `lodash` from 4.17.20 to 4.17.21 and commits.
Without a content-keyed cache: the old `node_modules` would be restored from
cache, lodash 4.17.20 would be used in the build, and the tested artifact would
not match what gets installed in production when a fresh `npm ci` is run.
With the lockfile-hash key: the lockfile changed, so the hash changed, so the
key is different, so no cache is found. Fresh install runs. Correct packages used.
```

---

## Pitfalls

**Pitfall 1: The over-broad key that never invalidates**
The tell: the cache always hits, even after you update a dependency. You check the cache key and find it is keyed on something that rarely or never changes — the OS name, the year, a hardcoded string. Old packages are used silently.
Fix: key on the actual lockfile content hash. Use a built-in hash function (`hashFiles('**/package-lock.json')` is a common pattern) rather than a stable string. Verify by updating a dependency and confirming a cache miss on the next run.

**Pitfall 2: The over-narrow key that never hits**
The tell: the cache never hits. Every run is a cold start. You check the key and find it includes something that changes on every run — a timestamp, a run ID, the current branch name with a counter.
Fix: scope the key to only the inputs that should bust the cache. If you need branch isolation, put the branch name in the key but combine it with the lockfile hash, and use a cross-branch restore key as a fallback.

```mermaid
flowchart TD
    Q{"What does the key<br/>change on?"}
    Q -->|"day of week,<br/>hardcoded string"| A["Over-broad key"]
    Q -->|"timestamp, run ID,<br/>branch + counter"| B["Over-narrow key"]
    Q -->|"lockfile content hash"| C["Correctly-keyed"]

    A --> A1["Always hits, even after<br/>a dependency update"]
    A1 --> A2["Stale packages used silently"]

    B --> B1["Never hits, every<br/>run is cold"]
    B1 --> B2["No speed benefit, wasted cache infra"]

    C --> C1["Hits when lockfile unchanged,<br/>busts when it changes"]
```

*The key must move exactly when the inputs move — no more, no less.*

**Pitfall 3: Treating the cache as a trusted build input**
The tell: your build step reads from a cached directory without verifying integrity. You rely on the cache being correct rather than treating it as a warm-start optimization that the package manager should verify.
Fix: run your package manager's install command after restoring the cache. Most package managers (npm ci, pip install, go mod download) are idempotent: if everything is already installed correctly, they run quickly. If the cache is corrupt or partially stale, they fix it. The cache gives you speed; the install command gives you correctness.

**Pitfall 4: Parallelizing dependent stages and getting races**
The tell: the pipeline sometimes passes and sometimes fails in what looks like a timing-dependent way. Two jobs that you marked as parallel actually share a resource — the same output directory, the same environment variable file, the same test database.
Fix: before parallelizing, confirm that the jobs are truly independent: no shared mutable state, no ordering requirements. If they share a database, give each parallel shard its own isolated database instance. If they write to a shared directory, rethink the output boundaries.

**Pitfall 5: Optimizing a stage that is not on the critical path**
The tell: you invest significant effort splitting the lint job into parallel threads and save 90 seconds — but total pipeline time doesn't change. The lint job was not on the critical path; the integration tests are, and they still run sequentially.
Fix: always map the critical path before optimizing. Confirm that the stage you are about to optimize sits on the critical path. If it doesn't, note the savings in runner cost (which may still be worth it) but don't count on wall-clock improvement.

**Pitfall 6: Using a mutable version tag that breaks traceability**
The tell: the artifact tagged `latest` in the registry was deployed to staging three days ago. You need to know what commit is in staging. You pull `latest` from the registry, but `latest` has been overwritten by two subsequent pushes. You have lost the link between the running artifact and the source code.
Fix: always push a commit-derived immutable tag in addition to (or instead of) any mutable convenience tag. The commit-derived tag is the canonical identity of the artifact. Mutable tags like `latest` or `staging` can point to the current artifact for convenience, but the immutable tag must also exist and must be what you record in your deployment log.

---

## Terms used

- **Artifact**: the versioned, deployable output of the build stage — a container image, a compiled binary, a packaged archive. It is the thing you test and promote through environments.

- **Artifact registry**: a durable, versioned store for deployable artifacts. Separate from the CI cache. Examples: a container registry for Docker images, a package repository for libraries.

- **Cache**: a best-effort store of intermediate build state (installed dependencies, incremental compile outputs) that is restored at the start of a run to skip expensive regeneration. Disposable: a cache miss is slow but correct.

- **Cache invalidation**: the process of detecting that a stored cache is no longer valid for the current inputs and forcing a fresh build. Triggered by a change in the cache key.

- **Cache key**: a string derived from the inputs that determine what the cache should contain. A lockfile hash is the canonical input for a dependency cache. When the key changes, the old cache is not used.

- **Cache poisoning**: a failure mode where malicious or corrupt content is written into a cache blob, and subsequent runs restore that content into the build environment.

- **Commit-derived version**: a version string rooted in the Git commit SHA. Deterministic: the same commit always produces the same version. Enables traceability between a running artifact and its source.

- **Critical path**: the longest chain of sequentially dependent jobs in the pipeline graph. Sets the floor on total wall-clock time. Optimizing any job off the critical path does not reduce end-to-end time.

- **Determinism**: the property that the same inputs always produce the same outputs. Commit-derived versioning is deterministic: retry a failed run on the same commit and you get the same version.

- **Fan-out**: running multiple jobs in parallel, typically as shards of a single logical stage (e.g., splitting the test suite across four runners).

- **Green build**: a pipeline run where all stages completed successfully and all gates passed. A meaningful green build requires that caches are correctly keyed and artifacts are correctly versioned; a green build on a stale cache is a false green.

- **Immutability**: the property of an artifact version that it cannot be changed after creation. An immutable version tag always refers to the same content.

- **Lockfile**: a file generated by a package manager that records the exact resolved versions of all transitive dependencies. The canonical input for a dependency cache key.

- **Parallelization**: running independent jobs simultaneously on separate runners to reduce wall-clock time. The savings are bounded by the critical path.

- **Restore keys**: ordered fallback patterns used when the exact cache key is not found. A partial match produces a warm cache that is topped up by the install step.

- **Runner**: the ephemeral compute instance (virtual machine or container) that executes a single pipeline job. Runners are typically short-lived and start from a clean state.

- **Stale cache**: a cache blob that is served to a run even though the inputs have changed, because the cache key was not correctly invalidated. Produces incorrect or untested build outputs.

- **Version tag**: a label applied to an artifact in a registry. Commit-derived version tags are immutable. Convenience tags like `latest` are mutable and should not be used as the sole identifier of a deployed artifact.

- **Wall-clock time**: the real elapsed time from the start of the pipeline to its completion, as experienced by the developer waiting for a result. Distinct from total CPU time consumed across all runners.

---

## Going deeper

**Read:**
- Your CI platform's documentation on cache keys and restore keys — the exact syntax differs (GitHub Actions uses `hashFiles`, GitLab CI uses `cache:key:files`), but the semantics described here are universal.
- Your artifact registry's documentation on immutable tags vs mutable tags, and how to enforce immutability.
- The concept of "build reproducibility" — if you want to go deeper on determinism, the Reproducible Builds project (reproducible-builds.org) documents what nondeterminism looks like in practice.

**Practice:**
- Take a real pipeline (yours, or an open-source project's). Draw the stage graph by hand. Identify the critical path. Estimate how much you could save by splitting the most expensive stage.
- Deliberately corrupt a cache by manually inserting a wrong file into the cached directory (in a test environment). Confirm that your install step catches the discrepancy.
- Run the same pipeline twice on the same commit with different retry attempts. Confirm the artifact version is identical. Then change one character in the source and confirm the version changes.

**Bridge to Rung 6 — Secrets and Gates:**
You now have a fast, trustworthy pipeline with versioned artifacts and a sane cache. The next thing the pipeline needs to do is interact with real infrastructure: pushing images to a registry, deploying to an environment, running authenticated API calls. Every one of those interactions requires credentials. Rung 6 covers how to inject secrets at runtime from a secrets store, why you must never write them into pipeline files or cache them alongside dependencies, and how to place automated quality gates (coverage thresholds, security scan pass/fail) and manual approval gates deliberately in the stage sequence — so that the pipeline is not just fast but also safe to run against production.
