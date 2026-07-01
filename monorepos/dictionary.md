# Monorepos — One Repo, Many Packages — Dictionary

Every term used across the ten lessons, defined in plain English. Terms are grouped roughly alphabetically; related clusters are kept together where that helps more than strict ordering.

---

**affected build**: A build (or test, lint, lint, etc.) that runs only the packages whose source or dependencies changed since a given base ref. Instead of rebuilding everything, the orchestrator computes the affected set and skips the rest.

**affected set**: The collection of packages that need to be re-run for a given task, computed by walking the dependency graph outward from every package that changed. A change in a shared utility fans out to every package that depends on it.

**atomic commit**: A single git commit that contains coordinated changes across multiple packages simultaneously. This is one of the primary advantages of a monorepo — you can ship a breaking change in a library and all its call sites in one commit, so the repo is never in a half-migrated state.

**Bazel**: A hermetic, language-agnostic build system originally developed at Google and open-sourced. It achieves very fast incremental builds through strict input/output declarations and a distributed build cache, but requires significantly more configuration than Turborepo or Nx. Typically adopted only at very large scale.

**barrel file**: A file (commonly `index.ts`) that re-exports everything from a package's internal modules, creating a single entry point. Barrel files define the public surface of a package; consumers import from the barrel, not from deep internal paths.

**base tsconfig**: A `tsconfig.json` that lives at the repo root and declares shared compiler settings (target, lib, strict flags, etc.). Individual packages extend it and add only what's package-specific, ensuring consistency without duplication.

**base ref**: The git ref (branch name, commit SHA, or tag) used as the "before" side when computing which files changed. In CI this is usually the target branch; locally it defaults to the main/master branch tip.

**blast radius**: The set of packages that must be rebuilt, retested, or republished when a given package changes. A highly depended-upon shared library has a large blast radius; a leaf app has a small one.

**build cache**: A store (local filesystem or remote service) that maps a cache key to the outputs of a previously completed task. When the key matches, the outputs are restored and the task is skipped entirely.

**build farm**: A pool of machines that execute build and test tasks in parallel, typically via a remote execution protocol. Used at large scale (Bazel Remote Execution, Google/Meta internal systems) when a single CI machine is the throughput bottleneck.

**cache hit**: The condition where a task's computed cache key already exists in the cache, meaning the task's outputs can be restored without re-running it.

**cache key**: A fingerprint derived from everything that could affect a task's output — source file hashes, dependency versions, environment variables, tool versions, etc. If the key is identical to a previous run, the outputs are assumed to be identical too.

**cache miss**: The condition where no cached result exists for a task's computed key, so the task must be executed and its outputs stored for future runs.

**cache poisoning**: A security or correctness failure where a malicious or incorrect result is stored in the cache and later served to other machines. In a shared remote cache, a compromised or buggy build can corrupt outputs that other developers or CI jobs then consume.

**cache trust boundary**: The line that separates cache entries you fully trust (your own local cache) from entries you trust conditionally (a shared remote cache where another machine produced the output). Understanding this boundary is critical when deciding whether to enable remote caching for security-sensitive builds.

**Changesets**: A tool (originally from the Changesets project, widely adopted in the JS ecosystem) for managing versioning and changelogs in a monorepo. Contributors add small "changeset files" describing their intent; the release command aggregates them into semver bumps and updated changelogs.

**changeset file**: A small Markdown file added to the `.changeset/` directory that declares which packages a PR changes and what kind of semver bump is warranted (patch/minor/major). At release time, Changesets consumes all pending changeset files to compute the final version bumps.

**changelog**: A human-readable file (typically `CHANGELOG.md`) per package that records what changed in each version. Changesets generates and updates these automatically from changeset files.

**CI pipeline**: The automated sequence of steps (install, build, test, lint, publish) that runs on a CI service (GitHub Actions, CircleCI, etc.) whenever code is pushed. In a monorepo, a good CI pipeline uses affected detection and remote caching to stay fast as the repo grows.

**codegen**: See *generator*.

**composite** (TypeScript): A `tsconfig.json` option (`"composite": true`) that tells `tsc` to treat a package as a referenced sub-project. It enables incremental type-checking and is required for TypeScript project references to work.

