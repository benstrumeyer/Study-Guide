# The Lockfile and Reproducible Installs
> **The contract**: `pnpm-lock.yaml` is the binding agreement between your declared version ranges and the exact graph that every machine must install.

**Tier:** Intermediate  ·  **Lesson handle:** Configure CI to run `pnpm install --frozen-lockfile`, then deliberately bump a dependency and read the resulting `pnpm-lock.yaml` diff to explain exactly what changed and why.

---

## Intuition

Imagine you are a chef who writes a recipe. The recipe says "one medium onion, a handful of thyme, a splash of white wine." That is your `package.json` — expressive, readable, intentionally flexible. Different cooks reading different days might grab onions of slightly different weights or thyme from different batches.

Now imagine you want to serve the exact same dish at every table, every night, for a year. You need a second document: not the recipe, but the *mise en place sheet* written by the first cook who nailed it. It says precisely which farm supplied the onions on this batch, exactly how many grams of thyme, exactly which bottle opened, and its lot number. If you follow the mise en place sheet exactly, you get the dish. Every time. Without tasting and adjusting.

`pnpm-lock.yaml` is your mise en place sheet.

Your `package.json` says `"react": "^18.0.0"` — meaning "any patch or minor release at or above 18.0.0." That range covers dozens of published versions. On Monday when you first install, React 18.2.0 might be the latest. On Tuesday your colleague clones the repo. By then React 18.3.0 might be out. Without a lockfile, they get something different. Without `--frozen-lockfile`, CI might quietly drift too.

The lockfile closes that gap. It records the *exact resolved version* for every package in the entire graph — not just what you declared, but what your dependencies declared, and what their dependencies declared, all the way down. It also records a cryptographic hash of every tarball so the content on disk can be verified against what was resolved at lock time.

Once you commit the lockfile, everyone — your laptop, your colleague's laptop, GitHub Actions, AWS CodeBuild — installs the identical graph. The recipe can still say "medium onion." The lockfile guarantees the onion.

---

## What's actually happening

### Resolution vs. installation

When you run `pnpm install` for the first time (or when no lockfile exists), pnpm does two distinct phases:

1. **Resolution** — pnpm reads your `package.json` manifests, fetches metadata from the registry for every package (and every package those packages depend on), and picks the single best version satisfying all the ranges simultaneously. The result is a complete, flattened version map: every package at a single pinned version.

2. **Installation** — pnpm fetches the tarballs that match the resolved versions, verifies their integrity, stores them in the content-addressable store, and builds the symlinked `node_modules` tree described in L04.

`pnpm-lock.yaml` is written at the end of the resolution phase. It is the full output of step 1, serialized to disk so that step 1 never needs to run again — unless you ask for it.

### What the lockfile records

Open any `pnpm-lock.yaml` and you will find several major sections:

**`lockfileVersion`** — A format version number pnpm uses to detect when the file was written by an incompatible version of pnpm. If the version is wrong, pnpm will refuse to use the file rather than silently misread it.

**`settings`** — Resolution-affecting configuration baked into the lockfile at the moment it was created. This currently includes `autoInstallPeers` and `excludeLinksFromLockfile`. If these settings change, pnpm knows the lockfile may no longer reflect what the current configuration would resolve.

**`importers`** — One entry per package in your workspace (just one entry for a single-package repo). Each importer lists the *specifiers* from `package.json` (the ranges like `^18.0.0`) alongside the *resolved versions* that were pinned. This is the bridge between intent and reality.

**`packages`** — The heart of the file. Every unique `package@version` in the entire resolved graph gets an entry. For each one you see:

- `resolution` — the exact registry URL and, critically, the `integrity` field: a `sha512` hash of the tarball. This is what lets pnpm verify the file you download is exactly the file that was resolved at lock time.
- `dependencies` and `optionalDependencies` — the pinned versions of *this package's* own dependencies, resolving its ranges into exact versions. This is why the lockfile encodes the whole graph rather than just top-level pins.
- `engines` if declared, `os`, `cpu`, `libc` — anything that affects whether the package is installable on a given platform.
- `dev: true` — marks packages that only appear in the dev dependency tree, useful for production pruning.
- `hasBin: true` — signals that the package registers an executable.

