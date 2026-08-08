# Filtering and Ordered Task Execution
> **Target the right slice, build in the right order**: scope workspace commands to exactly the packages that matter, then let pnpm sequence them correctly.

**Tier:** Advanced  ·  **Lesson handle:** In a multi-package workspace, run a build filtered to one package plus everything that depends on it, and separately build only packages changed since the main branch — explaining the topological order pnpm chose.

---

## Intuition

Imagine a factory floor with a dozen assembly stations. Station A produces raw castings. Station B machines those castings into parts. Station C does final assembly. Station D packages the result.

If you change the design of Station A's casting, you cannot just re-run A in isolation and call it done — B, C, and D all consume something that A produces. You need to rebuild the whole downstream chain. But you also do not need to touch any of the other independent stations that are working on a completely different product line.

A monorepo is that factory floor. Your packages are the stations. The dependency graph tells you who feeds whom. pnpm's `--filter` flag is the tool that lets you say "start from this station and re-run everything downstream." Its topological ordering guarantee means stations always run in the right sequence — no station starts before its upstream supplier has finished.

Without filtering, every CI run would rebuild every package in the entire monorepo, even the ones that nobody touched. Without topological ordering, you might try to build Station C before Station A has produced anything, and the build would fail with a baffling missing-module error. Both problems get worse as a monorepo grows. Filtering and ordered execution are the two mechanisms that keep large monorepos tractable.

---

## What's Actually Happening

### The workspace graph

When pnpm resolves a workspace, it reads every `package.json` and builds an internal directed acyclic graph (DAG). Each node is a package. Each edge represents a `dependencies` or `devDependencies` entry that points to another workspace member (identified by the `workspace:` protocol, covered in L07).

This graph has two important properties pnpm exploits:

1. **Reachability** — given any node, pnpm can walk the graph to enumerate all ancestors (packages that this one depends on) and all descendants (packages that depend on this one).
2. **Topological sort** — for any subset of the graph, pnpm can produce an ordering where every package appears after all packages it depends on. This is the ordering used for sequential recursive runs.

### The --filter flag

`--filter` (short: `-F`) is a predicate over the workspace graph. You pass it one or more selectors, and pnpm restricts the command to the matching set. Multiple `--filter` flags are unioned (OR logic). Selectors come in several forms:

| Selector form | Meaning |
|---|---|
| `@scope/pkg` | Exactly that package by name |
| `./path/to/pkg` | Package rooted at that directory |
| `...@scope/pkg` | That package plus all its **dependents** (things that depend on it) |
| `@scope/pkg...` | That package plus all its **dependencies** (things it depends on) |
| `...@scope/pkg...` | Both directions: dependents AND dependencies |
| `{./packages/**}` | All packages matching a glob path |
| `[origin/main]` | All packages with uncommitted changes relative to a git ref |
| `...[origin/main]` | Changed packages plus their dependents |

The ellipsis (`...`) is the propagation operator. Think of it as "and everything connected in this direction." Three dots before the name: "pull dependents upstream." Three dots after the name: "push dependencies downstream." Three dots on both sides: "the whole neighborhood."

### Topological ordering in practice

When you run `pnpm -r build`, pnpm walks the dependency graph and determines which packages can run concurrently (those with no pending dependencies) and which must wait. It uses a streaming topological sort — as soon as a package finishes, pnpm immediately unblocks all packages that were waiting on it.

The `--parallel` flag bypasses this ordering entirely — all matching packages start at the same time, regardless of dependencies. This is appropriate for tasks that do not produce artifacts that other packages consume (linting, unit tests, type-checking in isolation). It is dangerous for build tasks where one package imports compiled output from another.

The `--stream` flag interleaves output from parallel processes in real time, prefixed by package name. Without it, pnpm buffers each package's output and prints it only when that package finishes, which keeps the log readable but delays feedback.

### How `[origin/main]` diffing works