**concurrency**: The number of tasks allowed to run at the same time. Turborepo and Nx both let you configure a maximum concurrency to avoid overwhelming CI machines while still parallelizing independent tasks.

**content hashing**: Computing a hash (e.g., SHA-256) of a file's contents rather than using its name or modification timestamp. Content hashing is more reliable for cache keys because renaming a file or touching its mtime without changing contents doesn't invalidate the cache.

**Corepack**: A Node.js built-in tool (shipped since Node 16) that manages package manager versions. It reads the `packageManager` field in `package.json` and ensures the declared version of npm, Yarn, or pnpm is used, preventing version drift across machines.

**coupling**: The degree to which two packages depend on each other's internals. High coupling means changes in one package frequently force changes in another; low coupling means packages can evolve independently. A monorepo makes coupling visible through the dependency graph.

**cycle** (graph): A path in the dependency graph that loops back to its starting node (A depends on B depends on A). Cycles break topological ordering and make it impossible to determine a safe build order; package managers and task orchestrators typically detect and reject them.

**DAG**: See *directed acyclic graph*.

**declaration file**: A `.d.ts` file that contains only TypeScript type information for a package, without runtime code. When a package is compiled with `tsc`, declaration files are emitted alongside the JavaScript so downstream consumers get type checking without access to the source.

**declaration map**: A `.d.ts.map` file that maps positions in a `.d.ts` declaration file back to the original TypeScript source. With declaration maps, "Go to Definition" in an editor navigates to the actual `.ts` source instead of the generated `.d.ts`.

**deep import**: An import that reaches into a package's internal file structure rather than going through its declared entry point (e.g., `import x from 'my-lib/src/utils/helper'`). Deep imports bypass the package's public surface and create fragile couplings that can break on any internal refactor.

**dependency**: A package that the current package requires to function. Listed in `dependencies` (runtime) or `devDependencies` (build/test time) in `package.json`.

**dependency constraint**: A rule that forbids certain packages from depending on others, enforced at lint time (Nx) or via ESLint rules. Example: packages tagged `scope:payments` must not import packages tagged `scope:analytics`.

**dependency graph**: The full picture of which packages depend on which other packages across the repo. In a monorepo, this graph is the foundation for computing build order, the affected set, and blast radius.

**dependsOn**: The field in a Turborepo `turbo.json` or Nx `project.json` task definition that declares what must complete before this task can run. Entries prefixed with `^` refer to the same task in upstream dependencies; entries without `^` refer to other tasks in the same package.

**dependent**: A package that depends on the current package — i.e., a downstream consumer. If you change package A, all of A's dependents may need to be rebuilt.

**deterministic build**: A build where the same inputs always produce bit-for-bit identical outputs regardless of when or where the build runs. Determinism is a prerequisite for a trustworthy cache; non-deterministic builds (e.g., those that embed timestamps) produce false cache misses or, worse, silently incorrect cache hits.

**devDependencies**: Packages needed only at development, build, or test time — not at runtime. In a monorepo, most tooling (TypeScript, ESLint, test runners) lives in `devDependencies` at the root so packages don't duplicate them.

**directed acyclic graph**: A graph where edges have direction (A → B means "A depends on B") and there are no cycles. The package dependency graph in a monorepo is (or should be) a DAG, which is what makes topological ordering possible.

**edge** (graph): A directed connection between two nodes in the dependency graph, representing "this package depends on that package." Edges are the mechanism through which changes propagate — a change fans out along edges to all downstream dependents.

**entry point**: The file (or files) a consumer imports when they use your package, declared via the `main`, `module`, or `exports` field in `package.json`. Keeping entry points narrow and explicit is how you define a package's public surface.

**exports field**: The `"exports"` key in `package.json` that declares precisely which subpaths of a package are importable by consumers. Paths not listed in `exports` are effectively private; attempting to import them will fail in modern Node.js. This is the recommended way to define a package boundary.

**false negative (caching)**: A cache miss that occurs even though the outputs would have been identical — i.e., the cache incorrectly decides it can't reuse a result. Caused by poorly specified task inputs that capture irrelevant files. False negatives waste time but don't cause correctness problems.

**false positive (caching)**: A cache hit that serves stale or incorrect outputs — i.e., the cache incorrectly decides it can reuse a result when it shouldn't. Caused by under-specified task inputs that miss relevant files. False positives are dangerous because they silently produce wrong builds.

