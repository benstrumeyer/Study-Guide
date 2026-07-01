# L01: What a Monorepo Is and the Polyrepo Tradeoff

> **The decision is not about fashion, it's about coupling**: a monorepo is many packages versioned together in one repo — and whether that's right for you depends entirely on how often those packages change together.

**Tier:** Beginner  ·  **Lesson handle:** A one-page monorepo-vs-polyrepo comparison for a specific project, naming the concrete change-flow difference and a recommendation with reasoning.

---

## Intuition

Picture a street of houses. Each house is a separate codebase — its own front door, its own address, its own set of keys, its own electrician on speed dial. You own three houses on that street: one for your web app, one for your shared UI component library, and one for your design tokens. They are all yours, and they are all separate. Life is fine until the day you decide to rename a color token.

That rename touches the design-tokens house first. You make the change, cut a release, publish the new version. Then you walk down the street to the UI library house and update its dependency to the new token version. Tests pass. You cut another release, publish again. Then you walk down the street one more time to the web app house and update its dependency on the UI library. Three houses, three separate PRs, three separate publish steps, and every step is a door you have to unlock with a different key. If a reviewer catches a mistake at step two, you have to go back to step one and start the walk over again.

Now imagine a different setup: not a street, but one big house with many rooms. The design tokens live in the basement, the UI library is on the first floor, the web app is upstairs. When you rename that color token, you walk downstairs, make the change, walk upstairs, fix every callsite, and knock on your reviewer's door exactly once. One PR. One atomic commit. Either the whole thing merges or none of it does. The house is one structure, but the rooms are still rooms — you can still assign different teams to different floors, you can still deploy different parts independently.

That is the monorepo. The rooms are packages. The house is the repository. The street is the polyrepo. The renovation story — what happens when a shared thing changes — is the entire game.

---

## What's Actually Happening

### Defining the Monorepo

