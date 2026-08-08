Monorepos. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/concepts.md)
4. [What A Monorepo Is](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L01-what-a-monorepo-is.md)
5. [Workspaces And Node Modules](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L02-workspaces-and-node-modules.md)
6. [The Node Modules Model](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L03-the-node-modules-model.md)
7. [The Dependency Graph](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L04-the-dependency-graph.md)
8. [Task Orchestration](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L05-task-orchestration.md)
9. [Affected And Incremental Builds](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L06-affected-and-incremental-builds.md)
10. [Build Caching](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L07-build-caching.md)
11. [Boundaries And Dependency Rules](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L08-boundaries-and-dependency-rules.md)
12. [Typescript Project References](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L09-typescript-project-references.md)
13. [Ci Scaling And When Not To](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/lessons/L10-ci-scaling-and-when-not-to.md)
14. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/debug.md)
15. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/tools.md)
16. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/monorepos/dictionary.md)


Part 1. Index.

Monorepos, One Repo, Many Packages.
From "I cloned a repo with a folder" to "I can architect, scale, and know when NOT to use a monorepo."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what a monorepo is and the polyrepo tradeoff
L02: package manager workspaces and the single install
L03: the node modules model
L04: the project dependency graph
L05: task orchestration with turborepo and nx
L06: affected and incremental builds
L07: local and remote build caching
L08: package boundaries and enforced dependency rules
L09: typescript project references, versioning, and publishing
L10: ci strategy, scaling, and when a monorepo is the wrong call


Part 2. Rubric.

Monorepos, One Repo, Many Packages: Self Assessment Rubric.

Self Assessment Rubric (1, 10).

Rate yourself honestly from 1 to 10. Each level describes something you can demonstrate on demand right now, wire up a workspace, read a dependency graph, justify a caching decision, not topics you have merely read about. Most engineers who have worked inside a monorepo land between 4 and 6; the upper rungs (7, 10) require deliberate platform, boundary, or release engineering work, and the top rung is as much judgment as mechanics. Where a tool's exact flag or default matters, the honest answer at every level is "I verify against the current docs," because this ecosystem moves fast.

Verify specifics, flag names, default behaviors, feature availability, and especially any performance claims, against the current official docs for the tool and version you are running (Turborepo, Nx, pnpm, Changesets, TypeScript). This ecosystem changes quickly; do not trust remembered defaults.


Part 3. Concepts.

Monorepos, One Repo, Many Packages: CONCEPTS Ladder.

A monorepo is one version control repository that holds many packages, libraries, apps, tooling, built and versioned together. It is not magic and it is not free: the win is atomic cross package changes, shared tooling, and a single source of truth; the cost is that you must bring your own structure, because the moment you have more than a handful of packages, naive "run every script everywhere" stops scaling and you need a dependency graph, a task orchestrator, caching, and enforced boundaries. This ladder climbs from recognizing a monorepo's shape, through the package manager and graph mechanics that make it work, up to caching, boundaries, release engineering, and finally the architect's judgment about scale and when to walk away. Each rung depends on the ones below it. The tools named here, pnpm/yarn/npm workspaces, Turborepo, Nx, Changesets, TypeScript project references, and Bazel for the far end of scale, are real; their exact flags and defaults move fast, so verify against current docs rather than trusting any number you remember.

Rung 1, Beginner What a Monorepo Is and the Polyrepo Tradeoff.

Cluster: repo shapes and the core tradeoff

A monorepo stores many packages in a single repository; a polyrepo gives each package its own repository. The difference is not cosmetic, it changes how you make changes. In a monorepo, a change that touches a library and three apps is one atomic commit and one pull request; in a polyrepo, that same change is four PRs across four repos plus a version bump and publish dance to wire them together. Monorepos buy you atomic changes, one place to configure tooling, trivial code sharing, and a single dependency graph you can reason about. They cost you discipline: without orchestration, CI rebuilds everything; without boundaries, every package can import every other and the structure rots.

Polyrepos buy independence, each team owns its repo, its release cadence, and its CI in isolation, at the cost of integration friction, duplicated tooling, and version skew between repos that are supposed to fit together. Neither is universally correct. The honest framing is coupling: tightly coupled packages that ship together want a monorepo; loosely coupled services with genuinely independent lifecycles often do fine, or better, as polyrepos. Knowing the tradeoff in plain terms is the foundation for every decision higher on this ladder.

Handle: a one page written comparison of monorepo vs polyrepo for a specific (real or hypothetical) project, naming the concrete change flow difference and a recommendation with reasoning.

Rung 2, Beginner Package Manager Workspaces and the Single Install.

Cluster: declaring workspaces; one root install; local linking

A workspace is the package manager's name for "this repo contains multiple packages, treat them as one project." You declare it with a workspaces array in the root package.json (npm and yarn) or a file (pnpm), each listing glob patterns like and. From then on, a single install at the root resolves and installs dependencies for every package at once, and produces one lockfile at the root that pins the entire repo. This is the first thing that makes a monorepo feel like one project instead of a folder of unrelated repos.

The second thing is local linking: when package web declares a dependency on your own package ui, the package manager links ui from disk instead of downloading it from a registry. pnpm and yarn make this explicit with the protocol; npm links any matching workspace name automatically. The payoff is that edits to ui are immediately visible to web with no publish step, the core ergonomic reason monorepos are pleasant to work in. The mechanics of how those links land on disk is the next rung.

Handle: a two package workspace where one package depends on the other via the workspace protocol, installed from the root with a single command and a single root lockfile.

Rung 3, Novice The node modules Model: Hoisting, Phantoms, and Symlinks.

Cluster: hoisting; phantom dependencies; flat vs symlinked layouts; the root lockfile

To avoid installing the same dependency dozens of times, npm and yarn hoist: shared dependencies are lifted up to the root node modules so every package can resolve one shared copy. Hoisting saves space and is mostly invisible, until it bites. Because Node resolves modules by walking up the directory tree, a hoisted package becomes importable from code that never declared it. That is a phantom dependency: it works on your machine, then breaks when the package gets deduped differently, hoisted elsewhere, or the package is published standalone. Phantom deps are the classic monorepo "works here, fails there" bug.

pnpm takes the opposite stance. Its node modules is not flat: real package files live in a virtual store, and a package only gets a symlink to a dependency it actually declared. Code that imports an undeclared package simply fails to resolve, the bug surfaces at install/run time in development instead of in production. This is the same model the standalone pnpm guide covers in depth; in a monorepo it matters even more, because the blast radius of a phantom dependency is the whole repo. Understanding this layer, hoisting, the phantom dependency failure mode, and the symlinked alternative, is what lets you trust (or distrust) what your node modules actually contains.

Handle: a demonstration of a phantom dependency, code that imports an undeclared package, shown working under a hoisting layout and failing under pnpm's strict layout, with a written explanation of why.

Rung 4, Novice The Project Dependency Graph.

Cluster: packages as nodes, deps as edges; DAG; cycles; topological order; upstream vs downstream

Every monorepo is a graph whether or not you draw it: each package is a node, and each declared dependency on a sibling package is a directed edge. For the repo to be buildable this graph must be a DAG, a directed acyclic graph, because a cycle (a depends on b depends on a) has no valid build order and signals tangled responsibilities that should be refactored, usually by extracting the shared piece into a third package. Reading this graph is the skill that unlocks everything above it: affected builds, task ordering, and boundary rules are all graph operations.

Two directions matter. A package's dependencies are upstream, what it needs built first. Its dependents are downstream, what breaks if it changes. Topological order is any ordering where every package comes after everything it depends on; it is the only correct order to build in, and it is what task orchestrators compute for you. Tools surface the graph directly, renders it visually, and Turborepo can print it, and learning to read it turns "the build is slow and I don't know why" into "this base library has forty dependents, so touching it rebuilds forty packages."

Handle: a rendered or printed dependency graph of a multi package repo, annotated to show one package's upstream dependencies and downstream dependents and the topological build order.

Rung 5, Intermediate Task Orchestration with Turborepo and Nx.

Cluster: task runners; task dependencies (dependsOn); inputs/outputs; pipeline config; parallelism

The package manager can run a script in every package, but it does not understand the graph, it will happily run build in a dependent before its dependency, or run everything serially. A task orchestrator (Turborepo or Nx, with Bazel waiting at the far end of scale) is a layer on top that reads the dependency graph and runs tasks in the right order with maximum safe parallelism. You describe your tasks once, in turbo.json for Turborepo, in nx.json plus project config for Nx, and the tool figures out the schedule.

The central idea is the task dependency: you declare that a package's build depends on its dependencies' build (Turborepo writes this, where means "upstream"). You also declare each task's inputs (the files and settings that affect its result) and outputs (the files it produces, like ). Those declarations do double duty: they let the orchestrator order and parallelize tasks now, and they are the exact information caching and affected detection need later. Getting inputs and outputs honest is the unglamorous work that makes everything above this rung trustworthy. Turborepo and Nx differ in philosophy, Turborepo is deliberately minimal and config light; Nx is a richer platform with plugins, generators, and project inference, but both rest on this same graph plus task config foundation.

Handle: a turbo.json or Nx pipeline config that runs build/test/lint across packages in topological order, with task dependencies and per task inputs/outputs declared.

Rung 6, Intermediate Affected and Incremental Builds from the Graph.

Cluster: affected set; git base ref; fan out from shared libs; incremental builds; why honest inputs matter

Once the orchestrator knows the graph and each task's inputs, it can answer the question that makes large monorepos viable: what actually needs to run for this change? You give it a git base ref (commonly the merge target, e.g. ), it diffs to find changed files, maps those to the packages that contain them, then walks the graph to add every downstream dependent. That set, changed packages plus everything that transitively depends on them, is the affected set, and running tasks only on it  is the difference between a CI run that takes two minutes and one that takes forty.

The fan out is asymmetric and worth internalizing: editing a leaf app affects only that app; editing a shared base library affects every package downstream of it. This is why dependency graph hygiene and small, well factored shared packages pay off, they keep the typical affected set small. "Affected" is only as correct as your task inputs: if a task's inputs omit a file it really reads, the tool may skip a package that should have rebuilt (a false negative, dangerous); if inputs are too broad, you rebuild things that didn't truly change (a false positive, merely wasteful). Incremental builds, reusing prior results for the unaffected part, depend on the same honest inputs, which is what sets up caching on the next rung.

Handle: a demonstrated affected only run against a base ref, showing that a leaf change rebuilds little and a shared library change fans out to its dependents, with the input config that makes it correct.

Rung 7, Advanced Local and Remote Build Caching.

Cluster: content hashing; cache keys; cache hit/miss; replaying outputs and logs; local vs remote cache; shared cache trust

Caching is what turns "only build what's affected" into "often build almost nothing." The orchestrator computes a cache key by hashing a task's inputs, source files, the resolved versions of its dependencies, its config, relevant environment variables, and the task command itself. If a task has run before with that exact key, the result is a cache hit: the tool restores the stored outputs (the files) and replays the captured logs instead of executing the task. A cache miss means something in the inputs changed and the task runs for real, then its result is stored under the new key. This is purely content based; nothing about timestamps or "did it run recently" enters into it.

Local caching speeds up your own machine. Remote caching (Turborepo's remote cache, Nx's remote/cloud cache) shares that store across machines, so CI can reuse what a teammate already built, and you can reuse what CI built. The leverage is enormous and so are the failure modes: an input you forgot to declare causes a wrong cache hit that serves stale output, the most insidious bug in the whole system, while an over broad input quietly destroys your hit rate. A shared cache is also a trust boundary: anything that can write to it can hand other machines arbitrary build outputs, so write access must be controlled. Correct, minimal, complete inputs are the entire game; this rung is where the input discipline from rungs 5 and 6 finally pays off.

Handle: local caching demonstrated (second run is a near instant cache hit), remote caching configured so a second machine or CI reuses artifacts, plus a written note on cache key inputs and the trust model.

Rung 8, Advanced Package Boundaries and Enforced Dependency Rules.

Cluster: internal package design; public surface/exports; Nx tags and module boundary rules; import restrictions; preventing the tangle

A monorepo with no rules trends toward a single tangled blob: any package can import any other, including reaching into another package's internal files, and within a year the dependency graph is a hairball nobody can refactor safely. Boundaries are the antidote. First, each internal package has a deliberate public surface, the entry points it exports (its exports/main), and consumers depend on that surface, not on deep internal paths. Second, you encode who may depend on whom and enforce it automatically, so violations fail in CI rather than accumulating silently.

The mechanisms are concrete. Nx provides tags and module boundary lint rules: you tag packages (, ) and write constraints like "apps may depend on features, features may not depend on other features, nothing may depend on apps." ESLint import restriction rules and TypeScript path configuration can achieve similar guards in any setup. The point is the same regardless of tool: the dependency graph is an architectural document, and enforced rules keep it legible as the repo grows from ten packages to two hundred. This is where a monorepo stops being a convenience and becomes an architecture you can defend.

Handle: an enforced boundary rule (Nx tags/constraints or equivalent lint config) that fails CI when a forbidden import is added, plus a one paragraph rationale for the layering it encodes.

Rung 9, Expert TypeScript Project References, Versioning, and Publishing.

Cluster: project references; composite; path mapping; build mode; Changesets; fixed vs independent versioning; rewriting on publish

Two advanced concerns converge here. The first is making TypeScript scale across packages. Project references let each package be its own TS project that explicitly references the packages it consumes; with composite enabled and build mode, the compiler type checks and emits in topological order and reuses prior results incrementally, the type level analogue of the build graph. Path mapping (paths in tsconfig) lets imports resolve to source during development. The gotchas are real (declaration outputs, build vs no emit, keeping references in sync), and this is precisely the kind of detail to verify against current TypeScript docs rather than recall.

The second is releasing packages. Changesets is the common JS monorepo flow: each meaningful change drops a small "changeset" file declaring which packages changed and at what semver bump; at release time the tool aggregates these into version bumps and a changelog, then publishes. The pivotal decision is fixed (lockstep) versioning, every package shares one version and bumps together, simple but noisy, versus independent versioning, where each package moves on its own, accurate but requiring the tool to track per package changes. On publish, specifiers must be rewritten to real semver ranges so external consumers get a valid package; understanding that rewrite is what keeps an internally linked repo publishable. Together, project references and Changesets are the build and release backbone of a mature monorepo.

Handle: TypeScript project references configured so types resolve and build incrementally across packages, plus a working Changesets flow that versions and (dry run) publishes, with a written fixed vs independent decision.

Rung 10, Master CI Strategy, Scaling, and When a Monorepo Is the Wrong Call.

Cluster: monorepo CI design; sharding; generators/codegen and conventions; the scaling story (Bazel, remote execution, sparse checkout); when NOT to use a monorepo; migration in both directions

At the top rung the pieces become one strategy. A monorepo CI pipeline runs only the affected set against the PR's base ref, shares a remote cache so nothing is rebuilt that any machine already built, and shards the remaining work across parallel runners to cut wall clock time. Generators/codegen (Nx generators, repo scaffolding scripts) make new packages conform to conventions automatically, correct config, boundaries, tags, and CI wiring from birth, so the repo stays consistent as it grows rather than drifting. Designing this pipeline coherently, and knowing which knob to turn when CI gets slow, is the core master level skill.

The other half of mastery is knowing the limits. The scaling story is real: as a repo reaches very large size, graph computation, install time, CI minutes, and even VCS performance start to hurt, and heavier tooling exists for it, Bazel with fine grained caching and remote execution, sparse or partial checkouts, build farms. Name these honestly without inflating them; most JS teams never need Bazel, and reaching for it early is its own mistake. And know when a monorepo is simply the wrong call: loosely coupled teams, genuinely independent release cadences, or a tooling tax that exceeds the integration benefit all argue for polyrepo or a split. A master can stand up a monorepo from nothing and recommend against one, can migrate in either direction with eyes open, and verifies every tool specific claim, flags, defaults, and especially performance numbers, against current docs instead of memory.

Handle: a written monorepo CI and scaling strategy for a concrete repo, affected + remote cache + sharding + a generator for new packages, that also states explicitly the conditions under which you would recommend NOT using a monorepo.


Part 4. What A Monorepo Is.

L01: What a Monorepo Is and the Polyrepo Tradeoff.
The decision is not about fashion, it's about coupling: a monorepo is many packages versioned together in one repo, and whether that's right for you depends entirely on how often those packages change together.

Tier: Beginner Lesson handle: A one page monorepo vs polyrepo comparison for a specific project, naming the concrete change flow difference and a recommendation with reasoning.

Intuition.

Picture a street of houses. Each house is a separate codebase, its own front door, its own address, its own set of keys, its own electrician on speed dial. You own three houses on that street: one for your web app, one for your shared UI component library, and one for your design tokens. They are all yours, and they are all separate. Life is fine until the day you decide to rename a color token.

That rename touches the design tokens house first. You make the change, cut a release, publish the new version. Then you walk down the street to the UI library house and update its dependency to the new token version. Tests pass. You cut another release, publish again. Then you walk down the street one more time to the web app house and update its dependency on the UI library. Three houses, three separate PRs, three separate publish steps, and every step is a door you have to unlock with a different key. If a reviewer catches a mistake at step two, you have to go back to step one and start the walk over again.

Now imagine a different setup: not a street, but one big house with many rooms. The design tokens live in the basement, the UI library is on the first floor, the web app is upstairs. When you rename that color token, you walk downstairs, make the change, walk upstairs, fix every callsite, and knock on your reviewer's door exactly once. One PR. One atomic commit. Either the whole thing merges or none of it does. The house is one structure, but the rooms are still rooms, you can still assign different teams to different floors, you can still deploy different parts independently.

That is the monorepo. The rooms are packages. The house is the repository. The street is the polyrepo. The renovation story, what happens when a shared thing changes, is the entire game.

What's Actually Happening.

Defining the Monorepo.