**fan-out**: The propagation of a change from one package outward to all its downstream dependents. A change in a widely-used shared utility "fans out" across many packages in the affected set, potentially triggering a large rebuild.

**fixed versioning**: A versioning strategy (also called *lockstep versioning*) where all packages in the monorepo share the same version number and are bumped together. Every release cuts all packages at the same version, regardless of whether each one changed.

**flat node_modules layout**: The classic npm/Yarn v1 hoisting strategy that installs all packages (from the entire dependency tree) into a single top-level `node_modules` folder. It minimizes disk usage by deduplicating, but enables phantom dependencies because any package can require any other package that happens to be hoisted.

**generator**: A script or CLI command (Nx has built-in generators; Turborepo can use custom scripts) that scaffolds new packages, components, or configuration files from a template, enforcing repo conventions automatically. Also called *codegen* or *scaffolding*.

**git base ref**: See *base ref*.

**hoisting**: The behavior of npm and Yarn v1 workspaces where packages from nested `node_modules` directories are "hoisted" up to the root `node_modules` so they can be shared. Hoisting reduces duplication but is the root cause of phantom dependencies.

**import restriction**: A lint rule (typically via ESLint's `no-restricted-imports` or Nx's module boundary rules) that statically prevents certain import paths from being used. Used to enforce package boundaries, prevent deep imports, and uphold dependency constraints.

**incremental build**: A build that reuses previously computed outputs and only redoes work for inputs that changed. Turborepo and Nx implement incremental builds via content-hashed caching; TypeScript implements them via `tsbuildinfo` files.

**incremental type-checking**: TypeScript's ability (when `composite` and `incremental` are enabled) to cache type information in `.tsbuildinfo` files and skip re-checking files whose inputs haven't changed. Dramatically speeds up `tsc` in large monorepos.

**independent versioning**: A versioning strategy where each package in the monorepo has its own version number and is bumped only when it actually changes. Consumers can adopt new versions of individual packages without taking a version bump for packages they didn't need. Changesets supports both fixed and independent strategies.

**local cache**: A cache stored on the developer's own machine, typically in a hidden directory (e.g., `.turbo/` or a system cache dir). Local cache hits are nearly instant and private to that machine.

**local linking**: The mechanism by which one workspace package can import another as if it were an installed npm package, without publishing to a registry. The package manager creates a symlink (or equivalent) in `node_modules` so that `import 'my-lib'` resolves to the local source.

**lockfile**: A file (`package-lock.json`, `yarn.lock`, or `pnpm-lock.yaml`) that records the exact resolved versions and checksums of every package in the dependency tree. Committing the lockfile ensures every developer and every CI run installs identical trees.

**lockstep versioning**: See *fixed versioning*.

**merge-base**: The common ancestor commit between two branches, computed by `git merge-base`. Task orchestrators use the merge-base (or the branch tip of the target branch) as the base ref when computing which files changed in a feature branch.

**migration**: The process of moving packages, configuration, or build infrastructure from one tool or structure to another within a monorepo. Because all packages live in one repo, migrations can often be done atomically in a single PR, which is one of the monorepo's structural advantages.

**module boundary rule**: An Nx lint rule (implemented via an ESLint plugin) that reads tags on packages and enforces declared dependency constraints. Packages that violate the rules produce lint errors, preventing the import from being merged.

**module resolution**: The algorithm Node.js (and TypeScript) uses to turn an `import 'some-package'` string into an actual file path. In a hoisted monorepo the resolution walks up the `node_modules` tree; in pnpm's symlinked layout, it follows symlinks through the virtual store.

**monorepo**: A version-control repository that contains multiple distinct packages (libraries, apps, services) managed together. All packages share a single git history and are typically installed with one command via workspaces, enabling atomic changes across package boundaries.

**node (graph)**: A single package in the dependency graph. Each node has a set of incoming edges (its dependencies) and outgoing edges (its dependents).

**node-linker**: A pnpm configuration option that controls how packages are installed. The default (`node-linker=isolated`) uses a symlinked layout with the `.pnpm` virtual store; setting it to `hoisted` makes pnpm behave more like npm/Yarn v1. Most monorepos use the default.

