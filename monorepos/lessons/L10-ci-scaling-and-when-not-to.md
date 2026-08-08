# L10: CI Strategy, Scaling, and When a Monorepo Is the Wrong Call

> **The master conductor's discipline**: Build only what changed, share a remote cache so nothing any machine built is rebuilt, shard the rest across parallel runners — and be honest enough to know which pieces shouldn't be played by this orchestra at all.

**Tier:** Master  ·  **Lesson handle:** A written CI + scaling strategy document for a concrete repo (affected set + remote cache + sharding + a new-package generator) that includes an explicit section on when you would recommend NOT using a monorepo.

---

## Intuition

Picture a symphony orchestra preparing for opening night. The full score is hundreds of pages — strings, brass, woodwinds, percussion, each section with its own part. A bad conductor calls everyone to the stage and runs the entire piece from bar one every time a single oboe player wants to check their entrance in the third movement. Four hours of everyone's time, wasted, for thirty seconds of useful work.

A master conductor does something different. They know the score as a dependency graph. The oboe change only affects the woodwind section's rehearsal, and maybe one transition where the strings enter after them. So they call woodwinds and the relevant string players, nobody else. If the brass ran this passage perfectly yesterday and nothing has changed for them, they don't come in at all — that performance is already in the vault. And if the whole orchestra really does need to rehearse, the conductor splits the work: strings in the east hall, brass in the west, percussion in the loading dock, all in parallel, reconvening when each section is done.

That vault — the repository of past performances the ensemble can replay without replaying — is your remote cache. The process of computing which players are affected is your affected set calculation. Running sections in parallel halls is sharding. And the conductor's score notation system, which makes every new section of the orchestra set up their music stands the same way, is your generator.

The last thing a master conductor knows is when a piece is wrong for the orchestra. Not every composition belongs to every ensemble. A monorepo is not a universal truth. It is a tool with a specific shape of problem it solves well. This lesson is about mastering the tool — and about having the judgment to put it down.

---

## What's Actually Happening

### The CI Pipeline in Three Acts

When a pull request opens, your CI system needs to answer one question: "What work must be done to have confidence this change is safe to merge?" In a monorepo, that question decomposes into a pipeline with three distinct acts.

**Act One: Compute the affected set.** Your task orchestrator — Turborepo, Nx, or a script built on top of the package graph — compares the changed files in the PR against the dependency graph. It walks from every touched package upward through the graph to every package that depends on it (directly or transitively), collecting every package whose output could conceivably have changed. This is the affected set. The key input is the git base ref — usually the merge-base between the PR branch and main — and the changed files since that point. Anything not in the affected set is left entirely alone.

The graph traversal is the reason the fan-out from shared libraries hurts so much in a monorepo. If you have a `@company/design-tokens` package that every other package imports, touching it makes every other package "affected." This is not a flaw in the tool — it is the honest answer. The coupling you encoded in the graph is real. The tools are just making it visible at CI time instead of hiding it.

**Act Two: Resolve the remote cache.** Before running a single task, your orchestrator asks the remote cache: "Do I already have a valid result for this task, given its exact inputs?" The cache key is a content hash computed from the task's declared inputs — source files, configuration, environment variables you listed, and the cache keys of upstream tasks that fed into it. If the cache holds a hit, the orchestrator restores the outputs (build artifacts, test results, coverage reports) and records a cache hit. No computation happens. The machine that ran this task yesterday — whether it was a developer's laptop or a CI runner from a different PR — has already done the work.

This is the compounding win that most teams underestimate. The first time you run your full affected set on a given code state, you pay the full cost. Every subsequent run that touches the same code state (re-running CI, running the same task on a different machine, a developer checking out the branch) pays almost nothing. The remote cache turns CI from a machine-local operation into a shared ledger of already-proven results.

**Act Three: Shard remaining work.** After resolving cache hits, you have a residual set — tasks that are genuinely new and must be computed. If that residual is large enough to matter, you split it across parallel runners. Runner 1 gets tasks 1 through N/3, runner 2 gets N/3 through 2N/3, runner 3 gets the rest. All runners execute in parallel. Your CI pipeline gathers results when all are complete.

```mermaid
flowchart TD
  A["PR opens"] --> B["Act 1: compute affected set from base ref"]
  B --> C["Act 2: check remote cache for each affected task"]
  C -->|Hit| D["Restore artifacts, skip execution"]
  C -->|Miss| E["Act 3: shard remaining tasks across runners"]
  E --> F["Run, then store new cache entries"]
```

*Affected-set computation narrows the work, the cache skips what's already proven, and sharding parallelizes whatever is genuinely left.*

