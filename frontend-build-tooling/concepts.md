---
tags: [concepts, frontend-build-tooling, bundling, vite, rollup]
---

# Frontend Build Tooling — Concepts

The route up. Ten rungs, one per lesson, in the order the guide actually teaches them.

The order is not arbitrary and it is not difficulty-sorted. It follows one widening question: **what happens to my source code between the moment I save it and the moment a user sees pixels?** Rungs 1–2 answer that for a single build. Rungs 3–5 make you responsible for what the build *costs*. Rung 6 makes the build tool itself a choice. Rungs 7–10 push the question past the bundle entirely — where HTML is produced, how the build is programmed, how an org enforces it, and finally whether the JavaScript needed to exist at all.

Each rung below names a **Cluster** — the group of ideas that only make sense together — and a **Handle**, a concrete thing to do that proves you own the rung rather than recognize it.

```mermaid
flowchart TD
    subgraph FOUND["Foundation - what a build is"]
        R1["1 · Module graph explorer"]
        R2["2 · Dev server vs prod build"]
    end
    subgraph COST["Cost - what the build ships"]
        R3["3 · Code splitting &amp; tree-shaking"]
        R4["4 · CSS pipeline"]
        R5["5 · Source maps &amp; polyfills"]
    end
    subgraph CHOICE["Choice - the tool and the target"]
        R6["6 · Bundler comparison"]
        R7["7 · Rendering-mode explorer"]
    end
    subgraph OWN["Ownership - program it, scale it, question it"]
        R8["8 · Custom plugins &amp; module federation"]
        R9["9 · Org build platform"]
        R10["10 · Islands &amp; partial hydration"]
    end

    R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> R7 --> R8 --> R9 --> R10

    R1 -. "graph is the substrate<br/>every later rung acts on" .-> R8
    R3 -. "splitting reappears as<br/>per-island chunks" .-> R10
    R5 -. "hidden maps become<br/>a preset default" .-> R9
```

---

## Rung 1 · [Module graph explorer](./lessons/L01-module-graph-explorer.md)

**Cluster: a bundler is a graph algorithm, not a black box**

Everything downstream is a variation on one procedure. Start at the entry points, read each file, parse its `import` statements, resolve every specifier to a real path, and repeat until no new files appear. Nodes are files, edges are imports, and a module already in the graph is never processed twice. Once the graph is complete the phases run in order: transform each module to plain JavaScript, decide how many output files to produce and which modules land in each, minify, content-hash the filenames, and emit.

This is first because it is the substrate. Chunking in rung 3, plugin hooks in rung 8, and per-island chunks in rung 10 are all operations on this same graph. Skipping it means learning nine rungs of vocabulary with nothing underneath.

```mermaid
flowchart LR
    E["Entry points<br/>(one per page)"] --> RES["Resolve<br/>follow every import"]
    RES -->|"new file found"| RES
    RES --> G[("Module graph<br/>nodes = files<br/>edges = imports")]
    G --> T["Transform<br/>TS/JSX to plain JS"]
    T --> C["Chunk<br/>per-entry, shared, vendor"]
    C --> M["Minify"]
    M --> H["Content-hash<br/>filenames"]
    H --> O["Emit to dist/"]
```

**Handle:** Take a multi-page app with a few shared utilities and one third-party dependency. Before building, draw the graph on paper — every node, every edge. Then build it, open a bundle visualizer treemap, and check your drawing against which modules actually ended up in which chunk. Being wrong here is the whole point of doing it on paper first.

---

## Rung 2 · [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md)

**Cluster: two commands, two entirely different treatments of your code**

Rung 1 described one pipeline. Rung 2 reveals that you only ever run it half the time. The dev server does not bundle: it serves native ES modules over HTTP, transforming each file as the browser requests it, injecting hot-module-replacement code, and pre-bundling third-party dependencies once because many npm packages still ship CommonJS. The production command hands the entire graph to Rollup, which tree-shakes, splits, minifies, and hashes.

This is second because it is where the first real class of bugs lives. The env variables injected at build time become compile-time constants, which means a branch guarded on a development flag is dead code in production and gets deleted outright. Debug panels, verbose logging, and mock APIs disappear. Understanding *why* is what converts "works in dev, breaks in prod" from a mystery into a diagnosis.

