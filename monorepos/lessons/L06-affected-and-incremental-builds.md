# L06: Affected and Incremental Builds from the Graph

> **The question that makes big monorepos viable**: Compare against a base ref, map changed files to packages, walk the graph — and run only what a change can possibly affect.

**Tier:** Intermediate  ·  **Lesson handle:** A demonstrated affected-only run against a base ref showing a leaf change rebuilds little while a shared-library change fans out, with the input config that makes it correct.

---

## Intuition

Imagine you are the charge nurse at a busy emergency room on a Saturday night. The waiting room has sixty people in it. A bus accident just arrived — five passengers with real injuries. Your job is not to examine all sixty people in the waiting room before touching the bus patients. Your job is triage: figure out who is actually hurt, and figure out whether anyone in the waiting room has a condition that is directly linked to the bus accident (say, a family member who was in the vehicle and followed on their own). Treat the injured. Treat the connected. Leave the sixty-year-old with a sprained ankle from yesterday's gardening entirely alone — they will be seen in turn, but they are not part of this incident.

That is exactly what an affected build does in a monorepo.

Your monorepo is the waiting room. Every package is a patient. When a pull request arrives, the question is not "should we rebuild and test everything?" — it is "which packages were directly changed, and which packages depend on those changes, transitively?" The directly changed packages are the bus passengers. Their downstream dependents are the family members who followed. Everyone else stays in their seat.

This analogy carries further than it seems. The charge nurse's triage only works if the intake records are honest — if a patient was brought in with a head injury but the intake form says "sprained wrist," triage will make the wrong call. Likewise, affected builds only work if the tool has honest, complete information about what each package actually reads when it runs. We will come back to this. The integrity of the whole scheme depends on it.

One more thing the analogy gives us: the size of the affected set is not a fixed property of the monorepo — it is a property of the package graph topology. A well-designed ER routes patients so that a bus accident does not require waking up the whole hospital. A well-designed monorepo factors shared code into small, stable, well-bounded packages so that most changes stay local. The graph is not just an intellectual curiosity from Rung 4. It is the structural lever that controls how much work CI actually has to do.

---

## What's Actually Happening

### The core question

A monorepo with fifty packages could, in theory, run every build and every test on every pull request. That strategy works at small scale and collapses at large scale. The builds get slower. Developers start ignoring flaky tests in packages they did not touch. CI costs balloon. The monorepo, which was supposed to make things easier, becomes a tax on every change.

The way out is a simple, precise question: **given this specific set of changed files, which packages could possibly be affected?**

"Could possibly be affected" is the right framing. You are not asking "which packages will definitely behave differently." You cannot know that statically. You are asking which packages have a logical dependency — direct or transitive — on something that changed. Any package in that set *might* be affected. Any package outside that set *cannot* be affected (assuming the dependency graph is complete and honest).

This is a conservative approximation that errs toward doing more work, not less. A false negative — skipping a package that should have run — is dangerous. A false positive — running a package unnecessarily — is merely wasteful. Given that asymmetry, tools always err toward inclusion.

### Step 1: Pick a base ref

The very first thing an affected computation needs is a starting point for the diff. You need to ask: "changed compared to *what*?"

In local development, the natural base is often the main branch: `origin/main`. In CI, it is typically the merge target — the branch the pull request wants to merge into. The tool computes the set of files that differ between your current HEAD and that base ref.

This is where the concept of **merge-base** matters. When you branch off `main` and make two commits, `git diff origin/main` shows you the files you changed *plus* anything that landed on `main` after you branched. That is often not what you want — it would make your affected set include packages touched by other people's recent merges that have nothing to do with your change. Most tools use `git merge-base` implicitly (or the three-dot `...` diff notation), which finds the common ancestor between your branch and the base and diffs from there. The result is: "what did *I* change relative to where I branched from?"

Understanding this distinction matters when things go wrong. If your affected set is suspiciously large, the first thing to check is whether the base ref is resolving to the right commit.

### Step 2: Map changed files to packages

Once you have the set of changed files, you need to know which package owns each file. This is straightforward: every package has a root directory. A changed file at `packages/ui/src/Button.tsx` belongs to the `ui` package. A changed file at `apps/dashboard/pages/index.tsx` belongs to the `dashboard` app.

The mapping is done by the tool (Turborepo, Nx, etc.) based on the package locations it already knows from workspace configuration. This is one reason workspace configuration must be accurate — if a package exists but is not declared in `pnpm-workspace.yaml` or the `workspaces` field, its files cannot be mapped, and changes to it will be invisible to the affected computation.

