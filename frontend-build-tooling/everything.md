Frontend Build Tooling. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/high-level-lesson.md)
5. [Module Graph Explorer](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L01-module-graph-explorer.md)
6. [Dev Vs Prod Build](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L02-dev-vs-prod-build.md)
7. [Code Splitting Tree Shaking](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L03-code-splitting-tree-shaking.md)
8. [Css Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L04-css-pipeline.md)
9. [Source Maps Polyfills](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L05-source-maps-polyfills.md)
10. [Bundler Comparison](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L06-bundler-comparison.md)
11. [Rendering Mode Explorer](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L07-rendering-mode-explorer.md)
12. [Custom Plugins Federation](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L08-custom-plugins-federation.md)
13. [Shared Config Presets](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L09-shared-config-presets.md)
14. [Islands Partial Hydration](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/lessons/L10-islands-partial-hydration.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-build-tooling/dictionary.md)


Part 1. Index.

Frontend Build Tooling.

The ladder.
Module graph explorer, A bundler is a graph walk from entry points through resolve, transform, chunk, minify and emit.
Dev server vs prod build, The dev server serves native ESM unbundled while the prod build hands the graph to Rollup, and build time env constants delete dev only branches.
Code splitting & tree shaking, Dynamic imports cut the graph into on demand chunks, and static ESM analysis drops dead exports unless CJS, missing sideEffects, or a CJS barrel defeats it.
CSS pipeline, Utility CSS, CSS Modules and runtime CSS in JS priced against each other at build time and per render.
Source maps & polyfills, Four source map modes ranked by what they expose, plus core js/preset env/browserslist making browser support a bundle size decision.
Bundler comparison, Vite, webpack, esbuild, Rollup, Turbopack and Rspack compared on dev speed, prod optimization, config complexity, ecosystem and HMR.
Rendering mode explorer, CSR, SSG, SSR and streaming SSR as four positions on when HTML is produced, measured by TTFB and LCP.
Custom Plugins & Module Federation, The five Rollup hooks that make a bundler programmable, plus runtime module federation where host and remote are joined by a URL.
Org build platform, Shared config presets per package type, a hash keyed remote build cache, and a size budget gate that fails CI.
Islands & partial hydration, Static HTML by default with per island hydration strategies, resumability, and choosing an architecture by content to interactivity ratio.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

Frontend Build Tooling, Rubric.

Build tooling is easy to fake and hard to disguise. Almost anyone can copy a vite.config.ts from a template and get a green build. Far fewer can say why a chunk boundary landed where it did, why tree shaking silently kept 4.8 KB it should have dropped, or why the thing that worked in dev vanished in prod.

Ten levels, one per lesson in this guide, in ladder order. Rate yourself at the highest level where you can do the described thing reliably, from your own understanding, without looking it up while someone is waiting. Each level also names the honest signal that you are stuck between it and the next one, that signal is more useful than the level itself.

Level 1, Module graph explorer.

You can do: Trace a build by hand. Given a set of entry points, you can follow each import to its target, say which files become nodes and which imports become edges, and explain that resolving the same module twice does not duplicate it. You can name the five phases, resolve, transform, chunk, minify, emit, and say what each one changes about the code. You know what a content hash in an output filename buys you, and you know where entry points are declared in a Vite config (build.rollupOptions.input). You can read a bundle visualizer treemap and say which modules are largest.

Stuck between 1 and 2 if: you can describe the graph, but you assume and run that same graph walk. If the words "the dev server bundles my app" feel true, you are here.

Level 2, Dev server vs prod build.

You can do: Explain that the dev server does not bundle, it serves native ES modules over HTTP, transforming each file on request, while the production build hands the whole graph to Rollup. You can name the exception (third party dependencies are pre bundled once, because many npm packages still ship CommonJS) and say why it exists. You can read import.meta.env and predict which branches of your code will not survive the build: anything behind is a constant false in prod and gets removed. That makes you able to diagnose the whole "works in dev, breaks in prod" family, a mock API, a debug panel, a log line that only ever existed inside a dev guard.

Stuck between 2 and 3 if: you understand that prod bundles, but the bundle is still one undifferentiated blob in your head. You have never deliberately caused a second chunk to exist.

Level 3, Code splitting & tree shaking.

You can do: Split on purpose. You know that a static import lands in the importer's chunk (or a shared one) while a dynamic import becomes its own file fetched on demand, and you can wrap that in plus a Suspense fallback. You can prove the split worked from the network panel rather than assuming it. On the elimination side, you can explain that tree shaking is static analysis of ESM import/export bindings, and name the three things that defeat it: CommonJS require anywhere in the chain, a missing, and a barrel that passes through CJS. You recognize the symptom, importing one function from a large library and watching the bundle barely move, and you know a pure ESM barrel is not the problem.

Stuck between 3 and 4 if: you optimize JavaScript bytes carefully and have never once asked what your styling approach costs, either in the bundle or on every render.

Level 4, CSS pipeline.

You can do: Place all three styling strategies on the same axes, bundle cost, runtime cost, and whether truly dynamic values are possible. You can explain that Tailwind runs as a PostCSS plugin at build time and emits only the atomic rules your source actually references, that CSS Modules is a build time transform hashing class names into a per component scope, and that runtime CSS in JS serializes style objects to a hash on every render and injects rules into the document. You know the honest scoreboard: the two zero runtime approaches are within noise of each other, CSS in JS carries both a library in the bundle and per render serialization, and the reason it persists anyway is genuinely dynamic values that no known class can express. You can measure this yourself with rather than repeating someone's benchmark.

Stuck between 4 and 5 if: your build is fast and small, and then a production stack trace arrives as and you have no path back to the real line.

Level 5, Source maps & polyfills.

You can do: Ship the two safety nets deliberately. On maps, you can rank the four build.sourcemap modes by what each exposes: false gives you nothing, and true both hand your source to anyone who looks, and emits the map without linking it so only the error tracker you upload it to can symbolicate. You can describe that upload as a CI step, not a deploy artifact. On polyfills, you can name the three moving parts, supplies the implementations, decides which ones to inject, and browserslist defines the target matrix, and explain why beats. Most importantly, you treat the browser support policy as a bundle size decision: you can show that tightening the browserslist query drops polyfills and loosening it adds them back.

Stuck between 5 and 6 if: you can tune the build you were handed but cannot say why that build tool was chosen, or what you would lose by switching.

Level 6, Bundler comparison.

You can do: Defend a bundler choice on axes rather than vibes. You can separate the two jobs, dev serving and prod building, and explain that they have been solved by different bets: skip bundling in dev entirely and let the browser resolve ESM, or bundle anyway but in a language without the JS single thread and GC ceiling. You can place Vite, webpack, esbuild, Rollup, Turbopack, and Rspack against dev speed, prod optimization quality, config complexity, ecosystem size, and HMR speed, and give a real reason to pick each: a greenfield app, a config with hundreds of plugins you cannot replace, a library that wants clean multi format ESM output, an existing webpack app that wants speed without a rewrite. You know that total bundle size is roughly comparable across all of them and that the real difference is output structure.

Stuck between 6 and 7 if: every choice you make lives inside the client bundle. The question "should this HTML exist before the request arrives?" has never been yours to answer.

Level 7, Rendering mode explorer.

You can do: Treat CSR, SSG, SSR, and streaming SSR as four positions on one question, when is HTML produced and by whom, instead of four camps. You can predict the shape of the document each one delivers: an empty root div, a fully populated file off a CDN edge, a fully rendered response whose first byte waits on the slowest data fetch, or a shell flushed immediately with boundaries streamed in behind it. You can say which metric each mode helps and which it hurts, and you can name the fit for each: tools behind auth where SEO is irrelevant, content that changes rarely and wants a global edge, personalized pages that still need fresh data and indexing, and any SSR page where one slow query should not hold the whole document hostage. You verify with real measurements rather than assuming the mode delivered what it promised.

Stuck between 7 and 8 if: you can configure everything the build tool already offers and go silent when the answer requires a behavior no existing plugin provides.

Level 8, Custom Plugins & Module Federation.

You can do: Treat the bundler as a programmable compiler. You can name the Rollup hooks in the order they fire and say what each one is for: resolveId intercepts a specifier before the filesystem resolver sees it, load synthesizes source for a virtual module that has no file on disk, transform rewrites the source of every loaded module, which is exactly what every transpiler plugin really is, renderChunk operates per output chunk, and generateBundle sees the complete output map and can emit extra assets. You know the Vite specific additions for dev server middleware and custom hot update logic. On federation, you can explain that a remote emits a runtime manifest describing what it exposes and what it considers shared, that the host fetches that manifest at runtime and negotiates shared dependencies so one copy of a framework serves everyone, and, the load bearing detail, that the link between host and remote is a URL, so a remote can be redeployed without rebuilding the host. You can also diagnose tree shaking failures at this depth, including why importing straight from the leaf file is the cleanest fix for a barrel.

Stuck between 8 and 9 if: you can build anything for your own repo and every other team in the org still gets it wrong, because nothing makes the right build the easy one.

Level 9, Org build platform.

You can do: Make correct builds the default and enforce them mechanically. You can design a shared preset package with distinct profiles for utilities, libraries, and applications, and justify why each differs, no minification for a helper whose callers will shake it, dual format output plus type declarations for something other packages consume, code splitting plus hidden source maps for something deployed to browsers. You can explain a remote build cache as a key/value store where the key is a hash of source plus dependency hashes plus config, so a PR touching one package skips rebuilding the untouched rest, and you can reason about invalidation cascading downstream when an upstream package's output hash changes. You can wire a size budget gate that fails CI rather than warning, and you can defend why raising a budget must be a reviewable change with an audit trail instead of a silent flag. You can run the whole pipeline in topological order and read the log when it halts.

Stuck between 9 and 10 if: your platform ships the optimal build of an architecture nobody questioned, the JS payload is as small as that architecture allows, and the architecture itself was never the variable.

Level 10, Islands & partial hydration.

You can do: Question the payload at the architectural level. You can explain that a build time render can produce plain HTML that is readable before any JS executes, that static regions never hydrate and never fetch a bundle at all, and that islands are individual components annotated with a hydration strategy, immediately on load, when the element enters the viewport, when the main thread goes idle, or on first interaction, each of which moves a bundle out of the critical path or leaves it in. You can name the most common mistake precisely: an eager load directive on a below the fold widget, which drags its bundle into the critical path for nothing. You can describe resumability as the further step of serializing execution state into the HTML so nothing re runs on the client to hydrate. And you can make the org level call by content to interactivity ratio: a full SPA where nearly everything is interactive, islands where most of the page is content with pockets of interaction, resumability where the zero JS default is the point, or per component streaming where the shell should not wait on the slow parts.

Stuck at 10 if: you can argue every one of these positions and have never shipped a page whose measured interaction cost you would put in front of a skeptic.

Option names, default values, and plugin APIs move between major versions. Verify anything you are about to configure against the current documentation for the tool in front of you.

See also: Concepts, the route up High level lesson Tools Debug


Part 3. Concepts.

Frontend Build Tooling, Concepts.

The route up. Ten rungs, one per lesson, in the order the guide actually teaches them.

The order is not arbitrary and it is not difficulty sorted. It follows one widening question: what happens to my source code between the moment I save it and the moment a user sees pixels? Rungs 1, 2 answer that for a single build. Rungs 3, 5 make you responsible for what the build costs. Rung 6 makes the build tool itself a choice. Rungs 7, 10 push the question past the bundle entirely, where HTML is produced, how the build is programmed, how an org enforces it, and finally whether the JavaScript needed to exist at all.

Each rung below names a Cluster, the group of ideas that only make sense together, and a Handle, a concrete thing to do that proves you own the rung rather than recognize it.

Rung 1 Module graph explorer.

Cluster: a bundler is a graph algorithm, not a black box

Everything downstream is a variation on one procedure. Start at the entry points, read each file, parse its import statements, resolve every specifier to a real path, and repeat until no new files appear. Nodes are files, edges are imports, and a module already in the graph is never processed twice. Once the graph is complete the phases run in order: transform each module to plain JavaScript, decide how many output files to produce and which modules land in each, minify, content hash the filenames, and emit.

This is first because it is the substrate. Chunking in rung 3, plugin hooks in rung 8, and per island chunks in rung 10 are all operations on this same graph. Skipping it means learning nine rungs of vocabulary with nothing underneath.

Handle: Take a multi page app with a few shared utilities and one third party dependency. Before building, draw the graph on paper, every node, every edge. Then build it, open a bundle visualizer treemap, and check your drawing against which modules actually ended up in which chunk. Being wrong here is the whole point of doing it on paper first.

Rung 2 Dev server vs prod build.

Cluster: two commands, two entirely different treatments of your code

Rung 1 described one pipeline. Rung 2 reveals that you only ever run it half the time. The dev server does not bundle: it serves native ES modules over HTTP, transforming each file as the browser requests it, injecting hot module replacement code, and pre bundling third party dependencies once because many npm packages still ship CommonJS. The production command hands the entire graph to Rollup, which tree shakes, splits, minifies, and hashes.

This is second because it is where the first real class of bugs lives. The env variables injected at build time become compile time constants, which means a branch guarded on a development flag is dead code in production and gets deleted outright. Debug panels, verbose logging, and mock APIs disappear. Understanding why is what converts "works in dev, breaks in prod" from a mystery into a diagnosis.

Handle: Put a mock API response and a debug panel behind a development mode guard. Run the dev server and confirm both work. Then build, serve the output locally, and watch both vanish, then find the deleted branch's absence in the built file yourself rather than taking the framework's word for it.

Rung 3 Code splitting & tree shaking.

Cluster: shipping less, by two different mechanisms that fail differently

Now that you know a production build exists, the question becomes what it puts in the box. Two levers, and they are not the same lever. Code splitting cuts the graph at boundaries you choose: a static import stays with its importer or moves to a shared chunk, a dynamic import becomes its own file fetched on demand, and a lazy component wrapper gives that fetch a loading fallback. Tree shaking removes exports that nothing reaches, but only because ES module syntax is resolvable at parse time.

This rung sits third because it introduces the guide's most useful failure mode. Tree shaking is defeated by CommonJS anywhere in the chain, by a package that never declared itself free of side effects, and by a barrel that passes through CommonJS at any point, and when it is defeated it fails silently. You import one function, the bundle barely moves, and nothing tells you why. Every later rung that talks about bundle size assumes you can recognize this.

Handle: Build the same utility module four ways, a direct ESM import, a pure ESM barrel, a barrel that routes through require, and one with the side effects declaration removed, and record the emitted size for each. Two will be small and two will not. Do not move on until you can predict which before you build.

Rung 4 CSS pipeline.

Cluster: three styling strategies, priced at build time and at render time

Rung 3 taught you to account for JavaScript bytes. Styling is the blind spot that survives that lesson, because it charges you in two currencies at once. A utility framework running as a build time plugin emits only the atomic rules your source references and costs nothing at render, styling is a string assignment. Scoped modules are also a build time transform, hashing class names per component, and also cost nothing at render, but each component owns its own rule set rather than sharing atoms. Runtime style libraries serialize style objects to a hash on every render, ship a library to every user, and inject rules into the document as they appear.

Fourth, because it is the first rung where the honest answer is a tradeoff rather than a fix. The zero runtime approaches sit within noise of each other; the runtime approach costs measurably more per render and gets worse in long lists. It persists anyway, and for one good reason: a value that no known class can express. That is a real requirement, not a mistake, which is exactly why this rung teaches measuring rather than choosing sides.

Handle: Render a few thousand nodes with each of the three approaches, time them with a high resolution timer, and take the median of several runs. Then look up the runtime library's own size in your bundle. Write down both numbers and the one case where you would still pay them.

Rung 5 Source maps & polyfills.

Cluster: the two things minification and modern syntax quietly took away

Rungs 3 and 4 optimised. This rung pays the bill. Minification means a production stack trace names variables that do not exist in your source, a source map is the mapping back, and the choice among the modes is a security decision as much as a debugging one. Not generating one leaves you blind. Inlining it, or linking it publicly, hands your source to anyone curious. Generating it without the link, then uploading it to your error tracker in CI, gives you readable traces and gives users nothing.

The polyfill half is the mirror image: modern syntax means older browsers need implementations shipped alongside. Three parts do that job, a library of implementations, a preset that decides which ones to inject based on the APIs your code actually calls, and a browserslist query that defines the target matrix. The point of the rung is that this makes your browser support policy a bundle size decision. Tighten the query and polyfills disappear. Loosen it and they all come back, with weight.

Handle: Build once with the map hidden and confirm the bundle carries no link to it. Then run your browserslist query through its own CLI to see the literal browser versions it resolves to, tighten it by a step, rebuild, and record how many polyfills left the bundle.

Rung 6 Bundler comparison.

Cluster: the build tool stops being a given and becomes a decision

Five rungs of using one pipeline earn you the right to compare pipelines. The comparison only makes sense now, because the axes are things you have already felt: dev server speed, prod optimization quality, config complexity, ecosystem size, hot reload speed.

The insight organizing all six tools is that dev serving and prod building are separate jobs and have been solved by different bets. One bet skips bundling in dev entirely, letting the browser resolve modules over HTTP so cold start is independent of project size, then uses a serious bundler for production. Another bundles anyway but in a compiled language, avoiding the single thread and garbage collection ceiling of a JavaScript hosted build. A third keeps a vast plugin ecosystem and accepts the complexity. And the pragmatic one keeps that ecosystem's interface while replacing the engine underneath.

What makes this a rung rather than a table is knowing that total bundle size comes out broadly comparable across all of them. The difference is output structure and developer experience, which is why "which is smallest" is the wrong question and "which fits this project's constraints" is the right one.

Handle: Take one real project and write the honest one paragraph case for moving it to a different bundler, then the honest case against. Name the specific plugin, output format, or ecosystem dependency that decides it. If neither paragraph names anything specific, you are still comparing on reputation.

Rung 7 Rendering mode explorer.

Cluster: when HTML is produced, and who produces it

Everything so far assumed the browser assembles the page. This rung removes that assumption, and it comes after the bundler choice because several bundlers and meta frameworks are that choice in practice.

Four positions on one axis. Client side rendering sends a near empty shell and makes the browser execute your bundle before anything paints. Static generation runs the render at deploy time and pushes finished HTML to an edge, so a request returns a complete document immediately, at the cost of content frozen at build time. Server rendering does it per request, fresh and personalized, but the first byte waits on the slowest data fetch. Streaming splits the difference: flush the shell now, stream each suspended boundary as its data resolves.

The reason this is a rung and not a preference is that the tradeoff is measurable. One axis is when the first byte arrives, the other is when the largest visible element paints, and every mode helps one and hurts the other in a predictable direction.

Handle: For one page you have shipped, write down which of the four modes it uses today, what document shape the browser actually receives, and which of the two metrics that choice is optimising. Then measure both metrics and check whether reality agrees with the story.

Rung 8 Custom Plugins & Module Federation.

Cluster: the bundler as a programmable compiler, and builds that meet at runtime

