# pnpm — Fast, Disk-Efficient Package Manager: Dictionary

> Exhaustive alphabetical glossary of pnpm terms of art. Entries are written for clarity; where version-specific behavior may have changed, verify against the current [pnpm docs](https://pnpm.io/motivation).

---

## A

**auto-install-peers**
A configuration setting (`auto-install-peers=true` in `.npmrc`) that tells pnpm to automatically add missing peer dependencies to the installation, rather than warning about them. When enabled, pnpm resolves and installs peers silently; when disabled (the default in stricter configs), it warns and you must declare the peer yourself.

**auto-install-peers (workspace behavior)**
In a monorepo, auto-installed peers are typically added at the workspace root so they are available across members, rather than duplicated per package. This keeps the lockfile predictable and avoids version conflicts between workspace members.

---

## B

**build script approval**
pnpm's opt-in security mechanism that requires explicit allowlisting of packages permitted to run lifecycle scripts (install, preinstall, postinstall, etc.) during `pnpm install`. Packages not on the allowlist have their build scripts silently skipped. This prevents supply-chain attacks from malicious `postinstall` hooks. Configured via `pnpm.onlyBuiltDependencies` or `pnpm.onlyBuiltDependenciesFile` in `package.json`, or `onlyBuiltDependencies` in `.npmrc`.

---

## C

**catalog**
A named set of package version constraints defined in `pnpm-workspace.yaml` under the `catalog:` (or `catalogs:`) key, allowing multiple workspace members to reference the same version specification by name rather than repeating it. Think of it as a shared "approved versions" list. Example: `catalog: { react: "^18.3.0" }`.

**catalog protocol**
The dependency specifier syntax `catalog:<name>` (or just `catalog:` for the default catalog) used in a workspace member's `package.json` to reference a version from the workspace catalog. At install time pnpm resolves it to the pinned version in the catalog. Example: `"react": "catalog:"`.

**content-addressable store**
pnpm's central on-disk cache where every package file is stored exactly once, keyed by the hash of its content rather than by package name or version. Two different packages that happen to ship the same file share a single copy on disk. This is the core mechanism behind pnpm's disk efficiency.

**Corepack**
A Node.js built-in tool (shipped with Node.js since v16) that manages package manager binaries — npm, yarn, and pnpm — based on the `packageManager` field in `package.json`. Using Corepack means you don't install pnpm globally yourself; Corepack downloads and pins the exact version declared in your project, ensuring everyone on a team uses the same pnpm release.

---

## D

**dependencies**
The `dependencies` field in `package.json` listing packages required at runtime in production. pnpm installs these for both development and production builds unless `--prod` is specified, which excludes `devDependencies`.

**devDependencies**
Packages listed under `devDependencies` in `package.json` that are only needed during development, testing, or building — not at runtime. pnpm skips them when you run `pnpm install --prod`. Examples: test frameworks, bundlers, TypeScript.

**.pnpm directory**
The hidden directory inside `node_modules/.pnpm/` that forms pnpm's **virtual store**. It contains the actual installed package files (via hard links or reflinks to the content-addressable store), organized in a flat layout keyed by `<package>@<version>/node_modules/<package>`. Packages in `node_modules` at the project root are only symlinks into this directory.

---

## F

**--filter**
A CLI flag used with recursive or workspace-aware pnpm commands to target a subset of workspace members. Supports package name globs (`--filter "ui-*"`), directory patterns (`--filter "./packages/*"`), git-based changed sets (`--filter "[origin/main]"`), and dependency graph traversal (`--filter "...pkg"` means pkg and all packages that depend on it). See also: *filtering*, *recursive command*.

**filtering**
The general capability of scoping pnpm workspace commands to a subset of packages using `--filter`. Filtering lets you run scripts, install, or publish only for the packages relevant to your current work, rather than the entire monorepo. Powered by pnpm's internal dependency graph of workspace members.

**frozen lockfile**
A mode (`--frozen-lockfile` flag, or `CI=true` environment automatically enabling it in some versions) where pnpm refuses to update `pnpm-lock.yaml` and fails if the lockfile is out of sync with `package.json`. Used in CI pipelines to guarantee that installs are exactly reproducible and no one accidentally lands a lockfile drift.

---

## G

**ghost dependency**
See *phantom dependency*.

---

## H

**hard link**
A filesystem-level mechanism where two directory entries point to the same inode (the same underlying data on disk). pnpm uses hard links to wire files from the content-addressable store into each project's virtual store without copying data. On most operating systems, hard links work only within the same filesystem/volume, which is why the pnpm store must reside on the same drive as the project.

**hoist pattern**
A configuration value (`hoist-pattern` in `.npmrc`) that controls which packages are hoisted to the root `node_modules` when hoisting is enabled. Accepts glob patterns. Example: `hoist-pattern[]=*eslint*` hoists all eslint-related packages. Narrowing the hoist pattern limits phantom dependency exposure while still making certain tools discoverable at the root.

**hoisted mode**
A `node-linker=hoisted` configuration where pnpm installs packages into a flat `node_modules` structure similar to npm/yarn classic — all dependencies end up at the project root rather than nested by package. This mode sacrifices pnpm's strict isolation guarantees but maximizes compatibility with tools that scan `node_modules` directly. See also: *isolated mode*, *shamefully-hoist*.

---

## I

**ignored build scripts**
Packages whose lifecycle scripts (install, postinstall, etc.) are blocked from running, either because `build script approval` is active and the package is not allowlisted, or because `ignoredBuiltDependencies` lists them explicitly in `.npmrc` or `package.json`. pnpm installs the package files but does not execute its scripts.

**integrity hash**
A cryptographic checksum (typically SHA-512, encoded as a Subresource Integrity string like `sha512-abc...`) stored in `pnpm-lock.yaml` for each downloaded package tarball. On install, pnpm recomputes the hash and rejects the tarball if it doesn't match, preventing tampered or corrupted packages from being installed silently.

**isolated mode**
The default `node-linker=isolated` configuration where each package only has access to its explicitly declared dependencies. pnpm achieves this by placing only symlinks for direct dependencies inside each package's `node_modules`, and keeping all actual files in the `.pnpm` virtual store. Packages cannot accidentally reach transitive dependencies they didn't declare.

---

## L

**lifecycle scripts**
Shell scripts attached to npm-style events in `package.json` — `preinstall`, `install`, `postinstall`, `prepare`, `prepublish`, `prepublishOnly`, and others. pnpm runs them during install, build, and publish phases. pnpm's *build script approval* system controls which packages are permitted to run lifecycle scripts, unlike npm which runs them unconditionally.

**lockfile**
See *pnpm-lock.yaml*.

---

## M

**monorepo**
A single Git repository containing multiple related packages or applications managed together. pnpm has first-class monorepo support via workspaces, allowing shared dependencies, cross-package references with the workspace protocol, catalogs, and recursive commands. See also: *workspace*, *pnpm-workspace.yaml*.

---

## N

**node-linker**
The configuration key (`node-linker` in `.npmrc`) that controls how pnpm lays out packages on disk. The three supported values are `isolated` (default — symlink-based, strict), `hoisted` (flat node_modules like npm), and `pnp` (Plug'n'Play, zero-installs). Choosing the right linker balances strictness against tooling compatibility.

**node_modules**
The standard directory where Node.js resolves packages. Under pnpm's default isolated mode, the root `node_modules` contains only symlinks to the virtual store (`.pnpm`), not actual package files. This structure enforces dependency isolation and prevents phantom dependencies while remaining transparent to Node.js's module resolution.

**non-flat node_modules**
pnpm's default layout where `node_modules` is not a flat directory of all transitive packages, but instead a two-level structure: symlinks at the root for direct dependencies, with each package's own transitive dependencies nested under `.pnpm/<pkg>@<ver>/node_modules/`. Contrast with the flat layout produced by npm or yarn classic, where every transitive dependency is hoisted to the root.

---

## O

**optionalDependencies**
Packages listed in `optionalDependencies` in `package.json` that pnpm will attempt to install but will not fail the overall install if they cannot be resolved or built (e.g., a native binary that doesn't compile on the current OS). pnpm records them in the lockfile and installs them when possible.

**overrides**
A `pnpm.overrides` field in `package.json` (analogous to npm's `overrides` or yarn's `resolutions`) that forces specific versions of transitive dependencies regardless of what upstream packages request. Used to patch security vulnerabilities or resolve conflicting version requirements across the dependency tree. Example: `"pnpm": { "overrides": { "lodash": "^4.17.21" } }`.

---

## P

**package cache**
The content-addressable store on disk that pnpm populates the first time a package version is downloaded. Subsequent installs of the same package — across projects or across time — reuse cached data via hard links or reflinks instead of re-downloading. The cache persists across projects globally, so a package installed in Project A is instantly available to Project B.

**patched dependency**
A package that has been modified locally via `pnpm patch` and whose changes are tracked in a patch file stored in the repository. pnpm applies the patch automatically on every install. The patch file path is recorded in `pnpm.patchedDependencies` in `package.json`.

**peer dependency resolution**
The process by which pnpm figures out which installed version of a peer dependency to associate with each package that declares it. pnpm creates multiple virtual instances of a package if different consumers require different peer dependency versions — a technique called "peer dependency deduplication by instantiation." This avoids the silent version mismatches that flat hoisting causes.

**peerDependencies**
Packages listed in `peerDependencies` that a package expects to be provided by the consuming application, not installed itself. For example, a React component library declares `react` as a peer dependency so it uses the same React instance as the host app. pnpm warns (or errors, depending on config) when peers are missing or version-incompatible.

**phantom dependency**
A package that a project's code imports but that is not declared in the project's own `package.json`. It works only because a hoisting-based package manager (npm, yarn classic) placed it in the root `node_modules` as a side effect of some other package depending on it. pnpm's isolated mode eliminates phantom dependencies by design: if you didn't declare it, your code can't resolve it.

**pnpm catalog**
See *catalog*.

**pnpm create**
A command that scaffolds a new project using a `create-*` starter package without permanently installing it. Equivalent to `npm create` or `npx create-*`. Example: `pnpm create vite my-app` fetches `create-vite`, runs it, and discards it. The created project is then a standalone directory you can manage with pnpm.

**pnpm deploy**
A command that copies a workspace member and all its production dependencies into a self-contained output directory suitable for deployment (e.g., into a Docker image). The output directory contains a flat `node_modules` with only runtime dependencies, no workspace symlinks — making it portable outside the monorepo. See also: *pruned artifact*.

**pnpm dlx**
("Download and eXecute") Fetches a package on demand, runs its binary, then discards it — similar to `npx` but using pnpm's store. No global install required. Example: `pnpm dlx cowsay hello`. Useful for one-off CLI tools or project generators.

**pnpm exec**
Runs a binary from the project's local `node_modules/.bin/` (i.e., a locally installed CLI) without needing to wrap it in an npm script. Example: `pnpm exec tsc --version`. Similar to `npx` with a locally resolved binary, but without any remote package fetching.

**pnpm field**
The `pnpm` key in `package.json` used to configure pnpm-specific behavior at the package level. Common sub-keys include `overrides`, `patchedDependencies`, `onlyBuiltDependencies`, and `ignoredBuiltDependencies`. This keeps pnpm configuration co-located with the package manifest rather than scattered across `.npmrc`.

**pnpm patch**
A command (`pnpm patch <pkg>`) that extracts a package from the store into a temporary editable directory, lets you modify it, then (`pnpm patch-commit <dir>`) generates a `.patch` file and registers it in `pnpm.patchedDependencies`. Every subsequent `pnpm install` re-applies the patch. Allows vendoring fixes for upstream bugs without forking the package.

**pnpm-lock.yaml**
The lockfile generated by pnpm that records the exact resolved version, registry URL, and integrity hash of every package in the dependency tree. Committing this file to source control ensures that every developer and CI run installs identical dependency trees. pnpm's lockfile format is YAML (not JSON like npm's) and is human-diffable. See also: *frozen lockfile*, *integrity hash*.

**pnpm-workspace.yaml**
The configuration file at the monorepo root that declares the workspace. The `packages` key lists glob patterns identifying which directories are workspace members. Optionally includes a `catalog:` key for shared version constraints. Example: `packages: ["packages/*", "apps/*"]`.

**pruned artifact**
The output of `pnpm deploy` — a directory containing only the files needed to run a specific workspace member in production, with its transitive runtime dependencies resolved and written as a standalone `node_modules`. Avoids shipping the entire monorepo or dev tooling into a production container.

**publish rewriting**
The process pnpm performs when you run `pnpm publish`: it rewrites `workspace:` protocol specifiers in `dependencies` to their resolved concrete version numbers before publishing to a registry. This ensures that the published package is consumable by projects that are not using pnpm workspaces.

---

## R

**recursive command**
A pnpm command prefixed with `--recursive` (or `-r`) that runs across all workspace members, respecting topological order. Example: `pnpm -r build` builds every package in dependency order. Can be combined with `--filter` to scope the set of targeted packages. See also: *topological ordering*, *filtering*.

**reflink**
A copy-on-write filesystem operation available on some filesystems (like Btrfs or APFS on macOS) where a "copy" of a file shares the underlying disk blocks with the original until one of them is written. pnpm uses reflinks where the filesystem supports them as an alternative to hard links — they allow the store and the project `node_modules` to be on different mount points while still avoiding data duplication.

**registry**
The package server pnpm fetches packages from — by default the public npm registry at `https://registry.npmjs.org`. Configurable in `.npmrc` via `registry=<url>`. Private registries (Verdaccio, Artifactory, GitHub Packages, etc.) can be configured per-scope: `@myorg:registry=https://my-private-registry.example.com`.

**reproducible install**
An install that produces the same `node_modules` result regardless of when or where it is run, given the same lockfile. pnpm achieves this through the lockfile's pinned versions and integrity hashes, plus `--frozen-lockfile` in CI. Reproducibility eliminates "works on my machine" dependency issues.

**resolved dependency graph**
The fully computed tree (actually a directed acyclic graph) of all packages and their versions that pnpm determines must be installed to satisfy the entire set of declared dependencies, dev dependencies, peer dependencies, and overrides. pnpm stores this graph in `pnpm-lock.yaml` so it doesn't need to be recomputed on every install.

---

## S

**semver range**
A version specifier following the Semantic Versioning specification that describes an acceptable range of versions rather than a single pinned version. Examples: `^18.0.0` (any 18.x.x), `~4.17.0` (any 4.17.x), `>=3.0.0 <4.0.0`. pnpm resolves semver ranges against the registry to find the best matching version and pins the result in `pnpm-lock.yaml`.

**shamefully-hoist**
A configuration flag (`shamefully-hoist=true` in `.npmrc`) that makes pnpm hoist all packages to the root `node_modules` as flat as npm does — enabling phantom dependencies. Named deliberately to discourage use; it exists as an escape hatch for projects that cannot yet be migrated to strict isolation (e.g., legacy tools that expect a flat node_modules). Prefer fixing the root cause over enabling this flag long-term.

**store path**
The filesystem path where pnpm's content-addressable store lives. Defaults to a location inside the user's home directory (e.g., `~/.local/share/pnpm/store` on Linux, `~/Library/pnpm/store` on macOS). Configurable via `store-dir` in `.npmrc`. The store should reside on the same drive as your projects so hard links work without data copying.

**store prune**
The operation `pnpm store prune` that scans the content-addressable store and removes any package files that are no longer referenced by any installed project. Over time the store accumulates old versions of packages; pruning recovers that disk space. Safe to run any time; pnpm will re-download removed packages if a future install needs them.

**symlink**
A filesystem pointer (symbolic link) that redirects from one path to another. pnpm uses symlinks to wire packages from the `.pnpm` virtual store into the project's `node_modules` root and into each package's own `node_modules`. A symlink consumes nearly no disk space and lets Node.js resolve packages through standard `node_modules` lookups without copying files.

---

## T

**topological ordering**
The execution order for recursive workspace commands where dependencies are built before the packages that depend on them. If package A depends on package B (both in the workspace), pnpm runs `build` in B first, then A. This guarantees correct build order in monorepos without manual sequencing. pnpm computes the order from the resolved workspace dependency graph.

**transitive dependency**
A package that is not directly listed in your `package.json` but is required by one of your direct dependencies (or by a dependency of a dependency, and so on). In npm's flat model, transitive dependencies appear in the root `node_modules` and can be accidentally imported. In pnpm's isolated mode, transitive dependencies are installed but not directly accessible to your code unless you declare them yourself.

---

## V

**virtual store**
The `.pnpm` directory inside `node_modules` that holds the actual installed package contents (via hard links from the content-addressable store), organized as `node_modules/.pnpm/<name>@<version>/node_modules/<name>/`. Everything else in `node_modules` is symlinks pointing into the virtual store. The virtual store is pnpm's mechanism for providing isolated, deduplicated dependency trees without copying files.

---

## W

**workspace**
A collection of packages managed together in a single repository under pnpm. Declared via `pnpm-workspace.yaml`. Workspace members can reference each other with the `workspace:` protocol, share catalog version pins, and be acted on together via recursive or filtered commands. See also: *monorepo*, *workspace protocol*.

**workspace member**
An individual package directory matched by the glob patterns in `pnpm-workspace.yaml`. Each member has its own `package.json`, may declare dependencies on other workspace members via the `workspace:` protocol, and can be targeted independently via `--filter`.

**workspace protocol**
The dependency specifier `workspace:*` (or `workspace:^`, `workspace:~`, or a specific version like `workspace:1.2.3`) used in a workspace member's `package.json` to declare a dependency on another package in the same monorepo. At install time pnpm resolves it to the local member; at publish time pnpm rewrites it to the concrete version. This prevents accidentally depending on the npm-published version of a sibling package during development.

**workspace root**
The top-level directory of a monorepo that contains `pnpm-workspace.yaml` and typically a root-level `package.json` for shared tooling (linters, TypeScript config, etc.). The workspace root is not necessarily a published package; it commonly uses `"private": true` to prevent accidental publishing. Root-level dependencies are available to all workspace members.

---

## Z

**zero-install**
A workflow (more associated with Yarn PnP but sometimes referenced in pnpm contexts) where the package store or install artifacts are committed to source control so that `pnpm install` is never required after cloning. pnpm does not natively support zero-install in the same way as Yarn PnP; its equivalent approach would be committing the store or using offline mirrors. Verify current pnpm docs for the recommended offline strategy.
