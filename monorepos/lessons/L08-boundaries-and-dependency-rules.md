# L08: Package Boundaries and Enforced Dependency Rules

> **Boundaries are load-bearing walls**: Give each package a deliberate public surface and enforce who may depend on whom — or watch the graph rot into a hairball nobody can safely refactor.

**Tier:** Advanced  ·  **Lesson handle:** An enforced boundary rule (Nx tags/constraints or equivalent lint config) that fails CI on a forbidden import, plus a one-paragraph rationale for the layering it encodes.

---

## Intuition

Imagine you are renovating a house that was built by a succession of weekend warriors who each added rooms without ever consulting a blueprint. The first owner knocked a hole in the kitchen wall to reach the dining room faster. The second decided the bathroom wall was in the way and removed it. The third needed wiring for a new outlet and just ran cables through whatever cavity was handy. By the time you arrive, every wall has been opened, patched, re-opened, and re-patched. You want to move the kitchen. You pull one stud and three rooms shift because nobody documented which walls were load-bearing and which were just partition walls. The work grinds to a halt. You need a structural engineer, not a contractor.

Software packages in a monorepo are exactly those walls. When nobody enforces which walls are structural and which are decorative, every developer takes the path of least resistance: they reach straight through to whatever internal file gives them what they need right now. They import `../../checkout/src/internal/pricing-utils.ts` directly because it is three keystrokes faster than asking the checkout team to expose a proper API. Nobody objects, because the code works and CI stays green. But over weeks and months, this pattern compounds. Soon `pricing-utils.ts` is imported by seven packages across three different product areas. The checkout team cannot change its signature without touching all seven callers. The checkout team cannot move the file without breaking all seven callers. The checkout team cannot even be confident which callers exist without running a global grep. The graph has become a hairball: structurally undocumented, impossible to refactor safely, and expensive to reason about.

Boundary architecture is the discipline of deciding, explicitly and up-front, which surfaces are public and which are private, and then *enforcing* those decisions automatically so that no individual developer's shortcut can silently undermine them. A boundary rule that lives only in a README is not a boundary rule — it is a suggestion, and suggestions erode. A boundary rule that breaks CI is a structural constraint. It costs one engineer an hour to set up. It saves every engineer on every team from months of accidental coupling.

---

## What's Actually Happening

### The Failure Mode Without Rules

Without enforced boundaries, the dependency graph drifts in a predictable direction. It drifts toward maximum coupling.

Here is why. Every developer optimizes locally. Faced with a task, they look for existing code that solves their immediate problem. When they find a function in another package — even deep inside that package's `src/internal/` folder — importing it is trivially easy. There is no friction. The editor autocompletes the path. The tests pass. The PR merges. Nobody was harmed today.

The harm is deferred and distributed. Each of those "harmless" shortcuts adds one edge to the dependency graph. After a hundred such shortcuts, the graph has dozens of unexpected edges. No single engineer owns the full picture. The package that was supposed to be a stable utility library now depends — transitively — on an application-level config that only makes sense in one runtime context. The feature package that was supposed to be reusable across two products now imports from a sibling feature package, creating a soft coupling that nobody explicitly chose but everyone must now navigate.

The technical term for the end state is a *dependency hairball*: a graph so densely connected that the affected set of almost any change is "everything." This is the death of incremental builds. It also makes architectural decomposition — extracting a package into a separate service, splitting one product team into two, onboarding a new engineer onto a single domain — wildly expensive.

### Public Surfaces: The `exports` Field and the Barrel File Convention

The first line of defense is simply deciding what a package publishes. A package should declare one entry point — or a deliberate, small number of them — and consumers should depend only on that surface.

In modern Node.js ecosystems, the `exports` field in `package.json` is the formal mechanism. When a package declares `"exports": { ".": "./src/index.ts" }`, any import that attempts to reach `some-package/src/internal/pricing-utils` will fail at module resolution time if you configure your package manager and TypeScript correctly. The `exports` field is an access control list built into the package contract itself.