The key insight about sharding is that it compounds with caching, not instead of it. Sharding alone, without a remote cache, means that if you re-run CI (because a flaky test failed), all three runners repeat all their work. Caching alone, without sharding, means that uncached work runs serially on one machine. Together, they minimize both the time-to-result on first run (sharding) and the time-to-result on re-run (caching). Teams that add one without the other are leaving the most significant win on the table.

### Balancing Shards

Naive sharding divides the task list by count: runner 1 gets the first third, runner 2 the middle, runner 3 the last. This is wrong. Some tasks take thirty seconds. Some take twelve minutes. A count-balanced split can put ten slow tasks on one runner and fifty fast tasks split across the other two, resulting in a long tail that holds up the entire pipeline.

Better sharding strategies use historical timing data to produce time-balanced shards: each runner gets roughly equal estimated wall-clock work. Both Nx and Turborepo, in their cloud/hosted variants, track task timing and can produce time-aware distributions. If you are building your own sharding logic, you need to maintain a timing database and feed it into your shard-assignment algorithm. The goal is that all runners finish at roughly the same time, eliminating the long tail.

A practical approximation for teams without timing data: sort tasks by an estimated cost proxy (number of source files, or just package size in bytes) and interleave them across shards rather than partitioning sequentially. This produces roughly balanced shards without requiring historical data.

A GitHub Actions matrix is the common way to fan a sharded run across parallel runners:

```yaml
strategy:
  matrix:
    shard: [1, 2, 3, 4]
steps:
  - run: npx nx affected -t test --base=origin/main --parallel=3 \
      --shard=${{ matrix.shard }}/${{ strategy.job-total }}
```

Each matrix job runs on its own runner and claims one slice of the affected set; the results are gathered once all jobs report back.

### Generators and the Consistency Problem

Every monorepo that grows without generators eventually develops drift. Package A was created before your team adopted shared ESLint config, so it has its own. Package B was created by someone who didn't know about the shared tsconfig base, so it has a copy of the full configuration. Package C has no boundary tags because nobody wrote down that packages need them. Package D's test setup uses a different test runner than everything else because it was created during a migration that nobody finished.

Six months in, you have forty packages and maybe twelve distinct configuration patterns. New engineers copy the nearest package when they need a new one, which propagates whatever drift was in that neighbor. Enforcing standards becomes archaelogy.

Generators — Nx generators, Turborepo's upcoming scaffolding support, or plain scripts that template a directory structure — solve this by making the happy path the only path. When you run `nx generate @company/tools:library --name=payments`, the generator creates the package directory, writes a correctly structured `package.json` with the right name convention, links in the correct `tsconfig` that extends the base, creates the `project.json` (or adds the entry to `turbo.json`), applies the correct boundary tags for the declared scope, and registers any CI-level configuration the new package needs. The engineer starting a new package cannot accidentally skip any of these steps because the generator does them all.

The generator is a living contract between the team and the repo shape. When you update a standard — changing the base tsconfig, adding a new required tag category, switching test runners — you update the generator, and every future package gets the new standard automatically. You can also write a migration script that retrofits existing packages, but the generator makes the retrofix a one-time event rather than a permanent vigilance burden.

The deepest purpose of generators is not saving keystrokes. It is making conventions enforeable by construction rather than by code review. A reviewer cannot catch what they don't know to look for. A generator never forgets.

### Repo Conventions: What Generators Enforce

Generators are only as good as the conventions they encode. Before writing your generator, you need to have made decisions about:

**Naming.** Package names follow a scheme: `@company/scope-name` where scope is `ui`, `data`, `util`, `feature`, or `infra`. Folder paths match: `packages/ui/button`, `packages/data/payments`. Names are kebab-case. Nobody debates this because the generator enforces it.

**Base configurations.** There is a single root-level `tsconfig.base.json` that all packages extend. There is a shared ESLint config package that all packages reference. There is a shared Prettier config. Packages do not copy these files — they reference them. When the base changes, all packages pick it up automatically.

**Folder layout.** Every package has `src/`, a single `index.ts` barrel or an explicit `exports` field in `package.json`, a `tsconfig.json`, and a test colocation pattern. No exceptions.

**Boundary tags.** Every package declares its scope tag and type tag (e.g., `scope:payments`, `type:util`). Dependency constraint rules say that `type:app` can depend on anything, `type:feature` can depend on `type:data` or `type:util` but not another `type:feature` in a different scope, and `type:util` cannot depend on `type:feature`. These rules are checked by the Nx module boundary linter or equivalent.

These conventions are not busywork. They are what makes the repo navigable by someone who has never seen a particular package before. The conventions create a predictable shape; the generator makes the shape automatic; the boundary rules make violations visible before they reach main.

### The Scaling Story, Told Honestly

At some repo size, things that were fast become slow. The honest enumeration of what breaks down, in rough order of when you feel it:

**Install time.** A single lockfile and a single `node_modules` is elegant when you have twenty packages and a few hundred dependencies. At a few hundred packages with thousands of dependencies, install time on cold CI runners can dominate your pipeline. Caching `node_modules` (or `.pnpm-store`) across CI runs helps. Switching to pnpm if you haven't already helps more, because the content-addressed store deduplicates across packages aggressively and its symlinked layout installs faster at scale.

**Graph computation time.** Computing the dependency graph and the affected set requires reading every package manifest and building the DAG in memory. At hundreds of packages this is still fast — well under a second for most orchestrators. At thousands of packages, the daemon that Nx runs to keep the graph warm becomes important. But most JS monorepos are nowhere near the scale where graph computation itself is the bottleneck.

**CI minutes.** Even with affected + cache + sharding, a repo with hundreds of packages and active development will have CI bills that are meaningful. The mitigation is honest: the more you invest in good cache hit rates (declaring accurate inputs and outputs, removing non-determinism from builds) and the more you balance shards, the lower your CI spend. There is no free lunch at scale; the tools just make the lunch cheaper.

**VCS performance.** Git starts to feel sluggish when a repo has very large numbers of files or a very long history. `git status`, `git log`, and especially operations that touch the working tree (checkout, merge) slow down. Shallow clones in CI (fetching only recent history rather than the full graph) help significantly. Sparse checkout — fetching only the parts of the working tree you need — is available in Git and can dramatically reduce checkout time for enormous repos, but it requires careful configuration and is not trivially compatible with all monorepo tooling.

**The Bazel tier.** At a genuinely large scale — think repositories with thousands of packages, large generated artifacts, polyglot builds, or teams of hundreds of engineers — JavaScript-native tools like Turborepo and Nx are not designed for what you need. Bazel (and its cousins Buck2, Please, Pants) operate at a different level of abstraction. They offer fine-grained, file-level caching rather than task-level caching. They support remote execution, meaning build steps actually run on a distributed build farm rather than just sharing cached outputs. They handle polyglot builds (TypeScript, Go, Python, Java, Rust) under one graph. They have been designed, from the beginning, for the operational concerns of a very large engineering organization.

This is important to say plainly: most JavaScript teams will never need Bazel. A startup with five engineers, or a mid-size product org with fifty, who reaches for Bazel because they read that large tech companies use it is making a mistake. Bazel has a steep learning curve, requires significant infrastructure investment, and introduces operational complexity that a small team cannot afford. The right time to evaluate Bazel is when you have exhausted what your JS-native orchestrator can do, your CI costs are a significant organizational concern, and you have the engineering capacity to operate the tooling. That is a high bar.

Reach for the next tool only when the current tool's ceiling is clearly visible and your situation is clearly past it. Not before.

### When a Monorepo Is the Wrong Call

This is the part of the monorepo conversation that most tooling advocates leave out. The honest answer is that a monorepo is not always the right call. Here are the conditions under which you should resist one or walk away from one:

**Loosely coupled teams with genuinely independent domains.** A monorepo's core value proposition is tight coordination across a shared dependency graph. If your organization has two teams building genuinely separate products — different business domains, separate user surfaces, no shared library layer, incidentally related only because they are owned by the same company — a monorepo couples them without giving them the coupling benefit. They share CI infrastructure, merge conflicts in root-level config files, upgrade churn in shared tooling, and organizational overhead, while gaining almost nothing they couldn't get from a well-documented internal package registry.

**Independent release cadences.** If Team A ships continuously to production on a daily cycle and Team B ships a firmware artifact on a quarterly hardware cycle, putting them in the same monorepo means Team B is always being asked to keep up with Team A's changes to shared tooling, linting rules, and base configs. The cost of that maintenance falls on Team B as pure tooling tax, with no release benefit in return. Independent repos let each team own their release cycle cleanly.

**When the tooling tax exceeds the integration benefit.** A monorepo's overhead is real: root-level config maintenance, generator authoring, cache infrastructure, the learning curve for new engineers, and the complexity of explaining why `npm install` at the root does something different than inside a package. For a small team early in a product's life, these costs can easily outweigh the benefits of co-location. Two or three developers building a single product probably don't need a monorepo. They need shipping velocity. Add the monorepo when the coordination problems it solves actually exist.

**Org and ownership boundaries that fight the repo.** A monorepo creates shared ownership pressure. When any engineer can open a PR that touches any package, code review processes, release gates, and incident responsibility all need to account for cross-team changes. In organizations with strong autonomous team ownership — where Team A genuinely should not be in Team B's codebase without a formal process — a shared repo creates friction with that organizational structure. The tooling (CODEOWNERS files, branch protections, required reviewers) can partially enforce ownership, but it fights the grain of the repo. If your organizational design says "teams own their services independently," the monorepo is working against your org, not with it.

