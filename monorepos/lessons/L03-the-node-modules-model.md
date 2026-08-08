# L03: The node_modules Model: Hoisting, Phantoms, and Symlinks

> **The supply-closet trap**: Hoisting shares one copy of a dependency across every package in your repo — and quietly lets you import packages you never declared.

**Tier:** Novice  ·  **Lesson handle:** A demonstration of a phantom dependency: code importing an undeclared package, working under a hoisting layout and failing under pnpm's strict layout, with a written explanation of why each behaves the way it does.

---

## Intuition

Picture a large office building. On the ground floor there is a supply closet. It holds pens, staplers, printer paper, sticky notes, and a box of specialty markers that the design team ordered for a specific project. Every employee in the building — regardless of which floor they work on, regardless of which department they belong to — can walk downstairs, open that closet, and take what they need.

Most of the time this is convenient. Nobody duplicates a stapler on every floor. The pens stay stocked in one place. If the company orders a new brand of paper, they update the single closet and everyone immediately has the new paper.

But one day a developer on the fifth floor grabs those specialty markers. They're not on any requisition list for the fifth floor — they were ordered for design — but they were sitting right there in the shared closet, so why not? The fifth floor's work starts depending on those markers. Then the design team finishes their project, removes the specialty markers from the supply order, and on Monday morning the fifth-floor developer opens the closet and finds them gone. Their work breaks. Nobody on the fifth floor even knew they were using design's markers.

That is a phantom dependency. The supply closet is the hoisted `node_modules` folder. The specialty markers are a package that some other package in your repo declared but you did not. Hoisting made it reachable. A future deduplication, a package manager upgrade, or publishing your package standalone removes the floor beneath you.

This lesson explains exactly why that happens, what the directory layout looks like when it does, and how pnpm's alternative layout catches the problem at development time instead of in a broken CI run six months later.

---

## What's Actually Happening

### Module Resolution: The Staircase Walk

Before we can talk about hoisting, we need to be precise about how Node.js resolves a `require` or `import`. When your code does this:

```js
import chalk from 'chalk';
```

Node does not look in a global registry. It does not read your `package.json`. It walks up the filesystem. Starting from the file that contains the import, it looks for a `node_modules/chalk` directory at the current level. If it does not find one, it moves up one directory and looks again. It keeps walking up until it either finds the package or reaches the filesystem root and throws `MODULE_NOT_FOUND`.

This is the staircase. Every step up is another directory level. The rule is simple, deterministic, and has been this way since the beginning of Node. It is also the mechanism that makes hoisting work — and the mechanism that phantom dependencies exploit.

```mermaid
flowchart TD
  A["import 'semver' from packages/reporter/src/index.js"] --> B{"packages/reporter/node_modules/semver exists?"}
  B -->|Yes| F["Resolved: package's own declared dep"]
  B -->|No| C{"packages/node_modules/semver exists?"}
  C -->|Yes| F
  C -->|No| D{"node_modules/semver exists at repo root?"}
  D -->|"Yes, npm/yarn hoisted it"| F
  D -->|"No, pnpm's strict layout skipped it"| E["MODULE_NOT_FOUND"]
```

*The staircase walk is the same algorithm either way — hoisting just decides whether a root-level landing has the package waiting.*

In a non-monorepo project, there is only one `node_modules` at the project root. The staircase has one step. No interesting behavior emerges. In a monorepo, you have many packages nested inside subdirectories, and the staircase now has multiple landings where `node_modules` folders might (or might not) live.

### The Flat / Hoisted Layout

When you run `npm install` (or `yarn install` with classic Yarn) at the root of a monorepo, the package manager reads every workspace's `package.json` and builds a single resolved dependency graph. Then it places packages into `node_modules`.

The strategy npm and classic Yarn use is called **hoisting**. The algorithm tries to lift as many packages as possible to the root `node_modules`. A package gets hoisted to the root if doing so does not conflict with a different version required elsewhere. If two workspaces need incompatible versions of the same package, one version lives at the root and the other gets a local `node_modules` inside the workspace that needs it.

