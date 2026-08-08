# L04 — The Dependency Graph

> **Your monorepo already is a graph**: learning to read it unlocks build order, affected builds, and package boundaries.

**Tier:** Novice  ·  **Lesson handle:** A rendered or printed dependency graph of a multi-package repo, annotated with one package's upstream dependencies, downstream dependents, and a hand-written topological build order.

---

## Intuition

Picture a Thanksgiving dinner where every dish has its own prep requirements. The turkey needs the brine, and the brine needs the spice mix. The gravy needs the turkey drippings, which means the gravy can't even start until the turkey is out of the oven. The cranberry sauce, on the other hand, needs nothing from the other dishes — it can be made any time. If you could draw arrows from "needs" to "is needed by," you'd have a chart of what must finish before what can begin.

That chart — the flowchart of who-needs-whom — is exactly the dependency graph inside your monorepo, and your packages are the dishes.

Every package in your repo is a node on that chart. Every time a package lists a sibling package in its `dependencies` or `devDependencies`, it draws an arrow. That arrow says: "I cannot be built, type-checked, or tested until the thing I'm pointing at is ready." The entire collection of nodes and arrows is your dependency graph, and it was there the moment you wrote the first `workspace:*` entry — you just hadn't looked at it yet.

Why does this matter so much? Because every powerful capability that comes in lessons 5 through 8 — running tasks in the right order, building only what changed, enforcing package boundaries — is a graph operation. A task orchestrator like Turborepo or Nx doesn't know your codebase; it knows your graph. When it figures out the build order for you, it is doing a topological sort of your graph. When it computes what packages are affected by your change, it is walking the graph upstream. When it blocks a forbidden import, it is checking whether an edge exists that the rules disallow. The graph is the keystone. Everything else rests on it.

---

## What's Actually Happening

### Packages Are Nodes, Dependencies Are Directed Edges

A node in your dependency graph is any package your workspace knows about — every entry in `packages` in your `pnpm-workspace.yaml`, every glob match that resolves to a folder with a `package.json`. Size doesn't matter. A tiny `@acme/config` package with three lines of shared TypeScript config is just as much a node as a 40,000-line `@acme/web` application.

An edge is a declared dependency between two of those packages. If `@acme/web`'s `package.json` lists `"@acme/ui": "workspace:*"` in its `dependencies`, there is a directed edge pointing from `@acme/web` toward `@acme/ui`. The direction matters: it says "web depends on ui," not the other way around. If you drew the edge as an arrow, the arrowhead would point at `@acme/ui`, meaning "ui must be ready first."

Only edges that go between workspace packages appear in your dependency graph from the tooling's perspective. When `@acme/ui` lists `react` as an external npm dependency, that external package does not become a node in the workspace graph — it is a resolved external artifact, not a workspace package you can build or version. External dependencies still matter (they affect cache keys at rung 7), but they are not graph nodes the orchestrator tracks for build ordering.

The graph only counts declared edges. If `@acme/web` imports from `@acme/utils` somewhere in source code but never listed `@acme/utils` in its `package.json`, no edge exists in the graph. The package manager and the task orchestrator are blind to that import. This is the phantom dependency problem from rung 3 coming back in a different costume: on a flat hoisted `node_modules` layout the import might accidentally resolve, but the graph has no edge, so the orchestrator will not guarantee that `@acme/utils` is built first. Correctness requires that the graph and the actual import structure match.

### DAGs: Why Cycles Are Fatal

The abbreviation DAG stands for Directed Acyclic Graph. Every valid dependency graph is one. Let's unpack that.

*Directed* — arrows have a direction. "Web needs ui" is different from "ui needs web."

*Acyclic* — there are no cycles. A cycle is a chain of edges that loops back on itself: A depends on B, B depends on C, C depends on A. Written out: A → B → C → A.

*Graph* — a set of nodes and edges. Standard enough.