### Step 3: Walk the graph to find dependents

Now you have the set of packages that were *directly* changed. But a change to a package also potentially affects every package that depends on it — directly or transitively. This is the graph walk.

The walk is downstream: starting from each directly changed package, follow the edges in the direction of "who depends on this?" and collect every package you reach. The result is the **affected set**: the directly changed packages plus all their transitive dependents.

This is a standard graph traversal — breadth-first or depth-first, it does not matter — over the dependency graph you learned about in Rung 4. The traversal uses the same graph edges that the task orchestrator uses for ordering in Rung 5. The graph is doing a lot of work in this rung.

### Asymmetric fan-out: leaf vs. shared library

This is the most important thing to internalize at Rung 6, and it is worth dwelling on.

Consider two kinds of packages in a typical monorepo:

**A leaf app** — say, `apps/marketing-site` — depends on several shared packages, but nothing depends on it. It is a sink in the graph: edges come in, nothing goes out. When you change a file in `apps/marketing-site`, the affected set is exactly one package: `apps/marketing-site` itself. The graph walk from that node finds no downstream dependents, so the walk terminates immediately. CI runs one package's build and tests. Fast.

**A shared base library** — say, `packages/core-utils` — is depended on by eight other packages, and those packages are depended on by five apps. When you change a file in `packages/core-utils`, the affected set is `packages/core-utils` plus all eight of its direct dependents plus all five apps that depend on those eight packages — potentially fourteen packages, each of which must be built and tested. The graph walk fans out broadly. CI has a lot to do.

This asymmetry is not a flaw in the affected algorithm. It is the correct behavior. A change to `core-utils` *genuinely might* break everything that depends on it, and the only way to be confident is to run those builds and tests. The asymmetry is the system working as designed.

```mermaid
flowchart TD
  subgraph Leaf change
    L1["apps/marketing-site changes"] --> L2["Affected set: apps/marketing-site only"]
  end
  subgraph Shared library change
    S1["packages/core-utils changes"] --> S2["8 direct dependents"]
    S2 --> S3["5 apps downstream of those"]
    S3 --> S4["Affected set: 14 packages"]
  end
```

*A leaf change terminates the graph walk immediately; a shared-library change fans out through every transitive dependent.*

But the asymmetry has a practical implication for how you design the graph. A shared package that everything depends on is a high-blast-radius package. Every change to it is expensive. If `core-utils` is a sprawling grab-bag of unrelated utilities — date formatting, HTTP helpers, string manipulation, color constants — then a change to one utility needlessly triggers rebuilds of everything that only uses the other utilities. The correct response is not to game the affected algorithm. It is to factor `core-utils` into smaller, more focused packages with smaller, more honest dependency sets. Then a change to `date-utils` only fans out to packages that actually use dates. This is one of the strongest practical arguments for good package boundary hygiene.

### Correctness depends on honest inputs

Here is where the ER analogy snaps back into focus. The affected algorithm is only as trustworthy as the inputs it uses to determine "did this package change?"

By default, a tool like Turborepo or Nx considers a package changed if any file in its source directory changed. But a build task might also read files outside that directory — a shared `tsconfig.base.json` at the repo root, an `.env` file, a lockfile. If you change `tsconfig.base.json` but the tool does not know to include it as an input for all TypeScript build tasks, those tasks will not appear in the affected set even though their outputs might genuinely change. The affected computation will produce a **false negative**: packages are skipped that should have run.

False negatives are the dangerous failure mode. A false positive — running a package unnecessarily because you over-declared its inputs — wastes CI time. A false negative ships a broken build because the tool told CI "nothing to do here" when there was actually something to do.

Tools let you declare task inputs explicitly:

In `turbo.json`:

```json
{
  "tasks": {
    "build": {
      "inputs": ["src/**", "../../tsconfig.base.json"],
      "outputs": ["dist/**"]
    }
  }
}
```

In `nx.json` (or a package-level `project.json`):

```json
{
  "targetDefaults": {
    "build": {
      "inputs": [
        "{projectRoot}/src/**",
        "{workspaceRoot}/tsconfig.base.json"
      ]
    }
  }
}
```

The principle is: **inputs should be the complete set of files that, if changed, could produce a different output.** Not just the source files. Think about config files, environment files, generated code, the lockfile (since a dependency version bump can change behavior), root-level scripts. If you are unsure whether something should be an input, the safe choice is to include it.

