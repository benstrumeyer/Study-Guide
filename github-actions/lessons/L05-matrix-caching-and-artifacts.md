# Matrix Builds, Caching, and Artifacts: Breadth and Speed
> **Test broadly, run fast, ship deliberately**: the three workhorses of practical CI — matrices, caches, and artifacts — each solve a different problem and must not be confused with each other.

**Tier:** Intermediate  ·  **Lesson handle:** Build a matrix job that tests across multiple language versions and at least two OSes with one excluded combination, add a dependency cache keyed on the lockfile hash with a sensible restore-keys fallback, then upload a build artifact in one job and download it in a dependent job — proving cache hits on a second run and the artifact handoff across jobs.

---

## Intuition

Imagine you are a quality-control inspector at a factory that ships widgets to customers all over the world. Your job has three distinct concerns that pull in different directions.

**Breadth:** You need to verify the widget works in every environment your customers use — 110V and 220V, cold climates and hot ones, with two different adapter plugs. Testing one configuration and shipping is wishful thinking. You need a *matrix* of test environments.

**Speed:** Running a full test suite from scratch every time is slow. But between runs, most of your raw materials — the steel blanks, the rubber seals, the screws — haven't changed. If you could pick up exactly where you left off, you'd save most of the setup time. That's a *cache*: a best-effort shortcut that skips work you already did. It might be empty on your first visit to a new shelf, but it fills up fast.

**Deliberate output:** At the end of the line, you stamp a widget "APPROVED" and put it in a sealed box. That box is not a shortcut — it is the *deliverable*. You need it to survive, be traceable, and potentially travel to a different part of the factory (say, the packaging station). That's an *artifact*: a named, durable output you intend to keep and pass around.

The single most common mistake intermediate CI practitioners make is blurring these three ideas together. A cache is not an artifact. An artifact is not a cache. A matrix is neither — it's the mechanism that spins up multiple independent copies of a job so you can test against both. Keep these three concepts clean in your head and this lesson will be straightforward.

---

## What's actually happening

### Matrix strategy: fan-out, then fan-in

When you add a `strategy.matrix` block to a job, GitHub Actions does not run your job once. It runs it **N times in parallel**, once per combination of matrix values, each on its own fresh runner. The job definition is a template; the matrix is the set of variable bindings that fills it in.

```mermaid
flowchart TD
    T["Job template<br/>(one definition)"] --> M{{"strategy.matrix<br/>node-version x os"}}
    M --> J1["Job: node 18, ubuntu"]
    M --> J2["Job: node 20, ubuntu"]
    M --> J3["Job: node 22, ubuntu"]
    M --> J4["Job: node 18, windows"]
    M --> J5["Job: node 20, windows"]
    M --> J6["Job: node 22, windows"]
```
*One job definition fans out into N independent jobs, each on its own fresh runner.*

```yaml
strategy:
  matrix:
    node-version: [18, 20, 22]
    os: [ubuntu-latest, windows-latest]
```

This produces six jobs: 3 versions × 2 OSes. Each job is independent — a separate VM, a separate log, a separate green or red checkmark. If one combination fails, the rest keep running by default.

The values in a matrix are available inside the job as `${{ matrix.node-version }}` and `${{ matrix.os }}`. You use them to parameterize runner selection (`runs-on: ${{ matrix.os }}`), tool setup steps (`node-version: ${{ matrix.node-version }}`), and anything else that varies per combination.

**`include` and `exclude`**

The grid is not always what you want. Two modifier keys let you carve it up:

- `exclude` removes specific combinations from the grid. If `windows-latest` with Node 22 is not a combination you care about, or if it's known to be broken and you don't want it blocking your PR, you exclude it.
- `include` adds extra entries that are not part of the cartesian product. If you want to test one special combination — say, `ubuntu-latest` with Node 22 *and* an extra flag enabled — you can add it without cluttering the top-level matrix definition.

**`fail-fast` and `max-parallel`**

By default, `fail-fast: true`. This means: if any single combination fails, GitHub Actions cancels the remaining in-progress jobs. This is usually what you want for a PR check — one failure is enough signal, and you don't want to waste minutes on the rest.

Set `fail-fast: false` when you want to see *all* failures across the matrix. This is useful when you're debugging cross-platform issues and need to know whether the failure is universal or OS-specific.

`max-parallel` caps how many jobs from the matrix run simultaneously. The default is to run all of them in parallel up to the concurrency limits of your account. If you're on a plan with limited concurrent runners, setting `max-parallel: 3` prevents the matrix from queuing behind itself.

