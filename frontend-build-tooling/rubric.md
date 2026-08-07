---
tags: [rubric, frontend-build-tooling, bundling, vite, rollup]
---

# Frontend Build Tooling — Rubric

Build tooling is easy to fake and hard to disguise. Almost anyone can copy a `vite.config.ts` from a template and get a green build. Far fewer can say why a chunk boundary landed where it did, why tree-shaking silently kept 4.8 KB it should have dropped, or why the thing that worked in dev vanished in prod.

Ten levels, one per lesson in this guide, in ladder order. Rate yourself at the highest level where you can do the described thing reliably, from your own understanding, without looking it up while someone is waiting. Each level also names the honest signal that you are stuck *between* it and the next one — that signal is more useful than the level itself.

---

| Level | Lesson | What you can actually do |
|------:|--------|--------------------------|
| **1** | [Module graph explorer](./lessons/L01-module-graph-explorer.md) | Describe a bundler as a graph walk, not a black box |
| **2** | [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md) | Explain why dev and prod treat your code differently |
| **3** | [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md) | Shrink what the browser downloads, and know when the shrinking failed |
| **4** | [CSS pipeline](./lessons/L04-css-pipeline.md) | Choose a styling strategy on cost, not taste |
| **5** | [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md) | Ship a build that is debuggable in production and no wider than it needs to be |
| **6** | [Bundler comparison](./lessons/L06-bundler-comparison.md) | Pick a bundler on tradeoffs you can defend |
| **7** | [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md) | Decide where HTML gets produced, and pay for it knowingly |
| **8** | [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md) | Program the build itself, and wire independently deployed builds together |
| **9** | [Org build platform](./lessons/L09-shared-config-presets.md) | Make the right build the default for every team, and enforce it |
| **10** | [Islands & partial hydration](./lessons/L10-islands-partial-hydration.md) | Choose an architecture by its interactivity ratio and defend the JS you ship |

---

## Level 1 — Module graph explorer

**You can do:** Trace a build by hand. Given a set of entry points, you can follow each `import` to its target, say which files become nodes and which imports become edges, and explain that resolving the same module twice does not duplicate it. You can name the five phases — resolve, transform, chunk, minify, emit — and say what each one changes about the code. You know what a content hash in an output filename buys you, and you know where entry points are declared in a Vite config (`build.rollupOptions.input`). You can read a bundle visualizer treemap and say which modules are largest.

**Stuck between 1 and 2 if:** you can describe the graph, but you assume `vite dev` and `vite build` run that same graph walk. If the words "the dev server bundles my app" feel true, you are here.

---

## Level 2 — Dev server vs prod build

**You can do:** Explain that the dev server does not bundle — it serves native ES modules over HTTP, transforming each file on request, while the production build hands the whole graph to Rollup. You can name the exception (third-party dependencies are pre-bundled once, because many npm packages still ship CommonJS) and say why it exists. You can read `import.meta.env` and predict which branches of your code will not survive the build: anything behind `if (import.meta.env.DEV)` is a constant `false` in prod and gets removed. That makes you able to diagnose the whole "works in dev, breaks in prod" family — a mock API, a debug panel, a log line that only ever existed inside a dev guard.

**Stuck between 2 and 3 if:** you understand that prod bundles, but the bundle is still one undifferentiated blob in your head. You have never deliberately caused a second chunk to exist.

---

## Level 3 — Code splitting & tree-shaking

**You can do:** Split on purpose. You know that a static `import` lands in the importer's chunk (or a shared one) while a dynamic `import()` becomes its own file fetched on demand, and you can wrap that in `React.lazy()` plus a `Suspense` fallback. You can prove the split worked from the network panel rather than assuming it. On the elimination side, you can explain that tree-shaking is static analysis of ESM `import`/`export` bindings, and name the three things that defeat it: CommonJS `require()` anywhere in the chain, a missing `"sideEffects": false`, and a barrel that passes through CJS. You recognize the symptom — importing one function from a large library and watching the bundle barely move — and you know a pure-ESM barrel is *not* the problem.

**Stuck between 3 and 4 if:** you optimize JavaScript bytes carefully and have never once asked what your styling approach costs, either in the bundle or on every render.

---

## Level 4 — CSS pipeline

**You can do:** Place all three styling strategies on the same axes — bundle cost, runtime cost, and whether truly dynamic values are possible. You can explain that Tailwind runs as a PostCSS plugin at build time and emits only the atomic rules your source actually references, that CSS Modules is a build-time transform hashing class names into a per-component scope, and that runtime CSS-in-JS serializes style objects to a hash on every render and injects rules into the document. You know the honest scoreboard: the two zero-runtime approaches are within noise of each other, CSS-in-JS carries both a library in the bundle and per-render serialization, and the reason it persists anyway is genuinely dynamic values that no known class can express. You can measure this yourself with `performance.now()` rather than repeating someone's benchmark.

**Stuck between 4 and 5 if:** your build is fast and small, and then a production stack trace arrives as `a.b is not a function` and you have no path back to the real line.

---

## Level 5 — Source maps & polyfills

**You can do:** Ship the two safety nets deliberately. On maps, you can rank the four `build.sourcemap` modes by what each exposes: `false` gives you nothing, `"inline"` and `true` both hand your source to anyone who looks, and `"hidden"` emits the map without linking it so only the error tracker you upload it to can symbolicate. You can describe that upload as a CI step, not a deploy artifact. On polyfills, you can name the three moving parts — `core-js` supplies the implementations, `@babel/preset-env` decides which ones to inject, and browserslist defines the target matrix — and explain why `useBuiltIns: 'usage'` beats `'entry'`. Most importantly, you treat the browser-support policy as a bundle-size decision: you can show that tightening the browserslist query drops polyfills and loosening it adds them back.