Inside the package, the common pattern is a barrel file: a root `index.ts` that re-exports only what the package intends to be public. Everything else — the implementation files, internal helpers, framework-specific adapters — lives under `src/internal/` or `src/lib/` and is simply never re-exported. The public surface is explicit by construction: if it is not in `index.ts`, it is not part of the API.

This matters for several reasons that go beyond aesthetics. A small, explicit public surface is:

- **Easier to stabilize.** You can commit to backward compatibility for the dozen things you export, while freely refactoring the two dozen things you do not.
- **Easier to document.** The barrel file is a living table of contents for what the package offers.
- **Easier to audit.** When a dependency graph analysis tool lists the edges from package A to package B, it is listing edges to the *public surface* of B — not to some arbitrary internal file that B's author never intended to be an API.
- **Easier to version.** When you reach rung 9 and start thinking about Changesets and semver, the only changes that trigger a version bump are changes to the public surface. If your surface is vague, every internal refactor becomes a potential breaking change.

Deep imports — `import { x } from '@my-org/checkout/src/internal/pricing-utils'` — are the anti-pattern that bypasses all of this. They are the equivalent of drilling directly through a load-bearing wall instead of using the door.

### Encoding Who May Depend on Whom

Even with well-designed public surfaces, you still have the question of *topology*: which packages are allowed to import which other packages at all, regardless of what they import. This is where dependency constraint rules come in.

The insight is architectural: the dependency graph is not just a technical artifact, it is an architectural document. It encodes decisions about layering, domain ownership, and coupling. If you allow those edges to be created without any constraint, the document is written by accident rather than intention. If you enforce constraints, the document is written by design.

The simplest useful constraint is a layering rule:

- **Apps** may depend on anything below them: features, utility libraries, shared configuration.
- **Features** may depend on utility libraries and shared configuration, but not on other features (unless the two features have an explicitly documented composition relationship) and never on apps.
- **Utility libraries** are the most constrained: they may not depend on features, and they certainly may not depend on apps.

```mermaid
flowchart TD
  app["type:app"] --> feature["type:feature"]
  feature --> util["type:util"]
  util --> config["type:config"]
```

*Every arrow points downward — an edge running the other way is exactly what the constraint rules exist to block.*

This forms a directed layer: apps at the top, utils at the bottom, features in the middle. Dependencies always point downward, never sideways or upward. The rule "utils do not depend on apps" sounds obvious — but without enforcement, a utility author who needs a quick config value will reach upward and create the edge anyway. One upward edge makes the "utility" no longer a utility. Ten upward edges make the entire bottom layer of the graph useless for reuse.

Alongside type-based layering, domain-based layering matters too. A `checkout` scoped package probably should not import from a `cms` scoped package. A `payments` feature should not reach into `user-profile` internals. Scope boundaries map to team boundaries, and preserving them is what allows teams to own their packages with confidence.

### The Nx Mechanism: Tags and Module Boundary Rules

Nx provides first-class support for this pattern via two complementary constructs: **tags** and **module boundary rules**.

Tags are arbitrary labels you attach to packages in their project configuration. A tag says nothing on its own — it is metadata. The convention is to use namespaced tags with a colon separator:

- `type:app` — the package is an application
- `type:feature` — the package is a feature library
- `type:util` — the package is a utility library
- `type:ui` — the package is a shared UI component library
- `scope:checkout` — the package belongs to the checkout domain
- `scope:payments` — the package belongs to the payments domain
- `scope:shared` — the package is cross-domain shared infrastructure

A single package can and usually does carry both a type tag and a scope tag: `["type:feature", "scope:checkout"]`. These two dimensions — type and scope — give you the building blocks for a rich constraint language.

Module boundary rules live in your ESLint configuration, in the `@nx/eslint-plugin` under the rule `@nx/enforce-module-boundaries`. The rule reads the tags from each project's configuration and evaluates each import against your declared constraints. A constraint looks like this:

```json
{
  "sourceTag": "type:app",
  "onlyDependOn": ["type:feature", "type:util", "type:ui"]
}
```

