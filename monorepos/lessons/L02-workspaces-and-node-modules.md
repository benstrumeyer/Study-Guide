# L02 — Package-Manager Workspaces and the Single Install

> **The ergonomic foundation**: Declare workspaces once, install the whole repo from the root, and let local packages link to each other straight from disk — no publish step, no version bumping, no drift.

**Tier:** Beginner  ·  **Lesson handle:** A two-package workspace where `apps/web` depends on `packages/ui` via the `workspace:` protocol, installed from the root with one command and one root lockfile.

---

## Intuition

Imagine you are feeding a large household. Five people live under the same roof, each with their own dietary preferences — one needs gluten-free pasta, another drinks oat milk, a third eats a lot of eggs. You could send each person to the grocery store individually, and each would come back with their own bags, their own receipts, and inevitably some things in duplicate. The eggs would be bought three times. The olive oil would appear in five cupboards in five different brands. Nobody would be able to see what was already in stock.

Or you could sit down together on Sunday evening, write one household shopping list, and do a single run. One cart, one receipt, one place to look when you wonder whether there is enough butter. The whole house runs from one pantry, and everybody eats.

That is exactly what package-manager workspaces do for a monorepo.

Without workspaces, each package in your repo is its own island. You `cd` into it, run `npm install`, get a `node_modules` folder, and repeat for every other package. The packages do not know about each other. When `apps/web` needs `packages/ui`, you either publish `ui` to a registry and install it like an external package — meaning every time you change a button component you have to bump a version, publish, and re-install — or you manually run `npm link`, a process that is fragile, does not survive clean installs, and confuses everyone.

Workspaces eliminate all of that. You tell the package manager: "these directories each have a `package.json`; treat them as a single coordinated project." One `install` from the repo root resolves every dependency for every package simultaneously. One lockfile at the root pins the exact version of every external package used anywhere. And when `apps/web` declares `packages/ui` as a dependency, the package manager links it directly from disk — no registry involved, no version to bump, no lag between "I changed the button" and "web sees the change."

That is the ergonomic core of a monorepo, and it is entirely delivered by the workspaces feature. Everything else — task orchestration, affected builds, remote caching, boundary enforcement — is built on top of this foundation.

---

## What's actually happening

### Declaring workspaces

The first thing you need is a root `package.json` that tells the package manager which directories contain packages. The exact syntax differs slightly by tool.