A subtle case: deleting a file is a change. If you remove a source file from a package, that package's build output will likely differ, and so will any package that imports from it. The git diff captures deletions alongside modifications and additions. The affected algorithm handles deletions correctly as long as the package mapping is still intact — which it always will be, because you are diffing against the base ref where the file existed.

### What "incremental build" means in this context

The phrase "incremental build" gets used in two related but distinct ways, and it is worth being precise.

The first meaning is what this lesson is primarily about: you run builds only for the affected set, skipping packages that are provably unaffected. The unaffected packages have not run at all — they are simply skipped. This is incremental at the package level.

The second meaning is within a single package: a compiler (TypeScript's `tsc --build` mode, for example) can reuse prior work by checking whether individual source files have changed since the last compilation and only reprocessing the ones that have. This is incremental at the file level, within a single package.

Both kinds of incrementalism use the same underlying idea — "nothing changed here, so the previous result is still valid" — but they operate at different granularities. At Rung 6, we are focused on the first kind. The second kind (which involves build caches and `tsbuildinfo` files) connects forward to Rung 9's discussion of TypeScript project references.

The relationship between affected builds and caching (Rung 7) is close but distinct. The affected algorithm tells you *which packages need to run*. Caching tells you *whether a package that needs to run actually needs to re-execute*, or whether a prior execution with the same inputs already produced the right output. You can have affected builds without caching (run the affected set from scratch every time). You can have caching without affected computation (run everything, but cache individual tasks). At scale, you want both: first narrow the set to what is affected, then cache within that set so that even affected tasks are often cache hits because the content hash matches.

### Base ref subtleties in CI

In local development, you typically have a full git history and can reference `origin/main` reliably. CI environments introduce complications.

**Shallow clones** are the most common trap. Many CI providers, by default, clone with a limited depth — often just enough to check out the current commit. If the base ref (`origin/main`) is not within that shallow history, `git merge-base` will fail or return a nonsensical result, and the affected computation will silently break. The fix is to configure your CI runner to fetch enough history, or to fetch the base ref explicitly before running affected commands.

For example, in a GitHub Actions workflow, you might need:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

Setting `fetch-depth: 0` fetches the complete history, which is always safe but slower. Some teams instead fetch only the specific base ref they need.

**The ref must exist locally.** If you pass `--base=origin/main` to an affected command but the remote-tracking ref `origin/main` has not been fetched, the tool will error. Always ensure the base ref is fetched before running affected computations in CI.

**Branch vs. merge-base semantics.** If your CI runs on every commit to a feature branch (not just on the PR), your base ref is still the merge target, not the previous commit. Running `nx affected --base=HEAD~1` computes "what changed in the last commit" — which is useful for certain workflows but not the same as "what is different from the main branch." Make sure you are asking the right question for your CI setup.

---

## The Workflow (Copy This)

This workflow uses both Turborepo and Nx syntax because teams differ. Choose the one that matches your toolchain. The concepts are identical; only the CLI flags differ.

**Setup assumption:** you have a monorepo with at least three packages: a shared library (`packages/utils`), a component library (`packages/ui`) that depends on `packages/utils`, and an application (`apps/web`) that depends on both. This gives you a short chain to observe fan-out on.

---

**Step 1: Make sure your base ref is fetchable.**

```bash
# In CI, ensure history depth is sufficient.
# Locally, just make sure you've fetched origin.
git fetch origin main
```

---

**Step 2: Make a leaf change and observe the affected set.**

Edit one file inside `apps/web` — add a comment to a component, anything trivial. Stage and commit it (or just leave it staged; most tools work from HEAD or from the working tree).

With Nx:

```bash
npx nx show projects --affected --base=origin/main --head=HEAD
```

This prints the list of affected project names. You should see only `web` (or whatever your app package is named). The shared libraries are untouched and have no downstream dependents to fan out to.

Then run the affected tasks:

```bash
npx nx affected -t build,test --base=origin/main --head=HEAD
```

Observe the run summary. Only `web` built and tested. The others were skipped.

With Turborepo:

```bash
npx turbo run build test --filter=...[origin/main]
```

The `[origin/main]` syntax means "packages changed relative to `origin/main`, plus their dependents." Again, with only `apps/web` changed, only `apps/web` runs.

---

**Step 3: Make a shared library change and observe fan-out.**

Revert your leaf change. Now edit a file inside `packages/utils` — the shared base library. Commit or stage it.

Run the same affected command:

```bash
npx nx show projects --affected --base=origin/main --head=HEAD
```

Now you should see `utils`, `ui`, and `web` — every package that transitively depends on `utils`. The walk from `utils` found `ui` (which directly depends on `utils`) and `web` (which depends on both `ui` and `utils`). Every node downstream is included.

Run the tasks:

```bash
npx nx affected -t build,test --base=origin/main --head=HEAD
```

Observe: all three packages run, in topological order. `utils` builds first, then `ui` (which needs the built `utils`), then `web` (which needs both).

---

**Step 4: Inspect and correct your input configuration.**

Open your `turbo.json` or `nx.json` and find the task definitions for `build` and `test`. Check whether the inputs include:

- All source files inside the package (`src/**`)
- Any shared config files at the repo root that affect the task (e.g., `tsconfig.base.json`, `.eslintrc.js`, `jest.config.base.js`)
- The lockfile, if a dependency version change could change behavior

Add any that are missing. This is not optional — missing inputs are future false negatives waiting to happen.

---

**Step 5: Verify CI base ref handling.**

Open your CI configuration file (`.github/workflows/ci.yml` or equivalent). Confirm:

1. The checkout step fetches enough history to include `origin/main` (or your merge target).
2. The affected command explicitly specifies the base ref rather than relying on a default that might not be set in all environments.
3. The base ref is fetched before the affected command runs.

---

## Produce the Artifact

The artifact for this lesson is a two-part side-by-side record plus the input config that makes it trustworthy. Format it as a document you commit to your repo's `docs/` folder or add as a comment in a code review.

```markdown
# Affected Build Verification — L06 Artifact

## Setup

Repo: <your monorepo name>
Tool: Nx / Turborepo (circle one)
Base ref: origin/main
Packages under test:
  - packages/utils      (shared base library — has dependents)
  - packages/ui         (depends on utils — has dependents)
  - apps/web            (depends on ui and utils — leaf app, no dependents)

---

## Run A: Leaf change (apps/web only)

Change made: <describe the trivial change you made in apps/web>

Affected set (output of `nx show projects --affected` or equivalent):
  - apps/web

Tasks run:
  - web:build
  - web:test

Tasks skipped (correctly):
  - utils:build, utils:test
  - ui:build, ui:test

Observation: Leaf change affected only the leaf. No fan-out.

---

## Run B: Shared library change (packages/utils)

Change made: <describe the trivial change you made in packages/utils>

Affected set:
  - packages/utils
  - packages/ui        (direct dependent of utils)
  - apps/web           (transitive dependent via ui and via direct dep on utils)

Tasks run (topological order):
  1. utils:build
  2. ui:build          (after utils:build)
  3. web:build         (after ui:build and utils:build)
  (test tasks interleaved similarly)

Observation: Shared library change fanned out to all downstream packages. Topological
order was respected — no package built before its dependencies.

---

## Input Config (the correctness guarantee)

### turbo.json (if using Turborepo)

\```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": [
        "src/**",
        "package.json",
        "tsconfig.json",
        "../../tsconfig.base.json"
      ],
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": [
        "src/**",
        "**/__tests__/**",
        "jest.config.*",
        "../../jest.config.base.js"
      ],
      "outputs": []
    }
  }
}
\```

### nx.json targetDefaults (if using Nx)

\```json
{
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": [
        "{projectRoot}/src/**",
        "{projectRoot}/package.json",
        "{workspaceRoot}/tsconfig.base.json"
      ],
      "outputs": ["{projectRoot}/dist"]
    },
    "test": {
      "inputs": [
        "{projectRoot}/src/**",
        "{workspaceRoot}/jest.config.base.js"
      ]
    }
  }
}
\```

### CI checkout configuration

\```yaml
# .github/workflows/ci.yml (excerpt)
- uses: actions/checkout@v4
  with:
    fetch-depth: 0   # full history so origin/main is reachable

- name: Fetch base ref
  run: git fetch origin main

- name: Run affected builds
  run: npx nx affected -t build test --base=origin/main --head=HEAD
\```

---

## Sign-off checklist

- [ ] Leaf change produced a single-package affected set
- [ ] Shared library change fanned out to all transitive dependents
- [ ] Topological order was correct in Run B
- [ ] Input config covers shared root config files
- [ ] CI fetches full history or explicitly fetches the base ref
- [ ] No false negatives observed (all changed packages appeared in affected set)
```

---

## Pitfalls

**Pitfall 1: The shallow-clone trap**

The tell: your CI affected run returns zero affected packages even when files clearly changed, or it errors with a message about a missing ref or unknown object. Alternatively, it returns an enormous affected set — everything — because it cannot find the merge-base and falls back to comparing against the initial commit.

Fix: add `fetch-depth: 0` to your checkout action (or the equivalent for your CI provider). If full-history fetches are too slow, at minimum fetch the specific base branch: `git fetch origin main --depth=50` and tune the depth until the merge-base is reachable. Document the depth you chose and why.

---

**Pitfall 2: Trusting affected with dishonest inputs**

The tell: a build passes CI on the PR, then breaks after merge, and the only change was in a shared config file (e.g., `tsconfig.base.json`, the root `.eslintrc`, a shared Jest config). The affected computation did not include that config file as an input for the relevant tasks, so changes to it were invisible.

Fix: audit your `inputs` declarations and ask: "What files, if changed, would make this task produce a different output?" Include every one of them. Pay special attention to files that live outside the package directory: root config files, generator templates, environment files. When in doubt, err on the side of over-declaring. A false positive costs CI minutes. A false negative costs a broken main branch.

---

**Pitfall 3: Equating "affected" with "changed"**

The tell: a developer says "I only changed `packages/utils`, why is `apps/web` being built?" They think affected means "changed packages only."

Fix: be explicit in your team's shared mental model. "Affected" means changed packages *plus all their transitive dependents*. The downstream packages must run because they might be broken by the upstream change — that is the entire point. A downstream package's build and tests are the only reliable way to detect a regression introduced by an upstream change. Document this in your contributing guide.

---

**Pitfall 4: Assuming affected covers non-code inputs by default**

The tell: you upgrade a dependency in the root `package.json` (or run `pnpm up` which changes the lockfile), and the affected set shows nothing — because no source files changed, just the lockfile.

Fix: declare the lockfile as an input for tasks where a dependency version change could affect output. In practice, it is often simpler to treat lockfile changes as "affect everything" by adding the lockfile to a global input. Both Turborepo and Nx support this at the `targetDefaults` level. Separately, be aware that some environment variables affect build output — if your build embeds `NODE_ENV` or reads from `.env`, those are inputs too.

---

**Pitfall 5: Ignoring that deleting a file is a change**

The tell: a developer removes a utility function from `packages/utils` and deletes the source file. CI runs the affected build, `utils` appears affected (correct), but downstream packages appear unaffected. Then those downstream packages fail at runtime because they imported the deleted function.

Fix: this is almost always a symptom of dishonest dependency declarations — the downstream packages were importing the deleted function but not declaring `packages/utils` as a dependency in their `package.json`. If the dependency is properly declared, the graph walk will include those packages in the affected set. Rung 3's lesson on phantom dependencies is directly relevant: packages that accidentally resolve a dependency through hoisting rather than declaring it will not appear as dependents in the graph, and the affected algorithm cannot help them.

---

**Pitfall 6: Using the wrong base ref for the context**

The tell: you run `nx affected --base=HEAD~1` thinking it will give you "everything I changed in this PR," but your PR has twelve commits. `HEAD~1` only shows the delta from the previous commit, not the full PR delta. You get a false negative for packages changed earlier in the PR history.

Fix: for PR-level affected computation, always use the merge target branch as the base (`origin/main`, `origin/develop`, etc.), not `HEAD~1`. Reserve `HEAD~1` for "what changed in my last commit" use cases, which are useful in some local development workflows. In CI, tie the base ref explicitly to the PR's base branch, which CI providers typically expose as an environment variable (`GITHUB_BASE_REF` on GitHub Actions, for example).

---

## Terms Used

- **affected set**: The union of directly changed packages and all packages that transitively depend on them. The complete set of packages that must run for a given change.
- **base ref**: The git reference (branch, tag, or commit SHA) that defines the "before" state for computing the diff. Usually the merge target branch.
- **changed files**: The set of files that differ between the current HEAD and the base ref, as computed by `git diff` (typically using merge-base semantics).
- **DAG (directed acyclic graph)**: The representation of package dependencies as a graph where edges point from dependents to dependencies, with no cycles.
- **dependent**: A package that depends on another. If `ui` declares `utils` as a dependency, then `ui` is a dependent of `utils`. Dependents are downstream.
- **downstream**: In the direction from a dependency toward the packages that use it. A change fans out downstream.
- **false negative (caching/affected)**: A case where a package is incorrectly excluded from the affected set (or incorrectly treated as a cache hit). It should have run but did not. Dangerous — can ship broken builds.
- **false positive (caching/affected)**: A case where a package is included in the affected set unnecessarily (or a cache miss fires when the output was actually the same). It ran when it did not need to. Wasteful but safe.
- **fan-out**: The spreading of the affected set through the graph when a shared package changes. A leaf change has zero fan-out. A widely-depended-on package has high fan-out.
- **incremental build**: Running builds only for the part of the codebase that has changed, reusing prior results for the rest. At the package level, this means the affected set. At the file level within a package, it means tools like `tsc --build`.
- **merge-base**: The most recent common ancestor commit between two branches. Used by `git diff branch1...branch2` (three-dot syntax) to show what changed on one branch relative to where it diverged, excluding unrelated changes on the other branch.
- **monorepo**: A single version-controlled repository containing multiple packages or projects managed together.
- **package**: A discrete unit of code in the monorepo with its own `package.json`, its own version, and its own declared dependencies.
- **shallow clone**: A git clone that fetches only a limited number of recent commits rather than the full history. Common in CI for speed, but can make the base ref unreachable for affected computations.
- **task inputs**: The set of files (declared in tool configuration) that, if changed, should invalidate a cached task result and cause the task to re-run.
- **task outputs**: The set of files produced by a task, declared in tool configuration so the cache knows what to store and restore.
- **topological order**: An ordering of packages such that every package appears after all of its dependencies. Build tasks run in topological order to ensure dependencies are built before the packages that need them.
- **transitive dependency**: A dependency you do not depend on directly but that you depend on through an intermediate package. If `web` depends on `ui`, and `ui` depends on `utils`, then `utils` is a transitive dependency of `web`.
- **transitive dependent**: Symmetric to transitive dependency. If `utils` is a transitive dependency of `web`, then `web` is a transitive dependent of `utils`.
- **Turborepo**: A JavaScript/TypeScript monorepo task orchestrator from Vercel. Affected filtering uses the `--filter=...[base-ref]` syntax.
- **Nx**: A monorepo build system and task orchestrator with first-class affected computation via `nx affected`. Uses `nx.json` and `project.json` for configuration.
- **upstream**: In the direction from a package toward the dependencies it relies on. The opposite of downstream.

---

## Going Deeper

### Read

- The Nx documentation on affected: specifically the sections on `--base` and `--head` flags, and how Nx determines project boundaries for file mapping.
- The Turborepo documentation on filtering: the `--filter` flag supports several notations; `...[ref]` (affected with dependents) and `[ref]...` (affected with dependencies) are different and worth understanding.
- Git documentation on three-dot diff notation (`git diff A...B`) — understanding merge-base semantics at the git level makes CI base ref issues much easier to debug.

### Practice

- Add a package to your monorepo whose sole purpose is to hold shared TypeScript compiler config and eslint config. Make it a dependency of every other package in the `inputs` of your build tasks (even if it has no code of its own). Observe how a change to that config correctly fans out everywhere.
- Deliberately introduce a missing input: remove `tsconfig.base.json` from your build inputs, change the base config, and run affected. Confirm that packages *do not* appear in the affected set when they should. Then restore the input and observe the correction. Seeing a false negative in a safe environment is the best way to internalize why honest inputs matter.
- Run `git log --oneline origin/main..HEAD` on a multi-commit branch, then run `nx affected --base=origin/main` and `nx affected --base=HEAD~1`. Compare the two affected sets. Confirm that the first captures all cross-commit changes and the second only captures the most recent commit's changes.

### Bridge to Rung 7 — Cache Engineer

At this point you can reliably identify which packages need to run for any given change. Rung 7 takes the next step: even for packages in the affected set, you often do not need to re-execute the task from scratch. If the content of the task's inputs — hashed together — matches a prior run, the output is already known. Rung 7 is about how that content-addressed cache works, what a cache hit actually means, how local and remote caches differ in trust and scope, and the failure modes that corrupt a cache. The foundation is exactly what you built here: honest `inputs` declarations. Without them, the cache at Rung 7 is just as blind as the affected algorithm was before you declared your inputs correctly.
