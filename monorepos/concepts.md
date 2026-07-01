# Monorepos — One Repo, Many Packages: CONCEPTS Ladder

A monorepo is one version-control repository that holds many packages — libraries, apps, tooling — built and versioned together. It is not magic and it is not free: the win is atomic cross-package changes, shared tooling, and a single source of truth; the cost is that you must bring your own structure, because the moment you have more than a handful of packages, naive "run every script everywhere" stops scaling and you need a dependency graph, a task orchestrator, caching, and enforced boundaries. This ladder climbs from recognizing a monorepo's shape, through the package-manager and graph mechanics that make it work, up to caching, boundaries, release engineering, and finally the architect's judgment about scale and when to walk away. Each rung depends on the ones below it. The tools named here — pnpm/yarn/npm workspaces, Turborepo, Nx, Changesets, TypeScript project references, and Bazel for the far end of scale — are real; their exact flags and defaults move fast, so verify against current docs rather than trusting any number you remember.

---

## Rung 1 — [Beginner] What a Monorepo Is and the Polyrepo Tradeoff

**Cluster: repo shapes and the core tradeoff**

A monorepo stores many packages in a single repository; a polyrepo gives each package its own repository. The difference is not cosmetic — it changes how you make changes. In a monorepo, a change that touches a library and three apps is one atomic commit and one pull request; in a polyrepo, that same change is four PRs across four repos plus a version-bump-and-publish dance to wire them together. Monorepos buy you atomic changes, one place to configure tooling, trivial code sharing, and a single dependency graph you can reason about. They cost you discipline: without orchestration, CI rebuilds everything; without boundaries, every package can import every other and the structure rots.

Polyrepos buy independence — each team owns its repo, its release cadence, and its CI in isolation — at the cost of integration friction, duplicated tooling, and version skew between repos that are supposed to fit together. Neither is universally correct. The honest framing is coupling: tightly coupled packages that ship together want a monorepo; loosely coupled services with genuinely independent lifecycles often do fine, or better, as polyrepos. Knowing the tradeoff in plain terms is the foundation for every decision higher on this ladder.

**Handle:** a one-page written comparison of monorepo vs polyrepo for a specific (real or hypothetical) project, naming the concrete change-flow difference and a recommendation with reasoning.

---

## Rung 2 — [Beginner] Package-Manager Workspaces and the Single Install

**Cluster: declaring workspaces; one root install; local linking**

A workspace is the package manager's name for "this repo contains multiple packages, treat them as one project." You declare it with a `workspaces` array in the root `package.json` (npm and yarn) or a `pnpm-workspace.yaml` file (pnpm), each listing glob patterns like `packages/*` and `apps/*`. From then on, a single `install` at the root resolves and installs dependencies for every package at once, and produces one lockfile at the root that pins the entire repo. This is the first thing that makes a monorepo feel like one project instead of a folder of unrelated repos.

The second thing is local linking: when package `web` declares a dependency on your own package `ui`, the package manager links `ui` from disk instead of downloading it from a registry. pnpm and yarn make this explicit with the `workspace:` protocol (`"ui": "workspace:*"`); npm links any matching workspace name automatically. The payoff is that edits to `ui` are immediately visible to `web` with no publish step — the core ergonomic reason monorepos are pleasant to work in. The mechanics of *how* those links land on disk is the next rung.

**Handle:** a two-package workspace where one package depends on the other via the workspace protocol, installed from the root with a single command and a single root lockfile.

---

## Rung 3 — [Novice] The node_modules Model: Hoisting, Phantoms, and Symlinks

**Cluster: hoisting; phantom dependencies; flat vs symlinked layouts; the root lockfile**

To avoid installing the same dependency dozens of times, npm and yarn *hoist*: shared dependencies are lifted up to the root `node_modules` so every package can resolve one shared copy. Hoisting saves space and is mostly invisible — until it bites. Because Node resolves modules by walking up the directory tree, a hoisted package becomes importable from code that never declared it. That is a *phantom dependency*: it works on your machine, then breaks when the package gets deduped differently, hoisted elsewhere, or the package is published standalone. Phantom deps are the classic monorepo "works here, fails there" bug.

pnpm takes the opposite stance. Its `node_modules` is not flat: real package files live in a `.pnpm` virtual store, and a package only gets a symlink to a dependency it actually declared. Code that imports an undeclared package simply fails to resolve — the bug surfaces at install/run time in development instead of in production. This is the same model the standalone pnpm guide covers in depth; in a monorepo it matters even more, because the blast radius of a phantom dependency is the whole repo. Understanding this layer — hoisting, the phantom-dependency failure mode, and the symlinked alternative — is what lets you trust (or distrust) what your `node_modules` actually contains.

**Handle:** a demonstration of a phantom dependency — code that imports an undeclared package, shown working under a hoisting layout and failing under pnpm's strict layout — with a written explanation of why.

---

## Rung 4 — [Novice] The Project Dependency Graph

**Cluster: packages as nodes, deps as edges; DAG; cycles; topological order; upstream vs downstream**