The result is a **flat node_modules layout**: the root `node_modules` contains a large, flat collection of packages from everywhere in the repo, plus your own workspace packages (symlinked in so they can be imported by name).

```
my-monorepo/
  node_modules/
    chalk/          <-- hoisted from app-a and app-b
    lodash/         <-- hoisted, both workspaces needed the same version
    react/          <-- hoisted
    semver/         <-- hoisted from a dep-of-a-dep; nobody declared it directly
    app-a -> ../packages/app-a   (symlink)
    app-b -> ../packages/app-b   (symlink)
  packages/
    app-a/
      src/index.js
      package.json  (declares chalk, react)
    app-b/
      src/index.js
      package.json  (declares react)
```

Notice `semver` in that list. It is a transitive dependency — some package that `app-a` or `app-b` depends on declared `semver` in its own `package.json`. Hoisting pulled it to the root. Now `semver` is sitting in the shared closet.

If `app-a/src/index.js` does `import semver from 'semver'`, the staircase walk goes:
1. `packages/app-a/node_modules/semver` — does not exist.
2. `packages/node_modules/semver` — does not exist (no packages-level node_modules).
3. `node_modules/semver` — **found**. Import succeeds.

The import resolves. The code runs. Nobody is warned. `semver` is not listed in `app-a`'s `package.json` at all.

That is a phantom dependency.

### Why Phantoms Are the Classic Monorepo "Works Here, Fails There" Bug

The phantom dependency resolves in your monorepo because hoisting made the package reachable. But now consider what happens in each of these situations:

**Situation 1: You publish `app-a` as a standalone npm package.** Consumers install it in their own project. Their `node_modules` does not have `semver` hoisted from some unrelated transitive dep. The import fails. Your published package is broken in a way your local development never showed.

**Situation 2: The transitive dep that declared `semver` upgrades.** It switches from `semver` to a different parsing library. Now `semver` is no longer in the resolved graph at all. It disappears from `node_modules` on the next install. Every phantom importer breaks simultaneously.

**Situation 3: You upgrade your package manager or change hoisting settings.** Different package managers and different versions of the same package manager make different hoisting decisions. A package that was reliably hoisted to the root might now stay local to one workspace. Same effect: phantom importers break.

The **blast radius** of phantom dependencies is the entire repo. When hoisting changes — and it will, because it is an implementation detail you do not control — every package that was silently relying on a hoisted transitive dep breaks at once. In a large monorepo, that might be dozens of packages across multiple teams, all failing with `MODULE_NOT_FOUND` errors that look unrelated to any change anybody made.

### pnpm's Alternative: The Symlinked Layout and the Virtual Store

pnpm takes a fundamentally different approach. Its goal is strict isolation: a package can only import what it explicitly declared in its own `package.json`.

pnpm achieves this with two mechanisms working together.

**The content-addressable store.** Every package version that pnpm downloads is stored once, in a global content-addressable store (typically somewhere in your home directory). The actual files live there, deduplicated by content hash. Nothing about this is specific to your monorepo — it is a machine-wide cache.

**The `.pnpm` virtual store.** Inside your project's `node_modules`, pnpm creates a `.pnpm` directory. This is the virtual store: a flat list of every resolved package in the project, each at a path that encodes its version. The real files live in the global store; `.pnpm` entries are hard links (or copies on systems that do not support hard links) pointing into it.

**Per-package symlinked node_modules.** Here is the key part. For each workspace package, pnpm creates a `node_modules` directory inside that package containing only the packages the workspace declared in its own `package.json`. Each entry in this local `node_modules` is a symlink into `.pnpm`, not a copy.

```
my-monorepo/
  node_modules/
    .pnpm/
      chalk@5.3.0/node_modules/chalk/   <-- real files (hard-linked from store)
      react@18.2.0/node_modules/react/
      semver@7.5.4/node_modules/semver/
    app-a -> ../packages/app-a           (workspace symlink)
    app-b -> ../packages/app-b
  packages/
    app-a/
      node_modules/
        chalk -> ../../../node_modules/.pnpm/chalk@5.3.0/node_modules/chalk
        react -> ../../../node_modules/.pnpm/react@18.2.0/node_modules/react
      package.json  (declares chalk, react)
    app-b/
      node_modules/
        react -> ../../../node_modules/.pnpm/react@18.2.0/node_modules/react
      package.json  (declares react)
```