The "acyclic" part is not just a nice property to have; it is a strict requirement for the graph to be buildable at all. Think about what a cycle means in practice. To build package A, you first need package B built. To build package B, you first need package C built. To build package C, you first need package A built. You have arrived at a logical deadlock: nothing can go first. There is no valid build order because every candidate for "build first" has an unsatisfied prerequisite pointing back at itself.

This is why every package manager, every task orchestrator, and TypeScript itself (via project references) will either detect and refuse cycles or silently produce incorrect results in their presence. Nx will error and tell you the cycle path. Turborepo will error. The TypeScript compiler with project references will complain that a composite project has a reference to a project that is not itself composite or creates a cycle. Cycles are not a performance problem or a style concern — they are a logical impossibility that the entire build system depends on you not having.

#### What a Cycle Usually Signals

Cycles almost never appear because someone was deliberately trying to create one. They appear because two packages grew entangled over time. A typical story: `@acme/auth` and `@acme/user` both needed a helper, so a developer added the helper to whichever package they happened to be working in at the time. Then the other package imported it across the workspace boundary. Now auth depends on user and user depends on auth, and neither can be built first.

The right fix is always the same: extract the shared piece into a third package. If `@acme/auth` and `@acme/user` both need a `TokenHelper`, there is almost certainly an `@acme/shared-auth-utils` (or some better name) waiting to exist. Both packages declare a dependency on the new package, and the cycle is gone. The new package depends on neither of the original two.

Cycles usually signal tangled responsibility — the code structure has not kept pace with how the concepts in the code actually relate to each other. Fixing the cycle is often also a design improvement.

### Upstream vs Downstream

Once you have a graph without cycles, every package exists in a relationship to every other package it is connected to. The two most important relationships are upstream and downstream.

**Upstream dependencies** (sometimes called ancestors or predecessors) are the packages that your package depends on — the packages that must be built before yours can be. If `@acme/web` depends on `@acme/ui`, then `@acme/ui` is upstream of `@acme/web`. If `@acme/ui` itself depends on `@acme/tokens`, then `@acme/tokens` is also upstream of `@acme/web` — just one hop further. This chain of all upstream packages, including indirect ones, constitutes the transitive dependencies of your package.

**Downstream dependents** are the packages that depend on yours — the packages that will be affected if you change yours. If `@acme/ui` is changed, then `@acme/web` and any other package that lists `@acme/ui` as a dependency is a downstream dependent. If `@acme/web` is a dependency of `@acme/e2e-tests`, then `@acme/e2e-tests` is downstream of both `@acme/ui` and `@acme/web`.

The words "upstream" and "downstream" borrow from the mental model of a river. If you pour dye into the river upstream, it flows downstream and colors everything after it. If you change a package, that change flows downstream and potentially affects every dependent. If a downstream package breaks, the cause might be something that happened upstream.

This upstream/downstream framing is the foundation of the affected-set computation you will learn in rung 6. When you change `@acme/tokens`, you do not need to re-build or re-test `@acme/auth` if `@acme/auth` has no path to `@acme/tokens` in the graph. But you absolutely do need to re-build `@acme/ui` (which depends on `@acme/tokens`) and `@acme/web` (which depends on `@acme/ui`). The orchestrator walks downstream from every changed package, collecting everything that transitively depends on anything you touched, and that is your affected set.

### The Fan-Out Insight

Not all nodes are equal. Some packages are wide, high in the graph with many packages downstream of them. Some packages are narrow leaves — they depend on others but nothing depends on them.

The cost of changing a package is roughly proportional to the size of its downstream set. A foundational `@acme/design-tokens` package that every UI component, every app, and every test harness depends on has enormous fan-out. If you touch it, almost everything must rebuild. A leaf package like `@acme/admin-e2e-tests` may depend on half the repo but nothing depends on it — changing it only triggers a rebuild of itself.

This asymmetry has real implications for how you work:

- **Heavily-depended-on packages deserve more stability.** Treat them like a public API. Small changes ripple out expensively.
- **Leaves are cheap to change.** Iterate freely; the blast radius is small.
- **Recognizing fan-out helps you prioritize refactoring.** Moving shared code down into a foundational package is only cheap if you do it early; later it means invalidating an ever-larger set of dependents in CI.

You will not fully use this insight until rung 6 (affected builds) and rung 8 (boundary rules), but even at this rung you can start making better decisions just by glancing at the graph and asking "how many things depend on this?"

### Topological Order: The Only Correct Build Order

A topological order is any ordering of the nodes in a DAG such that for every directed edge from node A to node B, A appears after B in the ordering. In plain English: every package appears after all the packages it depends on. Its prerequisites are always earlier in the list.

If you have:
- `@acme/tokens` (depends on nothing)
- `@acme/ui` (depends on `@acme/tokens`)
- `@acme/web` (depends on `@acme/ui` and `@acme/tokens`)
- `@acme/e2e` (depends on `@acme/web`)

Then one valid topological order is:

1. `@acme/tokens`
2. `@acme/ui`
3. `@acme/web`
4. `@acme/e2e`

```mermaid
flowchart TD
  tokens["@acme/tokens"] --> ui["@acme/ui"]
  tokens --> web["@acme/web"]
  ui --> web
  web --> e2e["@acme/e2e"]
```

*tokens is the only root — everything else has at least one upstream edge; e2e is the only leaf.*

Another valid order is the same thing, because in this particular graph there is only one possible ordering. In a graph where two packages share the same dependencies but do not depend on each other — say `@acme/ui` and `@acme/api` both depend on `@acme/tokens` but not on each other — any ordering that puts `@acme/tokens` first is valid. `@acme/ui` and `@acme/api` can appear in either order relative to each other, which means they can also build in parallel.

This is the reason why a task orchestrator can parallelize work safely: packages whose edges in the graph do not constrain each other relative to a given set of tasks can run at the same time. Two packages that are not connected in any way can always run in parallel. Two packages where one depends on the other must run sequentially, in topological order.

Alphabetical order is not topological order. This sounds obvious when stated directly, but many developers have the intuition that "packages run in the order I listed them" or "packages run alphabetically." Neither is true in any correct build system. If alphabetical happened to produce a valid topological order for your specific graph, that is a coincidence, and it will stop being a coincidence the moment your graph changes.

### Reading the Graph with Real Tools

You should not have to reconstruct the graph mentally by reading every `package.json`. Every major monorepo tool provides a way to visualize or query the graph.

**`nx graph`** — If your repo uses Nx, this command opens a browser-based interactive visualization of the full project graph. You can click a node to highlight its immediate and transitive dependencies and dependents. You can filter to a subgraph. This is the most immediately readable format for a graph with more than about five packages.

**`turbo` with `--graph`** — Turborepo has a `--graph` flag that, when combined with a task command, outputs a graph in Graphviz DOT format representing the task execution graph (which packages run which tasks, in which order). The output can be piped to a Graphviz renderer to produce an image. This is task-graph specific, not a pure dependency graph, but for most purposes it shows you the same structure.

**`pnpm list --recursive`** — Shows you all packages in the workspace and their dependencies, including resolved workspace packages. This is a text-based listing, not a visual graph, but it is accurate and does not require any build tooling beyond pnpm itself. Useful as a quick audit when the visual tools are not set up.

**`pnpm why <package> --recursive`** — Shows why a particular package is installed, walking back through the chain of dependents. This is more useful for external npm packages than for workspace packages, but it can help you trace unexpected dependencies.

**TypeScript's own graph** — If you use TypeScript project references (rung 9 topic), running `tsc --build --verbose` will print the build order it has determined from the `references` array in each `tsconfig.json`. This is the TypeScript compiler's interpretation of your dependency graph. If it disagrees with your workspace graph, something is declared incorrectly.

A note on honesty: the graph these tools show is derived from declared dependencies in `package.json` files. They do not read your source code to find actual imports. If your declarations drift from reality — common when packages grow organically — the tool's graph drifts from reality too. The graph is only as accurate as your `package.json` files.

