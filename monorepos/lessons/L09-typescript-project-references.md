# L09: TypeScript Project References, Versioning, and Publishing

> **The type graph and the release pipeline**: Make types resolve and build incrementally across packages, then version and publish them deliberately with Changesets.

**Tier:** Expert  ·  **Lesson handle:** TypeScript project references configured so types resolve and build incrementally across packages, plus a working Changesets flow that versions and dry-run publishes, with a fixed-vs-independent decision recorded.

---

## Intuition

Imagine a large construction project. You have a steel fabricator, a concrete supplier, a glazing specialist, and a general contractor who assembles their work. Each supplier knows exactly what they are delivering to whom. The steel fabricator does not need to re-smelt every beam every day — they keep a manifest of what they shipped last week, check whether the spec changed, and only re-fabricate the pieces that changed. The concrete supplier does the same. The general contractor, when assembling, does not melt steel themselves — they trust the fabricator's manifest and pull the finished pieces.

TypeScript project references are that manifest system for your type graph.

Without project references, when TypeScript compiles your monorepo it treats every package's source as one giant heap. It re-reads everything, re-checks everything, and has no concept of "this package is upstream, that one is downstream." You can point `paths` at source files and it works — until you have thirty packages and a cold type-check takes forty-five seconds and change.

With project references, each package declares itself a **composite** TypeScript project. It says: "My inputs are these source files. My outputs are `.d.ts` declaration files in this `dist` folder. My dependencies are these other composite projects." TypeScript then compiles the dependency graph in topological order, just like your build orchestrator does. It stores a `.tsbuildinfo` file — that manifest — alongside each package's outputs. On the next run it reads the manifest, fingerprints the source files, and skips any package whose inputs did not change. Incremental type-checking, for free, derived from the same dependency shape the rest of your monorepo already encodes.

The second half of this lesson is about what happens after types work: getting packages out the door. You have done all this work to keep packages isolated and composable. Now you want to publish some of them to npm — or to a private registry — so consumers outside the monorepo can use them. The discipline here is **Changesets**: a tool that makes versioning a deliberate, auditable act rather than a one-person judgment call. Every meaningful change earns a small file in `.changeset/` that declares which packages it touched and how big the bump is. When you are ready to release, Changesets aggregates all those files into version bumps and changelogs in a single automated step.

These two systems — project references and Changesets — sit at the junction of "the monorepo works well for developers" and "the monorepo ships reliably to the world." Rung 9 is where you close that loop.

---

## What's actually happening

### TypeScript project references, ground up

A standard `tsconfig.json` for a package in a monorepo might look like this:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "dist",
    "declarationDir": "dist"
  },
  "include": ["src"]
}
```

This is a normal tsconfig. Nothing here tells TypeScript that `@acme/utils` (which this package imports) is a sibling package in the same repo rather than a node module installed under `node_modules`. TypeScript will either find it there, or it will fail to find it, or you will have used `paths` to redirect the import — more on that shortly.

To enable project references you add two things:

**On the depended-upon package (the supplier):** set `composite: true` in `compilerOptions`. This tells TypeScript: "This project is allowed to be referenced by others. I promise to emit declaration files. I will maintain a `.tsbuildinfo` file." Composite mode enforces that `declaration` is `true`, that `declarationDir` or `outDir` is set, and that all source files are under `rootDir`. These constraints exist because other projects will be reading this package's outputs — TypeScript needs a stable contract.

**On the depending package (the consumer):** add a `references` array:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "dist",
    "composite": true,
    "declaration": true
  },
  "include": ["src"],
  "references": [
    { "path": "../utils" },
    { "path": "../logger" }
  ]
}
```

Each entry in `references` is a relative path to another package's directory (or to its `tsconfig.json` directly). TypeScript now knows: before I can type-check this package, I need the outputs of `../utils` and `../logger` to exist. If they don't, it will build them first.

