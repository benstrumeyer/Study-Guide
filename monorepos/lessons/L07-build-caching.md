# L07: Local and Remote Build Caching

> **A task's cache key is a fingerprint of all its ingredients**: same fingerprint, you already made this dish — serve the saved plate.

**Tier:** Advanced  ·  **Lesson handle:** Local caching shown (instant second run), remote caching configured so a second machine/CI reuses artifacts, plus a written note on cache-key inputs and the trust model.

---

## Intuition

Imagine you run a restaurant kitchen. Every morning the prep cook arrives and makes the stock. It takes two hours. The next morning, nothing has changed — same ingredients, same recipe, same quantities. A smart kitchen would have labeled that pot of stock, stored it overnight, and said: "the fingerprint of this recipe matches yesterday's pot — heat it, don't remake it." An even smarter kitchen would have a shared walk-in cooler so any chef in any of your five locations could pull that same pot without boiling a single bone.

A build cache is exactly this. When your orchestrator (Turborepo, Nx, or anything similar) is about to run a task — `build`, `test`, `lint`, whatever — it first computes a **cache key**: a single hash that represents the complete set of ingredients that affect this task's output. If it has seen that exact hash before, it already knows what the output will be. It skips the task entirely, restores the stored output files, and replays the captured log so your terminal looks exactly as if the task had run. From the outside the behavior is indistinguishable. From the inside, the task took zero time.

Two machines that hash the same inputs must get the same output — that is the core bet. If that bet holds, a **remote cache** makes the leverage enormous: your CI server runs the build once, stores the artifacts under their content-addressed keys, and every developer who later runs the same unchanged code on their laptop gets an instant hit. You paid the compute cost exactly once, ever. The cache is the accounting system; the key is the ledger entry.

This lesson is about how those keys are computed, why they can go wrong in both directions (too narrow causes wrong hits, too broad destroys the hit rate), what the remote-cache topology looks like, and how to think honestly about the security implications of sharing a cache across machines you do not fully control.

---

## What's Actually Happening

### The Cache Key Is a Content Hash, Not a Timestamp

Most build systems outside the monorepo world use file timestamps. "Has this file been modified since I last ran?" That is fast to check, but brittle: touching a file without changing its content causes a rebuild; checking out an older branch and back causes a rebuild; different machines with different clock skew produce different answers for the same content.

Content-based caching abandons timestamps entirely. The key is derived from what the files actually contain, not when they were last touched. This makes it **deterministic across machines and time**: two engineers on opposite continents, both running on a clean checkout of the same commit with the same config, will compute identical keys and share the same cache entry. That is the property you need for remote caching to work at all.

Turborepo and Nx both use this model. When a task is about to run, the orchestrator collects the inputs, hashes them together in a stable way, and produces a hex string. That string is the cache key. It then checks the local cache directory (and, if configured, the remote cache endpoint) for an entry under that key. Hit or miss, it proceeds accordingly.

### What Goes Into a Cache Key

The key must capture every input that could change the output. The full list is roughly:

**Source files declared as inputs.** For a `build` task in `packages/ui`, this is typically all TypeScript/JavaScript source files under that package, plus any asset files the build reads. In `turbo.json` you express this as a glob in the `inputs` array. If you omit a file that actually affects the build output, you have an incomplete key — more on that in Pitfalls.

**Resolved versions of internal dependencies.** If `packages/ui` depends on `packages/tokens`, the cache key for `ui`'s build must incorporate the current state of `tokens`. Turborepo handles this by including the output hash of each upstream task in the downstream task's key. Nx has a similar mechanism. This is why the dependency graph from rung 4 matters so deeply: the key is computed by walking the graph. A change deep in a shared library fans out into new keys for every dependent, forcing those dependents to rebuild and store new entries. That is correct behavior.

**Resolved versions of external (npm) dependencies.** Typically the lockfile is included as an input. The lockfile is a complete, deterministic record of every package version and its integrity hash. Including it in the key means any `npm install` or `pnpm install` that changes a package version automatically invalidates all affected keys.

**Configuration files.** The `turbo.json` or `nx.json` itself, the package's `tsconfig.json`, `.eslintrc`, and any other config that the task reads. If you change your TypeScript compiler target and the config is not in the key, your compiled output silently changes while the key stays the same.