Every monorepo *is* a graph whether or not you draw it: each package is a node, and each declared dependency on a sibling package is a directed edge. For the repo to be buildable this graph must be a DAG — a directed acyclic graph — because a cycle (`a` depends on `b` depends on `a`) has no valid build order and signals tangled responsibilities that should be refactored, usually by extracting the shared piece into a third package. Reading this graph is the skill that unlocks everything above it: affected builds, task ordering, and boundary rules are all graph operations.

Two directions matter. A package's *dependencies* are upstream — what it needs built first. Its *dependents* are downstream — what breaks if it changes. *Topological order* is any ordering where every package comes after everything it depends on; it is the only correct order to build in, and it is what task orchestrators compute for you. Tools surface the graph directly — `nx graph` renders it visually, `pnpm list` and Turborepo can print it — and learning to read it turns "the build is slow and I don't know why" into "this base library has forty dependents, so touching it rebuilds forty packages."

**Handle:** a rendered or printed dependency graph of a multi-package repo, annotated to show one package's upstream dependencies and downstream dependents and the topological build order.

---

## Rung 5 — [Intermediate] Task Orchestration with Turborepo and Nx

**Cluster: task runners; task dependencies (`dependsOn`); inputs/outputs; pipeline config; parallelism**

The package manager can run a script in every package, but it does not understand the graph — it will happily run `build` in a dependent before its dependency, or run everything serially. A task orchestrator (Turborepo or Nx, with Bazel waiting at the far end of scale) is a layer on top that reads the dependency graph and runs tasks in the right order with maximum safe parallelism. You describe your tasks once — in `turbo.json` for Turborepo, in `nx.json` plus project config for Nx — and the tool figures out the schedule.

The central idea is the *task dependency*: you declare that a package's `build` depends on its dependencies' `build` (Turborepo writes this `"dependsOn": ["^build"]`, where `^` means "upstream"). You also declare each task's *inputs* (the files and settings that affect its result) and *outputs* (the files it produces, like `dist/`). Those declarations do double duty: they let the orchestrator order and parallelize tasks now, and they are the exact information caching and affected-detection need later. Getting inputs and outputs honest is the unglamorous work that makes everything above this rung trustworthy. Turborepo and Nx differ in philosophy — Turborepo is deliberately minimal and config-light; Nx is a richer platform with plugins, generators, and project inference — but both rest on this same graph-plus-task-config foundation.

**Handle:** a `turbo.json` or Nx pipeline config that runs `build`/`test`/`lint` across packages in topological order, with task dependencies and per-task inputs/outputs declared.

---

## Rung 6 — [Intermediate] Affected and Incremental Builds from the Graph

**Cluster: affected set; git base ref; fan-out from shared libs; incremental builds; why honest inputs matter**

Once the orchestrator knows the graph and each task's inputs, it can answer the question that makes large monorepos viable: *what actually needs to run for this change?* You give it a git base ref (commonly the merge target, e.g. `origin/main`), it diffs to find changed files, maps those to the packages that contain them, then walks the graph to add every downstream dependent. That set — changed packages plus everything that transitively depends on them — is the *affected set*, and running tasks only on it (`nx affected`, `turbo run ... --filter=[origin/main]`) is the difference between a CI run that takes two minutes and one that takes forty.

The fan-out is asymmetric and worth internalizing: editing a leaf app affects only that app; editing a shared base library affects every package downstream of it. This is *why* dependency-graph hygiene and small, well-factored shared packages pay off — they keep the typical affected set small. "Affected" is only as correct as your task inputs: if a task's inputs omit a file it really reads, the tool may skip a package that should have rebuilt (a false negative — dangerous); if inputs are too broad, you rebuild things that didn't truly change (a false positive — merely wasteful). Incremental builds — reusing prior results for the unaffected part — depend on the same honest inputs, which is what sets up caching on the next rung.

**Handle:** a demonstrated affected-only run against a base ref, showing that a leaf change rebuilds little and a shared-library change fans out to its dependents, with the input config that makes it correct.

---

## Rung 7 — [Advanced] Local and Remote Build Caching

**Cluster: content hashing; cache keys; cache hit/miss; replaying outputs and logs; local vs remote cache; shared-cache trust**

Caching is what turns "only build what's affected" into "often build almost nothing." The orchestrator computes a *cache key* by hashing a task's inputs — source files, the resolved versions of its dependencies, its config, relevant environment variables, and the task command itself. If a task has run before with that exact key, the result is a *cache hit*: the tool restores the stored outputs (the `dist/` files) and replays the captured logs instead of executing the task. A *cache miss* means something in the inputs changed and the task runs for real, then its result is stored under the new key. This is purely content-based; nothing about timestamps or "did it run recently" enters into it.

Local caching speeds up your own machine. *Remote caching* (Turborepo's remote cache, Nx's remote/cloud cache) shares that store across machines, so CI can reuse what a teammate already built, and you can reuse what CI built. The leverage is enormous and so are the failure modes: an input you forgot to declare causes a *wrong* cache hit that serves stale output — the most insidious bug in the whole system — while an over-broad input quietly destroys your hit rate. A shared cache is also a trust boundary: anything that can write to it can hand other machines arbitrary build outputs, so write access must be controlled. Correct, minimal, complete inputs are the entire game; this rung is where the input discipline from rungs 5 and 6 finally pays off.