### `tsc -b` — build mode

The normal `tsc` command processes a single tsconfig in isolation. `tsc -b` (or `tsc --build`) is the project-references-aware build mode. You can point it at a single package's tsconfig, or at a root-level tsconfig that itself contains a `references` array pointing at all your packages:

```json
// tsconfig.json at the repo root
{
  "files": [],
  "references": [
    { "path": "packages/logger" },
    { "path": "packages/utils" },
    { "path": "packages/api-client" },
    { "path": "apps/web" }
  ]
}
```

Running `tsc -b` from the repo root will build all referenced projects in topological order. If `api-client` depends on `utils`, TypeScript ensures `utils` is built first. The `.tsbuildinfo` file written per package records the hash of every input file so that on subsequent runs TypeScript can skip packages whose inputs are unchanged. This is incremental type-checking at the project level, not just the file level.

The `--watch` flag works here too: `tsc -b --watch` keeps a long-running process that reacts to file changes, recompiling only the affected projects and their downstreams. During active development this is how you get near-instant type feedback without re-checking the whole graph.

One subtlety: `tsc -b` does not just type-check — it emits. The emit (`.js` files plus `.d.ts` files) is what downstream projects consume. In many monorepo setups you want separate steps for "does this type-check cleanly?" and "does this build?" You can run `tsc -b --noEmit` to get type-checking without writing output files, though some teams find this slightly slower than using the full build because the `.tsbuildinfo` optimization is less effective without actual outputs.

### Declaration files and declaration maps

The `.d.ts` files emitted by composite packages are what downstream packages actually read for type information. They are the "published surface" at the type level — the same way `exports` in `package.json` controls what JavaScript consumers can import, `.d.ts` files control what TypeScript consumers can see.

**Declaration maps** (`declarationMap: true`) add a further layer: they emit a `.d.ts.map` file that maps back from the declaration to the original `.ts` source. When a developer using your package ctrl-clicks a symbol, their editor jumps to the original `.ts` file instead of the generated `.d.ts`. In a monorepo where all source is local, this is the difference between "go to source" and "go to a type stub." Enable it. The cost is small; the developer experience gain is large.

### Path mapping: the interplay between `paths` and references

Path mapping (the `paths` field in `compilerOptions`) lets you write:

```json
"paths": {
  "@acme/utils": ["../../packages/utils/src/index.ts"],
  "@acme/logger": ["../../packages/logger/src/index.ts"]
}
```

...and have TypeScript resolve imports of `@acme/utils` directly to source during development. This is useful in editors when you want types to reflect your latest uncommitted source rather than the last emit. It also underpins the "no-build-step in dev" pattern some teams use.

The relationship between `paths` and project references is a common point of confusion. They serve overlapping but distinct purposes:

- `paths` is a **resolution redirect**: it tells TypeScript's module resolver where to find a module. It works with or without project references.
- `references` is a **build ordering directive**: it tells `tsc -b` what order to build things in and which `.tsbuildinfo` caches to consult.

If you use both — which is the common setup — they must stay in sync. If `paths` points at `packages/utils/src/index.ts` but you have no reference to `packages/utils`, `tsc -b` will still build correctly (because paths redirects the import to source), but you lose the incremental optimization because TypeScript isn't treating `utils` as a separate compiled unit. Conversely, if you have the reference but no path mapping, TypeScript in `tsc -b` mode will look in the compiled output (`dist/`) for the declaration file, which is the correct production behavior but requires that `dist/` is up to date.

Many teams settle on a convention: use `paths` in a base tsconfig that points at the source for editor use, and rely on references for build mode. Others use `paths` pointing at `dist/` (the compiled output) to keep everything consistent. What matters is picking one approach and enforcing it consistently — mismatches are a reliable source of "types work in my editor but tsc -b fails" confusion.

### The base tsconfig pattern

