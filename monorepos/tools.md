# Monorepos: Tools

> The staff engineer's instrument panel — the handful of tools that let you see the graph, run only what changed, cache the rest, and prove nothing rotted, plus what each one is blind to.

A monorepo has no single "tool." It has a stack of them, each answering one question the layer below cannot: the package manager answers *what is installed and linked*, the orchestrator answers *what runs and in what order*, the cache answers *what can be skipped*, the affected engine answers *what this change touched*, and the boundary linter answers *is the architecture still legal*. The staff move is not memorizing flags — it is knowing which instrument reads which fault, and configuring them **before** an incident so the graph, the cache keys, and the boundaries are already legible when you are under pressure. Everything here builds on the vocabulary in [concepts.md](./concepts.md); if a term feels thin, that ladder is where it's grounded.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Package manager workspaces** (pnpm / yarn / npm) | "What packages exist, what's installed, and what's linked to what?" | Install failures, phantom-dependency bugs, "works on my machine," lockfile churn |
| **`pnpm why` / `pnpm list` / `nx graph`** | "Why is this package here, and who depends on whom?" | Unexpected version resolution, mystery rebuilds, cycle hunting, reading fan-out |
| **Task orchestrator** (Turborepo / Nx) | "What tasks run, in what order, and can they parallelize?" | Slow or wrongly-ordered builds, flaky task sequencing, wiring CI |
| **Affected engine** (`turbo --filter` / `nx affected`) | "What does *this diff* actually require me to build and test?" | Every PR; CI that rebuilds the world; scoping a change's blast radius |
| **The build cache** (local + remote) | "Have these exact inputs been built before?" | Repeat builds, CI reuse across machines, and — when it lies — stale-output bugs |
| **Boundary linter** (Nx tags / ESLint import rules) | "Is any package importing something it's not allowed to?" | Preventing the tangle; failing CI on architecture violations |
| **Changesets** | "What changed, at what semver bump, and what's the changelog?" | Versioning and publishing packages out of the repo |
| **TS project references** (`tsc -b`) | "Do types resolve and type-check incrementally across packages?" | Slow type-checks, cross-package type errors, editor 'cannot find module' |

---

## Core tools, deeply

### The package manager (pnpm / yarn / npm workspaces)

**What it is.** The layer that turns a folder of packages into one project: a `workspaces` array (npm/yarn) or `pnpm-workspace.yaml` (pnpm) declares the package globs, a single root install produces one lockfile, and local packages link to each other on disk via the `workspace:` protocol instead of the registry.

**How a staff engineer actually uses it.** Not "run install and hope." You treat the **lockfile as evidence** and the **install layout as a suspect**. When someone reports "it builds in CI but not locally," your first instinct is that the two machines resolved `node_modules` differently — so you reach for `pnpm why <pkg>` to see *why* a package is present and which dependency pulled it in, and `pnpm list` to see the actual resolved tree, not the declared one. On pnpm you lean on the strict symlinked layout deliberately: it converts phantom dependencies from a lurking production bug into an immediate resolution error at dev time. That is the whole reason serious monorepos standardize on it (see the standalone [pnpm guide](../pnpm/_index.md) for the store internals).

**One power move.** When a build is nondeterministic across machines, diff the *resolved* trees, not the manifests. Two `package.json` files can be identical while their installed graphs differ because of hoisting or a drifted lockfile — `pnpm why` on the offending import usually names the culprit in one shot.

**Blind spot.** The package manager knows what is *installed and linked*. It has no idea what your code actually *imports at runtime*. A dependency you declared but never use looks fine to it; a hoisted package you import without declaring (a phantom dep) looks fine to it under a flat layout. It cannot tell you your task graph is slow, your cache is stale, or your architecture is tangled — those are other instruments.

### The task orchestrator (Turborepo / Nx)

**What it is.** A layer above the package manager that reads the dependency graph and runs tasks in topological order with safe parallelism. You declare tasks once — `turbo.json` for Turborepo, `nx.json` plus project config for Nx — including each task's dependencies (`"dependsOn": ["^build"]`, where `^` means "upstream first"), its **inputs** (files/settings that affect the result), and its **outputs** (`dist/`, etc.).