A monorepo is a single version control repository that contains multiple packages, libraries, applications, tooling, that are developed and versioned together. "Versioned together" does not necessarily mean "released at the same version number" (that's a choice you make later). It means they live in the same git history, they share a single source of truth, and changes across package boundaries are visible in one place.

The canonical folder shape looks like this:

Each subdirectory under and is its own package with its own package.json, its own name, its own declared dependencies. They are first class packages. The root package.json does not contain application logic, its job is to declare workspaces so the package manager knows these subdirectories exist and can wire them together.

This structure is not a rigid standard, you will see instead of, or a flat layout with everything at the root, but the shape above is the one you encounter most often and the one tooling like Turborepo and Nx assume by default.

Defining the Polyrepo.

A polyrepo (sometimes called "multirepo") is the default: each package lives in its own git repository. Each repo has its own CI pipeline, its own lockfile, its own release cadence. The packages are strangers to each other at the source level; they only know about each other through published npm versions.

The polyrepo is not a mistake. It is the correct default for many situations. The point is to understand what you are trading away and what you are getting.

The Load Bearing Contrast: Cross Cutting Changes.

The most revealing question to ask about any codebase organization is: what happens when a shared abstraction needs to change?

Say you maintain a monorepo with a that wraps your backend API. Every app in imports from it. You add a new required parameter to a core function. Here is the change flow:
Edit.
Fix every callsite across, in the same working tree.
Open one PR. CI runs. All three apps are tested against the new client in the same pipeline.
Reviewer sees the full picture. Merge.

Done. One atomic commit. Either all of it ships or none of it does.

Now imagine the same change across a polyrepo:
Open repo. Make the change. Open PR number 1. Get review. Merge. Publish version to npm.
Open repo. Bump to. Fix callsites. Open PR number 2. Get review. Merge.
Open repo. Same dance. PR number 3. Merge.
Open repo. Same dance. PR number 4. Merge.

Four PRs. Four review cycles. A window of time where is published but not yet integrated everywhere, if anything deploys during that window, you have a version skew problem. If the reviewer on PR number 2 spots a design flaw that requires a change in, you are back to step one.

This is not a contrived scenario. It is Tuesday in most polyrepo setups. The friction compounds: the more packages share a dependency, the more expensive cross cutting changes become.

The atomic commit is the monorepo's single most concrete advantage. Everything else follows from it.

What Monorepos Buy You.

Atomic cross package changes. As described above, the whole change, or none of it. No publish and wire dance.

Single source of truth. One git history, one place to, one place to. When something breaks, you do not have to triangulate across five repos to find which commit introduced the regression.

Shared tooling configuration. Your ESLint config, your TypeScript base config, your Prettier setup, your test runner configuration, defined once at the root, inherited everywhere. In a polyrepo you copy paste these files into every repo and then spend the next year keeping them in sync. In a monorepo you change them once.

Trivial code sharing. Adding a dependency on a local package is the same operation as adding any other dependency. There is no "publish to npm first" step for internal packages. The package manager wires local packages together directly via the workspace protocol (more on this in rung 2). The barrier to extracting shared code is low enough that people actually do it.

One dependency graph to reason about. You can see, in one place, which packages depend on which. You can answer questions like "if I change, what else might break?" without hunting across repos. This graph is the foundation for the smart incremental builds you will learn about in rungs 4 through 6.

Easier large scale refactoring. Rename a function, update every callsite, open one PR. In a polyrepo, a rename across package boundaries is a multi repo coordination problem.

What Monorepos Cost You.

Monorepos are not free. The costs are real and the tooling tax is the first one you will feel.

You must add orchestration or CI rebuilds everything. A naive CI pipeline that runs at the root on every commit will run every test in every package for every change. A one line fix to should not trigger a full build of. But without task orchestration (Turborepo, Nx), that is exactly what happens. The tooling to run only what is affected, rungs 5 and 6 of this guide, is not optional, it is load bearing.

Without boundaries, the graph rots. If any package can import from any other package without restriction, the dependency graph will become a tangle. will start importing from 's internals. will start importing from 's private helpers. You end up with a big ball of mud that happens to live in one repo. Enforcing package boundaries, rung 8 of this guide, requires deliberate effort.

Tooling tax is real. Configuring workspaces, wiring up task orchestration, setting up TypeScript project references, managing a changeset workflow, all of this takes time to learn and time to set up. For a small project with two or three packages that rarely change together, the overhead might genuinely not be worth it.

Slower git operations at scale. A very large monorepo (tens of thousands of files, hundreds of packages) will make, and slower than they would be in a single package repo. Most teams never reach the scale where this matters, but it is a real cost at the extreme end and it is why companies like Google and Meta have invested in custom source control systems. For the vast majority of teams, a standard git monorepo works fine.

IDE performance. Opening a large monorepo in an IDE can be slower than opening a small single package repo. TypeScript language server performance in particular can degrade with many packages if project references are not configured correctly (rung 9 covers this).

What Polyrepos Buy You.

The polyrepo is not just a failure mode. It has genuine advantages that are worth naming honestly.

Team independence. When a package has its own repo, the team that owns it controls its own CI, its own merge cadence, its own dependency upgrade schedule. They do not wait on other teams to merge before they can release. For genuinely independent teams with genuinely independent products, this autonomy is valuable.

Isolated blast radius. A broken build in one repo does not block other repos. A botched migration in 's repo does not halt. The isolation is real.

Independent release cadence. A library that releases once a quarter does not need to be in the same repo as an app that deploys twenty times a day. Forcing them together imposes a coordination cost that is not justified if they rarely change together.

Cleaner access control. If you want to give external contractors access to one service but not others, repo level access control is simple. In a monorepo, you need a more nuanced permissions model.

The cost of the polyrepo is the integration friction and version skew described above, plus duplicated tooling configuration, plus the coordination overhead when packages do need to change together. For loosely coupled packages that rarely touch the same abstractions, these costs are low. For tightly coupled packages that ship together, they are punishing.

The Honest Framing: Coupling.

The right question is not "monorepo or polyrepo?" The right question is: "how tightly coupled are these packages?"

Coupling, in this context, means: how often do changes to one package require changes to another? If the answer is "constantly, we rarely ship a feature in without touching ", then those packages have high coupling and a monorepo will remove friction. If the answer is "almost never, has been stable for two years and changes independently of everything else", then keeping it separate may be the right call.

You can even mix strategies. Many mature organizations keep their core product in a monorepo (tight coupling, frequent co changes) and maintain truly separate products in separate repos (different teams, different release cadences, low coupling). The monorepo vs polyrepo decision is per codebase cluster, not per organization.

Some heuristics that point toward a monorepo:
Multiple packages that share types, utilities, or UI components and change them regularly
Cross package breaking changes that happen frequently
A small to medium team where shared tooling overhead is a win
A desire for a single place to enforce code style, security policies, or dependency versions
Applications that are deployed as a unit or tested together

Some heuristics that point toward staying in separate repos:
Packages with genuinely independent release schedules and no shared code
Teams that need full autonomy over their own CI and deployment
A public open source library that should be independently consumable
Services in completely different languages or tech stacks
A genuinely huge scale where monorepo git performance becomes a concern

Dispelling Myths.

Myth: monorepo means monolith. A monolith is an architectural pattern, all code deployed as a single unit, no service boundaries. A monorepo is a repository layout. You can have a monorepo of twenty microservices, each deployed independently. You can have a monolith in a single package repo. The two axes are orthogonal. The monorepo does not decide how you deploy; it decides how you develop and version.

Myth: monorepos are only for Google scale organizations. Google, Meta, and Microsoft operate enormous monorepos, and their engineering blog posts about those repos are often the first thing people read. This creates the impression that monorepos require exotic tooling and massive infrastructure investment. In reality, the vast majority of teams that benefit from monorepos are small to medium product teams who just want atomic cross package changes and shared tooling without the complexity of a custom build system. Turborepo and Nx make the core workflow accessible without requiring you to run a build farm.

Myth: a monorepo means a shared deployment. Packages in a monorepo can be deployed entirely independently. and can have separate Dockerfile, separate CI deploy steps, separate Kubernetes configs. They share source code organization and development workflow, not deployment infrastructure.

Myth: switching to a monorepo is a free upgrade. The tooling tax is real. If you migrate a polyrepo to a monorepo without adding task orchestration and boundary enforcement, you will end up with a slower CI and a codebase that is harder to reason about than what you started with. The monorepo's benefits require work to unlock.

Myth: polyrepo means isolation. The isolation of a polyrepo is real at the git and CI level, but version skew is its own kind of coupling, a hidden dependency that only surfaces at runtime. When is on and is on, you have two versions of the same contract running in production. That is a form of tight coupling that is harder to see and harder to reason about than the explicit dependency graph in a monorepo.

The Workflow (Copy This).

Use this workflow when evaluating whether a codebase, new or existing, should be organized as a monorepo or kept as separate repos.

Step 1: List every package that is or will be in scope.

Write down every library, application, service, or tooling package. Include internal shared utilities even if they are not yet extracted. You are building a complete inventory.

Example, Next.js customer frontend, React admin panel, Node.js REST API, shared component library, shared utility functions, shared TypeScript types

Step 2: Draw the dependency edges.

For each package, ask: which other packages on your list does it depend on? Draw an arrow from dependent to dependency. You do not need a precise tool, a whiteboard sketch or a bullet list is fine.

Example:
becomes,
becomes,
becomes,
becomes,

Step 3: Identify cross cutting change patterns.

Look at your recent feature history (or think through upcoming features). For each significant feature, ask: how many packages did (or will) this feature touch simultaneously? Features that touch one package are independent. Features that touch two or more packages are cross cutting.

Example notes:
"Added dark mode": touched, 4 packages
"Added user authentication": touched, 3 packages
"Fixed a bug in utils": touched only, 1 package

Step 4: Price out the cross cutting change cost each way.

For each cross cutting change you identified, estimate the polyrepo cost: how many PRs, how many publish steps, how many review cycles, how long does the window of version skew last? Then estimate the monorepo cost: one PR, one review cycle, immediate visibility.

For the dark mode example above: in a polyrepo, that is at minimum three PRs across three repos (tokens becomes publish, ui becomes update + publish, apps becomes update), plus coordination to ensure the apps do not deploy in a broken intermediate state. In a monorepo, it is one PR.

Step 5: Assess team coupling.

Are the teams that own these packages the same team, or genuinely different teams with different priorities and schedules? The more teams overlap in their work, the more a monorepo helps. The more teams work in complete isolation from each other, the more the polyrepo's independence pays off.

Step 6: Make the call and write the recommendation.

State your conclusion and the one or two strongest reasons for it. Avoid hedging excessively, a concrete recommendation is more useful than a list of tradeoffs with no conclusion. Then fill out the artifact template below.

Produce the Artifact.

Fill in this comparison table for your specific project. Be concrete, replace the example text with your actual packages, your actual change patterns, your actual team structure. The recommendation paragraph at the bottom should be one to three sentences: state the conclusion, state the primary reason, state the main risk to watch.

Pitfalls.

Pitfall 1: Conflating Monorepo with Monolith

The tell: you hear "we don't want a monolith" as the reason not to try a monorepo, or you hear "we're moving to a monorepo" as if it implies merging all services into one deployable unit.

Fix: repeat the distinction until it sticks. Monolith is an architectural decision about deployment boundaries. Monorepo is a source control decision about where code lives. They are independent axes. A monorepo of ten independently deployed microservices is not a monolith. A single package repo that contains a god service is a monolith. Sketch the two axes on a whiteboard if the team keeps conflating them.

Pitfall 2: Choosing by Fashion, Not Coupling

The tell: the reason given for adopting a monorepo is "it's what everyone is doing" or "we saw a talk about it at a conference," not a specific coupling problem the team is experiencing. Or the reason given for avoiding a monorepo is "big companies use monorepos and we're not big enough," not a specific independence need.

Fix: always anchor the decision to a concrete change flow scenario. Ask: "Tell me about the last time a change in a shared library required updates in multiple apps. How long did that take? How many PRs?" If the team struggles to name such a scenario because cross package changes are rare, a monorepo may not pay for itself. If they immediately have three stories of painful cross repo coordination, the case is already made.

Pitfall 3: Assuming a Monorepo Is Free

The tell: a team migrates all their repos into a single repo and then discovers that CI now takes three times as long (because everything runs on every commit), that node modules is confusing (because hoisting behaves differently), and that no one knows which packages depend on which.

Fix: treat the monorepo setup as a project, not a migration. Task orchestration (rung 5), affected only builds (rung 6), and boundary enforcement (rung 8) are not optional polish, they are what makes the monorepo viable at any scale beyond two or three packages. Budget time to set them up. The canonical tooling (Turborepo, Nx) is well documented and the setup is not prohibitive, but it does not happen for free.

Pitfall 4: Assuming Polyrepo Isolation Is Free

The tell: a team cites "isolation" as the reason to stay in separate repos, but they have not accounted for the coordination overhead of cross package changes, the drift in tooling configuration across repos, or the version skew between packages that all consume the same internal library at different versions.

Fix: measure the actual integration friction. Count the PRs. Count the times a bug was introduced because was consuming a library at a version that had a known issue that had been fixed in the latest version, which was already on. The isolation of the polyrepo protects you from other people's broken builds; it does not protect you from your own versioning mistakes.

Pitfall 5: Moving All Repos Into a Monorepo When Only Some Are Coupled

The tell: an organization decides "we're a monorepo shop now" and migrates every repo they own into a single monorepo, including the legacy reporting tool nobody touches, the external facing documentation site, and the experimental side project one engineer is exploring.

Fix: scope the monorepo to the packages that actually belong together. The decision criterion is coupling, not organizational tidiness. Packages that are genuinely independent, different teams, different tech stacks, different release cadences, no shared code, do not belong in the same monorepo just because they belong to the same company. Keep the tightly coupled cluster together; let the independent packages stay independent.

Pitfall 6: Not Communicating the New Mental Model to the Team

The tell: the repo is set up correctly, the tooling is configured, but developers continue to think of packages as independent units. They forget to update callsites when changing a shared interface. They open PRs that change a shared package without checking what else uses it. They try to internal packages as if they need to release them before using them.

Fix: write and share a short team guide, literally the artifact produced by this lesson, that explains the change flow, the package layout, and the new assumptions. The mental model shift from polyrepo to monorepo is not obvious. Developers who have spent years in a polyrepo will reach for polyrepo instincts. Explicit documentation of the new workflow, shared at the time of migration, closes the gap faster than hoping people will figure it out from the folder structure.

Terms Used.

atomic commit: A single git commit (and by extension, a single PR) that contains all the changes required for a complete, consistent update, including changes across multiple packages. Nothing is left in a broken intermediate state.

blast radius: The scope of damage when something goes wrong, a broken build, a bad deploy, a botched migration. In a polyrepo, the blast radius of a broken CI pipeline is limited to one repo. In a monorepo, it can be broader if not managed with per package task configuration.

coupling: The degree to which changes in one package require corresponding changes in another. High coupling means packages frequently change together. Low coupling means they rarely need to.

dependency graph: The directed graph of which packages depend on which. Each package is a node; each dependency relationship is an edge pointing from the dependent to the dependency. In a monorepo, this graph is visible in one place.

lockfile: A file generated by the package manager (e.g., yarn.lock) that records the exact resolved versions of all dependencies. A monorepo has one lockfile at the root, shared across all packages, ensuring every package in the repo uses consistent dependency versions.

monorepo: A single version control repository containing multiple packages, libraries, applications, tooling, that are developed and versioned together. Distinguished from a monolith by being a repository layout choice, not an architectural choice about deployment.

monolith: An architectural pattern in which all application code is deployed as a single unit. Orthogonal to monorepo, a monolith can live in a single package repo or in a monorepo; a monorepo can contain many independently deployed services.

package: A discrete unit of code with its own package.json, its own name, and its own declared dependencies. The fundamental building block of a monorepo.

polyrepo: An organization strategy in which each package or service has its own independent git repository, its own CI pipeline, its own release cadence, and its own lockfile.

release cadence: How frequently a package is versioned and published. A package that releases daily has a fast release cadence; a package that releases once a quarter has a slow one. Packages with incompatible release cadences are one signal that a polyrepo may be appropriate.

root package.json: The package.json at the root of a monorepo. Its primary job is to declare the workspaces field so the package manager knows which subdirectories contain packages. It typically does not contain application logic.

single root lockfile: The one lockfile that lives at the root of a monorepo and covers all packages in all workspaces. This is one of the concrete benefits of a monorepo, dependency resolution is consistent across the entire project.

source of truth: The canonical location where a piece of information is stored and authoritative. In a monorepo, the git history is the single source of truth for the entire project's evolution. In a polyrepo, source of truth is distributed across multiple repos.

tooling tax: The overhead cost, in setup time, learning curve, and ongoing maintenance, of the tools required to make a monorepo work well. Includes task orchestration, workspace configuration, boundary enforcement, and TypeScript project references.

version skew: The condition where different consumers of a shared package are using different versions of it, and those versions have diverged in behavior. A common hazard in polyrepos where cross package upgrades happen asynchronously.

workspace: In the context of package managers (npm, Yarn, pnpm), a workspace is a package directory declared in the root package.json that the package manager treats as a local, linkable package. Workspaces enable local package linking without publishing to a registry.

workspace: protocol: A dependency version specifier (e.g., ) that tells pnpm (and Yarn) to resolve this dependency from the local workspace rather than from the npm registry. The concrete mechanism that enables local package linking in a monorepo. Covered in depth in rung 2.

Going Deeper.

Read:
The Turborepo documentation's "Why Turborepo?" page gives a concrete overview of the monorepo value proposition from the perspective of its authors, grounded in real workflow problems.
The Nx documentation's "Mental Models" section covers the dependency graph concept you will need in rung 4.
The pnpm documentation on workspaces is short and precise, worth reading before rung 2.

Practice:
Clone or create a repository with two or three related packages (even toy ones, a shared utils library and two apps that use it is enough). Put them in the canonical + shape. Install dependencies from the root. Observe the folder structure. You don't need Turborepo or Nx yet, just feel the shape.
Find a recent feature in a codebase you work on that required changes in more than one package or service. Walk through how that change would have played out in a monorepo vs how it actually played out in your current setup. Fill out the artifact template for your real project.

Bridge to Rung 2:
This lesson used the term "versioned together" loosely. Rung 2 makes it precise. The mechanism that enables a monorepo to wire local packages together without publishing to npm is the package manager's workspaces field, a declaration in the root package.json that tells the package manager about your packages' directories, and the protocol that lets one package declare a dependency on another local package. Without workspaces, you have a folder full of packages; with workspaces, you have a monorepo. Rung 2 walks through the setup step by step.


Part 5. Workspaces And Node Modules.

L02, Package Manager Workspaces and the Single Install.
The ergonomic foundation: Declare workspaces once, install the whole repo from the root, and let local packages link to each other straight from disk, no publish step, no version bumping, no drift.

Tier: Beginner Lesson handle: A two package workspace where depends on via the protocol, installed from the root with one command and one root lockfile.

Intuition.

Imagine you are feeding a large household. Five people live under the same roof, each with their own dietary preferences, one needs gluten free pasta, another drinks oat milk, a third eats a lot of eggs. You could send each person to the grocery store individually, and each would come back with their own bags, their own receipts, and inevitably some things in duplicate. The eggs would be bought three times. The olive oil would appear in five cupboards in five different brands. Nobody would be able to see what was already in stock.

Or you could sit down together on Sunday evening, write one household shopping list, and do a single run. One cart, one receipt, one place to look when you wonder whether there is enough butter. The whole house runs from one pantry, and everybody eats.

That is exactly what package manager workspaces do for a monorepo.

Without workspaces, each package in your repo is its own island. You cd into it, run, get a node modules folder, and repeat for every other package. The packages do not know about each other. When needs, you either publish ui to a registry and install it like an external package, meaning every time you change a button component you have to bump a version, publish, and re install, or you manually run, a process that is fragile, does not survive clean installs, and confuses everyone.

Workspaces eliminate all of that. You tell the package manager: "these directories each have a package.json; treat them as a single coordinated project." One install from the repo root resolves every dependency for every package simultaneously. One lockfile at the root pins the exact version of every external package used anywhere. And when declares as a dependency, the package manager links it directly from disk, no registry involved, no version to bump, no lag between "I changed the button" and "web sees the change."

That is the ergonomic core of a monorepo, and it is entirely delivered by the workspaces feature. Everything else, task orchestration, affected builds, remote caching, boundary enforcement, is built on top of this foundation.

What's actually happening.

Declaring workspaces.

The first thing you need is a root package.json that tells the package manager which directories contain packages. The exact syntax differs slightly by tool.

npm and Yarn Classic (v1) both use a workspaces array in the root package.json:

The entries are glob patterns. means "every immediate subdirectory of that contains a package.json." The field is important, it prevents you from accidentally publishing the root package itself to a registry, since the root is just scaffolding, not a real package.

pnpm separates the workspace declaration from the root package.json entirely and uses a dedicated file at the repo root called:

The root package.json still exists in a pnpm monorepo, it holds root level scripts and devDependencies, but the workspace membership list lives in this YAML file. This is a deliberate design choice by pnpm: it keeps workspace configuration explicit and separate.

Yarn Berry (v2+) uses the same workspaces array syntax as Yarn Classic, but the underlying machinery is quite different. Yarn Berry can operate in a "Plug'n'Play" mode that does not write a node modules folder at all, and its workspace behavior reflects that. For this lesson, the declaration syntax is what matters; the deeper differences are a rung 3 topic.

In all cases the concept is the same: you register glob patterns, the package manager discovers every matching directory, reads its package.json, and registers it as a workspace package.

What "one install" actually does.

When you run (or, or ) from the repo root, the package manager does not just install the root's dependencies. It walks every workspace package it discovered, collects all of their dependencies, and resolves the entire combined dependency graph in one pass.

The result is a single (npm), yarn.lock (Yarn), or (pnpm) at the repo root. That lockfile is the source of truth for every exact version of every external package used anywhere in the monorepo. You commit this lockfile. Every developer who clones the repo and runs install gets identical versions. Your CI pipeline gets identical versions. There is no per package lockfile floating around in that could drift from what uses.

This single lockfile property is one of the most practically valuable things workspaces give you. In a polyrepo, version drift between repos is a slow moving disaster: uses React 18.2.0 and was last published against React 17. They work today but will quietly diverge over months. In a monorepo with workspaces, there is one lockfile, one React version, one decision.

Local linking: the magic of packages knowing each other.

This is the part that usually surprises people most when they first try workspaces.

Suppose lists as a dependency:

When you run install from the root, the package manager does not go to npm (or any other registry) to find a package called ui. It sees the protocol prefix and knows: "this is a local workspace package, not a remote one." It then looks through the registered workspace packages, finds the one whose name field in its package.json is, and links it directly from disk.

What "links from disk" means at the filesystem level differs between package managers, again, rung 3 covers the details, but the observable effect is the same: when your code in writes, Node's module resolution finds the actual source files in. Not a copy. Not a cached tarball. The real files, live, on your disk.

This is the ergonomic win that makes working in a monorepo feel fundamentally different from working across separate repos. You open, fix the padding, save the file, and the change is immediately present in 's next build or dev server reload. No publish. No version bump. No waiting. The feedback loop collapses to zero.

The workspace: protocol in depth.

The protocol is the explicit way to declare "I want the local copy of this package, not any registry version." It is supported by pnpm natively and by Yarn Berry; npm workspaces achieve the same local linking behavior differently (it matches by package name automatically when the workspace is registered, without a special protocol prefix, you just write a version like or and npm resolves it locally if the name matches a workspace).

The version specifier after carries meaning, use whatever version the local package currently declares. This is the most common choice. It means "I always want the live local copy, and I don't care about locking to a specific semver range.", use the local copy now, but when the package is eventually published to a registry (via a tool like Changesets, covered in rung 9), rewrite this dependency to a semver range based on the package's actual version at publish time., same idea, but rewrite to at publish time., pin to an exact version locally; rewrite to that exact version at publish time.

For most monorepos where you are building applications (not publishing packages to npm), is what you want. You do not publish anywhere; it is a private internal package. and are more useful for library monorepos where packages are published and consumed externally.

When a tool like Changesets prepares a publish, it rewrites all references to real semver ranges before pushing to the registry. This rewriting step is why the prefix exists as a distinct protocol, it is a marker the tooling can find and transform at publish time, while during development it means "local please."

Where dependencies belong: root vs package level.

A common early confusion in monorepos is deciding whether a dependency should live in the root package.json or in the individual package's package.json. The rule is simpler than it first appears.

Root package.json is for shared development tooling, things that need to work across the whole repo but are not shipped as part of any individual package. Good candidates: TypeScript (if you run tsc from the root), ESLint, Prettier, your test runner configuration, Turborepo, Nx, or any other orchestration tool. These are devDependencies of the repo itself.

Individual package's package.json is for everything that package actually needs, its runtime dependencies, its build specific tools, and its peer dependencies. If uses React, React belongs in. If uses Next.js, Next.js belongs in.

The temptation is to hoist everything to the root because "it's simpler." Resist this. When declares its own react dependency, it is self documenting: anyone reading can see exactly what it needs. When dependencies are silently hoisted to the root, individual packages develop phantom dependencies, they use things that were never declared in their own manifests and only work because of the accident of the flat node modules layout. Rung 3 explores phantom dependencies in depth. For now, the operating principle is: runtime and peer dependencies belong to the package that uses them; shared dev tooling belongs at the root.

There is a practical gray area with devDependencies that are used identically across every package, a shared ESLint config, for instance. Those are often reasonable to put at the root. But when in doubt, declare it in the package that needs it. Explicitness is cheaper than phantom dep debugging.

Running scripts across packages.

With workspaces in place, you can run scripts without cd ing into each package manually.

npm lets you target a specific workspace:

And run a script recursively across all workspaces:

The flag means "skip packages that don't have this script defined", useful when not every package has a build script.

pnpm uses a (recursive) flag or the flag:

Yarn Berry has for recursive runs.

These commands work, but they are deliberately naive: they run in some order, with no awareness of which packages depend on which. If depends on, you need ui built before web. Naive recursive runs do not guarantee that. They may run in alphabetical order, or parallel without dependency awareness, and you will get stale builds.

This is why rung 5 exists. Turborepo and Nx are task orchestrators that understand the dependency graph and run tasks in the right topological order with caching. The recursive workspace commands are the "this works for now" tool; the orchestrator is the "this works at scale" tool. For a two package workspace you are just learning on, recursive scripts are fine. For a repo with fifty packages, you need the orchestrator.

A brief honest survey of the tools.

All three major package managers support workspaces and deliver the same fundamental capability. Here is what distinguishes them at the level that matters for this lesson:

npm workspaces (npm v7+) are built into npm itself, no extra install needed. Local linking uses symlinks from pointing to. npm does not use a protocol prefix, instead, when it sees a dependency name that matches a registered workspace package, it resolves it locally regardless of the version specifier. This is convenient but slightly less explicit than pnpm's protocol prefix. The lockfile is.

Yarn Classic (v1) workspaces work similarly to npm. They use a workspaces array in the root package.json, symlink local packages into the root node modules, and hoist as aggressively as possible. Yarn Classic is in maintenance mode; new projects should not start with it, but many existing repos still use it. The lockfile is yarn.lock.

Yarn Berry (v2+) supports workspaces and adds optional Plug'n'Play mode (no node modules at all), patches, and other advanced features. The protocol is supported. Configuration lives in. Berry is a significant departure from Classic and can require extra setup for tools that assume node modules exists.

pnpm workspaces use, the protocol, and a fundamentally different node modules layout, a content addressed store with symlinks, rather than a flat hoisted folder. This stricter layout prevents phantom dependencies by default: a package can only import what it has explicitly declared. This is generally considered the safest approach for monorepos and is why pnpm has become the default choice in many new monorepos. The lockfile is.

The differences in node modules layout are consequential enough that they get their own lesson (rung 3). For now: all three work. pnpm is stricter and safer; npm is the path of least friction if you are already on npm; Yarn Berry is powerful but has the steepest setup curve.

You may also encounter Corepack, a Node.js built in tool for managing which version of which package manager a repo should use. A repo can declare in its root package.json, and Corepack will enforce that developers use exactly that version. It prevents the "you're on npm 8 and I'm on pnpm 8 and nobody knows which lockfile to trust" problem. For a new monorepo, enabling Corepack is a good hygiene step.

The workflow (copy this).

This is the exact sequence for scaffolding the two package workspace you will produce as this lesson's artifact.

Step 1: Create the directory structure.

From your terminal:

Step 2: Write the root package.json.

Create:

If you are using pnpm, also create:

And your root package.json for pnpm does not need the workspaces field, though having it there is harmless.

Step 3: Write the ui package.

Create:

Create:

Step 4: Write the web app.

Create. Use the workspace protocol for the ui dependency:

(If you are on npm without pnpm, write, npm will resolve it locally because "ui" matches a workspace package name.)

Create:

Step 5: Run the single root install.

From:

You will see the package manager discover both workspace packages, resolve their dependencies (none yet, in this minimal example), link ui into 's accessible modules, and write a single lockfile at the repo root.

Step 6: Verify the link.

Or add a start script to and run it. You should see, served from your local with no registry involved.

Step 7: Test the zero publish edit loop.

Edit, change the greeting string. Re run step 6 without doing anything else. The change appears immediately. No version bump. No publish. No install. This is the payoff.

Produce the artifact.

Here is the annotated file tree and the two key package.json snippets that constitute this lesson's artifact. This is the thing you should be able to produce from memory by the time you move to rung 3.

Root package.json (npm / Yarn Classic):

Root package.json (pnpm, workspaces field optional):

pnpm workspace.yaml (pnpm only):

packages/ui/package.json:

apps/web/package.json:

The one install command (run from repo root):

What this gives you:
One lockfile at the root.
linked live into 's module resolution.
Edits to ui are immediately visible to web.
No registry, no publish, no version management needed during development.

Pitfalls.

Pitfall 1: The glob does not match your package directory.

The tell: You add a new package at, run install from the root, and the package is not recognized. Trying to depend on it with fails with a resolution error like "No matching version found for linter."

Fix: Check your workspaces array (or ) and confirm that the new directory is covered by one of your glob patterns. covers but not. Either add a entry or move the package to a covered directory. After updating the config, re run install from the root so the package manager re discovers workspace members.

Pitfall 2: Multiple lockfiles (multiple package managers fighting).

The tell: Your repo root has and a developer on your team has. Or you find a yarn.lock inside. CI breaks intermittently because different teammates are installing with different tools against different lockfiles.

Fix: Commit to exactly one package manager for the entire repo and enforce it. Use Corepack: add (or the npm/yarn equivalent) to the root package.json. Corepack will throw an error if someone tries to run a different package manager in that repo. Delete all rogue lockfiles from subdirectories. Add a or CI check that fails if a second lockfile appears.

Never run inside a subdirectory of a pnpm workspace, or vice versa. Per package installs create their own node modules and their own lockfile, fragmenting the single install model entirely.

Pitfall 3: Using a registry version instead of workspace: for a local dep.

The tell: works fine in development but fails in CI with "Cannot find module 'ui'", because CI installs fresh and the registry has no package named ui, or has an old version. Or worse: CI installs a stale published version of ui while your local machine uses the live local one, and bugs only reproduce on one side.

Fix: Always use (or the npm equivalent local resolution) for dependencies on packages that live inside the repo. Never publish a package to the registry and then depend on the registry version from within the same monorepo, that creates a split brain where local development and CI see different code. If you see a plain semver range like pointing to an internal package, change it to and re install.

Pitfall 4: Putting runtime dependencies at the root.

The tell: works fine in the monorepo but fails when someone installs it as an external package because react is not listed as a dependency or peer dependency in. Or you have a subtle version mismatch because the root package.json has and a new package you added needs, but it never declared that and just used the root version silently.

Fix: Each package should declare every runtime dependency it actually uses in its own package.json. The root is for monorepo wide development tooling only. If you are unsure whether something belongs at the root or in a package, ask: "if I extracted this package into its own repo tomorrow, would it still work?" If the answer is no because it relies on a root level dep, the dep belongs in the package.

Pitfall 5: Forgetting private: true on the root.

The tell: You run a publish command (a CI step, a Changesets release, etc.) and the pipeline tries to publish the root package.json to npm. It fails with an authentication error or, worse, actually publishes a malformed root package.

Fix: Add to the root package.json. This field explicitly tells npm (and any tool that respects the npm convention) that this package is not meant to be published. It is a one line safeguard. Similarly, add to any workspace package that is internal only and should never be published (most packages, and sometimes packages that are pure internal utilities).

Pitfall 6: Running install inside a workspace package directory.

The tell: A developer cds into and runs to add a dependency. This creates a node modules folder inside and potentially a second lockfile there. Now has its own private node modules that shadows the root one. Other packages cannot see lodash unless they also install it. The single install model is broken.

Fix: Always run dependency management commands from the repo root. To add a dependency to a specific workspace package, use the workspace flag from the root:

These commands add the dependency to the correct package.json and update the root lockfile without creating any per package node modules. If you find a stale node modules inside a workspace package, delete it and re run the root install.

Terms used.

workspace, A package within a monorepo that has been registered with the package manager via the workspaces configuration. The package manager treats it as part of a coordinated multi package project rather than a standalone installable.

workspaces field, The array in a root package.json (npm, Yarn) that lists glob patterns identifying which subdirectories are workspace packages.

pnpm workspace.yaml, The dedicated configuration file pnpm uses to declare workspace membership via glob patterns. Equivalent to the workspaces field for npm/Yarn but kept in its own file.

root package.json, The package.json at the top level of the monorepo (not inside any individual package). It declares workspace membership, root level scripts, and shared dev tooling dependencies.

lockfile, A generated file (, or yarn.lock) that records the exact resolved versions of every installed dependency. Committed to version control so all installs are reproducible.

single root lockfile, The pattern in workspaces where one lockfile at the repo root governs the resolved versions of all dependencies across all workspace packages, rather than one per package.

workspace: protocol, A dependency version prefix  that tells the package manager to resolve the dependency from a local workspace package rather than downloading it from a registry.

local linking, The package manager mechanism by which a workspace dependency is wired to the actual files of the local package (via symlink or equivalent), so changes to the source are immediately visible to consumers without a publish step.

npm workspaces, The workspace feature built into npm v7 and later, enabled via the workspaces array in root package.json.

pnpm workspaces, pnpm's workspace feature, configured via, using a strict symlinked node modules layout.

yarn workspaces, Yarn's workspace feature, available in both Classic (v1) and Berry (v2+), configured via the workspaces array in root package.json.

Corepack, A Node.js built in tool for enforcing which package manager and version a project uses, declared via the field in root package.json.

node modules, The directory where a package manager installs resolved dependencies so that Node.js module resolution can find them.

devDependencies, Dependencies needed only during development or build time, not at runtime. In a monorepo, shared dev tooling (TypeScript, ESLint, test runners) is typically placed as devDependencies in the root package.json.

private package, A workspace package marked with in its package.json, signaling that it should not be published to a registry. Used for application packages and internal utilities.

registry, A package hosting service (npm registry, GitHub Packages, private Artifactory, etc.) where published packages can be downloaded by name and version.

monorepo, A single version controlled repository containing multiple distinct packages or applications.

polyrepo, A development model where each package or application lives in its own separate repository.

Going deeper.

Read.
The official docs for each package manager's workspace feature are the ground truth for current syntax: the npm docs section on workspaces, pnpm's workspace guide, and the Yarn workspace documentation. They are all short and worth reading in full once, the concepts transfer, only the syntax and strictness vary.
The package.json spec's exports field is worth a glance now, even if you will not use it immediately. When grows beyond a single entry point, the exports field controls exactly what external consumers can import. It is how you graduate from to a properly bounded public surface.

Practice.
Add a third package to your two package workspace, a with a pure function, and make both and depend on it. Run the root install and confirm all three links are live.
Deliberately break the workspace glob (rename to without updating the config) and observe what error the package manager produces. Then fix it. Understanding the failure mode makes the fix instinctive.
Try running from the repo root and observe how the root lockfile updates while only gets the new dependency.

Bridge to rung 3.

After this lesson you understand what workspaces declare and what a single root install produces. What you do not yet understand is what the installed result looks like on disk, and why it matters enormously.

When the package manager installs your workspace and links, where exactly does that link live? If you look inside, what do you see? For npm and Yarn Classic the answer involves hoisting: every package's dependencies get merged into one flat node modules folder at the root. That flattening has a dark side, phantom dependencies, where a package can import something it never declared because a sibling package happened to install it. pnpm's symlinked layout exists specifically to prevent this.

Rung 3 takes you inside node modules. You will learn why the same import statement succeeds in npm and silently fails in pnpm, and why that failure in pnpm is actually a feature. That knowledge makes you a much more effective workspace debugger, and it sets up the graph reasoning in rung 4.


Part 6. The Node Modules Model.

L03: The node modules Model: Hoisting, Phantoms, and Symlinks.
The supply closet trap: Hoisting shares one copy of a dependency across every package in your repo, and quietly lets you import packages you never declared.

Tier: Novice Lesson handle: A demonstration of a phantom dependency: code importing an undeclared package, working under a hoisting layout and failing under pnpm's strict layout, with a written explanation of why each behaves the way it does.

Intuition.

Picture a large office building. On the ground floor there is a supply closet. It holds pens, staplers, printer paper, sticky notes, and a box of specialty markers that the design team ordered for a specific project. Every employee in the building, regardless of which floor they work on, regardless of which department they belong to, can walk downstairs, open that closet, and take what they need.

Most of the time this is convenient. Nobody duplicates a stapler on every floor. The pens stay stocked in one place. If the company orders a new brand of paper, they update the single closet and everyone immediately has the new paper.

But one day a developer on the fifth floor grabs those specialty markers. They're not on any requisition list for the fifth floor, they were ordered for design, but they were sitting right there in the shared closet, so why not? The fifth floor's work starts depending on those markers. Then the design team finishes their project, removes the specialty markers from the supply order, and on Monday morning the fifth floor developer opens the closet and finds them gone. Their work breaks. Nobody on the fifth floor even knew they were using design's markers.

That is a phantom dependency. The supply closet is the hoisted node modules folder. The specialty markers are a package that some other package in your repo declared but you did not. Hoisting made it reachable. A future deduplication, a package manager upgrade, or publishing your package standalone removes the floor beneath you.

This lesson explains exactly why that happens, what the directory layout looks like when it does, and how pnpm's alternative layout catches the problem at development time instead of in a broken CI run six months later.

What's Actually Happening.

Module Resolution: The Staircase Walk.

Before we can talk about hoisting, we need to be precise about how Node.js resolves a require or import. When your code does this:

Node does not look in a global registry. It does not read your package.json. It walks up the filesystem. Starting from the file that contains the import, it looks for a directory at the current level. If it does not find one, it moves up one directory and looks again. It keeps walking up until it either finds the package or reaches the filesystem root and throws MODULE NOT FOUND.

This is the staircase. Every step up is another directory level. The rule is simple, deterministic, and has been this way since the beginning of Node. It is also the mechanism that makes hoisting work, and the mechanism that phantom dependencies exploit.

The staircase walk is the same algorithm either way, hoisting just decides whether a root level landing has the package waiting.

In a non monorepo project, there is only one node modules at the project root. The staircase has one step. No interesting behavior emerges. In a monorepo, you have many packages nested inside subdirectories, and the staircase now has multiple landings where node modules folders might (or might not) live.

The Flat / Hoisted Layout.

When you run (or with classic Yarn) at the root of a monorepo, the package manager reads every workspace's package.json and builds a single resolved dependency graph. Then it places packages into node modules.

The strategy npm and classic Yarn use is called hoisting. The algorithm tries to lift as many packages as possible to the root node modules. A package gets hoisted to the root if doing so does not conflict with a different version required elsewhere. If two workspaces need incompatible versions of the same package, one version lives at the root and the other gets a local node modules inside the workspace that needs it.

The result is a flat node modules layout: the root node modules contains a large, flat collection of packages from everywhere in the repo, plus your own workspace packages (symlinked in so they can be imported by name).

Notice semver in that list. It is a transitive dependency, some package that or depends on declared semver in its own package.json. Hoisting pulled it to the root. Now semver is sitting in the shared closet.

If does, the staircase walk goes, does not exist., does not exist (no packages level node modules)., found. Import succeeds.

The import resolves. The code runs. Nobody is warned. semver is not listed in 's package.json at all.

That is a phantom dependency.

Why Phantoms Are the Classic Monorepo "Works Here, Fails There" Bug.

The phantom dependency resolves in your monorepo because hoisting made the package reachable. But now consider what happens in each of these situations:

Situation 1: You publish as a standalone npm package. Consumers install it in their own project. Their node modules does not have semver hoisted from some unrelated transitive dep. The import fails. Your published package is broken in a way your local development never showed.

Situation 2: The transitive dep that declared semver upgrades. It switches from semver to a different parsing library. Now semver is no longer in the resolved graph at all. It disappears from node modules on the next install. Every phantom importer breaks simultaneously.

Situation 3: You upgrade your package manager or change hoisting settings. Different package managers and different versions of the same package manager make different hoisting decisions. A package that was reliably hoisted to the root might now stay local to one workspace. Same effect: phantom importers break.

The blast radius of phantom dependencies is the entire repo. When hoisting changes, and it will, because it is an implementation detail you do not control, every package that was silently relying on a hoisted transitive dep breaks at once. In a large monorepo, that might be dozens of packages across multiple teams, all failing with MODULE NOT FOUND errors that look unrelated to any change anybody made.

pnpm's Alternative: The Symlinked Layout and the Virtual Store.

pnpm takes a fundamentally different approach. Its goal is strict isolation: a package can only import what it explicitly declared in its own package.json.

pnpm achieves this with two mechanisms working together.

The content addressable store. Every package version that pnpm downloads is stored once, in a global content addressable store (typically somewhere in your home directory). The actual files live there, deduplicated by content hash. Nothing about this is specific to your monorepo, it is a machine wide cache.

The virtual store. Inside your project's node modules, pnpm creates a directory. This is the virtual store: a flat list of every resolved package in the project, each at a path that encodes its version. The real files live in the global store; entries are hard links (or copies on systems that do not support hard links) pointing into it.

Per package symlinked node modules. Here is the key part. For each workspace package, pnpm creates a node modules directory inside that package containing only the packages the workspace declared in its own package.json. Each entry in this local node modules is a symlink into, not a copy.

semver appears in the virtual store because some transitive dep needs it. But does not have a symlink to it in. When the staircase walk runs from inside, does not exist (no symlink was created)., does not exist., does not exist (the root node modules only has the folder and workspace symlinks; individual packages are not hoisted there).

MODULE NOT FOUND. The phantom dependency fails to resolve immediately, in development, on the developer's own machine, not in a broken prod deploy six months later.

This is the entire value proposition: phantom dependencies become visible the moment you try to use them, not the moment hoisting decisions happen to change.

The Spectrum: Fully Hoisted to Strictly Isolated.

Hoisting behavior is not a binary switch between npm and pnpm. It is a spectrum, and teams sit at different points on it for real reasons.

Fully hoisted (npm/classic Yarn defaults). All packages are lifted to the root as much as possible. Maximum reuse, maximum phantom dependency risk. This is the default you get without configuration.

Public hoist patterns (pnpm's escape hatch). pnpm's setting in lets you name specific packages that should be hoisted to the root node modules despite pnpm's strict philosophy. The most common use case is tooling that uses require from root patterns, certain linters, build tools, and IDE plugins that expect to find packages at the root. You pay for this with reduced strictness for those specific packages only.

Strict isolated (pnpm default, no public hoisting). Nothing at the root except workspace symlinks and the virtual store. Maximum phantom dependency protection. Some older tooling breaks until you add it to the public hoist list.

(pnpm's compatibility mode). If you set in, pnpm installs packages in the flat layout just like npm, abandoning strict isolation. You keep pnpm's performance and lockfile format but lose the phantom dependency protection. This is the escape hatch when strictness causes more pain than it prevents, and it is a legitimate choice, especially when migrating a large existing monorepo incrementally.

When you read about teams choosing package managers, this spectrum is often what the conversation is really about. npm and Yarn users are somewhere in the fully hoisted to partial hoisting range. pnpm users are choosing where on the strictness dial they want to sit, and most production monorepos using pnpm end up with a small but real public hoist pattern list for tooling compatibility.

The Single Root Lockfile, Again.

Rung 2 introduced the single root lockfile; it deserves one more note here because it interacts directly with hoisting. The lockfile records the fully resolved dependency graph for every package in the repo: every version, every transitive dep, every peer dep resolution. It is what makes the install reproducible.

The lockfile is also what makes hoisting decisions reproducible. When another developer installs, or when CI installs, they get the identical resolved graph and therefore the identical set of hoisted packages. This means your phantom dependencies are at least consistent, every developer in the repo has the same closet contents. The risk is not "works on my machine but not yours." The risk is "works in the monorepo but fails when published standalone" or "works until the lockfile is regenerated after a dep upgrade." Those failure modes are harder to catch and often harder to debug.

The Workflow (Copy This).

This is the hands on workflow for observing phantom dependencies in practice. You will create a minimal monorepo, demonstrate the phantom, and fix it.

Step 1: Create the workspace structure.

Step 2: Write the root package.json (npm workspaces).

Step 3: Write the reporter package.json, deliberately NOT declaring a dep it will use.

chalk at version 5.x depends internally on nothing unusual, but the exact transitive picture depends on the version. For the purposes of this exercise, chalk itself is the package we want to import correctly, and we will fabricate the phantom by declaring a transitive dep of something else. In a real project you would discover the phantom by noticing an import of a package not in your own package.json. For this walkthrough, the pattern is what matters, replace the specifics with whatever package you observe being hoisted in your own environment.

Step 4: Write the source file that imports an undeclared package.

In:

Step 5: Install with npm and run it.

If semver was hoisted (because some transitive dep of chalk or any workspace dep declared it), the import resolves and you see printed. If it was not hoisted, you see MODULE NOT FOUND. The point is that the resolution succeeds or fails based on what npm decided to hoist, not based on what you declared.

Step 6: Inspect the layout.

If semver appears, it was hoisted. That is the closet being open to you.

Step 7: Switch to pnpm and watch the failure.

Delete node modules and. Add a:

Update root package.json to remove the workspaces field (pnpm uses the yaml file). Then:

You should now see. pnpm did not create a symlink for semver in because never declared it. The staircase walk finds nothing.

Step 8: Fix the phantom dependency.

Add the missing declaration to:

Run again. pnpm now creates the symlink. Your import works. More importantly, it works for the right reason: you declared it, so you own it, so it will follow you when this package is published or when transitive deps change.

Step 9: Write the explanation (this is your artifact, see next section).

Produce the Artifact.

Your artifact is three parts in a single file: the failing import, the fix, and a written explanation. Create:

js
import semver from 'semver';

json
"semver": " 7.5.0"

That file, plus the package.json before and after, is your artifact. You have made the invisible visible and fixed it.

Pitfalls.

Pitfall 1: "It imports fine", The False Positive Test

The tell: You wrote a quick test or ran your code locally and the import resolved without errors, so you concluded the dependency is correctly wired.

Fix: "It imports fine" tells you only that the package was reachable at resolution time, not that you declared it. Always verify by checking the importing package's own package.json. If the package name does not appear in dependencies, devDependencies, or peerDependencies, you have a phantom regardless of whether the import currently works. Automated tools like depcheck can scan for undeclared imports and should be part of any monorepo CI baseline.

Pitfall 2: Assuming Hoisting Order Is Stable

The tell: Your phantom import has worked for months, so it must be fine. Then a after a transitive dep upgrade silently changes which version of a package gets hoisted to the root (or whether it gets hoisted at all), and suddenly several packages break.

Fix: Treat hoisting as an implementation detail you do not own. The package manager is allowed to change hoisting decisions whenever the resolved graph changes. Any import that relies on a hoisted package you did not declare is a ticking clock, not a stable behavior. Fix phantoms when you find them; do not wait for them to break.

Pitfall 3: Assuming All Package Managers Behave Like npm

The tell: Your repo was set up with npm or classic Yarn, everything works, and you add pnpm support (or a new developer uses pnpm) and suddenly a bunch of imports break. Or you move the other direction: you switch from pnpm to npm to reduce strictness pain and previously caught phantom deps become invisible again.

Fix: When onboarding a new package manager, run the full test suite and type check immediately after the switch. Failures that appear only under pnpm are almost always phantom dependencies the old package manager was hiding. This is good news, pnpm found real bugs, but you need to budget time to fix them, not just add everything to to silence the errors.

Pitfall 4: Disabling Strictness Instead of Declaring the Dep

The tell: A package fails to import something under pnpm. Rather than declare the dependency properly, the team adds the package name to in or switches to to make the error go away.

Fix: Understand the cost before reaching for the escape hatch. is appropriate for tooling (linters, test runners, compilers) that genuinely uses root level resolution patterns and cannot easily be changed. It is not appropriate for application code or libraries that you will publish. When application code fails under pnpm, the right response is almost always to declare the dependency. Reserve the escape hatch for cases where you have audited the package and confirmed it needs root level access.

Pitfall 5: Forgetting That Peer Dependencies Interact With Hoisting

The tell: A library declares a peer dependency, say, react, but does not list it in dependencies. Under hoisting, react is at the root from the app workspace that does declare it, so the library finds it at runtime and tests pass. When the library is published standalone, consumers who install it into a project where react is at a different nesting depth get unexpected behavior, or the library's own tests fail in isolation.

Fix: Peer dependencies are a declaration that the consumer must provide this package, not that you will provide it. They are not the same as undeclared transitive deps, but they interact with hoisting in similar ways. Understand your peer dep declarations: they should be listed in peerDependencies, the consuming workspace must declare them in its own dependencies or devDependencies, and your testing setup must install them explicitly in the package's devDependencies so you can test the package without relying on hoisting to find the peer.

Pitfall 6: Conflating the Lockfile With the Dependency Declaration

The tell: You run, the lockfile pins everything, and you assume the lockfile is the source of truth for what a package depends on. Someone points out that package.json doesn't list a dep; you say "but it's in the lockfile."

Fix: The lockfile records what was resolved, not what was declared. It pins transitive deps of transitive deps, packages that no workspace ever consciously chose. A package's package.json dependencies field is the declaration: what this package says it needs to function. The lockfile is the mechanism that makes those declarations reproducible across machines. If a package is in the lockfile but not in the importing package's package.json, that is a phantom dependency, full stop.

Terms Used.
module resolution: The algorithm Node.js uses to find a package when code calls require or import. Walks up the directory tree looking in node modules at each level.
node modules: The directory where npm, Yarn, and pnpm install packages. Node.js looks inside these directories during module resolution.
hoisting: The strategy of lifting packages from workspace level node modules up to the root node modules so they can be shared. Used by npm and classic Yarn by default.
flat node modules layout: The result of hoisting: a single root node modules directory containing most packages from all workspaces, in a flat (non nested) structure.
phantom dependency: A package that a workspace imports but does not list in its own package.json. Resolves under hoisting because the package was hoisted by some other workspace's dep; fails when hoisting changes or the package is published standalone.
undeclared dependency: Synonym for phantom dependency. A package used in code but absent from the using package's package.json.
symlinked node modules: pnpm's layout where each workspace gets a node modules containing only symlinks to its declared deps (pointing into the virtual store), not real files.pnpm virtual store: The directory pnpm creates. Contains the actual package files (hard linked from the global content addressable store) for every resolved package, addressed by name and version.
node linker: A pnpm configuration option (set in ) that controls the installation strategy. makes pnpm use a flat layout like npm; the default uses the symlinked layout.
transitive dependency: A package that your code does not import directly but that one of your declared dependencies requires. Appears in node modules but not in your package.json.
peer dependency: A package that your library requires the consumer to provide. Declared in peerDependencies. Not installed automatically; must be present in the consuming package's own deps.
lockfile: A file (e.g., yarn.lock, ) recording the exact resolved version of every package in the dependency graph, making installs reproducible.
single root lockfile: In a monorepo, one lockfile at the root that covers all workspaces' resolved dependencies together.
workspace: A package within a monorepo that the package manager is aware of and links together.
blast radius: The scope of breakage when a failure occurs. A phantom dependency discovered after a hoisting change can break every workspace that was silently relying on that hoisted package.
dependency: A package listed in another package's dependencies or devDependencies; something the package has formally declared it needs.
devDependencies: Dependencies used only during development or testing, not needed at runtime. Declared separately from dependencies in package.json.

Going Deeper.

Read:
The pnpm documentation on "symlinked node modules structure" gives the canonical account of how the virtual store and per package symlinks work together. Read it alongside this lesson, the diagrams there complement the verbal explanation here.
The npm documentation on workspaces explains the hoisting algorithm in detail, including what happens when two workspaces need incompatible versions of the same package.
depcheck is a tool that scans your source for imports and compares them against your package.json. Running it on an existing monorepo often surfaces phantom dependencies that have been hiding for years.

Practice:
Take an existing monorepo (or create the demo above) and run depcheck on each workspace. Triage what it finds: which are true phantoms, which are false positives (e.g., types packages used only via tsconfig), and which are legitimate peer deps. Fix one real phantom end to end.
If you are on npm or Yarn today, try adding pnpm with first (so it behaves like npm), then progressively remove packages from and observe what breaks. Each breakage is a phantom dep that was hiding.

Bridge to Rung 4:
Every dependency you have just declared, every entry in every workspace's package.json, is an edge in a graph. The packages are nodes. The whole repo is a directed acyclic graph (DAG) of packages that depend on each other. Once you can see that graph clearly, you can answer questions like: "if I change this shared library, which packages need to be rebuilt?" and "why is my build task failing when it runs before the package it needs?" Rung 4 teaches you to read that graph, find cycles, understand topological order, and distinguish upstream dependencies from downstream dependents. The phantom dependency problem was fundamentally a graph problem, a hidden edge you did not know existed. Rung 4 makes all the edges visible.


Part 7. The Dependency Graph.

L04, The Dependency Graph.
Your monorepo already is a graph: learning to read it unlocks build order, affected builds, and package boundaries.

Tier: Novice Lesson handle: A rendered or printed dependency graph of a multi package repo, annotated with one package's upstream dependencies, downstream dependents, and a hand written topological build order.

Intuition.

Picture a Thanksgiving dinner where every dish has its own prep requirements. The turkey needs the brine, and the brine needs the spice mix. The gravy needs the turkey drippings, which means the gravy can't even start until the turkey is out of the oven. The cranberry sauce, on the other hand, needs nothing from the other dishes, it can be made any time. If you could draw arrows from "needs" to "is needed by," you'd have a chart of what must finish before what can begin.

That chart, the flowchart of who needs whom, is exactly the dependency graph inside your monorepo, and your packages are the dishes.

Every package in your repo is a node on that chart. Every time a package lists a sibling package in its dependencies or devDependencies, it draws an arrow. That arrow says: "I cannot be built, type checked, or tested until the thing I'm pointing at is ready." The entire collection of nodes and arrows is your dependency graph, and it was there the moment you wrote the first entry, you just hadn't looked at it yet.

Why does this matter so much? Because every powerful capability that comes in lessons 5 through 8, running tasks in the right order, building only what changed, enforcing package boundaries, is a graph operation. A task orchestrator like Turborepo or Nx doesn't know your codebase; it knows your graph. When it figures out the build order for you, it is doing a topological sort of your graph. When it computes what packages are affected by your change, it is walking the graph upstream. When it blocks a forbidden import, it is checking whether an edge exists that the rules disallow. The graph is the keystone. Everything else rests on it.

What's Actually Happening.

Packages Are Nodes, Dependencies Are Directed Edges.

A node in your dependency graph is any package your workspace knows about, every entry in packages in your, every glob match that resolves to a folder with a package.json. Size doesn't matter. A tiny package with three lines of shared TypeScript config is just as much a node as a 40,000 line application.

An edge is a declared dependency between two of those packages. If 's package.json lists in its dependencies, there is a directed edge pointing from toward. The direction matters: it says "web depends on ui," not the other way around. If you drew the edge as an arrow, the arrowhead would point at, meaning "ui must be ready first."

Only edges that go between workspace packages appear in your dependency graph from the tooling's perspective. When lists react as an external npm dependency, that external package does not become a node in the workspace graph, it is a resolved external artifact, not a workspace package you can build or version. External dependencies still matter (they affect cache keys at rung 7), but they are not graph nodes the orchestrator tracks for build ordering.

The graph only counts declared edges. If imports from somewhere in source code but never listed in its package.json, no edge exists in the graph. The package manager and the task orchestrator are blind to that import. This is the phantom dependency problem from rung 3 coming back in a different costume: on a flat hoisted node modules layout the import might accidentally resolve, but the graph has no edge, so the orchestrator will not guarantee that is built first. Correctness requires that the graph and the actual import structure match.

DAGs: Why Cycles Are Fatal.

The abbreviation DAG stands for Directed Acyclic Graph. Every valid dependency graph is one. Let's unpack that.

Directed, arrows have a direction. "Web needs ui" is different from "ui needs web."

Acyclic, there are no cycles. A cycle is a chain of edges that loops back on itself: A depends on B, B depends on C, C depends on A. Written out: A becomes B becomes C becomes A.

Graph, a set of nodes and edges. Standard enough.

The "acyclic" part is not just a nice property to have; it is a strict requirement for the graph to be buildable at all. Think about what a cycle means in practice. To build package A, you first need package B built. To build package B, you first need package C built. To build package C, you first need package A built. You have arrived at a logical deadlock: nothing can go first. There is no valid build order because every candidate for "build first" has an unsatisfied prerequisite pointing back at itself.

This is why every package manager, every task orchestrator, and TypeScript itself (via project references) will either detect and refuse cycles or silently produce incorrect results in their presence. Nx will error and tell you the cycle path. Turborepo will error. The TypeScript compiler with project references will complain that a composite project has a reference to a project that is not itself composite or creates a cycle. Cycles are not a performance problem or a style concern, they are a logical impossibility that the entire build system depends on you not having.

What a Cycle Usually Signals.

Cycles almost never appear because someone was deliberately trying to create one. They appear because two packages grew entangled over time. A typical story: and both needed a helper, so a developer added the helper to whichever package they happened to be working in at the time. Then the other package imported it across the workspace boundary. Now auth depends on user and user depends on auth, and neither can be built first.

The right fix is always the same: extract the shared piece into a third package. If and both need a TokenHelper, there is almost certainly an (or some better name) waiting to exist. Both packages declare a dependency on the new package, and the cycle is gone. The new package depends on neither of the original two.

Cycles usually signal tangled responsibility, the code structure has not kept pace with how the concepts in the code actually relate to each other. Fixing the cycle is often also a design improvement.

Upstream vs Downstream.

Once you have a graph without cycles, every package exists in a relationship to every other package it is connected to. The two most important relationships are upstream and downstream.

Upstream dependencies (sometimes called ancestors or predecessors) are the packages that your package depends on, the packages that must be built before yours can be. If depends on, then is upstream of. If itself depends on, then is also upstream of, just one hop further. This chain of all upstream packages, including indirect ones, constitutes the transitive dependencies of your package.

Downstream dependents are the packages that depend on yours, the packages that will be affected if you change yours. If is changed, then and any other package that lists as a dependency is a downstream dependent. If is a dependency of, then is downstream of both and.

The words "upstream" and "downstream" borrow from the mental model of a river. If you pour dye into the river upstream, it flows downstream and colors everything after it. If you change a package, that change flows downstream and potentially affects every dependent. If a downstream package breaks, the cause might be something that happened upstream.

This upstream/downstream framing is the foundation of the affected set computation you will learn in rung 6. When you change, you do not need to re build or re test if has no path to in the graph. But you absolutely do need to re build (which depends on ) and (which depends on ). The orchestrator walks downstream from every changed package, collecting everything that transitively depends on anything you touched, and that is your affected set.

The Fan Out Insight.

Not all nodes are equal. Some packages are wide, high in the graph with many packages downstream of them. Some packages are narrow leaves, they depend on others but nothing depends on them.

The cost of changing a package is roughly proportional to the size of its downstream set. A foundational package that every UI component, every app, and every test harness depends on has enormous fan out. If you touch it, almost everything must rebuild. A leaf package like may depend on half the repo but nothing depends on it, changing it only triggers a rebuild of itself.

This asymmetry has real implications for how you work:
Heavily depended on packages deserve more stability. Treat them like a public API. Small changes ripple out expensively.
Leaves are cheap to change. Iterate freely; the blast radius is small.
Recognizing fan out helps you prioritize refactoring. Moving shared code down into a foundational package is only cheap if you do it early; later it means invalidating an ever larger set of dependents in CI.

You will not fully use this insight until rung 6 (affected builds) and rung 8 (boundary rules), but even at this rung you can start making better decisions just by glancing at the graph and asking "how many things depend on this?"

Topological Order: The Only Correct Build Order.

A topological order is any ordering of the nodes in a DAG such that for every directed edge from node A to node B, A appears after B in the ordering. In plain English: every package appears after all the packages it depends on. Its prerequisites are always earlier in the list.

If you have:
(depends on nothing)
(depends on )
(depends on and )
(depends on )

Then one valid topological order is:
tokens is the only root, everything else has at least one upstream edge; e2e is the only leaf.

Another valid order is the same thing, because in this particular graph there is only one possible ordering. In a graph where two packages share the same dependencies but do not depend on each other, say and both depend on but not on each other, any ordering that puts first is valid. and can appear in either order relative to each other, which means they can also build in parallel.

This is the reason why a task orchestrator can parallelize work safely: packages whose edges in the graph do not constrain each other relative to a given set of tasks can run at the same time. Two packages that are not connected in any way can always run in parallel. Two packages where one depends on the other must run sequentially, in topological order.

Alphabetical order is not topological order. This sounds obvious when stated directly, but many developers have the intuition that "packages run in the order I listed them" or "packages run alphabetically." Neither is true in any correct build system. If alphabetical happened to produce a valid topological order for your specific graph, that is a coincidence, and it will stop being a coincidence the moment your graph changes.

Reading the Graph with Real Tools.

You should not have to reconstruct the graph mentally by reading every package.json. Every major monorepo tool provides a way to visualize or query the graph., If your repo uses Nx, this command opens a browser based interactive visualization of the full project graph. You can click a node to highlight its immediate and transitive dependencies and dependents. You can filter to a subgraph. This is the most immediately readable format for a graph with more than about five packages.

turbo with, Turborepo has a flag that, when combined with a task command, outputs a graph in Graphviz DOT format representing the task execution graph (which packages run which tasks, in which order). The output can be piped to a Graphviz renderer to produce an image. This is task graph specific, not a pure dependency graph, but for most purposes it shows you the same structure., Shows you all packages in the workspace and their dependencies, including resolved workspace packages. This is a text based listing, not a visual graph, but it is accurate and does not require any build tooling beyond pnpm itself. Useful as a quick audit when the visual tools are not set up., Shows why a particular package is installed, walking back through the chain of dependents. This is more useful for external npm packages than for workspace packages, but it can help you trace unexpected dependencies.

TypeScript's own graph, If you use TypeScript project references (rung 9 topic), running will print the build order it has determined from the references array in each tsconfig.json. This is the TypeScript compiler's interpretation of your dependency graph. If it disagrees with your workspace graph, something is declared incorrectly.

A note on honesty: the graph these tools show is derived from declared dependencies in package.json files. They do not read your source code to find actual imports. If your declarations drift from reality, common when packages grow organically, the tool's graph drifts from reality too. The graph is only as accurate as your package.json files.

Why This Is the Keystone.

The dependency graph is not one of many things the orchestrator looks at. It is the singular structure the orchestrator is built on top of.
Build ordering is a topological sort of the graph.
Affected set computation (rung 6) is a reachability walk downstream from changed packages.
Task parallelism is the identification of graph nodes that have no ordering constraint between them.
Package boundary enforcement (rung 8) is a rule about which edges are permitted to exist.
Cache key construction (rung 7) uses the graph to determine which upstream artifacts to include in the key.

Every one of these is a graph operation. Understanding the graph, being able to look at your packages and mentally trace the edges, is what makes the rest of the tooling comprehensible rather than magical. When something goes wrong (tasks running in the wrong order, unexpected cache misses, unexpectedly wide affected sets), the diagnosis almost always starts here: "what does the graph actually say?"

devDependencies and the Graph.

A nuance worth surfacing early: devDependencies between workspace packages still create edges in the dependency graph, but they create edges with different semantics in some tools.

When lists in devDependencies, there is still a real dependency: the linting step of requires to be present. Task orchestrators typically treat this as a real build ordering edge when the relevant task runs. Some tools give you the ability to distinguish "this is only needed for lint" from "this is needed for build," and you can configure tasks to only depend on certain subgraphs. But ignoring devDependency edges entirely when reading the graph will give you an incomplete picture of your actual constraints.

The Workflow (Copy This).

This workflow assumes a multi package repo already set up with pnpm workspaces, and either Nx or Turborepo available. Adapt the tool commands to your setup.

Step 1: Generate the graph

If you are using Nx:

This opens a browser window. Spend a moment letting your eyes adjust. Each node is a package. Each arrow is a dependency edge, pointing from dependent to dependency (the thing it needs).

If you are using Turborepo:

This prints DOT format to stdout. If you have Graphviz installed (dot), you can pipe it:

Then open graph.svg in a browser.

If you have neither orchestrator yet, use pnpm's built in:

This gives you a text tree showing each workspace package and its direct workspace package dependencies. Less visual, equally accurate.

Step 2: Pick a package to study

Choose a package that sits somewhere in the middle of the graph, not a pure leaf and not the root application. A shared utilities package or a component library is ideal. Write down its name.

Step 3: Trace its upstream dependencies

Starting from your chosen package, follow every outgoing edge. Each package you reach is a direct dependency. Then follow the edges from each of those packages. Keep going until you hit packages with no outgoing edges to other workspace packages. Write down the full list of upstream workspace packages you encountered, direct and transitive.

In the Nx graph UI: click your package, then enable "Focus" mode. The graph will collapse to show your package and everything it depends on (upstream) and everything that depends on it (downstream).

Step 4: Trace its downstream dependents

Now reverse direction. Starting from your chosen package, follow every incoming edge, packages that list your package as a dependency. Then follow the incoming edges from each of those. Continue until you hit packages with no incoming workspace edges (typically app packages or end to end test packages). Write down the full downstream list.

Step 5: Check for cycles

If during your trace you encounter your starting package again, you have found a cycle. Note the path. In a healthy repo this should not happen; if it does, treat it as a high priority fix before continuing.

Step 6: Write out a valid topological order by hand

Take all the packages you found in steps 3 and 4, plus your chosen package. Write them in an order that satisfies: every package appears after every package it depends on. Start with packages that have no upstream workspace dependencies. Work your way down to leaves.

This is a manual topological sort. For a small set of packages (5, 10), it is doable in a minute or two. The goal is not to produce an exhaustive repo wide sort; it is to practice the mental model.

Step 7: Confirm against the tool

Run a task that touches all the packages you listed, for example, build or typecheck, while watching the orchestrator's output:

Setting concurrency to 1 forces the orchestrator to run packages sequentially, which makes the actual order visible in the output. Compare that order to your hand written topological sort. They should agree (up to valid alternative orderings for independent packages). If they disagree, trace the discrepancy, either you missed a dependency edge or you found one that is declared but unexpected.

Step 8: Annotate your graph image

On the graph image or a printed copy of the text listing, use two colors or two symbols to annotate your chosen package:
Mark every upstream dependency (direct and transitive) with one marker.
Mark every downstream dependent (direct and transitive) with another.
Write your topological order as a numbered list beside the image.

This is your lesson artifact.

Produce the Artifact.

The artifact is an annotated graph. Here is a template for the written annotation you attach to the graph image (or write standalone if a visual graph is not available):

Pitfalls.

Pitfall 1: Accidental cycles from convenience imports

The tell: A developer needed a utility from package B while working in package A. Rather than creating a new shared package or checking whether the utility already existed somewhere appropriate, they added package A as a dependency of B (because that is where the developer was already working), then imported in the other direction. The cycle is not noticed immediately because the hoisted node modules structure happens to resolve the import anyway, and no one runs the orchestrator's cycle check.

Fix: Add cycle detection to CI early, both Nx and Turborepo will error on cycles before executing tasks. When you discover a cycle, identify the shared concept it represents and extract it into a new package. Do not try to resolve a cycle by removing the "less important" of the two edges without understanding what the code actually needs.

Pitfall 2: Treating the graph as static when it drifts

The tell: The team trusts the graph visualization from six months ago. Someone added a new package and a few dependencies but never re ran or reviewed the new shape. An affected build run misses a package because the graph the orchestrator sees matches the declarations, but the declarations drifted from reality (a devDependency was added but a direct dependency was not).

Fix: Make it a habit to re examine the graph when you add or rename a package, or after a sprint where a lot of inter package work happened. Treat or as a first class artifact that you review, not just a debugging tool. Consider adding a CI check that fails if a package imports from a workspace sibling it has not declared.

Pitfall 3: Ignoring devDependency edges

The tell: A shared ESLint config package is updated. The developer knows it is "just a devDependency" and assumes it will not affect build artifacts. They skip running the downstream tests of every package that devDepends on it. A lint rule that previously allowed a pattern now forbids it, and a dozen packages fail lint in CI after the release.

Fix: In your mental model of the graph, do not draw a sharp line between dependencies and devDependencies. Both create real constraints on which packages need attention when something changes. The distinction matters for what ships to production (external devDependencies do not), but in a monorepo context, intra workspace devDependencies are real dependency edges that affect correctness of the downstream package's build and test steps.

Pitfall 4: Confusing folder nesting with dependency direction

The tell: The repo is laid out as, and someone assumes that button depends on ui because it is nested inside the ui folder. In reality, button is its own workspace package that ui depends on, the dependency runs the opposite direction. Confusion about this leads to wrong mental models when tracing upstream and downstream.

Fix: Folder structure is organizational, not semantic. The dependency graph is defined entirely by package.json declarations, not by directory nesting. When in doubt, ignore the file tree and read the dependencies fields. Two packages in adjacent folders with no declared dependency have no edge. A deeply nested package can depend on a top level one. The file system does not tell you the graph; the declarations do.

Pitfall 5: Assuming alphabetical equals build order

The tell: Someone writes documentation or a script that lists packages in alphabetical order and calls it the "build order." A new developer follows it and encounters mysterious failures when a package that happens to come alphabetically before its dependency tries to build first.

Fix: Alphabetical order and topological order are different things and will only coincidentally align. Never document or script a manual build order unless you have explicitly verified it is a valid topological sort of the actual graph. The practical fix is: use an orchestrator and let it compute topological order. That is one of the primary things it is for.

Pitfall 6: Conflating the dependency graph with the task graph

The tell: A developer runs and sees package A building before package B in the output, then concludes that A depends on B in the dependency graph. This is not necessarily true, the task graph is a graph of tasks (build:A, build:B) with their own edges, which derive from the dependency graph but are not the same thing. The task graph also incorporates the dependsOn configuration for each task, which might add ordering constraints beyond raw package dependencies.

Fix: Keep these two concepts separated. The dependency graph is about packages. The task graph (which you will learn in rung 5) is about task executions. The dependency graph is the input; the task graph is what the orchestrator computes from it combined with your pipeline configuration. You need to understand the dependency graph first so that rung 5 makes sense, the orchestrator is building a task graph on top of the same structure you learned here.

Terms Used.

DAG (Directed Acyclic Graph): A graph where edges have a direction and no path can loop back to a starting node. The shape that makes topological ordering possible and build order well defined.

node (graph): A single entity in the graph. In a monorepo dependency graph, each workspace package is a node.

edge (graph): A directed connection between two nodes. In a monorepo, each declared workspace dependency creates a directed edge from the dependent package to the dependency.

cycle: A path in a directed graph that returns to its own starting node. In a dependency graph, a cycle means two or more packages each depend on one another, directly or transitively, making a valid build order impossible.

topological order: Any linear ordering of nodes in a DAG such that for every directed edge from node A to node B, A comes after B. The only class of ordering in which every package can be built after all its prerequisites.

upstream: In a dependency graph, the packages that a given package depends on, directly or transitively. They must be built before the package that depends on them.

downstream: The packages that depend on a given package, directly or transitively. A change to a package potentially affects all its downstream dependents.

dependency: A package that another package relies on. In the graph, the target of a directed edge.

dependent: A package that relies on another. In the graph, the source of a directed edge.

transitive dependency: A dependency of a dependency. If A depends on B and B depends on C, then C is a transitive dependency of A.

fan out: The count of downstream dependents of a given package. High fan out means a change to that package has a large blast radius.

blast radius: The set of packages that must be rebuilt, re tested, or re checked when a given package changes. Larger downstream graphs mean larger blast radii.

phantom dependency: A package that is imported in source code but not declared in package.json, meaning no edge exists in the graph for it. Can resolve accidentally on hoisted layouts but will break on strict layouts and will not be tracked for build ordering.

dependency graph: The full set of nodes (packages) and directed edges (declared dependencies) representing the dependency structure of the repo.

affected set: The set of packages that must be re run for a given task when some set of source files has changed. Computed by walking the dependency graph downstream from changed packages.

task orchestrator: A tool (Turborepo, Nx) that reads the dependency graph and a task configuration to run tasks across the repo in topological order, with parallelism and caching.

Nx: A monorepo task orchestrator and tooling suite with a visual graph explorer, affected set computation, and an extensible plugin system.

Turborepo: A monorepo task orchestrator focused on caching and parallelism, with a flag that outputs the task graph in DOT format.: The Nx CLI command that opens a browser based interactive visualization of the workspace dependency graph.

devDependencies: Package dependencies that are needed for development, testing, or build tooling but not at runtime. In a monorepo, intra workspace devDependencies still create real edges in the dependency graph.

Going Deeper.

Read:
The Nx documentation section on the "project graph" explains how Nx discovers and constructs the graph, including project inference from non package.json configs. Reading it after this lesson makes the mechanics concrete.
The Turborepo documentation section on "task dependencies" shows how the package dependency graph is extended with task level dependsOn configuration, the bridge to rung 5.
The Wikipedia article on "topological sorting" covers Kahn's algorithm and depth first search approaches to topological sort. You do not need to implement this, but understanding that there are efficient algorithms for it helps you trust that the orchestrator is doing the right thing at scale.

Practice:
In your own repo (or a practice repo), deliberately introduce a cycle by adding a circular dependency. Observe the error message from pnpm and from your orchestrator. Then fix it using the extraction pattern described in this lesson.
Annotate the dependency graph for every package in your repo, not just one. Use the Nx graph UI or a printed DOT output. Mark the packages with the highest downstream fan out. These are your "expensive to touch" packages.
Run and compare the output to the or output. Verify they agree. If they do not, find the discrepancy and trace it to a declaration mismatch.

Bridge to Rung 5, Task Orchestrator:

You now understand that the dependency graph defines a partial ordering on packages. The next question is: how does a tool like Turborepo or Nx actually use that ordering to run tasks? The answer is the task graph, a new graph built on top of the dependency graph, where nodes are task executions (not just packages) and edges come from both the package dependencies and a dependsOn configuration you write in turbo.json or nx.json. When you declare that the build task in every package dependsOn the build task of its dependencies (written as in Turborepo's syntax), the orchestrator materializes a task graph, finds independent task nodes, and runs them in parallel up to your concurrency limit. Rung 5 is where the graph you learned to read here gets put to work.


Part 8. Task Orchestration.

L05: Task Orchestration with Turborepo and Nx.
The package manager runs scripts; the orchestrator reads the blueprint: learn how Turborepo and Nx schedule tasks across the dependency graph in the right order and in parallel, and why honest inputs/outputs declarations are the foundation everything else rests on.

Tier: Intermediate Lesson handle: A turbo.json (or nx.json + project config) running build, test, and lint across packages in topological order, with dependsOn and per task inputs/outputs declared.

Intuition.

Picture a mid sized construction site. There are ten crews: framers, electricians, plumbers, drywallers, painters, flooring specialists, and so on. The site owner hands each crew a walkie talkie and says "start working." Without anyone coordinating them, the electricians try to wire walls that haven't been framed yet, the drywallers show up before the plumbers have run pipe, and the painters are idle because there is no drywall to paint. Work does get done, eventually, but half of it has to be torn out and redone, and most of the crews spend long stretches waiting or undoing mistakes.

Now add a foreman. The foreman has studied the blueprint. The blueprint is the dependency graph from rung 4: it encodes which tasks must finish before other tasks can begin. The foreman knows that the electricians cannot start until the framers are done, that the painters cannot start until the drywallers are done, and that the flooring crew and the painters, who work in different rooms, can run at the same time. The foreman schedules crews in topological order, starts independent crews in parallel, and reads status as jobs complete so new crews can be unblocked immediately. No one works on a wall that isn't ready. No one waits for a crew that finished an hour ago but nobody told them.

Your package manager is the walkie talkie. When you run or, the package manager dutifully calls the build script in every package. It does not know which packages depend on which. It may run a consumer package before its library has compiled. It certainly does not run independent packages in parallel by default. It is, by design, a tool for installing packages and running scripts, not for orchestrating a build graph.

Your task orchestrator, Turborepo or Nx in the JavaScript world, is the foreman. It reads the dependency graph, declares a topological order, starts independent tasks in parallel, and waits for each upstream task to succeed before unblocking its dependents. It requires you to describe, per task type, what the task depends on, what files feed into it, and what files it produces. In return, it gives you correct ordering today and the foundations for incremental builds and caching in the rungs ahead.

This lesson is about writing those declarations and understanding what the orchestrator does with them.

What's Actually Happening.

Why the Package Manager Is Not Enough.

When you run, pnpm visits every workspace package and shells out to its build script. Depending on the flag you use, it may process packages in the order they appear on disk, in some topological approximation, or in strict dependency order, but the behavior is inconsistent across package managers and versions, requires extra flags you have to remember, produces no parallelism by default, and gives you no concept of "this task's output is that task's input." Even pnpm's and flags are blunt instruments: they do not understand that build in must complete before build in can start, but test in and test in can run simultaneously.

There is also a subtler problem: the package manager has no concept of task types. From its perspective, build and lint and test are all just npm scripts. It does not know that build produces artifacts that downstream packages need to compile, whereas lint is a pure checker that reads source files and produces nothing that another package depends on. That distinction matters enormously for ordering and parallelism, and the orchestrator is where you encode it.

The Orchestrator's Job.

A task orchestrator sits between your root scripts and the actual package scripts. You invoke it once from the repo root:

It then does four things:
Reads the package graph, the same DAG you studied in rung 4, derived from the dependencies/devDependencies fields in each package's package.json.
Reads the pipeline configuration, your turbo.json or nx.json, which declares how each task type relates to the graph.
Computes a schedule, a topological order where each task starts only after all its declared dependencies have completed, and independent tasks are started in parallel up to a concurrency limit.
Executes and reports, runs the tasks, streams or buffers output, and prints a run summary showing which tasks ran, in what order, how long they took, and whether any were served from cache (more on that in rungs 6 and 7).

The orchestrator does not replace the package manager. It calls the same build script in each package that the package manager would. The difference is that it knows when to call it.

Task Dependencies: The dependsOn Field.

The central concept in any pipeline configuration is a task dependency: a declaration that task X in a given package must not start until some other task (or set of tasks) has completed.

There are two kinds of task dependencies:

Cross package task dependencies say "before running build in this package, run build in all of this package's upstream dependencies." In Turborepo, this is written with the (caret) prefix:

The is the upstream marker. It means "traverse the dependency graph upward and satisfy this task in every upstream package before running this one here." Without, the dependency refers to a task within the same package, not across the graph.

In Nx, the same concept lives in targetDefaults inside nx.json:

The semantics are identical: before building, build every package that depends on.

Same package task dependencies say "before running test in this package, run build in this same package." This is written without:

This tells the orchestrator: compile first, then test. The build referenced here is the build task in the same package, not in upstream packages. You can combine the two:

That reads: build all upstream dependencies, build this package, then run end to end tests. Both kinds of dependency must be satisfied before the task starts.

Inputs: What Feeds a Task.

inputs is the set of files and environment variables whose contents determine what a task does. If none of those inputs have changed since the last run, the task's result should be identical, which means the orchestrator can skip it (rung 7) or detect that downstream packages are unaffected (rung 6).

In Turborepo, inputs is a glob array:

In Nx, inputs can reference named input sets and environment variables:

Where production is defined once in nx.json:

The key principle is honesty. If a file affects the output of a task but you do not list it in inputs, the orchestrator may reuse a stale result when that file changes, a false negative. If you list files that do not actually affect output (say, README.md in a build task), you cause unnecessary reruns, a false positive. Both are bugs. Tight, honest inputs are a form of documentation: they declare exactly what the task cares about.

For now, at rung 5, the practical goal is to get inputs roughly right. The caching consequences become sharp at rungs 6 and 7.

Outputs: What a Task Produces.

outputs tells the orchestrator which filesystem paths a task writes. This serves two purposes:
Restoration from cache (rung 7): when a cache hit occurs, the orchestrator needs to know what files to restore so that downstream tasks can find them where they expect them.
Affected detection (rung 6): knowing what a task writes helps the orchestrator reason about what downstream work might be invalidated.

Outputs are globs relative to the package root:

A task with no outputs, like lint or test, still needs an outputs field, either empty  or pointing to a test result file. An empty outputs array is correct and honest: lint produces no artifacts. A missing outputs field is also handled gracefully by most orchestrators, but being explicit avoids surprises.

The critical mistake to avoid: declaring outputs that point to the wrong path (e.g., instead of ). If the orchestrator tries to cache or restore a path that doesn't exist or is too narrow, downstream packages arrive to find empty directories and fail with confusing import errors.

Turborepo vs Nx: A Tool Honest Comparison.

Both tools solve the same core problem, topological task scheduling with caching, but they come from different philosophies and offer different feature surfaces. Picking the right one for your team matters more than picking the "correct" one, because there is no universally correct answer.

Turborepo is deliberately minimal. Its configuration surface is small: turbo.json with a tasks (or pipeline in older versions) object, dependsOn, inputs, outputs, and a few flags. It has no opinion about your framework, no generator system, no built in project inference, no language level plugins. It reads your package.json graph and runs your scripts. This minimalism is a real advantage for teams that want to understand every knob and distrust magic. The flip side is that anything beyond task scheduling, code generation, project graph visualization, distributed task execution, you handle yourself or add separately.

Nx is a platform. In addition to task scheduling and caching, it ships: a plugin system (first party plugins for React, Next.js, Node, Go, and others), project inference (Nx can detect packages and their targets without explicit config, by reading your framework files), a daemon (a background process that keeps the project graph hot in memory so and don't have to re analyze from scratch on every invocation), a graph visualization command, and generators for scaffolding new packages from templates. Nx is the better fit when your team wants the orchestrator to also be an opinionated development platform. The cost is a steeper learning curve and more surface area to understand and maintain.

Neither tool locks you into a religion. Teams have migrated between them. The configuration concepts, task dependencies, inputs, outputs, topological ordering, are the same in both. If you understand in Turborepo, you immediately understand in Nx's targetDefaults.

One important note: the configs are not drop in interchangeable. turbo.json and nx.json use the same concepts but different syntax and different glob conventions (Turborepo uses package relative globs by default; Nx uses and tokens). Do not copy a Turborepo snippet into nx.json and assume it works.

Parallelism and Concurrency.

The orchestrator maintains a task queue. Once a task's dependencies are satisfied, it moves to the ready queue. The orchestrator starts tasks from the ready queue up to a configurable concurrency limit (Turborepo defaults to the number of logical CPU cores; Nx similarly). When a task finishes, any tasks whose dependencies are now fully satisfied join the ready queue.

This means: in a repo where, and all have no internal dependencies, their build tasks start simultaneously., which depends on all three, waits until all three complete, then starts. The total wall clock time is determined by the longest chain in the graph, the critical path, not by the sum of all tasks.

button, icon, and tokens have no ordering constraint on each other, so they run concurrently; design system is blocked until all three finish.

The run summary is the orchestrator's ledger. After a run, Turborepo prints a table showing each task, its duration, whether it was a cache hit or miss, and the overall run time. Nx offers output with similar information, plus for per package inspection. Reading the run summary is how you spot bottlenecks: if one package's build takes 45 seconds and all downstream packages are blocked waiting for it, that is your critical path. You optimize there first, not across the board.

The Daemon (Nx specific).

Nx ships with a background process called the Nx daemon. On first use it starts automatically. Its job is to keep the project graph analysis warm: rather than scanning all package.json files and re parsing all project configuration on every nx command, the daemon watches the filesystem for changes and updates the graph incrementally. The result is that and respond in under a second even in a repo with hundreds of packages, where cold graph analysis would take several seconds.

You do not manage the daemon directly in normal use. If it gets into a bad state, clears its cache and restarts it. It is worth knowing it exists because occasional puzzling stale graph issues trace back to a daemon that hasn't picked up a recent config change, and fixes them.

Turborepo has no equivalent daemon as of its mainstream releases; it re analyzes the graph on each run. For most repos this is fast enough. At very large scale (hundreds of packages), cold analysis time can become noticeable, which is one of the reasons teams at that scale look at Nx's daemon or, eventually, Bazel.

Where Caching and Affected Plug In.

Rungs 6 and 7 will build directly on top of what you declare here. To make that concrete:
Rung 6 (Affected only builder): The orchestrator compares the current state of the repo against a git base ref, identifies which packages have changed, traverses the dependency graph to find all downstream dependents (fan out), and builds only that set. The inputs field you declare here is exactly what the affected computation reads to decide "did this package change?"
Rung 7 (Cache engineer): The orchestrator hashes every file in inputs plus the task's configuration to produce a cache key. On a hit, it restores the files declared in outputs from cache, either local (on disk) or remote (a shared cache like Nx Cloud or a self hosted Turborepo Remote Cache). The content based key means two different machines that build the same inputs get the same hit, which is the foundation of remote caching.

Declaring inputs and outputs accurately at rung 5 is not just good practice for ordering, it is the prerequisite for everything in rungs 6 and 7 to work correctly. Think of it as plumbing: you lay the pipes now so that the water can flow later.

The Workflow (Copy This).

Follow these steps to add a task orchestrator to an existing monorepo with workspaces already configured (rungs 1, 2 completed).

Step 1: Install the orchestrator at the repo root.

For Turborepo:

For Nx (choose the add to existing flow, not create nx workspace):

Step 2: Create (or review) the pipeline configuration.

For Turborepo, create turbo.json at the repo root (see the artifact section below for the full template). For Nx, will have created nx.json; review and extend it.

Step 3: Declare build with upstream dependency.

In turbo.json:

The says: before building this package, build everything this package depends on. This is the most important declaration in the file.

Step 4: Declare test with a same package dependency on build.

Tests need the package compiled. The build here  refers to this package's own build, not upstream packages' build.

Step 5: Declare lint as a standalone task.

Lint has no dependsOn because it does not need compiled artifacts from upstream, it reads source files directly. It also produces no output artifacts, so outputs is an empty array. This means lint tasks across all packages are fully independent and will all run in parallel.

Step 6: Add a turbo script to the root package.json.

Now at the repo root delegates to Turborepo, which handles ordering. You never call the package manager's recursive flag directly for these tasks anymore.

Step 7: Run and read the summary.

Watch the output. Turborepo prints each task as it starts  and each task as it completes. At the end, a summary table shows task names, durations, and cache status. Read it to verify:
Did packages build in the correct order (no before )?
Did independent packages run in parallel (timestamps overlap)?
Are there any tasks marked MISS that you expected to be HIT? (If you haven't configured caching yet, everything is a miss, that's normal at this rung.)

Step 8: Scope a run to a single package when iterating.

The suffix means "and all packages this one depends on." This is useful during development: you work on one package and want to rebuild only the transitive closure it needs, not the whole repo.

Produce the Artifact.

A complete turbo.json for a typical monorepo with build, test, and lint, ready to copy and adjust:

The equivalent minimal nx.json with targetDefaults for a repo using Nx:

Notes on the Nx version:
namedInputs lets you define reusable input sets once and reference them by name, the production set excludes test files from a build's inputs, so changing a test file doesn't invalidate the build cache.
and are Nx path tokens, not literal strings.
opts the task into Nx's caching system. At rung 7 you will configure where that cache lives (local, Nx Cloud, or self hosted).

Pitfalls.

Pitfall 1: Omitting so upstream packages don't build first.

This is the single most common misconfiguration. If you write instead of, the build reference is resolved within the same package. Turborepo will not enforce that upstream packages build before the current one. On a cold run where nothing is cached, packages may compile in the wrong order and fail with "cannot find module" errors that look like missing installs.

The tell: build failures that mention missing types or missing exports from sibling packages, even though those packages exist in the workspace and are listed in dependencies.

Fix: add the to every task that produces artifacts that downstream consumers need. For build, and similar artifact producing tasks, is almost always correct. For lint, it is almost never needed.

Pitfall 2: Missing outputs so caching can't restore artifacts.

You declare a build task, the orchestrator runs it and caches the result. On the next run, it's a cache hit, but the folder on disk is empty or stale. The downstream package then fails to import anything from its dependency.

The tell: intermittent build failures on repeat runs, or failures only on CI where the workspace is clean. The run summary shows HIT for a package build, but the consuming package still fails.

Fix: declare outputs accurately and completely. If your build writes to and also writes, list both. Run after a build to inventory everything that was created, then list those paths in outputs.

Pitfall 3: Over broad inputs killing cache hit rate.

You list (or omit inputs entirely, which in some orchestrators defaults to all files). Now any change to any file in the package, including README.md, CHANGELOG.md, a test fixture, invalidates the build cache. In a busy repo, the cache is nearly always cold.

The tell: the run summary shows almost no cache hits even on unchanged packages. The cache key changes constantly.

Fix: be specific. A build task typically cares about, the package manifest, and TypeScript config. It does not care about test files, documentation, or fixture data. Narrow inputs to the files that actually affect the build output. The Nx namedInputs.production pattern, starting from all files and excluding test/doc files, is one clean way to manage this.

Pitfall 4: Assuming Turborepo and Nx configurations are interchangeable.

Both tools use a dependsOn key and the prefix. It is tempting to copy a snippet from one ecosystem's docs into the other's config file.

The tell: a config that looks syntactically fine but produces wrong behavior, tasks not running when expected, paths not resolving, cache never hitting.

Fix: treat the two configs as distinct formats. Turborepo's root config is turbo.json, paths are package relative by default, and all tasks are defined under. Nx's root config is nx.json, paths use and tokens, and per project overrides live in project.json or in the nx field of package.json. Read each tool's own documentation for each concept.

Pitfall 5: Running tasks through the package manager and bypassing the orchestrator.

A developer on the team types out of habit. The package manager's recursive runner does not know your dependsOn graph. It may process packages in an order that happens to work today, because the repo is small and the recursive runner does a rough topological sort, but it skips caching, skips parallelism control, and will fail in subtle ways as the repo grows or CI jobs start with a cold filesystem.

The tell: builds that work locally but break on CI, or builds that take 3x longer on CI than locally, because the package manager is running everything serially and warm cache optimizations aren't available.

Fix: make (or ) the canonical way to run any task that spans packages. Put it in the root package.json scripts. Document it. Remove from any CI YAML you find it in. If a developer needs to run a single package's task directly, is the right incantation, not a that skips upstream build checks.

Pitfall 6: Forgetting that test's means the build always runs before tests, even if the build is cached.

This surprises developers who expect the orchestrator to skip build entirely and jump straight to test. It does not. The build task runs (or hits cache and restores its outputs instantly) and then test starts. A cache hit is still a "run" from the orchestrator's scheduling perspective, it just completes in milliseconds instead of seconds.

The tell: confusion about why seems to "run" the build step even though the code hasn't changed. Looking at the run summary shows build as HIT, it did run, it just restored from cache.

Fix: understand that task scheduling and caching are two separate layers. The ordering is always enforced; the caching layer controls how fast each task completes. A HIT task runs in near zero time and unblocks its dependents immediately.

Terms Used.
task orchestrator: A tool that reads the package dependency graph and a pipeline configuration, then schedules tasks across packages in topological order and in parallel, managing dependencies between tasks as well as between packages.
task runner: Often used synonymously with task orchestrator; sometimes refers more narrowly to the layer that actually executes an individual script (e.g., the shell), whereas the orchestrator is the scheduling layer above it.
Turborepo: A task orchestrator for JavaScript/TypeScript monorepos, maintained by Vercel. Deliberately minimal: it handles task scheduling and caching without imposing opinions on framework, language, or project structure.
Nx: A task orchestration platform for monorepos, maintained by Nrwl. In addition to scheduling and caching, it provides plugins, generators, project inference, a project graph daemon, and an optional remote cache (Nx Cloud).
turbo.json: The root configuration file for Turborepo, declaring the tasks (or pipeline in older versions) object with per task dependsOn, inputs, and outputs.
nx.json: The root configuration file for Nx, declaring namedInputs, targetDefaults, and other workspace wide settings.
pipeline configuration: The set of declarations in turbo.json or nx.json that define how tasks relate to each other and to the dependency graph.
task dependency: A declaration that one task (or kind of task) must complete before another may start, either within the same package (same package dependency) or across packages (cross package dependency).
dependsOn: The key in turbo.json and nx.json task definitions that lists the tasks that must complete before this task may run. Values with refer to upstream packages; values without refer to the same package.
(upstream marker): The prefix used in dependsOn values to indicate that the referenced task must be satisfied in all upstream (dependency side) packages in the graph, not just the current package.
task inputs: The set of files, globs, and environment variables whose contents determine what a task does. Used to compute cache keys and to detect whether a task needs to run again.
task outputs: The filesystem paths a task writes when it runs. Declared so the orchestrator knows what to cache and what to restore on a cache hit.
parallelism: The property of an orchestrator run where independent tasks (those with no ordering relationship) execute at the same time, reducing total wall clock time.
concurrency: The maximum number of tasks the orchestrator runs simultaneously. Usually defaults to the number of logical CPU cores. Configurable to trade throughput for memory pressure.
run summary: The report printed by the orchestrator after a run, listing each task, its status (completed, failed, cache hit, cache miss), and its duration. The primary diagnostic tool for understanding what the orchestrator did and why.
project inference: An Nx feature where the tool detects packages, their targets, and their configuration automatically by reading framework specific files (e.g., next.config.js, vite.config.ts), without requiring explicit declaration in project.json.
Nx daemon: A background process maintained by Nx that keeps the project graph analysis warm in memory, dramatically reducing the startup cost of and in large repos.
DAG (directed acyclic graph): The mathematical structure underlying the package dependency graph, nodes are packages, edges are dependencies, and there are no cycles.
topological order: An ordering of the nodes in a DAG such that for every directed edge from node A to node B, A appears before B in the ordering. The orchestrator uses topological order to ensure that dependencies run before their dependents.
upstream: In the dependency graph, a package is upstream of another if the other depends on it (directly or transitively). Upstream packages must build before downstream ones.
downstream: A package that depends on (directly or transitively) another package. Downstream packages are built after their upstream dependencies.
false positive (caching): A cache hit that returns a stale result because a relevant input was not declared and changed without the cache key reflecting it. The task is served from cache but should have been rerun.
false negative (caching): A cache miss that causes a rerun when the result was actually unchanged, because an irrelevant file was declared as an input and changed. The task reruns unnecessarily.
affected set: The set of packages whose task outputs could have changed given a set of source file changes. Computed from the changed files plus the dependency graph. Central to rung 6.

Going Deeper.

Read:
Turborepo documentation, the "Core Concepts" section on task dependencies and configuration reference for turbo.json. Pay particular attention to the inputs/outputs reference and the filtering syntax.
Nx documentation, "Nx Concepts" on the project graph, target defaults, and named inputs. The namedInputs.production pattern is worth studying in detail.
The run summary output from your own repo after completing the artifact above. Read every line. If a task's duration surprises you, investigate before moving on.

Practice:
Add a fourth task type to your pipeline, for example, that runs and depends on but produces no outputs. Verify it appears in the run summary and runs after upstream builds.
Intentionally mis declare a task's outputs (point to the wrong path) and observe what happens on a second run when the cache tries to restore. Then fix it.
Run (or ) and read the machine readable task graph. Can you spot the topological order in the output?

Bridge to rung 6:
Everything you just configured, the inputs globs, the outputs paths, the dependsOn relationships, becomes the raw material for the affected only builder in the next lesson. Rung 6 adds one more input to the picture: a git base ref. By comparing inputs against what has changed since that ref, the orchestrator can compute which packages in the graph need to run at all and skip the rest entirely. The pipeline you wrote here is already correct for that purpose; rung 6 just activates the "skip unchanged" layer on top of it.


Part 9. Affected And Incremental Builds.

L06: Affected and Incremental Builds from the Graph.
The question that makes big monorepos viable: Compare against a base ref, map changed files to packages, walk the graph, and run only what a change can possibly affect.

Tier: Intermediate Lesson handle: A demonstrated affected only run against a base ref showing a leaf change rebuilds little while a shared library change fans out, with the input config that makes it correct.

Intuition.

Imagine you are the charge nurse at a busy emergency room on a Saturday night. The waiting room has sixty people in it. A bus accident just arrived, five passengers with real injuries. Your job is not to examine all sixty people in the waiting room before touching the bus patients. Your job is triage: figure out who is actually hurt, and figure out whether anyone in the waiting room has a condition that is directly linked to the bus accident (say, a family member who was in the vehicle and followed on their own). Treat the injured. Treat the connected. Leave the sixty year old with a sprained ankle from yesterday's gardening entirely alone, they will be seen in turn, but they are not part of this incident.

That is exactly what an affected build does in a monorepo.

Your monorepo is the waiting room. Every package is a patient. When a pull request arrives, the question is not "should we rebuild and test everything?", it is "which packages were directly changed, and which packages depend on those changes, transitively?" The directly changed packages are the bus passengers. Their downstream dependents are the family members who followed. Everyone else stays in their seat.

This analogy carries further than it seems. The charge nurse's triage only works if the intake records are honest, if a patient was brought in with a head injury but the intake form says "sprained wrist," triage will make the wrong call. Likewise, affected builds only work if the tool has honest, complete information about what each package actually reads when it runs. We will come back to this. The integrity of the whole scheme depends on it.

One more thing the analogy gives us: the size of the affected set is not a fixed property of the monorepo, it is a property of the package graph topology. A well designed ER routes patients so that a bus accident does not require waking up the whole hospital. A well designed monorepo factors shared code into small, stable, well bounded packages so that most changes stay local. The graph is not just an intellectual curiosity from Rung 4. It is the structural lever that controls how much work CI actually has to do.

What's Actually Happening.

The core question.

A monorepo with fifty packages could, in theory, run every build and every test on every pull request. That strategy works at small scale and collapses at large scale. The builds get slower. Developers start ignoring flaky tests in packages they did not touch. CI costs balloon. The monorepo, which was supposed to make things easier, becomes a tax on every change.

The way out is a simple, precise question: given this specific set of changed files, which packages could possibly be affected?

"Could possibly be affected" is the right framing. You are not asking "which packages will definitely behave differently." You cannot know that statically. You are asking which packages have a logical dependency, direct or transitive, on something that changed. Any package in that set might be affected. Any package outside that set cannot be affected (assuming the dependency graph is complete and honest).

This is a conservative approximation that errs toward doing more work, not less. A false negative, skipping a package that should have run, is dangerous. A false positive, running a package unnecessarily, is merely wasteful. Given that asymmetry, tools always err toward inclusion.

Step 1: Pick a base ref.

The very first thing an affected computation needs is a starting point for the diff. You need to ask: "changed compared to what?"

In local development, the natural base is often the main branch. In CI, it is typically the merge target, the branch the pull request wants to merge into. The tool computes the set of files that differ between your current HEAD and that base ref.

This is where the concept of merge base matters. When you branch off main and make two commits, shows you the files you changed plus anything that landed on main after you branched. That is often not what you want, it would make your affected set include packages touched by other people's recent merges that have nothing to do with your change. Most tools use implicitly (or the three dot diff notation), which finds the common ancestor between your branch and the base and diffs from there. The result is: "what did I change relative to where I branched from?"

Understanding this distinction matters when things go wrong. If your affected set is suspiciously large, the first thing to check is whether the base ref is resolving to the right commit.

Step 2: Map changed files to packages.

Once you have the set of changed files, you need to know which package owns each file. This is straightforward: every package has a root directory. A changed file at belongs to the ui package. A changed file at belongs to the dashboard app.

The mapping is done by the tool (Turborepo, Nx, etc.) based on the package locations it already knows from workspace configuration. This is one reason workspace configuration must be accurate, if a package exists but is not declared in or the workspaces field, its files cannot be mapped, and changes to it will be invisible to the affected computation.

Step 3: Walk the graph to find dependents.

Now you have the set of packages that were directly changed. But a change to a package also potentially affects every package that depends on it, directly or transitively. This is the graph walk.

The walk is downstream: starting from each directly changed package, follow the edges in the direction of "who depends on this?" and collect every package you reach. The result is the affected set: the directly changed packages plus all their transitive dependents.

This is a standard graph traversal, breadth first or depth first, it does not matter, over the dependency graph you learned about in Rung 4. The traversal uses the same graph edges that the task orchestrator uses for ordering in Rung 5. The graph is doing a lot of work in this rung.

Asymmetric fan out: leaf vs. shared library.

This is the most important thing to internalize at Rung 6, and it is worth dwelling on.

Consider two kinds of packages in a typical monorepo:

A leaf app, say, depends on several shared packages, but nothing depends on it. It is a sink in the graph: edges come in, nothing goes out. When you change a file in, the affected set is exactly one package: itself. The graph walk from that node finds no downstream dependents, so the walk terminates immediately. CI runs one package's build and tests. Fast.

A shared base library, say, is depended on by eight other packages, and those packages are depended on by five apps. When you change a file in, the affected set is plus all eight of its direct dependents plus all five apps that depend on those eight packages, potentially fourteen packages, each of which must be built and tested. The graph walk fans out broadly. CI has a lot to do.

This asymmetry is not a flaw in the affected algorithm. It is the correct behavior. A change to genuinely might break everything that depends on it, and the only way to be confident is to run those builds and tests. The asymmetry is the system working as designed.

A leaf change terminates the graph walk immediately; a shared library change fans out through every transitive dependent.

But the asymmetry has a practical implication for how you design the graph. A shared package that everything depends on is a high blast radius package. Every change to it is expensive. If is a sprawling grab bag of unrelated utilities, date formatting, HTTP helpers, string manipulation, color constants, then a change to one utility needlessly triggers rebuilds of everything that only uses the other utilities. The correct response is not to game the affected algorithm. It is to factor into smaller, more focused packages with smaller, more honest dependency sets. Then a change to only fans out to packages that actually use dates. This is one of the strongest practical arguments for good package boundary hygiene.

Correctness depends on honest inputs.

Here is where the ER analogy snaps back into focus. The affected algorithm is only as trustworthy as the inputs it uses to determine "did this package change?"

By default, a tool like Turborepo or Nx considers a package changed if any file in its source directory changed. But a build task might also read files outside that directory, a shared tsconfig.base.json at the repo root, an file, a lockfile. If you change tsconfig.base.json but the tool does not know to include it as an input for all TypeScript build tasks, those tasks will not appear in the affected set even though their outputs might genuinely change. The affected computation will produce a false negative: packages are skipped that should have run.

False negatives are the dangerous failure mode. A false positive, running a package unnecessarily because you over declared its inputs, wastes CI time. A false negative ships a broken build because the tool told CI "nothing to do here" when there was actually something to do.

Tools let you declare task inputs explicitly:

In turbo.json:

In nx.json (or a package level project.json):

The principle is: inputs should be the complete set of files that, if changed, could produce a different output. Not just the source files. Think about config files, environment files, generated code, the lockfile (since a dependency version bump can change behavior), root level scripts. If you are unsure whether something should be an input, the safe choice is to include it.

A subtle case: deleting a file is a change. If you remove a source file from a package, that package's build output will likely differ, and so will any package that imports from it. The git diff captures deletions alongside modifications and additions. The affected algorithm handles deletions correctly as long as the package mapping is still intact, which it always will be, because you are diffing against the base ref where the file existed.

What "incremental build" means in this context.

The phrase "incremental build" gets used in two related but distinct ways, and it is worth being precise.

The first meaning is what this lesson is primarily about: you run builds only for the affected set, skipping packages that are provably unaffected. The unaffected packages have not run at all, they are simply skipped. This is incremental at the package level.

The second meaning is within a single package: a compiler (TypeScript's mode, for example) can reuse prior work by checking whether individual source files have changed since the last compilation and only reprocessing the ones that have. This is incremental at the file level, within a single package.

Both kinds of incrementalism use the same underlying idea, "nothing changed here, so the previous result is still valid", but they operate at different granularities. At Rung 6, we are focused on the first kind. The second kind (which involves build caches and tsbuildinfo files) connects forward to Rung 9's discussion of TypeScript project references.

The relationship between affected builds and caching (Rung 7) is close but distinct. The affected algorithm tells you which packages need to run. Caching tells you whether a package that needs to run actually needs to re execute, or whether a prior execution with the same inputs already produced the right output. You can have affected builds without caching (run the affected set from scratch every time). You can have caching without affected computation (run everything, but cache individual tasks). At scale, you want both: first narrow the set to what is affected, then cache within that set so that even affected tasks are often cache hits because the content hash matches.

Base ref subtleties in CI.

In local development, you typically have a full git history and can reference reliably. CI environments introduce complications.

Shallow clones are the most common trap. Many CI providers, by default, clone with a limited depth, often just enough to check out the current commit. If the base ref  is not within that shallow history, will fail or return a nonsensical result, and the affected computation will silently break. The fix is to configure your CI runner to fetch enough history, or to fetch the base ref explicitly before running affected commands.

For example, in a GitHub Actions workflow, you might need:

Setting fetches the complete history, which is always safe but slower. Some teams instead fetch only the specific base ref they need.

The ref must exist locally. If you pass to an affected command but the remote tracking ref has not been fetched, the tool will error. Always ensure the base ref is fetched before running affected computations in CI.

Branch vs. merge base semantics. If your CI runs on every commit to a feature branch (not just on the PR), your base ref is still the merge target, not the previous commit. Running computes "what changed in the last commit", which is useful for certain workflows but not the same as "what is different from the main branch." Make sure you are asking the right question for your CI setup.

The Workflow (Copy This).

This workflow uses both Turborepo and Nx syntax because teams differ. Choose the one that matches your toolchain. The concepts are identical; only the CLI flags differ.

Setup assumption: you have a monorepo with at least three packages: a shared library, a component library  that depends on, and an application  that depends on both. This gives you a short chain to observe fan out on.

Step 1: Make sure your base ref is fetchable.

Step 2: Make a leaf change and observe the affected set.

Edit one file inside, add a comment to a component, anything trivial. Stage and commit it (or just leave it staged; most tools work from HEAD or from the working tree).

With Nx:

This prints the list of affected project names. You should see only web (or whatever your app package is named). The shared libraries are untouched and have no downstream dependents to fan out to.

Then run the affected tasks:

Observe the run summary. Only web built and tested. The others were skipped.

With Turborepo:

The syntax means "packages changed relative to, plus their dependents." Again, with only changed, only runs.

Step 3: Make a shared library change and observe fan out.

Revert your leaf change. Now edit a file inside, the shared base library. Commit or stage it.

Run the same affected command:

Now you should see utils, ui, and web, every package that transitively depends on utils. The walk from utils found ui (which directly depends on utils) and web (which depends on both ui and utils). Every node downstream is included.

Run the tasks:

Observe: all three packages run, in topological order. utils builds first, then ui (which needs the built utils), then web (which needs both).

Step 4: Inspect and correct your input configuration.

Open your turbo.json or nx.json and find the task definitions for build and test. Check whether the inputs include:
All source files inside the package
Any shared config files at the repo root that affect the task (e.g., tsconfig.base.json, jest.config.base.js)
The lockfile, if a dependency version change could change behavior

Add any that are missing. This is not optional, missing inputs are future false negatives waiting to happen.

Step 5: Verify CI base ref handling.

Open your CI configuration file ( or equivalent). Confirm:
The checkout step fetches enough history to include (or your merge target).
The affected command explicitly specifies the base ref rather than relying on a default that might not be set in all environments.
The base ref is fetched before the affected command runs.

Produce the Artifact.

The artifact for this lesson is a two part side by side record plus the input config that makes it trustworthy. Format it as a document you commit to your repo's folder or add as a comment in a code review.

json

"tasks":
"build":
"dependsOn": " build",
"inputs":
"src/",
"package.json",
"tsconfig.json",
"././tsconfig.base.json",
"outputs": "dist/",
"test":
"dependsOn": "build",
"inputs":
"src/",
"/ tests /",
"jest.config.",
"././jest.config.base.js",
"outputs":

json

"targetDefaults":
"build":
"dependsOn": " build",
"inputs":
" projectRoot /src/",
" projectRoot /package.json",
" workspaceRoot /tsconfig.base.json",
"outputs": " projectRoot /dist",
"test":
"inputs":
" projectRoot /src/",
" workspaceRoot /jest.config.base.js"

yaml.github/workflows/ci.yml (excerpt).
uses: actions/checkout@v4
with:
fetch depth: 0 full history so origin/main is reachable
name: Fetch base ref
run: git fetch origin main
name: Run affected builds
run: npx nx affected t build test base=origin/main head=HEAD

Pitfalls.

Pitfall 1: The shallow clone trap

The tell: your CI affected run returns zero affected packages even when files clearly changed, or it errors with a message about a missing ref or unknown object. Alternatively, it returns an enormous affected set, everything, because it cannot find the merge base and falls back to comparing against the initial commit.

Fix: add to your checkout action (or the equivalent for your CI provider). If full history fetches are too slow, at minimum fetch the specific base branch: and tune the depth until the merge base is reachable. Document the depth you chose and why.

Pitfall 2: Trusting affected with dishonest inputs

The tell: a build passes CI on the PR, then breaks after merge, and the only change was in a shared config file (e.g., tsconfig.base.json, the root, a shared Jest config). The affected computation did not include that config file as an input for the relevant tasks, so changes to it were invisible.

Fix: audit your inputs declarations and ask: "What files, if changed, would make this task produce a different output?" Include every one of them. Pay special attention to files that live outside the package directory: root config files, generator templates, environment files. When in doubt, err on the side of over declaring. A false positive costs CI minutes. A false negative costs a broken main branch.

Pitfall 3: Equating "affected" with "changed"

The tell: a developer says "I only changed, why is being built?" They think affected means "changed packages only."

Fix: be explicit in your team's shared mental model. "Affected" means changed packages plus all their transitive dependents. The downstream packages must run because they might be broken by the upstream change, that is the entire point. A downstream package's build and tests are the only reliable way to detect a regression introduced by an upstream change. Document this in your contributing guide.

Pitfall 4: Assuming affected covers non code inputs by default

The tell: you upgrade a dependency in the root package.json (or run which changes the lockfile), and the affected set shows nothing, because no source files changed, just the lockfile.

Fix: declare the lockfile as an input for tasks where a dependency version change could affect output. In practice, it is often simpler to treat lockfile changes as "affect everything" by adding the lockfile to a global input. Both Turborepo and Nx support this at the targetDefaults level. Separately, be aware that some environment variables affect build output, if your build embeds NODE ENV or reads from, those are inputs too.

Pitfall 5: Ignoring that deleting a file is a change

The tell: a developer removes a utility function from and deletes the source file. CI runs the affected build, utils appears affected (correct), but downstream packages appear unaffected. Then those downstream packages fail at runtime because they imported the deleted function.

Fix: this is almost always a symptom of dishonest dependency declarations, the downstream packages were importing the deleted function but not declaring as a dependency in their package.json. If the dependency is properly declared, the graph walk will include those packages in the affected set. Rung 3's lesson on phantom dependencies is directly relevant: packages that accidentally resolve a dependency through hoisting rather than declaring it will not appear as dependents in the graph, and the affected algorithm cannot help them.

Pitfall 6: Using the wrong base ref for the context

The tell: you run thinking it will give you "everything I changed in this PR," but your PR has twelve commits. only shows the delta from the previous commit, not the full PR delta. You get a false negative for packages changed earlier in the PR history.

Fix: for PR level affected computation, always use the merge target branch as the base (, etc.), not. Reserve for "what changed in my last commit" use cases, which are useful in some local development workflows. In CI, tie the base ref explicitly to the PR's base branch, which CI providers typically expose as an environment variable (GITHUB BASE REF on GitHub Actions, for example).

Terms Used.
affected set: The union of directly changed packages and all packages that transitively depend on them. The complete set of packages that must run for a given change.
base ref: The git reference (branch, tag, or commit SHA) that defines the "before" state for computing the diff. Usually the merge target branch.
changed files: The set of files that differ between the current HEAD and the base ref, as computed by (typically using merge base semantics).
DAG (directed acyclic graph): The representation of package dependencies as a graph where edges point from dependents to dependencies, with no cycles.
dependent: A package that depends on another. If ui declares utils as a dependency, then ui is a dependent of utils. Dependents are downstream.
downstream: In the direction from a dependency toward the packages that use it. A change fans out downstream.
false negative (caching/affected): A case where a package is incorrectly excluded from the affected set (or incorrectly treated as a cache hit). It should have run but did not. Dangerous, can ship broken builds.
false positive (caching/affected): A case where a package is included in the affected set unnecessarily (or a cache miss fires when the output was actually the same). It ran when it did not need to. Wasteful but safe.
fan out: The spreading of the affected set through the graph when a shared package changes. A leaf change has zero fan out. A widely depended on package has high fan out.
incremental build: Running builds only for the part of the codebase that has changed, reusing prior results for the rest. At the package level, this means the affected set. At the file level within a package, it means tools like.
merge base: The most recent common ancestor commit between two branches. Used by (three dot syntax) to show what changed on one branch relative to where it diverged, excluding unrelated changes on the other branch.
monorepo: A single version controlled repository containing multiple packages or projects managed together.
package: A discrete unit of code in the monorepo with its own package.json, its own version, and its own declared dependencies.
shallow clone: A git clone that fetches only a limited number of recent commits rather than the full history. Common in CI for speed, but can make the base ref unreachable for affected computations.
task inputs: The set of files (declared in tool configuration) that, if changed, should invalidate a cached task result and cause the task to re run.
task outputs: The set of files produced by a task, declared in tool configuration so the cache knows what to store and restore.
topological order: An ordering of packages such that every package appears after all of its dependencies. Build tasks run in topological order to ensure dependencies are built before the packages that need them.
transitive dependency: A dependency you do not depend on directly but that you depend on through an intermediate package. If web depends on ui, and ui depends on utils, then utils is a transitive dependency of web.
transitive dependent: Symmetric to transitive dependency. If utils is a transitive dependency of web, then web is a transitive dependent of utils.
Turborepo: A JavaScript/TypeScript monorepo task orchestrator from Vercel. Affected filtering uses the syntax.
Nx: A monorepo build system and task orchestrator with first class affected computation via. Uses nx.json and project.json for configuration.
upstream: In the direction from a package toward the dependencies it relies on. The opposite of downstream.

Going Deeper.

Read.
The Nx documentation on affected: specifically the sections on and flags, and how Nx determines project boundaries for file mapping.
The Turborepo documentation on filtering: the flag supports several notations; (affected with dependents) and (affected with dependencies) are different and worth understanding.
Git documentation on three dot diff notation, understanding merge base semantics at the git level makes CI base ref issues much easier to debug.

Practice.
Add a package to your monorepo whose sole purpose is to hold shared TypeScript compiler config and eslint config. Make it a dependency of every other package in the inputs of your build tasks (even if it has no code of its own). Observe how a change to that config correctly fans out everywhere.
Deliberately introduce a missing input: remove tsconfig.base.json from your build inputs, change the base config, and run affected. Confirm that packages do not appear in the affected set when they should. Then restore the input and observe the correction. Seeing a false negative in a safe environment is the best way to internalize why honest inputs matter.
Run on a multi commit branch, then run and. Compare the two affected sets. Confirm that the first captures all cross commit changes and the second only captures the most recent commit's changes.

Bridge to Rung 7, Cache Engineer.

At this point you can reliably identify which packages need to run for any given change. Rung 7 takes the next step: even for packages in the affected set, you often do not need to re execute the task from scratch. If the content of the task's inputs, hashed together, matches a prior run, the output is already known. Rung 7 is about how that content addressed cache works, what a cache hit actually means, how local and remote caches differ in trust and scope, and the failure modes that corrupt a cache. The foundation is exactly what you built here: honest inputs declarations. Without them, the cache at Rung 7 is just as blind as the affected algorithm was before you declared your inputs correctly.


Part 10. Build Caching.

L07: Local and Remote Build Caching.
A task's cache key is a fingerprint of all its ingredients: same fingerprint, you already made this dish, serve the saved plate.

Tier: Advanced Lesson handle: Local caching shown (instant second run), remote caching configured so a second machine/CI reuses artifacts, plus a written note on cache key inputs and the trust model.

Intuition.

Imagine you run a restaurant kitchen. Every morning the prep cook arrives and makes the stock. It takes two hours. The next morning, nothing has changed, same ingredients, same recipe, same quantities. A smart kitchen would have labeled that pot of stock, stored it overnight, and said: "the fingerprint of this recipe matches yesterday's pot, heat it, don't remake it." An even smarter kitchen would have a shared walk in cooler so any chef in any of your five locations could pull that same pot without boiling a single bone.

A build cache is exactly this. When your orchestrator (Turborepo, Nx, or anything similar) is about to run a task, build, test, lint, whatever, it first computes a cache key: a single hash that represents the complete set of ingredients that affect this task's output. If it has seen that exact hash before, it already knows what the output will be. It skips the task entirely, restores the stored output files, and replays the captured log so your terminal looks exactly as if the task had run. From the outside the behavior is indistinguishable. From the inside, the task took zero time.

Two machines that hash the same inputs must get the same output, that is the core bet. If that bet holds, a remote cache makes the leverage enormous: your CI server runs the build once, stores the artifacts under their content addressed keys, and every developer who later runs the same unchanged code on their laptop gets an instant hit. You paid the compute cost exactly once, ever. The cache is the accounting system; the key is the ledger entry.

This lesson is about how those keys are computed, why they can go wrong in both directions (too narrow causes wrong hits, too broad destroys the hit rate), what the remote cache topology looks like, and how to think honestly about the security implications of sharing a cache across machines you do not fully control.

What's Actually Happening.

The Cache Key Is a Content Hash, Not a Timestamp.

Most build systems outside the monorepo world use file timestamps. "Has this file been modified since I last ran?" That is fast to check, but brittle: touching a file without changing its content causes a rebuild; checking out an older branch and back causes a rebuild; different machines with different clock skew produce different answers for the same content.

Content based caching abandons timestamps entirely. The key is derived from what the files actually contain, not when they were last touched. This makes it deterministic across machines and time: two engineers on opposite continents, both running on a clean checkout of the same commit with the same config, will compute identical keys and share the same cache entry. That is the property you need for remote caching to work at all.

Turborepo and Nx both use this model. When a task is about to run, the orchestrator collects the inputs, hashes them together in a stable way, and produces a hex string. That string is the cache key. It then checks the local cache directory (and, if configured, the remote cache endpoint) for an entry under that key. Hit or miss, it proceeds accordingly.

What Goes Into a Cache Key.

The key must capture every input that could change the output. The full list is roughly:

Source files declared as inputs. For a build task in, this is typically all TypeScript/JavaScript source files under that package, plus any asset files the build reads. In turbo.json you express this as a glob in the inputs array. If you omit a file that actually affects the build output, you have an incomplete key, more on that in Pitfalls.

Resolved versions of internal dependencies. If depends on, the cache key for ui's build must incorporate the current state of tokens. Turborepo handles this by including the output hash of each upstream task in the downstream task's key. Nx has a similar mechanism. This is why the dependency graph from rung 4 matters so deeply: the key is computed by walking the graph. A change deep in a shared library fans out into new keys for every dependent, forcing those dependents to rebuild and store new entries. That is correct behavior.

Resolved versions of external (npm) dependencies. Typically the lockfile is included as an input. The lockfile is a complete, deterministic record of every package version and its integrity hash. Including it in the key means any or that changes a package version automatically invalidates all affected keys.

Configuration files. The turbo.json or nx.json itself, the package's tsconfig.json, and any other config that the task reads. If you change your TypeScript compiler target and the config is not in the key, your compiled output silently changes while the key stays the same.

Relevant environment variables. This is the subtlest input. Any environment variable that your build process reads and that affects the output, NODE ENV, a feature flag variable, a build time constant, must be in the key. Both Turborepo (globalEnv / per task env) and Nx let you declare which env vars are inputs. If you forget one, you get cross environment bleed: a dev build's artifacts can be served from the CI cache even though CI builds with different environment settings, producing a silent wrong output hit.

The task command itself. If you change the build command in package.json from tsc to, the key changes. This is usually implicit: the orchestrator knows what command it is about to run.

Cache Hit: Restore and Replay.

When the orchestrator finds a matching key in the cache, it does two things:
Restores the output files. The stored artifact for a build task is the entire directory (or whatever outputs declares). The orchestrator unpacks those files into place, byte for byte, as if the task had just run.
Replays the captured log. The first time the task ran, its stdout and stderr were captured alongside the output files. On a hit, the orchestrator streams that captured log to your terminal. You see the same compiler messages, the same "compiled 42 files" line, indistinguishable from a real run.

This replay fidelity matters for tooling that parses build logs (some CI annotation tools, error reporters, status dashboards). The output should be exactly what a real run produces, which is only true if the build itself is deterministic, a requirement we will come back to.

The key is computed before anything runs, it decides whether the task executes at all.

Cache Miss: Run, Then Store.

On a miss, the task runs normally. When it finishes successfully, the orchestrator hashes the outputs, packages them into an artifact (typically a compressed archive), stores them in the cache under the key, and also stores the captured log. Subsequent runs, on this machine or any machine with access to the remote cache, will find the entry.

Note that the orchestrator only stores on success. A failed build does not pollute the cache with a broken artifact. (Some systems let you opt in to caching failures for debugging, but the default is sensible: only cache success.)

Local Cache: Your Machine's Private Store.

The local cache lives on your own machine, a directory on disk, typically inside a dotfile folder managed by the tool (for Turborepo it is by default; for Nx it is a similar local cache directory). It persists across runs in the same checkout and even across different branches, because the keys are content based, not branch based. If you switch branches back and forth, you still get hits for unchanged packages.

The local cache is only useful to you. It speeds up repeated local runs, the classic "I just ran and then ran it again to double check" scenario. The second run should complete nearly instantaneously for any package whose inputs have not changed. This alone is valuable, but it does not help your teammates or CI.

Remote Cache: Shared Leverage.

The remote cache is the same concept with a shared, network accessible backend. Instead of (or in addition to) checking the local disk, the orchestrator checks a remote endpoint: an S3 compatible store, Vercel's hosted Turborepo remote cache, Nx Cloud, or a self hosted equivalent. The protocol is simple: GET by key to check for a hit and download the artifact; PUT by key to upload a new artifact after a successful run.

The leverage is enormous. Consider a typical CI workflow: a developer merges a PR, CI runs, and produces build artifacts for every package. Every other developer who pulls that same commit and runs locally will hit the remote cache for every unchanged package. They never compile those packages on their machine. They just download the result. The compute was paid once, by CI, and shared with the whole team indefinitely.

The reverse direction works too: a developer builds locally, their results get stored in the remote cache, and the next CI run (if it runs the same inputs) can skip those tasks. In practice CI usually runs from a fresh state so the developer to CI direction is less common, but it is possible.

Turborepo remote cache is hosted on Vercel's infrastructure for Turborepo users. You authenticate by providing a token (usually via an environment variable or a + flow that associates the repo with a Vercel team). Self hosting is also supported using an S3 compatible API.

Nx remote cache works similarly. Nx Cloud is the hosted option; there is also a self hosted Nx Cloud option and a community ecosystem of adapters for various storage backends.

In both cases, the artifact format is the same as local: a compressed archive of output files plus the captured log, stored under the content addressed key.

Determinism: The Bet the Cache Makes.

Caching is only correct if your build is deterministic: given the same inputs, the task always produces byte for byte identical outputs. If it does not, then two machines that hash the same key might produce different artifacts, and the cache will serve whichever one was stored first, invisibly wrong.

Common sources of non determinism:
Timestamps embedded in output. Some code generators or bundlers embed the current date/time into output files. Two runs of the same inputs produce different bytes.
Random or non stable ordering. JSON.stringify on a Set, object key ordering that differs across Node versions, unstable sort in test output, any of these cause outputs to differ.
Reading undeclared files. If your build script reads a file that is not in the declared inputs, that file's contents affect the output but not the key. This is both a determinism hazard (the file might differ across machines) and an incomplete key hazard.
Relying on network resources at build time. A build that fetches a remote resource will produce different output if the resource changes, but the cache key does not know about it.

The discipline of deterministic builds is not primarily about caching, it is just good engineering. But caching makes the cost of non determinism concrete and visible: you get wrong artifacts served silently, with no error, often for days before anyone notices.

Environment Variables: Inclusion and Exclusion.

Environment variables deserve a dedicated section because they are the most commonly misconfigured input category.

The rule is: any env var that your task reads and that affects its output must be declared as a cache input. If causes your bundler to enable minification and tree shaking, and disables them, then NODE ENV must be in the key. If it is not, a production artifact stored under a key that was computed without NODE ENV will be served to a development build, and vice versa. The artifact is wrong, silently.

The opposite failure is also real: declaring too many env vars as inputs. If your CI sets hundreds of environment variables (runner metadata, job IDs, timestamps, auto injected secrets) and you include all of them in the key, every CI run computes a unique key and you never get a remote hit. The hit rate collapses to zero.

The right approach is to enumerate only the env vars that materially affect task output. For most build tasks that is a small list: NODE ENV, perhaps VITE APP ENV or similar build time substitution variables, and nothing else. For test tasks it might be even shorter. Secrets should almost never affect build output, if they do, that is usually a design smell (you are probably embedding a secret in a built artifact, which is its own problem).

This also connects to the trust model: if secrets are not in the key, they are not in the cached artifact either. Good.

The Trust Model of a Shared Cache.

This is the part of caching that people think about least and that has the highest blast radius when wrong.

When you configure a remote cache, you are telling every machine that connects to it: "trust the artifacts stored here as if you had built them yourself." That is a strong claim. It means: whatever is stored at key abc123, I will unpack those files into my directory and run them, without question.

The threat model for a compromised cache is not exotic. If an attacker can write to your remote cache, they can store a poisoned artifact under a legitimate key. The next machine that gets a hit for that key unpacks malicious files. In a CI/CD context where those files might be deployed to production, the consequences are severe.

Write access vs read access. Most remote cache implementations distinguish between a token that can read and write and a token that can only read. For CI pipelines that do the authoritative build and populate the cache, write access makes sense. For developer machines pulling artifacts, read only access is a more conservative posture, developers benefit from the cache without being able to corrupt it. This is worth setting up explicitly rather than sharing one omnipotent token everywhere.

Who can push to the cache. In a team setting, every developer with write credentials can store artifacts under any key. A malicious or compromised developer machine could push a poisoned artifact. This is the same risk as a compromised CI runner. Control write access at least as carefully as you control deploy access.

Cached logs may contain secrets. When a task runs, its full stdout and stderr are captured as part of the artifact. If your build process logs an API key, a database URL, or any other secret, even accidentally, as part of a debug dump, that secret is now stored in the remote cache and will be replayed in the terminal of every machine that hits that cache entry. This is a real exposure vector. Audit what your build and test tasks print to stdout.

Self hosted vs managed. A managed cache (Vercel, Nx Cloud) means a third party holds your artifacts. For open source projects or teams with relaxed security requirements this is fine. For regulated environments or sensitive IP, a self hosted cache on infrastructure you control is the appropriate choice. Both options exist; the tradeoff is operational overhead vs data sovereignty.

The Workflow (Copy This).

This workflow assumes you are using Turborepo. The concepts map directly to Nx with different config file names and commands.

Step 1, Verify your local cache is working.

In a monorepo with a turbo.json that declares a build task, run:

Watch the output. Every task will run, compile, and print its normal output. At the end, Turborepo prints a summary showing how many tasks ran, how many were cached, and the total time.

Now run the exact same command again, without changing anything:

Every task that produced output should now show or a cache hit indicator. The second run should be dramatically faster, often just a few seconds for a large repo, regardless of how long the actual builds take. The output for each task is replayed from the captured log.

If a task is not hitting the cache, check: (a) does it declare outputs in turbo.json? A task with no declared outputs has nothing to cache. (b) Did any input file actually change between runs?

Step 2, Inspect your task's declared inputs and outputs.

Open turbo.json and find the pipeline entry for the task you care about. A well configured build task looks roughly like:

Ask yourself: is there any file my build reads that is not covered by inputs? Is there any env var my build substitutes into the output that is not declared in env? Write down your answers, you will use them in the artifact below.

Step 3, Declare env vars that affect output.

Add an env array to the task:

List only the variables that actually change the output. Run with different values of those variables and confirm you get different cache keys (i.e., a miss when you change the value, then a hit if you run again with the same value).

Step 4, Configure the remote cache.

For Turborepo with the hosted Vercel remote cache:

After linking, turbo.json gets no changes, the remote cache is transparent. The next will attempt to read from and write to the remote cache automatically.

For a CI environment where interactive login is not possible, set the TURBO TOKEN and TURBO TEAM environment variables (or TURBO REMOTE CACHE SIGNATURE KEY if you are using self signed artifact verification). Consult your remote cache provider's CI integration docs for the exact variable names, do not rely on this lesson for current API details, as these change across versions.

For Nx, the equivalent is configuring nx.json with a cacheableOperations list and enabling Nx Cloud via or by setting the nxCloudAccessToken in nx.json.

Step 5, Verify a remote cache hit on a second machine.

The definitive test: run the build on machine A, then on machine B (or in a fresh CI job) with identical inputs and the remote cache configured.

On machine B:
Checkout the same commit.
Install dependencies (same lockfile, same resolved versions).
Run.
Every package whose inputs have not changed should show a cache hit. The artifacts are downloaded from the remote cache rather than rebuilt.

If you see misses where you expect hits, the usual suspects are: a machine specific env var being included in the key, a file that differs between machines (perhaps a local config file that was not d), or a lockfile that differs because one machine ran loosely.

Step 6, Set up read vs write tokens for CI vs developers.

In your CI environment, use a full read write token. For developer machines, consider issuing a read only token if your remote cache provider supports it. This limits the blast radius of a compromised developer machine: they can benefit from the cache but cannot corrupt it.

Document which environment variables carry which tokens, and rotate tokens if you suspect a leak.

Produce the Artifact.

Write the following note and store it as in your monorepo's or folder. Fill in the blanks for your actual project.

Pitfalls.

Pitfall 1: Incomplete inputs cause stale hits

The most dangerous failure mode in build caching is not a miss, it is a wrong hit. You change a file, run the build, and the orchestrator says "cache hit" and serves old output. Nobody notices until a bug ships to production that you thought you had fixed.

The tell: your code change seems to have no effect even after rebuilding. The compiled output does not reflect the source change you made.

Fix: audit the inputs declaration for every task against what the task actually reads. Add missing globs. A common culprit is a shared config file at the repo root (, postcss.config.js, a root level ) that is read by many packages but not declared as an input in any of them. Add a globalDependencies (Turborepo) or similar global inputs list to cover these.

Pitfall 2: Non deterministic builds poison the cache

If your build produces different bytes on each run for the same inputs, embedded timestamps, random IDs in output, unstable sort order, then the first run stores an artifact, and every subsequent run that hits that key gets that exact artifact, even if a fresh build would produce something different. If the non determinism is in test output (random ordering, timing dependent results), tests might pass in cache but fail when actually run.

The tell: a task that always produces a cache hit but whose output looks slightly different from what you expect. Or a task that passes in CI but fails locally even on unchanged code.

Fix: eliminate sources of non determinism from your build. For timestamps, use a build time constant derived from git commit SHA or the current date formatted to day only precision if necessary. For unstable sort, sort explicitly. For test randomness, fix the RNG seed or sort test output before asserting.

Pitfall 3: Secrets leak through cached logs

When a task runs, every line it prints to stdout and stderr is captured and stored in the cache artifact. If your test suite dumps environment variables on startup, or your build script logs an API key in a debug line, or your ORM logs a database connection string, all of that is in the cache, replayed verbatim on every machine that hits that entry.

The tell: running on a fresh machine and seeing connection strings or API keys printed to the terminal, even though that machine has no such credentials configured.

Fix: audit what each task prints. Remove debug logging that includes credentials. If you must log connection info for local debugging, gate it on an env var that is explicitly excluded from the cache key and never set in CI.

Pitfall 4: Unrestricted remote cache write access

If every machine, every developer laptop, every fork's CI runner, every contractor's machine, has full write access to your remote cache, any of them can store an artifact under any key. An attacker with compromised credentials (or simply a developer who accidentally introduced malicious code) can store a poisoned artifact that will be served to every machine that hits that key.

The tell: there is no "tell", this is a latent risk. The tell is when you realize you have been sharing write tokens broadly without thinking about it.

Fix: adopt a read/write split. Issue write tokens only to your canonical CI runners (the ones running on the main branch or tag pushes). Issue read only tokens (if your provider supports them) to developer machines and fork CI. Rotate all tokens when anyone with access leaves the team.

Pitfall 5: Caching tasks with side effects

Some tasks should never be cached because their value is precisely the side effect, not the output files. Deploying, publishing to npm, sending notifications, updating a database, these must run every time they are triggered, not be replayed from a cached "we already deployed this" log.

The tell: a deploy or publish task is declared in your pipeline with outputs, and the orchestrator skips it on a second run because it "already ran", even though the deployment target was rolled back.

Fix: for tasks that have side effects, either do not declare them as cacheable (in Turborepo, omit outputs; in Nx, exclude from cacheableOperations) or remove them from the regular pipeline and invoke them directly outside the orchestrator. A deployment is not a build artifact; do not treat it like one.

Pitfall 6: Over broad inputs destroy hit rate

The opposite of Pitfall 1: you include too much in the inputs. You include the entire repo root in every package's inputs glob. You include every environment variable your CI injects, including runner IDs and job timestamps. Every run computes a unique key and you never get a hit. The cache exists but is useless.

The tell: hit rate is near zero in remote cache dashboards. Every run takes the same amount of time as a cold build. Checking the reported cache key, it changes on every run even when nothing meaningful has changed.

Fix: narrow your input globs to what each package actually reads. For the root, only include config files, not source. Explicitly list env vars to include rather than including all of them. If an env var does not affect build output, it must not be in the key.

Terms Used.

build cache, A content addressed store of task outputs and logs, keyed by a hash of all declared task inputs. Allows a task to be skipped when its inputs have not changed.

cache key, A hash (fingerprint) computed from all declared inputs of a task: source files, config, lockfile contents, dependency output hashes, and declared environment variables. Two runs with identical inputs produce identical keys.

content hashing, Deriving a hash from the actual bytes of a file, rather than from its name or modification timestamp. The foundation of a correct build cache.

cache hit, The condition where the orchestrator finds a stored artifact for the current cache key. The task is skipped; its outputs are restored and its logs are replayed.

cache miss, The condition where no stored artifact exists for the current cache key. The task runs normally, and its outputs and logs are stored upon successful completion.

local cache, A cache stored on disk on a single machine. Speeds repeated local runs but is not shared across machines.

remote cache, A cache stored on a shared network backend (hosted service or self hosted object storage). Allows artifacts produced on one machine to be consumed on any other machine with access.

Nx Cloud, Nx's hosted remote cache and distributed task execution service.

deterministic build, A build that produces byte for byte identical output given the same inputs, regardless of the machine, time, or environment it runs on. Required for caching to be semantically correct.

cache poisoning, The act of storing a malicious or incorrect artifact in the cache under a legitimate key, causing other machines to receive and use that bad artifact on a cache hit.

cache trust boundary, The security perimeter around write access to a cache. Everything inside the boundary (machines with write credentials) can produce artifacts that will be trusted by all consumers.

task inputs, The complete set of files, env vars, configuration, and dependency outputs that determine a task's output. Must be declared explicitly for the cache to be correct.

task outputs, The set of files (and captured logs) produced by a task and stored in the cache on a miss.

false positive (caching), A cache hit that serves an incorrect artifact because the declared inputs were incomplete. The most dangerous cache failure mode.

false negative (caching), A cache miss that forces a rebuild even though the inputs have not meaningfully changed. Hurts performance but is always safe.

globalEnv / env (turbo.json), The fields in Turborepo's task configuration where you declare which environment variables should be included in the cache key.

globalDependencies, A Turborepo field for declaring files at the repo root that, if changed, should invalidate all task cache keys.

fan out, The propagation of a cache key invalidation from a changed package through all of its downstream dependents in the dependency graph.

Going Deeper.

Read: Consult the official Turborepo docs on caching (the "Caching" section of turborepo.com/docs) and the Nx docs on computation caching. These are the authoritative sources for current API details, field names, token formats, and provider specific options change across versions.

Practice: After getting a remote cache hit working, deliberately introduce a non determinism: add to something your build embeds in output, run twice, and observe that you get a hit even though the output is different. Then remove it and verify hits are correct again. This makes the failure mode viscerally real.

Practice: Try creating a wrong hit on purpose: declare an input glob that omits a config file your build reads, change that config file, run the build, and confirm you get a stale hit. Then add the file to the inputs and verify you get a miss followed by a correct hit. The gap between "what the tool knows about" and "what your build actually reads" is the most important thing to understand at this level.

Bridge to Rung 8: All of the caching machinery in this lesson, the dependency graph, the fan out of invalidations, the task inputs and outputs, rests on a clean package graph. But as a monorepo grows, packages start importing from each other in ways that were not intended: a UI component reaches into a backend utility package, a shared config package grows to include runtime logic, circular chains form that the graph technically handles but that no human intended. The caching system will dutifully propagate those unintended connections into your key computations, making far more tasks invalidate together than should. Rung 8 is about enforcing explicit, documented boundaries on your packages, controlling the public surface of each package and using dependency rules to prohibit imports that violate architectural intent. A clean boundary graph makes caching faster (smaller affected sets) and the repo legible to engineers who did not build it.


Part 11. Boundaries And Dependency Rules.

L08: Package Boundaries and Enforced Dependency Rules.
Boundaries are load bearing walls: Give each package a deliberate public surface and enforce who may depend on whom, or watch the graph rot into a hairball nobody can safely refactor.

Tier: Advanced Lesson handle: An enforced boundary rule (Nx tags/constraints or equivalent lint config) that fails CI on a forbidden import, plus a one paragraph rationale for the layering it encodes.

Intuition.

Imagine you are renovating a house that was built by a succession of weekend warriors who each added rooms without ever consulting a blueprint. The first owner knocked a hole in the kitchen wall to reach the dining room faster. The second decided the bathroom wall was in the way and removed it. The third needed wiring for a new outlet and just ran cables through whatever cavity was handy. By the time you arrive, every wall has been opened, patched, re opened, and re patched. You want to move the kitchen. You pull one stud and three rooms shift because nobody documented which walls were load bearing and which were just partition walls. The work grinds to a halt. You need a structural engineer, not a contractor.

Software packages in a monorepo are exactly those walls. When nobody enforces which walls are structural and which are decorative, every developer takes the path of least resistance: they reach straight through to whatever internal file gives them what they need right now. They import directly because it is three keystrokes faster than asking the checkout team to expose a proper API. Nobody objects, because the code works and CI stays green. But over weeks and months, this pattern compounds. Soon is imported by seven packages across three different product areas. The checkout team cannot change its signature without touching all seven callers. The checkout team cannot move the file without breaking all seven callers. The checkout team cannot even be confident which callers exist without running a global grep. The graph has become a hairball: structurally undocumented, impossible to refactor safely, and expensive to reason about.

Boundary architecture is the discipline of deciding, explicitly and up front, which surfaces are public and which are private, and then enforcing those decisions automatically so that no individual developer's shortcut can silently undermine them. A boundary rule that lives only in a README is not a boundary rule, it is a suggestion, and suggestions erode. A boundary rule that breaks CI is a structural constraint. It costs one engineer an hour to set up. It saves every engineer on every team from months of accidental coupling.

What's Actually Happening.

The Failure Mode Without Rules.

Without enforced boundaries, the dependency graph drifts in a predictable direction. It drifts toward maximum coupling.

Here is why. Every developer optimizes locally. Faced with a task, they look for existing code that solves their immediate problem. When they find a function in another package, even deep inside that package's folder, importing it is trivially easy. There is no friction. The editor autocompletes the path. The tests pass. The PR merges. Nobody was harmed today.

The harm is deferred and distributed. Each of those "harmless" shortcuts adds one edge to the dependency graph. After a hundred such shortcuts, the graph has dozens of unexpected edges. No single engineer owns the full picture. The package that was supposed to be a stable utility library now depends, transitively, on an application level config that only makes sense in one runtime context. The feature package that was supposed to be reusable across two products now imports from a sibling feature package, creating a soft coupling that nobody explicitly chose but everyone must now navigate.

The technical term for the end state is a dependency hairball: a graph so densely connected that the affected set of almost any change is "everything." This is the death of incremental builds. It also makes architectural decomposition, extracting a package into a separate service, splitting one product team into two, onboarding a new engineer onto a single domain, wildly expensive.

Public Surfaces: The exports Field and the Barrel File Convention.

The first line of defense is simply deciding what a package publishes. A package should declare one entry point, or a deliberate, small number of them, and consumers should depend only on that surface.

In modern Node.js ecosystems, the exports field in package.json is the formal mechanism. When a package declares, any import that attempts to reach will fail at module resolution time if you configure your package manager and TypeScript correctly. The exports field is an access control list built into the package contract itself.

Inside the package, the common pattern is a barrel file: a root index.ts that re exports only what the package intends to be public. Everything else, the implementation files, internal helpers, framework specific adapters, lives under or and is simply never re exported. The public surface is explicit by construction: if it is not in index.ts, it is not part of the API.

This matters for several reasons that go beyond aesthetics. A small, explicit public surface is:
Easier to stabilize. You can commit to backward compatibility for the dozen things you export, while freely refactoring the two dozen things you do not.
Easier to document. The barrel file is a living table of contents for what the package offers.
Easier to audit. When a dependency graph analysis tool lists the edges from package A to package B, it is listing edges to the public surface of B, not to some arbitrary internal file that B's author never intended to be an API.
Easier to version. When you reach rung 9 and start thinking about Changesets and semver, the only changes that trigger a version bump are changes to the public surface. If your surface is vague, every internal refactor becomes a potential breaking change.

Deep imports, are the anti pattern that bypasses all of this. They are the equivalent of drilling directly through a load bearing wall instead of using the door.

Encoding Who May Depend on Whom.

Even with well designed public surfaces, you still have the question of topology: which packages are allowed to import which other packages at all, regardless of what they import. This is where dependency constraint rules come in.

The insight is architectural: the dependency graph is not just a technical artifact, it is an architectural document. It encodes decisions about layering, domain ownership, and coupling. If you allow those edges to be created without any constraint, the document is written by accident rather than intention. If you enforce constraints, the document is written by design.

The simplest useful constraint is a layering rule:
Apps may depend on anything below them: features, utility libraries, shared configuration.
Features may depend on utility libraries and shared configuration, but not on other features (unless the two features have an explicitly documented composition relationship) and never on apps.
Utility libraries are the most constrained: they may not depend on features, and they certainly may not depend on apps.

Every arrow points downward, an edge running the other way is exactly what the constraint rules exist to block.

This forms a directed layer: apps at the top, utils at the bottom, features in the middle. Dependencies always point downward, never sideways or upward. The rule "utils do not depend on apps" sounds obvious, but without enforcement, a utility author who needs a quick config value will reach upward and create the edge anyway. One upward edge makes the "utility" no longer a utility. Ten upward edges make the entire bottom layer of the graph useless for reuse.

Alongside type based layering, domain based layering matters too. A checkout scoped package probably should not import from a cms scoped package. A payments feature should not reach into internals. Scope boundaries map to team boundaries, and preserving them is what allows teams to own their packages with confidence.

The Nx Mechanism: Tags and Module Boundary Rules.

Nx provides first class support for this pattern via two complementary constructs: tags and module boundary rules.

Tags are arbitrary labels you attach to packages in their project configuration. A tag says nothing on its own, it is metadata. The convention is to use namespaced tags with a colon separator, the package is an application, the package is a feature library, the package is a utility library, the package is a shared UI component library, the package belongs to the checkout domain, the package belongs to the payments domain, the package is cross domain shared infrastructure

A single package can and usually does carry both a type tag and a scope tag. These two dimensions, type and scope, give you the building blocks for a rich constraint language.

Module boundary rules live in your ESLint configuration, in the under the rule. The rule reads the tags from each project's configuration and evaluates each import against your declared constraints. A constraint looks like this:

This says: any package tagged may only import from packages tagged, or. It may not import from another. It may not import from something untagged. The rule runs as part of, which runs in CI. A developer who adds a forbidden import will see a lint error before the PR merges.

A fuller constraint set that encodes the layering described above might look like this:

Notice that type constraints and scope constraints compose. A package must satisfy both the feature type rule (only depend on utils and config) and the checkout scope rule (only depend on other checkout or shared packages). The intersection is the actual constraint: checkout feature libraries may depend on checkout utility libraries and shared utility libraries, but not on payments utilities or other features.

The enforceBuildableLibDependency flag is a related concern: it prevents non buildable libraries (dev only helpers, test utilities) from being imported by buildable libraries that produce publishable artifacts. This keeps production dependency graphs clean.

Tool Agnostic Mechanisms.

Nx's tags and constraints approach is elegant, but the underlying principle is tool independent. If you are not using Nx, or if you are working in a polyglot repo where not everything runs through Nx, you have other options.

ESLint is the blunt instrument version. It lets you declare specific import patterns that are forbidden:

This is less expressive than tag based constraints, you have to enumerate specific patterns, but it works without any additional tooling and is understood by any ESLint setup. It is particularly useful for enforcing deep import restrictions when the exports field alone is not enough (for example, when TypeScript path aliases or module resolution quirks allow bypassing exports).

TypeScript paths in tsconfig.json offer another layer. When you define path aliases, you force all imports through the barrel file. An import of fails TypeScript compilation because there is no path alias that resolves to that location. This is not a complete substitute for runtime module resolution via exports, but it catches violations at compile time, which is fast and hard to ignore.

The principle is the same regardless of which tools you use: make the correct path easy, make the incorrect path hard, and make the forbidden path fail. The more automated and unavoidable the failure signal, the more reliably the boundary holds.

Why This Is Architecture, Not Convenience.

There is a temptation to treat boundary enforcement as a matter of code style, a lint rule, like requiring semicolons or enforcing consistent import ordering. It is worth being precise about why that framing is wrong.

The dependency graph of a monorepo is an architectural document. It records which pieces of the system know about which other pieces. That knowledge is coupling, and coupling has consequences: it determines which changes are safe to make in isolation, which teams can work independently, which packages can be extracted or replaced, and how the affected set of any given change propagates through the system.

When this document is written by accident, when every developer creates edges wherever they are convenient, the graph reflects nothing except past laziness. It contains no information about intended structure. It cannot be used for reasoning, planning, or decomposition. It is noise.

When this document is written by intention and enforced by tooling, it becomes legible. You can look at the constraint configuration and immediately understand the intended architecture. You can look at the graph visualization and see whether actual dependencies conform to intended structure. You can add a new package and know exactly which other packages it is allowed to import. You can plan a refactor and know exactly which packages will be affected.

At small scale, ten packages, one team, this discipline is optional. The team holds the architecture in shared memory, informal code review catches violations, and the cost of coupling is low because everyone already knows everything. But monorepos do not stay small. They grow. Teams split. New engineers join. Memory fades. The moment the repo crosses the threshold where no single engineer can hold the whole graph in their head, informal discipline fails and enforced boundaries become essential. The cost of adding the enforcement at that point, retroactively, against an already tangled graph, is orders of magnitude higher than adding it at the beginning. Boundary architecture is infrastructure. It pays its cost early and returns dividends over years.

Designing the Public API of an Internal Package.

Deciding what to put in the barrel file is itself a design act. Here are the considerations that should guide it.

Stability. The things you export are the things you commit to keeping stable (or changing with communication). Export the interface, not the implementation. Export the CheckoutService class and its method signatures. Do not export the CheckoutRepository class that CheckoutService delegates to, that is an internal implementation detail.

Minimal surface area. Every export is a dependency surface for some future consumer. A small surface is easier to maintain, easier to document, and easier to version. When in doubt, do not export it. You can always add exports; removing them is a breaking change.

Intentional re exports. A barrel file that re exports everything indiscriminately  defeats the purpose. The barrel file should be a curated list of explicit named exports. If you find yourself writing, ask whether you are actually designing a public surface or just skipping the work.

Separation of runtime exports and type exports. Types (interfaces, enums, type aliases) are often safe to export liberally because they have no runtime footprint. Runtime code (classes, functions, constants) should be exported with more care because importing it creates a hard runtime dependency. Some packages export types from a separate entry point  to allow consumers to use the type information without taking on the runtime dependency.

Versioning signal. When you are operating under a versioning discipline (rung 9), the public surface is the unit of versioning. A change that only affects internal files is a patch or a non breaking change. A change that removes or renames a public export is a breaking change that triggers a major version bump. Keeping the surface small keeps the surface stable.

The Workflow (Copy This).

Goal: Establish enforced boundary rules in your monorepo so that forbidden imports fail CI automatically.

Step 1, Audit the current graph.
Run your build tool's dependency graph visualization ( or the equivalent) and look at the current state of edges. Note packages that have unusually many inbound edges (they may have leaked internals) and packages that have unusually many outbound edges (they may be over dependent).

Step 2, Design your tag taxonomy.
Before touching any config, write down your intended layering on paper (or a whiteboard). Decide on your type dimension (app / feature / util / ui / config are a common set) and your scope dimension (one scope per product domain or team). Keep the taxonomy simple, five to eight tag values is enough for most monorepos up to a hundred packages.

Step 3, Tag every package.
Add tags to each package's project configuration. In Nx, this is the tags array in project.json:

Do this for every package before writing any constraints. Partial tagging is worse than no tagging because it makes the constraint evaluation unreliable.

Step 4, Write the constraint rules.
Add the rule to your root ESLint config (or the equivalent for your tool). Start with the type layer constraints, then add scope constraints. Keep the constraint set in a single file so it is easy to read as a whole.

Step 5, Run lint and triage violations.
Run (or equivalent). Expect violations. Each violation is a hidden architectural debt that now has a name. Triage them:
Some violations are real architectural problems that need refactoring (the import should not exist; move the code or remove the dependency).
Some violations reveal that your taxonomy is wrong (the package is tagged as but it depends on an app; retag it or rethink the constraint).
A small number may be legitimate sharing patterns that your constraints are too strict to allow; add explicit allow exceptions with a comment explaining why.

Do not blanket disable the rule to make violations go away. Each disable is architectural debt deferred.

Step 6, Harden the public surface.
For each package that is imported by packages outside its scope or type layer, audit its barrel file. Ensure it exports only what it intends to be public. Add an exports field to package.json pointing to the barrel. Remove or move any internal files that are being imported directly by consumers.

Step 7, Add a deliberate violation to verify CI catches it.
In a test branch, add an import that your constraints forbid, for example, import from a package inside a package. Run. Confirm that the lint rule fires with a clear error message. Then remove the violation. This step verifies that your enforcement is actually enforced, not just configured.

Step 8, Document the layering.
Write one paragraph, in a ARCHITECTURE.md at the root of the repo, or as a comment at the top of the ESLint config file, that explains the layering model. State what each type tag means, what each scope tag means, and what the constraint rules are trying to enforce architecturally. This is not optional ceremony; it is the explanation that allows new engineers to understand the rules rather than just obey them.

Step 9, Add lint to CI as a hard gate.
Ensure that runs on every PR and fails the build on lint errors. A boundary rule that runs only locally is a suggestion. A boundary rule that blocks merges is a constraint.

Step 10, Schedule periodic boundary reviews.
Set a recurring reminder, quarterly works for most teams, to re examine whether the tags and constraints still reflect the actual architecture. Packages get added, domains merge, teams reorganize. The constraint configuration should evolve with the architecture, not drift away from it.

Produce the Artifact.

Below is the full artifact this lesson produces: a constraint configuration in Nx's ESLint format, followed by the rationale paragraph that should accompany it in your repository's architecture documentation.

Pitfalls.

Pitfall 1: Deep Imports Bypassing the Public Surface

The tell: A package's barrel file has twelve exports, but a global search for its package name turns up imports like scattered across the codebase.

Fix: Enable the exports field in the package's package.json and set it to point only at the barrel file entry point. Add a ESLint rule that forbids the subpath pattern for your internal packages. Audit existing deep imports and migrate callers to the public API, or add the missing exports to the barrel with an explicit decision about whether they should be public.

Pitfall 2: Tags That Do Not Reflect Real Architecture

The tell: You run after adding tags and constraints and find that you had to add a dozen allow exceptions to make the lint pass. The exceptions smell like they are working around the tags rather than encoding real decisions.

Fix: Step back and re examine the taxonomy. Tags are only useful if they reflect actual architecture. If you tagged something because it felt like a utility but it actually depends on application level concerns, it is not a utility, retag it or refactor it until it deserves the tag. Constraints are only useful if they encode real layering. If you have more exceptions than rules, the layering model is wrong.

Pitfall 3: Rules So Strict They Block Legitimate Sharing

The tell: Two feature packages in different scopes need to share a small, domain agnostic type definition. The constraints forbid the cross scope import. A developer adds and moves on.

Fix: Disable comments are a symptom. When you find one, treat it as an architectural question: should the shared code live in a package? Should the two scopes be merged? Is the type truly cross domain (belongs in shared) or is it being shared for convenience when it should be duplicated? The answer is usually to create a utility library and move the shared code there. That is the correct architectural resolution, not a lint disable.

Pitfall 4: Enforcing in Lint but Not in CI

The tell: The boundary rules are configured, developers see lint errors locally, but the CI pipeline does not run lint or treats lint failures as warnings rather than errors. Violations accumulate on main because developers merge with or because CI never checked.

Fix: Make a required CI step that blocks merge on failure. Lint as warning is not enforcement; it is a suggestion with extra steps. The entire value of encoded boundary rules is that they are automatically enforced. If enforcement is optional, they degrade to convention, and conventions erode.

Pitfall 5: Circular Dependencies Sneaking Past Loose Rules

The tell: Package A depends on package B which depends on package C which depends on package A. None of your constraints caught this because all three packages have the same type tag  and the constraints you wrote only restrict cross type imports, not cross package cycles within the same type.

Fix: Enable cycle detection in your build tool ( has a banTransitiveDependencies option; Nx's project graph also surfaces cycles explicitly). Make cycle detection a CI gate alongside boundary constraints. Note that cycles are almost always a design failure: the cycling packages are trying to be one package, or one of them has responsibilities that belong in a lower level shared library.

Pitfall 6: Never Revisiting Boundaries as the Repo Evolves

The tell: The tags and constraints were written eighteen months ago. Since then, three new product domains were added as packages, all tagged for convenience because nobody updated the taxonomy. The package now contains half the business logic in the repo. The boundary rules are technically passing, but architecturally meaningless.

Fix: Treat the constraint configuration as a living architectural document. Schedule quarterly reviews. When a new domain is added, it gets a new scope tag, don't default to out of laziness. When a team reorganizes, update the tags and constraints to reflect the new structure. The cost of maintenance is low; the cost of letting the taxonomy drift is that your boundary rules become theater.

Terms Used.
package boundary: The explicit separation between one package's internals and what it makes available to other packages; enforced by the combination of a public entry point and dependency constraint rules.
public surface: The deliberate set of exports a package makes available to consumers; defined by the barrel file and the exports field in package.json.
entry point: The file that consumers import from when depending on a package; typically the barrel file (index.ts) declared in the exports or main field.
deep import: An import that bypasses a package's declared entry point and reaches directly into an internal file path; the primary mechanism by which package boundaries are violated.
barrel file: A root index.ts (or index.js) that re exports only the symbols a package intends to be public; the implementation of the public surface.
exports field: A package.json field that maps import specifiers to file paths; used to declare the entry points of a package and block access to unlisted paths.
Nx tags: Arbitrary metadata labels attached to Nx project configurations (project.json); the vocabulary for expressing dependency constraints.
module boundary rule: The ESLint rule; evaluates each import against declared tag based constraints and reports violations as lint errors.
dependency constraint: A rule in the module boundary configuration that specifies which source tags may depend on which target tags.
import restriction: A broadly applicable pattern for blocking certain imports; implemented via ESLint rule as a tag system alternative.
scope tag: A tag that identifies which product domain or team owns a package (e.g., ); used to enforce domain isolation.
type tag: A tag that identifies the architectural role of a package (e.g., ); used to enforce layering rules.
dependency graph: The directed graph of packages in the monorepo where edges represent import relationships; an architectural document encoding coupling.
DAG (directed acyclic graph): A graph with directed edges and no cycles; the desired shape of a monorepo dependency graph.
cycle: A dependency loop where package A depends on package B which depends (directly or transitively) on package A; a sign of architectural confusion and a blocker for topological order task scheduling.
affected set: The set of packages that must be re tested or re built after a given change, derived by traversing the dependency graph; kept small by enforced boundaries that prevent unnecessary coupling.
fan out: The downstream propagation of a change through the dependency graph; large fan out means a change in one package forces rebuilds of many others.
topological order: An ordering of packages in a DAG such that each package comes after all packages it depends on; the basis for correct parallel task execution.
no restricted imports: An ESLint core rule that allows specifying import patterns to flag as errors; a tool agnostic mechanism for enforcing import restrictions.
TypeScript project references: A TypeScript feature (covered at rung 9) that makes type boundaries explicit and enables incremental type checking across package boundaries.
path mapping / paths: A TypeScript tsconfig.json option that maps module specifier aliases to file system paths; used to route imports through barrel files.

Going deeper.

Read:
The Nx documentation on (the official docs cover the full constraint syntax including notDependOn, banTransitiveDependencies, and the allow list for exceptions).
The Node.js documentation on the exports field in package.json for a precise understanding of how subpath exports and conditional exports work.
The ESLint docs for for the tool agnostic enforcement option.

Practice:
Take an existing monorepo (or create a small one with three to five packages) and map its current dependency graph. Tag every package. Write the minimum constraint set that would block the most dangerous coupling patterns. Run lint. Triage the violations.
Deliberately add a deep import, and confirm that your tooling catches it. Then add a forbidden type crossing import and confirm that the module boundary rule catches it. Both failure modes should fail; verify that both do.

Bridge to Rung 9:
Boundary rules tell you which packages may depend on which. TypeScript project references (rung 9) are how you make that boundary visible and enforced at the type level. When package A depends on package B via a project reference, TypeScript type checks A against B's compiled declaration files, not against B's source. This means B's public types must also be well defined and exported, you cannot type check against an internal type that is not in the declaration output. The package boundaries you establish at rung 8 become the structural skeleton that TypeScript project references and Changesets versioning (rung 9) are built on top of. A poorly bounded repo makes both tools harder to configure and less useful; a well bounded repo makes both tools straightforward.


Part 12. Typescript Project References.

L09: TypeScript Project References, Versioning, and Publishing.
The type graph and the release pipeline: Make types resolve and build incrementally across packages, then version and publish them deliberately with Changesets.

Tier: Expert Lesson handle: TypeScript project references configured so types resolve and build incrementally across packages, plus a working Changesets flow that versions and dry run publishes, with a fixed vs independent decision recorded.

Intuition.

Imagine a large construction project. You have a steel fabricator, a concrete supplier, a glazing specialist, and a general contractor who assembles their work. Each supplier knows exactly what they are delivering to whom. The steel fabricator does not need to re smelt every beam every day, they keep a manifest of what they shipped last week, check whether the spec changed, and only re fabricate the pieces that changed. The concrete supplier does the same. The general contractor, when assembling, does not melt steel themselves, they trust the fabricator's manifest and pull the finished pieces.

TypeScript project references are that manifest system for your type graph.

Without project references, when TypeScript compiles your monorepo it treats every package's source as one giant heap. It re reads everything, re checks everything, and has no concept of "this package is upstream, that one is downstream." You can point paths at source files and it works, until you have thirty packages and a cold type check takes forty five seconds and change.

With project references, each package declares itself a composite TypeScript project. It says: "My inputs are these source files. My outputs are declaration files in this dist folder. My dependencies are these other composite projects." TypeScript then compiles the dependency graph in topological order, just like your build orchestrator does. It stores a file, that manifest, alongside each package's outputs. On the next run it reads the manifest, fingerprints the source files, and skips any package whose inputs did not change. Incremental type checking, for free, derived from the same dependency shape the rest of your monorepo already encodes.

The second half of this lesson is about what happens after types work: getting packages out the door. You have done all this work to keep packages isolated and composable. Now you want to publish some of them to npm, or to a private registry, so consumers outside the monorepo can use them. The discipline here is Changesets: a tool that makes versioning a deliberate, auditable act rather than a one person judgment call. Every meaningful change earns a small file in that declares which packages it touched and how big the bump is. When you are ready to release, Changesets aggregates all those files into version bumps and changelogs in a single automated step.

These two systems, project references and Changesets, sit at the junction of "the monorepo works well for developers" and "the monorepo ships reliably to the world." Rung 9 is where you close that loop.

What's actually happening.

TypeScript project references, ground up.

A standard tsconfig.json for a package in a monorepo might look like this:

This is a normal tsconfig. Nothing here tells TypeScript that (which this package imports) is a sibling package in the same repo rather than a node module installed under node modules. TypeScript will either find it there, or it will fail to find it, or you will have used paths to redirect the import, more on that shortly.

To enable project references you add two things:

On the depended upon package (the supplier): set in compilerOptions. This tells TypeScript: "This project is allowed to be referenced by others. I promise to emit declaration files. I will maintain a file." Composite mode enforces that declaration is true, that declarationDir or outDir is set, and that all source files are under rootDir. These constraints exist because other projects will be reading this package's outputs, TypeScript needs a stable contract.

On the depending package (the consumer): add a references array:

Each entry in references is a relative path to another package's directory (or to its tsconfig.json directly). TypeScript now knows: before I can type check this package, I need the outputs of and to exist. If they don't, it will build them first., build mode.

The normal tsc command processes a single tsconfig in isolation. (or ) is the project references aware build mode. You can point it at a single package's tsconfig, or at a root level tsconfig that itself contains a references array pointing at all your packages:

Running from the repo root will build all referenced projects in topological order. If depends on utils, TypeScript ensures utils is built first. The file written per package records the hash of every input file so that on subsequent runs TypeScript can skip packages whose inputs are unchanged. This is incremental type checking at the project level, not just the file level.

The flag works here too: keeps a long running process that reacts to file changes, recompiling only the affected projects and their downstreams. During active development this is how you get near instant type feedback without re checking the whole graph.

One subtlety: does not just type check, it emits. The emit ( files plus files) is what downstream projects consume. In many monorepo setups you want separate steps for "does this type check cleanly?" and "does this build?" You can run to get type checking without writing output files, though some teams find this slightly slower than using the full build because the optimization is less effective without actual outputs.

Declaration files and declaration maps.

The files emitted by composite packages are what downstream packages actually read for type information. They are the "published surface" at the type level, the same way exports in package.json controls what JavaScript consumers can import, files control what TypeScript consumers can see.

Declaration maps  add a further layer: they emit a file that maps back from the declaration to the original source. When a developer using your package ctrl clicks a symbol, their editor jumps to the original file instead of the generated. In a monorepo where all source is local, this is the difference between "go to source" and "go to a type stub." Enable it. The cost is small; the developer experience gain is large.

Path mapping: the interplay between paths and references.

Path mapping (the paths field in compilerOptions) lets you write.and have TypeScript resolve imports of directly to source during development. This is useful in editors when you want types to reflect your latest uncommitted source rather than the last emit. It also underpins the "no build step in dev" pattern some teams use.

The relationship between paths and project references is a common point of confusion. They serve overlapping but distinct purposes:
paths is a resolution redirect: it tells TypeScript's module resolver where to find a module. It works with or without project references.
references is a build ordering directive: it tells what order to build things in and which caches to consult.

If you use both, which is the common setup, they must stay in sync. If paths points at but you have no reference to, will still build correctly (because paths redirects the import to source), but you lose the incremental optimization because TypeScript isn't treating utils as a separate compiled unit. Conversely, if you have the reference but no path mapping, TypeScript in mode will look in the compiled output  for the declaration file, which is the correct production behavior but requires that is up to date.

Many teams settle on a convention: use paths in a base tsconfig that points at the source for editor use, and rely on references for build mode. Others use paths pointing at (the compiled output) to keep everything consistent. What matters is picking one approach and enforcing it consistently, mismatches are a reliable source of "types work in my editor but tsc b fails" confusion.

The base tsconfig pattern.

At the repo root, a tsconfig.base.json (the name is a convention, not magic) holds the compiler options that every package inherits:

Each package then extends this and adds only what is specific to it, primarily rootDir, outDir, and references. This avoids the subtle bugs that come from two packages disagreeing on strict or target.

A trap here: paths in the base tsconfig uses paths relative to the base tsconfig file, not relative to the extending package. If your base tsconfig is at the repo root and a package three directories deep extends it, the paths are still resolved from the root. TypeScript documents this behavior, but it surprises people. Check actual resolution with when something is off.

From build to release: why Changesets?.

Once your packages build cleanly and your types are correct, you face a different problem. You have fifteen packages. A developer fixes a bug in. Three other packages depend on utils. Maybe one of those, is also a published package. Who increments whose version? By how much? Who writes the changelog?

Without tooling, this is either someone making a judgment call on every release, or (more commonly) all packages being bumped in lockstep just to avoid thinking about it. Lockstep bumps obscure what actually changed. Someone installing sees that it bumped but has no changelog entry because only utils changed under the hood.

Changesets solves this by separating two concerns:
Authorship, the developer who makes a change declares what changed and how significant it is, at the time they make the change.
Aggregation, at release time, a tool reads all those declarations and computes the correct version bumps and changelogs automatically.

The developer's declaration is a tiny markdown file committed alongside their code change. The aggregation happens once, as a dedicated "version" step, before publishing.

The changeset file.

Running (or changeset if installed locally) opens an interactive prompt asking:
Which packages did this change affect?
For each affected package: major, minor, or patch?
A short summary to include in the changelog.

It writes a file like (the name is auto generated and meaningless):

This file lives in the repo and travels with the PR. It is the paper trail. Anyone reviewing the PR can see what version impact is claimed. Code review and release planning happen at the same moment.

The version step.

When it is time to release, typically on merge to the main branch via CI, you run:

This reads every file, computes the aggregated semver bumps for each package (if a package appears in three changesets, the highest bump wins), updates every affected package.json version, writes CHANGELOG.md entries, and deletes the consumed changeset files. The result is a single commit with all version bumps and changelog updates. No human decided the version numbers, the accumulated changeset files did.

The publish step.

After the version commit, you run:

This checks each package whose version is higher than what is in the registry and runs (or the equivalent for your package manager) for it. Packages that did not change are not touched.

For a dry run, useful in CI for verifying what would be published without actually publishing:

This prints what would be published and from where, without touching the registry.

Authorship (the changeset file) and aggregation (the version step) happen at different times and by different actors, so no one person eyeballs every release.

The pivotal decision: fixed vs independent versioning.

Changesets supports two modes and this is a decision you must make explicitly for your repo.

Fixed versioning (sometimes called lockstep): a group of packages shares a single version number. When any package in the group bumps, all packages in the group bump to the same new version. The configuration looks like:

All three packages always share the same version. If utils gets a patch and logger is unchanged, both still move to the new version together.

Pros: simpler to reason about ("just use the latest of everything"), compatible dependency ranges are trivially satisfied within the group, external consumers do not need to think about which combinations of versions work together.

Cons: noisy changelogs (packages bumped for changes they didn't participate in), potentially confusing semver signal (a patch to one package causing a bump in others implies a change that isn't there).

Best for: tightly coupled packages that are nearly always released together, a design system library suite, a framework's core + plugins, anything where "you should always update all of them at once" is the expected consumer behavior.

Independent versioning: each package moves at its own pace. is on. is on. Each bumps only when something actually changed in it.

Pros: accurate semver signal, changelogs only contain real changes, consumers upgrading one package are not forced to deal with others.

Cons: you must manage inter package dependency ranges carefully. If depends on utils and you make a breaking change to utils, you must bump utils to a new major AND update 's declared dependency on utils AND bump accordingly. Changesets helps automate this "bumping dependents" cascade, but you need to pay attention.

Best for: packages with independent lifecycles, packages that evolve at different rates, large repos where not all packages are owned by the same team.

Most repos start fixed (it's simpler) and discover they want independent as the repo grows and packages diverge. Making the change later is mechanical but requires a coordinated version bump.

workspace: rewriting, why it matters for publishing.

Throughout development your package.json files use the protocol to express inter package dependencies:

This is a package manager convention (pnpm's native, yarn's adaptation) meaning "use whatever version is locally linked." It is perfect for development, you always get the local copy. But it is meaningless to external consumers. If is published to npm with in its published package.json, anyone installing from npm will see a dependency on that no public registry can resolve.

Changesets (and your package manager) handle this rewriting automatically during publish. Before the package is sent to the registry, is replaced with the actual semver version of the referenced package at publish time, e.g. The and variants get rewritten to the corresponding range type.

You generally do not need to think about this, but you need to know it happens so that when you look at a published package's package.json in the registry and see real version numbers, you understand they were not written by hand, and conversely, if publishing fails because a package version is not yet in the registry, you know to check whether the workspace rewrite mapped to a version that does not exist yet.

Private vs publishable packages.

Not everything in your monorepo is meant for the outside world. Applications  are never published. Internal tooling packages, test utilities, shared configuration packages, often private too.

Mark a package private by setting in its package.json. Changesets and your package manager will refuse to publish private packages. This is a guardrail worth having explicit: it documents intent and prevents accidental publishes.

An internal only package can still have composite TypeScript, still be part of the build graph, still have its types resolved by downstream packages in the repo. "Private" is purely a publishing concern, not a build concern. Many monorepos have the shape: a few publishable packages (the SDK, the CLI, a shared component library) and many more private packages (apps, internal utilities). The build graph spans all of them; the publish step touches only the public ones.

The workflow (copy this).

Part 1: Wiring up TypeScript project references.

Step 1: Audit your package dependency graph.
Before touching tsconfigs, know which packages depend on which. Your task orchestrator's dependency graph (from or ) is the source of truth. Project references must mirror this graph exactly.

Step 2: Create or update tsconfig.base.json at the repo root.
Set your shared compilerOptions here: target, module, moduleResolution, strict. Add paths entries for every publishable/buildable package pointing at its source entry point.

Step 3: For each leaf package (no local dependencies), update its tsconfig.json.
Extend the base tsconfig.
Set.
Add.
Add (empty, it's a leaf).

Step 4: For each package that depends on other local packages, add references.
For each local package it imports, add an entry to references pointing at that package's directory. The path is relative from this package's tsconfig.json.

Step 5: Update the root tsconfig.json.
This file is only used by to orchestrate the whole build. Set (so it does not try to include any source files itself) and list all packages and apps in references.

Step 6: Run from the repo root.
Expect errors on first run, missing declaration files, misconfigured paths, forgotten composite flags. Fix them one package at a time, starting from leaves.

Step 7: Run a second time.
It should complete faster than the first run. Check that files appeared in each package's. These are your incremental cache.

Step 8: Touch a source file in a leaf package and run again.
Only that package and its downstream dependents should recompile. Verify by watching the output, unchanged packages should show "skipped" or have no output.

Step 9: Verify go to source works in your editor.
Import something from a sibling package and ctrl click the import. You should land on the source, not the declaration file. If you land on, check that is set on the depended upon package.

Part 2: Wiring up Changesets.

Step 10: Install and initialize Changesets.

This creates and.

Step 11: Configure fixed vs independent versioning.
Open. Decide:
If fixed: add a array listing the packages that move together.
If independent: the default is independent, no fixed array needed.
Also verify matches your main branch name.

Step 12: Mark private packages.
Ensure every non publishable package has in its package.json. Changesets will ignore them automatically.

Step 13: Make a meaningful change to a package.
Change something real, a bug fix, a new export, an API change.

Step 14: Add a changeset.

The interactive prompt asks which packages changed and how significant the bump is. Select the affected packages and the appropriate semver level. Write a clear one liner for the changelog.

Step 15: Commit the changeset file alongside your code change.
The file is part of the PR. Reviewers can see the version intent.

Step 16: Run the version step (locally to see the effect).

Inspect the resulting changes to package.json versions and CHANGELOG.md. Confirm the bump levels are what you intended.

Step 17: Dry run publish.

Confirm the right packages would be published and the right versions would be sent to the registry. Verify no private packages appear in the list.

Step 18: Document your versioning strategy decision.
Write a short note (in CONTRIBUTING.md, a team wiki, or a ) recording which mode you chose (fixed vs independent) and why. This prevents the next engineer from re litigating the decision without context.

Produce the artifact.

Below is the concrete artifact this lesson asks you to produce. Adapt the package names and paths to your actual repo.

tsconfig.base.json (repo root).

tsconfig.json (repo root, build orchestration only).

packages/utils/tsconfig.json (a leaf package).

packages/api client/tsconfig.json (depends on utils and logger).

A changeset file (.changeset/brave lions dance.md).changeset/config.json (independent versioning example).

Versioning strategy decision note.

Key commands reference.

Pitfalls.

Pitfall 1: References out of sync with actual package.json deps

The tell: A package imports and the import resolves in the editor (because paths handles it), but rebuilds far too much, or reports errors about missing declaration files when run clean, or the downstream package builds before the upstream.

Fix: Every dependencies or devDependencies entry that points at a local package must have a matching entry in references. These two lists must be kept in sync manually, neither TypeScript nor your package manager will enforce it automatically. Some teams write a lint script that checks this invariant. When you add a new local dependency, immediately add the corresponding reference.

Pitfall 2: Forgetting

The tell: Running produces the error: "Referenced project 'packages/utils' must have setting 'composite: true'." Or: the build runs but files are not produced, and incremental builds are no faster than full builds.

Fix: Every package that is referenced by another must have. The option enforces a set of other constraints (declaration output, rootDir, etc.), these constraints are what makes the package trustworthy as a build dependency. Add and address any new errors it surfaces (they are usually about missing or an unset outDir).

Pitfall 3: Paths that work in TypeScript but break at runtime or bundle time

The tell: Types resolve cleanly, passes, but when you actually run the app or bundle it for production, imports from fail with "Cannot find module", or worse, they resolve to a stale cached version.

Fix: TypeScript's paths are a compile time redirect only. They do not affect Node.js module resolution at runtime, and they do not affect most bundlers unless you configure them separately (via alias in Webpack/Vite/esbuild, or via moduleNameMapper in Jest). In a monorepo, runtime resolution is handled by the protocol in package.json and the symlinks your package manager creates in node modules. Make sure your runtime entry points come from (the compiled output), not, unless you have a build tool that handles the translation. The safest mental model: paths is for the TypeScript compiler; node modules symlinks are for Node.

Pitfall 4: Choosing independent versioning without the tracking discipline to sustain it

The tell: Over several months, the inter package dependency ranges in package.json become stale. declares but utils is now on with breaking changes. External consumers installing get an incompatible version of utils. Or worse: internal changes silently break because is not bumped after a breaking change to utils.

Fix: Independent versioning requires that the person making a breaking change to utils also adds a changeset for every package that depends on utils (or lets Changesets' updateInternalDependencies setting handle cascading patch bumps automatically). Review your config.json's updateInternalDependencies setting, it controls whether Changesets automatically adds patch bumps to internal consumers of a changed package. If your team is small or the graph is tight, consider fixed versioning for the public packages group to keep the cognitive load manageable.

Pitfall 5: Published package points at a workspace version that doesn't exist in the registry

The tell: A consumer installing your published package gets an npm error: "No matching version found for @acme/utils@workspace:". Or they see a peerDependencies entry with literally in it.

Fix: This means the rewrite did not happen, or the published package somehow preserved the raw workspace specifier. Verify you are running (which triggers the rewrite) and not manually running from inside a package. If using a CI pipeline, confirm the publish step is invoked via Changesets and not a custom script that bypasses the rewrite. Also verify that your package manager's publish configuration is not skipping the pre publish transformation step.

Pitfall 6: Accidentally publishing a package that should have stayed private

The tell: runs and publishes or to the npm registry. The publish may succeed (if you have credentials) or fail with an access error, either way, the intent was wrong.

Fix: in package.json is your guard. Changesets respects this field and will skip private packages during publish. Audit every package in your repo and ensure that anything not intended for public consumption has. Make this a checklist item when creating new packages. Some teams run a CI check that verifies: every package in is private, every package in that is not in an approved list is also private.

Terms used.
TypeScript project references: A TypeScript feature where each package declares itself a composite project and lists its local package dependencies in a references array, enabling to compile in topological order with incremental caching.
composite: A compilerOptions flag that marks a tsconfig as a referenceable project. Requires and an explicit outDir. Enables generation.
tsc build mode: The TypeScript compiler invocation that understands project references. Builds all referenced projects in dependency order, skipping unchanged projects using manifests.
tsbuildinfo: A JSON file written alongside compiled output by. Records the input file hashes and compilation state used for incremental rebuilds.
incremental type checking: Reusing prior compilation state (via ) to check and emit only what changed, rather than the full project every time.
declaration file: A TypeScript file containing only type information, no runtime code. Generated by tsc when. What downstream packages read for type resolution.
declaration map: A source map from a file back to the original source. Enables "go to source" in editors instead of "go to type stub."
base tsconfig: A tsconfig.base.json at the repo root containing shared compilerOptions that all packages extend. Ensures consistency in strict, target, module, etc.
path mapping (paths): A compilerOptions field that redirects module resolution from a specifier (e.g., ) to a file path on disk. Compile time only; does not affect runtime resolution.
Changesets: A tool for managing versioning and changelogs in monorepos. Developers drop changeset files alongside changes; a version step aggregates them into semver bumps and changelog entries.
changeset file: A small markdown file in declaring which packages a change affects and at what semver bump level (major/minor/patch), plus a changelog summary.
semver: Semantic versioning. A three part version number (major.minor.patch) where major = breaking change, minor = backward compatible feature, patch = backward compatible fix.
semver bump: Incrementing one of the three semver components (major, minor, or patch) in response to a change.
changelog: A human readable record of what changed between versions. Changesets auto generates these from changeset file summaries during the version step.
fixed versioning (lockstep): A Changesets mode where a group of packages always share the same version number and bump together.
independent versioning: A Changesets mode where each package bumps its own version only when it has changes, independently of other packages.
workspace: rewriting: The process by which  specifiers in package.json are replaced with real semver ranges at publish time, so external consumers get valid dependency declarations.
private package: A package with in its package.json. Cannot be published to a registry. Internal only by declaration.
publish: Sending a package to a registry (npm or private) so external consumers can install it.
DAG (directed acyclic graph): A graph with directed edges and no cycles. The monorepo package dependency graph is a DAG; project references mirror its structure.
topological order: An ordering of nodes in a DAG such that every dependency comes before the packages that depend on it. How determines build order.
package boundary: The explicit surface between packages, what is exported, what version it is at, what types it exposes. Project references and Changesets together define and enforce this at the type and release level.
exports field: The field in package.json that declares the public surface of a package for JavaScript consumers, what entry points are allowed and what they resolve to.

Going deeper.

Read:
The TypeScript handbook section on project references (typescriptlang.org/docs/handbook/project references.html), the canonical reference for composite, references, and semantics.
The Changesets documentation (github.com/changesets/changesets), especially the "detailed explanation" document and the config.json reference for understanding fixed, linked, and updateInternalDependencies.
Your package manager's documentation on rewriting, pnpm, yarn, and npm handle this slightly differently.

Practice:
Take a monorepo with two or three packages and wire up project references from scratch. Run, touch a source file in a leaf package, and verify only the affected packages recompile.
Initialize Changesets on the same repo. Make a change, add a changeset, run, and inspect the resulting CHANGELOG.md. Then run and confirm which packages would ship.
Deliberately break the references vs deps sync: add a local import without a matching references entry, and observe what does. Then fix it. The error messages at this rung should feel familiar, not surprising.

Bridge to rung 10:
You now have a monorepo where types resolve correctly, builds are incremental, and releases are intentional and auditable. The final rung assembles all of this into a production CI pipeline: affected only task runs, remote cache sharing across CI workers, job sharding for parallelism, code generators to enforce conventions at scale, and an honest accounting of when the monorepo model itself becomes a liability and what alternatives (Bazel, sparse checkouts, splitting the repo) exist. Rung 10 is where you stop configuring the monorepo and start deciding whether you should have one at all.


Part 13. Ci Scaling And When Not To.

L10: CI Strategy, Scaling, and When a Monorepo Is the Wrong Call.
The master conductor's discipline: Build only what changed, share a remote cache so nothing any machine built is rebuilt, shard the rest across parallel runners, and be honest enough to know which pieces shouldn't be played by this orchestra at all.

Tier: Master Lesson handle: A written CI + scaling strategy document for a concrete repo (affected set + remote cache + sharding + a new package generator) that includes an explicit section on when you would recommend NOT using a monorepo.

Intuition.

Picture a symphony orchestra preparing for opening night. The full score is hundreds of pages, strings, brass, woodwinds, percussion, each section with its own part. A bad conductor calls everyone to the stage and runs the entire piece from bar one every time a single oboe player wants to check their entrance in the third movement. Four hours of everyone's time, wasted, for thirty seconds of useful work.

A master conductor does something different. They know the score as a dependency graph. The oboe change only affects the woodwind section's rehearsal, and maybe one transition where the strings enter after them. So they call woodwinds and the relevant string players, nobody else. If the brass ran this passage perfectly yesterday and nothing has changed for them, they don't come in at all, that performance is already in the vault. And if the whole orchestra really does need to rehearse, the conductor splits the work: strings in the east hall, brass in the west, percussion in the loading dock, all in parallel, reconvening when each section is done.

That vault, the repository of past performances the ensemble can replay without replaying, is your remote cache. The process of computing which players are affected is your affected set calculation. Running sections in parallel halls is sharding. And the conductor's score notation system, which makes every new section of the orchestra set up their music stands the same way, is your generator.

The last thing a master conductor knows is when a piece is wrong for the orchestra. Not every composition belongs to every ensemble. A monorepo is not a universal truth. It is a tool with a specific shape of problem it solves well. This lesson is about mastering the tool, and about having the judgment to put it down.

What's Actually Happening.

The CI Pipeline in Three Acts.

When a pull request opens, your CI system needs to answer one question: "What work must be done to have confidence this change is safe to merge?" In a monorepo, that question decomposes into a pipeline with three distinct acts.

Act One: Compute the affected set. Your task orchestrator, Turborepo, Nx, or a script built on top of the package graph, compares the changed files in the PR against the dependency graph. It walks from every touched package upward through the graph to every package that depends on it (directly or transitively), collecting every package whose output could conceivably have changed. This is the affected set. The key input is the git base ref, usually the merge base between the PR branch and main, and the changed files since that point. Anything not in the affected set is left entirely alone.

The graph traversal is the reason the fan out from shared libraries hurts so much in a monorepo. If you have a package that every other package imports, touching it makes every other package "affected." This is not a flaw in the tool, it is the honest answer. The coupling you encoded in the graph is real. The tools are just making it visible at CI time instead of hiding it.

Act Two: Resolve the remote cache. Before running a single task, your orchestrator asks the remote cache: "Do I already have a valid result for this task, given its exact inputs?" The cache key is a content hash computed from the task's declared inputs, source files, configuration, environment variables you listed, and the cache keys of upstream tasks that fed into it. If the cache holds a hit, the orchestrator restores the outputs (build artifacts, test results, coverage reports) and records a cache hit. No computation happens. The machine that ran this task yesterday, whether it was a developer's laptop or a CI runner from a different PR, has already done the work.

This is the compounding win that most teams underestimate. The first time you run your full affected set on a given code state, you pay the full cost. Every subsequent run that touches the same code state (re running CI, running the same task on a different machine, a developer checking out the branch) pays almost nothing. The remote cache turns CI from a machine local operation into a shared ledger of already proven results.

Act Three: Shard remaining work. After resolving cache hits, you have a residual set, tasks that are genuinely new and must be computed. If that residual is large enough to matter, you split it across parallel runners. Runner 1 gets tasks 1 through N/3, runner 2 gets N/3 through 2N/3, runner 3 gets the rest. All runners execute in parallel. Your CI pipeline gathers results when all are complete.

Affected set computation narrows the work, the cache skips what's already proven, and sharding parallelizes whatever is genuinely left.

The key insight about sharding is that it compounds with caching, not instead of it. Sharding alone, without a remote cache, means that if you re run CI (because a flaky test failed), all three runners repeat all their work. Caching alone, without sharding, means that uncached work runs serially on one machine. Together, they minimize both the time to result on first run (sharding) and the time to result on re run (caching). Teams that add one without the other are leaving the most significant win on the table.

Balancing Shards.

Naive sharding divides the task list by count: runner 1 gets the first third, runner 2 the middle, runner 3 the last. This is wrong. Some tasks take thirty seconds. Some take twelve minutes. A count balanced split can put ten slow tasks on one runner and fifty fast tasks split across the other two, resulting in a long tail that holds up the entire pipeline.

Better sharding strategies use historical timing data to produce time balanced shards: each runner gets roughly equal estimated wall clock work. Both Nx and Turborepo, in their cloud/hosted variants, track task timing and can produce time aware distributions. If you are building your own sharding logic, you need to maintain a timing database and feed it into your shard assignment algorithm. The goal is that all runners finish at roughly the same time, eliminating the long tail.

A practical approximation for teams without timing data: sort tasks by an estimated cost proxy (number of source files, or just package size in bytes) and interleave them across shards rather than partitioning sequentially. This produces roughly balanced shards without requiring historical data.

A GitHub Actions matrix is the common way to fan a sharded run across parallel runners:

Each matrix job runs on its own runner and claims one slice of the affected set; the results are gathered once all jobs report back.

Generators and the Consistency Problem.

Every monorepo that grows without generators eventually develops drift. Package A was created before your team adopted shared ESLint config, so it has its own. Package B was created by someone who didn't know about the shared tsconfig base, so it has a copy of the full configuration. Package C has no boundary tags because nobody wrote down that packages need them. Package D's test setup uses a different test runner than everything else because it was created during a migration that nobody finished.

Six months in, you have forty packages and maybe twelve distinct configuration patterns. New engineers copy the nearest package when they need a new one, which propagates whatever drift was in that neighbor. Enforcing standards becomes archaelogy.

Generators, Nx generators, Turborepo's upcoming scaffolding support, or plain scripts that template a directory structure, solve this by making the happy path the only path. When you run, the generator creates the package directory, writes a correctly structured package.json with the right name convention, links in the correct tsconfig that extends the base, creates the project.json (or adds the entry to turbo.json), applies the correct boundary tags for the declared scope, and registers any CI level configuration the new package needs. The engineer starting a new package cannot accidentally skip any of these steps because the generator does them all.

The generator is a living contract between the team and the repo shape. When you update a standard, changing the base tsconfig, adding a new required tag category, switching test runners, you update the generator, and every future package gets the new standard automatically. You can also write a migration script that retrofits existing packages, but the generator makes the retrofix a one time event rather than a permanent vigilance burden.

The deepest purpose of generators is not saving keystrokes. It is making conventions enforeable by construction rather than by code review. A reviewer cannot catch what they don't know to look for. A generator never forgets.

Repo Conventions: What Generators Enforce.

Generators are only as good as the conventions they encode. Before writing your generator, you need to have made decisions about:

Naming. Package names follow a scheme: where scope is ui, data, util, feature, or infra. Folder paths match. Names are kebab case. Nobody debates this because the generator enforces it.

Base configurations. There is a single root level tsconfig.base.json that all packages extend. There is a shared ESLint config package that all packages reference. There is a shared Prettier config. Packages do not copy these files, they reference them. When the base changes, all packages pick it up automatically.

Folder layout. Every package has, a single index.ts barrel or an explicit exports field in package.json, a tsconfig.json, and a test colocation pattern. No exceptions.

Boundary tags. Every package declares its scope tag and type tag (e.g., ). Dependency constraint rules say that can depend on anything, can depend on or but not another in a different scope, and cannot depend on. These rules are checked by the Nx module boundary linter or equivalent.

These conventions are not busywork. They are what makes the repo navigable by someone who has never seen a particular package before. The conventions create a predictable shape; the generator makes the shape automatic; the boundary rules make violations visible before they reach main.

The Scaling Story, Told Honestly.

At some repo size, things that were fast become slow. The honest enumeration of what breaks down, in rough order of when you feel it:

Install time. A single lockfile and a single node modules is elegant when you have twenty packages and a few hundred dependencies. At a few hundred packages with thousands of dependencies, install time on cold CI runners can dominate your pipeline. Caching node modules (or ) across CI runs helps. Switching to pnpm if you haven't already helps more, because the content addressed store deduplicates across packages aggressively and its symlinked layout installs faster at scale.

Graph computation time. Computing the dependency graph and the affected set requires reading every package manifest and building the DAG in memory. At hundreds of packages this is still fast, well under a second for most orchestrators. At thousands of packages, the daemon that Nx runs to keep the graph warm becomes important. But most JS monorepos are nowhere near the scale where graph computation itself is the bottleneck.

CI minutes. Even with affected + cache + sharding, a repo with hundreds of packages and active development will have CI bills that are meaningful. The mitigation is honest: the more you invest in good cache hit rates (declaring accurate inputs and outputs, removing non determinism from builds) and the more you balance shards, the lower your CI spend. There is no free lunch at scale; the tools just make the lunch cheaper.

VCS performance. Git starts to feel sluggish when a repo has very large numbers of files or a very long history., and especially operations that touch the working tree (checkout, merge) slow down. Shallow clones in CI (fetching only recent history rather than the full graph) help significantly. Sparse checkout, fetching only the parts of the working tree you need, is available in Git and can dramatically reduce checkout time for enormous repos, but it requires careful configuration and is not trivially compatible with all monorepo tooling.

The Bazel tier. At a genuinely large scale, think repositories with thousands of packages, large generated artifacts, polyglot builds, or teams of hundreds of engineers, JavaScript native tools like Turborepo and Nx are not designed for what you need. Bazel (and its cousins Buck2, Please, Pants) operate at a different level of abstraction. They offer fine grained, file level caching rather than task level caching. They support remote execution, meaning build steps actually run on a distributed build farm rather than just sharing cached outputs. They handle polyglot builds (TypeScript, Go, Python, Java, Rust) under one graph. They have been designed, from the beginning, for the operational concerns of a very large engineering organization.

This is important to say plainly: most JavaScript teams will never need Bazel. A startup with five engineers, or a mid size product org with fifty, who reaches for Bazel because they read that large tech companies use it is making a mistake. Bazel has a steep learning curve, requires significant infrastructure investment, and introduces operational complexity that a small team cannot afford. The right time to evaluate Bazel is when you have exhausted what your JS native orchestrator can do, your CI costs are a significant organizational concern, and you have the engineering capacity to operate the tooling. That is a high bar.

Reach for the next tool only when the current tool's ceiling is clearly visible and your situation is clearly past it. Not before.

When a Monorepo Is the Wrong Call.

This is the part of the monorepo conversation that most tooling advocates leave out. The honest answer is that a monorepo is not always the right call. Here are the conditions under which you should resist one or walk away from one:

Loosely coupled teams with genuinely independent domains. A monorepo's core value proposition is tight coordination across a shared dependency graph. If your organization has two teams building genuinely separate products, different business domains, separate user surfaces, no shared library layer, incidentally related only because they are owned by the same company, a monorepo couples them without giving them the coupling benefit. They share CI infrastructure, merge conflicts in root level config files, upgrade churn in shared tooling, and organizational overhead, while gaining almost nothing they couldn't get from a well documented internal package registry.

Independent release cadences. If Team A ships continuously to production on a daily cycle and Team B ships a firmware artifact on a quarterly hardware cycle, putting them in the same monorepo means Team B is always being asked to keep up with Team A's changes to shared tooling, linting rules, and base configs. The cost of that maintenance falls on Team B as pure tooling tax, with no release benefit in return. Independent repos let each team own their release cycle cleanly.

When the tooling tax exceeds the integration benefit. A monorepo's overhead is real: root level config maintenance, generator authoring, cache infrastructure, the learning curve for new engineers, and the complexity of explaining why at the root does something different than inside a package. For a small team early in a product's life, these costs can easily outweigh the benefits of co location. Two or three developers building a single product probably don't need a monorepo. They need shipping velocity. Add the monorepo when the coordination problems it solves actually exist.

Org and ownership boundaries that fight the repo. A monorepo creates shared ownership pressure. When any engineer can open a PR that touches any package, code review processes, release gates, and incident responsibility all need to account for cross team changes. In organizations with strong autonomous team ownership, where Team A genuinely should not be in Team B's codebase without a formal process, a shared repo creates friction with that organizational structure. The tooling (CODEOWNERS files, branch protections, required reviewers) can partially enforce ownership, but it fights the grain of the repo. If your organizational design says "teams own their services independently," the monorepo is working against your org, not with it.

When you don't yet have the discipline to maintain it. A monorepo without generators, without boundary rules, without consistent conventions becomes a liability faster than a polyrepo does. In a polyrepo, drift stays bounded to one repo. In a monorepo, drift is contagious, a bad pattern in one package is a template that gets copied into ten new ones. If your team doesn't have the bandwidth to maintain generators, enforce conventions, and tend the graph, you will end up with a monorepo that is strictly worse than separate repos: all the coupling of a monorepo, with none of the coordination tooling that makes coupling manageable.

Migration in Both Directions.

Polyrepo to monorepo. The mechanical steps are: import each repo into the monorepo with or a dedicated migration tool, preserving commit history (losing history destroys and archaeological debugging, don't do it). Then: fix phantom dependencies that were hidden by each repo's node modules, declare explicit workspace links, add orchestration config for each package, wire the affected logic, and assign boundary tags. Do this incrementally, import one package at a time and verify the CI pipeline works before importing the next. The temptation to do it all in an atomic commit is understandable but wrong; a single massive import makes rollback and debugging very difficult.

Monorepo to split. Extracting a package from a monorepo with history intact uses or. The extracted repo carries the full commit history of just that package's files. What you lose is cross package commits, a single commit that touched both the extracted package and other packages in the monorepo will appear, in the extracted repo, as if it only touched the extracted package. This is usually acceptable. What you gain is a clean, independently versioned, independently deployable artifact. Do the extraction only after you have audited and cleaned the package boundary: if the package has phantom dependencies on monorepo internals, they will break after extraction. Fix the boundary first, then extract.

Both migrations are recoverable and can be done incrementally with eyes open. Neither should be done in panic in response to a crisis. Make the decision deliberately, execute it with a plan, and test the result before decommissioning the old shape.

A Decision Framework.

The decision between monorepo, polyrepo, and hybrid (a small number of monorepos, each scoping a coherent set of packages) comes down to four variables:

Coupling: Do the packages share a dependency graph where a change in one frequently necessitates changes in others? High coupling favors monorepo.

Cadence: Do the packages release together, or are they on independent cycles? Shared cadence strongly favors monorepo. Truly independent cadences disfavor it.

Team shape: Does one team own the whole codebase, or do multiple autonomous teams own separate domains? One team favors monorepo. Autonomous multi team org with strong ownership boundaries favors polyrepo or bounded monorepos per team.

Tooling capacity: Does your team have the bandwidth to maintain generators, conventions, and cache infrastructure? Tooling investment is a prerequisite, not a bonus feature. Without it, the monorepo degrades.

A rough mapping:

The table is a heuristic, not a formula. The real answer always requires understanding the specific team's dynamics, the maturity of the codebase, and the honest cost of the tooling.

Verification Discipline.

This ecosystem moves fast. Turborepo's configuration schema has changed between major versions. Nx's project inference has evolved significantly. Sharding configuration flags, cache invalidation semantics, generator APIs, all of these are moving targets. A pattern that was correct for Turborepo 1.x may not be correct for Turborepo 2.x. Nx 15 behaved differently from Nx 17 in meaningful ways.

The implication for you as a practitioner: do not rely on memory for specific flags, specific configuration keys, or specific version defaults. When you are writing a new CI pipeline or updating an existing one, open the docs for your specific tool at its current version and verify the flags you are using, the defaults you are assuming, and the configuration keys you are writing. This is not laziness, this is the discipline of working in a fast moving ecosystem without introducing silent regressions from outdated mental models.

The same discipline applies to everything in this lesson. The scaling story is qualitative. The sharding tradeoffs are structural. The decision framework is durable. But the specific API call you write in turbo.json or nx.json to configure sharding or affected computation, check the current docs before committing it to main.

The Workflow (Copy This).

This is a concrete sequence for designing a CI + scaling strategy for a monorepo from scratch. Run through it in order.

Step 1: Map the graph and identify your fan out bottlenecks.
Before writing any CI config, run your task orchestrator's graph visualization and find the packages with the most downstream dependents. These are your "blast radius packages", the ones where a change triggers the longest affected set. Document them. Your cache strategy needs to be strongest here, because cache misses on these packages are the most expensive.

Step 2: Establish your affected baseline.
Configure your CI system to pass the PR base ref to your orchestrator. For Turborepo this means. For Nx this means. Verify that your CI provider's shallow clone fetches enough history to compute the merge base reliably, some providers default to a depth that makes this fail silently, producing a full repo build instead of an affected build. Check your provider's docs for the minimum fetch depth required by your orchestrator.

Step 3: Configure your remote cache.
Set up your remote cache provider, Nx Cloud, Turborepo Remote Cache (self hosted or vendor hosted), or an alternative cache backend your orchestrator supports. Configure the cache read/write tokens in your CI environment as secrets. Verify that cache hits are actually occurring after the first run by checking your orchestrator's run summary output. A common mistake is configuring the cache token as a write token only, so CI can write to the cache but local developers cannot read from it, or vice versa.

Step 4: Audit your task inputs and outputs.
A cache miss on a task that should have hit is almost always caused by undeclared non determinism in inputs. Run your tasks twice on the same commit and compare the cache keys. If they differ, you have something in your inputs, an environment variable, a timestamp injected by a script, a file outside the declared glob pattern, that varies between runs. Find it and either declare it as an explicit input (so the cache key is stable but different when the value changes) or remove the non determinism from the build.

Step 5: Add sharding for remaining uncached work.
After establishing a healthy cache hit rate, add sharding for residual work. Configure your CI pipeline to spin up N parallel runners and distribute the affected task set across them. If your orchestrator has time aware sharding, enable it and let it balance based on historical timing. If not, sort tasks by a cost proxy and interleave. Verify that all runners are finishing at roughly similar times, if one consistently finishes much later than the others, your sharding is imbalanced.

Step 6: Write your package generator.
Define your package conventions first in a written document (or in this strategy doc you are writing). Then build a generator that encodes every convention: directory structure, package naming, tsconfig inheritance, boundary tags, and CI wiring. Run the generator to create a test package and verify that CI picks it up correctly, runs its tasks in topological order, and caches its outputs correctly. Treat the generator output as a first class artifact, it is the definition of what a correct package looks like in this repo.

Step 7: Set your scaling watch list.
Identify the metrics you will monitor as the repo grows: CI wall clock time (per pipeline run, trended over time), cache hit rate (anything below 70 80% on a warm cache is a signal to investigate), install time (track cold and warm), and graph computation time (your orchestrator should report this). Set qualitative thresholds at which you will revisit the strategy: "if CI wall clock exceeds X minutes even with full cache, we revisit sharding configuration." "If install time exceeds Y minutes on cold CI, we investigate caching the package store." You do not need precise numbers upfront, you need the habit of watching the metrics.

Step 8: Write the 'when NOT to monorepo' conditions for this specific repo.
In your strategy document, write down the conditions that would cause you to recommend splitting this monorepo or extracting a package. Be specific to your context: "if Team X acquires full autonomous ownership of the payments domain and their release cadence decouples from ours, we should evaluate extracting payments to its own repo." "If the shared design tokens package reaches a stable API and teams stop co evolving it, the cost of keeping it in the monorepo may exceed the benefit." Having these written down makes the future decision a planned evaluation rather than a panicked reaction.

Produce the Artifact.

Below is the template for your CI + scaling strategy document. Fill in the bracketed sections with your repo's specifics.

Pitfalls.

Pitfall 1: Rebuilding the world in CI (no affected set)
The tell: your CI pipeline runs every task in every package on every PR, regardless of what changed. Build times are long and flat, they never improve as you invest in the codebase, because touching any file touches all of CI. Engineers start merging PRs without waiting for CI because "it always takes twenty minutes."
Fix: configure affected set computation before anything else. This is the highest leverage single change you can make to a monorepo CI pipeline. Without it, caching and sharding help at the margins but cannot fix the fundamental problem that you are doing work you don't need to do.

Pitfall 2: Sharding without caching, or caching without sharding
The tell for sharding without caching: your three runner pipeline is fast on first run but just as slow on re run after a flaky test, because all three runners repeat all their work. The tell for caching without sharding: uncached work always runs on one machine and takes a long time, but re runs are fast. Both are correct partial solutions; neither is the whole solution.
Fix: implement both. Sharding minimizes wall clock on first run. Caching minimizes cost on re run and across machines. The compounding win requires both. Plan for both from the start; retrofitting one after the other works but requires re validating the pipeline configuration.

Pitfall 3: Reaching for Bazel prematurely
The tell: your team is small (under fifty engineers), your repo is modest (under a few hundred packages), and someone proposes Bazel because a large tech company mentioned using it in a conference talk. The conversation focuses on "we'll need it eventually" rather than "we have a specific problem it solves now."
Fix: solve the problem in front of you with the tool designed for your scale. Turborepo and Nx are excellent for most JS monorepos. Bazel is a significant operational investment, a build system, a dependency graph, a remote execution infrastructure, that requires dedicated tooling engineers to maintain. It is the right call for the right situation. That situation is not "early stage team worried about future scale."

Pitfall 4: No generators, so the repo drifts
The tell: you have fifteen packages and three distinct tsconfig patterns. Some packages use mappings, some don't. Some have lint configs, some don't. A new engineer copies the nearest package and inherits its particular variant of drift. Code review catches structural issues only when reviewers happen to notice them, which is inconsistent.
Fix: audit the current state of the repo, define the one correct shape, and write a generator that produces it. Then update existing packages to match, using the generator's output as the reference. Going forward, the generator is the only way to create a package. The cost of writing the generator is paid once; the benefit accumulates with every new package.

Pitfall 5: Treating monorepo as always right
The tell: your team's answer to every new service, every new product, every new team acquisition is "put it in the monorepo." The justification is always "we use a monorepo," not "this new thing is coupled to our existing graph in a way that benefits from co location." The repo accumulates loosely related things. CI times grow. Upgrade churn affects teams that don't benefit from the changes driving the upgrades. Engineers start complaining that "the monorepo is slow" or "the monorepo is complicated," which is accurate but misattributed, the problem is not the monorepo, it is the misuse of it.
Fix: make explicit the coupling/cadence/ownership conditions that justify a package being in the monorepo, and evaluate new additions against those conditions. Be willing to say "this belongs in its own repo" when the conditions aren't met. A smaller, well maintained monorepo is better than a large, degraded one.

Pitfall 6: Migrating without preserving history
The tell: when you import a polyrepo into the monorepo (or extract a package from it), the commit history is lost. now shows the import commit as the author of every line. returns one commit. Archaeological debugging, "when was this logic introduced, and why?", becomes impossible.
Fix: use or for migrations in both directions. These tools rewrite the history so that the commits appear in the new repo with their original authorship and commit messages. The history of code does not belong only to the people who wrote it; it belongs to everyone who will maintain it in the future. Preserve it.

Pitfall 7: Trusting remembered tool defaults
The tell: you configure your CI pipeline from memory or from a two year old blog post. The syntax has changed, the default cache scope is different than you expect, or the sharding flag was renamed in a recent major version. CI appears to work but is silently doing more (or less) work than you think. You discover the misconfiguration when a bug slips through that "should have been caught by CI."
Fix: verify flags, defaults, and configuration keys against the current documentation for your specific tool version before committing. Pin your tool versions in CI to avoid surprise changes on runner restart. Read the release notes when you upgrade. This is not optional due diligence, it is the baseline competence the tool ecosystem requires.

Terms Used.

affected set: The collection of packages (and their tasks) that could be impacted by a given set of changed files, computed by walking the dependency graph upstream from the changed packages.

base ref: The git reference used as the "before" state when computing which files changed. In CI this is typically the merge base with the target branch.

blast radius: Informally, the number of downstream dependents of a given package, the size of the affected set triggered by a change to that package.

build farm: A distributed system of machines that executes build and test tasks in parallel, typically associated with large scale build systems like Bazel.

cache hit: A result in which a task's outputs are retrieved from the cache rather than recomputed, because a previous run produced the same content hashed inputs.

cache key: A fingerprint computed from a task's declared inputs, source files, config files, environment variables, upstream cache keys, used to look up results in the cache.

cache miss: A result in which no matching entry exists in the cache and the task must be computed fresh.

cache poisoning: A scenario in which malicious or incorrect data is written to the cache, causing future cache hits to restore incorrect outputs.

cache trust boundary: The boundary within which you trust the provenance of cached artifacts, typically, the same organization or CI system. Sharing a cache with untrusted parties creates poisoning risk.

codegen / generator: A script or framework tool (e.g., an Nx generator) that scaffolds a new package from a template, enforcing conventions by construction.

content hashing: The practice of computing cache keys from the actual content of input files (via a hash function), so that identical content always produces identical keys regardless of when or where the task runs.

coupling: The degree to which a change in one package necessitates a change in another. High coupling is the primary condition that makes a monorepo valuable.

DAG: Directed acyclic graph, the mathematical structure of a dependency graph, where edges run from dependents to dependencies and there are no cycles.

dependency constraint: A rule enforced by tooling (e.g., Nx module boundary rules) that prohibits certain packages from importing certain other packages, encoding architectural boundaries.

fan out: The number of downstream dependents affected by a change to a given package. High fan out packages are the most expensive cache misses.

generator: See codegen.

git base ref: See base ref.

merge base: The most recent common ancestor between two git branches, used as the starting point for computing what changed in a PR.

partial checkout / sparse checkout: A Git feature that allows checking out only a subset of the working tree's files, reducing checkout time for very large repositories.

polyrepo: An architecture where each package or service lives in its own dedicated repository, with coordination handled via package registries and versioned dependencies.

release cadence: The rhythm at which a package or service ships new versions. Shared cadence is a condition favoring monorepo; truly independent cadence is a condition against it.

remote cache: A shared, network accessible cache for task outputs, allowing any machine to benefit from work done by any other machine.

remote execution: A build system capability (associated primarily with Bazel) that runs build actions on remote machines rather than just sharing cached outputs.

repo conventions: The agreed upon rules about naming, folder layout, config inheritance, and tagging that define the shape of every package in the repo.

runner: A CI machine that executes one shard of a parallel pipeline.

scaffolding: The process of creating a new package's directory structure, configuration files, and initial source from a template. See generator.

shallow clone: A git clone that fetches only a limited number of recent commits rather than the full repository history, significantly reducing checkout time in CI.

sharding: The practice of splitting a set of tasks across multiple parallel runners to reduce total wall clock time.

source of truth: The authoritative location of a piece of information. In a monorepo, the dependency graph is the source of truth for package relationships.

task dependency: A declared relationship between two tasks (e.g., build depends on upstream build tasks) that determines execution order.

tooling tax: The overhead cost, in time, complexity, and maintenance burden, of the tooling infrastructure required to operate a monorepo. Justified when the integration benefit exceeds it.

topological order: The order in which tasks can safely be executed given their dependencies, upstream tasks run before downstream ones.

workspace: protocol: A package manager directive (supported by pnpm, Yarn, and others) that resolves a dependency to a local workspace package rather than the registry.

Going Deeper.

This is the top rung of the ladder. Rather than pointing upward to a next lesson, this bridge points in two directions: inward, back to the foundation, and outward, to the living ecosystem.

Back to rung 1. Every technique in this lesson, affected builds, remote cache, sharding, generators, boundary rules, the decision framework, is ultimately in service of the coupling framing you first encountered at the bottom of the ladder. A monorepo is valuable when you have high coupling, a shared dependency graph, and a team that releases together. The whole apparatus of tooling exists to make that coupling manageable, observable, and fast. When coupling is low, no amount of tooling sophistication changes the fundamental calculus: you are paying the cost without collecting the benefit.

Come back to that framing whenever a decision feels complex. "Is this thing coupled to the rest of the repo in a way that benefits from co location?" is still the right first question, whether you are deciding on a new package, a new team's codebase, or whether to keep the monorepo at all.

Outward, to practice. The ecosystem described in this guide, Turborepo, Nx, pnpm, Changesets, TypeScript project references, moves quickly. The concepts are durable. The configuration is not. The best way to stay current is to:
Read the release notes for your orchestrator when you upgrade. Breaking changes to cache semantics, affected logic, or sharding APIs are common across major versions.
Run the generator and pipeline verification steps against a real repo, not just a mental model. The gaps between theory and practice are where the real learning lives.
Practice migrating a small polyrepo into a monorepo, and then extracting a package back out with history preserved. Doing both operations builds the muscle memory that makes future migrations feel routine rather than risky.
Revisit your cache hit rate quarterly. A healthy cache is actively maintained; it degrades as the codebase drifts and inputs become non deterministic. Monitoring the hit rate is the earliest signal of drift.

The master conductor doesn't just know the score. They know the orchestra, the hall, the repertoire's limits, and when to call the rehearsal off. You now have the full score. Go conduct something real.


Part 14. Debug.

Monorepos: Debugging at Staff Level.
How a monorepo actually breaks, stale caches that serve lies, phantom deps that travel, affected sets that skip the thing that mattered, and the ordered moves to corner each one before you burn an afternoon on the wrong layer.

Most monorepo bugs are not bugs in your code. They are bugs in the machinery around your code, the install layout, the task graph, the cache key, the affected calculation, and they share a signature: the symptom appears far from the cause, and the tooling insists everything is fine because, by its own declarations, it is. Staff level debugging here is mostly about not trusting the green: the cache says hit, the affected run says nothing changed, the install says success, and yet production is wrong. The discipline is knowing which of these layers can lie, in what way, and how to make it confess. This playbook assumes the vocabulary in concepts.md and the instruments in tools.md.

How this layer fails.

The characteristic failure modes of a monorepo, specific to this domain:
Stale cache wrong hit. A task's real input changed but the cache key didn't (an input was undeclared), so the orchestrator replays old outputs. The build is green, fast, and wrong. This is the single most insidious failure in the system because speed and success both lie in the same direction.
Phantom dependency. Code imports a package it never declared, resolving only because hoisting lifted that package to the root node modules. It works until a dedupe, a hoist elsewhere, or a strict layout removes the accidental path, then it breaks somewhere that never changed.
Affected false negative. A change's real blast radius includes a package the affected engine didn't flag, because a runtime edge (dynamic import, convention read config, generated file) isn't in the declared graph or inputs. CI runs "only what's affected," passes, and ships the break.
Cycle induced disorder. A dependency cycle  has no valid topological order. Some tools error; worse, some silently pick an order and produce nondeterministic build results depending on scheduling.
Lockfile / resolution drift. Two machines resolve node modules differently, a stale lockfile, a hoisting difference, a specifier not rewritten on publish, producing "works here, fails there" with identical package.json files.
Boundary erosion. No single failure; a slow rot where deep imports and illegal edges accumulate until the graph can't be refactored safely. The "bug" is that a change you thought was local wasn't, because something reached into an internal path it shouldn't have.
Version mismatch at the seam. A shared package's public surface changed, but a consumer cached against the old surface, or a range resolved to an unexpected version on publish. The types say one thing, the runtime does another.

The triage sequence, the first 15 minutes.

Order matters because each check is cheaper than the next and rules out a whole class of cause. Do them in this order and stop when one fires.
Reproduce with the cache OFF, first. Before anything else, run the failing task with caching disabled (force a clean, cacheless execution). This is move number one because it instantly partitions the entire problem space: if the failure disappears without the cache, you have a stale cache wrong hit and you're now hunting a missing input, a completely different investigation than a real code bug. If it persists, the cache is innocent and you've saved yourself from chasing a ghost. Never debug a monorepo failure against cached results; you don't know what you're actually running.
Confirm what actually ran. Look at the orchestrator's run plan / summary for this command: which packages executed, which were restored from cache, which were skipped as unaffected. The bug is very often "the package that broke was never rebuilt", an affected false negative or a wrong hit, and the run plan tells you that in one glance. If the broken package shows "cache hit" or "skipped," your cause is upstream of the code.
Diff the install, not the manifests. If the failure smells like resolution ("cannot find module," a wrong version at runtime, works here fails there), inspect the resolved tree with /, and check the lockfile is current. Identical package.json files routinely produce different installed graphs.
Only now, suspect your code. If the cache is off, the right packages ran, and the install resolved identically, then and only then is it a normal bug in the diff, and you debug it like any other.

The why of this order: the cheap machinery checks (cache, run plan, install) each eliminate an entire category of monorepo specific cause, and each is faster than reading code. Debugging the code first means you might spend an hour finding "the bug" in a package that a stale cache meant never even ran your fix.

Localizing the fault, cutting the search space.

The monorepo gives you an unusually clean way to bisect, because the graph is the search space.
Bisect along the dependency graph, not the file tree. When a downstream app breaks, the fault is in the app or in something upstream of it. Walk the topological order: does the failing app's immediate dependencies build and test clean in isolation? If yes, the fault is in the app; if no, descend to the failing dependency and repeat. Each step halves the graph you're searching, and the graph is usually far shallower than the file count suggests.
Bisect the cache key by toggling inputs. For a suspected wrong hit, you don't need to find the missing input by reading, you can bisect it. Take the task that lied, and force run it while changing one candidate input at a time (an env var, a config file, a generated artifact). The input whose change should have busted the key but didn't is your culprit. This turns "some input is missing" into a bounded search over the task's declared input list versus what it actually reads.
Bisect across the affected boundary. For a false negative, the question is "which edge did the engine not see?" Compare the affected set the engine computed against the set you believe the change touches. The delta, packages you expected but the engine didn't flag, points straight at the missing edge, usually a dynamic import or a convention based file read that isn't a declared dependency.
Bisect in time with git, honestly. Standard still works, but in a monorepo you must build cleanly at each step, a cached artifact from a later commit contaminating an earlier one will send bisect the wrong way. Disable the cache for the bisect run.

The hard bugs.

The classic nightmares of this domain and how a staff engineer corners each:
The stale cache heisenbug. Green build, wrong output, and it vanishes the moment you look too hard (because clearing the cache to "get a clean look" also destroys the evidence). Corner it by reproducing the hit before you clear anything: capture the cached output, then force a cacheless run, then diff. Different output proves a missing input; now bisect inputs. The trap is that clearing the cache "fixes" it temporarily and hides the bug until the next machine hits the same stale key.
The traveling phantom. Works on every developer machine, breaks in one CI job or after a dependency bump, because that environment deduped or hoisted differently and the accidental resolution path disappeared. Corner it by reproducing under the strict layout (pnpm's symlinked model), which fails the undeclared import immediately and at the exact site, instead of far away. The fix is to declare the dependency you were secretly relying on.
The invisible edge false negative. A change ships through affected only CI and breaks a package the tooling swore was untouched, because the real dependency is a dynamic import or a runtime file read, not a declared edge. Corner it by auditing the delta between computed affected and believed affected, then making the hidden edge explicit, declare it, or move the coupling into a real dependency so the graph can see it. An edge the tooling can't see is an edge it can't protect you from.
The cycle that only bites under parallelism. A dependency cycle produces no deterministic build order; with serial builds it may happen to work, then flakes the moment the orchestrator parallelizes or reorders. Corner it by having the tool print/detect the cycle (graph rendering surfaces it), then break it structurally, extract the shared piece into a third package. Do not "fix" it by pinning the run to serial; that hides a real architectural defect.
The publish time version seam. Everything works inside the repo, then an external consumer of a published package breaks, because a specifier didn't get rewritten to a real semver range on publish, or fixed vs independent versioning bumped something wrong. Corner it by inspecting the published artifact (a dry run publish, then read the emitted package.json), not the in repo source, the bug lives in the transform between them, invisible from inside the monorepo.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The build is slow, so the cache is broken." Usually the opposite: the cache is fine and the affected set is large because a shared library has too many dependents. The fix is architectural (split the shared package), not "clear the cache", clearing it makes the next run slower, not faster.
"Clearing the cache fixed it, so the cache was the problem." Clearing the cache masks a missing input, it doesn't fix it. The bug returns the instant any machine recomputes the same incomplete key. A cache clear that "fixes" a bug is a confession that an input is undeclared, chase that, not the cache.
"The package.json files are identical, so it's not a dependency issue." Identical manifests routinely resolve to different installed trees via hoisting or a drifted lockfile. The manifest is the declaration; the bug lives in the resolution. Diff the resolved tree.
"CI is red but it passes locally, so CI is flaky." Far more often CI is correct and your local run is the liar, a local cache hit skipped the very package CI rebuilt from scratch. Distrust the green local run before you distrust red CI.
"It's a type error, so it's a TypeScript bug." Cross package "cannot find module" or phantom type errors are frequently project reference or path mapping drift, the type graph out of sync with the build graph, not a compiler fault. Check that references and emitted declarations are current before blaming tsc.

When to stop debugging.

Root causing is a luxury; a broken shared library taking out forty downstream packages is an emergency. The staff judgment is knowing when to switch from understand it to stop the bleeding.

Mitigate/rollback first when the blast radius is wide and growing. If the fault is in a base library that many packages depend on, every minute of root causing is a minute of downstream breakage. Revert the offending change (or roll back the release) first, restore green, then investigate on your own clock. The monorepo makes this cleaner than a polyrepo: the offending change is usually one atomic commit, so the revert is one commit too.

A wrong cache hit demands immediate containment. Because a stale hit propagates, every machine that recomputes the bad key serves the same stale output, you contain before you cure: invalidate or bypass the poisoned key for the affected task so no further machine builds on the lie, then hunt the missing input. Containment here is not a fix; it's a tourniquet.

Preserve evidence while you stabilize. The tension is that the fastest mitigation (clear the cache, revert, redeploy) also destroys the state you need to diagnose. So before you clear a suspect cache, capture its output and its key inputs; before you revert, note the exact failing commit and save the run summary/logs. Roll back with a breadcrumb trail, not a broom. A rollback that erases the evidence guarantees the same bug returns because you never learned what fed it.

Stop root causing when the next hour of investigation costs more than the outage. If the system is stable behind a rollback and the bug is intermittent and low severity, it is legitimate to file it with the evidence you preserved and move on. Staff level is not "always find the root cause", it's "spend the debugging budget where the risk actually is."

See also.
tools.md, the instruments this playbook drives
concepts.md, the concept ladder every failure mode maps back to
debugging, general systematic debugging discipline
cicd pipelines, pipeline level affected, caching, and rollback
pnpm, the strict layout that surfaces phantom deps early


Part 15. Tools.

Monorepos: Tools.
The staff engineer's instrument panel, the handful of tools that let you see the graph, run only what changed, cache the rest, and prove nothing rotted, plus what each one is blind to.

A monorepo has no single "tool." It has a stack of them, each answering one question the layer below cannot: the package manager answers what is installed and linked, the orchestrator answers what runs and in what order, the cache answers what can be skipped, the affected engine answers what this change touched, and the boundary linter answers is the architecture still legal. The staff move is not memorizing flags, it is knowing which instrument reads which fault, and configuring them before an incident so the graph, the cache keys, and the boundaries are already legible when you are under pressure. Everything here builds on the vocabulary in concepts.md; if a term feels thin, that ladder is where it's grounded.

The toolbox at a glance.

Core tools, deeply.

The package manager (pnpm / yarn / npm workspaces).

What it is. The layer that turns a folder of packages into one project: a workspaces array (npm/yarn) or (pnpm) declares the package globs, a single root install produces one lockfile, and local packages link to each other on disk via the protocol instead of the registry.

How a staff engineer actually uses it. Not "run install and hope." You treat the lockfile as evidence and the install layout as a suspect. When someone reports "it builds in CI but not locally," your first instinct is that the two machines resolved node modules differently, so you reach for to see why a package is present and which dependency pulled it in, and to see the actual resolved tree, not the declared one. On pnpm you lean on the strict symlinked layout deliberately: it converts phantom dependencies from a lurking production bug into an immediate resolution error at dev time. That is the whole reason serious monorepos standardize on it (see the standalone pnpm guide for the store internals).

One power move. When a build is nondeterministic across machines, diff the resolved trees, not the manifests. Two package.json files can be identical while their installed graphs differ because of hoisting or a drifted lockfile, on the offending import usually names the culprit in one shot.

Blind spot. The package manager knows what is installed and linked. It has no idea what your code actually imports at runtime. A dependency you declared but never use looks fine to it; a hoisted package you import without declaring (a phantom dep) looks fine to it under a flat layout. It cannot tell you your task graph is slow, your cache is stale, or your architecture is tangled, those are other instruments.

The task orchestrator (Turborepo / Nx).

What it is. A layer above the package manager that reads the dependency graph and runs tasks in topological order with safe parallelism. You declare tasks once, turbo.json for Turborepo, nx.json plus project config for Nx, including each task's dependencies (, where means "upstream first"), its inputs (files/settings that affect the result), and its outputs (, etc.).

How a staff engineer actually uses it. The tutorial teaches you to make build work. The staff job is making inputs and outputs honest, because those two declarations are load bearing for everything above: ordering now, and caching plus affected detection later. When you add a task, you interrogate it: does it read a file the inputs don't list (a future stale cache bug), or does it declare an input so broad that every run misses cache (a hit rate killer)? Turborepo is deliberately minimal and config light; Nx is a platform with plugins, inferred targets, and generators. Pick on team size and appetite for config, not hype, but treat both as the same graph plus task config engine underneath.

One power move. Before trusting a pipeline, do a dry planning pass, have the orchestrator print the task graph it would run for a given command without executing it. If the plan runs build in a dependent before its dependency, or fans out to packages you didn't expect, your dependsOn or inputs are wrong, and you've found it in seconds instead of mid incident.

Blind spot. The orchestrator trusts your declarations absolutely. It cannot detect an input you forgot to declare, it will happily order, cache, and skip based on a false picture. It also can't tell you whether a task should exist or whether its output is correct; it only guarantees order and parallelism given what you told it.

The build cache (local and remote).

What it is. A content addressed store. The orchestrator hashes a task's inputs, source files, resolved dependency versions, config, relevant env vars, and the command itself, into a cache key. Same key seen before is a hit: outputs and logs are replayed, the task never runs. New key is a miss: it runs, then stores its result. Remote caching shares that store across machines so CI reuses what a teammate built and vice versa.

How a staff engineer actually uses it. You treat the cache as a correctness surface, not just a speed knob. The dangerous failure is not a slow build, it's a wrong hit: an undeclared input changed, the key didn't, so the cache serves stale output and everyone downstream builds on a lie. So you audit cache keys the way you'd audit auth: what goes into this hash, and is anything that affects output left out (a generated file, an env var, a tool version)? You also treat the remote cache as a trust boundary, anything with write access can hand every other machine arbitrary build artifacts, so write credentials are scoped tightly (typically CI writes, developers read).

One power move. When you suspect a stale cache bug, don't guess, force a clean, cacheless run of the suspect task and compare its output to the cached one. If they differ, you've proven an input is missing from the key; now you hunt which file the task reads that the inputs don't list. This turns "the cache is haunted" into a bounded search.

Blind spot. The cache is purely content based. It knows nothing about time, intent, or correctness, only whether these exact declared inputs produced output before. It cannot know that the "input" you omitted mattered. Garbage in key, garbage hit out.

The affected engine ( / ).

What it is. The thing that makes large monorepos viable. Given a git base ref (usually the merge target, e.g. ), it diffs to find changed files, maps them to the packages that contain them, then walks the graph to add every transitive dependent. That set, changed packages plus everything downstream, is the affected set, and running tasks only on it turns a 40 minute CI run into a 2 minute one.

How a staff engineer actually uses it. You internalize the asymmetry: editing a leaf app affects only that app; editing a shared base library fans out to everything below it. So when CI is slow, you don't just add runners, you ask why the affected set is large, and the answer is usually a bloated shared package that half the repo imports. The fix is architectural (split the shared lib), not operational. You also know the affected set is only as correct as your task inputs: a missing input yields a false negative, a package that should have rebuilt is skipped, the scary kind, while an over broad input yields a harmless but wasteful false positive.

One power move. Pin the base ref to the PR's actual merge target, not a fixed branch tip that drifts. An affected run against the wrong base either under tests (you diffed against something too new) or rebuilds the world (you diffed against something ancient). Getting the base ref right is half of getting affected right.

Blind spot. Affected reasons over the declared graph and the declared inputs. A dependency that exists at runtime but isn't declared (dynamic import, a config file read by convention, a generated artifact) is invisible to it, and invisible edges are exactly how a "safe, affected only" run ships a break.

The boundary linter (Nx tags / ESLint import rules).

What it is. The mechanism that keeps the dependency graph from rotting into a hairball. You tag packages (, ) and declare constraints, "apps may depend on features, features may not depend on other features, nothing may depend on apps", enforced as a lint rule that fails CI on a forbidden import. ESLint import restriction rules and TypeScript path config achieve similar guards without Nx.

How a staff engineer actually uses it. As executable architecture. The dependency graph is an architectural document; a boundary rule is that document made unfailable. You add the rule the moment a layering decision is made, because a rule added after the violations exist just produces a wall of red you'll be tempted to suppress. You also police the public surface, packages depend on a sibling's declared exports, never a deep internal path, because deep imports are how "we'll refactor later" becomes "we can never refactor."

One power move. Encode the layering as a rule before the second violation, not after the twentieth. One failing import in a PR is a teachable moment; two hundred pre existing violations are a suppression file.

Blind spot. The linter enforces the rules you wrote. It cannot tell you the rules are wrong, or that your layering doesn't match how the system actually needs to evolve. It catches illegal edges, not bad architecture.

Choosing under pressure.

"CI suddenly takes 40 minutes." Reach for the affected engine first, not more runners. Confirm it's diffing against the right base ref and actually filtering. If affected is correct but still huge, the real question is graph shape, one shared package with too many dependents, and that's a / investigation, then an architectural fix.

"It builds in CI but not on my laptop" (or vice versa). Reach for the package manager. This is almost always a resolution/layout difference, a drifted lockfile, hoisting, or a phantom dependency. on the failing import and a diff of the resolved trees beats staring at manifests.

"We shipped a stale build / the cache is haunted." Reach for the cache key audit. Force a clean cacheless run of the suspect task, compare to the cached output, and if they differ, hunt the input missing from the key. Do not "just clear the cache" and move on, that hides the bug until the next hit.

"Someone imported across a boundary and broke the layering." Reach for the boundary linter. If the rule exists, CI already caught it, read the violation. If it doesn't exist yet, this incident is the argument for adding it now, while there's exactly one violation to fix.

Setup that pays rent.

The staff move is that the incident is not the time to add the instrument. Configure these before you need them:
Honest task inputs and outputs, from the first task. Every future guarantee, correct ordering, correct affected sets, correct cache hits, inherits from these declarations. A task whose inputs omit a file it reads is a stale cache bug scheduled for later. Get them right when the task is small and you understand it, not during an incident when you don't.
The strict (symlinked) node modules layout. Adopting pnpm's strict layout early converts phantom dependencies from production surprises into dev time resolution errors. Retrofitting it onto a repo that grew fat on hoisting is a migration; choosing it on day one is free.
A base ref convention for affected runs. Decide and document what CI diffs against (the PR merge target) so affected is correct by default rather than per pipeline guesswork. A wrong base ref silently under tests.
Remote cache with a scoped trust model. Stand up remote caching and its access control together: who writes (usually CI), who reads (everyone). Bolting on write access control after the cache is already shared is how you discover the trust boundary the hard way.
Boundary tags and rules while the repo is small. Ten packages is the cheap time to encode layering; two hundred is the expensive time. The rule is nearly free when there's nothing to fix and nearly impossible when there's everything to fix.
A rendered graph you can actually look at. Wire up (or the equivalent print) so that when a build fans out unexpectedly, you can see the forty dependents instead of theorizing about them.

See also.
debug.md, the staff level debugging playbook for when these instruments disagree
concepts.md, the concept ladder these tools operate on
pnpm, the strict store and workspace protocol in depth
cicd pipelines, where affected + cache + sharding become a pipeline
typescript, project references and cross package type checking


Part 16. Dictionary.

Monorepos, One Repo, Many Packages, Dictionary.

Every term used across the ten lessons, defined in plain English. Terms are grouped roughly alphabetically; related clusters are kept together where that helps more than strict ordering.

affected build: A build (or test, lint, lint, etc.) that runs only the packages whose source or dependencies changed since a given base ref. Instead of rebuilding everything, the orchestrator computes the affected set and skips the rest.

affected set: The collection of packages that need to be re run for a given task, computed by walking the dependency graph outward from every package that changed. A change in a shared utility fans out to every package that depends on it.

atomic commit: A single git commit that contains coordinated changes across multiple packages simultaneously. This is one of the primary advantages of a monorepo, you can ship a breaking change in a library and all its call sites in one commit, so the repo is never in a half migrated state.

Bazel: A hermetic, language agnostic build system originally developed at Google and open sourced. It achieves very fast incremental builds through strict input/output declarations and a distributed build cache, but requires significantly more configuration than Turborepo or Nx. Typically adopted only at very large scale.

barrel file: A file (commonly index.ts) that re exports everything from a package's internal modules, creating a single entry point. Barrel files define the public surface of a package; consumers import from the barrel, not from deep internal paths.

base tsconfig: A tsconfig.json that lives at the repo root and declares shared compiler settings (target, lib, strict flags, etc.). Individual packages extend it and add only what's package specific, ensuring consistency without duplication.

base ref: The git ref (branch name, commit SHA, or tag) used as the "before" side when computing which files changed. In CI this is usually the target branch; locally it defaults to the main/master branch tip.

blast radius: The set of packages that must be rebuilt, retested, or republished when a given package changes. A highly depended upon shared library has a large blast radius; a leaf app has a small one.

build cache: A store (local filesystem or remote service) that maps a cache key to the outputs of a previously completed task. When the key matches, the outputs are restored and the task is skipped entirely.

build farm: A pool of machines that execute build and test tasks in parallel, typically via a remote execution protocol. Used at large scale (Bazel Remote Execution, Google/Meta internal systems) when a single CI machine is the throughput bottleneck.

cache hit: The condition where a task's computed cache key already exists in the cache, meaning the task's outputs can be restored without re running it.

cache key: A fingerprint derived from everything that could affect a task's output, source file hashes, dependency versions, environment variables, tool versions, etc. If the key is identical to a previous run, the outputs are assumed to be identical too.

cache miss: The condition where no cached result exists for a task's computed key, so the task must be executed and its outputs stored for future runs.

cache poisoning: A security or correctness failure where a malicious or incorrect result is stored in the cache and later served to other machines. In a shared remote cache, a compromised or buggy build can corrupt outputs that other developers or CI jobs then consume.

cache trust boundary: The line that separates cache entries you fully trust (your own local cache) from entries you trust conditionally (a shared remote cache where another machine produced the output). Understanding this boundary is critical when deciding whether to enable remote caching for security sensitive builds.

Changesets: A tool (originally from the Changesets project, widely adopted in the JS ecosystem) for managing versioning and changelogs in a monorepo. Contributors add small "changeset files" describing their intent; the release command aggregates them into semver bumps and updated changelogs.

changeset file: A small Markdown file added to the directory that declares which packages a PR changes and what kind of semver bump is warranted (patch/minor/major). At release time, Changesets consumes all pending changeset files to compute the final version bumps.

changelog: A human readable file (typically CHANGELOG.md) per package that records what changed in each version. Changesets generates and updates these automatically from changeset files.

CI pipeline: The automated sequence of steps (install, build, test, lint, publish) that runs on a CI service (GitHub Actions, CircleCI, etc.) whenever code is pushed. In a monorepo, a good CI pipeline uses affected detection and remote caching to stay fast as the repo grows.

codegen: See generator.

composite (TypeScript): A tsconfig.json option  that tells tsc to treat a package as a referenced sub project. It enables incremental type checking and is required for TypeScript project references to work.

concurrency: The number of tasks allowed to run at the same time. Turborepo and Nx both let you configure a maximum concurrency to avoid overwhelming CI machines while still parallelizing independent tasks.

content hashing: Computing a hash (e.g., SHA 256) of a file's contents rather than using its name or modification timestamp. Content hashing is more reliable for cache keys because renaming a file or touching its mtime without changing contents doesn't invalidate the cache.

Corepack: A Node.js built in tool (shipped since Node 16) that manages package manager versions. It reads the packageManager field in package.json and ensures the declared version of npm, Yarn, or pnpm is used, preventing version drift across machines.

coupling: The degree to which two packages depend on each other's internals. High coupling means changes in one package frequently force changes in another; low coupling means packages can evolve independently. A monorepo makes coupling visible through the dependency graph.

cycle (graph): A path in the dependency graph that loops back to its starting node (A depends on B depends on A). Cycles break topological ordering and make it impossible to determine a safe build order; package managers and task orchestrators typically detect and reject them.

DAG: See directed acyclic graph.

declaration file: A file that contains only TypeScript type information for a package, without runtime code. When a package is compiled with tsc, declaration files are emitted alongside the JavaScript so downstream consumers get type checking without access to the source.

declaration map: A file that maps positions in a declaration file back to the original TypeScript source. With declaration maps, "Go to Definition" in an editor navigates to the actual source instead of the generated.

deep import: An import that reaches into a package's internal file structure rather than going through its declared entry point (e.g., ). Deep imports bypass the package's public surface and create fragile couplings that can break on any internal refactor.

dependency: A package that the current package requires to function. Listed in dependencies (runtime) or devDependencies (build/test time) in package.json.

dependency constraint: A rule that forbids certain packages from depending on others, enforced at lint time (Nx) or via ESLint rules. Example: packages tagged must not import packages tagged.

dependency graph: The full picture of which packages depend on which other packages across the repo. In a monorepo, this graph is the foundation for computing build order, the affected set, and blast radius.

dependsOn: The field in a Turborepo turbo.json or Nx project.json task definition that declares what must complete before this task can run. Entries prefixed with refer to the same task in upstream dependencies; entries without refer to other tasks in the same package.

dependent: A package that depends on the current package, i.e., a downstream consumer. If you change package A, all of A's dependents may need to be rebuilt.

deterministic build: A build where the same inputs always produce bit for bit identical outputs regardless of when or where the build runs. Determinism is a prerequisite for a trustworthy cache; non deterministic builds (e.g., those that embed timestamps) produce false cache misses or, worse, silently incorrect cache hits.

devDependencies: Packages needed only at development, build, or test time, not at runtime. In a monorepo, most tooling (TypeScript, ESLint, test runners) lives in devDependencies at the root so packages don't duplicate them.

directed acyclic graph: A graph where edges have direction (A becomes B means "A depends on B") and there are no cycles. The package dependency graph in a monorepo is (or should be) a DAG, which is what makes topological ordering possible.

edge (graph): A directed connection between two nodes in the dependency graph, representing "this package depends on that package." Edges are the mechanism through which changes propagate, a change fans out along edges to all downstream dependents.

entry point: The file (or files) a consumer imports when they use your package, declared via the main, module, or exports field in package.json. Keeping entry points narrow and explicit is how you define a package's public surface.

exports field: The key in package.json that declares precisely which subpaths of a package are importable by consumers. Paths not listed in exports are effectively private; attempting to import them will fail in modern Node.js. This is the recommended way to define a package boundary.

false negative (caching): A cache miss that occurs even though the outputs would have been identical, i.e., the cache incorrectly decides it can't reuse a result. Caused by poorly specified task inputs that capture irrelevant files. False negatives waste time but don't cause correctness problems.

false positive (caching): A cache hit that serves stale or incorrect outputs, i.e., the cache incorrectly decides it can reuse a result when it shouldn't. Caused by under specified task inputs that miss relevant files. False positives are dangerous because they silently produce wrong builds.

fan out: The propagation of a change from one package outward to all its downstream dependents. A change in a widely used shared utility "fans out" across many packages in the affected set, potentially triggering a large rebuild.

fixed versioning: A versioning strategy (also called lockstep versioning) where all packages in the monorepo share the same version number and are bumped together. Every release cuts all packages at the same version, regardless of whether each one changed.

flat node modules layout: The classic npm/Yarn v1 hoisting strategy that installs all packages (from the entire dependency tree) into a single top level node modules folder. It minimizes disk usage by deduplicating, but enables phantom dependencies because any package can require any other package that happens to be hoisted.

generator: A script or CLI command (Nx has built in generators; Turborepo can use custom scripts) that scaffolds new packages, components, or configuration files from a template, enforcing repo conventions automatically. Also called codegen or scaffolding.

git base ref: See base ref.

hoisting: The behavior of npm and Yarn v1 workspaces where packages from nested node modules directories are "hoisted" up to the root node modules so they can be shared. Hoisting reduces duplication but is the root cause of phantom dependencies.

import restriction: A lint rule (typically via ESLint's or Nx's module boundary rules) that statically prevents certain import paths from being used. Used to enforce package boundaries, prevent deep imports, and uphold dependency constraints.

incremental build: A build that reuses previously computed outputs and only redoes work for inputs that changed. Turborepo and Nx implement incremental builds via content hashed caching; TypeScript implements them via tsbuildinfo files.

incremental type checking: TypeScript's ability (when composite and incremental are enabled) to cache type information in files and skip re checking files whose inputs haven't changed. Dramatically speeds up tsc in large monorepos.

independent versioning: A versioning strategy where each package in the monorepo has its own version number and is bumped only when it actually changes. Consumers can adopt new versions of individual packages without taking a version bump for packages they didn't need. Changesets supports both fixed and independent strategies.

local cache: A cache stored on the developer's own machine, typically in a hidden directory (e.g., or a system cache dir). Local cache hits are nearly instant and private to that machine.

local linking: The mechanism by which one workspace package can import another as if it were an installed npm package, without publishing to a registry. The package manager creates a symlink (or equivalent) in node modules so that resolves to the local source.

lockfile: A file (, yarn.lock, or ) that records the exact resolved versions and checksums of every package in the dependency tree. Committing the lockfile ensures every developer and every CI run installs identical trees.

lockstep versioning: See fixed versioning.

merge base: The common ancestor commit between two branches, computed by. Task orchestrators use the merge base (or the branch tip of the target branch) as the base ref when computing which files changed in a feature branch.

migration: The process of moving packages, configuration, or build infrastructure from one tool or structure to another within a monorepo. Because all packages live in one repo, migrations can often be done atomically in a single PR, which is one of the monorepo's structural advantages.

module boundary rule: An Nx lint rule (implemented via an ESLint plugin) that reads tags on packages and enforces declared dependency constraints. Packages that violate the rules produce lint errors, preventing the import from being merged.

module resolution: The algorithm Node.js (and TypeScript) uses to turn an string into an actual file path. In a hoisted monorepo the resolution walks up the node modules tree; in pnpm's symlinked layout, it follows symlinks through the virtual store.

monorepo: A version control repository that contains multiple distinct packages (libraries, apps, services) managed together. All packages share a single git history and are typically installed with one command via workspaces, enabling atomic changes across package boundaries.

node (graph): A single package in the dependency graph. Each node has a set of incoming edges (its dependencies) and outgoing edges (its dependents).

node linker: A pnpm configuration option that controls how packages are installed. The default  uses a symlinked layout with the virtual store; setting it to hoisted makes pnpm behave more like npm/Yarn v1. Most monorepos use the default.

node modules: The directory where package managers install resolved dependencies so that Node.js's module resolution can find them. In a monorepo with workspaces, there is typically one root node modules plus per package node modules for packages that couldn't be hoisted or that differ across packages.

no restricted imports: An ESLint rule that statically forbids importing from specified paths or patterns. In a monorepo it is used to ban deep imports and to prevent packages from importing across enforced boundaries.

npm workspaces: The workspace feature built into npm (v7+). Declaring a array in the root package.json tells npm to symlink local packages into node modules and run a single install across all of them.

Nx: A monorepo build system and development toolkit (open source, maintained by Nrwl) that provides task running with caching, affected detection, code generators, module boundary enforcement, and an optional cloud cache service (Nx Cloud). Configured primarily via nx.json and per project project.json files.

Nx Cloud: The optional remote caching and distributed task execution service offered by Nrwl for Nx monorepos. When enabled, cache artifacts are stored in the cloud and shared across all developers and CI runners.

Nx daemon: A background process that Nx starts to keep the project graph warm between runs. Without the daemon, Nx re computes the graph from scratch on each invocation; the daemon caches that computation, making repeated local runs faster.

nx.json: The root configuration file for an Nx monorepo. Declares default task runners, caching settings, affected detection configuration, and global task pipeline settings that apply across all projects.

package: A directory with its own package.json that encapsulates a unit of code, a library, an application, a set of utilities. Packages are the fundamental building block of a monorepo; the workspace feature knits them together.

package boundary: The explicit contract between a package and the outside world, defined by its entry points and exports field. Everything inside the boundary is an implementation detail; only what's exported is public and stable.

parallelism: Running independent tasks simultaneously on multiple CPU cores or machines. Task orchestrators analyze the dependency graph to determine which tasks have no unfulfilled dependencies and can safely run in parallel.

path mapping (paths): A TypeScript compilerOptions.paths configuration that maps import specifiers (e.g., ) to actual file paths on disk (e.g., ). Used alongside project references so the TypeScript language server resolves imports correctly without requiring packages to be built first.

peer dependency: A dependency that a package requires its consumer to provide, rather than bundling itself. Common for packages like React that should only exist once in the dependency tree. In a monorepo, peer dependencies must be explicitly installed in the consuming package's package.json.

phantom dependency: A package that a module can require or import even though it is not declared in that package's own package.json, it got there by accident through hoisting. Phantom dependencies cause breakage when the package tree changes (e.g., the package that incidentally brought in the dependency is removed or upgraded).

pipeline configuration: The section of turbo.json (or nx.json) that declares how tasks relate to each other, which tasks must run before which, what files count as inputs, and what directories count as outputs. The pipeline is how the orchestrator knows what to cache and what to parallelize.

pnpm workspaces: The workspace feature in pnpm, declared via a file at the repo root. Similar to npm/Yarn workspaces but uses pnpm's symlinked, content addressed layout, which prevents phantom dependencies by default.

pnpm workspace.yaml: The configuration file that tells pnpm which directories contain workspace packages (e.g., ). It is the pnpm equivalent of the workspaces field in npm/Yarn's root package.json.

polyrepo: The alternative to a monorepo, each package or service lives in its own dedicated repository. Polyrepos give each team full autonomy and smaller clone sizes, but coordinating cross repo changes requires multiple PRs, versioned releases, and updated dependencies at each step.

private package: A package with in its package.json, which prevents it from being accidentally published to an npm registry. Most apps and internal utilities in a monorepo are marked private; only libraries intended for external consumption are public.

project inference: The Nx feature that automatically detects projects and their tasks by scanning the repo for known configuration files (package.json, project.json, framework config files) without requiring explicit registration in a central config. Reduces manual setup in large repos.

publish: The act of uploading a built package to an npm registry (npmjs.com or a private registry) so external consumers can install it. In a monorepo, Changesets (or similar tools) orchestrates versioning and publishing across multiple packages in the right order.

registry: A server that hosts npm packages and responds to requests. The default public registry is registry.npmjs.org. Organizations often run a private registry (Verdaccio, GitHub Packages, Artifactory) for internal packages.

release cadence: How frequently packages are versioned and published. A monorepo can support anything from continuous "ship every merge" cadences to periodic coordinated releases. Fixed versioning typically implies a shared cadence; independent versioning allows per package cadences.

remote cache: A cache stored outside the local machine, typically a cloud service or a shared network store, that can be populated by one machine and consumed by others. Remote caching means a build computed in CI is never repeated by another developer or another CI run.

remote execution: A build strategy where individual tasks are sent to a pool of remote machines (a build farm) for execution, rather than running locally. More infrastructure than remote caching alone; primarily used with Bazel or at very large scale.

repo conventions: Shared rules, templates, and standards applied across all packages in a monorepo, file naming, folder structure, export patterns, tsconfig shape, lint rules. Enforced via generators (so new packages start correct) and lint rules (so existing packages don't drift).

root package.json: The package.json at the repository root. In a monorepo it declares the workspace packages, installs shared dev tooling, and provides scripts that run repo wide commands. It is typically marked since the root itself is not a publishable package.

run summary: A report produced by Turborepo (and similar tools) after a pipeline run, showing which tasks ran, which were cache hits, how long each took, and why each was or wasn't cached. Essential for diagnosing cache misses.

scaffolding: See generator.

scope tag: An Nx tag applied to a project that indicates which product domain or team owns it (e.g., ). Scope tags are one axis of the two axis / tagging pattern and are used to write cross domain dependency constraints.

semver: Semantic Versioning, the convention of expressing a package version as MAJOR.MINOR.PATCH. A patch bump fixes bugs without breaking changes; a minor bump adds backward compatible features; a major bump introduces breaking changes.

semver bump: The act of incrementing one component of a package's version number to signal the nature of its changes. Changesets automates semver bumping based on changeset files.

sharding: Splitting a large task (e.g., a test suite) into N independent slices that run in parallel on N CI machines. Combined with affected detection and remote caching, sharding is how monorepos keep CI times manageable as the test suite grows.

shallow clone: A that fetches only the most recent N commits rather than the full history. Used in CI to speed up checkout, but can break affected detection if the base ref is older than the shallow depth.

single root lockfile: One lockfile for the entire monorepo, shared across all packages, produced by running the package manager once at the root. A single lockfile ensures all packages resolve to the same version of shared dependencies and makes dependency auditing simpler.

source of truth: The canonical location for a piece of data or configuration. In a monorepo, the repo itself is the single source of truth for all package versions, dependencies, and build state, there is no need to cross reference multiple repos.

sparse checkout: A git feature that checks out only a subset of the repo's files, rather than the full working tree. Useful in extremely large monorepos where a team only needs files in their subtree and a full checkout would be too slow or too large.

symlinked node modules: An installation layout (used by pnpm by default and optionally by Yarn) where each package's node modules contains only symlinks to entries in a central content addressed store, rather than duplicated file trees. This prevents phantom dependencies by ensuring that only explicitly declared dependencies are resolvable.

task dependency: The relationship between two tasks that constrains execution order. If task test in package B has a task dependency on build in package A (because A is a dependency of B), then A must be built before B can be tested.

task inputs: The files and environment variables that, if changed, should invalidate a task's cached result. Specifying inputs too broadly causes unnecessary cache misses; specifying them too narrowly risks false positive cache hits.

task orchestrator: A tool that reads the repo's package graph and task dependency configuration, then executes tasks in the correct order (respecting dependsOn), in parallel where possible, and with caching. Turborepo and Nx are the two dominant JS/TS task orchestrators.

task outputs: The files produced by a task (e.g., ) that the orchestrator captures and stores in the cache. On a cache hit, these files are restored to disk so downstream tasks can consume them without re running the producing task.

task runner: See task orchestrator.

tooling tax: The overhead (complexity, configuration, maintenance, onboarding friction) imposed by the tools required to make a monorepo work. The tooling tax is zero for a single package repo but grows with repo size; it is a primary argument for not adopting a monorepo until you have enough packages to justify it.

topological order: An ordering of the nodes in a DAG such that for every directed edge A becomes B (A depends on B), B appears before A. In a build system, topological order means dependencies are always built before the packages that depend on them.

transitive dependency: A dependency that you depend on indirectly, your package depends on A, A depends on B, so B is a transitive dependency of yours. In a flat node modules layout, transitive dependencies are often physically accessible to your code even without declaration, enabling phantom dependencies.

tsbuildinfo: A JSON file that TypeScript's compiler writes alongside compiled output when incremental or composite is enabled. It records the state of the last compilation so that on the next run, tsc can skip re checking files whose inputs haven't changed.

tsconfig: A tsconfig.json file that configures the TypeScript compiler for a project or package. In a monorepo, packages typically have their own tsconfig.json that extends a shared base tsconfig at the root.

tsc build mode: Running (or ) instead of plain tsc. Build mode understands project references, builds dependencies in the correct order, respects tsbuildinfo for incremental compilation, and can build the entire repo's type graph in one command.

Turborepo: An open source task orchestrator for JavaScript/TypeScript monorepos (maintained by Vercel). It caches task outputs based on content hashing, runs tasks in topological order with maximum parallelism, and supports remote caching. Configured via turbo.json.

turbo.json: The configuration file for Turborepo at the repo root. Declares the task pipeline, which tasks exist, what their dependsOn relationships are, which files are their inputs, and which directories are their outputs.

type tag: An Nx tag applied to a project that indicates what architectural role it plays (e.g., ). Combined with scope tags, type tags enable fine grained dependency rules (e.g., "utilities must not import from feature packages").

TypeScript project references: A TypeScript feature that declares explicit between tsconfig.json files across packages. Project references enable incremental, ordered type checking across a monorepo and allow the language server to navigate between packages using declaration maps.

undeclared dependency: See phantom dependency.

upstream: In the dependency graph, the packages that the current package depends on, its dependencies. Upstream packages must be built before the current package. A change upstream propagates downstream.

workspace: In the context of package managers, a single package within a monorepo that participates in the shared install. Each workspace has its own package.json and source code, but all workspaces share the root lockfile and node modules.

workspace: protocol: A package manager specifier (e.g., ) that explicitly declares a dependency on another package within the same monorepo rather than fetching it from a registry. Supported by pnpm and Yarn Berry; ensures local packages are always linked locally during development.

workspace: rewriting: The process by which a package manager (pnpm, Yarn Berry) replaces version specifiers with concrete version numbers when preparing a package for publication, so published packages have real semver ranges rather than workspace local references.

workspaces field: The key in the root package.json (used by npm and Yarn) that declares glob patterns for directories containing workspace packages (e.g., ). The package manager scans these globs and links all found packages into the shared install.

yarn workspaces: The workspace feature in Yarn (both Classic v1 and Berry v2+). Functions similarly to npm workspaces: a array in the root package.json instructs Yarn to link local packages together and produce a single lockfile. Yarn Berry (v2+) adds the protocol and pluggable linkers.

(upstream marker): The caret prefix used in dependsOn entries in Turborepo and Nx task configurations (e.g., ). It means "the build task of all of my upstream dependencies must complete before my own build task starts," rather than referring to another task in the same package.pnpm virtual store: The hidden directory inside node modules where pnpm stores the actual package contents in a content addressed layout. Symlinks in each package's node modules point into this store, giving each package access to exactly its declared dependencies and nothing else.