Here is a representative excerpt (field names are real; values are illustrative — verify exact format against current pnpm docs):

```yaml
lockfileVersion: '9.0'

settings:
  autoInstallPeers: true
  excludeLinksFromLockfile: false

importers:
  .:
    dependencies:
      express:
        specifier: ^4.18.0
        version: 4.18.2
    devDependencies:
      typescript:
        specifier: ^5.0.0
        version: 5.4.5

packages:

  express@4.18.2:
    resolution:
      integrity: sha512-<hash-omitted>
    engines: {node: '>= 0.10.0'}
    dependencies:
      accepts: 1.3.8
      body-parser: 1.20.2
      # ... many more ...
    hasBin: true

  accepts@1.3.8:
    resolution:
      integrity: sha512-<hash-omitted>
    engines: {node: '>= 0.6'}
    dependencies:
      mime-types: 2.1.35
      negotiator: 0.6.3
```

Notice: `accepts` is a transitive dependency of `express` — you did not declare it in your `package.json`, but it has its own entry in the lockfile because the lockfile encodes the *entire* resolved graph. This is what makes reproducibility complete rather than shallow.

### `--frozen-lockfile`: the CI guarantee

When you run `pnpm install --frozen-lockfile`, pnpm skips the resolution phase entirely. It reads the lockfile as gospel and installs exactly what it says. If the lockfile is absent, or if `package.json` has changes that would require a different resolution, pnpm exits with a non-zero error rather than silently updating the lockfile.

This flag converts `pnpm install` from "give me a good install, possibly updating the lockfile" into "reproduce the exact graph on record or fail loudly." It is the difference between a build system that drifts and one that has a hard guarantee.

The practical effect: if a developer forgets to commit an updated lockfile after bumping a dependency in `package.json`, CI fails immediately and visibly. The problem surfaces in the PR, not three weeks later when someone bisects a production regression.

`--frozen-lockfile` is the correct mode for any environment that is not actively developing the dependency graph: CI, staging builds, Docker images, deploy pipelines.

### Integrity verification and the store

When pnpm fetches a package into the content-addressable store, it verifies the downloaded tarball's `sha512` against the `integrity` field in the lockfile. If they do not match — perhaps because the registry served a different file, or the file was tampered with in transit — pnpm refuses to install and reports the mismatch.

Once a file is in the store, pnpm does not re-download it on subsequent installs. It hard-links the file directly into `node_modules` from the store (as you learned in L03). But the integrity guarantee still applies: the store entry was validated when it was first written. If you ever see pnpm re-validating a store entry you expected to be cached, it has detected a discrepancy and is being appropriately paranoid.

This two-layer guarantee — lockfile records the expected hash, install verifies against it — means that a `pnpm install --frozen-lockfile` in CI is not just *reproducing* the same version numbers but *proving* you have the same bytes.

### How `pnpm install` updates the lockfile

When you run `pnpm install` without `--frozen-lockfile` (normal developer workflow), pnpm re-runs the resolution phase whenever it detects that the lockfile may be stale. Specifically, it re-resolves if:

- `package.json` has added, removed, or changed a dependency specifier.
- The lockfile is missing.
- The lockfile's `lockfileVersion` or `settings` do not match the current pnpm configuration.

Re-resolution does not necessarily change everything. pnpm will try to keep existing pins intact and only update the parts of the graph that the change requires. If you bump `express` from `^4.18.0` to `^4.19.0`, pnpm re-resolves the `express` subtree. Packages that `express` shares with other packages at versions that still satisfy their ranges are left alone.

```mermaid
flowchart TD
    A["pnpm install runs"] --> B{"--frozen-lockfile<br/>flag set?"}
    B -->|Yes| C{"Lockfile matches<br/>package.json?"}
    C -->|Yes| D["Install exactly<br/>what the lockfile says"]
    C -->|No| E["Fail immediately<br/>no re-resolution"]
    B -->|No| F{"package.json changed<br/>or lockfile missing?"}
    F -->|Yes| G["Re-resolve affected<br/>subtree, rewrite lockfile"]
    F -->|No| D
```
*The same command, `pnpm install`, takes a very different path depending on the flag and whether the lockfile is still valid.*