**How a staff engineer actually uses it.** The tutorial teaches you to make `build` work. The staff job is making **inputs and outputs honest**, because those two declarations are load-bearing for everything above: ordering now, and caching plus affected-detection later. When you add a task, you interrogate it: does it read a file the inputs don't list (a future stale-cache bug), or does it declare an input so broad that every run misses cache (a hit-rate killer)? Turborepo is deliberately minimal and config-light; Nx is a platform with plugins, inferred targets, and generators. Pick on team size and appetite for config, not hype — but treat both as the same graph-plus-task-config engine underneath.

**One power move.** Before trusting a pipeline, do a *dry* planning pass — have the orchestrator print the task graph it *would* run for a given command without executing it. If the plan runs `build` in a dependent before its dependency, or fans out to packages you didn't expect, your `dependsOn` or inputs are wrong, and you've found it in seconds instead of mid-incident.

**Blind spot.** The orchestrator trusts your declarations absolutely. It cannot detect an input you *forgot* to declare — it will happily order, cache, and skip based on a false picture. It also can't tell you whether a task *should* exist or whether its output is *correct*; it only guarantees order and parallelism given what you told it.

### The build cache (local and remote)

**What it is.** A content-addressed store. The orchestrator hashes a task's inputs — source files, resolved dependency versions, config, relevant env vars, and the command itself — into a **cache key**. Same key seen before is a **hit**: outputs and logs are replayed, the task never runs. New key is a **miss**: it runs, then stores its result. Remote caching shares that store across machines so CI reuses what a teammate built and vice versa.

**How a staff engineer actually uses it.** You treat the cache as a **correctness surface, not just a speed knob**. The dangerous failure is not a slow build — it's a *wrong hit*: an undeclared input changed, the key didn't, so the cache serves stale output and everyone downstream builds on a lie. So you audit cache keys the way you'd audit auth: what goes into this hash, and is anything that affects output left out (a generated file, an env var, a tool version)? You also treat the remote cache as a **trust boundary** — anything with write access can hand every other machine arbitrary build artifacts, so write credentials are scoped tightly (typically CI writes, developers read).

**One power move.** When you suspect a stale-cache bug, don't guess — force a clean, cacheless run of the suspect task and compare its output to the cached one. If they differ, you've proven an input is missing from the key; now you hunt *which* file the task reads that the inputs don't list. This turns "the cache is haunted" into a bounded search.

**Blind spot.** The cache is purely content-based. It knows nothing about *time*, *intent*, or *correctness* — only whether these exact declared inputs produced output before. It cannot know that the "input" you omitted mattered. Garbage-in-key, garbage-hit-out.

### The affected engine (`turbo --filter` / `nx affected`)

**What it is.** The thing that makes large monorepos viable. Given a git base ref (usually the merge target, e.g. `origin/main`), it diffs to find changed files, maps them to the packages that contain them, then walks the graph to add every transitive dependent. That set — changed packages plus everything downstream — is the **affected set**, and running tasks only on it turns a 40-minute CI run into a 2-minute one.

**How a staff engineer actually uses it.** You internalize the **asymmetry**: editing a leaf app affects only that app; editing a shared base library fans out to everything below it. So when CI is slow, you don't just add runners — you ask *why the affected set is large*, and the answer is usually a bloated shared package that half the repo imports. The fix is architectural (split the shared lib), not operational. You also know the affected set is only as correct as your task inputs: a missing input yields a **false negative** — a package that should have rebuilt is skipped, the scary kind — while an over-broad input yields a harmless-but-wasteful **false positive**.

**One power move.** Pin the base ref to the PR's actual merge target, not a fixed branch tip that drifts. An affected run against the wrong base either under-tests (you diffed against something too new) or rebuilds the world (you diffed against something ancient). Getting the base ref right is half of getting affected right.

**Blind spot.** Affected reasons over the *declared* graph and the *declared* inputs. A dependency that exists at runtime but isn't declared (dynamic import, a config file read by convention, a generated artifact) is invisible to it — and invisible edges are exactly how a "safe, affected-only" run ships a break.