**node_modules**: The directory where package managers install resolved dependencies so that Node.js's module resolution can find them. In a monorepo with workspaces, there is typically one root `node_modules` plus per-package `node_modules` for packages that couldn't be hoisted or that differ across packages.

**no-restricted-imports**: An ESLint rule that statically forbids importing from specified paths or patterns. In a monorepo it is used to ban deep imports and to prevent packages from importing across enforced boundaries.

**npm workspaces**: The workspace feature built into npm (v7+). Declaring a `"workspaces"` array in the root `package.json` tells npm to symlink local packages into `node_modules` and run a single install across all of them.

**Nx**: A monorepo build system and development toolkit (open-source, maintained by Nrwl) that provides task running with caching, affected detection, code generators, module boundary enforcement, and an optional cloud cache service (Nx Cloud). Configured primarily via `nx.json` and per-project `project.json` files.

**Nx Cloud**: The optional remote caching and distributed task execution service offered by Nrwl for Nx monorepos. When enabled, cache artifacts are stored in the cloud and shared across all developers and CI runners.

**Nx daemon**: A background process that Nx starts to keep the project graph warm between runs. Without the daemon, Nx re-computes the graph from scratch on each invocation; the daemon caches that computation, making repeated local runs faster.

**nx.json**: The root configuration file for an Nx monorepo. Declares default task runners, caching settings, affected detection configuration, and global task pipeline settings that apply across all projects.

**package**: A directory with its own `package.json` that encapsulates a unit of code — a library, an application, a set of utilities. Packages are the fundamental building block of a monorepo; the workspace feature knits them together.

**package boundary**: The explicit contract between a package and the outside world, defined by its entry points and `exports` field. Everything inside the boundary is an implementation detail; only what's exported is public and stable.

**parallelism**: Running independent tasks simultaneously on multiple CPU cores or machines. Task orchestrators analyze the dependency graph to determine which tasks have no unfulfilled dependencies and can safely run in parallel.

**path mapping** (`paths`): A TypeScript `compilerOptions.paths` configuration that maps import specifiers (e.g., `@myrepo/utils`) to actual file paths on disk (e.g., `../../packages/utils/src/index.ts`). Used alongside project references so the TypeScript language server resolves imports correctly without requiring packages to be built first.

**peer dependency**: A dependency that a package requires its consumer to provide, rather than bundling itself. Common for packages like React that should only exist once in the dependency tree. In a monorepo, peer dependencies must be explicitly installed in the consuming package's `package.json`.

**phantom dependency**: A package that a module can `require()` or `import` even though it is not declared in that package's own `package.json` — it got there by accident through hoisting. Phantom dependencies cause breakage when the package tree changes (e.g., the package that incidentally brought in the dependency is removed or upgraded).

**pipeline configuration**: The section of `turbo.json` (or `nx.json`) that declares how tasks relate to each other — which tasks must run before which, what files count as inputs, and what directories count as outputs. The pipeline is how the orchestrator knows what to cache and what to parallelize.

**pnpm workspaces**: The workspace feature in pnpm, declared via a `pnpm-workspace.yaml` file at the repo root. Similar to npm/Yarn workspaces but uses pnpm's symlinked, content-addressed layout, which prevents phantom dependencies by default.

**pnpm-workspace.yaml**: The configuration file that tells pnpm which directories contain workspace packages (e.g., `packages/*`, `apps/*`). It is the pnpm equivalent of the `workspaces` field in npm/Yarn's root `package.json`.

**polyrepo**: The alternative to a monorepo — each package or service lives in its own dedicated repository. Polyrepos give each team full autonomy and smaller clone sizes, but coordinating cross-repo changes requires multiple PRs, versioned releases, and updated dependencies at each step.

**private package**: A package with `"private": true` in its `package.json`, which prevents it from being accidentally published to an npm registry. Most apps and internal utilities in a monorepo are marked private; only libraries intended for external consumption are public.

**project inference**: The Nx feature that automatically detects projects and their tasks by scanning the repo for known configuration files (`package.json`, `project.json`, framework config files) without requiring explicit registration in a central config. Reduces manual setup in large repos.

**publish**: The act of uploading a built package to an npm registry (npmjs.com or a private registry) so external consumers can install it. In a monorepo, Changesets (or similar tools) orchestrates versioning and publishing across multiple packages in the right order.

