# Frontend Build Tooling — Dictionary

Plain-English definitions for every term a reader meets across the ten rungs of this guide, from the module graph through islands and partial hydration.

---

## B

**Barrel file** — A file (typically `index.ts` or `index.js`) that re-exports everything from a group of modules so callers can `import { x } from './utils'` instead of reaching into individual files. A pure-ESM barrel is still statically traceable and tree-shakes fine; a barrel that routes through CommonJS anywhere in the chain is opaque to the bundler and defeats tree-shaking for everything behind it. See [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md).

**Browserslist** — A query string (in `.browserslistrc` or `package.json`) that defines the target browser matrix — e.g. `last 1 year` or `defaults, ie 11`. Tools like `@babel/preset-env` and Autoprefixer read it to decide which polyfills and CSS prefixes are actually needed; tightening the query shrinks the bundle, loosening it grows it. See [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md).

**Bundle analyzer treemap** — A visualization (produced by tools like `rollup-plugin-visualizer` or `webpack-bundle-analyzer`) that renders a finished bundle as nested, size-proportional rectangles, one per module or chunk. Used to find which dependency is unexpectedly large or why tree-shaking failed. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

**Bundler tradeoff axes** — The five dimensions bundlers are actually compared on: dev-server speed, prod optimization quality, config complexity, ecosystem size, and hot-reload speed. Total bundle size tends to come out comparable across bundlers — the real differences are in these axes and in output structure. See [Bundler comparison](./lessons/L06-bundler-comparison.md).

## C

**Cache key hashing** — Computing a remote-build-cache key from a hash of a package's source files, its dependencies' output hashes, and its build config. Identical inputs produce an identical key, so an unchanged package restores its artifact instead of rebuilding; changing one package changes the key for it and every downstream package that depends on it. See [Org build platform](./lessons/L09-shared-config-presets.md).

**Chunking** — The bundler's decision of how many output files to produce and which modules land in each. Naive bundling emits one giant file; chunking groups per-entry code into per-entry chunks, pulls modules shared across entries into a common chunk, and often isolates rarely-changing third-party code into its own vendor chunk so it can be cached separately. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

**Code splitting** — Cutting the module graph at chosen boundaries so the browser fetches only what a given view needs, rather than the whole app upfront. A static import stays bundled with its importer; a dynamic import becomes its own file fetched on demand. See [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md).

**content hash** — A hash of a file's contents embedded in its output filename (`home-3f2a8b.js`). The hash changes only when the file's content changes, which lets that filename be cached by the browser or a CDN forever — a cache-buster that only busts when it needs to. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

**core-js** — The polyfill library containing JavaScript implementations of modern built-ins (`Promise.any`, `Array.at`, `structuredClone`, and so on). It is not imported manually; `@babel/preset-env` injects the specific pieces a codebase needs based on its browserslist target. See [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md).

**CSR (Client-Side Rendering)** — A rendering mode where the server sends a nearly-empty HTML shell and the browser must download, parse, and execute the entire JS bundle before any content paints. Time-to-first-byte is low because the server does almost nothing; largest-contentful-paint is high because the browser does everything. See [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md).

**CSS Modules** — A build-time CSS transform where each `.module.css` file's class names are hashed to be unique per component (`_badge_1x2y3z`), and the component's JS imports a map object to reference them. Ships as a normal static CSS file with near-zero runtime cost, but each component owns its own scoped rule-set rather than sharing atoms across components. See [CSS pipeline](./lessons/L04-css-pipeline.md).

## D

**Dead code elimination** — The removal of code a bundler can prove will never run — most commonly a branch guarded by a build-time constant (like a dev-mode flag) that resolves to `false` in production, or an unused export under tree-shaking. See [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md) and [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md).

**Dependency pre-bundling** — A native-ESM dev server's one-time step of collapsing a third-party package's many files (often still CommonJS) into a single ESM file using a fast transformer, so the browser isn't asked to make hundreds of individual module requests for one dependency. Runs once on first start and is cached. See [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md).

**Dynamic import** — The `import('./module')` syntax, which the bundler detects at build time and emits as its own separate chunk fetched only when that line of code actually executes, rather than being bundled with its importer. The mechanism code splitting is built on. See [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md).

## E

**Emit** — The final phase of a build: each chunk is minified, content-hashed, and written to the output directory (commonly `dist/`), with any HTML entry files rewritten to point at the correct hashed filenames. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

**Entry point** — The root file (or files) a bundler starts traversal from — typically one per page or one per app. Every module reachable by following imports from an entry point becomes a node in the module graph; nothing else does. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

## G

**generateBundle** — A plugin hook called once with the complete finished output bundle map, after chunks are assembled. Used to emit extra assets alongside the real output, such as writing a manifest file that lists every chunk. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

## H

**Hidden source map** — A source map mode that generates a separate `.map` file but omits the `//# sourceMappingURL` comment linking to it, so the map is never served to end users. The production-safe pattern: generate it, upload it to an error tracker in CI, and never deploy it to the CDN. See [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md).