`semver` appears in the virtual store because some transitive dep needs it. But `app-a` does not have a symlink to it in `app-a/node_modules`. When the staircase walk runs from inside `app-a/src/index.js`:

1. `packages/app-a/node_modules/semver` — does not exist (no symlink was created).
2. `packages/node_modules/semver` — does not exist.
3. `node_modules/semver` — does not exist (the root `node_modules` only has the `.pnpm` folder and workspace symlinks; individual packages are not hoisted there).

`MODULE_NOT_FOUND`. The phantom dependency fails to resolve immediately, in development, on the developer's own machine, not in a broken prod deploy six months later.

This is the entire value proposition: phantom dependencies become visible the moment you try to use them, not the moment hoisting decisions happen to change.

### The Spectrum: Fully Hoisted to Strictly Isolated

Hoisting behavior is not a binary switch between npm and pnpm. It is a spectrum, and teams sit at different points on it for real reasons.

**Fully hoisted (npm/classic Yarn defaults).** All packages are lifted to the root as much as possible. Maximum reuse, maximum phantom-dependency risk. This is the default you get without configuration.

**Public hoist patterns (pnpm's escape hatch).** pnpm's `public-hoist-pattern` setting in `.npmrc` lets you name specific packages that should be hoisted to the root `node_modules` despite pnpm's strict philosophy. The most common use case is tooling that uses require-from-root patterns — certain linters, build tools, and IDE plugins that expect to find packages at the root. You pay for this with reduced strictness for those specific packages only.

**Strict isolated (pnpm default, no public hoisting).** Nothing at the root except workspace symlinks and the virtual store. Maximum phantom-dependency protection. Some older tooling breaks until you add it to the public hoist list.

**`node-linker=hoisted` (pnpm's compatibility mode).** If you set `node-linker=hoisted` in `.npmrc`, pnpm installs packages in the flat layout just like npm, abandoning strict isolation. You keep pnpm's performance and lockfile format but lose the phantom-dependency protection. This is the escape hatch when strictness causes more pain than it prevents — and it is a legitimate choice, especially when migrating a large existing monorepo incrementally.

When you read about teams choosing package managers, this spectrum is often what the conversation is really about. npm and Yarn users are somewhere in the fully-hoisted to partial-hoisting range. pnpm users are choosing where on the strictness dial they want to sit, and most production monorepos using pnpm end up with a small but real public-hoist-pattern list for tooling compatibility.

### The Single Root Lockfile, Again

Rung 2 introduced the single root lockfile; it deserves one more note here because it interacts directly with hoisting. The lockfile records the fully resolved dependency graph for every package in the repo: every version, every transitive dep, every peer dep resolution. It is what makes the install reproducible.

The lockfile is also what makes hoisting decisions reproducible. When another developer installs, or when CI installs, they get the identical resolved graph and therefore the identical set of hoisted packages. This means your phantom dependencies are at least consistent — every developer in the repo has the same closet contents. The risk is not "works on my machine but not yours." The risk is "works in the monorepo but fails when published standalone" or "works until the lockfile is regenerated after a dep upgrade." Those failure modes are harder to catch and often harder to debug.

---

## The Workflow (Copy This)

This is the hands-on workflow for observing phantom dependencies in practice. You will create a minimal monorepo, demonstrate the phantom, and fix it.

**Step 1: Create the workspace structure.**

```
mkdir phantom-demo && cd phantom-demo
mkdir -p packages/reporter
```

**Step 2: Write the root package.json (npm workspaces).**

```json
{
  "name": "phantom-demo",
  "private": true,
  "workspaces": ["packages/*"]
}
```

**Step 3: Write the reporter package.json — deliberately NOT declaring a dep it will use.**

```json
{
  "name": "@demo/reporter",
  "version": "1.0.0",
  "dependencies": {
    "chalk": "^5.3.0"
  }
}
```

`chalk` at version 5.x depends internally on nothing unusual, but the exact transitive picture depends on the version. For the purposes of this exercise, `chalk` itself is the package we want to import correctly, and we will fabricate the phantom by declaring a transitive dep of something else. In a real project you would discover the phantom by noticing an import of a package not in your own `package.json`. For this walkthrough, the pattern is what matters — replace the specifics with whatever package you observe being hoisted in your own environment.

**Step 4: Write the source file that imports an undeclared package.**

In `packages/reporter/src/index.js`:

```js
// We declared chalk. We did NOT declare 'semver'.
// Under npm hoisting, semver may be reachable if any transitive dep brought it in.
import semver from 'semver';

const version = '1.2.3';
console.log(semver.valid(version)); // works if semver is hoisted
```

**Step 5: Install with npm and run it.**

```sh
npm install
node packages/reporter/src/index.js
```

If `semver` was hoisted (because some transitive dep of chalk or any workspace dep declared it), the import resolves and you see `1.2.3` printed. If it was not hoisted, you see `MODULE_NOT_FOUND`. The point is that the resolution succeeds or fails based on what npm decided to hoist — not based on what you declared.

**Step 6: Inspect the layout.**

```sh
ls node_modules | grep semver
```

If `semver` appears, it was hoisted. That is the closet being open to you.

**Step 7: Switch to pnpm and watch the failure.**

Delete `node_modules` and `package-lock.json`. Add a `pnpm-workspace.yaml`:

```yaml
packages:
  - 'packages/*'
```

Update root `package.json` to remove the `workspaces` field (pnpm uses the yaml file). Then:

```sh
pnpm install
node packages/reporter/src/index.js
```

You should now see `Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'semver'`. pnpm did not create a symlink for `semver` in `packages/reporter/node_modules` because `@demo/reporter` never declared it. The staircase walk finds nothing.

**Step 8: Fix the phantom dependency.**

Add the missing declaration to `packages/reporter/package.json`:

```json
{
  "name": "@demo/reporter",
  "version": "1.0.0",
  "dependencies": {
    "chalk": "^5.3.0",
    "semver": "^7.5.0"
  }
}
```

Run `pnpm install` again. pnpm now creates the symlink. Your import works. More importantly, it works for the right reason: you declared it, so you own it, so it will follow you when this package is published or when transitive deps change.

**Step 9: Write the explanation (this is your artifact — see next section).**

---

## Produce the Artifact

Your artifact is three parts in a single file: the failing import, the fix, and a written explanation. Create `packages/reporter/PHANTOM_NOTES.md`:

```markdown
# Phantom Dependency Demo

## The failing import

File: `packages/reporter/src/index.js`
```js
import semver from 'semver';
```
This import is NOT declared in `package.json`. Under npm/yarn hoisting, it resolves
because `semver` is hoisted to the root `node_modules` as a transitive dep of [X].
Under pnpm's strict layout, it fails with MODULE_NOT_FOUND.

## Why it fails under pnpm

Resolution path under npm hoisting:
1. `packages/reporter/node_modules/semver` — not present (no local install)
2. `packages/node_modules/semver` — not present
3. `node_modules/semver` — **found** (hoisted here by npm)

Resolution path under pnpm strict:
1. `packages/reporter/node_modules/semver` — not present (pnpm only symlinks
   declared deps here)
2. `packages/node_modules/semver` — not present
3. `node_modules/semver` — not present (pnpm does not hoist individual packages
   to the root; only workspace symlinks and .pnpm live here)
Result: MODULE_NOT_FOUND

## The fix

Added to `packages/reporter/package.json` dependencies:
```json
"semver": "^7.5.0"
```

After `pnpm install`, pnpm creates:
`packages/reporter/node_modules/semver -> ../../../node_modules/.pnpm/semver@7.x.x/node_modules/semver`

The import now resolves at step 1. The dependency is owned, declared, and will
survive hoisting changes, package manager upgrades, and standalone publishing.
```

That file, plus the package.json before and after, is your artifact. You have made the invisible visible and fixed it.

---

## Pitfalls

**Pitfall 1: "It imports fine" — The False Positive Test**

The tell: You wrote a quick test or ran your code locally and the import resolved without errors, so you concluded the dependency is correctly wired.

Fix: "It imports fine" tells you only that the package was reachable at resolution time, not that you declared it. Always verify by checking the importing package's own `package.json`. If the package name does not appear in `dependencies`, `devDependencies`, or `peerDependencies`, you have a phantom regardless of whether the import currently works. Automated tools like `depcheck` can scan for undeclared imports and should be part of any monorepo CI baseline.

---

**Pitfall 2: Assuming Hoisting Order Is Stable**

The tell: Your phantom import has worked for months, so it must be fine. Then a `npm install` after a transitive dep upgrade silently changes which version of a package gets hoisted to the root (or whether it gets hoisted at all), and suddenly several packages break.

Fix: Treat hoisting as an implementation detail you do not own. The package manager is allowed to change hoisting decisions whenever the resolved graph changes. Any import that relies on a hoisted package you did not declare is a ticking clock, not a stable behavior. Fix phantoms when you find them; do not wait for them to break.

---

**Pitfall 3: Assuming All Package Managers Behave Like npm**

The tell: Your repo was set up with npm or classic Yarn, everything works, and you add pnpm support (or a new developer uses pnpm) and suddenly a bunch of imports break. Or you move the other direction: you switch from pnpm to npm to reduce strictness pain and previously caught phantom deps become invisible again.

Fix: When onboarding a new package manager, run the full test suite and type-check immediately after the switch. Failures that appear only under pnpm are almost always phantom dependencies the old package manager was hiding. This is good news — pnpm found real bugs — but you need to budget time to fix them, not just add everything to `public-hoist-pattern` to silence the errors.

---

**Pitfall 4: Disabling Strictness Instead of Declaring the Dep**

The tell: A package fails to import something under pnpm. Rather than declare the dependency properly, the team adds the package name to `public-hoist-pattern[]` in `.npmrc` or switches to `node-linker=hoisted` to make the error go away.

Fix: Understand the cost before reaching for the escape hatch. `public-hoist-pattern` is appropriate for tooling (linters, test runners, compilers) that genuinely uses root-level resolution patterns and cannot easily be changed. It is not appropriate for application code or libraries that you will publish. When application code fails under pnpm, the right response is almost always to declare the dependency. Reserve the escape hatch for cases where you have audited the package and confirmed it needs root-level access.

---

**Pitfall 5: Forgetting That Peer Dependencies Interact With Hoisting**

The tell: A library declares a peer dependency — say, `react` — but does not list it in `dependencies`. Under hoisting, `react` is at the root from the app workspace that does declare it, so the library finds it at runtime and tests pass. When the library is published standalone, consumers who install it into a project where `react` is at a different nesting depth get unexpected behavior, or the library's own tests fail in isolation.

Fix: Peer dependencies are a declaration that the consumer must provide this package, not that you will provide it. They are not the same as undeclared transitive deps, but they interact with hoisting in similar ways. Understand your peer dep declarations: they should be listed in `peerDependencies`, the consuming workspace must declare them in its own `dependencies` or `devDependencies`, and your testing setup must install them explicitly in the package's devDependencies so you can test the package without relying on hoisting to find the peer.

---

**Pitfall 6: Conflating the Lockfile With the Dependency Declaration**

The tell: You run `npm install`, the lockfile pins everything, and you assume the lockfile is the source of truth for what a package depends on. Someone points out that `package.json` doesn't list a dep; you say "but it's in the lockfile."

Fix: The lockfile records what was resolved, not what was declared. It pins transitive deps of transitive deps — packages that no workspace ever consciously chose. A package's `package.json` `dependencies` field is the declaration: what this package says it needs to function. The lockfile is the mechanism that makes those declarations reproducible across machines. If a package is in the lockfile but not in the importing package's `package.json`, that is a phantom dependency, full stop.

---

## Terms Used

- **module resolution**: The algorithm Node.js uses to find a package when code calls `require` or `import`. Walks up the directory tree looking in `node_modules` at each level.
- **node_modules**: The directory where npm, Yarn, and pnpm install packages. Node.js looks inside these directories during module resolution.
- **hoisting**: The strategy of lifting packages from workspace-level `node_modules` up to the root `node_modules` so they can be shared. Used by npm and classic Yarn by default.
- **flat node_modules layout**: The result of hoisting: a single root `node_modules` directory containing most packages from all workspaces, in a flat (non-nested) structure.
- **phantom dependency**: A package that a workspace imports but does not list in its own `package.json`. Resolves under hoisting because the package was hoisted by some other workspace's dep; fails when hoisting changes or the package is published standalone.
- **undeclared dependency**: Synonym for phantom dependency. A package used in code but absent from the using package's `package.json`.
- **symlinked node_modules**: pnpm's layout where each workspace gets a `node_modules` containing only symlinks to its declared deps (pointing into the `.pnpm` virtual store), not real files.
- **.pnpm virtual store**: The `node_modules/.pnpm` directory pnpm creates. Contains the actual package files (hard-linked from the global content-addressable store) for every resolved package, addressed by name and version.
- **node-linker**: A pnpm configuration option (set in `.npmrc`) that controls the installation strategy. `node-linker=hoisted` makes pnpm use a flat layout like npm; the default uses the symlinked layout.
- **transitive dependency**: A package that your code does not import directly but that one of your declared dependencies requires. Appears in `node_modules` but not in your `package.json`.
- **peer dependency**: A package that your library requires the consumer to provide. Declared in `peerDependencies`. Not installed automatically; must be present in the consuming package's own deps.
- **lockfile**: A file (e.g., `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`) recording the exact resolved version of every package in the dependency graph, making installs reproducible.
- **single root lockfile**: In a monorepo, one lockfile at the root that covers all workspaces' resolved dependencies together.
- **workspace**: A package within a monorepo that the package manager is aware of and links together.
- **blast radius**: The scope of breakage when a failure occurs. A phantom dependency discovered after a hoisting change can break every workspace that was silently relying on that hoisted package.
- **dependency**: A package listed in another package's `dependencies` or `devDependencies`; something the package has formally declared it needs.
- **devDependencies**: Dependencies used only during development or testing, not needed at runtime. Declared separately from `dependencies` in `package.json`.

---

## Going Deeper

**Read:**
- The pnpm documentation on "symlinked node_modules structure" gives the canonical account of how the virtual store and per-package symlinks work together. Read it alongside this lesson — the diagrams there complement the verbal explanation here.
- The npm documentation on workspaces explains the hoisting algorithm in detail, including what happens when two workspaces need incompatible versions of the same package.
- `depcheck` is a tool that scans your source for imports and compares them against your `package.json`. Running it on an existing monorepo often surfaces phantom dependencies that have been hiding for years.

**Practice:**
- Take an existing monorepo (or create the demo above) and run `depcheck` on each workspace. Triage what it finds: which are true phantoms, which are false positives (e.g., types packages used only via tsconfig), and which are legitimate peer deps. Fix one real phantom end to end.
- If you are on npm or Yarn today, try adding pnpm with `node-linker=hoisted` first (so it behaves like npm), then progressively remove packages from `public-hoist-pattern` and observe what breaks. Each breakage is a phantom dep that was hiding.

**Bridge to Rung 4:**
Every dependency you have just declared — every entry in every workspace's `package.json` — is an edge in a graph. The packages are nodes. The whole repo is a directed acyclic graph (DAG) of packages that depend on each other. Once you can see that graph clearly, you can answer questions like: "if I change this shared library, which packages need to be rebuilt?" and "why is my build task failing when it runs before the package it needs?" Rung 4 teaches you to read that graph, find cycles, understand topological order, and distinguish upstream dependencies from downstream dependents. The phantom dependency problem was fundamentally a graph problem — a hidden edge you did not know existed. Rung 4 makes all the edges visible.