### Dependency caching: the mechanism

`actions/cache` works in two phases, and understanding both phases is key to understanding why cache keys matter.

**On restore (start of a run):** The action looks in GitHub's cache storage for an entry whose key exactly matches the key you specified. If found, it restores the cached directory to the path you named. If not found, it walks through your `restore-keys` list in order, doing a *prefix match*. The first prefix that matches any stored entry wins, and that entry is restored — even though it might be stale or incomplete. The step reports whether it got a cache hit or a miss.

**On save (end of a run):** If the primary key was a miss (i.e., no exact match was found), the action saves the current state of the cached directory under the primary key. If the primary key was a hit, no save happens — the cache is already fresh.

This means the lifecycle is:
1. Run starts. Restore step fires. Cache miss (or partial hit via restore-keys).
2. Your install step runs and populates the directory.
3. Run ends. Save step fires. The directory is stored under the primary key.
4. Next run starts. Restore step fires. The key matches. Cache hit. Install step is skipped or fast.

```mermaid
flowchart TD
    A["Run starts"] --> B{"Exact key match?"}
    B -- "Yes, cache hit" --> C["Restore cache"]
    B -- "No" --> D{"restore-keys prefix match?"}
    D -- "Yes, partial hit" --> E["Restore closest prior entry"]
    D -- "No, full miss" --> F["Restore nothing"]
    C --> G["Install step runs"]
    E --> G
    F --> G
    G --> H["Run ends"]
    H --> I{"Was primary key a hit?"}
    I -- "Yes" --> J["No save, already fresh"]
    I -- "No" --> K["Save directory under primary key"]
```
*A hit skips the save; only a miss (full or partial) writes a fresh entry under the primary key.*

**What makes a good cache key**

A cache key needs two properties that are in tension:

- **Specific enough** that it only hits when the cache content is actually correct for this run. If your key is just `npm-cache`, you'll restore a cache from a different branch with different dependencies, then wonder why your build is broken.
- **Stable enough** that it actually hits on the second run. If your key includes a timestamp, you'll miss every time and the cache is useless.

The canonical pattern for dependency caches keys on the *lockfile hash*:

```
${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
```

Breaking this down:
- `runner.os` scopes the cache to the OS, because a macOS npm cache cannot be used on Windows.
- `npm` is a human-readable namespace so you can tell your different caches apart.
- `hashFiles('**/package-lock.json')` produces a stable fingerprint of the lockfile. It changes if and only if dependencies change, which is exactly when you need a fresh cache.

**`restore-keys` as a fallback**

If the lockfile changed (a dependency was added or removed), the primary key will miss. Without a fallback, you'd restore nothing and reinstall everything from scratch. With `restore-keys`:

```yaml
restore-keys: |
  ${{ runner.os }}-npm-
```

You get the most recent cache for this OS and tool, even if the lockfile is different. The install step still runs, but it downloads only the *delta* — the packages that changed — which is almost always much faster than a full reinstall. This is the whole point of restore-keys: a graceful degradation from "exact hit" to "close enough."

### Artifacts: the mechanism

`actions/upload-artifact` and `actions/download-artifact` are the two sides of a deliberate handoff.

**Upload** takes a name and a path (or glob) and stores the matching files in GitHub's artifact storage, scoped to the current workflow run. The files survive the end of the job and are available for the rest of the run's lifetime (and for a configurable retention period afterward — check current docs for defaults).

**Download** (in a later job) takes the same name and retrieves the files, placing them in the working directory or a path you specify. If the downloading job has a `needs:` dependency on the uploading job, you are guaranteed the artifact exists before the download starts.

```mermaid
sequenceDiagram
    participant Build as build job
    participant Store as Artifact storage
    participant Deploy as deploy job

    Build->>Store: upload-artifact, name production-build
    Note over Build,Deploy: needs, build guarantees ordering
    Deploy->>Store: download-artifact, name production-build
    Store-->>Deploy: files placed in dist/
```
*The `needs:` edge is what guarantees the artifact exists before the download is attempted.*

The critical distinction:

| | Cache | Artifact |
|---|---|---|
| Purpose | Speed optimization | Deliberate output |
| Scope | Across runs (and branches, with conditions) | Within the current run |
| On miss | Degraded but functional run | Job fails if download required |
| Eviction | Managed by GitHub (LRU, size limits) | After retention period, then gone |
| Intended consumer | The same job on a later run | A different job, or a human downloading from the UI |