This conservative re-resolution is important to understand when reading lockfile diffs: a seemingly small change to `package.json` can cascade into many lockfile changes if shared transitive dependencies get pulled to new versions.

---

## The workflow (copy this)

### Part A: Configure CI with `--frozen-lockfile`

**Step 1.** Locate or create your CI workflow file. For GitHub Actions it is usually `.github/workflows/ci.yml`.

**Step 2.** Ensure pnpm is set up before the install step. The canonical pattern uses the official `pnpm/action-setup` action followed by the Node.js setup action (which can configure a pnpm cache automatically). Check the current README for both actions for exact versions — do not hardcode versions from this lesson.

```yaml
# .github/workflows/ci.yml  (structure — verify action versions in current docs)
name: CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4          # installs pnpm
        with:
          version: latest                    # or pin to a specific pnpm version

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'                      # caches the pnpm store between runs

      - run: pnpm install --frozen-lockfile  # the critical line

      - run: pnpm test
      - run: pnpm run build
```

**Step 3.** Commit this workflow. Push a branch. Verify CI passes.

**Step 4.** As a sanity test: manually edit `package.json` to add a new package, do NOT run `pnpm install`, push the branch. CI should fail with an error indicating the lockfile is out of date. Confirm it does, then revert.

### Part B: Bump a dependency and read the diff

**Step 5.** Choose a package to bump. For a clean experiment, pick a direct dependency with a few transitive deps — something like `axios`, `zod`, or `express`. Note its current pinned version in `pnpm-lock.yaml` before you start.

**Step 6.** Update the version range in `package.json`. For example, change `"express": "^4.18.0"` to `"express": "^4.19.0"` (or whatever the next minor is — use an actual published version).

**Step 7.** Run `pnpm install`. pnpm resolves the new range and rewrites the lockfile.

**Step 8.** Run:
```bash
git diff pnpm-lock.yaml
```

**Step 9.** Read the diff carefully. You are looking for:
- The changed entry in `importers` — the `version:` line under your package should now point to the new pinned version.
- The old `packages` entry for the previous version, which is now removed.
- The new `packages` entry for the new version, with a different `integrity` hash.
- Any changed transitive dependency entries — if the new version of express brought in a newer version of `body-parser`, for example, you will see the old `body-parser` entry disappear and a new one appear.
- Any *unchanged* transitive entries — packages shared with other parts of the tree that stayed at the same version.

**Step 10.** Write a one-paragraph explanation of the diff in plain English before committing it, as if you were writing a PR description. This is the code review skill the lesson is building toward.

---

## Produce the artifact

Here is a template for the PR description you should be able to write after reading any lockfile diff. Fill in the bracketed sections from your actual diff output.

---

**PR description template — lockfile change explanation**

> **Dependency bump:** `[package-name]` from `[old-version]` to `[new-version]`
>
> **Why the lockfile changed:**
> The `importers` section now pins `[package-name]` at `[new-version]`. The old `packages/[package-name]@[old-version]` entry is removed and replaced with `packages/[package-name]@[new-version]`, which carries a different `integrity` hash because the tarball content changed.
>
> **Transitive ripple:**
> `[list any transitively updated packages and their old→new versions]`. These changed because `[package-name]@[new-version]` declares tighter/looser ranges on its own deps than the old version did. Packages not listed here were shared with other parts of the tree and remain at their previous pinned versions.
>
> **Verification:**
> Ran `pnpm install --frozen-lockfile` locally after the bump confirmed clean. CI will re-verify integrity hashes against the registry.

---

Below is a concrete diff excerpt with annotations so you know what you are looking at (values are illustrative — your actual diff will vary):

```diff
 importers:
   .:
     dependencies:
       express:
         specifier: ^4.18.0
-        version: 4.18.2
+        version: 4.19.2
```
*The importer's pinned version moved. This is the top-level signal.*