**npm and Yarn Classic (v1)** both use a `workspaces` array in the root `package.json`:

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ]
}
```

The entries are glob patterns. `packages/*` means "every immediate subdirectory of `packages/` that contains a `package.json`." The `private: true` field is important — it prevents you from accidentally publishing the root package itself to a registry, since the root is just scaffolding, not a real package.

**pnpm** separates the workspace declaration from the root `package.json` entirely and uses a dedicated file at the repo root called `pnpm-workspace.yaml`:

```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

The root `package.json` still exists in a pnpm monorepo — it holds root-level scripts and `devDependencies` — but the workspace membership list lives in this YAML file. This is a deliberate design choice by pnpm: it keeps workspace configuration explicit and separate.

**Yarn Berry (v2+)** uses the same `workspaces` array syntax as Yarn Classic, but the underlying machinery is quite different. Yarn Berry can operate in a "Plug'n'Play" mode that does not write a `node_modules` folder at all, and its workspace behavior reflects that. For this lesson, the declaration syntax is what matters; the deeper differences are a rung-3 topic.

In all cases the concept is the same: you register glob patterns, the package manager discovers every matching directory, reads its `package.json`, and registers it as a workspace package.

### What "one install" actually does

When you run `npm install` (or `pnpm install`, or `yarn install`) from the repo root, the package manager does not just install the root's dependencies. It walks every workspace package it discovered, collects all of their dependencies, and resolves the entire combined dependency graph in one pass.

The result is a single `package-lock.json` (npm), `yarn.lock` (Yarn), or `pnpm-lock.yaml` (pnpm) at the repo root. That lockfile is the source of truth for every exact version of every external package used anywhere in the monorepo. You commit this lockfile. Every developer who clones the repo and runs `install` gets identical versions. Your CI pipeline gets identical versions. There is no per-package lockfile floating around in `packages/ui/package-lock.json` that could drift from what `packages/utils` uses.

This single-lockfile property is one of the most practically valuable things workspaces give you. In a polyrepo, version drift between repos is a slow-moving disaster: `apps/web` uses React 18.2.0 and `packages/ui` was last published against React 17. They work today but will quietly diverge over months. In a monorepo with workspaces, there is one lockfile, one React version, one decision.

### Local linking: the magic of packages knowing each other

This is the part that usually surprises people most when they first try workspaces.

Suppose `apps/web/package.json` lists `packages/ui` as a dependency:

```json
{
  "name": "web",
  "dependencies": {
    "ui": "workspace:*"
  }
}
```

When you run `install` from the root, the package manager does not go to npm (or any other registry) to find a package called `ui`. It sees the `workspace:` protocol prefix and knows: "this is a local workspace package, not a remote one." It then looks through the registered workspace packages, finds the one whose `name` field in its `package.json` is `"ui"`, and links it directly from disk.

What "links from disk" means at the filesystem level differs between package managers — again, rung 3 covers the details — but the observable effect is the same: when your code in `apps/web/src/App.tsx` writes `import { Button } from 'ui'`, Node's module resolution finds the actual source files in `packages/ui/src/`. Not a copy. Not a cached tarball. The real files, live, on your disk.

This is the ergonomic win that makes working in a monorepo feel fundamentally different from working across separate repos. You open `packages/ui/src/Button.tsx`, fix the padding, save the file, and the change is immediately present in `apps/web`'s next build or dev server reload. No publish. No version bump. No waiting. The feedback loop collapses to zero.

### The workspace: protocol in depth

The `workspace:` protocol is the explicit way to declare "I want the local copy of this package, not any registry version." It is supported by pnpm natively and by Yarn Berry; npm workspaces achieve the same local-linking behavior differently (it matches by package name automatically when the workspace is registered, without a special protocol prefix — you just write a version like `"*"` or `"^1.0.0"` and npm resolves it locally if the name matches a workspace).

The version specifier after `workspace:` carries meaning:

- `workspace:*` — use whatever version the local package currently declares. This is the most common choice. It means "I always want the live local copy, and I don't care about locking to a specific semver range."
- `workspace:^` — use the local copy now, but when the package is eventually published to a registry (via a tool like Changesets, covered in rung 9), rewrite this dependency to a `^` semver range based on the package's actual version at publish time.
- `workspace:~` — same idea, but rewrite to `~` at publish time.
- `workspace:1.2.3` — pin to an exact version locally; rewrite to that exact version at publish time.

For most monorepos where you are building applications (not publishing packages to npm), `workspace:*` is what you want. You do not publish `packages/ui` anywhere; it is a private internal package. `workspace:^` and `workspace:~` are more useful for library monorepos where packages are published and consumed externally.

When a tool like Changesets prepares a publish, it rewrites all `workspace:*` references to real semver ranges before pushing to the registry. This rewriting step is why the `workspace:` prefix exists as a distinct protocol — it is a marker the tooling can find and transform at publish time, while during development it means "local please."

### Where dependencies belong: root vs package-level

A common early confusion in monorepos is deciding whether a dependency should live in the root `package.json` or in the individual package's `package.json`. The rule is simpler than it first appears.

**Root `package.json` is for shared development tooling** — things that need to work across the whole repo but are not shipped as part of any individual package. Good candidates: TypeScript (if you run `tsc` from the root), ESLint, Prettier, your test runner configuration, Turborepo, Nx, or any other orchestration tool. These are `devDependencies` of the repo itself.

**Individual package's `package.json` is for everything that package actually needs** — its runtime dependencies, its build-specific tools, and its peer dependencies. If `packages/ui` uses React, React belongs in `packages/ui/package.json`. If `apps/web` uses Next.js, Next.js belongs in `apps/web/package.json`.

The temptation is to hoist everything to the root because "it's simpler." Resist this. When `packages/ui` declares its own `react` dependency, it is self-documenting: anyone reading `packages/ui/package.json` can see exactly what it needs. When dependencies are silently hoisted to the root, individual packages develop phantom dependencies — they use things that were never declared in their own manifests and only work because of the accident of the flat `node_modules` layout. Rung 3 explores phantom dependencies in depth. For now, the operating principle is: **runtime and peer dependencies belong to the package that uses them; shared dev tooling belongs at the root.**

There is a practical gray area with devDependencies that are used identically across every package — a shared ESLint config, for instance. Those are often reasonable to put at the root. But when in doubt, declare it in the package that needs it. Explicitness is cheaper than phantom-dep debugging.

### Running scripts across packages

With workspaces in place, you can run scripts without `cd`-ing into each package manually.

**npm** lets you target a specific workspace:

```bash
npm run build --workspace=packages/ui
npm run build --workspace=apps/web
```

And run a script recursively across all workspaces:

```bash
npm run build --workspaces --if-present
```

The `--if-present` flag means "skip packages that don't have this script defined" — useful when not every package has a `build` script.

**pnpm** uses a `-r` (recursive) flag or the `--filter` flag:

```bash
pnpm -r build          # run build in every package that has it
pnpm --filter ui build # run build only in the package named 'ui'
```

**Yarn Berry** has `yarn workspaces foreach` for recursive runs.

These commands work, but they are deliberately naive: they run in some order, with no awareness of which packages depend on which. If `apps/web` depends on `packages/ui`, you need `ui` built before `web`. Naive recursive runs do not guarantee that. They may run in alphabetical order, or parallel without dependency awareness, and you will get stale builds.

This is why rung 5 exists. Turborepo and Nx are task orchestrators that understand the dependency graph and run tasks in the right topological order with caching. The recursive workspace commands are the "this works for now" tool; the orchestrator is the "this works at scale" tool. For a two-package workspace you are just learning on, recursive scripts are fine. For a repo with fifty packages, you need the orchestrator.

### A brief honest survey of the tools

All three major package managers support workspaces and deliver the same fundamental capability. Here is what distinguishes them at the level that matters for this lesson:

**npm workspaces** (npm v7+) are built into npm itself, no extra install needed. Local linking uses symlinks from `node_modules/ui` pointing to `packages/ui`. npm does not use a `workspace:` protocol prefix — instead, when it sees a dependency name that matches a registered workspace package, it resolves it locally regardless of the version specifier. This is convenient but slightly less explicit than pnpm's protocol prefix. The lockfile is `package-lock.json`.

**Yarn Classic (v1)** workspaces work similarly to npm. They use a `workspaces` array in the root `package.json`, symlink local packages into the root `node_modules`, and hoist as aggressively as possible. Yarn Classic is in maintenance mode; new projects should not start with it, but many existing repos still use it. The lockfile is `yarn.lock`.

**Yarn Berry (v2+)** supports workspaces and adds optional Plug'n'Play mode (no `node_modules` at all), patches, and other advanced features. The `workspace:` protocol is supported. Configuration lives in `.yarnrc.yml`. Berry is a significant departure from Classic and can require extra setup for tools that assume `node_modules` exists.

**pnpm workspaces** use `pnpm-workspace.yaml`, the `workspace:` protocol, and a fundamentally different `node_modules` layout — a content-addressed store with symlinks, rather than a flat hoisted folder. This stricter layout prevents phantom dependencies by default: a package can only import what it has explicitly declared. This is generally considered the safest approach for monorepos and is why pnpm has become the default choice in many new monorepos. The lockfile is `pnpm-lock.yaml`.

The differences in `node_modules` layout are consequential enough that they get their own lesson (rung 3). For now: all three work. pnpm is stricter and safer; npm is the path of least friction if you are already on npm; Yarn Berry is powerful but has the steepest setup curve.

You may also encounter **Corepack**, a Node.js built-in tool for managing which version of which package manager a repo should use. A repo can declare `"packageManager": "pnpm@9.1.0"` in its root `package.json`, and Corepack will enforce that developers use exactly that version. It prevents the "you're on npm 8 and I'm on pnpm 8 and nobody knows which lockfile to trust" problem. For a new monorepo, enabling Corepack is a good hygiene step.

---

## The workflow (copy this)

This is the exact sequence for scaffolding the two-package workspace you will produce as this lesson's artifact.

**Step 1: Create the directory structure.**

```
my-monorepo/
  apps/
    web/
  packages/
    ui/
```

From your terminal:

```bash
mkdir -p my-monorepo/apps/web my-monorepo/packages/ui
cd my-monorepo
```

**Step 2: Write the root package.json.**

Create `my-monorepo/package.json`:

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ]
}
```

If you are using pnpm, also create `my-monorepo/pnpm-workspace.yaml`:

```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

And your root `package.json` for pnpm does not need the `workspaces` field, though having it there is harmless.

**Step 3: Write the ui package.**

Create `my-monorepo/packages/ui/package.json`:

```json
{
  "name": "ui",
  "version": "0.0.1",
  "private": true,
  "main": "./src/index.js"
}
```

Create `my-monorepo/packages/ui/src/index.js`:

```js
export function greet(name) {
  return `Hello from ui, ${name}!`;
}
```

**Step 4: Write the web app.**

Create `my-monorepo/apps/web/package.json`. Use the workspace protocol for the ui dependency:

```json
{
  "name": "web",
  "version": "0.0.1",
  "private": true,
  "dependencies": {
    "ui": "workspace:*"
  }
}
```

(If you are on npm without pnpm, write `"ui": "*"` — npm will resolve it locally because "ui" matches a workspace package name.)

Create `my-monorepo/apps/web/src/index.js`:

```js
import { greet } from 'ui';

console.log(greet('world'));
```

**Step 5: Run the single root install.**

From `my-monorepo/`:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install
```

You will see the package manager discover both workspace packages, resolve their dependencies (none yet, in this minimal example), link `ui` into `apps/web`'s accessible modules, and write a single lockfile at the repo root.

**Step 6: Verify the link.**

```bash
# with pnpm
pnpm --filter web node -e "import('ui').then(m => console.log(m.greet('world')))"
```

Or add a `start` script to `apps/web/package.json` and run it. You should see `Hello from ui, world!` — served from your local `packages/ui/src/index.js` with no registry involved.

**Step 7: Test the zero-publish edit loop.**

Edit `packages/ui/src/index.js` — change the greeting string. Re-run step 6 without doing anything else. The change appears immediately. No version bump. No publish. No install. This is the payoff.

---

## Produce the artifact

Here is the annotated file tree and the two key `package.json` snippets that constitute this lesson's artifact. This is the thing you should be able to produce from memory by the time you move to rung 3.

```
my-monorepo/                        ← repo root
├── package.json                    ← declares workspaces; root devDeps go here
├── pnpm-workspace.yaml             ← (pnpm only) workspace glob membership
├── pnpm-lock.yaml                  ← (or package-lock.json / yarn.lock) ONE lockfile for the whole repo
├── node_modules/                   ← installed by the single root install
│   └── ui -> ../../packages/ui     ← (npm/yarn) symlink to the local package
│       (pnpm uses a different layout — see rung 3)
├── packages/
│   └── ui/
│       ├── package.json            ← { "name": "ui", "version": "0.0.1", "private": true }
│       └── src/
│           └── index.js            ← the actual source; what web imports
└── apps/
    └── web/
        ├── package.json            ← { "dependencies": { "ui": "workspace:*" } }
        └── src/
            └── index.js            ← import { greet } from 'ui'
```

**Root package.json** (npm / Yarn Classic):

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ]
}
```

**Root package.json** (pnpm — workspaces field optional):

```json
{
  "name": "my-monorepo",
  "private": true
}
```

**pnpm-workspace.yaml** (pnpm only):

```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

**packages/ui/package.json**:

```json
{
  "name": "ui",
  "version": "0.0.1",
  "private": true,
  "main": "./src/index.js"
}
```

**apps/web/package.json**:

```json
{
  "name": "web",
  "version": "0.0.1",
  "private": true,
  "dependencies": {
    "ui": "workspace:*"
  }
}
```

**The one install command** (run from repo root):

```bash
pnpm install   # or: npm install   or: yarn install
```

**What this gives you:**
- One lockfile at the root.
- `packages/ui` linked live into `apps/web`'s module resolution.
- Edits to `ui` are immediately visible to `web`.
- No registry, no publish, no version management needed during development.

---

## Pitfalls

### Pitfall 1: The glob does not match your package directory

**The tell:** You add a new package at `tools/linter/`, run `install` from the root, and the package is not recognized. Trying to depend on it with `workspace:*` fails with a resolution error like "No matching version found for linter."

**Fix:** Check your `workspaces` array (or `pnpm-workspace.yaml`) and confirm that the new directory is covered by one of your glob patterns. `packages/*` covers `packages/linter` but not `tools/linter`. Either add a `"tools/*"` entry or move the package to a covered directory. After updating the config, re-run `install` from the root so the package manager re-discovers workspace members.

---

### Pitfall 2: Multiple lockfiles (multiple package managers fighting)

**The tell:** Your repo root has `package-lock.json` and a developer on your team has `pnpm-lock.yaml`. Or you find a `yarn.lock` inside `packages/ui/`. CI breaks intermittently because different teammates are installing with different tools against different lockfiles.

**Fix:** Commit to exactly one package manager for the entire repo and enforce it. Use Corepack: add `"packageManager": "pnpm@x.y.z"` (or the npm/yarn equivalent) to the root `package.json`. Corepack will throw an error if someone tries to run a different package manager in that repo. Delete all rogue lockfiles from subdirectories. Add a `.npmrc` or CI check that fails if a second lockfile appears.

Never run `npm install` inside a subdirectory of a pnpm workspace, or vice versa. Per-package installs create their own `node_modules` and their own lockfile, fragmenting the single-install model entirely.

---

### Pitfall 3: Using a registry version instead of workspace: for a local dep

**The tell:** `apps/web` works fine in development but fails in CI with "Cannot find module 'ui'" — because CI installs fresh and the registry has no package named `ui`, or has an old version. Or worse: CI installs a stale published version of `ui` while your local machine uses the live local one, and bugs only reproduce on one side.

**Fix:** Always use `workspace:*` (or the npm-equivalent local resolution) for dependencies on packages that live inside the repo. Never publish a package to the registry and then depend on the registry version from within the same monorepo — that creates a split-brain where local development and CI see different code. If you see a plain semver range like `"ui": "^0.1.0"` pointing to an internal package, change it to `"ui": "workspace:*"` and re-install.

---

### Pitfall 4: Putting runtime dependencies at the root

**The tell:** `packages/ui` works fine in the monorepo but fails when someone installs it as an external package because `react` is not listed as a dependency or peer dependency in `packages/ui/package.json`. Or you have a subtle version mismatch because the root `package.json` has `"react": "18.2.0"` and a new package you added needs `"react": "19.0.0"`, but it never declared that and just used the root version silently.

**Fix:** Each package should declare every runtime dependency it actually uses in its own `package.json`. The root is for monorepo-wide development tooling only. If you are unsure whether something belongs at the root or in a package, ask: "if I extracted this package into its own repo tomorrow, would it still work?" If the answer is no because it relies on a root-level dep, the dep belongs in the package.

---

### Pitfall 5: Forgetting private: true on the root

**The tell:** You run a publish command (a CI step, a Changesets release, etc.) and the pipeline tries to publish the root `package.json` to npm. It fails with an authentication error or, worse, actually publishes a malformed root package.

**Fix:** Add `"private": true` to the root `package.json`. This field explicitly tells npm (and any tool that respects the npm convention) that this package is not meant to be published. It is a one-line safeguard. Similarly, add `"private": true` to any workspace package that is internal-only and should never be published (most `apps/` packages, and sometimes `packages/` packages that are pure internal utilities).

---

### Pitfall 6: Running install inside a workspace package directory

**The tell:** A developer `cd`s into `packages/ui/` and runs `npm install lodash` to add a dependency. This creates a `node_modules` folder inside `packages/ui/` and potentially a second lockfile there. Now `packages/ui` has its own private `node_modules` that shadows the root one. Other packages cannot see `lodash` unless they also install it. The single-install model is broken.

**Fix:** Always run dependency management commands from the repo root. To add a dependency to a specific workspace package, use the workspace flag from the root:

```bash
# npm
npm install lodash --workspace=packages/ui

# pnpm
pnpm add lodash --filter ui

# yarn berry
yarn workspace ui add lodash
```

These commands add the dependency to the correct `package.json` and update the root lockfile without creating any per-package `node_modules`. If you find a stale `node_modules` inside a workspace package, delete it and re-run the root install.

---

## Terms used

**workspace** — A package within a monorepo that has been registered with the package manager via the workspaces configuration. The package manager treats it as part of a coordinated multi-package project rather than a standalone installable.

**workspaces field** — The `"workspaces"` array in a root `package.json` (npm, Yarn) that lists glob patterns identifying which subdirectories are workspace packages.

**pnpm-workspace.yaml** — The dedicated configuration file pnpm uses to declare workspace membership via glob patterns. Equivalent to the `workspaces` field for npm/Yarn but kept in its own file.

**root package.json** — The `package.json` at the top level of the monorepo (not inside any individual package). It declares workspace membership, root-level scripts, and shared dev tooling dependencies.

**lockfile** — A generated file (`package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`) that records the exact resolved versions of every installed dependency. Committed to version control so all installs are reproducible.

**single root lockfile** — The pattern in workspaces where one lockfile at the repo root governs the resolved versions of all dependencies across all workspace packages, rather than one per package.

**workspace: protocol** — A dependency version prefix (`workspace:*`, `workspace:^`) that tells the package manager to resolve the dependency from a local workspace package rather than downloading it from a registry.

**local linking** — The package manager mechanism by which a workspace dependency is wired to the actual files of the local package (via symlink or equivalent), so changes to the source are immediately visible to consumers without a publish step.

**npm workspaces** — The workspace feature built into npm v7 and later, enabled via the `workspaces` array in root `package.json`.

**pnpm workspaces** — pnpm's workspace feature, configured via `pnpm-workspace.yaml`, using a strict symlinked `node_modules` layout.

**yarn workspaces** — Yarn's workspace feature, available in both Classic (v1) and Berry (v2+), configured via the `workspaces` array in root `package.json`.

**Corepack** — A Node.js built-in tool for enforcing which package manager and version a project uses, declared via the `"packageManager"` field in root `package.json`.

**node_modules** — The directory where a package manager installs resolved dependencies so that Node.js module resolution can find them.

**devDependencies** — Dependencies needed only during development or build time, not at runtime. In a monorepo, shared dev tooling (TypeScript, ESLint, test runners) is typically placed as `devDependencies` in the root `package.json`.

**private package** — A workspace package marked with `"private": true` in its `package.json`, signaling that it should not be published to a registry. Used for application packages and internal utilities.

**registry** — A package hosting service (npm registry, GitHub Packages, private Artifactory, etc.) where published packages can be downloaded by name and version.

**monorepo** — A single version-controlled repository containing multiple distinct packages or applications.

**polyrepo** — A development model where each package or application lives in its own separate repository.

---

## Going deeper

### Read

- The official docs for each package manager's workspace feature are the ground truth for current syntax: the npm docs section on workspaces, pnpm's workspace guide, and the Yarn workspace documentation. They are all short and worth reading in full once — the concepts transfer, only the syntax and strictness vary.
- The `package.json` spec's `exports` field is worth a glance now, even if you will not use it immediately. When `packages/ui` grows beyond a single entry point, the `exports` field controls exactly what external consumers can import. It is how you graduate from `"main": "./src/index.js"` to a properly bounded public surface.

### Practice

- Add a third package to your two-package workspace — a `packages/utils` with a pure function — and make both `packages/ui` and `apps/web` depend on it. Run the root install and confirm all three links are live.
- Deliberately break the workspace glob (rename `packages/` to `libs/` without updating the config) and observe what error the package manager produces. Then fix it. Understanding the failure mode makes the fix instinctive.
- Try running `pnpm add some-external-package --filter web` from the repo root and observe how the root lockfile updates while only `apps/web/package.json` gets the new dependency.

### Bridge to rung 3

After this lesson you understand what workspaces declare and what a single root install produces. What you do not yet understand is what the installed result looks like on disk — and why it matters enormously.

When the package manager installs your workspace and links `packages/ui`, where exactly does that link live? If you look inside `node_modules/`, what do you see? For npm and Yarn Classic the answer involves hoisting: every package's dependencies get merged into one flat `node_modules` folder at the root. That flattening has a dark side — phantom dependencies — where a package can import something it never declared because a sibling package happened to install it. pnpm's symlinked layout exists specifically to prevent this.

Rung 3 takes you inside `node_modules`. You will learn why the same import statement succeeds in npm and silently fails in pnpm, and why that failure in pnpm is actually a feature. That knowledge makes you a much more effective workspace debugger, and it sets up the graph reasoning in rung 4.