**Relevant environment variables.** This is the subtlest input. Any environment variable that your build process reads and that affects the output — `NODE_ENV`, a feature-flag variable, a build-time constant — must be in the key. Both Turborepo (`globalEnv` / per-task `env`) and Nx let you declare which env vars are inputs. If you forget one, you get cross-environment bleed: a dev build's artifacts can be served from the CI cache even though CI builds with different environment settings, producing a silent wrong-output hit.

**The task command itself.** If you change the build command in `package.json` from `tsc` to `tsc --noEmit`, the key changes. This is usually implicit: the orchestrator knows what command it is about to run.

### Cache Hit: Restore and Replay

When the orchestrator finds a matching key in the cache, it does two things:

1. **Restores the output files.** The stored artifact for a `build` task is the entire `dist/` directory (or whatever `outputs` declares). The orchestrator unpacks those files into place, byte for byte, as if the task had just run.

2. **Replays the captured log.** The first time the task ran, its stdout and stderr were captured alongside the output files. On a hit, the orchestrator streams that captured log to your terminal. You see the same compiler messages, the same "compiled 42 files" line — indistinguishable from a real run.

This replay fidelity matters for tooling that parses build logs (some CI annotation tools, error reporters, status dashboards). The output should be exactly what a real run produces, which is only true if the build itself is deterministic — a requirement we will come back to.

```mermaid
flowchart TD
  A["Task about to run"] --> B["Hash inputs: source files, config, env vars, upstream output hashes"]
  B --> C{"Matching key in cache?"}
  C -->|Hit| D["Restore outputs, replay captured logs"]
  C -->|Miss| E["Run task for real"]
  E --> F["Store outputs + logs under the new key"]
```

*The key is computed before anything runs — it decides whether the task executes at all.*

### Cache Miss: Run, Then Store

On a miss, the task runs normally. When it finishes successfully, the orchestrator hashes the outputs, packages them into an artifact (typically a compressed archive), stores them in the cache under the key, and also stores the captured log. Subsequent runs — on this machine or any machine with access to the remote cache — will find the entry.

Note that the orchestrator only stores on success. A failed build does not pollute the cache with a broken artifact. (Some systems let you opt in to caching failures for debugging, but the default is sensible: only cache success.)

### Local Cache: Your Machine's Private Store

The local cache lives on your own machine — a directory on disk, typically inside a dotfile folder managed by the tool (for Turborepo it is `.turbo/cache` by default; for Nx it is a similar local cache directory). It persists across runs in the same checkout and even across different branches, because the keys are content-based, not branch-based. If you switch branches back and forth, you still get hits for unchanged packages.

The local cache is only useful to you. It speeds up repeated local runs — the classic "I just ran `turbo build` and then ran it again to double-check" scenario. The second run should complete nearly instantaneously for any package whose inputs have not changed. This alone is valuable, but it does not help your teammates or CI.

### Remote Cache: Shared Leverage

The remote cache is the same concept with a shared, network-accessible backend. Instead of (or in addition to) checking the local disk, the orchestrator checks a remote endpoint: an S3-compatible store, Vercel's hosted Turborepo remote cache, Nx Cloud, or a self-hosted equivalent. The protocol is simple: GET by key to check for a hit and download the artifact; PUT by key to upload a new artifact after a successful run.

The leverage is enormous. Consider a typical CI workflow: a developer merges a PR, CI runs, and produces build artifacts for every package. Every other developer who pulls that same commit and runs `turbo build` locally will hit the remote cache for every unchanged package. They never compile those packages on their machine. They just download the result. The compute was paid once — by CI — and shared with the whole team indefinitely.

The reverse direction works too: a developer builds locally, their results get stored in the remote cache, and the next CI run (if it runs the same inputs) can skip those tasks. In practice CI usually runs from a fresh state so the developer-to-CI direction is less common, but it is possible.

**Turborepo remote cache** is hosted on Vercel's infrastructure for Turborepo users. You authenticate by providing a token (usually via an environment variable or a `turbo login` + `turbo link` flow that associates the repo with a Vercel team). Self-hosting is also supported using an S3-compatible API.

**Nx remote cache** works similarly. Nx Cloud is the hosted option; there is also a self-hosted Nx Cloud option and a community ecosystem of adapters for various storage backends.

In both cases, the artifact format is the same as local: a compressed archive of output files plus the captured log, stored under the content-addressed key.

### Determinism: The Bet the Cache Makes

Caching is only correct if your build is **deterministic**: given the same inputs, the task always produces byte-for-byte identical outputs. If it does not, then two machines that hash the same key might produce different artifacts, and the cache will serve whichever one was stored first — invisibly wrong.

Common sources of non-determinism:

- **Timestamps embedded in output.** Some code generators or bundlers embed the current date/time into output files. Two runs of the same inputs produce different bytes.
- **Random or non-stable ordering.** JSON.stringify on a Set, object key ordering that differs across Node versions, unstable sort in test output — any of these cause outputs to differ.
- **Reading undeclared files.** If your build script reads a file that is not in the declared inputs, that file's contents affect the output but not the key. This is both a determinism hazard (the file might differ across machines) and an incomplete-key hazard.
- **Relying on network resources at build time.** A build that fetches a remote resource will produce different output if the resource changes, but the cache key does not know about it.

The discipline of deterministic builds is not primarily about caching — it is just good engineering. But caching makes the cost of non-determinism concrete and visible: you get wrong artifacts served silently, with no error, often for days before anyone notices.

### Environment Variables: Inclusion and Exclusion

Environment variables deserve a dedicated section because they are the most commonly misconfigured input category.

The rule is: **any env var that your task reads and that affects its output must be declared as a cache input**. If `NODE_ENV=production` causes your bundler to enable minification and tree-shaking, and `NODE_ENV=development` disables them, then `NODE_ENV` must be in the key. If it is not, a production artifact stored under a key that was computed without `NODE_ENV` will be served to a development build — and vice versa. The artifact is wrong, silently.

The opposite failure is also real: declaring too many env vars as inputs. If your CI sets hundreds of environment variables (runner metadata, job IDs, timestamps, auto-injected secrets) and you include all of them in the key, every CI run computes a unique key and you never get a remote hit. The hit rate collapses to zero.

The right approach is to enumerate only the env vars that materially affect task output. For most `build` tasks that is a small list: `NODE_ENV`, perhaps `VITE_APP_ENV` or similar build-time substitution variables, and nothing else. For `test` tasks it might be even shorter. Secrets should almost never affect build output — if they do, that is usually a design smell (you are probably embedding a secret in a built artifact, which is its own problem).

This also connects to the trust model: if secrets are not in the key, they are not in the cached artifact either. Good.

### The Trust Model of a Shared Cache

This is the part of caching that people think about least and that has the highest blast radius when wrong.

When you configure a remote cache, you are telling every machine that connects to it: "trust the artifacts stored here as if you had built them yourself." That is a strong claim. It means: whatever is stored at key `abc123`, I will unpack those files into my `dist/` directory and run them, without question.

The threat model for a compromised cache is not exotic. If an attacker can write to your remote cache, they can store a poisoned artifact under a legitimate key. The next machine that gets a hit for that key unpacks malicious files. In a CI/CD context where those files might be deployed to production, the consequences are severe.

**Write access vs read access.** Most remote cache implementations distinguish between a token that can read-and-write and a token that can only read. For CI pipelines that do the authoritative build and populate the cache, write access makes sense. For developer machines pulling artifacts, read-only access is a more conservative posture — developers benefit from the cache without being able to corrupt it. This is worth setting up explicitly rather than sharing one omnipotent token everywhere.

**Who can push to the cache.** In a team setting, every developer with write credentials can store artifacts under any key. A malicious or compromised developer machine could push a poisoned artifact. This is the same risk as a compromised CI runner. Control write access at least as carefully as you control deploy access.

**Cached logs may contain secrets.** When a task runs, its full stdout and stderr are captured as part of the artifact. If your build process logs an API key, a database URL, or any other secret — even accidentally, as part of a debug dump — that secret is now stored in the remote cache and will be replayed in the terminal of every machine that hits that cache entry. This is a real exposure vector. Audit what your build and test tasks print to stdout.

**Self-hosted vs managed.** A managed cache (Vercel, Nx Cloud) means a third party holds your artifacts. For open-source projects or teams with relaxed security requirements this is fine. For regulated environments or sensitive IP, a self-hosted cache on infrastructure you control is the appropriate choice. Both options exist; the tradeoff is operational overhead vs data sovereignty.

---

## The Workflow (Copy This)

This workflow assumes you are using Turborepo. The concepts map directly to Nx with different config file names and commands.

### Step 1 — Verify your local cache is working

In a monorepo with a `turbo.json` that declares a `build` task, run:

```bash
turbo run build
```

Watch the output. Every task will run, compile, and print its normal output. At the end, Turborepo prints a summary showing how many tasks ran, how many were cached, and the total time.

Now run the exact same command again, without changing anything:

```bash
turbo run build
```

