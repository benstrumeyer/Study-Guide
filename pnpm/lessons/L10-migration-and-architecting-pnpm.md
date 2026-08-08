# Migration and Architecting a pnpm-Based Repo
> **The final form**: Take any npm or yarn project onto pnpm end to end — import the lockfile, survive the phantom-dependency fallout, configure CI store caching, and ship a clean deployable artifact.

**Tier:** Master  ·  **Lesson handle:** Migrate a real npm/yarn project to pnpm end to end — import the lockfile, fix every phantom-dependency break, set up store caching in CI, and produce a deployable pruned artifact — then write a short rationale for the node-linker and CI choices you made.

---

## Intuition

Imagine you have lived in the same apartment for years. Your stuff is everywhere — some of it is yours, some drifted in from roommates who moved out long ago. One day you decide to move into a new building with a strict landlord: every item in the apartment must be on the lease, or it doesn't get a key. Moving day reveals two categories of problem: (1) the things that were legitimately yours but you never bothered to list on the lease, and (2) the truly ghostly items — things nobody can quite account for.

That is what migrating to pnpm feels like. Your old package manager (npm or yarn) ran a flat `node_modules`, which gave every package in your tree access to every other package regardless of who declared it. pnpm's symlinked layout enforces the lease: if your code `require`s a package your `package.json` never declared, pnpm won't give it a path. Migration is primarily the exercise of auditing your lease and legitimizing everything that should be there.

The reward for doing this work is substantial: a repo where the dependency graph is honest, installs are fast, CI is efficient because the store can be cached, and deploys are clean because `pnpm deploy` prunes exactly the slice you ship.

The mental model to carry through this lesson:

1. **Import** — bridge from the old lockfile so you don't re-resolve the entire graph from scratch.
2. **Audit** — let pnpm's strictness show you every phantom dependency; fix them one by one.
3. **Configure** — decide on `node-linker` mode, peer handling, and any necessary hoisting exceptions.
4. **Cache** — teach CI to reuse the content-addressable store so installs are near-instant after the first cold run.
5. **Deploy** — produce a self-contained artifact (pruned package or published workspace package) that carries exactly its own dependency closure.

```mermaid
flowchart TD
    A["Import<br/>(seed pnpm-lock.yaml<br/>from the old lockfile)"] --> B["Audit<br/>(fix phantom<br/>dependencies)"]
    B --> C["Configure<br/>(node-linker, hoisting,<br/>build script approval)"]
    C --> D["Cache<br/>(CI store caching)"]
    D --> E["Deploy<br/>(pnpm deploy or publish)"]
```
*The five phases run in this order — each one assumes the previous phase's fallout has already been cleaned up.*

---

## What's actually happening

### Lockfile import

pnpm ships a command — `pnpm import` — that reads an existing `package-lock.json` (npm) or `yarn.lock` (Yarn classic or Berry) and produces a `pnpm-lock.yaml` seeded from the resolved versions in that file. This matters because resolution is not free: it means hitting the registry, evaluating semver ranges, and picking winners for every version conflict. If you already have a lockfile that was battle-tested in production, you don't want to throw it away and risk a silent version bump sneaking in. Importing preserves the exact resolved graph; only the format changes.

After import you still run `pnpm install` to actually materialize the `node_modules`. At this point pnpm builds its symlinked virtual store and installs only declared direct dependencies into the top-level scope. That is when phantom dependencies get exposed.

### Phantom dependency exposure

Under npm/yarn, `node_modules` is flat. If package A depends on lodash and your code also uses lodash but you never declared it, `require('lodash')` still works — Node finds it in the flat tree. pnpm's layout does not hoist transitive packages to the root. Your code can only resolve packages your own `package.json` declares. Anything else throws `MODULE_NOT_FOUND`.

This strictness is not a bug — it is the feature. It forces you to make the dependency graph honest. The fix is always the same: `pnpm add <the-missing-package>` in whichever package actually uses it.

### node-linker modes

pnpm supports three `node-linker` values:

- **`isolated`** (the default): strict symlinked layout. Maximum correctness; surfaces phantom dependencies immediately.
- **`hoisted`**: pnpm installs packages but produces a flat `node_modules` like npm does. This is an escape hatch for ecosystems that are deeply hostile to symlinks — certain React Native toolchains, some Electron build tools, or legacy monorepos with hardcoded path assumptions. You lose phantom-dependency protection but keep the content-addressable store.
- **`pnp`**: Plug'n'Play mode (borrowed from Yarn Berry). No `node_modules` at all; a loader patch resolves everything. Requires editor and tool support; narrow use case.