```diff
-  express@4.18.2:
-    resolution:
-      integrity: sha512-<old-hash>
-    dependencies:
-      body-parser: 1.20.2
-      ...
+  express@4.19.2:
+    resolution:
+      integrity: sha512-<new-hash>
+    dependencies:
+      body-parser: 1.20.3
+      ...
```
*The old package entry is deleted and the new one appears. Note the integrity hash changed — a different tarball. Note that `body-parser` also ticked up one patch.*

```diff
-  body-parser@1.20.2:
-    resolution:
-      integrity: sha512-<old-hash>
+  body-parser@1.20.3:
+    resolution:
+      integrity: sha512-<new-hash>
```
*A transitive change. You did not declare `body-parser` in your `package.json`, but the lockfile records it fully, so the diff shows it.*

When you see a diff like this in code review, you are not looking at a mess — you are looking at a precise and auditable record of exactly what changed in the resolved graph. That is the lockfile doing its job.

---

## Pitfalls

### 1. Not committing the lockfile

**Mistake:** Adding `pnpm-lock.yaml` to `.gitignore` or simply forgetting to stage it.

**Consequence:** Every clone and every CI run re-resolves from scratch. Installs drift silently over time as registry versions change. You lose all reproducibility guarantees.

**Fix:** Commit `pnpm-lock.yaml`. It belongs in source control. Always. The only exception is a package you are *publishing to npm* (a library), where you typically omit the lockfile so consumers resolve against their own graph — but that is a nuanced and separate topic addressed in L10.

---

### 2. Using `--frozen-lockfile` during development, `pnpm install` in CI, or vice versa

**Mistake:** Running `pnpm install` (without `--frozen-lockfile`) in CI, or running `--frozen-lockfile` locally and being confused when it fails after you edit `package.json`.

**Consequence:** CI drifts (wrong mode for CI) or you can never add a dependency without a confusing error (wrong mode for development).

**Fix:** The rule is simple. In CI: always `--frozen-lockfile`. Locally when developing: plain `pnpm install` (or `pnpm add`). These are different modes for different purposes.

---

### 3. Ignoring lockfile conflicts during merges

**Mistake:** When two branches both modify `package.json` and the lockfile, a merge conflict appears in `pnpm-lock.yaml`. A developer accepts one side's lockfile wholesale or uses a generic merge strategy.

**Consequence:** The lockfile may no longer reflect either branch's resolved graph. You have a lockfile that was never generated by pnpm itself.

**Fix:** Do not hand-resolve lockfile conflicts. Instead, after resolving conflicts in `package.json`, delete `pnpm-lock.yaml` and run `pnpm install` to regenerate a fresh, correct lockfile. Commit the result. Some teams configure a merge driver for lockfile conflicts — check current pnpm docs for guidance on that approach.

---

### 4. Treating a lockfile bump as trivial without reading the transitive changes

**Mistake:** Seeing a PR that says "bump axios to latest" and approving without looking at what else changed in the lockfile.

**Consequence:** A transitive dependency silently upgraded to a version with a breaking change or a known vulnerability. The nominal change looks safe; the actual change was not.

**Fix:** Make it a code review habit to scroll through the full lockfile diff when a package is bumped. Pay particular attention to transitive packages you did not expect to move. If you see unexpected changes — especially major version bumps in transitive packages — ask why before approving. The lockfile diff is the complete truth about what will be installed.

---

### 5. Running `pnpm install` in a CI step that is supposed to be read-only

**Mistake:** A test or lint CI job runs `pnpm install` and the lockfile happens to be slightly stale. pnpm updates it silently. The job succeeds, but now CI installed something different from what the lockfile said.

**Consequence:** Your "green" CI run was not reproducible. If the newly resolved version has a bug, you may not find out until another run also hits it.

**Fix:** `--frozen-lockfile` everywhere in CI. If it fails, the fix is: update the lockfile locally, commit it, push. Do not loosen CI to hide the symptom.

---

### 6. Confusing `pnpm install --frozen-lockfile` with `pnpm ci`

**Mistake:** Looking for a `pnpm ci` command analogous to `npm ci` and assuming it does not exist.

**Clarification:** `pnpm install --frozen-lockfile` is pnpm's equivalent of `npm ci`. There is no separate `pnpm ci` subcommand (verify this against current pnpm docs, as the CLI evolves). `--frozen-lockfile` is the flag that locks the behavior. Some pnpm versions also support a `CI=true` environment variable that enables frozen mode automatically — check current docs rather than relying on this behavior.