### Why This Is the Keystone

The dependency graph is not one of many things the orchestrator looks at. It is the singular structure the orchestrator is built on top of.

- **Build ordering** is a topological sort of the graph.
- **Affected-set computation** (rung 6) is a reachability walk downstream from changed packages.
- **Task parallelism** is the identification of graph nodes that have no ordering constraint between them.
- **Package boundary enforcement** (rung 8) is a rule about which edges are permitted to exist.
- **Cache key construction** (rung 7) uses the graph to determine which upstream artifacts to include in the key.

Every one of these is a graph operation. Understanding the graph — being able to look at your packages and mentally trace the edges — is what makes the rest of the tooling comprehensible rather than magical. When something goes wrong (tasks running in the wrong order, unexpected cache misses, unexpectedly wide affected sets), the diagnosis almost always starts here: "what does the graph actually say?"

### devDependencies and the Graph

A nuance worth surfacing early: `devDependencies` between workspace packages still create edges in the dependency graph, but they create edges with different semantics in some tools.

When `@acme/web` lists `@acme/eslint-config` in `devDependencies`, there is still a real dependency: the linting step of `@acme/web` requires `@acme/eslint-config` to be present. Task orchestrators typically treat this as a real build-ordering edge when the relevant task runs. Some tools give you the ability to distinguish "this is only needed for lint" from "this is needed for build," and you can configure tasks to only depend on certain subgraphs. But ignoring devDependency edges entirely when reading the graph will give you an incomplete picture of your actual constraints.

---

## The Workflow (Copy This)

This workflow assumes a multi-package repo already set up with pnpm workspaces, and either Nx or Turborepo available. Adapt the tool commands to your setup.

**Step 1: Generate the graph**

If you are using Nx:
```bash
npx nx graph
```
This opens a browser window. Spend a moment letting your eyes adjust. Each node is a package. Each arrow is a dependency edge, pointing from dependent to dependency (the thing it needs).

If you are using Turborepo:
```bash
npx turbo build --graph 2>/dev/null
```
This prints DOT format to stdout. If you have Graphviz installed (`dot`), you can pipe it:
```bash
npx turbo build --graph 2>/dev/null | dot -Tsvg -o graph.svg
```
Then open `graph.svg` in a browser.

If you have neither orchestrator yet, use pnpm's built-in:
```bash
pnpm list --recursive --depth 1
```
This gives you a text tree showing each workspace package and its direct workspace-package dependencies. Less visual, equally accurate.

**Step 2: Pick a package to study**

Choose a package that sits somewhere in the middle of the graph — not a pure leaf and not the root application. A shared utilities package or a component library is ideal. Write down its name.

**Step 3: Trace its upstream dependencies**

Starting from your chosen package, follow every outgoing edge. Each package you reach is a direct dependency. Then follow the edges from each of those packages. Keep going until you hit packages with no outgoing edges to other workspace packages. Write down the full list of upstream workspace packages you encountered, direct and transitive.

In the Nx graph UI: click your package, then enable "Focus" mode. The graph will collapse to show your package and everything it depends on (upstream) and everything that depends on it (downstream).

**Step 4: Trace its downstream dependents**

Now reverse direction. Starting from your chosen package, follow every incoming edge — packages that list your package as a dependency. Then follow the incoming edges from each of those. Continue until you hit packages with no incoming workspace edges (typically app packages or end-to-end test packages). Write down the full downstream list.

**Step 5: Check for cycles**

If during your trace you encounter your starting package again, you have found a cycle. Note the path. In a healthy repo this should not happen; if it does, treat it as a high-priority fix before continuing.

**Step 6: Write out a valid topological order by hand**

Take all the packages you found in steps 3 and 4, plus your chosen package. Write them in an order that satisfies: every package appears after every package it depends on. Start with packages that have no upstream workspace dependencies. Work your way down to leaves.