Choosing between `isolated` and `hoisted` is the central architectural decision of a migration. The right default is `isolated`. Switch to `hoisted` only when specific tools break and you have confirmed that isolation is the cause (not just a misconfiguration).

### Hoisting exceptions

When you are running `isolated` mode but a specific package is known to require hoisting, you can hoist just that package rather than the whole tree. The `.npmrc` key `public-hoist-pattern` lets you name glob patterns that get promoted to the root. pnpm ships sensible defaults for common tooling (ESLint plugins, TypeScript, certain Babel presets). You can extend those defaults without blowing up the entire isolation model.

```ini
# .npmrc — hoist only specific packages that require root-level resolution
public-hoist-pattern[]=*eslint*
public-hoist-pattern[]=*prettier*
```

This is a surgical escape hatch, not a wholesale retreat.

### CI store caching

The pnpm content-addressable store lives at a path you can configure (`store-dir` in `.npmrc` or `PNPM_HOME`). Because every file in the store is addressed by content hash, the cache is safe to share across branches, across PRs, and even across projects on the same runner. The cache key strategy that works best in practice:

- **Primary key**: hash of `pnpm-lock.yaml`. When the lockfile hasn't changed, every file in the store is already there; `pnpm install` becomes a pure linking operation (very fast).
- **Restore key**: hash of just `package.json` files, then a bare prefix. This gives partial cache hits when the lockfile changed but many packages didn't.

Most CI platforms (GitHub Actions, GitLab CI, CircleCI, Buildkite) have cache primitives that map directly to this pattern. The pnpm team also maintains a dedicated GitHub Actions action (`pnpm/action-setup`) that handles installation of pnpm itself and exposes the store path for caching.

### pnpm deploy

For production services, you do not want to ship your entire monorepo `node_modules`. You want just the dependency closure of the one package you are deploying. `pnpm deploy` does this:

```
pnpm --filter my-api deploy /path/to/deploy/dir
```

It produces a self-contained directory with:
- The package source
- A `node_modules` containing only that package's runtime dependencies (no devDependencies, no sibling workspace packages as source — they get bundled or included as needed)
- No symlinks pointing back into the monorepo

The resulting directory can be dropped into a Docker image, a serverless bundle step, or an EC2 AMI without any monorepo plumbing.

### Workspace specifier rewriting on publish

When you publish a package from a workspace, any `workspace:` specifiers in its `package.json` dependencies get rewritten to real semver ranges. `workspace:*` becomes the exact current version of the referenced package. `workspace:^` becomes a caret range. This happens automatically during `pnpm publish` and during `pnpm pack`. The published tarball looks like a standalone package with normal version pins — consumers on the registry see nothing unusual.

`catalog:` specifiers (from L9) are similarly rewritten at publish time using the resolved version from the catalog. Downstream consumers receive a concrete version, not a catalog reference.

---

## The workflow (copy this)

This is the full end-to-end migration procedure. Run it on a branch; do not touch main until the smoke test passes.

### Phase 1 — Import and initial install

**1. Install pnpm globally.**
Follow the official installation docs for your Node version and OS. Verify with `pnpm --version`. Do not assume a specific version number — check the pnpm docs for the current stable release.

**2. Import the existing lockfile.**
```bash
# From the repo root (where package-lock.json or yarn.lock lives)
pnpm import
```
This reads the existing lockfile and writes `pnpm-lock.yaml`. Commit nothing yet.

**3. Delete the old lockfile and node_modules.**
```bash
rm package-lock.json   # or yarn.lock
rm -rf node_modules
```
If this is a monorepo, delete all nested `node_modules` directories too.

**4. Run the initial install.**
```bash
pnpm install
```
Read the output carefully. Note every `ERR_PNPM_PEER_DEP_ISSUES` and every module resolution error — these are your to-do list.

### Phase 2 — Fix phantom dependencies

**5. Run your build and test suite immediately.**
```bash
pnpm run build
pnpm test
```
Collect every `Cannot find module` error. These are phantom dependencies.