---

### 7. Not understanding what `lockfileVersion` means when it changes

**Mistake:** Seeing a diff where only `lockfileVersion` changed and assuming it is trivial.

**Consequence:** If a team member on a different pnpm major version regenerates the lockfile, the format may be incompatible. Older pnpm versions that cannot parse the new format will error. The team must align on the same pnpm major version.

**Fix:** Pin the pnpm version used across your team. The `engines.pnpm` field in `package.json`, or a `packageManager` field (which pnpm respects), lets you declare the expected pnpm version. `pnpm/action-setup` in CI should pin to the same version.

---

## Terms used

**lockfile (`pnpm-lock.yaml`)** — The file pnpm writes after resolving a full dependency graph. Records pinned versions, integrity hashes, and the full transitive graph. Committing it guarantees reproducible installs.

**resolution phase** — The step during `pnpm install` where version ranges are evaluated against registry metadata and exact versions are selected for every package in the graph.

**installation phase** — The step after resolution where tarballs are fetched (or hard-linked from the store), integrity-verified, and placed into `node_modules`.

**`--frozen-lockfile`** — A flag that skips re-resolution entirely and installs exactly what the lockfile says. Errors if the lockfile is absent or stale. The correct mode for CI.

**integrity hash** — A `sha512` cryptographic hash of a package tarball. Stored in the lockfile; verified at install time. Proves that the bytes you install are the bytes that were resolved.

**importers** — The section of `pnpm-lock.yaml` that maps each workspace package's declared specifiers to their pinned resolved versions.

**packages** — The section of `pnpm-lock.yaml` listing every resolved package in the graph with its resolution URL, integrity hash, and own pinned dependencies.

**lockfileVersion** — A format version number in `pnpm-lock.yaml` that pnpm uses to detect incompatible lockfile formats produced by different pnpm major versions.

**transitive dependency** — A package that is not declared in your `package.json` but is required by something that is, or by something that something requires. The lockfile records these fully.

**reproducible install** — An install where, given the same lockfile and the same store, every machine produces an identical `node_modules` with identical bytes. `--frozen-lockfile` is the mechanism that enforces this.

**content-addressable store** — The shared, disk-efficient cache described in L03. When `--frozen-lockfile` is used, pnpm pulls from the store (or fetches and verifies against registry) and hard-links into `node_modules`.

**specifier** — The version range string as written in `package.json` (e.g. `^4.18.0`). Distinguished from the resolved version (e.g. `4.18.2`) that the lockfile records.

---

## Going deeper

**Read the pnpm lockfile format documentation** to understand every field — the format is intentionally human-readable and well-documented. When a field is unfamiliar in a diff, look it up rather than guessing.

**Explore `pnpm fetch`** — a command that downloads all packages into the store from a lockfile *without* writing `node_modules`. Useful for pre-populating a Docker build cache layer before copying application code, so that dependency installation can be cached separately from source changes.

**Learn about `pnpm dedupe`** — introduced in recent pnpm versions, this command re-runs resolution with a goal of deduplicating transitive packages that could be satisfied at a single shared version. Running it after many incremental bumps can clean up unnecessary version proliferation in the lockfile.

**Understand `pnpm update --interactive`** — the interactive update workflow lets you view outdated packages and select which to bump, making it easy to do intentional, auditable updates rather than large-batch upgrades.

**Workspace lockfiles** — In a monorepo, a single `pnpm-lock.yaml` at the root covers all workspace packages. The `importers` section grows one entry per workspace member. L07 covers this in full; understanding what you learned here about importers will make the workspace lockfile immediately legible.

**Bridge to L06:** You have now seen that pnpm's strictness around reproducibility extends to peer dependencies — a class of packages that the lockfile records differently because they are declared by packages as "required to exist in the consumer's tree" rather than installed directly. L06 shows you how pnpm surfaces peer dependency mismatches more explicitly than other managers, how to read and fix them, and how configuration tuning changes what the resolution phase does before it writes the lockfile you just learned to read.