**When you don't yet have the discipline to maintain it.** A monorepo without generators, without boundary rules, without consistent conventions becomes a liability faster than a polyrepo does. In a polyrepo, drift stays bounded to one repo. In a monorepo, drift is contagious — a bad pattern in one package is a template that gets copied into ten new ones. If your team doesn't have the bandwidth to maintain generators, enforce conventions, and tend the graph, you will end up with a monorepo that is strictly worse than separate repos: all the coupling of a monorepo, with none of the coordination tooling that makes coupling manageable.

### Migration in Both Directions

**Polyrepo to monorepo.** The mechanical steps are: import each repo into the monorepo with `git subtree add` or a dedicated migration tool, preserving commit history (losing history destroys `git blame` and archaeological debugging — don't do it). Then: fix phantom dependencies that were hidden by each repo's node_modules, declare explicit workspace links, add orchestration config for each package, wire the affected logic, and assign boundary tags. Do this incrementally — import one package at a time and verify the CI pipeline works before importing the next. The temptation to do it all in an atomic commit is understandable but wrong; a single massive import makes rollback and debugging very difficult.

**Monorepo to split.** Extracting a package from a monorepo with history intact uses `git filter-repo` or `git subtree split`. The extracted repo carries the full commit history of just that package's files. What you lose is cross-package commits — a single commit that touched both the extracted package and other packages in the monorepo will appear, in the extracted repo, as if it only touched the extracted package. This is usually acceptable. What you gain is a clean, independently versioned, independently deployable artifact. Do the extraction only after you have audited and cleaned the package boundary: if the package has phantom dependencies on monorepo internals, they will break after extraction. Fix the boundary first, then extract.

Both migrations are recoverable and can be done incrementally with eyes open. Neither should be done in panic in response to a crisis. Make the decision deliberately, execute it with a plan, and test the result before decommissioning the old shape.

### A Decision Framework

The decision between monorepo, polyrepo, and hybrid (a small number of monorepos, each scoping a coherent set of packages) comes down to four variables:

**Coupling:** Do the packages share a dependency graph where a change in one frequently necessitates changes in others? High coupling favors monorepo.

**Cadence:** Do the packages release together, or are they on independent cycles? Shared cadence strongly favors monorepo. Truly independent cadences disfavor it.

**Team shape:** Does one team own the whole codebase, or do multiple autonomous teams own separate domains? One team favors monorepo. Autonomous multi-team org with strong ownership boundaries favors polyrepo or bounded monorepos per team.

**Tooling capacity:** Does your team have the bandwidth to maintain generators, conventions, and cache infrastructure? Tooling investment is a prerequisite, not a bonus feature. Without it, the monorepo degrades.

A rough mapping:

| Coupling | Cadence | Team shape | Tooling capacity | Recommendation |
|---|---|---|---|---|
| High | Shared | Single or tightly coordinated | Available | Monorepo |
| High | Mixed | Multiple teams with shared layer | Available | Monorepo with strict boundaries |
| Low | Independent | Autonomous teams | Limited | Polyrepo |
| Low | Independent | Autonomous teams | Available | Polyrepo (tooling won't save low-coupling) |
| High | Independent | Autonomous teams | Available | Hybrid (one monorepo per team, shared internal registry) |

The table is a heuristic, not a formula. The real answer always requires understanding the specific team's dynamics, the maturity of the codebase, and the honest cost of the tooling.

### Verification Discipline

This ecosystem moves fast. Turborepo's configuration schema has changed between major versions. Nx's project inference has evolved significantly. Sharding configuration flags, cache invalidation semantics, generator APIs — all of these are moving targets. A pattern that was correct for Turborepo 1.x may not be correct for Turborepo 2.x. Nx 15 behaved differently from Nx 17 in meaningful ways.

The implication for you as a practitioner: do not rely on memory for specific flags, specific configuration keys, or specific version defaults. When you are writing a new CI pipeline or updating an existing one, open the docs for your specific tool at its current version and verify the flags you are using, the defaults you are assuming, and the configuration keys you are writing. This is not laziness — this is the discipline of working in a fast-moving ecosystem without introducing silent regressions from outdated mental models.

The same discipline applies to everything in this lesson. The scaling story is qualitative. The sharding tradeoffs are structural. The decision framework is durable. But the specific API call you write in `turbo.json` or `nx.json` to configure sharding or affected computation — check the current docs before committing it to main.

---

## The Workflow (Copy This)

This is a concrete sequence for designing a CI + scaling strategy for a monorepo from scratch. Run through it in order.

**Step 1: Map the graph and identify your fan-out bottlenecks.**
Before writing any CI config, run your task orchestrator's graph visualization and find the packages with the most downstream dependents. These are your "blast-radius packages" — the ones where a change triggers the longest affected set. Document them. Your cache strategy needs to be strongest here, because cache misses on these packages are the most expensive.

**Step 2: Establish your affected baseline.**
Configure your CI system to pass the PR base ref to your orchestrator. For Turborepo this means `--filter=...[origin/main]`. For Nx this means `--base=origin/main --head=HEAD`. Verify that your CI provider's shallow clone fetches enough history to compute the merge-base reliably — some providers default to a depth that makes this fail silently, producing a full-repo build instead of an affected build. Check your provider's docs for the minimum fetch depth required by your orchestrator.

**Step 3: Configure your remote cache.**
Set up your remote cache provider — Nx Cloud, Turborepo Remote Cache (self-hosted or vendor-hosted), or an alternative cache backend your orchestrator supports. Configure the cache read/write tokens in your CI environment as secrets. Verify that cache hits are actually occurring after the first run by checking your orchestrator's run summary output. A common mistake is configuring the cache token as a write token only, so CI can write to the cache but local developers cannot read from it — or vice versa.

**Step 4: Audit your task inputs and outputs.**
A cache miss on a task that should have hit is almost always caused by undeclared non-determinism in inputs. Run your tasks twice on the same commit and compare the cache keys. If they differ, you have something in your inputs — an environment variable, a timestamp injected by a script, a file outside the declared glob pattern — that varies between runs. Find it and either declare it as an explicit input (so the cache key is stable but different when the value changes) or remove the non-determinism from the build.

**Step 5: Add sharding for remaining uncached work.**
After establishing a healthy cache hit rate, add sharding for residual work. Configure your CI pipeline to spin up N parallel runners and distribute the affected task set across them. If your orchestrator has time-aware sharding, enable it and let it balance based on historical timing. If not, sort tasks by a cost proxy and interleave. Verify that all runners are finishing at roughly similar times — if one consistently finishes much later than the others, your sharding is imbalanced.

**Step 6: Write your package generator.**
Define your package conventions first in a written document (or in this strategy doc you are writing). Then build a generator that encodes every convention: directory structure, package naming, tsconfig inheritance, boundary tags, and CI wiring. Run the generator to create a test package and verify that CI picks it up correctly, runs its tasks in topological order, and caches its outputs correctly. Treat the generator output as a first-class artifact — it is the definition of what a correct package looks like in this repo.

**Step 7: Set your scaling watch-list.**
Identify the metrics you will monitor as the repo grows: CI wall-clock time (per pipeline run, trended over time), cache hit rate (anything below 70-80% on a warm cache is a signal to investigate), install time (track cold and warm), and graph computation time (your orchestrator should report this). Set qualitative thresholds at which you will revisit the strategy: "if CI wall-clock exceeds X minutes even with full cache, we revisit sharding configuration." "If install time exceeds Y minutes on cold CI, we investigate caching the package store." You do not need precise numbers upfront — you need the habit of watching the metrics.

**Step 8: Write the 'when NOT to monorepo' conditions for this specific repo.**
In your strategy document, write down the conditions that would cause you to recommend splitting this monorepo or extracting a package. Be specific to your context: "if Team X acquires full autonomous ownership of the payments domain and their release cadence decouples from ours, we should evaluate extracting payments to its own repo." "If the shared design-tokens package reaches a stable API and teams stop co-evolving it, the cost of keeping it in the monorepo may exceed the benefit." Having these written down makes the future decision a planned evaluation rather than a panicked reaction.

---

## Produce the Artifact

Below is the template for your CI + scaling strategy document. Fill in the bracketed sections with your repo's specifics.

```markdown
# [Repo Name] — Monorepo CI & Scaling Strategy

## Repo Overview
- **Packages:** [N packages across M scopes]
- **Package manager:** [pnpm / npm / yarn] with workspaces
- **Task orchestrator:** [Turborepo / Nx] version [X]
- **CI provider:** [GitHub Actions / GitLab CI / etc.]

## 1. Affected-Only Builds

All CI tasks run against the affected set computed from the PR merge-base.

**Configuration:**
- Base ref: `origin/main` (or target branch for the PR)
- Orchestrator flag: `[your flag, e.g., --filter=...[origin/main] or --base=origin/main]`
- Fetch depth: [minimum depth required, verify against current orchestrator docs]

**Known blast-radius packages** (changes here affect the most downstream packages):
- `[package-name]` — [N downstream dependents]
- `[package-name]` — [N downstream dependents]

## 2. Remote Cache

All task outputs are cached remotely. Cache keys are content-hashed from declared inputs.

**Provider:** [Nx Cloud / Turborepo Remote Cache / other]
**Scope:** Read/write for CI; read-only for contributors without write access
**Cache key inputs per package:** source files under `src/`, `package.json`, `tsconfig.json`, upstream task cache keys

**Non-determinism audit:**
- [Any env vars that must be included as explicit inputs]
- [Any generated files that must be excluded from cache key computation]

**Expected cache hit rate on re-runs:** [target, e.g., >90% on unchanged code]

## 3. Sharding

After cache resolution, remaining work is sharded across parallel runners.

**Runner count:** [N runners] (revisit when residual uncached work exceeds [threshold])
**Shard strategy:** [time-balanced via orchestrator / cost-proxy interleaving / count-based]
**Shard configuration:** [specific flags or CI matrix config]

## 4. Package Generator

New packages are created exclusively via the generator. Manual package creation is not permitted.

**Generator location:** `[tools/generators/library or similar]`
**Command:** `[nx generate @company/tools:library --name=X --scope=Y --type=Z]`

**What the generator provides:**
- [ ] Directory structure (`src/`, `index.ts` or explicit exports)
- [ ] `package.json` with correct name (`@company/scope-name`) and version
- [ ] `tsconfig.json` extending `//tsconfig.base.json`
- [ ] Boundary tags (`scope:X`, `type:Y`) in project config
- [ ] ESLint config referencing shared base
- [ ] Test setup matching repo standard
- [ ] Registration in CI pipeline (if separate from autodiscovery)

## 5. Repo Conventions (Enforced by Generator)

| Convention | Rule |
|---|---|
| Package naming | `@company/<scope>-<name>`, kebab-case |
| Folder location | `packages/<scope>/<name>/` |
| tsconfig | Extends `//tsconfig.base.json` |
| ESLint | References `@company/eslint-config` |
| Entry point | Single `index.ts` or explicit `exports` field |
| Tags | `scope:<X>` and `type:<Y>` required on all packages |

**Dependency constraint rules:**
- `type:app` → can depend on any type
- `type:feature` → can depend on `type:data`, `type:util`; cannot depend on `type:feature` in different scope
- `type:util` → cannot depend on `type:feature` or `type:app`
- `type:data` → can depend on `type:util`; cannot depend on `type:feature` or `type:app`

## 6. Scaling Watch-List

Monitor these metrics and revisit strategy at these thresholds:

| Metric | Current | Threshold to Revisit |
|---|---|---|
| CI wall-clock (affected, warm cache) | [X min] | [Y min] |
| Cache hit rate (re-runs, warm) | [X%] | Below [Y%] |
| Cold CI install time | [X min] | [Y min] |
| Graph computation time | [X sec] | [Y sec] |

**Tools to consider when thresholds are reached:**
- High install time → audit pnpm-store caching in CI, check for unnecessary hoisted deps
- Low cache hit rate → audit non-determinism, verify input globs are correct
- High wall-clock despite caching → increase runner count or rebalance shards
- Very large scale (thousands of packages, hundreds of engineers) → evaluate Bazel/Buck2 **only after JS-native tools are genuinely exhausted**

## 7. When NOT to Use This Monorepo (Extraction Conditions)

The following conditions would prompt a recommendation to extract a package or restructure:

1. **[Package/team name]** acquires autonomous ownership with a release cadence fully decoupled from ours. Extraction candidate: [specific package(s)].

2. **Tooling tax exceeds integration benefit** for a domain: if a team spends more time keeping up with root-level config churn than they benefit from shared tooling. Signal: recurring complaints about upgrade burden, no shared library dependencies.

3. **Org boundary changes**: if the organization restructures such that two previously-coupled teams become autonomous product units, the monorepo coupling should be reevaluated.

4. **VCS performance degrades unacceptably**: if shallow clone + sparse checkout cannot bring CI checkout time to an acceptable range, and the codebase is large enough that splitting would meaningfully help.

**Migration procedure (if extraction is decided):**
- Use `git filter-repo` to extract the package with its history
- Audit and fix all boundary violations before extraction
- Publish the extracted package to the internal registry
- Replace in-monorepo workspace: references with versioned registry references
- Decommission the in-monorepo copy after all consumers have migrated

## 8. Decision to Use a Monorepo (Conditions That Justified This One)

For the record: the decision to use a monorepo for [Repo Name] was justified by:
- [Reason 1: e.g., shared design system consumed by all apps with frequent co-evolution]
- [Reason 2: e.g., single team ownership across all packages with shared release cadence]
- [Reason 3: e.g., existing polyrepo had phantom dependency problems and missing atomic commits]

These conditions should be re-evaluated at [cadence: e.g., annually or at next major org change].
```

---

## Pitfalls

**Pitfall 1: Rebuilding the world in CI (no affected set)**
The tell: your CI pipeline runs every task in every package on every PR, regardless of what changed. Build times are long and flat — they never improve as you invest in the codebase, because touching any file touches all of CI. Engineers start merging PRs without waiting for CI because "it always takes twenty minutes."
Fix: configure affected set computation before anything else. This is the highest-leverage single change you can make to a monorepo CI pipeline. Without it, caching and sharding help at the margins but cannot fix the fundamental problem that you are doing work you don't need to do.

**Pitfall 2: Sharding without caching, or caching without sharding**
The tell for sharding without caching: your three-runner pipeline is fast on first run but just as slow on re-run after a flaky test, because all three runners repeat all their work. The tell for caching without sharding: uncached work always runs on one machine and takes a long time, but re-runs are fast. Both are correct partial solutions; neither is the whole solution.
Fix: implement both. Sharding minimizes wall-clock on first run. Caching minimizes cost on re-run and across machines. The compounding win requires both. Plan for both from the start; retrofitting one after the other works but requires re-validating the pipeline configuration.

**Pitfall 3: Reaching for Bazel prematurely**
The tell: your team is small (under fifty engineers), your repo is modest (under a few hundred packages), and someone proposes Bazel because a large tech company mentioned using it in a conference talk. The conversation focuses on "we'll need it eventually" rather than "we have a specific problem it solves now."
Fix: solve the problem in front of you with the tool designed for your scale. Turborepo and Nx are excellent for most JS monorepos. Bazel is a significant operational investment — a build system, a dependency graph, a remote execution infrastructure — that requires dedicated tooling engineers to maintain. It is the right call for the right situation. That situation is not "early stage team worried about future scale."

**Pitfall 4: No generators, so the repo drifts**
The tell: you have fifteen packages and three distinct tsconfig patterns. Some packages use `"paths"` mappings, some don't. Some have lint configs, some don't. A new engineer copies the nearest package and inherits its particular variant of drift. Code review catches structural issues only when reviewers happen to notice them, which is inconsistent.
Fix: audit the current state of the repo, define the one correct shape, and write a generator that produces it. Then update existing packages to match, using the generator's output as the reference. Going forward, the generator is the only way to create a package. The cost of writing the generator is paid once; the benefit accumulates with every new package.

**Pitfall 5: Treating monorepo as always-right**
The tell: your team's answer to every new service, every new product, every new team acquisition is "put it in the monorepo." The justification is always "we use a monorepo," not "this new thing is coupled to our existing graph in a way that benefits from co-location." The repo accumulates loosely related things. CI times grow. Upgrade churn affects teams that don't benefit from the changes driving the upgrades. Engineers start complaining that "the monorepo is slow" or "the monorepo is complicated," which is accurate but misattributed — the problem is not the monorepo, it is the misuse of it.
Fix: make explicit the coupling/cadence/ownership conditions that justify a package being in the monorepo, and evaluate new additions against those conditions. Be willing to say "this belongs in its own repo" when the conditions aren't met. A smaller, well-maintained monorepo is better than a large, degraded one.

**Pitfall 6: Migrating without preserving history**
The tell: when you import a polyrepo into the monorepo (or extract a package from it), the commit history is lost. `git blame` now shows the import commit as the author of every line. `git log -- packages/payments/src/client.ts` returns one commit. Archaeological debugging — "when was this logic introduced, and why?" — becomes impossible.
Fix: use `git subtree add` or `git filter-repo` for migrations in both directions. These tools rewrite the history so that the commits appear in the new repo with their original authorship and commit messages. The history of code does not belong only to the people who wrote it; it belongs to everyone who will maintain it in the future. Preserve it.

**Pitfall 7: Trusting remembered tool defaults**
The tell: you configure your CI pipeline from memory or from a two-year-old blog post. The `--filter` syntax has changed, the default cache scope is different than you expect, or the sharding flag was renamed in a recent major version. CI appears to work but is silently doing more (or less) work than you think. You discover the misconfiguration when a bug slips through that "should have been caught by CI."
Fix: verify flags, defaults, and configuration keys against the current documentation for your specific tool version before committing. Pin your tool versions in CI to avoid surprise changes on runner restart. Read the release notes when you upgrade. This is not optional due diligence — it is the baseline competence the tool ecosystem requires.

---

## Terms Used

**affected set:** The collection of packages (and their tasks) that could be impacted by a given set of changed files, computed by walking the dependency graph upstream from the changed packages.

**base ref:** The git reference used as the "before" state when computing which files changed. In CI this is typically the merge-base with the target branch.

**blast radius:** Informally, the number of downstream dependents of a given package — the size of the affected set triggered by a change to that package.

**build farm:** A distributed system of machines that executes build and test tasks in parallel, typically associated with large-scale build systems like Bazel.

**cache hit:** A result in which a task's outputs are retrieved from the cache rather than recomputed, because a previous run produced the same content-hashed inputs.

**cache key:** A fingerprint computed from a task's declared inputs — source files, config files, environment variables, upstream cache keys — used to look up results in the cache.

**cache miss:** A result in which no matching entry exists in the cache and the task must be computed fresh.

**cache poisoning:** A scenario in which malicious or incorrect data is written to the cache, causing future cache hits to restore incorrect outputs.

**cache trust boundary:** The boundary within which you trust the provenance of cached artifacts — typically, the same organization or CI system. Sharing a cache with untrusted parties creates poisoning risk.

**codegen / generator:** A script or framework tool (e.g., an Nx generator) that scaffolds a new package from a template, enforcing conventions by construction.

**content hashing:** The practice of computing cache keys from the actual content of input files (via a hash function), so that identical content always produces identical keys regardless of when or where the task runs.

**coupling:** The degree to which a change in one package necessitates a change in another. High coupling is the primary condition that makes a monorepo valuable.

**DAG:** Directed acyclic graph — the mathematical structure of a dependency graph, where edges run from dependents to dependencies and there are no cycles.

**dependency constraint:** A rule enforced by tooling (e.g., Nx module boundary rules) that prohibits certain packages from importing certain other packages, encoding architectural boundaries.

**fan-out:** The number of downstream dependents affected by a change to a given package. High fan-out packages are the most expensive cache misses.

**generator:** See codegen.

**git base ref:** See base ref.

**merge-base:** The most recent common ancestor between two git branches, used as the starting point for computing what changed in a PR.

**partial checkout / sparse checkout:** A Git feature that allows checking out only a subset of the working tree's files, reducing checkout time for very large repositories.

**polyrepo:** An architecture where each package or service lives in its own dedicated repository, with coordination handled via package registries and versioned dependencies.

**release cadence:** The rhythm at which a package or service ships new versions. Shared cadence is a condition favoring monorepo; truly independent cadence is a condition against it.

**remote cache:** A shared, network-accessible cache for task outputs, allowing any machine to benefit from work done by any other machine.

**remote execution:** A build system capability (associated primarily with Bazel) that runs build actions on remote machines rather than just sharing cached outputs.

**repo conventions:** The agreed-upon rules about naming, folder layout, config inheritance, and tagging that define the shape of every package in the repo.

**runner:** A CI machine that executes one shard of a parallel pipeline.

**scaffolding:** The process of creating a new package's directory structure, configuration files, and initial source from a template. See generator.

**shallow clone:** A git clone that fetches only a limited number of recent commits rather than the full repository history, significantly reducing checkout time in CI.

**sharding:** The practice of splitting a set of tasks across multiple parallel runners to reduce total wall-clock time.

**source of truth:** The authoritative location of a piece of information. In a monorepo, the dependency graph is the source of truth for package relationships.

**task dependency:** A declared relationship between two tasks (e.g., `build` depends on upstream `build` tasks) that determines execution order.

**tooling tax:** The overhead cost — in time, complexity, and maintenance burden — of the tooling infrastructure required to operate a monorepo. Justified when the integration benefit exceeds it.

**topological order:** The order in which tasks can safely be executed given their dependencies — upstream tasks run before downstream ones.

**workspace: protocol:** A package manager directive (supported by pnpm, Yarn, and others) that resolves a dependency to a local workspace package rather than the registry.

---

## Going Deeper

This is the top rung of the ladder. Rather than pointing upward to a next lesson, this bridge points in two directions: inward, back to the foundation, and outward, to the living ecosystem.

**Back to rung 1.** Every technique in this lesson — affected builds, remote cache, sharding, generators, boundary rules, the decision framework — is ultimately in service of the coupling framing you first encountered at the bottom of the ladder. A monorepo is valuable when you have high coupling, a shared dependency graph, and a team that releases together. The whole apparatus of tooling exists to make that coupling manageable, observable, and fast. When coupling is low, no amount of tooling sophistication changes the fundamental calculus: you are paying the cost without collecting the benefit.

Come back to that framing whenever a decision feels complex. "Is this thing coupled to the rest of the repo in a way that benefits from co-location?" is still the right first question, whether you are deciding on a new package, a new team's codebase, or whether to keep the monorepo at all.

**Outward, to practice.** The ecosystem described in this guide — Turborepo, Nx, pnpm, Changesets, TypeScript project references — moves quickly. The concepts are durable. The configuration is not. The best way to stay current is to:

- Read the release notes for your orchestrator when you upgrade. Breaking changes to cache semantics, affected logic, or sharding APIs are common across major versions.
- Run the generator and pipeline verification steps against a real repo, not just a mental model. The gaps between theory and practice are where the real learning lives.
- Practice migrating a small polyrepo into a monorepo, and then extracting a package back out with history preserved. Doing both operations builds the muscle memory that makes future migrations feel routine rather than risky.
- Revisit your cache hit rate quarterly. A healthy cache is actively maintained; it degrades as the codebase drifts and inputs become non-deterministic. Monitoring the hit rate is the earliest signal of drift.

The master conductor doesn't just know the score. They know the orchestra, the hall, the repertoire's limits, and when to call the rehearsal off. You now have the full score. Go conduct something real.