**6. For each phantom dependency, add it to the declaring package.**
The rule: add the package to the `package.json` of the code that imports it, not to the root unless the root actually uses it.
```bash
# If the error is in packages/api:
pnpm --filter api add lodash
# If it's a dev tool used only in that package:
pnpm --filter api add -D @types/lodash
```

**7. Repeat until build and tests pass cleanly.**
It is common to have a cascade — fixing one phantom reveals another. Be patient; the graph is becoming honest.

**8. Audit peer dependency warnings.**
```bash
pnpm install 2>&1 | grep -i peer
```
For each warning, decide: (a) add the peer as a direct dependency if your code genuinely uses it, (b) silence the warning with `peerDependencyRules` in `.npmrc` if you are certain the version mismatch is harmless, or (c) update the depending package.

### Phase 3 — Configure .npmrc for your ecosystem

**9. Decide on node-linker.**
Start with the default (isolated). Run the full test suite including any native build tools (Storybook, Metro bundler, etc.). If something breaks that you cannot fix by adding a declared dependency or adjusting hoisting patterns, switch to hoisted for that workspace or the whole repo.

```ini
# .npmrc
node-linker=isolated
```

For a React Native repo where Metro refuses to resolve symlinks:
```ini
node-linker=hoisted
```

**10. Add targeted hoisting for tooling that needs it.**
```ini
# .npmrc — extend the default public-hoist-pattern
public-hoist-pattern[]=*eslint*
public-hoist-pattern[]=*stylelint*
public-hoist-pattern[]=*babel-plugin*
```

**11. Gate lifecycle scripts.**
By default, pnpm requires explicit approval before running `postinstall` scripts from packages. Review which packages need it and add them:
```ini
# .npmrc
onlyBuiltDependencies[]=esbuild
onlyBuiltDependencies[]=@swc/core
```
Check the current pnpm docs for the exact key name, as this configuration surface has evolved across major versions.

**12. Commit `.npmrc` and the lockfile together.**
```bash
git add .npmrc pnpm-lock.yaml package.json   # and any package-level package.json changes
git commit -m "chore: migrate to pnpm"
```

### Phase 4 — CI store caching

**13. Configure pnpm installation in CI.**
Using GitHub Actions as the reference:

```yaml
# .github/workflows/ci.yml
- uses: pnpm/action-setup@v4
  with:
    version: latest   # pin to a specific version in production

- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'pnpm'     # this key tells setup-node to cache the pnpm store
```

The `cache: 'pnpm'` option in `actions/setup-node` handles store-path discovery and key generation automatically. If you need manual control:

```yaml
- name: Get pnpm store directory
  id: pnpm-cache
  run: echo "STORE_PATH=$(pnpm store path)" >> $GITHUB_OUTPUT

- uses: actions/cache@v4
  with:
    path: ${{ steps.pnpm-cache.outputs.STORE_PATH }}
    key: ${{ runner.os }}-pnpm-store-${{ hashFiles('**/pnpm-lock.yaml') }}
    restore-keys: |
      ${{ runner.os }}-pnpm-store-
```

**14. Verify cache behavior.**
Run CI twice on the same branch. The second run should show cache hit and a dramatically shorter install step. If it doesn't, check that the store path is what you expect (`pnpm store path` locally vs. in CI).

**15. Prune the store periodically.**
Add a weekly or monthly CI job (or a local cron) that runs `pnpm store prune`. This removes packages from the store that are no longer referenced by any lockfile on the machine. Without it, the store grows without bound. In CI this is less critical (runners are typically ephemeral) but matters for persistent shared caches.

### Phase 5 — Deploy and publish

**16. For services (not libraries): use pnpm deploy.**
In your CI deploy job, after building:
```bash
pnpm --filter my-api deploy --prod /workspace/deploy/my-api
```
Then in your Dockerfile or deploy script, copy `/workspace/deploy/my-api` as the artifact. No monorepo tooling needed inside the container.

**17. For libraries: publish from the workspace.**
```bash
pnpm --filter my-lib publish --access public --no-git-checks
```
pnpm rewrites `workspace:` and `catalog:` specifiers in the published `package.json` to real semver ranges. Verify by running `pnpm pack` first and inspecting the tarball's `package.json` with `tar -tzf *.tgz` and then extracting the inner `package.json`.

**18. Write your architectural rationale.**
This is not optional. At minimum, document in your repo's root README or an `ADR` (Architecture Decision Record):
- Which `node-linker` you chose and why
- Which packages are in `onlyBuiltDependencies` and why
- Your CI cache key strategy
- Whether you use `pnpm deploy` or bundle for deploys