When you write `[origin/main]` in a filter, pnpm shells out to `git diff --name-only origin/main...HEAD` (or equivalent), collects the changed files, maps each file back to the workspace package it belongs to, and uses that set as the initial filter. If you add `...` before the selector, pnpm then expands the set to include all packages that transitively depend on any changed package. This is the mechanism that makes CI "build only what changed" actually safe: it not only skips unaffected packages, it also ensures that downstream consumers of changed packages are re-tested.

---

## The Workflow (copy this)

The following steps assume you already have a workspace set up (covered in L07). The workspace looks like this:

```
my-monorepo/
  pnpm-workspace.yaml
  package.json          ← workspace root
  packages/
    utils/              ← @myco/utils  (no workspace deps)
    core/               ← @myco/core   (depends on @myco/utils)
    api/                ← @myco/api    (depends on @myco/core)
    web/                ← @myco/web    (depends on @myco/core)
    docs/               ← @myco/docs   (depends on @myco/web)
```

The dependency chain is: `utils` → `core` → `api` and `core` → `web` → `docs`.

```mermaid
flowchart TD
    utils["@myco/utils"] --> core["@myco/core"]
    core --> api["@myco/api"]
    core --> web["@myco/web"]
    web --> docs["@myco/docs"]
```
*The DAG every `--filter` example in this lesson operates on: `utils` sits at the root, `docs` is the furthest leaf.*

**Step 1 — Verify the graph pnpm sees.**

```bash
pnpm list -r --depth 0
```

This lists every workspace package. Confirm the names match what you expect before writing any filters.

**Step 2 — Run a build for a single package, no propagation.**

```bash
pnpm --filter @myco/core build
```

Only `@myco/core` runs. Nothing else. Use this to quickly iterate on a single package when you know its dependencies are already built.

**Step 3 — Run a build for a package plus all its dependencies.**

```bash
pnpm --filter @myco/core... build
```

Ellipsis after the name: pnpm first builds `@myco/utils`, then `@myco/core`. Order is guaranteed: `utils` finishes before `core` starts.

**Step 4 — Run a build for a package plus all its dependents.**

```bash
pnpm --filter ...@myco/core build
```

Ellipsis before the name: pnpm builds `@myco/core`, then `@myco/api`, `@myco/web`, and then `@myco/docs`. This is the "I changed core, rebuild everything that uses it" command.

**Step 5 — Build only packages changed relative to main.**

First, make sure `origin/main` is up to date:

```bash
git fetch origin main
```

Then run:

```bash
pnpm --filter "[origin/main]" build
```

pnpm diffs your current HEAD against `origin/main`, finds which packages have changed files, and runs `build` only in those packages. No topological propagation — only the directly changed packages.

**Step 6 — Build changed packages plus everything downstream of them.**

```bash
pnpm --filter "...[origin/main]" build
```

This is the full CI-safe incantation: find what changed, expand to include every package that consumes any changed package, then build the whole set in dependency order.

**Step 7 — Run a task in parallel across all packages (order-independent tasks).**

```bash
pnpm -r --parallel lint
```

All packages run `lint` simultaneously. Because linting does not consume build artifacts from sibling packages, concurrency is safe and fast.

**Step 8 — Combine multiple filters.**

```bash
pnpm --filter @myco/api --filter @myco/docs build
```

Both filters are unioned. pnpm builds exactly `@myco/api` and `@myco/docs`. You can mix selector forms freely:

```bash
pnpm --filter "...[origin/main]" --filter @myco/docs build
```

This means: changed packages and their dependents, plus `@myco/docs` unconditionally.

**Step 9 — Filter by directory glob.**

```bash
pnpm --filter "./packages/**" build
```

Matches every package whose root lives under `packages/`. Useful when your workspace has multiple top-level directories (`packages/`, `apps/`, `tools/`) and you only want to target one tier.

**Step 10 — Dry-run to see what would execute.**

pnpm does not have a built-in `--dry-run` for recursive commands, but you can use `list -r` filtered:

```bash
pnpm list -r --filter "...[origin/main]" --depth 0
```

This shows you which packages match the filter without running anything, so you can verify the selection before committing to a long build.

---

## Produce the Artifact

Here is a complete worked example you can drop into a real workspace. The scenario: you have just pushed a change to `@myco/utils` and you want to rebuild everything affected.

### 1. Set up the workspace

`pnpm-workspace.yaml`:
```yaml
packages:
  - 'packages/*'
```

`packages/utils/package.json`:
```json
{
  "name": "@myco/utils",
  "version": "1.0.0",
  "scripts": {
    "build": "echo 'building utils...' && tsc -p tsconfig.json"
  }
}
```

`packages/core/package.json`:
```json
{
  "name": "@myco/core",
  "version": "1.0.0",
  "dependencies": {
    "@myco/utils": "workspace:*"
  },
  "scripts": {
    "build": "echo 'building core...' && tsc -p tsconfig.json"
  }
}
```

`packages/api/package.json`:
```json
{
  "name": "@myco/api",
  "version": "1.0.0",
  "dependencies": {
    "@myco/core": "workspace:*"
  },
  "scripts": {
    "build": "echo 'building api...' && tsc -p tsconfig.json"
  }
}
```

`packages/web/package.json`:
```json
{
  "name": "@myco/web",
  "version": "1.0.0",
  "dependencies": {
    "@myco/core": "workspace:*"
  },
  "scripts": {
    "build": "echo 'building web...' && tsc -p tsconfig.json"
  }
}
```

### 2. Run the "changed + dependents" build

```bash
# Simulate: you edited a file in packages/utils/
git fetch origin main

pnpm --filter "...[origin/main]" build
```

**Expected output (sequential, topological order):**

```
Scope: 4 of 4 workspace projects
packages/utils build$ echo 'building utils...' && tsc -p tsconfig.json
│ building utils...
└─ Done in 1.2s
packages/core build$ echo 'building core...' && tsc -p tsconfig.json
│ building core...
└─ Done in 0.9s
packages/api build$ echo 'building api...' && tsc -p tsconfig.json
│ building api...
└─ Done in 0.8s
packages/web build$ echo 'building web...' && tsc -p tsconfig.json
│ building web...
└─ Done in 0.7s
```

Notice pnpm tells you "Scope: 4 of 4 workspace projects" — you can see immediately which packages are in scope. `utils` builds first. `core` waits for `utils`. `api` and `web` both depend only on `core`, so they run concurrently after `core` finishes.

### 3. Verify the filter selection first

```bash
pnpm list -r --filter "...[origin/main]" --depth 0
```

```
Legend: production dependency, optional only, dev only

@myco/utils@1.0.0 packages/utils
@myco/core@1.0.0 packages/core
@myco/api@1.0.0 packages/api
@myco/web@1.0.0 packages/web
```

Four packages in scope. If you had expected three and got four, this is where you catch it.

### 4. A CI pipeline fragment (GitHub Actions)

```yaml
jobs:
  build-affected:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0        # full history needed for git diff

      - uses: pnpm/action-setup@v3

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - run: git fetch origin main

      - name: Build affected packages
        run: pnpm --filter "...[origin/main]" build

      - name: Test affected packages
        run: pnpm --filter "...[origin/main]" test
```

Key detail: `fetch-depth: 0` is required. Without it, GitHub Actions performs a shallow clone (depth 1), and `git diff origin/main...HEAD` fails because the ancestor commits are not present.

---

## Pitfalls

### Pitfall 1: Forgetting `fetch-depth: 0` in CI

**Symptom:** `pnpm --filter "[origin/main]" build` runs no packages in CI, or fails with a git error about missing commits.

**Cause:** The CI runner performed a shallow clone. `origin/main` is not reachable from `HEAD`, so the diff returns nothing or throws.

**Fix:** Add `fetch-depth: 0` to your `actions/checkout` step (or the equivalent in your CI system). Also run `git fetch origin main` explicitly before the pnpm filter command.