This is a manual topological sort. For a small set of packages (5–10), it is doable in a minute or two. The goal is not to produce an exhaustive repo-wide sort; it is to practice the mental model.

**Step 7: Confirm against the tool**

Run a task that touches all the packages you listed — for example, `build` or `typecheck` — while watching the orchestrator's output:

```bash
# Turborepo
npx turbo typecheck --concurrency 1

# Nx
npx nx run-many --target=typecheck --all --parallel=1
```

Setting concurrency to 1 forces the orchestrator to run packages sequentially, which makes the actual order visible in the output. Compare that order to your hand-written topological sort. They should agree (up to valid alternative orderings for independent packages). If they disagree, trace the discrepancy — either you missed a dependency edge or you found one that is declared but unexpected.

**Step 8: Annotate your graph image**

On the graph image or a printed copy of the text listing, use two colors or two symbols to annotate your chosen package:
- Mark every upstream dependency (direct and transitive) with one marker.
- Mark every downstream dependent (direct and transitive) with another.
- Write your topological order as a numbered list beside the image.

This is your lesson artifact.

---

## Produce the Artifact

The artifact is an annotated graph. Here is a template for the written annotation you attach to the graph image (or write standalone if a visual graph is not available):

```
DEPENDENCY GRAPH ANNOTATION
============================

Repo: <your repo name>
Date: <date>
Tool used: <nx graph / turbo --graph / pnpm list>

Chosen package: @<scope>/<package>

UPSTREAM DEPENDENCIES (must build before chosen package)
---------------------------------------------------------
Direct:
  - @<scope>/<dep-a>      (required for: <build/types/lint>)
  - @<scope>/<dep-b>      (required for: <build/types/lint>)

Transitive (via <dep-a>):
  - @<scope>/<dep-c>
  - @<scope>/<dep-d>

(No upstream workspace packages with no further deps: these are graph roots.)

DOWNSTREAM DEPENDENTS (will be affected if chosen package changes)
------------------------------------------------------------------
Direct:
  - @<scope>/<consumer-a>
  - @<scope>/<consumer-b>

Transitive (via <consumer-a>):
  - @<scope>/<consumer-c>

(Packages with no further dependents: these are graph leaves.)

FAN-OUT NOTE
------------
This package has <N> total downstream dependents.
Assessment: <high / medium / low> blast radius.
Implication: <e.g., "changes here will trigger full rebuild of all UI consumers">

CYCLES FOUND
------------
None. / [If found: path of cycle + extraction plan]

TOPOLOGICAL BUILD ORDER (hand-written)
----------------------------------------
1. @<scope>/<dep-d>         (root — no workspace deps)
2. @<scope>/<dep-c>         (root — no workspace deps)
3. @<scope>/<dep-b>         (depends on: dep-d)
4. @<scope>/<dep-a>         (depends on: dep-c)
5. @<scope>/<package>       (depends on: dep-a, dep-b)
6. @<scope>/<consumer-a>    (depends on: package)
7. @<scope>/<consumer-b>    (depends on: package)
8. @<scope>/<consumer-c>    (depends on: consumer-a)

TOOL CONFIRMATION
-----------------
Command run: npx turbo typecheck --concurrency 1
Actual order matched: YES / NO
Discrepancy (if any): <describe>
```

---

## Pitfalls

**Pitfall 1: Accidental cycles from convenience imports**

*The tell:* A developer needed a utility from package B while working in package A. Rather than creating a new shared package or checking whether the utility already existed somewhere appropriate, they added package A as a dependency of B (because that is where the developer was already working), then imported in the other direction. The cycle is not noticed immediately because the hoisted `node_modules` structure happens to resolve the import anyway, and no one runs the orchestrator's cycle check.

*Fix:* Add cycle detection to CI early — both Nx and Turborepo will error on cycles before executing tasks. When you discover a cycle, identify the shared concept it represents and extract it into a new package. Do not try to resolve a cycle by removing the "less important" of the two edges without understanding what the code actually needs.

---