```mermaid
flowchart TB
    SRC["Your source files"]
    SRC --> DEV["dev server"]
    SRC --> BUILD["production build"]

    DEV --> D1["No bundling<br/>native ESM over HTTP"]
    D1 --> D2["Transform per request"]
    D2 --> D3["Inject HMR"]
    D3 --> D4["Plain filenames<br/>no-store caching"]
    D4 --> D5["Inline source maps<br/>names preserved"]
    D5 --> DOUT["Instant start<br/>many small requests"]

    BUILD --> B1["Full graph walk"]
    B1 --> B2["Tree-shake"]
    B2 --> B3["Code-split into chunks"]
    B3 --> B4["Minify identifiers"]
    B4 --> B5["Content-hash filenames<br/>long-lived caching"]
    B5 --> BOUT["Slower start<br/>few optimised files"]

    D3 -. "dev-only branches<br/>still exist here" .-> TRAP{"Dev flag is a<br/>compile-time constant"}
    B2 -. "and are deleted here" .-> TRAP
```

**Handle:** Put a mock API response and a debug panel behind a development-mode guard. Run the dev server and confirm both work. Then build, serve the output locally, and watch both vanish — then find the deleted branch's absence in the built file yourself rather than taking the framework's word for it.

---

## Rung 3 · [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md)

**Cluster: shipping less, by two different mechanisms that fail differently**

Now that you know a production build exists, the question becomes what it puts in the box. Two levers, and they are not the same lever. Code splitting cuts the graph at boundaries you choose: a static import stays with its importer or moves to a shared chunk, a dynamic import becomes its own file fetched on demand, and a lazy-component wrapper gives that fetch a loading fallback. Tree-shaking removes exports that nothing reaches — but only because ES module syntax is resolvable at parse time.

This rung sits third because it introduces the guide's most useful failure mode. Tree-shaking is defeated by CommonJS anywhere in the chain, by a package that never declared itself free of side effects, and by a barrel that passes through CommonJS at any point — and when it is defeated it fails *silently*. You import one function, the bundle barely moves, and nothing tells you why. Every later rung that talks about bundle size assumes you can recognize this.

**Handle:** Build the same utility module four ways — a direct ESM import, a pure ESM barrel, a barrel that routes through `require`, and one with the side-effects declaration removed — and record the emitted size for each. Two will be small and two will not. Do not move on until you can predict which before you build.

---

## Rung 4 · [CSS pipeline](./lessons/L04-css-pipeline.md)

**Cluster: three styling strategies, priced at build time and at render time**

Rung 3 taught you to account for JavaScript bytes. Styling is the blind spot that survives that lesson, because it charges you in two currencies at once. A utility framework running as a build-time plugin emits only the atomic rules your source references and costs nothing at render — styling is a string assignment. Scoped modules are also a build-time transform, hashing class names per component, and also cost nothing at render, but each component owns its own rule-set rather than sharing atoms. Runtime style libraries serialize style objects to a hash on every render, ship a library to every user, and inject rules into the document as they appear.

Fourth, because it is the first rung where the honest answer is a tradeoff rather than a fix. The zero-runtime approaches sit within noise of each other; the runtime approach costs measurably more per render and gets worse in long lists. It persists anyway, and for one good reason: a value that no known class can express. That is a real requirement, not a mistake — which is exactly why this rung teaches measuring rather than choosing sides.

**Handle:** Render a few thousand nodes with each of the three approaches, time them with a high-resolution timer, and take the median of several runs. Then look up the runtime library's own size in your bundle. Write down both numbers and the one case where you would still pay them.

---

## Rung 5 · [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md)

**Cluster: the two things minification and modern syntax quietly took away**

Rungs 3 and 4 optimised. This rung pays the bill. Minification means a production stack trace names variables that do not exist in your source — a source map is the mapping back, and the choice among the modes is a security decision as much as a debugging one. Not generating one leaves you blind. Inlining it, or linking it publicly, hands your source to anyone curious. Generating it without the link, then uploading it to your error tracker in CI, gives you readable traces and gives users nothing.

The polyfill half is the mirror image: modern syntax means older browsers need implementations shipped alongside. Three parts do that job — a library of implementations, a preset that decides which ones to inject based on the APIs your code actually calls, and a browserslist query that defines the target matrix. The point of the rung is that this makes your browser-support policy a bundle-size decision. Tighten the query and polyfills disappear. Loosen it and they all come back, with weight.

