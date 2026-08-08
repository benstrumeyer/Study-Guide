# L05: Task Orchestration with Turborepo and Nx

> **The package manager runs scripts; the orchestrator reads the blueprint**: learn how Turborepo and Nx schedule tasks across the dependency graph in the right order and in parallel, and why honest `inputs`/`outputs` declarations are the foundation everything else rests on.

**Tier:** Intermediate  ·  **Lesson handle:** A `turbo.json` (or `nx.json` + project config) running `build`, `test`, and `lint` across packages in topological order, with `dependsOn` and per-task `inputs`/`outputs` declared.

---

## Intuition

Picture a mid-sized construction site. There are ten crews: framers, electricians, plumbers, drywallers, painters, flooring specialists, and so on. The site owner hands each crew a walkie-talkie and says "start working." Without anyone coordinating them, the electricians try to wire walls that haven't been framed yet, the drywallers show up before the plumbers have run pipe, and the painters are idle because there is no drywall to paint. Work does get done — eventually — but half of it has to be torn out and redone, and most of the crews spend long stretches waiting or undoing mistakes.

Now add a **foreman**. The foreman has studied the blueprint. The blueprint is the dependency graph from rung 4: it encodes which tasks must finish before other tasks can begin. The foreman knows that the electricians cannot start until the framers are done, that the painters cannot start until the drywallers are done, and that the flooring crew and the painters — who work in different rooms — can run at the same time. The foreman schedules crews in topological order, starts independent crews in parallel, and reads status as jobs complete so new crews can be unblocked immediately. No one works on a wall that isn't ready. No one waits for a crew that finished an hour ago but nobody told them.

Your **package manager** is the walkie-talkie. When you run `npm run build --workspaces` or `pnpm -r run build`, the package manager dutifully calls the `build` script in every package. It does not know which packages depend on which. It may run a consumer package before its library has compiled. It certainly does not run independent packages in parallel by default. It is, by design, a tool for installing packages and running scripts — not for orchestrating a build graph.

Your **task orchestrator** — Turborepo or Nx in the JavaScript world — is the foreman. It reads the dependency graph, declares a topological order, starts independent tasks in parallel, and waits for each upstream task to succeed before unblocking its dependents. It requires you to describe, per task type, what the task depends on, what files feed into it, and what files it produces. In return, it gives you correct ordering today and the foundations for incremental builds and caching in the rungs ahead.

This lesson is about writing those declarations and understanding what the orchestrator does with them.

---

## What's Actually Happening

### Why the Package Manager Is Not Enough

When you run `pnpm -r run build`, pnpm visits every workspace package and shells out to its `build` script. Depending on the flag you use, it may process packages in the order they appear on disk, in some topological approximation, or in strict dependency order — but the behavior is inconsistent across package managers and versions, requires extra flags you have to remember, produces no parallelism by default, and gives you no concept of "this task's output is that task's input." Even pnpm's `--filter` and `--parallel` flags are blunt instruments: they do not understand that `build` in `@acme/button` must complete before `build` in `@acme/design-system` can start, but `test` in `@acme/button` and `test` in `@acme/utils` can run simultaneously.

There is also a subtler problem: the package manager has no concept of **task types**. From its perspective, `build` and `lint` and `test` are all just npm scripts. It does not know that `build` produces artifacts that downstream packages need to compile, whereas `lint` is a pure checker that reads source files and produces nothing that another package depends on. That distinction matters enormously for ordering and parallelism, and the orchestrator is where you encode it.

### The Orchestrator's Job

A task orchestrator sits between your root scripts and the actual package scripts. You invoke it once from the repo root:

```
turbo run build
# or
nx run-many -t build
```

It then does four things:

1. **Reads the package graph** — the same DAG you studied in rung 4, derived from the `dependencies`/`devDependencies` fields in each package's `package.json`.
2. **Reads the pipeline configuration** — your `turbo.json` or `nx.json`, which declares how each task type relates to the graph.
3. **Computes a schedule** — a topological order where each task starts only after all its declared dependencies have completed, and independent tasks are started in parallel up to a concurrency limit.
4. **Executes and reports** — runs the tasks, streams or buffers output, and prints a run summary showing which tasks ran, in what order, how long they took, and whether any were served from cache (more on that in rungs 6 and 7).