Teams that skip this step find themselves relitigating the decisions six months later when a new engineer notices the config and wonders if it's intentional.

---

## Produce the artifact

Below is a complete reference checklist and skeleton for a real migration. Fill in the blanks as you work through the phases above.

### Migration checklist

```markdown
## pnpm Migration — [Project Name]

### Phase 1: Import
- [ ] pnpm installed and version confirmed
- [ ] `pnpm import` run; pnpm-lock.yaml generated
- [ ] Old lockfile deleted
- [ ] All node_modules deleted
- [ ] `pnpm install` completes (errors collected below)

### Phase 2: Phantom dependencies
Packages with `Cannot find module` errors:
| File / Package | Missing module | Fix applied |
|---|---|---|
| packages/api/src/utils.ts | lodash | pnpm --filter api add lodash |
| apps/web/next.config.js  | @babel/core | pnpm --filter web add -D @babel/core |
<!-- fill in your own rows -->

- [ ] `pnpm run build` passes
- [ ] `pnpm test` passes

### Phase 3: Configuration
- [ ] node-linker decision: [isolated / hoisted] — rationale: ___
- [ ] public-hoist-pattern additions: ___
- [ ] onlyBuiltDependencies list: ___
- [ ] Peer dependency warnings resolved or documented

### Phase 4: CI caching
- [ ] pnpm/action-setup (or equivalent) in CI config
- [ ] Cache configured with pnpm-lock.yaml hash as key
- [ ] Second CI run confirms cache hit
- [ ] `pnpm store prune` scheduled (weekly cron or equivalent)

### Phase 5: Deploy / publish
- [ ] `pnpm deploy` wired into deploy job (for services)
  - Deploy target path: ___
  - Docker COPY instruction updated
- [ ] `pnpm pack` tested and published package.json reviewed (for libraries)
  - workspace: specifiers rewritten correctly: [ ] yes

### Architectural rationale
node-linker choice: ___
Reason: ___

CI cache strategy: ___
Reason: ___

Deploy method: ___
Reason: ___
```

### Skeleton .npmrc for a production monorepo

```ini
# .npmrc — production monorepo baseline
# Node linker: isolated (default) enforces strict dependency declarations.
# Switch to hoisted only if specific tooling (e.g. Metro, certain Electron tools)
# cannot handle symlinks after targeted hoisting patterns fail.
node-linker=isolated

# Hoist tooling that plugins discover via require() at the root level.
# Extend only as needed — each entry weakens isolation slightly.
public-hoist-pattern[]=*eslint*
public-hoist-pattern[]=*prettier*
public-hoist-pattern[]=*stylelint*

# Allow lifecycle scripts only for packages that genuinely need native compilation.
# Check pnpm docs for the current configuration key name.
onlyBuiltDependencies[]=esbuild
onlyBuiltDependencies[]=@swc/core
onlyBuiltDependencies[]=sqlite3

# Store location — useful to override in CI to a predictable path.
# store-dir=~/.pnpm-store

# Peer dependency behavior — 'warn' is a reasonable production default;
# 'error' is stricter and surfaces issues at install time.
strict-peer-dependencies=false

# Deduplicate peer dependencies when possible.
auto-install-peers=true
```

### Skeleton GitHub Actions CI job

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Install pnpm. Pin the version in production — check pnpm.io for current stable.
      - uses: pnpm/action-setup@v4
        with:
          version: latest

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'   # handles store caching automatically

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Build
        run: pnpm run build

      - name: Test
        run: pnpm test

  deploy:
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with:
          version: latest

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Build
        run: pnpm run build

      - name: Produce deploy artifact
        run: pnpm --filter my-api deploy --prod ./deploy/my-api

      - name: Build Docker image
        run: docker build -f Dockerfile.api -t my-api:${{ github.sha }} ./deploy/my-api
```

### Skeleton Dockerfile for a pnpm deploy artifact

```dockerfile
# Dockerfile.api
# The deploy directory is already a self-contained package.
# No pnpm, no monorepo — just Node and the closure.
FROM node:20-alpine

WORKDIR /app

# Copy the pruned artifact produced by `pnpm deploy`
COPY . .

# node_modules is already inside the deploy artifact; no install step needed.
ENV NODE_ENV=production