```mermaid
flowchart TD
    Q1{"Do you need production<br/>stack traces to be readable?"}
    Q1 -->|No| M0["sourcemap off<br/>nothing emitted"]
    Q1 -->|Yes| Q2{"Is it acceptable for anyone<br/>to read your source?"}
    Q2 -->|"Yes, e.g. open source"| M1["inline or linked map<br/>DevTools reads it directly"]
    Q2 -->|No| M2["hidden map<br/>emitted but not linked"]
    M2 --> UP["Upload the map in CI<br/>to the error tracker"]
    UP --> SYM["Traces symbolicate server-side<br/>users never see source"]

    P1{"Which browsers must this run on?"}
    P1 -->|"Narrow, recent only"| P2["Most APIs are native<br/>near-zero polyfill weight"]
    P1 -->|"Wide, incl. legacy"| P3["Preset injects implementations<br/>for every gap it finds"]
    P3 --> P4["Measurable KB added<br/>support policy = size decision"]
```

**Handle:** Build once with the map hidden and confirm the bundle carries no link to it. Then run your browserslist query through its own CLI to see the literal browser versions it resolves to, tighten it by a step, rebuild, and record how many polyfills left the bundle.

---

## Rung 6 · [Bundler comparison](./lessons/L06-bundler-comparison.md)

**Cluster: the build tool stops being a given and becomes a decision**

Five rungs of using one pipeline earn you the right to compare pipelines. The comparison only makes sense now, because the axes are things you have already felt: dev-server speed, prod optimization quality, config complexity, ecosystem size, hot-reload speed.

The insight organizing all six tools is that dev serving and prod building are separate jobs and have been solved by different bets. One bet skips bundling in dev entirely, letting the browser resolve modules over HTTP so cold start is independent of project size, then uses a serious bundler for production. Another bundles anyway but in a compiled language, avoiding the single-thread and garbage-collection ceiling of a JavaScript-hosted build. A third keeps a vast plugin ecosystem and accepts the complexity. And the pragmatic one keeps that ecosystem's interface while replacing the engine underneath.

What makes this a rung rather than a table is knowing that total bundle size comes out broadly comparable across all of them. The difference is output *structure* and developer experience — which is why "which is smallest" is the wrong question and "which fits this project's constraints" is the right one.

**Handle:** Take one real project and write the honest one-paragraph case for moving it to a different bundler, then the honest case against. Name the specific plugin, output format, or ecosystem dependency that decides it. If neither paragraph names anything specific, you are still comparing on reputation.

---

## Rung 7 · [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md)

**Cluster: when HTML is produced, and who produces it**

Everything so far assumed the browser assembles the page. This rung removes that assumption, and it comes after the bundler choice because several bundlers and meta-frameworks *are* that choice in practice.

Four positions on one axis. Client-side rendering sends a near-empty shell and makes the browser execute your bundle before anything paints. Static generation runs the render at deploy time and pushes finished HTML to an edge, so a request returns a complete document immediately — at the cost of content frozen at build time. Server rendering does it per request, fresh and personalized, but the first byte waits on the slowest data fetch. Streaming splits the difference: flush the shell now, stream each suspended boundary as its data resolves.

The reason this is a rung and not a preference is that the tradeoff is measurable. One axis is when the first byte arrives, the other is when the largest visible element paints, and every mode helps one and hurts the other in a predictable direction.

```mermaid
flowchart TD
    S{"Does this page need<br/>search-engine visibility?"}
    S -->|No| C1{"Is every view personalized<br/>and behind auth?"}
    C1 -->|Yes| CSR["Client-side rendering<br/>empty shell, JS builds the page"]
    C1 -->|No| SSG1["Static generation still fine"]

    S -->|Yes| C2{"Does the content change<br/>per request or per user?"}
    C2 -->|No| SSG["Static generation<br/>HTML built at deploy, served from edge"]
    C2 -->|Yes| C3{"Is one data fetch much slower<br/>than the rest of the page?"}
    C3 -->|No| SSR["Server rendering<br/>full HTML per request"]
    C3 -->|Yes| STR["Streaming server rendering<br/>flush the shell, stream the slow parts"]
```

**Handle:** For one page you have shipped, write down which of the four modes it uses today, what document shape the browser actually receives, and which of the two metrics that choice is optimising. Then measure both metrics and check whether reality agrees with the story.

---

## Rung 8 · [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md)

**Cluster: the bundler as a programmable compiler, and builds that meet at runtime**

Every rung so far configured the build. This one programs it. The hooks fire in a fixed order on the graph from rung 1: intercept a specifier before the filesystem resolver runs, synthesize source for a module that has no file on disk, rewrite the source of every loaded module — which is what every transpiler plugin really is — operate on each finished output chunk, and finally see the complete output map and emit extra assets alongside it. Once you can name those five, most build tooling stops being magic and becomes a function you could have written.