This says: any package tagged `type:app` may only import from packages tagged `type:feature`, `type:util`, or `type:ui`. It may not import from another `type:app`. It may not import from something untagged. The rule runs as part of `nx lint`, which runs in CI. A developer who adds a forbidden import will see a lint error before the PR merges.

A fuller constraint set that encodes the layering described above might look like this:

```json
"rules": {
  "@nx/enforce-module-boundaries": [
    "error",
    {
      "enforceBuildableLibDependency": true,
      "allow": [],
      "depConstraints": [
        {
          "sourceTag": "type:app",
          "onlyDependOn": ["type:feature", "type:util", "type:ui", "type:config"]
        },
        {
          "sourceTag": "type:feature",
          "onlyDependOn": ["type:util", "type:ui", "type:config"]
        },
        {
          "sourceTag": "type:util",
          "onlyDependOn": ["type:config"]
        },
        {
          "sourceTag": "scope:checkout",
          "onlyDependOn": ["scope:checkout", "scope:shared"]
        },
        {
          "sourceTag": "scope:payments",
          "onlyDependOn": ["scope:payments", "scope:shared"]
        }
      ]
    }
  ]
}
```

Notice that type constraints and scope constraints compose. A `type:feature, scope:checkout` package must satisfy both the feature-type rule (only depend on utils and config) and the checkout-scope rule (only depend on other checkout or shared packages). The intersection is the actual constraint: checkout feature libraries may depend on checkout utility libraries and shared utility libraries, but not on payments utilities or other features.

The `enforceBuildableLibDependency` flag is a related concern: it prevents non-buildable libraries (dev-only helpers, test utilities) from being imported by buildable libraries that produce publishable artifacts. This keeps production dependency graphs clean.

### Tool-Agnostic Mechanisms

Nx's tags-and-constraints approach is elegant, but the underlying principle is tool-independent. If you are not using Nx, or if you are working in a polyglot repo where not everything runs through Nx, you have other options.

**ESLint `no-restricted-imports`** is the blunt-instrument version. It lets you declare specific import patterns that are forbidden:

```json
{
  "rules": {
    "no-restricted-imports": [
      "error",
      {
        "patterns": [
          {
            "group": ["@my-org/checkout/src/**"],
            "message": "Import from @my-org/checkout public API only, not internal paths."
          },
          {
            "group": ["@my-org/payments/**"],
            "message": "The payments domain is off-limits to checkout packages."
          }
        ]
      }
    ]
  }
}
```

This is less expressive than tag-based constraints — you have to enumerate specific patterns — but it works without any additional tooling and is understood by any ESLint setup. It is particularly useful for enforcing deep-import restrictions when the `exports` field alone is not enough (for example, when TypeScript path aliases or module resolution quirks allow bypassing `exports`).

**TypeScript `paths` in `tsconfig.json`** offer another layer. When you define path aliases — `"@my-org/checkout": ["packages/checkout/src/index.ts"]` — you force all imports through the barrel file. An import of `@my-org/checkout/src/internal/pricing-utils` fails TypeScript compilation because there is no path alias that resolves to that location. This is not a complete substitute for runtime module resolution via `exports`, but it catches violations at compile time, which is fast and hard to ignore.

The principle is the same regardless of which tools you use: make the correct path easy, make the incorrect path hard, and make the forbidden path fail. The more automated and unavoidable the failure signal, the more reliably the boundary holds.

### Why This Is Architecture, Not Convenience

There is a temptation to treat boundary enforcement as a matter of code style — a lint rule, like requiring semicolons or enforcing consistent import ordering. It is worth being precise about why that framing is wrong.

The dependency graph of a monorepo is an architectural document. It records which pieces of the system know about which other pieces. That knowledge is coupling, and coupling has consequences: it determines which changes are safe to make in isolation, which teams can work independently, which packages can be extracted or replaced, and how the affected set of any given change propagates through the system.

When this document is written by accident — when every developer creates edges wherever they are convenient — the graph reflects nothing except past laziness. It contains no information about intended structure. It cannot be used for reasoning, planning, or decomposition. It is noise.