The orchestrator does not replace the package manager. It calls the same `build` script in each package that the package manager would. The difference is that it knows *when* to call it.

### Task Dependencies: The `dependsOn` Field

The central concept in any pipeline configuration is a **task dependency**: a declaration that task X in a given package must not start until some other task (or set of tasks) has completed.

There are two kinds of task dependencies:

**Cross-package task dependencies** say "before running `build` in this package, run `build` in all of this package's upstream dependencies." In Turborepo, this is written with the `^` (caret) prefix:

```json
"build": {
  "dependsOn": ["^build"]
}
```

The `^` is the **upstream marker**. It means "traverse the dependency graph upward and satisfy this task in every upstream package before running this one here." Without `^`, the dependency refers to a task within the same package, not across the graph.

In Nx, the same concept lives in `targetDefaults` inside `nx.json`:

```json
"targetDefaults": {
  "build": {
    "dependsOn": ["^build"]
  }
}
```

The semantics are identical: before building `@acme/design-system`, build every package that `@acme/design-system` depends on.

**Same-package task dependencies** say "before running `test` in this package, run `build` in this same package." This is written without `^`:

```json
"test": {
  "dependsOn": ["build"]
}
```

This tells the orchestrator: compile first, then test. The `build` referenced here is the `build` task in the same package, not in upstream packages. You can combine the two:

```json
"e2e": {
  "dependsOn": ["^build", "build"]
}
```

That reads: build all upstream dependencies, build this package, then run end-to-end tests. Both kinds of dependency must be satisfied before the task starts.

### Inputs: What Feeds a Task

`inputs` is the set of files and environment variables whose contents determine what a task does. If none of those inputs have changed since the last run, the task's result should be identical — which means the orchestrator can skip it (rung 7) or detect that downstream packages are unaffected (rung 6).

In Turborepo, `inputs` is a glob array:

```json
"build": {
  "dependsOn": ["^build"],
  "inputs": ["src/**", "package.json", "tsconfig.json"],
  "outputs": ["dist/**"]
}
```

In Nx, inputs can reference named input sets and environment variables:

```json
"build": {
  "inputs": ["production", "^production"],
  "outputs": ["{projectRoot}/dist"]
}
```

Where `production` is defined once in `nx.json`:

```json
"namedInputs": {
  "production": [
    "default",
    "!{projectRoot}/**/*.spec.ts",
    "!{projectRoot}/jest.config.ts"
  ]
}
```

The key principle is **honesty**. If a file affects the output of a task but you do not list it in `inputs`, the orchestrator may reuse a stale result when that file changes — a false negative. If you list files that do not actually affect output (say, `README.md` in a `build` task), you cause unnecessary reruns — a false positive. Both are bugs. Tight, honest inputs are a form of documentation: they declare exactly what the task cares about.

For now — at rung 5 — the practical goal is to get `inputs` roughly right. The caching consequences become sharp at rungs 6 and 7.

### Outputs: What a Task Produces

`outputs` tells the orchestrator which filesystem paths a task writes. This serves two purposes:

1. **Restoration from cache** (rung 7): when a cache hit occurs, the orchestrator needs to know what files to restore so that downstream tasks can find them where they expect them.
2. **Affected detection** (rung 6): knowing what a task writes helps the orchestrator reason about what downstream work might be invalidated.

Outputs are globs relative to the package root:

```json
"outputs": ["dist/**", ".next/**", "build/**"]
```

A task with no outputs — like `lint` or `test` — still needs an `outputs` field, either empty (`[]`) or pointing to a test-result file. An empty `outputs` array is correct and honest: lint produces no artifacts. A missing `outputs` field is also handled gracefully by most orchestrators, but being explicit avoids surprises.

The critical mistake to avoid: declaring `outputs` that point to the wrong path (e.g., `"dist"` instead of `"dist/**"`). If the orchestrator tries to cache or restore a path that doesn't exist or is too narrow, downstream packages arrive to find empty directories and fail with confusing import errors.

### Turborepo vs Nx: A Tool-Honest Comparison