### The boundary linter (Nx tags / ESLint import rules)

**What it is.** The mechanism that keeps the dependency graph from rotting into a hairball. You tag packages (`type:app`, `type:feature`, `type:util`, `scope:checkout`) and declare constraints — "apps may depend on features, features may not depend on other features, nothing may depend on apps" — enforced as a lint rule that **fails CI** on a forbidden import. ESLint import-restriction rules and TypeScript path config achieve similar guards without Nx.

**How a staff engineer actually uses it.** As executable architecture. The dependency graph *is* an architectural document; a boundary rule is that document made unfailable. You add the rule the moment a layering decision is made, because a rule added after the violations exist just produces a wall of red you'll be tempted to suppress. You also police the **public surface** — packages depend on a sibling's declared `exports`, never a deep internal path — because deep imports are how "we'll refactor later" becomes "we can never refactor."

**One power move.** Encode the layering as a rule *before* the second violation, not after the twentieth. One failing import in a PR is a teachable moment; two hundred pre-existing violations are a suppression file.

**Blind spot.** The linter enforces the rules you wrote. It cannot tell you the rules are *wrong*, or that your layering doesn't match how the system actually needs to evolve. It catches illegal edges, not bad architecture.

---

## Choosing under pressure

**"CI suddenly takes 40 minutes."** Reach for the **affected engine** first, not more runners. Confirm it's diffing against the right base ref and actually filtering. If affected is correct but still huge, the real question is graph shape — one shared package with too many dependents — and that's a `nx graph` / `pnpm list` investigation, then an architectural fix.

**"It builds in CI but not on my laptop" (or vice versa).** Reach for the **package manager**. This is almost always a resolution/layout difference — a drifted lockfile, hoisting, or a phantom dependency. `pnpm why` on the failing import and a diff of the resolved trees beats staring at manifests.

**"We shipped a stale build / the cache is haunted."** Reach for the **cache-key audit**. Force a clean cacheless run of the suspect task, compare to the cached output, and if they differ, hunt the input missing from the key. Do not "just clear the cache" and move on — that hides the bug until the next hit.

**"Someone imported across a boundary and broke the layering."** Reach for the **boundary linter**. If the rule exists, CI already caught it — read the violation. If it doesn't exist yet, this incident is the argument for adding it now, while there's exactly one violation to fix.

---

## Setup that pays rent

The staff move is that the incident is not the time to add the instrument. Configure these **before** you need them:

- **Honest task inputs and outputs, from the first task.** Every future guarantee — correct ordering, correct affected sets, correct cache hits — inherits from these declarations. A task whose inputs omit a file it reads is a stale-cache bug scheduled for later. Get them right when the task is small and you understand it, not during an incident when you don't.
- **The strict (symlinked) node_modules layout.** Adopting pnpm's strict layout early converts phantom dependencies from production surprises into dev-time resolution errors. Retrofitting it onto a repo that grew fat on hoisting is a migration; choosing it on day one is free.
- **A base-ref convention for affected runs.** Decide and document what CI diffs against (the PR merge target) so affected is correct by default rather than per-pipeline guesswork. A wrong base ref silently under-tests.
- **Remote cache with a scoped trust model.** Stand up remote caching *and* its access control together: who writes (usually CI), who reads (everyone). Bolting on write-access control after the cache is already shared is how you discover the trust boundary the hard way.
- **Boundary tags and rules while the repo is small.** Ten packages is the cheap time to encode layering; two hundred is the expensive time. The rule is nearly free when there's nothing to fix and nearly impossible when there's everything to fix.
- **A rendered graph you can actually look at.** Wire up `nx graph` (or the equivalent print) so that when a build fans out unexpectedly, you can *see* the forty dependents instead of theorizing about them.

---

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook for when these instruments disagree
- [concepts.md](./concepts.md) — the concept ladder these tools operate on
- [pnpm](../pnpm/_index.md) — the strict store and workspace protocol in depth
- [cicd-pipelines](../cicd-pipelines/_index.md) — where affected + cache + sharding become a pipeline
- [typescript](../typescript/_index.md) — project references and cross-package type-checking