Module federation is the second half, and it belongs at the same rung because it is the point where the module graph stops being a single build's private property. A remote emits a runtime manifest naming what it exposes and what it treats as shared. The host fetches that manifest at runtime and negotiates: if a shared framework is already loaded, the remote skips its copy. The load-bearing detail is that the connection is a URL, not a static import — so a remote can be redeployed and the host picks it up without rebuilding.

```mermaid
sequenceDiagram
    participant H as Host app
    participant R1 as Remote A
    participant R2 as Remote B

    Note over R1,R2: Build time — each remote emits<br/>a runtime manifest of exposed<br/>and shared modules
    H->>R1: Fetch remote manifest at the configured URL
    R1-->>H: Exposed modules, shared dependency versions
    H->>R2: Fetch remote manifest at the configured URL
    R2-->>H: Exposed modules, shared dependency versions
    Note over H,R2: Negotiation — one copy of a shared<br/>framework is agreed, others skip theirs
    H->>R1: Lazily request an exposed module on demand
    R1-->>H: Remote chunk, resolved like a dynamic import
    Note over H,R1: Remote redeploys at the same URL,<br/>host picks it up with no rebuild
```

**Handle:** Write a plugin that intercepts one made-up specifier, generates its source in memory, and emits a manifest file listing every chunk in the finished bundle. It only needs to work — the value is having touched three different hooks and seen what each one is handed.

---

## Rung 9 · [Org build platform](./lessons/L09-shared-config-presets.md)

**Cluster: making the correct build the default, and enforcing it mechanically**

Rung 8 gave you the ability to build anything for your own repo. Rung 9 is the discovery that this does not scale by explanation. Three parts.

Shared presets: publish one profile per package type instead of copying config. A tiny utility that callers will tree-shake does not want minification or maps. A library other packages consume wants dual-format output and type declarations. A deployed application wants code splitting and hidden maps that are uploaded rather than served — which is rung 5's conclusion, promoted from a habit into a default nobody has to remember.

Remote caching: key on a hash of source plus dependency hashes plus build config, value is the compiled artifact. Same inputs, same key, restore instead of rebuild. Change one package and only it and its dependents rebuild, because their cache keys include its output hash.

Budget gates: after each build that actually ran, compare the artifact against a declared limit and fail the pipeline if it is over. The important design choice is that raising a budget is a reviewable change to a checked-in file, leaving a trail. A budget that can be waived silently is not a budget.

**Handle:** Take three packages of genuinely different kinds, express what each build needs, and find the parts that are identical. Extract those into one preset per kind. Then declare a size limit for one of them and make the pipeline exit non-zero when it is exceeded — a warning does not count.

---

## Rung 10 · [Islands & partial hydration](./lessons/L10-islands-partial-hydration.md)

**Cluster: questioning the payload itself, not just optimising it**

The last rung reopens the assumption every earlier rung optimised inside of: that the page needs a JavaScript application at all.

The alternative is to render every component to HTML at build time and let it reach the browser fully readable before any script runs. Static regions never hydrate — no bundle is ever fetched for them. The interactive parts are annotated individually with when they should wake up: immediately, when they scroll into view, when the main thread goes idle, or on the first click or focus. Each choice moves that component's bundle out of the critical path, or leaves it in. The most common mistake is precise and easy to name: an eager directive on something below the fold, which drags its bundle into the critical path for a widget the user may never reach.

Resumability is the further step — serialize the app's execution state into the HTML so the client deserializes exactly the closure it needs on interaction, rather than re-running component code to hydrate.

This is last because it is a judgment call that requires all nine rungs beneath it. The decision is a ratio of content to interactivity: mostly-interactive surfaces are simpler as a full application, mostly-content surfaces with pockets of interaction win on islands, a zero-JavaScript default argues for resumability, and per-component streaming is the answer when the shell should not wait on the slow parts.

**Handle:** Take a content-heavy page, mark every region as static or interactive, and give each interactive one a JavaScript weight. Assign the two heaviest to a deferred strategy, then measure what actually loads in the first second. The number you are looking for is how many kilobytes never arrived.

---

**See also:** [Rubric — where you actually stand](./rubric.md) · [High-level lesson](./high-level-lesson.md) · [Tools](./tools.md) · [Debug](./debug.md) · [Vite](../vite/_index.md) · [Webpack](../webpack/_index.md) · [Module federation](../module-federation/_index.md) · [Monorepos](../monorepos/_index.md)