**Hot module replacement (HMR)** — Code a native-ESM dev server injects so that when a module changes on disk, the browser swaps in the new version at that module's boundary without a full page reload. See [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md).

**Hydration strategy** — The condition under which an island's JavaScript bundle is downloaded and executed on the client: immediately on load, when the element scrolls into view, when the main thread goes idle, or on the user's first click or focus. Choosing the wrong one — most commonly an immediate strategy on a below-the-fold widget — drags an unnecessary bundle into the critical path. See [Islands & partial hydration](./lessons/L10-islands-partial-hydration.md).

## I

**Islands architecture** — A rendering approach where a build-time step renders every component to static HTML by default, and only individually-annotated interactive components ("islands") ever ship JavaScript to the browser or hydrate. Static regions never fetch a bundle at all. See [Islands & partial hydration](./lessons/L10-islands-partial-hydration.md).

## L

**LCP (Largest Contentful Paint)** — A timing metric: milliseconds until the largest above-the-fold element is visible to the user. For client-side rendering the gap between first byte and LCP is large because JS must execute first; for statically-generated or server-rendered HTML the gap is small because content already exists in the document. See [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md).

**load hook** — A plugin hook called when a module id was produced by that plugin's own `resolveId` hook, responsible for returning the actual source code for that module. Used to synthesize source for virtual modules that have no file on disk. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

## M

**Minification** — Compressing output code by stripping whitespace and renaming local variables and identifiers to shorter names, shrinking file size without changing behavior. Runs during a production build, not during dev serving. See [Module graph explorer](./lessons/L01-module-graph-explorer.md) and [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md).

**Module federation** — An architecture where an independently-built and independently-deployed app ("remote") exposes selected modules and declared shared dependencies at runtime, and a separate "host" app fetches and loads them on demand. The connection between host and remote is a URL resolved at runtime, not a static import resolved at build time, so a remote can redeploy and the host picks up the change without rebuilding. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

**Module graph** — The complete set of files a bundler discovers by starting at the entry points and recursively following every import, where nodes are files and edges are import statements. Every later build phase — transforming, chunking, tree-shaking — operates on this graph. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

## N

**Native ESM dev server** — A development server that skips bundling entirely and instead serves each source file as a separate request over HTTP, relying on the browser's built-in support for ES modules to resolve the graph itself. Cold start is near-instant because work is deferred until a file is actually requested, independent of project size. See [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md).

## P

**Partial hydration** — The general term for hydrating only some parts of a server-rendered or statically-rendered page rather than the whole component tree, of which islands architecture (per-component hydration strategies) is one concrete implementation. See [Islands & partial hydration](./lessons/L10-islands-partial-hydration.md).

**Performance budget gate** — A CI check that compares a build's output artifact size against a declared limit and fails the pipeline when it's exceeded. The important property is that raising the limit is a reviewable, checked-in config change, not a silent waiver — that's what keeps it a real budget. See [Org build platform](./lessons/L09-shared-config-presets.md).

**Plugin hook** — One of a fixed, ordered set of extension points a bundler calls during a build, letting a plugin intercept, generate, or rewrite content at that stage. Rollup/Vite's canonical five are `resolveId`, `load`, `transform`, `renderChunk`, and `generateBundle`. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

**Polyfill** — A JavaScript implementation of a native browser feature, shipped only to browsers that lack the real thing, so modern syntax can still run on older targets. See [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md).

**PostCSS** — A CSS transformation pipeline that plugins hook into to add build-time behavior — Tailwind runs as a PostCSS plugin that scans source files for class names and emits only the atomic rules actually referenced. See [CSS pipeline](./lessons/L04-css-pipeline.md).

**preset-env (`@babel/preset-env`)** — The Babel preset that reads a project's browserslist target and, with `useBuiltIns: 'usage'` set, automatically injects the exact `core-js` polyfill imports each file needs based on the APIs it actually calls. See [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md).

## R

**Remote build cache** — A key-value store, external to any single machine, that holds compiled build artifacts keyed by a hash of their inputs. A build orchestrator checks it before compiling a package; on a hit it restores the artifact in milliseconds instead of rebuilding. See [Org build platform](./lessons/L09-shared-config-presets.md).

**remote entry manifest** — The file (e.g. `remoteEntry.js`) a module-federation "remote" emits at build time, describing what it exposes to hosts and what dependencies it considers shared. A host fetches this manifest at runtime to discover what it can load. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

**renderChunk** — A plugin hook called once per finished output chunk, after modules have been bundled together. Used for tasks like adding license-comment banners or a final chunk-level transform pass. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

**Resolution** — The step where a bundler reads a file, parses its import/require statements, and turns each specifier into a real file path on disk — a relative import resolves to an absolute path, a bare specifier resolves inside `node_modules/`. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