Both tools solve the same core problem — topological task scheduling with caching — but they come from different philosophies and offer different feature surfaces. Picking the right one for your team matters more than picking the "correct" one, because there is no universally correct answer.

**Turborepo** is deliberately minimal. Its configuration surface is small: `turbo.json` with a `tasks` (or `pipeline` in older versions) object, `dependsOn`, `inputs`, `outputs`, and a few flags. It has no opinion about your framework, no generator system, no built-in project inference, no language-level plugins. It reads your `package.json` graph and runs your scripts. This minimalism is a real advantage for teams that want to understand every knob and distrust magic. The flip side is that anything beyond task scheduling — code generation, project graph visualization, distributed task execution — you handle yourself or add separately.

**Nx** is a platform. In addition to task scheduling and caching, it ships: a plugin system (first-party plugins for React, Next.js, Node, Go, and others), **project inference** (Nx can detect packages and their targets without explicit config, by reading your framework files), a **daemon** (a background process that keeps the project graph hot in memory so `nx affected` and `nx run-many` don't have to re-analyze from scratch on every invocation), a graph visualization command (`nx graph`), and generators for scaffolding new packages from templates. Nx is the better fit when your team wants the orchestrator to also be an opinionated development platform. The cost is a steeper learning curve and more surface area to understand and maintain.

Neither tool locks you into a religion. Teams have migrated between them. The configuration concepts — task dependencies, inputs, outputs, topological ordering — are the same in both. If you understand `dependsOn: ["^build"]` in Turborepo, you immediately understand `dependsOn: ["^build"]` in Nx's `targetDefaults`.

One important note: **the configs are not drop-in interchangeable**. `turbo.json` and `nx.json` use the same concepts but different syntax and different glob conventions (Turborepo uses package-relative globs by default; Nx uses `{projectRoot}` and `{workspaceRoot}` tokens). Do not copy a Turborepo snippet into `nx.json` and assume it works.

### Parallelism and Concurrency

The orchestrator maintains a task queue. Once a task's dependencies are satisfied, it moves to the ready queue. The orchestrator starts tasks from the ready queue up to a configurable **concurrency limit** (Turborepo defaults to the number of logical CPU cores; Nx similarly). When a task finishes, any tasks whose dependencies are now fully satisfied join the ready queue.

This means: in a repo where `@acme/button`, `@acme/icon`, and `@acme/tokens` all have no internal dependencies, their `build` tasks start simultaneously. `@acme/design-system`, which depends on all three, waits until all three complete, then starts. The total wall-clock time is determined by the longest chain in the graph — the critical path — not by the sum of all tasks.

```mermaid
flowchart TD
  button["@acme/button:build"] --> ds["@acme/design-system:build"]
  icon["@acme/icon:build"] --> ds
  tokens["@acme/tokens:build"] --> ds
```

*button, icon, and tokens have no ordering constraint on each other, so they run concurrently; design-system is blocked until all three finish.*

The **run summary** is the orchestrator's ledger. After a run, Turborepo prints a table showing each task, its duration, whether it was a cache hit or miss, and the overall run time. Nx offers `nx run-many` output with similar information, plus `nx show project <name>` for per-package inspection. Reading the run summary is how you spot bottlenecks: if one package's `build` takes 45 seconds and all downstream packages are blocked waiting for it, that is your critical path. You optimize there first, not across the board.

### The Daemon (Nx-specific)

Nx ships with a background process called the **Nx daemon**. On first use it starts automatically. Its job is to keep the project graph analysis warm: rather than scanning all `package.json` files and re-parsing all project configuration on every `nx` command, the daemon watches the filesystem for changes and updates the graph incrementally. The result is that `nx affected` and `nx run-many` respond in under a second even in a repo with hundreds of packages, where cold graph analysis would take several seconds.

You do not manage the daemon directly in normal use. If it gets into a bad state, `nx reset` clears its cache and restarts it. It is worth knowing it exists because occasional puzzling stale-graph issues trace back to a daemon that hasn't picked up a recent config change — and `nx reset` fixes them.

Turborepo has no equivalent daemon as of its mainstream releases; it re-analyzes the graph on each run. For most repos this is fast enough. At very large scale (hundreds of packages), cold analysis time can become noticeable, which is one of the reasons teams at that scale look at Nx's daemon or, eventually, Bazel.

### Where Caching and Affected Plug In

Rungs 6 and 7 will build directly on top of what you declare here. To make that concrete:

- **Rung 6 (Affected-only builder):** The orchestrator compares the current state of the repo against a git base ref, identifies which packages have changed, traverses the dependency graph to find all downstream dependents (fan-out), and builds only that set. The `inputs` field you declare here is exactly what the affected computation reads to decide "did this package change?"
- **Rung 7 (Cache engineer):** The orchestrator hashes every file in `inputs` plus the task's configuration to produce a **cache key**. On a hit, it restores the files declared in `outputs` from cache — either local (on disk) or remote (a shared cache like Nx Cloud or a self-hosted Turborepo Remote Cache). The content-based key means two different machines that build the same inputs get the same hit, which is the foundation of remote caching.

Declaring `inputs` and `outputs` accurately at rung 5 is not just good practice for ordering — it is the prerequisite for everything in rungs 6 and 7 to work correctly. Think of it as plumbing: you lay the pipes now so that the water can flow later.

---

## The Workflow (Copy This)

Follow these steps to add a task orchestrator to an existing monorepo with workspaces already configured (rungs 1–2 completed).

**Step 1: Install the orchestrator at the repo root.**

For Turborepo:
```bash
pnpm add -D turbo -w
# or with npm:
npm install --save-dev turbo -w
```

For Nx (choose the add-to-existing flow, not create-nx-workspace):
```bash
pnpm dlx nx@latest init
# Follow the prompts — it will detect your packages and offer to configure them.
```

**Step 2: Create (or review) the pipeline configuration.**

For Turborepo, create `turbo.json` at the repo root (see the artifact section below for the full template). For Nx, `nx init` will have created `nx.json`; review and extend it.

**Step 3: Declare `build` with upstream dependency.**

In `turbo.json`:
```json
"tasks": {
  "build": {
    "dependsOn": ["^build"],
    "inputs": ["src/**", "package.json", "tsconfig.json", "tsconfig.*.json"],
    "outputs": ["dist/**"]
  }
}
```

The `^build` says: before building this package, build everything this package depends on. This is the most important declaration in the file.

**Step 4: Declare `test` with a same-package dependency on `build`.**

```json
"test": {
  "dependsOn": ["build"],
  "inputs": ["src/**", "**/*.test.ts", "**/*.spec.ts", "jest.config.*", "vitest.config.*"],
  "outputs": ["coverage/**"]
}
```

Tests need the package compiled. The `build` here (no `^`) refers to this package's own `build`, not upstream packages' `build`.

**Step 5: Declare `lint` as a standalone task.**

```json
"lint": {
  "inputs": ["src/**", ".eslintrc.*", ".eslintignore", "eslint.config.*"],
  "outputs": []
}
```

Lint has no `dependsOn` because it does not need compiled artifacts from upstream — it reads source files directly. It also produces no output artifacts, so `outputs` is an empty array. This means lint tasks across all packages are fully independent and will all run in parallel.

**Step 6: Add a `turbo` script to the root `package.json`.**

```json
"scripts": {
  "build": "turbo run build",
  "test":  "turbo run test",
  "lint":  "turbo run lint",
  "check": "turbo run build test lint"
}
```

Now `pnpm build` at the repo root delegates to Turborepo, which handles ordering. You never call the package manager's recursive flag directly for these tasks anymore.

**Step 7: Run and read the summary.**

```bash
pnpm build
```

Watch the output. Turborepo prints each task as it starts (`@acme/tokens:build`) and each task as it completes. At the end, a summary table shows task names, durations, and cache status. Read it to verify:
- Did packages build in the correct order (no `@acme/design-system:build` before `@acme/tokens:build`)?
- Did independent packages run in parallel (timestamps overlap)?
- Are there any tasks marked `MISS` that you expected to be `HIT`? (If you haven't configured caching yet, everything is a miss — that's normal at this rung.)

**Step 8: Scope a run to a single package when iterating.**

```bash
turbo run build --filter=@acme/design-system
# or, to include all its dependencies:
turbo run build --filter=@acme/design-system...
```

The `...` suffix means "and all packages this one depends on." This is useful during development: you work on one package and want to rebuild only the transitive closure it needs, not the whole repo.

---

## Produce the Artifact

A complete `turbo.json` for a typical monorepo with `build`, `test`, and `lint`, ready to copy and adjust:

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": [
        "src/**",
        "package.json",
        "tsconfig.json",
        "tsconfig.*.json"
      ],
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": [
        "src/**",
        "**/*.test.ts",
        "**/*.spec.ts",
        "jest.config.*",
        "vitest.config.*"
      ],
      "outputs": ["coverage/**"]
    },
    "lint": {
      "inputs": [
        "src/**",
        ".eslintrc.*",
        ".eslintignore",
        "eslint.config.*"
      ],
      "outputs": []
    },
    "type-check": {
      "dependsOn": ["^build"],
      "inputs": [
        "src/**",
        "tsconfig.json",
        "tsconfig.*.json"
      ],
      "outputs": []
    }
  }
}
```

The equivalent minimal `nx.json` with `targetDefaults` for a repo using Nx:

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "namedInputs": {
    "default": ["{projectRoot}/**/*", "sharedGlobals"],
    "production": [
      "default",
      "!{projectRoot}/**/*.spec.ts",
      "!{projectRoot}/**/*.test.ts",
      "!{projectRoot}/jest.config.*",
      "!{projectRoot}/vitest.config.*"
    ],
    "sharedGlobals": [
      "{workspaceRoot}/tsconfig.base.json",
      "{workspaceRoot}/.eslintrc.json"
    ]
  },
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["production", "^production"],
      "outputs": ["{projectRoot}/dist"],
      "cache": true
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": ["default", "^production"],
      "outputs": ["{projectRoot}/coverage"],
      "cache": true
    },
    "lint": {
      "inputs": ["default", "{workspaceRoot}/.eslintrc.json"],
      "outputs": [],
      "cache": true
    }
  }
}
```