CMD ["node", "dist/index.js"]
```

---

## Pitfalls

### "I ran pnpm import but versions changed anyway"

**Cause:** `pnpm import` does a best-effort translation. Some registry metadata differences or lockfile format gaps mean a handful of packages may resolve differently.

**Fix:** After import and install, run `pnpm list --depth Infinity > after.txt`, then compare against the equivalent output from the old manager. Investigate any version that changed. If the change is a patch-level bump and your tests pass, it is almost certainly fine. If it is a major or minor bump, pin explicitly in your `package.json`.

### "MODULE_NOT_FOUND for a package I definitely installed"

**Cause:** Almost always a phantom dependency — you are importing a package that a transitive dep installed, but you never declared it yourself.

**Fix:** Trace the import back to the source file. Find which `package.json` owns that file. Run `pnpm --filter <that-package> add <missing>`. Do not add it to the root just to make the error go away; add it where it is actually used.

### "My Storybook / Metro / some build tool breaks with weird resolution errors"

**Cause:** Some tools walk `node_modules` directly, assume a flat layout, or use their own resolution logic that does not follow symlinks correctly. This is a known ecosystem compatibility gap.

**Fix — try in order:**
1. Add targeted `public-hoist-pattern` entries for the offending packages.
2. Check the tool's own documentation for pnpm compatibility notes.
3. As a last resort, switch `node-linker=hoisted` for just that workspace: you can set `node-linker` in a workspace-specific `.npmrc` file.

### "pnpm install in CI is still slow even with caching"

**Cause:** Cache miss. The most common reason is that the cache key does not match. Common culprits: the store path changed between runs, `pnpm-lock.yaml` has an OS-specific line ending difference, or the `hashFiles` glob is too narrow and misses a nested lockfile.

**Fix:** Log the store path with `pnpm store path` in CI and verify it matches what the cache action is saving. Make the hashFiles glob broad: `**/pnpm-lock.yaml`. Ensure the cache action `restore-keys` includes a fallback prefix so partial hits are still valuable.

### "pnpm deploy is missing some files"

**Cause:** Files that should be in the deploy artifact are not listed in the package's `files` field in `package.json`, or they are gitignored and not produced by the build step before `pnpm deploy` runs.

**Fix:** Always run your build step before `pnpm deploy`. Verify the `files` field in `package.json` includes your `dist/` or `build/` directory. You can inspect what would be included with `pnpm pack --dry-run`.

### "workspace: specifiers are still in the published package.json"

**Cause:** Publishing happened without going through `pnpm publish` — for example, calling `npm publish` directly or using a CI plugin that runs its own publish logic.

**Fix:** Always publish workspace packages through `pnpm publish` or `pnpm -r publish`. The specifier rewriting is a pnpm-specific step that other tools do not perform. If you must use another tool (e.g., Changesets), verify that it has explicit pnpm workspace support and follow its pnpm-specific instructions.

### "Peer dependency warnings are overwhelming; I don't know what's real"

**Cause:** pnpm surfaces peer dependency mismatches more aggressively than npm. In a large project inherited from npm, there can be dozens of warnings, most of them harmless legacy mismatches.

**Fix:** Triage by severity. Mismatches on major versions of things your own code directly uses (React, TypeScript) are worth investigating. Mismatches deep in the transitive tree for minor/patch versions of tooling you don't control are usually safe to suppress with `peerDependencyRules`. Document which suppressions you added and why — otherwise they accumulate silently.

### "I'm not sure whether to use pnpm deploy or Docker multi-stage builds"

**Cause:** Both patterns work; the choice depends on your build setup.

**Guidance:**
- `pnpm deploy` is ideal when your build output is Node.js-native (the deploy directory is the thing you run). It handles the dependency closure for you with no extra configuration.
- Docker multi-stage builds are better when your service bundles everything (Webpack/esbuild/Rollup) so `node_modules` in the final image is empty or minimal — in that case, `pnpm deploy` adds ceremony without benefit.
- Do not use both. Pick one and document it.

---

## Terms used

**Content-addressable store** — The shared directory (typically `~/.pnpm-store`) where pnpm stores one physical copy of each unique file version, identified by its content hash. All projects hard-link into this store rather than storing their own copies. Introduced in L3.

**Hard link** — A filesystem-level pointer to the same inode. Multiple hard links to the same file share storage; changing one is seen by all. The mechanism by which pnpm achieves disk efficiency. Introduced in L3.

**Symlinked node_modules** — pnpm's layout: top-level `node_modules` contains only declared direct dependencies (as symlinks into `.pnpm/`); transitive dependencies live in the virtual store. Introduced in L4.

**Phantom dependency** — A package that your code imports but your `package.json` never declares. Worked silently under flat layouts; breaks under pnpm's isolated layout. Introduced in L4.

**pnpm-lock.yaml** — pnpm's lockfile. The exact resolved graph of every package version, integrity hash, and peer configuration. Introduced in L5.

**node-linker** — Configuration key controlling how pnpm lays out `node_modules`. Values: `isolated` (default, symlinked), `hoisted` (flat like npm), `pnp` (Plug'n'Play). New in this lesson.

**`public-hoist-pattern`** — `.npmrc` key accepting glob patterns. Matching packages are hoisted to the root `node_modules` even in isolated mode. New in this lesson.

**`onlyBuiltDependencies`** — `.npmrc` key listing packages that are explicitly allowed to run lifecycle scripts (`postinstall`, etc.) during install. pnpm's security gate for build scripts. Introduced in L6; extended here.

**`pnpm import`** — CLI command that reads an existing `package-lock.json` or `yarn.lock` and produces a `pnpm-lock.yaml` without re-resolving the registry. New in this lesson.

**`pnpm deploy`** — CLI command that produces a self-contained, pruned directory containing a workspace package's source and its runtime dependency closure — ready to drop into a Docker image or deploy target. New in this lesson.

**CI store cache** — Saving the pnpm content-addressable store between CI runs so that `pnpm install` becomes a fast linking operation when the lockfile hasn't changed. New in this lesson.

**`--frozen-lockfile`** — Install flag that fails if the lockfile would need to be updated (the lockfile and `package.json` are out of sync). Essential in CI to catch accidental divergence. Introduced in L5; reinforced here.

**`workspace:` specifier** — A dependency version string like `workspace:*` or `workspace:^` that references a sibling package in the monorepo by name. Rewritten to a real semver range on publish. Introduced in L7.

**`catalog:` specifier** — A dependency version string that defers resolution to a shared catalog entry in `pnpm-workspace.yaml`. Rewritten to the resolved version on publish. Introduced in L9.

**Architecture Decision Record (ADR)** — A short document recording a significant architectural choice, its context, and the reasoning. Recommended practice for documenting `node-linker` choices and CI strategy so future engineers understand intent.

**`pnpm store prune`** — Command that removes from the content-addressable store any file versions no longer referenced by any lockfile on the machine. Prevents unbounded store growth. Introduced in L3; used operationally here.

---

## Going deeper

You have now covered the full pnpm curriculum from your first install through migration and production architecture. The natural next explorations are:

**Official pnpm documentation** — pnpm.io is the definitive and current reference. The configuration reference covers every `.npmrc` key with accurate defaults for the current major version. Always check there before assuming behavior based on what you learned here, since configuration key names and defaults have changed across major releases.

**Changesets** — The most popular tool for versioning and changelog generation in a pnpm workspace. It integrates with `pnpm publish` and handles the complexities of releasing inter-dependent packages. Study it after you are comfortable with the workspace primitives from L7–L9.

**Turborepo and Nx** — Task orchestration tools that layer on top of pnpm workspaces. They add remote caching (cloud-stored build artifact caches beyond the pnpm store), smarter task scheduling, and dependency graph visualization. The filtering and ordered execution from L8 becomes more powerful with one of these sitting above it.

**Module federation** — For frontend monorepos, Webpack/Vite module federation lets separately deployed frontend applications share code at runtime rather than at build time. Understanding how this interacts with pnpm's strict isolation (particularly around singleton packages like React) is the advanced frontend topic that follows naturally from this lesson.

**Security scanning in CI** — With a honest dependency graph (no phantoms), your lockfile accurately represents your attack surface. Tools like `pnpm audit`, Snyk, and Socket.dev work better against a pnpm lockfile than a flat npm tree because the graph is more precisely defined. Consider adding `pnpm audit --audit-level=high` as a CI gate.

You have now built the mental model and operational muscle memory to take any project onto pnpm and keep it healthy. The discipline — declare what you use, cache what is stable, prune what you don't need, document what you decided — applies well beyond pnpm itself.
