# pnpm — Fast, Disk-Efficient Package Manager: CONCEPTS Ladder

pnpm is a drop-in alternative to npm and yarn that solves two perennial Node.js problems: slow installs and ballooning disk usage across projects. It achieves both through a global content-addressable store and a non-flat `node_modules` layout that also happens to eliminate a whole class of silent bugs. This ladder takes you from first install to architecting a production monorepo — ten rungs, each building on the last.

---

## Rung 1 — [Beginner] Your First Install: the pnpm CLI and Why It Exists

**Cluster:** Installing pnpm itself (Corepack or standalone); the everyday verbs — `install`, `add`, `add -D`, `remove`, `update`; why pnpm exists alongside npm and yarn; how `package.json` declares dependencies vs devDependencies; running `pnpm install` in an existing project and reading the summary output.

Take an existing repo, install pnpm via Corepack (`corepack enable && corepack prepare pnpm@latest --activate`), run `pnpm install`, then add one runtime dep and one dev dep. pnpm came into existence because npm's install performance and per-project disk duplication were painful at scale — understanding that motivation makes every subsequent design decision make sense. Your handle: explain out loud what changed in `package.json` and what pnpm printed after each command.

---

## Rung 2 — [Beginner] Scripts, Binaries, and One-Off Tools

**Cluster:** `pnpm run` and the implicit shortcut for non-reserved scripts; lifecycle scripts (`pre`/`post`); where package binaries live and how pnpm puts them on PATH for scripts; `pnpm exec` for running a locally installed binary; `pnpm dlx` for fetching and running a tool you do not want to install permanently; `pnpm create` for scaffolding.

Scripts in `package.json` are how you encode repeatable dev workflows, and pnpm's treatment of them is nearly identical to npm's — with one useful shortcut: any script that isn't a built-in reserved word can be invoked as `pnpm <script-name>` without the `run` keyword. The `exec` vs `dlx` distinction is important: `exec` runs a binary already installed in the project; `dlx` fetches a package on demand, runs it once, and discards it. Your handle: wire up `dev` and `build` scripts, run a project-local linter with `pnpm exec`, scaffold a throwaway project with `pnpm dlx`, and articulate when each is the right choice.

---

## Rung 3 — [Novice] The Content-Addressable Store and Hard Links

**Cluster:** The global content-addressable store keyed by file hash; how installs hard-link (or reflink/copy as fallback) files from the store into `node_modules` instead of copying; why this makes installs fast and saves disk across projects; the store location and `pnpm store path`; `pnpm store prune`; the relationship between the store and the package cache.

This is pnpm's flagship feature. Every file from every package you ever install lands in one global store, identified by its content hash. When two projects need the same version of the same package, their `node_modules` entries are hard links to the same store files — no duplication. A subsequent install of a package you've installed before is nearly instantaneous because no network or disk write is needed, just a new link. Your handle: install the same large dependency in two separate projects, locate the store with `pnpm store path`, and demonstrate (via disk usage or inode inspection) that the files are shared rather than duplicated.

---

## Rung 4 — [Novice] The Symlinked node_modules and No Phantom Dependencies

**Cluster:** Why pnpm's `node_modules` is not flat; the `.pnpm` virtual store directory holding every package's real location; symlinks from `node_modules/<pkg>` into `.pnpm`; how Node resolution still works through the symlinks; what a phantom (undeclared) dependency is and why npm/yarn's flat layout silently allows it; how pnpm's layout makes phantom deps fail at require-time; `node-linker` modes (isolated vs hoisted) at a high level.

npm and yarn flatten `node_modules` so that transitive dependencies end up at the top level — a package your dep depends on is freely importable even though you never declared it. pnpm refuses to do this. Only packages you explicitly list in `package.json` get a symlink at `node_modules/<name>`; everything else lives only inside `.pnpm` and is reachable only by the package that declared it. This strictness catches entire categories of "works on my machine" bugs at install time rather than in production. Your handle: `require` a package your project never declared, watch it fail under pnpm, add it to `package.json`, watch it resolve, and explain why the same code silently worked under npm.

---

## Rung 5 — [Intermediate] The Lockfile and Reproducible Installs

**Cluster:** What `pnpm-lock.yaml` records (resolved versions, integrity hashes, dependency graph, resolution settings); why it must be committed; `--frozen-lockfile` for CI and what it guarantees; how `pnpm install` updates the lockfile vs honoring it; reading a lockfile diff in code review; integrity verification against the store; why the lockfile encodes the whole resolved graph, not just top-level pins.

The lockfile is the contract between your source tree and the exact node_modules that will be produced on any machine. Committing it means every developer and every CI run gets identical package trees; skipping it means "latest compatible" is silently resolved fresh each time, which is how subtle breakage enters a project. `--frozen-lockfile` turns a lockfile mismatch from a warning into a hard failure — essential in CI. Your handle: configure CI to use `--frozen-lockfile`, deliberately bump a dependency, and read the resulting `pnpm-lock.yaml` diff to explain exactly what changed and why.

---

## Rung 6 — [Intermediate] Configuration and Peer Dependency Handling