When this document is written by intention and enforced by tooling, it becomes legible. You can look at the constraint configuration and immediately understand the intended architecture. You can look at the graph visualization and see whether actual dependencies conform to intended structure. You can add a new package and know exactly which other packages it is allowed to import. You can plan a refactor and know exactly which packages will be affected.

At small scale — ten packages, one team — this discipline is optional. The team holds the architecture in shared memory, informal code review catches violations, and the cost of coupling is low because everyone already knows everything. But monorepos do not stay small. They grow. Teams split. New engineers join. Memory fades. The moment the repo crosses the threshold where no single engineer can hold the whole graph in their head, informal discipline fails and enforced boundaries become essential. The cost of adding the enforcement at that point — retroactively, against an already-tangled graph — is orders of magnitude higher than adding it at the beginning. Boundary architecture is infrastructure. It pays its cost early and returns dividends over years.

### Designing the Public API of an Internal Package

Deciding what to put in the barrel file is itself a design act. Here are the considerations that should guide it.

**Stability.** The things you export are the things you commit to keeping stable (or changing with communication). Export the interface, not the implementation. Export the `CheckoutService` class and its method signatures. Do not export the `CheckoutRepository` class that `CheckoutService` delegates to — that is an internal implementation detail.

**Minimal surface area.** Every export is a dependency surface for some future consumer. A small surface is easier to maintain, easier to document, and easier to version. When in doubt, do not export it. You can always add exports; removing them is a breaking change.

**Intentional re-exports.** A barrel file that re-exports everything indiscriminately (`export * from './internal/everything'`) defeats the purpose. The barrel file should be a curated list of explicit named exports. If you find yourself writing `export *`, ask whether you are actually designing a public surface or just skipping the work.

**Separation of runtime exports and type exports.** Types (interfaces, enums, type aliases) are often safe to export liberally because they have no runtime footprint. Runtime code (classes, functions, constants) should be exported with more care because importing it creates a hard runtime dependency. Some packages export types from a separate entry point (`@my-org/checkout/types`) to allow consumers to use the type information without taking on the runtime dependency.

**Versioning signal.** When you are operating under a versioning discipline (rung 9), the public surface is the unit of versioning. A change that only affects internal files is a patch or a non-breaking change. A change that removes or renames a public export is a breaking change that triggers a major version bump. Keeping the surface small keeps the surface stable.

---

## The Workflow (Copy This)

**Goal:** Establish enforced boundary rules in your monorepo so that forbidden imports fail CI automatically.

**Step 1 — Audit the current graph.**
Run your build tool's dependency graph visualization (`nx graph` or the equivalent) and look at the current state of edges. Note packages that have unusually many inbound edges (they may have leaked internals) and packages that have unusually many outbound edges (they may be over-dependent).

**Step 2 — Design your tag taxonomy.**
Before touching any config, write down your intended layering on paper (or a whiteboard). Decide on your type dimension (app / feature / util / ui / config are a common set) and your scope dimension (one scope per product domain or team). Keep the taxonomy simple — five to eight tag values is enough for most monorepos up to a hundred packages.

**Step 3 — Tag every package.**
Add tags to each package's project configuration. In Nx, this is the `tags` array in `project.json`:

```json
{
  "name": "checkout-order-summary",
  "tags": ["type:feature", "scope:checkout"]
}
```

Do this for every package before writing any constraints. Partial tagging is worse than no tagging because it makes the constraint evaluation unreliable.

**Step 4 — Write the constraint rules.**
Add the `@nx/enforce-module-boundaries` rule to your root ESLint config (or the equivalent for your tool). Start with the type-layer constraints, then add scope constraints. Keep the constraint set in a single file so it is easy to read as a whole.

**Step 5 — Run lint and triage violations.**
Run `nx lint --all` (or equivalent). Expect violations. Each violation is a hidden architectural debt that now has a name. Triage them:
- Some violations are real architectural problems that need refactoring (the import should not exist; move the code or remove the dependency).
- Some violations reveal that your taxonomy is wrong (the package is tagged as `type:util` but it depends on an app; retag it or rethink the constraint).
- A small number may be legitimate sharing patterns that your constraints are too strict to allow; add explicit `allow` exceptions with a comment explaining why.