Every task that produced output should now show `>>> FULL TURBO` or a cache-hit indicator. The second run should be dramatically faster — often just a few seconds for a large repo, regardless of how long the actual builds take. The output for each task is replayed from the captured log.

If a task is not hitting the cache, check: (a) does it declare `outputs` in `turbo.json`? A task with no declared outputs has nothing to cache. (b) Did any input file actually change between runs?

### Step 2 — Inspect your task's declared inputs and outputs

Open `turbo.json` and find the pipeline entry for the task you care about. A well-configured `build` task looks roughly like:

```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["src/**", "tsconfig.json", "package.json"],
      "outputs": ["dist/**"]
    }
  }
}
```

Ask yourself: is there any file my build reads that is not covered by `inputs`? Is there any env var my build substitutes into the output that is not declared in `env`? Write down your answers — you will use them in the artifact below.

### Step 3 — Declare env vars that affect output

Add an `env` array to the task:

```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["src/**", "tsconfig.json", "package.json"],
      "outputs": ["dist/**"],
      "env": ["NODE_ENV", "VITE_APP_ENV"]
    }
  }
}
```

List only the variables that actually change the output. Run `turbo run build` with different values of those variables and confirm you get different cache keys (i.e., a miss when you change the value, then a hit if you run again with the same value).

### Step 4 — Configure the remote cache

For Turborepo with the hosted Vercel remote cache:

```bash
# Authenticate once per machine (saves a token in ~/.turbo)
turbo login

# Link this repo to your Vercel team's remote cache
turbo link
```

After linking, `turbo.json` gets no changes — the remote cache is transparent. The next `turbo run build` will attempt to read from and write to the remote cache automatically.

For a CI environment where interactive login is not possible, set the `TURBO_TOKEN` and `TURBO_TEAM` environment variables (or `TURBO_REMOTE_CACHE_SIGNATURE_KEY` if you are using self-signed artifact verification). Consult your remote cache provider's CI integration docs for the exact variable names — do not rely on this lesson for current API details, as these change across versions.

For Nx, the equivalent is configuring `nx.json` with a `cacheableOperations` list and enabling Nx Cloud via `nx connect` or by setting the `nxCloudAccessToken` in `nx.json`.

### Step 5 — Verify a remote cache hit on a second machine

The definitive test: run the build on machine A, then on machine B (or in a fresh CI job) with identical inputs and the remote cache configured.

On machine B:
1. Checkout the same commit.
2. Install dependencies (same lockfile, same resolved versions).
3. Run `turbo run build`.
4. Every package whose inputs have not changed should show a cache hit. The artifacts are downloaded from the remote cache rather than rebuilt.

If you see misses where you expect hits, the usual suspects are: a machine-specific env var being included in the key, a file that differs between machines (perhaps a local config file that was not `.gitignore`d), or a lockfile that differs because one machine ran `npm install` loosely.

### Step 6 — Set up read vs write tokens for CI vs developers

In your CI environment, use a full read-write token. For developer machines, consider issuing a read-only token if your remote cache provider supports it. This limits the blast radius of a compromised developer machine: they can benefit from the cache but cannot corrupt it.

Document which environment variables carry which tokens, and rotate tokens if you suspect a leak.

---

## Produce the Artifact

Write the following note and store it as `cache-key-and-trust-model.md` in your monorepo's `docs/` or `notes/` folder. Fill in the blanks for your actual project.