**Handle:** local caching demonstrated (second run is a near-instant cache hit), remote caching configured so a second machine or CI reuses artifacts, plus a written note on cache-key inputs and the trust model.

---

## Rung 8 — [Advanced] Package Boundaries and Enforced Dependency Rules

**Cluster: internal package design; public surface/exports; Nx tags and module-boundary rules; import restrictions; preventing the tangle**

A monorepo with no rules trends toward a single tangled blob: any package can import any other, including reaching into another package's internal files, and within a year the dependency graph is a hairball nobody can refactor safely. Boundaries are the antidote. First, each internal package has a deliberate *public surface* — the entry points it exports (its `exports`/`main`) — and consumers depend on that surface, not on deep internal paths. Second, you encode *who may depend on whom* and enforce it automatically, so violations fail in CI rather than accumulating silently.

The mechanisms are concrete. Nx provides *tags* and module-boundary lint rules: you tag packages (`type:app`, `type:feature`, `type:util`, `scope:checkout`) and write constraints like "apps may depend on features, features may not depend on other features, nothing may depend on apps." ESLint import-restriction rules and TypeScript path configuration can achieve similar guards in any setup. The point is the same regardless of tool: the dependency graph is an architectural document, and enforced rules keep it legible as the repo grows from ten packages to two hundred. This is where a monorepo stops being a convenience and becomes an architecture you can defend.

**Handle:** an enforced boundary rule (Nx tags/constraints or equivalent lint config) that fails CI when a forbidden import is added, plus a one-paragraph rationale for the layering it encodes.

---

## Rung 9 — [Expert] TypeScript Project References, Versioning, and Publishing

**Cluster: project references; `composite`; path mapping; build mode; Changesets; fixed vs independent versioning; `workspace:` rewriting on publish**

Two advanced concerns converge here. The first is making TypeScript scale across packages. *Project references* let each package be its own TS project that explicitly references the packages it consumes; with `composite` enabled and build mode (`tsc -b`), the compiler type-checks and emits in topological order and reuses prior results incrementally — the type-level analogue of the build graph. *Path mapping* (`paths` in `tsconfig`) lets imports resolve to source during development. The gotchas are real (declaration outputs, build vs no-emit, keeping references in sync), and this is precisely the kind of detail to verify against current TypeScript docs rather than recall.

The second is releasing packages. *Changesets* is the common JS-monorepo flow: each meaningful change drops a small "changeset" file declaring which packages changed and at what semver bump; at release time the tool aggregates these into version bumps and a changelog, then publishes. The pivotal decision is *fixed* (lockstep) versioning — every package shares one version and bumps together, simple but noisy — versus *independent* versioning, where each package moves on its own, accurate but requiring the tool to track per-package changes. On publish, `workspace:` specifiers must be rewritten to real semver ranges so external consumers get a valid package; understanding that rewrite is what keeps an internally-linked repo publishable. Together, project references and Changesets are the build-and-release backbone of a mature monorepo.

**Handle:** TypeScript project references configured so types resolve and build incrementally across packages, plus a working Changesets flow that versions and (dry-run) publishes, with a written fixed-vs-independent decision.

---

## Rung 10 — [Master] CI Strategy, Scaling, and When a Monorepo Is the Wrong Call

**Cluster: monorepo CI design; sharding; generators/codegen and conventions; the scaling story (Bazel, remote execution, sparse checkout); when NOT to use a monorepo; migration in both directions**

At the top rung the pieces become one strategy. A monorepo CI pipeline runs only the *affected* set against the PR's base ref, shares a *remote cache* so nothing is rebuilt that any machine already built, and *shards* the remaining work across parallel runners to cut wall-clock time. *Generators/codegen* (Nx generators, repo scaffolding scripts) make new packages conform to conventions automatically — correct config, boundaries, tags, and CI wiring from birth — so the repo stays consistent as it grows rather than drifting. Designing this pipeline coherently, and knowing which knob to turn when CI gets slow, is the core master-level skill.

The other half of mastery is knowing the limits. The scaling story is real: as a repo reaches very large size, graph computation, install time, CI minutes, and even VCS performance start to hurt, and heavier tooling exists for it — Bazel with fine-grained caching and remote execution, sparse or partial checkouts, build farms. Name these honestly without inflating them; most JS teams never need Bazel, and reaching for it early is its own mistake. And know when a monorepo is simply the wrong call: loosely coupled teams, genuinely independent release cadences, or a tooling tax that exceeds the integration benefit all argue for polyrepo or a split. A master can stand up a monorepo from nothing *and* recommend against one, can migrate in either direction with eyes open, and verifies every tool-specific claim — flags, defaults, and especially performance numbers — against current docs instead of memory.

**Handle:** a written monorepo CI-and-scaling strategy for a concrete repo — affected + remote cache + sharding + a generator for new packages — that also states explicitly the conditions under which you would recommend NOT using a monorepo.