Do not blanket-disable the rule to make violations go away. Each disable is architectural debt deferred.

**Step 6 — Harden the public surface.**
For each package that is imported by packages outside its scope or type layer, audit its barrel file. Ensure it exports only what it intends to be public. Add an `exports` field to `package.json` pointing to the barrel. Remove or move any internal files that are being imported directly by consumers.

**Step 7 — Add a deliberate violation to verify CI catches it.**
In a test branch, add an import that your constraints forbid — for example, import from a `type:app` package inside a `type:util` package. Run `nx lint`. Confirm that the lint rule fires with a clear error message. Then remove the violation. This step verifies that your enforcement is actually enforced, not just configured.

**Step 8 — Document the layering.**
Write one paragraph — in a `ARCHITECTURE.md` at the root of the repo, or as a comment at the top of the ESLint config file — that explains the layering model. State what each type tag means, what each scope tag means, and what the constraint rules are trying to enforce architecturally. This is not optional ceremony; it is the explanation that allows new engineers to understand the rules rather than just obey them.

**Step 9 — Add lint to CI as a hard gate.**
Ensure that `nx affected --target=lint` runs on every PR and fails the build on lint errors. A boundary rule that runs only locally is a suggestion. A boundary rule that blocks merges is a constraint.

**Step 10 — Schedule periodic boundary reviews.**
Set a recurring reminder — quarterly works for most teams — to re-examine whether the tags and constraints still reflect the actual architecture. Packages get added, domains merge, teams reorganize. The constraint configuration should evolve with the architecture, not drift away from it.

---

## Produce the Artifact

Below is the full artifact this lesson produces: a constraint configuration in Nx's ESLint format, followed by the rationale paragraph that should accompany it in your repository's architecture documentation.

```json
// .eslintrc.json (root, or the package-level .eslintrc.json for packages that need it)
{
  "plugins": ["@nx"],
  "rules": {
    "@nx/enforce-module-boundaries": [
      "error",
      {
        "enforceBuildableLibDependency": true,
        "allow": [],
        "depConstraints": [
          {
            "sourceTag": "type:app",
            "onlyDependOn": ["type:feature", "type:util", "type:ui", "type:config"]
          },
          {
            "sourceTag": "type:feature",
            "onlyDependOn": ["type:util", "type:ui", "type:config"]
          },
          {
            "sourceTag": "type:util",
            "onlyDependOn": ["type:config"]
          },
          {
            "sourceTag": "type:ui",
            "onlyDependOn": ["type:util", "type:config"]
          },
          {
            "sourceTag": "scope:checkout",
            "onlyDependOn": ["scope:checkout", "scope:shared"]
          },
          {
            "sourceTag": "scope:payments",
            "onlyDependOn": ["scope:payments", "scope:shared"]
          },
          {
            "sourceTag": "scope:catalog",
            "onlyDependOn": ["scope:catalog", "scope:shared"]
          },
          {
            "sourceTag": "scope:shared",
            "onlyDependOn": ["scope:shared"]
          }
        ]
      }
    ]
  }
}
```

```markdown
// ARCHITECTURE.md — Dependency Layering Rationale

## Package Dependency Rules

This repository enforces a two-dimensional dependency constraint: by **type** (what kind
of package) and by **scope** (which product domain). Type rules enforce a strict downward
layering: apps may depend on features and utilities, features may depend only on utilities,
and utilities may depend only on config. No upward edges are permitted, and no sideways
feature-to-feature edges are permitted without explicit exception. Scope rules enforce domain
isolation: checkout packages may only depend on other checkout packages or shared
infrastructure; payments packages may only depend on other payments packages or shared
infrastructure; and so on. Together these rules ensure that the dependency graph remains a
directed, legible document of intended architecture rather than an accidental record of past
shortcuts. Violations are reported as ESLint errors and fail CI, so no individual developer's
convenience can silently accumulate coupling debt.
```