Every rung so far configured the build. This one programs it. The hooks fire in a fixed order on the graph from rung 1: intercept a specifier before the filesystem resolver runs, synthesize source for a module that has no file on disk, rewrite the source of every loaded module, which is what every transpiler plugin really is, operate on each finished output chunk, and finally see the complete output map and emit extra assets alongside it. Once you can name those five, most build tooling stops being magic and becomes a function you could have written.

Module federation is the second half, and it belongs at the same rung because it is the point where the module graph stops being a single build's private property. A remote emits a runtime manifest naming what it exposes and what it treats as shared. The host fetches that manifest at runtime and negotiates: if a shared framework is already loaded, the remote skips its copy. The load bearing detail is that the connection is a URL, not a static import, so a remote can be redeployed and the host picks it up without rebuilding.

Handle: Write a plugin that intercepts one made up specifier, generates its source in memory, and emits a manifest file listing every chunk in the finished bundle. It only needs to work, the value is having touched three different hooks and seen what each one is handed.

Rung 9 Org build platform.

Cluster: making the correct build the default, and enforcing it mechanically

Rung 8 gave you the ability to build anything for your own repo. Rung 9 is the discovery that this does not scale by explanation. Three parts.

Shared presets: publish one profile per package type instead of copying config. A tiny utility that callers will tree shake does not want minification or maps. A library other packages consume wants dual format output and type declarations. A deployed application wants code splitting and hidden maps that are uploaded rather than served, which is rung 5's conclusion, promoted from a habit into a default nobody has to remember.

Remote caching: key on a hash of source plus dependency hashes plus build config, value is the compiled artifact. Same inputs, same key, restore instead of rebuild. Change one package and only it and its dependents rebuild, because their cache keys include its output hash.

Budget gates: after each build that actually ran, compare the artifact against a declared limit and fail the pipeline if it is over. The important design choice is that raising a budget is a reviewable change to a checked in file, leaving a trail. A budget that can be waived silently is not a budget.

Handle: Take three packages of genuinely different kinds, express what each build needs, and find the parts that are identical. Extract those into one preset per kind. Then declare a size limit for one of them and make the pipeline exit non zero when it is exceeded, a warning does not count.

Rung 10 Islands & partial hydration.

Cluster: questioning the payload itself, not just optimising it

The last rung reopens the assumption every earlier rung optimised inside of: that the page needs a JavaScript application at all.

The alternative is to render every component to HTML at build time and let it reach the browser fully readable before any script runs. Static regions never hydrate, no bundle is ever fetched for them. The interactive parts are annotated individually with when they should wake up: immediately, when they scroll into view, when the main thread goes idle, or on the first click or focus. Each choice moves that component's bundle out of the critical path, or leaves it in. The most common mistake is precise and easy to name: an eager directive on something below the fold, which drags its bundle into the critical path for a widget the user may never reach.

Resumability is the further step, serialize the app's execution state into the HTML so the client deserializes exactly the closure it needs on interaction, rather than re running component code to hydrate.

This is last because it is a judgment call that requires all nine rungs beneath it. The decision is a ratio of content to interactivity: mostly interactive surfaces are simpler as a full application, mostly content surfaces with pockets of interaction win on islands, a zero JavaScript default argues for resumability, and per component streaming is the answer when the shell should not wait on the slow parts.

Handle: Take a content heavy page, mark every region as static or interactive, and give each interactive one a JavaScript weight. Assign the two heaviest to a deferred strategy, then measure what actually loads in the first second. The number you are looking for is how many kilobytes never arrived.

See also: Rubric, where you actually stand High level lesson Tools Debug Vite Webpack Module federation Monorepos


Part 4. High Level Lesson.

Frontend Build Tooling: The Mini Course.

Every modern frontend app you ship goes through a machine that turns your source files into what the browser actually loads. This lesson is that machine, fully disassembled: how bundlers build a graph of your code, what changes between "dev" and "production," how bytes get cut before they reach the user, how CSS and legacy browser support are handled, how different bundlers compare, how rendering itself can happen at different times and places, how the pipeline becomes programmable and shareable across teams, and how the newest architectures (islands, resumability) rethink hydration itself.

By the end of Level 10 you'll be able to: explain what a bundler actually does step by step; reason correctly about why "it worked in dev but broke in prod"; make deliberate tradeoffs about code splitting, tree shaking, CSS strategy, browser support, and rendering mode; compare bundlers on real engineering axes instead of hype; write a Rollup/Vite plugin and reason about module federation; design an org wide shared build platform with caching and budgets; and choose between full hydration, streaming, and islands/resumability for a given product.

How to use this lesson: Read it top to bottom once, then use it as the fixed reference for our voice conversation, ask me to go deeper on any level, quiz you, or work through a scenario. Nothing outside this file is required.

The 10 Level Map.

Level 1, Module graph explorer.

Capability: Explain how a bundler discovers, resolves, transforms, chunks, and emits code from entry points.

Concepts in this level's cluster: entry points, resolution, transform, chunking, emit, the module graph as a directed acyclic graph.

Teaching.

A bundler is a graph algorithm wearing a compiler's clothes. Start from one or more entry points, in Vite, these are listed under build.rollupOptions.input in vite.config.ts (e.g. ). Vite hands these to Rollup, its production bundler, which walks outward.

Resolution means: for every file, parse its import/require statements and turn each specifier into a real path on disk. resolves to an absolute file path; a bare specifier like resolves inside. This walk is recursive, resolve a file, discover its imports, resolve those, repeat until no new files appear. The result is a module graph: a directed acyclic graph where nodes are files and edges are import statements. It's acyclic in the sense the bundler treats it as such for chunking purposes, each file is visited once even if reached from multiple importers (no duplicate processing).

Transform is the conversion step applied per module: TypeScript becomes JavaScript, JSX becomes calls, modern syntax becomes whatever the target browsers understand. Vite uses esbuild for this because it's written in Go and is dramatically faster than JS based transformers like Babel; Rollup then does the graph aware bundling on the transformed output.

Chunking is the decision of how many output files to produce. Naively, everything could go into one file, but that means a visitor to downloads code that only needs. Rollup's chunk splitting groups entry specific code into per entry chunks and pulls modules that are genuinely shared across multiple entries into a common "shared" chunk. Vendor code from node modules is typically split out further since it changes far less often than your own code, separating it maximizes long term cache hits.

Emit is the final write: each chunk gets minified (whitespace and identifiers compressed) and content hashed, the filename  changes only when the file's content changes. This is what makes aggressive, effectively infinite browser caching safe: the browser can cache a hashed file forever because a content change always produces a new filename, forcing a fresh fetch only when needed. Vite also rewrites the HTML entry files so points at the correct hashed output names.

Walking through a concrete 3 page app makes the graph tangible: three entry points (home, about, contact), shared utilities (format.js used by home+about, api.js used by home+contact and itself importing axios, validate.js used only by contact), and one vendor module (axios). The bundler resolves each entry, discovers shared nodes only once, and ends with 7 nodes / 6 edges. Because format.js, api.js, and validate.js are each reachable from more than one entry (directly or transitively), they land in a shared chunk; axios becomes its own vendor chunk; each page gets an entry chunk with only its unique code. Five files total reach.

Key tools to know for this level: Vite (defineConfig, build.rollupOptions.input), Rollup (the underlying bundler doing resolution/chunking/emit), esbuild (the fast Go based transformer), / (a sunburst/treemap of the actual bundle, open whenever a bundle feels unexpectedly large), Chrome DevTools Network panel (verify chunking and caching, look for ), Sources panel (browse original source via source maps), and (serve locally to test the production build).

Prove it: Given a small multi entry app's import graph, hand trace the resolution order, identify which modules land in shared vs vendor vs per entry chunks, and predict the final file list emitted to.

Level 2, Dev server vs prod build.

Capability: Explain why and behave completely differently, and predict dev/prod divergence bugs.

Concepts in this level's cluster: native ESM serving, dependency pre bundling, HMR, tree shaking/code splitting/minification/hashing at build time, import.meta.env and dead code elimination, source map defaults per mode.

Teaching.

and are not the same tool running in two speeds, they do fundamentally different things to your code, and knowing why prevents a whole class of "works in dev, breaks in prod" bugs.

does not bundle your code at all. It serves your source over an HTTP server and relies on the fact that modern browsers (since 2018) support native ES modules, every import statement becomes a live HTTP request, and the browser itself resolves the module graph by requesting files as needed. Per request, Vite only does two lightweight things: transforms TS/JSX to plain JS on the fly via esbuild, and injects HMR (Hot Module Replacement) code so a changed module refreshes in the browser without a full page reload. Nothing is concatenated, minified, or hashed, so startup is near instant, work is deferred until a file is actually requested. The one exception: Vite does pre bundle third party node modules dependencies into single ESM files via esbuild, once, on first start, because many npm packages still ship CommonJS and serving 300 separate files for something like React would be slow.

hands control to Rollup, which reads your entry point, follows every import, and builds the complete module graph (same mechanism as Level 1), then: tree shakes (removes exports nothing imports), code splits (chunks for vendor vs app code, or per route lazy chunks), minifies (esbuild by default, or Terser), and hashes each output filename for cache busting. The output lands in, that's what you actually deploy.

Env modes matter here too: Vite injects variables accessible via import.meta.env. MODE/DEV/PROD differ between dev and build, and VITE prefixed vars are read from vs. The critical mechanism: in a production build, Rollup sees as a compile time constant, so any code behind becomes unreachable dead code and gets eliminated entirely. This is exactly how debug panels, verbose logging, and dev only mock APIs disappear from production, and it's also the single most common source of "it worked locally" surprises, because a feature that depends on dev only code silently vanishes in prod rather than erroring.