Notes on the Nx version:
- `namedInputs` lets you define reusable input sets once and reference them by name — the `production` set excludes test files from a build's inputs, so changing a test file doesn't invalidate the build cache.
- `{projectRoot}` and `{workspaceRoot}` are Nx path tokens, not literal strings.
- `"cache": true` opts the task into Nx's caching system. At rung 7 you will configure where that cache lives (local, Nx Cloud, or self-hosted).

---

## Pitfalls

**Pitfall 1: Omitting `^` so upstream packages don't build first.**

This is the single most common misconfiguration. If you write `"dependsOn": ["build"]` instead of `"dependsOn": ["^build"]`, the `build` reference is resolved within the same package. Turborepo will not enforce that upstream packages build before the current one. On a cold run where nothing is cached, packages may compile in the wrong order and fail with "cannot find module" errors that look like missing installs.

The tell: build failures that mention missing types or missing exports from sibling packages, even though those packages exist in the workspace and are listed in `dependencies`.

Fix: add the `^` to every task that produces artifacts that downstream consumers need. For `build`, `type-check`, and similar artifact-producing tasks, `"dependsOn": ["^build"]` is almost always correct. For `lint`, it is almost never needed.

**Pitfall 2: Missing `outputs` so caching can't restore artifacts.**

You declare a `build` task, the orchestrator runs it and caches the result. On the next run, it's a cache hit — but the `dist/` folder on disk is empty or stale. The downstream package then fails to import anything from its dependency.