**Pitfall 2: Treating the graph as static when it drifts**

*The tell:* The team trusts the graph visualization from six months ago. Someone added a new package and a few dependencies but never re-ran `nx graph` or reviewed the new shape. An affected-build run misses a package because the graph the orchestrator sees matches the declarations, but the declarations drifted from reality (a `devDependency` was added but a direct `dependency` was not).

*Fix:* Make it a habit to re-examine the graph when you add or rename a package, or after a sprint where a lot of inter-package work happened. Treat `pnpm list --recursive` or `nx graph` as a first-class artifact that you review, not just a debugging tool. Consider adding a CI check that fails if a package imports from a workspace sibling it has not declared.

---

**Pitfall 3: Ignoring devDependency edges**

*The tell:* A shared ESLint config package is updated. The developer knows it is "just a devDependency" and assumes it will not affect build artifacts. They skip running the downstream tests of every package that devDepends on it. A lint rule that previously allowed a pattern now forbids it, and a dozen packages fail lint in CI after the release.

*Fix:* In your mental model of the graph, do not draw a sharp line between `dependencies` and `devDependencies`. Both create real constraints on which packages need attention when something changes. The distinction matters for what ships to production (external `devDependencies` do not), but in a monorepo context, intra-workspace `devDependencies` are real dependency edges that affect correctness of the downstream package's build and test steps.

---

**Pitfall 4: Confusing folder nesting with dependency direction**

*The tell:* The repo is laid out as `packages/ui/components/button`, and someone assumes that `button` depends on `ui` because it is nested inside the `ui` folder. In reality, `button` is its own workspace package that `ui` depends on — the dependency runs the opposite direction. Confusion about this leads to wrong mental models when tracing upstream and downstream.

*Fix:* Folder structure is organizational, not semantic. The dependency graph is defined entirely by `package.json` declarations, not by directory nesting. When in doubt, ignore the file tree and read the `dependencies` fields. Two packages in adjacent folders with no declared dependency have no edge. A deeply-nested package can depend on a top-level one. The file system does not tell you the graph; the declarations do.

---

**Pitfall 5: Assuming alphabetical equals build order**

*The tell:* Someone writes documentation or a script that lists packages in alphabetical order and calls it the "build order." A new developer follows it and encounters mysterious failures when a package that happens to come alphabetically before its dependency tries to build first.

*Fix:* Alphabetical order and topological order are different things and will only coincidentally align. Never document or script a manual build order unless you have explicitly verified it is a valid topological sort of the actual graph. The practical fix is: use an orchestrator and let it compute topological order. That is one of the primary things it is for.

---

**Pitfall 6: Conflating the dependency graph with the task graph**

*The tell:* A developer runs `nx run-many --target=build --all` and sees package A building before package B in the output, then concludes that A depends on B in the dependency graph. This is not necessarily true — the task graph is a graph of tasks (build:A, build:B) with their own edges, which derive from the dependency graph but are not the same thing. The task graph also incorporates the `dependsOn` configuration for each task, which might add ordering constraints beyond raw package dependencies.

*Fix:* Keep these two concepts separated. The dependency graph is about packages. The task graph (which you will learn in rung 5) is about task executions. The dependency graph is the input; the task graph is what the orchestrator computes from it combined with your pipeline configuration. You need to understand the dependency graph first so that rung 5 makes sense — the orchestrator is building a task graph on top of the same structure you learned here.

---

## Terms Used

**DAG (Directed Acyclic Graph):** A graph where edges have a direction and no path can loop back to a starting node. The shape that makes topological ordering possible and build order well-defined.

**node (graph):** A single entity in the graph. In a monorepo dependency graph, each workspace package is a node.

**edge (graph):** A directed connection between two nodes. In a monorepo, each declared workspace dependency creates a directed edge from the dependent package to the dependency.

**cycle:** A path in a directed graph that returns to its own starting node. In a dependency graph, a cycle means two or more packages each depend on one another, directly or transitively, making a valid build order impossible.