Six concrete phases where dev and build diverge: (1) server start, dev is instant, build takes seconds because Rollup walks the full graph; (2) module delivery, dev makes one HTTP request per file (visible as dozens of Network panel entries), build merges into a handful of chunks; (3) asset hashing, dev uses plain names with so it always fetches fresh, build appends content hashes so a CDN can set safely; (4) env vars, flipping DEV to false in build triggers dead code elimination of dev only branches; (5) minification, dev preserves names/whitespace for debuggability, build compresses to single letter identifiers; (6) source maps, dev always includes inline maps, build defaults to (set for Sentry compatible maps that aren't publicly exposed).

Tools: Vite (, to serve locally before deploying), Rollup (the prod mode bundler; reach for it directly for library builds with no HTML entry), esbuild (fast dev transforms and prod minification), import.meta.env (Vite's env injection API), Chrome DevTools Network/Sources panels (compare request waterfalls and source visibility between modes), / (treemap of the prod bundle), and (runs the full prod pipeline but reads, minified/optimized output pointed at a non prod backend).

Prove it: Take a snippet with an guarded block, and correctly predict whether it survives in a output, plus name which of the six phases (server start, delivery, hashing, env vars, minification, source maps) would reveal that in DevTools.

Level 3, Code splitting & tree shaking.

Capability: Deliberately shrink what ships: split code by route/demand, eliminate dead code, and diagnose why tree shaking silently fails.

Concepts in this level's cluster: static vs dynamic imports, React.lazy/Suspense, static analysis of ESM bindings, dead code elimination, the three tree shaking killers (CJS, missing, CJS tainted re exports), pure ESM barrels.

Teaching.

Two separate techniques shrink browser downloads, and it's worth keeping them conceptually distinct even though they're often discussed together.

Code splitting cuts the module graph at boundaries you choose. A static import at the top of a file always ends up bundled with its importer (or folded into a shared chunk). A dynamic tells the bundler: emit this as its own separate file, fetched on demand rather than upfront. is the React ergonomic wrapper, it pairs a dynamic import with a Suspense boundary so the UI can render a fallback while the chunk streams in. The payoff: your initial HTML+JS payload only contains what's needed for the first paint; each route's chunk is fetched only when the user actually navigates there. You can watch this happen literally in the Network tab, chunks arrive on demand, not at page load.

Tree shaking is a different mechanism: static analysis of import/export bindings to build a reachability graph, which exports does any entry point actually use?, and delete anything unreachable (dead code). This only works because ESM import/export bindings are resolvable at parse time, not runtime.

Three things defeat tree shaking, and this is the practically important part:
CommonJS (require/module.exports), require is a plain function call whose argument could theoretically be computed at runtime, so the bundler cannot statically prove what a given require loads. It has to assume "everything," and keeps the whole module.
Missing in package.json, without this flag, the bundler must conservatively assume every module might mutate globals, inject CSS, or otherwise do meaningful work purely by being imported (a "side effect"), so it can't safely drop an unused export.
Indirect re exports that pass through CJS at any point, even if your own code is pure ESM, if a barrel index.js inside a dependency uses require internally, that whole barrel becomes opaque to the bundler.

Importantly, pure ESM barrels are fine, is still statically traceable by Rollup/Vite, so a well authored ESM barrel doesn't defeat tree shaking; it's specifically the CJS boundary that does.

The demo makes the size delta visceral across four scenarios: a direct ESM import of one function ships 0.4 KB; a pure ESM barrel re export ships the same 0.4 KB (barrels aren't inherently bad); a CJS barrel that only exposes the same one function via require balloons to 4.8 KB because the bundler can't trace it and keeps everything, this is the exact scenario you hit when importing "one thing" from a big library and the bundle barely shrinks; and a package missing keeps everything even with pure ESM syntax, because the bundler can't prove there's nothing to lose by dropping it.

Tools: Vite (configure build.rollupOptions.output.manualChunks to override automatic chunk boundaries), Rollup (pioneered JS tree shaking; prefer it directly for library authoring since it emits cleaner ESM), /Suspense (React's code split component API), dynamic import (the native JS on demand loading mechanism, bundler agnostic), in package.json (the flag library authors must set so consumers actually benefit from tree shaking, omit it and every consumer pays for code they never call), Chrome DevTools Network panel (filter JS, check the Initiator column for the dynamic import call site) and Coverage panel (red/unused bytes = code splitting opportunities), / (treemap to find unexpectedly large modules or accidental CJS inclusion), bundlephobia.com (check a package's size/tree shakeability before installing it), and (precise byte level attribution of a bundle size regression to a specific source file).

Prove it: Given four import scenarios (ESM direct, ESM barrel, CJS barrel, missing ), predict which ones tree shake and which balloon, and name the specific mechanism defeating each failing case.

Level 4, CSS pipeline.

Capability: Choose between Tailwind, CSS Modules, and CSS in JS with real, defensible build time/runtime cost tradeoffs.

Concepts in this level's cluster: PostCSS/build time atomic CSS (Tailwind), scoped class name hashing (CSS Modules), runtime style serialization and injection (CSS in JS), the dynamic styles tradeoff, why the benchmark numbers look the way they do.

Teaching.

Three approaches solve the same problem, get CSS to the browser, but do the work at different points in time, and that timing is the whole story.

Tailwind runs as a PostCSS plugin at build time. It scans your source for class strings  and emits exactly those atomic rules into one CSS file, nothing unused ships. Bundle cost per component is near zero because classes like are written once and shared across every component using them. Runtime cost is zero: applying styles is just a string assignment, no JS object allocation. The real downside surfaces with dynamic styles, a color computed from a JS variable rather than a known class name is awkward; you fall back to inline styles or a CSS custom property.

CSS Modules is a build time transform performed by Vite/webpack. Each file is processed so every class name becomes a unique hash ( badge 1x2y3z); your JS imports a map object and reads styles.badge. The CSS ships as an ordinary static file. Bundle cost is one rule set per component (not shared across components the way Tailwind atoms are). Runtime cost is near zero, one property lookup per element, no serialization. The downside: each component owns its own scoped file, so sharing a utility across files requires a separate shared module rather than Tailwind's global atom reuse.

CSS in JS (emotion, styled components) accepts style objects or template literals at runtime. The library serializes them to a hash, checks whether that hash is already present in the document's tag, and injects a new rule only if not; the component's className becomes that hash. Bundle cost includes the library itself ( 12, 15 kB gzipped). Runtime cost is real: object allocation plus serialization on every render for every styled element, hash based caching deduplicates identical styles, but the serialization step still runs each time. The upside is genuine: truly dynamic styles (any JS expression becomes valid CSS) are natural here, which is the strongest reason CSS in JS persists despite its cost. The downside compounds at scale, in a list of 2,000 items, every render cycles the serializer, and React Server Components make this worse since runtime CSS in JS doesn't work server side without special streaming support.

Why the benchmark looks the way it does: rendering 2,000 badge nodes via raw DOM manipulation (matching what React's commit phase does under the hood), Tailwind wins because is a single string assignment, while CSS in JS's style assignment walks every property key, its cost scales with the number of CSS properties, not the number of elements, but that still adds up across many renders. The empirical finding: Tailwind and CSS Modules are within noise of each other (both zero runtime), while CSS in JS adds measurable overhead per render. The one place CSS in JS legitimately wins is dynamic styles, a value that isn't a known class; Tailwind/Modules force you to inline style or use a CSS custom property for that case, while CSS in JS handles it natively.

Tools: Vite/webpack (invoke PostCSS for Tailwind and the CSS Modules transform at build time), PostCSS (the transform pipeline Tailwind runs through, also where you'd add autoprefixer, nesting, custom media queries), Tailwind CSS (zero runtime, build time deduplicated utility CSS), CSS Modules (scoped class names via build time transform, no runtime library), emotion/styled components (runtime CSS in JS for genuinely dynamic styles), Rollup Bundle Analyzer/ (confirm unused Tailwind classes were purged, measure CSS in JS library size), Chrome DevTools Performance panel ("Recalculate Style" tasks reveal heavy CSS in JS render loops), Elements becomes Styles pane (inspect CSS Modules' hashed class names to confirm scoping), and (sub millisecond timing primitive for render cost benchmarks, preferred over ).

Prove it: Given a component that needs a runtime computed color, decide which of the three approaches to use and justify the choice using the bundle cost/runtime cost tradeoff table above.

Level 5, Source maps & polyfills.

Capability: Ship debuggable production errors without exposing source, and support old browsers without shipping unneeded polyfills.

Concepts in this level's cluster: source map modes (false/inline/true/hidden), the prod safe hidden pattern, with, browserslist as a bundle size decision.

Teaching.

Two invisible safety nets in a prod build, both about giving the right code to the right audience.

Source maps are a JSON file  that VLQ encodes a mapping from every character offset in the minified output back to a file, line, and column in the original source. There are four modes controlled by Vite's build.sourcemap key, each with a real tradeoff:

The prod safe pattern is: generate the map, upload it to your error tracker (Sentry, Datadog, Rollbar all support an upload step) in CI, and never deploy it to the public CDN. This gets you real stack traces in your error tracker without ever shipping readable source to the browser.

Polyfills are JS implementations of native features, shipped only to browsers that actually lack them. Three pieces work together: is the polyfill implementation library (you never import it manually); reads your browserslist target and, with set, automatically injects exactly the imports each file needs based on which APIs it actually calls; browserslist ( or the package.json browserslist field) is the query defining your target matrix, vs vs produce very different polyfill sets. The crucial detail is (not ): it scans your actual code and injects polyfills filtered to browsers that lack those specific APIs, a tighter browserslist target directly means fewer injected polyfills and a smaller bundle.

The demo's key insight, stated plainly: choosing as your browserslist target drops every polyfill in the demo set to zero overhead (all five APIs are already native in that target range); choosing adds all five back at roughly 9 KB. Every team's browser support policy is therefore a bundle size decision, not merely a feature support decision, supporting old browsers has a quantifiable byte cost that should be weighed deliberately, not assumed for free.

Tools: (the polyfill library), (transforms modern syntax and injects targeted polyfills; wired into Vite projects via ), (wires Babel + core js together and generates a / split for genuinely old browsers), Browserslist (the query language consumed by, Autoprefixer, and others), (enumerate exactly which real browser versions your current query matches), (the prod safe flag), (the CI step shipping files to Sentry for server side re symbolication), Chrome DevTools Sources panel (drag a file in to verify it was generated correctly) and Network panel (check whether appears at the bundle's tail, present means the map is public, absent means it's hidden), / (confirm expected polyfill entries appeared/disappeared after a browserslist change), and (attribute unexpected bundle size to specific source files).

Prove it: Given a target browserslist string and a list of modern APIs your code calls, predict which polyfills get injected and estimate the KB cost, then choose a source map mode and justify it against the "publicly exposed?" question.

Level 6, Bundler comparison.

Capability: Pick the right bundler for a given project's real constraints, not hype.

Concepts in this level's cluster: dev serving vs prod building as separate jobs, native ESM dev serving vs full bundling, module format differences across bundlers, and the decision axes (dev speed, prod optimization quality, config complexity, ecosystem size, HMR speed).

Teaching.

Six bundlers, Vite, webpack, esbuild, Rollup, Turbopack, Rspack, split cleanly along one axis: every bundler does two conceptually separate jobs, dev serving and prod building, and they've taken very different positions on each.

Dev serving, the old way (webpack): bundle all modules into one giant CJS file on disk, watch for changes, re bundle, push to the browser. This scales poorly because every change re touches the whole bundle. Vite's insight: the browser already understands ES modules natively, so in dev Vite skips bundling entirely and serves each module as its own file over HTTP; HMR only invalidates the changed module's boundary. Cold start drops from seconds to milliseconds, largely independent of project size. esbuild and Turbopack take a different tack, they still bundle, but in a language (Go / Rust) that is 10, 100 no faster than Node.js for CPU bound work, so even a full bundle completes in tens of milliseconds.

Prod building doesn't care about dev server speed, every byte reaching the user matters. Mature prod builds need: tree shaking (dead code elimination, requires static ESM, CJS require defeats it; Rollup invented this technique and Vite inherits it, webpack supports it too but CJS leakage is a common failure there), code splitting (lazy chunks so users only download what the current route needs, every mature bundler supports dynamic import), minification (Rollup defaults to terser, Vite defaults to esbuild for speed, webpack can use either, esbuild's own minifier is fastest), and chunk hashing (stable cache busting filenames, universal across bundlers).

Module formats differ meaningfully by bundler and by mode:

When to actually pick each: Vite for any new React/Vue/Svelte app or anything that isn't a legacy webpack codebase, best DX by a wide margin. webpack when you have an existing config with hundreds of plugins/loaders you can't replace, or you specifically need Module Federation v1. esbuild for building a library or CLI tool, or as the pre bundler/minifier embedded inside another build system (exactly how Vite uses it internally). Rollup for publishing an npm library, best tree shaking, cleanest ESM output, multiple format targets from one config. Turbopack if you're fully committed to Next.js and want the fastest HMR on large apps. Rspack if you have an existing webpack app and want 5, 10 no faster builds without rewriting your config.

The demo's decision framing uses five axes as the primary surface before any other metric: dev server speed, prod optimization quality, config complexity (lower = simpler), ecosystem size, and HMR speed. A bundle structure comparison for a representative medium React app shows total bundle size is comparable across bundlers, the real difference is chunk structure, not raw size (webpack/Rspack produce named vendor chunks, esbuild produces a single file with no splitting, Rollup produces content hashed filenames). Build timing comparisons are representative rather than exact, esbuild/Turbopack land in the tens to low hundreds of milliseconds, webpack sits at 8s+ cold, actual numbers depend on machine and project size. The underlying reason Rust/Go based tools (esbuild, Turbopack, Rspack's engine) pull ahead: the JS engine's GC and single thread ceiling constrain every webpack/Rollup build in ways Rust and Go simply don't have.

Tools: (rollup plugin visualizer treemap, find which dependency is eating your bundle and why tree shaking failed), (interactive zoomable treemap from a stats file produced with ), + (esbuild's input becomes output mapping, visualized at esbuild.github.io/analyze), (same concept for Rollup/Vite), Chrome DevTools Network panel + Coverage (Cmd+Shift+P becomes "Show Coverage", ground truth for what loads and how much is actually executed), (bundler agnostic byte attribution), bundlesize/ (CI tools that fail a build when a chunk exceeds a declared budget), /Next.js trace viewer ( traces compatible with Chrome's tracing UI), and (webpack compatible stats JSON, reuse ).

Prove it: Given a project's constraints (greenfield app vs. legacy webpack codebase vs. npm library vs. Next.js app committed to Turbopack), pick the correct bundler and justify it on at least two of the five axes.

Level 7, Rendering mode explorer.

Capability: Choose CSR, SSG, SSR, or Streaming SSR for a given page based on TTFB/LCP tradeoffs, not habit.

Concepts in this level's cluster: CSR, SSG, SSR, Streaming SSR, TTFB, LCP, and matching mode to content/personalization needs.

Teaching.

CSR, SSG, SSR, and Streaming SSR aren't competing religions, they're four different answers to when HTML is produced, who produces it, and what the browser receives first. The browser itself only cares about two measurable moments: TTFB (Time to First Byte), milliseconds until the browser receives the first byte of the response, and LCP (Largest Contentful Paint), milliseconds until the largest above the fold element is visible.

CSR (Client Side Rendering): the server sends nearly empty HTML, a and a tag. The browser must download, parse, and execute the entire JS bundle before anything paints. TTFB is low (the server does nothing), but LCP is high because all the work happens client side after that.

SSG (Static Site Generation): at deploy time, not request time, a build tool (Vite, Next.js, Astro) runs your component tree against pre fetched data and writes out files, pushed to a CDN. Every request hits the CDN edge and gets a complete HTML document in roughly 15ms, painting content almost immediately. The tradeoff: content is frozen as of build time.

SSR (Server Side Rendering): every request hits a Node server or edge worker, which fetches data, renders the component tree to an HTML string, and returns it. The browser gets complete HTML, which is great for LCP, but TTFB is dominated by the server's slowest data fetch, because the server must finish rendering everything before sending byte one.

Streaming SSR: React 18's renderToPipeableStream plus Next.js App Router's boundaries split the response. The server flushes the shell (nav, layout, above the fold content) immediately, then streams each Suspense boundary's content as its data resolves. The browser paints the shell in roughly 60ms; slow sections arrive later without blocking the initial paint. React injects a small script that swaps placeholders for real content as it streams in.

Concretely: for CSR the gap between TTFB and LCP is huge because JS must fully execute before paint; for SSG/SSR, the HTML already contains content so parsing alone closes most of that gap.

When each wins: CSR, dashboards, admin tools, anything behind auth where SEO doesn't matter and personalization is the norm. SSG, marketing pages, blogs, docs: content changes infrequently and a global CDN matters most. SSR, personalized pages (user dashboards, search results) that need both fresh data and good SEO. Streaming, any SSR page where one slow query shouldn't block the whole page from loading.

The demo's four panels each show: a mode description; simulated TTFB/LCP badges reflecting realistic relative costs (SSG fastest TTFB, SSR highest TTFB, CSR highest LCP); a pros/cons list; an HTML preview showing the actual document shape the browser receives (CSR: empty shell; SSG/SSR: fully populated; Streaming: shell plus a Suspense placeholder React later replaces); and a loading timeline color coded by phase (network/server/parse/render/interactive) making the TTFB becomes LCP gap visually concrete, CSR shows a long parse+execute phase, SSG shows TTFB and LCP nearly adjacent. An all modes LCP bar chart confirms SSG wins and CSR is worst, purely from JS execution time.

Tools: React (useState, useEffect, mode selection, animation gating, cleanup), Framer Motion (motion, AnimatePresence, bar growth, timeline entry, panel transitions without hand rolled requestAnimationFrame), Chrome DevTools Network panel (filter Doc for TTFB on the first HTML document, JS for bundle download time contributing to CSR's LCP gap), Performance panel (record a page load, look for the green LCP marker, the gap from the first network bar to that marker is exactly what this level models), Lighthouse (measured TTFB/LCP plus an Opportunities section for which rendering mode change would help most), WebPageTest (multi step waterfall; Start Render and LCP rows map directly to the timeline dots), + (see which pages render as static/server/edge streamed), and React DevTools Profiler (hydration cost after SSG/SSR, useful when Time to Interactive is high despite good LCP).

Prove it: Given a page description (e.g. "personalized user dashboard with one slow API call" or "marketing landing page"), pick the correct rendering mode and justify it using the TTFB/LCP tradeoff, not just intuition.

Level 8, Custom plugins & module federation.

Capability: Write bundler plugins that reshape the module graph at each stage, and design micro frontend architectures that share code at runtime.

Concepts in this level's cluster: the Rollup/Vite plugin hook pipeline (resolveId, load, transform, renderChunk, generateBundle), Vite specific hooks, module federation's build time manifest and runtime shared dependency negotiation, and the tree shaking failure modes revisited in a plugin context.

Teaching.

A bundler is a programmable compiler. Plugins are workstations along the assembly line, each inspects a part (module), modifies it, or swaps it for something else before passing it along. Rollup (and Vite, which wraps Rollup for production) processes every module through hooks called in a fixed order, called for every import specifier. Returning a custom id (often prefixed for virtual modules) intercepts the specifier before the filesystem resolver runs., if resolveId returned a custom id, this hook supplies the actual source code, the mechanism for generating virtual modules (SVG sprites, icon sets, env var injections) that don't exist as real files., called with every loaded module's source; returns new code (and optionally a source map). This is the hook Babel/TypeScript/PostCSS style plugins implement., called once per output chunk after modules are bundled together, for banners, license comments, chunk level minification passes, security audits., called with the complete output bundle map; used to emit extra assets, e.g.

Vite plugins use this same hook API plus a few Vite specific ones: configureServer (add dev server middleware), handleHotUpdate (custom HMR logic), and config/configResolved (mutate the resolved config before it's frozen).

Module federation, pioneered by webpack 5 and available for Vite/Rollup via, solves the micro frontend build problem: each team deploys independently, but all their apps render inside one shell. At build time, a "remote" app emits a remoteEntry.js manifest alongside its chunks, describing what it exposes (e.g. mapped to a specific chunk file) and what it considers shared (e.g., ). At runtime, the host fetches each remote's remoteEntry.js (that URL is configured at build time, not import time), negotiates shared dependencies (if is already loaded, remotes skip loading their own copy), and lazily loads exposed modules on demand, exactly like a dynamic import, but resolving to a remote chunk rather than a local file. The critical insight: the connection between host and remote is a URL, not a static import, a remote can redeploy independently and the host picks up the new version without a rebuild of its own.

Tree shaking's failure modes reappear here in a plugin authoring context, worth restating precisely: (1) CJS modules defeat static analysis because require is dynamic, mark pure ESM packages with or; (2) (the default) forces the bundler to assume every module might have observable side effects and keep it even unused, unless package.json explicitly says; (3) barrel files  are often fine with set, but they still force the bundler to pull in the barrel module itself, making dead code elimination harder to reason about, importing directly from the leaf file is the cleanest fix.

Walking the demo's three panels reinforces the mechanics: the Plugin Pipeline tab steps through the five hooks in order, showing what each receives and returns, resolveId maps a specifier to a virtual prefixed id, load synthesizes source for that virtual id (no real file backs it), transform rewrites source before bundling. The Module Federation tab steps through four lifecycle phases (build, remote entry load, shared dep negotiation, lazy render), phase 3, shared dependency negotiation, is a genuinely three way conversation among host and remotes simultaneously. The Tree Shaking Debug tab shows a barrel import codebase progressing from "everything included" becomes "Rollup traces reachability" becomes fixing (drops side effect free unused modules) becomes fixing the barrel with direct imports (drops the barrel and everything unreachable through it, the cleanest outcome).

Tools: Rollup (the plugin API foundation, resolveId/load/transform/renderChunk/generateBundle, reach for it directly for library builds or custom chunk strategies), Vite (adds configureServer/handleHotUpdate for dev server middleware and HMR), (implements module federation for Vite/Rollup, configure exposes, remotes, shared in vite.config.ts), (treemap, use immediately when a bundle is larger than expected), (resolves npm packages from node modules in standalone Rollup; configure to skip CJS packages that would defeat tree shaking), / (webpack side equivalents), Chrome DevTools Network panel + Coverage tab (execution percentage per loaded file, the gap is your tree shaking opportunity), Sources panel (step through prod equivalent code with source maps when a bug can't reproduce locally), (incremental rebuild on file change; add for an ESM config in a CJS project), (preview which Turborepo tasks would run and which are cache hits), (visualize the Nx project dependency graph to audit module boundaries and catch cycles), and the flag (esbuild) / stats.json (webpack) (machine readable bundle metadata for offline analysis or CI size budget assertions).

Prove it: Write out (in prose or pseudocode) the sequence of Rollup hooks that would fire for a plugin that injects a virtual module, and separately, diagram the three phase runtime negotiation that happens when a host app loads a remote exposing a shared React dependency.

Level 9, Shared config presets.

Capability: Design an org wide build platform: shared config presets, remote build caching, and CI performance budget gates.

Concepts in this level's cluster: shared config presets by package type (util/lib/app), remote build cache keyed by content hash, performance budget gates as hard CI failures, topological build ordering.

Teaching.

At org scale, a build system needs three things every team agrees on: shared presets so every package builds the right way, a remote cache so unchanged packages are never rebuilt, and a size budget gate so CI blocks a merge the instant a bundle crosses its limit.

Shared config presets: in a real monorepo (Turbo/Nx/Vite), each package's vite.config.ts (or rollup.config.js) is often 90% identical boilerplate. Instead of repeating it, a platform team publishes a package exporting presets per package type, util (tiny utilities imported by everything: target esnext since browsers handle it fine, no minification since callers will tree shake, no source maps since there's nothing meaningful to debug in a 5 line helper), lib (reusable component libraries: dual output so both bundlers and CJS environments can consume it, type declarations, minified and source mapped so downstream consumers get debuggable symbols), and app (deployed applications: iife + code splitting for direct browser consumption, minified, so maps get uploaded to Sentry rather than shipped to the browser, locked to es2019 for the legacy browser tail). Every package's config collapses to three lines.

Remote build cache: a key becomes value store where the key is a hash of (source files + dependencies' hashes + build config hash), identical inputs always produce the identical key, and the value is the compiled artifact (JS bundle, type declarations, source maps). Before running tsc or Rollup for a package, the orchestrator (Turbo, Nx, Bazel) checks the remote store first. A cache hit restores the artifact in milliseconds and unblocks dependent packages; a cache miss triggers a normal build, then writes the result back to the store for next time. In a large org, a PR touching a single package can skip rebuilding the untouched 95% of the monorepo.

Perf budget gate: after each non cached build, the orchestrator checks. Budgets live in a shared config file checked into the repo. Exceeding a budget is a hard build error that blocks the CI job and therefore the PR merge, never silently ignored. Two legitimate outcomes: the developer splits the bundle further (code split, move a dependency to peerDependencies, drop an unused library), or deliberately raises the budget through a reviewable config change that leaves an audit trail.

The demo simulates a five package monorepo where each package depends on the previous one, and the pipeline always runs in topological order, no package builds before its dependencies are ready. Toggling a package's cache badge lets you compare a cache hit ( 120ms restore) against a full build (400, 900ms) and see the total pipeline time difference. Running the pipeline walks that topological order, restoring cached packages instantly and logging, or building from scratch and then checking the size budget, dashboard is intentionally set over budget (95kb vs. 90kb) when built fresh, and the pipeline logs and halts exactly as CI would. The preset inspector panel shows the exact config options a given preset (util/lib/app) injects for any package badge you click, the concrete proof that every package of a given type gets identical defaults. And critically: unchecking utils's cache forces it to rebuild first (its hash changed), which invalidates every downstream cache, and rebuild too, because their cache keys include utils' output hash. This is the mechanism by which cache invalidation correctly cascades through a dependency graph rather than silently serving stale downstream artifacts.

Tools: Turborepo ( walks the dependency graph topologically, checks local/remote cache, Vercel hosted or self hosted, and parallelizes independent tasks; good default for a zero config remote cache atop an existing npm/yarn workspace), Nx (richer orchestrator with a project graph, affected command analysis via, code generators, cloud remote cache, better when you want tighter scaffolding and module boundary enforcement for large repos), Vite (a shared vite.config.ts factory function is the standard preset pattern; in library mode for live component library iteration), Rollup (fine grained output.format control, esm/cjs/iife, for library packages, or custom plugins), bundlesize/bundlewatch/ (compare a bundle file's size against a config threshold, exit non zero if exceeded, drop in as a postbuild script or CI step; can additionally simulate real gzip/brotli download time), (run after a failed budget gate to find the offending dependency), (same idea for legacy webpack migrations), Chrome DevTools Network panel (filter JS, sort by size, look for uncompressed large first party bundles), (works with any bundler's maps, useful when the visualizer isn't available, e.g. hidden CRA maps uploaded elsewhere), TURBO TOKEN/TURBO TEAM (env vars connecting to Vercel's hosted remote cache, set as CI secrets, locally, so a colleague building the same commit pulls from the shared store instead of rebuilding), and (given a base and head SHA, computes which packages changed transitively and runs tasks only for those, the core CI optimization letting a one library PR skip rebuilding every unrelated app).

Prove it: Given the five package dependency chain and a change to utils, predict exactly which downstream packages must rebuild (not just restore from cache) and why, tracing the cache key mechanism.

Level 10, Islands & partial hydration.

Capability: Architect pages that ship near zero JS by default and hydrate only the interactive parts, only when needed.

Concepts in this level's cluster: static HTML as the default, islands and hydration directives (///), why this shrinks JS payload versus full hydration, resumability (Qwik), and meta framework selection by content to interactivity ratio.

Teaching.

Picture a newspaper: ninety percent of it is ink on paper needing no batteries, but the crossword needs to react to your pen. Islands architecture applies that split to the web: articles, headers, footers ship as pure HTML with no JavaScript required, while a search box, a like button, a video player are islands, small pools of interactivity floating in a static sea. The premise is that JavaScript is not free: shipping 200kB of JS for a page where only one button does anything means the browser must parse, compile, and execute that code before the page becomes usable at all. Islands architecture asks whether you can ship exactly the JS each interactive widget needs, and defer even that until the widget is actually needed.

Static HTML as default: a build time rendering step (Astro, Eleventy, Qwik City) renders every component to plain HTML strings, which reach the browser as the HTTP response, fully readable before any JS executes. Static regions are never hydrated; no JS file is ever fetched for them at all.

Islands: hydration on demand. An island is a component annotated with a hydration strategy. The build emits a separate JS bundle per island, and the browser downloads/executes that bundle only when the strategy's condition fires:

Why this matters for JS payload: a traditional React SPA ships every component's JS upfront and hydrates + reconciles the entire tree over server rendered HTML (full hydration), regardless of whether most of that tree is static. Islands skip that reconciliation for static regions entirely, the HTML is already correct, so there's nothing to reconcile there. Only islands' bundles ever reach the client, and only when their strategy actually fires.

Resumability (Qwik's variant) takes this further: instead of shipping JS that re runs component code client side to hydrate, Qwik serializes the app's execution state into the HTML (via qwikloader). On interaction, it deserializes exactly the closure it needs, no upfront JS execution at all. The framing distinction matters: the app resumes where the server left off, rather than restarting from scratch client side the way hydration does.

Meta framework selection at the org level is fundamentally about matching architecture to your content to interactivity ratio: heavy interactivity everywhere (dashboards, editors) is genuinely simpler as a full SPA (e.g. Next.js with client components), islands add complexity you don't need if almost everything is interactive anyway. Mostly content with islands of interactivity (marketing, docs, e commerce product pages) is where Astro or a partial hydration Vite setup wins on INP and LCP. An extreme zero JS by default target points to Qwik's resumability model. Streaming + edge delivery without an islands split is what Next.js App Router, Remix, or Nuxt with React Server Components offer instead, per component streaming without the islands packaging.

The demo simulates a real product page split into static regions (dashed borders, badge, never hydrate) and interactive islands, each carrying a JS bundle size, a hydration strategy selector, and a live/static badge. Simulating a page load runs a synthetic timeline, islands hydrate immediately, islands hydrate as viewport scroll is detected, islands hydrate on the simulated idle callback, islands hydrate on a simulated first click. Watching the JS budget meter climb makes the tradeoff tangible: if every island is assigned, the meter stays near zero for the first two seconds, real page load performance. Setting the two largest bundles (a 64kB analytics chart, a 48kB hero carousel) to or means the page delivers nearly complete HTML in under 100ms while 112kB of JS never loads until the browser has spare time or the user actually acts. The most common real world mistake the demo makes concrete: on a below the fold widget forces the browser to download and parse that bundle during the critical path, put every island on and watch the full 190kB land at, defeating the entire point of the architecture.

Tools: Astro (the canonical islands framework, the directives above; reach for it building content heavy sites where most regions are static), Qwik/Qwik City (resumability, serializes execution state into HTML so no JS executes upfront; use when you need near zero interaction to first byte on any component), Vite (the underlying build tool powering Astro and many islands setups; hand roll islands in a plain Vite project with import + IntersectionObserver), Rollup/esbuild (the bundlers under Vite emitting the per island code split chunks that hydration strategies load on demand), IntersectionObserver (the browser API behind, use directly for a custom hydration trigger), requestIdleCallback (the browser API behind, schedule low priority hydration work without blocking user input), Chrome DevTools Network panel (filter JS, watch which island bundles load and when, the waterfall shows exactly how deferred hydration shifts load timing), Performance panel (look for "Parse HTML" completing early, then isolated "Evaluate Script" tasks per island as it hydrates, confirms the architecture is actually working), Lighthouse (measures LCP and INP, a well tuned islands page should show low LCP since HTML arrives fully formed, and low INP since non visible widget JS never blocks the main thread during scroll), (static type checker for Astro components, run in CI to catch misconfigured directives before they ship), and Bundle analyzer/ (visualize per island bundle sizes to find islands that are too large and should be split further or deferred more aggressively).

Prove it: Given a product page's component list with JS sizes (e.g. header, footer, analytics chart, hero carousel, like button), assign a hydration strategy to each and calculate the total JS loaded at versus the total loaded by; then identify the one assignment that would be a mistake.

Glossary.
Module graph, the directed graph of files (nodes) connected by import statements (edges), built by walking recursively from entry points.
Entry point, the file(s) a bundler starts building the graph from (e.g. main.tsx, or multiple HTML pages).
Resolution, converting an import specifier into a real file path on disk (or into node modules).
Transform, per module conversion (TS becomes JS, JSX becomes React.createElement, modern syntax becomes target syntax).
Chunking, deciding how many output files to emit and which modules land in which one (per entry, shared, vendor).
Content hash, a filename hash derived from file content, enabling long lived browser caching that busts only on real changes.
HMR (Hot Module Replacement), updating a changed module in the running browser app without a full page reload.
Dependency pre bundling, Vite's one time conversion of node modules packages (often CJS) into single ESM files for fast dev serving.
import.meta.env, Vite's injected environment variable API, differing between dev and build modes; used for build time dead code elimination.
Dead code elimination, removing code proven unreachable at build time (e.g. an branch in a prod build).
Tree shaking, removing exported symbols nothing imports, based on static analysis of ESM bindings.
Code splitting, cutting the module graph into separate chunks fetched on demand (typically via dynamic import)., a package.json flag telling the bundler no module in the package does meaningful work purely by being imported, enabling safe tree shaking.
Barrel file, an index.js/index.ts that re exports from multiple files; safe for tree shaking only if pure ESM all the way through.
Source map, a file mapping minified/compiled output positions back to original source locations.
hidden source maps, generated but not linked from the bundle; uploaded privately to an error tracker instead of served publicly.
Polyfill, a JS implementation of a native feature shipped only to browsers lacking it., the polyfill implementation library used by Babel's preset env.
Browserslist, the query language/config defining a project's target browser matrix, consumed by multiple tools (Babel, Autoprefixer)., a Babel preset env setting that injects only the polyfills actually used by your code, filtered to browsers lacking them.
CSR / SSG / SSR / Streaming SSR, Client Side Rendering, Static Site Generation, Server Side Rendering, and streamed SSR with Suspense boundaries, four different answers to when/where HTML is produced.
TTFB (Time to First Byte), time from request to the first byte of the response.
LCP (Largest Contentful Paint), time until the largest above the fold element is visible.
Plugin hook, a named extension point in the Rollup/Vite build pipeline (resolveId, load, transform, renderChunk, generateBundle).
Virtual module, a module with no real file on disk, synthesized by a plugin's resolveId/load hooks (often prefixed).
Module federation, a runtime architecture where independently built/deployed apps expose and consume modules across a network boundary, negotiating shared dependencies at runtime.
Remote entry (remoteEntry.js), the build time manifest a module federation "remote" emits describing what it exposes and shares.
Remote build cache, a key becomes value store, keyed by a content+config hash, letting unchanged packages restore instantly instead of rebuilding.
Performance budget gate, a CI check that hard fails a build when bundle size exceeds a configured limit.
Topological build order, building packages in dependency order so nothing builds before its dependencies are ready.
Island, an isolated interactive component in an otherwise static page, hydrated independently of the rest of the page.
Hydration directive (///), the condition controlling when an island's JS bundle downloads and executes.
Resumability, Qwik's model of serializing execution state into HTML so the client resumes exactly the needed closure on interaction, without re running upfront hydration JS.


Part 5. Module Graph Explorer.

Module graph explorer.
A bundler is just a graph algorithm: starting from your entry points, it follows every import, builds a map of every file your app needs, transforms them, and emits one or more optimised output files.

Intuition.

Imagine you're packing for a trip. You start from your suitcase (the entry point) and think: "I need a shirt. The shirt needs buttons. Buttons come from a shared bag." You write everything down in a list, that list is the module graph. Once you have the complete list you fold everything together, discard what you didn't pack, and zip the bag (the bundle).

A bundler does exactly this, but for JavaScript files. It starts from one or more HTML files (your pages), reads every import it finds, chases each import to its own file, repeats recursively until no new files appear, and then emits the result. The graph is an acyclic directed graph: nodes are files, edges are import statements.

What's actually happening.

Entry points are the roots of the graph. In a Vite multi page app you list them in vite.config.ts under build.rollupOptions.input. Vite passes them to Rollup, its underlying bundler, at build time.

Resolution is the bundler reading each file, parsing its import / require statements, and resolving specifiers to real file paths on disk. becomes. Third party imports like are resolved inside.

Transform is the conversion step: TypeScript becomes JavaScript, JSX becomes calls, modern syntax becomes syntax the target browsers understand. Vite uses esbuild here for speed (Go native), then hands the result to Rollup for the graph aware bundling step.

Chunking is the bundler deciding how many output files to produce. Naive bundling would put everything in one file, but that means a visitor to downloads code only needed by. Rollup's chunk splitting algorithm groups entry specific code into per entry chunks and pulls genuinely shared modules into a common "shared" chunk. Vendor code (third party node modules) is typically split further so it can be cached separately (it changes rarely).

Emit is the final write: each chunk is minified (whitespace and variable names compressed), content hashed (, the hash changes only when the file content changes, enabling infinite browser caching), and written to. Vite also rewrites the HTML files to point at the correct hashed filenames.

Walkthrough.

This PoC walks through a realistic three page Vite app step by step. The app has:
3 entry points, home.js, about.js, contact.js
3 shared utilities, format.js (imported by home + about), api.js (imported by home + contact, which itself imports axios), validate.js (contact only)
1 vendor module, axios from

Stepping through the build reveals:
Config phase, Vite reads vite.config.ts and hands the three entry points to Rollup.
Resolve: home.js, Parser finds and. Both are queued. The graph now has three nodes.
Resolve: format.js + api.js, api.js imports axios, adding the vendor node. format.js has no imports, it's a leaf node.
Resolve: about.js, Imports format.js, already in the graph. No duplicate processing.
Resolve: contact.js, Imports api.js (already present) and validate.js (new node). Graph is complete: 7 nodes, 6 edges.
Transform, Every module is converted to plain JS targeting the configured browserslist.
Bundle, Rollup's chunk algorithm sees that format.js, api.js, and validate.js are each imported by more than one entry (or by a module that is). They're pulled into a shared chunk. axios is a vendor chunk. Each page gets its own entry chunk containing only that page's unique code.
Emit, Five files written to, all minified and hashed. The total is smaller than the sum of raw sources because minification strips whitespace and renames local variables.

The module graph cards dim until the bundler discovers them, and lit cards with a ring are actively being processed. The output panel populates only when chunks are finalized, exactly when it would in a real build.

Tools.
Vite, the build tool this PoC demonstrates; its defineConfig and build.rollupOptions.input are the two knobs you reach for in a multi page setup. Use it for any greenfield frontend project; start a build with.
Rollup, Vite's underlying bundler for production; handles resolution, chunk splitting, and emit. Reach for Rollup's config directly when you need fine grained chunk control or a custom plugin.
esbuild, the transformer Vite uses in dev and transform phases; written in Go, orders of magnitude faster than Babel for the TS becomes JS step. You interact with it indirectly through Vite, but know it's there when you're diagnosing transform performance., reruns the full build on every file save; useful for library builds where you want to verify the output files, not just the dev server.
(or ), generates a sunburst / treemap of your bundle by chunk and module. Open after the build to see which modules are largest and whether shared chunks are splitting correctly. Use this whenever a bundle feels unexpectedly large.
Chrome DevTools becomes Network panel, after opening a built app, check which files load, their sizes, and whether the browser returns on second load (content hashes working). Essential for confirming that chunking is actually saving bandwidth.
Chrome DevTools becomes Sources panel becomes "Page" tree, lets you browse the original source via source maps; shows you exactly which source file each line of the bundle came from., serves the folder locally so you can test the production build before deploying; bypasses the dev server entirely.


Part 6. Dev Vs Prod Build.

Dev server vs prod build.
and look like the same tool but do fundamentally different things to your code, understanding why prevents a whole class of "works in dev, breaks in prod" bugs.

Intuition.

Think of a chef who runs a test kitchen during development and a commercial factory for production.

In the test kitchen  everything is made to order: a diner asks for a dish, the kitchen preps exactly that dish, right now. Nothing is batch prepared in advance. Startup is instant; any change to a recipe takes effect on the very next order.

In the factory  everything is optimised for shipping at scale: ingredients are consolidated, redundant steps are cut, every container gets a unique batch number for traceability, and the final product is wrapped tight to survive transit. It takes longer to set up, but the output is fast and efficient at the destination.

What's actually happening.

vite dev, native ESM served directly.

When you run, Vite starts an HTTP server but does not bundle your code. Instead it relies on native ES modules, a feature modern browsers have had since 2018. Every import statement in your source files becomes a live HTTP request. The browser resolves the module graph itself, requesting each file as needed.

Vite does two lightweight things per request:
Transforms TypeScript/JSX to plain JS on the fly (using esbuild, which is extremely fast).
Injects HMR (Hot Module Replacement) code so changed modules refresh in the browser without a full reload.

Nothing is concatenated, minified, or hashed. Startup is near instant because the work is deferred until a file is actually requested.

Pre bundling exception: Vite does pre bundle third party dependencies (your node modules) into single ESM files using esbuild. This is because many npm packages still use CommonJS, and shipping 300 files for React would slow the browser down. This happens once on first start and is cached.

vite build, Rollup bundles everything.

When you run, Vite hands control to Rollup, a module bundler that reads your entry point (index.html becomes main.tsx), follows every import, and builds a complete dependency graph. Rollup then:
Tree shakes, removes any exported symbol that nothing in your app imports.
Code splits, breaks the graph into chunks (e.g. vendor libs vs your code, or per route lazy chunks).
Minifies, esbuild (default) or Terser compress every identifier and strip whitespace.
Hashes, each output file gets a content hash in its name  so browsers can cache it forever and only bust the cache when content actually changes.

Output lands in. That folder is what you deploy, a static file server, CDN, or S3 bucket.

Env modes and import.meta.env.

Vite injects a set of variables into every file at build time. In the browser you access them via import.meta.env:

In a production build Rollup sees as a constant. Any code guarded by is dead code and gets removed entirely, so debug panels, verbose logging, and development only mock APIs never ship.

Walkthrough.

The PoC steps through six phases that differ between the two modes. Use the mode toggle to switch between and and see both answers for each phase.

Phase 1, Server start. Dev starts instantly; build takes seconds because Rollup must walk the full graph.

Phase 2, Module delivery. In dev, the browser makes one HTTP request per file. Open the Network panel in DevTools on a real Vite dev server and you'll see dozens of requests, App.tsx, Button.tsx, utils.ts, each served individually. In build, Rollup merges them into a handful of chunks.

Phase 3, Asset hashing. Dev uses plain names so the dev server's always fetches fresh. Build appends a content hash so CDN is safe, a hash mismatch forces a fresh fetch.

Phase 4, Env vars. Switch to on this phase and watch import.meta.env.DEV flip to false, with the note that Rollup will eliminate any code branch that depends on it. This is the most common source of "works in dev, breaks in prod" surprises, a console.log or mock API that only exists because it was behind.

Phase 5, Minification. Dev preserves names and whitespace for debuggability. Build compresses identifiers to single letters and drops all whitespace.

Phase 6, Source maps. Dev always includes inline source maps so DevTools shows your TypeScript. Build ships with by default; set to get Sentry compatible maps without exposing them publicly.

The accordion in the left panel lets you click any phase directly to compare both answers side by side.

Tools.
Vite, the build tool this PoC models; runs the dev server, triggers the Rollup pipeline. Use to serve the folder locally and verify the prod build before deploying.
Rollup, the module bundler Vite uses under the hood for production; it does the tree shaking, code splitting, and chunk assembly. Reach for Rollup directly when you need a library build (no HTML entry).
esbuild, the Go based JS/TS transformer Vite uses for both on the fly dev transforms and production minification; responsible for Vite's fast cold starts.
import.meta.env, Vite's env injection API; use VITE prefixed variables in, to inject values that are baked in at build time (not fetched at runtime).
Chrome DevTools becomes Network panel, in dev mode, watch individual module requests come in; note the waterfall of ESM imports. In prod (served via ), compare: far fewer requests, hashed filenames, larger individual files.
Chrome DevTools becomes Sources panel, in dev, every original file is navigable thanks to inline source maps. In prod with, you see minified output; with maps, Sentry can symbolicate crash reports server side.
(or ), generates an interactive treemap of your production bundle; use it to spot which dependencies dominate your output and whether tree shaking is working., runs the production build pipeline but reads; useful for build artefacts that target a non production backend while still being minified and optimised.


Part 7. Code Splitting Tree Shaking.

Code splitting & tree shaking.
Two bundler techniques that shrink what the browser downloads: code splitting sends only the code needed right now, and tree shaking removes dead code that is never called, but tree shaking has landmines.

Intuition.

Code splitting is like a city library that keeps popular books on the ground floor and rare ones upstairs. You only climb the stairs when you actually need a rare book, nobody carries the whole library in from the parking lot just to read one chapter.

Tree shaking is like buying a Lego set and throwing away the pieces you did not use. The box (your utils library) contained 200 bricks; you only built a car that needed 12. Shaking out the unused 188 bricks means your finished model is lighter. But here is the trick: if the instruction manual is written in a language the factory (bundler) cannot read statically, CommonJS's require is exactly that, it plays it safe and keeps all 200 bricks, even if you only needed 12.

What's actually happening.

Code splitting.

A bundler starts from an entry point and builds a module graph, every file imported by every file, recursively. Without splitting, it emits one giant JS file. Code splitting tells the bundler to cut that graph at boundaries you specify:
Static import at the top of a file becomes always ends up in the same chunk as the importer (or in a shared chunk).
Dynamic becomes the bundler emits Dashboard as its own file, fetched on demand by the browser.
wraps a dynamic import in a React friendly Suspense boundary so the UI can render a fallback while the chunk loads.

The result: your initial HTML+JS payload is small. Each route's chunk is only fetched when the user navigates there. The browser's network tab shows each chunk arriving on demand, that is what "network panel proof" means.

Tree shaking.

Tree shaking relies on static analysis of import / export statements. Because ESM syntax is resolved at parse time (not at runtime), the bundler can build a reachability graph: which exports are actually used by any entry? Unused exports are dead code and are eliminated.

Three things defeat tree shaking:
CommonJS (require / module.exports), require is a function call; which module it loads can only be known at runtime. The bundler cannot statically trace it, so it keeps everything.
A missing in package.json, without this flag, the bundler must assume every module might mutate globals, inject CSS, or do other work on import. It keeps it all to avoid breaking those side effects.
Indirect re exports that pass through CJS at any point, even if your code is pure ESM, if a barrel index.js in a dependency uses require, the whole barrel is opaque.

Pure ESM barrels  are tree shakeable, Rollup and Vite trace re exports statically.

Walkthrough.

The demo has two panels.

Code splitting panel.

Click a route button (, ). Each simulates navigating to a React component wrapped in. Watch the network panel columns:
main bundle is marked "loaded on page start", it was fetched when the app first loaded.
The route chunk starts with a zero width bar. When you navigate, Suspense shows a fallback while the chunk is "fetching", then the bar fills green and the route renders.
Routes you have not visited still show an empty bar and "not yet fetched", proving the initial load never included them.
The "Loaded so far / total" counter shows how much bandwidth the lazy approach saved on initial load.

Tree shaking panel.

Pick any of the four scenarios to see what ends up in the bundle:
ESM direct import, bundler traces formatDate only; the other four functions are eliminated. Bundle: 0.4 KB.
ESM barrel, a pure ESM re export barrel is still statically traceable. Same result: 0.4 KB.
CJS barrel, the barrel uses require. The bundler cannot trace it. All five functions are included: 4.8 KB. This is the scenario you hit when you and notice the bundle barely shrinks.
Missing, even with ESM, the absent flag causes the bundler to treat every module as potentially side effectful. Everything is kept.

The bundle size bar changes colour (green = tree shaken, red = defeated) and width to make the size delta visceral.

Edge cases to notice.
Navigating to the same route twice does not re fetch, the chunk is cached by the browser (and by the module registry). The bar stays full.
"Reset" clears the loaded state to replay the waterfall from scratch.
In a real Vite build, generates a treemap you can open in a browser  to inspect exactly which modules landed in which chunk, the visual equivalent of this panel.

Tools.
Vite, the bundler behind this PoC. Uses Rollup under the hood for prod builds. Configure build.rollupOptions.output.manualChunks to override automatic chunk boundaries. Use when: you need fast HMR in dev and a Rollup quality prod bundle.
Rollup, the underlying bundler Vite delegates to for production. Pioneered tree shaking for JS. Use directly when: you are authoring a library (not an app), because it emits cleaner ESM output.
+ Suspense, the React API for code split components. lazy wraps a dynamic import call; Suspense provides the loading fallback. Use when: a component is large or route specific and should not inflate the initial bundle.
dynamic import, the native JS mechanism for on demand module loading. Works in any bundler. The bundler detects it at build time and emits a separate chunk. Use when: you want to defer any large module (a chart library, a rich text editor, a PDF renderer).
in package.json, tells the bundler that no module in this package runs code on import. Required for library authors to enable tree shaking in consumer apps. Use when: you publish a utility library; if omitted, consumers pay for code they never call.
Chrome DevTools becomes Network panel, filter by "JS" to see each chunk file arrive on demand; its "Initiator" column shows the dynamic import call. Use it to verify that route splitting is actually working in production.
Chrome DevTools becomes Coverage panel, shows the percentage of each JS file actually executed. Red (unused) bytes in your main bundle are code splitting opportunities. Use it to find the highest value splits.
/, generates an interactive treemap of your bundle. Use it to find unexpectedly large modules, accidental CJS inclusions, and duplicated dependencies across chunks.
bundlephobia.com, checks a npm package's size and whether it is tree shakeable before you install it. Use it when evaluating a new dependency., given a source map, breaks down exactly which source file contributed how many bytes to a bundle. More precise than treemaps when debugging a specific bundle size regression.


Part 8. Css Pipeline.

CSS pipeline.
Three ways to style the same component, Tailwind, CSS Modules, and runtime CSS in JS, and exactly what each one costs you at build time and at render time.

Intuition.

Imagine a restaurant where every dish needs a sauce. Three cooks have different strategies:
Tailwind is the prep cook who makes every sauce on Sunday and labels the containers. On dinner service, the chef just reaches for "emerald glaze, jar 4." No cooking at runtime, the work is already done.
CSS Modules is the sous chef who writes each sauce recipe on a card that lives with that dish's recipe file. The sauce is still made ahead of service, but it's stored per dish rather than in a shared pantry.
CSS in JS is the line cook who mixes sauce fresh every single time a plate is ordered. The sauce is always perfect for that plate, but the mixing takes time during service, and if 2 000 identical plates come in, the sauce is mixed 2 000 times (or at least once per hash, then cached).

The restaurant's throughput is your render performance. The pantry is your final CSS bundle. The Sunday prep is your build step.

What's actually happening.

Every approach solves the same problem, ship CSS to the browser, but at different points in time and with different tradeoffs.

Tailwind (utility first, PostCSS plugin).

Tailwind runs as a PostCSS plugin at build time. It scans your source files for class strings (, etc.) and emits exactly those atomic rules into one file. Nothing is shipped that isn't used.
Bundle cost per component: near zero, classes like are written once and shared by every component that uses them.
Runtime cost: zero. Styling is a string comparison  with no JS object allocation.
Downside: dynamic styles (color derived from a JS variable, not a known class) are awkward, you must safelist classes or use inline styles for truly dynamic values.

CSS Modules.

CSS Modules is a build time transform (Vite/webpack handle it). Each file is processed so every class name becomes a unique hash ( badge 1x2y3z). Your JS imports a map object and uses styles.badge. The CSS ships as a normal static file.
Bundle cost per component: one rule set per component (not shared across components like Tailwind atoms).
Runtime cost: near zero, one property lookup on the styles object per element; no serialization.
Downside: each component owns its own scoped file; you can't share a utility across files without a separate shared module.

CSS in JS (emotion, styled components, etc.).

CSS in JS libraries accept style objects or template literals at runtime. They serialize them to a hash, check whether that hash is already in the document's tag, and inject a new rule if not. The component's className is set to the hash.
Bundle cost: the library itself ( 12, 15 kB gzipped for emotion/styled components) ships to every user.
Runtime cost: object allocation + serialization on every render for every styled element. Caching by hash deduplicates identical styles, but the serialization still runs.
Upside: truly dynamic styles, any JS expression becomes valid CSS. This is the strongest case for CSS in JS.
Downside at scale: in a list of 2 000 items, each render cycles the serializer. React Server Components make this worse: runtime CSS in JS does not work server side without special streaming support.

Why the benchmark numbers look the way they do.

The demo renders 2 000 badge nodes via raw DOM manipulation (matching what React commit phase work looks like under the hood). Tailwind wins because is a single string assignment. CSS in JS style assignment walks every property key, proportional to the number of CSS properties, not the number of elements.

Walkthrough.

The PoC puts all three approaches side by side with a live preview and a runtime benchmark.

Approach picker (left panel): click any of the three to switch the live preview and cost profile panel. The preview renders three badge variants (success / warning / error) using the real implementation of that approach.

Cost profile (right panel): shows the static facts about each approach, runtime library size, approximate CSS output per component, whether classes are deduplicated, and whether styles are dynamic. These numbers match what you'd read from a bundle analyzer on a real project.

Benchmark (right panel bottom): click "Bench no 2000" to run all three approaches back to back. Each is measured 3 times and the median is shown. The bar chart normalizes to the slowest result so relative cost is immediately visible. The key finding: Tailwind and CSS Modules are within noise of each other (both zero runtime), while CSS in JS adds a measurable overhead per render.

Edge case, dynamic styles: the cost profile flags "Dynamic styles: Yes" for CSS in JS and "No" for Tailwind/Modules. If you need a CSS value that isn't a known class (e.g., ), Tailwind forces you to use an inline style or a CSS custom property; CSS in JS handles it natively. That's the real reason CSS in JS persists despite the cost.

Tools.
Vite / webpack, the bundler that invokes PostCSS (for Tailwind) and the CSS Modules transform at build time; use the dev server to see source maps and the prod build to inspect final CSS output.
PostCSS, the transformation pipeline Tailwind runs through; understand it when you need a custom CSS transform (e.g., autoprefixer, nesting, custom media queries) in your build.
Tailwind CSS, utility first atomic CSS framework; reach for it when you want zero runtime styling with excellent build time deduplication and a consistent design token system.
CSS Modules, scoped class names via a build time transform; reach for it when you want component scoped CSS without a runtime library, especially in non Tailwind codebases.
emotion / styled components, runtime CSS in JS libraries; reach for them when styles genuinely depend on runtime JS values and the ergonomics justify the bundle cost.
Rollup Bundle Analyzer /, inspect what's in your final bundle; use it to confirm that unused Tailwind classes were purged and to measure CSS in JS library size.
Chrome DevTools becomes Performance panel, flame chart shows "Recalculate Style" tasks; heavy CSS in JS render loops appear as long style recalculation tasks under React's reconciliation work.
Chrome DevTools becomes Elements becomes Styles pane, inspect the computed class names for each approach; CSS Modules hashes are visible here, proving scoping works., the timing primitive the benchmark uses; reaches for it (rather than ) for sub millisecond resolution in render cost measurements.


Part 9. Source Maps Polyfills.

Source maps & polyfills.
A prod build's two invisible safety nets: source maps let your error tracker show real code even after minification, and polyfills let your modern JS run on older browsers, but only if you target them precisely.

Intuition.

Source maps are like a bilingual dictionary kept in a locked room. You publish a translated (minified) book to the world, and whenever an error is reported you look up the mangled word in the dictionary and see the original. The dictionary lives in the locked room, users never see it, but your error tracker can look things up on your behalf.

Polyfills are like a hardware adapter. You write code for a modern socket shape, and for older devices that only have the old socket shape the polyfill plugs in a converter. You want only the adapters the destination country actually needs, not a bag of every adapter ever made, that is what browserslist + gets you.

What's actually happening.

Source maps.

A source map is a JSON file  containing a VLQ encoded mapping: every character offset in the minified output maps back to a file name, line, and column in the original source. The bundler emits it alongside the bundle.

There are four production relevant modes (the build.sourcemap key in Vite):

The prod safe pattern is: generate the map, upload it to your error tracker in CI, delete or never deploy it to the CDN. Sentry, Datadog, and Rollbar all accept an upload step and symbolicate server side.

Polyfills.

A polyfill is a JavaScript implementation of a native feature, shipped only to browsers that lack the real thing. The machinery has three parts, the polyfill library. Contains implementations of every modern JS built in (Promise.any, Array.at, structuredClone.). You never import them manually., the Babel preset that reads your browserslist target and, when is set, automatically injects the exact imports each file needs based on the APIs it calls.
Browserslist ( or ), the query that defines your target browser matrix. vs vs each produces a very different set of required polyfills.

The crucial detail: (not ) scans your actual source code and injects only the polyfills for APIs you call, filtered to browsers that lack those APIs. A tighter browserslist target means fewer injected polyfills and a smaller bundle.

Walkthrough.

The demo has three interactive panels.

Source map mode selector, four buttons, one per mode. Selecting each shows the bundle overhead (in KB), whether the source is publicly accessible, whether DevTools can read it, and the production safe recommendation. The "hidden" mode surfaces the CI upload command for Sentry, the pattern you would use in every serious prod deployment.

Browserslist preset, four common queries from narrowest  to widest. Switching presets immediately updates the polyfill list and the estimated KB overhead bar. At every polyfill in the demo is already native, zero overhead. At all five are injected. This makes the cost of supporting old browsers tangible.

Polyfill cards split into two columns: "Injected" (amber) and "Not needed, native in target" (green). Clicking any polyfill expands a detail row showing what the API does, the exact import path Babel would add, which old browser versions need it, and which versions have it natively. Switching the browserslist preset animates items between columns.

Config snippet at the bottom regenerates as you change selections, a realistic vite.config.ts + + babel.config.js pair reflecting your current choices.

The key insight the demo reveals: choosing as your browserslist drops all five polyfills; choosing adds them all back and 9 KB. Every team's browser support policy is a bundle size decision, not just a feature decision.

Tools., the polyfill library; provides implementations of modern JS built ins; referenced by automatically when you set., transforms modern syntax and injects polyfills for the features your code uses, targeting only browsers that need them; used via in Vite projects., the Vite plugin that wires Babel + core js together and generates a / split for truly old browsers.
Browserslist, the query language for defining your browser matrix; lives in or package.json; consumed by, Autoprefixer, and other tools; use to see which real browser versions your query resolves to., run in your project root to enumerate every browser version the current matches; use it to verify your target before checking bundle size.
(or in config), the prod safe source map flag; emits files without linking them in the bundle., the CI step that ships files to Sentry so it can re symbolicate minified stack traces; run this after build, before or after CDN deploy.
Chrome DevTools becomes Sources panel, drag a file onto DevTools (or load it inline) to see the original source; use this to verify your map was generated correctly during development.
Chrome DevTools becomes Network panel becomes JS file becomes Response, check whether appears at the bottom of the minified bundle; if it does, the map URL is public; if not, the map is hidden.
/, treemap of your bundle contents; use after a polyfill change to confirm the expected entries appeared or disappeared., runs on a built + pair and shows which original files contributed how many bytes to the minified output; use it when a bundle is larger than expected to find the culprit.


Part 10. Bundler Comparison.

Bundler comparison.
Six bundlers, Vite, webpack, esbuild, Rollup, Turbopack, Rspack, each built on different tradeoffs; picking the wrong one costs your team months of pain.

Intuition.

Think of bundlers as kitchens. Every kitchen takes the same raw ingredients (your source files) and plates the same final dish (a browser ready output). The difference is how the kitchen is run:
esbuild / Turbopack are tiny, ruthlessly efficient short order kitchens, one chef, high speed gas burner (Go or Rust). They plate fast but don't do fancy reductions.
webpack is a professional catering operation, slow to staff up, but every possible dietary requirement is covered by some plugin. The complexity is the cost.
Vite is a hybrid: a native ESM snack bar for development (no cooking required, serve ingredients straight from the shelf) and a Rollup fine dining kitchen for production.
Rollup is a specialist pastry kitchen, exquisite tree shaking output, perfect for libraries, but you won't run a full restaurant from it.
Rspack is the same catering operation as webpack but rebuilt with a Rust engine, same menu, faster kitchen.

What's actually happening.

Every bundler does two conceptually separate jobs: dev serving and prod building. The tools have taken very different positions on each.

Dev serving.

The old approach (webpack): bundle all your modules into one giant CJS file on disk, watch for changes, re bundle, push to the browser. This scales poorly, every change touches the whole bundle.

Vite's insight: the browser already understands ES modules. In dev, Vite skips bundling entirely and serves each module as a separate file over HTTP. HMR only invalidates the changed module's boundary. Cold start goes from seconds to milliseconds, independent of project size.

esbuild and Turbopack bundle, but in a language (Go / Rust) that is 10, 100 no faster than Node.js for CPU bound work, so even a full bundle completes in tens of milliseconds.

Prod building.

Dev server speed doesn't matter in production; every byte that reaches the user does. Prod builds need:
Tree shaking, dead code elimination. Requires static ESM imports; CJS require defeats it. Rollup invented this; Vite inherits it. webpack does it too but CJS leakage is a common failure mode.
Code splitting, lazy loaded chunks so the user only downloads what they need for the current route. Every mature bundler supports dynamic import.
Minification, Rollup uses terser by default; Vite uses esbuild for minification (fast); webpack can use both; esbuild's own minifier is the fastest.
Chunk hashing, stable cache busting filenames. All bundlers produce in filenames.

Module formats.

When to pick each.
Vite, new React/Vue/Svelte app, or anything that is not a legacy webpack codebase. Best DX by far.
webpack, you have an existing webpack config with hundreds of plugins and loaders you cannot replace, or you need Module Federation v1.
esbuild, building a library or CLI tool; or as the pre bundler/minifier inside another build system (this is exactly how Vite uses it).
Rollup, publishing an npm library. Best tree shaking, cleanest ESM output, multiple format targets in one config.
Turbopack, you are fully committed to Next.js and want the fastest possible HMR on large apps.
Rspack, you have an existing webpack app and want 5, 10 no faster builds without rewriting your config.

Walkthrough.

The demo lets you pick any two bundlers and compare them across four views.

Axes, five dimensions plotted as horizontal bars: dev server speed, prod optimization quality, config complexity (lower = simpler), ecosystem size, and HMR speed. Hover a row to highlight both bundlers' scores simultaneously. This is the primary decision surface: most teams should start with the axes that matter for their project before looking at any other metric.

Bundle analyzer, a simulated chunk breakdown for a medium React app (5 routes, 3 lazy chunks). Each file is shown as a proportional bar so you can see the output shape: webpack and Rspack produce named vendor chunks, esbuild produces a single file (no splitting), Rollup produces content hashed filenames. Total bundle size is comparable across all bundlers, the difference is structure, not raw size.

Build timing, cold start times for the same hypothetical app. esbuild and Turbopack are in the tens to low hundreds of milliseconds; webpack sits at 8s+ cold. The head to head multiplier at the bottom makes the gap concrete. These are representative figures, real numbers depend on your machine and project size.

Detail, implementation language, module format used in dev and prod, and a curated strengths/weaknesses list. "Written in Rust/Go" matters because the JS engine GC and single thread ceiling cap every webpack and Rollup build; Rust and Go don't have either constraint.

Swap the two bundlers at any point with the "Swap" button to flip the comparison.

Tools., generates a rollup plugin visualizer treemap; use it to find which dependency is eating your bundle and why tree shaking failed., interactive zoomable treemap of every module inside each webpack chunk; run it with on a stats file produced with.
+, esbuild's metafile records every input becomes output mapping; paste it into for a visual treemap., same concept for Rollup (and Vite, which reuses it via ).
Chrome DevTools becomes Network panel, the ground truth for what actually loads in the browser; filter by JS/CSS and sort by size to find unexpectedly large chunks. Use Coverage (Cmd+Shift+P becomes "Show Coverage") to see what percentage of each chunk is actually executed., pass any + its file to get a treemap of which original source contributes which bytes; bundler agnostic and essential for diagnosing "why is this chunk so big?"
bundlesize /, CI tools that fail the build when a chunk exceeds a declared budget; catches regressions before they ship.
/ Next.js trace viewer, Turbopack emits traces compatible with Chrome's tracing UI; shows exactly where build time is spent across the incremental graph., produces a webpack compatible stats JSON; load it in for the same treemap workflow you already know from webpack.


Part 11. Rendering Mode Explorer.

Rendering mode explorer.
CSR, SSG, SSR, and Streaming SSR are not competing religions, they are four different tradeoffs between when HTML is produced, who produces it, and what the browser receives first.

Intuition.

Think about a restaurant menu.
CSR is a blank table with a QR code. You download the menu app, it fetches today's specials, and only then do you see anything. Fast for the kitchen, slow for you.
SSG is a printed laminated menu. Prepared once in the morning and handed to everyone all day. Instantly readable, but yesterday's specials are gone and it can't say "Hi Alice."
SSR is a waiter who disappears into the kitchen, prepares your personal menu from scratch, and comes back with it. Fresh and personalized, but you wait at the table while they work.
Streaming SSR is a waiter who hands you bread and the drink menu the moment you sit down, then brings the printed dinner menu once the kitchen is done. You have something immediately, and the slow part arrives without blocking the fast parts.

The browser does not care which one your framework uses, it cares about when the first meaningful byte arrives (TTFB) and when the largest visible element is painted (LCP).

What's actually happening.

The four modes.

CSR (Client Side Rendering)
The server sends a nearly empty HTML file, just a and a tag. The browser downloads, parses, and executes your entire JavaScript bundle before a single content element can be painted. TTFB is low because the server does nothing; LCP is high because the browser does everything.

SSG (Static Site Generation)
At deploy time (not request time) a build tool, Vite, Next.js, Astro, runs your component tree with pre fetched data and writes out files. Those files are pushed to a CDN. Every request hits the CDN edge, gets a complete HTML document in 15ms, and paints content almost immediately. The tradeoff: content is frozen at build time.

SSR (Server Side Rendering)
Every request hits a Node server (or edge worker). The server fetches data, renders your component tree to an HTML string, and streams that string back. The browser gets complete HTML, great for LCP, but TTFB is dominated by your slowest data fetch, because the server must finish all rendering before sending the first byte.

Streaming SSR
React 18's renderToPipeableStream and Next.js App Router's boundaries split the response. The server flushes the shell (nav, layout, above the fold content) immediately, then streams each boundary as its data resolves. The browser receives and paints the shell in 60ms; slow sections arrive later without blocking the initial paint. React injects a small that swaps placeholders for real content client side.

The two metrics.

TTFB (Time to First Byte), milliseconds from the request until the browser receives byte 1 of the response. For SSR this is dominated by server think time. For CSR and SSG it is dominated by network latency to the CDN.

LCP (Largest Contentful Paint), milliseconds until the largest above the fold element is visible. For CSR the gap between TTFB and LCP is huge (JS must execute). For SSG/SSR the HTML already contains content, so parsing alone closes the gap.

When each wins.

Walkthrough.

The PoC gives you four interactive panels, one per mode. Each panel shows:
Mode description, what the server sends and when.
TTFB / LCP badges, simulated numbers that reflect the real relative costs of each mode (SSG fastest TTFB, SSR highest TTFB, CSR highest LCP).
Pros / Cons panel, the engineering tradeoffs you'd weigh when choosing.
HTML preview, the actual shape of the document the browser receives. CSR shows an empty shell; SSG and SSR show fully populated HTML; Streaming shows the shell with a Suspense placeholder that React replaces later.
Loading timeline, a horizontal timeline of every event from "Request sent" to "Interactive." Dots are color coded by phase (network, server, parse, render, interactive). This makes the TTFB becomes LCP gap visible: in CSR you see a long parse+execute phase; in SSG TTFB and LCP are nearly adjacent.
All modes LCP bar chart, at the bottom, all four LCP values render as animated bars so you can see the relative cost at a glance. SSG is the clear winner; CSR's LCP is the worst because of JS execution time.

Clicking a mode tab re runs the timeline animation so you can compare step by step. The "Replay" button resets the animation without changing the selected mode.

Tools.
React (useState, useEffect), drives mode selection, animation gating, and cleanup of pending timeouts; use for any UI that needs explicit state transitions.
Framer Motion (motion, AnimatePresence), animates bar growth, timeline dot entry, and panel transitions; use whenever you want physics based or keyframe animation without managing requestAnimationFrame by hand.
Chrome DevTools becomes Network panel, the real world equivalent of the PoC's timeline; filter by Doc to see TTFB on the first HTML document, and by JS to see bundle download time contributing to CSR's LCP gap.
Chrome DevTools becomes Performance panel, record a page load and look for the green "LCP" marker in the Timings row; the gap between the first blue network bar and the LCP marker is what this PoC models.
Lighthouse, run it against any URL to get measured TTFB and LCP; use the "Opportunities" section to see which rendering mode changes would move the needle.
WebPageTest, multi step waterfall viewer; the "Start Render" and "LCP" rows map directly to the PoC's timeline dots; use for real network testing across geographies.
Next.js +, see which pages are rendered as static (SSG), server (SSR), or edge streamed; use when diagnosing why a page is slower than expected.
React DevTools Profiler, shows the hydration cost after SSG/SSR; use when Time to Interactive is high even though LCP looks good.


Part 12. Custom Plugins Federation.

Custom Plugins & Module Federation.
Bundlers are programmable compilers, plugins let you reshape the module graph at every stage, and module federation lets independently deployed builds share code at runtime without coordination.

Intuition.

Think of a bundler as a factory assembly line. Raw parts (source files) enter one end and finished products (output chunks) come out the other. Plugins are workstations along the line, each one can inspect a part, modify it, or swap it for something else entirely before passing it on.

Module federation adds a second idea: the supply chain. Instead of every factory building every part from scratch, a shared depot (the host's runtime) figures out at delivery time which supplier already loaded a shared component (like React), and the others skip their copy. One React, many teams, zero coordination meeting required.

Tree shaking is the factory's waste reduction program: if a part is on the shelf but no finished product ever calls for it, don't package it. The snag is that CJS modules are like opaque black boxes, the factory can't see what's inside without running them, so it keeps everything just in case. ESM modules have transparent glass fronts; the factory can see exactly which exports any product uses and discard the rest.

What's actually happening.

Rollup/Vite plugin hooks.

Rollup (and Vite, which wraps Rollup for production) processes every module through a series of hooks called in order, called for every import specifier. Return a custom id (often prefixed for virtual modules) to intercept the specifier before the file system resolver runs., if you returned a custom id from resolveId, Rollup calls this to get the actual source code. This is where you generate code for virtual modules (SVG sprites, icon sets, env var injections)., called with the source of every loaded module. Return new code and an optional source map. This is how Babel, TypeScript, and PostCSS plugins work, they are each a transform hook., called once per output chunk (after modules are bundled together). Use for banners, license comments, chunk level minification passes, or security audits., called with the complete output bundle map. Emit extra assets here.

A Vite plugin uses the same API plus a few Vite specific hooks: configureServer (add a middleware to the dev server), handleHotUpdate (custom HMR logic), and config/configResolved (mutate the resolved config before it's frozen).

Module federation.

Module federation (pioneered by webpack 5, now available in Vite/Rollup via ) solves micro frontend builds: each team deploys independently, but they all render inside one shell.

At build time, a "remote" app emits a remoteEntry.js alongside its chunks. That file is a runtime manifest describing:
what this remote exposes
what it considers shared

At runtime, the host:
Fetches each remoteEntry.js (the URL is configured at build time, not import time).
Negotiates shared dependencies: if react@18 is already loaded, remotes skip loading their own copy.
Lazily loads exposed modules on demand, exactly like import, but resolving to the remote chunk rather than a local file.

The critical insight: the connection between host and remote is a URL, not a static import. The remote can be redeployed and the host picks up the new version without a rebuild.

Tree shaking failure modes.

Tree shaking requires static analysis of import/export bindings. It breaks when:
CJS modules, require is dynamic; the bundler cannot know statically what a module exports. Mark pure ESM packages with or use extensions.
(the default), if package.json doesn't say, Rollup assumes every module has observable side effects (top level DOM mutations, polyfills) and keeps it even if nothing imports from it.
Barrel files (index.ts), a barrel that re exports everything  is often fine with, but it forces the bundler to pull in the barrel module itself, making dead code elimination harder to reason about. The cleanest fix is importing directly from the leaf file.

Walkthrough.

The PoC has three interactive panels accessible via the tab bar:

Plugin Pipeline tab.

Steps through the five canonical Rollup hooks in order. Each step shows:
The hook name (clickable, jump to any hook directly)
What the hook receives (the input it is handed)
What it returns (what the next stage sees)

The pipeline arrow shows the left to right flow. Click individual hook names to jump directly, or use "Next hook" / "Play" to animate the full sequence. Notice how resolveId maps a friendly specifier to a virtual id ( prefixed), load synthesizes source for that virtual id (no real file exists), and transform rewrites that source before bundling.

Module Federation tab.

Steps through the four lifecycle phases: build, remote entry load, shared dep negotiation, and lazy render. The three app cards dim when they're not active in a given phase, so you can see precisely which actors are involved at each step. Phase 3 is the key one, all three apps highlight simultaneously because the shared dep negotiation is a three way conversation.

Tree Shaking Debug tab.

Steps through four states of the same codebase:
The starting state: barrel import, everything included.
The analysis state: Rollup has traced the graph and now knows what's reachable.
Fix 1: the bundler can now drop modules with no observable side effects. parseCSV and sendAnalytics go green to red.
Fix 2 (direct import): the barrel itself is never imported, so it and everything unreachable through it are dropped. The cleanest outcome.

Green dots = kept in bundle. Red dots = dropped (dead code eliminated).

Tools.
Rollup, the bundler underlying Vite's production build. Its plugin API (resolveId, load, transform, renderChunk, generateBundle) is the foundation all Vite plugins extend. Use directly when you need fine grained control over the output (library builds, custom chunk strategies).
Vite, wraps Rollup for prod; adds its own plugin hooks (configureServer, handleHotUpdate) for dev server middleware and HMR. Use Vite plugins for anything that needs to work in both dev (native ESM) and prod (Rollup) modes., implements module federation for Vite/Rollup. Configure exposes, remotes, and shared in vite.config.ts to wire up a host/remote topology., renders an interactive treemap of your bundle. Use it immediately when a bundle is larger than expected, it shows which module contributes how many bytes and exposes unintentional includes., resolves npm packages from node modules. Required in standalone Rollup; Vite bundles this behavior in. Configure to skip CJS packages that would defeat tree shaking.
/, equivalent to the visualizer for webpack builds. Use on any production build that ships source maps.
Chrome DevTools becomes Network panel, inspect which chunks are loaded, when, and at what size. Use the "Coverage" tab (Cmd+Shift+P becomes "Coverage") to see what percentage of each loaded JS file is actually executed, the gap is your tree shaking opportunity.
Chrome DevTools becomes Sources panel, with source maps enabled, step through production equivalent code. Use this when a prod bug can't be reproduced locally., incremental rebuild on file change. Add if your rollup config is ESM in a CJS project., shows which Turborepo tasks would run and which are cache hits before executing. Use when diagnosing why a CI build is slower than expected or why a cached run re ran., renders the Nx project dependency graph in a browser. Use to audit module boundaries and detect cycles before they cause circular dep build failures.
flag (esbuild) / stats.json (webpack), machine readable bundle metadata. Feed to or respectively for offline analysis or CI size budget assertions.


Part 13. Shared Config Presets.

Org build platform.
A build system that every team in the org agrees on: shared config presets so every package is built the right way, a remote cache so unchanged packages are never rebuilt, and a size budget gate so the CI pipeline blocks a merge the moment a bundle crosses its limit.

Intuition.

Imagine a factory that makes three kinds of widgets: tiny utility parts, mid size library components, and fully assembled app modules. Each kind needs different tooling on the line, different cutting speeds, different finishing, different inspection tolerances. If every team sets up their own jig from scratch, you get inconsistency, waste, and impossible audits.

The solution: publish three standard jig presets (one per widget type) and stamp them on every new line. Every new package picks the right preset, inherits the agreed defaults, and can override only what's genuinely different. That's shared config presets.

Now: the factory floor has fifty lines. Rebuilding every part every shift is slow. Instead, every finished part gets a content fingerprint (hash of source + config). Before starting a run, the line checks a central warehouse: if the fingerprint exists, it ships the stored part in seconds. That's remote build caching.

Finally, every finished app module goes through an inspector that checks its weight against the spec. Too heavy? The line halts. The widget cannot leave the floor until it's fixed. That's the performance budget gate.

What's actually happening.

Shared config presets.

In a real monorepo (Turbo/Nx/Vite), each package's vite.config.ts (or rollup.config.js) is often 90% the same. Instead of repeating boilerplate, the platform team publishes a package with three exported presets:
util, tiny utilities imported by everything. Target esnext (browsers can handle it), no minification (callers tree shake), no source maps (nothing to debug in a 5 line helper).
lib, reusable component libraries. Dual output so both bundlers and CJS environments can consume it. Type declarations (d.ts). Minified and source mapped so downstream gets debuggable symbols.
app, deployed applications. iife + code splitting for browser consumption. Minified, (maps uploaded to Sentry, not shipped to the browser). Everything locked to es2019 for the legacy browser tail.

Every vite.config.ts becomes three lines.

Remote build cache.

A remote cache is a key becomes value store where:
Key = a hash of (source files + dependencies' hashes + build config hash). Same inputs becomes same key.
Value = the compiled artifact (JS bundle, type declarations, source maps).

Before running tsc or Rollup for a package, the orchestrator (Turbo, Nx, Bazel) checks the remote store. Cache hit: restore in milliseconds, mark dependent packages unblocked. Cache miss: build normally, then write the artifact to the store for the next run. In a large org, a PR that touches one package skips rebuilding the untouched 95%.

Perf budget gate.

After each non cached build, the orchestrator runs a budget check. The budgets live in a shared config file checked into the repo. Exceeding a budget is a build error, it blocks the CI job and therefore the PR merge. Two outcomes:
The dev splits the bundle (code split, move deps to peerDependencies, drop an unused library).
The dev deliberately raises the budget (requires a reviewable change in the shared config, leaving an audit trail).

The budget is never silently ignored.

Walkthrough.

The demo simulates a five package monorepo, where each package depends on the ones above it in that list. The pipeline always runs in topological order so no package builds before its dependencies are ready.

Cache toggle badges, each package row has a badge. Click it to toggle whether that package has a remote cache hit before the run. This lets you see the time difference between a hit (120ms restore) and a full build (400, 900ms) and compare total pipeline times.

Run pipeline, click to start. The pipeline walks the topological order:
If the package is marked cached, it restores the artifact in 120ms and logs.
Otherwise it simulates the build at its configured duration, then checks the size budget.
dashboard is intentionally over budget (95kb vs 90kb limit) when built from scratch. Watch the CI log: the pipeline logs and halts, exactly what CI would do.

Preset inspector, each package badge (util, lib, app) is clickable. Clicking it opens the preset inspector panel on the right, showing the exact config options that preset injects. This is the "shared" part: every package of that type gets identical defaults.

Budget bar, each row shows a colored progress bar (green becomes amber near the limit becomes red over). This gives you a quick visual of which packages are "dangerous" before the pipeline even runs.

Observing the patterns:
Set dashboard to cached becomes the pipeline completes green in 2.5s total.
Uncheck dashboard's cache becomes the pipeline hits the budget gate and blocks.
Uncheck utils becomes it rebuilds first (its hash changed), invalidating downstream caches, and rebuild too, because their cache key includes utils' output hash.

Tools.
Turborepo, the most common monorepo task runner for JS/TS. walks the dependency graph in topological order, checks its local or remote cache (Vercel's hosted cache or self hosted), and parallelizes tasks that have no dependency on each other. Use it when you want a zero config remote cache on top of an existing npm/yarn workspace.
Nx, a richer monorepo orchestrator with a "project graph", affected command analysis, code generators, and a cloud remote cache. Use when you want tighter scaffolding, module boundary enforcement, and the workflow for large repos.
Vite, the dev server and build tool (via Rollup under the hood) used by most modern frontend projects. A shared vite.config.ts factory function is the standard preset pattern. Use in library mode for live component library iteration.
Rollup, the bundler Vite delegates to for production builds. Relevant directly when you need fine grained output.format control (esm/cjs/iife) for library packages, or when writing a custom plugin.
bundlesize / bundlewatch /, CLI tools that compare a bundle file's size against a config threshold and exit non zero if exceeded. Drop them as a postbuild script or CI step. additionally runs the bundle through a real download time simulation and can gate on gzipped or brotli size.
Vite bundle visualizer, produces an interactive treemap of the bundle. Run after a failed budget gate to find which dependency is the offender. Open the HTML output in a browser; click into any rectangle to see the import chain., same idea for webpack projects. Use when migrating a legacy webpack app and diagnosing why the bundle is larger than expected after migration.
Chrome DevTools becomes Network panel, filter by JS, sort by size, look for uncompressed sizes and large first party bundles. Use when a production page loads slowly and you suspect bundle bloat., takes a + pair and renders a treemap of what's inside a production bundle. Works with any bundler's source maps. Use when the visualizer isn't available (e.g., a CRA build with hidden maps uploaded elsewhere).
Turbo remote cache (TURBO TOKEN + TURBO TEAM), the environment variables that connect to Vercel's hosted cache. In CI, set these as secrets; locally, run. When a colleague runs the same build on the same commit, they pull from the shared store instead of rebuilding., given a base SHA and a head SHA, Nx computes which packages have changed (transitively) and runs tasks only for those. The core CI optimization: a PR touching one library skips rebuilding every unrelated app.


Part 14. Islands Partial Hydration.

Islands & partial hydration.
The architecture that ships a mostly static HTML page to the browser but surgically wakes up individual interactive widgets, and only when the user actually needs them.

Intuition.

Picture a newspaper. Ninety percent of it is ink on paper, it doesn't need batteries, it just renders. But the crossword puzzle in the corner is a different beast: it needs to react to your pen. Now imagine that newspaper on the web. The articles, the header, the footer, pure HTML, no JavaScript required. The search box, the like button, the video player: those are the islands, small pools of interactivity floating in a static sea.

The key insight is that JavaScript is not free. Shipping 200kB of JS for a page where only one button does anything means the browser parses, compiles, and executes that code before the page is usable. Islands architecture asks: can we ship exactly the JS for each interactive widget, and defer even that until the widget is actually needed?

What's actually happening.

Static HTML as the default.

A build time rendering step (Astro, Eleventy, Qwik City) renders every component to plain HTML strings. Those strings reach the browser as the HTTP response, fully readable before any JS executes. Static regions are never hydrated. No JS file is ever fetched for them.

Islands: hydration on demand.

An island is a component annotated with a hydration strategy. The build emits a separate JS bundle for each island. The browser downloads and executes that bundle only when the strategy condition fires:

Why this matters for JS payload.

A traditional React SPA ships every component's JS upfront, hydrates the entire tree, and reconciles over the server rendered HTML (full hydration). Islands skip that: the HTML is already correct, so static regions need zero reconciliation. Only the islands' bundles ever reach the client, and only when they're needed.

Resumability (Qwik's variant).

Qwik goes further: instead of shipping JS that re runs component code on the client to hydrate, it serializes the app's execution state into the HTML (via qwikloader). On interaction, it deserializes exactly the closure it needs, no upfront JS execution at all. This is called resumability: the app resumes where the server left off rather than restarting.

Meta framework selection.

Choosing a rendering architecture at the org level is about matching the content to interactivity ratio:
Heavy interactivity everywhere (dashboards, editors) becomes a full SPA (Next.js with client components) is simpler.
Mostly content, islands of interactivity (marketing, docs, e commerce product pages) becomes Astro or a partial hydration Vite setup wins on INP and LCP.
Extreme zero JS default becomes Qwik's resumability model.
Streaming + edge becomes Next.js App Router, Remix, or Nuxt with React Server Components gives you per component streaming without islands.

Walkthrough.

The demo simulates a real product page split into static regions and interactive islands.

Static regions (page header, footer) are shown with dashed borders and a badge. They never hydrate, nothing to click, nothing to simulate.

Interactive islands each carry:
A JS size (the bundle cost if hydrated).
A hydration strategy selector, change it before running the simulation.
A live/static badge that updates as the simulation runs.

Simulating a page load:
Click "Simulate page load." The simulation runs a synthetic timeline, islands hydrate immediately., islands hydrate (viewport scroll detected)., islands hydrate (idle callback fires)., islands hydrate (simulated first click).
Watch the JS budget meter climb. Each island's bundle contributes to the total only when it hydrates. If you assign all islands to, the meter stays near zero for the first two seconds, that's real page load performance.
The hydration log records each event with its timestamp, bundle size, and trigger reason.

Experiment: set the large bundles (analytics chart at 64kB, hero carousel at 48kB) to or. Reload the simulation. The page delivers nearly complete HTML to the user in under 100ms while 112kB of JS never loads until the browser has spare time or the user acts.

Edge case, strategy mismatch: on a below the fold widget is the most common mistake. It forces the browser to download and parse that bundle during the critical path. The demo makes this concrete: put all islands on and watch the full 190kB land at.

Tools.
Astro, the canonical islands framework; uses the directives shown here to annotate which components hydrate and when; reach for it when building content heavy sites where most regions are static.
Qwik / Qwik City, takes resumability further by serializing execution state into HTML so no JS executes upfront; use when you need near zero interaction to first byte on any component.
Vite, the underlying build tool powering Astro and many islands setups; use import + IntersectionObserver manually to hand roll islands in a Vite project without a full framework.
Rollup / esbuild, the bundlers under Vite; they emit the per island code split chunks that the hydration strategies load on demand.
IntersectionObserver, the browser API behind; use it directly when implementing a custom hydration trigger.
requestIdleCallback, the browser API behind; use it to schedule low priority hydration work without blocking user input.
Chrome DevTools becomes Network panel, filter by JS and watch which island bundles load and when; the waterfall shows exactly how deferred hydration shifts bundle load timing.
Chrome DevTools becomes Performance panel, look for the "Parse HTML" task completing early, then isolated "Evaluate Script" tasks for each island as it hydrates; confirms the architecture is working.
Lighthouse, measures LCP and INP; a well tuned islands page should have a low LCP (HTML arrives fully formed) and a low INP (JS for non visible widgets never blocks the main thread during scroll)., static type checker for Astro components; run it in CI to catch misconfigured directives before they ship.
Bundle analyzer (rollup plugin visualizer), visualize per island bundle sizes; use it to find islands that are too large and should be split further or deferred more aggressively.


Part 15. Debug.

Frontend Build Tooling: Debugging at Staff Level.
Build bugs lie about where they live, the symptom shows up in the browser, but the cause is three phases upstream in a transform, a chunk boundary, or an env var flip. This is how you localize the fault fast, corner the classic nightmares, and know when to stop root causing and just ship a stable build.

Debugging the build layer is different from debugging application code in one decisive way: the thing that broke is not the thing you wrote. You wrote; the machine turned that into a resolved path, a transform, a chunk assignment, a minified identifier, and a hashed filename, and one of those steps is where the bug actually is. The user visible symptom (white screen, wrong value, missing style, 2 MB download) is almost never co located with the cause. Staff level debugging here is the discipline of walking the pipeline backward from symptom to phase, instead of staring at source that is probably innocent.

How this layer fails.

The failures cluster into a small number of characteristic modes. Naming them is half the battle, because each points at a different phase of the pipeline in the mini course.
Dev/prod divergence. The single most characteristic failure of this domain. serves unbundled native ESM with dev env vars; tree shakes, minifies, hashes, and flips import.meta.env.DEV to false. A feature that lived behind a dev only branch, or relied on a module ordering dev happened to give it, silently vanishes or breaks in prod rather than erroring. It "worked on my machine" is, in this layer, almost always this.
Tree shaking that silently keeps everything. You import one function; the bundle barely shrinks. Nothing errored, the bundler conservatively kept the whole module because a CommonJS boundary, a missing, or a CJS tainted re export made it unable to prove the rest was dead (L03). The failure is bytes, not a crash, which is why it hides for months.
Chunk boundary and load order faults. A dynamic import that should have split a route didn't, so the vendor lib rides along on every page; or a shared chunk got duplicated across entries; or a circular import resolves fine in dev's lazy per file serving but breaks under the bundled, hoisted prod output where evaluation order changed.
Transform mismatches. The TS/JSX becomes JS step (esbuild) or the syntax lowering step targeted the wrong thing: a modern syntax feature shipped un lowered to a browser that chokes on it, or a polyfill that should have been injected wasn't because the Browserslist target said the API was native (L05).
Source map breakage. The bug is real but undebuggable because the map is missing, misaligned, or (worse) shipped inline to the public. Every prod stack trace points at and you're blind.
Cache serving stale. Content hashing failed to change a filename when content changed, or a CDN/ mismatch served a stale chunk against a fresh HTML shell, so the browser runs old JS against a new entry and detonates in ways that don't reproduce on a hard refresh.
Hydration failures. SSR/SSG HTML and the client's first render disagree, so React throws a hydration mismatch and throws away the server HTML; or an island set to blocks the main thread; or a resumability/hydration boundary never fires (L07, L10).

The triage sequence, the first 15 minutes.

Order matters because each step either eliminates a whole class of cause or tells you which pipeline phase to open next. Do them in this order and you rarely waste a move.
Reproduce in the right mode first. Before anything, establish whether this is a dev bug or a build bug by running on the actual. This is step one because it bisects the entire problem space: dev and build are different machines, and half of all "it's broken" reports are pure dev/prod divergence. If it reproduces under preview, it's a build mode bug, minification, dead code elimination, env vars, chunking. If it only happens on the deployed site and not under preview, the build is innocent and you're looking at the server, CDN, or environment. You've just cut the search space in half with one command.
Read the network waterfall. Open DevTools becomes Network, filter to JS, and look at what actually loaded. This is second because it's ground truth and it's fast. Missing chunk? 404 on a hashed file (a cache/deploy mismatch)? A route chunk that loaded at page load instead of on navigation (code split failed)? A vendor lib appearing in three route chunks (leaked dependency)? The waterfall often shows the fault directly. Also read TTFB off the Doc request here, it tells you whether "slow" is server side or JS side, which are opposite fixes.
Check the console for the shape of the error. Third, because now you can interpret it correctly. A hydration mismatch warning, a ReferenceError on a name that should exist (dead code elimination ate it), a syntax error in a specific browser (transform target too high), a module not found, each names a phase. Read the error against the mode you established in step 1.
Open the right instrument for the phase the first three steps pointed at. Bundle too big becomes visualizer. Undebuggable stack trace becomes confirm the source map loaded in Sources. Dead code suspicion becomes search source for import.meta.env guards. Hydration becomes Performance panel for the execution timeline. You are no longer guessing which panel; steps 1, 3 chose it for you.

The discipline is resisting the urge to open the visualizer or start reading webpack config first. Mode, then delivery, then error shape, then the targeted instrument. Every step narrows.

Localizing the fault.

The build pipeline is a linear sequence of phases, resolve, transform, chunk, emit, which is a gift, because a linear pipeline is bisectable. The core question is always "which phase introduced the defect?" and you cut toward it.
Bisect by mode. The biggest single cut, already in the triage: dev vs. It splits every bug into "build machine did it" vs. "environment did it." Never skip it.
Bisect the phase with source maps. A prod only bug with a loaded source map lets you step in DevTools becomes Sources through original source. If the original line is obviously correct but the running behavior is wrong, the fault is below your source, in transform, minification, or chunking, not in what you wrote. That single observation eliminates the top half of the pipeline.
Bisect the dependency graph by removal. For a size or tree shaking regression, the visualizer names a fat module; confirm causation by removing that import and rebuilding. If the bundle collapses, you've found it. For a monorepo, shows the dependency edges so you bisect packages rather than files, and a change to a base package tells you exactly which downstream packages must rebuild (L09).
Bisect time with two builds. For "the bundle grew" or "a page got slow," a before/after diff (or two visualizer reports) attributes the delta to a specific source file. You're bisecting the history, not the code, often faster, because the offending commit is usually recent.
Bisect coverage vs. content. When you can't tell whether a module is dead weight or load bearing, the visualizer (what's in the bundle) and Coverage (what actually ran) together corner it: big in the treemap + red in Coverage = shippable dead weight; big + executed = a real dependency you must split or accept.

The hard bugs.

Every domain has its nightmares, the bugs that don't reproduce on demand, hide in a phase you weren't looking at, or lie about their cause. Here are this layer's, and how you corner each.
The dev only feature that vanishes in prod. A code path behind, or that transitively depends on a dev only module, is deleted by dead code elimination in the build. It doesn't error; it silently isn't there. Corner it by reproducing under (it'll be gone there too, unlike in dev) and grepping the source for import.meta.env guards around the missing behavior. The tell is "the feature is simply absent, no error", absence is the signature of DCE, presence but wrong is something else.
The circular import time bomb. Dev serves each module as its own lazily fetched file, so a circular dependency often resolves by accident, the cycle is broken by request timing. The prod build bundles and hoists those modules into one evaluation order, and the cycle now manifests as a variable that's undefined at the moment it's read. It reproduces only in the build, only sometimes, depending on chunk assignment. Corner it by reproducing under preview, then reading the module's initialization order in the bundled output via source maps, the undefined at init is the fingerprint of a cycle the bundler linearized differently than dev did.
The stale chunk heisenbug. A user runs an old cached JS chunk against a freshly deployed HTML shell (or vice versa) because a header outlived a content hash change, or a hash didn't bust when it should have. It's a true heisenbug: it vanishes on the hard refresh you use to debug it, and only afflicts users mid deploy. Corner it by reading the exact hashed filenames the failing client loaded (Network, or an error tracker breadcrumb) and comparing them against what the current deploy emitted, a mismatch between the shell's referenced hashes and the chunk hashes on the CDN is the smoking gun. This is why you preserve build manifests per deploy.
The hydration mismatch that only bites in prod. SSR/SSG renders HTML on the server; the client's first render must produce byte identical markup or React discards the server HTML and re renders (killing the LCP win, sometimes flashing wrong content). The common causes, a Date//window dependent value, or content that differs by locale/timezone, are invisible in dev where server and client are the same machine at the same instant. Corner it by reading the hydration mismatch warning's diff in the console (React tells you which text node disagreed), then hunting the non deterministic or client only value feeding that node. See L07 for why the modes make this structural.
The tree shaking failure that ships megabytes of nothing. You import one function from a big library and the bundle barely shrinks, no error, no warning. A CommonJS boundary somewhere in that package's re export chain made the whole module opaque to static analysis, so the bundler kept all of it (L03). Corner it in the visualizer: the library appears as one large undivided block instead of the one function you used. Confirm by importing directly from the leaf file instead of the barrel; if the bundle collapses, a CJS tainted barrel was the culprit. Bundlephobia's tree shakeability flag would have warned you before install.

False trails.

Some symptoms in this layer reliably point people at the wrong cause. Knowing them saves hours.
"The bundle is huge, so tree shaking is broken." Often the weight is a genuinely used vendor chunk doing exactly the right thing, cached separately, changing rarely. Check Coverage before you blame tree shaking: if the bytes execute, tree shaking worked and you have a real dependency to code split, not a shaking bug.
"It's slow, so the bundle is too big." Sometimes. But high TTFB on the Doc request means the server's data fetch is the bottleneck (an SSR rendering mode problem), and no amount of bundle trimming touches it. Read TTFB first; a fat bundle shows up as a slow JS download and a long execute block, not a slow first byte.
"The minified stack trace points at line 1, so the bug is at the top of the file." No, minification collapses everything to few lines; the column number is meaningful but the line is noise without a source map. The false trail is reading minified positions literally. Load the map or you're chasing a mirage.
"It broke after I added a dependency, so the dependency is buggy." Frequently the dependency is fine and it pulled a transitive CommonJS module into your graph that defeated tree shaking or changed evaluation order. The new dep is the trigger, not the bug; the bug is a graph effect. on the before/after tells the real story.
"It works after a hard refresh, so it's fixed." A hard refresh masks exactly the stale chunk class of bug by bypassing the cache. If a bug only dies on hard refresh, you haven't fixed it, you've confirmed it's a caching/hashing fault that your users without a hard refresh still hit.
"Dev shows the error, so it's a source bug." Maybe, but dev's per file native ESM serving has different module evaluation order and no minification/DCE than the build. A bug present in dev might have a completely different (or absent) shape in prod. Always confirm which mode you're actually debugging.

When to stop debugging.

Staff judgment is knowing that root causing and stabilizing are two different jobs, and prod outages want the second one first. A broken build shipped to users, a white screen, a stale chunk crash loop, a hydration failure flashing wrong content, is bleeding, and you stop the bleeding before you perform the autopsy.

Mitigate/rollback first when: users are hitting the broken build right now; the failure is in the deployed artifact (not a local only repro); or you've spent your triage budget without localizing the phase. Build artifacts make this cheap, a previous deploy is a known good, fully hashed set of chunks, so rolling back to the prior build is usually faster and safer than forward fixing, and it's reversible. Roll back, confirm the symptom is gone for users, then debug the bad build at your own pace off the critical path.

Preserve evidence while you stabilize, this is the part juniors skip and regret:
Keep the broken build's artifacts. Do not let the rollback overwrite the bad and its build manifest. The exact hashed filenames, the stats.html, and the source maps are the crime scene; you cannot reconstruct a stale chunk or chunk boundary bug without them.
Grab the failing client's specifics before they roll off. The exact chunk hashes the broken clients loaded (from your error tracker's breadcrumbs, since you upload hidden source maps in CI), the browser/version, and the deploy SHA. A build bug you can't reproduce is often a build bug whose inputs you failed to capture in the moment.
Snapshot the environment delta. If preview didn't reproduce it, the difference is environmental, capture the CDN headers, the values, and the deploy timing window, because that's where the cause lives and those values change.

Then reproduce the frozen bad build under at leisure, bisect the phase, and land the real fix on a green build. The order is always: stabilize users, preserve evidence, root cause off the critical path. A staff engineer is measured less by how fast they find the bug than by how fast they stop it hurting people while keeping enough evidence to make sure it never ships again.

See also./tools.md, the instruments referenced throughout: the visualizer, Coverage, and the setup that has them ready before the incident./high level lesson.md, the ten level mini course grounding every phase named here (this guide has no concepts.md; the mini course is its conceptual spine)./web performance/ index.md, the TTFB/LCP/INP metrics you triage against when "slow" turns out to be delivery, not the build./browser rendering pipeline/ index.md, what the browser does with the chunks and HTML you emit, and where hydration and paint actually happen./frontend architecture tradeoffs/ index.md, the rendering mode and hydration strategy decisions upstream of the bugs in "The hard bugs."


Part 16. Tools.

Frontend Build Tooling: Tools.
The staff engineer's instrument panel, the handful of tools that turn "the bundle is too big / dev works but prod breaks / hydration is slow" from a guessing game into a measurement, and which one to reach for first.

The build pipeline is mostly invisible until it hurts. You do not feel a module graph or a chunk splitting decision the way you feel a slow query, you feel the symptom: a 2 MB bundle, a route that white screens only in production, a page that takes three seconds to become clickable. The difference between a mid level and a staff level response to those symptoms is almost entirely about instruments. A mid engineer reads the diff and reasons. A staff engineer opens the right panel, reads the ground truth, and knows. This doc is that panel.

The toolbox at a glance.

Core tools, deeply.

The bundle visualizer.

What it is. A post build report that reads the bundle's metadata and draws a treemap or sunburst: every rectangle is a module, sized by its byte contribution, grouped by the chunk it landed in. For Vite/Rollup you wire in (or run ) and open; webpack has; esbuild emits a you drop into its online analyzer.

How a staff engineer actually uses it. Not "run it when curious." A staff engineer reads it diff style: they have a mental (or committed) baseline of the shape, vendor chunk here, per route chunks there, one shared chunk, and they open the visualizer to find the rectangle that shouldn't be that big. The classic tell is a utility library (moment, lodash, a date lib, an icon set) sitting as one giant undivided block inside your app chunk instead of tree shaken down to the three functions you called. That block is the story: it means tree shaking failed for that module, which points you straight at L03's three killers.

One power move. When a chunk is fat, look at where the rectangle lives before you look at its size. A big axios/ block in a dedicated vendor chunk is healthy, it's cached separately and changes rarely. The same bytes sitting inside a per route chunk means a vendor dependency leaked into route code and will be re downloaded on every route that imports it. Same bytes, opposite verdict, decided by which parent rectangle they nest under.

Its blind spot. The visualizer shows what's in the bundle, never what runs. A module can be 40 KB of the treemap and 100% dead at runtime, the visualizer will never tell you, because it only sees the static graph, not execution. For that you need Coverage. It also shows uncompressed or a single compression estimate; the byte count that matters to your user is gzip/brotli over the wire, which is Network's job.

What it is. Given a bundle and its source map, it attributes every output byte back to the original source file that produced it, a finer grain than the visualizer's module/chunk view, and bundler agnostic (it only needs the ).

How a staff engineer actually uses it. This is the regression hunting tool. A budget gate fails on a PR; the visualizer says "the app chunk grew 30 KB" but not why. lets you point at the exact source file whose contribution ballooned, often a single new import in a shared module that pulled a transitive dependency into the graph. It's also the tool that still works when the visualizer plugin isn't installed, because a hidden source map uploaded to an error tracker is enough to run it offline.

One power move. Run it against two builds, before and after the change, and compare the file level attribution. The delta names the regression's source file directly, which turns "the bundle got bigger somehow" into "this import added 22 KB," a fixable sentence.

Its blind spot. It's only as honest as the source map. Minified but mapped is fine; but if a dependency shipped without maps, its bytes collapse into an opaque blob and you lose the attribution exactly where you often need it most, inside a third party package.

Chrome DevTools, the four panels that matter.

DevTools is not one tool; for build work it's four panels answering four different questions, and staff level fluency is knowing which.
Network is ground truth for delivery. Filter to JS and you see the real waterfall: how many chunks, in what order, how big over the wire (gzip/brotli, the number that actually reaches the user, not the visualizer's raw size). This is where you confirm three separate claims from the lessons: that code splitting produced on demand chunks (they appear when you navigate, not at load, check the Initiator column for the dynamic import call site), that content hash caching works (a second load returns on unchanged files), and that a lazy route actually deferred its bytes.
Coverage (Cmd/Ctrl+Shift+P becomes "Show Coverage") is the antidote to the visualizer's blind spot: it colors each loaded file by how much of it executed. Red bytes are shipped but unused, your code splitting and tree shaking opportunity, measured rather than guessed.
Performance is for the after load story. Record a load and you see where the main thread goes: a long "Evaluate Script" block is hydration or a heavy bundle executing; recurring "Recalculate Style" tasks are the fingerprint of a runtime CSS in JS render loop from L04; the green LCP marker shows exactly the TTFB becomes paint gap that L07 models.
Sources is where a loaded source map earns its keep: it lets you step through original source for a bug that only reproduces in the production build.

One power move (Network). Filter to Doc and read TTFB off the first HTML document alone, that isolates the server's contribution from the JS download, which is the single measurement that separates a slow server (SSR data fetch) problem from a fat bundle (CSR) problem. They feel identical to a user and have opposite fixes.

Its blind spot. DevTools measures your machine on your network. It will happily show you a fast load that your users on a mid tier Android over 4G never experience. For representative numbers you throttle deliberately, or you move to WebPageTest., the dev/prod reproduction switch.

What it is. A tiny static server that serves your built folder exactly as a CDN would, no dev server, no HMR, no native ESM serving.

How a staff engineer actually uses it. This is the first move on any "works in dev, breaks in prod" report, because L02 is emphatic that and are different machines: dev serves unbundled native ESM with dev mode env vars; build tree shakes, minifies, hashes, and flips import.meta.env.DEV to false, deleting every dev only branch. lets you reproduce the build machine's output locally in seconds instead of pushing to staging and waiting. If the bug reproduces under preview, it's a build mode bug (dead code elimination, minification, an env var); if it doesn't, it's environmental (the real server, CDN headers, an API difference).

One power move. Pair it with (or your equivalent mode): you get the full production pipeline, minified, optimized, dead code eliminated, pointed at a non prod backend via. That's the highest fidelity local reproduction of prod you can get without deploying.

Its blind spot. It serves static files honestly, but it is not your production server or CDN. Anything driven by real response headers (, compression negotiation, edge redirects) or by SSR/streaming runtime behavior lives outside preview's model., making a policy visible.

What it is. Resolves your Browserslist query (, ) into the concrete list of real browser versions it currently matches.

How a staff engineer actually uses it. L05 reframes browser support as a bundle size decision, not a feature decision: a wider target means with injects more polyfills, which is real shipped weight. Before anyone edits, you run to see what the current query actually covers, because "support old browsers" is a vague fear and "we currently ship polyfills to Safari 12, which is 0.1% of our traffic" is a decision.

One power move. Run it before and after a proposed query change and diff the two lists against your real analytics. The teams you're actually supporting become a number, and the polyfill cost of supporting the long tail becomes a number you can weigh against it.

Its blind spot. It tells you which browsers the query matches, never which browsers your users actually use. That truth lives in your analytics, and the query is only as good as the traffic data you validated it against.

/ bundlesize, the gate that runs without you.

What it is. A CI check that compares a built chunk against a declared threshold and exits non zero when it's exceeded; can additionally simulate real gzip/brotli download time on a throttled connection.

How a staff engineer actually uses it. This is the L09 discipline: a size regression should fail the merge, not get noticed three sprints later when someone profiles. You wire a budget per entry chunk into config checked into the repo, and it becomes a hard gate. The staff move is treating a budget breach as a two outcome decision, both legitimate: either you split/trim to get back under, or you raise the budget through a reviewed config change that leaves an audit trail, never a silent bump.

One power move. Set the budget in gzipped download time terms, not raw KB. "This chunk must download in under 1s on slow 4G" is a user facing promise; "under 200 KB" is a proxy that drifts as compression changes.

Its blind spot. It gates size, which is not the same as performance. A chunk under budget that's all islands blocking the main thread (L10) passes the gate and still ships a slow page. Budgets catch weight, not bad hydration strategy.

bundlephobia.com, cost before commitment.

What it is. A lookup that reports a published npm package's minified and gzipped size and whether it's tree shakeable, without installing it.

How a staff engineer actually uses it. During the design conversation, not the cleanup. When someone proposes a dependency, you check its cost and its tree shakeability first, because L03 shows a package that internally routes through CommonJS can't be tree shaken, so you pay for the whole thing even if you import one function. Bundlephobia flags that before it's in your lockfile and load bearing.

Its blind spot. It reports the package in isolation. It can't see that you already ship a different date library that this one duplicates, or that your bundler will dedupe a shared transitive dep. Real cost is graph dependent; Bundlephobia is a single node estimate.

Choosing under pressure.

Four situations cover most of what actually lands on your desk. Reach in this order:
"The bundle is too big / a budget just failed." Visualizer first to find the fat rectangle and see which chunk it's in becomes (or a before/after visualizer diff) to name the exact source file becomes Coverage to confirm whether the weight is even executed. Only then decide: tree shaking fix, code split, or drop the dependency.
"It works in dev but breaks in prod." (or ) first to establish whether it's a build mode bug or an environment bug. If it reproduces under preview, it's dead code elimination / minification / env vars, read the code behind import.meta.env guards. If it doesn't, stop looking at the build and look at the server, CDN headers, or API.
"The page is slow." Split the question with Network first: read TTFB off the Doc request. High TTFB is a server/rendering mode problem (L07), go to Lighthouse/WebPageTest. Low TTFB but slow to interactive is a JS problem, go to Performance for the hydration/execution block and Coverage for dead weight.
"Should we add this dependency / support these browsers?" Bundlephobia for the package's cost and tree shakeability; for what a support policy change actually resolves to. Both are pre decision instruments, cheap to run before you commit, expensive to skip.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation. You configure these before you need them, so that when a bundle balloons or a prod only bug lands, the ground truth is already there.
Wire the visualizer into every build, gated behind a flag. writing on a style build costs nothing until you open it, and means you never have to reconstruct a build config mid incident to see what happened.
Generate hidden source maps and upload them to your error tracker in CI. L05's prod safe pattern: set, upload the files (e.g. ), and never deploy them to the public CDN. The payoff is that every production stack trace is already de minified in Sentry when the error fires, you are not scrambling to generate maps after the incident, by which point the deploy that caused it may be gone.
Commit a Browserslist query and a size budget, and gate CI on both. A checked in makes the polyfill cost reproducible and reviewable; a /bundlesize gate turns "someone will notice the bundle grew" into "CI blocks the merge the instant it does." Both are cheap to add on a green day and impossible to retrofit into a red one.
Establish a baseline bundle shape and write it down. Note the expected chunks, vendor here, per route there, one shared chunk, so the visualizer is a diff against a known good shape, not a Rorschach test. Half of reading a bundle fast is knowing what it's supposed to look like.
For a monorepo, stand up remote caching and topological builds up front. Turborepo  or Nx  with a remote cache keyed on content hashes means the day you're debugging under time pressure, an unchanged package restores in milliseconds instead of rebuilding, and is already there to show you the dependency edges you need to reason about (L09).

For the concepts these tools measure, see the mini course; for how to use these instruments under fire, see the debugging playbook.


Part 17. Dictionary.

Frontend Build Tooling, Dictionary.

Plain English definitions for every term a reader meets across the ten rungs of this guide, from the module graph through islands and partial hydration.

B.

Barrel file, A file (typically index.ts or index.js) that re exports everything from a group of modules so callers can instead of reaching into individual files. A pure ESM barrel is still statically traceable and tree shakes fine; a barrel that routes through CommonJS anywhere in the chain is opaque to the bundler and defeats tree shaking for everything behind it. See Code splitting & tree shaking.

Browserslist, A query string (in or package.json) that defines the target browser matrix, e.g. or. Tools like and Autoprefixer read it to decide which polyfills and CSS prefixes are actually needed; tightening the query shrinks the bundle, loosening it grows it. See Source maps & polyfills.

Bundle analyzer treemap, A visualization (produced by tools like or ) that renders a finished bundle as nested, size proportional rectangles, one per module or chunk. Used to find which dependency is unexpectedly large or why tree shaking failed. See Module graph explorer.

Bundler tradeoff axes, The five dimensions bundlers are actually compared on: dev server speed, prod optimization quality, config complexity, ecosystem size, and hot reload speed. Total bundle size tends to come out comparable across bundlers, the real differences are in these axes and in output structure. See Bundler comparison.

C.

Cache key hashing, Computing a remote build cache key from a hash of a package's source files, its dependencies' output hashes, and its build config. Identical inputs produce an identical key, so an unchanged package restores its artifact instead of rebuilding; changing one package changes the key for it and every downstream package that depends on it. See Org build platform.

Chunking, The bundler's decision of how many output files to produce and which modules land in each. Naive bundling emits one giant file; chunking groups per entry code into per entry chunks, pulls modules shared across entries into a common chunk, and often isolates rarely changing third party code into its own vendor chunk so it can be cached separately. See Module graph explorer.

Code splitting, Cutting the module graph at chosen boundaries so the browser fetches only what a given view needs, rather than the whole app upfront. A static import stays bundled with its importer; a dynamic import becomes its own file fetched on demand. See Code splitting & tree shaking.

content hash, A hash of a file's contents embedded in its output filename. The hash changes only when the file's content changes, which lets that filename be cached by the browser or a CDN forever, a cache buster that only busts when it needs to. See Module graph explorer.

core js, The polyfill library containing JavaScript implementations of modern built ins (Promise.any, Array.at, structuredClone, and so on). It is not imported manually; injects the specific pieces a codebase needs based on its browserslist target. See Source maps & polyfills.

CSR (Client Side Rendering), A rendering mode where the server sends a nearly empty HTML shell and the browser must download, parse, and execute the entire JS bundle before any content paints. Time to first byte is low because the server does almost nothing; largest contentful paint is high because the browser does everything. See Rendering mode explorer.

CSS Modules, A build time CSS transform where each file's class names are hashed to be unique per component ( badge 1x2y3z), and the component's JS imports a map object to reference them. Ships as a normal static CSS file with near zero runtime cost, but each component owns its own scoped rule set rather than sharing atoms across components. See CSS pipeline.

D.

Dead code elimination, The removal of code a bundler can prove will never run, most commonly a branch guarded by a build time constant (like a dev mode flag) that resolves to false in production, or an unused export under tree shaking. See Dev server vs prod build and Code splitting & tree shaking.

Dependency pre bundling, A native ESM dev server's one time step of collapsing a third party package's many files (often still CommonJS) into a single ESM file using a fast transformer, so the browser isn't asked to make hundreds of individual module requests for one dependency. Runs once on first start and is cached. See Dev server vs prod build.

Dynamic import, The syntax, which the bundler detects at build time and emits as its own separate chunk fetched only when that line of code actually executes, rather than being bundled with its importer. The mechanism code splitting is built on. See Code splitting & tree shaking.

E.

Emit, The final phase of a build: each chunk is minified, content hashed, and written to the output directory (commonly ), with any HTML entry files rewritten to point at the correct hashed filenames. See Module graph explorer.

Entry point, The root file (or files) a bundler starts traversal from, typically one per page or one per app. Every module reachable by following imports from an entry point becomes a node in the module graph; nothing else does. See Module graph explorer.

G.

generateBundle, A plugin hook called once with the complete finished output bundle map, after chunks are assembled. Used to emit extra assets alongside the real output, such as writing a manifest file that lists every chunk. See Custom Plugins & Module Federation.

H.

Hidden source map, A source map mode that generates a separate file but omits the comment linking to it, so the map is never served to end users. The production safe pattern: generate it, upload it to an error tracker in CI, and never deploy it to the CDN. See Source maps & polyfills.

Hot module replacement (HMR), Code a native ESM dev server injects so that when a module changes on disk, the browser swaps in the new version at that module's boundary without a full page reload. See Dev server vs prod build.

Hydration strategy, The condition under which an island's JavaScript bundle is downloaded and executed on the client: immediately on load, when the element scrolls into view, when the main thread goes idle, or on the user's first click or focus. Choosing the wrong one, most commonly an immediate strategy on a below the fold widget, drags an unnecessary bundle into the critical path. See Islands & partial hydration.

I.

Islands architecture, A rendering approach where a build time step renders every component to static HTML by default, and only individually annotated interactive components ("islands") ever ship JavaScript to the browser or hydrate. Static regions never fetch a bundle at all. See Islands & partial hydration.

L.

LCP (Largest Contentful Paint), A timing metric: milliseconds until the largest above the fold element is visible to the user. For client side rendering the gap between first byte and LCP is large because JS must execute first; for statically generated or server rendered HTML the gap is small because content already exists in the document. See Rendering mode explorer.

load hook, A plugin hook called when a module id was produced by that plugin's own resolveId hook, responsible for returning the actual source code for that module. Used to synthesize source for virtual modules that have no file on disk. See Custom Plugins & Module Federation.

M.

Minification, Compressing output code by stripping whitespace and renaming local variables and identifiers to shorter names, shrinking file size without changing behavior. Runs during a production build, not during dev serving. See Module graph explorer and Dev server vs prod build.

Module federation, An architecture where an independently built and independently deployed app ("remote") exposes selected modules and declared shared dependencies at runtime, and a separate "host" app fetches and loads them on demand. The connection between host and remote is a URL resolved at runtime, not a static import resolved at build time, so a remote can redeploy and the host picks up the change without rebuilding. See Custom Plugins & Module Federation.

Module graph, The complete set of files a bundler discovers by starting at the entry points and recursively following every import, where nodes are files and edges are import statements. Every later build phase, transforming, chunking, tree shaking, operates on this graph. See Module graph explorer.

N.

Native ESM dev server, A development server that skips bundling entirely and instead serves each source file as a separate request over HTTP, relying on the browser's built in support for ES modules to resolve the graph itself. Cold start is near instant because work is deferred until a file is actually requested, independent of project size. See Dev server vs prod build.

P.

Partial hydration, The general term for hydrating only some parts of a server rendered or statically rendered page rather than the whole component tree, of which islands architecture (per component hydration strategies) is one concrete implementation. See Islands & partial hydration.

Performance budget gate, A CI check that compares a build's output artifact size against a declared limit and fails the pipeline when it's exceeded. The important property is that raising the limit is a reviewable, checked in config change, not a silent waiver, that's what keeps it a real budget. See Org build platform.

Plugin hook, One of a fixed, ordered set of extension points a bundler calls during a build, letting a plugin intercept, generate, or rewrite content at that stage. Rollup/Vite's canonical five are resolveId, load, transform, renderChunk, and generateBundle. See Custom Plugins & Module Federation.

Polyfill, A JavaScript implementation of a native browser feature, shipped only to browsers that lack the real thing, so modern syntax can still run on older targets. See Source maps & polyfills.

PostCSS, A CSS transformation pipeline that plugins hook into to add build time behavior, Tailwind runs as a PostCSS plugin that scans source files for class names and emits only the atomic rules actually referenced. See CSS pipeline.

preset env, The Babel preset that reads a project's browserslist target and, with set, automatically injects the exact polyfill imports each file needs based on the APIs it actually calls. See Source maps & polyfills.

R.

Remote build cache, A key value store, external to any single machine, that holds compiled build artifacts keyed by a hash of their inputs. A build orchestrator checks it before compiling a package; on a hit it restores the artifact in milliseconds instead of rebuilding. See Org build platform.

remote entry manifest, The file (e.g. remoteEntry.js) a module federation "remote" emits at build time, describing what it exposes to hosts and what dependencies it considers shared. A host fetches this manifest at runtime to discover what it can load. See Custom Plugins & Module Federation.

renderChunk, A plugin hook called once per finished output chunk, after modules have been bundled together. Used for tasks like adding license comment banners or a final chunk level transform pass. See Custom Plugins & Module Federation.

Resolution, The step where a bundler reads a file, parses its import/require statements, and turns each specifier into a real file path on disk, a relative import resolves to an absolute path, a bare specifier resolves inside. See Module graph explorer.

resolveId, A plugin hook called for every import specifier before the filesystem resolver runs. Returning a custom id from it, often prefixed to mark it as virtual, lets a plugin intercept a specifier and hand it off to that plugin's own load hook instead of resolving to a real file. See Custom Plugins & Module Federation.

Resumability, A rendering technique (associated with Qwik) where the server serializes the app's execution state directly into the HTML, so the client deserializes exactly the closure it needs on interaction instead of re running component code to hydrate. Goes further than islands by avoiding upfront JS execution entirely. See Islands & partial hydration.

Runtime CSS in JS, A styling approach (emotion, styled components) where style objects or template literals are serialized to a hash at render time, checked against what's already injected into the document, and added as a new rule if new. Ships the library itself to every user and pays a serialization cost on every render, but supports styles derived from arbitrary runtime JS values that no fixed class can express. See CSS pipeline.

S.

Shared config preset, A published, reusable build configuration for a category of package (e.g. a tiny utility vs. a consumable library vs. a deployed app), so every package of that kind inherits the same defaults instead of each team copying and drifting its own config. See Org build platform.

Shared dependency negotiation, The runtime step in module federation where a host and its remotes agree on a single copy of a shared dependency (such as a UI framework); if a shared dependency is already loaded, a remote skips loading its own copy. See Custom Plugins & Module Federation.

sideEffects, A package.json field. Declaring tells a bundler that no module in the package executes meaningful code purely on import (mutating globals, injecting CSS, and so on), which is what lets the bundler safely drop unused exports. Without it, the bundler must assume every module might have side effects and keeps everything. See Code splitting & tree shaking.

Source map, A file mapping every character offset in a minified, built file back to its original filename, line, and column, so a production stack trace or DevTools session can show real source instead of mangled output. See Source maps & polyfills.

SSG (Static Site Generation), A rendering mode where a build tool runs the render at deploy time (not per request), writing finished HTML files that get pushed to a CDN edge. Requests get a complete document almost instantly, at the cost of content being frozen until the next build. See Rendering mode explorer.

SSR (Server Side Rendering), A rendering mode where every request hits a server that fetches data, renders the component tree to an HTML string, and returns it. The browser receives complete HTML, but time to first byte waits on the server finishing all of that rendering, including its slowest data fetch. See Rendering mode explorer.

Streaming SSR, A server rendering variant that flushes the page shell immediately and streams each suspended, data dependent region as its data resolves, instead of waiting for the entire page to finish rendering before sending anything. See Rendering mode explorer.

Suspense boundary, A wrapper (React's ) around a component whose data or code isn't ready yet, rendering a fallback until it is. Used both to give a lazily loaded, code split component a loading state and to mark a region a streaming server render can flush independently. See Code splitting & tree shaking and Rendering mode explorer.

Symbolication, The process of turning a minified, obfuscated stack trace back into readable original source locations, typically performed server side by an error tracker that has been uploaded a source map. See Source maps & polyfills.

T.

Topological build order, Building packages in an order that respects their dependency graph, so a package is never built before everything it depends on. A build orchestrator walking a monorepo runs tasks in this order, parallelizing packages that have no dependency relationship. See Org build platform.

Transform, The step that converts source into plain, target compatible JavaScript, TypeScript to JS, JSX to function calls, modern syntax down to what target browsers understand. See Module graph explorer.

transform hook, A plugin hook called with the source code of every loaded module, able to return new code (and an optional source map). This is the mechanism Babel, TypeScript, and PostCSS integrations actually use under the hood. See Custom Plugins & Module Federation.

Tree shaking, Removing exported code that nothing in the app actually reaches, relying on static analysis of ES module import/export syntax resolved at parse time. Defeated silently by CommonJS anywhere in the chain, by a missing declaration, or by a barrel file that passes through CommonJS. See Code splitting & tree shaking.

TTFB (Time to First Byte), A timing metric: milliseconds from request to the browser receiving the first byte of the response. Dominated by server think time for server rendering, and by network latency to the edge for statically generated or client rendered pages. See Rendering mode explorer.

U.

Utility first CSS, A styling approach (Tailwind) where a build time PostCSS plugin scans source files for utility class names and emits only the atomic rules actually referenced into one CSS file. Costs nothing at render, applying styles is a plain string assignment, but expressing a genuinely dynamic value not covered by any known class is awkward. See CSS pipeline.

V.

Virtual module, A module that exists only in memory during the build, with no corresponding file on disk. Created by a plugin's resolveId hook returning a custom id and its load hook returning synthesized source for that id. See Custom Plugins & Module Federation.

See also: Concepts, the route up Rubric, where you actually stand Tools