The tell: intermittent build failures on repeat runs, or failures only on CI where the workspace is clean. The run summary shows `HIT` for a package build, but the consuming package still fails.

Fix: declare `outputs` accurately and completely. If your build writes to `dist/**` and also writes `types/**`, list both. Run `ls -R packages/my-lib/` after a build to inventory everything that was created, then list those paths in `outputs`.

**Pitfall 3: Over-broad inputs killing cache hit rate.**

You list `"inputs": ["**"]` (or omit `inputs` entirely, which in some orchestrators defaults to all files). Now any change to any file in the package — including `README.md`, `CHANGELOG.md`, a test fixture — invalidates the build cache. In a busy repo, the cache is nearly always cold.

The tell: the run summary shows almost no cache hits even on unchanged packages. The cache key changes constantly.

Fix: be specific. A `build` task typically cares about `src/**`, the package manifest, and TypeScript config. It does not care about test files, documentation, or fixture data. Narrow `inputs` to the files that actually affect the build output. The Nx `namedInputs.production` pattern — starting from all files and excluding test/doc files — is one clean way to manage this.

**Pitfall 4: Assuming Turborepo and Nx configurations are interchangeable.**

Both tools use a `dependsOn` key and the `^` prefix. It is tempting to copy a snippet from one ecosystem's docs into the other's config file.