**topological order:** Any linear ordering of nodes in a DAG such that for every directed edge from node A to node B, A comes after B. The only class of ordering in which every package can be built after all its prerequisites.

**upstream:** In a dependency graph, the packages that a given package depends on — directly or transitively. They must be built before the package that depends on them.

**downstream:** The packages that depend on a given package — directly or transitively. A change to a package potentially affects all its downstream dependents.

**dependency:** A package that another package relies on. In the graph, the target of a directed edge.

**dependent:** A package that relies on another. In the graph, the source of a directed edge.

**transitive dependency:** A dependency of a dependency. If A depends on B and B depends on C, then C is a transitive dependency of A.

**fan-out:** The count of downstream dependents of a given package. High fan-out means a change to that package has a large blast radius.

**blast radius:** The set of packages that must be rebuilt, re-tested, or re-checked when a given package changes. Larger downstream graphs mean larger blast radii.

**phantom dependency:** A package that is imported in source code but not declared in `package.json`, meaning no edge exists in the graph for it. Can resolve accidentally on hoisted layouts but will break on strict layouts and will not be tracked for build ordering.

**dependency graph:** The full set of nodes (packages) and directed edges (declared dependencies) representing the dependency structure of the repo.

**affected set:** The set of packages that must be re-run for a given task when some set of source files has changed. Computed by walking the dependency graph downstream from changed packages.

**task orchestrator:** A tool (Turborepo, Nx) that reads the dependency graph and a task configuration to run tasks across the repo in topological order, with parallelism and caching.

**Nx:** A monorepo task orchestrator and tooling suite with a visual graph explorer (`nx graph`), affected-set computation, and an extensible plugin system.

**Turborepo:** A monorepo task orchestrator focused on caching and parallelism, with a `--graph` flag that outputs the task graph in DOT format.

**`nx graph`:** The Nx CLI command that opens a browser-based interactive visualization of the workspace dependency graph.

**devDependencies:** Package dependencies that are needed for development, testing, or build tooling but not at runtime. In a monorepo, intra-workspace devDependencies still create real edges in the dependency graph.

---

## Going Deeper

**Read:**

- The Nx documentation section on the "project graph" explains how Nx discovers and constructs the graph, including project inference from non-`package.json` configs. Reading it after this lesson makes the mechanics concrete.
- The Turborepo documentation section on "task dependencies" shows how the package dependency graph is extended with task-level `dependsOn` configuration — the bridge to rung 5.
- The Wikipedia article on "topological sorting" covers Kahn's algorithm and depth-first search approaches to topological sort. You do not need to implement this, but understanding that there are efficient algorithms for it helps you trust that the orchestrator is doing the right thing at scale.

**Practice:**

- In your own repo (or a practice repo), deliberately introduce a cycle by adding a circular `workspace:*` dependency. Observe the error message from pnpm and from your orchestrator. Then fix it using the extraction pattern described in this lesson.
- Annotate the dependency graph for every package in your repo, not just one. Use the Nx graph UI or a printed DOT output. Mark the packages with the highest downstream fan-out. These are your "expensive to touch" packages.
- Run `pnpm list --recursive` and compare the output to the `nx graph` or `turbo --graph` output. Verify they agree. If they do not, find the discrepancy and trace it to a declaration mismatch.

**Bridge to Rung 5 — Task Orchestrator:**

You now understand that the dependency graph defines a partial ordering on packages. The next question is: how does a tool like Turborepo or Nx actually use that ordering to run tasks? The answer is the task graph — a new graph built on top of the dependency graph, where nodes are task executions (not just packages) and edges come from both the package dependencies and a `dependsOn` configuration you write in `turbo.json` or `nx.json`. When you declare that the `build` task in every package `dependsOn` the `build` task of its dependencies (written as `"^build"` in Turborepo's syntax), the orchestrator materializes a task graph, finds independent task nodes, and runs them in parallel up to your concurrency limit. Rung 5 is where the graph you learned to read here gets put to work.