```markdown
# Cache Key Inputs and Trust Model — <Your Repo Name>

## Task: build (per-package)

### Source file inputs
- `src/**` — all TypeScript/JavaScript source
- `tsconfig.json` — compiler config
- `package.json` — the package manifest (version, scripts, deps)

### Dependency inputs (handled automatically by orchestrator)
- Output hash of each upstream `build` task (Turborepo/Nx includes this
  automatically when `dependsOn: ["^build"]` is declared)
- Root lockfile — included globally, invalidates all keys on dep changes

### Environment variable inputs
| Variable     | Reason it affects output                         |
|--------------|--------------------------------------------------|
| NODE_ENV     | Enables/disables minification, tree-shaking      |
| VITE_APP_ENV | Controls which feature flags are compiled in     |
| (add more)   | ...                                              |

### Explicitly excluded env vars
| Variable          | Reason excluded                                      |
|-------------------|------------------------------------------------------|
| CI                | Does not affect build output                         |
| GITHUB_RUN_ID     | Runner metadata, must not vary the key               |
| TURBO_TOKEN       | Auth credential, never in output                     |

---

## Trust Model

**Remote cache provider:** [Vercel / Nx Cloud / self-hosted on S3 at ...]

**Write access:** CI runners only (TURBO_TOKEN / NX_CLOUD_ACCESS_TOKEN stored
as CI secret, never in source)

**Read access:** Developer machines (read-only token distributed via ...)

**Risk: cache poisoning**
If an attacker gains write access to the cache, they can store poisoned
artifacts under legitimate keys. Mitigation: rotate write tokens regularly,
restrict write-token distribution, audit who has CI secret access.

**Risk: secrets in cached logs**
Our build tasks must not print secrets to stdout. We have audited:
- [ ] `build` — confirmed no secret logging
- [ ] `test` — confirmed no env var dumping in test setup
- [ ] `lint` — no runtime secrets involved

**Risk: cross-environment bleed**
NODE_ENV is declared as an input. A production artifact cannot be served
to a development build or vice versa.
```

---

## Pitfalls

**Pitfall 1: Incomplete inputs cause stale hits**

The most dangerous failure mode in build caching is not a miss — it is a wrong hit. You change a file, run the build, and the orchestrator says "cache hit" and serves old output. Nobody notices until a bug ships to production that you thought you had fixed.

The tell: your code change seems to have no effect even after rebuilding. The compiled output does not reflect the source change you made.

Fix: audit the `inputs` declaration for every task against what the task actually reads. Add missing globs. A common culprit is a shared config file at the repo root (`.browserslistrc`, `postcss.config.js`, a root-level `.env`) that is read by many packages but not declared as an input in any of them. Add a `globalDependencies` (Turborepo) or similar global inputs list to cover these.

---

**Pitfall 2: Non-deterministic builds poison the cache**

If your build produces different bytes on each run for the same inputs — embedded timestamps, random IDs in output, unstable sort order — then the first run stores an artifact, and every subsequent run that hits that key gets that exact artifact, even if a fresh build would produce something different. If the non-determinism is in test output (random ordering, timing-dependent results), tests might pass in cache but fail when actually run.

The tell: a task that always produces a cache hit but whose output looks slightly different from what you expect. Or a task that passes in CI but fails locally even on unchanged code.

Fix: eliminate sources of non-determinism from your build. For timestamps, use a build-time constant derived from git commit SHA or the current date formatted to day-only precision if necessary. For unstable sort, sort explicitly. For test randomness, fix the RNG seed or sort test output before asserting.

---

**Pitfall 3: Secrets leak through cached logs**

When a task runs, every line it prints to stdout and stderr is captured and stored in the cache artifact. If your test suite dumps environment variables on startup, or your build script logs an API key in a debug line, or your ORM logs a database connection string — all of that is in the cache, replayed verbatim on every machine that hits that entry.

The tell: running `turbo run test` on a fresh machine and seeing connection strings or API keys printed to the terminal, even though that machine has no such credentials configured.

Fix: audit what each task prints. Remove debug logging that includes credentials. If you must log connection info for local debugging, gate it on an env var that is explicitly excluded from the cache key and never set in CI.

---

**Pitfall 4: Unrestricted remote-cache write access**

If every machine — every developer laptop, every fork's CI runner, every contractor's machine — has full write access to your remote cache, any of them can store an artifact under any key. An attacker with compromised credentials (or simply a developer who accidentally introduced malicious code) can store a poisoned artifact that will be served to every machine that hits that key.

The tell: there is no "tell" — this is a latent risk. The tell is when you realize you have been sharing write tokens broadly without thinking about it.

Fix: adopt a read/write split. Issue write tokens only to your canonical CI runners (the ones running on the main branch or tag pushes). Issue read-only tokens (if your provider supports them) to developer machines and fork CI. Rotate all tokens when anyone with access leaves the team.

---

**Pitfall 5: Caching tasks with side effects**

Some tasks should never be cached because their value is precisely the side effect, not the output files. Deploying, publishing to npm, sending notifications, updating a database — these must run every time they are triggered, not be replayed from a cached "we already deployed this" log.

The tell: a `deploy` or `publish` task is declared in your pipeline with `outputs`, and the orchestrator skips it on a second run because it "already ran" — even though the deployment target was rolled back.

Fix: for tasks that have side effects, either do not declare them as cacheable (in Turborepo, omit `outputs`; in Nx, exclude from `cacheableOperations`) or remove them from the regular pipeline and invoke them directly outside the orchestrator. A deployment is not a build artifact; do not treat it like one.

---

**Pitfall 6: Over-broad inputs destroy hit rate**

The opposite of Pitfall 1: you include too much in the inputs. You include the entire repo root in every package's inputs glob. You include every environment variable your CI injects, including runner IDs and job timestamps. Every run computes a unique key and you never get a hit. The cache exists but is useless.

The tell: hit rate is near zero in remote cache dashboards. Every run takes the same amount of time as a cold build. Checking the reported cache key, it changes on every run even when nothing meaningful has changed.

Fix: narrow your input globs to what each package actually reads. For the root, only include config files, not source. Explicitly list env vars to include rather than including all of them. If an env var does not affect build output, it must not be in the key.

---

## Terms Used

**build cache** — A content-addressed store of task outputs and logs, keyed by a hash of all declared task inputs. Allows a task to be skipped when its inputs have not changed.

**cache key** — A hash (fingerprint) computed from all declared inputs of a task: source files, config, lockfile contents, dependency output hashes, and declared environment variables. Two runs with identical inputs produce identical keys.

**content hashing** — Deriving a hash from the actual bytes of a file, rather than from its name or modification timestamp. The foundation of a correct build cache.

**cache hit** — The condition where the orchestrator finds a stored artifact for the current cache key. The task is skipped; its outputs are restored and its logs are replayed.

**cache miss** — The condition where no stored artifact exists for the current cache key. The task runs normally, and its outputs and logs are stored upon successful completion.

**local cache** — A cache stored on disk on a single machine. Speeds repeated local runs but is not shared across machines.

**remote cache** — A cache stored on a shared network backend (hosted service or self-hosted object storage). Allows artifacts produced on one machine to be consumed on any other machine with access.

**Nx Cloud** — Nx's hosted remote cache and distributed task execution service.

**deterministic build** — A build that produces byte-for-byte identical output given the same inputs, regardless of the machine, time, or environment it runs on. Required for caching to be semantically correct.

**cache poisoning** — The act of storing a malicious or incorrect artifact in the cache under a legitimate key, causing other machines to receive and use that bad artifact on a cache hit.

**cache trust boundary** — The security perimeter around write access to a cache. Everything inside the boundary (machines with write credentials) can produce artifacts that will be trusted by all consumers.

**task inputs** — The complete set of files, env vars, configuration, and dependency outputs that determine a task's output. Must be declared explicitly for the cache to be correct.

**task outputs** — The set of files (and captured logs) produced by a task and stored in the cache on a miss.

**false positive (caching)** — A cache hit that serves an incorrect artifact because the declared inputs were incomplete. The most dangerous cache failure mode.

**false negative (caching)** — A cache miss that forces a rebuild even though the inputs have not meaningfully changed. Hurts performance but is always safe.

**globalEnv / env (turbo.json)** — The fields in Turborepo's task configuration where you declare which environment variables should be included in the cache key.

**globalDependencies** — A Turborepo field for declaring files at the repo root that, if changed, should invalidate all task cache keys.

**fan-out** — The propagation of a cache key invalidation from a changed package through all of its downstream dependents in the dependency graph.

---

## Going Deeper

**Read:** Consult the official Turborepo docs on caching (the "Caching" section of turborepo.com/docs) and the Nx docs on computation caching. These are the authoritative sources for current API details — field names, token formats, and provider-specific options change across versions.

**Practice:** After getting a remote cache hit working, deliberately introduce a non-determinism: add `Date.now()` to something your build embeds in output, run twice, and observe that you get a hit even though the output is different. Then remove it and verify hits are correct again. This makes the failure mode viscerally real.

**Practice:** Try creating a wrong-hit on purpose: declare an input glob that omits a config file your build reads, change that config file, run the build, and confirm you get a stale hit. Then add the file to the inputs and verify you get a miss followed by a correct hit. The gap between "what the tool knows about" and "what your build actually reads" is the most important thing to understand at this level.

**Bridge to Rung 8:** All of the caching machinery in this lesson — the dependency graph, the fan-out of invalidations, the task inputs and outputs — rests on a clean package graph. But as a monorepo grows, packages start importing from each other in ways that were not intended: a UI component reaches into a backend utility package, a shared config package grows to include runtime logic, circular chains form that the graph technically handles but that no human intended. The caching system will dutifully propagate those unintended connections into your key computations, making far more tasks invalidate together than should. Rung 8 is about enforcing explicit, documented boundaries on your packages — controlling the public surface of each package and using dependency rules to prohibit imports that violate architectural intent. A clean boundary graph makes caching faster (smaller affected sets) and the repo legible to engineers who did not build it.