The tell: a config that looks syntactically fine but produces wrong behavior — tasks not running when expected, paths not resolving, cache never hitting.

Fix: treat the two configs as distinct formats. Turborepo's root config is `turbo.json`, paths are package-relative by default, and all tasks are defined under `"tasks"`. Nx's root config is `nx.json`, paths use `{projectRoot}` and `{workspaceRoot}` tokens, and per-project overrides live in `project.json` or in the `nx` field of `package.json`. Read each tool's own documentation for each concept.

**Pitfall 5: Running tasks through the package manager and bypassing the orchestrator.**

A developer on the team types `pnpm -r run build` out of habit. The package manager's recursive runner does not know your `dependsOn` graph. It may process packages in an order that happens to work today — because the repo is small and the recursive runner does a rough topological sort — but it skips caching, skips parallelism control, and will fail in subtle ways as the repo grows or CI jobs start with a cold filesystem.

The tell: builds that work locally but break on CI, or builds that take 3x longer on CI than locally, because the package manager is running everything serially and warm-cache optimizations aren't available.

Fix: make `turbo run build` (or `nx run-many -t build`) the canonical way to run any task that spans packages. Put it in the root `package.json` scripts. Document it. Remove `pnpm -r run build` from any CI YAML you find it in. If a developer needs to run a single package's task directly, `turbo run build --filter=@acme/my-lib` is the right incantation, not a `cd packages/my-lib && pnpm build` that skips upstream build checks.

**Pitfall 6: Forgetting that `test`'s `dependsOn: ["build"]` means the build always runs before tests, even if the build is cached.**

This surprises developers who expect the orchestrator to skip `build` entirely and jump straight to `test`. It does not. The build task runs (or hits cache and restores its outputs instantly) and then test starts. A cache hit is still a "run" from the orchestrator's scheduling perspective — it just completes in milliseconds instead of seconds.

The tell: confusion about why `turbo run test` seems to "run" the build step even though the code hasn't changed. Looking at the run summary shows `build` as `HIT` — it did run, it just restored from cache.

Fix: understand that task scheduling and caching are two separate layers. The ordering is always enforced; the caching layer controls how fast each task completes. A `HIT` task runs in near-zero time and unblocks its dependents immediately.

---

## Terms Used