**registry**: A server that hosts npm packages and responds to `npm install` requests. The default public registry is `registry.npmjs.org`. Organizations often run a private registry (Verdaccio, GitHub Packages, Artifactory) for internal packages.

**release cadence**: How frequently packages are versioned and published. A monorepo can support anything from continuous "ship every merge" cadences to periodic coordinated releases. Fixed versioning typically implies a shared cadence; independent versioning allows per-package cadences.

**remote cache**: A cache stored outside the local machine — typically a cloud service or a shared network store — that can be populated by one machine and consumed by others. Remote caching means a build computed in CI is never repeated by another developer or another CI run.

**remote execution**: A build strategy where individual tasks are sent to a pool of remote machines (a build farm) for execution, rather than running locally. More infrastructure than remote caching alone; primarily used with Bazel or at very large scale.

**repo conventions**: Shared rules, templates, and standards applied across all packages in a monorepo — file naming, folder structure, export patterns, tsconfig shape, lint rules. Enforced via generators (so new packages start correct) and lint rules (so existing packages don't drift).

**root package.json**: The `package.json` at the repository root. In a monorepo it declares the workspace packages, installs shared dev tooling, and provides scripts that run repo-wide commands. It is typically marked `"private": true` since the root itself is not a publishable package.

**run summary**: A report produced by Turborepo (and similar tools) after a pipeline run, showing which tasks ran, which were cache hits, how long each took, and why each was or wasn't cached. Essential for diagnosing cache misses.

**scaffolding**: See *generator*.

**scope tag**: An Nx tag applied to a project that indicates which product domain or team owns it (e.g., `scope:checkout`, `scope:auth`). Scope tags are one axis of the two-axis `scope:X` / `type:Y` tagging pattern and are used to write cross-domain dependency constraints.

**semver**: Semantic Versioning — the convention of expressing a package version as `MAJOR.MINOR.PATCH`. A patch bump fixes bugs without breaking changes; a minor bump adds backward-compatible features; a major bump introduces breaking changes.

**semver bump**: The act of incrementing one component of a package's version number to signal the nature of its changes. Changesets automates semver bumping based on changeset files.

**sharding**: Splitting a large task (e.g., a test suite) into N independent slices that run in parallel on N CI machines. Combined with affected detection and remote caching, sharding is how monorepos keep CI times manageable as the test suite grows.

**shallow clone**: A `git clone --depth N` that fetches only the most recent N commits rather than the full history. Used in CI to speed up checkout, but can break affected detection if the base ref is older than the shallow depth.

**single root lockfile**: One lockfile for the entire monorepo, shared across all packages, produced by running the package manager once at the root. A single lockfile ensures all packages resolve to the same version of shared dependencies and makes dependency auditing simpler.

**source of truth**: The canonical location for a piece of data or configuration. In a monorepo, the repo itself is the single source of truth for all package versions, dependencies, and build state — there is no need to cross-reference multiple repos.

**sparse checkout**: A git feature that checks out only a subset of the repo's files, rather than the full working tree. Useful in extremely large monorepos where a team only needs files in their subtree and a full checkout would be too slow or too large.

**symlinked node_modules**: An installation layout (used by pnpm by default and optionally by Yarn) where each package's `node_modules` contains only symlinks to entries in a central content-addressed store, rather than duplicated file trees. This prevents phantom dependencies by ensuring that only explicitly declared dependencies are resolvable.

**task dependency**: The relationship between two tasks that constrains execution order. If task `test` in package B has a task dependency on `build` in package A (because A is a dependency of B), then A must be built before B can be tested.

**task inputs**: The files and environment variables that, if changed, should invalidate a task's cached result. Specifying inputs too broadly causes unnecessary cache misses; specifying them too narrowly risks false positive cache hits.

**task orchestrator**: A tool that reads the repo's package graph and task dependency configuration, then executes tasks in the correct order (respecting `dependsOn`), in parallel where possible, and with caching. Turborepo and Nx are the two dominant JS/TS task orchestrators.

**task outputs**: The files produced by a task (e.g., `dist/`, `build/`, `.next/`) that the orchestrator captures and stores in the cache. On a cache hit, these files are restored to disk so downstream tasks can consume them without re-running the producing task.

**task runner**: See *task orchestrator*.

**tooling tax**: The overhead (complexity, configuration, maintenance, onboarding friction) imposed by the tools required to make a monorepo work. The tooling tax is zero for a single-package repo but grows with repo size; it is a primary argument for not adopting a monorepo until you have enough packages to justify it.

**topological order**: An ordering of the nodes in a DAG such that for every directed edge A → B (A depends on B), B appears before A. In a build system, topological order means dependencies are always built before the packages that depend on them.

**transitive dependency**: A dependency that you depend on indirectly — your package depends on A, A depends on B, so B is a transitive dependency of yours. In a flat node_modules layout, transitive dependencies are often physically accessible to your code even without declaration, enabling phantom dependencies.

**tsbuildinfo**: A JSON file that TypeScript's compiler writes alongside compiled output when `incremental` or `composite` is enabled. It records the state of the last compilation so that on the next run, `tsc` can skip re-checking files whose inputs haven't changed.

**tsconfig**: A `tsconfig.json` file that configures the TypeScript compiler for a project or package. In a monorepo, packages typically have their own `tsconfig.json` that extends a shared base tsconfig at the root.

**tsc build mode**: Running `tsc --build` (or `tsc -b`) instead of plain `tsc`. Build mode understands project references, builds dependencies in the correct order, respects `tsbuildinfo` for incremental compilation, and can build the entire repo's type graph in one command.

**Turborepo**: An open-source task orchestrator for JavaScript/TypeScript monorepos (maintained by Vercel). It caches task outputs based on content hashing, runs tasks in topological order with maximum parallelism, and supports remote caching. Configured via `turbo.json`.

**turbo.json**: The configuration file for Turborepo at the repo root. Declares the task pipeline — which tasks exist, what their `dependsOn` relationships are, which files are their inputs, and which directories are their outputs.

**type tag**: An Nx tag applied to a project that indicates what architectural role it plays (e.g., `type:app`, `type:lib`, `type:feature`, `type:util`). Combined with scope tags, type tags enable fine-grained dependency rules (e.g., "utilities must not import from feature packages").

**TypeScript project references**: A TypeScript feature that declares explicit `"references"` between `tsconfig.json` files across packages. Project references enable incremental, ordered type-checking across a monorepo and allow the language server to navigate between packages using declaration maps.

**undeclared dependency**: See *phantom dependency*.

**upstream**: In the dependency graph, the packages that the current package depends on — its dependencies. Upstream packages must be built before the current package. A change upstream propagates downstream.

**workspace**: In the context of package managers, a single package within a monorepo that participates in the shared install. Each workspace has its own `package.json` and source code, but all workspaces share the root lockfile and `node_modules`.

**workspace: protocol**: A package manager specifier (e.g., `"my-lib": "workspace:*"`) that explicitly declares a dependency on another package within the same monorepo rather than fetching it from a registry. Supported by pnpm and Yarn Berry; ensures local packages are always linked locally during development.

**workspace: rewriting**: The process by which a package manager (pnpm, Yarn Berry) replaces `workspace:*` version specifiers with concrete version numbers when preparing a package for publication, so published packages have real semver ranges rather than workspace-local references.

**workspaces field**: The `"workspaces"` key in the root `package.json` (used by npm and Yarn) that declares glob patterns for directories containing workspace packages (e.g., `["packages/*", "apps/*"]`). The package manager scans these globs and links all found packages into the shared install.

**yarn workspaces**: The workspace feature in Yarn (both Classic v1 and Berry v2+). Functions similarly to npm workspaces: a `"workspaces"` array in the root `package.json` instructs Yarn to link local packages together and produce a single lockfile. Yarn Berry (v2+) adds the `workspace:` protocol and pluggable linkers.

**^ (upstream marker)**: The caret prefix used in `dependsOn` entries in Turborepo and Nx task configurations (e.g., `"^build"`). It means "the `build` task of all of my upstream dependencies must complete before my own `build` task starts," rather than referring to another task in the same package.

**.pnpm virtual store**: The hidden `.pnpm/` directory inside `node_modules` where pnpm stores the actual package contents in a content-addressed layout. Symlinks in each package's `node_modules` point into this store, giving each package access to exactly its declared dependencies and nothing else.