At the repo root, a `tsconfig.base.json` (the name is a convention, not magic) holds the compiler options that every package inherits:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": false,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "paths": {
      "@acme/utils": ["./packages/utils/src/index.ts"],
      "@acme/logger": ["./packages/logger/src/index.ts"]
    }
  }
}
```

Each package then extends this and adds only what is specific to it — primarily `rootDir`, `outDir`, and `references`. This avoids the subtle bugs that come from two packages disagreeing on `strict` or `target`.

A trap here: `paths` in the base tsconfig uses paths relative to the base tsconfig file, not relative to the extending package. If your base tsconfig is at the repo root and a package three directories deep extends it, the paths are still resolved from the root. TypeScript documents this behavior, but it surprises people. Check actual resolution with `tsc --traceResolution` when something is off.

### From build to release: why Changesets?

Once your packages build cleanly and your types are correct, you face a different problem. You have fifteen packages. A developer fixes a bug in `@acme/utils`. Three other packages depend on `utils`. Maybe one of those — `@acme/api-client` — is also a published package. Who increments whose version? By how much? Who writes the changelog?

Without tooling, this is either someone making a judgment call on every release, or (more commonly) all packages being bumped in lockstep just to avoid thinking about it. Lockstep bumps obscure what actually changed. Someone installing `@acme/api-client@2.14.0` sees that it bumped but has no changelog entry because only `utils` changed under the hood.

Changesets solves this by separating two concerns:

1. **Authorship** — the developer who makes a change declares what changed and how significant it is, at the time they make the change.
2. **Aggregation** — at release time, a tool reads all those declarations and computes the correct version bumps and changelogs automatically.

The developer's declaration is a tiny markdown file committed alongside their code change. The aggregation happens once, as a dedicated "version" step, before publishing.

### The changeset file

Running `npx changeset add` (or `changeset` if installed locally) opens an interactive prompt asking:

- Which packages did this change affect?
- For each affected package: `major`, `minor`, or `patch`?
- A short summary to include in the changelog.

It writes a file like `.changeset/brave-lions-dance.md` (the name is auto-generated and meaningless):

```markdown
---
"@acme/utils": patch
"@acme/api-client": minor
---