---

### Pitfall 2: Using `--parallel` for build tasks that share artifacts

**Symptom:** Builds fail with "Cannot find module" errors that work fine when run individually.

**Cause:** `--parallel` starts all packages simultaneously, so `@myco/core` starts building before `@myco/utils` has finished emitting its `dist/` folder. The import resolution fails because the artifact does not exist yet.

**Fix:** Drop `--parallel` for `build`. Use the default (topological) ordering, or use `--parallel` only for tasks like `lint` and `test` that read source files but do not import compiled output from sibling packages.

---

### Pitfall 3: The ellipsis direction is backwards

**Symptom:** You changed `utils` and wanted to rebuild everything downstream, but used `@myco/utils...` instead of `...@myco/utils`. You rebuilt `utils` and its dependencies (nothing — `utils` has none), but not `core`, `api`, or `web`.

**Cause:** The mnemonic trips people up because it feels backwards. Think of the dots as "spread in this direction on the graph."

**Fix:** Memorize the rule with a spatial metaphor. Dependents are "above" a package (they sit on top of it). To pull in what is above, the dots go before the name: `...@myco/utils`. Dependencies are "below." To pull in what is below, the dots go after: `@myco/utils...`. The dots point toward the layer you want to include.

---

### Pitfall 4: Forgetting that `[origin/main]` compares against the remote ref, not local main

**Symptom:** The filter picks up packages you did not expect — packages changed by commits on `main` that you have not merged yet.

**Cause:** `[origin/main]` diffs `HEAD` against `origin/main` as it exists on the remote. If `origin/main` is behind your local `main` (because someone else merged something), or if you have not fetched recently, the diff base is stale.

**Fix:** Always run `git fetch origin main` immediately before the filtered pnpm command. In CI, fetch as a dedicated step before any build step.

---

### Pitfall 5: Missing `"build"` script in some packages causes silent skip

**Symptom:** You run `pnpm -r build` and some packages seem to be silently skipped.

**Cause:** pnpm skips packages that do not have the requested script defined in their `package.json`. It does not error — it just moves on.

**Fix:** This is intentional behavior, but if you expect every package to have a `build` script and one is missing, you will not catch it from the output alone. Audit with `pnpm list -r --filter ".[...scripts.build]"` or a similar query. Alternatively, configure `"build": "exit 0"` as a no-op in packages where building is genuinely not needed, to make the intent explicit.

---

### Pitfall 6: Glob path filters require the `./` prefix

**Symptom:** `--filter "packages/**"` matches nothing.

**Cause:** Path-based selectors must start with `./`. Without it, pnpm interprets the string as a package name, not a path glob.

**Fix:** Write `--filter "./packages/**"`. Always lead path selectors with `./`.

---

### Pitfall 7: `--stream` output is hard to read in large parallel runs

**Symptom:** When running `--parallel --stream`, the terminal becomes a wall of interleaved output from a dozen packages at once, making it impossible to find failures.

**Cause:** `--stream` interleaves output in real time across all concurrently running packages. In a large workspace, this is overwhelming.

**Fix:** Drop `--stream` and let pnpm buffer output per package (the default). Each package's full output appears together when that package finishes. You lose live feedback but gain readable grouped output. Alternatively, use `--reporter=append-only` (if available in your pnpm version — check current docs) for a middle ground.

---

### Pitfall 8: Workspace packages not linked yet so the graph is incomplete

**Symptom:** You add a new `workspace:*` dependency in a `package.json` but the filter does not traverse that edge.

**Cause:** pnpm reads the installed dependency graph, not just `package.json` files in isolation. If you have not run `pnpm install` since adding the new dependency, the symlinks do not exist and pnpm cannot see the edge.

**Fix:** Always run `pnpm install` after adding or changing workspace dependencies before running filtered commands. In CI, `pnpm install --frozen-lockfile` handles this automatically as long as the lockfile was committed after the change.

---

## Terms Used