---

## Pitfalls

**Pitfall 1: Deep Imports Bypassing the Public Surface**

The tell: A package's barrel file has twelve exports, but a global search for its package name turns up imports like `@my-org/checkout/src/internal/pricing-utils` scattered across the codebase.

Fix: Enable the `exports` field in the package's `package.json` and set it to point only at the barrel file entry point. Add a `no-restricted-imports` ESLint rule that forbids the `/src/` subpath pattern for your internal packages. Audit existing deep imports and migrate callers to the public API, or add the missing exports to the barrel with an explicit decision about whether they should be public.

**Pitfall 2: Tags That Do Not Reflect Real Architecture**

The tell: You run `nx graph` after adding tags and constraints and find that you had to add a dozen `allow` exceptions to make the lint pass. The exceptions smell like they are working around the tags rather than encoding real decisions.

Fix: Step back and re-examine the taxonomy. Tags are only useful if they reflect actual architecture. If you tagged something `type:util` because it felt like a utility but it actually depends on application-level concerns, it is not a utility — retag it or refactor it until it deserves the tag. Constraints are only useful if they encode real layering. If you have more exceptions than rules, the layering model is wrong.

**Pitfall 3: Rules So Strict They Block Legitimate Sharing**

The tell: Two feature packages in different scopes need to share a small, domain-agnostic type definition. The constraints forbid the cross-scope import. A developer adds `// eslint-disable-next-line @nx/enforce-module-boundaries` and moves on.

Fix: Disable-comments are a symptom. When you find one, treat it as an architectural question: should the shared code live in a `scope:shared` package? Should the two scopes be merged? Is the type truly cross-domain (belongs in shared) or is it being shared for convenience when it should be duplicated? The answer is usually to create a `scope:shared` utility library and move the shared code there. That is the correct architectural resolution — not a lint disable.

**Pitfall 4: Enforcing in Lint but Not in CI**

The tell: The boundary rules are configured, developers see lint errors locally, but the CI pipeline does not run lint or treats lint failures as warnings rather than errors. Violations accumulate on main because developers merge with `--no-verify` or because CI never checked.

Fix: Make `nx affected --target=lint` a required CI step that blocks merge on failure. Lint-as-warning is not enforcement; it is a suggestion with extra steps. The entire value of encoded boundary rules is that they are automatically enforced. If enforcement is optional, they degrade to convention — and conventions erode.

**Pitfall 5: Circular Dependencies Sneaking Past Loose Rules**

The tell: Package A depends on package B which depends on package C which depends on package A. None of your constraints caught this because all three packages have the same type tag (`type:feature`) and the constraints you wrote only restrict cross-type imports, not cross-package cycles within the same type.