Caches are ephemeral shortcuts. Artifacts are outputs you decided to keep.

---

## The workflow (copy this)

Here is the procedure to build the complete artifact for this lesson. Work through it step by step.

**1. Create the workflow file**

In your repository, create `.github/workflows/matrix-cache-artifact.yml`. This is where the entire workflow lives.

**2. Define the trigger**

```yaml
on:
  push:
    branches: [main]
  pull_request:
```

This fires on every push to main and on every PR. It's the standard dual trigger for CI.

**3. Write the test job with a matrix**

```yaml
jobs:
  test:
    name: Test (Node ${{ matrix.node-version }} / ${{ matrix.os }})
    runs-on: ${{ matrix.os }}

    strategy:
      fail-fast: false
      matrix:
        node-version: [18, 20, 22]
        os: [ubuntu-latest, windows-latest]
        exclude:
          - os: windows-latest
            node-version: 22
```

Note what this produces:
- Six combinations minus one excluded = five jobs.
- `fail-fast: false` so all five run to completion even if one fails — useful while you're learning cross-platform behavior.
- The job name uses matrix variables so each job has a readable label in the UI.

**4. Add a cache step before your install step**

```yaml
    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Cache npm dependencies
        uses: actions/cache@v4
        id: npm-cache
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-npm-

      - name: Install dependencies
        run: npm ci
```

The `id: npm-cache` line is optional but useful — it lets you reference `steps.npm-cache.outputs.cache-hit` in a later step if you want to log or conditionally skip work. The `path` here is the npm global cache directory. On Ubuntu this is `~/.npm`; on Windows it resolves similarly. (Verify with `npm config get cache` if you need to be certain for your environment.)

**5. Add a run step**

```yaml
      - name: Run tests
        run: npm test
```

That's the whole test job. The matrix handles the rest.

**6. Write the build job**

This job runs after the test matrix completes, builds a production artifact, and uploads it.

```yaml
  build:
    name: Build
    runs-on: ubuntu-latest
    needs: test

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Cache npm dependencies
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-npm-

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: production-build
          path: dist/
          retention-days: 7
```