Fix off-by-one in pagination helper; expose new `paginate` utility in api-client.
```

This file lives in the repo and travels with the PR. It is the paper trail. Anyone reviewing the PR can see what version impact is claimed. Code review and release planning happen at the same moment.

### The version step

When it is time to release — typically on merge to the main branch via CI — you run:

```sh
npx changeset version
```

This reads every `.changeset/*.md` file, computes the aggregated semver bumps for each package (if a package appears in three changesets, the highest bump wins), updates every affected `package.json` version, writes `CHANGELOG.md` entries, and deletes the consumed changeset files. The result is a single commit with all version bumps and changelog updates. No human decided the version numbers — the accumulated changeset files did.

### The publish step

After the version commit, you run:

```sh
npx changeset publish
```

This checks each package whose version is higher than what is in the registry and runs `npm publish` (or the equivalent for your package manager) for it. Packages that did not change are not touched.

For a dry run — useful in CI for verifying what would be published without actually publishing:

```sh
npx changeset publish --dry-run
```

This prints what would be published and from where, without touching the registry.

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant Repo as Git repo
  participant CI as CI on main
  participant Reg as npm registry

  Dev->>Repo: commit code change plus changeset file
  Repo->>CI: merge to main triggers release job
  CI->>CI: changeset version, aggregate bumps, write CHANGELOG
  CI->>Repo: commit the version bump
  CI->>Reg: changeset publish, workspace ranges rewritten
```

*Authorship (the changeset file) and aggregation (the version step) happen at different times and by different actors, so no one person eyeballs every release.*

### The pivotal decision: fixed vs independent versioning

Changesets supports two modes and this is a decision you must make explicitly for your repo.

**Fixed versioning** (sometimes called lockstep): a group of packages shares a single version number. When any package in the group bumps, all packages in the group bump to the same new version. The configuration looks like:

```json
// .changeset/config.json
{
  "fixed": [["@acme/utils", "@acme/logger", "@acme/api-client"]]
}
```

All three packages always share the same version. If `utils` gets a patch and `logger` is unchanged, both still move to the new version together.

Pros: simpler to reason about ("just use the latest of everything"), compatible dependency ranges are trivially satisfied within the group, external consumers do not need to think about which combinations of versions work together.

Cons: noisy changelogs (packages bumped for changes they didn't participate in), potentially confusing semver signal (a patch to one package causing a bump in others implies a change that isn't there).

Best for: tightly coupled packages that are nearly always released together — a design system library suite, a framework's core + plugins, anything where "you should always update all of them at once" is the expected consumer behavior.

**Independent versioning**: each package moves at its own pace. `@acme/utils` is on `1.4.2`. `@acme/api-client` is on `3.1.0`. Each bumps only when something actually changed in it.

Pros: accurate semver signal, changelogs only contain real changes, consumers upgrading one package are not forced to deal with others.

Cons: you must manage inter-package dependency ranges carefully. If `api-client` depends on `utils` and you make a breaking change to `utils`, you must bump `utils` to a new major AND update `api-client`'s declared dependency on `utils` AND bump `api-client` accordingly. Changesets helps automate this "bumping dependents" cascade, but you need to pay attention.

Best for: packages with independent lifecycles, packages that evolve at different rates, large repos where not all packages are owned by the same team.

Most repos start fixed (it's simpler) and discover they want independent as the repo grows and packages diverge. Making the change later is mechanical but requires a coordinated version bump.

### workspace: rewriting — why it matters for publishing

Throughout development your `package.json` files use the `workspace:` protocol to express inter-package dependencies:

```json
{
  "dependencies": {
    "@acme/utils": "workspace:*"
  }
}
```

This is a package-manager convention (pnpm's native, yarn's adaptation) meaning "use whatever version is locally linked." It is perfect for development — you always get the local copy. But it is meaningless to external consumers. If `@acme/api-client` is published to npm with `"@acme/utils": "workspace:*"` in its published `package.json`, anyone installing `api-client` from npm will see a dependency on `workspace:*` that no public registry can resolve.

Changesets (and your package manager) handle this rewriting automatically during publish. Before the package is sent to the registry, `workspace:*` is replaced with the actual semver version of the referenced package at publish time — e.g., `"@acme/utils": "^1.4.2"`. The `workspace:^` and `workspace:~` variants get rewritten to the corresponding range type.

You generally do not need to think about this, but you need to know it happens so that when you look at a published package's `package.json` in the registry and see real version numbers, you understand they were not written by hand — and conversely, if publishing fails because a package version is not yet in the registry, you know to check whether the workspace rewrite mapped to a version that does not exist yet.

### Private vs publishable packages

Not everything in your monorepo is meant for the outside world. Applications (`apps/web`, `apps/api`) are never published. Internal tooling packages, test utilities, shared configuration packages — often private too.

Mark a package private by setting `"private": true` in its `package.json`. Changesets and your package manager will refuse to publish private packages. This is a guardrail worth having explicit: it documents intent and prevents accidental publishes.

An internal-only package can still have composite TypeScript, still be part of the build graph, still have its types resolved by downstream packages in the repo. "Private" is purely a publishing concern, not a build concern. Many monorepos have the shape: a few publishable packages (the SDK, the CLI, a shared component library) and many more private packages (apps, internal utilities). The build graph spans all of them; the publish step touches only the public ones.

---

## The workflow (copy this)

### Part 1: Wiring up TypeScript project references

**Step 1: Audit your package dependency graph.**
Before touching tsconfigs, know which packages depend on which. Your task orchestrator's dependency graph (from `turbo run build --graph` or `nx graph`) is the source of truth. Project references must mirror this graph exactly.

**Step 2: Create or update `tsconfig.base.json` at the repo root.**
Set your shared `compilerOptions` here: `target`, `module`, `moduleResolution`, `strict`, `declaration: true`, `declarationMap: true`, `sourceMap: true`. Add `paths` entries for every publishable/buildable package pointing at its source entry point.

**Step 3: For each leaf package (no local dependencies), update its `tsconfig.json`.**
- Extend the base tsconfig.
- Set `composite: true`, `rootDir: "src"`, `outDir: "dist"`.
- Add `"include": ["src"]`.
- Add `"references": []` (empty, it's a leaf).

**Step 4: For each package that depends on other local packages, add references.**
For each local package it imports, add an entry to `references` pointing at that package's directory. The path is relative from this package's `tsconfig.json`.

**Step 5: Update the root `tsconfig.json`.**
This file is only used by `tsc -b` to orchestrate the whole build. Set `"files": []` (so it does not try to include any source files itself) and list all packages and apps in `references`.

**Step 6: Run `tsc -b` from the repo root.**
Expect errors on first run — missing declaration files, misconfigured paths, forgotten `composite` flags. Fix them one package at a time, starting from leaves.

**Step 7: Run `tsc -b` a second time.**
It should complete faster than the first run. Check that `.tsbuildinfo` files appeared in each package's `dist/`. These are your incremental cache.

**Step 8: Touch a source file in a leaf package and run `tsc -b` again.**
Only that package and its downstream dependents should recompile. Verify by watching the output — unchanged packages should show "skipped" or have no output.

**Step 9: Verify go-to-source works in your editor.**
Import something from a sibling package and ctrl-click the import. You should land on the `.ts` source, not the `.d.ts` declaration file. If you land on `.d.ts`, check that `declarationMap: true` is set on the depended-upon package.

### Part 2: Wiring up Changesets

**Step 10: Install and initialize Changesets.**
```sh
pnpm add -D @changesets/cli -w   # -w for workspace root
npx changeset init
```
This creates `.changeset/config.json` and `.changeset/README.md`.

**Step 11: Configure fixed vs independent versioning.**
Open `.changeset/config.json`. Decide:
- If fixed: add a `"fixed"` array listing the packages that move together.
- If independent: the default is independent — no `fixed` array needed.
Also verify `"baseBranch"` matches your main branch name.

**Step 12: Mark private packages.**
Ensure every non-publishable package has `"private": true` in its `package.json`. Changesets will ignore them automatically.

**Step 13: Make a meaningful change to a package.**
Change something real — a bug fix, a new export, an API change.

**Step 14: Add a changeset.**
```sh
npx changeset add
```
The interactive prompt asks which packages changed and how significant the bump is. Select the affected packages and the appropriate semver level. Write a clear one-liner for the changelog.

**Step 15: Commit the changeset file alongside your code change.**
The `.changeset/<random-name>.md` file is part of the PR. Reviewers can see the version intent.

**Step 16: Run the version step (locally to see the effect).**
```sh
npx changeset version
```
Inspect the resulting changes to `package.json` versions and `CHANGELOG.md`. Confirm the bump levels are what you intended.

**Step 17: Dry-run publish.**
```sh
npx changeset publish --dry-run
```
Confirm the right packages would be published and the right versions would be sent to the registry. Verify no private packages appear in the list.

**Step 18: Document your versioning strategy decision.**
Write a short note (in `CONTRIBUTING.md`, a team wiki, or a `.changeset/STRATEGY.md`) recording which mode you chose (fixed vs independent) and why. This prevents the next engineer from re-litigating the decision without context.

---

## Produce the artifact

Below is the concrete artifact this lesson asks you to produce. Adapt the package names and paths to your actual repo.

### tsconfig.base.json (repo root)

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "paths": {
      "@acme/utils": ["./packages/utils/src/index.ts"],
      "@acme/logger": ["./packages/logger/src/index.ts"],
      "@acme/api-client": ["./packages/api-client/src/index.ts"]
    }
  }
}
```

### tsconfig.json (repo root — build orchestration only)

```json
{
  "files": [],
  "references": [
    { "path": "packages/logger" },
    { "path": "packages/utils" },
    { "path": "packages/api-client" },
    { "path": "apps/web" }
  ]
}
```

### packages/utils/tsconfig.json (a leaf package)

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "dist",
    "composite": true
  },
  "include": ["src"],
  "references": []
}
```

### packages/api-client/tsconfig.json (depends on utils and logger)

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "dist",
    "composite": true
  },
  "include": ["src"],
  "references": [
    { "path": "../utils" },
    { "path": "../logger" }
  ]
}
```

### A changeset file (.changeset/brave-lions-dance.md)

```markdown
---
"@acme/utils": patch
"@acme/api-client": minor
---

Fix off-by-one in pagination helper; expose new `paginate` utility on api-client public surface.
```

### .changeset/config.json (independent versioning example)

```json
{
  "$schema": "https://unpkg.com/@changesets/config/schema.json",
  "changelog": "@changesets/cli/changelog",
  "commit": false,
  "fixed": [],
  "linked": [],
  "access": "restricted",
  "baseBranch": "main",
  "updateInternalDependencies": "patch",
  "ignore": []
}
```

### Versioning strategy decision note

```markdown
## Versioning Strategy

Mode: **independent**

Rationale: @acme/utils and @acme/logger evolve at different cadences from @acme/api-client.
Consumers of api-client should see an accurate semver signal for api-client changes specifically.
The fixed-versioning option was considered but rejected because it would force version bumps
on unchanged packages and obscure actual change scope in changelogs.

Owner: platform team
Last reviewed: 2024-Q3
```

### Key commands reference

```sh
# Build all packages in topological order, incrementally
tsc -b

# Build and watch
tsc -b --watch

# Type-check without emitting (note: slightly less incremental)
tsc -b --noEmit

# Verify what tsc -b would build without doing it
tsc -b --dry

# Add a changeset interactively
npx changeset add

# Aggregate changesets into version bumps and changelogs
npx changeset version

# Dry-run publish (see what would go to the registry)
npx changeset publish --dry-run

# Actually publish
npx changeset publish
```

---

## Pitfalls

**Pitfall 1: References out of sync with actual package.json deps**

*The tell:* A package imports `@acme/utils` and the import resolves in the editor (because `paths` handles it), but `tsc -b` rebuilds far too much, or reports errors about missing declaration files when run clean, or the downstream package builds before the upstream.

*Fix:* Every `dependencies` or `devDependencies` entry that points at a local package must have a matching entry in `references`. These two lists must be kept in sync manually — neither TypeScript nor your package manager will enforce it automatically. Some teams write a lint script that checks this invariant. When you add a new local dependency, immediately add the corresponding reference.

---

**Pitfall 2: Forgetting `composite: true`**

*The tell:* Running `tsc -b` produces the error: "Referenced project 'packages/utils' must have setting 'composite: true'." Or: the build runs but `.tsbuildinfo` files are not produced, and incremental builds are no faster than full builds.

*Fix:* Every package that is referenced by another must have `composite: true`. The option enforces a set of other constraints (declaration output, rootDir, etc.) — these constraints are what makes the package trustworthy as a build dependency. Add `composite: true` and address any new errors it surfaces (they are usually about missing `declaration: true` or an unset `outDir`).

---

**Pitfall 3: Paths that work in TypeScript but break at runtime or bundle time**

*The tell:* Types resolve cleanly, `tsc -b` passes, but when you actually run the app or bundle it for production, imports from `@acme/utils` fail with "Cannot find module" — or worse, they resolve to a stale cached version.

*Fix:* TypeScript's `paths` are a compile-time redirect only. They do not affect Node.js module resolution at runtime, and they do not affect most bundlers unless you configure them separately (via `alias` in Webpack/Vite/esbuild, or via `moduleNameMapper` in Jest). In a monorepo, runtime resolution is handled by the `workspace:` protocol in `package.json` and the symlinks your package manager creates in `node_modules`. Make sure your runtime entry points come from `dist/` (the compiled output), not `src/`, unless you have a build tool that handles the translation. The safest mental model: `paths` is for the TypeScript compiler; `node_modules` symlinks are for Node.

---

**Pitfall 4: Choosing independent versioning without the tracking discipline to sustain it**

*The tell:* Over several months, the inter-package dependency ranges in `package.json` become stale. `@acme/api-client` declares `"@acme/utils": "^1.0.0"` but `utils` is now on `2.0.0` with breaking changes. External consumers installing `api-client` get an incompatible version of `utils`. Or worse: internal changes silently break because `api-client` is not bumped after a breaking change to `utils`.

*Fix:* Independent versioning requires that the person making a breaking change to `utils` also adds a changeset for every package that depends on `utils` (or lets Changesets' `updateInternalDependencies` setting handle cascading patch bumps automatically). Review your `config.json`'s `updateInternalDependencies` setting — it controls whether Changesets automatically adds patch bumps to internal consumers of a changed package. If your team is small or the graph is tight, consider fixed versioning for the public packages group to keep the cognitive load manageable.

---

**Pitfall 5: Published package points at a workspace version that doesn't exist in the registry**

*The tell:* A consumer installing your published package gets an npm error: "No matching version found for @acme/utils@workspace:*". Or they see a `peerDependencies` entry with `workspace:^` literally in it.

*Fix:* This means the `workspace:` rewrite did not happen, or the published package somehow preserved the raw workspace specifier. Verify you are running `changeset publish` (which triggers the rewrite) and not manually running `npm publish` from inside a package. If using a CI pipeline, confirm the publish step is invoked via Changesets and not a custom script that bypasses the rewrite. Also verify that your package manager's publish configuration is not skipping the pre-publish transformation step.

---

**Pitfall 6: Accidentally publishing a package that should have stayed private**

*The tell:* `changeset publish` runs and publishes `@acme/internal-test-utils` or `apps/web` to the npm registry. The publish may succeed (if you have credentials) or fail with an access error — either way, the intent was wrong.

*Fix:* `"private": true` in `package.json` is your guard. Changesets respects this field and will skip private packages during publish. Audit every package in your repo and ensure that anything not intended for public consumption has `"private": true`. Make this a checklist item when creating new packages. Some teams run a CI check that verifies: every package in `apps/` is private, every package in `packages/` that is not in an approved list is also private.

---

## Terms used

- **TypeScript project references**: A TypeScript feature where each package declares itself a `composite` project and lists its local package dependencies in a `references` array, enabling `tsc -b` to compile in topological order with incremental caching.
- **composite**: A `compilerOptions` flag that marks a tsconfig as a referenceable project. Requires `declaration: true` and an explicit `outDir`. Enables `.tsbuildinfo` generation.
- **tsc build mode** (`tsc -b`): The TypeScript compiler invocation that understands project references. Builds all referenced projects in dependency order, skipping unchanged projects using `.tsbuildinfo` manifests.
- **tsbuildinfo**: A JSON file written alongside compiled output by `tsc -b`. Records the input file hashes and compilation state used for incremental rebuilds.
- **incremental type-checking**: Reusing prior compilation state (via `.tsbuildinfo`) to check and emit only what changed, rather than the full project every time.
- **declaration file** (`.d.ts`): A TypeScript file containing only type information, no runtime code. Generated by `tsc` when `declaration: true`. What downstream packages read for type resolution.
- **declaration map** (`.d.ts.map`): A source map from a `.d.ts` file back to the original `.ts` source. Enables "go to source" in editors instead of "go to type stub."
- **base tsconfig**: A `tsconfig.base.json` at the repo root containing shared `compilerOptions` that all packages extend. Ensures consistency in `strict`, `target`, `module`, etc.
- **path mapping** (`paths`): A `compilerOptions` field that redirects module resolution from a specifier (e.g., `@acme/utils`) to a file path on disk. Compile-time only; does not affect runtime resolution.
- **Changesets**: A tool for managing versioning and changelogs in monorepos. Developers drop changeset files alongside changes; a version step aggregates them into semver bumps and changelog entries.
- **changeset file**: A small markdown file in `.changeset/` declaring which packages a change affects and at what semver bump level (major/minor/patch), plus a changelog summary.
- **semver**: Semantic versioning. A three-part version number (major.minor.patch) where major = breaking change, minor = backward-compatible feature, patch = backward-compatible fix.
- **semver bump**: Incrementing one of the three semver components (major, minor, or patch) in response to a change.
- **changelog**: A human-readable record of what changed between versions. Changesets auto-generates these from changeset file summaries during the version step.
- **fixed versioning** (lockstep): A Changesets mode where a group of packages always share the same version number and bump together.
- **independent versioning**: A Changesets mode where each package bumps its own version only when it has changes, independently of other packages.
- **workspace: rewriting**: The process by which `workspace:*` (and `workspace:^`, `workspace:~`) specifiers in `package.json` are replaced with real semver ranges at publish time, so external consumers get valid dependency declarations.
- **private package**: A package with `"private": true` in its `package.json`. Cannot be published to a registry. Internal-only by declaration.
- **publish**: Sending a package to a registry (npm or private) so external consumers can install it.
- **DAG** (directed acyclic graph): A graph with directed edges and no cycles. The monorepo package dependency graph is a DAG; project references mirror its structure.
- **topological order**: An ordering of nodes in a DAG such that every dependency comes before the packages that depend on it. How `tsc -b` determines build order.
- **package boundary**: The explicit surface between packages — what is exported, what version it is at, what types it exposes. Project references and Changesets together define and enforce this at the type and release level.
- **exports field**: The `"exports"` field in `package.json` that declares the public surface of a package for JavaScript consumers — what entry points are allowed and what they resolve to.

---

## Going deeper

**Read:**
- The TypeScript handbook section on project references (typescriptlang.org/docs/handbook/project-references.html) — the canonical reference for `composite`, `references`, and `tsc -b` semantics.
- The Changesets documentation (github.com/changesets/changesets) — especially the "detailed explanation" document and the `config.json` reference for understanding `fixed`, `linked`, and `updateInternalDependencies`.
- Your package manager's documentation on `workspace:` rewriting — pnpm, yarn, and npm handle this slightly differently.

**Practice:**
- Take a monorepo with two or three packages and wire up project references from scratch. Run `tsc -b`, touch a source file in a leaf package, and verify only the affected packages recompile.
- Initialize Changesets on the same repo. Make a change, add a changeset, run `changeset version`, and inspect the resulting `CHANGELOG.md`. Then run `changeset publish --dry-run` and confirm which packages would ship.
- Deliberately break the references-vs-deps sync: add a local import without a matching `references` entry, and observe what `tsc -b` does. Then fix it. The error messages at this rung should feel familiar, not surprising.

**Bridge to rung 10:**
You now have a monorepo where types resolve correctly, builds are incremental, and releases are intentional and auditable. The final rung assembles all of this into a production CI pipeline: affected-only task runs, remote cache sharing across CI workers, job sharding for parallelism, code generators to enforce conventions at scale, and an honest accounting of when the monorepo model itself becomes a liability and what alternatives (Bazel, sparse checkouts, splitting the repo) exist. Rung 10 is where you stop configuring the monorepo and start deciding whether you should have one at all.