**resolveId** — A plugin hook called for every import specifier before the filesystem resolver runs. Returning a custom id from it — often prefixed to mark it as virtual — lets a plugin intercept a specifier and hand it off to that plugin's own `load` hook instead of resolving to a real file. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

**Resumability** — A rendering technique (associated with Qwik) where the server serializes the app's execution state directly into the HTML, so the client deserializes exactly the closure it needs on interaction instead of re-running component code to hydrate. Goes further than islands by avoiding upfront JS execution entirely. See [Islands & partial hydration](./lessons/L10-islands-partial-hydration.md).

**Runtime CSS-in-JS** — A styling approach (emotion, styled-components) where style objects or template literals are serialized to a hash at render time, checked against what's already injected into the document, and added as a new rule if new. Ships the library itself to every user and pays a serialization cost on every render, but supports styles derived from arbitrary runtime JS values that no fixed class can express. See [CSS pipeline](./lessons/L04-css-pipeline.md).

## S

**Shared config preset** — A published, reusable build configuration for a category of package (e.g. a tiny utility vs. a consumable library vs. a deployed app), so every package of that kind inherits the same defaults instead of each team copying and drifting its own config. See [Org build platform](./lessons/L09-shared-config-presets.md).

**Shared dependency negotiation** — The runtime step in module federation where a host and its remotes agree on a single copy of a shared dependency (such as a UI framework); if a shared dependency is already loaded, a remote skips loading its own copy. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

**sideEffects** — A `package.json` field. Declaring `"sideEffects": false` tells a bundler that no module in the package executes meaningful code purely on import (mutating globals, injecting CSS, and so on), which is what lets the bundler safely drop unused exports. Without it, the bundler must assume every module might have side effects and keeps everything. See [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md).

**Source map** — A file mapping every character offset in a minified, built file back to its original filename, line, and column, so a production stack trace or DevTools session can show real source instead of mangled output. See [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md).

**SSG (Static-Site Generation)** — A rendering mode where a build tool runs the render at deploy time (not per request), writing finished HTML files that get pushed to a CDN edge. Requests get a complete document almost instantly, at the cost of content being frozen until the next build. See [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md).

**SSR (Server-Side Rendering)** — A rendering mode where every request hits a server that fetches data, renders the component tree to an HTML string, and returns it. The browser receives complete HTML, but time-to-first-byte waits on the server finishing all of that rendering — including its slowest data fetch. See [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md).

**Streaming SSR** — A server-rendering variant that flushes the page shell immediately and streams each suspended, data-dependent region as its data resolves, instead of waiting for the entire page to finish rendering before sending anything. See [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md).

**Suspense boundary** — A wrapper (React's `<Suspense>`) around a component whose data or code isn't ready yet, rendering a fallback until it is. Used both to give a lazily-loaded, code-split component a loading state and to mark a region a streaming server render can flush independently. See [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md) and [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md).

**Symbolication** — The process of turning a minified, obfuscated stack trace back into readable original source locations, typically performed server-side by an error tracker that has been uploaded a source map. See [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md).

## T

**Topological build order** — Building packages in an order that respects their dependency graph, so a package is never built before everything it depends on. A build orchestrator walking a monorepo runs tasks in this order, parallelizing packages that have no dependency relationship. See [Org build platform](./lessons/L09-shared-config-presets.md).

**Transform** — The step that converts source into plain, target-compatible JavaScript — TypeScript to JS, JSX to function calls, modern syntax down to what target browsers understand. See [Module graph explorer](./lessons/L01-module-graph-explorer.md).

**transform hook** — A plugin hook called with the source code of every loaded module, able to return new code (and an optional source map). This is the mechanism Babel, TypeScript, and PostCSS integrations actually use under the hood. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

**Tree-shaking** — Removing exported code that nothing in the app actually reaches, relying on static analysis of ES module import/export syntax resolved at parse time. Defeated silently by CommonJS anywhere in the chain, by a missing `sideEffects: false` declaration, or by a barrel file that passes through CommonJS. See [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md).

**TTFB (Time to First Byte)** — A timing metric: milliseconds from request to the browser receiving the first byte of the response. Dominated by server think-time for server rendering, and by network latency to the edge for statically-generated or client-rendered pages. See [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md).

## U

**Utility-first CSS** — A styling approach (Tailwind) where a build-time PostCSS plugin scans source files for utility class names and emits only the atomic rules actually referenced into one CSS file. Costs nothing at render — applying styles is a plain string assignment — but expressing a genuinely dynamic value not covered by any known class is awkward. See [CSS pipeline](./lessons/L04-css-pipeline.md).

## V

**Virtual module** — A module that exists only in memory during the build, with no corresponding file on disk. Created by a plugin's `resolveId` hook returning a custom id and its `load` hook returning synthesized source for that id. See [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md).

---

**See also:** [Concepts — the route up](./concepts.md) · [Rubric — where you actually stand](./rubric.md) · [Tools](./tools.md)