`needs: test` means this job only starts after *all* test matrix jobs have passed. If any matrix combination failed, this job is skipped. The artifact is named `production-build` and stored for seven days (adjust to your project's needs; check current docs for the default).

**7. Write the deploy job**

This job downloads the artifact and simulates a deploy. In a real pipeline, this is where you'd push to a host or copy files to a server.

```yaml
  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: production-build
          path: dist/

      - name: Show artifact contents
        run: ls -R dist/

      - name: Simulate deploy
        run: echo "Deploying dist/ to production..."
```

Notice: this job does *not* need `actions/checkout` or `npm ci`. It only needs the artifact. That's the whole point — the build happened once in `build`, the artifact was preserved, and `deploy` consumes it without repeating the work.

**8. Commit and push**

Push this to a branch and open a PR. Watch the Actions tab. You should see:
- Five matrix jobs run in parallel under `test`.
- The `build` job appears after all five complete.
- The `deploy` job appears after `build`.
- On the second push (even a trivial commit), the matrix jobs should show cache hits and install faster.

---

## Produce the artifact

Here is the complete workflow file to copy into `.github/workflows/matrix-cache-artifact.yml`:

```yaml
name: Matrix, Cache, and Artifact Demo

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    name: Test (Node ${{ matrix.node-version }} / ${{ matrix.os }})
    runs-on: ${{ matrix.os }}

    strategy:
      fail-fast: false
      matrix:
        node-version: [18, 20, 22]
        os: [ubuntu-latest, windows-latest]
        exclude:
          - os: windows-latest
            node-version: 22

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Cache npm dependencies
        uses: actions/cache@v4
        id: npm-cache
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-npm-

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

  build:
    name: Build
    runs-on: ubuntu-latest
    needs: test

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Cache npm dependencies
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-npm-

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: production-build
          path: dist/
          retention-days: 7

  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: production-build
          path: dist/

      - name: Show artifact contents
        run: ls -R dist/

      - name: Simulate deploy
        run: echo "Deploying dist/ to production..."
```

**Proof points to verify**

After the first run completes:

1. **Matrix shape:** In the Actions UI, the `test` job should show five checkmarks (six combinations minus the excluded one). Each has a distinct name like "Test (Node 18 / ubuntu-latest)".

2. **Cache miss on first run:** Click into one of the test jobs and expand the "Cache npm dependencies" step. It should say something like "Cache miss" or "Cache not found." The install step runs fully.

3. **Cache hit on second run:** Push a trivial change (add a blank line to README). The matrix fires again. This time the cache step says "Cache hit." The install step either skips or runs dramatically faster.

4. **Artifact handoff:** In the `build` job, expand "Upload build artifact." It should show the files uploaded. In the `deploy` job, "Download build artifact" retrieves them. The `ls -R dist/` step proves the files are there without a checkout or build step.

5. **Excluded combination absent:** Confirm there is no "Test (Node 22 / windows-latest)" job anywhere in the run.

---

## Pitfalls

**Pitfall 1: Caching the wrong path**

The `path` in your cache step must match where the tool actually stores packages. For npm, the *global cache* (`~/.npm`) is the right target — it's what `npm ci` reads from. If you cache `node_modules` directly, you'll run into cross-OS compatibility problems (native binaries compiled for Linux won't work on Windows) and you'll also cache devDependencies that shouldn't cross environments.

Fix: Use the tool's own cache directory, not your project's install target. For pip it's `~/.cache/pip`, for Maven it's `~/.m2/repository`, for Go it's `~/go/pkg/mod`. When in doubt, run the tool with verbose output locally and look for "cache dir" in the output.

**Pitfall 2: A cache key that's too broad**

Using `key: npm-cache` means every branch, every OS, and every dependency set will try to share the same cache entry. You'll restore stale caches and get mysterious failures.

Fix: Always include `runner.os` in the key. Always include the lockfile hash or an equivalent fingerprint. The pattern `${{ runner.os }}-<tool>-${{ hashFiles('**/lockfile') }}` is the standard for a reason.

**Pitfall 3: A cache key that's too specific**

Using `key: ${{ runner.os }}-npm-${{ github.sha }}` means every commit gets a unique key and the cache never hits.

Fix: The key should fingerprint the *inputs to the install step* (the lockfile), not the run itself. The git SHA belongs in artifact names, not cache keys.

**Pitfall 4: Treating an artifact as a cache**

An artifact is not a speed optimization — it's a deliberate output. If you upload your `node_modules` as an artifact so you can download it in a later job instead of running `npm ci`, you're doing two things wrong: artifacts count against your storage quota and have a retention period; and you're coupling jobs to each other's install state, which creates fragility.

Fix: Use `actions/cache` for speed. Use `actions/upload-artifact` for outputs you need to keep, audit, or pass between jobs as a *product of work* (a compiled binary, a test report, a dist folder). Ask yourself: "Would I be sad if this vanished tomorrow?" If yes, artifact. If no, cache.

**Pitfall 5: `fail-fast: true` hiding cross-platform bugs**

The default `fail-fast: true` cancels remaining matrix jobs when one fails. If your Ubuntu jobs finish first and fail, you'll never learn whether Windows also fails.

Fix: During active cross-platform debugging, set `fail-fast: false`. In a stable pipeline where you just want fast feedback, the default is fine. Make the choice intentionally.

**Pitfall 6: `needs: test` waiting for the slowest matrix job**

When you write `needs: test`, Actions waits for *every* job in the `test` matrix to succeed. If your Windows build is consistently twice as slow as Linux, your overall pipeline is gated by Windows. This is often the right tradeoff (you need all platforms to pass), but it's worth knowing so you're not surprised.

Fix: If you only want to gate the build on a subset of the matrix, consider splitting the matrix into two jobs — a fast "smoke test" matrix and a slower "extended" matrix — and only needing the fast one for the build gate.

**Pitfall 7: Hardcoding a language version in the build job**

If your test matrix tests Node 18, 20, and 22, but your build job hardcodes Node 18, you might build with a version that your tests show is problematic.

Fix: Pick a specific version in the build job deliberately and comment why. Typically this is your LTS version. The matrix's job is coverage; the build job's job is producing the production artifact under known conditions.

**Pitfall 8: Forgetting `needs:` on the download job**

If your `deploy` job does not have `needs: build`, it may try to run before the artifact exists, and the download step will fail with a confusing "artifact not found" error.

Fix: Always put `needs: <upload-job>` on any job that downloads an artifact. The dependency graph is how you guarantee ordering.

**Pitfall 9: OS path differences breaking cache paths**

`~/.npm` resolves correctly on Linux and macOS. On Windows runners, it also resolves (Actions handles this), but native binary packages in `node_modules` are OS-specific. If you cache `node_modules` instead of the tool cache, and then try to use that cache on a different OS, you'll get binary compatibility failures.

Fix: Cache the tool's download cache, not the installed modules. Let `npm ci` do the install; it's fast when the cache hits.

---

## Terms used

**Matrix strategy (`strategy.matrix`):** A YAML block that causes a job to be instantiated once per combination of matrix values, each as a separate independent job running on its own runner.

**Matrix variable:** A key defined in the `matrix` block, accessible inside the job as `${{ matrix.<key> }}`. Used to parameterize `runs-on`, tool setup steps, and anything else that varies per combination.

**`exclude`:** A list of specific matrix combinations to remove from the cartesian product. Combinations in the exclude list are never scheduled.

**`include`:** A list of extra matrix entries to add, beyond those in the cartesian product. Used to add special combinations with unique properties.

**`fail-fast`:** A matrix-level boolean (default: `true`). When true, a failure in any matrix job causes GitHub Actions to cancel remaining in-progress matrix jobs for that workflow run.

**`max-parallel`:** A matrix-level integer that caps the number of matrix jobs running simultaneously. Defaults to the account's concurrency limit.

**`actions/cache`:** The official action for caching arbitrary filesystem paths across workflow runs. Uses a primary `key` for exact matching and `restore-keys` for prefix-based fallback.

**Cache key:** A string that uniquely identifies a cache entry. A good cache key changes if and only if the cached content should change — typically by incorporating a lockfile hash.

**Cache hit:** When the restore step finds an entry whose key exactly matches the primary key. The cached directory is restored and no new save happens at the end of the run.

**Cache miss:** When no entry matches the primary key. The restore step falls through to `restore-keys` (partial hit) or restores nothing (full miss). At the end of a successful run, the directory is saved under the primary key.

**`restore-keys`:** A list of key prefixes tried in order when the primary key misses. The first prefix that matches any stored entry wins. Provides graceful degradation when the lockfile changes.

**`hashFiles()`:** A built-in Actions expression function that produces a stable hash of one or more files (supports glob patterns). Used in cache keys to fingerprint dependency files.

**`actions/upload-artifact`:** The official action for storing files from a job as a named artifact, scoped to the current workflow run. Uploaded files persist past the end of the job.

**`actions/download-artifact`:** The official action for retrieving a named artifact (uploaded earlier in the same run) into a job's filesystem.

**Artifact:** A named, durable file output from a workflow run. Intended for consumption by downstream jobs or by humans (via the Actions UI download). Distinct from a cache.

**Retention period:** How long an artifact is kept before GitHub automatically deletes it. Configurable per upload with `retention-days`. Check current documentation for the defaults and maximum.

**Cache scope:** The visibility boundary of a cache entry. Caches are visible to the branch that created them and to the default branch, but not across unrelated branches. A PR branch can read the base branch's cache but cannot write back to it (to prevent cache poisoning from forks).

**Cache eviction:** GitHub's process for removing old cache entries when storage limits are reached. Uses a least-recently-used (LRU) policy. Individual entries older than a rolling window without a hit are also eligible for eviction. Check current docs for the specific limits.

---

## Going deeper

This lesson introduced the three mechanical workhorses of practical CI. You now know how to test broadly with matrices, make repeat runs fast with caches, and pass deliberate outputs between jobs with artifacts.

The natural question that emerges is: *what can touch these things, and who is allowed to do what?* A matrix job that deploys to production should require secrets. An artifact containing a signed binary should come from a trusted job, not a fork. The build job that uploads to a cloud provider shouldn't need a permanent credential at all.

That's the subject of **L06 — Secrets, the GITHUB_TOKEN, and Least-Privilege Permissions**: how secrets reach a workflow, how the built-in GITHUB_TOKEN works, why fork-triggered runs are deliberately starved of secrets, and how to scope the token down to exactly what a given job needs. It's the first hardening rung, and it's where CI stops being just "fast" and starts being "trustworthy."

Before moving on, make sure you can answer these questions from this lesson:

1. Your matrix has 3 versions × 3 OSes. You exclude 2 combinations and include 1 extra. How many jobs run?
2. Your primary cache key misses because you added a new dependency. What does Actions do with `restore-keys` set, and what does it do without them?
3. A colleague suggests uploading `node_modules` as an artifact to skip `npm ci` in every downstream job. Why is this a bad idea compared to caching `~/.npm`?
4. Job B needs the output of Job A. You want B to fail clearly if A's upload never happened. What do you write?

If you can answer all four cleanly, you're ready for L06.