A monorepo is a single version-control repository that contains multiple packages — libraries, applications, tooling — that are developed and versioned together. "Versioned together" does not necessarily mean "released at the same version number" (that's a choice you make later). It means they live in the same git history, they share a single source of truth, and changes across package boundaries are visible in one place.

The canonical folder shape looks like this:

```
my-project/
├── package.json          ← root package.json, declares workspaces
├── pnpm-lock.yaml        ← single lockfile for the whole repo
├── turbo.json            ← task orchestration config (rung 5)
├── tsconfig.base.json    ← shared TypeScript config (rung 9)
├── packages/
│   ├── ui/               ← shared component library
│   │   └── package.json
│   ├── tokens/           ← design tokens
│   │   └── package.json
│   └── utils/            ← shared utilities
│       └── package.json
└── apps/
    ├── web/              ← Next.js frontend
    │   └── package.json
    └── api/              ← Node.js backend
        └── package.json
```

Each subdirectory under `packages/` and `apps/` is its own package with its own `package.json`, its own name, its own declared dependencies. They are first-class packages. The root `package.json` does not contain application logic — its job is to declare workspaces so the package manager knows these subdirectories exist and can wire them together.

This structure is not a rigid standard — you will see `libs/` instead of `packages/`, or a flat layout with everything at the root — but the shape above is the one you encounter most often and the one tooling like Turborepo and Nx assume by default.

### Defining the Polyrepo

A polyrepo (sometimes called "multirepo") is the default: each package lives in its own git repository. Each repo has its own CI pipeline, its own lockfile, its own release cadence. The packages are strangers to each other at the source level; they only know about each other through published npm versions.

The polyrepo is not a mistake. It is the correct default for many situations. The point is to understand what you are trading away and what you are getting.

### The Load-Bearing Contrast: Cross-Cutting Changes

The most revealing question to ask about any codebase organization is: what happens when a shared abstraction needs to change?

Say you maintain a monorepo with a `packages/api-client` that wraps your backend API. Every app in `apps/` imports from it. You add a new required parameter to a core function. Here is the change flow:

1. Edit `packages/api-client/src/index.ts`.
2. Fix every callsite across `apps/web`, `apps/mobile`, `apps/admin` in the same working tree.
3. Open one PR. CI runs. All three apps are tested against the new client in the same pipeline.
4. Reviewer sees the full picture. Merge.

Done. One atomic commit. Either all of it ships or none of it does.

Now imagine the same change across a polyrepo:

1. Open `api-client` repo. Make the change. Open PR #1. Get review. Merge. Publish version `2.0.0` to npm.
2. Open `web-app` repo. Bump `api-client` to `2.0.0`. Fix callsites. Open PR #2. Get review. Merge.
3. Open `mobile-app` repo. Same dance. PR #3. Merge.
4. Open `admin-app` repo. Same dance. PR #4. Merge.

Four PRs. Four review cycles. A window of time where `api-client@2.0.0` is published but not yet integrated everywhere — if anything deploys during that window, you have a version skew problem. If the reviewer on PR #2 spots a design flaw that requires a change in `api-client`, you are back to step one.

This is not a contrived scenario. It is Tuesday in most polyrepo setups. The friction compounds: the more packages share a dependency, the more expensive cross-cutting changes become.

The atomic commit is the monorepo's single most concrete advantage. Everything else follows from it.

### What Monorepos Buy You

**Atomic cross-package changes.** As described above — the whole change, or none of it. No publish-and-wire dance.

**Single source of truth.** One git history, one place to `git log`, one place to `git bisect`. When something breaks, you do not have to triangulate across five repos to find which commit introduced the regression.

**Shared tooling configuration.** Your ESLint config, your TypeScript base config, your Prettier setup, your test runner configuration — defined once at the root, inherited everywhere. In a polyrepo you copy-paste these files into every repo and then spend the next year keeping them in sync. In a monorepo you change them once.

**Trivial code sharing.** Adding a dependency on a local package is the same operation as adding any other dependency. There is no "publish to npm first" step for internal packages. The package manager wires local packages together directly via the workspace protocol (more on this in rung 2). The barrier to extracting shared code is low enough that people actually do it.

**One dependency graph to reason about.** You can see, in one place, which packages depend on which. You can answer questions like "if I change `packages/tokens`, what else might break?" without hunting across repos. This graph is the foundation for the smart incremental builds you will learn about in rungs 4 through 6.

**Easier large-scale refactoring.** Rename a function, update every callsite, open one PR. In a polyrepo, a rename across package boundaries is a multi-repo coordination problem.

### What Monorepos Cost You

Monorepos are not free. The costs are real and the tooling tax is the first one you will feel.

**You must add orchestration or CI rebuilds everything.** A naive CI pipeline that runs `npm test` at the root on every commit will run every test in every package for every change. A one-line fix to `packages/utils` should not trigger a full build of `apps/web`. But without task orchestration (Turborepo, Nx), that is exactly what happens. The tooling to run only what is affected — rungs 5 and 6 of this guide — is not optional, it is load-bearing.

**Without boundaries, the graph rots.** If any package can import from any other package without restriction, the dependency graph will become a tangle. `apps/web` will start importing from `apps/api`'s internals. `packages/ui` will start importing from `packages/tokens`'s private helpers. You end up with a big ball of mud that happens to live in one repo. Enforcing package boundaries — rung 8 of this guide — requires deliberate effort.

**Tooling tax is real.** Configuring workspaces, wiring up task orchestration, setting up TypeScript project references, managing a changeset workflow — all of this takes time to learn and time to set up. For a small project with two or three packages that rarely change together, the overhead might genuinely not be worth it.

**Slower git operations at scale.** A very large monorepo (tens of thousands of files, hundreds of packages) will make `git status`, `git clone`, and `git checkout` slower than they would be in a single-package repo. Most teams never reach the scale where this matters, but it is a real cost at the extreme end and it is why companies like Google and Meta have invested in custom source control systems. For the vast majority of teams, a standard git monorepo works fine.

**IDE performance.** Opening a large monorepo in an IDE can be slower than opening a small single-package repo. TypeScript language server performance in particular can degrade with many packages if project references are not configured correctly (rung 9 covers this).

### What Polyrepos Buy You

The polyrepo is not just a failure mode. It has genuine advantages that are worth naming honestly.

**Team independence.** When a package has its own repo, the team that owns it controls its own CI, its own merge cadence, its own dependency upgrade schedule. They do not wait on other teams to merge before they can release. For genuinely independent teams with genuinely independent products, this autonomy is valuable.

**Isolated blast radius.** A broken build in one repo does not block other repos. A botched migration in `team-a`'s repo does not halt `team-b`. The isolation is real.

**Independent release cadence.** A library that releases once a quarter does not need to be in the same repo as an app that deploys twenty times a day. Forcing them together imposes a coordination cost that is not justified if they rarely change together.

**Cleaner access control.** If you want to give external contractors access to one service but not others, repo-level access control is simple. In a monorepo, you need a more nuanced permissions model.

The cost of the polyrepo is the integration friction and version skew described above, plus duplicated tooling configuration, plus the coordination overhead when packages do need to change together. For loosely coupled packages that rarely touch the same abstractions, these costs are low. For tightly coupled packages that ship together, they are punishing.

### The Honest Framing: Coupling

The right question is not "monorepo or polyrepo?" The right question is: "how tightly coupled are these packages?"

Coupling, in this context, means: how often do changes to one package require changes to another? If the answer is "constantly — we rarely ship a feature in `apps/web` without touching `packages/api-client`", then those packages have high coupling and a monorepo will remove friction. If the answer is "almost never — `packages/legacy-reporting-tool` has been stable for two years and changes independently of everything else", then keeping it separate may be the right call.

You can even mix strategies. Many mature organizations keep their core product in a monorepo (tight coupling, frequent co-changes) and maintain truly separate products in separate repos (different teams, different release cadences, low coupling). The monorepo-vs-polyrepo decision is per-codebase-cluster, not per-organization.

Some heuristics that point toward a monorepo:

- Multiple packages that share types, utilities, or UI components and change them regularly
- Cross-package breaking changes that happen frequently
- A small to medium team where shared tooling overhead is a win
- A desire for a single place to enforce code style, security policies, or dependency versions
- Applications that are deployed as a unit or tested together

Some heuristics that point toward staying in separate repos:

- Packages with genuinely independent release schedules and no shared code
- Teams that need full autonomy over their own CI and deployment
- A public open-source library that should be independently consumable
- Services in completely different languages or tech stacks
- A genuinely huge scale where monorepo git performance becomes a concern

### Dispelling Myths

**Myth: monorepo means monolith.** A monolith is an architectural pattern — all code deployed as a single unit, no service boundaries. A monorepo is a repository layout. You can have a monorepo of twenty microservices, each deployed independently. You can have a monolith in a single-package repo. The two axes are orthogonal. The monorepo does not decide how you deploy; it decides how you develop and version.

**Myth: monorepos are only for Google-scale organizations.** Google, Meta, and Microsoft operate enormous monorepos, and their engineering blog posts about those repos are often the first thing people read. This creates the impression that monorepos require exotic tooling and massive infrastructure investment. In reality, the vast majority of teams that benefit from monorepos are small to medium product teams who just want atomic cross-package changes and shared tooling without the complexity of a custom build system. Turborepo and Nx make the core workflow accessible without requiring you to run a build farm.

**Myth: a monorepo means a shared deployment.** Packages in a monorepo can be deployed entirely independently. `apps/web` and `apps/api` can have separate Dockerfile, separate CI deploy steps, separate Kubernetes configs. They share source code organization and development workflow, not deployment infrastructure.

**Myth: switching to a monorepo is a free upgrade.** The tooling tax is real. If you migrate a polyrepo to a monorepo without adding task orchestration and boundary enforcement, you will end up with a slower CI and a codebase that is harder to reason about than what you started with. The monorepo's benefits require work to unlock.

**Myth: polyrepo means isolation.** The isolation of a polyrepo is real at the git and CI level, but version skew is its own kind of coupling — a hidden dependency that only surfaces at runtime. When `apps/web` is on `api-client@1.5.0` and `apps/admin` is on `api-client@2.0.0`, you have two versions of the same contract running in production. That is a form of tight coupling that is harder to see and harder to reason about than the explicit dependency graph in a monorepo.

---

## The Workflow (Copy This)

Use this workflow when evaluating whether a codebase — new or existing — should be organized as a monorepo or kept as separate repos.

**Step 1: List every package that is or will be in scope.**

Write down every library, application, service, or tooling package. Include internal shared utilities even if they are not yet extracted. You are building a complete inventory.

Example:
- `apps/web` — Next.js customer frontend
- `apps/admin` — React admin panel
- `apps/api` — Node.js REST API
- `packages/ui` — shared component library
- `packages/utils` — shared utility functions
- `packages/types` — shared TypeScript types

**Step 2: Draw the dependency edges.**

For each package, ask: which other packages on your list does it depend on? Draw an arrow from dependent to dependency. You do not need a precise tool — a whiteboard sketch or a bullet list is fine.

Example:
- `apps/web` → `packages/ui`, `packages/utils`, `packages/types`
- `apps/admin` → `packages/ui`, `packages/utils`, `packages/types`
- `apps/api` → `packages/utils`, `packages/types`
- `packages/ui` → `packages/tokens`, `packages/types`

**Step 3: Identify cross-cutting change patterns.**

Look at your recent feature history (or think through upcoming features). For each significant feature, ask: how many packages did (or will) this feature touch simultaneously? Features that touch one package are independent. Features that touch two or more packages are cross-cutting.

Example notes:
- "Added dark mode": touched `packages/tokens`, `packages/ui`, `apps/web`, `apps/admin` — 4 packages
- "Added user authentication": touched `apps/api`, `packages/types`, `apps/web` — 3 packages
- "Fixed a bug in utils": touched `packages/utils` only — 1 package

**Step 4: Price out the cross-cutting change cost each way.**

For each cross-cutting change you identified, estimate the polyrepo cost: how many PRs, how many publish steps, how many review cycles, how long does the window of version skew last? Then estimate the monorepo cost: one PR, one review cycle, immediate visibility.

For the dark mode example above: in a polyrepo, that is at minimum three PRs across three repos (tokens → publish, ui → update + publish, apps → update), plus coordination to ensure the apps do not deploy in a broken intermediate state. In a monorepo, it is one PR.

**Step 5: Assess team coupling.**

Are the teams that own these packages the same team, or genuinely different teams with different priorities and schedules? The more teams overlap in their work, the more a monorepo helps. The more teams work in complete isolation from each other, the more the polyrepo's independence pays off.

**Step 6: Make the call and write the recommendation.**

State your conclusion and the one or two strongest reasons for it. Avoid hedging excessively — a concrete recommendation is more useful than a list of tradeoffs with no conclusion. Then fill out the artifact template below.

---

## Produce the Artifact

Fill in this comparison table for your specific project. Be concrete — replace the example text with your actual packages, your actual change patterns, your actual team structure. The recommendation paragraph at the bottom should be one to three sentences: state the conclusion, state the primary reason, state the main risk to watch.

```markdown
# Monorepo vs Polyrepo Comparison: [Your Project Name]

## Packages in Scope

| Package | Type | Owner Team |
|---|---|---|
| [e.g. apps/web] | [app / lib / service / tooling] | [team name] |
| [e.g. packages/ui] | [app / lib / service / tooling] | [team name] |
| ... | | |

## Dependency Map (prose or sketch)

[Describe which packages depend on which. Two or three sentences is fine.]

## Cross-Cutting Change Sample

| Recent or Upcoming Feature | Packages Touched | Polyrepo Cost | Monorepo Cost |
|---|---|---|---|
| [e.g. "Add dark mode"] | [tokens, ui, web, admin] | [3 PRs, 2 publishes, ~2 days] | [1 PR, same day] |
| [e.g. "New API endpoint"] | [api, types, web] | [2 PRs, 1 publish] | [1 PR] |
| [e.g. "Fix utils bug"] | [utils] | [1 PR] | [1 PR] |

## Change Flow Comparison

| Dimension | Monorepo | Polyrepo |
|---|---|---|
| Cross-cutting change | One atomic PR | N PRs + publish-and-wire |
| Shared tooling config | Once at root, inherited | Copy-pasted, drifts |
| Release cadence | Coordinated (can still deploy independently) | Fully independent per repo |
| Blast radius of broken CI | Potentially broader | Isolated per repo |
| Onboarding | One clone, one install | Clone N repos, configure N environments |
| Code sharing | Low barrier (workspace: protocol) | Must publish to npm first |
| Access control | Requires nuanced permissions | Repo-level, coarse but simple |
| Version skew risk | Low (single lockfile, local deps) | Real — packages can diverge |

## Team & Coupling Assessment

[One paragraph. Are the teams that own these packages the same team or different teams?
How often do features cross package boundaries? Does any package have a genuinely
independent release cadence that would be hampered by coordination?]

## Recommendation

**[Monorepo / Polyrepo / Hybrid — be specific]** because [primary reason tied to your coupling
assessment]. The main risk to manage is [e.g. "CI becoming slow without task orchestration"
/ "version skew during cross-cutting migrations"]. Watch for [one early warning sign].
```

---

## Pitfalls

**Pitfall 1: Conflating Monorepo with Monolith**

The tell: you hear "we don't want a monolith" as the reason not to try a monorepo, or you hear "we're moving to a monorepo" as if it implies merging all services into one deployable unit.

Fix: repeat the distinction until it sticks. Monolith is an architectural decision about deployment boundaries. Monorepo is a source-control decision about where code lives. They are independent axes. A monorepo of ten independently deployed microservices is not a monolith. A single-package repo that contains a god-service is a monolith. Sketch the two axes on a whiteboard if the team keeps conflating them.

**Pitfall 2: Choosing by Fashion, Not Coupling**

The tell: the reason given for adopting a monorepo is "it's what everyone is doing" or "we saw a talk about it at a conference," not a specific coupling problem the team is experiencing. Or the reason given for avoiding a monorepo is "big companies use monorepos and we're not big enough," not a specific independence need.

Fix: always anchor the decision to a concrete change-flow scenario. Ask: "Tell me about the last time a change in a shared library required updates in multiple apps. How long did that take? How many PRs?" If the team struggles to name such a scenario because cross-package changes are rare, a monorepo may not pay for itself. If they immediately have three stories of painful cross-repo coordination, the case is already made.

**Pitfall 3: Assuming a Monorepo Is Free**

The tell: a team migrates all their repos into a single repo and then discovers that CI now takes three times as long (because everything runs on every commit), that `node_modules` is confusing (because hoisting behaves differently), and that no one knows which packages depend on which.

Fix: treat the monorepo setup as a project, not a migration. Task orchestration (rung 5), affected-only builds (rung 6), and boundary enforcement (rung 8) are not optional polish — they are what makes the monorepo viable at any scale beyond two or three packages. Budget time to set them up. The canonical tooling (Turborepo, Nx) is well-documented and the setup is not prohibitive, but it does not happen for free.

**Pitfall 4: Assuming Polyrepo Isolation Is Free**

The tell: a team cites "isolation" as the reason to stay in separate repos, but they have not accounted for the coordination overhead of cross-package changes, the drift in tooling configuration across repos, or the version skew between packages that all consume the same internal library at different versions.

Fix: measure the actual integration friction. Count the PRs. Count the times a bug was introduced because `apps/web` was consuming a library at a version that had a known issue that had been fixed in the latest version, which `apps/admin` was already on. The isolation of the polyrepo protects you from other people's broken builds; it does not protect you from your own versioning mistakes.

**Pitfall 5: Moving All Repos Into a Monorepo When Only Some Are Coupled**

The tell: an organization decides "we're a monorepo shop now" and migrates every repo they own into a single monorepo — including the legacy reporting tool nobody touches, the external-facing documentation site, and the experimental side project one engineer is exploring.

Fix: scope the monorepo to the packages that actually belong together. The decision criterion is coupling, not organizational tidiness. Packages that are genuinely independent — different teams, different tech stacks, different release cadences, no shared code — do not belong in the same monorepo just because they belong to the same company. Keep the tightly coupled cluster together; let the independent packages stay independent.

**Pitfall 6: Not Communicating the New Mental Model to the Team**

The tell: the repo is set up correctly, the tooling is configured, but developers continue to think of packages as independent units. They forget to update callsites when changing a shared interface. They open PRs that change a shared package without checking what else uses it. They try to `npm publish` internal packages as if they need to release them before using them.

Fix: write and share a short team guide — literally the artifact produced by this lesson — that explains the change flow, the package layout, and the new assumptions. The mental model shift from polyrepo to monorepo is not obvious. Developers who have spent years in a polyrepo will reach for polyrepo instincts. Explicit documentation of the new workflow, shared at the time of migration, closes the gap faster than hoping people will figure it out from the folder structure.

---

## Terms Used

**atomic commit**: A single git commit (and by extension, a single PR) that contains all the changes required for a complete, consistent update — including changes across multiple packages. Nothing is left in a broken intermediate state.

**blast radius**: The scope of damage when something goes wrong — a broken build, a bad deploy, a botched migration. In a polyrepo, the blast radius of a broken CI pipeline is limited to one repo. In a monorepo, it can be broader if not managed with per-package task configuration.

**coupling**: The degree to which changes in one package require corresponding changes in another. High coupling means packages frequently change together. Low coupling means they rarely need to.

**dependency graph**: The directed graph of which packages depend on which. Each package is a node; each dependency relationship is an edge pointing from the dependent to the dependency. In a monorepo, this graph is visible in one place.

**lockfile**: A file generated by the package manager (e.g., `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`) that records the exact resolved versions of all dependencies. A monorepo has one lockfile at the root, shared across all packages, ensuring every package in the repo uses consistent dependency versions.

**monorepo**: A single version-control repository containing multiple packages — libraries, applications, tooling — that are developed and versioned together. Distinguished from a monolith by being a repository layout choice, not an architectural choice about deployment.

**monolith**: An architectural pattern in which all application code is deployed as a single unit. Orthogonal to monorepo — a monolith can live in a single-package repo or in a monorepo; a monorepo can contain many independently deployed services.

**package**: A discrete unit of code with its own `package.json`, its own name, and its own declared dependencies. The fundamental building block of a monorepo.

**polyrepo**: An organization strategy in which each package or service has its own independent git repository, its own CI pipeline, its own release cadence, and its own lockfile.

**release cadence**: How frequently a package is versioned and published. A package that releases daily has a fast release cadence; a package that releases once a quarter has a slow one. Packages with incompatible release cadences are one signal that a polyrepo may be appropriate.

**root package.json**: The `package.json` at the root of a monorepo. Its primary job is to declare the workspaces field so the package manager knows which subdirectories contain packages. It typically does not contain application logic.

**single root lockfile**: The one lockfile that lives at the root of a monorepo and covers all packages in all workspaces. This is one of the concrete benefits of a monorepo — dependency resolution is consistent across the entire project.

**source of truth**: The canonical location where a piece of information is stored and authoritative. In a monorepo, the git history is the single source of truth for the entire project's evolution. In a polyrepo, source of truth is distributed across multiple repos.

**tooling tax**: The overhead cost — in setup time, learning curve, and ongoing maintenance — of the tools required to make a monorepo work well. Includes task orchestration, workspace configuration, boundary enforcement, and TypeScript project references.

**version skew**: The condition where different consumers of a shared package are using different versions of it, and those versions have diverged in behavior. A common hazard in polyrepos where cross-package upgrades happen asynchronously.

**workspace**: In the context of package managers (npm, Yarn, pnpm), a workspace is a package directory declared in the root `package.json` that the package manager treats as a local, linkable package. Workspaces enable local package linking without publishing to a registry.

**workspace: protocol**: A dependency version specifier (e.g., `"@my-org/ui": "workspace:*"`) that tells pnpm (and Yarn) to resolve this dependency from the local workspace rather than from the npm registry. The concrete mechanism that enables local package linking in a monorepo. Covered in depth in rung 2.

---

## Going Deeper

**Read:**
- The Turborepo documentation's "Why Turborepo?" page gives a concrete overview of the monorepo value proposition from the perspective of its authors, grounded in real workflow problems.
- The Nx documentation's "Mental Models" section covers the dependency graph concept you will need in rung 4.
- The pnpm documentation on workspaces is short and precise — worth reading before rung 2.

**Practice:**
- Clone or create a repository with two or three related packages (even toy ones — a shared `utils` library and two apps that use it is enough). Put them in the canonical `packages/` + `apps/` shape. Install dependencies from the root. Observe the folder structure. You don't need Turborepo or Nx yet — just feel the shape.
- Find a recent feature in a codebase you work on that required changes in more than one package or service. Walk through how that change would have played out in a monorepo vs how it actually played out in your current setup. Fill out the artifact template for your real project.

**Bridge to Rung 2:**
This lesson used the term "versioned together" loosely. Rung 2 makes it precise. The mechanism that enables a monorepo to wire local packages together without publishing to npm is the package manager's workspaces field — a declaration in the root `package.json` that tells the package manager about your packages' directories, and the `workspace:` protocol that lets one package declare a dependency on another local package. Without workspaces, you have a folder full of packages; with workspaces, you have a monorepo. Rung 2 walks through the setup step by step.