- **task orchestrator**: A tool that reads the package dependency graph and a pipeline configuration, then schedules tasks across packages in topological order and in parallel, managing dependencies between tasks as well as between packages.
- **task runner**: Often used synonymously with task orchestrator; sometimes refers more narrowly to the layer that actually executes an individual script (e.g., the shell), whereas the orchestrator is the scheduling layer above it.
- **Turborepo**: A task orchestrator for JavaScript/TypeScript monorepos, maintained by Vercel. Deliberately minimal: it handles task scheduling and caching without imposing opinions on framework, language, or project structure.
- **Nx**: A task orchestration platform for monorepos, maintained by Nrwl. In addition to scheduling and caching, it provides plugins, generators, project inference, a project graph daemon, and an optional remote cache (Nx Cloud).
- **turbo.json**: The root configuration file for Turborepo, declaring the `tasks` (or `pipeline` in older versions) object with per-task `dependsOn`, `inputs`, and `outputs`.
- **nx.json**: The root configuration file for Nx, declaring `namedInputs`, `targetDefaults`, and other workspace-wide settings.
- **pipeline configuration**: The set of declarations in `turbo.json` or `nx.json` that define how tasks relate to each other and to the dependency graph.
- **task dependency**: A declaration that one task (or kind of task) must complete before another may start — either within the same package (same-package dependency) or across packages (cross-package dependency).
- **dependsOn**: The key in `turbo.json` and `nx.json` task definitions that lists the tasks that must complete before this task may run. Values with `^` refer to upstream packages; values without `^` refer to the same package.
- **^ (upstream marker)**: The prefix used in `dependsOn` values to indicate that the referenced task must be satisfied in all upstream (dependency-side) packages in the graph, not just the current package.
- **task inputs**: The set of files, globs, and environment variables whose contents determine what a task does. Used to compute cache keys and to detect whether a task needs to run again.
- **task outputs**: The filesystem paths a task writes when it runs. Declared so the orchestrator knows what to cache and what to restore on a cache hit.
- **parallelism**: The property of an orchestrator run where independent tasks (those with no ordering relationship) execute at the same time, reducing total wall-clock time.
- **concurrency**: The maximum number of tasks the orchestrator runs simultaneously. Usually defaults to the number of logical CPU cores. Configurable to trade throughput for memory pressure.
- **run summary**: The report printed by the orchestrator after a run, listing each task, its status (completed, failed, cache hit, cache miss), and its duration. The primary diagnostic tool for understanding what the orchestrator did and why.
- **project inference**: An Nx feature where the tool detects packages, their targets, and their configuration automatically by reading framework-specific files (e.g., `next.config.js`, `vite.config.ts`), without requiring explicit declaration in `project.json`.
- **Nx daemon**: A background process maintained by Nx that keeps the project graph analysis warm in memory, dramatically reducing the startup cost of `nx affected` and `nx run-many` in large repos.
- **DAG (directed acyclic graph)**: The mathematical structure underlying the package dependency graph — nodes are packages, edges are dependencies, and there are no cycles.
- **topological order**: An ordering of the nodes in a DAG such that for every directed edge from node A to node B, A appears before B in the ordering. The orchestrator uses topological order to ensure that dependencies run before their dependents.
- **upstream**: In the dependency graph, a package is upstream of another if the other depends on it (directly or transitively). Upstream packages must build before downstream ones.
- **downstream**: A package that depends on (directly or transitively) another package. Downstream packages are built after their upstream dependencies.
- **false positive (caching)**: A cache hit that returns a stale result because a relevant input was not declared and changed without the cache key reflecting it. The task is served from cache but should have been rerun.
- **false negative (caching)**: A cache miss that causes a rerun when the result was actually unchanged, because an irrelevant file was declared as an input and changed. The task reruns unnecessarily.
- **affected set**: The set of packages whose task outputs could have changed given a set of source file changes. Computed from the changed files plus the dependency graph. Central to rung 6.

---

## Going Deeper

**Read:**
- Turborepo documentation — the "Core Concepts" section on task dependencies and configuration reference for `turbo.json`. Pay particular attention to the `inputs`/`outputs` reference and the filtering syntax (`--filter`).
- Nx documentation — "Nx Concepts" on the project graph, target defaults, and named inputs. The `namedInputs.production` pattern is worth studying in detail.
- The run summary output from your own repo after completing the artifact above. Read every line. If a task's duration surprises you, investigate before moving on.

**Practice:**
- Add a fourth task type to your pipeline — for example, `type-check` that runs `tsc --noEmit` and depends on `^build` but produces no outputs. Verify it appears in the run summary and runs after upstream builds.
- Intentionally mis-declare a task's `outputs` (point to the wrong path) and observe what happens on a second run when the cache tries to restore. Then fix it.
- Run `turbo run build --dry-run=json` (or `nx run-many -t build --graph`) and read the machine-readable task graph. Can you spot the topological order in the output?

**Bridge to rung 6:**
Everything you just configured — the `inputs` globs, the `outputs` paths, the `dependsOn` relationships — becomes the raw material for the **affected-only builder** in the next lesson. Rung 6 adds one more input to the picture: a git base ref. By comparing `inputs` against what has changed since that ref, the orchestrator can compute which packages in the graph need to run at all and skip the rest entirely. The pipeline you wrote here is already correct for that purpose; rung 6 just activates the "skip unchanged" layer on top of it.