Fix: Enable cycle detection in your build tool (`@nx/enforce-module-boundaries` has a `banTransitiveDependencies` option; Nx's project graph also surfaces cycles explicitly). Make cycle detection a CI gate alongside boundary constraints. Note that cycles are almost always a design failure: the cycling packages are trying to be one package, or one of them has responsibilities that belong in a lower-level shared library.

**Pitfall 6: Never Revisiting Boundaries as the Repo Evolves**

The tell: The tags and constraints were written eighteen months ago. Since then, three new product domains were added as packages, all tagged `scope:shared` for convenience because nobody updated the taxonomy. The `scope:shared` package now contains half the business logic in the repo. The boundary rules are technically passing, but architecturally meaningless.

Fix: Treat the constraint configuration as a living architectural document. Schedule quarterly reviews. When a new domain is added, it gets a new scope tag — don't default to `scope:shared` out of laziness. When a team reorganizes, update the tags and constraints to reflect the new structure. The cost of maintenance is low; the cost of letting the taxonomy drift is that your boundary rules become theater.

---

## Terms Used

- **package boundary**: The explicit separation between one package's internals and what it makes available to other packages; enforced by the combination of a public entry point and dependency constraint rules.
- **public surface**: The deliberate set of exports a package makes available to consumers; defined by the barrel file and the `exports` field in `package.json`.
- **entry point**: The file that consumers import from when depending on a package; typically the barrel file (`index.ts`) declared in the `exports` or `main` field.
- **deep import**: An import that bypasses a package's declared entry point and reaches directly into an internal file path; the primary mechanism by which package boundaries are violated.
- **barrel file**: A root `index.ts` (or `index.js`) that re-exports only the symbols a package intends to be public; the implementation of the public surface.
- **exports field**: A `package.json` field that maps import specifiers to file paths; used to declare the entry points of a package and block access to unlisted paths.
- **Nx tags**: Arbitrary metadata labels attached to Nx project configurations (`project.json`); the vocabulary for expressing dependency constraints.
- **module boundary rule**: The `@nx/enforce-module-boundaries` ESLint rule; evaluates each import against declared tag-based constraints and reports violations as lint errors.
- **dependency constraint**: A rule in the module boundary configuration that specifies which source tags may depend on which target tags.
- **import restriction**: A broadly applicable pattern for blocking certain imports; implemented via `no-restricted-imports` ESLint rule as a tag-system alternative.
- **scope tag**: A tag that identifies which product domain or team owns a package (e.g., `scope:checkout`); used to enforce domain isolation.
- **type tag**: A tag that identifies the architectural role of a package (e.g., `type:feature`, `type:util`); used to enforce layering rules.
- **dependency graph**: The directed graph of packages in the monorepo where edges represent import relationships; an architectural document encoding coupling.
- **DAG (directed acyclic graph)**: A graph with directed edges and no cycles; the desired shape of a monorepo dependency graph.
- **cycle**: A dependency loop where package A depends on package B which depends (directly or transitively) on package A; a sign of architectural confusion and a blocker for topological-order task scheduling.
- **affected set**: The set of packages that must be re-tested or re-built after a given change, derived by traversing the dependency graph; kept small by enforced boundaries that prevent unnecessary coupling.
- **fan-out**: The downstream propagation of a change through the dependency graph; large fan-out means a change in one package forces rebuilds of many others.
- **topological order**: An ordering of packages in a DAG such that each package comes after all packages it depends on; the basis for correct parallel task execution.
- **no-restricted-imports**: An ESLint core rule that allows specifying import patterns to flag as errors; a tool-agnostic mechanism for enforcing import restrictions.
- **TypeScript project references**: A TypeScript feature (covered at rung 9) that makes type boundaries explicit and enables incremental type-checking across package boundaries.
- **path mapping / paths**: A TypeScript `tsconfig.json` option that maps module specifier aliases to file system paths; used to route imports through barrel files.

---

## Going deeper

**Read:**
- The Nx documentation on `enforce-module-boundaries` (the official docs cover the full constraint syntax including `notDependOn`, `banTransitiveDependencies`, and the `allow` list for exceptions).
- The Node.js documentation on the `exports` field in `package.json` for a precise understanding of how subpath exports and conditional exports work.
- The ESLint docs for `no-restricted-imports` for the tool-agnostic enforcement option.

**Practice:**
- Take an existing monorepo (or create a small one with three to five packages) and map its current dependency graph. Tag every package. Write the minimum constraint set that would block the most dangerous coupling patterns. Run lint. Triage the violations.
- Deliberately add a deep import — `import { x } from '@my-org/some-package/src/internal/something'` — and confirm that your tooling catches it. Then add a forbidden type-crossing import and confirm that the module boundary rule catches it. Both failure modes should fail; verify that both do.

**Bridge to Rung 9:**
Boundary rules tell you which packages may depend on which. TypeScript project references (rung 9) are how you make that boundary visible and enforced at the *type level*. When package A depends on package B via a project reference, TypeScript type-checks A against B's compiled declaration files (`.d.ts`), not against B's source. This means B's public types must also be well-defined and exported — you cannot type-check against an internal type that is not in the declaration output. The package boundaries you establish at rung 8 become the structural skeleton that TypeScript project references and Changesets versioning (rung 9) are built on top of. A poorly-bounded repo makes both tools harder to configure and less useful; a well-bounded repo makes both tools straightforward.