**Stuck between 5 and 6 if:** you can tune the build you were handed but cannot say why that build tool was chosen, or what you would lose by switching.

---

## Level 6 — Bundler comparison

**You can do:** Defend a bundler choice on axes rather than vibes. You can separate the two jobs — dev serving and prod building — and explain that they have been solved by different bets: skip bundling in dev entirely and let the browser resolve ESM, or bundle anyway but in a language without the JS single-thread and GC ceiling. You can place Vite, webpack, esbuild, Rollup, Turbopack, and Rspack against dev speed, prod optimization quality, config complexity, ecosystem size, and HMR speed, and give a real reason to pick each: a greenfield app, a config with hundreds of plugins you cannot replace, a library that wants clean multi-format ESM output, an existing webpack app that wants speed without a rewrite. You know that total bundle size is roughly comparable across all of them and that the real difference is output *structure*.

**Stuck between 6 and 7 if:** every choice you make lives inside the client bundle. The question "should this HTML exist before the request arrives?" has never been yours to answer.

---

## Level 7 — Rendering-mode explorer

**You can do:** Treat CSR, SSG, SSR, and streaming SSR as four positions on one question — when is HTML produced and by whom — instead of four camps. You can predict the shape of the document each one delivers: an empty root div, a fully populated file off a CDN edge, a fully rendered response whose first byte waits on the slowest data fetch, or a shell flushed immediately with `<Suspense>` boundaries streamed in behind it. You can say which metric each mode helps and which it hurts, and you can name the fit for each: tools behind auth where SEO is irrelevant, content that changes rarely and wants a global edge, personalized pages that still need fresh data and indexing, and any SSR page where one slow query should not hold the whole document hostage. You verify with real measurements rather than assuming the mode delivered what it promised.

**Stuck between 7 and 8 if:** you can configure everything the build tool already offers and go silent when the answer requires a behavior no existing plugin provides.

---

## Level 8 — Custom Plugins & Module Federation

**You can do:** Treat the bundler as a programmable compiler. You can name the Rollup hooks in the order they fire and say what each one is for: `resolveId` intercepts a specifier before the filesystem resolver sees it, `load` synthesizes source for a virtual module that has no file on disk, `transform` rewrites the source of every loaded module — which is exactly what every transpiler plugin really is — `renderChunk` operates per output chunk, and `generateBundle` sees the complete output map and can emit extra assets. You know the Vite-specific additions for dev-server middleware and custom hot-update logic. On federation, you can explain that a remote emits a runtime manifest describing what it exposes and what it considers shared, that the host fetches that manifest at runtime and negotiates shared dependencies so one copy of a framework serves everyone, and — the load-bearing detail — that the link between host and remote is a URL, so a remote can be redeployed without rebuilding the host. You can also diagnose tree-shaking failures at this depth, including why importing straight from the leaf file is the cleanest fix for a barrel.

**Stuck between 8 and 9 if:** you can build anything for your own repo and every other team in the org still gets it wrong, because nothing makes the right build the easy one.

---

## Level 9 — Org build platform

**You can do:** Make correct builds the default and enforce them mechanically. You can design a shared preset package with distinct profiles for utilities, libraries, and applications, and justify why each differs — no minification for a helper whose callers will shake it, dual-format output plus type declarations for something other packages consume, code splitting plus hidden source maps for something deployed to browsers. You can explain a remote build cache as a key/value store where the key is a hash of source plus dependency hashes plus config, so a PR touching one package skips rebuilding the untouched rest, and you can reason about invalidation cascading downstream when an upstream package's output hash changes. You can wire a size-budget gate that fails CI rather than warning, and you can defend why raising a budget must be a reviewable change with an audit trail instead of a silent flag. You can run the whole pipeline in topological order and read the log when it halts.

**Stuck between 9 and 10 if:** your platform ships the optimal build of an architecture nobody questioned — the JS payload is as small as that architecture allows, and the architecture itself was never the variable.

---

## Level 10 — Islands & partial hydration

**You can do:** Question the payload at the architectural level. You can explain that a build-time render can produce plain HTML that is readable before any JS executes, that static regions never hydrate and never fetch a bundle at all, and that islands are individual components annotated with a hydration strategy — immediately on load, when the element enters the viewport, when the main thread goes idle, or on first interaction — each of which moves a bundle out of the critical path or leaves it in. You can name the most common mistake precisely: an eager-load directive on a below-the-fold widget, which drags its bundle into the critical path for nothing. You can describe resumability as the further step of serializing execution state into the HTML so nothing re-runs on the client to hydrate. And you can make the org-level call by content-to-interactivity ratio: a full SPA where nearly everything is interactive, islands where most of the page is content with pockets of interaction, resumability where the zero-JS default is the point, or per-component streaming where the shell should not wait on the slow parts.

**Stuck at 10 if:** you can argue every one of these positions and have never shipped a page whose measured interaction cost you would put in front of a skeptic.

---

*Option names, default values, and plugin APIs move between major versions. Verify anything you are about to configure against the current documentation for the tool in front of you.*

**See also:** [Concepts — the route up](./concepts.md) · [High-level lesson](./high-level-lesson.md) · [Tools](./tools.md) · [Debug](./debug.md)