**--filter / -F**
The pnpm flag that restricts a recursive command to a subset of workspace packages. Accepts name selectors, path selectors, git diff selectors, and combinations thereof.

**Propagation operator (`...`)**
The three dots used in filter selectors to expand a package selection to include its dependents (prefix: `...pkg`) or its dependencies (suffix: `pkg...`) transitively.

**Dependent**
A package that lists another package in its `dependencies` or `devDependencies`. If `@myco/web` depends on `@myco/core`, then `@myco/web` is a dependent of `@myco/core`.

**Dependency**
A package that a given package relies on. `@myco/core` is a dependency of `@myco/web`.

**Topological sort / topological ordering**
An ordering of nodes in a directed acyclic graph such that every node appears after all nodes it has an edge from. In a monorepo build context: every package builds after all packages it imports from.

**DAG (Directed Acyclic Graph)**
The data structure pnpm uses to represent the workspace. Directed because dependencies flow one way; acyclic because circular dependencies are disallowed (package A cannot depend on package B if B depends on A).

**`--parallel`**
A flag that bypasses topological ordering and runs a command in all matching packages simultaneously. Safe for order-independent tasks; dangerous for builds with inter-package artifact dependencies.

**`--stream`**
A flag that interleaves output from all concurrently running packages in real time, prefixed by package name. Trades readability for immediacy.

**`-r` / `--recursive`**
Run a command in all workspace packages. Implied when using `--filter` in most contexts, but explicit `-r` is needed when no filter is supplied and you want all packages.

**Git ref selector (`[origin/main]`)**
A filter selector that uses `git diff` to identify packages containing files changed since the specified git ref. Enables "build only what changed" CI patterns.

**`--frozen-lockfile`**
A flag for `pnpm install` that fails if the lockfile would need to be updated. Guarantees CI installs match exactly what was committed.

**Shallow clone**
A git clone with limited history (e.g., only the latest commit). Breaks git-ref-based filtering because the diff base commit is not present in the repository.

**`workspace:*`**
The protocol used in `package.json` to declare a dependency on another package in the same workspace, resolved through pnpm's local symlink mechanism rather than the registry.

---

## Going Deeper

### What to study next

**pnpm's `--filter-prod` flag** — like `--filter`, but restricts the traversal to production dependencies only, excluding `devDependencies` edges. Useful when building a production deploy artifact that should not trigger rebuilds based on dev-only tooling changes.

**`pnpm exec` with filters** — you can use `--filter` not just with script names but with `pnpm exec` to run arbitrary binaries in the filtered package set. Handy for one-off operations like `pnpm --filter @myco/core exec tsc --noEmit`.

**Affected-package detection with Nx or Turborepo** — pnpm's `[origin/main]` detection works at file-to-package granularity. Tools like Turborepo layer on top of pnpm and add task-level caching and more sophisticated change detection (including detection based on inputs to specific tasks, not just files in a package). These are worth understanding once `--filter "[origin/main]"` starts feeling insufficient.

**CI store caching strategies (L10 preview)** — filtering speeds up what you run; caching speeds up the runs themselves by skipping work whose inputs have not changed. The final lesson covers how to mount the pnpm store as a CI cache layer so even the packages you do run finish faster.

**pnpm `--workspace-concurrency`** — controls the maximum number of packages that run in parallel during a topological build. Defaults to a sensible value based on CPU count, but you can tune it for CI environments where memory is the bottleneck rather than cores.

### Bridge to L09

L08 gave you control over which packages run and in what order. L09 raises the next governance question: once you have a healthy monorepo with precise build control, how do you stop dependency versions from drifting apart across packages? The answer is pnpm's catalog feature and the `overrides` field — a centralized version authority that lets you pin a version once in the root and have it flow to every package, and surgically force a transitive dependency to a specific version when a security advisory demands it.

---

*Verify all flag names and options against the current pnpm documentation before using in production — pnpm evolves quickly and flag behavior can change across major versions.*