**Cluster:** pnpm settings via `.npmrc` and the `pnpm` field in `package.json`; how pnpm resolves peer dependencies by creating distinct package instances per peer context; reading and resolving peer warnings; `auto-install-peers` behavior; optional peers; the build/lifecycle-script approval model for dependency `postinstall` scripts and why pnpm gates it; hoist patterns for tools that expect a flatter layout.

Peer dependencies are where package managers differ most visibly in behavior. pnpm's approach is to create a separate instance of a package for each unique peer context, so a plugin ecosystem where different plugins require different versions of the same host can coexist cleanly. The tradeoff is that peer warnings are real and must be addressed rather than silently swallowed. The build-script approval model (`onlyBuiltDependencies`) is a supply-chain security feature: postinstall scripts can execute arbitrary code, so pnpm requires you to explicitly permit them. Your handle: resolve a real peer-dependency warning in a project with a plugin ecosystem, and approve a dependency's build script explicitly rather than disabling the safeguard.

---

## Rung 7 — [Advanced] Workspaces: Building a Monorepo

**Cluster:** Defining a workspace with `pnpm-workspace.yaml`; the workspace root vs member packages; how local packages link to each other via the `workspace:` protocol instead of being downloaded; shared vs per-package dependencies; running scripts across the workspace with `-r` (recursive); the shared lockfile at the root; why a monorepo gets the same store and strictness benefits at scale.

A pnpm workspace is declared by placing a `pnpm-workspace.yaml` at the repo root listing glob patterns for member packages. Once configured, you can add a local package as a dependency using `workspace:*` (or a specific version range), and pnpm will symlink it rather than downloading anything — fast, always-current, and still strict. The single lockfile at the root captures the entire dependency graph for all packages, which is what makes reproducibility tractable in a monorepo. Your handle: create a workspace with at least two packages where one depends on the other via `workspace:*`, run a build recursively across both, and confirm the local link (not a registry download) is used.

---

## Rung 8 — [Advanced] Filtering and Ordered Task Execution

**Cluster:** The `--filter` flag to target packages by name, path, or dependency relationship; selecting a package plus its dependents or dependencies (the `...pkg` and `pkg...` syntaxes); filtering by changed files relative to a git ref for CI; topological ordering so dependencies build before dependents; parallel vs sequential recursive runs; combining filters to build only what a change affects.

In a large workspace you rarely want to run scripts across every package — you want to run them across the affected slice. `--filter` is the mechanism: `--filter "...mylib"` means "mylib and everything that depends on it"; `--filter "[origin/main]"` means "everything that changed since the main branch." pnpm automatically respects topological order when running tasks recursively, so a dependency is always built before its consumers. Your handle: run a build filtered to one package plus everything that depends on it; separately run a build filtered to only changed packages since main; explain the topological order pnpm chose in each case.

---

## Rung 9 — [Expert] Catalogs, Overrides, and Centralized Version Control

**Cluster:** Catalogs for defining shared dependency versions once and referencing them across workspace packages via the `catalog:` protocol; `pnpm.overrides` to force a specific version of a transitive dependency repo-wide (for security patches or conflict resolution); `pnpm patch` for patching package source directly; allowed/peer-dependency rules; the governance tradeoffs of centralizing versions; when an override is the right tool versus a code-level fix.

Catalogs solve a real monorepo pain point: keeping a dependency at the same version across twenty packages without copy-pasting the version string and manually keeping it in sync. You define a catalog entry in `pnpm-workspace.yaml`, reference it as `catalog:` in member `package.json` files, and updates happen in one place. Overrides are a sharper tool: they force every resolved instance of a transitive dependency to a specific version, which is useful for emergency security patches but should be treated as a temporary measure since it can mask real incompatibilities. Your handle: define a catalog entry consumed by multiple workspace packages, apply an override to pin a vulnerable transitive dependency, and verify the lockfile reflects the override everywhere.

---

## Rung 10 — [Master] Migration and Architecting a pnpm-Based Repo

**Cluster:** Migrating from npm or yarn (importing existing lockfiles, dropping the flat layout, fixing the phantom-dependency failures that strictness exposes); choosing `node-linker` mode for ecosystems that resist isolation (e.g. some React Native or hoisting-dependent tooling); CI caching strategy for the store; deploy strategies like `pnpm deploy` for producing a pruned, self-contained package; publishing from a workspace and how `workspace:`/`catalog:` specifiers are rewritten on publish; reasoning about tradeoffs and verifying current behavior against official docs rather than assuming fixed numbers.

Migration is where everything you learned collides with existing code that was written for a forgiving flat layout. `pnpm import` can translate an existing lockfile, but the real work is hunting down every phantom dependency that pnpm's strictness now surfaces and adding explicit declarations. Some tooling — certain native module setups, older Electron build chains — genuinely requires hoisting, and `node-linker=hoisted` is a valid escape hatch while you work toward isolation. For CI, caching the pnpm store directory keyed on the lockfile hash gives you the same speed benefit as local development. `pnpm deploy` is underused: it produces a pruned copy of one workspace package with only its production dependencies, exactly what you want for containerized deploys. Verify all specific behaviors against the current official docs before committing to architectural decisions — pnpm moves quickly. Your handle: migrate a real npm/yarn project end to end, fix every phantom-dependency break, set up store caching in CI, produce a deployable pruned artifact, and write a short rationale for the `node-linker` and CI caching choices you made.
